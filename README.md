# Operation Black Friday | Blue Team Case Study

**Enrique González Bravo · Securiters Academy · Desafío Ciber Fin de Año 2026**

[Certificado de finalización (PDF)](certificates/Certificado_Desafio_Ciber_Enrique_Gonzalez_Bravo.pdf) · [Expediente del incidente en español (PDF)](04-incident-report/Expediente_Abeto_Co_portfolio.pdf) · [Evidence register](evidence/README.md)

Abeto & Co. is a fictional retailer. On 23 November, an employee received a spoofed order notice. The next morning the order panel logged 287 distinct order lookups under the employee's account. A separate review of lab screenshots showed a signed-in employee viewing one order assigned to a colleague. The investigation leaves open how the session was obtained and how many customers, if any, were affected.

## Findings

| Investigation | Documented result | Severity in the submitted report |
| --- | --- | --- |
| [Phishing email](01-phishing-analysis/README.md) | The visible link and its HTML destination differed. The receiver recorded an SPF failure for the sending domain. | High |
| [Access logs](02-log-analysis/README.md) | 290 requests in 6 min 21 s. Of 287 distinct orders requested, 268 returned HTTP 200 and 19 returned HTTP 404. | High |
| [Order-level access control](03-web-vulnerability/README.md) | A lab screenshot showed another employee's assigned order and customer contact details. | Critical in the exercise |

The [incident report](04-incident-report/README.md) brings the findings together, identifies the evidence needed to establish causation, and records the proposed response.

## Investigation workflow

```mermaid
flowchart TD
    A["Email headers and HTML"] --> B["Phishing finding"]
    C["Account baseline and access logs"] --> D["Session timeline"]
    E["Lab screenshots"] --> F["Authorization finding"]
    B --> G["Incident assessment"]
    D --> G
    F --> G
```

## Certification

Securiters Academy issued the [completion certificate](certificates/Certificado_Desafio_Ciber_Enrique_Gonzalez_Bravo.pdf) on **26 November 2026** and confirmed completion on **1 December 2026**. The three-day challenge covered phishing analysis, access log investigation and web vulnerability verification using *Investigar, Comprobar y Documentar*. [LinkedIn credential fields](LINKEDIN.md).
