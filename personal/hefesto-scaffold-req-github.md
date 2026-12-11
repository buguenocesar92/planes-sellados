# hefesto-scaffold — carril R4 `req-github` (puente GitHub del módulo de requerimientos)

Fecha: 2026-11-27 · Rama local `feature/req-github` (sale de `feature/req-nucleo`) · Worktree `~/ai-worktrees/hefesto-req-github`
Sin push, sin PR, sin CI (slots reservados para seguridad-graneros).

## Veredicto

`claude-arquitecto.sh revisar req-github` → **salida 0, APROBADO** (Opus), en la ronda 2. Ronda 1: CAMBIOS por IDOR
entre tenants (dos tenants con el mismo `sistema_destino` y el mismo código compartían rama) y por una
`TransicionRechazada` que cortaba el comando. Las dos quedaron corregidas, cada una con su test.

## Commits

| Commit | Qué |
|---|---|
| fc4266e | Plan v1 |
| ff1ba2d | Plan v2: los Http::fake se apilan, así que el test del 401 se partió en dos; una exclusión de PHPStan para la config del preset |
| d165a2a | Config `github`, `RepoGitHub`, `ReposPermitidos`, `ClienteGitHub` (host fijo, sin redirecciones), soporte de tests |
| c52b029 | `GitHubBridgeService` (rama `feat/req-…`, doc + `.tsp`), listener y job `AbrirRamaRequerimiento` |
| 73d8409 | `SincronizadorDeTrazas`, job `SincronizarTraza`, comando `requerimientos:sincronizar-trazas` (cada 15 min) |
| 8bb96b9 | Webhook `POST /requerimientos/webhooks/github` (HMAC, 503/413/401/400, throttle, sin grupo web) |
| 8263490 | Workflow de ejemplo `stubs/github/workflows/requerimiento-en-pr.yml` + README |
| e79b493 | Fix: `RamaOcupada`, para que una rama no se comparta entre requerimientos de dos tenants |
| 2f8aa5c | Fix: una transición rechazada no corta la sincronización |

## Verificación (`verificacion.txt`, con código de salida)

- Pest del módulo (MariaDB 11 desechable): `Tests: 100 passed (383 assertions)`. Antes eran 38.
- `LosTestsDelGeneradorNoViajanTest`: 6 passed.
- PHPStan nivel 8 del módulo: `[OK] No errors`, sin ignores ni baseline nuevo.
- Pint `--test`: passed.
- `red-team-fuzzer .`: 0 ALTO / 0 MEDIO. `universal-pattern-detector --with-semgrep .`: 0 ALTO / 0 MEDIO y 10 BAJO de estilo.
- Contenedores de test bajados.

## Pendientes y deudas (no bloquean)

- El despliegue no comprueba la rama base del PR, porque `prsDeRama()` no trae `base.ref`. Un PR de la rama mergeado a
  otra base también despliega.
- `--lote` no encuentra trazas de requerimientos que ya están en `desplegado_auditado`. Si el lote de producción llega
  después del merge, no se guarda.
- `especificacion_json` y `borrador_tsp` viajan a GitHub sin filtro de PII. Solo `descripcion_original` está
  protegida. Conviene que el gatekeeper (R3) garantice que esos campos ya vienen anonimizados.
- `RamaOcupada` dentro del job se reintenta hasta agotar los 3 intentos. Falla de forma visible y sin efectos.
- Fuera de este carril: R5 (Filament) también sale de `feature/req-nucleo`, y al integrar habrá que unir ambas ramas
  en `RequerimientosServiceProvider.php`.
- DeepSeek no criticó el plan: su freno de secretos se activó con el token falso de los tests.
