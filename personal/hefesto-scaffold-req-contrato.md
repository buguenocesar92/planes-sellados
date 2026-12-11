# hefesto-scaffold · R1 `req-contrato` — APROBADO (26/27-nov-2026)

Worktree `/home/cesar/ai-worktrees/hefesto-req-contrato`, rama `feature/req-contrato` (local, sin push).
Arquitecto y revisor: Opus 5.5. Constructor: sonnet headless. `revisar` salida 0, ronda 1.

## Commits
- 0880753 plan R1 + tests de aceptación (arquitecto, antes de sellar)
- f929d67 contrato `schemas/modulos/requerimiento.tsp` + dorado `requerimiento.machine.json`
- 02a6cc2 motor `schemas/typespec/scripts/modulos.mjs`
- c93e8be comandos `./scaffold schema:compile` / `schema:verify` (`--json`, `--modulos`)
- fa01586 CI instala `schemas/typespec` y corre `test:statemachine`

## Verificación
Contratos `# pass 44 / # fail 0` (27 casos de conformidad propios + evaluador de referencia validado con los 21
oficiales); Pest `ComandoSchemaTest` 8/8; `tests/Generador` sin fallos; PHPStan nivel 8 (acotado) OK; Pint OK;
`schema:verify --json` ok; red-team-fuzzer 0; universal-pattern-detector 1 BAJO en test de aceptación.

## Pendientes
- Dependencia: `feature/sm-contrato` no está en ninguna rama remota (ni develop). Al llegar a develop: rebase,
  re-verificar y PR con CI verde estricto.
- No bloqueantes del revisor: `htmlspecialchars` en errores de terminal (usar `OutputFormatter::escape`, también en
  `ComandoArquitecto`); el campo `error` del script no se muestra sin `--json`; warnings de Pest por falta de `.env`.
- Decoradores `@modulo/@ui/...` al `.tsp` cuando `md-contrato` publique la librería.
