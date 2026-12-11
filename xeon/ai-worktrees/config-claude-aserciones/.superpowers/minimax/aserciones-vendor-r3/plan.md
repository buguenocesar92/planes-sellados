# Plan aserciones-vendor-r3: evidencia desde cero con el detector analizando archivos reales

Worktree: `/home/cesar/ai-worktrees/config-claude-aserciones`, rama `feature/sin-evidencia-aserciones`, HEAD `6d42574`.
La entrega ya construida y revisada en código (`b02a9c8` tests, `1ab0c1f` verificar.sh, `6d42574` SKILL.md) **se
conserva tal cual**; sus criterios siguen vigentes por referencia en `.superpowers/minimax/aserciones-vendor/plan.md`.
Este slug agrega una línea de documentación (Tarea 1) y rehace toda la evidencia desde cero.

## Datos de cliente: no

## Diagnóstico

Medido el 10-dic:

- `aserciones-vendor-r2/revision-1.md` (CAMBIOS, ítem único): «`verificacion.txt:424-428`: el detector reporta
  `0 archivos analizados` […] pero se registra `exit=0` sin `SIN EVIDENCIA`. […] debe registrar `SIN EVIDENCIA` y
  `exit=66`, o el detector debe analizar archivos reales.»
- Causa: el `verificar.sh` que corre es el **instalado** (`~/.claude/skills/...` → `~/.config-claude`, rama `main`), que
  no trae la regla `sin-evidencia` de esta rama (`scripts/verificar.sh:182` `PATRON_SIN_EVIDENCIA_FIJO`, `:246-249`
  `rc=66`). Por eso el mismo texto da `exit=0` en la evidencia y `exit=66` con el código revisado.
- `universal-pattern-detector` no lee bash ni `.bats`: sobre el diff de esta rama analiza 0 archivos.
  Comando: `universal-pattern-detector --with-semgrep --todo skills/minimax-con-arquitecto-claude/scripts` →
  `Alcance: todo · 0 archivos analizados`.
- Con `--todo` sobre el repo completo sí analiza archivos reales:
  `universal-pattern-detector --with-semgrep --todo /home/cesar/ai-worktrees/config-claude-aserciones` →
  `Alcance: todo · 93 archivos analizados […] Hallazgos: 0 ALTO, 49 MEDIO, 107 BAJO`, salida 0.
- Resolución de la objeción: se toma la segunda vía que ofrece la revisión, «el detector debe analizar archivos
  reales»: la verificación final corre el detector con `--todo .` (repo completo, 93 archivos). **Salvedad:** ninguno
  de esos archivos es del diff (bash, `.bats`, `.md`); se corre solo porque la compuerta instalada lo exige (regla 5 de
  la copia instalada `~/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:179`, bucle
  `for escaner in red-team-fuzzer universal-pattern-detector`: pide el detector con salida 0 cuando cambia un archivo
  que no es `.md`; la exención `## Sin universal-pattern-detector:` existe solo en esta rama,
  `scripts/comprobar-entrega.sh:38` y `:180-186` (detección en `:180-183`, uso en `:186`), y no está instalada). Satisface
  la compuerta; no es evidencia sobre el diff, y así queda escrito en `## Fuera de alcance`. No se toca código.
- `skills/minimax-con-arquitecto-claude/SKILL.md:232` dice «Si un escáner no aplica al diff […] el plan no lo pide como
  verificación», pero no menciona la salida que este slug usa (`--todo .`). Se documenta en una frase (Tarea 1) la exención
  `## Sin universal-pattern-detector:` y que `--todo .` no es evidencia sobre el diff; el uso de `--todo .` en **este**
  slug (por la compuerta instalada, sin la exención) se justifica solo en este plan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: este slug solo rehace evidencia; no hay código nuevo.

## Reglas para el constructor

- Solo este worktree. Los únicos archivos versionados que cambian son los de la Tarea 1
  (`skills/minimax-con-arquitecto-claude/tests/verificar-aserciones-vendor.bats` y
  `skills/minimax-con-arquitecto-claude/SKILL.md`). Las verificaciones van en el orden dado, con `bash $S/verificar.sh aserciones-vendor-r3 <N|final> '<comando exacto de este plan>'`
  (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`), ejecutado desde la raíz del worktree
  (`env -C /home/cesar/ai-worktrees/config-claude-aserciones bash $S/verificar.sh …`).
- TDD: primero el test y su rojo con `verificar.sh … 1 --rojo`, después el cambio y el verde. Commit solo el de la
  Tarea 1, con `git commit --only -m '<mensaje literal>' -- <rutas>`, sin atribución a IA.
- Prohibido: `claude-arquitecto.sh revisar|confirmar|sellar|criticar`; `gh`; push; otros commits; `git reset`, `checkout`,
  `stash`; editar `verificacion.txt` a mano o con `tee`/`>>`; Docker; subir `CARGA_MAX_*`; `pkill -f`; `.env`; tocar
  `~/.config-claude`; `--no-verify`; variables `*_OMITIR`; verificaciones que este plan no pide.
- Regla de evidencia (mecánica, con el **mismo patrón anclado** que `scripts/verificar.sh:182` de esta rama): inmediatamente
  después de **cada** llamada a `verificar.sh` sin `--rojo` —la verde de la Tarea 1, la de la Tarea 2 y
  cada uno de los pasos 1, 2, 3 y 4 de la Tarea final (cuatro comprobaciones separadas)—, antes de la llamada siguiente,
  correr desde la raíz del worktree, sin registrarlo:
  ```bash
  P="$(sed -n "s/^readonly PATRON_SIN_EVIDENCIA_FIJO='\(.*\)'$/\1/p" skills/minimax-con-arquitecto-claude/scripts/verificar.sh)"
  awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' .superpowers/minimax/aserciones-vendor-r3/verificacion.txt | grep -nE "$P"
  ```
  (el `awk` deja solo el último bloque, de su `### VERIFICAR inicio` a su `fin`). Si `grep` encuentra alguna línea,
  `bloqueo.md` con esas líneas y PARAR. Una subcadena literal fuera de ese patrón **no cuenta**: los nombres de los tests
  `av1`/`av2` (`tests/verificar-aserciones-vendor.bats:17,23`) citan «(0 assertions)» en líneas `ok N …`, que el patrón
  (anclado a `Tests:`) no toma, igual que comprueba `verificar-sin-evidencia.bats` (se7).
- Si `verificacion.txt` tiene un bloque `VERIFICAR inicio` sin su `fin`, NO lo toques: escribe `bloqueo.md` con la
  línea y PARA. Si una verificación sale distinto de lo esperado, no la repitas cambiando el comando: `bloqueo.md` con la
  salida y PARA. Si un test es contradictorio, parar y reportar.

## Tarea 1: SKILL.md documenta el detector con `--todo .` cuando el diff no tiene archivos que lea

**Pasos:**
1. En `skills/minimax-con-arquitecto-claude/tests/verificar-aserciones-vendor.bats`, al final del archivo, agregar
   exactamente este test (no tocar los existentes):

   ```bash
   @test "sa-doc: SKILL.md documenta la exención del detector y que --todo no es evidencia sobre el diff" {
     run grep -cF 'Sin universal-pattern-detector:' "$BATS_TEST_DIRNAME/../SKILL.md"
     [ "$status" -eq 0 ]
     # Todo en la MISMA línea: la viñeta de exit=66 (SIN EVIDENCIA), la exención y la salvedad de --todo.
     run bash -c 'grep -F "SIN EVIDENCIA)" "$1" | grep -F "Sin universal-pattern-detector:" | grep -F -- "--todo ." | grep -qF "no es evidencia sobre el diff"' _ "$BATS_TEST_DIRNAME/../SKILL.md"
     [ "$status" -eq 0 ]
   }
   ```
2. Registrar el rojo (hoy SKILL.md no trae ese texto): ver Verificación (rojo).
3. En `skills/minimax-con-arquitecto-claude/SKILL.md`, viñeta «**`verificar.sh` no da por verde lo que no analizó
   nada (`exit=66`, SIN EVIDENCIA).**» (hoy línea 232, termina en «…y lo dice en `## Fuera de alcance`.»): anexar al
   final de esa línea, tras un espacio y sin salto de línea, exactamente el contenido de este bloque (sin las vallas):

   ```markdown
   Excepción para universal-pattern-detector cuando el diff no trae archivos que lea: el plan declara `## Sin universal-pattern-detector: <motivo>` (regla 5 de `comprobar-entrega.sh`); correrlo con `--todo .` no es evidencia sobre el diff.
   ```
4. Registrar el verde y commitear.

**Tests de aceptación:**
- `sa-doc` (nuevo): rojo hoy por la segunda aserción (la línea con `SIN EVIDENCIA)` no trae la exención ni `--todo .`;
  la primera ya pasa porque `SKILL.md:189` documenta la exención en otra viñeta). Medido por el arquitecto: rojo 1 sobre el
  `SKILL.md` actual, verde 0 sobre una copia con el paso 3 aplicado.
- Los demás tests de `verificar-aserciones-vendor.bats`: regresión, siguen verdes.

**Verificación:**
- Rojo: `bash $S/verificar.sh aserciones-vendor-r3 1 --rojo 'env -u ARQUITECTO_CADENA -u CLAUDE_REVISOR_MODEL -u CLAUDE_ARQUITECTO_MODEL carga-segura aserciones-vendor-r3 -- bats -f "sa-doc" skills/minimax-con-arquitecto-claude/tests/verificar-aserciones-vendor.bats'` → la salida trae `1..1` y una línea que empieza por `not ok 1 sa-doc`; `verificar.sh` sale 0 (`exit=1` registrado). Si no aparecen esas dos líneas (p. ej. `carga-segura` o `bats` fallaron por otra causa, o `-f` no encontró el test), `bloqueo.md` con la salida y PARAR.
- Verde: `bash $S/verificar.sh aserciones-vendor-r3 1 'env -u ARQUITECTO_CADENA -u CLAUDE_REVISOR_MODEL -u CLAUDE_ARQUITECTO_MODEL carga-segura aserciones-vendor-r3 -- bats skills/minimax-con-arquitecto-claude/tests/verificar-aserciones-vendor.bats'` → sin `not ok`, `exit=0`.

**Commit:** `git commit --only -m 'SKILL: el detector con --todo satisface la compuerta pero no es evidencia sobre el diff' -- skills/minimax-con-arquitecto-claude/tests/verificar-aserciones-vendor.bats skills/minimax-con-arquitecto-claude/SKILL.md`

## Tarea 2: suite completa de la skill

**Pasos:**
1. Correr la suite completa de la skill sobre el código de la rama (con el commit de la Tarea 1).

**Tests de aceptación:** los existentes de `skills/minimax-con-arquitecto-claude/tests/` (incluido
`verificar-aserciones-vendor.bats`, que trae los casos de `0 assertions` y `vendor/` enlazado, y `sa-doc`). Todos
regresión: r2 registró la suite en `exit=0`.

**Verificación:**
`bash $S/verificar.sh aserciones-vendor-r3 2 'env -u ARQUITECTO_CADENA -u CLAUDE_REVISOR_MODEL -u CLAUDE_ARQUITECTO_MODEL carga-segura aserciones-vendor-r3 -- bats skills/minimax-con-arquitecto-claude/tests/'`
→ sin líneas `not ok`, `exit=0`.

**Commit:** ninguno (sin cambios versionados).

## Tarea final

En este orden:
1. `bash $S/verificar.sh aserciones-vendor-r3 final 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/verificar.sh'` → `exit=0`.
2. `bash $S/verificar.sh aserciones-vendor-r3 final 'red-team-fuzzer .'` → una línea `Alcance:` con
   `N archivos analizados` y N > 0 (r2 midió 16; la base `b58f9d5` es dato informativo, no condición), `Hallazgos: 0 ALTO`, `exit=0`, y ninguna línea de la salida casa con `PATRON_SIN_EVIDENCIA_FIJO` (regla de evidencia); si
   alguna casa, `bloqueo.md` y PARAR.
3. `bash $S/verificar.sh aserciones-vendor-r3 final 'universal-pattern-detector --with-semgrep --todo .'` → una línea
   `Alcance:` con `N archivos analizados` y N > 0 (hoy 93), `0 ALTO`, `exit=0`. Ninguna línea de la salida (tampoco la
   sección de semgrep) puede casar con `PATRON_SIN_EVIDENCIA_FIJO` (regla de evidencia); si alguna casa, `bloqueo.md` y
   PARAR. Los MEDIO/BAJO son del repo completo (skills ajenas a esta rama) y no bloquean.
4. Comprobación de rutas. Cubre solo los commits de esta entrega (desde `b184941`). `red-team-fuzzer` (paso 2) mide
   contra `b58f9d5` (la base de la rama) y ese diff mayor —los commits de `feature/aprobado-modelo` y
   `feature/sin-evidencia` que esta rama contiene, ya aprobados en sus slugs— lo juzga el revisor, no este paso. El
   detector del paso 3 no mide contra ninguna base: recorre el repo completo.
   `bash $S/verificar.sh aserciones-vendor-r3 final 'test -z "$(git diff --name-only b184941..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/verificar\.sh|tests/verificar-aserciones-vendor\.bats|SKILL\.md)")" && test -z "$(git status --porcelain --untracked-files=no)"'` → `exit=0`.

PHPStan, tsc y ruff no aplican (repo bash/markdown).

## Fuera de alcance

- Cambios de código (scripts) o de otros tests.
- Instalar la rama en `main` de `~/.config-claude` (merge local, lo decide César).
- Instalar `compuerta-sin-detector`.
- El detector con `--todo .` no analiza ningún archivo del diff (bash/bats/md): se corre solo por la regla 5 de la
  compuerta instalada; no es evidencia sobre el diff.
- `b58f9d5..b184941`: commits de `feature/sin-evidencia` (APROBADO en `sin-evidencia-3`) y `feature/aprobado-modelo`
  (APROBADO en `aprobado-modelo-r2`) que esta rama contiene; no son de este slug.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (consultas.log 14:48, 14:54, 14:59; sellar-asv4.log; sellar-asv5.log). De la 5.ª:
- 2 (texto condicional en SKILL.md), 3 (cabecera literal), 4 (instrucciones redundantes) y 5 (Tarea 3 sin valor): aplicadas
  arriba (frase sin condicional y `sa-doc` ajustado; criterio «línea `Alcance:` con N > 0»; una sola instrucción; Tarea 3
  eliminada, `documentacion-patrones.bats` ya corre en la Tarea 2).
- 1 (la regla de evidencia manual llega después del registro): **menor, se mantiene**. No produce un verde falso: si hay
  coincidencia el constructor para con `bloqueo.md` (falla en cerrado) y el revisor ve el bloque en `verificacion.txt`.
  Las salidas esperadas están medidas sin coincidencias (detector `--todo .`: 93 archivos; `red-team-fuzzer`: 16 en r2).
  Cambiar a mitad de flujo al `verificar.sh` de la rama (sin instalar) mezclaría dos versiones del arnés en la misma
  evidencia, que es justo lo que decide César al instalar la rama (`## Fuera de alcance`). El revisor Opus puede comprobar
  con el patrón de `verificar.sh:182` sobre `verificacion.txt` que ningún bloque verde lo casa.

PLAN_LISTO
