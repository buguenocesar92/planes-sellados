# Plan: token-composer-sin-disco — el token de Composer no se escribe en disco (dispositivos-graneros)

Repo: muni-graneros/dispositivos-graneros. Rama: `bugfix/claude-token-composer-sin-disco-20261127` (desde `origin/develop` 9d07f98).
Worktree: `/home/cesar/ai-worktrees/dispositivos-graneros-token`. Todos los comandos se corren desde la raíz del worktree.
PHP del sistema es 8.4 y el repo exige 8.5: **todo `php` se corre con `$P85`** (`P85=/home/cesar/ai-worktrees/dev26/php85`,
un contenedor PHP 8.5 con las extensiones del runtime municipal, sin red, sobre el directorio actual).

Referencia ya aprobada y en develop: scaffold-laravel-filament-pwa PR #183. Se lee con
`git -C /home/cesar/Dev/muni/scaffold-laravel-filament-pwa -c core.fsmonitor= show origin/develop:<ruta>` para
`Dockerfile`, `.github/workflows/ci.yml` y `tests/Unit/TokenDeComposerSinDiscoTest.php`. Este plan porta ese arreglo.

## Diagnóstico

1. **Fuga a la caché de GitHub Actions (alta).** `Dockerfile:78-86`, etapa `vendor`: la RUN que monta
   `--mount=type=secret,id=composer_auth` copia el secreto a `$COMPOSER_HOME/auth.json` (`cp`, si es JSON) o lo guarda
   con `composer config --global github-oauth.github.com` (si es token crudo), y no lo borra. El token queda escrito en
   una capa intermedia. `.github/workflows/desplegar.yml` construye con `cache-to: type=gha,...,mode=max`, que exporta
   las capas intermedias a la caché de Actions: la credencial viaja a esa caché y a cualquier corrida que la restaure.
   La imagen final no la lleva (solo hace `COPY --from=vendor /app/vendor`).
2. **CI (media).** `.github/workflows/ci.yml`, pasos «Instalar dependencias» (job `tests`) e «Instalar dependencias PHP»
   (job `e2e`): `composer config --global github-oauth.github.com "$COMPOSER_GH_TOKEN"` deja el token en
   `$COMPOSER_HOME/auth.json` del runner, legible por todo paso o acción de terceros posterior del job.
3. **setup-php (media).** Los `uses: shivammathur/setup-php` de `ci.yml` escriben por su cuenta `GITHUB_TOKEN` (por
   defecto el `github.token` del job) en `$COMPOSER_HOME/auth.json`.

Ningún test de este repo llama a `composer install/update` (comprobado: los de `tests/` solo leen archivos), así que
el paso Pest **no** necesita token, a diferencia del scaffold.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**: es endurecer YAML de CI, una RUN de Dockerfile y un test de candado.

## Tarea 1 — candado: test `tests/Unit/TokenDeComposerSinDiscoTest.php`

Portar el test del scaffold (`tests/Unit/TokenDeComposerSinDiscoTest.php` de origin/develop del scaffold) a este repo,
con estas adaptaciones y nada más:
- Las funciones auxiliares con nombre propio del archivo (no chocar con las de otros tests: `grep -rn "^function "
  tests` antes de nombrar).
- Lista de pasos que llaman a Composer: los de **este** `ci.yml` cuyo `run:` (sin comentarios) contiene `composer
  install`, `composer update` o `composer audit`... **solo los que descargan paquetes**: `composer install` y
  `composer update`. `composer audit` consulta Packagist, no necesita token y no lleva COMPOSER_AUTH. El paso Pest no lleva.
- Sin los casos del scaffold que son del generador (`bin/scaffold new`, `generador.yml`, `imagen-base.yml`), que aquí
  no existen. Los workflows a revisar son todos los `.github/workflows/*.yml` del repo.
- La RUN de la etapa vendor se ejecuta en el test como en el scaffold (`sh`, `composer` falso que anota argumentos y
  COMPOSER_AUTH, secreto en archivo temporal) y se verifica que no queda nada en disco.

Casos que debe tener (los mismos del scaffold, adaptados):
1. ningún workflow guarda credenciales de Composer en disco (`composer config` con `github-oauth`/`--auth`, `auth.json`);
2. todo `uses: shivammathur/setup-php` lleva `env: GITHUB_TOKEN: ''` y no recibe `COMPOSER_TOKEN`;
3. cada paso con `composer install`/`composer update` recibe el token solo por `env.COMPOSER_AUTH` con la expresión exacta
   `${{ format('{{"github-oauth":{{"github.com":"{0}"}}}}', secrets.COMPOSER_GH_TOKEN || github.token) }}`;
4. `COMPOSER_AUTH` no se declara a nivel de workflow ni de job;
5. la etapa vendor no copia el secreto ni lo guarda con `composer config`;
6. token crudo → `composer install` recibe COMPOSER_AUTH con ese token y no toca el disco;
7. auth.json completo → llega tal cual como COMPOSER_AUTH y no toca el disco;
8. sin secreto o con el secreto vacío → instala sin COMPOSER_AUTH.

Test (rojo antes de las tareas 2 y 3):

```bash
bash $S/verificar.sh token-composer-sin-disco 1 --rojo '/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/TokenDeComposerSinDiscoTest.php'
```

Commit local: `git -c core.fsmonitor= commit --only -- tests/Unit/TokenDeComposerSinDiscoTest.php -m "test: candado de que el token de Composer no se escribe en disco"`.

## Tarea 2 — Dockerfile: la etapa vendor pasa el secreto por COMPOSER_AUTH

En la RUN de `Dockerfile` que monta `composer_auth`, reemplazar el bloque `if [ -s /run/secrets/composer_auth ] ... fi`
por la versión del scaffold: leer el secreto, si su primer carácter no vacío es `{` usarlo tal cual como
`COMPOSER_AUTH`, si no armar `{"github-oauth":{"github.com":"<token sin espacios>"}}`, `export COMPOSER_AUTH`, todo en
la misma RUN. Ni `cp` ni `composer config --global` ni `mkdir "$COMPOSER_HOME"` para el secreto. Actualizar el
comentario que explica la RUN (por qué: capa intermedia + `cache-to mode=max`). No tocar nada más del Dockerfile.

Verificaciones (`bash $S/verificar.sh token-composer-sin-disco 2 '<cmd>'`):
1. `/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/TokenDeComposerSinDiscoTest.php --filter="etapa vendor|token crudo|auth.json completo|sin secreto"` → verde.
2. `/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/ComposerEnElBuildTest.php tests/Feature/WorkflowDeDespliegueTest.php` → verde.
3. `! grep -nE "cp /run/secrets/composer_auth|config --global github-oauth" Dockerfile`.

Commit: `fix(docker): la etapa vendor no deja el token de Composer en una capa`.

## Tarea 3 — CI: COMPOSER_AUTH por paso y setup-php sin token

En `.github/workflows/ci.yml` (y en cualquier otro workflow del repo con el mismo patrón):
- Cada `uses: shivammathur/setup-php` recibe `env: GITHUB_TOKEN: ''` con el comentario del scaffold.
- Los pasos «Instalar dependencias» e «Instalar dependencias PHP»: quitar `COMPOSER_GH_TOKEN` del `env` y el bloque
  `if [ -n "$COMPOSER_GH_TOKEN" ]; then composer config --global ...; else echo ::notice...; fi` del `run:`; agregar
  `COMPOSER_AUTH` con la expresión exacta de la Tarea 1 y el comentario del scaffold. El resto del `run:` igual.
- No tocar `desplegar.yml` (pasa el token como secreto de build, correcto), ni `runs-on`, pins ni otros pasos.

Verificaciones (`bash $S/verificar.sh token-composer-sin-disco 3 '<cmd>'`):
1. `/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/TokenDeComposerSinDiscoTest.php` → verde completo.
2. `actionlint -shellcheck= -ignore 'label ".+" is unknown' .github/workflows/ci.yml` → salida 0.
3. `! grep -rnE "composer config --global" .github/workflows`.
4. `/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/ComposerEnElBuildTest.php tests/Feature/WorkflowDeDespliegueTest.php $(ls tests/Unit/*.php | grep -vE "AclDeRedisDelDespliegueTest|VersionDeFrankenphpTest")` → verde. (Decisión del arquitecto, 27-nov: `AclDeRedisDelDespliegueTest` y `VersionDeFrankenphpTest` fallan igual en `9d07f98` sin este cambio, porque la imagen php85 es Alpine sin bash y no resuelve `${APP_IMAGE}`: son del entorno local, fuera de alcance como `HigieneDeDespliegueTest`.)

Commit: `fix(ci): el token de Composer viaja por COMPOSER_AUTH y setup-php no escribe auth.json`.

## Tarea final — calidad y escáneres

- `bash $S/verificar.sh token-composer-sin-disco final '/home/cesar/ai-worktrees/dev26/php85 vendor/bin/pint --test tests/Unit/TokenDeComposerSinDiscoTest.php'` → 0.
- `bash $S/verificar.sh token-composer-sin-disco final '/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → 0 (nivel 8 del repo).
- `bash $S/verificar.sh token-composer-sin-disco final 'red-team-fuzzer .'` → 0.
- `bash $S/verificar.sh token-composer-sin-disco final 'universal-pattern-detector --with-semgrep .'` → 0.

## Fuera de alcance

- Rotar el token `COMPOSER_GH_TOKEN` o purgar la caché de Actions (lo decide César).
- `desplegar.yml`, `cache-to`, `runs-on`, pins de acciones, otros jobs, `HigieneDeDespliegueTest` (2 fallos previos de
  entorno local, ajenos).
- Push, PR, merge (lo hace el arquitecto). No editar el arnés en `~/.claude/skills`.

PLAN_LISTO
