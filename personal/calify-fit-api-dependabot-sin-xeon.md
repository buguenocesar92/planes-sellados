# calify-fit-api: dependabot fuera del Xeon (2-dic)

- PR #53 https://github.com/buguenocesar92/calify-fit-api/pull/53 (bugfix/claude-dependabot-sin-xeon → develop), head 5ad8c9e.
- Qué: se quita el atajo de dependabot de los 10 runs-on (ci, imagen, preview, supply-chain) y se corrigen sus comentarios; `tools/security/check-workflow-runners.sh` (+ test) cableado en `check-workflow-policy.sh`; la constante `RUNNER_CI_XEON_O_GITHUB` de `tests/Pest.php` deja de exigir el atajo.
- Rondas: (1) MiniMax construyó; (2) Codex: el detector solo miraba valores con self-hosted/xeon → lista permitida incondicional y multilínea real; (3) Codex: solo `ubuntu-24.04` exacto (mi instrucción anterior decía ubuntu-*; error mío); Codex APROBADO provisional y Claude (opus) confirmó APROBADO.
- Codex hizo un re-plan automático en la ronda 2 (plan v2 = solo lo pendiente); no es zona sensible y se conservó lo hecho.
- CI 7 pass + 2 skipping, headRefOid = HEAD. Control manual OK. main no tiene apariciones que falten en develop: el release lo arregla.
- Pendiente: merge (coordinador). cotizador #19 heredará este detector endurecido.
