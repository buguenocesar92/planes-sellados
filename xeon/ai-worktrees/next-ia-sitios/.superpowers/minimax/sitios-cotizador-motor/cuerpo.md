# Plan sitios-cotizador-motor: motor de precios determinista, tablas, modelos, código y token

> **Parte 1 de 4 de `sitios-cotizador`** (partido el 11-dic por decisión de César tras la ronda 6 de crítica
> del plan entero; el original queda como referencia en `.superpowers/minimax/sitios-cotizador/cuerpo.md`, no se
> construye). Orden: `sitios-cotizador-motor` → `sitios-cotizador-emitir` → `sitios-cotizador-aceptar` →
> `sitios-cotizador-islas`. Las correcciones de la ronda 6 (`sitios-cotizador/objeciones-ronda6.md`) que tocan
> esta parte ya están en el texto de las tareas.

## Diagnóstico

- **Depende de `sitios-astro-scaffold` y `sitios-catalogo-y-paginas` construidos.** Antes de la Tarea 1,
  comprobar que existen `filament-admin/config/sitios.php` (con `precios_aprobados` y `dominios.costos.{cl,com,net,org}`),
  `filament-admin/app/Sitios/Catalogo/Catalogo.php` (con `desdeArchivo(?string)`, `aprobado()`, `servicio()`,
  `version()`) y `filament-admin/resources/catalog/sitios.json`. Si falta uno, `bloqueo.md` con la lista y parar.
  Esta parte no toca `astro-sitios`, rutas ni controladores: solo el motor puro, las tablas y los modelos.
- Contexto heredado del plan completo (vale para las cuatro partes; lo que habla de `astro-sitios` o de rutas lo
  usan las partes siguientes):
- APIs que este plan usa tal como las dejan esos planes: `Huellas` es inyectable con métodos de **instancia**
  `ip(string $clave)` y `correo(string $email)` y lanza `App\Sitios\Contacto\ClavesFaltantes`;
  `IpCliente::real($request)` (IP del visitante detrás de `cloudflared`, para Turnstile) e
  `IpCliente::clave($request)` (IPv6 agrupada por /64, para hashes y limitadores); `$request->ip()` **no** se usa
  (detrás del túnel sería la de `cloudflared` para todos). Los limitadores llevan una clave distinta por límite
  (`ThrottleRequests` suma un intento por cada `Limit` con la misma clave). `Catalogo::aprobado()` = JSON **y**
  `config('sitios.precios_aprobados')`. En `astro-sitios`: `precioAprobado()`, `aprobadoEnCatalogo()`,
  `marcaPrecio()`, `precioTexto()`, `plazoTexto()`, `clp()`, `servicioPorSlug()` (de `catalogo.ts`),
  `formularioDisponible()` y `MENSAJES` (de `formularioContacto.ts`), `<CanalesDirectos />`; `Base.astro` acepta
  `indexable?: boolean` (falso → `<meta name="robots" content="noindex">` y sin canónica), y `seo.dist.ts` exige
  que toda página indexable esté en `rutasPublicas()`: por eso `/cotizar/` y `/cotizacion/` salen con
  `indexable={false}` (no son contenido para buscadores; `robots.txt` ya excluye `/cotizacion`). Los tests que
  leen `dist/` se llaman `*.dist.ts` y corren con `npm run test:dist`. La CSP se genera en `dist/_headers` con
  `scripts/csp.mjs` (no hay `public/_headers`).
- `filament-admin` corre Larastan nivel 8 (`phpstan.neon`): `config()` devuelve `mixed`, así que todo acceso usa
  `config()->string(…)`, `config()->integer(…)` o `config()->array(…)`; prohibidos `@phpstan-ignore` e
  `ignoreErrors`.
- Hoy la API pública de `filament-admin` es `filament-admin/routes/api.php:17-25` (waitlist y FAQ), sin sesión
  ni CSRF; el único limitador es `waitlist` (`filament-admin/app/Providers/AppServiceProvider.php:41-48`, clave =
  hash de la IP). La API responde JSON en error porque `filament-admin/bootstrap/app.php` fuerza
  `shouldRenderJsonWhen(api/*)`. No hay `config/cors.php`: rigen los valores por omisión del framework
  (`paths: ['api/*']`, orígenes y cabeceras `*`, sin credenciales), así que la preflight de la cabecera
  `X-Cotizacion-Token` se contesta sola; la defensa CSRF es `OrigenSitios`.
- `filament-admin/tests/Pest.php:20-22` aplica `TestCase` y `RefreshDatabase` a `tests/Feature`; `phpunit.xml`
  usa SQLite `:memory:`, `QUEUE_CONNECTION=sync`, `MAIL_MAILER=array` y `CACHE_STORE=array`. **Pest carga todos
  los archivos en el mismo proceso: dos funciones globales con el mismo nombre rompen la suite**
  (`sitios-catalogo-y-paginas` define `catalogoTemporal()`; `sitios-contacto-seguro` define
  `datosContactoSitios()`, `enviarContactoSitios()` y `peticionSitios()`). Este plan usa nombres prefijados y
  distintos por archivo.
- Reglas del motor: spec §6.2 (reglas 1–8, código `NS-AAMM-XXXXXX`), §6.3 (aceptación y retracto), §7 (modelo),
  §9 (vectores: manipulación de precio, IDOR, fuerza bruta), §10 (portafolio, Ley 19.496 art. 3 bis), §13 (copy).
  Catálogo: `docs/superpowers/specs/2026-12-10-next-ia-sitios-catalogo.json` (`aprobado_por_cesar: false`,
  `validez_dias: 15`, `terminos_version: "sitios-v1"`; opciones `cantidad|si_no|lista`; `revision_si` mezcla
  expresiones `"<code> > <max>"` con banderas declarables como `"courier"`).
- Números de control (calculados con `round(total / 1.19)`, verificados contra la tabla de la spec §8.1):
  ticket de ejemplo Landing + 2 secciones adicionales + redacción = 79.990 + 29.980 + 19.990 = **129.960** =
  neto **109.210** + IVA **20.750**; MVP 490.000 en modo `mitad` → anticipo **245.000**.
- **Divergencias con la spec, decididas aquí:**
  - Nombres de tabla: el encargo pide `sitios_cotizaciones` y `sitios_cotizacion_eventos` (la spec §7 decía
    `sitios_quotes`/`sitios_quote_events`). Las columnas siguen la spec §7.
  - La demo (spec §6.7) es una cotización del servicio `demo` y la construye **este** plan (así lo deja
    `sitios-contacto-seguro`, cuyo formulario ya no acepta `tipo=demo`): `sin_pago`, sin precio ni anticipo, sin
    exigir portafolio ni aprobación de precios (no muestra montos), con la plantilla elegida y tope de 1 por
    correo (índice ciego) cada 30 días.
  - La URL pública del sitio para el enlace del correo es la constante `config('sitios.sitio_url')` =
    `https://sitios.next-ia.cl` (spec, encabezado), sin variable de entorno nueva: el `ConfiguracionTest` del
    scaffold cuenta las variables `SITIOS_*` y una URL pública no es un secreto ni cambia por entorno.
  - El texto legal de la exclusión del retracto es `[PENDIENTE CÉSAR: …]`; el servidor registra la constancia
    (casilla obligatoria, fecha y versión), no redacta texto legal.
  - El cobro (`/pagar`) y el estado `pago_pendiente` son de `sitios-pago-flow`. El recurso Filament para la
    revisión manual es un slug futuro: mientras tanto César recibe el aviso por Telegram.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: el cotizador es una función pura sobre los datos del
  catálogo; las dos variantes de cálculo (`pagos_online` y `dominio`) son dos ramas explícitas y probadas, y un
  Strategy por servicio repartiría en 11 clases reglas que hoy caben en una y se leen juntas. La persistencia
  usa modelos Eloquent y trabajos en cola corrientes.

## Tarea 1: motor determinista `Cotizador` (sin LLM, sin red, sin base de datos)

**Archivos (nuevos salvo `Catalogo.php`):**

- `filament-admin/app/Sitios/Catalogo/Catalogo.php` (de `sitios-catalogo-y-paginas`): **agregar** dos métodos de
  lectura, sin cambiar nada más: `public function validezDias(): int` (el `validez_dias` del JSON) y
  `public function terminosVersion(): string` (el `terminos_version` del JSON). Las partes `sitios-cotizador-emitir` y `sitios-cotizador-aceptar` los usan en vez
  de literales.
- `filament-admin/app/Sitios/Cotizador/Montos.php`:

```php
final class Montos
{
    /** @return array{neto: int, iva: int} */
    public static function netoIva(int $total): array;   // neto = (int) round($total / 1.19); iva = $total - neto
    public static function anticipo(int $total): int;     // (int) ceil($total / 2)
    public static function clp(int $monto): string;       // '$'.number_format($monto, 0, ',', '.')  → "$129.960"
}
```

- `filament-admin/app/Sitios/Cotizador/EntradaInvalida.php`: `final class EntradaInvalida extends \InvalidArgumentException`
  con `public function __construct(public readonly string $campo, string $mensaje)`.
- `filament-admin/app/Sitios/Cotizador/PreciosEnRevision.php`: `final class PreciosEnRevision extends \RuntimeException`.
- `filament-admin/app/Sitios/Cotizador/ResultadoCotizacion.php`:

```php
final readonly class ResultadoCotizacion
{
    /**
     * @param array<string, int|bool|string|list<string>> $opciones  lo validado, con los valores por omisión
     * @param list<array{concepto: string, cantidad: int, unitario: int, subtotal: int}> $lineas  vacío en revisión
     */
    public function __construct(
        public string $servicio, public string $nombreServicio, public string $estado, // 'emitida' | 'revision'
        public ?string $motivo, public array $opciones, public array $lineas,
        public ?int $total, public ?int $neto, public ?int $iva, public ?int $cobroAhora,
        public string $modoPago, public int $plazoMin, public int $plazoMax, public string $versionCatalogo,
    ) {}
}
```

- `filament-admin/app/Sitios/Cotizador/Cotizador.php`:

```php
final class Cotizador
{
    public function __construct(private readonly Catalogo $catalogo) {}

    /**
     * @param array<string, mixed> $opciones  lo que mandó el cliente; nunca trae precios que se usen
     * @param list<mixed> $banderas           casillas de revisión que el cliente marcó
     * @throws EntradaInvalida   (422)  @throws PreciosEnRevision (409)
     */
    public function calcular(string $servicio, array $opciones, array $banderas, bool $autorizaPortafolio): ResultadoCotizacion;
}
```

**Reglas exactas (en este orden):**

1. `servicio` no existe en el catálogo → `EntradaInvalida('servicio', 'Ese servicio no existe.')`.
   Servicio con `pago.modo = sin_pago` (la demo): si `$opciones !== []` → 422 en `opciones`; si
   `$banderas !== []` → 422 en `revision`; si no, devuelve de inmediato `estado = 'emitida'`, `lineas = []`, `total = neto = iva = 0`,
   `cobroAhora = null`, `modoPago = 'sin_pago'`, sin mirar la aprobación de precios ni el portafolio.
2. `! $this->catalogo->aprobado()` → `PreciosEnRevision`.
3. Cada clave de `$opciones` debe existir en `servicio.opciones[].code`; si no → `EntradaInvalida("opciones.<clave>", 'Opción desconocida.')`.
4. Por opción del catálogo, en el orden del catálogo (el campo del error es `opciones.<code>`). El arreglo
   `opciones` del resultado se arma en el orden de `servicio.opciones` (no en el del cliente: entra en el
   `snapshot_hash`):
   - `cantidad`: ausente = `min`. Debe ser `is_int` (no string, no float) y `>= min`; si no, 422. Si `> max`, se
     anota el motivo de revisión `"<code> > <max>"` (el valor queda guardado tal cual).
   - `si_no`: ausente = `false`. Debe ser `is_bool`; si no, 422.
   - `lista` con `multiple: false`: **obligatoria**; string que sea clave de `valores`; si no, 422.
   - `lista` con `multiple: true`: **obligatoria**; `array_is_list`, 1 a `max` elementos, strings, sin repetidos,
     todos claves de `valores`; si no, 422.
5. Cada bandera debe ser un string que esté en `servicio.revision_si` **y no contenga `>`** (las expresiones con `>`
   no se declaran: las calcula el motor) **ni sea un motivo que calcula el motor** (`tld_sin_costo_configurado`,
   constante `Cotizador::MOTIVOS_CALCULADOS = ['tld_sin_costo_configurado']`). Si no →
   `EntradaInvalida('revision', 'Motivo de revisión desconocido.')`.
   Toda validación (pasos 3–5) termina antes de decidir la revisión: una entrada inválida da 422 aunque haya bandera.
6. Motivo de revisión, el primero que aplique: (a) la primera bandera declarada, según el orden de `revision_si`;
   (b) la primera cantidad sobre su máximo, en el orden de las opciones; (c) `dominio` con
   `config()->integer('sitios.dominios.costos.'.$tld) <= 0` (la clave existe para los 4 TLD y el TLD ya se validó) → `tld_sin_costo_configurado`; (d) `! $autorizaPortafolio`
   → `sin_autorizacion_portafolio` (spec §10: el precio de lanzamiento exige la autorización). Con motivo:
   `estado = 'revision'`, `lineas = []`, `total = neto = iva = cobroAhora = null`.
7. Líneas y total (estado `emitida`), en el orden del catálogo:
   - general: primera línea `[concepto => nombre del servicio, cantidad => 1, unitario => precio.monto, subtotal => precio.monto]`;
     `cantidad` > 0 → `[etiqueta, n, monto_unitario, n × monto_unitario]`; `si_no` verdadero → `[etiqueta, 1, monto, monto]`;
     `lista` → una línea por valor elegido, en el orden de `valores` del catálogo (no en el del cliente), `["<etiqueta>: <valores[v]>", 1, monto_por_valor ?? 0, monto_por_valor ?? 0]`
     (también con monto 0: el cliente ve qué eligió).
   - `pagos_online`: **sin** línea base; solo las líneas de cada pasarela (`"Pasarela: Flow"`, 89.990 c/u).
   - `dominio`: `["Dominio: gestión", 1, precio.monto, precio.monto]` y `["Dominio .<tld>: registro", 1, costo, costo]`.
   - `total = Σ subtotal`; `[neto, iva] = Montos::netoIva(total)`; `cobroAhora = total` si `pago.modo = total`,
     `Montos::anticipo(total)` si `mitad`.
8. `plazoMin/plazoMax` = `plazo_dias_habiles` del servicio; `versionCatalogo` = `version` del catálogo.

**Test (primero):** `filament-admin/tests/Feature/Sitios/CotizadorTest.php`

```php
<?php

namespace Tests\Feature\Sitios\CotizadorTest;

use App\Sitios\Catalogo\Catalogo;
use App\Sitios\Cotizador\Cotizador;
use App\Sitios\Cotizador\EntradaInvalida;
use App\Sitios\Cotizador\Montos;
use App\Sitios\Cotizador\PreciosEnRevision;

function motorConCatalogo(bool $jsonAprobado = true, bool $configAprobada = true): Cotizador
{
    $datos = json_decode(file_get_contents(resource_path('catalog/sitios.json')), true, flags: JSON_THROW_ON_ERROR);
    $datos['aprobado_por_cesar'] = $jsonAprobado;
    $ruta = tempnam(sys_get_temp_dir(), 'cot');
    file_put_contents($ruta, json_encode($datos));
    config(['sitios.precios_aprobados' => $configAprobada]);
    $catalogo = Catalogo::desdeArchivo($ruta);
    @unlink($ruta);

    return new Cotizador($catalogo);
}

it('calcula el ticket de ejemplo: landing + 2 secciones + redacción', function (): void {
    $r = motorConCatalogo()->calcular('landing', ['seccion_extra' => 2, 'redaccion' => true], [], true);
    expect($r->estado)->toBe('emitida')
        ->and($r->motivo)->toBeNull()
        ->and($r->total)->toBe(129960)
        ->and($r->neto)->toBe(109210)
        ->and($r->iva)->toBe(20750)
        ->and($r->cobroAhora)->toBe(129960)
        ->and($r->modoPago)->toBe('total')
        ->and([$r->plazoMin, $r->plazoMax])->toBe([3, 5])
        ->and($r->lineas)->toBe([
            ['concepto' => 'Landing', 'cantidad' => 1, 'unitario' => 79990, 'subtotal' => 79990],
            ['concepto' => 'Sección adicional', 'cantidad' => 2, 'unitario' => 14990, 'subtotal' => 29980],
            ['concepto' => 'Redacción de textos', 'cantidad' => 1, 'unitario' => 19990, 'subtotal' => 19990],
        ]);
});

it('cobra la mitad como anticipo en el MVP', function (): void {
    $r = motorConCatalogo()->calcular('mvp', [], [], true);
    expect($r->total)->toBe(490000)
        ->and($r->cobroAhora)->toBe(245000)
        ->and($r->modoPago)->toBe('mitad')
        ->and([$r->neto, $r->iva])->toBe([411765, 78235]);
});

it('redondea el anticipo hacia arriba y formatea pesos', function (): void {
    expect(Montos::anticipo(129961))->toBe(64981)
        ->and(Montos::anticipo(490000))->toBe(245000)
        ->and(Montos::clp(129960))->toBe('$129.960')
        ->and(Montos::clp(0))->toBe('$0');
});

it('desglosa neto e IVA como la tabla de la spec', function (int $total, int $neto, int $iva): void {
    expect(Montos::netoIva($total))->toBe(['neto' => $neto, 'iva' => $iva]);
})->with([
    [129960, 109210, 20750], [79990, 67218, 12772], [199990, 168059, 31931], [349990, 294109, 55881],
    [490000, 411765, 78235], [89990, 75622, 14368], [29990, 25202, 4788], [49990, 42008, 7982],
    [9990, 8395, 1595], [39990, 33605, 6385], [590000, 495798, 94202],
]);

it('cobra pagos online por pasarela sin sumar el monto base', function (): void {
    $r = motorConCatalogo()->calcular('pagos_online', ['pasarela' => ['flow', 'webpay']], [], true);
    expect($r->total)->toBe(179980)
        ->and($r->lineas)->toBe([
            ['concepto' => 'Pasarela: Flow', 'cantidad' => 1, 'unitario' => 89990, 'subtotal' => 89990],
            ['concepto' => 'Pasarela: Webpay (Transbank)', 'cantidad' => 1, 'unitario' => 89990, 'subtotal' => 89990],
        ]);
});

it('cotiza un dominio con el costo configurado del TLD', function (): void {
    config(['sitios.dominios.costos.cl' => 12000]);
    $r = motorConCatalogo()->calcular('dominio', ['tld' => 'cl'], [], true);
    expect($r->total)->toBe(21990)
        ->and($r->lineas)->toBe([
            ['concepto' => 'Dominio: gestión', 'cantidad' => 1, 'unitario' => 9990, 'subtotal' => 9990],
            ['concepto' => 'Dominio .cl: registro', 'cantidad' => 1, 'unitario' => 12000, 'subtotal' => 12000],
        ]);
});

it('muestra la elección de una lista aunque no cueste', function (): void {
    $r = motorConCatalogo()->calcular('correo_profesional', ['proveedor' => 'google', 'casillas_5' => 1], [], true);
    expect($r->total)->toBe(39980)
        ->and($r->lineas)->toBe([
            ['concepto' => 'Correo profesional', 'cantidad' => 1, 'unitario' => 29990, 'subtotal' => 29990],
            ['concepto' => 'Proveedor: Google Workspace', 'cantidad' => 1, 'unitario' => 0, 'subtotal' => 0],
            ['concepto' => 'Bloque de 5 casillas más', 'cantidad' => 1, 'unitario' => 9990, 'subtotal' => 9990],
        ]);
});

it('deja en revisión un dominio sin costo configurado', function (): void {
    config(['sitios.dominios.costos.com' => 0]);
    $r = motorConCatalogo()->calcular('dominio', ['tld' => 'com'], [], true);
    expect($r->estado)->toBe('revision')->and($r->motivo)->toBe('tld_sin_costo_configurado')
        ->and($r->total)->toBeNull()->and($r->cobroAhora)->toBeNull()->and($r->lineas)->toBe([]);
});

it('deja en revisión una cantidad sobre el máximo con la regla del catálogo', function (): void {
    $r = motorConCatalogo()->calcular('landing', ['seccion_extra' => 4], [], true);
    expect($r->estado)->toBe('revision')->and($r->motivo)->toBe('seccion_extra > 3')->and($r->total)->toBeNull();
});

it('deja en revisión una bandera declarada', function (): void {
    $r = motorConCatalogo()->calcular('tienda_online', [], ['courier'], true);
    expect($r->estado)->toBe('revision')->and($r->motivo)->toBe('courier');
});

it('sin autorización de portafolio va a revisión', function (): void {
    $r = motorConCatalogo()->calcular('landing', [], [], false);
    expect($r->estado)->toBe('revision')->and($r->motivo)->toBe('sin_autorizacion_portafolio');
});

it('rechaza entradas inválidas sin ignorarlas', function (string $servicio, array $opciones, array $banderas, string $campo): void {
    $motor = motorConCatalogo();
    try {
        $motor->calcular($servicio, $opciones, $banderas, true);
        $this->fail('debió rechazar la entrada');
    } catch (EntradaInvalida $e) {
        expect($e->campo)->toBe($campo);
    }
})->with([
    'opción desconocida' => ['landing', ['hackeo' => 1], [], 'opciones.hackeo'],
    'cantidad como texto' => ['landing', ['seccion_extra' => '2'], [], 'opciones.seccion_extra'],
    'cantidad decimal' => ['landing', ['seccion_extra' => 1.5], [], 'opciones.seccion_extra'],
    'cantidad bajo el mínimo' => ['landing', ['seccion_extra' => -1], [], 'opciones.seccion_extra'],
    'si_no como texto' => ['landing', ['redaccion' => 'true'], [], 'opciones.redaccion'],
    'lista con repetidos' => ['pagos_online', ['pasarela' => ['flow', 'flow']], [], 'opciones.pasarela'],
    'lista con valor ajeno' => ['pagos_online', ['pasarela' => ['paypal']], [], 'opciones.pasarela'],
    'lista múltiple vacía' => ['pagos_online', ['pasarela' => []], [], 'opciones.pasarela'],
    'lista obligatoria ausente' => ['pagos_online', [], [], 'opciones.pasarela'],
    'tld fuera de la lista' => ['dominio', ['tld' => 'io'], [], 'opciones.tld'],
    'lista simple con arreglo' => ['correo_profesional', ['proveedor' => ['google']], [], 'opciones.proveedor'],
    'bandera de otro servicio' => ['landing', [], ['courier'], 'revision'],
    'expresión no declarable' => ['landing', [], ['seccion_extra > 3'], 'revision'],
    'servicio inexistente' => ['hackeo', [], [], 'servicio'],
    'la demo no lleva opciones' => ['demo', ['seccion_extra' => 1], [], 'opciones'],
    'la demo no lleva banderas' => ['demo', [], ['x'], 'revision'],
    'motivo calculado no declarable' => ['dominio', ['tld' => 'cl'], ['tld_sin_costo_configurado'], 'revision'],
]);

it('expone la validez y la versión de términos del catálogo', function (): void {
    $c = Catalogo::desdeArchivo();
    expect([$c->validezDias(), $c->terminosVersion()])->toBe([15, 'sitios-v1']);
});

it('emite la demo sin precio, sin anticipo y aunque los precios no estén aprobados', function (): void {
    $r = motorConCatalogo(false, false)->calcular('demo', [], [], false);
    expect($r->estado)->toBe('emitida')->and($r->modoPago)->toBe('sin_pago')
        ->and([$r->total, $r->neto, $r->iva, $r->cobroAhora])->toBe([0, 0, 0, null])
        ->and($r->lineas)->toBe([])->and([$r->plazoMin, $r->plazoMax])->toBe([2, 2]);
});

it('responde precios en revisión mientras César no apruebe', function (bool $json, bool $config): void {
    motorConCatalogo($json, $config)->calcular('landing', [], [], true);
})->with([[false, true], [true, false], [false, false]])->throws(PreciosEnRevision::class);

it('es determinista y ordena como el catálogo', function (): void {
    $motor = motorConCatalogo();
    $a = $motor->calcular('landing', ['seccion_extra' => 2, 'redaccion' => true], [], true);
    $b = $motor->calcular('landing', ['redaccion' => true, 'seccion_extra' => 2], [], true);
    expect($a->opciones)->toBe($b->opciones)->and($a)->toEqual($b)
        ->and(array_keys($a->opciones))->toBe(['seccion_extra', 'redaccion', 'idioma_extra']);
    expect($motor->calcular('pagos_online', ['pasarela' => ['webpay', 'flow']], [], true)->lineas[0]['concepto'])->toBe('Pasarela: Flow');
});
```

Cuenta: 3 + 11 (dataset) + 7 + 17 (dataset) + 1 + 1 + 3 (dataset) + 1 = **44 casos**.

**Verificación:**

```
bash $S/verificar.sh sitios-cotizador-motor 1 --rojo '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/CotizadorTest.php"'
bash $S/verificar.sh sitios-cotizador-motor 1 '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/CotizadorTest.php"'
```

Rojo: falla porque `App\Sitios\Cotizador\Cotizador` no existe. Verde: `44 passed`.

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-cotizador-motor 1 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add -- filament-admin/app/Sitios/Cotizador filament-admin/tests/Feature/Sitios/CotizadorTest.php` y
`git commit --only -m "feat(sitios): motor de cotización determinista sobre el catálogo" -- filament-admin/app/Sitios/Catalogo/Catalogo.php filament-admin/app/Sitios/Cotizador filament-admin/tests/Feature/Sitios/CotizadorTest.php`
(`--only` falla con archivos que git aún no conoce: por eso el `add` acotado primero; igual en cada tarea).

## Tarea 2: tablas, modelos, código `NS-AAMM-XXXXXX` y token

**Archivos (nuevos):**

- `filament-admin/database/migrations/2026_12_11_000101_create_sitios_cotizaciones_table.php`: `id`; `uuid` único;
  `code` char(14) único; `token_hash` char(64); `service_code` string(40); `template_id` string(60) nullable
  (plantilla de la demo); `catalog_version` string(20);
  `options` json; `lines` json; `total`, `net`, `vat`, `charge_now` unsignedInteger nullable; `payment_mode`
  string(10); `status` string(20) indexado; `review_reason` string(60) nullable; `valid_until` date;
  `plazo_min`, `plazo_max` unsignedTinyInteger; `contact_name`, `contact_email`, `contact_phone`, `business_name`
  text nullable; `email_index` char(64) nullable indexado; `privacy_version`, `terms_version` string(20);
  `portfolio_consent` boolean; `portfolio_consent_at` timestamp nullable; `ip_hash` char(64); `accepted_at`
  timestamp nullable; `accepted_ip_hash`, `accepted_ua_hash`, `snapshot_hash` char(64) nullable;
  `accepted_terms_version` string(20) nullable; `retracto_excluido_at` timestamp nullable; `purge_after` date
  nullable indexado; timestamps.
- `filament-admin/database/migrations/2026_12_11_000102_create_sitios_cotizacion_eventos_table.php`: `id`;
  `cotizacion_id` `foreignId()->constrained('sitios_cotizaciones')->restrictOnDelete()`; `type` string(30);
  `data` json; `created_at` timestamp `useCurrent()`. Sin `updated_at`.
- `filament-admin/app/Models/SitiosCotizacion.php`: `$table = 'sitios_cotizaciones'`; `$fillable` explícito (todas
  las columnas salvo `id` y timestamps); casts: `options`/`lines` → `array`, `contact_name`, `contact_email`,
  `contact_phone`, `business_name` → `encrypted`, `valid_until`/`purge_after` → `date`, `accepted_at`,
  `portfolio_consent_at`, `retracto_excluido_at` → `datetime`, `portfolio_consent` → `boolean`, montos → `integer`.
  `eventos(): HasMany`. En `booted()`: `static::updating` lanza `\LogicException('Montos congelados.')` si el
  estado **original** no es `emitida` ni `revision` y cambia alguno de `lines`, `total`, `net`, `vat`,
  `charge_now`, `options`, `service_code`, `snapshot_hash`, `token_hash`, `code`, `payment_mode`,
  `catalog_version`, `terms_version`, `plazo_min`, `plazo_max`, `valid_until`, `accepted_at`,
  `accepted_ip_hash`, `accepted_ua_hash`, `accepted_terms_version`, `retracto_excluido_at` (la constancia queda
  congelada junto con los montos; cambiar `purge_after` y los datos de contacto sí se permite). Además, si el estado
  original ∉ {`emitida`, `revision`} y el nuevo ∈ {`emitida`, `revision`} → `\LogicException('Montos congelados.')`
  (una aceptada no vuelve atrás para editarla).
- `filament-admin/app/Models/SitiosCotizacionEvento.php`: `$table = 'sitios_cotizacion_eventos'`,
  `public $timestamps = false`, `$fillable = ['cotizacion_id', 'type', 'data']`, cast `data` → `array`,
  `created_at` → `datetime`; en `booted()`: `creating` pone `created_at = now()`; `updating` y `deleting` lanzan
  `\LogicException('Los eventos de cotización son de solo inserción.')`.
- `filament-admin/app/Sitios/Cotizador/CodigoDeCotizacion.php`:

```php
final class CodigoDeCotizacion
{
    public const ALFABETO = '0123456789ABCDEFGHJKMNPQRSTVWXYZ'; // Crockford sin I, L, O ni U (32 símbolos)
    /** @param (\Closure(): string)|null $sufijo  solo para tests; por omisión 6 × random_int(0, 31) */
    public function __construct(private readonly ?\Closure $sufijo = null) {}
    public function nuevo(\DateTimeInterface $cuando): string; // 'NS-'.$cuando->format('ym').'-'.<6>; hasta 5 intentos
                                                              // si el código ya existe en sitios_cotizaciones; luego \RuntimeException
}
```

- `filament-admin/app/Sitios/Cotizador/TokenDeAcceso.php`:
  `public static function nuevo(): array{token: string, hash: string}` (`bin2hex(random_bytes(32))` y su
  `hash('sha256', …)`) y `public static function coincide(?string $hashGuardado, string $token): bool` que hace
  **siempre** un `hash_equals` (contra `str_repeat('0', 64)` si no hay hash) y exige además
  `preg_match('/^[0-9a-f]{64}$/', $token)`.

**Test (primero):** `filament-admin/tests/Feature/Sitios/CotizacionModeloTest.php`

```php
<?php

namespace Tests\Feature\Sitios\CotizacionModeloTest;

use App\Models\SitiosCotizacion;
use App\Models\SitiosCotizacionEvento;
use App\Sitios\Cotizador\CodigoDeCotizacion;
use App\Sitios\Cotizador\TokenDeAcceso;
use Carbon\CarbonImmutable;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\DB;

function filaCotizacionModelo(array $cambios = []): SitiosCotizacion
{
    return SitiosCotizacion::create(array_merge([
        'uuid' => (string) str()->uuid(), 'code' => 'NS-2612-AAAAAA', 'token_hash' => hash('sha256', 'x'),
        'service_code' => 'landing', 'catalog_version' => '2026-12-10.1', 'options' => [], 'payment_mode' => 'total',
        'lines' => [['concepto' => 'Landing', 'cantidad' => 1, 'unitario' => 79990, 'subtotal' => 79990]],
        'total' => 79990, 'net' => 67218, 'vat' => 12772, 'charge_now' => 79990, 'status' => 'emitida',
        'valid_until' => '2026-12-25', 'plazo_min' => 3, 'plazo_max' => 5, 'contact_name' => 'Ana Demo',
        'contact_email' => 'ana.demo@example.test', 'email_index' => str_repeat('c', 64), 'privacy_version' => 'sitios-v1',
        'terms_version' => 'sitios-v1', 'portfolio_consent' => true, 'ip_hash' => str_repeat('b', 64),
        'purge_after' => '2027-03-10',
    ], $cambios));
}

it('genera códigos NS-AAMM-XXXXXX sin I, L, O ni U', function (): void {
    $gen = new CodigoDeCotizacion();
    foreach (range(1, 200) as $_) {
        expect($gen->nuevo(CarbonImmutable::parse('2026-12-10')))->toMatch('/^NS-2612-[0-9A-HJKMNP-TV-Z]{6}$/');
    }
});

it('reintenta si el código ya existe y se rinde a los 5 choques', function (): void {
    filaCotizacionModelo(['code' => 'NS-2612-AAAAAA']);
    $seq = ['AAAAAA', 'BBBBBB'];
    $gen = new CodigoDeCotizacion(function () use (&$seq): string { return array_shift($seq); });
    expect($gen->nuevo(CarbonImmutable::parse('2026-12-10')))->toBe('NS-2612-BBBBBB');
    $n = 0;
    $siempre = new CodigoDeCotizacion(function () use (&$n): string {
        $n++;

        return 'AAAAAA';
    });
    expect(fn () => $siempre->nuevo(CarbonImmutable::parse('2026-12-10')))->toThrow(\RuntimeException::class);
    expect($n)->toBe(5);
});

it('crea tokens de 256 bits y compara en tiempo constante', function (): void {
    $a = TokenDeAcceso::nuevo();
    $b = TokenDeAcceso::nuevo();
    expect($a['token'])->toMatch('/^[0-9a-f]{64}$/')
        ->and($a['hash'])->toBe(hash('sha256', $a['token']))
        ->and($a['token'])->not->toBe($b['token'])
        ->and(TokenDeAcceso::coincide($a['hash'], $a['token']))->toBeTrue()
        ->and(TokenDeAcceso::coincide($a['hash'], $b['token']))->toBeFalse()
        ->and(TokenDeAcceso::coincide(null, $a['token']))->toBeFalse()
        ->and(TokenDeAcceso::coincide($a['hash'], strtoupper($a['token'])))->toBeFalse();
});

it('guarda el contacto cifrado', function (): void {
    filaCotizacionModelo();
    $fila = DB::table('sitios_cotizaciones')->first();
    expect($fila->contact_email)->not->toContain('ana.demo')
        ->and(Crypt::decryptString($fila->contact_name))->toBe('Ana Demo')
        ->and(SitiosCotizacion::first()->contact_email)->toBe('ana.demo@example.test');
});

it('los eventos son de solo inserción', function (): void {
    $c = filaCotizacionModelo();
    $e = SitiosCotizacionEvento::create(['cotizacion_id' => $c->id, 'type' => 'emitida', 'data' => ['estado' => 'emitida']]);
    expect($e->created_at)->not->toBeNull();
    expect(fn () => $e->update(['type' => 'otra']))->toThrow(\LogicException::class);
    expect(fn () => $e->delete())->toThrow(\LogicException::class);
    expect(SitiosCotizacionEvento::count())->toBe(1);
});

it('congela los montos después de aceptar', function (): void {
    $c = filaCotizacionModelo(['status' => 'aceptada']);
    expect(fn () => $c->update(['total' => 1]))->toThrow(\LogicException::class);
    $c->refresh();
    $c->update(['status' => 'pago_pendiente']); // cambiar el estado sí se puede
    expect($c->fresh()->total)->toBe(79990);
    $emitida = filaCotizacionModelo(['code' => 'NS-2612-CCCCCC']);
    $emitida->update(['total' => 80000]); // antes de aceptar, el panel puede corregir
    expect($emitida->fresh()->total)->toBe(80000);
});

it('congela la constancia después de aceptar', function (string $campo, mixed $valor): void {
    $c = filaCotizacionModelo(['status' => 'aceptada', 'accepted_at' => now(), 'retracto_excluido_at' => now()]);
    expect(fn () => $c->update([$campo => $valor]))->toThrow(\LogicException::class);
})->with([
    'accepted_at' => ['accepted_at', '2030-01-01 00:00:00'],
    'retracto_excluido_at' => ['retracto_excluido_at', null],
    'plazo_max' => ['plazo_max', 9],
    'valid_until' => ['valid_until', '2027-01-01'],
    'volver a emitida' => ['status', 'emitida'],
]);
```

**Verificación:** rojo y verde de `tests/Feature/Sitios/CotizacionModeloTest.php` con
`bash $S/verificar.sh sitios-cotizador-motor 2 [--rojo] '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/CotizacionModeloTest.php"'`
→ verde `11 passed`.

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-cotizador-motor 2 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add` acotado de los nuevos y
`git commit --only -m "feat(sitios): tablas de cotizaciones y eventos, código y token" -- filament-admin/database/migrations/2026_12_11_000101_create_sitios_cotizaciones_table.php filament-admin/database/migrations/2026_12_11_000102_create_sitios_cotizacion_eventos_table.php filament-admin/app/Models/SitiosCotizacion.php filament-admin/app/Models/SitiosCotizacionEvento.php filament-admin/app/Sitios/Cotizador/CodigoDeCotizacion.php filament-admin/app/Sitios/Cotizador/TokenDeAcceso.php filament-admin/tests/Feature/Sitios/CotizacionModeloTest.php`.

## Verificación final

```
bash $S/verificar.sh sitios-cotizador-motor final '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest"'
bash $S/verificar.sh sitios-cotizador-motor final '~/bin/carga-segura phpstan -- bash -c "cd filament-admin && vendor/bin/phpstan analyse --memory-limit=1G --no-progress"'
bash $S/verificar.sh sitios-cotizador-motor final '~/bin/carga-segura pint -- bash -c "cd filament-admin && vendor/bin/pint --test app/Sitios/Cotizador app/Sitios/Catalogo/Catalogo.php app/Models/SitiosCotizacion.php app/Models/SitiosCotizacionEvento.php database/migrations/2026_12_11_000101_create_sitios_cotizaciones_table.php database/migrations/2026_12_11_000102_create_sitios_cotizacion_eventos_table.php tests/Feature/Sitios/CotizadorTest.php tests/Feature/Sitios/CotizacionModeloTest.php"'
bash $S/verificar.sh sitios-cotizador-motor final 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-cotizador-motor/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD -- astro-front)"'
bash $S/verificar.sh sitios-cotizador-motor final 'red-team-fuzzer --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-cotizador-motor/base.txt)" .'
bash $S/verificar.sh sitios-cotizador-motor final 'universal-pattern-detector --with-semgrep --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-cotizador-motor/base.txt)" .'
```

Criterio heredado: si un `bloqueo.md` de un plan anterior (`sitios-astro-scaffold`, `sitios-catalogo-y-paginas`,
`sitios-contacto-seguro`) lista fallos previos de la suite de `filament-admin`, se acepta que fallen exactamente
esos y ningún otro; el constructor copia la lista y la salida a `bloqueo.md` de este plan. Sin esa lista, la suite
debe terminar en 0.

## Respuesta a la crítica

- Esta parte es la Tarea 1 y la Tarea 2 del plan `sitios-cotizador`, que pasó 6 rondas de crítica (opus). Ninguna
  objeción de la ronda 6 toca el motor ni el modelo: el texto de esas dos tareas es el que sobrevivió a las rondas
  1 a 5 (ver `sitios-cotizador/cuerpo.md`, `## Respuesta a la crítica`), sin cambios.
- El estado `anulada` y los estados de pago existen solo como valores de `status`; ninguna transición nueva entra aquí.

## Fuera de alcance

- La API (`POST`, `GET`, aceptar), el correo, el aviso a Telegram y la purga: `sitios-cotizador-emitir` y
  `sitios-cotizador-aceptar`. Las islas de `astro-sitios`: `sitios-cotizador-islas`.
- El cobro y los estados de pago: `sitios-pago-flow`. Recurso Filament de cotizaciones: slug futuro.
- Aprobación de precios (`aprobado_por_cesar`, `SITIOS_PRECIOS_APROBADOS`): César.
- Cualquier archivo de `astro-front/`; push, PR y merge.

PLAN_LISTO
