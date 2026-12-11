# Plan md-preset — preset opcional `motor-declarativo`

Rama `feature/md-preset` (base `08c48fe`), worktree `/home/cesar/ai-worktrees/hefesto-md-preset`. Entidad: Hefesto.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los comandos se corren desde la raíz del worktree.

Objetivo: que un proyecto generado pueda usar el motor declarativo **sólo si lo pide**. Hoy no puede usarlo
(`packages/` no viaja y el scaffold no puede depender de `hefesto/php`) y, a la vez, recibe piezas sueltas del motor
(`schemas/`, el compilador, el arnés de paridad y dos workflows) aunque no lo use.

## Diagnóstico

> **Re-plan v2 (27-nov, bloqueo del constructor):** `red-team-fuzzer` (binario compartido de root, fuera del repo) marca como ALTO
> todo `proc_open(` con argumento no literal, sin mecanismo de excepción. Partir la línea para esquivarlo está prohibido. Decisión:
> `tools/sincronizar-lock-composer.php` carga `dirname(__DIR__).'/vendor/autoload.php'` del scaffold (siempre existe: `bin/scaffold`
> lo exige) y ejecuta Composer con `Symfony\Component\Process\Process` (comando en arreglo, `cwd` = proyecto, entrada nula, mismo
> timeout y mismas banderas `--no-scripts --no-plugins`). Sin `proc_open`, `exec`, `shell_exec`, `system`, `passthru` ni `popen`.
> Todo lo demás del contrato de la Tarea 2 (uso, validación de nombres, salidas, mensajes) no cambia. Es la única herramienta de
> `tools/` que carga el autoload: documentarlo en su encabezado.

Leído en el worktree, sin suposiciones:

1. **`packages/` no viaja y la imagen no lo ve.** `generador/Operaciones/Exclusiones.php:114` excluye `/packages` del
   árbol base y `.dockerignore:69` lo saca del contexto de build. El candado es
   `tests/Generador/PaqueteDelNucleoNoViajaTest.php` (prohíbe además que el `composer.json` DEL SCAFFOLD requiera
   `hefesto/php` o declare repositorios `path`). Ese candado no se toca: sigue valiendo para el scaffold.
2. **Lo del motor sí viaja hoy a todo proyecto.** `Exclusiones::delArbolBase()` (`Exclusiones.php:43`) no nombra
   `schemas/`, `tools/compilar-esquemas-ui.mjs`, `tools/motor-declarativo/` ni los workflows `esquemas-ui.yml` y
   `motor-declarativo.yml`. Un proyecto sin el motor recibe un compilador que exige `npm ci --prefix schemas`, un arnés
   que exige tres runtimes (`tools/motor-declarativo/paridad.mjs:163` llama a `uv run --directory data-py python -m
   hefesto_crud.paridad`) y dos workflows que nunca le aplican.
3. **`schemas/` mezcla tres dueños.** `schemas/typespec/` (contrato de hefesto-bom, con su propio `package.json`) y
   `schemas/openapi/headless-v1.json` (lo lee `app/Http/Controllers/Api/V1/AutoFilamentApiController.php:96`) son de
   otros componentes y **siguen viajando**. Del motor son `schemas/core/`, `schemas/modulos/`, `schemas/test/`,
   `schemas/package.json`, `schemas/package-lock.json` y `schemas/.gitignore`.
4. **Dependencia oculta que hay que conservar.** Los tests de `hefesto-validator` hacen
   `include_str!("../../../../schemas/modulos/remate_cierre.ui.schema.json")`
   (`core-rs/crates/hefesto-validator/tests/candado.rs:8`, también `vectores.rs`, `validate_json.rs`, `rut_paridad.rs` y
   `core-rs/npm/validator-wasm/test/vectores.test.mjs:12`), y los de `hefesto_crud` leen `ROOT/schemas/modulos`
   (`data-py/tests/test_hefesto_crud_manifest.py:17`). Hoy funcionan en un proyecto `rust-wasm` o `polars` SÓLO porque
   el árbol base lleva `schemas/`. Si se saca sin más, `cargo test` y `pytest` de esos proyectos quedan rojos. Por eso
   `rust-wasm` y `polars` pasan a llevar los manifiestos COMPILADOS (`*.ui.schema.json`, sin los `.tsp`).
5. **`hefesto_crud` viaja con `polars`.** `presets/polars/Preset.php:17-21` copia `data-py/` entero y
   `data-py/pyproject.toml:30` empaqueta `src/hefesto_crud`. El arnés de paridad lo necesita (punto 2) y
   `generador/ControlPlane/AegisControlPlane.php:122-123` suma el plan `paridad` en cuanto existe
   `tools/motor-declarativo/paridad.mjs`. Decisión: `motor-declarativo` **requiere `rust-wasm` y `polars`**.
6. **La operación de JSON ya existe.** `generador/Operaciones/FusionarJson.php` fusiona claves en secciones-objeto sin
   reordenar. En `composer.json`, `repositories` es un OBJETO con clave por repositorio (`composer.json:99-112`), así
   que `FusionarJson('composer.json', ['repositories' => [...], 'require' => [...]])` sirve tal cual (comprobado sobre
   una copia: dos aplicaciones dan el mismo archivo). No se crea ninguna operación nueva de JSON.
7. **`Resumen` rompe con una sección que no es de dependencias.** `generador/Generacion/Resumen.php:88` trata toda
   sección distinta de `require`/`require-dev` como `package.json` e interpola el valor como cadena: con
   `repositories` (valor arreglo) da «Array to string conversion» y una línea falsa en el catálogo.
8. **El lock.** `composer install` falla si un paquete requerido no está en `composer.lock`. Los presets que suman
   paquetes sincronizan el lock dentro de su herramienta (`tools/aplicar-frontend-inertia-react.php:524-534`,
   `tools/repos-locales.php:123-136`) y lo comprueban con `LocksDeDependencias::composerSinSincronizar`
   (`presets/inertia-react/Preset.php:69`). No hay una herramienta que sólo sincronice el lock: hace falta una, mínima.
   Comprobado sobre una copia: `composer update hefesto/php --no-install --no-scripts --no-plugins` deja en el lock
   `hefesto/php` con `dist: {type: path, url: packages/hefesto-php}` y `composer validate` sale 0.
9. **La imagen.** `Dockerfile:27` copia sólo `composer.json composer.lock` antes del `composer install --no-dev`
   (`Dockerfile:72`): el repositorio `path` tiene que existir ahí, y `.dockerignore:69` tiene que dejar pasar
   `packages/hefesto-php` (y sólo eso). Con `symlink: false` Composer copia el paquete a `vendor/` (mismo criterio que
   `tools/repos-locales.php:83`), así el `COPY --from=vendor /app/vendor` de `Dockerfile:239` lleva archivos reales.
   El test que viaja al proyecto (`tests/Feature/HigieneDeDespliegueTest.php:378-382`) sólo exige `core-rs`,
   `gateway-go` y `data-py` en `.dockerignore`: cambiar la línea `packages` en el proyecto no lo rompe.
10. **PHPStan del proyecto.** `phpstan.neon:91-102` silencia `class.notFound` de `Hefesto\Declarativo\*` en
    `tools/motor-declarativo/runtime-php.php`, fuera de los marcadores «sólo-en-el-scaffold». En un proyecto sin el
    preset el archivo no existe, y en uno con el preset las clases SÍ se resuelven (comprobado: con el paquete visible
    PHPStan da «No errors» en ese archivo): en los dos el silencio queda sin usar. Va dentro de un par de marcadores
    para que `tools/quitar-lo-del-generador.php` lo quite del proyecto.
11. **Cómo se eligen los opcionales.** Al generar: `--con=a,b` u `opcionales` del manifiesto
    (`generador/Consola/ComandoNew.php:467`), validados por `Manifiesto::validarContra`
    (`generador/Manifiesto/Manifiesto.php:208-210`, «Falta «x»») y ordenados por `requiere`
    (`generador/Generacion/Planificador.php:29`). Después: `./scaffold add <opcional>`
    (`generador/Consola/ComandoAdd.php:91-95` exige los `requiere` contra la meta del proyecto). No hace falta tocar
    ninguno de los dos comandos.
12. **Candados que enumeran lo que viaja o lo que existe**, y que este cambio obliga a actualizar:
    `tests/Generador/Nucleo/PresetsRealesTest.php:49-61` (lista de presets),
    `tests/Generador/PresetsDelNucleoPoliglotaTest.php:105,111-113,135-136` (versión, árbol exacto y resumen de
    `rust-wasm`/`polars`), `tests/Generador/LosCandadosDelNucleoNoViajanTest.php:20` (workflows excluidos).
    `tests/Generador/Nucleo/ContratosDePresetsTest.php` aplica solo a todo preset nuevo (ficha, operaciones puras,
    «quien envuelve una herramienta declara `idempotente: false`»).

## Patrones de diseño (Refactoring Guru)

No: el generador ya modela cada cambio como un objeto `Operacion` (describir / aplicar / verificar) que el `Ejecutor`
corre en orden, y un preset es sólo la lista declarativa de esas operaciones. La solución reutiliza operaciones que ya
existen (`CopiarArbol`, `CopiarArchivo`, `FusionarJson`, `ReemplazarTexto`, `ParchearPorAncla`, `EjecutarHerramienta`)
sin jerarquías ni variantes nuevas que un patrón tuviera que ordenar. Lo único nuevo es una herramienta de 60 líneas y
una fábrica estática de reglas en `Exclusiones`, al lado de las dos que ya hay. Introducir un patrón aquí sería
ceremonia sin problema que resolver.

## Tarea 1 — El árbol base deja de llevar el motor; `rust-wasm` y `polars` llevan sus manifiestos

**Paso 0 (una vez, antes de nada).** El worktree no tiene `vendor/`. Correr `composer install --no-interaction
--no-progress` (el lock no cambia). Si no hay red o credenciales: `cp -a
/home/cesar/ai-worktrees/hefesto-md-integracion/vendor vendor` (mismo `composer.lock`, comprobado con `cmp`). **Nunca
un enlace simbólico**: el autoload resolvería `Generador\` contra el otro worktree. Comprobar:
`php -r 'require "vendor/autoload.php"; echo (new ReflectionClass(Generador\Operaciones\Exclusiones::class))->getFileName(), PHP_EOL;'`
tiene que imprimir una ruta bajo `/home/cesar/ai-worktrees/hefesto-md-preset/`. `vendor/` está en `.gitignore`.

**Archivos**

- Crear `tests/Generador/ElMotorDeclarativoNoViajaEnElArbolBaseTest.php`
- Crear `tests/Generador/MotorDeclarativoPuntaAPuntaTest.php`
- Modificar `tests/Generador/PresetsDelNucleoPoliglotaTest.php`, `tests/Generador/LosCandadosDelNucleoNoViajanTest.php`,
  `tests/Generador/GeneradorNoLlevaPresetsAPhpstanTest.php`
- Modificar `generador/Operaciones/Exclusiones.php`, `presets/rust-wasm/{Preset.php,preset.json}`,
  `presets/polars/{Preset.php,preset.json}`, `phpstan.neon`

**Tests primero**

`tests/Generador/ElMotorDeclarativoNoViajaEnElArbolBaseTest.php` (completo):

```php
<?php

declare(strict_types=1);

use Generador\Operaciones\CopiarArbol;
use Generador\Operaciones\Exclusiones;
use Generador\Registro\Registro;
use Symfony\Component\Finder\Finder;

require_once __DIR__.'/Nucleo/ayudas.php';

/**
 * El motor declarativo (contrato TypeSpec, compilador, arnés de paridad, paquetes y sus dos
 * workflows) viaja con el preset opcional `motor-declarativo`, nunca con el árbol base: un
 * proyecto que no lo pidió no recibe un compilador sin `npm ci`, ni workflows que no aplican.
 * `schemas/typespec` y `schemas/openapi` son de otros componentes (hefesto-bom y la API
 * headless) y siguen viajando.
 *
 * Los crates de `rust-wasm` y los tests de `polars` incluyen los manifiestos COMPILADOS
 * (`schemas/modulos/*.ui.schema.json`): cada uno se lleva los suyos, sin los `.tsp`.
 */
it('lo que sólo pertenece al motor declarativo no viaja en el árbol base', function (): void {
    $reglas = Exclusiones::delArbolBase();

    foreach ([
        'schemas/core/compilar.mjs',
        'schemas/core/hefesto-ui.tsp',
        'schemas/core/hefesto-ui.mjs',
        'schemas/core/hefesto-ui-v1.schema.json',
        'schemas/modulos/remate_cierre.tsp',
        'schemas/modulos/remate_cierre.ui.schema.json',
        'schemas/test/cli.test.mjs',
        'schemas/package.json',
        'schemas/package-lock.json',
        'schemas/.gitignore',
        'schemas/tsp-output/x.json',
        'tools/compilar-esquemas-ui.mjs',
        'tools/motor-declarativo/paridad.mjs',
        'tools/motor-declarativo/runtime-php.php',
        'tools/motor-declarativo/test/paridad.test.mjs',
        '.github/workflows/esquemas-ui.yml',
        '.github/workflows/motor-declarativo.yml',
    ] as $ruta) {
        expect($reglas->dejaAfuera($ruta))->toBeTrue("{$ruta} es del motor declarativo y viajaría en el árbol base");
    }
});

it('lo que es de otros componentes sigue viajando', function (): void {
    $reglas = Exclusiones::delArbolBase();

    foreach ([
        'schemas/typespec/hefesto-bom.tsp',
        'schemas/typespec/package.json',
        'schemas/typespec/.gitignore',
        'schemas/openapi/headless-v1.json',
        'tools/repos-locales.php',
        'tools/usar-paquete-compartido.php',
        'tools/dev/test-aislado.sh',
        '.github/workflows/ci.yml',
        // Anclados a la raíz: un homónimo más adentro es del proyecto.
        'app/schemas/core/Nota.php',
        'docs/tools/motor-declarativo/nota.md',
        'resources/schemas/modulos/x.json',
    ] as $ruta) {
        expect($reglas->dejaAfuera($ruta))->toBeFalse("{$ruta} no es del motor declarativo y dejó de viajar");
    }
});

it('cada archivo de schemas/ está clasificado: typespec y openapi viajan, el resto es del motor', function (): void {
    $reglas = Exclusiones::delArbolBase();
    $archivos = Finder::create()->files()->in(base_path('schemas'))
        ->ignoreDotFiles(false)->ignoreVCS(true)->exclude(['node_modules', 'tsp-output']);
    $vistos = 0;

    foreach ($archivos as $archivo) {
        $relativa = str_replace('\\', '/', $archivo->getRelativePathname());
        $deOtroComponente = str_starts_with($relativa, 'typespec/') || str_starts_with($relativa, 'openapi/');

        expect($reglas->dejaAfuera('schemas/'.$relativa))->toBe(
            ! $deOtroComponente,
            "schemas/{$relativa}: ".($deOtroComponente ? 'es de otro componente y tiene que viajar' : 'es del motor declarativo y no puede viajar en el árbol base'),
        );
        $vistos++;
    }

    expect($vistos)->toBeGreaterThan(10);
});

it('soloManifiestosCompilados deja pasar los .ui.schema.json de la raíz de la copia y nada más', function (): void {
    $reglas = Exclusiones::soloManifiestosCompilados();

    expect($reglas->dejaAfuera('remate_cierre.ui.schema.json'))->toBeFalse()
        ->and($reglas->dejaAfuera('ficha_comercio.ui.schema.json'))->toBeFalse()
        ->and($reglas->dejaAfuera('remate_cierre.tsp'))->toBeTrue()
        ->and($reglas->dejaAfuera('README.md'))->toBeTrue()
        ->and($reglas->dejaAfuera('node_modules/x/y.ui.schema.json'))->toBeTrue()
        ->and($reglas->dejaAfuera('.gitignore'))->toBeTrue();
});

it('rust-wasm y polars llevan los manifiestos compilados y no los .tsp', function (string $nombre): void {
    $arboles = array_values(array_filter(
        operacionesDelPreset($nombre),
        fn (object $operacion): bool => $operacion instanceof CopiarArbol && $operacion->hacia() === 'schemas/modulos',
    ));

    expect($arboles)->toHaveCount(1, "{$nombre} no copia schemas/modulos")
        ->and($arboles[0]->origen())->toBe(base_path('schemas/modulos'));

    $exclusiones = $arboles[0]->exclusiones();
    foreach (glob(base_path('schemas/modulos/*')) ?: [] as $ruta) {
        $archivo = basename($ruta);
        expect($exclusiones->dejaAfuera($archivo))->toBe(
            ! str_ends_with($archivo, '.ui.schema.json'),
            "{$nombre}: schemas/modulos/{$archivo}",
        );
    }

    $ficha = Registro::desdeDirectorio(base_path('presets'))->ficha($nombre);
    expect(str_contains($ficha->descripcion, 'schemas/modulos'))->toBeTrue("la ficha de {$nombre} no dice que copia los manifiestos de schemas/modulos")
        ->and($ficha->version)->toBe('1.1.0', "{$nombre} cambió lo que copia: su versión sube a 1.1.0");
})->with(['rust-wasm', 'polars']);

it('todo manifiesto que incluyen los tests de core-rs y de data-py existe y viaja con su preset', function (): void {
    $fuentes = Finder::create()->files()
        ->in([base_path('core-rs/crates'), base_path('core-rs/npm'), base_path('data-py/tests')])
        ->exclude(['node_modules', 'target', 'dist', '.venv', '__pycache__'])
        ->name(['*.rs', '*.mjs', '*.py']);
    $nombrados = [];

    foreach ($fuentes as $fuente) {
        preg_match_all('#schemas/modulos/([a-z0-9_]+)\.ui\.schema\.json#', $fuente->getContents(), $coincidencias);
        foreach ($coincidencias[1] as $slug) {
            $nombrados[$slug] = true;
        }
    }

    expect($nombrados)->not->toBeEmpty('ningún test del núcleo nombra un manifiesto: cambió la forma de incluirlos, revisar este candado');
    foreach (array_keys($nombrados) as $slug) {
        expect(is_file(base_path("schemas/modulos/{$slug}.ui.schema.json")))->toBeTrue("falta schemas/modulos/{$slug}.ui.schema.json, que un test del núcleo incluye")
            ->and(Exclusiones::soloManifiestosCompilados()->dejaAfuera("{$slug}.ui.schema.json"))->toBeFalse();
    }
});
```

`tests/Generador/MotorDeclarativoPuntaAPuntaTest.php` (completo en esta tarea; la Tarea 3 le agrega un caso):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Process\ExecutableFinder;
use Symfony\Component\Process\Process;

/**
 * Punta a punta sobre el binario real: qué recibe del motor declarativo un proyecto generado
 * SIN el preset (nada) y CON él (todo, con el lock de Composer sincronizado y el compilador
 * de manifiestos funcionando dentro del proyecto). Grupo «lento»: cada caso copia el scaffold.
 */
beforeEach(function (): void {
    $this->raiz = sys_get_temp_dir().'/motor-e2e-'.bin2hex(random_bytes(4));
    mkdir($this->raiz.'/bin-vacio', 0o755, true);
});

afterEach(function (): void {
    (new Filesystem)->remove($this->raiz);
});

it('un proyecto generado sin el preset no recibe nada del motor declarativo', function (): void {
    // PATH vacío, como ComandoNewTest: sin red y sin herramientas del host.
    $proceso = new Process(
        [PHP_BINARY, base_path('bin/scaffold'), 'new', 'Sin Motor', $this->raiz, '--shared=hefesto', '--port=8925', '--no-up', '--no-git', '--no-assets'],
        base_path(),
        ['PATH' => $this->raiz.'/bin-vacio'],
        null,
        600,
    );
    $proceso->run();
    $destino = $this->raiz.'/sin-motor';

    expect($proceso->getExitCode())->toBe(0, $proceso->getErrorOutput().$proceso->getOutput());

    foreach ([
        'schemas/core', 'schemas/modulos', 'schemas/test', 'schemas/package.json', 'schemas/package-lock.json', 'schemas/.gitignore',
        'tools/compilar-esquemas-ui.mjs', 'tools/motor-declarativo', 'packages',
        '.github/workflows/esquemas-ui.yml', '.github/workflows/motor-declarativo.yml',
    ] as $ruta) {
        expect(file_exists($destino.'/'.$ruta))->toBeFalse("{$ruta} viajó a un proyecto que no pidió el motor declarativo");
    }
    foreach (['schemas/typespec/hefesto-bom.tsp', 'schemas/openapi/headless-v1.json', 'tools/dev/test-aislado.sh', '.github/workflows/ci.yml'] as $ruta) {
        expect(is_file($destino.'/'.$ruta))->toBeTrue("{$ruta} dejó de viajar al proyecto generado");
    }

    $composer = json_decode((string) file_get_contents($destino.'/composer.json'), true, 512, JSON_THROW_ON_ERROR);
    expect($composer['require'])->not->toHaveKey('hefesto/php');
    foreach ($composer['repositories'] as $nombre => $repositorio) {
        expect($repositorio['type'])->not->toBe('path', "el repositorio {$nombre} es de tipo path en un proyecto sin el preset");
    }

    expect(str_contains((string) file_get_contents($destino.'/phpstan.neon'), 'motor-declarativo'))->toBeFalse('phpstan.neon del proyecto silencia un archivo que no viajó')
        ->and(in_array('packages', array_map('trim', file($destino.'/.dockerignore') ?: []), true))->toBeTrue('el .dockerignore del proyecto sin el preset sigue excluyendo packages');
})->group('lento');
```

Cambios en `tests/Generador/PresetsDelNucleoPoliglotaTest.php` (el resto del archivo queda igual):

- En `origenFalsoDelNucleo()`, sumar al arreglo `$archivos`:
  ```php
          // Manifiestos compilados que incluyen los tests de core-rs y de data-py: viajan; el .tsp no.
          'schemas/modulos/remate_cierre.ui.schema.json' => "{}\n",
          'schemas/modulos/remate_cierre.tsp' => "model RemateCierre {}\n",
  ```
- En «los tres presets son opcionales…», la última aserción pasa a
  `->and($ficha->version)->toBe($nombre === 'go-gateway' ? '1.0.0' : '1.1.0', $nombre);`
- En «cada preset copia su directorio…», `$esperados` queda:
  ```php
          'rust-wasm' => ['.github/workflows/core-rs.yml', '.github/workflows/core-wasm.yml', 'config/hashing.php', 'core-rs/.gitignore', 'core-rs/Cargo.toml', 'core-rs/crates/hefesto-chile/src/lib.rs', 'schemas/modulos/remate_cierre.ui.schema.json'],
          'go-gateway' => ['.github/workflows/gateway-go.yml', 'gateway-go/.gitignore', 'gateway-go/cmd/hefesto-gw/main.go', 'gateway-go/go.mod'],
          'polars' => ['.github/workflows/data-py.yml', 'data-py/.gitignore', 'data-py/pyproject.toml', 'data-py/src/hefesto_data/__init__.py', 'schemas/modulos/remate_cierre.ui.schema.json'],
  ```
- En «el catálogo muestra las rutas…», lo esperado de `rust-wasm` queda:
  ```php
          ->toBe(['core-rs/.gitignore', 'core-rs/Cargo.toml', 'core-rs/crates/hefesto-chile/src/lib.rs', 'schemas/modulos/remate_cierre.ui.schema.json', '.github/workflows/core-rs.yml', '.github/workflows/core-wasm.yml', 'config/hashing.php']);
  ```

Cambio en `tests/Generador/LosCandadosDelNucleoNoViajanTest.php:20`:

```php
    $excluidos = ['core-rs', 'core-wasm', 'gateway-go', 'data-py', 'base-images', 'generador', 'esquemas-ui', 'motor-declarativo'];
```

Caso nuevo al final de `tests/Generador/GeneradorNoLlevaPresetsAPhpstanTest.php`:

```php
it('el phpstan.neon generado no conserva el silencio del runtime PHP del motor declarativo', function () {
    // tools/motor-declarativo/runtime-php.php sólo llega con el preset motor-declarativo, y ahí
    // hefesto/php es dependencia del proyecto: las clases se resuelven y el silencio sobra.
    ['proceso' => $proceso, 'directorio' => $directorio] = quitarLoDelGeneradorSobreCopia();

    expect($proceso->isSuccessful())->toBeTrue('quitar-lo-del-generador.php falló: '.$proceso->getErrorOutput().$proceso->getOutput());

    $resultado = (string) file_get_contents($directorio.'/phpstan.neon');

    expect(str_contains($resultado, 'motor-declarativo'))->toBeFalse('phpstan.neon del proyecto nombra tools/motor-declarativo, que no viaja en el árbol base')
        ->and(str_contains($resultado, 'Hefesto\\\\Declarativo'))->toBeFalse()
        ->and($resultado)->toContain('identifier: isset.offset')
        ->and((string) file_get_contents(base_path('phpstan.neon')))->toContain('path: tools/motor-declarativo/runtime-php.php');
});
```

**Contratos de la implementación**

1. `generador/Operaciones/Exclusiones.php`
   - En `delArbolBase()`, inmediatamente después de `['excluir', '/packages'],` y con un comentario que diga que el
     motor declarativo viaja con el preset `motor-declarativo` y que `schemas/typespec` y `schemas/openapi` son de otros
     componentes:
     ```php
     ['excluir', '/schemas/core'],
     ['excluir', '/schemas/modulos'],
     ['excluir', '/schemas/test'],
     ['excluir', '/schemas/package.json'],
     ['excluir', '/schemas/package-lock.json'],
     ['excluir', '/schemas/.gitignore'],
     ['excluir', '/schemas/tsp-output'],
     ['excluir', '/tools/compilar-esquemas-ui.mjs'],
     ['excluir', '/tools/motor-declarativo'],
     ['excluir', '/.github/workflows/esquemas-ui.yml'],
     ['excluir', '/.github/workflows/motor-declarativo.yml'],
     ```
     Lista explícita y anclada, no «todo `schemas/` salvo…»: un directorio futuro de otro componente no puede
     desaparecer en silencio (el test «cada archivo de schemas/ está clasificado» obliga a decidir).
   - Método nuevo, junto a `deArtefactosDeCompilacion()`:
     ```php
     /**
      * Sólo los manifiestos compilados (`*.ui.schema.json`) de la raíz de la copia: lo que
      * incluyen los tests de core-rs y de data-py. Los `.tsp` y cualquier subdirectorio quedan afuera.
      */
     public static function soloManifiestosCompilados(): self
     {
         return new self([['incluir', '*.ui.schema.json'], ['excluir', '*']]);
     }
     ```
2. `presets/rust-wasm/Preset.php`: sumar, justo después del `CopiarArbol` de `core-rs` y antes de los `CopiarArchivo`:
   ```php
   new CopiarArbol(
       origen: $proyecto->herramienta('schemas/modulos'),
       exclusiones: Exclusiones::soloManifiestosCompilados(),
       hacia: 'schemas/modulos',
   ),
   ```
   `presets/polars/Preset.php`: la misma operación, entre el `CopiarArbol` de `data-py` y su `CopiarArchivo`.
3. `presets/rust-wasm/preset.json` y `presets/polars/preset.json`: `"version": "1.1.0"` y una frase más en
   `descripcion` que contenga literalmente `schemas/modulos` (qué copia: los manifiestos compilados `*.ui.schema.json`
   que incluyen sus tests, sin los `.tsp`; el contrato y el compilador viajan con el preset `motor-declarativo`). En
   `polars`, nombrar además `hefesto_crud`. No quitar nada de lo que `DescripcionesDelNucleoRustTest` exige.
4. `phpstan.neon`: envolver el comentario y la entrada de `ignoreErrors` de
   `tools/motor-declarativo/runtime-php.php` (líneas 92-102) con su propio par
   `# >>> sólo-en-el-scaffold (tools/quitar-lo-del-generador.php lo quita del proyecto generado)` /
   `# <<< sólo-en-el-scaffold`, con la misma sangría (8 espacios) que el par que ya hay en `ignoreErrors`. No cambia
   nada para el scaffold: los marcadores son comentarios.

**Verificación**

```bash
bash $S/verificar.sh md-preset 1 --rojo 'vendor/bin/pest tests/Generador/ElMotorDeclarativoNoViajaEnElArbolBaseTest.php tests/Generador/MotorDeclarativoPuntaAPuntaTest.php tests/Generador/GeneradorNoLlevaPresetsAPhpstanTest.php'
# esperado ANTES de implementar: exit=0 del verificador (pest falla: soloManifiestosCompilados no existe, schemas/core viaja, phpstan.neon nombra motor-declarativo)
bash $S/verificar.sh md-preset 1 'vendor/bin/pest tests/Generador/ElMotorDeclarativoNoViajaEnElArbolBaseTest.php tests/Generador/MotorDeclarativoPuntaAPuntaTest.php tests/Generador/PresetsDelNucleoPoliglotaTest.php tests/Generador/LosCandadosDelNucleoNoViajanTest.php tests/Generador/GeneradorNoLlevaPresetsAPhpstanTest.php tests/Generador/DescripcionesDelNucleoRustTest.php tests/Generador/PaqueteDelNucleoNoViajaTest.php tests/Generador/Nucleo/ExclusionesTest.php tests/Generador/Nucleo/ContratosDePresetsTest.php tests/Generador/Nucleo/ResumenTest.php'
# esperado: exit=0, sin fallos ni «risky»
```

**Criterios**

- Un proyecto generado sin opcionales no tiene `schemas/core`, `schemas/modulos`, `schemas/test`,
  `schemas/package*.json`, `tools/compilar-esquemas-ui.mjs`, `tools/motor-declarativo`, `packages/` ni los dos
  workflows; sí tiene `schemas/typespec` y `schemas/openapi`.
- `rust-wasm` y `polars` dejan `schemas/modulos/*.ui.schema.json` (y ningún `.tsp`) en el proyecto.
- No se toca `.dockerignore`, `Dockerfile` ni `composer.json` del scaffold.
- Commit local: `git commit --only -- <rutas de esta tarea>`, mensaje en español con el porqué, sin atribución a IA.

## Tarea 2 — Soporte del generador: `Resumen` y la herramienta que sincroniza el lock

**Archivos**

- Modificar `tests/Generador/Nucleo/ResumenTest.php`, `tests/Generador/Nucleo/ayudas.php`
- Crear `tests/Generador/fixtures/herramientas/composer-falso.php`, `tests/Generador/SincronizarLockComposerTest.php`
- Modificar `generador/Generacion/Resumen.php`
- Crear `tools/sincronizar-lock-composer.php`

**Tests primero**

Caso nuevo al final de `tests/Generador/Nucleo/ResumenTest.php` (sumar `use Generador\Operaciones\FusionarJson;` a
los `use` del archivo):

```php
it('sólo cuenta como paquetes las secciones de dependencias, no repositories ni otras', function () {
    $preset = new class implements Preset
    {
        public function ficha(): Ficha
        {
            return new Ficha('con-repositorio', 'Con repositorio', str_repeat('d', 90), 'opcional', '1.0.0', [], []);
        }

        public function operaciones(Proyecto $proyecto): array
        {
            return [
                new FusionarJson('composer.json', [
                    'repositories' => ['local' => ['type' => 'path', 'url' => 'packages/x']],
                    'require' => ['acme/x' => '@dev'],
                    'config' => ['sort-packages' => true],
                ]),
                new FusionarJson('package.json', ['devDependencies' => ['vitest' => '^3.0'], 'scripts' => ['test' => 'vitest run']]),
            ];
        }
    };

    expect(Resumen::de($preset, base_path())['paquetes'])
        ->toBe(['acme/x @dev (composer.json require)', 'vitest ^3.0 (package.json devDependencies)']);
});
```

Sumar al final de `tests/Generador/Nucleo/ayudas.php` (mismo estilo con guarda que el resto del archivo):

```php
if (! function_exists('binConComposerFalso')) {
    /**
     * Crea en `$dir` un ejecutable `composer` que delega en
     * tests/Generador/fixtures/herramientas/composer-falso.php y devuelve `$dir`, listo para
     * usarse como PATH. Las llamadas quedan en `$dir/llamadas.log`, una línea JSON por llamada.
     * PHP va por ruta absoluta: el PATH de quien lo use puede no tener nada más.
     */
    function binConComposerFalso(string $dir): string
    {
        if (! is_dir($dir)) {
            mkdir($dir, 0o755, true);
        }
        $guion = "#!/bin/sh\n"
            .'COMPOSER_FALSO_LOG='.escapeshellarg($dir.'/llamadas.log')."\n"
            ."export COMPOSER_FALSO_LOG\n"
            .'exec '.escapeshellarg(PHP_BINARY).' '.escapeshellarg(base_path('tests/Generador/fixtures/herramientas/composer-falso.php')).' "$@"'."\n";
        file_put_contents($dir.'/composer', $guion);
        chmod($dir.'/composer', 0o755);

        return $dir;
    }
}

if (! function_exists('llamadasAlComposerFalso')) {
    /** @return list<array{cwd: string, args: list<string>}> */
    function llamadasAlComposerFalso(string $dir): array
    {
        $llamadas = [];
        foreach (is_file($dir.'/llamadas.log') ? (file($dir.'/llamadas.log', FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES) ?: []) : [] as $linea) {
            /** @var array{cwd: string, args: list<string>} $llamada */
            $llamada = json_decode($linea, true, 512, JSON_THROW_ON_ERROR);
            $llamadas[] = $llamada;
        }

        return $llamadas;
    }
}
```

`tests/Generador/fixtures/herramientas/composer-falso.php` (completo):

```php
<?php

declare(strict_types=1);

/**
 * `composer` de mentira para los tests del generador (ver binConComposerFalso() en
 * tests/Generador/Nucleo/ayudas.php). No resuelve nada ni toca la red: anota cómo lo
 * llamaron y deja en composer.lock del directorio actual cada paquete pedido, que es lo
 * único que el generador comprueba después (LocksDeDependencias::composerSinSincronizar).
 *
 * - COMPOSER_FALSO_LOG: archivo donde agrega una línea JSON {"cwd": ..., "args": [...]}.
 * - COMPOSER_FALSO_FALLA=1: simula un composer sin red (stderr + código 2, lock intacto).
 */
$argumentos = array_slice($argv, 1);

$registro = getenv('COMPOSER_FALSO_LOG');
if (is_string($registro) && $registro !== '') {
    file_put_contents($registro, json_encode(['cwd' => getcwd(), 'args' => $argumentos], JSON_UNESCAPED_SLASHES)."\n", FILE_APPEND);
}

if (getenv('COMPOSER_FALSO_FALLA') === '1') {
    fwrite(STDERR, "composer de mentira: sin red de mentira\n");
    exit(2);
}

$ruta = getcwd().'/composer.lock';
$lock = is_file($ruta) ? json_decode((string) file_get_contents($ruta), true) : null;
if (! is_array($lock)) {
    $lock = ['packages' => [], 'packages-dev' => []];
}
$paquetes = is_array($lock['packages'] ?? null) ? array_values($lock['packages']) : [];
$presentes = array_map(fn (mixed $paquete): string => is_array($paquete) && is_string($paquete['name'] ?? null) ? $paquete['name'] : '', $paquetes);

foreach ($argumentos as $argumento) {
    if (preg_match('#^[a-z0-9][a-z0-9._-]*/[a-z0-9][a-z0-9._-]*$#', $argumento) === 1 && ! in_array($argumento, $presentes, true)) {
        $paquetes[] = ['name' => $argumento, 'version' => 'dev-main', 'dist' => ['type' => 'path', 'url' => 'packages/'.basename($argumento)]];
        $presentes[] = $argumento;
    }
}
$lock['packages'] = $paquetes;

file_put_contents($ruta, json_encode($lock, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE)."\n");
echo "Writing lock file\n";
```

`tests/Generador/SincronizarLockComposerTest.php` (completo):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Process\Process;

require_once __DIR__.'/Nucleo/ayudas.php';

/**
 * tools/sincronizar-lock-composer.php deja en composer.lock del proyecto los paquetes que un
 * preset acaba de sumar a composer.json (`composer update <paquetes> --no-install`). Sin eso,
 * `composer install` —el del Dockerfile y el del entrypoint— muere con «Required package is
 * not present in the lock file». Se prueba con un composer de mentira: lo que importa acá es
 * CÓMO se lo llama (sin shell, sin scripts ni plugins del destino) y qué pasa cuando falla.
 */
const PREFIJO_SINCRONIZAR_LOCK = 'sincronizar-lock-';

const ARGUMENTOS_DE_COMPOSER_UPDATE = ['--no-install', '--no-scripts', '--no-plugins', '--no-interaction', '--no-audit', '--no-progress'];

function proyectoParaSincronizarLock(): string
{
    $dir = sys_get_temp_dir().'/'.PREFIJO_SINCRONIZAR_LOCK.bin2hex(random_bytes(4));
    mkdir($dir.'/proyecto', 0o755, true);
    mkdir($dir.'/vacio', 0o755, true);
    file_put_contents($dir.'/proyecto/composer.json', json_encode(['name' => 'prueba/proyecto', 'require' => ['php' => '^8.4', 'hefesto/php' => '@dev']], JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES)."\n");
    file_put_contents($dir.'/proyecto/composer.lock', json_encode(['packages' => [['name' => 'laravel/framework', 'version' => 'v13.0.0']], 'packages-dev' => []], JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES)."\n");

    return $dir;
}

/** @param array<string, string> $entorno */
function correrSincronizarLock(array $entorno, string ...$argumentos): Process
{
    $proceso = new Process([PHP_BINARY, base_path('tools/sincronizar-lock-composer.php'), ...$argumentos], base_path(), $entorno, null, 60);
    $proceso->run();

    return $proceso;
}

/** @return list<string> */
function paquetesDelLock(string $proyecto): array
{
    $lock = json_decode((string) file_get_contents($proyecto.'/composer.lock'), true, 512, JSON_THROW_ON_ERROR);

    return array_column($lock['packages'], 'name');
}

afterEach(function (): void {
    foreach (glob(sys_get_temp_dir().'/'.PREFIJO_SINCRONIZAR_LOCK.'*') ?: [] as $ruta) {
        (new Filesystem)->remove($ruta);
    }
});

it('corre composer update de los paquetes pedidos en el proyecto, sin instalar ni ejecutar código del destino', function (): void {
    $dir = proyectoParaSincronizarLock();
    $bin = binConComposerFalso($dir.'/bin');

    $proceso = correrSincronizarLock(['PATH' => $bin], $dir.'/proyecto', 'hefesto/php', 'acme/otro');

    expect($proceso->getExitCode())->toBe(0, $proceso->getErrorOutput().$proceso->getOutput())
        ->and($proceso->getOutput())->toContain('composer.lock sincronizado: hefesto/php, acme/otro')
        ->and(paquetesDelLock($dir.'/proyecto'))->toBe(['laravel/framework', 'hefesto/php', 'acme/otro']);

    $llamadas = llamadasAlComposerFalso($bin);
    expect($llamadas)->toHaveCount(1)
        ->and($llamadas[0]['args'])->toBe(['update', 'hefesto/php', 'acme/otro', ...ARGUMENTOS_DE_COMPOSER_UPDATE])
        ->and(realpath($llamadas[0]['cwd']))->toBe(realpath($dir.'/proyecto'));
});

it('sin composer en el PATH falla diciendo qué paquete queda fuera del lock', function (): void {
    $dir = proyectoParaSincronizarLock();
    $antes = (string) file_get_contents($dir.'/proyecto/composer.lock');

    $proceso = correrSincronizarLock(['PATH' => $dir.'/vacio'], $dir.'/proyecto', 'hefesto/php');

    expect($proceso->getExitCode())->toBe(1)
        ->and($proceso->getErrorOutput())->toContain('composer no está en el PATH')
        ->and($proceso->getErrorOutput())->toContain('hefesto/php')
        ->and((string) file_get_contents($dir.'/proyecto/composer.lock'))->toBe($antes);
});

it('si composer falla, sale con 1 y muestra su salida y el comando para repetirlo a mano', function (): void {
    $dir = proyectoParaSincronizarLock();
    $bin = binConComposerFalso($dir.'/bin');

    $proceso = correrSincronizarLock(['PATH' => $bin, 'COMPOSER_FALSO_FALLA' => '1'], $dir.'/proyecto', 'hefesto/php');

    expect($proceso->getExitCode())->toBe(1)
        ->and($proceso->getErrorOutput())->toContain('sin red de mentira')
        ->and($proceso->getErrorOutput())->toContain('composer update hefesto/php --no-install')
        ->and(paquetesDelLock($dir.'/proyecto'))->toBe(['laravel/framework']);
});

it('rechaza lo que no es un nombre de paquete antes de llamar a composer', function (string $argumento): void {
    $dir = proyectoParaSincronizarLock();
    $bin = binConComposerFalso($dir.'/bin');

    $proceso = correrSincronizarLock(['PATH' => $bin], $dir.'/proyecto', 'hefesto/php', $argumento);

    expect($proceso->getExitCode())->toBe(1)
        ->and($proceso->getErrorOutput())->toContain('no es un nombre de paquete')
        ->and(llamadasAlComposerFalso($bin))->toBe([], 'composer se ejecutó con un argumento que no era un paquete');
})->with([
    'opción de composer' => ['--working-dir=/tmp'],
    'opción corta' => ['-d'],
    'orden de shell' => ['hefesto/php; touch /tmp/x'],
    'ruta' => ['../otro/paquete'],
    'mayúsculas' => ['Hefesto/PHP'],
    'sin vendor' => ['php'],
]);

it('sin proyecto, sin paquetes o sin composer.json explica el uso y sale con 1', function (): void {
    $dir = proyectoParaSincronizarLock();
    $bin = binConComposerFalso($dir.'/bin');

    $sinArgumentos = correrSincronizarLock(['PATH' => $bin]);
    $sinPaquetes = correrSincronizarLock(['PATH' => $bin], $dir.'/proyecto');
    $sinComposerJson = correrSincronizarLock(['PATH' => $bin], $dir.'/vacio', 'hefesto/php');

    expect($sinArgumentos->getExitCode())->toBe(1)
        ->and($sinArgumentos->getErrorOutput())->toContain('Uso: php tools/sincronizar-lock-composer.php')
        ->and($sinPaquetes->getExitCode())->toBe(1)
        ->and($sinPaquetes->getErrorOutput())->toContain('Uso: php tools/sincronizar-lock-composer.php')
        ->and($sinComposerJson->getExitCode())->toBe(1)
        ->and($sinComposerJson->getErrorOutput())->toContain('composer.json')
        ->and(llamadasAlComposerFalso($bin))->toBe([]);
});

it('no arma la orden como cadena de shell', function (): void {
    $fuente = (string) file_get_contents(base_path('tools/sincronizar-lock-composer.php'));

    expect(preg_match('/\b(exec|shell_exec|passthru|system|popen|proc_open)\s*\(/', $fuente))->toBe(0, 'la herramienta no lanza procesos con funciones nativas: usa Symfony\\Component\\Process\\Process con el comando en arreglo')
        ->and(str_contains($fuente, 'use Symfony\\Component\\Process\\Process;'))->toBeTrue()
        ->and(str_contains($fuente, "vendor/autoload.php"))->toBeTrue();
});
```

**Contratos de la implementación**

1. `generador/Generacion/Resumen.php`, `paquetesDe()`: sólo las secciones `require` y `require-dev` (→
   `composer.json`) y `dependencies` y `devDependencies` (→ `package.json`) producen líneas; cualquier otra sección
   (`repositories`, `config`, `scripts`…) se ignora. Un valor que no sea cadena tampoco produce línea. El formato de
   la línea no cambia: `"{paquete} {constraint} ({archivo} {sección})"`.
2. `tools/sincronizar-lock-composer.php` — PHP suelto que solo carga el `vendor/autoload.php` del scaffold para usar `Symfony\Process` (re-plan v2),
   `declare(strict_types=1)`, cabecera en español que explique para qué existe. PHPStan nivel 8 lo analiza (`tools`
   está en `paths`).
   - Uso: `php tools/sincronizar-lock-composer.php <proyecto> <vendor/paquete> [<vendor/paquete>…]`
   - Orden de las comprobaciones, cada una con mensaje por STDERR y `exit(1)`:
     1. Falta el proyecto o no hay ningún paquete → mensaje que empieza con
        `Uso: php tools/sincronizar-lock-composer.php <proyecto> <vendor/paquete> [<vendor/paquete>…]`.
     2. `<proyecto>` no es un directorio con `composer.json` → mensaje que nombra `composer.json` y la ruta.
     3. Algún paquete no casa con
        `#^[a-z0-9]([_.-]?[a-z0-9]+)*/[a-z0-9](([_.]|-{1,2})?[a-z0-9]+)*$#` → `«<arg>» no es un nombre de paquete
        (vendor/paquete en minúsculas).` Composer NO se ejecuta. Es lo que impide colar una opción (`--working-dir=…`).
     4. No hay un `composer` ejecutable en ningún directorio del `PATH` (recorrer `getenv('PATH')` con
        `PATH_SEPARATOR` e `is_executable`) → `composer no está en el PATH: composer.lock quedaría sin <paquetes
        separados por «, »> y «composer install» fallaría. Instalá Composer y volvé a correr: <comando>`.
   - Ejecución (re-plan v2): `Symfony\Component\Process\Process` con el comando como **arreglo** (sin shell) y `cwd` = el proyecto:
     `['composer', 'update', ...$paquetes, '--no-install', '--no-scripts', '--no-plugins', '--no-interaction', '--no-audit', '--no-progress']`.
     Hereda el entorno (`COMPOSER_HOME`, `COMPOSER_CACHE_DIR`, credenciales). Prohibido `exec`, `shell_exec`,
     `system`, `passthru`, `popen` y las comillas invertidas. `--no-plugins` va siempre: el `composer.json` del
     destino llega por argumento y resolver su lock no puede implicar ejecutar su código.
   - Si Composer sale ≠ 0: por STDERR, un encabezado con el comando completo tal como se lanzó
     (`composer update hefesto/php --no-install --no-scripts …`), las últimas 40 líneas de su salida (stdout y stderr)
     y `exit(1)`. Nunca imprimir variables de entorno ni el contenido de `auth.json`.
   - Si sale 0: por STDOUT `   composer.lock sincronizado: <paquetes separados por «, »>` y `exit(0)`.

**Verificación**

```bash
bash $S/verificar.sh md-preset 2 --rojo 'vendor/bin/pest tests/Generador/SincronizarLockComposerTest.php tests/Generador/Nucleo/ResumenTest.php'
# esperado ANTES de implementar: exit=0 del verificador (no existe la herramienta; Resumen cuenta «local» como paquete)
bash $S/verificar.sh md-preset 2 'vendor/bin/pest tests/Generador/SincronizarLockComposerTest.php tests/Generador/Nucleo/ResumenTest.php tests/Generador/Nucleo/CatalogoTest.php tests/Generador/LosTestsQueEjecutanHerramientasTest.php'
# esperado: exit=0
bash $S/verificar.sh md-preset 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
# esperado: exit=0, «[OK] No errors»
```

**Criterios**

- La herramienta nunca arma una cadena de shell y nunca corre scripts ni plugins del destino.
- Sin Composer o con Composer fallando, sale 1 con un mensaje que permite repetir el comando a mano.
- `Resumen` no emite avisos de PHP con una sección `repositories`.
- Commit local con `git commit --only -- <rutas de esta tarea>`.

## Tarea 3 — El preset `motor-declarativo`

**Archivos**

- Crear `tests/Generador/PresetMotorDeclarativoTest.php`
- Modificar `tests/Generador/MotorDeclarativoPuntaAPuntaTest.php`, `tests/Generador/Nucleo/PresetsRealesTest.php`
- Crear `presets/motor-declarativo/preset.json`, `presets/motor-declarativo/Preset.php`

No se crea `presets/motor-declarativo/archivos/`: todo lo que el preset entrega se copia de la fuente única del
scaffold (`schemas/`, `tools/`, `packages/`, `.github/workflows/`). Duplicarlo en `archivos/` crearía una segunda
copia que derivaría, y git no versiona un directorio vacío.

**Tests primero**

`tests/Generador/PresetMotorDeclarativoTest.php` (completo):

```php
<?php

declare(strict_types=1);

use Generador\Generacion\Meta;
use Generador\Generacion\Planificador;
use Generador\Generacion\Resumen;
use Generador\Manifiesto\Entidad;
use Generador\Manifiesto\ErrorDeManifiesto;
use Generador\Manifiesto\Manifiesto;
use Generador\Operaciones\CopiarArbol;
use Generador\Operaciones\CopiarArchivo;
use Generador\Operaciones\EjecutarHerramienta;
use Generador\Operaciones\ErrorDeOperacion;
use Generador\Operaciones\Exclusiones;
use Generador\Operaciones\FusionarJson;
use Generador\Operaciones\LocksDeDependencias;
use Generador\Operaciones\Operacion;
use Generador\Operaciones\ParchearPorAncla;
use Generador\Operaciones\Proyecto;
use Generador\Operaciones\ReemplazarTexto;
use Generador\Registro\Preset;
use Generador\Registro\Registro;
use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Finder\Finder;
use Symfony\Component\Process\ExecutableFinder;
use Symfony\Component\Process\Process;

require_once __DIR__.'/Nucleo/ayudas.php';

/**
 * El preset opcional `motor-declarativo` es la única vía por la que un proyecto generado
 * recibe el motor: contrato y compilador (schemas/, tools/compilar-esquemas-ui.mjs), arnés de
 * paridad (tools/motor-declarativo/), los tres paquetes (packages/hefesto-php, -astro-ui,
 * -mobile-ui) y sus dos workflows; además cablea `hefesto/php` en el composer.json DEL
 * PROYECTO como repositorio `path`, abre el paso de packages/hefesto-php a la imagen y deja
 * composer.lock sincronizado. Se prueba sobre un destino mínimo con los archivos reales que
 * toca (composer.json, composer.lock, .dockerignore, Dockerfile) y un composer de mentira.
 */
const PREFIJO_MOTOR = 'motor-declarativo-';

const REPOSITORIO_PATH_DEL_MOTOR = ['type' => 'path', 'url' => 'packages/hefesto-php', 'options' => ['symlink' => false]];

function presetDelMotor(): Preset
{
    return Registro::desdeDirectorio(base_path('presets'))->preset('motor-declarativo');
}

/** Destino mínimo: sólo lo que el preset parchea, copiado del scaffold real. */
function proyectoParaElMotor(): Proyecto
{
    $destino = sys_get_temp_dir().'/'.PREFIJO_MOTOR.'destino-'.bin2hex(random_bytes(4));
    mkdir($destino, 0o755, true);
    foreach (['composer.json', 'composer.lock', '.dockerignore', 'Dockerfile'] as $archivo) {
        copy(base_path($archivo), $destino.'/'.$archivo);
    }

    return new Proyecto(origen: base_path(), destino: $destino, nombre: 'Motor', slug: 'motor', entidad: Entidad::Hefesto, puertoApp: 8001, puertoDb: 8002);
}

function binDelMotor(bool $conComposer = true): string
{
    $dir = sys_get_temp_dir().'/'.PREFIJO_MOTOR.'bin-'.bin2hex(random_bytes(4));
    mkdir($dir, 0o755, true);

    return $conComposer ? binConComposerFalso($dir) : $dir;
}

/** Corre `$fn` con `$path` como PATH del proceso: EjecutarHerramienta hereda el entorno. */
function conPathDelMotor(string $path, callable $fn): mixed
{
    $antes = (string) getenv('PATH');
    putenv('PATH='.$path);
    $_SERVER['PATH'] = $_ENV['PATH'] = $path;
    try {
        return $fn();
    } finally {
        putenv('PATH='.$antes);
        $_SERVER['PATH'] = $_ENV['PATH'] = $antes;
    }
}

/** Aplica y verifica cada operación en orden, como Ejecutor::ejecutar(), con un composer de mentira. */
function aplicarElMotor(Proyecto $proyecto, ?string $bin = null): void
{
    conPathDelMotor($bin ?? binDelMotor(), function () use ($proyecto): void {
        foreach (presetDelMotor()->operaciones($proyecto) as $operacion) {
            $operacion->aplicar($proyecto);
            $operacion->verificar($proyecto);
        }
    });
}

function huellaDelProyectoDelMotor(string $directorio): string
{
    $huella = hash_init('sha256');
    foreach (Finder::create()->files()->in($directorio)->ignoreDotFiles(false)->ignoreVCS(true)->sortByName() as $archivo) {
        hash_update($huella, $archivo->getRelativePathname()."\0".$archivo->getContents()."\0");
    }

    return hash_final($huella);
}

/** @return list<CopiarArbol> */
function arbolesDelMotor(): array
{
    return array_values(array_filter(operacionesDelPreset('motor-declarativo'), fn (Operacion $operacion): bool => $operacion instanceof CopiarArbol));
}

function arbolDelMotorHacia(string $hacia): CopiarArbol
{
    foreach (arbolesDelMotor() as $arbol) {
        if ($arbol->hacia() === $hacia) {
            return $arbol;
        }
    }

    throw new RuntimeException("El preset motor-declarativo no copia ningún árbol a {$hacia}.");
}

afterEach(function (): void {
    foreach (glob(sys_get_temp_dir().'/'.PREFIJO_MOTOR.'*') ?: [] as $ruta) {
        (new Filesystem)->remove($ruta);
    }
});

it('la ficha lo declara opcional, sobre rust-wasm y polars, y cuenta lo que trae', function (): void {
    $ficha = presetDelMotor()->ficha();

    expect($ficha->tipo)->toBe('opcional')
        ->and($ficha->requiere)->toBe(['rust-wasm', 'polars'])
        ->and($ficha->incompatibleCon)->toBe([])
        ->and($ficha->version)->toBe('1.0.0')
        // Envuelve tools/sincronizar-lock-composer.php: lo exige ContratosDePresetsTest.
        ->and($ficha->idempotente)->toBeFalse();

    foreach ([
        'schemas/', 'tools/compilar-esquemas-ui.mjs', 'tools/motor-declarativo', 'packages/hefesto-php', 'packages/hefesto-astro-ui', 'packages/hefesto-mobile-ui',
        'esquemas-ui.yml', 'motor-declarativo.yml', 'hefesto/php', 'composer.lock', '.dockerignore', 'Dockerfile', 'rust-wasm', 'polars', 'composer', 'npm ci --prefix schemas',
    ] as $esperado) {
        expect(str_contains($ficha->descripcion, $esperado))->toBeTrue("la ficha de motor-declarativo no menciona {$esperado}");
    }
});

it('sus operaciones son, en este orden: copiar, cablear composer, abrir el paso a la imagen y sincronizar el lock', function (): void {
    $operaciones = operacionesDelPreset('motor-declarativo');

    expect(array_map(fn (Operacion $operacion): string => $operacion::class, $operaciones))->toBe([
        CopiarArbol::class,
        CopiarArchivo::class,
        CopiarArbol::class,
        CopiarArbol::class,
        CopiarArbol::class,
        CopiarArbol::class,
        CopiarArchivo::class,
        CopiarArchivo::class,
        FusionarJson::class,
        ReemplazarTexto::class,
        ParchearPorAncla::class,
        EjecutarHerramienta::class,
    ]);

    expect(array_map(fn (CopiarArbol $arbol): array => [$arbol->origen(), $arbol->hacia()], arbolesDelMotor()))->toBe([
        [base_path('schemas'), 'schemas'],
        [base_path('tools/motor-declarativo'), 'tools/motor-declarativo'],
        [base_path('packages/hefesto-php'), 'packages/hefesto-php'],
        [base_path('packages/hefesto-astro-ui'), 'packages/hefesto-astro-ui'],
        [base_path('packages/hefesto-mobile-ui'), 'packages/hefesto-mobile-ui'],
    ]);

    $archivos = array_values(array_filter($operaciones, fn (Operacion $operacion): bool => $operacion instanceof CopiarArchivo));
    expect(array_map(fn (CopiarArchivo $archivo): string => $archivo->relativa(), $archivos))
        ->toBe(['tools/compilar-esquemas-ui.mjs', '.github/workflows/esquemas-ui.yml', '.github/workflows/motor-declarativo.yml']);

    $fusion = $operaciones[8];
    $herramienta = $operaciones[11];
    assert($fusion instanceof FusionarJson && $herramienta instanceof EjecutarHerramienta);
    expect($fusion->secciones())->toBe(['repositories' => ['hefesto-php' => REPOSITORIO_PATH_DEL_MOTOR], 'require' => ['hefesto/php' => '@dev']])
        ->and($fusion->describir())->toContain('composer.json')
        ->and($operaciones[9]->describir())->toContain('.dockerignore')
        ->and($operaciones[10]->describir())->toContain('Dockerfile')
        ->and($herramienta->script())->toBe('tools/sincronizar-lock-composer.php')
        ->and($herramienta->argumentos())->toBe(['{destino}', 'hefesto/php']);
});

it('ningún árbol se lleva dependencias instaladas ni artefactos de compilación, y sí toda la fuente', function (): void {
    $casos = [
        'schemas' => [
            'afuera' => ['node_modules/x/index.js', 'tsp-output/x.json', 'typespec/hefesto-bom.tsp', 'openapi/headless-v1.json'],
            'viaja' => ['core/compilar.mjs', 'core/hefesto-ui.tsp', 'core/hefesto-ui-v1.schema.json', 'modulos/remate_cierre.tsp', 'modulos/remate_cierre.ui.schema.json', 'test/cli.test.mjs', 'package.json', 'package-lock.json', '.gitignore'],
        ],
        'tools/motor-declarativo' => [
            'afuera' => ['node_modules/x/index.js'],
            'viaja' => ['paridad.mjs', 'runtime-php.php', 'test/paridad.test.mjs'],
        ],
        'packages/hefesto-php' => [
            'afuera' => ['vendor/autoload.php', 'vendor/bin/pest', 'composer.lock', 'node_modules/x/index.js'],
            'viaja' => ['composer.json', 'phpstan.neon', '.gitignore', 'README.md', 'config/nucleo.php', 'src/Declarativo/Manifest.php', 'tests/Pest.php', 'src/Support/vendor/Nota.php'],
        ],
        'packages/hefesto-astro-ui' => [
            'afuera' => ['node_modules/x/index.js', 'dist/index.js'],
            'viaja' => ['package.json', 'package-lock.json', 'tsconfig.json', 'src/index.ts', 'test/fixtures.ts', '.gitignore', 'src/dist/nota.ts'],
        ],
        'packages/hefesto-mobile-ui' => [
            'afuera' => ['node_modules/x/index.js', 'dist/index.js'],
            'viaja' => ['package.json', 'package-lock.json', 'tsconfig.json', 'src/index.ts', 'tests/helpers.ts', '.gitignore'],
        ],
    ];

    foreach ($casos as $hacia => $rutas) {
        $exclusiones = arbolDelMotorHacia($hacia)->exclusiones();
        foreach ($rutas['afuera'] as $ruta) {
            expect($exclusiones->dejaAfuera($ruta))->toBeTrue("{$hacia}: se llevaría {$ruta}");
        }
        foreach ($rutas['viaja'] as $ruta) {
            expect($exclusiones->dejaAfuera($ruta))->toBeFalse("{$hacia}: dejaría afuera {$ruta}");
        }
    }
});

it('lo que el preset lleva no viaja en el árbol base, y lo que copia suelto existe en el scaffold', function (): void {
    $resumen = Resumen::de(presetDelMotor(), base_path());
    $base = Exclusiones::delArbolBase();

    expect(count($resumen['archivos']))->toBeGreaterThan(100);
    foreach ($resumen['archivos'] as $ruta) {
        expect($base->dejaAfuera($ruta))->toBeTrue("{$ruta} lo lleva el preset y ADEMÁS viaja en el árbol base");
    }
    foreach (operacionesDelPreset('motor-declarativo') as $operacion) {
        if ($operacion instanceof CopiarArchivo) {
            expect(is_file(base_path($operacion->relativa())))->toBeTrue($operacion->relativa().' no existe en el scaffold');
        }
    }

    expect($resumen['paquetes'])->toBe(['hefesto/php @dev (composer.json require)'])
        ->and($resumen['herramientas'])->toHaveCount(1)
        ->and($resumen['herramientas'][0])->toContain('tools/sincronizar-lock-composer.php');
});

it('aplicado sobre un proyecto deja el motor completo y nada instalado', function (): void {
    $proyecto = proyectoParaElMotor();
    aplicarElMotor($proyecto);

    foreach ([
        'schemas/core/compilar.mjs', 'schemas/core/hefesto-ui.tsp', 'schemas/core/hefesto-ui.mjs', 'schemas/core/hefesto-ui-v1.schema.json',
        'schemas/package.json', 'schemas/package-lock.json', 'schemas/.gitignore',
        'schemas/test/cli.test.mjs', 'schemas/test/diagnosticos.test.mjs', 'schemas/test/dorados.test.mjs', 'schemas/test/esquema.test.mjs',
        'schemas/modulos/remate_cierre.tsp', 'schemas/modulos/remate_cierre.ui.schema.json',
        'schemas/modulos/onboarding_hogar.tsp', 'schemas/modulos/onboarding_hogar.ui.schema.json',
        'schemas/modulos/ficha_comercio.tsp', 'schemas/modulos/ficha_comercio.ui.schema.json',
        'tools/compilar-esquemas-ui.mjs', 'tools/motor-declarativo/paridad.mjs', 'tools/motor-declarativo/runtime-php.php', 'tools/motor-declarativo/test/paridad.test.mjs',
        'packages/hefesto-php/composer.json', 'packages/hefesto-php/src/Declarativo/Manifest.php', 'packages/hefesto-php/.gitignore',
        'packages/hefesto-astro-ui/package.json', 'packages/hefesto-astro-ui/package-lock.json', 'packages/hefesto-astro-ui/src/index.ts',
        'packages/hefesto-mobile-ui/package.json', 'packages/hefesto-mobile-ui/package-lock.json',
        '.github/workflows/esquemas-ui.yml', '.github/workflows/motor-declarativo.yml',
    ] as $archivo) {
        expect(is_file($proyecto->ruta($archivo)))->toBeTrue("falta {$archivo}");
    }
    // El contrato de hefesto-bom y el OpenAPI son del árbol base: el preset no los pisa.
    foreach (['schemas/typespec', 'schemas/openapi', 'schemas/node_modules', 'schemas/tsp-output', 'packages/hefesto-php/vendor', 'packages/hefesto-php/composer.lock', 'packages/hefesto-astro-ui/node_modules', 'packages/hefesto-astro-ui/dist', 'packages/hefesto-mobile-ui/node_modules', 'packages/hefesto-mobile-ui/dist'] as $ruta) {
        expect(file_exists($proyecto->ruta($ruta)))->toBeFalse("{$ruta} no tenía que copiarse");
    }
    // Los manifiestos llegan byte a byte: el sello SHA-256 no admite otra cosa.
    foreach (['remate_cierre', 'onboarding_hogar', 'ficha_comercio'] as $slug) {
        expect(hash_file('sha256', $proyecto->ruta("schemas/modulos/{$slug}.ui.schema.json")))->toBe(hash_file('sha256', base_path("schemas/modulos/{$slug}.ui.schema.json")));
    }
});

it('cablea hefesto/php en el composer.json del proyecto sin reordenar lo que había, y el lock lo trae', function (): void {
    $proyecto = proyectoParaElMotor();
    $antes = json_decode((string) file_get_contents($proyecto->ruta('composer.json')), true, 512, JSON_THROW_ON_ERROR);
    $bin = binDelMotor();
    aplicarElMotor($proyecto, $bin);
    $despues = json_decode((string) file_get_contents($proyecto->ruta('composer.json')), true, 512, JSON_THROW_ON_ERROR);

    expect($despues['require']['hefesto/php'])->toBe('@dev')
        ->and($despues['repositories']['hefesto-php'])->toBe(REPOSITORIO_PATH_DEL_MOTOR)
        // Lo nuevo va al final de su sección; lo que estaba conserva lugar y valor.
        ->and(array_keys($despues['require']))->toBe([...array_keys($antes['require']), 'hefesto/php'])
        ->and(array_keys($despues['repositories']))->toBe([...array_keys($antes['repositories']), 'hefesto-php'])
        ->and(array_diff_key($despues['require'], ['hefesto/php' => true]))->toBe($antes['require'])
        ->and(array_diff_key($despues, ['require' => true, 'repositories' => true]))->toBe(array_diff_key($antes, ['require' => true, 'repositories' => true]))
        ->and(LocksDeDependencias::composerSinSincronizar($proyecto->destino, ['hefesto/php']))->toBe([]);

    $llamadas = llamadasAlComposerFalso($bin);
    expect($llamadas)->toHaveCount(1)
        ->and(array_slice($llamadas[0]['args'], 0, 3))->toBe(['update', 'hefesto/php', '--no-install'])
        ->and(realpath($llamadas[0]['cwd']))->toBe(realpath($proyecto->destino));
});

it('el composer.json resultante pasa composer validate', function (): void {
    $proyecto = proyectoParaElMotor();
    aplicarElMotor($proyecto);

    // --no-check-lock: acá el lock lo escribió el composer de mentira; el lock real lo cobra el caso lento.
    $validar = new Process(
        [(string) (new ExecutableFinder)->find('composer'), 'validate', '--no-check-publish', '--no-check-lock', '--no-interaction', '--no-plugins'],
        $proyecto->destino,
        ['COMPOSER_HOME' => $proyecto->destino.'/.composer-de-prueba'],
        null,
        120,
    );
    $validar->run();

    expect($validar->getExitCode())->toBe(0, $validar->getErrorOutput().$validar->getOutput());
})->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('composer') === null ? 'composer' : null), 'composer no está en el PATH');

it('abre el paso de packages/hefesto-php a la imagen sin soltar el resto de packages/', function (): void {
    $proyecto = proyectoParaElMotor();
    aplicarElMotor($proyecto);

    $lineas = array_map('trim', file($proyecto->ruta('.dockerignore')) ?: []);
    $excluye = array_search('packages/*', $lineas, true);
    expect($excluye)->not->toBeFalse('el .dockerignore del proyecto dejó de excluir el resto de packages/')
        ->and($lineas[(int) $excluye + 1] ?? null)->toBe('!packages/hefesto-php')
        ->and(in_array('packages', $lineas, true))->toBeFalse('sigue la línea «packages»: el path de hefesto/php no entra al contexto del build');
    foreach (['core-rs', 'gateway-go', 'data-py', 'node_modules', 'auth.json', '.env'] as $linea) {
        expect(in_array($linea, $lineas, true))->toBeTrue("el .dockerignore del proyecto perdió «{$linea}»");
    }

    // El path tiene que existir ANTES del `composer install --no-dev` de la etapa vendor,
    // que corre sólo con composer.json y composer.lock copiados.
    $dockerfile = (string) file_get_contents($proyecto->ruta('Dockerfile'));
    $manifiestos = strpos($dockerfile, "COPY composer.json composer.lock ./\n");
    $paquete = strpos($dockerfile, "COPY packages/hefesto-php packages/hefesto-php\n");
    $instalar = strpos($dockerfile, 'composer install --no-dev');
    expect(substr_count($dockerfile, 'COPY packages/hefesto-php packages/hefesto-php'))->toBe(1)
        ->and($manifiestos)->not->toBeFalse()
        ->and($paquete)->not->toBeFalse()
        ->and($instalar)->not->toBeFalse()
        ->and($paquete)->toBeGreaterThan((int) $manifiestos)
        ->and($paquete)->toBeLessThan((int) $instalar);
});

it('no toca el composer.json, el .dockerignore ni el Dockerfile del scaffold', function (): void {
    $huellas = fn (): array => array_map(fn (string $archivo): string => (string) hash_file('sha256', base_path($archivo)), ['composer.json', 'composer.lock', '.dockerignore', 'Dockerfile']);
    $antes = $huellas();

    aplicarElMotor(proyectoParaElMotor());

    expect($huellas())->toBe($antes);
});

it('aplicarlo dos veces deja el proyecto igual', function (): void {
    $proyecto = proyectoParaElMotor();
    $bin = binDelMotor();
    aplicarElMotor($proyecto, $bin);
    $primera = huellaDelProyectoDelMotor($proyecto->destino);

    aplicarElMotor($proyecto, $bin);

    expect(huellaDelProyectoDelMotor($proyecto->destino))->toBe($primera, 'aplicar motor-declarativo por segunda vez cambió el proyecto');
});

it('sin composer en el PATH la generación falla en vez de entregar un lock desfasado', function (): void {
    $proyecto = proyectoParaElMotor();

    expect(fn () => aplicarElMotor($proyecto, binDelMotor(conComposer: false)))
        ->toThrow(ErrorDeOperacion::class, 'composer no está en el PATH');
});

it('la comprobación de la herramienta exige hefesto/php en composer.lock', function (): void {
    $proyecto = proyectoParaElMotor();
    $operaciones = presetDelMotor()->operaciones($proyecto);
    $herramienta = end($operaciones);
    assert($herramienta instanceof EjecutarHerramienta);

    // Sin aplicar nada: el lock copiado del scaffold no trae hefesto/php.
    expect(fn () => $herramienta->verificar($proyecto))->toThrow(ErrorDeOperacion::class, 'hefesto/php');

    $lock = json_decode((string) file_get_contents($proyecto->ruta('composer.lock')), true, 512, JSON_THROW_ON_ERROR);
    $lock['packages'][] = ['name' => 'hefesto/php', 'version' => 'dev-main'];
    file_put_contents($proyecto->ruta('composer.lock'), json_encode($lock, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES)."\n");

    expect(fn () => $herramienta->verificar($proyecto))->not->toThrow(ErrorDeOperacion::class);
});

it('el manifiesto lo rechaza sin rust-wasm y polars, y el plan lo ordena después de ellos', function (): void {
    $registro = Registro::desdeDirectorio(base_path('presets'));
    $base = ['esquema' => 1, 'nombre' => 'Motor', 'entidad' => 'hefesto', 'puertos' => ['app' => 8001]];

    try {
        Manifiesto::desdeArray($base + ['opcionales' => ['motor-declarativo']])->validarContra($registro);
        $errores = [];
    } catch (ErrorDeManifiesto $e) {
        $errores = $e->errores();
    }
    expect(implode("\n", $errores))->toContain('Falta «rust-wasm»')
        ->and(implode("\n", $errores))->toContain('Falta «polars»');

    // Declarado al revés a propósito: el orden lo pone `requiere`, no quien escribe el manifiesto.
    $manifiesto = Manifiesto::desdeArray($base + ['opcionales' => ['motor-declarativo', 'polars', 'rust-wasm']]);
    $manifiesto->validarContra($registro);
    $pasos = (new Planificador($registro))->planificar($manifiesto, proyectoFicticioDelScaffold());
    $orden = array_values(array_unique(array_map(fn ($paso): string => $paso->preset, $pasos)));

    expect(array_slice($orden, -3))->toBe(['rust-wasm', 'polars', 'motor-declarativo']);
});

it('scaffold add motor-declarativo exige rust-wasm y polars, y con ellos lo aplica y lo anota', function (): void {
    $git = (string) (new ExecutableFinder)->find('git');
    $registro = Registro::desdeDirectorio(base_path('presets'));
    $entorno = ['PATH' => binDelMotor().PATH_SEPARATOR.dirname($git)];
    $preparar = function (array $opcionales) use ($git, $registro): Proyecto {
        $proyecto = proyectoParaElMotor();
        Meta::escribir($proyecto, Manifiesto::desdeArray(['esquema' => 1, 'nombre' => 'Motor', 'entidad' => 'hefesto', 'opcionales' => $opcionales, 'puertos' => ['app' => 8001]]), $registro);
        foreach ([['init', '-q'], ['add', '-A'], ['commit', '-qm', 'inicial']] as $orden) {
            (new Process([$git, '-c', 'user.name=Prueba', '-c', 'user.email=prueba@example.com', '-C', $proyecto->destino, ...$orden]))->mustRun();
        }

        return $proyecto;
    };
    $add = function (Proyecto $proyecto) use ($entorno): Process {
        $proceso = new Process([PHP_BINARY, base_path('bin/scaffold'), 'add', 'motor-declarativo', '--proyecto='.$proyecto->destino], base_path(), $entorno, null, 300);
        $proceso->run();

        return $proceso;
    };

    $sinNucleo = $preparar([]);
    $rechazo = $add($sinNucleo);
    expect($rechazo->getExitCode())->toBe(1)
        ->and($rechazo->getErrorOutput())->toContain('requiere «rust-wasm»')
        ->and($rechazo->getErrorOutput())->toContain('requiere «polars»')
        ->and(is_dir($sinNucleo->ruta('schemas')))->toBeFalse('add copió archivos pese a rechazar el preset');

    $conNucleo = $preparar(['rust-wasm', 'polars']);
    $aplicado = $add($conNucleo);
    expect($aplicado->getExitCode())->toBe(0, $aplicado->getErrorOutput().$aplicado->getOutput())
        ->and(is_file($conNucleo->ruta('tools/compilar-esquemas-ui.mjs')))->toBeTrue()
        ->and(is_file($conNucleo->ruta('packages/hefesto-php/composer.json')))->toBeTrue()
        ->and(array_keys(Meta::leer($conNucleo->destino)['opcionales']))->toBe(['rust-wasm', 'polars', 'motor-declarativo'])
        ->and(Meta::leer($conNucleo->destino)['opcionales']['motor-declarativo'])->toBe('1.0.0')
        ->and(json_decode((string) file_get_contents($conNucleo->ruta(Meta::MANIFIESTO)), true)['opcionales'])->toBe(['rust-wasm', 'polars', 'motor-declarativo'])
        ->and(LocksDeDependencias::composerSinSincronizar($conNucleo->destino, ['hefesto/php']))->toBe([]);
})->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('git') === null ? 'git' : null), 'add exige git');
```

Caso nuevo al final de `tests/Generador/MotorDeclarativoPuntaAPuntaTest.php`:

```php
it('genera un proyecto con el motor declarativo: lock sincronizado, composer válido y manifiestos verificados', function (): void {
    // Con composer, node y npm REALES: el preset sincroniza composer.lock con `composer update
    // hefesto/php --no-install` (lee packagist y los repositorios vcs privados del scaffold) y
    // el compilador necesita `npm ci --prefix schemas`. Si el entorno no puede (faltan las
    // herramientas, la red o las credenciales) se salta diciendo por qué: es del entorno.
    $buscador = new ExecutableFinder;
    $herramientas = ['composer' => $buscador->find('composer'), 'node' => $buscador->find('node'), 'npm' => $buscador->find('npm')];
    foreach ($herramientas as $nombre => $ruta) {
        if ($ruta === null) {
            $this->markTestSkipped("{$nombre} no está en el PATH: el preset motor-declarativo necesita composer, node y npm reales.");
        }
    }
    mkdir($this->raiz.'/sonda', 0o755, true);
    $delScaffold = json_decode((string) file_get_contents(base_path('composer.json')), true, 512, JSON_THROW_ON_ERROR);
    file_put_contents($this->raiz.'/sonda/composer.json', json_encode(['repositories' => $delScaffold['repositories'] ?? []], JSON_UNESCAPED_SLASHES));
    $caches = ['npm_config_cache' => $this->raiz.'/cache-npm', 'COMPOSER_CACHE_DIR' => $this->raiz.'/cache-composer'];
    $sondas = [
        'el registro de npm' => [(string) $herramientas['npm'], 'ping'],
        'packagist y los repositorios vcs del scaffold' => [(string) $herramientas['composer'], 'show', '--all', '--no-interaction', '--no-plugins', 'laravel/framework'],
    ];
    foreach ($sondas as $aQue => $sonda) {
        $probe = new Process($sonda, $this->raiz.'/sonda', $caches, null, 300);
        $probe->run();
        if (! $probe->isSuccessful()) {
            $this->markTestSkipped("Este entorno no puede leer {$aQue}: sin red, sin git o sin credenciales no hay lock que sincronizar. ".trim(substr($probe->getErrorOutput(), 0, 400)));
        }
    }
    $enElPath = array_filter([...array_values($herramientas), $buscador->find('git'), PHP_BINARY]);
    $entorno = ['PATH' => implode(':', array_unique(array_map(dirname(...), $enElPath)))] + $caches;

    $proceso = new Process(
        [PHP_BINARY, base_path('bin/scaffold'), 'new', 'Con Motor', $this->raiz, '--shared=hefesto', '--con=rust-wasm,polars,motor-declarativo', '--port=8927', '--no-up', '--no-git', '--no-assets'],
        base_path(),
        $entorno,
        null,
        900,
    );
    $proceso->run();
    $destino = $this->raiz.'/con-motor';

    expect($proceso->getExitCode())->toBe(0, $proceso->getErrorOutput().$proceso->getOutput());

    foreach ([
        'schemas/core/compilar.mjs', 'schemas/core/hefesto-ui.tsp', 'schemas/package.json', 'schemas/package-lock.json', 'schemas/test/cli.test.mjs',
        'schemas/modulos/remate_cierre.tsp', 'schemas/modulos/remate_cierre.ui.schema.json',
        'schemas/modulos/onboarding_hogar.tsp', 'schemas/modulos/onboarding_hogar.ui.schema.json',
        'schemas/modulos/ficha_comercio.tsp', 'schemas/modulos/ficha_comercio.ui.schema.json',
        'schemas/typespec/hefesto-bom.tsp', 'schemas/openapi/headless-v1.json',
        'tools/compilar-esquemas-ui.mjs', 'tools/motor-declarativo/paridad.mjs', 'tools/motor-declarativo/runtime-php.php',
        'packages/hefesto-php/composer.json', 'packages/hefesto-php/src/Declarativo/Manifest.php',
        'packages/hefesto-astro-ui/package.json', 'packages/hefesto-mobile-ui/package.json',
        '.github/workflows/esquemas-ui.yml', '.github/workflows/motor-declarativo.yml',
        'core-rs/Cargo.toml', 'data-py/src/hefesto_crud/__init__.py',
    ] as $archivo) {
        expect(is_file($destino.'/'.$archivo))->toBeTrue("falta {$archivo} en el proyecto generado con el motor declarativo");
    }
    foreach (['packages/hefesto-php/vendor', 'packages/hefesto-php/composer.lock', 'packages/hefesto-astro-ui/node_modules', 'packages/hefesto-astro-ui/dist', 'packages/hefesto-mobile-ui/node_modules', 'schemas/node_modules', 'presets', 'generador'] as $ruta) {
        expect(file_exists($destino.'/'.$ruta))->toBeFalse("{$ruta} no tenía que viajar");
    }

    $composer = json_decode((string) file_get_contents($destino.'/composer.json'), true, 512, JSON_THROW_ON_ERROR);
    expect($composer['require']['hefesto/php'] ?? null)->toBe('@dev')
        ->and($composer['repositories']['hefesto-php'] ?? null)->toBe(['type' => 'path', 'url' => 'packages/hefesto-php', 'options' => ['symlink' => false]]);

    $lock = json_decode((string) file_get_contents($destino.'/composer.lock'), true, 512, JSON_THROW_ON_ERROR);
    $bloqueado = array_values(array_filter($lock['packages'], fn (array $paquete): bool => $paquete['name'] === 'hefesto/php'));
    expect($bloqueado)->toHaveCount(1, 'composer.lock no trae hefesto/php: «composer install» va a fallar')
        ->and($bloqueado[0]['dist']['type'])->toBe('path')
        ->and($bloqueado[0]['dist']['url'])->toBe('packages/hefesto-php');

    $meta = json_decode((string) file_get_contents($destino.'/.scaffold-meta.json'), true, 512, JSON_THROW_ON_ERROR);
    expect(array_keys($meta['opcionales']))->toBe(['rust-wasm', 'polars', 'motor-declarativo']);

    // Con el lock real: sin --no-check-lock, así también se comprueba que quedó al día.
    $validar = new Process([(string) $herramientas['composer'], 'validate', '--no-check-publish', '--no-interaction', '--no-plugins'], $destino, $entorno, null, 120);
    $validar->run();
    expect($validar->getExitCode())->toBe(0, $validar->getErrorOutput().$validar->getOutput());

    $instalar = new Process([(string) $herramientas['npm'], 'ci', '--prefix', 'schemas', '--no-audit', '--no-fund'], $destino, $entorno, null, 600);
    $instalar->run();
    expect($instalar->getExitCode())->toBe(0, $instalar->getErrorOutput().$instalar->getOutput());

    $verificar = new Process([(string) $herramientas['node'], 'tools/compilar-esquemas-ui.mjs', '--check', '--json'], $destino, $entorno, null, 300);
    $verificar->run();
    expect($verificar->getExitCode())->toBe(0, $verificar->getErrorOutput().$verificar->getOutput());
    $reporte = json_decode($verificar->getOutput(), true, 512, JSON_THROW_ON_ERROR);
    expect($reporte['ok'])->toBeTrue()
        ->and($reporte['modo'])->toBe('check')
        ->and(array_column($reporte['modulos'], 'estado'))->toBe(['igual', 'igual', 'igual']);
})->group('lento');
```

Cambio en `tests/Generador/Nucleo/PresetsRealesTest.php` («el registro real contiene…»): sumar la entrada
`'motor-declarativo' => 'opcional',` entre `'inertia-react' => 'frontend',` y `'mvp-supabase' => 'opcional',` (el
registro ordena por nombre).

**Contratos de la implementación**

1. `presets/motor-declarativo/preset.json`:
   ```json
   {
       "nombre": "motor-declarativo",
       "titulo": "Motor declarativo multi-lenguaje",
       "descripcion": "<ver abajo>",
       "tipo": "opcional",
       "version": "1.0.0",
       "requiere": ["rust-wasm", "polars"],
       "incompatibleCon": [],
       "idempotente": false
   }
   ```
   `descripcion`: un párrafo en español (más de 200 caracteres) que cuente qué trae, para quién y qué implica, y que
   contenga literalmente: `schemas/`, `tools/compilar-esquemas-ui.mjs`, `tools/motor-declarativo`,
   `packages/hefesto-php`, `packages/hefesto-astro-ui`, `packages/hefesto-mobile-ui`, `esquemas-ui.yml`,
   `motor-declarativo.yml`, `hefesto/php`, `composer.lock`, `.dockerignore`, `Dockerfile`, `rust-wasm`, `polars`,
   `composer` y `npm ci --prefix schemas`. Tiene que decir: que copia el contrato TypeSpec y su compilador, los tres
   módulos de ejemplo (que son los fixtures de conformidad), el arnés de paridad, los tres paquetes sin `vendor/`,
   `node_modules/` ni `dist/`, y los dos workflows; que agrega `hefesto/php` al `composer.json` del proyecto como
   repositorio `path` y sincroniza `composer.lock` (exige `composer` en el PATH, con red y credenciales de los
   repositorios privados, al generar o al hacer `add`); que ajusta `.dockerignore` y `Dockerfile` del proyecto para
   que la imagen encuentre el paquete; que requiere `rust-wasm` (validador y vectores) y `polars` (`hefesto_crud`, que
   usa el arnés de paridad); y que no instala nada: `npm ci --prefix schemas` y `composer install` en
   `packages/hefesto-php` los corre quien lo use. `idempotente` es `false` porque envuelve una herramienta
   (`ContratosDePresetsTest` lo exige), aunque aplicarlo dos veces deja el proyecto igual.
2. `presets/motor-declarativo/Preset.php`: `return new class extends PresetBase` con una constante
   `private const string PAQUETE = 'hefesto/php';` y `operaciones(Proyecto $proyecto): array` que devuelve EXACTAMENTE
   estas doce operaciones, en este orden:
   1. `new CopiarArbol(origen: $proyecto->herramienta('schemas'), exclusiones: new Exclusiones([['excluir', 'node_modules'], ['excluir', 'tsp-output'], ['excluir', '/typespec'], ['excluir', '/openapi']]), hacia: 'schemas')`
      — `typespec` y `openapi` ya viajan en el árbol base y son del proyecto: un `add` no puede pisar su
      `schemas/openapi/headless-v1.json`.
   2. `new CopiarArchivo('tools/compilar-esquemas-ui.mjs')`
   3. `new CopiarArbol(origen: $proyecto->herramienta('tools/motor-declarativo'), exclusiones: Exclusiones::deArtefactosDeCompilacion(), hacia: 'tools/motor-declarativo')`
   4. `new CopiarArbol(origen: $proyecto->herramienta('packages/hefesto-php'), exclusiones: Exclusiones::deArtefactosDeCompilacion('/vendor', '/composer.lock'), hacia: 'packages/hefesto-php')`
   5. `new CopiarArbol(origen: $proyecto->herramienta('packages/hefesto-astro-ui'), exclusiones: Exclusiones::deArtefactosDeCompilacion('/dist'), hacia: 'packages/hefesto-astro-ui')`
   6. `new CopiarArbol(origen: $proyecto->herramienta('packages/hefesto-mobile-ui'), exclusiones: Exclusiones::deArtefactosDeCompilacion('/dist'), hacia: 'packages/hefesto-mobile-ui')`
   7. `new CopiarArchivo('.github/workflows/esquemas-ui.yml')`
   8. `new CopiarArchivo('.github/workflows/motor-declarativo.yml')`
   9. `new FusionarJson('composer.json', ['repositories' => ['hefesto-php' => ['type' => 'path', 'url' => 'packages/hefesto-php', 'options' => ['symlink' => false]]], 'require' => [self::PAQUETE => '@dev']])`
      — la operación de JSON que ya usa el generador; `symlink: false` para que `vendor/` lleve archivos reales
      (la imagen copia `vendor/` de una etapa a otra).
   10. `new ReemplazarTexto("\npackages\n", "\npackages/*\n!packages/hefesto-php\n", ['.dockerignore'])`
       — mismo patrón nivel por nivel que el archivo ya usa para `vendor/hefesto/laravel-ui`.
   11. `new ParchearPorAncla('Dockerfile', "COPY composer.json composer.lock ./\n", "COPY packages/hefesto-php packages/hefesto-php\n")`
       — el ancla aparece una sola vez (`Dockerfile:27`); `despues: true` es el valor por omisión.
   12. `new EjecutarHerramienta(script: 'tools/sincronizar-lock-composer.php', argumentos: ['{destino}', self::PAQUETE], comprobar: <closure>, descripcion: 'tools/sincronizar-lock-composer.php: dejar hefesto/php en composer.lock (composer update --no-install)')`
       con `comprobar` de firma `function (Proyecto $p): ?string`: devuelve `null` si
       `LocksDeDependencias::composerSinSincronizar($p->destino, [self::PAQUETE]) === []`; si no, un mensaje que
       contenga `composer.lock`, `hefesto/php` y el comando para repetirlo a mano
       (`composer update hefesto/php --no-install --no-scripts --no-plugins`).
   Docblock de la clase en español: qué copia, por qué `packages/` y `schemas/` del motor no viajan en el árbol base,
   y por qué `requiere` a los otros dos presets. Las operaciones son puras: `operaciones()` no toca el disco.
3. No se modifica `generador/Consola/ComandoNew.php` ni `ComandoAdd.php`: `--con=rust-wasm,polars,motor-declarativo`
   y `./scaffold add motor-declarativo` ya funcionan con un opcional que declara `requiere`. No se agrega un alias
   `--with-motor-declarativo`.

**Verificación**

```bash
bash $S/verificar.sh md-preset 3 --rojo 'vendor/bin/pest tests/Generador/PresetMotorDeclarativoTest.php tests/Generador/Nucleo/PresetsRealesTest.php'
# esperado ANTES de implementar: exit=0 del verificador (no hay ningún preset llamado «motor-declarativo»)
bash $S/verificar.sh md-preset 3 'vendor/bin/pest tests/Generador/PresetMotorDeclarativoTest.php tests/Generador/Nucleo/PresetsRealesTest.php tests/Generador/Nucleo/ContratosDePresetsTest.php tests/Generador/Nucleo/CatalogoTest.php tests/Generador/PaqueteDelNucleoNoViajaTest.php tests/Generador/ElMotorDeclarativoNoViajaEnElArbolBaseTest.php'
# esperado: exit=0
bash $S/verificar.sh md-preset 3 'vendor/bin/pest tests/Generador/MotorDeclarativoPuntaAPuntaTest.php'
# esperado: exit=0. El caso «con el motor» corre de verdad si hay composer, node, npm, red y credenciales
# (genera, valida con composer, hace npm ci --prefix schemas y verifica los tres manifiestos); si el entorno
# no puede, queda «skipped» con el motivo. Copiar al informe si corrió o se saltó, y por qué.
bash $S/verificar.sh md-preset 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
# esperado: exit=0, «[OK] No errors»
```

**Criterios**

- Con el preset: el proyecto tiene `schemas/` del motor, el compilador, el arnés, los tres paquetes y los dos
  workflows; `composer.json` del proyecto declara el repositorio `path` y `"hefesto/php": "@dev"`; `composer.lock`
  lo trae; `composer validate` sale 0; `.dockerignore` y `Dockerfile` del proyecto dejan pasar `packages/hefesto-php`.
- `composer.json`, `composer.lock`, `.dockerignore` y `Dockerfile` DEL SCAFFOLD no cambian (`git status` limpio en
  esas cuatro rutas; `PaqueteDelNucleoNoViajaTest` sigue en verde sin tocarlo).
- Aplicar las operaciones dos veces deja el árbol idéntico.
- Sin Composer la generación falla con mensaje accionable; nunca un proyecto con el lock desfasado y código 0.
- Commit local con `git commit --only -- <rutas de esta tarea>`.

## Tarea 4 — Documentación y verificación final

**Archivos**

- Modificar `tests/Generador/Nucleo/DocumentacionDeFlagsTest.php`
- Modificar `README.md` (sólo la sección «## Motor declarativo»), `.github/workflows/esquemas-ui.yml` y
  `.github/workflows/motor-declarativo.yml` (sólo comentarios)

**Tests primero**

Casos nuevos al final de `tests/Generador/Nucleo/DocumentacionDeFlagsTest.php`:

```php
it('README dice cómo llega el motor declarativo a un proyecto generado', function () {
    $texto = (string) file_get_contents(base_path('README.md'));

    foreach (['`motor-declarativo`', '--con=rust-wasm,polars,motor-declarativo', './scaffold add motor-declarativo', 'packages/hefesto-php', 'composer.lock', 'npm ci --prefix schemas'] as $esperado) {
        expect(str_contains($texto, $esperado))->toBeTrue("README.md no menciona {$esperado}");
    }
});

it('los workflows del motor no dicen que sus archivos viajan siempre ni que nunca viajan', function () {
    $esquemas = (string) file_get_contents(base_path('.github/workflows/esquemas-ui.yml'));
    $motor = (string) file_get_contents(base_path('.github/workflows/motor-declarativo.yml'));

    expect(str_contains($esquemas, 'schemas/ y tools/ sí'))->toBeFalse('esquemas-ui.yml sigue diciendo que schemas/ viaja a todo proyecto')
        ->and($esquemas)->toContain('preset motor-declarativo')
        ->and(str_contains($motor, 'packages/ no viaja al proyecto generado'))->toBeFalse('motor-declarativo.yml sigue diciendo que packages/ nunca viaja')
        ->and(str_contains($motor, 'que no viajan al proyecto generado'))->toBeFalse()
        ->and($motor)->toContain('preset motor-declarativo');
});
```

**Contratos de la implementación**

1. `README.md`, al final de la sección «## Motor declarativo» (después del párrafo «La paridad necesita el Wasm
   construido…» y antes de «## Las tres capas»), un bloque corto que diga:
   - que un proyecto generado NO recibe el motor salvo con el preset opcional `` `motor-declarativo` ``, que requiere
     `rust-wasm` y `polars`;
   - al generar: `./scaffold new "Portal" --shared=hefesto --con=rust-wasm,polars,motor-declarativo`;
   - en un proyecto ya generado (árbol git limpio, un `add` por opcional): `./scaffold add motor-declarativo`;
   - qué deja: `schemas/`, el compilador, el arnés, `packages/hefesto-php` (más los dos paquetes TypeScript), los dos
     workflows, `hefesto/php` como repositorio `path` en el `composer.json` del proyecto con `composer.lock`
     sincronizado (exige `composer` con red y credenciales al aplicar), y `.dockerignore`/`Dockerfile` ajustados;
   - que dentro del proyecto se usa el CLI de `tools/` (`npm ci --prefix schemas` y luego
     `node tools/compilar-esquemas-ui.mjs --check`), no `./scaffold schema:*`, porque el generador no viaja.
   No tocar el árbol «Estructura del Scaffold» (lo vigila `tests/Feature/EstructuraDelReadmeTest.php`) ni las líneas
   de `--with-*`.
2. `.github/workflows/esquemas-ui.yml`: el comentario del paso «Candado de deriva de los manifiestos» deja de decir
   «schemas/ y tools/ sí» y pasa a decir que `bin/` y `generador/` no viajan al proyecto generado y que este
   workflow, `schemas/` y el compilador llegan con el `preset motor-declarativo`.
   `.github/workflows/motor-declarativo.yml`: los dos comentarios «no viaja(n) al proyecto generado» pasan a decir
   que esos directorios llegan al proyecto con el `preset motor-declarativo` y que el paso se omite, en vez de
   fallar, si el checkout no los tiene. Sólo comentarios: ni un paso, ni una clave YAML, ni un `uses:` cambia
   (`tests/Generador/CiDelNucleoTest.php` tiene que seguir en verde).

**Verificación**

```bash
bash $S/verificar.sh md-preset 4 --rojo 'vendor/bin/pest tests/Generador/Nucleo/DocumentacionDeFlagsTest.php'
# esperado ANTES de implementar: exit=0 del verificador (README no nombra el preset)
bash $S/verificar.sh md-preset 4 'vendor/bin/pest tests/Generador/Nucleo/DocumentacionDeFlagsTest.php tests/Generador/CiDelNucleoTest.php tests/Generador/PlantillasDeWorkflowsDePresetsTest.php tests/Feature/EstructuraDelReadmeTest.php'
# esperado: exit=0
```

Verificación final (los cuatro, en este orden; cada uno con su entrada):

```bash
bash $S/verificar.sh md-preset final 'vendor/bin/pest tests/Generador'
# esperado: exit=0. Incluye el grupo «lento»; los casos que dependen de red se saltan con motivo si no la hay.
bash $S/verificar.sh md-preset final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
# esperado: exit=0, «[OK] No errors». Análisis completo, nunca acotado a una ruta.
bash $S/verificar.sh md-preset final 'red-team-fuzzer .'
# esperado: exit=0 (salida 1 = hallazgo alto: se corrige y se vuelve a correr)
bash $S/verificar.sh md-preset final 'universal-pattern-detector --with-semgrep .'
# esperado: exit=0 (salida 1 = hallazgo alto: se corrige y se vuelve a correr)
```

**Criterios**

- Las cuatro verificaciones finales con `exit=0` en `verificacion.txt`.
- `git status --short` no muestra cambios en `composer.json`, `composer.lock`, `.dockerignore` ni `Dockerfile`.
- `git diff 08c48fe --stat` sólo toca las rutas nombradas en las cuatro tareas; nada bajo
  `~/.claude/skills/minimax-con-arquitecto-claude/`.
- Commit local con `git commit --only -- <rutas de esta tarea>`.

## Fuera de alcance

- Publicar `hefesto/php` como paquete VCS (repositorio propio, tags, Packagist privado): el preset lo entrega como
  repositorio `path` dentro del proyecto. Lo mismo para `@hefesto/astro-ui` y `@hefesto/mobile-ui` en un registro npm.
- CI remoto: no se lanzan ni se esperan workflows de GitHub ni del Xeon. La suite Laravel raíz completa la corre el CI.
- `git push`, abrir o actualizar un PR, fusionar ramas, tags y despliegues.
- Tocar el `composer.json`, `composer.lock`, `.dockerignore` o `Dockerfile` DEL SCAFFOLD, o relajar
  `PaqueteDelNucleoNoViajaTest`.
- Un alias `--with-motor-declarativo`, cambios en `ComandoNew`/`ComandoAdd`/`Planificador`, o hacer que `add`
  aplique solo las dependencias que faltan.
- Conectar el motor con el código Laravel del proyecto (rutas, Resources de Filament, páginas Astro): el preset
  entrega las piezas, no las cablea.
- Cablear `@hefesto/astro-ui` / `@hefesto/mobile-ui` en el `package.json` del proyecto o del frontend Astro.
- `CHANGELOG.md` y la poda de la sección «Motor declarativo» del README en el proyecto generado (lo integra el carril
  que junta los `md-*`).
- Cambiar el contenido de `schemas/`, `tools/motor-declarativo/`, `packages/*`, `core-rs/` o `data-py/`.
- La variante de entidad `muni` del lock (el paquete compartido de otra entidad puede exigir sincronizar más paquetes).

PLAN_LISTO
