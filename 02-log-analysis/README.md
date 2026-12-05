# Access log investigation | An unusual overnight session

**LOG-01 · Worksheet 2 · 26 November 2026 · High**

The exercise CSV contained 445 records dated 16–24 November. The account's usual profile comprised 49 daytime records from a single source, using Chrome on Windows. The overnight session came from a different source using Firefox on Linux. All times below are as recorded on 24 November 2026. The CSV omits the time zone.

| Time | Recorded activity | CSV lines, including header |
| --- | --- | --- |
| 03:12:08 | Successful sign-in | 147 |
| 03:12:31 | Order list requested | 148 |
| 03:12:41–03:18:19 | 287 distinct orders requested. 268 returned HTTP 200 and 19 returned HTTP 404. | 149–435 |
| 03:18:29 | Sign-out. The complete session comprised 290 requests in 6 min 21 s. | 436 |

**Detection proposed in the worksheet.** Alert when one account requests at least 30 distinct orders within 60 seconds from an IP absent from its previous eight days of activity. Include 404 responses in the count. Applied retrospectively to this dataset, the condition was met at **03:13:13** (line 178), after 30 distinct orders in 32 seconds. The usual source reached at most one distinct order per account in a 60-second window.

**Assessment.** The changes in source, environment, timing and volume support probable unauthorized use. The worksheet recommends checking authorized automation, VPN use and on-call activity with the account holder and IT. The access log records status codes without response bodies. The operator, the number of people affected and any copying of data remain unconfirmed.

[Evidence register](../evidence/README.md) · [Incident report](../04-incident-report/README.md)
