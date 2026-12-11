# Plan poda-6h-r2: terminar las Tareas 4 y 5 del plan sellado `poda-6h` (dueño, entidad, 6 h y correcciones de la crítica)

Worktree `/home/cesar/ai-worktrees/ci-xeon-poda-6h`, rama `feature/poda-6h-dueno`, 5 commits sobre `origin/main` 5f24317
(0 detrás, medido hoy 10-dic con `git rev-list --left-right --count origin/main...HEAD` → `0 5`). ci-xeon **no tiene
`develop`**: el PR va a `main` (como #39-#43) y lo abre el arquitecto, no el constructor. Entidad: personal (infra del Xeon).

Este plan **no reescribe** `poda-6h` (sellado, 55 KB): lo continúa con slug nuevo. Equivalencias de numeración:
**Tarea 1 de este plan = Tarea 4 de `poda-6h`; Tarea 2 de este plan = Tarea 5 de `poda-6h`.** Los textos de esas dos
tareas se transcriben casi literales; dentro de ellos, «Tarea 4»/«Tarea 5»/«T4»/«T5» siguen nombrando las tareas
originales (y los prefijos de los nombres de test). «Tarea 1/2/3» del original son trabajo ya commiteado.

## Datos de cliente: no

## Diagnóstico

Medido hoy (10-dic) en el worktree.

- `git log --oneline origin/main..HEAD`: `d3b2772` (porta el podador), `1b6ca8f` (Tarea 1 original, `PODA_WT_ERE` cubre
  `~/ai-worktrees`), `5be3f1e` (Tarea 2 original, AutoRemove), `1e8658b` (Tarea 3 original, `PODA_LISTA_CONSERVAR`),
  `90caf2c` (plan). Las tres tareas tienen su verde en `.superpowers/minimax/poda-6h/verificacion.txt`.
- `git status --short`: ` M tests/test-podar-contenedores.bats` (+180 líneas, **sin commitear**). Es exactamente lo que
  pide la Tarea 4 original para el bats: comparé con `diff` el bloque de tests del plan (`poda-6h/plan.md:361-534`) contra
  las líneas agregadas: idénticas. Además agrega en `setup()` las líneas `D=…` y `AI=…`
  (`tests/test-podar-contenedores.bats:23-24`) y el helper `con_dueno` (`:55-56`). Los tests nuevos van de `:315` a `:488`.
- El último bloque de `poda-6h/verificacion.txt` es `### VERIFICAR fin tarea=4 rojo=1 exit=1`: el rojo de la Tarea 4 quedó
  registrado (1..44; en rojo los tests 28-34 y 37-44; pasan 35 «sin dueño 24 h» y 36 «xeon.conservar», que son guardas
  de regresión). No hay bloque abierto. No hay ningún cambio en `podar-contenedores.sh` desde `1e8658b`: la
  implementación de la Tarea 4 no empezó. La Tarea 5 tampoco.
- `podar-contenedores.sh` hoy (202 líneas):
  - `:23` `PODA_HORAS` (defecto 24); `:36` `PODA_LISTA_CONSERVAR`; `:37` `PODA_WT_ERE` =
    `(/\.worktrees/|/\.wt/|^/tmp/ai-worktrees/|^${HOME:-/nonexistent}/ai-worktrees/)`.
  - `:50-51` validan `PODA_HORAS` y `PODA_AHORA` antes de docker: ahí van las validaciones nuevas (`PODA_HORAS_DUENO`).
  - `:53-67` carga de la lista protegida: `:65` guarda **la línea entera** como clave (`PROTEGIDOS["$linea"]=1`), por eso
    la lista real `nombre id` no protege a nadie (objeción de la Tarea 2 de este plan, regla (a)).
  - `:88-105` `sesion_viva DIR` (cwd y cmdline desde `PODA_PROC_DIR`): se reutiliza tal cual.
  - `:107-143` comentario y función `clasificar NOMBRE IMAGEN INICIO DIR CONSERVAR` (la función empieza en `:110`): conservados (`:113-116`), edad (`:118-120`),
    `working_dir` (`:122-132`), nombre (`:134-141`). No hay noción de dueño. Se reemplaza por el orden de la Tarea 1.
  - `:165` plantilla de `docker inspect -f` con 6 campos separados por `|`; `:167` `IFS='|' read -r nombre imagen inicio
    dir conservar autoremove _resto`; `:174-177` regla AutoRemove (se conserva para todo motivo real).
- No hay `.github/workflows` en el repo y la API de GitHub no muestra check-runs en `main` (`total_count 0`): **no hay
  CI en GitHub**. La verificación final es local (bats + shellcheck + escáneres).
- El podador desplegado (`~/bin/podar-contenedores.sh`, timer `xeon-podar-contenedores.timer`) está vivo en el host y
  **no se toca**: este plan solo cambia el repo.

Revisiones anteriores: `poda-6h` no tiene `revision-*.md` (nunca llegó a `revisar`). No hay objeciones CAMBIOS que
arrastrar. Las objeciones de la crítica de Opus del 1-dic (`~/Dev/reports/personal/critica-opus-planes-sensibles-20261201.md`
§2) ya están incorporadas al texto de la Tarea 1 (marcadores `/.wt/`, paso 3f) y en la Tarea 2 (objeciones 1-9).

## Crítica ronda 5 (Opus, 10-dic, ronda extra autorizada por César): objeciones aplicadas, sin sellar

1. Conteo de 9 separadores sin test: T5b nuevo con un registro de 10 separadores, id válido y cuenta cuadrada.
2. Guardas sin test: T5b de línea vacía en medio; `lk-gl` (`.git` enlace) y `lk-hl` (HEAD enlace) en el T5e de enlaces;
   `lk-abs` (`commondir` absoluto) en el T5e positivo.
3. `read` sin tope: regla (e) con `read -r -n 4096` y corte del candado a 16 líneas.
4. `PODA_HORAS_DUENO` enorme: regex `^[1-9][0-9]{0,4}$` y T5g nuevo (el T4 del árbol no se toca).
5. Guarda estática eludible: regla del constructor contra git indirecto, comentarios al final de línea y la palabra `git` en mensajes.

Las objeciones 1 y 4 son de seguridad: el plan queda BLOQUEADO hasta otra ronda de crítica (no se fuerza el sello).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un script bash de ~250 líneas con una cadena fija de reglas en
  `clasificar()`; una Chain of Responsibility o un Strategy en bash agregaría indirección sin un segundo consumidor. Se
  agregan funciones pequeñas (`dueno_de`, `raiz_worktree`, `entidad_de_ruta`, `normalizar_ruta`, `lock_reciente`) y el
  orden de reglas explícito.

## Reglas para el constructor

- Trabaja solo en este worktree. Slug `poda-6h-r2`, `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
  Toda evidencia se registra con `bash $S/verificar.sh poda-6h-r2 <1|2|final> [--rojo] '<cmd>'`, desde la raíz del
  worktree (usa `env -C /home/cesar/ai-worktrees/ci-xeon-poda-6h bash $S/verificar.sh …`; un hook bloquea `cd`).
- TDD: primero el `--rojo` de la tarea, luego el código, luego el verde. **Semántica única del rojo:** `verificar.sh … --rojo`
  sale 0 cuando el comando falla (`verificar.sh:181-184`), y en `verificacion.txt` queda `exit=` distinto de 0. Si sale 1, el
  test no está en rojo: para y escribe `bloqueo.md`.
- **Toda invocación de `verificar.sh` termina en `< /dev/null`** (un stub `sudo` de otra suite espera EOF y dejaría un
  bloque abierto) y van **una por vez, en serie**: nunca en segundo plano ni en paralelo (salida 75 o bloque cortado,
  que obliga a un slug r3).
- Solo puedes tocar: `podar-contenedores.sh`, `tests/test-podar-contenedores.bats`, `host/usuario/*podar*` y
  `host/usuario/LEEME.md`. Nada más. En particular, prohibido tocar `despachador.sh`, `config.sh`, `lanzar-vm*`,
  `instalar-host.sh`, `guest/`, otros tests, el plan sellado `poda-6h` y cualquier unidad que pida sudo.
- En el bats solo puedes: commitear tal cual los cambios de la Tarea 4 que ya están en el working tree (Tarea 1), y en la
  Tarea 2 reemplazar el stub de docker y `ctr()`, agregar `fid()`, cambiar la línea `grep -qF` de los dos tests de
  plantilla (T2 y T4) por el literal nuevo y agregar los tests T5 al final. Prohibido borrar, debilitar o cambiar
  cualquier otro assert.
- Commit por tarea con `git commit --only -- <rutas>` y el mensaje literal dado, en español, sin atribución a IA ni
  `Co-Authored-By`, sin `--no-verify`, sin variables `*_OMITIR`, sin `SKIP_PREPUSH`. Prohibido push y PR.
- Lo pesado va por `~/bin/carga-segura <nombre> -- <cmd>`. Prohibido subir `CARGA_MAX*` en cualquier forma. Un bats
  suelto es liviano.
- Prohibido instalar en `~/bin`, copiar unidades a `~/.config/systemd/user`, `systemctl`, y correr el script con
  `--ejecutar` o `--seco` fuera de bats. **Prohibido ejecutar docker real en cualquier forma, incluido `docker inspect` y
  `docker ps`** (no hay `## Docker permitido`). Los tests usan solo el stub de docker del bats.
- Prohibido inspeccionar procesos ajenos (`/proc/*/environ`, `ps e`), leer `.env`, `~/.config/ci-xeon/*.env` o
  credenciales, y editar `verificacion.txt` a mano (solo lo escribe `verificar.sh`). Prohibido `git reset --hard`,
  force-push, borrar ramas o worktrees.
- El script no llama a `git` sobre rutas de dueño (git en repos ajenos puede ejecutar su `core.fsmonitor`). Ningún valor
  de label llega a un comando: solo se comparan como cadenas o se usan como rutas en `[[ -d ]]`, `[[ -f ]]`, `readlink`,
  `read` y `stat -c %Y --` sobre la ruta ya validada del candado.
- **git, nunca** (crítica ronda 5, objeción 5): el test estático T5e complementa al stub de `git` en `PATH`, no lo
  reemplaza. Prohibido invocar git de cualquier forma, aunque el test no la vea: por variable (`"$G" …`), con
  `command -p git`, `env git`, `exec git` o por ruta absoluta. En `podar-contenedores.sh` no pongas comentarios al final
  de una línea de código (solo líneas enteras de comentario) y no uses la palabra `git` en mensajes ni en cadenas: la
  guarda estática solo descarta las líneas que son enteras de comentario.
- Si un test resulta contradictorio o imposible de satisfacer tal como está escrito, **no lo cambies**: para y escribe
  `.superpowers/minimax/poda-6h-r2/bloqueo.md` con la salida real y el motivo.

## Tarea 1: dueño, entidad y corte de 6 h solo para dueño muerto (Tarea 4 de `poda-6h`)

**Estado de partida:** los cambios del bats de esta tarea (`setup()`, `con_dueno` y los 17 tests `T4:`) ya están escritos
en el working tree, sin commitear, y coinciden literalmente con el texto de abajo. **No los reescribas.**

**Pasos:**
1. Comprueba `git -C /home/cesar/ai-worktrees/ci-xeon-poda-6h status --short` → solo ` M tests/test-podar-contenedores.bats`
   y `?? .superpowers/minimax/poda-6h-r2/` (o archivos dentro de ese directorio). Si hay cualquier otra cosa, para y
   escribe `bloqueo.md`.
2. Rojo en el slug nuevo: `bash $S/verificar.sh poda-6h-r2 1 --rojo 'bats tests/test-podar-contenedores.bats' < /dev/null` sale 0
   (los tests T4 fallan con el script de `1e8658b`).
3. Commit de los tests en rojo: `git commit --only -m "test(poda): dueño, entidad y corte de 6 h para dueño muerto, en rojo" -- tests/test-podar-contenedores.bats`.
4. Implementa en `podar-contenedores.sh` lo especificado abajo (variables, funciones, orden de `clasificar`, plantilla
   de 9 campos con `|`, bucle con `AVISO`) **con el texto corregido**: marcadores `/.wt/` incluidos y el corte de 6 h del
   paso 3f solo para `D` que casa con `PODA_WT_ERE`. Documenta en `host/usuario/LEEME.md`.
5. Verde (comando de **Verificación** de abajo).
6. Commit: `git commit --only -m "feat(poda): dueño por label, compose o bind, entidad y corte de 6 h solo para el worktree muerto" -- podar-contenedores.sh host/usuario/LEEME.md`.

**Tests de aceptación:** los 17 tests `T4:` de abajo. Rojos hoy: 28-34 y 37-44 (numeración de bats). Regresión: 1-27, 35 y 36.

**Archivos:** `podar-contenedores.sh`, el bats (`setup()`, helper `con_dueno` y tests al final) y `host/usuario/LEEME.md`.

**Plantilla final de `docker inspect -f` (literal, una sola línea):**

```
{{.Name}}|{{.Config.Image}}|{{.State.StartedAt}}|{{index .Config.Labels "com.docker.compose.project.working_dir"}}|{{index .Config.Labels "xeon.conservar"}}|{{.HostConfig.AutoRemove}}|{{index .Config.Labels "xeon.dueno"}}|{{index .Config.Labels "xeon.entidad"}}|{{range .Mounts}}{{if eq .Type "bind"}}{{.Source}},{{end}}{{end}}
```

`read -r nombre imagen inicio dir conservar autoremove dueno_label entidad_label binds`.

**Variables nuevas** (validadas junto a `podar-contenedores.sh:50-51`, antes de la lista y de docker):
- `PODA_HORAS_DUENO="${PODA_HORAS_DUENO:-6}"`: debe casar con `^[1-9][0-9]{0,4}$` (como máximo 99999 h; un valor mayor desborda `corte*3600` y, si queda negativo, detendría todo dueño muerto en el acto; crítica ronda 5, objeción 4). Si no, `error "PODA_HORAS_DUENO inválido: …"`
  y `exit 2`. `0` también es inválido: un corte de 0 h detendría lo recién lanzado.
- `PODA_DEV_DIR="${PODA_DEV_DIR:-/home/cesar/Dev}"`: raíz para derivar la entidad (los tests la apuntan al tmp).

**Funciones:**
- `raiz_worktree RUTA`: si RUTA contiene uno de los marcadores de worktree — `/.worktrees/`, `/.wt/`, o empieza con
  `/tmp/ai-worktrees/` o con `$HOME/ai-worktrees/` (los mismos que `PODA_WT_ERE` en `podar-contenedores.sh:37`; un
  `ai-worktrees` fuera de HOME y de `/tmp` **no** es marcador, como exige el test T1 «un ai-worktrees fuera de HOME y de
  /tmp no cuenta como worktree») —, imprime el prefijo hasta el primer componente que sigue a la primera aparición del marcador
  (`/x/.worktrees/web-a/docker/f` → `/x/.worktrees/web-a`). Si no, imprime RUTA.
- `dueno_de`: en este orden: `xeon.dueno`, luego `working_dir` de compose, luego la primera fuente de `binds` (separadas
  por coma, vacías ignoradas) que contenga uno de esos marcadores **y además case con `PODA_WT_ERE`**, reducida con `raiz_worktree`. Si no encuentra
  ninguna, no hay dueño.
- Validez de una ruta de dueño: debe casar con `^/[A-Za-z0-9_.@+/-]+$` y no tener un componente `..` **ni `.`** (un
  `/./` haría que ni `D` ni `R` casen con el cwd de la sesión viva). Si
  `xeon.dueno` existe y es inválido, el contenedor se conserva con `AVISO dueno-invalido <nombre>`. Un `working_dir`
  o un bind inválido se trata como "sin ese candidato".
- `entidad_de_ruta RUTA`: `kit` si la ruta contiene `muni-kit`, evaluado primero; `muni` si es `$PODA_DEV_DIR/muni` o
  empieza con `$PODA_DEV_DIR/muni/`; `hefesto` si es `$PODA_DEV_DIR/personal` o empieza con `$PODA_DEV_DIR/personal/`;
  vacío en otro caso. `~/ai-worktrees` mezcla entidades, así que da vacío.

**Orden de `clasificar` (reemplaza el comentario y la función `clasificar()`, `podar-contenedores.sh:107-143`; no tocar
`sesion_viva` ni `linea_menciona_dir`. El bucle principal, `podar-contenedores.sh:164-191` —plantilla, `read`, líneas
`AVISO`—, también cambia, como dice «Bucle principal»; las salidas de texto siguen siendo el motivo, o `AVISO:<tipo>`):**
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
4. Sin dueño: regla vieja sin cambios (`PODA_HORAS`, nombre de test y nombre autogenerado). Si el `working_dir` no pasó
   la validación de ruta de dueño, en este paso `dir` se trata como **vacío**: solo aplica la heurística de nombre, y
   ningún valor inválido llega a `[[ -d ]]`.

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
- Rojo: `bash $S/verificar.sh poda-6h-r2 1 --rojo 'bats tests/test-podar-contenedores.bats' < /dev/null` sale 0 (queda `exit=` ≠ 0).
- Verde: `bash $S/verificar.sh poda-6h-r2 1 'bats tests/test-podar-contenedores.bats && shellcheck -S warning podar-contenedores.sh && grep -q PODA_HORAS_DUENO host/usuario/LEEME.md && grep -q xeon.dueno host/usuario/LEEME.md' < /dev/null` sale 0.

**Commit:** los dos mensajes literales de los pasos 3 y 6.

## Tarea 2: correcciones de la crítica (Tarea 5 de `poda-6h`)

**Pasos:**
1. Cambia el bats como dice «Cambios en el bats» (stub, `fid()`, `ctr()`, las dos líneas `grep -qF`) y agrega los tests
   T5 al final, tal cual.
2. Rojo: `bash $S/verificar.sh poda-6h-r2 2 --rojo 'bats tests/test-podar-contenedores.bats' < /dev/null` sale 0 (queda `exit=` ≠ 0).
3. Commit: `git commit --only -m "test(poda): registros con separador US, lista nombre id, rutas normalizadas y candado de sesión, en rojo" -- tests/test-podar-contenedores.bats`.
4. Implementa las reglas (a) a (e) en `podar-contenedores.sh` y documenta en `host/usuario/LEEME.md`.
5. Verde (comando de **Verificación** de abajo).
6. Commit: `git commit --only -m "fix(poda): lista protegida por nombre, registros de inspect no falsificables, rutas de dueño normalizadas y candado de sesión sin git" -- podar-contenedores.sh host/usuario/LEEME.md`.

Se hace **después** de commitear la Tarea 1 de este plan (Tarea 4 original). Insumo: `~/Dev/reports/personal/critica-opus-planes-sensibles-20261201.md` §2.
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
- Cada id de `docker ps -q` tiene que casar con `^[0-9a-f]{12}$`. Si uno no casa: `error "docker ps: id inesperado"` y
  `exit 1` **antes** de llamar a `docker inspect`; el mensaje no incluye el id. Lo prueba el test «T5b: un id de docker ps
  que no es de 12 hex» con `STUB_PS_RAW`.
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
  sin componentes `..` ni `.`. Si no, no se confirma nada;
- `<gitdir>/commondir` es un archivo regular **y no un enlace** (`[[ -f … && ! -L … ]]`). Su primera línea es una ruta absoluta válida (sin componentes `..` ni `.`), o exactamente `../..` (lo que
  escribe `git worktree add`), que se resuelve quitando dos componentes de `<gitdir>` con expansión de parámetros, sin
  `realpath`. Cualquier otro valor no confirma nada;
- **rama del worktree:** `<gitdir>/HEAD` es un archivo regular y no un enlace; su primera línea, leída con `read`, tiene
  que ser `ref: refs/heads/<X>` con `<X>` que casa con `^[A-Za-z0-9._/@+-]+$`. Sin rama legible (HEAD separado, ausente o
  raro) no se confirma nada. Motivo: `~/Dev/scripts/sesion` escribe el candado en `git rev-parse --git-common-dir`, que
  es **el mismo para el checkout principal y todos sus worktrees**; sin comparar la rama, una sesión en cualquier
  worktree del repo dejaría vivos a todos los worktrees muertos de ese repo;
- el candado es `<commondir>/claude-session.lock`, un archivo regular **y no un enlace** (`[[ -f … && ! -L … ]]`; un
  enlace a un archivo reciente no confirma nada). Su formato real es una clave por línea (`quien=…`, `rama=…`,
  `desde=…`, `pid=…`, `tarea=…`); se lee con `while read` y solo confirma si tiene una línea exactamente `rama=<X>` con
  la `<X>` de HEAD. Además su antigüedad (`PODA_AHORA - $(stat -c %Y -- "$lock")`) tiene que ser
  **< `PODA_HORAS`×3600 (24 h por defecto)**; una antigüedad negativa cuenta como reciente. No se usa `PODA_HORAS_DUENO`:
  el candado se escribe al empezar la sesión, así que un contenedor de esa sesión es siempre más nuevo que el candado.
  Un candado olvidado (`sesion soltar` sin correr) retrasa la poda como mucho hasta el corte de `PODA_HORAS`;
- **tope de lectura** (crítica ronda 5, objeción 3): toda lectura de `$R/.git`, `<gitdir>/HEAD`, `<gitdir>/commondir` y
  del candado es `IFS= read -r -n 4096 linea`; si una línea llega a 4096 bytes no se confirma nada. El `while read` del
  candado corta tras 16 líneas (las siguientes no se leen y no confirman nada). Así un archivo regular enorme sin saltos de
  línea no se carga entero en memoria en cada pasada;
- solo se usan `[[ -f ]]`, `[[ -L ]]`, `read` y `stat`. **Nunca** se ejecuta `git`. El candado solo puede **conservar**: su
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
  # `docker ps -q` imprime los 12 primeros caracteres del id. Si STUB_INSPECT_RAW (o STUB_PS_RAW) apunta a un
  # archivo, inspect (o ps) lo imprime tal cual (para fabricar salidas maliciosas).
  cat > "$B/docker" <<'EOF'
#!/usr/bin/env bash
echo "docker $*" >> "$STUB_LOG"
S=$'\x1f'
case "$1" in
  ps)
    [[ ${STUB_PS_RC:-0} == 0 ]] || exit "$STUB_PS_RC"
    if [[ -n "${STUB_PS_RAW:-}" ]]; then cat "$STUB_PS_RAW"; exit 0; fi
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

@test "T5b: un \\x1f dentro de un label corre los campos (10 separadores): sale 1 sin ningún docker stop" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  local f=$'\x1f' i1; i1="$(fid c1)"
  # working_dir = "a US " : el registro tiene 10 separadores; su id es válido y la cuenta de líneas cuadra (1 y 1).
  # Sin contar separadores, conservar quedaría vacío y autoremove=false: docker stop borraría un contenedor --rm.
  printf '%s\n' "$i1$f/pest-a-db${f}mariadb:11$f$VIEJO${f}a$f${f}false$f${f}true$f$f" > "$BATS_TEST_TMPDIR/raw.txt"
  STUB_INSPECT_RAW="$BATS_TEST_TMPDIR/raw.txt" run --separate-stderr "$SCRIPT" --ejecutar
  [ "$status" -eq 1 ] || { echo "status $status: $output $stderr"; return 1; }
  [[ "$stderr" == *"registro malformado"* ]]
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T5b: una línea vacía entre registros válidos es un registro malformado: sale 1 sin ningún docker stop" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  ctr c2 pest-b-db mariadb:11 "$VIEJO"
  ctr c3 pest-c-db mariadb:11 "$VIEJO"
  local f=$'\x1f' i1 i2
  i1="$(fid c1)"; i2="$(fid c2)"
  # Tres ids en docker ps y tres líneas (la vacía en medio, para que una sustitución de comandos no la recorte):
  # solo la línea vacía delata el registro.
  {
    printf '%s\n' "$i1$f/pest-a-db${f}mariadb:11$f$VIEJO$f$f${f}false$f$f$f"
    printf '\n'
    printf '%s\n' "$i2$f/pest-b-db${f}mariadb:11$f$VIEJO$f$f${f}false$f$f$f"
  } > "$BATS_TEST_TMPDIR/raw.txt"
  STUB_INSPECT_RAW="$BATS_TEST_TMPDIR/raw.txt" run --separate-stderr "$SCRIPT" --ejecutar
  [ "$status" -eq 1 ] || { echo "status $status: $output $stderr"; return 1; }
  [[ "$stderr" == *"registro malformado"* ]]
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T5g: PODA_HORAS_DUENO enorme (desborda la aritmética) sale 2 sin llamar a docker" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  for v in 100000 99999999999999999999; do
    : > "$STUB_LOG"
    PODA_HORAS_DUENO="$v" run --separate-stderr "$SCRIPT" --ejecutar
    [ "$status" -eq 2 ] || { echo "valor '$v': status $status"; return 1; }
    [[ "$stderr" == *"PODA_HORAS_DUENO"* ]]
    [ ! -s "$STUB_LOG" ]
  done
}

@test "T5b: un | en working_dir o en un bind no corre campos: el --rm no se detiene y el resto se lee bien" {
  ctr c1 pest-pipe-wd-db mariadb:11 "$VIEJO" "$WT/borrado|x|false" "" true
  ctr c2 pest-pipe-db mariadb:11 "$VIEJO" "" "" false "" "" "/srv/a|false|b,"
  ctr c3 pest-pipe-rm-db mariadb:11 "$VIEJO" "" "" true "" "" "/srv/a|x|false,"
  run "$SCRIPT" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO pest-pipe-db test-huerfano"* ]]
  [[ "$output" == *"AVISO autoremove pest-pipe-rm-db test-huerfano"* ]]
  [[ "$output" == *"AVISO autoremove pest-pipe-wd-db test-huerfano"* ]]
  run ! grep -q 'docker stop -t 20 pest-pipe-wd-db' "$STUB_LOG"
  run ! grep -q 'docker stop -t 20 pest-pipe-rm-db' "$STUB_LOG"
}

@test "T5b: un id de docker ps que no es de 12 hex: sale 1 sin llamar a docker inspect ni a docker stop" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  printf '%s\n' 'abc;rm -rf x' > "$BATS_TEST_TMPDIR/ps.txt"
  STUB_PS_RAW="$BATS_TEST_TMPDIR/ps.txt" run --separate-stderr "$SCRIPT" --ejecutar
  [ "$status" -eq 1 ] || { echo "status $status: $output $stderr"; return 1; }
  [[ "$stderr" == *"id inesperado"* ]]
  [[ "$stderr" != *"abc;rm"* ]]
  run ! grep -q 'docker inspect' "$STUB_LOG"
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "T5c: dueño con / final o con // se normaliza y su sesión viva lo conserva" {
  mkdir -p "$AI/hx-barra" "$AI/hx-doble/sub"
  ctr c1 cotiz-barra-app cotiz:local "$SIETE" "" "" false "$AI/hx-barra/" hefesto
  mkdir -p "$AI/hx-doble-muerto"
  ctr c3 cotiz-dmuerto-app cotiz:local "$SIETE" "" "" false "$BATS_TEST_TMPDIR/home//ai-worktrees//hx-doble-muerto//" hefesto
  ctr c2 cotiz-doble-app cotiz:local "$SIETE" "" "" false "$BATS_TEST_TMPDIR/home//ai-worktrees//hx-doble//" hefesto
  mkdir -p "$PODA_PROC_DIR/801" "$PODA_PROC_DIR/802"
  printf 'claude\0-p\0Repo: %s\0' "$AI/hx-barra" > "$PODA_PROC_DIR/801/cmdline"
  ln -s "$AI/hx-doble/sub" "$PODA_PROC_DIR/802/cwd"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO cotiz-dmuerto-app dueno-sin-sesion"* ]]
  run ! grep -qE 'docker stop -t 20 (cotiz-barra-app|cotiz-doble-app)$' "$STUB_LOG"
}

@test "T5c: un dueño que es la raíz de los worktrees (ai-worktrees, .worktrees, .wt) es inválido" {
  ctr c1 pest-raiz-ai-db mariadb:11 "$TREINTA" "" "" false "$AI/" muni
  ctr c2 pest-raiz-wt-db mariadb:11 "$TREINTA" "" "" false "$WT" muni
  ctr c3 pest-raiz-dotwt-db mariadb:11 "$TREINTA" "" "" false "$D/muni/x/.wt//" muni
  ctr c4 pest-punto-db mariadb:11 "$TREINTA" "" "" false "$AI/./hx" muni
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"AVISO dueno-invalido pest-raiz-ai-db"* ]]
  [[ "$output" == *"AVISO dueno-invalido pest-raiz-wt-db"* ]]
  [[ "$output" == *"AVISO dueno-invalido pest-raiz-dotwt-db"* ]]
  [[ "$output" == *"AVISO dueno-invalido pest-punto-db"* ]]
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

# lock_fmt RAMA: contenido real de un claude-session.lock (una clave por línea, como lo escribe ~/Dev/scripts/sesion).
lock_fmt() { printf 'quien=claude\nrama=%s\ndesde=2026-11-12T11:00:00-03:00\npid=1\ntarea=x\n' "$1"; }

@test "T5e: claude-session.lock reciente de la misma rama confirma vivo, sin ejecutar git" {
  printf '#!/usr/bin/env bash\necho "git $*" >> "$STUB_LOG"\nexit 0\n' > "$B/git"; chmod +x "$B/git"
  C="$D/personal/repo-lk/.git"
  mkdir -p "$AI/lk-a" "$C/worktrees/lk-a"
  printf 'gitdir: %s\n' "$C/worktrees/lk-a" > "$AI/lk-a/.git"
  printf '../..\n' > "$C/worktrees/lk-a/commondir"
  printf 'ref: refs/heads/feature/x\n' > "$C/worktrees/lk-a/HEAD"
  # lk-abs: commondir con la ruta absoluta del common dir (camino positivo alternativo a ../..).
  mkdir -p "$AI/lk-abs" "$C/worktrees/lk-abs"
  printf 'gitdir: %s\n' "$C/worktrees/lk-abs" > "$AI/lk-abs/.git"
  printf '%s\n' "$C" > "$C/worktrees/lk-abs/commondir"
  printf 'ref: refs/heads/feature/x\n' > "$C/worktrees/lk-abs/HEAD"
  lock_fmt feature/x > "$C/claude-session.lock"
  touch -d "@$((AHORA - 3600))" "$C/claude-session.lock"
  ctr c1 cotiz-lk-app cotiz:local "$SIETE" "" "" false "$AI/lk-a" hefesto
  ctr c2 cotiz-abs-app cotiz:local "$SIETE" "" "" false "$AI/lk-abs" hefesto
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'docker stop' "$STUB_LOG"
  run ! grep -q '^git ' "$STUB_LOG"
}

@test "T5e: candado reciente de OTRA rama del mismo repo no confirma vida (el candado es del common dir)" {
  printf '#!/usr/bin/env bash\necho "git $*" >> "$STUB_LOG"\nexit 0\n' > "$B/git"; chmod +x "$B/git"
  C="$D/personal/repo-or/.git"
  mkdir -p "$AI/lk-or" "$AI/lk-nohead" "$C/worktrees/lk-or" "$C/worktrees/lk-nohead"
  printf 'gitdir: %s\n' "$C/worktrees/lk-or" > "$AI/lk-or/.git"
  printf '../..\n' > "$C/worktrees/lk-or/commondir"
  printf 'ref: refs/heads/feature/x\n' > "$C/worktrees/lk-or/HEAD"
  # lk-nohead: candado de su rama, pero HEAD separado (sin ref): sin rama legible no se confirma nada.
  printf 'gitdir: %s\n' "$C/worktrees/lk-nohead" > "$AI/lk-nohead/.git"
  printf '../..\n' > "$C/worktrees/lk-nohead/commondir"
  printf '%s\n' 1111111111111111111111111111111111111111 > "$C/worktrees/lk-nohead/HEAD"
  lock_fmt otra > "$C/claude-session.lock"
  touch -d "@$((AHORA - 3600))" "$C/claude-session.lock"
  ctr c1 cotiz-or-app cotiz:local "$SIETE" "" "" false "$AI/lk-or" hefesto
  ctr c2 cotiz-nohead-app cotiz:local "$SIETE" "" "" false "$AI/lk-nohead" hefesto
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO cotiz-or-app dueno-sin-sesion"* ]]
  [[ "$output" == *"DETENIDO cotiz-nohead-app dueno-sin-sesion"* ]]
  run ! grep -q '^git ' "$STUB_LOG"
}

@test "T5e: candado viejo (30 h), gitdir relativo o raro y commondir ausente no confirman nada" {
  printf '#!/usr/bin/env bash\necho "git $*" >> "$STUB_LOG"\nexit 0\n' > "$B/git"; chmod +x "$B/git"
  C="$D/personal/repo-lk/.git"; C2="$D/personal/repo-lk2/.git"
  mkdir -p "$AI/lk-viejo" "$AI/lk-rel" "$AI/lk-raro" "$AI/lk-sin" \
    "$C/worktrees/lk-viejo" "$C2/worktrees/lk-rel" "$C2/worktrees/lk raro;x" "$C2/worktrees/lk-sin"
  # lk-viejo: todo bien formado y de la misma rama, pero el candado tiene 30 h.
  printf 'gitdir: %s\n' "$C/worktrees/lk-viejo" > "$AI/lk-viejo/.git"
  printf '../..\n' > "$C/worktrees/lk-viejo/commondir"
  printf 'ref: refs/heads/feature/v\n' > "$C/worktrees/lk-viejo/HEAD"
  lock_fmt feature/v > "$C/claude-session.lock"; touch -d "@$((AHORA - 30 * 3600))" "$C/claude-session.lock"
  # El resto apunta a C2, con un candado reciente de su misma rama: ninguno debe llegar a leerlo.
  printf 'gitdir: ../../Dev/personal/repo-lk2/.git/worktrees/lk-rel\n' > "$AI/lk-rel/.git"
  printf '../..\n' > "$C2/worktrees/lk-rel/commondir"
  printf 'ref: refs/heads/feature/c2\n' > "$C2/worktrees/lk-rel/HEAD"
  printf 'gitdir: %s\n' "$C2/worktrees/lk raro;x" > "$AI/lk-raro/.git"
  printf '../..\n' > "$C2/worktrees/lk raro;x/commondir"
  printf 'ref: refs/heads/feature/c2\n' > "$C2/worktrees/lk raro;x/HEAD"
  printf 'gitdir: %s\n' "$C2/worktrees/lk-sin" > "$AI/lk-sin/.git"
  printf 'ref: refs/heads/feature/c2\n' > "$C2/worktrees/lk-sin/HEAD"
  lock_fmt feature/c2 > "$C2/claude-session.lock"; touch -d "@$((AHORA - 3600))" "$C2/claude-session.lock"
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

@test "T5e: candado, commondir, .git o HEAD como enlace simbólico no confirman vida" {
  printf '#!/usr/bin/env bash\necho "git $*" >> "$STUB_LOG"\nexit 0\n' > "$B/git"; chmod +x "$B/git"
  C="$D/personal/repo-ln/.git"; C3="$D/personal/repo-ln3/.git"
  mkdir -p "$AI/lk-ln" "$AI/lk-cd" "$C/worktrees/lk-ln" "$C3/worktrees/lk-cd"
  lock_fmt feature/ln > "$BATS_TEST_TMPDIR/reciente"; touch -d "@$((AHORA - 3600))" "$BATS_TEST_TMPDIR/reciente"
  printf '../..\n' > "$BATS_TEST_TMPDIR/commondir-real"
  # lk-ln: commondir regular, candado = enlace a un candado reciente de su misma rama.
  printf 'gitdir: %s\n' "$C/worktrees/lk-ln" > "$AI/lk-ln/.git"
  printf '../..\n' > "$C/worktrees/lk-ln/commondir"
  printf 'ref: refs/heads/feature/ln\n' > "$C/worktrees/lk-ln/HEAD"
  ln -s "$BATS_TEST_TMPDIR/reciente" "$C/claude-session.lock"
  # lk-cd: commondir = enlace; el candado de C3 es regular, reciente y de su rama, pero no se debe llegar a leer.
  printf 'gitdir: %s\n' "$C3/worktrees/lk-cd" > "$AI/lk-cd/.git"
  ln -s "$BATS_TEST_TMPDIR/commondir-real" "$C3/worktrees/lk-cd/commondir"
  printf 'ref: refs/heads/feature/cd\n' > "$C3/worktrees/lk-cd/HEAD"
  lock_fmt feature/cd > "$C3/claude-session.lock"; touch -d "@$((AHORA - 3600))" "$C3/claude-session.lock"
  # lk-gl: $R/.git es un enlace a un archivo gitdir: válido de la rama feature/cd (el candado de C3 es reciente y de esa rama).
  mkdir -p "$AI/lk-gl" "$C3/worktrees/lk-gl"
  printf 'gitdir: %s\n' "$C3/worktrees/lk-gl" > "$BATS_TEST_TMPDIR/gitfile-gl"
  ln -s "$BATS_TEST_TMPDIR/gitfile-gl" "$AI/lk-gl/.git"
  printf '../..\n' > "$C3/worktrees/lk-gl/commondir"
  printf 'ref: refs/heads/feature/cd\n' > "$C3/worktrees/lk-gl/HEAD"
  # lk-hl: .git y commondir regulares, pero <gitdir>/HEAD es un enlace a un ref de feature/cd.
  mkdir -p "$AI/lk-hl" "$C3/worktrees/lk-hl"
  printf 'gitdir: %s\n' "$C3/worktrees/lk-hl" > "$AI/lk-hl/.git"
  printf '../..\n' > "$C3/worktrees/lk-hl/commondir"
  printf 'ref: refs/heads/feature/cd\n' > "$BATS_TEST_TMPDIR/head-hl"
  ln -s "$BATS_TEST_TMPDIR/head-hl" "$C3/worktrees/lk-hl/HEAD"
  ctr c1 cotiz-ln-app cotiz:local "$SIETE" "" "" false "$AI/lk-ln" hefesto
  ctr c2 cotiz-cd-app cotiz:local "$SIETE" "" "" false "$AI/lk-cd" hefesto
  ctr c3 cotiz-gl-app cotiz:local "$SIETE" "" "" false "$AI/lk-gl" hefesto
  ctr c4 cotiz-hl-app cotiz:local "$SIETE" "" "" false "$AI/lk-hl" hefesto
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"DETENIDO cotiz-ln-app dueno-sin-sesion"* ]]
  [[ "$output" == *"DETENIDO cotiz-cd-app dueno-sin-sesion"* ]]
  [[ "$output" == *"DETENIDO cotiz-gl-app dueno-sin-sesion"* ]]
  [[ "$output" == *"DETENIDO cotiz-hl-app dueno-sin-sesion"* ]]
  run ! grep -q '^git ' "$STUB_LOG"
}

@test "T5e: el script nunca invoca git, ni por PATH ni por ruta absoluta (guarda estática)" {
  local lineas
  lineas="$(grep -vE '^[[:space:]]*#' "$SCRIPT")"
  run ! grep -qE '(^|[[:space:];|&(`"])(/usr/bin/|/bin/)?git([[:space:]]|"|$)' <<< "$lineas"
}

@test "T5c: un bind bajo un ai-worktrees fuera de HOME y de /tmp no da dueño" {
  mkdir -p "$BATS_TEST_TMPDIR/srv/ai-worktrees/x/y"
  ctr c1 otra-srv-app otra:local "$TREINTA" "" "" false "" "" "$BATS_TEST_TMPDIR/srv/ai-worktrees/x/y,"
  ctr c2 otra-srv2-app otra:local "$TREINTA" "" "" false "" "" "$BATS_TEST_TMPDIR/srv/ai-worktrees/borrado/y,"
  run con_dueno --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'docker stop' "$STUB_LOG"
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
T5c (el control muerto con doble barra `cotiz-dmuerto-app`, que sin normalizar se conserva como checkout principal; raíz inválida; `.`; y `.wt` si la Tarea 4 usó el texto viejo), T5d si la Tarea 4 usó el texto viejo, y
T5e (sin candado, `cotiz-lk-app` y `cotiz-abs-app` se detienen), los T5b de 10 separadores y de línea vacía (con
el script de la Tarea 4 el `read` con `|` no los rechaza). T5f y T5g son guardas: pasan antes y después (el tope de
`PODA_HORAS_DUENO` ya entra en la Tarea 1; T5g lo fija como regresión).

Estos tests no se ejecutaron al escribir el plan: el editor del plan no tenía permiso para correr nada fuera de los
dos archivos de plan. Si un test resulta imposible de satisfacer tal como está escrito, no lo cambies: escribe
`bloqueo.md` con la salida real.

**LEEME:** **reemplazar** el párrafo de `host/usuario/LEEME.md:21-23` («un nombre exacto por línea, …») por el formato
`nombre id` de la lista (cuenta el primer campo; el id se ignora; `#` comenta; sin regex ni glob; ausente = vacía;
ilegible = sale 2), y documentar el fallo cerrado ante un registro
malformado (salida 1, sin detener nada; **ojo: un solo contenedor con `\x1f` o un salto de línea en un label bloquea toda
la poda y el timer sale 1 en cada pasada**; para ubicar al culpable, sin que el script muestre el registro, César revisa a mano los labels y los
binds de los contenedores vivos buscando el carácter US o un salto de línea; el script nunca lo hace), la normalización de rutas de dueño, la regla «6 h solo para worktrees» y la
confirmación por `claude-session.lock` (solo conserva; solo si su línea `rama=` es la rama del HEAD del worktree; antigüedad < `PODA_HORAS`×3600; nunca ejecuta git).

**Verificación:**
- Rojo (stub, `ctr()`, las dos líneas de plantilla y los tests nuevos, antes de tocar el script): `bash $S/verificar.sh poda-6h-r2 2 --rojo 'bats tests/test-podar-contenedores.bats' < /dev/null` sale 0 (queda `exit=` ≠ 0).
- Verde: `bash $S/verificar.sh poda-6h-r2 2 'bats tests/test-podar-contenedores.bats && shellcheck -S warning podar-contenedores.sh && grep -q claude-session.lock host/usuario/LEEME.md && grep -q "nombre id" host/usuario/LEEME.md && ! grep -q "un nombre exacto por línea" host/usuario/LEEME.md' < /dev/null` sale 0.

**Commit:** los dos mensajes literales de los pasos 3 y 6.

## Tarea final

Desde la raíz del worktree, **una por vez, en serie**, cada una con su propio `verificar.sh` y `< /dev/null`:

- `bash $S/verificar.sh poda-6h-r2 final '~/bin/carga-segura poda-bats -- bats tests/test-podar-contenedores.bats' < /dev/null`
  sale 0. Solo la suite del podador: el resto de `tests/` tiene rojos y flakys previos que dependen del host (QEMU,
  systemd) y este diff no toca ninguno de sus archivos (lo prueba el último comando de esta lista).
- `bash $S/verificar.sh poda-6h-r2 final 'shellcheck -S warning podar-contenedores.sh' < /dev/null` sale 0.
- `bash $S/verificar.sh poda-6h-r2 final '~/bin/carga-segura poda-rtf -- red-team-fuzzer .' < /dev/null` sale 0.
- `bash $S/verificar.sh poda-6h-r2 final '~/bin/carga-segura poda-upd -- universal-pattern-detector --with-semgrep .' < /dev/null` sale 0.
  Los dos escáneres solo miran el diff contra `origin/main` (medido hoy: 0 ALTO, 0 MEDIO, salida 0). Criterio único:
  salida 0. Si alguno sale 1, el hallazgo está en el diff: se corrige y se vuelve a correr.
- `bash $S/verificar.sh poda-6h-r2 final 'git rev-parse --verify -q origin/main >/dev/null && git diff --name-only origin/main...HEAD | grep -vE "^(podar-contenedores\.sh|tests/test-podar-contenedores\.bats|host/usuario/(LEEME\.md|[^/]*podar[^/]*)|\.superpowers/minimax/poda-6h(-r2)?/.*)$" | (! grep .)' < /dev/null`
  sale 0 solo si no hay rutas fuera de alcance.
- `bash $S/verificar.sh poda-6h-r2 final 'git rev-parse --git-dir >/dev/null && git status --short -- . ":!.superpowers" | (! grep .)' < /dev/null` sale 0.

No hay PHPStan, tsc ni ruff: el stack es bash + bats + shellcheck. No hay CI en GitHub (sin `.github/workflows`): el
arquitecto lo deja dicho en el PR.

## Fuera de alcance

- Desplegar a `~/bin` (`install -m 755 podar-contenedores.sh ~/bin/`), copiar unidades a `~/.config/systemd/user`, tocar el
  timer vivo `xeon-podar-contenedores.timer`, y correr `--seco`/`--ejecutar` contra el docker real. Lo hace César tras el
  merge, primero en seco. **La salida de esa primera corrida en seco, con sus líneas `AVISO`, se revisa antes de
  desplegar**: la Tarea 1 original ya empieza a detener stacks de `~/ai-worktrees` que hoy sobreviven.
- Un contenedor lanzado con `docker run` sin label `xeon.dueno`, sin compose y sin bind a un worktree sigue sin dueño y cae
  por nombre a las 24 h. Se arregla inyectando `xeon.dueno`, no en este plan.
- Rendimiento de `sesion_viva` (recorre `/proc` por cada contenedor y por `D` y `R`): instantánea única, otra tarea.
- `xeon-prioridad-ci.service`/`.timer` y su copia de la regex de nombres de test: unificar en tarea aparte.
- Inyectar los labels `xeon.dueno`/`xeon.entidad` en `docker-compose.worktree.yml`, `test-aislado.sh`, el scaffold u
  otros repos, y el helper `xdocker`.
- Otras señales de vida además de `claude-session.lock` (mtime de `<gitdir>/index` o `HEAD`).
- Mounts tmpfs y volúmenes anónimos sin `--rm`: solo se cubre `AutoRemove`.
- `despachador.sh`, `config.sh`, `lanzar-vm*`, `instalar-host.sh`, `xeon-limpieza.sh` y la lista protegida misma.
- El plan sellado `poda-6h` y su `verificacion.txt`: no se tocan.
- El mismo tope de 99999 h para `PODA_HORAS` (`podar-contenedores.sh:50`, hoy `^[1-9][0-9]*$`): riesgo previo, tarea aparte.

PLAN_LISTO
