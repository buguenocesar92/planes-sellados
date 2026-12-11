# Plan sin-evidencia-2-r3: patrón anclado + la primera coincidencia (cierre del carril sin-evidencia-2)

Worktree: `/home/cesar/ai-worktrees/config-claude-sin-evidencia`, rama `feature/sin-evidencia`, base `fd87c80`.
Toma el plan `sin-evidencia-3` (APROBADO) tal cual en el patrón y el archivo de test, y le suma
los dos arreglos que pidió la revisión 2 de `sin-evidencia-2` (la primera coincidencia y el `exit=66`
documentado en la cabecera).

Hallazgo (revisión 1 de `sin-evidencia-2-r2`, Codex): con el patrón sin anclar del plan
`sin-evidencia-2` (`(^|[^0-9])0 archivos analizados|No tests found|…`), la salida de la propia suite de
tests contiene literalmente «0 archivos analizados», «No tests found» y «0 tests, 0 assertions», así
que con el `verificar.sh` revisado esa verificación termina en `exit=66` y no en `exit=0`: el plan y
los nombres exactos de sus propios tests son incompatibles. No hay forma de tener a la vez el patrón
exacto del plan, el archivo de test exacto del plan y una evidencia verde producida por el script
revisado. La resolución es la del plan `sin-evidencia-3`: el patrón anclado a la forma real de la
salida de las herramientas, con un archivo de test cuyos nombres no llevan las frases literales.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/verificar.sh` (constante `PATRON_SIN_EVIDENCIA_FIJO`):
  con el patrón sin ancar, el nombre de un test que cita la frase dispara el aviso sobre la salida
  de la propia suite (falso positivo: `ok 1 se1: … «0 archivos analizados» …`).
- Formas reales: `universal-pattern-detector` imprime `Alcance:  diff contra <sha> · 0 archivos analizados · semgrep: …`;
  Pest imprime `   INFO  No tests found.`; PHPUnit imprime `No tests executed!` y `OK (0 tests, 0 assertions)`, al
  principio de la línea. `verificar.sh` no antepone nada a esas líneas (`_con_prefijo` solo marca las `### VERIFICAR`).
- `grep -m1 -oE` devuelve **todas** las coincidencias de la primera línea que casa: con dos coincidencias
  en la misma línea el aviso «SIN EVIDENCIA» salía partido en dos líneas, y la segunda sin el prefijo
  `| verificar.sh:` que lo identifica. El aviso tiene que llevar una sola línea.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: una expresión regular y un `head -n1`.

## Reglas para el constructor

- Solo este worktree. Archivos: `skills/minimax-con-arquitecto-claude/scripts/verificar.sh`,
  `skills/minimax-con-arquitecto-claude/tests/verificar-sin-evidencia.bats` y
  `skills/minimax-con-arquitecto-claude/SKILL.md`.
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar` o `criticar`; `gh`; push; commitear algo
  bajo `.superpowers/`; editar `verificacion.txt` a mano o con `tee`/`>>`; docker; la suite completa de `tests/`; subir
  `CARGA_MAX_*`; `pkill -f`; `.env`; tocar `~/.config-claude` o sus hooks; inspeccionar procesos ajenos; correr
  verificaciones que este plan no pide. Si una verificación se corta, no se corre encima: `bloqueo.md` y se termina.
- **La evidencia se produce con el script revisado de este worktree**, no con el instalado en
  `~/.config-claude` (que es anterior a este trabajo y no sabe del `exit=66`):
  `bash skills/minimax-con-arquitecto-claude/scripts/verificar.sh <slug> <N|final> [--rojo] '<comando>'`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: patrón anclado y aviso de una línea

**Criterios de aceptación:**
1. La constante queda exactamente:
   `readonly PATRON_SIN_EVIDENCIA_FIJO='· 0 archivos analizados|^[[:space:]]*(INFO[[:space:]]+)?No tests (found|executed)|^[[:space:]]*OK \(0 tests, 0 assertions\)'`
2. El aviso usa **la primera coincidencia** de la salida (`grep -m1 -oE … | head -n1`): con dos
   coincidencias en la misma línea, `verificacion.txt` lleva **una** línea
   `| verificar.sh: SIN EVIDENCIA: <primera coincidencia> (…)`.
3. La cabecera «Salidas:» documenta el `66` (comando que salió 0 en modo verde pero cuya salida dice
   que no analizó nada).
4. `tests/verificar-sin-evidencia.bats`: el contenido exacto de abajo (se1 a se8; ningún nombre de
   test lleva las frases literales).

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

@test "se8: una salida con dos coincidencias deja el aviso en una sola línea" {
  run bash "$V" demo 1 "printf 'Alcance: diff · $CERO · $CERO\n'"
  [ "$status" -eq 66 ]
  [ "$(grep -c '^| verificar.sh: SIN EVIDENCIA: ' "$W/verificacion.txt")" -eq 1 ]
  [ "$(grep -c '^| verificar.sh: SIN EVIDENCIA: .*(el comando salió 0 sin analizar nada; no cuenta como verde)$' "$W/verificacion.txt")" -eq 1 ]
  [ "$(wc -l < "$W/verificacion.txt")" -eq 4 ]
}
```

**Verificación:**
- Rojo: `bash skills/minimax-con-arquitecto-claude/scripts/verificar.sh sin-evidencia-2-r3 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/verificar-sin-evidencia.bats'` ≠ 0
  (se8 falla mientras el aviso no lleve solo la primera coincidencia).
- Verde: `bash skills/minimax-con-arquitecto-claude/scripts/verificar.sh sin-evidencia-2-r3 1 'bash skills/minimax-con-arquitecto-claude/scripts/verificar.sh sin-evidencia-2-r3-auto 1 "bats skills/minimax-con-arquitecto-claude/tests/verificar-sin-evidencia.bats skills/minimax-con-arquitecto-claude/tests/verificar-senales.bats skills/minimax-con-arquitecto-claude/tests/verificar-senales-cuelgue.bats skills/minimax-con-arquitecto-claude/tests/verificar-abiertos.bats && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/verificar.sh"'` sale 0.
  (La suite corre **dentro** del `verificar.sh` revisado, con un slug aparte: así se prueba que la
  salida de una suite verde no da `exit=66` con el patrón anclado.)

## Tarea 2: SKILL.md

El párrafo de `verificar.sh` dice `<primera coincidencia>` y aclara que del aviso se guarda una sola
línea por verificación.

**Verificación:**
- Verde: `bash skills/minimax-con-arquitecto-claude/scripts/verificar.sh sin-evidencia-2-r3 2 'grep -qF "SIN EVIDENCIA" skills/minimax-con-arquitecto-claude/SKILL.md && grep -qF "exit=66" skills/minimax-con-arquitecto-claude/SKILL.md && bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats'` sale 0.

## Verificación final

- `bash skills/minimax-con-arquitecto-claude/scripts/verificar.sh sin-evidencia-2-r3 final 'red-team-fuzzer .'`
- `bash skills/minimax-con-arquitecto-claude/scripts/verificar.sh sin-evidencia-2-r3 final 'test -z "$(git diff --name-only 532aa0b..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/verificar\.sh|tests/verificar-sin-evidencia\.bats|SKILL\.md)")"'`

## Cambios al plan (respecto de `sin-evidencia-3`, que este plan toma como base)

1. El criterio 2 de `sin-evidencia-3` («nada más cambia en `verificar.sh`») se amplía con los dos
   arreglos de la revisión 2 de `sin-evidencia-2`: el aviso toma **solo la primera coincidencia**
   (`head -n1`) y la cabecera documenta el `exit=66`. El primero lo pide el criterio 3 de
   `sin-evidencia-2`, que `sin-evidencia-3` hereda por referencia («la primera coincidencia»).
2. El archivo de test suma `se8`, que cubre ese primer arreglo (dos coincidencias en la misma línea →
   una sola línea de aviso). El resto (se1 a se7) es el de `sin-evidencia-3`, con `CERO` y el patrón
   anclado.
3. La verificación se hace con el script **de este worktree**, no con el instalado: el instalado es
   anterior al `exit=66` y no puede registrar el `66` (por eso las corridas viejas salían `exit=0`
   aunque la salida no tuviera nada que analizar).

## Nota del sellado (2026-12-10)

Este carril se sella sin crítica de plan (`ARQ_CRITICA_PLAN=0`) porque **ningún crítico pudo
responder**: la cadena por defecto es copilot → deepseek → opus y en esta sesión copilot no tiene
entidad para este repo («sin-entidad»), deepseek devolvió HTTP 402 (sin saldo) y opus no está
disponible en una sesión MiniMax («sesion-minimax»). El plan que se sella es el plan `sin-evidencia-3`
(APROBADO) con las amendments de la sección anterior, que son las que piden las revisiones 2 y 4 de
`sin-evidencia-2`. El motivo queda aquí, como pide el propio script.

Motivo del carril r3: `verificacion.txt` es de solo anexar, así que la evidencia de `sin-evidencia-2`
y la de `sin-evidencia-2-r2` no se pueden dejar limpias; este carril la vuelve a hacer desde cero.

## Fuera de alcance

- `universal-pattern-detector` en la verificación final de este plan: sobre un diff de bash y bats sale
  «0 archivos analizados» (no lee esos archivos), así que no es evidencia. La compuerta de entrega
  instalada lo exige cuando cambia código; ese punto solo se resuelve instalando la compuerta que
  acepta un plan que declara «## Sin universal-pattern-detector» (`feature/aprobado-modelo`), que
  requiere la aprobación de César.
- Instalar en `~/.config-claude` (Brain, con aprobación de César).
- `--rojo` falso por «no hay tests» y la compuerta.

PLAN_LISTO
