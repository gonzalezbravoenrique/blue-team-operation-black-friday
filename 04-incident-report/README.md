# Abeto & Co. · Informe del incidente

**27 de noviembre de 2026 · Enrique González Bravo · Caso didáctico con datos ficticios**

[Leer el expediente en PDF](Expediente_Abeto_Co_portfolio.pdf)

## Resumen ejecutivo

El 23 de noviembre, un empleado recibió un correo de phishing. En la madrugada del día 24, su cuenta consultó 287 pedidos distintos durante una sesión anómala. Por separado, las capturas del laboratorio documentaron el acceso de un empleado a un pedido asignado a otra persona. Los hallazgos justifican proteger la cuenta y corregir el control de acceso a los pedidos. Queda por determinar si se sustrajeron credenciales, quién utilizó la cuenta y cuántos clientes pudieron verse afectados.

| Fecha y hora | Hecho documentado | Evidencia |
| --- | --- | --- |
| 20 de noviembre, 21:04:33 UTC | Se registró el dominio que imitaba al de la tienda. | [PH-01](../01-phishing-analysis/README.md) |
| 23 de noviembre, 16:47 CET | El empleado recibió el falso aviso de pedido retenido. | [PH-01](../01-phishing-analysis/README.md) |
| 24 de noviembre, 03:12:08–03:18:29 | La sesión anómala generó 290 peticiones. El panel atendió con éxito las consultas de 268 pedidos distintos. | [LOG-01](../02-log-analysis/README.md) |
| Comprobación independiente en el laboratorio | Las capturas mostraron que un empleado podía ver un pedido asignado a otra persona. | [WEB-01](../03-web-vulnerability/README.md) |

El registro de acceso no indica la zona horaria. La guía del caso también menciona correos fraudulentos enviados posteriormente a clientes. La investigación no dispuso de esos mensajes ni de sus trazas de envío.

## Plan de respuesta propuesto

| Plazo | Medidas | Responsables propuestos |
| --- | --- | --- |
| De inmediato | Conservar el correo y los registros del panel y del proveedor de identidad. Revocar las sesiones activas, restablecer las credenciales de la cuenta y exigir autenticación multifactor (MFA) antes de reactivar el acceso. Restringir temporalmente la consulta de pedidos y empezar a evaluar la posible exposición. | TI, Seguridad, Aplicaciones y responsable de protección de datos |
| Esta semana | Aplicar controles de autorización por pedido y rol. Contrastar las consultas que recibieron respuesta satisfactoria con las asignaciones de pedidos, los registros de sesión y los eventos de MFA. | Desarrollo, TI y Seguridad |
| Este mes | Evaluar con tráfico habitual las alertas por nuevas IP de origen y ráfagas de consultas. Alinear SPF y DKIM con el dominio remitente y desplegar DMARC de forma gradual. | Seguridad y TI |

**Comprobaciones pendientes.** Validar la sesión con el titular de la cuenta y el proveedor de identidad. Cruzar los identificadores de los pedidos devueltos con el historial de asignaciones. Para investigar el posible fraude posterior, contrastar los datos de contacto de esos pedidos con los destinatarios de los correos y sus trazas de envío. La ejecución de estas medidas queda pendiente de verificación.

[Inventario de evidencias](../evidence/README.md)
