# WEB1 - Web Application Pentester Level 1

**Certification Assessment** | **TryHackMe** | **Blackbox, Whitebox and Greybox**

> [!IMPORTANT]
>
> **Working write-up notice** - This write-up records what worked in my TryHackMe lab session and what remained unresolved at the time of writing on **10 December 2026**. A flag recorded in my notes is not necessarily a flag credited by the assessment.
>
> **Spoiler warning** - The vulnerability categories and outcomes are discussed. Exact flags, credentials, request details and other challenge-specific values are withheld.
>
> - `<TARGET_IP>` represents the address assigned to the relevant target.
> - `<TUN0_IP>` represents my Kali Linux VPN address on `tun0`.
> - `<REDACTED>` replaces secrets, tokens, identifiers and other challenge giveaways.
> - `THM{....}` represents a redacted TryHackMe flag. Any flag without the `THM` prefix would be shown as `<REDACTED>`.

## About TryHackMe

TryHackMe provides hands-on cyber security training in controlled environments. WEB1 is its Web Application Pentester Level 1 certification assessment. Working through the same broad subject from three starting points - no source code, access to application code and limited authenticated access - made it clear how much the starting evidence changes the investigation.

## Lab Summary

I used my own Kali Linux VM in VMware Workstation, connected to the TryHackMe VPN. The three assessment sections were separate targets. A finding in one section did not provide access to the next.

| Section | Starting point | What I recorded | Section score |
| --- | --- | --- | --- |
| Blackbox | External access without source code | Weak JWT signing secret and a flag in my lab notes | 0% |
| Whitebox | Application code available for review | Insecure Java deserialisation and a credited flag | 98% |
| Greybox | Supplied lab accounts with different access levels | Three credited flags. Cross-site scripting and Business Logic remained unresolved | 58% |

### Local hostnames and VPN setup

On my own VM, the VPN provided a route to the targets, but `/etc/hosts` was important for reaching the applications by their expected names. A target can be reachable by IP and still serve a different virtual host or redirect the browser to a name Kali cannot resolve. The entries below show the format. Each occurrence of `<TARGET_IP>` represents the address assigned to that specific section, and `<TUN0_IP>` is my own VPN address, not an address to put in these entries.

```text
<TARGET_IP> blackbox.thm
<TARGET_IP> whitebox.thm
<TARGET_IP> greybox.thm
```

> [!TIP]
>
> Old TryHackMe entries build up quickly. Keep a clearly marked lab block in `/etc/hosts`, update it when the target address changes and remove entries for challenges you are no longer working on. Leave unrelated system entries alone. If the browser lands on the wrong service after a restart, check for a stale or duplicate hostname mapping before investigating the application itself.

## Tools Used

| Tool | Purpose in this assessment |
| --- | --- |
| Nmap and RustScan | Established which services were reachable before moving into application review |
| Browser and cURL | Recorded ordinary responses and compared behaviour across authenticated contexts |
| WhatWeb | Identified web technologies during Greybox enumeration |
| Dirsearch, Gobuster, Feroxbuster and ffuf | Built a Greybox inventory of web content and routes |
| Python 3 and Requests | Inspected token data in Blackbox and kept repeated API comparisons consistent in Greybox |
| Hashcat | Assessed whether the Blackbox signing secret resisted offline guessing |
| Java tooling and archive utilities | Reviewed Whitebox application material and generated a benign configuration sample for comparison |

### Custom helpers

- **Blackbox Python helper** - Inspected the structure of a lab-issued JSON Web Token (JWT) and checked whether a candidate signing secret matched the original token. The script, complete token and signing material are withheld.
- **Whitebox Java test program** - Generated a benign serialised configuration object so I had a normal sample to compare with the application's import behaviour. This was a small test fixture, not the application code.
- **Greybox Python helper** - Repeated authenticated API observations and made the responses easier to compare. This was useful for keeping the same baseline across checks. Session values, routes and request bodies are withheld.

## Initial Enumeration

### Blackbox - Establishing normal application behaviour

I started with service discovery and then observed the public application as a visitor. I noted which responses contained tokens and distinguished the public tracking function from the signed-in account functions. That distinction mattered later. A valid token issued for one purpose should not automatically be accepted for another.

### Whitebox - Reviewing the configuration import path

I paired service discovery with inspection of the application material and its dependencies. The code review traced data from the configuration import feature to Java object deserialisation. The benign configuration sample helped distinguish normal import behaviour from the unsafe path. Finding a risky API in the source was useful, but it did not on its own prove impact at runtime.

### Greybox - Comparing authenticated contexts

I established baselines with the supplied lab accounts, then used the browser, HTTP responses and content inventory to distinguish normal customer behaviour from functionality that required more access. A response being different, or returning a success code, was not enough to call it a finding. I recorded which differences actually crossed a boundary.

## Exploits

### Blackbox - Weak JWT Signing Secret

The application used a predictable secret to sign JSON Web Tokens. Offline checks confirmed that the secret was recoverable. I also found that the application did not properly separate the purpose of a public tracking token from account authentication. In the lab, the weakness allowed account impersonation. The protected result was recorded in my notes as `THM{....}`.

**Assessment outcome** - The report lists Weak JWT Signing Secret but shows **0%** for the section, with no credit for the flag. My notes show a recovered value, but the available results do not explain why it received no marks.

#### Decoding the token

I read the JWT header and payload by decoding their Base64url representation as JSON. This exposed the signing metadata and claims in readable form. Base64url is an encoding, not encryption. Reading those sections did not validate the signature. The Python signing-secret check was a separate operation.

### Whitebox - Insecure Java Deserialisation

The configuration import feature allowed untrusted data to reach Java's native deserialisation process. Code and dependency review identified the risk, and the lab evidence confirmed remote code execution in the application's runtime context. I recorded `THM{....}`, and the assessment credited the flag. I did not establish a wider compromise beyond the application context.

### Greybox - Broken Access Control

This was the first Greybox flag. The application authenticated the user but failed to enforce ownership of an individual order. The result was disclosure of another customer's order and associated information. This was an insecure direct object reference (IDOR), not a failure to log in. I did not verify whether another customer's order could be modified, cancelled or deleted.

**Flag** - `THM{....}` | **Finding score** - 98%

### Greybox - Server-Side Request Forgery

This was the second Greybox flag. The application made a server-side HTTP request that crossed a network boundary and returned internal information that was not directly accessible to my client. The evidence supported internal information disclosure. It did not establish code execution or control of the underlying infrastructure.

**Flag** - `THM{....}` | **Finding score** - 98%

### Greybox - NoSQL Injection

This was the third Greybox flag. The application expected a text value but accepted structured input that changed the meaning of a database query. That showed a failure to keep user-supplied data separate from query logic. I did not establish unrestricted database access or an authentication bypass. Sensitive product metadata seen in ordinary responses was a separate observation, not proof of additional leakage through the injection.

**Flag** - `THM{....}` | **Finding score** - 96%

### Greybox - Expected findings I did not complete

| Expected finding | What the results establish | Flag |
| --- | --- | --- |
| Cross-site scripting (XSS) | The assessment listed this category at 0%. I did not verify the affected feature or demonstrate script execution. | Not recovered |
| Business Logic | The assessment listed this category at 0%. I did not verify which workflow or business rule was affected. | Not recovered |

Knowing the two categories after the assessment helps explain what remained. It does not establish where they were or how they worked.

## Full Attack Chain Recap

The order below reflects my notes, not the order in which the assessment dashboard lists findings. These were separate findings across three targets, not steps in one continuous compromise.

1. **Blackbox** - Found the JWT signing and token-purpose weakness. Recorded a flag locally, but the assessment awarded no credit.
2. **Whitebox** - Confirmed the unsafe configuration import at runtime and recovered the credited deserialisation flag.
3. **Greybox, first finding** - Confirmed that an authenticated user could read another customer's order. Broken Access Control flag credited.
4. **Greybox, second finding** - Confirmed that the application could disclose internal HTTP information through a server-side request. SSRF flag credited.
5. **Greybox, third finding** - Confirmed that structured input changed the behaviour of a NoSQL query. NoSQL Injection flag credited.

## Key Lessons

- **Check the hostname before chasing an application fault.** A working VPN route does not guarantee that the browser is talking to the intended virtual host.
- **Authentication answers who the user is. Authorisation answers what they can access.** Greybox made the difference particularly clear when a valid customer session could see an order it did not own.
- **Keep the evidence and the verdict separate.** A readable JWT is not a verified JWT, a risky line of code is not proof of runtime impact, and a recorded flag is not the same as an awarded mark.
- **Write down where the evidence stops.** I could substantiate the Greybox order disclosure, internal HTTP disclosure and changed query behaviour. I could not substantiate the two remaining categories from my session, even though the results later named them.

## Remediation Notes

### Blackbox - JWT signing and token purpose

Replace predictable secrets with high-entropy keys managed outside the application source. Rotate exposed keys and invalidate affected tokens. Enforce the allowed signing algorithm, issuer, audience, expiry and token purpose. Ensure a public tracking token cannot be accepted as an account token even if its signature is valid.

### Whitebox - Deserialisation of untrusted data

Remove native Java object deserialisation from the untrusted import path. Accept a data-only format such as JSON mapped to explicit types and validated against a strict schema. Leave polymorphic deserialisation disabled unless required. If it is necessary, explicitly restrict which types can be instantiated. Monitor dependencies for newly disclosed vulnerabilities, patch promptly and run the import service with only the privileges it needs.

### Greybox - Object-level authorisation

Check on the server that the authenticated user is entitled to act on each requested object. Apply the same policy to reads, writes and cancellations, and test denials using accounts that own different records. Unpredictable identifiers are useful as a secondary control, but they do not replace ownership checks. Record authorisation denials with enough context to investigate without storing customer data in logs.

### Greybox - Outbound request controls

Restrict server-side requests to destinations the feature genuinely needs. Validate the scheme and resolved destination, and either disable redirects or revalidate each hop. Enforce the same restrictions at the network layer. Log denied outbound attempts and include regression checks in the build pipeline when the destination allowlist changes.

### Greybox - NoSQL input validation

Validate values at the API boundary against the expected type and shape. Reject query operators and structured objects where the field expects plain text. Build filters from server-owned query structures and return only the fields the caller is entitled to see. Add regression tests for unexpected input types and response-field exposure.

### Greybox - Unverified categories

For XSS, apply context-appropriate output encoding and avoid inserting untrusted values into unsafe browser sinks. For Business Logic, enforce workflow rules and state transitions on the server and add tests for actions attempted in the wrong state or role. These are general defensive measures, not fixes for a particular feature identified in my session.

## Disclaimer

This write-up documents work carried out in an authorised TryHackMe certification lab. It records the findings and defensive lessons from that session. Private lab values are redacted, and unresolved categories are not presented as completed findings.
