# ruta-compartida — la retención y la supresión no borran un documento que usa otra fila

Repo `hefesto-laravel-shared`, rama `bugfix/claude-ruta-compartida` desde `origin/develop`. **Base: `c7da4a3`**.
**Zona sensible**: borrado de evidencia de la Ley 21.719. Es compuerta de merge de `hefesto-laravel-ui` #21 (S3,
decisión de dev-8e) y responde la objeción 4 de la crítica de Codex de `arcop-acreditacion-path-r2`. Construye
**Codex en sandbox**, o sonnet si Codex no tiene cuota, y se declara. Un script determinista corre los `verificar.sh` y
hace el commit (opción B). Revisa **otra casa que Codex** (Gemini, o Claude si no hay); en zona sensible, la
aprobación queda provisional hasta `confirmar`.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Antes de la Tarea 1, el script corre
`test -x "$S/verificar.sh"`. Si falla, escribe `bloqueo.md` y PARA.

**Sellado con la excepción de Brain del 4-dic:** agy sin sesión, Copilot sin respuesta y DeepSeek con 402. Lleva la
crítica de Codex registrada, con el veredicto anexado, y `ARQ_CRITICA_PLAN=0`.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Datos de cliente: no

Los tests usan `PersonaDePrueba`, con RUT y nombres inventados, y un disco local temporal.

## Diagnóstico

1. **Lo que ya cubre `develop` (PR #12):** `Bitacora::exigirRutasValidas()` (`src/Privacidad/Bitacora.php:450`) y
   `suprimirArchivos()` (`:658`) validan la **forma** de cada ruta con `RutaDeEvidencia::resolverEn()`: sin `..`, sin
   ruta absoluta, dentro de la raíz y del prefijo. Una ruta inválida lanza `RutaDeEvidenciaInvalida`, y
   `AplicarRetencion` (`src/Privacidad/AplicarRetencion.php:186-196`) salta a ese titular antes de hablar con el
   maestro y lo cuenta en `rutas_invalidas`.
2. **Lo que falta: una ruta bien formada que pertenece a otra fila.** Si la fila de un titular A guarda la ruta del
   documento de un titular B (por ejemplo `consentimientos/1.pdf`), la ruta pasa la validación de forma. Entonces
   `suprimirArchivos()` (`Bitacora.php:673-715`) borra el documento de B al desvincular a A, y eso ocurre por retención
   (`AplicarRetencion`) o por supresión (`Supresiones.php:279`). Es el caso de la «ruta contaminada» del hallazgo S3.
   En `hefesto-laravel-ui`, #21 cierra la entrada por el panel y `yaLaUsaOtraFila()` frena la supresión pedida desde el
   panel. La retención no pasa por el panel, y por eso la protección tiene que estar en el módulo.
3. **Cómo se compara.** Las cuatro rutas pasan por `RutaDeEvidencia` al escribirse:
   - `respuesta_path`, en `Solicitudes.php:182-185` (`RutaDeEvidencia::opcional`);
   - `evidencia_path`, en `Consentimientos.php:80-85` (`opcional`);
   - `acreditacion_path` de las dos tablas, en `Solicitudes.php:257-268` y `Consentimientos.php:233-244` (`validar`).

   Además, `resolverEn()` rechaza las formas no canónicas (segmentos vacíos, `.`, `..` y barras invertidas). Por eso
   `a//b.pdf` o `a/./b.pdf` no pueden llegar a compararse. Para filas manipuladas por SQL, la comparación la hace la
   base con `WHERE columna = ?`, y eso **nunca da menos coincidencias que la igualdad byte a byte**:
   - SQLite y PostgreSQL comparan byte a byte con la colación por omisión;
   - MariaDB, con `utf8mb4_*_ci` y `PAD SPACE`, iguala además mayúsculas y espacios finales.

   El error posible es bloquear de más (fallo cerrado), nunca borrar de más. En discos que distinguen mayúsculas y no
   normalizan Unicode (local Linux, S3), dos cadenas distintas byte a byte son dos archivos distintos.
4. **Qué cuenta como «otra fila»:** cualquier fila de `Bitacora::ARCHIVOS` (las dos tablas y sus dos columnas de ruta)
   cuyo `titular_type` o `titular_id` no sea el del titular, incluidas las que tienen `titular_id` nulo (anonimizadas;
   la columna es `string(64)` anulable desde `2026_08_24_000001_admitir_titulares_con_clave_no_numerica.php:52`).
   `titular_type` sale de `morphs()` y es NOT NULL (`2026_08_13_000003…:13`, `2026_08_13_000004…:14`): la guarda
   igual cubre el nulo, pero el test no lo puede escribir. Que el mismo titular repita la ruta en dos de sus filas (el mismo documento para dos consentimientos) es
   legítimo y sigue permitido.

## Corrección elegida: fallo cerrado con un motivo nuevo

Se agrega el motivo `RutaDeEvidenciaInvalida::COMPARTIDA_CON_OTRA_FILA`. Así entra al flujo de fallo cerrado que ya
existe:
- `desvincular()` no borra nada y revierte;
- `AplicarRetencion` salta al titular, no le habla al maestro y lo cuenta en `rutas_invalidas`;
- `Supresiones` no da la supresión por cumplida.

No se crea ninguna excepción nueva ni ninguna rama nueva en los llamadores. Se descartó la alternativa de no borrar el
archivo y anular la ruta igual: dejaría la supresión del titular A «cumplida» sin que nadie revise por qué su fila
apuntaba a un documento ajeno.

## Patrones de diseño (Refactoring Guru)

No aplica: es una guarda más dentro del método que ya valida, con un motivo más en un enum de constantes que ya existe.

## Tarea 1 — Una ruta compartida con otra fila no se borra

**Archivos:** `src/Privacidad/RutaDeEvidenciaInvalida.php`, `src/Privacidad/Bitacora.php`,
`tests/Privacidad/RutaCompartidaTest.php` (nuevo) y `CHANGELOG.md`. Nada más.

### Paso 1a — el test (rojo)

`tests/Privacidad/RutaCompartidaTest.php`, tal cual:

```php
<?php

use Hefesto\Shared\Privacidad\AplicarRetencion;
use Hefesto\Shared\Privacidad\BaseLicitud;
use Hefesto\Shared\Privacidad\Bitacora;
use Hefesto\Shared\Privacidad\Consentimientos;
use Hefesto\Shared\Privacidad\Contratos\PropagaSupresion;
use Hefesto\Shared\Privacidad\Contratos\ResuelveTitularesVencidos;
use Hefesto\Shared\Privacidad\Contratos\TitularDeDatos;
use Hefesto\Shared\Privacidad\MedioDeConsentimiento;
use Hefesto\Shared\Privacidad\Modelos\Consentimiento;
use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;
use Hefesto\Shared\Privacidad\Modelos\Finalidad;
use Hefesto\Shared\Privacidad\ResultadoDePropagacion;
use Hefesto\Shared\Privacidad\RutaDeEvidenciaInvalida;
use Hefesto\Shared\Tests\Privacidad\Fixtures\PersonaDePrueba;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\ResultadoVerificacion;
use Hefesto\Shared\Privacidad\Solicitudes;
use Hefesto\Shared\Privacidad\Supresiones;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Str;

/**
 * ruta-compartida (4-dic): la fila de la primera persona guarda la ruta del
 * documento de la segunda. La ruta tiene forma válida, así que solo la frena
 * mirar quién más la usa. Borrarla al suprimir a la primera destruía la
 * evidencia de la segunda (hallazgo S3, la «ruta contaminada»).
 */
beforeEach(function () {
    $this->base = sys_get_temp_dir().'/privacidad-ruta-compartida-'.Str::random(8);
    $this->raiz = $this->base.'/raiz';
    mkdir($this->raiz.'/consentimientos', 0755, true);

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

    Finalidad::create([
        'sistema' => 'clientes',
        'codigo' => 'atencion',
        'nombre' => 'Atención de casos',
        'base_licitud' => BaseLicitud::FuncionLegal,
        'norma_habilitante' => 'Ley 19.628',
        'plazo_retencion_meses' => 60,
    ]);

    $this->difusion = Finalidad::create([
        'sistema' => 'clientes', 'codigo' => 'difusion', 'nombre' => 'Difusión',
        'base_licitud' => BaseLicitud::Consentimiento, 'es_accesoria' => true,
    ]);

    // La primera está vencida; la segunda no, así que su documento tiene que sobrevivir.
    $this->primera = PersonaDePrueba::create([
        'nombre' => 'Titular uno', 'documento' => '11.111.111-1', 'diagnostico' => 'dato sensible de salud',
        'tratamiento_iniciado_en' => now()->subYears(6), 'fecha_nacimiento' => now()->subYears(40)->toDateString(),
    ]);
    $this->segunda = PersonaDePrueba::create([
        'nombre' => 'Titular dos', 'documento' => '22.222.222-2', 'diagnostico' => 'otro dato de salud',
        'tratamiento_iniciado_en' => now()->subYear(), 'fecha_nacimiento' => now()->subYears(35)->toDateString(),
    ]);

    file_put_contents($this->raiz.'/consentimientos/0.pdf', 'firma de la primera');
    file_put_contents($this->raiz.'/consentimientos/1.pdf', 'firma de la segunda');

    app(Consentimientos::class)->otorgar(
        $this->primera, $this->difusion, MedioDeConsentimiento::FirmaPapel,
        ['evidencia_path' => 'consentimientos/0.pdf'],
    );
    app(Consentimientos::class)->otorgar(
        $this->segunda, $this->difusion, MedioDeConsentimiento::FirmaPapel,
        ['evidencia_path' => 'consentimientos/1.pdf'],
    );

    // La contaminación: la fila de la primera apunta al documento de la segunda.
    $this->contaminar = fn () => DB::table('privacidad_consentimientos')
        ->where('titular_id', $this->primera->getKey())
        ->update(['evidencia_path' => 'consentimientos/1.pdf']);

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

/** Todo lo que se registra en el log durante el caso. */
function registrosDelLog(): Closure
{
    $registros = [];
    Event::listen(MessageLogged::class, function (MessageLogged $m) use (&$registros): void {
        $registros[] = $m;
    });

    return function () use (&$registros): array {
        return $registros;
    };
}

/** Exactamente un aviso de ruta, con dónde y por qué, y ninguna línea del log con la ruta. */
function exigirUnAvisoSinRuta(array $registros, string $donde): void
{
    $avisos = array_values(array_filter($registros, fn (MessageLogged $m) => $m->message === 'privacidad.ruta_de_evidencia_invalida'));

    expect($avisos)->toHaveCount(1)
        ->and($avisos[0]->level)->toBe('warning')
        ->and($avisos[0]->context)->toBe(['donde' => $donde, 'motivo' => RutaDeEvidenciaInvalida::COMPARTIDA_CON_OTRA_FILA]);

    foreach ($registros as $m) {
        expect($m->message.' '.json_encode($m->context))->not->toContain('consentimientos/1.pdf');
    }
}

it('la retención salta al titular cuya ruta usa otra fila, no borra el documento ajeno y lo informa', function () {
    ($this->contaminar)();
    $log = registrosDelLog();

    $resumen = app(AplicarRetencion::class)->ejecutar(simulacion: false);

    $primera = DB::table('personas_de_prueba')->where('id', $this->primera->getKey())->first();
    $constancia = EntradaBitacora::where('evento', 'retencion.constancia')->orderByDesc('id')->first();

    expect($resumen->suprimidos)->toBe(0)
        ->and($resumen->rutasInvalidas)->toBe(1)
        ->and(file_exists($this->raiz.'/consentimientos/1.pdf'))->toBeTrue()
        ->and($primera->documento)->toBe('11.111.111-1')
        ->and($primera->diagnostico)->toBe('dato sensible de salud')
        ->and($this->maestro->documentos)->toBe([])
        ->and($constancia->datos['rutas_invalidas'])->toBe(1);

    // Dónde y por qué, una sola vez, nunca la ruta.
    exigirUnAvisoSinRuta($log(), 'privacidad_consentimientos.evidencia_path');
});

it('desvincular a un titular cuya ruta usa otra fila no borra nada y revierte', function () {
    ($this->contaminar)();

    try {
        app(Bitacora::class)->desvincular($this->primera);
        $lanzo = null;
    } catch (RutaDeEvidenciaInvalida $e) {
        $lanzo = $e;
    }

    $suyo = Consentimiento::where('titular_id', $this->primera->getKey())->sole();

    expect($lanzo)->not->toBeNull()
        ->and($lanzo?->motivo)->toBe(RutaDeEvidenciaInvalida::COMPARTIDA_CON_OTRA_FILA)
        ->and($lanzo?->donde)->toBe('privacidad_consentimientos.evidencia_path')
        ->and($lanzo?->getMessage())->not->toContain('consentimientos/1.pdf')
        ->and(file_exists($this->raiz.'/consentimientos/1.pdf'))->toBeTrue()
        ->and($suyo->evidencia_path)->toBe('consentimientos/1.pdf')
        ->and(EntradaBitacora::where('evento', 'bitacora.desvinculada')->count())->toBe(0);
});

it('la otra fila protege la ruta aunque no tenga titular o sea de otro tipo con el mismo id', function (Closure $otraFila) {
    ($this->contaminar)();
    $otraFila($this);

    expect(fn () => app(Bitacora::class)->desvincular($this->primera))
        ->toThrow(RutaDeEvidenciaInvalida::class);

    expect(file_exists($this->raiz.'/consentimientos/1.pdf'))->toBeTrue();
})->with([
    'titular_id nulo' => [fn () => fn ($t) => DB::table('privacidad_consentimientos')
        ->where('titular_id', (string) $t->segunda->getKey())->update(['titular_id' => null])],
    'otro tipo, mismo id' => [fn () => fn ($t) => DB::table('privacidad_consentimientos')
        ->where('titular_id', (string) $t->segunda->getKey())
        ->update(['titular_type' => 'otro-tipo', 'titular_id' => (string) $t->primera->getKey()])],
]);

it('la guarda cubre las cuatro columnas de ruta', function (string $tabla, string $columna) {
    // La fila de la primera, en esta tabla, guarda en esta columna la ruta del documento de la segunda.
    if ($tabla === 'privacidad_solicitudes') {
        $solicitud = app(Solicitudes::class)->registrar(
            $this->primera, TipoDeSolicitud::Acceso, 'Quiero mi ficha.', new ResultadoVerificacion(true, 'cedula_presencial'),
        );
        DB::table($tabla)->where('id', $solicitud->getKey())->update([$columna => 'consentimientos/1.pdf']);
    } else {
        DB::table($tabla)->where('titular_id', (string) $this->primera->getKey())->update([$columna => 'consentimientos/1.pdf']);
    }
    $log = registrosDelLog();

    try {
        app(Bitacora::class)->desvincular($this->primera);
        $lanzo = null;
    } catch (RutaDeEvidenciaInvalida $e) {
        $lanzo = $e;
    }

    expect($lanzo?->motivo)->toBe(RutaDeEvidenciaInvalida::COMPARTIDA_CON_OTRA_FILA)
        ->and($lanzo?->donde)->toBe("{$tabla}.{$columna}")
        ->and(file_exists($this->raiz.'/consentimientos/1.pdf'))->toBeTrue();
    exigirUnAvisoSinRuta($log(), "{$tabla}.{$columna}");
})->with([
    ['privacidad_solicitudes', 'respuesta_path'],
    ['privacidad_solicitudes', 'acreditacion_path'],
    ['privacidad_consentimientos', 'evidencia_path'],
    ['privacidad_consentimientos', 'acreditacion_path'],
]);

it('la supresión pedida falla cerrado: solicitud en trámite, sin maestro, sin borrar ni purgar', function () {
    $solicitud = app(Solicitudes::class)->registrar(
        $this->primera, TipoDeSolicitud::Supresion, 'Quiero que borren mis datos.', new ResultadoVerificacion(true, 'cedula_presencial'),
    );
    ($this->contaminar)();

    expect(fn () => app(Supresiones::class)->aplicar($solicitud, 'Se acoge: nada obliga a conservar.'))
        ->toThrow(RutaDeEvidenciaInvalida::class);

    $primera = DB::table('personas_de_prueba')->where('id', $this->primera->getKey())->first();

    expect(DB::table('privacidad_solicitudes')->where('id', $solicitud->getKey())->value('estado'))->toBe(EstadoDeSolicitud::EnTramite->value)
        ->and($this->maestro->documentos)->toBe([])
        ->and($primera->documento)->toBe('11.111.111-1')
        ->and($primera->diagnostico)->toBe('dato sensible de salud')
        ->and(file_exists($this->raiz.'/consentimientos/0.pdf'))->toBeTrue()
        ->and(file_exists($this->raiz.'/consentimientos/1.pdf'))->toBeTrue()
        ->and(EntradaBitacora::where('evento', 'supresion.fallida')->count())->toBe(1);
});

it('el mismo titular con la misma ruta en dos filas sí se suprime, documento incluido', function () {
    $boletin = Finalidad::create([
        'sistema' => 'clientes', 'codigo' => 'boletin', 'nombre' => 'Boletín',
        'base_licitud' => BaseLicitud::Consentimiento, 'es_accesoria' => true,
    ]);
    app(Consentimientos::class)->otorgar(
        $this->primera, $boletin, MedioDeConsentimiento::FirmaPapel,
        ['evidencia_path' => 'consentimientos/0.pdf'],
    );

    $resultado = app(Bitacora::class)->desvincular($this->primera);

    expect(file_exists($this->raiz.'/consentimientos/0.pdf'))->toBeFalse()
        ->and(file_exists($this->raiz.'/consentimientos/1.pdf'))->toBeTrue()
        ->and($resultado->archivosSuprimidos)->toBe(1)
        ->and(Consentimiento::where('titular_id', $this->primera->getKey())->count())->toBe(0);
});

it('sin contaminación, la retención suprime a la vencida y su documento, y deja el de la otra', function () {
    $resumen = app(AplicarRetencion::class)->ejecutar(simulacion: false);

    expect($resumen->suprimidos)->toBe(1)
        ->and($resumen->rutasInvalidas)->toBe(0)
        ->and(file_exists($this->raiz.'/consentimientos/0.pdf'))->toBeFalse()
        ->and(file_exists($this->raiz.'/consentimientos/1.pdf'))->toBeTrue()
        ->and($this->maestro->documentos)->toBe(['11.111.111-1']);
});
```

**Si el test no compila contra el código real** (un nombre de propiedad de `ResultadoDesvinculacion` distinto de
`archivosSuprimidos`, una firma de `otorgar()` distinta o un consentimiento doble rechazado), el constructor **no
cambia la intención ni las aserciones**: ajusta solo el nombre al que existe en `src/` y lo anota en `notas.md`, con la
línea de `src/` que lo justifica. Si el ajuste exige quitar o debilitar una aserción, PARA y escribe `bloqueo.md`.

Rojo, antes del código:

`bash $S/verificar.sh ruta-compartida 1 --rojo './vendor/bin/pest tests/Privacidad/RutaCompartidaTest.php --fail-on-incomplete --fail-on-skipped'`
→ sale distinto de 0. Fallan al menos «la retención salta…», «desvincular a un titular…», los dos casos de «la otra
fila protege…», los cuatro de «la guarda cubre…» y «la supresión pedida…».

### Paso 1b — el código

1. **`RutaDeEvidenciaInvalida.php`**: después de `DISCO_NO_SOPORTADO`, agregar
   ```php
       /** La misma ruta la guarda una fila de otro titular (o sin titular): borrarla destruiría un documento ajeno. */
       public const COMPARTIDA_CON_OTRA_FILA = 'compartida_con_otra_fila';
   ```
2. **`Bitacora.php`**: agregar un método privado
   ```php
   /**
    * Truena si otra fila —de otro titular, o sin titular— guarda la misma ruta.
    *
    * Igualdad literal a propósito: toda ruta guardada pasó por
    * RutaDeEvidencia::validar(), que rechaza las formas no canónicas, así que
    * dos cadenas distintas no pueden nombrar el mismo archivo. El aviso lleva
    * dónde y por qué, nunca la ruta.
    *
    * @throws RutaDeEvidenciaInvalida con motivo COMPARTIDA_CON_OTRA_FILA
    */
   private function exigirNoCompartida(Model $titular, string $ruta, string $donde): void
   ```
   Para cada `$tabla => $columnas` de `self::ARCHIVOS` y cada `$columna`, hace un `DB::table($tabla)->where($columna, $ruta)`
   con la condición «no es del titular»:
   `->where(fn ($q) => $q->whereNull('titular_id')->orWhereNull('titular_type')->orWhere('titular_type', '!=', $titular->getMorphClass())->orWhere('titular_id', '!=', (string) $titular->getKey()))->exists()`.
   El `(string)` es obligatorio: `titular_id` es `string(64)`, y en PostgreSQL comparar `varchar` con un entero da
   error.
   Con la primera coincidencia hace `Log::warning('privacidad.ruta_de_evidencia_invalida', ['donde' => $donde, 'motivo' => RutaDeEvidenciaInvalida::COMPARTIDA_CON_OTRA_FILA])`
   y `throw new RutaDeEvidenciaInvalida(RutaDeEvidenciaInvalida::COMPARTIDA_CON_OTRA_FILA, $donde)`.
3. **`exigirRutasValidas()`**: después de cada `$this->validarRuta(...)`, en el bucle de rutas guardadas y en el de
   `$adicionales`, llama a `$this->exigirNoCompartida($titular, (string) $ruta, <el mismo donde>)`.
4. **`suprimirArchivos()`**: recibe un parámetro más, `Model $titular`, al final de la firma (con su `@param` y la
   línea `@throws RutaDeEvidenciaInvalida` existente, ampliada con «o si otra fila usa la misma ruta»). Su única
   llamada, en `desvincular()`, le pasa `$titular`. Dentro, justo después de
   `$ruta = $this->validarRuta(...)` y **antes** de `$disco->exists($ruta)`, se agrega
   `$this->exigirNoCompartida($titular, $ruta, "{$tabla}.{$columna}");` con el comentario
   `// Redundante con exigirRutasValidas() por la misma razón que validarRuta(): esta es la línea que borra.`
   Nota: `validarRuta()` devuelve la ruta resuelta. Si la ruta resuelta difiere de la guardada (prefijo), la
   comparación usa la **guardada**: se guarda la cruda en `$guardada = (string) $ruta` antes de reasignar, y se pasa
   `$guardada`.
5. **`CHANGELOG.md`**, en `## [Sin publicar]` → `### Seguridad`, una entrada nueva al final de esa sección:
   ```markdown
   - **Una ruta de documento que usa otra fila ya no se borra** (`ruta-compartida`). Una fila con la ruta del documento
     de otro titular —bien formada, así que pasaba la validación— hacía que `Bitacora::desvincular()` borrara la
     evidencia ajena, por retención o por supresión. Ahora es `RutaDeEvidenciaInvalida` con motivo
     `compartida_con_otra_fila`: no se borra nada, la retención salta al titular y lo cuenta en `rutas_invalidas`, y el
     log lleva `tabla.columna` y motivo, nunca la ruta. El mismo titular puede seguir repitiendo una ruta en sus filas.
   ```

No se toca `AplicarRetencion`, `Supresiones`, `Solicitudes` ni `Consentimientos`: el motivo nuevo entra por el fallo
cerrado que ya tienen.

### Verdes

- `bash $S/verificar.sh ruta-compartida 1 './vendor/bin/pest tests/Privacidad/RutaCompartidaTest.php --fail-on-incomplete --fail-on-skipped'` → `11 passed`.
- `bash $S/verificar.sh ruta-compartida 1 './vendor/bin/pest tests/Privacidad/RutaCompartidaTest.php tests/Privacidad/BitacoraRutasDeEvidenciaTest.php tests/Privacidad/RetencionRutasDeEvidenciaTest.php tests/Privacidad/SupresionRutasDeEvidenciaTest.php tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/BitacoraDesvincularTest.php --fail-on-incomplete --fail-on-skipped'` → todo verde. Estos archivos solo saltan sin `symlink()` o como root, y ninguna de las dos cosas pasa en el Xeon.
- `bash $S/verificar.sh ruta-compartida 1 './vendor/bin/pint --test src/Privacidad tests/Privacidad/RutaCompartidaTest.php'` → 0.

Commit (lo hace el script; antes, `git add -- tests/Privacidad/RutaCompartidaTest.php`):
`git -c core.fsmonitor=false commit -m "seguridad(privacidad): una ruta de documento que usa otra fila no se borra; retención y supresión fallan cerrado" --only -- src/Privacidad/RutaDeEvidenciaInvalida.php src/Privacidad/Bitacora.php tests/Privacidad/RutaCompartidaTest.php CHANGELOG.md`

## Verificación final

- `bash $S/verificar.sh ruta-compartida final '~/bin/carga-segura rc-pest -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped $(find tests -name "*Test.php" | grep -vE "EnMariaDb|EnPostgres|InmutabilidadEnBaseDeDatos|LockSincronizado" | sort)'` → verde.
  Es toda la suite SQLite menos los archivos que saltan a propósito sin MariaDB o PostgreSQL. Esos los corren los jobs
  del CI con su motor.
- `bash $S/verificar.sh ruta-compartida final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → `[OK] No errors`.
- `bash $S/verificar.sh ruta-compartida final 'red-team-fuzzer .'` → 0.
- `bash $S/verificar.sh ruta-compartida final 'universal-pattern-detector --with-semgrep .'` → 0.
- `bash $S/verificar.sh ruta-compartida final 'git diff --quiet HEAD && test "$(git rev-list --count c7da4a3..HEAD)" = 1 && test "$(git diff --name-only c7da4a3 HEAD | tr "\n" " ")" = "CHANGELOG.md src/Privacidad/Bitacora.php src/Privacidad/RutaDeEvidenciaInvalida.php tests/Privacidad/RutaCompartidaTest.php "'` → 0.
- `bash $S/verificar.sh ruta-compartida final 'python3 -c "import re,sys; t=open(\".superpowers/minimax/ruta-compartida/verificacion.txt\").read(); sys.exit(1 if re.search(r\"^\\s*Tests:.*\\(0 assertions\\)\", t, re.M) else 0)"'` → 0.

**Final remoto** (lo hace el arquitecto, después de push y del PR a `develop`):
`bash $S/verificar.sh ruta-compartida final 'bash /home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/evidencia-estricta.sh Hefesto-spa/hefesto-laravel-shared "$(gh pr list -R Hefesto-spa/hefesto-laravel-shared --head bugfix/claude-ruta-compartida --json number -q ".[0].number")" "Pint + PHPStan + Pest" "Pest sobre MariaDB" "Pest sobre PostgreSQL"'`
→ `headRefOid = HEAD`, no viene de un fork, los tres jobs exactamente una vez y en `pass`, y ningún otro check en
fallo ni pendiente.

## Criterios de aceptación

- El rojo falla en los tres casos de contaminación.
- Verdes y final en 0; ningún `(0 assertions)`.
- Ni el mensaje de la excepción ni el log contienen la ruta.

## Prohibiciones del entorno

- No leer `.env` ni secretos. No subir `CARGA_MAX`. Nunca `--no-verify`, `SKIP_PREPUSH_TESTS` ni `HUMAN_OVERRIDE`.
- No tocar `.github/`, `vendor/`, la skill ni los hooks.
- No cambiar las aserciones del test.

## Objeciones de la crítica de Codex (4-dic) y cómo quedan

Incorporadas:
1. **Final remoto.** Usa `evidencia-estricta.sh` con los tres jobs, `headRefOid` y fork.
2. **Saltos condicionales.** Los verdes y el final locales usan listas de archivos sin saltos y mantienen
   `--fail-on-skipped`. MariaDB y PostgreSQL quedan en el CI. Declarado: el `ci.yml` de shared todavía no pasa
   `--fail-on-skipped` (`ci.yml:28,70,132`); eso va en el carril de CI de shared.
3. **Supresión.** Hay un caso con `Supresiones::aplicar()`.
4. **Cuatro columnas.** Hay un dataset de tabla y columna.
5. **Otro tipo con el mismo id.** Tiene su caso. El tipo nulo no se puede escribir, porque `morphs()` lo deja NOT
   NULL (Diagnóstico 4).
6. **Log.** Se exige un solo aviso, con su contexto exacto, y ninguna línea del log con la ruta.
9. **Rangos citados.** Corregidos en el Diagnóstico 3.

Declaradas:

7. **Colación.** La igualdad de la base es un superconjunto de la igualdad byte a byte (Diagnóstico 3): solo puede
   bloquear de más. Las pruebas por motor de mayúsculas y Unicode no cambian esa conclusión y no entran.
8. **TOCTOU.** `desvincular()` corre en una transacción. La ventana exige que, en paralelo, alguien escriba otra fila
   con la ruta de un documento ajeno, y eso es justo la contaminación que se cierra al escribir (siguiente bloque).
   Un candado consultivo por ruta queda para ese carril.

## Fuera de alcance

- **Rechazar la ruta compartida al escribirla** (`Solicitudes::acreditacionDe`, `Consentimientos`): exigiría reordenar
  `registrar()`, y la protección que importa está en el borrado. Va en el carril siguiente si dev-8e lo pide.
- Las rutas dentro de JSON (`verificacion_identidad->evidencia`, `purgarRutasJson`): no son documentos en disco.
- Publicar la versión 0.3.0 (los tags los empuja solo César).

## Veredicto literal de la crítica de Codex (agy sin sesión, 4-dic)

Copia de `critica-codex.txt`. Las objeciones se responden en «Respuesta a la crítica de Codex (4-dic)».

```text
# Crítica de Codex (manual, codex_lectura aislado)
fecha: 2026-12-04T07:22:46-03:00
slug: ruta-compartida
plan: /home/cesar/ai-worktrees/hefesto-laravel-shared-ruta-compartida/.superpowers/minimax/ruta-compartida/plan.md
sha256 del plan criticado: 0bdf9b6cea13da53b496d7979e0417e66c5c53e482318ee77db1c383891f886d
HEAD del repo: c7da4a36e3c235b44f32d1505b7cff973231594b
rc de codex_lectura: 0
----
Objeciones:

1. `plan.md:344-345` permite checks en `skipping` sin excepción concreta. Además no exige realmente que los jobs de bancos pasen ni verifica `headRefOid`/`isCrossRepository`. Corrección: exigir explícitamente `test-mariadb` y `test-pgsql` en `pass`, comparar `headRefOid` con `git rev-parse HEAD`, y exigir `isCrossRepository=false` mediante `gh pr view --json ... | jq`.

2. `plan.md:329,337` promete verde con `--fail-on-skipped`, pero la suite contiene saltos condicionales en `tests/Privacidad/InmutabilidadEnMariaDbTest.php:24`, `InmutabilidadEnPostgresTest.php:21`, `PublicacionConcurrenteEnMariaDbTest.php:31`, `BitacoraDesvincularTest.php:194` y otros. Corrección: separar SQLite/MariaDB/PostgreSQL y declarar por nombre los tests excluidos, manteniendo `--fail-on-skipped`.

3. `plan.md:181-265` no prueba `Supresiones`, pese a afirmar en `plan.md:29-34,46-50` que la protección cubre supresión. Corrección: añadir un caso con contaminación que invoque `Supresiones::aplicar()` y compruebe solicitud en trámite, ningún contacto al maestro, ningún borrado ni purga.

4. El test solo ejercita `privacidad_consentimientos.evidencia_path`, aunque `src/Privacidad/Bitacora.php:202-205` declara cuatro columnas protegidas. Una implementación que omita `respuesta_path` o `acreditacion_path` pasaría. Corrección: parametrizar el caso para las cuatro combinaciones de tabla/columna, incluyendo al menos un camino de retención y uno de supresión.

5. `plan.md:226-236` solo pone `titular_id` en `NULL`; no prueba `titular_type` nulo ni tipo distinto con el mismo id, aunque `plan.md:39-42` los declara casos obligatorios. Corrección: añadir ambos escenarios.

6. `plan.md:198-202` no garantiza que ningún log contenga la ruta: `shouldHaveReceived()->with(...)` solo comprueba que exista una llamada coincidente y permite logs adicionales. Corrección: exigir una única advertencia y revisar todos sus argumentos, además de comprobar que no haya ruta en ningún registro emitido durante el caso.

7. `plan.md:35-38,298-300` llama “igualdad literal” a un `WHERE columna = ?`; las columnas son `string` con la colación predeterminada (`database/migrations/2026_08_13_000003_create_privacidad_consentimientos_table.php:93`, `2026_08_13_000004_create_privacidad_solicitudes_table.php:139`). La igualdad puede no ser byte a byte entre SQLite, MariaDB y PostgreSQL. Corrección: comparación binaria/estricta por driver o recuperar candidatos y comparar con `===`, con pruebas multibase para variantes de mayúsculas, espacios y Unicode.

8. `plan.md:439-443` reconoce TOCTOU pero afirma que la segunda comprobación basta. Sigue existiendo una ventana entre la comprobación y `delete()`, y en transacciones con snapshot la segunda lectura puede no ver un cambio concurrente. Corrección: definir un protocolo atómico de exclusión por ruta —lock/advisory lock o registro de propiedad único— y probar concurrencia en MariaDB/PostgreSQL.

9. `plan.md:35-36` cita `src/Privacidad/Solicitudes.php:257-268` y `src/Privacidad/Consentimientos.php:233-244` como validación de las rutas guardadas en general; esos rangos validan acreditaciones, no `respuesta_path` ni `evidencia_path` (`Solicitudes.php:182-185`, `Consentimientos.php:80-85`). Corrección: citar los rangos reales y cubrir ambas clases de ruta en el razonamiento y tests.

CRITICA: OBJECIONES
Objeciones:

1. `plan.md:344-345` permite checks en `skipping` sin excepción concreta. Además no exige realmente que los jobs de bancos pasen ni verifica `headRefOid`/`isCrossRepository`. Corrección: exigir explícitamente `test-mariadb` y `test-pgsql` en `pass`, comparar `headRefOid` con `git rev-parse HEAD`, y exigir `isCrossRepository=false` mediante `gh pr view --json ... | jq`.

2. `plan.md:329,337` promete verde con `--fail-on-skipped`, pero la suite contiene saltos condicionales en `tests/Privacidad/InmutabilidadEnMariaDbTest.php:24`, `InmutabilidadEnPostgresTest.php:21`, `PublicacionConcurrenteEnMariaDbTest.php:31`, `BitacoraDesvincularTest.php:194` y otros. Corrección: separar SQLite/MariaDB/PostgreSQL y declarar por nombre los tests excluidos, manteniendo `--fail-on-skipped`.

3. `plan.md:181-265` no prueba `Supresiones`, pese a afirmar en `plan.md:29-34,46-50` que la protección cubre supresión. Corrección: añadir un caso con contaminación que invoque `Supresiones::aplicar()` y compruebe solicitud en trámite, ningún contacto al maestro, ningún borrado ni purga.

4. El test solo ejercita `privacidad_consentimientos.evidencia_path`, aunque `src/Privacidad/Bitacora.php:202-205` declara cuatro columnas protegidas. Una implementación que omita `respuesta_path` o `acreditacion_path` pasaría. Corrección: parametrizar el caso para las cuatro combinaciones de tabla/columna, incluyendo al menos un camino de retención y uno de supresión.

5. `plan.md:226-236` solo pone `titular_id` en `NULL`; no prueba `titular_type` nulo ni tipo distinto con el mismo id, aunque `plan.md:39-42` los declara casos obligatorios. Corrección: añadir ambos escenarios.

6. `plan.md:198-202` no garantiza que ningún log contenga la ruta: `shouldHaveReceived()->with(...)` solo comprueba que exista una llamada coincidente y permite logs adicionales. Corrección: exigir una única advertencia y revisar todos sus argumentos, además de comprobar que no haya ruta en ningún registro emitido durante el caso.

7. `plan.md:35-38,298-300` llama “igualdad literal” a un `WHERE columna = ?`; las columnas son `string` con la colación predeterminada (`database/migrations/2026_08_13_000003_create_privacidad_consentimientos_table.php:93`, `2026_08_13_000004_create_privacidad_solicitudes_table.php:139`). La igualdad puede no ser byte a byte entre SQLite, MariaDB y PostgreSQL. Corrección: comparación binaria/estricta por driver o recuperar candidatos y comparar con `===`, con pruebas multibase para variantes de mayúsculas, espacios y Unicode.

8. `plan.md:439-443` reconoce TOCTOU pero afirma que la segunda comprobación basta. Sigue existiendo una ventana entre la comprobación y `delete()`, y en transacciones con snapshot la segunda lectura puede no ver un cambio concurrente. Corrección: definir un protocolo atómico de exclusión por ruta —lock/advisory lock o registro de propiedad único— y probar concurrencia en MariaDB/PostgreSQL.

9. `plan.md:35-36` cita `src/Privacidad/Solicitudes.php:257-268` y `src/Privacidad/Consentimientos.php:233-244` como validación de las rutas guardadas en general; esos rangos validan acreditaciones, no `respuesta_path` ni `evidencia_path` (`Solicitudes.php:182-185`, `Consentimientos.php:80-85`). Corrección: citar los rangos reales y cubrir ambas clases de ruta en el razonamiento y tests.

CRITICA: OBJECIONES
```

PLAN_LISTO
