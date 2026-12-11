# hefesto-laravel-ui: ci-xeon-runner (2026-11-30)

- **Qué:** el único `runs-on` de `.github/workflows/ci.yml` pasa del runner de GitHub al patrón de hefesto-scaffold
  (variable de repo `RUNNER_CI=xeon`, ya existente; un PR de fork cae al runner de GitHub). Entrada en el CHANGELOG.
- **Por qué:** GitHub no arranca los jobs de esta cuenta por facturación; el repo no tenía CI desde el 4-nov.
- **Rama / PR:** `feature/ci-xeon-runner-20261130`, commit `f303a9d`, PR #11 a `develop`.
- **Construyó:** constructor alternativo en Haiku (MiniMax sin saldo). **Revisó:** Claude (Copilot y Codex sin cuota),
  aprobado en la ronda 3; las rondas 1 y 2 fueron compuertas mecánicas (faltaban `verificar.sh` y los dos escáneres).
- **Verificado:** comando de aceptación del plan (`ok`), diff de solo dos archivos, `red-team-fuzzer` y
  `universal-pattern-detector` sin hallazgos.
- **Sin verificar:** que el job corra en el Xeon. Depende de que la instancia personal del runner tenga slot y de que
  el repo esté en su `CI_REPOS`. Tampoco se revisó la configuración del runner (efímero, alcance por repo).
