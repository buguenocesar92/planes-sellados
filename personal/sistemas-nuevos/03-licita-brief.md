# 03 · Hefesto Licita: radar y preparación de licitaciones de Mercado Público. Brief de brainstorming (1-dic-2026)

**Entidad:** Hefesto.
**Fuentes:** ficha §2 n.º 3 de `hefesto-sistemas-nuevos-propuesta-20261201.md`, spec de plataforma unificada y su anexo de contratos, spec R8, spec R7, spec R11, `hefesto-scaffold` en `origin/develop` (a62d497), y web oficial (chilecompra.cl, api.mercadopublico.cl, XML oficial de LeyChile). Todo consultado el 1-dic-2026.
**Marcas:**
- **[V]**: verificado en fuente oficial.
- **[V-3º]**: verificado solo en la web del propio tercero.
- **[no lo sé]**: no se pudo verificar.

## Lo que entiendo

Licita es para la pyme que vende o quiere vender al Estado: construcción menor, aseo, alimentación, TI, insumos, transporte o capacitación. Hoy esa pyme revisa Mercado Público a mano, se le pasan plazos y oferta con documentos vencidos. Licita hace cuatro cosas:
- Cruza cada día las licitaciones y compras ágiles nuevas con el perfil del proveedor (rubro, región, monto) y explica por qué calza.
- Lleva el calendario de hitos de las que sigue: preguntas, cierre, adjudicación.
- Guarda los documentos del proveedor con su vencimiento y arma una lista de chequeo por licitación.
- Resume las bases con IA, que responde «no lo encuentro» cuando la base no trae el dato.

Licita no postula por el cliente y no garantiza adjudicación.

## Hallazgos que cambian el diseño

### Invalidan la ficha

- **El mercado está lleno y es barato. No es «no verifiqué».** Hay al menos cuatro productos que ya hacen alertas con IA, análisis de bases, compra ágil y competencia, desde $0 hasta unos $70.000 netos al mes [V-3º]:

  | Producto | Precio neto al mes | Qué trae |
  |---|---|---|
  | [AdjudicaPro](https://adjudicapro.cl/planes) | Gratis, $5.990 o $19.990 | Plan Radar: «Chat de Bases» sobre el PDF, ganadores y precios históricos. Plan Postulador: estado de las postulaciones y compra ágil cada 15 min. |
  | [Vendify](https://vendify.cl/precios) | $29.990, $39.990 o $69.990 (primer mes $14.990) | Plan Gana: 100 análisis de bases al mes, WhatsApp y cotización con IA. |
  | [Licitados](https://licitados.cl/) | Gratis o desde $14.990 | Resumen de bases, verificador de requisitos, borrador de oferta y «Radar Competidor» por RUT. |
  | [IAvance](https://iavance.cl/) | $29.000 | Precio visto solo en el buscador [no abrí la página]. |
  | [LicitaAlert](https://licitalert.online/) | $19.990 | Precio visto solo en el buscador [no abrí la página]. |
  | [IPublic](https://ipublic.cl/suscripcion/) | $15.000 | Precio visto solo en el buscador [no abrí la página]. |
  | [LicitaFlix](https://licitaflix.cl/) | Desde 1 UF | Asesoría con alertas; precio visto solo en el buscador [no abrí la página]. |

  Además, Mercado Público ya envía gratis al proveedor un correo diario con las licitaciones de sus rubros [V: chilecompra.cl, nota «actualiza tus rubros»]. El diferenciador de la ficha, que sea un radar con IA que lee las bases, **ya es un commodity**. Lo que no vi en ninguno es la bóveda documental con vencimientos ligada al Registro de Proveedores y a las garantías, ni la integración con la operación de la pyme: Cobra (cobrar al Estado a 30 días), R2 (facturar la orden de compra), equipo y firmas.

- **La API no entrega las bases.** La de licitaciones (v1) trae cabecera, fechas, ítems UNSPSC y adjudicación por línea, pero ningún adjunto [V: PDF `Documentacion-API-Mercado-Publico-Licitaciones.pdf`, campos 1–97]. La de compra ágil (v2) lista `documentos[].id/nombre`, pero no documenta cómo descargarlos [V: guía API Compra Ágil v2, mayo-2026, §6].
  - Las condiciones de uso exigen acceder «exclusivamente a través de los mecanismos descritos» [V: chilecompra.cl/api, actualizada el 30-nov-2026]. Bajar los PDF raspando el portal queda fuera de esas condiciones.
  - Leer bases con IA obliga a que **el usuario suba el PDF**, hasta que llegue el portal API nuevo, que promete adjuntos y está licitado (869591-10-LP26, adjudicación 30-sep-2026) sin fecha de salida [V].
- **«Tamaño S» es optimista.** Lo pequeño es el radar; la bóveda, el checklist, la IA sobre los PDF y los hitos llevan el sistema a **M**.

### API de Mercado Público [V: chilecompra.cl/api, PDF de documentación]

- **Ticket:**
  - Se pide con Clave Única y el RUT de una persona natural. Hay **un ticket por persona**, sin tickets de empresa.
  - Licitaciones y órdenes de compra (v1): el ticket va como parámetro de la URL.
  - Compra ágil (v2, `api2.mercadopublico.cl`): el ticket va en el header y la cuota se cuenta por día calendario, con error 429. «Si requiere una cuota mayor, contacte a ChileCompra».
- **Límite:** 10.000 solicitudes diarias por ticket, que no se pueden cambiar en v1. Hay monitoreo por IP y se recomienda la descarga masiva entre las 22:00 y las 07:00. Excederlo o eludirlo puede llevar a suspensión o bloqueo.
- **Endpoints:**
  - `servicios/v1/publico/licitaciones.{json,xml}` con `codigo`, `fecha` (ddmmaaaa), `estado` (activas/publicada/cerrada/desierta/adjudicada/revocada/suspendida/todos), `CodigoOrganismo` y `CodigoProveedor`. Sin `codigo` devuelve un listado básico; el detalle va por código, a razón de una solicitud por licitación.
  - `ordenesdecompra.{json,xml}`, con los mismos filtros.
  - `Empresas/BuscarProveedor?rutempresaproveedor=` y `BuscarComprador`.
  - v2: `GET /v2/compra-agil` (sincronización incremental con `ttl_cambio_ms` o `cambio_desde/hasta`, `region`, `estado`, `q`) y `/v2/compra-agil/{codigo}`. No tiene filtro por organismo.
- **Competencia:** sí está disponible.
  - Licitaciones: RUT, nombre, cantidad y monto unitario adjudicado por línea (campos 94–97), más `UrlActa`.
  - Compra ágil: `proveedores_cotizando[]` con RUT, razón social y `es_emt`.
  - Algunos de esos RUT son de **personas naturales**, como los servicios personales del tipo LS o los proveedores que emiten boleta.
- **Uso comercial:**
  - El acceso es gratuito «para todo tipo de usuarios».
  - Las condiciones no prohíben ni autorizan expresamente el uso comercial. Sí dicen que ChileCompra no responde por «actividades comerciales o cobros asociados a dichos desarrollos», así que lo suponen.
  - Si se publican los datos sin modificar, hay que atribuir la fuente a la Dirección ChileCompra.
  - El servicio es voluntario, «no genera derechos adquiridos» y se puede suspender o cambiar en cualquier momento.
  - No nombran ninguna licencia de datos [no lo sé].
- **Consecuencia:** con un ticket personal y 10.000 solicitudes al día, el radar debe ser **un catálogo compartido que se descarga una sola vez para todos los clientes**, nunca una consulta por cliente. El volumen diario de licitaciones nuevas, y por tanto si la cuota alcanza para el detalle de todas, [no lo sé]. Hay que medirlo en la prueba de concepto.

### Ley 19.886, Ley 21.634 y DS 661 [V: XML de LeyChile, idNorma 1198903 y 1209290]

- **Ley 21.634:** publicada el 11-dic-2023.
  - Rige en general un año después de su publicación (art. 1º transitorio). ChileCompra cuenta esa vigencia desde el 12-dic-2024.
  - Desde el 11-jun-2025 rigen la subasta inversa electrónica, el diálogo competitivo, los contratos para la innovación y la economía circular.
  - Probidad (Capítulo VII): vigente desde la publicación.
- **Reglamento:** el DS 661 de Hacienda, publicado el 12-dic-2024, reemplaza al DS 250. No tiene modificaciones posteriores en LeyChile (versión 2024-12-12).
- **Registro de Proveedores:** para contratar, la inscripción es obligatoria y la información debe estar al día (art. 4 de la Ley 19.886, modificado). ChileCompra lo aplica también para ofertar desde el 12-dic-2024 [V: chilecompra.cl].
  - La inscripción acredita la idoneidad (DS 661, art. 26) y **vence cada semestre o cada año**. Se renueva pagando la tarifa dentro de los 60 días previos al vencimiento (art. 152).
  - Las tarifas son diferenciadas para las empresas de menor tamaño (art. 147). Monto vigente: [no lo sé].
  - Hay inhabilidades: deuda tributaria de más de 500 UTM con más de un año (o de 200–500 UTM con más de dos años) sin convenio, deuda previsional de más de 12 meses, y liquidación concursal (art. 154). También hay inhabilidad sobreviniente (art. 159).
  - **Esto es el corazón de la bóveda.**
- **Plazos mínimos entre llamado y cierre (art. 46):**

  | Monto | Plazo mínimo | Rebaja posible |
  |---|---|---|
  | Desde 5.000 UTM | 30 días corridos | — |
  | 1.000 a 5.000 UTM | 20 días corridos | Hasta 10 si el bien o servicio es simple |
  | 100 a 1.000 UTM | 10 días corridos | Hasta 5 si es simple |
  | Menos de 100 UTM | 5 días corridos | — |

  El cierre nunca puede caer en día inhábil, ni en lunes o en el día siguiente a un inhábil antes de las 15:00. Sirve para validar las fechas que trae la API y para avisar a tiempo.
- **Compra ágil (arts. 97–98):**
  - Hasta 100 UTM, con al menos 3 cotizaciones a través de Mercado Público.
  - Por regla general es para empresas de menor tamaño y proveedores locales.
  - Basta la orden de compra aceptada; no exige acto administrativo.
  - Es el segmento natural de la pyme.
- **Garantías:**
  - La de seriedad es excepcional, solo en licitaciones de más de 5.000 UTM y con un tope del 3% (art. 52).
  - La de fiel cumplimiento es obligatoria sobre 1.000 UTM y es del 5% del precio neto (art. 121). En servicios dura hasta 60 días hábiles después de terminado el contrato (art. 122).
  - Ambas se pueden otorgar en forma electrónica bajo la Ley 19.799.
- **Pago del Estado:** dentro de 30 días corridos desde la factura, o hasta 60 si las bases lo fundan, y siempre tras la recepción conforme registrada en el sistema (art. 133). **Es el puente con Cobra.**
- **Ley 21.719:** rige desde el 15-oct-2027 (Ley 21.855, DO 23-nov-2026; dato tomado del brief 01). Hoy rige la Ley 19.628.

## Preguntas para César

1. **¿Dónde vive Licita y qué tiene de gratis?**
   - (a) Radar en Central, gratis o freemium, y el resto (bóveda, checklist, IA sobre bases, hitos) como complemento con isla desde Básico. Cumple la regla 2: el radar usa datos públicos sin datos de terceros (plataforma :466-468) y Central no guarda datos de operación (:49-51).
   - (b) Todo dentro de la isla, desde Básico, sin parte gratuita.
   - (c) Producto independiente con precio propio, fuera de los planes.
   - **Recomiendo (a).** Frente a gratuitos como AdjudicaPro, Licitados y la propia ChileCompra, un radar de pago no se vende. El radar gratis sirve de captación hacia la isla, y el catálogo compartido es justo lo que obliga la cuota de un ticket.
2. **¿Cómo llegan las bases a la IA?**
   - (a) El usuario sube el PDF: cumple las condiciones de uso y suma un clic.
   - (b) Raspar el portal: es automático, pero queda fuera de «exclusivamente a través de los mecanismos descritos» y se rompe con cualquier cambio del portal.
   - (c) No hacer IA sobre bases hasta que el portal API nuevo publique los adjuntos.
   - **Recomiendo (a) y migrar a la API cuando exista.** **Descartar (b)**: el ticket es personal, a nombre de César, y un bloqueo apaga el radar de todos los clientes.
3. **¿Se muestran los competidores por RUT?**
   - (a) Sí, tal como lo da la API, igual que Licitados.
   - (b) Solo personas jurídicas con nombre; las personas naturales van agregadas o enmascaradas.
   - (c) Solo precios agregados por ítem UNSPSC, sin nombres.
   - **Recomiendo (b).** Que el dato venga de una fuente pública no exime de base de licitud ni de minimización bajo la Ley 21.719. Perfilar a una persona natural por sus ventas al Estado es el único riesgo real de datos que tiene Licita.
4. **¿Con qué canal se avisa al proveedor?**
   - (a) Correo y ntfy (kit `hefesto-alertas-ntfy-supabase`, sin desplegar).
   - (b) WhatsApp por R7. Choca con dos cosas: R7 es el canal del negocio hacia su cliente final (spec R7 :86-100) y Studio decidió que «Hefesto nunca inicia la conversación por WhatsApp». Además, un aviso de licitación nueva arriesga caer en la categoría marketing de Meta.
   - **Recomiendo (a) en el MVP.** WhatsApp solo para hitos de licitaciones que el usuario ya sigue, que encajan como utility, y solo si César revierte esa decisión de Studio.
5. **¿Licita es un producto en sí o la puerta de entrada a Cobra y R2?**
   - (a) Producto en sí, que compite en precio con los siete productos de la tabla.
   - (b) Gancho: radar gratis, y el pago está en «gané, ahora facturo (R2), cobro al Estado a 30 días con recepción conforme (Cobra) y mantengo mi Registro al día».
   - **Recomiendo (b).** Es el único ángulo que ningún competidor revisado cubre. Esto cambia el orden: Licita después de Cobra, no en paralelo.

## Enfoques de construcción

- **A. Recolector compartido más módulo en la isla (recomendado).**
  - Un recolector único (job programado, un ticket, de noche más incremental) llena un catálogo público normalizado.
  - Central hace el cruce con los perfiles y avisa.
  - El módulo `licita` en la isla del cliente guarda lo privado: licitaciones seguidas, bóveda, checklist, hitos y la IA sobre los PDF subidos.
  - Usa el puntaje aditivo explicado de Lead Finder (`hefesto-lead-finder/backend/app/services/scoring.py:95-145`) como plantilla.
- **B. Todo en la isla, cada cliente con su propio ticket.** No funciona: el ticket es por persona con Clave Única, el cliente tendría que pedirlo y la cuota diaria se repite sin necesidad.
- **C. Reutilizar Lead Finder (Python/Celery) como recolector.** Es posible: tiene `beat` único (spec R11 :94). Pero mete un segundo stack en la ruta crítica de un producto Laravel. Conviene solo si R11 ya está en producción cuando arranque Licita.

## MVP vendible

**Entra:**
- Recolector de licitaciones (v1) y compra ágil (v2) con reintentos y manejo del 429.
- Perfil por rubro UNSPSC, región, rango de monto y palabras clave.
- Puntaje de encaje con el motivo escrito.
- Correo diario y ntfy.
- Seguimiento de una licitación con hitos calculados, validados contra el art. 46 y con avisos a 72 h y 24 h.
- Bóveda de documentos con vencimiento: inscripción en el Registro, certificados de deuda y garantías, con aviso 60 días antes de vencer la inscripción (art. 152).
- Checklist por licitación, armado a mano desde una plantilla.
- Resumen de las bases por IA sobre el PDF subido, con cita de página y «no lo encuentro».
- Atribución visible: «Fuente: Dirección ChileCompra».
- Panel Filament y vista del cliente en Inertia, con parada ante César.

**Queda fuera:**
- Raspar el portal.
- Redactar la oferta técnica o económica.
- Postular por el cliente.
- Precio sugerido.
- Radar de competidores con personas naturales.
- WhatsApp.
- Convenio marco.
- Plan anual de compras.

**Riesgos y su mitigación:**
- **Dependencia del servicio de ChileCompra.** El servicio «no genera derechos adquiridos» y el ticket es personal. Mitigación:
  - pedir a ChileCompra un ticket de integrador o con cuota mayor (la guía v2 lo prevé);
  - documentar a quién pertenece el ticket;
  - degradar con elegancia si la API cae.
- **Que se lea como asesoría que garantiza adjudicación.** Mitigación:
  - términos que digan «la IA resume, no decide»;
  - cita obligatoria de la página;
  - aviso de que la base oficial manda.
- **Ley 21.719 (desde oct-2027; hoy Ley 19.628):**
  - El perfil y los documentos del proveedor son datos del cliente en su isla. Hefesto es el encargado, con contrato de encargo.
  - Los RUT de personas naturales que trae la API se minimizan (pregunta 3).
  - Los PDF de bases son públicos, pero pueden traer nombres de funcionarios; se seudonimizan antes de enviarlos al LLM, con el seudonimizador de R8 (D4, :71-79).
  - Logs sin el contenido de los documentos.
- **Costo de IA.** Se controla con el tope de Derechos (`Entitlements::limit`, anexo :250-297) por cuenta y por día, como R8.

## Tamaño y dependencias

**Tamaño: M** (4–6 semanas), no S. El radar solo es S (1–2 semanas); la bóveda, la IA sobre los PDF y los hitos suman el resto.

**Bloqueantes:**
1. **Ticket de producción a nombre de quién y con qué cuota.** Es un trámite con ChileCompra, no código; hay que iniciarlo ya.
2. Patrón `presets/modulos/` en `develop`: hoy no existe. Es el mismo bloqueante de Cobra, R1 y R2.
3. **PU-4 Derechos**, para el radar freemium y el tope de IA. Depende de R1 y R2 (plataforma :629).
4. **R8 integrado y extendido.** R8 está en la rama `feature/r8-asistente-ia-spec`, sin aprobar en firme y con 6 preguntas abiertas (:231-244). **No ingiere PDF:** el RAG es fase 2, solo como contrato (D8 :119-130), y falta un proveedor de embeddings. Para bases de 20 a 100 páginas, mandar el PDF entero al modelo con caché de prompt evita los embeddings. Es una pregunta para la spec, no para hoy.
5. Notificador consolidado (C10). Hoy está repetido en R1, R2 y otros.

**Reutilización:**
- `hefesto-statemachine` (`core-rs/crates/hefesto-statemachine`, y la versión PHP en `packages/hefesto-php/src/StateMachine/`) para el estado de cada seguimiento: interesado, preparando, ofertada, adjudicada, perdida.
- `app/Avisos/FuenteDeAvisos.php` para mostrar hitos y vencimientos en el escritorio.
- `SystemNotification` para correo.
- El scheduler de `routes/console.php` y el patrón outbox (`HeadlessRebuildOutbox`) para el recolector.
- `Persona` y `RutValido` para el RUT del proveedor.
- Kits Paperless (OCR en español) y DocuSeal/SignuDoc para la fase 2 del expediente.

Lo nuevo de verdad es el recolector con cuota compartida, el modelo de datos de licitaciones (UNSPSC, tipos L1–LR, estados), el puntaje de encaje, la bóveda con vencimientos del Registro y las garantías, y la ingesta de PDF para la IA.
