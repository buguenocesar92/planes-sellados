# 01 · Hefesto Cobra: cuentas por cobrar y cobranza amable. Brief de brainstorming (1-dic-2026)

**Entidad:** Hefesto.
**Fuentes:** ficha §2.1 de `hefesto-sistemas-nuevos-propuesta-20261201.md`, specs R1, R2 y plataforma unificada, informe R7, `hefesto-scaffold` en `origin/develop` (a62d497a), y web oficial. Todo consultado el 1-dic-2026.
**Marcas:**
- **[V]**: verificado en fuente oficial.
- **[V-3º]**: verificado solo en fuente de terceros.
- **[no lo sé]**: no se pudo verificar.

## Lo que entiendo

Cobra es un módulo para la pyme que vende a crédito a otras empresas (factura a 30–90 días). Hoy esa pyme no persigue sus facturas impagas y se queda sin caja. Cobra hace cuatro cosas:
- Toma sus facturas emitidas y muestra la antigüedad de cada deuda (aging).
- Manda recordatorios amables por correo y WhatsApp, siempre dentro de la ley.
- Da al deudor un enlace firmado, sin cuenta, para ver su deuda, prometer una fecha de pago o pagar.
- Marca la factura como pagada cuando el pago entra.

Lo opera el propio acreedor: Hefesto nunca cobra por cuenta de terceros ni recibe fondos. Se vende como complemento de un plan con isla, Básico o superior (plataforma §6.1, regla 3: línea 468).

## Hallazgos que cambian el diseño

### Invalidan la ficha

- **«R2 lee las facturas emitidas» es falso.** R2 solo conoce lo que se emite desde Hefesto. Excluye explícitamente la recepción, el acuse de recibo y el RCV (spec R2, §2, «No-objetivos»).
  - El SII no tiene una API oficial pública del RCV: solo la aplicación web y la descarga en CSV [V: sii.cl/preguntas_frecuentes/factura_electronica/001_003_6971.htm].
  - Las vías de terceros (la clase RCV de LibreDTE, scrapers) exigen la clave tributaria del cliente. Eso choca con un anti-objetivo de R2: no custodiar credenciales del contribuyente.
  - La spec R2 anota `registry/sync-rcv` de OpenFactura [V en spec R2 §3]. Habría que probarlo en el carril D0.
- **R1 no cubre el «pagar ahora».** R1 es solo suscripción (Oneclick y Fintoc PAC):
  - El pago único con Webpay Plus es un no-objetivo (R1, línea 51).
  - El cobro de un tenant a sus propios clientes («Uso 2») exige que el tenant tenga su propio comercio. Su carril, P12, queda fuera del primer hito (R1, §7.3 y §9).
  - Fintoc sí tiene `POST /v1/payment_links` con webhook `payment_intent.succeeded`, aunque puede responder 403 hasta que Fintoc apruebe la cuenta [V: docs.fintoc.com/docs/payments/payment-links].
  - Webpay Plus no tiene webhook: el pago se confirma con `commit` o consultando `status` [V: transbankdevelopers.cl].
- **El riesgo en B2B no es «menor».** El art. noveno de la Ley 20.416 (Estatuto Pyme) permite a las micro y pequeñas empresas acogerse a los párrafos 1°, 3°, 4° y 5° del Título II de la Ley 19.496. Eso incluye el art. 37 [V: bcn.cl/leychile/navegar?idNorma=1010668]. Cobra no sabe de qué tamaño es el deudor, así que **las reglas del art. 37 se aplican a todos los deudores**.
- **Ley 21.719: vigencia el 15-oct-2027, no en dic-2026.** La postergó la Ley 21.855, publicada en el Diario Oficial el 23-nov-2026 [V: idNorma=1230520]. Hoy rige la Ley 19.628. Se diseña igual para la 21.719.

### Art. 37 de la Ley 19.496, texto vigente

El DFL 3/2021 más la Ley 21.320, que el refundido no incorpora, más la Ley 21.398, que solo tocó el encabezado [V: idNorma=1160403, 1158548, 1170464]:
- **Gastos de cobranza:**
  - Tope del 9% hasta 10 UF, 6% entre 10 y 50 UF, y 3% sobre 50 UF.
  - Solo después de 20 días de atraso.
  - Si no se hace una gestión útil gratuita dentro de los 15 días siguientes a cada vencimiento, el tope baja en 0,2 UF.
- **Primer aviso:** debe informar quién cobra, el contrato, el monto, los intereses, los gastos, las formas de pago, los derechos del deudor y los medios de contacto.
  - No puede amenazar con juicio ni con DICOM.
  - Debe decir que no es una ejecución de bienes.
- **Frecuencia:** máximo 2 gestiones escritas por semana (correo, SMS o mensajería), separadas por al menos 2 días, y 1 llamada o visita por semana.
- **Horario:** solo días hábiles, entre las 08:00 y las 20:00 (art. 59 del CPC).
- **Terceros:** nunca se informa la deuda a nadie más que al deudor.
- **Bitácora:** cada gestión se registra y se conserva al menos 2 años.
- **Corte:** la cobranza se detiene si hay juicio o concursal.
- **[no lo sé]:** si ya se dictó el reglamento del inciso final.

### Ley 19.983, vigente desde 2020 sin cambios posteriores [V: idNorma=233421]

- **Plazo de pago:** máximo 30 días corridos (Ley 21.131).
- **Mora automática:** genera interés corriente más una **comisión fija del 1%** por recuperación (arts. 2 bis y 2 ter). Es un diferenciador real: Cobra puede calcularla sola.
- **Reclamo:** 8 días corridos desde la recepción. Sin reclamo, la factura queda aceptada irrevocablemente.
- **Cesión:** se notifica por el registro del SII. **Una factura cedida ya no se le cobra al deudor por cuenta del cedente**, así que Cobra debe detener la secuencia.

### Estado SII y WhatsApp

- **Estado ante el SII:** el WS oficial `RegistroReclamoDTE` (SOAP) da aceptación, reclamo y si la factura es cedible (`consultarDocDteCedible`), pero exige certificado digital [V: manual v1.2 en sii.cl]. El SII anunció el 12-nov-2026 una API del Registro de Cesiones [V], pero no encontré su documentación técnica [no lo sé].
- **WhatsApp utility:**
  - El opt-in lo debe dar **el deudor**, no el acreedor.
  - Desde el 1-oct-2026 la plantilla utility se cobra aunque se envíe dentro de la ventana de 24 h [V: developers.facebook.com pricing].
  - Un recordatorio de pago califica como utility solo si no lleva promoción [V: template-categorization].
  - Tarifa para Chile: [no lo sé], la tabla de precios carga de forma dinámica.

### Mercado

- Xepelin ofrece «Gestión de Cobros» **gratis**, con link de pago y conexión al SII [V-3º: su propio blog].
- Chipax ofrece recordatorios por correo; Xepelin informa planes de 24–48 UF al año [V-3º: blog de Xepelin].
- Defontana tiene un plan gratis hasta 10 documentos al mes [V: su ayuda].
- Hay otros actores: Nubox, Buk (por cotización), Toku (masivo, cobra por resultado) y Khipu (links con 2 recordatorios).
- El argumento «las herramientas globales no conocen la factura chilena» no diferencia frente a estos competidores. Lo que sí diferencia:
  - el cumplimiento automático del art. 37 y de la Ley 21.131;
  - WhatsApp con consentimiento demostrable;
  - estar dentro de la misma isla que el POS, R2 y Caja, sin comisión sobre lo recaudado.

## Preguntas para César

1. **¿De dónde salen las facturas?**
   - (a) Solo las que emite R2 en la isla: cero fricción, pero solo sirve a quien ya factura con Hefesto.
   - (b) R2 más la importación del CSV del RCV que el cliente descarga del SII: sin credenciales y funciona hoy, pero es manual y semanal.
   - (c) Conector de un tercero (OpenFactura `sync-rcv`): automático, pero depende del carril D0 y de un contrato pagado.
   - (d) Clave tributaria o certificado del cliente: **descartar**, por custodia de credenciales y porque el SII rechaza las consultas automatizadas.
   - **Recomiendo (b)** en el MVP y (c) después de D0.
2. **¿Cómo paga el deudor en el MVP?**
   - (a) Datos de transferencia del acreedor en el portal y marca de pago manual (o por Caja, cuando exista).
   - (b) Link de Fintoc con la **cuenta propia del tenant** (Uso 2): requiere extender R1 con el pago único y el carril P12.
   - (c) Pasar el pago por Hefesto: **descartado**, porque convierte a Hefesto en facilitador de pagos (R1 §7.3).
   - **Recomiendo (a) en el MVP y (b) en la fase 2.** Así el MVP no queda bloqueado por la afiliación de cada cliente.
3. **¿A quién se le cobra?**
   - (a) Solo facturas 33/34 a empresas.
   - (b) También boletas o ventas a crédito a consumidores.
   - **Recomiendo (a).** Igual se aplican las reglas del art. 37 a todos, porque las mipe pueden acogerse (Ley 20.416). Así no hay dos regímenes de cobranza.
4. **¿Cómo se vende, frente a un Xepelin gratis?**
   - (a) Complemento de pago (0,3–1 UF al mes) sobre Básico.
   - (b) Incluido en Intermedio como gancho y complemento para Básico.
   - (c) Gratis en Central: rompe la regla «lo gratis no crea isla ni trata datos de terceros».
   - **Recomiendo (b).** Cobra sube el valor percibido del plan sin competir por precio con un gratuito.
5. **¿Qué hace Cobra con la cesión y el factoring?**
   - (a) Marca manual «cedida» (detiene la secuencia) y exportación CSV para el factoring.
   - (b) Consulta automática de `consultarDocDteCedible` y del registro de cesiones: necesita el certificado del cliente o la API nueva, sin documentación.
   - **Recomiendo (a)** hasta que exista documentación de la API de cesiones.

## Enfoques de construcción

- **A. Módulo `cobranza` en el núcleo (recomendado).**
  - Patrón `presets/modulos/*`, en la isla del cliente.
  - Consume los eventos de R2 (`DteEmitido`/`DteAceptado`) más un importador del CSV del RCV.
  - Usa R7 para WhatsApp y una pasarela opcional detrás de un puerto `EnlaceDePago`.
  - Reutiliza la máquina de estados, la bitácora y la tenencia (tenancy) como R1 y R2.
- **B. App multi-tenant en Central.** Es más rápido para un plan gratis, pero contradice §5.3 (Central no guarda datos de gestión de clientes) y obliga a hacer RLS sobre datos de deudores.
- **C. Extender R1.** R1 modela suscripciones propias, no cartera ajena; mezclarlos ensucia los dos dominios.

## MVP vendible

**Entra:**
- Cartera por cliente con antigüedad de la deuda (aging), desde R2 más el CSV del RCV.
- Vencimiento calculado como recepción + 30 días, o el pacto que se ingrese.
- Interés y 1% de la Ley 21.131 calculados y mostrados aparte.
- Estado «en plazo de reclamo» durante los primeros 8 días.
- Secuencias de recordatorio con un **limitador legal por deudor**: 2 mensajes escritos por semana separados por 2 días, solo días hábiles de 08:00 a 20:00, sin terceros.
- Plantillas que cumplen el art. 37.
- Bitácora de 2 años.
- Correo, más WhatsApp solo con consentimiento del deudor en R7.
- Portal del deudor con enlace firmado y vencimiento (mismo patrón que el enlace del receptor de R2): PDF del DTE, promesa de pago y datos de transferencia.
- Marca de pagado manual.
- Marcas «cedida», «en juicio» o «disputa», que detienen la secuencia.
- Panel Filament y vista del cliente en Inertia, con parada ante César.

**Queda fuera:**
- Links de pago (fase 2).
- Consulta automática al SII.
- Integración con factoring (solo exportación).
- Llamadas.
- Cobro de gastos de cobranza a consumidores.
- Scoring.
- Asistente R8.

**Riesgos legales y su mitigación:**
- **Lista de morosos.** Prohibido compartir deudas entre tenants o publicarlas (Ley 19.628, art. 17; Ley 19.496, art. 37). Va como anti-objetivo, con un test de aislamiento.
- **Roles en datos personales.** El acreedor es el responsable del tratamiento y Hefesto el encargado, con contrato de encargo.
- **Base de licitud.** Ejecución del contrato o interés legítimo, guardada por deudor (Ley 21.719, art. 13 c y d, desde oct-2027; hoy Ley 19.628).
- **Datos mínimos.** Solo RUT, razón social, contacto de cobranza y la factura, con `EncryptedSeguro` (`Hefesto\Shared\Casts\EncryptedSeguro`) y logs sin datos personales.
- **Tono.** Plantillas bloqueadas sin amenazas; el texto pasa por abogado.

## Tamaño y dependencias

**Tamaño: M** (4–6 semanas), no S–M. Los motivos son la ingesta (CSV del RCV), el limitador legal y el portal.

**Bloqueantes:**
1. El patrón `presets/modulos/` en `develop`: hoy **no está** (`git ls-tree origin/develop presets/` no lo lista). Bloquea a R1, a R2 y a Cobra.
2. Las piezas comunes de Clientes (RUT y PII cifrada) e importador. El worktree `hefesto-piezas-comunes` sigue en `develop`, sin avances. Existen `app/Models/Persona.php`, `app/Rules/RutValido.php` y `packages/hefesto-php/src/Chile/Rut.php`.
3. R7 integrado: hoy está aprobado en `feature/r7-whatsapp-spec`, **no en `develop`**.
4. R2 D1 (eventos), solo para el origen automático. El CSV permite partir sin él.
5. PU-4 Derechos, para venderlo como complemento (plataforma, línea 629).
6. Fase 2: R1 con pago único y P12 (credenciales por tenant).

**Reutilización:**
- Crate `hefesto-chile`: `dte.rs` (`check_totals`, línea 138), `iva.rs` y `rut.rs`.
- `hefesto-statemachine`.
- Roles de U2.
- Bitácora y `Notificador`, que se consolidan según C10.

Lo nuevo de verdad es el limitador legal, el aging con la Ley 21.131, el importador del RCV y el portal del deudor.
