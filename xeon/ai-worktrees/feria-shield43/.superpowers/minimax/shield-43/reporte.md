# Reporte shield-43

- `core.hooksPath` antes del install: `.githooks`; después: `.githooks` (sin cambio).
- `filament:upgrade` (post-autoload-dump) no tocó `public/`: `git status` no mostró cambios fuera de lo esperado.
- Pint no cambió el formato de ningún bloque «exactamente así».
- Commits: `git log --format='%h %s' -2`:
```
520e9cd fix(deps): filament-shield 4.3.1 sin cambiar claves de permisos (separador _ con case pascal y closure para custom)
2737d10 test(permisos): instantánea de las claves de Shield antes de subir a 4.3
```

## Nombres inyectados en la ruta custom (Tarea 2, paso 5)
`entity`, `affix`, `subject`, `case`, `separator` (HasEntityTransformers.php:126-130): todos dentro del conjunto esperado.

## Usos de `case` (paso 5)
Todos caen dentro de las funciones permitidas: HasEntityTransformers.php:100 (`transformCustomPermissions`), :129 (`resolveCustomPermissionKey`); FilamentShield.php:242, :253, :268 (`buildPermissionKey`). Ninguno fuera de ellas; ninguno arma claves de recursos/páginas/widgets sin pasar por el closure.

## Riesgo de producción: shield:generate || true
`docker/docker-entrypoint.prod.sh:92` corre `shield:generate … || true`. Si una config incompatible (como la de #166) hiciera fallar el comando, el arranque lo ignora y los permisos nuevos no se crean. `PermisosRolesSeeder.php:33` sí lo llamaría y detendría el despliegue. No se cambia en este PR; César decide si quita el `|| true`.

## Pendiente (CI)
`ShieldGenerateEscribeLasMismasClavesTest` necesita BD: solo se comprobó `php -l` y `--list-tests` en local. PHPStan nivel 8 y suites con BD corren en el CI. `composer audit --locked --no-dev`: sin avisos.

## Salidas de verificación (verificacion.txt, tal cual)
```
### VERIFICAR inicio tarea=1 rojo=0 cmd=bash -c "test -d /tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer && test -d /tmp/pest-privado-develop-verde/bin && PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:\$PATH command -v php composer && PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:\$PATH php -r \"exit(PHP_VERSION_ID>=80400?0:1);\""
/tmp/pest-privado-develop-verde/bin/php
/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer/composer
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=1 rojo=0 cmd=python3 .superpowers/minimax/shield-43/instantanea-ok.py
ok: instantánea igual a la medida con 4.2.0
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=1 rojo=0 cmd=PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest --colors=never tests/Feature/ClavesPermisosShieldTest.php

   PASS  Tests\Feature\ClavesPermisosShieldTest
  ✓ it calcula exactamente las claves de permisos de la instantánea      0.07s  
  ✓ it mantiene las mismas claves tras recrear Shield como hace Octane   0.05s  
  ✓ it deja los permisos custom tal cual están en la config              0.04s  

  Tests:    3 passed (4 assertions)
  Duration: 0.57s

### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=1 rojo=0 cmd=PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH php -l tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php
No syntax errors detected in tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=1 rojo=0 cmd=bash -c "PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest --colors=never --list-tests tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php 2>&1 | grep -qiE \"shield.generate.escribe\""
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=1 rojo=0 cmd=PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pint --test tests/Feature/ClavesPermisosShieldTest.php tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php
{"tool":"pint","result":"passed"}
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=2 rojo=0 cmd=PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH php artisan package:discover

   INFO  Discovering packages.  

  anourvalar/eloquent-serialize ......................................... DONE
  barryvdh/laravel-ide-helper ........................................... DONE
  bezhansalleh/filament-plugin-essentials ............................... DONE
  bezhansalleh/filament-shield .......................................... DONE
  blade-ui-kit/blade-heroicons .......................................... DONE
  blade-ui-kit/blade-icons .............................................. DONE
  filament/actions ...................................................... DONE
  filament/filament ..................................................... DONE
  filament/forms ........................................................ DONE
  filament/infolists .................................................... DONE
  filament/notifications ................................................ DONE
  filament/query-builder ................................................ DONE
  filament/schemas ...................................................... DONE
  filament/support ...................................................... DONE
  filament/tables ....................................................... DONE
  filament/widgets ...................................................... DONE
  inertiajs/inertia-laravel ............................................. DONE
  kirschbaum-development/eloquent-power-joins ........................... DONE
  laravel/boost ......................................................... DONE
  laravel/mcp ........................................................... DONE
  laravel/octane ........................................................ DONE
  laravel/pail .......................................................... DONE
  laravel/reverb ........................................................ DONE
  laravel/roster ........................................................ DONE
  laravel/sail .......................................................... DONE
  laravel/tinker ........................................................ DONE
  livewire/livewire ..................................................... DONE
  mattiasgeniar/filament-mcp ............................................ DONE
  muni-graneros/laravel-muni-shared ..................................... DONE
  muni-graneros/laravel-muni-ui ......................................... DONE
  nesbot/carbon ......................................................... DONE
  nunomaduro/collision .................................................. DONE
  nunomaduro/termwind ................................................... DONE
  ryangjchandler/blade-capture-directive ................................ DONE
  sentry/sentry-laravel ................................................. DONE
  spatie/laravel-activitylog ............................................ DONE
  spatie/laravel-backup ................................................. DONE
  spatie/laravel-csp .................................................... DONE
  spatie/laravel-permission ............................................. DONE
  spatie/laravel-signal-aware-command ................................... DONE

### VERIFICAR fin tarea=2 rojo=0 exit=0
### VERIFICAR inicio tarea=2 rojo=0 cmd=bash .superpowers/minimax/shield-43/lock-solo-shield.sh
cambian: bezhansalleh/filament-shield 4.2.0->4.3.1
### VERIFICAR fin tarea=2 rojo=0 exit=0
### VERIFICAR inicio tarea=2 rojo=0 cmd=grep -rn "cannot be used with the" vendor/bezhansalleh/filament-shield/src
vendor/bezhansalleh/filament-shield/src/FilamentShield.php:228:                    sprintf('The separator "%s" cannot be used with the "%s" case format because ', $separator, $case) .
### VERIFICAR fin tarea=2 rojo=0 exit=0
### VERIFICAR inicio tarea=2 rojo=1 cmd=PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest --colors=never tests/Feature/ClavesPermisosShieldTest.php

   FAIL  Tests\Feature\ClavesPermisosShieldTest
  ⨯ it calcula exactamente las claves de permisos de la instantánea      0.09s  
  ⨯ it mantiene las mismas claves tras recrear Shield como hace Octane   0.06s  
  ⨯ it deja los permisos custom tal cual están en la config              0.04s  
  ────────────────────────────────────────────────────────────────────────────  
   FAILED  Tests\Feature\ClavesPermisosShieldTest…   InvalidArgumentException   
  The separator "_" cannot be used with the "snake" case format because it conflicts with the case's own delimiter, making it impossible to distinguish the affix from the subject in permission keys.

  at vendor/bezhansalleh/filament-shield/src/FilamentShield.php:227
    223▕                 '-' => ['kebab'],
    224▕             ];
    225▕ 
    226▕             if (isset($conflicts[$separator]) && in_array($case, $conflicts[$separator], true)) {
  ➜ 227▕                 throw new InvalidArgumentException(
    228▕                     sprintf('The separator "%s" cannot be used with the "%s" case format because ', $separator, $case) .
    229▕                     "it conflicts with the case's own delimiter, making it impossible to distinguish " .
    230▕                     'the affix from the subject in permission keys.'
    231▕                 );

      [2m+17 vendor frames [22m
  18  tests/Feature/ClavesPermisosShieldTest.php:21
  19  tests/Feature/ClavesPermisosShieldTest.php:57

  ────────────────────────────────────────────────────────────────────────────  
   FAILED  Tests\Feature\ClavesPermisosShieldTest…   InvalidArgumentException   
  The separator "_" cannot be used with the "snake" case format because it conflicts with the case's own delimiter, making it impossible to distinguish the affix from the subject in permission keys.

  at vendor/bezhansalleh/filament-shield/src/FilamentShield.php:227
    223▕                 '-' => ['kebab'],
    224▕             ];
    225▕ 
    226▕             if (isset($conflicts[$separator]) && in_array($case, $conflicts[$separator], true)) {
  ➜ 227▕                 throw new InvalidArgumentException(
    228▕                     sprintf('The separator "%s" cannot be used with the "%s" case format because ', $separator, $case) .
    229▕                     "it conflicts with the case's own delimiter, making it impossible to distinguish " .
    230▕                     'the affix from the subject in permission keys.'
    231▕                 );

      [2m+17 vendor frames [22m
  18  tests/Feature/ClavesPermisosShieldTest.php:21
  19  tests/Feature/ClavesPermisosShieldTest.php:61

  ────────────────────────────────────────────────────────────────────────────  
   FAILED  Tests\Feature\ClavesPermisosShieldTest…   InvalidArgumentException   
  The separator "_" cannot be used with the "snake" case format because it conflicts with the case's own delimiter, making it impossible to distinguish the affix from the subject in permission keys.

  at vendor/bezhansalleh/filament-shield/src/FilamentShield.php:227
    223▕                 '-' => ['kebab'],
    224▕             ];
    225▕ 
    226▕             if (isset($conflicts[$separator]) && in_array($case, $conflicts[$separator], true)) {
  ➜ 227▕                 throw new InvalidArgumentException(
    228▕                     sprintf('The separator "%s" cannot be used with the "%s" case format because ', $separator, $case) .
    229▕                     "it conflicts with the case's own delimiter, making it impossible to distinguish " .
    230▕                     'the affix from the subject in permission keys.'
    231▕                 );

      [2m+17 vendor frames [22m
  18  tests/Feature/ClavesPermisosShieldTest.php:21
  19  tests/Feature/ClavesPermisosShieldTest.php:69


  Tests:    3 failed (0 assertions)
  Duration: 0.59s

### VERIFICAR fin tarea=2 rojo=1 exit=2
### VERIFICAR inicio tarea=2 rojo=0 cmd=bash -c "PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest --colors=never tests/Feature/ClavesPermisosShieldTest.php 2>&1 | grep -q \"cannot be used with the\""
### VERIFICAR fin tarea=2 rojo=0 exit=0
### VERIFICAR inicio tarea=2 rojo=0 cmd=grep -rnE "(->case\b|permissions\.case|.case.\s*=>|case:)" vendor/bezhansalleh/filament-shield/src
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php:100:                    $permissionConfig->case,
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php:129:                    'case' => $case,
vendor/bezhansalleh/filament-shield/src/FilamentShield.php:242:        $this->validateSeparatorCaseCompatibility($permissionConfig->separator, $permissionConfig->case);
vendor/bezhansalleh/filament-shield/src/FilamentShield.php:253:                    'case' => $permissionConfig->case,
vendor/bezhansalleh/filament-shield/src/FilamentShield.php:268:            case: $permissionConfig->case
### VERIFICAR fin tarea=2 rojo=0 exit=0
### VERIFICAR inicio tarea=2 rojo=0 cmd=grep -rn -A12 "function resolveCustomPermissionKey" vendor/bezhansalleh/filament-shield/src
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
### VERIFICAR fin tarea=2 rojo=0 exit=0
### VERIFICAR inicio tarea=2 rojo=0 cmd=bash -c "grep -rn format_custom_permission_keys vendor/bezhansalleh/filament-shield/src && grep -rnE \"affix.?\s*(=>|:)\s*null\" vendor/bezhansalleh/filament-shield/src && grep -rnE \"entity.?\s*(=>|:)\s*.custom\" vendor/bezhansalleh/filament-shield/src"
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php:75:     * When `format_custom_permission_keys` is enabled (default), permission keys are
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php:83:     * When `format_custom_permission_keys` is disabled, keys are used exactly as
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php:91:        $formatKeys = $permissionConfig->format_custom_permission_keys ?? true;
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php:127:                    'affix' => null,
vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php:126:                    'entity' => 'custom',
### VERIFICAR fin tarea=2 rojo=0 exit=0
### VERIFICAR inicio tarea=2 rojo=0 cmd=PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pint --test config/filament-shield.php app/Providers/AppServiceProvider.php
{"tool":"pint","result":"passed"}
### VERIFICAR fin tarea=2 rojo=0 exit=0
### VERIFICAR inicio tarea=2 rojo=0 cmd=PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest --colors=never tests/Feature/ClavesPermisosShieldTest.php

   PASS  Tests\Feature\ClavesPermisosShieldTest
  ✓ it calcula exactamente las claves de permisos de la instantánea      0.09s  
  ✓ it mantiene las mismas claves tras recrear Shield como hace Octane   0.06s  
  ✓ it deja los permisos custom tal cual están en la config              0.05s  

  Tests:    3 passed (4 assertions)
  Duration: 0.60s

### VERIFICAR fin tarea=2 rojo=0 exit=0
### VERIFICAR inicio tarea=2 rojo=0 cmd=PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH php -l tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php
No syntax errors detected in tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php
### VERIFICAR fin tarea=2 rojo=0 exit=0
### VERIFICAR inicio tarea=2 rojo=0 cmd=bash -c "PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest --colors=never --list-tests tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php 2>&1 | grep -qiE \"shield.generate.escribe\""
### VERIFICAR fin tarea=2 rojo=0 exit=0
### VERIFICAR inicio tarea=2 rojo=0 cmd=bash -c "PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH composer audit --locked --no-dev"
No security vulnerability advisories found.
### VERIFICAR fin tarea=2 rojo=0 exit=0
### VERIFICAR inicio tarea=final rojo=0 cmd=bash .superpowers/minimax/shield-43/lock-solo-shield.sh
cambian: bezhansalleh/filament-shield 4.2.0->4.3.1
### VERIFICAR fin tarea=final rojo=0 exit=0
### VERIFICAR inicio tarea=final rojo=0 cmd=PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest --colors=never tests/Feature/ClavesPermisosShieldTest.php

   PASS  Tests\Feature\ClavesPermisosShieldTest
  ✓ it calcula exactamente las claves de permisos de la instantánea      0.07s  
  ✓ it mantiene las mismas claves tras recrear Shield como hace Octane   0.06s  
  ✓ it deja los permisos custom tal cual están en la config              0.05s  

  Tests:    3 passed (4 assertions)
  Duration: 0.56s

### VERIFICAR fin tarea=final rojo=0 exit=0
### VERIFICAR inicio tarea=final rojo=0 cmd=red-team-fuzzer --base 60014e9dbcd75fcea1bd0ba79c674b12fe946151 .
red-team-fuzzer — escáner estático de patrones de seguridad (no hace fuzzing)
Objetivo: /home/cesar/ai-worktrees/feria-shield43
Alcance:  diff contra 60014e9dbcd7 · 8 archivos analizados
Hallazgos: 0 ALTO, 0 MEDIO

Resultado: sin hallazgos en las reglas estáticas (esto no prueba ausencia de vulnerabilidades).
### VERIFICAR fin tarea=final rojo=0 exit=0
### VERIFICAR inicio tarea=final rojo=0 cmd=universal-pattern-detector --with-semgrep --base 60014e9dbcd75fcea1bd0ba79c674b12fe946151 .
universal-pattern-detector — olores de código (heurísticas) + semgrep local opcional
Objetivo: /home/cesar/ai-worktrees/feria-shield43
Alcance:  diff contra 60014e9dbcd7 · 2 archivos analizados · semgrep: /home/cesar/.config/universal-pattern-detector/semgrep-rules.yml
Hallazgos: 0 ALTO, 0 MEDIO, 2 BAJO

[1] [BAJO] app/Providers/AppServiceProvider.php:99
    olor:     Abuso de Switch/Match o Condicionales Múltiples (Switch Statements)
    detalle:  Switch/match 'register' evalúa 4 ramas (umbral de conveniencia: 3).
    patrón:   Strategy Pattern / State Pattern (https://refactoring.guru/design-patterns/strategy)
    ajuste:   SÍ conviene → Strategy
    umbral:   3+ ramas de switch/match (medido: 4)
    motivo:   El condicional evalúa 4 ramas: con 3 o más conviene Strategy/State (polimorfismo) en vez de un switch que crece con cada caso nuevo.
    ref:      https://refactoring.guru/es/design-patterns/strategy

[2] [BAJO] app/Providers/AppServiceProvider.php:117
    olor:     Método Extenso (Long Method / Bloater)
    detalle:  Método 'boot' contiene 186 líneas (umbral: 50).
    patrón:   Extract Method / Command Pattern (https://refactoring.guru/smells/long-method)
    ajuste:   SÍ conviene → Command
    umbral:   más de 50 líneas (medido: 186)
    motivo:   El método tiene 186 líneas: conviene extraer y encapsular la operación (Extract Method / Command).
    ref:      https://refactoring.guru/es/design-patterns/command

### VERIFICAR fin tarea=final rojo=0 exit=0
```

## git diff --stat 60014e9dbcd75fcea1bd0ba79c674b12fe946151...HEAD
```
 CHANGELOG.md                                       |   6 +
 app/Providers/AppServiceProvider.php               |  10 +-
 composer.json                                      |   2 +-
 composer.lock                                      |  17 +--
 config/filament-shield.php                         |  13 +-
 tests/Feature/ClavesPermisosShieldTest.php         |  76 +++++++++++
 .../ShieldGenerateEscribeLasMismasClavesTest.php   |  48 +++++++
 tests/Fixtures/claves-permisos-shield.json         | 146 +++++++++++++++++++++
 8 files changed, 301 insertions(+), 17 deletions(-)
```
