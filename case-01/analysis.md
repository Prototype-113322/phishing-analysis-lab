Public Info:
To ---> ozania@company.com
From ---> security@paypa1-security.com
Subject ---> Urgent: Your PayPal Account Has Been Limited

Analysis Start:

Header Analysis:
Authentication Result:
SPF = FAIL
DMARC = FAIL
DKIM = None

From and Return Path are same

Received:
From: mailserver.paypa1-security.com --> IP: 185.153.196.42

Domain Analysis:
paypa1-security.com

1. Typosquatting Attacks (Using 1 instead of l)
2. Malicious domain
3. IP is not malicious by cross checking with Virustotal, Cisco Talos and AbuseIPdb but that doesn't prove that URL is safe.
4. SPF failing proves that the IP is not authorized by the domain's SPF record

Content analysis

1. Generic greeting ("Dear Customer") instead of your name
2. Impersonated brand: PayPal
3. Threat of consequence plus a time limit (the 24-hour expiry)
4. No personalization, no account detail
5. Mismatch between the visible text and the destination

Email Body Analysis:

1. Common Social Enginnering words like We detected unusual activity in your PayPal account. To avoid permanent limitation, verify your account now:
2. URL: http://paypa1-verify-security.com/login.html
3. URL is Malicious by cross-checking with multiple security platforms, Credential Harvesting Page

Final Verdict:
Email is Phishing
