Zona no sensible (infra local: cola de trabajos pesados; no toca credenciales, auth ni datos). Pedido de Brain (6-dic): carga-segura saturada; los trabajos de producción de Hefesto deben pasar antes que los de muni y que los ensayos de restauración (regla de César: Hefesto antes que muni en recursos compartidos). Construye sonnet (suscripción, headless). Revisa Copilot (modelo auto) y, si no está disponible, Claude opus.

# carga-segura-prioridad: prioridad por nombre de trabajo en la fila de carga-segura

`B=bin`, `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Base: b8d216e (main de config-claude). Rama `fix/carga-segura-prioridad`, worktree `~/ai-worktrees/config-claude-carga-prioridad`.

## Datos de cliente: no

## Diagnóstico

- `bin/carga-segura` no tiene fila: cada invocación hace `until tranquilo; do sleep 60; done` (`bin/carga-segura:182-185`) y arranca la primera que ve el equipo tranquilo y cupo libre (`:178`). No hay orden ni prioridad, salvo el atajo de seguridad-graneros (`PRIORITARIO`, `:144-149` y `:177`), que salta el cupo.
- Resultado (Brain, 6-dic): el Pest del portal de Hefesto espera 45-70 min mientras pasan antes `composer-dispositivos`, `composer-control-acceso` (muni) y ensayos de restauración.
- El script se protege contra el entorno del que llama: el entorno solo puede **endurecer** los frenos (`solo_endurecer`, `:49-71`), y los valores base salen de archivos del HOME real (`HOGAR` por `getent`, `:31`; `~/.config/carga-segura.max`, `:39`). La prioridad debe seguir esa regla: la decide un archivo del HOME real; el entorno solo puede **bajar** la propia prioridad, nunca subirla.
- `bin/instalar.sh` instala `carga-segura` en `~/bin` copiando el archivo (`:15-24`) tras correr `tests/test-carga-segura-uso.sh` (`:14`). El estilo de tests de `bin/` es un script bash con `caso`/`fallos` y un centinela final (`bin/tests/test-carga-segura-uso.sh`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una regla de cesión dentro de un bucle de espera existente, con funciones puras en una biblioteca chica.

## Diseño

- **Archivo de prioridades** `~/.config/carga-segura.prioridad` (lo escriben César o Brain; no se versiona). Una regla por línea: `<nivel> <regex ERE sobre el nombre del trabajo>`. `nivel` es un dígito `1`-`9`; **menor número = más prioridad**. Gana la **primera** línea que coincide. Sin coincidencia, o sin archivo, el nivel es `5`. Se ignoran (sin error) las líneas vacías, las que empiezan con `#`, las de nivel inválido y las de regex de más de 200 caracteres. Se leen como máximo 100 líneas.
- **Entorno:** `CARGA_PRIORIDAD` solo puede **bajar** la prioridad propia (número mayor o igual al del archivo, tope 9). Un valor menor, inválido o fuera de rango se ignora con aviso al log, igual que `solo_endurecer`.
- **Fila de espera:** cada invocación que entra a esperar escribe `$HOGAR/.local/state/carga-segura/esperando/<unidad>` con el contenido `<nivel> <epoch de inicio>`. Lo borra al salir del bucle de espera y en el `trap EXIT`. `<unidad>` ya termina en `-$$` (`:119`), así que el PID del dueño es el sufijo.
- **Cesión:** en `tranquilo()`, después del atajo de `prioritario` (`:177`) y antes de la condición final (`:178`), si hay otra entrada **viva** en `esperando/` con nivel **estrictamente menor** que el propio, la invocación cede: registra en el log `espera: cede a nivel <n>` y devuelve 1. A igual nivel no cede (comportamiento de hoy). Una entrada es viva si su PID existe (`kill -0`); las muertas se borran al recorrerlas.
- **Anti-inanición:** si la invocación lleva esperando más de 5400 s (constante fija, no configurable por entorno), deja de ceder y lo anota en el log una sola vez (`deja de ceder tras 5400 s`).
- **Seguridad-graneros** (`PRIORITARIO=1`) no cambia: sigue saltando el cupo y no cede.
- **Biblioteca:** la lógica pura vive en `bin/carga-segura-prioridad.bash`, que `carga-segura` carga con `source "$(dirname "$(readlink -f "$0")")/carga-segura-prioridad.bash"`. Si el archivo no existe o falla al cargarse, `carga-segura` sigue funcionando **sin** prioridades (nivel 5, nunca cede) y lo anota en el log (`AVISO sin biblioteca de prioridad`). Nunca deja de correr un trabajo por esto.

## Tarea 1: tests en rojo (solo tests)

El constructor escribe `bin/tests/test-carga-segura-prioridad.sh`, en el estilo de `bin/tests/test-carga-segura-uso.sh` (`caso`/`fallos`, `set -u`, centinela final `TEST_CARGA_SEGURA_PRIORIDAD_OK`), y **se detiene** sin tocar `bin/carga-segura` ni crear la biblioteca. El test carga la biblioteca con `source "${CS_PRIO_LIB:-$(cd "$(dirname "$0")/.." && pwd)/carga-segura-prioridad.bash}"`; si no existe, falla con `FALLA sin biblioteca` y sale 1. Usa un directorio temporal `T="$(mktemp -d -p "${XDG_RUNTIME_DIR:-$HOME/.cache}")"` (no `/tmp`, que se queda sin inodos en el Xeon) y lo borra con `rm -rf -- "${T:?}"` al final.

Funciones que el test usa (la API que la Tarea 2 implementa):

- `cs_nivel <nombre> <archivo>`: imprime el nivel (`1`-`9`).
- `cs_nivel_efectivo <nivel_archivo> <valor_entorno>`: imprime el nivel efectivo (solo puede subir el número, tope 9; vacío, inválido o menor devuelve `<nivel_archivo>`).
- `cs_cede <dir_esperando> <mi_unidad> <mi_nivel>`: sale 0 si debe ceder (hay otra entrada viva con nivel menor), 1 si no. Borra las entradas con PID muerto. Ignora su propia entrada.

Casos (cada uno con su ID al inicio del mensaje `ok`/`FALLA`):

- **p1: nivel por regex.** Archivo con `1 ^(portal|calify|islas)` y `3 ^(composer-dispositivos|composer-control-acceso|ensayo-restauracion)`. `cs_nivel portal-61-pest` → `1`; `cs_nivel composer-control-acceso-x` → `3`; `cs_nivel otro` → `5`; `cs_nivel portal-x <archivo inexistente>` → `5`.
- **p2: primera coincidencia y líneas inválidas.** Archivo con, en orden: `# comentario`, línea vacía, `0 ^portal`, `10 ^portal`, `a ^portal`, `7 ` seguido de una regex de 201 caracteres `x`, `2 ^portal`, `1 ^portal`. `cs_nivel portal-61` → `2`.
- **p3: el entorno solo baja la prioridad.** `cs_nivel_efectivo 3 ""` → `3`; `cs_nivel_efectivo 3 7` → `7`; `cs_nivel_efectivo 3 1` → `3`; `cs_nivel_efectivo 3 12` → `9`; `cs_nivel_efectivo 3 abc` → `3`.
- **p4: cede ante un nivel menor vivo.** En `$T/esp`, una entrada `cz-portal-$$` (PID vivo: el del test) con `1 <epoch>`. `cs_cede "$T/esp" cz-yo-999999 3` sale 0. `cs_cede "$T/esp" cz-yo-999999 1` sale 1 (a igual nivel no cede). `cs_cede "$T/esp" cz-portal-$$ 3` sale 1 (ignora la propia).
- **p5: entradas muertas se borran y no hacen ceder.** PID muerto: `sleep 0 & m=$!; wait $m`. Entrada `cz-viejo-$m` con `1 <epoch>`. `cs_cede "$T/esp2" cz-yo-999999 5` sale 1 y el archivo `cz-viejo-$m` ya no existe.
- **p6: contenido basura no rompe.** Entrada `cz-raro-$$` con contenido `zz`; `cs_cede "$T/esp3" cz-yo-999999 5` sale 1, sin error en stderr.
- **p7: integración estática con `carga-segura`.** `grep -q 'carga-segura-prioridad.bash' bin/carga-segura`, `grep -q 'cs_cede' bin/carga-segura`, `grep -q 'esperando' bin/carga-segura`, `grep -q 5400 bin/carga-segura`, y `bash -n bin/carga-segura`.
- **p8: sin biblioteca, carga-segura no se rompe en el uso inválido.** Copia `bin/carga-segura` sola a `$T/solo/carga-segura` (sin la biblioteca al lado) y corre `CARGA_BIN=$T/solo/carga-segura bash bin/tests/test-carga-segura-uso.sh`; debe imprimir `TEST_CARGA_SEGURA_USO_OK`.
- **p9: el instalador instala la biblioteca antes que el script.** En `bin/instalar.sh`, la línea `instalar carga-segura-prioridad.bash "$DESTINO_CARGA"` existe y aparece **antes** que `instalar carga-segura "$DESTINO_CARGA"` (comparar números de línea con `grep -n`). Y `bin/instalar.sh` corre `bin/tests/test-carga-segura-prioridad.sh` antes de instalar.

**Verificación de la Tarea 1** (la registra el coordinador, después del commit de los tests):

- Rojo con su síntoma: `bash $S/verificar.sh carga-segura-prioridad 1 --rojo 'out="$(bash bin/tests/test-carga-segura-prioridad.sh 2>&1)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -q "sin biblioteca"; }'`

## Tarea 2: biblioteca, cesión en la fila e instalador

Únicos archivos que cambian: `bin/carga-segura-prioridad.bash` (nuevo), `bin/carga-segura`, `bin/instalar.sh`.

- **`bin/carga-segura-prioridad.bash`:** implementa `cs_nivel`, `cs_nivel_efectivo` y `cs_cede` como se describen arriba. Solo funciones; nada se ejecuta al cargarla. Sin `set -e`. Usa `[[ =~ ]]` para las regex (nunca `eval`). Toda variable es `local`. Lee el archivo con `head -n 100`.
- **`bin/carga-segura`:**
  - Después de `solo_memoria` (`:108`): carga la biblioteca (si falla, `aviso "AVISO sin biblioteca de prioridad"` y define `cs_nivel() { echo 5; }`, `cs_nivel_efectivo() { echo "$1"; }` y `cs_cede() { return 1; }`). Calcula `NIVEL=$(cs_nivel_efectivo "$(cs_nivel "$nombre" "$HOGAR/.config/carga-segura.prioridad")" "${CARGA_PRIORIDAD-}")`; si `CARGA_PRIORIDAD` estaba puesta y fue ignorada (efectivo distinto del valor pedido), `aviso "AVISO aflojar: CARGA_PRIORIDAD=$(sanear "$CARGA_PRIORIDAD") ignorado (se usa $NIVEL)"`. `ESPERANDO="$HOGAR/.local/state/carga-segura/esperando"; mkdir -p "$ESPERANDO"`.
  - Antes del `until tranquilo` (`:182`): `inicio_espera=$(date +%s)`, `printf '%s %s\n' "$NIVEL" "$inicio_espera" > "$ESPERANDO/$unidad"` y un `trap 'rm -f "$ESPERANDO/$unidad"' EXIT` provisional. Después del bucle: `rm -f "$ESPERANDO/$unidad"`. El `trap … EXIT` de `:189` pasa a borrar ambos archivos: `trap 'rm -f "$ACTIVOS/$unidad" "$ESPERANDO/$unidad"' EXIT`.
  - En `tranquilo()`, entre `:177` y `:178`: si `(( $(date +%s) - inicio_espera < 5400 ))` y `cs_cede "$ESPERANDO" "$unidad" "$NIVEL"`, registra `echo "$(date '+%F %T') $nombre espera: cede a un trabajo de mayor prioridad (nivel propio $NIVEL)" >> "$LOG"` y `return 1`. Si pasó el tope, la primera vez registra `deja de ceder tras 5400 s` (con una bandera local al script) y sigue a la condición de `:178`.
  - El encabezado (`:1-13`) agrega una línea: «Prioridad por nombre: `~/.config/carga-segura.prioridad` (`<nivel 1-9> <regex>`; menor = antes). El entorno solo puede bajarla (`CARGA_PRIORIDAD`). Un trabajo cede a otro que espera con nivel menor; tras 5400 s deja de ceder».
  - Nada más cambia: cupo, frenos, vigía, seguridad-graneros y la validación de uso quedan igual.
- **`bin/instalar.sh`:** agrega `bash "$ORIGEN/tests/test-carga-segura-prioridad.sh"` junto a la línea 14, y `instalar carga-segura-prioridad.bash "$DESTINO_CARGA"` **antes** de `instalar carga-segura "$DESTINO_CARGA"`. La función `instalar` sirve tal cual (el `chmod 0755` no estorba a un archivo que se carga con `source`).

**Verificación de la Tarea 2** (la registra el coordinador):

- `bash $S/verificar.sh carga-segura-prioridad 2 'out="$(bash bin/tests/test-carga-segura-prioridad.sh 2>&1)"; rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && printf "%s\n" "$out" | grep -qx TEST_CARGA_SEGURA_PRIORIDAD_OK && [ "$(printf "%s\n" "$out" | grep -c "^ok")" -ge 9 ]'`
- `bash $S/verificar.sh carga-segura-prioridad 2 'CARGA_BIN=bin/carga-segura bash bin/tests/test-carga-segura-uso.sh'`
- `bash $S/verificar.sh carga-segura-prioridad 2 'shellcheck -x bin/carga-segura bin/carga-segura-prioridad.bash bin/instalar.sh bin/tests/test-carga-segura-prioridad.sh'`
- `bash $S/verificar.sh carga-segura-prioridad 2 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`

## Verificación final

- `bash $S/verificar.sh carga-segura-prioridad final 'for t in bin/tests/test-*.sh; do bash "$t" || exit 1; done'`
- `bash $S/verificar.sh carga-segura-prioridad final 'red-team-fuzzer .'`
- `bash $S/verificar.sh carga-segura-prioridad final 'universal-pattern-detector --with-semgrep .'`

El coordinador registra todas las verificaciones y hace los commits con `git -c core.fsmonitor=false commit --only -- <rutas>`. El constructor no corre `verificar.sh` ni `carga-segura` de verdad (la fila real está saturada; los tests no la usan), no commitea y no toca nada fuera del worktree.

## Fuera de alcance

- Crear `~/.config/carga-segura.prioridad` con las reglas reales y la instalación en `~/bin`: los hace Brain con el rango aprobado. Reglas sugeridas para Brain: `1 ^(portal|calify|islas|hefesto)`, `3 ^(composer-dispositivos|composer-control-acceso|ensayo-restauracion|restauracion)`.
- Cambiar el cupo, los frenos, el vigía o el atajo de seguridad-graneros.
- Una fila FIFO real (orden por llegada dentro de un mismo nivel).
- Mover `/tmp` de constructores y worktrees (slug aparte, pedido de Brain).

PLAN_LISTO
