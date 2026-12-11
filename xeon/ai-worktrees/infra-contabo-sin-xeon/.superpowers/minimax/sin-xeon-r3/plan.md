# Plan: sin-xeon-r3 (infra-contabo): evidencia y revisión del CI en ubuntu-24.04 hospedado con «CI listo» (PR #94)

Entidad: **Hefesto** (org `Hefesto-spa`), repo `Hefesto-spa/infra-contabo`, rama `bugfix/ci-sin-xeon`, worktree
`/home/cesar/ai-worktrees/infra-contabo-sin-xeon`. El repo no tiene `develop`: el PR #94 va a `main`.
Base de sellado: `bec4ed05e5eff6b393899af3b766e1c2b940afb7` (= `git merge-base origin/main HEAD`, medido el 10-dic).
Cabeza construida: `1a7e9b34bd4cacf93f1f758c9bf4c70612bf5fd4` (dos commits: `e369986` y `1a7e9b3`).

## Modo r3: nadie construye

El diff ya está escrito y commiteado (diff escrito por Claude sonnet en la ronda `sin-xeon`, 6-dic; la identidad git de los commits es la de César, lo comprueba el paso 6 final). En r3 **no se lanza ningún
constructor** (ni `minimax-construye.sh` ni un subagente implementador) y **no se crea ningún commit**. El ARQUITECTO
(Claude) solo:
1. registra la evidencia de cada tarea y las finales con `verificar.sh sin-xeon-r3 …`;
2. corre `ARQ_REPLAN_AUTO=0 ARQUITECTO_CADENA=claude bash $S/claude-arquitecto.sh revisar sin-xeon-r3` (solo Claude revisa; no se usa
   Copilot, Codex, Gemini/agy, DeepSeek ni MiniMax en este carril, orden de César del 10-dic, transmitida por el orquestador en
   `/tmp/claude-1000/s/077576683779/scratchpad/brief-carril.md`: «solo Claude Opus + modelos baratos»; crítica y revisión
   solo con Claude). El informe de cierre dice explícitamente: «revisión solo de Claude, sin otra casa, por orden de
   César (10-dic)», para que el merge a `main` no se decida creyendo que hubo revisión externa.

Por qué r3 y no r2: el slug `sin-xeon` tiene un bloque abierto en `verificacion.txt` (una final se cortó el 6-dic), y
`sin-xeon-r2` nunca se selló (8 objeciones de Opus, abajo). r3 rehace la evidencia desde cero con un `verificacion.txt`
nuevo; los dos anteriores no se tocan.

## Datos de cliente: no

## Diagnóstico (medido el 10-dic sobre `1a7e9b34`, no sobre el worktree al sellar)

**Al sellar, el worktree está a propósito en detached sobre la base `bec4ed05`** (`sellar` fija como base el HEAD).
Un crítico que lo mire en ese momento ve `ci.yml` viejo y sin `tests/ci-sin-xeon.bats`: es esperado. Todo lo de abajo
describe el commit `1a7e9b34`; el paso 0 de la Tarea 1 vuelve a él antes de verificar nada.

- `git -C /home/cesar/ai-worktrees/infra-contabo-sin-xeon diff --stat bec4ed05 1a7e9b34` →
  `.github/workflows/ci.yml` (+27/−22), `tests/ci-sin-xeon.bats` (nuevo, 82 líneas), `tests/runners-ci.bats` (+34/−25).
- `ci.yml:44` job `bats`, `:155` job `lint`, `:183` job `secretos`, `:212` job `ci-listo` (`name: CI listo`): los
  cuatro con `runs-on: ubuntu-24.04`; no queda `RUNNER_CI`, `xeon-ci` ni `self-hosted` en `.github`.
- `ci-listo` lleva `if: always()`, `needs: [bats, lint, secretos]`, `permissions: {}`, `timeout-minutes: 5` y un paso que
  falla si algún resultado no es `success` ni `skipped`.
- `tests/ci-sin-xeon.bats` (5 tests) prueba lo anterior; `tests/runners-ci.bats` pasa de exigir el conmutador
  `RUNNER_CI` a exigir `ubuntu-24.04` fijo o `[self-hosted, isla-<slug>]` literal.
- PR #94 (`gh pr view 94 -R Hefesto-spa/infra-contabo`): OPEN, cabeza `1a7e9b34…`, checks `Tests (bats)`,
  `Lint (yamllint, ansible-lint, shellcheck)`, `Secretos (gitleaks)` y `CI listo` en SUCCESS.
- Evidencia de rojo (ya no reproducible sobre código cambiado): `.superpowers/minimax/sin-xeon/verificacion.txt`
  (`tarea=1 rojo=1 exit=1`, `tarea=2 rojo=1 exit=1`). Ese archivo es de solo lectura y no se toca.
- Herramientas presentes: `~/bin/carga-segura`, `red-team-fuzzer`, `universal-pattern-detector`, `actionlint`,
  `gitleaks`, `bats`, `yamllint`, `yq` (`command -v`, 10-dic).

### Objeciones de Opus a r2 (`sin-xeon-r2/critica-plan.md`) y cómo las resuelve r3

1. «Cita una sección "Retomar" que no existe»: r3 no tiene referencias cruzadas a secciones; los pasos de «Modo r3» y
   cada tarea son autosuficientes.
2. «Se contradice sobre quién construye»: r3 dice en un solo lugar que nadie construye (sección «Modo r3») y no vuelve a
   nombrar un constructor.
3. «La revisión con Copilot cuenta 2 no tiene comando ni criterio»: se elimina Copilot. La revisión es
   `revisar` con `ARQUITECTO_CADENA=claude`; criterio: salida 0 = APROBADO, salida 2 = CAMBIOS (se escribe un r4 y no
   se edita nada aquí).
4. «Las finales lentas no traen timeout»: cada final con `carga-segura` se lanza en segundo plano (`run_in_background`)
   con timeout de 7 200 000 ms, de a una; nunca dos `verificar.sh` en paralelo.
5. «universal-pattern-detector no analiza nada»: queda anotado en la Tarea final que ese paso es trámite del flujo y
   no cubre YAML ni bats; la cobertura real la dan `actionlint` (con shellcheck sobre los `run:`), `yamllint` y los bats.
6. «Texto de otro repo (arcop)»: r3 no lo contiene.
7. «El empuje no está acotado»: en r3 **no se empuja nada**. La cabeza del PR ya es `1a7e9b34…`; la Tarea final lo
   comprueba. Si no coincide, se para y se reporta.
8. «El paso 0 no comprueba que funcionó»: la Tarea 1 comprueba rama y SHA completos, y la línea remota usa
   `--sha 1a7e9b34bd4cacf93f1f758c9bf4c70612bf5fd4` para no depender del estado del worktree.

### Evidencia de rojo

`comprobar-entrega.sh` (`:35`, `:110-129`) solo exige que el último bloque `rojo=0` de cada par (tarea, comando) haya
salido 0; no exige bloques `--rojo`. r3 acepta solo verde porque el código ya está construido y el rojo quedó
registrado en `sin-xeon/verificacion.txt` (`tarea=1 rojo=1 exit=1`, `tarea=2 rojo=1 exit=1`); reproducirlo exigiría un
worktree temporal más, sin aportar evidencia nueva.

### Objeciones de Opus a r3 (ronda 1) y respuesta

1-2. Worktree en la base al criticar: esperado durante `sellar`; se agregó la nota del Diagnóstico y el paso 0 con
   `git switch` (si falla, se para). Se mantiene la comprobación de rama porque el `switch` debe haber funcionado.
3. Rojo: resuelto en «Evidencia de rojo».

### Objeciones de Opus a r3 (ronda 2) y respuesta

1-2. Salidas de `revisar` (6, 1, 3 y la 2 mecánica): documentadas tras el comando `revisar`.
3. Paso 7 en segundo plano y con `--timeout 5400`.
4. `jq` y `gh` en la precondición.
5. Cierre con informe y `avisar-telegram` si sale 0.
Menor: se mantiene `git switch` (parar si falla es lo deseado).

### Objeciones de Opus a r3 (ronda 3) y respuesta

1. La precondición ya no nombra los escáneres; solo cuentan los bloques de los pasos 4 y 5.
2. Paso 6 comprueba también autor y committer (medido el 10-dic: 0 coincidencias).

### Objeciones de Opus a r3 (ronda 4) y respuesta

1. `ARQ_REPLAN_AUTO=0` en `revisar`.
2. Paso 8: regla por `bucket`, con el JSON en la evidencia.
3. Ruta fija de `bloqueo.md` y su efecto.
4. Salida 6 con un solo reintento.
5. Fuente de la orden «solo Claude» citada y anotada en el informe.
4. Umbral `-ge 15`: ahora `= 15` (conteo medido con `bats --count`).
5. Código 8 de `gh pr checks`: documentado en la Tarea final.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es configuración de CI y un job agregador nativo de GitHub Actions
  (`needs` + `if: always()`); no hay código de aplicación ni tres casos que lo justifiquen.

## Reglas para quien ejecuta (el ARQUITECTO)

- `bloqueo.md` va en `/home/cesar/ai-worktrees/infra-contabo-sin-xeon/.superpowers/minimax/sin-xeon-r3/bloqueo.md`.
  Escribirlo termina el carril: no se corre `revisar`; se reporta y, si hace falta, un r4.

- Todo comando lleva `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.
- Prohibido: editar archivos versionados, commits, push, merge, tags, `reset`, `rebase`, `stash`, `--no-verify`,
  `*_OMITIR`, `SKIP_PREPUSH_TESTS`, `CARGA_MAX_*`, Docker, `sops -d`, leer `.env` o claves, correr playbooks o `make`
  contra un servidor, editar `verificacion.txt` a mano.
- Si un comando de verificación da un resultado contradictorio con este plan, parar, escribir `bloqueo.md` con la
  salida y reportar; no adaptar el comando.
- Sin merge: el PR va a `main` y este carril no toca `main`. Queda abierto con CI verde para que César decida.

## Tarea 1: estado del worktree y tests de ci.yml (commit `e369986`)

**Pasos**
0. Sin `verificar.sh` y permitido explícitamente (excepción a la lista de prohibidos): volver a la rama tras el sellado,
   `git -C /home/cesar/ai-worktrees/infra-contabo-sin-xeon switch bugfix/ci-sin-xeon`. Si falla (rama tomada en otro
   worktree, por ejemplo), parar y escribir `bloqueo.md`; no forzar.
1. Comprobar rama, SHA completo y árbol limpio.
2. Correr los bats que leen `ci.yml` y los linters de workflows.

**Tests de aceptación** (regresión; hoy verdes): `tests/ci-sin-xeon.bats` (5 tests: sin `RUNNER_CI`/`xeon-ci`/
`self-hosted` en `.github`; todo job en `ubuntu-24.04`; único `if` de job = `ci-listo: always()`; `CI listo` espera
exactamente a `bats, lint, secretos`; el paso pasa con `success`/`skipped` y falla con `failure`/`cancelled`) y
`tests/ci-tests-reales.bats`. Salida esperada: todos `ok`, ningún `not ok`.

**Verificación** (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r3 1 'test "$(git branch --show-current)" = bugfix/ci-sin-xeon && test "$(git rev-parse HEAD)" = 1a7e9b34bd4cacf93f1f758c9bf4c70612bf5fd4 && test -z "$(git status --porcelain --untracked-files=no)"'`
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r3 1 'bats tests/ci-sin-xeon.bats tests/ci-tests-reales.bats && actionlint && yamllint -s .github'`

**Commit:** ninguno (ya construido en `e369986`).

## Tarea 2: política de runners (commit `1a7e9b3`)

**Pasos**
1. Correr `runners-ci.bats` junto a los otros dos y exigir 0 `not ok`, exactamente 15 `ok` (`bats --count` en
   `1a7e9b34`: 5 + 5 + 5), ningún `# skip`.
2. Comprobar el alcance: exactamente 2 commits y 3 archivos desde la base.

**Tests de aceptación** (regresión; hoy verdes): `tests/runners-ci.bats` (política: todo job en `ubuntu-24.04` o isla
literal; el fixture rechaza `ubuntu-latest`, el conmutador, `xeon-ci` e `isla-${{ vars.ISLA }}`; los 4 jobs de `ci.yml`
en `ubuntu-24.04`; yq fijado; ningún `runs-on` depende del actor).

**Verificación** (código 0):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r3 2 'o="$(bats tests/runners-ci.bats tests/ci-sin-xeon.bats tests/ci-tests-reales.bats 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && test "$(printf "%s\n" "$o" | grep -c "^not ok")" = 0 && test "$(printf "%s\n" "$o" | grep -c "^ok")" = 15 && ! printf "%s\n" "$o" | grep -q "# skip" && test -z "$(git grep -nE "RUNNER_CI|xeon-ci" -- .github)"'`
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r3 2 'test "$(git rev-list --count bec4ed05e5eff6b393899af3b766e1c2b940afb7..HEAD)" = 2 && test "$(git diff --name-only bec4ed05e5eff6b393899af3b766e1c2b940afb7 HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/ci-sin-xeon.bats tests/runners-ci.bats "'`

**Commit:** ninguno (ya construido en `1a7e9b3`).

## Tarea final

De a una y en orden; las de los pasos 3, 4, 5 y 7 en segundo plano (`run_in_background`) con timeout 7 200 000 ms, nunca en primer plano. Cada una con
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon-r3 final '<cmd>'`, salida esperada 0:
1. Precondición: `command -v actionlint && command -v gitleaks && command -v bats && command -v yamllint && command -v yq && python3 -I -c "import yaml" && test -x "$HOME/bin/carga-segura" && command -v jq && command -v gh`
2. `actionlint && yamllint -s .`
3. `~/bin/carga-segura sin-xeon-r3-bats -- bats tests/runners-ci.bats tests/ci-sin-xeon.bats tests/ci-tests-reales.bats` (la suite completa `make test` usa `docker compose` y corre en GitHub, línea 7).
4. `~/bin/carga-segura sin-xeon-r3-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura sin-xeon-r3-upd -- universal-pattern-detector --with-semgrep .` (trámite del flujo: en este repo no analiza YAML ni bats; la cobertura real del diff son los pasos 2, 3 y 7).
6. `gitleaks git --redact --config .gitleaks.toml --log-opts="bec4ed05e5eff6b393899af3b766e1c2b940afb7..HEAD" . && test "$(git log --format=%B bec4ed05e5eff6b393899af3b766e1c2b940afb7..HEAD | grep -ciE "co-authored|anthropic|no-verify")" = 0 && test "$(git log --format=%an%x7c%ae%x7c%cn%x7c%ce bec4ed05e5eff6b393899af3b766e1c2b940afb7..HEAD | grep -ciE "claude|anthropic")" = 0` (si falla, parar y `bloqueo.md`: está prohibido reescribir commits)
7. Remoto (PR #94 ya abierto, sin empujar nada): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/infra-contabo --sha 1a7e9b34bd4cacf93f1f758c9bf4c70612bf5fd4 --intervalo 120 --timeout 5400`
8. Cabeza del PR y check «CI listo»: `gh pr checks 94 -R Hefesto-spa/infra-contabo --json name,bucket; test "$(gh pr view 94 -R Hefesto-spa/infra-contabo --json headRefOid --jq .headRefOid)" = 1a7e9b34bd4cacf93f1f758c9bf4c70612bf5fd4 && gh pr checks 94 -R Hefesto-spa/infra-contabo --json name,bucket | jq -e "[.[] | select(.name == \"CI listo\")] | length == 1 and all(.bucket == \"pass\")"`

La regla de escáneres de la compuerta solo se cumple con los bloques de los pasos 4 y 5 (la precondición ya no nombra los escáneres). Si faltan, esos pasos fallan con 127.

Si el paso 8 sale distinto de 0, leer el JSON del bloque. Si algún `bucket` es `pending`, repetir los pasos 7 y 8 con
la misma cadena exacta, una sola vez. Si es `fail` o `cancel`, o vuelve a salir pendiente, parar y escribir `bloqueo.md`.

Antes de `revisar`, comprobar `test "$(git -C /home/cesar/ai-worktrees/infra-contabo-sin-xeon rev-parse HEAD)" = 1a7e9b34bd4cacf93f1f758c9bf4c70612bf5fd4`; si no coincide, parar.

Luego: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; ARQ_REPLAN_AUTO=0 ARQUITECTO_CADENA=claude bash "$S/claude-arquitecto.sh" revisar sin-xeon-r3` (sin re-plan automático: una salida 2 del modelo deja el plan sellado intacto).

Salidas de `revisar`:
- **0 (APROBADO):** escribir el informe `~/Dev/reports/personal/infra-contabo-sin-xeon-r3.md` (diff `bec4ed05..1a7e9b34`,
  SHA, checks del PR #94, que el PR sigue abierto y sin merge porque va a `main`) y correr
  `avisar-telegram "infra-contabo: sin-xeon-r3 aprobado"` (solo estado y nombres).
- **2:** leer `.superpowers/minimax/sin-xeon-r3/revision-<N>.md`. Si empieza con `# Revisión N — compuertas mecánicas`,
  repetir solo los `verificar.sh` que nombra, con la misma cadena exacta, y volver a correr `revisar`. Solo una salida 2
  con veredicto de modelo lleva a un r4 con plan propio.
- **6:** no cambiar `ARQUITECTO_CADENA` (solo Claude); esperar `ARQ_ENFRIAMIENTO_MIN` (30 min por defecto) y repetir
  una sola vez; si vuelve a salir 6, parar y reportar con `claude-arquitecto.sh estado sin-xeon-r3`.
- **1, 3 u otra:** parar y reportar con la salida.

## Fuera de alcance

- Cualquier cambio de código: el diff es el de `1a7e9b3`. Una objeción de la revisión va a un r4 con plan propio.
- Merge a `main` y el ruleset de la org (deciden César/Brain).
- Deuda conocida: que `ci-sin-xeon.bats` revise también `if` de paso, y alinear la regex `isla-…` de `runners-ci.bats`
  con `^[a-z][a-z0-9]{2,19}$` de `roles/islas` (no hay hoy ningún job de despliegue self-hosted en este repo).
- Roles, playbooks, inventario, `group_vars`, `wireguard/`, scripts, `*.sops.yaml`, secretos, `Makefile`, docs.
- Los slugs `sin-xeon` y `sin-xeon-r2` y sus `verificacion.txt`.

PLAN_LISTO
