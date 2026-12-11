# Plan: la imagen del scaffold (y la de cada sistema generado) toma los assets de Filament de la etapa vendor

Base: `origin/develop` = `e8b03df` (2026-11-16 13:47 -0300). Slug: `assets-en-la-imagen`.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Diagnóstico

Prevención del defecto corregido en `dispositivos-graneros` (PR #114, 2026-11-16: menú lateral del
panel sin ítems). Hoy el scaffold está alineado; lo que falta es que la imagen y el CI —los del
scaffold y los de cada sistema que genera— no dependan de que alguien se acuerde de republicar.

- Los assets de Filament viajan en git (`public/js/filament` 33 archivos, `public/css/filament` 3,
  `public/fonts/filament` 8) y las vistas salen de `vendor/`. `composer.lock` fija
  `filament/filament` v5.10.2.
- `Dockerfile:197` (`COPY . .`, etapa final, `FROM dunglas/frankenphp…@sha256:…` en
  `Dockerfile:166`) trae el `public/` de git. `Dockerfile:201`
  (`COPY --from=vendor /app/vendor ./vendor`) trae el vendor de la etapa `vendor` (`Dockerfile:8`,
  `FROM composer:2@sha256:… AS vendor`). `Dockerfile:204` solo copia `public/build`.
- **Diferencia con dispositivos:** la línea `COPY --from=vendor /app/vendor ./vendor` aparece DOS
  veces: también en `Dockerfile:148`, dentro de la etapa `assets` (`Dockerfile:104`), para que
  Vite resuelva `echo.js`. El arreglo va solo después de la de la línea 201, y el test mira solo
  la etapa final (desde el último `FROM`): con el `strpos` del test de dispositivos, unas líneas
  puestas por error en la etapa `assets` habrían pasado.
- La etapa `vendor` SÍ publica los assets correctos, pero en un `public/` que se descarta:
  `Dockerfile:77-78` instala con `--no-scripts --no-autoloader`, `Dockerfile:86` hace `COPY . .` y
  `Dockerfile:101` corre `composer dump-autoload --no-interaction --optimize
  --classmap-authoritative` (sin `--no-scripts`), que dispara `post-autoload-dump`;
  `composer.json` (`scripts.post-autoload-dump`) incluye `@php artisan filament:upgrade`, y
  `filament:upgrade` llama a `filament:assets` (`vendor/filament/support/src/Commands/UpgradeCommand.php`).
- Los entrypoints no republican: `docker-entrypoint.sh:106` solo corre
  `filament:clear-cached-components` y `docker/docker-entrypoint.prod.sh:81` `filament:optimize`.
- El CI no lo ve: `.github/workflows/ci.yml:131` (job `tests`, paso «Instalar dependencias»,
  líneas 110-131) corre `composer install` CON scripts, que republica los assets antes de Pest
  (`ci.yml:150-151`). El paso siguiente es «Preparar entorno» (`ci.yml:133`).
- **Dónde vive lo que heredan los sistemas generados:** no hay plantillas ni stubs. El generador
  (`scaffold` → `bin/scaffold` → `generador/`) copia el árbol del repo con `CopiarArbol` y
  `generador/Operaciones/Exclusiones.php` (`delArbolBase()`); `Dockerfile`,
  `.github/workflows/ci.yml`, `tests/Feature/**` y `public/{js,css,fonts}/filament/**` son
  archivos normales que viajan tal cual (comprobado contra las reglas: ninguno queda afuera).
  Ningún preset ni `tools/*.php` reescribe el `Dockerfile` ni el `ci.yml`. NO viajan
  `tests/Generador/**`, `presets/`, `generador/`, `bin/` ni `.github/workflows/generador.yml`.
  Por eso el arreglo va UNA sola vez, en los archivos normales del repo, y los dos tests van en
  `tests/Feature/` (viajan); el candado de que sigan viajando va en `tests/Generador/` (no viaja),
  con el estilo de `tests/Generador/AssetsDeMuniUiViajanAlProyectoTest.php`.
- Tests existentes: `tests/Feature/AssetsDelPanelPublicadosTest.php` (solo `/vendor/muni-ui`, por
  HTTP) y, como modelo de test «de texto» sobre el Dockerfile,
  `tests/Feature/CarpetasDeCacheEnElBuildTest.php`. Ninguno cubre esto. El candado
  `tests/Generador/NingunCandadoUsaToContainConMensajeTest.php` prohíbe
  `->not->toContain($aguja, $mensaje)`: los tests de este plan no lo usan.
- API comprobada en `filament/support` v5.10.2 (la del lock): la fachada `FilamentAsset` expone
  `getAlpineComponents()`, `getScripts()`, `getStyles()`, `getThemes()`; `Asset` tiene `isRemote()`,
  `getPath(): ?string` y `getPublicPath(): string`.
- Comprobado sobre `origin/develop`: cada archivo versionado bajo esas tres carpetas tiene un
  gemelo idéntico (sha256) en `vendor/filament/*/dist` de la 5.10.2, salvo tres huérfanos que
  Filament 5 ya no registra ni publica (`public/css/filament/forms/forms.css`,
  `public/css/filament/support/support.css`, `public/js/filament/tables/components/table.js`,
  del commit `f5cacae`); la clave de localStorage es `filament:sidebar:collapsed_groups` en
  `public/js/filament/filament/app.js` y en la vista de vendor. Por eso
  `AssetsDeFilamentAlineadosTest` pasa desde el inicio: **el rojo de partida es
  `AssetsDeFilamentEnLaImagenTest`** (Dockerfile y CI).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es prevenir un desfase de archivos generados en la imagen y en el CI; no hay estructura de código que diseñar.

## Tarea 1

**Archivos (solo estos seis):**

- Crear `tests/Feature/AssetsDeFilamentEnLaImagenTest.php` (viaja al sistema generado).
- Crear `tests/Feature/AssetsDeFilamentAlineadosTest.php` (viaja al sistema generado).
- Crear `tests/Generador/AssetsDeFilamentViajanAlProyectoTest.php` (no viaja).
- Modificar `Dockerfile` (viaja).
- Modificar `.github/workflows/ci.yml` (viaja).
- Modificar `CHANGELOG.md` (una entrada).

No hay plantillas que tocar: nada en `presets/`, `generador/`, `tools/` ni
`.github/workflows/generador.yml`.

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

**Test 3 — `tests/Generador/AssetsDeFilamentViajanAlProyectoTest.php` (literal):**

```php
<?php

declare(strict_types=1);

use Generador\Operaciones\Exclusiones;

/**
 * El arreglo de los assets de Filament (dispositivos-graneros, 2026-11-16:
 * JavaScript de una versión con vistas de otra, menú lateral sin ítems) vive
 * en archivos normales del scaffold: el `Dockerfile`, el `ci.yml` y dos
 * candados de `tests/Feature`. Ninguno es una plantilla: llegan al sistema
 * nuevo porque `CopiarArbol` copia el árbol con `Exclusiones::delArbolBase()`.
 * Si una regla nueva dejara afuera alguno, el sistema nacería con el defecto
 * —o sin el candado que lo detecta— y nada lo avisaría.
 */
it('lleva al proyecto nuevo el arreglo de los assets de Filament y sus candados', function () {
    $exclusiones = Exclusiones::delArbolBase();

    foreach ([
        'Dockerfile',
        '.github/workflows/ci.yml',
        'tests/Feature/AssetsDeFilamentAlineadosTest.php',
        'tests/Feature/AssetsDeFilamentEnLaImagenTest.php',
        'public/js/filament/filament/app.js',
        'public/css/filament/filament/app.css',
    ] as $ruta) {
        expect(file_exists(base_path($ruta)))->toBeTrue("{$ruta} no existe en el scaffold");
        expect($exclusiones->dejaAfuera($ruta))->toBeFalse("el generador excluye {$ruta}: el proyecto nuevo nacería sin el arreglo");
    }
});
```

Si el segundo `it` del test 2 no encuentra alguna de las dos claves por un detalle de formato,
ajustar SOLO la expresión regular para que capture el mismo dato; no borrar el test ni debilitar
la comparación. Ninguno de los tres tests usa base de datos (`tests/Pest.php:19-21` no aplica
`RefreshDatabase`); si aun así el arranque los abortara, no cambiar la configuración de pruebas:
escribir `bloqueo.md`.

**Pasos:**

1. Crear los tres tests y registrar el rojo (falla el del Dockerfile/CI; el de alineación y el
   del generador pasan desde el inicio, es lo esperado):

   ```bash
   bash "$S/verificar.sh" assets-en-la-imagen 1 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Feature/AssetsDeFilamentEnLaImagenTest.php'
   ```

2. `Dockerfile`: en la etapa FINAL, ENTRE la línea 201 (`COPY --from=vendor /app/vendor ./vendor`,
   la SEGUNDA aparición; la de la línea 148 es de la etapa `assets` y no se toca) y el comentario
   `# Copiar assets Vite compilados en stage 2` (línea 203), dejando una línea en blanco antes y
   otra después, insertar exactamente (sin indentación):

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

   No tocar el job `e2e` (su `composer install` de la línea 264), `generador.yml`,
   `desplegar.yml` ni `imagen-base.yml`.

4. `CHANGELOG.md`: bajo `## Sin publicar`, en la PRIMERA sección `### Configuración y despliegue`
   (línea 329), agregar como primer ítem:

   ```markdown
   - **La imagen de producción toma los assets de Filament de la etapa `vendor`** (`Dockerfile`,
     `.github/workflows/ci.yml`, `tests/Feature/AssetsDeFilamentEnLaImagenTest.php`,
     `tests/Feature/AssetsDeFilamentAlineadosTest.php`). `public/js/filament`, `public/css/filament` y
     `public/fonts/filament` viajan en git, pero las vistas salen de `vendor/`: si `composer.lock`
     cambiaba la versión de Filament y nadie republicaba, la imagen servía el JavaScript de una versión
     con las vistas de otra (dispositivos-graneros, 2026-11-16: el menú lateral del panel sin ítems).
     La etapa final ahora copia esas tres carpetas desde la etapa `vendor`, que ya las publicaba con
     `filament:upgrade`, y el CI falla si después de `composer install` difieren de lo versionado.
     Para traerlo a un sistema ya generado: las tres líneas `COPY --from=vendor /app/public/…` del
     `Dockerfile`, el paso «Assets de Filament al día con composer.lock» del `ci.yml` y los dos tests.
   ```

5. Registrar el verde y el resto:

   ```bash
   bash "$S/verificar.sh" assets-en-la-imagen 1 'php -d memory_limit=1G vendor/bin/pest tests/Feature/AssetsDeFilamentEnLaImagenTest.php tests/Feature/AssetsDeFilamentAlineadosTest.php tests/Generador/AssetsDeFilamentViajanAlProyectoTest.php tests/Generador/NingunCandadoUsaToContainConMensajeTest.php tests/Feature/CarpetasDeCacheEnElBuildTest.php tests/Feature/HigieneDeWorkflowsTest.php'
   bash "$S/verificar.sh" assets-en-la-imagen 1 'python3 -c "import yaml; yaml.safe_load(open(\".github/workflows/ci.yml\"))"'
   bash "$S/verificar.sh" assets-en-la-imagen 1 './vendor/bin/pint --test tests/Feature/AssetsDeFilamentEnLaImagenTest.php tests/Feature/AssetsDeFilamentAlineadosTest.php tests/Generador/AssetsDeFilamentViajanAlProyectoTest.php'
   bash "$S/verificar.sh" assets-en-la-imagen final 'test -z "$(git status --porcelain -- public presets generador tools bin)"'
   bash "$S/verificar.sh" assets-en-la-imagen final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
   bash "$S/verificar.sh" assets-en-la-imagen final 'red-team-fuzzer --base origin/develop .'
   bash "$S/verificar.sh" assets-en-la-imagen final 'universal-pattern-detector --with-semgrep --base origin/develop .'
   ```

   Salida esperada: código 0 en todas (el `--rojo` del paso 1 falla antes del cambio). En los
   escáneres solo un hallazgo ALTO (salida 1) obliga a detenerse y escribir `bloqueo.md`.
   No correr la suite completa (necesita MariaDB `sistema_test`, y el grupo «lento» genera
   proyectos enteros): la valida el CI, incluido `generador.yml`, que corre el Pest del proyecto
   generado y por lo tanto los dos tests que viajan. No construir la imagen localmente.

6. Commit (un solo commit):

   ```bash
   git add -- tests/Feature/AssetsDeFilamentEnLaImagenTest.php tests/Feature/AssetsDeFilamentAlineadosTest.php tests/Generador/AssetsDeFilamentViajanAlProyectoTest.php
   git commit --only -- Dockerfile .github/workflows/ci.yml CHANGELOG.md tests/Feature/AssetsDeFilamentEnLaImagenTest.php tests/Feature/AssetsDeFilamentAlineadosTest.php tests/Generador/AssetsDeFilamentViajanAlProyectoTest.php
   ```

   Mensaje en español, Conventional Commits, por ejemplo
   `fix(docker): la imagen toma los assets de Filament de la etapa vendor`, con el porqué en el
   cuerpo. Sin `Co-Authored-By` ni ninguna atribución a una IA.

### Criterios de aceptación

- `git diff --stat origin/develop..HEAD` toca exactamente los seis archivos listados.
- En el `Dockerfile`, las tres líneas `COPY --from=vendor /app/public/{js,css,fonts}/filament
  ./public/{js,css,fonts}/filament` están en la etapa final, después del
  `COPY --from=vendor /app/vendor ./vendor` de esa etapa, con su comentario; la etapa `assets`
  queda igual.
- En `ci.yml`, el paso «Assets de Filament al día con composer.lock» está en el job `tests`, entre
  «Instalar dependencias» y «Preparar entorno», y falla (exit 1) si
  `git status --porcelain -- public/js/filament public/css/filament public/fonts/filament` no
  está vacío.
- `AssetsDeFilamentEnLaImagenTest` falla antes del cambio y pasa después;
  `AssetsDeFilamentAlineadosTest` y `AssetsDeFilamentViajanAlProyectoTest` pasan.
- Los dos tests de `tests/Feature/` y los archivos modificados son los que copia el generador:
  no se creó ninguna plantilla ni se tocó `presets/`, `generador/`, `tools/` ni `bin/`.
- `composer.json`, `composer.lock` y todo `public/` quedan sin cambios.

## Fuera de alcance

- La versión de Filament (`composer.json`, `composer.lock`) y republicar o borrar assets
  (incluidos los tres huérfanos del diagnóstico).
- `git push`, PR, merge, publicación de versión del scaffold y despliegue: los hace el
  arquitecto tras la revisión.
- Otros repos: `ferias-api-graneros`, `dispositivos-graneros` y los sistemas ya generados (el
  arreglo no les llega solo; se propaga aparte).
- `generador.yml`, `desplegar.yml`, `imagen-base.yml`, el job `e2e` y los entrypoints.

PLAN_LISTO
