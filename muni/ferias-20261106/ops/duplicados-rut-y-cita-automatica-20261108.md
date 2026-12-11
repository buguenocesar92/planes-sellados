# Feria «8 de Diciembre 2026»: RUT duplicados, cita de pago automática y personas jurídicas (8-nov-2026)

Diagnóstico de solo lectura. No se cambió código, configuración ni datos, y no se envió ningún correo.
Fuentes: `origin/main` de `ferias-api-graneros` (0608a0d, la imagen que corre en producción) y de `venta-puestos`
(c92691a). Datos leídos de Firestore (`ferias-graneros`) por REST con el token del owner, cerca de las 23:00 UTC.
El informe no incluye nombres, RUT ni correos: solo conteos y comparaciones anonimizadas.

Feria: `ferias/wtRy7JllD8EOFrES4tRX`. A la hora de la consulta había **322 inscripciones** (una más que en el informe
anterior): 245 `pendiente` y 77 `por_confirmar`.

---

## A) Duplicados por RUT

### A.1 ¿Existe la validación? No. La falta de unicidad es deliberada

| Punto del flujo | Archivo:línea | Qué hace con el RUT |
|---|---|---|
| Normalización | `app/Ferias/NormalizadorInscripcion.php:102-109` → `app/Ferias/Rut.php:46-94` | Normaliza bien: quita puntos, espacios y guion, pasa la K a mayúscula, quita ceros a la izquierda (`Rut.php:75`) y valida el DV. Guarda `rut` formateado y `rutId` canónico |
| Alta | `app/Http/Controllers/Ferias/InscripcionController.php:292-311` | **No consulta si el RUT existe.** El comentario lo dice explícitamente: «QUE NO HAYA UNICIDAD POR RUT ES DELIBERADO» (decisión de la ronda 3 de seguridad, para que la respuesta no revele si un RUT ya está inscrito). El id del documento es `Str::random(20)` (:311) |
| Escritura | `app/Ferias/Firebase/FirestoreRest.php:1539-1582, 1635-1677` | `currentDocument.exists=false` solo sobre el id al azar (:1658, :1675). No hay documento índice por RUT ni consulta previa |
| Confirmación | `app/Http/Controllers/Ferias/ConfirmacionController.php:146-184` | Solo comprueba `estado == por_confirmar`, plazo y testigo. **No mira el RUT.** `FirestoreRest::confirmarInscripcion` (:2495-2526) y `confirmarInscripcionConCupo` (:2310-2379) escriben solo la inscripción (y el contador si hay cupo) |
| Panel | — | El comentario de `InscripcionController.php:309-310` afirma que «el panel marca los RUT repetidos». **No es así**: en `venta-puestos` no hay ninguna marca de RUT repetido, y el documento interno solo lleva `rutParcial`; el `rutId` vive en `privado/contacto`, que el panel no lista |
| Tests que fijan el comportamiento | `tests/Feature/Ferias/DobleOptInTest.php:41-52` («todo envío válido crea una inscripción… mismo RUT»), `tests/Feature/Ferias/InscripcionesApiTest.php:296-298` | Exigen que dos envíos con el mismo RUT creen dos inscripciones |

Respuestas puntuales:
- **¿Cuenta solo las confirmadas y deja pasar las «por confirmar»?** No cuenta ninguna: no hay chequeo ni al crear ni al confirmar.
- **¿Normaliza?** Sí, y bien. En los datos, `rutId` coincide con la normalización de `rut` en 322/322, ningún `k` minúscula,
  y agrupar por `rutId` crudo da los mismos 270 grupos que agrupar con normalización propia. **La forma del RUT no explica
  ningún duplicado**: en los 4 pares confirmados el RUT guardado es idéntico carácter a carácter.
- **¿Carrera?** Sí, pero hoy es irrelevante: aunque no hubiera carrera tampoco hay chequeo. Con un chequeo de «consultar y
  luego escribir» sin transacción la carrera aparecería (par 3, más abajo, confirmó las dos con 1,4 s de diferencia).
- **¿Qué pasa al confirmar la segunda?** Pasa a `pendiente`, recibe su propio número `INS-…`, se manda otro
  `InscripcionRecibida` con su PDF, y con cupo configurado consume otro lugar del contador.

### A.2 Datos (anonimizados)

- 322 inscripciones, **270 RUT distintos**, **42 RUT repetidos** (máximo 5 inscripciones por RUT).
- En los 42 grupos el nombre es el mismo o comparte palabras: 25 con nombre idéntico y 17 con variaciones (orden, tildes,
  un apellido de menos). **Son la misma persona reinscribiéndose, no suplantación.**
- 15 grupos repiten el mismo correo y 27 usan correos distintos.
- Separación entre inscripciones del mismo RUT: <10 s: 1, 1–10 min: 23, 10–60 min: 25, >1 h: 3. Es decir, casi todo es
  «no me llegó el correo, lo vuelvo a mandar», muchas veces con otro correo o corrigiendo el anterior.

**Los 4 RUT con dos inscripciones confirmadas** (todas con la misma forma de RUT y el mismo dominio de correo, pero con
direcciones distintas):

| Par | Inscripciones del RUT | Entre las altas | Alta→confirmación 1 / 2 | Entre confirmaciones | Lectura |
|---|---|---|---|---|---|
| 1 | 2 | 6,9 min | 7,8 min / 12,0 min | 11,1 min | Mismo nombre exacto, se reinscribió con otro correo y confirmó los dos |
| 2 | 5 (2 pendientes + 3 por confirmar) | 12,9 min | 8,1 min / 1,0 min | 5,9 min | Cinco intentos con correos distintos; confirmó dos |
| 3 | 2 | **2,5 s** | 15,7 s / 14,6 s | **1,4 s** | Doble envío casi simultáneo (dos pestañas o corrección rápida del correo) y dos confirmaciones casi a la vez |
| 4 | 2 | 5,8 min | 47 s / 1,9 min | 6,9 min | Se reinscribió y confirmó los dos |

Causa raíz de los 4: **no existe ninguna regla de unicidad, ni al crear ni al confirmar**. No es un fallo de normalización
ni (salvo el par 3) una carrera.

### A.3 Arreglo mínimo propuesto: unicidad al CONFIRMAR, con documento índice en el mismo commit

Unicidad al **confirmar**, no al crear. El alta sigue respondiendo siempre igual, así se mantiene la protección contra
enumeración que motivó la decisión de la ronda 3. Lo que se cierra es la puerta a tener dos inscripciones válidas.

1. **Documento índice** `ferias/{feriaId}/rutIndex/{clave}`, con `clave = hash_hmac('sha256', rutId, <secreto de la app>)`
   (el RUT no queda en el id del documento ni en los logs de Firestore; pseudonimización, Ley 21.719). Campos:
   `inscripcionId`, `confirmadoEn`. Las reglas de Firestore lo niegan a todo cliente (solo la API escribe).
2. En `FirestoreRest::confirmarInscripcion` (:2495) y `confirmarInscripcionConCupo` (:2310), agregar al MISMO `:commit`
   la escritura del índice con `currentDocument: {exists: false}`. Firestore garantiza que de dos confirmaciones
   concurrentes del mismo RUT solo una pasa (esto cierra el par 3).
3. Si el commit falla por el índice: leer el índice y la inscripción a la que apunta.
   - Si esa inscripción sigue `pendiente`/`asignado`: la nueva **no se confirma**. Pasa a estado `duplicada`, se borra el
     testigo y no recibe número, cupo, comprobante ni cita. Nuevo `ResultadoConfirmacion::Duplicada` y página
     `ferias.duplicada`: «Ya hay una inscripción confirmada con este RUT para esta feria. Si no fuiste tú, acércate a la
     municipalidad con tu cédula». Esto solo lo ve quien tiene el enlace del correo, es decir, quien escribió ese RUT y
     controla ese correo. La enumeración que queda cuesta un correo válido por intento, con App Check y el límite por IP.
     Hay que aceptarla de forma explícita: es el precio de la unicidad.
   - Si la inscripción referida ya no está activa (rechazada, purgada, anulada en el panel): se reemplaza el índice con
     precondición `updateTime` y se confirma. Así no hace falta tocar el panel para liberar un RUT.
4. Formulario sin feria vinculado: el índice va en la feria **destino** (`ConfirmacionController.php:132-134` ya cambia
   `$feriaId` al destino antes de confirmar).
5. Corregir el comentario falso de `InscripcionController.php:309-310` y actualizar `DobleOptInTest.php:41-52` (el alta
   sigue creando dos `por_confirmar`; lo nuevo es lo que pasa al confirmar).
6. **Datos existentes** (comando artisan, `--dry-run` por defecto): construir el índice desde las `pendiente` actuales
   en orden de `confirmadoEn` y **listar sin tocar** los conflictos (hoy 4 RUT, 4 inscripciones sobrantes) para que la
   municipalidad decida cuál anula. No borrar automáticamente: las dos personas recibieron comprobante con número.
   Las `por_confirmar` repetidas se resuelven solas: al confirmarlas caen en `duplicada`, o las limpia la purga.

**Tests de aceptación (Pest, con el repositorio en memoria y `FirestoreRestFormularioTest` con `Http::fake`):**
1. Dos altas con el mismo RUT (`12.345.678-5` y `012345678-5`) y correos distintos → ambas 201 con cuerpo idéntico.
   Confirmar la primera → `ferias.confirmada` con número. Confirmar la segunda → `ferias.duplicada`, estado `duplicada`,
   sin `numero`, `tokenHash` borrado, `assertSentOnDemandTimes(InscripcionRecibida::class, 1)`.
2. Variantes de forma: `12345678-5`, `12.345.678-5`, `0012345678-5`, `1.234.567-k` contra `1234567-K` → la misma clave
   de índice.
3. Con cupo (`maxInscripciones: 10`): la segunda del mismo RUT no incrementa `contadores/inscripciones.total`.
4. Carrera (unitario de `FirestoreRest`): dos confirmaciones intercaladas de inscripciones distintas con el mismo RUT,
   el segundo `:commit` responde `FAILED_PRECONDITION` en el índice → una `Confirmada` y otra `Duplicada`, nunca dos.
   El cuerpo del commit lleva el índice con `exists: false`.
5. Liberación: la primera pasa a `rechazada` → la segunda confirma, el índice queda apuntando a ella (precondición `updateTime`).
6. El id del índice no contiene el `rutId` en claro (`not->toContain('123456785')`).
7. Formulario sin feria vinculado: el índice se escribe bajo la feria destino.
8. Comando de backfill en `--dry-run`: con dos `pendiente` del mismo RUT informa 1 conflicto y no escribe nada.

---

## B) Cita de pago automática

### B.1 Qué existe en `main` y en producción

| Pieza | Dónde | ¿Desplegado? |
|---|---|---|
| Configuración de citas (fechas con cupo por día, horario, lugar, versión optimista) | API `app/Ferias/Citas/CitasPago.php`, `GestionCitasPago::guardar` (:97-155), `POST /api/v1/ferias/{id}/citas-pago` (`routes/ferias.php:292-303`) | Sí: la ruta responde 401 sin sesión (una ruta inexistente da 404) |
| «Asignar citas» masivo | `GestionCitasPago::asignar` (:164-235). Reparte a **todas** las `pendiente`/`asignado` sin cita (`FirestoreRest.php:1814-1817`), en orden `confirmadoEn` → `creadoEn` → id (`CitasPago::ordenar` :183), y llena el `cupo − ocupación` de cada fecha **posterior a hoy** (`CitasPago::repartir` :220-237). Escribe `citaPago = {fecha, asignadoPor, modo: 'orden'}` en lotes de 450 bajo un cerrojo, y es idempotente | Sí |
| Reasignar a mano / quitar | `GestionCitasPago::reasignar` (:244-303) | Sí |
| Correo de la cita | `CitaDePagoAsignada`, encolado por `GestionCitasPago::avisar` (:314-347) con fila en `voucher_envios` (origen `CitaPago`) | Sí |
| Feriados | Panel: `lib/citasPago.js:36-45` genera días hábiles saltando feriados nacionales y avisa si se agrega uno a mano (rama `vp-citas-feriados-20261108`, ya mergeada en el PR #42) | Sí: el bundle publicado `GestionFerias.CFbaPoTL.js` contiene «Generar días hábiles», «Cupo por día», «Feriado nacional» y «Guardar citas», y `Inscritos.C2Dzkssp.js` contiene «Asignar citas» (último deploy de Hosting: 2026-11-08 22:39Z) |

**Lo que NO existe:**
1. **Asignación automática al confirmar.** `ConfirmacionController::confirmar` (:172-208) confirma y llama a `avisar`
   (:314-351), que encola `InscripcionRecibida`. No toca citas. La cita solo se asigna cuando un funcionario pulsa
   «Asignar citas» o reasigna a mano.
2. **«Número de atención».** La cita es solo `{fecha, asignadoPor, modo}`. No hay número de turno dentro del día
   (no hay `turno`, `numeroAtencion` ni nada parecido en el código). Las bases piden «un día **y un número de atención**».
   El único número que recibe la persona es el de inscripción (`INS-…`), que es al azar y no ordena la fila.
3. **Plantilla editable** para la cita: `EventoDeCorreo` solo tiene `confirmar_inscripcion`, `inscripcion_confirmada`,
   `puesto_asignado` y `recordatorio`.

Estado en producción de la feria 8 Dic: `citasPago` **no existe** en el documento (sin cambios desde 13:53Z), el
cerrojo `contadores/citasPago` no existe, y ninguna inscripción tiene `citaPago`.

### B.2 Cómo se configura en el panel

1. **Ferias** (`GestionFerias.jsx:2084-2093`) → en la tarjeta de la feria, el botón **«Citas de pago»** (pide el permiso
   `editar_feria`). Abre el diálogo **«Citas de pago · 8 de Diciembre 2026»** (`EditorCitasPago.jsx`):
   - **«Generar días hábiles»**: campos **Desde**, **Cantidad de días hábiles** y **Cupo por día** (1–1000), y el botón
     **Generar** (:234-251). Se saltan los fines de semana y los feriados nacionales.
   - **Calendario** (Mes anterior / Mes siguiente) para marcar o desmarcar días, y **Agregar fecha** para una fecha suelta.
     Los feriados se marcan con «*» y aparece un aviso.
   - Lista **«Fechas de atención»** con el cupo editable por fecha y «n de cupo asignados». No se puede quitar una fecha
     que ya tiene citas.
   - **Horario de atención** y **Lugar de atención** (obligatorios si hay fechas, :353-363). Nota en pantalla: «Cambiar
     horario o lugar no reenvía los correos ya enviados».
   - **Guardar citas** (:373).
2. **Inscritos** de la feria (`Inscritos.jsx:620` → `PanelCitasPago.jsx`) → sección **«Citas de pago»** con «N inscritos
   sin cita» y el botón **«Asignar citas»**. Al terminar informa «Se asignaron X citas» y, si faltó cupo, «Y inscritos
   quedaron sin cita: agrega fechas o aumenta cupos y vuelve a asignar».

### B.3 ¿Se asigna a las 245 ya confirmadas? Sí, pero solo al pulsar «Asignar citas»

Configurar las fechas **no asigna nada por sí solo**. El botón **«Asignar citas» ya es el backfill**: toma todas las
`pendiente`/`asignado` sin cita (las 245 de hoy), en orden de confirmación, hasta agotar los cupos de las fechas
**posteriores a hoy** (la fecha de hoy no se usa, `repartir` :226). Manda un `CitaDePagoAsignada` a cada una. Las que
confirmen después **no** reciben cita sola: hay que volver a pulsar el botón.

Antes de pulsarlo:
- **Resolver los 4 RUT con dos confirmadas**: si no, esas personas reciben dos citas y ocupan 4 cupos de más.
- **Resolver las 4 confirmadas con RUT de persona jurídica** (punto C).
- Tener cupo suficiente. Por ejemplo, con 245 elegibles y un cupo de 50 por día hacen falta 5 días hábiles.

### B.4 Correo que se envía con la cita

`app/Notifications/CitaDePagoAsignada.php:46-65` (no hay plantilla editable):

> Asunto: **Tu cita de pago — 8 de Diciembre 2026** (más « — {folio}» si el envío tiene folio)
> Hola, {nombre}
> Tu cita para pagar el permiso de la 8 de Diciembre 2026 es el {fecha, p. ej. «miércoles 18 de noviembre de 2026»}.
> Horario: {horario configurado}
> Lugar: {lugar configurado}
> Lleva tu número de inscripción INS-XXXXXX y el comprobante adjunto.
> Adjunto: comprobante de inscripción en PDF, con el bloque «Cita de pago» (`voucher.blade.php:176-196`).

Si la inscripción ya tiene cita cuando se confirma, `InscripcionRecibida` agrega la línea «Tu cita de pago: {fecha},
{horario}, {lugar}.» (`NotificacionConVoucher.php:347-356`, usada en `InscripcionRecibida.php:85-88`). Hoy eso no pasa
nunca, porque la cita no se asigna al confirmar.

### B.5 Lo que falta para cumplir las bases

1. **Cita al confirmar.** En `ConfirmacionController::confirmar`, después de `Confirmada` y antes de `avisar` (:206),
   llamar a un nuevo `GestionCitasPago::asignarUna($feriaId, $id)` en modo sistema (sin `UsuarioOperativo`; `asignadoPor:
   'sistema'`, `modo: 'auto'`). Debe reusar el cerrojo y `repartir` con una sola inscripción. Si no hay fechas o cupo,
   la confirmación sigue igual, sin cita, y queda para «Asignar citas». La línea de cita ya sale en `InscripcionRecibida`,
   así que no hace falta un segundo correo.
2. **Número de atención.** Agregar `citaPago.turno` (entero, 1..cupo) asignado como «siguiente turno libre de esa fecha»
   bajo el mismo cerrojo, calculado en `ocupacion`. Mostrarlo en el correo («…es el {fecha}, número de atención {turno}»),
   en el PDF y en el panel. Las 245 actuales lo reciben con el mismo botón «Asignar citas» si se ejecuta después de este
   cambio, o con un backfill que numere las citas existentes por orden de `confirmadoEn` dentro de cada fecha.
3. Tests: confirmar con citas configuradas → `citaPago.fecha` = primera fecha futura con cupo y `turno` = ocupación+1, y
   `InscripcionRecibida` contiene «Tu cita de pago». Sin fechas → confirma igual, sin cita. Cupo lleno en todas las
   fechas → confirma igual, sin cita. Dos confirmaciones concurrentes con un cupo libre → una con cita y otra sin cita,
   sin sobrecupo. «Asignar citas» después de confirmar → no reasigna a quien ya tiene cita, que es lo que pasa hoy.

---

## C) Persona natural y máximo de 3 puestos

- **RUT ≥ 50.000.000 (persona jurídica): 6 inscripciones de 5 RUT distintos, 4 `pendiente` (confirmadas) y 2 `por_confirmar`.**
  Distribución de cuerpos: <10M: 43, 10M–30M: 273, ≥50M: 6.
- **El formulario no lo valida.** `Rut.php:28` admite hasta 8 cifras (hasta 99.999.999) y `NormalizadorInscripcion.php:102-109`
  solo comprueba el DV. El front tampoco lo valida (`venta-puestos/app/src/lib/inscripcion.js:66-68` → `rutContacto.js`).
  En el código no hay ninguna regla de persona natural.
  - Arreglo: en `NormalizadorInscripcion::procesar`, después de normalizar, rechazar si `(int) substr($rutId, 0, -1) >= 50_000_000`
    con un mensaje en texto («La inscripción es solo para personas naturales: usa tu RUT personal») y replicarlo en
    `inscripcion.js`. Tests: `76.123.456-?` con DV válido → 422 `errores.rut` con ese texto. `49.999.999-?` → 201.
    Aviso: el umbral de 50M es una convención, no una regla legal. No afecta a RUN de extranjeros, que hoy rondan los 25–28M.
- **Máximo 3 puestos consecutivos del mismo rubro:** no es una validación del formulario, que no pide cantidad de puestos.
  Es una regla de asignación en el panel. El panel tiene un «Máximo de puestos por día» por feria
  (`GestionFerias.jsx:2328`), pero no encontré una regla de «consecutivos del mismo rubro». Si hace falta, va en la venta
  o asignación de puestos (`GestionPuestos.jsx` / Cloud Function de venta), no en la inscripción.

---

## Riesgos

- Si se pulsa «Asignar citas» sin depurar antes, los 4 duplicados confirmados y las 4 jurídicas confirmadas reciben cita y
  correo, y ocupan cupo.
- El formulario sigue abierto (ver el informe anterior): cada hora siguen entrando duplicados.
- Las 2 inscripciones `por_confirmar` con RUT jurídico pueden confirmarse todavía, dentro del plazo de 48 h.
