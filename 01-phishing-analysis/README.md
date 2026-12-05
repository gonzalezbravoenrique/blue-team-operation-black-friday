# Phishing analysis | A held order

**PH-01 · Worksheet 1 v2 · 25 November 2026 · High**

The message posed as the retailer's logistics team and gave the recipient 24 hours to confirm a held order. Two links displayed the retailer's domain but pointed to a lookalike with a zero in place of the letter “o” and an extra delivery-related suffix.

| Check | Observation recorded in the worksheet | Source locator |
| --- | --- | --- |
| Sender identity | The envelope sender and reply-to used the lookalike domain. The visible sender used the retailer's domain. | Training EML, lines 13–15 |
| Link destination | Both HTML targets differed from the visible order link. | EML, lines 61–65 |
| Authentication | The receiver recorded `spf=fail`, `dkim=none` and `dmarc=none`. The sending host fell outside the envelope domain's published SPF authorization. | EML, lines 5–12 and supplied DNS record |
| Domain age | The lookalike was registered on 20 November at 21:04:33 UTC, less than three days before the email. | Training WHOIS/DNS dossier, pp. 1–2 |

The analyst reviewed the EML as text and compared the headers and HTML with the supplied registration and DNS records. The attempt is documented. Whether the recipient clicked or disclosed credentials remains unknown.

**Proposed response.** Preserve the EML, block the lookalike domain in mail filtering, verify the order through an established channel and check account activity with the recipient.

[Evidence register](../evidence/README.md) · [Incident report](../04-incident-report/README.md)
