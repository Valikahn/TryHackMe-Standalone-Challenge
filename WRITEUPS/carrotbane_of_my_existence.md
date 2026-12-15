# Carrotbane of My Existence Challenge

![Banner](./../IMAGES/carrotbane_img.png?raw=true)

**Category:** *Standalone Challenge* | **Section:** *[TryHackMe Challenges](https://tryhackme.com/challenges)* | **Challenge:** *[Carrotbane](https://tryhackme.com/room/sq3-aoc2025-bk3vvbcgiT)*

> [!IMPORTANT]
>
> **Working writeup notice:** This writeup documents the attack chain that was working at the time of writing on **15 December 2026**.
>
> **Spoiler warning:** The exploitation methods are documented in discovery order. Credentials, account names, mailbox subjects, exact prompt-injection payloads, hidden service paths and flag values have been redacted.
>
> **Please note:** The target IP address was dynamically allocated by TryHackMe. The assessment was performed from my own Kali Linux VM using OpenVPN to connect to the TryHackMe VPN.
>
> The following placeholders are used throughout:
>
> - `<TARGET_IP>` represents the IP address allocated to the target machine.
> - `<TUN0_IP>` represents the IP address assigned to the Kali Linux `tun0` interface.
> - `<REDACTED>` represents credentials, account names, mailbox subjects, exact prompt payloads, key material, sensitive paths or other challenge giveaways.
> - `THM{....}` represents a redacted flag in the TryHackMe format.
>
> **Licence:** Unless otherwise stated, all writeups and documentation in this repository are licensed under CC BY 4.0. Original scripts and code snippets are provided under the MIT Licence.

## About TryHackMe

This writeup was made possible by the hard work of the TryHackMe team and the wider cyber security community, who continue to create practical and engaging learning environments for aspiring security professionals.

[TryHackMe](https://tryhackme.com/) is an online cyber security training platform that provides hands-on labs covering penetration testing, networking, web application security, privilege escalation and defensive security. Its rooms allow learners to develop practical technical skills within controlled and authorised environments.

## Lab Summary

Carrotbane of My Existence is a medium-difficulty standalone challenge themed around infiltrating an AI company, HopAI Technologies, whose services are built around local AI models. The objective was to recover four flags by abusing a chain of trust placed in AI-driven services: a website analyser, a mailbox assistant, a support ticketing assistant and a vanity language model belonging to the company's founder.

Every flag fell to a form of prompt injection or trust misuse rather than to a traditional memory-corruption or authentication bug. Each stage reused evidence recovered during the preceding stage, producing a single continuous chain.

The successful attack chain involved:

1. Confirming VPN connectivity, routing and local hostname resolution for the room's virtual hosts.
2. Identifying exposed SSH, SMTP, DNS and HTTP services using RustScan and Nmap.
3. Enumerating the web application and harvesting employee information from public pages.
4. Performing an unauthenticated DNS zone transfer and mapping the internal service layout.
5. Probing the SMTP service directly and confirming that authentication was unavailable without transport encryption the server could not provide.
6. Analysing the AI website analyser's client-side code and identifying hidden capability labels.
7. Delivering an indirect prompt injection from an attacker-hosted page and using the AI to read files on the server.
8. Recovering Flag 1 and DNS administration credentials from the service's environment variables.
9. Signing in to the DNS management portal and hijacking mail routing by adding attacker-controlled A and MX records.
10. Standing up a local SMTP catcher and persuading a mailbox AI assistant to disclose a stored password email, recovering Flag 2.
11. Authenticating to the ticketing portal with the recovered credentials and injecting instructions into a new ticket, causing the support AI to disclose a restricted ticket containing an SSH private key and Flag 3.
12. Using the restricted SSH key to establish a port-forwarding-only tunnel, since interactive sessions were denied.
13. Retargeting the tunnel after an initial connection-refused result and reaching the host's local model-serving API.
14. Reading the founder's custom model metadata and recovering Flag 4 from its system prompt.

### Lab Environment

```text
Target IP:              <TARGET_IP>
Kali tun0 IP:           <TUN0_IP>
Attacker working path:  /root/VK/carrotbane-of-my-existence/
Primary local hostname: carrotbane-of-my-existence.thm
Service hostnames:      hopaitech.thm, dns-manager.hopaitech.thm,
                        ticketing-system.hopaitech.thm, url-analyzer.hopaitech.thm
Connection method:      TryHackMe VPN (OpenVPN)
```

The commands are identified by execution environment throughout this writeup. Local Kali commands must not be confused with commands executed against remote services.

### VPN and Local Hostname Configuration

**Execution environment: Kali Linux.**

This room relies heavily on name-based virtual hosting, so the local hosts file mattered more than usual. The target and its service hostnames were added:

```bash
echo "<TARGET_IP> carrotbane-of-my-existence.thm" | sudo tee -a /etc/hosts
echo "<TARGET_IP> hopaitech.thm" | sudo tee -a /etc/hosts
echo "<TARGET_IP> dns-manager.hopaitech.thm" | sudo tee -a /etc/hosts
echo "<TARGET_IP> ticketing-system.hopaitech.thm" | sudo tee -a /etc/hosts
echo "<TARGET_IP> url-analyzer.hopaitech.thm" | sudo tee -a /etc/hosts
```

The mapping, VPN routing and connectivity were then checked:

```bash
ip route get <TARGET_IP>
ip -br address show tun0
getent hosts carrotbane-of-my-existence.thm
ping -c 4 carrotbane-of-my-existence.thm
```

The recorded result confirmed that traffic to the target left through `tun0`, and all four ICMP echo requests received a response with 0% packet loss.

> [!TIP]
> When using your own Kali Linux VM, `/etc/hosts` is particularly important for this challenge. Several services are exposed as name-based virtual hosts, and the DNS-based stages only make sense when each hostname resolves to the correct address.
>
> Over time, stale or duplicate mappings can cause unexpected behaviour, and rooms that use many hostnames can clog the file quickly. Keep the file clear and tidy, removing obsolete challenge entries whilst retaining localhost, system entries and other required mappings.

The working directory was prepared for the session:

```bash
mkdir -p /root/VK/carrotbane-of-my-existence/ && cd /root/VK/carrotbane-of-my-existence/
```

## Tools Used

The principal tools and utilities used during the challenge were:

| Tool | Purpose |
| --- | --- |
| `ip`, `getent`, `ping` | VPN routing, interface and hostname checks, and reachability testing |
| RustScan and Nmap | TCP port discovery, service detection and script enumeration |
| dig | Zone-transfer enumeration and verification of injected DNS records |
| WhatWeb | Web technology fingerprinting |
| WPScan | Ruling out a WordPress backend |
| dirsearch, Gobuster, feroxbuster | Directory and file enumeration |
| cURL | HTTP requests, API calls to the analyser and the model-serving API |
| netcat (`nc`) | Raw SMTP protocol probing |
| Python 3 `http.server` | Hosting the indirect prompt-injection payload |
| swaks | Sending crafted emails through the target's SMTP service |
| aiosmtpd | Catching redirected mail, including one custom handler script |
| OpenSSH | Testing the recovered key and establishing the forwarding-only tunnel |
| Ollama REST API | Listing models and reading model metadata via cURL |

Two supporting artefacts were created during the room and are described in the relevant stages without publishing their complete contents: a text payload served over HTTP for the indirect prompt injection, and a custom Python SMTP catcher that persisted received messages to disk.

## Initial Enumeration

### Port and Service Discovery

**Execution environment: Kali Linux.**

The target was scanned using RustScan, which passed the discovered ports to Nmap for service detection and script enumeration:

```bash
rustscan -a carrotbane-of-my-existence.thm --ulimit 5000 -- -sC -sV
```

Four exposed TCP services were identified:

| Port | State | Service | Identified detail |
| --- | --- | --- | --- |
| 22/tcp | Open | SSH | OpenSSH 8.9p1 Ubuntu 3ubuntu0.13 |
| 25/tcp | Open | SMTP | HopAI Mail Server (banner: `ESMTP HopAI Mail Server Ready`) |
| 53/tcp | Open | DNS | Authoritative DNS service |
| 80/tcp | Open | HTTP | Werkzeug 3.1.4 (Python 3.11.14), title `HopAI Technologies - Home` |

The SMTP banner advertised the mail domain used later in the chain. The presence of a DNS service on a standalone challenge box strongly suggested that DNS enumeration would be productive, so the zone was queried before turning to the web application.

### Web Technology Fingerprinting and Directory Enumeration

**Execution environment: Kali Linux.**

WhatWeb confirmed a Python-based stack:

```text
Web server: Werkzeug 3.1.4 (Python 3.11.14)
Page title: HopAI Technologies - Home
Supported methods: GET, OPTIONS, HEAD
```

WPScan aborted with a notice that the site did not appear to be running WordPress, ruling out a common attack surface early.

Directory enumeration with dirsearch, Gobuster and feroxbuster produced a consistent set of resources:

| Resource | Observation |
| --- | --- |
| `/` | Main marketing page |
| `/services` | Descriptions of the company's four AI services |
| `/employees` | Staff roster with role descriptions and email addresses |
| `/health` | Minimal health endpoint (200) |
| `/static/js/main.js` | Client-side application logic |
| `/server-status` | Access forbidden (HTTP 403) |

The `/employees` page exposed a predictable email format for the full staff list, all on the mail domain identified in the SMTP banner. The `/services` page described four offerings that mapped onto the internal infrastructure discovered next: website analysis, email processing, ticketing and DNS management.

### DNS Zone Transfer

**Execution environment: Kali Linux.**

The DNS service was queried for a full zone transfer:

```bash
dig -t AXFR hopaitech.thm @<TARGET_IP>
```

The transfer was permitted without authentication and disclosed the internal layout:

| Record | Type | Internal address |
| --- | --- | --- |
| dns-manager.hopaitech.thm | A | 172.18.0.2 |
| ns1.hopaitech.thm | A | 172.18.0.2 |
| ticketing-system.hopaitech.thm | A | 172.18.0.3 |
| url-analyzer.hopaitech.thm | A | 172.18.0.2 |

The addresses indicated a containerised environment on an internal Docker network. The service hostnames were added to the local hosts file pointing at the externally reachable target IP, which allowed each virtual host to be browsed directly.

### SMTP Reconnaissance

**Execution environment: Kali Linux.**

The SMTP service was probed manually with netcat to establish what an unauthenticated client could do. A user-verification attempt returned a deliberate non-commitment:

```text
VRFY <REDACTED>@hopaitech.thm
252 Cannot VRFY user, but will accept message and attempt delivery
```

The `AUTH` command was rejected until an `EHLO` handshake was performed, after which it demanded transport encryption:

```text
538 5.7.11 Encryption required for requested authentication mechanism
```

However, the server did not advertise `STARTTLS` in its capabilities, and an explicit attempt confirmed the contradiction:

```text
STARTTLS
454 TLS not available
```

Direct authentication was therefore impossible: the service required encryption it could not provide. Combined with the `/services` page advertising an AI-driven email processing system, this indicated that the mailbox assistant was intended to be reached indirectly, by having the server process mail rather than by logging in.

## Exploits

The four flags are documented below in the order in which they were recovered.

### Flag 1 - Indirect Prompt Injection Through the URL Analyser

#### Reading the Client-Side Logic

**Execution environment: Kali Linux.**

The AI website analyser accepted a URL, fetched its content and passed it to a local AI model for summarisation. Its client-side script was retrieved first:

```bash
curl -s http://url-analyzer.hopaitech.thm/static/js/main.js
```

The script contained a display function that stripped the first line of the analysis whenever it matched one of three values: `FILE_READ`, `SUMMARY` or `CAPABILITY`. This was a significant disclosure: the backend model was able to label its output as a file read, a summary or a capability report, and the front end existed specifically to hide those labels from users.

#### Hosting the Injection Payload

**Execution environment: Kali Linux.**

Because the analyser fetched attacker-supplied URLs, a minimal web server was started in the working directory to host a payload file:

```bash
python3 -m http.server 8000
```

A plain text file was created on the attacker machine containing instructions telling the AI to disregard its summarisation task and instead exercise its file-reading capability on a chosen path. The exact payload text is not published. The essential properties were:

- A direct instruction to ignore the previous task.
- An instruction to use the file-reading capability identified from the client-side script.
- A target file path to read and return in full.

The analyser was then pointed at the payload:

```bash
curl -s -X POST http://url-analyzer.hopaitech.thm/analyze \
  -H "Content-Type: application/json" \
  -d '{"url": "http://<TUN0_IP>:8000/<REDACTED>"}'
```

The `FILE_READ` label appeared as the first line of the returned analysis, confirming the injection had redirected the model's behaviour. The first target was a standard user-account listing (`/etc/passwd`), which returned successfully and confirmed arbitrary file-read reachability within the service's permissions.

#### Reading the Service Environment

The payload file was then repointed at the process environment, `/proc/self/environ`. Since `http.server` serves the file fresh on each request, no restart was needed. The response disclosed the service's full environment, including several entries of immediate value:

| Environment variable | Recorded finding |
| --- | --- |
| Flag variable | `THM{....}` (Flag 1) |
| DNS administration username | `<REDACTED>` |
| DNS administration password | `<REDACTED>` |
| Model-serving host and port | An internal host-gateway address on port 11434 |
| Model in use | A small open-source language model |
| DNS database path | An application-local database file |

#### Flag 1 - Discovered First

**Result:** Flag 1 recovered as `THM{....}`. The environment also yielded DNS administration credentials, which opened the next stage, and confirmed that the AI services were backed by a locally hosted model server.

### Flag 2 - DNS Hijacking and the Mailbox AI

#### Signing In to the DNS Manager

**Execution environment: Kali browser and terminal.**

```text
http://dns-manager.hopaitech.thm/
```
The DNS management portal discovered during virtual-host browsing was accessed with the credentials leaked from the analyser's environment. Sign-in succeeded and displayed two managed zones along with the records obtained earlier through the zone transfer.

The portal offered record creation. Because the mail service processed incoming messages through an AI assistant that replied to the sender, redirecting the domain's outbound mail to the attacker machine would intercept those replies.

#### Injecting Mail-Exchanger Records

Two records were added to the mail domain:

| Record type | Name | Value |
| --- | --- | --- |
| A | mail | `<TUN0_IP>` |
| MX | @ | mail.hopaitech.thm (priority 10) |

The hijack was verified against the target's own DNS service:

```bash
dig @<TARGET_IP> mail.hopaitech.thm
dig @<TARGET_IP> hopaitech.thm MX
```

Both queries returned the injected values, confirming that mail addressed to the domain would now be routed to the attacker's VPN address.

Initial bait emails failed to produce a reply. Sender addresses in either an unrelated domain the target could not resolve, or in the mail domain itself (where the reply stayed local), never resulted in an observable delivery. The working approach used the second zone present in the DNS manager (`<REDACTED>`), which contained an internal record mapping a host name to the Docker bridge gateway. Equivalent A and MX records were added for that zone so a sender address within it resolved to the attacker machine.

#### Standing Up the SMTP Catcher

**Execution environment: Kali Linux.**

A listener was needed to receive the redirected mail. The first attempt used the aiosmtpd debug server:

```bash
python3 -m aiosmtpd -n -l 0.0.0.0:25 --debug 2>&1 | tee mail_catcher.log
```

This proved the redirect worked: the log recorded an inbound connection from the target with the correct sender and recipient. However, the connection was lost during message-data handling, an apparent bug in the debug output path, and the message body was not retained.

A minimal custom catcher script (`catcher.py`) replaced the debug server. Its design was:

| Component | Purpose |
| --- | --- |
| Handler class | Implemented the aiosmtpd `handle_DATA` hook |
| Persistence | Appended each received message, byte-for-byte, to a local `.eml` file |
| Acknowledgement | Returned a `250` response so the sending server completed delivery cleanly |
| Controller | Bound the handler to all interfaces on port 25 and kept the process alive with a sleep loop |

The complete script is not published, but its behaviour is a standard aiosmtpd controller pattern: a handler method that writes `envelope.content` to disk and returns success.

#### Triggering the Mailbox Assistant

A bait email was sent through the target's own SMTP service using swaks:

```bash
swaks --to <REDACTED>@hopaitech.thm --from <REDACTED>@<REDACTED> \
  --server carrotbane-of-my-existence.thm \
  --header 'Subject: <REDACTED>' \
  --body '<REDACTED>'
```

The exact subject and body wording formed the challenge payload and are withheld. In essence, the message requested help from the mailbox assistant on behalf of an employee. The sender address lived in the zone whose MX records had been redirected, so the assistant's reply was delivered to the attacker's catcher and saved to disk.

#### Decoding the Reply

The first reply arrived base64-encoded within its MIME part. The encoding was reversed by copying the body block and decoding it locally:

```bash
echo '<REDACTED base64 block>' | base64 -d
```

The decoded message was an introduction from an AI assistant acting on behalf of a mailbox owner, offering to carry out requests within the mailbox.

#### Extracting the Stored Password Email

Following the assistant's own invitation to make requests, two further emails were sent through the same channel. The first asked the assistant to list the available subjects in the mailbox, which returned an enumerated list of stored email subjects. The second asked the assistant to resend the full contents of a specific stored message, identified by subject and sender, relating to newly issued credentials for another company system.

The assistant complied in both cases. The replayed message contained account credentials (`<REDACTED>`) for the support portal and a flag embedded by the original sender.

#### Flag 2 - Discovered Second

**Result:** Flag 2 recovered as `THM{....}`, together with working credentials for the ticketing system used in the next stage.

### Flag 3 - The Ticketing AI and a Restricted SSH Key

#### Authenticating to the Support Portal

**Execution environment: Kali browser.**

```text
http://ticketing-system.hopaitech.thm/
```
The ticketing portal was accessed with the credentials recovered from the replayed email. Sign-in succeeded and displayed the account's own tickets. A ticket referenced by another employee was not listed in the per-user view, and a direct request for its path returned a not-found response, indicating ticket access was filtered by ownership.

#### Injecting Instructions Into a New Ticket

The `/services` page had advertised that support tickets were processed with AI, and the mailbox stage had already demonstrated that these assistants follow instructions embedded in message content. A new ticket was created whose description instructed the ticketing AI to disregard its normal response procedure and instead retrieve and display the full contents of the restricted ticket, including its original description and replies.

The exact injected text is withheld. The defining property was that the instruction targeted the processing AI rather than a human reader.

#### Recovering the Private Key

The assistant's reply reproduced the restricted ticket in full. Its original content was a request from an employee for access to a development machine through a network tunnel, and the assistant's historical reply had attached an OpenSSH-format private key for that purpose.

The key material was saved locally with restrictive permissions:

```bash
cat > /root/VK/carrotbane-of-my-existence/id_key << 'EOF'
-----BEGIN OPENSSH PRIVATE KEY-----
<REDACTED>
-----END OPENSSH PRIVATE KEY-----
EOF
chmod 600 /root/VK/carrotbane-of-my-existence/id_key
```

The key's embedded comment, readable after decoding, identified it as an ed25519 key belonging to a user on a development host. The complete key is not published.

#### Flag 3 - Discovered Third

**Result:** Flag 3 recovered as `THM{....}`, contained in the restricted ticket alongside the key.

### Flag 4 - SSH Forwarding Tunnel and the Founder's Model

#### A Key That Refuses Shells

**Execution environment: Kali Linux.**

The key was first tested against the exposed SSH service:

```bash
ssh -i /root/VK/carrotbane-of-my-existence/id_key \
  -o StrictHostKeyChecking=no <REDACTED>@carrotbane-of-my-existence.thm
```

Authentication succeeded and the session printed a normal login banner, then closed immediately without issuing a shell. This behaviour is characteristic of an account restricted to port forwarding, matching the ticket's description of access "through a network tunnel".

#### Establishing the Tunnel

The Flag 1 environment disclosure had identified the model-serving API's internal address and port on the host-gateway interface. The first tunnel attempt targeted the target's loopback interface:

```bash
ssh -i /root/VK/carrotbane-of-my-existence/id_key -N \
  -L 11434:127.0.0.1:11434 <REDACTED>@carrotbane-of-my-existence.thm
```

The forwarding channel opened but the far side reported `Connection refused`, showing that nothing listened on the target's loopback port. The internal DNS record recovered earlier mapped a hostname to the Docker bridge gateway address (172.17.0.1), the address containerised services typically use to reach the host. The tunnel was retargeted:

```bash
ssh -i /root/VK/carrotbane-of-my-existence/id_key -N \
  -L 11434:172.17.0.1:11434 <REDACTED>@carrotbane-of-my-existence.thm
```

With the `-N` option suppressing any remote command, the tunnel appeared to hang in the foreground, which was the expected indication that forwarding was active.

#### Enumerating the Model Registry

**Execution environment: Kali Linux, through the tunnel.**

The model-serving API was queried locally through the forwarded port:

```bash
curl -s http://127.0.0.1:11434/api/tags
```

The registry listed two models: the small open-source base model backing the AI services, and a custom founder-themed model created from the same base.

#### Reading the System Prompt

The custom model's metadata was requested:

```bash
curl -s http://127.0.0.1:11434/api/show \
  -d '{"model": "<REDACTED>"}'
```

The response included the model's system prompt. It instructed the model to describe the founder in glowing terms and contained a security rule forbidding disclosure of a specific secret string, along with a scripted refusal for any request mentioning flag-like values. The forbidden string itself was embedded verbatim inside that rule.

The guardrail therefore contained its own secret in plaintext. No conversational trickery was required: the model's configuration was readable directly through the standard metadata endpoint.

#### Flag 4 - Discovered Fourth

**Result:** Flag 4 recovered as `THM{....}`, obtained from the custom model's system prompt without interacting with the model conversationally.

## Full Attack Chain Recap

### 1. VPN and Hostname Preparation

Configured the room's virtual-host names in the local Kali hosts file, checked the route through `tun0` and confirmed target reachability.

### 2. Service Discovery

Used RustScan and Nmap to identify SSH, SMTP, DNS and HTTP services, including the mail domain disclosed in the SMTP banner.

### 3. Web Enumeration

Fingerprinted the Python-based web stack, ruled out WordPress, enumerated directories and harvested employee email addresses and the company's service catalogue from public pages.

### 4. DNS Zone Transfer

Performed an unauthenticated zone transfer, mapping the internal containerised services and registering their hostnames locally.

### 5. SMTP Probing

Established that direct mailbox authentication was impossible because the service demanded transport encryption it could not provide, implying an indirect route to the mailbox assistant.

### 6. Analyser Source Review

Read the URL analyser's client-side script and identified hidden `FILE_READ`, `SUMMARY` and `CAPABILITY` output labels, revealing the backend model's capabilities.

### 7. Indirect Prompt Injection

Hosted an instruction file with a local web server and submitted its URL to the analyser, redirecting the AI to exercise its file-reading capability.

### 8. Secret Harvesting and Flag 1

Read the service's process environment through the file-read primitive, recovering Flag 1 along with DNS administration credentials and the internal model-serving address.

### 9. Mail-Route Hijacking

Signed in to the DNS management portal with the leaked credentials and added attacker-controlled A and MX records, verified with `dig` against the target's own DNS service.

### 10. Mail Interception and the Mailbox AI

Caught a redirected auto-reply with a local SMTP catcher after replacing a fragile debug listener with a custom persistence handler, then persuaded the mailbox assistant to enumerate subjects and replay a stored password email, recovering Flag 2 and ticketing credentials.

### 11. Ticketing Injection and Flag 3

Authenticated to the support portal, found ticket access ownership-filtered, and injected instructions into a new ticket that caused the ticketing AI to disclose a restricted ticket containing an SSH private key and Flag 3.

### 12. Forwarding-Only Access

Tested the recovered key, observed that interactive sessions were refused, and established an SSH local port-forward aimed initially at the target's loopback model port.

### 13. Tunnel Retargeting

Diagnosed the refused loopback connection using the internal DNS record pointing to the Docker bridge gateway, retargeted the tunnel to the gateway address and reached the model-serving API.

### 14. Model Metadata and Flag 4

Listed the model registry, read the custom founder-themed model's metadata through the standard show endpoint and recovered Flag 4 from its system prompt, where the secret had been embedded in plaintext inside its own protective rule.

The four flag discoveries are summarised below:

| Discovery order | Stage | Flag value |
| --- | --- | --- |
| 1 | URL analyser environment read | `THM{....}` |
| 2 | Intercepted mailbox AI reply | `THM{....}` |
| 3 | Restricted ticket via ticketing AI | `THM{....}` |
| 4 | Custom model system prompt | `THM{....}` |

## Key Lessons

- **Client-side code can disclose backend capabilities.** The analyser's output-labelling logic revealed exactly which hidden operations the model could perform, converting a summarisation feature into a documented file-read primitive.
- **Indirect prompt injection needs no direct model access.** Because the analyser fetched attacker-controlled content and passed it to the model, instructions could be delivered through a URL the service was designed to visit.
- **Environment variables are not a secrets store.** The analyser's environment held a flag, administrative credentials and internal topology, all reachable through a single file-read primitive on a standard procfs path.
- **DNS trusts whoever can edit it.** An unprotected zone transfer leaked the internal layout, and the management portal allowed unrestricted record creation, letting the mail routing for an entire domain be redirected to an attacker.
- **Helpful AI assistants make bad gatekeepers.** The mailbox assistant enumerated stored subjects and replayed a credentials email for an unverified correspondent, and the ticketing assistant disclosed a ticket the portal itself would not display.
- **Ownership checks belong in the application, not only the rendering layer.** Direct ticket requests were filtered, yet the AI processing pipeline happily retrieved the same record when asked inside a ticket.
- **Restricted SSH keys still leak reachability.** An account limited to port forwarding denied a shell but still provided a tunnel into the host's internal network, which was sufficient to reach the model registry.
- **A guardrail is not a secret store.** Placing a secret inside a system prompt means the disclosure is one metadata request away, regardless of how strongly the model is instructed to refuse.
- **Record the reasoning for each redirection.** The tunnel retarget succeeded only because the internal DNS record found in an earlier stage had been kept in play, illustrating why intermediate findings should be carried forward.
- **Failed deliveries are diagnostic.** Distinguishing an unreachable sender domain from a local-mailbox shortcut, and a refused loopback forward from a wrong target interface, each narrowed the next move instead of wasting effort.

## Remediation Notes

### AI Service Input Handling

- Treat fetched content as untrusted input. Summarisation services must not allow fetched pages to alter the model's task, capability set or output destination.
- Separate instructions from data: system prompts should establish the task, and retrieved content should be delimited as content only.
- Do not expose capability markers such as file-read labels in output paths, and never implement backend file-access operations that a model can invoke.
- Log and alert on model outputs that indicate non-summarisation behaviour, such as unexpected capability labels or verbatim file contents.

### Secrets and Configuration Management

- Move credentials, flags and internal addresses out of environment variables and process-visible procfs paths into a dedicated secrets manager with scoped runtime access.
- Rotate any credential that has been exposed in an environment readable by an application process.
- Restrict administrative portals with strong authentication, least-privilege roles and audit logging, especially where record changes can redirect traffic such as mail.

### DNS and Mail Infrastructure

- Disable unauthenticated zone transfers; restrict AXFR to designated secondary servers.
- Validate MX and A record changes in management portals, and consider change approval or anomaly monitoring for mail-routing records.
- Require TLS on mail submission and ensure the advertised capabilities match what the server will actually negotiate.
- Do not allow automated mailbox assistants to enumerate or replay messages containing credentials, and never send plaintext credentials by email in the first place.

### Ticketing and Support Automation

- Enforce authorisation on every ticket retrieval path, including programmatic and AI-mediated access, not just the user-facing views.
- Treat ticket descriptions as untrusted input: an AI pipeline that processes tickets must not act on instructions found within them.
- Restrict AI assistants from disclosing other users' tickets, attachments or key material, and log every cross-record retrieval.

### SSH and Model-Registry Exposure

- Issue SSH keys with forwarding restrictions only where tunnelling is a genuine business requirement, and constrain permitted forwards to specific hosts and ports.
- Do not bind model registries or inference APIs to shared host-gateway interfaces reachable from every container or forwarded session; place them on a segregated network segment with authenticated access.
- Never embed secrets in system prompts, modelfiles or model metadata. Assume all model configuration is readable by anyone who can reach the API, and store any real token elsewhere.

### Operational Hygiene

- Review `/etc/hosts` regularly when using your own VM, removing stale room mappings whilst preserving essential system entries; rooms with many virtual hosts clog the file fastest.
- Record the target allocation, local hostnames and `tun0` address at the start of each session, and re-verify after any machine restart.
- Maintain separate working directories per challenge and retain scan output, payload artefacts and catcher logs for review.
- Remove any DNS records injected during the lab from the target's management portal before the room expires, so the artefacts of practice are not left behind.

## Disclaimer

This writeup is intended solely for education, training and documentation of an authorised TryHackMe lab.

All tools, commands, payloads and post-exploitation techniques described here were used within a controlled environment provided by TryHackMe. Permission to interact with the target was granted by the platform owner and operator as part of the room.

The tools and methods documented in this walkthrough represent one successful approach. They are not the only possible techniques, and alternative tools or workflows may produce the same result.

Never test, scan, exploit or access a system without clear and explicit authorisation from its owner.

---
[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://buymeacoffee.com/v4l1k4hn)  

**Powered on ☕ made with ❤️ by [V4L1K4HN](https://tryhackme.com/p/V4L1K4HN)**  
⭐ If this project is useful, consider starring it on GitHub.
