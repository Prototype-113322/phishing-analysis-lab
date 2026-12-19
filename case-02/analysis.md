Public Info
To: dana.ruiz@corp.lab
From: PayPal Security: no-reply@paypa1-support.test
Subject: [Action Required] Your account has been limited

Analysis Start

Header Analysis

Authentication Result:

1. SPF = Fail (sender IP is 198.51.100.42) (smtp.mailfrom=secure-paypa1-support.test)
2. DKIM = None
3. DMARC = Fail (p=reject) header.from=paypa1-support.test
   The domains don't align, which is why DMARC fails regardless.
   Delivery despite DMARC p=reject is an anomaly worth noting, probably a lab configuration.

Received:
secure-paypa1-support.test Ip = 198.51.100.42
secure-paypa1-support.test, shown as "unknown" (no reverse DNS), and it matches the Return-Path domain, not the From domain.

From vs Return Path: (Domain Not Matched)
Return Path: billing@secure-paypa1-support.test
From: no-reply@paypa1-support.test

Reply-to vs From: (Domain not matched)
Reply-to - recover@account-verify-center.test
From - no-reply@paypa1-support.test

Reply-To domain (account-verify-center.test) is the same as the first link, so replies and clicks go to the same infrastructure.

Impersonation Of Brand:
Paypal

Domain Analysis:

paypa1-support.test

1. Typosquatting (Replace l from paypal to 1)
2. Fake Domain (Original paypal domain is paypal.com)
3. VirusTotal --> Domain doesn't exist
4. MX-Tool --> Not Exist
5. Cisco Talos --> Unknown

IP Analysis

1. Ip Absue -> 198.51.100.42 (It is in TEST-NET-2 (198.51.100.0/24), a reserved documentation range (RFC 5737), which explains the clean or neutral results.)
2. VirusTotal -> 0/91 vendors flagged
3. Cisco Talos -> Reputation Neutral

Content Analysis:

1. General Greeting (Dear Customer -> They don't even know the name of Recipient)
2. Hiding links in sentence:
   a. Click here to restore your account
   b. If you did not request this, please still verify at
   http://198.51.100.42/verify to secure your account.
3. Second URL uses a raw IP instead of a domain, and it's the same IP as the sending host
4. Sense of Urgency that they were giving a deadline of 24 hours

Email Body Analysis:

There are 2 urls in a Email Body.

1. http://account-verify-center.test/login?id=8842&amp;ref=ppl
   No Https protection
   3rd Party Security Tools can't detect it because reserved .test TLD and TEST-NET IP, so no real data exists.
   id=8842&amp;ref=ppl --> Looks like a per victim tracking id
   &amp is HTML Encodingso the real URL has &.
2. http://198.51.100.42/verify
   No https protection
   3rd Party Security Tools can't detect it because reserved .test TLD and TEST-NET IP, so no real data exists.

Assessed malicious, high confidence, based on auth failures, lookalike domains, IP-literal URL, and urgency language.

Total 3 domains and 1 IP are in Email

1. account-verify-center.test
2. 198.51.100.42
3. secure-paypa1-support.test
4. paypa1-support.test

None of them belongs to Paypal

File Attachement Analysis:
File Name: account_statement.txt
SHA-256 7e7f40bbc610a6aff2a1a5226c317f903e05748732651267e7c9b643a4f38702

Verdict:
Phishing Email
