# Plan verificar-senales: un verificar.sh matado cierra su bloque, y el constructor no corta a los 10 minutos

Worktree: `/home/cesar/ai-worktrees/config-claude-verificar-senales`, rama `feature/verificar-senales`, sacada de
`feature/verificar-abiertos` en `8c48c30` (aprobada por Codex; trae las tres compuertas).

Causa raíz hallada por dev-8a (2-dic) de casi todos los «inicio sin fin» del día (dev-6d, dev-a4, studio): la
herramienta Bash del constructor headless corta a los 10 minutos por omisión, y `verificar.sh` espera más que eso por
el cupo de `carga-segura`. El proceso muere entre el `inicio` y el `fin`.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh:80`: `claude -p …` corre sin
  `BASH_DEFAULT_TIMEOUT_MS` ni `BASH_MAX_TIMEOUT_MS` (variables de entorno de Claude Code para el tope de la herramienta
  Bash): el constructor hereda el tope de 10 minutos.
- `skills/minimax-con-arquitecto-claude/scripts/verificar.sh:114`: la tubería del comando corre en primer plano y no hay
  `trap`. Si el script recibe SIGTERM/SIGINT/SIGHUP, muere sin escribir el `fin` y deja el bloque abierto (que desde
  `verificar-abiertos` bloquea el slug con 65). Ojo: bash no ejecuta un `trap` hasta que termina la orden en primer
  plano; para que la señal se atienda en el acto, la tubería tiene que correr en segundo plano y el script esperarla
  con `wait` (que sí se interrumpe).
- La propuesta de escribir el `inicio` «después de conseguir el cupo de carga-segura» no es viable: el cupo lo toma el
  comando que `verificar.sh` ejecuta (`~/bin/carga-segura … -- bats …`), no `verificar.sh`. Queda fuera de alcance.
- SIGKILL no se puede atrapar: para ese caso queda la guarda de `verificar-abiertos` (slug r2).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: una variable de entorno y un `trap` en un script lineal.

## Reglas para el constructor

- Solo este worktree. Archivos: `scripts/verificar.sh`, `scripts/minimax-construye.sh`, `tests/verificar-senales.bats`
  (nuevo, contenido exacto de abajo, no se modifica), `tests/minimax-construye.bats` o `tests/minimax-cuentas.bats`
  (solo agregar un test), `SKILL.md` (un párrafo). Todo bajo `skills/minimax-con-arquitecto-claude/`.
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar` o `criticar`; `gh` en cualquier forma;
  push; commitear algo bajo `.superpowers/`; editar `verificacion.txt` a mano o con `tee`/`>>`; docker; la suite
  completa de `tests/` (sin carga en el Xeon: solo los archivos bats de cada verificación); subir `CARGA_MAX_*`;
  `pkill -f`; `.env`; tocar `~/.config-claude` (instalación viva) o sus hooks; inspeccionar procesos ajenos; llamar a
  la API real de MiniMax o de Claude en los tests.
- Toda verificación con `bash $S/verificar.sh verificar-senales <N|final> [--rojo] '<comando exacto de este plan>'`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: verificar.sh cierra el bloque si lo matan

**Criterios de aceptación:**
1. `verificar.sh` atrapa TERM, INT y HUP mientras corre el comando: termina el comando en curso (su grupo de procesos o
   sus hijos, sin `pkill -f`), anexa (a `verificacion.txt` y al espejo, con `_anexar`) la línea
   `| verificar.sh: interrumpido por señal <NOMBRE>` y después
   `### VERIFICAR fin tarea=<t> rojo=<r> exit=<128+n>`, y sale con `128+n` (143 para TERM), **también con `--rojo`**
   (una verificación matada nunca cuenta como rojo válido).
2. Sin señales, el comportamiento y la salida quedan idénticos (los tests de `verificar.bats` y
   `verificar-abiertos.bats` siguen en verde).
3. `tests/verificar-senales.bats`, contenido exacto:

```bash
#!/usr/bin/env bats
# verificar.sh matado (TERM/INT/HUP) cierra su bloque con exit=128+n en vez de dejarlo abierto,
# termina el comando en curso y deja el espejo igual al archivo.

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
esperar_inicio() { for i in $(seq 1 50); do grep -q "cmd=$1" "$W/verificacion.txt" 2>/dev/null && return 0; sleep 0.1; done; return 1; }

@test "vs1: SIGTERM cierra el bloque con exit=143, sale 143 y el slug sigue usable" {
  bash "$V" demo 1 "sleep 3; touch $T/despues" & pid=$!
  esperar_inicio 'sleep 3'
  kill -TERM "$pid"
  rc=0; wait "$pid" || rc=$?
  [ "$rc" -eq 143 ]
  [ "$(tail -1 "$W/verificacion.txt")" = '### VERIFICAR fin tarea=1 rojo=0 exit=143' ]
  grep -qx '| verificar.sh: interrumpido por señal TERM' "$W/verificacion.txt"
  sleep 4
  [ ! -e "$T/despues" ]
  cmp "$W/verificacion.txt" "$(espejo)"
  run bash "$V" demo 2 'echo sigue'
  [ "$status" -eq 0 ]
}

@test "vs2: --rojo matado sale 143, no 0" {
  bash "$V" demo 1 --rojo 'sleep 5' & pid=$!
  esperar_inicio 'sleep 5'
  kill -TERM "$pid"
  rc=0; wait "$pid" || rc=$?
  [ "$rc" -eq 143 ]
  [ "$(tail -1 "$W/verificacion.txt")" = '### VERIFICAR fin tarea=1 rojo=1 exit=143' ]
}

@test "vs3: SIGHUP cierra el bloque con exit=129" {
  bash "$V" demo 1 'sleep 5' & pid=$!
  esperar_inicio 'sleep 5'
  kill -HUP "$pid"
  rc=0; wait "$pid" || rc=$?
  [ "$rc" -eq 129 ]
  [ "$(tail -1 "$W/verificacion.txt")" = '### VERIFICAR fin tarea=1 rojo=0 exit=129' ]
}

@test "vs4: sin señales el código del comando pasa igual que antes" {
  run bash "$V" demo 1 'exit 3'
  [ "$status" -eq 3 ]
  [ "$(tail -1 "$W/verificacion.txt")" = '### VERIFICAR fin tarea=1 rojo=0 exit=3' ]
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh verificar-senales 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/verificar-senales.bats'` ≠ 0.
- Verde: `bash $S/verificar.sh verificar-senales 1 'bats skills/minimax-con-arquitecto-claude/tests/verificar-senales.bats skills/minimax-con-arquitecto-claude/tests/verificar-abiertos.bats skills/minimax-con-arquitecto-claude/tests/verificar.bats && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/verificar.sh'` sale 0.

## Tarea 2: el constructor no corta a los 10 minutos

**Criterios de aceptación:**
1. `minimax-construye.sh`, antes de lanzar `claude -p`: `export BASH_DEFAULT_TIMEOUT_MS="${ARQ_BASH_TIMEOUT_MS:-3600000}"`
   y `export BASH_MAX_TIMEOUT_MS="${ARQ_BASH_TIMEOUT_MS:-3600000}"`, con `ARQ_BASH_TIMEOUT_MS` validado como entero
   positivo (si no, `die` con un mensaje claro y sin lanzar nada).
2. Un test nuevo en el archivo bats que ya simula `claude` para `minimax-construye.sh` (`minimax-construye.bats` o
   `minimax-cuentas.bats`) comprueba, con el `claude` simulado registrando su entorno, que el proceso recibe
   `BASH_DEFAULT_TIMEOUT_MS=3600000` y `BASH_MAX_TIMEOUT_MS=3600000`, y que `ARQ_BASH_TIMEOUT_MS=1200000` los cambia
   a ese valor. Ningún test existente se modifica.

**Verificación:**
- Verde: `bash $S/verificar.sh verificar-senales 2 'bats skills/minimax-con-arquitecto-claude/tests/minimax-construye.bats skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats && grep -q "BASH_MAX_TIMEOUT_MS" skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh'` sale 0.

## Tarea 3: documentarlo

En `SKILL.md`, junto al párrafo de `verificar.sh`: si a `verificar.sh` lo matan con TERM/INT/HUP cierra el bloque con
`exit=128+n` (no es un rojo válido; se vuelve a verificar), SIGKILL deja el bloque abierto (slug r2), y el constructor
corre con `BASH_DEFAULT_TIMEOUT_MS`/`BASH_MAX_TIMEOUT_MS` en una hora (`ARQ_BASH_TIMEOUT_MS` lo cambia). Deben aparecer
literal `ARQ_BASH_TIMEOUT_MS` y `128+n`.

**Verificación:**
- Verde: `bash $S/verificar.sh verificar-senales 3 'grep -qF ARQ_BASH_TIMEOUT_MS skills/minimax-con-arquitecto-claude/SKILL.md && grep -qF "128+n" skills/minimax-con-arquitecto-claude/SKILL.md && bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats'` sale 0.

## Verificación final

- `bash $S/verificar.sh verificar-senales final 'red-team-fuzzer .'`
- `bash $S/verificar.sh verificar-senales final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh verificar-senales final 'test -z "$(git diff --name-only 8c48c30..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/verificar\.sh|scripts/minimax-construye\.sh|tests/verificar-senales\.bats|tests/minimax-construye\.bats|tests/minimax-cuentas\.bats|SKILL\.md)")"'`

## Fuera de alcance

- Escribir el `inicio` después del cupo de `carga-segura` (no viable: el cupo lo toma el comando).
- Los lanzadores fuera de la skill (`~/Dev/reports/.../claude-sub-construye.sh` y similares): no están versionados; se
  les agrega la misma exportación aparte.
- Instalar en `~/.config-claude` (Brain, con aprobación de César).

PLAN_LISTO
