# Phishing Triage Report

| Field | Value |
|---|---|
| **Subject** | Recent Login Attempt |
| **Received** | Tue, 24 Feb 2026 02:15:32 +0000 |
| **Reported via** | Honeypot mailbox (phishing@pot) |
| **Classification** | Phishing, callback phishing (vishing/TOAD) |
| **Impersonated brand** | Coinbase |
| **Verdict** | **Malicious (true positive)** |
| **Severity** | Medium |
| **Confidence** | High on phishing; medium on "compromised account" (inferred) |
| **User impact** | None observed (honeypot recipient, no real account) |

## Summary

The email poses as a Coinbase security alert about a login from Morocco on a Samsung Galaxy A53. Its only call to action is to phone +1 888 541 8460 "immediately." It comes from `info@pandabrosse[.]com`, the domain of an Algerian brush manufacturer unrelated to Coinbase. It passes SPF, DKIM, and DMARC because it was sent through Amazon SES with the sender domain's DKIM signature. The message contains no links, so URL scanners have nothing to flag.

## Key Findings

1. **Brand mismatch:** the display name "Coinbase ID" is paired with an unrelated domain. Coinbase's legitimate domain is coinbase[.]com.
2. **Authentication passes but doesn't mean safe:** SPF, DKIM (`d=pandabrosse[.]com` and `d=amazonses[.]com`), and DMARC all pass. DMARC aligns to the brush company's domain, not Coinbase.
3. **Likely compromised or abused sender infrastructure:** a valid DKIM signature for `pandabrosse[.]com` means the sender controls that domain's keys or the SES account. This points away from simple spoofing. It is an inference and should be confirmed with the domain owner.
4. **Callback-phishing design:** the phone number is the payload. There are no URLs or tracking pixels, and the logo is a base64-embedded image, which avoids remote-content and image-reputation checks.
5. **Social engineering:** urgency ("call us immediately") plus a fabricated foreign login. The generic greeting ("Hi,") shows the sender doesn't know the recipient.
6. **Fabricated event:** the "login" time (23 Feb 09:15 PM EST) equals the send time (24 Feb 02:15 UTC), and the recipient is a honeypot with no account.
7. **Mail platform verdict:** SCL:9 and delivered to Junk (`RF:JunkEmail`).
8. **Reputation is mixed:** the domain is 4 years old with clean VirusTotal (0/91) and favorable Talos. Hybrid Analysis shows a 60/100 "Suspicious" flag. Clean reputation fits an abused legitimate domain.

## Indicators of Compromise

| Type | Value |
|---|---|
| Sender address | info@pandabrosse[.]com |
| Sender domain | pandabrosse[.]com |
| Domain IP | 188[.]114[.]97[.]3 |
| Sending IP | 54[.]240[.]3[.]27 |
| Envelope sender | 0102019c8d6e2898-5cdd9283-9fe2-4b65-972e-df0719b40cc4-000000@eu-west-1[.]amazonses[.]com |
| SES Message ID | 0102019c8d6e2898-5cdd9283-9fe2-4b65-972e-df0719b40cc4-000000 |
| Phone number | +1 888 541 8460 (suspected, not yet corroborated) |

## Recommended Actions

### Containment
- Block the sender address and domain at the mail gateway.
- Block the phone number where telephony or proxy controls allow.
- Do not block 54[.]240[.]3[.]27 (shared Amazon SES infrastructure). Block by sender and domain instead.

### Scoping
- Search mail logs for other recipients of this sender, domain, SES message ID pattern, or phone number.
- If any recipient called the number, warn them, advise a password and 2FA reset, and check for remote-access software or fund movement.

### Reporting
- Report abuse to AWS (abuse@amazonaws[.]com) with the full headers.
- Notify Panda Brosse that their domain or SES account is likely compromised.
- Report the number to caller-ID/spam services (low priority).

### Verification (open items)
- Check the number against scam-report sources and Coinbase's official support page (typed manually, not via the email).
- Confirm the compromise with Panda Brosse's response.

## Verdict

**Malicious: callback phishing (vishing/TOAD) impersonating Coinbase, sent from likely compromised or abused sender infrastructure.** No user impact observed.
