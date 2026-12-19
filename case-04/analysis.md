# Original Email

To: phishing[@]pot
From: ?UTF-8?B?8J+Mtu+4jyBTcGljeSBDYXNpbm8=?= <noreply[@]terds-b4be0.firebaseapp[.]com>
Subject: Play & Win Big with 400% Bonus + 100 Free Spins!
Date: Wed, 25 Feb 2026 01:17:34 +0000

# Header Analysis

// Authentication Result

1. spf=pass (sender IP is 209[.]85[.]167[.]198) smtp.mailfrom=terds-b4be0.firebaseapp[.]com

```
 # Reason: Ip is authorized by SPF Record for terds-b4be0.firebaseapp[.]com. It indicates the sending server was authorized to send mail for that envelope sender domain. SPF passing does not by itself prove that the email is legitimate. 
```

2. dkim=pass (signature was verified)
   header.d=firebaseapp[.]com;

```
 # Reason: The email contained a DKIM signature. The receiving mail server successfully verified the signature. The signature was associated with firebaseapp[.]com. 
```

3. dmarc=permerror action=none
   header.from=terds-b4be0.firebaseapp[.]com;compauth=pass reason=111

```
 # Reason: There was a permanent problem with the dmarc evaluation. compauth=pass means Microsoft considered the overall authentication evidence sufficient for its composite-authentication check. But this doesn't mean dmarc passed. 
```

// Sender Domain Analysis
terds-b4be0.firebaseapp[.]com

1. VirusTotal 0/92 (LevelBlue Flagged as Suspicious)

2. Cisco Talos Neutral

3. Hybrid Analysis 1/6 (URL
   Probability of Phishing
   99%)

# Reply To vs From:

Reply-To: no-reply[@]Spicy[.]com
From: ?UTF-8?B?8J+Mtu+4jyBTcGljeSBDYXNpbm8=?= <noreply[@]terds-b4be0.firebaseapp[.]com>

Decoded Sender Name:
🌶️ Spicy Casino

```
 Also, Reply-to domain is not matched with from domain. Replies go to other domain 
```

# Casino Domain Analysis

Spicy[.]com // unrelated to the campaign; likely chosen to look plausible

```
 Domain:
spicy[.]com
Registered On:
1995-06-14
Expires On:
2034-06-13
Updated On:
2025-06-23 
```

# Content Analysis in Email Body

```
 Your VIP Welcome Package is Waiting – 400% Bonus + 100 Free Spins

PREMIUM ONLINE CASINO

🎰 400% WELCOME BONUS

100 FREE SPINS

Hello rodrigo-fp[@]hotmail.com,

Your exclusive welcome package is ready! Deposit just $20 and boost your balance up to $2,000.

Use promo code SPICY1 and receive a massive 400% match bonus plus 100 Free Spins.

CLAIM YOUR BONUS

Why Players Choose SpicyJackpots:

3000+ International Casino Games
Weekly Slot Releases & Mega Jackpots
VIP Rewards & Cashback Offers
Fast & Secure Withdrawals
24/7 Multilingual Support

DEPOSIT & PLAY NOW

Minimum deposit $20. Max bonus $2,000. Wagering requirements apply.
18+ only. Terms & Conditions

You are receiving this email because you registered at SpicyJackpots.
Please gamble responsibly.

Unsubscribe 
```

2. It's all about scam, Trying to make person care about this deal by making 100 Spins free but you have to pay $20 First so that you can achieve 400% bonus.

3. The plain-text part addresses rodrigo-fp[@]hotmail[.]com; the HTML part addresses phishing[@]pot

# URL ANALYSIS in Email Body

```
 hxxps://is[.]gd/ZN3ziy

hxxp://www.w3[.]org/TR/xhtml1/DTD/xhtml1-transitional.dtd

hxxp://www.w3[.]org/1999/xhtml

hxxp://cdn[.]mcauto-images-production[.]sendgrid[.]net/6a583904b7e21994/cb9a9237-3864-4383-b7c2-a934ab1159dc/600x800.png

//cdn[.]mcauto-images-production.sendgrid[.]net/6a583904b7e21994/cb9a9237-3864-4383-b7c2-a934ab1159dc/600x800.png

hxxp://cdn[.]mcauto-images-production.sendgrid[.]net/6a583904b7e21994/1de27630-9254-48a5-9096-1523c3c0a2f7/1200x583.png

//cdn[.]mcauto-images-production[.]sendgrid[.]net/6a583904b7e21994/1de27630-9254-48a5-9096-1523c3c0a2f7/1200x583.png

hxxp://quibusdam[.]sa[.]com/t/[unsb]

hxxp://quibusdam[.]sa[.]com/track/[open] 
```

1st Link:

1. This link is used in most of the button like Claim your bonus, Terms and Condition, Deposit and Play
2. Using Url Shortener.
3. Shortener provider disabled the link for abuse
4. This link is hidden in a rectangle shape icon.
5. Virus Total: 2/91 (GrindinSoft: Phishing)
6. HybridAnalysis 1/6 (CleanDNS Flagged as Suspicious, Alleged Phishing)
7. Original URL After shortener: hxxps://www.sehigh[.]com/G6M1Z8X/2TJP3S5C/?source_id=88&sub1=88
   VirusTotal: 8/91, (Malicious/Phishing)
   CiscoTalos: Untrusted
   Hybrid Analysis: 2/6 (100/100 Threat Score, Malicious)
   Domain:
   sehigh.com
   Registered On: 2024-10-02
   Expires On: 2027-10-02
   Updated On: 2026-10-03
   Status: client transfer prohibited
8. Submitted URL: hxxps://www.sehigh[.]com/G6M1Z8X/2TJP3S5C/ 2yr old
9. Effective URL: hxxps://spicyjackpot27[.]com/ 1yr old
   Web Reputation: Questionable
   VirusTotal: Malicious

Second Link:

1. Standard HTML Boiler Plate

Third Link:

1. Standard HTML Boiler Plate

Fourth Link:
Its a image of Spicy Casino

Fifth Link is also an Image

Sixth Link is also an Image

Seventh Link
// hxxp://quibusdam[.]sa[.]com/t/[unsb]
This link is hidden in a unsubscribe button
VirusTotal 1/91 (Fortinet Flagged as Phishing)
Other 3rd Party Analyzer showing that this domain doesn't exist.

Eight Link:
// hxxp://quibusdam[.]sa[.]com/track/[open]
Tracking pixel

# Phishing Campaign Indicators

1. # Sender Address

   Indicator: noreply[@]terds-b4be0[.]firebaseapp[.]com
   Role: From address
   Evidence: SPF/DKIM pass for Firebase, not the brand
   Action: Block this exact subdomain

2. # Reply-To

   Indicator: no-reply[@]spicy[.]com
   Role: Mismatched reply address
   Evidence: Differs from the From domain
   Action: Monitor — low priority

3. # URL Shortener

   Indicator: hxxps://is[.]gd/ZN3ziy
   Role: Used by all buttons
   Evidence: Disabled by is.gd for abuse
   Action: Block and report

4. # Redirector

   Indicator: hxxps://www[.]sehigh[.]com/G6M1Z8X/2TJP3S5C/?source_id=88&sub1=88
   Role: Tracking / affiliate redirect hop
   Evidence: VirusTotal: 8/91; Hybrid Analysis: 100/100
   Action: Block domain

5. # Landing Site

   Indicator: hxxps://spicyjackpot27[.]com/
   Role: Final destination
   Evidence: VirusTotal flagged as malicious; reputation questionable
   Action: Block domain

6. # Tracker

   Indicator: hxxp://quibusdam[.]sa[.]com/track/[open]
   Additional Path: /t/[unsb]
   Role: Open tracking and fake unsubscribe
   Evidence: Unfilled placeholders; VirusTotal: 1/91
   Action: Block domain

7. # Sending IP

   Indicator: 209[.]85[.]167[.]198
   Role: Google mail relay
   Evidence: mail-oi1-f198.google.com; shared Google infrastructure
   Action: Do not block

8. # Promo Code
   Indicator: SPICY1
   Role: Campaign identifier
   Evidence: Found in the email body
   Action: Use for threat hunting only

# Final Verdict and Assessment

Verdict: Malicious / phishing campaign

# Key Findings

- The From address uses a Firebase subdomain rather than the apparent brand's domain.
- SPF/DKIM authentication does not establish that the sender is legitimate.
- Multiple URLs use shortening and redirect infrastructure to obscure the destination.
- The redirector and landing site have strong malicious reputation indicators.
- The unsubscribe endpoint appears to be used for tracking.
- The sending IP belongs to shared Google infrastructure and should not be blocked.
- SPICY1 is useful for campaign hunting but is not a standalone blocking indicator.

# Mitigation:

- Block the Sender Domain, URLs
- Check if the email has been sent to others in company.
- Check if user has opened the url.
- Reporting abuse to google(firebase) and is.gd

# Recommended Blocking IOCs

- terds-b4be0[.]firebaseapp[.]com
- is[.]gd/ZN3ziy
- sehigh[.]com
- spicyjackpot27[.]com
- quibusdam[.]sa[.]com
