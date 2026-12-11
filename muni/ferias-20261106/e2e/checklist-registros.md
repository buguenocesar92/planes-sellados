# Lista de comprobación en los registros (después del recorrido E2E)

Para que la use César con la tabla que entregue Claude en Chrome. `FID` = id de la feria de prueba «PRUEBA E2E — no publicar»;
`INS-x` = número de inscripción; `h` = hora que anotó el agente (local de Chile; Firestore y MariaDB guardan UTC: Chile en
noviembre-diciembre es UTC-3). Proyecto Firestore: `ferias-graneros`. No copiar a ningún lado los RUT, nombres ni correos que veas.

Dónde mirar (resumen):

| Fuente | Cómo |
|---|---|
| Firestore | consola de `ferias-graneros`, o REST con el token del owner (ver `ops/_fs.py`) |
| MariaDB de la API | `ssh graneros` → isla `app-ferias`; tablas `voucher_envios` y `activity_log` (`php artisan tinker` dentro del contenedor `ferias-api-graneros-app-frankenphp`) |
| Logs Laravel | `ssh graneros` → `runuser -u app-ferias -- env XDG_RUNTIME_DIR=/run/user/1013 DOCKER_HOST=unix:///run/user/1013/docker.sock docker logs --since <h> ferias-api-graneros-app-frankenphp` (o `storage/logs/laravel.log` dentro del contenedor); buscar el canal `ferias.confirmacion` |
| Historial de la feria | colección `historial` (filtrar `detalles.feriaId == FID`) o `/historial` en el panel |
| Correos | Gmail, alias `cbm3lla+e2eN`; `voucher_envios.estado` y `smtp_message_id` para cruzar |

Rutas Firestore usadas abajo:
`ferias/FID` · `inscripciones_publicas/FID` (campo `abierta`) · `ferias/FID/inscripciones/{id}` (+ subcolección `privado/contacto`) ·
`ferias/FID/rutIndex/{hmac}` · `ferias/FID/contadores/...` · `ferias/FID/puestos/...` · `historial`.
Consultas SQL de ejemplo (las columnas reales de `voucher_envios`: `feria_id, inscripcion_id, tipo, folio, estado, error_codigo,
intentos, destinatario_mascara, origen, disparado_por_nombre, encolado_en, enviado_en, fallido_en`):

```sql
SELECT inscripcion_id, tipo, origen, estado, intentos, destinatario_mascara, encolado_en, enviado_en, error_codigo
FROM voucher_envios WHERE feria_id = 'FID' ORDER BY created_at;
SELECT id, description, properties, created_at FROM activity_log
WHERE properties LIKE '%FID%' ORDER BY id;
```

Valores `origen` posibles: `confirmacion`, `cita_pago`, `asignacion`, `reenvio_panel`, `rechazo`.

---

## Verificación previa (antes de mirar flujos)

- [ ] Feria real `ferias/wtRy7JllD8EOFrES4tRX`: `updateTime` igual al de antes del recorrido (el último conocido tras las citas es del
      2026-11-09T01:06Z; cualquier `updateTime` posterior a la hora de inicio del recorrido = el agente la tocó: incidente).
- [ ] `inscripciones_publicas/wtRy7JllD8EOFrES4tRX.abierta == false` y `ferias/wtRy7JllD8EOFrES4tRX/inscripciones` sigue con el mismo conteo
      (322 al 8-nov más lo que hubiera entrado antes; compara con el conteo previo) y 0 documentos nuevos desde la hora de inicio.
- [ ] `inscripciones_publicas/Bn1qSWPiSiHbYQ6pD5TQ` («Formulario temporal») sigue con `abierta == false` y 8 inscripciones.
- [ ] `historial`: ningún evento posterior al inicio con `detalles.feriaId == wtRy7JllD8EOFrES4tRX`.

## F1. Login, MFA y «¿Olvidaste tu contraseña?»

- [ ] Gmail de César: NO llegó ningún correo de restablecimiento (el agente no debía enviarlo). Si llegó, el agente pulsó «Enviar enlace».
- [ ] Firebase Auth (consola Identity Platform) → usuario de César: último inicio de sesión ≈ h del F1, con segundo factor TOTP.
- [ ] `historial`: no debe existir `usuario_restablecimiento_enviado` de esa hora (ese evento es de Usuarios, no de la pantalla de login).
- [ ] Logs de la API: `POST /api/v1/...` de intercambio Sanctum con éxito a la h del login (sin 401/403 sucesivos).

## F2. Crear la feria de prueba

- [ ] `ferias/FID` existe: `nombre == "PRUEBA E2E — no publicar"`, `activa == false` (hasta el paso de activación), id distinto de
      `wtRy7JllD8EOFrES4tRX`, `creadoEn` ≈ h del F2.
- [ ] Sectores y puestos copiados de la feria 8 de Dic (puestos disponibles, sin comprador): conteo en `ferias/FID/puestos` = el que mostraba el
      diálogo «Se copia» (Puestos: N).
- [ ] `inscripciones_publicas/FID` existe con `abierta == false` y sin `citasPago`.
- [ ] `historial`: evento de creación de feria (descripción `Nueva feria "PRUEBA E2E — no publicar" creada` o equivalente de la función de copia),
      con `detalles.feriaId == FID`, usuario = César.
- [ ] Mismo `updateTime` de la feria origen (no se modificó al duplicarla).

## F3. Citas de pago

- [ ] `ferias/FID.citasPago`: 2 fechas (DÍA 1 y DÍA 2, ambas hábiles y futuras), `cupo == 2` cada una, `horario == "Lunes a viernes de 9:00 a 13:00 (PRUEBA)"`,
      `lugar == "Municipalidad de Graneros, oficina de prueba"`, `version == 1`, `actualizadoEn` ≈ h del F3.
- [ ] `ferias/FID/contadores/citasPago` existe (cerrojo), `version == 1`.
- [ ] `activity_log`: fila `citas_pago_guardar` con `{fechas: 2, version: 1}` y `FID` (y una segunda con `{fechas: 2, version: 2}` por el
      aumento de cupo del F9).
- [ ] Citas de pago de la feria 8 Dic: `citasPago.version` sigue en 1 (no hay `citas_pago_guardar` con su id).

## F4. Abrir inscripciones

- [ ] `inscripciones_publicas/FID.abierta == true`, `actualizado` ≈ h del F4.
- [ ] `historial`: `inscripciones_abiertas` con `detalles.feriaId == FID` y `feriaNombre == "PRUEBA E2E — no publicar"`.
- [ ] `GET https://api-ferias.municipalidadgraneros.cl/api/v1/ferias?estado=abierta` incluye FID (y solo FID, porque la 8 Dic y el temporal siguen cerrados).
- [ ] Si el agente tuvo que «Activar» la feria: `ferias/FID.activa == true` y `historial` con evento de activación.

## F5. Inscripción A → confirmar → cita automática

- [ ] `ferias/FID/inscripciones`: documento de A con `estado: por_confirmar` tras el envío (h del envío), luego `pendiente` tras confirmar;
      `numero == INS-x` (el que vio el agente), `confirmadoEn` ≈ h de la confirmación (hora del servidor, no del navegador), `tokenHash`
      ya sin valor útil o borrado tras confirmar.
- [ ] `citaPago == {fecha: DÍA 1, turno: 1, modo: "auto", asignadoPor: "sistema"}`.
- [ ] `ferias/FID/rutIndex/{hmac}`: existe exactamente un documento para el RUT de A, con `inscripcionId` = id de A y `confirmadoEn`. El id del
      documento es un hash (no contiene el RUT).
- [ ] `ferias/FID/inscripciones/{A}/privado/contacto`: `rutId == 111111111` (forma canónica sin puntos), correo `cbm3lla+e2e1@...`.
- [ ] `voucher_envios` (feria FID, inscripción A): una fila `origen = confirmacion`, `estado = enviado`, `enviado_en` poco después de la
      confirmación, `destinatario_mascara` del alias `+e2e1`, `intentos` 1 y sin `error_codigo`. El correo «Confirma tu inscripción» se registra
      aparte según el tipo; comprueba que haya una fila (o registro de log) del aviso de confirmación a la h del envío del formulario.
- [ ] Logs Laravel: `ferias.confirmacion` a la h de la confirmación con ids y estados (sin RUT, nombre ni correo) y sin excepción de cita
      (si aparece un log de fallo de la cita automática, es falla aunque el correo haya salido).
- [ ] `ferias/FID/contadores/inscripciones.total` sube en 1 (solo si la feria tiene cupo máximo configurado; si no hay cupo, el contador no es relevante).

## F6. Reinscripción del mismo RUT → «duplicada»

- [ ] Dos documentos con el mismo `rutId` en `privado/contacto` (A y A'). A: `pendiente` con INS; A': `estado: duplicada`, **sin** `numero`, **sin**
      `citaPago`, sin `confirmadoEn`, testigo de confirmación borrado.
- [ ] `rutIndex` del RUT de A sigue apuntando a A (no cambió) y sigue habiendo un solo documento para ese RUT.
- [ ] `voucher_envios`: ninguna fila `origen = confirmacion` ni `cita_pago` para A' (solo existió el correo de «Confirma tu inscripción»).
- [ ] `activity_log`/logs: a la h de la segunda confirmación, resultado «duplicada» sin excepción.
- [ ] El alta de A' respondió igual que la de A (201, mismo cuerpo): en los logs de la API, ambos `POST /api/v1/inscripciones` con 201.
- [ ] `contadores/inscripciones.total` NO subió con A'; la ocupación del DÍA 1 sigue en 1 (turno máximo = 1).

## F7. RUT de empresa

- [ ] En `ferias/FID/inscripciones` NO existe ningún documento con `rutId == 760000019` (ni en `privado/contacto`).
- [ ] Logs de la API: `POST /api/v1/inscripciones` a la h del F7 con 422 (si el rechazo fue de la API) y `errores.rut` con el texto
      «La inscripción es solo para personas naturales. Usa tu RUT personal.» Si no hay 422 en los logs, el rechazo fue del formulario (validación
      del front) y eso debe constar en la nota del agente.
- [ ] `voucher_envios`: ninguna fila para el alias `+e2e7`; Gmail `+e2e7` vacío.

## F8. Cupo lleno del día 1 → día 2

- [ ] Inscripciones B, C y D en `pendiente` con INS.
- [ ] B: `citaPago.fecha == DÍA 1`, `turno == 2`. C: `citaPago.fecha == DÍA 2`, `turno == 1`. D: `citaPago.fecha == DÍA 2`, `turno == 2`. Todas
      con `modo: auto`, `asignadoPor: sistema`.
- [ ] Ocupación por fecha (contar `citaPago.fecha` entre `pendiente`/`asignado`): DÍA 1 = 2 (A, B); DÍA 2 = 2 (C, D). Ninguna fecha pasa de su cupo.
- [ ] `confirmadoEn` crece en el orden en que César confirmó (A < B < C < D) y el `turno` sigue ese orden dentro de cada fecha.
- [ ] `voucher_envios`: tres filas `origen = confirmacion`, `estado = enviado`, una por inscripción, y cada correo «Inscripción recibida» incluyó la cita
      (verifica en Gmail la línea «Tu cita de pago: …, número de atención N»).
- [ ] No hay filas `origen = cita_pago` hasta el F9 (la cita automática va en el mismo correo de recepción, no en uno aparte).

## F9. «Asignar citas» no reasigna

- [ ] E: tras confirmar, `pendiente`, **sin** `citaPago`; `voucher_envios` fila `confirmacion` enviada (el correo salió, sin línea de cita).
- [ ] `activity_log`: `citas_pago_asignar` con `{asignadas: 0, sinCupo: 1}` (primer clic, h del paso 2), luego `citas_pago_asignar` con
      `{asignadas: 1, sinCupo: 0}` (tras subir el cupo), y una tercera con `{asignadas: 0, sinCupo: 0}` si se pulsó otra vez.
- [ ] `citas_pago_guardar` con `version: 2` (cupo del DÍA 2 = 3) entre ambas asignaciones.
- [ ] Las citas de A, B, C y D son idénticas antes y después (`fecha`, `turno`, `modo: auto`, `asignadoPor: sistema`; no cambian a `modo: orden`).
- [ ] E: `citaPago == {fecha: DÍA 2, turno: 3, modo: "orden", asignadoPor: <uid de César>}`.
- [ ] `voucher_envios`: una sola fila `origen = cita_pago` (para E), `estado = enviado`, `disparado_por_nombre` = César; sin filas `cita_pago` para A–D.
- [ ] `ferias/FID/contadores/citasPago.version` coherente (cada guardado/asignación lo incrementa) y el cerrojo no quedó tomado (sin bloqueo vigente).

## F10. Rechazo con correo

- [ ] D: `estado == "rechazado"`, `notas == "Prueba E2E: inscripción de prueba rechazada a propósito"`; conserva su `numero` INS y su `citaPago`
      (el rechazo no borra la cita; confirma si la ocupación del DÍA 2 se cuenta con o sin ella).
- [ ] `historial`: `inscripcion_rechazada` con `detalles.feriaId == FID` e `inscripcionId == id de D` (sin datos personales en la descripción), h del F10.
- [ ] `voucher_envios`: una fila `origen = rechazo` para D, `estado = enviado`, `destinatario_mascara` del alias `+e2e5`, `intentos` 1.
      Solo UNA fila (idempotente; si hay dos, el panel llamó dos veces).
- [ ] `activity_log`: traza del aviso de rechazo con `FID` (nombre de la acción según la implementación; busca por `FID`) a la h del F10.
- [ ] Logs de la API: `POST .../inscripciones/{D}/aviso-rechazo` → 200 `{enviado: true}`.
- [ ] Gmail: un solo correo «Tu inscripción a PRUEBA E2E — no publicar no fue aceptada».
- [ ] D NO está en el índice como activo: en `rutIndex`, el RUT de D (si se creó) apunta a D pero D ya no está activa (confirma que una reinscripción
      futura del mismo RUT podría confirmar; no se prueba aquí).

## F11. Puesto y venta

- [ ] Documento del puesto vendido en `ferias/FID/puestos/{id}`: `estado` vendido/asignado, comprador y precio según corresponda, `ventaId`
      si es por servidor; los datos del comprador están en la ficha de comprador (`compradores`/`personas`, según la implementación) con el nombre ficticio.
- [ ] `historial`: `venta_registrada` con `detalles.feriaId == FID` (o los datos de la venta), h del F11. No hay `venta_registrada` en la feria real.
- [ ] A: `estado == "asignado"` (etiqueta «Asignadas»).
- [ ] `voucher_envios`: fila `origen = asignacion` para A si salió el correo de puesto asignado (`estado = enviado`).
- [ ] `ferias/FID/cupos_diarios` (o el contador de venta diario) coherente con una venta.
- [ ] Si usó validación en servidor: `operaciones_venta` con su `idempotencyKey` y un solo resultado.

## F12. Reportes y exportación

- [ ] `historial`: evento de exportación (`reporte_exportado` / `exportacion_*`) con `detalles` de FID y sin datos personales; una por cada exportación
      pulsada (Reportes y Exportar CSV de Inscritos).
- [ ] Bitácora/`activity_log`: la exportación de contacto NO se registra (el agente no debía marcarla); si hay `exportar_contacto` es incidente.
- [ ] Totales de `/reportes` = ventas reales de FID en Firestore (1 venta si se hizo el F11).

## F13. Cierre

- [ ] `inscripciones_publicas/FID.abierta == false`, `historial`: `inscripciones_cerradas` con `detalles.feriaId == FID`, h del paso 1.
- [ ] `ferias/FID.activa == false`; `historial` con desactivación; la feria NO fue eliminada (`GET ferias/FID` responde 200).
- [ ] `GET .../api/v1/ferias?estado=abierta` → `[]` (nada abierto en producción).
- [ ] Feria 8 Dic y formulario temporal sin cambios (ver «Verificación previa»).

## Cruces finales (a mano)

- [ ] Cantidad total de inscripciones de FID = 6 (A, A', B, C, D, E). Estados: A `asignado` (o `pendiente` si no hubo F11), A' `duplicada`, B `pendiente`,
      C `pendiente`, D `rechazado`, E `pendiente`.
- [ ] Citas finales: A DÍA 1 n.º 1; B DÍA 1 n.º 2; C DÍA 2 n.º 1; D DÍA 2 n.º 2; E DÍA 2 n.º 3. Sin dos citas con la misma `fecha + turno`.
- [ ] Correos totales en Gmail por alias: `+e2e1` 2 (confirma + recibida) y 3 si hubo puesto; `+e2e2` 1; `+e2e3` 2; `+e2e4` 2; `+e2e5` 3 (confirma +
      recibida + rechazo); `+e2e6` 3 (confirma + recibida + cita de pago); `+e2e7` 0.
- [ ] Cada hora que anotó el agente cae dentro de ±1 minuto de la hora del registro correspondiente (Firestore/`voucher_envios`/`activity_log`).
- [ ] Ningún log de la API contiene RUT, nombres ni correos completos de las pruebas (solo ids y estados).

## Limpieza (solo con tu autorización)

La feria de prueba queda desactivada, no borrada. Para borrarla después existe `ops/borrar-feria-prueba.py` (simulación primero, respaldo age,
precondición `exists`); ver `ops/borrado-prueba-20261108.md` como modelo. No ejecutar sin pedirlo.
