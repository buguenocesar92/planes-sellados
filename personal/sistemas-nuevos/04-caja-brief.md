# 04 · Hefesto Caja: conciliación bancaria, facturas recibidas y flujo de caja. Brief de brainstorming (1-dic-2026)

**Entidad:** Hefesto.
**Fuentes:**
- Ficha §2.4 de `hefesto-sistemas-nuevos-propuesta-20261201.md`.
- Specs de R1 y R2, plataforma unificada, `01-cobra-brief.md`.
- `hefesto-scaffold`, revisado en el worktree `deps-hefesto-scaffold`.
- Web oficial (SII, CMF, BCN, docs.fintoc.com) y la web de cada competidor.

Todo se consultó el 1-dic-2026.
**Marcas:**
- **[V]**: verificado en fuente oficial.
- **[V-3º]**: verificado solo en fuente de terceros.
- **[no lo sé]**: no se pudo verificar.

**No se repite** lo que ya verificaron otros briefs:
- La Ley 21.719 rige desde el 15-oct-2027 (Ley 21.855).
- El SII no tiene API oficial del RCV, solo la descarga en CSV.
- Ley 19.983: 8 días para reclamar y 30 días para pagar.

## Lo que entiendo

Caja es el lado del dinero que **entra al banco y sale de él**. Cobra (#1) es el lado de lo que **se le debe** a la pyme. Caja hace tres cosas:
- Trae los movimientos de la cuenta corriente de la empresa y los calza contra ventas, facturas emitidas (Cobra) y facturas recibidas.
- Muestra una bandeja de facturas recibidas con la cuenta regresiva de 8 días para aceptarlas o reclamarlas.
- Proyecta la caja de las próximas semanas con lo que Cobra espera cobrar y lo que hay que pagar.

Se vende a pymes con más de unos 50 movimientos al mes. El contador externo entra a la isla de cada cliente con acceso delegado (M11 de la plataforma, línea 788), así que no se necesita un producto multiempresa aparte.

**Frontera con Cobra:**
- **Cobra es dueño de la cuenta por cobrar:** aging, gestiones del art. 37 y portal del deudor.
- **Caja es dueño del movimiento bancario y del motor de calce.** Cuando un abono calza con una factura de Cobra, Caja emite `PagoDetectado` y Cobra (que decide el estado) la marca pagada. Es el «marca por Caja, cuando exista» de la pregunta 2 de Cobra.
- **Caja lee de Cobra** solo las fechas esperadas de cobro, para proyectar. Nunca envía mensajes a deudores.
- **Facturas recibidas y cuentas por pagar:** son solo de Caja.

## Hallazgos que cambian el diseño

### Invalidan o corrigen la ficha

- **No existe una vía oficial para leer el banco de una empresa antes de mediados de 2028.**
  - La Ley 21.521 crea el Sistema de Finanzas Abiertas (SFA), con interfaces de acceso remoto y automatizado (art. 21) y consentimiento «libre, informado, expreso y específico» (art. 23) [V: bcn.cl, idNorma=1187323].
  - La NCG 569 (CMF, 1-jun-2026) modificó la NCG 514. El SFA entra en vigencia **36 meses después de la primera publicación de la NCG 514, en julio de 2027** (sección V.F) [V: cmfchile.cl/normativa/ncg_569_2026.pdf y comunicado w4-article-110881].
  - Desde esa fecha, los bancos tienen **12 meses** para disponer de las APIs de «historial de usos y transacciones» de **personas jurídicas** (sección V.D, letra c). Para personas naturales son 9 meses. Eso deja el acceso de empresas en **~julio de 2028**.
  - Para consultar el SFA, el tercero debe inscribirse en el Registro de PSBI de la CMF, que resuelve en hasta 6 meses (art. 19).
  - **Consecuencia:** el diseño necesita un puerto `FuenteMovimientos` con estos adaptadores:
    - **Hoy:** cartola (archivo) y Fintoc.
    - **2028:** SFA vía un PSBI.
  - Hefesto no debería inscribirse como PSBI: es un régimen regulado y caro para su tamaño.
- **Fintoc Movements funciona hoy, pero con credenciales bancarias del cliente y sin precio público.**
  - **Cómo funciona:**
    - El cliente conecta su banco en el widget (Link) y Fintoc lo actualiza según un calendario que **depende del plan**.
    - En empresas, actualiza entre ~07:00 y 21:00.
    - Admite un refresh a demanda con el webhook `account.refresh_intent.succeeded`.
    - Recupera hasta 45 días si el Link estuvo caído [V: docs.fintoc.com/docs/overview-data-aggregation].
  - **Precio:** no es público. Hay una prueba gratis de 2 semanas en Chile y para contratar hay que escribir a sales@fintoc.com [V, misma página].
  - **Bancos para empresa [V: docs.fintoc.com/docs/products-and-institutions-movements]:**
    - Chile: 24 meses de historia.
    - Santander: 24 meses. Office Banking con segundo factor no conecta sin una excepción que tarda 3–5 días hábiles.
    - Itaú: 12 meses.
    - BICE: 12 meses.
    - Scotiabank: 12 meses.
    - BCI: 6 meses en Empresarios y 3 en BCI 360.
    - Estado: 12 meses.
    - Security: 12 meses.
    - Si a la cuenta le falta alguno de los 5 permisos, Fintoc deja de actualizarla.
  - **Lo que no sé:**
    - si Fintoc guarda la clave bancaria (la doc no lo dice);
    - si la Ley 21.521 exige que el acceso por credenciales termine al entrar el SFA. El art. cuarto transitorio que encontré solo habla de **iniciación de pagos** y les da 12 meses para registrarse.
- **R1 y R2 no cubren nada de Caja:**
  - **R1:** su «conciliación diaria» (`ConciliarDia`, spec R1, líneas 44 y 347–354) cruza el **libro de cobros de la suscripción contra la pasarela** (Oneclick y Fintoc PAC). No ve cuentas bancarias.
  - **R2:** su conciliación (`ConciliarEmisor`, líneas 249–255) cruza **documentos emitidos contra el proveedor DTE**. La recepción de DTE, el acuse y el RCV son no-objetivos (línea 36).
  - Ambos aportan el **patrón**: una tabla de diferencias, ninguna corrección automática, el operador resuelve. Ninguno aporta datos para Caja.
- **El `reconcile` de `data-py` no basta.** Concilia dos tablas por **clave exacta y monto** (`data-py/src/hefesto_data/pipelines/reconcile.py`, 254 líneas). Un abono bancario no trae el folio. Hace falta calzar por monto, fecha, RUT o glosa, con tolerancia y sugerencias de 1 a N. Eso es nuevo.
- **Importar el CSV del RCV una vez por semana, como en Cobra, no sirve para el plazo de 8 días.** Con una descarga semanal, una factura puede llegar a la bandeja con el plazo casi vencido. Hay dos vías más rápidas:
  - **Correo de intercambio:**
    - Todo receptor electrónico tiene una casilla registrada en el SII donde los emisores **deben** enviarle el XML del DTE.
    - El mínimo exigido es correo MIME con el XML adjunto [V: sii.cl/factura_electronica/instructivo_emision.pdf; FAQ 001_003_1455].
    - Un reenvío automático de esa casilla a una dirección de la isla le da a Caja la factura el mismo día, firmada y sin pedir credenciales.
  - **Web service oficial de aceptación y reclamo:**
    - Es el WS `RegistroReclamoDTE` [V: sii.cl/factura_electronica/Webservice_Registro_Reclamo_DTE_V1.2.pdf].
    - Operaciones: `ingresarAceptacionReclamoDoc` (ACD, RCD, ERM, RFP, RFT), `listarEventosHistDoc`, `consultarDocDteCedible` y `consultarFechaRecepcionSii`.
    - **Exige autenticarse con el certificado digital** del representante legal o de un usuario autorizado de la empresa receptora. Un usuario «solo consulta» no puede registrar eventos.
    - Pasados 8 días corridos desde la recepción en el SII, el WS rechaza el evento (código 8).
    - **El plazo se cuenta desde la recepción en el SII, no desde el correo.** Sin certificado, Caja no conoce la fecha exacta. Debe contar de forma conservadora, desde la fecha de firma o de emisión del XML.
- **La clave tributaria queda descartada también por norma.** La Res. Ex. SII N°102 (14-ago-2025) prohíbe a los órganos del Estado guardar credenciales o automatizar el acceso con clave tributaria. No aplica a privados, pero marca el criterio del SII. La vía que el SII ofrece para que actúe un tercero es el **Mandatario Digital**, que hoy cubre renta y declaraciones juradas [V-3º: resumen del índice de resoluciones 2025 en sii.cl; no leí el PDF completo]. No sé si el Mandatario Digital alcanza a la aceptación o el reclamo de DTE [no lo sé].

### Mercado

| Competidor | Banco | Conciliación | Aceptar o reclamar ante el SII | Flujo proyectado | Precio público |
|---|---|---|---|---|---|
| Chipax (chipax.com/precios) | Clave bancaria del usuario; si no, cartola (≤ 5.000 filas) [V] | Desde el plan Emprende; «Piloto automático» +0,5 UF [V] | «Sincroniza con SII»; aceptar o reclamar: no lo sé | Plan Escala [V] | Gratis / 2 / 3 / 4 UF al mes + IVA, pago anual [V] |
| Nubox | **Vía Fintoc** [V] | Sugiere por RUT, monto y fecha; el usuario confirma [V] | Sube el **certificado del representante legal** [V-3º: su blog] | No lo sé | ~1,31 UF por 50 documentos; precios inconsistentes entre sus páginas [V] |
| Clay (clay.cl) | Robot que imita a una persona (scraping), cada 2 h, 10 bancos [V] | Automática, asistida o manual [V] | Factura con RUT y clave; aceptar: no lo sé | 12 meses en el plan Pyme [V] | Desde 3 UF; Pro desde 6 UF [V] |
| Buk Finanzas | Vía Fintoc, cada hora [V: blog de Buk] | «Guiada», 90% en un clic [V] | Aprobación interna; ante el SII: no lo sé | No lo sé | No publica |
| Skualo | 1 banco en Atlántico; ilimitados en Pacífico [V] | No aparece en su web | No aparece | No aparece | 3 / 5 / 8 UF al mes + IVA [V] |
| Xepelin | Facturas emitidas y recibidas sí; conciliación «próximamente» [V] | — | No lo sé | — | No lo sé |
| Defontana | Contra la cartola, dentro del ERP [V: su ayuda] | Sí | No lo sé | No lo sé | No lo sé |

**Otros agregadores bancarios:**
- Khipu Open Data: últimos movimientos y cartolas por banco [V: docs.khipu.com/portal/en/opendata].
- Prometeo [V: sitio, sin lista de bancos de Chile].
- Floid: endpoint de transacciones sin confirmar.
- Belvo: sin Chile [V-3º].
- Banco Security tiene una API directa (Security HUB) [V].

**Lectura del mercado:**
- La conciliación con Fintoc ya es un producto común (Nubox y Buk) y cuesta 2–3 UF.
- **«Xero no conoce el SII» no es diferenciador en Chile.** Lo que sí diferencia, y nadie documenta junto:
  - la bandeja de recibidas con el **plazo de 8 días contado de forma conservadora** y alertas redundantes;
  - el calce que **explica** cada sugerencia;
  - estar en la misma isla que el POS, R2 y Cobra, de modo que un abono cierra la deuda en Cobra sin exportar nada.

## Preguntas para César

1. **¿De dónde salen los movimientos bancarios en el MVP?**
   - (a) Solo la cartola que el cliente sube (Excel o CSV por banco): sin credenciales ni costo, pero manual.
   - (b) Fintoc con **una cuenta Fintoc de Hefesto** y un Link por cliente: automático. Hefesto es encargado del dato y Fintoc subencargado. El costo no es público y hay que cotizar.
   - (c) Fintoc con **una cuenta por cliente** (como el Uso 2 de R1): cada cliente firma con Fintoc y la operación se complica.
   - **Recomiendo (a) en el MVP, pedir la cotización a Fintoc ya y pasar a (b) en la fase 2** si el costo por Link cabe en el complemento. (c) solo si Fintoc no acepta el modelo de agregador.
2. **¿Cómo llegan las facturas recibidas a tiempo para los 8 días?**
   - (a) CSV del RCV importado a mano: completo, pero lento.
   - (b) Reenvío automático del correo de intercambio a una dirección de la isla: llega el mismo día, firmado y sin credenciales. Cuesta configurarlo una vez y depende de que el emisor cumpla con enviarlo.
   - (c) Conector del proveedor DTE (`registry/sync-rcv` de OpenFactura): depende del carril D0 de R2.
   - **Recomiendo (b) más (a) como control de completitud semanal.** El RCV detecta lo que no llegó por correo. (c) después de D0.
3. **¿Aceptar o reclamar desde Caja, o solo avisar?**
   - (a) Caja avisa: cuenta regresiva, alertas por correo y WhatsApp a dos personas, y un enlace directo al registro del SII. El cliente actúa en el SII.
   - (b) Caja registra el evento por el WS con el **certificado digital del cliente** guardado en la isla: es la única vía oficial, pero obliga a custodiar una firma electrónica.
   - **Recomiendo (a) en el MVP.** Con (b), Hefesto guarda la firma electrónica de la empresa y responde por reclamos que no salieron. (b) solo con abogado, KMS o HSM por isla, y si el SII permite un usuario autorizado solo para aceptar o reclamar [no lo sé].
4. **¿Hasta dónde llega Caja?**
   - (a) Conciliación, recibidas y proyección, más una exportación para el contador.
   - (b) También la clasificación contable (plan de cuentas, centros de costo) y la propuesta de asientos.
   - **Recomiendo (a).** (b) compite con Chipax o Defontana en su terreno y arrastra la contabilidad, que nadie ha pedido.
5. **¿Cómo se vende?**
   - (a) Complemento de ~1–1,5 UF sobre Básico, con Fintoc cobrado aparte al costo.
   - (b) Paquete «Cobra + Caja» sobre Intermedio.
   - (c) Precio por número de cuentas bancarias, como Skualo.
   - **Recomiendo (b) con (a) como alternativa.** Por sí sola, Caja compite contra Chipax a 2 UF. Junto a Cobra cierra el circuito, y eso no lo ofrece nadie en la misma isla.

## Enfoques de construcción

- **A. Módulo `caja` en el núcleo (recomendado).**
  - Usa el patrón `presets/modulos/*` dentro de la isla.
  - Tiene dos puertos:
    - `FuenteMovimientos` (cartola, Fintoc y, más adelante, SFA);
    - `FuenteRecibidas` (buzón de intercambio, CSV del RCV y, más adelante, el proveedor DTE).
  - El motor de calce hace reglas y puntaje en PHP para el caso diario, y usa `data-py` (Polars) solo para cargas masivas e históricas.
  - Toma el patrón de diferencias de R1 y R2: tabla de pendientes, sin corrección automática.
- **B. Desplegar Actual Budget por cliente** (`mvp/hefesto-finanzas-actual-budget`): no conoce el SII, no tiene usuarios por empresa (su README lo dice) y su sincronización bancaria está apagada. Sirve como referencia del modelo de cuentas, no como base.
- **C. Todo en `data-py`:** rápido para el cruce, pero deja fuera la bandeja, las alertas, el estado y la UI. Se mezcla un motor sin red con una ingesta que sí la necesita.

## MVP vendible

**Entra:**
- Importador de cartolas de 3–4 bancos, empezando por los de los primeros clientes, con detección de duplicados por hash de línea.
- Calce con sugerencias explicadas («monto igual, RUT en la glosa, 2 días después del vencimiento»), confirmación de 1 a N y reglas guardadas por el usuario.
- Cuando el calce es con una factura de Cobra, se emite `PagoDetectado`.
- Bandeja de recibidas desde el buzón de intercambio y el CSV del RCV. El XML se valida con `hefesto-chile`.
- Cuenta regresiva conservadora de 8 días con alertas a dos destinatarios (R7 si hay consentimiento, si no correo) y enlace al registro del SII.
- Vencimiento a pagar a 30 días o según lo pactado.
- Proyección de 13 semanas: saldo, más lo esperado de Cobra, menos las recibidas por pagar. Escenarios simples.
- Panel Filament y vista Inertia, con parada ante César.
- Acceso del contador por M11.

**Queda fuera:**
- Fintoc (fase 2).
- WS del SII con certificado.
- SFA (2028).
- Contabilidad y asientos.
- Pagos a proveedores (iniciación de pagos).
- Multimoneda.
- R8 («¿por qué bajó la caja?»): fase 3, con anonimizador.

**Riesgos legales y su mitigación:**
- **Plazo de 8 días.** El cliente pierde el derecho a reclamar si la alerta falla.
  - Contrato y UI dicen que Caja **avisa** y que la acción y la decisión son del cliente.
  - Hay doble canal de alerta.
  - Una alerta de «sin ingesta en 24 h» cubre el caso de un buzón cortado.
  - Se usa siempre el cálculo conservador.
- **Secreto bancario y credenciales.**
  - Hefesto nunca ve claves bancarias: van solo en el widget de Fintoc.
  - El `link_token` se guarda con `EncryptedSeguro` y no sale en logs.
  - El consentimiento queda escrito y es revocable, para cumplir el art. 23 de la Ley 21.521 antes de que sea exigible.
  - Me falta confirmar si el art. 154 de la LGB tiene alguna arista cuando el propio titular comparte su dato [no lo sé; abogado].
- **Datos personales.**
  - Las glosas bancarias traen nombres y RUT de personas naturales (honorarios, sueldos).
  - Hefesto es encargado y el cliente responsable. Rige la Ley 19.628 y la 21.719 desde el 15-oct-2027.
  - Minimización: no se guarda la glosa completa más tiempo del necesario para calzar.
  - Nada sale a R8 sin pseudonimizar.
  - Va en el registro de tratamiento y en la exportación y supresión.
- **Fintoc como subencargado.** Hace falta un contrato que lo permita y que fije dónde se procesan los datos [no lo sé; revisar sus términos].

## Tamaño y dependencias

**Tamaño: M alto, 6–8 semanas** para el MVP sin Fintoc. Fintoc y la producción del agregador suman 2–3 semanas. Lo caro es la diversidad de formatos de cartola, el motor de calce y el buzón de intercambio (parseo y validación de XML, rebotes).

**Bloqueantes:**
1. El patrón `presets/modulos/`, igual que Cobra, R1 y R2.
2. Las piezas comunes: Clientes con RUT y PII cifrada, importador, y «pagos y caja» de la orden de expansión §1.0.
3. **Cobra**, con el contrato de `PagoDetectado` y la fecha esperada de cobro. Sin Cobra, Caja concilia solo contra ventas y R2.
4. R7 en `develop` para las alertas por WhatsApp. El correo basta para partir.
5. M11 y PU-4 (Derechos), para el acceso del contador y la venta como complemento.
6. **Fase 2:** contrato y precio de Fintoc. Para la recepción automática, R2 D0 (OpenFactura `sync-rcv`).

**Reutilización:**
- `data-py`: `reconcile.py` para el control de totales y `io.py` y el sobre JSON para la carga masiva.
- `hefesto-chile`: RUT, DTE e IVA.
- `hefesto-statemachine` para el estado de la recibida (`recibida → en_plazo → aceptada | reclamada | vencida_aceptada`).
- Patrón de diferencias de R1 (`pag_diferencias`, línea 213) y R2 (§ conciliación).
- `EncryptedSeguro`, la bitácora y U2/M11.

**Lo nuevo de verdad:**
- el motor de calce aproximado con explicación;
- los parsers de cartola;
- el buzón de intercambio DTE;
- la cuenta regresiva conservadora;
- la proyección de 13 semanas.
