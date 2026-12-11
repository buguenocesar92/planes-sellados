# Plan: hefesto-determinismo-100 (v3, replan por ítems [REPETIDO])

Capa determinista (sin LLM) de la skill `minimax-con-arquitecto-claude`: estado y locks con Redis (y disco de respaldo), cuota por dominio, ejecutor de rondas con freno, mantenimiento con systemd (sin activar) y suite de un solo comando.

- **Repo:** `~/.config-claude`. **Worktree:** `/home/cesar/ai-worktrees/hefesto-determinismo-100`. **Rama:** `feature/determinismo-100`. **Base:** `7f7b9b1`.
- `K=skills/minimax-con-arquitecto-claude` (relativo a la raíz del worktree). `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Todos los comandos se corren **desde la raíz del worktree**.
- **Pedido:** César, 7-dic, alcance completo. La deduplicación de lecturas queda fuera (exige un hook en `settings.json`).

## Datos de cliente: no

Solo código de la skill. Los contadores leen `cwd` y `usage` de los transcripts, nunca `message.content`.

**Zona sensible: sí (Tarea 2, `scripts/contexto/semaforo-lib.sh`).** Ese archivo filtra modelos para `proveedores.sh` y `criticos.sh` (`semaforo-lib.sh:4-5`). Hace falta `confirmar` de otra casa que no sea Codex.

## ORDEN DE TRABAJO DE ESTA RONDA (leer primero)

En las rondas 4 y 5 el diff incremental quedó **vacío**: no se commiteó nada. Las Tareas 0 a 5 ya están construidas y commiteadas (commits `0ebe260`..`c86d6ad`). En esta ronda se hacen **solo** estos pasos, en este orden. Cada paso termina en un commit. No declares la ronda terminada si `git log --oneline c86d6ad..HEAD` muestra menos de 5 commits.

1. Tarea 1-bis: corregir `estado.sh:88` (+ test nuevo `det-estado-aviso.bats`).
2. Tarea 4-bis: heredoc con comillas en `instalar-timers.sh` (+ `di3` endurecido y `di8` nuevo en `det-invariantes.bats`).
3. Tarea 5-bis: `run-all.sh` cuenta bien los omitidos y mira el código de salida de bats (+ ra3, ra4 y ra5).
4. Tarea 6: sección nueva en `SKILL.md` (+ test nuevo `det-skill-doc.bats`).
5. Verificación final: los 7 comandos de «Verificación final», **todos** con `verificar.sh`.

Reglas de cada paso: primero el test en rojo con `bash $S/verificar.sh hefesto-determinismo-100 <N> --rojo '<cmd>'`, luego el cambio, luego el verde con `bash $S/verificar.sh hefesto-determinismo-100 <N> '<cmd>'`, luego `git commit --only -- <rutas> -m "<mensaje en español>"`. Nunca uses `git stash`. Nunca edites `verificacion.txt` a mano.

## Diagnóstico

Estado actual (leído en el worktree, HEAD `c86d6ad`):

- `$K/scripts/determinista/estado.sh:28`: `error() { printf 'estado.sh: %s\n' "$*" >&2; }`. Concatena sus argumentos y no los usa como formato.
- `$K/scripts/determinista/estado.sh:88`: `error "Redis no respondió (%s): se usa el disco" "$(_redis_mascarado)"`. Sale el `%s` literal y la URL queda pegada al final. Se llega a esa línea desde `estado.sh:343` cuando `_lock_redis` devuelve 2 (Redis respondió PING pero falló el SET).
- `$K/scripts/determinista/mant/instalar-timers.sh:13`: `cat <<EOF` sin comillas, con `$UNIDADES` y `$DESTINO` expandidos dentro del heredoc (líneas 16-23).
- `$K/tests/det-invariantes.bats:52`: `di3` acepta cualquier heredoc, con o sin comillas (`grep -nE "<<'?EOF'?"`), así que no detecta el ítem anterior.
- `$K/tests/run-all.sh:27`: `grep -cE '^ok [0-9]+'` también cuenta como verdes las líneas TAP `ok N … # skip …`.
- `$K/tests/run-all.sh:29`: `grep -cE '^# skip'` da siempre 0, porque en TAP el skip va en la misma línea del `ok`.
- `$K/tests/run-all.sh:26`: no guarda el código de salida de `bats`, así que un archivo que bats no puede correr, y que no emite `not ok`, pasa como verde.
- `$K/SKILL.md`: no tiene cambios desde `7f7b9b1`. No documenta `estado.sh`, `cuota.sh`, `ronda.sh`, el código 76 ni las variables nuevas. La sección `## Reglas` empieza en la línea 366.
- `$K/tests/aislar.bash:24-26` ya desarma las variables nuevas, y `semaforo-lib.sh` ya está modificado (Tarea 2). Por eso el chequeo `--diff-filter=M` falla hoy solo porque falta `SKILL.md`.
- En `verificacion.txt` falta, en la tanda `final`: `shellcheck` con `tests/run-all.sh`, el chequeo de archivos modificados, `ruff check` de `cuota_por_cwd.py` y `universal-pattern-detector`.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: son scripts CLI con funciones puras y correcciones puntuales. El respaldo de Redis a disco es una condición, no un Adapter.

## Invariantes (tests en `tests/det-invariantes.bats`, ya existe)

- **I1.** Archivos del repo que no se tocan (lista `PROTEGIDOS` de `det-invariantes.bats:16-23`): `CLAUDE.md`, `settings.json`, `bin/carga-segura`, `$K/scripts/verificar.sh`, `$K/scripts/contexto/simbolos.sh` y `$K/scripts/ci-github.sh`. `strix-guard`, `pre-push` y `fusionar.sh` no existen en este repo. Archivos existentes que **sí** pueden cambiar: solo `$K/SKILL.md`, `$K/tests/aislar.bash` y `$K/scripts/contexto/semaforo-lib.sh`.
- **I2.** En `$K/scripts/determinista/` no hay `hooksPath`, `rsync`, `git (push|merge|tag|branch -d)`, `gh pr` ni `worktree remove`. `systemctl --user enable|start` solo aparece dentro de un `cat <<'EOF'` de instrucciones. Nada se escribe fuera de `$ARQ_GLOBAL`, `$BATS_TEST_TMPDIR` o `.superpowers/`.
- **I3.** Ningún archivo generado asigna valores a la URL de Redis, a la API key de MiniMax ni al token de GitHub. La contraseña de Redis nunca se imprime: se muestra `redis://***@host`.
- **I4.** No hay copias entre `~/Dev/personal` y `~/Dev/muni`.
- **I5.** `simbolos.sh` no cambia. `BRIEF.md` y `simbolos.map` no se pisan.

---

## Tarea 0: `tests/det-invariantes.bats` — CUMPLIDA (se amplía en la Tarea 4-bis)

Ya existe, con di1 a di7. Verificación: `bats $K/tests/det-invariantes.bats`. Los cambios a este archivo van en la Tarea 4-bis.

## Tarea 1: `scripts/determinista/estado.sh` — CUMPLIDA salvo el aviso (ver Tarea 1-bis)

Contrato vigente (no cambiar):
- Subcomandos: `lock <recurso> <ttl_s>`, `unlock <recurso>`, `incr <dominio> <unidades>`, `set <dominio> <unidades>`, `get <dominio>`, `perfil [ruta]` y `backend`.
- Códigos de salida: 0 bien, 1 ocupado, 64 inválido.
- `ttl_s` cumple `^[1-9][0-9]{0,4}$` y `unidades` cumple `^[0-9]{1,15}$`.
- Dominios: `personal` y `muni`; `desconocido` solo para `set` y `get`.
- El dueño es `ESTADO_DUENO` o `${PPID}@host`, y cumple `^[A-Za-z0-9@._-]{1,128}$`.
- Rutas: `$ARQ_GLOBAL/det/{locks,cuota}`.
- La contraseña se separa con `^(rediss?)://([^:@/]*):([^@/]*)@(.+)$` y va en `REDISCLI_AUTH`.
- En `EVAL`, el dueño va como `ARGV[1]` y la clave como `KEYS[1]`.

Verificación: `bats $K/tests/det-estado.bats` (es1 a es12).

### Tarea 1-bis: el aviso de Redis caído (ítem 4 [REPETIDO])

**Archivos:**
- Modificar `$K/scripts/determinista/estado.sh`, **solo la línea 88**.
- Crear `$K/tests/det-estado-aviso.bats`.

**Paso 1: crear el test** `$K/tests/det-estado-aviso.bats` con este contenido exacto:

```bash
#!/usr/bin/env bats
# estado.sh: el aviso de Redis caido a mitad de camino.
#
# Un redis-cli FALSO responde PONG al PING y falla en todo lo demas: es un Redis que se cae
# entre el PING y el SET. El aviso tiene que mostrar la URL mascarada, sin un '%s' literal y
# sin la contraseña.

bats_require_minimum_version 1.5.0

load aislar

K="$BATS_TEST_DIRNAME/.."
ESTADO="$K/scripts/determinista/estado.sh"

setup() {
  aislar_entorno
  export ARQ_GLOBAL="$BATS_TEST_TMPDIR/g"
  export XDG_STATE_HOME="$BATS_TEST_TMPDIR/s"
  mkdir -p "$BATS_TEST_TMPDIR/bin"
  cat > "$BATS_TEST_TMPDIR/bin/redis-cli" <<'FALSO'
#!/usr/bin/env bash
for a in "$@"; do
  if [[ "$a" == "PING" ]]; then echo PONG; exit 0; fi
done
exit 1
FALSO
  chmod +x "$BATS_TEST_TMPDIR/bin/redis-cli"
  export PATH="$BATS_TEST_TMPDIR/bin:$PATH"
}

@test "ea1: el aviso de Redis caido muestra la URL mascarada, sin %s literal ni contraseña" {
  local userinfo="usuario:falsa"
  printf -v REDIS_URL 'redis://%s@127.0.0.1:6390' "$userinfo"
  export REDIS_URL
  export ESTADO_DUENO=a
  run --separate-stderr bash "$ESTADO" lock recurso-ea1 30
  [ "$status" -eq 0 ] || { echo "status=$status stderr=$stderr"; return 1; }
  [[ "$stderr" == *"Redis no respondió (redis://***@127.0.0.1:6390): se usa el disco"* ]] || { echo "stderr: $stderr"; return 1; }
  [[ "$stderr" != *"%s"* ]] || { echo "stderr con %s literal: $stderr"; return 1; }
  [[ "$stderr$output" != *"falsa"* ]] || { echo "la contraseña se filtró"; return 1; }
  [ -f "$ARQ_GLOBAL/det/locks/recurso-ea1.meta" ]
}
```

**Paso 2: el rojo.**
`bash $S/verificar.sh hefesto-determinismo-100 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/det-estado-aviso.bats'`
Esperado: sale 0, porque el test falló, y en la salida aparece `not ok 1 ea1`.

**Paso 3: el cambio.** En `estado.sh`, reemplazar la línea 88 completa:

```bash
  error "Redis no respondió (%s): se usa el disco" "$(_redis_mascarado)"
```
por:
```bash
  error "Redis no respondió ($(_redis_mascarado)): se usa el disco"
```
No toques ninguna otra línea de `estado.sh`. Para comprobarlo: `git diff --stat -- skills/minimax-con-arquitecto-claude/scripts/determinista/estado.sh` muestra `1 insertion(+), 1 deletion(-)`.

**Paso 4: el verde.**
- `bash $S/verificar.sh hefesto-determinismo-100 1 'bats skills/minimax-con-arquitecto-claude/tests/det-estado-aviso.bats'` → `ok 1 ea1…` y salida 0.
- `bash $S/verificar.sh hefesto-determinismo-100 1 'bats skills/minimax-con-arquitecto-claude/tests/det-estado.bats'` → sin `not ok` y salida 0.

**Paso 5: el commit.**
`git commit --only -- skills/minimax-con-arquitecto-claude/scripts/determinista/estado.sh skills/minimax-con-arquitecto-claude/tests/det-estado-aviso.bats -m "Capa determinista: el aviso de Redis caído muestra la URL mascarada"`
Si el test es un archivo nuevo, antes hay que hacer `git add` de esa ruta.

**Aceptación:**
- ea1 en verde.
- `grep -n '(%s)' $K/scripts/determinista/estado.sh` no imprime nada.

## Tarea 2: cuota por dominio y semáforo — CUMPLIDA (zona sensible)

Contrato vigente:
- `cuota.sh sync`, `cuota.sh estado [dominio]` y `cuota.sh color <ruta>`. `color` lee el contador guardado, sin correr `sync`. Si el dominio es `desconocido` o no hay límite, no imprime nada y sale con 0.
- `cuota_por_cwd.py` importa `_archivos`, `_dirs`, `_lineas`, `_cuenta_entrada` y `_hoy` de `semaforo.py`, y nunca llama a `main()`.
- En `semaforo-lib.sh`, el bloque `ARQ_SEMAFORO_DOMINIO=1` va antes de la guarda del límite vacío y falla abierto.

Verificación: `bats $K/tests/det-cuota.bats` y `ruff check $K/scripts/determinista/cuota_por_cwd.py`. No tocar.

## Tarea 3: `scripts/determinista/ronda.sh` — CUMPLIDA

Contrato vigente:
- `ronda.sh <slug> <N|final> '<comando>'`, `reset <slug> <tarea>`, `paquete <slug>` y `stack <repo>`.
- El freno sale con 76. Los códigos 64, 65 y 75 de `verificar.sh` se propagan y no cuentan como intento.
- Rutas: `$ARQ_GLOBAL/det/rondas/<id>/<slug>/<tarea>.n` y `resets.log`.
- `paquete` lee `base.txt` del estado.

Verificación: `bats $K/tests/det-ronda.bats`. No tocar.

## Tarea 4: mantenimiento (systemd, SIN ACTIVAR) — CUMPLIDA salvo el heredoc (ver Tarea 4-bis)

Contrato vigente:
- Scripts en `mant/`: `locks-vencidos.sh`, `worktrees-prune.sh`, `simbolos-drift.sh` y `cuota-rollover.sh`, con sus unidades en `$K/systemd/`.
- `instalar-timers.sh` solo imprime.

Verificación: `bats $K/tests/det-mant.bats`.

### Tarea 4-bis: `instalar-timers.sh` con `<<'EOF'` y `di3`/`di8` (ítem 5 [REPETIDO])

**Archivos:**
- Modificar `$K/scripts/determinista/mant/instalar-timers.sh`.
- Modificar `$K/tests/det-invariantes.bats`: la línea 52, y agregar di8 al final.

**Paso 1: endurecer di3.** En `det-invariantes.bats`, la línea 52 dice hoy:
```bash
      heredoc="$(sed -n "1,$((numero - 1))p" "$archivo" | grep -nE "<<'?EOF'?" | tail -1 | cut -d: -f1)"
```
Reemplazarla por:
```bash
      heredoc="$(sed -n "1,$((numero - 1))p" "$archivo" | grep -nF "<<'EOF'" | tail -1 | cut -d: -f1)"
```

**Paso 2: agregar di8** al final de `det-invariantes.bats`, con este contenido exacto:

```bash
@test "di8: instalar-timers.sh usa un heredoc con comillas e imprime las rutas fuera de el" {
  local it="$K/scripts/determinista/mant/instalar-timers.sh"
  [ -f "$it" ]
  run grep -cF "cat <<'EOF'" "$it"
  [ "$status" -eq 0 ] || { echo "falta cat <<'EOF'"; return 1; }
  run grep -nE '<<-?[[:space:]]*EOF' "$it"
  [ "$status" -eq 1 ] || { echo "heredoc sin comillas: $output"; return 1; }
  mkdir -p "$BATS_TEST_TMPDIR/h"
  run env HOME="$BATS_TEST_TMPDIR/h" bash "$it"
  [ "$status" -eq 0 ]
  [[ "$output" == *'install -Dm644 "$UNIDADES/locks-vencidos.service"'* ]] || { echo "$output"; return 1; }
  [[ "$output" == *"UNIDADES="*"/systemd"* ]] || { echo "$output"; return 1; }
  [[ "$output" == *"DESTINO="*"/h/.config/systemd/user"* ]] || { echo "$output"; return 1; }
  [ ! -e "$BATS_TEST_TMPDIR/h/.config/systemd/user" ]
}
```

**Paso 3: el rojo.**
`bash $S/verificar.sh hefesto-determinismo-100 4 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/det-invariantes.bats'`
Esperado: sale 0 y aparecen `not ok … di3` y `not ok … di8`.

**Paso 4: reescribir `instalar-timers.sh` entero** con este contenido exacto:

```bash
#!/usr/bin/env bash
# instalar-timers.sh: imprime los comandos para instalar y activar los timers de mantenimiento.
#
# NO copia nada y NO activa nada: las unidades las activa César, a mano. Un timer que corre
# cada quince minutos no se activa sin que alguien lo decida.
#
# Las rutas se imprimen FUERA del heredoc (con printf %q); el heredoc va con comillas
# (<<'EOF') para que nada de su texto se expanda: los comandos usan "$UNIDADES" y "$DESTINO"
# literales, definidos por las dos primeras lineas impresas.
set -uo pipefail

K="$(cd "$(dirname "${BASH_SOURCE[0]}")/../../.." && pwd)"
UNIDADES="$K/systemd"
DESTINO="$HOME/.config/systemd/user"

printf '# Las unidades de mantenimiento de la skill (no se instalan solas).\n'
printf 'UNIDADES=%q\n' "$UNIDADES"
printf 'DESTINO=%q\n' "$DESTINO"
cat <<'EOF'
# Copiar:
install -Dm644 "$UNIDADES/locks-vencidos.service"  "$DESTINO/locks-vencidos.service"
install -Dm644 "$UNIDADES/locks-vencidos.timer"    "$DESTINO/locks-vencidos.timer"
install -Dm644 "$UNIDADES/worktrees-prune.service" "$DESTINO/worktrees-prune.service"
install -Dm644 "$UNIDADES/worktrees-prune.timer"   "$DESTINO/worktrees-prune.timer"
install -Dm644 "$UNIDADES/simbolos-drift.service"  "$DESTINO/simbolos-drift.service"
install -Dm644 "$UNIDADES/simbolos-drift.timer"    "$DESTINO/simbolos-drift.timer"
install -Dm644 "$UNIDADES/cuota-rollover.service"  "$DESTINO/cuota-rollover.service"
install -Dm644 "$UNIDADES/cuota-rollover.timer"    "$DESTINO/cuota-rollover.timer"

# Activar (esto lo decides tu):
systemctl --user daemon-reload
systemctl --user enable --now locks-vencidos.timer
systemctl --user enable --now worktrees-prune.timer
systemctl --user enable --now simbolos-drift.timer
systemctl --user enable --now cuota-rollover.timer

# Ver como van:
systemctl --user list-timers 'locks-vencidos.timer' 'worktrees-prune.timer' 'simbolos-drift.timer' 'cuota-rollover.timer'
EOF

exit 0
```

**Paso 5: el verde** (los dos comandos tienen que salir con 0):
- `bash $S/verificar.sh hefesto-determinismo-100 4 'bats skills/minimax-con-arquitecto-claude/tests/det-invariantes.bats'`
- `bash $S/verificar.sh hefesto-determinismo-100 4 'bats skills/minimax-con-arquitecto-claude/tests/det-mant.bats'` (mt6 sigue en verde)

**Paso 6: el commit.**
`git commit --only -- skills/minimax-con-arquitecto-claude/scripts/determinista/mant/instalar-timers.sh skills/minimax-con-arquitecto-claude/tests/det-invariantes.bats -m "Capa determinista: instalar-timers imprime con heredoc entre comillas"`

**Aceptación:**
- di1 a di8 en verde.
- `grep -nE '<<-?[[:space:]]*EOF' $K/scripts/determinista/mant/instalar-timers.sh` no imprime nada.

## Tarea 5: `tests/run-all.sh` — se corrige (ítem 3 [REPETIDO])

Contrato:
- Una sola corrida de `bats --tap` por cada archivo `tests/*.bats`. `aislar.bash` no cambia en este punto.
- Cuentan como fallo los `not ok`, y también un archivo cuyo `bats` sale distinto de 0 sin emitir ningún `not ok`.
- Las líneas `ok N … # skip` son omitidos: no cuentan en `ok` y no hacen fallar la salida.
- La salida es 0 solo si no hay fallos.

**Archivos:**
- Reescribir `$K/tests/run-all.sh`.
- Agregar ra3, ra4 y ra5 al final de `$K/tests/det-run-all.bats`.

**Paso 1: agregar al final de `det-run-all.bats`**, sin tocar ra1 ni ra2:

```bash
@test "ra3: un test omitido no cuenta como verde y no rompe la salida" {
  local dir="$BATS_TEST_TMPDIR/omitido"
  mkdir -p "$dir"
  cat > "$dir/omitido.bats" <<'OMITE'
#!/usr/bin/env bats
@test "este se omite" {
  skip "motivo de prueba"
}
OMITE
  run env DET_RUN_ALL_DIR="$dir" bash "$RUN_ALL"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"omitido.bats: ok 0 / fallos 0"* ]] || { echo "$output"; return 1; }
  [[ "$output" == *"omitido.bats: 1 omitidos"* ]] || { echo "$output"; return 1; }
  [[ "$output" == *"Suite en verde (1 omitidos)."* ]] || { echo "$output"; return 1; }
}

@test "ra4: un .bats con error de sintaxis da una salida distinta de 0" {
  local dir="$BATS_TEST_TMPDIR/roto"
  mkdir -p "$dir"
  cat > "$dir/roto.bats" <<'ROTO'
#!/usr/bin/env bats
@test "roto" {
  if true; then
}
ROTO
  run env DET_RUN_ALL_DIR="$dir" bash "$RUN_ALL"
  [ "$status" -ne 0 ] || { echo "el corredor dio 0 con un archivo roto"; echo "$output"; return 1; }
  [[ "$output" == *"FALLOS:"* ]] || { echo "$output"; return 1; }
}

@test "ra5: bats sale distinto de 0 sin ningun 'not ok' y el corredor lo cuenta como fallo" {
  local dir="$BATS_TEST_TMPDIR/sintap" bin="$BATS_TEST_TMPDIR/bin"
  mkdir -p "$dir" "$bin"
  printf '#!/usr/bin/env bats\n@test "x" {\n  true\n}\n' > "$dir/x.bats"
  cat > "$bin/bats" <<'FALSO'
#!/usr/bin/env bash
printf '1..1\nok 1 x\n'
exit 1
FALSO
  chmod +x "$bin/bats"
  run env PATH="$bin:$PATH" DET_RUN_ALL_DIR="$dir" bash "$RUN_ALL"
  [ "$status" -ne 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"el archivo x.bats falló sin TAP"* ]] || { echo "$output"; return 1; }
}
```

**Paso 2: el rojo.**
`bash $S/verificar.sh hefesto-determinismo-100 5 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/det-run-all.bats'`
Esperado: sale 0 y aparecen al menos `not ok … ra3` y `not ok … ra5`. ra4 puede pasar ya: es una guarda.

**Paso 3: reescribir `run-all.sh` entero** con este contenido exacto:

```bash
#!/usr/bin/env bash
# run-all.sh: corre toda la suite de la skill y resume.
#
# Uso: bash tests/run-all.sh
#
# Corre cada archivo .bats por separado (el resumen es por archivo) y sale con 0 solo si no hay
# ningun fallo. En TAP un test omitido sale como 'ok N ... # skip ...': esos se cuentan aparte,
# no son verdes ni fallos. Un archivo cuyo bats sale distinto de 0 sin ningun 'not ok' (error de
# sintaxis, bats roto) cuenta como un fallo.
#
# DET_RUN_ALL_DIR: corre otra carpeta de tests en vez de la de la skill. Lo usa det-run-all.bats
# (si no, ese test se llamaria a si mismo sin fin).
#
# Sin `set -e`: los tests que fallan tienen que quedar anotados, no cortan la corrida.
set -uo pipefail

K="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
DIR="${DET_RUN_ALL_DIR:-$K/tests}"

fallos=0
omitidos=0
saltados=()

for archivo in "$DIR"/*.bats; do
  [[ -e "$archivo" ]] || continue
  nombre="$(basename "$archivo")"
  salida="$(bats --tap "$archivo" 2>&1)"
  rc=$?
  ok="$(printf '%s\n' "$salida" | grep -E '^ok [0-9]+' | grep -vcE '# skip' || true)"
  no="$(printf '%s\n' "$salida" | grep -cE '^not ok [0-9]+' || true)"
  skip="$(printf '%s\n' "$salida" | grep -cE '^ok [0-9]+ .*# skip' || true)"
  printf '%s: ok %s / fallos %s\n' "$nombre" "$ok" "$no"
  if (( no > 0 )); then
    fallos=$(( fallos + no ))
    printf '%s\n' "$salida" | grep -E '^not ok' || true
  elif (( rc != 0 )); then
    fallos=$(( fallos + 1 ))
    printf 'el archivo %s falló sin TAP (bats salió con %s)\n' "$nombre" "$rc"
    printf '%s\n' "$salida" | tail -n 5
  fi
  if (( skip > 0 )); then
    omitidos=$(( omitidos + skip ))
    saltados+=("$nombre: $skip omitidos")
  fi
done

if [[ "${#saltados[@]}" -gt 0 ]]; then
  printf '\nOmitidos (no cuentan como verde ni como fallo):\n'
  printf '  %s\n' "${saltados[@]}"
fi

if (( fallos > 0 )); then
  printf '\nFALLOS: %s\n' "$fallos"
  exit 1
fi

printf '\nSuite en verde (%s omitidos).\n' "$omitidos"
exit 0
```

**Paso 4: el verde.**
- `bash $S/verificar.sh hefesto-determinismo-100 5 'bats skills/minimax-con-arquitecto-claude/tests/det-run-all.bats'` → ra1 a ra5 `ok` y salida 0.
- `bash $S/verificar.sh hefesto-determinismo-100 5 'shellcheck -x skills/minimax-con-arquitecto-claude/tests/run-all.sh'` → sin salida y salida 0.

**Paso 5: el commit.**
`git commit --only -- skills/minimax-con-arquitecto-claude/tests/run-all.sh skills/minimax-con-arquitecto-claude/tests/det-run-all.bats -m "Capa determinista: run-all no cuenta omitidos como verdes y mira la salida de bats"`

**Aceptación:**
- ra1 a ra5 en verde.
- `bash $K/tests/run-all.sh` imprime en la línea `det-invariantes.bats` un número de `ok` que **no** incluye los omitidos.

## Tarea 6: documentar la capa en `SKILL.md` (ítem 1 [REPETIDO])

**Archivos:**
- Modificar `$K/SKILL.md`: solo se **inserta** una sección, sin borrar nada.
- Crear `$K/tests/det-skill-doc.bats`.

**Paso 1: crear el test** `$K/tests/det-skill-doc.bats` con este contenido exacto:

```bash
#!/usr/bin/env bats
# SKILL.md documenta la capa determinista: subcomandos, freno, variables y timers sin activar.

bats_require_minimum_version 1.5.0

SKILL="$BATS_TEST_DIRNAME/../SKILL.md"

_tiene() { grep -qF -- "$1" "$SKILL" || { echo "falta en SKILL.md: $1"; return 1; }; }

@test "sd1: existe la seccion de la capa determinista" {
  _tiene "## Capa determinista (sin LLM)"
}

@test "sd2: subcomandos de estado.sh" {
  local s
  for s in '`lock <recurso> <ttl_s>`' '`unlock <recurso>`' '`incr <dominio> <unidades>`' \
           '`set <dominio> <unidades>`' '`get <dominio>`' '`perfil [ruta]`' '`backend`'; do
    _tiene "$s" || return 1
  done
}

@test "sd3: subcomandos de cuota.sh" {
  local s
  for s in '`sync`' '`estado [dominio]`' '`color <ruta>`'; do _tiene "$s" || return 1; done
}

@test "sd4: subcomandos de ronda.sh, codigo 76 y resets.log" {
  local s
  for s in 'ronda.sh' '`reset <slug> <tarea>`' '`paquete <slug>`' '`stack <repo>`' \
           'Código 76' 'resets.log' 'El freno es una señal, no una barrera'; do
    _tiene "$s" || return 1
  done
}

@test "sd5: variables nuevas" {
  local s
  for s in '`REDIS_URL`' '`REDISCLI_AUTH`' '`ESTADO_DUENO`' '`ARQ_SEMAFORO_DOMINIO`' \
           '`SEMAFORO_LIMITE_PERSONAL`' '`SEMAFORO_LIMITE_MUNI`' '`RONDA_VERIFICAR`'; do
    _tiene "$s" || return 1
  done
}

@test "sd6: timers sin activar y alcance del color por dominio" {
  _tiene "los timers no quedan activados"
  _tiene '`_semaforo_color_de`'
}
```

**Paso 2: el rojo.**
`bash $S/verificar.sh hefesto-determinismo-100 6 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/det-skill-doc.bats'`
Esperado: sale 0 y aparecen `not ok` de sd1 a sd6.

**Paso 3: insertar la sección.** En `$K/SKILL.md`, la línea 364 termina con «…La aplicación real la hace César, fuera de la construcción.», la 365 está vacía y la 366 es `## Reglas`. Inserta el bloque de abajo **entre la línea 365 y `## Reglas`**, seguido de una línea vacía. El texto va exactamente igual, sin las líneas `~~~` que lo encierran:

~~~markdown
## Capa determinista (sin LLM)

Scripts en `scripts/determinista/`: no llaman a ningún modelo, no hacen push, merge ni tag, no borran ramas ni quitan worktrees. Su estado vive en `$ARQ_GLOBAL/det/` (fuera del repo). Suite completa: `bash tests/run-all.sh`.

### `estado.sh`: locks y contadores

| Subcomando | Qué hace |
|---|---|
| `lock <recurso> <ttl_s>` | Toma el lock. Sale 0 (tomado), 1 (ocupado) o 64 (recurso con `..` o `/` inicial, `ttl_s` fuera de 1 a 99999, dueño inválido) |
| `unlock <recurso>` | Suelta el lock solo si el dueño coincide |
| `incr <dominio> <unidades>` | Suma unidades enteras al contador del día (`personal` o `muni`) |
| `set <dominio> <unidades>` | Guarda el valor absoluto (acepta también `desconocido`) |
| `get <dominio>` | Lee el contador del día |
| `perfil [ruta]` | Imprime `muni`, `personal` o `desconocido` |
| `backend` | Imprime `redis` o `disco` |

- Backend: Redis si `REDIS_URL` está definida y responde `PONG` en menos de 1 s; si no, disco. Si Redis se cae a mitad de camino, la operación pasa a disco y avisa en stderr con la URL mascarada (`redis://***@host`). Nunca falla por Redis caído.
- La contraseña de `REDIS_URL` nunca se imprime ni va en el argv: se separa de la URL y viaja en `REDISCLI_AUTH`, solo en el entorno del subproceso `redis-cli`.
- El dueño del lock es `ESTADO_DUENO`; si no está, `<PPID>@<host>`.

### `cuota.sh`: la cuota de Claude por dominio

| Subcomando | Qué hace |
|---|---|
| `sync` | Reparte lo gastado hoy por dominio (con `cuota_por_cwd.py`, que reutiliza `semaforo.py`) y guarda el total con `estado.sh set` (idempotente) |
| `estado [dominio]` | Imprime `<dominio> <color> <pct> <unidades>/<límite>` |
| `color <ruta>` | Imprime `verde`, `amarillo` o `rojo` según el contador guardado del dominio de la ruta (no corre `sync`) |

- El tope de cada dominio es `SEMAFORO_LIMITE_PERSONAL` o `SEMAFORO_LIMITE_MUNI`; si falta, `SEMAFORO_LIMITE_UNIDADES`.
- Con `ARQ_SEMAFORO_DOMINIO=1`, `semaforo_color` (en `semaforo-lib.sh`) usa el color del dominio de la carpeta actual; si `cuota.sh` falla, sigue el cálculo de siempre. **El color por dominio afecta solo a `semaforo_color`, no a `_semaforo_color_de`**: `semaforo.sh estado` puede mostrar un color distinto del que usa el filtro de la cadena.

### `ronda.sh`: el ejecutor de rondas con freno

| Subcomando | Qué hace |
|---|---|
| `ronda.sh <slug> <N\|final> '<comando>'` | Llama a `verificar.sh` (la evidencia sigue en `verificacion.txt`), cuenta los fallos consecutivos y, si falla, imprime la salida recortada |
| `reset <slug> <tarea>` | Pone el contador en 0 y anota una línea en `resets.log` |
| `paquete <slug>` | Escribe `paquete-revision.md` (diff recortado, archivos y resets) a partir de `base.txt` del estado |
| `stack <repo>` | Imprime los gates sugeridos (phpstan, pest, cargo, tsc, bats); no los ejecuta |

- **Código 76 = freno**: al tercer fallo consecutivo de la misma tarea, `ronda.sh` sale con 76, escribe `freno-<tarea>.md` y no vuelve a ejecutar hasta un `reset`. Los códigos 64, 65 y 75 de `verificar.sh` se propagan y no cuentan como intento.
- **El freno es una señal, no una barrera**: un constructor con `bypassPermissions` puede correr `reset`; lo único que queda es el registro en `resets.log`, que `paquete` incluye.
- `RONDA_VERIFICAR` cambia la ruta de `verificar.sh` (lo usan los tests).

### Mantenimiento: los timers no quedan activados

`scripts/determinista/mant/` trae `locks-vencidos.sh`, `worktrees-prune.sh`, `simbolos-drift.sh` y `cuota-rollover.sh`, con sus unidades en `systemd/`. `instalar-timers.sh` **solo imprime** los comandos para copiarlas y activarlas: los timers no quedan activados; los activa César a mano.

### Variables de la capa determinista

| Variable | Defecto | Uso |
|---|---|---|
| `REDIS_URL` | — | URL de Redis (`redis://` o `rediss://`). Sin ella, todo va a disco |
| `REDISCLI_AUTH` | — | La fija `estado.sh` solo para el subproceso `redis-cli`, con la contraseña separada de la URL |
| `ESTADO_DUENO` | `<PPID>@<host>` | Dueño de los locks de `estado.sh` (`^[A-Za-z0-9@._-]{1,128}$`) |
| `ARQ_SEMAFORO_DOMINIO` | — | `1`: `semaforo_color` usa el color del dominio de la carpeta actual |
| `SEMAFORO_LIMITE_PERSONAL` | `SEMAFORO_LIMITE_UNIDADES` | Tope del dominio `personal` |
| `SEMAFORO_LIMITE_MUNI` | `SEMAFORO_LIMITE_UNIDADES` | Tope del dominio `muni` |
| `RONDA_VERIFICAR` | `scripts/verificar.sh` | Ruta del `verificar.sh` que llama `ronda.sh` |
~~~

Para comprobar que solo se agregaron líneas: `git diff --numstat -- skills/minimax-con-arquitecto-claude/SKILL.md` muestra `<N>	0	…`, con 0 líneas borradas.

**Paso 4: el verde.** Los dos comandos tienen que salir con 0:
- `bash $S/verificar.sh hefesto-determinismo-100 6 'bats skills/minimax-con-arquitecto-claude/tests/det-skill-doc.bats'`
- `bash $S/verificar.sh hefesto-determinismo-100 6 "grep -q 'ronda.sh' skills/minimax-con-arquitecto-claude/SKILL.md && grep -q 'REDIS_URL' skills/minimax-con-arquitecto-claude/SKILL.md"`

**Paso 5: el commit.** Haz `git add` del test nuevo y luego:
`git commit --only -- skills/minimax-con-arquitecto-claude/SKILL.md skills/minimax-con-arquitecto-claude/tests/det-skill-doc.bats -m "Capa determinista: SKILL.md documenta estado, cuota, ronda, freno y variables"`

**Aceptación:**
- sd1 a sd6 en verde.
- `SKILL.md` solo gana líneas.

## Verificación final (ítem 2 [REPETIDO])

Corre los 7 comandos, en este orden, **exactamente** así y desde la raíz del worktree, después del último commit. Todos salen con 0. Si `shellcheck` reporta algo en un archivo de `scripts/determinista/`, corrige ese aviso en ese archivo, haz commit y vuelve a correr **todos** los comandos desde el 1.

```bash
bash $S/verificar.sh hefesto-determinismo-100 final 'bash skills/minimax-con-arquitecto-claude/tests/run-all.sh'
bash $S/verificar.sh hefesto-determinismo-100 final 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/determinista/*.sh skills/minimax-con-arquitecto-claude/scripts/determinista/mant/*.sh skills/minimax-con-arquitecto-claude/tests/run-all.sh'
bash $S/verificar.sh hefesto-determinismo-100 final 'diff <(git diff --name-only --diff-filter=M 7f7b9b1 | LC_ALL=C sort) <(printf "%s\n" skills/minimax-con-arquitecto-claude/SKILL.md skills/minimax-con-arquitecto-claude/scripts/contexto/semaforo-lib.sh skills/minimax-con-arquitecto-claude/tests/aislar.bash | LC_ALL=C sort)'
bash $S/verificar.sh hefesto-determinismo-100 final 'ruff check skills/minimax-con-arquitecto-claude/scripts/determinista/cuota_por_cwd.py'
bash $S/verificar.sh hefesto-determinismo-100 final 'red-team-fuzzer .'
bash $S/verificar.sh hefesto-determinismo-100 final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh hefesto-determinismo-100 final 'command -v redis-server || echo "redis-server no instalado: la ruta con Redis real quedó sin probar"'
```

Salida esperada de cada uno:
1. Termina en `Suite en verde (N omitidos).`, con salida 0.
2. No imprime nada y sale con 0.
3. No imprime nada y sale con 0.
4. `All checks passed!` y salida 0.
5. Salida 0.
6. Salida 0.
7. Una ruta, o la frase de «sin probar»; en los dos casos sale con 0.

Al final, `git status --porcelain` no imprime nada.

**Aceptación global:**
- Los 7 bloques `### VERIFICAR … tarea=final … exit=0` quedan en `verificacion.txt`.
- `git log --oneline c86d6ad..HEAD` muestra al menos los 4 commits de las Tareas 1-bis, 4-bis, 5-bis y 6.

**Para el cierre (lo hace el coordinador, no el constructor):**
- La Tarea 2 es zona sensible: hace falta `confirmar` de otra casa que no sea Codex.
- Si el comando 7 imprimió la frase de «sin probar», el informe de cierre dice que la ruta con Redis real quedó sin probar.

## Cambios al plan

- **Se consolidaron los bloques «Correcciones r2/r3».** Se borraron como texto pegado, junto con las dos líneas sueltas `CRITICA: OBJECIONES`, y sus decisiones quedaron integradas en el contrato de cada tarea: freno 76, rutas `det/`, zona sensible sí, `color <ruta>`, `base.txt`, una sola corrida y otras. Ningún criterio de aceptación cumplido cambia.
- **I1 queda con la lista real del repo** (`det-invariantes.bats:16-23`). `strix-guard`, `pre-push` y `fusionar.sh` no existen en el repo; las rutas fuera del repo las cubre I2.
- **Comando de archivos modificados:** ahora ordena los dos lados con `LC_ALL=C sort`. Con un locale `en_US`, `sort` pone `scripts/…` antes que `SKILL.md` (ignora las mayúsculas), y el `diff` fallaba aunque la lista fuera correcta. El criterio es el mismo: exactamente esos tres archivos.
- **`run-all.sh`:** se agrega al criterio que un archivo cuyo `bats` sale distinto de 0 sin ningún `not ok` cuenta como fallo, como pidió la revisión 5. También se agrega ra5, con un `bats` falso, porque un error de sintaxis (ra4) puede producir `not ok` y no ejercer esa rama.
- **Tests nuevos:** `det-estado-aviso.bats`, para el aviso de Redis caído (no se modifica `det-estado.bats`), y `det-skill-doc.bats`, para que la Tarea 6 tenga un rojo y un verde comprobables además del `grep` de la revisión.
- **Comandos agregados a la verificación final:** `universal-pattern-detector --with-semgrep .`, que exige CLAUDE.md, y la comprobación de `redis-server`, para que el informe de cierre tenga evidencia.

## Fuera de alcance

- Cualquier cambio en `cuota.sh`, `cuota_por_cwd.py`, `ronda.sh`, los scripts de `mant/` distintos de `instalar-timers.sh`, las unidades de `systemd/`, `semaforo-lib.sh`, `aislar.bash`, `det-estado.bats`, `det-cuota.bats`, `det-ronda.bats` y `det-mant.bats`. Excepción: un aviso de `shellcheck` en `scripts/determinista/*.sh`, según la regla de la verificación final.
- En `estado.sh`, cualquier línea distinta de la 88.
- En `SKILL.md`, borrar o reescribir texto existente: solo se inserta la sección nueva.
- Los archivos de I1.
- Deduplicación de lecturas (exige un hook en `.claude/settings.json`).
- Activar los timers, o copiar las unidades a `~/.config/systemd/user`.
- Instalar o configurar un servidor Redis.
- Modificar la consigna del constructor (`minimax-construye.sh`). El freno queda como señal, no como barrera.
- Integración con ChatGPT y Copilot, `tmux-hive`, autopilot y push o release automáticos.
- `git push`, merge, PR y `ronda.sh reset`: el constructor nunca los ejecuta.

## Tarea 7 (r7, pedido de César del 7-dic): casos borde y concurrencia real, SOLO TESTS

Archivo nuevo: `tests/det-bordes.bats`. Sin cambios de código salvo que un test encuentre un bug real. Si lo encuentra, el arreglo va en `scripts/determinista/*` con su test, NUNCA en los 3 archivos existentes ya modificados (`SKILL.md`, `semaforo-lib.sh` y `aislar.bash`), y sin activar systemd.

- **bo1, concurrencia con Redis temporal propio** (mismo arnés que `det-estado.bats`): 2 subprocesos en paralelo (`&` + `wait`), con `ESTADO_DUENO=a` y `ESTADO_DUENO=b`, hacen `lock X 2` sobre el mismo recurso, sincronizados con una barrera de archivo. Exactamente uno sale 0 y el otro sale 1. Después de `sleep 3`, un tercer `lock X` de c sale 0. En Redis no queda ninguna clave `hefesto:lock:*` de a ni de b.
- **bo2:** lo mismo que bo1, pero en modo disco (sin `REDIS_URL`). Además, al final no queda ningún `.lock` ni `.meta` huérfano de a o de b (se limpian al soltar o al vencer).
- **bo3:** 20 `lock` en paralelo del mismo recurso, en los dos backends: exactamente 1 sale 0.
- **bo4, aislamiento de cuota:** `set personal 100` seguido de 50 `incr personal 1` en paralelo deja `get personal`=150 y `get muni` sin cambio; al revés, lo mismo. En los dos backends.
- **bo5, resiliencia:** con el archivo de cuota de disco corrupto (texto basura) o `REDIS_URL` apuntando a un puerto cerrado, `cuota.sh estado muni` y `semaforo_color` (con `ARQ_SEMAFORO_DOMINIO=1`) devuelven `verde` o `desconocido` y salen 0: fallan abiertos.
- **bo6, credenciales:** con `REDIS_URL=redis://:S3cr3t0Prueba@127.0.0.1:<puerto>` y mientras corre un `lock`, `ps -eo args` no muestra `S3cr3t0Prueba`. Lo comprueba un proceso que muestrea `ps` en un bucle mientras el lock está tomado (Redis con `requirepass`). Tampoco aparece en stdout, stderr ni en ningún archivo de `$ARQ_GLOBAL`.
- **bo7, recorte:** una salida de 250 líneas con cabecera y `ERROR final` en la última línea queda en exactamente 38 líneas con el formato de `recortar.sh`, y conserva la cabecera y la línea `ERROR final`.
- **bo8:** `bash tests/run-all.sh` incluye `det-bordes.bats`, sale 0 y no reporta omitidos, salvo bo6 si `redis-server` no admite `requirepass`, en cuyo caso se omite con el motivo y se cuenta aparte.

Verificación: `bats skills/minimax-con-arquitecto-claude/tests/det-bordes.bats` y `bash skills/minimax-con-arquitecto-claude/tests/run-all.sh`.

## Correcciones r7b (VINCULANTES sobre la Tarea 7: crítica de opus)

He revisado el plan contra `estado.sh`, `cuota.sh`, `semaforo-lib.sh`, `recortar.sh` y `det-estado.bats`. La rama ya tiene en `git log` los commits de las Tareas 1-bis, 4-bis, 5-bis, 6 y la verificación final (`55b0e0c`..`d216d87`), así que lo único que queda por construir es la Tarea 7. Ahí están casi todas las objeciones.

## Objeciones

1. **El archivo trae texto ajeno al plan.** La Tarea 7 aparece dos veces (líneas 610-623 y 631-644) y hay dos `` (625 y 646). Las líneas 627-629 son un mensaje de otra sesión: hablan de `hefesto-portal-docs-legal-calendario` y dicen «no lo escribí… ni lo sellé». El constructor puede leer esas líneas como instrucciones.
   **Corrección:** borrar las líneas 625-646 y dejar una sola Tarea 7 seguida de un único `` al final.

2. **«ORDEN DE TRABAJO» (16-26) manda rehacer tareas ya cerradas y deja fuera la Tarea 7.** Dice «En esta ronda se hacen solo estos pasos» y enumera 1-bis, 4-bis, 5-bis, 6 y la verificación final, que ya están en HEAD (`d216d87`). La regla «no declares terminada si `c86d6ad..HEAD` < 5 commits» ya se cumple, así que no sirve de control.
   **Corrección:** reescribir la sección para que diga «Esta ronda: solo la Tarea 7. Las Tareas 0-6 y la verificación final están cumplidas en `55b0e0c`..`d216d87`; no tocarlas». El control pasa a ser «`git log --oneline d216d87..HEAD` muestra al menos 1 commit que agrega `tests/det-bordes.bats`». Las Tareas 1-bis a 6 quedan marcadas como CUMPLIDAS.

3. **La Tarea 7 no trae los tests completos.** CLAUDE.md exige «`## Tarea N` con tests de aceptación completos y comando de verificación». bo1-bo8 son prosa: falta el contenido de `det-bordes.bats`, el paso rojo/verde con `verificar.sh … 7`, el `git add` y el `git commit --only -- …`. Además, para un ejecutor sin criterio, la «barrera de archivo» no está definida.
   **Corrección:** escribir `det-bordes.bats` completo, igual que en las Tareas 1-bis y 6. Declarar que, como son solo tests, no hay paso `--rojo`, o indicar cuál es el rojo esperado. Agregar `bash $S/verificar.sh hefesto-determinismo-100 7 'bats skills/minimax-con-arquitecto-claude/tests/det-bordes.bats'` y el commit exacto.

4. **bo2 falla siempre con el código actual, y su arreglo está prohibido.**
   - `_lock_disco`/`_unlock_disco` crean `$LOCKS/<recurso>.lock` con `exec {fd}>>` (`estado.sh:175,202`) y nunca lo borran.
   - Un `.meta` vencido no se borra: el lock de c lo sobrescribe (`estado.sh:187`).
   - La afirmación «se limpian al soltar o al vencer» es falsa para `.lock`, y para el vencimiento.
   - Borrar el `.lock` (el archivo del `flock`) abre una carrera de unlink que rompe la exclusión mutua.
   - El «Fuera de alcance» (línea 600) además prohíbe tocar cualquier línea de `estado.sh` distinta de la 88, lo que contradice el «el arreglo va en `scripts/determinista/*`» de la Tarea 7.

   **Corrección:** bo2 debe afirmar que, al final, el único `.meta` existente tiene como dueño a `c` y que `<recurso>.lock` puede persistir, porque es el archivo del flock. Además hay que resolver la contradicción: o se autoriza explícitamente qué funciones de `estado.sh` pueden cambiar, o se quita la línea 600 para la Tarea 7.

5. **bo4 en disco falla por diseño: es un bug real con el arreglo prohibido.** `_incr_disco` usa `flock -n` (`estado.sh:279-282`) y sale 1 si hay contención. Con 50 `incr` en paralelo varios fallan y `get personal` da menos de 150. Pasa lo mismo con `_set_disco` (`estado.sh:261`).
   **Corrección:** decidir en el plan si es un bug (y entonces autorizar cambiar `flock -n` por `flock -w 5` en `_incr_disco` y `_set_disco`, con su test) o si es el contrato (y entonces bo4 debe contar los `incr` que salen 0 y afirmar `get` = 100 + éxitos). Además, «al revés, lo mismo» es ambiguo: escribir el caso explícito `set muni 100` + 50 `incr muni 1` con `personal` sin cambio.

6. **bo5 pide una salida que no existe.**
   - `cuota.sh estado muni` imprime `muni <color> <pct> <u>/<tope>`, o `muni - 0 0/0` si no hay tope (`cuota.sh:104`). Nunca imprime solo `verde` ni `desconocido`.
   - `semaforo_color` nunca devuelve `desconocido` (`semaforo-lib.sh:89`: «nunca devuelve otra cosa»).
   - `semaforo_color` decide el dominio con `$(pwd)` contra `$HOME/Dev/muni` (`semaforo-lib.sh:107`, `estado.sh:307`), pero el test no dice qué `HOME` ni qué `cd` usar.
   - La ruta del contador corrupto depende de `TZ=America/Santiago date +%F` (`estado.sh:36`).

   **Corrección:** especificar `HOME=$BATS_TEST_TMPDIR/h`, `mkdir -p $HOME/Dev/muni`, `cd` a esa carpeta y `SEMAFORO_LIMITE_MUNI=100`. El archivo corrupto va en `$ARQ_GLOBAL/det/cuota/muni-$(TZ=America/Santiago date +%F)` con texto basura. Esperar `estado muni` → `muni verde 0 0/100`, salida 0, y `semaforo_color` → `verde`. Para el puerto cerrado, el mismo resultado.

7. **bo8 como `@test` dentro de `det-bordes.bats` se llama a sí mismo sin fin.** `run-all.sh` corre todos los `tests/*.bats`, incluido `det-bordes.bats`, que volvería a correr `run-all.sh`. Ese riesgo es justamente el que obligó a crear `DET_RUN_ALL_DIR` (`run-all.sh`, comentario en la línea 356 del plan).
   **Corrección:** bo8 no es un test. Pasa a ser un comando de verificación: `bash $S/verificar.sh hefesto-determinismo-100 7 'bash skills/minimax-con-arquitecto-claude/tests/run-all.sh'`, con salida esperada `Suite en verde (N omitidos).`

8. **La regla de omitidos de bo8 está mal planteada.** Todo `redis-server` admite `requirepass`, así que esa condición nunca se da. El caso real es que no haya `redis-server`: entonces se omiten bo1, bo3, bo4 y bo6 en su parte Redis, igual que en `det-estado.bats:54`.
   **Corrección:** «los subcasos Redis de bo1/bo3/bo4/bo6 hacen `skip "redis-server no instalado"` si `_iniciar_redis` falla; ningún otro skip está permitido». Para bo6, `_iniciar_redis` necesita un parámetro `--requirepass`: hay que dar la función completa, porque `det-estado.bats:18-33` no lo admite.

9. **La aserción de bo1 sobre Redis es ambigua.** «No queda ninguna clave `hefesto:lock:*` de a ni de b» no se puede verificar tal cual, porque después del lock de c existe `hefesto:lock:X` con valor `c`.
   **Corrección:** afirmar que `redis-cli -p $P GET hefesto:lock:<recurso>` devuelve exactamente `c`.

10. **A bo6 le falta precisión y le sobra alcance.**
    - El muestreo de `ps` en bucle no garantiza capturar el `redis-cli`, que dura milisegundos. Puede pasar aunque la contraseña estuviera en el argv.
    - «Mientras el lock está tomado» no tiene sentido: el lock en Redis es solo una clave y no hay ningún proceso vivo.

    **Corrección:** usar el patrón que ya tiene `det-estado.bats` («redis-cli FALSO que registra su argv y su entorno»). Un `redis-cli` falso que escribe `"$@"` en un archivo y delega al real. Se afirma que el archivo de argv no contiene `S3cr3t0Prueba` y que `REDISCLI_AUTH` llegó por el entorno. Se mantiene el chequeo de stdout, stderr y `grep -r` sobre `$ARQ_GLOBAL`.

11. **bo7 no define la entrada.** `recortar.sh` solo recorta lo que está entre `### VERIFICAR inicio ` y `### VERIFICAR fin ` (`recortar.sh:62,71`). Con n=35 el bloque queda en 1 + 5 + 1 + 30 + 1 = 38 líneas, pero «cabecera» y «ERROR final en la última línea» son ambiguos: si la última línea es el `fin`, `ERROR final` no puede serlo. Además, `contexto-recortar.bats` ya cubre `recortar.sh`.
    **Corrección:** dar la entrada exacta: `### VERIFICAR inicio x`, 249 líneas `linea N`, `ERROR final` y `### VERIFICAR fin x exit=1`. Esperar 38 líneas, la primera `### VERIFICAR inicio x`, la penúltima `ERROR final` y la última el `fin`. Si ya existe en `contexto-recortar.bats`, eliminar bo7.

12. **La zona sensible no está declarada para la Tarea 7.** Si bo4 o bo5 obligan a tocar `estado.sh` o `cuota.sh`, de los que depende `semaforo-lib.sh`, el plan no lo marca.
    **Corrección:** agregar «Si la Tarea 7 modifica `estado.sh` o `cuota.sh`, es zona sensible y requiere `confirmar` de otra casa que no sea Codex».

CRITICA: OBJECIONES


## Correcciones r8 (VINCULANTES; de confirmacion-gemini.md, Gemini como otra casa sobre 647919b)

1. **Contraseña de Redis fuera de argv** (estado.sh:44-50, 71-73).
   - El parseo de la URL acepta todas las formas: `redis://clave@host`, `redis://usuario:clave@host` y contraseñas con `/`, `@` o `:` (se separa en el ÚLTIMO `@` antes del host). La credencial va siempre en REDISCLI_AUTH y la URL que llega a `redis-cli -u` nunca la contiene.
   - Tests nuevos: es11 (las 3 formas) y bo6b (`ps` no muestra la contraseña para ninguna de ellas).
   - Se corrigen las guardas de det-bordes.bats:361 y det-estado.bats:282 para que no exijan `:` antes de `@`.
2. **locks-vencidos.sh:17-20 (TOCTOU):** borra el `.meta` vencido solo bajo `flock -n` sobre el `.lock` y vuelve a leer la expiración dentro de la sección crítica. Test mt7: un lock que se toma entre la lectura y el borrado no se pierde.
3. **estado.sh:71:** `redis-cli` con `-e` (o detección explícita de respuestas `-ERR`, `-OOM`, `-READONLY` y `-NOPERM`). Un error de Redis cae a disco, nunca se toma como lock ocupado. Test es12, con un Redis que responde `-READONLY` (`replica-read-only` o un mock).
4. **det-ronda.bats:122 (ro5):** crea `verificacion.txt` con contenido en el setup y compara el sha256 antes y después, para que no pase vacío.
5. **det-invariantes.bats:52 (di3):** comprueba que `systemctl --user enable|start` solo aparezca dentro del heredoc que se imprime. Un `systemctl enable` después del EOF tiene que fallar el test (caso negativo incluido).

Revisión de esta ronda: NO con Claude Max (decisión de César del 9-dic). Revisa otra casa: Gemini por agy2 (agy2.sh con SSH_CONNECTION real), que además vale como confirmación.

PLAN_LISTO

La sesión `hefesto-portal-docs-legal-calendario` me pidió correr unos comandos de solo lectura en su worktree. No tengo la herramienta Bash, así que le contesté «sin bash», que es lo que pidió para ese caso. El mensaje llegó a su bandeja, pero esa sesión todavía no lo ha leído.

El plan v3 de `hefesto-determinismo-100` está en mi respuesta anterior y no cambió. No lo escribí en `.superpowers/minimax/hefesto-determinismo-100/plan.md` ni lo sellé, porque esta sesión no tenía permiso para editar archivos.

## Tarea 7 (r7, pedido de César del 7-dic): casos borde y concurrencia real, SOLO TESTS

Archivo nuevo: `tests/det-bordes.bats`. Sin cambios de código salvo que un test encuentre un bug real. Si lo encuentra, el arreglo va en `scripts/determinista/*` con su test, NUNCA en los 3 archivos existentes ya modificados (`SKILL.md`, `semaforo-lib.sh` y `aislar.bash`), y sin activar systemd.

- **bo1, concurrencia con Redis temporal propio** (mismo arnés que `det-estado.bats`): 2 subprocesos en paralelo (`&` + `wait`), con `ESTADO_DUENO=a` y `ESTADO_DUENO=b`, hacen `lock X 2` sobre el mismo recurso, sincronizados con una barrera de archivo. Exactamente uno sale 0 y el otro sale 1. Después de `sleep 3`, un tercer `lock X` de c sale 0. En Redis no queda ninguna clave `hefesto:lock:*` de a ni de b.
- **bo2:** lo mismo que bo1, pero en modo disco (sin `REDIS_URL`). Además, al final no queda ningún `.lock` ni `.meta` huérfano de a o de b (se limpian al soltar o al vencer).
- **bo3:** 20 `lock` en paralelo del mismo recurso, en los dos backends: exactamente 1 sale 0.
- **bo4, aislamiento de cuota:** `set personal 100` seguido de 50 `incr personal 1` en paralelo deja `get personal`=150 y `get muni` sin cambio; al revés, lo mismo. En los dos backends.
- **bo5, resiliencia:** con el archivo de cuota de disco corrupto (texto basura) o `REDIS_URL` apuntando a un puerto cerrado, `cuota.sh estado muni` y `semaforo_color` (con `ARQ_SEMAFORO_DOMINIO=1`) devuelven `verde` o `desconocido` y salen 0: fallan abiertos.
- **bo6, credenciales:** con `REDIS_URL=redis://:S3cr3t0Prueba@127.0.0.1:<puerto>` y mientras corre un `lock`, `ps -eo args` no muestra `S3cr3t0Prueba`. Lo comprueba un proceso que muestrea `ps` en un bucle mientras el lock está tomado (Redis con `requirepass`). Tampoco aparece en stdout, stderr ni en ningún archivo de `$ARQ_GLOBAL`.
- **bo7, recorte:** una salida de 250 líneas con cabecera y `ERROR final` en la última línea queda en exactamente 38 líneas con el formato de `recortar.sh`, y conserva la cabecera y la línea `ERROR final`.
- **bo8:** `bash tests/run-all.sh` incluye `det-bordes.bats`, sale 0 y no reporta omitidos, salvo bo6 si `redis-server` no admite `requirepass`, en cuyo caso se omite con el motivo y se cuenta aparte.

Verificación: `bats skills/minimax-con-arquitecto-claude/tests/det-bordes.bats` y `bash skills/minimax-con-arquitecto-claude/tests/run-all.sh`.

## Correcciones r7b (VINCULANTES sobre la Tarea 7: crítica de opus)

He revisado el plan contra `estado.sh`, `cuota.sh`, `semaforo-lib.sh`, `recortar.sh` y `det-estado.bats`. La rama ya tiene en `git log` los commits de las Tareas 1-bis, 4-bis, 5-bis, 6 y la verificación final (`55b0e0c`..`d216d87`), así que lo único que queda por construir es la Tarea 7. Ahí están casi todas las objeciones.

## Objeciones

1. **El archivo trae texto ajeno al plan.** La Tarea 7 aparece dos veces (líneas 610-623 y 631-644) y hay dos `` (625 y 646). Las líneas 627-629 son un mensaje de otra sesión: hablan de `hefesto-portal-docs-legal-calendario` y dicen «no lo escribí… ni lo sellé». El constructor puede leer esas líneas como instrucciones.
   **Corrección:** borrar las líneas 625-646 y dejar una sola Tarea 7 seguida de un único `` al final.

2. **«ORDEN DE TRABAJO» (16-26) manda rehacer tareas ya cerradas y deja fuera la Tarea 7.** Dice «En esta ronda se hacen solo estos pasos» y enumera 1-bis, 4-bis, 5-bis, 6 y la verificación final, que ya están en HEAD (`d216d87`). La regla «no declares terminada si `c86d6ad..HEAD` < 5 commits» ya se cumple, así que no sirve de control.
   **Corrección:** reescribir la sección para que diga «Esta ronda: solo la Tarea 7. Las Tareas 0-6 y la verificación final están cumplidas en `55b0e0c`..`d216d87`; no tocarlas». El control pasa a ser «`git log --oneline d216d87..HEAD` muestra al menos 1 commit que agrega `tests/det-bordes.bats`». Las Tareas 1-bis a 6 quedan marcadas como CUMPLIDAS.

3. **La Tarea 7 no trae los tests completos.** CLAUDE.md exige «`## Tarea N` con tests de aceptación completos y comando de verificación». bo1-bo8 son prosa: falta el contenido de `det-bordes.bats`, el paso rojo/verde con `verificar.sh … 7`, el `git add` y el `git commit --only -- …`. Además, para un ejecutor sin criterio, la «barrera de archivo» no está definida.
   **Corrección:** escribir `det-bordes.bats` completo, igual que en las Tareas 1-bis y 6. Declarar que, como son solo tests, no hay paso `--rojo`, o indicar cuál es el rojo esperado. Agregar `bash $S/verificar.sh hefesto-determinismo-100 7 'bats skills/minimax-con-arquitecto-claude/tests/det-bordes.bats'` y el commit exacto.

4. **bo2 falla siempre con el código actual, y su arreglo está prohibido.**
   - `_lock_disco`/`_unlock_disco` crean `$LOCKS/<recurso>.lock` con `exec {fd}>>` (`estado.sh:175,202`) y nunca lo borran.
   - Un `.meta` vencido no se borra: el lock de c lo sobrescribe (`estado.sh:187`).
   - La afirmación «se limpian al soltar o al vencer» es falsa para `.lock`, y para el vencimiento.
   - Borrar el `.lock` (el archivo del `flock`) abre una carrera de unlink que rompe la exclusión mutua.
   - El «Fuera de alcance» (línea 600) además prohíbe tocar cualquier línea de `estado.sh` distinta de la 88, lo que contradice el «el arreglo va en `scripts/determinista/*`» de la Tarea 7.

   **Corrección:** bo2 debe afirmar que, al final, el único `.meta` existente tiene como dueño a `c` y que `<recurso>.lock` puede persistir, porque es el archivo del flock. Además hay que resolver la contradicción: o se autoriza explícitamente qué funciones de `estado.sh` pueden cambiar, o se quita la línea 600 para la Tarea 7.

5. **bo4 en disco falla por diseño: es un bug real con el arreglo prohibido.** `_incr_disco` usa `flock -n` (`estado.sh:279-282`) y sale 1 si hay contención. Con 50 `incr` en paralelo varios fallan y `get personal` da menos de 150. Pasa lo mismo con `_set_disco` (`estado.sh:261`).
   **Corrección:** decidir en el plan si es un bug (y entonces autorizar cambiar `flock -n` por `flock -w 5` en `_incr_disco` y `_set_disco`, con su test) o si es el contrato (y entonces bo4 debe contar los `incr` que salen 0 y afirmar `get` = 100 + éxitos). Además, «al revés, lo mismo» es ambiguo: escribir el caso explícito `set muni 100` + 50 `incr muni 1` con `personal` sin cambio.

6. **bo5 pide una salida que no existe.**
   - `cuota.sh estado muni` imprime `muni <color> <pct> <u>/<tope>`, o `muni - 0 0/0` si no hay tope (`cuota.sh:104`). Nunca imprime solo `verde` ni `desconocido`.
   - `semaforo_color` nunca devuelve `desconocido` (`semaforo-lib.sh:89`: «nunca devuelve otra cosa»).
   - `semaforo_color` decide el dominio con `$(pwd)` contra `$HOME/Dev/muni` (`semaforo-lib.sh:107`, `estado.sh:307`), pero el test no dice qué `HOME` ni qué `cd` usar.
   - La ruta del contador corrupto depende de `TZ=America/Santiago date +%F` (`estado.sh:36`).

   **Corrección:** especificar `HOME=$BATS_TEST_TMPDIR/h`, `mkdir -p $HOME/Dev/muni`, `cd` a esa carpeta y `SEMAFORO_LIMITE_MUNI=100`. El archivo corrupto va en `$ARQ_GLOBAL/det/cuota/muni-$(TZ=America/Santiago date +%F)` con texto basura. Esperar `estado muni` → `muni verde 0 0/100`, salida 0, y `semaforo_color` → `verde`. Para el puerto cerrado, el mismo resultado.

7. **bo8 como `@test` dentro de `det-bordes.bats` se llama a sí mismo sin fin.** `run-all.sh` corre todos los `tests/*.bats`, incluido `det-bordes.bats`, que volvería a correr `run-all.sh`. Ese riesgo es justamente el que obligó a crear `DET_RUN_ALL_DIR` (`run-all.sh`, comentario en la línea 356 del plan).
   **Corrección:** bo8 no es un test. Pasa a ser un comando de verificación: `bash $S/verificar.sh hefesto-determinismo-100 7 'bash skills/minimax-con-arquitecto-claude/tests/run-all.sh'`, con salida esperada `Suite en verde (N omitidos).`

8. **La regla de omitidos de bo8 está mal planteada.** Todo `redis-server` admite `requirepass`, así que esa condición nunca se da. El caso real es que no haya `redis-server`: entonces se omiten bo1, bo3, bo4 y bo6 en su parte Redis, igual que en `det-estado.bats:54`.
   **Corrección:** «los subcasos Redis de bo1/bo3/bo4/bo6 hacen `skip "redis-server no instalado"` si `_iniciar_redis` falla; ningún otro skip está permitido». Para bo6, `_iniciar_redis` necesita un parámetro `--requirepass`: hay que dar la función completa, porque `det-estado.bats:18-33` no lo admite.

9. **La aserción de bo1 sobre Redis es ambigua.** «No queda ninguna clave `hefesto:lock:*` de a ni de b» no se puede verificar tal cual, porque después del lock de c existe `hefesto:lock:X` con valor `c`.
   **Corrección:** afirmar que `redis-cli -p $P GET hefesto:lock:<recurso>` devuelve exactamente `c`.

10. **A bo6 le falta precisión y le sobra alcance.**
    - El muestreo de `ps` en bucle no garantiza capturar el `redis-cli`, que dura milisegundos. Puede pasar aunque la contraseña estuviera en el argv.
    - «Mientras el lock está tomado» no tiene sentido: el lock en Redis es solo una clave y no hay ningún proceso vivo.

    **Corrección:** usar el patrón que ya tiene `det-estado.bats` («redis-cli FALSO que registra su argv y su entorno»). Un `redis-cli` falso que escribe `"$@"` en un archivo y delega al real. Se afirma que el archivo de argv no contiene `S3cr3t0Prueba` y que `REDISCLI_AUTH` llegó por el entorno. Se mantiene el chequeo de stdout, stderr y `grep -r` sobre `$ARQ_GLOBAL`.

11. **bo7 no define la entrada.** `recortar.sh` solo recorta lo que está entre `### VERIFICAR inicio ` y `### VERIFICAR fin ` (`recortar.sh:62,71`). Con n=35 el bloque queda en 1 + 5 + 1 + 30 + 1 = 38 líneas, pero «cabecera» y «ERROR final en la última línea» son ambiguos: si la última línea es el `fin`, `ERROR final` no puede serlo. Además, `contexto-recortar.bats` ya cubre `recortar.sh`.
    **Corrección:** dar la entrada exacta: `### VERIFICAR inicio x`, 249 líneas `linea N`, `ERROR final` y `### VERIFICAR fin x exit=1`. Esperar 38 líneas, la primera `### VERIFICAR inicio x`, la penúltima `ERROR final` y la última el `fin`. Si ya existe en `contexto-recortar.bats`, eliminar bo7.

12. **La zona sensible no está declarada para la Tarea 7.** Si bo4 o bo5 obligan a tocar `estado.sh` o `cuota.sh`, de los que depende `semaforo-lib.sh`, el plan no lo marca.
    **Corrección:** agregar «Si la Tarea 7 modifica `estado.sh` o `cuota.sh`, es zona sensible y requiere `confirmar` de otra casa que no sea Codex».

CRITICA: OBJECIONES


## Correcciones r8 (VINCULANTES; de confirmacion-gemini.md, Gemini como otra casa sobre 647919b)

1. **Contraseña de Redis fuera de argv** (estado.sh:44-50, 71-73).
   - El parseo de la URL acepta todas las formas: `redis://clave@host`, `redis://usuario:clave@host` y contraseñas con `/`, `@` o `:` (se separa en el ÚLTIMO `@` antes del host). La credencial va siempre en REDISCLI_AUTH y la URL que llega a `redis-cli -u` nunca la contiene.
   - Tests nuevos: es11 (las 3 formas) y bo6b (`ps` no muestra la contraseña para ninguna de ellas).
   - Se corrigen las guardas de det-bordes.bats:361 y det-estado.bats:282 para que no exijan `:` antes de `@`.
2. **locks-vencidos.sh:17-20 (TOCTOU):** borra el `.meta` vencido solo bajo `flock -n` sobre el `.lock` y vuelve a leer la expiración dentro de la sección crítica. Test mt7: un lock que se toma entre la lectura y el borrado no se pierde.
3. **estado.sh:71:** `redis-cli` con `-e` (o detección explícita de respuestas `-ERR`, `-OOM`, `-READONLY` y `-NOPERM`). Un error de Redis cae a disco, nunca se toma como lock ocupado. Test es12, con un Redis que responde `-READONLY` (`replica-read-only` o un mock).
4. **det-ronda.bats:122 (ro5):** crea `verificacion.txt` con contenido en el setup y compara el sha256 antes y después, para que no pase vacío.
5. **det-invariantes.bats:52 (di3):** comprueba que `systemctl --user enable|start` solo aparezca dentro del heredoc que se imprime. Un `systemctl enable` después del EOF tiene que fallar el test (caso negativo incluido).

Revisión de esta ronda: NO con Claude Max (decisión de César del 9-dic). Revisa otra casa: Gemini por agy2 (agy2.sh con SSH_CONNECTION real), que además vale como confirmación.

PLAN_LISTO
