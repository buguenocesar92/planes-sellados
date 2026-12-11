# Plan aserciones-vendor: «(0 assertions)» es sin evidencia y vendor/ enlazado no se verifica

Worktree: `/home/cesar/ai-worktrees/config-claude-aserciones`, rama `feature/sin-evidencia-aserciones`, sacada de
`feature/aprobado-modelo` en `b184941` (suite completa en verde: 396/396).

Hallazgos (dev-8a, 3-dic):
1. dev-da, nucleo-comun-r2: todos los tests con base se saltaban en SQLite y Pest imprimió
   `Tests:    14 warnings (0 assertions)` con exit 0. `sin-evidencia` solo atrapa `OK (0 tests, 0 assertions)`.
   dev-ec: el patrón tiene que ir anclado; `0 assertions` suelto casa dentro de `1710 assertions`.
2. kit/dev-ec: un `vendor/` que es enlace simbólico a otro árbol hace que Pest resuelva la raíz desde el vendor real y
   corra los tests del OTRO árbol: verde falso.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/verificar.sh:172`: `PATRON_SIN_EVIDENCIA_FIJO` no cubre el resumen de
  Pest con `(0 assertions)` precedido de warnings/skipped/risky, ni el de PHPUnit `Tests: N, Assertions: 0, …`.
- `verificar.sh:105-112`: calcula `raiz` y entra en ella; nada mira si `raiz/vendor` es un enlace.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: ampliar una expresión regular y una guarda de entrada.

## Reglas para el constructor

- Solo este worktree. Archivos: `skills/minimax-con-arquitecto-claude/scripts/verificar.sh`,
  `skills/minimax-con-arquitecto-claude/tests/verificar-aserciones-vendor.bats` (nuevo, contenido exacto, no se
  modifica) y `skills/minimax-con-arquitecto-claude/SKILL.md` (una frase en el párrafo de SIN EVIDENCIA y una sobre
  vendor/).
- Si otro test existente falla solo por este cambio, no se toca: `bloqueo.md` con su nombre y salida.
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar` o `criticar`; `gh`; push; commitear algo
  bajo `.superpowers/`; editar `verificacion.txt` a mano o con `tee`/`>>`; docker; subir `CARGA_MAX_*`; `pkill -f`;
  `.env`; tocar `~/.config-claude` o sus hooks; inspeccionar procesos ajenos; correr verificaciones que este plan no
  pide. Si una verificación se corta, no se corre encima: `bloqueo.md` y se termina.
- Toda verificación con `bash $S/verificar.sh aserciones-vendor <N|final> [--rojo] '<comando exacto de este plan>'`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: «(0 assertions)» y «Assertions: 0» son sin evidencia; vendor/ enlazado se rechaza

**Criterios de aceptación:**
1. `PATRON_SIN_EVIDENCIA_FIJO` agrega dos alternativas (las actuales se conservan tal cual):
   `^[[:space:]]*Tests:.*\(0 assertions\)` y `^[[:space:]]*Tests: [0-9]+, Assertions: 0[,.]`.
2. Guarda de vendor, después de entrar en `raiz` y **antes** de tomar el candado y de anexar nada: si `raiz/vendor` es
   un enlace simbólico, stderr
   `verificar.sh: vendor/ es un enlace a <destino de readlink>: los tests correrían en otro árbol; instala las dependencias en este worktree (composer install con carga-segura)`
   y sale **67** sin escribir en `verificacion.txt` ni en el espejo. Un `vendor/` real (directorio) o ausente no cambia
   nada.
3. `tests/verificar-aserciones-vendor.bats`, contenido exacto:

```bash
#!/usr/bin/env bats
# verificar.sh: un resumen de Pest/PHPUnit sin aserciones es «sin evidencia» (exit=66), anclado a la línea
# de resumen; y un vendor/ enlazado a otro árbol se rechaza (67) antes de registrar nada.

bats_require_minimum_version 1.5.0

V="$BATS_TEST_DIRNAME/../scripts/verificar.sh"

setup() {
  T="$BATS_TEST_TMPDIR"
  export XDG_STATE_HOME="$T/state" HOME="$T/home"
  mkdir -p "$HOME"
  R="$T/repo"; git init -q "$R"; cd "$R"
  W="$R/.superpowers/minimax/demo"; mkdir -p "$W"
}

@test "av1: Pest con warnings y (0 assertions) en el resumen queda en exit=66" {
  run bash "$V" demo 1 "printf '\n  Tests:    14 warnings (0 assertions)\n  Duration: 0.80s\n'"
  [ "$status" -eq 66 ]
  [ "$(tail -1 "$W/verificacion.txt")" = '### VERIFICAR fin tarea=1 rojo=0 exit=66' ]
}

@test "av2: Pest con todo saltado y (0 assertions) queda en exit=66" {
  run bash "$V" demo 1 "printf '  Tests:    9 skipped (0 assertions)\n'"
  [ "$status" -eq 66 ]
}

@test "av3: PHPUnit con Assertions: 0 queda en exit=66" {
  run bash "$V" demo 1 "printf 'OK, but there were issues!\nTests: 5, Assertions: 0, Skipped: 5.\n'"
  [ "$status" -eq 66 ]
}

@test "av4: (1710 assertions) y Assertions: 10 son evidencia: exit=0" {
  run bash "$V" demo 1 "printf '  Tests:    2 skipped, 300 passed (1710 assertions)\n'"
  [ "$status" -eq 0 ]
  run bash "$V" demo 2 "printf 'Tests: 5, Assertions: 10, Skipped: 1.\n'"
  [ "$status" -eq 0 ]
  ! grep -q 'SIN EVIDENCIA' "$W/verificacion.txt"
}

@test "av5: una línea que solo cita el resumen (nombre de test) no dispara" {
  run bash "$V" demo 1 "printf 'ok 1 rechaza Tests: 3 warnings (0 assertions) citado\n'"
  [ "$status" -eq 0 ]
}

@test "av6: vendor/ enlazado a otro árbol: sale 67 y no registra nada" {
  mkdir -p "$T/otro/vendor"; ln -s "$T/otro/vendor" "$R/vendor"
  run bash "$V" demo 1 "echo no-debe-correr"
  [ "$status" -eq 67 ]
  [[ "$output" == *"vendor/ es un enlace a $T/otro/vendor"* ]]
  [ ! -s "$W/verificacion.txt" ]
}

@test "av7: vendor/ real o ausente no cambia nada" {
  run bash "$V" demo 1 "echo sin-vendor"
  [ "$status" -eq 0 ]
  mkdir "$R/vendor"
  run bash "$V" demo 2 "echo con-vendor-real"
  [ "$status" -eq 0 ]
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh aserciones-vendor 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/verificar-aserciones-vendor.bats'` ≠ 0
  (test commiteado antes del código).
- Verde: `bash $S/verificar.sh aserciones-vendor 1 'env -u ARQUITECTO_CADENA -u CLAUDE_REVISOR_MODEL -u CLAUDE_ARQUITECTO_MODEL carga-segura aserciones-vendor -- bats skills/minimax-con-arquitecto-claude/tests/'` sale 0
  (suite completa de la skill).

## Tarea 2: SKILL.md

En el párrafo de SIN EVIDENCIA: también un resumen de Pest/PHPUnit sin aserciones. Una frase nueva: `verificar.sh`
rechaza con 67, sin registrar, si `vendor/` es un enlace (las dependencias se instalan en cada worktree).

**Verificación:**
- Verde: `bash $S/verificar.sh aserciones-vendor 2 'grep -qF "0 assertions" skills/minimax-con-arquitecto-claude/SKILL.md && grep -qF "vendor/" skills/minimax-con-arquitecto-claude/SKILL.md && grep -qF "67" skills/minimax-con-arquitecto-claude/SKILL.md && bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats'` sale 0.

## Sin universal-pattern-detector: el diff es bash, bats y Markdown; el detector analiza 0 archivos aquí

## Verificación final

- `bash $S/verificar.sh aserciones-vendor final 'red-team-fuzzer .'`
- `bash $S/verificar.sh aserciones-vendor final 'test -z "$(git diff --name-only b184941..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/verificar\.sh|tests/verificar-aserciones-vendor\.bats|SKILL\.md)")"'`

## Fuera de alcance

- Que la compuerta conozca el 67 (no hay bloque: no hay nada que juzgar).
- Detectar otros enlaces (node_modules, .venv): carril aparte si hace falta.
- Instalar en `~/.config-claude` (Brain, con aprobación de César).

## Crítica externa

No hubo crítico disponible en la cadena automática (código 6) y ANTIGRAVITY DIRECTO no respondió dentro de la espera operativa; se sella con `ARQ_CRITICA_PLAN=0` por autorización expresa del encargo del 11-dic-2026. No se obtuvo una respuesta crítica para incorporar.

PLAN_LISTO
