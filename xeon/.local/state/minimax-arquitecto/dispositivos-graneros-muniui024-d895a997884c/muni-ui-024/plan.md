# Plan: dispositivos-graneros sube laravel-muni-ui de ^0.19 a ^0.24 (0.24.0) y republica el tema

Repo `dispositivos-graneros`, worktree `/home/cesar/ai-worktrees/dispositivos-graneros-muniui024`, rama
`chore/claude-muni-ui-024-20261206` desde `origin/develop` en **`0938b67`** (BASE fija de todas las comparaciones).
Reemplaza al PR #135 (0.22.2, 45 commits atrás). Zona no sensible: dependencia de UI y CSS publicado.

## Diagnóstico

- `composer.json:27` pide `"muni-graneros/laravel-muni-ui": "^0.19"`; en 0.x el caret no cruza el minor, así que
  `composer update` nunca sale de 0.19. La última publicada es `v0.24.0`: tag anotado `62ffd4a…` que apunta al commit
  `1ec74f800e6c68dbab3f21db9e06645d5fb392ca` (verificado por el arquitecto con `gh api …/git/tags/62ffd4a…`; Composer
  escribe el commit en el lock).
- `composer.json:19` ya tiene `filament/filament` `^5.12.2` (lock 5.12.2): cumple el `conflict` de muni-ui 0.22
  (`filament/filament >=5.0 <5.10.1`). No hay que subir Filament.
- Notas de muni-ui leídas por el arquitecto (`CHANGELOG.md`, `docs/UPGRADE-0.20.0.md` y `docs/UPGRADE-0.21.0.md` en
  `v0.24.0`): 0.20.0, 0.21.0/0.22.0, 0.22.2 y 0.22.4 exigen republicar el tema (0.20.1 se contradice entre su cabecera y su
  sección «Republicar»: da igual, aquí se republica). 0.23.0, 0.23.1 y 0.24.0 no piden republicar. Pasos de UPGRADE
  revisados contra este repo: no hay `<x-muni::segmented>` ni `<x-muni::accordion>` (`grep -rn` en `resources/` y `app/`
  vacío), nadie redefine `--muni-field-border` ni pone bordes en `style=` en línea, y no hay capturas de regresión visual
  (`*-snapshots`) que regenerar. Ningún paso aplica más allá de constraint, republicar y commitear la copia.
- Marcas del test comprobadas por el arquitecto en `resources/css/muni-ui-filament.css@v0.24.0` (vía `gh api`) y en la
  copia actual: `fi-topbar::before` 1/0, `--muni-panel-topbar-h` 2/0, `--muni-select-chevron` 4/0,
  `.fi-sidebar .fi-sidebar-item-btn` 1/0 (en 0.24.0 / en la copia de 0.19). Todas están en 0.24.0 y faltan en la copia.
- Las imágenes del paquete (`logo-graneros.png`, tag `muni-ui-images`) las pide `MuniPanel` en el pie de la barra lateral:
  se publican también. Destino literal en `src/MuniUiServiceProvider.php:30-32@v0.24.0`:
  `__DIR__.'/../resources/images' => public_path('vendor/muni-ui')` (plano, sin subcarpeta `images`).
- El CHANGELOG de muni-ui (0.20.0, 0.22.0, 0.22.2, 0.22.4) exige republicar el tema y commitear
  `public/vendor/muni-ui/filament.css`. `composer.json:66-70` (post-update) lo republica, pero también escribe
  `core.hooksPath` en la configuración git compartida: por eso aquí se corre Composer con `--no-scripts` y se publica a mano.
- ARCOP: `CHANGELOG.md:12-16` ya prevé la 0.24: `BuscadorDePersonas::comoSeBusca()` es público y muni-ui 0.24 lo lee por
  `instanceof` o `method_exists` (marcado obsoleto; se retira en 0.25.0). Agregar `implements DescribeComoSeBusca` (shared
  1.27 ya lo tiene) queda **fuera de alcance** de este carril: es un cambio del módulo de privacidad y va en su propio slug
  antes de muni-ui 0.25.0. Los tests de ARCOP (`tests/Feature/AltaArcopBuscadorTest.php`,
  `tests/Feature/ArcopListoTest.php`) y `tests/Feature/AssetsDelPanelPublicadosTest.php` son Feature con app y base de
  datos: los corre el CI del PR, no el host.
- `tests/Unit/ComposerLockDeReleaseTest.php:56-59` fija `contentHashEsperadoDeLaRelease()` =
  `eda6777728eeceba7f11542ccd292051`. Al cambiar `composer.json` cambia el `content-hash`: ese `return` se actualiza (es la
  única edición permitida a un test existente, más una línea nueva de comentario después de `:40`; `:34-40` no se toca).
- `CLAUDE.md:439` (tabla de versiones) dice `v0.19.0 — ^0.19`; el repo registra cada cambio en `CHANGELOG.md` → «Sin publicar».

## Patrones de diseño (Refactoring Guru)

No aplica ninguno: es una subida de dependencia con republicación de assets y un test de candado, sin código de
aplicación nuevo. Introducir un patrón sería sobrediseño.

## Cómo se corre cada verificación

Una verificación a la vez, desacoplada del shell y esperada hasta su `fin`:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
D=.superpowers/minimax/muni-ui-024
V=$D/verificacion.txt
antes=$(grep -c '^### VERIFICAR fin ' "$V" 2>/dev/null); antes=${antes:-0}
setsid nohup bash $S/verificar.sh muni-ui-024 <N|final> [--rojo] '<comando literal>' >> $D/lanzamientos.log 2>&1 < /dev/null &
timeout 540 bash -c "until [ \$(grep -c '^### VERIFICAR fin ' $V) -gt $antes ]; do sleep 20; done"   # repetir hasta ver el fin
```

`verificacion.txt` solo se anexa. Sin Docker, sin suites completas, E2E ni builds locales; todo comando PHP y Composer
pasa por `~/bin/carga-segura`. Nunca subir `CARGA_*` ni `pkill -f`.

**Composer:** siempre `K=/home/cesar/ai-worktrees/dev26/composer-muni.sh` (Composer 2.11.3 con sha256 comprobado y
`COMPOSER_AUTH` de la cuenta muni-graneros; el token nunca se imprime). Nunca el `composer` del host (2.8.9: reescribe
el `content-hash` y borra los `published-time`). Si `K` sale con 90/91 o Composer responde 401/403/404, `bloqueo.md`
con la salida y terminar.

Preparación (no se verifica): `~/bin/carga-segura composer-dispositivos -- bash $K install --no-interaction --no-scripts`.
Si falla, `bloqueo.md` con la salida y terminar. Línea base (sin evidencia): `~/bin/carga-segura composer-dispositivos -- bash $K validate --no-check-publish`;
si sale distinto de 0 antes de tocar nada, `bloqueo.md` con la salida y terminar. Otra línea base sin evidencia:
`~/bin/carga-segura publicar-dispositivos -- env APP_ENV=testing php artisan package:discover`; si sale distinto de 0,
`bloqueo.md` y terminar antes del paso 1.

## Tarea 1: laravel-muni-ui 0.24 instalada y tema republicado

Test de aceptación nuevo, `tests/Unit/MuniUi024Test.php` (texto exacto; luego pasa por Pint):

```php
<?php

declare(strict_types=1);

/*
 * Candado de la subida a laravel-muni-ui 0.24. En 0.x el caret no cruza el minor y el tema del panel es una copia
 * publicada: subir el lock sin republicar deja el panel con el CSS viejo sin ningún error.
 */

function paqueteMuniUiDelLock(): array
{
    $lock = json_decode((string) file_get_contents(dirname(__DIR__, 2).'/composer.lock'), true, 512, JSON_THROW_ON_ERROR);

    foreach ($lock['packages'] as $paquete) {
        if ($paquete['name'] === 'muni-graneros/laravel-muni-ui') {
            return $paquete;
        }
    }

    throw new RuntimeException('laravel-muni-ui no está en el lock');
}

it('el composer.json pide laravel-muni-ui ^0.24', function (): void {
    $manifiesto = json_decode((string) file_get_contents(dirname(__DIR__, 2).'/composer.json'), true, 512, JSON_THROW_ON_ERROR);

    expect($manifiesto['require']['muni-graneros/laravel-muni-ui'] ?? null)->toBe('^0.24');
});

it('el composer.lock fija laravel-muni-ui en la serie 0.24', function (): void {
    expect(paqueteMuniUiDelLock()['version'])->toMatch('/^v0\.24\.\d+$/');
});

it('vendor tiene instalada la misma laravel-muni-ui que el lock', function (): void {
    $instalados = json_decode((string) file_get_contents(dirname(__DIR__, 2).'/vendor/composer/installed.json'), true, 512, JSON_THROW_ON_ERROR);
    $version = null;

    foreach ($instalados['packages'] ?? $instalados as $paquete) {
        if (($paquete['name'] ?? null) === 'muni-graneros/laravel-muni-ui') {
            $version = $paquete['version'];
        }
    }

    expect($version)->toBe(paqueteMuniUiDelLock()['version']);
});

it('cada asset que publica el tag muni-ui-filament tiene su copia idéntica', function (): void {
    $base = dirname(__DIR__, 2);
    $publicados = [
        'resources/css/muni-ui-filament.css' => 'filament.css',
        'resources/js/filepond-video.js' => 'filepond-video.js',
        'resources/js/nombre-accesible-select.js' => 'nombre-accesible-select.js',
    ];

    foreach ($publicados as $origen => $destino) {
        $origen = "$base/vendor/muni-graneros/laravel-muni-ui/$origen";
        $publicado = "$base/public/vendor/muni-ui/$destino";

        expect(is_file($origen))->toBeTrue("$origen no existe en el paquete")
            ->and(is_file($publicado))->toBeTrue("$publicado no se publicó")
            ->and(md5_file($publicado))->toBe(md5_file($origen), "$publicado no se republicó");
    }
});

it('el tag muni-ui-filament publica exactamente los tres archivos que este test vigila', function (): void {
    $proveedor = (string) file_get_contents(dirname(__DIR__, 2).'/vendor/muni-graneros/laravel-muni-ui/src/MuniUiServiceProvider.php');

    expect(preg_match("#publishes\(\[((?:(?!publishes\().)*?)\],\s*'muni-ui-filament'\)#s", $proveedor, $bloque))->toBe(1, 'no se encontró el publishes del tag muni-ui-filament');

    preg_match_all("#public_path\('vendor/muni-ui/([^']+)'\)#", $bloque[1], $destinos);

    expect($destinos[1])->toEqualCanonicalizing(['filament.css', 'filepond-video.js', 'nombre-accesible-select.js']);
});

it('cada imagen que publica el tag muni-ui-images tiene su copia idéntica', function (): void {
    $base = dirname(__DIR__, 2);
    $carpeta = "$base/vendor/muni-graneros/laravel-muni-ui/resources/images";
    $imagenes = array_values(array_filter(array_diff(scandir($carpeta) ?: [], ['.', '..']), fn (string $f): bool => is_file("$carpeta/$f")));

    expect($imagenes)->not->toBeEmpty()->toContain('logo-graneros.png');

    foreach ($imagenes as $imagen) {
        $publicado = "$base/public/vendor/muni-ui/$imagen";

        expect(is_file($publicado))->toBeTrue("$publicado no se publicó")
            ->and(md5_file($publicado))->toBe(md5_file("$carpeta/$imagen"), "$publicado no se republicó");
    }
});

it('el tema publicado trae marcas de 0.20 a 0.22.2', function (string $marca): void {
    $css = (string) file_get_contents(dirname(__DIR__, 2).'/public/vendor/muni-ui/filament.css');

    expect($css)->toContain($marca);
})->with([
    'franja del panel (0.20)' => ['fi-topbar::before'],
    'alto de la barra (0.21)' => ['--muni-panel-topbar-h'],
    'chevron del select (0.21)' => ['--muni-select-chevron'],
    'foco de la barra lateral (0.22.2)' => ['.fi-sidebar .fi-sidebar-item-btn'],
]);
```

Notas del arquitecto sobre el test: el caso «vendor tiene instalada la misma…» es un candado de coherencia, no el rojo
(el rojo lo dan los casos de `composer.json` y la serie del lock). La lista de tres es la de `src/MuniUiServiceProvider.php:40-44` en
`v0.24.0` (tag `muni-ui-filament`, leída por el arquitecto con `gh api …/contents/src/MuniUiServiceProvider.php?ref=v0.24.0`;
`muni-ui-images` publica la carpeta `resources/images` entera, `:30-32`); los demás JS de `resources/js` no se publican con ese tag.

Si después del paso 3 falla cualquier caso de `tests/Unit/MuniUi024Test.php`, **no** se cambia el test ni se copian
archivos: `bloqueo.md` con la salida de Pest y con `ls` de
`vendor/muni-graneros/laravel-muni-ui/resources/{css,js}` y de `public/vendor/muni-ui`, y terminar.

Pasos (cada línea `bash $S/verificar.sh …` se lanza con la plantilla `setsid nohup … &` + `timeout 540 until …` de la
sección «Cómo se corre», una por vez y en el mismo shell donde se definieron `S`, `D`, `V` y `K`; la siguiente no se lanza
hasta ver su `### VERIFICAR fin`):
1. Crear el test, `git add -- tests/Unit/MuniUi024Test.php` y
   `git commit --only -- tests/Unit/MuniUi024Test.php -m "test(deps): candado de laravel-muni-ui 0.24 y tema republicado"`. Rojo:
   `bash $S/verificar.sh muni-ui-024 1 --rojo 'out=$(~/bin/carga-segura pest-dispositivos -- php vendor/bin/pest tests/Unit/MuniUi024Test.php 2>&1); printf "%s\n" "$out"; printf "%s" "$out" | grep -qE "FAILED.*pide laravel-muni-ui|⨯.*pide laravel-muni-ui" && printf "%s" "$out" | grep -qE "Tests:.*failed" && exit 1; exit 0'`
   (sale 1 solo si Pest corrió y falló el caso del manifiesto; un Pest que no arranca da 0 y el rojo no cuenta). Si el
   bloque no queda `exit=1`, `bloqueo.md` con la salida y terminar.
2. Subir el paquete en dos pasos, sin `-w`/`-W` y sin scripts:
   `~/bin/carga-segura composer-dispositivos -- bash $K require "muni-graneros/laravel-muni-ui:^0.24" --no-update --no-interaction --no-scripts`
   `~/bin/carga-segura composer-dispositivos -- bash $K update muni-graneros/laravel-muni-ui:0.24.0 --no-interaction --no-scripts`
   (fijado a la 0.24.0 que exige el paso 5; el constraint del manifiesto sigue siendo `^0.24`)
   `~/bin/carga-segura composer-dispositivos -- bash $K dump-autoload --no-scripts`
   `~/bin/carga-segura publicar-dispositivos -- env APP_ENV=testing php artisan package:discover`
   Si Composer no puede resolver sin subir otro paquete, o si `dump-autoload` o `package:discover` salen distinto de 0,
   `bloqueo.md` con la salida y terminar.
3. Publicar el tema y las imágenes: `~/bin/carga-segura publicar-dispositivos -- env APP_ENV=testing php artisan vendor:publish --tag=muni-ui-filament --tag=muni-ui-images --force`.
   Si la salida dice «No publishable resources» o `artisan` no arranca, `bloqueo.md` con la salida y terminar; nunca copiar
   archivos de `vendor/` a mano. Luego `git add -- public/vendor/muni-ui`.
4. En `tests/Unit/ComposerLockDeReleaseTest.php` se editan solo dos cosas: el `return` de
   `contentHashEsperadoDeLaRelease()` (`:58`) pasa al valor de `jq -r '."content-hash"' composer.lock`, y justo después de
   la línea `:40` del comentario (que se deja con `eda6777…` como dato histórico) se agrega esta línea exacta, sin líneas
   vacías, donde `HASH` es la salida de `jq -r '."content-hash"' composer.lock`:

   ```text
    * Ese valor quedó histórico el 6-dic-2026 al subir laravel-muni-ui a ^0.24: el vigente es `HASH`.
   ```

   Formatear:
   `~/bin/carga-segura pint-dispositivos -- php vendor/bin/pint tests/Unit/MuniUi024Test.php tests/Unit/ComposerLockDeReleaseTest.php`.
   Comprobación previa sin evidencia: `~/bin/carga-segura pest-dispositivos -- php vendor/bin/pest tests/Unit/ComposerLockDeReleaseTest.php`.
   Esa comprobación debe salir 0 con todos sus casos; si no (por ejemplo `plugin-api-version` o un hash mal copiado),
   `bloqueo.md` con la salida y terminar sin lanzar el paso 5; no editar otra línea.
5. Verde y candados (uno por uno):
   `bash $S/verificar.sh muni-ui-024 1 '~/bin/carga-segura pest-dispositivos -- php vendor/bin/pest tests/Unit/MuniUi024Test.php tests/Unit/ComposerLockDeReleaseTest.php'`
   `bash $S/verificar.sh muni-ui-024 1 '~/bin/carga-segura pint-dispositivos -- php vendor/bin/pint --test tests/Unit/MuniUi024Test.php tests/Unit/ComposerLockDeReleaseTest.php'`
   `bash $S/verificar.sh muni-ui-024 1 'test "$(jq -r ".packages[]|select(.name==\"muni-graneros/laravel-muni-ui\")|\"\(.version) \(.source.reference)\"" composer.lock)" = "v0.24.0 1ec74f800e6c68dbab3f21db9e06645d5fb392ca"'`
   `bash $S/verificar.sh muni-ui-024 1 'diff <(git -c core.fsmonitor= show 0938b67:composer.lock | jq -r "[.packages[],.\"packages-dev\"[]]|map(select(.name!=\"muni-graneros/laravel-muni-ui\"))|.[]|\"\(.name) \(.version) \(.source.reference) \(.dist.reference)\"") <(jq -r "[.packages[],.\"packages-dev\"[]]|map(select(.name!=\"muni-graneros/laravel-muni-ui\"))|.[]|\"\(.name) \(.version) \(.source.reference) \(.dist.reference)\"" composer.lock)'`
   Si falla el `test … jq` o el `diff` del lock, `bloqueo.md` con la salida (para el diff, la lista de paquetes que
   aparecen o cambian) y terminar. No editar `composer.lock` a mano ni cambiar el comando.
6. Documentación: en `CLAUDE.md:439` la fila de `muni-graneros/laravel-muni-ui` cambia `v0.19.0` por `v0.24.0` y `^0.19`
   por `^0.24`, con el mismo formato que ya tiene la fila. En `CHANGELOG.md`, justo después de `## Sin publicar` y su línea vacía
   (`:11`) y antes de `### El alta ARCOP no da 500 (2026-12-05)`, se inserta este bloque exacto (seguido de una línea vacía):

   ```markdown
   ### laravel-muni-ui 0.24.0 (2026-12-06)

   - `laravel-muni-ui` sube de `^0.19` a `^0.24` (0.24.0). En 0.x el caret no cruza el minor: sin este cambio el sistema se quedaba en 0.19.
   - Tema del panel e imágenes republicados (`vendor:publish --tag=muni-ui-filament --tag=muni-ui-images`); `tests/Unit/MuniUi024Test.php` exige que la copia publicada sea idéntica a la del paquete instalado.
   - ARCOP sin cambios de texto: 0.24 lee `comoSeBusca()` por la rama de transición, que se retira en 0.25.0.
   ```
7. Commit: `git commit --only -- composer.json composer.lock public/vendor/muni-ui CLAUDE.md CHANGELOG.md tests/Unit/ComposerLockDeReleaseTest.php tests/Unit/MuniUi024Test.php -m "chore(deps): laravel-muni-ui 0.24.0 y tema del panel republicado"`.

## Verificación final

(Los dos escáneres aceptan `--base`: lo comprobó el arquitecto con `--help` en `/usr/local/bin/red-team-fuzzer` y
`/usr/local/bin/universal-pattern-detector`, «--base BASE ref git contra la que se calcula el diff».)

```bash
bash $S/verificar.sh muni-ui-024 final 'test "$(git -c core.fsmonitor= diff --name-only 0938b67 HEAD -- . ":!public/vendor/muni-ui" | LC_ALL=C sort | tr "\n" " ")" = "CHANGELOG.md CLAUDE.md composer.json composer.lock tests/Unit/ComposerLockDeReleaseTest.php tests/Unit/MuniUi024Test.php "'
bash $S/verificar.sh muni-ui-024 final 'test "$(git -c core.fsmonitor= diff 0938b67 HEAD -- tests/Unit/ComposerLockDeReleaseTest.php | grep "^[-+][^-+]" | grep -v "$(jq -r ".\"content-hash\"" composer.lock)\|eda6777728eeceba7f11542ccd292051\|Ese valor quedó histórico el 6-dic-2026 al subir laravel-muni-ui a ^0.24" | wc -l)" = 0'
bash $S/verificar.sh muni-ui-024 final '~/bin/carga-segura composer-dispositivos -- bash /home/cesar/ai-worktrees/dev26/composer-muni.sh validate --no-check-publish'
bash $S/verificar.sh muni-ui-024 final 'test -z "$(git -c core.fsmonitor= status --porcelain)"'
bash $S/verificar.sh muni-ui-024 final 'red-team-fuzzer --base 0938b67 .'
bash $S/verificar.sh muni-ui-024 final 'universal-pattern-detector --with-semgrep --base 0938b67 .'
```

(`git status --porcelain` sin `--untracked-files=no`: un asset nuevo sin seguimiento lo hace fallar. `vendor/` y
`.superpowers/` ya están en `.gitignore`; si aparecen otros archivos ajenos sin seguimiento, `bloqueo.md`.)

La suite completa (Pint + Pest con los Feature de ARCOP y `AssetsDelPanelPublicadosTest`, Playwright E2E) la corre el CI
del PR en GitHub. El push y el PR los hace el arquitecto, que antes de `revisar` agrega, como paso obligatorio:
`bash $S/verificar.sh muni-ui-024 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/dispositivos-graneros --sha "$(git -c core.fsmonitor= rev-parse HEAD)" --intervalo 120'`
con salida 0, lanzado solo después del push (el sha tiene que existir en GitHub).

## Fuera de alcance

- No tocar otros paquetes (`laravel-muni-shared`, `laravel-muni-mfa`, `candados`, Filament), `.env*`, `.githooks`,
  `~/.claude`, el arnés ni `CARGA_*`. No editar tests existentes salvo el `return` de
  `contentHashEsperadoDeLaRelease()` y la línea nueva de comentario después de `:40` (`:34-40` no se tocan). No usar el `composer` del host, `-w`/`-W` ni scripts de Composer.
- Las filas 440-441 de `CLAUDE.md` (muni-mfa y muni-shared) están desactualizadas respecto del lock: van en otro slug.
- Sin push, PR, merge ni tag. Sin `--no-verify`, sin `git add -A`/`git add .`. Sin Docker.

## Cierre de la crítica

Sellado tras 14 rondas de crítica de Opus por orden del coordinador muni (dev-9e, 6-dic, por César: «corta y sella si no
quedan objeciones altas»). Todas las objeciones de las rondas 1-14 se corrigieron salvo la 2 de la ronda 14 (assets de
otros tags o rutas que pida un render hook nuevo): eso lo cubre `AssetsDelPanelPublicadosTest` en el CI del PR, que es
condición obligatoria antes de `revisar`. Ninguna objeción abierta es alta.

PLAN_LISTO
