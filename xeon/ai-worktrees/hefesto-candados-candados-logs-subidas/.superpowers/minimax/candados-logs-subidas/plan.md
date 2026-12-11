# Plan candados-logs-subidas — ni logs con la petición entera o secretos, ni subidas de archivos sin tipo y tamaño (CAN-W12 + CAN-W13)

Repo: `hefesto-laravel-candados` (entidad Hefesto, cuenta `buguenocesar92`). Worktree
`~/ai-worktrees/hefesto-candados-candados-logs-subidas`, rama `feature/candados-logs-subidas` desde `origin/develop`.
Origen: `~/Dev/reports/personal/hefesto-paquetes-seguridad-brecha-20261201.md`, tabla fila 20, carril 5, Anexo C
«CAN-W12» y «CAN-W13».

**Precondición de construcción (bloqueante):** este carril analiza código con `nikic/php-parser`, que entra como
dependencia **directa** con el carril `candados-h01-h03` (H-02/H-03, worktree
`~/ai-worktrees/hefesto-laravel-candados-h01-h03`, `composer.json`). Antes de construir:
1. `git -c core.fsmonitor=false fetch origin && git rebase origin/develop` (el plan está commiteado en la rama).
2. `grep -q '"nikic/php-parser"' composer.json` dentro de `"require"`. Si no está, **no construir**: escribir
   `bloqueo.md` («esperando el merge de candados-h01-h03») y salir. Este carril **no** agrega la dependencia (chocaría
   con la misma línea de `composer.json` que modifica H-01..H-03).

Versión objetivo: candados 0.4.0 (la sube el release). Los dos candados nuevos **no entran en `Candados::todos()`**.

## Diagnóstico

- El paquete no mira logs ni subidas: `grep -rn "Log::\|logger(\|SensitiveParameter\|FileUpload\|mimes" src/` no da
  resultados (`641ef01`).
- **Logs (CAN-W12).** El defecto real más común es `Log::info('…', $request->all())`: el log se lleva la contraseña,
  el RUT y cualquier campo del formulario a un archivo que se respalda, se rota y se lee con menos control que la
  base (Ley 21.719, art. 14 quinquies; ASVS 5 V16). Variantes reales: `['token' => $token]`, `$usuario->toArray()`,
  `$request->input('password')` en el contexto. Complemento de lenguaje: `#[\SensitiveParameter]` (PHP 8.2+) oculta
  el valor del parámetro en las trazas de pila; sin él, una excepción dentro de `verificar(string $password)` deja la
  contraseña en el log de errores.
  - Choque evitado: el destino de los canales de log (equivalente de H-05 para logs) queda **fuera** de este carril,
    para no tocar `ErroresNoSalenDelPais` mientras lo cambia `candados-h04-h08`.
- **Subidas (CAN-W13).** Filament: `FileUpload::make('adjunto')` sin `->acceptedFileTypes()` (o `->image()`) acepta
  cualquier tipo, y sin `->maxSize()` cualquier tamaño hasta el límite de PHP: un `.html` o `.svg` servido desde un
  disco público es XSS almacenado, y un archivo enorme es DoS. Validación de Laravel: `'required|file'` o
  `['required', 'image']` sin `mimes:`/`mimetypes:`/`extensions:` (para `file`) ni `max:` tienen el mismo problema, igual
  que `File::types([...])` sin `->max()`. Psalm (`file`) cubre path traversal, no tipo ni tamaño.
  - `image` ya restringe a tipos de imagen (sin SVG por omisión desde Laravel 12): basta exigirle `max:`.
- Técnica: análisis del árbol sintáctico con `nikic/php-parser` 5 (`ParserFactory::createForNewestSupportedVersion()`,
  `NodeTraverser` + `NameResolver` para resolver `use`, `NodeFinder`), igual que H-02/H-03 tras su carril. Un archivo
  que no parsea es un **fallo** con su ruta, nunca un salto silencioso.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: dos candados con la forma de los existentes. H-02, H-03 y estos
  dos serán cuatro usos del parseo; la extracción de un índice compartido archivo→AST es CAN-W18 (rendimiento, carril
  aparte), no se adelanta aquí.

## Reglas para el constructor (obligatorias)

- Preparación (una vez, tras la precondición): `~/bin/carga-segura candados-composer -- composer install --no-interaction --prefer-dist --no-progress`.
  Nunca `composer update` ni `require`. No commitear `composer.lock`.
- Los tests de aceptación se copian **literalmente**. Si uno parece incorrecto, escribir
  `.superpowers/minimax/candados-logs-subidas/bloqueo.md` con el motivo y la salida literal; no editarlo.
- Orden por tarea: fixtures + test → `verificar.sh <slug> <N> --rojo '<comando>'` → código mínimo →
  `verificar.sh <slug> <N> '<comando>'` → commit `git -c core.fsmonitor=false commit --only -- <rutas>`.
- Commits en español, Conventional Commits (`security(candados): …`), **sin `Co-Authored-By` ni atribución a IA**.
- **Prohibido** exportar, definir o subir `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX_*`, y
  editar `~/bin/carga-segura`, `~/.config/carga-segura.max` o cualquier archivo fuera del worktree (incluida la skill
  `minimax-con-arquitecto-claude`).
- Nada de `git stash`, `git reset --hard`, `git push`, ni leer `.env`.
- PHPStan nivel 8 **sin baseline** y sin `@phpstan-ignore` nuevos en `src/`. `declare(strict_types=1);` en todo
  archivo nuevo de `src/` y `tests/`.
- Las fixtures de `tests/Fixtures/Logs/` y `tests/Fixtures/Subidas/` son **texto** (namespace `App\…`, no se
  autocargan, como `tests/Fixtures/Cumple/app`): el candado solo las parsea. No agregarlas al autoload.


- **Mensaje de los fallos (vale para todos los candados de este plan):** el tercer argumento de cada
  `Assert::assertSame([], $fallos, …)` es una frase de encabezado **seguida de `"\n".implode("\n", $fallos)`**, como
  en `src/Candados/SinCdnDeFuentesNiIconos.php:160-164`. Sin eso las líneas quedan en la `ComparisonFailure` y no en
  `getMessage()`, que es lo que miran `toThrow(…, $texto)` y `str_contains($falla->getMessage(), …)`. El encabezado y
  los consejos fijos no nombran ninguna ruta, cabecera, directiva, función, clase ni clave concreta: solo las líneas
  de hallazgo las nombran (si no, un test de ausencia o de presencia pasaría por el texto fijo). Única excepción: lo
  que una regla de este plan pide expresamente en el consejo (p. ej. `publicas:`, `shouldBeStrict`, `Model::unguard()`).

### Restricciones del constructor (regla de dev-8a, 2026-12-01)

- Prohibido `docker` en cualquier forma y la inspección de contenedores o procesos ajenos (`docker inspect`,
  `ps e`, `/proc/<pid>/environ`, etc.).
- Prohibido leer el entorno o las credenciales de otros procesos o contenedores.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- El motor de pruebas queda fijo: Pest (`./vendor/bin/pest` vía `~/bin/carga-segura`), con los comandos exactos de este
  plan. No se cambia por otro ni se agregan opciones que salten pruebas.

## Tarea 1 — Candado `LogsSinDatosPersonales` (CAN-W12)

Archivos:
- `src/Candados/LogsSinDatosPersonales.php` (nuevo)
- `tests/Candados/LogsSinDatosPersonalesTest.php` (nuevo, literal)
- Fixtures de texto (contenido exacto):

`tests/Fixtures/Logs/Cumple/app/Http/Controllers/AccesoController.php`:
```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Log;

class AccesoController
{
    public function ingresar(Request $request): bool
    {
        $valida = Hash::check($request->input('password'), (string) $request->user()?->password);

        Log::info('intento de ingreso', ['usuario_id' => $request->user()?->id, 'valida' => $valida]);
        logger()->warning('ingreso fallido', ['ip_prefijo' => substr((string) $request->ip(), 0, 7)]);

        return $valida;
    }

    public function cambiarClave(#[\SensitiveParameter] string $password, #[\SensitiveParameter] string $token): void
    {
        Log::channel('auditoria')->notice('cambio de clave solicitado');
    }
}
```

`tests/Fixtures/Logs/NoCumple/app/Http/Controllers/AccesoController.php`:
```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;

class AccesoController
{
    public function ingresar(Request $request): void
    {
        Log::info('intento de ingreso', $request->all());
    }

    public function recuperar(Request $request, string $token): void
    {
        Log::channel('auditoria')->debug('enlace de recuperación', ['token' => $token]);
        info('clave recibida', ['clave' => $request->input('password')]);
    }

    public function verificar(string $password): bool
    {
        logger('usuario verificado', request()->user()?->toArray() ?? []);

        return $password !== '';
    }
}
```

`tests/Fixtures/Logs/NoCumple/app/Services/Sincronizador.php`:
```php
<?php

declare(strict_types=1);

namespace App\Services;

use Illuminate\Support\Facades\Log as Bitacora;

class Sincronizador
{
    public function sincronizar(array $vecino): void
    {
        Bitacora::error('falló la sincronización', ['vecino' => $vecino, 'peticion' => request()->all()]);
    }
}
```

`tests/Fixtures/Logs/NoCumple/app/Roto.php` **no** se crea en el directorio anterior; el archivo que no parsea vive
aparte: `tests/Fixtures/Logs/Roto/app/Roto.php` con el contenido `<?php class Roto {` (sin cerrar).

Contrato (`final class LogsSinDatosPersonales extends Candado`):

```php
/**
 * @param  list<string>|null  $directorios  por omisión `app` y `routes` en la raíz
 * @param  array<string, string>  $excepciones  sufijo de ruta de archivo (p. ej. `app/Support/Auditoria.php`) => motivo
 */
public function __construct(
    private readonly ?array $directorios = null,
    private readonly array $excepciones = [],
) {}

public function registrar(): void; // dos it(), con estos títulos:
// 'ningún log se lleva la petición entera, un modelo entero ni un secreto'
// 'los parámetros con contraseñas o tokens llevan #[\SensitiveParameter]'

public function ningunLogCargaLaPeticionNiSecretos(): void;
public function parametrosSensiblesMarcados(): void;
```

Reglas exactas:
1. Directorio inexistente → `Assert::fail("no existe el directorio «{$dir}»")`. Recorre `*.php` recursivamente.
   Archivo que no parsea → línea `{ruta}: no se pudo analizar (…)`. Un archivo cuya ruta termina en una clave de
   `$excepciones` con motivo no vacío tras `trim()` se salta; con motivo vacío es una línea `{clave}: excepción sin motivo`.
2. **Llamadas de log**, con nombres resueltos por `NameResolver`:
   - `StaticCall` sobre `Illuminate\Support\Facades\Log` (también con alias de `use`), cualquier método;
   - `MethodCall` cuyo receptor es `Log::channel(…)`, `Log::stack(…)` o `Log::build(…)`, o `logger()` sin argumentos,
     o `logs()`; cualquier método;
   - `FuncCall` a `logger` o `info` **con** argumentos.
3. Dentro de los argumentos de cada llamada de log (recorriendo todas las subexpresiones), es hallazgo:
   - (a) la petición entera: `MethodCall` `all`, `input`, `post`, `json` o `query` **sin argumentos**, cuyo receptor
     es una variable llamada `$request` o `$req`, o la llamada `request()`; y `request()` sin argumentos usada como
     valor;
   - (b) un modelo o arreglo entero: `MethodCall` `toArray`, `getAttributes` o `attributesToArray` sobre cualquier
     receptor;
   - (c) un secreto: una clave literal de arreglo, una variable, o el argumento literal de `input/get/post/string/query`
     sobre un receptor de petición, cuyo nombre en minúsculas es uno de
     `password, password_confirmation, contrasena, clave, token, secret, secreto, api_key, apikey, pin, otp, codigo`.
   Línea por hallazgo: `{ruta relativa al directorio recorrido}:{línea} {descripción}`, donde la descripción nombra lo
   encontrado (`$request->all()`, `request()->all()`, `->toArray()`, `token`, `clave`, `password`…).
4. **Parámetros sensibles:** en `ClassMethod`, `Function_`, `Closure` y `ArrowFunction`, un parámetro cuyo nombre en
   minúsculas es `password, contrasena, clave, token, secret, secreto, apikey, api_key, pin, otp` y que no tiene el
   atributo `SensitiveParameter` (nombre resuelto `SensitiveParameter`) → línea
   `{ruta}:{línea} ${nombre} sin #[\SensitiveParameter]`.
5. Mensaje con encabezado, las líneas y el arreglo (registrar solo identificadores; `#[\SensitiveParameter]`).

Test de aceptación (`tests/Candados/LogsSinDatosPersonalesTest.php`, literal):

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados\LogsSinDatosPersonales;
use PHPUnit\Framework\AssertionFailedError;

$fixtures = dirname(__DIR__).'/Fixtures/Logs';

it('pasa con logs que solo registran identificadores y parámetros marcados', function () use ($fixtures): void {
    $candado = new LogsSinDatosPersonales(directorios: [$fixtures.'/Cumple/app']);

    $candado->ningunLogCargaLaPeticionNiSecretos();
    $candado->parametrosSensiblesMarcados();
});

it('detecta la petición entera, el token, la clave y el modelo entero en los logs', function () use ($fixtures): void {
    try {
        (new LogsSinDatosPersonales(directorios: [$fixtures.'/NoCumple/app']))->ningunLogCargaLaPeticionNiSecretos();
        test()->fail('el candado no detectó los logs con datos personales');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, 'AccesoController.php:14'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, '$request->all()'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'AccesoController.php:19'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'token'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'AccesoController.php:20'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'password'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'AccesoController.php:25'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, '->toArray()'))->toBeTrue($mensaje);
        // El alias de la fachada no lo esconde.
        expect(str_contains($mensaje, 'Sincronizador.php:13'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'request()->all()'))->toBeTrue($mensaje);
    }
});

it('detecta un parámetro de contraseña sin #[\SensitiveParameter]', function () use ($fixtures): void {
    try {
        (new LogsSinDatosPersonales(directorios: [$fixtures.'/NoCumple/app']))->parametrosSensiblesMarcados();
        test()->fail('el candado no detectó los parámetros sin marcar');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, '$password sin #[\SensitiveParameter]'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, '$token sin #[\SensitiveParameter]'))->toBeTrue($mensaje);
    }
});

it('salta un archivo exceptuado con motivo y rechaza la excepción sin motivo', function () use ($fixtures): void {
    $motivos = [
        'Http/Controllers/AccesoController.php' => 'pendiente de reescritura en la 0.4',
        'Services/Sincronizador.php' => 'idem',
    ];

    (new LogsSinDatosPersonales(directorios: [$fixtures.'/NoCumple/app'], excepciones: $motivos))
        ->ningunLogCargaLaPeticionNiSecretos();

    expect(fn () => (new LogsSinDatosPersonales(
        directorios: [$fixtures.'/NoCumple/app'],
        excepciones: ['Services/Sincronizador.php' => ''] + $motivos,
    ))->ningunLogCargaLaPeticionNiSecretos())
        ->toThrow(AssertionFailedError::class, 'Services/Sincronizador.php: excepción sin motivo');
});

it('falla claro con un archivo que no se puede analizar', function () use ($fixtures): void {
    expect(fn () => (new LogsSinDatosPersonales(directorios: [$fixtures.'/Roto/app']))->ningunLogCargaLaPeticionNiSecretos())
        ->toThrow(AssertionFailedError::class, 'no se pudo analizar');
});

it('falla claro si no existe el directorio', function () use ($fixtures): void {
    expect(fn () => (new LogsSinDatosPersonales(directorios: [$fixtures.'/no-existe']))->ningunLogCargaLaPeticionNiSecretos())
        ->toThrow(AssertionFailedError::class, 'no existe el directorio');
});
```

Nota: los números de línea del test (14, 19, 20, 25 en `AccesoController.php`; 13 en `Sincronizador.php`)
corresponden al contenido exacto de las fixtures de arriba; si al copiarlas cambia una línea, la fixture está mal
copiada, no el test.

Verificación:
- Rojo: `bash $S/verificar.sh candados-logs-subidas 1 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/LogsSinDatosPersonalesTest.php'`
- Verde: `bash $S/verificar.sh candados-logs-subidas 1 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/LogsSinDatosPersonalesTest.php'`
  → 6 passed.

## Tarea 2 — Candado `SubidasAcotadas` (CAN-W13)

Archivos:
- `src/Candados/SubidasAcotadas.php` (nuevo)
- `tests/Candados/SubidasAcotadasTest.php` (nuevo, literal)
- Fixtures de texto (contenido exacto):

`tests/Fixtures/Subidas/Cumple/app/Filament/Resources/Expedientes/Schemas/ExpedienteForm.php`:
```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\Expedientes\Schemas;

use Filament\Forms\Components\FileUpload;
use Filament\Forms\Components\SpatieMediaLibraryFileUpload;

class ExpedienteForm
{
    public static function componentes(): array
    {
        return [
            FileUpload::make('respaldo')
                ->acceptedFileTypes(['application/pdf'])
                ->maxSize(10240)
                ->disk('local')
                ->visibility('private'),
            SpatieMediaLibraryFileUpload::make('foto')->image()->maxSize(2048),
        ];
    }
}
```

`tests/Fixtures/Subidas/Cumple/app/Http/Requests/SubirRespaldoRequest.php`:
```php
<?php

declare(strict_types=1);

namespace App\Http\Requests;

use Illuminate\Validation\Rules\File;

class SubirRespaldoRequest
{
    public function rules(): array
    {
        return [
            'respaldo' => ['required', 'file', 'mimes:pdf', 'max:10240'],
            'foto' => 'nullable|image|max:2048',
            'anexo' => ['required', File::types(['pdf'])->max(5 * 1024)],
        ];
    }

    public function metadatos(): array
    {
        // No son reglas: un arreglo con «file» como valor no es validación.
        return ['tipo' => 'file', 'icono' => 'heroicon-o-document'];
    }
}
```

`tests/Fixtures/Subidas/Cumple/app/Livewire/SubirFoto.php`:
```php
<?php

declare(strict_types=1);

namespace App\Livewire;

use Livewire\Attributes\Validate;

class SubirFoto
{
    #[Validate('required|image|max:2048')]
    public $foto;
}
```

`tests/Fixtures/Subidas/NoCumple/app/Filament/Resources/Tramites/Schemas/TramiteForm.php`:
```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\Tramites\Schemas;

use Filament\Forms\Components\FileUpload;

class TramiteForm
{
    public static function componentes(): array
    {
        return [
            FileUpload::make('adjunto'),
            FileUpload::make('foto')->image(),
        ];
    }
}
```

`tests/Fixtures/Subidas/NoCumple/app/Http/Requests/SubirDocumentoRequest.php`:
```php
<?php

declare(strict_types=1);

namespace App\Http\Requests;

use Illuminate\Validation\Rules\File;

class SubirDocumentoRequest
{
    public function rules(): array
    {
        return [
            'documento' => 'required|file',
            'foto' => ['required', 'image'],
            'anexo' => ['required', File::types(['pdf'])],
        ];
    }
}
```

`tests/Fixtures/Subidas/NoCumple/app/Livewire/SubirArchivo.php`:
```php
<?php

declare(strict_types=1);

namespace App\Livewire;

use Livewire\Attributes\Validate;

class SubirArchivo
{
    #[Validate('file')]
    public $archivo;
}
```

Contrato (`final class SubidasAcotadas extends Candado`):

```php
/**
 * @param  list<string>|null  $directorios  por omisión `app` en la raíz
 * @param  array<string, string>  $excepciones  sufijo de ruta de archivo => motivo
 */
public function __construct(
    private readonly ?array $directorios = null,
    private readonly array $excepciones = [],
) {}

public function registrar(): void; // dos it(), con estos títulos:
// 'todo campo de subida de Filament acota tipo y tamaño'
// 'toda regla de validación de archivos exige tipo y tamaño'

public function losCamposDeSubidaAcotanTipoYTamano(): void;
public function lasReglasDeArchivoExigenTipoYTamano(): void;
```

Reglas exactas (directorios, archivos que no parsean y excepciones: igual que la regla 1 de la Tarea 1):
1. **Filament:** cada `StaticCall` `make` sobre `Filament\Forms\Components\FileUpload` o
   `Filament\Forms\Components\SpatieMediaLibraryFileUpload` (nombres resueltos). Se sube por la cadena de
   `MethodCall` que la envuelve y se juntan los nombres de método. Falta de tipo si no hay `acceptedFileTypes`,
   `image` ni `avatar`; falta de tamaño si no hay `maxSize`. Línea: `{ruta}:{línea} {Clase}::make('{campo}') sin
   acceptedFileTypes()` y/o `sin maxSize()` (el campo, si el primer argumento es literal).
2. **Reglas en texto:** un `String_` cuyo contenido, separado por `|`, tiene un token (antes de `:`) `file` o `image`
   y que, o contiene `|`, o es exactamente `file`/`image` como argumento de un atributo `Validate` o `Rule` (Livewire),
   o es un elemento de un `Array_` en forma de lista que tiene al menos otro elemento literal entre
   `required, nullable, sometimes, bail` o que empieza con `max:`, `min:`, `size:`, `mimes:`, `mimetypes:`,
   `extensions:`. En esa regla (los tokens de la cadena, o los elementos literales de la lista):
   - `file` exige un `mimes:`, `mimetypes:` o `extensions:` y un `max:`;
   - `image` exige un `max:`.
   Línea: `{ruta}:{línea} regla «{texto de la regla}» sin tipo` y/o `sin max`. Para la forma en lista, el texto es
   los elementos literales unidos por `|`.
3. **Reglas como objeto:** `StaticCall` `types` o `image` sobre `Illuminate\Validation\Rules\File` cuya cadena no
   incluye `max` → `{ruta}:{línea} File::{método}() sin ->max()`.
4. Un arreglo asociativo cuyo valor es `'file'` sin hermanos de regla (como `metadatos()` de la fixture) **no** es
   regla: no da hallazgo.

Test de aceptación (`tests/Candados/SubidasAcotadasTest.php`, literal):

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados\SubidasAcotadas;
use PHPUnit\Framework\AssertionFailedError;

$fixtures = dirname(__DIR__).'/Fixtures/Subidas';

it('pasa con campos de Filament y reglas que acotan tipo y tamaño, sin confundir metadatos con reglas', function () use ($fixtures): void {
    $candado = new SubidasAcotadas(directorios: [$fixtures.'/Cumple/app']);

    $candado->losCamposDeSubidaAcotanTipoYTamano();
    $candado->lasReglasDeArchivoExigenTipoYTamano();
});

it('detecta FileUpload sin tipos ni tamaño y la imagen sin tamaño', function () use ($fixtures): void {
    try {
        (new SubidasAcotadas(directorios: [$fixtures.'/NoCumple/app']))->losCamposDeSubidaAcotanTipoYTamano();
        test()->fail('el candado no detectó los campos de subida abiertos');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, "TramiteForm.php:14 FileUpload::make('adjunto') sin acceptedFileTypes()"))->toBeTrue($mensaje);
        expect(str_contains($mensaje, "make('adjunto')"))->toBeTrue($mensaje);
        expect(str_contains($mensaje, "TramiteForm.php:15 FileUpload::make('foto')"))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'sin maxSize()'))->toBeTrue($mensaje);
        // ->image() cuenta como tipo: la foto solo falla por tamaño.
        expect(str_contains($mensaje, "make('foto') sin acceptedFileTypes()"))->toBeFalse($mensaje);
    }
});

it('detecta las reglas de archivo sin tipo ni max, en texto, en lista, como objeto y en un atributo de Livewire', function () use ($fixtures): void {
    try {
        (new SubidasAcotadas(directorios: [$fixtures.'/NoCumple/app']))->lasReglasDeArchivoExigenTipoYTamano();
        test()->fail('el candado no detectó las reglas abiertas');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, 'SubirDocumentoRequest.php:14 regla «required|file»'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'SubirDocumentoRequest.php:15 regla «required|image»'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'SubirDocumentoRequest.php:16 File::types() sin ->max()'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'SubirArchivo.php:11 regla «file»'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'sin tipo'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'sin max'))->toBeTrue($mensaje);
    }
});

it('salta un archivo exceptuado con motivo', function () use ($fixtures): void {
    (new SubidasAcotadas(directorios: [$fixtures.'/NoCumple/app'], excepciones: [
        'Filament/Resources/Tramites/Schemas/TramiteForm.php' => 'formulario interno de prueba, se borra en la 0.4',
    ]))->losCamposDeSubidaAcotanTipoYTamano();
});

it('falla claro si no existe el directorio', function () use ($fixtures): void {
    expect(fn () => (new SubidasAcotadas(directorios: [$fixtures.'/no-existe']))->losCamposDeSubidaAcotanTipoYTamano())
        ->toThrow(AssertionFailedError::class, 'no existe el directorio');
});
```

Verificación:
- Rojo: `bash $S/verificar.sh candados-logs-subidas 2 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/SubidasAcotadasTest.php'`
- Verde: `bash $S/verificar.sh candados-logs-subidas 2 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/SubidasAcotadasTest.php'`
  → 5 passed.

## Tarea 3 — Fachada, README y CHANGELOG

Archivos: `src/Candados.php`, `README.md`, `CHANGELOG.md`.

```php
/**
 * @param  list<string>|null  $directorios
 * @param  array<string, string>  $excepciones
 */
public static function logsSinDatosPersonales(?array $directorios = null, array $excepciones = []): void
{
    (new LogsSinDatosPersonales($directorios, $excepciones))->registrar();
}

/**
 * @param  list<string>|null  $directorios
 * @param  array<string, string>  $excepciones
 */
public static function subidasAcotadas(?array $directorios = null, array $excepciones = []): void
{
    (new SubidasAcotadas($directorios, $excepciones))->registrar();
}
```

- Fuera de `todos()`, con el párrafo «**No está en `todos()` todavía, a propósito.**» y su motivo (análisis
  sintáctico con falsos positivos posibles; necesita medir antes).
- README: dos filas (`logsSinDatosPersonales`, `subidasAcotadas`).
- CHANGELOG `## [Sin publicar]` → `### Seguridad`: una viñeta por candado.

Verificación: `bash $S/verificar.sh candados-logs-subidas 3 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Adopcion'` → verde.

## Tarea final — Verificación completa

- `bash $S/verificar.sh candados-logs-subidas final './vendor/bin/pint --test'`
- `bash $S/verificar.sh candados-logs-subidas final 'XDEBUG_MODE=off ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
- `bash $S/verificar.sh candados-logs-subidas final 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest'`
  → todo verde, 11 tests más que la línea base de develop tras el merge de H-01..H-03.
- `bash $S/verificar.sh candados-logs-subidas final 'composer audit --format=plain'`
- `bash $S/verificar.sh candados-logs-subidas final 'red-team-fuzzer .'`
- `bash $S/verificar.sh candados-logs-subidas final 'universal-pattern-detector --with-semgrep .'`
  (si un escáner marca **solo** las fixtures `NoCumple` —que registran `$request->all()` a propósito—, la salida queda registrada por `verificar.sh` (nunca a mano en `verificacion.txt`) y se explica en `reporte.md` con la regla y la ruta, sin tocarlas; si marca algo en `src/`, se corrige).

Criterios de aceptación: los seis comandos con salida 0 (o la constancia de arriba solo para fixtures `NoCumple`);
`git status` limpio salvo `.superpowers/`.

## Dependencias y choques con otros carriles

- **Depende del merge de `candados-h01-h03`** a develop (dependencia directa `nikic/php-parser`). Ver la precondición.
- No toca `ErroresNoSalenDelPais` (H-05, `candados-h04-h08`): el destino de los canales de log queda fuera.
- Compartidos con todos los carriles: `src/Candados.php`, `README.md`, `CHANGELOG.md` (choques textuales; rebase
  conservando ambas partes).

## Fuera de alcance

- Destino de los canales de `config('logging')` (después de H-05).
- `->store()` sobre `$request->file()` sin validación previa (es flujo de datos: taint, CAN-W05).
- Disco `public` sin `->visibility('private')` (depende del caso; otra regla).
- Campos de subida configurados en varias sentencias (`$campo = FileUpload::make(); $campo->maxSize()`): dan falso
  positivo y se eximen con motivo.
- Índice AST compartido entre candados (CAN-W18).
- Meter los candados en `todos()` (CAN-W19).
- El gemelo municipal `laravel-muni-candados`.
- Subir versión, tag y release.

PLAN_LISTO
