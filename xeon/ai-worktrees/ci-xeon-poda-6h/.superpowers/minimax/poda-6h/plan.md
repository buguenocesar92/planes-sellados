# Plan poda-6h: el podador del Xeon con dueño, lista protegida y AutoRemove

Worktree `/home/cesar/ai-worktrees/ci-xeon-poda-6h`, rama `feature/poda-6h-dueno`, sacada de `origin/main` 5f24317.
Commit 1 (`d3b2772`, ya hecho por el arquitecto) porta sin cambios desde `develop` local (cda0f1c, 52667af):
`podar-contenedores.sh`, `tests/test-podar-contenedores.bats`, `host/usuario/xeon-podar-contenedores.{service,timer}`
y `host/usuario/LEEME.md`, este último solo con la sección del podador (xeon-prioridad-ci no se porta).
`bats tests/test-podar-contenedores.bats` sobre ese commit: 14/14, salida 0.
Entidad: personal (infra del Xeon). Decisión con el dueño de ci-xeon (dev-5b). Insumo:
`~/Dev/reports/personal/insumo-xeon-poda-6h-20261201.md`. El PR va a `main`; lo abre el arquitecto, no el constructor.

## Diagnóstico

Referencias sobre `podar-contenedores.sh` tal como quedó en el commit 1.

- `podar-contenedores.sh:29` `PODA_WT_ERE` = `(/\.worktrees/|/\.wt/|^/tmp/ai-worktrees/)`. Desde el 26-nov los worktrees
  viven en `~/ai-worktrees/`. Un compose con `working_dir` en `/home/cesar/ai-worktrees/x` existente cae en la rama
  "otro directorio existente" (`:106`) y no se poda nunca. El caso borrado ya funciona hoy, porque `:98-101` mira la
  existencia antes que la ERE: su test es de regresión y pasa antes y después.
- `:140` la plantilla de `docker inspect -f` trae 5 campos: nombre, imagen, `StartedAt`, `working_dir` de compose y
  `xeon.conservar`. No trae `HostConfig.AutoRemove`. `:154` hace `docker stop` también sobre contenedores `--rm`, y
  `docker stop` los borra (por ejemplo `u5-pg-test`, con autorm=true en el insumo §2).
- `:86-118` `clasificar()`: conservados (`:89-91`), luego corte único de edad `PODA_HORAS` (`:93-95`, defecto 24 en `:19`),
  luego `working_dir` (`:97-107`) y por último nombre (`:109-115`). No hay noción de dueño fuera del `working_dir`. Un
  contenedor sin label con bind a `~/ai-worktrees/seg-tel-r3` (`seg-r3-app`) solo cae por nombre. Peor: un `seg-redis-*`
  con una sesión viva en su worktree se detiene a las 24 h como `test-huerfano` (`:109`), porque la regla de nombre
  no mira la sesión.
- `:102` la sesión se busca solo en el `working_dir` exacto. Un compose en un subdirectorio del worktree (`.../x/docker`)
  con la sesión en la raíz `.../x` se ve como muerto.
- `:64-81` `sesion_viva` lee `cwd` y `cmdline` desde `PODA_PROC_DIR`. Se reutiliza tal cual.
- Lista protegida: el script no lee `/home/cesar/Dev/infra/stopped_test_containers.list` (36 bases detenidas a propósito,
  que hoy consume `xeon-limpieza.sh`). Hoy se salvan porque están paradas y sus nombres no calzan con las ERE.
- `:42-43` valida los numéricos antes de llamar a docker. Ese patrón sirve para `PODA_HORAS_DUENO` y para la lista.
- Bats: el stub de docker (`tests/test-podar-contenedores.bats:25-41`) ignora la plantilla `-f` (`shift 2`) y devuelve
  `cut -d'|' -f2-` de cada línea de `$STUB_CONTENEDORES`. Por eso el formato de línea del stub debe coincidir campo por
  campo con la plantilla, y un test fija la plantilla literal leyendo `$STUB_LOG` (el stub registra `docker $*`).
  `ctr()` (`:45`) escribe 6 campos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un script bash de ~250 líneas con una cadena fija de reglas en
  `clasificar()`. Una Chain of Responsibility o un Strategy en bash agregaría indirección sin un segundo consumidor. Se
  agregan funciones pequeñas (`dueno_de`, `raiz_worktree`, `entidad_de_ruta`, `cargar_lista`) y el orden de reglas
  explícito.

## Reglas para el constructor

- Trabaja solo en este worktree. Slug `poda-6h`, `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Solo puedes tocar: `podar-contenedores.sh`, `tests/test-podar-contenedores.bats`, `host/usuario/*podar*` y
  `host/usuario/LEEME.md`. Nada más. En particular, prohibido tocar `despachador.sh`, `config.sh`, `lanzar-vm*`,
  `instalar-host.sh`, `guest/`, otros tests y cualquier unidad que pida sudo.
- En el bats existente solo puedes: reemplazar `ctr()` y el comentario del stub (Tarea 2), agregar líneas a `setup()`
  (exports y variables nuevas) y agregar tests al final. Prohibido borrar, debilitar o cambiar los asserts de los 14
  tests existentes. Única excepción, en la Tarea 5: reemplazar el stub de docker y `ctr()`, agregar `fid()`, y cambiar
  la línea `grep -qF` de los dos tests de plantilla (T2 y T4) por el literal nuevo. Nada más.
- Lo pesado va por `~/bin/carga-segura <nombre> -- <cmd>`. Prohibido subir `CARGA_MAX*` en cualquier forma. Un bats
  suelto es liviano; la suite completa y los escáneres van por carga-segura.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA ni
  `Co-Authored-By`. Prohibido push y PR.
- Prohibido instalar en `~/bin`, copiar unidades a `~/.config/systemd/user`, `systemctl` y correr el script con
  `--ejecutar` fuera de bats.
- **Prohibido ejecutar docker real en cualquier forma, incluido `docker inspect` y `docker ps`.** Los tests usan solo el
  stub de docker del bats (`PATH` con `$BATS_TEST_TMPDIR/bin` primero). Si algo parece exigir docker real, detente y
  escribe `bloqueo.md`.
- **Prohibido** inspeccionar contenedores o procesos ajenos (`/proc/*/environ`, `ps e`), leer el entorno o las
  credenciales de otras sesiones o servicios, leer `.env` o `~/.config/ci-xeon/*.env`, y editar `verificacion.txt` a mano:
  solo lo escribe `verificar.sh`. Los procesos de los tests son directorios falsos bajo `PODA_PROC_DIR`.
- El motor de pruebas es bats y queda fijo, junto con `shellcheck`. Sin docker, sin base de datos y sin servicios.
- El script no llama a `git` sobre rutas de dueño: git en repos ajenos puede ejecutar su `core.fsmonitor`.
- Ningún valor de label llega a un comando: se usan solo como cadenas comparadas o como rutas en `[[ -d ]]`/`readlink`
  (y, desde la Tarea 5, `[[ -f ]]`, `read` y `stat -c %Y --` sobre la ruta ya validada del candado).

## Tarea 1: `PODA_WT_ERE` cubre `$HOME/ai-worktrees/`

**Archivos:** `podar-contenedores.sh` (`:29`) y `tests/test-podar-contenedores.bats` (agregar al final).

**Regla:** el defecto pasa a
`(/\.worktrees/|/\.wt/|^/tmp/ai-worktrees/|^${HOME:-/nonexistent}/ai-worktrees/)`, con `HOME` interpolado al arrancar.
Un `ai-worktrees` fuera de `$HOME` y de `/tmp` no cuenta como worktree. `PODA_WT_ERE` sigue siendo sobreescribible.
Documenta en el comentario de la línea por qué (`worktrees-fuera-de-tmp`, 26-nov).

**Tests de aceptación (agregar al final, tal cual):**

```bash
# --- Tarea 1: worktrees en ~/ai-worktrees (antes solo /tmp/ai-worktrees) ---
TREINTA="2026-11-11T06:00:00Z"   # 30 h antes de AHORA

@test "T1: compose en ~/ai-worktrees borrado y de 30 h: worktree-borrado" {
  H="$BATS_TEST_TMPDIR/home"
  ctr c1 wtai-borrado-app wtai:local "$TREINTA" "$H/ai-worktrees/borrado-x"
  HOME="$H" run "$SCRIPT" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO wtai-borrado-app worktree-borrado"* ]]
}

@test "T1: compose en ~/ai-worktrees existente, sin sesión y de 30 h: worktree-sin-sesion" {
  H="$BATS_TEST_TMPDIR/home"; mkdir -p "$H/ai-worktrees/sin-sesion-x"
  ctr c1 wtai-sin-sesion-app wtai:local "$TREINTA" "$H/ai-worktrees/sin-sesion-x"
  HOME="$H" run "$SCRIPT" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO wtai-sin-sesion-app worktree-sin-sesion"* ]]
  grep -qx 'docker stop -t 20 wtai-sin-sesion-app' "$STUB_LOG"
}

@test "T1: ~/ai-worktrees con sesión viva se conserva" {
  H="$BATS_TEST_TMPDIR/home"; mkdir -p "$H/ai-worktrees/vivo-x/app"
  ctr c1 wtai-vivo-app wtai:local "$TREINTA" "$H/ai-worktrees/vivo-x"
  mkdir -p "$PODA_PROC_DIR/111"; ln -s "$H/ai-worktrees/vivo-x/app" "$PODA_PROC_DIR/111/cwd"
  HOME="$H" run "$SCRIPT" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T1: un ai-worktrees fuera de HOME y de /tmp no cuenta como worktree" {
  mkdir -p "$BATS_TEST_TMPDIR/srv/ai-worktrees/x"
  ctr c1 srv-ai-app srv:local "$TREINTA" "$BATS_TEST_TMPDIR/srv/ai-worktrees/x"
  HOME="$BATS_TEST_TMPDIR/home" run "$SCRIPT" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'docker stop' "$STUB_LOG"
}
```

El rojo lo da el segundo test (hoy el directorio existente sin sesión se conserva por `:106`).

**Verificación:**
- Rojo: `bash $S/verificar.sh poda-6h 1 --rojo 'bats tests/test-podar-contenedores.bats'` sale ≠ 0 (falla el test
  "worktree-sin-sesion").
- Verde: `bash $S/verificar.sh poda-6h 1 'bats tests/test-podar-contenedores.bats && shellcheck -S warning podar-contenedores.sh'` sale 0.

## Tarea 2: nunca `docker stop` sobre `HostConfig.AutoRemove=true`

**Archivos:** `podar-contenedores.sh` (plantilla `:140`, `read` `:142` y bloque de acción `:148-161`) y el bats.

**Regla:**
- La plantilla agrega un sexto campo `{{.HostConfig.AutoRemove}}` justo después de `xeon.conservar`. El `read` pasa a
  `nombre imagen inicio dir conservar autoremove _resto` (en esta tarea `_resto` absorbe los campos que la Tarea 4
  usará).
- Si `clasificar` da un motivo y `autoremove` no es exactamente `false`, el contenedor no se detiene ni se cuenta como
  candidato. Se imprime `AVISO autoremove <nombre> <motivo>`, en seco y en `--ejecutar`, y no se anota en el archivo del
  día. Un valor ilegible (ni `true` ni `false`) se trata como `true`: falla cerrado.
- Agrega al comentario de cabecera la salida `AVISO` y su porqué (`docker stop` borra un contenedor `--rm`, y su tmpfs con él).

**Cambio de helper en el bats (único cambio permitido a código existente del bats):** reemplazar el comentario del stub
(`:23-24`) y `ctr()` (`:45`) por el formato final de 10 campos, que también usa la Tarea 4:

```bash
  # Stub de docker. Cada línea de $STUB_CONTENEDORES (mismo orden que la plantilla -f del script):
  #   id|/nombre|imagen|startedAt|working_dir_compose|xeon.conservar|AutoRemove|xeon.dueno|xeon.entidad|binds
  # binds = fuentes de los mounts tipo bind separadas por coma, con coma final.
```

```bash
# ctr ID NOMBRE IMAGEN INICIO [WORKING_DIR] [CONSERVAR] [AUTOREMOVE=false] [DUENO] [ENTIDAD] [BINDS]
ctr() {
  printf '%s|/%s|%s|%s|%s|%s|%s|%s|%s|%s\n' "$1" "$2" "$3" "$4" "${5:-}" "${6:-}" "${7:-false}" \
    "${8:-}" "${9:-}" "${10:-}" >> "$STUB_CONTENEDORES"
}
```

**Tests de aceptación (agregar al final, tal cual):**

```bash
# --- Tarea 2: AutoRemove ---
@test "T2: la plantilla de docker inspect pide HostConfig.AutoRemove tras xeon.conservar" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -qF '{{index .Config.Labels "xeon.conservar"}}|{{.HostConfig.AutoRemove}}' "$STUB_LOG"
}

@test "T2: AutoRemove=true nunca recibe docker stop: AVISO autoremove y sin anotar" {
  ctr c1 pest-autorm-db mariadb:11 "$VIEJO" "" "" true
  ctr c2 pest-normal-db mariadb:11 "$VIEJO"
  run "$SCRIPT" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"AVISO autoremove pest-autorm-db test-huerfano"* ]]
  run ! grep -q 'docker stop -t 20 pest-autorm-db' "$STUB_LOG"
  grep -qx 'docker stop -t 20 pest-normal-db' "$STUB_LOG"
  run ! grep -qx 'pest-autorm-db' "$PODA_ESTADO/detenidos-20261112.txt"
}

@test "T2: en seco también avisa y no lo cuenta como candidato" {
  ctr c1 pest-autorm-db mariadb:11 "$VIEJO" "" "" true
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"AVISO autoremove pest-autorm-db test-huerfano"* ]]
  [[ "$output" == *"resumen: 0 candidatos"* ]]
  [[ "$output" != *"SECO pest-autorm-db"* ]]
}

@test "T2: un AutoRemove ilegible (ni true ni false) se trata como true" {
  ctr c1 pest-raro-db mariadb:11 "$VIEJO" "" "" quizas
  run "$SCRIPT" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"AVISO autoremove pest-raro-db"* ]]
  run ! grep -q 'docker stop' "$STUB_LOG"
}
```

Nota: al cambiar `ctr()` a 10 campos antes de tocar el script, el test original 4 ("nunca toca lo reciente…") también
queda en rojo, porque el `read` de 5 variables mete el resto de la línea en `conservar`. Se pone verde con el `read`
nuevo de esta tarea; no se toca el test.

**Verificación:**
- Rojo (con el helper y los tests nuevos, antes de tocar el script): `bash $S/verificar.sh poda-6h 2 --rojo 'bats tests/test-podar-contenedores.bats'` sale ≠ 0.
- Verde: `bash $S/verificar.sh poda-6h 2 'bats tests/test-podar-contenedores.bats && shellcheck -S warning podar-contenedores.sh'` sale 0.

## Tarea 3: lista protegida `PODA_LISTA_CONSERVAR`

**Archivos:** `podar-contenedores.sh`, el bats (`setup()` y tests al final) y `host/usuario/LEEME.md`.

**Regla:**
- Nueva variable `PODA_LISTA_CONSERVAR="${PODA_LISTA_CONSERVAR:-/home/cesar/Dev/infra/stopped_test_containers.list}"`
  (literal, para que el test estático la encuentre).
- Se carga **antes** de `docker ps` y después de validar los numéricos:
  - archivo ausente (`! -e`): lista vacía, comportamiento actual;
  - existe pero no es un archivo regular legible (`! -f` o `! -r`, o la lectura falla): `error "PODA_LISTA_CONSERVAR
    ilegible: <ruta>"` y `exit 2`, sin llamar a docker (falla cerrado, igual que `xeon-limpieza.sh`);
  - cada línea se recorta de espacios y tabs a ambos lados; se ignoran las vacías y las que empiezan con `#`; el resto
    es un nombre exacto (array asociativo; comparación de cadena, nunca regex ni glob).
- En `clasificar`, paso 1: un nombre de la lista se conserva, igual que `xeon.conservar=true`.
- `setup()` del bats agrega `export PODA_LISTA_CONSERVAR="$BATS_TEST_TMPDIR/sin-lista.list"`, para que ningún test
  lea la lista real del host.
- LEEME: sección "Excluir un contenedor" menciona la lista y el fallo cerrado.

**Tests de aceptación (agregar al final, tal cual):**

```bash
# --- Tarea 3: lista protegida ---
@test "T3: el defecto de PODA_LISTA_CONSERVAR es la lista de infra" {
  grep -qF 'PODA_LISTA_CONSERVAR="${PODA_LISTA_CONSERVAR:-/home/cesar/Dev/infra/stopped_test_containers.list}"' "$SCRIPT"
}

@test "T3: un nombre de la lista protegida se conserva aunque parezca test; comentarios y prefijos no cuentan" {
  L="$BATS_TEST_TMPDIR/protegidos.list"
  printf '# bases detenidas a propósito\n\nwebauthn-pw-redis\n  pest-protegido-db  \n# pest-comentado-db\n' > "$L"
  ctr c1 webauthn-pw-redis redis:7 "$VIEJO"
  ctr c2 pest-protegido-db mariadb:11 "$VIEJO"
  ctr c3 pest-comentado-db mariadb:11 "$VIEJO"
  ctr c4 pest-protegido-db-2 mariadb:11 "$VIEJO"
  PODA_LISTA_CONSERVAR="$L" run "$SCRIPT" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'docker stop -t 20 webauthn-pw-redis' "$STUB_LOG"
  run ! grep -qx 'docker stop -t 20 pest-protegido-db' "$STUB_LOG"
  grep -qx 'docker stop -t 20 pest-comentado-db' "$STUB_LOG"
  grep -qx 'docker stop -t 20 pest-protegido-db-2' "$STUB_LOG"
}

@test "T3: lista ausente: comportamiento actual" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  PODA_LISTA_CONSERVAR="$BATS_TEST_TMPDIR/no-existe.list" run "$SCRIPT" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -qx 'docker stop -t 20 pest-a-db' "$STUB_LOG"
}

@test "T3: lista que existe pero no se puede leer: sale 2 sin llamar a docker" {
  [ "$(id -u)" -ne 0 ] || skip "root lee cualquier archivo"
  L="$BATS_TEST_TMPDIR/cerrada.list"; printf 'pest-a-db\n' > "$L"; chmod 000 "$L"
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  PODA_LISTA_CONSERVAR="$L" run --separate-stderr "$SCRIPT" --ejecutar
  chmod 600 "$L"
  [ "$status" -eq 2 ] || { echo "$output $stderr"; return 1; }
  [[ "$stderr" == *"PODA_LISTA_CONSERVAR"* ]]
  [ ! -s "$STUB_LOG" ]
}

@test "T3: una ruta de lista que es un directorio: sale 2 sin llamar a docker" {
  L="$BATS_TEST_TMPDIR/lista-dir"; mkdir -p "$L"
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  PODA_LISTA_CONSERVAR="$L" run --separate-stderr "$SCRIPT" --ejecutar
  [ "$status" -eq 2 ] || { echo "$output $stderr"; return 1; }
  [[ "$stderr" == *"PODA_LISTA_CONSERVAR"* ]]
  [ ! -s "$STUB_LOG" ]
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh poda-6h 3 --rojo 'bats tests/test-podar-contenedores.bats'` sale ≠ 0.
- Verde: `bash $S/verificar.sh poda-6h 3 'bats tests/test-podar-contenedores.bats && shellcheck -S warning podar-contenedores.sh && grep -q PODA_LISTA_CONSERVAR host/usuario/LEEME.md'` sale 0.

## Tarea 4: dueño, entidad y corte de 6 h solo para dueño muerto

**Archivos:** `podar-contenedores.sh`, el bats (`setup()`, helper `con_dueno` y tests al final) y `host/usuario/LEEME.md`.

**Corrección del 1-dic (crítica de Opus, `~/Dev/reports/personal/critica-opus-planes-sensibles-20261201.md` §2):** el
texto de esta tarea se corrigió en dos puntos: los marcadores de worktree de `raiz_worktree` y `dueno_de` ahora incluyen
`/.wt/`, y el corte de 6 h del paso 3f vale solo para worktrees. Los tests de la Tarea 4 no cambian. Los tests de estas
correcciones, y el resto de los arreglos de la crítica, van en la Tarea 5. Si la Tarea 4 ya se implementó con el texto
anterior, se termina y se commitea tal cual, y la Tarea 5 lo corrige. La plantilla con `|` de abajo es la de la Tarea 4;
la Tarea 5 cambia el separador.

**Plantilla final de `docker inspect -f` (literal, una sola línea):**

```
{{.Name}}|{{.Config.Image}}|{{.State.StartedAt}}|{{index .Config.Labels "com.docker.compose.project.working_dir"}}|{{index .Config.Labels "xeon.conservar"}}|{{.HostConfig.AutoRemove}}|{{index .Config.Labels "xeon.dueno"}}|{{index .Config.Labels "xeon.entidad"}}|{{range .Mounts}}{{if eq .Type "bind"}}{{.Source}},{{end}}{{end}}
```

`read -r nombre imagen inicio dir conservar autoremove dueno_label entidad_label binds`.

**Variables nuevas** (validadas junto a `:42-43`, antes de la lista y de docker):
- `PODA_HORAS_DUENO="${PODA_HORAS_DUENO:-6}"`: debe casar con `^[1-9][0-9]*$`. Si no, `error "PODA_HORAS_DUENO inválido: …"`
  y `exit 2`. `0` también es inválido: un corte de 0 h detendría lo recién lanzado.
- `PODA_DEV_DIR="${PODA_DEV_DIR:-/home/cesar/Dev}"`: raíz para derivar la entidad (los tests la apuntan al tmp).

**Funciones:**
- `raiz_worktree RUTA`: si RUTA contiene uno de los marcadores de `PODA_WT_ERE` (`/ai-worktrees/`, `/.worktrees/` o
  `/.wt/`), imprime el prefijo hasta el primer componente que sigue a la primera aparición del marcador
  (`/x/.worktrees/web-a/docker/f` → `/x/.worktrees/web-a`). Si no, imprime RUTA.
- `dueno_de`: en este orden: `xeon.dueno`, luego `working_dir` de compose, luego la primera fuente de `binds` (separadas
  por coma, vacías ignoradas) que contenga uno de esos tres marcadores, reducida con `raiz_worktree`. Si no encuentra
  ninguna, no hay dueño.
- Validez de una ruta de dueño: debe casar con `^/[A-Za-z0-9_.@+/-]+$` y no tener un componente `..`. Si
  `xeon.dueno` existe y es inválido, el contenedor se conserva con `AVISO dueno-invalido <nombre>`. Un `working_dir`
  o un bind inválido se trata como "sin ese candidato".
- `entidad_de_ruta RUTA`: `kit` si la ruta contiene `muni-kit`, evaluado primero; `muni` si es `$PODA_DEV_DIR/muni` o
  empieza con `$PODA_DEV_DIR/muni/`; `hefesto` si es `$PODA_DEV_DIR/personal` o empieza con `$PODA_DEV_DIR/personal/`;
  vacío en otro caso. `~/ai-worktrees` mezcla entidades, así que da vacío.

**Orden de `clasificar` (reemplaza `:86-118`; las salidas de texto siguen siendo el motivo, o `AVISO:<tipo>`):**
1. Conservados: `xeon.conservar=true`, `PODA_CONSERVAR_ERE`, `PODA_IMAGEN_CONSERVAR_ERE`, lista protegida. Sin cambios.
2. `StartedAt` ilegible: se conserva.
3. Si hay dueño (ruta `D`, raíz `R=$(raiz_worktree D)`):
   a. `xeon.dueno` inválido: `AVISO:dueno-invalido`.
   b. **Vivo**: si `sesion_viva D` o `sesion_viva R`, se conserva **siempre**, sin corte de edad ni heurística de nombre.
      Va antes que cualquier otra comprobación del dueño: un dueño vivo nunca llega al corte de 6 h ni al de 24 h.
   c. Si `D` existe y no casa con `PODA_WT_ERE` (es un checkout principal), se conserva. Nunca se detiene por falta de
      sesión.
   d. Muerto: motivo `dueno-borrado` si `D` no existe, `dueno-sin-sesion` si existe y es worktree.
   e. Entidad: `L` = label `xeon.entidad` y `E` = `entidad_de_ruta D`. Si `L` no está vacío y no es `muni`, `hefesto` ni
      `kit`, se conserva con `AVISO:entidad-incoherente`. Lo mismo si `L` y `E` no están vacíos y difieren.
   f. Si la entidad (`L` o `E`) es conocida, el corte es `PODA_HORAS_DUENO` cuando `D` casa con `PODA_WT_ERE`, y
      `PODA_HORAS` cuando no casa (un checkout principal renombrado o movido, como pasó con KraftDo→Hefesto, nunca se
      corta a las 6 h). Si la edad es ≥ corte×3600, devuelve el motivo de (d). Si no, se conserva.
   g. Si la entidad es desconocida, sigue la regla vieja de 24 h usando `D` como directorio: edad < `PODA_HORAS`×3600,
      se conserva; `D` inexistente da `worktree-borrado`; `D` worktree sin sesión da `worktree-sin-sesion`.
4. Sin dueño: regla vieja sin cambios (`PODA_HORAS`, nombre de test y nombre autogenerado).

**Bucle principal:** un motivo `AVISO:<tipo>` imprime `AVISO <tipo> <nombre>`, no cuenta como candidato y no detiene
nada. La regla de AutoRemove de la Tarea 2 se aplica a todo motivo real, incluidos `dueno-*`. LEEME: documentar
`xeon.dueno`, `xeon.entidad`, `PODA_HORAS_DUENO`, `PODA_DEV_DIR`, las líneas `AVISO` y la regla "dueño vivo, nunca".

**Cambios en `setup()` del bats (agregar, sin quitar nada):**

```bash
  D="$BATS_TEST_TMPDIR/home/Dev"                 # ~/Dev falso (raíz para derivar la entidad)
  AI="$BATS_TEST_TMPDIR/home/ai-worktrees"; mkdir -p "$AI"
```

**Helper (agregar debajo de `ctr()`):**

```bash
# con_dueno ARGS: corre el script con HOME y ~/Dev falsos dentro del tmp del test (Tarea 4).
con_dueno() { HOME="$BATS_TEST_TMPDIR/home" PODA_DEV_DIR="$BATS_TEST_TMPDIR/home/Dev" "$SCRIPT" "$@"; }
```

Los 14 tests originales no usan `con_dueno`. Sus rutas no caen bajo `/home/cesar/Dev`, así que la entidad queda vacía y
mantienen los motivos `worktree-*`.

**Tests de aceptación (agregar al final, tal cual):**

```bash
# --- Tarea 4: dueño, entidad y corte de 6 h ---
SIETE="2026-11-12T05:00:00Z"          # 7 h antes de AHORA
CINCO="2026-11-12T07:00:00Z"          # 5 h
VEINTICINCO="2026-11-11T11:00:00Z"    # 25 h
CUARENTAYOCHO="2026-11-10T12:00:00Z"  # 48 h

@test "T4: la plantilla de inspect trae dueño, entidad y binds en ese orden" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -qF '{{.HostConfig.AutoRemove}}|{{index .Config.Labels "xeon.dueno"}}|{{index .Config.Labels "xeon.entidad"}}|{{range .Mounts}}{{if eq .Type "bind"}}{{.Source}},{{end}}{{end}}' "$STUB_LOG"
}

@test "T4: dueño borrado con entidad derivada: 7 h detiene (dueno-borrado), 5 h conserva" {
  ctr c1 ferias-wt7-app ferias:local "$SIETE" "" "" false "$WT/borrado-7h"
  ctr c2 ferias-wt5-app ferias:local "$CINCO" "" "" false "$WT/borrado-5h"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO ferias-wt7-app dueno-borrado"* ]]
  grep -qx 'docker stop -t 20 ferias-wt7-app' "$STUB_LOG"
  run ! grep -q 'docker stop -t 20 ferias-wt5-app' "$STUB_LOG"
}

@test "T4: dueño en ~/ai-worktrees sin sesión a 7 h: dueno-sin-sesion; con cwd o cmdline vivo se conserva" {
  mkdir -p "$AI/hx-muerto" "$AI/hx-vivo/sub" "$AI/hx-cmd"
  ctr c1 cotiz-muerto-app cotiz:local "$SIETE" "" "" false "$AI/hx-muerto" hefesto
  ctr c2 cotiz-vivo-app cotiz:local "$SIETE" "" "" false "$AI/hx-vivo" hefesto
  ctr c3 cotiz-cmd-app cotiz:local "$SIETE" "" "" false "$AI/hx-cmd" hefesto
  mkdir -p "$PODA_PROC_DIR/401" "$PODA_PROC_DIR/402"
  ln -s "$AI/hx-vivo/sub" "$PODA_PROC_DIR/401/cwd"
  printf 'claude\0-p\0Repo: %s\0' "$AI/hx-cmd" > "$PODA_PROC_DIR/402/cmdline"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO cotiz-muerto-app dueno-sin-sesion"* ]]
  run ! grep -q 'docker stop -t 20 cotiz-vivo-app' "$STUB_LOG"
  run ! grep -q 'docker stop -t 20 cotiz-cmd-app' "$STUB_LOG"
}

@test "T4: worktree de seguridad-graneros (/home/cesar/ai-worktrees/seg-x) con sesión viva y 30 h se conserva" {
  # Ruta literal pedida por el dueño de ci-xeon: no se crea nada en ella; el proceso es un cwd falso.
  ctr c1 seg-redis-x redis:7 "$TREINTA" "" "" false /home/cesar/ai-worktrees/seg-x muni
  mkdir -p "$PODA_PROC_DIR/501"; ln -s /home/cesar/ai-worktrees/seg-x/app "$PODA_PROC_DIR/501/cwd"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"resumen: 0 detenidos"* ]]
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T4: dueño vivo gana a la heurística de nombre y al corte de 24 h (label, bind y compose en subdirectorio)" {
  mkdir -p "$AI/seg-x/app" "$AI/seg-y/storage" "$AI/seg-z/docker"
  ctr c1 seg-redis-x redis:7 "$TREINTA" "" "" false "$AI/seg-x" muni
  ctr c2 seg-redis-y redis:7 "$TREINTA" "" "" false "" "" "/etc/localtime,$AI/seg-y/storage,"
  ctr c3 seg-z-app seg:local "$TREINTA" "$AI/seg-z/docker"
  mkdir -p "$PODA_PROC_DIR/601" "$PODA_PROC_DIR/602" "$PODA_PROC_DIR/603"
  ln -s "$AI/seg-x/app" "$PODA_PROC_DIR/601/cwd"
  printf 'claude\0-p\0Repo: %s\0' "$AI/seg-y" > "$PODA_PROC_DIR/602/cmdline"
  ln -s "$AI/seg-z" "$PODA_PROC_DIR/603/cwd"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T4: control: el mismo worktree de seguridad sin sesión sí se detiene" {
  mkdir -p "$AI/seg-x"
  ctr c1 seg-redis-x redis:7 "$TREINTA" "" "" false "$AI/seg-x" muni
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO seg-redis-x dueno-sin-sesion"* ]]
}

@test "T4: dueño = checkout principal existente sin sesión, 48 h: se conserva aunque el nombre sea de test" {
  mkdir -p "$D/personal/hefesto-cotizador"
  ctr c1 pest-main-db mariadb:11 "$CUARENTAYOCHO" "" "" false "$D/personal/hefesto-cotizador"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T4: sin dueño la heurística de nombre sigue en 24 h: pest de 7 h se conserva, de 25 h se detiene" {
  ctr c1 pest-siete-db mariadb:11 "$SIETE"
  ctr c2 pest-veinticinco-db mariadb:11 "$VEINTICINCO"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO pest-veinticinco-db test-huerfano"* ]]
  run ! grep -q 'docker stop -t 20 pest-siete-db' "$STUB_LOG"
}

@test "T4: xeon.conservar=true con dueño muerto se conserva" {
  ctr c1 ferias-cons-app ferias:local "$TREINTA" "" true false "$WT/borrado-c"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T4: dueño muerto con AutoRemove=true no se detiene: AVISO autoremove" {
  ctr c1 ferias-autorm-app ferias:local "$SIETE" "" "" true "$WT/borrado-a"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"AVISO autoremove ferias-autorm-app dueno-borrado"* ]]
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T4: entidad del label distinta de la derivada o desconocida: se conserva con AVISO; kit se deriva de muni-kit" {
  ctr c1 ferias-ent-app ferias:local "$TREINTA" "$WT/borrado-e" "" false "" hefesto
  ctr c2 ferias-ent2-app ferias:local "$TREINTA" "" "" false "$WT/borrado-f" otra
  ctr c3 kit-wt-app kit:local "$SIETE" "" "" false "$D/muni-kit/.worktrees/borrado-k"
  ctr c4 kit-mal-app kit:local "$SIETE" "" "" false "$D/muni-kit/.worktrees/borrado-m" muni
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"AVISO entidad-incoherente ferias-ent-app"* ]]
  [[ "$output" == *"AVISO entidad-incoherente ferias-ent2-app"* ]]
  [[ "$output" == *"AVISO entidad-incoherente kit-mal-app"* ]]
  [[ "$output" == *"DETENIDO kit-wt-app dueno-borrado"* ]]
  run ! grep -qE 'docker stop -t 20 (ferias-ent-app|ferias-ent2-app|kit-mal-app)$' "$STUB_LOG"
}

@test "T4: dueño muerto de entidad desconocida (~/ai-worktrees sin label) sigue el corte de 24 h" {
  mkdir -p "$AI/seg-w/storage"
  ctr c1 wtai-joven-app wtai:local "$SIETE" "" "" false "$AI/borrado-j"
  ctr c2 wtai-viejo-app wtai:local "$TREINTA" "" "" false "$AI/borrado-v"
  ctr c3 seg-w-app seg:local "$TREINTA" "" "" false "" "" "$AI/seg-w/storage,"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO wtai-viejo-app worktree-borrado"* ]]
  [[ "$output" == *"DETENIDO seg-w-app worktree-sin-sesion"* ]]
  run ! grep -q 'docker stop -t 20 wtai-joven-app' "$STUB_LOG"
}

@test "T4: dueño derivado de un bind a .worktrees equivale al label; un bind fuera de worktrees no da dueño" {
  mkdir -p "$WT/web-x/docker"
  ctr c1 web-graneros-wt-frankenphp fp:local "$SIETE" "" "" false "" "" "/etc/localtime,$WT/web-x/docker/Caddyfile,"
  ctr c2 otra-app otra:local "$SIETE" "" "" false "" "" "/srv/datos,"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO web-graneros-wt-frankenphp dueno-sin-sesion"* ]]
  run ! grep -q 'docker stop -t 20 otra-app' "$STUB_LOG"
}

@test "T4: el label xeon.dueno manda sobre el working_dir de compose" {
  mkdir -p "$AI/hx-vivo2"
  ctr c1 ferias-prec-app ferias:local "$TREINTA" "$WT/borrado-p" "" false "$AI/hx-vivo2" hefesto
  mkdir -p "$PODA_PROC_DIR/701"; ln -s "$AI/hx-vivo2" "$PODA_PROC_DIR/701/cwd"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T4: xeon.dueno inválido (relativo o con ..): se conserva con AVISO dueno-invalido" {
  ctr c1 pest-rel-db mariadb:11 "$TREINTA" "" "" false "relativo/x" muni
  ctr c2 pest-dots-db mariadb:11 "$TREINTA" "" "" false "$WT/../../x" muni
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"AVISO dueno-invalido pest-rel-db"* ]]
  [[ "$output" == *"AVISO dueno-invalido pest-dots-db"* ]]
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T4: PODA_HORAS_DUENO cambia el corte del dueño muerto" {
  ctr c1 ferias-wt-app ferias:local "$CINCO" "" "" false "$WT/borrado-h"
  PODA_HORAS_DUENO=4 run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO ferias-wt-app dueno-borrado"* ]]
}

@test "T4: PODA_HORAS_DUENO inválido (abc, 6;rm, 0): sale 2 sin llamar a docker" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  for v in abc '6;rm' 0; do
    : > "$STUB_LOG"
    PODA_HORAS_DUENO="$v" run --separate-stderr "$SCRIPT" --ejecutar
    [ "$status" -eq 2 ] || { echo "valor '$v': status $status"; return 1; }
    [[ "$stderr" == *"PODA_HORAS_DUENO"* ]]
    [ ! -s "$STUB_LOG" ]
  done
}
```

Qué falla hoy (rojo esperado): plantilla; 7 h detiene; ai-worktrees 7 h; dueño vivo gana (c2 y c3 se detienen hoy);
control; checkout principal (`pest-main-db` se detiene hoy por nombre); AutoRemove con dueño; entidad (c1 se detiene hoy
como `worktree-borrado`); 24 h de entidad desconocida (c2 y c3 se conservan hoy); bind a `.worktrees`; precedencia del
label; dueño inválido (los `pest-*` se detienen hoy); `PODA_HORAS_DUENO`; y la ruta literal de seguridad
(`seg-redis-x` se detiene hoy como `test-huerfano` pese a la sesión viva). Los de 24 h sin dueño y `xeon.conservar`
pasan antes y después: son guardas de regresión. Ojo al escribir asserts: `run ! grep …` pisa `$output`, así que
todo assert sobre `$output` va antes del primer `run ! grep`.

**Verificación:**
- Rojo: `bash $S/verificar.sh poda-6h 4 --rojo 'bats tests/test-podar-contenedores.bats'` sale ≠ 0.
- Verde: `bash $S/verificar.sh poda-6h 4 'bats tests/test-podar-contenedores.bats && shellcheck -S warning podar-contenedores.sh && grep -q PODA_HORAS_DUENO host/usuario/LEEME.md && grep -q xeon.dueno host/usuario/LEEME.md'` sale 0.

## Tarea 5: correcciones de la crítica

Se hace **después** de commitear la Tarea 4. Insumo: `~/Dev/reports/personal/critica-opus-planes-sensibles-20261201.md` §2.
Cubre las objeciones 1 a 9. La 10 (rendimiento) y la 11 (despliegue) quedan en «Fuera de alcance».

**Archivos:** `podar-contenedores.sh`, `tests/test-podar-contenedores.bats` (stub, `ctr()`, `fid()`, las dos líneas de
plantilla de T2 y T4, y tests al final) y `host/usuario/LEEME.md`.

**Diagnóstico** (sobre `1e8658b`; las líneas de la Tarea 4 se mueven, búscalas por nombre):
- `podar-contenedores.sh:61-65`: la lista protegida guarda la línea entera como clave. La lista real
  (`head -5 /home/cesar/Dev/infra/stopped_test_containers.list`) tiene dos líneas de comentario y luego líneas
  `nombre id`, por ejemplo `webauthn-pw-redis 1ee27c2d5c2d2542daaed40890ff8857c2cb73e0107e401b441e034c05bb4872`. Ninguna
  clave casa con un nombre, así que hoy no se protege ninguna de las 36 bases. El test T3 pasa porque su fixture tiene
  una sola columna.
- `:165-167`: `docker inspect` separa campos con `|` y registros con salto de línea. Un salto de línea en un label o en
  la fuente de un bind fabrica un registro completo, con el nombre de otro contenedor y `AutoRemove=false`. Un `|` en
  `working_dir` o en un bind corre los campos (`x|y|false` deja `autoremove=false` en un `--rm`).
- `sesion_viva` compara `cwd == dir` o `dir/*`. Con un dueño `…/hx/` o `…//hx`, el patrón no casa con ningún cwd y el
  contenedor se ve muerto. Un dueño igual a la raíz `…/ai-worktrees` deja vacío el prefijo de `raiz_worktree`.

**Reglas:**

(a) **Lista protegida por el primer campo.** Cada línea se recorta. Se ignoran las vacías y las que empiezan con `#`.
De las demás solo cuenta el primer campo separado por espacios o tabs (`read -r nombre _ <<< "$linea"`). El id que sigue
se ignora. El fallo cerrado de la Tarea 3 no cambia.

(b) **Registros que no se pueden falsificar.**
- Plantilla nueva (literal, una línea; el separador es la unidad `\x1f`, que el template de Go escribe con `{{"\x1f"}}`):

  ```
  {{.Id}}{{"\x1f"}}{{.Name}}{{"\x1f"}}{{.Config.Image}}{{"\x1f"}}{{.State.StartedAt}}{{"\x1f"}}{{index .Config.Labels "com.docker.compose.project.working_dir"}}{{"\x1f"}}{{index .Config.Labels "xeon.conservar"}}{{"\x1f"}}{{.HostConfig.AutoRemove}}{{"\x1f"}}{{index .Config.Labels "xeon.dueno"}}{{"\x1f"}}{{index .Config.Labels "xeon.entidad"}}{{"\x1f"}}{{range .Mounts}}{{if eq .Type "bind"}}{{.Source}},{{end}}{{end}}
  ```
- Cada id de `docker ps -q` tiene que casar con `^[0-9a-f]{12}$`.
- **Primera pasada, solo validación, antes de cualquier `docker stop`.** Cada línea de la salida de inspect tiene que
  cumplir todo esto:
  - tener exactamente 9 separadores `\x1f`. Se cuentan con `${linea//[!$'\x1f']/}` o equivalente; no uses `read -a`,
    que pierde el último campo vacío;
  - su primer campo casa con `^[0-9a-f]{64}$`;
  - sus 12 primeros caracteres son un id de `docker ps -q`;
  - ese id no apareció antes.

  Además, el número de líneas tiene que ser igual al número de ids. Una línea vacía también es un registro malformado.
- Si algo falla: `error "docker inspect: registro malformado (<motivo corto>)"` y `exit 1` sin detener nada. El mensaje
  no incluye el contenido del registro, que lo controla quien lanzó el contenedor.
- Segunda pasada: `IFS=$'\x1f' read -r id nombre imagen inicio dir conservar autoremove dueno_label entidad_label binds`
  y la lógica de siempre. El `docker stop` sigue usando el nombre.
- No se usa `printf "%q"`. El escape de Go no es el de bash, y con el separador nuevo y la validación no hace falta.

(c) **Rutas de dueño normalizadas.** Antes de validar cualquier candidato (label, `working_dir` o bind), se colapsan
las `/` repetidas y se quitan las `/` finales. `D`, `R` y las comparaciones con `PODA_WT_ERE` usan la ruta normalizada.
Una ruta normalizada cuyo último componente es `ai-worktrees`, `.worktrees` o `.wt` (la raíz de los worktrees, sin un
componente siguiente) es inválida. Si viene del label da `AVISO dueno-invalido`; si viene de `working_dir` o de un bind,
ese candidato no cuenta. Los marcadores `/.wt/` de `raiz_worktree` y `dueno_de` ya están en el texto corregido de la
Tarea 4; esta tarea los prueba.

(d) **Las 6 h solo valen para worktrees.** Es el paso 3f corregido de la Tarea 4. Un `D` que no casa con
`PODA_WT_ERE` usa `PODA_HORAS`, aunque no exista y aunque su entidad sea conocida. El motivo sigue siendo
`dueno-borrado`.

(e) **Confirmación de vida por `claude-session.lock`, sin ejecutar git.** La premisa del plan anterior («exige
`git rev-parse`») era falsa. En el paso 3b, un dueño también está vivo si `lock_reciente R` es verdadero:
- solo se lee si `$R/.git` es un archivo regular y no un enlace (`[[ -f … && ! -L … ]]`). Un `.git` directorio, es decir
  un checkout principal, no se mira, porque 3c ya lo conserva;
- primera línea de `$R/.git`: tiene que ser `gitdir: <ruta>`, con `<ruta>` absoluta, válida según la regex de dueño y
  sin componentes `..`. Si no, no se confirma nada;
- `<gitdir>/commondir` es un archivo regular. Su primera línea es una ruta absoluta válida, o exactamente `../..` (lo que
  escribe `git worktree add`), que se resuelve quitando dos componentes de `<gitdir>` con expansión de parámetros, sin
  `realpath`. Cualquier otro valor no confirma nada;
- el candado es `<commondir>/claude-session.lock`, un archivo regular. Cuenta si su antigüedad
  (`PODA_AHORA - $(stat -c %Y -- "$lock")`) es menor que `PODA_HORAS`×3600. Una antigüedad negativa cuenta como reciente.
  La ventana es de 24 h y no de 6: el candado se escribe al empezar la sesión, así que un contenedor de esa sesión es
  siempre más nuevo que el candado. Con una ventana de 6 h, el candado nunca salvaría a nadie. Un candado olvidado
  (`sesion soltar` sin correr) retrasa la poda como mucho hasta el corte viejo de 24 h;
- solo se usan `[[ -f ]]`, `read` y `stat`. **Nunca** se ejecuta `git`. El candado solo puede **conservar**: su
  ausencia, su ilegibilidad o un formato raro no detienen nada que antes se conservara.

(f) **Guardas de regresión** (objeciones 8 y 9): tests nuevos, sin cambios de lógica.

La regla «Ningún valor de label llega a un comando» se amplía con `stat -c %Y --` sobre la ruta ya validada del candado.

**Cambios en el bats** (la excepción autorizada en «Reglas para el constructor»):

1. Reemplazar el comentario del stub y el heredoc del stub de docker por este (el resto de `setup()` no cambia):

```bash
  # Stub de docker. Cada línea de $STUB_CONTENEDORES es lo que imprime la plantilla -f del script, con los
  # campos separados por \x1f (US):
  #   id64 US /nombre US imagen US startedAt US working_dir_compose US xeon.conservar US AutoRemove US xeon.dueno US xeon.entidad US binds
  # binds = fuentes de los mounts tipo bind separadas por coma, con coma final.
  # `docker ps -q` imprime los 12 primeros caracteres del id. Si STUB_INSPECT_RAW apunta a un archivo, inspect
  # lo imprime tal cual (para fabricar salidas maliciosas).
  cat > "$B/docker" <<'EOF'
#!/usr/bin/env bash
echo "docker $*" >> "$STUB_LOG"
S=$'\x1f'
case "$1" in
  ps)
    [[ ${STUB_PS_RC:-0} == 0 ]] || exit "$STUB_PS_RC"
    cut -d"$S" -f1 "$STUB_CONTENEDORES" | cut -c1-12 ;;
  inspect)
    if [[ -n "${STUB_INSPECT_RAW:-}" ]]; then cat "$STUB_INSPECT_RAW"; exit 0; fi
    shift
    [[ "$1" == "-f" ]] && shift 2
    for id in "$@"; do grep "^${id}" "$STUB_CONTENEDORES"; done ;;
  stop)
    nombre="${*: -1}"
    if [[ -n "${STUB_FALLAR:-}" && "$nombre" =~ $STUB_FALLAR ]]; then exit 1; fi ;;
esac
exit 0
EOF
```

2. Reemplazar `ctr()` por este y agregar `fid()` encima. Las llamadas a `ctr` de los tests no cambian:

```bash
# fid ID: id largo (64 hex) determinista para un id corto de test; docker ps -q devuelve sus 12 primeros.
fid() { printf '%s' "$1" | sha256sum | cut -c1-64; }

# ctr ID NOMBRE IMAGEN INICIO [WORKING_DIR] [CONSERVAR] [AUTOREMOVE=false] [DUENO] [ENTIDAD] [BINDS]
ctr() {
  local f=$'\x1f'
  printf '%s\n' "$(fid "$1")$f/$2$f$3$f$4$f${5:-}$f${6:-}$f${7:-false}$f${8:-}$f${9:-}$f${10:-}" >> "$STUB_CONTENEDORES"
}
```

3. En el test «T2: la plantilla de docker inspect pide HostConfig.AutoRemove tras xeon.conservar», la línea `grep -qF`
   pasa a:

```bash
  grep -qF '{{index .Config.Labels "xeon.conservar"}}{{"\x1f"}}{{.HostConfig.AutoRemove}}' "$STUB_LOG"
```

4. En el test «T4: la plantilla de inspect trae dueño, entidad y binds en ese orden», la línea `grep -qF` pasa a:

```bash
  grep -qF '{{.HostConfig.AutoRemove}}{{"\x1f"}}{{index .Config.Labels "xeon.dueno"}}{{"\x1f"}}{{index .Config.Labels "xeon.entidad"}}{{"\x1f"}}{{range .Mounts}}{{if eq .Type "bind"}}{{.Source}},{{end}}{{end}}' "$STUB_LOG"
```

**Tests de aceptación (agregar al final, tal cual):**

```bash
# --- Tarea 5: correcciones de la crítica (1-dic) ---

@test "T5a: la lista protegida en formato real «nombre id» protege por el primer campo" {
  L="$BATS_TEST_TMPDIR/real.list"
  printf '%s\n' \
    '# Bases de prueba detenidas a propósito el 2026-11-25 (docker stop). xeon-limpieza.sh no las borra.' \
    '# Formato: nombre id. Reactivar: docker start <nombre>.' \
    'pest-proteg-db 1ee27c2d5c2d2542daaed40890ff8857c2cb73e0107e401b441e034c05bb4872' \
    '' \
    $'  redis-proteg\t5ce9e494ef5d05300042db16660afe02c3f51d3cfa89c188cbd0343b1344ac03  ' \
    '   ' \
    '# pest-comentado-db 2e8143fa822dce73064643bb2d0aa5741b70ec57c30e6ba7a27720b3ade9062f' > "$L"
  ctr c1 pest-proteg-db mariadb:11 "$VIEJO"
  ctr c2 redis-proteg redis:7 "$VIEJO"
  ctr c3 pest-comentado-db mariadb:11 "$VIEJO"
  PODA_LISTA_CONSERVAR="$L" run "$SCRIPT" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'docker stop -t 20 pest-proteg-db' "$STUB_LOG"
  run ! grep -q 'docker stop -t 20 redis-proteg' "$STUB_LOG"
  grep -qx 'docker stop -t 20 pest-comentado-db' "$STUB_LOG"
}

@test "T5b: la plantilla de inspect empieza por el id y separa con \\x1f, sin |" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -qF '{{.Id}}{{"\x1f"}}{{.Name}}{{"\x1f"}}{{.Config.Image}}{{"\x1f"}}{{.State.StartedAt}}{{"\x1f"}}{{index .Config.Labels "com.docker.compose.project.working_dir"}}{{"\x1f"}}{{index .Config.Labels "xeon.conservar"}}{{"\x1f"}}{{.HostConfig.AutoRemove}}{{"\x1f"}}{{index .Config.Labels "xeon.dueno"}}{{"\x1f"}}{{index .Config.Labels "xeon.entidad"}}{{"\x1f"}}{{range .Mounts}}{{if eq .Type "bind"}}{{.Source}},{{end}}{{end}}' "$STUB_LOG"
  run ! grep -qF '}}|{{' "$STUB_LOG"
}

@test "T5b: un label con salto de línea que fabrica el registro de otro contenedor: sale 1 sin ningún docker stop" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  ctr c2 plane-db postgres:16 "$NUEVO"
  local f=$'\x1f' i1 i2
  i1="$(fid c1)"; i2="$(fid c2)"
  # xeon.dueno de c1 = "x US muni US \n <registro falso de plane-db, viejo, con dir borrado y AutoRemove=false>".
  # Las dos primeras líneas tienen la forma correcta; solo el id repetido y la cuenta lo delatan.
  {
    printf '%s\n' "$i1$f/pest-a-db${f}mariadb:11$f$VIEJO$f$f${f}false${f}x${f}muni$f"
    printf '%s\n' "$i2$f/plane-db${f}postgres:16$f$VIEJO$f/no/existe$f${f}false$f$f$f"
    printf '%s\n' "$i2$f/plane-db${f}postgres:16$f$NUEVO$f$f${f}false$f$f$f"
  } > "$BATS_TEST_TMPDIR/raw.txt"
  STUB_INSPECT_RAW="$BATS_TEST_TMPDIR/raw.txt" run --separate-stderr "$SCRIPT" --ejecutar
  [ "$status" -eq 1 ] || { echo "status $status: $output $stderr"; return 1; }
  [[ "$stderr" == *"registro malformado"* ]]
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T5b: un registro con un id que docker ps no listó: sale 1 sin ningún docker stop, aunque la cuenta cuadre" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  ctr c2 plane-db postgres:16 "$NUEVO"
  local f=$'\x1f' i1 falso
  i1="$(fid c1)"; falso="$(printf 'e%.0s' {1..64})"
  {
    printf '%s\n' "$i1$f/pest-a-db${f}mariadb:11$f$VIEJO$f$f${f}false${f}x${f}muni$f"
    printf '%s\n' "$falso$f/plane-db${f}postgres:16$f$VIEJO$f/no/existe$f${f}false$f$f$f"
  } > "$BATS_TEST_TMPDIR/raw.txt"
  STUB_INSPECT_RAW="$BATS_TEST_TMPDIR/raw.txt" run --separate-stderr "$SCRIPT" --ejecutar
  [ "$status" -eq 1 ] || { echo "status $status: $output $stderr"; return 1; }
  [[ "$stderr" == *"registro malformado"* ]]
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T5b: un | en working_dir o en un bind no corre campos: el --rm no se detiene y el resto se lee bien" {
  ctr c1 ferias-pipe-app ferias:local "$VIEJO" "$WT/borrado|x|false" "" true
  ctr c2 pest-pipe-db mariadb:11 "$VIEJO" "" "" false "" "" "/srv/a|false|b,"
  run "$SCRIPT" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO pest-pipe-db test-huerfano"* ]]
  run ! grep -q 'docker stop -t 20 ferias-pipe-app' "$STUB_LOG"
}

@test "T5c: dueño con / final o con // se normaliza y su sesión viva lo conserva" {
  mkdir -p "$AI/hx-barra" "$AI/hx-doble/sub"
  ctr c1 cotiz-barra-app cotiz:local "$SIETE" "" "" false "$AI/hx-barra/" hefesto
  ctr c2 cotiz-doble-app cotiz:local "$SIETE" "" "" false "$BATS_TEST_TMPDIR/home//ai-worktrees//hx-doble//" hefesto
  mkdir -p "$PODA_PROC_DIR/801" "$PODA_PROC_DIR/802"
  printf 'claude\0-p\0Repo: %s\0' "$AI/hx-barra" > "$PODA_PROC_DIR/801/cmdline"
  ln -s "$AI/hx-doble/sub" "$PODA_PROC_DIR/802/cwd"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T5c: un dueño que es la raíz de los worktrees (ai-worktrees, .worktrees, .wt) es inválido" {
  ctr c1 pest-raiz-ai-db mariadb:11 "$TREINTA" "" "" false "$AI/" muni
  ctr c2 pest-raiz-wt-db mariadb:11 "$TREINTA" "" "" false "$WT" muni
  ctr c3 pest-raiz-dotwt-db mariadb:11 "$TREINTA" "" "" false "$D/muni/x/.wt//" muni
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"AVISO dueno-invalido pest-raiz-ai-db"* ]]
  [[ "$output" == *"AVISO dueno-invalido pest-raiz-wt-db"* ]]
  [[ "$output" == *"AVISO dueno-invalido pest-raiz-dotwt-db"* ]]
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T5c: worktrees en .wt: compose en subdirectorio y bind reconocen la raíz y su sesión" {
  mkdir -p "$D/personal/repo/.wt/foo/docker" "$D/personal/repo2/.wt/bar/storage" "$D/personal/repo3/.wt/baz/docker"
  ctr c1 wt-foo-app foo:local "$SIETE" "$D/personal/repo/.wt/foo/docker"
  ctr c2 wt-bar-app bar:local "$SIETE" "" "" false "" "" "/etc/localtime,$D/personal/repo2/.wt/bar/storage,"
  ctr c3 wt-baz-app baz:local "$SIETE" "$D/personal/repo3/.wt/baz/docker"
  mkdir -p "$PODA_PROC_DIR/901" "$PODA_PROC_DIR/902"
  ln -s "$D/personal/repo/.wt/foo" "$PODA_PROC_DIR/901/cwd"
  printf 'claude\0-p\0Repo: %s\0' "$D/personal/repo2/.wt/bar" > "$PODA_PROC_DIR/902/cmdline"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO wt-baz-app dueno-sin-sesion"* ]]
  run ! grep -qE 'docker stop -t 20 (wt-foo-app|wt-bar-app)$' "$STUB_LOG"
}

@test "T5d: checkout principal renombrado (dueño inexistente que no es worktree): 7 h se conserva, 25 h dueno-borrado" {
  ctr c1 pest-renom7-db mariadb:11 "$SIETE" "" "" false "$D/personal/renombrado"
  ctr c2 pest-renom25-db mariadb:11 "$VEINTICINCO" "" "" false "$D/personal/renombrado"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO pest-renom25-db dueno-borrado"* ]]
  run ! grep -q 'docker stop -t 20 pest-renom7-db' "$STUB_LOG"
}

@test "T5e: claude-session.lock reciente en el common dir confirma vivo, sin ejecutar git" {
  printf '#!/usr/bin/env bash\necho "git $*" >> "$STUB_LOG"\nexit 0\n' > "$B/git"; chmod +x "$B/git"
  C="$D/personal/repo-lk/.git"
  mkdir -p "$AI/lk-a" "$C/worktrees/lk-a"
  printf 'gitdir: %s\n' "$C/worktrees/lk-a" > "$AI/lk-a/.git"
  printf '../..\n' > "$C/worktrees/lk-a/commondir"
  printf 'quien=claude rama=feature/x\n' > "$C/claude-session.lock"
  touch -d "@$((AHORA - 3600))" "$C/claude-session.lock"
  ctr c1 cotiz-lk-app cotiz:local "$SIETE" "" "" false "$AI/lk-a" hefesto
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'docker stop' "$STUB_LOG"
  run ! grep -q '^git ' "$STUB_LOG"
}

@test "T5e: candado viejo (30 h), gitdir relativo o raro y commondir ausente no confirman nada" {
  printf '#!/usr/bin/env bash\necho "git $*" >> "$STUB_LOG"\nexit 0\n' > "$B/git"; chmod +x "$B/git"
  C="$D/personal/repo-lk/.git"; C2="$D/personal/repo-lk2/.git"
  mkdir -p "$AI/lk-viejo" "$AI/lk-rel" "$AI/lk-raro" "$AI/lk-sin" \
    "$C/worktrees/lk-viejo" "$C2/worktrees/lk-rel" "$C2/worktrees/lk raro;x" "$C2/worktrees/lk-sin"
  # lk-viejo: todo bien formado, pero el candado tiene 30 h.
  printf 'gitdir: %s\n' "$C/worktrees/lk-viejo" > "$AI/lk-viejo/.git"
  printf '../..\n' > "$C/worktrees/lk-viejo/commondir"
  : > "$C/claude-session.lock"; touch -d "@$((AHORA - 30 * 3600))" "$C/claude-session.lock"
  # El resto apunta a C2, que tiene un candado reciente: ninguno debe llegar a leerlo.
  printf 'gitdir: ../../Dev/personal/repo-lk2/.git/worktrees/lk-rel\n' > "$AI/lk-rel/.git"
  printf '../..\n' > "$C2/worktrees/lk-rel/commondir"
  printf 'gitdir: %s\n' "$C2/worktrees/lk raro;x" > "$AI/lk-raro/.git"
  printf '../..\n' > "$C2/worktrees/lk raro;x/commondir"
  printf 'gitdir: %s\n' "$C2/worktrees/lk-sin" > "$AI/lk-sin/.git"
  : > "$C2/claude-session.lock"; touch -d "@$((AHORA - 3600))" "$C2/claude-session.lock"
  ctr c1 cotiz-viejo-app cotiz:local "$SIETE" "" "" false "$AI/lk-viejo" hefesto
  ctr c2 cotiz-rel-app cotiz:local "$SIETE" "" "" false "$AI/lk-rel" hefesto
  ctr c3 cotiz-raro-app cotiz:local "$SIETE" "" "" false "$AI/lk-raro" hefesto
  ctr c4 cotiz-sin-app cotiz:local "$SIETE" "" "" false "$AI/lk-sin" hefesto
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO cotiz-viejo-app dueno-sin-sesion"* ]]
  [[ "$output" == *"DETENIDO cotiz-rel-app dueno-sin-sesion"* ]]
  [[ "$output" == *"DETENIDO cotiz-raro-app dueno-sin-sesion"* ]]
  [[ "$output" == *"DETENIDO cotiz-sin-app dueno-sin-sesion"* ]]
  run ! grep -q '^git ' "$STUB_LOG"
}

@test "T5f: guarda: entidad conocida con checkout principal existente a 48 h se conserva" {
  mkdir -p "$D/personal/hefesto-pos"
  ctr c1 pest-pos-db mariadb:11 "$CUARENTAYOCHO" "" "" false "$D/personal/hefesto-pos" hefesto
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T5f: guarda: dueño vivo con nombre de test y sin entidad, a 48 h, se conserva" {
  mkdir -p "$AI/sin-ent-vivo"
  ctr c1 pest-vivo-db mariadb:11 "$CUARENTAYOCHO" "" "" false "$AI/sin-ent-vivo"
  mkdir -p "$PODA_PROC_DIR/911"; ln -s "$AI/sin-ent-vivo" "$PODA_PROC_DIR/911/cwd"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T5f: ruta de seguridad bajo ~/ai-worktrees con HOME falso (camino de producción), sesión viva, 30 h y muni: se conserva" {
  ctr c1 seg-redis-x redis:7 "$TREINTA" "" "" false "$AI/seg-x" muni
  mkdir -p "$PODA_PROC_DIR/921"; ln -s "$AI/seg-x/app" "$PODA_PROC_DIR/921/cwd"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"resumen: 0 detenidos"* ]]
  run ! grep -q 'docker stop' "$STUB_LOG"
}
```

Notas para escribir los asserts: `run ! grep …` pisa `$output`, así que todo assert sobre `$output` va antes del primer
`run ! grep`. `B`, `D`, `AI` y `WT` vienen de `setup()`; `TREINTA`, `SIETE`, `VEINTICINCO` y `CUARENTAYOCHO`, de las
secciones T1 y T4. El stub de `git` de T5e solo existe para probar que no se llama; el script no debe invocarlo nunca.

Qué falla hoy (rojo esperado, con el stub y `ctr()` nuevos y el script de la Tarea 4): **todos** los tests que corren el
script, porque el `read` con `|` no entiende el formato `\x1f` (igual que en la Tarea 2: se ponen verdes con el script
nuevo, sin tocar los tests). Además, ya con el separador nuevo: T5a (`pest-proteg-db` y `redis-proteg` se detienen por
la clave de línea entera), los dos de registro falso (hoy se detiene `pest-a-db` y el registro falso de `plane-db`),
T5c (doble barra, raíz inválida y `.wt` si la Tarea 4 usó el texto viejo), T5d si la Tarea 4 usó el texto viejo, y
T5e (sin candado, `cotiz-lk-app` se detiene). T5f son guardas: pasan antes y después.

Estos tests no se ejecutaron al escribir el plan: el editor del plan no tenía permiso para correr nada fuera de los
dos archivos de plan. Si un test resulta imposible de satisfacer tal como está escrito, no lo cambies: escribe
`bloqueo.md` con la salida real.

**LEEME:** documentar el formato `nombre id` de la lista (cuenta el primer campo), el fallo cerrado ante un registro
malformado (salida 1, sin detener nada), la normalización de rutas de dueño, la regla «6 h solo para worktrees» y la
confirmación por `claude-session.lock` (solo conserva; ventana `PODA_HORAS`; nunca ejecuta git).

**Verificación:**
- Rojo (stub, `ctr()`, las dos líneas de plantilla y los tests nuevos, antes de tocar el script): `bash $S/verificar.sh poda-6h 5 --rojo 'bats tests/test-podar-contenedores.bats'` sale ≠ 0.
- Verde: `bash $S/verificar.sh poda-6h 5 'bats tests/test-podar-contenedores.bats && shellcheck -S warning podar-contenedores.sh && grep -q claude-session.lock host/usuario/LEEME.md && grep -q "nombre id" host/usuario/LEEME.md'` sale 0.

## Verificación final

- `bash $S/verificar.sh poda-6h final '~/bin/carga-segura poda-bats -- bats tests/'`
- `bash $S/verificar.sh poda-6h final 'shellcheck -S warning podar-contenedores.sh'`
- `bash $S/verificar.sh poda-6h final '~/bin/carga-segura poda-rtf -- red-team-fuzzer .'`
- `bash $S/verificar.sh poda-6h final '~/bin/carga-segura poda-upd -- universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh poda-6h final 'git diff --name-only origin/main...HEAD | grep -vE "^(podar-contenedores\.sh|tests/test-podar-contenedores\.bats|host/usuario/(LEEME\.md|[^/]*podar[^/]*)|\.superpowers/minimax/poda-6h/.*)$" | (! grep .)'`: sale 0 solo si no hay rutas fuera de alcance.

## Fuera de alcance

- Desplegar a `~/bin` (`install -m 755 podar-contenedores.sh ~/bin/`), copiar unidades a `~/.config/systemd/user`, y
  correr `--seco`/`--ejecutar` contra el docker real. Lo hace el arquitecto o César tras el merge, primero en seco. **La
  salida de esa primera corrida en seco, con sus líneas `AVISO`, la revisa el arquitecto antes de habilitar el timer**:
  la Tarea 1 empieza a detener stacks de `~/ai-worktrees` que hoy sobreviven, y César abre URLs del Xeon por el reenvío
  de puertos de VS Code.
- Un `seg-redis-*` (o cualquier contenedor) lanzado con `docker run` sin label `xeon.dueno`, sin compose y sin bind a
  un worktree sigue sin dueño y cae por nombre a las 24 h aunque haya una sesión viva en su worktree. Se arregla
  inyectando `xeon.dueno` (punto siguiente), no en este plan.
- Rendimiento de `sesion_viva` (recorre `/proc` por cada contenedor y por `D` y `R`): una sola instantánea de cwd y
  cmdline al comienzo es una mejora opcional para otra tarea.
- `xeon-prioridad-ci.service`/`.timer`: tiene su propia copia de la regex de nombres de test. **Seguimiento:** unificar
  el criterio (o que llame al podador en un modo de solo listar) en una tarea aparte. No se porta ni se toca acá.
- Inyectar los labels `xeon.dueno`/`xeon.entidad` en `docker-compose.worktree.yml`, `test-aislado.sh`, la plantilla del
  scaffold u otros repos, y el helper `xdocker`. Mientras tanto, los contenedores de `~/ai-worktrees` sin label tienen
  entidad desconocida y siguen el corte de 24 h.
- Otras señales de vida además de `claude-session.lock` (Tarea 5), como el mtime de `<gitdir>/index` o `HEAD`. La
  premisa anterior («el candado exige `git rev-parse`») era falsa: la Tarea 5 lo lee sin git.
- Mounts tmpfs y volúmenes anónimos (sin `--rm`): el insumo los marca como riesgo de pérdida de datos. Esta tarea solo
  cubre `AutoRemove`.
- `despachador.sh`, `config.sh`, `lanzar-vm*`, `instalar-host.sh`, `xeon-limpieza.sh` y la lista protegida misma (no se
  edita).

PLAN_LISTO
