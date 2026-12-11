# Plan `inv-composer-org-r3`: el lock al día con la versión de Composer del CI

Zona sensible: dependencias y CI. Rama `bugfix/dev-68-composer-org` (PR #17), desde `8780919`. Sigue al r2: el
código del r2 está bien, pero el CI de #17 (corrida `47224743716`, job «Pint + Pest») falló en un solo caso:
`RepositoriosDeComposerTest` › «el lock sigue al día con composer.json» (`Failed asserting that false is true`).

## Diagnóstico

Lo reprodujo el arquitecto sin red, sobre copias de `composer.json` y `composer.lock`, fuera del repo:

- El CI instala Composer sin versión fija: `tools: composer:v2` en `.github/workflows/ci.yml:89`, `:248` y
  `consola.yml:88`. El 3-dic eso da **Composer 2.11.3**. En el Xeon está 2.8.9.
- El `content-hash` del lock depende de la versión de Composer que lo calcula:
  - con 2.11.3, el lock de la rama (`6baf6024…`, calculado con 2.8.9 en `8321c54`) sale «not up to date», y el de
    `origin/develop` también. El defecto ya estaba; el test nuevo lo destapa;
  - el hash que calcula 2.11.3 para el `composer.json` de la rama es `0eb2f999f87a20e99a125c094c0ad4e5`. Con ese hash,
    `composer validate --strict` de 2.11.3 sale 0, y el de 2.8.9 sale 2.
- `composer config policy.advisories.block false` (`ci.yml:131`, `:277`, `consola.yml:112`) **no** toca
  `composer.json` con 2.11.3: no es la causa.
- El test (`tests/Feature/RepositoriosDeComposerTest.php:96-103`) no muestra la salida de Composer cuando falla. Por
  eso el log del CI no decía el motivo.

Decisión del arquitecto: se fija Composer **2.11.3** en los tres `setup-php` del CI, y el `content-hash` se recalcula
con esa versión. Así el test deja de depender de la versión de Composer que haya ese día.

## Datos de cliente: no

Toca workflows, el lock y un test. No lee ni envía datos de personas.

## Hooks omitidos: phpstan del pre-commit

El pre-commit (`.githooks/pre-commit:88-108`) usa `vendor/bin/phpstan` si existe, y aquí existe; `PHPSTAN_HOOK_OMITIR=1`
solo actúa cuando no hay ni binario ni contenedor, así que en este worktree **no** omite nada. Se deja en el comando por
uniformidad con los otros carriles. De todos modos, PHPStan no analiza `tests/` (`phpstan.neon:19-21`) y este carril no
toca código PHP fuera de `tests/`. Commits con `git -c core.fsmonitor=false commit --only -m '…' -- <rutas>`.

## Patrones de diseño (Refactoring Guru)

No aplica: es fijar una versión de una herramienta y un hash.

## Preparación

```bash
C=/home/cesar/ai-worktrees/.herramientas/composer-2.11.3
test -x /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh && test -x /home/cesar/ai-worktrees/.herramientas/inv-composer-pest.sh && test -x "$C/composer" \
  && (cd "$C" && sha256sum -c composer.phar.sha256sum) \
  && grep -qx '04f8b003da4e3a2459056591fbfebd02b4dc3e5adeb158616b90cf55a65113ec  composer.phar' "$C/composer.phar.sha256sum" \
  && "$C/composer" --version 2>/dev/null | grep -q '^Composer version 2.11.3 ' \
  && git diff --quiet && git diff --cached --quiet && echo PREFLIGHT_OK
```

`$C/composer` es Composer 2.11.3 sobre `/usr/bin/php8.5`, la misma PHP que instala el CI (`ci.yml:86`, `:245`,
`consola.yml:85`). El arquitecto lo bajó de getcomposer.org y verificó el `sha256sum` publicado; el preflight vuelve a
verificar el digest fijo de arriba. El worktree tiene que estar limpio antes de empezar. Todas las verificaciones corren
con `env PATH="$C:$PATH"`, para que el `composer` que llama el test sea 2.11.3, como en el CI. Las rutas de los
comandos son absolutas: cada comando se puede copiar suelto.

## Tarea 1: el test exige la versión fija y muestra la salida de Composer

Archivo: solo `tests/Feature/RepositoriosDeComposerTest.php`.

- En «el lock sigue al día con composer.json» (`:96-103`):
  - guarda `$salida = $resultado->output().$resultado->errorOutput()`;
  - la aserción de éxito lleva `$salida` como mensaje: `expect($resultado->successful())->toBeTrue($salida)`;
  - conserva `->not->toContain('not up to date')` sobre `$salida`.
- Caso nuevo, «el CI instala la versión de Composer con la que se calculó el lock»:
  - parsea con `Symfony\Component\Yaml\Yaml::parseFile` `.github/workflows/ci.yml` y `.github/workflows/consola.yml`;
  - en cada job, todo paso cuyo `uses` empiece con `shivammathur/setup-php@` y tenga `with.tools` debe tener, entre sus
    herramientas separadas por coma y recortadas, exactamente una que empiece con `composer`, y esa debe ser
    `composer:2.11.3`;
  - cuenta esos pasos en los dos archivos y exige que sean **exactamente 3**, para que un `setup-php` nuevo o borrado se
    note;
  - en cada uno de esos 3 jobs, el paso **inmediatamente siguiente** al `setup-php` se llama `Versión de Composer` y su
    `run`, recortado, es exactamente `composer --version | grep -F 'Composer version 2.11.3 '`. Así el CI comprueba en
    ejecución la versión real, no solo la declarada;
  - ningún archivo de `.github/workflows/` (`*.yml` y `*.yaml`) contiene `composer:v2`, `self-update`, `composer.phar` ni
    `getcomposer.org`, para que ningún paso cambie el Composer después de la comprobación.

Rojo, con el `composer.lock` y los workflows de hoy (falla el caso nuevo porque los workflows dicen `composer:v2`, y el
del lock porque el hash es de 2.8.9):

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh inv-composer-org-r3 1 --rojo 'env PATH="/home/cesar/ai-worktrees/.herramientas/composer-2.11.3:$PATH" ~/bin/carga-segura inv-composer -- /home/cesar/ai-worktrees/.herramientas/inv-composer-pest.sh tests/Feature/RepositoriosDeComposerTest.php'
```

No se commitea solo: va en el mismo commit que la Tarea 2.

## Tarea 2: fijar Composer 2.11.3 y recalcular el hash

- `.github/workflows/ci.yml:89` y `:248`, `.github/workflows/consola.yml:88`: `tools: composer:v2` →
  `tools: composer:2.11.3`. Encima de cada uno, un comentario de una línea: el `content-hash` de `composer.lock` depende
  de la versión de Composer; subirla exige recalcularlo con la nueva.
- Inmediatamente después de cada uno de esos tres `setup-php`, un paso nuevo:
  ```yaml
        - name: Versión de Composer
          run: composer --version | grep -F 'Composer version 2.11.3 '
  ```
- `composer.lock`: cambia **solo** la línea `"content-hash"`, de `"6baf6024ba208d942adbc077a5d3dc5b"` a
  `"0eb2f999f87a20e99a125c094c0ad4e5"`. Nada más del lock. No corras `composer update` ni `composer install`: el hash se
  escribe a mano, porque es lo único que cambia.
- Comprueba el diff exacto: las líneas cambiadas del lock son solo esas dos (lo verifica el segundo comando de abajo).

Verde (en serie, en primer plano, sin cortar):

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh inv-composer-org-r3 2 'env PATH="/home/cesar/ai-worktrees/.herramientas/composer-2.11.3:$PATH" ~/bin/carga-segura inv-composer -- /home/cesar/ai-worktrees/.herramientas/pest-sin-omitidos.sh /home/cesar/ai-worktrees/.herramientas/inv-composer-pest.sh tests/Feature/RepositoriosDeComposerTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/VersionDelPaqueteCompartidoTest.php tests/Feature/MfaDelPaqueteTest.php tests/Unit/ImagenesFijadasTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/ImagenBaseTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh inv-composer-org-r3 2 'test "$(git diff -U0 HEAD -- composer.lock | grep -E "^[-+][^-+]")" = "$(printf "%s\n%s" "-    \"content-hash\": \"6baf6024ba208d942adbc077a5d3dc5b\"," "+    \"content-hash\": \"0eb2f999f87a20e99a125c094c0ad4e5\",")" && env PATH="/home/cesar/ai-worktrees/.herramientas/composer-2.11.3:$PATH" bash -c "COMPOSER_DISABLE_NETWORK=1 composer validate --no-check-publish --no-check-all --strict && ./vendor/bin/pint --test tests/Feature/RepositoriosDeComposerTest.php"'
```

`./vendor/bin/pint tests/Feature/RepositoriosDeComposerTest.php --format agent` antes del commit (solo ese archivo). Un solo commit, solo estas rutas:
`PHPSTAN_HOOK_OMITIR=1 git -c core.fsmonitor=false commit --only -m '…' -- tests/Feature/RepositoriosDeComposerTest.php .github/workflows/ci.yml .github/workflows/consola.yml composer.lock`.

## Verificación final (la corre el arquitecto después del push)

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh inv-composer-org-r3 final 'GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks 17 --watch --fail-fast -R Graneros-Municipalidad/inventario-graneros && test "$(GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr view 17 -R Graneros-Municipalidad/inventario-graneros --json headRefOid --jq .headRefOid)" = "$(git rev-parse HEAD)" && echo "headRefOid=HEAD=$(git rev-parse HEAD)"'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh inv-composer-org-r3 final 'GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks 17 -R Graneros-Municipalidad/inventario-graneros --json name,bucket | jq -e '"'"'all(.[]; .bucket == "pass" or .bucket == "skipping") and ([.[] | select(.name == "TypeScript + Vitest + build" or .name == "Pint + Pest")] | length >= 2 and all(.bucket == "pass"))'"'"''
```

Reglas: sin Docker, sin red para Composer, sin suites completas, **sin push**, sin `skip`. `verificacion.txt` es de solo
anexar. `vendor/` está enlazado con enlaces duros: no edites nada dentro. No toques archivos fuera de los cuatro de la
Tarea 2. `verificar.sh` en serie y sin cortarlo aunque `carga-segura` tarde.

## Fuera de alcance

- El Composer del `Dockerfile` (`composer:2@sha256:4ed71c…`, `:8` y `:191`): su `composer install` solo avisa si el hash
  no coincide, no falla. Alinear su versión con 2.11.3 va en un carril aparte, con su digest.
- El Composer 2.8.9 del Xeon: las verificaciones locales usan la herramienta del arquitecto.
- Verificar en el CI el digest del binario que instala `setup-php`: la comprobación de este plan es de versión, no de
  digest. Queda como riesgo residual anotado (cadena de suministro del runner), para un carril aparte.
- `tools/usar-paquete-compartido.php` y `demo-engine`: siguen como seguimiento del r2.

## Crítica de Codex (3-dic)

Gemini sin sesión (agy pidió autenticación a las 20:37), crítica de Codex registrada. Codex criticó en solo lectura
(`codex exec -s read-only`). Veredicto literal: `CRITICA: OBJECIONES`, 7 puntos, los 7 incorporados (diff exacto del
lock, comprobación de versión en ejecución y prohibición de cambiarla, PHP 8.5 en la herramienta, digest en el
preflight, nota real sobre el hook de PHPStan, Pint solo sobre el test, rutas absolutas). El digest en el CI queda como
riesgo residual. Texto en `critica-codex.md`. Se sella con `ARQ_CRITICA_PLAN=0` por la excepción de CEREBRO del 3-dic.

PLAN_LISTO
