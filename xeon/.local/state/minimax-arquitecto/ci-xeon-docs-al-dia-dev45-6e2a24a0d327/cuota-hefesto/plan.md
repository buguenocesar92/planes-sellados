## Diagnóstico

**Limitación de esta sesión:** no tuve shell (ni yo ni el subagente), así que **no pude ejecutar** bats, shellcheck ni git. Lo que sigue sale de leer el código. Las salidas esperadas del plan son predicciones, no observaciones. Por eso la Tarea 1 empieza registrando la línea base real.

**Un solo dueño por proceso**
- `config.sh:55` fija `CI_DUENO="${CI_DUENO:-muni-graneros}"`; `config.sh:92` trae `CI_REPOS` (todos municipales) y `config.sh:39` trae `CI_SLOTS` (7).
- `despachador.sh:58` fija el estado: `ESTADO="${XDG_STATE_HOME:-$HOME/.local/state}/ci-xeon"`, sin forma de separarlo por dueño. Ahí viven los slots, `gasto-api`, la caché de cola/runners, los veredictos, `pausa` y `alertas`.
- `despachador.sh:850` pide el token con `gh auth token --user "$CI_DUENO"`.
- Todas las rutas de la API usan `repos/${CI_DUENO}/…` (`:220`, `:391`, `:410`, `:459`, `:587`, `:598`, `:609`, `:667`, `:681`, `:815`). Basta con parametrizar `CI_DUENO` por instancia para que un token nunca toque repos de la otra cuenta, y para que el JIT se registre en el repo del dueño correcto (`:587`).
- `instalar-despachador.sh:22-36` escribe una sola unidad, `ci-xeon-despachador.service`, sin `EnvironmentFile`.

**Reserva de slots y por qué dos instancias chocarían**
- `slot_libre` (`despachador.sh:126-133`) recorre `1..slots_max`. Da un slot por libre si la unidad `ci-xeon-vm@N` no está activa y no existe el fichero `$ESTADO/slot-N` **propio**.
- Ese fichero se escribe recién cuando `lanzar-vm` tuvo éxito (`:594`), después de pedir el JIT (`:585-587`).
- `lanzar-vm` (`host/lanzar-vm:27-35`) comprueba `is-active` y luego hace `start`, sin candado. Si dos procesos llegan a la vez, los dos pueden pasar.
- Peor todavía: `limpiar_slots` (`despachador.sh:778-839`) trata como suyo cualquier `slot-N` de su `ESTADO` cuya unidad esté activa, y puede `detener` la VM (`:720`, `:828`). Un fichero viejo de una instancia apagaría la VM de la otra.
- **Conclusión:** rangos de slots disjuntos por instancia (`CI_SLOT_PRIMERO..CI_SLOTS`). No hay carrera posible y el rango personal es el tope. La instancia municipal (drop-in con `CI_SLOTS=5`) sigue con `1..5`; la personal usa `6..6` por defecto.
- `slots_max` (`:119-123`) ya limita al `CI_SLOTS` de `/etc/ci-xeon/config.env`, el mismo valor que acepta `lanzar-vm` (`host/lanzar-vm:19-20`).

**Caché de dependencias (`cache-deps.img`)**
- `host/qemu-vm:102-105` la monta en toda VM de modo `job`.
- Se arma con lockfiles que `recoger-locks.sh:54` recoge con el token de `CI_DUENO` (municipal), y **sin token dentro de la VM**: `construir-cache.sh:37-38`, y `curl` sin credenciales en `:187-188`. Un paquete privado da 404 y se omite. Por construcción **no contiene código privado ni credenciales**.
- Pero **sí contiene metadatos municipales**:
  - `repos/<repo municipal>/` (`construir-cache.sh:280`);
  - directorios vacíos con el nombre de cada paquete privado, porque `install -d` (`:183`) corre **antes** del `curl` (`:187`).
- Decisión: los slots personales **no montan** esa caché (Tarea 2).
- Los únicos datos del host que entran a una VM de job son el JIT (`host/lanzar-vm:28-33`, `host/qemu-vm:59`).

**Imagen dorada**
- Sin credenciales: el runner queda sin registrar (`guest/provisionar.sh:91`) y su `.env` solo tiene variables de entorno no secretas (`provisionar.sh:108-114`).
- Lo único municipal es `avd.conf` (configuración del emulador de seguridad-graneros, `provisionar.sh:154-176`). No es un secreto; se acepta.

**Vigilante de cuota (rama `feature/claude-ci-cuota-github`, commit `3d1c159…`)**
- `cuota-github.sh:186` lee la lista de la unidad fija `ci-xeon-despachador.service`, que es la municipal.
- Los avisos dicen `"CI muni:"` (`:379`, `:389`, `:409`, `:437`).
- **Riesgo real:** la unidad `ci-xeon-cuota.service` existe en el host (falla con 203/EXEC porque falta el script). En cuanto este script llegue a main y al checkout vivo, si alguien reactiva el timer, el ciclo de primera vez (`:371-379`) **borraría `RUNNER_CI` en los 29 repos municipales**, contra la decisión de César del 12-nov. Hace falta una guarda que rechace a `muni-graneros`.
- `instalar-cuota.sh` instala justamente esa unidad municipal: no se importa. El instalador nuevo cubre la instancia personal.

**Otros lectores del estado municipal**
- `notificador-telegram.sh:26`, `estado.sh:7` y `bot-telegram.py:194` leen `~/.local/state/ci-xeon`.
- La instancia personal no les será visible (sus alertas quedan en su propio directorio). Se acepta y se documenta.

**Comandos de verificación**
- No hay `.github/workflows` ni Makefile. La verificación es local: `bats tests/<archivo>.bats` (patrón de `tests/test-cuota.bats:31`) y `shellcheck`.

## Patrones de diseño (Refactoring Guru)

**No.** La solución es configuración por instancia: variables de entorno vía `EnvironmentFile` y rangos de slots disjuntos, en scripts bash. No hay variación de algoritmo ni jerarquía que justifique un patrón; meter uno sería sobreingeniería.

---

**Reglas para el constructor (todas las tareas)**
- Trabaja solo en `/tmp/ai-worktrees/ci-xeon-claude-cuota-hefesto`.
- Slug: `cuota-hefesto`. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Cada tarea sigue este orden:
  1. escribir el test;
  2. `bash $S/verificar.sh cuota-hefesto <N> --rojo '<comando>'` (debe fallar);
  3. implementar;
  4. `bash $S/verificar.sh cuota-hefesto <N> '<comando>'` (debe pasar);
  5. `git commit --only -- <rutas>`, con mensaje en español y **sin** `Co-Authored-By`.
- Nunca ejecutes `systemctl --user enable|start|restart|stop`, `sudo`, `gh variable` ni nada contra el host real. Los tests usan `gh` y `systemctl` falsos en `PATH`.
- Memoria bats: `run !` exige salida ≠ 0, y cada `run` pisa `$output`.

## Tarea 1: Despachador por dueño (estado separado y rango de slots)

**Paso 0, línea base, antes de tocar nada.** Correr y guardar fuera del repo:

```bash
bats tests/*.bats 2>&1 | tail -3 > /tmp/cuota-hefesto-base-bats.txt
shellcheck -x despachador.sh config.sh host/qemu-vm instalar-host.sh > /tmp/cuota-hefesto-base-sc.txt 2>&1; echo "rc=$?" >> /tmp/cuota-hefesto-base-sc.txt
```

Anota en el commit de la tarea cuántos tests había y si shellcheck ya avisaba. La verificación final exige **cero fallos nuevos y cero avisos nuevos**.

**Archivos:** `config.sh`, `despachador.sh` y `tests/test-dueno-despachador.bats` (nuevo).

**`config.sh`**: inmediatamente después de la línea 39 (`CI_SLOTS="${CI_SLOTS:-7}"`), agregar:

```bash
# Primer slot de ESTA instancia del despachador. La municipal usa 1..CI_SLOTS (por defecto,
# como siempre); la personal (instalar-personal.sh) usa un rango aparte, p. ej. 6..6. Cada
# instancia sólo ve SUS ficheros slot-N, así que dos rangos que se pisaran competirían por
# el mismo slot y una podría apagar la VM de la otra (limpiar_slots).
CI_SLOT_PRIMERO="${CI_SLOT_PRIMERO:-1}"
```

**`despachador.sh`**:
1. Línea 58: reemplazar por `ESTADO="${CI_ESTADO:-${XDG_STATE_HOME:-$HOME/.local/state}/ci-xeon}"`. La línea 60 (modo `CI_SECO`) queda igual.
2. `slot_libre` (líneas 126-133) queda exactamente así:

   ```bash
   slot_libre() {
     local n max primero="${CI_SLOT_PRIMERO:-1}"
     # Se valida ANTES de la aritmética: bash evaluaría una expresión arbitraria del valor.
     [[ "$primero" =~ ^[1-9][0-9]?$ ]] || return 1
     max="$(slots_max)"
     for ((n = primero; n <= max; n++)); do
       if ! slot_activo "$n" && [[ ! -f "$ESTADO/slot-$n" ]]; then echo "$n"; return 0; fi
     done
     return 1
   }
   ```

3. Inmediatamente después de la línea 845 (`if [[ "${BASH_SOURCE[0]}" != "$0" ]]; then return 0; fi`), insertar:

   ```bash
   if ! [[ "${CI_SLOT_PRIMERO:-1}" =~ ^[1-9][0-9]?$ ]]; then
     log "ERROR: CI_SLOT_PRIMERO debe ser un entero de 1 a 99; no arranco"
     exit 2
   fi
   ```

4. Línea 847 (`log "despachador arriba: …"`): agregar al final del texto ` dueño=${CI_DUENO} primer_slot=${CI_SLOT_PRIMERO:-1} estado=${ESTADO}`.
5. Cabecera (después de la línea 50): un párrafo de 3-4 líneas. Debe decir que pueden correr dos instancias (municipal y personal), cada una con su `CI_DUENO`, `CI_REPOS`, `CI_ESTADO` y un rango `CI_SLOT_PRIMERO..CI_SLOTS` disjunto (ver `instalar-personal.sh`).

**Test** (`tests/test-dueno-despachador.bats`, completo):

```bash
#!/usr/bin/env bats
# Dos instancias del despachador (municipal y personal) en el mismo host, sin mezclar
# entidades: estado separado (CI_ESTADO), rango de slots disjunto (CI_SLOT_PRIMERO) y
# rutas de la API siempre con el CI_DUENO de la instancia.
#   bats tests/test-dueno-despachador.bats
bats_require_minimum_version 1.5.0

setup() {
  export PATH="$BATS_TEST_TMPDIR/bin:$PATH"
  export XDG_STATE_HOME="$BATS_TEST_TMPDIR/state"
  export TOKEN="token-falso"
  export FAKE_GH_LOG="$BATS_TEST_TMPDIR/gh.log"
  export FAKE_SYSTEMCTL_LOG="$BATS_TEST_TMPDIR/systemctl.log"
  export FAKE_ACTIVOS="$BATS_TEST_TMPDIR/activos"
  export CI_ETC="$BATS_TEST_TMPDIR/etc"
  unset CI_ESTADO CI_SLOT_PRIMERO
  mkdir -p "$BATS_TEST_TMPDIR/bin" "$XDG_STATE_HOME" "$FAKE_ACTIVOS" "$CI_ETC"
  : > "$FAKE_GH_LOG"; : > "$FAKE_SYSTEMCTL_LOG"
  printf 'CI_SLOTS=7\n' > "$CI_ETC/config.env"

  cat > "$BATS_TEST_TMPDIR/bin/gh" <<'GH'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$FAKE_GH_LOG"
[[ "${1:-}" == auth ]] && { echo token-falso; exit 0; }
case "$*" in *".private"*) echo true ;; *) echo '{}' ;; esac
exit 0
GH
  cat > "$BATS_TEST_TMPDIR/bin/systemctl" <<'SC'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$FAKE_SYSTEMCTL_LOG"
if [[ "${1:-}" == is-active ]]; then
  u="${!#}"; n="${u#ci-xeon-vm@}"; n="${n%.service}"
  [[ -e "$FAKE_ACTIVOS/$n" ]] && exit 0
  exit 3
fi
exit 0
SC
  chmod +x "$BATS_TEST_TMPDIR/bin/gh" "$BATS_TEST_TMPDIR/bin/systemctl"
  DESPACHADOR="$(cd "$BATS_TEST_DIRNAME/.." && pwd)/despachador.sh"
  # shellcheck source=../despachador.sh
  source "$DESPACHADOR"
}

@test "sin CI_ESTADO el estado es el de siempre (instancia municipal)" {
  [ "$ESTADO" = "$XDG_STATE_HOME/ci-xeon" ]
  [ "$CUOTA_GASTO" = "$XDG_STATE_HOME/ci-xeon/gasto-api" ]
}

@test "CI_ESTADO separa todo el estado de la instancia" {
  export CI_ESTADO="$BATS_TEST_TMPDIR/personal"
  source "$DESPACHADOR"
  [ "$ESTADO" = "$BATS_TEST_TMPDIR/personal" ]
  [ -d "$BATS_TEST_TMPDIR/personal" ]
  [ "$CUOTA_GASTO" = "$BATS_TEST_TMPDIR/personal/gasto-api" ]
}

@test "sin CI_SLOT_PRIMERO el primer slot libre es el 1 (como hoy)" {
  CI_SLOTS=5
  run slot_libre
  [ "$status" -eq 0 ]
  [ "$output" = "1" ]
}

@test "con CI_SLOT_PRIMERO=6 nunca elige ni consulta un slot de la otra instancia" {
  CI_SLOTS=7; CI_SLOT_PRIMERO=6
  run slot_libre
  [ "$status" -eq 0 ]
  [ "$output" = "6" ]
  : > "$FAKE_ACTIVOS/6"
  run slot_libre
  [ "$output" = "7" ]
  : > "$FAKE_ACTIVOS/7"
  run slot_libre
  [ "$status" -eq 1 ]
  [ -z "$output" ]
  [ "$(grep -cE 'ci-xeon-vm@[1-5]\.service' "$FAKE_SYSTEMCTL_LOG" || true)" -eq 0 ]
}

@test "CI_SLOT_PRIMERO mayor que los slots del host: no hay slot" {
  CI_SLOTS=5; CI_SLOT_PRIMERO=6
  run slot_libre
  [ "$status" -eq 1 ]
}

@test "CI_SLOT_PRIMERO no numerico: slot_libre falla sin evaluarlo" {
  CI_SLOTS=7
  CI_SLOT_PRIMERO='a[$(touch "$BATS_TEST_TMPDIR/inyectado")]'
  run slot_libre
  [ "$status" -eq 1 ]
  [ ! -e "$BATS_TEST_TMPDIR/inyectado" ]
}

@test "las rutas de la API usan el CI_DUENO de la instancia" {
  CI_DUENO=dueno-personal; CI_REPOS="repo-x"
  verificar_repos 2>/dev/null
  [ "${REPOS_OK[*]}" = "repo-x" ]
  [ "$(grep -c 'repos/dueno-personal/repo-x' "$FAKE_GH_LOG" || true)" -eq 1 ]
  [ "$(grep -c 'muni-graneros' "$FAKE_GH_LOG" || true)" -eq 0 ]
}

@test "el despachador no arranca con CI_SLOT_PRIMERO invalido" {
  run env CI_SECO=1 CI_UNA_VEZ=1 CI_SLOT_PRIMERO=0 bash "$DESPACHADOR"
  [ "$status" -eq 2 ]
  [[ "$output" == *"CI_SLOT_PRIMERO"* ]]
  [ "$(grep -c 'api' "$FAKE_GH_LOG" || true)" -eq 0 ]
}
```

**Verificación:**
- `bash $S/verificar.sh cuota-hefesto 1 --rojo 'bats tests/test-dueno-despachador.bats'`: antes de implementar falla (salida ≠ 0).
- `bash $S/verificar.sh cuota-hefesto 1 'bats tests/test-dueno-despachador.bats && bats tests/test-reparto-slots.bats tests/test-slot-reserva.bats tests/test-cuota.bats tests/test-visibilidad-cache.bats'`: salida esperada `8 tests, 0 failures` más los conteos de los otros archivos, todos con 0 failures.

**Criterios de aceptación:**
- Sin `CI_ESTADO` ni `CI_SLOT_PRIMERO`, el comportamiento es idéntico al de hoy (los tests existentes siguen verdes).
- Ninguna operación aritmética usa `CI_SLOT_PRIMERO` sin validarlo antes.
- Commit: `feat(ci): el despachador admite una segunda instancia por dueño con estado y slots propios`.

## Tarea 2: Los slots personales no montan la caché municipal

**Archivos:** `config.sh`, `host/qemu-vm`, `instalar-host.sh` y `tests/test-cache-por-slot.bats` (nuevo).

**`config.sh`**: al final del archivo, agregar:

```bash
# Slots cuyas VMs NO montan la caché de dependencias (números separados por espacios). La
# caché se arma con los lockfiles de los repos municipales (recoger-locks.sh): trae los
# nombres de esos repos y de sus paquetes privados (directorios vacíos). Los slots de la
# cuenta personal (instalar-personal.sh) no deben verla. instalar-host.sh lo escribe en
# /etc/ci-xeon/config.env y de ahí lo lee qemu-vm. Vacío = todos la montan (como siempre).
CI_SLOTS_SIN_CACHE="${CI_SLOTS_SIN_CACHE:-}"
```

**`host/qemu-vm`**:
1. Línea 23 (`source /etc/ci-xeon/config.env`) se reemplaza por:

   ```bash
   # CI_CONFIG_ENV sólo lo usan las pruebas. qemu-vm corre como ci-xeon con el entorno que fija
   # root (unidad ci-xeon-vm@, runuser o systemd-run), así que leer otro archivo no da a nadie
   # más permisos de los que ya tiene quien lo ejecuta.
   source "${CI_CONFIG_ENV:-/etc/ci-xeon/config.env}"
   ```

   Mantener el `# shellcheck source=/dev/null` de la línea 22.
2. Línea 102: reemplazar `if [[ "$modo" == job && -r "$cache_deps" ]]; then` por:

   ```bash
   sin_cache=0
   if [[ "$nombre" =~ ^slot-([0-9]+)$ ]] && [[ " ${CI_SLOTS_SIN_CACHE:-} " == *" ${BASH_REMATCH[1]} "* ]]; then
     sin_cache=1
   fi
   if [[ "$modo" == job && -r "$cache_deps" && "$sin_cache" == 0 ]]; then
   ```

   Encima, un comentario de dos líneas: los slots de `CI_SLOTS_SIN_CACHE` (cuenta personal) no ven la caché municipal.

**`instalar-host.sh`**:
1. Después de la línea 38 (comprobación de `OPERADOR`), agregar esta línea exacta:

   ```bash
   [[ "${CI_SLOTS_SIN_CACHE}" =~ ^[0-9\ ]*$ ]] || { echo "CI_SLOTS_SIN_CACHE: sólo números de slot separados por espacios" >&2; exit 1; }
   ```

2. En el heredoc de `config.env` (líneas 69-78), agregar antes de `EOF` esta línea exacta: `CI_SLOTS_SIN_CACHE="${CI_SLOTS_SIN_CACHE}"`.

**Test** (`tests/test-cache-por-slot.bats`, completo):

```bash
#!/usr/bin/env bats
# La caché de dependencias (armada con lockfiles municipales) no se monta en los slots de
# la cuenta personal (CI_SLOTS_SIN_CACHE). Con la lista vacía todo sigue como siempre.
#   bats tests/test-cache-por-slot.bats
bats_require_minimum_version 1.5.0

setup() {
  REPO="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  T="$BATS_TEST_TMPDIR"
  export PATH="$T/bin:$PATH"
  export QEMU_ARGS="$T/qemu-args"
  mkdir -p "$T/bin" "$T/ci/tmp" "$T/ci/logs" "$T/cache" "$T/params"
  printf 'e30=' > "$T/params/jit"
  : > "$T/cache/cache-deps.img"
  cat > "$T/bin/qemu-system-x86_64" <<'Q'
#!/usr/bin/env bash
printf '%s\n' "$@" > "$QEMU_ARGS"
exit 0
Q
  chmod +x "$T/bin/qemu-system-x86_64"
  escribir_config "6 7"
}

escribir_config() {
  cat > "$T/config.env" <<EOF
CI_SLOTS=7
CI_VCPU=1
CI_RAM_GB=1
CI_DIR=$T/ci
CI_USUARIO=nadie
CI_LOGS_DIAS=7
CI_CACHE_DIR=$T/cache
CI_SLOTS_SIN_CACHE="$1"
EOF
}

monta_cache() { grep -cx 'virtio-blk-pci,drive=cachedeps,serial=ci-xeon-cache' "$QEMU_ARGS" || true; }

@test "un slot municipal monta la cache como siempre" {
  run env CI_CONFIG_ENV="$T/config.env" "$REPO/host/qemu-vm" slot-1 job no "$T/params"
  [ "$status" -eq 0 ]
  [ "$(monta_cache)" -eq 1 ]
}

@test "un slot de CI_SLOTS_SIN_CACHE no monta la cache" {
  run env CI_CONFIG_ENV="$T/config.env" "$REPO/host/qemu-vm" slot-6 job no "$T/params"
  [ "$status" -eq 0 ]
  [ -s "$QEMU_ARGS" ]
  [ "$(monta_cache)" -eq 0 ]
}

@test "slot-16 no se confunde con el slot 6" {
  escribir_config "6"
  run env CI_CONFIG_ENV="$T/config.env" "$REPO/host/qemu-vm" slot-16 job no "$T/params"
  [ "$status" -eq 0 ]
  [ "$(monta_cache)" -eq 1 ]
}

@test "con CI_SLOTS_SIN_CACHE vacio todos los slots montan la cache (por defecto)" {
  escribir_config ""
  run env CI_CONFIG_ENV="$T/config.env" "$REPO/host/qemu-vm" slot-6 job no "$T/params"
  [ "$status" -eq 0 ]
  [ "$(monta_cache)" -eq 1 ]
}

@test "config.sh deja CI_SLOTS_SIN_CACHE vacio por defecto" {
  run bash -c 'unset CI_SLOTS_SIN_CACHE; source "$1/config.sh"; printf "[%s]" "$CI_SLOTS_SIN_CACHE"' _ "$REPO"
  [ "$output" = "[]" ]
}

@test "instalar-host.sh valida CI_SLOTS_SIN_CACHE y lo escribe en config.env" {
  [ "$(grep -cF 'CI_SLOTS_SIN_CACHE="${CI_SLOTS_SIN_CACHE}"' "$REPO/instalar-host.sh")" -eq 1 ]
  [ "$(grep -cF '[[ "${CI_SLOTS_SIN_CACHE}" =~ ^[0-9\ ]*$ ]]' "$REPO/instalar-host.sh")" -eq 1 ]
}
```

**Verificación:**
- `bash $S/verificar.sh cuota-hefesto 2 --rojo 'bats tests/test-cache-por-slot.bats'`: falla antes de implementar.
- `bash $S/verificar.sh cuota-hefesto 2 'bats tests/test-cache-por-slot.bats && shellcheck -x host/qemu-vm instalar-host.sh config.sh'`: salida esperada `6 tests, 0 failures` y shellcheck sin avisos nuevos respecto de la línea base.

**Criterios de aceptación:**
- Con `CI_SLOTS_SIN_CACHE` vacío, `qemu-vm` produce exactamente los mismos argumentos que hoy.
- `host/lanzar-vm` no se toca.
- Commit: `feat(ci): los slots de la cuenta personal no montan la caché municipal`.

## Tarea 3: Vigilante de cuota traído y limitado a la cuenta de su instancia

**3a. Copia fiel (commit propio).** Ejecutar exactamente:

```bash
git checkout feature/claude-ci-cuota-github -- cuota-github.sh tests/test-cuota-github.bats tests/test-cuota-github-endurecer.bats tests/test-cuota-github-limites.bats
sed -i 's/muni-graneros/dueno-prueba/g' tests/test-cuota-github.bats tests/test-cuota-github-endurecer.bats tests/test-cuota-github-limites.bats
```

**No** traer `instalar-cuota.sh`: instala la unidad municipal `ci-xeon-cuota`, que César desactivó.

Comprobar la fidelidad (salida esperada: las tres líneas `… fiel` y ninguna diferencia):

```bash
git diff --quiet feature/claude-ci-cuota-github -- cuota-github.sh && echo "cuota-github.sh fiel"
for f in tests/test-cuota-github.bats tests/test-cuota-github-endurecer.bats tests/test-cuota-github-limites.bats; do diff <(git show "feature/claude-ci-cuota-github:$f" | sed 's/muni-graneros/dueno-prueba/g') "$f" && echo "$f fiel"; done
```

Verificar con `bats tests/test-cuota-github.bats tests/test-cuota-github-endurecer.bats tests/test-cuota-github-limites.bats` (0 failures). Commit: `chore(ci): trae el vigilante de cuota de feature/claude-ci-cuota-github (copia fiel)`.

**3b. Parametrización de `cuota-github.sh`:**
1. Después de la línea 55 (`ESTADO="${CUOTA_ESTADO:-…}"`), agregar:

   ```bash
   # Instancia: la lista sale del despachador de ESTA instancia y los avisos llevan su etiqueta.
   CUOTA_UNIDAD_DESPACHADOR="${CUOTA_UNIDAD_DESPACHADOR:-ci-xeon-despachador.service}"
   CUOTA_ETIQUETA="${CUOTA_ETIQUETA:-$CI_DUENO}"
   # Cuentas que este vigilante NUNCA gestiona. La municipal tiene RUNNER_CI=xeon fijo en todos
   # sus repos por decisión de César (2026-11-12): un ciclo «primera vez» lo borraría. Con ':-'
   # un valor vacío no desactiva la protección.
   CUOTA_DUENOS_PROHIBIDOS="${CUOTA_DUENOS_PROHIBIDOS:-muni-graneros}"

   dueno_prohibido() {
     local -a lista=()
     local d
     read -r -a lista <<<"$CUOTA_DUENOS_PROHIBIDOS"
     for d in "${lista[@]+"${lista[@]}"}"; do
       [[ "${CI_DUENO,,}" == "${d,,}" ]] && return 0
     done
     return 1
   }
   ```

2. Como **primera** sentencia de `ciclo()`, antes de `if ! validar_ventana`:

   ```bash
     if dueno_prohibido; then
       printf 'cuota-github: la cuenta %s no se gestiona: su RUNNER_CI es fijo (CUOTA_DUENOS_PROHIBIDOS); no se toca nada\n' "$CI_DUENO" >&2
       return 2
     fi
   ```

3. Línea 186: reemplazar `ci-xeon-despachador.service` por `"$CUOTA_UNIDAD_DESPACHADOR"`.
4. En las cuatro llamadas a `avisar` (líneas 379, 389, 409 y 437), reemplazar el prefijo literal `CI muni: ` por `CI ${CUOTA_ETIQUETA}: `. El resto del texto no cambia.
5. En el bloque `AJUSTES` de la cabecera, documentar `CUOTA_UNIDAD_DESPACHADOR`, `CUOTA_ETIQUETA` y `CUOTA_DUENOS_PROHIBIDOS` (una línea cada una).

**Test** (`tests/test-cuota-github-dueno.bats`, completo):

```bash
#!/usr/bin/env bats
# Vigilante de cuota por dueño: nunca toca la cuenta municipal, lee la lista del despachador
# de SU instancia, avisa con su etiqueta y no oscila más de una vez al cambiar de mes.
#   bats tests/test-cuota-github-dueno.bats
bats_require_minimum_version 1.5.0

setup() {
  export FAKE="$BATS_TEST_TMPDIR/fake"; mkdir -p "$FAKE" "$BATS_TEST_TMPDIR/bin"
  export FAKE_LOG="$BATS_TEST_TMPDIR/gh.log"; : > "$FAKE_LOG"
  export SYSCTL_LOG="$BATS_TEST_TMPDIR/systemctl.log"; : > "$SYSCTL_LOG"
  export AVISOS="$BATS_TEST_TMPDIR/avisos.log"; : > "$AVISOS"
  export PATH="$BATS_TEST_TMPDIR/bin:$PATH"
  export CUOTA_ESTADO="$BATS_TEST_TMPDIR/estado"
  export CUOTA_AVISAR="$BATS_TEST_TMPDIR/bin/avisar"
  export CI_DUENO=dueno-prueba
  export CI_REPOS="repo-a repo-b"
  export CUOTA_EXCLUIR=""
  export CUOTA_AHORA=1794873600   # 2026-11-17T00:00:00Z
  export CUOTA_DESPACHADOR_ENVIRON=/dev/null
  unset CUOTA_VENTANA_MIN CUOTA_DUENOS_PROHIBIDOS CUOTA_UNIDAD_DESPACHADOR CUOTA_ETIQUETA

  cat > "$BATS_TEST_TMPDIR/bin/avisar" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$1" >> "$AVISOS"
EOF
  cat > "$BATS_TEST_TMPDIR/bin/systemctl" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$SYSCTL_LOG"
echo 0
EOF
  cat > "$BATS_TEST_TMPDIR/bin/gh" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$FAKE_LOG"
case "$1" in
  auth) echo token-falso; exit 0 ;;
  variable)
    repo="${*##*-R }"; repo="${repo##*/}"
    f="$FAKE/fail__variable_${2}_${repo}"
    if [[ -f "$f" ]]; then cat "$f" >&2; exit 1; fi
    exit 0 ;;
  api)
    shift; jq_expr=""; path=""
    while (($#)); do
      case "$1" in
        --jq) jq_expr="$2"; shift 2 ;;
        -X) shift 2 ;;
        --paginate) shift ;;
        *) path="$1"; shift ;;
      esac
    done
    key="${path%%\?*}"; key="${key//\//__}"
    if [[ -f "$FAKE/fail__$key" ]]; then cat "$FAKE/fail__$key" >&2; exit 1; fi
    if [[ -f "$FAKE/$key.json" ]]; then json="$(cat "$FAKE/$key.json")"
    else
      case "$key" in
        *__actions__runs) json='{"workflow_runs":[]}' ;;
        *__jobs) json='{"jobs":[]}' ;;
        *) json='[]' ;;
      esac
    fi
    if [[ -n "$jq_expr" ]]; then printf '%s' "$json" | jq -r "$jq_expr"; else printf '%s\n' "$json"; fi
    exit 0 ;;
esac
exit 0
EOF
  chmod +x "$BATS_TEST_TMPDIR/bin/gh" "$BATS_TEST_TMPDIR/bin/avisar" "$BATS_TEST_TMPDIR/bin/systemctl"
  echo '[{"name":"repo-a"},{"name":"repo-b"}]' > "$FAKE/user__repos.json"
  SCRIPT="$(cd "$BATS_TEST_DIRNAME/.." && pwd)/cuota-github.sh"
  mkdir -p "$CUOTA_ESTADO"
}

modo() { cat "$CUOTA_ESTADO/modo"; }
llamadas() { grep -c -- "$1" "$FAKE_LOG" || true; }
# Run <run> de repo-a rechazado por pago fallido: job <job> sin runner ni steps.
rechazo() {
  echo "{\"jobs\":[{\"id\":${2},\"conclusion\":\"failure\",\"runner_name\":\"\",\"steps\":[]}]}" \
    > "$FAKE/repos__dueno-prueba__repo-a__actions__runs__${1}__jobs.json"
  echo '[{"message":"The job was not started because recent account payments have failed or your spending limit needs to be increased."}]' \
    > "$FAKE/repos__dueno-prueba__repo-a__check-runs__${2}__annotations.json"
}

@test "la cuenta municipal no se gestiona: sale 2 sin llamar a gh ni crear estado" {
  rmdir "$CUOTA_ESTADO"
  export CI_DUENO=muni-graneros
  run "$SCRIPT"
  [ "$status" -eq 2 ]
  [[ "$output" == *"no se gestiona"* ]]
  [ ! -s "$FAKE_LOG" ]
  [ ! -e "$CUOTA_ESTADO" ]
  [ ! -s "$AVISOS" ]
}

@test "la comparacion del dueno prohibido no distingue mayusculas" {
  export CI_DUENO=Muni-Graneros
  run "$SCRIPT"
  [ "$status" -eq 2 ]
  [ ! -s "$FAKE_LOG" ]
}

@test "CUOTA_DUENOS_PROHIBIDOS vacio no desactiva la proteccion municipal" {
  export CUOTA_DUENOS_PROHIBIDOS="" CI_DUENO=muni-graneros
  run "$SCRIPT"
  [ "$status" -eq 2 ]
  [ ! -s "$FAKE_LOG" ]
}

@test "la lista de repos sale de la unidad del despachador de esta instancia" {
  unset CUOTA_DESPACHADOR_ENVIRON
  export CUOTA_UNIDAD_DESPACHADOR=ci-xeon-despachador-personal.service
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [ "$(grep -cF 'ci-xeon-despachador-personal.service' "$SYSCTL_LOG" || true)" -eq 1 ]
  [ "$(grep -cF 'ci-xeon-despachador.service' "$SYSCTL_LOG" || true)" -eq 0 ]
}

@test "los avisos llevan la etiqueta de la instancia" {
  export CUOTA_ETIQUETA=personal
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  grep -q '^CI personal: modo GitHub primero' "$AVISOS"
  [ "$(grep -c 'CI muni' "$AVISOS" || true)" -eq 0 ]
}

@test "sin etiqueta los avisos usan el nombre del dueno" {
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  grep -q '^CI dueno-prueba: modo GitHub primero' "$AVISOS"
}

@test "dia 1 con el pago aun fallido: vuelve al Xeon una vez y no oscila ese dia ni el siguiente" {
  echo xeon > "$CUOTA_ESTADO/modo"; echo 2026-10 > "$CUOTA_ESTADO/mes"
  echo '{"workflow_runs":[{"id":77}]}' > "$FAKE/repos__dueno-prueba__repo-a__actions__runs.json"
  rechazo 77 501
  export CUOTA_AHORA=1793491500   # 2026-11-01T00:05:00Z
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [ "$(modo)" = "xeon" ]
  [ "$(cat "$CUOTA_ESTADO/mes")" = "2026-11" ]
  [ "$(llamadas '^variable delete')" -eq 2 ]
  # Mismo dia, otro rechazo: sigue en el Xeon sin volver a GitHub.
  : > "$FAKE_LOG"
  echo '{"workflow_runs":[{"id":77},{"id":78}]}' > "$FAKE/repos__dueno-prueba__repo-a__actions__runs.json"
  rechazo 78 502
  export CUOTA_AHORA=1793491800   # 2026-11-01T00:10:00Z
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [ "$(modo)" = "xeon" ]
  [ "$(llamadas '^variable delete')" -eq 0 ]
  # Dia siguiente: tampoco vuelve a GitHub (el mes guardado ya es el actual).
  : > "$FAKE_LOG"
  export CUOTA_AHORA=1793577900   # 2026-11-02T00:05:00Z
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [ "$(modo)" = "xeon" ]
  [ "$(llamadas '^variable delete')" -eq 0 ]
}
```

**Verificación:**
- `bash $S/verificar.sh cuota-hefesto 3 --rojo 'bats tests/test-cuota-github-dueno.bats'`: falla antes de 3b.
- `bash $S/verificar.sh cuota-hefesto 3 'bats tests/test-cuota-github-dueno.bats tests/test-cuota-github.bats tests/test-cuota-github-endurecer.bats tests/test-cuota-github-limites.bats && shellcheck -x cuota-github.sh'`: salida esperada `7 tests, 0 failures` en el nuevo, 0 failures en los copiados y shellcheck con rc=0.

**Criterios de aceptación:**
- Con `CI_DUENO=muni-graneros` (en cualquier capitalización), el script sale con 2 **antes** de cualquier llamada a `gh`.
- Ninguna lógica del ciclo cambia, salvo la guarda, la unidad y el prefijo de los avisos.
- Commit 3b: `feat(ci): el vigilante de cuota se limita a la cuenta de su instancia y nunca toca la municipal`.

## Tarea 4: Instalador de la instancia personal y documentación

**Archivos:** `instalar-personal.sh` (nuevo, `chmod +x`), `docs/cuenta-personal.md` (nuevo) y `tests/test-instalar-personal.bats` (nuevo).

**`instalar-personal.sh`**. El contrato exacto, en este orden:
- **Cabecera:**
  - qué instala;
  - que **no** toca `ci-xeon-despachador.service` (solo lee su `Environment`);
  - los tres modos: `--seco`, sin flags y `--activar`;
  - las variables `PERSONAL_DUENO`, `PERSONAL_REPOS`, `PERSONAL_SLOT_PRIMERO` y `PERSONAL_SLOT_ULTIMO`;
  - remitir a `docs/cuenta-personal.md`.
  
  Debe empezar con `set -euo pipefail` y `AQUI="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"`.
- **Variables:**

  ```bash
  DUENO="${PERSONAL_DUENO:-buguenocesar92}"
  REPOS="${PERSONAL_REPOS:-calify-fit-api calify-fit hefesto-portal infra-contabo hefesto-scaffold hefesto-laravel-candados ci-xeon}"
  PRIMERO="${PERSONAL_SLOT_PRIMERO:-6}"
  ULTIMO="${PERSONAL_SLOT_ULTIMO:-6}"
  PROHIBIDOS="${CUOTA_DUENOS_PROHIBIDOS:-muni-graneros}"
  ESTADO_BASE="${XDG_STATE_HOME:-$HOME/.local/state}"
  ESTADO_PERSONAL="$ESTADO_BASE/ci-xeon-personal"
  ESTADO_MUNI="$ESTADO_BASE/ci-xeon"
  CI_ETC="${CI_ETC:-/etc/ci-xeon}"
  U="$HOME/.config/systemd/user"
  ENVF="$HOME/.config/ci-xeon/personal.env"
  DESP=ci-xeon-despachador-personal.service
  CUOTA_SVC=ci-xeon-cuota-personal.service
  CUOTA_TIMER=ci-xeon-cuota-personal.timer
  MUNI=ci-xeon-despachador.service
  falla() { printf 'instalar-personal: %s\n' "$1" >&2; exit "${2:-1}"; }
  ```

- **Validaciones** (en todos los modos; si fallan, `exit 2`):
  - el argumento es `--seco`, `--activar` o vacío;
  - `DUENO =~ ^[A-Za-z0-9][A-Za-z0-9-]{0,38}$`;
  - si `DUENO` coincide sin distinguir mayúsculas con algún nombre de `PROHIBIDOS` (leído con `read -r -a`), el mensaje es `falla "${DUENO} es la cuenta municipal: no se mezcla con la instancia personal" 2`;
  - `REPOS =~ ^[A-Za-z0-9._-]+( [A-Za-z0-9._-]+)*$`;
  - `if ! [[ "$PRIMERO" =~ ^[1-9][0-9]?$ && "$ULTIMO" =~ ^[1-9][0-9]?$ ]] || (( PRIMERO > ULTIMO )); then falla "PERSONAL_SLOT_PRIMERO/ULTIMO inválidos" 2; fi`.
- **Cuatro funciones de contenido** (heredoc sin comillas, sin espacios al final de línea):
  - `contenido_env`:

    ```
    # Generado por instalar-personal.sh. Sin secretos: cada script pide el token a gh.
    CI_DUENO=${DUENO}
    CI_REPOS="${REPOS}"
    CI_ESTADO=${ESTADO_PERSONAL}
    CI_SLOT_PRIMERO=${PRIMERO}
    CI_SLOTS=${ULTIMO}
    CUOTA_ESTADO=${ESTADO_PERSONAL}/cuota-github
    CUOTA_UNIDAD_DESPACHADOR=${DESP}
    CUOTA_ETIQUETA=personal
    ```

  - `unidad_despachador`:
    - `[Unit]`: `Description=CI del Xeon (cuenta personal ${DUENO}): una VM efímera por job con etiqueta xeon-ci`.
    - `[Service]`: `EnvironmentFile=${ENVF}`, `ExecStart=${AQUI}/despachador.sh`, `Restart=always`, `RestartSec=30`, `Nice=5`.
    - `[Install]`: `WantedBy=default.target`.
  - `unidad_cuota`:
    - `[Unit]`: `Description=CI del Xeon (cuenta personal): GitHub primero, Xeon al agotar la cuota`.
    - `[Service]`: `Type=oneshot`, `TimeoutStartSec=240`, `EnvironmentFile=${ENVF}`, `ExecStart=${AQUI}/cuota-github.sh`.
  - `unidad_timer`:
    - `[Unit]`: `Description=CI del Xeon (cuenta personal): vigilancia de la cuota cada 5 minutos`.
    - `[Timer]`: `OnBootSec=3min`, `OnUnitActiveSec=5min`, `AccuracySec=30s`.
    - `[Install]`: `WantedBy=timers.target`.
- **`--seco`:** para cada uno de los cuatro archivos, imprime `printf '# %s\n' <ruta>`, luego el contenido y una línea en blanco. Después `exit 0`, sin llamar a `gh` ni a `systemctl` y sin escribir nada.
- **Comprobaciones** (sin flags y con `--activar`, en este orden; si fallan, `exit 1` sin escribir nada):
  1. Ruta efímera: copiar literalmente la función `en_ruta_efimera` de `git show feature/claude-ci-cuota-github:instalar-cuota.sh` (líneas 57-70, que usan `CUOTA_RUTAS_EFIMERAS`, por defecto `/tmp /var/tmp`). Mensaje: `"${AQUI} está en una ruta efímera; instala desde el checkout estable (~/Dev/scripts/ci-xeon)"`.
  2. `gh auth token --user "$DUENO" >/dev/null 2>&1 || falla "gh no tiene la cuenta ${DUENO} (gh auth login)"`.
  3. Slots municipales:

     ```bash
     muni_slots="$(systemctl --user show "$MUNI" -p Environment --value 2>/dev/null | tr ' ' '\n' | sed -n 's/^CI_SLOTS=\([0-9][0-9]*\)$/\1/p' | tail -1)"
     # shellcheck disable=SC2016  # $1 y $CI_SLOTS los expande el bash -c
     [[ -n "$muni_slots" ]] || muni_slots="$(env -u CI_SLOTS bash -c 'source "$1/config.sh" && printf %s "$CI_SLOTS"' _ "$AQUI")"
     ```

     Si `muni_slots` no es un número, `falla "no pude leer los slots de la instancia municipal"`. Si `(( PRIMERO <= muni_slots ))`, `falla "los slots ${PRIMERO}..${ULTIMO} se solapan con los de la instancia municipal (1..${muni_slots})"`.
  4. `host_slots` = `sed -n 's/^CI_SLOTS=\([0-9][0-9]*\)$/\1/p' "$CI_ETC/config.env" | tail -1`. Si está vacío o `ULTIMO > host_slots`: `falla "el host acepta hasta el slot ${host_slots:-?} (${CI_ETC}/config.env): lanzar-vm rechazaría el slot ${ULTIMO}"`.
  5. `sin_cache` = `sed -n 's/^CI_SLOTS_SIN_CACHE="\{0,1\}\([0-9 ]*\)"\{0,1\}$/\1/p' "$CI_ETC/config.env" | tail -1`. Para cada `n` en `PRIMERO..ULTIMO`:
     - si `" ${sin_cache} "` no contiene `" ${n} "`: `falla "el slot ${n} montaría la caché municipal: corre antes sudo CI_SLOTS_SIN_CACHE=\"${PRIMERO}..${ULTIMO}\" instalar-host.sh (ver docs/cuenta-personal.md)"`;
     - si existe `$ESTADO_MUNI/slot-$n`: `falla "la instancia municipal todavía tiene slot-${n} en ${ESTADO_MUNI}: espera a que lo libere"`.
- **Escritura:**

  ```bash
  umask 077
  mkdir -p "$U" "$(dirname "$ENVF")"
  contenido_env > "$ENVF"
  unidad_despachador > "$U/$DESP"
  unidad_cuota > "$U/$CUOTA_SVC"
  unidad_timer > "$U/$CUOTA_TIMER"
  systemctl --user daemon-reload
  ```

  Luego, con `--activar`: `systemctl --user enable --now "$DESP" "$CUOTA_TIMER"` y el mensaje con el log (`journalctl --user -u ci-xeon-despachador-personal -f`). Sin flags: `echo "Unidades escritas sin activar. Para activar: $0 --activar"`.
- **Prohibido en este script:** cualquier `systemctl` sobre `$MUNI` que no sea `show`, y escribir en `ci-xeon-despachador.service`, `ci-xeon-cuota.*` o `telegram.env`.

**`docs/cuenta-personal.md`** (español, menos de 120 líneas). Secciones:
1. **Qué es.** Segunda instancia del CI del Xeon para los repos privados de la cuenta personal:
   - estado propio en `~/.local/state/ci-xeon-personal`;
   - slots `6..6` disjuntos de los municipales (`1..5`);
   - sin la caché municipal;
   - vigilante de cuota de esa cuenta.
2. **Activación** (la hace el arquitecto, después del merge y de actualizar el checkout estable):
   1. `grep ^CI_SLOTS= /etc/ci-xeon/config.env` (debe ser ≥ 6).
   2. `sudo CI_SLOTS=<ese valor> CI_SLOTS_SIN_CACHE="6 7" ~/Dev/scripts/ci-xeon/instalar-host.sh` (las VMs en curso siguen: `Wants`, no `Requires`).
   3. `~/Dev/scripts/ci-xeon/instalar-personal.sh --seco`.
   4. `~/Dev/scripts/ci-xeon/instalar-personal.sh`.
   5. Simulacro: `(set -a; . ~/.config/ci-xeon/personal.env; set +a; CI_SECO=1 CI_UNA_VEZ=1 ~/Dev/scripts/ci-xeon/despachador.sh)`.
   6. `~/Dev/scripts/ci-xeon/instalar-personal.sh --activar`.
   7. Comprobar que el JIT con `runner_group_id: 1` funciona en un repo de usuario con un job real.
3. **Vuelta atrás:**
   - `systemctl --user disable --now ci-xeon-despachador-personal.service ci-xeon-cuota-personal.timer`;
   - `for r in <lista>; do gh variable delete RUNNER_CI -R buguenocesar92/$r; done` (solo cuenta personal);
   - borrar los 3 archivos de unidad y `~/.config/ci-xeon/personal.env`;
   - `systemctl --user daemon-reload`.
   
   La instancia municipal no se toca.
4. **Workflows de los repos Hefesto** (otro plan, un PR por repo). Fragmento exacto, que va en la clave `runs-on` (no en `if`):

   ```yaml
   runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
   ```

   Repos: calify-fit-api, calify-fit, hefesto-portal, infra-contabo, hefesto-scaffold, hefesto-laravel-candados, ci-xeon. Los jobs `[self-hosted, isla-*]` no se tocan.
5. **Límites conocidos:**
   - las alertas de la instancia personal quedan en su `alertas/` y no van a Telegram;
   - `estado.sh` y `bot-telegram.py` solo muestran la municipal;
   - una VM más presiona la memoria (la guarda `CI_MEM_RESERVA_GB` sigue aplicando);
   - `ci-xeon-cuota.service` (municipal) sigue desactivado, y si se arrancara, la guarda lo hace salir con 2.

**Test** (`tests/test-instalar-personal.bats`, completo):

```bash
#!/usr/bin/env bats
# Instalador de la instancia personal: idempotente, con simulacro, sin tocar la instancia
# municipal y negándose a instalar si los slots, la caché o la cuenta no cuadran.
#   bats tests/test-instalar-personal.bats
bats_require_minimum_version 1.5.0

setup() {
  REPO="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  SCRIPT="$REPO/instalar-personal.sh"
  export HOME="$BATS_TEST_TMPDIR/home"
  export XDG_STATE_HOME="$HOME/.local/state"
  export CI_ETC="$BATS_TEST_TMPDIR/etc"
  export CUOTA_RUTAS_EFIMERAS="/ruta-efimera-de-prueba"
  export SYSCTL_LOG="$BATS_TEST_TMPDIR/systemctl.log"
  export GH_LOG="$BATS_TEST_TMPDIR/gh.log"
  export FAKE_ENV_MUNI="CI_SLOTS=5"
  unset PERSONAL_DUENO PERSONAL_REPOS PERSONAL_SLOT_PRIMERO PERSONAL_SLOT_ULTIMO CUOTA_DUENOS_PROHIBIDOS CI_SLOTS GH_SIN_CUENTA
  UD="$HOME/.config/systemd/user"
  ENVF="$HOME/.config/ci-xeon/personal.env"
  mkdir -p "$BATS_TEST_TMPDIR/bin" "$UD" "$XDG_STATE_HOME/ci-xeon" "$CI_ETC"
  export PATH="$BATS_TEST_TMPDIR/bin:$PATH"
  : > "$SYSCTL_LOG"; : > "$GH_LOG"
  printf 'CI_SLOTS=7\nCI_SLOTS_SIN_CACHE="6 7"\n' > "$CI_ETC/config.env"
  printf 'MUNI-SIN-TOCAR\n' > "$UD/ci-xeon-despachador.service"
  cat > "$BATS_TEST_TMPDIR/bin/systemctl" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$SYSCTL_LOG"
if [[ "$*" == "--user show ci-xeon-despachador.service -p Environment --value" ]]; then
  printf '%s\n' "$FAKE_ENV_MUNI"
fi
exit 0
EOF
  cat > "$BATS_TEST_TMPDIR/bin/gh" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$GH_LOG"
[[ -n "${GH_SIN_CUENTA:-}" ]] && exit 1
echo token-falso
EOF
  chmod +x "$BATS_TEST_TMPDIR/bin/systemctl" "$BATS_TEST_TMPDIR/bin/gh"
}

@test "--seco imprime las unidades y no escribe ni llama a nada" {
  run "$SCRIPT" --seco
  [ "$status" -eq 0 ]
  [[ "$output" == *"ci-xeon-despachador-personal.service"* ]]
  [[ "$output" == *"EnvironmentFile=$ENVF"* ]]
  [[ "$output" == *"ExecStart=$REPO/despachador.sh"* ]]
  [[ "$output" == *"ExecStart=$REPO/cuota-github.sh"* ]]
  [[ "$output" == *"CI_DUENO=buguenocesar92"* ]]
  [[ "$output" == *"CI_SLOT_PRIMERO=6"* ]]
  [ ! -e "$ENVF" ]
  [ ! -e "$UD/ci-xeon-despachador-personal.service" ]
  [ ! -s "$SYSCTL_LOG" ]
  [ ! -s "$GH_LOG" ]
}

@test "sin flags escribe las unidades y recarga, pero no activa nada" {
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  grep -qx 'CI_DUENO=buguenocesar92' "$ENVF"
  grep -qx 'CI_REPOS="calify-fit-api calify-fit hefesto-portal infra-contabo hefesto-scaffold hefesto-laravel-candados ci-xeon"' "$ENVF"
  grep -qx "CI_ESTADO=$XDG_STATE_HOME/ci-xeon-personal" "$ENVF"
  grep -qx 'CI_SLOT_PRIMERO=6' "$ENVF"
  grep -qx 'CI_SLOTS=6' "$ENVF"
  grep -qx 'CUOTA_UNIDAD_DESPACHADOR=ci-xeon-despachador-personal.service' "$ENVF"
  [ -f "$UD/ci-xeon-despachador-personal.service" ]
  [ -f "$UD/ci-xeon-cuota-personal.service" ]
  [ -f "$UD/ci-xeon-cuota-personal.timer" ]
  grep -qx -- '--user daemon-reload' "$SYSCTL_LOG"
  [ "$(grep -cE 'enable|start' "$SYSCTL_LOG" || true)" -eq 0 ]
}

@test "es idempotente: dos corridas dejan los mismos archivos" {
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  antes="$(cat "$ENVF" "$UD"/ci-xeon-*-personal.* | sha256sum)"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  despues="$(cat "$ENVF" "$UD"/ci-xeon-*-personal.* | sha256sum)"
  [ "$antes" = "$despues" ]
}

@test "--activar enciende solo la instancia personal y nunca toca la municipal" {
  run "$SCRIPT" --activar
  [ "$status" -eq 0 ]
  grep -qx -- '--user enable --now ci-xeon-despachador-personal.service ci-xeon-cuota-personal.timer' "$SYSCTL_LOG"
  [ "$(grep -F 'ci-xeon-despachador.service' "$SYSCTL_LOG" | grep -cvx -- '--user show ci-xeon-despachador.service -p Environment --value' || true)" -eq 0 ]
  [ "$(cat "$UD/ci-xeon-despachador.service")" = "MUNI-SIN-TOCAR" ]
}

@test "se niega si los slots se solapan con los municipales" {
  export FAKE_ENV_MUNI="CI_SLOTS=7"
  run "$SCRIPT"
  [ "$status" -eq 1 ]
  [[ "$output" == *"se solapan"* ]]
  [ ! -e "$ENVF" ]
}

@test "si la unidad municipal no declara CI_SLOTS usa el de config.sh (7) y se niega" {
  export FAKE_ENV_MUNI=""
  run "$SCRIPT"
  [ "$status" -eq 1 ]
  [[ "$output" == *"se solapan"* ]]
}

@test "se niega si el host no acepta el slot (config.env con menos slots)" {
  printf 'CI_SLOTS=5\nCI_SLOTS_SIN_CACHE="6 7"\n' > "$CI_ETC/config.env"
  run "$SCRIPT"
  [ "$status" -eq 1 ]
  [[ "$output" == *"lanzar-vm"* ]]
}

@test "se niega si el slot personal montaria la cache municipal" {
  printf 'CI_SLOTS=7\nCI_SLOTS_SIN_CACHE=""\n' > "$CI_ETC/config.env"
  run "$SCRIPT"
  [ "$status" -eq 1 ]
  [[ "$output" == *"caché"* ]]
  [ ! -e "$UD/ci-xeon-despachador-personal.service" ]
}

@test "se niega si la instancia municipal todavia tiene el slot personal" {
  echo "rrhh-graneros 1 2 xeon-ci-6-1 3" > "$XDG_STATE_HOME/ci-xeon/slot-6"
  run "$SCRIPT"
  [ "$status" -eq 1 ]
  [[ "$output" == *"slot-6"* ]]
}

@test "se niega a instalar desde una ruta efimera" {
  export CUOTA_RUTAS_EFIMERAS="$(dirname "$REPO")"
  run "$SCRIPT"
  [ "$status" -eq 1 ]
  [[ "$output" == *"ruta efímera"* ]]
  [ ! -s "$SYSCTL_LOG" ]
}

@test "se niega a usar la cuenta municipal como dueno personal" {
  export PERSONAL_DUENO=muni-graneros
  run "$SCRIPT" --seco
  [ "$status" -eq 2 ]
  [[ "$output" == *"no se mezcla"* ]]
}

@test "rechaza nombres de repo con caracteres de shell" {
  export PERSONAL_REPOS='repo-a;touch /tmp/x'
  run "$SCRIPT" --seco
  [ "$status" -eq 2 ]
}

@test "se niega si gh no tiene la cuenta personal" {
  export GH_SIN_CUENTA=1
  run "$SCRIPT"
  [ "$status" -eq 1 ]
  [ ! -s "$SYSCTL_LOG" ]
}
```

**Verificación:**
- `bash $S/verificar.sh cuota-hefesto 4 --rojo 'bats tests/test-instalar-personal.bats'`: falla (el script no existe).
- `bash $S/verificar.sh cuota-hefesto 4 'bats tests/test-instalar-personal.bats && shellcheck -x instalar-personal.sh'`: salida esperada `13 tests, 0 failures` y shellcheck con rc=0.

**Criterios de aceptación:**
- El script nunca llama a `systemctl` sobre la unidad municipal salvo con `show`.
- `--seco` no tiene efectos.
- Sin flags no activa nada.
- Dos corridas dejan los mismos archivos (sha256 igual).
- Commit: `feat(ci): instalador de la instancia personal del CI del Xeon con simulacro y runbook`.

## Verificación final

Registrar una por vez con `bash $S/verificar.sh cuota-hefesto final '<comando>'`:

1. `bats tests/*.bats`: 0 failures. Total = línea base + 8 + 6 + (los tres copiados) + 7 + 13.
2. `shellcheck -x despachador.sh config.sh cuota-github.sh instalar-personal.sh instalar-host.sh host/qemu-vm`: ningún aviso nuevo respecto de `/tmp/cuota-hefesto-base-sc.txt`. Lo ideal es rc=0.
3. `red-team-fuzzer .`: salida 0. Si sale 1, corregir el hallazgo.
4. `universal-pattern-detector --with-semgrep .`: salida 0.

Tamaño: unos 22 KB de diff nuevo, más unos 30 KB de copia literal de la Tarea 3a. Esa copia se revisa de forma mecánica con el `diff` de fidelidad, no línea por línea.

## Fuera de alcance

- Activar algo en el host: `systemctl --user enable/start`, `sudo instalar-host.sh` o `gh variable set/delete` sobre cualquier repo. Lo hace el arquitecto después de la revisión, siguiendo `docs/cuenta-personal.md`.
- El checkout vivo `~/Dev/scripts/ci-xeon` y sus cambios sin commitear; las unidades en marcha `ci-xeon-despachador.service`, `ci-xeon-cuota.service` y `ci-xeon-cuota.timer`, y sus drop-ins.
- `RUNNER_CI` de los repos municipales y de cualquier repo; los workflows de los repos Hefesto (otro plan, un PR por repo).
- `instalar-despachador.sh`; `instalar-cuota.sh` (no se importa); y los otros commits de `feature/claude-ci-cuota-github` (solo se traen los 4 archivos indicados).
- `host/lanzar-vm` (su comprobación no atómica queda cubierta por los rangos disjuntos); `recoger-locks.sh`, `actualizar-cache.sh` y `guest/*` (no se arma una caché personal).
- Soporte multi-dueño en `notificador-telegram.sh`, `estado.sh` y `bot-telegram.py`.
- Tren de merge/release para la cuenta personal; push, PR y merge.

PLAN_LISTO
