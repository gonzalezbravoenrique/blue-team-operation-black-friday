# Análisis de phishing · El aviso de pedido retenido

**PH-01 · Ficha 1, versión 2 · 25 de noviembre de 2026 · Gravedad alta**

El mensaje suplantaba al equipo de logística de la tienda y daba al destinatario 24 horas para confirmar un pedido retenido. Los dos enlaces mostraban el dominio de la tienda, pero dirigían a otro que sustituía la letra «o» por un cero y añadía el sufijo «-envios».

| Comprobación | Observación de la ficha | Referencia |
| --- | --- | --- |
| Identidad del remitente | El remitente visible utilizaba el dominio de la tienda. El remitente del sobre y la dirección de respuesta utilizaban el dominio que lo imitaba. | Archivo EML del ejercicio, líneas 13–15 |
| Destino de los enlaces | En ambos enlaces, el destino definido en el HTML difería de la dirección que veía el destinatario. | EML, líneas 61–65 |
| Autenticación | El servidor receptor registró `spf=fail`, `dkim=none` y `dmarc=none`. La política SPF del dominio del remitente del sobre no autorizaba al servidor que envió el mensaje. | EML, líneas 5–12, y registro DNS del ejercicio |
| Antigüedad del dominio | El dominio que imitaba al de la tienda se registró el 20 de noviembre a las 21:04:33 UTC, menos de tres días antes del correo. | Documento de registro de dominios y DNS del ejercicio, págs. 1–2 |

El analista abrió el EML como texto y contrastó las cabeceras y los enlaces HTML con los datos de registro del dominio y los registros DNS del ejercicio. La evidencia acredita el intento de phishing. Se desconoce si el destinatario hizo clic o entregó sus credenciales.

**Respuesta propuesta.** Conservar el EML, bloquear el dominio de suplantación en el filtro de correo, verificar el pedido por un canal conocido y revisar la actividad de la cuenta con su titular.

[Inventario de evidencias](../evidence/README.md) · [Informe del incidente](../04-incident-report/README.md)
