# Brains Challenge

![Banner](./../IMAGES/brains_img.png?raw=true)

**Category:** *Standalone Challenge* | **Section:** *[TryHackMe Challenges](https://tryhackme.com/challenges)* | **Challenge:** *[Brains](https://tryhackme.com/room/brains)*

> [!IMPORTANT]
>
> **Working writeup notice:** This was a working and verified writeup at the time of writing on **10 December 2026**.
>
> **Spoiler warning:** This writeup documents the offensive and defensive investigation. Exact flags, credentials, account names, plugin identifiers, package names and other sensitive challenge-specific values have been redacted.
>
> **Please note:** Two separate target machines were dynamically allocated by TryHackMe. The assessment was performed from my own Kali Linux VM hosted in VMware Workstation, using the TryHackMe VPN.
>
> The following placeholders are used throughout:
>
> - `<TARGET_IP>` represents the IP address allocated to the currently deployed target machine. The Red and Blue Team machines have different addresses.
> - `<TUN0_IP>` represents the IP address assigned to the Kali Linux `tun0` interface.
> - `<REDACTED>` represents credentials, account names, exact exploit values, sensitive file contents or other challenge giveaways.
> - `THM{....}` represents a redacted TryHackMe flag.
>
> **License:** Unless otherwise stated, all writeups and documentation in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Any original scripts or code snippets are provided under the [MIT Licence](https://opensource.org/license/mit/).

## About TryHackMe

This writeup was made possible by the hard work of the TryHackMe team and the wider cyber security community, who continue to create practical and engaging learning environments for aspiring security professionals.

[TryHackMe](https://tryhackme.com/) is an online cyber security training platform that provides hands-on labs covering penetration testing, networking, web application security, vulnerability analysis, incident response and defensive security. Its rooms allow learners to develop practical technical skills within controlled and authorised environments.

## Lab Summary

Brains is a Purple Team challenge from the TryHackMe Hackathon. The room combines the exploitation of a vulnerable continuous integration server with the investigation of historical attacker activity on a separate machine using Splunk Enterprise.

The Red Team objective was to identify the vulnerable application, confirm an authentication bypass, establish remote code execution and retrieve the flag from the user's home directory.

The Blue Team objective was to investigate historical Linux authentication logs, Debian package installation records and TeamCity application audit logs to identify evidence of the compromise.

The successful approach involved:

1. Confirming VPN connectivity, routing and local hostname resolution.
2. Enumerating exposed TCP services using Nmap and RustScan.
3. Identifying the TeamCity application and its exact version.
4. Confirming an unauthenticated REST API access vulnerability.
5. Establishing remote code execution in the authorised Red Team machine using a third-party proof of concept.
6. Identifying the remote execution context and recovering the user flag.
7. Deploying the separate Blue Team machine and accessing Splunk Enterprise.
8. Identifying a backdoor Linux user through authentication logs.
9. Identifying a suspicious package through Debian package management logs.
10. Identifying the uploaded plugin through TeamCity application audit records.

Confirmed lab details:

```text
Red Team target IP: <TARGET_IP>
Blue Team target IP: <TARGET_IP>
Kali tun0 IP: <TUN0_IP>
Attacker working directory: /root/VK/
Challenge working directory: /root/VK/brains/
Local hostname: brains.thm
Local shell privileges: root
```

### VPN and Hostname Preparation

The first target was added to the Kali VM's local hosts file:

```bash
echo "<TARGET_IP> brains.thm" | sudo tee -a /etc/hosts
```

VPN routing, the tunnel address, hostname resolution and connectivity were verified:

```bash
ip route get <TARGET_IP>
ip -br address show tun0
getent hosts brains.thm
ping -c 4 brains.thm
```

The routing result showed that traffic to the target was leaving through `tun0`:

```text
<TARGET_IP> via <REDACTED> dev tun0 src <TUN0_IP> uid 0
```

All four ICMP requests received replies, with no packet loss. This confirmed basic connectivity before any service enumeration was performed.

The challenge-specific working directory was used to keep the downloaded proof of concept and associated files separate from other rooms:

```bash
mkdir -p /root/VK/brains/ && cd /root/VK/brains/
```

> [!TIP]
>
> When using your own Kali Linux VM, the `/etc/hosts` file is especially important during TryHackMe challenges. Many rooms depend on hostname-based routing, virtual hosts, redirects, certificates, cookies or application logic that may not work correctly when the expected hostname is missing.
>
> Over time, `/etc/hosts` can become cluttered with entries from previous rooms. It is advantageous to keep the file clear, tidy and focused on the challenge currently being worked on.
>
> This is particularly important in Brains because the Red and Blue Team machines use different target addresses while sharing the same locally configured hostname. Duplicate or stale mappings can result in requests being sent to the wrong machine.
>
> A neglected hosts file eventually becomes DNS spaghetti - technically functional, but increasingly difficult to trust.

The file can be reviewed with:

```bash
cat /etc/hosts
```

When switching machines, review and replace the old `brains.thm` mapping rather than continually appending entries. A safe manual approach is:

```bash
sudo nano /etc/hosts
```

Retain unrelated system entries and ensure that `brains.thm` maps only to the currently allocated `<TARGET_IP>`. Repeat the routing, hostname and connectivity checks after making the change.

## Tools Used

The principal tools and utilities used during the challenge were:

- `ip`, `getent` and `ping` for VPN routing, hostname resolution and connectivity checks.
- Nmap and RustScan for TCP port discovery, service detection and default script enumeration.
- WhatWeb for web application fingerprinting.
- Dirsearch and Gobuster for web content discovery.
- cURL for inspecting HTTP responses, application version information and REST API behaviour.
- Git for obtaining a third-party proof of concept.
- Python 3 for dependency verification and the controlled proof-of-concept exercise.
- `grep` for filtering HTML and reviewing Python import statements.
- Firefox for accessing Splunk Enterprise.
- Splunk Search Processing Language (SPL) for searching and correlating historical security events.
- Standard Linux utilities including `ls`, `whoami`, `pwd` and `cat` for execution-context and file inspection.

Click [HERE](https://github.com/Valikahn/TryHackMe-Standalone-Challenge#tools-commonly-used) to return to the repository README. The `Tools Commonly Used` section contains links to tools used throughout the pathway.

## Initial Enumeration

### Port and Service Discovery

Nmap was initially used to scan the complete TCP port range:

```bash
nmap -sC -sV -p- -T4 brains.thm -oN /root/VK/brains-nmap.txt
```

The `-sC` option enabled default scripts, `-sV` performed service version detection and `-p-` instructed Nmap to examine all 65,535 TCP ports. The output was saved locally for review.

RustScan was then used to independently confirm the exposed services:

```bash
rustscan -a brains.thm --ulimit 5000 -- -sC -sV -Pn
```

A focused RustScan scan was also performed against the four discovered ports:

```bash
rustscan -a brains.thm -p 22,80,38069,50000 --ulimit 5000 -- -sC -sV -Pn
```

Both tools identified the following services:

| Port | State | Service | Version or observation |
| --- | --- | --- | --- |
| 22/TCP | Open | SSH | OpenSSH 8.2p1 Ubuntu 4ubuntu0.11 |
| 80/TCP | Open | HTTP | Apache httpd 2.4.41 (Ubuntu) |
| 38069/TCP | Open | Java RMI | Exact version not established |
| 50000/TCP | Open | HTTP | Apache Tomcat; redirects to `/login.html` |

The additional Java RMI service was recorded, but it was not required for the successful attack. SSH was not immediately useful because no applicable operating system credentials had been recovered.

### Web Technology Identification - Port 80

WhatWeb was used against the primary HTTP service:

```bash
whatweb -a 3 brains.thm/
```

The result included:

```text
HTTP status: 200 OK
Server: Apache/2.4.41 (Ubuntu)
Page title: Maintenance
```

The application appeared to be a maintenance page, so directory enumeration was performed to establish whether additional content was available.

```bash
dirsearch -u brains.thm/
```

```bash
gobuster dir -u http://brains.thm/ \
  -w /usr/share/wordlists/dirb/big.txt \
  -H "User-Agent: Mozilla/1.0"
```

The principal results were:

```text
/index.php       200 OK
/server-status   403 Forbidden
/.htaccess       403 Forbidden
/.htpasswd       403 Forbidden
```

A `403 Forbidden` response indicated that the resource was not accessible through the tested request. No useful foothold was established through port 80.

### Web Technology Identification - Port 50000

WhatWeb was then directed at the secondary HTTP service:

```bash
whatweb -a 3 brains.thm:50000
```

The result exposed the following indicators:

```text
HTTP status: 401 Unauthorized
Uncommon header: teamcity-node-id
Authentication realm: TeamCity
```

These indicators identified the application as JetBrains TeamCity, a continuous integration and build server.

### Web Content Discovery - TeamCity

Gobuster and Dirsearch were used to cross-check the available application routes:

```bash
gobuster dir -u http://brains.thm:50000 -w /usr/share/wordlists/dirb/big.txt -H "User-Agent: Mozilla/1.0"
```

```bash
dirsearch -u brains.thm:50000
```

The results included administrative, API, build, plugin and project-related routes. Most returned redirects to `/login.html`, while `/login.html` itself returned `200 OK`.

This demonstrated that the application was reachable and that normal requests to many routes required authentication. Directory discovery alone did not establish that those routes could be accessed without authorisation.

### TeamCity Version Identification

The login page HTML was inspected for application and version information:

```bash
curl -sSL http://brains.thm:50000/login.html | grep -iE 'TeamCity|version|build'
```

The important portion of the returned HTML identified:

```text
Application: JetBrains TeamCity
Version: 2023.11.3
Build: 147512
```

The exact version was significant because it falls within the affected range of CVE-2024-27198 and CVE-2024-27199. The investigation focused on CVE-2024-27198, which was subsequently confirmed through application behaviour rather than version information alone.

## Exploits

### Task 1 - Red: Exploit the Server!

#### CVE-2024-27198 - Authentication Bypass

CVE-2024-27198 is an authentication bypass vulnerability affecting vulnerable TeamCity On-Premises installations. It can allow unauthenticated requests to reach protected application endpoints.

A manual HTTP request was used to test whether the protected server-information REST endpoint could be accessed without credentials. The exact bypass request is intentionally redacted:

```bash
curl -i 'http://brains.thm:50000/<REDACTED>'
```

The response returned:

```text
HTTP/1.1 200
TeamCity-Node-Id: MAIN_SERVER
Content-Type: application/xml;charset=ISO-8859-1
```

The XML response identified the same TeamCity version and build number and included links to protected application resources such as projects, users, builds and agents.

The successful unauthenticated response confirmed the authentication bypass. At this point, remote operating system command execution had not yet been demonstrated.

#### Proof-of-Concept Preparation

A third-party Python proof of concept for CVE-2024-27198 was obtained using Git and stored in a dedicated subdirectory under `/root/VK/brains/`.

The repository contained a Python source file and a `README.md`, but no `requirements.txt` file. Its contents were listed and the Python import statements were inspected before execution:

```bash
ls -lah
```

```bash
grep -nE '^[[:space:]]*(import|from)[[:space:]]' CVE-2024-27198-RCE.py
```

The third-party dependencies were identified as `urllib3`, `requests` and `faker`. Their availability was verified without executing the proof of concept:

```bash
python3 -c "import urllib3, requests, faker; print('[+] All required Python dependencies are installed.')"
```

The check completed successfully:

```text
[+] All required Python dependencies are installed.
```

No additional Python packages were required. The import check confirmed dependency availability; it did not constitute a complete security review of the downloaded source code.

> [!NOTE]
>
> Downloaded proof-of-concept code should be reviewed before execution, particularly when the local Kali shell is running as root. Dependency checks alone do not establish that third-party code is safe.

#### Remote Code Execution

The proof of concept was executed against the TeamCity service within the authorised Red Team lab. The exact exploit invocation and generated access details have been withheld from this public writeup.

The tool reported successful creation of a TeamCity administrative account, identified the target operating system as Linux and indicated that its direct debug-process execution route was unavailable in the detected version.

It instead used TeamCity's plugin functionality. Following confirmation at the tool's interactive prompt, the tool reported successful plugin upload, loading and activation, followed by the availability of a remote command interface.

Selected output, with all generated identifiers and credentials redacted:

```text
[+] User added successfully, username: <REDACTED>, password: <REDACTED>, user ID: <REDACTED>
[+] The target operating system version is linux
[+] Plugin <REDACTED> was successfully uploaded
[+] Successfully load plugin <REDACTED>
[+] Plugin <REDACTED> was successfully activated
command >
```

This was a state-changing operation in the Red Team machine: an administrative application account and a plugin were created. They must not be confused with the historical attacker artefacts in the separate Blue Team machine.

#### Execution Context and User Flag - Question 1

The remote execution context was checked using the existing command interface:

```text
command > whoami
<REDACTED>
command > pwd
/opt/teamcity/TeamCity/bin
```

The output confirmed execution as a non-root Linux account. Listing the working directory showed TeamCity application binaries and supporting files, corroborating the execution context.

The identified user's home directory was inspected:

```bash
ls -lah /home/<REDACTED>/
```

The listing revealed `flag.txt`, owned by the current user and readable without privilege escalation:

```text
-rw-rw-r-- 1 <REDACTED> <REDACTED> 38 Jul 2 2024 flag.txt
```

The flag was then read from the user's home directory. The exact account path and flag value are redacted:

```text
Question 1 - Content of flag.txt: THM{....}
```

The Red Team objective was achieved without escalating to root. No further privilege escalation was needed for this room.

### Task 2 - Blue: Let's Investigate

#### Deploying the Separate Investigation Machine

The Blue Team task required a second virtual machine. The existing local hostname `brains.thm` was mapped to the newly allocated `<TARGET_IP>` and the VPN routing and connectivity checks were repeated:

```bash
ip route get <TARGET_IP>
ip -br address show tun0
getent hosts brains.thm
ping -c 4 brains.thm
```

All four ICMP requests received replies and the route used `tun0` with `<TUN0_IP>` as its source address.

Splunk Enterprise was accessed from Firefox using:

```text
http://brains.thm:8000
```

The application was already accessible as an authenticated administrator. No login credential needed to be entered during the observed browser session.

The **Search & Reporting** application was opened and the time range was set to **All time**. This was important because the historical incident occurred in July 2024, not on the date of the lab assessment.

#### Backdoor User Identification - Question 2

The first investigation focused on Linux user account creation. The following SPL query was executed:

```spl
index=* "new user"
```

The search returned six events across Linux authentication logs and TeamCity activity logs. The Linux `useradd` event was particularly useful because it identified the username, UID, GID, home directory and shell associated with the new account.

The suspicious record had the following structure:

```text
Jul 4 22:32:37 brains useradd[<REDACTED>]: new user: name=<REDACTED>, UID=1001, GID=1001, home=/home/<REDACTED>, shell=/bin/bash, from=/dev/pts/0
```

| Field | Evidence |
| --- | --- |
| Host | `brains` |
| Source | `/var/log/auth.log` |
| Source type | `auth_logs` |
| Process | `useradd` |
| Date | 4 July 2024 |
| Time | 22:32:37 |
| UID and GID | 1001 |
| Login shell | `/bin/bash` |

The presence of a dedicated home directory and an interactive Bash shell distinguished the suspicious account from a system service account that used `/usr/sbin/nologin`.

```text
Question 2 - Name of the backdoor user: <REDACTED>
```

The log confirmed account creation. Its intended use as a backdoor was consistent with the challenge context, but actual subsequent login activity was not independently established.

#### Suspicious Package Identification - Question 3

With the compromise date established, the next investigation focused on Debian package management logs. The search was restricted to the relevant day to exclude unrelated package activity:

```spl
index=* source="/var/log/dpkg.log" "installed" earliest=07/04/2024:00:00:00 latest=07/05/2024:00:00:00
```

Two events were returned, both associated with the same package:

```text
2024-07-04 22:58:25 status installed <REDACTED>:amd64 1.0
2024-07-04 22:58:25 status half-installed <REDACTED>:amd64 1.0
```

| Field | Evidence |
| --- | --- |
| Source | `/var/log/dpkg.log` |
| Source type | `packages` |
| Date | 4 July 2024 |
| Time | 22:58:25 |
| Architecture | `amd64` |
| Version | `1.0` |
| Final recorded status | Installed |

The `half-installed` and `installed` events represented package state transitions rather than two different packages. The installed event was recorded 25 minutes and 48 seconds after the suspicious Linux account was created.

```text
Question 3 - Name of the malicious-looking package: <REDACTED>
```

The package installation was confirmed by the logs. Its precise functionality, origin and any associated data collection were not independently established.

#### TeamCity Plugin Identification - Question 4

The final question required the investigation of TeamCity application audit activity. The following SPL query retrieved application events from the day of the incident:

```spl
index=* source="/opt/teamcity/TeamCity/logs/teamcity-activities.log" earliest=07/04/2024:00:00:00 latest=07/05/2024:00:00:00
```

The search returned ten events, including application user creation, plugin upload, shutdown and startup activity.

The significant record was a `plugin_uploaded` audit event at 22:08:31.921 on 4 July 2024. It identified the plugin, the TeamCity account responsible for the upload and the destination archive path.

```text
Event: plugin_uploaded
Plugin: <REDACTED>
TeamCity user ID: <REDACTED>
Destination: /home/<REDACTED>/.BuildServer/plugins/<REDACTED>.zip
```

| Field | Evidence |
| --- | --- |
| Host | `brains` |
| Source | `/opt/teamcity/TeamCity/logs/teamcity-activities.log` |
| Source type | `teamcity_activities` |
| Date | 4 July 2024 |
| Time | 22:08:31.921 |
| Audit action | `plugin_uploaded` |

The upload took place approximately 22 seconds after the corresponding TeamCity account was created. The event established the name of the plugin archive and its association with that account. The audit record itself confirms upload; it does not independently establish what the plugin executed.

```text
Question 4 - Name of the installed plugin: <REDACTED>
```

This was the final answer recovered during the challenge.

### Decoding and Data Transformation

No Base64, hexadecimal, encrypted token, cipher text or other encoded challenge value required manual decoding during Brains.

The TeamCity login page was inspected as HTML and the REST API response was returned as XML. Both were directly readable text formats. Splunk presented searchable log records without requiring a separate decoding procedure.

### Custom Scripts

No custom Python, Bash or other scripts were created during this challenge. The Python proof of concept was third-party code obtained using Git, not a script developed during the assessment.

Its relevant purpose was to demonstrate the consequences of the authentication bypass and establish a remote execution context within the vulnerable lab. No complete copy of the source code, generated plugin or web shell is included here.

## Full Attack Chain Recap

### 1. VPN and Hostname Preparation

The target and Kali `tun0` addresses were confirmed. The hostname `brains.thm` was mapped to the currently allocated `<TARGET_IP>` in `/etc/hosts`.

### 2. TCP Service Discovery

Nmap and RustScan confirmed four open TCP ports, including SSH, Apache HTTP, Java RMI and the secondary HTTP service on port 50000.

### 3. Web Application Enumeration

WhatWeb, Gobuster and Dirsearch identified a maintenance page on port 80 and a TeamCity application on port 50000. The maintenance page did not provide the successful attack path.

### 4. Version Identification

The TeamCity login page disclosed version `2023.11.3`, build `147512`, establishing a candidate vulnerability for further investigation.

### 5. Authentication Bypass Validation

A protected REST API endpoint returned HTTP `200` and server information without authentication. This confirmed CVE-2024-27198 behaviour on the deployed Red Team machine.

### 6. Proof-of-Concept Preparation and Execution

The Python dependencies were confirmed to be available. The controlled proof-of-concept exercise resulted in application administrator creation and plugin deployment, providing a remote command interface.

### 7. User Context and Flag Recovery

Remote commands established the operating system execution context and identified the user's home directory. The first answer was recovered without root privileges:

```text
THM{....}
```

### 8. Blue Team Machine Preparation

The separate investigation machine was deployed, the local hostname mapping was updated and VPN connectivity was verified again. Splunk Enterprise was opened on port 8000.

### 9. Authentication Log Investigation

Linux `useradd` activity in `/var/log/auth.log` identified the historical backdoor account:

```text
<REDACTED>
```

### 10. Package Installation Investigation

The Debian package management logs identified the suspicious package and its successful installation state:

```text
<REDACTED>
```

### 11. TeamCity Audit Investigation

The `plugin_uploaded` event in `teamcity-activities.log` identified the historical plugin archive:

```text
<REDACTED>
```

### 12. Historical Incident Timeline

The following chronology was reconstructed from the Blue Team log records. It is presented in event-time order, which differs from the order in which the answers were discovered. All timestamps are reproduced as displayed in the logs; no additional timezone conversion was performed.

| Date | Time | Observed activity |
| --- | --- | --- |
| 4 July 2024 | 22:08:09 | TeamCity application account created |
| 4 July 2024 | 22:08:31 | Plugin archive uploaded by the newly created account |
| 4 July 2024 | 22:16:12 | Additional TeamCity application account created |
| 4 July 2024 | 22:32:37 | Suspicious Linux user account created |
| 4 July 2024 | 22:58:25 | Suspicious Debian package installed |
| 4 July 2024 | 23:08:47 | TeamCity Spring components began shutting down |
| 4 July 2024 | 23:20:25 | TeamCity server startup recorded |
| 4 July 2024 | 23:34:16 | Further TeamCity shutdown activity recorded |

The sequence supports the investigation of a compromise involving application account creation, plugin upload and subsequent operating system changes. The available events do not independently prove the causal relationship between every action or the reason for the later server shutdowns.

All four requested answers were recovered from the two lab machines. The exact values are deliberately withheld.

## Key Lessons

Brains demonstrated several useful penetration-testing and defensive-security lessons:

- Confirm VPN routing and hostname resolution before troubleshooting higher-level services.
- Keep `/etc/hosts` tidy when using a personal Kali Linux VM for TryHackMe rooms, particularly when changing target machines.
- Scan the full TCP port range rather than limiting discovery to commonly used service ports.
- Cross-check service discovery results where practical; different tools can provide complementary details.
- A maintenance page on the default HTTP port does not mean other web services are unavailable.
- Application login pages can disclose precise software versions and build numbers.
- A vulnerable version is not proof of successful exploitation; confirm the application behaviour independently.
- An authentication bypass in a build server can have consequences beyond access to its web interface.
- Plugin management functionality represents a sensitive application trust boundary.
- Dependency verification does not replace a complete review of third-party proof-of-concept code.
- Identify the actual remote execution context before considering privilege escalation.
- Stop escalating privileges once the authorised objective has been achieved.
- Keep newly generated Red Team artefacts separate from historical Blue Team evidence.
- Set an appropriate Splunk time range when investigating historical incidents.
- Linux authentication logs can distinguish interactive user creation from service account provisioning.
- Package management logs record installation state transitions, but do not prove that installed software is malicious.
- Application audit logs can connect an administrative account with a plugin upload.
- Correlating multiple log sources provides a more reliable incident chronology than relying on a single event.
- Distinguish directly observed evidence from conclusions about attacker intent, persistence or impact.

The most important lesson was the relationship between offensive and defensive security. The Red Team exercise demonstrated how an authentication bypass could lead to operating system command execution. The Blue Team investigation then demonstrated how application and operating system logs could be correlated to identify historical activity associated with a similar compromise.

## Remediation Notes

### TeamCity Vulnerability Management

- Upgrade affected TeamCity installations to a currently supported and patched release.
- Version `2023.11.4` addressed the two vulnerabilities identified during this assessment; it is a historical minimum fix for these specific CVEs, not a recommendation to remain on an outdated release.
- Maintain an inventory of TeamCity servers, agents, versions and exposed management interfaces.
- Establish an expedited patching process for critical vulnerabilities affecting authentication and authorisation.
- Restrict access to the TeamCity management interface through trusted networks or controlled administrative access paths.
- Do not rely on network restrictions or a web application firewall as substitutes for security updates.

### Application Account and Plugin Security

- Restrict administrative privileges to explicitly authorised personnel.
- Review recently created application accounts and unexpected role changes.
- Require strong authentication and multi-factor authentication where supported.
- Restrict plugin installation and activation to approved administrators.
- Maintain an inventory of authorised plugins and verify their provenance and integrity.
- Alert on unexpected plugin uploads, activation events and modifications to plugin storage directories.
- Investigate suspicious application accounts and plugins before removing them, preserving relevant evidence where appropriate.

### Linux Service Account Hardening

- Run TeamCity under a dedicated, least-privileged operating system account.
- Restrict write access to sensitive application directories and configuration files.
- Limit unnecessary sudo privileges and interactive access for service accounts.
- Monitor Linux account creation, group membership changes and SSH configuration changes.
- Review unexpected accounts with interactive shells and newly created home directories.
- Disable or remove unauthorised accounts as part of a coordinated incident response.

### Package Management Security

- Restrict software installation to authorised administrative processes.
- Use trusted and appropriately verified package repositories.
- Maintain an inventory of approved software and baseline installed packages.
- Monitor `/var/log/dpkg.log` and other package management records for unexpected installations.
- Preserve suspicious packages for controlled analysis before removal where incident response procedures require it.
- Do not treat a suspicious package name alone as definitive evidence of malicious behaviour.

### Security Monitoring and Incident Response

- Forward Linux authentication, package management and TeamCity audit logs to a central logging platform.
- Maintain sufficient log retention to investigate historical incidents.
- Synchronise system clocks and verify timestamp interpretation across log sources.
- Alert on rapid application account creation followed by unexpected plugin uploads.
- Correlate application administrative changes with operating system user creation and package installation events.
- Investigate unexpected server shutdowns and restarts alongside other security activity.
- If compromise is suspected, isolate affected systems as appropriate and preserve forensic evidence before remediation.
- Review exposed build secrets, access tokens, signing keys and deployment credentials. Rotate affected secrets following incident assessment.
- Rebuild compromised systems from trusted media where their integrity cannot be established.

### Operational Hygiene

- Keep `/etc/hosts` limited to active lab mappings and legitimate system entries.
- Replace stale mappings when moving between target machines.
- Maintain separate working directories and evidence records for each challenge.
- Record the target, hostname and VPN interface details at the beginning of each assessment.
- Review downloaded tools before execution, particularly when operating locally as root.
- Preserve relevant terminal output and log evidence while redacting sensitive values in public documentation.

## Disclaimer

This writeup is intended solely for education, training and documentation of an authorised TryHackMe lab.

All tools, commands, payloads and post-exploitation techniques described here were used within a controlled environment provided by TryHackMe. Permission to interact with the target was granted by the platform owner and operator as part of the room.

The tools and methods documented in this walkthrough represent one successful approach. They are not the only possible techniques, and alternative tools or workflows may produce the same result.

Never test, scan, exploit or access a system without clear and explicit authorisation from its owner.

---
[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://buymeacoffee.com/v4l1k4hn)  

**Powered on ☕ made with ❤️ by [V4L1K4HN](https://tryhackme.com/p/V4L1K4HN)**  
⭐ If this project is useful, consider starring it on GitHub.
