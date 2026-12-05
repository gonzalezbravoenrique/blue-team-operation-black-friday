# Inventario de evidencias

Este inventario vincula cada hallazgo público con la ficha presentada y con las páginas correspondientes del expediente original de nueve páginas. La edición pública utiliza cifras agregadas y omite los datos de clientes, los identificadores de empleados y mensajes, y las capturas originales. Las referencias a líneas siguen la numeración de las fichas.

| Identificador | Fuente revisada | Material citado en la fuente | Documento público |
| --- | --- | --- | --- |
| CERT-01 | Certificado expedido por Securiters Academy el 26 de noviembre de 2026. | PDF original adjunto al correo de confirmación de la academia. | [Certificado original (PDF)](../certificates/Certificado_Desafio_Ciber_Enrique_Gonzalez_Bravo.pdf) |
| PH-01 | Ficha de phishing, versión 2, del 25 de noviembre. Expediente, págs. 4–5. | EML del ejercicio, líneas 5–19 y 61–65. Documento de registro de dominios y DNS, págs. 1–2. | [Análisis de phishing](../01-phishing-analysis/README.md) |
| LOG-01 | Ficha de acceso anómalo del 26 de noviembre. Expediente, págs. 6–7. | CSV de accesos, líneas 147–436 de la sesión. La ficha documenta el patrón habitual y la evaluación retrospectiva de la alerta. | [Cronología de la sesión y regla de detección](../02-log-analysis/README.md) |
| WEB-01 | Ficha de control de acceso del 26 de noviembre. Expediente, pág. 8. | Capturas del Plan B del laboratorio, págs. 3–5. Documentan el acceso a un pedido asignado a otro empleado. | [Hallazgo de control de acceso](../03-web-vulnerability/README.md) |
| REP-01 | Expediente del incidente del 27 de noviembre, facilitado en Word y PDF. | Resumen ejecutivo, cronología, hipótesis sobre la causa y medidas propuestas, págs. 1–3. | [Informe del incidente](../04-incident-report/README.md) · [Edición pública en PDF](../04-incident-report/Expediente_Abeto_Co_portfolio.pdf) |

Los recuentos y la hora en que se habría activado la alerta proceden del análisis documentado por el autor. Para preparar esta edición pública no se repitió el análisis sobre el CSV original ni se hicieron pruebas en una aplicación web en ejecución.
