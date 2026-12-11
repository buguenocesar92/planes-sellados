# Plan gemini-candado-reentrante: el crítico Gemini no se autobloquea si un ancestro ya tiene el candado de flota

Zona sensible: la skill (scripts/criticos.sh). Construye Codex; confirma Brain.

Worktree: `/home/cesar/ai-worktrees/config-claude-gemini-candado`, rama `fix/gemini-candado-reentrante`, sobre `19d9516`
(main instalado en `~/.config-claude`).

v2: incorpora las 8 objeciones de la crítica de Opus a v1 (`critica-plan.md`): solo vía fdinfo con dispositivo+inodo y
`WRITE`, test del envoltorio `exec+flock` (gr4), test del falso positivo (gr5), `3>&-` y aserción de arranque del
titular, cierre de descriptores por dispositivo+inodo, candado compartido no cuenta, posición exacta en la tabla y rojo
acotado.

## Sellado sin crítica nueva (4-dic)

La v1 la criticó Opus (`critica-plan.md`, sha256 8a9da29a3ddcca7f…): 8 objeciones, todas incorporadas en esta v2. La re-crítica de la v2 con gemini, copilot y deepseek no tuvo respuesta (rc=1: sin cuota/saldo); no se repite con Opus por la orden de ahorrar Claude. Brain confirma el diff como revisión de zona sensible antes de instalar.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/criticos.sh:478-485`: `_critico_gemini` abre un descriptor NUEVO sobre
  `$XDG_RUNTIME_DIR/critica-gemini.lock` y hace `flock -w "$espera"` (900 s por defecto). Si un ancestro ya tiene ese
  candado —una sesión que lanzó `flock /run/user/1000/critica-gemini.lock bash claude-arquitecto.sh …`, regla
  provisional del 2-dic que quedó en la memoria de las sesiones—, el flock interno espera a su propio padre: 15 min de
  autobloqueo y luego `ocupado`. La noche del 3-dic hubo 12 sesiones en fila por esto (reporte de Brain).
- `criticos.sh:572-577`: el subshell que lanza agy cierra solo `fd_candado`; un descriptor heredado del envoltorio llega
  a agy.
- Comprobado en este equipo (4-dic): `/proc/<pid>/fdinfo/<fd>` muestra `lock:\t1: FLOCK  ADVISORY  WRITE <pid> …` solo
  en el descriptor (descripción de archivo abierta) que tiene el candado; otro descriptor del mismo archivo sin
  `flock` no tiene línea `lock:`; con `flock -s` la línea dice `READ`. `/proc/locks` en cambio muestra el PID que llamó
  a `flock(2)`, que con `exec 8>>L; flock 8; …` es un proceso ya muerto: por eso NO se usa `/proc/locks`.
- `tests/critico-gemini-copia.bats` gc6 toma el candado en el MISMO proceso de bats y lanza `bash "$ARQ"` como hijo:
  eso es un envoltorio ancestro. Con este arreglo gc6 toma el candado desde un proceso que NO es ancestro.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: una guarda antes del `flock`.

## Reglas para el constructor

- Solo este worktree. Archivos permitidos: `skills/minimax-con-arquitecto-claude/scripts/criticos.sh`,
  `skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats`, `skills/minimax-con-arquitecto-claude/SKILL.md`.
  Nada bajo `.superpowers/` se commitea.
- Prohibido: red, docker, gh, push, `~/.gemini` real, `agy` real, `.env`, `carga-segura`, subir `CARGA_MAX_*`,
  `pkill -f`, `verificar.sh`, commits (los hace el arquitecto).
- Toda verificación la registra el arquitecto con `bash $S/verificar.sh gemini-candado-reentrante <N|final> [--rojo] '<comando exacto>'`.

## Tarea 1: detección de candado tomado por un ancestro

**Criterios de aceptación (`criticos.sh`, `_critico_gemini`):**

1. Función `_critico_candado_de_ancestro <ruta>`: sale 0 solo si el proceso actual (`$BASHPID`) o un ancestro (cadena
   `PPid:` de `/proc/<pid>/status` hasta el PID 1, sin incluirlo) tiene un descriptor `n` en `/proc/<pid>/fd/` tal que
   `stat -L -c '%d:%i' /proc/<pid>/fd/n` es igual a `stat -L -c '%d:%i' <ruta>` **y** `/proc/<pid>/fdinfo/n` tiene una
   línea `lock:` con `FLOCK` y `WRITE`. Única vía permitida: fdinfo (nada de `/proc/locks`, ni comparar rutas en texto, ni
   variables de entorno). `READ` (candado compartido) no cuenta. Si `/proc` no se puede leer, sale 1 (camino normal).
   Errores de procesos que desaparecen o descriptores ilegibles se ignoran (`2>/dev/null`), nunca abortan.
2. Si `_critico_candado_de_ancestro` sale 0: para ese intento de modelo no se abre descriptor ni se llama a `flock`; se
   imprime a stderr `gemini: el candado de flota ya lo tiene un proceso padre; no se vuelve a pedir (no envolver con flock)`
   y la crítica sigue normalmente (copia, agy, borrado). **Nunca** se desbloquea (`flock -u`) ni se reutiliza un
   descriptor heredado: el candado sigue siendo del ancestro hasta que este termine.
3. Ningún descriptor del archivo de candado llega a `agy`, tampoco uno heredado: en el subshell que lanza
   `timeout … bwrap … agy`, además de cerrar `fd_candado` (si existe), cerrar todo `n` de `/proc/$BASHPID/fd` que cumpla
   `^[0-9]+$`, sea mayor que 2 y cuyo `stat -L -c '%d:%i'` sea el del candado, con `eval "exec $n>&-"`. Cerrarlo en el
   hijo no libera el candado del ancestro.
4. Sin ancestro titular con `WRITE`, el comportamiento de hoy no cambia (gc6, gc7, gc10, gr3, gr5).
5. `shellcheck -x` limpio.

**Tests (escritos aquí; el constructor los pone tal cual en `tests/critico-gemini-copia.bats`).**

a) Reemplazar el test gc6 completo (mismo nombre) por:

```bash
@test "gc6: con el candado de flota tomado, Gemini no copia nada, registra ocupado y sale 6" {
  L="$XDG_RUNTIME_DIR/critica-gemini.lock"
  bash -c 'exec 8>>"$1"; flock 8; : > "$2"; exec sleep 60' _ "$L" "$T/titular.listo" 3>&- &
  titular=$!
  for _ in $(seq 50); do [ -e "$T/titular.listo" ] && break; sleep 0.1; done
  [ -e "$T/titular.listo" ]
  GEMINI_CANDADO_ESPERA_S=1 run bash "$ARQ" criticar demo
  kill "$titular" 2>/dev/null || true; wait "$titular" 2>/dev/null || true
  [ "$status" -eq 6 ]
  [[ "$output" == *"otra crítica de Gemini en curso"* ]]
  [ ! -e "$HOME/mockout/copia.ruta" ]
  [ -z "$(restos)" ]
  log | grep -q 'criticar gemini ocupado'
}
```

b) Agregar al final del archivo:

```bash
@test "gr1: envuelto con flock (sin -o): no espera, critica, agy no hereda el candado y el envoltorio lo conserva" {
  L="$XDG_RUNTIME_DIR/critica-gemini.lock"
  inicio=$(date +%s)
  GEMINI_CANDADO_ESPERA_S=30 run flock "$L" bash -c 'bash "$1" criticar demo; rc=$?; if flock -n "$2" true; then echo LIBERADO; else echo RETENIDO; fi; exit $rc' _ "$ARQ" "$L"
  fin=$(date +%s)
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ $((fin - inicio)) -lt 10 ]
  [[ "$output" == *"ya lo tiene un proceso padre"* ]]
  [[ "$output" == *RETENIDO* ]]
  [ -f "$HOME/mockout/copia.ruta" ]
  [ ! -e "$HOME/mockout/fd.heredado" ]
  [ -z "$(restos)" ]
  log | grep -q 'criticar gemini ok'
  ! log | grep -q 'criticar gemini ocupado'
}

@test "gr2: envuelto con flock -o (el candado queda solo en el proceso flock ancestro): no espera y critica" {
  L="$XDG_RUNTIME_DIR/critica-gemini.lock"
  inicio=$(date +%s)
  GEMINI_CANDADO_ESPERA_S=30 run flock -o "$L" bash "$ARQ" criticar demo
  fin=$(date +%s)
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ $((fin - inicio)) -lt 10 ]
  [ ! -e "$HOME/mockout/fd.heredado" ]
  log | grep -q 'criticar gemini ok'
}

@test "gr3: un ancestro con el archivo abierto pero SIN candado no cuenta: se toma el candado y queda libre al terminar" {
  L="$XDG_RUNTIME_DIR/critica-gemini.lock"
  exec 9>>"$L"
  run bash "$ARQ" criticar demo
  exec 9>&-
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" != *"ya lo tiene un proceso padre"* ]]
  [ ! -e "$HOME/mockout/fd.heredado" ]
  flock -n "$L" true
  log | grep -q 'criticar gemini ok'
}

@test "gr4: envoltorio bash con exec+flock sobre un descriptor: no espera y critica" {
  L="$XDG_RUNTIME_DIR/critica-gemini.lock"
  inicio=$(date +%s)
  GEMINI_CANDADO_ESPERA_S=30 run bash -c 'exec 8>>"$1"; flock 8; bash "$2" criticar demo' _ "$L" "$ARQ"
  fin=$(date +%s)
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ $((fin - inicio)) -lt 10 ]
  [ ! -e "$HOME/mockout/fd.heredado" ]
  log | grep -q 'criticar gemini ok'
}

@test "gr5: ancestro con el archivo abierto sin candado y un tercero no ancestro con el candado: espera y sale ocupado" {
  L="$XDG_RUNTIME_DIR/critica-gemini.lock"
  bash -c 'exec 8>>"$1"; flock 8; : > "$2"; exec sleep 60' _ "$L" "$T/titular.listo" 3>&- &
  titular=$!
  for _ in $(seq 50); do [ -e "$T/titular.listo" ] && break; sleep 0.1; done
  [ -e "$T/titular.listo" ]
  exec 9>>"$L"
  GEMINI_CANDADO_ESPERA_S=1 run bash "$ARQ" criticar demo
  exec 9>&-
  kill "$titular" 2>/dev/null || true; wait "$titular" 2>/dev/null || true
  [ "$status" -eq 6 ]
  [[ "$output" != *"ya lo tiene un proceso padre"* ]]
  log | grep -q 'criticar gemini ocupado'
}

@test "gr6: candado COMPARTIDO (flock -s) de un ancestro no cuenta: sigue el camino normal" {
  L="$XDG_RUNTIME_DIR/critica-gemini.lock"
  GEMINI_CANDADO_ESPERA_S=1 run flock -s "$L" bash "$ARQ" criticar demo
  [ "$status" -eq 6 ]
  [[ "$output" != *"ya lo tiene un proceso padre"* ]]
  log | grep -q 'criticar gemini ocupado'
}
```

**Verificación:**
- Rojo (tests commiteados antes del código): `bash $S/verificar.sh gemini-candado-reentrante 1 --rojo 'bats -f "gr1|gr2|gr4" skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats'` ≠ 0.
- Los que ya describen el comportamiento actual pasan antes del código: `bash $S/verificar.sh gemini-candado-reentrante 1 'bats -f "gc6|gr3|gr5|gr6" skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats'` = 0.
- Verde: `bash $S/verificar.sh gemini-candado-reentrante 1 'env -u ARQUITECTO_CADENA -u CLAUDE_REVISOR_MODEL -u CLAUDE_ARQUITECTO_MODEL carga-segura gemini-candado-reentrante -- bats skills/minimax-con-arquitecto-claude/tests/'` = 0.

## Tarea 2: SKILL.md

**Criterios:**
- En el párrafo «Aislamiento de Gemini» (hoy `SKILL.md:68`), tras la frase que termina en «se pasa al siguiente
  crítico.», agregar: `No envolver claude-arquitecto.sh con flock sobre ese candado: lo toma el propio crítico. Si un proceso padre ya lo tiene en exclusivo, el crítico no lo vuelve a pedir (no se autobloquea) y avisa por stderr; un candado compartido (flock -s) no cuenta.`
- En la fila `GEMINI_CANDADO_ESPERA_S` (hoy `SKILL.md:275`), dentro de la tercera celda, justo después de «pasa al
  siguiente crítico» y antes de ` |`, insertar `; no aplica si un proceso padre ya tiene el candado`.

**Verificación:** `bash $S/verificar.sh gemini-candado-reentrante 2 'grep -qF "No envolver claude-arquitecto.sh con flock" skills/minimax-con-arquitecto-claude/SKILL.md && grep -qF "siguiente crítico; no aplica si un proceso padre ya tiene el candado |" skills/minimax-con-arquitecto-claude/SKILL.md && bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats'` = 0.

## Verificación final

- `bash $S/verificar.sh gemini-candado-reentrante final 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/criticos.sh'`
- `bash $S/verificar.sh gemini-candado-reentrante final 'red-team-fuzzer .'`
- `bash $S/verificar.sh gemini-candado-reentrante final 'universal-pattern-detector --with-semgrep .'` (exigido por la compuerta; sobre bash analiza 0 archivos: no es evidencia)
- `bash $S/verificar.sh gemini-candado-reentrante final 'test -z "$(git diff --name-only 19d9516..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/criticos\.sh|tests/critico-gemini-copia\.bats|SKILL\.md)")"'`

## Fuera de alcance

- Otro mecanismo de candado, la variable `GEMINI_CANDADO_TOMADO` (un envoltorio a secas no la exporta), `/proc/locks`
  y cualquier otro crítico. Instalar: lo hace Brain tras su revisión.

PLAN_LISTO
