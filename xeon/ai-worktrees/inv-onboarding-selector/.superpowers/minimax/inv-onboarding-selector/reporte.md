# Reporte: ronda de corrección 3 (revisión 2)

Rama `bugfix/dev-68-onboarding-selector`. Sin push, sin merge, sin PR.

## Ítem 1: `tests/Feature/OnboardingJsPreAccionTest.php:20` (skip eliminado)

Cambio: se quitó `markTestSkipped()`. Sin Node en el PATH la prueba ahora falla con `$this->fail(...)` y un
mensaje que dice cómo resolverlo. El paso obligatorio del CI (`ci.yml`) no cambió.

- Rojo (antes del cambio, PATH sin Node): el test quedaba `1 skipped` y el verificador lo marcó como pasó
  (`exit=1` bajo `--rojo`). Evidencia en `verificacion.txt`, entrada `rojo=1` con `env PATH=/tmp/sin-node-inv-onb`.
- Rojo (después del cambio, mismo PATH): `FAILED ... AssertionFailedError` en
  `tests/Feature/OnboardingJsPreAccionTest.php:19` con el mensaje «Node no está en el PATH...».
  `verificar.sh ... --rojo` salió `0`.
- Verde (anexo, con Node): `63 passed (193 assertions)`, `OnboardingJsPreAccionTest` `PASS`. Entrada `rojo=0 exit=0`.
- Pint sobre el archivo: `{"tool":"pint","result":"passed"}`.
- Commit: `c200b03`, solo `tests/Feature/OnboardingJsPreAccionTest.php`.

## Ítem 2: `tests/Feature/OnboardingPreAccionTest.php:120` (no es un fallo vigente)

No se cambió código. Las líneas que cita el revisor son de la corrida roja intencional (`rojo=1`, antes de la
barrera `saving`):

- Rojo, `verificacion.txt` línea 221 en adelante (`rojo=1`): `Exception "InvalidArgumentException" not thrown.`
  seguido de `at tests/Feature/OnboardingPreAccionTest.php:120`.
- Verde, `verificacion.txt` líneas 1068–1079 (`rojo=0`): las doce entradas de «el modelo se niega a editar un paso
  cambiando su pre-acción a una fuera de la lista blanca...» aparecen con `✓`.
- Corrida final verde: `63 passed` (ver ítem 1). El test de edición inválida pasa con la barrera `saving` vigente.

## Ítem 3: `tests/Feature/OnboardingPreAccionTest.php:200,226` (no es un fallo vigente)

No se cambió código ni aserciones. Las fallas citadas son de la corrida roja:

- Rojo, `verificacion.txt` líneas 247 y 266 y 285 y 304 (`:200`, `rojo=1`), y 323, 342, 361 y 380 (`:226`):
  `FAILED ... el formulario del panel rechaza al crear/editar una pre-acción fuera de la lista blanca...` con
  `Component has no errors.` en el mismo bloque, antes de que existiera la validación del formulario.
- Verde, `verificacion.txt` líneas 1094–1097 (`:200`, crear) y 1099–1102 (`:226`, editar), `rojo=0`: todas con `✓`.
- Corrida final verde: `63 passed (193 assertions)`.

## Verificación final

Comando del anexo, en serie, con `carga-segura`:
`bash $S/verificar.sh inv-onboarding-selector 1 '~/bin/carga-segura inv-onb -- /home/cesar/ai-worktrees/.herramientas/inv-onboarding-pest.sh tests/Feature/OnboardingPreAccionTest.php tests/Feature/OnboardingJsPreAccionTest.php'`
→ `Tests: 63 passed (193 assertions)`, última entrada del log `### VERIFICAR fin tarea=1 rojo=0 exit=0`.

## Notas

- Se guardó la evidencia con `verificar.sh` (que ya escribe `verificacion.txt` con código de salida), no con
  `comando 2>&1 | tee -a`: el tee perdería el código de salida, según la cabecera del propio script.
- Hubo una corrida de `carga-segura` fuera de `verificar.sh` (mismo comando de la suite, solo
  `OnboardingJsPreAccionTest.php`). Su salida no quedó en `verificacion.txt` y no se usa como evidencia.
- Pendiente: el resto de la suite (PHPStan, E2E) lo corre el CI; no se ejecutó aquí.
