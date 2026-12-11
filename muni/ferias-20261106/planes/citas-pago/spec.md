# spec.md — Citas de pago de inscritos (ferias Graneros)

Repos: front `muni-graneros/venta-puestos` (`origin/main` 7b32432) · API `muni-graneros/ferias-api-graneros` (`origin/main` 1ff8316).

## 1. Contexto verificado

- `agendaPagos` (bloques de **puestos** por fecha) existe y se mantiene igual: `app/src/lib/agendaPagos.js:26-66`,
  `app/functions/compartido/configuracionFeria.js:80-117`, `app/firestore.rules:177,199`. Esta feature NO la reutiliza: la agenda
  reparte **puestos**, las citas reparten **personas inscritas**.
- La API acepta `bloquePagoId/fechaPagoProgramada` en la inscripción (`app/Ferias/NormalizadorInscripcion.php:190-227`) y los
  descarta para un formulario sin feria (`InscripcionController.php:228`). El front no los usa. **Se dejan como están.**
- `pagoLugar/pagoHorario/pagoFechaLimite` los lee `DatosVoucher::pago()` (`DatosVoucher.php:397-403`), los usan el correo
  (`PuestoAsignado.php:192-216`) y el PDF (`voucher.blade.php:176-205`). Ningún editor los escribe, y las reglas ni siquiera
  admiten esas claves (`firestore.rules:174-190`, `clavesFeriaAutorizadas`).
- Las inscripciones las crea **solo la API** (`firestore.rules:1247-1250`, `allow create: if false`). El panel actualiza solo
  `estado, puestosAsignados, asignadoPor, asignadoEn, notas` (`firestore.rules:1258-1262`). Los estados son `por_confirmar →
  pendiente → asignado | rechazado` y también `lista_espera` (`FirestoreRest.php:2412,2451`).
- `numero` es aleatorio (`ConfirmacionController.php:369-379`, «INS-XXXXXX»): **no sirve como correlativo**. El orden real de
  inscripción es `confirmadoEn` (lo escribe la confirmación, `FirestoreRest.php:2405-2428`), luego `creadoEn` y luego el id.
- Permiso: la acción `editar_feria` exige el permiso `gestion_ferias` (`app/src/lib/permisos.js` ACCIONES). En la API, la
  habilidad Sanctum `ferias:formularios` ya mapea a `editar_feria` (`AbilitiesFerias.php`), y el middleware `AutorizarFormularios`
  relee el perfil en cada petición. El front ya tiene el alcance `ALCANCE.FORMULARIOS` (`apiAuth.js:21,216`).
- Blaze está activo, pero esta feature no usa Cloud Functions: el backend que valida es la API (dueña de las inscripciones) más las reglas.

## 2. Decisión de arquitectura

| Qué | Quién lo escribe | Por qué |
|---|---|---|
| `ferias/{id}.citasPago` (fechas, cupos, horario, lugar) | **Solo la API** (Admin SDK, `updateMask: citasPago`) | Para no quitar una fecha con citas ni bajar un cupo bajo lo asignado hay que **contar inscripciones**, y las reglas no pueden contar. |
| `ferias/{id}/inscripciones/{iid}.citaPago` | **Solo la API** | El cupo se respeta con una escritura condicionada, que las reglas no pueden garantizar. |
| `ferias/{id}/contadores/citasPago` (cerrojo) | **Solo la API** | Serializa a dos operadores que asignan a la vez. |
| Reglas Firestore | Front | Admiten la clave `citasPago` en el documento (si no, `hasOnly` rompe toda edición de esa feria) y prohíben que el navegador la cambie. `citaPago` ya queda fuera de `soloCambia`. |

La asignación la dispara el operador con «Asignar citas» (no el envío público), así que el formulario público no cambia.

## 3. Modelo de datos (contrato)

### 3.1 `ferias/{feriaId}.citasPago` (map, opcional)
```json
{
  "fechas": [ { "fecha": "2026-12-07", "cupo": 40 }, { "fecha": "2026-12-09", "cupo": 40 } ],
  "horario": "9:00 a 13:30",
  "lugar": "Municipalidad de Graneros, Depto. de Rentas, primer piso",
  "version": 3,
  "actualizadoPor": "<uid Firebase del funcionario>",
  "actualizadoEn": "<timestamp del servidor>"
}
```
- `fechas`: 0..60 elementos, orden ascendente, sin repetir. `fecha` es `YYYY-MM-DD` (día calendario de Chile, nunca un instante).
  `cupo` es un entero entre 1 y 1000.
- `horario`: hasta 120 caracteres; `lugar`: hasta 160. Sin saltos de línea ni caracteres de control. Son **obligatorios si hay fechas**.
- `version`: entero ≥ 1 que sube en cada guardado (concurrencia optimista).
- No reemplaza `pagoLugar/pagoHorario`: `DatosVoucher` usa `citasPago.lugar/horario` y, si faltan, cae a los de antes.

### 3.2 `ferias/{feriaId}/inscripciones/{iid}.citaPago` (map, opcional)
```json
{ "fecha": "2026-12-07", "asignadoPor": "<uid Firebase>", "asignadoEn": "<timestamp del servidor>", "modo": "orden" }
```
- `modo`: `"orden"` (lo puso «Asignar citas») o `"manual"` (reasignación).
- Sin PII adicional: solo la fecha y quién la puso (el uid del funcionario, igual que `asignadoPor` del puesto).

### 3.3 `ferias/{feriaId}/contadores/citasPago` (cerrojo)
```json
{ "version": 17, "actualizadoEn": "<timestamp>" }
```
Cada escritura de citas o de configuración lo actualiza con `currentDocument.updateTime` (o `exists:false` la primera vez).
La ocupación **no** se guarda: se recalcula desde las inscripciones en cada operación, que son la fuente de verdad.

### 3.4 Ocupación y elegibles
- **Ocupación de una fecha** = cantidad de inscripciones con `estado ∈ {pendiente, asignado}` y `citaPago.fecha == fecha`.
- **Elegible para «Asignar citas»** = `estado ∈ {pendiente, asignado}` y sin `citaPago`. Quedan fuera `por_confirmar`,
  `lista_espera` y `rechazado`.
- **Orden**: `confirmadoEn` ascendente, luego `creadoEn` y luego el `id`. Si falta un instante, va al final.
- **«Hoy»** = la fecha en `America/Santiago` (`FechaFeria::ZONA`).

## 4. API (contrato HTTP)

Todas las rutas van bajo `/api/v1` y pasan por `throttle:ferias-publico`, `auth:sanctum`, `abilities:ferias:formularios` y
`AutorizarFormularios` (gestion_ferias, relectura del perfil, 60 peticiones por minuto por funcionario, nada en la query).
`feriaId` cumple `[A-Za-z0-9_-]{1,64}`. Además el controlador exige `PermisosFerias::operaFeria($perfil, $feria, $feriaId)`
(municipio de la feria) y responde 403 `sin_permiso` si no se cumple.
Los errores tienen la forma `{ok:false, codigo, mensaje}` (`RespuestaPanel::error`).

| Método y ruta | Cuerpo | 200 | Errores |
|---|---|---|---|
| `GET /ferias/{f}/citas-pago` | — | `{ok, citasPago\|null, ocupacion:{fecha:n}, sinCita:n, sobrecupo:[fecha], hoy}` | 404 `sin_feria` |
| `POST /ferias/{f}/citas-pago` | `{fechas:[{fecha,cupo}], horario, lugar, version}` | `{ok, citasPago}` | 422 `validacion` (+`errores` por ruta, p. ej. `fechas.0.fecha`), 409 `version`, 409 `fecha_con_citas` (+`fechas:[{fecha,asignadas}]`), 409 `cupo_bajo_asignadas` (+`fechas:[{fecha,cupo,asignadas}]`), 409 `ocupado`, 404 `sin_feria` |
| `POST /ferias/{f}/citas-pago/asignar` | `{}` | `{ok, asignadas, sinCupo, avisosEncolados, ocupacion}` | 409 `sin_fechas`, 409 `ocupado`, 404 `sin_feria` |
| `POST /ferias/{f}/citas-pago/reasignar` | `{inscripcionId, fecha\|null}` | `{ok, citaPago\|null}` | 422 `validacion`, 404 `no_existe`, 409 `no_elegible`, 409 `sin_cupo`, 409 `ocupado` |

Mensajes al operador (texto exacto):
- `sin_feria`: «Este formulario todavía no está vinculado a una feria. Vincúlalo antes de definir citas.»
- `sin_fechas`: «La feria no tiene fechas de atención futuras con cupo. Agrega fechas antes de asignar.»
- `ocupado`: «Otra persona está cambiando las citas de esta feria. Espera un momento e intenta de nuevo.»
- `version`: «Alguien guardó las citas antes que tú. Recarga para ver los cambios.»
- `sin_cupo`: «Esa fecha ya no tiene cupo.»
- `no_elegible`: «Solo se asigna cita a inscripciones confirmadas que no estén rechazadas.»

## 5. Flujos

**Configurar.** Abrir «Citas de pago» en la tarjeta de la feria (`puede(perfil, "editar_feria")`) → GET → editar en el
calendario, con generar «N días hábiles desde» y agregar o quitar fechas sueltas, el cupo de cada fecha, el horario y el lugar
→ POST. La API valida, recalcula la ocupación, rechaza quitar una fecha con citas o bajar un cupo bajo lo asignado, y escribe
la feria más el cerrojo en un commit. Una fecha **nueva** que ya pasó da 422 («La fecha ya pasó.»). Una fecha pasada que **ya
estaba** se conserva sin cambios (es historial).

**Asignar citas (idempotente).** Leer los elegibles en orden → recorrer las fechas `> hoy` en orden ascendente llenando
`cupo − ocupación` → commits de hasta 450 inscripciones, cada una con precondición `updateTime`, más el cerrojo. Si una
precondición falla, se reintenta todo hasta 3 veces y después responde 409 `ocupado`. Luego se encola un correo
`CitaDePagoAsignada` por cada asignada. Presionar dos veces no duplica nada: la segunda vez no hay elegibles.

**Reasignar.** Desde el detalle del inscrito: elegir una fecha con cupo (`≥ hoy`) o «Quitar cita». Es un commit (inscripción
más cerrojo) y se encola el correo si la fecha quedó puesta.

**Correo y PDF.** `DatosVoucher` gana `cita: {fecha (texto «lunes 7 de diciembre de 2026»), horario, lugar}|null`. El PDF
(comprobante de inscripción y voucher de puesto) imprime el bloque «Cita de pago» cuando hay cita. `InscripcionRecibida` y
`PuestoAsignado` agregan las líneas si ya hay cita. `CitaDePagoAsignada` adjunta el comprobante de inscripción actualizado.

## 6. Bordes

| Caso | Comportamiento |
|---|---|
| Cupo total menor que inscritos | Se asigna hasta llenar. `sinCupo = n`. El front muestra «N inscritos quedaron sin cita: agrega fechas o aumenta cupos y vuelve a asignar». Nadie queda con una fecha inventada. |
| Fecha pasada | No recibe asignación automática (solo fechas `> hoy`). La reasignación manual admite `≥ hoy`. No se puede **agregar** una fecha pasada. Las que ya existían se muestran como «Pasada» y no se pueden editar. |
| Feria sin citas | GET → `citasPago: null`. «Asignar citas» queda deshabilitado con su explicación y, si se llama igual, la API responde 409 `sin_fechas`. Correo y PDF siguen como hoy («La municipalidad te indicará dónde y cuándo pagar.»). |
| Formulario temporal sin feria | No hay `ferias/{formId}`: todo responde 404 `sin_feria`. Al vincularlo, las inscripciones copiadas llegan **sin** `citaPago` (no lo tenían) y entran en el siguiente «Asignar citas» después de las que ya tienen cita, que no se mueven. |
| Cambio de fechas con inscritos asignados | Agregar fechas o subir cupos: libre. Quitar una fecha con citas: 409 `fecha_con_citas` (hay que reasignar primero). Bajar un cupo bajo lo asignado: 409 `cupo_bajo_asignadas`. Cambiar horario o lugar está permitido y **no** reenvía correos (el front lo advierte); el PDF que se genere después ya trae el texto nuevo. |
| Rechazado con cita | Su cita deja de contar en la ocupación (libera cupo). Si vuelve a pendiente y su fecha está llena, GET la marca en `sobrecupo` y el front lo avisa para que la reasigne. |
| Dos operadores a la vez | El cerrojo con precondición hace que uno gane y el otro reintente; tras 3 intentos fallidos responde 409 `ocupado`. |
| Feriados | No hay calendario de feriados: «días hábiles» = lunes a viernes. El editor lo dice y el operador quita la fecha a mano (ojo: 8 de diciembre es feriado). |

## 7. Accesibilidad (WCAG 2.2 AA)
- El editor es un `<dialog>`/`role="dialog"` con `aria-modal`, foco inicial en el título y Escape para cerrar.
- El calendario es una tabla con `<caption>` del mes. Cada día es un `<button aria-pressed>` con nombre completo («lunes 7 de
  diciembre de 2026») y un objetivo de al menos 24×24 px. «Mes anterior» y «Mes siguiente» son botones.
- Alternativa al calendario: `<input type="date">` con etiqueta y el botón «Agregar fecha». Generador: «Desde», «Cantidad de
  días hábiles», «Cupo por día» y «Generar».
- Cada fecha es una fila con «Cupo» etiquetado, la ocupación en texto («12 de 40 asignados») y «Quitar» deshabilitado con
  `aria-describedby` a su motivo.
- Los resultados y errores se anuncian en `role="status"` / `role="alert"`. No se informa nada solo con color.

## 8. Contrato compartido mínimo
Front y API son independientes salvo este documento: las rutas y cuerpos de §4, los campos de §3.1 y §3.2 (el front **lee**
`citaPago` del snapshot de inscripciones) y los textos de error de §4. El front no comparte código con la API.
