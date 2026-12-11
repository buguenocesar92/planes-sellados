# Plan: CI que valida lo que el repo contiene (PHP + dos paquetes Node)

Slug: `arcop-ci-node-20261030` · Rama: `feature/ci-node-20261030` (desde `origin/main` = `5910bdd`)
Worktree: `/home/cesar/Dev/personal/wt-ci-node-arcop-open-gen-auditor-sistema-completo`
Entidad: KraftDo/Hefesto (`buguenocesar92`). Repo privado. Rama por defecto `main`.

## Diagnóstico

**Qué hay realmente en el repo** (inventario verificado el 2026-10-30 con `find`, no desde el README):

| Parte | Ruta | Qué es | Cómo se valida |
|---|---|---|---|
| Paquete Composer `muni-graneros/laravel-arcop-panel` | `composer.json`, `src/` (44 .php), `tests/` (Pest + Testbench), `phpstan.neon`, `phpunit.xml` | Panel Blade ARCOP, Laravel 12/13 | `pint --test`, `phpstan` nivel 8, `pest`, `composer audit` |
| `@hefesto/arcop-open` | `packages/arcop-open/` (`package.json`, `package-lock.json` lockfileVersion 3) | Servicio HTTP Express + panel estático, Node `>=22.12` | `npm ci`, `npm test` (`node --test tests/*.test.js`, 12 tests, PGlite en memoria), sin `build` |
| `@hefesto/gen-auditor` | `apps/gen-auditor/` (`package.json`, `package-lock.json` lockfileVersion 3) | API Express + front React/Vite/Tailwind, Node `>=22.12` | `npm ci`, `npm test` (29 tests), `npm run build` (vite), `npm audit` |

Ambos `Dockerfile` (`apps/gen-auditor/Dockerfile:1`, `packages/arcop-open/Dockerfile:1`) parten de `node:24.19.0-bookworm-slim`: el CI debe usar Node 24 para probar lo mismo que se despliega.

**Lo que hace el CI hoy** (`.github/workflows/ci.yml`):

- `ci.yml:8-29`: un solo job `test` que corre Pint, PHPStan, Pest y `composer audit`. **Ningún paso toca `apps/` ni `packages/`**: por eso el PR #1 (`body-parser` 2.4.0, que solo cambió `apps/gen-auditor/package-lock.json` y `packages/arcop-open/package-lock.json`) no tuvo ningún check que cubriera lo que cambiaba.
- `ci.yml:10`: `runs-on: ubuntu-latest` fijo. La cuenta no tiene saldo para runners hosted: los dos últimos runs (`41056790223`, `40970558677`) fallaron en 3 s con *"The job was not started because recent account payments have failed or your spending limit needs to be increased"*. El resto del ecosistema (110 workflows) usa la expresión con `vars.RUNNER_CI == 'xeon'` para ir a los runners efímeros del Xeon sin tocar el archivo; este repo no.
- `ci.yml:12-13`: `actions/checkout@v4` y `shivammathur/setup-php@v2` fijados por tag móvil, no por SHA.
- `ci.yml`: sin `permissions:` (el token del job hereda los permisos por defecto del repo) y sin `concurrency`.
- `ci.yml:17`: `composer install` **sin `composer.lock`** (`.gitignore:18` lo excluye: "Exclusiones originales del paquete"). Cada run resuelve lo último que admita `^12.0|^13.0`. Hoy resuelve Laravel 13.39 y PHPStan falla con 1 error (reproducido en local con `composer install` limpio en el worktree):

  ```
  Line   Http/Controllers/AccionesController.php
  :41    Cannot access property $defaults on Illuminate\Routing\Route|null.  property.nonObject
  ```

  `src/Http/Controllers/AccionesController.php:41`: `$accion = (string) $peticion->route()->defaults['accion'];`. `Illuminate\Http\Request::route()` (`vendor/laravel/framework/src/Illuminate/Http/Request.php:687`) devuelve `Route|null` y el código lo desreferencia sin comprobar. Es un error real de tipo, no ruido: se corrige la causa (el `CLAUDE.md` del repo prohíbe `@phpstan-ignore`, `assert()` y `@var` para taparlo).

**Decisión sobre `composer.lock`: se versiona.** Es una librería, y la regla general de Composer es no versionar el lock de una librería; pero acá el lock no decide qué instala el adoptante (Composer solo lee el lock de la raíz del proyecto), solo fija lo que prueba el CI. Sin lock el CI es irreproducible (el PHPStan rojo de hoy apareció sin que nadie tocara el repo) y `composer audit` audita un conjunto distinto en cada run. Con lock: el CI prueba un conjunto conocido, un bump de dependencia es un diff visible y revisable, y `composer validate --strict` avisa si el `json` y el `lock` se desincronizan. El lock que se versiona es el que generó `composer install` hoy en el worktree (Laravel 13.39.0, `muni-graneros/laravel-muni-shared` v1.23.1 ref `f7b27493`, pest 4.7.8, phpstan 2.3.4): **no correr `composer update`**.

**Local verificado hoy (worktree limpio, Node 22.23.2 / npm 10.9.8 / PHP 8.4.27 / Composer 2.8.9):**

- `packages/arcop-open`: `npm ci` ok (85 paquetes), `npm test` 12/12, `npm audit --audit-level=high` 0 vulnerabilidades.
- `apps/gen-auditor`: `npm ci` ok (158 paquetes), `npm test` 29/29, `npm run build` ok (aviso de chunk > 500 kB, no es error), `npm audit --audit-level=high` 0.
- PHP: `pint --test` passed, `pest` 86 passed / 1 skipped, `composer audit --no-dev` sin avisos, **`phpstan` 1 error** (el de arriba).
- `actionlint 1.7.7` instalado en `~/.local/bin/actionlint`.

**SHAs de las acciones** (resueltos hoy contra la API de GitHub; son los mismos que usa el resto del ecosistema):

| Acción | Tag | SHA (commit) |
|---|---|---|
| `actions/checkout` | v7.0.1 | `3d3c42e5aac5ba805825da76410c181273ba90b1` |
| `actions/setup-node` | v7.1.0 | `949feb2413d6458794dcd2491c4babbbce0c15c1` |
| `shivammathur/setup-php` | 2.40.0 | `eb7c497e18156a6bbabfef1d3a82760b9eda3962` (tag anotado `4424c9aa…` → commit) |
| `actions/cache` | v6.1.0 | `55cc8345863c7cc4c66a329aec7e433d2d1c52a9` |

**Patrón de runner del ecosistema** (110 workflows, p. ej. `~/Dev/personal/paginaweb-graneros/.github/workflows/ci.yml:46`): la variable de repositorio `RUNNER_CI=xeon` manda el job a `[self-hosted, xeon-ci]`; sin la variable, `ubuntu-latest`. Dependabot va al Xeon; PRs desde forks siempre a GitHub. Este plan **no** crea la variable ni registra runners: solo deja el workflow listo para que `gh variable set RUNNER_CI --body xeon` lo mueva sin tocar el archivo.

**Patrones de diseño:** no aplica ninguno (es configuración YAML y un null-check de una línea; no hay tres casos ni acoplamiento que justifiquen uno).

## Tarea 1 — Versionar `composer.lock` y proteger su sincronía

**Archivos:** `.gitignore`, `composer.lock` (nuevo en git; ya existe en el worktree, generado por `composer install`).

1. En `.gitignore` eliminar la línea `composer.lock` (línea 18, bajo `# Exclusiones originales del paquete`). Dejar `.phpunit.result.cache`, `.envrc`, `.direnv/`.
2. Añadir `composer.lock` tal cual está en el worktree. **No ejecutar `composer update`.** Si el archivo no existiera, generarlo con `composer install --no-interaction --prefer-dist --no-progress` (que crea el lock sin modificar versiones ya instaladas).

**Verificación (desde la raíz del worktree):**

```bash
{
  git check-ignore -v composer.lock; echo "check-ignore exit=$? (esperado 1: ya no está ignorado)"
  composer validate --strict --no-check-publish; echo "validate exit=$? (esperado 0)"
  grep -A1 '"name": "laravel/framework"' composer.lock | tail -1   # esperado: "version": "v13.39.0"
  grep -c '"name": "muni-graneros/laravel-muni-shared"' composer.lock  # esperado: 1
  git status --short -- .gitignore composer.lock                  # esperado: M .gitignore / A composer.lock
} 2>&1 | tee -a .superpowers/minimax/arcop-ci-node-20261030/verificacion.txt
```

**Criterios de aceptación:**
- `git check-ignore composer.lock` sale 1 (no ignorado) y `git ls-files composer.lock` lo lista tras el commit.
- `composer validate --strict --no-check-publish` sale 0 (`./composer.json is valid`, sin aviso de lock desactualizado).
- `composer.json` no cambia.

**Commit:** `git commit --only -- .gitignore composer.lock -m "Versiona composer.lock para que el CI pruebe un conjunto reproducible"` con cuerpo que explique el porqué (PHPStan se rompió solo al resolver Laravel 13 sin que nadie tocara el repo). Sin ninguna línea de atribución a la IA.

## Tarea 2 — Corregir el error de PHPStan en `AccionesController::formulario`

**Archivo:** `src/Http/Controllers/AccionesController.php`.

**Rojo primero:** `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` debe mostrar el error `:41 Cannot access property $defaults on Illuminate\Routing\Route|null` antes de tocar nada (anótalo en `verificacion.txt`).

**Cambio exacto:**

1. Añadir el import `use Illuminate\Routing\Route;` en el bloque de `use` (ordenado alfabéticamente entre `Illuminate\Http\Request` e `Illuminate\Support\Facades\Auth`; Pint lo exige).
2. Reemplazar la línea 41

   ```php
   $accion = (string) $peticion->route()->defaults['accion'];
   ```

   por

   ```php
   $ruta = $peticion->route();
   if (! $ruta instanceof Route) {
       abort(404);
   }
   $accion = (string) ($ruta->defaults['accion'] ?? '');
   ```

   `abort()` está declarado `@return never` (`vendor/laravel/framework/src/Illuminate/Foundation/helpers.php:53`), así que PHPStan estrecha `$ruta` a `Route` después del `if`. No usar `abort_unless` (es `void`, no estrecha), ni `?->`, ni `assert()`, ni `@var`, ni `@phpstan-ignore`. Si `$accion` queda `''`, `exigirTipoCorrecto()` (línea ~221) no exige tipo y la vista `arcop-panel::solicitudes.` no existe: el comportamiento para rutas reales (todas llevan `->defaults('accion', …)`, `routes/arcop.php:73`) no cambia.

**Verificación:**

```bash
{
  ./vendor/bin/pint --test
  ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress; echo "phpstan exit=$? (esperado 0)"
  ./vendor/bin/pest 2>&1 | tail -4
} 2>&1 | tee -a .superpowers/minimax/arcop-ci-node-20261030/verificacion.txt
```

**Salida esperada:** Pint `passed`; PHPStan `[OK] No errors` y exit 0; Pest `86 passed, 1 skipped` (los tests de `CicloArcopTest`, `SeparacionDePermisosTest` y `AislamientoDeRutasTest` recorren `formulario` con acciones reales, así que cubren el cambio).

**Criterios de aceptación:**
- PHPStan nivel 8 sin errores, sin baseline ni supresiones.
- Pest con el mismo número de tests en verde que antes (86) y 0 fallos.
- El diff del archivo toca solo el bloque de `use` y la línea 41 (ahora 5 líneas).

**Commit:** `git commit --only -- src/Http/Controllers/AccionesController.php -m "Comprueba que la ruta exista antes de leer sus defaults (PHPStan con Laravel 13)"`.

## Tarea 3 — Reescribir `ci.yml`: job PHP + job Node por paquete, acciones por SHA, runner por variable

**Archivos:** `.github/workflows/ci.yml` (reemplazo completo), `CHANGELOG.md` (entrada bajo `## Sin publicar`).

**Contenido exacto de `.github/workflows/ci.yml`:**

```yaml
name: CI

on:
  workflow_dispatch:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

# Mínimo privilegio: el token del job solo lee el repositorio. Ningún paso escribe.
permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

# Runner: VMs efímeras del Xeon (etiqueta xeon-ci) si la variable de repositorio
# RUNNER_CI vale `xeon`; si no, `ubuntu-latest` de GitHub. Las PR desde forks
# siguen yendo SIEMPRE a GitHub. Dependabot NO tiene excepción: sin la variable
# va a GitHub como todo lo demás, y con la variable entra como cualquier PR del
# mismo repo. La variable es el interruptor de apagado del runner propio, y un
# `|| github.actor == 'dependabot[bot]'` lo saltaría llevando código de
# dependencias sin revisar al self-hosted. Volver a GitHub es
# `gh variable delete RUNNER_CI`, sin tocar este archivo. Runbook:
# seguridad-graneros, docs/CI-RUNNERS-XEON.md.
#
# Las acciones van clavadas al commit, no al tag: «@v4» lo mueve quien mantiene
# la acción. El comentario al lado es el tag que resolvía a ese SHA al fijarlo.

jobs:
  php:
    name: Paquete Composer · Pint + PHPStan + Pest
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
        with:
          php-version: '8.4'
          coverage: none
          tools: composer:v2

      - name: Cache de dependencias Composer
        uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
        with:
          path: vendor
          key: composer-${{ runner.os }}-${{ hashFiles('composer.lock') }}
          restore-keys: composer-${{ runner.os }}-

      # El lock está versionado: si alguien toca composer.json sin regenerarlo,
      # este paso falla antes de instalar nada.
      - name: composer.json y composer.lock en sincronía
        run: composer validate --strict --no-check-publish

      # Los dos paquetes VCS (laravel-muni-shared) son públicos: no hace falta token.
      - name: Instalar dependencias
        run: composer install --no-interaction --prefer-dist --no-progress

      - name: Pint (formato)
        run: ./vendor/bin/pint --test

      # Nivel 8 sin baseline: lo fija phpstan.neon.
      - name: PHPStan
        run: ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress

      - name: Pest
        run: ./vendor/bin/pest

      # Bloquea a propósito, sin `|| true`: este panel maneja el ciclo ARCOP
      # (Ley 21.719) y un aviso de seguridad suyo llega a cada adoptante.
      - name: Auditoría de dependencias (composer audit)
        run: composer audit --no-dev --format=plain

  node:
    name: Node · ${{ matrix.paquete }}
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    strategy:
      fail-fast: false
      matrix:
        # Un job por paquete Node del repo. Al añadir otro package.json, se añade acá.
        paquete:
          - packages/arcop-open
          - apps/gen-auditor
    defaults:
      run:
        working-directory: ${{ matrix.paquete }}
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      # Node 24: la misma mayor que la imagen base de los Dockerfile
      # (node:24.19.0-bookworm-slim). engines exige >=22.12.
      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version: '24'
          cache: npm
          cache-dependency-path: ${{ matrix.paquete }}/package-lock.json

      # `npm ci` exige que package.json y package-lock.json coincidan y falla si no.
      - name: Instalar dependencias (npm ci)
        run: npm ci

      - name: Tests (node --test)
        run: npm test

      # Solo gen-auditor tiene `build` (vite); arcop-open no, y --if-present lo omite sin fallar.
      - name: Build (si el paquete lo define)
        run: npm run build --if-present

      # Bloquea a propósito: body-parser llegó a un PR (#1) sin que ningún check lo cubriera.
      - name: Auditoría de dependencias (npm audit)
        run: npm audit --audit-level=high
```

Reglas del archivo: las dos expresiones `runs-on` son el patrón del ecosistema **sin** la disyunción `|| github.actor == 'dependabot[bot]'` (ver Tarea 4; copiarlas literalmente de este plan); los SHAs son los de la tabla del diagnóstico, con el tag en comentario; no añadir `continue-on-error`, `|| true` ni secretos; no añadir `paths-ignore`.

**`CHANGELOG.md`:** bajo `## Sin publicar` añadir:

```markdown
### Cambiado

- **CI:** valida también los dos paquetes Node del repo (`packages/arcop-open`,
  `apps/gen-auditor`): `npm ci`, tests, build si existe y `npm audit
  --audit-level=high`. Acciones fijadas por SHA, `permissions: contents: read` y
  runner elegido por la variable de repositorio `RUNNER_CI` (mismo patrón que el
  resto del ecosistema). `composer.lock` pasa a estar versionado para que el CI
  pruebe siempre el mismo conjunto de dependencias.

### Corregido

- `AccionesController::formulario` comprobaba `$peticion->route()` sin
  considerar que puede ser `null`; PHPStan nivel 8 lo rechazaba con Laravel 13.
```

**Verificación (reproduce en local lo mismo que correrá el workflow):**

```bash
{
  actionlint .github/workflows/ci.yml; echo "actionlint exit=$? (esperado 0, sin salida)"
  grep -cE 'uses: [^@]+@[0-9a-f]{40} # ' .github/workflows/ci.yml   # esperado: 5 (checkout x2, setup-php, cache, setup-node)
  grep -cE 'uses: [^@]+@v[0-9]+\s*$' .github/workflows/ci.yml        # esperado: 0 (ningún tag móvil)
  grep -c "permissions:" .github/workflows/ci.yml                     # esperado: 1
  grep -c "vars.RUNNER_CI" .github/workflows/ci.yml                   # esperado: 2
  for p in packages/arcop-open apps/gen-auditor; do
    echo "### $p"
    ( cd "$p" && npm ci --no-audit --no-fund && npm test 2>&1 | grep -E '^# (pass|fail)' && npm run build --if-present && npm audit --audit-level=high; echo "exit=$?" )
  done
  composer validate --strict --no-check-publish && composer install --no-interaction --prefer-dist --no-progress >/dev/null && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress && ./vendor/bin/pest 2>&1 | tail -3 && composer audit --no-dev --format=plain
} 2>&1 | tee -a .superpowers/minimax/arcop-ci-node-20261030/verificacion.txt
```

**Salida esperada:** `actionlint` sin salida y exit 0; conteos 5 / 0 / 1 / 2; arcop-open `# pass 12` / `# fail 0` y `found 0 vulnerabilities`; gen-auditor `# pass 29` / `# fail 0`, `✓ built in …` y `found 0 vulnerabilities`; PHP: Pint `passed`, PHPStan `[OK] No errors`, Pest `86 passed, 1 skipped`, `No security vulnerability advisories found`.

**Criterios de aceptación:**
- `actionlint` limpio.
- Dos jobs (`php`, `node` con matriz de 2 paquetes); todas las `uses:` con SHA de 40 hex y comentario de tag; `permissions: contents: read` a nivel de workflow; `concurrency` definido; `runs-on` por `vars.RUNNER_CI` en los dos jobs, con la misma expresión literal del ecosistema.
- Ningún secreto referenciado; ningún `continue-on-error`.
- Los comandos del workflow, ejecutados en local en el mismo orden, salen todos 0.
- `CHANGELOG.md` con la entrada bajo `## Sin publicar`.

**Commit:** `git commit --only -- .github/workflows/ci.yml CHANGELOG.md -m "CI: valida los paquetes Node, fija acciones por SHA y elige runner por variable"` con el porqué en el cuerpo (body-parser entró sin check; runners hosted sin saldo).

## Tarea 4 — Quitar la excepción de Dependabot en `runs-on` (hallazgo MEDIUM de la revisión de seguridad del PR #2)

**Contexto (plan v2, 2026-10-30).** Las Tareas 1-3 ya están commiteadas en la rama (`21a29ac`, `0b624d0`, `fc2d0f5`) y publicadas en el PR #2. La revisión de seguridad marcó en `.github/workflows/ci.yml` (líneas 29 y 70 del archivo commiteado) la disyunción `(vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]')`: con ella, un PR de Dependabot va al runner self-hosted **aunque `RUNNER_CI` no esté definida**, es decir, se salta la variable que es el interruptor de apagado del runner propio y lleva código de dependencias sin revisar a la VM del Xeon. Es válido y se corrige. La condición de que el PR venga del mismo repo (`github.event.pull_request.head.repo.full_name == github.repository`) se conserva.

**Archivo:** `.github/workflows/ci.yml` (único archivo de esta tarea). **No tocar** los otros commits ni rehacer historia: es un commit nuevo encima de `fc2d0f5`.

**Cambio exacto:**

1. En los dos `runs-on:` (job `php` y job `node`) reemplazar literalmente

   ```
   ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
   ```

   por

   ```
   ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
   ```

2. Reemplazar el bloque de comentario de cabecera que empieza en `# Runner: VMs efímeras del Xeon` y termina en `# resto del ecosistema (runbook: seguridad-graneros, docs/CI-RUNNERS-XEON.md).` por el bloque de comentario que aparece en el YAML de la Tarea 3 de este plan (el que dice "Dependabot NO tiene excepción…"). El resto del archivo (pasos, SHAs, `permissions`, `concurrency`, matriz) no cambia.

**Verificación:**

```bash
{
  actionlint .github/workflows/ci.yml; echo "actionlint exit=$? (esperado 0, sin salida)"
  grep -c "dependabot" .github/workflows/ci.yml                                   # esperado: 1 (solo en el comentario)
  grep -c "github.actor == 'dependabot\[bot\]'" .github/workflows/ci.yml          # esperado: 1 (solo en el comentario, entre comillas invertidas)
  grep -cE "^\s+runs-on: .*github\.actor" .github/workflows/ci.yml                # esperado: 0
  grep -cE "^\s+runs-on: \\$\{\{ vars\.RUNNER_CI == 'xeon' && \(github\.event_name != 'pull_request' \|\| github\.event\.pull_request\.head\.repo\.full_name == github\.repository\) && fromJSON\('\[\"self-hosted\",\"xeon-ci\"\]'\) \|\| 'ubuntu-latest' \}\}$" .github/workflows/ci.yml  # esperado: 2
  grep -cE 'uses: [^@]+@[0-9a-f]{40} # ' .github/workflows/ci.yml                 # esperado: 5 (sin cambios)
  git diff HEAD --stat                                                              # esperado: solo .github/workflows/ci.yml
} 2>&1 | tee -a .superpowers/minimax/arcop-ci-node-20261030/verificacion.txt
```

**Salida esperada:** `actionlint` sin salida y exit 0; conteos 1 / 1 / 0 / 2 / 5; `git diff --stat` con un solo archivo.

**Criterios de aceptación:**
- Ninguna expresión `runs-on` menciona `github.actor`.
- Las dos expresiones `runs-on` son idénticas entre sí y a la del plan; conservan la condición de mismo repo.
- `actionlint` limpio; el resto del workflow sin cambios (SHAs, pasos, permisos).
- Diff limitado a `.github/workflows/ci.yml`.

**Commit:** un solo commit nuevo, `git commit --only -F <archivo-mensaje> -- .github/workflows/ci.yml`, con título `CI: Dependabot también depende de RUNNER_CI para ir al runner propio` y cuerpo que explique el porqué (la variable es el interruptor de apagado; la excepción llevaba código de dependencias sin revisar al self-hosted; hallazgo MEDIUM de la revisión de seguridad del PR #2). Sin atribución a la IA. Sin push: lo hace el arquitecto tras el APROBADO.

## Antes de `revisar`

Además de lo anterior, anexar a `verificacion.txt`:

```bash
red-team-fuzzer . 2>&1 | tee -a .superpowers/minimax/arcop-ci-node-20261030/verificacion.txt
universal-pattern-detector --with-semgrep . 2>&1 | tee -a .superpowers/minimax/arcop-ci-node-20261030/verificacion.txt
git log --oneline origin/main..HEAD 2>&1 | tee -a .superpowers/minimax/arcop-ci-node-20261030/verificacion.txt
```

Si alguno de los dos escáneres no está instalado, registrar el mensaje literal y seguir. Un hallazgo alto en el diff se corrige antes de revisar.

Reglas de commit: un commit local por tarea (las Tareas 1-3 ya están commiteadas; la Tarea 4 añade uno nuevo), mensajes en español, **sin `Co-Authored-By` ni ninguna referencia a la IA** (`.githooks/commit-msg` lo rechaza cuando está instalado). Sin push: lo hace el arquitecto después del APROBADO.

## Fuera de alcance

- Registrar runners self-hosted, crear la variable `RUNNER_CI`, tocar secretos o facturación de GitHub. El workflow queda listo; activar el Xeon es `gh variable set RUNNER_CI --body xeon` por parte de César.
- `.github/dependabot.yml` (npm en los dos paquetes, composer y github-actions). Recomendado como siguiente paso: `body-parser` se detectó a mano con `npm audit`; Dependabot lo habría propuesto solo. No va en este PR para que el diff sea solo CI.
- E2E de Playwright (`apps/gen-auditor/scripts/ui-check.mjs`, `arcop-ui-check.mjs`): necesitan navegadores y un servidor levantado; no son parte de `npm test`.
- Construir las imágenes Docker de `apps/gen-auditor` y `packages/arcop-open` en CI.
- El aviso de Vite "chunks larger than 500 kB" en `gen-auditor` (rendimiento del front, no CI).
- Actualizar el README raíz, que dice "Sin `package.json`" y ya no es cierto para el monorepo.
- La dependencia de este repo Hefesto (`buguenocesar92`) del paquete `muni-graneros/laravel-muni-shared` (público, `composer.json:12`). No es un problema técnico para el CI (no hace falta token), pero es una frontera entre entidades que César debe revisar: el paquete Composer histórico es municipal y los dos productos Node son de Hefesto bajo el mismo repo.
- Cualquier `composer update` o bump de dependencias PHP/Node.

PLAN_LISTO
