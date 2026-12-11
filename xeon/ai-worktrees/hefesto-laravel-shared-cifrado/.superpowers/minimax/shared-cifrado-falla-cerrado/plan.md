# Plan: EncryptedSeguro deja rastro y puede fallar cerrado (`shared-cifrado-falla-cerrado`)

Repo: `buguenocesar92/hefesto-laravel-shared`, worktree `~/ai-worktrees/hefesto-laravel-shared-cifrado`,
rama `feature/cifrado-falla-cerrado`, base `origin/develop` (c7da4a3). Zona sensible (cifrado en reposo).
Stack verificado en `composer.json` y `vendor/`: PHP ^8.4, illuminate ^11|^12|^13 (instalado laravel/framework
v13.45.0), Pest 4, Testbench, PHPStan nivel 8 sobre `src` (`phpstan.neon`).

## Objetivo

`Hefesto\Shared\Casts\EncryptedSeguro` devuelve en silencio el valor crudo cuando no puede descifrar: una fila con
ciphertext manipulado, escrito con otra APP_KEY o heredado en claro se lee "como si nada" y nadie se entera. Se agrega
(1) un aviso en el log y un evento de dominio contables, sin el valor; (2) un modo estricto por config, apagado por
omisión, que lanza una excepción propia; (3) un comando de solo lectura que cuenta los ilegibles por tabla y columna
para saber si es seguro activar el modo estricto; (4) la documentación.

## Diagnóstico

- `src/Casts/EncryptedSeguro.php:47-51`: `try { return Crypt::decryptString($value); } catch (DecryptException) { return $value; }`.
  Falla abierto y sin rastro: ni log, ni evento, ni forma de contar cuántas filas están así.
- `src/Casts/EncryptedSeguro.php:43-45` y `:59-61`: null y `''` pasan sin tocar. Se conserva.
- `src/Privacidad/CifradoCast.php:95-106`: el otro cast del paquete reconoce el ciphertext por la forma del payload y,
  si la forma es de ciphertext y el MAC no valida, deja salir la `DecryptException` (falla cerrado). Solo el texto que
  no tiene forma de payload se lee en claro. Es el comportamiento de referencia para secretos.
- `src/Privacidad/CifradoCast.php:143-154` (`columnasCifradasDe`): patrón ya existente para saber qué columnas de un
  modelo usan un cast leyendo `getCasts()`. Se replica para EncryptedSeguro.
- `src/Privacidad/Console/CifrarTextoLibreCommand.php:52-82`: patrón existente de recorrido en chunks
  (`chunkById(500, ...)`) sobre `DB::table` sin hidratar modelos. Se replica.
- `src/HefestoSharedServiceProvider.php:57-61` (`mergeConfigFrom`), `:92-111` (`publishes` por tag) y `:118-126`
  (`commands([...])`): dónde se registran config y comandos.
- `vendor/laravel/framework/src/Illuminate/Database/Eloquent/Concerns/HasAttributes.php:925-948`: un class cast que
  devuelve un string NO se cachea (`! is_object($value)` → `unset`), así que `get()` corre en cada lectura del
  atributo. Consecuencia aceptada: cada lectura de un valor ilegible emite su aviso y su evento (eso es lo que se
  quiere contar). Se documenta.
- `tests/Casts/EncryptedSeguroTest.php`: test existente (5 casos) con el helper global `fichaDePrueba()` y la tabla
  `fichas_de_prueba`. No se cambia ninguno de sus casos; se agregan casos al final.
- Riesgo residual que NO se resuelve con código (se documenta en el README, Tarea 4): la traza de cualquier excepción
  lanzada dentro de `get()` incluye los argumentos del frame (`$value`, `$attributes`) si PHP corre con
  `zend.exception_ignore_args = Off`. `php.ini-production` trae `On` (en el Xeon la CLI es PHP 8.4 y carga `/etc/php/8.4/cli/php.ini`, con `zend.exception_ignore_args=1`).
  Por eso la excepción estricta NO encadena la `DecryptException` y el aviso de log NO recibe la excepción en su
  contexto.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son un aviso, un evento y una rama condicional dentro de un cast
  existente, más un comando. El evento de Laravel ya es el Observer del framework; no hay 3 casos que justifiquen una
  abstracción nueva y un arreglo de causa no es un patrón.

## Decisión de diseño del comando (Tarea 3)

`hefesto:cifrado:auditar --modelo=App\\Models\\X --modelo=...` recibe la lista de modelos por opción (repetible,
obligatoria) y deduce las columnas por los casts del modelo (`EncryptedSeguro::columnasDe($modelo)`, igual que
`CifradoCast::columnasCifradasDe`). Por qué es lo más simple: Laravel no tiene un registro de modelos; descubrirlos
exigiría recorrer `app/Models` y cargar archivos por convención de carpeta, que falla en cuanto un sistema guarda
modelos en otro lado y carga código que nadie pidió. El operador sí sabe qué modelos tiene, y las columnas salen del
modelo (fuente única), así que no hay lista de columnas que se desincronice. Sin `--modelo` el comando falla con un
mensaje que lo pide. El comando lee con el query builder de la conexión del modelo (sin hidratar Eloquent), así que no
dispara el aviso, ni el evento, ni la excepción estricta del cast.

## Restricciones del constructor

- Lee y cumple `.superpowers/minimax/shared-cifrado-falla-cerrado/anexo-reglas-20261202.md` (manda sobre los comandos de
  carga de este plan).
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Prohibido inspeccionar procesos ajenos (`ps`, `pgrep`, `top`, `/proc` de otros PID) y contenedores. Prohibido docker.
- Prohibido `gh pr merge`, ni merge/push a develop o main. Tampoco push de esta rama ni PR: los hace el arquitecto.
- Prohibido `--no-verify`, `git stash`, `git reset`, `git add -f .superpowers`, subir `CARGA_MAX_*`, editar
  `verificacion.txt`, `phpstan.neon`, `pint.json`, `.githooks`, `composer.*`, `.github/`, `~/.local/state` y la skill.
- Los tests de este plan se copian TAL CUAL. No se debilitan ni se renombran; si uno parece mal, escribe `bloqueo.md`
  con el motivo y PARA.
- Puede aplicar `~/bin/carga-segura cifrado-pint -- vendor/bin/pint <sus archivos>` (solo orden de imports y espacios); eso no cuenta como modificar un test.
- Commit local por tarea: `git commit --only -- <rutas>`, mensaje en español, sin `Co-Authored-By` ni atribución a IA.
- NUNCA el valor (ni un fragmento, ni su longitud, ni un hash) en log, evento, mensaje de excepción ni salida de
  comando. Solo: clase del modelo, nombre del atributo, clave primaria, nombre de tabla/columna y conteos.
- Todo comando de test/lint por `~/bin/carga-segura <nombre> -- <comando>`; siempre con `--` y un comando explícito.

## Tarea 1: aviso en el log y evento `CifradoIlegible` al caer al crudo

**Archivos:**
- Crear `src/Casts/CifradoIlegible.php`.
- Modificar `src/Casts/EncryptedSeguro.php` (solo `get()` y docblock; `set()` no cambia).
- Modificar `tests/Casts/EncryptedSeguroTest.php` (agregar al final; los 5 casos existentes quedan idénticos).

**Contrato:**

```php
namespace Hefesto\Shared\Casts;

/** Un valor de una columna EncryptedSeguro no se pudo descifrar. Nunca lleva el valor. */
final class CifradoIlegible
{
    /** @param class-string $modelo */
    public function __construct(
        public readonly string $modelo,
        public readonly string $atributo,
        public readonly int|string|null $clave,
    ) {}
}
```

En `EncryptedSeguro::get()`, dentro del `catch (DecryptException)`:
1. `$clave = $model->getKey();` normalizada a `int|string|null` (si no es int ni string, `null`).
2. `Log::warning('EncryptedSeguro: valor no descifrable; se devuelve el valor crudo.', ['modelo' => $model::class, 'atributo' => $key, 'clave' => $clave]);`
   El contexto lleva EXACTAMENTE esas tres claves. No se pasa la excepción al log.
3. `event(new CifradoIlegible($model::class, $key, $clave));` (o `Event::dispatch`). Ningún otro evento propio, ningún `report()`, ningún otro `Log::*`.
4. `return $value;` (comportamiento actual).
Puede extraerse a un método privado (`reportarIlegible(Model $model, string $key): void` o similar) que NO reciba el
valor.

**Test (agregar al final de `tests/Casts/EncryptedSeguroTest.php`). El bloque de `use` del archivo queda exactamente, en este orden: `Hefesto\Shared\Casts\CifradoIlegible`, `Hefesto\Shared\Casts\EncryptedSeguro`, `Illuminate\Database\Eloquent\Model`, `Illuminate\Encryption\Encrypter`, `Illuminate\Log\Events\MessageLogged`, `Illuminate\Support\Facades\DB`, `Illuminate\Support\Facades\Event`, `Illuminate\Support\Facades\Schema`. Los nuevos son:**

```php
use Hefesto\Shared\Casts\CifradoIlegible;
use Illuminate\Encryption\Encrypter;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Support\Facades\Event;
```

```php
/**
 * Captura todo lo que pasa por el logger durante la prueba. Canal `null`: no
 * escribe a disco, pero el Logger de Laravel igual emite MessageLogged.
 *
 * @return ArrayObject<int, MessageLogged>
 */
function capturarLogs(): ArrayObject
{
    config(['logging.default' => 'null']);
    $logs = new ArrayObject;
    Event::listen(MessageLogged::class, function (MessageLogged $evento) use ($logs): void {
        $logs->append($evento);
    });

    return $logs;
}

/** Todo lo registrado, aplanado a texto, para buscar fugas del valor. */
function textoDeLogs(ArrayObject $logs): string
{
    return json_encode(array_map(
        fn (MessageLogged $e) => [$e->level, $e->message, $e->context],
        $logs->getArrayCopy(),
    ), JSON_THROW_ON_ERROR | JSON_INVALID_UTF8_SUBSTITUTE | JSON_UNESCAPED_SLASHES);
}

it('avisa en el log con modelo, atributo y clave, sin el valor, al leer una fila en claro', function () {
    $logs = capturarLogs();
    DB::table('fichas_de_prueba')->insert(['id' => 41, 'dato' => 'SECRETO-PLANO-4242']);

    $ficha = fichaDePrueba()->newQuery()->find(41);

    expect($ficha->dato)->toBe('SECRETO-PLANO-4242');

    $avisos = array_values(array_filter(
        $logs->getArrayCopy(),
        fn (MessageLogged $e) => $e->level === 'warning',
    ));

    expect($logs)->toHaveCount(1)
        ->and($logs[0]->level)->toBe('warning')
        ->and($avisos[0]->context)->toBe(['modelo' => $ficha::class, 'atributo' => 'dato', 'clave' => 41])
        ->and(array_filter($logs[0]->context, fn ($v) => $v instanceof Throwable))->toBeEmpty()
        ->and(textoDeLogs($logs))->not->toContain('SECRETO')->not->toContain('4242');
});

it('avisa sin filtrar el ciphertext cuando la fila se cifró con otra clave', function () {
    $logs = capturarLogs();
    $ajeno = (new Encrypter(Encrypter::generateKey('AES-256-CBC'), 'AES-256-CBC'))->encryptString('SECRETO-AJENO');
    DB::table('fichas_de_prueba')->insert(['id' => 42, 'dato' => $ajeno]);

    expect(fichaDePrueba()->newQuery()->find(42)->dato)->toBe($ajeno);

    $texto = textoDeLogs($logs);

    expect($texto)->toContain('dato')
        ->not->toContain('SECRETO')
        ->not->toContain(substr($ajeno, 20, 24))
        ->not->toContain(substr($ajeno, -24));
});

it('emite CifradoIlegible una sola vez por lectura que cae al crudo, sin el valor', function () {
    Event::fake([CifradoIlegible::class]);
    DB::table('fichas_de_prueba')->insert(['id' => 43, 'dato' => 'SECRETO-PLANO-4343']);

    $ficha = fichaDePrueba()->newQuery()->find(43);
    $ficha->dato;

    Event::assertDispatchedTimes(CifradoIlegible::class, 1);
    Event::assertDispatched(CifradoIlegible::class, function (CifradoIlegible $evento) use ($ficha): bool {
        return $evento->modelo === $ficha::class
            && $evento->atributo === 'dato'
            && $evento->clave === 43
            && ! str_contains(serialize($evento), 'SECRETO')
            && ! str_contains(serialize($evento), '4343');
    });
});

it('no avisa ni emite nada cuando el valor se descifra o está vacío', function () {
    Event::fake([CifradoIlegible::class]);
    $logs = capturarLogs();

    $ficha = fichaDePrueba()->newInstance(['dato' => 'legible']);
    $ficha->save();
    DB::table('fichas_de_prueba')->insert([['id' => 44, 'dato' => null], ['id' => 45, 'dato' => '']]);

    expect($ficha->fresh()->dato)->toBe('legible')
        ->and(fichaDePrueba()->newQuery()->find(44)->dato)->toBeNull()
        ->and(fichaDePrueba()->newQuery()->find(45)->dato)->toBe('');

    Event::assertNotDispatched(CifradoIlegible::class);
    expect($logs->getArrayCopy())->toBeEmpty();
});

it('no emite otro evento propio que CifradoIlegible', function () {
    $nombres = [];
    Event::listen('*', function (string $nombre) use (&$nombres): void {
        $nombres[] = $nombre;
    });
    DB::table('fichas_de_prueba')->insert(['id' => 46, 'dato' => 'SECRETO-PLANO-4646']);

    fichaDePrueba()->newQuery()->find(46)->dato;

    $propios = array_values(array_filter(
        $nombres,
        fn (string $n) => ! str_starts_with($n, 'eloquent.') && ! str_starts_with($n, 'Illuminate\\'),
    ));

    expect($propios)->toBe([CifradoIlegible::class]);
});
```

Y en el `beforeEach` existente del archivo, antes de `Schema::create('fichas_de_prueba', ...)`, agregar
`Schema::dropIfExists('fichas_de_prueba');` (en MariaDB el DDL hace commit implícito y la tabla sobrevive a la
transacción de RefreshDatabase).

**Verificación** (desde la raíz del worktree, `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`):
- Rojo (con los tests agregados y sin el código): `bash $S/verificar.sh shared-cifrado-falla-cerrado 1 --rojo '~/bin/carga-segura cifrado-t1 -- vendor/bin/pest tests/Casts/EncryptedSeguroTest.php'`
- Verde: `bash $S/verificar.sh shared-cifrado-falla-cerrado 1 '~/bin/carga-segura cifrado-t1 -- vendor/bin/pest tests/Casts/EncryptedSeguroTest.php'`
  Salida esperada: los 6 casos previos (4 más los 2 del dataset) más los 5 nuevos = 11 verdes.

**Criterios de aceptación:** los casos previos siguen verdes sin cambios; el aviso tiene exactamente las tres claves;
ni el log ni el evento contienen el valor ni un fragmento; nada se emite con null, `''` o un valor legible.

## Tarea 2: modo estricto `hefesto-shared.cifrado.estricto`

**Archivos:**
- Crear `config/hefesto-shared.php`.
- Crear `src/Casts/CifradoIlegibleException.php`.
- Modificar `src/Casts/EncryptedSeguro.php`.
- Modificar `src/HefestoSharedServiceProvider.php`: `mergeConfigFrom(__DIR__.'/../config/hefesto-shared.php', 'hefesto-shared')`
  junto a los demás (`:57-61`) y un `publishes([... => config_path('hefesto-shared.php')], 'hefesto-shared-config')`
  junto a los demás (`:92-111`).
- Crear `tests/Casts/EncryptedSeguroEstrictoTest.php`.

**Config exacta:**

```php
<?php

declare(strict_types=1);

return [

    /*
    |--------------------------------------------------------------------------
    | Cifrado en reposo (Hefesto\Shared\Casts\EncryptedSeguro)
    |--------------------------------------------------------------------------
    |
    | Publicable con: php artisan vendor:publish --tag=hefesto-shared-config
    |
    */

    'cifrado' => [
        // false (por omisión): un valor que no se puede descifrar se devuelve
        // crudo, con un aviso en el log y el evento CifradoIlegible.
        // true: además lanza CifradoIlegibleException. Antes de activarlo,
        // correr `php artisan hefesto:cifrado:auditar --modelo=...` y dejarlo en 0.
        'estricto' => (bool) env('HEFESTO_CIFRADO_ESTRICTO', false),
    ],
];
```

**Contrato de la excepción:**

```php
namespace Hefesto\Shared\Casts;

use RuntimeException;

/** Lectura estricta de una columna EncryptedSeguro que no se pudo descifrar. Nunca lleva el valor. */
final class CifradoIlegibleException extends RuntimeException
{
    /** @param class-string $modelo */
    public function __construct(
        public readonly string $modelo,
        public readonly string $atributo,
        public readonly int|string|null $clave,
    ) {
        parent::__construct(sprintf(
            'No se pudo descifrar %s::$%s (clave %s). Revisar con hefesto:cifrado:auditar.',
            $modelo,
            $atributo,
            $clave === null ? 'sin clave' : (string) $clave,
        ));
    }
}
```

Sin `previous`: NO se encadena la `DecryptException` (ver Diagnóstico, riesgo de la traza).

En `EncryptedSeguro::get()`, en el `catch`: primero el aviso y el evento de la Tarea 1 (también en modo estricto, para
que se cuente igual), y después `if (<lectura de abajo>) throw new CifradoIlegibleException(...)`
y si no, `return $value;`. La lectura es EXACTAMENTE
`filter_var(config('hefesto-shared.cifrado.estricto', false), FILTER_VALIDATE_BOOL)` (ni `=== true` ni `(bool)`: un
`'true'`/`'false'` en una config publicada tiene que leerse bien).

**Test completo (`tests/Casts/EncryptedSeguroEstrictoTest.php`):**

```php
<?php

use Hefesto\Shared\Casts\CifradoIlegible;
use Hefesto\Shared\Casts\CifradoIlegibleException;
use Hefesto\Shared\Casts\EncryptedSeguro;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Encryption\Encrypter;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Schema;

/**
 * Modo estricto del cast: lo que no se descifra truena en vez de leerse.
 * Apagado por omisión para no romper las bases con filas heredadas en claro.
 */
beforeEach(function () {
    Schema::dropIfExists('fichas_estrictas');
    Schema::create('fichas_estrictas', function ($tabla) {
        $tabla->id();
        $tabla->text('dato')->nullable();
    });
});

function fichaEstricta(): Model
{
    return new class extends Model
    {
        protected $table = 'fichas_estrictas';

        public $timestamps = false;

        protected $guarded = [];

        protected $casts = ['dato' => EncryptedSeguro::class];
    };
}

/** Lee el atributo y devuelve la excepción estricta, o null si no lanzó. */
function lecturaEstricta(Model $ficha): ?CifradoIlegibleException
{
    try {
        $ficha->dato;
    } catch (CifradoIlegibleException $e) {
        return $e;
    }

    return null;
}

it('viene apagado por omisión', function () {
    expect(config('hefesto-shared.cifrado.estricto'))->toBeFalse();
});

it('apagado, devuelve el valor crudo como siempre', function () {
    DB::table('fichas_estrictas')->insert(['id' => 50, 'dato' => 'SECRETO-PLANO-5050']);

    expect(fichaEstricta()->newQuery()->find(50)->dato)->toBe('SECRETO-PLANO-5050');
});

it('encendido, lanza CifradoIlegibleException sin el valor en el mensaje', function () {
    config(['hefesto-shared.cifrado.estricto' => true]);
    DB::table('fichas_estrictas')->insert(['id' => 51, 'dato' => 'SECRETO-PLANO-5151']);

    $ficha = fichaEstricta()->newQuery()->find(51);
    $excepcion = lecturaEstricta($ficha);

    expect($excepcion)->toBeInstanceOf(CifradoIlegibleException::class)
        ->and($excepcion->getMessage())->toContain('dato')->toContain('51')
        ->not->toContain('SECRETO')->not->toContain('5151')
        ->and($excepcion->getPrevious())->toBeNull()
        ->and($excepcion->modelo)->toBe($ficha::class)
        ->and($excepcion->atributo)->toBe('dato')
        ->and($excepcion->clave)->toBe(51);
});

it('encendido, tampoco filtra el ciphertext de otra clave', function () {
    config(['hefesto-shared.cifrado.estricto' => true]);
    $ajeno = (new Encrypter(Encrypter::generateKey('AES-256-CBC'), 'AES-256-CBC'))->encryptString('SECRETO-AJENO');
    DB::table('fichas_estrictas')->insert(['id' => 52, 'dato' => $ajeno]);

    $excepcion = lecturaEstricta(fichaEstricta()->newQuery()->find(52));

    expect($excepcion)->toBeInstanceOf(CifradoIlegibleException::class)
        ->and($excepcion->getMessage())
        ->not->toContain('SECRETO')
        ->not->toContain(substr($ajeno, 20, 24))
        ->not->toContain(substr($ajeno, -24));
});

it('encendido con el string "true" de una config publicada, también lanza', function () {
    config(['hefesto-shared.cifrado.estricto' => 'true']);
    DB::table('fichas_estrictas')->insert(['id' => 56, 'dato' => 'SECRETO-PLANO-5656']);

    expect(lecturaEstricta(fichaEstricta()->newQuery()->find(56)))->toBeInstanceOf(CifradoIlegibleException::class);
});

it('apagado con el string "false" de una config publicada, no lanza', function () {
    config(['hefesto-shared.cifrado.estricto' => 'false']);
    DB::table('fichas_estrictas')->insert(['id' => 57, 'dato' => 'SECRETO-PLANO-5757']);

    expect(fichaEstricta()->newQuery()->find(57)->dato)->toBe('SECRETO-PLANO-5757');
});

it('encendido, igual emite el evento una vez antes de lanzar', function () {
    config(['hefesto-shared.cifrado.estricto' => true]);
    Event::fake([CifradoIlegible::class]);
    DB::table('fichas_estrictas')->insert(['id' => 53, 'dato' => 'SECRETO-PLANO-5353']);

    expect(lecturaEstricta(fichaEstricta()->newQuery()->find(53)))->toBeInstanceOf(CifradoIlegibleException::class);
    Event::assertDispatchedTimes(CifradoIlegible::class, 1);
});

it('encendido, lee normal lo cifrado, null y la cadena vacía', function () {
    config(['hefesto-shared.cifrado.estricto' => true]);
    $ficha = fichaEstricta()->newInstance(['dato' => 'legible']);
    $ficha->save();
    DB::table('fichas_estrictas')->insert([['id' => 54, 'dato' => null], ['id' => 55, 'dato' => '']]);

    expect($ficha->fresh()->dato)->toBe('legible')
        ->and(fichaEstricta()->newQuery()->find(54)->dato)->toBeNull()
        ->and(fichaEstricta()->newQuery()->find(55)->dato)->toBe('');
});
```

**Verificación:**
- Rojo: `bash $S/verificar.sh shared-cifrado-falla-cerrado 2 --rojo '~/bin/carga-segura cifrado-t2 -- vendor/bin/pest tests/Casts/EncryptedSeguroEstrictoTest.php tests/Casts/EncryptedSeguroTest.php'`
- Verde: `bash $S/verificar.sh shared-cifrado-falla-cerrado 2 '~/bin/carga-segura cifrado-t2 -- vendor/bin/pest tests/Casts/EncryptedSeguroEstrictoTest.php tests/Casts/EncryptedSeguroTest.php'`

**Criterios de aceptación:** por omisión `false` y el comportamiento de la Tarea 1 no cambia; con `true` lanza la
excepción propia, con mensaje sin valor y sin `previous`; el evento se emite igual.

## Tarea 3: comando `hefesto:cifrado:auditar` (solo lectura)

**Archivos:**
- Modificar `src/Casts/EncryptedSeguro.php`: agregar dos estáticos públicos.
- Crear `src/Console/AuditarCifradoCommand.php`.
- Modificar `src/HefestoSharedServiceProvider.php`: agregar `AuditarCifradoCommand::class` a `commands([...])` (`:118-126`).
- Crear `tests/Console/Fixtures/FichaCifrada.php`.
- Crear `tests/Console/Fixtures/NoInstanciable.php` y `tests/Console/Fixtures/ModeloAbstracto.php`.
- Crear `tests/Console/AuditarCifradoCommandTest.php`.

**Contratos en `EncryptedSeguro`:**

```php
/**
 * Las columnas que un modelo declara con este cast, en su orden. Fuente única
 * para el comando de auditoría (mismo criterio que CifradoCast::columnasCifradasDe).
 *
 * @return list<string>
 */
public static function columnasDe(Model $modelo): array
// incluye la columna si $cast === self::class || str_starts_with((string) $cast, self::class.':')

/**
 * Si el valor crudo de la columna se puede leer: null y '' sí; lo que no es
 * string (entero, resource de un bytea) no; un string, si Crypt::decryptString
 * no lanza DecryptException. No avisa, no emite ni lanza.
 */
public static function esLegible(mixed $crudo): bool
// if ($crudo === null || $crudo === '') return true;
// if (! is_string($crudo)) return false;
// try { Crypt::decryptString($crudo); return true; } catch (DecryptException) { return false; }
```

`get()` puede reusar el intento de descifrado, pero `esLegible()` NO debe loguear, emitir el evento ni lanzar.

**Comando:**
- `protected $signature = 'hefesto:cifrado:auditar {--modelo=* : Clase de un modelo con columnas EncryptedSeguro (repetible)}';`
- `protected $description = 'Cuenta, por tabla y columna, los valores EncryptedSeguro que no se pueden descifrar (solo lectura)';`
- Sin `--modelo`: `$this->error('Indica al menos un --modelo=App\\Models\\...')` y `return self::FAILURE;`.
- Por cada `--modelo`: si `! is_string($clase) || ! class_exists($clase) || ! is_subclass_of($clase, Model::class) || ! (new ReflectionClass($clase))->isInstantiable()` →
  `$this->error(sprintf('%s no es un modelo Eloquent.', $clase))` y `return self::FAILURE` SIN instanciar nada.
  Se valida toda la lista antes de leer la base.
- `$modelo = new $clase; $columnas = EncryptedSeguro::columnasDe($modelo);` Si está vacía:
  `$this->warn(sprintf('%s: sin columnas EncryptedSeguro.', $modelo->getTable()))` y sigue.
- Lectura: `$modelo->getConnection()->table($modelo->getTable())->select([$clave, ...$columnas])->chunkById(500, fn, $clave)`
  con `$clave = $modelo->getKeyName()`. Sin hidratar modelos. Sin `get()`/`all()` de la tabla entera.
- Por columna cuenta `conValor` (no null y no `''`) e `ilegibles` (`! EncryptedSeguro::esLegible($valor)`).
- Salida por columna, exacta: `sprintf('%s.%s: %d ilegible(s) de %d con valor', $tabla, $columna, $ilegibles, $conValor)`.
  Nunca imprime valores, claves primarias, longitudes ni hashes.
- Al final: si el total de ilegibles es 0, `$this->info('Todo se descifra: se puede activar hefesto-shared.cifrado.estricto.')`
  y `return self::SUCCESS;`. Si no, `$this->warn(sprintf('%d valor(es) ilegible(s): no activar el modo estricto todavía.', $total))`
  y `return self::FAILURE;` (para usarlo como compuerta en un script).
- No escribe en la base. No usa `DB::statement`, `update`, `insert` ni `delete`.

**Fixture (`tests/Console/Fixtures/FichaCifrada.php`):**

```php
<?php

namespace Hefesto\Shared\Tests\Console\Fixtures;

use Hefesto\Shared\Casts\EncryptedSeguro;
use Illuminate\Database\Eloquent\Model;

class FichaCifrada extends Model
{
    protected $table = 'fichas_cifradas';

    public $timestamps = false;

    protected $guarded = [];

    protected $casts = [
        'dato' => EncryptedSeguro::class,
        'nota' => EncryptedSeguro::class,
    ];
}
```

**Fixtures adicionales:**

```php
<?php

namespace Hefesto\Shared\Tests\Console\Fixtures;

use RuntimeException;

/** No es un modelo; si el comando la instanciara, la prueba lo vería. */
class NoInstanciable
{
    public function __construct()
    {
        throw new RuntimeException('instanciada');
    }
}
```

```php
<?php

namespace Hefesto\Shared\Tests\Console\Fixtures;

use Illuminate\Database\Eloquent\Model;

abstract class ModeloAbstracto extends Model {}
```

**Test completo (`tests/Console/AuditarCifradoCommandTest.php`):**

```php
<?php

use Hefesto\Shared\Casts\CifradoIlegible;
use Hefesto\Shared\Tests\Console\Fixtures\FichaCifrada;
use Hefesto\Shared\Tests\Console\Fixtures\ModeloAbstracto;
use Hefesto\Shared\Tests\Console\Fixtures\NoInstanciable;
use Illuminate\Database\Events\QueryExecuted;
use Illuminate\Encryption\Encrypter;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Schema;

/**
 * El comando que dice si es seguro encender el modo estricto: cuenta lo que no
 * se descifra sin mostrarlo nunca, y lo recorre en tandas.
 */
beforeEach(function () {
    Schema::dropIfExists('fichas_cifradas');
    Schema::create('fichas_cifradas', function ($tabla) {
        $tabla->id();
        $tabla->text('dato')->nullable();
        $tabla->text('nota')->nullable();
        $tabla->text('publico')->nullable();
    });
});

it('cuenta por tabla y columna lo que no se descifra, sin imprimir ningún valor', function () {
    config(['logging.default' => 'null']);
    $logs = [];
    Event::listen(MessageLogged::class, function (MessageLogged $e) use (&$logs): void {
        $logs[] = $e;
    });
    Event::fake([CifradoIlegible::class]);
    $ajeno = (new Encrypter(Encrypter::generateKey('AES-256-CBC'), 'AES-256-CBC'))->encryptString('SECRETO-AJENO-8888');

    FichaCifrada::query()->create(['dato' => 'legible-uno', 'nota' => 'legible-dos']);
    DB::table('fichas_cifradas')->insert([
        ['id' => 2, 'dato' => 'SECRETO-PLANO-7777', 'nota' => null, 'publico' => 'x'],
        ['id' => 3, 'dato' => $ajeno, 'nota' => '', 'publico' => 'SECRETO-PUBLICO'],
        ['id' => 4, 'dato' => null, 'nota' => 'SECRETO-NOTA-9999', 'publico' => null],
    ]);

    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => [FichaCifrada::class]])
        ->expectsOutputToContain('fichas_cifradas.dato: 2 ilegible(s) de 3 con valor')
        ->expectsOutputToContain('fichas_cifradas.nota: 1 ilegible(s) de 2 con valor')
        ->doesntExpectOutputToContain('SECRETO')
        ->doesntExpectOutputToContain('legible-')
        ->doesntExpectOutputToContain('7777')
        ->doesntExpectOutputToContain('9999')
        ->doesntExpectOutputToContain(substr($ajeno, 20, 24))
        ->doesntExpectOutputToContain('fichas_cifradas.publico')
        ->assertExitCode(1);

    // Lee con el query builder, no hidrata el modelo: el cast no se ejecuta.
    Event::assertNotDispatched(CifradoIlegible::class);
    expect($logs)->toBeEmpty();
});

it('sale 0 y lo dice cuando todo se descifra', function () {
    FichaCifrada::query()->create(['dato' => 'uno', 'nota' => 'dos']);
    FichaCifrada::query()->create(['dato' => null, 'nota' => '']);

    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => [FichaCifrada::class]])
        ->expectsOutputToContain('fichas_cifradas.dato: 0 ilegible(s) de 1 con valor')
        ->expectsOutputToContain('fichas_cifradas.nota: 0 ilegible(s) de 1 con valor')
        ->expectsOutputToContain('se puede activar hefesto-shared.cifrado.estricto')
        ->assertExitCode(0);
});

it('cuenta igual con el modo estricto encendido', function () {
    config(['hefesto-shared.cifrado.estricto' => true, 'logging.default' => 'null']);
    $logs = [];
    Event::listen(MessageLogged::class, function (MessageLogged $e) use (&$logs): void {
        $logs[] = $e;
    });
    DB::table('fichas_cifradas')->insert(['id' => 1, 'dato' => 'SECRETO-PLANO', 'nota' => null, 'publico' => null]);

    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => [FichaCifrada::class]])
        ->expectsOutputToContain('fichas_cifradas.dato: 1 ilegible(s) de 1 con valor')
        ->doesntExpectOutputToContain('SECRETO')
        ->assertExitCode(1);

    expect($logs)->toBeEmpty();
});

it('recorre la tabla en tandas, no de una vez', function () {
    $filas = [];
    for ($i = 1; $i <= 1201; $i++) {
        $filas[] = ['id' => $i, 'dato' => 'plano-'.$i, 'nota' => null, 'publico' => null];
    }
    foreach (array_chunk($filas, 300) as $tanda) {
        DB::table('fichas_cifradas')->insert($tanda);
    }

    $sqls = [];
    DB::listen(function (QueryExecuted $consulta) use (&$sqls): void {
        if (str_starts_with(strtolower(ltrim($consulta->sql)), 'select') && str_contains($consulta->sql, 'fichas_cifradas')) {
            $sqls[] = $consulta->sql;
        }
    });

    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => [FichaCifrada::class]])
        ->expectsOutputToContain('fichas_cifradas.dato: 1201 ilegible(s) de 1201 con valor')
        ->assertExitCode(1);

    expect($sqls)->toHaveCount(3)
        ->and(array_filter($sqls, fn (string $s) => ! str_contains(strtolower($s), 'limit 500')))->toBeEmpty();
});

it('falla sin --modelo', function () {
    $this->artisan('hefesto:cifrado:auditar')
        ->expectsOutputToContain('--modelo')
        ->assertExitCode(1);
});

it('rechaza una clase que no es un modelo Eloquent, sin instanciarla', function () {
    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => [stdClass::class]])
        ->expectsOutputToContain('no es un modelo Eloquent')
        ->assertExitCode(1);

    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => ['No\\Existe\\Clase']])
        ->expectsOutputToContain('no es un modelo Eloquent')
        ->assertExitCode(1);

    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => [ModeloAbstracto::class]])
        ->expectsOutputToContain('no es un modelo Eloquent')
        ->assertExitCode(1);
});

it('valida toda la lista antes de leer la base', function () {
    FichaCifrada::query()->create(['dato' => 'uno', 'nota' => null]);

    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => [FichaCifrada::class, NoInstanciable::class]])
        ->expectsOutputToContain('no es un modelo Eloquent')
        ->doesntExpectOutputToContain('fichas_cifradas.')
        ->assertExitCode(1);
});
```

**Verificación:**
- Rojo: `bash $S/verificar.sh shared-cifrado-falla-cerrado 3 --rojo '~/bin/carga-segura cifrado-t3 -- vendor/bin/pest tests/Console/AuditarCifradoCommandTest.php tests/Casts'`
- Verde: `bash $S/verificar.sh shared-cifrado-falla-cerrado 3 '~/bin/carga-segura cifrado-t3 -- vendor/bin/pest tests/Console/AuditarCifradoCommandTest.php tests/Casts'`
- PHPStan acotado a lo tocado (liviano, no la suite): `bash $S/verificar.sh shared-cifrado-falla-cerrado 3 '~/bin/carga-segura cifrado-t3-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress src/Casts src/Console/AuditarCifradoCommand.php src/HefestoSharedServiceProvider.php'`

**Criterios de aceptación:** conteos exactos; ningún valor, fragmento ni columna no cifrada en la salida; recorre en
tandas de 500 (exactamente 3 selects con `limit 500` para 1201 filas); valida toda la lista (clase existente, subclase
de Model e instanciable) antes de instanciar o leer; no dispara el cast; sale 1 si hay ilegibles y 0 si no.

## Tarea 4: README y CHANGELOG

**Archivos:** `README.md`, `CHANGELOG.md`. Nada más.

**CHANGELOG** (dentro de `## [Sin publicar]`, que ya anuncia la 0.3.0; entra en la minor, NO cambia el encabezado de
versión): en `### Seguridad` (que ya existe; agregar al principio de la lista) una entrada que diga que
`EncryptedSeguro` ya no cae al valor crudo en silencio: registra un aviso (modelo, atributo, clave primaria; nunca el
valor) y emite `Casts\CifradoIlegible`; y que existe el modo estricto `hefesto-shared.cifrado.estricto`
(`HEFESTO_CIFRADO_ESTRICTO`, por omisión `false`) que lanza `Casts\CifradoIlegibleException`. En una sección
`### Añadido` (crearla si no existe, después de `### Seguridad`) el comando `hefesto:cifrado:auditar` y el tag
`hefesto-shared-config`. Indicar que el por omisión no cambia y que el estricto por omisión queda para una mayor.

**README:**
- En la tabla de «Qué expone»: fila `Casts\` → `EncryptedSeguro` (cifra en reposo; lee en claro las filas heredadas
  con aviso y evento `CifradoIlegible`; modo estricto opcional). Fila `Console\` → sumar `hefesto:cifrado:auditar`.
- Nueva subsección bajo `## Uso`, `### Cifrado en reposo: EncryptedSeguro o CifradoCast`, con:
  1. La diferencia: `Privacidad\CifradoCast` reconoce el ciphertext por la forma del payload y truena si no valida
     (falla cerrado); `Casts\EncryptedSeguro` devuelve el crudo ante cualquier fallo (falla abierto) salvo en modo
     estricto, y ahora deja aviso y evento.
  2. Para secretos (semillas TOTP, tokens, claves de API): usar `CifradoCast` o `EncryptedSeguro` con el modo estricto.
     Nunca `EncryptedSeguro` en modo por omisión.
  3. Cómo activar el estricto: `php artisan hefesto:cifrado:auditar --modelo='App\Models\Usuario' --modelo=...`
     hasta que salga 0 (recifrar o corregir lo que reporte), después `HEFESTO_CIFRADO_ESTRICTO=true` en `.env`
     (y en `.env.example` si el sistema usa `AssertEnvExampleCompleto` con la config publicada).
  4. Cómo contar en producción: escuchar `Hefesto\Shared\Casts\CifradoIlegible` (props `modelo`, `atributo`, `clave`).
     Cada lectura de un valor ilegible avisa (el cast no cachea strings), así que una vista con muchas filas
     heredadas genera muchos avisos.
  5. Aviso de traza: la excepción estricta no lleva el valor en el mensaje, pero la traza de PHP incluye los
     argumentos de `get()` si `zend.exception_ignore_args = Off`. En producción debe estar en `On` (es el valor de
     `php.ini-production`) y `APP_DEBUG=false`.
  6. La clave primaria va en el aviso, en el evento y en el mensaje de la excepción estricta (que llega al rastreador
     de errores: GlitchTip/Sentry/Flare): si un modelo usa como clave un dato personal (un RUT), queda en esos tres.
  7. El comando lee la tabla con el query builder, sin scopes globales: cuenta también las filas con soft delete.

**Verificación (sin rojo: es documentación):**
`bash $S/verificar.sh shared-cifrado-falla-cerrado 4 'grep -q "hefesto:cifrado:auditar" README.md && grep -q "CifradoCast" README.md && grep -q "exception_ignore_args" README.md && grep -q "HEFESTO_CIFRADO_ESTRICTO" CHANGELOG.md && grep -q "CifradoIlegible" CHANGELOG.md'`

## Verificación final (régimen del 2-dic; la corre el ARQUITECTO, no el constructor)

Locales, por carga-segura, cada uno como entrada `final`:
- `bash $S/verificar.sh shared-cifrado-falla-cerrado final '~/bin/carga-segura cifrado-pint -- vendor/bin/pint --test'`
- `bash $S/verificar.sh shared-cifrado-falla-cerrado final '~/bin/carga-segura cifrado-audit -- composer audit --no-dev --format=plain'`
- `bash $S/verificar.sh shared-cifrado-falla-cerrado final '~/bin/carga-segura cifrado-fuzzer -- red-team-fuzzer .'`
- `bash $S/verificar.sh shared-cifrado-falla-cerrado final '~/bin/carga-segura cifrado-upd -- universal-pattern-detector --with-semgrep .'`

Remota (cuando vuelva GitHub Actions; hoy bloqueado por pago desde 05:17), con HEAD empujado y el PR a develop abierto:
`GH_TOKEN="$(gh auth token --user buguenocesar92)" bash $S/verificar.sh shared-cifrado-falla-cerrado final '/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado/.superpowers/minimax/shared-cifrado-falla-cerrado/evidencia-pr.sh hefesto-laravel-shared <PR>'`
(copia endurecida del script común: `set -euo pipefail`, falla si `gh pr checks --json bucket` sale ≠ 0 o devuelve
vacío, que es lo que pasa con un 403 por límite de API).

PHPStan nivel 8 completo y la suite Pest completa NO se corren en el Xeon: los corre el CI del PR
(`.github/workflows/ci.yml`): job «Pint + PHPStan + Pest» (SQLite, más `composer audit`), job «Pest sobre MariaDB» y
job «Pest sobre PostgreSQL», cada uno con su paso «La corrida usó ... de verdad». Esa es la evidencia de PHPStan y Pest
completos.

## Crítica del plan

- Ronda 1 (Opus solo lectura, revisor-rama; Copilot sin créditos): CRITICA: OBJECIONES (11). Aplicadas todas:
  log total vacío y sin Throwable (1), ningún otro evento propio (2), el comando no loguea (3), tandas exactas con
  `limit 500` (4), validación instanciable y de toda la lista con fixtures (5), lectura con `filter_var` (6), `esLegible`
  con no-string (7), evidencia remota endurecida (8), conteo de la Tarea 1 (9), ruta del php.ini (10), clave primaria en
  excepción/rastreador y soft deletes en el README (11).
- Ronda 2: OBJECIONES (2): literal viejo de evidencia remota con verde falso (quitado; manda el script endurecido) y
  orden de imports para Pint (corregido + permiso de pint sobre sus archivos). Aplicadas.

## Fuera de alcance

- Cambiar a estricto por omisión (lo propone dev-86 a César para la próxima versión mayor).
- Cambiar `set()` de EncryptedSeguro, `CifradoCast` o el formato del ciphertext.
- Recifrar datos (el comando solo cuenta).
- Tocar laravel-muni-mfa u otros repos; publicar un tag (los tags son de César); merge a develop o main.
- Deduplicar avisos por request o muestrear el log.

PLAN_LISTO
