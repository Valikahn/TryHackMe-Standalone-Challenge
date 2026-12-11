# Red Challenge

![Banner](./../IMAGES/redisl33t_img.png?raw=true)

**Category:** *Standalone Challenge* | **Section:** *[TryHackMe Challenges](https://tryhackme.com/challenges)* | **Challenge:** *[Red](https://tryhackme.com/room/redisl33t)*

> [!IMPORTANT]
>
> **Working writeup notice:** This was a working and verified writeup at the time of writing on **10 December 2026**.
>
> **Spoiler warning:** This writeup documents the full attack chain. Credentials, account names, sensitive challenge values, exact payloads and flag codes have been redacted.
>
> **Please note:** The target IP address was dynamically allocated by TryHackMe. The assessment was performed from my own Kali Linux VM using OpenVPN to connect to the TryHackMe VPN.
>
> The following placeholders are used throughout:
>
> - `<TARGET_IP>` represents the IP address allocated to the target machine.
> - `<TUN0_IP>` represents the IP address assigned to the Kali Linux `tun0` interface.
> - `<REDACTED>` represents credentials, account names, sensitive file contents, challenge-specific values or other direct giveaways.
> - `THM{....}` represents a redacted TryHackMe flag.
>
> **License:** Unless otherwise stated, all writeups and documentation in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Any original scripts or code snippets are provided under the [MIT Licence](https://opensource.org/license/mit/).

## About TryHackMe

This writeup was made possible by the hard work of the TryHackMe team and the wider cyber security community, who continue to create practical and engaging learning environments for aspiring security professionals.

[TryHackMe](https://tryhackme.com/) is an online cyber security training platform that provides hands-on labs covering penetration testing, networking, web application security, privilege escalation and defensive security. Its rooms allow learners to develop practical technical skills within controlled and authorised environments.

## Lab Summary

Red is a Linux-based challenge in which the learner takes the role of Blue and attempts to gain control of a machine defended by Red. The challenge introduces disruptive behaviour, including SSH session termination, password-change warnings, taunts and restoration of a modified system configuration file.

The objective was to recover three flags by moving through three levels of access: an initial unprivileged SSH session, a second unprivileged account and, finally, the root account.

The successful attack chain involved:

1. Confirming VPN connectivity, routing and hostname resolution.
2. Identifying SSH and HTTP services using RustScan and Nmap.
3. Investigating a file-handling weakness in the web application.
4. Reviewing disclosed application source code and enumerating local accounts.
5. Recovering evidence of predictable password generation and establishing the initial SSH session.
6. Recovering Flag 1.
7. Re-establishing access after the original SSH session was terminated.
8. Investigating recurring background processes and hostname resolution on the target.
9. Identifying insecure permissions on a system configuration file and receiving a shell associated with the second account.
10. Recovering Flag 2.
11. Discovering a hidden root-owned SUID executable and investigating a local privilege escalation vulnerability.
12. Preparing a compatible compilation environment using Docker on Kali Linux.
13. Verifying root privileges and recovering Flag 3.

Confirmed lab details used during the challenge:

```text
Target IP: <TARGET_IP>
Kali tun0 IP: <TUN0_IP>
Attacker working directory: /root/VK/red/
Local hostname: red.thm
Target operating system: Ubuntu 20.04.4 LTS (x86-64)
Connection method: TryHackMe VPN
```

The commands in this writeup are separated by execution environment. Commands run on Kali must not be confused with those run in the target's SSH or remote shell. The Kali terminal was running as root.

The target was added to the Kali VM's local hosts file:

```bash
echo "<TARGET_IP> red.thm" | sudo tee -a /etc/hosts
```

The mapping and VPN routing were verified:

```bash
ip route get <TARGET_IP>
ip -br address show tun0
getent hosts red.thm
ping -c 4 red.thm
```

The relevant routing result was:

```text
<TARGET_IP> via <REDACTED> dev tun0 src <TUN0_IP>
```

The tunnel was up and all four ICMP echo requests received a response, with 0% packet loss. The route used the correct VPN interface and source address.

The working directory was created using:

```bash
mkdir -p /root/VK/red/ && cd /root/VK/red/
```

> [!TIP]
>
> When using your own Kali Linux VM, `/etc/hosts` is particularly important. Some challenges rely on virtual hosts, redirects, hostname-based application logic or certificates. Using an IP address alone may not reproduce the same behaviour as using the expected hostname.
>
> Over time, the hosts file can accumulate stale mappings from earlier challenges. Keep it clear, tidy and focused on the current room, whilst retaining essential localhost and system entries. Duplicate or outdated entries can make otherwise correct commands appear to fail.
>
> Two identical hostname mappings appeared in the initial `getent hosts` output during this lab. They resolved to the correct address, but illustrate why reviewing the file is worthwhile before starting another challenge.

The local file can be inspected with:

```bash
cat /etc/hosts
```

An old entry for this room can be removed with:

```bash
sudo sed -i '/red\.thm/d' /etc/hosts
```

Preserve unrelated hostnames and system entries. Add the current allocation and verify it with `getent hosts red.thm` before proceeding. This is maintenance advice for the **local Kali VM**, not an instruction to change the target's system configuration.

## Tools Used

The principal tools and utilities used during the challenge were:

- `ip`, `getent` and `ping` - VPN routing, hostname resolution and connectivity verification.
- RustScan and Nmap - TCP port discovery, service detection and default script enumeration.
- cURL - HTTP requests, response headers and application file-handling tests.
- `base64` - decoding encoded application source code and a simulated adversary message.
- Hashcat - generation of password candidates using transformation rules.
- Hydra - SSH authentication testing against the lab account.
- OpenSSH - initial authenticated shell and subsequent reconnection.
- `ps`, `ls`, `cat`, `id`, `stat` and `lsattr` - process, file, identity and filesystem attribute enumeration.
- Netcat - receiving a connection from the target during the second stage.
- SearchSploit - identifying locally available PwnKit source material.
- `awk`, `sed`, `grep`, `printf` and `wc` - local source preparation, editing and verification.
- Docker, Ubuntu 20.04, GCC and Make - preparing a compatible build environment.
- `ldd` and `readelf` - checking the C library version and binary compatibility.
- Python 3 HTTP server and `wget` - transferring files within the authorised VPN environment.
- `mkdir`, `mktemp`, `cp` and `chmod` - managing dedicated local and remote working directories.

Click [HERE](https://github.com/Valikahn/TryHackMe-Standalone-Challenge#tools-commonly-used) to return to the repository README. The `Tools Commonly Used` section contains links to tools used throughout the pathway.

## Initial Enumeration

### Port and Service Discovery

The initial port scan was performed from Kali Linux:

```bash
rustscan -a <TARGET_IP> --ulimit 5000 -- -sC -sV -Pn
```

RustScan identified ports 22 and 80 and invoked Nmap to enumerate their services and run default scripts. A separate repeat scan was not required at this stage.

The principal findings were:

```text
22/tcp open  ssh   OpenSSH 8.2p1 Ubuntu 4ubuntu0.5
80/tcp open  http  Apache httpd 2.4.41 (Ubuntu)
```

The HTTP service returned a redirect to:

```text
/index.php?page=home.html
```

The application appeared to select a file using a query parameter. SSH was available, but credentials had not yet been obtained. The HTTP service was therefore selected for the first stage of investigation.

## Exploits

The flags were recovered in numerical order. Each stage below records the findings and important commands used, with sensitive challenge values withheld.

### Flag 1 - Web Application File Disclosure and Initial SSH Access

#### Testing File Handling

The first test attempted to supply an absolute system file path directly through the `page` parameter. The relevant request format was:

```bash
curl -i 'http://red.thm/index.php?page=<REDACTED>'
```

The application responded:

```http
HTTP/1.1 302 Found
Server: Apache/2.4.41 (Ubuntu)
Location: /index.php?page=home.html
Content-Length: 0
```

This showed that the direct request was rejected or redirected. It did not establish that the application was secure, nor did it reveal which validation check had rejected the request.

#### Recovering PHP Source Code

The investigation moved to PHP stream-wrapper behaviour. The application's source was returned in Base64-encoded form and decoded locally. The general request and decoding format was:

```bash
curl -s 'http://red.thm/index.php?page=<REDACTED>' | base64 -d
```

The decoded response was valid PHP source code. Reviewing the code established that:

- The input had to begin with a lowercase letter.
- Two common relative path sequences were removed using `str_replace()`.
- The resulting value was passed to `readfile()`.
- Requests failing the initial validation were redirected to the homepage.
- There was no effective restriction on which file or stream could ultimately be read.

The distinction between file inclusion and file disclosure is important here. Although often discussed alongside LFI, the observed sink was `readfile()`, which outputs bytes rather than executing PHP source. The confirmed finding was arbitrary file read within the permissions of the web server process, not remote code execution.

#### Enumerating Local Accounts

A subsequent request used the confirmed file-disclosure mechanism to retrieve `/etc/passwd`. The response revealed two ordinary interactive accounts in addition to root. The account identifiers are withheld below.

| Account role | UID | Home directory | Shell |
| --- | --- | --- | --- |
| root | 0 | `/root` | `/bin/bash` |
| Blue | 1000 | `/home/<REDACTED>` | `/bin/bash` |
| Red | 1001 | `/home/<REDACTED>` | `/bin/bash` |

The home directories and shell fields helped distinguish interactive accounts from system service accounts. The next investigation focused on the account associated with the first flag.

#### Investigating Command History and Password Predictability

The same file-disclosure mechanism was used to inspect a hidden user history file. The contents revealed previous use of Hashcat in standard-output mode, a password seed file, the `best64.rule` ruleset and a generated candidate list called `passlist.txt`.

The history also showed that the candidate list had been removed and Hashcat had subsequently been uninstalled on the target. Removing the program and its output did not remove the information left behind in the command history.

The password seed was then recovered through the file-disclosure weakness. Its exact value and sensitive source filename are intentionally withheld.

```text
Recovered seed: <REDACTED>
```

The seed contained shell metacharacters, making correct quoting important when preserving it in a local file. The local candidate generation used the recovered seed and the observed Hashcat ruleset. The general purpose of the command was to generate candidates rather than crack an existing hash:

```bash
hashcat --stdout '<REDACTED>' -r /usr/share/hashcat/rules/best64.rule > passlist.txt
wc -l passlist.txt
```

The verified result was:

```text
39 passlist.txt
```

This confirmed that the rule-based generation produced 39 candidates. No full candidate list or actual password is included.

#### Verifying SSH Authentication

Hydra was used to test the small, challenge-derived candidate list against the authorised SSH account. The test was limited to four concurrent tasks and configured to stop on the first valid result. The account name is redacted:

```bash
hydra -l <REDACTED> -P passlist.txt -t 4 -f ssh://red.thm
```

The verified outcome was:

```text
[22][ssh] host: red.thm   login: <REDACTED>   password: <REDACTED>
1 of 1 target successfully completed, 1 valid password found
```

The successful password was a minor variation of the original seed, illustrating the risk of predictable password rotation. The mutation itself is withheld.

The SSH connection was established using the recovered account:

```bash
ssh <REDACTED>@red.thm
```

The first connection required confirmation of the SSH host key. One authentication attempt failed before a subsequent attempt succeeded. The Ubuntu login banner confirmed that the session had opened on the expected target. The account's first home-directory listing revealed the first flag file.

#### Flag 1 - Discovered First

The flag was read from the authenticated user's home directory:

```bash
ls
cat flag1
```

```text
THM{....}
```

**Result:** Flag 1 recovered directly from the target under the first unprivileged account.

> [!NOTE]
>
> Red began sending taunts to the interactive terminal shortly after login. These messages were part of the challenge and were not evidence of command execution errors.

### Flag 2 - Process Enumeration and Insecure Hostname Resolution

#### Re-establishing Access

After Flag 1 was captured, the SSH session was forcibly terminated by the remote host. The challenge message also threatened to change the password. The existing candidate list was tested again using the same authentication configuration.

Hydra returned the same successful credential as before. This established that the previous password was still valid when retested; it did not prove that passwords could never change during the challenge.

A new SSH session was opened from Kali using the same account. No additional candidate generation was required.

#### Investigating Running Processes

From the target's authenticated SSH session:

```bash
ps auxww
```

The output contained two recurring Bash processes owned by the second unprivileged account. The command lines showed attempts to start interactive shells and connect to the hostname `redrules.thm` on TCP port 9001. The full shell payload is withheld.

The process owner was particularly important: a shell received from a process owned by the second account could have different privileges from a shell started manually by the first account.

During testing, a similar background command was inadvertently started under the initial account. Its later timeout did not establish that the second account's scheduled connection had failed.

#### Inspecting Hostname Resolution

From the target SSH session:

```bash
getent hosts redrules.thm
ls -l /etc/hosts
cat /etc/hosts
```

The hostname initially resolved to an existing address, distinct from both the allocated target IP and the Kali VPN address:

```text
<REDACTED> redrules.thm
```

The file permission result was:

```text
-rw-r--rw- 1 root adm 242 ... /etc/hosts
```

| Property | Observed value |
| --- | --- |
| Owner | root |
| Group | adm |
| Octal permissions | 0646 |
| Owner access | Read and write |
| Group access | Read only |
| Other users | Read and write |

The world-writable permission was unexpected for a system-wide name-resolution file. The investigation therefore focused on the trust relationship between the recurring process and local hostname resolution.

#### Understanding the File's Additional Restrictions

The file's extended attributes were also inspected:

```bash
lsattr /etc/hosts
```

```text
-----a--------e----- /etc/hosts
```

The `a` attribute indicated append-only behaviour. Even where a user has write permission, this attribute prevents ordinary overwriting or truncation. The `e` attribute indicates extent-based storage and does not itself represent a vulnerability.

A local Netcat listener was established on Kali:

```bash
nc -lvnp 9001
```

The target's append-only hosts file was then tested with a challenge-specific change to its hostname mapping. The original address and exact modification are redacted. The local Kali hosts file was not changed during this stage.

A subsequent lookup on the target showed both the original address and the Kali VPN address:

```bash
getent ahostsv4 redrules.thm
```

```text
<REDACTED>  STREAM redrules.thm
<REDACTED>  DGRAM
<REDACTED>  RAW
<TUN0_IP>   STREAM
<TUN0_IP>   DGRAM
<TUN0_IP>   RAW
```

The original destination appeared first. Returning two addresses did not guarantee that a connection would reach the second one. Initially, the Kali listener showed no incoming connection.

Further inspection demonstrated that the modified entry disappeared, indicating that the file had been restored. The file's modification and change timestamps were also examined:

```bash
stat /etc/hosts
```

The original contents and permissions were restored; the precise restoration interval was not established. The metadata did not by itself identify the responsible process.

#### Receiving and Verifying the Second Account's Shell

The Kali listener eventually received a connection from the allocated target:

```text
connect to [<TUN0_IP>] from (UNKNOWN) [<TARGET_IP>] <REDACTED>
bash: cannot set terminal process group (<REDACTED>): Inappropriate ioctl for device
bash: no job control in this shell
```

These warnings indicated the limitations of a basic non-PTY shell. They did not prevent command execution.

The identity was verified immediately in the newly received shell:

```bash
id
```

```text
uid=1001(<REDACTED>) gid=1001(<REDACTED>) groups=1001(<REDACTED>)
```

This confirmed that the shell belonged to the second account, not the initial SSH account. The target source address was also consistent with the allocated lab machine.

The home directory was enumerated from that shell:

```bash
ls -la /home/<REDACTED>/
ls
```

The listing revealed the second flag file and an unusual hidden directory. The account's Bash history was also linked to `/dev/null`, limiting the usefulness of command-history enumeration at this stage.

#### Flag 2 - Discovered Second

```bash
cat flag2
```

```text
THM{....}
```

**Result:** Flag 2 recovered after establishing a shell associated with the second unprivileged account.

#### Decoding the Adversary's Message

Whilst the two sessions remained open, a taunt appeared in the original SSH terminal. It claimed to offer a password for `sudo -l`, accompanied by a Base64 string.

The decoding method is shown below with the encoded value withheld:

```bash
printf '%s' '<REDACTED>' | base64 -d
```

The decoded message was an insult directed at Blue, not a usable password. The decode was performed during the assessment discussion; the command above is an equivalent reproduction example, not a command whose execution was recorded in the target terminal.

This was another reminder to validate the substance of a clue rather than follow its instructions blindly.

### Flag 3 - SUID Binary Investigation and Local Privilege Escalation

#### Enumerating the Hidden Directory

The second account's home-directory listing had already exposed an unusual hidden directory. It was investigated using:

```bash
ls -la /home/<REDACTED>/<REDACTED>/
```

The result contained a single root-owned executable. Its relevant metadata was:

```text
-rwsr-xr-x 1 root root 31032 ... <REDACTED>
```

The lowercase `s` in the owner's permission field confirmed that the executable had the SUID bit set. Its octal mode was `4755`.

The discovered binary was identified as `pkexec`, which is associated with Polkit. The sensitive non-standard installation path is withheld; it was discovered by inspecting the hidden directory rather than by using the ordinary system binary.

#### Confirming the Binary Version

The discovered executable was queried directly, rather than relying on the version of the ordinary system-installed executable:

```bash
'<REDACTED>' --version
```

```text
pkexec version 0.105
```

The version was associated with the PwnKit vulnerability, CVE-2021-4034. However, a version string alone was not sufficient to establish vulnerability because distributions may backport security fixes without changing the upstream version number.

PwnKit concerns incorrect argument handling by `pkexec` and manipulation of the execution environment of a privileged program. A vulnerable root-owned SUID copy can allow local privilege escalation. The additional copy discovered in the home directory was of concern regardless of the patch status of the normal system executable.

#### Checking the Target's Runtime Environment

The Ubuntu target's C library version was checked:

```bash
ldd --version
```

```text
ldd (Ubuntu GLIBC 2.31-0ubuntu9.7) 2.31
```

A native compilation environment was also investigated:

```bash
gcc --version
```

The target returned:

```text
Command 'gcc' not found, but can be installed with:
apt install gcc
```

An earlier GCC check had accidentally been run on Kali instead of the target. That result identified GCC 16.2.0-4 on Kali, but said nothing about the Ubuntu machine. Running the command in the correct shell confirmed that GCC was unavailable on the target.

Installing a compiler on the target was not attempted. The investigation moved to a compatible local build environment instead.

#### Reviewing Available Source Material

SearchSploit located source material for PwnKit under EDB-ID 50689:

```bash
searchsploit -p 50689
```
 It identified a `.txt` file containing C source, rather than a standalone `.c` file. The local database also marked the entry as unverified.

The file was inspected as text before compilation:

```bash
cat /usr/share/exploitdb/exploits/linux/local/50689.txt
```
 It contained three components:

| Component | Purpose |
| --- | --- |
| `Makefile` | Build instructions for the executable and shared object |
| `evil-so.c` | Shared library component |
| `exploit.c` | Main executable source |

The source expected the ordinary system-installed `pkexec`. That differed from the non-standard SUID copy found on the target. This was identified during source review, rather than by repeatedly attempting to execute an incompatible or incorrectly configured binary.

A small inline `awk` routine was created on Kali to split the combined text into its three separate source files. It identified the named section headers, directed each section to the corresponding output file and stopped writing at the section separators. A `sed` edit and a subsequent `grep` check were used to verify the source's binary-path configuration. The complete routine, challenge-specific modification and exploit code are not reproduced.

#### Using Docker to Match the Older GLIBC Environment

A build produced on a modern Kali installation may depend on newer GLIBC symbols than those available on Ubuntu 20.04. To avoid this issue, the decision was made to use a temporary Ubuntu 20.04 Docker container on the Kali VM.

Docker availability and daemon access were verified locally:

```bash
command -v docker podman
docker info --format '{{.ServerVersion}}'
```

```text
/usr/bin/docker
28.5.2+dfsg4
```

The compatible base image was then checked:

```bash
docker run --rm ubuntu:20.04 ldd --version
```

The image was not present locally and was downloaded automatically. Its runtime version was:

```text
ldd (Ubuntu GLIBC 2.31-0ubuntu9.17) 2.31
```

| Environment | GLIBC version |
| --- | --- |
| Ubuntu target | 2.31-0ubuntu9.7 |
| Local Ubuntu 20.04 container | 2.31-0ubuntu9.17 |

Both environments used GLIBC 2.31, although their distribution patch revisions differed. This was a useful starting point, not proof that every compiled binary would be compatible.

The local working directory was bind-mounted inside the temporary container. The build environment included GCC and Make through the Ubuntu `build-essential` package. The two components compiled successfully and remained in the local directory after the temporary container was removed.

The compiler reported warnings concerning missing declarations for `setgroups()` and `execve()`, and a null argument passed to `execve()`. These warnings did not stop the build. They were not treated as proof of successful exploit execution.

#### Inspecting the Compiled Files

The resulting files were inspected on Kali without executing them:

```bash
readelf -h -V exploit evil.so
```

The relevant results were:

| Property | `exploit` | `evil.so` |
| --- | --- | --- |
| Architecture | x86-64 | x86-64 |
| ELF class | ELF64 | ELF64 |
| ELF type | Position-independent executable | Shared object |
| Highest required GLIBC symbol version | 2.4 | 2.2.5 |
| Size | 16,800 bytes | 16,392 bytes |

Neither binary required a GLIBC symbol version above the target's 2.31 runtime. The architecture was also consistent with the x86-64 target. The inspection provided evidence of compatibility without having to run unknown code on Kali.

#### Controlled Transfer and Verification

A dedicated local transfer directory was used so that the HTTP server would not expose the entire challenge working directory or the generated password candidate list.

The temporary server was bound to the Kali VPN address on port 8000, serving only the dedicated transfer directory. The receiving directory on the target was created under `/tmp`, after checking its permissions:

```bash
ls -ld /tmp
```

```text
drwxrwxrwt 12 root root 4096 ... /tmp
```

A unique working directory was then created and verified using standard temporary-directory utilities. The actual randomly generated suffix is withheld:

```text
/tmp/red-lab.<REDACTED>
```

The two compiled files were transferred within the lab VPN. Both HTTP requests returned `200 OK`, and the downloaded sizes matched the expected build outputs.

The local server and remote shell were kept separate throughout this stage. No target packages were installed. The exploit-specific preparation and execution commands are intentionally not reproduced.

#### Confirming Root Privileges

After the privilege escalation test, the shell identity was checked:

```bash
id
```

```text
uid=0(root) gid=0(root) groups=0(root)
```

This established successful escalation to root on the target. Unlike the earlier version and compatibility checks, the identity result provided direct confirmation of the outcome.

#### Flag 3 - Discovered Third

The root user's home directory was enumerated:

```bash
ls -la /root/
```

The listing revealed a root-owned flag file:

```text
-rw-r----- 1 root root 23 ... flag3
```

The flag was read:

```bash
cat /root/flag3
```

```text
THM{....}
```

**Result:** Flag 3 recovered with verified root privileges. All three flags were collected directly from the allocated lab machine.

## Full Attack Chain Recap

### 1. VPN and Hostname Preparation

The allocated target and `tun0` addresses were confirmed. The hostname `red.thm` was mapped to `<TARGET_IP>` in the local Kali VM's `/etc/hosts` file. All four ICMP echo requests succeeded, confirming connectivity through the VPN.

### 2. Service Discovery

RustScan and Nmap identified SSH on TCP port 22 and Apache HTTP on TCP port 80. The HTTP redirection exposed the `page` parameter, which became the initial focus of the investigation.

### 3. Direct File Access Test

A direct absolute-path request returned `302 Found` and redirected to the homepage. This demonstrated that the particular input was rejected, not that all file references were safe.

### 4. PHP Source Disclosure

A PHP stream-wrapper request returned Base64-encoded source code. The response was decoded using `base64 -d`. The application removed certain traversal sequences but passed user-controlled input to `readfile()` without an effective file allowlist.

### 5. Local Account Enumeration

Arbitrary file read was confirmed. Two interactive accounts were identified from `/etc/passwd`, with UIDs 1000 and 1001. The first account's command history exposed the use of a password seed and a Hashcat mutation ruleset.

### 6. Password Candidate Generation

The recovered seed was stored locally with its special characters preserved. Hashcat applied `best64.rule` in standard-output mode and generated 39 candidates. Hydra identified a valid SSH credential, which is intentionally redacted.

### 7. Initial SSH Access and Flag 1

The recovered credential allowed SSH authentication to `red.thm`. The first flag was read from the authenticated account's home directory:

```text
THM{....}
```

### 8. SSH Disconnection and Recovery

Red forcibly terminated the SSH session. The same candidate list was retested, confirming the previous credential was still valid at that time. A new SSH session was established.

### 9. Process Enumeration

`ps auxww` revealed recurring background Bash processes under UID 1001. The processes attempted outbound connections to `redrules.thm` on TCP port 9001.

### 10. Hostname Resolution and File Permissions

The target's `/etc/hosts` file was owned by root but writable by other users (mode `0646`). `lsattr` confirmed that the append-only attribute was set. An initial connection attempt timed out, and a later inspection showed that the original mapping had been restored. The precise restoration interval was not established.

### 11. Second Account Access and Flag 2

A Netcat listener on Kali eventually received a connection from `<TARGET_IP>` to `<TUN0_IP>`. The `id` output confirmed UID 1001, and the second flag was read from that account's home directory:

```text
THM{....}
```

### 12. Encoded Taunt

A Base64-encoded message appeared in the original SSH terminal. Decoding it established that it was an insult rather than a credible password. The encoded and decoded values are intentionally redacted.

### 13. Hidden SUID Executable

Enumeration revealed an unusual directory containing a root-owned `pkexec` executable with permissions `4755`. Its reported version was 0.105. The non-standard location was significant because it was separate from the normal system binary.

### 14. PwnKit and Source Review

CVE-2021-4034 (PwnKit) was investigated using locally available C source. The source comprised a Makefile, a main executable and a shared-library component. A local source-processing routine separated the components, and the binary-path configuration was checked against the discovery. The original code and exact challenge-specific modification are not reproduced.

### 15. Compatible Compilation Environment

The target reported GLIBC 2.31 and did not have GCC installed. Ubuntu 20.04 was therefore used in Docker on Kali to build against the older library release without installing packages on the target. Compilation completed with warnings but no errors.

### 16. Binary Inspection and Transfer

`readelf` confirmed x86-64 ELF files requiring GLIBC symbol versions no higher than 2.4. The two build outputs were transferred to a dedicated temporary directory on the target through the lab VPN. Both downloads returned HTTP `200 OK`.

### 17. Root Privileges

The privilege escalation test succeeded. The identity check returned:

```text
uid=0(root) gid=0(root) groups=0(root)
```

This confirmed root access independently of any shell prompt.

### 18. Final Objective

The third flag was read from `/root/flag3`:

```text
THM{....}
```

All three flags were obtained in the order requested by the challenge. Submission status on the TryHackMe website was not separately recorded.

## Key Lessons

Red demonstrated several useful penetration-testing and defensive-security lessons:

- Confirm VPN routing and hostname resolution before troubleshooting services.
- Keep `/etc/hosts` tidy when using a personal Kali Linux VM for TryHackMe rooms.
- An HTTP redirect does not prove that a file-handling endpoint is secure.
- PHP stream wrappers must be considered when assessing user-controlled file references.
- Distinguish arbitrary file read from code execution when reviewing application source.
- Shell history and hidden files can disclose sensitive operational information.
- Password rotation must not rely on predictable mutations of exposed credentials.
- A terminated SSH connection does not necessarily mean that the associated password has changed.
- Enumerate processes and their owners to understand the security context of background activity.
- A hostname resolving to multiple addresses does not guarantee which connection will succeed.
- File permissions and extended filesystem attributes are distinct security controls.
- Periodically restoring an insecure configuration file does not correct its underlying permissions.
- Verify the identity of a received shell using `id` rather than relying on the prompt.
- Base64 is an encoding format, not encryption.
- Investigate root-owned SUID executables in non-standard locations.
- An upstream version string is not conclusive evidence of a vulnerability where patches may have been backported.
- Check compiler availability and GLIBC requirements in the correct environment.
- Docker can provide a controlled, older Linux build environment without downgrading the attacking VM.
- Inspect compiled ELF architecture and symbol-version requirements before drawing compatibility conclusions.
- Keep temporary file-transfer services restricted to the intended files and VPN interface.
- Record unsuccessful tests, warnings and confirmed outcomes separately.
- Public writeups should explain the method without publishing credentials, sensitive challenge values or exact flag codes.

The most important technical lesson was that several individually serious weaknesses could be chained together. The file disclosure enabled initial access, insecure hostname resolution exposed another security context, and the vulnerable SUID executable allowed escalation to root. The simulated adversary's distractions did not correct any of those underlying weaknesses.

## Remediation Notes

### Web Application File Handling

- Replace arbitrary file references with server-side identifiers mapped to an explicit allowlist.
- Reject unexpected stream schemes and canonicalise permitted paths.
- Enforce the intended directory boundary after normalisation.
- Apply least privilege to the web server process.
- Prevent application source and sensitive local files from being returned to clients.
- Test both direct path access and alternative file-reference mechanisms.

### Credential Storage and Password Security

- Remove plaintext password reminders and sensitive history entries.
- Rotate exposed credentials to independent, randomly generated values.
- Avoid predictable password mutations and reuse.
- Restrict access to user home directories and sensitive files.
- Prefer SSH key authentication where appropriate.
- Implement authentication rate limiting and monitor repeated failures.

### Local Hostname Resolution Security

- Restore `/etc/hosts` from a trusted copy with appropriate root ownership and permissions, normally `0644`.
- Remove inappropriate write access for unprivileged accounts.
- Audit extended filesystem attributes as well as ordinary permissions.
- Monitor unexpected changes to critical name-resolution files.
- Do not rely on periodic restoration as a substitute for secure permissions.

### Background Process and Outbound Connection Security

- Investigate unexpected interactive Bash processes and their parent processes.
- Review scheduled tasks and service definitions for unauthorised callbacks.
- Restrict unnecessary outbound connections.
- Use authenticated, approved remote-management channels instead of interactive shell callbacks.
- Monitor anomalous outbound sessions and unexpected changes in account activity.

### SUID and Polkit Security

- Patch Polkit to a version containing the fix for CVE-2021-4034.
- Audit SUID executables across the filesystem, including hidden and non-standard locations.
- Remove unnecessary or unauthorised copies of privileged executables.
- Verify package integrity and review privileged file ownership and permissions.
- Remove the SUID bit where elevated execution is not required.
- Confirm the patch status of additional executable copies independently of the system-installed package.

### Operational Hygiene

- Keep `/etc/hosts` limited to current lab mappings while preserving essential system entries.
- Remove stale challenge entries after each room.
- Maintain separate working directories for scan output, recovered evidence and compiled files.
- Clearly distinguish local Kali terminals from remote target shells.
- Restrict temporary HTTP file servers to their intended files and network interface.
- Close temporary listeners and file-transfer services after completing the lab.
- Verify each stage against actual terminal output before continuing.

## Disclaimer

This writeup is intended solely for education, training and documentation of an authorised TryHackMe lab.

All tools, commands, payloads and post-exploitation techniques described here were used within a controlled environment provided by TryHackMe. Permission to interact with the target was granted by the platform owner and operator as part of the room.

The tools and methods documented in this walkthrough represent one successful approach. They are not the only possible techniques, and alternative tools or workflows may produce the same result.

Never test, scan, exploit or access a system without clear and explicit authorisation from its owner.

---
[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://buymeacoffee.com/v4l1k4hn)  

**Powered on ☕ made with ❤️ by [V4L1K4HN](https://tryhackme.com/p/V4L1K4HN)**  
⭐ If this project is useful, consider starring it on GitHub.
