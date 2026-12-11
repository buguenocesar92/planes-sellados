He leído el plan, las dos revisiones y el código real del repo (archivos citados abajo con línea). El carril tiene dos tareas cumplidas y nueve ítems `[REPETIDO]` que MiniMax no corrigió en dos rondas. La decisión de fondo que tomo: **la decisión de "fallo del entorno" deja de depender del texto de la salida** —se toma por sonda (`composer show hefesto/laravel-shared`), que es lo único que separa "no hay token" de "el proyecto está roto" sin adivinar el mensaje de Composer— y **el candado que corre en cada PR pasa a ser el que no necesita red**.

---

# esqueleto-construible v2 — el generador entrega un proyecto que arranca y cuya suite corre

Worktree: `/home/cesar/ai-worktrees/scaffold-esqueleto-v1` · rama `fix/esqueleto-construible` · base `origin/develop` (8b0321ca) · HEAD `4a7e4ddb`.

## Datos de cliente: no

## Diagnóstico

Lo que sigue está comprobado en el código de este worktree, no en la evidencia.

**El carril ya entregó dos de sus tres tareas** (Tareas 1 y 2 más abajo): la extensión del motor se declara y el generador no entrega un esqueleto muerto. Lo que sigue es lo que la revisión 2 marcó `[REPETIDO]`: nueve ítems que el constructor no corrigió en dos rondas.

- **El test de punta a punta deja el job `tests` del CI rojo en cada PR.** `tests/Generador/ElProyectoGeneradoArrancaTest.php:124-136` decide si el fallo de la instalación es del entorno y, si lo es, lo omite con `seOmitePorHerramientaAusente('red o credenciales de Composer')` —que **lanza** `RuntimeException` cuando `CI` está seteado (`tests/Pest.php:141-154`)—. En el job `tests` el proyecto generado **no se puede instalar**: exige `hefesto/laravel-shared` y `hefesto/laravel-ui` (`composer.json:21-22`), que son repositorios VCS **privados** (`composer.json:100-113`; `docs/PAQUETE-COMPARTIDO.md:33`). El `COMPOSER_AUTH` se exporta dentro del shell del paso de instalación (`ci.yml:205-229`) y no llega al paso Pest (`ci.yml:278-279`), cuyo paso anterior se llama literalmente «Autoload y scripts de Composer (sin token)» (`ci.yml:231-232`). El repo ya lo escribió: «una PR no recibe credenciales para los paquetes privados que declara el proyecto» (`generador.yml:224-239`), y por eso la instalación del proyecto generado corre sólo fuera de las PR (`generador.yml:228-263`).
- **La decisión se tomaba por el texto de la salida, y el patrón era demasiado ancho.** `ElProyectoGeneradoArrancaTest.php:62` metía `401 Unauthorized|403 Forbidden|404 Not Found|Proxy` en el mismo patrón que los fallos de red: un 404 de un paquete que no existe es un defecto del **proyecto**, y con la omisión actual quedaba verde sin comprobar nada (el «verde falso» de `.ai/rules/tests.md`).
- **El candado del `content-hash` era circular.** `ElProyectoGeneradoArrancaTest.php:96` compara el hash del lock con `hashDeContenidoDeComposer()`, la misma función que la herramienta usa para escribirlo (`tools/extensiones-del-motor.php:27-48`). Lo único que lo respaldaba era un artefacto ajeno al cambio (el test preexistente `tests/Generador/PaquetesEnLaOrganizacionTest.php:139-164`, que valida el lock del repo hecho por Composer 2.11.3). El lock del **proyecto generado** no lo confirmaba ningún Composer real.
- **`use RuntimeException;`**: `tests/Generador/Nucleo/ayudas.php:11` — el archivo no declara namespace, así que PHP avisa en cada arranque de la suite (está en la evidencia: `verificacion.txt:426`).
- **Funciones globales sin la guarda que el propio repo exige**: `ElProyectoGeneradoArrancaTest.php:49` (`resumenSinCredenciales`), `:60` (`esFallaDeEntorno`) y `EsqueletoConstruibleTest.php:30` (`esqueletoIncompleto`), contra la convención escrita en `tests/Generador/Nucleo/ayudas.php:14-20`.
- **El `afterEach` borra los `/tmp` de otra sesión**: `EsqueletoConstruibleTest.php:23-27` borra **todos** los `/tmp/scaffold-esqueleto-*`. Es el mismo antipatrón que el commit `4a7e4ddb` corrigió en los tests hermanos.
- **El refactor del fixture dejó ocho copias huérfanas por corrida**: `MotorPostgresTest.php:31,54,75,131,148,156,168,226` crean una copia del proyecto (~600 KB con su `composer.lock`) que nadie borra; el `afterEach` (`:24-28`) borra sólo `$this->dir`, la del `beforeEach`.
- **La herramienta del motor puede escribir un manifiesto inválido**: `tools/extensiones-del-motor.php:111` usa el ancla `'/^(?<sangria>[ \t]*)"ext-[a-z0-9_]+": "\*",?$/m'`, que acepta una línea **sin** coma final, y el reemplazo (`:116-121`) inserta la extensión nueva **después**, con coma → si la línea emparejada era la última del bloque `require`, el JSON queda inválido. Y el archivo se escribe (`:122`) **antes** de calcular el hash (`:126`), así que el síntoma es «No se pudo leer el manifiesto … como JSON», que no dice nada del ancla.
- **La herramienta se retira en silencio si el manifiesto ya menciona la extensión**: `tools/extensiones-del-motor.php:105-108` (`if (str_contains($manifiesto, '"'.$extension.'"')) return;`) → el lock queda sin sincronizar y el `comprobar` del preset (`presets/completo/Preset.php:148-156`) falla después con un mensaje que culpa a la herramienta.

## Patrones de diseño (Refactoring Guru)

**No.** No hay tres casos ni un acoplamiento probado que justifiquen una abstracción nueva: son correcciones acotadas dentro de código que ya existe (un generador, una herramienta, un archivo de helpers de test). Lo que se agrega son *helpers de test* con guarda —la convención que el propio repo ya escribió en `tests/Generador/Nucleo/ayudas.php:14-20`—, no un patrón de diseño.

## Cambios al plan

Tres criterios de aceptación del plan v1 cambian. Se cambian porque son **imposibles de cumplir** tal como estaban, no por conveniencia.

1. **«Un fallo de red o de credenciales se omite fuera del CI y falla dentro»** (CHANGELOG.md:31-32) es incompatible con el modelo de credenciales del CI y con el propio «fuera de alcance» del plan v1 (`plan.md:59`): las PR no reciben el token de Composer, así que ese diseño convierte una falta de credenciales en un rojo permanente del pipeline. **Cambio**: el fallo de entorno es una **omisión con motivo en todos los entornos** (`markTestSkipped`, nunca `seOmitePorHerramientaAusente`), y la decisión se toma por **sonda** (`composer show hefesto/laravel-shared`), no por el texto de la salida. El candado fuerte pasa a ser el test que corre **sin red** en cada PR; la instalación completa la sigue cubriendo el job `generado` (`generador.yml:228-263`), que sí tiene token fuera de las PR. `ci.yml` **no se toca**.
2. **El patrón de entorno se acota**: en vez de acotarlo, **desaparece** (`esFallaDeEntorno` se elimina). La sonda decide por capacidad del entorno, no por la forma del mensaje.
3. **Criterio nuevo**: el `content-hash` del proyecto generado lo confirma **un Composer real** (`composer validate`, sin red), no sólo el modelo del repo (ítem 9 de la revisión).

Las Tareas 1 y 2 **se conservan tal cual**: están cumplidas y verificadas (`verificacion.txt`, bloques `tarea=1` y `tarea=2`).

---

## Tarea 1 — el motor de base declara su extensión · CUMPLIDA, no se toca

`composer.json:16` declara `ext-pdo_mysql`; `tools/aplicar-motor-db.php` suma `ext-pdo_pgsql` sólo al pasar a PostgreSQL; el lock queda de acuerdo (`tools/extensiones-del-motor.php`, `presets/completo/Preset.php:126-159`).

- Test: `tests/Generador/ExtensionDelMotorEnElProyectoGeneradoTest.php` (rojo reproducido: 3 failed).
- Verificación (ya en la evidencia): `php -d memory_limit=1G vendor/bin/pest tests/Generador/ExtensionDelMotorEnElProyectoGeneradoTest.php --compact` → todo en verde.
- Criterio de aceptación: el manifiesto declara `ext-pdo_mysql`; el proyecto PostgreSQL declara `ext-pdo_pgsql` **y** `ext-pdo_mysql`; el lock del proyecto queda con `content-hash` recalculado y `platform` con la extensión.

## Tarea 2 — el generador no entrega un esqueleto muerto · CUMPLIDA, no se toca

`generador/Consola/ComandoNew.php:113-119` (constante `ESQUELETO_DE_ARRANQUE`), `:428-436` (comprobación dentro de `problemasDeConjunto`), `:404-412` (borra el destino y sale con `ErrorDeGeneracion`).

- Tests: `tests/Generador/EsqueletoConstruibleTest.php` (rojo: 5 failed) y `tests/Generador/Nucleo/ComandoNewTest.php:349`.
- Verificación (ya en la evidencia): `php -d memory_limit=1G vendor/bin/pest tests/Generador/EsqueletoConstruibleTest.php --compact` → todo en verde.
- Criterio de aceptación: el generador se niega a entregar un proyecto al que le falte `artisan`, `public/index.php`, `bootstrap/app.php`, `composer.json` o `composer.lock`.

---

## Tarea 3 — el test de punta a punta decide por SONDA, no por el texto del fallo

**Archivos exactos**

- `tests/Generador/Nucleo/ayudas.php` — **modificar**: agrega `resumenSinCredenciales` (se muda acá, con guarda), `composerDelEntorno`, `composerDeMentira`, `puedeInstalarLosPaquetesPrivados`, `instaloElProyectoGenerado`. Borra la línea 11 (`use RuntimeException;` — lo deja la Tarea 4, pero el archivo se toca igual).
- `tests/Generador/ElProyectoGeneradoArrancaTest.php` — **reescribir** (el contenido exacto va más abajo).
- `CHANGELOG.md` — **modificar** el bloque de «Sin publicar» (líneas 25-32).

**Qué cambia, paso a paso**

1. **La decisión, por sonda.** La sonda le pide al Composer de verdad el paquete privado del proyecto generado. Sin token (o sin red) la sonda **falla**; con token, **pasa**. Eso separa "el entorno no puede" de "el proyecto está roto" sin adivinar el mensaje de Composer:

```php
if (! function_exists('puedeInstalarLosPaquetesPrivados')) {
    /**
     * ¿Este entorno puede bajar los paquetes privados del proyecto generado?
     *
     * La respuesta la da el Composer de verdad, no la forma del texto de un
     * error: sin token (o sin red) la sonda no encuentra el paquete y falla.
     * Si la sonda pasa, el entorno PUEDE instalar, y cualquier fallo posterior
     * es del PROYECTO: tiene que fallar el test, no omitirlo.
     *
     * @return array{ok: bool, salida: string}
     */
    function puedeInstalarLosPaquetesPrivados(string $destino, string $composer = 'composer'): array
    {
        $sonda = new Process([$composer, 'show', '--no-interaction', 'hefesto/laravel-shared'], $destino, null, null, 180);
        $sonda->run();
        $salida = $sonda->getOutput().$sonda->getErrorOutput();

        return [
            'ok' => $sonda->isSuccessful()
                && str_contains($salida, 'hefesto/laravel-shared')
                && preg_match('/not found|could not be found|no matching package/i', $salida) !== 1,
            'salida' => $salida,
        ];
    }
}

if (! function_exists('instaloElProyectoGenerado')) {
    /**
     * Instala el proyecto generado con el lock que el generador entregó.
     *
     * @return array{estado: 'instalado'|'omitido'|'fallo', salida: string, motivo: ?string}
     */
    function instaloElProyectoGenerado(string $destino, string $composer = 'composer'): array
    {
        $sonda = puedeInstalarLosPaquetesPrivados($destino, $composer);
        if (! $sonda['ok']) {
            return [
                'estado' => 'omitido',
                'salida' => $sonda['salida'],
                'motivo' => 'Este entorno no puede bajar los paquetes privados del proyecto generado (sin token o sin red): '.resumenSinCredenciales($sonda['salida']),
            ];
        }

        $instalacion = new Process(
            [$composer, 'install', '--no-interaction', '--prefer-dist', '--no-progress', '--no-scripts', '--no-plugins'],
            $destino, null, null, 900,
        );
        $instalacion->run();
        $salida = $instalacion->getOutput().$instalacion->getErrorOutput();

        return [
            'estado' => $instalacion->isSuccessful() ? 'instalado' : 'fallo',
            'salida' => $salida,
            'motivo' => null,
        ];
    }
}
```

2. **La omisión, en todos los entornos y con motivo.** `markTestSkipped` (no `seOmitePorHerramientaAusente`, que lanza en CI). El motivo va al log: por qué se omitió.
3. **El patrón `esFallaDeEntorno` desaparece** (`ElProyectoGeneradoArrancaTest.php:60-63`): la decisión ya no se toma por el texto. **No loOCALices**: no debe quedar una copia。
4. **La sonda y la instalación se pueden simular** con un Composer de mentira (ruta absoluta en el `argv`, sin `PATH` ni red):

```php
if (! function_exists('composerDeMentira')) {
    /**
     * Un Composer de mentira, para probar la decisión sin red ni token.
     * El `case` recibe `$1` (el subcomando: `show`, `install`…).
     */
    function composerDeMentira(string $cuerpo, string $dir): string
    {
        mkdir($dir.'/bin', 0o755, true);
        file_put_contents($dir.'/bin/composer', "#!/bin/sh\n".$cuerpo."\n");
        chmod($dir.'/bin/composer', 0o755);

        return $dir.'/bin/composer';
    }
}
```

5. **El candado que corre en cada PR es el que no necesita red**: esqueleto de arranque + manifiesto válido + lock de acuerdo (por el modelo) + **lock fresco según el Composer de verdad** (eso lo agrega la Tarea 6).
6. **`CHANGELOG.md:31-32`** pasa a decir exactamente esto:

> Ahora la suite del scaffold, que corre en cada PR, comprueba **sin red** que el proyecto generado trae el esqueleto de arranque y que su lock está de acuerdo con su manifiesto —con el Composer de verdad, no con el modelo del repo—, y, **en los entornos que pueden bajar los paquetes privados** (`hefesto/laravel-shared` y `hefesto/laravel-ui` son privados), lo instala, lo arranca y corre la suite del proyecto generado. Un entorno que no puede bajarlos **se omite con el motivo a la vista, también en el CI**: las PR no reciben el token de Composer (`.github/workflows/generador.yml`), y el candado fuerte es el que corre sin red. La instalación completa la cubre el job `generado`, que sí tiene token fuera de las PR.

**El test completo** (`tests/Generador/ElProyectoGeneradoArrancaTest.php`, contenido íntegro):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Process\Process;

require_once __DIR__.'/Nucleo/ayudas.php';

/**
 * El proyecto que genera el generador ARRANCA, y su suite CORRE.
 *
 * Dos candados, y no son el mismo:
 *
 * 1. El que corre SIEMPRE, en cada PR y sin red: el proyecto generado trae el
 *    esqueleto de arranque (artisan, public/index.php, bootstrap/app.php), su
 *    manifiesto es JSON válido y su lock está de acuerdo con el manifiesto.
 *    Esto es lo que una PR puede romper, y es el candado fuerte.
 *
 * 2. El que necesita los paquetes privados —hefesto/laravel-shared y
 *    hefesto/laravel-ui son repositorios VCS privados: `composer install`
 *    exige un token de lectura—: instala el proyecto con el lock que el
 *    generador entregó, lo arranca y corre la suite del PROYECTO GENERADO.
 *    Los entornos que no pueden bajarlos lo omiten con el motivo a la vista,
 *    también en el CI (las PR no reciben el token de Composer). Un fallo que
 *    NO es del entorno es del PROYECTO y falla el test: no se omite.
 */
beforeEach(function () {
    $this->raiz = sys_get_temp_dir().'/scaffold-arranca-'.bin2hex(random_bytes(4));
    mkdir($this->raiz, 0o755, true);
});

afterEach(function () {
    (new Filesystem)->remove($this->raiz);
});

it('el proyecto generado trae el esqueleto que arranca y el lock de acuerdo con su manifiesto', function () {
    $proceso = new Process(
        [PHP_BINARY, base_path('bin/scaffold'), 'new', 'Proyecto Para Arrancar', $this->raiz, '--shared=hefesto', '--no-up', '--no-git', '--no-assets'],
        base_path(),
        null,
        null,
        900,
    );
    $proceso->run();
    $destino = $this->raiz.'/proyecto-para-arrancar';

    expect($proceso->isSuccessful())->toBeTrue($proceso->getErrorOutput().$proceso->getOutput())
        ->and(is_dir($destino))->toBeTrue('el generador no creó el proyecto');

    foreach (['artisan', 'public/index.php', 'bootstrap/app.php', 'composer.json', 'composer.lock'] as $pieza) {
        expect(is_file($destino.'/'.$pieza))->toBeTrue("el proyecto generado no trae {$pieza}: no arranca");
    }

    require_once base_path('tools/extensiones-del-motor.php');
    $manifiesto = json_decode((string) file_get_contents($destino.'/composer.json'), true);
    $lock = json_decode((string) file_get_contents($destino.'/composer.lock'), true);

    expect($manifiesto)->toBeArray()
        ->and($manifiesto['require'] ?? null)->toHaveKey('ext-pdo_mysql')
        ->and($lock)->toBeArray()
        ->and($lock['content-hash'] ?? null)->toBe(hashDeContenidoDeComposer($destino.'/composer.json'))
        ->and($lock['platform'] ?? null)->toHaveKey('ext-pdo_mysql');
})->group('lento')
    ->skip(fn (): bool => seOmitePorHerramientaAusente(composerDelEntorno() === null ? 'composer' : null), 'sin composer no se puede comprobar el proyecto generado');

it('el proyecto generado arranca y su suite corre', function () {
    $proceso = new Process(
        [PHP_BINARY, base_path('bin/scaffold'), 'new', 'Proyecto Para Arrancar', $this->raiz, '--shared=hefesto', '--no-up', '--no-git', '--no-assets'],
        base_path(),
        null,
        null,
        900,
    );
    $proceso->run();
    $destino = $this->raiz.'/proyecto-para-arrancar';

    expect($proceso->isSuccessful())->toBeTrue($proceso->getErrorOutput().$proceso->getOutput())
        ->and(is_dir($destino))->toBeTrue('el generador no creó el proyecto');

    // Instalar con el lock que el generador entregó. Si el entorno no puede
    // bajar los paquetes privados, se omite con el motivo a la vista; si el
    // entorno puede y la instalación falla, es un defecto del PROYECTO y el
    // test falla.
    $resultado = instaloElProyectoGenerado($destino);
    if ($resultado['estado'] === 'omitido') {
        $this->markTestSkipped($resultado['motivo']);
    }
    expect($resultado['estado'])->toBe('instalado', $resultado['salida']);

    // El autoload con los scripts del proyecto: `package:discover` y
    // `filament:upgrade` arrancan la aplicación. Si no arranca, se cae acá.
    $autoload = new Process(['composer', 'dump-autoload', '--no-interaction'], $destino, null, null, 900);
    $autoload->run();
    expect($autoload->isSuccessful())->toBeTrue($autoload->getErrorOutput().$autoload->getOutput());

    // Arrancar.
    $version = new Process([PHP_BINARY, 'artisan', '--version'], $destino, null, null, 300);
    $version->run();
    expect($version->isSuccessful())->toBeTrue($version->getErrorOutput().$version->getOutput())
        ->and($version->getOutput())->toContain('Laravel Framework');

    // La clave de la aplicación: sin ella la suite del proyecto falla al
    // cifrar (el CI también la genera antes de correr la suite).
    $clave = new Process([PHP_BINARY, 'artisan', 'key:generate', '--ansi'], $destino, null, null, 300);
    $clave->run();
    expect($clave->isSuccessful())->toBeTrue($clave->getErrorOutput().$clave->getOutput());

    // La suite del PROYECTO GENERADO (la del scaffold no: el árbol del
    // proyecto es una copia, con sus propios tests).
    $suite = new Process(
        [PHP_BINARY, '-d', 'memory_limit=1G', 'vendor/bin/pest', '--testsuite=Unit', '--compact'],
        $destino,
        null,
        null,
        900,
    );
    $suite->run();

    expect($suite->isSuccessful())->toBeTrue($suite->getOutput().$suite->getErrorOutput())
        ->and($suite->getOutput())->toContain('passed')
        // Cero pruebas no es una suite verde: es una suite que no corrió.
        ->and($suite->getOutput())->not->toContain('0 passed');
})->group('lento')
    ->skip(fn (): bool => seOmitePorHerramientaAusente(composerDelEntorno() === null ? 'composer' : null), 'sin composer no se puede instalar el proyecto generado');

it('un entorno que no puede bajar los paquetes privados omite la instalación, y un fallo del proyecto no se omite', function () {
    // Un Composer de mentira cuya sonda falla: no hay token. La instalación
    // ni se intenta y el caso se omite con el motivo.
    $sinToken = composerDeMentira(<<<'SH'
case "$1" in
  show) echo "Could not authenticate against github.com" >&2; exit 1;;
  install) echo "no debería llegar acá" >&2; exit 0;;
esac
exit 0
SH, $this->raiz.'/composer-sin-token');

    $omitido = instaloElProyectoGenerado($this->raiz, $sinToken);

    expect($omitido['estado'])->toBe('omitido')
        ->and($omitido['motivo'])->toContain('no puede bajar los paquetes privados');

    // El mismo Composer con la sonda en verde y la instalación rota: eso es
    // un defecto del PROYECTO y tiene que fallar, no omitirse.
    $roto = composerDeMentira(<<<'SH'
case "$1" in
  show) echo "hefesto/laravel-shared  v0.1.0"; exit 0;;
  install) echo "Your requirements could not be resolved to an installable set of packages." >&2; exit 1;;
esac
exit 0
SH, $this->raiz.'/composer-roto');

    $fallido = instaloElProyectoGenerado($this->raiz, $roto);

    expect($fallido['estado'])->toBe('fallo');
});
```

**Comandos de verificación** (`S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"`)

```bash
# ROJO (el test nuevo, antes del arreglo): la función todavía no existe.
bash $S/verificar.sh esqueleto-construible 3 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ElProyectoGeneradoArrancaTest.php --compact'
# esperado: "1 failed, 2 passed"  (el caso nuevo: Error: Call to undefined function instaloElProyectoGenerado)

# VERDE
bash $S/verificar.sh esqueleto-construible 3 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ElProyectoGeneradoArrancaTest.php --compact'
# esperado: "3 passed"
```

**Criterios de aceptación (verificables)**

- El caso «un entorno que no puede bajar los paquetes privados…» pasa: con sonda roja → `omitido` + motivo; con sonda verde e instalación rota → `fallo` (**nunca** `omitido`).
- El archivo `ElProyectoGeneradoArrancaTest.php` **no contiene** `seOmitePorHerramientaAusente(` dentro de un `if` de manejo de fallo: la omisión es `markTestSkipped`, y `seOmitePorHerramientaAusente` aparece sólo en las dos cadenas `->skip(...)` (herramienta ausente).
- `esFallaDeEntorno` no existe en el repo (`grep -rn "esFallaDeEntorno" tests/` vacío).
- **En local (esta máquina, que tiene credenciales de Composer) el caso de punta a punta aparece EN VERDE, no OMITIDO.** Si aparece omitido, la sonda está mal: no se acepta «omitido» como resultado verde de este caso; hay que arreglar la sonda.
- `CHANGELOG.md` dice lo de arriba, sin la promesa de «falla dentro».
- `ci.yml` **sin cambios** (`git diff --name-only` no lo lista).

---

## Tarea 4 — la suite deja de ensuciar: `use`, funciones globales y temporales ajenos

**Archivos exactos**

- `tests/Generador/Nucleo/ayudas.php` — **modificar**: borrar la línea 11 (`use RuntimeException;`); **agregar** `esqueletoIncompleto` y `esqueletoCompleto` (mudan de `EsqueletoConstruibleTest.php`), cada una dentro de `if (! function_exists(...))`.
- `tests/Generador/EsqueletoConstruibleTest.php` — **reescribir** (abajo).
- `tests/Generador/MotorPostgresTest.php` — **modificar**: las ocho llamadas en el cuerpo de los casos pasan a usar `$this->dir`.
- `tests/Generador/ConvencionesDeLaSuiteDelGeneradorTest.php` — **crear** (abajo).

**Qué cambia, paso a paso**

1. `tests/Generador/Nucleo/ayudas.php:11` — **borrar la línea**. El archivo no declara namespace: `RuntimeException` ya resuelve a la clase global (`ayudas.php:102` la usa). PHP deja de avisar en cada arranque.
2. `resumenSinCredenciales` (ya mudada por la Tarea 3), `esqueletoIncompleto` y `esqueletoCompleto` viven en `ayudas.php`, cada una con su guarda:

```php
if (! function_exists('esqueletoIncompleto')) {
    /** Un destino que ya es un proyecto (manifiesto y lock) y al que le falta una pieza del esqueleto. */
    function esqueletoIncompleto(): string
    {
        $destino = sys_get_temp_dir().'/scaffold-esqueleto-'.bin2hex(random_bytes(4));
        mkdir($destino, 0o755, true);
        file_put_contents($destino.'/composer.json', '{}');
        file_put_contents($destino.'/composer.lock', '{}');

        return $destino;
    }
}

if (! function_exists('esqueletoCompleto')) {
    /** El esqueleto de arranque completo en el destino (todas las piezas menos la que se quiera sacar). */
    function esqueletoCompleto(string $destino): void
    {
        mkdir($destino.'/public', 0o755, true);
        mkdir($destino.'/bootstrap', 0o755, true);
        file_put_contents($destino.'/artisan', "#!/usr/bin/env php\n");
        file_put_contents($destino.'/public/index.php', "<?php\n");
        file_put_contents($destino.'/bootstrap/app.php', "<?php\n");
    }
}
```

3. `EsqueletoConstruibleTest.php` — el `afterEach` borra **sólo** el destino que el test creó (el patrón de `ExtensionDelMotorEnElProyectoGeneradoTest.php:23-33`), y las dos funciones globales desaparecen del archivo:

```php
<?php

declare(strict_types=1);

use Generador\Consola\ComandoNew;
use Symfony\Component\Filesystem\Filesystem;

require_once __DIR__.'/Nucleo/ayudas.php';

beforeEach(function () {
    // El destino que este test creó: el afterEach borra sólo ése, no los
    // /tmp de otra sesión.
    $this->destino = esqueletoIncompleto();
});

afterEach(function () {
    if (isset($this->destino)) {
        (new Filesystem)->remove($this->destino);
    }
});

it('la comprobación de conjunto avisa de cada pieza del esqueleto que falta', function (string $falta, string $mensaje) {
    esqueletoCompleto($this->destino);
    unlink($this->destino.'/'.$falta);

    $problemas = ComandoNew::problemasDeConjunto($this->destino);

    expect(implode(' ', $problemas))->toContain($mensaje);
})->with([
    ['artisan', 'artisan'],
    ['public/index.php', 'public/index.php'],
    ['bootstrap/app.php', 'bootstrap/app.php'],
    ['composer.json', 'composer.json'],
    ['composer.lock', 'composer.lock'],
]);

it('un proyecto con el esqueleto completo no da problemas de conjunto', function () {
    esqueletoCompleto($this->destino);

    expect(ComandoNew::problemasDeConjunto($this->destino))->toBe([]);
});

it('las piezas del esqueleto que el generador exige son las que el árbol base embarca', function () {
    // La constante y la realidad: cada pieza que el generador exige tiene que
    // estar en el árbol que copia, con ese nombre exacto. Si somebody agrega
    // una pieza que el árbol no trae, el proyecto generado no la tendría y el
    // generador se negaría a entregarlo.
    foreach (ComandoNew::ESQUELETO_DE_ARRANQUE as $pieza => $paraQueSirve) {
        expect(is_file(base_path($pieza)))->toBeTrue("el árbol base no trae {$pieza}: el generador lo exige y el proyecto no lo tendría");
    }
});
```

4. `MotorPostgresTest.php` — en los ocho casos (`:31,54,75,131,148,156,168,226`) la línea `$dir = copiaDeUnProyectoParaElMotor();` pasa a `$dir = $this->dir;`. El `beforeEach` (`:21`) ya deja una copia **fresca** en `$this->dir` para cada caso, y el `afterEach` (`:24-28`) la borra: así no queda ninguna copia huérfana.

**El test completo** (`tests/Generador/ConvencionesDeLaSuiteDelGeneradorTest.php`, nuevo): las tres convenciones que este carril se rompió, escritas como candado. Los datasets son los archivos **que ya existían** en este carril (los archivos nuevos se escriben con las convenciones desde el arranque):

```php
<?php

declare(strict_types=1);

/**
 * Las tres convenciones que este carril se rompió al escribir sus tests, y
 * que el repo ya tenía escritas:
 *
 * 1. Un `use` de una clase sin namespace no hace nada y PHP avisa en cada
 *    corrida de la suite.
 * 2. Una función global definida en dos archivos de la suite es un error
 *    fatal: Pest carga todos los archivos en un solo proceso. Las helpers
 *    viven en `tests/Generador/Nucleo/ayudas.php`, con guarda.
 * 3. El `afterEach` borra el directorio que el test creó, no los /tmp de otra
 *    sesión; y la copia del motor se hace una vez por caso (la del
 *    `beforeEach`), no ocho veces dentro de los casos.
 */
it('ningún archivo de este carril usa un «use» no compuesto', function (string $archivo) {
    $fuente = (string) file_get_contents(base_path($archivo));

    expect(preg_match('/^use\s+[A-Za-z_][A-Za-z0-9_]*;\s*$/m', $fuente))->toBe(0, "{$archivo}: un «use» de una clase sin namespace no hace nada y PHP avisa en cada corrida.");
})->with([
    'ayudas' => ['tests/Generador/Nucleo/ayudas.php'],
    'arranca' => ['tests/Generador/ElProyectoGeneradoArrancaTest.php'],
    'esqueleto' => ['tests/Generador/EsqueletoConstruibleTest.php'],
    'motor' => ['tests/Generador/MotorPostgresTest.php'],
    'extension' => ['tests/Generador/ExtensionDelMotorEnElProyectoGeneradoTest.php'],
]);

it('los tests de este carril no definen funciones globales sueltas', function (string $archivo) {
    $fuente = (string) file_get_contents(base_path($archivo));

    expect(preg_match('/^function\s+\w+\s*\(/m', $fuente))->toBe(0, "{$archivo}: una función global sin guarda puede definirla otro archivo de la suite y tumba la corrida entera; las helpers viven en tests/Generador/Nucleo/ayudas.php.");
})->with([
    'arranca' => ['tests/Generador/ElProyectoGeneradoArrancaTest.php'],
    'esqueleto' => ['tests/Generador/EsqueletoConstruibleTest.php'],
    'motor' => ['tests/Generador/MotorPostgresTest.php'],
    'extension' => ['tests/Generador/ExtensionDelMotorEnElProyectoGeneradoTest.php'],
]);

it('los tests de este carril borran sólo el temporal que crearon', function (string $archivo) {
    $fuente = (string) file_get_contents(base_path($archivo));

    expect(preg_match('/glob\(\s*sys_get_temp_dir\(\)/', $fuente))->toBe(0, "{$archivo}: borra con glob() los /tmp de otra sesión, y el repo ya Pagó por eso (commit 4a7e4ddb).");
})->with([
    'arranca' => ['tests/Generador/ElProyectoGeneradoArrancaTest.php'],
    'esqueleto' => ['tests/Generador/EsqueletoConstruibleTest.php'],
    'motor' => ['tests/Generador/MotorPostgresTest.php'],
    'extension' => ['tests/Generador/ExtensionDelMotorEnElProyectoGeneradoTest.php'],
]);

it('la copia del motor se hace una vez por caso, en el beforeEach', function (string $archivo) {
    $fuente = (string) file_get_contents(base_path($archivo));

    expect(substr_count($fuente, 'copiaDeUnProyectoParaElMotor('))->toBe(1, "{$archivo}: el helper crea una copia del proyecto (~600 KB con su composer.lock) y la que se crea dentro del caso nadie la borra; se hace en el beforeEach y la borra el afterEach.");
})->with([
    'motor' => ['tests/Generador/MotorPostgresTest.php'],
    'extension' => ['tests/Generador/ExtensionDelMotorEnElProyectoGeneradoTest.php'],
]);
```

**Comandos de verificación**

```bash
# ROJO
bash $S/verificar.sh esqueleto-construible 4 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ConvencionesDeLaSuiteDelGeneradorTest.php --compact'
# esperado: "5 failed, 8 passed"
#   falla: el «use» de ayudas.php; las funciones globales de ElProyectoGeneradoArrancaTest
#          y de EsqueletoConstruibleTest; el glob() de EsqueletoConstruibleTest;
#          las nueve llamadas a copiaDeUnProyectoParaElMotor() de MotorPostgresTest.

# VERDE
bash $S/verificar.sh esqueleto-construible 4 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ConvencionesDeLaSuiteDelGeneradorTest.php --compact'
# esperado: "13 passed"

# y el suite entera, sin el ruido de PHP:
bash $S/verificar.sh esqueleto-construible 4 'php -d memory_limit=1G vendor/bin/pest tests/Generador --compact 2>&1 | grep -c "has no effect"'
# esperado: "0" (grep -c imprime 0 y sale con 1; por eso va en su propio bloque)
```

**Criterios de aceptación (verificables)**

- `tests/Generador/Nucleo/ayudas.php` no tiene `use RuntimeException;` → la suite **no imprime** «PHP Warning: The use statement with non-compound name 'RuntimeException'» (hoy aparece en `verificacion.txt:426`).
- `grep -rn "^function " tests/Generador/ElProyectoGeneradoArrancaTest.php tests/Generador/EsqueletoConstruibleTest.php` → vacío.
- `grep -rn "glob(sys_get_temp_dir()" tests/Generador/EsqueletoConstruibleTest.php` → vacío.
- `grep -c "copiaDeUnProyectoParaElMotor(" tests/Generador/MotorPostgresTest.php` → `1`.
- Después de una corrida, `ls -d /tmp/scaffold-motor-* /tmp/scaffold-esqueleto-*` **no** muestra directorios huérfanos de esta corrida (el helper se llama una vez por caso y el `afterEach` borra ese).

---

## Tarea 5 — la herramienta del motor: manifiesto válido y lock siempre sincronizado

**Archivos exactos**

- `tools/extensiones-del-motor.php` — **modificar**: `declararExtensionDelMotor()` (`:94-143`).
- `tests/Generador/ExtensionDelMotorEnElProyectoGeneradoTest.php` — **modificar**: agregar dos casos (abajo).

**Qué cambia, paso a paso**

1. **El ancla exige la coma** y distingue el caso «la línea emparejada era la última del bloque»:

```php
$ancla = '/^(?<sangria>[ \t]*)"ext-[a-z0-9_]+": "\*"(?<coma>,?)$/m';
```

2. **El reemplazo deja el JSON válido en los dos casos**: si la línea emparejada tenía coma, la extensión nueva entra detrás (con coma); si **no** la tenía —era la última del bloque—, la nueva entra **antes** (con coma) y la emparejada se queda sin coma (JSON no admite coma final):

```php
$manifiesto = preg_replace_callback(
    $ancla,
    static function (array $mm) use ($extension): string {
        $linea = $mm[0];
        $nueva = $mm['sangria'].'"'.$extension.'": "*"';

        if ($mm['coma'] === ',') {
            // La línea emparejada tiene algo detrás: la nueva entra detrás, con coma.
            return $linea."\n".$nueva.',';
        }

        // La línea emparejada es la última del bloque: la nueva entra antes,
        // con coma, y la emparejada se queda sin coma.
        return $nueva.','.PHP_EOL.rtrim($linea, ',');
    },
    $manifiesto,
    1,
);
```

3. **El manifiesto se valida ANTES de escribirlo**, y el archivo nunca queda corrupto en disco:

```php
if (! is_array(json_decode((string) $manifiesto, true))) {
    throw new RuntimeException('composer.json: la extensión nueva dejó el manifiesto con un JSON inválido: '.json_last_error_msg().'.');
}
file_put_contents($rutaManifiesto, (string) $manifiesto);
```

4. **El lock se sincroniza SIEMPRE**, aunque la extensión ya estuviera declarada (el `return` temprano de `:105-108` desaparece): si el manifiesto ya la declara pero su lock está viejo, la herramienta igual recalcula el `content-hash` y rehace la sección `platform`.

**Los dos tests nuevos** (al final de `tests/Generador/ExtensionDelMotorEnElProyectoGeneradoTest.php`):

```php
it('la herramienta deja el manifiesto válido aunque la extensión declarada sea la última del bloque', function () {
    $dir = sys_get_temp_dir().'/scaffold-ext-manifiesto-'.bin2hex(random_bytes(4));
    mkdir($dir, 0o755, true);
    // El «ext-pdo_mysql» es la ÚLTIMA entrada del require: sin coma final.
    file_put_contents($dir.'/composer.json', <<<'JSON'
{
    "name": "hefesto/proyecto",
    "require": {
        "php": "^8.4",
        "ext-pdo_mysql": "*"
    }
}
JSON);
    file_put_contents($dir.'/composer.lock', <<<'JSON'
{
    "content-hash": "00000000000000000000000000000000",
    "packages": [],
    "packages-dev": [],
    "platform": {
        "php": "^8.4"
    },
    "platform-dev": {}
}
JSON);

    try {
        require_once base_path('tools/extensiones-del-motor.php');
        declararExtensionDelMotor($dir, 'ext-pdo_pgsql');

        $manifiesto = json_decode((string) file_get_contents($dir.'/composer.json'), true);
        $lock = json_decode((string) file_get_contents($dir.'/composer.lock'), true);

        expect($manifiesto)->toBeArray('la herramienta dejó el manifiesto con un JSON inválido')
            ->and($manifiesto['require'])->toHaveKey('ext-pdo_mysql')
            ->and($manifiesto['require'])->toHaveKey('ext-pdo_pgsql')
            ->and($lock)->toBeArray()
            ->and($lock['content-hash'])->toBe(hashDeContenidoDeComposer($dir.'/composer.json'))
            ->and($lock['platform'])->toHaveKey('ext-pdo_pgsql');
    } finally {
        (new Filesystem)->remove($dir);
    }
});

it('la herramienta sincroniza el lock aunque la extensión ya esté declarada en el manifiesto', function () {
    $dir = sys_get_temp_dir().'/scaffold-ext-ya-declarada-'.bin2hex(random_bytes(4));
    mkdir($dir, 0o755, true);
    // El manifiesto YA declara ext-pdo_pgsql, pero su lock está viejo.
    file_put_contents($dir.'/composer.json', <<<'JSON'
{
    "name": "hefesto/proyecto",
    "require": {
        "php": "^8.4",
        "ext-pdo_mysql": "*",
        "ext-pdo_pgsql": "*"
    }
}
JSON);
    file_put_contents($dir.'/composer.lock', <<<'JSON'
{
    "content-hash": "00000000000000000000000000000000",
    "packages": [],
    "packages-dev": [],
    "platform": {
        "php": "^8.4"
    },
    "platform-dev": {}
}
JSON);

    try {
        require_once base_path('tools/extensiones-del-motor.php');
        declararExtensionDelMotor($dir, 'ext-pdo_pgsql');

        $lock = json_decode((string) file_get_contents($dir.'/composer.lock'), true);

        expect($lock['content-hash'])->toBe(hashDeContenidoDeComposer($dir.'/composer.json'), 'la herramienta se retiró sin sincronizar el lock')
            ->and($lock['platform'])->toHaveKey('ext-pdo_pgsql');
    } finally {
        (new Filesystem)->remove($dir);
    }
});
```

**Comandos de verificación**

```bash
# ROJO
bash $S/verificar.sh esqueleto-construible 5 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ExtensionDelMotorEnElProyectoGeneradoTest.php --compact'
# esperado: "2 failed, 5 passed"
#   falla el primero con «No se pudo leer el manifiesto … como JSON» (el manifiesto quedó inválido)
#   y el segundo porque el hash del lock sigue en 00000000000000000000000000000000.

# VERDE
bash $S/verificar.sh esqueleto-construible 5 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ExtensionDelMotorEnElProyectoGeneradoTest.php --compact'
# esperado: "7 passed"
```

**Criterios de aceptación (verificables)**

- El manifiesto con la extensión como **última** entrada del `require` queda con JSON válido y con las dos extensiones.
- El `content-hash` del lock coincide con `hashDeContenidoDeComposer()` del manifiesto, y `platform` trae `ext-pdo_pgsql`.
- La herramienta **no** tiene `return` temprano por `str_contains($manifiesto, '"'.$extension.'"')`.
- `tools/extensiones-del-motor.php` pasa PHPStan nivel 8 (lo analiza `phpstan.neon:32`).

---

## Tarea 6 — un Composer real confirma que el lock del proyecto generado está fresco

**Archivos exactos**

- `tests/Generador/Nucleo/ayudas.php` — **modificar**: agregar `elLockDelProyectoEstaFresco`.
- `tests/Generador/ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php` — **crear** (abajo).
- `tests/Generador/ElProyectoGeneradoArrancaTest.php` — **modificar**: el caso que corre en cada PR agrega la comprobación (abajo).

**Qué cambia, paso a paso**

1. **El candado, con el Composer de verdad.** `composer validate` no necesita red: compara el `content-hash` del lock con el que calcula sobre el manifiesto y, si no casan, avisa «The lock file is not up to date». Eso es lo que hoy nadie mira:

```php
if (! function_exists('elLockDelProyectoEstaFresco')) {
    /**
     * ¿El lock del proyecto está de acuerdo con su manifiesto, según el
     * Composer de verdad? `composer validate` lo dice sin red.
     *
     * @return array{fresco: bool, salida: string}
     */
    function elLockDelProyectoEstaFresco(string $destino, string $composer = 'composer'): array
    {
        $validacion = new Process([$composer, 'validate', '--no-interaction'], $destino, null, null, 180);
        $validacion->run();
        $salida = $validacion->getOutput().$validacion->getErrorOutput();

        return [
            'fresco' => stripos($salida, 'not up to date') === false && str_contains($salida, 'composer.json'),
            'salida' => $salida,
        ];
    }
}
```

2. **El caso que corre en cada PR** (`ElProyectoGeneradoArrancaTest.php`, primer `it`) agrega, después de las aserciones del modelo:

```php
    // Y el Composer de verdad lo confirma: si el modelo del repo no fuera el
    // suyo, `composer validate` avisaría que el lock está viejo.
    $fresco = elLockDelProyectoEstaFresco($destino);
    expect($fresco['fresco'])->toBeTrue('el lock del proyecto generado está desfasado: '.resumenSinCredenciales($fresco['salida']));
```

3. **El test nuevo** (`tests/Generador/ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php`) demuestra que el candado **tiene dientes**: primero con un lock desfasado (tiene que delatarlo), después con el proyecto generado (tiene que darlo fresco):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Filesystem\Filesystem;

require_once __DIR__.'/Nucleo/ayudas.php';

/**
 * El candado del lock, contrastado con el Composer de verdad.
 *
 * Comparar el `content-hash` del lock con el modelo del repo no prueba nada
 * si el modelo está equivocado: es el mismo cálculo que usa la herramienta
 * que escribe el lock. `composer validate` sí es independiente: recalcula el
 * hash con el Composer de verdad y avisa «The lock file is not up to date».
 *
 * El primer caso demuestra que el candado ve un lock desfasado: un candado
 * que no detecta nada no es un candado.
 */
it('el candado ve un lock desfasado', function () {
    $dir = sys_get_temp_dir().'/scaffold-lock-viejo-'.bin2hex(random_bytes(4));
    mkdir($dir, 0o755, true);
    copy(base_path('composer.json'), $dir.'/composer.json');
    copy(base_path('composer.lock'), $dir.'/composer.lock');

    // El manifiesto cambia: el lock queda viejo.
    $manifiesto = json_decode((string) file_get_contents($dir.'/composer.json'), true);
    $manifiesto['require']['ext-pdo_pgsql'] = '*';
    file_put_contents($dir.'/composer.json', json_encode($manifiesto, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES)."\n");

    try {
        $resultado = elLockDelProyectoEstaFresco($dir);

        expect($resultado['fresco'])->toBeFalse('el candado no ve un lock desfasado: no sirve de nada')
            ->and($resultado['salida'])->toContain('not up to date');
    } finally {
        (new Filesystem)->remove($dir);
    }
})->skip(fn (): bool => seOmitePorHerramientaAusente(composerDelEntorno() === null ? 'composer' : null), 'sin composer no se puede validar el lock');
```

**Comandos de verificación**

```bash
# ROJO
bash $S/verificar.sh esqueleto-construible 6 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php --compact'
# esperado: "1 failed" (Error: Call to undefined function elLockDelProyectoEstaFresco)

# VERDE
bash $S/verificar.sh esqueleto-construible 6 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php tests/Generador/ElProyectoGeneradoArrancaTest.php --compact'
# esperado: "4 passed"
```

**Criterios de aceptación (verificables)**

- El caso con el lock desfasado **pasa** y su salida contiene «not up to date» (el candado tiene dientes).
- El proyecto generado pasa `composer validate` sin quejarse del lock —y si se queja, **NO se tapa**: el modelo de `hashDeContenidoDeComposer()` (`tools/extensiones-del-motor.php:27-48`) tiene que calzar con el Composer 2.11.3 y el lock del repo se regenera con `composer update --lock`. En ese caso el plan se replanifica; no se baja el listón.
- `composer validate` no necesita red: el caso corre en el CI sin token.

---

## Verificación final (tarea `final`)

```bash
bash $S/verificar.sh esqueleto-construible final './vendor/bin/pint --test'
# esperado: {"tool":"pint","result":"passed"}   exit 0

bash $S/verificar.sh esqueleto-construible final './vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
# esperado: [OK] No errors   exit 0

bash $S/verificar.sh esqueleto-construible final 'php -d memory_limit=1G vendor/bin/pest --compact --exclude-filter="imagen base de FrankenPHP"'
# esperado: todo en verde (1 risky, 15 skipped y los ~3907 passed de hoy, más los tests nuevos), exit 0

bash $S/verificar.sh esqueleto-construible final 'red-team-fuzzer .'
# esperado: exit 0

bash $S/verificar.sh esqueleto-construible final 'universal-pattern-detector --with-semgrep tools/extensiones-del-motor.php'
# esperado: exit 0
```

**Alcance de los escáneres, declarado**: `red-team-fuzzer` recorre el repo; `universal-pattern-detector` excluye `tests/` por diseño y sólo lee `.php/.ts/.js/.py/.go/.rs`, así que se le pasan **los archivos de código que cambiaron** (en este carril: `tools/extensiones-del-motor.php`). «0 archivos analizados» no es un diff limpio: hay que nombrar los archivos.

**El rojo ajeno, con su explicación**: sin el filtro, la suite falla en `CandadosDelEcosistemaTest` («la imagen base de FrankenPHP»): la aserción vive en el paquete externo `vendor/hefesto/laravel-candados/src/Candados/ImagenDeProduccion.php:62`, cuyo regex `^\d+\.\d+\.\d+-php\d+\.\d+` no contempla la variante `-builder-` del `Dockerfile`, y ni el `Dockerfile` ni ese paquete están en el diff de este carril. No se tapa ni se arregla acá.

**Commits**: uno por tarea, `git commit --only -- <rutas>` (mensaje en español, sin atribución a IA).

## Fuera de alcance

- Las 27 apps `hefesto-app-*`: no salen de este generador y otra rama las está tocando.
- **El modelo de credenciales del CI**: `ci.yml` no se toca; el token de Composer no entra al paso de Pest. La instalación completa del proyecto generado la sigue cubriendo el job `generado` de `generador.yml` (fuera de las PR, con token).
- El paquete externo `hefesto/laravel-candados` y su aserción sobre la etiqueta de la imagen (`CandadosDelEcosistemaTest`): rojo ajeno a este carril.
- `tests/Generador/PaquetesEnLaOrganizacionTest.php` (`:38-102` cinco funciones globales sin guarda, `:104-111` limpieza con `glob()`) y otros archivos del repo con el mismo patrón: son preexistentes y **no están en el diff** de este carril; el candado de la Tarea 4 se limita a los archivos de este carril.
- La suite de GitHub (`ci-github.sh`): la corre el coordinador sobre el commit publicado, no el constructor.
- `tools/extensiones-del-motor.php` es un archivo **nuevo** (no estaba en el plan v1): es la implementación del criterio «el lock queda de acuerdo con su manifiesto», y queda documentado en el `CHANGELOG.md`.

PLAN_LISTO
