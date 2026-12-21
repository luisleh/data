# Preferencias de trabajo de Luis
(una línea por preferencia; añadir fecha entre paréntesis)

- Idioma: español. (2026-11-17)
- Hora de inicio de jornada variable: Luis avisa saludando; ese saludo dispara el protocolo. (2026-11-17)
- Cada primera vez del día y al pedirlo: recordarle las actividades de hoy (Google Calendar, solo hoy). (2026-11-17)
- Gmail conectado pero NO revisar correos por ahora. (2026-11-17)
- Calendar de Google conectado. (2026-11-17)
- Odoo conectado (2026-11-19): https://lancaster-pharma.odoo.com, base `lancaster-pharma`, versión saas~19.3. API JSON-2 (`POST /json/2/<modelo>/<método>`, header `X-Odoo-Database`); clave guardada en el entorno (proxy la inyecta, NO está en el repo). Solo lectura por defecto; crear/modificar (p. ej. mailing) solo con confirmación de Luis.
- Excepción autorizada por Luis (2026-11-25): el mail mensual de Kairos se envía por Odoo (plantilla 40) vía tarea programada, sin pedir confirmación cada vez. No aplica a otros envíos.
- Sin automatizaciones nuevas por ahora (2026-12-01): no crear/activar tareas programadas salvo pedido explícito de Luis. Gmail/Calendar no se pueden asociar a tareas programadas desde sesión.
- No pasar contraseñas por chat ni guardarlas en el repo; el mail del asistente solo por conector OAuth (IMAP/POP3/SMTP bloqueados en el entorno). (2026-12-16)
- Commit/push de contenido comercial (ventas, precios) puede ser bloqueado por el clasificador del entorno: Luis debe autorizar el comando exacto; guardar resúmenes sin precios. (2026-12-20)
- Cuando Luis pide pendiente de varios ítems, anotar uno por línea con fecha de vencimiento si la dice. (2026-12-16)
- Equipo: a los vendedores se les dice "especialistas de producto". Diego Szendrowski (usuario Odoo, escribirlo con z) es especialista de producto/vendedor, trabaja a la par con Leandro Ruano, cada uno con su territorio (Diego: CABA/Buenos Aires). Silvia Drittanti también es vendedora. (2026-12-21)
- Silver Cross America: pedidos históricos quedan con Leandro; desde 2026-12-21 los pedidos, la gestión y el contacto son de Diego Szendrowski (no está en la cartera de Leandro).
