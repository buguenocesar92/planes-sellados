# Plan `shared-cifrado-mayor`: EncryptedSeguro falla cerrado por omisión (versión incompatible 0.4.0)

- Repo: buguenocesar92/hefesto-laravel-shared (Hefesto, cuenta personal).
- Worktree: `/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor`, rama `feature/cifrado-mayor-falla-cerrado`,
  creada desde `feature/cifrado-falla-cerrado` (8be3557, PR #16, slug `shared-cifrado-falla-cerrado`).
- **Base: `be34fd6` (`develop` con el #16 fusionado, 4-dic).** Retomado por [e595f7], porque la sesión dev-8c murió.
  La rama estaba en `8be3557` (cabeza del #16) y llegó a `be34fd6` con `git merge origin/develop` (fast-forward).
  Regla de dev-8e: **sin rebase ni force push**. El PR es el borrador #17 a `develop`.
- **Zona sensible (cifrado).** Construye **Codex** con la opción B: Codex edita en sandbox, y un script determinista
  corre los `verificar.sh` y hace el commit. Revisa **Opus**.
  **Excepción de César del 4-dic, comunicada por dev-8e:** Copilot agotó su cuota mensual (402) y Gemini no tiene
  cuota. Hasta el 8-dic basta con que Codex construya y Opus apruebe. La confirmación queda pendiente con Gemini y la
  excepción se escribe en el PR. No se reintenta Copilot. Este plan nunca lo construye MiniMax. Si Codex no tiene
  cuota, construye sonnet y se declara; en ese caso Opus ya no es independiente, porque es la misma casa, y hace falta
  una decisión nueva.
- Decisión de César (vía Brain y dev-8e, 3-dic) y del coordinador dev-b6 (3-dic): fallar cerrado por omisión; **sin
  opt-out global**; opt-out solo por columna, explícito en el cast, con aviso sin el valor.

## Objetivo

En la próxima versión incompatible de hefesto/laravel-shared, `Casts\EncryptedSeguro` lanza
`CifradoIlegibleException` ante un valor que no se puede descifrar, en vez de devolver el valor crudo. Una columna
puede declararse tolerante de forma explícita (`EncryptedSeguro::TOLERANTE`); esa columna conserva el comportamiento
anterior y deja aviso y evento. La config global `hefesto-shared.cifrado.estricto` de la 0.3.0 desaparece. El comando
`hefesto:cifrado:auditar` queda listo para que cada sistema consumidor cuente sus valores ilegibles antes de subir.

## Diagnóstico

Sobre `be34fd6` (develop con la minor del #16):

- `src/Casts/EncryptedSeguro.php:43-60` — `get()`: ante `DecryptException` llama a `reportarIlegible()` (aviso + evento)
  y lanza solo si `config('hefesto-shared.cifrado.estricto')` es verdadero (`:54`); si no, devuelve `$value` crudo
  (`:58`). Esa rama es la que pasa a ser la excepción por omisión.
- `src/Casts/EncryptedSeguro.php:63-77` — `reportarIlegible()`: `Log::warning` con `modelo`, `atributo`, `clave` y
  `event(new CifradoIlegible(...))`. El mensaje del aviso dice «se devuelve el valor crudo», falso cuando lanza.
- `src/Casts/EncryptedSeguro.php:38` — la clase no tiene constructor: no acepta parámetros de cast. Laravel instancia
  los casts con parámetros con `new $castType(...$arguments)` tras `explode(',', …)` de lo que sigue a `:`
  (`vendor/laravel/framework/src/Illuminate/Database/Eloquent/Concerns/HasAttributes.php:1930-1951`, Laravel
  v13.45.0). Ese es el punto de entrada del opt-out por columna.
- `src/Casts/EncryptedSeguro.php:85-96` — `columnasDe()` ya reconoce `EncryptedSeguro::class.':…'`: el comando sigue
  contando las columnas tolerantes.
- `src/Casts/CifradoIlegible.php:6-14` — evento con `modelo`, `atributo`, `clave`; no distingue columna tolerante.
- `src/Casts/CifradoIlegibleException.php:8-23` — extiende `RuntimeException`. El código de los consumidores que ya
  atrapa `Illuminate\Contracts\Encryption\DecryptException` (el contrato que lanza el cast nativo `encrypted`) no la
  atrapa.
- `config/hefesto-shared.php:16-22` — única clave del archivo: `cifrado.estricto` (`HEFESTO_CIFRADO_ESTRICTO`).
- `src/HefestoSharedServiceProvider.php` (diff de la minor: `mergeConfigFrom(... 'hefesto-shared')` y el tag de
  publicación `hefesto-shared-config`) — solo existen para esa clave.
- `src/Console/AuditarCifradoCommand.php:24-98` — revisión del comando contra lo que pide la decisión:
  - solo lectura: **sí** (query builder, `chunkById(500)`, sin hidratar modelos: `:63-81`), pero ningún test lo
    prueba contra sentencias de escritura;
  - por modelo y columna: **no del todo**, imprime `tabla.columna` (`:84`), sin la clase del modelo: dos modelos
    sobre la misma tabla salen iguales;
  - sin imprimir valores: **sí** (`:84`, solo conteos);
  - salida apta para informe: **a medias**, texto libre sin forma estable; no hay salida estructurada;
  - código ≠ 0 con ilegibles: **sí** (`:97`), pero también sale 1 por error de uso (`:31`, `:41`): un script del
    consumidor no distingue «hay ilegibles» de «lo llamé mal»;
  - no separa texto plano heredado de texto cifrado con otra clave. Esa diferencia decide qué hacer (recifrar vs
    `previous_keys`) y evita el error grave de recifrar un ciphertext ajeno (queda cifrado dos veces).
    `Privacidad\CifradoCast::estaCifrado()` (`src/Privacidad/CifradoCast.php:115-134`) ya reconoce la forma del
    payload (`iv`, `value`, `mac`): se reutiliza;
  - el mensaje de éxito (`:90`) habla de «activar el estricto», que deja de existir.
  - **Conclusión: no alcanza tal cual; se completa en la Tarea 2.**
- Tests de la minor que dependen del comportamiento viejo y se reemplazan:
  `tests/Casts/EncryptedSeguroTest.php` (lee en claro una fila heredada por omisión),
  `tests/Casts/EncryptedSeguroEstrictoTest.php` (todo el archivo gira en torno a la config) y
  `tests/Console/AuditarCifradoCommandTest.php` (formato de salida y códigos).
- Consumidores con tests que fijan el comportamiento viejo (fuera de este repo, ver «Paso operativo»):
  `calify-fit-api`, `hefesto-cotizador` y `hefesto-scaffold`, cada uno en `tests/Feature/EncryptedSeguroTest.php`
  («una fila vieja en texto plano se sigue leyendo», sobre `origin/develop`). Al subir a 0.4.0 ese test se rompe a
  propósito: la guía dice cómo cambiarlo.
- Versión: `CHANGELOG.md:8` fija la convención del repo: «en 0.x van en la minor». Tags existentes: v0.1.0, v0.2.0;
  la 0.3.0 la publica el #16 (aviso + conteo, sin ruptura). Por eso la versión incompatible es **0.4.0** (SemVer
  §4: en 0.y.z, una ruptura sube la y). Declarar 1.0.0 sería comprometer estable la API pública entera del paquete:
  esa decisión es de César y no se toma en este carril. Si César prefiere 1.0.0, cambia solo el número en la Tarea 3.
- Orden obligatorio de publicación: 0.3.0 (con el comando) **antes** que 0.4.0. Los consumidores cuentan con la
  0.3.0 instalada, donde nada se rompe todavía; recién con el conteo en 0 suben a la 0.4.0. Las restricciones
  `^0.1`/`^0.2` de los consumidores no toman la 0.4.0 solas (caret en 0.x fija la minor).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** El opt-out es un parámetro del cast que Laravel ya soporta
  (`Clase:opcion`) y produce dos ramas en un solo método (lanzar o devolver crudo con aviso): no hay tres variantes ni
  un acoplamiento probado que justifique Strategy o State. Clasificar el valor ilegible en el comando son dos
  casos con una función existente (`CifradoCast::estaCifrado`).

## Datos de cliente: no

Ningún dato de cliente entra en este plan, en los tests ni en la crítica. Los tests usan textos ficticios
(`SECRETO-…`) y claves generadas en el momento.

## Decisiones

1. **Sin opt-out global (decisión del coordinador).** Un interruptor global apagaría la protección para todas las
   columnas, incluidas las de secretos, y quedaría olvidado en el `.env`. El opt-out es por columna:
   `'columna' => EncryptedSeguro::TOLERANTE` (igual a `EncryptedSeguro::class.':tolerante'`). Se ve en el código del
   modelo, se revisa en el diff y no cubre las demás columnas.
2. **El opt-out avisa que es inseguro.** Cada lectura tolerante de un valor ilegible deja `Log::warning` con el
   mensaje fijo `EncryptedSeguro::AVISO_TOLERANTE` y el contexto `['modelo', 'atributo', 'clave']`, y el evento
   `CifradoIlegible` con `tolerante: true`. Nunca el valor ni el ciphertext. La guía lo presenta como transitorio.
3. **Opción desconocida = error.** `EncryptedSeguro::class.':tolerant'` (o `':'` vacío) lanza
   `InvalidArgumentException` al instanciar el cast: un error de tipeo no puede dejar la columna en un modo que nadie
   pidió. Falla cerrado.
4. **La config `hefesto-shared.cifrado.estricto` se elimina**, junto con `config/hefesto-shared.php`, su
   `mergeConfigFrom` y el tag `hefesto-shared-config`. El cast no la lee. Si un sistema la dejó publicada o en su
   `.env`, se ignora; el comando de conteo lo avisa (Tarea 2) y la guía pide borrarla. Se descarta «conservarla e
   ignorarla»: una clave que existe y no hace nada engaña a quien la lee.
5. **Rama estricta: evento sí, log no.** Antes de lanzar se emite `CifradoIlegible` (`tolerante: false`) para que un
   listener pueda contar; no se escribe aviso en el log porque la excepción ya la reporta el manejador de errores
   (evita el doble registro).
6. **`CifradoIlegibleException` extiende `Illuminate\Contracts\Encryption\DecryptException`** (que extiende
   `RuntimeException`): el código que ya atrapa `DecryptException` la atrapa, y sigue siendo `RuntimeException`.
7. **Mensaje exacto de la excepción:**
   `No se pudo descifrar <Clase>::$<atributo> (clave <pk|sin clave>). Revisar con hefesto:cifrado:auditar; ver UPGRADING.md.`
   Sin el valor, sin el ciphertext, sin `previous` (la `DecryptException` original no se encadena).
   Límite conocido (va en la guía): la traza de PHP incluye los argumentos de `get()` si
   `zend.exception_ignore_args=Off`; en producción debe estar en `On` y `APP_DEBUG=false`.
8. **Comando:** salida de texto por modelo y columna, más `--json` estable para el informe; códigos 0 (todo legible),
   1 (hay ilegibles), 2 (uso inválido); separa `texto_plano` de `cifrado_ajeno`.

## Restricciones del constructor

- Constructor: **Codex**; sonnet headless solo si Codex no tiene cuota (declarado en el informe). Nunca MiniMax:
  zona sensible (cifrado). Codex no commitea en worktrees de forma fiable: si su sandbox no deja escribir en el
  git-common-dir, el commit por tarea lo hace el arquitecto con el mismo comando de abajo, sin cambiar el contenido.
- Lee y cumple `.superpowers/minimax/shared-cifrado-mayor/anexo-reglas-20261202.md` (manda sobre los comandos de carga).
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Prohibido inspeccionar procesos ajenos (`ps`, `pgrep`, `top`, `/proc` de otros PID) y contenedores. Prohibido docker.
- Prohibido `gh` en todas sus formas, `gh pr merge`, push, PR, tags, merge a develop o main.
- Prohibido saltar hooks (ninguna opción que los apague), `git stash`, `git reset`, `git add -f .superpowers`, subir
  `CARGA_MAX_*`, editar `verificacion.txt`, `phpstan.neon`, `pint.json`, `.githooks`, `composer.*`, `.github/`,
  `tests/Pest.php`, `tests/TestCase.php`, `~/.local/state` y la skill.
- Los tests de este plan se copian TAL CUAL. No se debilitan ni se renombran; si uno parece mal, escribe `bloqueo.md`
  con el motivo y PARA.
- Puede aplicar `~/bin/carga-segura cifrado-mayor-pint -- vendor/bin/pint <sus archivos>` (orden de imports y
  espacios); eso no cuenta como modificar un test.
- Commit local por tarea, mensaje en español, sin `Co-Authored-By` ni atribución a IA:
  `git -c core.fsmonitor=false commit --only -- <rutas>` (los archivos borrados van en `<rutas>` también).
- NUNCA el valor (ni un fragmento, ni su longitud, ni un hash) en log, evento, mensaje de excepción ni salida del
  comando. Solo: clase del modelo, atributo, clave primaria, tabla, columna y conteos.
- Todo test, lint o PHPStan por `~/bin/carga-segura <nombre> -- <comando>`; siempre con `--` y un comando explícito.
  Nunca la suite completa: solo los archivos que nombra cada tarea.

## Tarea 1: EncryptedSeguro falla cerrado; opt-out por columna; fuera la config global

**Archivos:**
- Modificar `src/Casts/EncryptedSeguro.php` (constructor, constantes, `get()`, docblock; `set()`, `columnasDe()` y
  `esLegible()` no cambian).
- Modificar `src/Casts/CifradoIlegible.php` (agregar `tolerante`).
- Modificar `src/Casts/CifradoIlegibleException.php` (padre `DecryptException` y mensaje).
- Borrar `config/hefesto-shared.php`.
- Modificar `src/HefestoSharedServiceProvider.php`: quitar `mergeConfigFrom(__DIR__.'/../config/hefesto-shared.php', 'hefesto-shared')`
  y el `publishes([... 'hefesto-shared.php' ...], 'hefesto-shared-config')`. Nada más.
- Reemplazar entero `tests/Casts/EncryptedSeguroTest.php`.
- Crear `tests/Casts/EncryptedSeguroToleranteTest.php` y `tests/Casts/EncryptedSeguroRecifradoTest.php`.
- Borrar `tests/Casts/EncryptedSeguroEstrictoTest.php` (su tema, la config, deja de existir; sus casos de valor nunca
  filtrado pasan a los archivos nuevos).

**Contrato:**

```php
namespace Hefesto\Shared\Casts;

use Illuminate\Contracts\Encryption\DecryptException;

/** Un valor de una columna EncryptedSeguro no se pudo descifrar. Nunca lleva el valor. */
final class CifradoIlegible
{
    /** @param class-string $modelo */
    public function __construct(
        public readonly string $modelo,
        public readonly string $atributo,
        public readonly int|string|null $clave,
        public readonly bool $tolerante = false,
    ) {}
}

/** Lectura de una columna EncryptedSeguro que no se pudo descifrar. Nunca lleva el valor. */
final class CifradoIlegibleException extends DecryptException
{
    /** @param class-string $modelo */
    public function __construct(
        public readonly string $modelo,
        public readonly string $atributo,
        public readonly int|string|null $clave,
    ) {
        parent::__construct(sprintf(
            'No se pudo descifrar %s::$%s (clave %s). Revisar con hefesto:cifrado:auditar; ver UPGRADING.md.',
            $modelo,
            $atributo,
            $clave === null ? 'sin clave' : (string) $clave,
        ));
    }
}
```

`EncryptedSeguro`:

```php
public const string OPCION_TOLERANTE = 'tolerante';

/** Cast de una columna que tolera valores ilegibles: opt-out explícito, inseguro, con aviso. */
public const string TOLERANTE = self::class.':'.self::OPCION_TOLERANTE;

public const string AVISO_TOLERANTE = 'EncryptedSeguro: valor no descifrable en una columna tolerante; se devuelve el valor crudo.';

private readonly bool $tolerante;

public function __construct(string ...$opciones)
{
    foreach ($opciones as $opcion) {
        if ($opcion !== self::OPCION_TOLERANTE) {
            throw new \InvalidArgumentException(sprintf(
                'Opción desconocida de EncryptedSeguro: "%s". La única es "%s".',
                $opcion,
                self::OPCION_TOLERANTE,
            ));
        }
    }

    $this->tolerante = $opciones !== [];
}
```

`get()`: `null` y `''` se devuelven tal cual, sin evento ni log. Si `Crypt::decryptString($value)` lanza
`DecryptException`:
- columna tolerante: `Log::warning(self::AVISO_TOLERANTE, ['modelo' => $model::class, 'atributo' => $key, 'clave' => $clave])`,
  `event(new CifradoIlegible($model::class, $key, $clave, tolerante: true))` y `return $value;`
- columna normal: `event(new CifradoIlegible($model::class, $key, $clave))` y
  `throw new CifradoIlegibleException($model::class, $key, $clave);` (sin log, sin `previous`).
- `$clave` = `$model->getKey()` si es `int|string`, si no `null` (igual que hoy).
- Ninguna lectura de `config()`.
- Docblock de la clase: reescribir para decir que falla cerrado por omisión, qué hace `TOLERANTE` y que es
  transitorio e inseguro; quitar «degrada con elegancia» y la referencia a la config.

**Test 1 — `tests/Casts/EncryptedSeguroTest.php` (reemplazo completo):**

```php
<?php

use Hefesto\Shared\Casts\CifradoIlegible;
use Hefesto\Shared\Casts\CifradoIlegibleException;
use Hefesto\Shared\Casts\EncryptedSeguro;
use Illuminate\Contracts\Encryption\DecryptException;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Encryption\Encrypter;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Schema;

/**
 * EncryptedSeguro falla cerrado por omisión (0.4.0): lo que no se descifra
 * lanza CifradoIlegibleException. Nunca devuelve el valor crudo ni null, y
 * nunca deja el valor en el mensaje, el log ni el evento.
 */
beforeEach(function () {
    Schema::dropIfExists('fichas_de_prueba');
    Schema::create('fichas_de_prueba', function ($tabla) {
        $tabla->id();
        $tabla->text('dato')->nullable();
    });
});

/** Modelo mínimo con la columna en el modo por omisión. */
function fichaDePrueba(): Model
{
    return new class extends Model
    {
        protected $table = 'fichas_de_prueba';

        public $timestamps = false;

        protected $guarded = [];

        protected $casts = ['dato' => EncryptedSeguro::class];
    };
}

/** Lee el atributo y devuelve la excepción, o null si no lanzó. */
function lecturaQueFalla(Model $ficha): ?CifradoIlegibleException
{
    try {
        $ficha->getAttribute('dato');
    } catch (CifradoIlegibleException $e) {
        return $e;
    }

    return null;
}

/** @return ArrayObject<int, MessageLogged> */
function capturarLogs(): ArrayObject
{
    config(['logging.default' => 'null']);
    $logs = new ArrayObject;
    Event::listen(MessageLogged::class, function (MessageLogged $evento) use ($logs): void {
        $logs->append($evento);
    });

    return $logs;
}

function ciphertextDeOtraClave(string $claro): string
{
    return (new Encrypter(Encrypter::generateKey('AES-256-CBC'), 'AES-256-CBC'))->encryptString($claro);
}

it('devuelve el mismo texto que se guardó', function () {
    $ficha = fichaDePrueba()->newInstance(['dato' => '12.345.678-5']);
    $ficha->save();

    expect($ficha->fresh()->dato)->toBe('12.345.678-5');
});

it('deja el dato cifrado en la base, no en texto plano', function () {
    $ficha = fichaDePrueba()->newInstance(['dato' => 'Domicilio del cliente 123']);
    $ficha->save();

    $enLaBase = (string) DB::table('fichas_de_prueba')->where('id', $ficha->id)->value('dato');

    expect($enLaBase)
        ->not->toBe('Domicilio del cliente 123')
        ->not->toContain('Domicilio')
        ->not->toContain('cliente');
});

it('deja pasar null y la cadena vacía sin cifrarlos, sin lanzar ni emitir', function (?string $vacio) {
    Event::fake([CifradoIlegible::class]);
    $ficha = fichaDePrueba()->newInstance(['dato' => $vacio]);
    $ficha->save();

    expect(DB::table('fichas_de_prueba')->where('id', $ficha->id)->value('dato'))->toBe($vacio)
        ->and($ficha->fresh()->dato)->toBe($vacio);
    Event::assertNotDispatched(CifradoIlegible::class);
})->with([
    'null' => [null],
    'cadena vacía' => [''],
]);

it('por omisión, una fila en texto plano lanza CifradoIlegibleException sin el valor', function () {
    DB::table('fichas_de_prueba')->insert(['id' => 51, 'dato' => 'SECRETO-PLANO-5151']);

    $ficha = fichaDePrueba()->newQuery()->find(51);
    $excepcion = lecturaQueFalla($ficha);

    expect($excepcion)->toBeInstanceOf(CifradoIlegibleException::class)
        ->and($excepcion)->toBeInstanceOf(DecryptException::class)
        ->and($excepcion->getMessage())->toBe(sprintf(
            'No se pudo descifrar %s::$dato (clave 51). Revisar con hefesto:cifrado:auditar; ver UPGRADING.md.',
            $ficha::class,
        ))
        ->and($excepcion->getPrevious())->toBeNull()
        ->and($excepcion->modelo)->toBe($ficha::class)
        ->and($excepcion->atributo)->toBe('dato')
        ->and($excepcion->clave)->toBe(51);
});

it('por omisión, un ciphertext de otra clave lanza sin filtrar el ciphertext', function () {
    Event::fake([CifradoIlegible::class]);
    $ajeno = ciphertextDeOtraClave('SECRETO-AJENO');
    DB::table('fichas_de_prueba')->insert(['id' => 52, 'dato' => $ajeno]);

    $excepcion = lecturaQueFalla(fichaDePrueba()->newQuery()->find(52));

    expect($excepcion)->toBeInstanceOf(CifradoIlegibleException::class)
        ->and($excepcion->getMessage())
        ->not->toContain('SECRETO')
        ->not->toContain(substr($ajeno, 20, 24))
        ->not->toContain(substr($ajeno, -24));
    Event::assertDispatchedTimes(CifradoIlegible::class, 1);
    Event::assertDispatched(CifradoIlegible::class, fn (CifradoIlegible $e): bool => $e->atributo === 'dato'
        && $e->tolerante === false
        && ! str_contains(serialize($e), 'SECRETO')
        && ! str_contains(serialize($e), substr($ajeno, 20, 24)));
});

it('por omisión, un ciphertext de esta clave manipulado (otro value, mismo MAC) lanza sin filtrarlo', function () {
    Event::fake([CifradoIlegible::class]);
    $payload = json_decode(base64_decode(Crypt::encryptString('SECRETO-MANIPULADO')), true);
    $payload['value'] = base64_encode(random_bytes(32));
    $manipulado = base64_encode((string) json_encode($payload));
    DB::table('fichas_de_prueba')->insert(['id' => 53, 'dato' => $manipulado]);

    $excepcion = lecturaQueFalla(fichaDePrueba()->newQuery()->find(53));

    expect($excepcion)->toBeInstanceOf(CifradoIlegibleException::class)
        ->and($excepcion->getMessage())
        ->not->toContain('SECRETO')
        ->not->toContain(substr($manipulado, 20, 24));
    Event::assertDispatchedTimes(CifradoIlegible::class, 1);
    Event::assertDispatched(CifradoIlegible::class, fn (CifradoIlegible $e): bool => $e->tolerante === false
        && ! str_contains(serialize($e), substr($manipulado, 20, 24)));
});

it('la excepción también corta la serialización del modelo', function () {
    DB::table('fichas_de_prueba')->insert(['id' => 54, 'dato' => 'SECRETO-PLANO-5454']);
    $ficha = fichaDePrueba()->newQuery()->find(54);

    expect(fn () => $ficha->toArray())->toThrow(CifradoIlegibleException::class);
});

it('emite CifradoIlegible una vez, no tolerante y sin el valor, y no escribe en el log', function () {
    Event::fake([CifradoIlegible::class]);
    $logs = capturarLogs();
    DB::table('fichas_de_prueba')->insert(['id' => 53, 'dato' => 'SECRETO-PLANO-5353']);

    $ficha = fichaDePrueba()->newQuery()->find(53);

    expect(lecturaQueFalla($ficha))->toBeInstanceOf(CifradoIlegibleException::class);
    Event::assertDispatchedTimes(CifradoIlegible::class, 1);
    Event::assertDispatched(CifradoIlegible::class, function (CifradoIlegible $evento) use ($ficha): bool {
        return $evento->modelo === $ficha::class
            && $evento->atributo === 'dato'
            && $evento->clave === 53
            && $evento->tolerante === false
            && ! str_contains(serialize($evento), 'SECRETO')
            && ! str_contains(serialize($evento), '5353');
    });
    expect($logs->getArrayCopy())->toBeEmpty();
});

it('ignora la config hefesto-shared.cifrado.estricto de la 0.3.0: igual lanza', function (mixed $valor) {
    config(['hefesto-shared.cifrado.estricto' => $valor]);
    DB::table('fichas_de_prueba')->insert(['id' => 55, 'dato' => 'SECRETO-PLANO-5555']);

    expect(lecturaQueFalla(fichaDePrueba()->newQuery()->find(55)))->toBeInstanceOf(CifradoIlegibleException::class);
})->with([
    'false' => [false],
    'string false' => ['false'],
    'cero' => ['0'],
]);

it('no registra la config hefesto-shared ni su tag de publicación', function () {
    expect(config('hefesto-shared'))->toBeNull()
        ->and(\Illuminate\Support\ServiceProvider::pathsToPublish(null, 'hefesto-shared-config'))->toBe([]);
});

it('lee normal lo cifrado, null y la cadena vacía sin emitir nada', function () {
    Event::fake([CifradoIlegible::class]);
    $ficha = fichaDePrueba()->newInstance(['dato' => 'legible']);
    $ficha->save();
    DB::table('fichas_de_prueba')->insert([['id' => 44, 'dato' => null], ['id' => 45, 'dato' => '']]);

    expect($ficha->fresh()->dato)->toBe('legible')
        ->and(fichaDePrueba()->newQuery()->find(44)->dato)->toBeNull()
        ->and(fichaDePrueba()->newQuery()->find(45)->dato)->toBe('');
    Event::assertNotDispatched(CifradoIlegible::class);
});

it('rechaza una opción desconocida del cast', function (string $opcion) {
    expect(fn () => new EncryptedSeguro($opcion))
        ->toThrow(InvalidArgumentException::class, sprintf('Opción desconocida de EncryptedSeguro: "%s".', $opcion));
})->with([
    'tipeo' => ['tolerant'],
    'vacía' => [''],
    'mayúscula' => ['Tolerante'],
]);

it('expone el cast tolerante como constante', function () {
    expect(EncryptedSeguro::TOLERANTE)->toBe(EncryptedSeguro::class.':tolerante')
        ->and(new EncryptedSeguro)->toBeInstanceOf(EncryptedSeguro::class)
        ->and(new EncryptedSeguro('tolerante'))->toBeInstanceOf(EncryptedSeguro::class);
});
```

**Test 2 — `tests/Casts/EncryptedSeguroToleranteTest.php` (nuevo):**

```php
<?php

use Hefesto\Shared\Casts\CifradoIlegible;
use Hefesto\Shared\Casts\CifradoIlegibleException;
use Hefesto\Shared\Casts\EncryptedSeguro;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Encryption\Encrypter;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Schema;

/**
 * Opt-out por columna: solo la columna declarada con EncryptedSeguro::TOLERANTE
 * devuelve el crudo, y cada vez deja aviso y evento sin el valor. Las demás
 * columnas del mismo modelo siguen fallando cerrado.
 */
beforeEach(function () {
    Schema::dropIfExists('fichas_mixtas');
    Schema::create('fichas_mixtas', function ($tabla) {
        $tabla->id();
        $tabla->text('a')->nullable();
        $tabla->text('b')->nullable();
    });
});

/** Columna `a` tolerante (opt-out explícito); columna `b` por omisión. */
function fichaMixta(): Model
{
    return new class extends Model
    {
        protected $table = 'fichas_mixtas';

        public $timestamps = false;

        protected $guarded = [];

        protected $casts = [
            'a' => EncryptedSeguro::TOLERANTE,
            'b' => EncryptedSeguro::class,
        ];
    };
}

/** @return ArrayObject<int, MessageLogged> */
function logsDeFichaMixta(): ArrayObject
{
    config(['logging.default' => 'null']);
    $logs = new ArrayObject;
    Event::listen(MessageLogged::class, function (MessageLogged $evento) use ($logs): void {
        $logs->append($evento);
    });

    return $logs;
}

function textoDeLogsDeFichaMixta(ArrayObject $logs): string
{
    return json_encode(array_map(
        fn (MessageLogged $e) => [$e->level, $e->message, $e->context],
        $logs->getArrayCopy(),
    ), JSON_THROW_ON_ERROR | JSON_INVALID_UTF8_SUBSTITUTE | JSON_UNESCAPED_SLASHES);
}

it('con opt-out en A, A no lanza; B, sin declaración, sí lanza en el mismo modelo', function () {
    DB::table('fichas_mixtas')->insert(['id' => 61, 'a' => 'SECRETO-A-6161', 'b' => 'SECRETO-B-6262']);

    $ficha = fichaMixta()->newQuery()->find(61);

    expect($ficha->a)->toBe('SECRETO-A-6161')
        ->and(fn () => $ficha->b)->toThrow(CifradoIlegibleException::class);
});

it('la columna tolerante deja un aviso con modelo y columna, sin el valor, y el evento tolerante', function () {
    Event::fake([CifradoIlegible::class]);
    $logs = logsDeFichaMixta();
    DB::table('fichas_mixtas')->insert(['id' => 63, 'a' => 'SECRETO-A-6363', 'b' => null]);

    $ficha = fichaMixta()->newQuery()->find(63);

    expect($ficha->a)->toBe('SECRETO-A-6363')
        ->and($logs)->toHaveCount(1)
        ->and($logs[0]->level)->toBe('warning')
        ->and($logs[0]->message)->toBe(EncryptedSeguro::AVISO_TOLERANTE)
        ->and($logs[0]->context)->toBe(['modelo' => $ficha::class, 'atributo' => 'a', 'clave' => 63])
        ->and(textoDeLogsDeFichaMixta($logs))->not->toContain('SECRETO')->not->toContain('6363');

    Event::assertDispatchedTimes(CifradoIlegible::class, 1);
    Event::assertDispatched(CifradoIlegible::class, function (CifradoIlegible $evento) use ($ficha): bool {
        return $evento->modelo === $ficha::class
            && $evento->atributo === 'a'
            && $evento->clave === 63
            && $evento->tolerante === true
            && ! str_contains(serialize($evento), 'SECRETO')
            && ! str_contains(serialize($evento), '6363');
    });
});

it('la columna tolerante no filtra el ciphertext de otra clave en el log ni en el evento', function () {
    Event::fake([CifradoIlegible::class]);
    $logs = logsDeFichaMixta();
    $ajeno = (new Encrypter(Encrypter::generateKey('AES-256-CBC'), 'AES-256-CBC'))->encryptString('SECRETO-AJENO');
    DB::table('fichas_mixtas')->insert(['id' => 64, 'a' => $ajeno, 'b' => null]);

    expect(fichaMixta()->newQuery()->find(64)->a)->toBe($ajeno);

    expect(textoDeLogsDeFichaMixta($logs))->toContain('"atributo":"a"')
        ->not->toContain('SECRETO')
        ->not->toContain(substr($ajeno, 20, 24))
        ->not->toContain(substr($ajeno, -24));
    Event::assertDispatchedTimes(CifradoIlegible::class, 1);
    Event::assertDispatched(CifradoIlegible::class, fn (CifradoIlegible $e): bool => $e->atributo === 'a'
        && $e->tolerante === true
        && ! str_contains(serialize($e), substr($ajeno, 20, 24)));
});

it('la columna estricta B no deja el valor en ningún log ni evento al lanzar', function () {
    Event::fake([CifradoIlegible::class]);
    $logs = logsDeFichaMixta();
    DB::table('fichas_mixtas')->insert(['id' => 65, 'a' => null, 'b' => 'SECRETO-B-6565']);

    $ficha = fichaMixta()->newQuery()->find(65);

    expect(fn () => $ficha->b)->toThrow(CifradoIlegibleException::class)
        ->and($logs->getArrayCopy())->toBeEmpty();
    Event::assertDispatched(CifradoIlegible::class, fn (CifradoIlegible $e): bool => $e->atributo === 'b'
        && $e->tolerante === false
        && ! str_contains(serialize($e), 'SECRETO'));
});

it('la columna tolerante con valores legibles, null y vacío no avisa ni emite', function () {
    Event::fake([CifradoIlegible::class]);
    $logs = logsDeFichaMixta();
    $ficha = fichaMixta()->newInstance(['a' => 'legible-a', 'b' => 'legible-b']);
    $ficha->save();
    DB::table('fichas_mixtas')->insert([['id' => 66, 'a' => null, 'b' => null], ['id' => 67, 'a' => '', 'b' => '']]);

    expect($ficha->fresh()->a)->toBe('legible-a')
        ->and($ficha->fresh()->b)->toBe('legible-b')
        ->and(fichaMixta()->newQuery()->find(66)->a)->toBeNull()
        ->and(fichaMixta()->newQuery()->find(67)->a)->toBe('');
    Event::assertNotDispatched(CifradoIlegible::class);
    expect($logs->getArrayCopy())->toBeEmpty();
});

it('la columna tolerante igual cifra al escribir', function () {
    $ficha = fichaMixta()->newInstance(['a' => 'claro-a']);
    $ficha->save();

    $crudo = (string) DB::table('fichas_mixtas')->where('id', $ficha->id)->value('a');

    expect($crudo)->not->toContain('claro')
        ->and(Crypt::decryptString($crudo))->toBe('claro-a');
});
```

**Test 3 — `tests/Casts/EncryptedSeguroRecifradoTest.php` (nuevo):**

```php
<?php

use Hefesto\Shared\Casts\CifradoIlegible;
use Hefesto\Shared\Casts\CifradoIlegibleException;
use Hefesto\Shared\Casts\EncryptedSeguro;
use Illuminate\Contracts\Encryption\DecryptException;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Encryption\Encrypter;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Schema;

/**
 * Re-cifrado: las dos salidas de la guía de migración, probadas.
 * 1) Rotación de APP_KEY con previous_keys: se lee sin lanzar y, al volver a
 *    guardar, queda cifrado con la clave nueva.
 * 2) Fila heredada en texto plano: se lee por una columna tolerante, se vuelve
 *    a guardar cifrada y después se lee en el modo por omisión.
 */
beforeEach(function () {
    Schema::dropIfExists('fichas_recifrables');
    Schema::create('fichas_recifrables', function ($tabla) {
        $tabla->id();
        $tabla->text('dato')->nullable();
    });
});

function fichaRecifrable(): Model
{
    return new class extends Model
    {
        protected $table = 'fichas_recifrables';

        public $timestamps = false;

        protected $guarded = [];

        protected $casts = ['dato' => EncryptedSeguro::class];
    };
}

function fichaRecifrableTolerante(): Model
{
    return new class extends Model
    {
        protected $table = 'fichas_recifrables';

        public $timestamps = false;

        protected $guarded = [];

        protected $casts = ['dato' => EncryptedSeguro::TOLERANTE];
    };
}

it('con previous_keys lee lo cifrado con la clave anterior y al guardar recifra con la nueva', function () {
    $vieja = Encrypter::generateKey('AES-256-CBC');
    $nueva = Encrypter::generateKey('AES-256-CBC');
    DB::table('fichas_recifrables')->insert([
        'id' => 71,
        'dato' => (new Encrypter($vieja, 'AES-256-CBC'))->encryptString('dato-rotado'),
    ]);

    $rotado = new Encrypter($nueva, 'AES-256-CBC');
    $rotado->previousKeys([$vieja]);
    Crypt::swap($rotado);
    Event::fake([CifradoIlegible::class]);

    $ficha = fichaRecifrable()->newQuery()->find(71);

    expect($ficha->dato)->toBe('dato-rotado');

    $ficha->dato = $ficha->dato;

    expect($ficha->isDirty('dato'))->toBeTrue();

    $ficha->save();
    $crudo = (string) DB::table('fichas_recifrables')->where('id', 71)->value('dato');

    expect((new Encrypter($nueva, 'AES-256-CBC'))->decryptString($crudo))->toBe('dato-rotado')
        ->and(fn () => (new Encrypter($vieja, 'AES-256-CBC'))->decryptString($crudo))->toThrow(DecryptException::class);
    Event::assertNotDispatched(CifradoIlegible::class);
});

it('rotar APP_KEY sin previous_keys deja ilegible lo anterior: lanza', function () {
    $vieja = Encrypter::generateKey('AES-256-CBC');
    DB::table('fichas_recifrables')->insert([
        'id' => 72,
        'dato' => (new Encrypter($vieja, 'AES-256-CBC'))->encryptString('SECRETO-ROTADO'),
    ]);
    Crypt::swap(new Encrypter(Encrypter::generateKey('AES-256-CBC'), 'AES-256-CBC'));

    expect(fn () => fichaRecifrable()->newQuery()->find(72)->dato)->toThrow(CifradoIlegibleException::class);
});

it('una fila heredada en claro se recifra leyéndola por una columna tolerante y queda legible en el modo por omisión', function () {
    DB::table('fichas_recifrables')->insert(['id' => 73, 'dato' => 'texto plano heredado']);

    $tolerante = fichaRecifrableTolerante()->newQuery()->find(73);
    $tolerante->dato = $tolerante->dato;
    $tolerante->save();

    $crudo = (string) DB::table('fichas_recifrables')->where('id', 73)->value('dato');

    expect($crudo)->not->toContain('heredado')
        ->and(Crypt::decryptString($crudo))->toBe('texto plano heredado')
        ->and(fichaRecifrable()->newQuery()->find(73)->dato)->toBe('texto plano heredado');
});
```

**Verificación** (desde la raíz del worktree, `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`):
- Rojo (con los tres archivos de test ya escritos y `EncryptedSeguroEstrictoTest.php` borrado, sin tocar `src/`):
  `bash $S/verificar.sh shared-cifrado-mayor 1 --rojo '~/bin/carga-segura cifrado-mayor-t1 -- vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Casts'`
- Verde: `bash $S/verificar.sh shared-cifrado-mayor 1 '~/bin/carga-segura cifrado-mayor-t1 -- vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Casts'`
  Salida esperada: todos verdes, ninguno «(0 assertions)», ningún skipped ni incomplete.
- PHPStan nivel 8 de lo tocado:
  `bash $S/verificar.sh shared-cifrado-mayor 1 '~/bin/carga-segura cifrado-mayor-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress src/Casts src/HefestoSharedServiceProvider.php'`
  Salida esperada: `[OK] No errors`.

**Criterios de aceptación:** sin declaración, todo valor ilegible lanza; solo la columna tolerante devuelve el
crudo, con aviso y evento exactos; ni el mensaje, ni el log, ni el evento contienen el valor o un fragmento del
ciphertext; null y `''` pasan sin cifrar, sin lanzar y sin emitir; la config vieja se ignora; opción desconocida
lanza; los dos caminos de re-cifrado funcionan.

## Tarea 2: `hefesto:cifrado:auditar` listo para el informe de cada consumidor

**Archivos:**
- Modificar `src/Console/AuditarCifradoCommand.php`.
- Modificar `src/Casts/EncryptedSeguro.php`: agregar solo el método estático `esTolerante()` (abajo).
- Modificar `tests/Console/Fixtures/FichaCifrada.php`: `'nota' => EncryptedSeguro::TOLERANTE` (la columna `dato`
  sigue `EncryptedSeguro::class`).
- Reemplazar entero `tests/Console/AuditarCifradoCommandTest.php`.
- Crear `tests/Console/Fixtures/FichaQueNoSeHidrata.php`, tal cual:

  ```php
  <?php

  namespace Hefesto\Shared\Tests\Console\Fixtures;

  /** Truena si alguien lo hidrata: el auditor tiene que leer por query builder. */
  class FichaQueNoSeHidrata extends FichaCifrada
  {
      public static int $hidratadas = 0;

      public function newFromBuilder($attributes = [], $connection = null)
      {
          self::$hidratadas++;

          throw new \LogicException('El auditor hidrató un modelo.');
      }
  }
  ```

- Crear `tests/Console/Fixtures/FichaSinCifrado.php`, tal cual:

  ```php
  <?php

  namespace Hefesto\Shared\Tests\Console\Fixtures;

  use Illuminate\Database\Eloquent\Model;

  /** Un modelo sin ninguna columna EncryptedSeguro. */
  class FichaSinCifrado extends Model
  {
      protected $table = 'fichas_cifradas';

      public $timestamps = false;
  }
  ```

**Contrato:**

```php
/** Si la columna del modelo está declarada con EncryptedSeguro::TOLERANTE. */
public static function esTolerante(Model $modelo, string $columna): bool
{
    $cast = $modelo->getCasts()[$columna] ?? null;

    if (! is_string($cast) || ! str_starts_with($cast, self::class.':')) {
        return false;
    }

    return in_array(self::OPCION_TOLERANTE, explode(',', substr($cast, strlen(self::class) + 1)), true);
}
```

Comando: firma `hefesto:cifrado:auditar {--modelo=* : …} {--json : Un solo documento JSON con los conteos, apto para el informe}`.

- Validación igual que hoy (toda la lista antes de leer la base), pero los errores de uso salen con
  `self::INVALID` (2). Sin `--modelo`: mensaje con `--modelo`, salida 2.
- Lectura igual que hoy: query builder, `select([$clave, ...$columnas])`, `chunkById(500, …, $clave)`, sin hidratar.
- Por cada columna con valor (ni null ni `''`) que `EncryptedSeguro::esLegible()` rechaza: si es string y
  `Privacidad\CifradoCast::estaCifrado($valor)` es verdadero cuenta `cifrado_ajeno`, si no `texto_plano`.
- Si `config()->has('hefesto-shared.cifrado.estricto')`: aviso literal
  `hefesto-shared.cifrado.estricto ya no existe y se ignora: EncryptedSeguro falla cerrado siempre. Ver UPGRADING.md.`
- Un modelo sin columnas EncryptedSeguro: aviso `<Clase>: sin columnas EncryptedSeguro.` y sigue.
- Salida de texto (sin `--json`), una línea por columna, en el orden de `columnasDe()`:
  `sprintf('%s %s.%s%s: %d ilegible(s) de %d con valor (texto plano: %d, cifrado con otra clave: %d)', $clase, $tabla, $columna, $tolerante ? ' [tolerante]' : '', $ilegibles, $conValor, $textoPlano, $cifradoAjeno)`.
  Cierre: total 0 → `Todo se descifra: 0 valores ilegibles.`; total > 0 →
  `sprintf('%d valor(es) ilegible(s): resolverlos antes de subir a la 0.4.0 (ver UPGRADING.md).', $total)`.
  Los avisos van con `warn()` antes de las líneas.
- Con `--json`: la salida es SOLO un documento,
  `json_encode($doc, JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE)`, con las claves en este
  orden: `version` (1), `total_ilegibles`, `columnas` (lista de objetos con `modelo`, `tabla`, `columna`, `tolerante`,
  `con_valor`, `ilegibles`, `texto_plano`, `cifrado_ajeno`), `avisos` (lista de strings, los mismos textos de arriba).
  Los errores de uso con `--json` siguen siendo texto por stderr/`error()` y salida 2.
- Códigos: 0 si el total es 0; 1 si hay ilegibles (también en columnas tolerantes); 2 uso inválido.
- Nunca imprime valores ni claves primarias.

**Test — `tests/Console/AuditarCifradoCommandTest.php` (reemplazo completo):**

```php
<?php

use Hefesto\Shared\Casts\CifradoIlegible;
use Hefesto\Shared\Tests\Console\Fixtures\FichaCifrada;
use Hefesto\Shared\Tests\Console\Fixtures\FichaQueNoSeHidrata;
use Hefesto\Shared\Tests\Console\Fixtures\FichaSinCifrado;
use Hefesto\Shared\Tests\Console\Fixtures\ModeloAbstracto;
use Hefesto\Shared\Tests\Console\Fixtures\NoInstanciable;
use Illuminate\Database\Events\QueryExecuted;
use Illuminate\Encryption\Encrypter;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Schema;

/**
 * El conteo que cada sistema consumidor corre antes de subir a la 0.4.0: por
 * modelo y columna, solo lectura, sin imprimir valores, con salida para el
 * informe y código distinto de 0 si hay ilegibles.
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

it('cuenta por modelo y columna, separa texto plano de cifrado ajeno y no imprime ningún valor', function () {
    config(['logging.default' => 'null']);
    $logs = [];
    Event::listen(MessageLogged::class, function (MessageLogged $e) use (&$logs): void {
        $logs[] = $e;
    });
    Event::fake([CifradoIlegible::class]);
    $ajeno = (new Encrypter(Encrypter::generateKey('AES-256-CBC'), 'AES-256-CBC'))->encryptString('SECRETO-AJENO-8888');

    FichaCifrada::query()->create(['dato' => 'legible-uno', 'nota' => 'legible-dos']);
    DB::table('fichas_cifradas')->insert([
        ['id' => 31337, 'dato' => 'SECRETO-PLANO-7777', 'nota' => null, 'publico' => 'x'],
        ['id' => 42424, 'dato' => $ajeno, 'nota' => '', 'publico' => 'SECRETO-PUBLICO'],
        ['id' => 53535, 'dato' => null, 'nota' => 'SECRETO-NOTA-9999', 'publico' => null],
    ]);

    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => [FichaCifrada::class]])
        ->expectsOutputToContain(FichaCifrada::class.' fichas_cifradas.dato: 2 ilegible(s) de 3 con valor (texto plano: 1, cifrado con otra clave: 1)')
        ->expectsOutputToContain(FichaCifrada::class.' fichas_cifradas.nota [tolerante]: 1 ilegible(s) de 2 con valor (texto plano: 1, cifrado con otra clave: 0)')
        ->expectsOutputToContain('3 valor(es) ilegible(s): resolverlos antes de subir a la 0.4.0 (ver UPGRADING.md).')
        ->doesntExpectOutputToContain('SECRETO')
        ->doesntExpectOutputToContain('legible-')
        ->doesntExpectOutputToContain('7777')
        ->doesntExpectOutputToContain('9999')
        ->doesntExpectOutputToContain(substr($ajeno, 20, 24))
        ->doesntExpectOutputToContain('fichas_cifradas.publico')
        ->doesntExpectOutputToContain('31337')
        ->doesntExpectOutputToContain('42424')
        ->doesntExpectOutputToContain('53535')
        ->assertExitCode(1);

    Event::assertNotDispatched(CifradoIlegible::class);
    expect($logs)->toBeEmpty();
});

it('sale 0 y lo dice cuando todo se descifra', function () {
    FichaCifrada::query()->create(['dato' => 'uno', 'nota' => 'dos']);
    FichaCifrada::query()->create(['dato' => null, 'nota' => '']);

    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => [FichaCifrada::class]])
        ->expectsOutputToContain(FichaCifrada::class.' fichas_cifradas.dato: 0 ilegible(s) de 1 con valor (texto plano: 0, cifrado con otra clave: 0)')
        ->expectsOutputToContain(FichaCifrada::class.' fichas_cifradas.nota [tolerante]: 0 ilegible(s) de 1 con valor (texto plano: 0, cifrado con otra clave: 0)')
        ->expectsOutputToContain('Todo se descifra: 0 valores ilegibles.')
        ->assertExitCode(0);
});

it('con --json entrega solo un documento con los conteos, sin valores', function () {
    FichaCifrada::query()->create(['dato' => 'uno', 'nota' => null]);
    DB::table('fichas_cifradas')->insert(['id' => 2, 'dato' => 'SECRETO-PLANO-1212', 'nota' => null, 'publico' => null]);

    $codigo = Artisan::call('hefesto:cifrado:auditar', ['--modelo' => [FichaCifrada::class], '--json' => true]);
    $salida = Artisan::output();

    expect($codigo)->toBe(1)
        ->and($salida)->not->toContain('SECRETO')->not->toContain('1212')
        ->and(json_decode($salida, true, 512, JSON_THROW_ON_ERROR))->toBe([
            'version' => 1,
            'total_ilegibles' => 1,
            'columnas' => [
                [
                    'modelo' => FichaCifrada::class,
                    'tabla' => 'fichas_cifradas',
                    'columna' => 'dato',
                    'tolerante' => false,
                    'con_valor' => 2,
                    'ilegibles' => 1,
                    'texto_plano' => 1,
                    'cifrado_ajeno' => 0,
                ],
                [
                    'modelo' => FichaCifrada::class,
                    'tabla' => 'fichas_cifradas',
                    'columna' => 'nota',
                    'tolerante' => true,
                    'con_valor' => 0,
                    'ilegibles' => 0,
                    'texto_plano' => 0,
                    'cifrado_ajeno' => 0,
                ],
            ],
            'avisos' => [],
        ]);
});

it('avisa que hefesto-shared.cifrado.estricto se ignora si quedó definida, en texto y en JSON', function () {
    config(['hefesto-shared.cifrado.estricto' => false]);
    FichaCifrada::query()->create(['dato' => 'uno', 'nota' => 'dos']);
    $aviso = 'hefesto-shared.cifrado.estricto ya no existe y se ignora: EncryptedSeguro falla cerrado siempre. Ver UPGRADING.md.';

    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => [FichaCifrada::class]])
        ->expectsOutputToContain($aviso)
        ->assertExitCode(0);

    Artisan::call('hefesto:cifrado:auditar', ['--modelo' => [FichaCifrada::class], '--json' => true]);

    expect(json_decode(Artisan::output(), true, 512, JSON_THROW_ON_ERROR)['avisos'])->toBe([$aviso]);
});

it('es de solo lectura: no ejecuta ninguna sentencia que no sea un select', function () {
    FichaCifrada::query()->create(['dato' => 'uno', 'nota' => 'dos']);
    DB::table('fichas_cifradas')->insert(['id' => 2, 'dato' => 'SECRETO-PLANO', 'nota' => 'SECRETO-NOTA', 'publico' => null]);

    $sentencias = [];
    DB::listen(function (QueryExecuted $consulta) use (&$sentencias): void {
        $sentencias[] = strtolower(ltrim($consulta->sql));
    });

    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => [FichaCifrada::class]])->assertExitCode(1);

    expect($sentencias)->not->toBeEmpty()
        ->and(array_values(array_filter($sentencias, fn (string $s) => ! str_starts_with($s, 'select'))))->toBe([])
        ->and(DB::table('fichas_cifradas')->where('id', 2)->value('dato'))->toBe('SECRETO-PLANO');
});

// Objeción 5 de la crítica de Codex sobre #16 (4-dic): «sin hidratar modelos» tiene que estar probado.
it('no hidrata modelos: un modelo cuyo newFromBuilder() truena se audita igual', function () {
    DB::table('fichas_cifradas')->insert(['id' => 3, 'dato' => 'SECRETO-PLANO-3', 'nota' => null, 'publico' => null]);

    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => [FichaQueNoSeHidrata::class]])->assertExitCode(1);

    expect(FichaQueNoSeHidrata::$hidratadas)->toBe(0);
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
        ->expectsOutputToContain(FichaCifrada::class.' fichas_cifradas.dato: 1201 ilegible(s) de 1201 con valor (texto plano: 1201, cifrado con otra clave: 0)')
        ->assertExitCode(1);

    expect($sqls)->toHaveCount(3)
        ->and(array_filter($sqls, fn (string $s) => ! str_contains(strtolower($s), 'limit 500')))->toBeEmpty();
});

it('con --json, un modelo sin columnas EncryptedSeguro va a avisos y el stdout sigue siendo JSON puro', function () {
    $codigo = Artisan::call('hefesto:cifrado:auditar', ['--modelo' => [FichaSinCifrado::class], '--json' => true]);

    expect($codigo)->toBe(0)
        ->and(json_decode(Artisan::output(), true, 512, JSON_THROW_ON_ERROR))->toBe([
            'version' => 1,
            'total_ilegibles' => 0,
            'columnas' => [],
            'avisos' => [FichaSinCifrado::class.': sin columnas EncryptedSeguro.'],
        ]);
});

it('con --json, un uso inválido sale 2 y no imprime un documento JSON', function () {
    $codigo = Artisan::call('hefesto:cifrado:auditar', ['--modelo' => [stdClass::class], '--json' => true]);
    $salida = Artisan::output();

    expect($codigo)->toBe(2)
        ->and($salida)->toContain('no es un modelo Eloquent')
        ->and(json_decode($salida, true))->toBeNull();
});

it('sin --modelo sale 2 (uso inválido), distinto de «hay ilegibles»', function () {
    $this->artisan('hefesto:cifrado:auditar')
        ->expectsOutputToContain('--modelo')
        ->assertExitCode(2);
});

it('rechaza con 2 una clase que no es un modelo Eloquent instanciable', function () {
    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => [stdClass::class]])
        ->expectsOutputToContain('no es un modelo Eloquent')
        ->assertExitCode(2);

    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => ['No\\Existe\\Clase']])
        ->expectsOutputToContain('no es un modelo Eloquent')
        ->assertExitCode(2);

    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => [ModeloAbstracto::class]])
        ->expectsOutputToContain('no es un modelo Eloquent')
        ->assertExitCode(2);
});

it('valida toda la lista antes de leer la base', function () {
    FichaCifrada::query()->create(['dato' => 'uno', 'nota' => null]);

    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => [FichaCifrada::class, NoInstanciable::class]])
        ->expectsOutputToContain('no es un modelo Eloquent')
        ->doesntExpectOutputToContain('fichas_cifradas.')
        ->assertExitCode(2);
});

it('tras recifrar lo heredado por la columna tolerante, el conteo vuelve a 0', function () {
    DB::table('fichas_cifradas')->insert(['id' => 9, 'dato' => null, 'nota' => 'nota heredada', 'publico' => null]);

    $ficha = FichaCifrada::query()->find(9);
    $ficha->nota = $ficha->nota;
    $ficha->save();

    $this->artisan('hefesto:cifrado:auditar', ['--modelo' => [FichaCifrada::class]])
        ->expectsOutputToContain('Todo se descifra: 0 valores ilegibles.')
        ->assertExitCode(0);
});
```

**Verificación:**
- Rojo (tests y fixture ya cambiados, sin tocar `src/`):
  `bash $S/verificar.sh shared-cifrado-mayor 2 --rojo '~/bin/carga-segura cifrado-mayor-t2 -- vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Console/AuditarCifradoCommandTest.php'`
- Verde: `bash $S/verificar.sh shared-cifrado-mayor 2 '~/bin/carga-segura cifrado-mayor-t2 -- vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Console/AuditarCifradoCommandTest.php tests/Casts'`
  → exit 0, sin skipped ni incomplete.
- PHPStan: `bash $S/verificar.sh shared-cifrado-mayor 2 '~/bin/carga-segura cifrado-mayor-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress src/Casts src/Console/AuditarCifradoCommand.php'`
  → exit 0, `[OK] No errors`.

**Criterios de aceptación:** salida por modelo y columna; JSON exacto; 0/1/2; ninguna sentencia de escritura;
ningún valor en la salida; aviso de config ignorada; clasificación texto plano / cifrado ajeno.

## Tarea 3: CHANGELOG (ruptura), UPGRADING.md y README

**Archivos:** `CHANGELOG.md`, `UPGRADING.md` (nuevo), `README.md`. Sin credenciales, sin claves reales, sin datos
reales: los ejemplos usan `App\Models\Ejemplo` y `campo`.

**CHANGELOG.md** — nueva sección arriba de todo (debajo del encabezado del archivo), con esta forma:

```markdown
## [Sin publicar]

> Próxima versión: **0.4.0**. **BREAKING** (Rompe): cambio incompatible; en 0.x va en la minor (SemVer §4).
> Antes de subir, cada sistema corre el conteo de la 0.3.0 y lo deja en 0: ver [UPGRADING.md](UPGRADING.md).

### Rompe (BREAKING)

- `Casts\EncryptedSeguro` falla cerrado por omisión: un valor que no se puede descifrar lanza
  `Casts\CifradoIlegibleException` (y emite `CifradoIlegible`), en vez de devolver el valor crudo.
- Se elimina la config `hefesto-shared.cifrado.estricto` (`HEFESTO_CIFRADO_ESTRICTO`), el archivo
  `config/hefesto-shared.php` y el tag de publicación `hefesto-shared-config`. Si quedó publicada o en el `.env`, se
  ignora: borrarla.
- `CifradoIlegibleException` extiende `Illuminate\Contracts\Encryption\DecryptException` y su mensaje cambia.
- `hefesto:cifrado:auditar` sale 2 (no 1) ante un uso inválido, y su salida de texto cambia de forma.

### Añadido

- Opt-out por columna, explícito e inseguro: `'campo' => EncryptedSeguro::TOLERANTE`. Esa columna devuelve el crudo
  con aviso (`EncryptedSeguro::AVISO_TOLERANTE`) y `CifradoIlegible` con `tolerante: true`. Sin opt-out global.
- `CifradoIlegible::$tolerante`.
- `hefesto:cifrado:auditar --json` y la separación `texto_plano` / `cifrado_ajeno`.
```

Si al sellar la 0.3.0 todavía no tiene tag y su sección sigue como `## [Sin publicar]`, el arquitecto ajusta este
paso antes de sellar (ver «Pre-sellado»); el constructor no decide nada sobre eso.

**UPGRADING.md** (nuevo), con estas secciones y este contenido mínimo:

1. `# Guía de migración` y `## De 0.3.x a 0.4.0: EncryptedSeguro falla cerrado`: qué cambia, en dos frases.
2. `### 1. Antes de subir: contar en cada sistema` — con la 0.3.x instalada (no la 0.4.0):
   - listar los modelos con el cast: `grep -rln 'EncryptedSeguro' app/ | sort`;
   - correr, en cada entorno y con autorización del dueño de los datos en producción:
     `php artisan hefesto:cifrado:auditar --modelo='App\Models\Ejemplo' --modelo='App\Models\Otro'` (sin `--json`:
     la 0.3.x no lo trae, ver `src/Console/AuditarCifradoCommand.php:20` de la 0.3.x);
   - aclarar que en la 0.3.x el comando no trae `--json` ni la separación texto plano/cifrado ajeno; el conteo por
     columna y el código de salida sí: la salida de texto basta para el informe; con la 0.4.0 en una rama de prueba
     se puede repetir con `--json`;
   - es solo lectura, cuenta por modelo y columna, nunca imprime valores; códigos 0/1/2; pegar en el informe del
     sistema solo la salida del comando (conteos), nunca filas.
   - lee sin scopes globales: cuenta también filas con soft delete.
3. `### 2. Qué hacer con los ilegibles` — un apartado por causa:
   - `cifrado_ajeno` tras rotar APP_KEY: agregar la clave anterior a `APP_PREVIOUS_KEYS` (config `app.previous_keys`);
     Laravel la usa para descifrar; luego recifrar (abajo) y retirar la clave anterior cuando el conteo dé 0. Nunca
     pegar claves en tickets, chats ni commits.
   - `texto_plano` heredado: recifrar. Declarar la columna `EncryptedSeguro::TOLERANTE` de forma temporal, recorrer el
     modelo en tandas (`chunkById`) haciendo `$m->campo = $m->campo; $m->saveQuietly();`, volver a contar y quitar la
     declaración.
   - **Nunca** recifrar por la columna tolerante un valor `cifrado_ajeno`: quedaría cifrado dos veces y la clave
     original no lo recuperaría. Primero `previous_keys`.
   - `cifrado_ajeno` sin la clave original: el dato es irrecuperable. Respaldo de la tabla (cifrado, con retención y
     acceso acotado; Ley 21.719) y luego limpieza explícita de esas celdas (null), con registro de qué columnas y
     cuántas filas, nunca los valores.
4. `### 3. Opt-out temporal por columna` — `'campo' => EncryptedSeguro::TOLERANTE`: es inseguro (devuelve lo que
   haya en la base sin autenticarlo), solo para una columna concreta y por un plazo; cada lectura ilegible deja
   aviso y evento `CifradoIlegible` con `tolerante: true`. Nunca en columnas de secretos (semillas TOTP, tokens,
   claves de API). No hay interruptor global, a propósito.
5. `### 4. Config que desaparece` — `hefesto-shared.cifrado.estricto` / `HEFESTO_CIFRADO_ESTRICTO` se ignoran;
   borrar `config/hefesto-shared.php` publicado y la variable del `.env` y `.env.example` (el conteo avisa si quedó).
6. `### 5. Tests del sistema` — un test que esperaba leer en claro una fila heredada ahora debe esperar
   `CifradoIlegibleException`, o declarar la columna tolerante si esa es la decisión.
7. `### 6. Producción` — `zend.exception_ignore_args=On` y `APP_DEBUG=false` (la traza de PHP incluye los
   argumentos de `get()` si está en Off); la clave primaria va en el mensaje, el aviso y el evento: si es un dato
   personal, queda en el rastreador de errores.

**README.md** — en «Cifrado en reposo: EncryptedSeguro o CifradoCast»: reemplazar los puntos 1 a 3 para decir que
los dos fallan cerrado; `EncryptedSeguro::TOLERANTE` como opt-out por columna y enlace a `UPGRADING.md`; quitar
`HEFESTO_CIFRADO_ESTRICTO` y el tag `hefesto-shared-config`. En la tabla de namespaces, la fila `Casts\` dice
«falla cerrado; opt-out por columna `TOLERANTE`».

**Verificación (sin rojo: documentación):**
`bash $S/verificar.sh shared-cifrado-mayor 3 'grep -q "BREAKING" CHANGELOG.md && grep -q "0.4.0" CHANGELOG.md && grep -q "UPGRADING.md" CHANGELOG.md && grep -q "previous_keys" UPGRADING.md && grep -q "hefesto:cifrado:auditar" UPGRADING.md && grep -q "EncryptedSeguro::TOLERANTE" UPGRADING.md && grep -q "respaldo" UPGRADING.md && grep -q "exception_ignore_args" UPGRADING.md && grep -q "UPGRADING.md" README.md && ! grep -q "HEFESTO_CIFRADO_ESTRICTO=true" README.md && ! grep -rqE "base64:[A-Za-z0-9+/]{20,}" UPGRADING.md README.md'`

## Tarea 4: `Privacidad\CifradoCast` también falla cerrado ante texto plano (ampliación de dev-8e, 4-dic)

**Diagnóstico.**
- `src/Privacidad/CifradoCast.php:101-102`: `descifrar()` devuelve el valor tal cual si no tiene forma de payload
  (`estaCifrado()` es falso). Solo lanza si parece cifrado y su MAC no valida.
- Así, un texto plano escrito directo en la base (por migración ajena, SQL a mano o una fila manipulada) se lee como
  dato legítimo en las columnas de datos personales del módulo:
  - `Solicitud`: `detalle`, `fundamento_resolucion` y `verificacion_identidad:array`;
  - `Bloqueo`: `motivo` y `levantado_motivo`.
- En Hefesto no hay usuarios reales (César, 3-dic), así que no hay texto plano heredado que proteger. El camino de
  migración, `privacidad:cifrar-texto-libre` (`CifrarTextoLibreCommand.php:62`), usa `estaCifrado()` y no
  `descifrar()`, así que sigue funcionando.
- `Bitacora::comoSeLee()` (`Bitacora.php:584-593`) atrapa `DecryptException` y trata el valor como ilegible, es decir,
  lo reescribe purgado. Por eso la excepción nueva **tiene que extender `DecryptException`**.

**Decisión.** Sin opt-out: son columnas propias del módulo y tienen comando de migración. `descifrar()` lanza
`Privacidad\TextoPlanoEnColumnaCifrada` (extiende `Illuminate\Contracts\Encryption\DecryptException`) cuando el valor
no es nulo y no tiene forma de payload. La cadena vacía cuenta como texto plano (`estaCifrado('')` es falso), salvo
que se escriba por el cast, que nunca deja `''` cifrado. Mensaje fijo, sin el valor:
`Una columna CifradoCast tiene un valor sin cifrar. Correr privacidad:cifrar-texto-libre; ver UPGRADING.md.`

**Archivos:**
- Crear `src/Privacidad/TextoPlanoEnColumnaCifrada.php`:

  ```php
  <?php

  namespace Hefesto\Shared\Privacidad;

  use Illuminate\Contracts\Encryption\DecryptException;

  /** Una columna CifradoCast tiene texto plano. Nunca lleva el valor. */
  final class TextoPlanoEnColumnaCifrada extends DecryptException
  {
      public function __construct()
      {
          parent::__construct('Una columna CifradoCast tiene un valor sin cifrar. Correr privacidad:cifrar-texto-libre; ver UPGRADING.md.');
      }
  }
  ```
- `src/Privacidad/CifradoCast.php`:
  - en `descifrar()`, `if (! self::estaCifrado($crudo)) { return $crudo; }` pasa a
    `if (! self::estaCifrado($crudo)) { throw new TextoPlanoEnColumnaCifrada; }`;
  - el `@throws` y el docblock de la clase (el párrafo «tolera las filas escritas antes del cifrado») se reescriben
    para decir que falla cerrado y que la migración se hace antes con `privacidad:cifrar-texto-libre`;
  - nada más.
- `tests/Privacidad/CifradoDeTextoLibreTest.php`: el test `it('una fila anterior al cifrado se sigue leyendo en claro', …)`
  se reemplaza por el de abajo, con el mismo `insertGetId`. Es el único test existente que cambia de expectativa.
- Crear `tests/Privacidad/CifradoCastEstrictoTest.php`, tal cual (abajo).
- **Fixtures que escriben texto plano por `DB::table` en columnas `CifradoCast`.** Si la suite de `tests/Privacidad`
  cae porque un fixture escribe texto plano y después lo lee por el modelo, el constructor cambia **solo el valor
  escrito** por `CifradoCast::cifrar(<el mismo texto>)`. No cambia ninguna aserción y lo anota en `notas.md` con
  archivo y línea. Candidatos vistos: `TitularIdUsaElIndiceEnMariaDbTest.php:46` (`motivo` de relleno) y
  `CifradoDeTextoLibreTest.php:207,209,217`. Los de `:207-217` alimentan el test del comando que cifra, así que **no
  se tocan**. Si un caso exige cambiar una aserción, PARA y escribe `bloqueo.md`.

**Test reemplazado en `CifradoDeTextoLibreTest.php`:**

```php
it('una fila en claro escrita fuera del módulo no se lee: truena hasta correr el comando que la cifra', function () {
    $id = DB::table('privacidad_solicitudes')->insertGetId([
        'sistema' => 'clientes',
        'titular_type' => $this->titular->getMorphClass(),
        'titular_id' => $this->titular->getKey(),
        'tipo' => 'acceso',
        'estado' => 'recibida',
        'recibida_en' => now(),
        'vence_en' => now()->addDays(30),
        'detalle' => 'Escrito antes del cifrado',
        'verificacion_identidad' => json_encode(['metodo' => 'cedula_presencial', 'evidencia' => ['run' => RUT_CIFRADO]]),
        'created_at' => now(),
        'updated_at' => now(),
    ]);

    expect(fn () => Solicitud::findOrFail($id)->detalle)->toThrow(TextoPlanoEnColumnaCifrada::class);

    // La simulación no toca nada: sigue sin leerse.
    $this->artisan('privacidad:cifrar-texto-libre')->assertExitCode(0);
    expect(DB::table('privacidad_solicitudes')->where('id', $id)->value('detalle'))->toBe('Escrito antes del cifrado');

    $this->artisan('privacidad:cifrar-texto-libre', ['--ejecutar' => true])->assertExitCode(0);

    $solicitud = Solicitud::findOrFail($id);

    expect($solicitud->detalle)->toBe('Escrito antes del cifrado')
        ->and($solicitud->verificacion_identidad['evidencia'])->toBe(['run' => RUT_CIFRADO]);
});
```

(Agregar `use Hefesto\Shared\Privacidad\TextoPlanoEnColumnaCifrada;` al archivo. El comando solo escribe con
`--ejecutar` (`CifrarTextoLibreCommand.php:29,38`). Si pide otra opción, se usan las mismas que en el test «el
comando cifra lo que quedó en claro…» del mismo archivo, y se anota.)

**`tests/Privacidad/CifradoCastEstrictoTest.php`:**

```php
<?php

use Hefesto\Shared\Privacidad\CifradoCast;
use Hefesto\Shared\Privacidad\TextoPlanoEnColumnaCifrada;
use Illuminate\Contracts\Encryption\DecryptException;
use Illuminate\Encryption\Encrypter;
use Illuminate\Support\Facades\Crypt;

/*
 * shared-cifrado-mayor, Tarea 4 (4-dic): CifradoCast falla cerrado. Los tres
 * rechazos (texto plano, otra APP_KEY y payload manipulado) y el camino feliz.
 * Ningún mensaje lleva el valor.
 */

it('el camino feliz: lo que cifra, lo descifra; null pasa', function () {
    expect(CifradoCast::descifrar(CifradoCast::cifrar('SECRETO-FELIZ')))->toBe('SECRETO-FELIZ')
        ->and(CifradoCast::descifrar(null))->toBeNull();
});

it('rechaza el texto plano con una excepción tipificada, que es una DecryptException, sin el valor', function (string $plano) {
    try {
        CifradoCast::descifrar($plano);
        $lanzo = null;
    } catch (TextoPlanoEnColumnaCifrada $e) {
        $lanzo = $e;
    }

    expect($lanzo)->toBeInstanceOf(TextoPlanoEnColumnaCifrada::class)
        ->and($lanzo)->toBeInstanceOf(DecryptException::class)
        ->and($lanzo?->getMessage())->not->toContain('SECRETO')
        ->and($lanzo?->getPrevious())->toBeNull();
})->with([
    'texto' => ['SECRETO-PLANO'],
    'JSON en claro' => ['{"metodo":"cedula_presencial","evidencia":{"run":"SECRETO-RUN"}}'],
    'base64 que no es payload' => [base64_encode('SECRETO-B64')],
    'cadena vacía' => [''],
]);

it('rechaza un ciphertext de otra APP_KEY', function () {
    $ajeno = (new Encrypter(Encrypter::generateKey('AES-256-CBC'), 'AES-256-CBC'))->encrypt('SECRETO-AJENO', false);

    expect(fn () => CifradoCast::descifrar($ajeno))->toThrow(DecryptException::class);
});

it('rechaza un payload de esta clave manipulado (otro value, mismo MAC)', function () {
    $payload = json_decode(base64_decode(Crypt::encrypt('SECRETO-MANIPULADO', false)), true);
    $payload['value'] = base64_encode(random_bytes(32));

    expect(fn () => CifradoCast::descifrar(base64_encode((string) json_encode($payload))))->toThrow(DecryptException::class);
});
```

**Verificación:**
- Rojo, con los dos archivos de test escritos y antes de tocar `src/`:
  `bash $S/verificar.sh shared-cifrado-mayor 4 --rojo '~/bin/carga-segura cifrado-mayor-t4 -- vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Privacidad/CifradoCastEstrictoTest.php tests/Privacidad/CifradoDeTextoLibreTest.php'`
  → sale distinto de 0. Fallan los rechazos de texto plano y el test reemplazado. La clase todavía no existe, así que
  el error de clase inexistente también cuenta como rojo.
- Verde:
  `bash $S/verificar.sh shared-cifrado-mayor 4 '~/bin/carga-segura cifrado-mayor-t4 -- vendor/bin/pest --fail-on-incomplete --fail-on-skipped $(find tests/Privacidad -name "*Test.php" | grep -vE "EnMariaDb|EnPostgres|InmutabilidadEnBaseDeDatos" | sort)'`
  → exit 0: todo `tests/Privacidad` en verde, sin skipped ni incomplete. Quedan fuera solo los archivos que saltan a
  propósito sin MariaDB o PostgreSQL; esos los corre el CI con su motor.
- PHPStan:
  `bash $S/verificar.sh shared-cifrado-mayor 4 '~/bin/carga-segura cifrado-mayor-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress src/Privacidad/CifradoCast.php src/Privacidad/TextoPlanoEnColumnaCifrada.php'`
  → exit 0, `[OK] No errors`.
- **Documentación** (la agrega esta misma tarea, en las secciones que creó la Tarea 3):
  - en el CHANGELOG, bajo `### Rompe (BREAKING)`: «`Privacidad\CifradoCast` falla cerrado ante texto plano:
    `TextoPlanoEnColumnaCifrada` (subclase de `DecryptException`). Correr `privacidad:cifrar-texto-libre` antes de
    subir.»;
  - en `UPGRADING.md`, el mismo paso.
- Verificación de la documentación:
  `bash $S/verificar.sh shared-cifrado-mayor 4 'grep -q "TextoPlanoEnColumnaCifrada" CHANGELOG.md && grep -q "privacidad:cifrar-texto-libre" UPGRADING.md'`
  → exit 0.

Commit:
`git -c core.fsmonitor=false commit -m "seguridad(privacidad): CifradoCast falla cerrado ante texto plano" --only -- src/Privacidad/CifradoCast.php src/Privacidad/TextoPlanoEnColumnaCifrada.php tests/Privacidad CHANGELOG.md UPGRADING.md`
(antes, `git add` de los dos archivos nuevos).

## Verificación final (la corre el ARQUITECTO, no el constructor)

Locales livianos, por carga-segura, cada uno como entrada `final`:
- `bash $S/verificar.sh shared-cifrado-mayor final '~/bin/carga-segura cifrado-mayor-pint -- vendor/bin/pint --test'`
- `bash $S/verificar.sh shared-cifrado-mayor final '~/bin/carga-segura cifrado-mayor-audit -- composer audit --no-dev --format=plain'`
- `bash $S/verificar.sh shared-cifrado-mayor final '~/bin/carga-segura cifrado-mayor-fuzzer -- red-team-fuzzer .'`
- `bash $S/verificar.sh shared-cifrado-mayor final '~/bin/carga-segura cifrado-mayor-upd -- universal-pattern-detector --with-semgrep .'`

Remota (con HEAD empujado, PR `P` a develop abierto y los checks ya registrados; GH_TOKEN en línea delante de `bash`):

```
bash $S/verificar.sh shared-cifrado-mayor final 'bash /home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/evidencia-estricta.sh Hefesto-spa/hefesto-laravel-shared "$(gh pr list -R Hefesto-spa/hefesto-laravel-shared --head feature/cifrado-mayor-falla-cerrado --json number -q ".[0].number")" "Pint + PHPStan + Pest" "Pest sobre MariaDB" "Pest sobre PostgreSQL"'
```

(Hoy es el PR borrador #17, pero el número se resuelve por la rama. El script existe en el host del arquitecto,
fuera del sandbox del crítico, y lo corre el arquitecto. `evidencia-estricta.sh` exige:
- `headRefOid = HEAD`;
- que el PR no venga de un fork;
- cada job exactamente una vez y en `pass`;
- ningún otro check en fallo o pendiente.)

Jobs obligatorios por nombre (`.github/workflows/ci.yml`, todos `runs-on: ubuntu-latest`, ninguno del Xeon):
«Pint + PHPStan + Pest» (SQLite, PHPStan nivel 8 completo, `composer audit`), «Pest sobre MariaDB» y «Pest sobre
PostgreSQL». Ninguno puede quedar en skipping. PHPStan completo y la suite completa los corre solo el CI.
Mientras Actions siga sin billing, no se registra este final ni se pide `revisar` (regla de ahorro del brief).

## Pre-sellado (lo hace el arquitecto, no el constructor)

1. **Sin rebase (dev-8e, 4-dic).**
   - La rama está en `be34fd6` (develop con el #16, por fast-forward).
   - Antes de sellar: `git fetch origin && git merge --no-edit origin/develop`, solo si `develop` avanzó. Después,
     actualizar el `archivo:línea` del diagnóstico si cambió.
   - La rama ya está empujada y el PR borrador #17 a `develop` está abierto (el #16 ya se fusionó). Su número
     reemplaza a `P` en la verificación remota.
2. Confirmar el estado de la 0.3.0 (tag de César). Si no hay tag, ajustar en la Tarea 3 el encabezado de la sección de
   la 0.3.0 (`## [0.3.0] - por publicar`) para que no queden dos `## [Sin publicar]`.
3. Copiar el anexo: `cp ~/Dev/reports/personal/dev-8c-anexo-constructor-20261202.md .superpowers/minimax/shared-cifrado-mayor/anexo-reglas-20261202.md`.
4. Comprobar que el plan no tenga ninguna opción que apague hooks (grep de la regla del brief, vacío).
5. Crítica de **Codex**, con `critica-codex.sh` y **sin flock** (regla de dev-8e: nunca envolver sellar ni criticar
   con flock). El veredicto se anexa y las objeciones se incorporan; después se sella con `ARQ_CRITICA_PLAN=0`, por la
   excepción de Brain: agy sin sesión, Copilot en enfriamiento y DeepSeek con 402.
   Revisión: `ARQUITECTO_CADENA=claude,claude-api`, con el modelo Opus. Por la excepción de César del 4-dic, la
   aprobación de Opus basta hasta el 8-dic; la confirmación con Gemini queda pendiente y anotada por dev-8e.
6. **Seguridad:** `CifradoCast` falla cerrado (Tarea 4), y el mensaje de ninguna excepción lleva el valor. Antes de
   sellar, confirmar que ningún consumidor de Hefesto escribe texto plano en `privacidad_*` fuera del módulo, con un
   grep de `privacidad_solicitudes` y `privacidad_bloqueos` en `~/Dev/personal/*/database` y `app/`.

## Paso operativo FUERA de alcance del constructor: conteo en cada consumidor

Antes de publicar la 0.4.0, cada sistema consumidor (solo Hefesto) corre `hefesto:cifrado:auditar` con la 0.3.0
instalada y deja la salida (solo conteos) en su informe `~/Dev/reports/personal/<repo>-cifrado-conteo.md`.
**Correr el conteo en producción requiere autorización de César; este carril no lo corre.**

| Repo (`~/Dev/personal`) | Restricción actual | Uso de `EncryptedSeguro` en código (origin/develop) | Acción |
|---|---|---|---|
| hefesto-scaffold | `^0.1` | `presets/modulos/requerimientos/src/Models/Requerimiento.php:85` (`descripcion_original`); `packages/hefesto-php/src/Declarativo/Filament/FilamentMapper.php:36,184` (cast de todo campo `encrypt` de los sistemas generados); `tests/Feature/EncryptedSeguroTest.php` fija el comportamiento viejo | Conteo en cada sistema generado que esté desplegado; ajustar su test |
| calify-fit-api | `^0.1` | ningún modelo; `tests/Feature/EncryptedSeguroTest.php` fija el comportamiento viejo | Conteo (esperado: sin modelos); ajustar el test |
| hefesto-cotizador | `^0.1` | ningún modelo; `tests/Feature/EncryptedSeguroTest.php` igual | Conteo (esperado: sin modelos); ajustar el test |
| portafolio-backend | `^0.1` | ninguno | Conteo de confirmación |
| hefesto-laravel-arcop-panel (paquete) | `^0.2` | ninguno | Sin datos propios; revisar restricción |
| hefesto-laravel-mfa (paquete) | `^0.2` | ninguno | Sin datos propios; revisar restricción |
| hefesto-laravel-ui (paquete) | `^0.2` | solo texto en `resources/views/components/asistente.blade.php:87` y `formulario-tramite.blade.php:96` | Sin datos propios |

`hefesto-laravel-candados` solo lo nombra en un fixture de test (`tests/Fixtures/Cumple/composer.json`): no es
consumidor. Los worktrees de `~/ai-worktrees` son ramas de estos mismos repos. Los repos municipales tienen su propio
`laravel-muni-shared` y no entran (entidades separadas).

## Crítica del plan

- Intento 1 (3-dic 16:18, `gemini,copilot,deepseek`): rc=6, nadie disponible (gemini neon/carbon en enfriamiento,
  copilot sin entidad/sin cuota, deepseek sin saldo). No es objeción.
- Intento 2: `gemini,deepseek` al vencer el enfriamiento de Gemini.

## Objeciones de la crítica de Codex (4-dic) y cómo quedan

Incorporadas:
1. **`--ejecutar`.** El test reemplazado corre la simulación, comprueba que no toca nada y después ejecuta.
2. **`--json` en la 0.3.x.** La guía cuenta con salida de texto.
4. **El PR fijo.** El número se resuelve por la rama. El script vive en el host del arquitecto: el crítico no lo ve
   porque su sandbox tapa `~/Dev`.
5. **Eventos.** Los casos estrictos de clave ajena y payload manipulado, y el tolerante de clave ajena, exigen un
   evento cada uno, con su `tolerante` y sin el valor.
6. **Claves primarias.** La prueba de texto usa ids distintivos y comprueba que no aparecen.
7. **JSON.** Hay un caso de modelo sin columnas con `--json` y uno de uso inválido con `--json`.
8. **Salidas esperadas.** Cada verificación declara la suya.
9. **La referencia a la spec.** Se eliminó.

Declarada:

3. **El CI de shared no pasa `--fail-on-skipped`** (`ci.yml:28,70,132`). Va en el carril de CI de shared, con los
   saltos intencionales declarados por nombre. Mientras tanto, los verdes locales llevan las dos banderas y excluyen
   solo los archivos que saltan a propósito sin motor.

## Fuera de alcance

- Fusionar el #16, publicar tags (0.3.0 y 0.4.0 son de César), merge a develop o main.
- Correr el conteo en cualquier sistema, y menos en producción (requiere autorización de César).
- Cambiar los consumidores (tests, restricciones de composer, modelos): cada uno con su propio plan.
- Un comando de re-cifrado masivo (escribe datos; la guía da el procedimiento manual).
- Descubrir modelos automáticamente en el comando (el sistema los lista con `grep`).
- Cambiar `set()`, el formato del ciphertext o `columnasDe()`/`esLegible()`. (`Privacidad\CifradoCast` sí entra: Tarea 4.)
- Las copias propias de `app/Casts/EncryptedSeguro.php` en `hefesto-portal` (OutboundCommand, RegistrationDraft,
  Prospect) y en recordatorios (WaitlistSignup): cada una va en su propio carril, después del release.
- Ocultar la clave primaria del mensaje (decisión de la minor; queda documentada).
- Declarar 1.0.0 (decisión de César).

## Veredicto literal de la crítica de Codex (agy sin sesión, 4-dic)

Copia de `critica-codex.txt`. Las objeciones se responden en «Respuesta a la crítica de Codex (4-dic)».

```text
# Crítica de Codex (manual, codex_lectura aislado)
fecha: 2026-12-04T07:26:50-03:00
slug: shared-cifrado-mayor
plan: /home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor/.superpowers/minimax/shared-cifrado-mayor/plan.md
sha256 del plan criticado: 6bcd5c99b668ba24df47b0b5b0ddfd7c2234ea5ff77a38a06a973df929c36f37
HEAD del repo: 8be3557810c565c29157c585ef1c8267ba7a71cd
rc de codex_lectura: 0
----
1. **La prueba de migración de `CifradoCast` no puede pasar.** En `.superpowers/.../plan.md:1198` se ejecuta `privacidad:cifrar-texto-libre` sin `--ejecutar`, pero el comando solo escribe con esa opción (`src/Privacidad/Console/CifrarTextoLibreCommand.php:29,38-41,78-80`). Corrección: usar `--ejecutar` y verificar explícitamente que la simulación previa no modifica nada.

2. **La guía contradice la interfaz de 0.3.x.** `.superpowers/.../plan.md:1079-1085` manda ejecutar `--json` con 0.3.x, aunque el comando actual no declara esa opción (`src/Console/AuditarCifradoCommand.php:20`). Corrección: el conteo previo debe usar salida de texto; `--json` solo después de actualizar a 0.4.0.

3. **La CI no impide verdes con tests omitidos.** Los comandos Pest reales carecen de `--fail-on-incomplete --fail-on-skipped` (`.github/workflows/ci.yml:28,70,132`). Además, MariaDB tiene saltos intencionales (`tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php:286-292,362-365`). Corrección: declarar esos saltos por nombre y hacer fallar cualquier otro, o incorporar una verificación equivalente en el job obligatorio.

4. **La verificación remota no es reproducible en este entorno.** El plan apunta a `/home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/evidencia-estricta.sh` (`.superpowers/.../plan.md:1296-1306`), pero ese archivo no existe aquí. Además, el comando fija PR `17` aunque el propio plan exige sustituir `P` (`.superpowers/.../plan.md:1299,1319-1320`). Corrección: proveer una ruta existente y ejecutar con el PR real; el script debe comprobar explícitamente `headRefOid == git rev-parse HEAD`, cada job exactamente una vez, conclusión `pass` y ningún job `skipped`.

5. **Las pruebas no garantizan evento en todos los fallos de descifrado.** La prueba tolerante de ciphertext ajeno solo verifica el log (`.superpowers/.../plan.md:565-576`); las pruebas estrictas de ciphertext ajeno/manipulado tampoco verifican evento (`.superpowers/.../plan.md:365-390`). Una implementación puede omitir eventos para esos casos y pasar. Corrección: afirmar un evento por cada caso, con `tolerante` correcto y sin datos sensibles.

6. **La prueba de texto del auditor no impide filtrar claves primarias.** El contrato lo prohíbe (`.superpowers/.../plan.md:812`), pero la prueba solo usa `expectsOutputToContain` (`.superpowers/.../plan.md:863-873`) y no verifica ausencia de los IDs. Corrección: usar un ID distintivo y comprobar que no aparece, o comparar exactamente toda la salida textual.

7. **Faltan casos de JSON con avisos y errores de uso.** No hay prueba para un modelo sin columnas en modo `--json`, ni para uso inválido con `--json`, aunque el contrato exige JSON puro y código 2 (`.superpowers/.../plan.md:793-810`). Corrección: agregar ambos casos y verificar que stdout sea JSON válido, los avisos estén en `avisos` y los errores de uso salgan por error/stderr con código 2.

8. **Varias verificaciones no tienen resultado esperado literal.** El PHPStan y la verificación documental de Tarea 2 (`.superpowers/.../plan.md:1033-1037`) y de Tarea 4 (`.superpowers/.../plan.md:1266-1282`) carecen de salida/estado esperado explícito. Corrección: declarar `exit 0`, `[OK] No errors`, ausencia de skipped/incomplete y JSON/documentos válidos según corresponda.

9. **Hay una referencia no verificable.** `.superpowers/.../plan.md:1130` cita “la spec de piezas comunes (`:39`, `:176`)” sin nombre ni ruta; no existe una referencia local identificable. Corrección: indicar archivo, ruta y commit, o eliminar esa afirmación.

CRITICA: OBJECIONES
1. **La prueba de migración de `CifradoCast` no puede pasar.** En `.superpowers/.../plan.md:1198` se ejecuta `privacidad:cifrar-texto-libre` sin `--ejecutar`, pero el comando solo escribe con esa opción (`src/Privacidad/Console/CifrarTextoLibreCommand.php:29,38-41,78-80`). Corrección: usar `--ejecutar` y verificar explícitamente que la simulación previa no modifica nada.

2. **La guía contradice la interfaz de 0.3.x.** `.superpowers/.../plan.md:1079-1085` manda ejecutar `--json` con 0.3.x, aunque el comando actual no declara esa opción (`src/Console/AuditarCifradoCommand.php:20`). Corrección: el conteo previo debe usar salida de texto; `--json` solo después de actualizar a 0.4.0.

3. **La CI no impide verdes con tests omitidos.** Los comandos Pest reales carecen de `--fail-on-incomplete --fail-on-skipped` (`.github/workflows/ci.yml:28,70,132`). Además, MariaDB tiene saltos intencionales (`tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php:286-292,362-365`). Corrección: declarar esos saltos por nombre y hacer fallar cualquier otro, o incorporar una verificación equivalente en el job obligatorio.

4. **La verificación remota no es reproducible en este entorno.** El plan apunta a `/home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/evidencia-estricta.sh` (`.superpowers/.../plan.md:1296-1306`), pero ese archivo no existe aquí. Además, el comando fija PR `17` aunque el propio plan exige sustituir `P` (`.superpowers/.../plan.md:1299,1319-1320`). Corrección: proveer una ruta existente y ejecutar con el PR real; el script debe comprobar explícitamente `headRefOid == git rev-parse HEAD`, cada job exactamente una vez, conclusión `pass` y ningún job `skipped`.

5. **Las pruebas no garantizan evento en todos los fallos de descifrado.** La prueba tolerante de ciphertext ajeno solo verifica el log (`.superpowers/.../plan.md:565-576`); las pruebas estrictas de ciphertext ajeno/manipulado tampoco verifican evento (`.superpowers/.../plan.md:365-390`). Una implementación puede omitir eventos para esos casos y pasar. Corrección: afirmar un evento por cada caso, con `tolerante` correcto y sin datos sensibles.

6. **La prueba de texto del auditor no impide filtrar claves primarias.** El contrato lo prohíbe (`.superpowers/.../plan.md:812`), pero la prueba solo usa `expectsOutputToContain` (`.superpowers/.../plan.md:863-873`) y no verifica ausencia de los IDs. Corrección: usar un ID distintivo y comprobar que no aparece, o comparar exactamente toda la salida textual.

7. **Faltan casos de JSON con avisos y errores de uso.** No hay prueba para un modelo sin columnas en modo `--json`, ni para uso inválido con `--json`, aunque el contrato exige JSON puro y código 2 (`.superpowers/.../plan.md:793-810`). Corrección: agregar ambos casos y verificar que stdout sea JSON válido, los avisos estén en `avisos` y los errores de uso salgan por error/stderr con código 2.

8. **Varias verificaciones no tienen resultado esperado literal.** El PHPStan y la verificación documental de Tarea 2 (`.superpowers/.../plan.md:1033-1037`) y de Tarea 4 (`.superpowers/.../plan.md:1266-1282`) carecen de salida/estado esperado explícito. Corrección: declarar `exit 0`, `[OK] No errors`, ausencia de skipped/incomplete y JSON/documentos válidos según corresponda.

9. **Hay una referencia no verificable.** `.superpowers/.../plan.md:1130` cita “la spec de piezas comunes (`:39`, `:176`)” sin nombre ni ruta; no existe una referencia local identificable. Corrección: indicar archivo, ruta y commit, o eliminar esa afirmación.

CRITICA: OBJECIONES
```

PLAN_LISTO

## Crítica externa directa y motivo de sellado excepcional (2026-12-11)

La cadena automática de críticos terminó con rc=6: Copilot no estaba disponible y DeepSeek no tenía saldo; la ruta
automática no produjo una crítica. Se solicitó entonces crítica directa a Antigravity, cuenta 2, modelo
`gemini-4-neon-high`, mediante `flock ~/.cache/agy1.turno`, sin datos de clientes, RUT ni correos.

La crítica directa señaló como bloqueantes: (1) la guía de recifrado puede dar falsos ceros con
`APP_PREVIOUS_KEYS`, doble-cifrar `cifrado_ajeno` y omitir filas por scopes/soft deletes; (2) el auditor no detecta
`HEFESTO_CIFRADO_ESTRICTO` cuando solo existe en el entorno y no en `config()`; (3) `esTolerante()` y el auditor
deben validar igual que el constructor, rechazando `:`, `:tolerant` y opciones combinadas desconocidas.
También recomendó manejar valores no string en `get()`, aclarar stdout/stderr de `--json`, ampliar documentación y
casos de borde. Estas observaciones quedan registradas para el arquitecto/revisión; el alcance constructor de este
carril aplica los cambios pendientes ya definidos por la revisión 3.

Por autorización expresa de César del 11-dic, se sella con `ARQ_CRITICA_PLAN=0`: la crítica fue obtenida por la vía
directa autorizada, pero la cadena automática no respondió y no se puede convertir su respuesta en una nueva ronda de
planificación sin reabrir el plan y cambiar el alcance.
