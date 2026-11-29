# Phantom Fob Challenge

<!-- Banner placeholder: ![Banner](./../IMAGES/phantom_fob_img.png?raw=true) -->

**Category:** *Standalone Challenge* | **Section:** *[TryHackMe Challenges](https://tryhackme.com/challenges)* | **Challenge:** *[Phantom Fob](https://tryhackme.com/room/phantomfob)*

> [!IMPORTANT]
>
> **Working writeup notice:** This was a working and verified writeup at the time of writing on **29 November 2026**.
>
> **Spoiler warning:** This writeup documents the exploitation chain, although exact CAN identifiers associated with sensitive functions, command values, authentication material, payloads and flag codes have been redacted. Complete custom exploitation scripts are not included.
>
> **Please note:** The target IP address was dynamically allocated by TryHackMe. The assessment was performed from my own Kali Linux VM, hosted in VMware Workstation and connected to the TryHackMe VPN.
>
> The following placeholders are used throughout:
>
> - `<TARGET_IP>` represents the IP address allocated to the target machine.
> - `<TUN0_IP>` represents the IP address assigned to the Kali Linux `tun0` interface.
> - `<REDACTED>` represents sensitive CAN identifiers, command values, authentication details, payloads or other direct challenge giveaways.
> - `THM{....}` represents a redacted TryHackMe flag.
>
> **License:** Unless otherwise stated, all writeups and documentation in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Any original scripts or code snippets are provided under the [MIT Licence](https://opensource.org/license/mit/).

## About TryHackMe

This writeup was made possible by the hard work of the TryHackMe team and the wider cyber security community, who continue to create practical and engaging learning environments for aspiring security professionals.

[TryHackMe](https://tryhackme.com/) is an online cyber security training platform that provides hands-on labs covering penetration testing, networking, web application security, privilege escalation and defensive security. Its rooms allow learners to develop practical technical skills within controlled and authorised environments.

## Lab Summary

Phantom Fob is an automotive cyber security challenge based on a simulated Controller Area Network (CAN) bus. The room provides a vehicle instrument cluster and a limited key fob, allowing the learner to investigate the communication between simulated vehicle components.

**Room slogan:** The fob locks but won’t unlock. Codes change every second, forge the signal; don’t replay it.

The objective was to analyse CAN traffic, understand the changing authentication fields, demonstrate a weakness in the simulated message validation and recover the flag released by the vehicle dashboard. No physical vehicle was involved.

The successful attack chain involved:

1. Confirming VPN connectivity, routing and local hostname resolution.
2. Identifying the exposed TCP services with Nmap.
3. Accessing the simulated Instrument Cluster using Firefox.
4. Connecting to the virtual CAN service and observing raw frames.
5. Capturing normal traffic and comparing it with key fob activity.
6. Identifying the relevant CAN message types and examining the hexadecimal payloads.
7. Collecting controlled Lock and Horn samples and investigating the changing authentication fields.
8. Using custom Python analysis to check the observed relationships offline.
9. Validating automated live-frame capture and performing a controlled simulator test.
10. Completing the simulator command test and retrieving the flag from the Instrument Cluster.

Confirmed lab details used during the walkthrough:

```text
Target IP: <TARGET_IP>
Kali tun0 IP: <TUN0_IP>
Attacker working directory: /tmp/VK/
Local hostname: phantomfob.thm
```

The commands were executed as root in the Kali Linux VM. The target was added to the local hosts file:

```bash
echo "<TARGET_IP> phantomfob.thm" | sudo tee -a /etc/hosts
```

VPN routing, tunnel addressing, hostname resolution and connectivity were verified using:

```bash
ip route get <TARGET_IP>
ip -br address show tun0
getent hosts phantomfob.thm
ping -c 4 phantomfob.thm
```

The relevant route was:

```text
<TARGET_IP> via <REDACTED> dev tun0 src <TUN0_IP>
```

The tunnel interface was up, the hostname resolved to the correct target and all four ICMP echo requests received replies. No packet loss was observed.

> [!TIP]
>
> When using your own Kali Linux VM, the `/etc/hosts` file is especially important in TryHackMe challenges. Some rooms rely on hostname-based routing, virtual hosts, redirects, cookies, certificates or application logic that may not work correctly when the expected hostname is missing.
>
> Over time, `/etc/hosts` can become cluttered with entries from previous rooms. It is advantageous to keep the file clear, tidy and focused on the challenge currently being worked on. Duplicate or stale mappings can cause requests to reach the wrong target after a lab machine is restarted.
>
> A neglected hosts file eventually becomes DNS spaghetti - best avoided before troubleshooting anything more complicated.

The file can be reviewed with:

```bash
cat /etc/hosts
```

For housekeeping, back up the file before editing it and remove only obsolete lab mappings:

```bash
sudo cp /etc/hosts /etc/hosts.bak
sudo nano /etc/hosts
```

An old mapping for `phantomfob.thm` can then be removed manually, taking care to preserve localhost, IPv6 and other required system entries. Add the currently allocated `<TARGET_IP>` and repeat the hostname resolution check. These housekeeping commands are recommendations rather than additional actions required to recover the flag.

## Tools Used

The principal tools and utilities used during the challenge were:

- `ip`, `getent` and `ping` for VPN routing, local hostname resolution and connectivity checks.
- Nmap for TCP port discovery.
- Firefox for interacting with the simulated Instrument Cluster and key fob.
- Netcat (`nc`) for communicating with the virtual CAN service and observing frames.
- `printf`, `sleep` and `timeout` for managing capture sessions.
- `grep`, `awk`, `sort`, `uniq`, `tee` and `cat` for filtering, counting and preserving captured traffic.
- Python 3 for hexadecimal decoding, offline frame analysis and automated simulator testing.
- Python standard-library modules `socket`, `re`, `time` and `collections` for networking, parsing, timing and grouping records.

A separate `curl`, `sed` and `jq` event-monitoring pipeline was also proposed for observing dashboard events. No output from that pipeline was supplied in the final evidence, so the confirmed flag retrieval is attributed to the browser dashboard instead.

Click [HERE](https://github.com/Valikahn/TryHackMe-Standalone-Challenge#tools-commonly-used) to return to the repository README. The `Tools Commonly Used` section contains links to tools used throughout the pathway.

## Initial Enumeration

### Port and Service Discovery

A full TCP port scan was performed with Nmap:

```bash
nmap -Pn -p- --min-rate 4000 -T4 <TARGET_IP>
```

Three open ports were identified:

| Port | State | Initial Nmap service label |
| --- | --- | --- |
| 22/tcp | Open | ssh |
| 8080/tcp | Open | http-proxy |
| 29536/tcp | Open | unknown |

The remaining 65,532 TCP ports were reported closed. The scan completed in 9.13 seconds.

The initial scan did not perform version detection. The HTTP dashboard and virtual CAN service were subsequently identified through interaction. SSH was not required to complete this room.

### Instrument Cluster

The HTTP service was accessed in Firefox:

```bash
firefox http://phantomfob.thm:8080/
```

The dashboard showed vehicle speed, door status, immobiliser status, horn activity, CAN bus frame rate and the number of observed identifiers. The key fob offered Lock, Horn, Immobiliser Arm and Immobiliser Disarm controls, but no Unlock button.

The initial screenshot showed the doors locked, the immobiliser armed, approximately 372 frames per second and 11 observed identifiers. These were observations at a particular instant, not fixed properties of the simulator.

### Virtual CAN Service

The service on the additional TCP port was accessed using Netcat. It exposed a virtual CAN interface named `vcan0` through a socketcand-style text protocol.

A read-only monitoring session was established. The greeting and interface acknowledgement confirmed access, and raw frame monitoring produced a continuous stream of messages. The protocol-specific command sequence is omitted from this public writeup.

A typical captured frame had the following structure:

```text
< frame <REDACTED> <REDACTED> <REDACTED> >
```

Each record contained a CAN identifier, timestamp and hexadecimal payload. The continuous stream confirmed that the simulator was broadcasting messages even when no key fob button was pressed.

### Baseline Traffic Capture

The initial interactive session generated too much output to analyse comfortably. A timed capture was therefore saved to `baseline.txt` without interacting with the key fob.

The local capture was processed using standard Linux utilities:

```bash
grep -oE '< frame [0-9A-Fa-f]+' baseline.txt | awk '{print $3}' | sort | uniq -c | sort -nr
```

The command extracted the identifier from each frame, sorted the results, counted repeated identifiers and ordered them by frequency.

The baseline contained **4,065 frames across 11 unique CAN identifiers**. Several message types appeared hundreds of times, while other message types were broadcast much less frequently. Frequency alone was not sufficient to establish the function of each identifier.

### Comparing Normal and Button-Driven Traffic

A second capture, `buttons.txt`, was recorded whilst pressing the available key fob buttons. The same offline counting method was applied:

```bash
grep -oE '< frame [0-9A-Fa-f]+' buttons.txt | awk '{print $3}' | sort | uniq -c | sort -nr
```

The second capture contained 12 unique identifiers. One message type, absent from the baseline, appeared six times during button activity.

| Observation | Baseline | Button activity |
| --- | ---: | ---: |
| Unique identifiers | 11 | 12 |
| Newly observed identifier | 0 frames | 6 frames |

The new identifier became the main candidate for further investigation. The exact identifier has been redacted:

```text
Key fob CAN identifier: <REDACTED>
```

This comparison was particularly useful because identifiers and payload positions differed from those described in the external methodology reference. Values were therefore established from the live lab rather than assumed to be universal.

## Exploits

### Controlled Lock and Horn Captures

The candidate key fob messages were extracted from `buttons.txt`, alongside a periodically changing broadcast. The latter was observed approximately every 1.1 seconds.

Further captures isolated Lock and Horn activity. Two samples of each function were collected, allowing the payloads to be compared against known button actions rather than interpreting a mixed capture in isolation.

The investigation established that the key fob used an eight-byte payload containing both changing and fixed fields. The samples showed a sequence-like field, a field associated with the selected command and several other values whose behaviour required further investigation.

The challenge-specific identifiers, byte positions and command values are intentionally withheld:

| Recovered information | Result |
| --- | --- |
| Key fob identifier | `<REDACTED>` |
| Suspected status identifier | `<REDACTED>` |
| Periodic broadcast identifier | `<REDACTED>` |
| Lock command value | `<REDACTED>` |
| Horn command value | `<REDACTED>` |

The actual Unlock command value was not isolated individually during this assessment.

### Decoding and Data Transformation

The raw CAN payloads were displayed as hexadecimal strings. Python's `bytes.fromhex()` method was used to convert each string into its individual bytes for analysis.

A neutral example, unrelated to any captured challenge payload, illustrates the conversion:

```python
sample = bytes.fromhex("123456789abcdef0")
print(" ".join(f"{value:02X}" for value in sample))
```

Output:

```text
12 34 56 78 9A BC DE F0
```

This made it possible to examine changes at individual byte positions. Hexadecimal is a representation of binary data; converting it to bytes does not decrypt it.

A further capture named `rolling.txt` contained both the candidate key fob messages and periodic broadcasts, with their original ordering preserved. It was inspected with:

```bash
cat rolling.txt
```

Multiple button actions within a common broadcast interval made it possible to distinguish fields that changed between individual messages from fields that remained stable during the interval.

The offline analysis also investigated a bitwise exclusive OR (XOR) relationship. XOR compares individual bits and returns one when they differ. The Python operator is `^`; for example, using unrelated demonstration values:

```python
print(hex(0x12 ^ 0x34))
```

```text
0x26
```

The challenge-specific operands, byte positions, authentication calculation and recovered values are intentionally omitted:

```text
Observed authentication relationship: <REDACTED>
Recovered authentication values: <REDACTED>
```

No flag required Base64 decoding, password cracking or decryption. The flag was eventually displayed as text by the simulator.

### Offline Authentication Consistency Analysis

A custom Python 3 script was run directly from the terminal using a shell here-document. It read `rolling.txt`, parsed the frame records and grouped observations by broadcast interval. The script performed an offline consistency check on the changing fields without transmitting data to the target.

The analysis reported consistent results in all 19 evaluated groups:

```text
Broadcast groups analysed: 19
Consistent groups: 19
Inconsistent groups: 0
```

Some groups contained only one observed key fob frame; those groups cannot independently establish consistency between multiple frames. The groups containing several button messages provided stronger evidence for the observed relationship.

The results supported the working hypothesis but did not establish the exact algorithm used internally to generate every broadcast value. That distinction is important when reporting reverse-engineering findings.

### Automated Live Capture and Controlled Validation

A second Python here-document was used to validate automated capture of a live Lock message from the simulator. It established a connection, buffered incoming data, parsed complete frame records and exited once the selected button activity had been observed.

The confirmed terminal result was:

```text
[+] Lock frame captured: <REDACTED>
[+] Key fob identifier confirmed: <REDACTED>
[+] Command byte confirmed: <REDACTED>
```

A third custom Python script was subsequently used for a controlled Horn validation. The script performed a lab-only message reconstruction test using the previously analysed traffic. The actual reconstruction procedure, authentication calculation, transmission syntax and payload are redacted.

The terminal reported that a reconstructed frame had been transmitted. Transmission alone did not prove that the simulator had accepted it, so the Horn response was checked in Firefox. The Horn activated despite only the Lock button being pressed.

This confirmed that the observed weakness was exploitable within the simulator and was not simply a theoretical conclusion based on offline traffic analysis.

### Final Simulator Test and Flag Retrieval

The final custom Python script performed a command-space test in the isolated lab, using the results of the previous validation. The detailed testing logic, command values, authentication reconstruction and complete script have deliberately been excluded from this public writeup.

The final terminal output confirmed that the test completed:

```text
[+] Captured Lock frame: <REDACTED>
[*] Testing <REDACTED> command values
[+] All <REDACTED> command values transmitted
[+] Transmission time: 0.0010 seconds
[*] Check dashboard and flag monitoring terminal
```

The reported timing was the script's local transmission duration. It does not establish how long the target took to process the messages or whether it accepted every message.

The Instrument Cluster then displayed the following confirmation:

```text
FLAG RELEASED ON THE BUS
THM{....}
```

This was the single flag required by the room, independently retrieved from the running simulator. The actual flag value is intentionally withheld.

> [!NOTE]
>
> The final screenshot showed the doors in a locked state and the immobiliser disarmed. The flag release confirms that the challenge objective was achieved, but it does not prove that the doors remained unlocked after the test. The command-space test affected more than one simulated function, and the precise Unlock opcode was not isolated.

### Custom Scripts - Documentation Summary

The Python snippets were executed interactively using `python3 -` with shell here-documents. No standalone `.py` or `.sh` file was created or verified during the lab. The following descriptions document the four custom scripts in their actual execution order without publishing the complete code.

| Script | Input | Purpose | Observed result |
| --- | --- | --- | --- |
| Offline consistency analysis | `rolling.txt` | Parse hexadecimal messages, group observations and check field relationships | 19 consistent groups |
| Live frame observer | Simulator traffic | Validate automated identification and capture of Lock activity | Selected frame captured |
| Controlled Horn validation | Simulator traffic | Test the previously established message-validation weakness | Horn activation confirmed in Firefox |
| Final simulator test | Simulator traffic | Complete the lab objective using the established weakness | Flag displayed on dashboard |

The first script used `re` and `collections.defaultdict`; the remaining scripts used `socket`, `re` and `time`. Python's standard library was sufficient for the recorded workflow. No additional CAN-specific Python package was required.

## Full Attack Chain Recap

### 1. VPN and Hostname Preparation

The allocated target and `tun0` addresses were confirmed. The hostname `phantomfob.thm` was mapped to `<TARGET_IP>` in `/etc/hosts`. Routing, DNS-style local resolution and ICMP connectivity were verified before scanning.

### 2. Service Discovery

Nmap identified three open TCP ports. Further interaction established which services were relevant to the vehicle simulation. SSH was not needed.

### 3. Dashboard and Virtual CAN Access

Firefox provided the Instrument Cluster and available key fob controls. A Netcat monitoring session exposed the simulator's virtual CAN traffic. The missing Unlock button was confirmed visually.

### 4. Baseline Enumeration

Normal traffic was saved to `baseline.txt`. Offline processing counted 4,065 frames across 11 identifiers, establishing the background traffic pattern.

### 5. Button-Driven Traffic Comparison

A separate capture, `buttons.txt`, revealed an additional identifier associated with key fob activity. Controlled button captures then allowed messages to be compared by function.

### 6. Payload and Rolling Broadcast Analysis

Hexadecimal payloads were converted into bytes. A further chronological capture, `rolling.txt`, was used to distinguish fixed fields, changing fields and repeated values within broadcast intervals.

### 7. Offline Consistency Checking

A custom Python analysis script supported the proposed relationship between the observed fields in 19 broadcast groups. The broadcast generation algorithm itself was not fully recovered.

### 8. Live Capture and Controlled Validation

Automated observation of live button activity was verified. A subsequent simulator test activated the Horn, demonstrating that the weakness could be exercised in the authorised lab.

### 9. Final Objective

The final simulator test completed and the dashboard displayed the flag. This was the first and only flag retrieved from the running challenge instance:

```text
THM{....}
```

The flag release was verified visually. The final door state and individual Unlock opcode were not established as independent successful results.

## Key Lessons

Phantom Fob demonstrated several useful penetration-testing and defensive-security lessons:

- Confirm VPN routing and hostname resolution before investigating application or protocol behaviour.
- Keep `/etc/hosts` tidy when using a personal Kali Linux VM for TryHackMe rooms.
- Do not assume that an initial port-scan service label accurately identifies a custom protocol.
- Establish a baseline before attempting to attribute network traffic to user actions.
- Controlled experiments are more reliable than interpreting mixed activity without context.
- Hexadecimal encoding does not provide confidentiality.
- Repeated observations can reveal field relationships that are not apparent from a single captured message.
- Rolling values alone do not guarantee message authenticity.
- A simple consistency relationship is not equivalent to cryptographic proof of origin or integrity.
- Separate successful transmission from confirmed acceptance by the receiving application.
- Published methodologies may be useful, but dynamically generated identifiers and payload layouts must be verified against the active lab.
- Record what was actually observed and distinguish it from conclusions that were not independently verified.
- Public writeups should explain the learning process without publishing exact flags or unnecessary challenge giveaways.

The most important technical lesson was that freshness and authenticity are separate security properties. Changing values can help prevent replay, but a receiver must also establish that the message originated from an authorised sender and that its contents have not been altered.

## Remediation Notes

The following recommendations address the classes of weakness demonstrated by the simulated environment. They are proposed defensive measures, not changes made to the TryHackMe target or claims about any real vehicle manufacturer.

### Message Authentication and Integrity

- Use a reviewed cryptographic message authentication mechanism appropriate to the vehicle's communication architecture and resource constraints.
- Bind the command, relevant message identity and freshness information to the authenticated data.
- Protect cryptographic keys through appropriate key management and hardware-backed storage where supported.
- Reject invalid messages before allowing them to influence vehicle state.
- Avoid relying on simple reversible transformations or changing public values as proof of authenticity.

### Freshness and Replay Protection

- Validate counters or other freshness values in conjunction with cryptographic authentication.
- Define safe handling of duplicate messages, counter wraparound and resynchronisation.
- Ensure receiver behaviour is tested under delay, packet loss and unexpected message ordering.
- Include replay resistance and message integrity testing in the security validation process.

### CAN Gateway and Network Segmentation

- Restrict access to diagnostic interfaces and gateways to authorised components and maintenance processes.
- Separate externally accessible interfaces from networks carrying security-sensitive vehicle functions.
- Enforce appropriate message-level access rules at security gateways.
- Avoid exposing unrestricted raw bus access outside explicitly authorised test environments.
- Apply defence in depth rather than relying solely on the absence of a user interface control.

### Command Validation and Monitoring

- Validate the command against permitted functions and relevant operating conditions.
- Detect unexpected traffic rates, unusual command sequences and repeated authentication failures.
- Establish safe responses to suspicious traffic that do not create additional hazards.
- Log security-relevant events for investigation without unnecessarily exposing sensitive data.
- Assess security controls in conjunction with vehicle safety requirements.

### Operational Hygiene

- Keep `/etc/hosts` limited to required system mappings and active lab entries.
- Remove stale challenge entries and verify the current target before reconnecting.
- Maintain separate working directories for captures, scripts and evidence.
- Preserve original observations and distinguish them from inferred findings.
- Validate each stage of a test before moving to the next.
- Review screenshots, captured payloads and documentation for sensitive material before publishing.

## Disclaimer

This writeup is intended solely for education, training and documentation of an authorised TryHackMe lab.

All tools, commands and testing techniques described here were used within a controlled simulated environment provided by TryHackMe. No real vehicle, physical CAN network or third-party system was tested.

The tools and methods documented in this walkthrough represent one successful approach. They are not the only possible techniques, and alternative tools or workflows may produce the same result. Exact sensitive payloads and complete exploitation scripts have been deliberately omitted.

Never test, scan, exploit or access a system without clear and explicit authorisation from its owner.

---
[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://buymeacoffee.com/v4l1k4hn)  

**Powered on ☕ made with ❤️ by [V4L1K4HN](https://tryhackme.com/p/V4L1K4HN)**  
⭐ If this project is useful, consider starring it on GitHub.
