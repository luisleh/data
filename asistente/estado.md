# Estado actual (actualizado: 2026-12-20)

## Jornada
Inicio de hoy: 2026-12-15 11:08 (hora Argentina). Briefing ya entregado: sí
Sesión cerrada por Luis el 2026-12-20. Próximo saludo = briefing completo.

## Pendientes abiertos
Formato: `- [ ] tarea (añadido AAAA-MM-DD; vence AAAA-MM-DD opcional)`
- [ ] Definir con Luis las rutinas diarias y periódicas (añadido 2026-11-17)
- [ ] Registrar preferencias de trabajo de Luis (añadido 2026-11-17)
- [ ] Reunión de ventas (método en `archivo/analisis-ventas-2026.md`): faltan clientes activos/dormidos, precio por producto, página resumen. Pedir a Luis Excel actualizado y producto/canal del ajuste de nov (2.685 u.) (añadido 2026-11-18)
- [ ] Luis completa el Excel de clientes para precio especial (objetivo Bayer, prioridad, precio) y lo devuelve para ordenarlo (añadido 2026-11-19)
- [ ] Omnipaque 350: stock crítico (~3 semanas al 18/11) -> decidir pedido de importación (añadido 2026-11-18)
- [ ] Ver la lista de Bassani (añadido 2026-11-25)
- [ ] San Vicente: HOY (14/12) Luis retira las unidades y las lleva a Cammar. Luego: continuar la gestión (añadido 2026-12-04; el envío de Ocasa ya se solucionó)
- [ ] IECS 1102 (iodixanol): consulta inicial ENVIADA por GE (Eoin, 2026-12-04). Queda seguimiento: consulta pública del borrador (90 días); puede requerir input de Vistazo (añadido 2026-11-27)

- [ ] Pasar a Leandro el tema de alergias (añadido 2026-12-09)
- [ ] Hacer plan de bomba para Maxi (añadido 2026-12-09)
- [ ] Hospital Provincial: fijar reunión con los dueños (añadido 2026-12-10)
- [ ] UP: gestión de cobranza (añadido 2026-12-10)
- [ ] Diego Greenfeld (Hemodinamia del Milstein, varios centros): reunión hecha 2026-12-10; lo contactarán por compra de contraste. Interesados en introductores, cuerdas y descartables de hemodinamia (vías, etc.). Referencia de lo que pagan hoy: USD 12 a 18 por unidad (no se sabe cuál es introductor y cuál cuerda): buscar precios y ver si conseguimos mejores. Búsqueda preliminar de proveedores en `archivo/proveedores-hemodinamia.md` y en el doc https://claude.ai/artifact/GN87AoggdeaGkEosj7iJwA (poco verificada; faltan distribuidores AR vía ANMAT) (añadido 2026-12-10). Además: continuar la gestión de la venta de unidades a Greenfeld (2026-12-14)
- [ ] Pasar a Leandro los datos de comodato para DP Hemodinamia (añadido 2026-12-15)
- [ ] Alergista de Córdoba = Dr. Guillermo E. Lucena (h), Alergia e Inmunología, Hospital de Clínicas UNC (tarjeta recibida 2026-12-21). Informe PDF/Word armado (versión honesta: Visipaque sin ventaja demostrada en alergia; cadena carbamoil compartida con iohexol; elegir alternativo por test cutáneo; COI declarado); base en `archivo/alergia-contrastes-visipaque.md`. Falta que Luis lo revise y lo envíe (mail en la tarjeta; Gmail solo con OK de Luis) (añadido 2026-12-15)
- [ ] Cerrar la cuenta de Hetzner (no funcionó para el asistente) (añadido 2026-12-21)
- [ ] Mandar artículos a Conci Carpinella (añadido 2026-12-16)
- [ ] Avisar a Fissore el viernes 18/12 que el pedido llega el martes 22/12 (añadido 2026-12-16; vence 2026-12-18)
- [ ] Decirle a Silvia que cotice los descartables para Conci (añadido 2026-12-14)
- [ ] Cuenta de mail para el asistente (2026-12-16): Luis tiene mail de dominio (webmail Roundcube, IMAP/POP). Sin acceso desde el entorno: solo conector OAuth o reenvío a Gmail. Falta saber dominio/hosting y decisión
- [ ] Cadencia de recompra para vendedores (añadido 2026-11-21): ver sección abajo; falta que Luis confirme si llegó el mail de prueba y autorice el envío semanal (añadido 2026-11-21)

- Contexto: reunión comercial 14/12 resumida en `archivo/reunion-comercial-2026-12-14.md` (leer solo si Luis lo pide o es relevante). Acción de Luis: copiloto comercial por voz (1-2 semanas).

## Proyecto: cadencia de recompra (vendedores)
- Script: `asistente/herramientas/cadencia.py` (solo lectura Odoo; commit e94851e). Base: pedidos confirmados `sale.order` state sale/done (no hay facturas en Odoo). Cadencia = mediana de intervalos con >=3 compras, si no 30 días por defecto. Semáforo: verde <0,8, amarillo 0,8-1,3, rojo 1,3-2, en riesgo >2 (días sin comprar / cadencia).
- 21 clientes, 3 vendedores (Luis Lehmann, Leandro Ruano, Silvia Drittanti); los 3 tienen email en Odoo. Posible cliente duplicado: Imágenes Pilar S.A. / Diagnóstico por Imágenes Pilar SA (fusionar en Odoo).
- Prueba de envío por Odoo (2026-11-21): `mail.mail` id 261 a Luis, estado `sent`, sin error; Luis aún no lo recibió (revisar spam / dirección en su usuario Odoo). Si no llega: probar por Gmail.
- Odoo cobra por código dentro de Odoo (Studio), pero NO por API: el plan es script + tarea programada (cron) en la nube, sin código en Odoo.
- Pendiente de decidir: autorización explícita de Luis para envío semanal automático solo a vendedores (cada uno su cartera), día/hora (propuesto lunes 8:00 Córdoba), copia a Luis, umbral de baja de cantidad (ej. <70%). Hasta entonces NO enviar nada a vendedores.

## Consulta IECS 1102 iodixanol (2026-11-27) - inicial enviada por GE 04/12; falta etapa de 90 días
- Informe v3 (fuentes primarias, URL/fecha/fragmento): `asistente/archivo/iecs-1102-investigacion.md` (commit 8b765c8). Leerlo solo si Luis lo pide.
- Formulario: https://ets.iecs.org.ar/formulario-consulta-publica/inicial/2473 (cierra 06/12). Solicitante, financiador, PICO y autores NO son públicos; origen sin determinar (ninguna hipótesis confirmada ni descartada; Bayer vía CAEME posible por mecanismo, sin evidencia).
- Evidencia: neutra vs iopromida (Reed RR 0,93); posible valor vs iohexol (Omnipaque) en intraarterial con insuf. renal (Heinrich, Reed). No citar metaanálisis 2022 (retractado 2023). Comparación de precio podría ser vs Omnipaque.
- Reglas: no atribuir intención a Bayer/CAEME en escritos; declarar COI de GE/Vistazo; no sobrevender Visipaque.
- No verificado: COI de Reed/Heinrich, KHA-CARI, cargo Glaser/Londero, estudios patrocinados por GE. Bloqueados: PubMed (anti-bot, no evadir), jacc.org, sciencedirect, bvsalud, valueinhealthjournal.
- GE (30/11, Montserrat Chivite, Intl Market Access Lead): participar y responder. Dos instancias: consulta inicial (hasta 06/12) y consulta pública del borrador (90 días; ahí se ve PICO, comparadores y conclusiones). Eoin Moloney (HEOR GE) lidera el borrador del formulario y la coordinación. Equipo núcleo: Tiago Pires, Ricardo Germano (Medical Services LATAM), Eoin + Vistazo. Envío formal: GE propone hacerlo local vía el MAH (Vistazo/Lancaster, a confirmar). Otros en copia: Tanja Schnizer, Renata Conserva, Othon Aslanoglou.
- Abiertos: ¿quién es el MAH y quién firma el envío? ¿se confirma recepción al IECS (pidieron confirmar)? ¿se comparte el informe preliminar con GE? Preparar insumos de Vistazo para Eoin (portafolio Omnipaque/Visipaque, datos locales).
- Red: Default tiene ~34 hosts habilitados para esta investigación (editable en Settings).

## Resumen diario por mail (2026-12-01) - EN PAUSA
- Luis pidió mail diario 7:07 a luis.lehmann@vistazogroup.com. Gmail/Calendar NO se pueden asociar a tareas programadas desde sesión (la org lo bloquea) -> tarea `trig_01Wjm2e1zk96GDJTemKwkjna` creada pero DESACTIVADA (no borrada).
- Alternativa vía Odoo (patrón de la tarea Kairos): solo actividades Odoo + pendientes copiados; sin agenda de Calendar. Luis la aprobó (7:07 diario) pero luego pidió NO automatizar nada por ahora. No crear ni activar nada sin que Luis lo retome.

## En espera de terceros
- Tanja (GE), folleto medio de contraste v.II: ella ya corrigió decimales (2026-11-18). Falta: Zane revisa redondeo (100,0); Lisandra evalúa aprobación para todo LATAM; al llegar el JB LATAM se quitan marcas DRAFT/JB y se genera versión imprimible/digital.

## Mail mensual Kairos (2026-11-25)
- Plantilla Odoo id 40 OK (prueba recibida por Luis). Tarea programada `trig_0124Lgq3GQJEXVSrh1PtSLtz` ACTIVA: día 1, 9:07 Córdoba, envía la plantilla por la API de Odoo (sin código en Odoo ni Gmail). Autorizado por Luis sin confirmación cada vez.
- 2026-12-01: el envío automático llegó SOLO a Luis (mail 301): la plantilla 40 tiene use_default_to=True, que ignora email_to. Reenviado solo a Griselda por Odoo (mail 302, sent) con OK de Luis. CORREGIDO con OK de Luis: use_default_to=False en plantilla 40 (email_to: Griselda y Luis). El 1/1 debería llegar a ambos; verificar ese día con mail.mail (recipients/email_to) y no solo state=sent.
- Primer envío real: 2026-12-01. Verificar ese día que salió (sin probar antes para no mandar mail a Griselda); si falló, enviarlo con Luis. Seguimiento de la actividad Kairos: persistente en rutinas.md.

## Notas operativas (2026-11-25)
- Actividades Odoo de Luis: `mail.activity` (search_read por `date_deadline`, filtrar user_id Luis Lehmann = res.users id 2). Solo lectura salvo OK de Luis. Vencidas al 25/11: llamada Pablo Quintana (DM Diagnóstico Médico), hablar con Sturla (GENEA).
- Envíos desde Odoo: `mail.template/send_mail` (ids, res_id, force_send). Crear código en Odoo por API fue denegado y podría tener costo (Studio): no hacerlo.
