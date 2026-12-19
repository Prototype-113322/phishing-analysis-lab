# Phishing Email Analysis Lab

A collection of phishing/spam email triage cases: header and authentication analysis (SPF/DKIM/DMARC), sender and domain reputation checks, URL and attachment review, IOC extraction, and recommended actions for each sample.

Each case folder contains:
- `analysis.md` — raw, working-notes-style analysis (headers, lookups, reasoning)
- `report.md` — the finished triage report (summary, findings, IOCs, recommended actions)
- `sample.eml` — the original email sample
- `images/` — supporting screenshots (VirusTotal, WHOIS, etc.), where collected

## Cases

| # | Subject | Impersonated / Theme | Verdict |
|---|---|---|---|
| [case-01](./case-01) | Urgent: Your PayPal Account Has Been Limited | PayPal (typosquat domain) | Phishing |
| [case-02](./case-02) | [Action Required] Your account has been limited | PayPal (lab/synthetic sample) | Phishing — True Positive |
| [case-03](./case-03) | GIRL WITH A PEARL EARING NFT!!! | NFT promo / malformed sender | Suspicious (low confidence) |
| [case-04](./case-04) | Play & Win Big with 400% Bonus + 100 Free Spins! | Casino spam via abused Firebase subdomain | Malicious spam/scam |
| [case-05](./case-05) | Recent Login Attempt | Coinbase (callback phishing / TOAD) | Malicious — True Positive |
| [case-06](./case-06) | RE: Your Declined Transaction (Norton) | Norton | Phishing / Brand Impersonation |
| [case-07](./case-07) | Natural vision restoration protocol... | Spoofed sender, malicious shortened links | Malicious — True Positive |
| [case-08](./case-08) | Fake Google Calendar invite | Credential/malware delivery lure | Analysis in progress (no formal report yet) |

Cases are numbered in the order they were worked.
