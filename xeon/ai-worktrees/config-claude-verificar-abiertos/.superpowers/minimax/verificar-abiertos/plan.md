# Plan verificar-abiertos: verificar.sh no anexa nada sobre un bloque cortado

Worktree: `/home/cesar/ai-worktrees/config-claude-verificar-abiertos`, rama `feature/verificar-abiertos`, sacada de
`feature/compuerta-marcas` en `c9da98b` (aprobada por Codex, pendiente de instalación).

Pedido de dev-8a (2-dic): hoy, en tres carriles más (sg-catalogo, pos-reglas, calidad), un constructor relanzado
«retiró» a mano un `### VERIFICAR inicio` sin su `fin`. La compuerta de `revisar` lo rechaza tarde. Si `verificar.sh`
mismo se niega a anexar mientras haya un bloque abierto, el constructor no gana nada con «limpiar»: la única salida es
un slug nuevo.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/verificar.sh:104`: anexa el `inicio` sin mirar si la última marca del
  archivo es un `inicio` sin `fin`. Un bloque cortado (constructor muerto, `kill`, cuota) queda abierto y la siguiente
  verificación anexa encima.
- Un bloque abierto puede ser también una verificación **en curso** del mismo slug (otro proceso). Sin un candado no
  se distinguen: hace falta uno que viva lo que dure la verificación.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una guarda al principio de un script lineal.

## Diseño

1. Candado: `flock -n` sobre `verificar.lock` en el directorio del espejo (el estado del slug, fuera del repo); si ese
   directorio no se pudo crear, en el directorio de `verificacion.txt` (`.verificar.lock`, que no casa con
   `verificacion*`). El descriptor queda abierto hasta que el script termina.
2. Si el candado no se obtiene: hay otra verificación del slug en curso → stderr
   `verificar.sh: otra verificación en curso para <slug>; espera a que termine.` y salida **75**. No se anexa nada ni
   se escribe `bloqueo.md`.
3. Con el candado tomado: la última línea de `verificacion.txt` que empieza **exactamente** con `### VERIFICAR `
   (las de la salida van con `| ` delante y no cuentan). Si es un `inicio`, el bloque está cortado → stderr
   `verificar.sh: bloque abierto en verificacion.txt (línea <N>: <la línea>): la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero.`,
   se anexa ese mismo texto con fecha ISO a `<dir de verificacion.txt>/bloqueo.md`, y salida **65** (también con
   `--rojo`). No se corre el comando ni se toca `verificacion.txt` ni el espejo.
4. Todo lo demás de `verificar.sh` queda igual.

## Reglas para el constructor

- Solo este worktree. Archivos: `skills/minimax-con-arquitecto-claude/scripts/verificar.sh`,
  `skills/minimax-con-arquitecto-claude/tests/verificar-abiertos.bats` (nuevo, contenido exacto de abajo, no se
  modifica) y `skills/minimax-con-arquitecto-claude/SKILL.md` (un párrafo).
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar` o `criticar`; `gh` en cualquier forma;
  push; commitear algo bajo `.superpowers/`; editar `verificacion.txt` a mano o con `tee`/`>>`; docker; la suite
  completa de `tests/` (sin carga en el Xeon: solo los archivos bats de cada verificación); subir `CARGA_MAX_*`;
  `pkill -f`; `.env`; tocar `~/.config-claude` (instalación viva) o sus hooks; inspeccionar procesos ajenos.
- Toda verificación con `bash $S/verificar.sh verificar-abiertos <N|final> [--rojo] '<comando exacto de este plan>'`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: la guarda

Crear `skills/minimax-con-arquitecto-claude/tests/verificar-abiertos.bats` con este contenido exacto (commit del test
antes del código, para el rojo):

```bash
#!/usr/bin/env bats
# verificar.sh no anexa nada si verificacion.txt tiene un inicio sin fin (bloque cortado), y no
# confunde un bloque cortado con otra verificación del mismo slug que sigue en curso.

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

@test "va1: sin bloque abierto verifica como siempre y no escribe bloqueo.md" {
  run bash "$V" demo 1 'echo hola'
  [ "$status" -eq 0 ]
  grep -qx '### VERIFICAR fin tarea=1 rojo=0 exit=0' "$W/verificacion.txt"
  [ ! -e "$W/bloqueo.md" ]
}

@test "va2: con un inicio sin fin no corre el comando, no anexa, sale 65 y escribe bloqueo.md" {
  printf '### VERIFICAR inicio tarea=1 rojo=0 cmd=sleep 99\nsalida a medias\n' > "$W/verificacion.txt"
  antes="$(sha256sum < "$W/verificacion.txt")"
  run bash "$V" demo 1 'echo no-debe-correr'
  [ "$status" -eq 65 ]
  [ "$(sha256sum < "$W/verificacion.txt")" = "$antes" ]
  [[ "$output" == *"bloque abierto"* ]]
  [[ "$output" == *"rehaz con un slug r2 y evidencia desde cero"* ]]
  [[ "$output" != *"no-debe-correr"* ]]
  grep -q 'rehaz con un slug r2 y evidencia desde cero' "$W/bloqueo.md"
}

@test "va3: el espejo tampoco recibe nada cuando hay un bloque abierto" {
  bash "$V" demo 1 'echo uno'
  e="$(espejo)"; [ -n "$e" ]
  printf '### VERIFICAR inicio tarea=2 rojo=0 cmd=x\n' | tee -a "$W/verificacion.txt" >> "$e"
  antes="$(sha256sum < "$e")"
  run bash "$V" demo 2 'echo dos'
  [ "$status" -eq 65 ]
  [ "$(sha256sum < "$e")" = "$antes" ]
}

@test "va4: una salida que imprime '### VERIFICAR inicio' (queda con '| ') no cuenta como bloque abierto" {
  run bash "$V" demo 1 'printf "### VERIFICAR inicio tarea=9 rojo=0 cmd=falso\n"'
  [ "$status" -eq 0 ]
  run bash "$V" demo 2 'echo sigue'
  [ "$status" -eq 0 ]
  [ ! -e "$W/bloqueo.md" ]
}

@test "va5: con otra verificación del mismo slug en curso sale 75, sin anexar ni escribir bloqueo.md" {
  bash "$V" demo 1 'sleep 3' & pid=$!
  for i in $(seq 1 50); do grep -q 'cmd=sleep 3' "$W/verificacion.txt" 2>/dev/null && break; sleep 0.1; done
  run bash "$V" demo 1 'echo segundo'
  wait "$pid"
  [ "$status" -eq 75 ]
  [[ "$output" == *"otra verificación en curso"* ]]
  [ ! -e "$W/bloqueo.md" ]
  ! grep -q 'cmd=echo segundo' "$W/verificacion.txt"
}

@test "va6: --rojo con un bloque abierto también sale 65, no 0" {
  printf '### VERIFICAR inicio tarea=1 rojo=1 cmd=x\n' > "$W/verificacion.txt"
  run bash "$V" demo 1 --rojo 'false'
  [ "$status" -eq 65 ]
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh verificar-abiertos 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/verificar-abiertos.bats'` ≠ 0.
- Verde: `bash $S/verificar.sh verificar-abiertos 1 'bats skills/minimax-con-arquitecto-claude/tests/verificar-abiertos.bats skills/minimax-con-arquitecto-claude/tests/verificar.bats && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/verificar.sh'` sale 0.

## Tarea 2: documentarlo

En `SKILL.md`, junto al párrafo de `verificar.sh` / `verificacion.espejo`: `verificar.sh` no anexa nada si la última
marca de `verificacion.txt` es un `inicio` sin `fin` (sale 65 y deja el motivo en `bloqueo.md`: rehacer con un slug r2),
y sale 75 si otra verificación del mismo slug está en curso. Deben aparecer literal `bloque abierto` y `75`.

**Verificación:**
- Verde: `bash $S/verificar.sh verificar-abiertos 2 'grep -qF "bloque abierto" skills/minimax-con-arquitecto-claude/SKILL.md && grep -qF "75" skills/minimax-con-arquitecto-claude/SKILL.md && bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats'` sale 0.

## Tarea 3: la guarda es por slug (pedido de dev-8a)

Agregar al final de `skills/minimax-con-arquitecto-claude/tests/verificar-abiertos.bats` este bloque exacto (commit del
test antes de cualquier cambio de código, si hiciera falta alguno):

```bash
@test "va7: un bloque abierto en demo no bloquea al slug demo-r2" {
  printf '### VERIFICAR inicio tarea=1 rojo=0 cmd=x\n' > "$W/verificacion.txt"
  run bash "$V" demo 1 'echo uno'
  [ "$status" -eq 65 ]
  run bash "$V" demo-r2 1 'echo dos'
  [ "$status" -eq 0 ]
  grep -qx '### VERIFICAR fin tarea=1 rojo=0 exit=0' "$R/.superpowers/minimax/demo-r2/verificacion.txt"
  [ ! -e "$R/.superpowers/minimax/demo-r2/bloqueo.md" ]
}

@test "va8: una verificación en curso de demo no frena a demo-r2 (el candado es por slug)" {
  bash "$V" demo 1 'sleep 3' & pid=$!
  for i in $(seq 1 50); do grep -q 'cmd=sleep 3' "$W/verificacion.txt" 2>/dev/null && break; sleep 0.1; done
  run bash "$V" demo-r2 1 'echo paralelo'
  wait "$pid"
  [ "$status" -eq 0 ]
}
```

**Verificación:**
- Verde: `bash $S/verificar.sh verificar-abiertos 3 'bats skills/minimax-con-arquitecto-claude/tests/verificar-abiertos.bats'` sale 0.

## Verificación final

- `bash $S/verificar.sh verificar-abiertos final 'red-team-fuzzer .'`
- `bash $S/verificar.sh verificar-abiertos final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh verificar-abiertos final 'test -z "$(git diff --name-only c9da98b..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/verificar\.sh|tests/verificar-abiertos\.bats|SKILL\.md)")"'`

## Fuera de alcance

- La compuerta de `revisar` para bloques interrumpidos (ya está en `compuerta-interrumpidos`).
- Limpiar o archivar bloques abiertos de carriles existentes (no se hace nunca: slug nuevo).
- Instalar en `~/.config-claude` (Brain, con aprobación de César).

PLAN_LISTO
