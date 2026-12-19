# Initial Information:

1. From: Coinbase ID <info@pandabrosse[.]com>
2. To: phishing@pot
3. Subject: Recent Login Attempt
4. Date: Tue, 24 Feb 2026 02:15:32 +0000

# Analysis Start:

# Header Analysis

# Sender Username is Coinbase ID

- Coinbase is a legit crypto trading platform and legit domain is coinbase.com
- But Sender domain is completely different from coinbase domain.
- Sender domain is Panda Brosse is a professional manufacturer of painting brushes, rollers, and decorating tools based in Algiers, Algeria. DKIM-signed with d=pandabrosse.com and DMARC-aligned, so the sender controls this domain's keys or SES account. This indicates a compromised or abused account, not simple spoofing.

# Authentication Result:

```
 Authentication-Results: spf=pass (sender IP is 54.240.3.27)
 smtp.mailfrom=eu-west-1[.]amazonses[.]com; dkim=pass (signature was verified)
 header.d=pandabrosse[.]com;dkim=pass (signature was verified)
 header.d=amazonses[.]com;dmarc=pass action=none
 header.from=pandabrosse[.]com;compauth=pass reason=100 
```

1. SPF = Pass

- This email was sent from 54[.]240[.]3[.]27
- IP is authorized by spf record for smtp.mailfrom=eu-west-1[.]amazonses[.]com
- It indicates the sending server was authorized to send mail for that envelope sender domain.
- SPF Passing does not prove that email is safe.

2. DKIM = Pass

- Signature is verified and associated with amazonses.com
- The message's signed content was not modified in a way that would invalidate the signature.
- Passing DKIM does not prove that email is safe

- (header[.]d=amazonses[.]com)

- This identifies the domain used in the DKIM signature.

- amazonses[.]com is associated with Amazon Simple Email Service (SES), an email-sending service.

- A DKIM signature from Amazon SES can be legitimate, but it does not prove the email itself is trustworthy.

3. DMARC = Pass

- DMARC passed: the message satisfied DMARC authentication requirements.
- DMARC checks whether SPF or DKIM passes with the required alignment to the visible From domain, pandabrosse[.]com.
- action=none means no quarantine or rejection action was applied under DMARC.

# Sender Domain Analysis

(pandabrosse[.]com) // Legitmate Domain but likely abused

- VirusTotal: 0/91, Creation Date 4 years ago
- CiscoTalos Web Reputation: Favorable
- Hybrid Analysis: 0/6, Threat Score 60/100: Suspicious Flag
- WhoIs:
  - Creation Date: 2022-06-09T09:07:07Z
  - Updated Date: 2026-06-29T10:10:23Z
- Public Info: Panda Brosse is a professional manufacturer of painting brushes, rollers, and decorating tools based in Algiers, Algeria
- Domain IP - 188[.]114[.]97[.]3
  - Abuse IP: . Confidence of Abuse is 0%
  - IP Reputation: Good

# Reply-To Vs From

Reply-To: Absent
From: info@pandabrosse[.]com

Reply go to the From address

# Message Id

Id:0102019c8d6e2898-5cdd9283-9fe2-4b65-972e-df0719b40cc4-000000@eu-west-1.amazonses[.]com

- This Email is sent from Amazon Simple Email Infrastructure

# Return Path vs From

Return-Path: 0102019c8d6e2898-5cdd9283-9fe2-4b65-972e-df0719b40cc4-000000@eu-west-1[.]amazonses[.]com

- This Email return path is from Amazon Simple Email Infrastructure

# Microsoft-Antispam-Mailbox-Delivery

- rf = Junk Email

# Email Delivery Time: Tue, 24 Feb 2026 02:15:32 +0000

# Email Content Analysis

- Generic greeting, no recipient name.
- Details about Recent Login
- Date: February 23, 2026 09:15 PM
- Location: Morocco
- Device: Samsung Galaxy A53
- Recipient is a honeypot address, so no real account exists
- Phone Number for support call: +1 888 541 8460
- Suspected callback-phishing number, No relation to CoinBase call support number
- Calling the number would connect the victim to an attacker, who would attempt social engineering to steal credentials or funds.
- No Url Links
- No Pixel Tracking
- Logo but without any url attachment

# IOC TABLE

Type Value
Sender info@pandabrosse[.]com
Domain pandabrosse.com
Sending IP 54[.]240[.]3[.]27
SES Message ID 0102019c8d6e2898-5cdd9283-...
Phone +1 888 541 8460

# Verdict

- Malicious: callback phishing (vishing/TOAD), Coinbase brand impersonation
- Make email seems like urgency by using sentences like details about recent login.
- The sender controls this domain's keys or SES account. This indicates a compromised or abused account, not simple spoofing.

# Mitigation

- Block domain and phone number
- Check if someone calls on that number, If they do then guide them to block phone number
- Blocking the sender and sending IP, reporting abuse to AWS, and notifying Panda Brosse.
- Register Complain about this number to Call Id Services to mark them as spam call.
