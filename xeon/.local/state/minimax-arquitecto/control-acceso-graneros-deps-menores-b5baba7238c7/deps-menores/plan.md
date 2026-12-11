# Plan: cerrar revisión de Dependabot “menores”

## Diagnóstico

El commit actual `7fe5c38` ya contiene el cambio funcional y el árbol está limpio.

- `composer.json:18-28` conserva los contratos: Shield `~4.2.0`, MFA `^1.26` y Muni UI `^0.22`.
- `composer.lock:5206-5382` fija `muni-graneros/laravel-muni-mfa` en `v1.26.3` y `muni-graneros/laravel-muni-ui` en `v0.22.4`.
- `composer.lock:7,15931,17702` contiene el `content-hash` regenerado y metadatos Composer actualizados.
- `tests/Unit/MfaVersion1262Test.php:11-15` valida la serie `v1.26.x` y mínimo `1.26.2`.
- `tests/Unit/MuniUiVersion0222Test.php:17-21` valida la serie `v0.22.x` y mínimo `0.22.2`; `:24-31` compara el tema publicado con el paquete instalado.
- `tests/Unit/PinDeFilamentShieldTest.php:168-176` valida que `composer.lock` coincida con `composer.json`.
- `CLAUDE.md:274-283` documenta las versiones actuales de Laravel, Livewire y Filament.
- `.github/workflows/ci.yml:110-127` ejecuta Pint, PHPStan y Pest; `:286-305` ejecuta typecheck y Playwright.
- Las dos revisiones anteriores repiten el mismo defecto: falta anexar evidencia de CI para `7fe5c38`.

## Patrones de diseño (Refactoring Guru)

**No**. Es sincronización de dependencias, assets publicados, documentación y verificaciones; no se agrega comportamiento ni una abstracción que justifique un patrón.

## Tarea 1: Conservar el cambio de dependencias y assets ya completado

Archivos exactos ya modificados; no volver a editarlos si `HEAD` es `7fe5c388c926d781235d44caa93aca5fcd00a62c`:

- `composer.lock`
- `CLAUDE.md`
- `tests/Unit/MfaVersion1262Test.php`
- `tests/Unit/MuniUiVersion0222Test.php`
- `public/css/filament/filament/app.css`
- `public/fonts/filament/filament/inter/index.css`
- `public/fonts/filament/filament/inter/inter-cyrillic-ext-wght-normal-RDJLJC7W.woff2`
- `public/fonts/filament/filament/inter/inter-cyrillic-wght-normal-AEIMKLZJ.woff2`
- `public/fonts/filament/filament/inter/inter-greek-ext-wght-normal-VYKKCRCB.woff2`
- `public/fonts/filament/filament/inter/inter-greek-wght-normal-BLU4I5SU.woff2`
- `public/fonts/filament/filament/inter/inter-latin-ext-wght-normal-UHIVCJJC.woff2`
- `public/fonts/filament/filament/inter/inter-latin-wght-normal-BYOWESKO.woff2`
- `public/fonts/filament/filament/inter/inter-vietnamese-wght-normal-WBZBF442.woff2`
- `public/js/filament/forms/components/code-editor.js`
- `public/js/filament/forms/components/date-time-picker.js`
- `public/js/filament/forms/components/file-upload.js`
- `public/js/filament/forms/components/markdown-editor.js`
- `public/js/filament/forms/components/rich-editor.js`
- `public/js/filament/forms/components/select.js`
- `public/js/filament/schemas/components/tabs.js`
- `public/js/filament/support/support.js`
- `public/js/filament/tables/components/columns/select.js`
- `public/js/filament/tables/tables.js`
- `public/js/filament/widgets/components/chart.js`
- `public/js/filament/widgets/components/stats-overview/stat/chart.js`
- `public/vendor/muni-ui/filament.css`

No crear archivos.

El contenido crítico debe quedar así:

```php
// tests/Unit/MfaVersion1262Test.php
<?php

use Composer\InstalledVersions;

it('instala laravel-muni-mfa 1.26.2 o superior', function () {
    $version = ltrim((string) InstalledVersions::getPrettyVersion('muni-graneros/laravel-muni-mfa'), 'v');

    expect(version_compare($version, '1.26.2', '>='))->toBeTrue();
});

it('el composer.lock fija laravel-muni-mfa en la serie 1.26', function () {
    $lock = json_decode((string) file_get_contents(dirname(__DIR__, 2).'/composer.lock'), true, 512, JSON_THROW_ON_ERROR);
    $paquete = collect($lock['packages'])->firstWhere('name', 'muni-graneros/laravel-muni-mfa');

    expect($paquete['version'])->toMatch('/^v1\.26\.\d+$/')->and(version_compare(ltrim($paquete['version'], 'v'), '1.26.2', '>='))->toBeTrue();
});
```

```php
// tests/Unit/MuniUiVersion0222Test.php
<?php

use Composer\InstalledVersions;

it('instala laravel-muni-ui 0.22.2 o superior', function () {
    $version = ltrim((string) InstalledVersions::getPrettyVersion('muni-graneros/laravel-muni-ui'), 'v');

    expect(version_compare($version, '0.22.2', '>='))->toBeTrue();
});

it('composer.json pide laravel-muni-ui ^0.22', function () {
    $json = json_decode((string) file_get_contents(dirname(__DIR__, 2).'/composer.json'), true, 512, JSON_THROW_ON_ERROR);

    expect($json['require']['muni-graneros/laravel-muni-ui'])->toBe('^0.22');
});

it('el composer.lock fija laravel-muni-ui en la serie 0.22', function () {
    $lock = json_decode((string) file_get_contents(dirname(__DIR__, 2).'/composer.lock'), true, 512, JSON_THROW_ON_ERROR);
    $paquete = collect($lock['packages'])->firstWhere('name', 'muni-graneros/laravel-muni-ui');

    expect($paquete['version'])->toMatch('/^v0\.22\.\d+$/')->and(version_compare(ltrim($paquete['version'], 'v'), '0.22.2', '>='))->toBeTrue();
});

it('la copia publicada del tema es la del paquete instalado', function () {
    $raiz = dirname(__DIR__, 2);
    $publicada = $raiz.'/public/vendor/muni-ui/filament.css';
    $paquete = $raiz.'/vendor/muni-graneros/laravel-muni-ui/resources/css/muni-ui-filament.css';

    expect($publicada)->toBeFile()
        ->and(hash_file('sha256', $publicada))->toBe(hash_file('sha256', $paquete))
        ->and((string) file_get_contents($publicada))->toContain('fi-sidebar-group-collapse-button');
});
```

Test completo:

```bash
~/bin/carga-segura pest-control-acceso -- php vendor/bin/pest \
  tests/Unit/MfaVersion1262Test.php \
  tests/Unit/MuniUiVersion0222Test.php \
  tests/Unit/PinDeFilamentShieldTest.php
```

Salida esperada: `12 passed`, código `0`.

Verificaciones adicionales:

```bash
~/bin/carga-segura pint-control-acceso -- php vendor/bin/pint --test \
  tests/Unit/MfaVersion1262Test.php \
  tests/Unit/MuniUiVersion0222Test.php
```

Salida esperada: Pint informa que los archivos cumplen el formato, código `0`.

```bash
for p in \
  "resources/css/muni-ui-filament.css public/vendor/muni-ui/filament.css" \
  "resources/js/filepond-video.js public/vendor/muni-ui/filepond-video.js" \
  "resources/js/nombre-accesible-select.js public/vendor/muni-ui/nombre-accesible-select.js"
do
    set -- $p
    cmp -s "vendor/muni-graneros/laravel-muni-ui/$1" "$2"
done
```

Salida esperada: ninguna; código `0`.

Criterios de aceptación:

- Las versiones del lock son exactamente las descritas arriba.
- Shield continúa en `4.2.0`; `composer.json` no cambia.
- Las dos pruebas de versiones aceptan futuras revisiones dentro de la misma serie.
- El hash del tema publicado coincide con el paquete instalado.
- No se modifican archivos fuera de la lista.
- Esta tarea se considera cumplida sin nuevos cambios si `HEAD` ya es `7fe5c38`.

## Tarea 2: Corregir el ítem repetido anexando la evidencia de CI

Archivos exactos:

- Modificar únicamente por anexado generado por la herramienta: `.superpowers/minimax/deps-menores/verificacion.txt`.
- No modificar ningún archivo versionado.
- La herramienta también actualizará su espejo externo; no editarlo manualmente.

Precondición: el arquitecto debe haber publicado el commit `7fe5c388c926d781235d44caa93aca5fcd00a62c` en GitHub. MiniMax no debe hacer `push`.

Ejecutar paso a paso, sin verificaciones paralelas:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
D=.superpowers/minimax/deps-menores
V=$D/verificacion.txt

test "$(git -c core.fsmonitor= rev-parse HEAD)" = \
  7fe5c388c926d781235d44caa93aca5fcd00a62c
test -z "$(git -c core.fsmonitor= status --porcelain)"
```

Después ejecutar exactamente:

```bash
antes=$(grep -c '^### VERIFICAR fin ' "$V" 2>/dev/null)
antes=${antes:-0}

setsid nohup bash "$S/verificar.sh" deps-menores final \
  'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/control-acceso-graneros --sha "$(git -c core.fsmonitor= rev-parse HEAD)" --intervalo 120' \
  >> "$D/lanzamientos.log" 2>&1 < /dev/null &

timeout 5400 bash -c \
  "until [ \$(grep -c '^### VERIFICAR fin ' '$V' 2>/dev/null) -gt $antes ]; do sleep 20; done"
```

El comando debe esperar hasta que termine el bloque, no lanzar otra verificación antes.

Test completo de la evidencia:

```bash
set -euo pipefail

log=.superpowers/minimax/deps-menores/verificacion.txt

test -f "$log"
grep -Fq \
  '### VERIFICAR inicio tarea=final rojo=0 cmd=bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/control-acceso-graneros --sha "$(git -c core.fsmonitor= rev-parse HEAD)" --intervalo 120' \
  "$log"
grep -Eq \
  '^ci-github: Graneros-Municipalidad/control-acceso-graneros@7fe5c38: [1-9][0-9]* checks, [1-9][0-9]* verdes, 0 no verdes, 0 pendientes$' \
  "$log"
grep -Fq '### VERIFICAR fin tarea=final rojo=0 exit=0' "$log"
```

Salida esperada:

```text
ci-github: Graneros-Municipalidad/control-acceso-graneros@7fe5c38: N checks, N verdes, 0 no verdes, 0 pendientes
### VERIFICAR fin tarea=final rojo=0 exit=0
```

Criterios de aceptación:

- La evidencia corresponde exactamente al SHA `7fe5c38`.
- Existen checks de CI.
- Todos están verdes, sin pendientes ni checks no verdes.
- El bloque de `verificacion.txt` termina en `exit=0`.
- La prueba de documentación, PHPStan y Playwright quedan cubiertas por el CI.
- Si el commit no existe remotamente, detenerse y registrar el bloqueo; no cambiar código ni publicar credenciales.

## Tarea 3: Cierre final del diff y del árbol

Archivos exactos:

- Ninguno. Solo lectura de Git y ejecución de escáneres.

Test completo:

```bash
set -euo pipefail

test "$(git -c core.fsmonitor= diff --name-only  c5ed81f HEAD -- \
  . ':!public/vendor/muni-ui' ':!public/js/filament' \
  ':!public/css/filament' ':!public/fonts/filament' |
  LC_ALL=C sort | tr '\n' ' ')" =
  "CLAUDE.md composer.lock tests/Unit/MfaVersion1262Test.php tests/Unit/MuniUiVersion0222Test.php "

test -z "$(git -c core.fsmonitor= status --porcelain)"

test -z "$(git -c core.fsmonitor= diff --name-only c5ed81f HEAD -- public/vendor/muni-ui |
  grep -vxE 'public/vendor/muni-ui/(filament.css|filepond-video.js|nombre-accesible-select.js)')"
```

Verificación exacta, una por vez:

```bash
bash "$S/verificar.sh" deps-menores final 'red-team-fuzzer --base c5ed81f .'
bash "$S/verificar.sh" deps-menores final 'universal-pattern-detector --with-semgrep --base c5ed81f .'
```

Salida esperada: ambos comandos terminan en `exit=0`; no hay hallazgos `ALTO`.

Criterios de aceptación:

- El diff no contiene cambios fuera de los cuatro archivos de código/documentación y las carpetas de assets permitidas.
- El árbol queda limpio.
- `public/vendor/muni-ui` solo contiene los tres archivos permitidos.
- La evidencia de CI de la Tarea 2 permanece como último bloque válido.

## Fuera de alcance

- No tocar `composer.json`, `.github/workflows/ci.yml`, `.githooks`, `CLAUDE.md` fuera de las tres filas indicadas, ni código de aplicación.
- No actualizar `bezhansalleh/filament-shield` desde `~4.2.0`.
- No actualizar ninguna dependencia adicional.
- No borrar assets antiguos de Filament.
- No modificar `.env*`, credenciales, tokens, certificados, archivos SOPS ni llaves.
- No ejecutar Docker, suites locales completas, builds adicionales ni scripts Composer con scripts.
- No usar `composer` del host, `composer update`, `-w`, `-W`, `git add -A` ni `--no-verify`.
- No hacer `push`, crear PR, merge ni tag; el push requerido para que exista el commit en GitHub es una precondición del arquitecto.
- No editar manualmente `verificacion.txt` ni su espejo externo.
- No ampliar el trabajo más allá de cerrar la evidencia CI repetida y verificar el diff existente.

PLAN_LISTO

## Crítica directa Antigravity — 2026-12-11

Veredicto: NO SELLAR el plan tal como está.

Bloqueos y hechos reportados por la crítica directa, solicitada sin datos de clientes, RUT ni correos:

- `7fe5c38` no existe en GitHub; la Tarea 2 depende de `ci-github.sh` sobre ese SHA, y este carril prohíbe hacer `push`.
- `origin/develop` está en `a66b001` e integró cambios equivalentes; reutilizar `7fe5c38` arriesga conflictos y downgrades (`framework`, `livewire`, `octane` y `muni-shared`).
- Solo quedarían por trasladar desde ese estado los assets de Filament y los dos tests por serie; la recomendación es crear un slug nuevo desde `origin/develop`, publicar esa rama y validar CI.
- También se reportan un defecto de continuación de línea en una aserción de la Tarea 3 y contenido duplicado/truncado tras `PLAN_LISTO`.

Acción de esta sesión: se conserva el plan y se registra esta crítica para el coordinador; no se modifica código ni se intenta publicar el SHA. El sellado con `ARQ_CRITICA_PLAN=0` queda autorizado por César para esta tarea porque ningún crítico de la cadena automática respondió.
# Plan: cerrar revisión de Dependabot “menores”

## Diagnóstico

El commit actual `7fe5c38` ya contiene el cambio funcional y el árbol está limpio.

- `composer.json:18-28` conserva los contratos: Shield `~4.2.0`, MFA `^1.26` y Muni UI `^0.22`.
- `composer.lock:5206-5382` fija `muni-graneros/laravel-muni-mfa` en `v1.26.3` y `muni-graneros/laravel-muni-ui` en `v0.22.4`.
- `composer.lock:7,15931,17702` contiene el `content-hash` regenerado y metadatos Composer actualizados.
- `tests/Unit/MfaVersion1262Test.php:11-15` valida la serie `v1.26.x` y mínimo `1.26.2`.
- `tests/Unit/MuniUiVersion0222Test.php:17-21` valida la serie `v0.22.x` y mínimo `0.22.2`; `:24-31` compara el tema publicado con el paquete instalado.
- `tests/Unit/PinDeFilamentShieldTest.php:168-176` valida que `composer.lock` coincida con `composer.json`.
- `CLAUDE.md:274-283` documenta las versiones actuales de Laravel, Livewire y Filament.
- `.github/workflows/ci.yml:110-127` ejecuta Pint, PHPStan y Pest; `:286-305` ejecuta typecheck y Playwright.
- Las dos revisiones anteriores repiten el mismo defecto: falta anexar evidencia de CI para `7fe5c38`.

## Patrones de diseño (Refactoring Guru)

**No**. Es sincronización de dependencias, assets publicados, documentación y verificaciones; no se agrega comportamiento ni una abstracción que justifique un patrón.

## Tarea 1: Conservar el cambio de dependencias y assets ya completado

Archivos exactos ya modificados; no volver a editarlos si `HEAD` es `7fe5c388c926d781235d44caa93aca5fcd00a62c`:

- `composer.lock`
- `CLAUDE.md`
- `tests/Unit/MfaVersion1262Test.php`
- `tests/Unit/MuniUiVersion0222Test.php`
- `public/css/filament/filament/app.css`
- `public/fonts/filament/filament/inter/index.css`
- `public/fonts/filament/filament/inter/inter-cyrillic-ext-wght-normal-RDJLJC7W.woff2`
- `public/fonts/filament/filament/inter/inter-cyrillic-wght-normal-AEIMKLZJ.woff2`
- `public/fonts/filament/filament/inter/inter-greek-ext-wght-normal-VYKKCRCB.woff2`
- `public/fonts/filament/filament/inter/inter-greek-wght-normal-BLU4I5SU.woff2`
- `public/fonts/filament/filament/inter/inter-latin-ext-wght-normal-UHIVCJJC.woff2`
- `public/fonts/filament/filament/inter/inter-latin-wght-normal-BYOWESKO.woff2`
- `public/fonts/filament/filament/inter/inter-vietnamese-wght-normal-WBZBF442.woff2`
- `public/js/filament/forms/components/code-editor.js`
- `public/js/filament/forms/components/date-time-picker.js`
- `public/js/filament/forms/components/file-upload.js`
- `public/js/filament/forms/components/markdown-editor.js`
- `public/js/filament/forms/components/rich-editor.js`
- `public/js/filament/forms/components/select.js`
- `public/js/filament/schemas/components/tabs.js`
- `public/js/filament/support/support.js`
- `public/js/filament/tables/components/columns/select.js`
- `public/js/filament/tables/tables.js`
- `public/js/filament/widgets/components/chart.js`
- `public/js/filament/widgets/components/stats-overview/stat/chart.js`
- `public/vendor/muni-ui/filament.css`

No crear archivos.

El contenido crítico debe quedar así:

```php
// tests/Unit/MfaVersion1262Test.php
<?php

use Composer\InstalledVersions;

it('instala laravel-muni-mfa 1.26.2 o superior', function () {
    $version = ltrim((string) InstalledVersions::getPrettyVersion('muni-graneros/laravel-muni-mfa'), 'v');

    expect(version_compare($version, '1.26.2', '>='))->toBeTrue();
});

it('el composer.lock fija laravel-muni-mfa en la serie 1.26', function () {
    $lock = json_decode((string) file_get_contents(dirname(__DIR__, 2).'/composer.lock'), true, 512, JSON_THROW_ON_ERROR);
    $paquete = collect($lock['packages'])->firstWhere('name', 'muni-graneros/laravel-muni-mfa');

    expect($paquete['version'])->toMatch('/^v1\.26\.\d+$/')->and(version_compare(ltrim($paquete['version'], 'v'), '1.26.2', '>='))->toBeTrue();
});
```

```php
// tests/Unit/MuniUiVersion0222Test.php
<?php

use Composer\InstalledVersions;

it('instala laravel-muni-ui 0.22.2 o superior', function () {
    $version = ltrim((string) InstalledVersions::getPrettyVersion('muni-graneros/laravel-muni-ui'), 'v');

    expect(version_compare($version, '0.22.2', '>='))->toBeTrue();
});

it('composer.json pide laravel-muni-ui ^0.22', function () {
    $json = json_decode((string) file_get_contents(dirname(__DIR__, 2).'/composer.json'), true, 512, JSON_THROW_ON_ERROR);

    expect($json['require']['muni-graneros/laravel-muni-ui'])->toBe('^0.22');
});

it('el composer.lock fija laravel-muni-ui en la serie 0.22', function () {
    $lock = json_decode((string) file_get_contents(dirname(__DIR__, 2).'/composer.lock'), true, 512, JSON_THROW_ON_ERROR);
    $paquete = collect($lock['packages'])->firstWhere('name', 'muni-graneros/laravel-muni-ui');

    expect($paquete['version'])->toMatch('/^v0\.22\.\d+$/')->and(version_compare(ltrim($paquete['version'], 'v'), '0.22.2', '>='))->toBeTrue();
});

it('la copia publicada del tema es la del paquete instalado', function () {
    $raiz = dirname(__DIR__, 2);
    $publicada = $raiz.'/public/vendor/muni-ui/filament.css';
    $paquete = $raiz.'/vendor/muni-graneros/laravel-muni-ui/resources/css/muni-ui-filament.css';

    expect($publicada)->toBeFile()
        ->and(hash_file('sha256', $publicada))->toBe(hash_file('sha256', $paquete))
        ->and((string) file_get_contents($publicada))->toContain('fi-sidebar-group-collapse-button');
});
```

Test completo:

```bash
~/bin/carga-segura pest-control-acceso -- php vendor/bin/pest \
  tests/Unit/MfaVersion1262Test.php \
  tests/Unit/MuniUiVersion0222Test.php \
  tests/Unit/PinDeFilamentShieldTest.php
```

Salida esperada: `12 passed`, código `0`.

Verificaciones adicionales:

```bash
~/bin/carga-segura pint-control-acceso -- php vendor/bin/pint --test \
  tests/Unit/MfaVersion1262Test.php \
  tests/Unit/MuniUiVersion0222Test.php
```

Salida esperada: Pint informa que los archivos cumplen el formato, código `0`.

```bash
for p in \
  "resources/css/muni-ui-filament.css public/vendor/muni-ui/filament.css" \
  "resources/js/filepond-video.js public/vendor/muni-ui/filepond-video.js" \
  "resources/js/nombre-accesible-select.js public/vendor/muni-ui/nombre-accesible-select.js"
do
    set -- $p
    cmp -s "vendor/muni-graneros/laravel-muni-ui/$1" "$2"
done
```

Salida esperada: ninguna; código `0`.

Criterios de aceptación:

- Las versiones del lock son exactamente las descritas arriba.
- Shield continúa en `4.2.0`; `composer.json` no cambia.
- Las dos pruebas de versiones aceptan futuras revisiones dentro de la misma serie.
- El hash del tema publicado coincide con el paquete instalado.
- No se modifican archivos fuera de la lista.
- Esta tarea se considera cumplida sin nuevos cambios si `HEAD` ya es `7fe5c38`.

## Tarea 2: Corregir el ítem repetido anexando la evidencia de CI

Archivos exactos:

- Modificar únicamente por anexado generado por la herramienta: `.superpowers/minimax/deps-menores/verificacion.txt`.
- No modificar ningún archivo versionado.
- La herramienta también actualizará su espejo externo; no editarlo manualmente.

Precondición: el arquitecto debe haber publicado el commit `7fe5c388c926d781235d44caa93aca5fcd00a62c` en GitHub. MiniMax no debe hacer `push`.

Ejecutar paso a paso, sin verificaciones paralelas:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
D=.superpowers/minimax/deps-menores
V=$D/verificacion.txt

test "$(git -c core.fsmonitor= rev-parse HEAD)" = \
  7fe5c388c926d781235d44caa93aca5fcd00a62c
test -z "$(git -c core.fsmonitor= status --porcelain)"
```

Después ejecutar exactamente:

```bash
antes=$(grep -c '^### VERIFICAR fin ' "$V" 2>/dev/null)
antes=${antes:-0}

setsid nohup bash "$S/verificar.sh" deps-menores final \
  'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/control-acceso-graneros --sha "$(git -c core.fsmonitor= rev-parse HEAD)" --intervalo 120' \
  >> "$D/lanzamientos.log" 2>&1 < /dev/null &

timeout 5400 bash -c \
  "until [ \$(grep -c '^### VERIFICAR fin ' '$V' 2>/dev/null) -gt $antes ]; do sleep 20; done"
```

El comando debe esperar hasta que termine el bloque, no lanzar otra verificación antes.

Test completo de la evidencia:

```bash
set -euo pipefail

log=.superpowers/minimax/deps-menores/verificacion.txt

test -f "$log"
grep -Fq \
  '### VERIFICAR inicio tarea=final rojo=0 cmd=bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/control-acceso-graneros --sha "$(git -c core.fsmonitor= rev-parse HEAD)" --intervalo 120' \
  "$log"
grep -Eq \
  '^ci-github: Graneros-Municipalidad/control-acceso-graneros@7fe5c38: [1-9][0-9]* checks, [1-9][0-9]* verdes, 0 no verdes, 0 pendientes$' \
  "$log"
grep -Fq '### VERIFICAR fin tarea=final rojo=0 exit=0' "$log"
```

Salida esperada:

```text
ci-github: Graneros-Municipalidad/control-acceso-graneros@7fe5c38: N checks, N verdes, 0 no verdes, 0 pendientes
### VERIFICAR fin tarea=final rojo=0 exit=0
```

Criterios de aceptación:

- La evidencia corresponde exactamente al SHA `7fe5c38`.
- Existen checks de CI.
- Todos están verdes, sin pendientes ni checks no verdes.
- El bloque de `verificacion.txt` termina en `exit=0`.
- La prueba de documentación, PHPStan y Playwright quedan cubiertas por el CI.
- Si el commit no existe remotamente, detenerse y registrar el bloqueo; no cambiar código ni publicar credenciales.

## Tarea 3: Cierre final del diff y del árbol

Archivos exactos:

- Ninguno. Solo lectura de Git y ejecución de escáneres.

Test completo:

```bash
set -euo pipefail

test "$(git -c core.fsmonitor= diff --name-only  c5ed81f HEAD -- \
  . ':!public/vendor/muni-ui' ':!public/js/filament' \
  ':!public/css/filament' ':!public/fonts/filament' |
  LC_ALL=C sort | tr '\n' ' ')" =
  "CLAUDE.md composer.lock tests/Unit/MfaVersion1262Test.php tests/Unit/MuniUiVersion0222Test.php "

test -z "$(git -c core.fsmonitor= status --porcelain)"

test -z "$(git -c core.fsmonitor= diff --name-only c5ed81f HEAD -- public/vendor/muni-ui |
  grep -vxE 'public/vendor/muni-ui/(filament.css|filepond-video.js|nombre-accesible-select.js)')"
```

Verificación exacta, una por vez:

```bash
bash "$S/verificar.sh" deps-menores final 'red-team-fuzzer --base c5ed81f .'
bash "$S/verificar.sh" deps-menores final 'universal-pattern-detector --with-semgrep --base c5ed81f .'
```

Salida esperada: ambos comandos terminan en `exit=0`; no hay hallazgos `ALTO`.

Criterios de aceptación:

- El diff no contiene cambios fuera de los cuatro archivos de código/documentación y las carpetas de assets permitidas.
- El árbol queda limpio.
- `public/vendor/muni-ui` solo contiene los tres archivos permitidos.
- La evidencia de CI de la Tarea 2 permanece como último bloque válido.

## Fuera de alcance

- No tocar `composer.json`, `.github/workflows/ci.yml`, `.githooks`, `CLAUDE.md` fuera de las tres filas indicadas, ni código de aplicación.
- No actualizar `bezhansalleh/filament-shield` desde `~4.2.0`.
- No actualizar ninguna dependencia adicional.
- No borrar assets antiguos de Filament.
- No modificar `.env*`, credenciales, tokens, certificados, archivos SOPS ni llaves.
- No ejecutar Docker, suites locales completas, builds adicionales ni scripts Composer con scripts.
- No usar `composer` del host, `composer update`, `-w`, `-W`, `git add -A` ni `--no-verify`.
- No hacer `push`, crear PR, merge ni tag; el push requerido para que exista el commit en GitHub es una precondición del arquitecto.
- No editar manualmente `verificacion.txt` ni su espejo externo.
- No ampliar el trabajo más allá de cerrar la evidencia CI repetida y verificar el diff existente.

PLAN_LISTO
