# Public Detail:

- To: redacted@redacted.com
- From: Medical News <support@tucowsdomains.com>
- Subject: Natural vision restoration protocol is changing lives regardless of age or condition
- Date: Thu, 25 Jun 2026 01:24:14 +0000

# Analysis

# Authentication Result:

```
 Authentication-Results: spf=softfail (sender IP is 35.255.30.246)
 smtp.mailfrom=tucowsdomains.com; dkim=none (message not signed)
 header.d=none;dmarc=fail action=none
 header.from=tucowsdomains.com;compauth=fail reason=001 
```

- SPF = SoftFail — The sending server's IP was not authorized by the domain's SPF record, but the domain owner requested that the message be treated as suspicious rather than outright rejected.
- DKIM = None — The message was not DKIM-signed.
- DMARC = Fail — DMARC failed because neither SPF nor DKIM provided a valid aligned authentication result.

# From vs Reply-To

- Reply-To: Not Mentioned

# Sender Domain Analysis

support@tucowsdomains.com

- VirusTotal: 1/92
  (Chong Lua Dao: Malicious, Gridinsoft: Suspicious)

- Cisco Talos: Web Reputation =
- WhoIs:
  Updated Date: 2026-01-10T04:49:16Z
  Creation Date: 2008-02-08T13:52:51Z
  Registry Expiry Date: 2027-02-08T13:52:51Z
- Hybrid Analysis: 1/6
  - ScamAdvisor: Malicious
- URLScan
  - Verdict: No Classification

# IP Analysis

35.255.30.246

VirusTotal: 0/92 (No security vendor flagged this IP address as malicious)
CiscoTalos: IP Reputation Neutral
AbuseIPDB: 0% Abuse Confidence

# Important Details about Domain:

Tucows (Parent Company)
• Identity: A global internet and telecommunications corporation founded in 1993 and based in Toronto, Canada.

Tucows Domains (Business Division)
• Identity: The specialized domain name management division of the parent company.

# Microsoft Antispam Mailbox Delivery:

- RF:JunkEmail

# Important Finding:

- Tucowsdomains.com is a legit domain but they don't have support@tucowsdomains.com.
- These are official emails:
  info@tucows.com
  disputes@opensrs.org
  mwebb@tucows.com
- Legit IP is 216.40.42.4

- Sending IP 35.255.30.246 is not properly authorized to send for the domain(SPF = SoftFail), Sender domain is spoofed.
- Also Microsoft could not establish sender authenticity (CompAuth Fail)
- Sender IP is 35.255.30.246

# Email Content Analysis

```
 DEVELOPING STORY HEALTH VISION
Harvard Researchers Uncover Natural Vis=on Self-Healing Protocol
In clinical trials, 21,000+ patients hav= gone from nearly blind to perfect 20/20 vision.
By Bill hutchinson and Lube=Barr January 22, 2026, 4:19 PM ET<=span>


(ABC News) \u2014 A mas=ive breakthrough in ophthalmology is stunning doctors worldwide.
This exclusive report exposes a new &quo=;Self-Healing" protocol that targets the true biological root cause of fading eyesight\u2014something the=$14 billion glasses industry has largely ignored.
Early users report being able to throw a=ay their prescription glasses and read fine print again in record time. It appears to work regardless o= age or how severe the vision loss has become.
Watch the presentation below to see exac=ly how this protocol works before the video is taken down.
WATCH THE=VIDEO REPORT
Copyright � 2026. Vision Health Reports. All rights res=rved.

Unsubscribe | Privacy Policy | Terms of Use  
```

- Grammar Finding: Lube Barr" (the reporter is Luke Barr), the lowercase "hutchinson", and the odd phrasing.
- There are seven links in this email body and most of them were hidden in html

# URL Analysis

1. Logo image: hxxps://cdn\(.\)freebiesupply\(.\)com/logos/large/2x/abc-broadcast-logo-png-transparent\(.\)png

2. Hero video link: hxxps://vo\(.\)la/DeD0fHH

3. Hero image: hxxps://media\(.\)istockphoto\(.\)com/id/2194207189/photo/senior-female-ophthalmologist-explaining-eye-anatomy-to-patient-using-model\(.\)jpg?s=612x612&w=0&k=20&c=OAbqf9fE2RnKM0WS0C3CrcmOBZy0yxMgDBrixr_G9as=3D

4. Watch the video button: hxxps://vo\(.\)la/DeD0fHH

5. Unsubscribe: hxxps://vo\(.\)la/AEhZHGB

6. Privacy Policy: hxxps://vo\(.\)la/DeD0fHH

7. Terms of Use: hxxps://vo\(.\)la/DeD0fHH

-- There are two images link that are attached to email

# Hero Video Link:

- Use linkshortner to hide real link
- Virus Total: 5/93 (Malicious)
- Hybrid Analysis: Malicious 1/6
  Mitre Attack Technique Found
  Command and Control
  ATT&CK ID Name Tactics Malicious Indicators Suspicious Indicators Informative Indicators
  T1071 Application Layer Protocol Command and Control
  Found potential URL in binary/memory
  Found potential IP address in binary/memory
  T1105 Ingress Tool Transfer Command and Control
  Dropped files
- UrlScan: This link is restricted

# Watch the Video Button Link, Privacy Policy and Terms of Use:

- VirusTotal 5/93 (Malicious)
- Hybrid Analysis 2/6 (Malicious)
  Mitre Attack Technique Found
  This report has 25 indicators that were mapped to 20 attack techniques and 8 tactics.
  Sure — if you want it to look more like a **professional malware-analysis report** rather than a wide table, I’d format each technique as a compact section:

## MITRE ATT&CK Technique Findings

### 1. Resource Development

**T1583.001 — Acquire Infrastructure: Domains**

- **Tactic:** Resource Development
- **Finding:** Short-term SSL certificate detected.

---

### 2. Initial Access

**T1566 — Phishing**

- **Tactic:** Initial Access
- **Finding:** Network traffic to a commonly abused domain detected.

---

### 3. Execution

**T1059.007 — Command and Scripting Interpreter: JavaScript**

- **Tactic:** Execution
- **Finding:** Remote JavaScript was loaded at runtime during browser detonation.

**T1204.001 — User Execution: Malicious Link**

- **Tactic:** Execution
- **Finding:** Script-initiated cross-domain redirect detected during URL detonation.

---

### 4. Defense Evasion

**T1562.006 — Indicator Blocking**

- **Tactic:** Defense Evasion
- **Finding:** Process error mode modified to suppress error dialogs.

**T1480.002 — Execution Guardrails: Mutual Exclusion**

- **Tactic:** Defense Evasion
- **Finding:** Mutexes were created.

**T1553.002 — Subvert Trust Controls: Code Signing**

- **Tactic:** Defense Evasion
- **Finding:** The input sample is signed with a certificate.

**T1140 — Deobfuscate/Decode Files or Information**

- **Tactic:** Defense Evasion
- **Finding:** Sample demonstrates the ability to deobfuscate or decode files or information.

---

### 5. Credential Access

**T1539 — Steal Web Session Cookie**

- **Tactic:** Credential Access
- **Finding:** Ability to access web session cookies detected.

**T1003 — OS Credential Dumping**

- **Tactic:** Credential Access
- **Finding:** Attempts to invoke APIs commonly associated with credential theft and data-exfiltration functionality.

---

### 6. Discovery

**T1057 — Process Discovery**

- **Tactic:** Discovery
- **Finding:** Opens a handle to the specified process.

---

### 7. Command and Control

**T1071 — Application Layer Protocol**

- **Tactic:** Command and Control
- **Findings:**
  - Potential URL found in binary/memory.
  - Potential IP address found in binary/memory.
  - Contacts external servers.
  - Contacts external domains.

**T1568.002 — Dynamic Resolution: Domain Generation Algorithms**

- **Tactic:** Command and Control
- **Finding:** High-entropy domain detected.

**T1071.001 — Web Protocols**

- **Tactic:** Command and Control
- **Findings:**
  - Retrieves files from a web server.
  - Communicates with an HTTP web server using GET/POST requests.
  - Identifies external resources in HTML content.

**T1132.001 — Data Encoding: Standard Encoding**

- **Tactic:** Command and Control
- **Finding:** HTTP request contains Base64-encoded artifacts.

**T1071.004 — DNS**

- **Tactic:** Command and Control
- **Finding:** Queries DNS servers.

**T1105 — Ingress Tool Transfer**

- **Tactic:** Command and Control
- **Finding:** Files were dropped.

---

### 8. Exfiltration

**T1048.003 — Exfiltration Over Unencrypted Non-C2 Protocol**

- **Tactic:** Exfiltration
- **Finding:** Data transmitted in plaintext over an insecure network protocol/port.

**T1041 — Exfiltration Over C2 Channel**

- **Tactic:** Exfiltration
- **Finding:** Data sent to a web server using POST requests.

**T1030 — Data Transfer Size Limits**

- **Tactic:** Exfiltration
- **Finding:** Multiple POST requests with the same length but different payloads were sent to a web server.

# File Details

Filename

- https://vo.la/DeD0fHH
- Architecture
- WINDOWS
- SHA256
  cb1957729a61b8e4d0f3cb156afd2ee448ac282a4192fa99ba2c33858a5bce9a

# Unsubscribe: hxxps://vo\(.\)la/AEhZHGB

Using link shortner to hide malicious link
This one also redirected to the same link as before

# Indicators of Compromise

# Email Identification

- Sender: support@tucowsdomains.com
- Display Name: Medical News
- Subject: Natural vision restoration protocol is changing lives regardless of age or condition
- Message-ID: 13506108b22a4adb9693ea76d91e1f2c@tucowsdomains.com
- Date: 25 June 2026 01:24:14 UTC
- Sender Authentication
- SPF: SoftFail
- DKIM: None
- DMARC: Fail
- Microsoft Composite Authentication: Fail
- Sender IP: 35.255.30.246
- Authentication: Anonymous

- Finding: The message failed SPF, DKIM, DMARC, and Microsoft composite authentication. The sender address appears to be spoofing the legitimate tucowsdomains.com domain.

# Network Indicators

- Suspicious Sender IP

- 35.255.30.246
- VirusTotal: 0/92
- Cisco Talos: Neutral
- AbuseIPDB: 0%
- Although no reputation service currently flags the IP, it was the actual sending IP observed in the email headers and was not authorized to send for tucowsdomains.com.

- Legitimate Tucows reference IP
- 216.40.42.4
- This can be retained as a reference indicator, not a malicious IOC.

# Malicious URL Indicators

- The email uses vo.la shortened URLs to conceal the final - destination:
-
- hxxps://vo[.]la/DeD0fHH
- hxxps://vo[.]la/AEhZHGB

# Observed usage:

DeD0fHH — Hero video / Watch Video / Privacy Policy / Terms of Use
AEhZHGB — Unsubscribe link
Both links redirect to the same malicious infrastructure.
VirusTotal and Hybrid Analysis identified the destinations as malicious.
External Resource Indicators

The email also loads external resources from:

hxxps://cdn[.]freebiesupply[.]com/logos/large/2x/ abc-broadcast-logo-png-transparent[.]png
hxxps://media[.]istockphoto[.]com/id/2194207189/photo/ senior-female-ophthalmologist-explaining-eye-anatomy-to-patient- using-model[.]jpg

These appear to be used as legitimate-looking visual content to make the phishing email appear credible.

# Content-Based Indicators

- Fraudulent/Manipulative Claims:
-
- "Natural vision restoration protocol"
- "Self-Healing" protocol
- Claim of 21,000+ patients
- Claim of restoring vision to 20/20
- Fake/impersonated ABC News-style presentation
- "Vision Health Reports" branding
- Urgency to watch the presentation before it is removed

# Content anomalies:

- "Lube Barr" instead of reporter Luke Barr
- "Bill hutchinson" uses inconsistent capitalization
- Awkward wording and grammatical inconsistencies
- HTML contains multiple hidden links
- IOC Priority
- Priority IOC Purpose
- High hxxps://vo[.]la/DeD0fHH Malicious shortened URL
- High hxxps://vo[.]la/AEhZHGB Malicious shortened URL
- High 35.255.30.246 Observed phishing sender IP
- Medium support@tucowsdomains.com Spoofed sender identity
- Medium DeD0fHH Malicious URL identifier
- Medium AEhZHGB Malicious URL identifier
- Low/Reference tucowsdomains.com Legitimate domain being - impersonated
- Reference 216.40.42.4 Legitimate Tucows infrastructure-

# Verdict

- Email is Malicious
- support@tucowsdomains.com is spoofed not real email, Authentication failed, Sender IP(35.255.30.246) also not matched with legit IP (216.40.42.4) of tucowsdomain.com
- Attacker use link shortner to hide malicious link.
- Even the website that attacker use to create links is also malicious.
- Urls that are found in Email body are malicious and use for cyber attack chain.

# Mitigation:

- Block urls, Report this url to urlhaus, openphish, netcraft.

* Check if any employees get this email too or if they did then check if someone click on these urls or not. If they did then check behavior and use mitigation strategies to recover system.
* Block the sender domain and the vo.la URLs, then search proxy and DNS logs for any hits.
* Search mail logs by Message-ID and subject, and purge the message from mailboxes.
* Report the shortener links to vo.la abuse, and notify Tucows through the abuse contact in WHOIS rather than a guessed address.
* If anyone clicked, isolate the endpoint and reset credentials and sessions, since the sandbox showed cookie and credential-theft behavior.
