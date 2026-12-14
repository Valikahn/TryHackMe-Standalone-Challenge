# Message to Garcia Challenge

![Banner](./../IMAGES/messagetogarcia_img.png?raw=true)

**Category:** *Standalone Challenge* | **Section:** *[TryHackMe Challenges](https://tryhackme.com/challenges)* | **Challenge:** *[Message to Garcia](https://tryhackme.com/room/messagetogarcia)*

> [!IMPORTANT]
> **Working writeup notice:** The lab record dated **14 December 2026** documents a successful recovery of the challenge flag. The underlying terminal evidence and TryHackMe submission status have not been independently verified.
>
> **Spoiler warning:** This writeup documents the attack chain. Cryptographic keys, sensitive file contents, exact challenge-specific payloads, answers and flag codes have been intentionally redacted.
>
> **Please note:** The assessment was performed from my own Kali Linux VM running in VMware Workstation, connected to the TryHackMe VPN. The allocated IP addresses are not published.
>
> The following placeholders are used throughout:
>
> - `<TARGET_IP>` represents the IP address allocated to the target machine.
> - `<TUN0_IP>` represents the IP address assigned to the Kali Linux `tun0` interface.
> - `<REDACTED>` represents credentials, account names, cryptographic keys, sensitive file contents, challenge-specific paths, exact payloads, answers or other direct giveaways.
> - `THM{....}` represents a redacted TryHackMe flag.
>
> **Licence:** Unless otherwise stated, all writeups and documentation in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Any original scripts or code snippets are provided under the [MIT Licence](https://opensource.org/license/mit/).

## About TryHackMe

This writeup acknowledges the work of the TryHackMe team and the wider cyber security community in providing practical learning environments for aspiring security professionals.

[TryHackMe](https://tryhackme.com/) provides hands-on cyber security training across penetration testing, networking, web application security and defensive security. Its controlled lab environments allow learners to investigate vulnerabilities and develop practical skills within an authorised scope.

## Lab Summary

Message to Garcia is a standalone Linux-based web application challenge concerned with secure file transfer, encryption and key management. The recorded difficulty was Medium.

The application presented a secure file transfer interface, a Backup System and a Resource Fetcher. The objective was to investigate the web application's security weaknesses and use the information recovered to complete a cryptographic challenge.

The principal vulnerability was Server-Side Request Forgery (SSRF), which permitted local file disclosure. Access to application source code exposed the cryptographic implementation and sensitive values associated with message validation. The challenge was completed at the application level without needing to establish an SSH session or a remote shell, according to the lab record.

The successful attack chain involved:

1. Confirming VPN connectivity, routing and hostname resolution.
2. Identifying SSH and two HTTP services using RustScan and Nmap.
3. Fingerprinting the web application and enumerating its available endpoints.
4. Investigating the Backup System and Resource Fetcher functionality.
5. Confirming SSRF and local text-file disclosure.
6. Reviewing disclosed application and cryptographic source code.
7. Identifying insecure key storage and the expected message validation behaviour.
8. Preparing an encrypted message locally using the recovered information.
9. Correcting session handling during submission and recovering the flag.

Recorded lab details:

```text
Target IP: <TARGET_IP>
Kali tun0 IP: <TUN0_IP>
Local hostname: messagetogarcia.thm
Attacker environment: Kali Linux (VMware Workstation)
Connection method: TryHackMe VPN
Target platform: Ubuntu Linux (as indicated by service fingerprints)
```

The hostname was configured in the local Kali VM's `/etc/hosts` file:

```bash
echo "<TARGET_IP> messagetogarcia.thm" | sudo tee -a /etc/hosts
```

VPN connectivity, routing and hostname resolution were checked using:

```bash
ip -br address show tun0
ip route get <TARGET_IP>
getent hosts messagetogarcia.thm
ping -c 4 messagetogarcia.thm
```

The lab record states that traffic was routed through `tun0`, the hostname resolved to the allocated target address and all four ICMP echo requests received replies with 0% packet loss.

> [!TIP]
>
> When using a personal Kali Linux VM, `/etc/hosts` is particularly important. Some TryHackMe rooms rely on virtual hosts, hostname-based routing, redirects or application behaviour that can differ when the application is accessed directly by IP address.
>
> Over time, the hosts file can become cluttered with entries from previous challenges. Keep it clear, tidy and focused on the current room, whilst retaining essential localhost, system and unrelated required entries. Stale or duplicate mappings can cause otherwise correct requests to reach the wrong machine.

As general local VM maintenance, the file can be reviewed with:

```bash
cat /etc/hosts
```

Remove obsolete challenge mappings carefully, then add the currently allocated `<TARGET_IP>` and confirm the result using `getent hosts messagetogarcia.thm`. If the machine is restarted or reallocated with a different address, update the mapping accordingly. This advice applies to the attacking VM, not the target's system configuration.

## Tools Used

The principal tools and utilities recorded during the challenge were:

- `ip`, `getent` and `ping` - checking VPN addressing, routing, hostname resolution and target connectivity.
- RustScan and Nmap - TCP port discovery, service detection and default script enumeration.
- WhatWeb - identifying web server and application technologies.
- Dirsearch, Gobuster, FFUF and Feroxbuster - discovering web directories, files and application endpoints.
- cURL - inspecting HTTP responses, interacting with the application, submitting files and preserving HTTP session cookies.
- Python 3 and the `cryptography` library - handling the Fernet encryption operation locally.

### Custom Python Script

The lab record identifies one custom script, `encrypt_msg.py`, created on the Kali VM. Its purpose was to reproduce the application's encryption operation for the expected message. It generated a local encrypted file called `message.enc`.

The relevant script inputs and output were:

| Item | Purpose |
|---|---|
| Encryption key | Recovered application key, redacted as `<REDACTED>` |
| Plaintext message | Expected message, redacted as `<REDACTED>` |
| Cryptographic implementation | Identified encryption mechanism, redacted as `<REDACTED>` |
| `message.enc` | Encrypted output file |

The script source, encryption type and sensitive inputs are not reproduced to avoid disclosing challenge answers. The recorded workflow depended on matching the application's cryptographic implementation and the expected UTF-8 byte representation of the message.

Click [HERE](https://github.com/Valikahn/TryHackMe-Standalone-Challenge#tools-commonly-used) to return to the repository README. The `Tools Commonly Used` section provides links to commonly used utilities.

## Initial Enumeration

### Port and Service Discovery

A TCP port scan was performed from the Kali VM using RustScan with Nmap service and script enumeration:

```bash
rustscan -b 500 -a messagetogarcia.thm -- -sC -sV -Pn
```

The principal results recorded were:

```text
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.11 (Ubuntu Linux; protocol 2.0)
80/tcp   open  http    nginx 1.24.0 (Ubuntu)
5000/tcp open  http    Werkzeug httpd 3.1.3 (Python 3.12.3)
```

Both HTTP services reported the page title:

```text
SFTP | Home
```

The results indicated that nginx was fronting a Python web application, with Werkzeug also exposed directly on port 5000. SSH was available, but the web application provided the relevant functionality for the challenge objective. A service version alone was not evidence of a vulnerability.

### Web Technology Identification

WhatWeb was used to fingerprint the application. The recorded findings identified nginx and Ubuntu Linux, consistent with the earlier service enumeration. The original WhatWeb command and raw output were not retained in the supplied lab record.

### Directory and File Enumeration

Several content-discovery utilities were used to investigate the web application. The recorded commands were:

```bash
dirsearch -u http://messagetogarcia.thm/
```

```bash
gobuster dir -u http://messagetogarcia.thm/ -w /usr/share/wordlists/dirb/big.txt
```

```bash
ffuf -u 'http://messagetogarcia.thm/FUZZ' -w /usr/share/wordlists/dirb/big.txt -fc 404 -e .php,.txt,.html,.py
```

```bash
feroxbuster -u http://messagetogarcia.thm/ -w /usr/share/wordlists/dirb/big.txt -x php,txt,html,py
```

The combined enumeration results identified the following application endpoints:

| Endpoint | HTTP status | Recorded functionality |
| --- | --- | --- |
| `/backup` | 200 | Backup System with file upload and custom filenames |
| `/fetch` | 200 | Resource Fetcher accepting a URL |
| `/upload` | 405 | Message validation endpoint accepting POST requests |
| `/status` | 200 | SFTP server status page |
| `/start` | 302 | Service start functionality with redirect |
| `/stop` | 302 | Service stop functionality with redirect |
| `/success` | 302 | Success page protected by application session state |

The `405 Method Not Allowed` response did not establish that the upload functionality was unavailable. Instead, it indicated that the requested HTTP method was not supported. The redirects also warranted interpretation rather than being treated as missing resources.

### Manual Application Inspection

Inspection of the homepage HTML revealed navigation links, an upload form and a description of the challenge objectives. These objectives involved web vulnerability investigation, access to sensitive server resources and completion of a cryptographic task.

Two areas attracted particular attention:

- The Backup System, because it exposed file upload functionality with custom filenames.
- The Resource Fetcher, because it accepted a user-controlled URL for server-side processing.

The application description suggested a cryptographic objective rather than an operating-system privilege escalation exercise. This helped keep the investigation focused on the web application's trust boundaries.

## Exploits

### 1. Server-Side Request Forgery and Local File Disclosure

The Resource Fetcher exposed through `/fetch` accepted user-supplied URLs. Testing established that the application also accepted local file references using the `file://` scheme.

The recorded response returned the contents of a Linux system file. This confirmed that the application was processing the reference on the server and returning local data to the client rather than restricting requests to approved remote resources.

The exact test values and returned account information have been redacted:

```text
Local file reference: <REDACTED>
Returned contents: <REDACTED>
```

This was evidence of an SSRF weakness with a local file disclosure consequence. The demonstrated impact was access to readable text files, not arbitrary command execution.

### 2. Process Information Disclosure

Further investigation of readable process information exposed details of the application's execution environment. The disclosed information included a virtual environment path and the command used to launch the Python application.

The application directory could therefore be identified from actual returned information instead of guessed paths. The exact filesystem location and process references are redacted.

A limitation was also identified: the file reader operated in text mode, and attempts to read binary data resulted in a Unicode error. Consequently, the demonstrated read capability should not be described as unrestricted access to every file regardless of permissions or format.

### 3. Application Source Code Disclosure

The local file disclosure weakness allowed the application source to be inspected. The principal application file was `app.py`.

The source review established that:

- The upload functionality accepted `.gpg` and `.enc` files for validation.
- Uploaded content was stored temporarily, decrypted and compared with an expected message.
- The resource-fetching implementation lacked adequate URL validation.
- Successful message validation established session state and redirected the user to `/success`.

The exact source path and source contents are not reproduced.

#### Backup System Investigation

The Backup System initially appeared to be another possible avenue for file-handling vulnerabilities. Source inspection identified the use of `secure_filename()` and an absolute-path containment check.

These controls indicated that the application attempted to restrict uploaded filenames and their destination. No successful directory traversal through the backup functionality was recorded. The presence of these controls should not be interpreted as a comprehensive security assessment of the backup system.

The Resource Fetcher remained the confirmed route through which local application information had been disclosed.

### 4. Cryptographic Implementation and Key Disclosure

Review of a second Python source file, `functions.py`, revealed the cryptographic implementation used by the application.

The source code established the encryption type and the implementation used by the application. This was determined by reviewing the cryptographic operations and their associated configuration rather than relying on the description provided by the web interface. The encryption type, library and algorithm details are intentionally withheld because they could disclose a challenge answer.

The significant findings were:

| Finding | Security significance |
| --- | --- |
| Encryption type | Identified through source code review; answer redacted as `<REDACTED>`. |
| Hard-coded key | Disclosure of source code compromised the key material. |
| Expected plaintext | The message required by the validator was exposed. |
| Cryptographic implementation | Source review established how the application processed encrypted content. Specific details are withheld. |

The recovered values are intentionally withheld:

```text
Encryption type: <REDACTED>
Encryption key: <REDACTED>
Expected plaintext: <REDACTED>
```

The weakness was not a demonstrated break of the underlying cryptographic implementation. It was the exposure of the key and validation data through insecure application design and local file disclosure.

### 5. Local Encrypted Message Preparation

The custom `encrypt_msg.py` script was prepared on the Kali VM to reproduce the application's encryption behaviour. Its recorded output was `message.enc`.

The expected message contained non-ASCII characters. The lab record notes that their UTF-8 representation needed to match the server's expected bytes, illustrating that equivalent-looking text does not always have an identical byte representation.

The reported output file size was 213 bytes. This is retained as a recorded observation rather than a separately verified terminal result. The full script, exact plaintext and key are intentionally omitted.

### 6. Upload Validation and HTTP Session Handling

The encrypted file was submitted to the application's upload-validation workflow. The initial request did not display a useful result, prompting further investigation of how the application handled HTTP redirects and session cookies.

The application used Flask session state to retain the outcome of successful message validation. The original cURL request did not preserve that state through the redirect sequence. The recorded successful submission used cURL cookie persistence and redirect handling.

The relevant options were:

| Option | Purpose |
| --- | --- |
| `-c` | Save received cookies to a cookie jar. |
| `-b` | Load cookies for subsequent requests. |
| `-L` | Follow HTTP redirects. |

The exact submission request and cookie contents are omitted. The important diagnostic distinction was that an apparently empty response did not necessarily indicate failed message validation. HTTP session handling needed to be considered before changing the cryptographic preparation.

### 7. Final Objective and Flag Recovery

After session handling was corrected, the application displayed the recorded success response:

```text
Mission Accomplished!
THM{....}
```

The lab record states that the encrypted message was accepted and that the challenge flag was recovered from the application. No separate confirmation of flag submission or room completion on the TryHackMe website was retained in the supplied record.

No remote shell or privilege escalation was required for the recorded application-level outcome.

## Full Attack Chain Recap

### 1. VPN and Hostname Preparation

The Kali VM was connected to the TryHackMe VPN. The local hostname `messagetogarcia.thm` resolved to `<TARGET_IP>`, and connectivity checks confirmed routing through the tunnel associated with `<TUN0_IP>`.

### 2. Service Discovery

RustScan and Nmap identified TCP ports 22, 80 and 5000. The two HTTP services presented the same application title, directing attention towards the web application.

### 3. Web Content Discovery

WhatWeb and multiple directory enumeration utilities identified the application technologies and relevant endpoints, including the Resource Fetcher, Backup System and upload-validation functionality.

### 4. Local File Disclosure

The Resource Fetcher accepted local file references, confirming SSRF with readable local text-file disclosure.

### 5. Process and Source Information

Disclosed process information identified the application's location. Review of the recovered source established the message-validation behaviour and the limitations of the backup filename-handling route.

### 6. Insecure Key Management

Review of the cryptographic source established the encryption type and exposed both the encryption key and expected message. The encryption type, implementation and recovered values remain `<REDACTED>`.

### 7. Encrypted Message Preparation

A local Python script generated `message.enc` using the recovered information and the application's cryptographic implementation.

### 8. Submission and Session Troubleshooting

The first submission did not produce a useful visible response. The recorded issue was addressed by preserving the application session across HTTP redirects.

### 9. Flag Recovery

The application returned its success message and the challenge flag:

```text
THM{....}
```

The flag recovery was reported in the lab record. Website submission status was not separately recorded.

## Key Lessons

Message to Garcia demonstrated several important penetration-testing and defensive-security lessons:

- Confirm VPN routing, hostname resolution and connectivity before troubleshooting application behaviour.
- Keep `/etc/hosts` tidy when using a personal Kali Linux VM for TryHackMe challenges.
- Service fingerprints and version numbers guide enumeration but do not prove exploitability.
- An HTTP `405` or `302` response can indicate existing functionality rather than an unavailable endpoint.
- Server-side URL retrieval must restrict both destinations and supported schemes.
- A local file disclosure vulnerability can expose process information, source code and cryptographic secrets without providing command execution.
- File permissions and supported data formats limit the demonstrated impact of a file-reading primitive.
- Source code can reveal a different security design from the one described by an application's interface.
- Authenticated encryption cannot protect data when the underlying secret key is exposed.
- Exact byte representation matters when an application compares decrypted content against an expected message.
- HTTP session state and redirects must be considered when diagnosing apparently unsuccessful submissions.
- Security controls identified through source review should be distinguished from controls exhaustively tested in practice.
- Public writeups should explain how findings were established without exposing challenge answers, cryptographic secrets, exact payloads, flag values or details that indirectly reveal those answers.

The central lesson was that the cryptographic component did not need to be broken. The application exposed the information on which its security depended. The combination of unrestricted resource retrieval and hard-coded sensitive values undermined the message-validation process despite its use of authenticated encryption.

## Remediation Notes

The following are recommendations arising from the recorded findings. They are not changes applied to the TryHackMe target.

### Server-Side Request Forgery Prevention

- Restrict URL schemes to explicitly required protocols and reject local file references.
- Prefer server-defined resource identifiers over accepting unrestricted URLs from users.
- Enforce an allowlist of approved destinations and validate resolved addresses before connecting.
- Revalidate redirect destinations and enforce controls against DNS rebinding and unexpected address changes.
- Restrict unnecessary outbound connectivity through network-level controls.
- Apply response-size limits, connection timeouts and appropriate error handling.

### Application Isolation and File Access

- Run externally accessible services under dedicated, minimally privileged accounts.
- Restrict the resource-fetching component's access to local files and process information.
- Separate retrieval functionality from cryptographic and message-validation services where practical.
- Prevent sensitive application source and configuration files from being returned to clients.
- Avoid treating filesystem obscurity or non-standard directory names as security controls.

### Cryptographic Key Management

- Remove hard-coded cryptographic keys from application source and version control.
- Use a dedicated secrets-management mechanism with narrowly scoped access permissions.
- Rotate any keys that have been exposed or are suspected of compromise.
- Separate cryptographic operations from untrusted resource-fetching functionality.
- Ensure that encryption keys, plaintext secrets and authentication material do not appear in application responses or diagnostic logs.

### Message Validation and Session Security

- Avoid relying solely on possession of an encrypted copy of a fixed expected message as proof of authorisation.
- Use independently enforced authentication and authorisation for sensitive operations.
- Where appropriate, store only a suitable verifier rather than an expected plaintext secret; recognise that low-entropy values still require protection against guessing.
- Apply rate limits and monitor repeated validation attempts.
- Protect session cookies using appropriate attributes, secure transport and properly managed session-signing keys.
- Ensure protected endpoints enforce authorisation server-side rather than relying only on redirects.

### File Upload and Backup Security

- Validate file content and structure rather than relying exclusively on extensions.
- Retain filename sanitisation and canonical destination containment checks.
- Enforce upload size limits and isolate temporary file processing.
- Remove temporary uploads when processing has completed, including on error paths.
- Test path-handling controls separately rather than assuming that a source-level check eliminates every bypass.

### Logging and Operational Hygiene

- Remove diagnostic output containing decrypted messages or other sensitive values.
- Log validation outcomes and security-relevant events without recording secrets.
- Keep local challenge host mappings current and maintain separate working directories for lab evidence.
- Protect local cookie jars and recovered cryptographic artefacts, and remove them when no longer needed.
- Verify findings against observed responses and distinguish unsuccessful tests from confirmed vulnerabilities.
- Redact sensitive values, challenge answers and exact flags before publishing lab documentation. Review technical descriptions for indirect disclosures as well.

## Disclaimer

This writeup is intended solely for education, training and documentation of an authorised TryHackMe lab.

All tools, commands, payloads and post-exploitation techniques described here were used within a controlled environment provided by TryHackMe. Permission to interact with the target was granted by the platform owner and operator as part of the room.

The tools and methods documented in this walkthrough represent one successful approach. They are not the only possible techniques, and alternative tools or workflows may produce the same result.

Never test, scan, exploit or access a system without clear and explicit authorisation from its owner.

---
[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://buymeacoffee.com/v4l1k4hn)  

**Powered on ☕ made with ❤️ by [V4L1K4HN](https://tryhackme.com/p/V4L1K4HN)**  
⭐ If this project is useful, consider starring it on GitHub.
