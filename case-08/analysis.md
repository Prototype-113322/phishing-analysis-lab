# Public Info

From: Ana Woolery <anawoolery@linksofttech.com>
To: redacted@redacted.com
Subject: Invitation: Dear Quote Number QGFM33063 approval granted @ Fri Jun 5, 2026 2:29am (GMT-4) (redacted@redacted.com)
Date: Thu, 04 Jun 2026 17:29:48 +0000
Sender: Google Calendar <calendar-notification@google.com>

# Authentication Result:

```
 Authentication-Results: spf=none (sender IP is 209.85.161.69)
 smtp.mailfrom=linksofttech.com; dkim=pass (signature was verified)
 header.d=google.com;dkim=pass (signature was verified)
 header.d=linksofttech-com.20251104.gappssmtp.com;dmarc=none action=none
 header.from=linksofttech.com; 
```

- SPF = None (Sender Domain SPF Record not found)
- DKIM = Pass (Signature was Verified because of d=google.com)
- DMARC = None
- Microsoft-Antispam-Mailbox-Delivery: RF = JunkEmail

# Keypoint Related to Google Calendar Email:

Google Calendar notifications and event invitations are typically sent from calendar-notification@google.com or calendar@google.com.

# Domain Analysis:

(anawoolery@linksofttech.com)

- URLScan: HTTP 400 Error (DNS Error - Could not resolve domain)
- Hybrid Analysis: Domain Does not exist
- VirusTotal: 0/92 Fortinet flagged as Spam
  - VirusTotal Relation Tab:
    Last DNS Record:
    google-site-verification=U2XB8f9PPqHx6yFN7S0fjv-rkakOSzG9lTDPPopuKHk
    ns1.dyna-ns.net VT 0/92
    fab3a1bb443b06d8159ec85825f648768da561b8eeb32d48eae0badd1f007472 (SHA-256 of Communicating File)
    59/70 security vendors flagged this file as malicious
    - peexe
    - long-sleeps
    - service-scan
    - persistence
    - self-delete
    - spreader
    - checks-user-input
    - detect-debug-environment
    - checks-cpu-name

    ns2.dyna-ns.net - VT 0/92 (Certego flagged as Suspicious) - File Communicating - File Hash: 7f6149d0e4086463607330db096b13aec60f27f4f43f2926912ab1cdaae4a98c
    62/72 security vendors flagged this file as malicious
    - peexe
    - long-sleeps
    - service-scan
    - persistence
    - self-delete
    - spreader
    - checks-user-input
    - detect-debug-environment
    - checks-cpu-name
    * Hybrid Analysis (0/4) - This report has 8 indicators that were mapped to 5 attack techniques and 2 tactics. (C2 and Execution) - URLScan : Verdict: No Classification
      You've requested a page on a website (ns2.dyna-ns.net) that is on the Cloudflare
      network. Cloudflare is currently unable to resolve your requested domain
      (ns2.dyna-ns.net). There are two potential causes of this:

# Email Content Analysis

```
 * Most likely: if the owner just signed up for Cloudflare it can take a few
  minutes for the website's information to be distributed to our global
  network.
* Less likely: something is wrong with this site's configuration. Usually this
  happens when accounts have been signed up with a partner organization (e.g.,
  a hosting provider) and the provider's DNS fails. 
```

- WhoIs:
  Create date: 2025-02-28 00:00:00
  Domain name: linksofttech.com
  Update date: 2026-03-01 00:00:00
  Expiry date: 2027-02-28 00:00:00
