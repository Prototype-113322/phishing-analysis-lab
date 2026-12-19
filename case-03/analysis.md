# Public Info Extraction:

To: phishing@pot
From: The Sapphire Studio <support@thesapphiregroupinc.com@thesapphiregroupinc.com>
Subject: GIRL WITH A PEARL EARING NFT!!!

Analysis Start:

# Inspect sender identity

1. From: The Sapphire Studio <support@thesapphiregroupinc.com@thesapphiregroupinc.com>
   Display names can be forged; inspect the
   actual domain.
   Domain(thesapphiregroupinc.com):
   VirusTotal: 0/91 (Not Flagged)
   CiscoTalos: Neutral
   Hybrid Analysis: Safe
   MX Lookup: DNS Record Published
   WhoIs: Registered on 2019-04-20
   Expires on: 2027-04-20

2. Reply-to: The Sapphire Studio <support@thesapphiregroupinc.com@thesapphiregroupinc.com>
   From and Reply = Matched (If it is not matched then it will be a lead, not proof by itself)

# Malformed From/Reply-To (double @):

Email domain is repeating again, The double @ is a real anomaly, but it points to a malformed address from a sloppy bulk sender

3. Return-Path: bounce-1665396012565009@s1.mta1.max-sender.com (If the recipient address does not exist, the bounce goes to the return path rather than the visible sender. But It's not going back to sender.)

4. Message-ID: <1665396012565009@s1.mta1.max-sender.com>
   (Same as return path domain)

# Trace the email route with Received headers

```
 Received: from mm.s1.mta1.max-sender.com (172.98.64.64) by
 VI1EUR05FT052.mail.protection.outlook.com (10.233.242.85) with Microsoft SMTP
 Server (version=TLS1_2, cipher=TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384) id
 15.20.5709.10 via Frontend Transport; Mon, 10 Oct 2022 10:00:13 +0000
```

1. Time Stamp: Mon, 10 Oct 2022 10:00:13 +0000
2. IP: 172.98.64.64
3. Source Host: mm.s1.mta1.max-sender.com

# Analyze SPF, DKIM and DMARC

```
Authentication-Results: spf=pass (sender IP is 172.98.64.64)
 smtp.mailfrom=s1.mta1.max-sender.com; dkim=pass (signature was verified)
 header.d=s1.mta1.max-sender.com;dmarc=none action=none header.from=; 
```

1. SPF = Pass
2. DKIM: Pass
3. DMARC: None

SPF and DKIM passed for the sending service, not the visible From domain, so they don't confirm who the sender is.

# Investigate IP And Domain

Domain(thesapphiregroupinc.com):

1. VirusTotal: 0/91 (Not Flagged)
2. CiscoTalos: Neutral
3. Hybrid Analysis: Safe
4. MX Lookup: DNS Record Published

Source IP (172.98.64.64)

1. Abuse IPDB: FoundThis IP was reported 7 times. Confidence of Abuse is 0%:
   ISP Total server solutions LLC
   Usage Type Data Center/Web Hosting/Transit
   ASN AS46562
   Hostname(s) mm.s1.mta1.max-sender.com
   Domain Name totalserversolutions.com
   Country 🇺🇸 United States of America
   City Phoenix, Arizona

2. VirusTotal: 1/91 (Flagged Phishing by alphaMountain.ai)
3. Hybrid Analysis: 0/6
4. Cisco Talos: Neutral

# Microsoft AntiSpam Delivery Verdict:

RF:JunkEmail

# Correlate headers with the message

Subject and Context Analysis

# Subject: GIRL WITH A PEARL EARING NFT!!!

. Not even know the sender name.
. Get email of user from Linkedin.
. There are two main links in an email body that were trying to hide in a fake link text

Pretext: the "found your email on LinkedIn" claim, the "millions of emails" line, the % split pitch, and the unnamed "Sir Sapphire" are all social-engineering and scraped-list indicators. The subject's all-caps, exclamation marks, and "EARING" typo fit the same pattern.

# <a href="https://www.s1.mta1.max-sender.com/1bcy1d0/3e17/21du1e0/819bs1f2.html">https://opensea.io/collection/the-girl-with-a-pearl-earring</a>

# <a href="https://www.s1.mta1.max-sender.com/df/f3m3d3ai140l103/80bey116.html">www.thesapphirestudio.com</a>

# Analyzing URLS

https://www.s1.mta1.max-sender.com/1bcy1d0/3e17/21du1e0/819bs1f2.html

https://www.s1.mta1.max-sender.com/df/f3m3d3ai140l103/80bey116.html

https://www.s1.mta1.max-sender.com/94x9e/3cefyf5tb8/8073.gif

1. Both links: VirusTotal 2/91 (Fortinet, Forcepoint ThreatSeeker flagged as phishing); no result on Talos or Hybrid Analysis; urlscan.io DNS error (links appear dead, the email is from 2022).

2. The plain-text part of the email lists the same tracker URLs, which shows the display-text mismatch clearly.

3. Tracking pixel: https://www.s1.mta1.max-sender.com/94x9e/3cefyf5tb8/8073.gif. A remote GIF in the HTML body that confirms the address is live when loaded.

# Verdict:

Suspicious (Low-Confidence, Most of the links are dead because this email is from 2022)

# Reason

Deceptive link text: the display text differs from the real URL (an ESP tracking link).

Malformed From/Reply-To with a double @.

Brand mismatch between the sender domain and the body.

Blank page on the sender domain.

SPF and DKIM not aligned with the visible From domain;

Microsoft marked it as junk.

Unsolicited, scraped-list style pretext.
