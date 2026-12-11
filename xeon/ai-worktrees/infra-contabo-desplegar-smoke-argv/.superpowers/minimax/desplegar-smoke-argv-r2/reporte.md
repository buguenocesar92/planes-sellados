# Reporte desplegar-smoke-argv-r2
Las 4 tareas ya estaban en commits posteriores a 8b13d6d (e01b2ed, 30d8cff, f578710, 98f14cb, + 2c4b461, c161262, e614eb1). No se reescribió nada.
Procedimiento r2: base de los archivos de implementación -> rojo (--rojo) -> `git checkout HEAD --` -> verde con el mismo comando.
- T1: rojo exit=1 (3 tests "smoke.cmd es argv"); verde isla-desplegar*/hefesto-desplegar/hefesto-esquemas exit=0 (incluye el rojo 12).
- T2: rojo exit=1 (3 tests "tablero: smoke.cmd es argv"); verde exit=0.
- T3: rojo exit=1 (2 tests "no hay SQL libre"); verde exit=0; grep REGEX_CONSULTA vacío, exit=0.
- T4: verde exit=0. Final: shellcheck, red-team-fuzzer (0 hallazgos), universal-pattern-detector exit=0 (solo una sugerencia de patrón, no hallazgo).
Pendiente para el CI del PR: suite bats completa, yamllint, ansible-lint, make shellcheck/secretos, gh pr checks (lo corre el arquitecto). Sin commits nuevos; git status limpio.
