# Email Triage Report: Spoofed Sender / Malicious Shortened Links

| Field | Value |
| --- | --- |
| **Verdict** | **True Positive: Malicious (phishing / malware delivery lure)** |
| **Severity** | Medium (delivered to Junk; user interaction not yet confirmed) |
| **Category** | Phishing, brand impersonation (ABC News / Harvard), sender spoofing |
| **Email received** | 25 Jun 2026, 01:24:14 UTC |
| **Report date** | 6 Oct 2026 |
| **Status** | Triage complete. Hunting and containment actions pending |

---

## 1. Summary

An unsolicited email posing as a "Medical News" health report was sent from `support@tucowsdomains.com`. The message failed SPF, DKIM, DMARC and Microsoft composite authentication, so the sender address is assessed as **spoofed**. The body is a fake ABC News article promising a "Harvard" vision-restoration protocol. Every clickable link (video, Watch button, Privacy, Terms, Unsubscribe) points to a `vo.la` **URL shortener** link. Both shortener URLs were flagged malicious by VirusTotal and Hybrid Analysis, and sandbox detonation showed dropped files, outbound C2-style traffic and credential or cookie access indicators. Microsoft filed the message to **Junk (SCL 5)**.

## 2. Email Details

| Field | Value |
| --- | --- |
| From | Medical News `<support@tucowsdomains.com>` |
| Reply-To | Not present |
| To | redacted |
| Subject | Natural vision restoration protocol is changing lives regardless of age or condition |
| Message-ID | `13506108b22a4adb9693ea76d91e1f2c@tucowsdomains.com` |
| Sending IP | 35.255.30.246 |
| Delivery | RF:JunkEmail, SCL 5, Authentication source: Anonymous |

## 3. Authentication Analysis

| Check | Result | Meaning |
| --- | --- | --- |
| SPF | **SoftFail** | Sending IP is not authorized by the domain's SPF record. |
| DKIM | **None** | Message not signed. |
| DMARC | **Fail** (`action=none`) | No aligned SPF or DKIM pass. The policy appears to be monitor-only, which is why the message was not rejected. |
| CompAuth | **Fail** (reason 001) | Microsoft could not establish sender authenticity. |

**Assessment:** Pattern is consistent with sender spoofing. A compromise of the domain's own mail infrastructure is **not confirmed**. Passing SPF would be expected in that case.

## 4. Sender and Infrastructure Reputation

**Sender domain: tucowsdomains.com**

| Source | Result |
| --- | --- |
| VirusTotal | 1/92 (Chong Lua Dao: Malicious, Gridinsoft: Suspicious) |
| ScamAdvisor | Malicious |
| Hybrid Analysis | 1/6 |
| URLScan | No classification |
| Cisco Talos (web) | *Not captured* |
| WHOIS | Created 2008-02-08, updated 2026-01-10, expires 2027-02-08 |

The domain is a **legitimate, long-established domain** belonging to Tucows (domain registrar, Toronto). It is being impersonated. `support@tucowsdomains.com` is not among Tucows' known contacts (`info@tucows.com`, `disputes@opensrs.org`, `mwebb@tucows.com`). The display name "Medical News" does not match the sending organization.

**Sending IP: 35.255.30.246**

| Source | Result |
| --- | --- |
| VirusTotal | 0/92 |
| Cisco Talos | Neutral |
| AbuseIPDB | 0% confidence |

A clean reputation does not make the IP benign. It is the observed sender and was **not authorized** for the domain. Fresh cloud-hosted IPs often have no reputation history. A legitimate Tucows reference IP (216.40.42.4) was noted for comparison. *Verify this against the domain's live SPF record before using it as evidence.*

## 5. Content Analysis

**Decoded body (summary):** Headline "Harvard Researchers Uncover Natural Vision Self-Healing Protocol", claiming 21,000+ patients went from "nearly blind to perfect 20/20 vision". Styled as an ABC News "Developing Story" with a fake byline and a fake video player. Urges the reader to watch "before the video is taken down".

**Indicators of fraud:**

- Impersonates ABC News branding and a Harvard research claim.
- Byline "Bill hutchinson and **Lube** Barr" (inconsistent capitalization, and the ABC reporter is Luke Barr).
- Footer is "Vision Health Reports", which is unrelated to the ABC branding.
- Article dated **22 Jan 2026** but sent **25 Jun 2026**, which suggests a recycled template.
- Miracle-cure claim, false urgency and a countdown to takedown.
- Generic recipient, no personalization.

> Note: character glitches such as `Vis=on` and `\u2014` are quoted-printable and encoding artifacts from copying the raw message, **not** typos in the email.

## 6. URL Analysis

The HTML has **7 link slots but only 4 unique URLs**. The anchors are plain. The `vo.la` shortener is what masks the true destination.

| # | Element | URL (defanged) | Verdict |
| --- | --- | --- | --- |
| 1 | Hero video, Watch button, Privacy Policy, Terms of Use | `hxxps://vo[.]la/DeD0fHH` | **Malicious** (VT 5/93, HA 2/6) |
| 2 | Unsubscribe | `hxxps://vo[.]la/AEhZHGB` | **Malicious** (redirects to the same destination as #1) |
| 3 | Logo (remote-loaded) | `hxxps://cdn[.]freebiesupply[.]com/.../abc-broadcast-logo-png-transparent[.]png` | Hotlinked image, likely benign, do not block |
| 4 | Hero image (remote-loaded) | `hxxps://media[.]istockphoto[.]com/id/2194207189/...jpg` | Hotlinked stock photo, likely benign, do not block |

Images are **remote-loaded, not attached**. Remote images can act as open-tracking beacons.

The abuse of the `vo.la` shortener is the concern. The shortener service itself is not assessed as malicious in general. The Watch, Privacy and Terms links all resolve to the same shortener ID, so Privacy and Terms are not genuine pages.

## 7. Sandbox Findings (Hybrid Analysis)

`vo.la/DeD0fHH` produced 25 indicators mapped to 20 ATT&CK techniques across 8 tactics. **These are automated sandbox indicators and not confirmed behavior**, and some mappings are low-confidence.

| Tactic | Technique | Observation |
| --- | --- | --- |
| Resource Development | T1583.001 Acquire Infrastructure: Domains | Short-term SSL certificate |
| Initial Access | T1566 Phishing | Traffic to a commonly abused domain |
| Execution | T1059.007 JavaScript | Remote JS loaded at runtime |
| Execution | T1204.001 Malicious Link | Script-initiated cross-domain redirect |
| Defense Evasion | T1562.006, T1480.002, T1553.002, T1140 | Error dialogs suppressed, mutexes created, signed sample, deobfuscation capability |
| Credential Access | T1539 Steal Web Session Cookie, T1003 OS Credential Dumping | Cookie access, credential-theft API usage |
| Discovery | T1057 Process Discovery | Opens process handles |
| Command and Control | T1071 / T1071.001 / T1071.004, T1568.002, T1132.001, T1105 | External servers and domains contacted, HTTP GET/POST, DNS queries, high-entropy domain, Base64 in requests, **files dropped** |
| Exfiltration | T1048.003, T1041, T1030 | Plaintext data, POSTs to a web server, repeated fixed-size POSTs |

Weaker mappings (T1568.002 from "high-entropy domain", T1553.002 from "signed sample") should not be treated as confirmed DGA or code-signing abuse.

## 8. Indicators of Compromise

| Priority | Indicator | Type | Note |
| --- | --- | --- | --- |
| High | `hxxps://vo[.]la/DeD0fHH` | URL | Malicious shortener link |
| High | `hxxps://vo[.]la/AEhZHGB` | URL | Same destination |
| High | `35.255.30.246` | IP | Observed sender, not SPF-authorized |
| Medium | `support@tucowsdomains.com` | Sender | Spoofed address |
| Medium | `13506108b22a4adb9693ea76d91e1f2c@tucowsdomains.com` | Message-ID | Mail log search key |
| Medium | Subject: "Natural vision restoration protocol is changing lives regardless of age or condition" | Subject | Mail log search key |

**Reference only (not malicious):** `tucowsdomains.com` (legitimate domain being impersonated), `216.40.42.4` (legitimate Tucows IP noted by analyst), `cdn.freebiesupply.com` and `media.istockphoto.com` (hotlinked images).

**Not yet captured:** final landing URL/domain, full redirect chain, dropped-file name and SHA256, C2 domains/IPs from the sandbox report.

## 9. Verdict

**Malicious.** The sender address is spoofed (SPF softfail, no DKIM, DMARC and CompAuth fail). The content is a fraudulent brand-impersonation lure. All links use a shortener that leads to destinations flagged malicious by VirusTotal and Hybrid Analysis. Sandbox behavior suggests malware download, C2 communication and credential or cookie theft.

## 10. Recommended Actions

**Containment**

1. Block `vo[.]la/DeD0fHH`, `vo[.]la/AEhZHGB` and sender IP `35.255.30.246` at the proxy, DNS and email gateway.
2. Block the sender address and add a transport rule on the Message-ID and subject.
3. Search mail logs for the Message-ID and subject to find all recipients, then **purge** the message from mailboxes.

**Hunting** 4. Search proxy and DNS logs for any request to `vo.la` and the sender IP. 5. Confirm whether the recipient opened the message or clicked any link.

**If any click is found** 6. Isolate the endpoint, run an EDR scan, and look for dropped files and outbound connections. 7. Reset credentials and revoke active sessions and tokens, since sandbox indicators suggest cookie and credential theft.

**Reporting** 8. Report the URLs to URLhaus, OpenPhish and Netcraft. Report the abuse to the `vo.la` shortener. 9. Notify Tucows via the abuse contact in WHOIS that its domain is being spoofed (do not use a guessed address).

## 11. Open Items

- Obtain the redirect chain, final landing domain and payload hash from the sandbox report.
- Verify the live SPF, DKIM and DMARC records and MX for `tucowsdomains.com`.
- Confirm whether the recipient interacted with the email.
- Complete the Cisco Talos web-reputation lookup.