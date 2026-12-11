# Plan: excepción acotada de strix-guard para portafolio-backend (2 valores exactos) y su test de tope

Repo `scripts` (personal, `buguenocesar92/scripts`). Worktree `~/ai-worktrees/scripts-allowlist-portafolio`, rama
`bugfix/claude-allowlist-portafolio-backend`, desde `5d9961e` (la versión de strix-guard instalada en
`~/Dev/scripts`, rama `feature/mavis-gate-wrapper-v2-2026-10-20`). **Zona sensible (gate de secretos): construye
Codex (`codex exec -s workspace-write`; sonnet solo si Codex no tiene cuota, declarado en el informe), nunca MiniMax.**

## Datos de cliente: no

Dos valores ficticios o públicos del portafolio propio de César; ningún dato de clientes ni de Graneros.

## Autorización

César la aprobó el 2026-12-03 en respuesta directa al arquitecto: excepción acotada, sin desactivar el gate ni
ampliar el patrón, más un test que falle si la excepción cubre más.

## Diagnóstico

- El primer push de `portafolio-backend` revisa todos los commits que el remoto no tiene. El remoto está vacío, así
  que revisa la historia completa (`.githooks/pre-push`, rango `<sha> --not --remotes=origin`; `strix-guard`,
  `cmd_secreto`, líneas 1149-1240). Gitleaks marca 3 lugares con `generic-api-key`, y ninguno es un secreto:
  1. `.claude/skills/laravel-best-practices/rules/config.md:35` y `.agents/skills/laravel-best-practices/rules/config.md:35`:
     el ejemplo ficticio de la documentación de Laravel Boost (`STRIPE_SECRET=` con un valor de ejemplo).
  2. `tests/Feature/EscaladaDeRolesTest.php:120`: la contraseña de fixture heredada de `hefesto-scaffold`, que ya es
     pública en ese repo. Se corrige en el test (carril aparte), pero sigue en la historia.
- `cmd_secreto` carga `allowlist/<basename del toplevel>.toml` si existe. El push se hace desde el checkout principal
  `~/Dev/personal/portafolio-backend`, así que el nombre es `portafolio-backend.toml`.
- Convención del directorio (`allowlist/README.md` y `tests/preflight-allowlist.bats`, casos f, g y j): solo por
  VALOR EXACTO anclado. `paths` silencia la ruta entera, y `condition = "AND"` es un no-op medido.

## Evidencia de que los 2 valores son de ejemplo (condición del coordinador, 3-dic)

Medido por el arquitecto en `~/Dev/personal/portafolio-backend` con `git log --all -S'<valor>' --name-only` y
`git grep -F` sobre las 19 ramas locales (se citan solo rutas y commits, nunca el valor):

- **Valor 1 (ejemplo de Boost).** Un solo commit: `6ea8958` (2026-11-29, importación inicial). Rutas:
  `.claude/skills/laravel-best-practices/rules/config.md` y `.agents/skills/laravel-best-practices/rules/config.md`.
  No está bajo `tests/`: es documentación de terceros, copia literal de
  `vendor/laravel/boost/.ai/laravel/skill/laravel-best-practices/rules/config.md`, donde aparece como ejemplo de lo
  que NO se debe hacer («A plaintext .env file committed to the repository»). Tiene 14 caracteres: no tiene la
  longitud ni la forma de una clave real de Stripe, y nunca se usó en `.env`, config ni código de la aplicación.
- **Valor 2 (fixture del scaffold).** Un solo commit: `6ea8958`. Ruta única: `tests/Feature/EscaladaDeRolesTest.php`.
  Es la misma contraseña de prueba de `hefesto-scaffold/tests/Feature/EscaladaDeRolesTest.php` (pública en ese
  repo); no es la clave de ninguna cuenta.

Medido también: las copias difieren del archivo de vendor solo en 2 líneas en blanco que agrega `boost:install`
(alrededor del ejemplo); sin líneas en blanco, el contenido es idéntico. El coordinador aceptó la excepción con la
condición de que (k) lo verifique.

El valor 1 queda fuera de la letra de la condición («solo bajo tests/ o database/factories»), pero cumple su
propósito: no es una credencial de ningún servicio, viene de un paquete de terceros y no se puede editar sin que
`boost:install` lo reponga. El arquitecto se lo declaró al coordinador antes de sellar. Si el coordinador o César
no lo aceptan, este carril se detiene y el valor 1 no se exceptúa.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: es un archivo de configuración y un test.

## Tarea 1 — El test de tope (rojo primero)

Agrega al final de `strix-guard/tests/preflight-allowlist.bats`, tal cual:

```bash
@test "preflight (k): la allowlist instalada para portafolio-backend tiene exactamente sus 2 valores y ningun atajo" {
  real="$ALLOWLIST_OPERADOR/portafolio-backend.toml"
  # Unico salto declarado: sin allowlist de operador Y sin pedirla explicitamente (CI de GitHub).
  # En el Xeon se corre con STRIX_GUARD_ALLOWLIST_DIR_REAL y ahi la falta es un fallo.
  if [ ! -f "$real" ] && [ -z "${STRIX_GUARD_ALLOWLIST_DIR_REAL:-}" ]; then
    skip "sin allowlist de operador instalada (CI)"
  fi
  [ -f "$real" ] || { echo "falta la allowlist aprobada: $real" >&2; return 1; }
  # Permisos de operador: nadie mas la lee.
  [ "$(stat -c %a "$real")" = "600" ]
  # Estructura EXACTA, parseada como TOML (no por grep: otra sintaxis TOML no se cuela).
  # Solo title, description, [extend] useDefault = true y [allowlist] con description,
  # paths = [] y 2 regexes anclados ^...$. Cualquier otra clave o tabla ([[rules]],
  # [[allowlists]], stopwords, condition, regexTarget, commits, targetRules...) falla.
  # Imprime solo la huella de los 2 valores ordenados, nunca los valores.
  huella="$(python3 -I - "$real" <<'PY'
import hashlib, sys, tomllib
with open(sys.argv[1], 'rb') as f:
    d = tomllib.load(f)
def falla(m):
    print(m, file=sys.stderr)
    sys.exit(1)
if set(d) - {'title', 'description', 'extend', 'allowlist'}:
    falla('claves o tablas de primer nivel no permitidas')
if d.get('extend') != {'useDefault': True}:
    falla('extend debe ser exactamente useDefault = true')
a = d.get('allowlist')
if not isinstance(a, dict) or set(a) - {'description', 'paths', 'regexes'}:
    falla('allowlist con claves no permitidas')
if a.get('paths', []) != []:
    falla('usa paths: silencia la ruta entera')
r = a.get('regexes')
if not isinstance(r, list) or len(r) != 2 or not all(
        isinstance(x, str) and x.startswith('^') and x.endswith('$') for x in r):
    falla('no son exactamente 2 valores anclados ^...$')
print(hashlib.sha256(('\n'.join(sorted(r)) + '\n').encode()).hexdigest())
PY
)" || return 1
  # Son los 2 aprobados (huella de las lineas ^valor$ ordenadas; los valores no se escriben aqui).
  [ "$huella" = "c48a0a95fae6d842a9dcf7a0f3c60d5c9eb6848415b262acaca117eb0cc7310b" ]
  # El valor de Boost solo se exceptua mientras las copias sean el ejemplo upstream fijado:
  # composer.lock en laravel/boost v2.7.0 (b19e98a8637c...), el archivo de vendor con la huella
  # medida de esa version, y las copias iguales a vendor sin lineas en blanco (boost:install
  # solo agrega lineas en blanco). Fijar vendor evita que se alteren juntos vendor y copias.
  B="${PORTAFOLIO_BACKEND_DIR:-/home/cesar/Dev/personal/portafolio-backend}"
  git -C "$B" cat-file -e '6ea8958^{commit}' || { echo "el checkout $B no tiene el commit 6ea8958" >&2; return 1; }
  python3 -I - "$B/composer.lock" <<'PY' || return 1
import json, sys
d = json.load(open(sys.argv[1]))
p = [x for x in d.get('packages', []) + d.get('packages-dev', []) if x['name'] == 'laravel/boost']
ok = len(p) == 1 and p[0]['version'] == 'v2.7.0' and p[0]['source']['reference'] == 'b19e98a8637cb69b2aab7b5b6c5fe9e2c79d182f'
sys.exit(0 if ok else 1)
PY
  ref="$B/vendor/laravel/boost/.ai/laravel/skill/laravel-best-practices/rules/config.md"
  [ -f "$ref" ] || { echo "falta la referencia upstream: $ref" >&2; return 1; }
  norm() { grep -v '^[[:space:]]*$' "$1" | sha256sum | cut -c1-64; }
  [ "$(norm "$ref")" = "9c831924f6d0185cccc4b802d53e69c278ce85577d6405755b0a43434c57c344" ] \
    || { echo "vendor/laravel/boost no es el de v2.7.0 medido" >&2; return 1; }
  for c in .claude .agents; do
    copia="$B/$c/skills/laravel-best-practices/rules/config.md"
    [ "$(norm "$copia")" = "$(norm "$ref")" ] || { echo "la copia $c ya no es el ejemplo de Boost" >&2; return 1; }
  done
  # Y no-regresion: con esta allowlist, una clave con forma de token SIGUE bloqueando.
  cp "$real" "$STRIX_GUARD_ALLOWLIST_DIR/repo-nr-k.toml"
  d="$(repo_con_clave repo-nr-k 'tests/Feature/AccesoTest.php')"
  run --separate-stderr "$SCRIPT" repo "$d"
  [ "$status" -eq 3 ]
}
```

(`repo_con_clave` y `ALLOWLIST_OPERADOR` ya existen en el archivo. La huella es la de las dos líneas `^valor$`
ordenadas; la calculó el arquitecto y la comprobó con el mismo código Python sobre el bloque TOML de la Tarea 2.
La huella de vendor la midió el arquitecto el 4-dic sobre laravel/boost v2.7.0 instalado en el backend.)

Antes del rojo, con `verificar.sh allowlist-portafolio-backend 1 '<comando>'` (sin `--rojo`), se demuestra que la
allowlist todavía no existe; si existe, escribe `bloqueo.md` y PARA (el rojo no probaría nada):
```
test ! -e /home/cesar/Dev/scripts/strix-guard/allowlist/portafolio-backend.toml
```

Rojo, con `verificar.sh allowlist-portafolio-backend 1 --rojo '<comando>'`, antes de la Tarea 2:
```
~/bin/carga-segura sg-k-rojo -- env STRIX_GUARD_ALLOWLIST_DIR_REAL=/home/cesar/Dev/scripts/strix-guard/allowlist bats -f 'preflight \(k\)' strix-guard/tests/preflight-allowlist.bats
```
→ falla con «falta la allowlist aprobada».

Commit: `git -c core.fsmonitor=false commit --only -- strix-guard/tests/preflight-allowlist.bats`, mensaje
`security(strix-guard): test de tope para la allowlist de portafolio-backend`.

## Tarea 2 — La allowlist del operador

Crea `/home/cesar/Dev/scripts/strix-guard/allowlist/portafolio-backend.toml` (el directorio REAL del gate instalado,
fuera de este worktree; está en `.gitignore` y no se versiona) con `install -m 600 /dev/null <ruta>` y después este
contenido exacto:

```toml
# Allowlist del OPERADOR (no la del repo escaneado) para portafolio-backend (Hefesto).
# Aprobada por César el 2026-12-03, en respuesta directa al arquitecto: excepción acotada,
# sin desactivar el gate ni ampliar el patrón.
#
# Solo se exonera por VALOR EXACTO (anclado ^valor$): un `paths` silenciaría la ruta entera
# (tests/preflight-allowlist.bats, casos f y g). Ninguno es un secreto real:
#   1) El ejemplo ficticio de la documentación de Laravel Boost, en
#      .claude/skills/laravel-best-practices/rules/config.md:35 y .agents/skills/…/config.md:35, copias de
#      vendor/laravel/boost/.ai/laravel/skill/laravel-best-practices/rules/config.md (laravel/boost v2.7.0,
#      b19e98a8637c en composer.lock), donde es el ejemplo de lo que NO se hace. Solo vale mientras las
#      copias sean ese ejemplo: el caso (k) compara su contenido con vendor.
#   2) La contraseña de fixture heredada de hefesto-scaffold, en tests/Feature/EscaladaDeRolesTest.php:120
#      (ya pública en ese repo). Sigue en la historia aunque el test se corrija.
# Exactamente 2 valores: el caso (k) de tests/preflight-allowlist.bats falla si hay más.
#
# ESTE FICHERO CONTIENE VALORES DE EJEMPLO: no se versiona (allowlist/ está en .gitignore).
title = "allowlist del operador - portafolio-backend"
description = "Valores exactos verificados por el operador: ejemplo de Boost y fixture del scaffold."

[extend]
useDefault = true

[allowlist]
description = "Valores exactos verificados por el operador."
paths = []
regexes = [
  '''^sk_live_abc123$''',
  '''^una-contrasena-larga-42$''',
]
```

Verificación (con `verificar.sh allowlist-portafolio-backend 2 '<comando>'`, uno a la vez, cada uno solo y en primer
plano):
```
~/bin/carga-segura sg-k -- bash -c 'o=$(env STRIX_GUARD_ALLOWLIST_DIR_REAL=/home/cesar/Dev/scripts/strix-guard/allowlist bats -f "preflight \(k\)" strix-guard/tests/preflight-allowlist.bats); r=$?; printf "%s\n" "$o"; test $r -eq 0 && printf "%s\n" "$o" | command grep -qE "^ok [0-9]+ preflight \(k\)" && ! printf "%s\n" "$o" | command grep -q "# skip"'
~/bin/carga-segura sg-preflight -- bash -c 't=$(mktemp -d) && trap "rm -rf $t" EXIT && install -m 600 /home/cesar/Dev/scripts/strix-guard/allowlist/portafolio-backend.toml "$t/portafolio-backend.toml" && o=$(env STRIX_GUARD_ALLOWLIST_DIR_REAL="$t" bats strix-guard/tests/preflight-allowlist.bats); r=$?; printf "%s\n" "$o"; test $r -eq 0 && printf "%s\n" "$o" | command grep -qx "1\.\.11" && test "$(printf "%s\n" "$o" | command grep -c "^ok ")" -eq 11 && test "$(printf "%s\n" "$o" | command grep -c "# skip")" -eq 1 && printf "%s\n" "$o" | command grep -qE "^ok [0-9]+ preflight \(j\).*# skip"'
cmp strix-guard/strix-guard /home/cesar/Dev/scripts/strix-guard/strix-guard
```
Los tres con salida 0.
- El primero exige que (k) no se haya saltado, contra el directorio real del operador.
- El segundo corre el archivo completo (11 casos) contra un directorio temporal que contiene SOLO la copia de
  `portafolio-backend.toml`: ningún caso lee otra allowlist del operador. Exige 11 `ok`, exactamente un `# skip` y
  que sea el de `preflight (j)` (no hay allowlist de plataforma-graneros en ese directorio, a propósito). Cualquier
  otro salto (por ejemplo, el de `setup` si falta gitleaks) lo hace fallar.
- El tercero prueba que el `strix-guard` que ejecutan los tests es byte a byte el instalado que corre el push.

**Salto declarado, por nombre:** el caso `preflight (k)` se salta solo si no hay allowlist de operador instalada Y no
se definió `STRIX_GUARD_ALLOWLIST_DIR_REAL`, o sea en el CI de GitHub, que no tiene el directorio del operador (no
versionado: contiene valores). En el Xeon, `verificacion.txt` debe mostrar literalmente `ok N preflight (k) …` sin
`# skip`: el primer comando exige esa línea con `grep -E '^ok [0-9]+ preflight \(k\)'` y falla si aparece `# skip`.
Sin esa línea no hay verde.

## Verificación final

La registra el arquitecto con `verificar.sh allowlist-portafolio-backend final '<comando>'`, uno a la vez:
```
git status --porcelain -- strix-guard; test -z "$(git status --porcelain -- strix-guard)"
gitleaks version
~/bin/carga-segura sg-pb-todo -- bash -c 'cd /home/cesar/Dev/personal/portafolio-backend && /home/cesar/Dev/scripts/strix-guard/strix-guard secreto --all .'
~/bin/carga-segura esc-rtf -- red-team-fuzzer --base 5d9961e .
~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
```
Todos con salida 0. El segundo es el gate real sobre todas las ramas locales del backend: con las 2 excepciones, la
historia completa queda limpia.

## Prohibiciones del constructor

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Cada `verificar.sh` va solo y en primer plano: nada de `run_in_background`, de dos a la vez ni de Monitor.
- No toques ninguna otra allowlist, el script `strix-guard`, los hooks, `.githooks/` de ningún repo, la variable
  `STRIX_GUARD_HOOK_ACTIVADO` ni el pin `strix-guard.sha256`. Agregar valores distintos de los dos de arriba está
  prohibido: si el gate sigue bloqueando, escribe `bloqueo.md` con la ruta, la línea y la regla (nunca el valor) y PARA.
- No leas ni imprimas valores de otras allowlists. No uses `gitleaks` sin `--redact`.
- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`. Prohibido `--no-verify`, `-c core.hooksPath=…`,
  `SKIP=…` y `HUMAN_OVERRIDE`.
- Ningún `docker`, `podman` ni `nsenter`. Sin `nice`, `ionice` ni `CARGA_*`. Nada de push, PR ni merge. No toques el
  checkout `~/Dev/scripts` salvo el archivo de la Tarea 2 (tiene cambios de otra sesión).
- No tocar la skill, este plan ni `verificacion.txt`. Lo que no se pueda cumplir va a `reporte.md`.

## Crítica del plan

Zona sensible. Construye Codex, así que revisa Gemini (Copilot comparte proveedor con Codex); Claude solo confirma
si ninguna otra casa puede.

**agy sin sesión, 4-dic.** Excepción de Brain para hoy: Gemini (agy) sin sesión, Copilot sin respuesta y DeepSeek
con 402. La crítica la hizo Codex en solo lectura (`codex exec -s read-only`, salida completa en
`critica-codex.md` de esta carpeta) y el plan se sella con `ARQ_CRITICA_PLAN=0` tras incorporar las objeciones:

1. Suite completa podía pasar con todo saltado → incorporada: el comando exige `1..11`, 11 `ok` y un único `# skip`,
   el de (j).
2. El rojo dependía de que la allowlist no existiera → incorporada: `test ! -e` registrado antes del rojo.
3. Conteo por `grep` → incorporada: (k) parsea el TOML con `tomllib` y exige el conjunto exacto de claves y tablas.
4. Comparación con vendor tautológica → incorporada: (k) fija la versión y referencia de `laravel/boost` en
   `composer.lock` y la huella del archivo de vendor medido.
5. El script probado podía no ser el instalado → incorporada: `cmp` con el `strix-guard` de `~/Dev/scripts`.
6. La suite completa leía la allowlist de otro repo en (j) → incorporada: la suite corre contra un directorio
   temporal con solo la copia de `portafolio-backend.toml`; (j) se salta a propósito.
7. Versión de gitleaks → incorporada en parte: la semántica de (k) la prueba el caso de no regresión con el gitleaks
   instalado, y la verificación final corre el gate real con ese mismo binario y registra `gitleaks version`. No se
   fija una versión: el gate del push usa la instalada, y eso es lo que se mide.
8. Rutas del backend fuera de este worktree → incorporada: (k) exige que el checkout del backend tenga `6ea8958`
   antes de comparar; las líneas del diagnóstico se midieron allí, no en este worktree (por diseño).

Veredicto literal de la crítica (última línea de `critica-codex.md`):

```
CRITICA: OBJECIONES
```

## Fuera de alcance

- Corregir la contraseña del test en `portafolio-backend` (carril aparte en ese repo).
- El push del backend (lo hace el arquitecto después de este carril, desde el checkout principal).

PLAN_LISTO
