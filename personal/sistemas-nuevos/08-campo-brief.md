# 08 · Hefesto Campo: cosecha a trato, temporeros y cuaderno de campo. Brief de brainstorming (1-dic-2026)

**Entidad:** Hefesto.
**Fuentes:**
- Ficha §2.8 de `hefesto-sistemas-nuevos-propuesta-20261201.md` (líneas 329-361), §4 (:465) y §2.10 (:398-437).
- Spec de piezas comunes (`hefesto-piezas-comunes`), plataforma unificada y su anexo de contratos, spec U2, spec R7.
- `hefesto-scaffold` en `origin/develop` (`a62d497a`) y las ramas `feature/md-sync` y `feature/md-sync-pull`.
- Web oficial: LeyChile (XML de idNorma 207436, versión 2026-07-23), dt.gob.cl, Diario Oficial, globalgap.org, y la web de cada competidor.

Todo se consultó el 1-dic-2026.
**Marcas:**
- **[V]**: verificado en fuente oficial.
- **[V-3º]**: verificado solo en fuente de terceros.
- **[no lo sé]**: no se pudo verificar.

**No se repite** lo que ya verificaron otros briefs: Ley 21.719 (rige desde el 15-oct-2027), R7 sigue en rama, `presets/modulos/` no existe en develop.

## Lo que entiendo

Campo es un módulo para el productor frutícola u hortícola pequeño o mediano, y para su contratista agrícola. Hace tres cosas:
- **Registro de producción a trato:** el capataz escanea la tarjeta del temporero y el bin, caja o kilo en su celular, **sin señal**, en el cuartel.
- **Transparencia diaria:** cada trabajador ve lo que produjo ese día y a qué tarifa. El conflicto del trato nace de la planilla de papel que nadie más ve.
- **Cuaderno de campo:** aplicaciones fitosanitarias con carencia y reingreso, que **bloquean** la cosecha y el ingreso al cuartel mientras corren los plazos.

Se suma la trazabilidad de cuartel a bin para la exportadora.

**Campo no liquida sueldos.** Entrega el devengado por trato a Remuneraciones (#10) o a la contadora (ver la frontera abajo). Es un módulo en la isla del cliente, que comparte con Prevención (#7) el modo terreno sin conexión.

## Hallazgos que cambian el diseño

### Corrigen la ficha

- **El registro de asistencia es un producto regulado aparte; Campo no debe marcar asistencia.**
  - La norma vigente es la **Res. Ex. DT N°38 del 26-04-2024**, no de 2023; rige desde el 09-05-2024 [V: bcn.cl/leychile/navegar?i=1203415]. Su única modificación (DO 25-04-2025) solo posterga un deber de los proveedores [V].
  - **Exige certificación previa.** Primero certifica una entidad privada independiente (hay 5 en el listado de la DT). Después autoriza la DT por Ordinario, en 3 etapas. La autorización dura 24 meses y todo cambio técnico obliga a una nueva [V: dt.gob.cl/portal/1626/w3-article-124477.html, 35 sistemas listados]. El costo [no lo sé].
  - **El modo sin señal solo vale como excepción** «en casos particulares debidamente justificados» (art. 10). La regla es transmitir en línea (art. 9).
  - **Otras exigencias:** comprobante por correo con hash, consulta web del hash, perfil del fiscalizador y 5 años de acceso para el trabajador. La geolocalización no puede bloquear la marca.
  - El art. 33 obliga a llevar el registro también para los temporeros, porque tienen jornada (art. 88). Que el pago sea a trato no los exime: lo deduzco del texto, sin dictamen expreso.
  - **Consecuencia:** un registro de producción que no marca entrada ni salida queda fuera de la Res. 38 (inferencia mía, no confirmada con la DT). Por eso Campo **no debe tener** «hora de llegada» ni nada que parezca marcación.
- **El cuaderno de campo ya es obligación legal, no solo comercial.** Lo impone la **Res. Ex. SAG 243/2025**, refundida por la **7.093/2025** (DO 16-09-2025) [V: bcn.cl idNorma=1210459 y PDF del DO].
  - El n.° 15 exige un «libro foliado o archivo digital» con estos campos: N° de autorización SAG, nombre comercial y lote del producto, fecha y horario, cuartel, especie y variedad, dosis y mojamiento, aplicador, y **fecha y hora de reingreso**.
  - La entrada en vigor es ambigua: puede ser el **20-jul-2026** o el **16-mar-2027**, según desde qué resolución se cuenten los 18 meses. La agricultura familiar campesina tiene 36 meses. Hay que confirmarlo con el SAG.
  - La norma no fija un plazo de conservación.
  - **Esto sube el valor del cuaderno:** se vende por obligación y no solo para la certificación.
- **GLOBALG.A.P. IFA v6 pide más campos que el SAG** [V: PDF oficial FV-Smart v6].
  - El punto 32.02.01 (Major Must) agrega: ingrediente activo, **intervalo de precosecha**, maquinaria, motivo o plaga, y quién autorizó la aplicación.
  - El punto 32.03.01 pide demostrar que se respetó la carencia cruzando las aplicaciones con las fechas de cosecha. **Es justo lo que Campo tiene por unir trato y cuaderno.**
  - Conservación: 2 años. GLOBALG.A.P. no tiene API para cargar registros, solo para validar certificados (GGN).
- **Exportación (Res. SAG 7.550/2021):** trazabilidad conservada 2 años para frescos y 3 para congelados. Los LMR son los nacionales más los del país de destino [V]. Campo debe conservar **3 años**.

### Derecho laboral que obliga al diseño [V: CdT, XML LeyChile 207436]

- **Temporeros, arts. 93 a 95 bis** (el art. 94 bis no existe):
  - Art. 94: contrato escrito en 5 días. Si la faena dura más de 28 días, copia a la Inspección. Los saldos impagos van a la cuenta del seguro de cesantía en 60 días.
  - Art. 95: alojamiento, alimentación y traslado; con plaguicidas, información e implementos.
  - Art. 95 bis: salas cuna comunes.
- **Trato.**
  - Art. 44: se puede pagar «por pieza, medida u obra», sin bajar del **ingreso mínimo**.
  - Art. 54: el comprobante debe mostrar «la forma como se determinó» el pago.
  - Art. 54 bis: anexo con **el detalle de cada operación**, y lo variable devengado no se devuelve ni se compensa.
  - Art. 45: semana corrida sobre lo variable.
  - Guía DT: prohibido descontar producción dañada.
  - **Consecuencia:** el registro de Campo **es la prueba de la remuneración**. Debe ser inmutable: anular es un evento nuevo, nunca un borrado. Debe guardar la tarifa congelada en cada registro y no tener «rechazo de bin» que reste lo ya devengado.
  - No encontré norma que obligue a dar un comprobante **diario** de producción [no lo sé]. La transparencia diaria es diferenciador, no obligación.
- **Ingreso mínimo:** $553.553 desde el 1-05-2026 (Ley 21.830, DO 22-06-2026). Se reajusta por IPC el 1-01-2027 (decreto hasta el 15-01-2027) [V]. Que el sueldo base se garantice aparte o se complete con el trato: [no lo sé] (Ord. 3662/053 de 2010, no leído). **Lo decide Remuneraciones, no Campo.**
- **Obra o faena:** art. 10 bis (Ley 21.122), término por el art. 159 N°5, y 2,5 días por mes según el art. 163 [V].
- **Contratistas agrícolas.**
  - **Art. 92 bis:** registro obligatorio de los intermediarios en la Inspección. Si solo intermedian, los trabajadores son del dueño de la faena.
  - **Arts. 183-B a 183-D:** responsabilidad **solidaria** del productor, que pasa a subsidiaria si ejerce los derechos de información y retención.
  - **Consecuencia:** Campo guarda por trabajador qué contratista lo trajo, si está inscrito y sus certificados.
  - Las EST pueden suministrar temporeros hasta 90 días (art. 183-O).
  - El nombre «F30/F30-1» no lo verifiqué en la ley.
- **Jornada:** 42 horas desde el 26-04-2026 y 40 desde el 26-04-2028, según la guía DT [V-3º; el D.S. 45/1986 no cargó].

### Mercado

Ninguno publica precio.
- **Agrak** (agrak.com, apps Work y Harvest): cosecha por trabajador, contratista, cuartel y bin con QR, tarifas, estado de pago, plan de aplicaciones y cuaderno de campo, **sin conexión** [V]. **Es el competidor directo y ya une trato y cuaderno.**
- **Hectre** (Nueva Zelanda; en Chile con Greenvic y Copefrut): bins por QR, ticket digital, nómina y app del cosechero [V; presencia en Chile V-3º].
- **Talana, Rex+ y Buk:** remuneraciones con tratos. Talana dice estar «certificado DT» en asistencia. **No capturan el bin en terreno** [V/V-3º].
- **GeoVictoria Crew:** asistencia de cuadrillas sin conexión [V].
- **Agrapp y Agrobook FYPA:** cuadernos de campo para productores pequeños [App Store / V-3º].
- **Hueco real:** Agrak y Hectre apuntan a exportadoras grandes, y las suites de RR.HH. no ven el huerto. El diferenciador de la ficha («el software global no conoce al temporero») **es falso frente a Agrak**. Lo que sí diferencia:
  - precio y operación para el productor chico;
  - vista del propio trabajador;
  - bloqueo cruzado de carencia y cosecha;
  - la misma isla que DTE, Caja y Remuneraciones.

## Modo terreno sin conexión: qué requiere de verdad

- **Hoy hay medio camino.**
  - En develop están la cola cifrada del cliente (`OfflineOutboxEngine`, `packages/hefesto-mobile-ui/src/outbox/engine.ts:88`, con `sealJson` en `crypto.ts:89`) y el preset `terreno` (Service Worker, `archivos/frontend-terreno/src/lib/queue.ts:17`).
  - El servidor está **solo en ramas**: `POST /api/v1/sync/batch` en `feature/md-sync` (e4f54db6) y `GET /api/v1/sync/pull` en `feature/md-sync-pull` (0d6432d5).
- **Se baja antes de salir al huerto:**
  - La cuadrilla, con **token de tarjeta y nombre corto, sin RUT**.
  - Las tarifas vigentes, con su id de versión.
  - Los cuarteles.
  - El **estado de carencia y reingreso** de cada cuartel, con su hora de cálculo.
- **Se captura sin red:** un registro solo de agregar, con:
  - `mutation_id` uuidv7 (contrato `@offline`, spec motor declarativo :54/:146);
  - token del trabajador, código del bin, cuartel, labor, cantidad en milésimas (`Cantidad`, piezas comunes :107-140) y unidad;
  - la versión de tarifa congelada;
  - el capataz y el dispositivo;
  - la hora del aparato más un contador monótono.

  Las correcciones van como evento de anulación con motivo, nunca como edición.
- **Varios días sin señal:** la cola tiene que aguantar una jornada completa, o más, sin perder nada si se agota la batería. Para eso hay escritura durable en IndexedDB por registro y una exportación de rescate cifrada.
- **Conflictos que resuelve el servidor:**
  - Mismo bin escaneado por dos capataces: se marca para revisión y **nunca se suma solo**.
  - Tarifa cambiada mientras el capataz estaba sin señal: vale la tarifa congelada y se marca.
  - Registro en un cuartel que estaba en reingreso: se acepta, porque ya ocurrió, y genera una **alerta de seguridad**.
  - Reloj del aparato desfasado: se corrige con el desfase medido al sincronizar.
- **Datos viejos:** si el estado de carencia o reingreso tiene más de N horas, el celular avisa que puede estar desactualizado. Con datos viejos no hay que dar falsa seguridad.
- **Cierre del día:** el capataz cierra la jornada; el servidor emite el resumen por trabajador con hash, y desde ese momento lo puede ver el trabajador.
- **Robo o pérdida del celular:** cada aparato tiene su propia llave y se puede revocar. Hoy **no hay** expiración `ttlSeconds` ni llave del Tauri (`hefesto-mobile-ui/README.md:120-130`): eso es un pendiente común con Prevención.
- **No incluye:** marca de asistencia, GPS del trabajador ni biometría.

## Frontera con Remuneraciones (#10)

- **Campo es dueño de la producción:**
  - cantidades por trabajador, día, labor y cuartel;
  - tarifas y sus versiones;
  - el **devengado bruto por trato** (cantidad × tarifa congelada);
  - el detalle por operación, que sirve como anexo del art. 54 bis.
- **Campo emite** `ProduccionCerrada` (por día) y `TemporadaCerrada` por `com_outbox`. Además exporta CSV o XLSX para la contadora o para Talana o Rex+.
- **Remuneraciones es dueña del cálculo legal:** sueldo base, garantía del ingreso mínimo, semana corrida (art. 45), feriado proporcional, cotizaciones, impuesto, Previred, LRE, finiquito y el depósito de saldos del art. 94.
- **Campo nunca muestra «lo que vas a recibir»**, solo «lo que produjiste y su valor a trato». Así se evita que un número de Campo se tome como la liquidación.

## Preguntas para César

1. **¿Qué hace Campo con la asistencia?**
   - (a) Nada: solo registra producción, y el cliente usa un sistema certificado aparte (Talana, GeoVictoria, libro).
   - (b) Certificar Campo ante la DT: certificadora privada más 3 etapas de la DT, 24 meses, costo [no lo sé], y sin conexión solo como excepción, lo que choca con el huerto.
   - (c) Un registro informal de «presencia»: **descartar**, porque parece un sistema de asistencia no autorizado.
   - **Recomiendo (a)**, y estudiar (b) solo si Remuneraciones lo pide.
2. **¿Cómo se identifica al temporero en el huerto?**
   - (a) Tarjeta QR impresa por Campo, con un token sin RUT: cuesta casi nada, funciona sin conexión y se reemplaza fácil.
   - (b) Pulsera NFC: más rápida, pero hay que comprar y repartir hardware.
   - (c) El teléfono del trabajador: no todos tienen, más batería, más datos.
   - **La biometría queda descartada** (dato sensible, sin necesidad).
   - **Recomiendo (a).**
3. **¿Cómo ve el trabajador su producción?**
   - (a) Plantilla WhatsApp *utility* diaria: depende de que R7 se integre, del opt-in **del trabajador** y de un costo por mensaje.
   - (b) Enlace o QR personal firmado (el reverso de su tarjeta) a una vista de solo lectura, sin cuenta: sin costo por mensaje y sin R7.
   - (c) Ticket impreso por Bluetooth en el huerto.
   - **Recomiendo (b) en el MVP y (a) en la fase 2.**
4. **¿Quién es el cliente (tenant)?**
   - (a) El productor, con los contratistas como cuadrillas dentro: él responde solidariamente (art. 183-B) y quiere el control.
   - (b) El contratista agrícola que trabaja para varios productores: obliga a compartir datos entre tenants y le agrega el registro del art. 92 bis.
   - **Recomiendo (a).** Al contratista se le da acceso delegado (M11) más adelante, no un producto aparte.
5. **¿Qué entra primero: trato, cuaderno o los dos?**
   - (a) Solo el cuaderno: obligación SAG nueva, casi sin datos de trabajadores, y depende menos de la sincronización.
   - (b) Solo el trato: es el dolor del conflicto, pero ahí Agrak ya está.
   - (c) Los dos con un cuaderno mínimo: comparten el modelo de cuartel, y el bloqueo cruzado de carencia y cosecha es lo único que nos distingue.
   - **Recomiendo (c).** Si la sincronización se demora, (a) se puede vender antes.

## Enfoques de construcción

- **A. Módulo `presets/modulos/campo` en la isla sobre el preset `terreno` y un «modo terreno» común (recomendado).**
  - Primero se integra la sincronización (`md-sync` y `md-sync-pull`) como pieza común compartida con Prevención.
  - Después, Campo como módulo con su máquina de estados: la jornada (abierta → cerrada → exportada) y la aplicación (programada → aplicada → en carencia → liberada).
- **B. App nativa aparte** (Tauri/KMP): mejor para la batería y la cámara, pero duplica la pila y en Hefesto no hay app nativa lista. Queda para después.
- **C. SaaS multi-tenant en Central:** **descartado**, porque Central no guarda datos de gestión de clientes (plataforma §5.3).

## MVP vendible

**Entra:**
- Cuarteles, labores y tarifas versionadas.
- Trabajadores con `CifradoCast` e índice ciego, y documento RUT **o pasaporte o DNI** (muchos son migrantes y `hefesto-chile` solo valida RUT).
- Contratista con la marca de inscrito según el art. 92 bis y sus certificados adjuntos.
- Tarjeta QR.
- Captura sin conexión con anulación con motivo, y cierre del día.
- Resumen por trabajador con hash y enlace firmado.
- Cuaderno con la **unión de los campos SAG 243 y GLOBALG.A.P. 32.02.01**, y bloqueo de carencia y reingreso.
- Informe que cruza aplicaciones y cosecha (32.03.01).
- Etiqueta QR de bin y trazabilidad cuartel → bin.
- Exportación del devengado y conservación de 3 años.

**Queda fuera:**
- Asistencia.
- Cálculo de sueldo.
- WhatsApp (fase 2).
- Bodega de agroquímicos (va con la pieza común de inventario).
- Clima automático.
- Firma del trabajador (el núcleo no tiene firmas).
- Calibre y peso por IA.
- Maquinaria (Snipe-IT es un servicio aparte).
- Alertas de los plazos del art. 94: fase 2, o en Remuneraciones.

**Riesgos legales y su mitigación:**
- **Ser la prueba de la remuneración.** Registro solo de agregar, tarifa congelada, sin descuentos y bitácora. Además, los términos dicen que la liquidación la calcula el empleador.
- **Parecer un sistema de asistencia.** No hay campos de entrada ni salida, y los términos lo dicen expresamente.
- **Datos de temporeros migrantes (Ley 19.628 hoy y 21.719 desde oct-2027).** El productor es el responsable del tratamiento y Hefesto el encargado, con contrato de encargo.
  - Base de licitud: ejecución del contrato de trabajo.
  - Minimización: el celular no guarda el RUT, no hay GPS de personas ni biometría.
  - Cifrado con `CifradoCast` (falla si el dato fue manipulado), no `EncryptedSeguro` (devuelve el texto crudo si no descifra) (piezas comunes :38).
  - Retención: 3 años.
  - Los derechos del titular van por el panel ARCOP.
- **Seguridad de las personas.** Cuaderno incompleto o reingreso mal calculado: los plazos salen de la etiqueta que se ingresa, el sistema avisa cuando los datos están viejos, y los términos dicen que no reemplaza al asesor ni al SAG.
- **Fecha de vigencia de la Res. SAG 243:** confirmarla con el SAG antes de usarla en la venta.

## Tamaño y dependencias

**Tamaño: M alto (6–8 semanas).** Por la sincronización con conflictos, el cuaderno y los documentos de migrantes. Más **1–2 semanas comunes** para integrar y endurecer la sincronización, que se reparten con Prevención.

**Bloqueantes:**
1. Integrar `feature/md-sync` y `feature/md-sync-pull` a develop, más la revocación por aparato y el TTL. **Sin esto no hay sin conexión de verdad.**
2. El patrón `presets/modulos/` (hoy solo en `feature/req-nucleo`).
3. Piezas comunes, planes 1–2 (`comun` con `Cantidad`, `com_outbox` y `com_solicitudes`; el patrón de `clientes`), de la spec de piezas comunes :335-346. Hoy solo spec.
4. U2: rol capataz en `TenantRole` (spec equipo :236).
5. PU-4 Derechos, para venderlo como complemento (contratos :250-298).
6. Fase 2: R7 integrado; Remuneraciones (#10) como consumidor de `ProduccionCerrada`.

**Reutilización:**
- `hefesto-chile/rut.rs:137` y `Rut.php`.
- `HasDeclarativeStateMachine`.
- `hefesto-crypto` (`BlindIndex`, `merkle` para sellar el cuaderno).
- Polars (`data-py/src/hefesto_crud/polars_spec.py:64`) para la exportación de temporada.
- `documentos` (PDF y QR con sha256), solo en spec.

**Lo nuevo de verdad:**
- La captura sincronizable con sus reglas de conflicto.
- Las tarifas versionadas.
- El trabajador con documento extranjero.
- El cuaderno con bloqueo cruzado.
- La vista del trabajador.
