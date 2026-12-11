# Plan: formularios de inscripción sin feria, dinámicos y con reglas (comunas, ventana, cupo)

Objetivo (César, urgente, en producción antes del lunes 9-nov): poder publicar un formulario de inscripción
**sin tener la feria creada**, asignarlo después a cualquier feria, y configurar por formulario los campos
opcionales, preguntas adicionales, la regla de comunas, la ventana de apertura y un cupo máximo. La configuración
vale igual para formularios sin feria y para los espejos de ferias normales.

## Instrucciones al constructor

- Trabajas en un worktree NUEVO que nace de `feature/claude-api-integracion-20261106` **ya con el merge de
  forasteros** (`App\Ferias\ComunasChile`, `NormalizadorInscripcion::PROCEDENCIA_FORASTERO`,
  `MENSAJE_COMUNA_NO_PERMITIDA`, código `comuna_no_permitida`). Antes de la Tarea 1 comprueba
  `test -f app/Ferias/ComunasChile.php && grep -q MENSAJE_COMUNA_NO_PERMITIDA app/Ferias/NormalizadorInscripcion.php`;
  si falla, DETENTE y reporta: el plan no se construye sin forasteros.
- Al empezar: `/home/cesar/Dev/scripts/sesion tomar . "api-formulario-sin-feria"`; al terminar `sesion soltar .`.
- PHP 8.5, Laravel 13, `declare(strict_types=1);` en todo archivo nuevo. Sigue el estilo del repo: comentarios en
  español que explican el porqué, clases `final`, sin datos personales en registros ni en salidas de consola.
- Tests: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sinferia <rutas>`.
- PHPStan nivel 8 COMPLETO, en contenedor (mismo comando que el plan de forasteros):
  `imagen=$(docker inspect ferias-api-graneros-app-frankenphp --format "{{.Config.Image}}"); docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/var/www/html -v /home/cesar/Dev/muni/ferias-api-graneros/vendor:/var/www/html/vendor:ro -w /var/www/html --entrypoint php "$imagen" -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G`
- Pint: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sinferia --pint`.
- Cada verificación se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-formulario-sin-feria <N|final> [--rojo] '<cmd>'`.
  En cada tarea: primero el test en ROJO registrado con `--rojo`, después la implementación mínima y el VERDE.
- Commits: uno por tarea, `git commit --only -- <rutas>`, mensaje en español con el porqué, SIN atribución a IA.
- No toques `phpstan.neon`, `tests/Unit/Ferias/ComunasChileTest.php`, `tests/Feature/Ferias/InscripcionForasterosApiTest.php`
  ni la skill del arquitecto. Los tests de este plan se copian TAL CUAL; si uno parece mal, detente y repórtalo.
- Nombres de funciones y constantes globales de Pest son globales: usa exactamente los de este plan (no colisionan).

> **Nota del arquitecto jefe (6-nov):** las Rules del front exigen `hasOnly` sobre `inscripciones_publicas/{id}`
> (`app/firestore.rules` ~:1450) y el panel lo reescribe (`GestionFerias.jsx` ~:758, `Inscritos.jsx` ~:362 sin merge).
> Un espejo con `preguntas`/`camposOpcionales`/etc. que luego gestione el panel rompería abrir/cerrar o borraría la
> config. Por eso, hasta que el panel y las reglas se actualicen (slug `vp-panel-formularios`), el camino recomendado
> y documentado en `docs/FORMULARIO-SIN-FERIA.md` es **`ferias:formulario-vincular` (copia)**, NO crear la feria con
> el mismo ID. El documento debe decirlo con esa advertencia explícita.

## Diagnóstico

Líneas de la rama de integración; tras el merge de forasteros el controlador se desplaza unas líneas.

- `routes/ferias.php:102-105`: `POST /api/v1/inscripciones/{feriaId}` con `where('feriaId', '[A-Za-z0-9_-]{1,64}')`.
  Un ID de 20 `[A-Za-z0-9]` (`Str::random(20)`) cabe en la ruta sin cambios.
- `app/Http/Controllers/Ferias/InscripcionController.php:168`: exige espejo con `abierta === true`; `:186-203` lee
  `ferias/{feriaId}` y exige `activa === true` (sin documento ⇒ 403 `cerrada`). **Hoy no se comprueba tenant en la
  inscripción** (solo el catálogo filtra por tenant, `FirestoreRest.php:80-87`). No hay lógica de cupos en el
  controlador; lo único que depende de la feria es la agenda de pago (`NormalizadorInscripcion` usa
  `$feria['agendaPagos']` vía `AgendaPagos::seleccionar`).
- `InscripcionController.php:207-216`: `NormalizadorInscripcion::procesar($datos, $feria)`; forasteros pone
  `comuna_no_permitida` comparando el mensaje literal de Graneros. `:283`: el correo de doble opt-in ya usa
  `$espejo['nombre']` ⇒ funciona sin feria y nombra el formulario.
- `NormalizadorInscripcion` (forasteros): `edad` y `genero` son los únicos campos opcionales de la persona;
  `comunaOrigen` se resuelve con `ComunasChile::buscar()` y se rechaza con `ComunasChile::esGraneros()`
  (`ComunasChile.php:34` `CUT_GRANEROS = '06106'`, `:138`). No hay búsqueda pública por CUT (`porNombre` es privada).
- `app/Ferias/Firebase/FirestoreRest.php:1346-1408` `crearInscripcion`: commit atómico interno + `privado/contacto`
  con `exists:false`; `:1787` `commit()` genérico (rutas contra `COLECCIONES`, `:247-257`); `:2738` `esChoque` =
  `ALREADY_EXISTS|FAILED_PRECONDITION`; `:2681` `leerDocumento` devuelve `updateTime`; `:3024` `leerValor` convierte
  `timestampValue` a texto ⇒ **copiar decodificando pierde el tipo timestamp**: la vinculación debe copiar los
  `fields` crudos.
- `ConfirmacionController.php:97-103`: confirma leyendo `ferias/{f}/inscripciones/{i}`; no lee la feria. Tras una
  vinculación, el enlace del correo sigue apuntando al formulario de origen ⇒ hay que redirigir por `vinculadoA`.
- `app/Notifications/NotificacionConVoucher.php:371-383` `buscarFeria()` + `:245`: sin documento de feria las normas
  quedan incompletas ⇒ el correo «Inscripción recibida» (con PDF) se BLOQUEA y se marca `normas_incompletas`. En
  modo sin feria hay que mandarlo sin PDF. `DatosVoucher::desde` ya cae al `feriaId` como nombre si falta.
- `FirestoreRest.php:56-77` (y el doble `tests/Fakes/RepositorioFeriasEnMemoria.php:58-130`): el catálogo une
  `inscripciones_publicas` + `ferias` ⇒ un espejo sin feria YA aparece si tiene `nombre` y tenant. Proyección en
  `app/Ferias/ProyeccionFeriaPublica.php:49-80`.
- `PurgarSinConfirmar` recorre `feriasConEspejo()` (espejos) ⇒ purga también `ferias/{formId}/inscripciones` sin
  documento padre. `RecordatorioPrevio.php:348-363` salta ferias sin documento. No requieren cambios.
- `config/sitio.php:88` `sitio.ferias.url_formulario` (`FERIAS_URL_FORMULARIO`) y
  `resources/views/sitio/portada.blade.php:82` arman `{url}/inscripcion/{id}`: se reutiliza, no se crea config nueva.
- `config/ferias.php:29` `ferias.tenant_id` (`FERIAS_TENANT_ID`); `config/ferias.php:101-102` límite 5/10 min por IP.
- `App\Ferias\Panel\ReenvioDeCorreo::ESTADOS_CONFIRMADOS = ['pendiente', 'asignado']`.
- Implementaciones de `RepositorioFerias`: solo `FirestoreRest` y el doble en memoria.

### Decisiones

1. **Opcional desactivado ⇒ se IGNORA y no se guarda** (minimización, Ley 21.719); no 422.
2. **Configuración corrupta en el espejo ⇒ formulario cerrado** (403 `cerrada`, registro `configuracion`): falla cerrada.
3. **Ventana**: `abreEn`/`cierraEn` ISO-8601 con zona obligatoria; abierta si `abreEn <= ahora < cierraEn`.
   Fuera de ventana ⇒ 403 `cerrada` (mismo código que hoy; mensaje distinto). `abierta:false` manda siempre.
4. **Cupo atómico**: contador en `ferias/{feriaId}/contadores/inscripciones` (`total`), NO en el espejo (el panel
   reescribe el espejo y es de lectura pública). Se escribe en el MISMO `:commit` que la inscripción y su contacto,
   con precondición `updateTime` del contador leído (o `exists:false` si no existe): compare-and-set optimista; si
   otro escribió entre la lectura y el commit, Firestore rechaza TODO el commit (`FAILED_PRECONDITION`) y se relee
   (3 intentos con espera aleatoria 20–120 ms; luego 503). `increment` no sirve: no puede condicionar al máximo.
   El contador NO baja con la purga ni con anulaciones (documentado) y la vinculación no suma al destino.
5. **Vinculación**: marca primero el espejo origen `abierta:false, vinculadoA` (congela altas y redirige las
   confirmaciones al destino) y después copia; relanzar es idempotente (`YaCopiada`). Conflicto = mismo ID de
   documento con contenido distinto; no se pisa. No hay unicidad por RUT (política vigente del controlador).
6. **Catálogo**: SÍ muestra formularios sin feria abiertos, con `sinFeria: true`, para que la web municipal los
   liste (la portada ya enlaza `/inscripcion/{id}`). Expone `abreEn`, `cierraEn`, `cupoDisponible` (booleano, no el
   número), y la definición pública (`camposOpcionales`, `preguntas`, comunas) solo si el espejo la trae, para no
   cambiar las respuestas actuales. `abierta` del catálogo = interruptor Y ventana Y configuración válida.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, los cuatro tipos de pregunta se validan con un `match` de pocas
  líneas y sin variación externa; un Strategy por tipo añadiría clases sin reducir complejidad. Los comandos artisan
  ya son el Command del framework.

## Re-plan v2 (arquitecto jefe, 6-nov) — bloqueo de Http::fake aceptado

En `tests/Unit/Ferias/FirestoreRestFormularioTest.php`, los tests «actualizar un espejo que no existe devuelve false y
un error real lanza» y «si el destino ya tiene otra inscripción con ese ID es conflicto; si es la misma, ya copiada»
registran dos `Http::fake`/`fakeSequence` en el mismo test, y Laravel 13 los acumula (`Factory.php:351`). Se autoriza
**partir cada uno en dos `it(...)`** con exactamente las mismas aserciones repartidas (cada `it` con un solo fake).
Nada más cambia. Tareas 0-2 ya están commiteadas; continúa la Tarea 3 (hay trabajo sin commit en el árbol) y luego 4-6.

## Tarea 0 — Fusionar la rama de forasteros sobre la integración aprobada

- Worktree: `/home/cesar/Dev/muni/.worktrees/api-sinferia-20261106` (rama `feature/claude-api-formulario-sin-feria-20261106`,
  nace en `8c89dad`, integración aprobada por Claude).
- `git merge --no-ff feature/claude-api-forasteros-20261106` (rama local del mismo repo; contiene comunas, validación
  de comuna, `comuna_no_permitida`, procedencia fija "Otra Comuna", docblock de `UsuarioOperativo::puede()`).
- Resolución: se conserva TODO lo de la integración (limitadores con nombre, rutas del panel, Sanctum, defaults de
  producción, `ArranqueDeProduccion`, `test-aislado.sh --pint` con `--test`) y se suma lo de forasteros. En
  `InscripcionController`, `NormalizadorInscripcion`, `FirestoreRest` y tests: unión de comportamientos; ninguna
  aserción de la integración se debilita.
- Commit de merge: `merge: integra la inscripción solo para forasteros con comuna oficial`.
- Verificación: `verificar.sh api-formulario-sin-feria 0 'TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sinferia'` (suite completa) en verde; PHPStan completo y Pint (`test-aislado.sh sinferia --pint`) en verde.
- El contrato de comunas sigue siendo byte a byte igual al del front (`/home/cesar/Dev/muni/.worktrees/vp-form-forasteros-20261106/app/src/data/comunas-chile.json`).

## Tarea 1: configuración del formulario, validador y utilidades sin feria

Archivos:
- crear `app/Ferias/ConfiguracionFormulario.php`
- crear `app/Ferias/FormularioSinFeria.php`
- modificar `app/Ferias/ComunasChile.php` (solo añadir `porCut`)
- crear `tests/Unit/Ferias/ConfiguracionFormularioTest.php`
- crear `tests/Unit/Ferias/FormularioSinFeriaTest.php`

Firmas:

```php
namespace App\Ferias;

final readonly class ConfiguracionFormulario
{
    public const CAMPOS_OPCIONALES = ['edad', 'genero'];
    public const CLAVES = ['camposOpcionales', 'preguntas', 'comunasPermitidas', 'comunasExcluidas', 'abreEn', 'cierraEn', 'maxInscripciones'];
    public const MAX_PREGUNTAS = 8;
    public const TIPOS = ['texto', 'numero', 'seleccion', 'sino'];
    public const PATRON_ID_PREGUNTA = '/^[a-z][a-z0-9_]{1,31}$/';
    public const LISTA_NEGRA = ['rut', 'run', 'direccion', 'domicilio', 'salud', 'enfermedad', 'discapacidad', 'religion', 'etnia', 'sexual', 'password', 'clave', 'tarjeta', 'cuenta'];
    public const MAX_TEXTO = 200;
    public const MAX_NUMERO = 1_000_000;
    public const TOPE_INSCRIPCIONES = 100_000;

    /**
     * @param  array<string, bool>  $camposOpcionales
     * @param  list<array{id: string, etiqueta: string, tipo: string, obligatoria: bool, opciones?: list<string>, max?: int}>  $preguntas
     * @param  list<string>|null  $comunasPermitidas
     * @param  list<string>  $comunasExcluidas
     */
    public function __construct(
        public array $camposOpcionales,
        public array $preguntas,
        public ?array $comunasPermitidas,
        public array $comunasExcluidas,
        public ?\Carbon\CarbonImmutable $abreEn,
        public ?\Carbon\CarbonImmutable $cierraEn,
        public ?int $maxInscripciones,
    ) {}

    /** @param array<string, mixed> $datos  @return array{0: self|null, 1: array<string, string>} */
    public static function desdeArreglo(array $datos, bool $estricto = false): array;
    /** @return array<string, mixed> */
    public function aEspejo(): array;
    public function campoActivo(string $campo): bool;
    public function permiteComuna(string $cut): bool;
    /** @return 'antes'|'abierta'|'despues' */
    public function estadoVentana(\Carbon\CarbonInterface $ahora): string;
    /** @return array{0: array<string, string|int|bool>, 1: array<string, string>} */
    public function validarRespuestas(mixed $respuestas): array;
    /** @return list<string> */
    public static function cambiosIncompatibles(self $antes, self $despues): array;
}
```

Reglas exactas de `desdeArreglo` (lo no dicho aquí, igual que los tests):
- Solo mira las `CLAVES`. Con `$estricto` cualquier otra clave ⇒ error `config` (`Clave desconocida: <clave>.`).
  Sin `$estricto` (lectura del espejo) las demás claves se ignoran.
- Una clave ausente o `null` toma el valor por omisión: `camposOpcionales` ⇒ `['edad'=>true,'genero'=>true]`;
  `preguntas` ⇒ `[]`; `comunasPermitidas` ⇒ `null`; `comunasExcluidas` ⇒ `[ComunasChile::CUT_GRANEROS]`; ventana y
  cupo ⇒ `null`.
- `camposOpcionales`: arreglo (un `[]` vale como «sin cambios»); claves solo de `CAMPOS_OPCIONALES` (otra ⇒
  `camposOpcionales.<clave>`), valores booleanos (si no ⇒ `camposOpcionales.<clave>`); las que falten valen `true`.
- `preguntas`: lista (`array_is_list`) de ≤ `MAX_PREGUNTAS` (si no ⇒ error `preguntas`). Por índice `i`:
  `id` con `PATRON_ID_PREGUNTA` y único (repetido ⇒ `preguntas.i.id` en el segundo); `etiqueta` texto recortado de
  1..120 sin caracteres de control; `tipo` en `TIPOS`; `obligatoria` booleano (ausente ⇒ `false`);
  `opciones` OBLIGATORIA en `seleccion` (lista de 1..20 textos únicos, recortados, 1..80, sin control) y PROHIBIDA en
  los demás tipos (⇒ `preguntas.i.opciones`); `max` entero opcional: en `texto` 1..`MAX_TEXTO` (omisión 200), en
  `numero` 0..`MAX_NUMERO` (omisión 1 000 000), prohibido en `seleccion`/`sino` (⇒ `preguntas.i.max`).
  Lista negra: se normaliza `Str::lower(Str::ascii(...))`, se parte en palabras (`id` por `_`, etiqueta por todo lo que
  no es `[a-z0-9]`) y se rechaza si ALGUNA palabra EMPIEZA por un término de `LISTA_NEGRA` (⇒ `preguntas.i.id` o
  `preguntas.i.etiqueta`, mensaje `Esta pregunta pide un dato personal sensible y no se permite.`).
  Forma normalizada (la de `aEspejo` y `$this->preguntas`): claves en orden `id, etiqueta, tipo, obligatoria`, luego
  `opciones` (solo selección) y `max` (solo texto y número, siempre presente con su omisión).
- `comunasPermitidas`: si viene, lista NO vacía de CUT `^\d{5}$` que existan (`ComunasChile::porCut`), sin repetir
  (si no ⇒ `comunasPermitidas`). `comunasExcluidas`: igual pero puede ser `[]` (⇒ `comunasExcluidas`).
- `abreEn`/`cierraEn`: texto con `/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}(:\d{2}(\.\d{1,9})?)?(Z|[+-]\d{2}:\d{2})$/`; la
  fracción se recorta a 6 dígitos antes de `CarbonImmutable::parse`; error ⇒ `abreEn`/`cierraEn`. Si ambos vienen y
  `cierraEn <= abreEn` ⇒ error `cierraEn`.
- `maxInscripciones`: `int` (no texto) 1..`TOPE_INSCRIPCIONES` (⇒ `maxInscripciones`).
- Con algún error devuelve `[null, $errores]`; sin errores `[$config, []]`.

`aEspejo()` devuelve, en este orden: `camposOpcionales` (mapa completo), `preguntas`, `comunasExcluidas`,
`comunasPermitidas` (solo si no es null), `abreEn`/`cierraEn` (solo si están; `->utc()->toIso8601String()`),
`maxInscripciones` (solo si está).

`permiteComuna($cut)`: `($comunasPermitidas === null || in_array($cut, $comunasPermitidas, true)) && ! in_array($cut, $comunasExcluidas, true)`.

`validarRespuestas($respuestas)`: si no es arreglo asociativo se toma `[]`; claves desconocidas se descartan.
Por pregunta, en orden de definición: valor ausente, `null` o texto vacío tras recortar ⇒ si es obligatoria error
`respuestas.<id>` = `Responde esta pregunta.`, si no se omite. `texto`: debe ser string; se reemplazan los caracteres
de control por espacio y se recorta; `mb_strlen > max` ⇒ `Máximo <max> caracteres.`. `numero`: `int` o string
`^\d{1,7}$`, convertido a int en 0..max; si no ⇒ `Ingresa un número entre 0 y <max>.`. `seleccion`: string idéntico
a una opción; si no ⇒ `Elige una de las opciones.`. `sino`: booleano estricto; si no ⇒ `Responde sí o no.`.
Con errores devuelve `[[], $errores]`.

`cambiosIncompatibles($antes, $despues)`: recorre las preguntas de `$antes` en orden: si falta en `$despues` ⇒
`<id>: se eliminó`; si cambió `tipo` ⇒ `<id>: cambió el tipo` (y no sigue mirando esa); si pasó de no obligatoria a
obligatoria ⇒ `<id>: ahora es obligatoria`; si es selección y falta alguna opción anterior ⇒ `<id>: se quitaron opciones`.
Luego, cada pregunta nueva obligatoria ⇒ `<id>: una pregunta nueva no puede ser obligatoria`.

```php
namespace App\Ferias;

final class FormularioSinFeria
{
    public const PATRON_ID = '/^[A-Za-z0-9_-]{1,64}$/';
    public static function nuevoId(): string;              // Str::random(20)
    public static function idValido(string $id): bool;     // PATRON_ID
    /** @param array<string, mixed>|null $espejo */
    public static function esSinFeria(?array $espejo): bool; // ($espejo['sinFeria'] ?? null) === true
    /** @param array<string, mixed> $doc */
    public static function delTenant(array $doc): bool;     // tenant config no vacío y (tenantId ?? municipioId) igual, trim+minúsculas
}
```

En `ComunasChile` añadir `public static function porCut(string $cut): ?array` (`@return array{cut: string, nombre: string}|null`)
que busca en `todas()`.

Test `tests/Unit/Ferias/ConfiguracionFormularioTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\ComunasChile;
use App\Ferias\ConfiguracionFormulario;
use Carbon\CarbonImmutable;
use Tests\TestCase;

uses(TestCase::class);

/**
 * @param  array<string, mixed>  $extra
 * @return array<string, mixed>
 */
function preguntaDeTexto(array $extra = []): array
{
    return array_merge(['id' => 'producto', 'etiqueta' => '¿Qué vas a vender?', 'tipo' => 'texto', 'obligatoria' => true], $extra);
}

it('busca una comuna por su CUT', function () {
    expect(ComunasChile::porCut('06106'))->toBe(['cut' => '06106', 'nombre' => 'Graneros'])
        ->and(ComunasChile::porCut('99999'))->toBeNull();
});

it('por omisión pide edad y género, sin preguntas, excluye Graneros y sin ventana ni cupo', function () {
    [$cfg, $errores] = ConfiguracionFormulario::desdeArreglo([]);

    expect($errores)->toBe([])
        ->and($cfg->camposOpcionales)->toBe(['edad' => true, 'genero' => true])
        ->and($cfg->preguntas)->toBe([])
        ->and($cfg->comunasPermitidas)->toBeNull()
        ->and($cfg->comunasExcluidas)->toBe(['06106'])
        ->and($cfg->abreEn)->toBeNull()
        ->and($cfg->cierraEn)->toBeNull()
        ->and($cfg->maxInscripciones)->toBeNull()
        ->and($cfg->permiteComuna('06106'))->toBeFalse()
        ->and($cfg->permiteComuna('06101'))->toBeTrue();
});

it('al leer el espejo ignora las demás claves', function () {
    [$cfg, $errores] = ConfiguracionFormulario::desdeArreglo(['nombre' => 'Feria', 'abierta' => true, 'sinFeria' => true, 'abreEn' => null]);

    expect($errores)->toBe([])->and($cfg)->not->toBeNull();
});

it('lee una configuración completa y la devuelve normalizada para el espejo', function () {
    [$cfg, $errores] = ConfiguracionFormulario::desdeArreglo([
        'camposOpcionales' => ['edad' => false],
        'preguntas' => [
            preguntaDeTexto(['max' => 50]),
            ['id' => 'metros', 'etiqueta' => 'Metros de puesto', 'tipo' => 'numero', 'obligatoria' => false, 'max' => 12],
            ['id' => 'toldo', 'etiqueta' => '¿Traes toldo?', 'tipo' => 'sino', 'obligatoria' => true],
            ['id' => 'turno', 'etiqueta' => 'Turno', 'tipo' => 'seleccion', 'obligatoria' => true, 'opciones' => ['Mañana', 'Tarde']],
        ],
        'comunasPermitidas' => ['06101', '06102'],
        'comunasExcluidas' => [],
        'abreEn' => '2026-11-09T08:00:00-03:00',
        'cierraEn' => '2026-11-20T23:59:00-03:00',
        'maxInscripciones' => 150,
    ], estricto: true);

    expect($errores)->toBe([])
        ->and($cfg->camposOpcionales)->toBe(['edad' => false, 'genero' => true])
        ->and($cfg->campoActivo('edad'))->toBeFalse()
        ->and($cfg->campoActivo('genero'))->toBeTrue()
        ->and($cfg->permiteComuna('06101'))->toBeTrue()
        ->and($cfg->permiteComuna('06106'))->toBeFalse()
        ->and($cfg->permiteComuna('13101'))->toBeFalse()
        ->and($cfg->aEspejo())->toBe([
            'camposOpcionales' => ['edad' => false, 'genero' => true],
            'preguntas' => [
                ['id' => 'producto', 'etiqueta' => '¿Qué vas a vender?', 'tipo' => 'texto', 'obligatoria' => true, 'max' => 50],
                ['id' => 'metros', 'etiqueta' => 'Metros de puesto', 'tipo' => 'numero', 'obligatoria' => false, 'max' => 12],
                ['id' => 'toldo', 'etiqueta' => '¿Traes toldo?', 'tipo' => 'sino', 'obligatoria' => true],
                ['id' => 'turno', 'etiqueta' => 'Turno', 'tipo' => 'seleccion', 'obligatoria' => true, 'opciones' => ['Mañana', 'Tarde']],
            ],
            'comunasExcluidas' => [],
            'comunasPermitidas' => ['06101', '06102'],
            'abreEn' => '2026-11-09T11:00:00+00:00',
            'cierraEn' => '2026-11-21T02:59:00+00:00',
            'maxInscripciones' => 150,
        ]);
});

it('pone el máximo por omisión a texto y número', function () {
    [$cfg] = ConfiguracionFormulario::desdeArreglo(['preguntas' => [
        preguntaDeTexto(),
        ['id' => 'metros', 'etiqueta' => 'Metros', 'tipo' => 'numero'],
    ]]);

    expect($cfg->preguntas)->toBe([
        ['id' => 'producto', 'etiqueta' => '¿Qué vas a vender?', 'tipo' => 'texto', 'obligatoria' => true, 'max' => 200],
        ['id' => 'metros', 'etiqueta' => 'Metros', 'tipo' => 'numero', 'obligatoria' => false, 'max' => 1000000],
    ]);
});

it('rechaza definiciones inválidas con el error en la ruta del campo', function (array $datos, string $clave) {
    [$cfg, $errores] = ConfiguracionFormulario::desdeArreglo($datos, estricto: true);

    expect($cfg)->toBeNull()->and($errores)->toHaveKey($clave);
})->with([
    'clave desconocida' => [['colores' => []], 'config'],
    'campo opcional desconocido' => [['camposOpcionales' => ['rut' => true]], 'camposOpcionales.rut'],
    'opcional no booleano' => [['camposOpcionales' => ['edad' => 'si']], 'camposOpcionales.edad'],
    'preguntas no es lista' => [['preguntas' => 'x'], 'preguntas'],
    'más de 8 preguntas' => [['preguntas' => array_map(fn (int $i): array => preguntaDeTexto(['id' => 'p'.$i.'x']), range(1, 9))], 'preguntas'],
    'id inválido' => [['preguntas' => [preguntaDeTexto(['id' => 'Producto'])]], 'preguntas.0.id'],
    'id repetido' => [['preguntas' => [preguntaDeTexto(), preguntaDeTexto()]], 'preguntas.1.id'],
    'etiqueta larga' => [['preguntas' => [preguntaDeTexto(['etiqueta' => str_repeat('a', 121)])]], 'preguntas.0.etiqueta'],
    'etiqueta vacía' => [['preguntas' => [preguntaDeTexto(['etiqueta' => '   '])]], 'preguntas.0.etiqueta'],
    'tipo desconocido' => [['preguntas' => [preguntaDeTexto(['tipo' => 'fecha'])]], 'preguntas.0.tipo'],
    'obligatoria no booleana' => [['preguntas' => [preguntaDeTexto(['obligatoria' => 'si'])]], 'preguntas.0.obligatoria'],
    'selección sin opciones' => [['preguntas' => [preguntaDeTexto(['tipo' => 'seleccion'])]], 'preguntas.0.opciones'],
    'más de 20 opciones' => [['preguntas' => [preguntaDeTexto(['tipo' => 'seleccion', 'opciones' => array_map(fn (int $i): string => 'o'.$i, range(1, 21))])]], 'preguntas.0.opciones'],
    'opción larga' => [['preguntas' => [preguntaDeTexto(['tipo' => 'seleccion', 'opciones' => [str_repeat('o', 81)]])]], 'preguntas.0.opciones'],
    'opciones repetidas' => [['preguntas' => [preguntaDeTexto(['tipo' => 'seleccion', 'opciones' => ['A', 'A']])]], 'preguntas.0.opciones'],
    'opciones en texto' => [['preguntas' => [preguntaDeTexto(['opciones' => ['a']])]], 'preguntas.0.opciones'],
    'max de texto sobre 200' => [['preguntas' => [preguntaDeTexto(['max' => 201])]], 'preguntas.0.max'],
    'max en sino' => [['preguntas' => [preguntaDeTexto(['tipo' => 'sino', 'max' => 3])]], 'preguntas.0.max'],
    'id con PII' => [['preguntas' => [preguntaDeTexto(['id' => 'rut_socio'])]], 'preguntas.0.id'],
    'etiqueta con PII en mayúsculas' => [['preguntas' => [preguntaDeTexto(['etiqueta' => '¿Tienes alguna DISCAPACIDAD?'])]], 'preguntas.0.etiqueta'],
    'etiqueta con tilde' => [['preguntas' => [preguntaDeTexto(['etiqueta' => 'Religión que profesas'])]], 'preguntas.0.etiqueta'],
    'etiqueta en plural' => [['preguntas' => [preguntaDeTexto(['etiqueta' => 'Tus enfermedades'])]], 'preguntas.0.etiqueta'],
    'comuna inexistente' => [['comunasExcluidas' => ['99999']], 'comunasExcluidas'],
    'comuna mal formada' => [['comunasPermitidas' => ['6101']], 'comunasPermitidas'],
    'permitidas vacía' => [['comunasPermitidas' => []], 'comunasPermitidas'],
    'fecha sin zona' => [['abreEn' => '2026-11-09T08:00:00'], 'abreEn'],
    'fecha que no es texto' => [['cierraEn' => 1731150000], 'cierraEn'],
    'cierre antes de apertura' => [['abreEn' => '2026-11-10T08:00:00-03:00', 'cierraEn' => '2026-11-09T08:00:00-03:00'], 'cierraEn'],
    'cupo cero' => [['maxInscripciones' => 0], 'maxInscripciones'],
    'cupo en texto' => [['maxInscripciones' => '10'], 'maxInscripciones'],
    'cupo sobre el tope' => [['maxInscripciones' => 100001], 'maxInscripciones'],
]);

it('la ventana dice antes, abierta o después según el reloj', function () {
    [$cfg] = ConfiguracionFormulario::desdeArreglo([
        'abreEn' => '2026-11-09T08:00:00-03:00',
        'cierraEn' => '2026-11-09T20:00:00.123456789-03:00',
    ]);

    expect($cfg->estadoVentana(CarbonImmutable::parse('2026-11-09T07:59:59-03:00')))->toBe('antes')
        ->and($cfg->estadoVentana(CarbonImmutable::parse('2026-11-09T08:00:00-03:00')))->toBe('abierta')
        ->and($cfg->estadoVentana(CarbonImmutable::parse('2026-11-09T19:59:59-03:00')))->toBe('abierta')
        ->and($cfg->estadoVentana(CarbonImmutable::parse('2026-11-09T20:00:01-03:00')))->toBe('despues');

    [$sinVentana] = ConfiguracionFormulario::desdeArreglo([]);
    expect($sinVentana->estadoVentana(CarbonImmutable::parse('2000-01-01T00:00:00Z')))->toBe('abierta');
});

it('valida las respuestas contra la definición y descarta claves desconocidas', function () {
    [$cfg] = ConfiguracionFormulario::desdeArreglo(['preguntas' => [
        preguntaDeTexto(['max' => 12]),
        ['id' => 'metros', 'etiqueta' => 'Metros', 'tipo' => 'numero', 'obligatoria' => false, 'max' => 12],
        ['id' => 'toldo', 'etiqueta' => 'Toldo', 'tipo' => 'sino', 'obligatoria' => true],
        ['id' => 'turno', 'etiqueta' => 'Turno', 'tipo' => 'seleccion', 'obligatoria' => false, 'opciones' => ['Mañana', 'Tarde']],
    ]]);

    expect($cfg->validarRespuestas(['producto' => "  Pan\tamasado ", 'metros' => '4', 'toldo' => false, 'turno' => 'Tarde', 'otra' => 'x']))
        ->toBe([['producto' => 'Pan amasado', 'metros' => 4, 'toldo' => false, 'turno' => 'Tarde'], []]);

    expect($cfg->validarRespuestas(['producto' => 'Pan', 'toldo' => true, 'metros' => '', 'turno' => null]))
        ->toBe([['producto' => 'Pan', 'toldo' => true], []]);

    expect($cfg->validarRespuestas(['producto' => str_repeat('a', 13), 'metros' => 13, 'turno' => 'Noche']))
        ->toBe([[], [
            'respuestas.producto' => 'Máximo 12 caracteres.',
            'respuestas.metros' => 'Ingresa un número entre 0 y 12.',
            'respuestas.toldo' => 'Responde esta pregunta.',
            'respuestas.turno' => 'Elige una de las opciones.',
        ]]);

    expect($cfg->validarRespuestas(['producto' => 'Pan', 'toldo' => 'si', 'metros' => -1]))
        ->toBe([[], [
            'respuestas.metros' => 'Ingresa un número entre 0 y 12.',
            'respuestas.toldo' => 'Responde sí o no.',
        ]]);

    expect($cfg->validarRespuestas('no es un mapa'))
        ->toBe([[], [
            'respuestas.producto' => 'Responde esta pregunta.',
            'respuestas.toldo' => 'Responde esta pregunta.',
        ]]);
});

it('con inscritos no se puede quitar, cambiar de tipo ni volver obligatoria una pregunta', function () {
    [$antes] = ConfiguracionFormulario::desdeArreglo(['preguntas' => [
        preguntaDeTexto(['obligatoria' => false]),
        ['id' => 'turno', 'etiqueta' => 'Turno', 'tipo' => 'seleccion', 'obligatoria' => false, 'opciones' => ['Mañana', 'Tarde']],
    ]]);

    [$agrega] = ConfiguracionFormulario::desdeArreglo(['preguntas' => [
        ...$antes->preguntas,
        ['id' => 'toldo', 'etiqueta' => 'Toldo', 'tipo' => 'sino', 'obligatoria' => false],
    ]]);
    expect(ConfiguracionFormulario::cambiosIncompatibles($antes, $agrega))->toBe([]);

    [$rompe] = ConfiguracionFormulario::desdeArreglo(['preguntas' => [
        preguntaDeTexto(['obligatoria' => true]),
        ['id' => 'turno', 'etiqueta' => 'Turno', 'tipo' => 'seleccion', 'obligatoria' => false, 'opciones' => ['Mañana']],
        ['id' => 'toldo', 'etiqueta' => 'Toldo', 'tipo' => 'sino', 'obligatoria' => true],
    ]]);
    expect(ConfiguracionFormulario::cambiosIncompatibles($antes, $rompe))->toBe([
        'producto: ahora es obligatoria',
        'turno: se quitaron opciones',
        'toldo: una pregunta nueva no puede ser obligatoria',
    ]);

    [$quita] = ConfiguracionFormulario::desdeArreglo(['preguntas' => [preguntaDeTexto(['obligatoria' => false, 'tipo' => 'numero'])]]);
    expect(ConfiguracionFormulario::cambiosIncompatibles($antes, $quita))->toBe([
        'producto: cambió el tipo',
        'turno: se eliminó',
    ]);
});
```

Test `tests/Unit/Ferias/FormularioSinFeriaTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\FormularioSinFeria;
use Tests\TestCase;

uses(TestCase::class);

it('reconoce un espejo sin feria solo con sinFeria === true', function () {
    expect(FormularioSinFeria::esSinFeria(['sinFeria' => true]))->toBeTrue()
        ->and(FormularioSinFeria::esSinFeria(['sinFeria' => 'true']))->toBeFalse()
        ->and(FormularioSinFeria::esSinFeria(['sinFeria' => 1]))->toBeFalse()
        ->and(FormularioSinFeria::esSinFeria([]))->toBeFalse()
        ->and(FormularioSinFeria::esSinFeria(null))->toBeFalse();
});

it('el tenant tiene que coincidir con FERIAS_TENANT_ID; sin tenant configurado nada pertenece', function () {
    config()->set('ferias.tenant_id', 'municipio-graneros');

    expect(FormularioSinFeria::delTenant(['tenantId' => ' Municipio-Graneros ']))->toBeTrue()
        ->and(FormularioSinFeria::delTenant(['municipioId' => 'municipio-graneros']))->toBeTrue()
        ->and(FormularioSinFeria::delTenant(['tenantId' => 'otro', 'municipioId' => 'municipio-graneros']))->toBeFalse()
        ->and(FormularioSinFeria::delTenant(['tenantId' => 7]))->toBeFalse()
        ->and(FormularioSinFeria::delTenant([]))->toBeFalse();

    config()->set('ferias.tenant_id', null);
    expect(FormularioSinFeria::delTenant(['tenantId' => 'municipio-graneros']))->toBeFalse();
});

it('genera identificadores de 20 caracteres alfanuméricos', function () {
    foreach (range(1, 50) as $_) {
        expect(FormularioSinFeria::nuevoId())->toMatch('/^[A-Za-z0-9]{20}$/');
    }
});

it('valida la forma de los identificadores', function () {
    expect(FormularioSinFeria::idValido('abc_DEF-1'))->toBeTrue()
        ->and(FormularioSinFeria::idValido('../x'))->toBeFalse()
        ->and(FormularioSinFeria::idValido('a/b'))->toBeFalse()
        ->and(FormularioSinFeria::idValido(str_repeat('a', 65)))->toBeFalse()
        ->and(FormularioSinFeria::idValido(''))->toBeFalse();
});
```

Comando: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sinferia tests/Unit/Ferias/ConfiguracionFormularioTest.php tests/Unit/Ferias/FormularioSinFeriaTest.php tests/Unit/Ferias/ComunasChileTest.php`
Salida esperada: todos los tests en verde, 0 fallos.
Criterios: rojo registrado antes de implementar; las clases no hacen I/O (solo `config()` en `delTenant`); commit
`feat(ferias): configuración validada del formulario (campos, preguntas, comunas, ventana, cupo)`.

## Tarea 2: la inscripción aplica la configuración y acepta formularios sin feria

Archivos:
- modificar `app/Ferias/NormalizadorInscripcion.php`
- modificar `app/Http/Controllers/Ferias/InscripcionController.php`
- crear `tests/Feature/Ferias/FormularioSinFeriaApiTest.php`
- crear `tests/Feature/Ferias/FormularioDinamicoApiTest.php`

`NormalizadorInscripcion`:
- Firma: `public static function procesar(array $datos, array $feria = [], ?ConfiguracionFormulario $config = null): array`
  con `$config ??= ConfiguracionFormulario::desdeArreglo([])[0]`.
- `edad` y `genero` solo se leen/validan/guardan si `$config->campoActivo(...)`; si no, se ignoran.
- Comuna: tras `ComunasChile::buscar`, en vez de `esGraneros`: si `! $config->permiteComuna($comuna['cut'])` ⇒ error
  `comunaOrigen` = `MENSAJE_COMUNA_NO_PERMITIDA` si el CUT es `ComunasChile::CUT_GRANEROS`, si no la nueva constante
  `public const MENSAJE_COMUNA_FUERA_DE_REGLA = 'Tu comuna no puede inscribirse en este formulario.';`.
- Nuevo `public static function comunaNoPermitida(array $errores): bool` ⇒ `in_array($errores['comunaOrigen'] ?? null, [MENSAJE_COMUNA_NO_PERMITIDA, MENSAJE_COMUNA_FUERA_DE_REGLA], true)`.
- Respuestas: `[$respuestas, $erroresRespuestas] = $config->validarRespuestas($datos['respuestas'] ?? null)`; los
  errores se suman a `$errores`; si `$respuestas !== []` ⇒ `$doc['respuestas'] = $respuestas` (queda en el documento
  interno: `respuestas` no está en `ContactoInscripcion::CAMPOS`).

`InscripcionController::inscribir`, inmediatamente después del bloque del espejo cerrado (línea ~168):

```php
        // La configuración del formulario vive en el espejo. Si está corrupta
        // el formulario se trata como cerrado: falla cerrada.
        [$config] = ConfiguracionFormulario::desdeArreglo($espejo);

        if ($config === null) {
            $this->registrar('rechazada', 'configuracion', $feriaId);

            return $this->error(403, 'cerrada', 'Las inscripciones para esta feria no están abiertas.');
        }

        // La ventana la decide el reloj del servidor, nunca el cliente.
        $ventana = $config->estadoVentana(now());

        if ($ventana !== 'abierta') {
            $this->registrar('rechazada', 'fuera_de_ventana', $feriaId);

            return $this->error(403, 'cerrada', $ventana === 'antes'
                ? 'Las inscripciones de este formulario aún no abren.'
                : 'Las inscripciones de este formulario ya cerraron.');
        }
```

Después de leer `$feria` (try/catch existente), reemplazar la comprobación de `activa` por:

```php
        if ($feria === null && FormularioSinFeria::esSinFeria($espejo)) {
            // Formulario sin feria: no hay documento de la feria, así que no hay
            // «activa», ni agenda de pago. El tenant del espejo es obligatorio.
            if (! FormularioSinFeria::delTenant($espejo)) {
                $this->registrar('rechazada', 'tenant', $feriaId);

                return $this->error(403, 'cerrada', 'Las inscripciones para esta feria no están abiertas.');
            }

            $feria = [];
            unset($datos['bloquePagoId'], $datos['fechaPagoProgramada']);
        } else {
            // … bloque existente de «activa» SIN cambios …
        }

        [$doc, $errores] = NormalizadorInscripcion::procesar($datos, $feria, $config);
```

y el código del 422 pasa a `NormalizadorInscripcion::comunaNoPermitida($errores) ? 'comuna_no_permitida' : 'validacion'`.
Si la feria existe con el mismo ID manda el camino normal (su `activa`), aunque el espejo diga `sinFeria`.
En modo sin feria se omite exactamente: la exigencia de `ferias/{id}.activa` y la agenda de pago
(`bloquePagoId`/`fechaPagoProgramada` se descartan). El resto (App Check, límites, trampa, validación, doble opt-in,
aviso de privacidad) es idéntico.

Test `tests/Feature/Ferias/FormularioSinFeriaApiTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorAppCheck;
use App\Notifications\ConfirmarInscripcion;
use Illuminate\Notifications\AnonymousNotifiable;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Tests\Fakes\AppCheckFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;
use Tests\Support\PruebaDeFerias;

const FORM_SIN_FERIA_API = 'Ab3dE5gH7jK9mN1pQ3sT';

beforeEach(function () {
    Cache::flush();
    config()->set('ferias.tenant_id', 'municipio-graneros');
    config()->set('ferias.limite_por_ip_10min', 100);
    config()->set('ferias.limite_por_ip_dia', 100);
    $repo = new RepositorioFeriasEnMemoria;
    $repo->espejos = [FORM_SIN_FERIA_API => [
        'nombre' => 'Feria Navideña 2026', 'abierta' => true, 'sinFeria' => true,
        'tenantId' => 'municipio-graneros', 'municipioId' => 'municipio-graneros',
        'tiposProcedencia' => ['Otra Comuna'], 'rubros' => [],
    ]];
    app()->instance(RepositorioFerias::class, $repo);
    app()->instance(VerificadorAppCheck::class, new AppCheckFalso(validos: ['token-ok']));
    Notification::fake();
});

it('inscribe en un formulario sin feria, guarda bajo ferias/{formId} y el correo nombra el formulario', function () {
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_SIN_FERIA_API)
        ->assertCreated()
        ->assertJsonPath('ok', true);

    $docs = PruebaDeFerias::repo()->inscripciones[FORM_SIN_FERIA_API];
    $doc = array_values($docs)[0];

    expect($docs)->toHaveCount(1)
        ->and($doc['estado'])->toBe('por_confirmar')
        ->and($doc['tipoProcedencia'])->toBe('Otra Comuna')
        ->and(PruebaDeFerias::repo()->ferias)->not->toHaveKey(FORM_SIN_FERIA_API);

    Notification::assertSentOnDemand(
        ConfirmarInscripcion::class,
        fn (ConfirmarInscripcion $n): bool => str_contains((string) $n->toMail(new AnonymousNotifiable)->subject, 'Feria Navideña 2026'),
    );
});

it('en modo sin feria descarta la agenda de pago que mande el cliente', function () {
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion([
        'bloquePagoId' => 'bloque-1', 'fechaPagoProgramada' => '2026-12-08',
    ]), FORM_SIN_FERIA_API)->assertCreated();

    $doc = array_values(PruebaDeFerias::repo()->inscripciones[FORM_SIN_FERIA_API])[0];

    expect($doc)->not->toHaveKeys(['bloquePagoId', 'fechaPagoProgramada']);
});

it('rechaza un formulario sin feria de otro tenant o sin tenant configurado', function () {
    PruebaDeFerias::repo()->espejos[FORM_SIN_FERIA_API]['tenantId'] = 'otro-municipio';

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_SIN_FERIA_API)
        ->assertForbidden()
        ->assertJsonPath('codigo', 'cerrada');

    PruebaDeFerias::repo()->espejos[FORM_SIN_FERIA_API]['tenantId'] = 'municipio-graneros';
    config()->set('ferias.tenant_id', null);

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_SIN_FERIA_API)
        ->assertForbidden()
        ->assertJsonPath('codigo', 'cerrada');

    expect(PruebaDeFerias::repo()->inscripciones)->toBe([]);
});

it('un espejo cerrado, o sin sinFeria y sin feria, sigue rechazado', function () {
    PruebaDeFerias::repo()->espejos[FORM_SIN_FERIA_API]['abierta'] = false;

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_SIN_FERIA_API)
        ->assertForbidden()
        ->assertJsonPath('codigo', 'cerrada');

    PruebaDeFerias::repo()->espejos[FORM_SIN_FERIA_API]['abierta'] = true;
    unset(PruebaDeFerias::repo()->espejos[FORM_SIN_FERIA_API]['sinFeria']);

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_SIN_FERIA_API)
        ->assertForbidden()
        ->assertJsonPath('codigo', 'cerrada');

    expect(PruebaDeFerias::repo()->inscripciones)->toBe([]);
});

it('si existe ferias/{formId} manda el camino normal con su activa', function () {
    PruebaDeFerias::repo()->definirFeria(FORM_SIN_FERIA_API, ['activa' => false]);

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_SIN_FERIA_API)
        ->assertForbidden()
        ->assertJsonPath('codigo', 'cerrada');

    PruebaDeFerias::repo()->definirFeria(FORM_SIN_FERIA_API, ['activa' => true]);

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_SIN_FERIA_API)
        ->assertCreated();
});
```

Test `tests/Feature/Ferias/FormularioDinamicoApiTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\ContactoInscripcion;
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorAppCheck;
use Carbon\CarbonImmutable;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Tests\Fakes\AppCheckFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;
use Tests\Support\PruebaDeFerias;

beforeEach(function () {
    Cache::flush();
    config()->set('ferias.limite_por_ip_10min', 100);
    config()->set('ferias.limite_por_ip_dia', 100);
    $this->travelTo(CarbonImmutable::parse('2026-11-09T12:00:00-03:00'));
    $repo = new RepositorioFeriasEnMemoria;
    $repo->definirFeria('f1', ['activa' => true]);
    $repo->espejos = ['f1' => ['nombre' => 'Feria 1', 'abierta' => true]];
    app()->instance(RepositorioFerias::class, $repo);
    app()->instance(VerificadorAppCheck::class, new AppCheckFalso(validos: ['token-ok']));
    Notification::fake();
});

/**
 * @param  array<string, mixed>  $cambios
 */
function configurarEspejoDinamico(array $cambios): void
{
    PruebaDeFerias::repo()->espejos['f1'] = array_merge(PruebaDeFerias::repo()->espejos['f1'], $cambios);
}

/**
 * @return array<string, mixed>
 */
function ultimaInscripcionDinamica(): array
{
    $docs = PruebaDeFerias::repo()->inscripciones['f1'];

    return $docs[array_key_last($docs)];
}

it('sin configuración en el espejo se comporta como hoy', function () {
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion())->assertCreated();

    expect(ultimaInscripcionDinamica())->toMatchArray(['edad' => 34, 'genero' => 'Femenino'])
        ->and(ultimaInscripcionDinamica())->not->toHaveKey('respuestas');

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(['comunaOrigen' => 'Graneros']))
        ->assertStatus(422)
        ->assertJsonPath('codigo', 'comuna_no_permitida')
        ->assertJsonPath('errores.comunaOrigen', 'La inscripción es solo para personas que no viven en Graneros.');
});

it('un campo opcional desactivado se ignora y no se guarda', function () {
    configurarEspejoDinamico(['camposOpcionales' => ['edad' => false, 'genero' => false]]);

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(['edad' => 'abc']))->assertCreated();

    expect(ultimaInscripcionDinamica())->not->toHaveKeys(['edad', 'genero']);
});

it('guarda las respuestas válidas en el documento interno y responde 422 por pregunta', function () {
    configurarEspejoDinamico(['preguntas' => [
        ['id' => 'producto', 'etiqueta' => '¿Qué vendes?', 'tipo' => 'texto', 'obligatoria' => true],
        ['id' => 'turno', 'etiqueta' => 'Turno', 'tipo' => 'seleccion', 'obligatoria' => false, 'opciones' => ['Mañana', 'Tarde']],
    ]]);

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(['respuestas' => ['turno' => 'Noche']]))
        ->assertStatus(422)
        ->assertJsonPath('codigo', 'validacion')
        ->assertJsonPath('errores', [
            'respuestas.producto' => 'Responde esta pregunta.',
            'respuestas.turno' => 'Elige una de las opciones.',
        ]);

    expect(PruebaDeFerias::repo()->inscripciones)->toBe([]);

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion([
        'respuestas' => ['producto' => 'Pan amasado', 'turno' => 'Tarde', 'extra' => 'x'],
    ]))->assertCreated();

    expect(ultimaInscripcionDinamica()['respuestas'])->toBe(['producto' => 'Pan amasado', 'turno' => 'Tarde'])
        ->and(ContactoInscripcion::separar(['respuestas' => ['a' => 1], 'email' => 'x@y.cl'])['interno'])->toHaveKey('respuestas');
});

it('la regla de comunas sale del espejo', function () {
    configurarEspejoDinamico(['comunasPermitidas' => ['06101']]);

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(['comunaOrigen' => 'Machalí']))
        ->assertStatus(422)
        ->assertJsonPath('codigo', 'comuna_no_permitida')
        ->assertJsonPath('errores.comunaOrigen', 'Tu comuna no puede inscribirse en este formulario.');

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(['comunaOrigen' => 'Rancagua']))
        ->assertCreated();

    PruebaDeFerias::repo()->espejos['f1'] = ['nombre' => 'Feria 1', 'abierta' => true, 'comunasExcluidas' => []];

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(['comunaOrigen' => 'Graneros']))
        ->assertCreated();

    expect(ultimaInscripcionDinamica()['comunaOrigen'])->toBe('Graneros');
});

it('fuera de la ventana responde 403 cerrada y abierta:false siempre manda', function () {
    configurarEspejoDinamico(['abreEn' => '2026-11-10T08:00:00-03:00']);
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion())
        ->assertForbidden()
        ->assertJsonPath('codigo', 'cerrada')
        ->assertJsonPath('mensaje', 'Las inscripciones de este formulario aún no abren.');

    configurarEspejoDinamico(['abreEn' => '2026-11-01T08:00:00-03:00', 'cierraEn' => '2026-11-09T11:59:59-03:00']);
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion())
        ->assertForbidden()
        ->assertJsonPath('mensaje', 'Las inscripciones de este formulario ya cerraron.');

    configurarEspejoDinamico(['cierraEn' => '2026-11-09T23:00:00-03:00']);
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion())->assertCreated();

    configurarEspejoDinamico(['abierta' => false]);
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion())
        ->assertForbidden()
        ->assertJsonPath('mensaje', 'Las inscripciones para esta feria no están abiertas.');
});

it('una configuración corrupta en el espejo cierra el formulario', function () {
    configurarEspejoDinamico(['preguntas' => 'no-es-lista']);

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion())
        ->assertForbidden()
        ->assertJsonPath('codigo', 'cerrada');

    expect(PruebaDeFerias::repo()->inscripciones)->toBe([]);
});
```

Comando: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sinferia tests/Feature/Ferias tests/Unit/Ferias`
Salida esperada: verde, 0 fallos (incluye forasteros, agenda y doble opt-in sin cambios).
Criterios: `InscripcionForasterosApiTest` y `NormalizadorInscripcionTest` siguen verdes sin tocarlos; commit
`feat(ferias): la inscripción aplica la configuración del espejo y acepta formularios sin feria`.

## Tarea 3: repositorio — espejos, copia cruda, estados y cupo atómico

Archivos:
- crear `app/Ferias/Contratos/ResultadoCopia.php` y `app/Ferias/Contratos/ResultadoCupo.php`
- modificar `app/Ferias/Contratos/RepositorioFerias.php`, `app/Ferias/Firebase/FirestoreRest.php`,
  `tests/Fakes/RepositorioFeriasEnMemoria.php`, `app/Http/Controllers/Ferias/InscripcionController.php`
- crear `tests/Unit/Ferias/FirestoreRestFormularioTest.php`, `tests/Feature/Ferias/CupoInscripcionesApiTest.php`

```php
enum ResultadoCopia: string { case Copiada = 'copiada'; case YaCopiada = 'ya_copiada'; case Conflicto = 'conflicto'; case SinOrigen = 'sin_origen'; }
enum ResultadoCupo: string { case Creada = 'creada'; case Agotado = 'agotado'; }
```

Contrato (con docblocks en español como el resto):

```php
    /** @param array<string, mixed> $campos */
    public function crearEspejo(string $id, array $campos): bool;                       // false si ya existía
    /** @param array<string, mixed> $campos  @param list<string> $mascara */
    public function actualizarEspejo(string $id, array $campos, array $mascara): bool;  // false si no existe
    /** @return array<string, string> id de la inscripción → estado ('' si no tiene) */
    public function estadosDeInscripciones(string $feriaId): array;
    public function copiarInscripcion(string $origenId, string $destinoId, string $id): ResultadoCopia;
    public function contadorDeInscripciones(string $feriaId): int;
    /** @param array<string, mixed> $doc */
    public function crearInscripcionConCupo(string $feriaId, string $id, array $doc, int $maximo): ResultadoCupo;
```

`FirestoreRest`:
- Extraer de `crearInscripcion` un privado `escriturasDeInscripcion(string $feriaId, string $id, array $doc): list<array<string, mixed>>`
  (las dos escrituras actuales, idénticas) y usarlo en `crearInscripcion` y `crearInscripcionConCupo`.
- `crearEspejo`: `commit([['ruta' => 'inscripciones_publicas/'.$id, 'campos' => $campos, 'existe' => false]])`.
- `actualizarEspejo`: con `commitCon([['ruta' => …, 'campos' => $campos, 'mascara' => $mascara, 'existe' => true]])`;
  éxito ⇒ true; `esChoque` o `estadoDeError === 'NOT_FOUND'` ⇒ false; otro ⇒ `RuntimeException`. Un campo en la
  máscara y ausente de `$campos` lo BORRA Firestore (así `configurar` quita claves).
- `estadosDeInscripciones`: `GET {docs}/ferias/{seg}/inscripciones` con `['pageSize' => 300, 'mask.fieldPaths' => 'estado']`
  (+`pageToken`), hasta `CATALOGO_PAGINAS_MAXIMAS` páginas (si se excede ⇒ `RuntimeException`), no-2xx ⇒ excepción.
- Privado `leerCrudo(string $ruta): ?array` = `fields` SIN decodificar (`[]` si no trae), `null` en 404, excepción en otro error.
- `copiarInscripcion`: lee crudo el interno de origen (null ⇒ `SinOrigen`, sin escribir) y su `privado/contacto`;
  commit con `update.fields` crudos y `currentDocument: {exists: false}` (sin `updateTransforms`), el contacto solo si
  existía. Éxito ⇒ `Copiada`. `esChoque` ⇒ lee crudo el interno de destino: igual al de origen ⇒ `YaCopiada`, si no
  ⇒ `Conflicto`. Otro error ⇒ `RuntimeException`. No toca el origen.
- `contadorDeInscripciones`: `leerDocumento(ruta('ferias', $feriaId, 'contadores', 'inscripciones'))['campos']['total']` como int, 0 si no hay.
- `crearInscripcionConCupo`: hasta 3 intentos: `leerDocumento` del contador; `total >= $maximo` ⇒ `Agotado` sin
  escribir; commit con `escriturasDeInscripcion(...)` + tercera escritura
  `update: {name: …/ferias/{f}/contadores/inscripciones, fields: {total: integerValue total+1}}` y
  `currentDocument: {updateTime: <leído>}` o `{exists: false}` si no existía. Éxito ⇒ `Creada`; `esChoque` ⇒
  `usleep(random_int(20_000, 120_000))` y reintenta; otro ⇒ `RuntimeException`. Tres choques ⇒
  `RuntimeException('el contador de inscripciones no se pudo actualizar')`.

Doble en memoria: `public array $contadores = [];` (feriaId ⇒ int) y los seis métodos con la misma semántica
(`crearEspejo` falla si existe; `actualizarEspejo` aplica `$campos` y borra las claves de `$mascara` ausentes;
`copiarInscripcion` compara arreglos con `===` para `YaCopiada`; `crearInscripcionConCupo` respeta `lanzarEnCrear`,
devuelve `Agotado` si `contadores[f] >= max`, lanza `RuntimeException` si el ID ya existe, si no crea vía
`crearInscripcion` y suma 1).

Controlador: tras construir `$doc`, si `$config->maxInscripciones !== null`:

```php
            try {
                $resultado = $this->repo->crearInscripcionConCupo($feriaId, $id, $doc, $config->maxInscripciones);
            } catch (Throwable) {
                $this->registrar('error', 'servicio', $feriaId);

                return $this->servicioNoDisponible();
            }

            if ($resultado === ResultadoCupo::Agotado) {
                $this->registrar('rechazada', 'cupo', $feriaId);

                return $this->error(409, 'cupo_inscripciones_agotado', 'Se completó el cupo de inscripciones de este formulario.');
            }

            $creada = true;
```

si no, el `crearInscripcion` actual sin cambios.

Test `tests/Unit/Ferias/FirestoreRestFormularioTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Contratos\ResultadoCopia;
use App\Ferias\Contratos\ResultadoCupo;
use App\Ferias\Firebase\FirestoreRest;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

uses(TestCase::class);

beforeEach(function () {
    config()->set('ferias.project_id', 'demo-ferias-api');
    config()->set('ferias.emulador_host', '127.0.0.1:8181');
});

/**
 * @return list<array<string, mixed>>
 */
function commitsDelFormulario(): array
{
    return Http::recorded()
        ->filter(fn (array $par): bool => str_ends_with($par[0]->url(), ':commit'))
        ->map(fn (array $par): array => $par[0]->data())
        ->values()
        ->all();
}

it('crea el espejo solo si no existe', function () {
    Http::fake(['*' => Http::response([], 200)]);

    expect((new FirestoreRest)->crearEspejo('Ab3dE5gH7jK9mN1pQ3sT', ['nombre' => 'Feria', 'sinFeria' => true]))->toBeTrue();

    $escritura = commitsDelFormulario()[0]['writes'][0];
    expect($escritura['update']['name'])->toEndWith('/documents/inscripciones_publicas/Ab3dE5gH7jK9mN1pQ3sT')
        ->and($escritura['currentDocument'])->toBe(['exists' => false])
        ->and($escritura['update']['fields']['sinFeria'])->toBe(['booleanValue' => true]);
});

it('si el espejo ya existe devuelve false', function () {
    Http::fake(['*' => Http::response(['error' => ['code' => 409, 'status' => 'ALREADY_EXISTS']], 409)]);

    expect((new FirestoreRest)->crearEspejo('Ab3dE5gH7jK9mN1pQ3sT', ['nombre' => 'Feria']))->toBeFalse();
});

it('actualiza el espejo con máscara y exige que exista', function () {
    Http::fake(['*' => Http::response([], 200)]);

    expect((new FirestoreRest)->actualizarEspejo('f1', ['abierta' => false], ['abierta', 'vinculadoA']))->toBeTrue();

    $escritura = commitsDelFormulario()[0]['writes'][0];
    expect($escritura['updateMask'])->toBe(['fieldPaths' => ['abierta', 'vinculadoA']])
        ->and($escritura['currentDocument'])->toBe(['exists' => true])
        ->and($escritura['update']['fields'])->toBe(['abierta' => ['booleanValue' => false]]);
});

it('actualizar un espejo que no existe devuelve false y un error real lanza', function () {
    Http::fake(['*' => Http::response(['error' => ['code' => 404, 'status' => 'NOT_FOUND']], 404)]);
    expect((new FirestoreRest)->actualizarEspejo('f1', ['abierta' => true], ['abierta']))->toBeFalse();

    Http::fake(['*' => Http::response(['error' => ['code' => 503, 'status' => 'UNAVAILABLE']], 503)]);
    (new FirestoreRest)->actualizarEspejo('f1', ['abierta' => true], ['abierta']);
})->throws(RuntimeException::class);

it('lista los estados pidiendo solo el campo estado, página a página', function () {
    $base = 'projects/demo-ferias-api/databases/(default)/documents/ferias/F/inscripciones/';
    Http::fakeSequence()
        ->push(['documents' => [
            ['name' => $base.'aaaaaaaaaaaaaaaaaaa1', 'fields' => ['estado' => ['stringValue' => 'por_confirmar']]],
            ['name' => $base.'aaaaaaaaaaaaaaaaaaa2'],
        ], 'nextPageToken' => 'p2'], 200)
        ->push(['documents' => [
            ['name' => $base.'aaaaaaaaaaaaaaaaaaa3', 'fields' => ['estado' => ['stringValue' => 'pendiente']]],
        ]], 200);

    expect((new FirestoreRest)->estadosDeInscripciones('F'))->toBe([
        'aaaaaaaaaaaaaaaaaaa1' => 'por_confirmar',
        'aaaaaaaaaaaaaaaaaaa2' => '',
        'aaaaaaaaaaaaaaaaaaa3' => 'pendiente',
    ]);

    $urls = Http::recorded()->map(fn (array $par): string => urldecode($par[0]->url()))->values()->all();
    expect($urls[0])->toContain('/documents/ferias/F/inscripciones?')
        ->and($urls[0])->toContain('mask.fieldPaths=estado')
        ->and($urls[0])->toContain('pageSize=300')
        ->and($urls[1])->toContain('pageToken=p2');
});

it('una colección vacía no tiene estados', function () {
    Http::fake(['*' => Http::response([], 200)]);

    expect((new FirestoreRest)->estadosDeInscripciones('F'))->toBe([]);
});

it('copia la inscripción y su contacto tal cual, con exists=false en el destino', function () {
    $interno = [
        'estado' => ['stringValue' => 'pendiente'],
        'creadoEn' => ['timestampValue' => '2026-11-06T12:00:00.123456Z'],
        'respuestas' => ['mapValue' => ['fields' => ['turno' => ['stringValue' => 'Tarde']]]],
    ];
    $contacto = ['email' => ['stringValue' => 'ana@correo.cl']];
    Http::fakeSequence()
        ->push(['name' => 'x', 'fields' => $interno, 'updateTime' => '2026-11-06T12:00:01Z'], 200)
        ->push(['name' => 'y', 'fields' => $contacto], 200)
        ->push([], 200);

    expect((new FirestoreRest)->copiarInscripcion('ORIGEN', 'destino-1', 'aaaaaaaaaaaaaaaaaaa1'))->toBe(ResultadoCopia::Copiada);

    $escrituras = commitsDelFormulario()[0]['writes'];
    expect($escrituras)->toHaveCount(2)
        ->and($escrituras[0]['update']['name'])->toEndWith('/documents/ferias/destino-1/inscripciones/aaaaaaaaaaaaaaaaaaa1')
        ->and($escrituras[0]['update']['fields'])->toBe($interno)
        ->and($escrituras[0]['currentDocument'])->toBe(['exists' => false])
        ->and($escrituras[0])->not->toHaveKey('updateTransforms')
        ->and($escrituras[1]['update']['name'])->toEndWith('/documents/ferias/destino-1/inscripciones/aaaaaaaaaaaaaaaaaaa1/privado/contacto')
        ->and($escrituras[1]['update']['fields'])->toBe($contacto)
        ->and($escrituras[1]['currentDocument'])->toBe(['exists' => false]);
});

it('si el destino ya tiene otra inscripción con ese ID es conflicto; si es la misma, ya copiada', function () {
    $interno = ['estado' => ['stringValue' => 'pendiente']];

    Http::fakeSequence()
        ->push(['fields' => $interno], 200)
        ->push(['error' => ['code' => 404, 'status' => 'NOT_FOUND']], 404)
        ->push(['error' => ['code' => 409, 'status' => 'ALREADY_EXISTS']], 409)
        ->push(['fields' => ['estado' => ['stringValue' => 'anulado']]], 200);
    expect((new FirestoreRest)->copiarInscripcion('ORIGEN', 'destino-1', 'aaaaaaaaaaaaaaaaaaa1'))->toBe(ResultadoCopia::Conflicto)
        ->and(commitsDelFormulario()[0]['writes'])->toHaveCount(1);

    Http::fakeSequence()
        ->push(['fields' => $interno], 200)
        ->push(['error' => ['code' => 404, 'status' => 'NOT_FOUND']], 404)
        ->push(['error' => ['code' => 409, 'status' => 'ALREADY_EXISTS']], 409)
        ->push(['fields' => $interno], 200);
    expect((new FirestoreRest)->copiarInscripcion('ORIGEN', 'destino-1', 'aaaaaaaaaaaaaaaaaaa1'))->toBe(ResultadoCopia::YaCopiada);
});

it('sin inscripción en el origen no escribe nada', function () {
    Http::fake(['*' => Http::response(['error' => ['code' => 404, 'status' => 'NOT_FOUND']], 404)]);

    expect((new FirestoreRest)->copiarInscripcion('ORIGEN', 'destino-1', 'aaaaaaaaaaaaaaaaaaa1'))->toBe(ResultadoCopia::SinOrigen)
        ->and(commitsDelFormulario())->toBe([]);
});

it('un error de Firestore al copiar lanza', function () {
    Http::fakeSequence()
        ->push(['fields' => ['estado' => ['stringValue' => 'pendiente']]], 200)
        ->push(['fields' => []], 200)
        ->push(['error' => ['code' => 503, 'status' => 'UNAVAILABLE']], 503);

    (new FirestoreRest)->copiarInscripcion('ORIGEN', 'destino-1', 'aaaaaaaaaaaaaaaaaaa1');
})->throws(RuntimeException::class);

it('crea la inscripción y sube el contador en el mismo commit, con la precondición del contador', function () {
    Http::fakeSequence()
        ->push(['fields' => ['total' => ['integerValue' => '4']], 'updateTime' => '2026-11-06T12:00:00.000001Z'], 200)
        ->push([], 200);

    expect((new FirestoreRest)->crearInscripcionConCupo('F', 'aaaaaaaaaaaaaaaaaaa1', ['nombrePersona' => 'Ana', 'email' => 'a@b.cl'], 5))
        ->toBe(ResultadoCupo::Creada);

    $escrituras = commitsDelFormulario()[0]['writes'];
    expect($escrituras)->toHaveCount(3)
        ->and($escrituras[0]['currentDocument'])->toBe(['exists' => false])
        ->and($escrituras[0])->toHaveKey('updateTransforms')
        ->and($escrituras[1]['update']['name'])->toEndWith('/inscripciones/aaaaaaaaaaaaaaaaaaa1/privado/contacto')
        ->and($escrituras[2]['update']['name'])->toEndWith('/documents/ferias/F/contadores/inscripciones')
        ->and($escrituras[2]['update']['fields'])->toBe(['total' => ['integerValue' => '5']])
        ->and($escrituras[2]['currentDocument'])->toBe(['updateTime' => '2026-11-06T12:00:00.000001Z']);
});

it('sin contador lo crea con exists=false', function () {
    Http::fakeSequence()
        ->push(['error' => ['code' => 404, 'status' => 'NOT_FOUND']], 404)
        ->push([], 200);

    expect((new FirestoreRest)->crearInscripcionConCupo('F', 'aaaaaaaaaaaaaaaaaaa1', ['nombrePersona' => 'Ana'], 5))->toBe(ResultadoCupo::Creada);

    $contador = commitsDelFormulario()[0]['writes'][2];
    expect($contador['update']['fields'])->toBe(['total' => ['integerValue' => '1']])
        ->and($contador['currentDocument'])->toBe(['exists' => false]);
});

it('con el cupo lleno no escribe nada', function () {
    Http::fake(['*' => Http::response(['fields' => ['total' => ['integerValue' => '5']], 'updateTime' => 't'], 200)]);

    expect((new FirestoreRest)->crearInscripcionConCupo('F', 'aaaaaaaaaaaaaaaaaaa1', ['nombrePersona' => 'Ana'], 5))->toBe(ResultadoCupo::Agotado)
        ->and(commitsDelFormulario())->toBe([]);
});

it('si otro movió el contador, relee y reintenta con la nueva precondición', function () {
    Http::fakeSequence()
        ->push(['fields' => ['total' => ['integerValue' => '3']], 'updateTime' => 't1'], 200)
        ->push(['error' => ['code' => 400, 'status' => 'FAILED_PRECONDITION']], 400)
        ->push(['fields' => ['total' => ['integerValue' => '4']], 'updateTime' => 't2'], 200)
        ->push([], 200);

    expect((new FirestoreRest)->crearInscripcionConCupo('F', 'aaaaaaaaaaaaaaaaaaa1', ['nombrePersona' => 'Ana'], 5))->toBe(ResultadoCupo::Creada);

    $commits = commitsDelFormulario();
    expect($commits)->toHaveCount(2)
        ->and($commits[1]['writes'][2]['currentDocument'])->toBe(['updateTime' => 't2'])
        ->and($commits[1]['writes'][2]['update']['fields'])->toBe(['total' => ['integerValue' => '5']]);
});

it('tras tres choques seguidos lanza', function () {
    $secuencia = Http::fakeSequence();
    foreach (range(1, 3) as $_) {
        $secuencia->push(['fields' => ['total' => ['integerValue' => '1']], 'updateTime' => 't'], 200)
            ->push(['error' => ['code' => 400, 'status' => 'FAILED_PRECONDITION']], 400);
    }

    (new FirestoreRest)->crearInscripcionConCupo('F', 'aaaaaaaaaaaaaaaaaaa1', ['nombrePersona' => 'Ana'], 5);
})->throws(RuntimeException::class);

it('lee el contador, 0 si no existe', function () {
    Http::fakeSequence()
        ->push(['fields' => ['total' => ['integerValue' => '7']]], 200)
        ->push(['error' => ['code' => 404, 'status' => 'NOT_FOUND']], 404);

    $repo = new FirestoreRest;
    expect($repo->contadorDeInscripciones('F'))->toBe(7)
        ->and($repo->contadorDeInscripciones('F'))->toBe(0);
});
```

Test `tests/Feature/Ferias/CupoInscripcionesApiTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorAppCheck;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Tests\Fakes\AppCheckFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;
use Tests\Support\PruebaDeFerias;

const FORM_CUPO = 'Cu9oCu9oCu9oCu9oCu9o';

beforeEach(function () {
    Cache::flush();
    config()->set('ferias.tenant_id', 'municipio-graneros');
    config()->set('ferias.limite_por_ip_10min', 100);
    config()->set('ferias.limite_por_ip_dia', 100);
    $repo = new RepositorioFeriasEnMemoria;
    $repo->espejos = [FORM_CUPO => [
        'nombre' => 'Feria con cupo', 'abierta' => true, 'sinFeria' => true,
        'tenantId' => 'municipio-graneros', 'maxInscripciones' => 2,
    ]];
    app()->instance(RepositorioFerias::class, $repo);
    app()->instance(VerificadorAppCheck::class, new AppCheckFalso(validos: ['token-ok']));
    Notification::fake();
});

it('al llegar al máximo responde 409 cupo_inscripciones_agotado y no escribe', function () {
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_CUPO)->assertCreated();
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_CUPO)->assertCreated();

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_CUPO)
        ->assertStatus(409)
        ->assertJsonPath('ok', false)
        ->assertJsonPath('codigo', 'cupo_inscripciones_agotado');

    expect(PruebaDeFerias::repo()->inscripciones[FORM_CUPO])->toHaveCount(2)
        ->and(PruebaDeFerias::repo()->contadores[FORM_CUPO])->toBe(2);
});

it('si el contador no se puede escribir responde 503 sin detalle', function () {
    PruebaDeFerias::repo()->lanzarEnCrear = true;

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_CUPO)
        ->assertStatus(503)
        ->assertJsonPath('codigo', 'servicio');
});

it('sin maxInscripciones no usa contador', function () {
    unset(PruebaDeFerias::repo()->espejos[FORM_CUPO]['maxInscripciones']);

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion(), FORM_CUPO)->assertCreated();

    expect(PruebaDeFerias::repo()->contadores)->toBe([]);
});
```

Comando: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sinferia tests/Unit/Ferias tests/Feature/Ferias`
Salida esperada: verde, 0 fallos (los tests existentes de `crearInscripcion` siguen verdes tras extraer el helper).
Criterios: commit `feat(ferias): repositorio de formularios con copia cruda y cupo atómico por compare-and-set`.

## Tarea 4: confirmación tras vincular, comprobante sin feria y catálogo

Archivos:
- modificar `app/Http/Controllers/Ferias/ConfirmacionController.php`
- modificar `app/Notifications/NotificacionConVoucher.php`, `app/Notifications/InscripcionRecibida.php`
- modificar `app/Ferias/ProyeccionFeriaPublica.php`, `app/Ferias/Firebase/FirestoreRest.php` (`catalogoFerias`),
  `tests/Fakes/RepositorioFeriasEnMemoria.php` (`catalogoFerias`)
- crear `tests/Feature/Ferias/FormularioSinFeriaConfirmacionTest.php`, `tests/Feature/Ferias/CatalogoFormulariosTest.php`

Cambios:
- `ConfirmacionController::confirmar`: justo después de leer `$enlace`, resolver el destino:
  `$espejo = $this->repo->espejo($feriaId)`; si `FormularioSinFeria::esSinFeria($espejo)` y `vinculadoA` es string con
  `FormularioSinFeria::idValido` ⇒ `$feriaId = $espejo['vinculadoA']`. Cualquier `Throwable` ⇒ `registrar('error', …)`
  y `enlaceInvalido()` (como la lectura de la inscripción). La confirmación, el número y el aviso usan el destino.
- `NotificacionConVoucher`: `private bool $sinFeria = false;` y `protected function esSinFeria(): bool`. En
  `buscarFeria()`, si `feria()` devuelve `null` y `$this->tipo === GeneradorPdf::TIPO_INSCRIPCION`, leer
  `espejo($this->feriaId)`; si `FormularioSinFeria::esSinFeria` ⇒ `$this->sinFeria = true` y devolver
  `['nombre' => <nombre del espejo si es string no vacío>]`. Errores ⇒ el `feriaIlegible` existente. En
  `shouldSend` la condición de normas pasa a `! $this->feriaIlegible && ! $this->sinFeria && NormasComprobante::incompletas($normas)`.
- `InscripcionRecibida::toMail`: si `$this->esSinFeria()` reemplaza `Adjuntamos tu comprobante de inscripción.` por
  `Te avisaremos por correo la fecha y el lugar de la feria.` y devuelve el correo SIN adjunto (no llama a `pdf()`).
- `ProyeccionFeriaPublica::desde(string $feriaId, array $espejo, ?int $inscritos = null, ?\Carbon\CarbonInterface $ahora = null)`:
  tras lo actual, `[$cfg] = ConfiguracionFormulario::desdeArreglo($espejo)`. Si `$cfg === null` ⇒ `abierta=false`,
  `estado='cerrada'` y no expone configuración. Si es válida: por cada clave de `aEspejo()` salvo `maxInscripciones`
  que EXISTA en `$espejo` (no null) se expone su forma normalizada; `abierta` = interruptor && `estadoVentana($ahora ?? now()) === 'abierta'`
  (y `estado` acorde); si `maxInscripciones` está y `$inscritos !== null` ⇒ `cupoDisponible = $inscritos < max`;
  si `($espejo['sinFeria'] ?? null) === true` ⇒ `sinFeria = true`. Nunca se expone `maxInscripciones`, `vinculadoA`
  ni el número de inscritos.
- Catálogo (`FirestoreRest` y doble, mismo cambio): al unir la fuente `ferias/{id}` con el espejo,
  `unset($todosPorId[$id]['sinFeria'])` (con feria ya no es formulario sin feria); al proyectar, si el unido trae
  `maxInscripciones` int ⇒ `$inscritos = $this->contadorDeInscripciones($id)`, y se pasa a `feriaCatalogo`.

Test `tests/Feature/Ferias/FormularioSinFeriaConfirmacionTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Contratos\RepositorioFerias;
use App\Notifications\InscripcionRecibida;
use Illuminate\Notifications\AnonymousNotifiable;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Tests\Fakes\RepositorioFeriasEnMemoria;

const FORM_CONFIRMA = 'Co7fIr3mAr9xYz1QwE5r';
const ID_CONFIRMA = 'aaaaaaaaaaaaaaaaaaa1';

beforeEach(function () {
    Cache::flush();
    $this->repo = new RepositorioFeriasEnMemoria;
    app()->instance(RepositorioFerias::class, $this->repo);
    Notification::fake();
    $this->token = str_repeat('t', 40);
});

/**
 * @return array<string, mixed>
 */
function inscripcionPorConfirmar(string $token): array
{
    return [
        'estado' => 'por_confirmar', 'tokenHash' => hash('sha256', $token),
        'confirmarAntesDe' => now()->addHour()->toIso8601String(),
        'email' => 'ana@correo.cl', 'nombrePersona' => 'Ana Prueba Soto', 'rutId' => '123456785', 'giro' => 'Bazar',
    ];
}

it('tras vincular, el enlace del formulario confirma la copia del destino', function () {
    $this->repo->espejos[FORM_CONFIRMA] = ['nombre' => 'Formulario', 'abierta' => false, 'sinFeria' => true, 'vinculadoA' => 'feria-destino'];
    $this->repo->inscripciones[FORM_CONFIRMA][ID_CONFIRMA] = inscripcionPorConfirmar($this->token);
    $this->repo->inscripciones['feria-destino'][ID_CONFIRMA] = inscripcionPorConfirmar($this->token);

    test()->post('/api/v1/inscripciones/confirmar', ['f' => FORM_CONFIRMA, 'i' => ID_CONFIRMA, 't' => $this->token])
        ->assertOk()
        ->assertViewIs('ferias.confirmada');

    expect($this->repo->inscripciones['feria-destino'][ID_CONFIRMA]['estado'])->toBe('pendiente')
        ->and($this->repo->inscripciones[FORM_CONFIRMA][ID_CONFIRMA]['estado'])->toBe('por_confirmar');
});

it('sin vincular confirma en el propio formulario', function () {
    $this->repo->espejos[FORM_CONFIRMA] = ['nombre' => 'Formulario', 'abierta' => true, 'sinFeria' => true];
    $this->repo->inscripciones[FORM_CONFIRMA][ID_CONFIRMA] = inscripcionPorConfirmar($this->token);

    test()->post('/api/v1/inscripciones/confirmar', ['f' => FORM_CONFIRMA, 'i' => ID_CONFIRMA, 't' => $this->token])
        ->assertOk()
        ->assertViewIs('ferias.confirmada');

    expect($this->repo->inscripciones[FORM_CONFIRMA][ID_CONFIRMA]['estado'])->toBe('pendiente');
});

it('si el espejo no se puede leer, el enlace se trata como inválido', function () {
    $this->repo->lanzarEnEspejo = true;
    $this->repo->inscripciones[FORM_CONFIRMA][ID_CONFIRMA] = inscripcionPorConfirmar($this->token);

    test()->post('/api/v1/inscripciones/confirmar', ['f' => FORM_CONFIRMA, 'i' => ID_CONFIRMA, 't' => $this->token])
        ->assertOk()
        ->assertViewIs('ferias.enlace-invalido');

    expect($this->repo->inscripciones[FORM_CONFIRMA][ID_CONFIRMA]['estado'])->toBe('por_confirmar');
});

it('el correo de inscripción recibida de un formulario sin feria sale sin PDF y con el nombre del formulario', function () {
    $this->repo->espejos[FORM_CONFIRMA] = ['nombre' => 'Feria Navideña 2026', 'abierta' => true, 'sinFeria' => true];
    $this->repo->inscripciones[FORM_CONFIRMA][ID_CONFIRMA] = [
        'estado' => 'pendiente', 'numero' => 'INS-ABC234', 'email' => 'ana@correo.cl',
        'nombrePersona' => 'Ana Prueba Soto', 'rutId' => '123456785', 'giro' => 'Bazar',
    ];

    $aviso = new InscripcionRecibida(FORM_CONFIRMA, ID_CONFIRMA);

    expect($aviso->shouldSend(new AnonymousNotifiable, 'mail'))->toBeTrue();

    $correo = $aviso->toMail(new AnonymousNotifiable);

    expect($correo->subject)->toBe('Inscripción recibida — Feria Navideña 2026')
        ->and($correo->rawAttachments)->toBe([])
        ->and($correo->introLines)->toContain('Te avisaremos por correo la fecha y el lugar de la feria.')
        ->and($this->repo->inscripciones[FORM_CONFIRMA][ID_CONFIRMA])->not->toHaveKey('avisoVoucher');
});

it('una feria normal sin fechas sigue bloqueando el comprobante', function () {
    $this->repo->espejos['f-normal'] = ['nombre' => 'Feria', 'abierta' => true];
    $this->repo->definirFeria('f-normal', ['nombre' => 'Feria']);
    $this->repo->inscripciones['f-normal'][ID_CONFIRMA] = ['estado' => 'pendiente', 'numero' => 'INS-ABC234', 'email' => 'ana@correo.cl'];

    expect((new InscripcionRecibida('f-normal', ID_CONFIRMA))->shouldSend(new AnonymousNotifiable, 'mail'))->toBeFalse();
});
```

Test `tests/Feature/Ferias/CatalogoFormulariosTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Contratos\RepositorioFerias;
use Carbon\CarbonImmutable;
use Tests\Fakes\RepositorioFeriasEnMemoria;

beforeEach(function () {
    config()->set('ferias.tenant_id', 'municipio-graneros');
    $this->travelTo(CarbonImmutable::parse('2026-11-09T12:00:00-03:00'));
    $this->repo = new RepositorioFeriasEnMemoria;
    app()->instance(RepositorioFerias::class, $this->repo);
});

it('lista los formularios sin feria con su definición pública, ventana y cupo', function () {
    $this->repo->espejos = ['FormA' => [
        'nombre' => 'Formulario A', 'abierta' => true, 'sinFeria' => true, 'tenantId' => 'municipio-graneros',
        'preguntas' => [['id' => 'turno', 'etiqueta' => 'Turno', 'tipo' => 'seleccion', 'obligatoria' => true, 'opciones' => ['Mañana']]],
        'camposOpcionales' => ['genero' => false],
        'abreEn' => '2026-11-09T08:00:00-03:00', 'cierraEn' => '2026-11-20T20:00:00-03:00',
        'maxInscripciones' => 3, 'vinculadoA' => 'secreto',
    ]];
    $this->repo->contadores = ['FormA' => 2];

    test()->getJson('/api/v1/ferias')
        ->assertOk()
        ->assertJsonPath('data.0.feriaId', 'FormA')
        ->assertJsonPath('data.0.sinFeria', true)
        ->assertJsonPath('data.0.abierta', true)
        ->assertJsonPath('data.0.cupoDisponible', true)
        ->assertJsonPath('data.0.abreEn', '2026-11-09T11:00:00+00:00')
        ->assertJsonPath('data.0.cierraEn', '2026-11-20T23:00:00+00:00')
        ->assertJsonPath('data.0.camposOpcionales', ['edad' => true, 'genero' => false])
        ->assertJsonPath('data.0.preguntas.0.id', 'turno')
        ->assertJsonMissingPath('data.0.maxInscripciones')
        ->assertJsonMissingPath('data.0.vinculadoA');

    $this->repo->contadores = ['FormA' => 3];
    test()->getJson('/api/v1/ferias')->assertJsonPath('data.0.cupoDisponible', false);
});

it('fuera de ventana o con configuración corrupta aparece cerrado', function () {
    $this->repo->espejos = [
        'FormB' => ['nombre' => 'B', 'abierta' => true, 'sinFeria' => true, 'tenantId' => 'municipio-graneros', 'abreEn' => '2026-11-10T08:00:00-03:00'],
        'FormC' => ['nombre' => 'C', 'abierta' => true, 'sinFeria' => true, 'tenantId' => 'municipio-graneros', 'preguntas' => 'x'],
    ];

    test()->getJson('/api/v1/ferias')
        ->assertOk()
        ->assertJsonPath('data.0.feriaId', 'FormB')
        ->assertJsonPath('data.0.abierta', false)
        ->assertJsonPath('data.0.estado', 'cerrada')
        ->assertJsonPath('data.1.feriaId', 'FormC')
        ->assertJsonPath('data.1.abierta', false)
        ->assertJsonMissingPath('data.1.preguntas');
});

it('con la feria creada con el mismo ID deja de ser sinFeria; sin configuración no agrega claves nuevas', function () {
    $this->repo->espejos = ['FormD' => ['nombre' => 'D', 'abierta' => true, 'sinFeria' => true, 'tenantId' => 'municipio-graneros']];
    $this->repo->definirFeria('FormD', ['nombre' => 'D', 'activa' => true, 'tenantId' => 'municipio-graneros']);

    test()->getJson('/api/v1/ferias')
        ->assertOk()
        ->assertJsonPath('data.0.feriaId', 'FormD')
        ->assertJsonMissingPath('data.0.sinFeria')
        ->assertJsonMissingPath('data.0.preguntas')
        ->assertJsonMissingPath('data.0.camposOpcionales')
        ->assertJsonMissingPath('data.0.cupoDisponible');
});

it('no lista formularios de otro tenant', function () {
    $this->repo->espejos = ['FormE' => ['nombre' => 'E', 'abierta' => true, 'sinFeria' => true, 'tenantId' => 'otro']];

    test()->getJson('/api/v1/ferias')->assertOk()->assertJsonCount(0, 'data');
});
```

Nota para el constructor: el orden del catálogo es `[activa, nombre, feriaId]`; en el segundo test B y C están activas
por omisión y «B» < «C». Si el orden real difiere, detente y repórtalo (no cambies el test).

Comando: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sinferia tests/Feature/Ferias tests/Unit/Ferias`
Salida esperada: verde, 0 fallos (incluye `CatalogoApiTest`, `ProyeccionFeriaPublicaTest`, `VoucherCorreoTest`,
`ConfirmacionControllerTest`, `DobleOptInTest` sin cambios).
Criterios: commit `feat(ferias): confirmación tras vincular, comprobante sin feria y catálogo de formularios`.

## Tarea 5: comandos artisan y documentación del contrato

Archivos:
- crear `app/Console/Commands/FormularioCrear.php`, `FormularioConfigurar.php`, `FormularioEstado.php`,
  `FormularioVincular.php`, `FormularioInscritos.php` (autodescubiertos como los demás de `app/Console/Commands`)
- crear `app/Ferias/LectorConfigFormulario.php` (lee `--config`)
- crear `docs/FORMULARIO-SIN-FERIA.md`
- crear `tests/Feature/Ferias/ComandosFormularioTest.php`

Reglas comunes: inyectan `RepositorioFerias`; exigen `config('ferias.tenant_id')` no vacío (si no:
`FERIAS_TENANT_ID no está configurado.` y salida 1); todo ID pasa por `FormularioSinFeria::idValido` antes de tocar
Firestore (si no: `Identificador inválido.`, salida 1); el tenant del documento se comprueba con
`FormularioSinFeria::delTenant(array_merge($espejo, $feria ?? []))`; la salida y el registro llevan solo IDs,
conteos y estados (`Log::info('ferias.formulario', ['accion' => …, 'formulario' => …, …conteos])`); nunca nombres,
correos, RUT ni respuestas. Errores de Firestore ⇒ `No se pudo hablar con Firestore.` y salida 1.

`LectorConfigFormulario::leer(string $ruta): array{0: ConfiguracionFormulario|null, 1: array<string, string>}`:
archivo regular legible, extensión `.json`, ≤ 65 536 bytes, `json_decode(..., true, 32, JSON_THROW_ON_ERROR)` que sea
objeto (no lista); después `ConfiguracionFormulario::desdeArreglo($datos, estricto: true)`. Cualquier fallo ⇒
`[null, ['config' => '<motivo>']]`.

- `ferias:formulario-crear {nombre} {--abrir} {--config=}`: nombre recortado de 3..120 sin caracteres de control
  (si no ⇒ salida 1). Espejo: `nombre`, `abierta` (= `--abrir`), `sinFeria: true`, `tenantId` y `municipioId` = tenant,
  `tiposProcedencia: ['Otra Comuna']`, `rubros: []`, más `aEspejo()` (de `--config` o de `desdeArreglo([])`).
  `crearEspejo(FormularioSinFeria::nuevoId(), …)`; si devuelve false reintenta con otro ID (3 veces, luego salida 1).
  Imprime `Formulario creado: <id>` y, con `sitio.ferias.url_formulario` no vacío, `URL: <base>/inscripcion/<id>`;
  si no, `Ruta: /inscripcion/<id>`.
- `ferias:formulario-configurar {formId} {--config=}`: `--config` obligatorio. Espejo debe existir y ser del tenant.
  Si `estadosDeInscripciones($formId) !== []`, `cambiosIncompatibles(actual, nueva)` no vacío ⇒ imprime cada línea y
  salida 1 sin escribir. Si no, `actualizarEspejo($formId, $nueva->aEspejo(), ConfiguracionFormulario::CLAVES)` e
  imprime `Configuración actualizada: <formId>`. Sirve también para espejos de ferias normales.
- `ferias:formulario-estado {formId} {--abrir} {--cerrar}`: exactamente una opción; espejo existente y del tenant;
  `--abrir` sobre un espejo con `vinculadoA` ⇒ salida 1. `actualizarEspejo($formId, ['abierta' => …], ['abierta'])`;
  imprime `Formulario <formId>: abierto|cerrado`.
- `ferias:formulario-vincular {formId} {feriaId} {--dry-run}`: valida, en este orden y sin escribir si falla:
  IDs válidos y distintos; espejo origen existe, `sinFeria`, del tenant; `feria($formId) === null`; `vinculadoA`
  ausente o igual a `feriaId`; `feria($feriaId)` existe y `delTenant(array_merge(espejo($feriaId) ?? [], feria))`.
  `estadosDeInscripciones($formId)` ⇒ con `--dry-run` imprime `Inscripciones a copiar: N` y termina (0). Si no:
  primero `actualizarEspejo($formId, ['abierta' => false, 'vinculadoA' => $feriaId], ['abierta', 'vinculadoA'])`,
  luego `copiarInscripcion` por cada ID e imprime `Copiadas: a`, `Ya copiadas: b`, `Conflictos: c`,
  `Sin origen: d` y una línea `Conflicto: <id>` por conflicto. Salida 0 si `c === 0`, si no 1.
- `ferias:formulario-inscritos {formId}`: espejo del tenant; imprime `Total: N`, una línea `<estado>: n` por estado
  (ordenados por nombre; vacío como `sin_estado`), `Confirmadas: n` (estados en `ReenvioDeCorreo::ESTADOS_CONFIRMADOS`)
  y, si hay `maxInscripciones`, `Cupo: <contador>/<max>`.

`docs/FORMULARIO-SIN-FERIA.md` debe contener: (1) qué es y los dos caminos — crear la feria en el panel con el MISMO
ID (no hace falta vincular; solo si el panel permite fijar el ID) o `formulario-vincular`; (2) cada comando con
ejemplo; (3) campos del espejo (`sinFeria`, `abierta`, `nombre`, `tenantId`/`municipioId`, `tiposProcedencia`,
`vinculadoA`); (4) el contrato de configuración con este JSON Schema literal; (5) el cuerpo de la inscripción
(`respuestas: {<id>: valor}`) y los errores (`respuestas.<id>`, `comuna_no_permitida`, `cerrada` con sus tres
mensajes, `cupo_inscripciones_agotado` 409); (6) campos del catálogo (`sinFeria`, `abreEn`, `cierraEn`,
`cupoDisponible`, `camposOpcionales`, `preguntas`, `comunasPermitidas`, `comunasExcluidas`); (7) límites conocidos:
el contador no baja con la purga ni con anulaciones; vincular no suma al contador del destino; los originales no se
borran (limpieza manual: borrar `ferias/{formId}/inscripciones/*` con su `privado/contacto` y el espejo cuando ya
no haya confirmaciones pendientes, tras verificar los conteos con `formulario-inscritos` en ambos IDs); el panel
puede reescribir el espejo de ferias normales y perder la configuración; la lista negra puede rechazar etiquetas
legítimas («¿Cuenta con toldo?» ⇒ «¿Tiene toldo?»); con contención alta (>1 alta/segundo sostenida en un mismo
formulario con cupo) aparecen 503 por reintentos.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ConfiguracionFormulario",
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "camposOpcionales": {
      "type": "object",
      "additionalProperties": false,
      "properties": { "edad": { "type": "boolean" }, "genero": { "type": "boolean" } }
    },
    "preguntas": {
      "type": "array",
      "maxItems": 8,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["id", "etiqueta", "tipo"],
        "properties": {
          "id": { "type": "string", "pattern": "^[a-z][a-z0-9_]{1,31}$" },
          "etiqueta": { "type": "string", "minLength": 1, "maxLength": 120 },
          "tipo": { "enum": ["texto", "numero", "seleccion", "sino"] },
          "obligatoria": { "type": "boolean", "default": false },
          "opciones": { "type": "array", "minItems": 1, "maxItems": 20, "uniqueItems": true, "items": { "type": "string", "minLength": 1, "maxLength": 80 } },
          "max": { "type": "integer", "minimum": 0 }
        }
      }
    },
    "comunasPermitidas": { "type": "array", "minItems": 1, "uniqueItems": true, "items": { "type": "string", "pattern": "^[0-9]{5}$" } },
    "comunasExcluidas": { "type": "array", "uniqueItems": true, "items": { "type": "string", "pattern": "^[0-9]{5}$" }, "default": ["06106"] },
    "abreEn": { "type": "string", "format": "date-time" },
    "cierraEn": { "type": "string", "format": "date-time" },
    "maxInscripciones": { "type": "integer", "minimum": 1, "maximum": 100000 }
  }
}
```

Bajo el schema, en texto: `opciones` solo y obligatoria en `seleccion`; `max` = largo máximo en `texto` (1..200,
omisión 200) y valor máximo en `numero` (0..1 000 000), prohibido en los otros; ids únicos; lista negra de palabras;
fechas con zona; `cierraEn > abreEn`; valor de respuesta por tipo: texto (string), numero (entero ≥ 0), seleccion
(una opción exacta), sino (booleano).

Test `tests/Feature/Ferias/ComandosFormularioTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Contratos\RepositorioFerias;
use Illuminate\Support\Facades\Artisan;
use Tests\Fakes\RepositorioFeriasEnMemoria;

const FORM_COMANDOS = 'Fo4mUl4r1oCmd0000000';

beforeEach(function () {
    config()->set('ferias.tenant_id', 'municipio-graneros');
    config()->set('sitio.ferias.url_formulario', 'https://ferias.example.gob');
    app()->instance(RepositorioFerias::class, new RepositorioFeriasEnMemoria);
});

function repoDeComandos(): RepositorioFeriasEnMemoria
{
    /** @var RepositorioFeriasEnMemoria $repo */
    $repo = app(RepositorioFerias::class);

    return $repo;
}

/**
 * @param  array<string, mixed>  $datos
 */
function archivoDeConfig(array $datos): string
{
    $ruta = sys_get_temp_dir().'/cfg-'.bin2hex(random_bytes(6)).'.json';
    file_put_contents($ruta, json_encode($datos, JSON_THROW_ON_ERROR));

    return $ruta;
}

/**
 * @param  array<string, mixed>  $extra
 */
function espejoDeComandos(array $extra = []): void
{
    repoDeComandos()->espejos[FORM_COMANDOS] = array_merge([
        'nombre' => 'Formulario', 'abierta' => true, 'sinFeria' => true,
        'tenantId' => 'municipio-graneros', 'municipioId' => 'municipio-graneros',
    ], $extra);
}

it('crear escribe el espejo sin feria e imprime el ID y la URL', function () {
    $codigo = Artisan::call('ferias:formulario-crear', ['nombre' => 'Feria Navideña 2026', '--abrir' => true]);
    $salida = Artisan::output();
    $espejos = repoDeComandos()->espejos;
    $id = (string) array_key_first($espejos);

    expect($codigo)->toBe(0)
        ->and($espejos)->toHaveCount(1)
        ->and($id)->toMatch('/^[A-Za-z0-9]{20}$/')
        ->and($salida)->toContain('Formulario creado: '.$id)
        ->and($salida)->toContain('URL: https://ferias.example.gob/inscripcion/'.$id)
        ->and($espejos[$id])->toMatchArray([
            'nombre' => 'Feria Navideña 2026', 'abierta' => true, 'sinFeria' => true,
            'tenantId' => 'municipio-graneros', 'municipioId' => 'municipio-graneros',
            'tiposProcedencia' => ['Otra Comuna'], 'rubros' => [],
            'camposOpcionales' => ['edad' => true, 'genero' => true], 'preguntas' => [], 'comunasExcluidas' => ['06106'],
        ])
        ->and(repoDeComandos()->ferias)->toBe([]);
});

it('crear sin URL configurada imprime la ruta, y sin --abrir queda cerrado con la config validada', function () {
    config()->set('sitio.ferias.url_formulario', '');
    $config = archivoDeConfig([
        'preguntas' => [['id' => 'turno', 'etiqueta' => 'Turno', 'tipo' => 'seleccion', 'obligatoria' => true, 'opciones' => ['Mañana', 'Tarde']]],
        'maxInscripciones' => 100,
    ]);

    $codigo = Artisan::call('ferias:formulario-crear', ['nombre' => 'Feria X', '--config' => $config]);
    $id = (string) array_key_first(repoDeComandos()->espejos);

    expect($codigo)->toBe(0)
        ->and(Artisan::output())->toContain('Ruta: /inscripcion/'.$id)
        ->and(repoDeComandos()->espejos[$id]['abierta'])->toBeFalse()
        ->and(repoDeComandos()->espejos[$id]['maxInscripciones'])->toBe(100)
        ->and(repoDeComandos()->espejos[$id]['preguntas'][0]['id'])->toBe('turno');
});

it('crear rechaza configuración inválida, archivo no JSON, nombre inválido o falta de tenant, sin escribir', function () {
    expect(Artisan::call('ferias:formulario-crear', ['nombre' => 'Feria', '--config' => archivoDeConfig(['preguntas' => [['id' => 'rut', 'etiqueta' => 'RUT', 'tipo' => 'texto']]])]))->toBe(1)
        ->and(Artisan::output())->toContain('preguntas.0.id');

    $txt = sys_get_temp_dir().'/cfg-'.bin2hex(random_bytes(6)).'.txt';
    file_put_contents($txt, '{}');
    expect(Artisan::call('ferias:formulario-crear', ['nombre' => 'Feria', '--config' => $txt]))->toBe(1)
        ->and(Artisan::call('ferias:formulario-crear', ['nombre' => 'Feria', '--config' => '/no/existe.json']))->toBe(1)
        ->and(Artisan::call('ferias:formulario-crear', ['nombre' => "Fe\x07ria"]))->toBe(1)
        ->and(Artisan::call('ferias:formulario-crear', ['nombre' => '  ']))->toBe(1);

    config()->set('ferias.tenant_id', null);
    expect(Artisan::call('ferias:formulario-crear', ['nombre' => 'Feria']))->toBe(1)
        ->and(repoDeComandos()->espejos)->toBe([]);
});

it('estado abre y cierra solo espejos válidos del tenant', function () {
    espejoDeComandos(['abierta' => false]);

    expect(Artisan::call('ferias:formulario-estado', ['formId' => FORM_COMANDOS, '--abrir' => true]))->toBe(0)
        ->and(repoDeComandos()->espejos[FORM_COMANDOS]['abierta'])->toBeTrue()
        ->and(Artisan::call('ferias:formulario-estado', ['formId' => FORM_COMANDOS, '--cerrar' => true]))->toBe(0)
        ->and(repoDeComandos()->espejos[FORM_COMANDOS]['abierta'])->toBeFalse()
        ->and(Artisan::call('ferias:formulario-estado', ['formId' => FORM_COMANDOS, '--abrir' => true, '--cerrar' => true]))->toBe(1)
        ->and(Artisan::call('ferias:formulario-estado', ['formId' => FORM_COMANDOS]))->toBe(1)
        ->and(Artisan::call('ferias:formulario-estado', ['formId' => '../x', '--abrir' => true]))->toBe(1)
        ->and(Artisan::call('ferias:formulario-estado', ['formId' => 'NoExiste', '--abrir' => true]))->toBe(1);

    espejoDeComandos(['abierta' => false, 'tenantId' => 'otro', 'municipioId' => 'otro']);
    expect(Artisan::call('ferias:formulario-estado', ['formId' => FORM_COMANDOS, '--abrir' => true]))->toBe(1)
        ->and(repoDeComandos()->espejos[FORM_COMANDOS]['abierta'])->toBeFalse();

    espejoDeComandos(['abierta' => false, 'vinculadoA' => 'feria-destino']);
    expect(Artisan::call('ferias:formulario-estado', ['formId' => FORM_COMANDOS, '--abrir' => true]))->toBe(1)
        ->and(repoDeComandos()->espejos[FORM_COMANDOS]['abierta'])->toBeFalse();
});

it('configurar cambia la configuración y protege lo ya respondido', function () {
    espejoDeComandos([
        'maxInscripciones' => 10,
        'preguntas' => [['id' => 'turno', 'etiqueta' => 'Turno', 'tipo' => 'seleccion', 'obligatoria' => false, 'opciones' => ['Mañana', 'Tarde']]],
    ]);

    expect(Artisan::call('ferias:formulario-configurar', ['formId' => FORM_COMANDOS, '--config' => archivoDeConfig(['preguntas' => []])]))->toBe(0)
        ->and(repoDeComandos()->espejos[FORM_COMANDOS]['preguntas'])->toBe([])
        ->and(repoDeComandos()->espejos[FORM_COMANDOS])->not->toHaveKey('maxInscripciones')
        ->and(repoDeComandos()->espejos[FORM_COMANDOS]['nombre'])->toBe('Formulario');

    $turno = ['id' => 'turno', 'etiqueta' => 'Turno', 'tipo' => 'seleccion', 'obligatoria' => false, 'opciones' => ['Mañana', 'Tarde']];
    expect(Artisan::call('ferias:formulario-configurar', ['formId' => FORM_COMANDOS, '--config' => archivoDeConfig(['preguntas' => [$turno]])]))->toBe(0);

    repoDeComandos()->inscripciones[FORM_COMANDOS]['aaaaaaaaaaaaaaaaaaa1'] = ['estado' => 'pendiente'];

    expect(Artisan::call('ferias:formulario-configurar', ['formId' => FORM_COMANDOS, '--config' => archivoDeConfig(['preguntas' => []])]))->toBe(1)
        ->and(Artisan::output())->toContain('turno: se eliminó')
        ->and(repoDeComandos()->espejos[FORM_COMANDOS]['preguntas'][0]['id'])->toBe('turno');

    $toldo = ['id' => 'toldo', 'etiqueta' => 'Toldo', 'tipo' => 'sino', 'obligatoria' => false];
    expect(Artisan::call('ferias:formulario-configurar', ['formId' => FORM_COMANDOS, '--config' => archivoDeConfig(['preguntas' => [$turno, $toldo]])]))->toBe(0)
        ->and(repoDeComandos()->espejos[FORM_COMANDOS]['preguntas'])->toHaveCount(2)
        ->and(Artisan::call('ferias:formulario-configurar', ['formId' => FORM_COMANDOS]))->toBe(1);
});

it('inscritos muestra conteos por estado sin datos personales', function () {
    espejoDeComandos(['maxInscripciones' => 50]);
    repoDeComandos()->contadores[FORM_COMANDOS] = 3;
    repoDeComandos()->inscripciones[FORM_COMANDOS] = [
        'aaaaaaaaaaaaaaaaaaa1' => ['estado' => 'por_confirmar', 'email' => 'ana@correo.cl', 'nombrePersona' => 'Ana Soto'],
        'aaaaaaaaaaaaaaaaaaa2' => ['estado' => 'pendiente', 'email' => 'b@correo.cl'],
        'aaaaaaaaaaaaaaaaaaa3' => ['estado' => 'asignado'],
    ];

    expect(Artisan::call('ferias:formulario-inscritos', ['formId' => FORM_COMANDOS]))->toBe(0);
    $salida = Artisan::output();

    expect($salida)->toContain('Total: 3')
        ->and($salida)->toContain('por_confirmar: 1')
        ->and($salida)->toContain('pendiente: 1')
        ->and($salida)->toContain('Confirmadas: 2')
        ->and($salida)->toContain('Cupo: 3/50')
        ->and($salida)->not->toContain('ana@correo.cl')
        ->and($salida)->not->toContain('Ana Soto');
});

it('vincular copia, marca el espejo, no pisa conflictos y es idempotente', function () {
    espejoDeComandos();
    $repo = repoDeComandos();
    $repo->definirFeria('feria-destino', ['activa' => true, 'municipioId' => 'municipio-graneros']);
    $repo->inscripciones[FORM_COMANDOS] = [
        'aaaaaaaaaaaaaaaaaaa1' => ['estado' => 'pendiente', 'email' => 'ana@correo.cl'],
        'aaaaaaaaaaaaaaaaaaa2' => ['estado' => 'por_confirmar', 'email' => 'b@correo.cl'],
    ];
    $repo->inscripciones['feria-destino'] = ['aaaaaaaaaaaaaaaaaaa2' => ['estado' => 'pendiente', 'email' => 'otra@correo.cl']];

    $codigo = Artisan::call('ferias:formulario-vincular', ['formId' => FORM_COMANDOS, 'feriaId' => 'feria-destino']);
    $salida = Artisan::output();

    expect($codigo)->toBe(1)
        ->and($salida)->toContain('Copiadas: 1')
        ->and($salida)->toContain('Conflictos: 1')
        ->and($salida)->toContain('Conflicto: aaaaaaaaaaaaaaaaaaa2')
        ->and($salida)->not->toContain('@correo.cl')
        ->and($repo->inscripciones['feria-destino']['aaaaaaaaaaaaaaaaaaa1'])->toBe(['estado' => 'pendiente', 'email' => 'ana@correo.cl'])
        ->and($repo->inscripciones['feria-destino']['aaaaaaaaaaaaaaaaaaa2']['email'])->toBe('otra@correo.cl')
        ->and($repo->inscripciones[FORM_COMANDOS])->toHaveCount(2)
        ->and($repo->espejos[FORM_COMANDOS]['abierta'])->toBeFalse()
        ->and($repo->espejos[FORM_COMANDOS]['vinculadoA'])->toBe('feria-destino');

    unset($repo->inscripciones['feria-destino']['aaaaaaaaaaaaaaaaaaa2']);
    expect(Artisan::call('ferias:formulario-vincular', ['formId' => FORM_COMANDOS, 'feriaId' => 'feria-destino']))->toBe(0);
    $salida = Artisan::output();

    expect($salida)->toContain('Copiadas: 1')
        ->and($salida)->toContain('Ya copiadas: 1')
        ->and($salida)->toContain('Conflictos: 0')
        ->and($repo->inscripciones['feria-destino'])->toHaveCount(2);
});

it('vincular con --dry-run no escribe nada', function () {
    espejoDeComandos();
    repoDeComandos()->definirFeria('feria-destino', ['activa' => true, 'municipioId' => 'municipio-graneros']);
    repoDeComandos()->inscripciones[FORM_COMANDOS] = ['aaaaaaaaaaaaaaaaaaa1' => ['estado' => 'pendiente']];

    expect(Artisan::call('ferias:formulario-vincular', ['formId' => FORM_COMANDOS, 'feriaId' => 'feria-destino', '--dry-run' => true]))->toBe(0)
        ->and(Artisan::output())->toContain('Inscripciones a copiar: 1')
        ->and(repoDeComandos()->espejos[FORM_COMANDOS]['abierta'])->toBeTrue()
        ->and(repoDeComandos()->espejos[FORM_COMANDOS])->not->toHaveKey('vinculadoA')
        ->and(repoDeComandos()->inscripciones)->not->toHaveKey('feria-destino');
});

it('vincular rechaza destinos y orígenes inválidos sin escribir', function () {
    espejoDeComandos();
    repoDeComandos()->inscripciones[FORM_COMANDOS] = ['aaaaaaaaaaaaaaaaaaa1' => ['estado' => 'pendiente']];
    repoDeComandos()->definirFeria('feria-otra', ['activa' => true, 'municipioId' => 'otro']);

    expect(Artisan::call('ferias:formulario-vincular', ['formId' => FORM_COMANDOS, 'feriaId' => 'no-existe']))->toBe(1)
        ->and(Artisan::call('ferias:formulario-vincular', ['formId' => FORM_COMANDOS, 'feriaId' => 'feria-otra']))->toBe(1)
        ->and(Artisan::call('ferias:formulario-vincular', ['formId' => FORM_COMANDOS, 'feriaId' => FORM_COMANDOS]))->toBe(1)
        ->and(Artisan::call('ferias:formulario-vincular', ['formId' => FORM_COMANDOS, 'feriaId' => '../x']))->toBe(1);

    repoDeComandos()->definirFeria('feria-destino', ['activa' => true, 'municipioId' => 'municipio-graneros']);
    espejoDeComandos(['vinculadoA' => 'feria-tercera']);
    expect(Artisan::call('ferias:formulario-vincular', ['formId' => FORM_COMANDOS, 'feriaId' => 'feria-destino']))->toBe(1);

    espejoDeComandos(['sinFeria' => false]);
    expect(Artisan::call('ferias:formulario-vincular', ['formId' => FORM_COMANDOS, 'feriaId' => 'feria-destino']))->toBe(1);

    espejoDeComandos();
    repoDeComandos()->definirFeria(FORM_COMANDOS, ['activa' => true, 'municipioId' => 'municipio-graneros']);
    expect(Artisan::call('ferias:formulario-vincular', ['formId' => FORM_COMANDOS, 'feriaId' => 'feria-destino']))->toBe(1)
        ->and(repoDeComandos()->inscripciones)->not->toHaveKeys(['feria-destino', 'feria-otra'])
        ->and(repoDeComandos()->espejos[FORM_COMANDOS])->not->toHaveKey('vinculadoA');
});
```

Comando: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sinferia tests/Feature/Ferias/ComandosFormularioTest.php`
Salida esperada: verde, 0 fallos. Además `grep -c "additionalProperties" docs/FORMULARIO-SIN-FERIA.md` ≥ 3.
Criterios: commit `feat(ferias): comandos para crear, configurar, abrir, vincular y contar formularios sin feria`.

## Tarea 6: verificación final

Sin código nuevo salvo correcciones de lo que estos comandos encuentren (cada corrección con su commit).

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh api-formulario-sin-feria final 'TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sinferia'
bash $S/verificar.sh api-formulario-sin-feria final 'imagen=$(docker inspect ferias-api-graneros-app-frankenphp --format "{{.Config.Image}}"); docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/var/www/html -v /home/cesar/Dev/muni/ferias-api-graneros/vendor:/var/www/html/vendor:ro -w /var/www/html --entrypoint php "$imagen" -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh api-formulario-sin-feria final 'TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sinferia --pint'
bash $S/verificar.sh api-formulario-sin-feria final 'red-team-fuzzer .'
bash $S/verificar.sh api-formulario-sin-feria final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh api-formulario-sin-feria final 'git grep -nE "Log::(info|warning|error)\(.*(email|rut|nombrePersona|telefono|respuestas)" -- app/Console/Commands/Formulario*.php app/Ferias/ConfiguracionFormulario.php; test $? -eq 1'
```

Salida esperada: suite completa verde; PHPStan `[OK] No errors`; Pint sin cambios; los dos escáneres con exit 0;
el `git grep` sin coincidencias (exit 0 del `test`).
Criterios: `git status` limpio salvo `.superpowers/`; el diff toca solo los archivos listados en las tareas;
`sesion soltar .`.

## Fuera de alcance

- UI del panel (venta-puestos) para crear, configurar, abrir y vincular formularios: va en un plan posterior.
- Render de `preguntas`/`camposOpcionales`/comunas en el formulario público del front (plan aparte de frontend que
  consume `docs/FORMULARIO-SIN-FERIA.md`), y que el panel preserve las claves de configuración al reescribir espejos.
- Reglas de Firestore (`app/firestore.rules` de venta-puestos) para `ferias/{id}/contadores`: la API usa la cuenta
  de servicio; los clientes no necesitan leerlo.
- Borrado automático de los originales tras vincular, descuento del contador al purgar o anular, y suma del
  contador en el destino al vincular.
- Unicidad por RUT (decisión vigente del controlador).
- Endpoints HTTP nuevos: todo lo administrativo es por artisan.

PLAN_LISTO
