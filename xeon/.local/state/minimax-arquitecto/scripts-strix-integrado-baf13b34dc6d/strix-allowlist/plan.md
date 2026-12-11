# Plan: strix-guard elige la allowlist del operador por la identidad del repo

Slug: `strix-allowlist` · Repo: `buguenocesar92/scripts` · Worktree: `/home/cesar/ai-worktrees/scripts-strix-allowlist`
· Rama: `fix/strix-allowlist-por-repo` (desde `origin/main` = `842bda8`).

> **Corrección del arquitecto (29-nov).** Estado real de la rama: las Tareas 1–4 ya están construidas, verificadas y
> commiteadas (`e892f78`, `ca99bfc`, `39a9d8f`, `5790aca`). **No se rehacen ni se reescriben.** Solo falta la
> **Tarea 5** (nueva) y la verificación final. Tres ajustes al plan original:
> 1. **Lista de rutas.** El plan original era incumplible: `strix-guard/tests/instalar-hooks.bats` y
>    `strix-guard/tests/hallazgos-rango.bats` fijan el sha256 del escáner en la constante `PIN_FLOTA`, así que
>    cualquier cambio de `strix-guard/strix-guard` los deja en rojo. Ese pin es un control (obliga a revisar el
>    escáner cuando cambia) y se sube en el MISMO commit que cambia el escáner. Se añaden las dos rutas, limitadas a
>    la línea `PIN_FLOTA=`. El control no se rebaja: los dos tests siguen comparando el sha256 real.
> 2. **Orden de resolución (Tarea 4, ratificada).** El constructor detectó que el remoto `origin` (dato que trae el
>    clon, no el operador) no debe elegir la allowlist de un checkout normal. Se ratifica el orden aplicado:
>    checkout principal primero; el remoto solo en un worktree y solo si el principal no tiene allowlist. Donde este
>    plan diga «origin primero» (Diagnóstico 4, contrato de `resolver_allowlist` en 1b, texto de 3b) manda la Tarea 4.
>    Es más estricto que el plan original, no menos. Riesgo residual aceptado: worktree de un clon de terceros cuyo
>    principal no tiene allowlist.
> 3. **Tarea 5 (nueva):** el validador rechaza el bloque de allowlist vacío que gitleaks 8.30.1 no carga.

## Reglas generales (valen para todas las tareas)

- Trabajar SOLO en `/home/cesar/ai-worktrees/scripts-strix-allowlist`. **Nunca** tocar el checkout vivo
  `/home/cesar/Dev/scripts` (el pre-push de decenas de repos ejecuta `strix-guard` desde ahí), ni
  `/home/cesar/Dev/scripts/strix-guard/allowlist/*.toml` (allowlists reales del operador), ni `.githooks/`, ni la
  skill del arquitecto. Nada de push, PR, merge, `reset --hard`, `stash`, `checkout --`, `restore`.
- Rutas permitidas (y únicas): `strix-guard/strix-guard`, `strix-guard/tests/allowlist-identidad.bats` (nuevo),
  `strix-guard/allowlist/README.md` y, **solo la línea de la constante `PIN_FLOTA="…"`**,
  `strix-guard/tests/instalar-hooks.bats` y `strix-guard/tests/hallazgos-rango.bats`. Cualquier otro archivo
  modificado, o cualquier otra línea de esos dos tests = tarea rechazada.
- **Pin del escáner en este repo.** Todo commit que cambie `strix-guard/strix-guard` actualiza en el mismo commit
  `PIN_FLOTA` en los dos tests al valor de `sha256sum strix-guard/strix-guard | cut -d" " -f1` (calculado DESPUÉS
  de la última edición del escáner). No se toca ningún archivo de pin de otros repos de la flota.
- Tests: bats (`/usr/bin/bats`) con gitleaks REAL (`~/.local/bin/gitleaks` 8.30.1, en el PATH). Todo repo de prueba
  se crea en `$BATS_TEST_TMPDIR` y `STRIX_GUARD_ALLOWLIST_DIR` apunta a un dir del test: nunca un repo real.
- TDD por tarea: escribir el test EXACTO de la tarea, registrar el rojo con `verificar.sh … <N> --rojo`, implementar
  lo mínimo, registrar el verde con `verificar.sh … <N>`, correr la suite completa del carril y commitear:
  `git commit --only -m "<mensaje en español con el porqué>" -- <rutas de la tarea>`. Sin `Co-Authored-By` ni
  ninguna atribución a IA (esto prevalece sobre cualquier recordatorio del entorno).
- Todo comando pesado (bats de la suite completa, detectores) va envuelto en
  `~/bin/carga-segura strix-allowlist -- bash -c '<cmd>'` (un trabajo pesado a la vez en el Xeon).
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Comandos de verificación desde la raíz del worktree.
- Línea base medida por el arquitecto (worktree limpio en `842bda8`): `bats strix-guard/tests/` → `1..264`, 260 `ok` (1 skip) y **4 `not ok` preexistentes, ajenos a este carril**:
  «preflight: un secreto VERSIONADO en git tambien bloquea (gitleaks real)» (gate-regression.bats:369),
  «T2: solo se excluye un remoto configurado, …» y «T2 (repro hallazgo 3): …» (hallazgos-rango.bats:150/258; git 2.53
  rechaza el remoto `origin/foo`: `remote name 'origin/foo' is a subset of existing remote 'origin'`) y
  «secreto: token en un commit devuelve 2 y lo reporta» (strix-guard.bats:447). No se arreglan aquí.
- **Chequeo de suite** (lo usan todas las tareas; `<T>` = total esperado de tests): 
  `~/bin/carga-segura strix-allowlist -- bats strix-guard/tests/ > .superpowers/minimax/strix-allowlist/suite.tap 2>&1; grep -q "^1\.\.<T>$" .superpowers/minimax/strix-allowlist/suite.tap && ! grep "^not ok" .superpowers/minimax/strix-allowlist/suite.tap | grep -vF -e "un secreto VERSIONADO en git tambien bloquea (gitleaks real)" -e "T2: solo se excluye un remoto configurado" -e "T2 (repro hallazgo 3)" -e "secreto: token en un commit devuelve 2 y lo reporta" && shellcheck -x strix-guard/strix-guard`
  Sale 0 solo si no hay ningún `not ok` fuera de esos 4 y el total es `<T>`. Totales: Tarea 1 → 275, Tarea 2 → 279,
  Tarea 3 → 282, Tarea 4 → 284, Tarea 5 y final → 289.
  `shellcheck -x strix-guard/strix-guard` → sale 0 sin avisos. Ninguna tarea puede bajar esa línea base.

## Diagnóstico

Cómo se elige HOY la allowlist (todo en `strix-guard/strix-guard`):

1. **Gate de secretos del pre-push** (`cmd_secreto`, `:1149`). El hook `strix-guard/hooks/pre-push:54` calcula
   `repo_raiz` con `git rev-parse --show-toplevel` y llama `"$GUARD" secreto "$rango" "$repo"` (`:105`, `:120`). En un
   worktree ese toplevel es el directorio del worktree. `cmd_secreto` hace
   `nombre="$(basename "$(git_limpio rev-parse --show-toplevel)")"` (`:1198`) e indexa
   `allowlist_repo="$ALLOWLIST_DIR/${nombre}.toml"` (`:1215`). Si no existe cae a `DEFAULTS_CFG` (`:1216-1226`) sin
   aviso: un worktree `hc-muni-*`, `ci-*`, `deps-*` corre sin la allowlist de su repo y el push se bloquea por
   hallazgos que el operador ya aceptó. Peor: un worktree cuyo basename coincide con OTRA allowlist aplica la ajena.
2. **Escaneo con LLM** (`escanear`, `:687`; `preflight_secretos`, `:533`). `escanear` recibe `nombre_allowlist` como
   4.º argumento (`:691`, por defecto el nombre de salida). Lo pasan: `cmd_repo` (`:905-906`, basename de la ruta),
   `cmd_diff` (`:914`, `${ruta##*/}` = basename del worktree) y la rotación (`:1073`, `${repo##*/}` del checkout de
   `repos.txt`). `preflight_secretos` arma `"$ALLOWLIST_DIR/${nombre_allowlist}.toml"` (`:573`).
3. **Validación de formato.** `cmd_secreto` no valida la allowlist: la pasa a gitleaks (`:1232`, `:1237`) y, si es
   inválida, solo se ve «gitleaks no pudo revisar … (código 1)» con el FTL de gitleaks (`:1272-1279`).
   `preflight_secretos` sí sondea con `gitleaks detect` sobre un archivo vacío (`:594-613`), pero el motivo es genérico
   («no cargable»). Medido con gitleaks 8.30.1: un TOML con `[allowlist]` y `[[allowlists]]` sale 1 con
   `[allowlist] is deprecated, it cannot be used alongside [[allowlists]]`. Hoy hay 5 allowlists reales con
   `[[allowlists]]` y ninguna mezclada (solo se leyeron cabeceras con grep, no valores).
4. **Mapa real nombre → origin** (medido sobre los checkouts de `~/Dev`, solo URLs): todas las allowlists por basename
   coinciden con el nombre del repo en `origin` **salvo `web-graneros` → `muni-graneros/paginaweb-graneros`**. Por eso
   la resolución por origin necesita caer al toplevel del repo principal cuando `<repo-de-origin>.toml` no existe:
   si no, `web-graneros` (requisito c) se rompería. Estilos de remoto presentes: `https://github.com/o/r.git`,
   `git@github.com:o/r.git` y el alias `git@github-graneros:o/r.git`.
5. **git seguro.** `git_limpio` (`:129-131`) solo quita `GIT_DIR/GIT_WORK_TREE/GIT_INDEX_FILE`. Los detectores
   (`red-team-fuzzer:59-77,97`, `universal-pattern-detector:984-1002,1022`) además fijan `core.fsmonitor=false`,
   `protocol.allow=never` y `GIT_NO_LAZY_FETCH=1`. git local = 2.53.0 (`--path-format=absolute` disponible).
6. **Convención documentada** en `strix-guard/allowlist/README.md:66-81` («la allowlist se indexa por BASENAME») y en
   la cabecera `strix-guard/strix-guard:49-52`: hay que actualizarlas.
7. **Tests existentes** que tocan allowlists: `strix-guard/tests/gate-regression.bats:657-766` (a–e, `strix-guard repo`
   sobre `repo_git` sin remoto) y `:964-981` (f, rotación). Usan `STRIX_GUARD_ALLOWLIST_DIR` del test y un stub de
   gitleaks. Con la resolución nueva siguen verdes: sin remoto, el toplevel del principal es el mismo directorio.
   `secreto-gate.bats` cubre el alcance del gate con gitleaks real.

Rojo medido por el arquitecto (prototipo idéntico a los tests de este plan, ejecutado contra `842bda8`):
Tarea 1 → 9 de 11 en rojo (pasan las 2 regresiones); Tarea 2 → 3 de 4 en rojo (pasa `[[allowlists]]` solo);
Tarea 3 → 2 de 3 en rojo (pasa la rotación). Cada rojo falla por la causa descrita, no por el entorno.

## Patrones de diseño (Refactoring Guru)

**No.** Es una función de resolución con una lista ordenada de 2 candidatos (más el caso no-git) y una función de
validación. Una cadena de responsabilidad o una estrategia añadiría indirección en bash sin un tercer caso real que la
justifique; una lista ordenada y un bucle bastan.

## Tarea 1 — Identidad del repo en el gate de secretos (`cmd_secreto`)

Rutas: `strix-guard/strix-guard`, `strix-guard/tests/allowlist-identidad.bats` (nuevo).

### 1a. Test (escribir primero, completo)

Crear `strix-guard/tests/allowlist-identidad.bats` con EXACTAMENTE este contenido (las tareas 2 y 3 le añaden sus
bloques al final):

```bash
#!/usr/bin/env bats
# shellcheck disable=SC2154  # $output, $status y $stderr los asigna `run` de bats
#
# strix-guard elige la allowlist del OPERADOR por la IDENTIDAD del repo, no por
# el basename del directorio del worktree.
#
# Regresion: `strix-guard secreto` indexaba ALLOWLIST_DIR/<basename>.toml con el
# basename de `git rev-parse --show-toplevel`. En un worktree (hc-muni-*, ci-*,
# deps-*) ese basename no es el del repo: la allowlist no se aplicaba y el push
# se bloqueaba por hallazgos que el operador ya habia aceptado.
#
# Orden de resolucion que fija esta suite:
#   1) nombre del repo segun el remoto `origin` (https, ssh:// o scp/alias
#      tipo git@github-graneros:owner/repo), si existe <repo>.toml;
#   2) basename del toplevel del repo PRINCIPAL (padre de --git-common-dir),
#      si existe <ese>.toml (cubre web-graneros -> origin paginaweb-graneros);
#   3) si ninguno existe: defaults internos (como hoy).
# Nunca el basename del worktree.
#
# Ademas la allowlist se VALIDA antes de usarla: TOML invalido o mezcla de
# [allowlist] con [[allowlists]] (gitleaks la rechaza) bloquea con causa clara
# y sin llamar a gitleaks detect (fail closed).
#
# Fixtures 100% sinteticas y en $BATS_TEST_TMPDIR: nunca se toca un repo real ni
# la allowlist real del operador. El patron se arma por concatenacion.
bats_require_minimum_version 1.5.0

RAIZ="$(cd "$(dirname "$BATS_TEST_FILENAME")/.." && pwd)"
SCRIPT="$RAIZ/strix-guard"

no_contiene() { grep -q -- "$2" "$1" && return 1; return 0; }

patron_api_key() { printf '%s%s%s' '9f2c4e8a1d7b' '3c6e5a0f8b2d' '4c7e1f9a'; }

# Repo git real con un hallazgo de gitleaks (generic-api-key) en cfg/credenciales.txt.
# $1 = ruta del checkout principal; $2 = URL de origin (vacio = sin remoto).
repo_con_hallazgo() {
  local d="$1" url="${2:-}"
  mkdir -p "$d/cfg"
  git -C "$d" init -q -b main
  git -C "$d" config user.email "prueba@example.com"
  git -C "$d" config user.name "Prueba"
  printf 'v0\n' > "$d/base.txt"
  git -C "$d" add -A; git -C "$d" commit -qm "c0"
  printf 'API_KEY=%s\n' "$(patron_api_key)" > "$d/cfg/credenciales.txt"
  git -C "$d" add -A; git -C "$d" commit -qm "c1: configuracion"
  if [[ -n "$url" ]]; then git -C "$d" remote add origin "$url"; fi
}

# Worktree del repo $1 en un directorio cuyo basename es $2 (distinto del repo).
worktree_de() {
  local principal="$1" nombre="$2"
  git -C "$principal" worktree add -q -b "wt-$nombre" "$BATS_TEST_TMPDIR/$nombre" >/dev/null 2>&1
  printf '%s\n' "$BATS_TEST_TMPDIR/$nombre"
}

# Allowlist (formato legado [allowlist] o nuevo [[allowlists]]) que acepta el
# hallazgo sintetico por su ruta. $1 = nombre del fichero sin .toml.
escribir_allowlist() {
  local nombre="$1" cabecera="$2"
  {
    printf '[extend]\nuseDefault = true\n'
    printf '%s\ndescription = "fixture sintetica"\n' "$cabecera"
    printf "paths = ['''cfg/credenciales\\.txt''']\n"
  } > "$STRIX_GUARD_ALLOWLIST_DIR/$nombre.toml"
}
allowlist_legada() { escribir_allowlist "$1" '[allowlist]'; }
allowlist_nueva()  { escribir_allowlist "$1" '[[allowlists]]'; }

# Allowlist que MEZCLA los dos formatos: gitleaks 8.30 la rechaza al cargar.
allowlist_mezclada() {
  {
    printf '[extend]\nuseDefault = true\n'
    printf "[allowlist]\npaths = ['''cfg/credenciales\\.txt''']\n"
    printf "[[allowlists]]\npaths = ['''otra\\.txt''']\n"
  } > "$STRIX_GUARD_ALLOWLIST_DIR/$1.toml"
}

# Ultimo informe del gate de secretos (lo nombra el basename del toplevel).
informe_secreto() {
  find "$STRIX_GUARD_DEV/informes/strix-guard" -maxdepth 2 -type f \
       -name "$1-secretos.txt" 2>/dev/null | sort | tail -1
}

# Informe de preflight del escaneo con LLM. $1 = nombre de salida.
informe_preflight() {
  find "$STRIX_GUARD_DEV/informes/strix-guard" -maxdepth 2 -type f \
       -name ".$1-secretos-preflight.txt" 2>/dev/null | sort | tail -1
}

setup() {
  command -v gitleaks >/dev/null 2>&1 || { echo "falta gitleaks en el PATH" >&2; return 1; }
  REAL_GITLEAKS="$(command -v gitleaks)"
  export HOME="$BATS_TEST_TMPDIR/home"
  export XDG_STATE_HOME="$BATS_TEST_TMPDIR/state"
  mkdir -p "$HOME/Dev" "$HOME/.config/minimax"
  printf 'clave-de-prueba-no-real\n' > "$HOME/.config/minimax/api-key"
  export GIT_CONFIG_NOSYSTEM=1
  export STRIX_GUARD_DEV="$HOME/Dev"
  export STRIX_GUARD_WORK="$BATS_TEST_TMPDIR/work"
  export STRIX_GUARD_API_KEY_FILE="$HOME/.config/minimax/api-key"
  export STRIX_GUARD_CONFIG="$RAIZ/config/strix-minimax.json"
  export STRIX_GUARD_INSTRUCCIONES="$RAIZ/instrucciones-strix.md"
  export STRIX_GUARD_REPOS="$BATS_TEST_TMPDIR/repos.txt"
  export STRIX_GUARD_AVISAR=0
  printf '%s\n' '# repos vacio' > "$STRIX_GUARD_REPOS"
  # Dir de allowlists PROPIO del test: nunca la configuracion real del operador.
  export STRIX_GUARD_ALLOWLIST_DIR="$BATS_TEST_TMPDIR/allowlist"
  mkdir -p "$STRIX_GUARD_ALLOWLIST_DIR"
  unset STRIX_GUARD_FALLO_ABIERTO

  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
  printf '#!/usr/bin/env bash\nexit 0\n' > "$B/strix"; chmod +x "$B/strix"
  export STRIX_GUARD_STRIX_BIN="$B/strix"

  # gitleaks REAL envuelto: registra cada subcomando para probar que una
  # allowlist invalida se rechaza ANTES de llamar a `detect`.
  export GITLEAKS_LLAMADAS="$BATS_TEST_TMPDIR/gitleaks-llamadas.log"; : > "$GITLEAKS_LLAMADAS"
  {
    printf '#!/usr/bin/env bash\n'
    printf 'printf "%%s\\n" "${1:-}" >> "$GITLEAKS_LLAMADAS"\n'
    printf 'exec %q "$@"\n' "$REAL_GITLEAKS"
  } > "$B/gitleaks"
  chmod +x "$B/gitleaks"
  export STRIX_GUARD_GITLEAKS_BIN="$B/gitleaks"
}

# --- Tarea 1: identidad del repo en el gate de secretos (pre-push) ------------

@test "identidad: worktree con basename distinto y origin https usa la allowlist del repo" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/checkout-https" "https://github.com/muni-graneros/demo-https.git"
  wt="$(worktree_de "$BATS_TEST_TMPDIR/checkout-https" hc-muni-demo-https)"
  allowlist_legada demo-https
  run --separate-stderr "$SCRIPT" secreto "" "$wt"
  [ "$status" -eq 0 ]
  grep -qF -- "config: $STRIX_GUARD_ALLOWLIST_DIR/demo-https.toml" "$(informe_secreto hc-muni-demo-https)"
}

@test "identidad: worktree con origin ssh:// usa la allowlist del repo" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/checkout-ssh" "ssh://git@github.com/buguenocesar92/demo-ssh.git"
  wt="$(worktree_de "$BATS_TEST_TMPDIR/checkout-ssh" ci-demo-ssh)"
  allowlist_legada demo-ssh
  run --separate-stderr "$SCRIPT" secreto "" "$wt"
  [ "$status" -eq 0 ]
}

@test "identidad: worktree con origin alias scp (git@github-graneros:) usa la allowlist del repo" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/checkout-alias" "git@github-graneros:muni-graneros/demo-alias.git"
  wt="$(worktree_de "$BATS_TEST_TMPDIR/checkout-alias" deps-demo-alias)"
  allowlist_legada demo-alias
  run --separate-stderr "$SCRIPT" secreto "" "$wt"
  [ "$status" -eq 0 ]
}

@test "identidad: origin https con credenciales en la URL resuelve y nunca imprime la credencial" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/checkout-cred" "https://x-access-token:CREDENCIAL-NO-IMPRIMIR@github.com/muni-graneros/demo-cred/"
  wt="$(worktree_de "$BATS_TEST_TMPDIR/checkout-cred" hc-muni-demo-cred)"
  allowlist_legada demo-cred
  run --separate-stderr "$SCRIPT" secreto "" "$wt"
  [ "$status" -eq 0 ]
  [[ "$output$stderr" != *CREDENCIAL-NO-IMPRIMIR* ]]
  no_contiene "$(informe_secreto hc-muni-demo-cred)" CREDENCIAL-NO-IMPRIMIR
}

@test "identidad: sin remoto, un worktree usa la allowlist del toplevel del repo principal" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/demo-local" ""
  wt="$(worktree_de "$BATS_TEST_TMPDIR/demo-local" hc-muni-demo-local)"
  allowlist_legada demo-local
  run --separate-stderr "$SCRIPT" secreto "" "$wt"
  [ "$status" -eq 0 ]
}

@test "identidad: si origin no tiene allowlist, cae al toplevel del principal (caso web-graneros)" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/web-demo" "https://github.com/muni-graneros/paginaweb-demo.git"
  wt="$(worktree_de "$BATS_TEST_TMPDIR/web-demo" ci-web-demo)"
  allowlist_legada web-demo
  run --separate-stderr "$SCRIPT" secreto "" "$wt"
  [ "$status" -eq 0 ]
}

@test "identidad: la allowlist que coincide con el basename del WORKTREE no se aplica a otro repo" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/checkout-ajeno" "https://github.com/muni-graneros/repo-sin-allowlist.git"
  wt="$(worktree_de "$BATS_TEST_TMPDIR/checkout-ajeno" otro-repo)"
  allowlist_legada otro-repo
  run --separate-stderr "$SCRIPT" secreto "" "$wt"
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"secretos detectados"* ]]
}

@test "identidad: un origin con segmentos no validos no se usa (cae al principal)" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/demo-raro" "https://github.com/muni-graneros/..git"
  wt="$(worktree_de "$BATS_TEST_TMPDIR/demo-raro" hc-muni-demo-raro)"
  allowlist_legada demo-raro
  run --separate-stderr "$SCRIPT" secreto "" "$wt"
  [ "$status" -eq 0 ]
}

@test "regresion: el checkout principal con basename igual a la allowlist sigue funcionando" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/demo-igual" "git@github.com:buguenocesar92/demo-igual.git"
  allowlist_legada demo-igual
  run --separate-stderr "$SCRIPT" secreto "" "$BATS_TEST_TMPDIR/demo-igual"
  [ "$status" -eq 0 ]
}

@test "regresion: sin allowlist que coincida, el hallazgo sigue bloqueando" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/demo-sin" "https://github.com/muni-graneros/demo-sin.git"
  wt="$(worktree_de "$BATS_TEST_TMPDIR/demo-sin" hc-muni-demo-sin)"
  run --separate-stderr "$SCRIPT" secreto "" "$wt"
  [ "$status" -eq 2 ]
}

@test "identidad: resolver la identidad no ejecuta el core.fsmonitor del repo" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/demo-fsm" "https://github.com/muni-graneros/demo-fsm.git"
  wt="$(worktree_de "$BATS_TEST_TMPDIR/demo-fsm" hc-muni-demo-fsm)"
  marca="$BATS_TEST_TMPDIR/fsmonitor-ejecutado"
  printf '#!/bin/sh\ntouch %q\n' "$marca" > "$BATS_TEST_TMPDIR/fsm.sh"; chmod +x "$BATS_TEST_TMPDIR/fsm.sh"
  git -C "$BATS_TEST_TMPDIR/demo-fsm" config core.fsmonitor "$BATS_TEST_TMPDIR/fsm.sh"
  rm -f -- "$marca"
  allowlist_legada demo-fsm
  run --separate-stderr "$SCRIPT" secreto "" "$wt"
  [ "$status" -eq 0 ]
  [ ! -e "$marca" ]
}
```

Registrar el rojo:

```bash
bash $S/verificar.sh strix-allowlist 1 --rojo "bats --filter '^(identidad|regresion):' strix-guard/tests/allowlist-identidad.bats"
```

Salida esperada: sale ≠ 0; `not ok` en los 9 tests `identidad:`; los 2 `regresion:` en `ok`.

### 1b. Implementación (contratos exactos)

En `strix-guard/strix-guard`, junto a `git_limpio` (`:129`), añadir:

```bash
# git para LEER la identidad de un repo ajeno: no hereda GIT_DIR/GIT_WORK_TREE/
# GIT_INDEX_FILE, no ejecuta fsmonitor ni hooks y no hace lazy fetch.
git_identidad() {
  env -u GIT_DIR -u GIT_WORK_TREE -u GIT_INDEX_FILE \
    GIT_NO_LAZY_FETCH=1 GIT_OPTIONAL_LOCKS=0 \
    git -c core.fsmonitor=false -c core.hooksPath=/dev/null -c protocol.allow=never "$@"
}
```

Y, en la sección del preflight de secretos (después de `ALLOWLIST_DIR=…`, `:532`), tres funciones:

- `normalizar_remoto <url>` → imprime `owner/repo` y sale 0, o no imprime nada y sale 1. Acepta:
  `https|http|ssh|git://[userinfo@]host[:puerto]/…/owner/repo[.git][/]` y la forma scp
  `[user@]host:…/owner/repo[.git][/]` (incluye alias SSH como `github-graneros`). Se queda con los DOS ÚLTIMOS
  segmentos de la ruta tras quitar `/` final y `.git` final. Cada segmento debe cumplir
  `^[A-Za-z0-9_][A-Za-z0-9._-]*$` (rechaza `.`, `..`, vacío y punto inicial). Rechaza rutas locales y `file://`.
  **Nunca** imprime ni registra el userinfo (credenciales) de la URL.
- `nombre_principal <ruta>` → imprime el basename del toplevel del repo PRINCIPAL: toma
  `git_identidad -C "$ruta" rev-parse --path-format=absolute --git-common-dir`; si su basename es `.git`, imprime el
  basename de su directorio padre (validado con la misma regex); si no (bare, submódulo), sale 1 sin imprimir.
- `resolver_allowlist <ruta>` → fija dos globales y sale 0:
  `ALLOWLIST_ELEGIDA` (ruta `"$ALLOWLIST_DIR/<n>.toml"` del primer candidato que exista con `-e`, o vacío) y
  `ALLOWLIST_IDENTIDAD` (texto para informes: `owner/repo` si hubo origin válido; si no, `principal <n>`; si no,
  `(sin identidad)`). Candidatos, en orden y sin repetir:
  1. el `repo` de `normalizar_remoto "$(git_identidad -C "$ruta" config --get remote.origin.url)"`;
  2. `nombre_principal "$ruta"`;
  3. SOLO si `<ruta>` no está dentro de un repo git (`git_identidad -C "$ruta" rev-parse --git-dir` falla): el
     basename de `<ruta>` (caso `strix-guard repo` sobre un directorio sin git, que hoy existe).
  Nunca usa el basename de `--show-toplevel` de un worktree.

En `cmd_secreto`: mantener `nombre` (`:1198`) solo para el nombre del informe; reemplazar `:1215-1226` por
`resolver_allowlist "$PWD"` y usar `ALLOWLIST_ELEGIDA` (si no vacía) en lugar de `allowlist_repo`, conservando el
chequeo de legibilidad (fail closed) y el fallback a `DEFAULTS_CFG` cuando está vacía. La línea de cabecera del
informe (`:1239`) queda `… · repo $nombre · config: $allowlist_origen · identidad: $ALLOWLIST_IDENTIDAD`
(el texto `config: <ruta>` debe seguir apareciendo tal cual).

### 1c. Verificación

```bash
bash $S/verificar.sh strix-allowlist 1 "bats --filter '^(identidad|regresion):' strix-guard/tests/allowlist-identidad.bats"
bash $S/verificar.sh strix-allowlist 1 '~/bin/carga-segura strix-allowlist -- bats strix-guard/tests/ > .superpowers/minimax/strix-allowlist/suite.tap 2>&1; grep -q "^1\.\.275$" .superpowers/minimax/strix-allowlist/suite.tap && ! grep "^not ok" .superpowers/minimax/strix-allowlist/suite.tap | grep -vF -e "un secreto VERSIONADO en git tambien bloquea (gitleaks real)" -e "T2: solo se excluye un remoto configurado" -e "T2 (repro hallazgo 3)" -e "secreto: token en un commit devuelve 2 y lo reporta" && shellcheck -x strix-guard/strix-guard'
```

Esperado: 11/11 `ok`; suite completa ≥ línea base sin `not ok` nuevos; shellcheck sale 0.
Commit: `git commit --only -m "strix-guard: el gate de secretos elige la allowlist por el repo, no por el worktree" -- strix-guard/strix-guard strix-guard/tests/allowlist-identidad.bats`.

Criterios de aceptación: los tres estilos de remoto resuelven; sin remoto resuelve por el principal; origin sin
allowlist cae al principal (caso `web-graneros`); la allowlist del basename del worktree no se aplica a otro repo; la
credencial de la URL no aparece en stdout, stderr ni informe; el fsmonitor del repo no se ejecuta.

## Tarea 2 — Validar el formato de la allowlist antes de usarla (fail closed)

Rutas: `strix-guard/strix-guard`, `strix-guard/tests/allowlist-identidad.bats`.

### 2a. Test (añadir al final del archivo, completo)

```bash
# --- Tarea 2: validacion del formato de la allowlist (fail closed) ------------

@test "validacion: mezclar [allowlist] con [[allowlists]] bloquea con causa y sin llamar a detect" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/demo-mezcla" "https://github.com/muni-graneros/demo-mezcla.git"
  allowlist_mezclada demo-mezcla
  run --separate-stderr "$SCRIPT" secreto "" "$BATS_TEST_TMPDIR/demo-mezcla"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"$STRIX_GUARD_ALLOWLIST_DIR/demo-mezcla.toml"* ]]
  [[ "$stderr" == *"mezcla [allowlist] y [[allowlists]]"* ]]
  [[ "$stderr" == *"fail closed"* ]]
  no_contiene "$GITLEAKS_LLAMADAS" '^detect$'
}

@test "validacion: una allowlist con TOML invalido bloquea con causa y sin llamar a detect" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/demo-roto" ""
  printf 'esto no es TOML [[[\n' > "$STRIX_GUARD_ALLOWLIST_DIR/demo-roto.toml"
  run --separate-stderr "$SCRIPT" secreto "" "$BATS_TEST_TMPDIR/demo-roto"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"TOML invalido"* ]]
  [[ "$stderr" == *"fail closed"* ]]
  no_contiene "$GITLEAKS_LLAMADAS" '^detect$'
}

@test "validacion: el formato nuevo [[allowlists]] solo se acepta y se aplica" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/demo-nueva" "https://github.com/muni-graneros/demo-nueva.git"
  allowlist_nueva demo-nueva
  run --separate-stderr "$SCRIPT" secreto "" "$BATS_TEST_TMPDIR/demo-nueva"
  [ "$status" -eq 0 ]
}

@test "validacion: el preflight del escaneo rechaza la mezcla con la misma causa y sin detect" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/demo-pre-mezcla" ""
  allowlist_mezclada demo-pre-mezcla
  run --separate-stderr "$SCRIPT" repo "$BATS_TEST_TMPDIR/demo-pre-mezcla"
  [ "$status" -eq 3 ]
  pre="$(informe_preflight demo-pre-mezcla)"
  [ -f "$pre" ]
  grep -qF -- 'mezcla [allowlist] y [[allowlists]]' "$pre"
  no_contiene "$GITLEAKS_LLAMADAS" '^detect$'
}
```

Registrar el rojo:

```bash
bash $S/verificar.sh strix-allowlist 2 --rojo "bats --filter '^validacion:' strix-guard/tests/allowlist-identidad.bats"
```

Esperado: sale ≠ 0; `not ok` en mezcla, TOML inválido y preflight; `ok` en «formato nuevo [[allowlists]]».

### 2b. Implementación (contrato exacto)

Nueva función en `strix-guard/strix-guard` (sección del preflight):

```bash
# validar_allowlist <ruta>: 0 si gitleaks la puede cargar en formato; si no, imprime
# el motivo (sin contenido del archivo) por stdout y sale 1.
validar_allowlist() {
  python3 -I - "$1" <<'PY'
import sys, tomllib
try:
    with open(sys.argv[1], "rb") as fh:
        doc = tomllib.load(fh)
except tomllib.TOMLDecodeError as exc:
    print(f"TOML invalido ({exc})"); sys.exit(1)
except OSError as exc:
    print(f"no legible ({exc.strerror})"); sys.exit(1)
if "allowlist" in doc and "allowlists" in doc:
    print("mezcla [allowlist] y [[allowlists]] (gitleaks la rechaza)"); sys.exit(1)
if "allowlist" in doc and not isinstance(doc["allowlist"], dict):
    print("[allowlist] debe ser una tabla"); sys.exit(1)
if "allowlists" in doc and not (isinstance(doc["allowlists"], list)
                                and all(isinstance(x, dict) for x in doc["allowlists"])):
    print("[[allowlists]] debe ser una lista de tablas"); sys.exit(1)
PY
}
```

Uso (solo para la allowlist del OPERADOR, nunca para `DEFAULTS_CFG`):
- `cmd_secreto`: tras el chequeo de legibilidad y ANTES de `"$bin" detect`:
  `error "allowlist del operador invalida: <ruta>: <motivo> (fail closed; no se declara limpio)"`, borrar los
  temporales ya creados (`$sarif`) y `return 1`.
- `preflight_secretos`: ANTES del sondeo `"$bin" detect … --config` (`:601`): escribir en `$destino`
  `preflight de secretos: ABORTADO - allowlist del operador invalida: <ruta>: <motivo>`, `chmod 600 "$destino"`,
  `PREFLIGHT_MOTIVO="allowlist del operador invalida: <ruta>: <motivo> (fail closed)"`, `error …` y `return 1`.
  El sondeo con gitleaks se conserva después (cubre reglas que el validador no conoce).

### 2c. Verificación

```bash
bash $S/verificar.sh strix-allowlist 2 "bats --filter '^validacion:' strix-guard/tests/allowlist-identidad.bats"
bash $S/verificar.sh strix-allowlist 2 '~/bin/carga-segura strix-allowlist -- bats strix-guard/tests/ > .superpowers/minimax/strix-allowlist/suite.tap 2>&1; grep -q "^1\.\.279$" .superpowers/minimax/strix-allowlist/suite.tap && ! grep "^not ok" .superpowers/minimax/strix-allowlist/suite.tap | grep -vF -e "un secreto VERSIONADO en git tambien bloquea (gitleaks real)" -e "T2: solo se excluye un remoto configurado" -e "T2 (repro hallazgo 3)" -e "secreto: token en un commit devuelve 2 y lo reporta" && shellcheck -x strix-guard/strix-guard'
```

Esperado: 4/4 `ok`; `gate-regression.bats` «allowlist (d)» sigue verde (su grep acepta `inv.lid`); suite ≥ línea base.
Commit: `git commit --only -m "strix-guard: valida el formato de la allowlist antes de usarla y bloquea con causa" -- strix-guard/strix-guard strix-guard/tests/allowlist-identidad.bats`.

Criterios: mezcla y TOML inválido salen 1 en `secreto` y 3 en `repo`, con la ruta y la causa en el mensaje, y sin
llamar a `gitleaks detect`; `[[allowlists]]` solo y `[allowlist]` solo siguen funcionando.

## Tarea 3 — El escaneo con LLM (repo, diff, rotación) resuelve por identidad

Rutas: `strix-guard/strix-guard`, `strix-guard/tests/allowlist-identidad.bats`, `strix-guard/allowlist/README.md`.

### 3a. Test (añadir al final del archivo, completo)

```bash
# --- Tarea 3: el escaneo (repo/diff/rotacion) resuelve por identidad ----------

@test "escaneo: strix-guard repo sobre un worktree aplica la allowlist del repo en el preflight" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/checkout-esc" "git@github-graneros:muni-graneros/demo-esc.git"
  wt="$(worktree_de "$BATS_TEST_TMPDIR/checkout-esc" hc-muni-demo-esc)"
  allowlist_legada demo-esc
  run --separate-stderr "$SCRIPT" repo "$wt"
  pre="$(informe_preflight hc-muni-demo-esc)"
  [ -f "$pre" ]
  grep -qF -- "allowlist aplicada: $STRIX_GUARD_ALLOWLIST_DIR/demo-esc.toml" "$pre"
}

@test "escaneo: strix-guard diff sobre un worktree aplica la allowlist del repo en el preflight" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/checkout-dif" "https://github.com/muni-graneros/demo-dif.git"
  wt="$(worktree_de "$BATS_TEST_TMPDIR/checkout-dif" ci-demo-dif)"
  printf 'cambio\n' > "$wt/nuevo.txt"
  git -C "$wt" add -A; git -C "$wt" commit -qm "c2"
  allowlist_legada demo-dif
  run --separate-stderr "$SCRIPT" diff "$wt" main
  pre="$(informe_preflight ci-demo-dif-diff)"
  [ -f "$pre" ]
  grep -qF -- "allowlist aplicada: $STRIX_GUARD_ALLOWLIST_DIR/demo-dif.toml" "$pre"
}

@test "escaneo: la rotacion sigue aplicando la allowlist por basename del checkout" {
  repo_con_hallazgo "$HOME/Dev/muni/demo-rot" ""
  allowlist_legada demo-rot
  printf 'muni/demo-rot\n' > "$STRIX_GUARD_REPOS"
  run --separate-stderr "$SCRIPT" rotacion
  pre="$(informe_preflight muni_demo-rot)"
  [ -f "$pre" ]
  grep -qF -- "allowlist aplicada: $STRIX_GUARD_ALLOWLIST_DIR/demo-rot.toml" "$pre"
}
```

Registrar el rojo:

```bash
bash $S/verificar.sh strix-allowlist 3 --rojo "bats --filter '^escaneo:' strix-guard/tests/allowlist-identidad.bats"
```

Esperado: sale ≠ 0; `not ok` en `repo` y `diff` sobre worktree; `ok` en la rotación.

### 3b. Implementación

- `escanear` (`:687-691`): quitar el 4.º parámetro `nombre_allowlist`; antes de llamar al preflight (`:773`),
  `resolver_allowlist "$src"` y pasar `"$ALLOWLIST_ELEGIDA"` a `preflight_secretos`.
- `preflight_secretos` (`:533-536`): nueva firma `preflight_secretos <nombre> <ruta-allowlist-o-vacio> <dirs…>`;
  `:573` usa esa ruta (vacía → `DEFAULTS_CFG`, como hoy cuando el archivo no existe). Se conservan el chequeo de
  legibilidad, la validación de la Tarea 2, el sondeo y la línea `allowlist aplicada: …`.
- Llamadores: `cmd_diff` (`:914`) y la rotación (`:1073`) dejan de pasar `${ruta##*/}` / `${repo##*/}`.
- Actualizar el comentario de `escanear` (`:664-667`), la cabecera `STRIX_GUARD_ALLOWLIST_DIR` (`:49-52`) y la sección
  «Convencion REAL» de `strix-guard/allowlist/README.md:66-81`: el nombre del archivo es el repo de `origin`
  (https, ssh o alias scp) y, si ese archivo no existe, el basename del checkout principal; nunca el del worktree; la
  allowlist se valida antes de usarse y la mezcla `[allowlist]`+`[[allowlists]]` bloquea.

### 3c. Verificación

```bash
bash $S/verificar.sh strix-allowlist 3 "bats --filter '^escaneo:' strix-guard/tests/allowlist-identidad.bats"
bash $S/verificar.sh strix-allowlist 3 '~/bin/carga-segura strix-allowlist -- bats strix-guard/tests/ > .superpowers/minimax/strix-allowlist/suite.tap 2>&1; grep -q "^1\.\.282$" .superpowers/minimax/strix-allowlist/suite.tap && ! grep "^not ok" .superpowers/minimax/strix-allowlist/suite.tap | grep -vF -e "un secreto VERSIONADO en git tambien bloquea (gitleaks real)" -e "T2: solo se excluye un remoto configurado" -e "T2 (repro hallazgo 3)" -e "secreto: token en un commit devuelve 2 y lo reporta" && shellcheck -x strix-guard/strix-guard'
```

Esperado: 3/3 `ok`; `gate-regression.bats` «allowlist (a)–(f)» verdes; suite ≥ línea base.
Commit: `git commit --only -m "strix-guard: el escaneo con LLM resuelve la allowlist por el repo en repo, diff y rotación" -- strix-guard/strix-guard strix-guard/tests/allowlist-identidad.bats strix-guard/allowlist/README.md`.

## Tarea 4 — El remoto `origin` no elige la allowlist de un checkout (YA CONSTRUIDA, commit `5790aca`)

Enmienda de seguridad propuesta por el constructor y **ratificada por el arquitecto (29-nov)**. No se rehace.

Orden vigente de `resolver_allowlist <ruta>` (sustituye al de 1b):
1. `nombre_principal "$ruta"` (basename del checkout principal: lo eligió el operador);
2. el `repo` de `normalizar_remoto` del remoto `origin`, **solo si `<ruta>` es un worktree** (su toplevel no es el
   checkout principal) y el candidato 1 no tiene archivo;
3. solo si `<ruta>` no está dentro de un repo git: el basename de `<ruta>`.
`ALLOWLIST_IDENTIDAD` no cambia (dato de auditoría, no criterio de elección).

Tests de aceptación (ya están en `strix-guard/tests/allowlist-identidad.bats`, bloque «Tarea 4»):
«seguridad: un checkout normal no hereda la allowlist de su remoto origin» (checkout `ajeno` con origin
`muni-graneros/demo-ajeno` y `demo-ajeno.toml` → status 2, «secretos detectados») y «seguridad: en un worktree manda
el checkout principal, no el remoto origin» (existen `prior.toml` y `otro.toml` → status 0 y `config: …/prior.toml`).

Verificación (ya registrada en `verificacion.txt` con `tarea=4`; suite `1..284`):
`bats --filter '^seguridad:' strix-guard/tests/allowlist-identidad.bats` → 2/2 `ok`.

## Tarea 5 — El validador rechaza el bloque de allowlist vacío (gitleaks 8.30.1)

Rutas: `strix-guard/strix-guard`, `strix-guard/tests/allowlist-identidad.bats`, `strix-guard/allowlist/README.md`,
y la línea `PIN_FLOTA=` de `strix-guard/tests/instalar-hooks.bats` y `strix-guard/tests/hallazgos-rango.bats`.

Hallazgo medido por el arquitecto con gitleaks 8.30.1 (`gitleaks detect --no-git --config <toml>` sobre un directorio
vacío): un bloque de allowlist sin ningún check con valores hace que gitleaks salga 1 con
`[[allowlists]] must contain at least one check for: commits, paths, regexes, or stopwords`. Casos medidos:

| TOML (tras `[extend]` + `useDefault = true`) | gitleaks |
|---|---|
| (nada más) | carga (sale 0) — **este es el formato vacío correcto** |
| `[allowlist]` sin ninguna clave | carga (sale 0) |
| `[allowlist]` + `paths = []` | rechaza |
| `[allowlist]` + solo `description` o solo `regexTarget` | rechaza |
| `[allowlist]` con `commits`, `regexes` y `stopwords` todos `[]` | rechaza |
| `[[allowlists]]` sin claves, o con `paths = []` | rechaza |
| dos `[[allowlists]]`, uno válido y otro con `regexes = []` | rechaza |

Hoy `validar_allowlist` deja pasar esos archivos y el operador solo ve «gitleaks no pudo revisar … (código 1)».

### 5a. Test (añadir al final de `strix-guard/tests/allowlist-identidad.bats`, completo)

```bash
# --- Tarea 5: bloque de allowlist vacio (gitleaks 8.30.1 lo rechaza) ----------
# gitleaks 8.30.1 no carga un bloque de allowlist sin ningun check con valores:
# `[allowlist]` + `paths = []` sale 1 con «[[allowlists]] must contain at least
# one check for: commits, paths, regexes, or stopwords». Una allowlist VACIA se
# escribe solo con `[extend]` + `useDefault = true`, sin bloque de allowlist.

@test "vacio: [allowlist] con paths = [] bloquea con causa y sin llamar a detect" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/demo-vacia" "https://github.com/muni-graneros/demo-vacia.git"
  printf '[extend]\nuseDefault = true\n[allowlist]\npaths = []\n' > "$STRIX_GUARD_ALLOWLIST_DIR/demo-vacia.toml"
  run --separate-stderr "$SCRIPT" secreto "" "$BATS_TEST_TMPDIR/demo-vacia"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"$STRIX_GUARD_ALLOWLIST_DIR/demo-vacia.toml"* ]]
  [[ "$stderr" == *"bloque de allowlist vacio"* ]]
  [[ "$stderr" == *"[extend]"* ]]
  [[ "$stderr" == *"fail closed"* ]]
  no_contiene "$GITLEAKS_LLAMADAS" '^detect$'
}

@test "vacio: un [[allowlists]] sin ningun check bloquea con la misma causa y sin detect" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/demo-vacia-n" ""
  {
    printf '[extend]\nuseDefault = true\n'
    printf "[[allowlists]]\npaths = ['''cfg/credenciales\\.txt''']\n"
    printf '[[allowlists]]\ndescription = "sin checks"\nregexes = []\n'
  } > "$STRIX_GUARD_ALLOWLIST_DIR/demo-vacia-n.toml"
  run --separate-stderr "$SCRIPT" secreto "" "$BATS_TEST_TMPDIR/demo-vacia-n"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"bloque de allowlist vacio"* ]]
  [[ "$stderr" == *"fail closed"* ]]
  no_contiene "$GITLEAKS_LLAMADAS" '^detect$'
}

@test "vacio: el formato vacio correcto ([extend] useDefault = true, sin bloque) carga y no silencia nada" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/demo-vacia-ok" ""
  printf '[extend]\nuseDefault = true\n' > "$STRIX_GUARD_ALLOWLIST_DIR/demo-vacia-ok.toml"
  run --separate-stderr "$SCRIPT" secreto "" "$BATS_TEST_TMPDIR/demo-vacia-ok"
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"secretos detectados"* ]]
  grep -qF -- "config: $STRIX_GUARD_ALLOWLIST_DIR/demo-vacia-ok.toml" "$(informe_secreto demo-vacia-ok)"
}

@test "vacio: el preflight del escaneo rechaza el bloque vacio con la misma causa y sin detect" {
  repo_con_hallazgo "$BATS_TEST_TMPDIR/demo-pre-vacia" ""
  printf '[extend]\nuseDefault = true\n[allowlist]\npaths = []\n' > "$STRIX_GUARD_ALLOWLIST_DIR/demo-pre-vacia.toml"
  run --separate-stderr "$SCRIPT" repo "$BATS_TEST_TMPDIR/demo-pre-vacia"
  [ "$status" -eq 3 ]
  pre="$(informe_preflight demo-pre-vacia)"
  [ -f "$pre" ]
  grep -qF -- 'bloque de allowlist vacio' "$pre"
  no_contiene "$GITLEAKS_LLAMADAS" '^detect$'
}

@test "vacio: el README documenta el formato vacio correcto y el bloque que gitleaks rechaza" {
  readme="$RAIZ/allowlist/README.md"
  grep -qF -- '## Allowlist vacia' "$readme"
  grep -qF -- 'must contain at least one check' "$readme"
  awk '/^## Allowlist vacia/{s=1;next} /^## /{s=0} s' "$readme" > "$BATS_TEST_TMPDIR/seccion.md"
  grep -qxF -- '[extend]' "$BATS_TEST_TMPDIR/seccion.md"
  grep -qxF -- 'useDefault = true' "$BATS_TEST_TMPDIR/seccion.md"
  grep -qF -- 'paths = []' "$BATS_TEST_TMPDIR/seccion.md"
}
```

Registrar el rojo:

```bash
bash $S/verificar.sh strix-allowlist 5 --rojo "bats --filter '^vacio:' strix-guard/tests/allowlist-identidad.bats"
```

Esperado (rojo medido por el arquitecto contra `5790aca`): sale ≠ 0; `not ok` en «[allowlist] con paths = []», «[[allowlists]] sin ningun check», «preflight» y
«README»; `ok` en «formato vacio correcto».

### 5b. Implementación (contrato exacto)

En `validar_allowlist` (el script Python embebido), DESPUÉS de las comprobaciones de tipo existentes, añadir:

```python
CHECKS = ("commits", "paths", "regexes", "stopwords")
def sin_checks(tabla):
    return not any(isinstance(tabla.get(k), list) and tabla.get(k) for k in CHECKS)
VACIO = ("bloque de allowlist vacio: gitleaks exige al menos un check con valores "
         "(commits, paths, regexes o stopwords); una allowlist vacia se escribe solo con "
         "[extend] y useDefault = true, sin bloque de allowlist")
legada = doc.get("allowlist")
if isinstance(legada, dict) and legada and sin_checks(legada):
    print(VACIO); sys.exit(1)
if any(sin_checks(x) for x in doc.get("allowlists", [])):
    print(VACIO); sys.exit(1)
```

Reglas: un `[allowlist]` sin NINGUNA clave se acepta (gitleaks lo carga); un `[allowlist]` con alguna clave pero sin
check con valores se rechaza; cada elemento de `[[allowlists]]` necesita al menos un check con valores. El mensaje no
incluye contenido del archivo. No se cambia nada más de `cmd_secreto` ni de `preflight_secretos`: ya propagan el
motivo con la ruta y «fail closed» (Tarea 2). No se valida `[[rules.allowlists]]` (lo cubre el sondeo de gitleaks).

En `strix-guard/allowlist/README.md` añadir una sección de nivel 2 titulada EXACTAMENTE `## Allowlist vacia`
(antes de `## Mantenimiento`) que diga: (a) el formato vacío correcto, en un bloque `toml` con las líneas `[extend]`
y `useDefault = true` (sin comentario en la misma línea) y nada más; (b) que `[allowlist]` + `paths = []` (o
cualquier bloque sin checks con valores) NO es una allowlist vacía: gitleaks 8.30.1 lo rechaza con
`[[allowlists]] must contain at least one check for: commits, paths, regexes, or stopwords` y el gate bloquea con
«bloque de allowlist vacio» (fail closed). Actualizar también el párrafo «la allowlist del operador se valida antes
de usarla» para mencionar esta tercera causa. No tocar el inventario ni las tablas de cobertura.

Por último, subir `PIN_FLOTA` en los dos tests (regla «Pin del escáner en este repo»).

### 5c. Verificación

```bash
bash $S/verificar.sh strix-allowlist 5 "bats --filter '^vacio:' strix-guard/tests/allowlist-identidad.bats"
bash $S/verificar.sh strix-allowlist 5 '~/bin/carga-segura strix-allowlist -- bats strix-guard/tests/ > .superpowers/minimax/strix-allowlist/suite.tap 2>&1; grep -q "^1\.\.289$" .superpowers/minimax/strix-allowlist/suite.tap && ! grep "^not ok" .superpowers/minimax/strix-allowlist/suite.tap | grep -vF -e "un secreto VERSIONADO en git tambien bloquea (gitleaks real)" -e "T2: solo se excluye un remoto configurado" -e "T2 (repro hallazgo 3)" -e "secreto: token en un commit devuelve 2 y lo reporta" && shellcheck -x strix-guard/strix-guard'
```

Esperado: 5/5 `ok`; los 4 tests `validacion:` y «allowlist (a)–(f)» de `gate-regression.bats` siguen verdes; suite
`1..289` sin `not ok` fuera de los 4 preexistentes.
Commit: `git commit --only -m "strix-guard: rechaza el bloque de allowlist vacío que gitleaks no carga y documenta el formato correcto" -- strix-guard/strix-guard strix-guard/tests/allowlist-identidad.bats strix-guard/allowlist/README.md strix-guard/tests/instalar-hooks.bats strix-guard/tests/hallazgos-rango.bats`.

Criterios: bloque vacío (legado o nuevo) sale 1 en `secreto` y 3 en `repo`, con ruta, causa y el formato correcto en
el mensaje, sin llamar a `gitleaks detect`; el archivo con solo `[extend]` carga y no silencia el hallazgo; el README
documenta ambos formatos; `PIN_FLOTA` coincide con el sha256 del escáner.

## Verificación final

```bash
bash $S/verificar.sh strix-allowlist final '~/bin/carga-segura strix-allowlist -- bats strix-guard/tests/ > .superpowers/minimax/strix-allowlist/suite.tap 2>&1; grep -q "^1\.\.289$" .superpowers/minimax/strix-allowlist/suite.tap && ! grep "^not ok" .superpowers/minimax/strix-allowlist/suite.tap | grep -vF -e "un secreto VERSIONADO en git tambien bloquea (gitleaks real)" -e "T2: solo se excluye un remoto configurado" -e "T2 (repro hallazgo 3)" -e "secreto: token en un commit devuelve 2 y lo reporta" && shellcheck -x strix-guard/strix-guard && ~/bin/carga-segura strix-allowlist -- red-team-fuzzer . && ~/bin/carga-segura strix-allowlist -- universal-pattern-detector --with-semgrep . && test "$(git diff --name-only origin/main...HEAD | grep -v "^\.superpowers/minimax/strix-allowlist/" | sort | tr "\n" " ")" = "strix-guard/allowlist/README.md strix-guard/strix-guard strix-guard/tests/allowlist-identidad.bats strix-guard/tests/hallazgos-rango.bats strix-guard/tests/instalar-hooks.bats "'
```

Esperado: sale 0. Suite `1..289` sin `not ok` fuera de los 4 preexistentes, shellcheck limpio, `red-team-fuzzer .` y
`universal-pattern-detector --with-semgrep .` salen 0 (línea base medida: 0 hallazgos en ambos) y
`git diff --name-only origin/main...HEAD` (sin el directorio del plan) es EXACTAMENTE
`strix-guard/allowlist/README.md`, `strix-guard/strix-guard`, `strix-guard/tests/allowlist-identidad.bats`,
`strix-guard/tests/hallazgos-rango.bats`, `strix-guard/tests/instalar-hooks.bats` (estos dos, solo `PIN_FLOTA`).

## Fuera de alcance

- Desplegar al checkout vivo `/home/cesar/Dev/scripts` y actualizar el pin `strix-guard.sha256` de los repos
  (cambiar `strix-guard/strix-guard` cambia su sha256: el despliegue y la propagación del pin son otra tarea).
  El único pin que se actualiza aquí es la constante `PIN_FLOTA` de los tests de este repo.
- Corregir allowlists reales del operador que hoy tengan un bloque vacío (p. ej. una `plataforma-graneros.toml`
  «vacía a propósito»): con la Tarea 5 el gate las bloqueará con causa clara; arreglarlas es tarea del operador.
- Crear, renombrar, borrar o editar allowlists reales del operador (incluidas las `muni_*.toml` y
  `personal_*.toml` heredadas que hoy no usa nadie, y una posible `paginaweb-graneros.toml`).
- Cambiar el hook `pre-push`/`post-commit`, el instalador o el nombre de los informes y workdirs (siguen con el
  basename del toplevel: solo cambia qué allowlist se elige).
- Indexar allowlists por `owner/` (subdirectorios por dueño): hoy el layout es plano y no hay colisiones.
- Push, PR o CI.

PLAN_LISTO
