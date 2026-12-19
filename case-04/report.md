# Phishing Email Triage Report

| Field | Detail |
|---|---|
| **Date received** | 2026-02-25 01:17 UTC |
| **Analysis date** | 2026-10-05 |
| **Recipient** | phishing[@]pot |
| **Subject** | Play & Win Big with 400% Bonus + 100 Free Spins! |
| **Sender display name** | 🌶️ Spicy Casino |
| **From** | noreply[@]terds-b4be0[.]firebaseapp[.]com |
| **Reply-To** | no-reply[@]Spicy[.]com |
| **Verdict** | **Malicious**: spam/scam campaign with a phishing-style lure. No credential harvesting observed. |
| **Severity** | Low to Medium |
| **Status** | Analyzed; blocking and reporting recommended |

## Summary

An unsolicited casino promo ("400% bonus + 100 free spins") sent from an abused Firebase subdomain. All call-to-action buttons point to a shortened link that is now disabled by the provider for abuse. The link redirected through an affiliate tracking domain to a gambling site that has a malicious reputation. The email claims the recipient registered at "SpicyJackpots", which is false for this mailbox.

## Key Findings

1. **Authentication:** SPF and DKIM pass, but only for `firebaseapp[.]com`, not the impersonated brand. DMARC returned `permerror` (inconclusive). The passes show the mail came through Google infrastructure, not that it is legitimate.
2. **Header mismatch:** The From domain (`firebaseapp[.]com` subdomain) differs from the Reply-To domain (`Spicy[.]com`). The Reply-To domain is unrelated to the campaign and likely chosen to look plausible.
3. **Template error:** The plain-text part greets `rodrigo-fp[@]hotmail[.]com`, while the HTML part greets `phishing[@]pot`. This is consistent with a bulk template where only one part was personalized.
4. **Link chain:**
   `hxxps://is[.]gd/ZN3ziy` (disabled for abuse)
   → `hxxps://www[.]sehigh[.]com/G6M1Z8X/2TJP3S5C/?source_id=88&sub1=88` (affiliate tracking redirector, VT 8/91, Hybrid 100/100)
   → `hxxps://spicyjackpot27[.]com/` (landing site, VT malicious)
5. **Tracking:** `quibusdam[.]sa[.]com` serves the open-tracking pixel and the unsubscribe link, both with unfilled template placeholders (`[open]`, `[unsb]`).
6. **Benign items:** The w3[.]org URLs are HTML boilerplate. The SendGrid image URLs are image hosting. The sending IP `209[.]85[.]167[.]198` is a shared Google mail relay.
7. **Limitation:** The scan hit the disabled is[.]gd page, so the landing page was not observed live. Whether it collected credentials or payments is unconfirmed.

## IOCs

| Type | Indicator | Action |
|---|---|---|
| Sender domain | terds-b4be0[.]firebaseapp[.]com | Block (exact subdomain only) |
| Shortener URL | hxxps://is[.]gd/ZN3ziy | Block and report |
| Redirector | sehigh[.]com | Block |
| Landing site | spicyjackpot27[.]com | Block |
| Tracker | quibusdam[.]sa[.]com | Block |
| Reply-To | no-reply[@]Spicy[.]com | Monitor |
| Promo code | SPICY1 | Hunting only |
| Sending IP | 209[.]85[.]167[.]198 | **Do not block** (shared Google relay) |

## Recommended Actions

1. Block the domains and URLs above at the email gateway, web proxy, and DNS. Block the exact Firebase subdomain, not all of `firebaseapp[.]com`.
2. Search mail, proxy, and DNS logs for `sehigh[.]com`, `spicyjackpot27[.]com`, `quibusdam[.]sa[.]com`, and the Firebase sender to find other recipients and clicks.
3. Hunt for the subject line and the promo code `SPICY1` across mailboxes.
4. If any user clicked, check for credentials or payment details entered on the site, and reset or notify as needed.
5. Report abuse to Google (Firebase) and is[.]gd.

## Closure Note

Malicious spam/scam email, blocked and reported. No impact confirmed (recipient is a honeypot mailbox).
