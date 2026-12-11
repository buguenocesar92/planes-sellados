# Plan: el formulario se cierra solo cuando no quedan cupos de atención para pagar

## Diagnóstico

César (9-nov): el formulario queda abierto desde hoy hasta el último día de pago, pero si no quedan cupos de atención hay que validarlo y mostrar que ya está todo tomado, para que nadie pueda reclamar.

Hoy:
- `app/Http/Controllers/Ferias/InscripcionController.php:373-390`: el alta solo se corta con `maxInscripciones` (409 `cupo_inscripciones_agotado`), que cuenta las confirmadas, no las citas.
- `app/Http/Controllers/Ferias/ConfirmacionController.php:~255`: al confirmar, `GestionCitasPago::asignarUna` devuelve null si no queda cupo en fechas posteriores a hoy, y la persona queda confirmada SIN cita. Ese es el reclamo que hay que evitar.
- `app/Ferias/Citas/CitasPago.php:256` (`repartir`): solo usa fechas `> hoy`, así que los días que pasan sin llenarse no cuentan como cupo.
- `app/Ferias/Firebase/FirestoreRest.php:189-197` (`feriaCatalogo`): la proyección pública (`ProyeccionFeriaPublica::desde`) dice si el formulario está abierto, pero no sabe nada de las citas.

## Patrones de diseño (Refactoring Guru)

No amerita un patrón GoF. Un servicio pequeño (`DisponibilidadDeCitas`) encapsula el cálculo y su caché, y lo usan el alta, la confirmación y el catálogo.

Convenciones:
- Seguir el estilo de `GestionCitasPago` y de `CitasPago`.
- Tests SIEMPRE con `tools/dev/test-aislado.sh <nombre> [args]` (nombre `[a-z0-9_]`), nunca `./vendor/bin/pest` pelado.
- Pipes con `set -o pipefail`.

## Tarea 1: `CitasPago::cupoLibre`

`public static function cupoLibre(self $c, array $inscripciones, string $hoy): int`
- Es la suma de `max(0, cupo − ocupación)` de las fechas `> $hoy`.
- A esa suma se le resta el número de inscripciones en `ESTADOS_CON_CITA` SIN cita (`fechaDeCita === null`): esas ya tienen el derecho a una cita y consumen cupo.
- Nunca devuelve un valor negativo (mínimo 0).
- `ocupacion` se calcula con el método existente.

Tests en `tests/Unit/Ferias/CitasPagoCupoLibreTest.php`, con hoy = `2026-11-22` y fechas 23, 24 y 25 de cupo 2:
- Sin inscripciones devuelve 6.
- Con 2 citas el 23 devuelve 4.
- Con hoy = `2026-11-24` y nada ocupado devuelve 2: solo cuenta el 25.
- Con 6 citas devuelve 0.
- Con 5 citas más 1 `pendiente` sin cita devuelve 0.
- Con 6 citas más 3 `pendiente` sin cita devuelve 0, nunca negativo.
- Una `rechazado`, `duplicada` o `por_confirmar` no ocupa cupo ni lo consume.

## Tarea 2: servicio `App\Ferias\Citas\DisponibilidadDeCitas`

- `agotadas(string $feriaId): bool`: lee la feria con `RepositorioFerias::feria`.
  - Sin `citasPago` válidas (`CitasPago::desdeFeria` es null) devuelve `false`: el formulario no se limita por citas.
  - Si tiene citas, lee `inscripcionesParaCitas` y devuelve `cupoLibre(...) === 0`, con hoy en America/Santiago y formato `Y-m-d`, igual que `GestionCitasPago::hoy()`.
  - Se guarda en caché 30 segundos con la clave `ferias:citas-agotadas:{feriaId}`.
- `agotadasAhora(string $feriaId): bool`: igual, sin caché.
- Si Firestore falla, las excepciones se propagan. El que llama decide.

Tests en `tests/Unit/Ferias/DisponibilidadDeCitasTest.php`, con el repositorio falso:
- Sin `citasPago` devuelve `false`.
- Con cupo libre devuelve `false`.
- Todo ocupado devuelve `true`.
- La segunda llamada a `agotadas` dentro de 30 s no vuelve a leer el repositorio. Contar las llamadas.
- `agotadasAhora` lee siempre.

## Tarea 3: el alta responde 409 sin cupo de citas

En `InscripcionController`, después del chequeo de `maxInscripciones` y antes de `crearInscripcion`:
- Si `agotadas($feriaId)` es `true`, responder 409 con `codigo` `cupo_citas_agotado` y este mensaje exacto: «Ya no quedan cupos de atención para pagar el permiso: todas las fechas de pago están tomadas. Las inscripciones en línea están cerradas.»
- No se escribe nada. Llamar a `registrar('rechazada', 'cupo_citas', $feriaId)`.
- Si el cálculo lanza una excepción, mismo trato que el contador: `servicioNoDisponible()`.

Tests en `tests/Feature/Ferias/CupoCitasApiTest.php`, siguiendo `CupoInscripcionesApiTest.php`:
- Una feria con citas llenas responde 409 con el código y el mensaje exactos, y no crea la inscripción.
- Con cupo libre, el alta responde como hoy (201 o el código actual).
- Una feria sin `citasPago` no se ve afectada.

## Tarea 4: la confirmación no confirma sin cupo de citas

En `ConfirmacionController`, después del chequeo de la feria terminada y antes de confirmar:
- Si la feria tiene citas y `agotadasAhora($feriaId)` es `true`:
  - NO confirmar;
  - `registrar('sin_cupo_citas', $feriaId)`;
  - devolver la vista nueva `resources/views/ferias/sin-cupo-citas.blade.php`, con el mismo estilo que `lista-espera.blade.php`, título «Ya no quedan cupos de atención» y este texto: «Todas las fechas para pagar el permiso ya están tomadas, así que tu inscripción no se pudo confirmar. Si se libera un cupo, la municipalidad lo informará.»
- Si el cálculo lanza una excepción, se sigue con la confirmación normal y se llama a `registrar('cupo_citas_error', $feriaId)`. Es fail-open: un fallo de lectura no deja a nadie sin confirmar.

Tests en `tests/Feature/Ferias/CupoCitasApiTest.php`:
- Con citas llenas, el enlace de confirmación devuelve la página con «Ya no quedan cupos de atención» y la inscripción sigue `por_confirmar`.
- Con cupo, confirma y asigna la cita como hoy.

## Tarea 5: el catálogo público muestra el formulario cerrado por cupos

En `FirestoreRest::feriaCatalogo`, si `app(DisponibilidadDeCitas::class)->agotadas($id)` es `true`:
- la proyección sale con `abierta: false`, `estado: 'cerrada'` y `motivoCierre: 'cupos_agotados'`;
- `ProyeccionFeriaPublica::desde` recibe un parámetro opcional nuevo `bool $citasAgotadas = false`.
- Si la consulta falla, se registra con `report()` y la proyección sale como hoy.

Tests:
- Unit de `ProyeccionFeriaPublica` con `citasAgotadas: true` sobre un espejo abierto: devuelve `abierta` false, `estado` `cerrada` y `motivoCierre` `cupos_agotados`.
- Con `false`, la salida es idéntica a la de hoy.

## Verificación

Cada tarea registra su rojo y su verde:
- `bash $S/verificar.sh cupo-citas <N> --rojo 'tools/dev/test-aislado.sh cupo_citas --filter=<Clase>'`
- y en verde.

Final:
- `bash $S/verificar.sh cupo-citas final 'set -o pipefail; tools/dev/test-aislado.sh cupo_citas_final'` (suite completa).
- `./vendor/bin/phpstan analyse --memory-limit=2G`
- Pint `--test` sobre los archivos tocados.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.

Un commit por tarea, en español, con tipos `feat:` o `fix:` (nunca `test:`) y sin atribución a IA.


## Anexo del arquitecto (parte del plan; autoriza y precisa lo siguiente)
## Anexo del arquitecto (9-nov): alcance del caso «feria sin citasPago»

- Una feria operativa abierta SIN `citasPago` no puede existir: la compuerta de apertura (`PreparacionDeFeria::citas()`) la marca incompleta y el alta responde 423. Ese contrato lo fijan `tests/Feature/Ferias/InscripcionNoListaTest.php` y `PreparacionDeFeriaTest.php`, y NO se cambia.
- Por eso, el criterio «una feria sin `citasPago` no se ve afectada» se cumple y se prueba con un FORMULARIO SIN FERIA, que es el único camino abierto sin citas. La prueba actual (`CupoCitasApiTest.php:79-99`) es la correcta. No se pide una prueba con `ferias[f1]` y `citasPago: null` abierta.
- Sigue vigente el hallazgo de la intercalación: la prueba debe ejecutar `GestionCitasPago::asignar` real, con un operador autorizado, entre la propuesta y la confirmación, y comprobar que mueve el cerrojo y provoca el recálculo.


## Fuera de alcance

- El panel y el formulario web (venta-puestos).
- `maxInscripciones`, la asignación masiva de citas y la fusión.
- Cambiar el cupo por día.

PLAN_LISTO
