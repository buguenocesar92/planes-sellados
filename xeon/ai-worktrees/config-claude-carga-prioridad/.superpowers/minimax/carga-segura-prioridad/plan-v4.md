Zona no sensible (infra local: cola de trabajos pesados; no toca credenciales, auth ni datos). Pedido de Brain (6-dic): carga-segura saturada; los trabajos de producción de Hefesto deben pasar antes que los de muni y que los ensayos de restauración (regla de César: Hefesto antes que muni en recursos compartidos). Construye MiniMax con `bash $S/minimax-construye.sh carga-segura-prioridad` **después** de que esté instalado `minimax-entorno-minimo-r3` (hoy el lanzador de MiniMax muere con `Can't make symlink` dentro del entorno mínimo; ese slug lo arregla). Si al construir sigue roto, construye sonnet por suscripción, headless (roles del 6-dic de César, memoria `feedback-gasto-minimo-claude-20261204`: MiniMax construye lo no sensible; con MiniMax caído, sonnet). Revisión: `COPILOT_ARQUITECTO_MODEL=auto ARQUITECTO_CADENA=copilot,claude CLAUDE_REVISOR_MODEL=opus` (mismos roles del 6-dic: revisan Copilot y Claude opus; Codex sin cuota hasta el 10-dic).

# carga-segura-prioridad: prioridad por nombre de trabajo en la fila de carga-segura (v4)

`S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Base: b8d216e (main de config-claude). Rama `fix/carga-segura-prioridad`, worktree `~/ai-worktrees/config-claude-carga-prioridad`.

## Datos de cliente: no

## Diagnóstico

- `bin/carga-segura` no tiene fila: cada invocación hace `until tranquilo; do sleep 60; done` (`bin/carga-segura:182-185`) y arranca la primera que ve el equipo tranquilo y cupo libre (`:178`). No hay orden ni prioridad, salvo el atajo de seguridad-graneros (`prioritario`, `:144-149` y `:177`), que salta el cupo.
- Resultado (Brain, 6-dic): el Pest del portal de Hefesto espera 45-70 min mientras pasan antes `composer-dispositivos`, `composer-control-acceso` (muni) y ensayos de restauración.
- El script se protege contra el entorno del que llama: el entorno solo puede **endurecer** los frenos (`solo_endurecer`, `:49-71`; llamadas en `:96-108`), y los valores base salen de archivos del HOME real (`HOGAR` por `getent`, `:31`). La prioridad sigue esa regla: la decide un archivo del HOME real; el entorno solo puede **bajar** la propia prioridad.
- `entero` (`:47`) ya normaliza ceros a la izquierda.
- Las trampas `INT`/`TERM` (`:190-191`) se instalan después del bucle de espera.
- `bin/instalar.sh` instala `carga-segura` en `~/bin` (`:15-24`) tras correr `tests/test-carga-segura-uso.sh` (`:14`), con `ORIGEN` calculado desde el script (`:8`), sin depender del directorio actual.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una regla de cesión dentro de un bucle de espera existente, con funciones puras en una biblioteca chica.

## Diseño

- **Archivo de prioridades** `$HOGAR/.config/carga-segura.prioridad` (lo escriben César o Brain; no se versiona). Formato de línea: el **nivel es el primer carácter** (dígito `1`-`9`; menor = más prioridad); luego **uno o más espacios o tabuladores**; la **regex ERE es el resto de la línea** (sobre el nombre del trabajo). Gana la **primera** línea que coincide. Sin coincidencia, o sin archivo, el nivel es `5`. Se ignoran sin error: líneas vacías, las que empiezan con `#`, las que no calzan con el formato (por ejemplo `0 …`, `10 …`, `a …`), las de regex de más de 200 caracteres, y las de regex inválida (`[[ =~ ]]` devuelve 2: no coincide y no escribe en stderr). Se leen solo las primeras 100 líneas y como máximo 64 KiB: `[[ -f $archivo && ! -L $archivo ]] || { echo 5; return 0; }` y `head -c 65536 -- "$archivo" | head -n 100`. Una FIFO, un dispositivo o un symlink valen `5` sin leerlos.
- **Límite conocido:** el nivel sale del nombre, que elige quien llama; no autentica el origen (un trabajo puede llamarse `portal-x`). Se documenta en el encabezado; atarlo al repo queda fuera de alcance.
- **Entorno:** `CARGA_PRIORIDAD` solo puede **bajar** la prioridad propia. Se normalizan los ceros a la izquierda (`07` → `7`). Vacío o no numérico: se ignora (efectivo = nivel del archivo). Menor que el del archivo: se ignora con aviso. Mayor que 9: se recorta a 9 con aviso. Igual o mayor (≤ 9): se usa sin aviso. El aviso se decide comparando números, no texto.
- **Fila de espera:** cada invocación que entra a esperar escribe `$HOGAR/.local/state/carga-segura/esperando/<unidad>` con `<nivel> <epoch de inicio> <0|1 endurecido>`. `<unidad>` ya termina en `-$$` (`:119`): el PID del dueño es el sufijo tras el último `-`. Cada vuelta del bucle de espera **reescribe** su entrada con el mismo contenido (latido; si otro proceso la borró, vuelve completa, no vacía). Se borra al salir del bucle y en el `trap EXIT`.
- **Endurecido** (`cs_endurecido <base> <MAX_TRABAJOS> <MAX_HOLGADO> <TECHO_TRABAJOS> <MIN_RAM_GB> <MAX_IO_PSI> <MAX_MEM_PSI> <MAX_LOAD> <LOAD_HOLGADA> <RAM_HOLGADA_GB> <MIN_HOLGURA_GB> <MIN_RAM_PRIORITARIO_GB>`, en la biblioteca, con las bases fijas dentro de ella): imprime `1` si alguno de los frenos de arranque efectivos difiere de su base: `MAX_TRABAJOS≠$base`, `MAX_HOLGADO≠$TECHO_TRABAJOS`, `MIN_RAM_GB≠16`, `MAX_IO_PSI≠15`, `MAX_MEM_PSI≠5`, `MAX_LOAD≠48`, `LOAD_HOLGADA≠36`, `RAM_HOLGADA_GB≠24`, `MIN_HOLGURA_GB≠10`, `MIN_RAM_PRIORITARIO_GB≠8` (`:96-104` y `:107`); si no, `0`. Una entrada endurecida no hace ceder a nadie: así el entorno de un llamador no puede alargar la espera de los demás.
- **Entrada viva:** su PID calza con `^[1-9][0-9]*$`, existe (`kill -0`), y su mtime tiene 180 s o menos. Las demás se borran al recorrerlas.
- **Cesión** (`cs_cede <dir> <mi_unidad> <mi_nivel>`): sale 0 si existe otra entrada viva, no endurecida, con nivel **estrictamente menor** que el propio; si no, 1. A igual nivel no cede. Ignora su propia entrada. Directorio vacío o inexistente: 1, sin nada en stderr (sin depender de `nullglob`). Contenido basura: no cuenta, sin error. Solo se leen archivos regulares que no son symlink (`[[ -f $e && ! -L $e ]]`), con lectura acotada (`head -c 64`); una FIFO, un dispositivo o un symlink se ignoran sin leerlos y sin borrarlos.
- **Anti-inanición** (`cs_debe_ceder <dir> <unidad> <nivel> <inicio_espera> <ahora>`): sale 1 si `ahora - inicio_espera >= 5400`; si no, devuelve lo mismo que `cs_cede`. La constante 5400 vive en la biblioteca y no se configura por entorno.
- **Integración en `tranquilo()`:** entre `:177` (atajo de `prioritario`) y `:178`: `if ! prioritario && cs_debe_ceder "$ESPERANDO" "$unidad" "$NIVEL" "$inicio_espera" "$(date +%s)"; then echo "$(date '+%F %T') $nombre espera: cede a un trabajo de mayor prioridad (nivel propio $NIVEL)" >> "$LOG"; return 1; fi`. Seguridad-graneros (`prioritario`) no cambia: sigue saltando el cupo y nunca cede (el `! prioritario` lo garantiza aunque su atajo falle por RAM o disco).
- **Biblioteca:** `bin/carga-segura-prioridad.bash`, cargada desde `carga-segura` con: `lib="$(dirname "$(readlink -f "$0")")/carga-segura-prioridad.bash"; if ! source "$lib" 2>/dev/null || ! declare -F cs_nivel cs_nivel_efectivo cs_cede cs_debe_ceder cs_endurecido cs_aviso_prioridad >/dev/null; then aviso "AVISO sin biblioteca de prioridad"; cs_nivel() { echo 5; }; cs_nivel_efectivo() { echo "$1"; }; cs_cede() { return 1; }; cs_debe_ceder() { return 1; }; cs_endurecido() { echo 1; }; cs_aviso_prioridad() { :; }; fi`. Así una biblioteca ausente o cargada a medias nunca impide correr un trabajo.

## Tarea 1: tests en rojo (solo tests)

El constructor escribe `bin/tests/test-carga-segura-prioridad.sh`, en el estilo de `bin/tests/test-carga-segura-uso.sh` (`caso`/`fallos`, `set -u`, centinela final `TEST_CARGA_SEGURA_PRIORIDAD_OK` solo si no hubo fallos, `exit 1` si los hubo), y **se detiene** sin tocar `bin/carga-segura`, `bin/instalar.sh` ni crear la biblioteca.

- Al inicio: `R="$(cd "$(dirname "$0")/../.." && pwd)"`. Todas las rutas del test usan `$R/bin/...` (el test debe pasar desde cualquier directorio actual).
- Carga `source "${CS_PRIO_LIB:-$R/bin/carga-segura-prioridad.bash}"`; si no existe, imprime `FALLA sin biblioteca` y sale 1.
- Temporal: `T="$(mktemp -d -p "${XDG_RUNTIME_DIR:-$HOME/.cache}")"` (no `/tmp`, que se queda sin inodos en el Xeon); se borra con `rm -rf -- "${T:?}"` al final.
- `now=$(date +%s)`. Una entrada se escribe con `printf '%s\n' "<contenido>" > "$dir/<nombre>"`.

API que el test usa (la implementa la Tarea 2): `cs_nivel <nombre> <archivo>`, `cs_nivel_efectivo <nivel_archivo> <valor_entorno>`, `cs_cede <dir> <mi_unidad> <mi_nivel>`, `cs_debe_ceder <dir> <unidad> <nivel> <inicio> <ahora>`.

Casos (cada mensaje `ok`/`FALLA` empieza con `ok <ID>:` o `FALLA <ID>:`):

- **p1: nivel por regex.** Archivo con `1 ^(portal|calify|islas)` y `3 ^(composer-dispositivos|composer-control-acceso|ensayo-restauracion)`. `cs_nivel portal-61-pest` → `1`; `cs_nivel composer-control-acceso-x` → `3`; `cs_nivel otro` → `5`; `cs_nivel portal-x "$T/noexiste"` → `5`; con `mkfifo "$T/fifo"`, `timeout 5 bash -c 'source "$1"; cs_nivel portal-x "$2"' _ <biblioteca> "$T/fifo"` imprime `5` y sale 0.
- **p2: primera coincidencia y líneas inválidas.** Archivo con, en orden: `# comentario`; línea vacía; `0 ^portal`; `10 ^portal`; `a ^portal`; `1 ^(portal` (regex inválida); `7 ` seguido de una regex de exactamente 201 caracteres que empieza con `^portal-61|` y se completa con `x`; `2<TAB><TAB>^portal`; `1 ^portal`. `cs_nivel portal-61 <archivo> 2>"$T/err"` → `2` y `$T/err` vacío.
- **p2b: solo 100 líneas.** Archivo `$T/prio101` con 100 líneas `# x` y la 101 `1 ^portal`. `cs_nivel portal-61 "$T/prio101"` → `5`.
- **p3: el entorno solo baja la prioridad.** `cs_nivel_efectivo 3 ""` → `3`; `3 7` → `7`; `3 1` → `3`; `3 12` → `9`; `3 abc` → `3`; `3 07` → `7`; `3 0` → `3`; `3 000` → `3`; `3 99999999999999999999` → `9`; todos con stderr vacío.
- **p4: cede ante un nivel menor vivo.** En `$T/esp`, entrada `cz-portal-$$` con `1 $now 0`. `cs_cede "$T/esp" cz-yo-999999 3` sale 0. `cs_cede "$T/esp" cz-yo-999999 1` sale 1 (igual nivel). `cs_cede "$T/esp" cz-portal-$$ 3` sale 1 (la propia).
- **p5: PID muerto se borra.** `sleep 0 & m=$!; wait $m`. En `$T/esp2`, entrada `cz-viejo-$m` con `1 $now 0`. `cs_cede "$T/esp2" cz-yo-999999 5` sale 1 y `cz-viejo-$m` ya no existe.
- **p6: basura no rompe.** En `$T/esp3`, entradas `cz-raro-$$` con `zz`, `cz-cero-0` con `1 $now 0`, y `mkfifo "$T/esp3/cz-fifo-$$"`. `timeout 5 bash -c 'source "$1"; cs_cede "$2" cz-yo-999999 5' _ <biblioteca> "$T/esp3" 2>"$T/err3"` sale 1 (no 124) y `$T/err3` vacío.
- **p7: integración en `carga-segura`.** `bash -n "$R/bin/carga-segura"`; `grep -q 'carga-segura-prioridad.bash' "$R/bin/carga-segura"`; `grep -q 'esperando' "$R/bin/carga-segura"`; y orden con `grep -n`: la primera línea que contiene `! prioritario && cs_debe_ceder "$ESPERANDO"` está **después** de la que contiene `if prioritario && [[` y **antes** de la que contiene `[[ $r -ge $MIN_RAM_GB`. Las líneas `trap 'exit 130' INT` y `trap 'exit 143' TERM` aparecen **antes** de la línea `until tranquilo; do`, y cada una exactamente una vez (`grep -c` = 1). `grep -q 'sleep 60 & wait' "$R/bin/carga-segura"`. `grep -q 'ENDURECIDO=$(cs_endurecido' "$R/bin/carga-segura"`. Latido: entre la línea `until tranquilo; do` y la siguiente línea que calza con `^done` hay una que contiene `> "$ESPERANDO/$unidad"`. Borrado: existe una línea `rm -f "$ESPERANDO/$unidad"` con número mayor que ese `done` y menor que la primera que contiene `"$SYSTEMD_RUN"`; y `grep -qF` de la línea literal `trap 'rm -f "$ACTIVOS/$unidad" "$ESPERANDO/$unidad"' EXIT`.
- **p8: carga defensiva.** `grep -qF 'declare -F cs_nivel cs_nivel_efectivo cs_cede cs_debe_ceder cs_endurecido cs_aviso_prioridad' "$R/bin/carga-segura"` y `grep -qF 'AVISO sin biblioteca de prioridad' "$R/bin/carga-segura"`.
- **p9: instalador.** En `$R/bin/instalar.sh`, la línea `instalar carga-segura-prioridad.bash "$DESTINO_CARGA"` existe y su número de línea es **menor** que el de `instalar carga-segura "$DESTINO_CARGA"`; y existe una línea que corre `tests/test-carga-segura-prioridad.sh` con número **menor** que la primera línea que empieza con `instalar `.
- **p10: anti-inanición.** En `$T/esp4`, entrada `cz-portal-$$` con `1 $now 0`. `cs_debe_ceder "$T/esp4" cz-yo-999999 3 $((now-5401)) $now` sale 1; `cs_debe_ceder "$T/esp4" cz-yo-999999 3 $((now-10)) $now` sale 0.
- **p11: latido vencido.** En `$T/esp5`, entrada `cz-portal-$$` con `1 $now 0` y `touch -d '-10 min'` sobre ella. `cs_cede "$T/esp5" cz-yo-999999 3` sale 1 y la entrada ya no existe.
- **p12: directorio vacío o inexistente.** `mkdir "$T/vacio"`. `cs_cede "$T/vacio" cz-yo-999999 3` y `cs_cede "$T/noexiste" cz-yo-999999 3` salen 1, con stderr vacío.
- **p14: integración real de la fila.** `HOGAR` del test = `$(getent passwd "$(id -u)" | cut -d: -f6)`; `E="$HOGAR/.local/state/carga-segura/esperando"`. Lanza en segundo plano `CARGA_MIN_RAM_GB=999999 timeout -s TERM 8 bash "$R/bin/carga-segura" cztest-prio-$$ -- true` (ese freno lo deja endurecido y esperando; nunca llega a systemd). Sondea cada 0,2 s, hasta 6 s, hasta que exista exactamente un archivo que calce con `"$E"/cz-cztest-prio-$$-*`; falla si no aparece. Su contenido calza con `^[1-9] [0-9]+ 1$` (el nivel exacto depende del archivo real de prioridades; lo cubre p1). Tras `wait`, el tiempo total es menor que 15 s y ningún archivo calza con ese glob. Efecto conocido: deja líneas `cztest-prio-<pid> …` en el log real `~/.local/state/carga-segura.log` (`bin/carga-segura:40`); el encabezado del test lo dice. Es el único caso que invoca `carga-segura`, y no corre ningún trabajo.
- **p15: cálculo de endurecido.** Con todos los valores en su base (`cs_endurecido 3 3 6 6 16 15 5 48 36 24 10 8`) imprime `0`; moviendo uno por vez imprime `1`: `MAX_TRABAJOS=2`, `MIN_RAM_GB=17`, `MIN_HOLGURA_GB=11` y `MIN_RAM_PRIORITARIO_GB=9` (cuatro llamadas).
- **p16: aviso de prioridad.** `cs_aviso_prioridad 3 1` imprime una línea que empieza con `AVISO aflojar: CARGA_PRIORIDAD=1 ignorado (se usa 3)`; `cs_aviso_prioridad 9 99999999999999999999` imprime un aviso (sin error en stderr); `cs_aviso_prioridad 7 07`, `cs_aviso_prioridad 3 ""` y `cs_aviso_prioridad 3 abc` no imprimen nada.
- **p13: endurecida no hace ceder.** En `$T/esp6`, entrada `cz-portal-$$` con `1 $now 1`. `cs_cede "$T/esp6" cz-yo-999999 3` sale 1 y la entrada sigue existiendo.

**Verificación de la Tarea 1** (la registra el coordinador después del commit de los tests):

- `bash $S/verificar.sh carga-segura-prioridad 1 --rojo 'out="$(bash bin/tests/test-carga-segura-prioridad.sh 2>&1)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -q "sin biblioteca"; }'`
- `bash $S/verificar.sh carga-segura-prioridad 1 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`

## Tarea 2: biblioteca, cesión en la fila e instalador

Únicos archivos que cambian: `bin/carga-segura-prioridad.bash` (nuevo), `bin/carga-segura`, `bin/instalar.sh`.

- **Directivas de shellcheck:** sobre el `source` de `bin/carga-segura` van `# shellcheck source-path=SCRIPTDIR` y `# shellcheck source=carga-segura-prioridad.bash`; sobre el `source` del test, `# shellcheck source-path=SCRIPTDIR` y `# shellcheck source=../carga-segura-prioridad.bash`. Línea base verificada por el arquitecto: `shellcheck -x bin/carga-segura bin/instalar.sh` sale 0 hoy, así que la verificación exige 0 sin excepciones.
- **`bin/carga-segura-prioridad.bash`:** implementa `cs_nivel`, `cs_nivel_efectivo`, `cs_cede`, `cs_debe_ceder`, `cs_endurecido` y `cs_aviso_prioridad` tal como el Diseño. Solo funciones; nada se ejecuta al cargarla. Sin `set -e`, sin `eval`, sin cambiar opciones globales del shell (`shopt`, `set`). Regex con `[[ =~ ]]` con la regex en una variable. Toda variable es `local`. Lee el archivo con la guarda y el `head -c 65536 | head -n 100` del Diseño. `cs_nivel_efectivo` normaliza con la misma lógica de `entero` (`bin/carga-segura:47`: quita ceros dejando al menos un dígito y acota a 9 dígitos), sin interpretar octal; `0` y `000` valen 0 (menor que cualquier nivel: se ignoran).
- **`bin/carga-segura`:**
  - Después de `:108`: el bloque de carga de la biblioteca del Diseño (literal, con `declare -F`). Luego `NIVEL=$(cs_nivel_efectivo "$(cs_nivel "$nombre" "$HOGAR/.config/carga-segura.prioridad")" "${CARGA_PRIORIDAD-}")` y `m=$(cs_aviso_prioridad "$NIVEL" "${CARGA_PRIORIDAD-}"); [[ -z $m ]] || aviso "$m"`. `cs_aviso_prioridad <nivel_efectivo> <valor_entorno>` (biblioteca) imprime `AVISO aflojar: CARGA_PRIORIDAD=<valor saneado: 40 caracteres de [A-Za-z0-9._-]> ignorado (se usa <nivel_efectivo>)` solo si el valor es `^[0-9]+$` y, normalizado con la lógica de `entero` (acotado a 9 dígitos), difiere numéricamente del efectivo; si no, no imprime nada. Luego `ENDURECIDO=$(cs_endurecido "$base" "$MAX_TRABAJOS" "$MAX_HOLGADO" "$TECHO_TRABAJOS" "$MIN_RAM_GB" "$MAX_IO_PSI" "$MAX_MEM_PSI" "$MAX_LOAD" "$LOAD_HOLGADA" "$RAM_HOLGADA_GB" "$MIN_HOLGURA_GB" "$MIN_RAM_PRIORITARIO_GB")` (con reemplazo `cs_endurecido() { echo 1; }` en el bloque sin biblioteca, para que sin biblioteca nadie haga ceder), y `ESPERANDO="$HOGAR/.local/state/carga-segura/esperando"; mkdir -p "$ESPERANDO"`.
  - Antes de `until tranquilo` (`:182`): `inicio_espera=$(date +%s)`; `printf '%s %s %s\n' "$NIVEL" "$inicio_espera" "$ENDURECIDO" > "$ESPERANDO/$unidad"`; `trap 'rm -f "$ESPERANDO/$unidad"' EXIT`; `trap 'exit 130' INT`; `trap 'exit 143' TERM` (las trampas de `:190-191` se **mueven** aquí, no se duplican). Dentro del bucle, antes de esperar: `printf '%s %s %s\n' "$NIVEL" "$inicio_espera" "$ENDURECIDO" > "$ESPERANDO/$unidad"`. El `sleep 60` del bucle pasa a `sleep 60 & wait $!`, para que la trampa TERM se atienda al instante y no al terminar el sueño. Después del bucle: `rm -f "$ESPERANDO/$unidad"`. La trampa EXIT de `:189` pasa a `trap 'rm -f "$ACTIVOS/$unidad" "$ESPERANDO/$unidad"' EXIT`.
  - En `tranquilo()`, entre `:177` y `:178`: la llamada a `cs_debe_ceder` del Diseño, literal.
  - Encabezado (`:1-13`): agrega «Prioridad por nombre: `~/.config/carga-segura.prioridad` (`<nivel 1-9> <regex>`; menor = antes). El entorno solo puede bajarla (`CARGA_PRIORIDAD`). Un trabajo cede a otro que espera con nivel menor y frenos base; tras 5400 s deja de ceder. Límite: el nivel sale del nombre, que elige quien llama; no autentica el origen.»
  - Nada más cambia: cupo, frenos, vigía, seguridad-graneros y la validación de uso quedan igual.
- **`bin/instalar.sh`:** agrega `bash "$ORIGEN/tests/test-carga-segura-prioridad.sh"` junto a la línea 14, y `instalar carga-segura-prioridad.bash "$DESTINO_CARGA"` **antes** de `instalar carga-segura "$DESTINO_CARGA"`.

**Verificación de la Tarea 2** (la registra el coordinador; la última, **después** del commit de la Tarea 2):

- `bash $S/verificar.sh carga-segura-prioridad 2 'out="$(r=$PWD; cd / && bash "$r/bin/tests/test-carga-segura-prioridad.sh" 2>&1)"; rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && printf "%s\n" "$out" | grep -qx TEST_CARGA_SEGURA_PRIORIDAD_OK && ! printf "%s\n" "$out" | grep -q "^FALLA" && for id in p1 p2 p2b p3 p4 p5 p6 p7 p8 p9 p10 p11 p12 p13 p14 p15 p16; do printf "%s\n" "$out" | grep -q "^ok $id:" || exit 1; done'`
- `bash $S/verificar.sh carga-segura-prioridad 2 'CARGA_BIN=bin/carga-segura bash bin/tests/test-carga-segura-uso.sh'`
- `bash $S/verificar.sh carga-segura-prioridad 2 'shellcheck -x bin/carga-segura bin/carga-segura-prioridad.bash bin/instalar.sh bin/tests/test-carga-segura-prioridad.sh'`
- Después del commit: `bash $S/verificar.sh carga-segura-prioridad 2 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`

## Verificación final

- `bash $S/verificar.sh carga-segura-prioridad final 'for t in bin/tests/test-*.sh; do bash "$t" || exit 1; done'`
- `bash $S/verificar.sh carga-segura-prioridad final 'red-team-fuzzer .'`
- `bash $S/verificar.sh carga-segura-prioridad final 'universal-pattern-detector --with-semgrep .'`

El coordinador registra todas las verificaciones y hace los commits con `git -c core.fsmonitor=false commit --only -- <rutas>`. El constructor no corre `verificar.sh` ni `carga-segura` fuera del test (solo p14 la invoca, sin correr trabajos), no commitea y no toca nada fuera del worktree.

## Fuera de alcance

- Crear `~/.config/carga-segura.prioridad` con las reglas reales e instalar en `~/bin`: lo hace Brain con el rango aprobado. Reglas sugeridas: `1 ^(portal|calify|islas|hefesto)`, `3 ^(composer-dispositivos|composer-control-acceso|ensayo-restauracion|restauracion)`.
- Atar el nivel al repo de origen (tercer campo con regex de git-common-dir).
- Cambiar el cupo, los frenos, el vigía o el atajo de seguridad-graneros.
- Fila FIFO dentro de un mismo nivel.
- Aislar el log de p14: sus líneas `cztest-prio-<pid>` en `~/.local/state/carga-segura.log` son del test, no trabajos reales.
- Mover `/tmp` de constructores y worktrees (slug aparte).

PLAN_LISTO
