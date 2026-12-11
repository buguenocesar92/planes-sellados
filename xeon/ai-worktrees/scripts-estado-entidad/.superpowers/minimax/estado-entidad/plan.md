# Plan: estado-entidad — qué le falta a cada repo de una entidad (git, GitHub, CI, producción)

Repo `buguenocesar92/scripts`, worktree `~/ai-worktrees/scripts-estado-entidad`, rama `feat/estado-entidad` desde
`origin/main` (842bda8; el repo no tiene `develop`). Slug `estado-entidad`. Español en comentarios y mensajes; código
en inglés donde aplique (los nombres de funciones siguen la convención del repo: prefijo + español, como `cmg_*`).

Objetivo (César): `estado-entidad <muni|hefesto>` responde POR REPO qué falta, sin preguntar a los chats: checkout y
worktrees (rama, sucios, ramas locales con commits que no están en origin), PR abiertos con CI estricto sobre el head,
develop→main pendiente de release, último workflow de despliegue/imagen de main y, si está declarado, el código HTTP de
un healthcheck público. Salida tabla, `--json` y `--telegram` (resumen con avisar-telegram).

## Diagnóstico

- No hay colisión de nombre: `type -a estado-entidad` y `type -a estado` no encuentran nada en el PATH; ya existen
  `~/Dev/scripts/sesion estado` (`sesion:1-119`) y `~/Dev/scripts/ci-xeon/estado.sh` (solo en el checkout vivo, no en
  `origin/main`; habla del CI del Xeon, no de repos). Nombre final: `estado-entidad/estado-entidad`.
- Herramienta hermana más cercana: `ci-xeon/cve-merge-gate` (bash + jq + bats, gh simulado por PATH):
  - `ci-xeon/cve-merge-gate:16-20`: `set -uo pipefail` sin `-e`, `LC_ALL=C`, `umask 077`, `AQUI=…`.
  - `ci-xeon/cve-merge-gate:242-253` (`cmg_api`): error de gh, salida vacía o forma rara = no verificable (rc 2),
    nunca verde. Mismo criterio aquí, más caché y distinción 404 (rc 4).
  - `ci-xeon/cve-merge-gate:256-274` (`cmg_estado_ci`): agrupa check-runs por nombre y toma el más nuevo; success/skipped
    verde; cancelled/neutral indeterminado. Aquí cancelled/neutral/vacío = `NO_VERIFICADO`.
  - `ci-xeon/cve-merge-gate:709`: token por cuenta con `gh auth token --user` y `DBUS_SESSION_BUS_ADDRESS` neutralizado;
    nunca `gh auth switch`.
  - `ci-xeon/cve-merge-gate:804`: guarda `if [[ "${BASH_SOURCE[0]}" != "$0" ]]; then return 0; fi` para que los
    tests llamen funciones con `source`.
  - `ci-xeon/tests/stubs-cmg/gh:1-37` y `ci-xeon/tests/cmg-ayudante.bash:14-57`: patrón del gh falso por
    `rutas.tsv`, `STUB_GH_403`, `STUB_GH_VACIO`, `STUB_LOG`. Se copia el patrón (no el archivo: el nuestro además
    registra el `GH_TOKEN` recibido para probar el aislamiento por entidad).
- Repos que se ejecutan sin ser nuestros: `publicar-ramas/commitear.sh:4` y `tests/herramientas-git-propias.bats:7-19`
  fijan la línea `export GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=core.fsmonitor GIT_CONFIG_VALUE_0=false GIT_NO_LAZY_FETCH=1`
  antes del primer `git` (RCE por `core.fsmonitor`, memoria «detectores-rce-fsmonitor-corregido»). `estado-entidad`
  corre `git status` en ~140 checkouts: la misma línea va arriba, más `GIT_OPTIONAL_LOCKS=0` (no tomar `index.lock`
  de checkouts que otras sesiones usan).
- Dueño de un origin: `publicar-ramas/lib.sh:23-30` (`dueno_de_url`) no acepta el alias SSH `git@github-graneros:`
  que usan ~25 checkouts de `~/Dev/muni` (p. ej. `~/Dev/muni/seguridad-graneros`), ni sufijo `.git` en https. Se
  escribe `ee_dueno_de_url` propio (rechaza userinfo/token en la URL, hosts ajenos y rutas con más segmentos).
- Inventario real (medido con el prototipo, sin red): `~/Dev/muni` da 33 repos de `muni-graneros` (uno con dos
  checkouts: `paginaweb-graneros` y `web-graneros` apuntan al mismo remoto); `~/Dev/personal` da 103 de
  `buguenocesar92` y contiene un checkout con origin `muni-graneros` que DEBE quedar fuera de hefesto. Los worktrees
  (`.git` archivo, p. ej. `~/Dev/muni/seguridad-graneros-mfa`) no son checkouts principales.
- Despliegue: los workflows de main se llaman `desplegar.yml` (p. ej. `~/Dev/muni/paginaweb-graneros/.github/workflows/desplegar.yml`,
  `dispositivos-graneros`, `inventario-graneros`, `ferias-api-graneros`) o `imagen.yml` (`seguridad-graneros`,
  `atencionvecino`, `control-acceso-graneros`). Ningún repo declara un healthcheck PÚBLICO: `dispositivos-graneros/.github/workflows/desplegar.yml:356-361`
  usa `URL_SALUD` interna (`http://127.0.0.1:8090/up`). Por eso la URL de salud solo sale de la configuración
  (`salud=https://…`), nunca del repo.
- Telegram: `avisar-telegram.sh:4` («SOLO estados, nombres y conteos») y `:11-13` (un argumento de texto, `curl` a la
  API del bot). Se invoca tal cual, ruta por `EE_AVISAR` (tests con fake).
- Límite de API: memorias «espera-ci-falso-verde-por-rate-limit» y «gh-pr-checks-cancelado-sale-0»: un 403 o un
  cancelado no puede dar verde. Se usa REST `commits/<head.sha>/check-runs` (el `head.sha` del propio `pulls`, que es el
  `headRefOid`), no `gh pr checks`.
- Línea base (antes de tocar nada, por `carga-segura`): ver «Línea base» al final de este diagnóstico.
- Prototipo del arquitecto (fuera del repo): `~/.cache/estado-entidad-plan/repo/estado-entidad/` con las 5 suites de
  este plan y una implementación de referencia: **31/31 verdes**, `shellcheck -S warning` limpio. El constructor puede
  leerlo como referencia, pero escribe el código tarea por tarea con su rojo previo.

## Patrones de diseño (Refactoring Guru)

**No.** Es un script de agregación lineal (recolectar → JSON → render); cada sección (local, PR, release, despliegue,
salud) es una función que devuelve un fragmento JSON y el informe se arma con `jq`. No hay tres variantes de una misma
abstracción que justifiquen Strategy o Template Method; un patrón aquí sería ceremonia en bash.

## Contratos comunes (valen para todas las tareas)

Archivo único `estado-entidad/estado-entidad` (ejecutable, `#!/usr/bin/env bash`). Cabecera exacta, en este orden,
antes de cualquier `git`:

```bash
export GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=core.fsmonitor GIT_CONFIG_VALUE_0=false GIT_NO_LAZY_FETCH=1
export GIT_OPTIONAL_LOCKS=0 LC_ALL=C
set -uo pipefail
umask 077
AQUI="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
```

Variables (con estos valores por defecto): `EE_DEV=$HOME/Dev`, `EE_CONFIG_DIR=${XDG_CONFIG_HOME:-$HOME/.config}/estado-entidad`,
`EE_CACHE_DIR=${XDG_CACHE_HOME:-$HOME/.cache}/estado-entidad`, `EE_TTL=300` (s), `EE_MAX_PRS=20`,
`EE_AVISAR=$AQUI/../avisar-telegram.sh`, `EE_ENTIDAD` y `EE_TOKEN` (globales que fija `ee_main`; los tests las pasan
por entorno para llamar funciones sueltas). Al final, la guarda `if [[ "${BASH_SOURCE[0]}" != "$0" ]]; then return 0; fi`
y `ee_main "$@"; exit $?`.

Entidades (tabla fija, nada más): `muni` → dueño y cuenta `muni-graneros`, base `$EE_DEV/muni`; `hefesto` → dueño y
cuenta `buguenocesar92`, base `$EE_DEV/personal`.

CLI: `estado-entidad <muni|hefesto> [--json] [--telegram] [--repo <nombre>] [--repos]`. Salida: **0** todo al día y
verificado · **1** hay pendientes · **2** uso o configuración inválida (incluye mezcla de entidades y `--repo` que no
está en la lista) · **3** algo quedó NO_VERIFICADO o el aviso de Telegram falló (3 gana sobre 1).

Configuración opcional `$EE_CONFIG_DIR/<entidad>.txt`; si existe, MANDA sobre los defaults (solo los repos listados).
Una línea por repo: `dueño/repo [ruta=/abs] [salud=https://host[:puerto]/ruta] [despliegue=archivo.yml]`; `#` y líneas
vacías se ignoran. Validaciones (todas → rc 2 con mensaje a stderr): `dueño/repo` con `^([A-Za-z0-9-]{1,39})/([A-Za-z0-9._-]+)$`
y dueño = dueño de la entidad («mezcla de entidades»); `ruta=` debe ser la raíz de un checkout cuyo origin es ese mismo
`dueño/repo`; `salud=` con `^https://[A-Za-z0-9.-]+(:[0-9]{1,5})?(/[A-Za-z0-9._~/-]*)?$` (sin userinfo, sin http);
`despliegue=` con `^[A-Za-z0-9._-]+\.ya?ml$`; cualquier otra clave → 2. Sin `ruta=`, las rutas salen de los checkouts
derivados con ese origin (o `-`).

Lista efectiva (`ee_repos`): líneas `dueño/repo<TAB>rutas<TAB>salud<TAB>despliegue`, rutas separadas por coma y en
orden `LC_ALL=C`, campos ausentes = `-`, ordenadas por `dueño/repo`.

## Línea base

- Suites nuevas (prototipo, fuera del repo): `bats ~/.cache/estado-entidad-plan/repo/estado-entidad/tests` → `1..31`,
  31 `ok`; `shellcheck -S warning -x` del script, stubs y ayudante → exit 0.
- Suites existentes que el carril no toca (`bats ci-xeon/tests publicar-ramas/tests tests/herramientas-git-propias.bats`
  sobre `origin/main` 842bda8): lanzadas por `~/bin/carga-segura plan-estado` a las 16:5x; a la hora del sellado seguían
  EN COLA (carga-segura con 5 trabajos > cupo 3), sin resultado. **El constructor la corre primero**, antes del rojo de la
  tarea 1, con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh estado-entidad 1 '~/bin/carga-segura plan-estado -- bash -c "bats ci-xeon/tests publicar-ramas/tests tests/herramientas-git-propias.bats"'`;
  si algo ya falla en la línea base, lo anota en el commit de la tarea 1 y NO lo corrige (fuera de alcance); la
  verificación final 3 exige el mismo resultado que esa línea base.

## Reglas para el constructor

- Trabaja SOLO en `~/ai-worktrees/scripts-estado-entidad`. No toques `~/Dev/scripts`, `.githooks/`, la skill del
  arquitecto, `avisar-telegram.sh` ni ninguna suite existente.
- Cada tarea: escribe primero el/los archivos de test EXACTOS de abajo, registra el rojo con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh estado-entidad <N> --rojo '<cmd>'`,
  implementa lo mínimo, registra el verde con el mismo comando sin `--rojo`, y commitea con
  `git commit --only -m "<mensaje en español>" -- <rutas de la tarea>` (sin atribución a IA). `chmod +x` al script y a
  los stubs antes del primer commit (git guarda el bit).
- Todo comando de test va por `~/bin/carga-segura plan-estado -- bash -c '<cmd>'` (ya está dentro de los comandos de
  verificación de abajo). No hagas push, PR ni llamadas reales a GitHub: los tests usan los stubs del PATH.
- Nunca leas `.env`, `~/.config/ci-xeon/telegram.env` ni tokens. No corras `estado-entidad` real contra GitHub.

## Tarea 1: esqueleto, entidades, dueño de un origin y lista de repos

Archivos: `estado-entidad/estado-entidad` (nuevo), `estado-entidad/tests/ayudante.bash`, `estado-entidad/tests/stubs/gh`,
`estado-entidad/tests/stubs/curl`, `estado-entidad/tests/test-config.bats` (todos nuevos, contenido exacto abajo; el
ayudante y los stubs se usan en todas las tareas).

Contratos (además de «Contratos comunes»):
- `ee_log <texto>` → `estado-entidad: <texto>` a stderr.
- `ee_entidad <entidad>` → `dueño<TAB>dir-base`; rc 2 si no es `muni|hefesto`.
- `ee_dueno_de_url <url>` → `dueño/repo` (sin `.git` final); rc 1 si no casa con
  `^(https://github\.com/|git@github(-[A-Za-z0-9]+)?(\.com)?:|ssh://git@github\.com/)([A-Za-z0-9-]{1,39})/([A-Za-z0-9._-]+)$`.
- `ee_origen <ruta>` → `dueño/repo` del `remote.origin.url` solo si `<ruta>` es la raíz (`rev-parse --show-toplevel`
  igual a `realpath -e`); rc 1 si no.
- `ee_derivados <entidad>` → `dueño/repo<TAB>ruta` por cada `"$base"/*` con `.git` DIRECTORIO (los worktrees tienen
  `.git` archivo y quedan fuera) cuyo dueño es el de la entidad; ordenado.
- `ee_repos <entidad>` → lista efectiva (formato en «Contratos comunes»); sin config agrupa los derivados por repo
  (rutas unidas por coma); con config aplica las validaciones; rc 2 ante cualquier línea inválida.
- `ee_uso` y `ee_main`: parseo de `muni|hefesto` (una sola vez), `--json`, `--telegram`, `--repos`,
  `--repo <nombre>` (nombre con `^[A-Za-z0-9._-]+$`, filtra por `dueño-de-la-entidad/<nombre>`; si no está → 2);
  cualquier otra cosa → `ee_uso` y 2. Con `--repos` imprime la lista efectiva y sale 0 SIN llamar a gh ni curl. En
  esta tarea el resto de `ee_main` puede terminar en 0 tras imprimir nada; lo completan las tareas 4 y 5.

Test (escribir primero):

```bash
# estado-entidad/tests/ayudante.bash
# ayudante.bash: entorno aislado, fakes y fixtures de las suites de estado-entidad.
# shellcheck shell=bash
RAIZ="$(cd "$(dirname "${BATS_TEST_FILENAME}")/../.." && pwd)"
EE="$RAIZ/estado-entidad/estado-entidad"
SHA_A=aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
SHA_B=bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
export RAIZ EE SHA_A SHA_B

# fn <función> [args…]: llama una función del script en un bash aparte (el script tiene guarda de source).
fn() { run --separate-stderr bash -c 'source "$EE"; "$@"' _ "$@"; }
# fnm: igual que fn, con el contexto de la entidad muni ya resuelto (lo que hace main antes de consultar).
fnm() { run --separate-stderr env EE_ENTIDAD=muni EE_TOKEN=tok-muni-graneros bash -c 'source "$EE"; "$@"' _ "$@"; }

ee_entorno() {
  T="$BATS_TEST_TMPDIR"
  export HOME="$T/home"; mkdir -p "$HOME"
  export EE_DEV="$T/dev" EE_CONFIG_DIR="$T/config" EE_CACHE_DIR="$T/cache"
  mkdir -p "$EE_DEV/muni" "$EE_DEV/personal" "$EE_CONFIG_DIR"
  export STUB_LOG="$T/llamadas.log"; : > "$STUB_LOG"
  export GH_FIXTURES="$T/fx"; mkdir -p "$GH_FIXTURES"; : > "$GH_FIXTURES/rutas.tsv"
  export PATH="$RAIZ/estado-entidad/tests/stubs:$PATH"
  export GIT_AUTHOR_NAME=prueba GIT_AUTHOR_EMAIL=prueba@example.invalid
  export GIT_COMMITTER_NAME=prueba GIT_COMMITTER_EMAIL=prueba@example.invalid
  export GIT_CONFIG_GLOBAL="$T/gitconfig"; : > "$GIT_CONFIG_GLOBAL"
  export TELEGRAM_LOG="$T/telegram.log"
  export EE_AVISAR="$T/avisar"
  cat > "$EE_AVISAR" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$1" >> "$TELEGRAM_LOG"
exit "${STUB_AVISAR_RC:-0}"
EOF
  chmod +x "$EE_AVISAR"
  unset EE_TOKEN EE_ENTIDAD EE_TTL EE_MAX_PRS STUB_GH_403 STUB_GH_VACIO STUB_GH_SIN_TOKEN \
    STUB_CURL_CODE STUB_CURL_RC STUB_AVISAR_RC XDG_CONFIG_HOME XDG_CACHE_HOME
}

# ruta <regex> <archivo>: el gh falso responde <archivo> a la primera regex que case con sus argumentos.
ruta() { printf '%s\t%s\n' "$1" "$2" >> "$GH_FIXTURES/rutas.tsv"; }
# fx <archivo> <json>
fx() { printf '%s\n' "$2" > "$GH_FIXTURES/$1"; }

# fx_checks <archivo> <conclusión|queued|in_progress>…: check-runs c1..cN del mismo instante.
fx_checks() {
  local f="$1" i=0 a; shift
  {
    for a in "$@"; do
      i=$((i + 1))
      case "$a" in
        queued|in_progress)
          jq -cn --arg n "c$i" --arg s "$a" '{name:$n,status:$s,conclusion:null,started_at:"2026-11-28T10:00:00Z"}' ;;
        *)
          jq -cn --arg n "c$i" --arg c "$a" '{name:$n,status:"completed",conclusion:$c,started_at:"2026-11-28T10:00:00Z"}' ;;
      esac
    done
  } | jq -s -c '{total_count:length,check_runs:.}' > "$GH_FIXTURES/$f"
}

# crear_checkout <dir-base> <nombre> <url-origin>: repo con main y develop publicados en un origin local;
# después el origin se reescribe a <url-origin> (las refs origin/* quedan, nadie hace fetch).
crear_checkout() {
  local base="$1" nombre="$2" url="$3" o c
  o="$BATS_TEST_TMPDIR/origen-$nombre.git"; c="$base/$nombre"
  git init -q --bare -b main "$o"
  git init -q -b main "$c"
  echo base > "$c/base.txt"
  git -C "$c" add base.txt
  git -C "$c" commit -qm base
  git -C "$c" branch develop
  git -C "$c" remote add origin "$o"
  git -C "$c" push -q origin main develop
  git -C "$c" remote set-url origin "$url"
}

# fx_repo_al_dia <dueño/repo>: sin PR, develop = main y último desplegar.yml de main en success.
fx_repo_al_dia() {
  local r="$1" f="${1//\//_}"
  fx "$f-pulls.json" '[]'
  fx "$f-cmp.json" '{"ahead_by":0,"behind_by":0,"status":"identical"}'
  fx "$f-runs.json" "{\"total_count\":1,\"workflow_runs\":[{\"status\":\"completed\",\"conclusion\":\"success\",\"head_sha\":\"$SHA_B\",\"created_at\":\"2026-11-27T20:00:00Z\"}]}"
  ruta "repos/$r/pulls" "$f-pulls.json"
  ruta "repos/$r/compare/main\.\.\.develop" "$f-cmp.json"
  ruta "repos/$r/actions/workflows/desplegar\.yml/runs" "$f-runs.json"
}
```

```bash
# estado-entidad/tests/stubs/gh
#!/usr/bin/env bash
# gh falso de estado-entidad: registra cada llamada con el token que recibió y sirve fixtures por regex.
#   rutas: $GH_FIXTURES/rutas.tsv con "regex<TAB>archivo"; gana la primera regex que case con "$*".
#   STUB_GH_403=<regex>     responde como un 403 de rate limit (cuerpo JSON en stdout, rc 1)
#   STUB_GH_VACIO=<regex>   sale 0 sin imprimir nada (falso verde conocido)
#   STUB_GH_SIN_TOKEN=1     `gh auth token --user X` falla (cuenta sin sesión)
printf 'gh %s token=%s\n' "$*" "${GH_TOKEN:-}" >> "$STUB_LOG"
args="$*"
case "${1:-}" in
  auth)
    if [[ "${2:-}" == token && "${3:-}" == --user && -n "${4:-}" ]]; then
      [[ -z "${STUB_GH_SIN_TOKEN:-}" ]] || { echo 'no oauth token found' >&2; exit 1; }
      printf 'tok-%s\n' "$4"; exit 0
    fi ;;
  api)
    if [[ -n "${STUB_GH_403:-}" ]] && grep -qE -- "$STUB_GH_403" <<<"$args"; then
      printf '{"message":"API rate limit exceeded"}\n'; echo 'gh: API rate limit exceeded (HTTP 403)' >&2; exit 1
    fi
    if [[ -n "${STUB_GH_VACIO:-}" ]] && grep -qE -- "$STUB_GH_VACIO" <<<"$args"; then exit 0; fi
    while IFS=$'\t' read -r patron archivo; do
      [[ -n "$patron" ]] || continue
      if grep -qE -- "$patron" <<<"$args"; then cat "$GH_FIXTURES/$archivo"; exit 0; fi
    done < "$GH_FIXTURES/rutas.tsv"
    printf '{"message":"Not Found"}\n'; echo 'gh: Not Found (HTTP 404)' >&2; exit 1 ;;
esac
echo "gh falso: llamada no prevista: $args" >&2
exit 97
```

```bash
# estado-entidad/tests/stubs/curl
#!/usr/bin/env bash
# curl falso de estado-entidad: registra los argumentos y responde un código HTTP fijo.
#   STUB_CURL_CODE=<nnn>  código que imprime -w '%{http_code}' (por defecto 200)
#   STUB_CURL_RC=<n>      simula un fallo de red: imprime 000 y sale con <n>
printf 'curl %s\n' "$*" >> "$STUB_LOG"
if [[ "${STUB_CURL_RC:-0}" != 0 ]]; then printf '000'; echo 'curl: (28) Operation timed out' >&2; exit "$STUB_CURL_RC"; fi
printf '%s' "${STUB_CURL_CODE:-200}"
```

```bash
# estado-entidad/tests/test-config.bats
#!/usr/bin/env bats
# estado-entidad: uso, dueño de un origin y lista de repos por entidad (configuración o checkouts).
bats_require_minimum_version 1.5.0
load ayudante

setup() { ee_entorno; }

@test "uso: sin entidad, entidad desconocida, dos entidades o bandera desconocida → 2" {
  run --separate-stderr "$EE"
  [ "$status" -eq 2 ]
  run --separate-stderr "$EE" codelco
  [ "$status" -eq 2 ]
  run --separate-stderr "$EE" muni hefesto
  [ "$status" -eq 2 ]
  run --separate-stderr "$EE" muni --nada
  [ "$status" -eq 2 ]
  run --separate-stderr "$EE" muni --repo
  [ "$status" -eq 2 ]
  [ ! -s "$STUB_LOG" ]
}

@test "ee_dueno_de_url: https, ssh y alias github-*; rechaza token en la URL, hosts ajenos y rutas raras" {
  for par in "https://github.com/muni-graneros/demo.git muni-graneros/demo" \
             "https://github.com/muni-graneros/demo muni-graneros/demo" \
             "git@github-graneros:muni-graneros/demo.git muni-graneros/demo" \
             "git@github.com:buguenocesar92/x-y.z buguenocesar92/x-y.z" \
             "ssh://git@github.com/buguenocesar92/r.git buguenocesar92/r"; do
    set -- $par
    fn ee_dueno_de_url "$1"
    [ "$status" -eq 0 ] && [ "$output" = "$2" ] || { echo "$par -> $status $output"; return 1; }
  done
  for u in "https://x:tok@github.com/muni-graneros/demo.git" "https://gitlab.com/muni-graneros/demo.git" \
           "" "https://github.com/muni-graneros/demo/extra" "git@evil.com:muni-graneros/demo.git"; do
    fn ee_dueno_de_url "$u"
    [ "$status" -ne 0 ] || { echo "aceptó: $u"; return 1; }
  done
}

@test "repos por defecto: checkouts de la entidad agrupados por repo, sin worktrees ni otros dueños" {
  crear_checkout "$EE_DEV/muni" demo git@github-graneros:muni-graneros/demo.git
  crear_checkout "$EE_DEV/muni" otro https://github.com/muni-graneros/otro.git
  crear_checkout "$EE_DEV/muni" ajeno https://github.com/buguenocesar92/ajeno.git
  crear_checkout "$EE_DEV/muni" demo-copia https://github.com/muni-graneros/demo
  git -C "$EE_DEV/muni/demo" worktree add -q -b feature/x "$EE_DEV/muni/demo-wt" main
  mkdir -p "$EE_DEV/muni/no-repo"
  fn ee_repos muni
  [ "$status" -eq 0 ]
  [ "${#lines[@]}" -eq 2 ] || { echo "$output"; return 1; }
  [ "${lines[0]}" = "muni-graneros/demo"$'\t'"$EE_DEV/muni/demo,$EE_DEV/muni/demo-copia"$'\t-\t-' ]
  [ "${lines[1]}" = "muni-graneros/otro"$'\t'"$EE_DEV/muni/otro"$'\t-\t-' ]
}

@test "repos por defecto de hefesto: ~/Dev/personal con dueño buguenocesar92; un checkout de muni ahí se ignora" {
  crear_checkout "$EE_DEV/personal" app https://github.com/buguenocesar92/app.git
  crear_checkout "$EE_DEV/personal" intruso https://github.com/muni-graneros/intruso.git
  fn ee_repos hefesto
  [ "$status" -eq 0 ]
  [ "$output" = "buguenocesar92/app"$'\t'"$EE_DEV/personal/app"$'\t-\t-' ]
}

@test "la configuración manda: comentarios, ruta derivada, salud y despliegue por repo" {
  crear_checkout "$EE_DEV/muni" demo https://github.com/muni-graneros/demo.git
  crear_checkout "$EE_DEV/muni" fuera-de-config https://github.com/muni-graneros/fuera-de-config.git
  printf '# comentario\n\nmuni-graneros/demo salud=https://demo.example.cl/up despliegue=imagen.yml\nmuni-graneros/solo-remoto\n' \
    > "$EE_CONFIG_DIR/muni.txt"
  fn ee_repos muni
  [ "$status" -eq 0 ]
  [ "${#lines[@]}" -eq 2 ] || { echo "$output"; return 1; }
  [ "${lines[0]}" = "muni-graneros/demo"$'\t'"$EE_DEV/muni/demo"$'\t'"https://demo.example.cl/up"$'\t'"imagen.yml" ]
  [ "${lines[1]}" = "muni-graneros/solo-remoto"$'\t-\t-\t-' ]
}

@test "configuración inválida o de otra entidad → 2 (nunca se mezclan entidades)" {
  crear_checkout "$EE_DEV/muni" demo https://github.com/muni-graneros/demo.git
  crear_checkout "$EE_DEV/personal" app https://github.com/buguenocesar92/app.git
  for mala in "buguenocesar92/app" \
              "muni-graneros/demo salud=http://demo.example.cl/up" \
              "muni-graneros/demo salud=https://u:p@demo.example.cl/up" \
              "muni-graneros/demo despliegue=../x.yml" \
              "muni-graneros/demo ruta=$EE_DEV/personal/nada" \
              "muni-graneros/demo ruta=$EE_DEV/personal/app" \
              "muni-graneros/demo clave=valor" \
              "muni-graneros/de;mo"; do
    printf '%s\n' "$mala" > "$EE_CONFIG_DIR/muni.txt"
    fn ee_repos muni
    [ "$status" -eq 2 ] || { echo "aceptó: $mala -> $status $output"; return 1; }
  done
  printf 'muni-graneros/demo ruta=%s\n' "$EE_DEV/muni/demo" > "$EE_CONFIG_DIR/muni.txt"
  fn ee_repos muni
  [ "$status" -eq 0 ]
  [ "$output" = "muni-graneros/demo"$'\t'"$EE_DEV/muni/demo"$'\t-\t-' ]
}

@test "--repos imprime la lista efectiva sin llamar a gh ni a curl" {
  crear_checkout "$EE_DEV/muni" demo https://github.com/muni-graneros/demo.git
  run --separate-stderr "$EE" muni --repos
  [ "$status" -eq 0 ]
  [ "$output" = "muni-graneros/demo"$'\t'"$EE_DEV/muni/demo"$'\t-\t-' ]
  [ ! -s "$STUB_LOG" ]
}
```

Verificación:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh estado-entidad 1 [--rojo] '~/bin/carga-segura plan-estado -- bash -c "bats estado-entidad/tests/test-config.bats"'`
Rojo esperado: falla (el script no existe). Verde esperado: `1..7` y 7 `ok`, exit 0.

Criterios: 7/7 verdes; `--repos` sin llamadas en `STUB_LOG`; un repo de otro dueño en la config sale 2; la línea de
neutralización de fsmonitor es la primera `export` del script.

Commit: `estado-entidad: entidades, dueño de origin y lista de repos por configuración o checkouts`.

## Tarea 2: estado git local del checkout y de sus worktrees

Archivos: `estado-entidad/estado-entidad`, `estado-entidad/tests/test-local.bats` (nuevo).

Contratos:
- `ee_sucios <ruta>` → número de líneas de `git -C <ruta> status --porcelain=v1 --untracked-files=normal`.
- `ee_rama <ruta>` → `symbolic-ref -q --short HEAD` o `(separado)`.
- `ee_local <ruta>` → una línea JSON. Si `<ruta>` no es la raíz de un repo: `{"ruta":R,"error":"no es un repo git"}`
  (rc 0). Si lo es: `{"ruta","rama","sucios","sin_publicar":[{"rama","adelante"}],"worktrees":[{"ruta","rama","sucios","existe"}]}`.
  `sin_publicar`: cada `refs/heads/*` con `git rev-list --count refs/heads/<b> --not --remotes=origin` > 0, en el orden
  de `for-each-ref`. `worktrees`: los de `git worktree list --porcelain` menos el primero (el principal), ordenados por
  ruta (`LC_ALL=C sort`); rama de la línea `branch refs/heads/…` (o `(separado)`); si el directorio no existe,
  `sucios:null, existe:false`. Sin `fetch` ni red: las refs `origin/*` son las del último fetch (ver «Fuera de alcance»).

Test (escribir primero):

```bash
# estado-entidad/tests/test-local.bats
#!/usr/bin/env bats
# estado-entidad: estado git local de un checkout y de sus worktrees, sin red y sin ejecutar código del repo.
bats_require_minimum_version 1.5.0
load ayudante

LINEA='export GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=core.fsmonitor GIT_CONFIG_VALUE_0=false GIT_NO_LAZY_FETCH=1'

setup() {
  ee_entorno
  crear_checkout "$EE_DEV/muni" demo https://github.com/muni-graneros/demo.git
  C="$EE_DEV/muni/demo"
}

@test "ee_local: rama, archivos sucios y ramas con commits que no están en origin" {
  git -C "$C" checkout -qb feature/local
  echo x > "$C/a.txt"; git -C "$C" add a.txt; git -C "$C" commit -qm a
  echo y > "$C/b.txt"; git -C "$C" add b.txt; git -C "$C" commit -qm b
  git -C "$C" branch publicada main
  echo sucio >> "$C/base.txt"; echo nuevo > "$C/sin-seguir.txt"
  fn ee_local "$C"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  jq -e --arg r "$C" '.ruta==$r and .rama=="feature/local" and .sucios==2
    and .sin_publicar==[{"rama":"feature/local","adelante":2}] and .worktrees==[]' <<<"$output"
}

@test "ee_local: worktrees enlazados ordenados por ruta, con rama y suciedad; uno borrado queda existe=false" {
  W1="$BATS_TEST_TMPDIR/aiw/demo-uno"; W2="$BATS_TEST_TMPDIR/aiw/demo-dos"
  git -C "$C" worktree add -q -b feature/uno "$W1" main
  git -C "$C" worktree add -q -b feature/dos "$W2" main
  echo z > "$W1/z.txt"
  echo w > "$W1/w.txt"; git -C "$W1" add w.txt; git -C "$W1" commit -qm w
  mv "$W2" "$BATS_TEST_TMPDIR/borrado"
  fn ee_local "$C"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  jq -e --arg w1 "$W1" --arg w2 "$W2" '.worktrees==[
      {"ruta":$w2,"rama":"feature/dos","sucios":null,"existe":false},
      {"ruta":$w1,"rama":"feature/uno","sucios":1,"existe":true}]
    and .sin_publicar==[{"rama":"feature/uno","adelante":1}] and .sucios==0 and .rama=="main"' <<<"$output"
}

@test "ee_local: HEAD separado y ruta que no es la raíz de un repo" {
  git -C "$C" checkout -q --detach main
  fn ee_local "$C"
  [ "$status" -eq 0 ]
  jq -e '.rama=="(separado)" and .sucios==0' <<<"$output"
  mkdir -p "$BATS_TEST_TMPDIR/no-repo" "$C/subdir"
  fn ee_local "$BATS_TEST_TMPDIR/no-repo"
  [ "$status" -eq 0 ]
  jq -e --arg r "$BATS_TEST_TMPDIR/no-repo" '.=={"ruta":$r,"error":"no es un repo git"}' <<<"$output"
  fn ee_local "$C/subdir"
  [ "$status" -eq 0 ]
  jq -e '.error=="no es un repo git"' <<<"$output"
}

@test "ee_local no ejecuta el core.fsmonitor del repo (con control positivo)" {
  MARCA="$BATS_TEST_TMPDIR/marca-fsmonitor"
  printf '#!/bin/sh\ntouch "%s"\nprintf "\\0"\n' "$MARCA" > "$BATS_TEST_TMPDIR/fsm.sh"
  chmod +x "$BATS_TEST_TMPDIR/fsm.sh"
  git -C "$C" config core.fsmonitor "$BATS_TEST_TMPDIR/fsm.sh"
  echo cambio > "$C/base.txt"
  rm -f "$MARCA"
  git -C "$C" status >/dev/null
  [ -e "$MARCA" ] || { echo "el control positivo no creó la marca: el test no probaría nada"; return 1; }
  rm -f "$MARCA"
  fn ee_local "$C"
  [ "$status" -eq 0 ]
  jq -e '.sucios==1' <<<"$output"
  [ ! -e "$MARCA" ]
}

@test "la neutralización de fsmonitor va antes de la primera invocación de git del script" {
  n_export="$(grep -nF -- "$LINEA" "$EE" | head -n1 | cut -d: -f1)"
  n_git="$(grep -nE '^[^#]*\bgit ' "$EE" | head -n1 | cut -d: -f1)"
  [ -n "$n_export" ] && [ -n "$n_git" ] && [ "$n_export" -lt "$n_git" ] || { echo "export=$n_export git=$n_git"; return 1; }
}
```

Verificación:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh estado-entidad 2 [--rojo] '~/bin/carga-segura plan-estado -- bash -c "bats estado-entidad/tests/test-local.bats"'`
Rojo esperado: fallan los tests de `ee_local` (función inexistente). Verde: `1..5`, 5 `ok`, exit 0.

Criterios: el control positivo de fsmonitor crea la marca y `ee_local` no; un worktree movido aparece con
`existe:false`; test-config sigue 7/7.

Commit: `estado-entidad: rama, sucios, ramas sin publicar y worktrees de cada checkout`.

## Tarea 3: GitHub acotado y con caché — PR y CI estricto, release, despliegue

Archivos: `estado-entidad/estado-entidad`, `estado-entidad/tests/test-github.bats` (nuevo).

Contratos:
- `ee_api <endpoint>` → fija `EE_JSON`; rc **0** ok, **4** 404 (`gh api` sale ≠0 y su stdout es JSON con
  `.message=="Not Found"`), **2** cualquier otro error, salida vacía, o sin `EE_TOKEN`/`EE_ENTIDAD` (en ese caso NO
  llama a gh). Llama EXACTAMENTE `GH_TOKEN="$EE_TOKEN" gh api "<endpoint>"` (un solo argumento, sin `--paginate`).
  Caché: `$EE_CACHE_DIR/$EE_ENTIDAD/<sha256 del endpoint>.json`; se usa si su edad (`date +%s` − `stat -c %Y`) es
  < `EE_TTL`; solo se escriben respuestas rc 0 no vacías (tmp + `mv -f`, `umask 077` ⇒ 0600). El token nunca va al
  nombre ni al contenido de la caché, ni a stderr.
- `ee_ci <dueño/repo> <sha>` → imprime `VERDE|ROJO|PENDIENTE|NO_VERIFICADO` (rc 0 siempre). Endpoint
  `repos/<d/r>/commits/<sha>/check-runs?per_page=100`. Reglas en orden: `ee_api` falla, `check_runs` no es array o
  `total_count` no es número → NO_VERIFICADO; `total_count` > recibidos → NO_VERIFICADO; agrupar por `name` y tomar el
  de `started_at` mayor; vacío → NO_VERIFICADO; algún completed con `failure|timed_out|action_required|startup_failure`
  → ROJO; alguno no completed → PENDIENTE; todos `success|skipped` → VERDE; resto (cancelled, neutral, stale) →
  NO_VERIFICADO.
- `ee_prs <dueño/repo>` → `{"estado":"OK","lista":[{"numero","rama","base","head","borrador","ci"}]}` en el orden de la
  API; endpoint `repos/<d/r>/pulls?state=open&per_page=$EE_MAX_PRS`; `ci` = `ee_ci` sobre `head.sha`. Fallo de
  `ee_api` (incluido 404) o respuesta que no es array → `{"estado":"NO_VERIFICADO","lista":[]}`.
- `ee_release <dueño/repo>` → endpoint `repos/<d/r>/compare/main...develop`; `{"estado":"OK","pendientes":<ahead_by>}`;
  404 → `{"estado":"SIN_DEVELOP"}`; otro fallo o `ahead_by` no numérico → `{"estado":"NO_VERIFICADO"}`.
- `ee_despliegue <dueño/repo> <workflow|->` → con `-` prueba `desplegar.yml` y, si da 404, `imagen.yml`; con nombre,
  solo ese. Endpoint `repos/<d/r>/actions/workflows/<wf>/runs?branch=main&per_page=1`. Primer run →
  `{"estado":"OK","workflow","status","conclusion","sha":head_sha,"fecha":created_at}`; lista vacía →
  `{"estado":"SIN_CORRIDAS","workflow"}`; todos 404 → `{"estado":"SIN_DESPLIEGUE"}`; cualquier otro fallo →
  `{"estado":"NO_VERIFICADO"}` y NO se prueba el siguiente workflow.

Test (escribir primero):

```bash
# estado-entidad/tests/test-github.bats
#!/usr/bin/env bats
# estado-entidad: lecturas de GitHub. 403, vacío, cancelado o forma rara = NO_VERIFICADO, nunca verde.
bats_require_minimum_version 1.5.0
load ayudante

setup() { ee_entorno; }

@test "ee_ci: success+skipped VERDE; failure ROJO; en curso PENDIENTE; cancelled, neutral o vacío NO_VERIFICADO" {
  fx_checks c1.json success skipped;    ruta 'commits/s1/check-runs' c1.json
  fx_checks c2.json success failure;    ruta 'commits/s2/check-runs' c2.json
  fx_checks c3.json success in_progress; ruta 'commits/s3/check-runs' c3.json
  fx_checks c4.json success cancelled;  ruta 'commits/s4/check-runs' c4.json
  fx_checks c5.json neutral;            ruta 'commits/s5/check-runs' c5.json
  fx_checks c6.json;                    ruta 'commits/s6/check-runs' c6.json
  fx_checks c7.json cancelled timed_out; ruta 'commits/s7/check-runs' c7.json
  for par in "s1 VERDE" "s2 ROJO" "s3 PENDIENTE" "s4 NO_VERIFICADO" "s5 NO_VERIFICADO" "s6 NO_VERIFICADO" "s7 ROJO"; do
    set -- $par
    fnm ee_ci muni-graneros/demo "$1"
    [ "$status" -eq 0 ] && [ "$output" = "$2" ] || { echo "$par -> $status $output"; return 1; }
  done
  grep -q 'gh api repos/muni-graneros/demo/commits/s1/check-runs?per_page=100 token=tok-muni-graneros$' "$STUB_LOG"
}

@test "ee_ci: la corrida más nueva de cada check manda; total_count mayor que lo recibido = NO_VERIFICADO" {
  fx rr.json '{"total_count":2,"check_runs":[{"name":"tests","status":"completed","conclusion":"failure","started_at":"2026-11-28T10:00:00Z"},{"name":"tests","status":"completed","conclusion":"success","started_at":"2026-11-28T11:00:00Z"}]}'
  ruta 'commits/s1/check-runs' rr.json
  fx inc.json '{"total_count":150,"check_runs":[{"name":"a","status":"completed","conclusion":"success","started_at":"2026-11-28T10:00:00Z"}]}'
  ruta 'commits/s2/check-runs' inc.json
  fnm ee_ci muni-graneros/demo s1
  [ "$output" = VERDE ]
  fnm ee_ci muni-graneros/demo s2
  [ "$output" = NO_VERIFICADO ]
}

@test "ee_ci: 403, salida vacía o JSON sin check_runs → NO_VERIFICADO" {
  fx raro.json '{"message":"x"}'; ruta 'commits/s3/check-runs' raro.json
  run --separate-stderr env EE_ENTIDAD=muni EE_TOKEN=tok STUB_GH_403='commits/s1/' bash -c 'source "$EE"; ee_ci muni-graneros/demo s1'
  [ "$status" -eq 0 ] && [ "$output" = NO_VERIFICADO ]
  run --separate-stderr env EE_ENTIDAD=muni EE_TOKEN=tok STUB_GH_VACIO='commits/s2/' bash -c 'source "$EE"; ee_ci muni-graneros/demo s2'
  [ "$status" -eq 0 ] && [ "$output" = NO_VERIFICADO ]
  fnm ee_ci muni-graneros/demo s3
  [ "$status" -eq 0 ] && [ "$output" = NO_VERIFICADO ]
}

@test "ee_prs: PR abiertos acotados por EE_MAX_PRS con el CI estricto del head; 403 o forma rara → NO_VERIFICADO" {
  fx pulls.json "[{\"number\":12,\"draft\":false,\"head\":{\"ref\":\"feature/a\",\"sha\":\"$SHA_A\"},\"base\":{\"ref\":\"develop\"}},{\"number\":13,\"draft\":true,\"head\":{\"ref\":\"feature/b\",\"sha\":\"$SHA_B\"},\"base\":{\"ref\":\"main\"}}]"
  ruta 'repos/muni-graneros/demo/pulls\?state=open' pulls.json
  fx_checks ca.json success; ruta "commits/$SHA_A/check-runs" ca.json
  fx_checks cb.json failure; ruta "commits/$SHA_B/check-runs" cb.json
  fnm ee_prs muni-graneros/demo
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  jq -e --arg a "$SHA_A" --arg b "$SHA_B" '.=={"estado":"OK","lista":[
      {"numero":12,"rama":"feature/a","base":"develop","head":$a,"borrador":false,"ci":"VERDE"},
      {"numero":13,"rama":"feature/b","base":"main","head":$b,"borrador":true,"ci":"ROJO"}]}' <<<"$output"
  grep -q 'repos/muni-graneros/demo/pulls?state=open&per_page=20 ' "$STUB_LOG"
  run --separate-stderr env EE_ENTIDAD=muni EE_TOKEN=tok EE_MAX_PRS=5 EE_TTL=0 bash -c 'source "$EE"; ee_prs muni-graneros/demo'
  grep -q 'pulls?state=open&per_page=5 ' "$STUB_LOG"
  run --separate-stderr env EE_ENTIDAD=muni EE_TOKEN=tok EE_TTL=0 STUB_GH_403='pulls' bash -c 'source "$EE"; ee_prs muni-graneros/demo'
  jq -e '.=={"estado":"NO_VERIFICADO","lista":[]}' <<<"$output"
  fx pulls.json '{"message":"x"}'
  run --separate-stderr env EE_ENTIDAD=muni EE_TOKEN=tok EE_TTL=0 bash -c 'source "$EE"; ee_prs muni-graneros/demo'
  jq -e '.estado=="NO_VERIFICADO"' <<<"$output"
}

@test "ee_release: commits de develop que faltan en main; sin develop = SIN_DEVELOP; 403 o forma rara = NO_VERIFICADO" {
  fx cmp.json '{"ahead_by":3,"behind_by":0,"status":"ahead"}'
  ruta 'repos/muni-graneros/demo/compare/main\.\.\.develop' cmp.json
  fnm ee_release muni-graneros/demo
  jq -e '.=={"estado":"OK","pendientes":3}' <<<"$output"
  fnm ee_release muni-graneros/otro
  jq -e '.=={"estado":"SIN_DEVELOP"}' <<<"$output"
  run --separate-stderr env EE_ENTIDAD=muni EE_TOKEN=tok EE_TTL=0 STUB_GH_403='compare' bash -c 'source "$EE"; ee_release muni-graneros/demo'
  jq -e '.=={"estado":"NO_VERIFICADO"}' <<<"$output"
  fx cmp.json '{"ahead_by":"x"}'
  run --separate-stderr env EE_ENTIDAD=muni EE_TOKEN=tok EE_TTL=0 bash -c 'source "$EE"; ee_release muni-graneros/demo'
  jq -e '.=={"estado":"NO_VERIFICADO"}' <<<"$output"
}

@test "ee_despliegue: desplegar.yml y si no existe imagen.yml, en main; ninguno = SIN_DESPLIEGUE; 403 corta" {
  fx runs.json "{\"total_count\":1,\"workflow_runs\":[{\"status\":\"completed\",\"conclusion\":\"failure\",\"head_sha\":\"$SHA_A\",\"created_at\":\"2026-11-27T20:00:00Z\"}]}"
  fx vacio.json '{"total_count":0,"workflow_runs":[]}'
  ruta 'repos/muni-graneros/demo/actions/workflows/imagen\.yml/runs' runs.json
  ruta 'repos/muni-graneros/conf/actions/workflows/otro\.yml/runs' runs.json
  ruta 'repos/muni-graneros/nuevo/actions/workflows/desplegar\.yml/runs' vacio.json
  fnm ee_despliegue muni-graneros/demo -
  jq -e --arg a "$SHA_A" '.=={"estado":"OK","workflow":"imagen.yml","status":"completed","conclusion":"failure","sha":$a,"fecha":"2026-11-27T20:00:00Z"}' <<<"$output"
  grep -q 'repos/muni-graneros/demo/actions/workflows/desplegar.yml/runs?branch=main&per_page=1 ' "$STUB_LOG"
  grep -q 'repos/muni-graneros/demo/actions/workflows/imagen.yml/runs?branch=main&per_page=1 ' "$STUB_LOG"
  fnm ee_despliegue muni-graneros/conf otro.yml
  jq -e '.estado=="OK" and .workflow=="otro.yml"' <<<"$output"
  ! grep -q 'repos/muni-graneros/conf/actions/workflows/desplegar' "$STUB_LOG"
  fnm ee_despliegue muni-graneros/nuevo -
  jq -e '.=={"estado":"SIN_CORRIDAS","workflow":"desplegar.yml"}' <<<"$output"
  fnm ee_despliegue muni-graneros/libreria -
  jq -e '.=={"estado":"SIN_DESPLIEGUE"}' <<<"$output"
  : > "$STUB_LOG"
  run --separate-stderr env EE_ENTIDAD=muni EE_TOKEN=tok EE_TTL=0 STUB_GH_403='workflows/desplegar' bash -c 'source "$EE"; ee_despliegue muni-graneros/demo -'
  jq -e '.=={"estado":"NO_VERIFICADO"}' <<<"$output"
  ! grep -q 'imagen.yml' "$STUB_LOG"
}

@test "caché: dentro del TTL no llama a gh, vencida sí, un 403 no se guarda; archivos 0600 por entidad" {
  fx_checks c.json success; ruta 'commits/s1/check-runs' c.json
  fnm ee_ci muni-graneros/demo s1
  [ "$output" = VERDE ]
  fnm ee_ci muni-graneros/demo s1
  [ "$output" = VERDE ]
  [ "$(grep -c 'commits/s1/check-runs' "$STUB_LOG")" -eq 1 ]
  f="$(find "$EE_CACHE_DIR/muni" -type f | head -n1)"
  [ -n "$f" ] && [ "$(stat -c %a "$f")" = 600 ]
  touch -d '-10 minutes' "$f"
  fnm ee_ci muni-graneros/demo s1
  [ "$(grep -c 'commits/s1/check-runs' "$STUB_LOG")" -eq 2 ]
  run --separate-stderr env EE_ENTIDAD=muni EE_TOKEN=tok-muni-graneros STUB_GH_403='commits/s2/' bash -c 'source "$EE"; ee_ci muni-graneros/demo s2'
  [ "$output" = NO_VERIFICADO ]
  fx_checks c2.json success; ruta 'commits/s2/check-runs' c2.json
  fnm ee_ci muni-graneros/demo s2
  [ "$output" = VERDE ]
  [ ! -e "$EE_CACHE_DIR/hefesto" ]
  ! grep -rq 'tok-' "$EE_CACHE_DIR"
}

@test "ee_api sin token no llama a gh: todo NO_VERIFICADO" {
  fx_checks c.json success; ruta 'commits/s1/check-runs' c.json
  run --separate-stderr env EE_ENTIDAD=muni EE_TOKEN= bash -c 'source "$EE"; ee_ci muni-graneros/demo s1'
  [ "$output" = NO_VERIFICADO ]
  [ ! -s "$STUB_LOG" ]
}
```

Verificación:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh estado-entidad 3 [--rojo] '~/bin/carga-segura plan-estado -- bash -c "bats estado-entidad/tests/test-github.bats"'`
Rojo esperado: fallan (funciones inexistentes). Verde: `1..8`, 8 `ok`, exit 0.

Criterios: un 403, vacío, cancelado o sin token nunca da VERDE; la segunda consulta dentro del TTL no llama a gh; un
403 no queda en caché; tareas 1-2 siguen verdes.

Commit: `estado-entidad: PR con CI estricto, release y despliegue con caché y 403 como NO_VERIFICADO`.

## Tarea 4: salud HTTP, informe por repo (tabla y --json) y códigos de salida

Archivos: `estado-entidad/estado-entidad`, `estado-entidad/tests/test-informe.bats` (nuevo).

Contratos:
- `ee_salud <url|->` → `-` ⇒ `{"estado":"SIN_SALUD"}` sin llamar a curl. Si no, EXACTAMENTE
  `curl -sS -o /dev/null -w '%{http_code}' -m 10 --max-redirs 0 --proto '=https' -- "<url>"`; rc ≠0 o código que no
  es `^[1-5][0-9][0-9]$` ⇒ `{"estado":"NO_VERIFICADO"}`; 2xx ⇒ `{"estado":"OK","http":N}`; resto (3xx incluido, no se
  siguen redirecciones) ⇒ `{"estado":"CAIDO","http":N}`. La URL solo viene de la config validada (sin SSRF por repo).
- `ee_repo_estado <dueño/repo> <rutas|-> <salud|-> <despliegue|->` → objeto
  `{"repo","local":[ee_local…],"prs","release","despliegue","salud","falta":[…],"estado"}`.
  `falta`, en este orden y solo si aplica: `local:error=N` (rutas que no son repo), `local:sucio=N` (suma de sucios de
  los checkouts), `local:sin-publicar=N` (suma de ramas), `worktree:sucio=N` (suma, solo existentes),
  `worktree:perdido=N`; por cada PR `pr#<n>:fusionar` si VERDE o `pr#<n>:<ROJO|PENDIENTE|NO_VERIFICADO>`, o
  `prs:NO_VERIFICADO`; `release:<N>` si N>0 o `release:NO_VERIFICADO`; `despliegue:<conclusion // status>` si no es
  `success`, `despliegue:sin-corridas`, o `despliegue:NO_VERIFICADO` (SIN_DESPLIEGUE no falta: librerías);
  `salud:<código>` si CAIDO o `salud:NO_VERIFICADO`. `estado`: `NO_VERIFICADO` si algún token termina en
  `NO_VERIFICADO`; `PENDIENTE` si hay tokens; si no `AL_DIA`. Los tokens NUNCA llevan rutas, ramas ni SHA.
- `ee_tabla <informe-json>` → TSV por `column -t -s $'\t'` con cabecera
  `REPO ESTADO LOCAL PRS RELEASE DESPLIEGUE SALUD FALTA`. Celdas: LOCAL = `sin-checkout` (sin rutas), `limpio` (sin
  tokens local/worktree) o esos tokens sin el prefijo `local:` unidos por coma; PRS = cantidad o `NO_VERIFICADO`;
  RELEASE = pendientes, `sin-develop` o `NO_VERIFICADO`; DESPLIEGUE = `conclusion // status`, `sin-despliegue`,
  `sin-corridas` o `NO_VERIFICADO`; SALUD = código, `-` o `NO_VERIFICADO`; FALTA = tokens unidos por espacio o `-`.
- `ee_main` completo: fija `EE_ENTIDAD`; `EE_TOKEN` SIEMPRE de
  `DBUS_SESSION_BUS_ADDRESS=unix:path=/nonexistent gh auth token --user <cuenta-de-la-entidad>` (no hereda un
  `EE_TOKEN` del entorno); si queda vacío avisa a stderr y sigue (todo lo remoto NO_VERIFICADO, sin llamar a `gh api`).
  Informe `{"entidad","generado":"<UTC ISO-8601>","resumen":{"repos","al_dia","pendientes","no_verificados"},"repos":[…]}`
  en el orden de la lista; `--json` lo imprime con `jq .`, si no `ee_tabla`. Salida 0/1/3 según el resumen.

Test (escribir primero):

```bash
# estado-entidad/tests/test-informe.bats
#!/usr/bin/env bats
# estado-entidad: salud HTTP, informe por repo (tabla y --json), códigos de salida y aislamiento de entidades.
bats_require_minimum_version 1.5.0
load ayudante

setup() { ee_entorno; }

# demo al día con healthcheck; otro sucio, con un PR verde sin fusionar, 2 commits sin release y sin workflow de despliegue.
preparar_dos_repos() {
  crear_checkout "$EE_DEV/muni" demo https://github.com/muni-graneros/demo.git
  crear_checkout "$EE_DEV/muni" otro https://github.com/muni-graneros/otro.git
  echo x >> "$EE_DEV/muni/otro/base.txt"
  printf 'muni-graneros/demo salud=https://demo.example.cl/up\nmuni-graneros/otro\n' > "$EE_CONFIG_DIR/muni.txt"
  fx_repo_al_dia muni-graneros/demo
  fx otro-pulls.json "[{\"number\":7,\"draft\":false,\"head\":{\"ref\":\"feature/x\",\"sha\":\"$SHA_A\"},\"base\":{\"ref\":\"develop\"}}]"
  ruta 'repos/muni-graneros/otro/pulls' otro-pulls.json
  fx_checks otro-ci.json success skipped; ruta "repos/muni-graneros/otro/commits/$SHA_A/check-runs" otro-ci.json
  fx otro-cmp.json '{"ahead_by":2,"behind_by":0,"status":"ahead"}'
  ruta 'repos/muni-graneros/otro/compare/main\.\.\.develop' otro-cmp.json
}

@test "ee_salud: sin URL no llama a curl; 2xx OK; 3xx/5xx CAIDO; fallo de red NO_VERIFICADO; curl acotado" {
  fn ee_salud -
  jq -e '.=={"estado":"SIN_SALUD"}' <<<"$output"
  [ ! -s "$STUB_LOG" ]
  fn ee_salud https://demo.example.cl/up
  jq -e '.=={"estado":"OK","http":200}' <<<"$output"
  grep -qF -- 'curl -sS -o /dev/null -w %{http_code} -m 10 --max-redirs 0 --proto =https -- https://demo.example.cl/up' "$STUB_LOG"
  run --separate-stderr env STUB_CURL_CODE=503 bash -c 'source "$EE"; ee_salud https://demo.example.cl/up'
  jq -e '.=={"estado":"CAIDO","http":503}' <<<"$output"
  run --separate-stderr env STUB_CURL_CODE=301 bash -c 'source "$EE"; ee_salud https://demo.example.cl/up'
  jq -e '.=={"estado":"CAIDO","http":301}' <<<"$output"
  run --separate-stderr env STUB_CURL_RC=28 bash -c 'source "$EE"; ee_salud https://demo.example.cl/up'
  jq -e '.=={"estado":"NO_VERIFICADO"}' <<<"$output"
}

@test "--json: un repo al día y otro con lo que falta, en orden fijo; salida 1" {
  preparar_dos_repos
  run --separate-stderr "$EE" muni --json
  [ "$status" -eq 1 ] || { echo "$status $output $stderr"; return 1; }
  jq -e '.entidad=="muni" and (.generado|test("^[0-9]{4}-[0-9]{2}-[0-9]{2}T"))
    and .resumen=={"repos":2,"al_dia":1,"pendientes":1,"no_verificados":0}' <<<"$output"
  jq -e '.repos[0].repo=="muni-graneros/demo" and .repos[0].estado=="AL_DIA" and .repos[0].falta==[]
    and .repos[0].salud=={"estado":"OK","http":200} and .repos[0].despliegue.conclusion=="success"
    and (.repos[0].local|length)==1' <<<"$output"
  jq -e '.repos[1].repo=="muni-graneros/otro" and .repos[1].estado=="PENDIENTE"
    and .repos[1].falta==["local:sucio=1","pr#7:fusionar","release:2"]
    and .repos[1].despliegue=={"estado":"SIN_DESPLIEGUE"} and .repos[1].salud=={"estado":"SIN_SALUD"}' <<<"$output"
  run --separate-stderr "$EE" muni --json --repo otro
  [ "$status" -eq 1 ]
  jq -e '(.repos|length)==1 and .repos[0].repo=="muni-graneros/otro"' <<<"$output"
  run --separate-stderr "$EE" muni --json --repo no-existe
  [ "$status" -eq 2 ]
}

@test "falta: worktree sucio, ramas sin publicar, PR rojo/pendiente, despliegue fallido y salud caída" {
  crear_checkout "$EE_DEV/muni" demo https://github.com/muni-graneros/demo.git
  C="$EE_DEV/muni/demo"
  git -C "$C" worktree add -q -b feature/wt "$BATS_TEST_TMPDIR/aiw/demo-wt" main
  echo z > "$BATS_TEST_TMPDIR/aiw/demo-wt/z.txt"
  git -C "$C" checkout -qb feature/sola
  echo a > "$C/a.txt"; git -C "$C" add a.txt; git -C "$C" commit -qm a
  printf 'muni-graneros/demo salud=https://demo.example.cl/up\n' > "$EE_CONFIG_DIR/muni.txt"
  fx pulls.json "[{\"number\":3,\"draft\":false,\"head\":{\"ref\":\"a\",\"sha\":\"$SHA_A\"},\"base\":{\"ref\":\"develop\"}},{\"number\":4,\"draft\":false,\"head\":{\"ref\":\"b\",\"sha\":\"$SHA_B\"},\"base\":{\"ref\":\"develop\"}}]"
  ruta 'repos/muni-graneros/demo/pulls' pulls.json
  fx_checks ca.json failure;     ruta "commits/$SHA_A/check-runs" ca.json
  fx_checks cb.json in_progress; ruta "commits/$SHA_B/check-runs" cb.json
  fx cmp.json '{"ahead_by":0}'; ruta 'compare/main\.\.\.develop' cmp.json
  fx runs.json "{\"total_count\":1,\"workflow_runs\":[{\"status\":\"completed\",\"conclusion\":\"failure\",\"head_sha\":\"$SHA_A\",\"created_at\":\"2026-11-27T20:00:00Z\"}]}"
  ruta 'workflows/desplegar\.yml/runs' runs.json
  run --separate-stderr env STUB_CURL_CODE=502 "$EE" muni --json
  [ "$status" -eq 1 ] || { echo "$status $output"; return 1; }
  jq -e '.repos[0].falta==["local:sin-publicar=1","worktree:sucio=1","pr#3:ROJO","pr#4:PENDIENTE","despliegue:failure","salud:502"]' <<<"$output"
}

@test "un 403 deja el repo NO_VERIFICADO (nunca AL_DIA) y la salida en 3" {
  crear_checkout "$EE_DEV/muni" demo https://github.com/muni-graneros/demo.git
  printf 'muni-graneros/demo\n' > "$EE_CONFIG_DIR/muni.txt"
  fx_repo_al_dia muni-graneros/demo
  run --separate-stderr env STUB_GH_403='compare' "$EE" muni --json
  [ "$status" -eq 3 ] || { echo "$status $output"; return 1; }
  jq -e '.repos[0].estado=="NO_VERIFICADO" and .repos[0].falta==["release:NO_VERIFICADO"]
    and .resumen.no_verificados==1' <<<"$output"
}

@test "sin token de la cuenta: no se llama a gh api y todo lo remoto queda NO_VERIFICADO (salida 3)" {
  crear_checkout "$EE_DEV/muni" demo https://github.com/muni-graneros/demo.git
  printf 'muni-graneros/demo\n' > "$EE_CONFIG_DIR/muni.txt"
  run --separate-stderr env STUB_GH_SIN_TOKEN=1 "$EE" muni --json
  [ "$status" -eq 3 ]
  jq -e '.repos[0].falta==["prs:NO_VERIFICADO","release:NO_VERIFICADO","despliegue:NO_VERIFICADO"]' <<<"$output"
  ! grep -q '^gh api' "$STUB_LOG"
}

@test "tabla de texto: cabecera fija y una fila por repo con estado y faltantes" {
  preparar_dos_repos
  run --separate-stderr "$EE" muni
  [ "$status" -eq 1 ]
  [[ "${lines[0]}" =~ ^REPO[[:space:]]+ESTADO[[:space:]]+LOCAL[[:space:]]+PRS[[:space:]]+RELEASE[[:space:]]+DESPLIEGUE[[:space:]]+SALUD[[:space:]]+FALTA$ ]]
  [[ "${lines[1]}" =~ ^muni-graneros/demo[[:space:]]+AL_DIA[[:space:]]+limpio[[:space:]]+0[[:space:]]+0[[:space:]]+success[[:space:]]+200[[:space:]]+-$ ]] || { echo "${lines[1]}"; return 1; }
  [[ "${lines[2]}" =~ ^muni-graneros/otro[[:space:]]+PENDIENTE[[:space:]]+sucio=1[[:space:]]+1[[:space:]]+2[[:space:]]+sin-despliegue[[:space:]]+-[[:space:]]+local:sucio=1\ pr#7:fusionar\ release:2$ ]] || { echo "${lines[2]}"; return 1; }
  [ "${#lines[@]}" -eq 3 ]
}

@test "aislamiento: muni solo consulta muni-graneros con su token, hefesto solo buguenocesar92; nunca auth switch" {
  crear_checkout "$EE_DEV/muni" demo https://github.com/muni-graneros/demo.git
  crear_checkout "$EE_DEV/personal" app https://github.com/buguenocesar92/app.git
  fx_repo_al_dia muni-graneros/demo
  fx_repo_al_dia buguenocesar92/app
  run --separate-stderr "$EE" muni --json
  [ "$status" -eq 0 ] || { echo "$status $output $stderr"; return 1; }
  grep -q '^gh auth token --user muni-graneros ' "$STUB_LOG"
  [ -n "$(grep '^gh api' "$STUB_LOG")" ]
  [ -z "$(grep '^gh api' "$STUB_LOG" | grep -v ' repos/muni-graneros/demo/')" ]
  [ -z "$(grep '^gh api' "$STUB_LOG" | grep -v 'token=tok-muni-graneros$')" ]
  : > "$STUB_LOG"
  run --separate-stderr "$EE" hefesto --json
  jq -e '(.repos|length)==1 and .repos[0].repo=="buguenocesar92/app"' <<<"$output"
  grep -q '^gh auth token --user buguenocesar92 ' "$STUB_LOG"
  [ -z "$(grep '^gh api' "$STUB_LOG" | grep -v ' repos/buguenocesar92/app/')" ]
  [ -z "$(grep '^gh api' "$STUB_LOG" | grep -v 'token=tok-buguenocesar92$')" ]
  ! grep -q 'auth switch' "$STUB_LOG"
  [ -d "$EE_CACHE_DIR/muni" ] && [ -d "$EE_CACHE_DIR/hefesto" ]
}
```

Verificación:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh estado-entidad 4 [--rojo] '~/bin/carga-segura plan-estado -- bash -c "bats estado-entidad/tests/test-informe.bats"'`
Rojo esperado: fallan (sin `ee_salud` ni informe). Verde: `1..7`, 7 `ok`, exit 0.

Criterios: un 403 nunca deja un repo AL_DIA; muni solo consulta `repos/muni-graneros/…` con el token de
`muni-graneros` y hefesto solo `repos/buguenocesar92/…`; nunca `gh auth switch`; tareas 1-3 verdes.

Commit: `estado-entidad: salud HTTP, informe por repo en tabla y JSON, salidas 0/1/3`.

## Tarea 5: resumen por Telegram

Archivos: `estado-entidad/estado-entidad`, `estado-entidad/tests/test-telegram.bats` (nuevo).

Contratos:
- `ee_resumen_telegram <informe-json>` → primera línea
  `estado-entidad <entidad>: <repos> repos, <al_dia> al día, <pendientes> con pendientes, <no_verificados> no verificados`;
  luego, por cada repo no AL_DIA (máximo 15, en orden), `<nombre-sin-dueño>: <tokens de falta unidos por espacio>`;
  si hay más de 15, una línea `… y <N> más`. Solo nombres, conteos y estados (los tokens ya lo garantizan).
- `--telegram`: tras imprimir tabla o JSON, llama `"$EE_AVISAR" "<texto>"` (stdout/stderr del aviso a /dev/null); si
  falla, `ee_log "AVISO NO ENVIADO"` y salida 3.

Test (escribir primero):

```bash
# estado-entidad/tests/test-telegram.bats
#!/usr/bin/env bats
# estado-entidad --telegram: resumen corto con solo nombres, conteos y estados.
bats_require_minimum_version 1.5.0
load ayudante

setup() { ee_entorno; }

@test "--telegram manda conteos y faltantes por repo, sin rutas, ramas ni SHA, y sigue imprimiendo la tabla" {
  crear_checkout "$EE_DEV/muni" demo https://github.com/muni-graneros/demo.git
  crear_checkout "$EE_DEV/muni" otro https://github.com/muni-graneros/otro.git
  git -C "$EE_DEV/muni/otro" checkout -qb feature/secreta-xyz
  echo x >> "$EE_DEV/muni/otro/base.txt"
  printf 'muni-graneros/demo\nmuni-graneros/otro\n' > "$EE_CONFIG_DIR/muni.txt"
  fx_repo_al_dia muni-graneros/demo
  fx otro-pulls.json "[{\"number\":7,\"draft\":false,\"head\":{\"ref\":\"feature/secreta-xyz\",\"sha\":\"$SHA_A\"},\"base\":{\"ref\":\"develop\"}}]"
  ruta 'repos/muni-graneros/otro/pulls' otro-pulls.json
  fx_checks otro-ci.json success; ruta "commits/$SHA_A/check-runs" otro-ci.json
  run --separate-stderr "$EE" muni --telegram
  [ "$status" -eq 1 ] || { echo "$status $output"; return 1; }
  [[ "${lines[0]}" == REPO* ]]
  [ -s "$TELEGRAM_LOG" ]
  [ "$(head -n1 "$TELEGRAM_LOG")" = "estado-entidad muni: 2 repos, 1 al día, 1 con pendientes, 0 no verificados" ]
  grep -qx 'otro: local:sucio=1 pr#7:fusionar' "$TELEGRAM_LOG"
  ! grep -q 'demo:' "$TELEGRAM_LOG"
  ! grep -qF "$EE_DEV" "$TELEGRAM_LOG"
  ! grep -q 'feature/' "$TELEGRAM_LOG"
  ! grep -q "$SHA_A" "$TELEGRAM_LOG"
  [ "$(wc -c < "$TELEGRAM_LOG")" -lt 1000 ]
}

@test "--telegram con más de 15 repos con pendientes corta la lista con «… y N más»" {
  : > "$EE_CONFIG_DIR/muni.txt"
  for i in $(seq -w 1 17); do printf 'muni-graneros/r%s\n' "$i" >> "$EE_CONFIG_DIR/muni.txt"; done
  fx cmp.json '{"ahead_by":1}'; ruta 'compare/main\.\.\.develop' cmp.json
  fx pulls.json '[]'; ruta 'pulls' pulls.json
  run --separate-stderr "$EE" muni --telegram
  [ "$status" -eq 1 ]
  [ "$(head -n1 "$TELEGRAM_LOG")" = "estado-entidad muni: 17 repos, 0 al día, 17 con pendientes, 0 no verificados" ]
  [ "$(grep -c '^r[0-9][0-9]: release:1$' "$TELEGRAM_LOG")" -eq 15 ]
  grep -qx '… y 2 más' "$TELEGRAM_LOG"
}

@test "aviso que falla: «AVISO NO ENVIADO» en stderr y salida 3" {
  printf 'muni-graneros/demo\n' > "$EE_CONFIG_DIR/muni.txt"
  fx_repo_al_dia muni-graneros/demo
  run --separate-stderr env STUB_AVISAR_RC=1 "$EE" muni --telegram
  [ "$status" -eq 3 ] || { echo "$status $output $stderr"; return 1; }
  [[ "$stderr" == *"AVISO NO ENVIADO"* ]]
}

@test "--telegram sin pendientes manda solo la línea de conteos y sale 0" {
  printf 'muni-graneros/demo\n' > "$EE_CONFIG_DIR/muni.txt"
  fx_repo_al_dia muni-graneros/demo
  run --separate-stderr "$EE" muni --telegram --json
  [ "$status" -eq 0 ] || { echo "$status $output"; return 1; }
  jq -e '.resumen.al_dia==1' <<<"$output"
  [ "$(cat "$TELEGRAM_LOG")" = "estado-entidad muni: 1 repos, 1 al día, 0 con pendientes, 0 no verificados" ]
}
```

Verificación:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh estado-entidad 5 [--rojo] '~/bin/carga-segura plan-estado -- bash -c "bats estado-entidad/tests/test-telegram.bats"'`
Rojo esperado: fallan (no se manda aviso). Verde: `1..4`, 4 `ok`, exit 0.

Criterios: el mensaje no contiene rutas de `EE_DEV`, nombres de rama ni SHA; corta a 15 repos; aviso fallido = 3.

Commit: `estado-entidad: resumen corto por Telegram con nombres, conteos y estados`.

## Verificación final

Registrar con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh estado-entidad final '<cmd>'`
cada uno de estos comandos (exit 0; el 3 debe igualar la línea base registrada antes de la tarea 1):

1. `~/bin/carga-segura plan-estado -- bash -c "bats estado-entidad/tests"` → `1..31`, 31 `ok`.
2. `shellcheck -S warning -x estado-entidad/estado-entidad estado-entidad/tests/stubs/gh estado-entidad/tests/stubs/curl estado-entidad/tests/ayudante.bash`
3. `~/bin/carga-segura plan-estado -- bash -c "bats ci-xeon/tests publicar-ramas/tests tests/herramientas-git-propias.bats"`
   → mismo resultado que la línea base (no se tocó nada de eso).
4. `red-team-fuzzer .` (salida 1 = hallazgo alto: corregir) y `universal-pattern-detector --with-semgrep .`.
5. Alcance exacto:
   `test "$(git diff --name-only origin/main...HEAD | grep -v '^\.superpowers/' | sort)" = "$(printf '%s\n' estado-entidad/estado-entidad estado-entidad/tests/ayudante.bash estado-entidad/tests/stubs/curl estado-entidad/tests/stubs/gh estado-entidad/tests/test-config.bats estado-entidad/tests/test-github.bats estado-entidad/tests/test-informe.bats estado-entidad/tests/test-local.bats estado-entidad/tests/test-telegram.bats | sort)"`
6. `test -x estado-entidad/estado-entidad && test -x estado-entidad/tests/stubs/gh && test -x estado-entidad/tests/stubs/curl`

## Fuera de alcance

- Instalar el comando en el PATH (`ln -s …/estado-entidad/estado-entidad ~/.local/bin/estado-entidad`): se hace al
  integrar la rama, no en este carril; tampoco timers/systemd ni el bot de Telegram.
- `git fetch` de los checkouts: las ramas «sin publicar» se miden contra las refs `origin/*` locales (pueden estar
  viejas; GitHub sí es la fuente para PR, release y despliegue).
- Commit statuses legados (`/status`) y checks de apps externas fuera de check-runs; paginación de más de
  `EE_MAX_PRS` PR o de 100 check-runs (se reporta NO_VERIFICADO, no se pagina).
- Descubrir healthchecks desde el repo: solo `salud=` en la configuración.
- muni-kit / Codelco y cualquier otra entidad: solo `muni` y `hefesto`.
- Paralelismo de consultas, colores en la tabla, `ci-xeon/estado.sh`, `sesion` y `avisar-telegram.sh` (no se tocan).
- Push, PR, CI y despliegue.

PLAN_LISTO
