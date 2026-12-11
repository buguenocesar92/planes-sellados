# Plan: configsync-claude-free (revisión retrospectiva de PR #4 + correcciones)

Repo: `buguenocesar92/configsync`, rama `feature/claude-free`, PR #4 hacia `develop`.
La rama ya está construida (20 commits de septiembre). Antes de sellar se le fusionó `origin/develop` en `2f6aa6c` (que ya trae
el PR #5: validación del manifiesto, CI más estricto y `.gitleaks.toml`), sin conflictos. Este plan describe lo que
la rama debe cumplir y añade tres tareas correctivas pequeñas. La base de la revisión es la punta de `origin/develop`.

## Diagnóstico

- `bin/claude-free` (162 líneas, nuevo): lanzador de una sesión de Claude Code contra un modelo gratuito de OpenRouter
  vía claude-code-router (CCR) efímero.
  - `:34-44` barrera municipal sin bandera de escape (sale 12; usa `cs_or_es_municipal`).
  - `:46-49` clave de OpenRouter desde `cs_or_leer_clave` (sale 9 si falta o no es 600).
  - `:53-59` resuelve un Node >= 22 y lo antepone solo al `PATH` del hijo. **`:59`** hace
    `export PATH="$(dirname "$node_bin"):$PATH"` (SC2155: un fallo de `dirname` queda tapado por el `export`).
  - `:61-75` CCR con versión clavada (sale 15) y puerto libre sin reutilizar ni matar nada (sale 14).
  - `:82-97` catálogo leído una vez; modelo ausente o no disponible sale 13, sin caer al respaldo pago.
  - `:103` borra el estado al entrar; `:129-138` mata CCR y borra el estado al salir (`trap … EXIT INT TERM`).
  - `:145-149` espera el gateway (sale 16). **`:154`** `export ANTHROPIC_BASE_URL="http://127.0.0.1:$(cs_free_puerto)"`
    (SC2155). `:159` manda al gateway el token local de sesión, no la clave.
- `lib/free.sh` (313 líneas, nuevo): config de CCR por `jq` con la clave como referencia `$OPENROUTER_API_KEY`
  (`:59`), observabilidad apagada (`:63-67`), estado aislado (`:158-169`), borrado del estado con guarda de enlaces
  (`:256-278`), token local de 32 caracteres de `/dev/urandom` (`:307-313`).
- `lib/openrouter.sh:240-252`: `cs_or_es_municipal` mira además el home de `passwd`, para que desviar `$HOME` no
  saque un repo de `~/Dev` de la red municipal.
- `bin/claude-eficiencia-instalar:33-37` instala `claude-free` y `lib/free.sh` en `~/bin`.
- Tests que trae la rama: `tests/test_free.sh` (300 líneas), `tests/test_claude_free.sh` (49),
  `tests/test_instalar.sh:337-353` (ejecuta la copia **instalada** y exige salida 12 en un repo municipal).
- **Basura versionada:** el commit `623abe2` añadió `.old_contexto`, `.old_guard_contexto`, `.old_instalar`,
  `.old_linea_base` y `.old_metricas` en la raíz. Son listas de nombres de tests (salida de corridas), no código ni
  documentación; ningún archivo del repo los referencia.
- **CI:** `.github/workflows/ci.yml` (de develop, PR #5) corre shellcheck `-S style` sobre una lista explícita de
  binarios que no incluye `bin/claude-free`, y `bash -n` tampoco lo cubre. `lib/free.sh` sí entra por `lib/*.sh`.
  Con `shellcheck -S style -x -e SC2034 bin/claude-free` hoy salen dos SC2155 (`:59`, `:154`) y dos SC1091 (info,
  `:25-26`, el `source` de ruta dinámica; mismo caso que `bin/claude-openrouter`, que lo resolvió con
  `# shellcheck disable=SC1090` y el motivo).
- Medido el 10-dic tras el merge de develop (`2f6aa6c`): `tests/run.sh` → `Todo verde.`; shellcheck con los flags
  del CI rc 0 (tests a `-S warning` incluidos); gitleaks `no leaks found`; `red-team-fuzzer .` 0 hallazgos; `universal-pattern-detector --with-semgrep .` 0 hallazgos (rc 0; analiza el diff
  contra develop y en `2f6aa6c` reportó 0 archivos analizados, así que su verde vale poco). Lo único
  que el CI no mira es `bin/claude-free`.
- Riesgo de datos (informado, no se cambia aquí): los modelos gratuitos de OpenRouter pueden usar los prompts, que son
  código del repo. La barrera municipal lo impide para Graneros; para Hefesto y personal es decisión de César.
- GitHub Actions de `buguenocesar92` no corre por facturación; César aceptó la suite local como evidencia (10-dic).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son correcciones puntuales (borrar basura, dos `export` y una línea del CI) sobre un lanzador lineal; no hay variación ni acoplamiento que lo pidan.

## Tarea 1: el lanzador ya construido (solo verificar)

No se toca `lib/free.sh`, `lib/openrouter.sh` ni los tests existentes.

Criterios. A nivel del lanzador completo (`tests/test_claude_free.sh:15-41`, `tests/test_instalar.sh:337-353`):
barrera municipal (12), clave (9), CCR ausente o de otra versión (15) y copia instalada funcional. A nivel de función,
en `lib/free.sh` (`tests/test_free.sh`): Node >= 22 (15), puerto ocupado (14), modelo ausente o no disponible (13),
espera del gateway (16), clave nunca literal en el config y borrado de estado con guarda de enlaces. Que el lanzador
propague 13, 14 y 16 y el `trap` de limpieza no tiene test de extremo a extremo (ver «Fuera de alcance").

Verificación:
- `bash $S/verificar.sh configsync-claude-free 1 'LC_ALL=C.UTF-8 bash tests/test_free.sh'` → exit 0.
- `bash $S/verificar.sh configsync-claude-free 1 'LC_ALL=C.UTF-8 bash tests/test_claude_free.sh'` → exit 0.
- `bash $S/verificar.sh configsync-claude-free 1 'LC_ALL=C.UTF-8 bash tests/test_instalar.sh'` → exit 0.

## Tarea 2: sacar la basura `.old_*` de la raíz

Archivos: los cinco `.old_*` (borrar del repo) y `.gitignore` (añadir una línea `/.old_*` al final, con el comentario
`# Salidas de corridas de tests: nunca se versionan.` en la línea anterior).

Test (archivo nuevo completo `tests/test_sin_basura.sh`, escrito primero):

```bash
#!/usr/bin/env bash
# La raiz del repo no versiona salidas de corridas de tests (.old_*).
set -uo pipefail
CS_ROOT="${CS_ROOT:-$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)}"
export CS_ROOT
source "$CS_ROOT/tests/helpers.sh"

if ! git -C "$CS_ROOT" rev-parse --git-dir >/dev/null 2>&1; then
    printf '  FALLA no es un checkout git\n'
    exit 1
fi

versionados="$(git -C "$CS_ROOT" ls-files -- '.old_*' | wc -l | tr -d ' ')"
assert_eq "0" "$versionados" "no hay archivos .old_* versionados en la raiz"

fuente="$(git -C "$CS_ROOT" -c core.excludesFile=/dev/null check-ignore -v -- .old_prueba 2>/dev/null | cut -d: -f1)"
assert_eq ".gitignore" "$fuente" ".gitignore del repo ignora los .old_* de la raiz"

assert_eq "1" "$(grep -cxF '/.old_*' "$CS_ROOT/.gitignore")" ".gitignore tiene exactamente la regla /.old_* anclada a la raiz"

exit "$CS_TESTS_FAILED"
```

Verificación:
1. Con el test escrito y antes de borrar:
   `bash $S/verificar.sh configsync-claude-free 2 --rojo 'o=$(LC_ALL=C.UTF-8 bash tests/test_sin_basura.sh 2>&1); printf "%s\n" "$o"; n=$(grep -c "^  FALLA " <<<"$o"); echo "fallas=$n"; [[ $n -ne 3 ]]'`
   (`--rojo` exige `fallas=3`).
2. Desde la raíz del worktree: `git rm -q -- .old_contexto .old_guard_contexto .old_instalar .old_linea_base .old_metricas` y editar
   `.gitignore`.
3. `bash $S/verificar.sh configsync-claude-free 2 'LC_ALL=C.UTF-8 bash tests/test_sin_basura.sh'` → exit 0.
4. Commit desde la raíz del worktree (con `--only` y rutas; los borrados funcionan porque siguen en HEAD):
   `git add -- tests/test_sin_basura.sh .gitignore` y `git commit --only -m "Sacar del repo las salidas .old_* de corridas de tests" -- tests/test_sin_basura.sh .gitignore .old_contexto .old_guard_contexto .old_instalar .old_linea_base .old_metricas`.

## Tarea 3: `bin/claude-free` limpio en shellcheck y cubierto por el CI

Archivos: `bin/claude-free`, `.github/workflows/ci.yml`, test nuevo `tests/test_ci_claude_free.sh`.

Test, escrito primero (archivo completo):

```bash
#!/usr/bin/env bash
# bin/claude-free entra en las puertas del CI y las pasa.
set -uo pipefail
CS_ROOT="${CS_ROOT:-$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)}"
export CS_ROOT
source "$CS_ROOT/tests/helpers.sh"

CI="$CS_ROOT/.github/workflows/ci.yml"

grep -qE '^[[:space:]]*bin/claude-openrouter bin/claude-free \\$' "$CI"
assert_eq 0 $? "el shellcheck -S style del CI incluye bin/claude-free"

grep -qE '^[[:space:]]*bash -n bin/claude-free$' "$CI"
assert_eq 0 $? "el CI revisa la sintaxis de bin/claude-free"

if command -v shellcheck >/dev/null 2>&1; then
    shellcheck --norc -S style -x -e SC2034 "$CS_ROOT/bin/claude-free" >/dev/null 2>&1
    assert_eq 0 $? "bin/claude-free pasa shellcheck -S style"
else
    printf '  FALLA shellcheck no esta instalado\n'
    CS_TESTS_FAILED=$((CS_TESTS_FAILED + 1))
fi

LANZ="$CS_ROOT/bin/claude-free"
assert_eq "2" "$(grep -cE '^[[:space:]]*#[[:space:]]*shellcheck[[:space:]]+disable=' "$LANZ")" "solo dos directivas de shellcheck en bin/claude-free"
assert_eq "2" "$(grep -cx '# shellcheck disable=SC1090,SC1091' "$LANZ")" "las directivas solo apagan SC1090 y SC1091"
assert_eq "0" "$(grep -cE '^[[:space:]]*export[[:space:]]+[A-Za-z_][A-Za-z0-9_]*=.*\$\(' "$LANZ")" "ningun export asigna una sustitucion de comando (SC2155)"
assert_eq "0" "$(find "$CS_ROOT" -maxdepth 2 -name .shellcheckrc -not -path '*/.git/*' | wc -l | tr -d ' ')" "sin .shellcheckrc que apague avisos"

exit "$CS_TESTS_FAILED"
```

Contratos:
- `bin/claude-free:25-26`: antes de **cada** `source` (una directiva por `source`, nunca global del archivo), el
  comentario `# La libreria se elige en tiempo de ejecucion (copia instalada o repo): el linter no puede seguirla.` y
  la directiva `# shellcheck disable=SC1090,SC1091`. Aquí sale SC1091 (sufijo fijo sobre un directorio variable), no
  SC1090 como en `bin/claude-openrouter`; por eso van las dos. No usar `# shellcheck source=…`.
- La línea `export PATH="$(dirname "$node_bin"):$PATH"` (`:59` en `2f6aa6c`) pasa a `node_dir="$(dirname "$node_bin")"`
  en una línea y `export PATH="$node_dir:$PATH"` en la siguiente.
- La línea `export ANTHROPIC_BASE_URL="http://127.0.0.1:$(cs_free_puerto)"` (`:154` en `2f6aa6c`) pasa a
  `ANTHROPIC_BASE_URL="http://127.0.0.1:$(cs_free_puerto)"` y luego `export ANTHROPIC_BASE_URL`.
- Los números de línea son los de `2f6aa6c`: identificar cada línea por su contenido, porque las directivas de
  `:25-26` desplazan las siguientes.
- `.github/workflows/ci.yml`: en el paso de shellcheck, la línea `bin/claude-openrouter \` pasa a
  `bin/claude-openrouter bin/claude-free \`; en el paso «Sintaxis de los binarios y los hooks», una línea nueva
  `bash -n bin/claude-free` después de `bash -n bin/claude-openrouter`. Nada más del workflow cambia.
- Prohibido crear `.shellcheckrc` o cualquier directiva de shellcheck fuera de las dos de `:25-26`.
- Sin cambio de comportamiento: los tests de la Tarea 1 siguen en verde.

Verificación:
1. Rojo, con el test escrito y antes de tocar nada:
   `bash $S/verificar.sh configsync-claude-free 3 --rojo 'o=$(LC_ALL=C.UTF-8 bash tests/test_ci_claude_free.sh 2>&1); printf "%s\n" "$o"; n=$(grep -c "^  FALLA " <<<"$o"); echo "fallas=$n"; [[ $n -ne 6 ]]'`
   (`--rojo` exige `fallas=6`: hoy fallan las dos del CI, la de shellcheck y las tres de directivas/`export`; la de
   `.shellcheckrc` pasa).
2. Verde: `bash $S/verificar.sh configsync-claude-free 3 'LC_ALL=C.UTF-8 bash tests/test_ci_claude_free.sh'` → exit 0.
3. `bash $S/verificar.sh configsync-claude-free 3 'LC_ALL=C.UTF-8 bash tests/test_free.sh && LC_ALL=C.UTF-8 bash tests/test_claude_free.sh && LC_ALL=C.UTF-8 bash tests/test_instalar.sh'` → exit 0.
4. `bash $S/verificar.sh configsync-claude-free 3 'python3 -c "import yaml; yaml.safe_load(open(\".github/workflows/ci.yml\"))"'` → exit 0
   (PyYAML está instalado en el Xeon el 10-dic; si faltara, se anota «PyYAML ausente» en `bloqueo.md` y no se instala nada).
5. Commit: `git add -- tests/test_ci_claude_free.sh` y luego
   `git commit --only -m "Cubrir bin/claude-free en el shellcheck y la sintaxis del CI" -- bin/claude-free .github/workflows/ci.yml tests/test_ci_claude_free.sh`.

## Tarea 4: la clave de OpenRouter no llega al proceso `claude` (correctiva, seguridad)

Diagnóstico: `bin/claude-free:117` hace `export OPENROUTER_API_KEY="$clave"` antes de arrancar CCR (`:140`), y la
variable sigue exportada cuando se lanza `"$(cs_or_claude_bin)" "$@"` (`:162`). El agente de esa sesión corre contra un
modelo gratuito cuyo proveedor puede quedarse con los prompts, y puede leer su entorno (`env`, `printenv`) con la
herramienta Bash: la clave viajaría al proveedor. Esto anula lo que `:155-158` protege (que la clave no vaya al puerto
local). Riesgo residual que esta tarea no cierra: con el mismo uid, el agente puede leer la clave desde
`/proc/<pid de CCR>/environ` y desde el SQLite de `~/.config/configsync/ccr` mientras dura la sesión. Esta tarea quita
solo la vía trivial (`env`/`printenv`). Los números son los de `2f6aa6c`: ubicar las líneas por su texto, no por número (la Tarea 3 las desplaza).

Archivos: `bin/claude-free` y test nuevo `tests/test_claude_free_clave.sh`.

Test, escrito primero (archivo completo):

```bash
#!/usr/bin/env bash
# La clave de OpenRouter solo va al entorno de CCR, nunca al de claude: el agente
# de la sesion puede leer su entorno y el proveedor gratuito puede quedarse con
# los prompts.
set -uo pipefail
CS_ROOT="${CS_ROOT:-$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)}"
export CS_ROOT
source "$CS_ROOT/tests/helpers.sh"

LANZ="$CS_ROOT/bin/claude-free"

assert_eq "0" "$(grep -cE '^[[:space:]]*export[[:space:]]+OPENROUTER_API_KEY' "$LANZ")" \
    "la clave no se exporta al entorno de claude"
assert_eq "1" "$(grep -cF 'OPENROUTER_API_KEY="$clave" "$(cs_free_ccr_bin)" start >/dev/null 2>&1 &' "$LANZ")" \
    "la clave solo va en el entorno de CCR"
assert_eq "1" "$(grep -cxF 'unset OPENROUTER_API_KEY' "$LANZ")" \
    "se descarta una clave heredada del shell"
assert_eq "0" "$(grep -cE '^[[:space:]]*(export|declare[[:space:]]+-[a-zA-Z]*x)[^#]*\$\{?clave' "$LANZ")" \
    "ningun export ni declare -x lleva la clave"

exit "$CS_TESTS_FAILED"
```

Contratos (en `bin/claude-free`, ubicando cada línea por su texto):
- Borrar la línea `export OPENROUTER_API_KEY="$clave"` (y su línea en blanco sobrante si queda doble).
- Justo después de `done < <(cs_free_entorno_ccr)`, una línea en blanco, el comentario
  `# La clave no entra al entorno del shell: claude (y el agente) lo heredarian.` y la línea `unset OPENROUTER_API_KEY`.
- La línea `"$(cs_free_ccr_bin)" start >/dev/null 2>&1 &` pasa a
  `OPENROUTER_API_KEY="$clave" "$(cs_free_ccr_bin)" start >/dev/null 2>&1 &`.
- Nada más cambia. Los comentarios de `:119-128` que hablan de la clave siguen valiendo (CCR la sigue recibiendo).

Verificación:
1. Rojo: `bash $S/verificar.sh configsync-claude-free 4 --rojo 'o=$(LC_ALL=C.UTF-8 bash tests/test_claude_free_clave.sh 2>&1); printf "%s\n" "$o"; n=$(grep -c "^  FALLA " <<<"$o"); echo "fallas=$n"; [[ $n -ne 4 ]]'` (`--rojo` exige `fallas=4`).
2. Aplicar los contratos.
3. `bash $S/verificar.sh configsync-claude-free 4 'LC_ALL=C.UTF-8 bash tests/test_claude_free_clave.sh'` → exit 0.
4. `bash $S/verificar.sh configsync-claude-free 4 'LC_ALL=C.UTF-8 bash tests/test_free.sh && LC_ALL=C.UTF-8 bash tests/test_claude_free.sh && LC_ALL=C.UTF-8 bash tests/test_instalar.sh && LC_ALL=C.UTF-8 bash tests/test_ci_claude_free.sh'` → exit 0.
5. `git add -- tests/test_claude_free_clave.sh` y
   `git commit --only -m "claude-free: la clave de OpenRouter va solo a CCR, no al entorno de la sesion" -- bin/claude-free tests/test_claude_free_clave.sh`.

## Verificación final

Exactamente las puertas del CI de develop, en local:
- `bash $S/verificar.sh configsync-claude-free final 'LC_ALL=C.UTF-8 bash tests/run.sh'` → `Todo verde.`, exit 0.
- `bash $S/verificar.sh configsync-claude-free final 'shellcheck --norc -S style -x -e SC2034 bin/configsync bin/claude-eficiencia bin/claude-eficiencia-instalar bin/claude-openrouter bin/claude-free lib/*.sh hooks/*.sh systemd/install.sh && shellcheck --norc -S warning -x tests/*.sh'` → exit 0.
- `bash $S/verificar.sh configsync-claude-free final 'bash -n bin/configsync bin/claude-eficiencia bin/claude-eficiencia-instalar && bash -n bin/claude-openrouter && bash -n bin/claude-free && bash -n hooks/guard-contexto.sh'` → exit 0.
- `bash $S/verificar.sh configsync-claude-free final 'gitleaks version && gitleaks detect --source . --no-banner --redact'` → exit 0
  (en el Xeon hay gitleaks 8.30.1, no la 8.18.4 del CI: se acepta y queda anotado por la salida de `gitleaks version`;
  no se instala nada).
- `bash $S/verificar.sh configsync-claude-free final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh configsync-claude-free final 'universal-pattern-detector --with-semgrep .'` → exit 0.

Si una puerta final falla en un archivo que este plan no toca, no se edita: se anota en `bloqueo.md` con
archivo:línea y la salida, y queda para decisión del arquitecto.

## Reglas de trabajo

- Antes de cualquier verificación: `export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Sin Docker. No cambies `CARGA_MAX_*` ni otra variable de carga-segura. Sin red salvo lo que ya haga la suite.
- Commits en español, sin atribución a IA. No commitees nada bajo `.superpowers/`.
- No toques `lib/free.sh`, `lib/openrouter.sh`, `docs/` ni los tests existentes.
- Orden: Tareas 1, 2, 3, 4 y la final.

## Fuera de alcance

- Probar `claude-free` contra un CCR real (`lib/free.sh:21-24` lo declara sin verificar; CCR no está instalado).
- Cambiar la versión clavada de CCR, el puerto por defecto o la política de modelos.
- Endurecer otras partes del workflow (`fetch-depth`, fijar acciones por SHA).
- Test de extremo a extremo con un `claude` falso que vuelque su entorno y compruebe que `OPENROUTER_API_KEY` no
  aparece y que `ANTHROPIC_AUTH_TOKEN` no es la clave (la Tarea 4 solo lo comprueba leyendo el texto del lanzador).
- Cerrar la lectura de la clave por `/proc/<pid de CCR>/environ` o por el SQLite de CCR durante la sesión: decisión
  pendiente de César (opciones: CCR con otro uid, clave de OpenRouter dedicada a `claude-free` con límite de crédito
  bajo, o rotación de la clave).
- Tests de extremo a extremo del lanzador para las salidas 13, 14 y 16 y para el `trap` de limpieza (necesitan un CCR
  falso que levante un puerto; quedan para otro plan).
- Avisar al arrancar que el proveedor gratuito puede usar los prompts (los dos `printf` que siguen a `cs_free_esperar_gateway` en `bin/claude-free` solo dicen
  «gratuito»): decisión pendiente de César. Afecta a Hefesto y a repos personales; Graneros ya está bloqueado.
- Los planes y specs de `docs/superpowers/` que trae la rama (son de la era SDD y quedan como documentación).

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. Las objeciones de la ronda 5 (riesgo residual de la clave por `/proc` y SQLite, un
assert más contra `export`/`declare -x` de la clave y `--norc` en la puerta final) quedaron incorporadas; no queda
ninguna objeción mayor abierta. Se sella con `ARQ_CRITICA_PLAN=0` según el brief del 10-dic.

PLAN_LISTO
