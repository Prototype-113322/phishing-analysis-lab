# Phishing Triage Report: Norton Brand Impersonation

| Field | Details |
|---|---|
| **Verdict** | Malicious: Phishing / Brand Impersonation |
| **Impersonated brand** | Norton |
| **Email date** | Tue, 10 Feb 2026 03:47:39 +0000 |
| **Subject** | RE: Your Declined Transaction (Norton) |
| **From** | "Security Alert." `oyDqPUfm[@]rare[.]smartwebing[.]com` |
| **Return-Path** | `3ir4sy4iugpl[@]rare[.]smartwebing[.]com` |
| **Reported to** | phishing@pot |
| **Delivery result** | Junk folder (`RF: JunkEmail`) |
| **Reply-To** | None |

---

## 1. Summary

An unsolicited email impersonating Norton claims the recipient's security subscription has expired and urges them to renew. The sender domain has no relation to Norton, failed SPF and DMARC at the original hop, and is categorized as phishing by several vendors. The email was delivered to Junk. Both links point to the same attacker-controlled host.

---

## 2. Authentication Results

- **Original hop (ARC header, IP `23[.]81[.]33[.]40`):** SPF FAIL, DKIM NONE (not signed), DMARC FAIL (`p=none`).
- **Final hop:** SPF, DMARC and compauth show "pass", but this comes from the Microsoft 365 relay (`52[.]101[.]126[.]93`), not the original sender.
- **The ARC result is authoritative.** The sender was not an authorized server for `rare.smartwebing.com`.
- DMARC `p=none` meant no rejection, so the email was delivered to Junk instead of being blocked.
- Even a pass would only prove the attacker controls `smartwebing.com`, not that the email came from Norton.

---

## 3. Sender and Infrastructure Analysis

### Domain

| Check | Result |
|---|---|
| VirusTotal (`rare.smartwebing.com`) | 6/92 flagged malicious/phishing |
| Categories | Forcepoint: web and email spam; Sophos: phishing and fraud; Webroot: phishing and other frauds; alphaMountain.ai: phishing, spam |
| WHOIS (`smartwebing.com`) | Created 2025-05-09; updated 2026-06-20; DNSSEC signedDelegation; clientTransferProhibited |
| VirusTotal first seen | 2026-01-26 |
| Other tools (urlscan, Hybrid Analysis) | No results |

VirusTotal at 6/92 is low, but the detections come from vendors that are reliable for phishing (Sophos, Webroot, Forcepoint).

### Related hostnames (VirusTotal)

| Hostname | Detections |
|---|---|
| `colon[.]smartwebing[.]com` | 8/91 |
| `smartwebing[.]com` | 9/91 |
| `www[.]smartwebing[.]com` | 10/91 |
| `mail[.]smartwebing[.]com` | 0/91 (clean) |

3 of 4 related hostnames are flagged.

### Sending IP `23[.]81[.]33[.]40`

- Cisco Talos: Neutral
- AbuseIPDB: 0% confidence of abuse
- A neutral or clean reputation on a throwaway sending IP is common and does not offset the other evidence.

---

## 4. Email Content Analysis

- No greeting. The sender does not appear to know the recipient's Norton username.
- Subject says "Declined Transaction" but the body is about an expired subscription (lure mismatch).
- Fake `RE:` prefix suggests a reply thread that does not exist.
- Display name "Security Alert." with a random local part (`oyDqPUfm`).
- Sender domain has no relation to Norton.
- Urgency language: "System Alert: Protection Inactive", "Your security subscription has expired."
- Two links: one on the "Unsubscribe" button and one on the "Renew Now" text. Both go to `rare[.]smartwebing[.]com` with long random path tokens.

---

## 5. URL Analysis

| # | URL | VirusTotal |
|---|---|---|
| 1 | `hxxps://rare[.]smartwebing[.]com/4bWTOr2550Uncw278gmbcogfhdr551WPSMNRBTZQQDWLY26EXCJ11906Q9` | 6/92 |
| 2 | `hxxps://rare[.]smartwebing[.]com/5FZlrM2550uCSj278mcapcxituz551LUPACDBBDBDFSGY26GEXT11906w9` | 6/92 |

- The domain does not resolve at the time of analysis.
- **Hypotheses (not confirmed):** takedown after abuse reports, cloaking or geo-fencing, or one-time per-recipient URLs (the random tokens are consistent with this).
- **Landing page:** not retrieved or detonated. The "Renew Now" lure suggests a payment or credential harvest, but this is inferred from the lure, not observed.

---

## 6. Impact Assessment

- Delivered to Junk; the message was not placed in the inbox.
- User interaction: **not yet confirmed.** Pending check of proxy/DNS logs for clicks on either URL.
- Other recipients: **pending** mail log search.

---

## 7. Indicators of Compromise (defanged)

**Email**
- `oyDqPUfm[@]rare[.]smartwebing[.]com`
- `3ir4sy4iugpl[@]rare[.]smartwebing[.]com`
- Display name: `Security Alert.`
- Subject: `RE: Your Declined Transaction (Norton)`

**Domains**
- `rare[.]smartwebing[.]com`
- `smartwebing[.]com`
- `colon[.]smartwebing[.]com`
- `www[.]smartwebing[.]com`
- `mail[.]smartwebing[.]com` (0/91; blocked as part of the apex)

**IPs**
- `23[.]81[.]33[.]40` (original sending IP)
- `52[.]101[.]126[.]93` (Microsoft 365 relay; legitimate, not malicious)

**URLs**
- `hxxps://rare[.]smartwebing[.]com/4bWTOr2550Uncw278gmbcogfhdr551WPSMNRBTZQQDWLY26EXCJ11906Q9`
- `hxxps://rare[.]smartwebing[.]com/5FZlrM2550uCSj278mcapcxituz551LUPACDBBDBDFSGY26GEXT11906w9`

---

## 8. Recommended Actions

**Containment**
- [ ] Block the apex `smartwebing.com` and all subdomains at the email gateway, proxy and DNS.
- [ ] Block sender address `oyDqPUfm[@]rare[.]smartwebing[.]com`.
- [ ] Search mail logs for other recipients from this sender or domain.
- [ ] Purge the message from all mailboxes.

**Investigation**
- [ ] Check proxy and DNS logs for any access to `smartwebing.com` since 2026-01-26.
- [ ] If any user clicked, check for credential entry and reset credentials as needed.
- [ ] Check the sending IP's ASN and hosting provider for related infrastructure.

**Reporting**
- [ ] Report the domain to the registrar.
- [ ] Submit to Netcraft and PhishTank.
- [ ] Submit URLs to Microsoft and Google Safe Browsing.

---

## 9. Conclusion

**Phishing, brand impersonation (Norton).** Original-hop authentication failed, the domain is unrelated to Norton, multiple reputable vendors categorize it as phishing, and the lure contains internal inconsistencies. Delivered to Junk. Impact is pending confirmation of click activity.
