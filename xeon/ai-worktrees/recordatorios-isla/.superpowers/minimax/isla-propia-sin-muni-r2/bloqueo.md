# Bloqueo parcial: red-team-fuzzer sale con exit 1

`verificar.sh … final 'red-team-fuzzer --base origin/develop .'` → exit 1, 2 hallazgos ALTO `EXEC_VARIABLE`:

- `tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php:98`: `shell_exec('sh -c '.escapeshellarg(...).' 2>&1')`
- `tests/Unit/DockerComposeDesarrolloTest.php:138`: `exec(sprintf('php %s %s %s %s 2>&1', escapeshellarg(...), escapeshellarg(...), '8197', '3417'), ...)`

Ambas líneas son idénticas en origin/develop (:104 y :138); este commit no las introduce, solo las pone en el alcance del diff porque toca esos archivos. Son código de test, con `escapeshellarg` y literales, sin input de usuario: falso positivo. No las reescribí por estar fuera de alcance del plan; decide el arquitecto (aceptarlas o pedir `Process::run`).
Resto de verificaciones finales: universal-pattern-detector exit 0, árbol limpio + git grep exit 0.
