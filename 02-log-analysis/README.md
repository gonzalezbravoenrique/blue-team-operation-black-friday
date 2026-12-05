# Análisis de los registros de acceso · Una sesión de madrugada

**LOG-01 · Ficha 2 · 26 de noviembre de 2026 · Gravedad alta**

El CSV del ejercicio contenía 445 registros del 16 al 24 de noviembre. El patrón habitual de la cuenta comprendía 49 registros diurnos desde un mismo origen, con Chrome y Windows. La sesión de madrugada procedía de otro origen y utilizó Firefox y Linux. Las horas de la tabla corresponden al 24 de noviembre de 2026, tal como figuran en el CSV. El archivo no indica la zona horaria.

| Hora | Actividad registrada | Líneas del CSV, contando la cabecera |
| --- | --- | --- |
| 03:12:08 | Inicio de sesión correcto. | 147 |
| 03:12:31 | Consulta de la lista de pedidos. | 148 |
| 03:12:41–03:18:19 | Se consultaron 287 pedidos distintos. El panel devolvió 268 respuestas HTTP 200 y 19 respuestas HTTP 404. | 149–435 |
| 03:18:29 | Cierre de sesión. En total se registraron 290 peticiones en 6 min 21 s. | 436 |

**Regla de detección propuesta.** Generar una alerta cuando una cuenta consulte al menos 30 pedidos distintos en 60 segundos desde una IP que no haya utilizado en los ocho días previos. El recuento incluye las respuestas 404. Al evaluar la regla sobre los registros del ejercicio, el umbral se alcanzó a las **03:13:13** (línea 178), con 30 pedidos distintos en 32 segundos. Desde el origen habitual, el máximo observado fue de un pedido distinto por cuenta en cualquier intervalo de 60 segundos.

**Valoración.** El cambio simultáneo de origen, entorno, horario y volumen apunta a un probable uso no autorizado. La ficha propone consultar al titular y al equipo de TI para comprobar si hubo una automatización autorizada, una conexión por VPN o trabajo de guardia. El registro recoge los códigos de estado y carece de los cuerpos de respuesta. Quedan por determinar quién utilizó la cuenta, cuántas personas pudieron verse afectadas y si se copiaron datos.

[Inventario de evidencias](../evidence/README.md) · [Informe del incidente](../04-incident-report/README.md)
