# Bloqueo — Ronda 2, paso 1/2 (sha256 del test de aceptación)

Se copió `aceptacion/FocoDelBotonDelPanelTest.php` (sha 58aa92f2…639d, verificado tras el `cp`) y se hizo
`git commit --only` (commit local cc58f37). El hook `.githooks/pre-commit` (paso 2: Pint sobre los .php staged)
reformateó el archivo y lo re-agregó: `new \Symfony\Component\Process\Process(...)` pasó a `use
Symfony\Component\Process\Process;` + `new Process(...)`. El blob commiteado tiene sha256
8c68c7fd9769ab5d13e7ab62737fbded548438beaaeb2c396ea22db3d338505d, no el 58aa92f2… que exige el plan.

Consecuencia: `verificar.sh 1 'sha256sum -c …'` da FAILED para tests/FocoDelBotonDelPanelTest.php.
El resto sí pasó: Pest del test nuevo `6 passed (26 assertions)` (tres motores, sin skipped).

Opciones (decide el arquitecto; no edité el test ni usé --no-verify):
 a) Cambiar el archivo de aceptación a la forma que Pint deja estable (con el `use`) y actualizar el sha.
 b) Autorizar `git commit --amend --no-verify` para conservar el sha 58aa92f2….
No se ejecutaron el resto de verificaciones (vecinos, Final) por depender del sha.
