# Plan gemini-copia-minima: el crítico Gemini copia solo credenciales (32 KB, no 1,5 GB), la borra siempre y corre de a una

Worktree: `/home/cesar/ai-worktrees/config-claude-gemini-copia`, rama `fix/gemini-copia-minima`, sobre `main` instalado
`e24892b`. URGENTE (Brain y dev-8e, 3-dic): `/tmp` (tmpfs de 31 GB) llegó a 25 GB con copias de `~/.gemini` y hubo
EDQUOT en la flota. Versión 2 del plan: incorpora las 7 objeciones de la crítica de Gemini (`critica-plan.md`).

## Sellado sin crítica nueva (autorizado por Brain, 3-dic)

Se sella con `ARQ_CRITICA_PLAN=0` porque desde las 16:17 ningún crítico tiene cuota (Gemini neon/carbon/hydrogen,
Copilot y DeepSeek agotados por la flota). Esta v2 incorpora punto por punto las 7 objeciones de la crítica real de
Gemini (gemini-4-neon-high) a la v1, guardada en `critica-v1-gemini.md` (sha256 empieza en `c59a84b60d585acf`).
Revisa Gemini cuando tenga cuota y Brain revisa el diff antes de instalar.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/criticos.sh:391-402` (`_critico_gemini`): `mktemp -d
  "${TMPDIR:-/tmp}/critico-gemini.XXXXXX"` y `cp -a -- "$HOME/.gemini/." "$priv/"`: **todo** `~/.gemini`
  (`antigravity-cli/conversations` 877 MB, `antigravity-cli/brain` 516 MB, historial, cachés, logs), 1,5 GB por
  modelo intentado. Las conversaciones de otras sesiones quedan además dentro del sandbox del crítico.
- `criticos.sh:407-409`: `respuesta="$(timeout … agy …)"` es síncrono. Con un `trap` de TERM, bash lo aplaza hasta
  que termine el hijo (hasta 1800 s), y un SIGKILL posterior mata sin limpiar.
- `criticos.sh:411`: `rm -rf -- "$priv"` solo corre si el proceso sigue vivo. No hay ningún `trap` en la skill.
- `cp -a` copiaba también el mtime del `~/.gemini` real: el mtime del directorio no sirve para saber su edad.
- Comprobado por el arquitecto el 3-dic, con agy real y `env -i HOME=<temporal>`: agy responde con una copia de
  solo estos 7 archivos (32 KB): `oauth_creds.json`, `google_accounts.json`, `settings.json`, `installation_id`,
  `antigravity-cli/antigravity-oauth-token`, `antigravity-cli/installation_id`, `antigravity-cli/settings.json`.
- `tests/criticos.bats:79-80`: su `setup` crea `$HOME/.gemini` vacío y no exporta `TMPDIR` ni `XDG_RUNTIME_DIR`. Con
  este cambio, sus tests de Gemini encontrarían 0 archivos y usarían el `/tmp` y el candado reales.
- `tests/aislar.bash:16-23`: el `unset` no incluye la variable nueva `GEMINI_CANDADO_ESPERA_S`.
- `claude-arquitecto.sh:25`: `set -euo pipefail`: toda operación de archivo nueva va protegida (`if ! …`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: una lista permitida de archivos, una limpieza con `trap`, un
  hijo en segundo plano y un candado.

## Reglas para el constructor

- Solo este worktree. Archivos permitidos, y nada más:
  - `skills/minimax-con-arquitecto-claude/scripts/criticos.sh`
  - `skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats` (nuevo, contenido exacto, no se modifica)
  - `skills/minimax-con-arquitecto-claude/tests/criticos.bats` (solo el ajuste exacto de la Tarea 1)
  - `skills/minimax-con-arquitecto-claude/tests/aislar.bash` (solo el ajuste exacto de la Tarea 1)
  - `skills/minimax-con-arquitecto-claude/SKILL.md` (Tarea 2)
- Si otro test existente falla solo por este cambio, no se toca: `bloqueo.md` con su nombre, su salida y la causa.
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar`, `criticar` o `planificar` fuera de los
  tests; correr `agy` real; leer o listar el `~/.gemini` real; `gh`; push; commitear algo bajo `.superpowers/`;
  editar `verificacion.txt` a mano o con `tee`/`>>`; docker; subir `CARGA_MAX_*`; `pkill -f`; `.env`; tocar
  `~/.config-claude` o sus hooks; borrar nada en `/tmp` fuera de lo que creen los tests; inspeccionar procesos ajenos;
  correr verificaciones que este plan no pide. Si una verificación se corta, no se corre encima: `bloqueo.md` y se
  termina.
- Toda verificación con `bash $S/verificar.sh gemini-copia-minima <N|final> [--rojo] '<comando exacto de este plan>'`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: copia mínima en 700, borrada siempre, una crítica de Gemini a la vez

**Criterios de aceptación (`criticos.sh`, `_critico_gemini` y funciones nuevas):**

1. **Lista permitida.** Constante `CRITICO_GEMINI_ARCHIVOS` con exactamente los 7 archivos del diagnóstico. Si
   `$HOME/.gemini/antigravity-cli` es un enlace simbólico, sus 3 archivos se saltan. Para cada archivo que exista
   como archivo regular y **no** enlace: `mkdir -p` de su directorio en la copia, `cp -p` y `chmod 600`. Los ausentes
   o enlaces se saltan sin error. Nunca `cp -a` de un directorio. Cada `mkdir`/`cp`/`chmod` va en `if ! …`: si falla
   (p. ej. EDQUOT), se borra la copia, se suelta el candado, `_critico_registrar gemini error`, `hubo_error=1` y
   `continue` (nunca aborta por `set -e`).
2. **Cero archivos copiados:** se borra la copia, se suelta el candado, `_critico_registrar gemini sin-credencial` y
   `return 6` de inmediato (no se reintenta con otro modelo).
3. **Directorio:** `mktemp -d "${TMPDIR:-/tmp}/critico-gemini.$(date +%s).XXXXXX"` (época en el nombre) y
   `chmod 700` explícito. Si `mktemp`/`chmod` fallan: candado suelto, `error`, `continue`.
4. **Hijo en segundo plano y traps.** Arreglo global `CRITICO_TEMPORALES`, variable global `CRITICO_HIJO_PID` y
   función `_critico_limpiar_temporales` (si `CRITICO_HIJO_PID` está vivo: `kill -TERM` y `wait`, ambos con
   `2>/dev/null || true`; luego `rm -rf --` de cada entrada y vaciar el arreglo). Al crear la copia, se agrega al
   arreglo y se instalan (una sola vez por proceso) `trap _critico_limpiar_temporales EXIT` y traps de INT/TERM/HUP
   que llaman a esa función y salen con 130/143/129. La llamada a agy se lanza **en segundo plano**:
   `( exec {fd_candado}>&-; exec timeout … "${CRITICO_BWRAP[@]}" env -i … agy … ) >"$salida" 2>"$STATE/error.tmp" </dev/null &`,
   `CRITICO_HIJO_PID=$!`, `wait "$CRITICO_HIJO_PID" || rc=$?`. `$salida` es un `mktemp` (0600) **fuera** de la
   copia, también en `CRITICO_TEMPORALES`; `respuesta="$(cat "$salida")"`. Tras el `wait` (cualquier rc, incluido el
   124 de `timeout`): `CRITICO_HIJO_PID=""`, se borran la copia y `$salida`, se sacan del arreglo y se suelta el
   candado, **antes** de `_critico_resultado`, `continue` o `return`.
5. **Barrido de restos** al empezar `_critico_gemini`, antes del bucle de modelos:
   `find "${TMPDIR:-/tmp}" -mindepth 1 -maxdepth 1 -type d -user "$(id -u)" -name 'critico-gemini.*' -print0 2>/dev/null || true`.
   Para cada uno que no sea enlace: si el nombre es `critico-gemini.<época>.<sufijo>` con época
   `^[1-9][0-9]{8,11}$` y `ahora - 10#época > 7200` → `rm -rf -- … 2>/dev/null || true`; si el nombre es viejo (sin
   época), solo si su **ctime** tiene más de 120 min (`find … -cmin +120`), nunca por mtime. Los recientes no se tocan.
6. **Candado de flota por intento de modelo**: dentro del bucle, después de la comprobación de `en_enfriamiento` y
   antes de `mktemp`. Directorio `${XDG_RUNTIME_DIR:-/run/user/$(id -u)}` (`mkdir -p` tolerado), archivo
   `critica-gemini.lock` abierto con `>>` en un descriptor propio (`fd_candado`), dentro de `if ! …` con stderr
   descartado: si no se puede abrir, `_critico_registrar gemini error`, `hubo_error=1` y `continue`.
   `flock -w "$espera" "$fd_candado"`, con `espera` = `GEMINI_CANDADO_ESPERA_S` si calza `^[0-9]+$`, si no 900. Si
   vence: se cierra el descriptor, stderr
   `gemini: otra crítica de Gemini en curso (candado ocupado <espera> s); se pasa al siguiente crítico`,
   `_critico_registrar gemini ocupado` y `return 6`. El descriptor se cierra (`exec {fd_candado}>&-`) en **todas**
   las salidas del intento y nunca se hereda al hijo (criterio 4).
7. Comentario de cabecera de `criticos.sh` (líneas 31-32) actualizado: copia efímera MÍNIMA (solo credenciales y
   settings), 700, borrada por trap, una crítica de Gemini a la vez (flock).

**Ajustes de tests existentes (exactos, nada más):**

- `tests/aislar.bash`: agregar `GEMINI_CANDADO_ESPERA_S` a la lista del `unset` (junto a `GEMINI_TIMEOUT_S`).
- `tests/criticos.bats`, en `setup()`, justo después de
  `mkdir -p "$MOCKDIR" "$HOME/mockout/cola" "$HOME/.gemini" "$HOME/Dev"`, estas tres líneas:
  ```bash
  export TMPDIR="$T/tmp" XDG_RUNTIME_DIR="$T/run"
  mkdir -p "$TMPDIR" "$XDG_RUNTIME_DIR"
  echo '{}' > "$HOME/.gemini/oauth_creds.json"
  ```

**Test nuevo `tests/critico-gemini-copia.bats`, contenido exacto:**

```bash
#!/usr/bin/env bats
# Crítico Gemini: la copia efímera de ~/.gemini lleva solo credenciales y settings (no conversaciones ni
# cachés), es 700 con archivos 600, se borra siempre (también por timeout o TERM, sin esperar al hijo), los
# restos viejos se barren, hay una sola crítica de Gemini a la vez (flock) y el candado no entra al sandbox.

bats_require_minimum_version 1.5.0
load aislar

ARQ="$BATS_TEST_DIRNAME/../scripts/claude-arquitecto.sh"
SECCION=$'\n## Patrones de diseño (Refactoring Guru)\n\n- ¿La solución amerita un patrón de diseño? **No**: arreglo de causa.\n'
ESPERADOS=$'antigravity-cli/antigravity-oauth-token\nantigravity-cli/installation_id\nantigravity-cli/settings.json\ngoogle_accounts.json\ninstallation_id\noauth_creds.json\nsettings.json'

setup() {
  aislar_entorno
  export ARQ_CRITICA_PLAN=1 ARQ_CRITICOS=gemini GEMINI_ARQUITECTO_MODELOS=modelo-prueba
  T="$BATS_TEST_TMPDIR"
  export HOME="$T/home" XDG_STATE_HOME="$T/state" XDG_RUNTIME_DIR="$T/run" TMPDIR="$T/tmp" MOCKDIR="$T/bin"
  mkdir -p "$HOME/mockout" "$XDG_RUNTIME_DIR" "$TMPDIR" "$MOCKDIR"
  G="$HOME/.gemini"
  mkdir -p "$G/antigravity-cli/conversations" "$G/antigravity-cli/brain" "$G/config" "$G/history" "$G/skills"
  for f in oauth_creds.json google_accounts.json settings.json installation_id; do echo '{}' > "$G/$f"; done
  for f in antigravity-oauth-token installation_id settings.json; do echo x > "$G/antigravity-cli/$f"; done
  echo '{"mcpServers":{}}' > "$G/config/mcp_config.json"
  head -c 4194304 /dev/zero > "$G/antigravity-cli/conversations/c1.pb"
  head -c 2097152 /dev/zero > "$G/antigravity-cli/brain/b1"
  echo h > "$G/history/h1"; echo s > "$G/skills/s1"
  # bwrap simulado: anota qué se montó como ~/.gemini (lista, tamaño, modos) y ejecuta lo que va tras «--».
  cat > "$MOCKDIR/bwrap" <<'EOF'
#!/usr/bin/env bash
src=""; p2=""; p1=""
for a in "$@"; do
  if [ "$a" = "$HOME/.gemini" ] && [ "$p2" = --bind ]; then src="$p1"; fi
  p2="$p1"; p1="$a"
done
if [ -n "$src" ]; then
  (cd "$src" && find . -type f | sed 's|^\./||' | sort) > "$HOME/mockout/copia.lista"
  du -sk "$src" | cut -f1 > "$HOME/mockout/copia.kb"
  stat -c %a "$src" > "$HOME/mockout/copia.modo"
  find "$src" -type f -exec stat -c %a {} + | sort -u > "$HOME/mockout/copia.modos_archivos"
  echo "$src" > "$HOME/mockout/copia.ruta"
fi
while [ $# -gt 0 ] && [ "$1" != "--" ]; do shift; done; shift
exec "$@"
EOF
  # agy simulado: anota si heredó el candado, puede dormir o fallar.
  cat > "$MOCKDIR/agy" <<'EOF'
#!/usr/bin/env bash
for f in /proc/$$/fd/*; do
  case "$(readlink "$f" 2>/dev/null)" in *critica-gemini.lock*) echo si > "$HOME/mockout/fd.heredado" ;; esac
done
if [ -f "$HOME/mockout/agy.dormir" ]; then sleep "$(cat "$HOME/mockout/agy.dormir")"; fi
if [ -f "$HOME/mockout/agy.falla" ]; then echo 'fallo raro' >&2; exit 1; fi
printf 'Sin bloqueos.\n\nCRITICA: SIN_OBJECIONES\n'
EOF
  # claude simulado (crítico opus): anota si el candado de Gemini ya está libre.
  cat > "$MOCKDIR/claude" <<'EOF'
#!/usr/bin/env bash
if flock -n "$XDG_RUNTIME_DIR/critica-gemini.lock" true; then echo libre > "$HOME/mockout/candado"; else echo tomado > "$HOME/mockout/candado"; fi
printf 'Sin bloqueos.\n\nCRITICA: SIN_OBJECIONES\n'
EOF
  chmod +x "$MOCKDIR/bwrap" "$MOCKDIR/agy" "$MOCKDIR/claude"
  export PATH="$MOCKDIR:$PATH"
  export REPO="$T/repo"; mkdir -p "$REPO"; git init -q "$REPO"
  git -C "$REPO" -c user.email=t@t -c user.name=t commit -q --allow-empty -m i
  export WORK="$REPO/.superpowers/minimax/demo"; mkdir -p "$WORK"
  printf '## Diagnóstico\nVer src/a.php:1.\n\n## Datos de cliente: no\n%s## Tarea 1\nhacer algo\nPLAN_LISTO\n' "$SECCION" > "$WORK/plan.md"
  cd "$REPO"
}

restos() { find "$TMPDIR" -maxdepth 1 -name 'critico-gemini.*'; }
log() { cat "$(find "$XDG_STATE_HOME" -name consultas.log | head -1)"; }

@test "gc1: la copia lleva solo los 7 archivos, pesa poco, es 700 con archivos 600 y el candado no entra al sandbox" {
  run bash "$ARQ" criticar demo
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(cat "$HOME/mockout/copia.lista")" = "$ESPERADOS" ]
  [ "$(cat "$HOME/mockout/copia.kb")" -lt 200 ]
  [ "$(cat "$HOME/mockout/copia.modo")" = 700 ]
  [ "$(cat "$HOME/mockout/copia.modos_archivos")" = 600 ]
  [ ! -e "$HOME/mockout/fd.heredado" ]
}

@test "gc2: terminada la crítica no queda ninguna copia" {
  run bash "$ARQ" criticar demo
  [ "$status" -eq 0 ]
  [ ! -e "$(cat "$HOME/mockout/copia.ruta")" ]
  [ -z "$(restos)" ]
}

@test "gc3: agy colgado y cortado por el timeout: la copia se borra" {
  echo 20 > "$HOME/mockout/agy.dormir"
  GEMINI_TIMEOUT_S=1 run bash "$ARQ" criticar demo
  [ -f "$HOME/mockout/copia.ruta" ]
  [ ! -e "$(cat "$HOME/mockout/copia.ruta")" ]
  [ -z "$(restos)" ]
}

@test "gc4: TERM al proceso con agy colgado: sale 143 en menos de 5 s y el trap borra la copia" {
  echo 20 > "$HOME/mockout/agy.dormir"
  bash "$ARQ" criticar demo 3>&- 4>&- >/dev/null 2>&1 &
  pid=$!
  for _ in $(seq 1 100); do [ -f "$HOME/mockout/copia.ruta" ] && break; sleep 0.1; done
  [ -f "$HOME/mockout/copia.ruta" ]
  sleep 0.5
  t0=$(date +%s)
  kill -TERM "$pid"
  rc=0; wait "$pid" || rc=$?
  [ "$rc" -eq 143 ]
  [ $(( $(date +%s) - t0 )) -lt 5 ]
  [ ! -e "$(cat "$HOME/mockout/copia.ruta")" ]
  [ -z "$(restos)" ]
}

@test "gc5: los restos con época de más de 2 h se barren; los recientes y los viejos sin época con ctime nuevo no" {
  viejo="$TMPDIR/critico-gemini.$(( $(date +%s) - 10800 )).abcdef"
  reciente="$TMPDIR/critico-gemini.$(( $(date +%s) - 600 )).ghijkl"
  legado="$TMPDIR/critico-gemini.Xy12Zw"
  mkdir -p "$viejo" "$reciente" "$legado"
  touch -d '-3 days' "$legado"
  run bash "$ARQ" criticar demo
  [ "$status" -eq 0 ]
  [ ! -e "$viejo" ]
  [ -d "$reciente" ]
  [ -d "$legado" ]
}

@test "gc6: con el candado de flota tomado, Gemini no copia nada, registra ocupado y sale 6" {
  exec 9>>"$XDG_RUNTIME_DIR/critica-gemini.lock"
  flock -n 9
  GEMINI_CANDADO_ESPERA_S=1 run bash "$ARQ" criticar demo
  exec 9>&-
  [ "$status" -eq 6 ]
  [[ "$output" == *"otra crítica de Gemini en curso"* ]]
  [ ! -e "$HOME/mockout/copia.ruta" ]
  [ -z "$(restos)" ]
  log | grep -q 'criticar gemini ocupado'
}

@test "gc7: si Gemini falla, el candado ya está libre cuando critica el siguiente (mismo proceso)" {
  export ARQ_CRITICOS=gemini,opus
  touch "$HOME/mockout/agy.falla"
  run bash "$ARQ" criticar demo
  [ "$(cat "$HOME/mockout/candado")" = libre ]
  [ -z "$(restos)" ]
}

@test "gc8: sin ninguno de los 7 archivos: sin-credencial, 6, sin copia y sin llamar a agy" {
  find "$HOME/.gemini" -maxdepth 2 -type f -delete
  run bash "$ARQ" criticar demo
  [ "$status" -eq 6 ]
  [ ! -e "$HOME/mockout/copia.ruta" ]
  [ -z "$(restos)" ]
  log | grep -q 'criticar gemini sin-credencial'
}

@test "gc9: un enlace simbólico con nombre permitido no se copia; un archivo ausente se salta" {
  echo secreto > "$T/fuera.json"
  rm -f "$HOME/.gemini/oauth_creds.json" "$HOME/.gemini/settings.json"
  ln -s "$T/fuera.json" "$HOME/.gemini/oauth_creds.json"
  run bash "$ARQ" criticar demo
  [ "$status" -eq 0 ]
  ! grep -qx 'oauth_creds.json' "$HOME/mockout/copia.lista"
  ! grep -qx 'settings.json' "$HOME/mockout/copia.lista"
  grep -qx 'google_accounts.json' "$HOME/mockout/copia.lista"
}

@test "gc10: sin directorio de candado utilizable, Gemini da error y la cadena no aborta" {
  export ARQ_CRITICOS=gemini,opus
  rm -rf "$XDG_RUNTIME_DIR"; echo archivo > "$XDG_RUNTIME_DIR"
  run bash "$ARQ" criticar demo
  [ "$status" -eq 0 ]
  [ -f "$HOME/mockout/candado" ]
  log | grep -q 'criticar gemini error'
  [ -z "$(restos)" ]
}
```

**Verificación:**
- Rojo (test commiteado antes del código): `bash $S/verificar.sh gemini-copia-minima 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats'` ≠ 0.
- Verde: `bash $S/verificar.sh gemini-copia-minima 1 'env -u ARQUITECTO_CADENA -u CLAUDE_REVISOR_MODEL -u CLAUDE_ARQUITECTO_MODEL carga-segura gemini-copia-minima -- bats skills/minimax-con-arquitecto-claude/tests/'` sale 0 (suite completa de la skill).

## Tarea 2: SKILL.md

Donde la skill describe el crítico Gemini (la copia efímera de `~/.gemini`): copia mínima (solo los 7 archivos de
credenciales y settings), directorio 700 y archivos 600, borrada por `trap` también ante timeout o señal (el hijo
corre en segundo plano), barrido de restos de más de 2 h, y una sola crítica de Gemini a la vez en la flota
(`$XDG_RUNTIME_DIR/critica-gemini.lock`, espera `GEMINI_CANDADO_ESPERA_S`, por defecto 900 s; si vence, `ocupado` y
pasa al siguiente crítico). Agregar `ocupado` a la lista de resultados de `consultas.log` (línea que enumera `ok`,
`objeciones`, …, `error`). Fila nueva en la tabla de variables para `GEMINI_CANDADO_ESPERA_S`.

**Verificación:**
- Verde: `bash $S/verificar.sh gemini-copia-minima 2 'grep -qF "GEMINI_CANDADO_ESPERA_S" skills/minimax-con-arquitecto-claude/SKILL.md && grep -qF "critica-gemini.lock" skills/minimax-con-arquitecto-claude/SKILL.md && grep -qF "ocupado" skills/minimax-con-arquitecto-claude/SKILL.md && bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats skills/minimax-con-arquitecto-claude/tests/criticos.bats'` sale 0.

## Verificación final

- `bash $S/verificar.sh gemini-copia-minima final 'red-team-fuzzer .'`
- `bash $S/verificar.sh gemini-copia-minima final 'universal-pattern-detector --with-semgrep .'` (exigido por la
  compuerta instalada; sobre bash/bats/Markdown analiza 0 archivos: no es evidencia de calidad)
- `bash $S/verificar.sh gemini-copia-minima final 'test -z "$(git diff --name-only e24892b..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/criticos\.sh|tests/(critico-gemini-copia\.bats|criticos\.bats|aislar\.bash)|SKILL\.md)")"'`

## Fuera de alcance

- El revisor Gemini de `proveedores.sh` (monta el `~/.gemini` real, no copia): carril aparte.
- Borrar las copias que ya están en `/tmp` mientras sigan en uso: no se tocan (el barrido del criterio 5 las limpia
  cuando envejecen).

PLAN_LISTO
