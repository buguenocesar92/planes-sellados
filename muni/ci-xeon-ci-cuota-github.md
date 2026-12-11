# ci-xeon: CI dinámico GitHub primero → Xeon (2026-11-12)

**Estado:** activo desde 2026-11-12 08:54 (-03). Timer `ci-xeon-cuota.timer` cada 5 min → `cuota-github.sh`.

## Qué hace
- Modo `github`: los repos privados de `muni-graneros` que sirve el despachador corren en `ubuntu-latest` (sin `RUNNER_CI`) y gastan los 2000 min gratis del mes.
- Al primer job rechazado por cuota (failure, sin runner, sin steps, anotación «spending limit»): pone `RUNNER_CI=xeon` en los gestionados y relanza los runs rechazados. Solo relanza si la variable quedó puesta.
- El día 1 (UTC) vuelve a GitHub.
- Lista gestionada = privados ∩ `CI_REPOS` del despachador en marcha − `CUOTA_EXCLUIR`. Con cero repos no hace nada.

## Evidencia
- Slugs `ci-cuota-github` (APROBADO ronda 11, Codex) y `ci-cuota-endurecer` (APROBADO ronda 3, Codex). 51 tests bats, shellcheck, red-team-fuzzer en verde.
- Auditoría y prueba en seco contra la API real (solo GET): la detección casa con 6 rechazos reales de sep/oct; 0 falsos positivos en 569 jobs de 7 días.
- Primer ciclo: `modo=github repos=23 runs_cuota=0`; verificado por API: 0 de 23 repos conservan `RUNNER_CI`.

## Cambios en la máquina
- `systemctl --user set-environment CI_REPOS=…` ampliado de 9 a 29 repos (los 9 de la otra sesión primero, en su orden) y despachador reiniciado. No persiste a un reinicio del host (vuelve el default de `config.sh`).
- Archivos traídos al checkout vivo como no versionados (rama `feature/claude-ci-cuota-github`, worktree en /tmp/ai-worktrees): `cuota-github.sh`, `instalar-cuota.sh`, `CUOTA-GITHUB.md`, 4 tests. Antes de integrar la rama hay que borrarlos del checkout.

## Pendientes conocidos
- Al ritmo actual (~750 min/día) los 2000 min duran 2–3 días al mes.
- `mes` se guarda después de `modo` (si el proceso muere en medio, el ciclo siguiente lo toma por mes nuevo); fallos de API en la detección no dejan mensaje en el journal; tanda >150 rechazos puede agotar el timeout de 240 s; ventana fija de 90 min.
- Sin review de cierre de rama (/code-review, /security-review) ni integración a develop.

## Rollback
`systemctl --user disable --now ci-xeon-cuota.timer`; `gh variable set RUNNER_CI --body xeon` en los 21 repos que la tenían (todos los gestionados menos `venta-puestos` y `laravel-muni-acceso`); restaurar `CI_REPOS` a los 9 y reiniciar el despachador; borrar `~/.local/state/ci-xeon/cuota-github`.
