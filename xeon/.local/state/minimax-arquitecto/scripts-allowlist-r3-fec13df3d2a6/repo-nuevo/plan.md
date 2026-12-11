# Plan: `repo-nuevo <entidad> <nombre>` — repo privado listo para el CI del Xeon

Repo: `/home/cesar/ai-worktrees/scripts-repo-nuevo` (worktree de `~/Dev/scripts`, rama `feature/repo-nuevo` desde
`origin/main`). Todos los comandos se corren desde esa raíz. Ítem 8 de la lista de automatización (28-nov).

## Diagnóstico

Qué pide César: un script que deje un repo nuevo **privado** en la cuenta correcta, con `develop` como rama por
defecto, `RUNNER_CI=xeon`, la allowlist del operador vacía y la comprobación de que GitHub registra los workflows; sin
mezclar cuentas, sin empujar a `main`, sin borrar nunca un repo y con `--dry-run`.

Hallazgos (leídos, con archivo:línea):

1. **No hay un script parecido que reusar.** `grep -rn 'RUNNER_CI\|default_branch\|actions/workflow'` sobre el
   árbol versionado del repo no da nada; `zips-a-github/` publica repos **públicos** en una sola cuenta y
   `publicar-ramas/` solo empuja ramas. Se reusa el **patrón** de llamadas a gh de `ci-xeon/despachador.sh`
   (skill `bash-bats`: `TOKEN="$(gh auth token --user "$CI_DUENO")"` + `GH_TOKEN="$TOKEN" gh …`) y la forma de
   suite de `tests/drive-reporter.bats:1-60` (stubs en `$BATS_TEST_TMPDIR/bin`, registro creado por el stub).
2. **RUNNER_CI.** `~/.local/share/ci-xeon/cve-autofix/instalar-despachador.sh:41` documenta la activación:
   `gh variable set RUNNER_CI --body xeon -R ${CI_DUENO}/<repo>`; `~/.local/share/ci-xeon/cve-autofix/volver-a-github.sh:7-9`
   la inversa. Los workflows la leen así (`~/Dev/muni/rrhh-graneros/.github/workflows/limpieza-ghcr.yml:48`):
   `runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}`.
3. **Trampa de RUNNER_CI sin CI_REPOS.** `~/Dev/scripts/ci-xeon/config.sh:94` (`CI_REPOS=…`, archivo vivo, no
   versionado en `origin/main`) es la lista que recorre el despachador; `config.sh:115-118`: un repo con la variable
   pero fuera de la lista deja sus jobs «en cola para siempre». La instancia personal tiene su propia lista en
   `~/Dev/scripts/ci-xeon-personal/config.sh:101`. Tocar esa lista o el entorno de systemd está prohibido en este
   carril: el script solo **avisa** del siguiente paso, con la ruta del config de su entidad.
4. **«Allowlist de operador» = allowlist de secretos de strix-guard, por repo.** Es lo único del ecosistema con ese
   nombre:
   - `strix-guard/strix-guard:49-52`: `STRIX_GUARD_ALLOWLIST_DIR  dir con las allowlist del OPERADOR (<nombre>.toml)`;
     `strix-guard/strix-guard:532`: `ALLOWLIST_DIR="${STRIX_GUARD_ALLOWLIST_DIR:-$DIR/allowlist}"`.
   - `strix-guard/strix-guard:573-587`: busca `$ALLOWLIST_DIR/<basename>.toml`; si existe la usa con `--config`, si
     no, los defaults. `strix-guard/strix-guard:594-611`: si existe, **la prueba con gitleaks y, si no carga, aborta el
     preflight (fail closed)**: el repo queda sin escanear y su push bloqueado.
   - `strix-guard/allowlist/README.md:9-21` (convención `<nombre>.toml`) y `:74` («se indexa **por basename**») en la
     versión versionada del worktree; la copia viva del operador (`~/Dev/scripts/strix-guard/allowlist/README.md`, más
     nueva, sin versionar en `origin/main`) lo repite en `:159` y agrega en `:81-84` «`paths = []` siempre». `strix-guard/.gitignore:18-22`: el directorio no se versiona (lleva valores
     literales). `strix-guard/lib/gitleaks-defaults.toml:8-11`: la config neutra es `[extend] useDefault = true`.
   - **MEDIDO hoy (gitleaks 8.30.1, el del PATH):** un bloque `[allowlist]` con `paths = []` y `regexes = []` **no
     carga**: `FTL Failed to load config error="[[allowlists]] must contain at least one check for: commits, paths,
     regexes, or stopwords"` (rc 1). El README se midió con 8.18.4. Por tanto, la allowlist «vacía con el formato
     correcto» es **solo** `[extend]` + `useDefault = true` (más comentarios), **sin** bloque `[allowlist]`. Medido
     también: ese archivo carga (rc 0 sobre un directorio vacío) y sigue detectando un token `ghp_…` sintético (rc 2).
   - **Riesgo de mezcla de entidades:** al indexarse por basename, un repo personal `web-graneros` heredaría la
     allowlist municipal `web-graneros.toml` (y sus excepciones). Por eso, si `<nombre>.toml` ya existe, el script
     **no toca nada** y sale con 5 antes de llamar a GitHub.
5. **Plantilla de workflows: no existe en el ecosistema.** Ni en `~/Dev/scripts` (`find -iname '*plantilla*' -o
   -iname '*template*'` y `.github/workflows` vacíos) ni en `hefesto-scaffold` (sin `RUNNER_CI`). Decisión: el script
   **no inventa** workflows; acepta `--plantilla <dir>` opcional (sube `<dir>/.github/workflows/*.yml|*.yaml` a
   `develop`). Sin plantilla verifica una vez y reporta «sin workflows» (salida 0), tal como pide el ítem.
6. **develop sin empujar a main.** Un repo vacío no admite crear una ref sin commit. `gh repo create --add-readme`
   (gh 2.106.0: flags `--private` y `--add-readme` verificados con `--help`) hace que GitHub cree el commit inicial en la
   rama por defecto de la cuenta; luego `develop` se crea por API (`POST git/refs` desde ese sha) y se fija
   `default_branch=develop` (`PATCH repos/<o>/<r>`). El script no usa `git` ni empuja nada a ninguna rama; la
   plantilla va por la API de contenidos con `branch=develop`.
7. **Tokens.** `gh auth token` devuelve el `GH_TOKEN` del entorno si está definido: con un `GH_TOKEN` de otra cuenta
   heredado de la sesión, pedir «el token de muni-graneros» devolvería el ajeno. El script hace `unset GH_TOKEN
   GITHUB_TOKEN` al empezar y pasa el token **solo** como `GH_TOKEN="$TOKEN"` en el entorno de cada `gh` (nunca en
   argv; `env GH_TOKEN=…` lo pondría en argv y está prohibido).
8. **Línea base de tests** (`~/bin/carga-segura base-repo-nuevo -- bats tests/`, 28-nov): 114 tests, **3 rojos
   preexistentes** ajenos a este carril: `contrato: ruta con salto de línea no cuela contenido ni rompe el
   manifiesto`, `lockfile con salto de línea en la ruta no fabrica líneas del prompt ni del manifiesto`, `bytes NUL en
   el diff: se omite el archivo entero (no-texto), nunca con los NUL borrados`. Quedan listados en
   `.superpowers/minimax/repo-nuevo/linea-base-rojos.txt` (Tarea 1 lo crea) y la verificación final exige que el
   conjunto de rojos sea exactamente ese.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un script lineal de 8 pasos con un único proveedor (gh); un
  arreglo de rótulos de pasos y un índice de avance bastan para el dry-run y el informe de lo hecho. Un Command o un
  Template Method sería patternitis.

## Contrato del script (vale para todas las tareas)

Archivo: `repo-nuevo` (raíz del repo, ejecutable, `#!/usr/bin/env bash`, `set -euo pipefail`, `export LC_ALL=C`,
`umask 077`, identificadores en español como el resto de `~/Dev/scripts`, `shellcheck -x` limpio).

```
uso: repo-nuevo [--dry-run] [--plantilla <dir>] <entidad> <nombre>
  entidad: muni-graneros | buguenocesar92   (exactamente; es también el dueño en GitHub)
  nombre : ^[a-z0-9]+(-[a-z0-9]+)*$, 1..64 caracteres
```

- Opciones: bucle `while [[ $# -gt 0 ]]; case` que recorre **todos** los argumentos (las opciones pueden ir antes o
  después de los posicionales). `--dry-run`; `--plantilla <dir>` (si `$# -lt 2`: `error: --plantilla requiere un
  directorio` y 2); `-h|--help` → uso por stdout y 0; `--` termina las opciones y todo lo que sigue va a
  `POSICIONALES`; cualquier otro `-*` → `error: opción desconocida: <x> (los secretos nunca van por argumento)` y 2;
  `*)` → `POSICIONALES+=("$1")`. Exactamente 2 posicionales; si no, `uso:` por stderr y 2.
- Variables (todas sobreescribibles, validadas con regex `^[0-9]+$` y rango; si no, `error:` y 2):
  `REPO_NUEVO_GH_BIN` (defecto `gh`; el script lo invoca **siempre** por esta variable), `REPO_NUEVO_SLEEP_BIN`
  (defecto `sleep`), `REPO_NUEVO_ESPERA_SEG` (defecto 120, rango 0..1800), `REPO_NUEVO_INTERVALO_SEG` (defecto 10,
  rango 1..60), `REPO_NUEVO_GH_TIMEOUT` (defecto 60, rango 1..600: 0 desactivaría `timeout`), `STRIX_GUARD_ALLOWLIST_DIR` (defecto `<dir real del script>/strix-guard/allowlist`,
  con `readlink -f "${BASH_SOURCE[0]}"`).
- Mensajes de error: `error() { printf 'error: %s\n' "$*" >&2; }` (no sale); `exit N` explícito.
- Códigos de salida: **0** listo (incluye «sin workflows») · **1** fallo (sin token, existencia no concluyente,
  directorio de allowlists ausente, falta jq, o fallo a mitad con informe) · **2** uso o dato inválido (entidad,
  nombre, opción, variable, plantilla) · **3** el repo ya existe (no se tocó nada) · **4** GitHub no registró los
  workflows en el plazo (todo lo demás hecho) · **5** la allowlist del operador `<nombre>.toml` ya existe (no se tocó
  nada).
- Orden obligatorio: (a) argumentos y variables → (b) plantilla (y, con plantilla, `command -v jq`; si falta:
  `error: falta jq`, 1) → (c) `[[ -d "$ALLOWLIST_DIR" && -w "$ALLOWLIST_DIR" ]]` (si no: `error: no existe o no es
  escribible el directorio de allowlists: <dir>`, 1) → (d) `[[ -e "$destino" || -L "$destino" ]]` (un enlace roto
  cuenta como existente; si existe: `error: la allowlist del operador ya existe: <ruta> (se indexa por basename y
  puede ser de otra entidad); no se tocó nada`, 5) → (e) si `--dry-run`, imprimir los pasos y salir 0 → (f) token → pasos 1..8.
  **Nada de (a)-(e) llama a gh.**
- Rótulos de los pasos (arreglo `PASOS`, el índice es el número; `<o>/<r>` = `<entidad>/<nombre>`):
  1. `comprobar que <o>/<r> no existe`
  2. `crear repo privado <o>/<r> (gh repo create --private --add-readme)`
  3. `crear rama develop desde la rama inicial`
  4. `dejar develop como rama por defecto`
  5. `variable de repo RUNNER_CI=xeon`
  6. `allowlist del operador vacía: <dir>/<nombre>.toml`
  7. `subir plantilla a develop: <N> workflow(s)` — o, sin plantilla, `sin plantilla: no se sube ningún workflow`
  8. `verificar que GitHub registra los workflows (espera máx. <ESPERA>s)`
- `--dry-run`: imprime por **stdout** `[dry-run] <n>. <rótulo>` para n=1..8 (las 8 primeras líneas) y luego
  `dry-run: no se llamó a gh ni se escribió nada`; sale 0.
- Token: `unset GH_TOKEN GITHUB_TOKEN` al inicio del script. `TOKEN="$(timeout 20 "$GH" auth token --user "$ENTIDAD"
  2>/dev/null)"`; vacío o fallo → `error: sin token de gh para <entidad> (gh auth login --user <entidad>)`, 1.
  Envoltorio: `gh_cuenta() { GH_TOKEN="$TOKEN" timeout "$GH_TIMEOUT" "$GH" "$@"; }`. Nunca `gh auth switch`, nunca
  `gh repo delete`, nunca `-X DELETE`, nunca `git`.
- Toda captura `var="$(gh_cuenta …)"` va protegida (`if ! var="$(gh_cuenta …)"; then …; fi` o `|| var=""`): bajo
  `set -e` un fallo de gh nunca puede matar el script sin pasar por `fallar` (C4..C12) ni dejar de contarse como 0
  (C13). Las llamadas cuyo resultado no se usa van con stdout a `/dev/null`: la salida del script es solo la suya.
- Llamadas exactas (los tests las comparan literal; `<o>/<r>` como arriba):

| # | llamada (`gh_cuenta …`) | uso del resultado |
|---|---|---|
| C2 | `api repos/<o>/<r> --jq .full_name` (stdout a /dev/null, stderr a un temporal) | rc 0 → `error: <o>/<r> ya existe; no se tocó nada`, 3. rc≠0 y el stderr contiene `HTTP 404` → sigue. Otro error → `error: no se pudo comprobar si <o>/<r> existe; no se tocó nada`, 1 |
| C3 | `repo create <o>/<r> --private --add-readme` (stdout a /dev/null) | fallo → fallo a mitad |
| C4 | `api repos/<o>/<r> --jq .private` | distinto de `true` → `error: <o>/<r> se creó pero NO es privado o no se pudo verificar: revisarlo YA en GitHub` + informe, 1 (no sigue) |
| C5 | `api repos/<o>/<r> --jq .default_branch` | `BASE`, ≤100 caracteres, regex `^[A-Za-z0-9_-][A-Za-z0-9._-]*(/[A-Za-z0-9_-][A-Za-z0-9._-]*)*$` y sin `..` (sin recorrido de ruta en C6); si no, fallo a mitad |
| C6 | `api repos/<o>/<r>/git/ref/heads/<BASE> --jq .object.sha` | regex `^[0-9a-f]{40}$` |
| C7 | `api -X POST repos/<o>/<r>/git/refs -f ref=refs/heads/develop -f sha=<SHA>` (stdout a /dev/null) | |
| C8 | `api -X PATCH repos/<o>/<r> -f default_branch=develop` (stdout a /dev/null) | |
| C9 | `api repos/<o>/<r> --jq .default_branch` | debe ser `develop`; si no, `error: la rama por defecto no quedó en develop` → fallo a mitad |
| C10 | `variable set RUNNER_CI --body xeon -R <o>/<r>` (stdout a /dev/null) | |
| C11 | `variable get RUNNER_CI -R <o>/<r>` | debe ser `xeon`; si no, `error: RUNNER_CI no quedó en xeon` → fallo a mitad |
| C12 | por workflow: `api -X PUT repos/<o>/<r>/contents/.github/workflows/<archivo> --input <json>` (stdout a /dev/null) | cuerpo `{message:"ci: plantilla mínima de workflows (repo-nuevo)", content:<base64 -w0>, branch:"develop"}` armado con `jq -n --arg m … --rawfile c <b64> --arg b develop` en un temporal 600 (el contenido nunca va en argv) |
| C13 | `api repos/<o>/<r>/actions/workflows --jq .total_count` | entero `^[0-9]+$`; cualquier otra cosa o error cuenta como 0 |

- Lo hecho (arreglo `HECHO`, se agrega al terminar bien cada paso):
  paso 2 (tras verificar privado con C4) → `repo privado creado: <o>/<r>` · paso 3 → `rama develop creada desde <BASE>` ·
  paso 4 → `rama por defecto: develop` · paso 5 → `variable RUNNER_CI=xeon` · paso 6 → `allowlist del operador:
  <ruta>` · paso 7 (con plantilla) → `plantilla subida a develop: <N> workflow(s)`.
- **Informe de fallo a mitad** (función `fallar <motivo> [código]`, código por defecto 1), todo por **stderr**:
  ```
  error: <motivo>
  Quedó hecho (no se borró nada):
    - <cada entrada de HECHO>          (o "  - nada" si está vacío)
  Falta:
    - <n>. <rótulo>                    (desde el paso en curso hasta el 8)
  ```
- Paso 6 (allowlist): temporal con `mktemp "$ALLOWLIST_DIR/.repo-nuevo.XXXXXX"` (el directorio de allowlists, no
  el del script: `ln` entre sistemas de archivos falla), contenido de abajo,
  `chmod 600`, `ln "$tmp" "$destino"` (falla si apareció entretanto → fallo a mitad) y `rm -f "$tmp"` siempre
  (también por `trap`). Contenido exacto (`<fecha>` = `date +%F`):
  ```
  # Allowlist del OPERADOR para <o>/<r> (creada por repo-nuevo el <fecha>).
  # Vacía a propósito: sin excepciones; aplica solo las reglas internas de gitleaks.
  # No agregar un bloque [allowlist] sin criterios: gitleaks 8.30 lo rechaza y strix-guard
  # aborta el preflight (fail closed). Formato y reglas: README.md de este directorio.
  [extend]
  useDefault = true
  ```
  Al terminar imprime por stdout `allowlist del operador: <ruta>`.
- Paso 8: sin plantilla, una sola consulta C13; imprime `workflows registrados: <n>` y, si n=0,
  `sin workflows (no hay plantilla en el ecosistema; usar --plantilla <dir>)`; no duerme. Con plantilla de N
  archivos: `intentos = ESPERA / INTERVALO + 1` consultas C13 con `"$SLEEP" "$INTERVALO"` **entre** consultas (no
  después de la última); termina en cuanto n ≥ N (`workflows registrados: <n>`). Si se agotan: `fallar "GitHub no
  registró los workflows en <ESPERA>s (registrados <n> de <N>)" 4` (el rótulo 8 aparece en «Falta»).
- Final (salida 0), por stdout, dos líneas:
  `listo: <o>/<r> privado · develop por defecto · RUNNER_CI=xeon · allowlist <ruta> · workflows <n>` y
  `siguiente paso (a mano): agregar <nombre> a CI_REPOS en <config>; sin eso sus jobs quedan en cola para siempre`,
  con `<config>` = `~/Dev/scripts/ci-xeon/config.sh` para muni-graneros y `~/Dev/scripts/ci-xeon-personal/config.sh`
  para buguenocesar92 (texto literal con `~`).
- Plantilla (`--plantilla <dir>`, validación en el paso (b), toda con salida 2 y sin llamar a gh): `<dir>` no es
  directorio → `error: plantilla: no existe el directorio <dir>`; `<dir>`, `<dir>/.github`, `<dir>/.github/workflows`
  o un archivo `*.yml|*.yaml` de ahí es enlace simbólico → `error: plantilla: enlace simbólico no permitido: <ruta>`;
  no es archivo regular → `error: plantilla: no es un archivo regular: <ruta>`; no legible → `error: plantilla: no se
  puede leer: <ruta>`; basename fuera de `^[A-Za-z0-9._-]+\.ya?ml$` →
  `error: plantilla: nombre de workflow inválido: <basename>`; más de 524288 bytes → `error: plantilla: workflow
  demasiado grande: <basename>`; ninguno → `error: plantilla sin workflows: <dir>/.github/workflows`. Se recorren con
  `shopt -s nullglob` los globs `*.yml` y `*.yaml` (solo ese directorio, sin recursión; el resto de la plantilla se
  ignora). Con plantilla, falta `jq` → `error: falta jq`, 1.

## Tarea 1 — esqueleto, validación local y `--dry-run`

Archivos: `repo-nuevo`, `tests/repo-nuevo-ayudante.bash`, `tests/repo-nuevo.bats`,
`.superpowers/minimax/repo-nuevo/linea-base-rojos.txt`.

Alcance: todo el contrato hasta el punto (e) (argumentos, variables, plantilla, allowlist preexistente, dry-run).
Sin `--dry-run`, en esta tarea basta con que el script siga al token y pasos (se completan en las Tareas 2-4); los
tests de esta tarea solo ejercitan validación y dry-run.

`linea-base-rojos.txt` (exacto, 3 líneas, ordenadas con `LC_ALL=C sort`):
```
bytes NUL en el diff: se omite el archivo entero (no-texto), nunca con los NUL borrados
contrato: ruta con salto de línea no cuela contenido ni rompe el manifiesto
lockfile con salto de línea en la ruta no fabrica líneas del prompt ni del manifiesto
```

**Test primero** — `tests/repo-nuevo-ayudante.bash` (completo):

```bash
# repo-nuevo-ayudante: stubs de gh, sleep y git para tests/repo-nuevo.bats. Sin red ni GitHub real.
# El registro $STUB_LOG lo crea el stub al correr: que no exista prueba que no hubo llamadas.
RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
# shellcheck disable=SC2034  # lo usa tests/repo-nuevo.bats, que carga este ayudante
REPO_NUEVO="$RAIZ/repo-nuevo"

escribir_stub_gh() {
  cat > "$1" <<'STUB'
#!/usr/bin/env bash
# stub de gh: registra "gh <args> | token=<GH_TOKEN>" y simula un repo en $STUB_ESTADO.
set -uo pipefail
linea="gh $* | token=${GH_TOKEN:-<sin>}"
[[ -n "${GITHUB_TOKEN:-}" ]] && linea+=" github_token=$GITHUB_TOKEN"
printf '%s\n' "$linea" >> "$STUB_LOG"
if [[ -n "${STUB_FALLAR:-}" && "$*" =~ $STUB_FALLAR ]]; then
  echo "gh: fallo simulado (HTTP 500)" >&2; exit 1
fi
E="$STUB_ESTADO"; mkdir -p "$E"
case "${1:-}" in
  auth)
    if [[ "${2:-}" == token ]]; then
      # gh real devuelve el GH_TOKEN del entorno si existe: se simula igual.
      if [[ -n "${GH_TOKEN:-${GITHUB_TOKEN:-}}" ]]; then echo "${GH_TOKEN:-$GITHUB_TOKEN}"; exit 0; fi
      [[ "${3:-}" == --user && -n "${4:-}" ]] || exit 1
      [[ "${STUB_SIN_TOKEN:-}" == "$4" ]] && exit 1
      echo "tok-$4"; exit 0
    fi
    exit 1 ;;
  repo)
    if [[ "${2:-}" == create ]]; then
      [[ -e "$E/creado" ]] && { echo "GraphQL: Name already exists on this account" >&2; exit 1; }
      touch "$E/creado" "$E/ref-main"
      echo "${STUB_PRIVADO:-true}" > "$E/private"; echo main > "$E/default"
      echo "https://github.com/${3:-}"; exit 0
    fi
    exit 1 ;;
  variable)
    case "${2:-}" in
      set)
        shift 2; nombre="$1"; shift; valor=""
        while [[ $# -gt 0 ]]; do case "$1" in --body|-b) valor="$2"; shift 2 ;; *) shift ;; esac; done
        printf '%s' "$valor" > "$E/var-$nombre"; exit 0 ;;
      get)
        [[ -f "$E/var-$3" ]] || exit 1
        if [[ -n "${STUB_VAR_GET:-}" ]]; then echo "$STUB_VAR_GET"; else cat "$E/var-$3"; echo; fi
        exit 0 ;;
    esac
    exit 1 ;;
  api)
    shift; metodo=GET ruta="" jq_expr="" input=""; campos=()
    while [[ $# -gt 0 ]]; do
      case "$1" in
        -X|--method) metodo="$2"; shift 2 ;;
        --jq|-q) jq_expr="$2"; shift 2 ;;
        --input) input="$2"; shift 2 ;;
        -f|-F|--raw-field|--field) campos+=("$2"); shift 2 ;;
        -*) shift ;;
        *) ruta="$1"; shift ;;
      esac
    done
    responder() { if [[ -n "$jq_expr" ]]; then jq -r "$jq_expr" <<<"$1"; else printf '%s\n' "$1"; fi; }
    if [[ "$ruta" =~ ^repos/([^/]+)/([^/]+)$ ]]; then
      [[ -e "$E/creado" ]] || { echo "gh: Not Found (HTTP 404)" >&2; exit 1; }
      if [[ "$metodo" == GET ]]; then
        responder "$(jq -n --arg n "${BASH_REMATCH[1]}/${BASH_REMATCH[2]}" --argjson p "$(cat "$E/private")" \
          --arg d "$(cat "$E/default")" '{full_name:$n, private:$p, default_branch:$d}')"; exit 0
      fi
      if [[ "$metodo" == PATCH ]]; then
        for c in "${campos[@]}"; do
          if [[ "$c" == default_branch=* ]]; then
            [[ -e "$E/ref-${c#default_branch=}" ]] || { echo "gh: Validation Failed (HTTP 422)" >&2; exit 1; }
            [[ -n "${STUB_DEFAULT_FIJO:-}" ]] || echo "${c#default_branch=}" > "$E/default"
          fi
        done
        responder '{}'; exit 0
      fi
    fi
    if [[ "$ruta" =~ ^repos/[^/]+/[^/]+/git/ref/heads/(.+)$ ]]; then
      [[ -e "$E/ref-${BASH_REMATCH[1]}" ]] || { echo "gh: Not Found (HTTP 404)" >&2; exit 1; }
      responder '{"object":{"sha":"0123456789abcdef0123456789abcdef01234567"}}'; exit 0
    fi
    if [[ "$ruta" =~ ^repos/[^/]+/[^/]+/git/refs$ && "$metodo" == POST ]]; then
      for c in "${campos[@]}"; do [[ "$c" == ref=refs/heads/* ]] && touch "$E/ref-${c#ref=refs/heads/}"; done
      responder '{}'; exit 0
    fi
    if [[ "$ruta" =~ ^repos/[^/]+/[^/]+/contents/(.+)$ && "$metodo" == PUT ]]; then
      destino="${BASH_REMATCH[1]}"
      jq -e '.message == "ci: plantilla mínima de workflows (repo-nuevo)" and .branch == "develop"
        and (.content | type == "string" and length > 0 and (contains("\n") | not))' "$input" >/dev/null \
        || { echo "gh: Validation Failed (HTTP 422)" >&2; exit 1; }
      echo "contents $destino branch=$(jq -r .branch "$input")" >> "$STUB_LOG"
      jq -r .content "$input" > "$E/subido-${destino##*/}"
      n=$(( $(cat "$E/subidos" 2>/dev/null || echo 0) + 1 )); echo "$n" > "$E/subidos"
      responder '{}'; exit 0
    fi
    if [[ "$ruta" =~ ^repos/[^/]+/[^/]+/actions/workflows$ ]]; then
      n="$(cat "$E/subidos" 2>/dev/null || echo 0)"
      i=$(( $(cat "$E/wf-intentos" 2>/dev/null || echo 0) + 1 )); echo "$i" > "$E/wf-intentos"
      [[ -n "${STUB_WF_REGISTRA_EN:-}" && "$i" -lt "$STUB_WF_REGISTRA_EN" ]] && n=0
      [[ "${STUB_WF_NO_REGISTRA:-0}" == 1 ]] && n=0
      if [[ "${STUB_WF_BASURA:-0}" == 1 ]]; then responder '{"total_count":"x"}'; exit 0; fi
      responder "{\"total_count\":$n,\"workflows\":[]}"; exit 0
    fi
    echo "stub gh: ruta no simulada: $metodo $ruta" >&2; exit 1 ;;
esac
echo "stub gh: subcomando no simulado: $*" >&2; exit 1
STUB
}

preparar_entorno() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"
  export STUB_ESTADO="$BATS_TEST_TMPDIR/estado"; mkdir -p "$STUB_ESTADO"
  export STRIX_GUARD_ALLOWLIST_DIR="$BATS_TEST_TMPDIR/allowlist"; mkdir -p "$STRIX_GUARD_ALLOWLIST_DIR"; chmod 700 "$STRIX_GUARD_ALLOWLIST_DIR"
  export REPO_NUEVO_ESPERA_SEG=30 REPO_NUEVO_INTERVALO_SEG=10
  unset GH_TOKEN GITHUB_TOKEN STUB_FALLAR STUB_PRIVADO STUB_SIN_TOKEN STUB_WF_NO_REGISTRA STUB_WF_BASURA STUB_VAR_GET \
    STUB_WF_REGISTRA_EN STUB_DEFAULT_FIJO REPO_NUEVO_GH_BIN REPO_NUEVO_GH_TIMEOUT
  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
  escribir_stub_gh "$B/gh"
  cat > "$B/sleep-stub" <<'EOF'
#!/usr/bin/env bash
echo "sleep $*" >> "$STUB_LOG"
EOF
  cat > "$B/git" <<'EOF'
#!/usr/bin/env bash
echo "git $*" >> "$STUB_LOG"
exit 1
EOF
  chmod +x "$B/gh" "$B/sleep-stub" "$B/git"
  export REPO_NUEVO_SLEEP_BIN="$B/sleep-stub"
  export PATH="$B:$PATH"
}

# crear_plantilla <dir> <archivo.yml>...: workflows mínimos en <dir>/.github/workflows
crear_plantilla() {
  local d="$1" f; shift
  mkdir -p "$d/.github/workflows"
  for f in "$@"; do printf 'name: %s\non: push\njobs: {}\n' "$f" > "$d/.github/workflows/$f"; done
}

# El stub corrió (precondición de toda comprobación negativa sobre el registro).
llamadas() { [ -f "$STUB_LOG" ] || { echo "el stub no dejó registro en $STUB_LOG"; return 1; }; }

# Ningún token de prueba aparece en los argumentos de gh (la parte antes de " | token=").
sin_tokens_en_argv() { llamadas && ! sed 's/ | token=.*$//' "$STUB_LOG" | grep -q 'tok-'; }
```

`tests/repo-nuevo.bats` — cabecera y tests de la Tarea 1 (las Tareas 2-4 **agregan** al final de este archivo):

```bash
#!/usr/bin/env bats
# repo-nuevo: crea un repo privado listo para el CI del Xeon (develop por defecto, RUNNER_CI=xeon,
# allowlist del operador vacía) sin mezclar cuentas, sin empujar a main y sin borrar nada nunca.
bats_require_minimum_version 1.5.0
load repo-nuevo-ayudante

setup() { preparar_entorno; }

# --- Tarea 1: argumentos, validación local y dry-run ------------------------------------

@test "uso: sin argumentos sale con 2 y no llama a gh" {
  run --separate-stderr "$REPO_NUEVO"
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"uso:"* ]]
  [ ! -e "$STUB_LOG" ]
}

@test "uso: un posicional de más sale con 2 sin llamar a gh" {
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo bar
  [ "$status" -eq 2 ]
  [ ! -e "$STUB_LOG" ]
}

@test "uso: una opción desconocida sale con 2 y recuerda que los secretos no van por argumento" {
  run --separate-stderr "$REPO_NUEVO" --token x muni-graneros foo
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"opción desconocida"* ]]
  [ ! -e "$STUB_LOG" ]
}

@test "uso: --plantilla sin valor sale con 2 (al final o sola)" {
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo --plantilla
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"--plantilla requiere un directorio"* ]]
  run --separate-stderr "$REPO_NUEVO" --plantilla
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"--plantilla requiere un directorio"* ]]
  [ ! -e "$STUB_LOG" ]
}

@test "uso: las opciones también valen después de los posicionales" {
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo --dry-run
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [[ "$output" == *"dry-run: no se llamó a gh"* ]]
  [ ! -e "$STUB_LOG" ]
}

@test "uso: -h imprime el uso por stdout y sale 0" {
  run --separate-stderr "$REPO_NUEVO" -h
  [ "$status" -eq 0 ]
  [[ "$output" == *"uso: repo-nuevo"* ]]
  [ ! -e "$STUB_LOG" ]
}

@test "entidad: solo muni-graneros o buguenocesar92 (muni-kit y otras se rechazan)" {
  for e in muni-kit kraftdo MUNI-GRANEROS hefesto "" "muni-graneros/x" " muni-graneros"; do
    run --separate-stderr "$REPO_NUEVO" "$e" foo
    [ "$status" -eq 2 ] || { echo "aceptó la entidad '$e'"; return 1; }
    [[ "$stderr" == *"entidad inválida"* ]] || { echo "sin motivo para '$e': $stderr"; return 1; }
  done
  [ ! -e "$STUB_LOG" ]
}

@test "nombre: la regex estricta rechaza mayúsculas, puntos, barras, guiones en bordes, saltos y >64" {
  largo="$(printf 'a%.0s' {1..65})"
  for n in Foo foo_bar foo- foo--bar foo.git ../x a/b "a b" "" "$largo" "foo
bar" "ñandu"; do
    run --separate-stderr "$REPO_NUEVO" muni-graneros "$n"
    [ "$status" -eq 2 ] || { echo "aceptó el nombre '$n'"; return 1; }
    [[ "$stderr" == *"nombre inválido"* ]] || { echo "sin motivo para '$n': $stderr"; return 1; }
  done
  run --separate-stderr "$REPO_NUEVO" muni-graneros -foo
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"opción desconocida"* ]]
  run --separate-stderr "$REPO_NUEVO" -- muni-graneros -foo
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"nombre inválido"* ]]
  [ ! -e "$STUB_LOG" ]
}

@test "nombre: acepta minúsculas, dígitos y guiones internos (64 caracteres justos)" {
  justo="$(printf 'a%.0s' {1..64})"
  for n in a x1 rrhh-v2 "$justo"; do
    run --separate-stderr "$REPO_NUEVO" --dry-run muni-graneros "$n"
    [ "$status" -eq 0 ] || { echo "rechazó '$n': $stderr"; return 1; }
  done
  [ ! -e "$STUB_LOG" ]
}

@test "dry-run: imprime los 8 pasos en orden, no llama a gh ni escribe la allowlist" {
  run --separate-stderr "$REPO_NUEVO" --dry-run muni-graneros rrhh-v2
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "${lines[0]}" = "[dry-run] 1. comprobar que muni-graneros/rrhh-v2 no existe" ]
  [ "${lines[1]}" = "[dry-run] 2. crear repo privado muni-graneros/rrhh-v2 (gh repo create --private --add-readme)" ]
  [ "${lines[2]}" = "[dry-run] 3. crear rama develop desde la rama inicial" ]
  [ "${lines[3]}" = "[dry-run] 4. dejar develop como rama por defecto" ]
  [ "${lines[4]}" = "[dry-run] 5. variable de repo RUNNER_CI=xeon" ]
  [ "${lines[5]}" = "[dry-run] 6. allowlist del operador vacía: $STRIX_GUARD_ALLOWLIST_DIR/rrhh-v2.toml" ]
  [ "${lines[6]}" = "[dry-run] 7. sin plantilla: no se sube ningún workflow" ]
  [ "${lines[7]}" = "[dry-run] 8. verificar que GitHub registra los workflows (espera máx. 30s)" ]
  [[ "$output" == *"dry-run: no se llamó a gh ni se escribió nada"* ]]
  [ ! -e "$STUB_LOG" ]
  [ ! -e "$STRIX_GUARD_ALLOWLIST_DIR/rrhh-v2.toml" ]
}

@test "dry-run con --plantilla: cuenta los workflows válidos y sigue sin llamar a gh" {
  crear_plantilla "$BATS_TEST_TMPDIR/pl" ci.yml cd.yaml
  echo 'no es workflow' > "$BATS_TEST_TMPDIR/pl/.github/workflows/LEEME.md"
  run --separate-stderr "$REPO_NUEVO" --dry-run --plantilla "$BATS_TEST_TMPDIR/pl" buguenocesar92 demo
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "${lines[0]}" = "[dry-run] 1. comprobar que buguenocesar92/demo no existe" ]
  [ "${lines[6]}" = "[dry-run] 7. subir plantilla a develop: 2 workflow(s)" ]
  [ ! -e "$STUB_LOG" ]
}

@test "plantilla: inexistente, sin workflows, con enlace simbólico o nombre raro sale con 2 sin llamar a gh" {
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/no-hay" muni-graneros foo
  [ "$status" -eq 2 ]; [[ "$stderr" == *"plantilla: no existe el directorio"* ]]
  mkdir -p "$BATS_TEST_TMPDIR/vacia/.github/workflows"
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/vacia" muni-graneros foo
  [ "$status" -eq 2 ]; [[ "$stderr" == *"plantilla sin workflows"* ]]
  crear_plantilla "$BATS_TEST_TMPDIR/enl" ci.yml
  ln -s /etc/hostname "$BATS_TEST_TMPDIR/enl/.github/workflows/x.yml"
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/enl" muni-graneros foo
  [ "$status" -eq 2 ]; [[ "$stderr" == *"enlace simbólico no permitido"* ]]
  mkdir -p "$BATS_TEST_TMPDIR/dirwf/.github"; ln -s /etc "$BATS_TEST_TMPDIR/dirwf/.github/workflows"
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/dirwf" muni-graneros foo
  [ "$status" -eq 2 ]; [[ "$stderr" == *"enlace simbólico no permitido"* ]]
  crear_plantilla "$BATS_TEST_TMPDIR/real" ci.yml
  mkdir -p "$BATS_TEST_TMPDIR/gh-enl"; ln -s "$BATS_TEST_TMPDIR/real/.github" "$BATS_TEST_TMPDIR/gh-enl/.github"
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/gh-enl" muni-graneros foo
  [ "$status" -eq 2 ]; [[ "$stderr" == *"enlace simbólico no permitido"* ]]
  ln -s "$BATS_TEST_TMPDIR/real" "$BATS_TEST_TMPDIR/pl-enl"
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/pl-enl" muni-graneros foo
  [ "$status" -eq 2 ]; [[ "$stderr" == *"enlace simbólico no permitido"* ]]
  crear_plantilla "$BATS_TEST_TMPDIR/ilegible" ci.yml
  chmod 000 "$BATS_TEST_TMPDIR/ilegible/.github/workflows/ci.yml"
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/ilegible" muni-graneros foo
  chmod 600 "$BATS_TEST_TMPDIR/ilegible/.github/workflows/ci.yml"
  [ "$status" -eq 2 ]; [[ "$stderr" == *"no se puede leer"* ]]
  crear_plantilla "$BATS_TEST_TMPDIR/raro" ci.yml
  printf 'on: push\n' > "$BATS_TEST_TMPDIR/raro/.github/workflows/a b.yml"
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/raro" muni-graneros foo
  [ "$status" -eq 2 ]; [[ "$stderr" == *"nombre de workflow inválido"* ]]
  crear_plantilla "$BATS_TEST_TMPDIR/subdir" ci.yml
  mkdir "$BATS_TEST_TMPDIR/subdir/.github/workflows/x.yml"
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/subdir" muni-graneros foo
  [ "$status" -eq 2 ]; [[ "$stderr" == *"no es un archivo regular"* ]]
  [ ! -e "$STUB_LOG" ]
}

@test "plantilla: un workflow de más de 512 KiB se rechaza con 2" {
  crear_plantilla "$BATS_TEST_TMPDIR/gr" ci.yml
  head -c 524289 /dev/zero | tr '\0' 'a' > "$BATS_TEST_TMPDIR/gr/.github/workflows/grande.yml"
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/gr" muni-graneros foo
  [ "$status" -eq 2 ]; [[ "$stderr" == *"workflow demasiado grande"* ]]
  [ ! -e "$STUB_LOG" ]
}

@test "allowlist: si ya existe <nombre>.toml (se indexa por basename, puede ser de otra entidad) sale con 5 sin tocar nada" {
  printf '[extend]\nuseDefault = true\n' > "$STRIX_GUARD_ALLOWLIST_DIR/web-graneros.toml"
  antes="$(sha256sum < "$STRIX_GUARD_ALLOWLIST_DIR/web-graneros.toml")"
  run --separate-stderr "$REPO_NUEVO" buguenocesar92 web-graneros
  [ "$status" -eq 5 ]
  [[ "$stderr" == *"la allowlist del operador ya existe"* ]]
  [ "$(sha256sum < "$STRIX_GUARD_ALLOWLIST_DIR/web-graneros.toml")" = "$antes" ]
  [ ! -e "$STUB_LOG" ]
}

@test "allowlist: un enlace roto <nombre>.toml cuenta como existente (5, sin tocar nada)" {
  ln -s "$BATS_TEST_TMPDIR/no-hay.toml" "$STRIX_GUARD_ALLOWLIST_DIR/foo.toml"
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 5 ]
  [ -L "$STRIX_GUARD_ALLOWLIST_DIR/foo.toml" ]
  [ ! -e "$STUB_LOG" ]
}

@test "allowlist: un directorio de allowlists no escribible sale con 1 sin llamar a gh" {
  chmod 500 "$STRIX_GUARD_ALLOWLIST_DIR"
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  chmod 700 "$STRIX_GUARD_ALLOWLIST_DIR"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"directorio de allowlists"* ]]
  [ ! -e "$STUB_LOG" ]
}

@test "allowlist: sin el directorio de allowlists sale con 1 sin llamar a gh" {
  export STRIX_GUARD_ALLOWLIST_DIR="$BATS_TEST_TMPDIR/no-existe"
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"directorio de allowlists"* ]]
  [ ! -e "$STUB_LOG" ]
}

@test "variables: espera o intervalo no numéricos o fuera de rango salen con 2" {
  REPO_NUEVO_ESPERA_SEG=abc run --separate-stderr "$REPO_NUEVO" --dry-run muni-graneros foo
  [ "$status" -eq 2 ]
  REPO_NUEVO_ESPERA_SEG=1801 run --separate-stderr "$REPO_NUEVO" --dry-run muni-graneros foo
  [ "$status" -eq 2 ]
  REPO_NUEVO_INTERVALO_SEG=0 run --separate-stderr "$REPO_NUEVO" --dry-run muni-graneros foo
  [ "$status" -eq 2 ]
  REPO_NUEVO_INTERVALO_SEG=61 run --separate-stderr "$REPO_NUEVO" --dry-run muni-graneros foo
  [ "$status" -eq 2 ]
  REPO_NUEVO_GH_TIMEOUT=0 run --separate-stderr "$REPO_NUEVO" --dry-run muni-graneros foo
  [ "$status" -eq 2 ]
  REPO_NUEVO_GH_TIMEOUT=601 run --separate-stderr "$REPO_NUEVO" --dry-run muni-graneros foo
  [ "$status" -eq 2 ]
  [ ! -e "$STUB_LOG" ]
}
```

Rojo (antes de crear `repo-nuevo`):
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh repo-nuevo 1 --rojo 'bats tests/repo-nuevo.bats'`
→ falla porque `repo-nuevo` no existe (sale 0 con `--rojo`).

Verde:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh repo-nuevo 1 'bats tests/repo-nuevo.bats && shellcheck -x repo-nuevo tests/repo-nuevo-ayudante.bash'`
→ todos `ok`, exit 0.

Criterios: todos los tests de la Tarea 1 en verde; `shellcheck -x` limpio (cada `disable` con motivo en la misma
línea); commit `feat(repo-nuevo): validación estricta y dry-run` con `git commit --only -- repo-nuevo
tests/repo-nuevo-ayudante.bash tests/repo-nuevo.bats .superpowers/minimax/repo-nuevo/linea-base-rojos.txt`.

## Tarea 2 — token por cuenta, existencia, creación privada y develop por defecto

Archivos: `repo-nuevo`, `tests/repo-nuevo.bats` (agregar al final).

Alcance: pasos 1-4 del contrato (C1-C9), `HECHO`, `fallar` con el informe. Si en esta tarea los pasos 5-8 aún no
existen, el script termina 0 tras el paso 4; los tests de abajo siguen valiendo cuando se agreguen (el stub los
simula todos en éxito).

**Tests** (agregar):

```bash
# --- Tarea 2: token por cuenta, existencia, creación privada, develop por defecto -------

@test "camino feliz muni: privado, develop desde main y por defecto, todo con el token de muni-graneros" {
  run --separate-stderr "$REPO_NUEVO" muni-graneros rrhh-v2
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  llamadas
  grep -qxF 'gh auth token --user muni-graneros | token=<sin>' "$STUB_LOG"
  grep -qxF 'gh api repos/muni-graneros/rrhh-v2 --jq .full_name | token=tok-muni-graneros' "$STUB_LOG"
  grep -qxF 'gh repo create muni-graneros/rrhh-v2 --private --add-readme | token=tok-muni-graneros' "$STUB_LOG"
  grep -qxF 'gh api repos/muni-graneros/rrhh-v2 --jq .private | token=tok-muni-graneros' "$STUB_LOG"
  grep -qxF 'gh api repos/muni-graneros/rrhh-v2/git/ref/heads/main --jq .object.sha | token=tok-muni-graneros' "$STUB_LOG"
  grep -qxF 'gh api -X POST repos/muni-graneros/rrhh-v2/git/refs -f ref=refs/heads/develop -f sha=0123456789abcdef0123456789abcdef01234567 | token=tok-muni-graneros' "$STUB_LOG"
  grep -qxF 'gh api -X PATCH repos/muni-graneros/rrhh-v2 -f default_branch=develop | token=tok-muni-graneros' "$STUB_LOG"
  [ "$(grep -cxF 'gh api repos/muni-graneros/rrhh-v2 --jq .default_branch | token=tok-muni-graneros' "$STUB_LOG")" -eq 2 ]
  [ "$(cat "$STUB_ESTADO/default")" = develop ]
  [ -z "$(grep '^gh ' "$STUB_LOG" | grep -v '^gh auth token' | grep -v ' | token=tok-muni-graneros$' || true)" ]
  run ! grep -q 'buguenocesar92' "$STUB_LOG"
  sin_tokens_en_argv
}

@test "camino feliz personal: todo va a buguenocesar92 con su token, nada de muni-graneros" {
  run --separate-stderr "$REPO_NUEVO" buguenocesar92 demo
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  llamadas
  grep -qxF 'gh auth token --user buguenocesar92 | token=<sin>' "$STUB_LOG"
  grep -qxF 'gh repo create buguenocesar92/demo --private --add-readme | token=tok-buguenocesar92' "$STUB_LOG"
  [ -z "$(grep '^gh ' "$STUB_LOG" | grep -v '^gh auth token' | grep -v ' | token=tok-buguenocesar92$' || true)" ]
  run ! grep -q 'muni-graneros' "$STUB_LOG"
}

@test "token: un GH_TOKEN o GITHUB_TOKEN heredado de otra cuenta no se usa ni para pedir el token" {
  export GH_TOKEN=tok-intruso GITHUB_TOKEN=tok-intruso2
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  llamadas
  grep -qxF 'gh auth token --user muni-graneros | token=<sin>' "$STUB_LOG"
  run ! grep -q 'intruso' "$STUB_LOG"
}

@test "token: ningún token aparece en argv de gh ni en la salida del script" {
  run "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  sin_tokens_en_argv
  [[ "$output" != *tok-* ]]
}

@test "nunca gh auth switch, nunca borra repos, nunca git (ni con un fallo a mitad)" {
  export STUB_FALLAR='-X PATCH'
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 1 ]
  llamadas
  run ! grep -qE '^gh auth switch|repo delete|-X DELETE|^git ' "$STUB_LOG"
}

@test "sin token para la cuenta sale con 1 y no crea nada" {
  export STUB_SIN_TOKEN=muni-graneros
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"sin token de gh para muni-graneros"* ]]
  llamadas
  run ! grep -q 'repo create' "$STUB_LOG"
}

@test "ya existe: sale con 3 sin crear, sin ramas, sin variables y sin allowlist" {
  touch "$STUB_ESTADO/creado" "$STUB_ESTADO/ref-main"
  echo true > "$STUB_ESTADO/private"; echo main > "$STUB_ESTADO/default"
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 3 ]
  [[ "$stderr" == *"muni-graneros/foo ya existe; no se tocó nada"* ]]
  [ -z "$output" ]
  llamadas
  run ! grep -qE 'repo create|-X POST|-X PATCH|-X PUT|variable set' "$STUB_LOG"
  [ ! -e "$STRIX_GUARD_ALLOWLIST_DIR/foo.toml" ]
}

@test "existencia no concluyente (error distinto de 404) sale con 1 sin crear nada" {
  export STUB_FALLAR='^api repos/muni-graneros/foo --jq \.full_name$'
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"no se pudo comprobar si muni-graneros/foo existe"* ]]
  llamadas
  run ! grep -q 'repo create' "$STUB_LOG"
}

@test "segunda corrida: la primera crea, la segunda sale con 3 y no repite la creación" {
  run "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  rm -f "$STRIX_GUARD_ALLOWLIST_DIR/foo.toml"   # para que la 2.ª corrida llegue hasta GitHub
  run "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 3 ]
  [ "$(grep -c 'repo create' "$STUB_LOG")" -eq 1 ]
}

@test "repo que queda público: sale con 1, lo grita y no sigue (ni develop, ni PATCH, ni borrado)" {
  export STUB_PRIVADO=false
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"NO es privado"* ]]
  [[ "$stderr" == *"Quedó hecho (no se borró nada):"* ]]
  llamadas
  run ! grep -qE 'git/refs|-X PATCH|repo delete|-X DELETE' "$STUB_LOG"
}

@test "error al verificar si es privado (gh falla) no aborta en silencio: informe y exit 1" {
  export STUB_FALLAR='--jq \.private$'
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"NO es privado o no se pudo verificar"* ]]
  [[ "$stderr" == *"Quedó hecho (no se borró nada):"* ]]
  [[ "$stderr" == *"Falta:"* ]]
}

@test "rama por defecto que no queda en develop es fallo a mitad (C9 se verifica de verdad)" {
  export STUB_DEFAULT_FIJO=1   # el PATCH responde bien pero GitHub deja main por defecto
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"la rama por defecto no quedó en develop"* ]]
  [[ "$stderr" == *"  - rama develop creada desde main"* ]]
  [[ "$stderr" != *"  - rama por defecto: develop"* ]]
  llamadas
  run ! grep -q 'variable set' "$STUB_LOG"
}

@test "REPO_NUEVO_GH_BIN: el script usa el binario indicado aunque no haya gh en el PATH" {
  mkdir -p "$BATS_TEST_TMPDIR/otro"
  mv "$BATS_TEST_TMPDIR/bin/gh" "$BATS_TEST_TMPDIR/otro/gh-propio"
  # el gh del PATH queda como trampa: si el script lo usa, se nota (y nunca llega al gh real de /usr/bin)
  printf '#!/usr/bin/env bash\necho "gh-del-path $*" >> "$STUB_LOG"\nexit 99\n' > "$BATS_TEST_TMPDIR/bin/gh"
  chmod +x "$BATS_TEST_TMPDIR/bin/gh"
  export REPO_NUEVO_GH_BIN="$BATS_TEST_TMPDIR/otro/gh-propio"
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  grep -qxF 'gh repo create muni-graneros/foo --private --add-readme | token=tok-muni-graneros' "$STUB_LOG"
  run ! grep -q '^gh-del-path' "$STUB_LOG"
}

@test "falla al crear develop: informa lo hecho y lo que falta, exit 1, sin borrar" {
  export STUB_FALLAR='git/refs'
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"Quedó hecho (no se borró nada):"* ]]
  [[ "$stderr" == *"  - repo privado creado: muni-graneros/foo"* ]]
  [[ "$stderr" == *"Falta:"* ]]
  [[ "$stderr" == *"  - 3. crear rama develop desde la rama inicial"* ]]
  [[ "$stderr" == *"  - 4. dejar develop como rama por defecto"* ]]
  [[ "$stderr" == *"  - 8. verificar que GitHub registra los workflows (espera máx. 30s)"* ]]
  llamadas
  run ! grep -qE 'repo delete|-X DELETE|-X PATCH' "$STUB_LOG"
}

@test "falla al fijar develop por defecto: lo hecho incluye develop creada desde main" {
  export STUB_FALLAR='-X PATCH'
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"  - rama develop creada desde main"* ]]
  [[ "$stderr" == *"  - 4. dejar develop como rama por defecto"* ]]
  [[ "$stderr" != *"  - rama por defecto: develop"* ]]
}
```

Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh repo-nuevo 2 --rojo 'bats --filter "camino feliz muni" tests/repo-nuevo.bats'`
(antes de implementar los pasos 1-4). Verde:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh repo-nuevo 2 'bats tests/repo-nuevo.bats && shellcheck -x repo-nuevo tests/repo-nuevo-ayudante.bash'`
→ exit 0.

Criterios: tests de las Tareas 1-2 en verde; commit `feat(repo-nuevo): crea el repo privado con develop por
defecto y token por cuenta` (`git commit --only -- repo-nuevo tests/repo-nuevo.bats`).

## Tarea 3 — RUNNER_CI=xeon y allowlist del operador vacía

Archivos: `repo-nuevo`, `tests/repo-nuevo.bats` (agregar).

Alcance: pasos 5-6 (C10, C11, escritura atómica de la allowlist) y las dos líneas finales (`listo:` y
`siguiente paso`). Hasta que la Tarea 4 implemente el paso 8, la línea `listo:` lleva `workflows 0`.

**Tests** (agregar):

```bash
# --- Tarea 3: RUNNER_CI y allowlist del operador ----------------------------------------

@test "RUNNER_CI=xeon se fija con el token de la cuenta y se verifica" {
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  grep -qxF 'gh variable set RUNNER_CI --body xeon -R muni-graneros/foo | token=tok-muni-graneros' "$STUB_LOG"
  grep -qxF 'gh variable get RUNNER_CI -R muni-graneros/foo | token=tok-muni-graneros' "$STUB_LOG"
  [ "$(cat "$STUB_ESTADO/var-RUNNER_CI")" = xeon ]
}

@test "RUNNER_CI que no queda en xeon es fallo a mitad y no escribe la allowlist" {
  export STUB_VAR_GET=ubuntu
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"RUNNER_CI no quedó en xeon"* ]]
  [ ! -e "$STRIX_GUARD_ALLOWLIST_DIR/foo.toml" ]
}

@test "falla RUNNER_CI: exit 1, informa develop hecho y que faltan variable y allowlist" {
  export STUB_FALLAR='^variable set'
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"  - rama por defecto: develop"* ]]
  [[ "$stderr" == *"  - 5. variable de repo RUNNER_CI=xeon"* ]]
  [[ "$stderr" == *"  - 6. allowlist del operador vacía: $STRIX_GUARD_ALLOWLIST_DIR/foo.toml"* ]]
  [ ! -e "$STRIX_GUARD_ALLOWLIST_DIR/foo.toml" ]
  llamadas
  run ! grep -qE 'repo delete|-X DELETE' "$STUB_LOG"
}

@test "allowlist vacía: [extend] useDefault, sin bloque [allowlist] ni criterios, 600, sin temporales" {
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  f="$STRIX_GUARD_ALLOWLIST_DIR/foo.toml"
  [ -f "$f" ] && [ ! -L "$f" ]
  [ "$(stat -c %a "$f")" = 600 ]
  grep -qx '\[extend\]' "$f"
  grep -qx 'useDefault = true' "$f"
  grep -q '^# Allowlist del OPERADOR para muni-graneros/foo ' "$f"
  run ! grep -qE '^[[:space:]]*\[+allowlists?\]+' "$f"
  run ! grep -qE '^[[:space:]]*(paths|regexes|stopwords|commits)[[:space:]]*=' "$f"
  [ -z "$(find "$STRIX_GUARD_ALLOWLIST_DIR" -name '.repo-nuevo.*')" ]
  [[ "$output" == *"allowlist del operador: $f"* ]]
}

@test "allowlist vacía: gitleaks real la carga y sigue detectando con las reglas internas" {
  command -v gitleaks >/dev/null || { echo "falta gitleaks en el PATH (el Xeon tiene 8.30.1)"; return 1; }
  run "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  vacio="$BATS_TEST_TMPDIR/vacio"; mkdir -p "$vacio"
  run gitleaks detect --no-git --source "$vacio" --no-banner -l error --redact \
    --config "$STRIX_GUARD_ALLOWLIST_DIR/foo.toml" --exit-code 2
  [ "$status" -eq 0 ] || { echo "gitleaks no carga la allowlist: $output"; return 1; }
  src="$BATS_TEST_TMPDIR/src"; mkdir -p "$src"
  # token sintético armado en dos partes para que este archivo no contenga un patrón detectable
  printf 'token = "%s%s"\n' 'ghp_' 'aB3dE5fG7hJ9kL1mN3pQ5rS7tU9vW1xY3zA5' > "$src/x.txt"
  run gitleaks detect --no-git --source "$src" --no-banner -l error --redact \
    --config "$STRIX_GUARD_ALLOWLIST_DIR/foo.toml" --exit-code 2
  [ "$status" -eq 2 ]
}

@test "final: resume lo hecho y avisa de CI_REPOS en el config del despachador de su entidad" {
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [[ "$output" == *"listo: muni-graneros/foo privado · develop por defecto · RUNNER_CI=xeon · allowlist $STRIX_GUARD_ALLOWLIST_DIR/foo.toml · workflows 0"* ]]
  [[ "$output" == *"agregar foo a CI_REPOS en ~/Dev/scripts/ci-xeon/config.sh"* ]]
  export STUB_ESTADO="$BATS_TEST_TMPDIR/estado-bar"; mkdir -p "$STUB_ESTADO"   # repo simulado nuevo
  run --separate-stderr "$REPO_NUEVO" buguenocesar92 bar
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [[ "$output" == *"agregar bar a CI_REPOS en ~/Dev/scripts/ci-xeon-personal/config.sh"* ]]
}
```

Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh repo-nuevo 3 --rojo 'bats --filter "RUNNER_CI=xeon se fija" tests/repo-nuevo.bats'`.
Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh repo-nuevo 3 'bats tests/repo-nuevo.bats && shellcheck -x repo-nuevo tests/repo-nuevo-ayudante.bash'` → exit 0.

Criterios: tests de las Tareas 1-3 en verde; el test de gitleaks corre con el gitleaks real del PATH (8.30.1),
sin `skip`; commit `feat(repo-nuevo): RUNNER_CI=xeon y allowlist del operador vacía` (`git commit --only --
repo-nuevo tests/repo-nuevo.bats`).

## Tarea 4 — plantilla a develop y registro de workflows acotado

Archivos: `repo-nuevo`, `tests/repo-nuevo.bats` (agregar).

Alcance: pasos 7-8 (C12, C13), espera acotada con `REPO_NUEVO_SLEEP_BIN`, salida 4.

**Tests** (agregar):

```bash
# --- Tarea 4: plantilla a develop y registro de workflows --------------------------------

@test "sin plantilla: consulta una vez, informa 'sin workflows' y sale 0 sin esperar ni subir nada" {
  run --separate-stderr "$REPO_NUEVO" muni-graneros foo
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(grep -cxF 'gh api repos/muni-graneros/foo/actions/workflows --jq .total_count | token=tok-muni-graneros' "$STUB_LOG")" -eq 1 ]
  run ! grep -q '^sleep ' "$STUB_LOG"
  run ! grep -q 'contents/' "$STUB_LOG"
  [[ "$output" == *"workflows registrados: 0"* ]]
  [[ "$output" == *"sin workflows"* ]]
}

@test "con plantilla: sube cada workflow a develop (nunca a main) y verifica que GitHub los registra" {
  crear_plantilla "$BATS_TEST_TMPDIR/pl" ci.yml cd.yaml
  echo 'no es workflow' > "$BATS_TEST_TMPDIR/pl/README.md"
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/pl" muni-graneros foo
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  grep -qxF 'contents .github/workflows/ci.yml branch=develop' "$STUB_LOG"
  grep -qxF 'contents .github/workflows/cd.yaml branch=develop' "$STUB_LOG"
  [ "$(grep -c '^contents ' "$STUB_LOG")" -eq 2 ]
  run ! grep -q 'branch=main' "$STUB_LOG"
  run ! grep -q 'README.md' "$STUB_LOG"
  run ! grep -q '^sleep ' "$STUB_LOG"
  [[ "$output" == *"workflows registrados: 2"* ]]
  [[ "$output" == *"· workflows 2"* ]]
  [[ "$output" != *"{}"* ]]
}

@test "registro tardío: 0 en las dos primeras consultas y 2 en la tercera da 0 tras 2 esperas" {
  crear_plantilla "$BATS_TEST_TMPDIR/pl" ci.yml cd.yml
  export STUB_WF_REGISTRA_EN=3
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/pl" muni-graneros foo
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(grep -c 'actions/workflows' "$STUB_LOG")" -eq 3 ]
  [ "$(grep -c '^sleep 10$' "$STUB_LOG")" -eq 2 ]
  [[ "$output" == *"workflows registrados: 2"* ]]
}

@test "error de gh al consultar actions/workflows cuenta como 0: reintenta y da 4 con informe" {
  crear_plantilla "$BATS_TEST_TMPDIR/pl" ci.yml
  export STUB_FALLAR='actions/workflows'
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/pl" muni-graneros foo
  [ "$status" -eq 4 ]
  [ "$(grep -c 'actions/workflows' "$STUB_LOG")" -eq 4 ]
  [[ "$stderr" == *"Quedó hecho (no se borró nada):"* ]]
}

@test "con plantilla: el contenido subido es el del archivo (base64) y va por --input, nunca por argv" {
  crear_plantilla "$BATS_TEST_TMPDIR/pl" ci.yml
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/pl" muni-graneros foo
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(base64 -d < "$STUB_ESTADO/subido-ci.yml")" = "$(cat "$BATS_TEST_TMPDIR/pl/.github/workflows/ci.yml")" ]
  grep -q '^gh api -X PUT repos/muni-graneros/foo/contents/.github/workflows/ci.yml --input ' "$STUB_LOG"
  run ! grep -qF "$(base64 -w0 < "$BATS_TEST_TMPDIR/pl/.github/workflows/ci.yml")" "$STUB_LOG"
}

@test "workflows no registrados en el plazo: exit 4, reintenta acotado, informa lo hecho y no borra" {
  crear_plantilla "$BATS_TEST_TMPDIR/pl" ci.yml cd.yml
  export STUB_WF_NO_REGISTRA=1
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/pl" muni-graneros foo
  [ "$status" -eq 4 ]
  [[ "$stderr" == *"GitHub no registró los workflows en 30s (registrados 0 de 2)"* ]]
  [[ "$stderr" == *"  - plantilla subida a develop: 2 workflow(s)"* ]]
  [[ "$stderr" == *"  - 8. verificar que GitHub registra los workflows (espera máx. 30s)"* ]]
  [ "$(grep -c 'actions/workflows' "$STUB_LOG")" -eq 4 ]
  [ "$(grep -c '^sleep 10$' "$STUB_LOG")" -eq 3 ]
  run ! grep -qE 'repo delete|-X DELETE' "$STUB_LOG"
  [ -f "$STRIX_GUARD_ALLOWLIST_DIR/foo.toml" ]
}

@test "espera 0: una sola consulta y ningún sleep antes de dar 4" {
  crear_plantilla "$BATS_TEST_TMPDIR/pl" ci.yml
  export STUB_WF_NO_REGISTRA=1 REPO_NUEVO_ESPERA_SEG=0
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/pl" muni-graneros foo
  [ "$status" -eq 4 ]
  [ "$(grep -c 'actions/workflows' "$STUB_LOG")" -eq 1 ]
  run ! grep -q '^sleep ' "$STUB_LOG"
}

@test "respuesta no numérica de actions/workflows cuenta como no registrado (no da verde falso)" {
  crear_plantilla "$BATS_TEST_TMPDIR/pl" ci.yml
  export STUB_WF_BASURA=1
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/pl" muni-graneros foo
  [ "$status" -eq 4 ]
}

@test "falla al subir un workflow: exit 1 con informe; la allowlist ya quedó escrita y no se borra nada" {
  crear_plantilla "$BATS_TEST_TMPDIR/pl" ci.yml
  export STUB_FALLAR='-X PUT'
  run --separate-stderr "$REPO_NUEVO" --plantilla "$BATS_TEST_TMPDIR/pl" muni-graneros foo
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"  - allowlist del operador: $STRIX_GUARD_ALLOWLIST_DIR/foo.toml"* ]]
  [[ "$stderr" == *"  - 7. subir plantilla a develop: 1 workflow(s)"* ]]
  llamadas
  run ! grep -qE 'repo delete|-X DELETE' "$STUB_LOG"
}
```

Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh repo-nuevo 4 --rojo 'bats --filter "con plantilla: sube cada workflow" tests/repo-nuevo.bats'`.
Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh repo-nuevo 4 'bats tests/repo-nuevo.bats && shellcheck -x repo-nuevo tests/repo-nuevo-ayudante.bash'` → exit 0.

Criterios: tests de las Tareas 1-4 en verde; commit `feat(repo-nuevo): sube la plantilla a develop y verifica el
registro de workflows` (`git commit --only -- repo-nuevo tests/repo-nuevo.bats`).

## Verificación final

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh repo-nuevo final 'set -o pipefail; s="${TMPDIR:-/tmp}/rn-suite-$$.txt"; trap "rm -f \"$s\"" EXIT; bats tests/repo-nuevo.bats && shellcheck -x repo-nuevo tests/repo-nuevo-ayudante.bash && { ~/bin/carga-segura final-repo-nuevo -- bats tests/ > "$s" 2>&1 || true; } && grep -q "^1\.\." "$s" && { grep "^not ok" "$s" || true; } | sed -E "s/^not ok [0-9]+ //" | LC_ALL=C sort | diff - .superpowers/minimax/repo-nuevo/linea-base-rojos.txt && ~/bin/carga-segura rtf-repo-nuevo -- ./red-team-fuzzer . && ~/bin/carga-segura upd-repo-nuevo -- ./universal-pattern-detector --with-semgrep .'
```

(`grep -q "^1\.\."` exige que la suite completa haya corrido de verdad: sin el plan TAP, un `carga-segura` que no
arrancó daría «0 rojos» falso.) Línea base de los escáneres medida hoy sobre este worktree: `red-team-fuzzer .` → 0 y
`universal-pattern-detector --with-semgrep .` → 0. Salida esperada: exit 0 — la suite nueva en verde, `shellcheck`
limpio, la suite completa con **exactamente** los 3 rojos preexistentes de la línea base (ni uno nuevo), y los dos
escáneres sin hallazgo alto (salida 0). Un hallazgo alto en `repo-nuevo` se corrige; uno en archivos ajenos a este
carril se reporta sin tocarlos.

## Fuera de alcance

- Ejecutar el script contra GitHub real, crear repos, `gh` real, push, PR, merge, CI (orden del carril).
- Agregar el repo a `CI_REPOS` (`ci-xeon/config.sh:94`, `ci-xeon-personal/config.sh:101`) o tocar el entorno de
  systemd del despachador: solo se **avisa** en la salida.
- Agregar el repo a `strix-guard/repos.txt` (rotación del gate) o instalar los hooks de strix-guard en un clon.
- Crear una plantilla de workflows propia: no existe en el ecosistema y no se inventa (`--plantilla` la recibe).
- Protección de ramas, reglas de ruleset, Dependabot, secretos de Actions, colaboradores.
- Instalar `repo-nuevo` en `~/.local/bin` o en el PATH.
- Avisos por Telegram.
- Corregir los 3 rojos preexistentes de la suite ni el README de la allowlist (que aún describe gitleaks 8.18.4).
- muni-kit/Codelco: la entidad no se admite.

PLAN_LISTO
