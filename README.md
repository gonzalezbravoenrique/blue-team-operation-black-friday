<picture>
  <source media="(max-width: 650px)" srcset="assets/readme/portada-movil.png">
  <img src="assets/readme/portada.png" alt="Operación Black Friday. Portfolio Blue Team de Enrique González Bravo. El panel registró consultas a 287 pedidos en una sesión de 6 min 21 s." width="100%">
</picture>

[**Leer el expediente (PDF)**](04-incident-report/Expediente_Abeto_Co_portfolio.pdf) · [**Ver el certificado original (PDF)**](certificates/Certificado_Desafio_Ciber_Enrique_Gonzalez_Bravo.pdf) · [Inventario de evidencias](evidence/README.md)

El 23 de noviembre de 2026, un empleado de **Abeto & Co.**, un comercio ficticio, recibió un aviso de pedido retenido. Durante la madrugada del 24, su cuenta consultó **287 pedidos distintos**. En este reto de Securiters Academy investigué qué mostraban el correo, los registros del panel y las capturas del laboratorio. El vínculo entre el phishing y la sesión sigue abierto.

## Tres hallazgos, tres fuentes de evidencia

| Hallazgo | Evidencia que sustenta la conclusión | Gravedad en el ejercicio |
| :--- | :--- | :--- |
| ✉️ **[Phishing de pedido retenido](01-phishing-analysis/README.md)** | Los dos enlaces mostraban el dominio de la tienda y apuntaban a otro parecido. El receptor registró `spf=fail`. Se desconoce si hubo clic o entrega de claves. | **Alta** |
| 📊 **[Uso probablemente no autorizado de una cuenta](02-log-analysis/README.md)** | La cuenta pasó de actividad diurna con Chrome y Windows a una sesión de madrugada con Firefox y Linux desde otro origen. El CSV recoge **290 peticiones en 6 min 21 s**. | **Alta** |
| 🔐 **[Fallo de autorización por pedido](03-web-vulnerability/README.md)** | En las capturas del laboratorio, una sesión de empleado mostraba los datos de contacto de un pedido asignado a otra persona. La ficha documenta **un caso**. | **Crítica** |

## Seis minutos en el panel de pedidos

![Cronología del 24 de noviembre. La sesión empezó a las 03:12:08, la regla propuesta habría alertado a las 03:13:13 y la sesión terminó a las 03:18:29.](assets/readme/sesion.png)

**¿Cuándo habría saltado la alerta?** A las **03:13:13**, la cuenta ya había solicitado **30 pedidos distintos en 32 segundos**. La regla propuesta detecta 30 pedidos distintos en 60 segundos desde una IP que la cuenta no había utilizado en los ocho días anteriores. Los 404 también cuentan. La evaluación es retrospectiva y las horas corresponden al CSV, que no indica zona horaria. [Ver cronología y regla de detección →](02-log-analysis/README.md)

De las 287 consultas de detalle, **268 recibieron HTTP 200** y **19 recibieron HTTP 404**. El registro conserva los códigos de respuesta. Para determinar cuántos clientes pudieron quedar expuestos habría que cruzar cada pedido con su asignación y los registros de identidad. [Ver evaluación y respuesta propuesta →](04-incident-report/README.md)

## Expediente y certificado

| [Expediente del incidente · PDF](04-incident-report/Expediente_Abeto_Co_portfolio.pdf) | [Certificado de Securiters Academy · PDF](certificates/Certificado_Desafio_Ciber_Enrique_Gonzalez_Bravo.pdf) |
| :--- | :--- |
| [![Vista previa de las dos páginas del expediente público](assets/readme/expediente.png)](04-incident-report/Expediente_Abeto_Co_portfolio.pdf) | [![Vista previa del certificado de Enrique González Bravo](assets/readme/certificado.png)](certificates/Certificado_Desafio_Ciber_Enrique_Gonzalez_Bravo.pdf) |
| Edición pública en español. Incluye la cronología, las tres fichas y las medidas propuestas. | Certificado original del **Desafío Ciber Fin de Año**, expedido el **26 de noviembre de 2026**. |

El reto duró tres días y siguió el método *Investigar, Comprobar y Documentar*. La academia confirmó su finalización el 1 de diciembre de 2026. [Ficha de la credencial para LinkedIn](LINKEDIN.md).
