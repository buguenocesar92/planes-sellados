# Plan: Laravel 13.44.1, Filament 5.12.0 y predis en hefesto-scaffold (slug `deps-ultimo`)

Entidad Hefesto (cuenta personal `buguenocesar92`); nada municipal. Worktree
`/home/cesar/ai-worktrees/hefesto-deps-ultimo`, rama `feature/deps-ultimo` desde `origin/develop`.
Decisión de César (2026-11-28): subir el scaffold y lo que genera a la última Laravel 13 estable (mínimo 13.44.1,
que trae el soporte para PHP 8.6) y a la última Filament 5, y añadir `predis/predis` como cliente Redis
seleccionable por `REDIS_CLIENT` (las imágenes PHP 8.6 usarán predis hasta que phpredis 6.4.0 sea estable).
Contexto: `~/Dev/reports/personal/php86-evaluacion-hefesto.md`.

## Diagnóstico

Versiones actuales (`composer.lock` de `origin/develop`, content-hash `c40cbae72bc23977775c7790c2d206d3`):

| Paquete | Lock actual | composer.json:línea |
|---|---|---|
| laravel/framework | v13.42.0 (2026-11-10) | `composer.json:22` `"^13.0"` |
| filament/filament y los 9 filament/* de producción | v5.11.0 (2026-10-26) | `composer.json:19` `"^5.10.1"` |
| filament/upgrade (dev) | v5.10.1 | `composer.json:35` `"^5.0"` |
| livewire/livewire | v4.4.8 | (lo arrastra filament/support) |
| predis/predis | no está | — |

Versiones publicadas, consultadas en packagist (`repo.packagist.org/p2/*.json`) y GitHub el 2026-11-28:

- **laravel/framework v13.44.1** (2026-11-24, la última). 13.44.0 trae «[13.x] Supports for PHP 8.6 (#61771)».
  Tiene 4 días: la regla de «al menos 2 semanas» no se puede cumplir porque 13.44.1 es el mínimo pedido.
  Requiere php ^8.3, `symfony/polyfill-php86 ^1.36` (nuevo), symfony ^7.4|^8.0; `conflict: laravel/horizon <5.47.0`
  (el scaffold no usa Horizon: el worker es `queue:work redis`, `docker-compose.prod.yml:91`).
- **filament/filament v5.12.0** (2026-11-21, la última). Se toma pese a tener 7 días porque cierra cinco avisos
  publicados ese día que afectan a `>=5.0.0 <5.12.0`: GHSA-gp6w-mvvj-9vxp (alto, contexto de tenancy mezclado
  en peticiones Livewire agrupadas), GHSA-3mm4-j4v5-px8p (alto, XSS almacenado en menciones del RichEditor),
  GHSA-p7xm-2qqv-j6pp, GHSA-hg8c-74fp-56wv y GHSA-48v4-qfrc-cp5m (medios). 5.11.3 (15 días) es la última con
  dos semanas y queda vulnerable. filament/support 5.12.0 exige `livewire/livewire ^4.4.9`.
- **predis/predis v3.7.1** (2026-11-03, 25 días): la última con más de dos semanas (3.8.0 es del 2026-11-23).
  `>=3.3.0` cierra la inyección de comandos por CRLF (aviso de 2026-09-08).

Cambios entre el lock y la nueva versión que pueden romper (leídos de las notas de release y de
`compare/v13.43.0...v13.44.1`; no hay upgrade guide para menores de 13.x ni de 5.x):

- Laravel 13.43/13.44: validación de email RFC 5321 más estricta; `exists`/`unique` comparan enteros y booleanos
  como cadenas y conservan todos los `where`; `not_regex` corregido; normalización de entrada numérica en reglas;
  validación de nombres de componentes dinámicos de Blade; escape de atributos en componentes; Predis reintenta
  comandos idempotentes tras perder la conexión; la caché Redis usa pipelines.
- Filament 5.11.1→5.12.0: códigos de recuperación de MFA por app validados; el desafío MFA ya no cuenta como intento
  de login; esquemas deshabilitados no persisten ni envían estado; `CreateAction` aísla relaciones; autorización por
  policy en columnas editables; carga diferida de columnas/entradas (opt-in) y placeholders de carga.
- El scaffold tiene MFA TOTP obligatoria en el panel (`config/mfa.php`), Shield `~4.2.0` (acepta `filament ^4.0|^5.0`,
  `CLAUDE.md` «Qué NO se puede subir sin migrar datos»: **no se toca**) y CSP con `'unsafe-inline'` para los
  `<script>` en línea de Filament (`app/Support/Csp/PoliticaDelPanel.php:11-27`).

Dónde se escriben las restricciones del proyecto generado:

- El preset `completo` copia el árbol entero del scaffold, `composer.json` y `composer.lock` incluidos
  (`presets/completo/Preset.php:41`, `CopiarArbol` con `Exclusiones::delArbolBase()`), y solo quita
  `autoload-dev.psr-4.Generador\` (`presets/completo/Preset.php:75`). **Las restricciones del proyecto generado
  son las de `composer.json` del scaffold**: no hay otra plantilla de composer.json en `presets/`, `tools/` ni
  `generador/` (`tools/aplicar-frontend-inertia-react.php:278-296` solo agrega los paquetes de Inertia).
- `packages/hefesto-php/composer.json:21-22` (`filament ^5.10.1`, `laravel ^13.0`) es una librería que no viaja
  (`PaqueteDelNucleoNoViajaTest`): queda fuera de alcance.

Redis:

- `config/database.php:24-28` solo define `default`; la sección `redis` viene entera del framework
  (`vendor/laravel/framework/config/database.php:161-163`: `'client' => env('REDIS_CLIENT', 'phpredis')`).
  `LoadConfiguration::loadConfigurationFile` hace `array_merge` de primer nivel y solo vuelve a fusionar
  `database.connections`: una clave `redis` en `config/database.php` reemplazaría la del framework entera. Por eso
  **no se toca `config/database.php`**: el cliente ya es configurable por `REDIS_CLIENT`; falta fijarlo explícito y
  documentado en `.env.example` (`.env.example:139-144`, bloque «Redis (Colas y Caché)», hoy sin `REDIS_CLIENT`)
  y que `predis/predis` esté instalado.
- `tests/Feature/EnvExampleCompletoTest.php:147-168`: una línea `REDIS_CLIENT=` prometida es válida porque la lee
  el config del framework (`clavesQueLeeElFramework`).
- `Dockerfile:16` instala la extensión `redis` (imágenes 8.5): el default `phpredis` sigue siendo correcto ahí.

Entorno del host (comprobado):

- `php` es **8.4.28** con todas las extensiones. `php8.5` (8.5.13) **no trae dom, xml, simplexml, mbstring, intl,
  sqlite ni redis**: PHPUnit no corre con él. Composer, PHPStan, Pint y los tests sin base corren con `php8.4`.
- La suite completa con base de datos se corre en PHP 8.5.13 dentro de la imagen `hefesto-scaffold-app:release-20261122`
  (`PHP_VERSION=8.5.13`) con `tools/dev/test-aislado.sh` (`CLAUDE.md` del repo, «Tests desde un worktree»).
  Ese script toma la base de un contenedor con alias de red `db` (forzable con `TEST_AISLADO_DB`) y lee sus
  credenciales de su entorno. `hefesto-scaffold-app-mariadb` está detenido, su red ya no existe y el compose
  exige secretos que el `.env` principal no tiene: se usa una MariaDB desechable propia (Tarea 1).
- **Nunca usar el stack `scaffold-laravel-filament-pwa-*`**: es municipal.
- La otra sesión dejó `chore/deps-20261128` (solo npm y workflows): no toca composer.json/lock, no hay choque.
- Carriles paralelos que también **agregan** líneas a `.env.example` y `CHANGELOG.md` (observabilidad,
  registro-21719): aquí también solo se agregan líneas, sin reordenar ni reformatear.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una subida de dependencias y una línea de configuración
  documentada; el cliente Redis ya lo elige el `RedisManager` del framework y no hay variación propia que modelar.

## Reglas para el constructor (todas las tareas)

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo comando desde la raíz del worktree.
- **Todo lo pesado va por `~/bin/carga-segura <nombre> -- …`** (composer, suites, PHPStan, escáneres).
- git siempre con `-c core.fsmonitor=false -c core.hooksPath=/dev/null`; commits con
  `git … commit --only -- <rutas>`, mensaje en español con el porqué, **sin atribución a IA**.
  **Nunca push, PR, CI, ni `gh auth switch`.**
- Composer **solo** con `.superpowers/minimax/deps-ultimo/adjuntos/composer-con-auth.sh` (PHP 8.4 y la auth de
  GitHub en el entorno del proceso; nunca un token en argv, archivos o logs). **Nunca `composer update` a secas.**
  Si Composer responde 404 en `hefesto/*` aun con el script, escribir `bloqueo.md` con el error literal y parar.
- Los tests de aceptación se copian **literalmente** con `cp` desde `adjuntos/*.php.txt` (sin el `.txt`) y no se
  editan nunca. La verificación final los compara con `cmp`.
- **No tocar**: `docker/` (en especial `docker/base/php-runtime`), `Dockerfile`, `docker-compose*.yml`, `.github/`,
  `presets/`, `generador/`, `tools/`, `packages/`, `e2e/`, `config/database.php`, ni archivos de los carriles
  observabilidad, registro-21719, wcag-ci, propagacion.
- **Si la subida rompe algo** (fallo nuevo en la suite, PHPStan o Pint): se corrige la causa en `app/`, `config/`
  (salvo `config/database.php`), `resources/` o `lang/`. Un test existente solo se ajusta si comprobaba un
  comportamiento del framework o de Filament que cambió a propósito en estas versiones (p. ej. un aviso de
  seguridad), nunca para ocultar una regresión. Cada caso se anota en `.superpowers/minimax/deps-ultimo/rupturas.md`
  (test, causa con la línea del changelog de arriba, arreglo) y en la entrada del CHANGELOG de la Tarea 3.
  Si la corrección exige tocar algo de la lista «No tocar», escribir `bloqueo.md` y parar.

## Tarea 1: vendor del lock actual y línea base de la suite

Sin cambios de código. Sirve para separar los fallos que ya tiene `develop` de los que trae la subida.

1. `~/bin/carga-segura deps-install -- bash .superpowers/minimax/deps-ultimo/adjuntos/composer-con-auth.sh install --no-progress`
   (sale 0). Después `git -c core.fsmonitor=false -c core.hooksPath=/dev/null status --porcelain` tiene que
   salir vacío; si los scripts de Composer (`filament:upgrade`) reescribieron archivos de `public/`, restaurarlos
   con `git … restore --source=HEAD -- public` y anotarlo en `entorno.md`.
2. Base de datos de pruebas desechable y propia de este carril (modo A). El contenedor `hefesto-scaffold-app-mariadb`
   no arranca (su red ya no existe) y el compose exige secretos del `.env` principal: **no se usa ni se toca**.
   Se levantan una MariaDB y un Redis con los alias `db` y `redis` que espera `tools/dev/test-aislado.sh`:

```
docker network create hefesto-depsultimo-test
f="$(mktemp)"; chmod 600 "$f"
printf 'MARIADB_ROOT_PASSWORD=%s\nMARIADB_USER=sistema\nMARIADB_PASSWORD=%s\nMARIADB_DATABASE=sistema_test\n' "$(openssl rand -hex 24)" "$(openssl rand -hex 24)" > "$f"
docker run -d --name hefesto-depsultimo-mariadb --network hefesto-depsultimo-test --network-alias db --env-file "$f" --health-cmd 'healthcheck.sh --connect --innodb_initialized' --health-interval 5s mariadb:11
shred -u "$f"
docker run -d --name hefesto-depsultimo-redis --network hefesto-depsultimo-test --network-alias redis redis:7-alpine
```

   Esperar a que `docker inspect -f '{{.State.Health.Status}}' hefesto-depsultimo-mariadb` diga `healthy`. Las
   claves son de un solo uso, viven solo en el entorno del contenedor y nunca se imprimen.
3. Línea base (modo A, PHP 8.5.13 de la imagen del scaffold), salida y código ignorados:
   `TEST_AISLADO_DB=hefesto-depsultimo-mariadb TEST_AISLADO_IMAGEN=hefesto-scaffold-app:release-20261122 ~/bin/carga-segura deps-base -- tools/dev/test-aislado.sh depsultimo --log-junit .superpowers/minimax/deps-ultimo/junit-base.xml > .superpowers/minimax/deps-ultimo/pest-base.log 2>&1`
   **Modo B** (solo si el paso 2 o 3 no puede correr; anotar el error literal en `entorno.md`):
   `~/bin/carga-segura deps-base -- php8.4 -d memory_limit=2G vendor/bin/pest --log-junit .superpowers/minimax/deps-ultimo/junit-base.xml > .superpowers/minimax/deps-ultimo/pest-base.log 2>&1`
   Los tests que necesitan MariaDB fallarán igual en la base y en la corrida final; la comparación lo absorbe.
4. Escribir `.superpowers/minimax/deps-ultimo/entorno.md`: modo usado (A/B), imagen, versión de PHP, totales
   (pasan/fallan/skip) y la lista de fallos de la base. La verificación final **tiene que usar el mismo modo**.

Verificación (las dos en verde):

```
bash $S/verificar.sh deps-ultimo 1 'test -s .superpowers/minimax/deps-ultimo/junit-base.xml && php8.4 .superpowers/minimax/deps-ultimo/adjuntos/comparar-junit.php .superpowers/minimax/deps-ultimo/junit-base.xml .superpowers/minimax/deps-ultimo/junit-base.xml'
bash $S/verificar.sh deps-ultimo 1 'test -z "$(git -c core.fsmonitor=false -c core.hooksPath=/dev/null status --porcelain)"'
```

Salida esperada del primero: `base: N casos, F fallan | nuevo: N casos, F fallan`, código 0.
Criterio: `junit-base.xml` existe, es JUnit válido con más de 1000 casos, y el árbol está limpio.

## Tarea 2: Laravel 13.44.1, Filament 5.12.0 y predis en composer.json y composer.lock

Archivos: `composer.json`, `composer.lock`, `tests/Generador/VersionesDelNucleoPhpTest.php` (adjunto),
los assets de Filament que republique `filament:upgrade` en `public/js/filament/**`, `public/css/filament/**` y
`public/fonts/filament/**`, y la tabla «Versiones de ESTE repo» de `CLAUDE.md`.

1. `cp .superpowers/minimax/deps-ultimo/adjuntos/VersionesDelNucleoPhpTest.php.txt tests/Generador/VersionesDelNucleoPhpTest.php`
2. Rojo: `bash $S/verificar.sh deps-ultimo 2 --rojo 'php8.4 -d memory_limit=1G vendor/bin/pest tests/Generador/VersionesDelNucleoPhpTest.php'`
3. Restricciones, sin resolver todavía (Composer ordena `require` solo: `sort-packages`):
   `~/bin/carga-segura deps-require -- bash .superpowers/minimax/deps-ultimo/adjuntos/composer-con-auth.sh require 'laravel/framework:^13.44.1' 'filament/filament:^5.12.0' 'predis/predis:^3.7.1' --no-update`
4. Resolución acotada (las comillas de `filament/*` son obligatorias):
   `~/bin/carga-segura deps-update -- bash .superpowers/minimax/deps-ultimo/adjuntos/composer-con-auth.sh update laravel/framework 'filament/*' predis/predis --with-dependencies --with 'predis/predis:3.7.1' --no-progress`
   Si no resuelve, repetir **una vez** con `--with-all-dependencies` en lugar de `--with-dependencies`, con la misma
   lista de paquetes. Si tampoco, `bloqueo.md` con la salida literal de Composer. Nada de agregar otros paquetes a
   la lista ni de tocar `bezhansalleh/filament-shield`.
5. Comprobar el lock: `php8.4 /usr/local/bin/composer show --locked | grep -E '^(laravel/framework|filament/filament|livewire/livewire|predis/predis) '`
   debe dar 13.44.1, 5.12.0, 4.4.9 o superior y 3.7.1. Los `hefesto/*` del lock **no cambian** de versión ni de
   `dist` (`git diff composer.lock` lo muestra).
6. `git status`: commitear también los assets de `public/` que republicó `filament:upgrade` (son los que viajan
   al proyecto generado).
7. En `CLAUDE.md`, tabla «Versiones de ESTE repo (verificado en composer.lock)»: poner las versiones reales del
   lock para `laravel/framework`, `livewire/livewire` y `filament/filament`, y agregar la fila
   `| predis/predis | \`v3.7.1\` — cliente Redis de las imágenes PHP 8.6 (\`REDIS_CLIENT=predis\`) |`.
   No tocar ninguna otra parte de `CLAUDE.md`.
8. Commit: `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- composer.json composer.lock tests/Generador/VersionesDelNucleoPhpTest.php CLAUDE.md public`
   con un mensaje como «Sube Laravel a 13.44.1 (soporte PHP 8.6), Filament a 5.12.0 (cierra cinco GHSA) y agrega
   predis 3.7.1 como cliente Redis».

Verificación (todas en verde):

```
bash $S/verificar.sh deps-ultimo 2 'php8.4 -d memory_limit=1G vendor/bin/pest tests/Generador/VersionesDelNucleoPhpTest.php tests/Generador/ElLockDeLosPaquetesHefestoTraeDistTest.php tests/Generador/ElGeneradorNoViajaNiContaminaTest.php'
bash $S/verificar.sh deps-ultimo 2 'php8.4 /usr/local/bin/composer validate --no-check-publish --no-interaction'
bash $S/verificar.sh deps-ultimo 2 'php8.4 /usr/local/bin/composer audit --locked --no-interaction'
```

Criterios de aceptación: los 8 casos de `VersionesDelNucleoPhpTest` pasan; `composer validate` no dice que el
lock está desfasado; `composer audit` sin avisos; ningún archivo fuera de la lista de esta tarea cambió.

## Tarea 3: REDIS_CLIENT explícito y documentado

Archivos: `.env.example`, `tests/Feature/ClienteDeRedisTest.php` (adjunto), `CHANGELOG.md`.

1. `cp .superpowers/minimax/deps-ultimo/adjuntos/ClienteDeRedisTest.php.txt tests/Feature/ClienteDeRedisTest.php`
2. Rojo: `bash $S/verificar.sh deps-ultimo 3 --rojo 'php8.4 -d memory_limit=1G vendor/bin/pest tests/Feature/ClienteDeRedisTest.php'`
   (falla el caso de la plantilla: `.env.example` no trae `REDIS_CLIENT`).
3. `.env.example`: en el bloque `# Redis (Colas y Caché)`, **inmediatamente después** de la línea `REDIS_PORT=6379`,
   agregar exactamente estas cuatro líneas (nada más cambia en el archivo):

```
# Cliente de Redis: phpredis (la extensión, por defecto; la traen las imágenes PHP 8.5)
# o predis (PHP puro, predis/predis ya viene en composer.json). Las imágenes PHP 8.6
# usan REDIS_CLIENT=predis hasta que phpredis 6.4.0 salga estable.
REDIS_CLIENT=phpredis
```

4. `CHANGELOG.md`: bajo `## Sin publicar`, **antes** del primer `###` existente, agregar una entrada
   `### Laravel 13.44.1, Filament 5.12.0 y predis como cliente Redis` con viñetas que digan: las versiones de → a
   y por qué (13.44.1 trae el soporte para PHP 8.6; 5.12.0 cierra GHSA-gp6w-mvvj-9vxp, GHSA-3mm4-j4v5-px8p,
   GHSA-p7xm-2qqv-j6pp, GHSA-hg8c-74fp-56wv y GHSA-48v4-qfrc-cp5m; predis 3.7.1, última con dos semanas);
   `REDIS_CLIENT` (default `phpredis`, `predis` en imágenes 8.6); cómo traerlo a un sistema ya generado
   (`composer require 'laravel/framework:^13.44.1' 'filament/filament:^5.12.0' 'predis/predis:^3.7.1' --no-update`
   + el mismo `composer update` acotado, y las cuatro líneas de `.env.example`); y cada ruptura de `rupturas.md`
   con su arreglo, o «ninguna ruptura en la suite» si no hubo.
5. Commit: `git … commit --only -- .env.example tests/Feature/ClienteDeRedisTest.php CHANGELOG.md`.

Verificación (en verde):

```
bash $S/verificar.sh deps-ultimo 3 'php8.4 -d memory_limit=1G vendor/bin/pest tests/Feature/ClienteDeRedisTest.php tests/Feature/EnvExampleCompletoTest.php tests/Generador/VersionesDelNucleoPhpTest.php'
```

Criterios: los 5 casos de `ClienteDeRedisTest` pasan sin abrir ninguna conexión a Redis; `EnvExampleCompletoTest`
sigue verde (`REDIS_CLIENT` es prometida y la lee el framework).

## Verificación final

Primero la suite completa en **el mismo modo que la Tarea 1** (salida y código ignorados aquí; la juzga el
comparador):

- Modo A: `TEST_AISLADO_DB=hefesto-depsultimo-mariadb TEST_AISLADO_IMAGEN=hefesto-scaffold-app:release-20261122 ~/bin/carga-segura deps-nuevo -- tools/dev/test-aislado.sh depsultimo --log-junit .superpowers/minimax/deps-ultimo/junit-nuevo.xml > .superpowers/minimax/deps-ultimo/pest-nuevo.log 2>&1`
- Modo B: `~/bin/carga-segura deps-nuevo -- php8.4 -d memory_limit=2G vendor/bin/pest --log-junit .superpowers/minimax/deps-ultimo/junit-nuevo.xml > .superpowers/minimax/deps-ultimo/pest-nuevo.log 2>&1`

Si el comparador lista una `FALLA NUEVA`, corregirla según «Si la subida rompe algo», commitear y volver a correr
la suite. Después, todas con `bash $S/verificar.sh deps-ultimo final '<cmd>'` y en verde:

1. `php8.4 .superpowers/minimax/deps-ultimo/adjuntos/comparar-junit.php .superpowers/minimax/deps-ultimo/junit-base.xml .superpowers/minimax/deps-ultimo/junit-nuevo.xml --inestable=ComandoNewTest`
2. `~/bin/carga-segura deps-phpstan -- php8.4 vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
3. `php8.4 vendor/bin/pint --test tests/Generador/VersionesDelNucleoPhpTest.php tests/Feature/ClienteDeRedisTest.php`
   (más cualquier `.php` de `app/`, `config/` o `resources/` que haya cambiado por una ruptura).
4. `php8.4 /usr/local/bin/composer validate --no-check-publish --no-interaction`
5. `php8.4 /usr/local/bin/composer audit --locked --no-interaction`
6. `! git -c core.fsmonitor=false -c core.hooksPath=/dev/null diff --name-only origin/develop...HEAD | grep -E '^(docker/|Dockerfile|docker-compose|\.github/|presets/|generador/|tools/|packages/|e2e/|config/database\.php)'`
7. `cmp .superpowers/minimax/deps-ultimo/adjuntos/VersionesDelNucleoPhpTest.php.txt tests/Generador/VersionesDelNucleoPhpTest.php && cmp .superpowers/minimax/deps-ultimo/adjuntos/ClienteDeRedisTest.php.txt tests/Feature/ClienteDeRedisTest.php`
8. `~/bin/carga-segura deps-fuzzer -- red-team-fuzzer .`
9. `~/bin/carga-segura deps-upd -- universal-pattern-detector --with-semgrep .`

Al terminar: el árbol queda limpio (`git status --porcelain` vacío) y `entorno.md` suma los totales de la corrida
final y las fallas ignoradas por inestables, si las hubo. Al final, después de la última corrida, borrar solo lo
que creó este carril: `docker rm -f hefesto-depsultimo-mariadb hefesto-depsultimo-redis` y
`docker network rm hefesto-depsultimo-test`.

## Fuera de alcance

- Cualquier otro bump de composer (symfony, spatie, octane, boost…) salvo lo que Composer arrastre como dependencia
  de los tres paquetes; `bezhansalleh/filament-shield` (fijado `~4.2.0`, exige migrar permisos).
- `packages/hefesto-php/composer.json` (librería que no viaja; sus restricciones `^13.0`/`^5.10.1` ya admiten las
  nuevas versiones).
- `docker/base/php-runtime`, `Dockerfile`, compose, imágenes PHP 8.6 y `REDIS_CLIENT=predis` en ellas: carril
  `php86-runtime`. Workflows de CI. Lo de los carriles observabilidad, registro-21719, wcag-ci y propagacion.
- `config/database.php` (no se redefine la sección `redis`), validación de valores inválidos de `REDIS_CLIENT`.
- npm, `package-lock.json` y la rama `chore/deps-20261128` de la otra sesión.
- Push, PR, CI, merge, tag y despliegue.

PLAN_LISTO
