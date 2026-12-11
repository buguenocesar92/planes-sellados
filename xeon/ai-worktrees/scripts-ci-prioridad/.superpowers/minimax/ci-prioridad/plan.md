# Plan: prioridad del CI del Xeon en caliente (ci-prioridad)

Repo: `buguenocesar92/ci-xeon` (worktree `~/ai-worktrees/scripts-ci-prioridad`, rama
`feat/ci-prioridad-en-caliente` desde `origin/main` 97c4446). OJO: el código del despachador NO está
en el repo `scripts`; `~/Dev/scripts/ci-xeon` y `~/Dev/scripts/ci-xeon-personal` son clones aparte
de `buguenocesar92/ci-xeon` (sin versionar en `scripts`). Todas las rutas de abajo son relativas a la
raíz del worktree. Constructor recomendado: **sonnet** (bash con estado global y bats; nada de VMs).

Objetivo (César, 28-nov): (a) el orden de prioridad por repo/grupo (seguridad-graneros → resto de
Graneros → Hefesto/personal) se lee EN CALIENTE de un archivo validado, releído en cada vuelta, sin
reiniciar ni tocar VMs vivas; si falta o es inválido se usa el orden actual y se registra; (b) la
instancia personal toma prestado un slot municipal SOLO si la municipal no tiene jobs esperando slot;
(c) sin el archivo, nada cambia.

## Diagnóstico

- `config.sh:97-101`: `CI_REPOS` ES la prioridad y se lee con `source` una vez al arrancar
  (`despachador.sh:65`); cambiar el orden exige `systemctl --user restart`, que es lo que se hizo a
  mano el 28-nov (drop-in `ci-xeon-despachador.service.d/zz-prioridad-slots.conf`).
- `despachador.sh:619-627` `orden_servicio`: rota `REPOS_OK` por `ROTACION_OFFSET`; no hay noción de
  niveles.
- `despachador.sh:1034` arma `ORDEN`; `despachador.sh:1051-1072` reparte en RONDAS de un slot por repo
  para TODOS los repos a la vez (round-robin plano). Ese bucle vive en el cuerpo principal (después
  del guard `despachador.sh:1000`, `return 0` al hacer `source`), así que hoy no se puede probar
  aislado: se extrae a una función.
- `despachador.sh:1057-1058` escribe `«REPO: N job(s) esperan slot»`, la línea que parsea
  `~/bin/xeon-ci.py` (`RE_COLA`, línea 24): hay que conservarla tal cual.
- `despachador.sh:209-238` `prestamo_disponible`: la personal presta un slot municipal (lista
  `CI_SLOTS_PRESTABLES` de `/etc/ci-xeon/config.env`, hoy `"1 2 3"`) si la unidad municipal está
  activa, el slot no está reservado ni vivo y lleva `CI_PRESTAMO_OCIOSO` (900 s) libre
  (`prestamo_observar`, `despachador.sh:243-256`). Es una HEURÍSTICA: no mira la cola municipal. La
  municipal nunca publica su demanda; el estado compartido existente es `CI_ESTADO_MUNI`
  (`config.sh:273`, `~/.local/state/ci-xeon`), que la personal ya lee.
- `despachador.sh:1044-1049`: `DEMANDA[i]` = jobs en cola − runners esperando; tras el reparto, lo
  que quede en `DEMANDA` son jobs sin slot. Esa suma es la señal que falta.
- Tests: `tests/test-reparto-slots.bats` (gh/systemctl/sudo falsos en `$BATS_TEST_TMPDIR/bin`,
  `correr` lanza el despachador con `CI_SECO`/`CI_UNA_VEZ`), `tests/test-prestamo-despachador.bats`
  (hace `source` y prueba `slot_libre` con `FAKE_ACTIVOS`). Ningún test lanza VMs reales.
- Hermeticidad: el default nuevo `~/.config/ci-xeon/prioridad.conf` usa el `$HOME` real; los tests
  que corren el bucle principal (`test-reparto-slots`, `test-dueno-despachador`,
  `test-entidad-despachador`) deben exportar `CI_PRIORIDAD_CONF` a su tmpdir, o el día que César cree
  el archivo real esos tests cambiarían de resultado.
- Línea base (28-nov, `bats tests/*.bats` en el worktree): `1..287`, 287 ok, 0 not ok, 1 skip.

## Patrones de diseño (Refactoring Guru)

**No.** Son tres funciones bash pequeñas (cargar/consultar nivel, repartir, señal de demanda) sobre
arrays globales ya existentes; ningún patrón tiene ≥3 casos que lo justifiquen. Solo se aplica
*Extract Function* al bucle de reparto para poder probarlo.

## Formato del archivo (contrato)

`CI_PRIORIDAD_CONF` (default `${XDG_CONFIG_HOME:-$HOME/.config}/ci-xeon/prioridad.conf`, definido en
`config.sh`). Ejemplo:

```
# nivel 0: manda
seguridad-graneros
# nivel 1
*-graneros venta-puestos ferias-api-graneros
```

- Cada línea útil = un nivel (orden de aparición = prioridad). Palabras separadas por espacios.
- Línea vacía o cuyo primer carácter no blanco es `#` = comentario. `#` en mitad de línea = inválido.
- Cada palabra debe casar `^[A-Za-z0-9._*-]{1,100}$`; sólo `*` es comodín (`[[ $r == $p ]]`).
- Máximo 50 niveles y 64 KiB; si no es archivo regular legible, inválido.
- Un repo va al PRIMER nivel que case; si no casa con ninguno, va al nivel `N` (después de todos).
- Sin archivo o inválido: sin niveles (todos nivel 0 = comportamiento actual). Nunca se usa «el
  último válido».
- Logs (stderr, sólo cuando cambia el estado o el contenido):
  - `prioridad: sin archivo <ruta>; se usa el orden de CI_REPOS`
  - `prioridad: <N> nivel(es) desde <ruta>`
  - `AVISO prioridad: <ruta> inválido (<motivo>); se usa el orden de CI_REPOS`, con motivo
    `línea <n>: carácter no permitido; sólo nombres de repo y «*»` | `más de 50 niveles` |
    `más de 64 KiB` | `no es un archivo legible`. El motivo NUNCA copia la palabra inválida.
- Semántica del reparto: niveles ESTRICTOS. Un nivel se sirve entero (rondas de un slot por repo,
  como hoy) antes de pasar al siguiente. Dentro de un nivel se conserva el orden rotado de
  `orden_servicio`.

## Tarea 1 — Cargar y consultar la prioridad (`prioridad_cargar`, `prioridad_nivel`, `prioridad_ordenar`)

Archivos: `config.sh` (añadir al final), `despachador.sh` (bloque nuevo justo ANTES del comentario
`# Run que este slot espera servir:`, hoy línea 629), `tests/test-prioridad-conf.bats` (nuevo).

Contratos:
- `config.sh`, al final, con comentario explicativo:
  `CI_PRIORIDAD_CONF="${CI_PRIORIDAD_CONF:-${XDG_CONFIG_HOME:-$HOME/.config}/ci-xeon/prioridad.conf}"`.
  Actualizar también el comentario `config.sh:97-100` («OJO: … NO surte efecto hasta reiniciar»)
  para decir que el orden en caliente va en `CI_PRIORIDAD_CONF` y que `CI_REPOS` sigue siendo la
  pertenencia y el orden por defecto.
- Globales: `declare -a PRIORIDAD_NIVELES=()` (cada elemento = las palabras de un nivel unidas por
  un espacio) y `PRIORIDAD_FIRMA=""` (estado+`cksum` del contenido; para loguear sólo al cambiar).
- `prioridad_cargar`: sin argumentos; SIEMPRE retorna 0; lee `$CI_PRIORIDAD_CONF` con
  `while IFS= read -r linea || [[ -n "$linea" ]]` y `read -r -a toks <<<"$linea"` (nunca `eval`,
  nunca expansión de comodines al leer). Debe correr en la shell principal (no en `$(...)`), porque
  deja globales. `cksum` se invoca como `$( { cksum < "$f"; } 2>/dev/null || true)` (con un directorio
  la redirección falla y bats corre con `set -e`).
- `prioridad_nivel <repo>`: imprime el índice del primer nivel que casa, o `${#PRIORIDAD_NIVELES[@]}`.
  En el `[[ "$r" == $p ]]` añadir `# shellcheck disable=SC2053` con la razón.
- `prioridad_ordenar <repo>...`: imprime los repos, uno por línea, ordenados ESTABLE por nivel.

Test (escribir primero, completo):

```bash
#!/usr/bin/env bats
# Prioridad de repos EN CALIENTE: el archivo CI_PRIORIDAD_CONF (por defecto
# ~/.config/ci-xeon/prioridad.conf) se relee en cada vuelta del despachador.
# Cada línea útil es un NIVEL (el primero manda) con uno o más nombres de repo o
# patrones con «*». Un repo que no casa con ningún nivel va después de todos.
# Sin archivo, o con un archivo inválido, todos los repos quedan en el nivel 0:
# el orden es el de CI_REPOS de siempre, y se deja constancia en el log.
#   bats tests/test-prioridad-conf.bats
bats_require_minimum_version 1.5.0

setup() {
  T="$BATS_TEST_TMPDIR"
  export XDG_STATE_HOME="$T/state" CI_ESTADO="$T/estado" CI_ETC="$T/etc"
  export CI_PRIORIDAD_CONF="$T/prioridad.conf"
  mkdir -p "$XDG_STATE_HOME" "$CI_ESTADO" "$CI_ETC"
  DESPACHADOR="$(cd "$BATS_TEST_DIRNAME/.." && pwd)/despachador.sh"
  # shellcheck source=../despachador.sh
  source "$DESPACHADOR"
}

niveles() { local r; for r in "$@"; do printf '%s=%s ' "$r" "$(prioridad_nivel "$r")"; done; }

conf() { printf '%s\n' "$@" > "$CI_PRIORIDAD_CONF"; }

@test "sin archivo: todos en el nivel 0, el orden no cambia y se registra una vez" {
  prioridad_cargar 2> "$T/err"
  prioridad_cargar 2>> "$T/err"
  [ "$(niveles seguridad-graneros rrhh-graneros hefesto-scaffold)" = "seguridad-graneros=0 rrhh-graneros=0 hefesto-scaffold=0 " ]
  run prioridad_ordenar rrhh-graneros hefesto-scaffold seguridad-graneros
  [ "$output" = "$(printf 'rrhh-graneros\nhefesto-scaffold\nseguridad-graneros')" ]
  [ "$(grep -c 'prioridad: sin archivo' "$T/err")" -eq 1 ]
}

@test "archivo válido: niveles por línea, patrones con * y no listados al final" {
  conf '# seguridad primero' 'seguridad-graneros' '' '  *-graneros   venta-puestos  ' '# fin'
  prioridad_cargar 2> "$T/err"
  [ "$(niveles seguridad-graneros rrhh-graneros venta-puestos hefesto-scaffold)" = "seguridad-graneros=0 rrhh-graneros=1 venta-puestos=1 hefesto-scaffold=2 " ]
  run prioridad_ordenar hefesto-scaffold rrhh-graneros seguridad-graneros venta-puestos ai-quota-monitor
  [ "$output" = "$(printf 'seguridad-graneros\nrrhh-graneros\nventa-puestos\nhefesto-scaffold\nai-quota-monitor')" ]
  grep -q 'prioridad: 2 nivel(es) desde' "$T/err"
}

@test "el primer nivel que casa manda aunque otro posterior también case" {
  conf '*-graneros' 'seguridad-graneros'
  prioridad_cargar 2>/dev/null
  [ "$(prioridad_nivel seguridad-graneros)" = 0 ]
}

@test "archivo inválido: se usa el orden de siempre, se avisa y no se ejecuta nada" {
  local mala
  for mala in 'seguridad-graneros; rm -rf /' "\$(touch $T/pwned)" 'a/b' 'r?po' '[ab]' 'repo # comentario' '`id`'; do
    conf 'seguridad-graneros' "$mala"
    prioridad_cargar 2> "$T/err"
    [ "$(niveles seguridad-graneros rrhh-graneros)" = "seguridad-graneros=0 rrhh-graneros=0 " ]
    grep -q 'AVISO prioridad: .* inválido (línea 2' "$T/err"
  done
  [ ! -e "$T/pwned" ]
}

@test "inválido después de válido: vuelve al orden de siempre, no al último válido" {
  conf 'seguridad-graneros'
  prioridad_cargar 2>/dev/null
  [ "$(prioridad_nivel rrhh-graneros)" = 1 ]
  conf 'seguridad-graneros' 'mal;formado'
  prioridad_cargar 2>/dev/null
  [ "$(niveles seguridad-graneros rrhh-graneros)" = "seguridad-graneros=0 rrhh-graneros=0 " ]
}

@test "en caliente: cada carga relee el archivo (cambio y borrado)" {
  conf 'seguridad-graneros'
  prioridad_cargar 2>/dev/null
  [ "$(niveles seguridad-graneros rrhh-graneros)" = "seguridad-graneros=0 rrhh-graneros=1 " ]
  conf 'rrhh-graneros'
  prioridad_cargar 2>/dev/null
  [ "$(niveles seguridad-graneros rrhh-graneros)" = "seguridad-graneros=1 rrhh-graneros=0 " ]
  rm -f "$CI_PRIORIDAD_CONF"
  prioridad_cargar 2>/dev/null
  [ "$(niveles seguridad-graneros rrhh-graneros)" = "seguridad-graneros=0 rrhh-graneros=0 " ]
}

@test "el log solo se escribe cuando el archivo cambia" {
  conf 'seguridad-graneros'
  prioridad_cargar 2> "$T/err"
  prioridad_cargar 2>> "$T/err"
  prioridad_cargar 2>> "$T/err"
  [ "$(grep -c 'prioridad:' "$T/err")" -eq 1 ]
  conf 'seguridad-graneros' 'rrhh-graneros'
  prioridad_cargar 2>> "$T/err"
  [ "$(grep -c 'prioridad:' "$T/err")" -eq 2 ]
}

@test "límites: más de 50 niveles o un directorio en vez de archivo son inválidos" {
  local i
  : > "$CI_PRIORIDAD_CONF"
  for i in $(seq 1 51); do printf 'repo-%s\n' "$i" >> "$CI_PRIORIDAD_CONF"; done
  prioridad_cargar 2> "$T/err"
  [ "$(prioridad_nivel repo-1)" = 0 ]; [ "$(prioridad_nivel repo-51)" = 0 ]
  grep -q 'AVISO prioridad:' "$T/err"
  rm -f "$CI_PRIORIDAD_CONF"; mkdir "$CI_PRIORIDAD_CONF"
  prioridad_cargar 2> "$T/err"
  [ "$(prioridad_nivel repo-1)" = 0 ]
  grep -q 'AVISO prioridad:' "$T/err"
}

@test "un archivo solo con comentarios equivale a sin prioridad" {
  conf '# nada todavía' '   '
  prioridad_cargar 2>/dev/null
  [ "$(niveles seguridad-graneros rrhh-graneros)" = "seguridad-graneros=0 rrhh-graneros=0 " ]
}
```

Rojo (antes del código): `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-prioridad 1 --rojo 'bats tests/test-prioridad-conf.bats'` → falla
(hoy: 9 `not ok`, `prioridad_cargar: command not found`).

Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-prioridad 1 'bats tests/test-prioridad-conf.bats && shellcheck -x despachador.sh config.sh'`
→ `1..9`, 9 `ok`, shellcheck sin salida, exit 0.

Criterios: los 9 tests en verde; shellcheck limpio; sin cambios en el bucle principal todavía.
Commit: `git commit --only -m "feat(ci): prioridad de repos desde un archivo validado" -- config.sh despachador.sh tests/test-prioridad-conf.bats`

## Tarea 2 — Reparto por niveles en cada vuelta (`repartir_vuelta`)

Archivos: `despachador.sh`, `tests/test-reparto-slots.bats`, `tests/test-dueno-despachador.bats`,
`tests/test-entidad-despachador.bats`.

Contratos:
- `repartir_vuelta`: sin argumentos; usa los arrays globales `ORDEN`, `DEMANDA`, `NIVEL` (mismo
  índice) y deja en la global `slots_servidos` cuántas VMs pidió. Definirla ANTES del guard
  `if [[ "${BASH_SOURCE[0]}" != "$0" ]]; then return 0; fi` (p. ej. justo antes del comentario
  `# Baja de un runner.`). Recorre los niveles distintos de `NIVEL` en orden numérico ascendente
  (`sort -n -u`); para cada nivel repite rondas `while :; do hubo=0; for i in "${!ORDEN[@]}"; …`
  saltando los `i` de otro nivel, con EXACTAMENTE el mismo cuerpo que hoy (`slot_libre`, la línea
  `«${ORDEN[i]}: ${DEMANDA[i]} job(s) esperan slot»`, el freno de memoria con su mensaje,
  `lanzar`, `DEMANDA[i]--`, `slots_servidos++`, `hubo=1`) hasta que una ronda no sirva nada. Con
  todos en el nivel 0 el resultado es idéntico al bucle actual.
- Bucle principal: justo antes de `mapfile -t ORDEN < <(orden_servicio "${REPOS_OK[@]}")` llamar
  `prioridad_cargar` (en su propia línea, sin argumentos: el test P5 lo busca así); después
  `mapfile -t ORDEN < <(prioridad_ordenar "${ORDEN[@]}")` y
  `declare -a NIVEL=(); for r in "${ORDEN[@]}"; do NIVEL+=("$(prioridad_nivel "$r")"); done`.
  El bloque `slots_servidos=0 … while :; do … done` (hoy `despachador.sh:1051-1072`) se reemplaza
  por `repartir_vuelta`. La rotación (`ROTACION_OFFSET`, `despachador.sh:1073-1078`) no cambia.
- En el `setup()` de los tres archivos de test, justo debajo de su `export XDG_STATE_HOME=…`, añadir
  `export CI_PRIORIDAD_CONF="$BATS_TEST_TMPDIR/prioridad.conf"` (con el comentario
  `# Prioridad en caliente: hermetico (nunca el ~/.config/ci-xeon/prioridad.conf real).` en
  test-reparto-slots). No tocar ningún otro test existente.

Test (añadir al FINAL de `tests/test-reparto-slots.bats`, completo):

```bash
# --- P: prioridad en caliente (CI_PRIORIDAD_CONF) ----------------------------
# El orden de prioridad se lee de un archivo en cada vuelta. Un nivel superior se
# sirve ENTERO (todos los slots que necesite) antes de pasar al siguiente; dentro
# de un nivel, el reparto de siempre (rondas de un slot por repo).
repos_de_slots() { slots_de "$LOG" | awk '{print $2}' | tr '\n' ' '; }

@test "P1: el nivel superior se lleva todos los slots que necesita" {
  printf '%s\n' 'seguridad-graneros' '*-graneros venta-puestos' > "$CI_PRIORIDAD_CONF"
  spec_repo rrhh-graneros "101 push feature/x develop 3"
  spec_repo venta-puestos "102 push feature/x develop 3"
  spec_repo seguridad-graneros "103 push feature/x develop 3"
  correr "rrhh-graneros venta-puestos seguridad-graneros" 3 30 1
  [ "$(repos_de_slots)" = "seguridad-graneros seguridad-graneros seguridad-graneros " ]
  # Los de abajo siguen dejando la linea que lee xeon-ci.py cola.
  grep -q 'rrhh-graneros: 3 job(s) esperan slot' "$LOG"
  grep -q 'venta-puestos: 3 job(s) esperan slot' "$LOG"
}

@test "P2: cubierto el nivel superior, el siguiente reparte en rondas y el no listado espera" {
  printf '%s\n' 'seguridad-graneros' '*-graneros venta-puestos' > "$CI_PRIORIDAD_CONF"
  spec_repo hefesto-x "100 push feature/x develop 3"
  spec_repo rrhh-graneros "101 push feature/x develop 3"
  spec_repo venta-puestos "102 push feature/x develop 3"
  spec_repo seguridad-graneros "103 push feature/x develop 1"
  correr "hefesto-x rrhh-graneros venta-puestos seguridad-graneros" 4 30 1
  [ "$(repos_de_slots)" = "seguridad-graneros rrhh-graneros venta-puestos rrhh-graneros " ]
  [ "$(slots_de "$LOG" | awk '{print $1}' | tr '\n' ' ')" = "1 2 3 4 " ]
  grep -q 'hefesto-x: 3 job(s) esperan slot' "$LOG"
}

@test "P3: sin archivo de prioridad el reparto es el de siempre (orden de CI_REPOS)" {
  spec_repo rrhh-graneros "101 push feature/x develop 3"
  spec_repo venta-puestos "102 push feature/x develop 3"
  spec_repo seguridad-graneros "103 push feature/x develop 3"
  correr "rrhh-graneros venta-puestos seguridad-graneros" 3 30 1
  [ "$(repos_de_slots)" = "rrhh-graneros venta-puestos seguridad-graneros " ]
  grep -q 'prioridad: sin archivo' "$LOG"
}

@test "P4: archivo inválido: reparto de siempre y aviso en el log" {
  printf '%s\n' 'seguridad-graneros' 'rrhh;$(id)' > "$CI_PRIORIDAD_CONF"
  spec_repo rrhh-graneros "101 push feature/x develop 3"
  spec_repo venta-puestos "102 push feature/x develop 3"
  spec_repo seguridad-graneros "103 push feature/x develop 3"
  correr "rrhh-graneros venta-puestos seguridad-graneros" 3 30 1
  [ "$(repos_de_slots)" = "rrhh-graneros venta-puestos seguridad-graneros " ]
  grep -q 'AVISO prioridad: .* inválido' "$LOG"
}

@test "P5: la prioridad se relee DENTRO del bucle de vueltas (en caliente)" {
  run awk '/^while true; do$/ {dentro = 1} dentro && /^[[:space:]]+prioridad_cargar[[:space:]]*$/ {print "si"; exit}' "$DESPACHADOR"
  [ "$output" = si ]
}

```

Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-prioridad 2 --rojo "bats -f '^P[1-5]:' tests/test-reparto-slots.bats"` → falla (P1-P5 `not ok`).

Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-prioridad 2 'bats tests/test-reparto-slots.bats tests/test-dueno-despachador.bats tests/test-entidad-despachador.bats tests/test-prioridad-conf.bats && shellcheck -x despachador.sh config.sh'`
→ todos `ok` (A1-A3b, B1-B3, Q1 siguen verdes: el reparto sin archivo no cambia), exit 0.

Criterios: P1-P5 verdes; los tests previos de reparto, dueño y entidad sin cambios de resultado.
Commit: `git commit --only -m "feat(ci): reparto de slots por niveles de prioridad releidos en cada vuelta" -- despachador.sh tests/test-reparto-slots.bats tests/test-dueno-despachador.bats tests/test-entidad-despachador.bats`

## Tarea 3 — Señal de demanda municipal y préstamo sólo sin cola

Archivos: `config.sh`, `despachador.sh`, `tests/test-prestamo-despachador.bats`,
`tests/test-reparto-slots.bats`.

Contratos:
- `config.sh` (al final, con comentario): `CI_DEMANDA_MAX_S="${CI_DEMANDA_MAX_S:-900}"`.
- `demanda_publicar <n>`: sólo si `CI_ENTIDAD` es `muni` (default) y `<n>` casa `^[0-9]+$`; escribe
  ATÓMICAMENTE (`mktemp "$ESTADO/.demanda.XXXXXX"` + `mv -f`) la línea `«<epoch> <n>»` en
  `$ESTADO/demanda`. En otro caso no escribe nada. Siempre retorna 0.
- `demanda_muni_permite`: archivo `$CI_ESTADO_MUNI/demanda`. Si NO existe → retorna 0 (municipal
  con código anterior: decide la heurística de siempre). Si existe: retorna 0 sólo si
  `CI_DEMANDA_MAX_S` es entero, la línea es `^[0-9]+ [0-9]+$` (leer con `read -r e n`, validar cada
  campo con regex ANTES de la aritmética), `ahora - epoch <= CI_DEMANDA_MAX_S` y `n == 0`; en
  cualquier otro caso retorna 1 (falla cerrada).
- `prestamo_disponible`: añadir `demanda_muni_permite || return 1` como último chequeo antes del
  `return 0` final. Los slots PROPIOS de la personal (`CI_SLOTS_SIN_CACHE`) no pasan por la señal.
- Bucle principal: justo después de `repartir_vuelta`, sumar `DEMANDA` en `restante` y llamar
  `demanda_publicar "$restante"`. Sólo se publica en vueltas completas: con pausa, sin token o sin
  cuota no se publica y la señal envejece (la personal deja de prestar a los `CI_DEMANDA_MAX_S`).

Tests (completos). Añadir al FINAL de `tests/test-prestamo-despachador.bats`:

```bash
# --- Señal de demanda de la municipal ($CI_ESTADO_MUNI/demanda) ----------------
# La municipal escribe en cada vuelta «<epoch> <jobs sin slot>». Con la señal, la
# personal sólo toma prestado un slot si la municipal NO tiene jobs esperando y la
# señal es reciente (CI_DEMANDA_MAX_S). Sin el archivo (municipal con código viejo),
# se presta como siempre. Señal vieja o con basura: no se presta (falla cerrada).
demanda_muni() { printf '%s %s\n' "$(( $(date +%s) - $1 ))" "$2" > "$CI_ESTADO_MUNI/demanda"; }

@test "D1: sin señal de demanda de la municipal se presta como siempre" {
  libre_desde 1 1000
  run slot_libre
  [ "$status" -eq 0 ]; [ "$output" = 1 ]
}

@test "D2: la municipal tiene jobs esperando slot: no presta" {
  libre_desde 1 1000; demanda_muni 10 2
  run slot_libre
  [ "$status" -eq 1 ]
}

@test "D3: la municipal sin cola y señal reciente: presta" {
  libre_desde 1 1000; demanda_muni 10 0
  run slot_libre
  [ "$status" -eq 0 ]; [ "$output" = 1 ]
}

@test "D4: señal vieja (más de CI_DEMANDA_MAX_S): no presta" {
  CI_DEMANDA_MAX_S=900
  libre_desde 1 1000; demanda_muni 2000 0
  run slot_libre
  [ "$status" -eq 1 ]
}

@test "D5: señal con basura: no presta" {
  local mala
  libre_desde 1 1000
  for mala in 'mucho' '123' "$(date +%s) -1" "$(date +%s) 1+1" ''; do
    printf '%s\n' "$mala" > "$CI_ESTADO_MUNI/demanda"
    run slot_libre
    [ "$status" -eq 1 ]
  done
}

@test "D6: un slot propio libre se usa aunque la municipal tenga cola" {
  rm -f "$FAKE_ACTIVOS/5"; libre_desde 1 1000; demanda_muni 10 3
  run slot_libre
  [ "$status" -eq 0 ]; [ "$output" = 5 ]
}

@test "D7: la municipal publica «epoch jobs-sin-slot»; la personal no publica" {
  demanda_publicar 4
  [ ! -e "$ESTADO/demanda" ]
  CI_ENTIDAD=muni
  demanda_publicar 4
  read -r e n < "$ESTADO/demanda"
  [[ "$e" =~ ^[0-9]+$ ]]; [ "$n" = 4 ]
  (( $(date +%s) - e < 5 ))
  demanda_publicar abc
  read -r e n < "$ESTADO/demanda"
  [ "$n" = 4 ]
}
```

Y al FINAL de `tests/test-reparto-slots.bats` (después de P5):

```bash
@test "P6: la vuelta municipal publica los jobs que quedaron sin slot" {
  spec_repo seguridad-graneros "103 push feature/x develop 5"
  correr "seguridad-graneros" 2 30 1 0
  read -r e n < "$XDG_STATE_HOME/ci-xeon/demanda"
  [[ "$e" =~ ^[0-9]+$ ]]
  [ "$n" = 3 ]
}
```

Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-prioridad 3 --rojo "bats -f '^D[1-7]:' tests/test-prestamo-despachador.bats && bats -f '^P6:' tests/test-reparto-slots.bats"`
→ falla (D2, D4, D5, D7 y P6 `not ok`; D1, D3 y D6 ya pasan hoy porque fijan el comportamiento
que NO debe cambiar).

Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-prioridad 3 'bats tests/test-prestamo-despachador.bats tests/test-reparto-slots.bats && shellcheck -x despachador.sh config.sh'`
→ todos `ok`, exit 0.

Criterios: D1-D7 y P6 verdes; los tests de préstamo previos sin cambios de resultado.
Commit: `git commit --only -m "feat(ci): la personal solo toma prestado un slot si la municipal no tiene cola" -- config.sh despachador.sh tests/test-prestamo-despachador.bats tests/test-reparto-slots.bats`

## Verificación final

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-prioridad final 'set -o pipefail; bats tests/*.bats | tee /dev/stderr | grep -E "^1\.\.309$" && shellcheck -x despachador.sh config.sh && red-team-fuzzer . && universal-pattern-detector --with-semgrep . && ! git diff --name-only origin/main...HEAD | grep -vxE "config\.sh|despachador\.sh|tests/test-(prioridad-conf|reparto-slots|prestamo-despachador|dueno-despachador|entidad-despachador)\.bats|\.superpowers/minimax/ci-prioridad/.*"'
```

Esperado: `1..309` (287 de la línea base + 9 + 5 + 8), 0 `not ok`, shellcheck sin salida, ambos
escáneres con salida 0, y ningún archivo fuera de la lista en el diff contra `origin/main`. Antes de
cerrar, comprobar a mano que la línea `esperan slot` sigue con el formato que lee `~/bin/xeon-ci.py`.

## Fuera de alcance

- **Despliegue al checkout vivo** (`~/Dev/scripts/ci-xeon` y `~/Dev/scripts/ci-xeon-personal`), a
  los servicios systemd y a `/etc/ci-xeon/config.env`: lo hace el arquitecto después, en caliente.
  Nada de `systemctl`, `sudo`, `lanzar-vm` ni VMs reales en este carril.
- Crear el `~/.config/ci-xeon/prioridad.conf` real.
- Desalojar o apagar VMs vivas de la personal cuando la municipal vuelve a tener cola (sin
  preempción: un préstamo ya concedido termina su job).
- Cambiar `CI_PRESTAMO_OCIOSO`, `CI_PRESTAMO_MAX`, `CI_SLOTS*`, la rotación o la prioridad del run de
  release dentro de un repo.
- `bot-telegram.py`, `estado.sh`, `~/bin/xeon-ci.py`, `instalar-*.sh`, `.githooks/` y la skill del
  arquitecto. Nada de push, PR ni CI.

PLAN_LISTO
