# Plan: infraestructura del Xeon desde versiones etiquetadas + reporte nocturno de deriva

Repo `buguenocesar92/scripts`, worktree `~/ai-worktrees/scripts-infra-versionada`, rama `feat/infra-versionada`
(desde `origin/main` @ 842bda8). Slug `infra-versionada`. Todo lo nuevo vive en el directorio `infra-versionada/`.
Identificadores y mensajes en español (convención del repo, skill `bash-bats`); comentarios breves.

Constructor recomendado: **sonnet** (bash con git y bats; sin decisiones de diseño abiertas).

## Diagnóstico

Hoy los servicios systemd --user ejecutan directo desde copias de trabajo vivas, con ramas y cambios sin commitear:

- `~/.config/systemd/user/ci-xeon-despachador.service:5` → `ExecStart=/home/cesar/Dev/scripts/ci-xeon/despachador.sh`.
  Ese checkout (clon de `buguenocesar92/ci-xeon`) está en la rama `rescate/ci-xeon-vivo-20261128` con 1 archivo sucio
  y sin ninguna tag. Igual: `ci-xeon-cuota.service:7`, `ci-xeon-notificador.service:6`, `ci-xeon-locks.service:6`,
  `ci-xeon-bot-telegram.service:7`.
- `~/.config/systemd/user/ci-xeon-despachador-personal.service:6` → `~/Dev/scripts/ci-xeon-personal/despachador.sh`
  (segundo clon del mismo repo, en `main`); también `ci-xeon-cuota-personal.service:8` y `ci-xeon-alertas-personal.service:8`.
- `~/.config/systemd/user/strix-guard.service:15`, `strix-guard-salud-hooks.service:10`, `revision-semanal.service:7` y
  `minimax-nocturno.service:7` → `~/Dev/scripts/...`. El checkout `~/Dev/scripts` está en
  `feature/mavis-gate-wrapper-v2-2026-10-20` con 31 entradas sucias. Los units versionados del repo hacen lo mismo:
  `strix-guard/systemd/strix-guard.service:15` y `strix-guard/systemd/strix-guard-salud-hooks.service:10`.
- Las 3 tags que existen en `scripts` son **ligeras** (`git cat-file -t strix-guard-v1.0.1` = `commit`): no sirven
  como versión de despliegue según la regla nueva (anotada como mínimo, firmada si se exige).
- `~/.config-claude` (hooks vivos de Claude Code) está en `main` con 19 entradas sucias; su origin es el bare local
  `/home/cesar/config-claude.git`, sin GitHub: el desplegador debe aceptar orígenes locales absolutos.
- No existe ningún reporte de deriva: nadie se entera de que un servicio corre desde una rama de rescate.

Patrones del repo que se reutilizan (no se cargan con `source`: `publicar-ramas/lib.sh` exporta `CLAUDE_SESSION_WHO` y
fija rutas propias al cargarse):
- `publicar-ramas/lib.sh:23` `dueno_de_url` (lista blanca de las dos cuentas, rechaza userinfo) y
  `publicar-ramas/lib.sh:88-117` (`asegurar_askpass`/`preparar_auth`: token de `gh auth token --user` solo en el entorno,
  leído por un `GIT_ASKPASS`). Se replica en `infra-versionada/lib.sh`.
- `tests/herramientas-git-propias.bats:8` y su test de fsmonitor con control positivo; `publicar-ramas/tests/ayudante.bash:5`
  (`preparar_entorno`: `GIT_CONFIG_GLOBAL` temporal, stubs en `$BATS_TEST_TMPDIR/bin`).
- `avisar-telegram.sh:1-13` (instalado como `~/.local/bin/avisar-telegram`): un argumento, solo estados y conteos.
- `strix-guard/systemd/strix-guard-salud-hooks.service` como molde de unit oneshot de solo lectura.

Riesgo conocido para la migración (no se toca acá): `ci-xeon/despachador.sh:55` calcula
`AQUI="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"` (ruta lógica). Un proceso de bucle largo arrancado vía
`.../actual/despachador.sh` lee archivos nuevos tras un cambio de symlink sin reiniciarse. Al migrar cada servicio
hay que reiniciarlo (o usar `pwd -P`) en una ventana sin VMs vivas.

## Patrones de diseño (Refactoring Guru)

**No.** Son dos scripts de shell con una tabla de datos (`componentes.tsv`) y una biblioteca de funciones; no hay
jerarquía de tipos ni variantes de comportamiento que justifiquen un patrón (no hay ≥3 casos de una misma
variación). La tabla de componentes como lista blanca es configuración, no un patrón.

## Contratos comunes (lo que fijan los tests)

**`infra-versionada/lib.sh`** (se carga con `source`; no fija `set`, no ejecuta nada salvo exportar variables):
- Variables: `INFRA_DIR` (dir de lib.sh), `INFRA_OPT="${INFRA_OPT:-$HOME/.local/opt}"`,
  `INFRA_COMPONENTES="${INFRA_COMPONENTES:-$INFRA_DIR/componentes.tsv}"`, `INFRA_TIMEOUT="${INFRA_TIMEOUT:-60}"`.
- Exporta siempre `GIT_NO_LAZY_FETCH=1 GIT_TERMINAL_PROMPT=0 GIT_OPTIONAL_LOCKS=0`,
  `DBUS_SESSION_BUS_ADDRESS=unix:path=/nonexistent` y
  `GIT_SSH_COMMAND="${GIT_SSH_COMMAND:-ssh -o BatchMode=yes -o ConnectTimeout=10 -o ServerAliveInterval=15}"`.
- `error()` imprime `error: <msg>` a stderr y **no** sale.
- `git_seguro <args>` = `git -c core.fsmonitor=false -c core.hooksPath=/dev/null -c gc.auto=0 -c maintenance.auto=false -c fetch.writeCommitGraph=false <args>`.
- `git_red <args>` = lo mismo + `-c credential.helper=` (anula el helper global de gh, que se cuelga sin DBUS),
  envuelto en `timeout "$INFRA_TIMEOUT"` y con `</dev/null`.
- `expandir_origen <o>`: `~/x` → `$HOME/x`; lo demás igual.
- `origen_valido <o>`: rc 0 solo para `^https://github\.com/(buguenocesar92|muni-graneros)/[A-Za-z0-9._-]+(\.git)?$`
  o para una ruta absoluta `^/[A-Za-z0-9._/-]+$` sin `..`. Cualquier userinfo (`tok@`) queda fuera.
- `componente <nombre>`: nombre `^[a-z][a-z0-9-]{1,39}$`; busca la fila en `$INFRA_COMPONENTES` (TAB, `#` = comentario,
  exactamente 6 columnas: `nombre entidad origen subruta patron troncal`); valida entidad `muni|personal`, subruta `.`
  o segmentos `[A-Za-z0-9._-]+` sin `..`, troncal `^[A-Za-z0-9._/-]+$`; deja `C_ENTIDAD C_ORIGEN`(expandido)
  `C_SUBRUTA C_PATRON C_TRONCAL`. rc 1 si no está o la fila es inválida.
- `nombres_componentes`: un nombre por línea (filas no comentadas).
- `version_actual <c>`: basename del destino del symlink `$INFRA_OPT/<c>/actual`, o `sin-desplegar`.
- `preparar_auth <origen>`: si es `https://github.com/<dueño>/…`, `INFRA_TOKEN="$("${GH_BIN:-gh}" auth token --user <dueño> </dev/null)"`
  exportado, y un `GIT_ASKPASS` en `mktemp -d "${TMPDIR:-/tmp}/infra-auth.XXXXXX"` (0700) cuyo texto es
  `#!/bin/sh` + `case "$1" in *[Uu]sername*) echo x-access-token ;; *) printf "%s\n" "$INFRA_TOKEN" ;; esac`
  (el token **nunca** se escribe en disco). Ruta local: no hace nada, rc 0. Sin token: rc 1.
  `limpiar_auth` borra ese directorio y hace `unset INFRA_TOKEN GIT_ASKPASS INFRA_ASKPASS_DIR`.

**Disposición en disco** de un componente: `$INFRA_OPT/<c>/.espejo.git` (bare, interno), `$INFRA_OPT/<c>/<tag>/`
(export de `git archive`, sin `.git`, todo `a-w`, con `.infra-version`: líneas `componente= tag= commit= firmado=si|no fecha=`),
`$INFRA_OPT/<c>/actual` → symlink **relativo** a `<tag>`, `$INFRA_OPT/<c>/.lock` (flock).

**`infra-versionada/componentes.tsv`** (contenido exacto, columnas separadas por TAB):
```
# componentes.tsv: infraestructura del Xeon que corre desde versiones etiquetadas (desplegar-infra, reporte-deriva).
# Columnas separadas por TAB: nombre  entidad(muni|personal)  origen  subruta(.|dir)  patrón_del_tag(ERE)  troncal
# origen: https://github.com/<buguenocesar92|muni-graneros>/<repo>.git o ruta local absoluta ("~/" se expande).
ci-xeon	personal	https://github.com/buguenocesar92/ci-xeon.git	.	^v[0-9]+\.[0-9]+\.[0-9]+$	main
ci-xeon-personal	personal	https://github.com/buguenocesar92/ci-xeon.git	.	^v[0-9]+\.[0-9]+\.[0-9]+$	main
scripts	personal	https://github.com/buguenocesar92/scripts.git	.	^scripts-v[0-9]+\.[0-9]+\.[0-9]+$	main
config-claude-hooks	personal	~/config-claude.git	hooks	^hooks-v[0-9]+\.[0-9]+\.[0-9]+$	main
```

**`infra-versionada/tests/ayudante.bash`** (contenido exacto; lo cargan las cuatro suites con `load ayudante`;
la Tarea 1 crea el archivo con todo su contenido, incluidas las funciones de deriva que usan las Tareas 3-4):
```bash
# ayudante: fixtures comunes de las suites de infra-versionada (repos git temporales, stubs, tabla de componentes).
RAIZ="$(cd "$(dirname "${BATS_TEST_FILENAME}")/.." && pwd)"
export RAIZ

# Entorno aislado: git sin la config del usuario, $INFRA_OPT temporal y stubs de systemctl y avisar-telegram.
preparar_entorno() {
  export GIT_CONFIG_GLOBAL="$BATS_TEST_TMPDIR/gitconfig"
  export GIT_CONFIG_NOSYSTEM=1
  git config --global user.name "Prueba"
  git config --global user.email "prueba@example.invalid"
  git config --global init.defaultBranch main
  git config --global advice.detachedHead false
  git config --global tag.gpgSign false
  export INFRA_OPT="$BATS_TEST_TMPDIR/opt"
  export INFRA_COMPONENTES="$BATS_TEST_TMPDIR/componentes.tsv"
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"; : > "$STUB_LOG"
  unset INFRA_EXIGIR_FIRMA STUB_AVISAR_RC
  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
  cat > "$B/systemctl" <<'EOF'
#!/usr/bin/env bash
echo "systemctl $*" >> "$STUB_LOG"
EOF
  cat > "$B/avisar-telegram" <<'EOF'
#!/usr/bin/env bash
{ printf 'avisar-telegram\n'; printf '%s\n' "$1"; printf -- '--fin--\n'; } >> "$STUB_LOG"
exit "${STUB_AVISAR_RC:-0}"
EOF
  chmod +x "$B/systemctl" "$B/avisar-telegram"
  export PATH="$B:$PATH"
  export AVISAR_TELEGRAM_BIN="$B/avisar-telegram"
}

# Los directorios desplegados son de solo lectura: sin esto bats no puede borrar $BATS_TEST_TMPDIR.
teardown() { chmod -R u+w "$BATS_TEST_TMPDIR" 2>/dev/null || true; }

# Origen bare + clon de trabajo con app.sh ("echo v1") y sub/dato.txt en main; registra el componente "demo".
crear_componente_demo() {
  ORIGEN="$BATS_TEST_TMPDIR/origen.git"
  TRABAJO="$BATS_TEST_TMPDIR/trabajo"
  git init -q --bare "$ORIGEN"
  git init -q -b main "$TRABAJO"
  git -C "$TRABAJO" remote add origin "$ORIGEN"
  echo 'echo v1' > "$TRABAJO/app.sh"
  mkdir -p "$TRABAJO/sub"; echo dato > "$TRABAJO/sub/dato.txt"
  git -C "$TRABAJO" add -A
  git -C "$TRABAJO" commit -qm base
  git -C "$TRABAJO" push -q origin main
  printf 'demo\tpersonal\t%s\t.\t^v[0-9]+\\.[0-9]+\\.[0-9]+$\tmain\n' "$ORIGEN" > "$INFRA_COMPONENTES"
}

# etiquetar <tag>: tag anotado en el HEAD del clon de trabajo, publicado en el origen
etiquetar() { git -C "$TRABAJO" tag -a "$1" -m "version $1"; git -C "$TRABAJO" push -q origin "refs/tags/$1"; }

# nueva_version <contenido de app.sh>: commit en main publicado
nueva_version() { echo "$1" > "$TRABAJO/app.sh"; git -C "$TRABAJO" commit -qam "cambio"; git -C "$TRABAJO" push -q origin main; }

desplegar() { run --separate-stderr "$RAIZ/desplegar-infra" "$@"; }

# Árbol $DEV con muni/, personal/ y scripts/ para reporte-deriva. Los remotos registrados son URLs reales de GitHub;
# url.<local>.insteadOf las redirige a repos bare locales, así el fetch funciona sin red.
preparar_dev() {
  DEV="$BATS_TEST_TMPDIR/Dev"; REMOTOS="$BATS_TEST_TMPDIR/remotos"
  mkdir -p "$DEV/muni" "$DEV/personal" "$DEV/scripts" "$REMOTOS"
  git config --global url."$REMOTOS/muni-graneros/".insteadOf "https://github.com/muni-graneros/"
  git config --global url."$REMOTOS/muni-graneros/".insteadOf "git@github-graneros:muni-graneros/" --add
  git config --global url."$REMOTOS/buguenocesar92/".insteadOf "https://github.com/buguenocesar92/"
  export DERIVA_RAICES="$DEV/muni:$DEV/personal:$DEV/scripts"
  : > "$INFRA_COMPONENTES"
}

# crear_repo <ruta-checkout> <url-origin-registrada>: origen bare + checkout en main con un commit publicado.
crear_repo() {
  local dir="$1" url="$2" dueno repo
  dueno="$(sed -E 's#^(https://github\.com/|git@github-graneros:)([^/]+)/.*#\2#' <<<"$url")"
  repo="$(basename "$url")"
  mkdir -p "$REMOTOS/$dueno"
  git init -q --bare "$REMOTOS/$dueno/$repo"
  git init -q -b main "$dir"
  git -C "$dir" config remote.origin.url "$url"
  git -C "$dir" config remote.origin.fetch '+refs/heads/*:refs/remotes/origin/*'
  echo base > "$dir/base.txt"
  git -C "$dir" add base.txt
  git -C "$dir" commit -qm base
  git -C "$dir" push -q origin main
  git -C "$dir" fetch -q origin
  git -C "$dir" branch -q --set-upstream-to=origin/main main
}

# avanzar_origen <ruta-checkout>: publica un commit en origin/main desde un clon aparte (el checkout queda atrasado)
avanzar_origen() {
  local url otro="$BATS_TEST_TMPDIR/otro-$RANDOM"
  url="$(git -C "$1" config --get remote.origin.url)"
  git clone -q "$url" "$otro"
  echo mas >> "$otro/base.txt"; git -C "$otro" commit -qam avance; git -C "$otro" push -q origin main
}

deriva() { run --separate-stderr "$RAIZ/reporte-deriva" "$@"; }
```

## Tarea 1: `desplegar-infra` — exportar un tag anotado a un directorio inmutable y mover `actual` atómicamente

Archivos (crear): `infra-versionada/lib.sh`, `infra-versionada/desplegar-infra` (ejecutable, `chmod +x`),
`infra-versionada/componentes.tsv`, `infra-versionada/tests/ayudante.bash`, `infra-versionada/tests/desplegar-infra.bats`.

Contrato de `desplegar-infra`:
- Uso: `desplegar-infra [--dry-run] <componente> <tag>` (despliega y activa; actúa por defecto porque crea una versión
  nueva y es reversible con `--activar`), `desplegar-infra --activar <componente> <tag>` y
  `desplegar-infra --estado <componente>` (Tarea 2). Salidas: 0 ok · 1 fallo o dato inválido · 2 uso · 3 ocupado.
- `set -euo pipefail`, `LC_ALL=C`, `umask 022`; carga `lib.sh` con
  `source "$(dirname "$(readlink -f "${BASH_SOURCE[0]}")")/lib.sh"` y `# shellcheck source-path=SCRIPTDIR source=lib.sh`.
- Orden: (1) opción desconocida → 2; número de posicionales incorrecto → 2. (2) `componente` falla →
  `componente desconocido …` rc 1 (incluye `../demo`). (3) tag `^[A-Za-z0-9][A-Za-z0-9._+-]{0,79}$` y `=~ $C_PATRON`,
  si no → `… no cumple el patrón …` rc 1. (4) `mkdir -p "$INFRA_OPT/<c>"`, `exec 9>"$BASE/.lock"; flock -n 9` o
  `otro despliegue de <c> está en curso` rc 3. (5) `origen_valido` o `origen no permitido para <c>` rc 1 (el mensaje
  **no** repite la URL). (6) Espejo: `git_seguro init -q --bare` + `remote add origin` la primera vez; luego `remote set-url`.
  (7) `preparar_auth` (o `sin token …` rc 1) y **fetch acotado sin forzar el tag**:
  `git_red -C "$ESPEJO" fetch -q --no-tags origin "refs/tags/$TAG:refs/tags/$TAG" "+refs/heads/$C_TRONCAL:refs/remotes/origin/$C_TRONCAL"`;
  si falla → `no se pudo traer <tag> de <c> (no existe, el tag cambió en el origen o el remoto no responde)` rc 1
  (git rechaza actualizar un tag ya presente que cambió: así se detecta un tag movido). `limpiar_auth` siempre.
  (8) `git_seguro cat-file -t refs/tags/$TAG` debe ser `tag`, si no `el tag <tag> no está anotado` rc 1.
  (9) `merge-base --is-ancestor <commit> refs/remotes/origin/<troncal>` o `el tag <tag> está fuera de <troncal>` rc 1.
  (10) `git_seguro verify-tag` → `firmado=si|no`; con `INFRA_EXIGIR_FIRMA=1` y sin firma → `… no tiene firma válida` rc 1.
  (11) Si `$BASE/<tag>` existe: su `commit=` debe ser el del tag, si no `la versión desplegada <tag> no coincide con el tag: el tag cambió`
  rc 1; si coincide no se reexporta (mismo inodo). Si no existe: `mktemp -d "$BASE/.tmp-XXXXXX"`,
  `git_seguro archive --format=tar <commit>` (o `<commit>:<subruta>` si la subruta no es `.`) `| tar -x -C`,
  escribir `.infra-version`, `chmod -R a-w`, `mv -T` al nombre final; un `trap` limpia el temporal (con `chmod -R u+w`)
  si algo falla. `--dry-run` hace (1)-(11) sin crear la versión ni el symlink e imprime una línea con `dry-run`.
  (12) Swap atómico: `ln -sfn -- "$TAG" "$BASE/.actual.nuevo.$$"` y `mv -Tf -- "$BASE/.actual.nuevo.$$" "$BASE/actual"`.
  Imprime `componente=<c> tag=<t> commit=<sha> firmado=<si|no> actual=<t>`.
- Nunca llama a `systemctl` ni reinicia nada.

Test (escribirlo primero, completo): `infra-versionada/tests/desplegar-infra.bats`
```bash
#!/usr/bin/env bats
# desplegar-infra: exporta un tag anotado de la troncal a un directorio inmutable y mueve "actual" de forma atómica.
bats_require_minimum_version 1.5.0
load ayudante

setup() { preparar_entorno; crear_componente_demo; }

@test "despliega un tag anotado en un directorio de solo lectura, sin .git, y apunta actual a él" {
  etiquetar v1.0.0
  desplegar demo v1.0.0
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(readlink "$INFRA_OPT/demo/actual")" = "v1.0.0" ]
  [ "$(cat "$INFRA_OPT/demo/actual/app.sh")" = "echo v1" ]
  [ -f "$INFRA_OPT/demo/v1.0.0/sub/dato.txt" ]
  [ ! -e "$INFRA_OPT/demo/v1.0.0/.git" ]
  [ ! -w "$INFRA_OPT/demo/v1.0.0" ]
  [ ! -w "$INFRA_OPT/demo/v1.0.0/app.sh" ]
  commit="$(git -C "$TRABAJO" rev-parse HEAD)"
  grep -qx "commit=$commit" "$INFRA_OPT/demo/v1.0.0/.infra-version"
  grep -qx "tag=v1.0.0" "$INFRA_OPT/demo/v1.0.0/.infra-version"
  grep -qx "firmado=no" "$INFRA_OPT/demo/v1.0.0/.infra-version"
  [[ "$output" == *"actual=v1.0.0"* ]]
}

@test "rechaza un tag ligero (no anotado) y no crea nada" {
  git -C "$TRABAJO" tag v1.0.1
  git -C "$TRABAJO" push -q origin refs/tags/v1.0.1
  desplegar demo v1.0.1
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"no está anotado"* ]]
  [ ! -e "$INFRA_OPT/demo/v1.0.1" ]
  [ ! -e "$INFRA_OPT/demo/actual" ]
}

@test "rechaza un tag que no cumple el patrón del componente" {
  etiquetar prueba-1
  desplegar demo prueba-1
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"no cumple el patrón"* ]]
  [ ! -e "$INFRA_OPT/demo/prueba-1" ]
}

@test "rechaza un componente que no está en la tabla y un nombre con caracteres de ruta" {
  desplegar otro v1.0.0
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"componente desconocido"* ]]
  desplegar ../demo v1.0.0
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"componente desconocido"* ]]
  [ ! -e "$INFRA_OPT/otro" ]
}

@test "sin argumentos o con una opción desconocida sale con 2" {
  desplegar
  [ "$status" -eq 2 ]
  desplegar demo
  [ "$status" -eq 2 ]
  desplegar --forzar demo v1.0.0
  [ "$status" -eq 2 ]
}

@test "rechaza un tag cuyo commit no está en la troncal" {
  git -C "$TRABAJO" checkout -q -b feature/x
  nueva_version 'echo rama'
  git -C "$TRABAJO" tag -a v2.0.0 -m v2
  git -C "$TRABAJO" push -q origin refs/tags/v2.0.0
  desplegar demo v2.0.0
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"fuera de main"* ]]
  [ ! -e "$INFRA_OPT/demo/v2.0.0" ]
}

@test "un segundo tag cambia actual con un rename atómico y conserva la versión anterior" {
  etiquetar v1.0.0
  desplegar demo v1.0.0
  [ "$status" -eq 0 ]
  nueva_version 'echo v2'
  etiquetar v1.1.0
  desplegar demo v1.1.0
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(readlink "$INFRA_OPT/demo/actual")" = "v1.1.0" ]
  [ "$(cat "$INFRA_OPT/demo/actual/app.sh")" = "echo v2" ]
  [ "$(cat "$INFRA_OPT/demo/v1.0.0/app.sh")" = "echo v1" ]
  run bash -c "ls -A '$INFRA_OPT/demo' | grep -E '^\.(tmp-|actual\.nuevo)'"
  [ "$status" -eq 1 ]
}

@test "redesplegar el mismo tag es idempotente: no reexporta el directorio" {
  etiquetar v1.0.0
  desplegar demo v1.0.0
  [ "$status" -eq 0 ]
  inodo="$(stat -c %i "$INFRA_OPT/demo/v1.0.0")"
  desplegar demo v1.0.0
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(stat -c %i "$INFRA_OPT/demo/v1.0.0")" = "$inodo" ]
}

@test "un tag movido en el origen se rechaza y la versión desplegada no cambia" {
  etiquetar v1.0.0
  desplegar demo v1.0.0
  [ "$status" -eq 0 ]
  nueva_version 'echo movido'
  git -C "$TRABAJO" tag -f -a v1.0.0 -m "movido"
  git -C "$TRABAJO" push -q -f origin refs/tags/v1.0.0
  desplegar demo v1.0.0
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"el tag cambió"* ]]
  [ "$(readlink "$INFRA_OPT/demo/actual")" = "v1.0.0" ]
  [ "$(cat "$INFRA_OPT/demo/v1.0.0/app.sh")" = "echo v1" ]
}

@test "un tag movido se rechaza también con un espejo nuevo (versión ya desplegada con otro commit)" {
  etiquetar v1.0.0
  desplegar demo v1.0.0
  [ "$status" -eq 0 ]
  chmod -R u+w "$INFRA_OPT/demo/.espejo.git"; rm -rf "$INFRA_OPT/demo/.espejo.git"
  nueva_version 'echo movido'
  git -C "$TRABAJO" tag -f -a v1.0.0 -m "movido"
  git -C "$TRABAJO" push -q -f origin refs/tags/v1.0.0
  desplegar demo v1.0.0
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"el tag cambió"* ]]
  [ "$(cat "$INFRA_OPT/demo/v1.0.0/app.sh")" = "echo v1" ]
}

@test "--dry-run valida el tag pero no crea la versión ni el symlink" {
  etiquetar v1.0.0
  desplegar --dry-run demo v1.0.0
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [[ "$output" == *"dry-run"* ]]
  [ ! -e "$INFRA_OPT/demo/v1.0.0" ]
  [ ! -e "$INFRA_OPT/demo/actual" ]
}

@test "con subruta exporta solo ese subdirectorio como raíz de la versión" {
  printf 'sub\tpersonal\t%s\tsub\t^sub-v[0-9]+\\.[0-9]+\\.[0-9]+$\tmain\n' "$ORIGEN" >> "$INFRA_COMPONENTES"
  etiquetar sub-v1.0.0
  desplegar sub sub-v1.0.0
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ -f "$INFRA_OPT/sub/actual/dato.txt" ]
  [ ! -e "$INFRA_OPT/sub/actual/app.sh" ]
}

@test "INFRA_EXIGIR_FIRMA=1 rechaza un tag anotado sin firma" {
  etiquetar v1.0.0
  INFRA_EXIGIR_FIRMA=1 desplegar demo v1.0.0
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"firma"* ]]
  [ ! -e "$INFRA_OPT/demo/v1.0.0" ]
}

@test "un origen con credenciales en la URL o de otra cuenta se rechaza antes de tocar la red" {
  printf 'cred\tpersonal\thttps://tok@github.com/buguenocesar92/x.git\t.\t^v.*$\tmain\n' >> "$INFRA_COMPONENTES"
  printf 'ajeno\tpersonal\thttps://github.com/otra-cuenta/x.git\t.\t^v.*$\tmain\n' >> "$INFRA_COMPONENTES"
  desplegar cred v1.0.0
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"origen no permitido"* ]]
  [[ "$stderr" != *"tok@"* ]]
  desplegar ajeno v1.0.0
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"origen no permitido"* ]]
  [ ! -e "$INFRA_OPT/cred/.espejo.git" ]
}

@test "un tag inexistente o un origen caído falla con 1 y sin restos temporales" {
  desplegar demo v9.9.9
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"no se pudo traer"* ]]
  run bash -c "ls -A '$INFRA_OPT/demo' | grep -E '^\.tmp-|^v'"
  [ "$status" -eq 1 ]
}

@test "nunca llama a systemctl ni reinicia servicios" {
  etiquetar v1.0.0
  desplegar demo v1.0.0
  [ "$status" -eq 0 ]
  run grep -c systemctl "$STUB_LOG"
  [ "$output" = "0" ]
}

@test "la tabla de componentes del repo es válida: 6 columnas, entidad, origen y patrón" {
  export INFRA_COMPONENTES="$RAIZ/componentes.tsv"
  # shellcheck source=../lib.sh
  source "$RAIZ/lib.sh"
  n=0
  while IFS= read -r c; do
    n=$((n + 1))
    componente "$c" || { echo "fila inválida: $c"; return 1; }
    origen_valido "$C_ORIGEN" || { echo "origen inválido: $c"; return 1; }
    rc=0; grep -E -- "$C_PATRON" </dev/null >/dev/null || rc=$?
    [ "$rc" -le 1 ] || { echo "patrón inválido: $c"; return 1; }
  done < <(nombres_componentes)
  [ "$n" -ge 4 ]
}

@test "preparar_auth: el token de gh llega solo por GIT_ASKPASS desde el entorno, nunca escrito en disco" {
  cat > "$B/gh" <<'EOS'
#!/usr/bin/env bash
echo "gh $*" >> "$STUB_LOG"
echo TOKEN-PRUEBA-123
EOS
  chmod +x "$B/gh"
  # shellcheck source=../lib.sh
  source "$RAIZ/lib.sh"
  preparar_auth https://github.com/muni-graneros/x.git
  grep -qx 'gh auth token --user muni-graneros' "$STUB_LOG"
  [ "$("$GIT_ASKPASS" 'Username for https://github.com')" = "x-access-token" ]
  [ "$("$GIT_ASKPASS" 'Password for https://github.com')" = "TOKEN-PRUEBA-123" ]
  run grep -rl TOKEN-PRUEBA-123 "$(dirname "$GIT_ASKPASS")"
  [ "$status" -ne 0 ]
  dir="$(dirname "$GIT_ASKPASS")"
  limpiar_auth
  [ ! -e "$dir" ]
  [ -z "${INFRA_TOKEN:-}" ]
}

@test "preparar_auth: una ruta local no pide token" {
  # shellcheck source=../lib.sh
  source "$RAIZ/lib.sh"
  preparar_auth /srv/repo.git
  [ -z "${GIT_ASKPASS:-}" ]
  run grep -c '^gh ' "$STUB_LOG"
  [ "$output" = "0" ]
}
```

Verificación:
- Rojo (antes del código, con `ayudante.bash` y el `.bats` ya escritos):
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra-versionada 1 --rojo 'bats infra-versionada/tests/desplegar-infra.bats'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra-versionada 1 'bats infra-versionada/tests/desplegar-infra.bats && shellcheck -x infra-versionada/desplegar-infra infra-versionada/lib.sh infra-versionada/tests/ayudante.bash'`
  Salida esperada: `1..19`, 19 líneas `ok`, sin salida de shellcheck, `exit=0`.

Criterios de aceptación: los 19 tests en verde; shellcheck limpio (cada `disable` con motivo en la misma línea);
ningún token en argv ni en disco; commit `git commit --only -- infra-versionada/lib.sh infra-versionada/desplegar-infra infra-versionada/componentes.tsv infra-versionada/tests/ayudante.bash infra-versionada/tests/desplegar-infra.bats`
con mensaje en español sin atribución a IA.

## Tarea 2: `desplegar-infra --activar` (rollback), `--estado` y candado por componente

Archivos: `infra-versionada/desplegar-infra` (modificar), `infra-versionada/tests/activar-estado.bats` (crear).

Contrato:
- `--activar <c> <tag>`: sin red ni espejo. Tras el candado (paso 4), exige `-d "$BASE/<tag>"` y que su
  `.infra-version` tenga `tag=<tag>`; si no → `la versión <tag> de <c> no está desplegada` rc 1 y `actual` intacto.
  Si sí → mismo swap atómico del paso 12; imprime `componente=<c> actual=<tag>`.
- `--estado <c>` (un solo posicional; no toma el candado ni crea directorios): imprime
  `componente=<c>`, `actual=<tag|sin-desplegar>` y `versiones=<lista separada por comas, sort -V, sin entradas que empiecen con punto>`
  (vacía si `$BASE` no existe). rc 0.
- Candado: con `$BASE/.lock` tomado por otro proceso, `desplegar` y `--activar` salen con 3 y el mensaje contiene `en curso`.

Test (escribirlo primero, completo): `infra-versionada/tests/activar-estado.bats`
```bash
#!/usr/bin/env bats
# desplegar-infra --activar (rollback sin red), --estado y candado por componente.
bats_require_minimum_version 1.5.0
load ayudante

setup() {
  preparar_entorno
  crear_componente_demo
  etiquetar v1.0.0
  desplegar demo v1.0.0
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  nueva_version 'echo v2'
  etiquetar v1.1.0
  desplegar demo v1.1.0
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
}

@test "--activar vuelve a una versión ya desplegada sin tocar la red (rollback)" {
  mv "$ORIGEN" "$ORIGEN.caido"
  desplegar --activar demo v1.0.0
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(readlink "$INFRA_OPT/demo/actual")" = "v1.0.0" ]
  [ "$(cat "$INFRA_OPT/demo/actual/app.sh")" = "echo v1" ]
  [ -d "$INFRA_OPT/demo/v1.1.0" ]
}

@test "--activar de una versión no desplegada falla y deja actual como estaba" {
  desplegar --activar demo v3.0.0
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"no está desplegada"* ]]
  [ "$(readlink "$INFRA_OPT/demo/actual")" = "v1.1.0" ]
}

@test "--activar rechaza un directorio cuya marca de versión no coincide con el nombre" {
  chmod u+w "$INFRA_OPT/demo"
  mkdir "$INFRA_OPT/demo/v1.2.0"
  printf 'tag=v1.0.0\n' > "$INFRA_OPT/demo/v1.2.0/.infra-version"
  desplegar --activar demo v1.2.0
  [ "$status" -eq 1 ]
  [ "$(readlink "$INFRA_OPT/demo/actual")" = "v1.1.0" ]
}

@test "--estado informa la versión activa y las desplegadas, ordenadas por versión" {
  desplegar --estado demo
  [ "$status" -eq 0 ]
  [[ "$output" == *"actual=v1.1.0"* ]]
  [[ "$output" == *"versiones=v1.0.0,v1.1.0"* ]]
}

@test "--estado de un componente nunca desplegado dice sin-desplegar" {
  printf 'otro\tpersonal\t%s\t.\t^v.*$\tmain\n' "$ORIGEN" >> "$INFRA_COMPONENTES"
  desplegar --estado otro
  [ "$status" -eq 0 ]
  [[ "$output" == *"actual=sin-desplegar"* ]]
}

@test "con otro despliegue del mismo componente en curso sale con 3 sin cambiar actual" {
  exec 8>"$INFRA_OPT/demo/.lock"
  flock 8
  desplegar --activar demo v1.0.0
  exec 8>&-
  [ "$status" -eq 3 ]
  [[ "$stderr" == *"en curso"* ]]
  [ "$(readlink "$INFRA_OPT/demo/actual")" = "v1.1.0" ]
}

@test "actual siempre es un symlink relativo: mover \$INFRA_OPT no rompe la versión activa" {
  [ "$(readlink "$INFRA_OPT/demo/actual")" = "v1.1.0" ]
  chmod -R u+w "$INFRA_OPT"
  mv "$INFRA_OPT" "$BATS_TEST_TMPDIR/opt2"
  [ "$(cat "$BATS_TEST_TMPDIR/opt2/demo/actual/app.sh")" = "echo v2" ]
}
```

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra-versionada 2 --rojo 'bats infra-versionada/tests/activar-estado.bats'`
  (si la Tarea 1 ya implementó el candado, al menos `--activar` y `--estado` fallan).
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra-versionada 2 'bats infra-versionada/tests/desplegar-infra.bats infra-versionada/tests/activar-estado.bats && shellcheck -x infra-versionada/desplegar-infra'`
  Salida esperada: `1..26`, 26 `ok`, `exit=0`.

Criterios: rollback sin red demostrado (el test mueve el origen antes de `--activar`); `actual` sigue siendo symlink
relativo; commit `git commit --only -- infra-versionada/desplegar-infra infra-versionada/tests/activar-estado.bats`.

## Tarea 3: `reporte-deriva` — checkouts sucios, atrasados o fuera de main/develop, por entidad

Archivos: `infra-versionada/reporte-deriva` (crear, ejecutable), `infra-versionada/tests/reporte-deriva-repos.bats` (crear).

Contrato:
- Uso: `reporte-deriva [--seco] [--sin-red]`; opción desconocida → 2. `set -uo pipefail` **sin `-e`** (comentado:
  un repo roto no corta el reporte). Carga `lib.sh` igual que `desplegar-infra`. Variables:
  `DERIVA_RAICES="${DERIVA_RAICES:-$HOME/Dev/muni:$HOME/Dev/personal:$HOME/Dev/scripts}"`,
  `DERIVA_MAX_NOMBRES="${DERIVA_MAX_NOMBRES:-15}"` (validado `^[1-9][0-9]{0,3}$`, si no rc 2),
  `INFRA_TIMEOUT="${DERIVA_TIMEOUT:-20}"`, `AVISAR="${AVISAR_TELEGRAM_BIN:-avisar-telegram}"`.
- Repos: para cada raíz existente, la raíz misma si tiene `.git` (nombre = basename de la raíz) y cada `raíz/*/` que
  no sea symlink y tenga `.git` (nombre = `<basename raíz>/<basename repo>`). Nombre mostrado filtrado con
  `tr -c 'A-Za-z0-9._/-' '_'`. Nunca rutas absolutas en la salida.
- Entidad por `git_seguro -C <repo> config --get remote.origin.url` (la URL **cruda**, no `remote get-url`, que aplica
  `insteadOf`): `^(https://github\.com/|git@github\.com:|ssh://git@github\.com/)muni-graneros/` o `^git@github-graneros:`
  → muni (Graneros); el mismo prefijo con `buguenocesar92/` → personal (Hefesto); otro → solo suma a `SIN_ENTIDAD`
  (sin nombre, sin análisis).
- Estados (todo con `git_seguro`, que fija `GIT_OPTIONAL_LOCKS=0` vía lib: `git status` no reescribe el índice):
  rama = `symbolic-ref -q --short HEAD` (vacía si HEAD separado); `fuera` si no es `main|develop`;
  `sucios` si `status --porcelain=v1 --ignore-submodules=dirty` tiene ≥1 línea; con rama y sin `--sin-red`, y solo si
  la rama es `main|develop` o ya existe `refs/remotes/origin/<rama>`: `preparar_auth` + `git_red -C <repo> fetch -q --no-tags --no-recurse-submodules --no-write-fetch-head origin "+refs/heads/<rama>:refs/remotes/origin/<rama>"`;
  si falla → `sinfetch`; `limpiar_auth`. `atrasados` si existe `refs/remotes/origin/<rama>` y
  `rev-list --count HEAD..refs/remotes/origin/<rama>` > 0. Nada de checkout, reset, merge, pull ni escritura en el árbol.
- Mensaje por entidad (solo si tiene ≥1 repo o componente), primera línea exacta:
  `Deriva <Graneros|Hefesto> <AAAA-MM-DD>: <N> repos · <S> sucios · <A> atrasados · <F> fuera de main/develop · <X> sin fetch`;
  luego, solo las no vacías y en este orden, `sucios: …`, `atrasados: …`, `fuera de main/develop: …`, `sin fetch: …`
  con nombres ordenados (`sort`), separados por `, `, máximo `DERIVA_MAX_NOMBRES` y `(+N más)` al final. Si
  `SIN_ENTIDAD>0`, mensaje aparte: `Deriva sin entidad <AAAA-MM-DD>: <N> repos con origin no reconocido (solo conteo)`.
  Jamás nombres de rama, archivos, contenido ni rutas.
- `--seco`: imprime cada mensaje seguido de una línea `---` y no llama a `avisar-telegram` (el envío real es Tarea 4;
  en esta tarea basta con que `--seco` funcione).

Test (escribirlo primero, completo): `infra-versionada/tests/reporte-deriva-repos.bats`
```bash
#!/usr/bin/env bats
# reporte-deriva (checkouts): clasifica por entidad, detecta sucios/atrasados/fuera de main-develop, sin filtrar
# contenido ni ramas y sin modificar ningún checkout.
bats_require_minimum_version 1.5.0
load ayudante

setup() {
  preparar_entorno
  preparar_dev
  cat > "$B/gh" <<'EOF'
#!/usr/bin/env bash
echo "gh $*" >> "$STUB_LOG"
echo TOKEN-PRUEBA-DERIVA
EOF
  chmod +x "$B/gh"
  crear_repo "$DEV/muni/seguridad" https://github.com/muni-graneros/seguridad.git
  crear_repo "$DEV/muni/ferias" git@github-graneros:muni-graneros/ferias.git
  crear_repo "$DEV/personal/calify" https://github.com/buguenocesar92/calify.git
  crear_repo "$DEV/scripts" https://github.com/buguenocesar92/scripts.git
  crear_repo "$DEV/scripts/ci-xeon" https://github.com/buguenocesar92/ci-xeon.git
  echo /ci-xeon/ >> "$DEV/scripts/.git/info/exclude"   # como en el Xeon: el repo anidado no ensucia a scripts
}

# mensaje_de <Graneros|Hefesto>: el bloque de --seco que empieza por "Deriva <entidad>"
mensaje_de() { awk -v t="Deriva $1 " 'index($0, t) == 1 { p = 1 } /^---$/ { p = 0 } p' <<<"$output"; }

@test "clasifica por entidad: muni-graneros y el alias github-graneros a Graneros; buguenocesar92 a Hefesto" {
  deriva --seco --sin-red
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  g="$(mensaje_de Graneros)"; h="$(mensaje_de Hefesto)"
  [[ "$g" == *": 2 repos · 0 sucios · 0 atrasados · 0 fuera de main/develop · 0 sin fetch"* ]] || { echo "$output"; return 1; }
  [[ "$h" == *": 3 repos · 0 sucios"* ]] || { echo "$output"; return 1; }
}

@test "un checkout sucio sale por nombre en su entidad, sin contenido, archivos ni rutas" {
  echo 'SECRETO-PRUEBA-XYZ' > "$DEV/muni/seguridad/base.txt"
  echo 'otro' > "$DEV/muni/seguridad/nuevo-privado.txt"
  deriva --seco --sin-red
  [ "$status" -eq 0 ]
  g="$(mensaje_de Graneros)"; h="$(mensaje_de Hefesto)"
  [[ "$g" == *"1 sucios"* ]]
  [[ "$g" == *"sucios: muni/seguridad"* ]]
  [[ "$h" != *"seguridad"* ]]
  [[ "$output" != *"SECRETO-PRUEBA-XYZ"* ]]
  [[ "$output" != *"nuevo-privado"* ]]
  [[ "$output" != *"$BATS_TEST_TMPDIR"* ]]
}

@test "un checkout atrasado respecto de origin se detecta con un fetch acotado y no se mueve" {
  avanzar_origen "$DEV/personal/calify"
  antes="$(git -C "$DEV/personal/calify" rev-parse HEAD)"
  deriva --seco
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  h="$(mensaje_de Hefesto)"
  [[ "$h" == *"atrasados: personal/calify"* ]] || { echo "$output"; return 1; }
  [ "$(git -C "$DEV/personal/calify" rev-parse HEAD)" = "$antes" ]
  [ "$(cat "$DEV/personal/calify/base.txt")" = "base" ]
}

@test "--sin-red no hace fetch: el atraso no publicado localmente no aparece y no se pide token" {
  avanzar_origen "$DEV/personal/calify"
  deriva --seco --sin-red
  [ "$status" -eq 0 ]
  [[ "$(mensaje_de Hefesto)" != *"atrasados: "* ]]
  run grep -c '^gh ' "$STUB_LOG"
  [ "$output" = "0" ]
}

@test "fuera de main/develop sale por nombre de repo, nunca con el nombre de la rama; develop no cuenta" {
  git -C "$DEV/muni/ferias" checkout -q -b feature/rama-secreta-123
  git -C "$DEV/personal/calify" checkout -q -b develop
  deriva --seco --sin-red
  [ "$status" -eq 0 ]
  g="$(mensaje_de Graneros)"; h="$(mensaje_de Hefesto)"
  [[ "$g" == *"fuera de main/develop: muni/ferias"* ]]
  [[ "$h" != *"fuera de main/develop: "* ]]
  [[ "$output" != *"rama-secreta"* ]]
}

@test "un remoto caído deja el repo en 'sin fetch' y el reporte sigue con los demás" {
  mv "$REMOTOS/muni-graneros/seguridad.git" "$REMOTOS/caido.git"
  deriva --seco
  [ "$status" -eq 0 ]
  g="$(mensaje_de Graneros)"
  [[ "$g" == *"sin fetch: muni/seguridad"* ]] || { echo "$output"; return 1; }
  [[ "$g" == *": 2 repos"* ]]
}

@test "no modifica ningún checkout: HEAD, índice, árbol y estado quedan idénticos" {
  r="$DEV/muni/seguridad"
  avanzar_origen "$r"
  touch -d '2001-01-01' "$r/base.txt"   # stat distinto: un `git status` común reescribiría el índice
  echo sucio > "$r/sin-seguir.txt"
  head_antes="$(git -C "$r" rev-parse HEAD)"
  indice_antes="$(sha256sum < "$r/.git/index")"
  arbol_antes="$(cd "$r" && find . -path ./.git -prune -o -type f -print0 | sort -z | xargs -0 sha256sum)"
  deriva --seco
  [ "$status" -eq 0 ]
  [ "$(git -C "$r" rev-parse HEAD)" = "$head_antes" ]
  [ "$(sha256sum < "$r/.git/index")" = "$indice_antes" ]
  [ "$(cd "$r" && find . -path ./.git -prune -o -type f -print0 | sort -z | xargs -0 sha256sum)" = "$arbol_antes" ]
}

@test "no ejecuta el core.fsmonitor ni los hooks del checkout (con control positivo)" {
  r="$DEV/muni/seguridad"
  MARCA_FSM="$BATS_TEST_TMPDIR/marca-fsmonitor"; MARCA_HOOK="$BATS_TEST_TMPDIR/marca-hook"
  printf '#!/bin/sh\ntouch "%s"\nprintf "\\0"\n' "$MARCA_FSM" > "$BATS_TEST_TMPDIR/fsm.sh"
  printf '#!/bin/sh\ntouch "%s"\n' "$MARCA_HOOK" > "$r/.git/hooks/reference-transaction"
  chmod +x "$BATS_TEST_TMPDIR/fsm.sh" "$r/.git/hooks/reference-transaction"
  git -C "$r" config core.fsmonitor "$BATS_TEST_TMPDIR/fsm.sh"
  avanzar_origen "$r"
  deriva --seco
  [ "$status" -eq 0 ]
  [ ! -e "$MARCA_FSM" ]
  [ ! -e "$MARCA_HOOK" ]
  # control positivo: git sin las protecciones sí los ejecuta
  avanzar_origen "$r"
  git -C "$r" status --porcelain >/dev/null
  git -C "$r" fetch -q origin
  [ -e "$MARCA_FSM" ]
  [ -e "$MARCA_HOOK" ]
}

@test "un origin de otra cuenta solo suma al conteo 'sin entidad', sin nombre" {
  mkdir -p "$DEV/personal/ajeno"
  git init -q -b main "$DEV/personal/ajeno"
  git -C "$DEV/personal/ajeno" remote add origin https://gitlab.com/otro/ajeno.git
  deriva --seco --sin-red
  [ "$status" -eq 0 ]
  [[ "$output" == *"Deriva sin entidad "*": 1 repos con origin no reconocido"* ]]
  [[ "$output" != *"ajeno"* ]]
  [[ "$(mensaje_de Hefesto)" == *": 3 repos"* ]]
}

@test "las listas se recortan a DERIVA_MAX_NOMBRES con '(+N más)'" {
  for r in seguridad ferias; do echo x > "$DEV/muni/$r/x.txt"; done
  crear_repo "$DEV/muni/tercero" https://github.com/muni-graneros/tercero.git
  echo x > "$DEV/muni/tercero/x.txt"
  DERIVA_MAX_NOMBRES=2 deriva --seco --sin-red
  [ "$status" -eq 0 ]
  [[ "$(mensaje_de Graneros)" == *"sucios: muni/ferias, muni/seguridad (+1 más)"* ]] || { echo "$output"; return 1; }
}

@test "una opción desconocida sale con 2" {
  deriva --borrar
  [ "$status" -eq 2 ]
}
```

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra-versionada 3 --rojo 'bats infra-versionada/tests/reporte-deriva-repos.bats'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra-versionada 3 'bats infra-versionada/tests/reporte-deriva-repos.bats && shellcheck -x infra-versionada/reporte-deriva'`
  Salida esperada: `1..11`, 11 `ok`, `exit=0`.

Criterios: el test de índice/árbol y el de fsmonitor/hooks en verde (ambos fallan si se quita `GIT_OPTIONAL_LOCKS=0`
o `-c core.fsmonitor=false -c core.hooksPath=/dev/null`: comprobado por el arquitecto con mutación); commit
`git commit --only -- infra-versionada/reporte-deriva infra-versionada/tests/reporte-deriva-repos.bats`.

## Tarea 4: componentes en el reporte, envío por `avisar-telegram` y units del timer nocturno

Archivos: `infra-versionada/reporte-deriva` (modificar), `infra-versionada/systemd/reporte-deriva.service`,
`infra-versionada/systemd/reporte-deriva.timer` (crear), `infra-versionada/tests/reporte-deriva-envio.bats` (crear).

Contrato:
- Por cada componente de `nombres_componentes` con `componente` válido: `actual=$(version_actual)`; última tag:
  sin `--sin-red`, `origen_valido` + `preparar_auth` + `git_red ls-remote --tags --refs <origen>`, nombres sin
  `refs/tags/`, filtrados con `grep -E -- "$C_PATRON"`, `sort -V | tail -n1`; con `--sin-red`, `git_seguro -C "$INFRA_OPT/<c>/.espejo.git" tag -l`
  con el mismo filtro (sin espejo → `?`). Si la consulta falla → `?`.
  Estado, en este orden: `?` → `SIN_RED`; actual `sin-desplegar` → `SIN_DESPLEGAR`; sin tags → `SIN_TAGS` (última `-`);
  igual → `AL_DIA`; distinto → `DESFASADO`. Línea `- <c>: actual=<a> última=<u> <ESTADO>` bajo una línea `infra:` al final
  del mensaje de la entidad `C_ENTIDAD` del componente (muni → Graneros, personal → Hefesto).
- Cada mensaje se corta a 3900 caracteres (`${m:0:3900}`).
- Sin `--seco`: `"$AVISAR" "$mensaje" >/dev/null 2>&1 </dev/null` una vez por mensaje; si alguno falla, sigue con los
  demás, imprime `error: no se pudo enviar un aviso` y termina con 1. Nada se imprime en stdout.
- Units (contenido exacto):

`infra-versionada/systemd/reporte-deriva.service`
```ini
[Unit]
Description=Reporte nocturno de deriva de checkouts e infraestructura a Telegram (solo lectura)
After=network-online.target

[Service]
Type=oneshot
Environment=PATH=%h/.local/bin:/usr/local/bin:/usr/bin:/bin
# gh y git se cuelgan esperando el llavero de GNOME si hay un bus de sesión sin desbloquear.
Environment=DBUS_SESSION_BUS_ADDRESS=unix:path=/nonexistent
# Corre desde la versión etiquetada de scripts (desplegar-infra scripts <tag>), nunca desde ~/Dev/scripts.
ExecStart=%h/.local/opt/scripts/actual/infra-versionada/reporte-deriva
TimeoutStartSec=30m
MemoryMax=512M
Nice=10
IOSchedulingClass=idle
```
`infra-versionada/systemd/reporte-deriva.timer`
```ini
[Unit]
Description=Reporte de deriva de checkouts e infraestructura a las 06:30

[Timer]
OnCalendar=*-*-* 06:30
Persistent=true
RandomizedDelaySec=10m

[Install]
WantedBy=timers.target
```

Test (escribirlo primero, completo): `infra-versionada/tests/reporte-deriva-envio.bats`
```bash
#!/usr/bin/env bats
# reporte-deriva (infraestructura y envío): versión activa vs última tag por componente, un aviso por entidad,
# y los units systemd del timer nocturno.
bats_require_minimum_version 1.5.0
load ayudante

setup() {
  preparar_entorno
  preparar_dev
  crear_repo "$DEV/muni/seguridad" https://github.com/muni-graneros/seguridad.git
  crear_repo "$DEV/personal/calify" https://github.com/buguenocesar92/calify.git
  crear_componente_demo   # componente "demo", entidad personal, origen local $ORIGEN
}

mensaje_de() { awk -v t="Deriva $1 " 'index($0, t) == 1 { p = 1 } /^---$/ { p = 0 } p' <<<"$output"; }

@test "un componente desplegado en una tag vieja sale DESFASADO con actual y última" {
  etiquetar v1.0.0
  desplegar demo v1.0.0
  [ "$status" -eq 0 ]
  nueva_version 'echo v2'
  etiquetar v1.1.0
  deriva --seco
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [[ "$(mensaje_de Hefesto)" == *"- demo: actual=v1.0.0 última=v1.1.0 DESFASADO"* ]] || { echo "$output"; return 1; }
}

@test "un componente en la última tag sale AL_DIA; las tags que no cumplen el patrón no cuentan" {
  etiquetar v1.0.0
  desplegar demo v1.0.0
  [ "$status" -eq 0 ]
  git -C "$TRABAJO" tag -a otra-9.9.9 -m x; git -C "$TRABAJO" push -q origin refs/tags/otra-9.9.9
  deriva --seco
  [ "$status" -eq 0 ]
  [[ "$(mensaje_de Hefesto)" == *"- demo: actual=v1.0.0 última=v1.0.0 AL_DIA"* ]] || { echo "$output"; return 1; }
}

@test "un componente nunca desplegado (corre desde un checkout) sale SIN_DESPLEGAR" {
  etiquetar v1.0.0
  deriva --seco
  [ "$status" -eq 0 ]
  [[ "$(mensaje_de Hefesto)" == *"- demo: actual=sin-desplegar última=v1.0.0 SIN_DESPLEGAR"* ]] || { echo "$output"; return 1; }
}

@test "un componente cuyo origen no responde sale SIN_RED y el reporte sigue" {
  mv "$ORIGEN" "$ORIGEN.caido"
  deriva --seco
  [ "$status" -eq 0 ]
  [[ "$(mensaje_de Hefesto)" == *"- demo: actual=sin-desplegar última=? SIN_RED"* ]] || { echo "$output"; return 1; }
}

@test "--sin-red toma la última tag del espejo local de desplegar-infra" {
  etiquetar v1.0.0
  desplegar demo v1.0.0
  [ "$status" -eq 0 ]
  mv "$ORIGEN" "$ORIGEN.caido"
  deriva --seco --sin-red
  [ "$status" -eq 0 ]
  [[ "$(mensaje_de Hefesto)" == *"- demo: actual=v1.0.0 última=v1.0.0 AL_DIA"* ]] || { echo "$output"; return 1; }
}

@test "un componente de entidad muni va solo en el aviso de Graneros" {
  printf 'demo-muni\tmuni\t%s\t.\t^v[0-9]+\\.[0-9]+\\.[0-9]+$\tmain\n' "$ORIGEN" >> "$INFRA_COMPONENTES"
  etiquetar v1.0.0
  deriva --seco
  [ "$status" -eq 0 ]
  [[ "$(mensaje_de Graneros)" == *"- demo-muni: "* ]]
  [[ "$(mensaje_de Hefesto)" != *"demo-muni"* ]]
}

@test "sin --seco manda un aviso por entidad con avisar-telegram y no imprime los mensajes" {
  echo x > "$DEV/muni/seguridad/x.txt"
  deriva --sin-red
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(grep -c '^avisar-telegram$' "$STUB_LOG")" -eq 2 ]
  grep -q '^Deriva Graneros .*: 1 repos · 1 sucios' "$STUB_LOG"
  grep -q '^Deriva Hefesto .*: 1 repos · 0 sucios' "$STUB_LOG"
  [[ "$output" != *"Deriva "* ]]
}

@test "--seco nunca llama a avisar-telegram" {
  deriva --seco --sin-red
  [ "$status" -eq 0 ]
  run grep -c '^avisar-telegram$' "$STUB_LOG"
  [ "$output" = "0" ]
}

@test "si avisar-telegram falla sale con 1 pero intenta todos los avisos" {
  STUB_AVISAR_RC=1 deriva --sin-red
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"no se pudo enviar"* ]]
  [ "$(grep -c '^avisar-telegram$' "$STUB_LOG")" -eq 2 ]
}

@test "un mensaje nunca supera 3900 caracteres (límite de Telegram)" {
  for i in $(seq 1 60); do
    git init -q -b feature/x "$DEV/personal/repo-con-nombre-largo-para-llenar-el-mensaje-$i"
    git -C "$DEV/personal/repo-con-nombre-largo-para-llenar-el-mensaje-$i" remote add origin \
      "https://github.com/buguenocesar92/r$i.git"
    echo x > "$DEV/personal/repo-con-nombre-largo-para-llenar-el-mensaje-$i/x"
  done
  DERIVA_MAX_NOMBRES=500 deriva --seco --sin-red
  [ "$status" -eq 0 ]
  h="$(mensaje_de Hefesto)"
  [ "${#h}" -le 3900 ]
  [[ "$h" == *": 61 repos"* ]]
}

@test "el service ejecuta desde una versión desplegada (~/.local/opt/<c>/actual), nunca desde ~/Dev" {
  s="$RAIZ/systemd/reporte-deriva.service"
  grep -qx 'Type=oneshot' "$s"
  run grep -E '^ExecStart=' "$s"
  [ "${#lines[@]}" -eq 1 ]
  [[ "${lines[0]}" =~ ^ExecStart=%h/\.local/opt/scripts/actual/infra-versionada/reporte-deriva$ ]]
  run grep -E '^ExecStart=.*Dev/' "$s"
  [ "$status" -eq 1 ]
  grep -qE '^TimeoutStartSec=' "$s"
  grep -qE '^MemoryMax=' "$s"
  grep -qx 'Environment=DBUS_SESSION_BUS_ADDRESS=unix:path=/nonexistent' "$s"
}

@test "el timer es diario, persistente y su OnCalendar es válido para systemd" {
  t="$RAIZ/systemd/reporte-deriva.timer"
  cal="$(sed -n 's/^OnCalendar=//p' "$t")"
  [ -n "$cal" ]
  systemd-analyze calendar "$cal" >/dev/null
  grep -qx 'Persistent=true' "$t"
  grep -qx 'WantedBy=timers.target' "$t"
}
```

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra-versionada 4 --rojo 'bats infra-versionada/tests/reporte-deriva-envio.bats'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra-versionada 4 'bats infra-versionada/tests/reporte-deriva-envio.bats && shellcheck -x infra-versionada/reporte-deriva'`
  Salida esperada: `1..12`, 12 `ok`, `exit=0`.

Criterios: un aviso por entidad, ninguno con `--seco`; units que nunca apuntan a `~/Dev`; commit
`git commit --only -- infra-versionada/reporte-deriva infra-versionada/systemd/reporte-deriva.service infra-versionada/systemd/reporte-deriva.timer infra-versionada/tests/reporte-deriva-envio.bats`.

## Verificación final

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra-versionada final '~/bin/carga-segura infra-versionada -- bash -c "bats infra-versionada/tests/ && bats tests/herramientas-git-propias.bats publicar-ramas/tests && shellcheck -x infra-versionada/desplegar-infra infra-versionada/reporte-deriva infra-versionada/lib.sh infra-versionada/tests/ayudante.bash"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra-versionada final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra-versionada final 'universal-pattern-detector --with-semgrep .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh infra-versionada final 'test "$(git diff --name-only origin/main...HEAD | grep -v "^\.superpowers/minimax/infra-versionada/" | sort | tr "\n" " ")" = "infra-versionada/componentes.tsv infra-versionada/desplegar-infra infra-versionada/lib.sh infra-versionada/reporte-deriva infra-versionada/systemd/reporte-deriva.service infra-versionada/systemd/reporte-deriva.timer infra-versionada/tests/activar-estado.bats infra-versionada/tests/ayudante.bash infra-versionada/tests/desplegar-infra.bats infra-versionada/tests/reporte-deriva-envio.bats infra-versionada/tests/reporte-deriva-repos.bats "'
```
Esperado: `1..49` con 49 `ok` en `infra-versionada/tests/` y la línea base existente en verde (`bats tests/herramientas-git-propias.bats publicar-ramas/tests`: si algún test de esa línea base ya fallaba en `origin/main`, se deja constancia en verificacion.txt y no se arregla: está fuera de alcance); escáneres
sin hallazgo alto (salida 0); el diff limitado exactamente a esos 11 archivos (más el plan).

## Fuera de alcance

- Migrar cualquier servicio: cambiar `ExecStart` de `ci-xeon-*`, `strix-guard*`, `revision-semanal`,
  `minimax-nocturno`, reiniciar units o tocar `~/.config/systemd/user/`. Lo hace el arquitecto después, uno por uno,
  en ventana sin VMs vivas (ver el riesgo de `ci-xeon/despachador.sh:55`).
- Instalar o habilitar `reporte-deriva.timer`; crear tags (`v*`, `scripts-v*`, `hooks-v*`) o firmarlas.
- Poda de versiones viejas en `~/.local/opt`, `desplegar-infra` para el árbol de hooks vivos de `~/.config-claude`.
- Tocar el checkout vivo `~/Dev/scripts`, `ci-xeon`, `.githooks/`, `strix-guard/`, `publicar-ramas/` o la skill del arquitecto.
- Push, PR, CI, tags. Cambiar `avisar-telegram.sh`.

PLAN_LISTO
