# Reporte seg-tel-f1f3-r3

- Tareas 1–5 hechas, un commit por tarea (cfb8c09b, 19deaf38, e83b4e7b, 580dcacc, 7abd1186).
- **i6 omitido:** `clave_de_envio` es obligatoria (`string` sin null) en `RegistroDeIncidenteData`; no hay alta sin clave.
- **i2/i3 (catch):** el «ganador» no puede insertarse desde `Incidente::creating`: ese listener corre DENTRO de la transacción del alta y su rollback (savepoint) borraría al ganador. Se inserta con `DB::beforeStartingTransaction` (un solo uso), justo antes de abrir la transacción, que es el equivalente fiel de «otra petición hizo commit en medio».
- `RegistroEnCurso` quedó sin uso: borrada con su `catch` del controlador. En `RegistrarIncidenteEnSalaTest` se quitaron los tests del 503 por candado y de «cache caída» (ya no existe candado ni caché que caiga).
- PHPStan exigió `@throws` (LlamadaYaVinculada, UniqueConstraintViolationException) en `registrar`/`crear`.
- Tarea 3: rojo registrado con `has()`+`put()` en el middleware (fallo del r5), revertido con `git checkout`; verde después. El cambio no se commiteó.
- La verificación 2 se registró antes de añadir los `@throws` (solo docblocks); la corrida `final` de Pest cubre el código final.
- **Verificación final de Pest: 2 fallos, ajenos a este cambio:** `tests/Feature/Consola/AterrizajePorRolTest.php:212` («del mismo host sólo se conserva la ruta», casos de `url.intended` en `/login`) espera `/admin/incidentes` y recibe `/consola/sala`. No toco login ni `DestinoTrasIngresar`; 1349 pasan. No se comprobó en un worktree limpio (costaría un composer install); queda como probable deuda preexistente.
- PHPStan final: OK. red-team-fuzzer: 0 alto/0 medio. universal-pattern-detector: sólo smells de refactor (sin hallazgos altos).

## Ronda 2 (nota del arquitecto: Tarea 6)

- **Tarea 6 hecha** (commit e0fad517): `phpunit.xml` fija `APP_URL=http://localhost` con `force="true"`. El `.env` del worktree no se tocó. `AterrizajePorRolTest` pasa: 60 de 60.
- **Pest final repetida idéntica: exit 0**, 1351 pasan, 17 deprecated y 1 omitido. Los 2 fallos de la ronda 1 quedan resueltos por la Tarea 6. El plan no pedía README: `DocumentacionAlDiaTest` pasó sin tocarlo.
- PHPStan final: OK (834 archivos, sin errores).
- red-team-fuzzer: 0 ALTO, 0 MEDIO.
- universal-pattern-detector con semgrep: 0 ALTO, 0 MEDIO, 70 BAJO. Son smells de refactor, de los que el propio escáner marca como ajuste opcional.
- Las verificaciones quedaron en `verificacion.txt` con `verificar.sh`. No se editó a mano.
- No hubo push. El plan no lo pedía.

## Ronda 3 (revisión 1: CAMBIOS)

- Commit 2c82f50, registrado como tarea 7 en `verificacion.txt` (verificar.sh solo acepta enteros): rojo (3 fallos), verde, y la final repetida.
- **1.** El `catch` de `RegistroDeIncidenteEnSala` compara el nombre del índice `incidentes_clave_de_envio_hash_unique`; `Incidente::save()` compara `incidentes_folio_unique`. i7 reescrito con SQL real (lista de columnas con la clave) y otro índice. Nuevo i8: un choque de la clave no reintenta el folio (cuenta intentos con `Incidente::creating`, porque un INSERT fallido no dispara `QueryExecuted`); con el código anterior da 4 en vez de 2 (comprobado revirtiendo temporalmente `Incidente.php`, ya restaurado).
- **2.** `previoDeLaClave` usa `withTrashed()` y lanza `ClaveDeEnvioReutilizada` si el previo está borrado. Tests i9 (servicio) y el caso HTTP 409 en `RegistrarIncidenteEnSalaTest`.
- **3.** CHANGELOG: quitada la frase del marcador «en curso» y los 150 minutos.
- Final: Pest 1354 pasan (exit 0), PHPStan OK, red-team-fuzzer 0 ALTO/0 MEDIO, universal-pattern-detector exit 0. Sin push.
