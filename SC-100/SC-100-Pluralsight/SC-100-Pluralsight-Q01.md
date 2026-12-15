# Exam Practice Microsoft Cybersecurity Architect (SC-100)

[Exam Practice: Microsoft Cybersecurity Architect (SC-100)](https://app.pluralsight.com/assessment-pe/microsoft-cybersecurity-architect-sc-100)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q01

An organization is evaluating its Microsoft 365 security posture. 
The security architect needs to identify Exchange Online-specific hardening configurations. 
Which two configurations improve the security posture of Exchange Online?

Select two options below.

### OPTION 01
Enabling basic authentication for IMAP4 and POP3 protocols across all user mailboxes

### OPTION 02
Disabling SMTP AUTH for mailboxes that do not require authenticated SMTP submission

### OPTION 03
Enabling DKIM signing for all outbound messages from the organization's accepted domains

### OPTION 04
Allowing automatic external email forwarding on default remote domain settings

---

## Answer

**Selected answers: OPTION 02 and OPTION 03**

### OPTION 02 - Correct

Disabling SMTP AUTH for mailboxes that do not need authenticated SMTP submission 
reduces an unnecessary Exchange Online attack surface. SMTP AUTH is an authenticated 
submission protocol used mainly for legacy applications or devices and POP3/IMAP4 clients 
that send mail. Microsoft recommends disabling SMTP AUTH organization-wide and enabling it 
only for accounts that still require it.

This is a least-privilege configuration: 
a mailbox that does not send through SMTP AUTH does not need the capability enabled. 
Reducing enabled authentication methods also reduces opportunities for misuse of compromised credentials.

### OPTION 03 - Correct

Enabling `DomainKeys Identified Mail (DKIM) signing` for all accepted custom domains helps 
recipient email systems verify that outbound messages have not been altered in transit and 
that the sending domain authorized the message. `DKIM also helps prevent spoofed sender domains` 
and supports domain alignment in combination with other email authentication controls such as `DMARC`.

`Custom domains in Microsoft 365 do not automatically receive DKIM signing`; 
the administrator must publish the required DNS records and enable signing for the domain.

---

### OPTION 01 - Not correct: Enabling basic authentication for IMAP4 and POP3 protocols across all user mailboxes

Enabling Basic authentication for IMAP4 or POP3 does not improve the Exchange Online security posture. 
Basic authentication sends a username and password for client access and creates greater exposure to 
brute-force and password-spray attacks.

Modern authentication and authentication policies should be used instead. Microsoft recommends blocking 
Basic authentication when legacy clients are not required. SMTP AUTH can also support modern authentication 
with OAuth, but only for the specific accounts that need it.

### OPTION 04 - Not correct: Allowing automatic external email forwarding on default remote domain settings

Allowing automatic external email forwarding does not harden Exchange Online. 
It can permit data to leave the organization outside the tenant's normal controls 
and can be used to exfiltrate sensitive information. 

Hardening guidance is to `control, restrict, or block` automatic external forwarding according 
to organizational policy.

`Remote domains are used to control mail-flow behavior for destinations outside the organization`, 
including whether automatically forwarded messages and automatic replies are allowed. 
`The Default remote domain` applies settings to all external destination domains, 
so enabling forwarding there would apply broadly and is not a security improvement.

--

## References

- Microsoft Learn, [Enable or disable SMTP AUTH in Exchange Online](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/authenticated-client-smtp-submission):
  recommends disabling SMTP AUTH organization-wide and enabling it only for accounts that require it.

- Microsoft Learn, [Disable Basic authentication in Exchange Online](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/disable-basic-authentication-in-exchange-online):
  explains that Basic authentication uses username/password credentials and that blocking it helps protect against brute-force and password-spray attacks.

- Microsoft Learn, [How to use DKIM for email in your custom domain](https://learn.microsoft.com/en-us/defender-office-365/email-authentication-dkim-configure):
  describes DKIM as email authentication that digitally signs outbound messages and verifies they were not altered in transit.

- Microsoft Learn, [Manage remote domains in Exchange Online](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/remote-domains/manage-remote-domains):
  describes the Default remote domain and the settings that allow or deny automatic replies and automatically forwarded messages.

- Microsoft Learn, [Set-RemoteDomain](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/
set-remotedomain):
  documents the `AutoForwardEnabled` setting used to control automatic forwarding for remote domains.

---

# How does DKIM signing work?

`DKIM (DomainKeys Identified Mail) signing` attaches a cryptographic digital signature to 
an outgoing email's headers so the receiving server can verify the sender's domain and 
confirm the message wasn't altered in transit. 

`Unlike encryption`, DKIM doesn't hide the email content—it proves authenticity and integrity. 

[1] (https://www.proofpoint.com/uk/threat-reference/dkim?googsrc=ai-uk), 
[2] (https://en.wikipedia.org/wiki/DKIM?googsrc=ai-uk), 
[3] (https://www.fortinet.com/resources/cyberglossary/dkim-record?googsrc=ai-uk)

## How the Signing Process Works

1. Select content to sign: 
The sending mail server picks key headers (like From, Subject, and Date) and the message body. 
[1] (https://www.proofpoint.com/uk/threat-reference/dkim?googsrc=ai-uk), 
[2] (https://www.valimail.com/dkim/?googsrc=ai-uk)

2. Canonicalize and hash: 
The server standardizes formatting (canonicalization) and generates cryptographic hashes 
for the body and the selected headers. 

[1] (https://www.cloudflare.com/learning/dns/dns-records/dns-dkim-record/?googsrc=ai-uk), 
[2] (https://en.wikipedia.org/wiki/DKIM?googsrc=ai-uk)

3. Encrypt with a private key: 
It encrypts the combined hash using a private key kept secret on the sending side 
to create the digital signature. 

[1] (https://www.proofpoint.com/uk/threat-reference/dkim?googsrc=ai-uk), 
[2] (https://www.cloudflare.com/learning/dns/dns-records/dns-dkim-record/?googsrc=ai-uk), 
[3] (https://en.wikipedia.org/wiki/DKIM?googsrc=ai-uk)

4. Add the DKIM-Signature header: 
The server inserts a DKIM-Signature header into the email containing the signature and metadata tags. 

[1] (https://www.valimail.com/dkim/?googsrc=ai-uk)

## Key Tags in a DKIM-Signature Header

- d= (Domain): The domain claiming responsibility for signing the email (e.g., example.com).
- s= (Selector): The name used to find the matching public key in DNS (e.g., selector1._domainkey.example.com).
- a= (Algorithm): The signing and hashing algorithm used, commonly rsa-sha256.
- h= (Headers): The list of header fields included in the signature.
- bh= (Body hash): The hash of the email body.
- b= (Signature): The encrypted digital signature itself. 

[1] (https://www.cloudflare.com/learning/dns/dns-records/dns-dkim-record/?googsrc=ai-uk), 
[2] (https://www.valimail.com/dkim/?googsrc=ai-uk)

## How the Receiver Verifies It

The receiving mail server looks up the domain's public key in DNS using the `s= selector` and `d= domain`. 
It uses that public key to decrypt the `b= signature` and compares the result against freshly computed 
hashes of the received headers and body. If everything matches, DKIM passes. 

[1] (https://knowledge.workspace.google.com/admin/security/set-up-dkim?googsrc=ai-uk), 
[2] (https://www.proofpoint.com/uk/threat-reference/dkim?googsrc=ai-uk), 
[3] (https://en.wikipedia.org/wiki/DKIM?googsrc=ai-uk), [4] (https://www.valimail.com/dkim/?googsrc=ai-uk)

For a deeper walkthrough, see Proofpoint's DKIM guide or the DKIM Wikipedia article. 

[1] (https://www.proofpoint.com/uk/threat-reference/dkim?googsrc=ai-uk),  
[2] (https://en.wikipedia.org/wiki/DKIM?googsrc=ai-uk)  

---