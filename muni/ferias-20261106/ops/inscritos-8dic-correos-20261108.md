# Feria «8 de Diciembre 2026»: qué correos recibieron los inscritos (8-nov-2026)

Diagnóstico de solo lectura. No se cambiaron datos, código ni configuración y no se envió ningún correo.
Fuentes: `origin/main` de `venta-puestos` (c92691a) y de `ferias-api-graneros` (0608a0d, que es la imagen
que corre en producción). Datos leídos por REST de Firestore (`ferias-graneros`), por `tinker` de solo
lectura en `ferias-api-graneros-app-frankenphp` y desde los logs del contenedor. Consulta hecha a las 22:45 UTC.
El informe no incluye nombres, RUT ni correos.

Feria: `ferias/wtRy7JllD8EOFrES4tRX`, «8 de Diciembre 2026», fechas 2026-12-07 y 2026-12-08, `activa: true`.

## 1. Dónde queda la inscripción y qué correos se mandan

**Dónde queda.** El formulario (`venta-puestos/app/src/components/FormularioInscripcion.jsx:23`, `enviarInscripcion`)
hace `POST https://api-ferias.municipalidadgraneros.cl/api/v1/inscripciones/{feriaId}` contra la API Laravel.
La API escribe **solo en Firestore**: `ferias/{id}/inscripciones/{idAlAzar}`, y el contacto (RUT, correo,
teléfono) en `…/privado/contacto` (`InscripcionController.php:350`, `FirestoreRest.php:1637-1673`).
MariaDB guarda únicamente el registro de envíos (`voucher_envios`) y las plantillas. Las Cloud Functions
no participan en la inscripción ni mandan correos. El correo sale por la cola Redis con el mailer `graph`.

| Paso | Correo (clase) | Cuándo | ¿Menciona una fecha de pago? |
|---|---|---|---|
| Al inscribirse | `ConfirmarInscripcion` | `InscripcionController.php:375`; la inscripción nace `por_confirmar` (:290) | **No** |
| Al confirmar desde el correo | `InscripcionRecibida` + PDF «Comprobante de inscripción» | `ConfirmacionController.php:206,338` | Solo si la inscripción tiene `citaPago`. **Ninguna la tiene** |
| Cita de pago | `CitaDePagoAsignada` | solo cuando un funcionario la asigna en el panel (`GestionCitasPago`) | Sí (fecha, horario y lugar de `feria.citasPago`) |
| Puesto asignado | `PuestoAsignado` (voucher) | solo cuando un funcionario asigna el puesto | Lugar, horario y fecha límite de pago, si la feria los tiene |
| Recordatorio | `RecordatorioFeria` | programado en el panel | — |

**Texto exacto de `ConfirmarInscripcion`** (`app/Notifications/ConfirmarInscripcion.php:86-92`; no hay plantilla propia):

> Asunto: **Confirma tu inscripción — 8 de Diciembre 2026**
> Hola,
> Recibimos tu inscripción a la 8 de Diciembre 2026.
> Para que quede registrada tu inscripción, confirma con el botón de abajo.
> [Confirmar mi inscripción]
> El enlace vence en 48 horas. Si no fuiste tú, no hagas nada.
> Saludos, (nombre del sistema)

**Texto exacto de `InscripcionRecibida`** (`app/Notifications/InscripcionRecibida.php:61-95`, más `NotificacionConVoucher.php:347-356`):

> Asunto: **Inscripción recibida — 8 de Diciembre 2026**
> Hola,
> Recibimos tu inscripción a la 8 de Diciembre 2026. Tu número de inscripción es INS-██████.
> La feria: 7 al 8 de diciembre de 2026.
> Estado: pendiente de asignación. Te avisaremos por correo si se te asigna un puesto.
> *(la línea «Tu cita de pago: …» solo aparece si la inscripción tiene `citaPago`; no salió en ningún correo)*
> Adjuntamos tu comprobante de inscripción.
> Si no te aparece este correo, revisa la carpeta de correo no deseado.

**PDF adjunto** (`resources/views/ferias/pdf/voucher.blade.php`, tipo inscripción): «COMPROBANTE DE INSCRIPCIÓN»,
la feria y sus fechas, «INSCRIPCIÓN REALIZADA», el número, «Estado: pendiente de asignación», «Te avisaremos por
correo si se te asigna un puesto.», nombre, RUT tapado y giro, fecha y hora, **«Total a Pagar: No registrado»**
(:162; para una inscripción el monto siempre es null). El bloque «Cita de pago» (:176) no se imprime porque no hay
cita, y el bloque «Datos de Pago» (:200) es solo para el voucher de puesto. También van las **normas** de la feria;
la línea 1 resuelve a: *«La llegada al lugar será desde las 14:00 horas del día lunes 7 de diciembre hasta las
18:00 horas…»*. Esa es la **hora de llegada para instalarse el día de la feria, no una cita de pago**: la feria no
tiene `fechaLlegada` ni `llegadaDesde`/`llegadaHasta`, así que se usan `fechaInicio` y las horas por defecto de
`NormasComprobante.php:32-36,101-113`. La línea 7 de las normas dice «No habrá reembolso de dinero…».

**Página web al confirmar** (`resources/views/ferias/confirmada.blade.php`): «Tu inscripción quedó confirmada. Este es
tu número: … La municipalidad revisará tu inscripción y te avisará por correo cuando se te asigne un puesto.»
**Mensaje al enviar el formulario** (`InscripcionController.php:882`): «Te enviamos un correo para confirmar tu
inscripción. Revisa tu bandeja de entrada y el spam.»

**De dónde saldría una fecha de pago:** de `feria.citasPago` (fechas, cupo, horario y lugar) más `inscripcion.citaPago`
(`DatosVoucher.php:102,405-415`), o de `feria.pagoLugar`, `pagoHorario` y `pagoFechaLimite` (:444-452, solo en el voucher
de puesto), o de `feria.agendaPagos` más `bloquePagoId`/`fechaPagoProgramada` elegidos en el formulario
(`NormalizadorInscripcion.php:190-228`).

## 2. ¿La feria tiene fechas o citas de pago configuradas? No

Documento `ferias/wtRy7JllD8EOFrES4tRX` (creado 2026-11-04 19:32Z, modificado por última vez 2026-11-08 13:53Z):
`citasPago = null`, `agendaPagos = null`, `pagoLugar = null`, `pagoHorario = null`, `pagoFechaLimite = null`,
`reasignaSinPago = null`, `fechaLlegada = null` y `lugarEvento` sin campo (el espejo trae `ubicacion: «La Compañía, Graneros»`).
`descripcion`: «Fiesta Inmaculada Concepción 7 - 8 Diciembre». En MariaDB no hay plantillas de correo propias
(`PlantillaDeCorreoVersion` = 0 filas en todo el sistema) ni recordatorios para esta feria.

## 3. Envíos reales

| Correo | Encolados | Aceptados por el mailer (Graph) | Fallidos | Fuente |
|---|---|---|---|---|
| `ConfirmarInscripcion` (8 Dic) | 321 | **319** | **2** (dirección inválida, RFC 2822) | log `ferias.inscripcion` aceptada = 321; `worker.log` 327 DONE en total, 2 en `failed_jobs` |
| `InscripcionRecibida` + PDF (8 Dic) | 244 | **244** (`voucher_envios`: tipo inscripcion, origen confirmacion, estado enviado, de 10:09 a 19:42 hora de Chile) | 0 | `voucher_envios` |
| `CitaDePagoAsignada` | 0 | 0 | 0 | `worker.log` |
| `PuestoAsignado` (voucher) | 0 | 0 | 0 | `worker.log`, `voucher_envios` |
| `RecordatorioFeria` | 0 | 0 | 0 | `worker.log`, `recordatorio_envios` = 0 |

Para cuadrar los totales del worker: el «Formulario temporal» (`Bn1qSWPiSiHbYQ6pD5TQ`, sin feria) recibió 8 inscripciones
hoy, las 8 confirmadas. Por eso los totales son 327 = 319 + 8 y 252 = 244 + 8. Los 2 fallos son de la feria 8 Dic,
porque las 8 del formulario temporal se confirmaron y, para eso, recibieron el correo.
Hubo además 132 intentos de confirmación rechazados (enlace ya usado o doble clic), que no mandan correo.
`ConfirmarInscripcion` no queda en `voucher_envios`; por eso «Ver envíos» del panel solo muestra el comprobante.

**Ningún correo enviado dio una fecha para ir a pagar ni para asignar puesto.** Lo único con fecha fue:
(a) «La feria: 7 al 8 de diciembre de 2026» y (b) en el PDF, la hora de llegada para instalarse (lunes 7 de diciembre,
14:00 a 18:00). Ese PDF también dice «pendiente de asignación» y «Total a Pagar: No registrado».

## 4. Conteos (Firestore, 321 documentos)

- Estado: **pendiente 244** (confirmaron el correo y tienen número) y **por_confirmar 77** (no confirmaron).
  `citaPago` 0, `puestosAsignados` 0, `bloquePagoId` y `fechaPagoProgramada` 0, procedencia «Otra Comuna» 321.
- Horario (UTC): primera 13:08Z y última 22:16Z. Por hora: 13h 20, 14h 37, 15h 76, 16h 65, 17h 56, 18h 19, 19h 13,
  20h 15, 21h 13, 22h 7.
- RUT: **269 personas distintas**. **42 RUT aparecen más de una vez**, con 94 inscripciones en total (52 de exceso,
  con un máximo de 5 por RUT). Entre las `pendiente` hay 240 RUT distintos y **4 RUT repetidos** (8 inscripciones,
  máximo 2 cada uno). Combinaciones: 25 RUT con pendiente + por_confirmar, 7 solo por_confirmar repetido, 3 con dos
  pendientes y 7 con 3 a 5 inscripciones mezcladas. Que el RUT no sea único es una decisión de diseño
  (`InscripcionController.php:298-311`).
- Correos: 269 distintos y 44 repetidos.

## 5. ¿Sigue aceptando inscripciones? **Sí**

- Espejo `inscripciones_publicas/wtRy7JllD8EOFrES4tRX`: `abierta: true`, sin `abreEn`/`cierraEn` ni `maxInscripciones`.
  Feria `activa: true` y todavía no termina. Se cumplen todas las condiciones de `InscripcionController.php:183-267`.
- `GET https://api-ferias.municipalidadgraneros.cl/api/v1/ferias` (catálogo público) responde 200 con
  `8 de Diciembre 2026 → abierta: true, estado: "abierta"`. El preflight CORS del POST responde 204.
- `https://ferias.municipalidadgraneros.cl/inscripcion/wtRy7JllD8EOFrES4tRX` responde 200. El formulario lee el espejo
  (`abierta: true`) y se muestra. Cualquiera que tenga el enlace puede seguir inscribiéndose aunque www ya no lo muestre.
  La última inscripción fue a las 22:16Z, 30 minutos antes de la consulta.
- El **«Formulario temporal»** (`Bn1qSWPiSiHbYQ6pD5TQ`, sin feria) también está `abierta: true` y recibió 8 inscripciones hoy.
- Para cerrarlo (no se hizo): apagar «abierta» desde el panel en el espejo. La API rechaza con `abierta != true`
  o con la feria inactiva.

## Riesgos y observaciones

- Las 244 personas confirmadas tienen un comprobante con número y «pendiente de asignación». Es razonable que lo
  entiendan como una inscripción válida. Los 77 `por_confirmar` pueden seguir confirmando hasta 48 horas después de
  inscribirse (`confirmarAntesDe`), y cada confirmación manda otro comprobante.
- La purga de no confirmados (`PurgarSinConfirmar`) existe. No se revisó su programación.
- El `failed_jobs` de producción guarda en el texto de la excepción la dirección de correo inválida en claro, que es un
  dato personal (Ley 21.719: minimización). No se copió a este informe.
