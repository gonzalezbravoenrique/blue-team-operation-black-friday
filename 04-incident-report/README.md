# Abeto & Co. | Incident report

**27 November 2026 · Enrique González Bravo · Fictional training case**

[Leer el expediente en español (PDF)](Expediente_Abeto_Co_portfolio.pdf)

## Executive assessment

The employee received a phishing email on 23 November. On 24 November, the same account made 287 distinct order lookups in an unusual overnight session. A separate lab exercise documented access to one order outside the employee's assignment. The findings support securing the account and correcting order-level access control. Credential theft, the identity of the operator and the number of customers affected remain open.

| When | Finding or decision | Evidence |
| --- | --- | --- |
| 20 November, 21:04:33 UTC | Registration of the lookalike domain | [PH-01](../01-phishing-analysis/README.md) |
| 23 November, 16:47 CET | The employee received the held-order lure | [PH-01](../01-phishing-analysis/README.md) |
| 24 November, 03:12:08–03:18:29 | Unusual session with 290 total requests, including 268 successful order lookups | [LOG-01](../02-log-analysis/README.md) |
| Separate lab review | An employee could view another assignee's order | [WEB-01](../03-web-vulnerability/README.md) |

The access log does not identify its time zone. The case guide also mentions fraudulent follow-up emails to customers. The messages and sending traces were unavailable to the investigation.

## Proposed response

| Priority | Action | Proposed owner |
| --- | --- | --- |
| Immediate | Preserve email, panel and identity records. Revoke active sessions, reset the affected credentials and require MFA before restoring access. Temporarily restrict access to order details and start assessing potential exposure. | IT, Security, Applications and data protection lead |
| This week | Enforce authorization for each order and role. Correlate successful lookups with order assignments, session records and MFA events. | Engineering, IT and Security |
| This month | Evaluate alerts for new source addresses and bursts of order lookups against normal traffic. Align SPF and DKIM, then roll out DMARC progressively. | Security and IT |

**Evidence still needed.** Confirm the session with the account holder and identity provider. Compare the returned order IDs with historical assignments. To assess the suspected follow-up fraud, compare affected order contacts with message recipients and delivery traces. The report proposes these steps. Their execution is unverified.

[Evidence register](../evidence/README.md)
