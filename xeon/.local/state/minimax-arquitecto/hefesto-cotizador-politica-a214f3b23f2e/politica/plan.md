# Plan: política de workflows (hefesto-cotizador)

- Entidad: Hefesto (org Hefesto-spa).
- Repo: Hefesto-spa/hefesto-cotizador.
- Rama: `bugfix/politica-workflows`.
- Worktree: `/home/cesar/ai-worktrees/hefesto-cotizador-politica`.
- Base: `a3112445c94b0feabd0fc82375fec20d30ddf001` (origin/develop al 2026-12-06).
- Rama destino del PR: `develop`.
- Preparado por el arquitecto (ignorados por git, no se commitean): `vendor/` copiado de
  `~/ai-worktrees/cotizador-composer-org/vendor` (mismo `composer.lock` que la base, blob `235aebbc…`) y `.env` creado
  desde `.env.example` + `php artisan key:generate`. Con eso Pest corre en el host sin Docker ni base de datos para los
  tests de workflows.

## Datos de cliente: no

Solo se tocan workflows y scripts de política. No hay datos de clientes, secretos ni `.env`.

## Diagnóstico

El checker canónico es `tools/security/check-workflow-policy.sh` de hefesto-scaffold@develop
(`3fb00346d7b43901d8a75e169a1af217bb42b667`, blob `ed5936f9e576331c85d65bb20c555164dcbb2b49`,
sha256 `dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003`). Corrido sobre la base da 1 FALLO:

1. `.github/workflows/astro-cloudflare-pages.yml:32`: `cancel-in-progress: true`. El workflow es de despliegue
   (su `name:` dice «desplegar») y publica en Cloudflare Pages en `push` a main y en `workflow_dispatch`, así que un
   despliegue en curso puede ser cancelado por otro. El checker exige `false` o la expresión de pull_request.
   **No vale `false` literal**: el mismo workflow se dispara también en `pull_request` (líneas 12-20) y el checker
   exige ahí `true` o la expresión de pull_request (se probó: con `false` el FALLO pasa a ser «se dispara en
   pull_request y no declara concurrency con cancel-in-progress»). La única forma que cumple las dos reglas es
   `${{ github.event_name == 'pull_request' }}`: vale `false` en push, workflow_dispatch y repository_dispatch (los
   que despliegan; un despliegue nunca cancela otro) y `true` solo en PR, que nunca despliega (el paso de wrangler
   tiene `if: github.event_name != 'pull_request'`). Además el grupo usa `github.ref`, así que una PR nunca comparte
   grupo con main.

Checker del repo: `tools/security/check-workflow-policy.sh` (blob `e5272675ed4cb6bb64fe4c2ead769abf86dc9899`) es
**distinto** del canónico. Diferencias que importan:

- La copia local llama por dentro a `tools/security/check-composer-token.sh` (líneas 14-18) y a
  `tools/security/check-workflow-runners.sh` (líneas 57-61). El canónico no. Si solo se reemplaza el archivo, esos
  dos checks dejan de correr en CI: hoy solo los invoca el checker (ningún workflow los llama directo).
- No tiene las reglas de timeout y concurrency del canónico (por eso el FALLO de arriba no se veía en CI).

Por eso, además de reemplazar el checker, el job «Política de workflows» de `supply-chain.yml` (líneas 17-32) corre
esos dos scripts como pasos propios. Los dos pasan hoy sobre la base (`Política del token de Composer OK`,
`Política de runners OK`). **No se modifica** `tools/security/check-workflow-runners*` ni
`tools/security/check-composer-token*`: solo se invocan.

Job de política en CI: ya existe, `supply-chain.yml` → job `policy`, `name: Política de workflows`, corre en todo PR a
main/develop. Se conserva. `preview.yml:28` también corre el checker; se conserva.

Resto de workflows (`ci.yml`, `desplegar.yml`, `migrar.yml`, `preview.yml`, `supply-chain.yml`): ya cumplen el
canónico; `desplegar.yml` y `migrar.yml` ya tienen `cancel-in-progress: false`. No se tocan. Runners: CI en
`ubuntu-24.04`; self-hosted solo `isla-*` en desplegar/migrar (lo confirma `check-workflow-runners.sh`).

Coordinación: otra sesión tiene ramas sin push que borran `desplegar.yml` y `migrar.yml` y crean `imagen.yml`. Este PR
va primero: deja **todos** los workflows actuales cumpliendo, incluidos `desplegar.yml` y `migrar.yml`, y **no crea**
`imagen.yml`.

Huellas de workflows: `tests/Feature/CiSinXeonTest.php:22-27` (`CI_SIN_XEON_HUELLAS`) fija la sha256 del JSON de
cada workflow de CI (sin `runs-on` ni `ci-listo`). Cambiar `astro-cloudflare-pages.yml` y `supply-chain.yml` rompe
el test «el cambio de runner no toca nada más de los workflows de CI» (comprobado en el ensayo: 2 failed). Hay que
actualizar esas dos huellas a las de los archivos nuevos; las calculó el propio test en el ensayo con los workflows
de la Tarea 1 aplicados: `astro-cloudflare-pages.yml` → `bf85068535f56fe9f6ef191c21812ef870aa5cb9515e897cfeb8ae5f2d466977`,
`supply-chain.yml` → `edd2339bb4023c06528635cc3b044f8d5edb778af79a8b633e49dbefafd87698`. Es el único archivo fuera
de `.github/` y del checker que se toca, y solo esas dos cadenas. Las huellas de `desplegar.yml` y `migrar.yml`
(sha256 del archivo entero) no cambian porque esos archivos no se tocan.

Tests que leen workflows o el checker (`grep -rlE 'workflows/|check-workflow' tests`): `WorkflowDeDespliegueTest`,
`PoliticaDeAuditoriaDeDependenciasTest`, `CiSinXeonTest`, `NingunTestExigeUnWorkflowInexistenteTest`,
`CiInstalaNodeParaGenerarConConsolaTest`, `DocumentacionDelDespliegueEndurecidoTest`, `PuertaDeAccesibilidadCiTest` y
`HigieneDeDespliegueTest`. En el ensayo, con todo aplicado: 76 passed. Ninguno busca el texto de salida del checker.

Test: el repo prueba sus scripts de seguridad con `tools/security/*.test.sh` en bash (`check-toolchain-pins.test.sh`,
`check-workflow-runners.test.sh`, …). El test nuevo sigue esa convención: `tools/security/check-workflow-policy.test.sh`.

## Patrones de diseño (Refactoring Guru)

No. Razón: no amerita; es configuración de CI y un script de prueba lineal, sin lógica que se beneficie de un patrón.

## Restricciones del constructor

- El constructor es sonnet headless.
- Sin Docker, red, push, PR, merge, stash, reset, rebase, checkout ni amend.
- Nunca `pkill`: matar solo por PID propio.
- Sin `*_OMITIR`, `SKIP_PREPUSH_TESTS`, `CARGA_MAX_*`, saltar hooks, `core.hooksPath` ni instalar dependencias.
- Solo los archivos listados en el Alcance.
- Commits en español, sin atribución a IA (ni `Co-Authored-By` ni menciones a Claude/Anthropic).
- `verificacion.txt` solo lo anexa `verificar.sh`; nunca se edita a mano.
- No tocar `tools/security/check-workflow-runners*`, `tools/security/check-composer-token*`, `desplegar.yml`,
  `migrar.yml`, `ci.yml` ni `preview.yml`. No crear `imagen.yml`.

## Tarea 1: checker canónico, despliegue de Astro sin cancelar en curso y checks auxiliares en el job de política

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`

Todos los comandos de esta tarea corren desde la raíz del worktree, con rutas relativas a ella:

```
cd /home/cesar/ai-worktrees/hefesto-cotizador-politica
test "$(git rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/hefesto-cotizador-politica
```

### 1.1 Test primero

Crear `tools/security/check-workflow-policy.test.sh` con modo 755 (`chmod 755`), con este contenido exacto:

```bash
#!/usr/bin/env bash
# Prueba de la política de workflows del cotizador:
# - tools/security/check-workflow-policy.sh es copia exacta del canónico de
#   hefesto-scaffold@develop (se compara su sha256 con el valor fijado acá);
# - el checker pasa (salida 0) sobre los workflows del repositorio;
# - el job «Política de workflows» de supply-chain.yml sigue corriendo los dos
#   checks que la copia local llamaba por dentro (token de Composer y runners);
# - el despliegue de Astro nunca cancela otro en curso: su cancel-in-progress es
#   la expresión de pull_request (false en push, workflow_dispatch y repository_dispatch).
set -euo pipefail

repo="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
script="$repo/tools/security/check-workflow-policy.sh"
canonico='dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003'

fallar() {
    printf 'FALLO: %s\n' "$1" >&2
    exit 1
}

real="$(sha256sum "$script" | cut -d' ' -f1)"
[[ "$real" == "$canonico" ]] \
    || fallar "check-workflow-policy.sh no es el canónico de hefesto-scaffold@develop (sha256 $real)"

[[ -x "$script" ]] || fallar 'check-workflow-policy.sh perdió el bit ejecutable (CI lo invoca directo)'

bash "$script" "$repo" || fallar 'el checker de política no pasa sobre los workflows del repositorio'

# Solo el job «policy» (Política de workflows) de supply-chain.yml, que corre en todo PR.
supply="$repo/.github/workflows/supply-chain.yml"
policy="$(awk '/^  policy:/{f=1;next} f&&/^  [A-Za-z0-9_-]+:/{exit} f' "$supply")"
grep -Eq '^[[:space:]]+run: bash tools/security/check-composer-token\.sh$' <<<"$policy" \
    || fallar 'el job policy de supply-chain.yml no corre check-composer-token.sh'
grep -Eq '^[[:space:]]+run: bash tools/security/check-workflow-runners\.sh$' <<<"$policy" \
    || fallar 'el job policy de supply-chain.yml no corre check-workflow-runners.sh'
grep -Eq '^[[:space:]]+run: bash tools/security/check-workflow-policy\.test\.sh$' <<<"$policy" \
    || fallar 'el job policy de supply-chain.yml no corre esta prueba'
bash "$repo/tools/security/check-composer-token.sh" "$repo" >/dev/null || fallar 'check-composer-token.sh no pasa'
bash "$repo/tools/security/check-workflow-runners.sh" "$repo" >/dev/null || fallar 'check-workflow-runners.sh no pasa'

# A propósito más estricto que el checker (que también acepta la expresión entre
# comillas): fija la forma exacta del cancel-in-progress del despliegue de Astro.
astro="$repo/.github/workflows/astro-cloudflare-pages.yml"
grep -Fxq "  cancel-in-progress: \${{ github.event_name == 'pull_request' }}" "$astro" \
    || fallar 'astro-cloudflare-pages.yml puede cancelar un despliegue en curso'

printf 'OK: checker canónico, política en verde y despliegue de Astro sin cancelar en curso.\n'
```

### 1.2 Rojo (debe fallar por la aserción del sha256)

```
bash "$S/verificar.sh" politica 1 --rojo 'if bash tools/security/check-workflow-policy.test.sh 2>&1 | grep -q "no es el canónico de hefesto-scaffold@develop"; then exit 1; fi'
```

El comando sale 1 (rojo válido) solo si el test falló con la aserción del sha256; si el test pasara o fallara por otra
causa, sale 0 y el rojo no cuenta. Salida del test en la base:
`FALLO: check-workflow-policy.sh no es el canónico de hefesto-scaffold@develop (sha256 3a271d17…)`.

### 1.3 Implementación, archivo por archivo

**a) `tools/security/check-workflow-policy.sh`**: reemplazar entero por el canónico, conservando el modo 755:

```
git -C /home/cesar/Dev/personal/hefesto-scaffold cat-file blob ed5936f9e576331c85d65bb20c555164dcbb2b49 > .superpowers/minimax/politica/checker.sh \
  || git -C /home/cesar/Dev/personal/hefesto-scaffold show 3fb00346d7b43901d8a75e169a1af217bb42b667:tools/security/check-workflow-policy.sh > .superpowers/minimax/politica/checker.sh \
  || cp /tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/politica/checker-scaffold-develop.sh .superpowers/minimax/politica/checker.sh
echo 'dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003  .superpowers/minimax/politica/checker.sh' | sha256sum -c -
cat .superpowers/minimax/politica/checker.sh > tools/security/check-workflow-policy.sh
test -x tools/security/check-workflow-policy.sh
```

`cat … >` sobre el archivo existente conserva el modo 100755 (no usar `cp --remove-destination`, `rm` ni un editor
que reescriba el archivo). Si `sha256sum -c` falla, escribir `.superpowers/minimax/politica/bloqueo.md` con el motivo
y parar; no se intenta obtenerlo por red. `.superpowers/` está en `.gitignore`.

Rojo intermedio (el test pasa la aserción del sha y cae en el checker, por el FALLO de Astro):

```
bash "$S/verificar.sh" politica 1 --rojo 'if bash tools/security/check-workflow-policy.test.sh 2>&1 | grep -q "el checker de política no pasa"; then exit 1; fi'
```

**b) `.github/workflows/astro-cloudflare-pages.yml`**, línea 32. Antes:

```yaml
concurrency:
  group: astro-cloudflare-pages-${{ github.ref }}
  cancel-in-progress: true
```

Después:

```yaml
concurrency:
  group: astro-cloudflare-pages-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
```

Nada más en ese archivo. `timeout-minutes: 10` del job ya está (las últimas corridas duran menos de 1 min).

Rojo intermedio (ahora cae en la aserción del job `policy`):

```
bash "$S/verificar.sh" politica 1 --rojo 'if bash tools/security/check-workflow-policy.test.sh 2>&1 | grep -q "no corre check-composer-token.sh"; then exit 1; fi'
```

**c) `.github/workflows/supply-chain.yml`**, job `policy` («Política de workflows»). Antes (líneas 26-28):

```yaml
      - name: Verificar política de seguridad
        run: tools/security/check-workflow-policy.sh

      # Rust, Go, Python, uv y wasm-bindgen se fijan en varios archivos; si dos
```

Después:

```yaml
      - name: Verificar política de seguridad
        run: tools/security/check-workflow-policy.sh

      # La copia local del checker llamaba por dentro a estos dos; el canónico no.
      - name: Verificar token de Composer en workflows
        run: bash tools/security/check-composer-token.sh

      - name: Verificar runners de workflows
        run: bash tools/security/check-workflow-runners.sh

      - name: Probar la política de workflows
        run: bash tools/security/check-workflow-policy.test.sh

      # Rust, Go, Python, uv y wasm-bindgen se fijan en varios archivos; si dos
```

El job conserva `timeout-minutes: 10`, `permissions: contents: read` y su checkout fijado. No se cambian SHAs (todas
las `uses:` del repo ya están fijadas por SHA de 40). `concurrency` del workflow ya es `cancel-in-progress: true`.

**d) `tests/Feature/CiSinXeonTest.php`**, solo dos cadenas de `CI_SIN_XEON_HUELLAS` (líneas 23 y 26). Antes:

```php
    'astro-cloudflare-pages.yml' => '7139156c9a0809dfa6932845000e98b93f39dc80e7ea4975363c5783d7a10356',
    'supply-chain.yml' => 'c2293590466bbf5958882cd028bd7d5d3167f7bdd913b455e8891f8db89b3c0a',
```

Después:

```php
    'astro-cloudflare-pages.yml' => 'bf85068535f56fe9f6ef191c21812ef870aa5cb9515e897cfeb8ae5f2d466977',
    'supply-chain.yml' => 'edd2339bb4023c06528635cc3b044f8d5edb778af79a8b633e49dbefafd87698',
```

Y el comentario de las líneas 18-21. Antes:

```php
/**
 * Huella de cada workflow de CI sin `runs-on` ni el job «ci-listo», tomada en la base
 * 02fa9192. Si cambia, el diff tocó algo más que el runner, los comentarios y el job nuevo.
 */
```

Después:

```php
/**
 * Huella de cada workflow de CI sin `runs-on` ni el job «ci-listo», tomada en la base
 * 02fa9192; la de astro-cloudflare-pages.yml y supply-chain.yml, en a3112445 más la política
 * de workflows (concurrency del despliegue de Astro y pasos del job policy). Si cambia, el
 * diff tocó algo más que el runner, los comentarios y el job nuevo.
 */
```

Nada más cambia en ese test (ni `ci.yml`/`preview.yml`, ni las huellas de despliegue). Las huellas nuevas se
calcularon en el ensayo con los workflows exactos de 1.3 b y c (Pest pasó: 76 passed).

### 1.4 Verde

```
bash "$S/verificar.sh" politica 1 'bash tools/security/check-workflow-policy.test.sh'
```

Debe salir 0 con la línea `OK: checker canónico, política en verde y despliegue de Astro sin cancelar en curso.`

Regresión de los tests Pest que leen workflows (debe salir 0; 76 passed en el ensayo):

```
bash "$S/verificar.sh" politica 1 './vendor/bin/pest tests/Feature/CiSinXeonTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/NingunTestExigeUnWorkflowInexistenteTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/HigieneDeDespliegueTest.php'
```

### 1.5 Commit

Escribir el mensaje en `.superpowers/minimax/politica/commit-1.txt`:

```
Alinea la política de workflows con el checker canónico

El despliegue de Astro cancelaba otro en curso; ahora solo cancela en PR.
Los checks de token de Composer y runners pasan a pasos propios del job
de política, porque el checker canónico ya no los llama por dentro.
Se actualizan las huellas de esos dos workflows en CiSinXeonTest.
```

Y commitear (el `git add` del archivo nuevo es necesario: `commit --only` no acepta rutas sin seguimiento):

```
git add -- tools/security/check-workflow-policy.test.sh
git -c core.fsmonitor=false commit --only -F .superpowers/minimax/politica/commit-1.txt -- .github/workflows/astro-cloudflare-pages.yml .github/workflows/supply-chain.yml tools/security/check-workflow-policy.sh tools/security/check-workflow-policy.test.sh tests/Feature/CiSinXeonTest.php
```

### 1.6 Alcance

Exactamente estos cinco archivos:

- `.github/workflows/astro-cloudflare-pages.yml` (1 línea)
- `.github/workflows/supply-chain.yml` (+10 líneas)
- `tools/security/check-workflow-policy.sh` (reemplazo por el canónico, modo 100755)
- `tools/security/check-workflow-policy.test.sh` (nuevo, modo 100755)
- `tests/Feature/CiSinXeonTest.php` (2 huellas y su comentario)

## Verificación final

La corre el arquitecto, cada comando con
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final '<cmd>'`:

1. `command -v actionlint gitleaks red-team-fuzzer universal-pattern-detector sha256sum php /home/cesar/bin/carga-segura && test -x vendor/bin/pest`
2. `actionlint`
3. `bash tools/security/check-workflow-policy.sh`
4. `~/bin/carga-segura cot-politica-test -- bash -c "bash tools/security/check-workflow-policy.test.sh && ./vendor/bin/pest tests/Feature/CiSinXeonTest.php tests/Feature/WorkflowDeDespliegueTest.php"`
5. `~/bin/carga-segura cot-politica-rtf -- red-team-fuzzer .`
6. `~/bin/carga-segura cot-politica-upd -- universal-pattern-detector --with-semgrep .`
7. `gitleaks git --redact --log-opts="a3112445c94b0feabd0fc82375fec20d30ddf001..HEAD" .`
8. `test -z "$(git diff --name-only a3112445c94b0feabd0fc82375fec20d30ddf001..HEAD | grep -vxE "\.github/workflows/(astro-cloudflare-pages|supply-chain)\.yml|tools/security/check-workflow-policy(\.test)?\.sh|tests/Feature/CiSinXeonTest\.php")" && ! git log --format=%B a3112445c94b0feabd0fc82375fec20d30ddf001..HEAD | grep -iqE "co-authored-by|claude|anthropic|generated with" && test -z "$(git status --porcelain)" && git ls-files -s tools/security/check-workflow-policy.sh tools/security/check-workflow-policy.test.sh | awk "\$1 != 100755 {exit 1}"`

Remoto (tras el push, que no hace el constructor):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-cotizador --intervalo 120'`

## Respuesta a la crítica

Crítica de opus (ronda 1), punto por punto:

1. Bit ejecutable: aceptado. El test exige `[[ -x "$script" ]]` y el criterio final 8 exige modo 100755 en los dos
   scripts.
2. Pasos auxiliares en cualquier job: aceptado. El test extrae solo el job `policy` con `awk` y además ejecuta
   `check-composer-token.sh` y `check-workflow-runners.sh`.
3. Tests Pest que leen los archivos: aceptado, y era un fallo real: `CiSinXeonTest` fija huellas de
   `astro-cloudflare-pages.yml` y `supply-chain.yml` y se rompía (2 failed en el ensayo). Se actualizan las dos
   huellas (1.3 d), el Verde corre los 8 tests de workflows (76 passed en el ensayo) y el criterio final 4 corre
   `CiSinXeonTest` y `WorkflowDeDespliegueTest`. No se usa `tools/dev/test-aislado.sh` porque levanta Docker; con
   `vendor/` y `.env` de ejemplo preparados, Pest corre en el host y esos tests no tocan la base.
4. Respaldo efímero y `>` que deja archivo vacío: aceptado. 1.3 a escribe a `.superpowers/minimax/politica/checker.sh`,
   comprueba con `sha256sum -c` y recién entonces `cat >` sobre el checker (conserva el modo).
5. `actionlint` ausente: falso positivo. Está en `/home/cesar/.local/bin/actionlint` (en el PATH) y en el ensayo
   `actionlint` salió 0. Se mantiene.
6. Rojo sin aserción fija: aceptado, con la condición corregida: el `grep … && exit 1` propuesto sale distinto de 0
   también cuando el grep no encuentra nada, así que no discriminaba. Se usa
   `if … | grep -q "…"; then exit 1; fi`, que sale 1 solo con la falla esperada.

Nota de la crítica (workflow_dispatch de Astro desde cualquier rama con secretos): fuera de alcance, ya pasaba antes;
se reporta para otro PR.

Crítica de opus (ronda 2), punto por punto:

1. Rojos intermedios: aceptado. 1.3 a y 1.3 b terminan con un rojo que exige la siguiente aserción
   («el checker de política no pasa» y «no corre check-composer-token.sh»); se comprobaron los dos en el ensayo.
2. La prueba no corría en CI: aceptado. El job `policy` de `supply-chain.yml` corre ahora
   `bash tools/security/check-workflow-policy.test.sh`, y el test exige ese paso dentro del job. La huella de
   `supply-chain.yml` se recalculó en el ensayo: `edd2339b…`.
3. Comentario falso en `CiSinXeonTest.php`: aceptado, con el texto exacto en 1.3 d.
4. Directorio de trabajo: aceptado; la Tarea 1 abre con `cd` al worktree y la comprobación de `--show-toplevel`.
5. Aserción de Astro más estricta que el checker: es a propósito y queda dicho en un comentario del test.

Además, como fuente intermedia del checker se agrega `git show 3fb00346…:tools/security/check-workflow-policy.sh`.

## Fuera de alcance

- Código de la app, Dockerfiles y cualquier cosa fuera de `.github/` y del checker (y su test).
- `tools/security/check-workflow-runners*` y `tools/security/check-composer-token*` (solo se invocan).
- Borrar `desplegar.yml`/`migrar.yml` o crear `imagen.yml` (lo hace otra rama, después de este PR).
- Subir de versión mayor cualquier action.
- Restringir `workflow_dispatch` de Astro a main (se reporta aparte).
- Otros tests fuera de las dos huellas (y su comentario) de `CiSinXeonTest.php`.
- Marcar «Política de workflows» como check requerido en la protección de `develop`/`main` (hoy el ruleset de la
  organización exige solo «CI listo»): lo decide César o el arquitecto tras el merge.

PLAN_LISTO
