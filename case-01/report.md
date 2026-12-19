# Phishing Email Triage Report

## 1. Summary

| Field             | Value                                                 |
| ----------------- | ----------------------------------------------------- |
| **Verdict**       | Malicious: credential phishing (PayPal impersonation) |
| **Confidence**    | High                                                  |
| **Severity**      | High until click activity is ruled out, then Medium   |
| **Recipient**     | ozania@company.com                                    |
| **Sender**        | security@paypa1-security.com                          |
| **Subject**       | Urgent: Your PayPal Account Has Been Limited          |
| **Delivery date** | Tue, 30 May 2024 14:22:00 -0700                       |
| **Status**        | Triaged, containment actions pending                  |

## 2. Authentication and Header Analysis

| Check               | Result                | Note                                                              |
| ------------------- | --------------------- | ----------------------------------------------------------------- |
| SPF                 | Fail                  | 185.153.196.42 is not an authorized sender for the domain         |
| DKIM                | None                  | No signature present                                              |
| DMARC               | Fail                  | Policy is p=REJECT, yet the message was delivered (see section 7) |
| From vs Return-Path | Match                 | Both `paypa1-security.com`, so no mismatch signal                 |
| Reply-To            | Absent                |                                                                   |
| Message-ID          | `paypa1-security.com` | Matches the sender domain                                         |
| Originating IP      | 185.153.196.42        | `mailserver.paypa1-security.com`                                  |

IP reputation on VirusTotal, Cisco Talos, and AbuseIPDB came back clean. A clean IP does not make the email legitimate, because the SPF and DMARC failures and the content findings still stand.

## 3. Domain Analysis

- **Sender domain:** `paypa1-security.com`
- **Link domain:** `paypa1-verify-security.com`
- **Technique:** typosquatting by character substitution (`1` for `l`), combined with security-themed keywords to look official.
- **Mismatch:** the sender domain and link domain differ, and neither belongs to PayPal (`paypal.com`).
- **To add if available:** WHOIS creation date, registrar, and DNS records for both domains.

## 4. Content and URL Analysis

- Generic greeting ("Dear Customer") with no personalization or account detail.
- Brand impersonation: PayPal.
- Social engineering: a claim of unusual activity, a threat of permanent limitation, and a 24-hour deadline.
- The URL `http://paypa1-verify-security.com/login.html` is hidden behind the anchor text "Click here to verify your account."
- The link uses plain HTTP, which is a weak signal on its own but is consistent with a low-effort phishing kit.
- URL reputation: flagged malicious across multiple security platforms and assessed as a credential harvesting page.
- **To add:** the platform names and detection counts (for example "VirusTotal: X/Y") and what the scan showed, such as a fake login form.

## 5. Indicators of Compromise (IOCs)

| Type           | Value                                        |
| -------------- | -------------------------------------------- |
| Sender address | security@paypa1-security.com                 |
| Sender domain  | paypa1-security.com                          |
| Link domain    | paypa1-verify-security.com                   |
| URL            | http://paypa1-verify-security.com/login.html |
| IP             | 185.153.196.42                               |
| Mail host      | mailserver.paypa1-security.com               |
| Subject        | Urgent: Your PayPal Account Has Been Limited |
| Message-ID     | 1234567890@paypa1-security.com               |

## 6. MITRE ATT&CK Mapping

- **T1566.002:** Phishing: Spearphishing Link
- **T1598.003:** Phishing for Information: Spearphishing Link (credential harvesting intent)

## 7. Analyst Notes on the Sample

- The ARC-Seal timestamp (`t=1622390519`) corresponds to 2021, but the Date header says 2024.
- A DMARC fail under p=REJECT would normally cause rejection, yet the message was delivered. A published SPF/DMARC policy on an attacker-controlled domain that fails against its own mail server is also unusual.
- These inconsistencies suggest a synthetic or edited sample, so the header findings should be treated as exercise data.

## 8. Recommended Actions

1. Block the sender domain, link domain, URL, and IP at the email gateway, proxy, and firewall.
2. Search the mail system for other recipients of the same sender, subject, or URL, and purge all copies.
3. Check proxy and DNS logs for any request to `paypa1-verify-security.com`.
4. If anyone clicked or submitted credentials, reset their password, revoke sessions, and review the account for suspicious activity.
5. Notify the recipient and confirm they did not interact with the email.
6. Report the phishing domain to its registrar and report the email to PayPal at phishing@paypal.com.
7. Add the IOCs to the threat intelligence platform or blocklist.

## 9. Disposition

Closed as **True Positive: Phishing**, with a note that user interaction is to be confirmed.
