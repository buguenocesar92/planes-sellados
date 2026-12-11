# Plan r2 — checker canónico robusto: la suite audita el candidato, rojo registrado y re-plan de las tareas 3-4

Slug: `checker-canonico-robusto-r2` · Repo: `/home/cesar/ai-worktrees/scaffold-checker-canónico`
(Hefesto-spa/hefesto-scaffold) · Rama: `fix/checker-canonico-robusto` · Arquitecto: Opus (carril c17, 10-dic-2026).

## Datos de cliente: no

## Diagnóstico

Medido hoy sobre `HEAD` (`7453387d`, 8 commits sobre `origin/develop`, 0 detrás; sin push ni PR):

- `revision-2.md` del slug `checker-canonico-robusto` (Opus, CAMBIOS) pide tres cosas, que este plan resuelve:
  1. **La suite no audita el candidato.** `tools/security/check-workflow-policy.test.sh:15` lee la raíz auditada de
     `$2` (`repo="${2:-$base}"`), pero `.github/workflows/ci.yml` (job `politica`, paso «Auditar los workflows del
     candidato…», bucle `for suite in …`) la llama con **un** argumento: `bash "base/tools/security/$suite" candidato`.
     La comprobación final de la suite (`check-workflow-policy.test.sh:686`, `esperar_en "$repo" "$declaracion_base" 0 …`)
     audita entonces la base y no el PR. La suite canónica (`check-workflow-policy.canonico.test.sh`) sí usa `$1`.
     → Tarea 1.
  2. **Falta el rojo de la Tarea 2 original.** Todas las marcas de `checker-canonico-robusto/verificacion.txt` tienen
     `rojo=0`. → Tarea 2 (solo evidencia, sin commit).
  3. **Trabajo fuera del plan sellado sin re-plan:** las marcas `tarea=3` y `tarea=4` (commits `f0606eae`,
     `eb41e861`, `c47d1e14`) y el reemplazo del `if:` del job `politica` por una comprobación dentro del paso.
     → sección «Re-plan v2» de abajo: el arquitecto los **acepta** con criterio y salida esperada.

## Re-plan v2 (aceptación del arquitecto de lo construido fuera del plan r1)

Se aceptan, como parte del alcance, con estos criterios (verificados por los comandos de la Tarea final):

- **Pin del sha256 del checker** (`tools/security/check-workflow-policy.sha256`) y **suite canónica**
  (`tools/security/check-workflow-policy.canonico.test.sh`): la suite compara el pin de la **base** con el checker
  del **candidato** (`canonico.test.sh:30-42`). Mecanismo: para cambiar el checker hace falta un **PR 1** que cambie
  solo el pin (pasa) y después un **PR 2** con el checker. La ventana entre la fusión del PR 1 y la del PR 2 (en la
  que **todo** PR a `develop` fallaría porque la base pide un checker que aún no está) **se cierra en la Tarea 3**
  (crítica ronda 3, objeción 1): la suite canónica acepta el checker del candidato si su sha256 es el del pin de la
  base **o** el del checker de la base. Un PR sigue sin poder meter un checker arbitrario: el hash tiene que estar
  fijado en la base (pin) o ser el checker que la base ya ejecuta. Criterio:
  `bash tools/security/check-workflow-policy.canonico.test.sh` sale 0 sobre `HEAD` y los tres casos de la Tarea 3.
- **Sección `[jobs]` y regla del agregador:** «CI listo» espera a todos los jobs del workflow y **ningún** job
  lleva `if:` ni `continue-on-error` (el agregador acepta `skipped`: un job que se salta se lleva la puerta).
  Criterio: `bash tools/security/check-workflow-policy.canonico.test.sh` sale 0 con
  `CHECK_WORKFLOW_POLICY_CANONICO_TEST_OK` (sus casos del agregador están en `canonico.test.sh:159-208`; la suite de
  fixtures no los tiene).
- **Reemplazo del `if: github.repository == …` del job `politica`** por la guarda dentro del paso
  («si la base no trae `tools/security/check-workflow-policy.sh`, `::notice::` y salida 0»). Es consecuencia
  directa de la regla anterior (un `if:` de job haría `skipped` y el agregador lo aceptaría). Efecto aceptado:
  en una app que llama a `ci.yml` y **trae** su copia del checker, el job audita los workflows de la app con el
  checker de **su** base y su resultado cuenta para «CI listo» de la app — es coherente con «cada repo audita el
  suyo». Una app sin el checker pasa con el aviso. Riesgo anotado para el carril de consumidores (fuera de
  alcance): una app con una copia vieja del checker puede ver su «CI listo» en rojo hasta recopiarlo.
- **Rojo de la Tarea 2 r1 (crítica ronda 3, objeción 3):** el criterio «cada caso nuevo falla antes del arreglo»
  de `checker-canonico-robusto/plan.md:88` (unos 15 casos: `permissions: "write-all"` entrecomillado, `docker://`
  sin digest, subruta, expresión, `uses:` ilegible, `curl|/bin/sh`, `curl -o f && bash f`, nombre duplicado,
  workflow no declarado, YAML inválido, entre otros) **se reemplaza** por un rojo muestral: B (`uses:` entrecomillado
  sin SHA) y C (`pull_request_target` entrecomillado), las dos reglas de mayor severidad (cadena de suministro y
  ejecución con secretos sobre código del PR). Motivo: el rojo caso por caso con la suite es imposible (el checker de
  `8b0321ca` ignora la raíz recibida y la suite, con `set -e`, cae en `check-workflow-policy.test.sh:108-109` antes de
  llegar a los casos nuevos), y los demás casos ya están en verde en la suite actual con el checker nuevo
  (Tarea final, `check-workflow-policy.test.sh` sale 0 con `CHECK_WORKFLOW_POLICY_TEST_OK`). El revisor no debe
  exigir el rojo de los otros casos: está aceptado aquí.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa (un índice de argumento) y evidencia de
  verificación; no hay tres casos ni acoplamiento que pidan un patrón.

## Reglas para el constructor

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Sin `cd`: usa `env -C <repo> …` y `git -C <repo> …`.
- TDD: rojo primero con `env -C <repo> bash $S/verificar.sh checker-canonico-robusto-r2 <N> --rojo '<cmd>'`, luego el
  arreglo y el verde. `verificacion.txt` es de solo anexar.
- Commit por tarea: `git -C <repo> -c core.fsmonitor=false commit --only -m "<mensaje dado>" -- <rutas>`. Español, sin
  atribución a IA, sin `--no-verify`, sin `*_OMITIR`. Sin push, PR ni Docker. Nunca `git reset --hard` ni rebase.
- Solo se tocan los archivos de cada tarea. Si un test es contradictorio, para y escribe
  `.superpowers/minimax/checker-canonico-robusto-r2/bloqueo.md` con la salida literal.

## Tarea 1 — La suite audita la raíz que recibe como primer argumento

**Pasos:**
1. `tools/security/check-workflow-policy.test.sh:15`: `repo="${2:-$base}"` → `repo="${1:-$base}"`. Después de la
   línea 8 agregar, literal (como `canonico.test.sh:14`):
   `# Uso: bash tools/security/check-workflow-policy.test.sh [RAIZ_AUDITADA]`.
2. Justo después de la definición de `esperar` (`check-workflow-policy.test.sh:96`), el atajo de la corrida anidada
   (no es un escape: con `SUITE_ANIDADA` presente igual se audita la raíz recibida, que es la puerta):
   ```bash
   # Corrida anidada (caso 7): solo comprueba que se audita la raíz recibida en $1. Se toma cuando
   # SUITE_ANIDADA apunta a un directorio con la marca .suite-anidada que deja el padre. No es una frontera
   # de seguridad: con el atajo se saltan los fixtures, pero la auditoría de $repo (la puerta) corre igual.
   if [[ -n "${SUITE_ANIDADA:-}" && -f "$SUITE_ANIDADA/.suite-anidada" ]]; then
       esperar_en "$repo" "$declaracion_base" 0 'Política de workflows OK'
       printf '%s\n' 'CHECK_WORKFLOW_POLICY_TEST_OK'
       exit 0
   fi
   ```
3. Al final de la suite, **antes** de `printf '%s\n' 'CHECK_WORKFLOW_POLICY_TEST_OK'`, el caso 7:
   ```bash
   # 7) La suite audita la raíz que recibe ($1): una raíz con un workflow que rompe la política la hace fallar,
   #    y falla por ESE workflow (no por un cp roto ni un PyYAML ausente).
   if [[ -z "${SUITE_ANIDADA:-}" ]]; then
       mkdir -p "$tmp/arg/.github"
       cp -r "$repo/.github/workflows" "$tmp/arg/.github/"
       printf 'name: Malo\non:\n  pull_request_target:\njobs: {}\n' >"$tmp/arg/.github/workflows/malo.yml"
       : >"$tmp/.suite-anidada"
       if salida="$(SUITE_ANIDADA="$tmp" bash "${BASH_SOURCE[0]}" "$tmp/arg" 2>&1)"; then
           printf 'FALLO: la suite no auditó la raíz que recibió como argumento.\n' >&2
           exit 1
       fi
       [[ "$salida" == *'.github/workflows/malo.yml usa pull_request_target'* ]] || {
           printf 'FALLO: la suite anidada falló por otro motivo:\n%s\n' "$salida" >&2
           exit 1
       }
   fi
   ```

**Tests de aceptación:**
- Rojo hoy (antes de los pasos): con una raíz temporal que copia los workflows del repo y agrega `malo.yml` con
  `pull_request_target`, `bash tools/security/check-workflow-policy.test.sh <raíz>` sale 0 (audita la base). Tras el
  arreglo sale ≠ 0 **y** su salida nombra `malo.yml usa pull_request_target`.
- Regresión: sin argumento la suite sale 0 con `CHECK_WORKFLOW_POLICY_TEST_OK` (incluye el caso 7); con la copia
  **válida** de los workflows como argumento también sale 0.

**Verificación:**
```bash
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 1 --rojo 'T=$(mktemp -d "$HOME/.cache/checker-r2.XXXXXX"); mkdir -p "$T/.github"; cp -r .github/workflows "$T/.github/"; printf "name: Malo\non:\n  pull_request_target:\njobs: {}\n" > "$T/.github/workflows/malo.yml"; s=$(bash tools/security/check-workflow-policy.test.sh "$T" 2>&1); r=$?; rm -rf "$T"; printf "%s\n" "$s" | tail -n 5; test "$r" -ne 0 && [[ "$s" == *"malo.yml usa pull_request_target"* ]]'
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 1 'T=$(mktemp -d "$HOME/.cache/checker-r2.XXXXXX"); mkdir -p "$T/.github"; cp -r .github/workflows "$T/.github/"; printf "name: Malo\non:\n  pull_request_target:\njobs: {}\n" > "$T/.github/workflows/malo.yml"; s=$(bash tools/security/check-workflow-policy.test.sh "$T" 2>&1); r=$?; rm -rf "$T"; printf "%s\n" "$s" | tail -n 5; test "$r" -ne 0 && [[ "$s" == *"malo.yml usa pull_request_target"* ]]'
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 1 'bash tools/security/check-workflow-policy.test.sh && T=$(mktemp -d "$HOME/.cache/checker-r2.XXXXXX") && mkdir -p "$T/.github" && cp -r .github/workflows "$T/.github/" && bash tools/security/check-workflow-policy.test.sh "$T"; r=$?; rm -rf "${T:-/nonexistent}"; exit $r'
```
(El primero se registra **antes** de los pasos; el segundo —la misma cadena, sin `--rojo`— y el tercero, después.)

**Commit:**
```bash
git -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" -c core.fsmonitor=false commit --only -m 'fix(seguridad): la suite del checker audita la raíz que recibe como primer argumento, como la llama el job de política' -- tools/security/check-workflow-policy.test.sh
```
Después, `git status --short` solo muestra `.superpowers/`.

## Tarea 2 — Evidencia del rojo de la Tarea 2 original (sin commit)

La suite completa no sirve como rojo: el checker de `8b0321ca` ignora `$1`/`$2` (audita el toplevel de git del cwd) y
la suite, con `set -e`, cae en un caso viejo (`check-workflow-policy.test.sh:108-109`) antes de llegar a los nuevos.
Se aísla cada regla con una fixture en un repo git temporal que funciona con los dos checkers (`env -C "$T"` para el
viejo y `"$T"` como `$1` para el nuevo). El nombre `CI` está declarado en la base y la fixture no tiene agregador,
así que el checker nuevo solo falla por la regla que se prueba.

**Pasos:**
1. Confirmar que el checker no cambió entre `8b0321ca` (base de la rama, `origin/develop` al crearla) y `4112c6ca`
   (primer commit de la rama, anterior a `20883a2a`, que es el primero que tocó el checker): comando A. **Si A sale
   ≠ 0, para** y escribe `bloqueo.md`; no sigas al paso 2.
2. Restaurar **solo** el checker viejo: `git -C <repo> checkout 8b0321ca -- tools/security/check-workflow-policy.sh`.
3. Con el checker viejo restaurado: registrar `--rojo` B y C, y además **sin** `--rojo` B0 y C0 (la misma fixture;
   afirman que el checker viejo **acepta** la fixture —sale 0— y no nombra la regla: así se demuestra el escape real
   y que la falla del rojo no viene de otra causa). Si B0 o C0 salen ≠ 0, para y escribe `bloqueo.md`. **Prohibido cualquier `git commit` entre los pasos 2 y 4.**
4. Devolverlo: `git -C <repo> checkout HEAD -- tools/security/check-workflow-policy.sh` y comprobar
   `git -C <repo> diff --cached --quiet` (el `checkout <commit> -- <ruta>` también escribe el índice).
5. Registrar B y C **idénticos sin `--rojo`**, y después D.

**Verificación:**
```bash
# A (antes de restaurar)
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 2 'git diff --quiet 8b0321ca 4112c6ca -- tools/security/check-workflow-policy.sh'
# B: uses: entrecomillado sin SHA (con --rojo y checker viejo; luego igual sin --rojo y checker nuevo)
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 2 --rojo 'C="$PWD/tools/security/check-workflow-policy.sh"; T=$(mktemp -d "$HOME/.cache/checker-r2-t2.XXXXXX"); git -C "$T" init -q; mkdir -p "$T/.github/workflows"; printf "name: CI\non:\n  push:\npermissions:\n  contents: read\njobs:\n  tests:\n    runs-on: ubuntu-24.04\n    timeout-minutes: 30\n    steps:\n      - uses: \"actions/checkout@v7\"\n" > "$T/.github/workflows/ci.yml"; s=$(env -C "$T" bash "$C" "$T" 2>&1); r=$?; rm -rf "$T"; printf "%s\n" "$s"; test "$r" -ne 0 && [[ "$s" == *"sin SHA inmutable: actions/checkout@v7"* ]]'
# C: pull_request_target entrecomillado (ídem)
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 2 --rojo 'C="$PWD/tools/security/check-workflow-policy.sh"; T=$(mktemp -d "$HOME/.cache/checker-r2-t2.XXXXXX"); git -C "$T" init -q; mkdir -p "$T/.github/workflows"; printf "name: CI\non:\n  \"pull_request_target\":\npermissions:\n  contents: read\njobs:\n  tests:\n    runs-on: ubuntu-24.04\n    timeout-minutes: 30\n    steps:\n      - run: echo hola\n" > "$T/.github/workflows/ci.yml"; s=$(env -C "$T" bash "$C" "$T" 2>&1); r=$?; rm -rf "$T"; printf "%s\n" "$s"; test "$r" -ne 0 && [[ "$s" == *"usa pull_request_target"* ]]'
# B0 y C0 (checker viejo restaurado, SIN --rojo): el viejo no detecta la regla
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 2 'C="$PWD/tools/security/check-workflow-policy.sh"; T=$(mktemp -d "$HOME/.cache/checker-r2-t2.XXXXXX"); git -C "$T" init -q; mkdir -p "$T/.github/workflows"; printf "name: CI\non:\n  push:\npermissions:\n  contents: read\njobs:\n  tests:\n    runs-on: ubuntu-24.04\n    timeout-minutes: 30\n    steps:\n      - uses: \"actions/checkout@v7\"\n" > "$T/.github/workflows/ci.yml"; s=$(env -C "$T" bash "$C" "$T" 2>&1); r=$?; rm -rf "$T"; printf "%s\n" "$s"; test "$r" -eq 0 && [[ "$s" != *"actions/checkout@v7"* ]]'
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 2 'C="$PWD/tools/security/check-workflow-policy.sh"; T=$(mktemp -d "$HOME/.cache/checker-r2-t2.XXXXXX"); git -C "$T" init -q; mkdir -p "$T/.github/workflows"; printf "name: CI\non:\n  \"pull_request_target\":\npermissions:\n  contents: read\njobs:\n  tests:\n    runs-on: ubuntu-24.04\n    timeout-minutes: 30\n    steps:\n      - run: echo hola\n" > "$T/.github/workflows/ci.yml"; s=$(env -C "$T" bash "$C" "$T" 2>&1); r=$?; rm -rf "$T"; printf "%s\n" "$s"; test "$r" -eq 0 && [[ "$s" != *"pull_request_target"* ]]'
# D (después de devolver el checker)
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 2 'test -z "$(git status --porcelain -- tools/security)" && cmp -s tools/security/check-workflow-policy.sh <(git show HEAD:tools/security/check-workflow-policy.sh)'
```
B y C se registran dos veces cada uno: con `--rojo` (checker viejo) y la **misma cadena** sin `--rojo` (checker
nuevo). Si con el checker nuevo B o C no producen el texto esperado, para y escribe `bloqueo.md` con la salida.

**Commit:** ninguno (solo evidencia).

## Tarea 3 — La suite canónica acepta el checker de la base o el del pin (sin ventana) y el doc lo dice

Crítica ronda 3, objeciones 1 y 5. Va después de la Tarea 2 (que restaura y devuelve el checker; esta tarea no toca
el checker ni el pin).

**Pasos:**
1. `tools/security/check-workflow-policy.canonico.test.sh:29-42`. Antes (literal, una vez):
   ```bash
   # --- El pin del sha256 del canónico -------------------------------------------
   # El digest esperado vive junto al script: en CI se lee el de la BASE y se compara
   # con el del CANDIDATO, de modo que cambiar el checker exige un PR previo que cambie
   # el pin (que es lo que avisa a los consumidores de que el canónico cambió).
   ```
   Después:
   ```bash
   # --- El pin del sha256 del canónico -------------------------------------------
   # El digest esperado vive junto al script: en CI se lee el de la BASE y se compara
   # con el del CANDIDATO, de modo que cambiar el checker exige un PR previo que cambie
   # el pin (que es lo que avisa a los consumidores de que el canónico cambió).
   # También se acepta un candidato idéntico al checker de la BASE: entre la fusión del
   # PR del pin y la del PR del checker, los demás PR (que no tocan el checker) pasan.
   # Un checker arbitrario sigue sin entrar: su hash tiene que estar en la base.
   ```
   Y antes (literal, una vez):
   ```bash
   obtenido="$(sha256sum "$candidato/tools/security/check-workflow-policy.sh" | awk '{print $1}')"
   if [[ "$esperado" != "$obtenido" ]]; then
       printf 'FALLO: el canónico auditado no coincide con el pin (%s != %s).\n' "$obtenido" "$esperado" >&2
       exit 1
   fi
   ```
   Después:
   ```bash
   obtenido="$(sha256sum "$candidato/tools/security/check-workflow-policy.sh" | awk '{print $1}')"
   actual_base="$(sha256sum "$script" | awk '{print $1}')"
   if [[ "$obtenido" != "$esperado" && "$obtenido" != "$actual_base" ]]; then
       printf 'FALLO: el canónico auditado no coincide con el pin (%s != %s) ni con el checker de la base (%s).\n' "$obtenido" "$esperado" "$actual_base" >&2
       exit 1
   fi
   ```
2. `docs/CI-CD-SUPPLY-CHAIN.md`. Antes (literal, una vez):
   ```
     base): cambiar el checker exige un PR previo que cambie el pin, y así los
     consumidores saben cuándo tienen que re-copiarlo.
   ```
   Después:
   ```
     base): cambiar el checker exige un PR previo que cambie el pin, y así los
     consumidores saben cuándo tienen que re-copiarlo. La suite canónica acepta
     el checker del candidato si su sha256 es el del pin de la base o el del
     checker de la base: entre la fusión del PR del pin y la del PR del checker,
     los demás PR siguen pasando, y un checker que no esté en la base no entra.
   ```
   Y antes (literal, una vez):
   ```
   # En CI: el checker de la base contra los workflows del candidato.
   bash base/tools/security/check-workflow-policy.sh candidato
   ```
   Después:
   ```
   # En CI: el checker de la base contra los workflows del candidato.
   bash base/tools/security/check-workflow-policy.sh candidato
   # Y las dos suites de la base, que auditan la raíz que reciben como primer argumento:
   bash base/tools/security/check-workflow-policy.test.sh candidato   # la suite audita $1
   bash base/tools/security/check-workflow-policy.canonico.test.sh candidato
   ```

**Tests de aceptación** (una base simulada en un directorio temporal con solo `tools/security/` —la suite canónica
solo lee de la base el checker y el pin, `canonico.test.sh:22-23`— y un candidato con su propio checker):
- (a) Ventana: pin de la base = un hash que no es de nadie (`printf '%064d  x\n' 0`), checker del candidato =
  checker de la base → sale 0 con `CHECK_WORKFLOW_POLICY_CANONICO_TEST_OK`. **Hoy falla** (rojo).
- (b) Checker arbitrario: pin real, checker de la base real, checker del candidato = el real con `# x` agregado →
  sale ≠ 0 y nombra `no coincide con el pin`.
- (c) PR del checker tras el PR del pin: pin real, checker de la base = el real con `# x` agregado, checker del
  candidato = el real → sale 0.

**Verificación** (el primero, con `--rojo`, **antes** del paso 1; los dos últimos, después del commit):
```bash
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 3 --rojo 'T=$(mktemp -d "$HOME/.cache/checker-r2-t3.XXXXXX"); prep(){ rm -rf "$T/b" "$T/c"; mkdir -p "$T/b/tools/security" "$T/c/tools/security"; cp tools/security/check-workflow-policy.canonico.test.sh tools/security/check-workflow-policy.sh tools/security/check-workflow-policy.sha256 "$T/b/tools/security/"; cp tools/security/check-workflow-policy.sh "$T/c/tools/security/"; }; prep; printf "%064d  x\n" 0 > "$T/b/tools/security/check-workflow-policy.sha256"; sa=$(bash "$T/b/tools/security/check-workflow-policy.canonico.test.sh" "$T/c" 2>&1); ra=$?; prep; printf "# x\n" >> "$T/c/tools/security/check-workflow-policy.sh"; sb=$(bash "$T/b/tools/security/check-workflow-policy.canonico.test.sh" "$T/c" 2>&1); rb=$?; prep; printf "# x\n" >> "$T/b/tools/security/check-workflow-policy.sh"; sc=$(bash "$T/b/tools/security/check-workflow-policy.canonico.test.sh" "$T/c" 2>&1); rc=$?; rm -rf "$T"; printf "a=%s b=%s c=%s\n%s\n" "$ra" "$rb" "$rc" "$sb" | tail -n 3; test "$ra" -eq 0 && [[ "$sa" == *CHECK_WORKFLOW_POLICY_CANONICO_TEST_OK* ]] && test "$rb" -ne 0 && [[ "$sb" == *"no coincide con el pin"* ]] && test "$rc" -eq 0'
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 3 'T=$(mktemp -d "$HOME/.cache/checker-r2-t3.XXXXXX"); prep(){ rm -rf "$T/b" "$T/c"; mkdir -p "$T/b/tools/security" "$T/c/tools/security"; cp tools/security/check-workflow-policy.canonico.test.sh tools/security/check-workflow-policy.sh tools/security/check-workflow-policy.sha256 "$T/b/tools/security/"; cp tools/security/check-workflow-policy.sh "$T/c/tools/security/"; }; prep; printf "%064d  x\n" 0 > "$T/b/tools/security/check-workflow-policy.sha256"; sa=$(bash "$T/b/tools/security/check-workflow-policy.canonico.test.sh" "$T/c" 2>&1); ra=$?; prep; printf "# x\n" >> "$T/c/tools/security/check-workflow-policy.sh"; sb=$(bash "$T/b/tools/security/check-workflow-policy.canonico.test.sh" "$T/c" 2>&1); rb=$?; prep; printf "# x\n" >> "$T/b/tools/security/check-workflow-policy.sh"; sc=$(bash "$T/b/tools/security/check-workflow-policy.canonico.test.sh" "$T/c" 2>&1); rc=$?; rm -rf "$T"; printf "a=%s b=%s c=%s\n%s\n" "$ra" "$rb" "$rc" "$sb" | tail -n 3; test "$ra" -eq 0 && [[ "$sa" == *CHECK_WORKFLOW_POLICY_CANONICO_TEST_OK* ]] && test "$rb" -ne 0 && [[ "$sb" == *"no coincide con el pin"* ]] && test "$rc" -eq 0'
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 3 'bash tools/security/check-workflow-policy.canonico.test.sh && shellcheck tools/security/check-workflow-policy.canonico.test.sh && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "docs/CI-CD-SUPPLY-CHAIN.md tools/security/check-workflow-policy.canonico.test.sh "'
```
(El segundo es la misma cadena que el rojo, sin `--rojo`.) La suite canónica ejecuta el checker de la base simulada
sobre sus fixtures en `mktemp -d`; no necesita git ni el resto del repo. Si (a), (b) o (c) dan otra cosa tras el
paso 1, para y escribe `bloqueo.md` con la salida.

**Commit:**
```bash
git -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" -c core.fsmonitor=false commit --only -m 'fix(seguridad): la suite canónica acepta el checker de la base además del pin, sin ventana entre el PR del pin y el del checker' -- tools/security/check-workflow-policy.canonico.test.sh docs/CI-CD-SUPPLY-CHAIN.md
```
Después, `git status --short` solo muestra `.superpowers/`.

## Tarea final

```bash
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 final 'bash tools/security/check-workflow-policy.sh . && time bash tools/security/check-workflow-policy.test.sh && bash tools/security/check-workflow-policy.canonico.test.sh'
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 final 'shellcheck tools/security/check-workflow-policy.test.sh'
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 final 'T=$(mktemp -d "$HOME/.cache/checker-r2-if.XXXXXX"); mkdir -p "$T/.github"; cp -r .github/workflows "$T/.github/"; python3 -I -c "import sys,re; p=sys.argv[1]; s=open(p).read(); s2=s.replace(\"\n  politica:\n\", \"\n  politica:\n    if: github.repository == \x27x/y\x27\n\", 1); assert s2 != s; open(p,\"w\").write(s2)" "$T/.github/workflows/ci.yml"; s=$(bash tools/security/check-workflow-policy.sh "$T" 2>&1); r=$?; rm -rf "$T"; printf "%s\n" "$s" | tail -n 3; test "$r" -ne 0 && [[ "$s" == *"«politica» se puede saltar con «if:»"* ]]'
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 final 'red-team-fuzzer .'
env -C "/home/cesar/ai-worktrees/scaffold-checker-canónico" bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh checker-canonico-robusto-r2 final 'universal-pattern-detector --with-semgrep .'
```
- El tercero es la prueba de humo del Re-plan v2: reinsertar un `if:` bajo `politica:` hace fallar al checker con el
  motivo del agregador (también lo cubre `check-workflow-policy.canonico.test.sh:171-180`).
- `universal-pattern-detector` solo lee `.php/.ts/.js/.py/.go/.rs` y excluye `tests/`: su 0 **no** es evidencia
  sobre el `.sh` cambiado; esa evidencia es `shellcheck` y la suite. El tiempo de la suite (`time`) debe dejar
  margen dentro de los 10 minutos del job `politica`.
- **El CI de este PR no ejercita la Tarea 1**: corre la suite de la **base** (`develop`), que todavía lee `$2`. La
  evidencia de la Tarea 1 son las marcas locales `1`/rojo y `1`/verde.
- Pest (`CiListoTest`, `CiReutilizableTest`) y PHPStan nivel 8 los corre el CI del PR; el arquitecto registra
  `verificar.sh checker-canonico-robusto-r2 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`
  después de empujar. Criterio: todo con salida 0 y `git status --short` limpio salvo `.superpowers/`.

## Fuera de alcance

- Re-copiar el checker a los consumidores y su hash (otro carril). El ruleset de la org.
- **Riesgo de fondo, anotado:** en un `pull_request`, el job `politica` corre los `run:` del `ci.yml` del
  **candidato**; un PR puede reescribir ese paso (p. ej. `exit 0`) sin romper el checker, que compara ids de job y no
  el contenido de los pasos (`check-workflow-policy.sh:453-463`). La frase de `ci.yml` «el validador NO sale del
  checkout del PR» vale para el checker, no para la orden que lo ejecuta. Mitigación: ruleset con *required
  workflows* desde la base, o CODEOWNERS obligatorio sobre `.github/workflows/**`. Otro carril (decisión de César).
- Cambiar el checker (`check-workflow-policy.sh`) o el pin: este r2 solo toca las dos suites
  (`check-workflow-policy.test.sh`, Tarea 1; `check-workflow-policy.canonico.test.sh`, Tarea 3) y
  `docs/CI-CD-SUPPLY-CHAIN.md` (Tarea 3).
- Publicar a `main`. Push/PR (los hace el arquitecto).

## Crítica del plan (registro)

- Ronda 1 (10-dic, Opus vía `sellar`): 7 objeciones, todas incorporadas: el rojo de la Tarea 2 aislado con
  fixtures que funcionan con el checker viejo y el nuevo (B: `uses:` sin SHA; C: `pull_request_target`
  entrecomillado), con su verde por la misma cadena y la comprobación de que el checker no cambió entre `8b0321ca` y
  `4112c6ca`; el caso 7 exige que la suite anidada falle por `malo.yml`; atajo `SUITE_ANIDADA` para no correr la
  suite dos veces y `time` en la final; commit con rutas y mensaje literales (sin `$1` expandible); `shellcheck`
  del `.sh` y nota de que el detector no lo cubre; prueba de humo del `if:` en `politica`.
- Ronda 2 (10-dic, Opus): 8 objeciones, todas incorporadas: mecanismo del pin corregido (PR 1 pin, PR 2 checker) y
  ventana aceptada; criterio del agregador en la suite canónica; B0/C0 prueban que el checker viejo no detecta la
  regla; `4112c6ca` identificado y parada si A falla; índice limpio tras devolver el checker y sin commits en medio;
  riesgo del paso reescribible en «Fuera de alcance»; el CI del PR no ejercita la Tarea 1; línea de uso y atajo
  `SUITE_ANIDADA` atado al `$tmp` del padre.
- Ronda 3 (10-dic, Opus): 5 objeciones, todas incorporadas: ventana del pin cerrada con el doble hash en la suite
  canónica (Tarea 3, con rojo y verde de tres casos); B0/C0 exigen además salida 0 del checker viejo; el reemplazo
  del rojo caso por caso por el rojo muestral queda escrito en el Re-plan v2; el atajo `SUITE_ANIDADA` usa una marca
  `.suite-anidada` (sin prefijo `/tmp`) y su comentario dice que no es una frontera de seguridad; el doc muestra que
  las suites reciben la raíz como primer argumento y explica el doble hash (Tarea 3).

PLAN_LISTO
