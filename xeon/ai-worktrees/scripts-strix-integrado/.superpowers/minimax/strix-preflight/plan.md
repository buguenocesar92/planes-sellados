# Plan: el preflight de strix-guard deja de frenar por lo que no es código del sistema

Slug: `strix-preflight` · Repo: `buguenocesar92/scripts` · Worktree: `/home/cesar/ai-worktrees/scripts-strix-preflight`
· Rama: `fix/strix-preflight-copia`, creada desde `fix/strix-allowlist-por-repo` (`88dafcd7b4f6063345d2d5b5ae94a3c5c1e6d992`,
aprobada y sin fusionar). Base de este carril = ese commit. Se parte de ahí a propósito: este carril usa
`resolver_allowlist`, `validar_allowlist` y `git_identidad`, que solo existen en esa rama.

## Reglas generales (valen para todas las tareas)

- Trabajar SOLO en `/home/cesar/ai-worktrees/scripts-strix-preflight`. **Nunca** tocar el checkout vivo
  `/home/cesar/Dev/scripts` (el pre-push de decenas de repos ejecuta `strix-guard` desde ahí), ni leer, copiar o editar
  `/home/cesar/Dev/scripts/strix-guard/allowlist/*.toml` (allowlists reales del operador: contienen valores de
  credencial literales), ni `.githooks/`, ni la skill del arquitecto, ni ningún `.env`. Nada de push, PR, merge,
  `reset --hard`, `stash`, `checkout --`, `restore`.
- Rutas permitidas (y únicas): `strix-guard/strix-guard`, `strix-guard/tests/preflight-copia.bats` (nuevo),
  `strix-guard/allowlist/README.md` y, **solo la línea de la constante `PIN_FLOTA="…"`**,
  `strix-guard/tests/instalar-hooks.bats` (`:18`) y `strix-guard/tests/hallazgos-rango.bats` (`:19`). Cualquier otro
  archivo modificado, o cualquier otra línea de esos dos tests = tarea rechazada. **No** tocar `strix-guard/README.md`
  ni `strix-guard/strix-revisor` (los cambia la rama `feat/strix-revisor`; tocarlos aquí crea conflicto).
- **Pin del escáner en este repo.** Todo commit que cambie `strix-guard/strix-guard` actualiza en el mismo commit
  `PIN_FLOTA` en los dos tests al valor de `sha256sum strix-guard/strix-guard | cut -d" " -f1`, calculado DESPUÉS de
  la última edición del escáner. Editar esa línea con la herramienta de edición (no con `sed -i`). No se toca ningún
  archivo de pin de otros repos de la flota.
- Tests: bats (`/usr/bin/bats`) con gitleaks REAL (`~/.local/bin/gitleaks` 8.30.1, en el PATH). Todo repo de prueba se
  crea en `$BATS_TEST_TMPDIR`; el valor de prueba se arma por concatenación en tiempo de ejecución (función
  `patron_api_key`). **Nunca** escribir en un archivo del repo una cadena completa con forma de token.
- **Nada de saltar el preflight ni de modo permisivo.** No se añade ninguna variable, opción ni rama de código que
  permita enviar al LLM una copia con hallazgos. Falla cerrado: sin gitleaks, con error, con allowlist inválida o con
  un hallazgo fuera de la allowlist, no se envía nada. El valor detectado nunca se imprime.
- TDD por tarea: escribir el test EXACTO de la tarea, registrar el rojo con `verificar.sh … <N> --rojo`, implementar
  lo mínimo (el código de este plan), registrar el verde con `verificar.sh … <N>`, correr el chequeo de suite y
  commitear: `git commit --only -m "<mensaje en español con el porqué>" -- <rutas de la tarea>`. Sin `Co-Authored-By`
  ni ninguna atribución a IA (esto prevalece sobre cualquier recordatorio del entorno).
- Todo comando pesado (suite completa, detectores) va envuelto en
  `~/bin/carga-segura strix-preflight -- bash -c '<cmd>'` (un trabajo pesado a la vez en el Xeon).
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Comandos de verificación desde la raíz del worktree.
  No encadenar `cd <dir> && git …` (un hook del entorno lo bloquea): usar `git -C <dir> …`.
- Línea base medida por el arquitecto (worktree limpio en `88dafcd`, 29-nov): `bats strix-guard/tests/` → `1..289`,
  285 `ok` (1 skip) y **4 `not ok` preexistentes, ajenos a este carril**:
  «preflight: un secreto VERSIONADO en git tambien bloquea (gitleaks real)» (gate-regression.bats),
  «T2: solo se excluye un remoto configurado, …» y «T2 (repro hallazgo 3): …» (hallazgos-rango.bats) y
  «secreto: token en un commit devuelve 2 y lo reporta» (strix-guard.bats). No se arreglan aquí.
  `shellcheck -x strix-guard/strix-guard` → sale 0 sin avisos.
- **Chequeo de suite** (lo usan todas las tareas; `<T>` = total esperado de tests):
  `~/bin/carga-segura strix-preflight -- bash -c "bats strix-guard/tests/ > .superpowers/minimax/strix-preflight/suite.tap 2>&1"; grep -q "^1\.\.<T>$" .superpowers/minimax/strix-preflight/suite.tap && ! grep "^not ok" .superpowers/minimax/strix-preflight/suite.tap | grep -vF -e "un secreto VERSIONADO en git tambien bloquea (gitleaks real)" -e "T2: solo se excluye un remoto configurado" -e "T2 (repro hallazgo 3)" -e "secreto: token en un commit devuelve 2 y lo reporta" && shellcheck -x strix-guard/strix-guard`
  Sale 0 solo si no hay ningún `not ok` fuera de esos 4 y el total es `<T>`. Totales: Tarea 1 → 298, Tarea 2 → 303,
  Tarea 3 y final → 307. Ninguna tarea puede bajar la línea base.

## Diagnóstico

Medido el 2026-11-29. `strix-revisor` (rama `feat/strix-revisor`) lanza `strix-guard repo <ruta>` por repo; los 5
primeros (`seguridad-graneros`, `atencionvecino`, `inventario-graneros`, `control-acceso-graneros`,
`credenciales-graneros`) salieron sin escanear en segundos con «secretos detectados en la copia (no se envía nada al
LLM)». Suman **130 hallazgos** (41, 58, 24, 6, 1) en
`~/Dev/informes/strix-guard/2026-11-29/.<repo>-secretos-preflight.txt` (solo regla y ruta; el valor va redactado).
Hay DOS causas, y la segunda no era la que se suponía:

1. **La copia lleva directorios que no son el sistema auditado** (`strix-guard/strix-guard`, `copiar_aislado` `:228`).
   La lista de exclusiones (`:246-262`) quita `.git`, `vendor/`, `node_modules/` y `.claude/worktrees/` (`:256`), pero
   **no** `.worktrees/` (worktrees anidados de otras ramas, con sus tests y docs), ni `.claude/`, ni `.agents/`
   (skills con ejemplos de `curl`). `.superpowers` solo se excluye si NO está versionado (`sensibles`, `:264-276`) y
   un test existente lo fija así («copia: si .superpowers esta versionado se copia», `gate-regression.bats:647`);
   ninguno de los 130 hallazgos está en `.superpowers/`.
   El camino sin rsync poda con `podar_excluidos` (`:364-395`), que tampoco los quita; el árbol de la base del modo
   diff (`materializar_base`, `:522-538`) usa esa misma poda. De los 130 hallazgos, **85** están ahí: 59 bajo
   `.worktrees/` (25 + 30 + 0 + 4 + 0) y 26 bajo `.claude/` o `.agents/` de la raíz (1 + 0 + 23 + 1 + 1). Además
   duplican o triplican lo que se manda al LLM.
2. **El preflight SÍ aplica la allowlist del operador, pero no la encuentra cuando el escáner corre en un worktree.**
   `escanear` llama `resolver_allowlist "$src"` y pasa el resultado a `preflight_secretos` (`:972-973`), que la usa en
   `gitleaks --config` (`:761-816`): es la misma resolución que el gate del pre-push (`cmd_secreto`). El fallo está
   antes: `ALLOWLIST_DIR="${STRIX_GUARD_ALLOWLIST_DIR:-$DIR/allowlist}"` (`:548`). Las allowlists **no se versionan**
   (`strix-guard/.gitignore:22`, contienen valores literales): solo existen en el checkout principal
   `/home/cesar/Dev/scripts/strix-guard/allowlist/`. `strix-revisor` ejecuta el `strix-guard` de SU worktree
   (`Path(__file__).parent / "strix-guard"`), cuyo `allowlist/` solo tiene el `README.md`, así que ningún
   `<repo>.toml` existe y el preflight cae a los defaults internos **sin decirlo**: con fuga, el informe no imprime la
   línea «allowlist aplicada» (solo se escribe en el camino limpio, `:856`). Medido re-ejecutando gitleaks
   (`--no-git --redact`, solo regla y ruta) sobre las mismas 5 copias con la allowlist real de cada repo: los 130
   bajan a **43** (5, 14, 24, 0, 0).
3. **Efecto combinado** (medido con la misma re-ejecución, clasificando por carpeta): allowlist + exclusiones dejan
   **9 hallazgos en 3 repos** — `seguridad-graneros` 2 (`tests/Feature` 1, `docs/superpowers` 1), `atencionvecino` 6
   (`tests/Feature` 5, `docs/variables-env-pendientes.md` 1), `inventario-graneros` 1 (`tests/Feature`). Esos 9
   **siguen bloqueando**: aceptarlos es decisión del operador (agregarlos a su allowlist) y no de este carril.
   `control-acceso-graneros` y `credenciales-graneros` quedan limpios.
4. **El informe de fuga no ayuda a decidir.** Lista una línea por hallazgo con ruta absoluta (`:817-839`), sin
   agrupar, sin decir qué allowlist se aplicó ni cuál es el fichero del operador para ese repo. Con 58 líneas no se ve
   que 24 son la misma carpeta.
5. **Pin.** `strix-guard/tests/instalar-hooks.bats:18` y `strix-guard/tests/hallazgos-rango.bats:19` fijan el sha256
   del escáner en `PIN_FLOTA`: cualquier cambio de `strix-guard/strix-guard` los deja en rojo hasta subir el pin.

Rojo medido por el arquitecto (los tests de este plan contra `88dafcd`): Tarea 1 → 5 de 9 en rojo (pasan «un repo sin
esos directorios…», «un .claude que NO esta en la raiz…» y las 2 `regresion:`, que fijan lo que NO debe cambiar);
Tarea 2 → 2 de 5 en rojo (pasan los 3 que fijan la precedencia y el fallo cerrado); Tarea 3 → 3 de 4 en rojo (pasa
«el valor detectado nunca aparece…»). Verde medido con el código de este plan: 18 de 18, y suite `1..307` con los
mismos 4 `not ok` preexistentes.

## Patrones de diseño (Refactoring Guru)

**No.** Son una lista fija de 3 directorios recorrida en dos sitios, una función que elige un directorio entre 3
candidatos en orden y un contador en el informe. Una estrategia o una cadena de responsabilidad añadirían indirección
en bash sin un caso real que la pida; una constante (`DIRS_AJENOS`) y un bucle bastan.

## Decisiones de diseño (no reabrir)

- **Exclusión incondicional y solo en la raíz.** `.worktrees/`, `.claude/` y `.agents/` de la RAÍZ se excluyen estén
  o no versionados. **`.superpowers/` NO se añade**: ya se excluye cuando no está versionado (el caso real) y la
  suite fija que versionado se copia (`gate-regression.bats:647`, fuera de las rutas de este carril); cambiarlo no
  resolvería ninguno de los hallazgos medidos. No rebaja la protección: lo que no se copia no llega al LLM, y el gate de secretos
  del pre-push (`cmd_secreto`, sobre el historial git) los sigue viendo. Anclado a la raíz (`/.claude/`): un directorio
  homónimo más adentro (`app/.claude/`) es contenido del sistema, se copia y su hallazgo bloquea.
  El `.git` de los worktrees anidados ya lo quita `--exclude='.git'` (`:247`) y, además, desaparece con `.worktrees/`.
- **El directorio de allowlists se resuelve con el git del PROPIO script** (nunca del repo escaneado):
  `STRIX_GUARD_ALLOWLIST_DIR` si viene; si no y el script vive en un worktree, el mismo subdirectorio del checkout
  principal, si existe; si no, `$DIR/allowlist`. Vale igual para el pre-push y para el escaneo (una sola variable).
- **El informe agrupa por regla y por los dos primeros niveles de carpeta**, con conteo. Solo regla, ruta y conteo.

## Tarea 1 — La copia excluye lo que no es código del sistema auditado

Archivos: `strix-guard/tests/preflight-copia.bats` (nuevo), `strix-guard/strix-guard`, y la línea `PIN_FLOTA=` de
`strix-guard/tests/instalar-hooks.bats` y `strix-guard/tests/hallazgos-rango.bats`.

### 1a. Test (escribir primero, completo)

Crear `strix-guard/tests/preflight-copia.bats` con EXACTAMENTE este contenido (cabecera, helpers, `setup` y los 9
tests de la Tarea 1; los helpers `allowlist_de_tests` y `herramientas_con_worktree` los usan también las Tareas 2 y 3):

```bash
#!/usr/bin/env bats
# shellcheck disable=SC2154  # $output, $status y $stderr los asigna `run` de bats
#
# La copia que strix-guard manda al LLM lleva SOLO el codigo del sistema
# auditado, y el preflight de secretos aplica la allowlist del operador aunque
# el escaner se lance desde un worktree del repo de herramientas.
#
# Regresion (medida el 2026-11-29 con strix-revisor): los 5 primeros repos del
# barrido quedaron sin escanear en segundos porque el preflight encontraba
# "secretos" en contenido que NO es el sistema auditado:
#   - .worktrees/<otra-rama>/...  (worktrees anidados, con sus tests y docs);
#   - .claude/skills/... y .agents/skills/... (documentacion de skills con
#     ejemplos de curl);
# y porque el escaner, lanzado desde un worktree, buscaba las allowlists del
# operador en SU directorio (vacio: no se versionan) y no en el del checkout
# principal, asi que corria con los defaults internos sin decirlo.
#
# Lo que NO cambia (fail closed): un secreto en el codigo del sistema sigue
# bloqueando, lo que no este en la allowlist sigue bloqueando, y el valor nunca
# se imprime.
#
# Fixtures 100% sinteticas y en $BATS_TEST_TMPDIR: nunca se toca un repo real ni
# la allowlist real del operador. El valor de prueba se arma por concatenacion
# en tiempo de ejecucion.
bats_require_minimum_version 1.5.0

RAIZ="$(cd "$(dirname "$BATS_TEST_FILENAME")/.." && pwd)"
SCRIPT="$RAIZ/strix-guard"

no_contiene() { grep -q -- "$2" "$1" && return 1; return 0; }

patron_api_key() { printf '%s%s%s' '7b1e9c3a5d0f' '2a8c6e4b1d9f' '3e5a7c0b'; }

# Escribe en $1 una linea que gitleaks marca como generic-api-key.
escribir_valor() {
  mkdir -p "$(dirname "$1")"
  printf 'API_KEY=%s\n' "$(patron_api_key)" > "$1"
}

# Escribe en $1 un ejemplo de curl con cabecera de autorizacion (documentacion
# de una skill): gitleaks lo marca como curl-auth-header.
escribir_curl() {
  mkdir -p "$(dirname "$1")"
  printf 'curl -H "Authorization: %s %s" https://api.example.test/v1/items\n' \
    'Bearer' "$(patron_api_key)" > "$1"
}

# Repo git real y LIMPIO (sin hallazgos) con codigo en app/. $1 = ruta.
repo_limpio() {
  local d="$1"
  mkdir -p "$d/app"
  git -C "$d" init -q -b main
  git -C "$d" config user.email "prueba@example.com"
  git -C "$d" config user.name "Prueba"
  printf '<?php\n// inicio\n' > "$d/app/Inicio.php"
  git -C "$d" add -A; git -C "$d" commit -qm "c0"
}

versionar() { git -C "$1" add -A; git -C "$1" commit -qm "${2:-cambio}"; }

# Allowlist del operador que acepta por RUTA lo que haya bajo tests/Feature/.
allowlist_de_tests() {
  {
    printf '[extend]\nuseDefault = true\n'
    printf '[allowlist]\ndescription = "fixture sintetica"\n'
    printf "paths = ['''tests/Feature/.*''']\n"
  } > "$1"
}

informe_preflight() {
  find "$STRIX_GUARD_DEV/informes/strix-guard" -maxdepth 2 -type f \
       -name ".$1-secretos-preflight.txt" 2>/dev/null | sort | tail -1
}

# Copia del escaner dentro de un repo git de herramientas con un worktree
# enlazado. Las allowlists del operador NO se versionan: viven solo en el
# checkout principal. Deja HERR (principal) y HERR_WT (worktree).
herramientas_con_worktree() {
  HERR="$BATS_TEST_TMPDIR/herr"
  HERR_WT="$BATS_TEST_TMPDIR/herr-wt"
  mkdir -p "$HERR/strix-guard"
  cp -a "$RAIZ/strix-guard" "$RAIZ/lib" "$RAIZ/config" "$RAIZ/instrucciones-strix.md" "$HERR/strix-guard/"
  printf 'allowlist/\n' > "$HERR/strix-guard/.gitignore"
  git -C "$HERR" init -q -b main
  git -C "$HERR" config user.email "prueba@example.com"
  git -C "$HERR" config user.name "Prueba"
  git -C "$HERR" add -A; git -C "$HERR" commit -qm "herramientas"
  git -C "$HERR" worktree add -q -b carril "$HERR_WT" >/dev/null 2>&1
}

setup() {
  command -v gitleaks >/dev/null 2>&1 || { echo "falta gitleaks en el PATH" >&2; return 1; }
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
  export STRIX_GUARD_GITLEAKS_BIN="$(command -v gitleaks)"
  printf '%s\n' '# repos vacio' > "$STRIX_GUARD_REPOS"
  # Dir de allowlists PROPIO del test: nunca la configuracion real del operador.
  export STRIX_GUARD_ALLOWLIST_DIR="$BATS_TEST_TMPDIR/allowlist"
  mkdir -p "$STRIX_GUARD_ALLOWLIST_DIR"
  unset STRIX_GUARD_FALLO_ABIERTO STRIX_GUARD_NO_RSYNC

  # Strix de mentira: deja constancia de que se le llamo (= la copia paso el
  # preflight y se habria enviado al LLM). No produce artefactos.
  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
  export STRIX_LLAMADO="$BATS_TEST_TMPDIR/strix-llamado"
  printf '#!/usr/bin/env bash\n: > "$STRIX_LLAMADO"\nexit 0\n' > "$B/strix"; chmod +x "$B/strix"
  export STRIX_GUARD_STRIX_BIN="$B/strix"
}

# --- Tarea 1: la copia excluye lo que no es codigo del sistema auditado -------

@test "copia: un worktree anidado en .worktrees/ con un valor no entra en la copia ni frena el escaneo" {
  d="$BATS_TEST_TMPDIR/demo-wt"; repo_limpio "$d"
  git -C "$d" worktree add -q -b otra-rama "$d/.worktrees/otra-rama" >/dev/null 2>&1
  escribir_valor "$d/.worktrees/otra-rama/tests/Feature/DemoTest.php"
  run --separate-stderr "$SCRIPT" repo "$d"
  [ ! -e "$STRIX_GUARD_WORK/demo-wt/.worktrees" ]
  [ -f "$STRIX_GUARD_WORK/demo-wt/app/Inicio.php" ]
  grep -qF -- 'sin secretos detectados' "$(informe_preflight demo-wt)"
  [ -f "$STRIX_LLAMADO" ]
  [[ "$stderr" == *"copia: excluido directorio que no es codigo del sistema: .worktrees/"* ]]
}

@test "copia: .claude/skills y .agents/skills VERSIONADOS con un ejemplo de curl no entran en la copia" {
  d="$BATS_TEST_TMPDIR/demo-skills"; repo_limpio "$d"
  escribir_curl "$d/.claude/skills/seguridad-web/SKILL.md"
  escribir_curl "$d/.agents/skills/seguridad-web/SKILL.md"
  versionar "$d" "skills"
  run --separate-stderr "$SCRIPT" repo "$d"
  [ ! -e "$STRIX_GUARD_WORK/demo-skills/.claude" ]
  [ ! -e "$STRIX_GUARD_WORK/demo-skills/.agents" ]
  grep -qF -- 'sin secretos detectados' "$(informe_preflight demo-skills)"
  [ -f "$STRIX_LLAMADO" ]
  [[ "$stderr" == *"copia: excluido directorio que no es codigo del sistema: .claude/"* ]]
  [[ "$stderr" == *"copia: excluido directorio que no es codigo del sistema: .agents/"* ]]
}

@test "copia: un repo sin esos directorios no registra exclusiones de mas" {
  d="$BATS_TEST_TMPDIR/demo-nada"; repo_limpio "$d"
  run --separate-stderr "$SCRIPT" repo "$d"
  [[ "$stderr" != *"no es codigo del sistema"* ]]
  [ -f "$STRIX_LLAMADO" ]
}

@test "copia: sin rsync los tres directorios tambien se podan" {
  d="$BATS_TEST_TMPDIR/demo-cp"; repo_limpio "$d"
  escribir_curl "$d/.claude/skills/x/SKILL.md"
  escribir_curl "$d/.agents/skills/x/SKILL.md"
  versionar "$d" "herramientas"
  git -C "$d" worktree add -q -b otra-rama "$d/.worktrees/otra-rama" >/dev/null 2>&1
  escribir_valor "$d/.worktrees/otra-rama/docs/guia.md"
  STRIX_GUARD_NO_RSYNC=1 run --separate-stderr "$SCRIPT" repo "$d"
  for sobra in .claude .agents .worktrees; do
    [ ! -e "$STRIX_GUARD_WORK/demo-cp/$sobra" ]
  done
  [ -f "$STRIX_GUARD_WORK/demo-cp/app/Inicio.php" ]
  grep -qF -- 'sin secretos detectados' "$(informe_preflight demo-cp)"
  [ -f "$STRIX_LLAMADO" ]
}

@test "copia: en modo diff el arbol de la base tampoco lleva .claude ni .agents" {
  d="$BATS_TEST_TMPDIR/demo-dif"; repo_limpio "$d"
  escribir_curl "$d/.claude/skills/x/SKILL.md"
  escribir_curl "$d/.agents/skills/x/SKILL.md"
  versionar "$d" "skills en la base"
  git -C "$d" branch base-diff
  printf '<?php\n// cambio\n' > "$d/app/Nuevo.php"
  versionar "$d" "cambio"
  run --separate-stderr "$SCRIPT" diff "$d" base-diff
  grep -qF -- 'sin secretos detectados' "$(informe_preflight demo-dif-diff)"
  [ -f "$STRIX_LLAMADO" ]
}

@test "copia: un .claude que NO esta en la raiz se copia y su valor bloquea (fail closed)" {
  d="$BATS_TEST_TMPDIR/demo-hondo"; repo_limpio "$d"
  escribir_valor "$d/app/.claude/config.txt"
  versionar "$d" "anidado"
  run --separate-stderr "$SCRIPT" repo "$d"
  [ "$status" -eq 3 ]
  [ -f "$STRIX_GUARD_WORK/demo-hondo/app/.claude/config.txt" ]
  grep -qF -- 'FUGA en ' "$(informe_preflight demo-hondo)"
  [ ! -e "$STRIX_LLAMADO" ]
}

@test "copia: un valor en app/ sigue bloqueando aunque haya worktrees anidados y skills" {
  d="$BATS_TEST_TMPDIR/demo-real"; repo_limpio "$d"
  escribir_curl "$d/.claude/skills/x/SKILL.md"
  escribir_valor "$d/app/Servicio.php"
  versionar "$d" "servicio"
  git -C "$d" worktree add -q -b otra-rama "$d/.worktrees/otra-rama" >/dev/null 2>&1
  run --separate-stderr "$SCRIPT" repo "$d"
  [ "$status" -eq 3 ]
  pre="$(informe_preflight demo-real)"
  grep -qF -- 'FUGA en ' "$pre"
  grep -qF -- '/app/Servicio.php:' "$pre"
  no_contiene "$pre" '/\.worktrees/'
  no_contiene "$pre" '/\.claude/'
  [ ! -e "$STRIX_LLAMADO" ]
  [[ "$stderr" == *"secretos detectados en la copia (no se envía nada al LLM)"* ]]
}

@test "regresion: un test con valor de prueba cubierto por la allowlist del operador no frena el escaneo" {
  d="$BATS_TEST_TMPDIR/demo-al"; repo_limpio "$d"
  escribir_valor "$d/tests/Feature/IngresoTest.php"
  versionar "$d" "test"
  allowlist_de_tests "$STRIX_GUARD_ALLOWLIST_DIR/demo-al.toml"
  run --separate-stderr "$SCRIPT" repo "$d"
  pre="$(informe_preflight demo-al)"
  grep -qF -- "allowlist aplicada: $STRIX_GUARD_ALLOWLIST_DIR/demo-al.toml" "$pre"
  grep -qF -- 'sin secretos detectados' "$pre"
  [ -f "$STRIX_LLAMADO" ]
}

@test "regresion: lo que queda fuera de la allowlist del operador sigue bloqueando" {
  d="$BATS_TEST_TMPDIR/demo-al2"; repo_limpio "$d"
  escribir_valor "$d/tests/Feature/IngresoTest.php"
  escribir_valor "$d/app/Servicio.php"
  versionar "$d" "test y servicio"
  allowlist_de_tests "$STRIX_GUARD_ALLOWLIST_DIR/demo-al2.toml"
  run --separate-stderr "$SCRIPT" repo "$d"
  [ "$status" -eq 3 ]
  pre="$(informe_preflight demo-al2)"
  grep -qF -- '/app/Servicio.php:' "$pre"
  no_contiene "$pre" 'IngresoTest'
  [ ! -e "$STRIX_LLAMADO" ]
}

```

Rojo:

```bash
bash $S/verificar.sh strix-preflight 1 --rojo '~/bin/carga-segura strix-preflight -- bash -c "bats --filter \"^(copia|regresion):\" strix-guard/tests/preflight-copia.bats"'
```

Esperado: sale 0 (el comando falla): `1..9` con 5 `not ok` (tests 1, 2, 4, 5 y 7) y 4 `ok`.

### 1b. Implementación (`strix-guard/strix-guard`)

1. Justo ANTES de `copiar_aislado() {` (`:228`), después del comentario que termina en «Un .envrc local con un PAT no
   se ingiere al sandbox.», añadir:

```bash
#
# Directorios de la RAIZ del repo que NO son codigo del sistema auditado:
# worktrees anidados de otras ramas (.worktrees/, con sus tests, docs y su
# propio .git) y herramientas de agentes (.claude/, .agents/: skills con
# ejemplos de curl). Se excluyen SIEMPRE, esten o no versionados: lo que no se copia no llega al LLM, asi que excluirlos no rebaja
# la proteccion (el gate de secretos del pre-push sigue viendolos en git).
# MEDIDO el 2026-11-29: 85 de 130 hallazgos del preflight en 5 repos venian de
# aqui y duplicaban el coste del escaneo. Solo en la RAIZ ("/.claude/"): un
# directorio homonimo mas adentro (app/.claude/) es contenido del sistema y se
# sigue copiando y revisando (fail closed). .superpowers NO esta aqui a
# proposito: sigue en `sensibles` (se excluye solo si no esta versionado).
DIRS_AJENOS=(.worktrees .claude .agents)

```

2. Dentro de `copiar_aislado`, justo DESPUÉS del cierre `)` del array `excl` (el que termina en
   `--exclude='.strix-guard-work'`, `:261-262`) y antes de `local -a sensibles=(`:

```bash

  local ajeno
  for ajeno in "${DIRS_AJENOS[@]}"; do
    excl+=(--exclude="/$ajeno/")
    if [[ -d "$src/$ajeno" && ! -L "$src/$ajeno" ]]; then
      log "copia: excluido directorio que no es codigo del sistema: $ajeno/"
    fi
  done
```

3. Dentro de `podar_excluidos` (`:364`), justo DESPUÉS del `rm -rf` de tres líneas que termina en
   `"${raiz:?}/public/build"` (`:383-385`) y antes del comentario «Ficheros .env locales NO versionados»:

```bash
  # Directorios de la raiz que no son codigo del sistema (ver DIRS_AJENOS):
  # mismo criterio que el --exclude="/<dir>/" del rsync (solo directorios).
  local ajeno
  for ajeno in "${DIRS_AJENOS[@]}"; do
    if [[ -d "$raiz/$ajeno" && ! -L "$raiz/$ajeno" ]]; then
      rm -rf -- "${raiz:?}/${ajeno:?}"
    fi
  done
```

No se cambia nada más: ni `sensibles` (`.superpowers` sigue ahí, con su regla de siempre), ni `--exclude='.claude/worktrees/'`,
ni los `find` de `.env` e ilegibles. `podar_excluidos` ya la llaman el camino sin rsync (`:346`) y `materializar_base`
(`:537`), así que el árbol de la base del modo diff queda cubierto sin tocar esas funciones.

4. Subir `PIN_FLOTA` en los dos tests (regla «Pin del escáner en este repo»).

### 1c. Verificación

```bash
bash $S/verificar.sh strix-preflight 1 '~/bin/carga-segura strix-preflight -- bash -c "bats --filter \"^(copia|regresion):\" strix-guard/tests/preflight-copia.bats"'
bash $S/verificar.sh strix-preflight 1 '~/bin/carga-segura strix-preflight -- bash -c "bats strix-guard/tests/ > .superpowers/minimax/strix-preflight/suite.tap 2>&1"; grep -q "^1\.\.298$" .superpowers/minimax/strix-preflight/suite.tap && ! grep "^not ok" .superpowers/minimax/strix-preflight/suite.tap | grep -vF -e "un secreto VERSIONADO en git tambien bloquea (gitleaks real)" -e "T2: solo se excluye un remoto configurado" -e "T2 (repro hallazgo 3)" -e "secreto: token en un commit devuelve 2 y lo reporta" && shellcheck -x strix-guard/strix-guard'
```

Esperado: 9/9 `ok`; suite `1..298` sin `not ok` fuera de los 4 preexistentes; shellcheck limpio.
Commit: `git commit --only -m "strix-guard: la copia para el LLM deja fuera worktrees anidados y herramientas de agentes, que frenaban el preflight sin ser código del sistema" -- strix-guard/strix-guard strix-guard/tests/preflight-copia.bats strix-guard/tests/instalar-hooks.bats strix-guard/tests/hallazgos-rango.bats`.

Criterios: con rsync, sin rsync y en la base del modo diff, la copia no contiene `.worktrees`, `.claude` ni `.agents`
de la raíz; cada uno presente deja una línea «copia: excluido directorio que no es codigo del sistema:
<dir>/» en stderr y ninguna si no existe; un `.claude` no raíz se copia y bloquea; un valor en `app/` bloquea (salida
3, Strix no se llama); lo cubierto por la allowlist pasa y lo no cubierto bloquea.

## Tarea 2 — El escáner encuentra las allowlists del operador aunque corra en un worktree

Archivos: `strix-guard/tests/preflight-copia.bats`, `strix-guard/strix-guard`, y la línea `PIN_FLOTA=` de los dos tests.

### 2a. Test (añadir AL FINAL de `strix-guard/tests/preflight-copia.bats`)

```bash
# --- Tarea 2: el directorio de allowlists cuando el escaner corre en un worktree

@test "dir: lanzado desde un worktree del repo de herramientas usa las allowlists del checkout principal" {
  herramientas_con_worktree
  mkdir -p "$HERR/strix-guard/allowlist"
  allowlist_de_tests "$HERR/strix-guard/allowlist/demo-dir.toml"
  d="$BATS_TEST_TMPDIR/demo-dir"; repo_limpio "$d"
  escribir_valor "$d/tests/Feature/IngresoTest.php"
  versionar "$d" "test"
  unset STRIX_GUARD_ALLOWLIST_DIR
  run --separate-stderr "$HERR_WT/strix-guard/strix-guard" repo "$d"
  pre="$(informe_preflight demo-dir)"
  grep -qF -- "allowlist aplicada: $HERR/strix-guard/allowlist/demo-dir.toml" "$pre"
  grep -qF -- 'sin secretos detectados' "$pre"
  [ -f "$STRIX_LLAMADO" ]
}

@test "dir: el gate de secretos (pre-push) lanzado desde un worktree usa el mismo directorio" {
  herramientas_con_worktree
  mkdir -p "$HERR/strix-guard/allowlist"
  allowlist_de_tests "$HERR/strix-guard/allowlist/demo-gate.toml"
  d="$BATS_TEST_TMPDIR/demo-gate"; repo_limpio "$d"
  escribir_valor "$d/tests/Feature/IngresoTest.php"
  versionar "$d" "test"
  unset STRIX_GUARD_ALLOWLIST_DIR
  run --separate-stderr "$HERR_WT/strix-guard/strix-guard" secreto "" "$d"
  [ "$status" -eq 0 ]
}

@test "dir: STRIX_GUARD_ALLOWLIST_DIR manda sobre el checkout principal" {
  herramientas_con_worktree
  mkdir -p "$HERR/strix-guard/allowlist"
  allowlist_de_tests "$HERR/strix-guard/allowlist/demo-env.toml"
  d="$BATS_TEST_TMPDIR/demo-env"; repo_limpio "$d"
  escribir_valor "$d/tests/Feature/IngresoTest.php"
  versionar "$d" "test"
  run --separate-stderr "$HERR_WT/strix-guard/strix-guard" repo "$d"
  [ "$status" -eq 3 ]
  grep -qF -- 'FUGA en ' "$(informe_preflight demo-env)"
  [ ! -e "$STRIX_LLAMADO" ]
}

@test "dir: desde el checkout principal se usa su propio directorio" {
  herramientas_con_worktree
  mkdir -p "$HERR/strix-guard/allowlist"
  allowlist_de_tests "$HERR/strix-guard/allowlist/demo-ppal.toml"
  d="$BATS_TEST_TMPDIR/demo-ppal"; repo_limpio "$d"
  escribir_valor "$d/tests/Feature/IngresoTest.php"
  versionar "$d" "test"
  unset STRIX_GUARD_ALLOWLIST_DIR
  run --separate-stderr "$HERR/strix-guard/strix-guard" repo "$d"
  grep -qF -- "allowlist aplicada: $HERR/strix-guard/allowlist/demo-ppal.toml" "$(informe_preflight demo-ppal)"
  [ -f "$STRIX_LLAMADO" ]
}

@test "dir: si el checkout principal no tiene directorio de allowlists el hallazgo bloquea con los defaults" {
  herramientas_con_worktree
  d="$BATS_TEST_TMPDIR/demo-sin"; repo_limpio "$d"
  escribir_valor "$d/tests/Feature/IngresoTest.php"
  versionar "$d" "test"
  unset STRIX_GUARD_ALLOWLIST_DIR
  run --separate-stderr "$HERR_WT/strix-guard/strix-guard" repo "$d"
  [ "$status" -eq 3 ]
  pre="$(informe_preflight demo-sin)"
  grep -qF -- 'FUGA en ' "$pre"
  [ ! -e "$STRIX_LLAMADO" ]
}

```

Rojo:

```bash
bash $S/verificar.sh strix-preflight 2 --rojo '~/bin/carga-segura strix-preflight -- bash -c "bats --filter \"^dir:\" strix-guard/tests/preflight-copia.bats"'
```

Esperado: sale 0 (el comando falla): `1..5` con 2 `not ok` (los dos primeros) y 3 `ok`.

### 2b. Implementación (`strix-guard/strix-guard`)

Sustituir la línea única (`:548` en la base; se habrá desplazado por la Tarea 1)

```bash
ALLOWLIST_DIR="${STRIX_GUARD_ALLOWLIST_DIR:-$DIR/allowlist}"
```

por:

```bash
# Directorio de las allowlists del operador. NO se versionan (.gitignore):
# solo existen en el checkout PRINCIPAL del repo de herramientas. Lanzado
# desde un worktree de ese repo, "$DIR/allowlist" esta vacio y el gate corria
# con los defaults internos sin decirlo (MEDIDO el 2026-11-29: strix-revisor
# desde su worktree, 87 de 130 hallazgos ya aceptados por el operador volvian
# a bloquear). Orden: 1) STRIX_GUARD_ALLOWLIST_DIR; 2) si este script vive en
# un worktree, el mismo subdirectorio del checkout principal, si existe;
# 3) "$DIR/allowlist". La ruta sale del git del PROPIO script, nunca del repo
# escaneado.
dir_allowlists() {
  if [[ -n "${STRIX_GUARD_ALLOWLIST_DIR:-}" ]]; then
    printf '%s\n' "$STRIX_GUARD_ALLOWLIST_DIR"; return 0
  fi
  local dir comun prefijo base
  dir="$(git_identidad -C "$DIR" rev-parse --path-format=absolute --git-dir 2>/dev/null)" || dir=""
  comun="$(git_identidad -C "$DIR" rev-parse --path-format=absolute --git-common-dir 2>/dev/null)" || comun=""
  if [[ -n "$dir" && -n "$comun" && "$dir" != "$comun" && "${comun##*/}" == ".git" ]]; then
    prefijo="$(git_identidad -C "$DIR" rev-parse --show-prefix 2>/dev/null)" || prefijo=""
    base="${comun%/.git}"
    [[ -z "$prefijo" ]] || base="$base/${prefijo%/}"
    if [[ -d "$base/allowlist" ]]; then
      printf '%s\n' "$base/allowlist"; return 0
    fi
  fi
  printf '%s\n' "$DIR/allowlist"
}
ALLOWLIST_DIR="$(dir_allowlists)"
```

`git_identidad` ya existe (`:143`, definida antes de este punto): no hereda `GIT_DIR`, no ejecuta fsmonitor ni hooks.
No se cambia `resolver_allowlist`, `cmd_secreto` ni `preflight_secretos`: todos leen `ALLOWLIST_DIR`.
En la cabecera del script, en el bloque de `STRIX_GUARD_ALLOWLIST_DIR` (`:48-55`), añadir al final de esa entrada dos
líneas de comentario: `#                             Sin la variable: el dir allowlist/ junto al script o, si` /
`#                             el script corre en un worktree, el del checkout principal.`
Subir `PIN_FLOTA` en los dos tests.

### 2c. Verificación

```bash
bash $S/verificar.sh strix-preflight 2 '~/bin/carga-segura strix-preflight -- bash -c "bats --filter \"^dir:\" strix-guard/tests/preflight-copia.bats"'
bash $S/verificar.sh strix-preflight 2 '~/bin/carga-segura strix-preflight -- bash -c "bats strix-guard/tests/ > .superpowers/minimax/strix-preflight/suite.tap 2>&1"; grep -q "^1\.\.303$" .superpowers/minimax/strix-preflight/suite.tap && ! grep "^not ok" .superpowers/minimax/strix-preflight/suite.tap | grep -vF -e "un secreto VERSIONADO en git tambien bloquea (gitleaks real)" -e "T2: solo se excluye un remoto configurado" -e "T2 (repro hallazgo 3)" -e "secreto: token en un commit devuelve 2 y lo reporta" && shellcheck -x strix-guard/strix-guard'
```

Esperado: 5/5 `ok`; suite `1..303` sin `not ok` fuera de los 4 preexistentes; shellcheck limpio.
Commit: `git commit --only -m "strix-guard: desde un worktree usa las allowlists del checkout principal, que es donde viven; antes corría con los defaults sin avisar" -- strix-guard/strix-guard strix-guard/tests/preflight-copia.bats strix-guard/tests/instalar-hooks.bats strix-guard/tests/hallazgos-rango.bats`.

Criterios: desde un worktree del repo de herramientas, `repo` y `secreto` aplican `<principal>/strix-guard/allowlist/<repo>.toml`;
`STRIX_GUARD_ALLOWLIST_DIR` sigue mandando; desde el checkout principal nada cambia; si el principal no tiene el
directorio, se usan los defaults y el hallazgo bloquea (salida 3, Strix no se llama).

## Tarea 3 — El informe de fuga dice qué se aplicó y qué agregar a la allowlist

Archivos: `strix-guard/tests/preflight-copia.bats`, `strix-guard/strix-guard`, `strix-guard/allowlist/README.md`, y la
línea `PIN_FLOTA=` de los dos tests.

### 3a. Test (añadir AL FINAL de `strix-guard/tests/preflight-copia.bats`)

```bash
# --- Tarea 3: el informe del preflight dice que agregar a la allowlist --------

@test "reporte: la fuga se resume por regla y carpeta, con su conteo" {
  d="$BATS_TEST_TMPDIR/demo-res"; repo_limpio "$d"
  escribir_valor "$d/tests/Feature/IngresoTest.php"
  escribir_valor "$d/tests/Feature/Panel/SalidaTest.php"
  escribir_valor "$d/docs/guia.md"
  escribir_valor "$d/raiz.txt"
  versionar "$d" "varios"
  run --separate-stderr "$SCRIPT" repo "$d"
  [ "$status" -eq 3 ]
  pre="$(informe_preflight demo-res)"
  grep -qF -- 'resumen por regla y carpeta (4 hallazgos):' "$pre"
  grep -qE -- '^ +2 +generic-api-key +tests/Feature$' "$pre"
  grep -qE -- '^ +1 +generic-api-key +docs$' "$pre"
  grep -qE -- '^ +1 +generic-api-key +\.$' "$pre"
  grep -qF -- "/tests/Feature/IngresoTest.php:" "$pre"
}

@test "reporte: con fuga tambien dice que allowlist se aplico y donde aceptar un falso positivo" {
  d="$BATS_TEST_TMPDIR/demo-donde"; repo_limpio "$d"
  escribir_valor "$d/app/Servicio.php"
  versionar "$d" "servicio"
  run --separate-stderr "$SCRIPT" repo "$d"
  [ "$status" -eq 3 ]
  pre="$(informe_preflight demo-donde)"
  grep -qF -- 'allowlist aplicada: (ninguna; defaults internos)' "$pre"
  grep -qF -- "allowlist del operador para este repo: $STRIX_GUARD_ALLOWLIST_DIR/demo-donde.toml" "$pre"
  grep -qF -- 'lo que no este en ella sigue bloqueando' "$pre"
}

@test "reporte: con allowlist parcial nombra el fichero aplicado y resume solo lo que quedo fuera" {
  d="$BATS_TEST_TMPDIR/demo-parcial"; repo_limpio "$d"
  escribir_valor "$d/tests/Feature/IngresoTest.php"
  escribir_valor "$d/app/Servicio.php"
  versionar "$d" "test y servicio"
  allowlist_de_tests "$STRIX_GUARD_ALLOWLIST_DIR/demo-parcial.toml"
  run --separate-stderr "$SCRIPT" repo "$d"
  [ "$status" -eq 3 ]
  pre="$(informe_preflight demo-parcial)"
  grep -qF -- "allowlist aplicada: $STRIX_GUARD_ALLOWLIST_DIR/demo-parcial.toml" "$pre"
  grep -qF -- 'resumen por regla y carpeta (1 hallazgos):' "$pre"
  grep -qE -- '^ +1 +generic-api-key +app$' "$pre"
  no_contiene "$pre" 'tests/Feature'
}

@test "reporte: el valor detectado nunca aparece en el informe ni en la salida" {
  d="$BATS_TEST_TMPDIR/demo-valor"; repo_limpio "$d"
  escribir_valor "$d/app/Servicio.php"
  escribir_curl "$d/docs/api.md"
  versionar "$d" "servicio"
  run --separate-stderr "$SCRIPT" repo "$d"
  [ "$status" -eq 3 ]
  pre="$(informe_preflight demo-valor)"
  no_contiene "$pre" "$(patron_api_key)"
  [[ "$output" != *"$(patron_api_key)"* ]]
  [[ "$stderr" != *"$(patron_api_key)"* ]]
  [ "$(stat -c '%a' "$pre")" = "600" ]
}
```

Rojo:

```bash
bash $S/verificar.sh strix-preflight 3 --rojo '~/bin/carga-segura strix-preflight -- bash -c "bats --filter \"^reporte:\" strix-guard/tests/preflight-copia.bats"'
```

Esperado: sale 0 (el comando falla): `1..4` con 3 `not ok` (los tres primeros) y 1 `ok`.

### 3b. Implementación (`strix-guard/strix-guard`)

1. Junto a las globales de la allowlist (después de `ALLOWLIST_IDENTIDAD=""`, `:97`):

```bash
# Fichero donde el operador aceptaria un falso positivo de este repo (el
# elegido o, si aun no existe, el del checkout principal). Solo para informes.
ALLOWLIST_SUGERIDA=""
```

2. En `resolver_allowlist`: al principio, entre `ALLOWLIST_ELEGIDA=""` y `ALLOWLIST_IDENTIDAD="(sin identidad)"`,
   añadir `  ALLOWLIST_SUGERIDA=""`; y al final sustituir

```bash
  if [[ -n "$elegido" ]]; then
    ALLOWLIST_ELEGIDA="$ALLOWLIST_DIR/$elegido.toml"
  fi
  return 0
```

por:

```bash
  if [[ -n "$elegido" ]]; then
    ALLOWLIST_ELEGIDA="$ALLOWLIST_DIR/$elegido.toml"
    ALLOWLIST_SUGERIDA="$ALLOWLIST_ELEGIDA"
  elif [[ -n "$principal" ]]; then
    ALLOWLIST_SUGERIDA="$ALLOWLIST_DIR/$principal.toml"
  fi
  return 0
```

   El orden de resolución NO cambia (ni una condición): solo se anota el fichero para el informe.

3. En `preflight_secretos`, en la rama `if (( rc == 2 )); then`, sustituir desde `python3 - "$sarif" <<'PY'` hasta la
   línea `printf 'sin valores: el informe de gitleaks va redactado\n'` (ambas incluidas) por:

```bash
          python3 - "$sarif" "$obj" <<'PY'
import collections, json, os, sys
try:
    with open(sys.argv[1], encoding="utf-8") as fh:
        doc = json.load(fh)
except Exception:
    doc = {}
raiz = os.path.realpath(sys.argv[2])
# Regla y ruta vienen del repo escaneado: sin caracteres de control, para que
# un nombre de fichero no pueda inventar lineas del informe.
def limpio(texto):
    return "".join(c if c.isprintable() else "?" for c in str(texto))
resumen = collections.Counter()
for run in doc.get("runs", []):
    for res in run.get("results", []):
        loc = (res.get("locations") or [{}])[0]
        phys = loc.get("physicalLocation") or {}
        uri = (phys.get("artifactLocation") or {}).get("uri", "?")
        linea = (phys.get("region") or {}).get("startLine", "")
        regla = limpio(res.get("ruleId", ""))
        print(f"  [{regla}] {limpio(uri)}:{linea}")
        ruta = os.path.realpath(uri) if os.path.isabs(uri) else os.path.normpath(uri)
        if ruta.startswith(raiz + os.sep):
            ruta = os.path.relpath(ruta, raiz)
        carpeta = "/".join(ruta.split(os.sep)[:-1][:2]) or "."
        resumen[(regla, limpio(carpeta))] += 1
# Solo regla, carpeta y conteo: es lo que el operador necesita para decidir
# que agregar a la allowlist. El valor detectado no se lee en ningun momento.
print(f"resumen por regla y carpeta ({sum(resumen.values())} hallazgos):")
for (regla, carpeta), n in sorted(resumen.items(), key=lambda kv: (-kv[1], kv[0])):
    print(f"  {n:4d}  {regla}  {carpeta}")
PY
        fi
        printf 'allowlist aplicada: %s\n' "$allowlist_origen"
        printf 'allowlist del operador para este repo: %s\n' \
          "${ALLOWLIST_SUGERIDA:-(sin identidad de repo: ver allowlist/README.md)}"
        printf 'un falso positivo se acepta agregando su ruta a esa allowlist (decision del operador); lo que no este en ella sigue bloqueando\n'
        printf 'sin valores: el informe de gitleaks va redactado\n'
```

   (La línea `fi` que cierra `if [[ -s "$sarif" ]]; then` es la que ya existe: en el resultado debe quedar UNA sola.)
   Las líneas por hallazgo (`  [regla] ruta:linea`) no cambian de formato. `PREFLIGHT_MOTIVO`, el mensaje de `error`,
   los `return 1` y el camino limpio (`:856-860`) NO se tocan: `strix-revisor` lee ese motivo del log.

4. `strix-guard/allowlist/README.md`: añadir AL FINAL del archivo una sección nueva con encabezado de nivel 2
   «Qué se copia para el LLM y dónde se buscan las allowlists (2026-11-29)» y este cuerpo (texto libre equivalente,
   mismos hechos):

```markdown
* La copia que `strix-guard repo|diff|rotacion` manda al LLM **no lleva** `.worktrees/`, `.claude/` ni `.agents/`
  de la raíz del repo (worktrees de otras ramas y herramientas de agentes: no son el sistema
  auditado). No hace falta —ni conviene— meterlos en una allowlist. Un directorio con ese nombre que no esté en la
  raíz sí se copia y se revisa.
* Este directorio no se versiona: las allowlists viven solo en el checkout principal. Si `strix-guard` se lanza desde
  un worktree del repo de herramientas, usa el `allowlist/` del checkout principal. `STRIX_GUARD_ALLOWLIST_DIR` manda
  sobre todo lo anterior.
* Cuando el preflight bloquea, el informe `.<nombre>-secretos-preflight.txt` trae, además de una línea por hallazgo,
  un «resumen por regla y carpeta» con conteos, la allowlist que se aplicó y el fichero del operador para ese repo.
  Aceptar un falso positivo es agregar su ruta (`paths`) a ese fichero; lo que no esté en él sigue bloqueando. No
  existe forma de saltarse el preflight.
```

5. Subir `PIN_FLOTA` en los dos tests.

### 3c. Verificación

```bash
bash $S/verificar.sh strix-preflight 3 '~/bin/carga-segura strix-preflight -- bash -c "bats --filter \"^reporte:\" strix-guard/tests/preflight-copia.bats"'
bash $S/verificar.sh strix-preflight 3 '~/bin/carga-segura strix-preflight -- bash -c "bats strix-guard/tests/ > .superpowers/minimax/strix-preflight/suite.tap 2>&1"; grep -q "^1\.\.307$" .superpowers/minimax/strix-preflight/suite.tap && ! grep "^not ok" .superpowers/minimax/strix-preflight/suite.tap | grep -vF -e "un secreto VERSIONADO en git tambien bloquea (gitleaks real)" -e "T2: solo se excluye un remoto configurado" -e "T2 (repro hallazgo 3)" -e "secreto: token en un commit devuelve 2 y lo reporta" && shellcheck -x strix-guard/strix-guard'
```

Esperado: 4/4 `ok`; suite `1..307` sin `not ok` fuera de los 4 preexistentes; shellcheck limpio.
Commit: `git commit --only -m "strix-guard: el informe de fuga del preflight agrupa por regla y carpeta y dice qué allowlist se aplicó, para decidir qué aceptar sin ver valores" -- strix-guard/strix-guard strix-guard/tests/preflight-copia.bats strix-guard/allowlist/README.md strix-guard/tests/instalar-hooks.bats strix-guard/tests/hallazgos-rango.bats`.

Criterios: con fuga el informe trae «resumen por regla y carpeta (N hallazgos):» con una línea `conteo regla carpeta`
por grupo (carpeta = dos primeros niveles relativos a la copia, `.` para la raíz), «allowlist aplicada: …»,
«allowlist del operador para este repo: <dir>/<repo>.toml» y la frase «lo que no este en ella sigue bloqueando»; el
valor no aparece en informe, stdout ni stderr; el informe queda en modo 600; la salida sigue siendo 3.

## Verificación final

```bash
bash $S/verificar.sh strix-preflight final '~/bin/carga-segura strix-preflight -- bash -c "bats strix-guard/tests/ > .superpowers/minimax/strix-preflight/suite.tap 2>&1"; grep -q "^1\.\.307$" .superpowers/minimax/strix-preflight/suite.tap && ! grep "^not ok" .superpowers/minimax/strix-preflight/suite.tap | grep -vF -e "un secreto VERSIONADO en git tambien bloquea (gitleaks real)" -e "T2: solo se excluye un remoto configurado" -e "T2 (repro hallazgo 3)" -e "secreto: token en un commit devuelve 2 y lo reporta" && shellcheck -x strix-guard/strix-guard && ~/bin/carga-segura strix-preflight -- red-team-fuzzer . && ~/bin/carga-segura strix-preflight -- universal-pattern-detector --with-semgrep . && test "$(git diff --name-only 88dafcd7b4f6063345d2d5b5ae94a3c5c1e6d992...HEAD | grep -v "^\.superpowers/minimax/strix-preflight/" | sort | tr "\n" " ")" = "strix-guard/allowlist/README.md strix-guard/strix-guard strix-guard/tests/hallazgos-rango.bats strix-guard/tests/instalar-hooks.bats strix-guard/tests/preflight-copia.bats "'
```

Esperado: sale 0. Suite `1..307` sin `not ok` fuera de los 4 preexistentes, shellcheck limpio (el pin lo comprueban dentro
de la suite los dos tests de `PIN_FLOTA`), `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` salen 0 y
`git diff --name-only 88dafcd…...HEAD` (sin el directorio del plan) es EXACTAMENTE `strix-guard/allowlist/README.md`,
`strix-guard/strix-guard`, `strix-guard/tests/hallazgos-rango.bats`, `strix-guard/tests/instalar-hooks.bats` (estos
dos, solo `PIN_FLOTA`) y `strix-guard/tests/preflight-copia.bats`.

## Fuera de alcance

- Cualquier forma de saltar o relajar el preflight (variable, opción, modo permisivo, `FALLO_ABIERTO` sobre secretos).
- Crear, editar, leer o copiar allowlists reales del operador. Los 9 hallazgos que quedan en `seguridad-graneros`,
  `atencionvecino` e `inventario-graneros` los decide César con el informe nuevo.
- `strix-guard/strix-revisor`, `strix-guard/README.md` y todo lo de la rama `feat/strix-revisor`.
- Desplegar al checkout vivo `/home/cesar/Dev/scripts` y propagar el pin `strix-guard.sha256` a los repos de la flota
  (cambiar el escáner cambia su sha256: despliegue y propagación son otra tarea). Aquí solo se sube `PIN_FLOTA`.
- Los 4 tests `not ok` preexistentes de la línea base.
- Excluir `.superpowers/` versionado (lo fija un test existente) y tocar `strix-guard/tests/gate-regression.bats`.
- Podar los `find` de `.env`/ilegibles dentro de `.worktrees/`, cambiar `sensibles`, el nombre de informes o workdirs,
  el hook `pre-push` o el instalador.
- Fusionar o rebasar `fix/strix-allowlist-por-repo`. Push, PR o CI.

PLAN_LISTO
