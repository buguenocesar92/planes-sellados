# Procedencia de los documentos de privacidad: cada archivo pertenece a una sola fila — `hefesto-laravel-shared`

- **Verificación ajustada 2-dic: sin Xeon (tests puntuales locales; evidencia final gh pr checks).**
- **Crítica de zona sensible: Copilot, 1-dic, OBJECIONES aplicadas** (B1: el sistema de la marca sale de la fila —
  en consentimientos, de su finalidad— y `otorgar()` rechaza finalidades de otro sistema; B2: la ruta de respuesta de
  una supresión se valida **y se reserva** antes de propagar; menores: excepción de unicidad confirmada contra el
  vendor y nota de seudonimización). Zona sensible: lanzar con `ARQ_REPLAN_AUTO=0`.
- Rama: `fix/acreditacion-procedencia` · worktree: `~/ai-worktrees/hefesto-laravel-shared-acreditacion-procedencia`
- Base actual del worktree: `origin/develop` = `9681df1`. Slug del arquitecto: `acreditacion-procedencia`.
- Encargo: dev-8a, por dos huecos que dejó declarados dev-2c en `hefesto-laravel-ui`
  (`~/ai-worktrees/hefesto-laravel-ui-arcop-acreditacion/.superpowers/minimax/arcop-acreditacion-path/plan.md`,
  «Fuera de alcance» l. 599-605):
  1. la guardia de acreditación no prueba que el archivo pertenezca a la solicitud (falta marca de procedencia
     archivo ↔ fila ↔ inquilino): se puede adjuntar, y después borrar, el documento de otra solicitud (IDOR);
  2. la validación del alta vive solo en el panel, no en `Solicitudes::registrar()`.

## Precondición bloqueante (orden de integración)

Este carril se apoya en `fix/auditoria-borrado-rutas` (mismo repo): usa `RutaDeEvidencia`, `RutaDeEvidenciaInvalida`,
`Bitacora::exigirRutasValidas()`/`validarRuta()` y la validación de forma al escribir (su Tarea 5). Orden:

1. `fix/auditoria-rut-bitacora` → `develop` (carril hermano H1–H4).
2. `fix/auditoria-borrado-rutas` → `develop`.
3. **El orquestador** rebasa esta rama sobre `develop` y re-sella el plan (las referencias por nombre de método de
   abajo apuntan al código que deja borrado-rutas).
4. Recién entonces se construye. Primer paso del constructor, antes de la Tarea 1:

```
test -f src/Privacidad/RutaDeEvidencia.php && grep -q "function exigirRutasValidas" src/Privacidad/Bitacora.php && grep -q "DISCO_NO_SOPORTADO" src/Privacidad/RutaDeEvidenciaInvalida.php
```

   Si sale distinto de 0: `bloqueo.md` («falta borrado-rutas en la base») y no se sigue. El constructor no rebasa, no
   fusiona ni hace cherry-pick.

## Diagnóstico

Verificado en `9681df1` (shared) y en el plan de dev-2c (ui, sin commits aún en su rama
`bugfix/claude-arcop-acreditacion-path`).

1. **La guardia de acreditación en shared es solo «no vacía».** `Solicitudes::acreditacionDe()`
   (`src/Privacidad/Solicitudes.php:229-246`) hace `trim` y exige no vacía cuando actúa un tercero; la ruta se guarda
   tal cual (`:110`). Igual `Consentimientos::acreditacionDe()` (`src/Privacidad/Consentimientos.php:213-233`) y
   `evidencia_path` (`:98`); `respuesta_path` en `Solicitudes::resolver()` (`:177`). borrado-rutas agrega la **forma**
   (`RutaDeEvidencia::validar`) en esos cuatro puntos; nada dice **de quién** es el archivo.
2. **El IDOR, de punta a punta.** Una solicitud B se registra (desde el panel, una importación o una API del
   adoptante) con `acreditacion_path` = el documento de la solicitud A. La forma es válida. Cuando el titular de B se
   suprime o lo alcanza la retención, `Bitacora::desvincular()` → `suprimirArchivos()` (`Bitacora.php:581-640`) borra
   ese archivo: desaparece la evidencia legal de A, de otra persona y quizá de otro sistema (`privacidad_solicitudes.
   sistema`, `database/migrations/2026_08_13_000004…:13`, es el único «inquilino» que el módulo conoce). Lo mismo con
   cualquiera de las cuatro columnas de `Bitacora::ARCHIVOS` (`:194-197`). La lectura cruzada (URL de un archivo ajeno)
   ocurre en el panel (dev-2c la cierra con `preventFilePathTampering()`); shared no sirve archivos, pero hoy no
   ofrece con qué comprobar la pertenencia antes de servirlos.
3. **La validación del panel no cubre otras entradas.** dev-2c valida en `CreateSolicitud::rutaDeAcreditacion()`
   (directorio `acreditaciones/`, existencia, `yaLaUsaOtraFila()`); `Solicitudes::registrar()` es público y lo llaman
   importaciones y APIs de los adoptantes sin pasar por ahí.
4. **Por qué una tabla y no columnas.** La comprobación central es «¿esta ruta ya es de otra fila?», que se responde
   con un índice único por ruta en todas las columnas a la vez. Columnas de marca en dos tablas no dan ese índice. La
   tabla no guarda la ruta en claro (suele llevar el RUT) sino su `sha256`. **Eso es seudonimización, no
   anonimización (Ley 21.719):** el hash es determinista y sin sal, y una ruta con un RUT se recupera por diccionario
   (los RUT son pocos y predecibles). Por eso la tabla es dato personal seudonimizado y entra en el inventario de datos
   del adoptante: se declara en `docs/privacidad/modulo.md` y en el CHANGELOG (Tarea 6). No es peor que la columna
   original, que está en claro en la fila mientras la fila vive, y la marca se borra al desvincular. **No lleva
   `titular_id`**, así que `AnonimizacionDelGrafoTest` (que barre las tablas con `titular_id`) no la incluye y no tiene
   por qué: se borra por (tabla, fila) dentro del mismo barrido. **Es el hash de la ruta, no del contenido:** dos rutas
   distintas con el mismo archivo son dos procedencias, y la marca no prueba nada sobre el contenido (ni integridad ni
   reemplazo bajo el mismo nombre; eso queda en «Fuera de alcance»).
5. **Filas existentes.** Ninguna fila tiene marca hoy. Exigirla al borrar (fallo cerrado) bloquea la supresión de
   todo titular con documentos hasta sellarlas. Por eso va el comando de sellado (Tarea 5) como paso obligatorio de
   adopción, y la retención ya sabe saltar y reportar a esos titulares (borrado-rutas, Tarea 3: `rutas_invalidas`).
6. **De qué sistema es una fila (crítica Copilot, B1).** `privacidad_solicitudes` guarda `sistema` (lo escribe
   `registrar()` con `config('privacidad.sistema')`, `Solicitudes.php:95`). `privacidad_consentimientos` **no** guarda
   sistema: lo hereda de su finalidad (`finalidad_id` → `privacidad_finalidades.sistema`, `Modelos/Finalidad.php:15`).
   Y `Consentimientos::otorgar()` (`:53-123`) acepta hoy una `Finalidad` de cualquier sistema. La primera versión de este
   plan tomaba el sistema de la marca de la configuración: un consentimiento otorgado con una finalidad ajena quedaba
   marcado con un sistema que no es el suyo, y el borrado comparaba contra la configuración del proceso que borra, no
   contra la fila. Ahora hay **una sola fuente**, `Procedencias::sistemaDe(tabla, filaId)`: la columna `sistema` de la
   solicitud o el `sistema` de la finalidad del consentimiento. Con ella se marca, se exige y se sella. Además,
   `otorgar()` rechaza una finalidad de otro sistema, con el mismo criterio que ya aplica a los textos
   (`Consentimientos.php:302-311`, la comparación está en `:306`).
7. **La supresión propaga antes de reservar la respuesta (crítica Copilot, B2).** En `Supresiones::suprimirTodo()`
   (`Supresiones.php:244-322`), `propagar()` al maestro (`:260`) es lo primero del `try` y `acoger()` (`:276`, dentro
   de la transacción) es quien escribe la ruta de respuesta. borrado-rutas (Tarea 4, ya sellado) pone
   `exigirRutasValidas($titular, [respuesta])` como primera instrucción del `try`, antes de `propagar()`, así que con
   la Tarea 3 de este plan una respuesta ya ajena se rechaza antes de propagar. Pero entre esa comprobación y el
   `reclamar()` dentro de `acoger()` está la llamada HTTP al maestro: otra fila puede reclamar la misma ruta en esa
   ventana, y el rechazo llegaría **después** de una propagación irreversible. La Tarea 4 reserva la ruta (inserta la
   marca, con el índice único resolviendo la carrera) antes de `propagar()`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un registro (una tabla con índice único) y unas pocas funciones
  estáticas que lo consultan, llamadas desde los puntos de escritura y desde el único punto de borrado que ya existe.
  No hay variantes de comportamiento ni jerarquías.

## Diseño

**Tabla `privacidad_procedencias`** (migración nueva
`database/migrations/2026_12_02_000001_create_privacidad_procedencias_table.php`):

```php
Schema::create('privacidad_procedencias', function (Blueprint $table) {
    $table->id();
    $table->string('sistema');                 // inquilino: Procedencias::sistemaDe(tabla, fila_id) al reclamar
    $table->string('tabla', 64);               // privacidad_solicitudes | privacidad_consentimientos
    $table->unsignedBigInteger('fila_id');
    $table->string('columna', 64);             // una de Procedencias::COLUMNAS[tabla]
    $table->char('ruta_sha256', 64)->unique(); // un archivo, una sola fila, en todo el disco
    $table->timestamp('created_at')->nullable();
    $table->unique(['tabla', 'fila_id', 'columna']);
});
```

`down()`: `Schema::dropIfExists('privacidad_procedencias')`. El service provider ya carga las migraciones del paquete.

**`Hefesto\Shared\Privacidad\Procedencias`** (`src/Privacidad/Procedencias.php`, `final`, solo estáticos):

```php
/** Mismas tablas y columnas que Bitacora::ARCHIVOS. */
public const COLUMNAS = [
    'privacidad_solicitudes' => ['respuesta_path', 'acreditacion_path'],
    'privacidad_consentimientos' => ['evidencia_path', 'acreditacion_path'],
];

/**
 * La ÚNICA fuente del sistema de una fila: `privacidad_solicitudes.sistema`, o el `sistema` de la finalidad
 * del consentimiento. null si la fila no existe. Lo usan reclamar, exigir y el comando de sellado.
 */
public static function sistemaDe(string $tabla, int $filaId): ?string;

/** Ata la ruta a ($fila, $columna, sistemaDe(fila)). null/blanco: no hace nada. Idempotente para la misma tripleta. */
public static function reclamar(Model $fila, string $columna, ?string $ruta): void;

/** Reclama en su propia transacción, ANTES de un efecto irreversible (propagar una supresión). Ver reglas. */
public static function reservar(Model $fila, string $columna, ?string $ruta): void;

/** Al borrar: la ruta tiene que estar marcada para exactamente (tabla, filaId, columna) y el sistema de esa fila. */
public static function exigir(string $tabla, int $filaId, string $columna, string $ruta): void;

/** Para una ruta que todavía no está en la celda (la respuesta de una supresión): nadie más puede tenerla. */
public static function exigirLibre(string $ruta, ?Model $excepto = null, ?string $columna = null): void;

/** Sin marca de otra tripleta y sin otra fila/columna que la nombre (incluidas filas viejas sin marca). */
public static function estaLibre(string $ruta, ?Model $excepto = null, ?string $columna = null): bool;

/** Para el panel (servir, descargar, guardia de «Suprimir»): no lanza. */
public static function perteneceA(Model $fila, string $columna): bool;

/** Borra las marcas de una fila (al desvincular, después de borrar sus documentos). */
public static function liberar(string $tabla, int $filaId): void;
```

Reglas:

- `sistemaDe()`: para `privacidad_solicitudes`, `DB::table(...)->where('id', $filaId)->value('sistema')`; para
  `privacidad_consentimientos`, el `privacidad_finalidades.sistema` de su `finalidad_id` (un `join`, una consulta).
  Otra tabla → `InvalidArgumentException`. No mira `config('privacidad.sistema')`: el sistema es un dato de la fila.
- `reclamar()`: si `$ruta` es null o en blanco, retorna. `$tabla = $fila->getTable()`; si la tabla o la columna no
  están en `COLUMNAS` → `InvalidArgumentException` (error de programación, no de datos). `RutaDeEvidencia::validar($ruta)`
  (defensa en profundidad). `$sistema = sistemaDe($tabla, (int) $fila->getKey())`; si es null (fila no guardada) →
  `InvalidArgumentException`. Si ya existe la marca exacta (mismo `ruta_sha256`, tabla, `fila_id`, columna y ese
  sistema) → retorna. Si `! estaLibre($ruta, $fila, $columna)` → `RutaDeEvidenciaInvalida(DOCUMENTO_AJENO,
  "{$tabla}.{$columna}")`. Inserta con `sistema = $sistema`. Si el índice único salta por una carrera → la misma
  `DOCUMENTO_AJENO`. La excepción es `Illuminate\Database\UniqueConstraintViolationException`, confirmada: existe en el
  framework instalado (`vendor/laravel/framework/src/Illuminate/Database/UniqueConstraintViolationException.php:5`,
  `extends QueryException`; la lanza `Connection.php:861`), y el repo ya la atrapa igual en `src/Privacidad/Textos.php:10`
  (`use`) y `:102` (`catch`). Seguir ese mismo patrón.
- `reservar()`: null o blanco → retorna. En **su propia** `DB::transaction` (no la del llamador de la supresión, que
  todavía no abrió ninguna): bloquea la fila (`$fila->newQuery()->whereKey($fila->getKey())->lockForUpdate()->first()`)
  y lee la celda `$columna`. Si la celda ya tiene un valor distinto de `$ruta` → `DOCUMENTO_AJENO` (la respuesta ya
  quedó sellada con otro documento). Si la celda está vacía, borra la marca de esa misma tripleta cuyo `ruta_sha256`
  sea otro (reserva vieja de un intento fallido de esta misma solicitud). Después, `reclamar($fila, $columna, $ruta)`.
  La marca queda **confirmada en la base antes de volver**: dos supresiones con la misma ruta chocan en el índice
  único y la segunda recibe `DOCUMENTO_AJENO` sin haber propagado.
- `estaLibre()`: `$excepto` sin `$columna` (o al revés) → `InvalidArgumentException`. Es libre si (a) no hay marca con
  ese `ruta_sha256` salvo la de exactamente `($excepto->getTable(), $excepto->getKey(), $columna)`, y (b) ninguna fila
  de ninguna tabla de `COLUMNAS` tiene esa ruta en ninguna de sus columnas, salvo la celda `($excepto, $columna)`.
  Compara la ruta exacta (string), sin normalizar, igual que el `yaLaUsaOtraFila()` de dev-2c.
- **`ruta_sha256` es el hash de la RUTA, no del contenido.** Dos rutas distintas que guardan el mismo archivo (copia
  byte a byte) son dos procedencias independientes, y la marca no prueba nada sobre lo que hay dentro del archivo: ni
  integridad, ni que no se haya reemplazado bajo el mismo nombre. Solo ata un nombre a una fila.
- `exigir()`: busca la marca por `ruta_sha256`. Si no hay ninguna → `SIN_PROCEDENCIA`. Si hay pero la tabla, `fila_id`,
  columna o `sistema` no coinciden → `DOCUMENTO_AJENO`. El sistema se compara contra `sistemaDe($tabla, $filaId)` (la
  misma fuente con que se marcó), **no** contra la configuración del proceso que borra: `desvincular()` barre todas las
  filas del titular, de todos los sistemas, como hoy. Si `sistemaDe()` da null → `DOCUMENTO_AJENO`. `donde` =
  `"{$tabla}.{$columna}"`.
- `exigirLibre()`: `! estaLibre($ruta, $excepto, $columna)` → `DOCUMENTO_AJENO` (sin `donde`; lo pone quien llama).
- `perteneceA()`: ruta = `$fila->getAttribute($columna)`. Si está en blanco → `false`; si `exigir()` pasa → `true`; si
  lanza `RutaDeEvidenciaInvalida` → `false`.

**`RutaDeEvidenciaInvalida`** (de borrado-rutas): dos motivos más y una frase más en el mensaje, que sigue sin la ruta:

```php
public const DOCUMENTO_AJENO = 'documento_ajeno';   // la ruta ya es de otra fila, otra columna u otro sistema
public const SIN_PROCEDENCIA = 'sin_procedencia';   // la fila nombra un documento que nadie marcó (fila anterior, o escrita por fuera)
```

Agregar al mensaje, antes de «Corregir la fila…»: «El documento tiene que ser de este registro: uno que ya pertenece a
otra solicitud, a otro consentimiento o a otro sistema no se acepta ni se borra.»

**Finalidad de otro sistema en `otorgar()`.** Antes de la transacción, junto a las otras comprobaciones: si
`(string) config('privacidad.sistema') !== ''` y `$finalidad->sistema !== (string) config('privacidad.sistema')` →
`FinalidadInvalida("La finalidad «{$finalidad->codigo}» pertenece al sistema «{$finalidad->sistema}» y este es
«…»: no se puede otorgar acá un consentimiento para otro sistema.")`. Con `privacidad.sistema` sin declarar no compara
(igual que hoy): `tests/Privacidad/ConsentimientoTest.php` otorga sin declararlo y no se modifica ningún test
existente; `privacidad:diagnostico` ya avisa del sistema sin declarar. Queda escrito en «Fuera de alcance».

**Estado tras un rechazo** (se suma a lo de borrado-rutas):

- Escritura (`registrar`, `acoger`, `acogerParcialmente`, `otorgar`): `reclamar()` corre **dentro** de la transacción
  que crea o sella la fila, así que un `DOCUMENTO_AJENO` la revierte: no queda ni la fila ni la marca. Una finalidad de
  otro sistema se rechaza antes de abrir la transacción.
- Borrado (`desvincular`): `DOCUMENTO_AJENO` o `SIN_PROCEDENCIA` se lanzan en `exigirRutasValidas()`, antes de borrar
  nada (mismo fallo cerrado, mismo aviso de log con `donde` y `motivo`). La retención salta al titular y lo cuenta en
  `rutas_invalidas`.
- Supresión ARCOP: la ruta de respuesta se **valida** (`exigirRutasValidas` con la solicitud como dueña, Tarea 3) y se
  **reserva** (`reservar`, Tarea 4) antes de `propagar()`. Cualquier rechazo deja la solicitud en trámite con
  `supresion.fallida` y el maestro sin llamadas. Si la supresión falla **después** de reservar (el maestro rechaza, la
  purga falla), la reserva queda atada a esa misma solicitud: un reintento con la misma ruta pasa (idempotente) y uno
  con otra ruta reemplaza la reserva vieja.
- Tras un borrado correcto, las marcas de todas las filas del titular se liberan dentro de la misma transacción.

## Reparto con `auditoria-borrado-rutas` (para que no se pisen)

| Qué | borrado-rutas | este carril |
|---|---|---|
| Forma y prefijo de la ruta, raíz del disco, enlaces simbólicos | Tareas 1–2 | usa `RutaDeEvidencia` |
| Validación de forma al escribir en `registrar`/`acoger`/`acogerParcialmente`/`otorgar` | Tarea 5 | no la toca |
| Pertenencia (ruta ↔ fila ↔ sistema) al escribir, en los mismos cuatro puntos | — | Tarea 2 |
| `exigirRutasValidas()` / `validarRuta()` / `suprimirArchivos()` | Tarea 2 (los crea) | Tarea 3 (les suma la procedencia y `liberar`) |
| Retención que salta y reporta | Tarea 3 | sin cambios: reutiliza `rutas_invalidas` |
| Supresión: validar la respuesta contra el disco antes de propagar | Tarea 4 (`exigirRutasValidas` al inicio del `try`) | Tarea 4: agrega la solicitud como dueña a esa misma llamada y `reservar()` justo después |
| Finalidad de otro sistema en `otorgar()` | — | Tarea 2 |
| Migración | ninguna | `privacidad_procedencias` |
| Existencia del archivo al escribir | no | no (ver Fuera de alcance) |

Este carril no modifica `AplicarRetencion.php`, `ResumenDeRetencion.php` ni el comando de retención. De
`Supresiones.php` toca solo las dos líneas de la Tarea 4.

**Cómo se combinan en el rebase.** borrado-rutas está sellado y entra a `develop` antes; este carril se construye
**después** del rebase, sobre el código que deja. En `suprimirTodo()`, borrado-rutas deja como primera instrucción del
`try` (antes de `propagar()`):

```php
$this->bitacora->exigirRutasValidas(
    $titular,
    $respuestaPath === null ? [] : ['privacidad_solicitudes.respuesta_path' => $respuestaPath],
);
```

La Tarea 4 de este plan **no mueve ni duplica** esa llamada: le agrega `$solicitud` como tercer argumento (dueño de las
rutas adicionales) y pone `Procedencias::reservar($solicitud, 'respuesta_path', $respuestaPath);` en la línea siguiente,
todavía antes de `propagar()`. Si al construir esa llamada no está donde dice (el texto de borrado-rutas cambió en su
revisión), `bloqueo.md` y no se improvisa el orden.

## Instalación (una vez, después de la precondición)

```
~/bin/carga-segura ap-composer -- composer install --no-progress --prefer-dist
```

## Tarea 1: tabla de procedencias y `Procedencias`

Archivos: la migración nueva, `src/Privacidad/Procedencias.php` (nuevo), `src/Privacidad/RutaDeEvidenciaInvalida.php`
(dos constantes y la frase del mensaje).

Test de aceptación nuevo, **copiar tal cual**: `tests/Privacidad/ProcedenciasTest.php` (modelo de estilo:
`tests/Privacidad/BitacoraDesvincularTest.php`).

```php
<?php

use Hefesto\Shared\Privacidad\BaseLicitud;
use Hefesto\Shared\Privacidad\Consentimientos;
use Hefesto\Shared\Privacidad\MedioDeConsentimiento;
use Hefesto\Shared\Privacidad\Modelos\Finalidad;
use Hefesto\Shared\Privacidad\Procedencias;
use Hefesto\Shared\Privacidad\ResultadoVerificacion;
use Hefesto\Shared\Privacidad\RutaDeEvidenciaInvalida;
use Hefesto\Shared\Privacidad\Solicitudes;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Hefesto\Shared\Tests\Privacidad\Fixtures\PersonaDePrueba;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

/**
 * Un archivo, una sola fila. La marca ata la ruta a (tabla, fila, columna,
 * sistema) y es lo que el borrado exige antes de tocar el disco.
 */
beforeEach(function () {
    config(['privacidad.sistema' => 'clientes', 'privacidad.prefijo_evidencia' => null]);

    $persona = fn (string $documento) => PersonaDePrueba::create([
        'nombre' => 'Titular '.$documento,
        'documento' => $documento,
        'fecha_nacimiento' => now()->subYears(40)->toDateString(),
    ]);
    $registrar = fn (PersonaDePrueba $titular) => app(Solicitudes::class)->registrar(
        $titular,
        TipoDeSolicitud::Acceso,
        'Quiero una copia de mis datos.',
        new ResultadoVerificacion(true, 'cedula_presencial'),
    );

    $this->personaUna = $persona('11.111.111-1');
    $this->una = $registrar($this->personaUna);
    $this->otra = $registrar($persona('22.222.222-2'));

    $this->motivo = function (Closure $accion): ?string {
        try {
            $accion();

            return null;
        } catch (RutaDeEvidenciaInvalida $e) {
            return $e->motivo;
        }
    };
});

it('reclamar ata la ruta a la fila, la columna y el sistema, sin guardar la ruta', function () {
    Procedencias::reclamar($this->una, 'acreditacion_path', 'acreditaciones/a.pdf');

    $marca = (array) DB::table('privacidad_procedencias')->sole();

    expect($marca['sistema'])->toBe('clientes')
        ->and($marca['tabla'])->toBe('privacidad_solicitudes')
        ->and((int) $marca['fila_id'])->toBe((int) $this->una->getKey())
        ->and($marca['columna'])->toBe('acreditacion_path')
        ->and($marca['ruta_sha256'])->toBe(hash('sha256', 'acreditaciones/a.pdf'))
        ->and(array_values($marca))->not->toContain('acreditaciones/a.pdf');
});

it('la tabla de marcas no tiene titular ni ruta en claro', function () {
    expect(Schema::getColumnListing('privacidad_procedencias'))
        ->toBe(['id', 'sistema', 'tabla', 'fila_id', 'columna', 'ruta_sha256', 'created_at']);
});

it('la misma ruta no se puede reclamar para otra fila ni para otra columna', function () {
    Procedencias::reclamar($this->una, 'acreditacion_path', 'acreditaciones/a.pdf');

    expect(($this->motivo)(fn () => Procedencias::reclamar($this->otra, 'acreditacion_path', 'acreditaciones/a.pdf')))
        ->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO)
        ->and(($this->motivo)(fn () => Procedencias::reclamar($this->una, 'respuesta_path', 'acreditaciones/a.pdf')))
        ->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO)
        ->and(DB::table('privacidad_procedencias')->count())->toBe(1);
});

it('una ruta que ya nombra otra fila sin marca (dato previo) tampoco se puede reclamar', function () {
    DB::table('privacidad_solicitudes')
        ->where('id', $this->otra->getKey())
        ->update(['acreditacion_path' => 'acreditaciones/previa.pdf']);

    expect(($this->motivo)(fn () => Procedencias::reclamar($this->una, 'acreditacion_path', 'acreditaciones/previa.pdf')))
        ->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO)
        ->and(DB::table('privacidad_procedencias')->count())->toBe(0);
});

it('reclamar otra vez lo mismo no falla ni duplica; null y blanco no marcan', function () {
    Procedencias::reclamar($this->una, 'acreditacion_path', 'acreditaciones/a.pdf');
    Procedencias::reclamar($this->una, 'acreditacion_path', 'acreditaciones/a.pdf');
    Procedencias::reclamar($this->otra, 'acreditacion_path', null);
    Procedencias::reclamar($this->otra, 'respuesta_path', '   ');

    expect(DB::table('privacidad_procedencias')->count())->toBe(1);
});

it('reclamar exige la forma de la ruta y una columna de documento', function () {
    expect(($this->motivo)(fn () => Procedencias::reclamar($this->una, 'acreditacion_path', '../a.pdf')))
        ->toBe(RutaDeEvidenciaInvalida::SEGMENTO_RELATIVO);

    expect(fn () => Procedencias::reclamar($this->una, 'detalle', 'acreditaciones/a.pdf'))
        ->toThrow(InvalidArgumentException::class);
});

it('exigir distingue sin marca, marca de otra fila o columna, fila de otro sistema y marca propia', function () {
    $ruta = 'acreditaciones/a.pdf';
    $id = (int) $this->una->getKey();

    expect(($this->motivo)(fn () => Procedencias::exigir('privacidad_solicitudes', $id, 'acreditacion_path', $ruta)))
        ->toBe(RutaDeEvidenciaInvalida::SIN_PROCEDENCIA);

    Procedencias::reclamar($this->una, 'acreditacion_path', $ruta);

    expect(($this->motivo)(fn () => Procedencias::exigir('privacidad_solicitudes', $id, 'acreditacion_path', $ruta)))
        ->toBeNull()
        ->and(($this->motivo)(fn () => Procedencias::exigir('privacidad_solicitudes', (int) $this->otra->getKey(), 'acreditacion_path', $ruta)))
        ->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO)
        ->and(($this->motivo)(fn () => Procedencias::exigir('privacidad_solicitudes', $id, 'respuesta_path', $ruta)))
        ->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO);

    // La configuración del proceso que borra no cuenta: manda el sistema de la fila.
    config(['privacidad.sistema' => 'otro']);

    expect(($this->motivo)(fn () => Procedencias::exigir('privacidad_solicitudes', $id, 'acreditacion_path', $ruta)))
        ->toBeNull();

    // La fila pasó a otro sistema después de marcarla: la marca ya no es suya.
    DB::table('privacidad_solicitudes')->where('id', $id)->update(['sistema' => 'otro']);

    expect(($this->motivo)(fn () => Procedencias::exigir('privacidad_solicitudes', $id, 'acreditacion_path', $ruta)))
        ->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO);
});

it('en un consentimiento el sistema sale de su finalidad, no de la configuración', function () {
    $finalidad = fn (string $sistema, string $codigo) => Finalidad::create([
        'sistema' => $sistema, 'codigo' => $codigo, 'nombre' => 'Difusión',
        'base_licitud' => BaseLicitud::Consentimiento, 'es_accesoria' => true,
    ]);
    $deClientes = $finalidad('clientes', 'difusion');
    $deOtro = $finalidad('otro', 'difusion_otro');

    $consentimiento = app(Consentimientos::class)->otorgar(
        $this->personaUna, $deClientes, MedioDeConsentimiento::FirmaPapel,
    );
    $id = (int) $consentimiento->getKey();

    expect(Procedencias::sistemaDe('privacidad_consentimientos', $id))->toBe('clientes')
        ->and(Procedencias::sistemaDe('privacidad_solicitudes', (int) $this->una->getKey()))->toBe('clientes')
        ->and(Procedencias::sistemaDe('privacidad_solicitudes', 999999))->toBeNull();

    // Aunque el proceso que marca tenga otra configuración, la marca lleva el sistema de la finalidad.
    config(['privacidad.sistema' => 'otro']);
    Procedencias::reclamar($consentimiento, 'evidencia_path', 'consentimientos/a.pdf');

    expect(DB::table('privacidad_procedencias')->value('sistema'))->toBe('clientes')
        ->and(($this->motivo)(fn () => Procedencias::exigir('privacidad_consentimientos', $id, 'evidencia_path', 'consentimientos/a.pdf')))
        ->toBeNull();

    // Si el consentimiento pasa a colgar de una finalidad de otro sistema, la marca deja de ser suya.
    DB::table('privacidad_consentimientos')->where('id', $id)->update(['finalidad_id' => $deOtro->getKey()]);

    expect(($this->motivo)(fn () => Procedencias::exigir('privacidad_consentimientos', $id, 'evidencia_path', 'consentimientos/a.pdf')))
        ->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO);
});

it('perteneceA y estaLibre responden sin lanzar', function () {
    DB::table('privacidad_solicitudes')
        ->where('id', $this->una->getKey())
        ->update(['acreditacion_path' => 'acreditaciones/a.pdf']);
    $una = $this->una->fresh();

    expect(Procedencias::perteneceA($una, 'acreditacion_path'))->toBeFalse()
        ->and(Procedencias::estaLibre('acreditaciones/a.pdf'))->toBeFalse()
        ->and(Procedencias::estaLibre('acreditaciones/a.pdf', $una, 'acreditacion_path'))->toBeTrue()
        ->and(Procedencias::estaLibre('acreditaciones/a.pdf', $una, 'respuesta_path'))->toBeFalse();

    Procedencias::reclamar($una, 'acreditacion_path', 'acreditaciones/a.pdf');

    expect(Procedencias::perteneceA($una, 'acreditacion_path'))->toBeTrue()
        ->and(Procedencias::perteneceA($una, 'respuesta_path'))->toBeFalse()
        ->and(Procedencias::estaLibre('acreditaciones/a.pdf', $this->otra, 'acreditacion_path'))->toBeFalse()
        ->and(Procedencias::estaLibre('acreditaciones/libre.pdf'))->toBeTrue();

    expect(fn () => Procedencias::estaLibre('acreditaciones/a.pdf', $una))->toThrow(InvalidArgumentException::class);
});

it('liberar borra solo las marcas de esa fila', function () {
    Procedencias::reclamar($this->una, 'acreditacion_path', 'acreditaciones/a.pdf');
    Procedencias::reclamar($this->otra, 'acreditacion_path', 'acreditaciones/b.pdf');

    Procedencias::liberar('privacidad_solicitudes', (int) $this->una->getKey());

    expect(DB::table('privacidad_procedencias')->count())->toBe(1)
        ->and((int) DB::table('privacidad_procedencias')->value('fila_id'))->toBe((int) $this->otra->getKey());
});
```

Verificación:

```
bash $S/verificar.sh acreditacion-procedencia 1 --rojo './vendor/bin/pest tests/Privacidad/ProcedenciasTest.php'
bash $S/verificar.sh acreditacion-procedencia 1 './vendor/bin/pest tests/Privacidad/ProcedenciasTest.php tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/RutaDeEvidenciaTest.php'
```

Rojo: clase y tabla inexistentes. `AnonimizacionDelGrafoTest` tiene que seguir verde: la tabla nueva no lleva
`titular_id`.

Commit:
`git commit --only -- database/migrations/2026_12_02_000001_create_privacidad_procedencias_table.php src/Privacidad/Procedencias.php src/Privacidad/RutaDeEvidenciaInvalida.php tests/Privacidad/ProcedenciasTest.php -m "security(privacidad): registro de procedencia, cada documento pertenece a una sola fila y a un sistema"`

## Tarea 2: los cuatro puntos de escritura reclaman el documento

Archivos: `src/Privacidad/Solicitudes.php`, `src/Privacidad/Consentimientos.php`.

- `Solicitudes::registrar()`: dentro de la transacción, inmediatamente después de `Solicitud::create([...])`:
  `Procedencias::reclamar($solicitud, 'acreditacion_path', $acreditacion);`.
- `Solicitudes::resolver()`: dentro de la transacción, inmediatamente después de `$solicitud->update([...])`:
  `Procedencias::reclamar($solicitud, 'respuesta_path', $respuestaPath);` (cubre `acoger` y `acogerParcialmente`;
  `rechazar` no pasa ruta).
- `Consentimientos::otorgar()`: dentro de la transacción, inmediatamente después de `Consentimiento::create([...])`:
  `Procedencias::reclamar($consentimiento, 'evidencia_path', $evidencia);` y luego `'acreditacion_path'`.
- `Consentimientos::otorgar()`: antes de la transacción, inmediatamente después del chequeo `es_accesoria`, la
  comprobación «Finalidad de otro sistema» de la sección Diseño (`FinalidadInvalida`, solo con `privacidad.sistema`
  declarado). `@throws FinalidadInvalida` en el docblock ya existe: agregarle «o es de otro sistema».
- `@throws RutaDeEvidenciaInvalida` (con `DOCUMENTO_AJENO`) en los docblocks de `registrar`, `acoger`,
  `acogerParcialmente` y `otorgar`. En `acreditacionDe()` de las dos clases, el docblock pasa a decir que la pertenencia
  la garantiza `Procedencias` dentro de la transacción.
- **Garantía de rollback (pedida por dev-2c, S3 del kit).** En los tres puntos, `reclamar()` va dentro de la **misma**
  `DB::transaction` que crea o sella la fila, **antes** de `$this->evidencia->registrar(...)` y de cualquier otro paso
  de esa transacción (bloqueo incluido), y nunca en una transacción propia. Así, si cualquier paso posterior falla, el
  rollback deshace la fila **y** la marca, y la ruta queda libre: el panel puede borrar el archivo recién subido (solo
  lo borra si ninguna fila lo apunta, y ninguna marca lo retiene). `reservar()` (Tarea 4) es el **único** punto que
  confirma una marca fuera de la transacción del llamador, a propósito: la supresión tiene que ganar la ruta **antes**
  de `propagar()`, que es irreversible y ocurre fuera de toda transacción. Una marca deshecha por rollback después de
  propagar dejaría la carrera abierta justo donde el daño ya no se puede revertir.

Test de aceptación nuevo, **copiar tal cual**: `tests/Privacidad/ProcedenciaAlEscribirTest.php`.

```php
<?php

use Hefesto\Shared\Privacidad\BaseLicitud;
use Hefesto\Shared\Privacidad\Consentimientos;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\MedioDeConsentimiento;
use Hefesto\Shared\Privacidad\Modelos\Consentimiento;
use Hefesto\Shared\Privacidad\Modelos\Finalidad;
use Hefesto\Shared\Privacidad\Modelos\Solicitud;
use Hefesto\Shared\Privacidad\Procedencias;
use Hefesto\Shared\Privacidad\ResultadoVerificacion;
use Hefesto\Shared\Privacidad\RutaDeEvidenciaInvalida;
use Hefesto\Shared\Privacidad\Solicitante;
use Hefesto\Shared\Privacidad\Solicitudes;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Hefesto\Shared\Tests\Privacidad\Fixtures\PersonaDePrueba;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;

/**
 * La validación vive en el módulo, no en el panel: cualquier entrada que llame
 * a registrar(), acoger() u otorgar() pasa por la misma puerta.
 */
beforeEach(function () {
    config(['privacidad.sistema' => 'clientes', 'privacidad.prefijo_evidencia' => null]);

    $persona = fn (string $documento) => PersonaDePrueba::create([
        'nombre' => 'Titular '.$documento,
        'documento' => $documento,
        'fecha_nacimiento' => now()->subYears(40)->toDateString(),
    ]);
    $this->uno = $persona('11.111.111-1');
    $this->dos = $persona('22.222.222-2');

    $this->verificado = new ResultadoVerificacion(true, 'cedula_presencial');

    // Lo que hace el panel al recibir por apoderado: registrar() con la ruta del documento ya subido.
    $this->porApoderado = fn (PersonaDePrueba $titular, string $ruta) => app(Solicitudes::class)->registrar(
        $titular, TipoDeSolicitud::Acceso, 'Pido una copia de los datos de mi mandante.', $this->verificado,
        Solicitante::Apoderado, $ruta,
    );

    $this->motivo = function (Closure $accion): ?string {
        try {
            $accion();

            return null;
        } catch (RutaDeEvidenciaInvalida $e) {
            return $e->motivo;
        }
    };
});

it('el alta deja el documento de acreditación marcado como de esa solicitud (camino del panel)', function () {
    // Nombre como el que genera Filament al subir: directorio + aleatorio.
    $ruta = 'acreditaciones/'.Str::random(40).'.pdf';

    $solicitud = ($this->porApoderado)($this->uno, $ruta);

    expect($solicitud->acreditacion_path)->toBe($ruta)
        ->and(Procedencias::perteneceA($solicitud, 'acreditacion_path'))->toBeTrue();
});

it('IDOR: otra solicitud no puede adjuntar el documento de una ya registrada', function () {
    $propia = ($this->porApoderado)($this->uno, 'acreditaciones/mandato-uno.pdf');

    expect(($this->motivo)(fn () => ($this->porApoderado)($this->dos, 'acreditaciones/mandato-uno.pdf')))
        ->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO)
        ->and(Solicitud::count())->toBe(1)
        ->and(Procedencias::perteneceA($propia->fresh(), 'acreditacion_path'))->toBeTrue();
});

it('IDOR entre inquilinos: otro sistema no puede adjuntar un documento ya marcado', function () {
    ($this->porApoderado)($this->uno, 'acreditaciones/mandato-uno.pdf');

    config(['privacidad.sistema' => 'otro']);

    expect(($this->motivo)(fn () => ($this->porApoderado)($this->dos, 'acreditaciones/mandato-uno.pdf')))
        ->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO)
        ->and(Solicitud::count())->toBe(1);
});

it('un documento que ya nombra una fila anterior a la marca tampoco se puede adjuntar', function () {
    $previa = app(Solicitudes::class)->registrar($this->dos, TipoDeSolicitud::Acceso, 'Pido mis datos.', $this->verificado);
    DB::table('privacidad_solicitudes')
        ->where('id', $previa->getKey())
        ->update(['acreditacion_path' => 'acreditaciones/previa.pdf']);

    expect(($this->motivo)(fn () => ($this->porApoderado)($this->uno, 'acreditaciones/previa.pdf')))
        ->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO)
        ->and(Solicitud::count())->toBe(1);
});

it('registrar() llamado por fuera del panel valida igual: forma y procedencia', function () {
    // Una importación o una API del adoptante llaman al módulo directo, sin formulario.
    $directo = fn (string $ruta) => app(Solicitudes::class)->registrar(
        $this->dos, TipoDeSolicitud::Acceso, 'Importado desde el sistema anterior.',
        new ResultadoVerificacion(true, 'importacion'), Solicitante::Titular, $ruta,
    );

    ($this->porApoderado)($this->uno, 'acreditaciones/mandato-uno.pdf');

    expect(($this->motivo)(fn () => $directo('../mandato-uno.pdf')))->toBe(RutaDeEvidenciaInvalida::SEGMENTO_RELATIVO)
        ->and(($this->motivo)(fn () => $directo('acreditaciones/mandato-uno.pdf')))->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO)
        ->and(Solicitud::count())->toBe(1);
});

it('acoger marca el documento de respuesta y rechaza uno ajeno sin sellar la solicitud', function () {
    ($this->porApoderado)($this->uno, 'acreditaciones/mandato-uno.pdf');
    $solicitud = app(Solicitudes::class)->registrar($this->dos, TipoDeSolicitud::Acceso, 'Pido mis datos.', $this->verificado);

    expect(($this->motivo)(fn () => app(Solicitudes::class)->acoger($solicitud->fresh(), 'Se entrega copia.', 'acreditaciones/mandato-uno.pdf')))
        ->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO)
        ->and(DB::table('privacidad_solicitudes')->where('id', $solicitud->getKey())->value('estado'))
        ->toBe(EstadoDeSolicitud::Recibida->value);

    app(Solicitudes::class)->acoger($solicitud->fresh(), 'Se entrega copia.', 'respuestas/sol-dos.pdf');

    expect(Procedencias::perteneceA($solicitud->fresh(), 'respuesta_path'))->toBeTrue();
});

it('otorgar marca evidencia y acreditación, y no acepta el mismo documento para las dos', function () {
    $finalidad = Finalidad::create([
        'sistema' => 'clientes', 'codigo' => 'difusion', 'nombre' => 'Difusión',
        'base_licitud' => BaseLicitud::Consentimiento, 'es_accesoria' => true,
    ]);

    $consentimiento = app(Consentimientos::class)->otorgar($this->uno, $finalidad, MedioDeConsentimiento::FirmaPapel, [
        'otorgado_por' => Solicitante::Apoderado,
        'evidencia_path' => 'consentimientos/uno.pdf',
        'acreditacion_path' => 'acreditaciones/poder-uno.pdf',
    ]);

    expect(Procedencias::perteneceA($consentimiento, 'evidencia_path'))->toBeTrue()
        ->and(Procedencias::perteneceA($consentimiento, 'acreditacion_path'))->toBeTrue();

    expect(($this->motivo)(fn () => app(Consentimientos::class)->otorgar($this->dos, $finalidad, MedioDeConsentimiento::FirmaPapel, [
        'otorgado_por' => Solicitante::Apoderado,
        'evidencia_path' => 'consentimientos/dos.pdf',
        'acreditacion_path' => 'consentimientos/dos.pdf',
    ])))->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO)
        ->and(Consentimiento::count())->toBe(1);
});

it('otorgar rechaza una finalidad de otro sistema, sin crear fila ni marca', function () {
    $ajena = Finalidad::create([
        'sistema' => 'otro', 'codigo' => 'difusion', 'nombre' => 'Difusión',
        'base_licitud' => BaseLicitud::Consentimiento, 'es_accesoria' => true,
    ]);

    expect(fn () => app(Consentimientos::class)->otorgar($this->uno, $ajena, MedioDeConsentimiento::FirmaPapel, [
        'evidencia_path' => 'consentimientos/uno.pdf',
    ]))->toThrow(FinalidadInvalida::class, 'otro sistema');

    expect(Consentimiento::count())->toBe(0)
        ->and(DB::table('privacidad_procedencias')->count())->toBe(0);
});

it('si el alta falla después de reclamar, el rollback deshace la marca y la ruta queda libre', function () {
    // Falla forzada en el paso que sigue a reclamar() dentro de la misma transacción: la bitácora.
    $fallar = true;
    EntradaBitacora::creating(function (EntradaBitacora $entrada) use (&$fallar): void {
        if ($fallar && in_array($entrada->evento, ['solicitud.registrada', 'solicitud.acogida', 'consentimiento.otorgado'], true)) {
            throw new RuntimeException('falla forzada después de reclamar');
        }
    });

    // registrar()
    expect(fn () => ($this->porApoderado)($this->uno, 'acreditaciones/subido.pdf'))
        ->toThrow(RuntimeException::class, 'falla forzada');
    expect(Solicitud::count())->toBe(0)
        ->and(DB::table('privacidad_procedencias')->count())->toBe(0)
        ->and(Procedencias::estaLibre('acreditaciones/subido.pdf'))->toBeTrue();

    // acoger()
    $fallar = false;
    $solicitud = app(Solicitudes::class)->registrar($this->dos, TipoDeSolicitud::Acceso, 'Pido mis datos.', $this->verificado);
    $fallar = true;
    expect(fn () => app(Solicitudes::class)->acoger($solicitud->fresh(), 'Se entrega copia.', 'respuestas/subida.pdf'))
        ->toThrow(RuntimeException::class, 'falla forzada');
    expect(DB::table('privacidad_procedencias')->count())->toBe(0)
        ->and(Procedencias::estaLibre('respuestas/subida.pdf'))->toBeTrue();

    // otorgar()
    $finalidad = Finalidad::create([
        'sistema' => 'clientes', 'codigo' => 'difusion', 'nombre' => 'Difusión',
        'base_licitud' => BaseLicitud::Consentimiento, 'es_accesoria' => true,
    ]);
    expect(fn () => app(Consentimientos::class)->otorgar($this->uno, $finalidad, MedioDeConsentimiento::FirmaPapel, [
        'evidencia_path' => 'consentimientos/subido.pdf',
    ]))->toThrow(RuntimeException::class, 'falla forzada');
    expect(Consentimiento::count())->toBe(0)
        ->and(DB::table('privacidad_procedencias')->count())->toBe(0)
        ->and(Procedencias::estaLibre('consentimientos/subido.pdf'))->toBeTrue();

    // El reintento sin falla con la misma ruta pasa y la marca queda: el rollback no dejó nada a medias.
    $fallar = false;
    $reintento = ($this->porApoderado)($this->uno, 'acreditaciones/subido.pdf');

    expect(Procedencias::perteneceA($reintento, 'acreditacion_path'))->toBeTrue();
});
```

Agregar `use Hefesto\Shared\Privacidad\FinalidadInvalida;` y `use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;`
a los `use` de ese archivo. El caso del rollback usa un listener `creating` del modelo, como
`tests/Privacidad/PublicacionConcurrenteTest.php:23`; no se toca código de producción para forzar la falla.

Verificación (incluye los tests que ya pasan rutas al escribir: NNA, solicitante, grafo, supresión, y
`ConsentimientoTest`, que otorga sin `privacidad.sistema` declarado y tiene que seguir verde):

```
bash $S/verificar.sh acreditacion-procedencia 2 --rojo './vendor/bin/pest tests/Privacidad/ProcedenciaAlEscribirTest.php'
bash $S/verificar.sh acreditacion-procedencia 2 './vendor/bin/pest tests/Privacidad/ProcedenciaAlEscribirTest.php tests/Privacidad/NnaTest.php tests/Privacidad/NnaSolicitudTest.php tests/Privacidad/SolicitanteTest.php tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/SupresionArcopTest.php tests/Privacidad/ConsentimientoTest.php tests/Privacidad/SolicitudTest.php'
```

Rojo: `perteneceA` da `false` (nadie reclama), las altas ajenas no se rechazan y `otorgar()` con la finalidad de
`otro` crea el consentimiento (`Consentimiento::count()` = 1, no lanza `FinalidadInvalida`). En el caso del rollback,
las aserciones de «sin marca» pasan ya en rojo (todavía nadie reclama) y lo rojo es la última: `perteneceA` del
reintento da `false`. En verde, el caso prueba que la marca existe cuando el alta termina y desaparece cuando no.

Commit:
`git commit --only -- src/Privacidad/Solicitudes.php src/Privacidad/Consentimientos.php tests/Privacidad/ProcedenciaAlEscribirTest.php -m "security(privacidad): registrar, acoger y otorgar rechazan un documento ajeno, y otorgar una finalidad de otro sistema"`

## Tarea 3: el borrado exige la procedencia y libera la marca

Archivo: `src/Privacidad/Bitacora.php` (código que deja borrado-rutas).

1. `validarRuta()` pasa a `validarRuta(Filesystem $disco, string $ruta, string $tabla, string $columna, ?int $filaId,
   ?Model $dueno = null): string`. Dentro del mismo `try` que hoy llama a `RutaDeEvidencia::resolverEn()`, después de
   resolver: si `$filaId !== null`, `Procedencias::exigir($tabla, $filaId, $columna, $ruta)`; si es `null` (ruta
   adicional, aún no guardada en su celda), `Procedencias::exigirLibre($ruta, $dueno, $dueno === null ? null : $columna)`.
   El `catch` no cambia: log con `donde` = `"{$tabla}.{$columna}"` y `motivo`, y la excepción se relanza con ese `donde`.
2. `exigirRutasValidas(Model $titular, array $adicionales = [], ?Model $duenoDeAdicionales = null)`: tercer parámetro
   opcional nuevo (los llamadores actuales no cambian). Por cada tabla/columna de `ARCHIVOS` trae `id` y la columna
   (`->get(['id', $columna])` en vez de `pluck`) y llama a `validarRuta(..., (int) $fila->id)`. Las de `$adicionales`
   (`"tabla.columna" => ruta`) separan la clave con `explode('.', $clave, 2)` y llaman con `$filaId = null` y
   `$dueno = $duenoDeAdicionales`. Con dueño, la reserva que esa misma fila hizo en un intento anterior no cuenta como
   ajena (la usa la Tarea 4). Docblock: decir para qué es el dueño.
3. `suprimirArchivos()`: mismo cambio (trae `id`, llama con `$filaId`). Si no hubo fallidos, antes del `return`:
   `Procedencias::liberar($tabla, $id)` por **cada fila del titular en esa tabla** (ids únicos), tenga o no rutas: así
   se libera también una reserva de respuesta que quedó atada a una supresión sin celda escrita. Va dentro de la
   transacción: si algo falla después, el rollback devuelve las marcas y el reintento las encuentra.

Test de aceptación nuevo, **copiar tal cual**: `tests/Privacidad/ProcedenciaAlBorrarTest.php` (disco local real, como
`tests/Privacidad/BitacoraRutasDeEvidenciaTest.php`).

```php
<?php

use Hefesto\Shared\Privacidad\Bitacora;
use Hefesto\Shared\Privacidad\Contratos\PropagaSupresion;
use Hefesto\Shared\Privacidad\Contratos\TitularDeDatos;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;
use Hefesto\Shared\Privacidad\ResultadoDePropagacion;
use Hefesto\Shared\Privacidad\ResultadoVerificacion;
use Hefesto\Shared\Privacidad\RutaDeEvidenciaInvalida;
use Hefesto\Shared\Privacidad\Solicitante;
use Hefesto\Shared\Privacidad\Solicitudes;
use Hefesto\Shared\Privacidad\Supresiones;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Hefesto\Shared\Tests\Privacidad\Fixtures\PersonaDePrueba;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Str;

/**
 * El IDOR del lado que destruye: una fila que nombra el documento de otra no
 * puede borrarlo, aunque la ruta tenga forma válida y esté dentro del disco.
 */
beforeEach(function () {
    $this->base = sys_get_temp_dir().'/privacidad-procedencia-'.Str::random(8);
    $this->raiz = $this->base.'/raiz';
    mkdir($this->raiz.'/acreditaciones', 0755, true);
    file_put_contents($this->raiz.'/acreditaciones/uno.pdf', 'mandato de uno');
    file_put_contents($this->raiz.'/acreditaciones/dos.pdf', 'mandato de dos');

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

    $persona = fn (string $documento) => PersonaDePrueba::create([
        'nombre' => 'Titular '.$documento,
        'documento' => $documento,
        'diagnostico' => 'dato sensible de salud',
        'fecha_nacimiento' => now()->subYears(40)->toDateString(),
    ]);
    $this->uno = $persona('11.111.111-1');
    $this->dos = $persona('22.222.222-2');

    $this->verificado = new ResultadoVerificacion(true, 'cedula_presencial');
    $porApoderado = fn (PersonaDePrueba $titular, string $ruta) => app(Solicitudes::class)->registrar(
        $titular, TipoDeSolicitud::Acceso, 'Pido los datos de mi mandante.', $this->verificado, Solicitante::Apoderado, $ruta,
    );

    $this->solUno = $porApoderado($this->uno, 'acreditaciones/uno.pdf');
    $this->solDos = $porApoderado($this->dos, 'acreditaciones/dos.pdf');

    $this->marcasDe = fn ($solicitud) => DB::table('privacidad_procedencias')
        ->where('tabla', 'privacidad_solicitudes')
        ->where('fila_id', $solicitud->getKey())
        ->count();
});

afterEach(function () {
    File::deleteDirectory($this->base);
});

it('IDOR al suprimir: una fila que apunta al documento de otra solicitud no lo borra', function () {
    DB::table('privacidad_solicitudes')
        ->where('id', $this->solDos->getKey())
        ->update(['acreditacion_path' => 'acreditaciones/uno.pdf']);

    $capturada = null;

    try {
        app(Bitacora::class)->desvincular($this->dos);
    } catch (RutaDeEvidenciaInvalida $e) {
        $capturada = $e;
    }

    expect($capturada?->motivo)->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO)
        ->and($capturada?->donde)->toBe('privacidad_solicitudes.acreditacion_path')
        ->and(file_exists($this->raiz.'/acreditaciones/uno.pdf'))->toBeTrue()
        ->and(file_exists($this->raiz.'/acreditaciones/dos.pdf'))->toBeTrue()
        ->and(DB::table('privacidad_solicitudes')->where('id', $this->solDos->getKey())->value('titular_id'))
        ->toEqual($this->dos->getKey());
});

it('una fila que pasó a otro sistema no borra el documento que se marcó para el suyo', function () {
    DB::table('privacidad_solicitudes')->where('id', $this->solUno->getKey())->update(['sistema' => 'otro']);

    $capturada = null;

    try {
        app(Bitacora::class)->desvincular($this->uno);
    } catch (RutaDeEvidenciaInvalida $e) {
        $capturada = $e;
    }

    expect($capturada?->motivo)->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO)
        ->and(file_exists($this->raiz.'/acreditaciones/uno.pdf'))->toBeTrue()
        ->and(($this->marcasDe)($this->solUno))->toBe(1);
});

it('la configuración del proceso que borra no decide: una fila propia se borra aunque corra otro sistema', function () {
    config(['privacidad.sistema' => 'otro']);

    app(Bitacora::class)->desvincular($this->uno);

    expect(file_exists($this->raiz.'/acreditaciones/uno.pdf'))->toBeFalse()
        ->and(($this->marcasDe)($this->solUno))->toBe(0);
});

it('una fila sin marca no se borra hasta sellarla, y lo deja en el log sin la ruta', function () {
    Log::spy();
    DB::table('privacidad_procedencias')->delete();

    expect(fn () => app(Bitacora::class)->desvincular($this->uno))->toThrow(RutaDeEvidenciaInvalida::class);

    expect(file_exists($this->raiz.'/acreditaciones/uno.pdf'))->toBeTrue();

    Log::shouldHaveReceived('warning')->once()->with('privacidad.ruta_de_evidencia_invalida', [
        'donde' => 'privacidad_solicitudes.acreditacion_path',
        'motivo' => RutaDeEvidenciaInvalida::SIN_PROCEDENCIA,
    ]);
});

it('el borrado legítimo borra el documento propio y libera solo su marca', function () {
    $barrido = app(Bitacora::class)->desvincular($this->uno);

    expect(file_exists($this->raiz.'/acreditaciones/uno.pdf'))->toBeFalse()
        ->and($barrido->archivosSuprimidos)->toBe(1)
        ->and(($this->marcasDe)($this->solUno))->toBe(0)
        ->and(($this->marcasDe)($this->solDos))->toBe(1)
        ->and(file_exists($this->raiz.'/acreditaciones/dos.pdf'))->toBeTrue();
});

it('supresión ARCOP: una respuesta que ya pertenece a otra solicitud se rechaza antes de propagar', function () {
    $supresion = app(Solicitudes::class)->registrar(
        $this->dos, TipoDeSolicitud::Supresion, 'Quiero que borren mis datos.', $this->verificado,
    );

    expect(fn () => app(Supresiones::class)->aplicar($supresion, 'Se acoge.', 'acreditaciones/uno.pdf'))
        ->toThrow(RutaDeEvidenciaInvalida::class);

    expect($this->maestro->documentos)->toBe([])
        ->and(DB::table('privacidad_solicitudes')->where('id', $supresion->getKey())->value('estado'))
        ->toBe(EstadoDeSolicitud::EnTramite->value)
        ->and(EntradaBitacora::where('evento', 'supresion.fallida')->sole()->datos['causa'])
        ->toBe(RutaDeEvidenciaInvalida::class)
        ->and(file_exists($this->raiz.'/acreditaciones/uno.pdf'))->toBeTrue()
        ->and(file_exists($this->raiz.'/acreditaciones/dos.pdf'))->toBeTrue();
});
```

Este último caso entra por la llamada que borrado-rutas ya dejó al inicio del `try` (sin dueño todavía): con la
procedencia en `validarRuta`, la ruta ajena se rechaza antes de `propagar()`. La reserva y la carrera son la Tarea 4.

Verificación:

```
bash $S/verificar.sh acreditacion-procedencia 3 --rojo './vendor/bin/pest tests/Privacidad/ProcedenciaAlBorrarTest.php'
bash $S/verificar.sh acreditacion-procedencia 3 './vendor/bin/pest tests/Privacidad/ProcedenciaAlBorrarTest.php tests/Privacidad/BitacoraDesvincularTest.php tests/Privacidad/BitacoraRutasDeEvidenciaTest.php tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/SupresionArcopTest.php tests/Privacidad/PropagacionDeSupresionTest.php'
```

Rojo esperado: el IDOR, la fila que pasó a otro sistema y la fila sin marca **borran `uno.pdf`** (la forma es válida y
está dentro del disco). El de la configuración de otro sistema y el legítimo borran pero **no liberan la marca**. El de
la supresión rechaza recién en el `reclamar()` de `acoger()` (Tarea 2), después de propagar: `documentos` no está vacío.

Commit:
`git commit --only -- src/Privacidad/Bitacora.php tests/Privacidad/ProcedenciaAlBorrarTest.php -m "security(privacidad): desvincular solo borra el documento marcado para esa fila y sistema, y libera la marca"`

## Tarea 4: la supresión reserva la ruta de respuesta antes de propagar

Archivos: `src/Privacidad/Procedencias.php` (`reservar()`), `src/Privacidad/Supresiones.php` (solo lo que sigue).

- `Procedencias::reservar()` según las reglas de la sección Diseño.
- `Supresiones::suprimirTodo()`, dentro del `try` y **antes** de `$this->maestro->propagar(...)`: a la llamada
  `$this->bitacora->exigirRutasValidas($titular, [...])` que dejó borrado-rutas se le agrega `$solicitud` como tercer
  argumento, y en la línea siguiente `Procedencias::reservar($solicitud, 'respuesta_path', $respuestaPath);`. Un
  comentario de dos líneas: por qué la reserva va antes de propagar (la propagación es irreversible y el índice único es
  lo único que gana una carrera). Nada más de `Supresiones.php` cambia; `cesarLoQueProcede()` no propaga y su
  `acogerParcialmente()` ya reclama dentro de su transacción (Tarea 2).

Test de aceptación nuevo, **copiar tal cual**: `tests/Privacidad/ReservaDeRespuestaTest.php`.

```php
<?php

use Hefesto\Shared\Privacidad\Contratos\PropagaSupresion;
use Hefesto\Shared\Privacidad\Contratos\TitularDeDatos;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\Procedencias;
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
 * La propagación al maestro no se deshace. Por eso la ruta de respuesta queda
 * reservada para esta solicitud ANTES de propagar: si otra fila la gana, se
 * pierde la carrera sin haber tocado el registro central.
 */
beforeEach(function () {
    $this->base = sys_get_temp_dir().'/privacidad-reserva-'.Str::random(8);
    mkdir($this->base.'/raiz/respuestas', 0755, true);

    config([
        'privacidad.sistema' => 'clientes',
        'filesystems.disks.evidencia_de_prueba' => ['driver' => 'local', 'root' => $this->base.'/raiz', 'throw' => false],
        'privacidad.disco_evidencia' => 'evidencia_de_prueba',
        'privacidad.prefijo_evidencia' => null,
    ]);

    // Anota, en el instante de cada propagación, si la respuesta ya estaba reservada.
    $this->maestro = new class implements PropagaSupresion
    {
        /** @var list<bool> */
        public array $reservadaAlPropagar = [];

        public ?string $ruta = null;

        public bool $rechazar = false;

        public function propagar(TitularDeDatos $titular, string $documento): ResultadoDePropagacion
        {
            $this->reservadaAlPropagar[] = $this->ruta !== null && DB::table('privacidad_procedencias')
                ->where('ruta_sha256', hash('sha256', $this->ruta))
                ->exists();

            return $this->rechazar ? ResultadoDePropagacion::rechazada() : ResultadoDePropagacion::aceptada();
        }
    };
    app()->instance(PropagaSupresion::class, $this->maestro);

    $this->supresionDe = fn (string $documento) => app(Solicitudes::class)->registrar(
        PersonaDePrueba::create([
            'nombre' => 'Titular '.$documento,
            'documento' => $documento,
            'diagnostico' => 'dato sensible de salud',
            'fecha_nacimiento' => now()->subYears(40)->toDateString(),
        ]),
        TipoDeSolicitud::Supresion,
        'Quiero que borren mis datos.',
        new ResultadoVerificacion(true, 'cedula_presencial'),
    );

    $this->motivo = function (Closure $accion): ?string {
        try {
            $accion();

            return null;
        } catch (RutaDeEvidenciaInvalida $e) {
            return $e->motivo;
        }
    };
});

afterEach(function () {
    File::deleteDirectory($this->base);
});

it('la respuesta queda reservada antes de que el maestro reciba la propagación', function () {
    $this->maestro->ruta = 'respuestas/sup-uno.pdf';
    $supresion = ($this->supresionDe)('11.111.111-1');

    app(Supresiones::class)->aplicar($supresion, 'Se acoge.', 'respuestas/sup-uno.pdf');

    expect($this->maestro->reservadaAlPropagar)->toBe([true])
        ->and(DB::table('privacidad_solicitudes')->where('id', $supresion->getKey())->value('estado'))
        ->toBe(EstadoDeSolicitud::Acogida->value);
});

it('la carrera la pierde la segunda supresión, sin propagar', function () {
    $primera = ($this->supresionDe)('11.111.111-1');
    $segunda = ($this->supresionDe)('22.222.222-2');

    // La primera reservó y su supresión sigue en curso (el maestro todavía no responde).
    Procedencias::reservar($primera, 'respuesta_path', 'respuestas/compartida.pdf');

    expect(fn () => app(Supresiones::class)->aplicar($segunda, 'Se acoge.', 'respuestas/compartida.pdf'))
        ->toThrow(RutaDeEvidenciaInvalida::class);

    expect($this->maestro->reservadaAlPropagar)->toBe([])
        ->and(DB::table('privacidad_solicitudes')->where('id', $segunda->getKey())->value('estado'))
        ->toBe(EstadoDeSolicitud::EnTramite->value);
});

it('el índice único decide la carrera aunque la comprobación previa no la vea', function () {
    $primera = ($this->supresionDe)('11.111.111-1');
    $segunda = ($this->supresionDe)('22.222.222-2');

    // Como si otra conexión hubiera insertado entre la comprobación y el insert de esta.
    DB::table('privacidad_procedencias')->insert([
        'sistema' => 'clientes', 'tabla' => 'privacidad_solicitudes', 'fila_id' => $primera->getKey(),
        'columna' => 'respuesta_path', 'ruta_sha256' => hash('sha256', 'respuestas/x.pdf'), 'created_at' => now(),
    ]);

    expect(($this->motivo)(fn () => Procedencias::reservar($segunda, 'respuesta_path', 'respuestas/x.pdf')))
        ->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO)
        ->and(DB::table('privacidad_procedencias')->count())->toBe(1);
});

it('si el maestro rechaza, la reserva sigue siendo de esa solicitud y el reintento pasa', function () {
    $this->maestro->ruta = 'respuestas/sup-uno.pdf';
    $this->maestro->rechazar = true;
    $supresion = ($this->supresionDe)('11.111.111-1');

    try {
        app(Supresiones::class)->aplicar($supresion, 'Se acoge.', 'respuestas/sup-uno.pdf');
    } catch (Throwable) {
        // El rechazo del maestro deja la solicitud en trámite; acá solo importa la reserva.
    }

    $marca = DB::table('privacidad_procedencias')->sole();

    expect((int) $marca->fila_id)->toBe((int) $supresion->getKey())
        ->and($marca->columna)->toBe('respuesta_path');

    // Reintento de la MISMA solicitud: su propia reserva no cuenta como ajena.
    expect(($this->motivo)(fn () => Procedencias::reservar($supresion->fresh(), 'respuesta_path', 'respuestas/sup-uno.pdf')))
        ->toBeNull();
});

it('reservar otra ruta reemplaza la reserva vieja mientras la celda está vacía, y no después de sellada', function () {
    $supresion = ($this->supresionDe)('11.111.111-1');

    Procedencias::reservar($supresion, 'respuesta_path', 'respuestas/v1.pdf');
    Procedencias::reservar($supresion, 'respuesta_path', 'respuestas/v2.pdf');

    expect(DB::table('privacidad_procedencias')->pluck('ruta_sha256')->all())
        ->toBe([hash('sha256', 'respuestas/v2.pdf')])
        ->and(Procedencias::estaLibre('respuestas/v1.pdf'))->toBeTrue();

    DB::table('privacidad_solicitudes')->where('id', $supresion->getKey())->update(['respuesta_path' => 'respuestas/v2.pdf']);

    expect(($this->motivo)(fn () => Procedencias::reservar($supresion->fresh(), 'respuesta_path', 'respuestas/v3.pdf')))
        ->toBe(RutaDeEvidenciaInvalida::DOCUMENTO_AJENO);
});
```

Si `ResultadoDePropagacion::rechazada()` no deja la solicitud como supone el cuarto caso (lo atrapa con `Throwable` a
propósito: el test solo afirma la reserva), el constructor no cambia el test; si aun así no puede pasar, `bloqueo.md`.

Verificación:

```
bash $S/verificar.sh acreditacion-procedencia 4 --rojo './vendor/bin/pest tests/Privacidad/ReservaDeRespuestaTest.php'
bash $S/verificar.sh acreditacion-procedencia 4 './vendor/bin/pest tests/Privacidad/ReservaDeRespuestaTest.php tests/Privacidad/ProcedenciasTest.php tests/Privacidad/SupresionArcopTest.php tests/Privacidad/SupresionRutasDeEvidenciaTest.php tests/Privacidad/PropagacionDeSupresionTest.php'
```

Rojo: `reservar()` no existe, así que fallan todos los casos que lo llaman, y el primero da `[false]` porque la marca
la escribe recién `acoger()`, después de propagar. Ese primer caso es el que prueba el orden: tiene que quedar rojo
aunque el constructor deje un `reservar()` vacío. El de la carrera ya rechaza antes de propagar gracias a la Tarea 3;
acá cubre que la reserva de otra solicitud gane.

Commit:
`git commit --only -- src/Privacidad/Procedencias.php src/Privacidad/Supresiones.php tests/Privacidad/ReservaDeRespuestaTest.php -m "security(privacidad): la supresión reserva la ruta de respuesta antes de propagar al maestro"`

## Tarea 5: `privacidad:sellar-procedencias` (paso obligatorio de adopción)

Archivos: `src/Privacidad/Console/SellarProcedenciasCommand.php` (nuevo, modelo `CifrarTextoLibreCommand.php`:
simulación por omisión y `--ejecutar`) y `src/HefestoSharedServiceProvider.php`. En el provider, **solo** agregar
`SellarProcedenciasCommand::class` al arreglo de `$this->commands([...])` (`:118-126` en la base) y su `use`. El carril
hermano también toca ese archivo; el conflicto lo resuelve el orquestador en el rebase.

- Firma: `privacidad:sellar-procedencias {--ejecutar : Crea las marcas de verdad}`.
- Recorre las celdas no vacías de `Procedencias::COLUMNAS` **del sistema actual** que no tienen marca para su tripleta.
  «Del sistema actual» se decide con la misma fuente que marca y exige: `Procedencias::sistemaDe(tabla, id)` igual a
  `config('privacidad.sistema')` (en SQL, el mismo criterio: `privacidad_solicitudes.sistema`, o
  `privacidad_finalidades.sistema` vía `finalidad_id` para consentimientos; no inventar otro). Las filas de otros
  sistemas no se tocan ni se cuentan: las sella su propio sistema. Con `privacidad.sistema` sin declarar, el comando
  sale con 1 y el mensaje `PRIVACIDAD_SISTEMA no está definido: no se puede saber qué filas son de este sistema.`, sin
  sellar nada.
- Cada celda cae en una de tres categorías:
  - **ruta inválida**: `RutaDeEvidencia::validar()` falla;
  - **nombrada por más de una fila**: la misma ruta aparece en otra celda de cualquier fila y cualquier sistema, o ya la
    marcó otra tripleta;
  - **sellable**: todo lo demás.
- Con `--ejecutar`, sella las sellables con `Procedencias::reclamar()`, una transacción por celda.
- Salida, sin rutas ni datos de titulares, exactamente estas líneas:
  - `Documentos sin marca de procedencia: {total}`
  - `Se sellarían: {n}` (simulación) o `Sellados: {n}` (`--ejecutar`)
  - si hay no sellables: `No se pueden sellar: {m} (ruta inválida: {a}, nombrado por más de una fila: {b}). Sus titulares no se pueden suprimir hasta corregirlos a mano.`
- Código de salida: 1 si `m > 0`; 0 si no.

Test de aceptación nuevo, **copiar tal cual**: `tests/Privacidad/SellarProcedenciasTest.php`.

```php
<?php

use Hefesto\Shared\Privacidad\BaseLicitud;
use Hefesto\Shared\Privacidad\Consentimientos;
use Hefesto\Shared\Privacidad\MedioDeConsentimiento;
use Hefesto\Shared\Privacidad\Modelos\Finalidad;
use Hefesto\Shared\Privacidad\Procedencias;
use Hefesto\Shared\Privacidad\ResultadoVerificacion;
use Hefesto\Shared\Privacidad\Solicitante;
use Hefesto\Shared\Privacidad\Solicitudes;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Hefesto\Shared\Tests\Privacidad\Fixtures\PersonaDePrueba;
use Illuminate\Support\Facades\DB;

/**
 * Las filas anteriores a la migración no tienen marca, y sin marca el borrado
 * se niega. Este comando sella lo que se puede sellar sin adivinar y deja a la
 * vista, sin rutas, lo que alguien tiene que corregir a mano.
 */
beforeEach(function () {
    config(['privacidad.sistema' => 'clientes', 'privacidad.prefijo_evidencia' => null]);

    $verificado = new ResultadoVerificacion(true, 'cedula_presencial');
    $persona = fn (string $documento) => PersonaDePrueba::create([
        'nombre' => 'Titular '.$documento,
        'documento' => $documento,
        'fecha_nacimiento' => now()->subYears(40)->toDateString(),
    ]);
    $porApoderado = fn (PersonaDePrueba $titular, string $ruta) => app(Solicitudes::class)->registrar(
        $titular, TipoDeSolicitud::Acceso, 'Pido los datos de mi mandante.', $verificado, Solicitante::Apoderado, $ruta,
    );
    $repuntar = fn ($solicitud, string $ruta) => DB::table('privacidad_solicitudes')
        ->where('id', $solicitud->getKey())
        ->update(['acreditacion_path' => $ruta]);

    $a = $persona('11.111.111-1');
    $this->solA = $porApoderado($a, 'acreditaciones/a.pdf');
    $this->consentimientoA = app(Consentimientos::class)->otorgar(
        $a,
        Finalidad::create([
            'sistema' => 'clientes', 'codigo' => 'difusion', 'nombre' => 'Difusión',
            'base_licitud' => BaseLicitud::Consentimiento, 'es_accesoria' => true,
        ]),
        MedioDeConsentimiento::FirmaPapel,
        ['evidencia_path' => 'consentimientos/a.pdf'],
    );

    // Dos filas que nombran el mismo documento: nadie puede decidir de quién es.
    $this->solB = $porApoderado($persona('22.222.222-2'), 'acreditaciones/b.pdf');
    $this->solC = $porApoderado($persona('33.333.333-3'), 'acreditaciones/c2.pdf');
    $repuntar($this->solB, 'acreditaciones/c.pdf');
    $repuntar($this->solC, 'acreditaciones/c.pdf');

    // Una ruta que no pasa la forma.
    $this->solD = $porApoderado($persona('44.444.444-4'), 'acreditaciones/d.pdf');
    $repuntar($this->solD, '/etc/passwd');

    // Otro sistema en la misma base: no es asunto de este.
    config(['privacidad.sistema' => 'otro']);
    $this->solE = $porApoderado($persona('55.555.555-5'), 'acreditaciones/e.pdf');
    config(['privacidad.sistema' => 'clientes']);

    $this->repuntar = $repuntar;

    // Como quedan las filas de antes de la migración.
    DB::table('privacidad_procedencias')->delete();
});

it('en simulación cuenta y no sella nada', function () {
    $this->artisan('privacidad:sellar-procedencias')
        ->expectsOutputToContain('Documentos sin marca de procedencia: 5')
        ->expectsOutputToContain('Se sellarían: 2')
        ->expectsOutputToContain('No se pueden sellar: 3 (ruta inválida: 1, nombrado por más de una fila: 2)')
        ->doesntExpectOutputToContain('acreditaciones/')
        ->assertExitCode(1);

    expect(DB::table('privacidad_procedencias')->count())->toBe(0);
});

it('con --ejecutar sella solo lo inequívoco del sistema propio', function () {
    $this->artisan('privacidad:sellar-procedencias', ['--ejecutar' => true])
        ->expectsOutputToContain('Sellados: 2')
        ->assertExitCode(1);

    expect(Procedencias::perteneceA($this->solA->fresh(), 'acreditacion_path'))->toBeTrue()
        ->and(Procedencias::perteneceA($this->consentimientoA->fresh(), 'evidencia_path'))->toBeTrue()
        ->and(Procedencias::perteneceA($this->solB->fresh(), 'acreditacion_path'))->toBeFalse()
        ->and(Procedencias::perteneceA($this->solC->fresh(), 'acreditacion_path'))->toBeFalse()
        ->and(Procedencias::perteneceA($this->solD->fresh(), 'acreditacion_path'))->toBeFalse()
        ->and(DB::table('privacidad_procedencias')->count())->toBe(2);

    // Una segunda corrida solo ve lo que falta corregir.
    $this->artisan('privacidad:sellar-procedencias', ['--ejecutar' => true])
        ->expectsOutputToContain('Documentos sin marca de procedencia: 3')
        ->expectsOutputToContain('Sellados: 0')
        ->assertExitCode(1);
});

it('corregidas las filas, sella todo y termina en 0', function () {
    ($this->repuntar)($this->solB, 'acreditaciones/b.pdf');
    ($this->repuntar)($this->solC, 'acreditaciones/c2.pdf');
    ($this->repuntar)($this->solD, 'acreditaciones/d.pdf');

    $this->artisan('privacidad:sellar-procedencias', ['--ejecutar' => true])
        ->expectsOutputToContain('Sellados: 5')
        ->doesntExpectOutputToContain('No se pueden sellar')
        ->assertExitCode(0);

    // La fila del otro sistema sigue sin marca: la sella su sistema.
    expect(DB::table('privacidad_procedencias')->count())->toBe(5)
        ->and(Procedencias::estaLibre('acreditaciones/e.pdf'))->toBeFalse();
});
```

Verificación:

```
bash $S/verificar.sh acreditacion-procedencia 5 --rojo './vendor/bin/pest tests/Privacidad/SellarProcedenciasTest.php'
bash $S/verificar.sh acreditacion-procedencia 5 './vendor/bin/pest tests/Privacidad/SellarProcedenciasTest.php tests/Privacidad/DiagnosticoAdopcionTest.php'
```

Commit:
`git commit --only -- src/Privacidad/Console/SellarProcedenciasCommand.php src/HefestoSharedServiceProvider.php tests/Privacidad/SellarProcedenciasTest.php -m "feat(privacidad): privacidad:sellar-procedencias marca las filas existentes y deja a la vista las que hay que corregir"`

## Tarea 6: CHANGELOG y documentación del módulo

**`docs/privacidad/modulo.md`**: sección nueva `## Procedencia de los documentos (paso obligatorio de adopción)`,
inmediatamente antes de `## Límites declarados (leer antes de adoptar)`, con este texto **tal cual**:

```markdown
## Procedencia de los documentos (paso obligatorio de adopción)

Cada documento de privacidad (`respuesta_path` y `acreditacion_path` de solicitudes; `evidencia_path` y
`acreditacion_path` de consentimientos) pertenece a una sola fila, columna y sistema. Lo registra la tabla
`privacidad_procedencias`, que escriben `Solicitudes`, `Consentimientos` y `Supresiones`, y lo exige
`Bitacora::desvincular()` antes de borrar un archivo. El sistema de una fila es su columna `sistema` en solicitudes, y
el sistema de su finalidad en consentimientos.

**Dato seudonimizado, no anónimo.** La tabla no guarda la ruta sino su `sha256`. Ese hash es determinista y sin sal: una
ruta que contiene un RUT se recupera probando RUT. Para la Ley 21.719 es seudonimización, no anonimización, y la
tabla va en el inventario de datos (RAT) del sistema como dato personal seudonimizado, con la misma conservación que
la fila a la que apunta. Se borra con la fila al suprimir o al aplicar la retención.

**Hash de la ruta, no del contenido.** `ruta_sha256` identifica el nombre del archivo, no lo que contiene. Dos rutas
distintas que guardan el mismo archivo son dos procedencias, y la marca no prueba nada sobre el contenido: no
acredita integridad ni detecta que el archivo se reemplazó bajo el mismo nombre.

**Un alta que falla no deja marca.** `registrar()`, `acoger()`, `acogerParcialmente()` y `otorgar()` marcan dentro de
la misma transacción que crea la fila: si el alta falla, la ruta queda libre y el panel puede borrar el archivo
subido. La única marca que se confirma antes es la reserva de la respuesta de una supresión, que tiene que existir
antes de propagar al maestro.

Después de `migrate`, correr `php artisan privacidad:sellar-procedencias` y luego con `--ejecutar`. Hasta sellarlas,
las filas anteriores no se pueden suprimir.
```

**`CHANGELOG.md`**: bajo `## [Sin publicar]`, sin tocar otras secciones ni la línea de versión, agregar **tal cual**:

```markdown
### Seguridad

- **Procedencia de los documentos** (`Privacidad\Procedencias`, tabla `privacidad_procedencias`). Cada documento de
  `respuesta_path`, `acreditacion_path` (solicitudes y consentimientos) y `evidencia_path` queda atado a una sola fila,
  columna y sistema. El sistema es el de la fila: la columna `sistema` en solicitudes, el de su finalidad en
  consentimientos. `Solicitudes::registrar()`, `acoger()`, `acogerParcialmente()` y
  `Consentimientos::otorgar()` rechazan, con `RutaDeEvidenciaInvalida` motivo `documento_ajeno`, un documento que ya
  pertenece a otra fila, a otra columna o a otro sistema, venga del panel o de cualquier otra entrada. `desvincular()`
  solo borra el documento marcado para esa fila y sistema. Ante una marca ajena (`documento_ajeno`) o ausente
  (`sin_procedencia`) no borra nada y falla cerrado, igual que con una ruta inválida.
- `Supresiones::aplicar()` valida y **reserva** la ruta de respuesta antes de propagar al maestro: una ruta ajena, o
  ganada por otra solicitud en paralelo, se rechaza sin haber tocado el registro central.
- `Consentimientos::otorgar()` rechaza con `FinalidadInvalida` una finalidad de otro sistema (cuando
  `privacidad.sistema` está declarado).
- `Procedencias::perteneceA($fila, $columna)` y `Procedencias::estaLibre($ruta)` para que el panel compruebe la
  pertenencia antes de servir, descargar o suprimir.
- **Dato seudonimizado:** `privacidad_procedencias` guarda el `sha256` de la ruta, que es seudonimización y no
  anonimización (Ley 21.719). Declararla en el inventario de datos (RAT) del sistema; ver `docs/privacidad/modulo.md`.
- `ruta_sha256` es el hash de la **ruta**, no del contenido: dos rutas distintas con el mismo archivo son dos
  procedencias, y la marca no prueba nada sobre el contenido del archivo.
- Un alta que falla no deja marca (misma transacción): la ruta queda libre para borrar el archivo subido. Solo la
  reserva de respuesta de una supresión se confirma antes, porque tiene que existir antes de propagar.

### Cambiado (puede romper)

- **Migración nueva** `2026_12_02_000001_create_privacidad_procedencias_table`. Después de `migrate` es **obligatorio**
  correr `php artisan privacidad:sellar-procedencias` (simulación) y luego con `--ejecutar`. Hasta entonces, todo
  titular con documentos queda sin poder suprimirse: la retención lo salta y lo cuenta en `rutas_invalidas`, y la
  supresión ARCOP queda en trámite. Los documentos que el comando no puede sellar (ruta inválida o nombrada por más de
  una fila) se corrigen a mano.
- Un mismo archivo ya no puede servir para dos filas (por ejemplo, el mismo poder para un consentimiento y una
  solicitud): hay que guardar una copia por fila.
- Una fila escrita por fuera de los métodos del módulo (`Solicitud::create`, `DB::table`) no queda marcada y no se
  borra hasta sellarla.
- **Requiere versión menor**: 0.3.0 si sale junto con las rutas validadas, o la siguiente menor si sale después.
```

Verificación:

```
bash $S/verificar.sh acreditacion-procedencia 6 'grep -q "privacidad:sellar-procedencias" CHANGELOG.md && grep -q "Privacidad\\\\Procedencias" CHANGELOG.md && grep -q "Requiere versión menor" CHANGELOG.md && grep -q "seudonimización" CHANGELOG.md && grep -q "## Procedencia de los documentos" docs/privacidad/modulo.md && grep -q "no anonimización" docs/privacidad/modulo.md && grep -q "no del contenido" docs/privacidad/modulo.md && grep -q "no del contenido" CHANGELOG.md'
```

Commit:
`git commit --only -- CHANGELOG.md docs/privacidad/modulo.md -m "docs(privacidad): procedencia de documentos, dato seudonimizado y paso obligatorio de sellado"`

## Verificación final

Local, en el worktree, con `bash $S/verificar.sh acreditacion-procedencia final '<comando>'`, cada uno por separado y uno a la vez:

- `./vendor/bin/pest tests/Privacidad/ProcedenciasTest.php tests/Privacidad/ProcedenciaAlEscribirTest.php tests/Privacidad/ProcedenciaAlBorrarTest.php tests/Privacidad/ReservaDeRespuestaTest.php tests/Privacidad/SellarProcedenciasTest.php tests/Privacidad/RutaDeEvidenciaTest.php tests/Privacidad/BitacoraDesvincularTest.php tests/Privacidad/BitacoraRutasDeEvidenciaTest.php tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/SupresionArcopTest.php tests/Privacidad/SupresionRutasDeEvidenciaTest.php tests/Privacidad/PropagacionDeSupresionTest.php tests/Privacidad/NnaTest.php tests/Privacidad/NnaSolicitudTest.php tests/Privacidad/SolicitanteTest.php tests/Privacidad/ConsentimientoTest.php tests/Privacidad/SolicitudTest.php tests/Privacidad/DiagnosticoAdopcionTest.php` → salida 0 (Pest puntual sobre SQLite: los tests nuevos y los que el plan toca o lista
  como regresión; ningún test existente se modifica).
- `./vendor/bin/pint --test database/migrations/2026_12_02_000001_create_privacidad_procedencias_table.php src/Privacidad/Procedencias.php src/Privacidad/RutaDeEvidenciaInvalida.php src/Privacidad/Solicitudes.php src/Privacidad/Consentimientos.php src/Privacidad/Bitacora.php src/Privacidad/Supresiones.php src/Privacidad/Console/SellarProcedenciasCommand.php src/HefestoSharedServiceProvider.php tests/Privacidad/ProcedenciasTest.php tests/Privacidad/ProcedenciaAlEscribirTest.php tests/Privacidad/ProcedenciaAlBorrarTest.php tests/Privacidad/ReservaDeRespuestaTest.php tests/Privacidad/SellarProcedenciasTest.php` → salida 0 (si falla, `./vendor/bin/pint` sobre esas mismas rutas y commitear el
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

Solo el CI puede probar, en este plan: que la migración `2026_12_02_000001` y sus dos índices únicos se crean en
MariaDB y PostgreSQL, y que `reservar()` emite `SELECT … FOR UPDATE` contra un motor que bloquea de verdad (SQLite
ignora `lockForUpdate()`). Ni el CI prueba una carrera real entre dos conexiones: el caso «el índice único decide la
carrera» la simula con un insert previo y corre igual en SQLite.

Evidencia final (último punto). La corre el orquestador después de publicar el PR; **el constructor no publica ni la
corre**:

```
bash $S/verificar.sh acreditacion-procedencia final 'gh pr checks __PR__ -R buguenocesar92/hefesto-laravel-shared --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-laravel-shared --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-laravel-shared --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

`__PR__` (las tres apariciones) lo completa el orquestador con el número del PR. Es el comando compuesto de verde y
final de la coordinación (`~/Dev/reports/personal/dev64-herramientas/evidencia-remota.md`): espera los checks, exige
`headRefOid` = `HEAD` del worktree y que todos los checks queden en `pass` o `skipping` (ningún `fail` ni `cancelled`).
El `-q` y el `grep` van con comillas dobles para no romper las simples de `verificar.sh`. Antes de correrlo, el
HEAD tiene que estar empujado y los checks registrados: «no checks reported» justo tras el push no vale como resultado. La entrega no se aprueba hasta
que esta evidencia quede en verde.

## Reglas para el constructor

- Precondición primero (arriba). TDD por tarea: test del plan **tal cual** → rojo con `verificar.sh … --rojo` →
  cambio mínimo → verde → `git commit --only -- <rutas>`. Mensajes en español, Conventional Commits, **sin
  `Co-Authored-By` ni ninguna atribución a IA**.
- Solo `composer install` va por `~/bin/carga-segura <nombre> -- <comando>`. Los Pest puntuales y Pint por
  archivo se corren directo, con el texto exacto del plan. **Prohibido en local**: la suite completa de Pest,
  `tests/Privacidad` completo, `tools/pest-mariadb.sh`, `tools/pest-pgsql.sh`, PHPStan, docker y builds (eso es del
  CI). No exportar `CARGA_*` ni subir cupos.
- No editar este `plan.md`, `base.txt`, `cambiados.txt` ni la skill o sus scripts. No modificar los tests de
  aceptación; si uno es imposible, `bloqueo.md`.
- No tocar: `.env*`, `.githooks/`, `.github/`, `composer.json`, `phpstan.neon`, `tests/Pest.php`, `tests/TestCase.php`,
  migraciones existentes, `src/Privacidad/Supresiones.php` (salvo las dos líneas de la Tarea 4),
  `src/Privacidad/AplicarRetencion.php`,
  `src/Privacidad/RutaDeEvidencia.php`, `src/RutHelper.php`, `src/RutValido.php`, `src/Sso/SsoClaims.php`,
  `src/Privacidad/InmutabilidadEnBaseDeDatos.php`, ni ningún test existente. Del provider, solo la línea del comando y
  su `use`.
- No push, merge, rebase, cherry-pick, tag ni cambio de rama.
- Nunca registrar ni imprimir una ruta, un nombre de archivo ni datos de titulares (log, excepción, salida del comando).

## Fuera de alcance

- **Existencia del archivo al escribir.** dev-2c la comprueba en el panel. En shared obligaría a configurar el disco en
  todo alta con documento y rompe tests existentes que registran rutas sin archivo. La pertenencia no la necesita: una
  ruta reclamada que no existe no daña a nadie.
- Hash del **contenido** del archivo (integridad de la evidencia, detectar un reemplazo en el mismo nombre). Es otra
  garantía, con costo de lectura en S3.
- Directorio obligatorio por columna (el `acreditaciones/` de dev-2c). En shared manda `privacidad.prefijo_evidencia`.
- Que `privacidad:diagnostico` avise de filas sin marca, y el sellado automático en `migrate`. Leer el disco o
  adivinar dueños dentro de una migración no corresponde.
- Cambios en `hefesto-laravel-ui`: consumir `perteneceA`/`estaLibre` y atrapar `RutaDeEvidenciaInvalida` en
  `CreateSolicitud` es trabajo de su carril (ver diferencias de contrato en el informe del arquitecto).
- Filas de otros sistemas en la misma base: las sella su propio sistema.
- `otorgar()` con `privacidad.sistema` sin declarar no compara la finalidad (igual que hoy). Hacerlo obligatorio rompe
  `tests/Privacidad/ConsentimientoTest.php` y se decide aparte; el diagnóstico ya lo marca como error de adopción.
- Una reserva de respuesta de una supresión abandonada (nunca reintentada ni resuelta) bloquea esa ruta hasta que el
  titular se desvincule o la misma solicitud se reintente con otra ruta. Es fallo cerrado; no se agrega limpieza.
- Sal o HMAC para el hash de la ruta: subiría de seudonimización débil a fuerte, pero exige una clave nueva por sistema
  y su rotación. Se declara el dato como seudonimizado (Tarea 6) y se deja para otro plan.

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
