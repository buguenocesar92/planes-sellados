# Reporte lic-shield-43

## Tarea 1

`git config --get core.hooksPath` antes del install: .githooks


## Notas
- `core.hooksPath` antes y después de `composer install`: `.githooks` (sin cambios).
- `public/` no cambió; no apareció `sistema_test`.
- Pint no modificó ningún bloque «exactamente así».
- Un `verificar.sh` lanzado justo tras otro respondió «otra verificación en curso» (composer audit, tarea 2); se relanzó en secuencia y salió 0.
- `composer audit --locked --no-dev`: No security vulnerability advisories found.

## Evidencia del vendor 4.3.1 (Tarea 2, paso 5)
Usos de `case`:
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php:100:                    $permissionConfig->case,
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php:129:                    'case' => $case,
vendor/bezhansalleh/filament-shield/src/FilamentShield.php:242:        $this->validateSeparatorCaseCompatibility($permissionConfig->separator, $permissionConfig->case);
vendor/bezhansalleh/filament-shield/src/FilamentShield.php:253:                    'case' => $permissionConfig->case,
vendor/bezhansalleh/filament-shield/src/FilamentShield.php:268:            case: $permissionConfig->case

Nombres inyectados por resolveCustomPermissionKey: entity, affix, subject, case, separator (todos en el conjunto esperado).
`case` aparece solo en HasEntityTransformers.php:100,129 (ruta custom) y FilamentShield.php:242,253,268 (buildPermissionKey); ninguno arma claves de recursos/páginas/widgets fuera del closure.

```
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php:119:    protected function resolveCustomPermissionKey(string $permission, string $case, string $separator, bool $formatKeys): string
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php-120-    {
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php-121-        // Route through the custom builder closure if registered
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php-122-        if ($this->buildPermissionKeyUsing instanceof Closure) {
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php-123-            $result = $this->evaluate(
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php-124-                value: $this->buildPermissionKeyUsing,
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php-125-                namedInjections: [
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php-126-                    'entity' => 'custom',
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php-127-                    'affix' => null,
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php-128-                    'subject' => $permission,
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php-129-                    'case' => $case,
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php-130-                    'separator' => $separator,
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php-131-                ]

vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php:75:     * When `format_custom_permission_keys` is enabled (default), permission keys are
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php:83:     * When `format_custom_permission_keys` is disabled, keys are used exactly as
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php:91:        $formatKeys = $permissionConfig->format_custom_permission_keys ?? true;
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php:127:                    'affix' => null,
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php:126:                    'entity' => 'custom',
```

## Rojo de la Tarea 2
Pest salió 2 (`Tests: 4 failed (0 assertions)`) y el grep de «cannot be used with the» salió 0 (FilamentShield.php:228).

## Resultados finales
- lock-solo-shield: cambian: bezhansalleh/filament-shield 4.2.0->4.3.1
- ClavesPermisosShieldTest: Tests: 4 warnings (5 assertions) / pest-sin-env: ok
- instantanea-ok.py: ok: instantánea igual a la medida con 4.2.0
- diff medida-420.json vs fixture: vacío
- commits desde la base: 2; commits que tocan el fixture: 1
- closure-sin-affix: excepción esperada: Shield pidió una clave sin affix para la entidad resource (User). / ok: closure sin affix
- red-team-fuzzer: 0 ALTO, 0 MEDIO
- universal-pattern-detector: solo Extract Method por el largo de boot() (200 líneas, preexistente)
- PHPStan AppServiceProvider: [OK] No errors

## git diff --stat 5700752d3d11630a7182c46d22a3b6b25140a02a...HEAD
 CHANGELOG.md                                       |   1 +
 app/Providers/AppServiceProvider.php               |  12 +-
 composer.json                                      |   2 +-
 composer.lock                                      |  17 +--
 config/filament-shield.php                         |  13 +-
 tests/Feature/ClavesPermisosShieldTest.php         |  81 ++++++++++++
 .../ShieldGenerateEscribeLasMismasClavesTest.php   |  48 +++++++
 tests/Fixtures/claves-permisos-shield.json         | 147 +++++++++++++++++++++
 8 files changed, 304 insertions(+), 17 deletions(-)

## Riesgo de producción: shield:generate || true
`docker/docker-entrypoint.prod.sh:78` corre `shield:generate … || true` (y `docker-entrypoint.sh:91`, el de desarrollo). Si una config incompatible (como la que rompe 4.3 con `snake`) hiciera fallar el comando, el arranque lo ignora. `PermisosRolesSeeder` (`:84` del entrypoint, sin `|| true`, con `set -e`) lo vuelve a llamar por `Artisan::call` (`PermisosRolesSeeder.php:32-37`) sin mirar el código de salida: una excepción detendría el arranque, pero un fallo que solo devuelva código distinto de 0 no. `ProvisionEnvironment.php:34-46` tampoco lo mira. No se cambia en este PR; decide César.

## Pendiente (arquitecto)
`ShieldGenerateEscribeLasMismasClavesTest` y el resto de tests con BD solo corren en el CI; no se ejecutaron en local. Sin push ni PR.
