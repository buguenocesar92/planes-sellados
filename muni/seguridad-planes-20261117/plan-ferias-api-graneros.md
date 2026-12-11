# Plan: la imagen de ferias-api toma los assets de Filament de la etapa vendor

Base: `origin/develop` = `1971201` (2026-11-11 17:33 -0300). Slug: `assets-en-la-imagen`.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Aviso para quien selle: `origin/develop` está 326 commits DETRÁS de `origin/main` (`c6e1dc2`,
2026-11-16; develop no tiene nada que main no tenga). `Dockerfile` y `.github/workflows/ci.yml` son
idénticos en ambas ramas y el lock de main también fija Filament v5.10.3, así que los números de
línea de este plan valen para las dos. Si la rama se abre desde `main` (hotfix), cambiar
`--base origin/develop` por `--base origin/main` en los escáneres y en los criterios.

## Diagnóstico

Prevención del defecto corregido en `dispositivos-graneros` (PR #114, 2026-11-16: menú lateral del
panel sin ítems). Hoy este repo está alineado; lo que falta es que la imagen y el CI no dependan de
que alguien se acuerde de republicar.

- Los assets de Filament viajan en git (`public/js/filament` 33 archivos, `public/css/filament` 3,
  `public/fonts/filament` 8) y las vistas salen de `vendor/`. `composer.lock` fija
  `filament/filament` v5.10.3.
- `Dockerfile:206` (`COPY . .`, etapa final, `FROM dunglas/frankenphp…` en `Dockerfile:175`) trae
  el `public/` de git. `Dockerfile:210` (`COPY --from=vendor /app/vendor ./vendor`) trae el vendor
  de la etapa `vendor` (`Dockerfile:8`, `FROM composer:2 AS vendor`). Nada más toca
  `public/{js,css,fonts}/filament` en la etapa final (`Dockerfile:213` solo copia `public/build`).
- La etapa `vendor` SÍ publica los assets correctos, pero en un `public/` que se descarta:
  `Dockerfile:95-96` instala con `--no-scripts --no-autoloader`, `Dockerfile:104` hace `COPY . .`
  y `Dockerfile:119` corre `composer dump-autoload --no-interaction --optimize
  --classmap-authoritative` (sin `--no-scripts`), que dispara `post-autoload-dump`;
  `composer.json` (`scripts.post-autoload-dump`) incluye `@php artisan filament:upgrade`, y
  `filament:upgrade` llama a `filament:assets` (`vendor/filament/support/src/Commands/UpgradeCommand.php`).
- Los entrypoints no republican: `docker-entrypoint.sh:124` solo corre
  `filament:clear-cached-components` y `docker/docker-entrypoint.prod.sh:352` `filament:optimize`.
- El CI no lo ve: `.github/workflows/ci.yml:131` (job `tests`, paso «Instalar dependencias»,
  líneas 110-131) corre `composer install` CON scripts, que republica los assets en el checkout
  antes de Pest (`ci.yml:150-151`). El paso siguiente es «Preparar entorno» (`ci.yml:133`). No hay
  ningún paso que compare el resultado con git.
- Tests existentes: `tests/Feature/AssetsDelPanelPublicadosTest.php` (solo assets de
  `/vendor/muni-ui`, por HTTP) y, como modelo de test «de texto» sobre el Dockerfile,
  `tests/Feature/Integracion/DockerfileInstalaExtensionesTest.php`. Ninguno cubre esto.
- API comprobada en `filament/support` v5.10.3 (la del lock): la fachada `FilamentAsset` expone
  `getAlpineComponents()`, `getScripts()`, `getStyles()`, `getThemes()`; `Asset` tiene `isRemote()`,
  `getPath(): ?string` y `getPublicPath(): string`.
- Comprobado sobre `origin/develop`: cada archivo versionado bajo esas tres carpetas tiene un
  gemelo idéntico (sha256) en `vendor/filament/*/dist` de la 5.10.3, salvo tres huérfanos que
  Filament 5 ya no registra ni publica (`public/css/filament/forms/forms.css`,
  `public/css/filament/support/support.css`, `public/js/filament/tables/components/table.js`,
  heredados del commit `ea4e7a7`); la clave de localStorage es `filament:sidebar:collapsed_groups`
  en `public/js/filament/filament/app.js` y en la vista de vendor. Por eso
  `AssetsDeFilamentAlineadosTest` pasa desde el inicio: **el rojo de partida es
  `AssetsDeFilamentEnLaImagenTest`** (Dockerfile y CI).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es prevenir un desfase de archivos generados en la imagen y en el CI; no hay estructura de código que diseñar.

## Tarea 1

**Archivos (solo estos cuatro):**

- Crear `tests/Feature/AssetsDeFilamentEnLaImagenTest.php`.
- Crear `tests/Feature/AssetsDeFilamentAlineadosTest.php`.
- Modificar `Dockerfile`.
- Modificar `.github/workflows/ci.yml`.

Requisito del worktree: `vendor/` instalado en la versión del lock (lo deja el arquitecto). NO
correr `composer install`, `composer update`, `filament:upgrade` ni `filament:assets`: los assets
ya están alineados y ningún archivo bajo `public/` debe cambiar.

**Test 1 — `tests/Feature/AssetsDeFilamentEnLaImagenTest.php` (escribirlo primero, literal):**

```php
<?php

/**
 * La imagen de producción lleva el public/ de git (`COPY . .`) con el vendor/
 * de la etapa `vendor`: si los assets de Filament versionados quedan atrás
 * respecto de composer.lock, la imagen sirve JavaScript de una versión con
 * vistas de otra (dispositivos-graneros, 2026-11-16: menú lateral sin ítems).
 * La etapa `vendor` ya publica los assets correctos (su `composer
 * dump-autoload` dispara `filament:upgrade`); la etapa final tiene que
 * copiarlos después del `COPY . .`.
 */
it('la etapa final de la imagen toma los assets de Filament de la etapa vendor', function () {
    $dockerfile = (string) file_get_contents(base_path('Dockerfile'));

    // Se mira solo la etapa final (desde el último FROM): otra etapa puede
    // copiar el vendor también, y esa copia no es la que llega a producción.
    $inicio = strrpos($dockerfile, "\nFROM ");
    expect($inicio)->not->toBeFalse('el Dockerfile no tiene etapas');
    $final = substr($dockerfile, (int) $inicio);

    $posicionDelCodigo = strpos($final, "\nCOPY . .\n");
    $posicionDelVendor = strpos($final, "\nCOPY --from=vendor /app/vendor ./vendor\n");

    expect($posicionDelCodigo)->not->toBeFalse('falta el COPY . . en la etapa final');
    expect($posicionDelVendor)->not->toBeFalse('falta el COPY del vendor en la etapa final');
    expect($posicionDelVendor)->toBeGreaterThan((int) $posicionDelCodigo);

    foreach (['js', 'css', 'fonts'] as $tipo) {
        $linea = "COPY --from=vendor /app/public/{$tipo}/filament ./public/{$tipo}/filament";
        $posicion = strpos($final, "\n{$linea}\n");

        expect($posicion)->not->toBeFalse("falta en la etapa final del Dockerfile: {$linea}");
        expect($posicion)->toBeGreaterThan((int) $posicionDelVendor);
    }
});

it('la etapa vendor publica los assets de Filament que la etapa final copia', function () {
    // Si la etapa `vendor` dejara de publicarlos (un `--no-scripts` en el
    // dump-autoload, o el script fuera de composer.json), los COPY de arriba
    // seguirían funcionando y copiarían, en silencio, los assets de git.
    $dockerfile = (string) file_get_contents(base_path('Dockerfile'));

    expect(preg_match('/^FROM \S+ AS vendor$(.*?)(?=^FROM )/ms', $dockerfile, $etapa))->toBe(1, 'el Dockerfile no tiene una etapa «AS vendor»');
    $vendor = (string) $etapa[1];

    $posicionDelCodigo = strpos($vendor, "\nCOPY . .\n");
    $posicionDelDump = strpos($vendor, "\nRUN composer dump-autoload");

    expect($posicionDelCodigo)->not->toBeFalse('la etapa vendor no copia el código: no tendría artisan ni public/');
    expect($posicionDelDump)->not->toBeFalse('la etapa vendor no corre composer dump-autoload');
    expect($posicionDelDump)->toBeGreaterThan((int) $posicionDelCodigo);

    $lineaDelDump = (string) strtok(substr($vendor, (int) $posicionDelDump + 1), "\n");
    expect(str_contains($lineaDelDump, '--no-scripts'))->toBeFalse('composer dump-autoload con --no-scripts no corre filament:upgrade');

    $composer = json_decode((string) file_get_contents(base_path('composer.json')), true);
    expect($composer['scripts']['post-autoload-dump'] ?? [])->toContain('@php artisan filament:upgrade');
});

it('el CI falla si los assets de Filament versionados no son los de composer.lock', function () {
    $ci = (string) file_get_contents(base_path('.github/workflows/ci.yml'));

    $instalacion = strpos($ci, 'composer install --no-interaction --prefer-dist --no-progress');
    $control = strpos($ci, 'git status --porcelain -- public/js/filament public/css/filament public/fonts/filament');
    $pest = strpos($ci, "      - name: Pest\n");

    expect($instalacion)->not->toBeFalse('el CI no instala las dependencias con composer install');
    expect($pest)->not->toBeFalse('el CI no tiene el paso «Pest»');
    expect($control)->not->toBeFalse('falta en el CI el paso que compara los assets de Filament con git');
    expect($control)->toBeGreaterThan((int) $instalacion);
    expect($control)->toBeLessThan((int) $pest);
});
```

**Test 2 — `tests/Feature/AssetsDeFilamentAlineadosTest.php` (literal):**

```php
<?php

use Filament\Support\Facades\FilamentAsset;

/**
 * Los assets de Filament (public/js/filament, public/css/filament) viajan en
 * git, y las vistas salen de vendor/. Si composer.lock cambia de versión y
 * nadie republica, el panel sirve el JavaScript de una versión con las vistas
 * de otra. Pasó en dispositivos-graneros el 2026-11-16: el JS era de la 5.10.2
 * y las vistas de la 5.10.1, que guardan el estado del menú lateral bajo
 * claves distintas de localStorage. En un navegador nuevo el store quedaba en
 * null y los grupos del menú no mostraban ningún ítem.
 *
 * Se arregla con `php artisan filament:assets` y commiteando el resultado.
 */
it('cada asset de Filament publicado en public/ es el de la versión instalada', function () {
    $assets = [
        ...FilamentAsset::getAlpineComponents(),
        ...FilamentAsset::getScripts(),
        ...FilamentAsset::getStyles(),
        ...FilamentAsset::getThemes(),
    ];

    $comparados = 0;
    $desfasados = [];

    foreach ($assets as $asset) {
        if ($asset->isRemote()) {
            continue;
        }

        $comparados++;
        $origen = (string) $asset->getPath();
        $publicado = $asset->getPublicPath();

        if (! is_file($publicado) || hash_file('sha256', $origen) !== hash_file('sha256', $publicado)) {
            $desfasados[] = str_replace(base_path().DIRECTORY_SEPARATOR, '', $publicado);
        }
    }

    sort($desfasados);

    expect($comparados)->toBeGreaterThan(20, 'Filament no registró sus assets: el test no estaría comparando nada');
    expect($desfasados)->toBe([], 'correr `php artisan filament:assets` y commitear public/js/filament y public/css/filament');
});

it('el JavaScript del panel y la vista del menú usan la misma clave de localStorage', function () {
    $javascript = (string) file_get_contents(public_path('js/filament/filament/app.js'));
    $vista = (string) file_get_contents(base_path('vendor/filament/filament/resources/views/livewire/sidebar.blade.php'));

    preg_match('/collapsedGroups:\s*window\.Alpine\.\$persist\(null\)\.as\(["\']([^"\']+)["\']\)/', $javascript, $delJavascript);
    preg_match('/localStorage\.setItem\(\s*["\']([^"\']+)["\']/', $vista, $deLaVista);

    expect($delJavascript)->not->toBeEmpty('no se encontró la clave del menú en el JavaScript publicado');
    expect($deLaVista)->not->toBeEmpty('no se encontró la clave del menú en la vista de vendor');
    expect($delJavascript[1])->toBe($deLaVista[1]);
});
```

Si el segundo `it` de este test no encuentra alguna de las dos claves por un detalle de formato,
ajustar SOLO la expresión regular para que capture el mismo dato; no borrar el test ni debilitar
la comparación. Ninguno de los dos tests usa base de datos (`tests/Pest.php:19-21` no aplica
`RefreshDatabase`); si aun así el arranque los abortara, no cambiar la configuración de pruebas:
escribir `bloqueo.md`.

**Pasos:**

1. Crear los dos tests y registrar el rojo (falla el del Dockerfile/CI; el de alineación pasa
   desde el inicio, es lo esperado):

   ```bash
   bash "$S/verificar.sh" assets-en-la-imagen 1 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Feature/AssetsDeFilamentEnLaImagenTest.php'
   ```

2. `Dockerfile`: en la etapa final, ENTRE la línea 210 (`COPY --from=vendor /app/vendor ./vendor`)
   y el comentario `# Copiar assets Vite compilados en stage 2` (línea 212), dejando una línea en
   blanco antes y otra después, insertar exactamente (sin indentación):

   ```dockerfile
   # Los assets de Filament salen de la MISMA etapa que el vendor. El `COPY . .`
   # de arriba trae los que están en git, que pueden haber quedado atrás respecto
   # de composer.lock (dispositivos-graneros, 2026-11-16: JS de la 5.10.2 con
   # vistas de la 5.10.1 y el menú lateral sin ítems). La etapa `vendor` los
   # publica con `filament:upgrade` al hacer `composer dump-autoload`. Candado:
   # tests/Feature/AssetsDeFilamentEnLaImagenTest.php.
   COPY --from=vendor /app/public/js/filament ./public/js/filament
   COPY --from=vendor /app/public/css/filament ./public/css/filament
   COPY --from=vendor /app/public/fonts/filament ./public/fonts/filament
   ```

   Queda: `COPY --from=vendor /app/vendor ./vendor`, línea en blanco, este bloque, línea en blanco,
   `# Copiar assets Vite compilados en stage 2`. No tocar la etapa `vendor` ni la etapa `assets`.

3. `.github/workflows/ci.yml`: SOLO en el job `tests` («Pint + Pest»), ENTRE el final del paso
   «Instalar dependencias» (línea 131, `composer install --no-interaction --prefer-dist
   --no-progress`) y `- name: Preparar entorno` (línea 133), con la misma indentación de seis
   espacios que `- name: Preparar entorno` y una línea en blanco antes y después:

   ```yaml
         - name: Assets de Filament al día con composer.lock
           # `composer install` acaba de republicarlos (post-autoload-dump corre
           # filament:upgrade). Si git los tenía de otra versión, acá aparecen:
           # modificados o nuevos. Se arregla con `php artisan filament:assets`
           # y commiteando el resultado.
           run: |
             pendientes="$(git status --porcelain -- public/js/filament public/css/filament public/fonts/filament)"
             if [ -n "$pendientes" ]; then
               echo "::error::Los assets de Filament versionados no son los de composer.lock"
               echo "$pendientes"
               exit 1
             fi
   ```

   No tocar el job `e2e` (su `composer install` de la línea 364) ni `desplegar.yml`.

4. Registrar el verde y el resto:

   ```bash
   bash "$S/verificar.sh" assets-en-la-imagen 1 'php -d memory_limit=1G vendor/bin/pest tests/Feature/AssetsDeFilamentEnLaImagenTest.php tests/Feature/AssetsDeFilamentAlineadosTest.php tests/Feature/Integracion/DockerfileInstalaExtensionesTest.php tests/Feature/HigieneDeWorkflowsTest.php'
   bash "$S/verificar.sh" assets-en-la-imagen 1 'python3 -c "import yaml; yaml.safe_load(open(\".github/workflows/ci.yml\"))"'
   bash "$S/verificar.sh" assets-en-la-imagen 1 './vendor/bin/pint --test tests/Feature/AssetsDeFilamentEnLaImagenTest.php tests/Feature/AssetsDeFilamentAlineadosTest.php'
   bash "$S/verificar.sh" assets-en-la-imagen final 'test -z "$(git status --porcelain -- public)"'
   bash "$S/verificar.sh" assets-en-la-imagen final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
   bash "$S/verificar.sh" assets-en-la-imagen final 'red-team-fuzzer --base origin/develop .'
   bash "$S/verificar.sh" assets-en-la-imagen final 'universal-pattern-detector --with-semgrep --base origin/develop .'
   ```

   Salida esperada: código 0 en todas (el `--rojo` del paso 1 falla antes del cambio). En los
   escáneres solo un hallazgo ALTO (salida 1) obliga a detenerse y escribir `bloqueo.md`.
   No correr la suite completa (necesita MariaDB `sistema_test` y el emulador de Firestore): la
   valida el CI. No construir la imagen localmente.

5. Commit (un solo commit):

   ```bash
   git add -- tests/Feature/AssetsDeFilamentEnLaImagenTest.php tests/Feature/AssetsDeFilamentAlineadosTest.php
   git commit --only -- Dockerfile .github/workflows/ci.yml tests/Feature/AssetsDeFilamentEnLaImagenTest.php tests/Feature/AssetsDeFilamentAlineadosTest.php
   ```

   Mensaje en español, Conventional Commits, por ejemplo
   `fix(docker): la imagen toma los assets de Filament de la etapa vendor`, con el porqué en el
   cuerpo. Sin `Co-Authored-By` ni ninguna atribución a una IA.

### Criterios de aceptación

- `git diff --stat origin/develop..HEAD` toca exactamente los cuatro archivos listados.
- En el `Dockerfile`, las tres líneas `COPY --from=vendor /app/public/{js,css,fonts}/filament
  ./public/{js,css,fonts}/filament` están en la etapa final, después de
  `COPY --from=vendor /app/vendor ./vendor`, con su comentario.
- En `ci.yml`, el paso «Assets de Filament al día con composer.lock» está en el job `tests`, entre
  «Instalar dependencias» y «Preparar entorno», y falla (exit 1) si
  `git status --porcelain -- public/js/filament public/css/filament public/fonts/filament` no
  está vacío.
- `AssetsDeFilamentEnLaImagenTest` falla antes del cambio y pasa después;
  `AssetsDeFilamentAlineadosTest` pasa antes y después.
- `composer.json`, `composer.lock` y todo `public/` quedan sin cambios.

## Fuera de alcance

- La versión de Filament (`composer.json`, `composer.lock`) y republicar o borrar assets
  (incluidos los tres huérfanos del diagnóstico).
- `git push`, PR, merge y despliegue: los hace el arquitecto tras la revisión.
- Otros repos (`scaffold-laravel-filament-pwa`, `dispositivos-graneros`, etc.), `desplegar.yml`,
  el job `e2e` y los entrypoints.

PLAN_LISTO
