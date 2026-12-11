> **r2 de `auditoria-borrado-rutas` (2-dic, decidido por el orquestador).** El código no cambia: es el del r1 hasta `42c5181`.
> Motivo: el orquestador pidió por error PHPStan local (prohibido por el plan; lo cubre el job «Pint + PHPStan + Pest» del CI) y un detector con --with-semgrep; el r2 re-ejecutó además comandos de MiniMax ajenos al plan (con un test fuera de alcance ya apartado) y quedó con rojos permanentes. En el r3 solo se re-ejecutan comandos literales del plan. Como `verificacion.txt` es solo de anexar, la evidencia se rehace en este slug; los rojos TDD del r1
> quedan como historia en `.superpowers/minimax/auditoria-borrado-rutas/verificacion.txt`.

# Rutas de documentos validadas antes de borrar (privacidad) — `hefesto-laravel-shared`

- **Verificación ajustada 2-dic: sin Xeon (tests puntuales locales; evidencia final gh pr checks).**
- Rama: `fix/auditoria-borrado-rutas` · worktree: `~/ai-worktrees/hefesto-laravel-shared-auditoria-borrado-rutas`
- Base: `origin/develop` = `9681df1` (Merge PR #6, strix-rango-remoto).
- Slug del arquitecto: `auditoria-borrado-rutas`.
- Hallazgo que cubre: el reportado por otra sesión el 1-dic (no tiene id en
  `~/Dev/reports/personal/auditoria-hefesto-hefesto-laravel-shared-20261201.md`; ese informe no leyó `Supresiones` ni
  `AplicarRetencion` más allá de la evidencia): «`Bitacora::suprimirArchivos` y `AplicarRetencion` no validan la ruta
  antes de borrar archivos». Más el barrido pedido de todos los puntos del paquete que leen, mueven o borran archivos.
- **Carril hermano en construcción**: `fix/auditoria-rut-bitacora` (H1–H4 del informe) toca `src/RutHelper.php`,
  `src/RutValido.php`, `src/Sso/SsoClaims.php`, `src/Privacidad/InmutabilidadEnBaseDeDatos.php`, una migración nueva,
  `src/HefestoSharedServiceProvider.php` y el `CHANGELOG.md` (fija «Próxima versión: **0.3.0**»). Este plan **no toca
  ninguno de esos archivos salvo el CHANGELOG**, y en él solo agrega una entrada bajo `## [Sin publicar]`. Cuando ese
  carril esté fusionado en `develop`, **el orquestador** rebasa esta rama sobre `develop` y resuelve el conflicto del
  CHANGELOG (el constructor no rebasa ni cambia de rama).
- Crítica de zona sensible: Opus solo lectura, 1-dic, CAMBIOS aplicados (ver critica-opus.md). B1 (discos locales
  envueltos por `scoped`/`prefix`/`read-only`) → «Clasificación del disco» en Diseño y test con disco `scoped`
  (Tarea 1). B2 (ruta de respuesta comprobada contra el disco antes de propagar) → `exigirRutasValidas(..., $adicionales)`
  (Tarea 2) y su test (Tarea 4). M1 (rojo de la ruta en blanco), M2 (MariaDB caído → `bloqueo.md`), M3 (CHANGELOG exige
  0.3.0) y M4 (ventana TOCTOU con la llamada al maestro) aplicados.

## Diagnóstico

Verificado en el código de la base `9681df1`. Flysystem verificado en el `vendor/` del checkout principal
(`league/flysystem` 3.36.0 según su `composer.lock`; el lock no se versiona en este repo, así que la versión exacta que
instale el constructor puede variar dentro de `^3`).

### El hallazgo: **confirmado en parte** (lo confirmado es grave; lo no confirmado es por suerte, no por diseño)

1. **El paquete no valida ninguna ruta antes de borrar.** `src/Privacidad/Bitacora.php:581-640`
   (`suprimirArchivos`): `pluck($columna)` (`:597`) trae la ruta cruda de la base y la pasa tal cual a
   `$disco->exists((string) $ruta)` (`:609`) y `$disco->delete((string) $ruta)` (`:618`). Columnas con ruta:
   `ARCHIVOS` (`:194-197`): `privacidad_solicitudes.respuesta_path`, `.acreditacion_path`,
   `privacidad_consentimientos.evidencia_path`, `.acreditacion_path`. Disco: `privacidad.disco_evidencia`
   (`resolverDisco`, `:667-687`).
2. **De dónde vienen esas rutas (ninguna se valida al escribir):**
   - `Consentimientos::otorgar()` guarda `$opciones['evidencia_path']` crudo (`src/Privacidad/Consentimientos.php:98`);
     `acreditacionDe()` (`:213-233`) solo hace `trim` y exige no vacío.
   - `Solicitudes::registrar()` → `acreditacionDe()` (`src/Privacidad/Solicitudes.php:84`, `:229-246`), solo `trim`.
   - `Solicitudes::resolver()` guarda `respuesta_path` crudo (`:177`), desde `acoger()`/`acogerParcialmente()`
     (`:139-147`).
   - `Supresiones::aplicar($solicitud, $fundamento, $respuestaPath)` (`src/Privacidad/Supresiones.php:197`): la ruta que
     manda el panel del funcionario se escribe con `acoger()` (`:276`) **y se borra en la misma transacción** por
     `desvincular()` (`:301`). Es entrada de usuario que llega directo a un `delete()`.
   - Cualquier fila manipulada en la base (o creada a mano por un adoptante) entra por el mismo camino.
3. **Qué frena hoy Flysystem por su cuenta, y qué no** (`vendor/league/flysystem/src/WhitespacePathNormalizer.php:22-54`,
   `PathPrefixer.php:24-27`):
   - Frena `..` que sube **sobre** la raíz del disco y caracteres de control (incluido el byte nulo), lanzando
     `League\Flysystem\PathTraversalDetected` / `CorruptedPathDetected`. Pero (a) es accidental: el paquete no lo
     pide ni lo prueba; (b) la excepción **lleva la ruta en el mensaje** —y la ruta suele llevar el RUT
     (`Bitacora.php:114-117`)—, o sea dato personal a los logs; (c) escapa como excepción de League, fuera del
     vocabulario del módulo.
   - **No** frena `..` que se queda dentro del disco (`consentimientos/../otro-sistema/x.pdf` borra
     `otro-sistema/x.pdf`): en un disco compartido (el `local` de Laravel, un bucket S3/R2) eso borra documentos de otra
     persona o de otro sistema. **Confirmado.**
   - **No** resuelve enlaces simbólicos en disco local: `enlace/x` con `enlace → /fuera` borra `/fuera/x`, fuera de la
     raíz. **Confirmado** (lo reproduce el test de la Tarea 2).
   - Convierte `\` en `/` y quita la `/` inicial (`/etc/passwd` pasa a `etc/passwd` relativo a la raíz): no escapa, pero
     una ruta absoluta guardada nunca borró lo que el adoptante creía; hoy se cuenta como «no encontrado» en silencio.
4. **Borrado parcial antes de fallar.** `desvincular()` recorre `TABLAS` (`Bitacora.php:90-167`, solicitudes antes
   que consentimientos) y borra tabla por tabla (`:313`). Una ruta mala en `privacidad_consentimientos` se descubre
   después de haber borrado los documentos de `privacidad_solicitudes` del mismo titular: la transacción vuelve atrás
   pero esos archivos no vuelven.
5. **`AplicarRetencion`: no borra archivos por sí misma** (sin `Storage` en `src/Privacidad/AplicarRetencion.php`).
   Llega al borrado por `$this->bitacora->desvincular($titular)` (`:354`), **después** de propagar al maestro (`:197`)
   y de `purgarDatosSensibles()` del adoptante (`:297`). Consecuencias hoy: una sola ruta mala aborta la corrida
   entera (el `finally` `:220-248` publica la constancia con `completa: false`), el titular ya quedó suprimido en el
   maestro y la corrida siguiente vuelve a abortar en el mismo titular: la retención de todo el sistema queda
   bloqueada por una fila. El hallazgo, para `AplicarRetencion`, se confirma como «no valida» pero el vector pasa por
   `Bitacora`; lo que sí es propio de `AplicarRetencion` es esa falta de aislamiento y de informe.
6. **`Supresiones::aplicar`**: mismo orden (propaga `:260`, purga del adoptante `:282`, `desvincular` `:301`); una ruta
   mala hoy se descubre después de hablar con el maestro.

### Barrido del resto del paquete (todos los `Storage`/`File`/`unlink`/`file_*` de `src/`)

| Punto | Origen de la ruta | Evaluación |
|---|---|---|
| `Bitacora::suprimirArchivos` `:597-618` | base de datos / entrada del funcionario | **Vulnerable** (arriba). Se arregla. |
| `Assets::versionado` `src/Assets.php:35-37` | plantilla Blade (desarrollador) | `public_path($ruta)` + `File::exists/lastModified`: con `..` es un oráculo de existencia/mtime, sin leer ni borrar contenido, y la ruta no viene del usuario. Fuera de alcance (baja). |
| `ConfigurarCorreoCommand` `src/Console/ConfigurarCorreoCommand.php:31,142,159` | fija: `base_path('.env')` | Sin vector. |
| `ContratoDeEnvExample` `src/Testing/ContratoDeEnvExample.php:63,161` | código de test del adoptante | Sin vector (solo tests). |
| `DecodificadorAcotado` `src/Imagen/DecodificadorAcotado.php:59-85` | recibe binario, no ruta | Sin vector. |
| `LimpiarDatosOperativosCommand` `:77` | `DB::table()->delete()` de tablas de config | No toca archivos. |
| `EntregaDeCopia`, `ExportarRatCommand` (exportaciones) | — | No leen ni escriben archivos (salida por consola / objeto). |
| `TitularDeDatos::purgarDatosSensibles()` | código del adoptante | Fuera del paquete; se le ofrece la misma función (ver Fuera de alcance). |

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un arreglo de causa: una función de validación pura
  (`RutaDeEvidencia`, estática y sin estado) llamada en los cuatro puntos de escritura y en el único punto de borrado,
  más una excepción del dominio. No hay variación de comportamiento que encapsular ni jerarquía que componer: la
  diferencia local / S3-R2 / no soportado es una clasificación de tres ramas dentro de la misma función, no una familia
  de estrategias.

## Diseño (lo que construyen las tareas)

**`Hefesto\Shared\Privacidad\RutaDeEvidencia`** (`src/Privacidad/RutaDeEvidencia.php`, `final`, solo estáticos):

```php
/** null o en blanco → null; lo demás → validar(). Para los puntos de escritura. */
public static function opcional(?string $ruta): ?string;

/** Forma + prefijo, sin tocar ningún disco. Devuelve la ruta TAL CUAL (no la reescribe). */
public static function validar(string $ruta): string;

/** validar() + en disco local, que la ruta (o su ancestro existente más cercano) resuelva dentro de la raíz. */
public static function resolverEn(\Illuminate\Contracts\Filesystem\Filesystem $disco, string $ruta): string;
```

Reglas de `validar()`, **en este orden** (el primer motivo que aplica es el que se informa):

1. `trim($ruta) === ''` → `VACIA`.
2. `preg_match('/\p{C}/u', $ruta) !== 0` → `CARACTER_NO_PERMITIDO` (control, byte nulo, formato como U+202E; y
   UTF-8 inválido, porque ahí `preg_match` devuelve `false`).
3. `str_contains($ruta, '\\')` → `SEPARADOR_WINDOWS`.
4. `str_starts_with($ruta, '/')` o `preg_match('/^[A-Za-z][A-Za-z0-9+.\-]*:/', $ruta) === 1` (unidad `C:` o esquema
   `s3:`, `file:`) → `ABSOLUTA`.
5. Por cada segmento de `explode('/', $ruta)`: `''` → `SEGMENTO_VACIO`; `'.'` o `'..'` → `SEGMENTO_RELATIVO`.
6. Prefijo: `config('privacidad.prefijo_evidencia')`. `null` → sin prefijo. Si no es string → `PREFIJO_INVALIDO`.
   `$p = trim(trim($valor), '/')`; si `$p === ''` → sin prefijo. Si `$p` no pasa las reglas 1–5 → `PREFIJO_INVALIDO`
   (con la excepción interna como `previous`). Con prefijo, la ruta tiene que cumplir `str_starts_with($ruta, $p.'/')`;
   si no → `FUERA_DEL_PREFIJO`.

**Clasificación del disco (falla cerrado; B1 de la crítica).** Mirar solo `getAdapter() instanceof
LocalFilesystemAdapter` no basta: `FilesystemManager::createFlysystem()` (`vendor/laravel/framework/src/Illuminate/
Filesystem/FilesystemManager.php:412-420`) envuelve el adaptador en `PathPrefixedAdapter` cuando el disco tiene
`prefix` (el driver `scoped` siempre lo pone, `:372-403`) y en `ReadOnlyFilesystemAdapter` con `read-only`. Con eso
un disco local `scoped` dejaría de parecer local y el enlace simbólico pasaría. `createScopedDriver()` construye el
disco con la configuración del disco padre, así que `getConfig()['driver']` sigue diciendo `local` aunque el adaptador
venga envuelto. Regla, en este orden:

1. `! $disco instanceof \Illuminate\Filesystem\FilesystemAdapter` → `DISCO_NO_SOPORTADO` (una implementación propia
   del contrato no deja ver qué hay detrás: no se borra a ciegas).
2. `$disco->getAdapter() instanceof \League\Flysystem\Local\LocalFilesystemAdapter` **o**
   `($disco->getConfig()['driver'] ?? null) === 'local'` → **local**: comprobación de la raíz (abajo). La primera
   condición cubre `Storage::fake()`, que es local aunque el disco original fuera `s3`; la segunda cubre `scoped`,
   `prefix` y `read-only` sobre `local`.
3. `($disco->getConfig()['driver'] ?? null) === 's3'` (S3 y R2, también envueltos por `scoped`) → **remoto sin
   enlaces**: bastan forma y prefijo.
4. Cualquier otro driver (`ftp`, `sftp`, drivers propios) → `DISCO_NO_SOPORTADO`. En SFTP hay enlaces del lado del
   servidor que el módulo no puede comprobar. Si un adoptante lo necesita, se agrega con su test.

En disco local, `$disco->path('')` ya incluye el `prefix` del disco (`FilesystemAdapter::__construct`, `:117-121`), así
que la «raíz» que se compara es la carpeta del disco `scoped` y no la del padre. Es más estricto, y está bien que lo
sea.

`resolverEn()`:

```php
$ruta = self::validar($ruta);

if (! $disco instanceof \Illuminate\Filesystem\FilesystemAdapter) {
    throw new RutaDeEvidenciaInvalida(RutaDeEvidenciaInvalida::DISCO_NO_SOPORTADO);
}

$driver = $disco->getConfig()['driver'] ?? null;
$esLocal = $disco->getAdapter() instanceof \League\Flysystem\Local\LocalFilesystemAdapter || $driver === 'local';

if (! $esLocal) {
    if ($driver === 's3') {
        return $ruta; // S3 y R2: no hay enlaces simbólicos; bastan forma y prefijo.
    }

    throw new RutaDeEvidenciaInvalida(RutaDeEvidenciaInvalida::DISCO_NO_SOPORTADO);
}

clearstatcache(true); // bajo Octane la caché de realpath vive horas
$raiz = realpath($disco->path(''));
if ($raiz === false) {
    return $ruta; // sin raíz no hay nada que borrar: exists() dará false y se contará como no encontrado
}

$candidato = $disco->path($ruta);
while (! file_exists($candidato) && ! is_link($candidato)) {
    $padre = dirname($candidato);
    if ($padre === $candidato) {
        break;
    }
    $candidato = $padre;
}

$real = realpath($candidato); // false si es un enlace colgante
$dentro = rtrim($raiz, DIRECTORY_SEPARATOR).DIRECTORY_SEPARATOR;
if ($real === false || ($real !== $raiz && ! str_starts_with($real, $dentro))) {
    throw new RutaDeEvidenciaInvalida(RutaDeEvidenciaInvalida::FUERA_DE_LA_RAIZ);
}

return $ruta;
```

**`Hefesto\Shared\Privacidad\RutaDeEvidenciaInvalida`** (`src/Privacidad/RutaDeEvidenciaInvalida.php`)
`extends ArchivoNoSuprimido` — a propósito: todo adoptante que ya atrapa `ArchivoNoSuprimido` («no se suprimió,
revisar y reintentar») cubre este caso sin cambiar código.

```php
public const VACIA = 'vacia';
public const CARACTER_NO_PERMITIDO = 'caracter_no_permitido';
public const SEPARADOR_WINDOWS = 'separador_windows';
public const ABSOLUTA = 'absoluta';
public const SEGMENTO_VACIO = 'segmento_vacio';
public const SEGMENTO_RELATIVO = 'segmento_relativo';
public const FUERA_DEL_PREFIJO = 'fuera_del_prefijo';
public const PREFIJO_INVALIDO = 'prefijo_invalido';
public const FUERA_DE_LA_RAIZ = 'fuera_de_la_raiz';
public const DISCO_NO_SOPORTADO = 'disco_no_soportado';

public function __construct(
    public readonly string $motivo,
    public readonly ?string $donde = null, // «tabla.columna», nunca la ruta
    ?\Throwable $previous = null,
) {
    parent::__construct(
        'Ruta de documento de evidencia rechazada (motivo: '.$motivo.($donde !== null ? ', en '.$donde : '').'). '
        .'Con una ruta así el módulo no guarda ni borra nada, y una supresión que la encuentre NO se da por '
        .'cumplida. La ruta tiene que ser relativa al disco `privacidad.disco_evidencia`, sin `..`, `.`, segmentos '
        .'vacíos, barras invertidas ni caracteres de control, y quedar dentro de `privacidad.prefijo_evidencia` si '
        .'está declarado. Corregir la fila y volver a correr.',
        0,
        $previous,
    );
}
```

**El mensaje nunca incluye la ruta** (suele llevar el RUT). El aviso de log tampoco.

**Estado tras un rechazo (Ley 21.719: una supresión que dice «hecho» sin borrar es incumplimiento):**

- `Bitacora::desvincular()`: valida **todas** las rutas del titular (las cuatro columnas) **antes de borrar la
  primera**; con una inválida lanza `RutaDeEvidenciaInvalida` sin haber borrado nada; la transacción se revierte: el
  titular sigue vinculado, cada ruta sigue en su columna, no hay constancia `bitacora.desvinculada`.
- `AplicarRetencion`: valida antes de propagar al maestro; el titular con una ruta inválida **se salta** (ni maestro,
  ni purga, ni anonimización), se cuenta en `rutas_invalidas` de la constancia `retencion.constancia` y en
  `ResumenDeRetencion::$rutasInvalidas`, y la corrida sigue con los demás. El comando termina con código 1 y lo dice.
  La corrida siguiente lo vuelve a intentar (y a saltar) hasta que alguien corrija la fila.
- `Supresiones::aplicar()`: una `$respuestaPath` con forma inválida se rechaza antes de `tomar()` (la solicitud no
  cambia de estado). Una ruta guardada inválida, **o una `$respuestaPath` que resuelve fuera del disco** (enlace
  simbólico; B2 de la crítica), se rechaza antes de propagar y antes de la purga del adoptante: la solicitud queda
  **en trámite**, queda la evidencia `supresion.fallida` con `causa` = `RutaDeEvidenciaInvalida`, el titular intacto
  (ni maestro, ni purga, ni anonimización), y la excepción sale.
- Escritura (`otorgar`, `registrar`, `acoger`, `acogerParcialmente`): se rechaza antes de abrir la transacción; no se
  crea ni se sella ninguna fila.
- Aviso de log, uno por rechazo en lectura: `Log::warning('privacidad.ruta_de_evidencia_invalida', ['donde' =>
  'tabla.columna', 'motivo' => '<motivo>'])`, exactamente esas dos claves.

## Instalación (una vez, antes de la Tarea 1)

El worktree no trae `vendor/`. `composer.lock` no se versiona (está en `.gitignore`).

Primero, **única edición autorizada de `composer.json`**: en `require-dev`, en orden alfabético (después de
`"larastan/larastan"`), agregar `"league/flysystem-path-prefixing": "^3.25.1",`. Hace falta para el test del disco
`scoped` de la Tarea 1: Laravel lo declara solo como `suggest` (`laravel/framework` composer.json: «Required to use
the scoped driver») y hoy no está instalado. Es solo de desarrollo: no cambia lo que instala un sistema adoptante (el que
usa un disco `scoped` ya lo tiene, o su disco no arranca). No tocar ninguna otra línea de `composer.json`. Después:

```
~/bin/carga-segura bo-composer -- composer install --no-progress --prefer-dist
```

`composer.json` se commitea junto con la Tarea 1.

## Tarea 1: `RutaDeEvidencia` y `RutaDeEvidenciaInvalida`, más la clave `prefijo_evidencia`

Archivos:
- nuevo `src/Privacidad/RutaDeEvidencia.php` (sección Diseño);
- nuevo `src/Privacidad/RutaDeEvidenciaInvalida.php` (sección Diseño);
- `config/privacidad.php`: justo después de `'disco_evidencia' => env('PRIVACIDAD_DISCO_EVIDENCIA'),` (`:87`), agregar
  con su comentario:

```php
    // Directorio dentro de `disco_evidencia` del que el módulo acepta rutas de
    // documentos (por ejemplo `privacidad`). Opcional: sin él, cualquier ruta
    // relativa y limpia dentro del disco es aceptable. Declararlo es lo que
    // impide que una ruta manipulada borre documentos de otro sistema o de otra
    // carpeta cuando el disco es compartido (el `local` de Laravel, un bucket
    // S3/R2). Ver Privacidad\RutaDeEvidencia.
    'prefijo_evidencia' => env('PRIVACIDAD_PREFIJO_EVIDENCIA'),
```

Test de aceptación nuevo, **copiar tal cual**: `tests/Privacidad/RutaDeEvidenciaTest.php` (modelo de estilo:
`tests/Privacidad/BitacoraDesvincularTest.php`; Pest con el `TestCase` de `tests/Pest.php`).

```php
<?php

use Hefesto\Shared\Privacidad\ArchivoNoSuprimido;
use Hefesto\Shared\Privacidad\RutaDeEvidencia;
use Hefesto\Shared\Privacidad\RutaDeEvidenciaInvalida;
use Illuminate\Contracts\Filesystem\Filesystem;
use Illuminate\Filesystem\FilesystemAdapter;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Str;
use League\Flysystem\FilesystemAdapter as AdaptadorFlysystem;

/**
 * La única puerta por la que pasa una ruta de documento antes de guardarse o
 * borrarse. Cada vector tiene su motivo: el motivo es lo único que viaja al
 * log, porque la ruta suele llevar el RUT en el nombre.
 */
beforeEach(function () {
    config(['privacidad.prefijo_evidencia' => null]);
});

function motivoDeRutaRechazada(string $ruta): ?string
{
    try {
        RutaDeEvidencia::validar($ruta);

        return null;
    } catch (RutaDeEvidenciaInvalida $e) {
        return $e->motivo;
    }
}

function motivoAlResolverRuta(Filesystem $disco, string $ruta): ?string
{
    try {
        RutaDeEvidencia::resolverEn($disco, $ruta);

        return null;
    } catch (RutaDeEvidenciaInvalida $e) {
        return $e->motivo;
    }
}

it('rechaza cada vector con su motivo', function (string $ruta, string $motivo) {
    expect(motivoDeRutaRechazada($ruta))->toBe($motivo);
})->with([
    'vacía' => ['', RutaDeEvidenciaInvalida::VACIA],
    'solo espacios' => ['   ', RutaDeEvidenciaInvalida::VACIA],
    'byte nulo' => ["consentimientos/a.pdf\0.txt", RutaDeEvidenciaInvalida::CARACTER_NO_PERMITIDO],
    'salto de línea' => ["consentimientos/a\n.pdf", RutaDeEvidenciaInvalida::CARACTER_NO_PERMITIDO],
    'override de dirección' => ["consentimientos/fdp.\u{202E}exe", RutaDeEvidenciaInvalida::CARACTER_NO_PERMITIDO],
    'UTF-8 inválido' => ["consentimientos/\xC3\x28.pdf", RutaDeEvidenciaInvalida::CARACTER_NO_PERMITIDO],
    'separador de Windows' => ['consentimientos\\a.pdf', RutaDeEvidenciaInvalida::SEPARADOR_WINDOWS],
    'subida con separador de Windows' => ['..\\..\\.env', RutaDeEvidenciaInvalida::SEPARADOR_WINDOWS],
    'absoluta' => ['/etc/passwd', RutaDeEvidenciaInvalida::ABSOLUTA],
    'unidad de Windows' => ['C:/Windows/win.ini', RutaDeEvidenciaInvalida::ABSOLUTA],
    'unidad sin barra' => ['C:secreto.txt', RutaDeEvidenciaInvalida::ABSOLUTA],
    'esquema file' => ['file:///etc/passwd', RutaDeEvidenciaInvalida::ABSOLUTA],
    'esquema s3' => ['s3://otro-bucket/a.pdf', RutaDeEvidenciaInvalida::ABSOLUTA],
    'doble barra' => ['consentimientos//a.pdf', RutaDeEvidenciaInvalida::SEGMENTO_VACIO],
    'barra final' => ['consentimientos/', RutaDeEvidenciaInvalida::SEGMENTO_VACIO],
    'punto' => ['./consentimientos/a.pdf', RutaDeEvidenciaInvalida::SEGMENTO_RELATIVO],
    'sube sobre la raíz' => ['../../.env', RutaDeEvidenciaInvalida::SEGMENTO_RELATIVO],
    'sube dentro del disco' => ['consentimientos/../otro-sistema/a.pdf', RutaDeEvidenciaInvalida::SEGMENTO_RELATIVO],
    'termina en ..' => ['consentimientos/..', RutaDeEvidenciaInvalida::SEGMENTO_RELATIVO],
]);

it('acepta una ruta relativa limpia y la devuelve tal cual', function () {
    expect(RutaDeEvidencia::validar('consentimientos/2026/11111111-1 firma.pdf'))
        ->toBe('consentimientos/2026/11111111-1 firma.pdf')
        ->and(RutaDeEvidencia::validar('a.pdf'))->toBe('a.pdf')
        // Dos puntos DENTRO de un nombre no son un segmento `..`.
        ->and(RutaDeEvidencia::validar('carpeta/archivo..pdf'))->toBe('carpeta/archivo..pdf');
});

it('con prefijo declarado, acepta lo de adentro y rechaza lo de afuera', function () {
    config(['privacidad.prefijo_evidencia' => 'privacidad/']);

    expect(RutaDeEvidencia::validar('privacidad/consentimientos/a.pdf'))->toBe('privacidad/consentimientos/a.pdf')
        ->and(motivoDeRutaRechazada('otro-sistema/a.pdf'))->toBe(RutaDeEvidenciaInvalida::FUERA_DEL_PREFIJO)
        // El prefijo es un directorio, no un prefijo de texto.
        ->and(motivoDeRutaRechazada('privacidad-ajena/a.pdf'))->toBe(RutaDeEvidenciaInvalida::FUERA_DEL_PREFIJO)
        ->and(motivoDeRutaRechazada('privacidad'))->toBe(RutaDeEvidenciaInvalida::FUERA_DEL_PREFIJO);
});

it('un prefijo en blanco equivale a no tener prefijo', function () {
    config(['privacidad.prefijo_evidencia' => '  ']);

    expect(RutaDeEvidencia::validar('consentimientos/a.pdf'))->toBe('consentimientos/a.pdf');
});

it('un prefijo mal configurado rechaza todo en vez de ignorarse', function () {
    config(['privacidad.prefijo_evidencia' => '../']);

    expect(motivoDeRutaRechazada('consentimientos/a.pdf'))->toBe(RutaDeEvidenciaInvalida::PREFIJO_INVALIDO);

    config(['privacidad.prefijo_evidencia' => ['privacidad']]);

    expect(motivoDeRutaRechazada('privacidad/a.pdf'))->toBe(RutaDeEvidenciaInvalida::PREFIJO_INVALIDO);
});

it('la excepción es un ArchivoNoSuprimido y su mensaje no repite la ruta, que suele llevar el RUT', function () {
    $capturada = null;

    try {
        RutaDeEvidencia::validar('../11111111-1/cedula.pdf');
    } catch (RutaDeEvidenciaInvalida $e) {
        $capturada = $e;
    }

    expect($capturada)->toBeInstanceOf(ArchivoNoSuprimido::class)
        ->and($capturada->getMessage())->not->toContain('11111111')
        ->and($capturada->getMessage())->not->toContain('cedula');
});

it('opcional() deja pasar null y blanco como null, y valida el resto', function () {
    expect(RutaDeEvidencia::opcional(null))->toBeNull()
        ->and(RutaDeEvidencia::opcional('   '))->toBeNull()
        ->and(RutaDeEvidencia::opcional('consentimientos/a.pdf'))->toBe('consentimientos/a.pdf');

    expect(fn () => RutaDeEvidencia::opcional('/etc/passwd'))->toThrow(RutaDeEvidenciaInvalida::class);
});

it('en disco local, rechaza lo que sale de la raíz por un enlace simbólico y deja pasar lo legítimo', function () {
    if (! function_exists('symlink')) {
        $this->markTestSkipped('symlink() no está disponible en esta plataforma.');
    }

    $base = sys_get_temp_dir().'/ruta-evidencia-'.Str::random(8);
    mkdir($base.'/raiz/consentimientos', 0755, true);
    mkdir($base.'/fuera', 0755, true);
    file_put_contents($base.'/fuera/centinela.txt', 'no tocar');

    try {
        symlink($base.'/fuera', $base.'/raiz/enlace');
        symlink($base.'/fuera/centinela.txt', $base.'/raiz/consentimientos/firma.pdf');
        symlink($base.'/no-existe', $base.'/raiz/colgante');

        config(['filesystems.disks.evidencia_enlace' => ['driver' => 'local', 'root' => $base.'/raiz', 'throw' => false]]);
        $disco = Storage::disk('evidencia_enlace');

        expect(motivoAlResolverRuta($disco, 'enlace/centinela.txt'))->toBe(RutaDeEvidenciaInvalida::FUERA_DE_LA_RAIZ)
            // Un archivo que no existe bajo el enlace tampoco: su directorio ya está afuera.
            ->and(motivoAlResolverRuta($disco, 'enlace/no-existe.pdf'))->toBe(RutaDeEvidenciaInvalida::FUERA_DE_LA_RAIZ)
            // El último segmento puede ser el enlace.
            ->and(motivoAlResolverRuta($disco, 'consentimientos/firma.pdf'))->toBe(RutaDeEvidenciaInvalida::FUERA_DE_LA_RAIZ)
            // Un enlace colgante no se puede comprobar: se rechaza.
            ->and(motivoAlResolverRuta($disco, 'colgante/a.pdf'))->toBe(RutaDeEvidenciaInvalida::FUERA_DE_LA_RAIZ)
            // Lo legítimo pasa, exista o no el archivo.
            ->and(RutaDeEvidencia::resolverEn($disco, 'consentimientos/a.pdf'))->toBe('consentimientos/a.pdf')
            ->and(RutaDeEvidencia::resolverEn($disco, 'carpeta-nueva/a.pdf'))->toBe('carpeta-nueva/a.pdf')
            // Y la forma se sigue exigiendo en disco local.
            ->and(motivoAlResolverRuta($disco, '../fuera/centinela.txt'))->toBe(RutaDeEvidenciaInvalida::SEGMENTO_RELATIVO)
            ->and(file_exists($base.'/fuera/centinela.txt'))->toBeTrue();
    } finally {
        File::deleteDirectory($base);
    }
});

it('un disco scoped sobre uno local sigue siendo local: el enlace simbólico no pasa', function () {
    // B1 de la crítica: `scoped` envuelve el adaptador local en PathPrefixedAdapter,
    // y mirar solo el adaptador apagaba la comprobación de enlaces en la forma
    // idiomática de confinar la evidencia a una carpeta.
    if (! function_exists('symlink')) {
        $this->markTestSkipped('symlink() no está disponible en esta plataforma.');
    }

    $base = sys_get_temp_dir().'/ruta-evidencia-scoped-'.Str::random(8);
    mkdir($base.'/raiz/privacidad/consentimientos', 0755, true);
    mkdir($base.'/fuera', 0755, true);
    file_put_contents($base.'/fuera/centinela.txt', 'no tocar');

    try {
        symlink($base.'/fuera', $base.'/raiz/privacidad/enlace');

        config([
            'filesystems.disks.evidencia_padre' => ['driver' => 'local', 'root' => $base.'/raiz', 'throw' => false],
            'filesystems.disks.evidencia_scoped' => ['driver' => 'scoped', 'disk' => 'evidencia_padre', 'prefix' => 'privacidad'],
        ]);
        $disco = Storage::disk('evidencia_scoped');

        expect(motivoAlResolverRuta($disco, 'enlace/centinela.txt'))->toBe(RutaDeEvidenciaInvalida::FUERA_DE_LA_RAIZ)
            ->and(RutaDeEvidencia::resolverEn($disco, 'consentimientos/a.pdf'))->toBe('consentimientos/a.pdf')
            ->and(file_exists($base.'/fuera/centinela.txt'))->toBeTrue();
    } finally {
        File::deleteDirectory($base);
    }
});

it('en un disco S3/R2 valida forma y prefijo sin tocar el disco', function () {
    $disco = Mockery::mock(FilesystemAdapter::class);
    $disco->shouldReceive('getConfig')->andReturn(['driver' => 's3', 'bucket' => 'evidencia']);
    $disco->shouldReceive('getAdapter')->andReturn(Mockery::mock(AdaptadorFlysystem::class));
    $disco->shouldNotReceive('exists', 'delete', 'path', 'get');

    config(['privacidad.prefijo_evidencia' => 'privacidad']);

    expect(RutaDeEvidencia::resolverEn($disco, 'privacidad/consentimientos/a.pdf'))->toBe('privacidad/consentimientos/a.pdf')
        ->and(motivoAlResolverRuta($disco, 'privacidad/../a.pdf'))->toBe(RutaDeEvidenciaInvalida::SEGMENTO_RELATIVO)
        ->and(motivoAlResolverRuta($disco, 'otro-sistema/a.pdf'))->toBe(RutaDeEvidenciaInvalida::FUERA_DEL_PREFIJO);
});

it('un disco que no sabe clasificar se rechaza en vez de borrar a ciegas', function () {
    $sftp = Mockery::mock(FilesystemAdapter::class);
    $sftp->shouldReceive('getConfig')->andReturn(['driver' => 'sftp']);
    $sftp->shouldReceive('getAdapter')->andReturn(Mockery::mock(AdaptadorFlysystem::class));
    $sftp->shouldNotReceive('exists', 'delete');

    $propio = Mockery::mock(Filesystem::class);
    $propio->shouldNotReceive('exists', 'delete');

    expect(motivoAlResolverRuta($sftp, 'consentimientos/a.pdf'))->toBe(RutaDeEvidenciaInvalida::DISCO_NO_SOPORTADO)
        ->and(motivoAlResolverRuta($propio, 'consentimientos/a.pdf'))->toBe(RutaDeEvidenciaInvalida::DISCO_NO_SOPORTADO);
});
```

Verificación:

```
bash $S/verificar.sh auditoria-borrado-rutas-r3 1 --rojo './vendor/bin/pest tests/Privacidad/RutaDeEvidenciaTest.php'
bash $S/verificar.sh auditoria-borrado-rutas-r3 1 './vendor/bin/pest tests/Privacidad/RutaDeEvidenciaTest.php'
```

Rojo esperado: clase `RutaDeEvidencia` inexistente. Verde: todos pasan.

Commit:
`git commit --only -- composer.json src/Privacidad/RutaDeEvidencia.php src/Privacidad/RutaDeEvidenciaInvalida.php config/privacidad.php tests/Privacidad/RutaDeEvidenciaTest.php -m "security(privacidad): una sola puerta para validar rutas de documentos (forma, prefijo y raíz del disco)"`

## Tarea 2: `Bitacora::desvincular()` valida todo antes de borrar y nunca sale del disco

Archivo: `src/Privacidad/Bitacora.php` (el carril hermano solo lo **lee**; no tocar `TABLAS`, `MODELOS`, ni la lógica
de ventana/ref).

1. Nuevo método público, documentado:

```php
/**
 * Comprueba TODAS las rutas de documentos del titular antes de borrar la primera.
 *
 * Las de `$adicionales` son rutas que todavía no están en la base y se van a
 * escribir y borrar en la misma operación: la respuesta de una supresión ARCOP.
 * Se resuelven contra el disco igual que las guardadas, antes de propagar al
 * maestro (B2 de la crítica).
 *
 * Ventana conocida (TOCTOU): entre esta comprobación y el borrado pueden pasar
 * cosas. En AplicarRetencion y Supresiones esa ventana incluye la llamada HTTP al
 * maestro de personas. Si una fila cambia en esa ventana, la segunda comprobación
 * de suprimirArchivos() falla cerrado: aborta la transacción local después de haber
 * propagado, igual que hoy, sin borrar nada fuera del disco.
 *
 * @param  array<string, string>  $adicionales  «tabla.columna» => ruta aún no guardada
 *
 * @throws RutaDeEvidenciaInvalida con `donde` = «tabla.columna»; antes deja un aviso en el log sin la ruta
 * @throws DiscoEvidenciaNoConfigurado si hay alguna ruta y el disco no está configurado
 */
public function exigirRutasValidas(Model $titular, array $adicionales = []): void
```

   Las de `$adicionales` se comprueban igual que las guardadas (mismo salto de las en blanco, mismo disco perezoso,
   mismo `validarRuta()` con su clave como `donde`). Recorre `self::ARCHIVOS`; por cada `tabla`/`columna` trae con `DB::table($tabla)->where('titular_type',
   $titular->getMorphClass())->where('titular_id', $titular->getKey())->whereNotNull($columna)->pluck($columna)`;
   salta las rutas con `trim((string) $ruta) === ''`; resuelve el disco perezosamente con `resolverDisco()` (igual que
   hoy: sin rutas no se exige el disco) y llama a un privado `validarRuta(Filesystem $disco, string $ruta, string
   $donde): string`:

```php
private function validarRuta(Filesystem $disco, string $ruta, string $donde): string
{
    try {
        return RutaDeEvidencia::resolverEn($disco, $ruta);
    } catch (RutaDeEvidenciaInvalida $e) {
        // Dónde y por qué, nunca la ruta: suele llevar el RUT en el nombre.
        Log::warning('privacidad.ruta_de_evidencia_invalida', ['donde' => $donde, 'motivo' => $e->motivo]);

        throw new RutaDeEvidenciaInvalida($e->motivo, $donde, $e);
    }
}
```

2. En `desvincular()`, **primera línea dentro del closure de `DB::transaction`** (antes de `$ref = Str::random(32);`):
   `$this->exigirRutasValidas($titular);` con un comentario de por qué va antes del bucle (`TABLAS` borra tabla por
   tabla: validar dentro del bucle deja borrados los documentos de las tablas anteriores).
3. En `suprimirArchivos()`: saltar `trim((string) $ruta) === ''` (no es un documento: no cuenta como no encontrado) y
   usar `$ruta = $this->validarRuta($disco, (string) $ruta, "{$tabla}.{$columna}");` antes de `exists()`/`delete()`.
   Es redundante con el paso 2 a propósito: es la única línea que borra, y no depende de que alguien recuerde llamar
   primero a `exigirRutasValidas()`.
4. Agregar `@throws RutaDeEvidenciaInvalida` al docblock de `desvincular()` y `use Illuminate\Support\Facades\Log;`.
5. Corregir el párrafo de `ARCHIVOS` (`:179-190`) que dice «la única llamada a `Storage` en todo `src/` es este
   borrado»: agregar que toda ruta pasa por `RutaDeEvidencia::resolverEn()` antes de `exists()`/`delete()`.

Test de aceptación nuevo, **copiar tal cual**: `tests/Privacidad/BitacoraRutasDeEvidenciaTest.php` (modelo:
`tests/Privacidad/BitacoraDesvincularTest.php:177-236`, disco local real en un temporal).

```php
<?php

use Hefesto\Shared\Privacidad\ArchivoNoSuprimido;
use Hefesto\Shared\Privacidad\BaseLicitud;
use Hefesto\Shared\Privacidad\Bitacora;
use Hefesto\Shared\Privacidad\Consentimientos;
use Hefesto\Shared\Privacidad\MedioDeConsentimiento;
use Hefesto\Shared\Privacidad\Modelos\Consentimiento;
use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;
use Hefesto\Shared\Privacidad\Modelos\Finalidad;
use Hefesto\Shared\Privacidad\ResultadoVerificacion;
use Hefesto\Shared\Privacidad\RutaDeEvidenciaInvalida;
use Hefesto\Shared\Privacidad\Solicitudes;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Hefesto\Shared\Tests\Privacidad\Fixtures\PersonaDePrueba;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Str;

/**
 * El escenario del hallazgo: una ruta maliciosa YA GUARDADA en la base (fila
 * manipulada, o heredada de antes de validar al escribir) llega al borrado.
 * Disco local real, no Storage::fake: los `..` y los enlaces simbólicos tienen
 * que resolverse contra un directorio de verdad.
 */
beforeEach(function () {
    $this->base = sys_get_temp_dir().'/privacidad-rutas-'.Str::random(8);
    $this->raiz = $this->base.'/raiz';
    mkdir($this->raiz.'/consentimientos', 0755, true);
    mkdir($this->raiz.'/otro-sistema', 0755, true);
    mkdir($this->base.'/fuera', 0755, true);

    file_put_contents($this->raiz.'/consentimientos/11111111-1.pdf', 'firma escaneada');
    // Centinelas: ninguno puede desaparecer, pase lo que pase.
    file_put_contents($this->base.'/centinela.txt', 'fuera del disco');
    file_put_contents($this->base.'/fuera/centinela.txt', 'detrás de un enlace');
    file_put_contents($this->raiz.'/otro-sistema/centinela.pdf', 'de otro sistema, mismo disco');

    config([
        'privacidad.sistema' => 'clientes',
        'filesystems.disks.evidencia_de_prueba' => ['driver' => 'local', 'root' => $this->raiz, 'throw' => false],
        'privacidad.disco_evidencia' => 'evidencia_de_prueba',
        'privacidad.prefijo_evidencia' => null,
    ]);

    $this->titular = PersonaDePrueba::create([
        'nombre' => 'Rocío Paredes',
        'documento' => '11.111.111-1',
        'fecha_nacimiento' => now()->subYears(40)->toDateString(),
    ]);

    $finalidad = Finalidad::create([
        'sistema' => 'clientes', 'codigo' => 'difusion', 'nombre' => 'Difusión',
        'base_licitud' => BaseLicitud::Consentimiento, 'es_accesoria' => true,
    ]);

    app(Consentimientos::class)->otorgar(
        $this->titular, $finalidad, MedioDeConsentimiento::FirmaPapel,
        ['evidencia_path' => 'consentimientos/11111111-1.pdf'],
    );

    $this->guardarRuta = fn (string $ruta) => DB::table('privacidad_consentimientos')
        ->where('titular_id', $this->titular->getKey())
        ->update(['evidencia_path' => $ruta]);
});

afterEach(function () {
    File::deleteDirectory($this->base);
});

it('una ruta con .. que sale del disco no borra el centinela y la anonimización no se da por hecha', function () {
    ($this->guardarRuta)('../centinela.txt');

    expect(fn () => app(Bitacora::class)->desvincular($this->titular))
        ->toThrow(RutaDeEvidenciaInvalida::class);

    $consentimiento = Consentimiento::sole();

    expect(file_exists($this->base.'/centinela.txt'))->toBeTrue()
        ->and($consentimiento->titular_id)->toEqual($this->titular->getKey())
        ->and($consentimiento->evidencia_path)->toBe('../centinela.txt')
        ->and(EntradaBitacora::where('evento', 'bitacora.desvinculada')->count())->toBe(0)
        ->and(EntradaBitacora::whereNotNull('titular_ref')->count())->toBe(0);
});

it('una ruta con .. que se queda dentro del disco no borra el documento de otro sistema', function () {
    ($this->guardarRuta)('consentimientos/../otro-sistema/centinela.pdf');

    expect(fn () => app(Bitacora::class)->desvincular($this->titular))
        ->toThrow(RutaDeEvidenciaInvalida::class);

    expect(file_exists($this->raiz.'/otro-sistema/centinela.pdf'))->toBeTrue();
});

it('una ruta que sale de la raíz por un enlace simbólico no borra el archivo de afuera', function () {
    if (! function_exists('symlink')) {
        $this->markTestSkipped('symlink() no está disponible en esta plataforma.');
    }

    symlink($this->base.'/fuera', $this->raiz.'/enlace');
    ($this->guardarRuta)('enlace/centinela.txt');

    expect(fn () => app(Bitacora::class)->desvincular($this->titular))
        ->toThrow(RutaDeEvidenciaInvalida::class);

    expect(file_exists($this->base.'/fuera/centinela.txt'))->toBeTrue()
        ->and(Consentimiento::sole()->evidencia_path)->toBe('enlace/centinela.txt');
});

it('rechaza antes de borrar nada: el documento legítimo de la misma persona sigue en disco', function () {
    // privacidad_solicitudes se barre ANTES que privacidad_consentimientos: si
    // la validación fuera tabla por tabla, este documento ya estaría borrado
    // cuando apareciera la ruta mala, y el rollback no lo devuelve.
    file_put_contents($this->raiz.'/consentimientos/respuesta-valida.pdf', 'respuesta al titular');
    app(Solicitudes::class)->registrar(
        $this->titular,
        TipoDeSolicitud::Acceso,
        'Quiero una copia de mis datos.',
        new ResultadoVerificacion(true, 'cedula_presencial'),
    );
    DB::table('privacidad_solicitudes')->update(['respuesta_path' => 'consentimientos/respuesta-valida.pdf']);
    ($this->guardarRuta)('../centinela.txt');

    expect(fn () => app(Bitacora::class)->desvincular($this->titular))
        ->toThrow(RutaDeEvidenciaInvalida::class);

    expect(file_exists($this->raiz.'/consentimientos/respuesta-valida.pdf'))->toBeTrue()
        ->and(file_exists($this->raiz.'/consentimientos/11111111-1.pdf'))->toBeTrue()
        ->and(file_exists($this->base.'/centinela.txt'))->toBeTrue();
});

it('deja un aviso en el log con dónde y por qué, sin la ruta ni el RUT', function () {
    Log::spy();
    ($this->guardarRuta)('../11111111-1/cedula.pdf');

    $capturada = null;

    try {
        app(Bitacora::class)->desvincular($this->titular);
    } catch (RutaDeEvidenciaInvalida $e) {
        $capturada = $e;
    }

    expect($capturada)->toBeInstanceOf(ArchivoNoSuprimido::class)
        ->and($capturada->motivo)->toBe(RutaDeEvidenciaInvalida::SEGMENTO_RELATIVO)
        ->and($capturada->donde)->toBe('privacidad_consentimientos.evidencia_path')
        ->and($capturada->getMessage())->not->toContain('11111111');

    Log::shouldHaveReceived('warning')->once()->with('privacidad.ruta_de_evidencia_invalida', [
        'donde' => 'privacidad_consentimientos.evidencia_path',
        'motivo' => RutaDeEvidenciaInvalida::SEGMENTO_RELATIVO,
    ]);
});

it('con prefijo declarado, una ruta limpia fuera de él no se borra', function () {
    config(['privacidad.prefijo_evidencia' => 'consentimientos']);
    ($this->guardarRuta)('otro-sistema/centinela.pdf');

    expect(fn () => app(Bitacora::class)->desvincular($this->titular))
        ->toThrow(RutaDeEvidenciaInvalida::class);

    expect(file_exists($this->raiz.'/otro-sistema/centinela.pdf'))->toBeTrue();
});

it('una ruta legítima dentro del prefijo se borra y la anonimización sigue (positivo)', function () {
    config(['privacidad.prefijo_evidencia' => 'consentimientos']);

    $barrido = app(Bitacora::class)->desvincular($this->titular);

    expect(file_exists($this->raiz.'/consentimientos/11111111-1.pdf'))->toBeFalse()
        ->and($barrido->archivosSuprimidos)->toBe(1)
        ->and($barrido->archivosNoEncontrados)->toBe(0)
        ->and(Consentimiento::sole()->evidencia_path)->toBeNull()
        ->and(file_exists($this->base.'/centinela.txt'))->toBeTrue()
        ->and(file_exists($this->raiz.'/otro-sistema/centinela.pdf'))->toBeTrue();
});

it('una ruta en blanco guardada no es un documento: no bloquea ni se cuenta', function () {
    ($this->guardarRuta)('');

    $barrido = app(Bitacora::class)->desvincular($this->titular);

    expect($barrido->archivosSuprimidos)->toBe(0)
        ->and($barrido->archivosNoEncontrados)->toBe(0)
        ->and(Consentimiento::sole()->titular_id)->toBeNull();
});
```

Verificación:

```
bash $S/verificar.sh auditoria-borrado-rutas-r3 2 --rojo './vendor/bin/pest tests/Privacidad/BitacoraRutasDeEvidenciaTest.php'
bash $S/verificar.sh auditoria-borrado-rutas-r3 2 './vendor/bin/pest tests/Privacidad/BitacoraRutasDeEvidenciaTest.php tests/Privacidad/BitacoraDesvincularTest.php tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/RutaDeEvidenciaTest.php'
```

Rojo esperado (antes del cambio en `Bitacora`): los tests de `..` fuera del disco y de «antes de borrar nada» fallan
con `League\Flysystem\PathTraversalDetected` en vez de `RutaDeEvidenciaInvalida`. Los de `..` dentro del disco y del
enlace simbólico fallan porque `desvincular()` no lanza nada **y borra el centinela**. El de la ruta en blanco falla con
`ArchivoNoSuprimido`: en disco local `exists('')` da `true` porque `''` es la raíz y `has()` cubre directorios, y después
`delete('')` no puede borrar un directorio y devuelve `false` (crítica M1). El arreglo correcto es saltar la ruta en
blanco en `exigirRutasValidas()` y `suprimirArchivos()`, **no** tocar el conteo ni el manejo de `ArchivoNoSuprimido`.
Corolario que queda como está: una ruta válida que apunta a un directorio sigue terminando en `ArchivoNoSuprimido`, que
es fallo cerrado. Agregarlo como comentario en `suprimirArchivos()`.

Commit:
`git commit --only -- src/Privacidad/Bitacora.php tests/Privacidad/BitacoraRutasDeEvidenciaTest.php -m "security(privacidad): desvincular valida todas las rutas del titular antes de borrar y no sale del disco"`

## Tarea 3: `AplicarRetencion` salta al titular con ruta inválida y lo informa

Archivos: `src/Privacidad/AplicarRetencion.php`, `src/Privacidad/ResumenDeRetencion.php`,
`src/Privacidad/Console/AplicarRetencionCommand.php`.

1. `ResumenDeRetencion`: nuevo parámetro **al final** del constructor, con default (no rompe a quien lo construya):
   `public int $rutasInvalidas = 0,` y su línea de `@param` («personas vencidas que NO se suprimieron porque algún
   documento suyo tiene una ruta inválida; siguen completas y vinculadas»).
2. `AplicarRetencion::suprimir()`:
   - `$totales` suma la clave `'rutas_invalidas' => 0` (actualizar el shape del `@param` de `publicarConstancia`).
   - Dentro del `foreach`, **después** del `isset($suprimibles[...])` y **antes** de `$documento = ...` y de
     `propagar()`:

```php
// Antes de hablar con el maestro y antes de purgar: una ruta inválida
// significa que este titular no se puede suprimir completo, y suprimirlo a
// medias (maestro sí, documentos no) es justo el estado que no puede quedar.
// Se salta, se cuenta y la corrida sigue: una fila mala no puede frenar la
// retención de todo el sistema.
if ($titular instanceof Model) {
    try {
        $this->bitacora->exigirRutasValidas($titular);
    } catch (RutaDeEvidenciaInvalida) {
        $totales['rutas_invalidas']++;

        continue;
    }
}
```

   - La condición del `finally` pasa a publicar también cuando solo hubo saltados:
     `if (($totales['titulares'] > 0 || $totales['rutas_invalidas'] > 0) && ($totales['titulares'] > $publicado || $termino))`.
   - Devuelve `[$totales['titulares'], $totales['sin_propagar_al_maestro'], $totales['rutas_invalidas']]`
     (`@return array{0: int, 1: int, 2: int}`), y `ejecutar()` pasa el tercero como `rutasInvalidas:` al resumen.
3. `AplicarRetencionCommand::correr()`: después de `$this->avisarSiNoSePropagaAlMaestro();` y antes del
   `return self::SUCCESS;` final:

```php
if ($resumen->rutasInvalidas > 0) {
    $this->error(
        "No se suprimieron {$resumen->rutasInvalidas} titular(es) con una ruta de documento inválida: siguen con sus "
        .'datos y su documento. El log trae dónde (tabla.columna) y el motivo; corregir la ruta y volver a correr.',
    );

    return self::FAILURE;
}
```

Test de aceptación nuevo, **copiar tal cual**: `tests/Privacidad/RetencionRutasDeEvidenciaTest.php` (modelo:
`tests/Privacidad/RetencionConstanciaTest.php`).

```php
<?php

use Hefesto\Shared\Privacidad\AplicarRetencion;
use Hefesto\Shared\Privacidad\BaseLicitud;
use Hefesto\Shared\Privacidad\Consentimientos;
use Hefesto\Shared\Privacidad\Contratos\PropagaSupresion;
use Hefesto\Shared\Privacidad\Contratos\ResuelveTitularesVencidos;
use Hefesto\Shared\Privacidad\Contratos\TitularDeDatos;
use Hefesto\Shared\Privacidad\MedioDeConsentimiento;
use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;
use Hefesto\Shared\Privacidad\Modelos\Finalidad;
use Hefesto\Shared\Privacidad\ResultadoDePropagacion;
use Hefesto\Shared\Tests\Privacidad\Fixtures\PersonaDePrueba;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Str;

/**
 * Una ruta mala abortaba la corrida entera DESPUÉS de propagar al maestro, y la
 * siguiente corrida volvía a abortar en el mismo titular: la retención de todo
 * el sistema quedaba frenada por una fila. Ahora ese titular se salta antes de
 * tocar nada, se cuenta y la corrida sigue.
 */
beforeEach(function () {
    $this->base = sys_get_temp_dir().'/privacidad-retencion-rutas-'.Str::random(8);
    $this->raiz = $this->base.'/raiz';
    mkdir($this->raiz.'/consentimientos', 0755, true);
    file_put_contents($this->base.'/centinela.txt', 'fuera del disco');

    config([
        'privacidad.sistema' => 'clientes',
        'filesystems.disks.evidencia_de_prueba' => ['driver' => 'local', 'root' => $this->raiz, 'throw' => false],
        'privacidad.disco_evidencia' => 'evidencia_de_prueba',
        'privacidad.prefijo_evidencia' => null,
    ]);

    // Anota a quién se le habló al maestro.
    $this->maestro = new class implements PropagaSupresion
    {
        /** @var list<string> */
        public array $documentos = [];

        public function propagar(TitularDeDatos $titular, string $documento): ResultadoDePropagacion
        {
            $this->documentos[] = $documento;

            return ResultadoDePropagacion::aceptada();
        }
    };
    app()->instance(PropagaSupresion::class, $this->maestro);

    Finalidad::create([
        'sistema' => 'clientes',
        'codigo' => 'atencion',
        'nombre' => 'Atención de casos',
        'base_licitud' => BaseLicitud::FuncionLegal,
        'norma_habilitante' => 'Ley 19.628',
        'plazo_retencion_meses' => 60,
    ]);

    // Sin plazo: no entra en la retención, solo sirve para que cada persona
    // tenga un documento en disco.
    $difusion = Finalidad::create([
        'sistema' => 'clientes', 'codigo' => 'difusion', 'nombre' => 'Difusión',
        'base_licitud' => BaseLicitud::Consentimiento, 'es_accesoria' => true,
    ]);

    foreach (['11.111.111-1', '22.222.222-2'] as $i => $documento) {
        $persona = PersonaDePrueba::create([
            'nombre' => 'Titular '.$i,
            'documento' => $documento,
            'diagnostico' => 'dato sensible de salud',
            'tratamiento_iniciado_en' => now()->subYears(6),
            'fecha_nacimiento' => now()->subYears(40)->toDateString(),
        ]);

        file_put_contents($this->raiz."/consentimientos/{$i}.pdf", 'firma');
        app(Consentimientos::class)->otorgar(
            $persona, $difusion, MedioDeConsentimiento::FirmaPapel,
            ['evidencia_path' => "consentimientos/{$i}.pdf"],
        );
    }

    $this->primera = PersonaDePrueba::where('documento', '11.111.111-1')->sole();
    DB::table('privacidad_consentimientos')
        ->where('titular_id', $this->primera->getKey())
        ->update(['evidencia_path' => '../centinela.txt']);

    app()->bind(ResuelveTitularesVencidos::class, fn () => new class implements ResuelveTitularesVencidos
    {
        public function vencidos(Finalidad $finalidad): iterable
        {
            return PersonaDePrueba::query()
                ->whereNotNull('documento')
                ->where('tratamiento_iniciado_en', '<', now()->subMonths((int) $finalidad->plazo_retencion_meses))
                ->orderBy('id')
                ->get();
        }
    });
});

afterEach(function () {
    File::deleteDirectory($this->base);
});

it('salta al titular con una ruta inválida, suprime a los demás y lo informa', function () {
    $resumen = app(AplicarRetencion::class)->ejecutar(simulacion: false);

    $primera = DB::table('personas_de_prueba')->where('id', $this->primera->getKey())->first();
    $constancia = EntradaBitacora::where('evento', 'retencion.constancia')->orderByDesc('id')->first();

    expect($resumen->suprimidos)->toBe(1)
        ->and($resumen->rutasInvalidas)->toBe(1)
        // El saltado sigue completo: ni purga, ni anonimización.
        ->and($primera->documento)->toBe('11.111.111-1')
        ->and($primera->diagnostico)->toBe('dato sensible de salud')
        // Y nadie le habló al maestro de él.
        ->and($this->maestro->documentos)->toBe(['22.222.222-2'])
        ->and(file_exists($this->base.'/centinela.txt'))->toBeTrue()
        // El otro sí se suprimió de verdad, documento incluido.
        ->and(file_exists($this->raiz.'/consentimientos/1.pdf'))->toBeFalse()
        ->and($constancia->datos['rutas_invalidas'])->toBe(1)
        ->and($constancia->datos['titulares'])->toBe(1)
        ->and($constancia->datos['completa'])->toBeTrue();
});

it('si todos los vencidos tienen rutas inválidas, igual queda constancia de la corrida', function () {
    DB::table('privacidad_consentimientos')->update(['evidencia_path' => '../centinela.txt']);

    $resumen = app(AplicarRetencion::class)->ejecutar(simulacion: false);

    $constancias = EntradaBitacora::where('evento', 'retencion.constancia')->get();

    expect($resumen->suprimidos)->toBe(0)
        ->and($resumen->rutasInvalidas)->toBe(2)
        ->and($this->maestro->documentos)->toBe([])
        ->and($constancias)->toHaveCount(1)
        ->and($constancias[0]->datos['titulares'])->toBe(0)
        ->and($constancias[0]->datos['rutas_invalidas'])->toBe(2);
});

it('el comando termina con error cuando quedaron titulares sin suprimir por su ruta', function () {
    $this->artisan('privacidad:aplicar-retencion', ['--ejecutar' => true])
        ->expectsOutputToContain('ruta de documento inválida')
        ->assertExitCode(1);
});
```

Verificación:

```
bash $S/verificar.sh auditoria-borrado-rutas-r3 3 --rojo './vendor/bin/pest tests/Privacidad/RetencionRutasDeEvidenciaTest.php'
bash $S/verificar.sh auditoria-borrado-rutas-r3 3 './vendor/bin/pest tests/Privacidad/RetencionRutasDeEvidenciaTest.php tests/Privacidad/RetencionConstanciaTest.php tests/Privacidad/RetencionTest.php tests/Privacidad/RetencionPorFinalidadTest.php tests/Privacidad/RetencionProgramadaTest.php tests/Privacidad/PropagacionDeSupresionTest.php'
```

Rojo esperado: la corrida aborta con `RutaDeEvidenciaInvalida` (la Tarea 2 ya la lanza) y la propiedad
`rutasInvalidas` no existe.

Commit:
`git commit --only -- src/Privacidad/AplicarRetencion.php src/Privacidad/ResumenDeRetencion.php src/Privacidad/Console/AplicarRetencionCommand.php tests/Privacidad/RetencionRutasDeEvidenciaTest.php -m "fix(privacidad): la retención salta y reporta al titular con una ruta inválida en vez de abortar tras propagar"`

## Tarea 4: `Supresiones::aplicar()` rechaza antes de tocar el maestro

Archivo: `src/Privacidad/Supresiones.php`.

1. En `aplicar()`, inmediatamente después de la comprobación de `trim($fundamento) === ''` (`:210-212`) y antes de
   buscar el titular: `$respuestaPath = RutaDeEvidencia::opcional($respuestaPath);` con un comentario (el documento de
   respuesta se escribe y se borra en esta misma operación: una ruta mala es entrada del funcionario que llega directo
   a un `delete()`; se rechaza antes de `tomar()`, como el fundamento vacío).
2. En `suprimirTodo()`, **primera instrucción dentro del `try`** (antes de `$this->maestro->propagar(...)`):

```php
$this->bitacora->exigirRutasValidas(
    $titular,
    $respuestaPath === null ? [] : ['privacidad_solicitudes.respuesta_path' => $respuestaPath],
);
```

   con un comentario: dentro del `try` para que `rescatar()` deje `supresion.fallida` y la solicitud quede en trámite;
   antes de propagar y antes de la purga del adoptante para no suprimir en el maestro a quien no se puede suprimir acá.
   La ruta de respuesta va como adicional porque `acoger()` la escribe recién dentro de la transacción, y sin esto su
   enlace simbólico se descubría en `desvincular()`, después de propagar y purgar (B2 de la crítica).
   `cesarLoQueProcede()` (acogida parcial) no borra nada y no cambia.
3. Docblock de `aplicar()`: `@throws RutaDeEvidenciaInvalida` (subclase de `ArchivoNoSuprimido`) describiendo los dos
   estados. Ruta de respuesta con forma inválida → nada cambia. Ruta guardada inválida, o ruta de respuesta que resuelve
   fuera del disco → en trámite + `supresion.fallida`, nada destruido.

Test de aceptación nuevo, **copiar tal cual**: `tests/Privacidad/SupresionRutasDeEvidenciaTest.php` (modelo:
`tests/Privacidad/SupresionArcopTest.php:37-126`).

```php
<?php

use Hefesto\Shared\Privacidad\BaseLicitud;
use Hefesto\Shared\Privacidad\Consentimientos;
use Hefesto\Shared\Privacidad\Contratos\PropagaSupresion;
use Hefesto\Shared\Privacidad\Contratos\TitularDeDatos;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\MedioDeConsentimiento;
use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;
use Hefesto\Shared\Privacidad\Modelos\Finalidad;
use Hefesto\Shared\Privacidad\ResultadoDePropagacion;
use Hefesto\Shared\Privacidad\ResultadoVerificacion;
use Hefesto\Shared\Privacidad\RutaDeEvidenciaInvalida;
use Hefesto\Shared\Privacidad\Solicitudes;
use Hefesto\Shared\Privacidad\Supresiones;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Hefesto\Shared\Tests\Privacidad\Fixtures\PersonaDePrueba;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Str;

/**
 * Una supresión ARCOP que encuentra una ruta inválida no puede quedar «acogida»
 * sin haber borrado, ni suprimida en el maestro y viva acá.
 */
beforeEach(function () {
    $this->base = sys_get_temp_dir().'/privacidad-supresion-rutas-'.Str::random(8);
    $this->raiz = $this->base.'/raiz';
    mkdir($this->raiz.'/consentimientos', 0755, true);
    file_put_contents($this->raiz.'/consentimientos/11111111-1.pdf', 'firma escaneada');
    file_put_contents($this->base.'/centinela.txt', 'fuera del disco');

    config([
        'privacidad.sistema' => 'clientes',
        'filesystems.disks.evidencia_de_prueba' => ['driver' => 'local', 'root' => $this->raiz, 'throw' => false],
        'privacidad.disco_evidencia' => 'evidencia_de_prueba',
        'privacidad.prefijo_evidencia' => null,
    ]);

    $this->maestro = new class implements PropagaSupresion
    {
        /** @var list<string> */
        public array $documentos = [];

        public function propagar(TitularDeDatos $titular, string $documento): ResultadoDePropagacion
        {
            $this->documentos[] = $documento;

            return ResultadoDePropagacion::aceptada();
        }
    };
    app()->instance(PropagaSupresion::class, $this->maestro);

    $this->titular = PersonaDePrueba::create([
        'nombre' => 'Rocío Paredes',
        'documento' => '11.111.111-1',
        'diagnostico' => 'dato sensible de salud',
        'tratamiento_iniciado_en' => now()->subYears(6),
        'fecha_nacimiento' => now()->subYears(40)->toDateString(),
    ]);

    $difusion = Finalidad::create([
        'sistema' => 'clientes',
        'codigo' => 'difusion',
        'nombre' => 'Difusión de actividades',
        'base_licitud' => BaseLicitud::Consentimiento,
        'es_accesoria' => true,
        'plazo_retencion_meses' => 24,
    ]);

    app(Consentimientos::class)->otorgar(
        $this->titular, $difusion, MedioDeConsentimiento::FirmaPapel,
        ['evidencia_path' => 'consentimientos/11111111-1.pdf'],
    );

    $this->solicitud = app(Solicitudes::class)->registrar(
        $this->titular,
        TipoDeSolicitud::Supresion,
        'Quiero que borren mis datos del registro.',
        new ResultadoVerificacion(true, 'cedula_presencial'),
    );

    $this->persona = fn () => DB::table('personas_de_prueba')->where('id', $this->titular->getKey())->first();
    $this->filaSolicitud = fn () => DB::table('privacidad_solicitudes')->where('id', $this->solicitud->getKey())->first();
});

afterEach(function () {
    File::deleteDirectory($this->base);
});

it('con una ruta guardada inválida no destruye nada, no habla con el maestro y deja la solicitud en trámite', function () {
    DB::table('privacidad_consentimientos')->update(['evidencia_path' => '../centinela.txt']);

    expect(fn () => app(Supresiones::class)->aplicar($this->solicitud, 'Se acoge: nada obliga a conservar.'))
        ->toThrow(RutaDeEvidenciaInvalida::class);

    $persona = ($this->persona)();
    $solicitud = ($this->filaSolicitud)();
    $fallida = EntradaBitacora::where('evento', 'supresion.fallida')->sole();

    expect($persona->documento)->toBe('11.111.111-1')
        ->and($persona->diagnostico)->toBe('dato sensible de salud')
        ->and($solicitud->estado)->toBe(EstadoDeSolicitud::EnTramite->value)
        ->and($solicitud->titular_id)->toEqual($this->titular->getKey())
        ->and($this->maestro->documentos)->toBe([])
        ->and($fallida->datos['causa'])->toBe(RutaDeEvidenciaInvalida::class)
        ->and(file_exists($this->base.'/centinela.txt'))->toBeTrue()
        ->and(file_exists($this->raiz.'/consentimientos/11111111-1.pdf'))->toBeTrue();
});

it('un documento de respuesta con ruta inválida se rechaza antes de tomar la solicitud', function () {
    expect(fn () => app(Supresiones::class)->aplicar($this->solicitud, 'Se acoge.', '../../.env'))
        ->toThrow(RutaDeEvidenciaInvalida::class);

    expect(($this->filaSolicitud)()->estado)->toBe(EstadoDeSolicitud::Recibida->value)
        ->and($this->maestro->documentos)->toBe([])
        ->and(($this->persona)()->documento)->toBe('11.111.111-1');
});

it('una ruta de respuesta bajo un enlace simbólico se rechaza antes de propagar y de purgar', function () {
    // B2 de la crítica: la forma es válida, así que opcional() la deja pasar. Solo
    // resolverla contra el disco antes de propagar evita el estado «suprimido en
    // el maestro, purgado por el adoptante y vivo acá».
    if (! function_exists('symlink')) {
        $this->markTestSkipped('symlink() no está disponible en esta plataforma.');
    }

    mkdir($this->base.'/fuera', 0755, true);
    file_put_contents($this->base.'/fuera/x.pdf', 'archivo ajeno');
    symlink($this->base.'/fuera', $this->raiz.'/respuestas');

    expect(fn () => app(Supresiones::class)->aplicar($this->solicitud, 'Se acoge.', 'respuestas/x.pdf'))
        ->toThrow(RutaDeEvidenciaInvalida::class);

    $persona = ($this->persona)();
    $fallida = EntradaBitacora::where('evento', 'supresion.fallida')->sole();

    expect($this->maestro->documentos)->toBe([])
        ->and(($this->filaSolicitud)()->estado)->toBe(EstadoDeSolicitud::EnTramite->value)
        ->and($fallida->datos['causa'])->toBe(RutaDeEvidenciaInvalida::class)
        // La purga del adoptante no corrió: el dato sensible sigue ahí.
        ->and($persona->diagnostico)->toBe('dato sensible de salud')
        ->and($persona->documento)->toBe('11.111.111-1')
        ->and(file_exists($this->base.'/fuera/x.pdf'))->toBeTrue()
        ->and(file_exists($this->raiz.'/consentimientos/11111111-1.pdf'))->toBeTrue();
});

it('con rutas válidas la supresión sigue funcionando y borra el documento (positivo)', function () {
    file_put_contents($this->raiz.'/consentimientos/respuesta.pdf', 'respuesta al titular');

    $resultado = app(Supresiones::class)->aplicar($this->solicitud, 'Se acoge.', 'consentimientos/respuesta.pdf');

    expect($resultado->total)->toBeTrue()
        ->and(($this->persona)()->documento)->toBeNull()
        ->and(file_exists($this->raiz.'/consentimientos/respuesta.pdf'))->toBeFalse()
        ->and(file_exists($this->raiz.'/consentimientos/11111111-1.pdf'))->toBeFalse()
        ->and($this->maestro->documentos)->toBe(['11.111.111-1']);
});
```

Verificación:

```
bash $S/verificar.sh auditoria-borrado-rutas-r3 4 --rojo './vendor/bin/pest tests/Privacidad/SupresionRutasDeEvidenciaTest.php'
bash $S/verificar.sh auditoria-borrado-rutas-r3 4 './vendor/bin/pest tests/Privacidad/SupresionRutasDeEvidenciaTest.php tests/Privacidad/SupresionArcopTest.php tests/Privacidad/PropagacionDeSupresionTest.php'
```

Rojo esperado: el maestro ya recibió `11.111.111-1` y la solicitud no queda como espera el test. En el caso del enlace
simbólico, la Tarea 2 ya rechaza la ruta, pero recién en `desvincular()`, después de propagar: el test falla porque
`documentos` no está vacío.

Commit:
`git commit --only -- src/Privacidad/Supresiones.php tests/Privacidad/SupresionRutasDeEvidenciaTest.php -m "fix(privacidad): la supresión ARCOP valida rutas antes de propagar y deja la solicitud en trámite si fallan"`

## Tarea 5: validar al escribir (consentimientos y solicitudes)

Archivos: `src/Privacidad/Consentimientos.php`, `src/Privacidad/Solicitudes.php`.

1. `Consentimientos::otorgar()`: antes de la transacción (junto a `$acreditacion = ...`, `:76`):
   `$evidencia = RutaDeEvidencia::opcional(isset($opciones['evidencia_path']) ? (string) $opciones['evidencia_path'] : null);`
   y en el `create` `'evidencia_path' => $evidencia,` (agregar `$evidencia` al `use` del closure). Efecto: una
   evidencia en blanco queda `null` en vez de `''`.
2. `Consentimientos::acreditacionDe()` y `Solicitudes::acreditacionDe()`: los dos `return` con ruta no vacía pasan a
   `RutaDeEvidencia::validar($ruta)` (después del `trim` y de las comprobaciones de vacío que ya existen; el orden de
   las excepciones de representación no cambia). Actualizar el docblock de `Consentimientos::acreditacionDe()`
   (`:201-207`): ahora también garantiza la forma de la ruta.
3. `Solicitudes::resolver()`: después de la comprobación del fundamento (`:162-164`) y antes de la transacción:
   `$respuestaPath = RutaDeEvidencia::opcional($respuestaPath);`.
4. `@throws RutaDeEvidenciaInvalida` en `otorgar()`, `registrar()`, `acoger()`, `acogerParcialmente()`.

Test de aceptación nuevo, **copiar tal cual**: `tests/Privacidad/EscrituraDeRutasDeEvidenciaTest.php`.

```php
<?php

use Hefesto\Shared\Privacidad\BaseLicitud;
use Hefesto\Shared\Privacidad\Consentimientos;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\MedioDeConsentimiento;
use Hefesto\Shared\Privacidad\Modelos\Consentimiento;
use Hefesto\Shared\Privacidad\Modelos\Finalidad;
use Hefesto\Shared\Privacidad\Modelos\Solicitud;
use Hefesto\Shared\Privacidad\ResultadoVerificacion;
use Hefesto\Shared\Privacidad\RutaDeEvidenciaInvalida;
use Hefesto\Shared\Privacidad\Solicitante;
use Hefesto\Shared\Privacidad\Solicitudes;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Hefesto\Shared\Tests\Privacidad\Fixtures\PersonaDePrueba;
use Illuminate\Support\Facades\DB;

/**
 * Validar solo al borrar deja guardada una ruta que después bloquea la
 * supresión de esa persona. Se rechaza en la puerta, antes de crear la fila.
 */
beforeEach(function () {
    config(['privacidad.sistema' => 'clientes', 'privacidad.prefijo_evidencia' => null]);

    $this->titular = PersonaDePrueba::create([
        'nombre' => 'Rocío Paredes',
        'documento' => '11.111.111-1',
        'fecha_nacimiento' => now()->subYears(40)->toDateString(),
    ]);

    $this->finalidad = Finalidad::create([
        'sistema' => 'clientes', 'codigo' => 'difusion', 'nombre' => 'Difusión',
        'base_licitud' => BaseLicitud::Consentimiento, 'es_accesoria' => true,
    ]);

    $this->verificado = new ResultadoVerificacion(true, 'cedula_presencial');
});

it('otorgar con una ruta de evidencia inválida no crea el consentimiento', function (string $ruta) {
    expect(fn () => app(Consentimientos::class)->otorgar(
        $this->titular, $this->finalidad, MedioDeConsentimiento::FirmaPapel, ['evidencia_path' => $ruta],
    ))->toThrow(RutaDeEvidenciaInvalida::class);

    expect(Consentimiento::count())->toBe(0);
})->with([
    'absoluta' => ['/etc/passwd'],
    'sube' => ['../../.env'],
    'doble barra' => ['consentimientos//a.pdf'],
    'byte nulo' => ["consentimientos/a.pdf\0"],
    'Windows' => ['consentimientos\\a.pdf'],
]);

it('otorgar con una ruta de acreditación inválida no crea el consentimiento', function () {
    expect(fn () => app(Consentimientos::class)->otorgar(
        $this->titular, $this->finalidad, MedioDeConsentimiento::FirmaPapel,
        ['otorgado_por' => Solicitante::Apoderado, 'acreditacion_path' => '../mandato.pdf'],
    ))->toThrow(RutaDeEvidenciaInvalida::class);

    expect(Consentimiento::count())->toBe(0);
});

it('registrar una solicitud con una ruta de acreditación inválida no la crea', function () {
    expect(fn () => app(Solicitudes::class)->registrar(
        $this->titular, TipoDeSolicitud::Acceso, 'Quiero mis datos.', $this->verificado,
        Solicitante::Titular, '/etc/passwd',
    ))->toThrow(RutaDeEvidenciaInvalida::class);

    expect(Solicitud::count())->toBe(0);
});

it('acoger con una ruta de respuesta inválida no sella la solicitud', function () {
    $solicitud = app(Solicitudes::class)->registrar(
        $this->titular, TipoDeSolicitud::Acceso, 'Quiero mis datos.', $this->verificado,
    );

    expect(fn () => app(Solicitudes::class)->acoger($solicitud, 'Se entrega copia.', 'respuestas/../../x.pdf'))
        ->toThrow(RutaDeEvidenciaInvalida::class);

    $fila = DB::table('privacidad_solicitudes')->where('id', $solicitud->getKey())->first();

    expect($fila->estado)->toBe(EstadoDeSolicitud::Recibida->value)
        ->and($fila->respuesta_path)->toBeNull()
        ->and($fila->resuelta_en)->toBeNull();
});

it('las rutas válidas se guardan tal cual y una evidencia en blanco queda en null (positivo)', function () {
    $conRuta = app(Consentimientos::class)->otorgar(
        $this->titular, $this->finalidad, MedioDeConsentimiento::FirmaPapel,
        ['evidencia_path' => 'consentimientos/11111111-1.pdf'],
    );

    expect($conRuta->evidencia_path)->toBe('consentimientos/11111111-1.pdf');

    $enBlanco = app(Consentimientos::class)->otorgar(
        $this->titular, $this->finalidad, MedioDeConsentimiento::FirmaPapel, ['evidencia_path' => '   '],
    );

    expect($enBlanco->evidencia_path)->toBeNull();

    $solicitud = app(Solicitudes::class)->registrar(
        $this->titular, TipoDeSolicitud::Acceso, 'Quiero mis datos.', $this->verificado,
    );
    app(Solicitudes::class)->acoger($solicitud, 'Se entrega copia.', 'respuestas/sol-1.pdf');

    expect(DB::table('privacidad_solicitudes')->where('id', $solicitud->getKey())->value('respuesta_path'))
        ->toBe('respuestas/sol-1.pdf');
});
```

Verificación (incluye los tests de NNA y representación, que pasan rutas en blanco y válidas, y los de
consentimiento y solicitud, que pasan por los dos archivos tocados; `tests/Privacidad` completo queda para el CI):

```
bash $S/verificar.sh auditoria-borrado-rutas-r3 5 --rojo './vendor/bin/pest tests/Privacidad/EscrituraDeRutasDeEvidenciaTest.php'
bash $S/verificar.sh auditoria-borrado-rutas-r3 5 './vendor/bin/pest tests/Privacidad/EscrituraDeRutasDeEvidenciaTest.php tests/Privacidad/NnaTest.php tests/Privacidad/NnaSolicitudTest.php tests/Privacidad/SolicitanteTest.php tests/Privacidad/ConsentimientoTest.php tests/Privacidad/SolicitudTest.php'
```

Commit:
`git commit --only -- src/Privacidad/Consentimientos.php src/Privacidad/Solicitudes.php tests/Privacidad/EscrituraDeRutasDeEvidenciaTest.php -m "fix(privacidad): las rutas de documentos se validan al guardarse, no solo al borrarse"`

## Tarea 6: CHANGELOG

Archivo: `CHANGELOG.md`. Bajo `## [Sin publicar]` (línea 6 en la base), sin tocar la línea de versión que agrega el
carril hermano ni ninguna otra sección, agregar **tal cual**:

```markdown
### Seguridad

- **Rutas de documentos validadas antes de guardarlas y antes de borrar** (`Privacidad\RutaDeEvidencia`).
  `Bitacora::desvincular()` borraba en `privacidad.disco_evidencia` cualquier ruta guardada en `respuesta_path`,
  `acreditacion_path` o `evidencia_path` sin mirarla: con `..` dentro del disco borraba documentos de otra carpeta u
  otro sistema, y por un enlace simbólico borraba archivos fuera de la raíz del disco. Ahora se rechaza la ruta en
  blanco, absoluta o con unidad o esquema, con segmentos `..`, `.` o vacíos, con barras invertidas o caracteres de
  control (byte nulo incluido), fuera de `privacidad.prefijo_evidencia` y, en disco local, la que resuelve fuera de la
  raíz. En S3/R2 se aplican la forma y el prefijo.
- Fallo cerrado: `desvincular()` valida todas las rutas del titular antes de borrar la primera; con una inválida no
  borra nada, lanza `RutaDeEvidenciaInvalida` (subclase de `ArchivoNoSuprimido`) y deja en el log
  `privacidad.ruta_de_evidencia_invalida` con tabla.columna y motivo, nunca la ruta.

### Añadido

- `privacidad.prefijo_evidencia` (`PRIVACIDAD_PREFIJO_EVIDENCIA`, opcional): directorio dentro del disco de evidencia
  del que el módulo acepta rutas. Recomendado en todo disco compartido.
- `ResumenDeRetencion::$rutasInvalidas` y la clave `rutas_invalidas` en la constancia `retencion.constancia`.

### Cambiado (puede romper)

- `Consentimientos::otorgar()`, `Solicitudes::registrar()`, `acoger()`, `acogerParcialmente()` y
  `Supresiones::aplicar()` lanzan `RutaDeEvidenciaInvalida` ante una ruta inválida en vez de guardarla. Un adoptante
  que guarde rutas absolutas (`storage_path(...)`) o con `..` tiene que pasar a rutas relativas al disco. Esas rutas
  absolutas nunca se borraron: se contaban como `archivos_no_encontrados`. Una `evidencia_path` en blanco se guarda
  como `null`.
- `privacidad:aplicar-retencion --ejecutar` salta, antes de propagar al maestro, al titular con alguna ruta inválida,
  lo cuenta y sigue con los demás; termina con código 1 si saltó a alguno. Antes la corrida entera abortaba en ese
  titular después de haberlo suprimido en el maestro.
- `Supresiones::aplicar()` comprueba las rutas antes de propagar: si alguna es inválida, la solicitud queda en
  trámite con `supresion.fallida` y no se destruye nada.
- Antes de actualizar: buscar en `privacidad_consentimientos` y `privacidad_solicitudes` las rutas que empiezan con
  `/` o contienen `..`, `//` o `\`, y corregirlas. Cada una bloquea la supresión de su titular hasta que se corrija.
- `privacidad.disco_evidencia` tiene que ser un disco `local` (también envuelto por `scoped`, `prefix` o
  `read-only`) o `s3` (incluido R2). Cualquier otro driver (`ftp`, `sftp`, drivers propios) se rechaza con el motivo
  `disco_no_soportado`.
- **Requiere versión menor: 0.3.0 o superior.** Estos cambios no se publican como 0.2.x.
- Desarrollo: `league/flysystem-path-prefixing` en `require-dev` (para probar discos `scoped`). No cambia lo que
  instala un sistema adoptante.
```

Verificación:

```
bash $S/verificar.sh auditoria-borrado-rutas-r3 6 'grep -q "Privacidad\\\\RutaDeEvidencia" CHANGELOG.md && grep -q "PRIVACIDAD_PREFIJO_EVIDENCIA" CHANGELOG.md && grep -q "rutas_invalidas" CHANGELOG.md && grep -q "Requiere versión menor: 0.3.0 o superior" CHANGELOG.md && git diff origin/develop -- composer.json | grep -c "^[+-] " | grep -qx 1'
```

(La última condición exige que el único cambio de `composer.json` respecto de la base sea la línea agregada en
`require-dev`.)

Commit:
`git commit --only -- CHANGELOG.md -m "docs(changelog): rutas de evidencia validadas y fallo cerrado en supresión y retención"`

## Verificación final

Local, en el worktree, con `bash $S/verificar.sh auditoria-borrado-rutas-r3 final '<comando>'`, cada uno por separado y uno a la vez:

- `./vendor/bin/pest tests/Privacidad/RutaDeEvidenciaTest.php tests/Privacidad/BitacoraRutasDeEvidenciaTest.php tests/Privacidad/RetencionRutasDeEvidenciaTest.php tests/Privacidad/SupresionRutasDeEvidenciaTest.php tests/Privacidad/EscrituraDeRutasDeEvidenciaTest.php tests/Privacidad/BitacoraDesvincularTest.php tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/RetencionConstanciaTest.php tests/Privacidad/RetencionTest.php tests/Privacidad/RetencionPorFinalidadTest.php tests/Privacidad/RetencionProgramadaTest.php tests/Privacidad/PropagacionDeSupresionTest.php tests/Privacidad/SupresionArcopTest.php tests/Privacidad/NnaTest.php tests/Privacidad/NnaSolicitudTest.php tests/Privacidad/SolicitanteTest.php tests/Privacidad/ConsentimientoTest.php tests/Privacidad/SolicitudTest.php` → salida 0 (Pest puntual sobre SQLite: los tests nuevos y los que el plan toca o lista
  como regresión; ningún test existente se modifica).
- `./vendor/bin/pint --test src/Privacidad/RutaDeEvidencia.php src/Privacidad/RutaDeEvidenciaInvalida.php config/privacidad.php src/Privacidad/Bitacora.php src/Privacidad/AplicarRetencion.php src/Privacidad/ResumenDeRetencion.php src/Privacidad/Console/AplicarRetencionCommand.php src/Privacidad/Supresiones.php src/Privacidad/Consentimientos.php src/Privacidad/Solicitudes.php tests/Privacidad/RutaDeEvidenciaTest.php tests/Privacidad/BitacoraRutasDeEvidenciaTest.php tests/Privacidad/RetencionRutasDeEvidenciaTest.php tests/Privacidad/SupresionRutasDeEvidenciaTest.php tests/Privacidad/EscrituraDeRutasDeEvidenciaTest.php` → salida 0 (si falla, `./vendor/bin/pint` sobre esas mismas rutas y commitear el
  formato junto a la tarea que corresponda).
- `red-team-fuzzer .` → salida 0.
- `universal-pattern-detector .` → salida 0 (sin `--with-semgrep`: nada de semgrep remoto).

No se corre en local (regla del 2-dic: en el Xeon solo el test puntual; nada de docker, suite completa, E2E ni builds
pesados). Su evidencia es el CI hospedado en GitHub (`.github/workflows/ci.yml`, `runs-on: ubuntu-latest`):

- Suite completa de Pest en SQLite, Pint completo y PHPStan nivel 8: job «Pint + PHPStan + Pest» (`ci.yml:14-28`).
  PHPStan no se corre sobre archivos sueltos: `phpstan.neon` tiene `reportUnmatchedIgnoredErrors: true` y sus
  `ignoreErrors` apuntan a archivos fuera de este plan, así que un análisis parcial falla por ignores sin usar.
- MariaDB: job «Pest sobre MariaDB» (`ci.yml:44-48`, `services:` `mariadb:11`; Pest en `:66-70`). Reemplaza a
  `tools/pest-mariadb.sh`, que no se corre en local.
- PostgreSQL: job «Pest sobre PostgreSQL» (`ci.yml:105-109`, `services:` `postgres:17-alpine`; Pest en `:128-132`).

Evidencia final (último punto). La corre el orquestador después de publicar el PR; **el constructor no publica ni la
corre**:

```
bash $S/verificar.sh auditoria-borrado-rutas-r3 final 'gh pr checks 12 -R buguenocesar92/hefesto-laravel-shared --watch --interval 300 && test "$(gh pr view 12 -R buguenocesar92/hefesto-laravel-shared --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 12 -R buguenocesar92/hefesto-laravel-shared --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

`12` (las tres apariciones) lo completa el orquestador con el número del PR. Es el comando compuesto de verde y
final de la coordinación (`~/Dev/reports/personal/dev64-herramientas/evidencia-remota.md`): espera los checks, exige
`headRefOid` = `HEAD` del worktree y que todos los checks queden en `pass` o `skipping` (ningún `fail` ni `cancelled`).
El `-q` y el `grep` van con comillas dobles para no romper las simples de `verificar.sh`. Antes de correrlo, el
HEAD tiene que estar empujado y los checks registrados: «no checks reported» justo tras el push no vale como resultado. La entrega no se aprueba hasta
que esta evidencia quede en verde.

## Reglas para el constructor

- TDD por tarea: copiar el test del plan **tal cual** → correrlo en rojo con `verificar.sh … --rojo` → cambio mínimo →
  verde con `verificar.sh` → commit de la tarea con `git commit --only -- <rutas>`. Mensajes en español, Conventional
  Commits (lo exige `CLAUDE.md` del repo), **sin `Co-Authored-By` ni ninguna atribución a IA**.
- Solo `composer install` va por `~/bin/carga-segura <nombre> -- <comando>`. Los Pest puntuales y Pint por
  archivo se corren directo, con el texto exacto del plan. **Prohibido en local**: la suite completa de Pest,
  `tests/Privacidad` completo, `tools/pest-mariadb.sh`, `tools/pest-pgsql.sh`, PHPStan, docker y builds (eso es del
  CI). No exportar `CARGA_*` ni subir cupos.
- No editar este `plan.md`, `base.txt`, `cambiados.txt` ni la skill `minimax-con-arquitecto-claude` o sus scripts. No
  modificar los tests de aceptación para que pasen; si uno es imposible, `bloqueo.md` con el error literal.
- No tocar: `.env*`, `.githooks/`, `.github/`, `composer.json` (salvo la única línea de `require-dev` autorizada en
  «Instalación»), `phpstan.neon`, `tests/Pest.php`, `tests/TestCase.php`,
  `database/migrations/`, `src/RutHelper.php`, `src/RutValido.php`, `src/Sso/SsoClaims.php`,
  `src/Privacidad/InmutabilidadEnBaseDeDatos.php`, `src/HefestoSharedServiceProvider.php` (son del carril hermano o
  ajenos), ni ningún test existente.
- No push, merge, rebase, cherry-pick, tag ni cambio de rama. El rebase sobre `develop` lo hace el orquestador.
- Nada de credenciales en código, tests ni logs. Los RUT de los tests son de ejemplo. Nunca registrar la ruta en un
  log ni en un mensaje de excepción.

## Fuera de alcance

- `TitularDeDatos::purgarDatosSensibles()`: es código del adoptante y puede borrar archivos con sus propias rutas. El
  paquete no lo controla. Los adoptantes pueden usar `RutaDeEvidencia::resolverEn()` (queda pública). Revisar eso es
  trabajo de cada sistema.
- Un `privacidad:diagnostico` que liste las filas con rutas inválidas antes de actualizar (hoy lo dice el CHANGELOG
  como paso manual).
- `privacidad:aplicar-retencion` en simulación no anticipa las rutas inválidas (solo `--ejecutar` las cuenta).
- `Assets::versionado()` con `..` (oráculo de existencia y `mtime` en `public_path`, ruta de plantilla, sin borrado).
- TOCTOU de enlaces simbólicos: un enlace creado entre la validación y el `delete()` no se detecta. Requiere escribir
  en el disco de evidencia, y con eso el atacante ya puede borrar sin pasar por el paquete.
- Hacer obligatorio `prefijo_evidencia` y el número de versión: la versión la fija el carril hermano (0.3.0).
- Los hallazgos H1–H9 del informe (H1–H4 van en `fix/auditoria-rut-bitacora`).


## Aislamiento del constructor (regla obligatoria, 1-dic)

- **Prohibido** ejecutar `docker` o `podman` directamente (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`), y
  también inspeccionar contenedores o procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`).
  Tampoco se leen el entorno, los `.env`, los secretos ni las credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas está fijado** en los comandos de verificación de este plan: Pest puntual sobre SQLite, sin
  contenedores. Se invoca solo con el comando exacto del plan y nunca se reemplaza por llamadas propias a docker ni
  por un motor MariaDB/PostgreSQL local (esos motores los prueba el CI). Si el motor no arranca, falta un servicio o
  se necesita algo fuera de lo escrito: **`bloqueo.md`** con el error literal, sin buscar rodeos, y se sigue con las
  tareas que no lo necesitan.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ` y `CARGA_` en el diff, en los logs y en
  `verificacion.txt`. Cualquier aparición sin justificación en el plan rechaza la entrega.

PLAN_LISTO
