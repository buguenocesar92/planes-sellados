# Reporte — seg-sellar-sesiones-carrera

Estado: completo. Commit `f007dccc` (`fix(mfa): el sello de sesiones al exigir método fuerte lee las cuentas bajo bloqueo; un corte posterior no retrocede`).

## Cómo se cerró
- El constructor escribió los tests c1/c2/c3 y el `lockForUpdate()` con `orderBy('users.id')`, pero no alcanzó a registrar el rojo: el cerrojo de la suite (`seg-suite.lock`) lo tenían otras corridas y el plazo de su shell la mató. El bloque `inicio` huérfano se conserva en `verificacion-huerfano.txt`.
- El arquitecto completó el registro con `_planes/cerrar-sesiones-carrera.sh`, en este orden: restaurar el listener de `HEAD` (sin el fix) → rojo → reponer el fix → verde → `git diff` de los archivos vetados → commit → finales.

## Rojo (`verificar.sh --rojo`, exit 1)
- **c1** falla («Expecting null not to be null»): sin el fix no hay `select … for update` sobre `users`. Es el rojo exigible por el plan.
- **c2 y c3 pasan en rojo**, como prevé el plan. El `max()` existente ya impide el retroceso cuando el corte posterior está confirmado antes de leer. La carrera solo se da con la escritura intercalada entre la lectura y el `save()`, y eso no se puede reproducir de forma determinista en un test de un solo proceso. Ese caso lo cubre c1: la lectura bajo bloqueo serializa al otro escritor.

## Verde y finales (todos exit 0)
- Tarea 1: `tests/Feature/MetodoFuerte` + `CambioDeRolesCierraLaSesionTest.php` (157 pruebas). `git diff --exit-code 82876f29` de `CorteDeAccesoPorCambioDeRoles`, `CorteDeConexionesEnVivo`, `app/Support/Acceso` y `app/Http/Middleware`.
- Final: el mismo Pest, PHPStan sin errores, `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`.

## Transacción
No se agregó `DB::transaction()`: los despachadores de `InterruptorCambiado` ya corren dentro de una (`CambiadorDeInterruptores.php:82-85`, `:128`; `FeatureCommand.php:112`, `:151`).
