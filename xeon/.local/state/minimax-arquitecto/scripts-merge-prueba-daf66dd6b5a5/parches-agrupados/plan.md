# Plan: parches-agrupados

Rama `feature/parches-agrupados` de `~/Dev/scripts` (cuenta personal `buguenocesar92`), apilada sobre
`feature/automerge-parches` (base `7f6f593`; el 29-nov la rama se avanzó desde `af6526e`, donde había quedado por
error, sin commits propios). Worktree `/home/cesar/ai-worktrees/scripts-agrupados`. El carril `automerge-parches`
(worktree `~/ai-worktrees/scripts-automerge`) ya construyó el automerge en `ci-xeon/cve-merge-gate`: **este carril no
toca `ci-xeon/cve-merge-gate` ni `ci-xeon/despachador.sh`**; lo que el gate tiene que cumplir queda como contrato en
la sección «Contrato con automerge-parches».

Objetivo (mejora c de la lista de automatización): actualizaciones agrupadas semanales, **un PR por repo y ecosistema
con todos los parches**. Entregable: script `agrupar-parches [--entidad muni|personal] [--aplicar <repo>]` en la raíz
de `~/Dev/scripts`, que genera o normaliza el `.github/dependabot.yml` de cada repo: `schedule.interval: weekly`,
`target-branch: develop` y un grupo `parches` con `update-types: ["patch"]` en cada entrada de composer, npm y
github-actions, sin tocar ninguna otra clave. Por defecto solo muestra el diff; `--aplicar <repo>` crea una rama local
con un commit en un worktree de `~/ai-worktrees`, sin push. Tests bats con repos de prueba (git real en
`$BATS_TEST_TMPDIR`, sin red ni GitHub). **No se aplica a ningún repo real en este carril.**

Todo se prototipó fuera del repo (`/tmp/claude-1000/…/scratchpad/ap`, copia del layout de `~/Dev/scripts`): con el
código de referencia de abajo las dos suites nuevas dan **24 ok** (14 + 10), `shellcheck -x` sale 0 y
`red-team-fuzzer --todo` da 0 ALTO / 0 MEDIO. Rojo comprobado: sin el script, 0 de 14; con el script de la Tarea 1,
`agrupar-parches-aplicar.bats` da 1 de 10 (solo pasa la guarda de fsmonitor, que no depende de `--aplicar`). Corrido en
modo diff (solo lectura) sobre los repos reales: ver «Repos que cambiarían». Los tests son el contrato y el código de
referencia la implementación validada: **transcribir, no rediseñar**.

## Diagnóstico

### Cómo están hoy los dependabot.yml (medido el 28-nov, solo lectura)
- `~/Dev/muni`: 39 checkouts, 24 con `.github/dependabot.yml` (3 son worktrees: `ferias-api-despliegue-20261026`,
  `seguridad-graneros-mfa` con `.git` archivo). `~/Dev/personal`: 117 checkouts, 14 con el archivo (3 worktrees `wt-*`).
- Todos los existentes ya tienen `interval: weekly` y `target-branch: develop` salvo
  `personal/hefesto-studio-docker/.github/dependabot.yml:4-9` (sin `target-branch`; y en su `develop` ni siquiera está
  el archivo, solo en la copia de trabajo).
- Grupos: composer y npm usan `menores` con `update-types: [minor, patch]`
  (`muni/licencias-graneros/.github/dependabot.yml:14-17`, igual en ferias, web, seguridad…) o `dependencias-menores`
  (`personal/hefesto-laravel-shared/.github/dependabot.yml:13-15`); github-actions usa `acciones`/`actions` con
  `patterns: ["*"]` y **mayores incluidas** (`licencias-graneros:26-27`). Ningún repo tiene un grupo de solo parches:
  hoy un parche viaja en el mismo PR que los minors (y que los mayores transitivos: memoria
  `dependabot-menores-arrastra-mayores`, spatie/laravel-permission 7→8 dentro de «menores»), así que nunca se puede
  fusionar solo.
- Dependabot mete cada dependencia en **el primer grupo que la acepta** («If a dependency matches more than one rule,
  it's included in the first group that it matches», docs de `groups` en dependabot-options-reference). Por eso
  `parches` tiene que ir **primero** dentro de `groups`: detrás de `menores` nunca recibiría nada.
- Claves que no se deben tocar y existen: `registries` arriba y `registries: "*"` en composer
  (`muni/web-graneros/.github/dependabot.yml:32-37,46`, secreto por referencia `${{secrets.COMPOSER_GH_TOKEN}}`),
  `directories` (`muni/laravel-muni-ui/.github/dependabot.yml:21`, `muni/plataforma-graneros/...:36,60`), `ignore`
  (`muni/network_discovery/...:15`, `plataforma-graneros:47`), `commit-message` (`hefesto-studio-docker:8-9`),
  `open-pull-requests-limit`, `day`, comentarios y líneas vacías. Otros ecosistemas presentes: pip, uv, docker,
  docker-compose (`dahua-*`, `network_discovery`, `plataforma`, `inventario`, scaffold): quedan intactos.
- Repos sin archivo cuyo composer.json declara `repositories` (paquetes privados de la entidad): un dependabot.yml sin
  `registries` haría fallar el job de composer ENTERO (`muni/web-graneros/.github/dependabot.yml:5-21` lo documenta:
  `git_dependencies_not_reachable`). Generarlo a ciegas rompería; hay que dejarlos para César.

### yq (verificado)
- `/home/cesar/.local/bin/yq` = `yq (https://github.com/mikefarah/yq/) version v4.54.3`. Conserva comentarios pero
  **borra las líneas vacías** (`yq '.' ferias-api-graneros/.github/dependabot.yml` pierde 4). Se protegen como un
  comentario marcador antes y se restauran después; el resultado se valida contra la misma regla aplicada sin el
  truco (JSON igual), así que un archivo raro (bloque `|` con vacías) sale `error`, no un archivo distinto.
- Además yq **reformatea**: re-sangra una secuencia sin sangría (`updates:\n- package-ecosystem`), colapsa los espacios
  antes de un comentario en línea (`"/"   # raíz` → `"/" # raíz`) y, cuando agrega `groups` a una entrada que termina
  en línea vacía seguida de comentario, deja la vacía antes del grupo nuevo y a veces la duplica (medido en
  `personal/hefesto-scaffold`, `develop:.github/dependabot.yml:19-22,44-47`). Por eso el resultado se valida también
  línea a línea: solo pueden desaparecer líneas `interval:` y solo pueden aparecer las líneas de la regla; si no →
  `manual` «yq reformatea el archivo…» y no se toca (6 repos de personal caen ahí hoy).
- En yq un literal después de un `select` vacío **igual se emite** (`yq -n 'select(false) | "z"'` imprime `z`): la
  detección de conflictos se hace con `jq` (1.8.1) sobre el JSON que da yq.

### Lo que ya existe y se reutiliza
- Neutralización de git en repos de la entidad, misma línea que `drive-reporter:6` y `publicar-ramas/commitear.sh:4`
  (`GIT_CONFIG_COUNT=1 … core.fsmonitor … GIT_NO_LAZY_FETCH=1`; memoria `detectores-rce-fsmonitor-corregido`).
- Un `GIT_DIR`/`GIT_WORK_TREE`/`GIT_INDEX_FILE` heredado (script llamado desde un hook) redirige todo `git -C`: se
  hace `unset` al inicio.
- Ayudante de repos git de prueba al estilo de `publicar-ramas/tests/ayudante.bash:5-15` (`GIT_CONFIG_GLOBAL` propio,
  `GIT_CONFIG_NOSYSTEM=1`, origen bare).
- No hay ningún script previo que escriba dependabot.yml (`grep -ril dependabot` en el repo: solo `gate-8a51.sh:89` y
  `produccion-2026-10-1{3,4}.sh`, que excluyen el check «Dependabot» al mirar CI, y `ci-xeon/cve-merge-gate`).

### Línea base
`bats tests/ publicar-ramas/tests/ ci-xeon/tests/` en el worktree: resultado en
`.superpowers/minimax/parches-agrupados/linea-base.txt` y sus rojos (nombres ordenados) en `linea-base-rojos.txt`,
medidos antes de sellar (29-nov, sobre `7f6f593`, por `carga-segura`): `1..365`, 362 ok y **3 rojos preexistentes**,
ajenos a este carril (son de la suite de `copilot-review`: «bytes NUL en el diff…», «contrato: ruta con salto de
línea…», «lockfile con salto de línea en la ruta…»). La verificación final exige exactamente esos rojos; no hay que
arreglarlos aquí.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un script lineal (enumerar → evaluar → mostrar o aplicar) con
  una sola regla de normalización expresada como un programa de yq; una tabla de estados en texto basta. Un
  Strategy por ecosistema o un Command para `--aplicar` serían patternitis.

## Contrato del script (vale para todas las tareas)

- Uso: `agrupar-parches [--entidad muni|personal] [--aplicar <repo>]`. Opción desconocida, entidad distinta de
  `muni|personal`, `--entidad`/`--aplicar` sin valor, `--aplicar` sin `--entidad` o con nombre fuera de
  `^[A-Za-z0-9][A-Za-z0-9._-]*$` → **2** con el motivo en stderr.
- Al inicio: `unset GIT_DIR GIT_WORK_TREE GIT_INDEX_FILE GIT_OBJECT_DIRECTORY GIT_ALTERNATE_OBJECT_DIRECTORIES
  GIT_COMMON_DIR` y la neutralización de fsmonitor.
- Requiere yq v4 de mikefarah (`YQ_BIN`, defecto `yq`) y jq: si `--version` no dice `mikefarah/yq` y `version v4.` →
  **1** «se necesita yq v4 de mikefarah», sin salida en stdout; sin `jq` en el PATH → **1** «se necesita jq», igual.
- Variables: `AGRUPAR_DEV` (defecto `~/Dev`), `AGRUPAR_WT_DIR` (defecto `~/ai-worktrees`), `AGRUPAR_EXCLUIDOS`
  (defecto `seguridad-graneros`, lo lleva otra sesión).
- Repos: `$AGRUPAR_DEV/<entidad>/*` con `.git` **directorio real** (un `.git` archivo es un worktree y un `.git`
  enlace puede apuntar a otra entidad: se omiten), nombre válido, `realpath` dentro de la carpeta de su entidad y
  `git rev-parse --git-common-dir` = `<repo>/.git` (un enlace no cruza muni/personal). Sin `--entidad`: muni y
  personal, cada línea con su prefijo.
- Se evalúa la rama de integración, no la copia de trabajo: `refs/heads/develop`, si no `refs/remotes/origin/develop`
  (sin fetch). Sin ninguna → `sin-develop`.
- Regla por entrada con `package-ecosystem` ∈ {composer, npm, github-actions}: `schedule.interval = "weekly"` (el resto
  de `schedule` queda), `target-branch = develop` si falta, y `groups.parches = {patterns: ["*"], update-types:
  ["patch"]}` como **primer** grupo (los demás grupos siguen en su orden). Ninguna otra clave cambia; las demás
  entradas (pip, uv, docker…) y las claves de arriba (`registries`) quedan byte a byte, y se comprueba: en el diff
  solo pueden quitarse líneas `interval:` y agregarse `interval: weekly`, `target-branch: develop`, `schedule:`,
  `groups:`, `parches:`, `patterns: ["*"]`, `update-types: ["patch"]`.
- Falla cerrado (`manual`, archivo intacto): `.github` o `.github/dependabot.yml` como enlace simbólico en la ref
  base (modo `120000` en `git ls-tree`: `--aplicar` escribiría a través del enlace, fuera del worktree) o `.github` que
  no es un directorio;
  `target-branch` explícito distinto de `develop`; un grupo `parches` que
  ya existe con otro contenido o que no es el primero; yq reformateando más allá de la regla. YAML ilegible o sin
  `updates` lista → `error`.
- Sin archivo en develop: se genera uno con composer (si hay `composer.json`), npm (si hay `package.json`) y
  github-actions (si hay `.github/workflows/`), todos con `directory: "/"`, `day: monday`, el grupo `parches` primero
  y un grupo `menores` (`update-types: ["minor"]`) después, como en los repos existentes; las mayores quedan sueltas
  (sin `menores`, cada minor abriría su propio PR). Sin
  ninguno → `sin-ecosistemas`. `composer.json` con `repositories` o ilegible → `manual` (hacen falta `registries` con
  un secreto, a mano).
- Modo por defecto (diff): por repo una línea `"<entidad>/<repo>\t<estado>\t<detalle>"` (estados `cambia`, `nuevo`,
  `al-dia`, `manual`, `sin-develop`, `sin-ecosistemas`, `excluido`, `error`; detalle de `cambia`/`nuevo` = la ref
  base), luego el `diff -u` con etiquetas `a/<entidad>/<repo>/.github/dependabot.yml` / `b/…` para `cambia` y `nuevo`,
  y al final `resumen: cambia=N nuevo=N al-dia=N manual=N sin-develop=N sin-ecosistemas=N excluido=N error=N`. Sale
  **1** si hubo algún `error`, si no 0. No escribe nada fuera de su temporal.
- `--aplicar <repo>` (Tarea 2): `al-dia`/`sin-ecosistemas` → 0 «nada que aplicar» sin worktree; `manual`, `error`,
  `sin-develop`, `excluido` o repo inexistente → 1 sin worktree; worktree `$AGRUPAR_WT_DIR/agrupar-parches-<repo>` o
  rama `chore/dependabot-parches-agrupados` ya existentes, u otro `--aplicar` en curso sobre el mismo repo (candado
  `flock` en `<repo>/.git/agrupar-parches.lock`) → **3** sin tocar nada. Si no: diff, `git worktree add
  --no-track -b <rama> <wt> <ref base>` (si falla, p. ej. un hook post-checkout, se quitan worktree y rama → 1),
  escribe el archivo, `git add` + `git commit --only -- .github/dependabot.yml` (mensaje en
  español con el porqué, sin atribución a IA; los hooks del repo corren: son de César y son los que deciden si el
  commit entra, y por eso mismo el script no puede prometer nada sobre lo que haga un hook), y una línea
  `aplicado\t<entidad>/<repo>\trama=…\tworktree=…\tcommit=<sha corto>\tsin push`. Si escribir el archivo, `git add` o el commit fallan (hook) se quitan
  worktree y rama → 1. Nunca push, PR, fetch ni `gh`; el checkout principal (rama, HEAD, índice) no cambia.

## Contrato con automerge-parches (lo que `ci-xeon/cve-merge-gate` debe cumplir; este carril no lo toca)

El PR que produce esta configuración: autor `dependabot[bot]`, base `develop`, rama
`dependabot/<composer|npm_and_yarn|github_actions>/develop/parches-<sufijo>`, título «… bump the parches group …».

- **C1. Todo o nada.** Se fusiona solo si **todos** los paquetes que cambia su lockfile (transitivos incluidos,
  calculados del diff base↔head del lock, no del título ni del cuerpo) son de nivel parche; en 0.x un cambio de
  menor cuenta como mayor. Un solo paquete no-parche, un paquete que se agrega o se quita del lock, o un PR sin
  lockfile validado (librerías sin `composer.lock`) → revisión humana del PR entero (nunca fusión parcial ni
  rehacerlo).
- **C2. El nombre del grupo no autoriza nada.** `parches` es una pista de dependabot, no una garantía (un parche puede
  arrastrar un minor transitivo): el gate decide por el lock, igual que con «menores».
- **C3. CI verde estricto** sobre el head leído justo antes de fusionar (`--match-head-commit`): todos los check-runs
  completados en success/skipped (cancelled, neutral, pending, ausente = no verde), **al menos uno en success** (un
  workflow que se salta entero para dependabot no es CI verde) y todos los estados de commit en success.
- **C4. Identidad y alcance.** Commits de `dependabot[bot]` con firma verificada de GitHub; solo manifiestos y
  lockfiles de composer/npm; head y base en el mismo repo.
- **C5. Fusión** por `merge-gated.sh`: merge commit a `develop`, rama conservada, nunca `main`, entidad separada
  (token y dueño de `cmg_configurar`).
- **C6. github-actions queda para César**: el gate rechaza `dependabot/github_actions/*` (no valida SHAs de acciones);
  el grupo `parches` de actions solo junta esos PR en uno.

Estado (29-nov, leído en esta misma rama, que ya contiene los commits `009f178`…`ec11d63` de automerge-parches): el
gate construido cubre C1, C2 y C4–C6: `ci-xeon/cve-merge-gate:982-1003` (`cmg_pr_elegible_dependabot`: base
`develop`, rama `^dependabot/(composer|npm_and_yarn)/`, head y base en el mismo repo, commits de `dependabot[bot]`
con firma verificada, «el título y el cuerpo no deciden nada»), `:229` (paquetes del diff del lock) y `:468-469`
(búsqueda `author:app/dependabot`); github_actions queda fuera por la expresión de la rama. **Brecha abierta (C3):**
`cmg_estado_ci` (`ci-xeon/cve-merge-gate:408-419`) da `verde` con todos los check-runs en `skipped`
(`all(.[]; .conclusion|IN("success","skipped"))`); falta exigir al menos un `success` antes de fusionar un PR de
dependabot. Este carril no lo corrige (no toca el gate): queda como pendiente para César o para una ronda del carril
automerge-parches. Si el gate cambia, estas seis condiciones son las que no se pueden aflojar.

## Reglas para el constructor (todas las tareas)
- Solo se crean `agrupar-parches`, `tests/agrupar-parches-ayudante.bash`, `tests/agrupar-parches.bats` y
  `tests/agrupar-parches-aplicar.bats`. No tocar `ci-xeon/**` (en particular `cve-merge-gate` y `despachador.sh`), ni
  ningún repo de `~/Dev/muni` o `~/Dev/personal`, ni correr el script contra ellos.
- Commits locales por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, **sin** atribución a
  IA ni `Co-Authored-By`. Nada de push, PR, `gh`, timers, systemd ni cron.
- Antes de implementar cada tarea, escribir sus tests y registrar el rojo con `verificar.sh … --rojo`.
- `chmod +x agrupar-parches`. `shellcheck -x` en 0 al cerrar cada tarea.

## Tarea 1: modo diff — evaluar, normalizar y generar sin escribir nada

Archivos nuevos: `agrupar-parches` (ejecutable), `tests/agrupar-parches-ayudante.bash`, `tests/agrupar-parches.bats`.

Contrato: todo el «Contrato del script» salvo `--aplicar` (en esta tarea `--aplicar` solo se valida en el parseo; su
bloque llega en la Tarea 2, así que `WT_DIR` y `RAMA` todavía no existen).

Ayudante (archivo completo, `tests/agrupar-parches-ayudante.bash`):

```bash
# agrupar-parches-ayudante: repos de prueba con develop y un origen bare, sin la config git del usuario.
# shellcheck disable=SC2034,SC2016,SC2154  # los fixtures los usan las suites que cargan este archivo, los ${{…}} son literales de dependabot y $output lo define bats
RAIZ="$(cd "$(dirname "${BATS_TEST_FILENAME}")/.." && pwd)"
AP="$RAIZ/agrupar-parches"
export RAIZ AP

ap_entorno() {
  export GIT_CONFIG_GLOBAL="$BATS_TEST_TMPDIR/gitconfig"
  export GIT_CONFIG_NOSYSTEM=1
  git config --global user.name "Prueba"
  git config --global user.email "prueba@example.invalid"
  git config --global init.defaultBranch main
  git config --global advice.detachedHead false
  export AGRUPAR_DEV="$BATS_TEST_TMPDIR/dev"
  export AGRUPAR_WT_DIR="$BATS_TEST_TMPDIR/wt"
  export AGRUPAR_EXCLUIDOS="seguridad-graneros"
  unset YQ_BIN
  mkdir -p "$AGRUPAR_DEV/muni" "$AGRUPAR_DEV/personal" "$BATS_TEST_TMPDIR/origen"
  command -v yq >/dev/null && [[ "$(yq --version)" == *mikefarah* ]] || skip "sin yq v4 de mikefarah"
}

# repo_con <entidad> <nombre> [<ruta=contenido>...]: checkout principal con main y develop iguales y origen bare
# (origin/develop publicado). Cada archivo se escribe con printf '%b' (así un fixture lleva \n).
repo_con() {
  local ent="$1" nombre="$2" r par; shift 2
  r="$AGRUPAR_DEV/$ent/$nombre"
  git init -q "$r"
  echo "# $nombre" > "$r/README.md"
  for par in "$@"; do
    mkdir -p "$(dirname "$r/${par%%=*}")"
    printf '%b' "${par#*=}" > "$r/${par%%=*}"
  done
  git -C "$r" add -A
  git -C "$r" commit -q -m base
  git -C "$r" branch develop
  git init -q --bare "$BATS_TEST_TMPDIR/origen/$ent-$nombre.git"
  git -C "$r" remote add origin "$BATS_TEST_TMPDIR/origen/$ent-$nombre.git"
  git -C "$r" push -q origin main develop
}

# Fixture con la forma real de los repos municipales (menores + acciones, comentarios y líneas vacías).
DEP_MENORES='# Las actualizaciones entran por develop.
version: 2
updates:
  - package-ecosystem: composer
    target-branch: develop
    directory: "/"
    registries: "*"
    schedule:
      interval: weekly
      day: monday
    open-pull-requests-limit: 5
    # Menores y parches en un solo PR.
    groups:
      menores:
        patterns: ["*"]
        update-types: [minor, patch]

  # Las acciones también.
  - package-ecosystem: github-actions
    target-branch: develop
    directory: "/"
    schedule:
      interval: weekly
      day: monday
    groups:
      acciones:
        patterns: ["*"]

  - package-ecosystem: pip
    directory: "/"
    schedule:
      interval: daily
registries:
  github-ecosistema:
    type: git
    url: https://github.com
    username: x-access-token
    password: ${{secrets.COMPOSER_GH_TOKEN}}
'

# El mismo fixture ya normalizado (lo que agrupar-parches debe producir byte a byte).
DEP_MENORES_NORMALIZADO='# Las actualizaciones entran por develop.
version: 2
updates:
  - package-ecosystem: composer
    target-branch: develop
    directory: "/"
    registries: "*"
    schedule:
      interval: weekly
      day: monday
    open-pull-requests-limit: 5
    # Menores y parches en un solo PR.
    groups:
      parches:
        patterns: ["*"]
        update-types: ["patch"]
      menores:
        patterns: ["*"]
        update-types: [minor, patch]

  # Las acciones también.
  - package-ecosystem: github-actions
    target-branch: develop
    directory: "/"
    schedule:
      interval: weekly
      day: monday
    groups:
      parches:
        patterns: ["*"]
        update-types: ["patch"]
      acciones:
        patterns: ["*"]

  - package-ecosystem: pip
    directory: "/"
    schedule:
      interval: daily
registries:
  github-ecosistema:
    type: git
    url: https://github.com
    username: x-access-token
    password: ${{secrets.COMPOSER_GH_TOKEN}}
'

# linea_de <repo-rel>: la línea de estado de un repo en la salida ("muni/x<TAB>estado<TAB>detalle").
linea_de() { printf '%s\n' "$output" | grep -P "^\Q$1\E\t" || true; }
```

Test (archivo completo, `tests/agrupar-parches.bats`):

```bash
#!/usr/bin/env bats
# agrupar-parches, tarea 1: modo diff (por defecto, no escribe nada). Cada repo de una entidad se evalúa contra su
# develop: grupo `parches` (solo parches) primero en composer/npm/github-actions, semanal, target-branch develop, sin
# tocar otras claves; archivo nuevo cuando no hay; falla cerrado ante una decisión explícita distinta.
bats_require_minimum_version 1.5.0
load agrupar-parches-ayudante

setup() { ap_entorno; }

@test "uso: opción desconocida, entidad inválida y --aplicar sin entidad o con nombre raro salen con 2" {
  run --separate-stderr "$AP" --otra
  [ "$status" -eq 2 ]; [[ "$stderr" == *"opción desconocida: --otra"* ]]
  run --separate-stderr "$AP" --entidad hefesto
  [ "$status" -eq 2 ]; [[ "$stderr" == *"entidad inválida: hefesto"* ]]
  run --separate-stderr "$AP" --entidad
  [ "$status" -eq 2 ]; [[ "$stderr" == *"falta el valor de --entidad"* ]]
  run --separate-stderr "$AP" --aplicar demo
  [ "$status" -eq 2 ]; [[ "$stderr" == *"--aplicar exige --entidad"* ]]
  run --separate-stderr "$AP" --entidad muni --aplicar ../personal/x
  [ "$status" -eq 2 ]; [[ "$stderr" == *"nombre de repo inválido"* ]]
  run --separate-stderr "$AP" --entidad muni --aplicar
  [ "$status" -eq 2 ]; [[ "$stderr" == *"falta el repo de --aplicar"* ]]
}

@test "sin yq v4 de mikefarah (ausente o el de Python) o sin jq sale con 1 y no evalúa nada" {
  repo_con muni demo composer.json='{}'
  run --separate-stderr env YQ_BIN="$BATS_TEST_TMPDIR/no-existe" "$AP" --entidad muni
  [ "$status" -eq 1 ]; [[ "$stderr" == *"se necesita yq v4 de mikefarah"* ]]; [ -z "$output" ]
  printf '#!/usr/bin/env bash\necho "yq 3.4.3"\n' > "$BATS_TEST_TMPDIR/yq-python"; chmod +x "$BATS_TEST_TMPDIR/yq-python"
  run --separate-stderr env YQ_BIN="$BATS_TEST_TMPDIR/yq-python" "$AP" --entidad muni
  [ "$status" -eq 1 ]; [[ "$stderr" == *"se necesita yq v4 de mikefarah"* ]]; [ -z "$output" ]
  # sin jq en el PATH (solo bash): tampoco evalúa nada
  mkdir -p "$BATS_TEST_TMPDIR/solo-bash"; ln -s "$(command -v bash)" "$BATS_TEST_TMPDIR/solo-bash/bash"
  run --separate-stderr env PATH="$BATS_TEST_TMPDIR/solo-bash" YQ_BIN="$(command -v yq)" "$AP" --entidad muni
  [ "$status" -eq 1 ]; [[ "$stderr" == *"se necesita jq"* ]]; [ -z "$output" ]
}

@test "el grupo parches entra primero en composer y actions; comentarios, vacías, registries y pip intactos" {
  repo_con muni demo ".github/dependabot.yml=$DEP_MENORES"
  run --separate-stderr "$AP" --entidad muni
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(linea_de muni/demo)" = "muni/demo	cambia	refs/heads/develop" ] || { echo "$output"; return 1; }
  # el diff solo agrega: 3 líneas por entrada composer/actions, ninguna línea quitada
  [ "$(printf '%s\n' "$output" | grep -c '^+  ')" -eq 6 ] || { echo "$output"; return 1; }
  [[ "$output" == *"+      parches:"* ]]
  salida="$output"
  run ! grep -qE '^-[^-]' <<<"$salida"
  # aplicar el diff al original da exactamente el normalizado esperado
  printf '%s' "$DEP_MENORES" > "$BATS_TEST_TMPDIR/orig.yml"
  printf '%s\n' "$salida" | sed -n '/^--- a\/muni\/demo/,/^resumen:/p' | sed '$d' > "$BATS_TEST_TMPDIR/d.patch"
  patch -s -o "$BATS_TEST_TMPDIR/res.yml" "$BATS_TEST_TMPDIR/orig.yml" < "$BATS_TEST_TMPDIR/d.patch"
  diff <(printf '%s' "$DEP_MENORES_NORMALIZADO") "$BATS_TEST_TMPDIR/res.yml"
  # nada escrito en el repo
  [ -z "$(git -C "$AGRUPAR_DEV/muni/demo" status --porcelain)" ]
  [ ! -e "$AGRUPAR_WT_DIR" ]
  [[ "$salida" == *"resumen: cambia=1 nuevo=0 al-dia=0 manual=0 sin-develop=0 sin-ecosistemas=0 excluido=0 error=0"* ]]
}

@test "idempotente: un archivo ya normalizado queda al-dia, sin diff" {
  repo_con muni demo ".github/dependabot.yml=$DEP_MENORES_NORMALIZADO"
  run --separate-stderr "$AP" --entidad muni
  [ "$status" -eq 0 ]
  [ "$(linea_de muni/demo)" = "muni/demo	al-dia	" ] || { echo "$output"; return 1; }
  run ! grep -q '^---' <<<"$output"
}

@test "intervalo distinto pasa a weekly conservando el día; target-branch ausente pasa a develop" {
  repo_con personal p ".github/dependabot.yml=version: 2\nupdates:\n  - package-ecosystem: npm\n    directory: \"/\"\n    schedule:\n      interval: daily\n      time: \"06:00\"\n    open-pull-requests-limit: 2\n"
  run --separate-stderr "$AP" --entidad personal
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [[ "$output" == *"-      interval: daily"* && "$output" == *"+      interval: weekly"* ]] || { echo "$output"; return 1; }
  [[ "$output" == *'+    target-branch: develop'* ]]
  [[ "$output" == *'      time: "06:00"'* ]]
  [[ "$output" == *'+        update-types: ["patch"]'* ]]
  run ! grep -q '^-    open-pull-requests-limit' <<<"$output"
}

@test "parches ya presente pero no primero, o con otro contenido: manual y sin diff" {
  repo_con muni orden ".github/dependabot.yml=version: 2\nupdates:\n  - package-ecosystem: composer\n    directory: \"/\"\n    target-branch: develop\n    schedule:\n      interval: weekly\n    groups:\n      menores:\n        update-types: [minor]\n      parches:\n        patterns: [\"*\"]\n        update-types: [\"patch\"]\n"
  repo_con muni distinto ".github/dependabot.yml=version: 2\nupdates:\n  - package-ecosystem: composer\n    directory: \"/\"\n    target-branch: develop\n    schedule:\n      interval: weekly\n    groups:\n      parches:\n        patterns: [\"laravel/*\"]\n        update-types: [\"patch\"]\n"
  run --separate-stderr "$AP" --entidad muni
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(linea_de muni/orden)" = "muni/orden	manual	grupo parches no es el primero en composer:/" ] || { echo "$output"; return 1; }
  [ "$(linea_de muni/distinto)" = "muni/distinto	manual	grupo parches distinto en composer:/" ] || { echo "$output"; return 1; }
  salida="$output"
  run ! grep -qE 'b/muni/(distinto|orden)' <<<"$salida"
}

@test "si yq reformatea más allá de la regla (sangría, espacios de un comentario): manual, no cambia" {
  repo_con muni sangria ".github/dependabot.yml=version: 2\nupdates:\n- package-ecosystem: npm\n  directory: \"/\"\n  target-branch: develop\n  schedule:\n    interval: weekly\n- package-ecosystem: pip\n  directory: \"/\"\n  schedule:\n    interval: weekly\n"
  repo_con muni comentario ".github/dependabot.yml=version: 2\nupdates:\n  - package-ecosystem: npm\n    directory: \"/\"   # raíz\n    target-branch: develop\n    schedule:\n      interval: weekly\n"
  run --separate-stderr "$AP" --entidad muni
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(linea_de muni/sangria)" = "muni/sangria	manual	yq reformatea el archivo más allá de la regla (sangría o comentarios)" ] || { echo "$output"; return 1; }
  [ "$(linea_de muni/comentario | cut -f2)" = manual ] || { echo "$output"; return 1; }
  salida="$output"
  run ! grep -qE 'b/muni/(sangria|comentario)' <<<"$salida"
}

@test "target-branch explícito distinto de develop: manual, el repo no se toca" {
  repo_con muni amain ".github/dependabot.yml=version: 2\nupdates:\n  - package-ecosystem: github-actions\n    directory: \"/\"\n    target-branch: main\n    schedule:\n      interval: weekly\n"
  run --separate-stderr "$AP" --entidad muni
  [ "$status" -eq 0 ]
  [ "$(linea_de muni/amain)" = "muni/amain	manual	target-branch main en github-actions:/" ] || { echo "$output"; return 1; }
  [[ "$output" == *"manual=1"* ]]
}

@test "YAML inválido o sin updates: error y la corrida sale con 1" {
  repo_con muni roto ".github/dependabot.yml=version: 2\nupdates: [\n"
  repo_con muni vacio ".github/dependabot.yml=version: 2\n"
  run --separate-stderr "$AP" --entidad muni
  [ "$status" -eq 1 ]
  [ "$(linea_de muni/roto | cut -f2)" = error ]
  [ "$(linea_de muni/vacio | cut -f2)" = error ]
  [[ "$output" == *"error=2"* ]]
}

@test "se evalúa develop, no la copia de trabajo; sin develop local vale origin/develop; sin ninguno, sin-develop" {
  repo_con muni wt ".github/dependabot.yml=$DEP_MENORES_NORMALIZADO"
  printf 'basura: [\n' > "$AGRUPAR_DEV/muni/wt/.github/dependabot.yml"        # cambio sin commitear
  repo_con muni remoto ".github/dependabot.yml=$DEP_MENORES"
  git -C "$AGRUPAR_DEV/muni/remoto" branch -q -D develop
  repo_con muni solo-main composer.json='{}'
  git -C "$AGRUPAR_DEV/muni/solo-main" branch -q -D develop
  git -C "$AGRUPAR_DEV/muni/solo-main" push -q origin --delete develop
  git -C "$AGRUPAR_DEV/muni/solo-main" fetch -q --prune origin
  run --separate-stderr "$AP" --entidad muni
  [ "$status" -eq 0 ] || { echo "$output $stderr"; return 1; }
  [ "$(linea_de muni/wt | cut -f2)" = al-dia ] || { echo "$output"; return 1; }
  [ "$(linea_de muni/remoto)" = "muni/remoto	cambia	refs/remotes/origin/develop" ] || { echo "$output"; return 1; }
  [ "$(linea_de muni/solo-main | cut -f2)" = sin-develop ]
}

@test "entidades separadas; worktrees (.git archivo) y excluidos no se evalúan" {
  repo_con muni m composer.json='{}'
  repo_con personal p composer.json='{}'
  repo_con muni seguridad-graneros ".github/dependabot.yml=$DEP_MENORES"
  git -C "$AGRUPAR_DEV/muni/m" worktree add -q -b otra "$AGRUPAR_DEV/muni/m-wt" develop
  ln -s "$AGRUPAR_DEV/personal/p" "$AGRUPAR_DEV/muni/enlace-a-personal"     # un enlace no cruza entidades
  mkdir -p "$AGRUPAR_DEV/muni/git-ajeno"; ln -s "$AGRUPAR_DEV/personal/p/.git" "$AGRUPAR_DEV/muni/git-ajeno/.git"
  run --separate-stderr "$AP" --entidad muni
  [ "$status" -eq 0 ]
  [ -n "$(linea_de muni/m)" ]; [ -z "$(linea_de personal/p)" ]; [ -z "$(linea_de muni/m-wt)" ]
  [ -z "$(linea_de muni/enlace-a-personal)" ]; [ -z "$(linea_de muni/git-ajeno)" ]
  [ "$(linea_de muni/seguridad-graneros)" = "muni/seguridad-graneros	excluido	lo lleva otra sesión" ]
  run ! grep -q 'b/muni/seguridad-graneros' <<<"$output"
  run --separate-stderr "$AP" --entidad personal
  [ -n "$(linea_de personal/p)" ]; [ -z "$(linea_de muni/m)" ]
  run --separate-stderr "$AP"
  [ -n "$(linea_de personal/p)" ]; [ -n "$(linea_de muni/m)" ]
}

@test "sin dependabot.yml: archivo nuevo con los ecosistemas de develop; sin ninguno, sin-ecosistemas" {
  repo_con muni nuevo composer.json='{"require":{}}' package.json='{}' .github/workflows/ci.yml='on: push\n'
  repo_con muni solo-npm package.json='{}'
  repo_con muni docs docs/a.md='x'
  run --separate-stderr "$AP" --entidad muni
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(linea_de muni/nuevo)" = "muni/nuevo	nuevo	refs/heads/develop" ] || { echo "$output"; return 1; }
  [ "$(linea_de muni/docs | cut -f2)" = sin-ecosistemas ]
  printf '%s\n' "$output" | sed -n '/^+++ b\/muni\/nuevo/,/^muni\//p' | grep '^+' | grep -v '^+++' | sed 's/^+//' \
    > "$BATS_TEST_TMPDIR/n.yml"
  [ "$(yq -r '[.updates[]["package-ecosystem"]] | join(",")' "$BATS_TEST_TMPDIR/n.yml")" = "composer,npm,github-actions" ]
  # parches primero (solo parches), luego menores (solo menores): las mayores quedan sueltas
  [ "$(yq -r '[.updates[] | .["target-branch"] + "/" + .schedule.interval + "/" + (.groups | keys | join("+")) + "/" + (.groups.parches["update-types"] | join("+")) + "/" + (.groups.menores["update-types"] | join("+"))] | unique | join(",")' "$BATS_TEST_TMPDIR/n.yml")" = "develop/weekly/parches+menores/patch/minor" ]
  printf '%s\n' "$output" | sed -n '/^+++ b\/muni\/solo-npm/,/^resumen/p' | grep -q '^+  - package-ecosystem: npm$'
  run ! grep -q '^+  - package-ecosystem: composer' < <(printf '%s\n' "$output" | sed -n '/^+++ b\/muni\/solo-npm/,/^resumen/p')
}

@test "composer.json con repositories propios o ilegible: no se genera (manual, faltan registries con secreto)" {
  repo_con muni privado composer.json='{"repositories":[{"type":"vcs","url":"https://github.com/muni-graneros/laravel-muni-mfa"}]}'
  repo_con muni ilegible composer.json='{"require": '
  run --separate-stderr "$AP" --entidad muni
  [ "$status" -eq 0 ]
  [[ "$(linea_de muni/privado)" == "muni/privado	manual	composer.json declara repositories propios"* ]] || { echo "$output"; return 1; }
  [ "$(linea_de muni/ilegible | cut -f2)" = manual ] || { echo "$output"; return 1; }
  salida="$output"
  run ! grep -qE 'b/muni/(privado|ilegible)' <<<"$salida"
}

@test ".github o dependabot.yml como enlace simbólico, o .github que no es directorio: manual, sin diff" {
  repo_con muni dir-enlace composer.json='{}'
  r="$AGRUPAR_DEV/muni/dir-enlace"; mkdir -p "$BATS_TEST_TMPDIR/fuera"
  ln -s "$BATS_TEST_TMPDIR/fuera" "$r/.github"
  git -C "$r" add .github; git -C "$r" commit -q -m enlace; git -C "$r" branch -q -f develop HEAD
  repo_con muni archivo-enlace composer.json='{}' otro.yml='version: 2\nupdates: []\n'
  r="$AGRUPAR_DEV/muni/archivo-enlace"; mkdir -p "$r/.github"
  ln -s ../otro.yml "$r/.github/dependabot.yml"
  git -C "$r" add .github; git -C "$r" commit -q -m enlace; git -C "$r" branch -q -f develop HEAD
  repo_con muni plano composer.json='{}' .github='no soy un directorio\n'
  run --separate-stderr "$AP" --entidad muni
  [ "$status" -eq 0 ] || { echo "$output $stderr"; return 1; }
  [ "$(linea_de muni/plano)" = "muni/plano	manual	.github no es un directorio" ] || { echo "$output"; return 1; }
  [ "$(linea_de muni/dir-enlace)" = "muni/dir-enlace	manual	.github o .github/dependabot.yml es un enlace simbólico" ] || { echo "$output"; return 1; }
  [ "$(linea_de muni/archivo-enlace | cut -f2)" = manual ] || { echo "$output"; return 1; }
  salida="$output"
  run ! grep -qE 'b/muni/(dir-enlace|archivo-enlace|plano)' <<<"$salida"
}
```

Código de referencia (archivo completo `agrupar-parches` al cerrar la Tarea 1):

```bash
#!/usr/bin/env bash
# agrupar-parches: normaliza el .github/dependabot.yml de los repos de una entidad para que los parches de cada
# ecosistema (composer, npm, github-actions) lleguen juntos en UN PR semanal por ecosistema (grupo `parches`,
# primero de la lista: dependabot mete cada dependencia en el primer grupo que la acepta), contra `develop`.
# Ese PR es el que cve-merge-gate (carril automerge-parches) fusiona solo si TODO paquete de su lock es parche y el
# CI está verde estricto; el resto queda para César. Sin push ni PR: --aplicar deja una rama local en un worktree.
# Uso: agrupar-parches [--entidad muni|personal] [--aplicar <repo>]   (sin --aplicar: muestra el diff, no escribe)
# Salida: 0 ok · 1 fallo (yq ausente, repo inválido, estado manual/error) · 2 uso incorrecto · 3 worktree o rama ya existen
set -euo pipefail
export LC_ALL=C
# Repos propios igual: git no ejecuta su fsmonitor ni descarga objetos perezosos (detectores-rce-fsmonitor-corregido).
export GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=core.fsmonitor GIT_CONFIG_VALUE_0=false GIT_NO_LAZY_FETCH=1
# Llamado desde un hook, un GIT_DIR/GIT_INDEX_FILE heredado redirigiría cada `git -C` (y el commit) a otro repo.
unset GIT_DIR GIT_WORK_TREE GIT_INDEX_FILE GIT_OBJECT_DIRECTORY GIT_ALTERNATE_OBJECT_DIRECTORIES GIT_COMMON_DIR

DEV="${AGRUPAR_DEV:-$HOME/Dev}"
YQ="${YQ_BIN:-yq}"
# seguridad-graneros lo lleva otra sesión (brief-comun.md): nunca se le propone ni aplica nada desde aquí.
EXCLUIDOS="${AGRUPAR_EXCLUIDOS:-seguridad-graneros}"
ARCHIVO=".github/dependabot.yml"
MARCA_VACIA='#agrupar-parches:linea-vacia'

error() { printf 'error: %s\n' "$*" >&2; }
uso() { echo "uso: $(basename "$0") [--entidad muni|personal] [--aplicar <repo>]" >&2; }

ENTIDAD="" APLICAR=""
while [[ $# -gt 0 ]]; do
  case "$1" in
    --entidad) [[ $# -ge 2 ]] || { error "falta el valor de --entidad"; uso; exit 2; }; ENTIDAD="$2"; shift 2 ;;
    --aplicar) [[ $# -ge 2 ]] || { error "falta el repo de --aplicar"; uso; exit 2; }; APLICAR="$2"; shift 2 ;;
    -h|--help) uso; exit 0 ;;
    *) error "opción desconocida: $1"; uso; exit 2 ;;
  esac
done
[[ -z "$ENTIDAD" || "$ENTIDAD" == muni || "$ENTIDAD" == personal ]] || { error "entidad inválida: $ENTIDAD"; exit 2; }
if [[ -n "$APLICAR" ]]; then
  [[ -n "$ENTIDAD" ]] || { error "--aplicar exige --entidad (nunca se adivina la entidad de un repo)"; exit 2; }
  [[ "$APLICAR" =~ ^[A-Za-z0-9][A-Za-z0-9._-]*$ ]] || { error "nombre de repo inválido: $APLICAR"; exit 2; }
fi

# Solo yq v4 de mikefarah: el yq de Python tiene otra sintaxis y otro manejo de comentarios. Sin él no se toca nada.
version_yq="$("$YQ" --version 2>/dev/null || true)"
[[ "$version_yq" == *mikefarah/yq* && "$version_yq" =~ version\ v?4\. ]] \
  || { error "se necesita yq v4 de mikefarah (https://github.com/mikefarah/yq); no se tocó nada"; exit 1; }
command -v jq >/dev/null 2>&1 || { error "se necesita jq; no se tocó nada"; exit 1; }

tmp="$(mktemp -d "${TMPDIR:-/tmp}/agrupar-parches.XXXXXX")"
trap 'rm -rf "$tmp"' EXIT

# Reglas de normalización, por entrada de composer/npm/github-actions: intervalo weekly, target-branch develop si
# falta, y grupo `parches` (solo parches, todos los paquetes) como PRIMER grupo. El resto de claves no se toca.
# shellcheck disable=SC2016  # es un programa de yq, no una expansión de bash
EXPR_NORMALIZAR='
(.updates[] | select(.["package-ecosystem"] == "composer" or .["package-ecosystem"] == "npm"
                     or .["package-ecosystem"] == "github-actions")) |= (
  .schedule.interval = "weekly" |
  .["target-branch"] = (.["target-branch"] // "develop") |
  .groups = ({"parches": {"patterns": ["*"], "update-types": ["patch"]}} * (.groups // {})) |
  .groups.parches.patterns style="flow" | .groups.parches.patterns[0] style="double" |
  .groups.parches["update-types"] style="flow" | .groups.parches["update-types"][0] style="double"
)'
# Motivos para no tocar un archivo (fallar cerrado): una decisión explícita distinta a la nuestra. Es jq sobre el
# JSON que da yq (en yq un literal tras un select vacío igual se emite, y daba conflictos falsos).
# shellcheck disable=SC2016  # es un programa de jq, no una expansión de bash
JQ_CONFLICTOS='
.updates[]
| select(.["package-ecosystem"] == "composer" or .["package-ecosystem"] == "npm"
         or .["package-ecosystem"] == "github-actions")
| (.["package-ecosystem"] + ":" + (.directory // ((.directories // []) | join(",")))) as $id
| ( (select(has("target-branch") and .["target-branch"] != "develop")
     | "target-branch \(.["target-branch"]) en \($id)"),
    (select((.groups // {}) | has("parches"))
     | select(.groups.parches != {"patterns": ["*"], "update-types": ["patch"]})
     | "grupo parches distinto en \($id)"),
    (select((.groups // {}) | has("parches") and (keys_unsorted | first) != "parches")
     | "grupo parches no es el primero en \($id)") )'

excluido() {
  local r
  for r in $EXCLUIDOS; do [[ "$1" == "$r" ]] && return 0; done
  return 1
}

# base_de <repo>: la rama de integración de la que sale el PR de dependabot (develop local, si no origin/develop).
base_de() {
  local ref
  for ref in refs/heads/develop refs/remotes/origin/develop; do
    if git -C "$1" rev-parse --verify --quiet "$ref^{commit}" >/dev/null; then echo "$ref"; return 0; fi
  done
  return 1
}

# generar <repo> <ref>: archivo nuevo con los ecosistemas que el árbol de develop declara. rc 3 si no hay ninguno,
# rc 4 si composer usa repositorios propios o no se lee (paquetes privados: `registries` con un secreto, a mano).
generar() {
  local repo="$1" ref="$2" e
  local -a ecos=()
  if git -C "$repo" cat-file -e "$ref:composer.json" 2>/dev/null; then
    # repositories propios (o un composer.json ilegible): falla cerrado, el archivo se escribe a mano
    if ! git -C "$repo" show "$ref:composer.json" | jq -e 'has("repositories") | not' >/dev/null 2>&1; then
      return 4
    fi
    ecos+=(composer)
  fi
  git -C "$repo" cat-file -e "$ref:package.json" 2>/dev/null && ecos+=(npm)
  [[ -n "$(git -C "$repo" ls-tree --name-only "$ref" .github/workflows/ 2>/dev/null)" ]] && ecos+=(github-actions)
  (( ${#ecos[@]} )) || return 3
  # shellcheck disable=SC2016  # los acentos graves del comentario generado son literales
  printf '%s\n' \
    '# Generado por agrupar-parches. Las actualizaciones entran por `develop` (gitflow develop -> main) y los' \
    '# parches de cada ecosistema llegan juntos en un PR semanal (grupo `parches`, primero: dependabot usa el' \
    '# primer grupo que acepta la dependencia). cve-merge-gate lo fusiona solo si todo es parche y el CI está verde.' \
    '# Los menores van juntos en `menores`; las mayores quedan sueltas para revisarlas una por una.' \
    'version: 2' 'updates:'
  for e in "${ecos[@]}"; do
    printf '%s\n' "  - package-ecosystem: $e" '    target-branch: develop' '    directory: "/"' \
      '    schedule:' '      interval: weekly' '      day: monday' '    groups:' '      parches:' \
      '        patterns: ["*"]' '        update-types: ["patch"]' \
      '      menores:' '        patterns: ["*"]' '        update-types: ["minor"]'
  done
}

# normalizar <original> <salida>: aplica EXPR_NORMALIZAR conservando comentarios y líneas vacías (yq las borra:
# se protegen como comentario y se restauran). Comprueba que el resultado signifique lo mismo que la regla
# aplicada sin el truco; si no, rc 1 y no se usa.
normalizar() {
  local orig="$1" sal="$2" esperado obtenido cambios
  sed "s/^[[:space:]]*\$/$MARCA_VACIA/" "$orig" > "$sal.tmp"
  "$YQ" -i "$EXPR_NORMALIZAR" "$sal.tmp" || return 1
  sed "s/^[[:space:]]*$MARCA_VACIA\$//" "$sal.tmp" > "$sal"; rm -f "$sal.tmp"
  esperado="$("$YQ" -o=json -I=0 "$EXPR_NORMALIZAR" "$orig")" || return 1
  obtenido="$("$YQ" -o=json -I=0 '.' "$sal")" || return 1
  [[ "$esperado" == "$obtenido" ]] || return 1
  # Byte a byte: solo se quitan líneas `interval:` y solo se agregan las de la regla. Cualquier otra diferencia es yq
  # reformateando (sangría, espacios antes de un comentario…) y el archivo se deja para César (rc 2).
  # (diff sale 1 cuando hay diferencias: con pipefail un `if diff | grep` daría siempre falso, por eso va aparte)
  cambios="$(diff --unchanged-line-format= --old-line-format='-%L' --new-line-format='+%L' "$orig" "$sal" || true)"
  if [[ -n "$(grep -vE '^-[[:space:]]+interval:|^\+[[:space:]]+(interval: weekly|target-branch: develop|schedule:|groups:|parches:|patterns: \["\*"\]|update-types: \["patch"\])$' <<<"$cambios" || true)" ]]; then
    return 2
  fi
}

# evaluar <entidad> <repo>: imprime "<estado>\t<detalle>" y deja en $tmp/<entidad>-<repo>.{orig,nuevo} lo que
# corresponda. Estados: al-dia, cambia, nuevo, sin-ecosistemas, sin-develop, manual, excluido, error.
evaluar() {
  local ent="$1" nombre="$2" repo="$DEV/$1/$2" ref orig nuevo conflictos rc
  orig="$tmp/$ent-$nombre.orig"; nuevo="$tmp/$ent-$nombre.nuevo"
  if excluido "$nombre"; then printf 'excluido\tlo lleva otra sesión\n'; return 0; fi
  ref="$(base_de "$repo")" || { printf 'sin-develop\tno hay develop ni origin/develop\n'; return 0; }
  # Con .github (o el archivo) como enlace simbólico, --aplicar escribiría a través del enlace, fuera del worktree.
  if git -C "$repo" ls-tree "$ref" -- .github "$ARCHIVO" 2>/dev/null | grep -q '^120000 '; then
    printf 'manual\t.github o %s es un enlace simbólico\n' "$ARCHIVO"; return 0
  fi
  if git -C "$repo" ls-tree "$ref" -- .github 2>/dev/null | grep -qE '^[0-9]+ (blob|commit) '; then
    printf 'manual\t.github no es un directorio\n'; return 0
  fi
  if git -C "$repo" cat-file -e "$ref:$ARCHIVO" 2>/dev/null; then
    git -C "$repo" show "$ref:$ARCHIVO" > "$orig"
    if ! "$YQ" -e '.updates | type == "!!seq"' "$orig" >/dev/null 2>&1; then
      printf 'error\t%s no es YAML válido o no tiene updates\n' "$ARCHIVO"; return 0
    fi
    conflictos="$("$YQ" -o=json '.' "$orig" | jq -r "$JQ_CONFLICTOS" | paste -sd ';' -)" \
      || { printf 'error\tyq no pudo leer %s\n' "$ARCHIVO"; return 0; }
    if [[ -n "$conflictos" ]]; then printf 'manual\t%s\n' "$conflictos"; return 0; fi
    rc=0; normalizar "$orig" "$nuevo" || rc=$?
    case "$rc" in
      0) ;;
      2) printf 'manual\tyq reformatea el archivo más allá de la regla (sangría o comentarios)\n'; return 0 ;;
      *) printf 'error\tla normalización no conserva el contenido\n'; return 0 ;;
    esac
    if cmp -s "$orig" "$nuevo"; then printf 'al-dia\t\n'; else printf 'cambia\t%s\n' "$ref"; fi
    return 0
  fi
  : > "$orig"
  rc=0; generar "$repo" "$ref" > "$nuevo" || rc=$?
  case "$rc" in
    0) printf 'nuevo\t%s\n' "$ref" ;;
    3) printf 'sin-ecosistemas\tsin composer.json, package.json ni workflows en develop\n' ;;
    4) printf 'manual\tcomposer.json declara repositories propios o no se lee: el archivo nuevo necesita registries a mano\n' ;;
    *) printf 'error\tno se pudo generar\n' ;;
  esac
}

mostrar_diff() {
  diff -u --label "a/$1/$2/$ARCHIVO" --label "b/$1/$2/$ARCHIVO" "$tmp/$1-$2.orig" "$tmp/$1-$2.nuevo" || true
}

# es_repo <entidad> <ruta>: checkout principal (.git directorio; un .git archivo es un worktree y se evalúa en su
# checkout) cuyo destino real sigue dentro de la carpeta de SU entidad (un enlace no cruza muni/personal).
es_repo() {
  local base real
  local comun
  [[ "${2##*/}" =~ ^[A-Za-z0-9][A-Za-z0-9._-]*$ && -d "$2/.git" && ! -L "$2/.git" ]] || return 1
  base="$(realpath -e -- "$DEV/$1")" && real="$(realpath -e -- "$2")" || return 1
  [[ "$real" == "$base/"* ]] || return 1
  # el git que de verdad se usa (commondir, alternates de un .git falso) también es de esta entidad
  comun="$(git -C "$2" rev-parse --path-format=absolute --git-common-dir 2>/dev/null)" || return 1
  comun="$(realpath -e -- "$comun")" || return 1
  [[ "$comun" == "$real/.git" ]]
}

declare -A cuenta=()
hubo_error=0
entidades=(muni personal); [[ -n "$ENTIDAD" ]] && entidades=("$ENTIDAD")
for ent in "${entidades[@]}"; do
  [[ -d "$DEV/$ent" ]] || continue
  for repo in "$DEV/$ent"/*/; do
    repo="${repo%/}"; nombre="${repo##*/}"
    es_repo "$ent" "$repo" || continue
    estado="" detalle=""
    IFS=$'\t' read -r estado detalle < <(evaluar "$ent" "$nombre") || true
    [[ -n "$estado" ]] || { estado=error detalle="la evaluación se interrumpió"; }
    cuenta[$estado]=$(( ${cuenta[$estado]:-0} + 1 ))
    [[ "$estado" == error ]] && hubo_error=1
    printf '%s/%s\t%s\t%s\n' "$ent" "$nombre" "$estado" "$detalle"
    if [[ "$estado" == cambia || "$estado" == nuevo ]]; then mostrar_diff "$ent" "$nombre"; fi
  done
done
resumen="resumen:"
for e in cambia nuevo al-dia manual sin-develop sin-ecosistemas excluido error; do
  resumen+=" $e=${cuenta[$e]:-0}"
done
echo "$resumen"
exit "$hubo_error"
```

Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh parches-agrupados 1 --rojo 'bats tests/agrupar-parches.bats'` (sin el script: 0 de 14).
Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh parches-agrupados 1 'chmod +x agrupar-parches && bats tests/agrupar-parches.bats && shellcheck -x agrupar-parches tests/agrupar-parches-ayudante.bash'` → exit 0, `1..14`, 14 ok.

Criterios: 14 ok; shellcheck 0; el script no escribe nada fuera de `mktemp -d` (el test 3 lo comprueba con
`git status --porcelain` vacío y `$AGRUPAR_WT_DIR` inexistente).
Commit: `feat(agrupar-parches): muestra cómo quedaría el dependabot.yml de cada repo con un grupo semanal de parches`.

## Tarea 2: `--aplicar <repo>` — rama local con un commit en un worktree, sin push

Archivos: `agrupar-parches` (dos variables y un bloque), test nuevo `tests/agrupar-parches-aplicar.bats`.

Contrato: el punto `--aplicar` del «Contrato del script».

Test (archivo completo, `tests/agrupar-parches-aplicar.bats`):

```bash
#!/usr/bin/env bats
# agrupar-parches, tarea 2: --aplicar <repo> deja UNA rama local con UN commit en un worktree de ~/ai-worktrees, sin
# push y sin tocar el checkout principal; ocupado → 3; nada que aplicar → 0 sin worktree; manual/error → 1.
bats_require_minimum_version 1.5.0
load agrupar-parches-ayudante

RAMA=chore/dependabot-parches-agrupados

setup() { ap_entorno; }

refs_origen() { git -C "$BATS_TEST_TMPDIR/origen/$1.git" for-each-ref --format='%(refname) %(objectname)'; }

@test "aplica en un worktree nuevo: un commit sobre develop, solo dependabot.yml, sin push ni atribución" {
  repo_con muni demo ".github/dependabot.yml=$DEP_MENORES"
  r="$AGRUPAR_DEV/muni/demo"; antes_origen="$(refs_origen muni-demo)"
  rama_antes="$(git -C "$r" symbolic-ref --short HEAD)"; head_antes="$(git -C "$r" rev-parse HEAD)"
  develop="$(git -C "$r" rev-parse develop)"
  run --separate-stderr "$AP" --entidad muni --aplicar demo
  [ "$status" -eq 0 ] || { echo "$output $stderr"; return 1; }
  wt="$AGRUPAR_WT_DIR/agrupar-parches-demo"
  [[ "$output" == *"aplicado	muni/demo	rama=$RAMA	worktree=$wt	commit="*"	sin push"* ]] || { echo "$output"; return 1; }
  [ "$(git -C "$wt" symbolic-ref --short HEAD)" = "$RAMA" ]
  [ "$(git -C "$wt" rev-parse HEAD~1)" = "$develop" ]
  run ! git -C "$wt" rev-parse --abbrev-ref --symbolic-full-name '@{u}'      # sin upstream

  [ "$(git -C "$wt" diff --name-only HEAD~1 HEAD)" = ".github/dependabot.yml" ]
  diff <(printf '%s' "$DEP_MENORES_NORMALIZADO") "$wt/.github/dependabot.yml"
  [ -z "$(git -C "$wt" status --porcelain)" ]
  msg="$(git -C "$wt" log -1 --format=%B)"
  [[ "$msg" == "chore(deps): agrupa los parches de dependabot en un PR semanal"* ]]
  run ! grep -qiE 'co-authored|claude|generated with' <<<"$msg"
  # sin push y checkout principal intacto
  [ "$(refs_origen muni-demo)" = "$antes_origen" ]
  [ "$(git -C "$r" symbolic-ref --short HEAD)" = "$rama_antes" ]
  [ "$(git -C "$r" rev-parse HEAD)" = "$head_antes" ]
  [ "$(git -C "$r" rev-parse develop)" = "$develop" ]
  [ -z "$(git -C "$r" status --porcelain)" ]
}

@test "archivo nuevo: se crea .github/dependabot.yml en la rama" {
  repo_con personal p composer.json='{}' .github/workflows/ci.yml='on: push\n'
  run --separate-stderr "$AP" --entidad personal --aplicar p
  [ "$status" -eq 0 ] || { echo "$output $stderr"; return 1; }
  wt="$AGRUPAR_WT_DIR/agrupar-parches-p"
  [ "$(git -C "$wt" diff --name-status HEAD~1 HEAD)" = "A	.github/dependabot.yml" ]
  [ "$(yq -r '[.updates[]["package-ecosystem"]] | join(",")' "$wt/.github/dependabot.yml")" = "composer,github-actions" ]
}

@test "segunda vez: worktree o rama ya existen → 3 sin tocar nada" {
  repo_con muni demo ".github/dependabot.yml=$DEP_MENORES"
  run "$AP" --entidad muni --aplicar demo
  [ "$status" -eq 0 ]
  sha="$(git -C "$AGRUPAR_DEV/muni/demo" rev-parse "$RAMA")"
  run --separate-stderr "$AP" --entidad muni --aplicar demo
  [ "$status" -eq 3 ]; [[ "$stderr" == *"ya existe"* ]]
  [ "$(git -C "$AGRUPAR_DEV/muni/demo" rev-parse "$RAMA")" = "$sha" ]
  # solo la rama (worktree borrado a mano) también es ocupado
  git -C "$AGRUPAR_DEV/muni/demo" worktree remove --force "$AGRUPAR_WT_DIR/agrupar-parches-demo"
  run --separate-stderr "$AP" --entidad muni --aplicar demo
  [ "$status" -eq 3 ]
  [ ! -e "$AGRUPAR_WT_DIR/agrupar-parches-demo" ]
}

@test "al-dia o sin ecosistemas: 0 sin worktree; manual, sin-develop, excluido o inexistente: 1 sin worktree" {
  repo_con muni listo ".github/dependabot.yml=$DEP_MENORES_NORMALIZADO"
  repo_con muni docs docs/a.md='x'
  repo_con muni amain ".github/dependabot.yml=version: 2\nupdates:\n  - package-ecosystem: npm\n    directory: \"/\"\n    target-branch: main\n    schedule:\n      interval: weekly\n"
  repo_con muni seguridad-graneros ".github/dependabot.yml=$DEP_MENORES"
  run "$AP" --entidad muni --aplicar listo
  [ "$status" -eq 0 ]; [[ "$output" == *"muni/listo	al-dia	nada que aplicar"* ]]
  run "$AP" --entidad muni --aplicar docs
  [ "$status" -eq 0 ]; [[ "$output" == *"sin-ecosistemas	nada que aplicar"* ]]
  run --separate-stderr "$AP" --entidad muni --aplicar amain
  [ "$status" -eq 1 ]; [[ "$stderr" == *"muni/amain: manual: target-branch main en npm:/"* ]]
  run --separate-stderr "$AP" --entidad muni --aplicar seguridad-graneros
  [ "$status" -eq 1 ]; [[ "$stderr" == *"excluido"* ]]
  run --separate-stderr "$AP" --entidad personal --aplicar listo
  [ "$status" -eq 1 ]; [[ "$stderr" == *"personal/listo no es un checkout principal"* ]]
  [ ! -e "$AGRUPAR_WT_DIR" ] || [ -z "$(ls -A "$AGRUPAR_WT_DIR")" ]
  run ! git -C "$AGRUPAR_DEV/muni/amain" rev-parse --verify --quiet "$RAMA"
}

@test "si el hook de commit del repo falla, se deshacen el worktree y la rama" {
  repo_con muni demo ".github/dependabot.yml=$DEP_MENORES"
  printf '#!/bin/sh\necho "hook dice no" >&2\nexit 1\n' > "$AGRUPAR_DEV/muni/demo/.git/hooks/pre-commit"
  chmod +x "$AGRUPAR_DEV/muni/demo/.git/hooks/pre-commit"
  run --separate-stderr "$AP" --entidad muni --aplicar demo
  [ "$status" -eq 1 ]; [[ "$stderr" == *"el commit falló"* ]]
  [ ! -e "$AGRUPAR_WT_DIR/agrupar-parches-demo" ]
  run ! git -C "$AGRUPAR_DEV/muni/demo" rev-parse --verify --quiet "$RAMA"
  [ -z "$(git -C "$AGRUPAR_DEV/muni/demo" worktree list --porcelain | grep agrupar-parches || true)" ]
}

@test "si el hook post-checkout falla al crear el worktree: 1, se deshace, y la corrida siguiente no da 3" {
  repo_con muni demo ".github/dependabot.yml=$DEP_MENORES"
  h="$AGRUPAR_DEV/muni/demo/.git/hooks/post-checkout"
  printf '#!/bin/sh\nexit 1\n' > "$h"; chmod +x "$h"
  run --separate-stderr "$AP" --entidad muni --aplicar demo
  [ "$status" -eq 1 ] || { echo "$status $output $stderr"; return 1; }
  [[ "$stderr" == *"no se pudo crear el worktree"* ]]
  [ ! -e "$AGRUPAR_WT_DIR/agrupar-parches-demo" ]
  run ! git -C "$AGRUPAR_DEV/muni/demo" rev-parse --verify --quiet "$RAMA"
  rm -f "$h"
  run "$AP" --entidad muni --aplicar demo
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test ".github como enlace simbólico en develop: 1, sin worktree y nada escrito a través del enlace" {
  repo_con muni dir-enlace composer.json='{}'
  r="$AGRUPAR_DEV/muni/dir-enlace"; mkdir -p "$BATS_TEST_TMPDIR/fuera"
  ln -s "$BATS_TEST_TMPDIR/fuera" "$r/.github"
  git -C "$r" add .github; git -C "$r" commit -q -m enlace; git -C "$r" branch -q -f develop HEAD
  run --separate-stderr "$AP" --entidad muni --aplicar dir-enlace
  [ "$status" -eq 1 ] || { echo "$status $output $stderr"; return 1; }
  [[ "$stderr" == *"muni/dir-enlace: manual: .github o .github/dependabot.yml es un enlace simbólico"* ]]
  [ -z "$(ls -A "$BATS_TEST_TMPDIR/fuera")" ]
  [ ! -e "$AGRUPAR_WT_DIR/agrupar-parches-dir-enlace" ]
  run ! git -C "$r" rev-parse --verify --quiet "$RAMA"
}

@test "otro --aplicar en curso sobre el mismo repo (candado tomado): 3 sin crear ni deshacer nada" {
  repo_con muni demo ".github/dependabot.yml=$DEP_MENORES"
  r="$AGRUPAR_DEV/muni/demo"
  exec 8>"$r/.git/agrupar-parches.lock"; flock -n 8
  run --separate-stderr "$AP" --entidad muni --aplicar demo
  [ "$status" -eq 3 ] || { echo "$status $output $stderr"; return 1; }
  [[ "$stderr" == *"otra corrida de agrupar-parches"* ]]
  [ ! -e "$AGRUPAR_WT_DIR/agrupar-parches-demo" ]
  run ! git -C "$r" rev-parse --verify --quiet "$RAMA"
  exec 8>&-
  run "$AP" --entidad muni --aplicar demo
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "un GIT_DIR o GIT_INDEX_FILE heredado (llamado desde un hook) no redirige a otro repo" {
  repo_con muni demo ".github/dependabot.yml=$DEP_MENORES"
  repo_con personal otro composer.json='{}'
  o="$AGRUPAR_DEV/personal/otro"; antes="$(git -C "$o" for-each-ref --format='%(refname) %(objectname)')"
  run env GIT_DIR="$o/.git" GIT_WORK_TREE="$o" GIT_INDEX_FILE="$o/.git/index" "$AP" --entidad muni --aplicar demo
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(git -C "$o" for-each-ref --format='%(refname) %(objectname)')" = "$antes" ]
  [ -z "$(git -C "$o" status --porcelain)" ]
  [ "$(git -C "$AGRUPAR_WT_DIR/agrupar-parches-demo" diff --name-only HEAD~1 HEAD)" = ".github/dependabot.yml" ]
}

@test "no ejecuta el core.fsmonitor del repo (con control positivo)" {
  repo_con muni demo ".github/dependabot.yml=$DEP_MENORES"
  MARCA="$BATS_TEST_TMPDIR/marca-fsmonitor"
  printf '#!/bin/sh\ntouch "%s"\nprintf "\\0"\n' "$MARCA" > "$BATS_TEST_TMPDIR/fsm.sh"; chmod +x "$BATS_TEST_TMPDIR/fsm.sh"
  git -C "$AGRUPAR_DEV/muni/demo" config core.fsmonitor "$BATS_TEST_TMPDIR/fsm.sh"
  git -C "$AGRUPAR_DEV/muni/demo" status >/dev/null
  [ -e "$MARCA" ] || { echo "el control positivo no creó la marca"; return 1; }
  rm -f "$MARCA"
  run "$AP" --entidad muni
  [ "$status" -eq 0 ]
  run "$AP" --entidad muni --aplicar demo
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ ! -e "$MARCA" ]
}
```

Cambios en `agrupar-parches` (resultado = código de referencia de la Tarea 1 + esto, nada más):
1. Después de `DEV="${AGRUPAR_DEV:-$HOME/Dev}"` agregar la línea
   `WT_DIR="${AGRUPAR_WT_DIR:-$HOME/ai-worktrees}"`.
2. Después de `EXCLUIDOS="${AGRUPAR_EXCLUIDOS:-seguridad-graneros}"` agregar la línea
   `RAMA="chore/dependabot-parches-agrupados"`.
3. Inmediatamente antes de la línea `declare -A cuenta=()` insertar este bloque (termina con una línea vacía):

```bash
if [[ -n "$APLICAR" ]]; then
  repo="$DEV/$ENTIDAD/$APLICAR"
  es_repo "$ENTIDAD" "$repo" || { error "$ENTIDAD/$APLICAR no es un checkout principal en $DEV/$ENTIDAD"; exit 1; }
  IFS=$'\t' read -r estado detalle < <(evaluar "$ENTIDAD" "$APLICAR") || true
  [[ -n "${estado:-}" ]] || { estado=error detalle="la evaluación se interrumpió"; }
  case "$estado" in
    al-dia|sin-ecosistemas) printf '%s/%s\t%s\tnada que aplicar\n' "$ENTIDAD" "$APLICAR" "$estado"; exit 0 ;;
    cambia|nuevo) ;;
    *) error "$ENTIDAD/$APLICAR: $estado: $detalle"; exit 1 ;;
  esac
  ref="$detalle"
  wt="$WT_DIR/agrupar-parches-$APLICAR"
  # Un --aplicar a la vez por repo: sin candado, la corrida que falla al crear el worktree desharía (limpiar_wt va por
  # nombre) el worktree y la rama que otra corrida simultánea acaba de crear. El candado vive en .git: no se versiona.
  exec 9>"$repo/.git/agrupar-parches.lock"
  flock -n 9 || { error "otra corrida de agrupar-parches está aplicando en $ENTIDAD/$APLICAR: no se toca"; exit 3; }
  if [[ -e "$wt" ]] || git -C "$repo" rev-parse --verify --quiet "refs/heads/$RAMA" >/dev/null; then
    error "ya existe $wt o la rama $RAMA en $ENTIDAD/$APLICAR: no se toca"; exit 3
  fi
  mostrar_diff "$ENTIDAD" "$APLICAR"
  limpiar_wt() { git -C "$repo" worktree remove --force "$wt" >/dev/null 2>&1 || true
                 git -C "$repo" worktree prune >/dev/null 2>&1 || true
                 git -C "$repo" branch -D "$RAMA" >/dev/null 2>&1 || true; }
  mkdir -p "$WT_DIR"
  # --no-track: la rama no sigue a origin/develop (nada aquí debe sugerir un push). Un hook post-checkout que falle
  # deja worktree y rama a medias: se limpian y sale 1, no 3 en la corrida siguiente.
  if ! git -C "$repo" worktree add --quiet --no-track -b "$RAMA" "$wt" "$ref" >&2; then
    limpiar_wt; error "no se pudo crear el worktree (¿hook post-checkout?): se deshizo"; exit 1
  fi
  # Escribir, add y commit en la misma condición: si cualquiera falla se deshace (un resto daría 3 la próxima vez).
  if ! { mkdir -p "$wt/.github" && cp "$tmp/$ENTIDAD-$APLICAR.nuevo" "$wt/$ARCHIVO" \
         && git -C "$wt" add -- "$ARCHIVO" \
         && git -C "$wt" commit --quiet --only -m "chore(deps): agrupa los parches de dependabot en un PR semanal" \
              -m "Grupo parches primero en cada ecosistema (dependabot usa el primer grupo que acepta la dependencia), semanal y contra develop: así cve-merge-gate puede fusionarlo solo cuando todos sus paquetes son parche y el CI está verde." \
              -- "$ARCHIVO"; } >&2; then
    limpiar_wt; error "el commit falló (¿hook del repo?): se deshizo el worktree"; exit 1
  fi
  printf 'aplicado\t%s/%s\trama=%s\tworktree=%s\tcommit=%s\tsin push\n' "$ENTIDAD" "$APLICAR" "$RAMA" "$wt" \
    "$(git -C "$wt" rev-parse --short HEAD)"
  exit 0
fi

```

Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh parches-agrupados 2 --rojo 'bats tests/agrupar-parches-aplicar.bats'` (con la Tarea 1: 1 de 10, solo pasa la guarda de fsmonitor).
Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh parches-agrupados 2 'bats tests/agrupar-parches.bats tests/agrupar-parches-aplicar.bats && shellcheck -x agrupar-parches tests/agrupar-parches-ayudante.bash'` → exit 0, `1..24`, 24 ok.

Criterios: 24 ok; shellcheck 0; ningún `git push`, `git fetch` ni `gh` en el script (`grep -nE "git[^|]*(push|fetch)|\bgh " agrupar-parches` vacío).
Commit: `feat(agrupar-parches): --aplicar deja la normalización en una rama local de un worktree, sin push`.

## Verificación final

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh parches-agrupados final 'set -o pipefail; s="${TMPDIR:-/tmp}/ap-suite-$$.txt"; trap "rm -f \"$s\"" EXIT; bats tests/agrupar-parches.bats tests/agrupar-parches-aplicar.bats && shellcheck -x agrupar-parches tests/agrupar-parches-ayudante.bash && { ~/bin/carga-segura final-parches-agrupados -- bats tests/ publicar-ramas/tests/ ci-xeon/tests/ > "$s" 2>&1 || true; } && grep -q "^1\.\." "$s" && { grep "^not ok" "$s" || true; } | sed -E "s/^not ok [0-9]+ //" | LC_ALL=C sort | diff - .superpowers/minimax/parches-agrupados/linea-base-rojos.txt && ~/bin/carga-segura rtf-parches-agrupados -- red-team-fuzzer . && ~/bin/carga-segura upd-parches-agrupados -- universal-pattern-detector --with-semgrep .'
```

Salida esperada: exit 0 (los rojos de la suite completa son exactamente los de `linea-base-rojos.txt`; 0 ALTO en los
dos escáneres).

## Repos que cambiarían (modo diff real, solo lectura, 28-nov)

Lista completa con estado en `repos-que-cambiarian.txt` junto a este plan. Resumen con el código de referencia:
muni `cambia` 20, `nuevo` 7, `manual` 2 (`laravel-muni-mfa`, `laravel-rag`: repositories propios), `sin-develop` 3,
`sin-ecosistemas` 5, `excluido` 1 (seguridad-graneros); personal `cambia` 4, `nuevo` 30, `manual` 9 (3 por
repositories propios; 6 por reformateo de yq: calify-fit-api, cas-graneros, hefesto-cotizador, hefesto-portal,
hefesto-scaffold, recordatorios), `sin-develop` 5, `sin-ecosistemas` 59. Ningún `error`. Nada se aplicó.

## Fuera de alcance

- Aplicar a repos reales, push, PR o merge: lo decide César repo por repo con `--aplicar` (y en muni el PR a develop
  dispara su CI; el release a main despliega).
- `ci-xeon/cve-merge-gate` y `ci-xeon/despachador.sh`: el automerge lo hace el carril automerge-parches (ver contrato
  y la brecha de C3). **Condición para publicar (pendiente de César, objeción ALTA de Copilot):** mientras
  `cmg_estado_ci` dé `verde` con todos los check-runs en `skipped`, no conviene publicar las ramas de `--aplicar` en
  repos cuyo CI se salta entero para dependabot; este script no publica nada, así que la brecha no se abre aquí.
- Aislar los hooks de los repos (`core.hooksPath`): `--aplicar` deja correr los hooks propios de César (strix-guard,
  pint…) porque son los que validan el commit; lo que haga un hook, incluido un push, es del repo y no del script.
- Agregar entradas de ecosistemas que falten en un archivo existente (p. ej. npm en un repo que solo declara
  composer): el script solo normaliza lo declarado; los nuevos se generan con lo que haya.
- Otros ecosistemas (pip, uv, docker, docker-compose) y `registries` para paquetes privados en archivos generados
  (quedan `manual`). Los 6 archivos que yq reformatea se editan a mano si César quiere.
- Librerías sin `composer.lock`: su PR `parches` nunca se fusiona solo (C1, sin lockfile validado); se generan igual.
- Reescribir los comentarios existentes que dicen «Menores y parches en un solo PR» (dejan de ser exactos al entrar
  `parches` primero; es cosmético y se corrige al aplicar si César quiere).
- Rehacer PRs «menores» abiertos ni silenciar/borrar dependabot (memoria `dependabot-silenciar-no-quitar`).

PLAN_LISTO
