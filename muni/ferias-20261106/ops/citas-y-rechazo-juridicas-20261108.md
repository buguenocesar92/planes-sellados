# Citas de pago configuradas y rechazo de personas jurídicas: 8 de Diciembre 2026 (2026-11-08/09)

Lo autorizó César con las definiciones de Rentas (Daniel Torrealba). Feria `ferias/wtRy7JllD8EOFrES4tRX`, proyecto
`ferias-graneros`. La imagen en producción es `fb8114b8` (= `origin/main` de `ferias-api-graneros`). El panel leído es
`origin/main` de `venta-puestos` (`ca4bcd8`). El informe no trae nombres, RUT ni correos.

## Tarea 1: citas de pago (HECHA, solo configuración)

**Camino:** el mismo del panel. `EditorCitasPago.jsx:174` arma `{fechas:[{fecha,cupo}], horario, lugar, version}`,
llama a `POST /api/v1/ferias/{id}/citas-pago` y de ahí pasa a `CitasPagoController::guardar` y a
`GestionCitasPago::guardar`. Lo ejecuté con `php artisan tinker` dentro de `ferias-api-graneros-app-frankenphp`
(Docker rootless de `app-ferias`):
- Operador: `DirectorioUsuarios::buscar('hRVZ…')` (la cuenta de César, `devs`), igual que `AutorizarFormularios`.
  Resultado: `PermisoFormularios::permite = true`.
- Se aplicaron la validación (`CitasPago::validarEntrada`), la versión optimista (`version: 0`, porque no había config),
  el cerrojo `contadores/citasPago` y la traza.

**Lo que se guardó:**
- Fechas 2026-11-23, 24, 25, 26 y 27, con cupo 200 cada una (1.000 en total).
- Horario: «Lunes a jueves de 8:30 a 17:00 y viernes de 8:30 a 13:00».
- Lugar: «Municipalidad de Graneros, Guillermo Berrios #50, Graneros». La dirección sale del pie de
  https://www.municipalidadgraneros.cl/ en vivo (`ContactoDelSitio::dato('direccion')`, `web-graneros/resources/views/nuevo/pie.blade.php`)
  y coincide con «Guillermo Berrios N°50 Municipalidad de Graneros» de las fichas de DIDECO (`sitio/dideco.blade.php:490`).

**Evidencia:**
- Respuesta del servicio: `status=200`, `citasPago.version=1`.
- Firestore: `citasPago` tiene las 5 fechas con cupo 200, el horario y el lugar indicados, `version=1`,
  `actualizadoPor=hRVZ…` y `actualizadoEn=2026-11-09T01:06:10.309Z`. El cerrojo `contadores/citasPago` se creó
  (`version=1`).
- `activity_log` id 22: `citas_pago_guardar` con `{fechas: 5, version: 1}`.
- **No se asignó nada:** ninguna de las 322 inscripciones tiene `citaPago` (0 antes y 0 después). No se llamó a
  `asignar`, no se encoló ningún `CitaDePagoAsignada` y no hay filas `CitaPago` en `voucher_envios`.
- Estados sin cambios: 250 `pendiente` y 72 `por_confirmar`.

**Respaldo previo:** `respaldo-citas-20261108/feria-wtRy7JllD8EOFrES4tRX-antes.json` (`updateTime`
2026-11-08T13:53:52.316665Z, sin `citasPago`) y `cerrojo-citasPago-antes.json` (`null`: no existía). Para volver
atrás, guarda la configuración desde el panel o con `guardar` usando `version: 1`. No se puede quitar una fecha que ya
tenga citas.

## Tarea 2: rechazo de personas jurídicas (DETENIDA, no se rechazó ninguna)

**Recuento actual (RUT con cuerpo ≥ 50.000.000):** hay **6 inscripciones de 5 RUT distintos: 5 `pendiente` y
1 `por_confirmar`**. A las 23:00Z eran 4 y 2: una de las `por_confirmar` se confirmó después.

| Documento | Número | Estado |
|---|---|---|
| `1dGJf0dtYxAAwYBm3cnk` | INS-TH787S | pendiente |
| `NioW3DnPSmyuQZeFMFaT` | INS-YP2GWQ | pendiente |
| `e7sFotyGlhfkji6iVK1k` | INS-RRLW2B | pendiente |
| `gGtUeTn3iqRFC8N9LYDn` | INS-CMG8M9 | pendiente |
| `w1fRbhqUESczGSgrcnGQ` | INS-K3E8Z6 | pendiente |
| `qQs5VLG150KTkClrzuDl` | — | por_confirmar |

**Qué hace el botón «Rechazar» del panel** (`venta-puestos/app/src/components/Inscritos.jsx:399-419`):
1. `updateDoc` directo en Firestore desde el navegador: `{estado: "rechazado", notas: <motivo>}`.
2. `registrar("inscripcion_rechazada", "Inscripción rechazada", {feriaId, inscripcionId})` en `historial`. El motivo
   queda solo en la inscripción.
3. **No envía ningún correo.** No llama a la API, y no hay Cloud Function con trigger sobre inscripciones
   (`app/functions/src` no tiene `onDocumentUpdated`/`onDocumentWritten`). En la API tampoco existe una notificación
   de rechazo: `app/Notifications` solo tiene `ConfirmarInscripcion`, `InscripcionRecibida`, `CitaDePagoAsignada`,
   `PuestoAsignado` y `RecordatorioFeria`. `ReenvioDeCorreo.php:63-67` lo dice expresamente: «rechazado» no genera
   comprobante.
4. **`por_confirmar` no se puede rechazar:** `accionesInscripcion("por_confirmar")` devuelve `[]`
   (`app/src/lib/inscritos.js:70-75`), y el panel muestra «Esperando que la persona confirme su correo».

La instrucción decía que, si el rechazo del panel no envía correo o no permite rechazar las `por_confirmar`, me
detuviera ahí y lo reportara sin inventar un correo. Pasan las dos cosas. Como el correo oficial de rechazo no existe
para ninguna de las 6, **no rechacé ninguna** y no escribí historial. Rechazar sin aviso dejaría a esas personas
creyendo que siguen inscritas.

**Opciones para decidir (no ejecutadas):**
- a) Rechazar las 5 `pendiente` con el flujo del panel tal como está (`estado` + `notas` con el motivo exacto +
  `historial`). No llega ningún aviso, así que Rentas tendría que avisar por fuera.
- b) Implementar un correo de rechazo oficial: una notificación `InscripcionRechazada` en la API con un endpoint de panel
  que cambie el estado y registre el envío en `voucher_envios`. Es un cambio de código y pasa por el flujo único.
- c) La `por_confirmar` (`qQs5…`) puede confirmarse todavía. Si se confirma, queda `pendiente` y entra al punto anterior.
  Si no, la purga la limpia sola.

## Riesgo abierto

Las citas ya están configuradas. Si alguien pulsa **«Asignar citas»** antes de resolver el punto 2, las 5 jurídicas
`pendiente` reciben una cita y el correo `CitaDePagoAsignada`, y ocupan cupo. Lo mismo pasa con los RUT con dos
confirmadas (sección A del informe de duplicados). Hay cupo de sobra (1.000 para 250 elegibles), pero el correo a esas
personas igual saldría.

No se tocó nada más: ni otras inscripciones, ni `abierta` del formulario, ni código.
