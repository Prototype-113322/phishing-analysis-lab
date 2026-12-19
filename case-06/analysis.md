# Original Content

From: "Security Alert." <oyDqPUfm@rare.smartwebing.com>
To: phishing@pot
Subject: RE: Your Declined Transaction (Norton)
Date: Tue, 10 Feb 2026 03:47:39 +0000

# Analysis Start

# Authentication Result:

```
 Authentication-Results: spf=pass (sender IP is 52.101.126.93)
 smtp.mailfrom=rare.smartwebing.com; dkim=none (message not signed)
 header.d=none;dmarc=pass action=none
 header.from=rare.smartwebing.com;compauth=pass reason=100 
```

```
 ARC-Authentication-Results: i=1; mx.microsoft.com 1; spf=fail (sender ip is
 23.81.33.40) smtp.rcpttodomain=hotmail.com
 smtp.mailfrom=rare.smartwebing.com; dmarc=fail (p=none sp=none pct=100)
 action=none header.from=rare.smartwebing.com; dkim=none (message not signed);
 arc=none (0) 
```

# Authentication Results

- Original hop (ARC, IP 23.81.33.40): SPF FAIL, DKIM NONE, DMARC FAIL (p=none).
- Final hop shows SPF/DMARC/compauth "pass", but that is from the Microsoft 365 relay (52.101.126.93), not the original sender.
- The ARC result is authoritative: the sender was not an authorized server for rare.smartwebing.com.
- DMARC p=none meant no rejection, so the email was delivered to Junk (RF: JunkEmail).
- Even a pass would only prove the attacker controls smartwebing.com, not that the email came from Norton.

# Sender Domain Analysis

- Message subject includes that its from Norton. Highly Phishing Email.

- rare.smartwebing.com

- no results/reputation data in other tools except virustotal where it is 6/92 flagged as Malicious and Phishing
- Virustotal tagged this as

```
  web and email spam
  phishing and fraud
  Phishing and Other Frauds

```

- IP Analysis: sender IP is 23.81.33.40
  Cisco Talos: IP Reputation - Neutral (low-reputation result on a throwaway sending IP is common)
  Abuse IPDB: Confidence of Abuse 0%

# Detailed Sender Domain Analysis with VirusTotal Details and Relation Tab:

-- Categories:

- Forcepoint ThreatSeeker web and email spam
- Sophos phishing and fraud
- Webroot Phishing and Other Frauds
- alphaMountain.ai Phishing, Spam (alphaMountain.ai)

-- WhoIs Lookup
Creation Date: 2025-05-09T11:35:28Z
DNSSEC: signedDelegation
Domain Name: SMARTWEBING.COM
Domain Status: clientTransferProhibited
Updated Date: 2026-06-20T12:11:43Z

-- Sibling Domains:
colon.smartwebing.com 8/91
smartwebing.com 9/91
www.smartwebing.com 10/91
mail.smartwebing.com 0/91

-- First Seen
2026-01-26 smartwebing.com

# No Reply-to

# Return Path

- Return-Path: 3ir4sy4iugpl@rare.smartwebing.com
- Same domain as From

# Microsoft AntiSpam Mailbox Delivery:

- RF: JunkEmail

# Email Content Analysis:

- No Greeting (The sender does not appear to have knowledge of the recipient's Norton username.)

* The subject says "RE: Your Declined Transaction", but the body is about an expired subscription, a mismatch.
* The "RE:" prefix is a fake reply thread.
* The sender domain has no relation to Norton.
* The display name is "Security Alert." with a random local part (oyDqPUfm).

- Creating Urgency with words like:
  - System Alert: Protection Inactive
  - Your security subscription has expired.
  - Active antivirus software protects your personal data from viruses, spyware, ransomware, and other threats.
- There are two urls, One is in Unsubscibe button and other is in the sentence (Renew Now)

# Url Analysis

https://rare.smartwebing.com/4bWTOr2550Uncw278gmbcogfhdr551WPSMNRBTZQQDWLY26EXCJ11906Q9

https://rare.smartwebing.com/5FZlrM2550uCSj278mcapcxituz551LUPACDBBDBDFSGY26GEXT11906w9

- First and Second URL
- VirusTotal: 6/92 (Flagged as Malicious and Phishing)
- Other tools are not providing result
- No domain record in urlscan, hybridanalysis

- Virus Total Categories Tag

* alphaMountain.ai Phishing, Spam (alphaMountain.ai)
* Sophos phishing and fraud
* Webroot Phishing and Other Frauds
* Forcepoint ThreatSeeker web and email spam

# IOCs

Email Indicators

- Sender: oyDqPUfm@rare.smartwebing.com
- Return-Path: 3ir4sy4iugpl@rare.smartwebing.com
- Display Name: Security Alert.

Domain Indicators

- rare.smartwebing.com
- smartwebing.com
- colon.smartwebing.com
- www.smartwebing.com
- mail.smartwebing.com

IP Indicators

- Original Sending IP: 23.81.33.40
- Microsoft 365 Relay IP: 52.101.126.93 (legitimate Microsoft - relay; not necessarily malicious)

URL Indicators

- https://rare.smartwebing.com/4bWTOr2550Uncw278gmbcogfhdr551WPSMNRBTZQQDWLY26EXCJ11906Q9
- https://rare.smartwebing.com/5FZlrM2550uCSj278mcapcxituz551LUPACDBBDBDFSGY26GEXT11906w9

Subject Indicator

- RE: Your Declined Transaction (Norton)
- Threat Indicators
- Type: Phishing / Brand Impersonation
- Impersonated Brand: Norton
- VirusTotal: 6/92 detections
- Associated Tags: Phishing, Fraud, Spam
- Domain First Seen: 2026-01-26

# Verdict:

Phishing and Malicious

- Masquerading email as it is from Legitmate Norton Antivirus.
- The sender does not appear to have knowledge of the recipient's Norton username.
- Domain is not resolving anymore, Probably it is blocked because of abuse report or it is pulled out or its a one time per recipient url.
- VirusTotal at 6/92 is low, but the categories come from vendors that are reliable for phishing (Sophos, Webroot, Forcepoint)
- No results/reputation data in other tools except virustotal
- Email was delivered to Junk
- 3 of 4 host domains are malicious: colon.smartwebing.com 8/91
  smartwebing.com 9/91 www.smartwebing.com 10/91 and mail.smartwebing.com 0/91

# Mitigation:

- Block rare.smartwebing.com domain and sender address oyDqPUfm@rare.smartwebing.com
- Check if any company employee has accessed this website during its campaign.
- Report this domain as abuse.
- Also block host domains of smartwebing.com
- Search mail logs for other recipients, purge the message from mailboxes, and report to the registrar, Netcraft, and PhishTank.
