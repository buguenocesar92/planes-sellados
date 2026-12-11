# Plan sin-detector: la compuerta acepta la ausencia de universal-pattern-detector solo si el plan sellado lo declara

Worktree: `/home/cesar/ai-worktrees/config-claude-sin-detector`, rama `feature/compuerta-sin-detector`, sacada de
`feature/sin-evidencia` en `58e5421`. Se instala junto con `sin-evidencia` (dev-8a, 2-dic): sin esto, los carriles de
solo hooks o shell quedan trabados.

Hallazgo (2-dic): con `sin-evidencia`, `universal-pattern-detector` sobre un diff que no sabe leer (bash sin extensión,
solo `.bats`; casos reales: hefesto-scaffold #207, ui #22, este mismo carril) sale `exit=66`. La compuerta exige ese
escáner con salida 0 siempre que cambió código, así que esos carriles no pueden entregarse nunca.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:170-185` (regla 5): si cambió algo que no es
  `.md`/`.txt`/`docs/`/`.superpowers/`, exige `red-team-fuzzer` **y** `universal-pattern-detector` con salida 0, sin
  excepción posible.
- `scripts/claude-arquitecto.sh:1108-1110`: la compuerta ya recibe `"$STATE/plan.md"`, la copia sellada en el estado
  (fuera del repo, donde el constructor no escribe). El `plan.md` del worktree no interviene.
- `comprobar-entrega.sh:154-159`: el `awk` de la regla 4 ya distingue líneas dentro de bloques de código.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: una condición más en una regla existente.

## Reglas para el constructor

- Solo este worktree. Archivos: `skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh` (solo la regla 5 y
  el comentario de reglas), `skills/minimax-con-arquitecto-claude/tests/comprobar-entrega-sin-detector.bats` (nuevo,
  contenido exacto, no se modifica) y `skills/minimax-con-arquitecto-claude/SKILL.md` (un párrafo).
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar` o `criticar`; `gh`; push; commitear algo
  bajo `.superpowers/`; editar `verificacion.txt` a mano o con `tee`/`>>`; docker; la suite completa de `tests/`; subir
  `CARGA_MAX_*`; `pkill -f`; `.env`; tocar `~/.config-claude` o sus hooks; inspeccionar procesos ajenos; correr
  verificaciones que este plan no pide. Si una verificación se corta, no se corre encima: `bloqueo.md` y se termina.
- Toda verificación con `bash $S/verificar.sh sin-detector <N|final> [--rojo] '<comando exacto de este plan>'`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: excepción declarada en el plan sellado

**Criterios de aceptación:**
1. En la regla 5, `universal-pattern-detector` deja de exigirse si el plan recibido como primer argumento tiene, **fuera
   de bloques de código** (mismo criterio que el `awk` de la regla 4), una línea que case con
   `^## Sin universal-pattern-detector:[[:space:]]*[^[:space:]]` (encabezado más un motivo no vacío).
2. `red-team-fuzzer` se sigue exigiendo siempre que cambió código. La excepción no se extiende a ningún otro escáner.
3. Nada más cambia en la compuerta.
4. `tests/comprobar-entrega-sin-detector.bats`, contenido exacto:

```bash
#!/usr/bin/env bats
# comprobar-entrega.sh: universal-pattern-detector puede faltar solo si el plan SELLADO lo declara con
# «## Sin universal-pattern-detector: <motivo>» fuera de un bloque de código. red-team-fuzzer sigue obligatorio.
load aislar
SCRIPT="$BATS_TEST_DIRNAME/../scripts/comprobar-entrega.sh"
ARQ="$BATS_TEST_DIRNAME/../scripts/claude-arquitecto.sh"

setup() {
  aislar_entorno
  cd "$BATS_TEST_TMPDIR"
  : > v.txt; : > sin.txt
  printf 'scripts/x.sh\n' > cam.txt
}

plan() { printf '## Diagnóstico\nx\n%b## Tarea 1: a\nPLAN_LISTO\n' "${1:-}" > plan.md; }
bloque() { printf '### VERIFICAR inicio tarea=%s rojo=%s cmd=%s\nsalida\n### VERIFICAR fin tarea=%s rojo=%s exit=%s\n' "$1" "$2" "$3" "$1" "$2" "$4" >> v.txt; }
correr() { run bash "$SCRIPT" plan.md v.txt cam.txt sin.txt; }

@test "sd1: sin declaración, falta el detector y se rechaza" {
  plan; bloque 1 0 'bats t' 0; bloque final 0 'red-team-fuzzer .' 0
  correr
  [ "$status" -eq 1 ]
  [[ "$output" == *"Falta el escáner universal-pattern-detector"* ]]
}

@test "sd2: con la declaración y su motivo, la ausencia del detector pasa" {
  plan '## Sin universal-pattern-detector: el diff es solo bash sin extensión\n'
  bloque 1 0 'bats t' 0; bloque final 0 'red-team-fuzzer .' 0
  correr
  [ "$status" -eq 0 ]
  [ -z "$output" ]
}

@test "sd3: la declaración dentro de un bloque de código no cuenta" {
  plan '```\n## Sin universal-pattern-detector: ejemplo\n```\n'
  bloque 1 0 'bats t' 0; bloque final 0 'red-team-fuzzer .' 0
  correr
  [ "$status" -eq 1 ]
  [[ "$output" == *"Falta el escáner universal-pattern-detector"* ]]
}

@test "sd4: la declaración sin motivo no cuenta" {
  plan '## Sin universal-pattern-detector:   \n'
  bloque 1 0 'bats t' 0; bloque final 0 'red-team-fuzzer .' 0
  correr
  [ "$status" -eq 1 ]
  [[ "$output" == *"Falta el escáner universal-pattern-detector"* ]]
}

@test "sd5: la declaración no exime a red-team-fuzzer" {
  plan '## Sin universal-pattern-detector: solo bash\n'
  bloque 1 0 'bats t' 0
  correr
  [ "$status" -eq 1 ]
  [[ "$output" == *"Falta el escáner red-team-fuzzer"* ]]
  [[ "$output" != *"universal-pattern-detector"* ]]
}

@test "sd6: con la declaración, un detector corrido que dio 66 (sin evidencia) no rechaza" {
  plan '## Sin universal-pattern-detector: solo bash\n'
  bloque 1 0 'bats t' 0; bloque final 0 'red-team-fuzzer .' 0; bloque final 0 'universal-pattern-detector --with-semgrep .' 66
  correr
  [[ "$output" != *"Falta el escáner universal-pattern-detector"* ]]
}

@test "sd7: la compuerta lee la copia sellada del estado, no el plan del worktree" {
  grep -qF '"$STATE/plan.md" "$WORK/verificacion.txt"' "$ARQ"
}
```

**Nota sobre sd6:** la regla 3 (último bloque verde de cada comando con 0) puede seguir rechazando el bloque con 66;
sd6 solo exige que no aparezca el motivo «Falta el escáner universal-pattern-detector». Si la regla 3 rechaza, ese es
el comportamiento correcto: quien declara la excepción no corre el detector.

**Verificación:**
- Rojo: `bash $S/verificar.sh sin-detector 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/comprobar-entrega-sin-detector.bats'` ≠ 0
  (test commiteado antes del código).
- Verde: `bash $S/verificar.sh sin-detector 1 'bats skills/minimax-con-arquitecto-claude/tests/comprobar-entrega-sin-detector.bats skills/minimax-con-arquitecto-claude/tests/comprobar-entrega.bats && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh'` sale 0.

## Tarea 2: SKILL.md

Un párrafo junto al de la compuerta de entrega: cuando el diff no tiene nada que `universal-pattern-detector` sepa leer
(y con `sin-evidencia` daría `exit=66`), el arquitecto escribe en el plan, antes de sellar,
`## Sin universal-pattern-detector: <motivo>`; la compuerta lo lee de la copia sellada del estado, así que el
constructor no puede agregarlo; `red-team-fuzzer` sigue siendo obligatorio.

**Verificación:**
- Verde: `bash $S/verificar.sh sin-detector 2 'grep -qF "## Sin universal-pattern-detector:" skills/minimax-con-arquitecto-claude/SKILL.md && bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats'` sale 0.

## Sin universal-pattern-detector: el diff es solo bash (`comprobar-entrega.sh`), bats y Markdown; el detector analiza 0 archivos aquí (visto en sin-evidencia-2 y -3)

## Verificación final

- `bash $S/verificar.sh sin-detector final 'red-team-fuzzer .'`
- `bash $S/verificar.sh sin-detector final 'test -z "$(git diff --name-only 58e5421..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/comprobar-entrega\.sh|tests/comprobar-entrega-sin-detector\.bats|SKILL\.md)")"'`

## Fuera de alcance

- `universal-pattern-detector` en este carril (declarado arriba). La compuerta **instalada** todavía no conoce la
  declaración: el arquitecto lo resuelve en la revisión, no el constructor.
- Que el detector lea archivos sin extensión (es otra herramienta).
- Instalar en `~/.config-claude` (Brain, con aprobación de César; junto con `sin-evidencia`).

PLAN_LISTO
