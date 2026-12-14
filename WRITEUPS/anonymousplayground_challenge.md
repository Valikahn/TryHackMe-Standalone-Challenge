# Anonymous Playground Challenge

![Banner](./../IMAGES/anonymousplayground_img.png?raw=true)

**Category:** *Standalone Challenge* | **Section:** *[TryHackMe Challenges](https://tryhackme.com/challenges)* | **Challenge:** *[Attacktive Directory](https://tryhackme.com/room/anonymousplayground)*

> [!IMPORTANT]
>
> **Working writeup notice:** This writeup documents the attack chain that was working at the time of writing on **14 December 2026**.
>
> **Spoiler warning:** The exploitation methods are documented in discovery order. Credentials, account names, hidden challenge-specific paths, decoded strings, exact exploit payloads and flag values have been redacted.
>
> **Please note:** The target IP address was dynamically allocated by TryHackMe. The assessment was performed from my own Kali Linux VM using OpenVPN to connect to the TryHackMe VPN.
>
> The following placeholders are used throughout:
>
> - `<TARGET_IP>` represents the IP address allocated to the target machine.
> - `<TUN0_IP>` represents the IP address assigned to the Kali Linux `tun0` interface.
> - `<REDACTED>` represents credentials, account names, sensitive paths, decoded values, exact payloads or other challenge giveaways.
> - `THM{....}` represents a redacted flag where the original flag uses the TryHackMe format. The three flags recorded in this room were bare hash values, so all three are shown as `<REDACTED>` instead.
>
> **Licence:** Unless otherwise stated, all writeups and documentation in this repository are licensed under CC BY 4.0. Original scripts and code snippets are provided under the MIT Licence.

## About TryHackMe

This writeup was made possible by the hard work of the TryHackMe team and the wider cyber security community, who continue to create practical and engaging learning environments for aspiring security professionals.

[TryHackMe](https://tryhackme.com/) is an online cyber security training platform that provides hands-on labs covering penetration testing, networking, web application security, privilege escalation and defensive security. Its rooms allow learners to develop practical technical skills within controlled and authorised environments.

## Lab Summary

Anonymous Playground is a Linux-based standalone challenge themed around joining the Anonymous collective. The objective was to recover three flags by obtaining access to the first user account, moving to a second account and finally gaining root privileges.

The room combined web application exploitation, credential decoding, Linux binary analysis and scheduled-task privilege escalation. Each stage depended on evidence recovered during the preceding stage rather than a single vulnerability providing immediate root access.

The successful attack chain involved:

1. Confirming VPN connectivity, routing and local hostname resolution.
2. Identifying the exposed SSH and HTTP services using RustScan and Nmap.
3. Enumerating the web application and discovering a hidden directory through `robots.txt`.
4. Investigating a client-controlled access cookie and recovering an encoded credential string.
5. Writing a Python decoder and using the recovered credentials to establish an SSH session.
6. Recovering Flag 1 from the first user's home directory.
7. Identifying a root-owned SUID binary and analysing its vulnerable input handling using radare2.
8. Investigating a failed buffer-overflow attempt and resolving a stack-alignment problem.
9. Obtaining a shell associated with the second user and recovering Flag 2.
10. Examining hidden files and identifying an insecure root-owned cron job.
11. Exploiting unsafe wildcard expansion in the scheduled archive operation.
12. Confirming root access and recovering Flag 3.

### Lab Environment

```text
Target IP:              <TARGET_IP>
Kali tun0 IP:           <TUN0_IP>
Attacker working path:  /root/VK/anonymousplayground/
Local hostname:         anonymousplayground.thm
Connection method:      TryHackMe VPN (OpenVPN)
```

The commands are identified by execution environment throughout this writeup. Local Kali commands must not be confused with commands executed within the target's SSH session or subsequent shells.

Some original command arguments and complete terminal transcripts were not included in the available lab record. Where a command is included to help repeat an investigation rather than being recorded verbatim, it is identified as an example. Redacted command values must be replaced with the values discovered in the current lab session.

### VPN and Local Hostname Configuration

**Execution environment: Kali Linux.**

The target was added to the local hosts file:

```bash
echo "<TARGET_IP> anonymousplayground.thm" | sudo tee -a /etc/hosts
```

The mapping, VPN routing and connectivity were checked:

```bash
ip route get <TARGET_IP>
ip -br address show tun0
getent hosts anonymousplayground.thm
ping -c 4 anonymousplayground.thm
```

The recorded result confirmed that traffic to the target used `tun0`. All four ICMP echo requests received a response, with 0% packet loss. The current target allocation and Kali tunnel address should be checked whenever the machine or VPN session is restarted.

> [!TIP]
> When using your own Kali Linux VM, `/etc/hosts` is particularly important. Some TryHackMe challenges rely on hostnames for virtual hosts, redirects, cookies or application routing. A local hostname also makes commands easier to repeat when the target IP changes.
>
> Over time, stale or duplicate mappings can cause unexpected behaviour. Keep the file clear and tidy, removing obsolete challenge entries whilst retaining localhost, system entries and other required mappings.

The local hosts file can be reviewed using:

```bash
cat /etc/hosts
```

If an outdated entry for this room exists, review it using a text editor, for example:

```bash
sudo nano /etc/hosts
```

Remove the stale `anonymousplayground.thm` mapping, add the currently allocated address and verify it with `getent hosts anonymousplayground.thm`. This is maintenance of the Kali VM's hosts file, not the target machine's configuration.

The recorded working directory was `/root/VK/anonymousplayground/`. To prepare the same directory for a future session:

```bash
mkdir -p /root/VK/anonymousplayground/
cd /root/VK/anonymousplayground/
```

## Tools Used

The principal tools and utilities used during the challenge were:

| Tool | Purpose |
| --- | --- |
| `ip`, `getent`, `ping` | VPN routing, interface and hostname checks, and reachability testing |
| RustScan and Nmap | TCP port discovery, service detection and script enumeration |
| WhatWeb | Web technology fingerprinting |
| dirsearch, feroxbuster, Gobuster and ffuf | Directory and file enumeration |
| cURL and `grep` | HTTP requests, response-header inspection and cookie manipulation |
| Python 3 | Custom credential decoder and buffer-overflow input preparation |
| OpenSSH | Authenticated access to the target |
| `ls`, `cat`, `file` | Filesystem enumeration, permission checks and binary identification |
| radare2 | Function enumeration and disassembly of the vulnerable binary on the target |
| `tar` and cron | Investigation of the scheduled archive operation and its unsafe wildcard handling |
| `cat` and shell `exec` | Managing standard input and shell transitions |

A custom Python decoder named `decode.py` and a separate Python payload-generation one-liner were used. Their purpose and logic are explained in the relevant stages below without publishing the complete code or exact challenge payload.

GDB was also mentioned in the note found on the target, and the final escalation involved a C compiler invoked by a target-side script. The record does not establish that GDB was used or identify a separate manual compiler command, so neither is presented as an independently executed tool.

## Initial Enumeration

### Port and Service Discovery

**Execution environment: Kali Linux.**

With connectivity established, the target was scanned using RustScan, which passed the discovered ports to Nmap for more detailed enumeration:

```bash
rustscan -a anonymousplayground.thm --ulimit 5000 -b 65535 -- -A -oA scan_results
```

The `-A` option belongs to Nmap and enables several advanced discovery features, including service-version detection and script scanning. The `-oA` option saves Nmap results in its standard output formats. The large RustScan batch size above is the value recorded for this lab, not a requirement for subsequent scans.

Two exposed TCP services were identified:

| Port | State | Service | Version |
| --- | --- | --- | --- |
| 22/tcp | Open | SSH | OpenSSH 8.2p1 Ubuntu 4ubuntu0.13 |
| 80/tcp | Open | HTTP | Apache httpd 2.4.41 (Ubuntu) |

The scan also identified a disallowed path in `robots.txt`. SSH was available, but no valid credentials had been recovered at this point. The HTTP service and its disclosed path therefore provided the next area of investigation.

### Web Technology Fingerprinting

WhatWeb identified the following application details:

```text
Web server: Apache 2.4.41
Framework: Bootstrap 4.5.0
Page title: Proving Grounds
Cookie name: access
```

An example command for repeating the fingerprinting step is:

```bash
whatweb http://anonymousplayground.thm/
```

The `access` cookie was particularly relevant because the hidden resource appeared to apply an access restriction. Its role was investigated after the web paths had been enumerated.

### Directory and File Enumeration

The web application was enumerated using dirsearch, feroxbuster, Gobuster and ffuf. The original wordlists, extension options and individual command lines were not recorded, so no specific historical invocations are reproduced here.

The combined findings included:

| Resource | Observation |
| --- | --- |
| `/index.php` | Main application page |
| `/operatives.php` | Operatives listing page |
| `/robots.txt` | Disclosed a hidden directory |
| `/css/`, `/js/`, `/fonts/`, `/images/` | Application assets |
| `/server-status` | Access forbidden (HTTP 403) |
| `/<REDACTED>/` | Hidden directory identified during enumeration |
| `/<REDACTED>/index.php` | Page within the hidden directory |

### Robots.txt Inspection

The hidden directory disclosed through `robots.txt` became the next focus. The file can be retrieved directly with the following example command:

```bash
curl -s http://anonymousplayground.thm/robots.txt
```

The actual disallowed path is deliberately withheld. It can be recovered from the live application rather than copied from this writeup.

The presence of a path in `robots.txt` does not establish that the resource is protected. The next stage examined how the application behaved when that resource was requested.

## Exploits

The three flags are documented below in the order in which they were recovered. The relevant discoveries, unsuccessful attempts and successful outcomes are grouped by the flag to which they contributed.

### Flag 1 - Cookie Manipulation, Credential Decoding and Initial SSH Access

#### Investigating the Access Restriction

**Execution environment: Kali Linux.**

Requesting the hidden directory returned an access-denied message. The wording of the response contained a clue about the alternative access state, which is withheld to avoid disclosing the exact challenge value.

The homepage response headers were inspected using:

```bash
curl -sv http://anonymousplayground.thm/ -o /dev/null 2>&1 | grep -i "set-cookie"
```

The relevant header, with the cookie value redacted, was:

```http
Set-Cookie: access=<REDACTED>; expires=...; Max-Age=2592000; path=/
```

The cookie appeared to hold an access-state value supplied to the browser. Since cookies are client-controlled data, the value was tested to determine whether the server independently verified the user's authorisation.

#### Testing Cookie Manipulation

The alternative cookie value was submitted when requesting the hidden directory. The recorded request is shown below with both the exact value and hidden path removed:

```bash
curl -s -b "access=<REDACTED>" 'http://anonymousplayground.thm/<REDACTED>/'
```

The `-b` option sends a cookie with the HTTP request. Changing this value caused the application to return restricted content instead of the previous denial message.

The newly accessible page displayed an encoded string containing a double-colon separator:

```text
<REDACTED>::<REDACTED>
```

The structure suggested two separate credential components. The successful change in the response demonstrated that the application trusted a client-controlled value for an access decision. This is an authorisation failure on the server, not proof that the check itself ran entirely in client-side code.

#### Understanding the Custom Encoding

The challenge provided an example relating a two-character encoded pair to a single decoded letter and indicated that Python could be useful.

The decoding approach recorded for this room was based on alphabetical positions:

- Assign letters numerical positions from 1 to 26, treating uppercase and lowercase letters consistently.
- Process the encoded text in two-character pairs.
- Add the two alphabetical positions and wrap the result back into the range 1 to 26 when it exceeds 26.
- Convert the resulting position to a lowercase letter.
- Preserve the separation between the two credential components.

For illustration, using an independently chosen pair rather than the original challenge hint, `b` has position 2 and `C` has position 3. Their sum is 5, corresponding to `e`. A pair whose positions sum to 27 wraps to position 1.

This explains the transformation recorded in the lab without disclosing the original hint, encoded text or recovered credentials.

#### Custom Python Script - decode.py

**Execution environment: Kali Linux.**

A custom Python script named `decode.py` was created to automate the process. Manually translating a long string would have been repetitive and prone to transcription errors.

The script's recorded design was as follows:

| Component | Purpose |
| --- | --- |
| Input | Encoded credential string recovered from the protected page |
| Pair handling | Process two encoded characters at a time and handle the `::` delimiter separately |
| Character conversion | Convert letters into alphabet positions using `ord()` |
| Wraparound | Return totals above 26 to the valid alphabetical range |
| Output | Reconstruct the decoded credential components |

The following expression illustrates the wraparound calculation only; it is not the original script:

```python
position = ((first_position + second_position - 1) % 26) + 1
```

The complete decoder and its input are not included. The recorded outcome was a valid username and password, both redacted:

```text
Username: <REDACTED>
Password: <REDACTED>
```

The subsequent successful SSH authentication was the practical validation of the recovered credentials. No exact terminal invocation of `decode.py` was included in the available lab record.

#### Establishing the Initial SSH Session

The recovered username was supplied to the exposed SSH service:

```bash
ssh <REDACTED>@anonymousplayground.thm
```

The recovered password was entered when requested. Authentication succeeded and provided access to the first user's home directory.

The directory contained three items of particular interest:

- `flag.txt` - the first flag file.
- `hacktheworld` - an executable that became the focus of the next stage.
- `note_from_<REDACTED>.txt` - a note encouraging investigation of the binary and mentioning radare2 and GDB.

#### Flag 1 - Discovered First

**Execution environment: target SSH session, first user.**

The first flag was recovered using:

```bash
cat flag.txt
```

The flag value has been redacted because it did not use the `THM{....}` format:

```text
<REDACTED>
```

**Result:** Flag 1 recovered. The executable and accompanying note provided a lead for further local investigation.

### Flag 2 - SUID Binary Analysis and Horizontal Account Transition

#### Identifying the Executable and Its Permissions

**Execution environment: target SSH session, first user.**

The executable was examined using:

```bash
file hacktheworld
ls -l hacktheworld
```

The recorded file identification was:

```text
setuid ELF 64-bit LSB executable, x86-64, dynamically linked, not stripped
```

The relevant permissions and ownership were:

```text
-rwsr-xr-x 1 root root 8528 hacktheworld
```

The `s` in the owner's execute position indicates the set-user-ID (SUID) bit. As the executable was owned by root, it could initially run with root as its effective user ID, subject to the operating system's execution restrictions.

That did not mean that every shell obtained from the program would necessarily remain root. The program's behaviour, including any subsequent UID changes, had to be understood first.

#### Examining Normal Programme Behaviour

The binary was executed interactively:

```bash
./hacktheworld
```

It displayed a prompt asking for input and then exited after receiving an answer. No successful or unsuccessful validation branch was apparent from this normal interaction.

Rather than attempting to guess a valid answer, the next stage examined the programme's internal functions and the way it accepted input.

#### Static Analysis with radare2

Radare2 was available on the target. The binary was analysed using its function-analysis and listing commands:

```text
aaa
afl
```

For a future session, `r2 ./hacktheworld` is an example of how to open the file. Within radare2, `pdf @ main` can be used to inspect the disassembly of `main`; the same command can be applied to the additional function identified in the function list. These opening and disassembly command forms are provided for repeatability, not as a verbatim terminal transcript.

The analysis identified two functions of particular interest:

| Function | Recorded finding |
| --- | --- |
| `main` | Small function accepting input through `gets()` |
| Additional named function | Printed several messages, changed the process UID and invoked `system("/bin/sh")` |

Disassembly showed a 64-byte stack buffer referenced at `rbp-0x40` and an unchecked call to `gets()`. No ordinary input-validation path into the additional function was identified.

Because `gets()` does not limit the amount of input written to the supplied buffer, an input exceeding its capacity can overwrite adjacent stack data. In this binary, that included the saved return address.

The additional function called `setuid()` with a non-root UID before invoking `/bin/sh`. This explained why redirecting execution into that function would provide access to the second account rather than completing the root escalation immediately. The challenge-specific function name, numeric account ID and memory addresses are withheld.

#### Custom Python Input Generation

The buffer layout recorded during disassembly was:

| Stack component | Size |
| --- | ---: |
| Local input buffer | 64 bytes |
| Saved base pointer | 8 bytes |
| Distance to saved return address | 72 bytes |
| Saved return address (x86-64) | 8 bytes |

A Python one-liner was prepared to generate binary input containing padding and a little-endian destination address. It was separate from the earlier credential-decoding script and served a different purpose.

The recorded input design consisted of 72 bytes of filler followed by the destination address encoded as eight bytes. Python provided a reliable way to emit the binary data without manually entering non-printable characters at the programme prompt.

The exact destination address and full payload are not published. They must be established from the binary present in the current lab instance.

#### Failed Attempt and Stack Alignment

The first attempt redirected execution to the beginning of the additional function. Its messages printed, but the process subsequently failed with a segmentation fault during the shell-launching stage.

This was important because the printed messages indicated that the intended function had been reached. The failure was therefore investigated as a problem occurring after control flow had been redirected, rather than as evidence that the overflow offset was necessarily wrong.

The recorded diagnosis was an x86-64 stack-alignment issue. Entering a function through a redirected return can produce different stack alignment from entering it through a normal function call. Library instructions such as `movaps` require appropriate alignment and can fault when that requirement is not met.

The successful adjustment bypassed the additional function's initial `push rbp` instruction, using an entry point one byte beyond the original address. This corrected the stack-alignment problem in this particular binary. The exact adjusted address remains redacted.

The record does not include a complete debugger transcript, so the alignment explanation is the recorded diagnosis rather than a separately reproduced instruction-level trace.

#### Obtaining the Second User's Shell

The payload generator was combined with `cat` to keep standard input available for the shell spawned by the binary. The recorded command structure was:

```bash
(python3 -c '<REDACTED>'; cat) | ./hacktheworld
```

Keeping the pipe open prevented standard input from ending immediately after the generated input was consumed.

The resulting shell was associated with the second user account. The username and UID are withheld. For subsequent testing, `id` is a suitable example command for checking the current account and effective privileges rather than relying solely on the appearance of a shell prompt.

#### Flag 2 - Discovered Second

**Execution environment: target shell, second user.**

The second flag was recovered from the second user's home directory:

```bash
cat '/home/<REDACTED>/flag.txt'
```

The recorded flag value was:

```text
<REDACTED>
```

**Result:** Flag 2 recovered. The second user's home directory also contained hidden files that provided a lead for the final privilege-escalation stage.

### Flag 3 - Scheduled Archive Operation and Root Privilege Escalation

#### Investigating Hidden Files

**Execution environment: target shell, second user.**

The second user's home directory contained a hidden shell script and a separate empty, world-writable configuration file. Their exact names are withheld because they identify challenge-specific artefacts.

The hidden script was the more relevant finding. It contained logic to compile a C programme capable of launching a shell with the invoking user's privileges, followed by cleanup operations. The cleanup referred to filenames resembling GNU tar checkpoint options.

For repeatability, examples of useful inspection commands at this stage are:

```bash
ls -la '/home/<REDACTED>/'
cat '/home/<REDACTED>/<REDACTED>'
```

These examples represent the filesystem inspection described in the record. The actual path must be discovered on the target. The original listing and complete script contents are not reproduced.

The cleanup behaviour suggested a relationship between the hidden script and an archive operation. Rather than executing the script directly as the current user, the investigation moved to scheduled tasks to determine whether a privileged process could invoke it.

#### Inspecting the System Crontab

The system crontab contained a job running once per minute as root. The crontab can be inspected using the following example:

```bash
cat /etc/crontab
```

The relevant recorded entry, with the account name and archive filename redacted, was:

```cron
*/1 * * * * root cd /home/<REDACTED> && tar -zcf /var/backups/<REDACTED>.tgz *
```

The command changed into a user-writable home directory and archived its visible contents using an unqualified `*` wildcard.

Shell wildcard expansion takes place before `tar` receives its arguments. A filename beginning with a hyphen can therefore be presented to `tar` as an option rather than as an ordinary file operand. The security consequence in this lab was amplified by the fact that the scheduled command ran as root.

The checkpoint-related cleanup operations found in the hidden script were consistent with the way the cron command handled filenames.

#### Exploiting Unsafe Wildcard Expansion

Two specially named files were created in the second user's home directory. Their names were constructed to be interpreted as tar checkpoint arguments when the scheduled archive operation expanded the wildcard.

The recorded options involved `--checkpoint` and `--checkpoint-action`. The exact filenames and command-execution argument are redacted, as they form the working challenge payload.

The operation relied on three conditions:

1. The second user could create files in the directory being archived.
2. The root-owned cron job expanded an unqualified wildcard without separating options from file operands.
3. The archive utility supported checkpoint actions capable of invoking a command.

At the next scheduled run, the archive operation invoked the hidden script with root privileges. The script compiled a root-owned SUID shell binary inside a hidden staging directory, then removed the injected filenames and itself as part of its cleanup logic.

The newly created binary appeared within the recorded one-minute scheduling interval. Its relevant ownership and permissions were:

```text
-rwsr-xr-x 1 root root <REDACTED>
```

The exact staging path and complete injection commands are withheld. No independently written custom C programme is documented for this stage; the recorded compilation was performed by the script already present on the target.

#### Obtaining and Confirming Root Access

The session was still operating through the pipe established during the binary-exploitation stage. The recorded approach used the shell's `exec` built-in to replace the current shell with the staged executable rather than starting an additional shell competing for standard input:

```bash
exec '<REDACTED>'
```

The recorded outcome was a shell with UID 0 (`root`). An example command for verifying the resulting identity is:

```bash
id
```

The original complete identity output was not included in the available lab record, so additional group memberships are not asserted here.

#### Flag 3 - Discovered Third

**Execution environment: target root shell.**

With root access established, the final flag was recovered:

```bash
cat /root/flag.txt
```

The final flag value was:

```text
<REDACTED>
```

**Result:** Flag 3 recovered. All three recorded challenge objectives were completed in discovery order.

## Full Attack Chain Recap

### 1. VPN and Hostname Preparation

Configured `anonymousplayground.thm` in the local Kali hosts file, checked the route through `tun0` and confirmed target reachability.

### 2. Service Discovery

Used RustScan and Nmap to identify SSH on port 22 and Apache HTTP on port 80. The web service provided an initial investigation path because no SSH credentials were available.

### 3. Web Enumeration and Information Disclosure

Fingerprinted the application, enumerated web resources and identified a hidden directory disclosed through `robots.txt`. Access to that directory appeared to be restricted.

### 4. Cookie Manipulation

Inspected the HTTP response headers and identified the `access` cookie. Changing its value altered the application's authorisation response and exposed an encoded credential string.

### 5. Credential Decoding

Examined the pair-based alphabetical transformation and created `decode.py` to reconstruct the credential components. Successful authentication confirmed the usefulness of the decoded result.

### 6. Initial SSH Access and Flag 1

Authenticated to the SSH service and recovered the first user's flag. A root-owned SUID executable and accompanying note indicated the next area of investigation.

### 7. Binary Analysis

Used radare2 to identify an unchecked `gets()` call, a 64-byte stack buffer and a separate function that changed the process UID before launching a shell.

### 8. Overflow and Stack-Alignment Troubleshooting

Calculated the return-address offset and prepared binary input using Python. The first attempt reached the intended function but failed during shell creation. Adjusting the function entry resolved the recorded alignment problem.

### 9. Second User Access and Flag 2

Maintained standard input for the spawned shell and recovered the second user's flag. Hidden files in the account's home directory indicated a possible scheduled-task weakness.

### 10. Cron and Archive Configuration

Identified a root cron job that archived user-controlled filenames using an unsafe wildcard. The hidden script's cleanup operations provided evidence linking it to tar checkpoint handling.

### 11. Root Privilege Escalation

Used crafted filenames to influence the privileged archive operation. The scheduled job invoked the hidden script, which created a root-owned SUID executable. The current shell was replaced with that executable to obtain root access.

### 12. Final Objective

Confirmed root identity and recovered the third flag from `/root/flag.txt`.

The three flag discoveries are summarised below. All values were bare hashes rather than `THM{....}` flags.

| Discovery order | Access level | Flag value |
| --- | --- | --- |
| 1 | First SSH user | `<REDACTED>` |
| 2 | Second user | `<REDACTED>` |
| 3 | Root | `<REDACTED>` |

## Key Lessons

- **Enumeration should guide the attack path.** The discovery of SSH did not establish a way to authenticate. Investigating HTTP first provided the credentials required for initial access.
- **A client-controlled cookie cannot establish authorisation by itself.** Access restrictions must be checked by the server against trusted identity and permission information.
- **`robots.txt` is not an access-control mechanism.** Disallowing crawler access does not stop a user from requesting a resource directly.
- **Recognising an encoding pattern can be more useful than trying random decoders.** The pair-based alphabetical relationship provided a structured way to recover the credentials.
- **SUID permissions require investigation, not assumptions.** A root-owned executable may change its privileges before launching another programme, as happened during the second account transition.
- **Unsafe input functions remain a serious risk.** `gets()` cannot enforce the size of the destination buffer and is unsuitable for safe input handling.
- **Failed exploitation attempts can provide useful evidence.** Reaching the intended function before a crash helped narrow the investigation to stack alignment rather than restarting the analysis from scratch.
- **Shell input handling matters.** A pipe closing or multiple shells sharing standard input can affect an otherwise successful exploitation attempt.
- **Scheduled tasks must be examined in context.** A routine archive operation became a privilege-escalation path because root executed it against user-controlled filenames.
- **Record the reason for each decision.** Knowing why a command was executed is more valuable when revisiting a room than retaining a list of commands without their associated findings.

## Remediation Notes

### Web Application Authorisation

- Enforce authentication and authorisation on the server for every restricted resource.
- Do not trust unsigned client-controlled access-state cookies as evidence of permission.
- Use server-managed sessions or appropriately validated tokens, with authorisation decisions based on trusted account information.
- Configure relevant cookie security attributes to protect session data in transit and reduce exposure to browser-side threats. These attributes do not replace server-side authorisation.

### Information Disclosure and Credential Protection

- Do not use `robots.txt` to conceal sensitive application resources. Protect them with access controls regardless of whether their paths are publicly visible.
- Remove credential material from unauthorised web responses, even when it has been encoded.
- Do not use custom reversible encoding as a substitute for cryptographic protection.
- Store authentication passwords using an appropriate salted password-hashing algorithm and rotate any credentials that have been exposed.
- Apply appropriate access controls and key management to secrets that genuinely need to be recovered in plaintext.

### Memory Safety and SUID Executables

- Replace `gets()` with a bounded input operation, such as `fgets()`, and ensure that the destination buffer size and input validation are handled correctly.
- Remove unnecessary SUID permissions and run executables with the least privileges required.
- Eliminate unnecessary shell-launching functionality from privileged programmes.
- Apply compiler and linker hardening, including stack protection, position-independent execution and non-executable stack protections where supported.
- Review privilege-dropping logic and verify that a programme cannot unintentionally retain elevated privileges or launch a shell under another account.
- Restrict unnecessary debugging and compilation tools in sensitive production environments where appropriate. Their removal is defence in depth, not a substitute for fixing the vulnerable executable.

### Scheduled Tasks and Archive Operations

- Avoid running archive jobs as root unless elevated privileges are genuinely required.
- Do not pass an unqualified wildcard from an untrusted directory to a utility that interprets hyphen-prefixed operands as options.
- Use explicit option termination with `--`, safe path handling or a trusted file manifest as appropriate to the archive implementation.
- Ensure scheduled scripts, their configuration and executable dependencies are owned by trusted accounts and cannot be altered by unprivileged users.
- Keep privileged execution paths and temporary build locations separate from user-writable staging areas.
- Monitor the creation of unexpected root-owned SUID executables and review scheduled-task activity for anomalous behaviour.

### Operational Hygiene

- Review `/etc/hosts` regularly, removing stale room mappings whilst preserving essential system and unrelated entries.
- Record the target allocation, local hostname and `tun0` address at the start of each lab session.
- Maintain separate working directories for each challenge and retain scan output, command history and relevant diagnostic evidence.
- Clearly distinguish Kali commands from commands executed in each remote shell.
- Verify the current identity and privileges at each account transition.
- Redact credentials, decoded values, exact challenge-specific payloads and flags before publishing.

## Disclaimer

This writeup is intended solely for education, training and documentation of an authorised TryHackMe lab.

All tools, commands, payloads and post-exploitation techniques described here were used within a controlled environment provided by TryHackMe. Permission to interact with the target was granted by the platform owner and operator as part of the room.

The tools and methods documented in this walkthrough represent one successful approach. They are not the only possible techniques, and alternative tools or workflows may produce the same result.

Never test, scan, exploit or access a system without clear and explicit authorisation from its owner.

---
[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://buymeacoffee.com/v4l1k4hn)  

**Powered on ☕ made with ❤️ by [V4L1K4HN](https://tryhackme.com/p/V4L1K4HN)**  
⭐ If this project is useful, consider starring it on GitHub.
