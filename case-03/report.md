# Triage Report

| Field | Value |
|---|---|
| Subject | GIRL WITH A PEARL EARING NFT!!! |
| From | The Sapphire Studio `<support@thesapphiregroupinc.com@thesapphiregroupinc.com>` |
| Received | Mon, 10 Oct 2022 10:00:13 +0000 |
| Reported to | phishing@pot |
| Verdict | **Suspicious** |
| Confidence | Low |
| Reason for low confidence | Most links are dead; final destination could not be verified |

---

## Summary

An unsolicited NFT promotion sent from a malformed sender address through an email service provider (`max-sender.com`). The links use deceptive display text, and Microsoft marked the message as junk. No credential request, attachment, or payment request was found, and the tracking links no longer resolve, so the final destination is unknown.

---

## Key Findings

**Sender**
- From and Reply-To match, but the address has a double `@` (malformed, likely a sloppy bulk sender). This likely explains the empty `header.from`.
- Brand mismatch: sender domain `thesapphiregroupinc.com`, body and signature use `thesapphirestudio.com`.
- Sender domain: registered 2019-04-20, MX published, blank web page, VirusTotal 0/91. The blank page may help it pass reputation checks (possible, not confirmed).

**Authentication and routing**
- SPF pass, DKIM pass, DMARC none. SPF and DKIM passed for `max-sender.com`, not the visible From domain.
- Source IP `172.98.64.64` (`mm.s1.mta1.max-sender.com`, Total Server Solutions, Phoenix US). AbuseIPDB 0% confidence (7 reports), VirusTotal 1/91.
- Microsoft verdict: `RF:JunkEmail`.

**Content**
- Unnamed sender ("Sir Sapphire"), claims the address came from LinkedIn, offers a % sales split, says "emailing millions".
- All-caps subject with a typo ("EARING").

**Links**
- Link 1 shows `opensea.io` but points to `https://www.s1.mta1.max-sender.com/1bcy1d0/3e17/21du1e0/819bs1f2.html`
- Link 2 shows `www.thesapphirestudio.com` but points to `https://www.s1.mta1.max-sender.com/df/f3m3d3ai140l103/80bey116.html`
- Both: VirusTotal 2/91 (Fortinet, Forcepoint), urlscan.io DNS error.
- Tracking pixel: `https://www.s1.mta1.max-sender.com/94x9e/3cefyf5tb8/8073.gif`

---

## Assessment

The message shows several deceptive traits (display-text mismatch, brand mismatch, malformed sender, scraped-list pretext), but there is no confirmed malicious payload. Treated as suspicious spam / possible scam, low confidence.

Escalate to **Phishing** only if a sandboxed check of the redirect chain shows a malicious or credential-harvesting destination.

---

## IOCs

| Type | Value |
|---|---|
| Sender address | `support@thesapphiregroupinc.com@thesapphiregroupinc.com` |
| Sender domain | `thesapphiregroupinc.com` |
| Body domain | `thesapphirestudio.com` |
| ESP / tracker domain | `s1.mta1.max-sender.com` |
| Source IP | `172.98.64.64` |
| URL 1 | `https://www.s1.mta1.max-sender.com/1bcy1d0/3e17/21du1e0/819bs1f2.html` |
| URL 2 | `https://www.s1.mta1.max-sender.com/df/f3m3d3ai140l103/80bey116.html` |
| Tracking pixel | `https://www.s1.mta1.max-sender.com/94x9e/3cefyf5tb8/8073.gif` |

---

## Recommended Actions

- [ ] Block the sender domain and the tracker domain
- [ ] Delete the message from affected mailboxes / mark sender as junk
- [ ] Report to the ESP's abuse contact
- [ ] Optional: sandbox the redirect chain to confirm the destination
- [ ] If any recipient clicked a link, check for follow-on activity
