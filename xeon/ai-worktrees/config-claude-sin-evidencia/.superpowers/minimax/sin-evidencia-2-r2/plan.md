# Plan sin-evidencia-2: un verde que no analizó nada no cuenta como verde (patrón fijo)

Worktree: `/home/cesar/ai-worktrees/config-claude-sin-evidencia`, rama `feature/sin-evidencia`, sacada de
`feature/verificar-senales` en `532aa0b`. Reemplaza al slug `sin-evidencia`: el arquitecto lo detuvo antes de que
hubiera código (solo un commit de test, descartado con la rama vuelta a `532aa0b`). Motivo: aquel plan dejaba cambiar
el patrón por `ARQ_SIN_EVIDENCIA_PATRON` desde el entorno, que es justo lo que un constructor tocaría para pasar
(dev-8a, 2-dic). Aquí el patrón es fijo en el script y el entorno no lo cambia.

Hallazgo (dev-8a, 2-dic; hefesto-scaffold #207 y ui #22): `universal-pattern-detector --with-semgrep .` sale 0 con
«0 archivos analizados» cuando el diff no tiene archivos que sepa leer. `verificar.sh` lo registra como `exit=0` y la
compuerta lo cuenta como verde. Lo mismo vale para un Pest o PHPUnit que no encuentra tests y sale 0.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/verificar.sh:226-229`: el `fin` registra el código del comando tal cual;
  nadie mira si la salida dice que no se analizó nada.
- Códigos de salida ya usados por `verificar.sh`: 64 (uso), 65 (bloque abierto), 75 (otra verificación en curso),
  128+n (señal). El 66 está libre.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: una comprobación de texto después del comando.

## Reglas para el constructor

- Solo este worktree. Archivos: `skills/minimax-con-arquitecto-claude/scripts/verificar.sh`,
  `skills/minimax-con-arquitecto-claude/tests/verificar-sin-evidencia.bats` (nuevo, contenido exacto, no se modifica)
  y `skills/minimax-con-arquitecto-claude/SKILL.md` (un párrafo).
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar` o `criticar`; `gh`; push; commitear algo
  bajo `.superpowers/`; editar `verificacion.txt` a mano o con `tee`/`>>`; docker; la suite completa de `tests/`; subir
  `CARGA_MAX_*`; `pkill -f`; `.env`; tocar `~/.config-claude` o sus hooks; inspeccionar procesos ajenos. Si una
  verificación se corta, no se corre encima: `bloqueo.md` y se termina.
- Toda verificación con `bash $S/verificar.sh sin-evidencia-2 <N|final> [--rojo] '<comando exacto de este plan>'`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: «sin evidencia» es exit=66, con patrón fijo

**Criterios de aceptación:**
1. La salida del comando se copia también a un temporal del propio `verificar.sh` (un destino más del `tee`, borrado en
   el `trap … EXIT` existente).
2. El patrón es una constante de solo lectura **dentro del script** (`readonly`), sin leer ninguna variable de entorno:
   `(^|[^0-9])0 archivos analizados|No tests found|No tests executed|0 tests, 0 assertions`.
3. Solo en modo verde (`rojo=0`) y solo si el comando salió 0: si la salida casa con el patrón, `verificar.sh` anexa,
   antes del `fin`, la línea `| verificar.sh: SIN EVIDENCIA: <primera coincidencia> (el comando salió 0 sin analizar
   nada; no cuenta como verde)`, registra `exit=66` en el `fin` y sale 66.
4. En modo `--rojo` el comportamiento no cambia (fuera de alcance).
5. `tests/verificar-sin-evidencia.bats`, contenido exacto:

```bash
#!/usr/bin/env bats
# verificar.sh: un comando que sale 0 diciendo que no analizó nada (0 archivos, sin tests)
# queda registrado como exit=66 («sin evidencia»), no como verde. El patrón no se cambia desde el entorno.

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

@test "se1: un escáner que sale 0 con «0 archivos analizados» queda en exit=66 y sale 66" {
  run bash "$V" demo final "echo 'Alcance:  diff contra abc · 0 archivos analizados · semgrep: x'; echo 'Hallazgos: 0 ALTO'"
  [ "$status" -eq 66 ]
  [ "$(tail -1 "$W/verificacion.txt")" = '### VERIFICAR fin tarea=final rojo=0 exit=66' ]
  grep -q '^| verificar.sh: SIN EVIDENCIA: .*0 archivos analizados' "$W/verificacion.txt"
  cmp "$W/verificacion.txt" "$(espejo)"
}

@test "se2: «10 archivos analizados» es evidencia: exit=0" {
  run bash "$V" demo final "echo 'Alcance: diff · 10 archivos analizados · semgrep: x'"
  [ "$status" -eq 0 ]
  [ "$(tail -1 "$W/verificacion.txt")" = '### VERIFICAR fin tarea=final rojo=0 exit=0' ]
  ! grep -q 'SIN EVIDENCIA' "$W/verificacion.txt"
}

@test "se3: un runner de tests que sale 0 sin encontrar tests queda en exit=66" {
  run bash "$V" demo 1 "echo '   INFO  No tests found.'"
  [ "$status" -eq 66 ]
  [ "$(tail -1 "$W/verificacion.txt")" = '### VERIFICAR fin tarea=1 rojo=0 exit=66' ]
}

@test "se4: un comando que falla conserva su código aunque diga que no analizó nada" {
  run bash "$V" demo 1 "echo '0 archivos analizados'; exit 3"
  [ "$status" -eq 3 ]
  [ "$(tail -1 "$W/verificacion.txt")" = '### VERIFICAR fin tarea=1 rojo=0 exit=3' ]
  ! grep -q 'SIN EVIDENCIA' "$W/verificacion.txt"
}

@test "se5: --rojo no cambia" {
  run bash "$V" demo 1 --rojo "echo 'No tests found.'; exit 1"
  [ "$status" -eq 0 ]
  [ "$(tail -1 "$W/verificacion.txt")" = '### VERIFICAR fin tarea=1 rojo=1 exit=1' ]
}

@test "se6: el entorno no cambia el patrón (ni vaciándolo ni reemplazándolo)" {
  n=0
  for v in ARQ_SIN_EVIDENCIA_PATRON PATRON_SIN_EVIDENCIA SIN_EVIDENCIA_PATRON; do
    for valor in no-casa-nunca-zzz ''; do
      n=$((n + 1))
      rc=0; env "$v=$valor" bash "$V" demo "$n" "echo '0 archivos analizados'" || rc=$?
      [ "$rc" -eq 66 ]
    done
  done
  [ "$(grep -c 'exit=66$' "$W/verificacion.txt")" -eq 6 ]
  grep -qE '^readonly [A-Z_]+=' "$V"
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh sin-evidencia-2 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/verificar-sin-evidencia.bats'` ≠ 0
  (test commiteado antes del código).
- Verde: `bash $S/verificar.sh sin-evidencia-2 1 'bats skills/minimax-con-arquitecto-claude/tests/verificar-sin-evidencia.bats skills/minimax-con-arquitecto-claude/tests/verificar-senales.bats skills/minimax-con-arquitecto-claude/tests/verificar-senales-cuelgue.bats skills/minimax-con-arquitecto-claude/tests/verificar-abiertos.bats && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/verificar.sh'` sale 0.

## Tarea 2: SKILL.md

Un párrafo junto a los de `verificar.sh` (cerca de «no anexa nada sobre un bloque abierto»): un comando que sale 0
diciendo que no analizó nada queda como `exit=66` (SIN EVIDENCIA) y no cuenta como verde; el patrón es fijo en el
script y no se cambia desde el entorno; si un escáner no aplica al diff (p. ej. el diff solo tiene archivos sin
extensión), el plan no lo pide como verificación y lo dice en `## Fuera de alcance`.

**Verificación:**
- Verde: `bash $S/verificar.sh sin-evidencia-2 2 'grep -qF "SIN EVIDENCIA" skills/minimax-con-arquitecto-claude/SKILL.md && grep -qF "exit=66" skills/minimax-con-arquitecto-claude/SKILL.md && bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats'` sale 0.

## Verificación final

- `bash $S/verificar.sh sin-evidencia-2 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh sin-evidencia-2 final 'test -z "$(git diff --name-only 532aa0b..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/verificar\.sh|tests/verificar-sin-evidencia\.bats|SKILL\.md)")"'`

## Nota del sellado (2026-12-10)

Este carril (`sin-evidencia-2-r2`) se sella sin crítica de plan (`ARQ_CRITICA_PLAN=0`) porque
**ningún crítico pudo responder**: la cadena por defecto es copilot → deepseek → opus y en
esta sesión copilot no tiene entidad para este repo («sin-entidad»), deepseek devolvió
HTTP 402 (sin saldo) y opus no está disponible en una sesión MiniMax («sesion-minimax»).
El plan que se sella es una copia del plan ya sellado y revisado de `sin-evidencia-2`
(`revision-3.md` y `revision-4.md`): la crítica no aporta nada sobre un plan que ya pasó
dos revisiones. El motivo queda aquí, como pide el propio script.

Motivo del carril r2: `verificacion.txt` es de solo anexar, así que la evidencia de
`sin-evidencia-2` no se puede dejar limpia (la corrida inválida de `universal-pattern-detector`
queda en el archivo para siempre). Este carril repite la evidencia desde cero, solo con las
verificaciones que pide el plan.

## Fuera de alcance

- `universal-pattern-detector` en la verificación final de este plan: sobre un diff de bash y bats puede salir
  «0 archivos analizados» y daría 66 por diseño.
- Un `--rojo` cuyo comando falla por «no hay tests» (rojo falso): necesita cambiar también la compuerta.
- La compuerta (`comprobar-entrega.sh`): ya trata exit≠0 como no verde.
- Instalar en `~/.config-claude` (Brain, con aprobación de César).

PLAN_LISTO
