# Insumo: tipos TS al día en el PR (lane `tipos-ts-en-pr`)

Fecha 2026-12-01. Solo lectura. Evidencia sobre `origin/develop` de hefesto-scaffold (HEAD a62d497a) con
`git show/ls-tree`. Lo que NO se ejecutó está marcado como NO VERIFICADO: no corrí PHP, composer ni tests.

## Resumen

El núcleo NO tiene `spatie/laravel-data` ni `spatie/laravel-typescript-transformer`, y el repo lo decidió a
propósito. Los dos paquetes son públicos (MIT) y compatibles, así que añadirlos es técnicamente posible, pero
`require-dev` en la raíz contradice una decisión documentada y arrastra los paquetes a todo proyecto generado.
Recomiendo un mini-proyecto aislado con su propio `vendor` (mismo patrón que `packages/hefesto-php`) y un test Pest
en `tests/Generador/` que lanza el transformer en un subproceso. Ese test corre en el PR sin
`COMPOSER_GH_TOKEN`.

## 1. ¿Está en el núcleo? ¿Se puede añadir? ¿Licencia?

- `composer.json` de develop: `require` y `require-dev` no incluyen ninguno de los dos paquetes. En
  `composer.lock` solo hay `spatie/{db-dumper,invade,laravel-activitylog,laravel-backup,laravel-csp,laravel-package-tools,laravel-permission,laravel-signal-aware-command,shiki-php,temporary-directory}`:
  ni `laravel-data`, ni `typescript-transformer`, ni `php-structure-discoverer`.
- Es una exclusión deliberada. `phpstan.neon` (bloque `ignoreErrors`) dice que la alternativa
  «era instalarlos como dependencia de desarrollo del scaffold sólo para que PHPStan los viera, y eso es peor: mete
  en el `composer.lock` del repositorio base dos paquetes que ningún proyecto `--frontend=livewire` va a usar
  jamás». Por eso `excludePaths` saca del análisis `presets/inertia-react/archivos/app/Data` y
  `.../Providers/TypeScriptTransformerServiceProvider.php`.
- El `composer.json` raíz viaja a cada proyecto generado (comentario de `ci.yml` y
  `tests/Generador/PaqueteDelNucleoNoViajaTest.php`). Un `require-dev` en la raíz llegaría a todo sistema Livewire.
  Además el aplicador
  (`tools/aplicar-frontend-inertia-react.php:118-133,288-292`) escribe esos mismos paquetes en `require`, así que
  quedarían en las dos secciones. `Preset.php` (`PAQUETES_COMPOSER`, `composerSinSincronizar`) también los vigila.
- Packagist (consultado hoy con `repo.packagist.org/p2`):
  - `spatie/laravel-typescript-transformer` 3.3.0, MIT, php ^8.2, `illuminate/contracts ^11|^12|^13`, requiere
    `spatie/typescript-transformer ^3.0`.
  - `spatie/laravel-data` 4.23.1, MIT, php ^8.1, `illuminate/contracts ^10..^13`, requiere
    `spatie/laravel-package-tools` y `spatie/php-structure-discoverer ^2.0`.
  - `spatie/typescript-transformer` 3.3.1, MIT, php ^8.2.
  - Son las versiones que fija el preset (`^4.23`, `^3.3`; `docs/FRONTEND-INERTIA-REACT.md:302`). La licencia es
    compatible con el repo (`proprietary`). Los tres son públicos, sin token.
- `composer audit --no-dev` (ci.yml) no se ve afectado si van en dev. Un `require-dev` sí entra en el lock y en
  `trivy fs`.

## 2. Cómo se genera `generated.d.ts` hoy

- Comando: `php artisan typescript:transform` (script `types:generate`; `types:check` = transform + `tsc --noEmit`;
  aplicador líneas 181-184). Clase del comando: `TransformTypeScriptCommand` (`Runner::run` en modo Direct).
- NO hay `config/typescript-transformer.php`. La v3 se configura por provider:
  `presets/inertia-react/archivos/app/Providers/TypeScriptTransformerServiceProvider.php`:
  ```php
  $config->extension(new LaravelDataTypeScriptTransformerExtension)
      ->transformDirectories(app_path('Data'))
      ->outputDirectory(resource_path('js/consola/types'))
      ->writer(new GlobalNamespaceWriter('generated.d.ts'));
  ```
  Sin formatter (`PrettierFormatter` exigiría prettier). Salida byte a byte, sin normalizar.
- Transformers y collectors: la extensión de laravel-data antepone `DataClassTransformer` y registra
  `LaravelDataTransformedProvider` (paginadores). Por eso `generated.d.ts` trae, además de `App.Data.Consola.*`, los
  namespaces `Illuminate` y `Spatie.LaravelData`. El descubrimiento lo hace `DiscoverTypesAction` con
  `Spatie\StructureDiscoverer\Discover`.
- El proveedor se registra en `bootstrap/providers.php` del proyecto (docs `FRONTEND-INERTIA-REACT.md:107`).

## 3. ¿Puede correr standalone sobre las Data classes?

Dependencias de las 3 clases (`presets/inertia-react/archivos/app/Data/Consola/`):

| Clase | `use` |
|---|---|
| `EventoData` | `App\Models\User`, `Carbon\CarbonInterface`, `Spatie\Activitylog\Models\Activity`, `Spatie\LaravelData\Data` |
| `IndicadorData` | `Spatie\LaravelData\Data` |
| `UsuarioDeConsolaData` | `App\Models\User`, `Spatie\LaravelData\Data` |

- Los `use` de modelos y `Activity` solo aparecen en firmas y cuerpos de métodos estáticos (`fromActivity`,
  `fromUser`). Las propiedades (lo que transforma `DataClassTransformer`) son escalares, `int|string` y
  `list<string>`. No hay enums, ni paquetes privados (`hefesto/*`).
- `App\Models\User` existe en el núcleo (`app/Models/User.php`) y `spatie/laravel-activitylog` está en `require`,
  así que ni en el peor caso falta nada. En un mini-proyecto aislado, `User` y `Activity` no se cargan al
  reflejar propiedades: un tipo no resuelto en una firma no dispara el autoload. NO VERIFICADO: confirmar con una
  corrida.
- Es posible ejecutarlo programáticamente (leído en un `vendor` ajeno con las mismas versiones, 3.3.1):
  `TypeScriptTransformer::create(TypeScriptTransformerConfig|Factory $config, ?Logger $logger = null)->execute()`
  escribe los archivos en `outputDirectory`. `TypeScriptTransformerConfigFactory` acepta `extension()`,
  `transformDirectories()`, `outputDirectory()` y `writer()`, los mismos métodos del provider.
- Requiere un contenedor Laravel: `DataClassPropertyProcessor` llama a
  `config('data.name_mapping_strategy.output')`. Hace falta un `Application` (Testbench) o la config cargada.
- Trampa: `DiscoverTypesAction` hace `try { new ReflectionClass } catch (\Throwable) { return null }`. Una Data class
  no autocargable se descarta EN SILENCIO y el resultado queda vacío o incompleto. El test debe afirmar que salen
  los tres tipos esperados (no solo comparar).
- Trampa de nombres: las Data classes del preset usan `App\Data\Consola\*`. Dos copias de la misma clase (original y
  la mutada del RED) no pueden convivir en un proceso PHP, así que cada generación va en su propio subproceso.

## 4. `TiposGeneradosAlDiaTest` actual

`presets/inertia-react/archivos/tests/Feature/Consola/TiposGeneradosAlDiaTest.php`:
- Test 1: guarda el contenido versionado, corre `Artisan::call('typescript:transform')` (regenera EN SU SITIO, la
  ruta la fija el provider), lee el resultado, restaura en `finally` y compara con `toBe` (igualdad exacta).
  Sin normalización de espacios ni de orden. El mensaje avisa que las uniones pueden diferir si el archivo lo dejó el
  watcher de `npm run dev`.
- Test 2: comprueba por `toContain` que existen `declare namespace App {`, `namespace Data {`,
  `namespace Consola {`, `export type {UsuarioDeConsolaData,IndicadorData,EventoData} = {` y `permisos: string[]`.
- El test no viaja al núcleo: es del preset y solo corre en el proyecto generado (CI de un `FRONTEND=inertia-react`).

## 5. Diseño propuesto del test

### Dónde corre el transformer (decisión)

- Opción A: `require-dev` en la raíz. Simple (test en proceso), pero contradice la decisión documentada de `phpstan.neon`,
  mete los paquetes en el lock de todos los proyectos Livewire y duplica con el `require` del aplicador. NO recomendada
  salvo que César revierta esa decisión (y entonces habría que quitar los `excludePaths` y el `ignoreErrors` de
  `phpstan.neon`).
- Opción B (recomendada): mini-proyecto aislado, mismo patrón que `packages/hefesto-php` (suite fuera de
  `phpunit.xml`, `vendor` propio, paso de CI con guarda `hashFiles(...) != ''` para que no corra en proyectos
  generados). Sugerido: `tests/Generador/tipos-ts/` (el `tests/Generador/` ya se excluye del proyecto generado, ver
  `LosTestsDelGeneradorNoViajanTest`; ojo con `tests/Generador/fixtures`, comprobar que `Exclusiones` cubra la subcarpeta nueva).
  - `composer.json` propio: `laravel/framework ^13`, `spatie/laravel-data ^4.23`,
    `spatie/laravel-typescript-transformer ^3.3`, `orchestra/testbench ^11.3` (mismo que hefesto-php). Sin
    `repositories` privados. Su `composer.lock` fija las versiones.
  - `generar.php <dirData> <dirSalida>`: arranca Testbench (o una `Application` mínima con `data` config), registra
    `$loader->addPsr4('App\\Data\\', $dirData)`, arma `TypeScriptTransformerConfigFactory` con los 4 métodos del provider
    y `TypeScriptTransformer::create($factory)->execute()`. Los 4 métodos son idénticos a los del provider,
    cambiando solo `app_path('Data')` y `resource_path(...)` por los argumentos.
    Mejor aún: incluir el propio provider del preset vía `require` y leer su `configure()` para no duplicar la
    configuración (si deriva, el test deriva con él). NO VERIFICADO.
  - Alternativa a Testbench: un `Illuminate\Container` con `config()` cargada. Más frágil.

### El test (Pest, grupo del Generador)

Archivo: `tests/Generador/TiposTsDelPresetAlDiaTest.php`. Ejecuta el subproceso con `Symfony Process` (`Process`
ya es la elección del repo en tests de herramientas, ver `LosTestsQueEjecutanHerramientasTest`) y falla (no se salta)
si falta el `vendor` del mini-proyecto, como hace `VersionesDelFrontendInertiaTest`.

1. `it('generated.d.ts coincide con lo que producen las Data classes del preset')`:
   - `$preset = base_path('presets/inertia-react/archivos')`.
   - Genera en un dir temporal desde `$preset/app/Data`. Compara `file_get_contents($salida.'/generated.d.ts')` con
     `$preset/resources/js/consola/types/generated.d.ts`: `toBe` exacto. Como no se escribe sobre el archivo versionado, no
     hace falta restaurar.
   - Normalización: ninguna salvo `\r\n` → `\n`. El preset ya compara byte a byte.
   - Afirma además que la salida contiene los tres `export type` esperados. Cubre el descarte silencioso de §3.
2. RED permanente (mutación): copia `app/Data` a `sys_get_temp_dir()/…`, inserta
   `public string $extra,` en el constructor de `EventoData` (`str_replace('public string $fecha,', "public string \$fecha,\n        public string \$extra,", ...)`),
   genera en un subproceso nuevo y espera que el resultado NO sea igual al versionado y contenga `extra: string`.
   Demuestra que el comparador detecta el drift.
3. RED manual para el informe: antes de commitear, cambiar una propiedad de `EventoData.php` en el preset (sin
   regenerar `generated.d.ts`) y ver fallar el test 1; revertir. Registrar la salida en `verificacion.txt`.
4. Nota: al regenerar `generated.d.ts` del preset, el candado Rojo/Verde cuesta una corrida del generador
   (`composer install` del mini-proyecto, una vez).

### Comando de verificación

```
php -d memory_limit=1G ./vendor/bin/pest tests/Generador/TiposTsDelPresetAlDiaTest.php
```
(previo `composer install --no-interaction --prefer-dist --working-dir=tests/Generador/tipos-ts`).
Compuerta: `bash $S/verificar.sh <slug> <N> '<comando exacto>'`; el RED con `--rojo`.

### ¿Lo corre CI en PR?

- `ci.yml` dispara en `pull_request` a `main` y `develop`; el paso «Pest» ejecuta `./vendor/bin/pest` sin filtro, y
  `phpunit.xml` incluye el testsuite `Generador` (`tests/Generador`). Por tanto un test ahí YA corre en cada PR.
- Para la Opción B falta el paso de instalar el mini-proyecto ANTES de «Pest», con el patrón de «Dependencias del paquete
  hefesto/php»: `if: hashFiles('tests/Generador/tipos-ts/composer.json') != ''`, `working-directory`,
  `composer install --no-interaction --no-progress --prefer-dist`. En PR no recibe token: los 3 paquetes y Testbench
  son públicos. Hay que cuidar que el `vendor` de una carpeta bajo `tests/` no lo recoja Pest ni Pint ni PHPStan
  (`phpstan.neon` ya lista `paths`, no incluye `tests`; revisar `pint.json` y `Exclusiones`).
- Hoy NO corre en PR el equivalente: `generador.yml:172-176` pone `FRONTEND=astro-react` en `pull_request`, así que
  `TiposGeneradosAlDiaTest` solo se ejerce en `push` a `main` (con `COMPOSER_GH_TOKEN`). `ci.yml` no corre en push a
  `develop`. El desfase se detecta, como muy pronto, al fusionar a `main`.

## 6. Plan B: job nocturno en el Xeon con `FRONTEND=inertia-react`

- Si el transformer aislado resulta inviable (p. ej. Testbench no arranca el provider), la alternativa es un trigger
  nuevo en `.github/workflows/generador.yml` (hoy: `workflow_dispatch`, `push: main`, `pull_request`):
  añadir `schedule: - cron: '0 6 * * *'`. Con eventos `schedule` el `if` actual (`github.event_name == 'pull_request'`)
  ya elige Inertia y sí inyecta `COMPOSER_GH_TOKEN` (`github.event_name != 'pull_request' && secrets...`).
- Sobre `develop`, no `main`: un `schedule` corre sobre la rama por defecto (confirmar cuál es en GitHub). Si la rama por defecto
  es `main`, el nocturno no vería develop. Alternativa: `workflow_dispatch` con `ref: develop` disparado por un timer
  systemd del Xeon (`gh workflow run generador.yml --ref develop`), alineado con el CD por timer del Xeon.
- Runner: `vars.RUNNER_CI == 'xeon'` ya enruta a `["self-hosted","xeon-ci"]` (en el job `generado`, mismo `runs-on`).
  Nota de memoria: el despachador del Xeon ignora repos públicos; este es privado (comprobar).
- Costo: genera un proyecto completo (composer update contra vcs privados, PHPStan, Pest). Es lento; por eso el plan A/B
  ES preferible para el PR, y el nocturno quedaría como red de seguridad.

## Riesgos y huecos

- NO VERIFICADO: que el transformer corra bajo Testbench aislado con las 3 Data classes (probar primero con una corrida
  manual de `generar.php`; es el primer paso del plan).
- Riesgo de duplicar configuración (provider del preset vs `generar.php`): derivar de `configure()` del propio
  provider reduce el desvío.
- Seguridad: el subproceso ejecuta PHP del repo (código de la rama); sin secretos en el entorno, directorio temporal
  propio, sin red. No hay SSRF ni credenciales.
- Un `vendor/` nuevo bajo `tests/` aumenta el árbol: confirmar que `Exclusiones::delArbolBase()` lo deja fuera del
  proyecto generado y que `.dockerignore` lo excluye (como `packages`).
