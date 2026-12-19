# Phishing Email Triage Report

## 1. Summary

| Field | Value |
|---|---|
| **Verdict** | Malicious: credential phishing (PayPal impersonation) |
| **Confidence** | High |
| **Severity** | High until click activity is ruled out, then Medium |
| **Recipient** | dana.ruiz@corp.lab |
| **From (header)** | "PayPal Security" <no-reply@paypa1-support.test> |
| **Return-Path** | billing@secure-paypa1-support.test |
| **Reply-To** | recover@account-verify-center.test |
| **Subject** | [Action Required] Your account has been limited |
| **Delivery date** | Wed, 01 May 2024 04:22:10 +0000 (UTC) |
| **Status** | Triaged, containment actions pending |

**Basis for verdict:** SPF and DMARC failure, no DKIM, four unrelated non-PayPal domains, lookalike domains, a raw-IP URL, a Reply-To pointing at attacker infrastructure, a generic greeting, and a 24-hour deadline.

## 2. Authentication and Header Analysis

| Check | Result | Note |
|---|---|---|
| SPF | Fail | Sending IP 198.51.100.42, evaluated on `smtp.mailfrom=secure-paypa1-support.test` |
| DKIM | None | No signature present |
| DMARC | Fail | Evaluated on `header.from=paypa1-support.test`, policy p=reject, yet the message was delivered |
| From vs Return-Path | Mismatch | `paypa1-support.test` vs `secure-paypa1-support.test` |
| Reply-To vs From | Mismatch | Reply-To domain matches the first link in the body |
| Message-ID | `paypa1-support.test` | Matches the From domain |
| HELO | `secure-paypa1-support.test` | Shown as "unknown" (no reverse DNS), matches the Return-Path domain, not the From domain |

SPF was checked against the Return-Path domain and DMARC against the From domain. The domains don't align, so DMARC fails regardless of SPF.

## 3. Domain and IP Analysis

| Role | Value |
|---|---|
| Return-Path | `secure-paypa1-support.test` |
| From / Message-ID | `paypa1-support.test` |
| Reply-To and link 1 | `account-verify-center.test` |
| Link 2 and sending host | `198.51.100.42` |

- **Technique:** typosquatting by character substitution (`1` for `l`). None of the domains belongs to `paypal.com`.
- **Lookups:** VirusTotal reports the domain does not exist, MX lookup returns nothing, and Cisco Talos is unknown.
- **IP:** 198.51.100.42 is in TEST-NET-2 (198.51.100.0/24), a reserved documentation range (RFC 5737). VirusTotal shows 0/91 vendors flagged and Talos is neutral. These clean results reflect the reserved range, not legitimacy.
- **Why tools return nothing:** `.test` is a reserved TLD (RFC 2606), so no real data exists. This is consistent with a synthetic lab sample.

## 4. Content and URL Analysis

- Generic greeting ("Dear Customer") with no recipient name or account detail.
- Brand impersonation of PayPal.
- Urgency and threat: a 24-hour deadline, with "temporarily limited" escalating to "permanently suspended."
- **URL 1:** `http://account-verify-center.test/login?id=8842&ref=ppl` is hidden behind the anchor text "Click here to restore your account." It uses plain HTTP, and `id` and `ref` look like a per-victim tracking ID. `&amp;` in the source is HTML encoding.
- **URL 2:** `http://198.51.100.42/verify` is a raw IP with no domain, using plain HTTP, and it is the same IP as the sending host.

## 5. Attachment Analysis

| Field | Value |
|---|---|
| Filename | `account_statement.txt` |
| Type | text/plain, base64 encoded |
| Size | 93 bytes |
| SHA-256 | `7e7f40bbc610a6aff2a1a5226c317f903e05748732651267e7c9b643a4f38702` |
| Content | Plain-text line stating it is a harmless synthetic test attachment |
| Assessment | No macros, scripts, or links. Benign in this sample. |

## 6. Indicators of Compromise (IOCs)

| Type | Value |
|---|---|
| From address | no-reply@paypa1-support.test |
| Return-Path | billing@secure-paypa1-support.test |
| Reply-To | recover@account-verify-center.test |
| Domains | paypa1-support.test, secure-paypa1-support.test, account-verify-center.test |
| IP | 198.51.100.42 |
| URLs | hxxp://account-verify-center[.]test/login?id=8842&ref=ppl, hxxp://198.51.100[.]42/verify |
| Attachment SHA-256 | 7e7f40bbc610a6aff2a1a5226c317f903e05748732651267e7c9b643a4f38702 |
| Subject | [Action Required] Your account has been limited |
| Message-ID | 9f2c1a44-0001@paypa1-support.test |

## 7. MITRE ATT&CK Mapping

- **T1566.002:** Phishing: Spearphishing Link
- **T1598.003:** Phishing for Information: Spearphishing Link (credential harvesting intent)

## 8. Analyst Notes

- All domains are `.test` and the IP is TEST-NET-2, so the sample appears synthetic. WHOIS, URL scans, and reputation checks cannot return real data.
- DMARC failed under p=reject yet the message was delivered, most likely a lab configuration.
- No tool detections is not evidence of safety or of maliciousness. The verdict rests on the observable indicators above.

## 9. Recommended Actions

1. Block the three domains, the IP, and both URLs at the email gateway, proxy, and firewall.
2. Search the mail system for other recipients of the same sender, subject, Reply-To, or URL, and purge all copies.
3. Check proxy and DNS logs for requests to `account-verify-center.test` and `198.51.100.42`.
4. If anyone clicked or submitted credentials, reset their password, revoke sessions, and review the account for suspicious activity.
5. Notify the recipient and confirm they did not click, reply, or open the attachment.
6. Report the email to PayPal at phishing@paypal.com and the domains to their registrars (in a real case).
7. Add the IOCs to the threat intelligence platform or blocklist.

## 10. Disposition

Closed as **True Positive: Phishing**, with user interaction to be confirmed.
