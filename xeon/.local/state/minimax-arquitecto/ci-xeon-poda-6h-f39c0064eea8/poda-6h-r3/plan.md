# poda-6h-r3: los registros de `docker inspect` no se pueden falsificar con labels, y topes a PODA_HORAS y a la lista

Personal (`buguenocesar92/ci-xeon`), **zona sensible** (CI del Xeon: el script detiene contenedores). Worktree
`/home/cesar/ai-worktrees/ci-xeon-poda-6h` (en adelante `$W`), rama `feature/poda-6h-dueno`, HEAD `90caf2c`.
Reemplaza a `poda-6h-r2`, que no convergió. Decisión de César (10-dic): rN corto, **solo seguridad**; el corte de 6 h
por dueño muerto y todo lo demás de la r2 quedan fuera. El PR va a `develop` **sin merge**.

## Datos de cliente: no

## Diagnóstico (medido el 10-dic sobre HEAD `90caf2c`)

- `podar-contenedores.sh:165` pide a `docker inspect` seis campos separados por `|` y `:167` los parte con
  `IFS='|' read`. Dos de esos campos son **labels** (`com.docker.compose.project.working_dir` y `xeon.conservar`), que
  fija quien crea el contenedor y pueden traer cualquier byte:
  - un `|` en `working_dir` corre los campos: con `working_dir = "/tmp/ai-worktrees/x||false"` en un contenedor
    `--rm` (AutoRemove=true), `dir` queda en un worktree borrado, `conservar` vacío y `autoremove="false"`, así que el
    script hace `docker stop` y Docker borra el contenedor con su tmpfs (justo lo que `:174-177` quería impedir);
  - un salto de línea en un label agrega una línea que el bucle trata como otro contenedor: un registro inventado con
    el nombre de un servicio que no calce con `PODA_CONSERVAR_ERE` lo detiene.
  La corrección: separador `0x1f`, el **id** como primer campo, y validar **todas** las líneas antes de actuar: tantas
  líneas como ids, exactamente 6 separadores por línea y el id de la línea i igual al id i pedido (`docker ps -q
  --no-trunc` y `.Id` son los dos de 64 hex). Si algo no cuadra: «registro malformado», salida 1 y **ningún**
  `docker stop`. Con `0x1f` un label puede traer `0x1f` igual; por eso cuenta el número de separadores y no se
  confía en el separador solo.
- `:50` acepta `PODA_HORAS` con `^[0-9]+$`: `0` (todo lo que no sea servicio se poda al instante) y valores que
  desbordan `PODA_HORAS * 3600` en `:120` (bash usa enteros de 64 bits con signo: `99999999999999999999` da un corte
  negativo o absurdo). Tope: `^[1-9][0-9]{0,4}$` (1 a 99999 h).
- `:59` lee `PODA_LISTA_CONSERVAR` entero con `cat`, sin tope. Tope: se lee con `head -c 65537`; si llegan más de
  65536 bytes (`${#lista_txt}` con `LC_ALL=C`, `:17`, cuenta bytes) → salida 2 sin llamar a docker. No se mide con
  `stat` antes: un enlace simbólico (`[[ -f ]]` lo sigue) o un archivo que crece entre medir y leer lo saltarían. Y
  `$(…)` borra los `\n` finales antes de medir: una lista con un `\n` en el byte 65537 y una cola detrás mediría 65536
  y dejaría la cola sin proteger (falla abierto). Por eso se lee con un centinela (`&& printf x`) que se quita después. Y `$(…)` descarta los NUL: se traducen a `\n`
  con `tr` antes, para que la medida cuente los bytes leídos. El `cmdline` de `/proc` (`:96`) lo acota el kernel; no se toca.
- El script no invoca `git` (`grep` sobre HEAD) y debe seguir así: un test lo fija con un `git` falso en `PATH` y
  un `grep` del código sin comentarios. Es una **guarda de regresión**: pasa en rojo y en verde.
- **Ensayo del arquitecto** (copias de HEAD con `git archive`, `/tmp/claude-1000/s/077576683779/scratchpad/poda`): con el bats de abajo, rojo `1..36` con 9
  `not ok` (19, 28-35) y exit 1; con una implementación de prueba, 36/36 `ok` y `shellcheck -S warning` limpio.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? **No**: validación de entrada en un script de 200 líneas.

## Reglas para el constructor

- `W=/home/cesar/ai-worktrees/ci-xeon-poda-6h`, `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
  Nunca `cd`. Cada verificación: `env -C $W bash $S/verificar.sh poda-6h-r3 <1|final> [--rojo] '<cmd>'`, literal.
- Hay un `git stash` («poda-6h-r3: bats T4 a medio hacer …»): **no se toca**.
- Commit: `git -C $W commit --only -m "<mensaje literal>" -- <rutas>`. Sin atribución a IA, sin `--no-verify`. Prohibido:
  docker real, push, PR, editar `verificacion.txt` o este plan, `reset --hard`, archivos fuera de la lista. Si algo sale
  distinto de lo esperado: `$W/.superpowers/minimax/poda-6h-r3/bloqueo.md` y PARA.
- No agregar comentarios nuevos al final de una línea de código, ni comentarios ni mensajes con la palabra `git`. Los
  comentarios al final de línea que ya existen se dejan intactos. Invocar git por variable o por ruta también está
  prohibido aunque el test no lo vea.

## Tarea 1: registros de `docker inspect` validados antes de actuar, y topes

**Archivos** (solo estos): `podar-contenedores.sh`, `tests/test-podar-contenedores.bats`.

**Paso 1 — tests** en `tests/test-podar-contenedores.bats` (copiar los bloques tal cual, sin retipear):

1. En el stub de `setup()`, reemplazar la rama `inspect)` completa (las cuatro líneas desde `  inspect)` hasta
   `... | cut -d'|' -f2-; done ;;`) por:
```stub
  inspect)
    shift
    tpl=""; [[ "$1" == "-f" ]] && { tpl="$2"; shift 2; }
    if [[ -n "${STUB_INSPECT_RAW:-}" ]]; then cat "$STUB_INSPECT_RAW"; exit 0; fi
    for id in "$@"; do
      if [[ "$tpl" == *$'\x1f'* ]]; then
        grep "^${id}|" "$STUB_CONTENEDORES" | cut -d'|' -f1-7 | tr '|' '\037'
      else
        grep "^${id}|" "$STUB_CONTENEDORES" | cut -d'|' -f2-
      fi
    done ;;
```
2. Reemplazar el test `"T2: la plantilla de docker inspect pide HostConfig.AutoRemove tras xeon.conservar"` completo por:
```t2
@test "T2: la plantilla de docker inspect pide HostConfig.AutoRemove tras xeon.conservar" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -qF "{{index .Config.Labels \"xeon.conservar\"}}"$'\x1f'"{{.HostConfig.AutoRemove}}" "$STUB_LOG"
}
```
3. Agregar al final del archivo:
```r3
# --- poda-6h-r3: registros de docker inspect a prueba de labels hostiles, topes y sin git ---
US=$'\x1f'

@test "R3: docker ps sin truncar y plantilla con el id primero y el separador 0x1f" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -qx 'docker ps -q --no-trunc' "$STUB_LOG"
  grep -qF "{{.Id}}${US}{{.Name}}${US}{{.Config.Image}}${US}{{.State.StartedAt}}${US}{{index .Config.Labels \"com.docker.compose.project.working_dir\"}}${US}{{index .Config.Labels \"xeon.conservar\"}}${US}{{.HostConfig.AutoRemove}}" "$STUB_LOG"
}

@test "R3: el bug original, un | en working_dir de un --rm: se lee bien y no se detiene" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO" "" "" true
  # Con la plantilla vieja (separador |) este label dejaba autoremove=false y el --rm recibía docker stop.
  printf '%s\n' "c1${US}/pest-a-db${US}mariadb:11${US}${VIEJO}${US}/tmp/ai-worktrees/x||false${US}${US}true" > "$BATS_TEST_TMPDIR/raw.txt"
  STUB_INSPECT_RAW="$BATS_TEST_TMPDIR/raw.txt" run "$SCRIPT" --ejecutar
  [ "$status" -eq 0 ] || { echo "status $status: $output"; return 1; }
  [[ "$output" == *"AVISO autoremove pest-a-db"* ]]
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "R3: un 0x1f dentro de un label corre los campos: sale 1 sin ningún docker stop" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO" "" "" true
  # working_dir = "a<US><US>false": con AutoRemove=true, correr los campos lo haría parecer false.
  printf '%s\n' "c1${US}/pest-a-db${US}mariadb:11${US}${VIEJO}${US}a${US}${US}false${US}${US}true" > "$BATS_TEST_TMPDIR/raw.txt"
  STUB_INSPECT_RAW="$BATS_TEST_TMPDIR/raw.txt" run --separate-stderr "$SCRIPT" --ejecutar
  [ "$status" -eq 1 ] || { echo "status $status: $output $stderr"; return 1; }
  [[ "$stderr" == *"registro malformado"* ]]
  # El mensaje no reproduce bytes del registro (labels hostiles: escapes ANSI, control).
  [[ "$stderr" != *"pest-a-db"* && "$stderr" != *"mariadb"* && "$stderr" != *"$US"* ]]
  [[ "$output" != *"$US"* && "$output" != *"pest-a-db"* ]]
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "R3: un salto de línea en un label agrega un registro falso: sale 1 sin ningún docker stop" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO" "" "" true
  printf '%s\n' "c1${US}/pest-a-db${US}mariadb:11${US}${VIEJO}${US}x" \
    "c1${US}/victima-db${US}mariadb:11${US}${VIEJO}${US}${US}${US}false" > "$BATS_TEST_TMPDIR/raw.txt"
  STUB_INSPECT_RAW="$BATS_TEST_TMPDIR/raw.txt" run --separate-stderr "$SCRIPT" --ejecutar
  [ "$status" -eq 1 ] || { echo "status $status: $output $stderr"; return 1; }
  [[ "$stderr" == *"registro malformado"* ]]
  [[ "$output" != *"$US"* && "$output" != *"pest-a-db"* && "$output" != *"victima-db"* ]]
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "R3: un registro con un id que no es el pedido, o una línea vacía, es malformado" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  printf '%s\n' "c9${US}/pest-a-db${US}mariadb:11${US}${VIEJO}${US}${US}${US}false" > "$BATS_TEST_TMPDIR/raw.txt"
  STUB_INSPECT_RAW="$BATS_TEST_TMPDIR/raw.txt" run --separate-stderr "$SCRIPT" --ejecutar
  [ "$status" -eq 1 ] || { echo "id: status $status: $output $stderr"; return 1; }
  [[ "$stderr" == *"registro malformado"* ]]
  printf 'c2|/pest-b-db|mariadb:11|%s||||||\n' "$VIEJO" >> "$STUB_CONTENEDORES"
  # La línea vacía va en medio: 3 líneas para 2 ids (al final la quitaría el $(...) del script).
  printf '%s\n\n%s\n' "c1${US}/pest-a-db${US}mariadb:11${US}${VIEJO}${US}${US}${US}false" \
    "c2${US}/pest-b-db${US}mariadb:11${US}${VIEJO}${US}${US}${US}false" > "$BATS_TEST_TMPDIR/raw.txt"
  STUB_INSPECT_RAW="$BATS_TEST_TMPDIR/raw.txt" run --separate-stderr "$SCRIPT" --ejecutar
  [ "$status" -eq 1 ] || { echo "vacía: status $status: $output $stderr"; return 1; }
  [[ "$stderr" == *"registro malformado"* ]]
  # Menos líneas que ids (c1 y c2 vivos, un solo registro).
  printf '%s\n' "c1${US}/pest-a-db${US}mariadb:11${US}${VIEJO}${US}${US}${US}false" > "$BATS_TEST_TMPDIR/raw.txt"
  STUB_INSPECT_RAW="$BATS_TEST_TMPDIR/raw.txt" run --separate-stderr "$SCRIPT" --ejecutar
  [ "$status" -eq 1 ] || { echo "menos: status $status: $output $stderr"; return 1; }
  [[ "$stderr" == *"registro malformado"* ]]
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "R3: con un registro malformado no se detiene ninguno, tampoco los válidos anteriores" {
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  ctr c2 pest-b-db mariadb:11 "$VIEJO"
  printf '%s\n' "c1${US}/pest-a-db${US}mariadb:11${US}${VIEJO}${US}${US}${US}false" \
    "c2${US}/pest-b-db${US}mariadb:11${US}${VIEJO}${US}${US}${US}${US}false" > "$BATS_TEST_TMPDIR/raw.txt"
  STUB_INSPECT_RAW="$BATS_TEST_TMPDIR/raw.txt" run --separate-stderr "$SCRIPT" --ejecutar
  [ "$status" -eq 1 ] || { echo "status $status: $output $stderr"; return 1; }
  [[ "$stderr" == *"registro malformado"* ]]
  run ! grep -q 'docker stop' "$STUB_LOG"
}

@test "R3: PODA_HORAS fuera de 1..99999 (cero o desborde): sale 2 sin llamar a docker" {
  for v in 0 00 100000 99999999999999999999; do
    : > "$STUB_LOG"
    PODA_HORAS="$v" run --separate-stderr "$SCRIPT" --ejecutar
    [ "$status" -eq 2 ] || { echo "PODA_HORAS=$v: status $status"; return 1; }
    [[ "$stderr" == *"PODA_HORAS inválido"* ]]
    [ ! -s "$STUB_LOG" ]
  done
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  PODA_HORAS=99999 run "$SCRIPT" --ejecutar
  [ "$status" -eq 0 ] || { echo "99999: status $status: $output"; return 1; }
  run ! grep -q 'docker stop' "$STUB_LOG"
  : > "$STUB_LOG"
  PODA_HORAS=1 run "$SCRIPT" --ejecutar
  [ "$status" -eq 0 ] || { echo "1: status $status: $output"; return 1; }
  grep -qF 'docker stop -t 20 pest-a-db' "$STUB_LOG"
}

@test "R3: una lista protegida de más de 64 KiB: sale 2 sin llamar a docker" {
  head -c 65537 /dev/zero | tr '\0' a > "$BATS_TEST_TMPDIR/grande.list"
  PODA_LISTA_CONSERVAR="$BATS_TEST_TMPDIR/grande.list" run --separate-stderr "$SCRIPT" --ejecutar
  [ "$status" -eq 2 ] || { echo "status $status"; return 1; }
  [[ "$stderr" == *"PODA_LISTA_CONSERVAR demasiado grande"* ]]
  [ ! -s "$STUB_LOG" ]
  ln -s grande.list "$BATS_TEST_TMPDIR/enlace.list"
  PODA_LISTA_CONSERVAR="$BATS_TEST_TMPDIR/enlace.list" run --separate-stderr "$SCRIPT" --ejecutar
  [ "$status" -eq 2 ] || { echo "enlace: status $status"; return 1; }
  [[ "$stderr" == *"PODA_LISTA_CONSERVAR demasiado grande"* ]]
  [ ! -s "$STUB_LOG" ]
  # Una cola tras un salto de línea en el byte 65537: el $(...) del script no debe tragársela.
  { head -c 65536 /dev/zero | tr '\0' a; printf '\npest-a-db\n'; } > "$BATS_TEST_TMPDIR/cola.list"
  PODA_LISTA_CONSERVAR="$BATS_TEST_TMPDIR/cola.list" run --separate-stderr "$SCRIPT" --ejecutar
  [ "$status" -eq 2 ] || { echo "cola: status $status"; return 1; }
  [[ "$stderr" == *"PODA_LISTA_CONSERVAR demasiado grande"* ]]
  [ ! -s "$STUB_LOG" ]
  # Un NUL no debe acortar la medida ($(...) descarta los NUL).
  { head -c 65535 /dev/zero | tr '\0' a; printf '\0\npest-a-db\n'; } > "$BATS_TEST_TMPDIR/nul.list"
  PODA_LISTA_CONSERVAR="$BATS_TEST_TMPDIR/nul.list" run --separate-stderr "$SCRIPT" --ejecutar
  [ "$status" -eq 2 ] || { echo "nul: status $status"; return 1; }
  [[ "$stderr" == *"PODA_LISTA_CONSERVAR demasiado grande"* ]]
  [ ! -s "$STUB_LOG" ]
  head -c 65536 /dev/zero | tr '\0' a > "$BATS_TEST_TMPDIR/justa.list"
  ctr c1 pest-a-db mariadb:11 "$VIEJO"
  PODA_LISTA_CONSERVAR="$BATS_TEST_TMPDIR/justa.list" run "$SCRIPT" --ejecutar
  [ "$status" -eq 0 ] || { echo "64 KiB justos: status $status: $output"; return 1; }
}

@test "R3 (guarda): el script nunca invoca git, ni con worktrees en juego" {
  printf '#!/usr/bin/env bash\necho "git $*" >> "$STUB_LOG"\nexit 0\n' > "$B/git"; chmod +x "$B/git"
  mkdir -p "$WT/vivo"
  ctr c1 pest-a-db mariadb:11 "$VIEJO" "$WT/vivo"
  ctr c2 pest-b-db mariadb:11 "$VIEJO" "$WT/borrado"
  ctr c3 pest-c-db mariadb:11 "$VIEJO"
  run "$SCRIPT" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -q 'docker stop' "$STUB_LOG"
  run ! grep -q '^git ' "$STUB_LOG"
  run ! grep -Eq '(^|[^A-Za-z_])git([^A-Za-z_-]|$)' <(grep -v '^[[:space:]]*#' "$SCRIPT")
}
```

**Paso 2 — rojo**, literal:
`env -C $W bash $S/verificar.sh poda-6h-r3 1 --rojo 'bats tests/test-podar-contenedores.bats'`
Esperado: exit=1, `1..36`, `not ok` exactamente en 19 (T2 plantilla) y 28 a 35; `ok` en 1-18, 20-27 y 36 (la guarda).

**Paso 3 — cambios en `podar-contenedores.sh`** (comportamiento exigido; la forma es libre dentro de estas reglas):
1. `:15` (solo documentación; no forma parte de la aceptación): `# Salida: 0 ok · 1 algún docker falló o un registro de docker inspect malformado · 2 uso incorrecto o variable inválida`.
2. `:50`: `PODA_HORAS` se valida con `^[1-9][0-9]{0,4}$` (mismo mensaje `PODA_HORAS inválido: '…'`, salida 2).
3. Lista protegida (`:59-60`): leerla con
   `lista_txt="$( { head -c 65537 -- "$PODA_LISTA_CONSERVAR" 2>/dev/null | tr '\0' '\n'; } && printf x)" || { error "PODA_LISTA_CONSERVAR ilegible: $PODA_LISTA_CONSERVAR"; exit 2; }`
   (el `pipefail` de `:16` propaga un fallo de `head`)
   y luego `lista_txt="${lista_txt%x}"` (centinela: que `$(…)` no borre los `\n` finales); recién entonces, si
   `${#lista_txt}` pasa de 65536: `error "PODA_LISTA_CONSERVAR demasiado grande (más de 64 KiB): $PODA_LISTA_CONSERVAR"` y
   `exit 2`. Sin `stat`.
4. `:153`: `docker ps -q --no-trunc`.
5. `:165`: la plantilla se sigue pasando con `-f '<plantilla>'` como primer argumento de `inspect` (el stub solo
   entiende `-f`) y pasa a ser exactamente (con `US=$'\x1f'`)
   `{{.Id}}US{{.Name}}US{{.Config.Image}}US{{.State.StartedAt}}US{{index .Config.Labels "com.docker.compose.project.working_dir"}}US{{index .Config.Labels "xeon.conservar"}}US{{.HostConfig.AutoRemove}}`.
6. Antes de clasificar o detener **nada**, leer todas las líneas de la salida y exigir: tantas líneas como ids; en
   cada línea exactamente 6 bytes `0x1f`; el primer campo de la línea i igual a `ids[i]` (solo igualdad: **no** validar
   el formato del id; los tests usan ids como `c1`). Partir con `mapfile -t registros <<< "$inspect_out"` (sin
   descartar líneas vacías). Orden literal, con `set -u` vigente:
   1. Primero el conteo:
      `if (( ${#registros[@]} != ${#ids[@]} )); then error "registro malformado: ${#registros[@]} líneas para ${#ids[@]} contenedores"; exit 1; fi`
   2. Después, `for (( i = 0; i < ${#ids[@]}; i++ ))` sobre `linea="${registros[i]}"`: contar separadores con
      `s="${linea//[!$'\x1f']/}"; (( ${#s} == 6 ))` y comparar el primer campo (`${linea%%$'\x1f'*}`) con `${ids[i]}`.
      Si falla cualquiera de las dos:
      `error "registro malformado: línea $((i+1)) de ${#registros[@]} para ${#ids[@]} contenedores (id pedido ${ids[i]})"`
      (a stderr) y `exit 1`. **Prohibido** imprimir la línea leída
   o cualquier campo del registro (`linea`, `nombre`, …): pueden traer escapes ANSI o bytes de control de un label
   hostil. El id que se imprime sale de `docker ps`, no del registro.
7. Recién entonces, el bucle actual (`:169-190`, sin cambios de lógica; se quita `[[ -n "$nombre" ]] || continue` de
   `:168`, que ya no puede activarse), recorriendo exactamente lo validado:
   `for linea in "${registros[@]}"; do IFS=$'\x1f' read -r _id nombre imagen inicio dir conservar autoremove <<< "$linea"; …; done`.
   Prohibido volver a leer `inspect_out` después de validar.

**Paso 4 — verde**, literal:
`env -C $W bash $S/verificar.sh poda-6h-r3 1 'bats tests/test-podar-contenedores.bats && shellcheck -S warning podar-contenedores.sh'` → exit=0 (36/36).

**Commit**: `git -C $W commit --only -m "fix(poda): valida cada registro de docker inspect antes de detener nada y pone topes a PODA_HORAS y a la lista protegida" -m "Un label con | o con salto de línea corría los campos o inventaba un contenedor: podía detener un --rm (y borrar su tmpfs) o un servicio." -- podar-contenedores.sh tests/test-podar-contenedores.bats`

## Tarea final

1. `env -C $W bash $S/verificar.sh poda-6h-r3 final 'command -v red-team-fuzzer && command -v universal-pattern-detector'` → exit 0.
2. `env -C $W bash $S/verificar.sh poda-6h-r3 final 'red-team-fuzzer --base 90caf2c .'` → exit 0.
3. `env -C $W bash $S/verificar.sh poda-6h-r3 final 'universal-pattern-detector --with-semgrep --base 90caf2c .'` → exit 0.
4. `env -C $W bash $S/verificar.sh poda-6h-r3 final 'bats tests/test-podar-contenedores.bats && shellcheck -S warning podar-contenedores.sh && test -z "$(git status --short --untracked-files=no)"'` → exit 0.
Salida 1 de un escáner = hallazgo; cualquier otra distinta de 0 = error de entorno; ambas a `bloqueo.md` y PARA.
Los dos están en `/usr/local/bin` y aceptan `--base` (el arquitecto los corrió hoy así en `shlink-kit-r3`,
`n8n-changedetection-r6` e `isla-propia-sin-muni-r7`, exit 0, «Alcance: diff contra …»).

## Fuera de alcance

- Alerta por salida distinta de 0 de `xeon-podar-contenedores.service` (`OnFailure=`): un label hostil deja la poda en
  salida 1 en cada pasada (falla cerrado, a propósito) y hoy nadie se entera; slug `poda-alerta-fallo`.

- Dueño, entidad y corte de 6 h para dueño muerto (`PODA_HORAS_DUENO`, lectura de `.git`/`HEAD`/`commondir`/candado con
  `read -n 4096` y tope de 16 líneas, guardas de enlaces): slug `poda-6h-dueno`, partiendo del stash y de `poda-6h-r2`.
- `PODA_AHORA` sin tope (`:51`): solo lo fijan los tests; slug `poda-ahora-tope`.
- Instalar en el host (`host/usuario/LEEME.md`): lo hace César tras el merge.

## Sellado forzado (César, 10-dic)

Tras la ronda 5 quedaron solo objeciones menores (texto literal de errores, orden explícito del conteo, aserciones de
stdout, caso `PODA_HORAS=1`, ruta de `bloqueo.md`, `shellcheck` en la tarea final); todas aplicadas en este plan.
Se sella con `ARQ_CRITICA_PLAN=0` por decisión de César del 10-dic.

PLAN_LISTO
