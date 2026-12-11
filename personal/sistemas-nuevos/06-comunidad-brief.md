# 06 · Hefesto Comunidad: administración de condominios (Ley 21.442). Brief de brainstorming (1-dic-2026)

**Entidad:** Hefesto.
**Fuentes:**
- Ficha §2.6 de `hefesto-sistemas-nuevos-propuesta-20261201.md`.
- `01-cobra-brief.md`, `04-caja-brief.md` y la spec de piezas comunes (`hefesto-piezas-comunes/.../2026-12-01-nucleo-piezas-comunes-design.md`).
- Web oficial: Diario Oficial y leychile.cl, más la web de cada competidor.

Todo se consultó el 1-dic-2026.
**Marcas:**
- **[V]**: verificado en fuente oficial.
- **[V-3º]**: verificado solo en fuente de terceros o en la web del propio competidor.
- **[no lo sé]**: no se pudo verificar.

**No se repite** lo ya verificado en otros briefs:
- La Ley 21.719 rige desde el 15-oct-2027 (Ley 21.855).
- No hay API oficial del RCV.
- Fintoc no tiene precio público.
- `presets/modulos/` no existe en `develop`.
- R7 sigue en rama.

## Lo que entiendo

Comunidad es el sistema con el que un **administrador de condominios** lleva sus comunidades. Hace cinco cosas:
- Calcula y emite el gasto común de cada unidad según su prorrateo.
- Cobra y concilia contra la cuenta exclusiva del condominio.
- Rinde cuentas al comité cada mes.
- Hace asambleas y consultas por escrito con quórum ponderado.
- Lleva el libro de novedades y la conserjería.

**A quién se vende:** al administrador profesional, que tiene muchas comunidades y paga por todas, y al comité autogestionado.

**Por qué ahora:**
- La Ley 21.442 y sus dos reglamentos (2024 y 2025) convirtieron en obligación medible lo que antes era buena práctica: rendición mensual documentada, cuenta bancaria exclusiva conciliada, presupuesto anual, actas en 30 días y libro de novedades con respuesta en 20 días.
- El administrador remunerado debe estar inscrito en un registro público del Minvu.

## Hallazgos que cambian el diseño

### Norma verificada

| Norma | Qué es | Fuente [V] |
|---|---|---|
| **Ley 21.442** | Nueva Ley de Copropiedad Inmobiliaria. Publicada en el DO el **13-abr-2022** (N° 43.228). | DO, CVE 2113776; leychile idNorma=1174663 |
| **DS 7/2023 (Minvu)** | Reglamento de la Ley 21.442. Promulgado el 4-abr-2023 y **publicado el 9-ene-2025** (DO N° 44.044). | leychile idNorma=1210089 |
| **DS 5/2023 (Minvu)** | Reglamento del Registro Nacional de Administradores de Condominios. Promulgado el 22-mar-2023 y **publicado el 26-mar-2024**. | leychile idNorma=1202148 |

**Modificaciones:** las que encontré (Ley 21.650 de ene-2024 sobre los arts. 80 y 1° transitorio; una ley de abr-2025 sobre los arts. 60 y 70; Ley 21.842 de sep-2026 sobre el art. 8°) **no tocan** los artículos de los que depende el diseño [V-3º: Garrigues y Cuatrecasas]. No pude leer el texto refundido completo de la BCN, que carga en forma dinámica, así que la lista de modificaciones puede estar incompleta [no lo sé].

### Obligaciones que el software debe modelar

**Registro Nacional de Administradores** (Ley, art. 19; DS 5):
- El administrador o subadministrador, sea gratuito u oneroso, debe **mantener vigente su inscripción**. El registro es único, público, obligatorio y gratuito, y se lleva en la plataforma condominios.minvu.cl (DS 5, arts. 1, 3, 6 y 14).
- **Categoría onerosa:** además pide educación media y un curso acreditado o una certificación ChileValora (art. 11).
- **Prueba de inscripción:** un certificado con **vigencia de 60 días** (art. 21).
- **Actualización:** el certificado de antecedentes se renueva cada año (art. 20) y los cambios se avisan en 10 días hábiles (art. 22).
- No encontré una API del registro [no lo sé]. **Para el diseño:** Comunidad guarda el certificado del administrador y avisa antes de que venza. No es un integrador con el Minvu.

**Rendición de cuentas** (Ley, arts. 14, 21 y 22; DS 7, arts. 24 y 26–29):
- Es **mensual ante el comité** y se repite en cada asamblea ordinaria y al término del mandato.
- **Contenido:**
  - detalle de ingresos y gastos, incluidas remuneraciones y cotizaciones del personal;
  - saldo de caja;
  - **copia informada por el banco de todas las cuentas, con sus cartolas**;
  - respaldo de los seguros pagados.
- **Plazos:** la documentación se entrega con 24 h de anticipación. Hay 15 días para responder las observaciones al balance (DS 7: nueva votación dentro de los 10 días siguientes).
- **Contabilidad (DS 7, art. 24):** actualización mensual con cuentas **conciliadas**, fondo de reserva, multas, intereses y el detalle de pagos por unidad.
- **Presupuesto (art. 22):** presupuesto de 12 meses enviado con 30 días de anticipación.
- **Consecuencia:** es justo lo que producen Caja más un informe. **Es el centro del producto, no un anexo.**

**Cuenta exclusiva** (Ley, art. 33):
- Cuenta corriente o de ahorro **exclusiva del condominio**, abierta a su nombre y con las personas habilitadas que designe la asamblea.
- El fondo de reserva puede estar en esa misma cuenta (art. 39).
- **Consecuencia:** el dinero de los copropietarios **nunca** pasa por Hefesto ni por el administrador. Todo pago en línea debe liquidarse en la cuenta del condominio.

**Asambleas** (Ley, arts. 13–16; DS 7, arts. 14, 16 y 17):
- **Modalidades:** presenciales, **telemáticas o mixtas** (art. 16). La participación virtual se habilita en el reglamento de copropiedad y debe asegurar una votación «efectiva y simultánea» (art. 15).
- **Identidad (DS 7):** en videoconferencia se verifica **con imagen y voz** al acreditar la asistencia y al votar.
- **Consulta por escrito** (art. 15): aprueba cualquier materia si se alcanza el quórum por escrito.
  - Sin un mecanismo propio, la identidad se verifica con **el correo registrado** (DS 7, art. 17).
  - Las materias de mayoría absoluta del reglamento y las de mayoría reforzada (66 %) exigen **certificación notarial**.
- **Voto:** un voto por copropietario, **ponderado por sus derechos**, y **solo vota el copropietario hábil**, es decir, al día en sus pagos (arts. 2 N°13 y 15).
- **Quórums:**
  - ordinaria: 33 % para constituir y mayoría de asistentes;
  - extraordinaria: mayoría absoluta de derechos;
  - reforzada: 66 %.
- **Actas:** libro foliado en papel o digital, **firmado en forma presencial o electrónica dentro de 30 días**. La multa es de 1 a 3 UTM.
- **Citación:** por carta certificada o correo, con 5 a 15 días de anticipación (art. 16).
- **Consecuencia:** Rallly o LimeSurvey (la ficha) no sirven, porque no ponderan por derechos ni excluyen a los inhábiles. El voto debe vivir junto al estado de la deuda.

**Fondo común de reserva** (art. 39):
- Recargo **no inferior al 5 % del gasto común mensual**, más multas, intereses y aportes por el uso y goce exclusivo de bienes comunes.
- Debe incluir provisión para las indemnizaciones del personal.
- Su uso lo autoriza el comité. El uso en gastos ordinarios requiere la mayoría absoluta de la asamblea.

**Cobro** (arts. 6, 7, 31, 32 y 36; DS 7, arts. 9 y 27):
- **Pago y mora:** dentro de 10 días desde el aviso de cobro, salvo otro plazo del reglamento. La mora genera el interés del reglamento, **con tope del 50 % del interés corriente bancario**.
- **El aviso de cobro debe mostrar:**
  - la proporción de la unidad;
  - el fondo de reserva;
  - intereses y multas;
  - **el total de ingresos, los egresos del mes y el saldo de caja del condominio**.
- **Mérito ejecutivo:** el aviso firmado por el administrador, **de forma presencial o electrónica**, tiene mérito ejecutivo (art. 32). La firma electrónica del aviso es una función con valor jurídico.
- **Convenio de pago:** se permite con morosos de **3 o más cuotas**, en hasta 12 cuotas, con un pie de al menos 30 % y con acuerdo del comité. Sus cuotas van en el aviso mensual (DS 7, art. 9).
- **Suspensión de servicios** (arts. 20 N°9 y 36; DS 7, art. 27):
  - procede con **3 o más cuotas** morosas, continuas o discontinuas, con requerimiento escrito y autorización del comité;
  - abarca un solo servicio a la vez (electricidad, telecomunicaciones o calefacción);
  - **nunca** procede si en la unidad vive una persona electrodependiente, ni por deudas devengadas durante un estado de catástrofe;
  - se avisa con **5 días corridos de anticipación**;
  - el pago o el convenio la evitan;
  - si ya se hizo, el servicio se repone **a más tardar el día hábil siguiente** al pago.
- **Consecuencia:** es una máquina de estados con guardas legales, y es el diferenciador más claro.

**Lista de morosos:**
- El DS 7 (arts. 5–7) dice que los demás copropietarios solo reciben **información estadística no asociable a unidades**, salvo autorización del afectado, y remite a la Ley 19.628.
- **Consecuencia:**
  - la morosidad por unidad la ven solo el administrador y el comité (Ley, art. 20 N°4);
  - nada de «muro de morosos»;
  - va como anti-objetivo, con su test.

### Mercado

| Competidor | Qué ofrece | Precio público | Fuente |
|---|---|---|---|
| **ComunidadFeliz** | Gastos comunes, conciliación bancaria, remuneraciones, facturación, votaciones en línea, conserjería y seguros. Declara más de 7.000 comunidades y 5.000 administraciones. **Visma tomó el control en dic-2025** (~US$ 70 M). | No: cotización | Web [V-3º]; LatamList y El Dínamo [V-3º] |
| **Edipro** (edipro.app) | Finanzas, app del residente, conserjería remota, control de acceso, «Plan Legal» e «Integración Fiscal SII» | **Sí:** Smart $12.990, Plus $26.990, Full $36.990 y Full Advanced $48.990 al mes + IVA, «desde», por comunidad. Conciliación bancaria +$19.990 y conciliación SII +$12.990. | edipro.app/planes [V-3º] |
| **Kastor** (kastorsoftware.cl) | Gastos comunes, «cumplimiento de Ley de Copropiedad», app con pago, reservas y votación en línea. Declara más de 3.000 comunidades. | No: demo | Web [V-3º] |
| Edifito | Software de edificios; declara más de 6.000 comunidades | No lo sé | Diario Estrategia [V-3º] |
| Unitify | Gratis / US$ 1 / US$ 3 por departamento al mes | Sí, en un comparador | comparasoftware [V-3º] |

**Tamaño del mercado:** ~43.370 comunidades en Chile, según una tesis de la UChile de 2024 [V-3º].

**Lectura:**
- El mercado está **ocupado y consolidándose**: Visma compró al líder.
- Los precios públicos rondan los **$13–50 mil al mes por comunidad**.
- La ficha decía que el software global no conoce la Ley 21.442; eso **no diferencia** frente a los locales.
- Lo que sí diferencia y nadie documenta junto:
  - el voto ponderado que excluye solo a los inhábiles;
  - la suspensión con guardas legales;
  - la rendición mensual generada desde la conciliación;
  - la privacidad de los morosos por diseño.

## Mapa de reutilización

| Pieza | Qué toma Comunidad | Qué no toma |
|---|---|---|
| **Cobra (01)** | Aging por unidad; secuencias de recordatorio con bitácora; portal sin cuenta con enlace firmado (aviso y estado); promesa de pago extendida a **convenio** del art. 6; marcas que detienen la secuencia (en juicio, convenio vigente) | El origen DTE/RCV (el gasto común no es DTE); el interés y el 1 % de la Ley 21.131 (aquí rige el tope del 50 % del corriente). El limitador del art. 37 de la Ley 19.496 se deja como prudencia, porque no sé si la relación con el condominio es de consumo [no lo sé; abogado]. |
| **Caja (04)** | Puerto `FuenteMovimientos` (cartola y luego Fintoc) **sobre la cuenta exclusiva** de cada condominio; motor de calce explicado (glosa con n° de depto, RUT o monto); `PagoDetectado` hacia el estado de la unidad; patrón de diferencias. La **conciliación mensual** es la que exige el DS 7, art. 24. | La bandeja de recibidas y el plazo de 8 días (fase 2: el condominio recibe facturas de proveedores); la proyección de 13 semanas (aquí manda el presupuesto anual del art. 22) |
| **P1 `clientes`** | Copropietario, arrendatario y ocupante como `Cliente` cifrado con `CifradoCast` y hashes de RUT y correo; `FuenteDeDatosDelCliente` para ARCOP | La cuenta corriente de fiado (la deuda vive por unidad, no por persona) |
| **P3 `caja`** | `Cobro` polimórfico: la unidad o el aviso implementan `Cobrable`; medio `transferencia`; anulación de cobro | `SesionCaja` (no hay efectivo en mesón) |
| **P5 `agenda`** | Reservas de quincho o sala: `Recurso`, `Bloqueo`, traslape con `lockForUpdate` | — |
| **P6 `documentos` e `Impresor`** | Aviso de cobro como tipo **no tributario** con número correlativo, PDF inmutable, sha256 y leyenda; actas y rendiciones con `Impresor` y `ArchivoEmitido` | — |
| **`comun`** | `TenantScope`, outbox, `com_transiciones`, rol `sistema` para vencimientos, idempotencia | — |
| **U2, M11 y U7** | Roles (administrador, comité, conserje); acceso delegado; portal del residente | — |
| **R7, firmas y probanza** | Citaciones y avisos (correo primero); firma electrónica de avisos y actas; sello de actas y consultas | — |

**Nuevo de verdad:**
- el prorrateo por derechos con recargo del fondo de reserva;
- el motor de asamblea y consulta con quórum ponderado y la condición de hábil;
- la máquina de suspensión;
- la rendición y el presupuesto;
- el libro de novedades con plazo de 20 días;
- el registro de copropietarios.

## Preguntas para César

1. **¿Qué es un tenant: el administrador o cada comunidad?**
   - (a) Una isla por administrador y **cada comunidad como sub-tenant** (`comunidad_id` en todo, con scope propio): una sola instalación por cliente pagador, pero exige un segundo nivel de aislamiento que el núcleo no tiene.
   - (b) Una isla por comunidad: aislamiento perfecto, pero inviable en costo con comunidades de $15–50 mil al mes.
   - (c) El modo `membresia` de U7, con la comunidad como tenant y el administrador como miembro de varias: reutiliza `TenantDesdeUsuario`, pero el administrador tiene que saltar entre tenants y los informes agregados se cruzan.
   - **Recomiendo (c).** Es lo único que ya existe en el núcleo, el aislamiento entre comunidades cae en `TenantScope` (que falla cerrado) y la cuenta exclusiva calza con «un tenant, una cuenta». El panel multi-comunidad se hace como vista de solo lectura.
2. **¿Cómo pagan los copropietarios en el MVP?**
   - (a) Transferencia a la cuenta exclusiva más conciliación de Caja por cartola: cero afiliación, pero sin botón de pago.
   - (b) Link de pago (Khipu, Fintoc o Webpay) **con el comercio de cada condominio** (Uso 2 / P12): mejor experiencia, pero hay que afiliar cada comunidad.
   - (c) Recaudar por Hefesto: **descartado**, porque viola el art. 33 y convierte a Hefesto en facilitador de pagos.
   - **Recomiendo (a) y luego (b).** Los competidores ofrecen pago en línea, pero (a) más la conciliación explicada cubre la obligación legal desde el día 1.
3. **¿Hasta dónde llegan las asambleas?**
   - (a) Solo **consulta por escrito digital**, con identidad por correo registrado (DS 7, art. 17), voto ponderado, acta y sello: barato y con base legal clara.
   - (b) Además una asamblea telemática con video propio (Jitsi) y verificación por imagen y voz: cumple el art. 16, pero es caro y riesgoso.
   - (c) Video externo (Zoom o Meet) más el panel de quórum y votación de Comunidad: un término medio.
   - **Recomiendo (a) más (c).** El video propio no diferencia y la verificación por imagen y voz la hace la mesa. Las materias que piden notario se dejan con un «requiere certificación notarial» y un PDF para el notario.
4. **¿Entran conserjería, visitas y encomiendas en el MVP?**
   - (a) No: primero lo financiero y legal (gasto común, cobro, rendición, asambleas, libro de novedades).
   - (b) Sí, porque los competidores lo traen, pero agrega PII de terceros (visitas), app del conserje y, eventualmente, cámaras.
   - **Recomiendo (a).** El dolor auditado es el financiero y el legal. Visitas y cámaras suben el riesgo de la Ley 21.719 sin vender más en el primer cliente.
5. **¿A qué precio y frente a quién?**
   - (a) Por comunidad, cerca de Edipro ($15–40 mil al mes).
   - (b) Por administrador, con tramos de comunidades.
   - (c) Por unidad.
   - **Recomiendo (b).** Calza con «se le vende al administrador», premia al que crece y no compite peso a peso con Edipro. Antes de construir hay que **validar con 2–3 administradores** si cambiarían a Visma o ComunidadFeliz por lo que diferencia a Comunidad.

## Enfoques de construcción

- **A. Módulo `comunidad` sobre las piezas comunes, con Cobra y Caja como dependencias (recomendado).**
  - Patrón `presets/modulos/` con el tenant por comunidad (pregunta 1).
  - Consume `clientes`, `documentos`, `caja` y `agenda`.
  - Usa los puertos de Cobra (secuencia, portal) y de Caja (`FuenteMovimientos`, calce).
  - Máquinas: `aviso`, `unidad-deuda`, `suspension`, `consulta`, `acta`.
- **B. Vertical aislada con todo propio:** sale antes, pero duplica Cobra y Caja y contradice la spec de piezas comunes.
- **C. Integrar o revender un competidor** (por ejemplo, Edipro, con API [no lo sé]) y aportar solo Caja: rápido, pero sin producto propio y dependiente de un rival.

## MVP vendible

**Entra:**
- Comunidades, unidades con derechos (porcentaje del reglamento) y registro de copropietarios, arrendatarios y ocupantes (cifrado).
- Cálculo mensual del gasto común: ordinarios, extraordinarios y recargo del fondo con **piso del 5 %** validado.
- Aviso de cobro en PDF con el contenido del art. 31, firmado y con sha256.
- Cobro con aging, recordatorios por correo, portal con enlace firmado, interés con tope configurable y validado, y convenio con las guardas del art. 6.
- Máquina de suspensión con todas las guardas del art. 36 y el DS 7, art. 27.
- Conciliación de la cuenta exclusiva por cartola (Caja).
- Rendición mensual al comité y presupuesto anual en PDF.
- Consulta por escrito con voto ponderado y solo hábiles; acta digital con plazo de 30 días y alerta.
- Libro de novedades con plazo de 20 días.
- Ficha del administrador con su certificado del registro y alerta a los 60 días.
- Reservas de espacios comunes (P5).

**Queda fuera:**
- Pago en línea (fase 2).
- Video propio.
- Conserjería, visitas, encomiendas y cámaras.
- Remuneraciones del personal (#10).
- Facturas recibidas del condominio.
- App nativa (PWA y portal bastan).
- R8.
- Integración con el Minvu.

**Riesgos legales y su mitigación:**
- **Roles (Ley 19.628 hoy, 21.719 desde oct-2027).** El condominio es el responsable, el administrador actúa por él y Hefesto es el encargado. Hace falta un contrato de encargo firmado por el administrador en nombre de la comunidad.
- **Morosos.** Solo el administrador y el comité ven el detalle por unidad. Los residentes ven agregados (DS 7, arts. 5–7). Hay un test de que un residente no ve la deuda ajena (IDOR).
- **Suspensión indebida.** Las guardas de electrodependencia y estado de catástrofe son obligatorias y la decisión final es del comité. Es un dato sensible de salud: va cifrado y con acceso mínimo.
- **Validez de la votación.** La plataforma no certifica: las materias que piden notario quedan marcadas. Los términos dicen que Hefesto provee la herramienta, no la asesoría legal.
- **Mérito ejecutivo del aviso.** Si un error de cálculo invalida un juicio, el cliente reclamará. Hacen falta vectores de prueba del prorrateo y revisión por abogado de la plantilla del aviso.
- **Arrendatarios y ocupantes.** Son titulares distintos del propietario. La exportación y la supresión van por persona, con P1 y ARCOP.

## Tamaño y dependencias

**Tamaño: L bajo (9–11 semanas)** para el MVP, no M. El motor de asamblea y consulta, la suspensión y la rendición son nuevos y tienen consecuencia jurídica.

**Bloqueantes:**
1. Patrón `presets/modulos/` y las piezas `comun`, `clientes`, `documentos`, `caja` y `agenda` (planes 1–5 y 7 de la spec de piezas comunes).
2. **Caja (04):** `FuenteMovimientos` y el motor de calce. Sin eso, no hay rendición con cuentas conciliadas.
3. **Cobra (01):** secuencias, portal y bitácora. Se pueden partir en paralelo si se acuerda la interfaz.
4. Modo `membresia` de U7 (pregunta 1) y M11 para el comité.
5. Firma electrónica del aviso y del acta (pieza de firmas) y el sello de probanza.
6. PU-4 Derechos para venderlo como plan o complemento.
7. **Fuera del código:** validación comercial con 2–3 administradores y revisión de un abogado de las plantillas (aviso, convenio, suspensión, acta).

**Orden sugerido:** después de Cobra y Caja, como dice la propuesta en §4. Comunidad es la primera vertical que demuestra que esas dos piezas sirven fuera de la pyme.
