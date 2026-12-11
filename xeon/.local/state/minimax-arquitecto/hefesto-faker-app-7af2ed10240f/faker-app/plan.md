# Plan faker-app: el paquete `hefesto/php` registra su provider Faker chileno

Rama `feature/faker-app` (desde `feature/cierres-aceleracion`). Todos los comandos se corren desde la raíz del
worktree (no desde `packages/hefesto-php`). Constructor: no tienes más contexto que este archivo; el código de abajo
ya fue ejecutado tal cual (rojo, verde, PHPStan nivel 8 y Pint) y se copia sin rediseñar.

Decisión del arquitecto: el registro vive **en el paquete** (`Hefesto\Core\NucleoServiceProvider`, autodescubierto),
no en `app/` del scaffold. **No se toca `app/`, `AppServiceProvider`, `composer.json` ni `database/factories/`.**

## Diagnóstico

- `packages/hefesto-php/src/Testing/Faker/ChileProvider.php:19` define `Hefesto\Testing\Faker\ChileProvider`
  (`rut`, `rutFormateado`, `ean13Chile`, `celularChile`, `comunaCut`, `montoClp`), pero nadie lo suma a Faker: en un
  sistema con el paquete instalado `fake()->rut()` lanza `InvalidArgumentException: Unknown format "rut"`.
- `packages/hefesto-php/src/Core/NucleoServiceProvider.php:14-20` (`register()`) solo registra `KeyRing` y
  `BlindIndex`. Es el provider autodescubierto (`packages/hefesto-php/composer.json`, `extra.laravel.providers`).
- Cómo resuelve Laravel 13 a Faker (leído en `vendor/laravel/framework/src/Illuminate`):
  - `Foundation/helpers.php:515-530`: `fake()` registra y resuelve el singleton `Faker\Generator:<locale>`
    (no `Faker\Generator`).
  - `Database/DatabaseServiceProvider.php:97-113`: las factories (`Factory.php:1075`) resuelven `Faker\Generator`,
    guardado en la propiedad **estática** `$fakers`, que sobrevive a la aplicación (un test tras otro).
  - `Container/Container.php:1629-1640`: `afterResolving($tipo)` dispara si `$objeto instanceof $tipo`: un único
    `afterResolving(\Faker\Generator::class, …)` cubre los dos caminos. Por la propiedad estática el registro debe
    ser idempotente (`Generator::getProviders()`; `addProvider` no deduplica,
    `vendor/fakerphp/faker/src/Faker/Generator.php:600`).
- `fakerphp/faker` es `require-dev`/`suggest` del paquete (`packages/hefesto-php/composer.json`) y `require-dev` de
  la raíz (`composer.json:33`): en producción sin dependencias de desarrollo `Faker\Generator` no existe. `use
  Faker\Generator;` y `Generator::class` no cargan la clase, así que el archivo sigue siendo válido sin Faker.
- `Application::environment()` lee el binding `env`. El ayudante `aplicacionConNucleo()` de
  `packages/hefesto-php/tests/NucleoServiceProviderTest.php:16-24` arma una `Application` desnuda **sin** `env`: al
  llamar `environment()` desde `register()` sus tests fallarían (no verificado uno a uno; el binding no existe). Hay que fijarle `env` (una línea).
- Locale: **`es_CL` no existe en fakerphp/faker** (solo `es_AR`, `es_ES`, `es_PE`, `es_VE`). No se toca el locale.
- El scaffold no requiere `hefesto/php` y `packages/` no viaja al proyecto generado
  (`generador/Operaciones/Exclusiones.php:114`, `tests/Generador/PaqueteDelNucleoNoViajaTest.php:24-38`). Por eso las
  factories del scaffold (`database/factories/PersonaFactory.php:28` y `:38`) **no se migran**: allí el provider no
  existe. El beneficio llega a todo sistema que requiera el paquete, sin escribir nada.
- La suite del paquete no usa base de datos ni el arranque de la aplicación del scaffold.

## Patrones de diseño (Refactoring Guru)

**No.** Es un único punto de registro (un método estático con dos guardas) sobre el gancho `afterResolving` del
contenedor; no hay tres casos ni variantes. `universal-pattern-detector` marca el `new ChileProvider` como BAJO y él
mismo concluye «NO conviene → Factory Method».

## Tarea 1 — Registro en `NucleoServiceProvider`

Archivos: crear `packages/hefesto-php/tests/Testing/Faker/RegistroEnElContenedorTest.php`; modificar
`packages/hefesto-php/src/Core/NucleoServiceProvider.php` y `packages/hefesto-php/tests/NucleoServiceProviderTest.php`.

Contrato: `NucleoServiceProvider::registerChileFaker(Application $app, string $generatorClass = \Faker\Generator::class): bool`
(`Application` es `Illuminate\Contracts\Foundation\Application`, ya importada). Devuelve `false` sin registrar nada
si el entorno es `production` o si la clase `$generatorClass` no existe; si no, engancha
`afterResolving($generatorClass)` (idempotente por generador) y devuelve `true`. `register()` la llama con el valor
por omisión. El segundo parámetro existe solo para simular la ausencia de Faker.

1. Escribe primero el test, completo, en `packages/hefesto-php/tests/Testing/Faker/RegistroEnElContenedorTest.php`:

```php
<?php

declare(strict_types=1);

use Faker\Factory;
use Faker\Generator;
use Hefesto\Chile\Rut;
use Hefesto\Core\NucleoServiceProvider;
use Hefesto\Testing\Faker\ChileProvider;
use Illuminate\Config\Repository;
use Illuminate\Foundation\Application;

function aplicacionConFaker(string $entorno = 'testing'): Application
{
    $app = new Application(sys_get_temp_dir().'/hefesto-faker-'.bin2hex(random_bytes(6)));
    $app->instance('config', new Repository(['app' => ['faker_locale' => 'es_ES']]));
    $app->instance('env', $entorno);
    $app->register(NucleoServiceProvider::class);
    $app->boot();

    return $app;
}

function proveedoresChilenos(Generator $faker): int
{
    return count(array_filter($faker->getProviders(), static fn (object $p): bool => $p instanceof ChileProvider));
}

/** @return list<mixed> */
function muestraChilena(Generator $faker): array
{
    return [
        $faker->rut(),
        $faker->rutFormateado(),
        $faker->ean13Chile(),
        $faker->celularChile(),
        $faker->comunaCut(),
        $faker->montoClp(1_000, 50_000),
    ];
}

it('fake()->rut() devuelve un RUT canónico con dígito verificador válido', function () {
    aplicacionConFaker();

    for ($i = 0; $i < 200; $i++) {
        $rut = fake()->rut();
        [$cuerpo, $dv] = explode('-', $rut);

        expect($rut)->toMatch('/\A[0-9]{7,8}-[0-9K]\z/')
            ->and(Rut::computeDv($cuerpo))->toBe($dv)
            ->and(Rut::validateStrict($rut))->toBeTrue();
    }
});

it('fake() expone los seis métodos del provider con su formato', function () {
    aplicacionConFaker();

    $formateado = fake()->rutFormateado();
    $ean = fake()->ean13Chile();
    $comuna = fake()->comunaCut();
    $monto = fake()->montoClp(1_000, 50_000);

    expect($formateado)->toMatch('/\A[0-9]{1,2}\.[0-9]{3}\.[0-9]{3}-[0-9K]\z/')
        ->and(Rut::validate($formateado))->toBeTrue()
        ->and($ean)->toMatch('/\A780[0-9]{10}\z/')
        ->and(ChileProvider::gs1CheckDigit(substr($ean, 0, 12)))->toBe((int) $ean[12])
        ->and(fake()->celularChile())->toMatch('/\A\+569[0-9]{8}\z/')
        ->and(array_keys($comuna))->toBe(['cut', 'nombre', 'region'])
        ->and($monto)->toBeInt()->toBeGreaterThanOrEqual(1_000)->toBeLessThanOrEqual(50_000);
});

it('fake()->seed() fija la secuencia completa', function () {
    aplicacionConFaker();

    fake()->seed(20261127);
    $primera = muestraChilena(fake());

    fake()->seed(20261127);
    $segunda = muestraChilena(fake());

    fake()->seed(7);
    $otra = muestraChilena(fake());

    expect($segunda)->toBe($primera)
        ->and($otra)->not->toBe($primera);
});

it('el generador de las factories recibe el provider una sola vez aunque se resuelva muchas veces', function () {
    // Como Illuminate\Database\DatabaseServiceProvider: una única instancia
    // compartida entre aplicaciones, devuelta en cada resolución.
    $compartido = Factory::create('es_ES');

    foreach ([1, 2] as $aplicacion) {
        $app = aplicacionConFaker();
        $app->bind(Generator::class, static fn (): Generator => $compartido);

        foreach ([1, 2, 3] as $vuelta) {
            $app->make(Generator::class);
        }
    }

    expect(proveedoresChilenos($compartido))->toBe(1)
        ->and(Rut::validateStrict($compartido->rut()))->toBeTrue();
});

it('en producción no se registra', function () {
    $app = aplicacionConFaker('production');

    expect(NucleoServiceProvider::registerChileFaker($app))->toBeFalse()
        ->and(proveedoresChilenos(fake()))->toBe(0)
        ->and(fn () => fake()->rut())->toThrow(InvalidArgumentException::class, 'Unknown format "rut"');
});

it('sin fakerphp/faker el sistema arranca y no se registra nada', function () {
    $app = aplicacionConFaker('production');
    $app->instance('env', 'testing');

    expect(NucleoServiceProvider::registerChileFaker($app, 'Faker\\GeneradorQueNoExiste'))->toBeFalse()
        ->and($app->isBooted())->toBeTrue()
        ->and(proveedoresChilenos(fake()))->toBe(0);
});

it('fuera de producción y con Faker el registro se declara hecho', function () {
    expect(NucleoServiceProvider::registerChileFaker(aplicacionConFaker()))->toBeTrue()
        ->and(proveedoresChilenos(fake()))->toBe(1);
});
```

2. Rojo (antes de tocar `src/`; 7 fallos, código de salida 2):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh faker-app 1 --rojo 'php -d memory_limit=1G ./vendor/bin/pest --test-directory=packages/hefesto-php/tests packages/hefesto-php/tests/Testing/Faker/RegistroEnElContenedorTest.php'
```

3. Aplica exactamente este cambio a `packages/hefesto-php/src/Core/NucleoServiceProvider.php`:

```diff
diff --git a/packages/hefesto-php/src/Core/NucleoServiceProvider.php b/packages/hefesto-php/src/Core/NucleoServiceProvider.php
index 80e7ca1..9a3e540 100644
--- a/packages/hefesto-php/src/Core/NucleoServiceProvider.php
+++ b/packages/hefesto-php/src/Core/NucleoServiceProvider.php
@@ -4,8 +4,10 @@ declare(strict_types=1);
 
 namespace Hefesto\Core;
 
+use Faker\Generator;
 use Hefesto\Crypto\BlindIndex;
 use Hefesto\Crypto\KeyRing;
+use Hefesto\Testing\Faker\ChileProvider;
 use Illuminate\Contracts\Foundation\Application;
 use Illuminate\Support\ServiceProvider;
 
@@ -17,6 +19,42 @@ final class NucleoServiceProvider extends ServiceProvider
 
         $this->app->singleton(KeyRing::class, static fn (): KeyRing => KeyRing::fromConfig(config('nucleo.blind_index')));
         $this->app->singleton(BlindIndex::class, static fn (Application $app): BlindIndex => new BlindIndex($app->make(KeyRing::class)));
+
+        self::registerChileFaker($this->app);
+    }
+
+    /**
+     * Suma ChileProvider a todo Faker\Generator que resuelva el contenedor:
+     * fake() («Faker\Generator:<locale>») y el de las factories
+     * («Faker\Generator»). Nunca en producción ni sin fakerphp/faker, que es
+     * una dependencia de desarrollo del sistema.
+     *
+     * $generatorClass existe para poder probar la ausencia de Faker.
+     */
+    public static function registerChileFaker(Application $app, string $generatorClass = Generator::class): bool
+    {
+        if ($app->environment('production') || ! class_exists($generatorClass)) {
+            return false;
+        }
+
+        $app->afterResolving($generatorClass, static function (mixed $faker): void {
+            if (! $faker instanceof Generator) {
+                return;
+            }
+
+            // Laravel guarda el generador de las factories en una propiedad
+            // estática que sobrevive a la aplicación: sin esta guarda cada
+            // test le sumaría otra copia del provider.
+            foreach ($faker->getProviders() as $registrado) {
+                if ($registrado instanceof ChileProvider) {
+                    return;
+                }
+            }
+
+            $faker->addProvider(new ChileProvider($faker));
+        });
+
+        return true;
     }
 
     public function boot(): void
```

4. Y este a `packages/hefesto-php/tests/NucleoServiceProviderTest.php` (el ayudante fija el entorno):

```diff
diff --git a/packages/hefesto-php/tests/NucleoServiceProviderTest.php b/packages/hefesto-php/tests/NucleoServiceProviderTest.php
index 8865597..5a617b6 100644
--- a/packages/hefesto-php/tests/NucleoServiceProviderTest.php
+++ b/packages/hefesto-php/tests/NucleoServiceProviderTest.php
@@ -17,6 +17,7 @@ function aplicacionConNucleo(array $config = []): Application
 {
     $app = new Application(sys_get_temp_dir().'/hefesto-nucleo-'.bin2hex(random_bytes(6)));
     $app->instance('config', new Repository($config));
+    $app->instance('env', 'testing');
     $app->register(NucleoServiceProvider::class);
     $app->boot();
```

5. Verde: la suite **completa** del paquete (salida esperada: `Tests: 971 passed`, código 0), su PHPStan
   (`[OK] No errors`) y Pint (`passed`). Un comando por registro:

```bash
V=~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
bash $V faker-app 1 'php -d memory_limit=1G ./vendor/bin/pest --test-directory=packages/hefesto-php/tests packages/hefesto-php/tests'
bash $V faker-app 1 './vendor/bin/phpstan analyse -c packages/hefesto-php/phpstan.neon --memory-limit=1G --no-progress'
bash $V faker-app 1 './vendor/bin/pint --test packages/hefesto-php'
```

6. Commit:

```bash
git add packages/hefesto-php/tests/Testing/Faker/RegistroEnElContenedorTest.php
git commit --only -m "hefesto/php registra su provider Faker chileno: fake()->rut() funciona al requerir el paquete, nunca en producción" -- packages/hefesto-php/src/Core/NucleoServiceProvider.php packages/hefesto-php/tests/NucleoServiceProviderTest.php packages/hefesto-php/tests/Testing/Faker/RegistroEnElContenedorTest.php
```

Criterios de aceptación: `fake()->rut()` pasa `Hefesto\Chile\Rut::validateStrict` y `computeDv` en 200 muestras; misma
semilla → misma secuencia de los seis métodos; un generador compartido entre aplicaciones recibe el provider una
sola vez; en `production` devuelve `false` y `fake()->rut()` lanza `Unknown format "rut"`; con una clase de generador
inexistente devuelve `false` y la aplicación arranca; los 964 tests previos del paquete siguen en verde.

## Tarea 2 — README del paquete y CHANGELOG

Archivos: crear `packages/hefesto-php/tests/Testing/Faker/DocumentacionDelRegistroTest.php`; modificar
`packages/hefesto-php/README.md` y `CHANGELOG.md`.

1. Escribe primero el test, completo:

```php
<?php

declare(strict_types=1);

it('el README explica el uso de fake() chileno en las factories de un sistema', function () {
    $readme = (string) file_get_contents(dirname(__DIR__, 3).'/README.md');

    foreach (['### Datos de prueba chilenos en `fake()`', 'fake()->rut()', 'fake()->celularChile()', 'fake()->comunaCut()', 'NucleoServiceProvider', 'producción', 'fakerphp/faker'] as $esperado) {
        expect(str_contains($readme, $esperado))->toBeTrue("El README no menciona «{$esperado}»");
    }
});
```

2. Rojo (1 fallo: «El README no menciona…»):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh faker-app 2 --rojo 'php -d memory_limit=1G ./vendor/bin/pest --test-directory=packages/hefesto-php/tests packages/hefesto-php/tests/Testing/Faker/DocumentacionDelRegistroTest.php'
```

3. En `packages/hefesto-php/README.md` inserta esta sección **inmediatamente antes** de la línea `## Configuración`
   (queda después del bloque JSON del repositorio `path`), seguida de una línea en blanco:

````markdown
### Datos de prueba chilenos en `fake()`

Un sistema que requiere `hefesto/php` no registra nada: `NucleoServiceProvider` (autodescubierto) suma
`ChileProvider` a todo `Faker\Generator` que resuelva el contenedor, tanto el de `fake()` como `$this->faker` de las
factories.

```php
/** @return array<string, mixed> */
public function definition(): array
{
    return [
        'rut' => fake()->rut(),                    // 12345678-5
        'rut_visible' => fake()->rutFormateado(),  // 12.345.678-5
        'telefono' => fake()->celularChile(),      // +569XXXXXXXX
        'comuna_cut' => fake()->comunaCut()['cut'],
        'codigo_barras' => fake()->ean13Chile(),
        'total' => fake()->montoClp(1_000, 500_000),
    ];
}
```

- **Nunca en producción** (`APP_ENV=production`) ni cuando `fakerphp/faker` no está instalado (es `require-dev` del
  sistema): en esos casos el provider no hace nada y el sistema arranca igual.
- `fake()->seed(n)` fija la secuencia completa. El locale del sistema no cambia: fakerphp/faker no trae `es_CL`.
- En el scaffold y en un proyecto recién generado `hefesto/php` todavía no está instalado, así que sus factories
  (`PersonaFactory`) siguen armando teléfono y documento a mano.
````

4. En `CHANGELOG.md`, sección `## Sin publicar`, reemplaza la línea `Nada todavía.` por:

```markdown
### `hefesto/php`: `fake()` con datos chilenos

- `Hefesto\Core\NucleoServiceProvider` suma `Hefesto\Testing\Faker\ChileProvider` a todo `Faker\Generator` que
  resuelva el contenedor: `fake()->rut()`, `rutFormateado()`, `ean13Chile()`, `celularChile()`, `comunaCut()` y
  `montoClp($min, $max)`, también en `$this->faker` de las factories. Nunca en producción ni sin `fakerphp/faker`.
- El scaffold sigue sin requerir `hefesto/php` y `packages/` no viaja: las factories del scaffold (`PersonaFactory`)
  no cambian. Un sistema que requiera el paquete lo obtiene sin escribir nada.
```

5. Verde (salida esperada: `Tests: 972 passed`, código 0; Pint `passed`):

```bash
V=~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
bash $V faker-app 2 'php -d memory_limit=1G ./vendor/bin/pest --test-directory=packages/hefesto-php/tests packages/hefesto-php/tests'
bash $V faker-app 2 './vendor/bin/pint --test packages/hefesto-php'
```

6. Commit:

```bash
git add packages/hefesto-php/tests/Testing/Faker/DocumentacionDelRegistroTest.php
git commit --only -m "Documenta el uso de fake() chileno en las factories de un sistema que requiere hefesto/php" -- packages/hefesto-php/README.md CHANGELOG.md packages/hefesto-php/tests/Testing/Faker/DocumentacionDelRegistroTest.php
```

Criterios de aceptación: el README muestra una factory con `fake()->rut()` y dice cuándo no se registra; el
CHANGELOG tiene la entrada bajo `## Sin publicar`; suite del paquete en verde.

## Verificación final

Una suite pesada por comando (el hook del entorno bloquea dos en la misma línea). Registrar cada una con `final`:

```bash
V=~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
bash $V faker-app final 'php -d memory_limit=1G ./vendor/bin/pest --test-directory=packages/hefesto-php/tests packages/hefesto-php/tests'
bash $V faker-app final './vendor/bin/phpstan analyse -c packages/hefesto-php/phpstan.neon --memory-limit=1G --no-progress'
bash $V faker-app final 'php -d memory_limit=1G vendor/bin/pest tests/Generador/PaqueteDelNucleoNoViajaTest.php tests/Generador/CiDelNucleoTest.php tests/Generador/NingunCandadoUsaToContainConMensajeTest.php'
bash $V faker-app final './vendor/bin/pint --test packages/hefesto-php'
bash $V faker-app final 'red-team-fuzzer .'
bash $V faker-app final 'universal-pattern-detector --with-semgrep .'
```

Esperado: `972 passed`; PHPStan `[OK] No errors`; los candados de la raíz con código 0 (en este worktree salen como
«warnings» porque falta el archivo de entorno de la raíz, igual que cualquier test de la raíz; cuenta el código de
salida); Pint `passed`; `red-team-fuzzer` con 0 ALTO y 0 MEDIO; `universal-pattern-detector` con salida 0 (un BAJO
en `NucleoServiceProvider.php` por `new ChileProvider`, que el propio detector marca «NO conviene»). La suite completa
de la raíz, con base de datos, la corre el CI.

## Fuera de alcance

- Cualquier archivo de `app/`, `AppServiceProvider`, `database/factories/` o `composer.json` del scaffold.
- Requerir `hefesto/php` en el scaffold, repositorios `path` o hacer viajar `packages/` (plan `paridad-nucleo-ci`).
- Migrar `PersonaFactory`/`UserFactory` al provider; cambiar `faker_locale` o crear un locale `es_CL`.
- Tocar `ChileProvider`, los fixtures, el spec, `.githooks/` o la skill del arquitecto. Nada de push, PR ni CI.

PLAN_LISTO
