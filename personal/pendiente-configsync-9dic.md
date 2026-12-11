# Pendiente configsync — cerrado 2026-12-09

Repo: `~/Dev/personal/configsync` · rama `plan/configsync-w2-2026-10-20` (sin cambiar)
Estado final: working tree limpio, 5 commits locales, **nada publicado** (sin push, PR ni merge).

## Bloques de trabajo que traía el checkout (13 ficheros sin commitear)

1. **Validación de formato de `manifest.conf` y `denylist.conf`** — función nueva
   `cs_manifest_validar` en `lib/manifest.sh`, llamada desde `bin/configsync` antes de
   `status|push|pull|sync`, con código de salida **7** (distinto del 4 de la lista negra).
   Test nuevo `tests/test_manifest_validar.sh`.
2. **Ciclo de restore con datos sintéticos** — `tests/test_restore.sh` (pull → snapshot →
   copia del peer → archivo roto → restore; con `$HOME` temporal y peer simulado).
3. **Endurecimiento del gate de CI** — `.github/workflows/ci.yml` sube `shellcheck` de
   `-S error` a `-S style` en producción y `-S warning` en los tests, añade `bash -n` sobre
   binarios y hooks y `gitleaks detect` sobre el historial; `.gitleaks.toml` nuevo
   (excepciones por archivo, no por valor).
4. **Aserciones que midan el código y no el ambiente** — `assert_exit` en vez de
   `[[ -f x ]]; echo $?` (shellcheck SC2319), `unset ANTHROPIC_MODEL` en el test del
   lanzador (Claude Code la define y hacía fallar el test en escritorio y pasar en CI) y
   `export VAR=$(...)` partido en dos pasos.

## Qué se completó

- El checkout tenía una **versión anterior** del bloque 4: la suite estaba en rojo
  (`no fija modelo: se usan los de Anthropic`, esperado 1, obtenido 0). Se trajeron los
  cuatro ficheros con la versión final ya commiteada en el worktree
  `~/ai-worktrees/configsync-w2` (rama `feature/validar-manifiesto-y-gate-ci`, commits
  `8fa69d4`…`460ba8d`) y se corrigió la redacción del README ("cuatro puertas" → cinco:
  suite, shellcheck style, shellcheck warning, `bash -n`, gitleaks).
- Todo quedó commiteado **por bloques**, en la rama que ya tenía el repo.

## Commits (locales, sin publicar)

| hash | mensaje |
|---|---|
| `a6f666e` | feat(manifest): validar el formato de manifest.conf y denylist.conf antes de transferir |
| `e00a282` | test: cubrir el ciclo completo de restore con datos sinteticos |
| `d832192` | ci: endurecer las puertas del gate |
| `a9dfed4` | fix(tests): que las aserciones midan el codigo y no el ambiente |
| `ecf1fa7` | docs: documentar el codigo 7, las puertas del CI y el ciclo de restore |

## Evidencia

- `bash tests/run.sh` → **"Todo verde."** (suite completa, antes en rojo por el bloque 4).
- `shellcheck -S style -x -e SC2034 bin/* lib/*.sh hooks/*.sh systemd/install.sh` → rc 0.
- `shellcheck -S warning -x tests/*.sh` → rc 0.
- `bash -n` sobre binarios y `hooks/guard-contexto.sh` → OK.
- `gitleaks detect --source . --no-banner --redact` → **no leaks found** (114 commits).

## Fuera de alcance / pendientes

- **Duplicación**: la rama `feature/validar-manifiesto-y-gate-ci` (worktree
  `~/ai-worktrees/configsync-w2`) ya lleva el mismo trabajo en 7 commits. La rama de este
  checkout quedó con una copia equivalente; no se fusionó ni se publicó nada.
- Push, PR, merge, release: **no** (fuera del encargo).
- El script `bin/claude-openrouter` sigue cargando la librería por ruta de tiempo de
  ejecución con su `disable=SC1090`: no se tocó.
