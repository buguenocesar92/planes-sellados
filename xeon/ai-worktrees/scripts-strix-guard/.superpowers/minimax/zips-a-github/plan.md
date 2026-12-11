# Plan: zips de Hefesto → repos públicos en GitHub (buguenocesar92)

## Diagnóstico

- En `/home/cesar/Dev/*.zip` y `/home/cesar/Dev/work/*.zip` hay 73 zips. César pidió extraerlos en
  `~/Dev/<repo>`, publicarlos como repos **públicos** en su cuenta personal `buguenocesar92` y, una vez
  verificado el push, mover los zips a la papelera (`gio trash`, recuperable).
- El arquitecto (Claude) ya decidió qué entra: `/home/cesar/Dev/scripts/.superpowers/minimax/zips-a-github/manifiesto.tsv`
  (66 filas, `repo<TAB>zip[;zip;…]`, rutas absolutas). Quedaron fuera: 3 zips de 0 bytes, `analisis-eleventa-superficie.zip`
  (binarios propietarios de terceros), `hefesto-anonimizador.zip` (ya existe en local y en GitHub). Los 3 zips idénticos
  de nextcloud son una sola fila con 3 zips separados por `;` (se publica el primero, se mandan los 3 a la papelera).
- Ningún zip trae `.git`. Algunos traen una carpeta raíz única (`hefesto-taller/…`) y otros archivos sueltos en la
  raíz (`hefesto-pos-source.zip`: `app/`, `build/`, …) o varias carpetas (`hefesto-distribuidora-y-mantenciones.zip`).
  Si hay **una sola carpeta** en la raíz del zip (ignorando `__MACOSX`), su contenido se aplana en `~/Dev/<repo>`. Si no,
  todo va tal cual a `~/Dev/<repo>`.
- `~/Dev/laravel-arcop-panel` existe (repo de Graneros): por eso el destino se nombra por el **zip**, nunca por la carpeta
  interna. Si el destino ya existe, no se toca (`OMITIDO_EXISTE`).
- Herramientas instaladas: gitleaks 8.18.4 (`gitleaks detect --no-git`), bats 1.10.0, shellcheck 0.9.0 y gio.
- Identidad de git: la global de César. **Ningún commit lleva `Co-Authored-By` ni menciona a Claude o a la IA.**

Los scripts van en `/home/cesar/Dev/scripts/zips-a-github/` (repo git `/home/cesar/Dev/scripts`; todos los comandos se corren desde ahí) y siguen la skill `bash-bats`: dry-run por defecto,
`--ejecutar` para actuar, `error()` que no sale del script, códigos 0/1/2, binarios sobreescribibles con `*_BIN` y
`shellcheck -x` limpio.

## Tarea 1 — `preparar.sh` (extraer, git init, commit y gitleaks)

Archivos: `zips-a-github/preparar.sh`, `zips-a-github/tests/ayudante.bash` y
`zips-a-github/tests/preparar.bats`.

**Test primero** (`tests/ayudante.bash`):

```bash
# ayudante: rutas y fixtures comunes de las suites de zips-a-github.
RAIZ="$(cd "$(dirname "${BATS_TEST_FILENAME}")/.." && pwd)"
export RAIZ

# git sin depender de la config del usuario
preparar_git() {
  export GIT_CONFIG_GLOBAL="$BATS_TEST_TMPDIR/gitconfig"
  git config --global user.name "Prueba"
  git config --global user.email "prueba@example.invalid"
  git config --global init.defaultBranch main
}

# crea un zip a partir de un directorio: crear_zip <dir-con-contenido> <zip-salida>
crear_zip() { (cd "$1" && zip -qr "$2" .); }

# stub de gitleaks en PATH: rc controlado por STUB_GITLEAKS_RC
stub_gitleaks() {
  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
  cat > "$B/gitleaks" <<'EOF'
#!/usr/bin/env bash
echo "gitleaks $*" >> "$STUB_LOG"
exit "${STUB_GITLEAKS_RC:-0}"
EOF
  chmod +x "$B/gitleaks"; export PATH="$B:$PATH"
}
```

`tests/preparar.bats`:

```bash
#!/usr/bin/env bats
# preparar.sh: cada zip del manifiesto termina en <raiz>/<repo> como repo git con un commit y gitleaks corrido.
bats_require_minimum_version 1.5.0
load ayudante

setup() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"; : > "$STUB_LOG"
  preparar_git; stub_gitleaks
  D="$BATS_TEST_TMPDIR/dev"; mkdir -p "$D"
  F="$BATS_TEST_TMPDIR/fuente"; mkdir -p "$F/unica/sub"
  echo hola > "$F/unica/README.md"; echo x > "$F/unica/sub/a.txt"; echo y > "$F/unica/.gitignore"
  crear_zip "$F" "$BATS_TEST_TMPDIR/unica.zip"
  G="$BATS_TEST_TMPDIR/fuente2"; mkdir -p "$G/app" "$G/build"; echo 1 > "$G/package.json"; echo 2 > "$G/app/x.ts"
  crear_zip "$G" "$BATS_TEST_TMPDIR/suelto.zip"
  M="$BATS_TEST_TMPDIR/manifiesto.tsv"; E="$BATS_TEST_TMPDIR/estado.tsv"
}

@test "sin argumentos sale con 2" {
  run "$RAIZ/preparar.sh"
  [ "$status" -eq 2 ]
}

@test "dry-run (defecto) no crea nada y marca PENDIENTE" {
  printf 'repo-a\t%s\n' "$BATS_TEST_TMPDIR/unica.zip" > "$M"
  run "$RAIZ/preparar.sh" --manifiesto "$M" --raiz "$D" --estado "$E"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ ! -e "$D/repo-a" ]
  grep -qP '^repo-a\tPENDIENTE\t' "$E"
  [ ! -s "$STUB_LOG" ]
}

@test "zip con carpeta única se aplana, queda un commit y estado LISTO" {
  printf 'repo-a\t%s\n' "$BATS_TEST_TMPDIR/unica.zip" > "$M"
  run "$RAIZ/preparar.sh" --manifiesto "$M" --raiz "$D" --estado "$E" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ -f "$D/repo-a/README.md" ] && [ -f "$D/repo-a/sub/a.txt" ] && [ -f "$D/repo-a/.gitignore" ]
  [ "$(git -C "$D/repo-a" rev-list --count HEAD)" -eq 1 ]
  [ "$(git -C "$D/repo-a" branch --show-current)" = main ]
  [ -z "$(git -C "$D/repo-a" status --porcelain)" ]
  grep -qP "^repo-a\tLISTO\t$D/repo-a\$" "$E"
  grep -q 'gitleaks detect --no-git' "$STUB_LOG"
  [ -z "$(find "$D" -maxdepth 1 -name '.zip-*')" ]
}

@test "zip con varias entradas en la raíz se copia tal cual" {
  printf 'repo-b\t%s\n' "$BATS_TEST_TMPDIR/suelto.zip" > "$M"
  run "$RAIZ/preparar.sh" --manifiesto "$M" --raiz "$D" --estado "$E" --ejecutar
  [ "$status" -eq 0 ]
  [ -f "$D/repo-b/package.json" ] && [ -f "$D/repo-b/app/x.ts" ]
}

@test "el commit no lleva atribución a la IA" {
  printf 'repo-a\t%s\n' "$BATS_TEST_TMPDIR/unica.zip" > "$M"
  "$RAIZ/preparar.sh" --manifiesto "$M" --raiz "$D" --estado "$E" --ejecutar
  run git -C "$D/repo-a" log -1 --format=%B
  [[ "$output" == *"unica.zip"* ]]
  run ! grep -qiE 'co-authored|claude|anthropic' <<<"$output"
}

@test "destino existente no se toca: OMITIDO_EXISTE" {
  mkdir -p "$D/repo-a"; echo mio > "$D/repo-a/mio.txt"
  printf 'repo-a\t%s\n' "$BATS_TEST_TMPDIR/unica.zip" > "$M"
  run "$RAIZ/preparar.sh" --manifiesto "$M" --raiz "$D" --estado "$E" --ejecutar
  [ "$status" -eq 0 ]
  grep -qP '^repo-a\tOMITIDO_EXISTE\t' "$E"
  [ ! -e "$D/repo-a/README.md" ] && [ ! -d "$D/repo-a/.git" ]
}

@test "gitleaks con hallazgos (rc 1) marca SECRETOS" {
  printf 'repo-a\t%s\n' "$BATS_TEST_TMPDIR/unica.zip" > "$M"
  STUB_GITLEAKS_RC=1 run "$RAIZ/preparar.sh" --manifiesto "$M" --raiz "$D" --estado "$E" --ejecutar
  [ "$status" -eq 0 ]
  grep -qP '^repo-a\tSECRETOS\t' "$E"
}

@test "gitleaks roto (rc 2) marca ERROR, no LISTO" {
  printf 'repo-a\t%s\n' "$BATS_TEST_TMPDIR/unica.zip" > "$M"
  STUB_GITLEAKS_RC=2 run "$RAIZ/preparar.sh" --manifiesto "$M" --raiz "$D" --estado "$E" --ejecutar
  grep -qP '^repo-a\tERROR\tgitleaks rc=2' "$E"
}

@test "zip con ruta '..' se rechaza sin extraer (zip-slip)" {
  python3 -I -c 'import zipfile,sys; z=zipfile.ZipFile(sys.argv[1],"w"); z.writestr("../fuera.txt","x"); z.close()' "$BATS_TEST_TMPDIR/malo.zip"
  printf 'repo-m\t%s\n' "$BATS_TEST_TMPDIR/malo.zip" > "$M"
  run "$RAIZ/preparar.sh" --manifiesto "$M" --raiz "$D" --estado "$E" --ejecutar
  grep -qP '^repo-m\tRECHAZADO_RUTA\t' "$E"
  [ ! -e "$D/repo-m" ] && [ ! -e "$BATS_TEST_TMPDIR/fuera.txt" ]
}

@test "archivo sobre MAX_BYTES marca GRANDE y no deja destino" {
  printf 'repo-a\t%s\n' "$BATS_TEST_TMPDIR/unica.zip" > "$M"
  MAX_BYTES=3 run "$RAIZ/preparar.sh" --manifiesto "$M" --raiz "$D" --estado "$E" --ejecutar
  grep -qP '^repo-a\tGRANDE\t' "$E"
  [ ! -e "$D/repo-a" ]
}

@test "nombre de repo inválido marca ERROR" {
  printf '../x\t%s\n' "$BATS_TEST_TMPDIR/unica.zip" > "$M"
  run "$RAIZ/preparar.sh" --manifiesto "$M" --raiz "$D" --estado "$E" --ejecutar
  grep -qP '^\.\./x\tERROR\tnombre inválido' "$E"
}

@test "zip vacío marca ERROR" {
  : > "$BATS_TEST_TMPDIR/vacio.zip"
  printf 'repo-v\t%s\n' "$BATS_TEST_TMPDIR/vacio.zip" > "$M"
  run "$RAIZ/preparar.sh" --manifiesto "$M" --raiz "$D" --estado "$E" --ejecutar
  grep -qP '^repo-v\tERROR\tzip vacío' "$E"
}
```

Verificación roja: `bats zips-a-github/tests/preparar.bats` debe fallar porque falta `preparar.sh`.

**Implementación** (`preparar.sh`, `chmod +x`):

```bash
#!/usr/bin/env bash
# preparar.sh: extrae cada zip del manifiesto a <raiz>/<repo>, hace git init + un commit y corre gitleaks.
# Existe para publicar en GitHub los zips de Hefesto acumulados en ~/Dev (César, 2026-10-17).
# Uso: preparar.sh --manifiesto <tsv> --raiz <dir> --estado <tsv> [--dry-run|--ejecutar]   (--dry-run es el defecto)
# Manifiesto: repo<TAB>zip[;zip…]. Estado: repo<TAB>ESTADO<TAB>detalle.
# Salida: 0 recorrió el manifiesto (ver estado por repo) · 1 fallo · 2 uso incorrecto
set -euo pipefail
export LC_ALL=C
GITLEAKS="${GITLEAKS_BIN:-gitleaks}"
MAX_BYTES="${MAX_BYTES:-95000000}"   # GitHub rechaza archivos de más de 100 MB

error() { printf 'error: %s\n' "$*" >&2; }
uso()   { echo "uso: $(basename "$0") --manifiesto <tsv> --raiz <dir> --estado <tsv> [--dry-run|--ejecutar]" >&2; }

MODO=dry MANIFIESTO="" DESTINOS="" ESTADO=""
while [[ $# -gt 0 ]]; do
  case "$1" in
    --dry-run) MODO=dry; shift ;;
    --ejecutar) MODO=ejecutar; shift ;;
    --manifiesto|--raiz|--estado)
      [[ $# -ge 2 ]] || { error "falta el valor de $1"; exit 2; }
      case "$1" in --manifiesto) MANIFIESTO="$2" ;; --raiz) DESTINOS="$2" ;; --estado) ESTADO="$2" ;; esac
      shift 2 ;;
    -h|--help) uso; exit 0 ;;
    *) error "opción desconocida: $1"; uso; exit 2 ;;
  esac
done
[[ -n "$MANIFIESTO" && -n "$DESTINOS" && -n "$ESTADO" ]] || { uso; exit 2; }
[[ -f "$MANIFIESTO" ]] || { error "no existe el manifiesto: $MANIFIESTO"; exit 1; }
[[ -d "$DESTINOS" ]] || { error "no existe la raíz: $DESTINOS"; exit 1; }

registrar() { printf '%s\t%s\t%s\n' "$1" "$2" "$3" >> "$ESTADO"; }

preparar_uno() {
  local repo="$1" zip="$2" destino="$3" tmp origen grande rc
  local -a hijos
  tmp="$(mktemp -d "$DESTINOS/.zip-$repo.XXXXXX")"   # mismo sistema de archivos que el destino: mv atómico
  if ! unzip -q "$zip" -d "$tmp/x" </dev/null; then rm -rf "$tmp"; registrar "$repo" ERROR "unzip falló"; return 0; fi
  rm -rf "$tmp/x/__MACOSX"
  origen="$tmp/x"
  mapfile -t hijos < <(find "$tmp/x" -mindepth 1 -maxdepth 1)
  if [[ ${#hijos[@]} -eq 1 && -d "${hijos[0]}" ]]; then origen="${hijos[0]}"; fi
  grande="$(find "$origen" -type f -size +"${MAX_BYTES}"c -print -quit)"
  if [[ -n "$grande" ]]; then rm -rf "$tmp"; registrar "$repo" GRANDE "${grande#"$origen"/}"; return 0; fi
  if [[ -n "$(find "$origen" -name .git -print -quit)" ]]; then rm -rf "$tmp"; registrar "$repo" ERROR "el zip trae .git"; return 0; fi
  mv "$origen" "$destino"
  rm -rf "$tmp"
  git -C "$destino" init -q -b main
  git -C "$destino" add -A
  git -C "$destino" commit -q -m "Importa el código desde $(basename "$zip")"
  if "$GITLEAKS" detect --no-git --source "$destino" --no-banner --redact --exit-code 1 \
       --report-path "$destino/.git/gitleaks.json" >/dev/null 2>&1; then
    registrar "$repo" LISTO "$destino"
  else
    rc=$?
    if [[ $rc -eq 1 ]]; then registrar "$repo" SECRETOS "$destino/.git/gitleaks.json"
    else registrar "$repo" ERROR "gitleaks rc=$rc"; fi
  fi
}

: > "$ESTADO"
while IFS=$'\t' read -r repo zips || [[ -n "$repo" ]]; do
  [[ -n "$repo" ]] || continue
  if [[ ! "$repo" =~ ^[a-z0-9][a-z0-9._-]{1,99}$ ]]; then registrar "$repo" ERROR "nombre inválido"; continue; fi
  zip="${zips%%;*}"
  destino="$DESTINOS/$repo"
  if [[ ! -s "$zip" ]]; then registrar "$repo" ERROR "zip vacío o inexistente: $zip"; continue; fi
  if [[ -e "$destino" ]]; then registrar "$repo" OMITIDO_EXISTE "$destino"; continue; fi
  if unzip -Z1 "$zip" </dev/null | grep -qE '^/|(^|/)\.\.(/|$)'; then registrar "$repo" RECHAZADO_RUTA "entrada absoluta o con .."; continue; fi
  if [[ "$MODO" == dry ]]; then registrar "$repo" PENDIENTE "$zip"; continue; fi
  preparar_uno "$repo" "$zip" "$destino"
done < "$MANIFIESTO"
```

Verificación: `bats zips-a-github/tests/preparar.bats` → 12 tests `ok`, 0 fallos;
`shellcheck -x zips-a-github/preparar.sh zips-a-github/tests/ayudante.bash` → sin salida.

Aceptación: los 12 tests en verde, shellcheck limpio y commit local
`git commit --only -- zips-a-github` (mensaje en español, sin atribución a la IA).

## Tarea 2 — `publicar.sh` (crear el repo público, push y verificación del remoto)

Archivos: `zips-a-github/publicar.sh` y `zips-a-github/tests/publicar.bats`.

**Test primero** (`tests/publicar.bats`):

```bash
#!/usr/bin/env bats
# publicar.sh: solo las filas LISTO se crean en GitHub como públicas y quedan PUBLICADO si el remoto == HEAD local.
bats_require_minimum_version 1.5.0
load ayudante

setup() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"; : > "$STUB_LOG"
  export REMOTOS="$BATS_TEST_TMPDIR/remotos"; mkdir -p "$REMOTOS"
  preparar_git
  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
  cat > "$B/gh" <<'EOF'
#!/usr/bin/env bash
echo "gh $*" >> "$STUB_LOG"
if [[ "$1 $2" == "repo view" ]]; then exit "${STUB_GH_VIEW_RC:-1}"; fi
if [[ "$1 $2" == "repo create" ]]; then
  nombre="${3#*/}"; src=""
  shift 3
  while [[ $# -gt 0 ]]; do [[ "$1" == --source ]] && src="$2"; shift; done
  git init -q --bare "$REMOTOS/$nombre.git"
  git -C "$src" remote add origin "$REMOTOS/$nombre.git"
  [[ -n "${STUB_GH_SIN_PUSH:-}" ]] || git -C "$src" push -q origin main
  exit "${STUB_GH_CREATE_RC:-0}"
fi
exit 0
EOF
  chmod +x "$B/gh"; export PATH="$B:$PATH"
  export PAUSA=0
  D="$BATS_TEST_TMPDIR/dev"; mkdir -p "$D/repo-a"
  git -C "$D/repo-a" init -q -b main; echo a > "$D/repo-a/a"; git -C "$D/repo-a" add -A; git -C "$D/repo-a" commit -qm a
  E="$BATS_TEST_TMPDIR/estado.tsv"; S="$BATS_TEST_TMPDIR/publicado.tsv"
  printf 'repo-a\tLISTO\t%s\nrepo-s\tSECRETOS\t/x\nrepo-o\tOMITIDO_EXISTE\t/y\n' "$D/repo-a" > "$E"
}

@test "sin argumentos sale con 2" {
  run "$RAIZ/publicar.sh"
  [ "$status" -eq 2 ]
}

@test "dueño inválido sale con 1" {
  run "$RAIZ/publicar.sh" --estado "$E" --dueno 'mal/dueño' --salida "$S"
  [ "$status" -eq 1 ]
}

@test "dry-run no crea repos y marca PENDIENTE" {
  run "$RAIZ/publicar.sh" --estado "$E" --dueno yo --salida "$S"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -qP '^repo-a\tPENDIENTE\t' "$S"
  run ! grep -q 'repo create' "$STUB_LOG"
}

@test "--ejecutar crea público, empuja y marca PUBLICADO" {
  run "$RAIZ/publicar.sh" --estado "$E" --dueno yo --salida "$S" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -q '^gh repo create yo/repo-a --public --source '"$D/repo-a"' --remote origin --push$' "$STUB_LOG"
  grep -qP '^repo-a\tPUBLICADO\t' "$S"
}

@test "solo procesa filas LISTO" {
  "$RAIZ/publicar.sh" --estado "$E" --dueno yo --salida "$S" --ejecutar
  run ! grep -qE 'repo-(s|o)' "$STUB_LOG"
  run ! grep -qE '^repo-(s|o)' "$S"
}

@test "si ya existe en GitHub no lo crea: OMITIDO_GH" {
  STUB_GH_VIEW_RC=0 run "$RAIZ/publicar.sh" --estado "$E" --dueno yo --salida "$S" --ejecutar
  grep -qP '^repo-a\tOMITIDO_GH\t' "$S"
  run ! grep -q 'repo create' "$STUB_LOG"
}

@test "remoto sin el HEAD local marca ERROR, no PUBLICADO" {
  STUB_GH_SIN_PUSH=1 run "$RAIZ/publicar.sh" --estado "$E" --dueno yo --salida "$S" --ejecutar
  grep -qP '^repo-a\tERROR\tremoto no coincide' "$S"
}

@test "gh repo create fallido marca ERROR" {
  STUB_GH_CREATE_RC=1 STUB_GH_SIN_PUSH=1 run "$RAIZ/publicar.sh" --estado "$E" --dueno yo --salida "$S" --ejecutar
  grep -qP '^repo-a\tERROR\tgh repo create' "$S"
}
```

**Implementación** (`publicar.sh`, `chmod +x`):

```bash
#!/usr/bin/env bash
# publicar.sh: crea en GitHub, como públicos, los repos que preparar.sh dejó LISTO, empuja main y verifica el remoto.
# Uso: publicar.sh --estado <tsv> --dueno <cuenta> --salida <tsv> [--dry-run|--ejecutar]   (--dry-run es el defecto)
# Salida: 0 recorrió el estado (ver salida por repo) · 1 fallo o dato inválido · 2 uso incorrecto
set -euo pipefail
export LC_ALL=C
GH="${GH_BIN:-gh}"
PAUSA="${PAUSA:-2}"   # segundos entre creaciones: evita el límite secundario de la API de GitHub

error() { printf 'error: %s\n' "$*" >&2; }
uso()   { echo "uso: $(basename "$0") --estado <tsv> --dueno <cuenta> --salida <tsv> [--dry-run|--ejecutar]" >&2; }

MODO=dry ESTADO="" DUENO="" SALIDA=""
while [[ $# -gt 0 ]]; do
  case "$1" in
    --dry-run) MODO=dry; shift ;;
    --ejecutar) MODO=ejecutar; shift ;;
    --estado|--dueno|--salida)
      [[ $# -ge 2 ]] || { error "falta el valor de $1"; exit 2; }
      case "$1" in --estado) ESTADO="$2" ;; --dueno) DUENO="$2" ;; --salida) SALIDA="$2" ;; esac
      shift 2 ;;
    -h|--help) uso; exit 0 ;;
    *) error "opción desconocida: $1"; uso; exit 2 ;;
  esac
done
[[ -n "$ESTADO" && -n "$DUENO" && -n "$SALIDA" ]] || { uso; exit 2; }
[[ "$DUENO" =~ ^[A-Za-z0-9-]{1,39}$ ]] || { error "dueño inválido"; exit 1; }
[[ -f "$ESTADO" ]] || { error "no existe el estado: $ESTADO"; exit 1; }

tmp="$(mktemp -d "${TMPDIR:-/tmp}/publicar.XXXXXX")"
trap 'rm -rf "$tmp"' EXIT

registrar() { printf '%s\t%s\t%s\n' "$1" "$2" "$3" >> "$SALIDA"; }

remoto_coincide() {
  local destino="$1" local_ remoto
  local_="$(git -C "$destino" rev-parse HEAD)"
  remoto="$(git -C "$destino" ls-remote origin refs/heads/main 2>/dev/null | cut -f1)"
  [[ -n "$remoto" && "$remoto" == "$local_" ]]
}

: > "$SALIDA"
while IFS=$'\t' read -r repo estado destino || [[ -n "$repo" ]]; do
  [[ "$estado" == LISTO ]] || continue
  if "$GH" repo view "$DUENO/$repo" >/dev/null 2>&1; then registrar "$repo" OMITIDO_GH "ya existe en GitHub"; continue; fi
  if [[ "$MODO" == dry ]]; then registrar "$repo" PENDIENTE "$destino"; continue; fi
  if ! "$GH" repo create "$DUENO/$repo" --public --source "$destino" --remote origin --push >/dev/null 2>"$tmp/err" </dev/null; then
    registrar "$repo" ERROR "gh repo create: $(head -c 200 "$tmp/err" | tr '\t\n' '  ')"; continue
  fi
  if remoto_coincide "$destino"; then registrar "$repo" PUBLICADO "$destino"
  else registrar "$repo" ERROR "remoto no coincide con HEAD local"; fi
  sleep "$PAUSA"
done < "$ESTADO"
```

Verificación: `bats zips-a-github/tests/publicar.bats` → 8 `ok`; `shellcheck -x zips-a-github/publicar.sh` sin salida.
Aceptación: los tests en verde, shellcheck limpio y commit local `--only -- zips-a-github`.

## Tarea 3 — `limpiar.sh` (mandar a la papelera solo los zips de repos verificados)

Archivos: `zips-a-github/limpiar.sh` y `zips-a-github/tests/limpiar.bats`.

**Test primero** (`tests/limpiar.bats`):

```bash
#!/usr/bin/env bats
# limpiar.sh: un zip va a la papelera solo si su repo quedó PUBLICADO y el remoto sigue igual al HEAD local.
bats_require_minimum_version 1.5.0
load ayudante

setup() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"; : > "$STUB_LOG"
  preparar_git
  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
  cat > "$B/gio" <<'EOF'
#!/usr/bin/env bash
echo "gio $*" >> "$STUB_LOG"
EOF
  chmod +x "$B/gio"; export PATH="$B:$PATH"
  D="$BATS_TEST_TMPDIR/dev"; mkdir -p "$D/repo-a"
  git init -q --bare "$BATS_TEST_TMPDIR/remoto.git"
  git -C "$D/repo-a" init -q -b main; echo a > "$D/repo-a/a"; git -C "$D/repo-a" add -A; git -C "$D/repo-a" commit -qm a
  git -C "$D/repo-a" remote add origin "$BATS_TEST_TMPDIR/remoto.git"; git -C "$D/repo-a" push -q origin main
  Z1="$BATS_TEST_TMPDIR/a.zip"; Z2="$BATS_TEST_TMPDIR/a (1).zip"; Z3="$BATS_TEST_TMPDIR/e.zip"
  : > "$Z1"; : > "$Z2"; : > "$Z3"
  M="$BATS_TEST_TMPDIR/manifiesto.tsv"; P="$BATS_TEST_TMPDIR/publicado.tsv"
  printf 'repo-a\t%s;%s\nrepo-e\t%s\n' "$Z1" "$Z2" "$Z3" > "$M"
  printf 'repo-a\tPUBLICADO\t%s\nrepo-e\tERROR\tx\n' "$D/repo-a" > "$P"
}

@test "sin argumentos sale con 2" {
  run "$RAIZ/limpiar.sh"
  [ "$status" -eq 2 ]
}

@test "dry-run no llama a gio pero lista los zips" {
  run "$RAIZ/limpiar.sh" --publicado "$P" --manifiesto "$M"
  [ "$status" -eq 0 ]
  [[ "$output" == *"a (1).zip"* ]]
  [ ! -s "$STUB_LOG" ]
}

@test "--ejecutar manda a la papelera todos los zips del repo PUBLICADO (incluye nombres con espacio)" {
  run "$RAIZ/limpiar.sh" --publicado "$P" --manifiesto "$M" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -qxF "gio trash -- $Z1" "$STUB_LOG"
  grep -qxF "gio trash -- $Z2" "$STUB_LOG"
}

@test "un repo que no está PUBLICADO no toca sus zips" {
  "$RAIZ/limpiar.sh" --publicado "$P" --manifiesto "$M" --ejecutar
  run ! grep -qF "$Z3" "$STUB_LOG"
}

@test "si el remoto ya no coincide con HEAD no manda nada a la papelera" {
  echo b > "$D/repo-a/b"; git -C "$D/repo-a" add -A; git -C "$D/repo-a" commit -qm b
  run "$RAIZ/limpiar.sh" --publicado "$P" --manifiesto "$M" --ejecutar
  [ ! -s "$STUB_LOG" ]
  [[ "$output" == *"remoto no coincide"* ]]
}
```

**Implementación** (`limpiar.sh`, `chmod +x`):

```bash
#!/usr/bin/env bash
# limpiar.sh: manda a la papelera (gio trash, recuperable) los zips de los repos PUBLICADO cuyo remoto sigue == HEAD.
# Uso: limpiar.sh --publicado <tsv> --manifiesto <tsv> [--dry-run|--ejecutar]   (--dry-run es el defecto)
# Salida: 0 recorrió la lista · 1 fallo · 2 uso incorrecto
set -euo pipefail
export LC_ALL=C
GIO="${GIO_BIN:-gio}"

error() { printf 'error: %s\n' "$*" >&2; }
uso()   { echo "uso: $(basename "$0") --publicado <tsv> --manifiesto <tsv> [--dry-run|--ejecutar]" >&2; }

MODO=dry PUBLICADO="" MANIFIESTO=""
while [[ $# -gt 0 ]]; do
  case "$1" in
    --dry-run) MODO=dry; shift ;;
    --ejecutar) MODO=ejecutar; shift ;;
    --publicado|--manifiesto)
      [[ $# -ge 2 ]] || { error "falta el valor de $1"; exit 2; }
      case "$1" in --publicado) PUBLICADO="$2" ;; --manifiesto) MANIFIESTO="$2" ;; esac
      shift 2 ;;
    -h|--help) uso; exit 0 ;;
    *) error "opción desconocida: $1"; uso; exit 2 ;;
  esac
done
[[ -n "$PUBLICADO" && -n "$MANIFIESTO" ]] || { uso; exit 2; }
[[ -f "$PUBLICADO" && -f "$MANIFIESTO" ]] || { error "falta el archivo de publicado o el manifiesto"; exit 1; }

while IFS=$'\t' read -r repo estado destino || [[ -n "$repo" ]]; do
  [[ "$estado" == PUBLICADO ]] || continue
  local_="$(git -C "$destino" rev-parse HEAD)"
  remoto="$(git -C "$destino" ls-remote origin refs/heads/main 2>/dev/null | cut -f1)"
  if [[ -z "$remoto" || "$remoto" != "$local_" ]]; then printf '%s\tremoto no coincide: no se toca\n' "$repo"; continue; fi
  zips="$(awk -F'\t' -v r="$repo" '$1==r{print $2; exit}' "$MANIFIESTO")"
  IFS=';' read -r -a lista <<<"$zips"
  for zip in "${lista[@]}"; do
    [[ -f "$zip" ]] || { printf '%s\tya no existe: %s\n' "$repo" "$zip"; continue; }
    if [[ "$MODO" == dry ]]; then printf '%s\ta la papelera: %s\n' "$repo" "$zip"
    else "$GIO" trash -- "$zip"; printf '%s\ten la papelera: %s\n' "$repo" "$zip"; fi
  done
done < "$PUBLICADO"
```

Verificación: `bats zips-a-github/tests/` → 25 `ok` en total; `shellcheck -x zips-a-github/*.sh zips-a-github/tests/ayudante.bash`
sin salida. Aceptación: todo en verde y commit local `--only -- zips-a-github`.

## Tarea 4 — Ejecutar la preparación real (solo local, sin red)

Comandos, en este orden, desde `/home/cesar/Dev/scripts`, cada uno con `2>&1 | tee -a .superpowers/minimax/zips-a-github/verificacion.txt`:

1. `zips-a-github/preparar.sh --manifiesto .superpowers/minimax/zips-a-github/manifiesto.tsv --raiz /home/cesar/Dev --estado .superpowers/minimax/zips-a-github/estado-seco.tsv`
   y después `cut -f2 .superpowers/minimax/zips-a-github/estado-seco.tsv | sort | uniq -c`. Se espera `66 PENDIENTE`.
   Si hay otra cosa, **parar** y escribir `bloqueo.md` con las filas.
2. `zips-a-github/preparar.sh --manifiesto .superpowers/minimax/zips-a-github/manifiesto.tsv --raiz /home/cesar/Dev --estado .superpowers/minimax/zips-a-github/estado.tsv --ejecutar`
3. `cut -f2 .superpowers/minimax/zips-a-github/estado.tsv | sort | uniq -c` y `grep -vP '\tLISTO\t' .superpowers/minimax/zips-a-github/estado.tsv || true`.
4. Para cada repo `SECRETOS`, mostrar **solo** `RuleID` y `File` del reporte, nunca el valor:
   `jq -r '.[] | "\(.RuleID)\t\(.File)"' <reporte>`.

Aceptación: `estado.tsv` tiene 66 filas y cada repo LISTO es un repo git limpio con 1 commit
(`for d in $(awk -F'\t' '$2=="LISTO"{print $3}' .superpowers/minimax/zips-a-github/estado.tsv); do git -C "$d" status --porcelain | head -1; done`
no imprime nada). No se corrige ni se borra nada de lo marcado SECRETOS/ERROR/GRANDE: solo se reporta.

## Fuera de alcance

- **No** ejecutar `publicar.sh --ejecutar` ni `limpiar.sh --ejecutar`, no correr `gh`, no hacer `git push` y no tocar la red.
  El orquestador lo hace después de revisar.
- No borrar ni mover ningún zip. No tocar `~/Dev/hefesto-pos`, `~/Dev/laravel-arcop-panel` ni ningún directorio ya existente.
- No editar `manifiesto.tsv` ni el plan. No "arreglar" secretos hallados.
- No agregar `.gitignore`, licencias ni README a los repos extraídos.
- En `/home/cesar/Dev/scripts` hay muchos archivos sin seguimiento ajenos a esta tarea: commitear solo con `git commit --only -- zips-a-github` y nunca `git add -A` en ese repo.

PLAN_LISTO
