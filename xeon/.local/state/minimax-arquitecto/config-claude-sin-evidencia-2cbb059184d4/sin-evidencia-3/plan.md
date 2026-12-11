# Plan sin-evidencia-3: patrón anclado a la forma real de la salida de los escáneres y runners

Worktree: `/home/cesar/ai-worktrees/config-claude-sin-evidencia`, rama `feature/sin-evidencia`. Continúa sobre
`15d92a8` (slug `sin-evidencia-2`: `cfc76c5`, `2f5ac79` y `15d92a8` se conservan; sus criterios siguen vigentes por
referencia en `.superpowers/minimax/sin-evidencia-2/plan.md`, salvo el patrón y el archivo de test, que este plan
reemplaza).

Hallazgo de la revisión 2 de `sin-evidencia-2` (Opus): el patrón `(^|[^0-9])0 archivos analizados` casa con la línea
que bats imprime para el **nombre** del test se1 (`ok 1 se1: … «0 archivos analizados» …`). Con el `verificar.sh` nuevo
instalado, el verde de la propia suite daría `exit=66` aunque todos los tests pasaran. El patrón tiene que anclarse a la
forma en que la herramienta lo imprime, no a la frase suelta.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/verificar.sh` (constante `PATRON_SIN_EVIDENCIA_FIJO`, de `2f5ac79`):
  frases sueltas que casan en cualquier parte de cualquier línea, nombres de tests incluidos.
- Formas reales: `universal-pattern-detector` imprime `Alcance:  diff contra <sha> · 0 archivos analizados · semgrep: …`;
  Pest imprime `   INFO  No tests found.`; PHPUnit imprime `No tests executed!` y `OK (0 tests, 0 assertions)`, al
  principio de la línea. `verificar.sh` no antepone nada a esas líneas (`_con_prefijo` solo marca las `### VERIFICAR`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: cambiar una expresión regular.

## Reglas para el constructor

- Solo este worktree. Archivos: `skills/minimax-con-arquitecto-claude/scripts/verificar.sh` (solo el valor de la
  constante) y `skills/minimax-con-arquitecto-claude/tests/verificar-sin-evidencia.bats` (se **reemplaza** entero por el
  contenido exacto de abajo, no se modifica después).
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar` o `criticar`; `gh`; push; commitear algo
  bajo `.superpowers/`; editar `verificacion.txt` a mano o con `tee`/`>>`; docker; la suite completa de `tests/`; subir
  `CARGA_MAX_*`; `pkill -f`; `.env`; tocar `~/.config-claude` o sus hooks; inspeccionar procesos ajenos; correr
  verificaciones que este plan no pide. Si una verificación se corta, no se corre encima: `bloqueo.md` y se termina.
- Toda verificación con `bash $S/verificar.sh sin-evidencia-3 <N|final> [--rojo] '<comando exacto de este plan>'`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: patrón anclado

**Criterios de aceptación:**
1. La constante queda exactamente:
   `readonly PATRON_SIN_EVIDENCIA_FIJO='· 0 archivos analizados|^[[:space:]]*(INFO[[:space:]]+)?No tests (found|executed)|^[[:space:]]*OK \(0 tests, 0 assertions\)'`
2. Nada más cambia en `verificar.sh`.
3. `tests/verificar-sin-evidencia.bats`, contenido exacto (ningún nombre de test lleva las frases literales):

```bash
#!/usr/bin/env bats
# verificar.sh: un comando que sale 0 diciendo que no analizó nada (escáner sin archivos, runner sin
# tests) queda registrado como exit=66 («sin evidencia»), no como verde. El patrón no se cambia desde el
# entorno y está anclado a la forma real de la salida: no casa con nombres de tests ni con texto suelto.

bats_require_minimum_version 1.5.0

V="$BATS_TEST_DIRNAME/../scripts/verificar.sh"

setup() {
  T="$BATS_TEST_TMPDIR"
  export XDG_STATE_HOME="$T/state" HOME="$T/home"
  mkdir -p "$HOME"
  R="$T/repo"; git init -q "$R"; cd "$R"
  W="$R/.superpowers/minimax/demo"; mkdir -p "$W"
}

espejo() { find "$XDG_STATE_HOME" -name verificacion.espejo -path '*/demo/*' | head -1; }
CERO='0 archivos analizados'

@test "se1: el escáner que sale 0 sin archivos queda en exit=66 y sale 66" {
  run bash "$V" demo final "echo 'Alcance:  diff contra abc · $CERO · semgrep: x'; echo 'Hallazgos: 0 ALTO'"
  [ "$status" -eq 66 ]
  [ "$(tail -1 "$W/verificacion.txt")" = '### VERIFICAR fin tarea=final rojo=0 exit=66' ]
  grep -q '^| verificar.sh: SIN EVIDENCIA: ' "$W/verificacion.txt"
  cmp "$W/verificacion.txt" "$(espejo)"
}

@test "se2: el escáner con diez archivos es evidencia: exit=0" {
  run bash "$V" demo final "echo 'Alcance: diff · 1$CERO · semgrep: x'"
  [ "$status" -eq 0 ]
  [ "$(tail -1 "$W/verificacion.txt")" = '### VERIFICAR fin tarea=final rojo=0 exit=0' ]
  ! grep -q 'SIN EVIDENCIA' "$W/verificacion.txt"
}

@test "se3: Pest y PHPUnit que salen 0 sin tests quedan en exit=66" {
  run bash "$V" demo 1 "printf '   INFO  No tests found.\n'"
  [ "$status" -eq 66 ]
  run bash "$V" demo 2 "printf 'No tests executed!\n'"
  [ "$status" -eq 66 ]
  run bash "$V" demo 3 "printf 'OK (0 tests, 0 assertions)\n'"
  [ "$status" -eq 66 ]
  [ "$(grep -c 'exit=66$' "$W/verificacion.txt")" -eq 3 ]
}

@test "se4: un comando que falla conserva su código" {
  run bash "$V" demo 1 "echo 'Alcance: diff · $CERO · x'; exit 3"
  [ "$status" -eq 3 ]
  [ "$(tail -1 "$W/verificacion.txt")" = '### VERIFICAR fin tarea=1 rojo=0 exit=3' ]
  ! grep -q 'SIN EVIDENCIA' "$W/verificacion.txt"
}

@test "se5: --rojo no cambia" {
  run bash "$V" demo 1 --rojo "printf '   INFO  No tests found.\n'; exit 1"
  [ "$status" -eq 0 ]
  [ "$(tail -1 "$W/verificacion.txt")" = '### VERIFICAR fin tarea=1 rojo=1 exit=1' ]
}

@test "se6: el entorno no cambia el patrón (ni vaciándolo ni reemplazándolo)" {
  n=0
  for v in ARQ_SIN_EVIDENCIA_PATRON PATRON_SIN_EVIDENCIA SIN_EVIDENCIA_PATRON PATRON_SIN_EVIDENCIA_FIJO; do
    for valor in no-casa-nunca-zzz ''; do
      n=$((n + 1))
      rc=0; env "$v=$valor" bash "$V" demo "$n" "echo 'Alcance: diff · $CERO · x'" || rc=$?
      [ "$rc" -eq 66 ]
    done
  done
  grep -qE '^readonly PATRON_SIN_EVIDENCIA_FIJO=' "$V"
}

@test "se7: la salida de una suite verde cuyos nombres de test citan las frases sigue en exit=0" {
  run bash "$V" demo 1 "printf 'ok 1 se1: el escáner con «%s» da 66\nok 2 cuando dice No tests found\nok 3 OK (0 tests, 0 assertions) citado\n' '$CERO'"
  [ "$status" -eq 0 ]
  [ "$(tail -1 "$W/verificacion.txt")" = '### VERIFICAR fin tarea=1 rojo=0 exit=0' ]
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh sin-evidencia-3 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/verificar-sin-evidencia.bats'` ≠ 0
  (test reemplazado y commiteado antes de cambiar la constante: se7 falla con el patrón viejo).
- Verde: `bash $S/verificar.sh sin-evidencia-3 1 'bash skills/minimax-con-arquitecto-claude/scripts/verificar.sh sin-evidencia-3-auto 1 "bats skills/minimax-con-arquitecto-claude/tests/verificar-sin-evidencia.bats skills/minimax-con-arquitecto-claude/tests/verificar-senales.bats skills/minimax-con-arquitecto-claude/tests/verificar-senales-cuelgue.bats skills/minimax-con-arquitecto-claude/tests/verificar-abiertos.bats" && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/verificar.sh'` sale 0.
  (La suite corre dentro del `verificar.sh` **nuevo** del worktree, con un slug aparte: así se prueba que su propia
  salida no da `exit=66`.)

## Verificación final

- `bash $S/verificar.sh sin-evidencia-3 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh sin-evidencia-3 final 'test -z "$(git diff --name-only 532aa0b..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/verificar\.sh|tests/verificar-sin-evidencia\.bats|SKILL\.md)")"'`

## Fuera de alcance

- `universal-pattern-detector`: sobre este diff (bash y bats) analiza 0 archivos; la corrida de `sin-evidencia-2`
  (`verificacion.txt`, la lanzó el arquitecto para la compuerta, no MiniMax) dio exit=0 solo porque usó el
  `verificar.sh` instalado: no es evidencia.
- `--rojo` falso por «no hay tests» y la compuerta.
- Instalar en `~/.config-claude` (Brain, con aprobación de César).

PLAN_LISTO
