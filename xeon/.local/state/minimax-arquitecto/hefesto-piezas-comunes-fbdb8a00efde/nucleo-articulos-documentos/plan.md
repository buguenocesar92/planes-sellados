# Plan: módulos `articulos` y `documentos` del núcleo (piezas comunes §1.0, plan 3 de 7)

Spec: `docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md` §8.1, §8.2, anexo B P4, anexo C V5 y anexo D
P-1..P-4, P-10, P-11 (commit 6783e35c de esta rama). Entidad Hefesto. Rama `feature/nucleo-piezas-comunes-spec`.
**Depende de `nucleo-comun`** (mismo worktree): `PerteneceATenant`, `ResolutorDeTenant`, `Dinero`, `Cantidad`,
`DineroCast`, `CantidadCast`, `Outbox`, `Arranque` de comun. Se construye después de que `nucleo-comun` esté aprobado y
commiteado en la rama.
**Depende además de** (decisiones del arquitecto del 1-dic sobre la respuesta a dev-6a):
- `nucleo-comun-secuencias`: `Secuencias::siguiente` numera los documentos (Tarea 4);
- `nucleo-caja`: los contratos `Cobrable`, sus enums y `Caja::pagadoNeto` (Tarea 8);
- `nucleo-clientes`: `FuenteDeDatosDelCliente` y `Cliente` (Tarea 9).

Orden de construcción: `comun` → `comun-secuencias` → `caja` → `clientes` → **este plan** → `inventario`.

## Diagnóstico

- **Cálculo de dinero** (port PHP en `packages/hefesto-php/src/Chile/`; no hay FFI):
  - `Checkout::lineTotal(int $unitPrice, int $quantityMilli): int` (`Checkout.php:14`): half-up en milésimas. Ejemplo: 1590 × 125 = 199.
  - `Checkout::saleTotals(array $lineTotals, int $discount): SaleTotals{subtotal, discount, total}` (`:47`): lanza `NucleoException(DiscountExceedsSubtotal)` si el descuento pasa el subtotal.
  - `Checkout::portion(int $amount, int $partMilli, int $wholeMilli): int` (`:131`): proporción half-up; sirve para el porcentaje en bps con `portion($bruto, $bps, 10000)`.
  - `Iva::fromNet(int $net, int $rateBps = 1900): Breakdown{net, vat, total}` (`Iva.php:14`): IVA half-up.
  - `Iva::fromGross(int $total, int $rateBps = 1900): Breakdown` (`:30`): neto half-up, `vat = total − net`.
  - `Sale::breakdownFromGrossLines(array, int): Breakdown` (`Sale.php:13`) y `Sale::allocate(int $total, array $weights): list<int>` (`:50`): reparto por mayor resto con suma exacta.
  - Errores: `Hefesto\Core\NucleoException` con `NucleoError::{NegativeAmount, Overflow, DiscountExceedsSubtotal, InvalidRate}`.
- **PDF:** `barryvdh/laravel-dompdf ^3.1` (`composer.json:16`). API: `Barryvdh\DomPDF\PDF::loadView(string $view, array $data = []): self` (`vendor/barryvdh/laravel-dompdf/src/PDF.php:140`), `loadHTML(string)` (`:104`), `setOption` (`:152`) y `output(): string` (`:185`); fachada `Barryvdh\DomPDF\Facade\Pdf`.
- **QR:** `bacon/bacon-qr-code ^3.1` (`composer.json:17`). Se genera con `new Writer(new ImageRenderer(new RendererStyle(220), new SvgImageBackEnd()))` y `->writeString($url): string` (SVG). Rutas: `src/Writer.php:20,32`, `Renderer/ImageRenderer.php:16`, `Renderer/RendererStyle/RendererStyle.php:19` y `Renderer/Image/SvgImageBackEnd.php`. El SVG entra al HTML como `data:image/svg+xml;base64,…`.
- **Máquina de estados por tipo.** `HasDeclarativeStateMachine` cachea la máquina **por clase** (`stateMachinePath()` es estático). Por eso cada tipo de documento es una **subclase** de `Documento` que pone la máquina (STI sobre `doc_documentos`, columna `tipo`). `registrarTipo` asocia `tipo → clase`. `Documento` base no usa el trait.
- **Cobro** (respuesta a dev-6a H1; decisión 3 del arquitecto). Ningún plan implementaba `Cobrable` para `Documento`: caja lo mandaba a documentos y documentos a caja.
  - Ahora lo implementa `Documento` en la Tarea 8, con el contrato de caja (`.superpowers/minimax/nucleo-caja/plan.md`, Tarea 1: `saldoPendiente(Naturaleza)`, `admiteCobro(TipoCobro, Naturaleza)`, `mediosPermitidos()`).
  - `saldoPendiente` usa `Caja::pagadoNeto` (`nucleo-caja/plan.md`, Tarea 3) si caja está instalada; si no, falla cerrado.
  - Un tipo es cobrable solo si su `TipoDeDocumento` lo declara (`cobrable: true`), así que `informe_visita` de mantenciones no recibe cobros (MAN P-4).
- **Numeración** (respuesta a dev-6a #1 y H4; decisión 1). La tabla propia `doc_secuencias` desaparece: el `Numerador` delega en `Secuencias::siguiente("doc.<tipo>", inicio)` de `nucleo-comun-secuencias`, que también usan inventario y las verticales. El test de bloqueo entre dos conexiones se mueve a ese plan.
- **dompdf sin endurecer** (respuesta a dev-6a H6/I2; decisión 6).
  - La versión previa hacía `Pdf::loadHTML` sin opciones (Tarea 6). `barryvdh/laravel-dompdf` resuelve `dompdf.options` desde `config` en cada `make` (`vendor/barryvdh/laravel-dompdf/src/ServiceProvider.php:30-44`), con `chroot = realpath(base_path())` (`config/dompdf.php:81`), `enable_javascript = true` (`:248`) y `enable_remote = false` (`:270`).
  - Una app que publique su `config/dompdf.php` con `enable_remote = true` abre SSRF por `<img src>`. Además, el `chroot` en la raíz del proyecto permite incrustar cualquier archivo del proyecto.
  - `Impresor` fija sus propias opciones con `PDF::setOption(array)` (`src/PDF.php:152`) y las lee con `getDomPDF()->getOptions()` (`:85`; getters en `vendor/dompdf/dompdf/src/Options.php:596,999,1025,1051`).
- **QR** (respuesta a dev-6a #13; decisión 5). `URL::signedRoute` depende de `APP_KEY`: rotarla invalida todos los QR impresos, y la URL expone el ULID. Se reemplaza por un token aleatorio de 256 bits que se guarda solo como sha256 en `doc_verificaciones`. Un hash sin clave basta aquí porque el espacio es de 2^256, a diferencia de un RUT.
- **Seudonimización** (respuesta a dev-6a H2; decisión 3). Nadie seudonimizaba la instantánea del cliente ni los PDF de un titular suprimido. `ArchivoEmitido` era inmutable sin salida, y `guardar` no recibía el titular. Se resuelve en la Tarea 9 con una `FuenteDeDatosDelCliente` de documentos.
- **Transacción del test.** El `Arranque` deja `DB::transactionLevel() === 1` durante el test (molde de comun, `.superpowers/minimax/nucleo-comun/plan.md:79`), así que un test de «fuera de una transacción» debe salir antes de esa transacción con `while (DB::transactionLevel() > 0) { DB::rollBack(); }`. Es inofensivo, porque `rollBack` no hace nada en el nivel 0 (`vendor/laravel/framework/src/Illuminate/Database/Concerns/ManagesTransactions.php:273,282`). La versión previa del test de la Tarea 4 no lo hacía y habría quedado rojo.
- **Molde de tests.** Igual que en `nucleo-comun`: `Arranque` con `addPsr4` en runtime y `migrate:fresh --path=…` una vez, y transacción por test. Base local SQLite en memoria (`DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`); el CI corre MariaDB.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: los tipos de documento son subclases de un modelo Eloquent (herencia simple de tabla del framework, no una jerarquía nueva) y el registro de tipos es un array; ninguna decisión llega a 3 ramas de comportamiento intercambiable. `FuenteDocumentos` (Tarea 9) implementa un contrato de otro módulo, y la bandera `SupresionEnCurso` es un guardia de proceso; ninguno es un patrón del catálogo.

## Global

- Namespaces `Hefesto\Modulos\Articulos\` (`presets/modulos/articulos/`) y `Hefesto\Modulos\Documentos\` (`presets/modulos/documentos/`). Prefijos de tabla `art_` y `doc_`; PK ULID; `tenant_id string(64)` indexado; dinero en `bigInteger`.
- Tests en `tests/Generador/Modulos/Documentos/` (namespace `Tests\Generador\Modulos\Documentos`), con un `Arranque` propio:
  - llama a `Tests\Generador\Modulos\Comun\Arranque::registrarAutoload()`;
  - agrega `addPsr4` para los dos módulos;
  - registra los providers `ComunServiceProvider`, `ArticulosServiceProvider` y `DocumentosServiceProvider`;
  - corre `migrate:fresh` con `--path` = `database/migrations` + migraciones de comun + fixtures de comun + `presets/modulos/articulos/database/migrations` + `presets/modulos/documentos/database/migrations`, solo si no existe `doc_documentos`;
  - transacción por test, como comun;
  - `conTenant()` delega en el de comun;
  - la Tarea 8 le agrega el autoload y las migraciones de `caja` (sin registrar `CajaServiceProvider` por omisión);
  - la Tarea 9 le agrega `clientes`: autoload, `ClientesServiceProvider` registrado **antes** de `DocumentosServiceProvider`, migraciones y las claves `comun.indice.*` de prueba.
- Disco de PDF en tests: `Storage::fake('documentos')`, y `config('documentos.disco')` = `documentos`.
- PHPStan nivel 8 sin baseline nuevo. Commits en español con `git commit --only`, sin atribución a IA.
- Carga: todo lo pesado por `~/bin/carga-segura`, sin subir `CARGA_MAX_*`. Nunca `pkill -f`. Sin docker en local.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Prefijo de Pest local: `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`.
- **Mensajes al usuario en español**, exactamente como se citan en los tests.

## Tarea 1 — `articulos`: catálogo con SKU y código de barras únicos por tenant

**Archivos:**
- `presets/modulos/articulos/{README.md, config/articulos.php}`.
- `src/ArticulosServiceProvider.php`, con la constante `HABILIDADES = ['articulos.ver', 'articulos.editar']`.
- Migración `database/migrations/0001_create_art_articulos_table.php`:
  - columnas: `ulid id`, `tenant_id`, `string tipo 16` (`producto|servicio`), `string sku 64`, `string codigo_barras 64 nullable`, `string nombre 200`, `text descripcion nullable`, `string unidad 16 default 'un'`, `string categoria 100 nullable`, `bigInteger precio`, `boolean precio_incluye_iva default false`, `boolean afecto_iva default true`, `bigInteger costo default 0`, `bigInteger stock_minimo default 0` (milésimas), `boolean controla_stock`, `boolean activo default true` y timestamps;
  - `unique(tenant_id, sku)` y `unique(tenant_id, codigo_barras)`.
- `src/Articulo.php`:
  - usa `PerteneceATenant` y `HasUlids`;
  - casts: `precio`, `costo` → `DineroCast`; `stock_minimo` → `CantidadCast`; booleanos.
  - `aLinea(): array` devuelve la instantánea `{articulo_id, nombre, sku, unidad, precio_unitario:int, precio_incluye_iva, afecto}`.
- `src/Articulos.php` (servicio):
  - `crear(array $datos): Articulo`;
  - valida `tipo` ∈ {producto, servicio}, `precio` `Dinero` ≥ 0 y `sku` no vacío;
  - `controla_stock` por omisión: `true` si es producto, `false` si es servicio;
  - un SKU o código de barras duplicado en el tenant lanza `ArticuloDuplicado` (`\DomainException`) con el mensaje «El SKU ya existe» o «El código de barras ya existe». Se chequea antes de insertar y además se traduce `UniqueConstraintViolationException`.

### Test de aceptación — `tests/Generador/Modulos/Documentos/ArticulosTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Articulos\ArticuloDuplicado;
use Hefesto\Modulos\Articulos\Articulos;
use Hefesto\Modulos\Articulos\ArticulosServiceProvider;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Tests\Generador\Modulos\Documentos\Arranque;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
});

function articuloBase(array $extra = []): array
{
    return array_merge(['tipo' => 'producto', 'sku' => 'SKU-1', 'nombre' => 'Tornillo', 'precio' => Dinero::clp(1590)], $extra);
}

it('crea un producto con valores por omisión', function () {
    $a = app(Articulos::class)->crear(articuloBase());
    expect($a->tenant_id)->toBe('A')->and($a->controla_stock)->toBeTrue()->and($a->afecto_iva)->toBeTrue()
        ->and($a->precio_incluye_iva)->toBeFalse()->and($a->precio->clp)->toBe(1590)->and($a->unidad)->toBe('un');
});

it('un servicio no controla stock por omisión', function () {
    expect(app(Articulos::class)->crear(articuloBase(['tipo' => 'servicio', 'sku' => 'S-1']))->controla_stock)->toBeFalse();
});

it('rechaza SKU duplicado en el mismo tenant', function () {
    $s = app(Articulos::class);
    $s->crear(articuloBase());
    $s->crear(articuloBase(['nombre' => 'Otro']));
})->throws(ArticuloDuplicado::class, 'El SKU ya existe');

it('rechaza código de barras duplicado en el mismo tenant', function () {
    $s = app(Articulos::class);
    $s->crear(articuloBase(['codigo_barras' => '7800000000017']));
    $s->crear(articuloBase(['sku' => 'SKU-2', 'codigo_barras' => '7800000000017']));
})->throws(ArticuloDuplicado::class, 'El código de barras ya existe');

it('el mismo SKU en otro tenant es válido y varios sin código de barras conviven', function () {
    $s = app(Articulos::class);
    $s->crear(articuloBase());
    $s->crear(articuloBase(['sku' => 'SKU-2']));
    Arranque::conTenant('B');
    expect($s->crear(articuloBase())->tenant_id)->toBe('B');
});

it('rechaza tipo desconocido y precio negativo', function (array $malo) {
    app(Articulos::class)->crear(articuloBase($malo));
})->with([[['tipo' => 'kit']], [['precio' => Dinero::clp(-1)]], [['sku' => '']]])->throws(InvalidArgumentException::class);

it('aLinea entrega la instantánea que copia la línea', function () {
    $a = app(Articulos::class)->crear(articuloBase(['precio_incluye_iva' => true]));
    expect($a->aLinea())->toBe([
        'articulo_id' => $a->id, 'nombre' => 'Tornillo', 'sku' => 'SKU-1', 'unidad' => 'un',
        'precio_unitario' => 1590, 'precio_incluye_iva' => true, 'afecto' => true,
    ]);
});

it('declara sus habilidades', function () {
    expect(ArticulosServiceProvider::HABILIDADES)->toBe(['articulos.ver', 'articulos.editar']);
});
```

### Pasos
1. Rojo: `bash $S/verificar.sh nucleo-articulos-documentos 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Documentos/ArticulosTest.php'`
2. Implementar el módulo `articulos` y el `Arranque` de Documentos.
3. Verde con el mismo comando, sin `--rojo`.
4. `bash $S/verificar.sh nucleo-articulos-documentos 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. `bash $S/verificar.sh nucleo-articulos-documentos 1 './vendor/bin/pint --test presets/modulos/articulos tests/Generador/Modulos/Documentos'`
6. Commit: `feat(articulos): catálogo de productos y servicios con SKU y código de barras únicos por tenant`.

## Tarea 2 — `CalculadoraDeTotales` con vectores

**Archivos** (módulo `documentos`, sin base de datos):
- `presets/modulos/documentos/{README.md, config/documentos.php}`:
  - `config` trae `iva_redondeo` (`documento` | `linea`, por omisión `documento`), `iva_bps` (1900), `disco` (`local`) y `leyenda` («No constituye documento tributario»).
- `src/Calculo/LineaParaCalculo.php`, `final readonly`:
  - campos `int $precioUnitario`, `int $cantidadMilesimas`, `bool $afecto`, `bool $precioIncluyeIva`, `?string $descuentoTipo` (`porcentaje|monto|null`), `int $descuentoValor`;
  - el porcentaje va en **bps**: 1000 = 10 %, rango 0..10000. El monto va en CLP.
- `src/Calculo/TotalLinea.php` (`final readonly`: `bruto`, `descuento`, `descuentoGlobal`, `neto`, `iva`, `total`) y `src/Calculo/Totales.php` (`final readonly`: `netoAfecto`, `netoExento`, `iva`, `total`, `descuentoGlobal`, `list<TotalLinea> $lineas`).
- `src/Calculo/CalculadoraDeTotales.php`, método `calcular(array $lineas, int $descuentoGlobal = 0, ?string $politica = null, ?int $tasaBps = null): Totales`. Lo que es `null` sale de la configuración. Algoritmo, en este orden:
  1. `bruto_i = Checkout::lineTotal(precioUnitario, cantidadMilesimas)`.
  2. Descuento de línea:
     - `porcentaje`: `Checkout::portion(bruto_i, valor, 10000)`;
     - `monto`: `valor`, que debe ser ≤ `bruto_i`; si no, `DescuentoInvalido` («El descuento supera el valor de la línea»);
     - un porcentaje > 10000 o un valor negativo también lanzan `DescuentoInvalido`.
  3. `linea_i = bruto_i − desc_i`.
  4. Descuento global: `Checkout::saleTotals(linea_*, descuentoGlobal)`. Si salta `DiscountExceedsSubtotal`, se traduce a `DescuentoInvalido` («El descuento supera el subtotal»). Luego se reparte con `Sale::allocate(descuentoGlobal, linea_*)` y queda `lineaFinal_i`.
  5. Grupos: afecto con neto (A), afecto con IVA incluido (B) y exento (E).
     - Con política `documento`:
       - A: `Iva::fromNet(Σ A, tasa)`;
       - B: `Iva::fromGross(Σ B, tasa)`;
       - el IVA de cada grupo se reparte por línea con `Sale::allocate(iva_grupo, lineaFinal del grupo)`.
     - Con política `linea`: `Iva::fromNet` o `Iva::fromGross` por línea, y se suma.
     - En cada línea: si es A, `neto = lineaFinal` y `total = neto + iva`; si es B, `total = lineaFinal` y `neto = total − iva`; si es E, `iva = 0` y `neto = total = lineaFinal`.
  6. Totales del documento:
     - `netoAfecto = Σ neto(A ∪ B)`;
     - `netoExento = Σ E`;
     - `iva = Σ iva`;
     - `total = netoAfecto + netoExento + iva`.
  7. Si la política no es `documento` ni `linea`, `\InvalidArgumentException`.
- `presets/modulos/documentos/tests/vectores/totales.json`, con estos casos exactos (formato: `{caso, politica, tasa_bps, descuento_global, lineas:[{precio, cantidad_milesimas, afecto, incluye_iva, desc_tipo, desc_valor}], esperado:{neto_afecto, neto_exento, iva, total}}`):
  - `cot_descuento_linea`: precio 960000, cantidad 1000, afecto, sin IVA incluido, 10 % (1000 bps), política `documento` → `{864000, 0, 164160, 1028160}`.
  - `cot_exenta`: precio 5000, cantidad 2000, exento → `{0, 10000, 0, 10000}`.
  - `pos_granel`: precio 1590, cantidad 125, afecto, IVA incluido → total de línea 199; `Iva::fromGross(199)` → `{167, 0, 32, 199}`.
  - `politica_documento`: tres líneas de precio 3, cantidad 1000, afecto con neto → `{9, 0, 2, 11}`.
  - `politica_linea`: las mismas tres líneas con política `linea` → `{9, 0, 3, 12}`.
  - `descuento_global`: líneas 600 y 400, afectas con neto, descuento global 100 → `{900, 0, 171, 1071}`.
  - `bruto_vector_v1`: precio 28720, cantidad 1000, afecto, IVA incluido, política `documento` → `{24134, 0, 4586, 28720}`. Es el caso `from_gross` de `core-rs/vectores/v1` (`iva.json`): el total cobrado no pierde ni gana un peso.

### Test de aceptación — `tests/Generador/Modulos/Documentos/CalculadoraDeTotalesTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Documentos\Calculo\CalculadoraDeTotales;
use Hefesto\Modulos\Documentos\Calculo\DescuentoInvalido;
use Hefesto\Modulos\Documentos\Calculo\LineaParaCalculo;
use Tests\Generador\Modulos\Documentos\Arranque;

beforeEach(fn () => Arranque::registrarAutoload());

function lineaCalc(int $precio, int $milesimas, bool $afecto = true, bool $incluyeIva = false, ?string $tipo = null, int $valor = 0): LineaParaCalculo
{
    return new LineaParaCalculo($precio, $milesimas, $afecto, $incluyeIva, $tipo, $valor);
}

it('cumple los vectores de totales', function (array $v) {
    $lineas = array_map(fn (array $l) => lineaCalc($l['precio'], $l['cantidad_milesimas'], $l['afecto'], $l['incluye_iva'], $l['desc_tipo'], $l['desc_valor']), $v['lineas']);
    $t = (new CalculadoraDeTotales)->calcular($lineas, $v['descuento_global'], $v['politica'], $v['tasa_bps']);
    expect([$t->netoAfecto, $t->netoExento, $t->iva, $t->total])
        ->toBe([$v['esperado']['neto_afecto'], $v['esperado']['neto_exento'], $v['esperado']['iva'], $v['esperado']['total']], $v['caso']);
})->with(fn () => array_map(fn (array $v) => [$v], json_decode((string) file_get_contents(base_path('presets/modulos/documentos/tests/vectores/totales.json')), true, flags: JSON_THROW_ON_ERROR)));

it('el desglose por línea suma exacto al documento', function () {
    $t = (new CalculadoraDeTotales)->calcular([lineaCalc(3, 1000), lineaCalc(3, 1000), lineaCalc(3, 1000)], 0, 'documento', 1900);
    expect(array_sum(array_map(fn ($l) => $l->iva, $t->lineas)))->toBe($t->iva)
        ->and(array_sum(array_map(fn ($l) => $l->total, $t->lineas)))->toBe($t->total);
});

it('el descuento del cotizador da el neto e IVA del MVP', function () {
    $t = (new CalculadoraDeTotales)->calcular([lineaCalc(960000, 1000, tipo: 'porcentaje', valor: 1000)]);
    expect($t->lineas[0]->bruto)->toBe(960000)->and($t->lineas[0]->descuento)->toBe(96000)
        ->and($t->netoAfecto)->toBe(864000)->and($t->iva)->toBe(164160)->and($t->total)->toBe(1028160);
});

it('rechaza descuentos que superan la línea o el subtotal', function (array $lineas, int $global, string $mensaje) {
    expect(fn () => (new CalculadoraDeTotales)->calcular($lineas, $global))->toThrow(DescuentoInvalido::class, $mensaje);
})->with([
    [[lineaCalc(1000, 1000, tipo: 'monto', valor: 1001)], 0, 'El descuento supera el valor de la línea'],
    [[lineaCalc(1000, 1000, tipo: 'porcentaje', valor: 10001)], 0, 'El descuento supera el valor de la línea'],
    [[lineaCalc(1000, 1000)], 1001, 'El descuento supera el subtotal'],
]);

it('rechaza una política desconocida', function () {
    (new CalculadoraDeTotales)->calcular([lineaCalc(1, 1000)], 0, 'total', 1900);
})->throws(InvalidArgumentException::class);
```

### Pasos
Rojo, verde, PHPStan y Pint como en la Tarea 1, con `verificar.sh nucleo-articulos-documentos 2` sobre `CalculadoraDeTotalesTest.php`. Commit: `feat(documentos): calculadora de totales con IVA por documento o por línea y vectores propios`.

## Tarea 3 — Tipos de documento y emisor por tenant

**Archivos:**
- Migración `0001_create_doc_emisores_table.php`: `ulid id`, `tenant_id` con `unique`, `string razon_social 200`, `string rut 12`, `string giro 200 nullable`, `string direccion 255 nullable`, `string correo 191 nullable`, `string telefono 32 nullable`, `string logo_ruta 255 nullable`, `boolean persona_natural default false` y timestamps.
- `src/Emisor.php`:
  - modelo con `PerteneceATenant` y `HasUlids`, `$guarded = []`;
  - `static actual(): self` devuelve el del tenant o lanza `EmisorNoConfigurado` («Configure los datos del emisor antes de emitir»);
  - `instantanea(): array` devuelve `{razon_social, rut, giro, direccion, correo, telefono}`;
  - al guardar, valida el RUT con `Hefesto\Chile\Rut::parse` y guarda `canonical()`.
- `src/Tipos/TipoDeDocumento.php`, `final readonly`:
  - campos: `string $tipo`, `class-string<Documento> $clase`, `string $prefijo`, `bool $tributario = false`, `string $anulacion = 'documento'` (`documento|transicion`), `int $inicio = 1`, `?string $vista = null`, `bool $cobrable = false` (al final, para no romper los argumentos con nombre; lo usa la Tarea 8);
  - el constructor valida `anulacion`, que `$clase` sea subclase de `Documento`, que `$tipo` calce con `/\A[a-z][a-z0-9_]*\z/` y mida a lo más 40 (es parte de la clave `doc.<tipo>` de `Secuencias`), y que `$inicio ≥ 1`. Si no, `\InvalidArgumentException`.
- `src/Tipos/RegistroDeTipos.php` (singleton):
  - `registrar(TipoDeDocumento $t): void`: registrar dos veces el mismo `tipo` lanza `\LogicException`;
  - `obtener(string $tipo): TipoDeDocumento`: si no existe, `TipoNoRegistrado`;
  - `todos(): list`.
- `src/Documentos.php` (fachada de servicio): `registrarTipo(TipoDeDocumento $t)` delega en el registro.
- `DocumentosServiceProvider`:
  - `HABILIDADES = ['documentos.ver', 'documentos.emitir', 'documentos.anular']`;
  - registra las vistas con `loadViewsFrom(__DIR__.'/../resources/views', 'documentos')`;
  - registra el singleton del registro.

### Test de aceptación — `tests/Generador/Modulos/Documentos/TiposYEmisorTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Documentos\Documento;
use Hefesto\Modulos\Documentos\Documentos;
use Hefesto\Modulos\Documentos\DocumentosServiceProvider;
use Hefesto\Modulos\Documentos\Emisor;
use Hefesto\Modulos\Documentos\EmisorNoConfigurado;
use Hefesto\Modulos\Documentos\Tipos\RegistroDeTipos;
use Hefesto\Modulos\Documentos\Tipos\TipoDeDocumento;
use Hefesto\Modulos\Documentos\Tipos\TipoNoRegistrado;
use Tests\Generador\Modulos\Documentos\Arranque;
use Tests\Generador\Modulos\Documentos\Fixtures\DocumentoDePrueba;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
});

it('registra y obtiene un tipo', function () {
    app(Documentos::class)->registrarTipo(new TipoDeDocumento('cotizacion', DocumentoDePrueba::class, 'COT-', anulacion: 'transicion', inicio: 1001));
    $t = app(RegistroDeTipos::class)->obtener('cotizacion');
    expect($t->prefijo)->toBe('COT-')->and($t->tributario)->toBeFalse()->and($t->anulacion)->toBe('transicion')->and($t->inicio)->toBe(1001);
});

it('no permite registrar dos veces el mismo tipo', function () {
    $r = app(RegistroDeTipos::class);
    $r->registrar(new TipoDeDocumento('x', DocumentoDePrueba::class, 'X-'));
    $r->registrar(new TipoDeDocumento('x', DocumentoDePrueba::class, 'X-'));
})->throws(LogicException::class);

it('un tipo desconocido lanza TipoNoRegistrado', function () {
    app(RegistroDeTipos::class)->obtener('nada');
})->throws(TipoNoRegistrado::class);

it('valida la anulación y la clase del tipo', function (string $anulacion, string $clase) {
    new TipoDeDocumento('y', $clase, 'Y-', anulacion: $anulacion);
})->with([['borrar', DocumentoDePrueba::class], ['documento', \stdClass::class]])->throws(InvalidArgumentException::class);

it('valida el nombre del tipo, que forma parte de la clave de la secuencia', function (string $tipo) {
    new TipoDeDocumento($tipo, DocumentoDePrueba::class, 'X-');
})->with(['Mal Tipo', 'doc-x', '1doc', str_repeat('a', 41)])->throws(InvalidArgumentException::class);

it('un tipo no es cobrable salvo que lo declare', function () {
    expect((new TipoDeDocumento('a', DocumentoDePrueba::class, 'A-'))->cobrable)->toBeFalse()
        ->and((new TipoDeDocumento('b', DocumentoDePrueba::class, 'B-', cobrable: true))->cobrable)->toBeTrue();
});

it('sin emisor configurado no hay emisor actual', function () {
    Emisor::actual();
})->throws(EmisorNoConfigurado::class, 'Configure los datos del emisor antes de emitir');

it('el emisor guarda el RUT canónico y entrega su instantánea', function () {
    Emisor::create(['razon_social' => 'Hefesto SpA', 'rut' => '76.111.111-6', 'giro' => 'Software']);
    expect(Emisor::actual()->instantanea())->toMatchArray(['razon_social' => 'Hefesto SpA', 'rut' => '76111111-6', 'giro' => 'Software']);
});

it('un emisor con RUT inválido no se guarda', function () {
    Emisor::create(['razon_social' => 'X', 'rut' => '76.111.111-0']);
})->throws(InvalidArgumentException::class);

it('el emisor es uno por tenant y no se ve desde otro', function () {
    Emisor::create(['razon_social' => 'A SpA', 'rut' => '76.111.111-6']);
    Arranque::conTenant('B');
    expect(fn () => Emisor::actual())->toThrow(EmisorNoConfigurado::class);
});

it('declara sus habilidades', function () {
    expect(DocumentosServiceProvider::HABILIDADES)->toBe(['documentos.ver', 'documentos.emitir', 'documentos.anular']);
});
```

Antes de escribir el test, verificar con `Hefesto\Chile\Rut::validate` que `76.111.111-6` es válido y `76.111.111-0` no. Si no fuera así, usar `76.086.428-5` y ajustar los dos casos. El constructor anota el RUT usado en `reporte.md`.

Fixture `tests/Generador/Modulos/Documentos/Fixtures/DocumentoDePrueba.php`: `extends Documento`, tipo `prueba` (la clase base de la Tarea 4 la filtra por `tipo`). Se crea aquí con lo mínimo y se completa en la Tarea 4.

### Pasos
Igual que en la Tarea 1, con `verificar.sh nucleo-articulos-documentos 3` sobre `TiposYEmisorTest.php`. Commit: `feat(documentos): registro de tipos y emisor por tenant`.

## Tarea 4 — `Documento`, líneas y numeración sin huecos (sobre `Secuencias`)

**Archivos:**
- Migración `0002_create_doc_documentos_table.php`:
  - columnas: `ulid id`, `tenant_id`, `string tipo 40`, `unsignedBigInteger correlativo nullable`, `string numero 64 nullable`, `string estado 32`, `ulid cliente_id nullable`, `text instantanea_cliente nullable`, `json instantanea_emisor nullable`, `date fecha`, `date vigente_hasta nullable`, `text notas nullable`, `text terminos nullable`, `bigInteger descuento_global default 0`, `bigInteger neto_afecto default 0`, `bigInteger neto_exento default 0`, `bigInteger iva default 0`, `bigInteger total default 0`, `timestamp emitido_en nullable`, `ulid archivo_id nullable`, `ulid referencia_documento_id nullable`, `text motivo nullable` y timestamps;
  - `unique(tenant_id, tipo, correlativo)`.
- Migración `0003_create_doc_lineas_table.php`: `ulid id`, `ulid documento_id` (FK cascade), `unsignedInteger orden`, `ulid articulo_id nullable`, `string nombre 200`, `string sku 64 nullable`, `string unidad 16`, `bigInteger precio_unitario`, `boolean precio_incluye_iva`, `boolean afecto`, `bigInteger cantidad` (milésimas), `string descuento_tipo 16 nullable`, `bigInteger descuento_valor default 0` y `bigInteger total_linea default 0`.
- **Sin tabla propia de secuencias:** `doc_secuencias` no existe. La numeración vive en `com_secuencias` (`nucleo-comun-secuencias`), con la clave `doc.<tipo>`.
- `src/Documento.php`:
  - modelo con `PerteneceATenant` y `HasUlids`, tabla `doc_documentos`;
  - cast `instantanea_cliente` → `CifradoCast::class.':array'` (de `hefesto/laravel-shared`); `instantanea_emisor` → array; dinero → `DineroCast`;
  - si la subclase define `const TIPO`, aplica un global scope por `tipo` y lo rellena en `creating`;
  - `lineas(): HasMany` (orden por `orden`);
  - `agregarLinea(array $instantanea, Cantidad $cantidad, ?string $descuentoTipo = null, int $descuentoValor = 0): LineaDocumento`: `$instantanea` es lo que entrega `Articulo::aLinea()`, o un array con las mismas claves sin `articulo_id`;
  - `recalcular(): Totales`: usa la calculadora con las líneas y guarda los totales y `total_linea`;
  - `estaEmitido(): bool`.
- `src/LineaDocumento.php`: modelo `HasUlids` con cast `cantidad` → `CantidadCast`.
- `src/Numeracion/Numerador.php` (recibe `RegistroDeTipos` y `Secuencias` por constructor):
  - `tomar(string $tipo): array{correlativo:int, numero:string}`:
    - `$t = registro->obtener($tipo)` (`TipoNoRegistrado` si no existe);
    - `$n = secuencias->siguiente("doc.{$tipo}", $t->inicio)`. `Secuencias` ya exige la transacción (`\LogicException` fuera de una) y aplica el patrón de bloqueo sin *gap lock*;
    - devuelve `['correlativo' => $n, 'numero' => $t->prefijo.$n]`;
  - `fijarSiguiente(string $tipo, int $n): void`:
    - si `n < 1`, o si `n` ≤ máximo `correlativo` emitido de ese tipo y tenant, `\DomainException` («El siguiente número debe ser mayor que el último emitido»). Esta regla es de documentos y va primero;
    - si no, delega en `secuencias->fijarSiguiente("doc.{$tipo}", $n)`, que además impide retroceder la secuencia («La secuencia no puede retroceder»).
- `Documentos::fijarSiguiente(string $tipo, int $n)` delega en el numerador.
- Fixture `tests/Generador/Modulos/Documentos/fixtures/statemachine/prueba.machine.json`, en `hefesto.statemachine/v1`: `machine` `DocumentoPrueba`, `field` `estado`, `initial` `borrador`, `states` `[borrador, emitido, anulado]`, `final` `[anulado]`. Transiciones:
  - `emitir`: de borrador a emitido;
  - `anular`: de borrador o emitido a anulado, con `auditReasonRequired: true`.
- `DocumentoDePrueba`:
  - `const TIPO = 'prueba'`;
  - usa `HasDeclarativeStateMachine` con la máquina del fixture;
  - `Arranque::preparar()` registra su tipo con `new TipoDeDocumento('prueba', DocumentoDePrueba::class, 'PRB-')` si no está.

### Test de aceptación — `tests/Generador/Modulos/Documentos/DocumentoYNumeracionTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Dinero\Cantidad;
use Hefesto\Modulos\Documentos\Documentos;
use Hefesto\Modulos\Documentos\Numeracion\Numerador;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Documentos\Arranque;
use Tests\Generador\Modulos\Documentos\Fixtures\DocumentoDePrueba;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
});

function lineaPrueba(int $precio, bool $afecto = true): array
{
    return ['nombre' => 'Ítem', 'sku' => null, 'unidad' => 'un', 'precio_unitario' => $precio, 'precio_incluye_iva' => false, 'afecto' => $afecto];
}

it('un borrador recalcula con las líneas copiadas', function () {
    $d = DocumentoDePrueba::create(['estado' => 'borrador', 'fecha' => '2026-12-01']);
    $d->agregarLinea(lineaPrueba(960000), Cantidad::unidades(1), 'porcentaje', 1000);
    $t = $d->recalcular();
    expect($t->total)->toBe(1028160)->and($d->fresh()->total->clp)->toBe(1028160)
        ->and($d->tipo)->toBe('prueba')->and($d->numero)->toBeNull();
});

it('el numerador entrega correlativos consecutivos con prefijo', function () {
    $n = app(Numerador::class);
    $r = DB::transaction(fn () => [$n->tomar('prueba'), $n->tomar('prueba')]);
    expect($r)->toBe([['correlativo' => 1, 'numero' => 'PRB-1'], ['correlativo' => 2, 'numero' => 'PRB-2']]);
});

it('la secuencia es por tenant', function () {
    $n = app(Numerador::class);
    DB::transaction(fn () => $n->tomar('prueba'));
    Arranque::conTenant('B');
    expect(DB::transaction(fn () => $n->tomar('prueba'))['correlativo'])->toBe(1);
});

it('tomar número fuera de una transacción es un error de programación', function () {
    while (DB::transactionLevel() > 0) {
        DB::rollBack(); // sale de la transacción que abre el Arranque
    }
    app(Numerador::class)->tomar('prueba');
})->throws(LogicException::class);

it('la numeración vive en com_secuencias con la clave doc.<tipo>', function () {
    DB::transaction(fn () => app(Numerador::class)->tomar('prueba'));
    expect(DB::table('com_secuencias')->where('tenant_id', 'A')->where('clave', 'doc.prueba')->value('siguiente'))->toEqual(2)
        ->and(\Illuminate\Support\Facades\Schema::hasTable('doc_secuencias'))->toBeFalse();
});

it('fijarSiguiente arranca la numeración importada', function () {
    app(Documentos::class)->fijarSiguiente('prueba', 1001);
    expect(DB::transaction(fn () => app(Numerador::class)->tomar('prueba'))['numero'])->toBe('PRB-1001');
});

it('fijarSiguiente no puede bajar del último emitido', function () {
    DocumentoDePrueba::create(['estado' => 'emitido', 'fecha' => '2026-12-01', 'correlativo' => 50, 'numero' => 'PRB-50', 'emitido_en' => now()]);
    expect(fn () => app(Documentos::class)->fijarSiguiente('prueba', 50))
        ->toThrow(DomainException::class, 'El siguiente número debe ser mayor que el último emitido');
    app(Documentos::class)->fijarSiguiente('prueba', 51);
    expect(DB::transaction(fn () => app(Numerador::class)->tomar('prueba'))['correlativo'])->toBe(51);
});
```

### Pasos
Igual que en la Tarea 1, con `verificar.sh nucleo-articulos-documentos 4` sobre `DocumentoYNumeracionTest.php`. El test de bloqueo entre dos conexiones ya no está aquí: vive en `nucleo-comun-secuencias`. Commit: `feat(documentos): documento con líneas copiadas y numeración correlativa sobre Secuencias`.

## Tarea 5 — Emisión inmutable y evento `documento.emitido`

**Archivos:**
- `Documento::emitir(?\Closure $alEmitir = null): self`, dentro de `DB::transaction`:
  1. Relee la fila con `lockForUpdate`. Si ya está emitido, `DocumentoYaEmitido` («El documento ya fue emitido»).
  2. Sin líneas, `\DomainException` («El documento no tiene líneas»).
  3. `recalcular()`.
  4. `Numerador::tomar($this->tipo)` → `correlativo` y `numero`.
  5. `instantanea_emisor = Emisor::actual()->instantanea()`.
  6. `emitido_en = now()`.
  7. Si hay `$alEmitir`, `$alEmitir($this)`. Si lanza, se revierte todo.
  8. PDF (Tarea 6). En esta tarea es un `Impresor` *null object* que se reemplaza en la Tarea 6; el test de esta tarea no mira el PDF.
  9. `save()` y `Outbox::publicar('documento.emitido', [...])` con el payload exacto del contrato v1 de la spec §3.5 (`version`, `tenant_id`, `tipo`, `documento_id`, `numero`, `emitido_en`, `tributario`, `precios_incluyen_iva`, `total`, `neto_afecto`, `neto_exento`, `iva` como `{cantidad, unidad}`, `receptor_id`, `emisor_id`, `origen`); sin `folio`. El test verifica las claves exactas y que no hay nombre, RUT ni folio. `Documento` gana la columna `origen` (string 40, no nula, por omisión `manual`).
- Inmutabilidad:
  - en `updating` de `Documento`: si `getOriginal('emitido_en')` no es null y cambia cualquier campo **salvo** `estado`, `updated_at` y `motivo`, lanza `DocumentoEmitidoInmutable` («Un documento emitido no se puede modificar»);
  - en `saving` y `deleting` de `LineaDocumento`: si su documento está emitido, la misma excepción;
  - en `deleting` de `Documento` emitido: la misma excepción.

### Test de aceptación — `tests/Generador/Modulos/Documentos/EmisionTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Dinero\Cantidad;
use Hefesto\Modulos\Documentos\DocumentoEmitidoInmutable;
use Hefesto\Modulos\Documentos\DocumentoYaEmitido;
use Hefesto\Modulos\Documentos\Emisor;
use Hefesto\Modulos\Documentos\EmisorNoConfigurado;
use Hefesto\StateMachine\TransitionContext;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Facades\Storage;
use Tests\Generador\Modulos\Documentos\Arranque;
use Tests\Generador\Modulos\Documentos\Fixtures\DocumentoDePrueba;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    Storage::fake('documentos');
    config(['documentos.disco' => 'documentos']);
    Queue::fake();
    Emisor::create(['razon_social' => 'Hefesto SpA', 'rut' => '76.111.111-6']);
});

function borradorConLinea(): DocumentoDePrueba
{
    $d = DocumentoDePrueba::create(['estado' => 'borrador', 'fecha' => '2026-12-01']);
    $d->agregarLinea(['nombre' => 'Servicio', 'sku' => 'S1', 'unidad' => 'un', 'precio_unitario' => 10000, 'precio_incluye_iva' => false, 'afecto' => true], Cantidad::unidades(1));

    return $d;
}

it('emitir fija número, totales, emisor y publica documento.emitido', function () {
    $d = borradorConLinea()->emitir();
    expect($d->numero)->toBe('PRB-1')->and($d->total->clp)->toBe(11900)->and($d->emitido_en)->not->toBeNull()
        ->and($d->instantanea_emisor['razon_social'])->toBe('Hefesto SpA');
    $evento = DB::table('com_outbox')->where('tipo', 'documento.emitido')->sole();
    $payload = json_decode($evento->carga, true, flags: JSON_THROW_ON_ERROR);
    // Contrato v1 (spec §3.5): claves EXACTAS, ni una más ni una menos.
    expect(array_keys($payload))->toEqualCanonicalizing([
        'version', 'tenant_id', 'tipo', 'documento_id', 'numero', 'emitido_en', 'tributario', 'precios_incluyen_iva',
        'total', 'neto_afecto', 'neto_exento', 'iva', 'receptor_id', 'emisor_id', 'origen',
    ]);
    expect($payload['documento_id'])->toBe($d->id)->and($payload['numero'])->toBe('PRB-1')
        ->and($payload['tenant_id'])->toBe('A')->and($payload['tipo'])->toBe('prueba')->and($payload['origen'])->toBe('manual');
    // Sin datos personales ni folio tributario en el evento.
    expect($payload)->not->toHaveKey('folio')->not->toHaveKey('rut')->not->toHaveKey('nombre');
    // Los montos viajan como {cantidad, unidad}.
    foreach (['total', 'neto_afecto', 'neto_exento', 'iva'] as $monto) {
        expect($payload[$monto])->toBeArray()->and(array_keys($payload[$monto]))->toEqualCanonicalizing(['cantidad', 'unidad'])
            ->and($payload[$monto]['cantidad'])->toBeInt()->and($payload[$monto]['unidad'])->toBe('clp');
    }
    expect($payload['total'])->toBe(['cantidad' => 11900, 'unidad' => 'clp']);
});

it('el closure de la vertical corre en la misma transacción y si falla no hay emisión ni número', function () {
    $d = borradorConLinea();
    expect(fn () => $d->emitir(function () { throw new RuntimeException('vertical falla'); }))->toThrow(RuntimeException::class);
    expect($d->fresh()->numero)->toBeNull()->and(DB::table('com_outbox')->count())->toBe(0);
    expect(borradorConLinea()->emitir()->numero)->toBe('PRB-1'); // el número no se perdió
});

it('no emite dos veces ni sin líneas ni sin emisor', function () {
    $d = borradorConLinea()->emitir();
    expect(fn () => $d->emitir())->toThrow(DocumentoYaEmitido::class, 'El documento ya fue emitido');
    $vacio = DocumentoDePrueba::create(['estado' => 'borrador', 'fecha' => '2026-12-01']);
    expect(fn () => $vacio->emitir())->toThrow(DomainException::class, 'El documento no tiene líneas');
    Arranque::conTenant('SIN-EMISOR');
    expect(fn () => borradorConLinea()->emitir())->toThrow(EmisorNoConfigurado::class);
});

it('un documento emitido es inmutable salvo su estado', function () {
    $d = borradorConLinea()->emitir();
    expect(fn () => $d->update(['notas' => 'cambio']))->toThrow(DocumentoEmitidoInmutable::class, 'Un documento emitido no se puede modificar');
    expect(fn () => $d->lineas()->first()->update(['precio_unitario' => 1]))->toThrow(DocumentoEmitidoInmutable::class);
    expect(fn () => $d->agregarLinea(['nombre' => 'X', 'sku' => null, 'unidad' => 'un', 'precio_unitario' => 1, 'precio_incluye_iva' => false, 'afecto' => true], Cantidad::unidades(1)))
        ->toThrow(DocumentoEmitidoInmutable::class);
    expect(fn () => $d->delete())->toThrow(DocumentoEmitidoInmutable::class);
    $d->transition('anular', new TransitionContext(reason: 'error de digitación'));
    expect($d->fresh()->estado)->toBe('anulado');
});
```

### Pasos
Igual que en la Tarea 1, con `verificar.sh nucleo-articulos-documentos 5` sobre `EmisionTest.php`. Commit: `feat(documentos): emisión inmutable con número, instantáneas y evento documento.emitido`.

## Tarea 6 — `Impresor`, PDF con QR, `ArchivoEmitido` y vista previa

**Archivos:**
- Migración `0004_create_doc_archivos_table.php` (toma el número que dejó libre `doc_secuencias`): `ulid id`, `tenant_id`, `string origen_tipo`, `string origen_id 64`, `string ruta 255`, `char sha256 64`, `timestamp emitido_en`, `string titular_tipo nullable`, `string titular_id 64 nullable`; índices `(tenant_id, origen_tipo, origen_id)` y `(tenant_id, titular_tipo, titular_id)`. El titular (p. ej. el `Cliente`) permite localizar todos los PDF de una persona al suprimir: `ArchivoEmitido::delTitular(Model $t)` (pedido de dev-6a).
- Migración `0005_create_doc_verificaciones_table.php`: `ulid id`, `string tenant_id 64` indexado, `string origen_tipo`, `string origen_id 64`, `char token_hash 64` **unique**, `timestamp revocado_en nullable`, timestamps; índice `(tenant_id, origen_tipo, origen_id)`.
- `src/Impresion/PdfGenerado.php`, `final readonly`: `string $bytes`, `string $sha256`.
- `src/Impresion/Impresor.php`:
  - `html(string $vista, array $datos, ?string $urlQr = null, bool $borrador = false): string` arma los datos de la vista:
    - `$emisor` = `Emisor::actual()->instantanea()`;
    - `$leyenda` = `config('documentos.leyenda')`;
    - `$qr` = si hay `urlQr`, data URI del SVG de bacon con `RendererStyle(220)`; si no, null;
    - `$borrador` = el flag;
    - y renderiza con `view($vista, …)->render()`.
    - si en `$datos` viene `emisor` (la instantánea guardada de un documento ya emitido), se usa esa y no `Emisor::actual()`. Así se regenera un PDF con el emisor de su fecha (Tarea 9);
    - `$logo` = el logo del emisor como **data URI**: si `doc_emisores.logo_ruta` no es null, lee los bytes de `Storage::disk(config('documentos.disco'))`, detecta el MIME por contenido (`finfo`) y solo acepta `image/png` o `image/jpeg`; si no, null. La ruta o una URL **nunca** entran al HTML;
  - `motor(string $html): \Barryvdh\DomPDF\PDF` devuelve `app('dompdf.wrapper')` con las opciones **fijadas antes** de `loadHTML($html)`, sin importar la `config/dompdf.php` de la app (decisión 6):
    - `isRemoteEnabled = false`, `isPhpEnabled = false`, `isJavascriptEnabled = false`;
    - `chroot` = `realpath(__DIR__.'/../../resources')`, el directorio de vistas y recursos del módulo;
  - `pdf(string $vista, array $datos, ?string $urlQr = null, bool $borrador = false): PdfGenerado` hace `$this->motor($this->html(...))->output()` y calcula el sha256. Nadie en el módulo llama a `Pdf::loadHTML` ni a `loadView` sin pasar por `motor`.
- Vistas:
  - `resources/views/base.blade.php`: layout con el emisor arriba (razón social, RUT, giro, contacto, y el `$logo` si no es null, con `alt` = razón social) y la leyenda al pie;
  - si `$borrador`, una marca de agua «BORRADOR» en `<div class="marca-borrador">`;
  - si `$qr`, `<img alt="Código QR de verificación" src="{{ $qr }}">`;
  - `resources/views/documento.blade.php`: extiende la base y lista número, fecha, cliente (de la instantánea), líneas y totales en CLP con separador de miles `.`.
- **Resolución de vista:** `view()->exists("documentos.{$tipo}")` (la app la sobrescribe), o `TipoDeDocumento::vista`, o `documentos::documento`.
- `src/ArchivoEmitido.php`:
  - modelo con `PerteneceATenant` y `HasUlids`;
  - `static guardar(Model $origen, PdfGenerado $pdf, ?Model $titular = null): self` escribe en `Storage::disk(config('documentos.disco'))` la ruta `documentos/{tenant}/{ulid}.pdf`, guarda el sha256 y, si hay titular, `titular_tipo = $titular->getMorphClass()` y `titular_id = $titular->getKey()`;
  - `static delTitular(Model $titular): Collection<int, self>` filtra por esas dos columnas (con el scope del tenant);
  - `leer(): string`: si el sha256 del archivo no coincide, `ArchivoAlterado` («El archivo fue alterado»);
  - `updating` y `deleting` lanzan `\LogicException` (inmutable). La Tarea 9 agrega la única salida, `reemplazarPorSupresion`.
- `src/Verificacion/Verificaciones.php` (decisión 5):
  - `emitir(Model $origen): string`: token = base64url sin relleno de `random_bytes(32)` (43 caracteres). Guarda **solo** `token_hash = hash('sha256', $token)`, con `origen_tipo` y `origen_id`, y devuelve el token. Nada se deriva de `APP_KEY` ni del id del documento;
  - `resolver(string $token): ?Model`: busca por `hash('sha256', $token)` con `revocado_en` null y devuelve el origen. Busca **sin** el scope del tenant (la página pública no tiene tenant y el portador del token de 256 bits es quien verifica), y carga el origen con `withoutGlobalScope(TenantScope::class)`. Un token desconocido o revocado da null;
  - `revocar(Model $origen): int` fija `revocado_en` en las verificaciones vigentes del origen y devuelve cuántas.
- `Documento::emitir()` usa el `Impresor` real. Si `config('documentos.url_verificacion')` no está vacía, emite una verificación y pasa `rtrim(url, '/').'/'.$token` como URL del QR; si no, no hay QR y no se crea verificación. Guarda el PDF con `ArchivoEmitido::guardar($this, $pdf)` (la Tarea 9 agrega el titular) y fija `archivo_id`. `config/documentos.php` agrega `url_verificacion => env('DOCUMENTOS_URL_VERIFICACION')`.
- `Documento::vistaPrevia(): PdfGenerado`: `Impresor::pdf(..., borrador: true)` sin número, sin guardar nada y sin outbox.
- Ruta pública de verificación (`/v/{token}`, sin PII): fuera de alcance; la expone la vertical o el portal con `Verificaciones::resolver`. El módulo no registra rutas públicas.

### Test de aceptación — `tests/Generador/Modulos/Documentos/ImpresionTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Dinero\Cantidad;
use Hefesto\Modulos\Documentos\ArchivoAlterado;
use Hefesto\Modulos\Documentos\ArchivoEmitido;
use Hefesto\Modulos\Documentos\Emisor;
use Hefesto\Modulos\Documentos\Impresion\Impresor;
use Hefesto\Modulos\Documentos\Verificacion\Verificaciones;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Facades\Storage;
use Tests\Generador\Modulos\Documentos\Arranque;
use Tests\Generador\Modulos\Documentos\Fixtures\DocumentoDePrueba;

const PNG_1X1 = 'iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNkYPhfDwAChwGA60e6kgAAAABJRU5ErkJggg==';

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    Storage::fake('documentos');
    config(['documentos.disco' => 'documentos']);
    Queue::fake();
    Emisor::create(['razon_social' => 'Hefesto SpA', 'rut' => '76.111.111-6']);
    view()->addLocation(base_path('tests/Generador/Modulos/Documentos/fixtures/views'));
});

function documentoListo(): DocumentoDePrueba
{
    $d = DocumentoDePrueba::create(['estado' => 'borrador', 'fecha' => '2026-12-01']);
    $d->agregarLinea(['nombre' => 'Revisión', 'sku' => 'R1', 'unidad' => 'un', 'precio_unitario' => 25000, 'precio_incluye_iva' => false, 'afecto' => true], Cantidad::unidades(2));

    return $d;
}

it('el HTML lleva emisor, leyenda y QR accesible', function () {
    $html = app(Impresor::class)->html('documentos::documento', ['documento' => documentoListo()], 'https://ejemplo.test/v/1');
    expect($html)->toContain('Hefesto SpA')->toContain('76111111-6')->toContain('No constituye documento tributario')
        ->toContain('alt="Código QR de verificación"')->toContain('data:image/svg+xml;base64,')->not->toContain('BORRADOR');
});

it('el PDF es un PDF y su hash es el sha256 de los bytes', function () {
    $pdf = app(Impresor::class)->pdf('documentos::documento', ['documento' => documentoListo()]);
    expect(str_starts_with($pdf->bytes, '%PDF-'))->toBeTrue()->and($pdf->sha256)->toBe(hash('sha256', $pdf->bytes));
});

it('emitir guarda el PDF inmutable y verificable', function () {
    $d = documentoListo()->emitir();
    $archivo = ArchivoEmitido::query()->findOrFail($d->archivo_id);
    expect($archivo->ruta)->toBe("documentos/A/{$archivo->id}.pdf")
        ->and(hash('sha256', $archivo->leer()))->toBe($archivo->sha256);
    expect(fn () => $archivo->update(['ruta' => 'x']))->toThrow(LogicException::class);
});

it('detecta un archivo alterado en disco', function () {
    $d = documentoListo()->emitir();
    $archivo = ArchivoEmitido::query()->findOrFail($d->archivo_id);
    Storage::disk('documentos')->put($archivo->ruta, '%PDF-falso');
    $archivo->leer();
})->throws(ArchivoAlterado::class, 'El archivo fue alterado');

it('la vista previa marca BORRADOR, no numera ni guarda', function () {
    $d = documentoListo();
    $html = app(Impresor::class)->html('documentos::documento', ['documento' => $d], borrador: true);
    expect($html)->toContain('BORRADOR');
    $pdf = $d->vistaPrevia();
    expect(str_starts_with($pdf->bytes, '%PDF-'))->toBeTrue()
        ->and($d->fresh()->numero)->toBeNull()
        ->and(ArchivoEmitido::query()->count())->toBe(0)
        ->and(DB::table('com_outbox')->count())->toBe(0);
});

it('una vista de la app con el nombre del tipo reemplaza la del módulo', function () {
    $d = documentoListo()->emitir();
    $bytes = ArchivoEmitido::query()->findOrFail($d->archivo_id)->leer();
    expect(str_starts_with($bytes, '%PDF-'))->toBeTrue();
    expect(app(Impresor::class)->html('documentos.prueba', ['documento' => $d]))->toContain('VISTA-DE-LA-APP');
});

it('no hace peticiones remotas aunque la configuración de la app las permita', function () {
    config(['dompdf.options.enable_remote' => true, 'dompdf.options.enable_javascript' => true]); // una app permisiva
    $srv = stream_socket_server('tcp://127.0.0.1:0', $errno, $errstr);
    expect($srv)->not->toBeFalse();
    $puerto = (int) substr((string) strrchr((string) stream_socket_get_name($srv, false), ':'), 1);
    ini_set('default_socket_timeout', '1');
    $impresor = app(Impresor::class);
    try {
        $pdf = $impresor->pdf('documentos.remoto', ['url' => "http://127.0.0.1:{$puerto}/x.png"]);
        expect(str_starts_with($pdf->bytes, '%PDF-'))->toBeTrue()
            ->and(@stream_socket_accept($srv, 0))->toBeFalse(); // nadie se conectó
    } finally {
        fclose($srv);
    }
    $o = $impresor->motor('<p>x</p>')->getDomPDF()->getOptions();
    expect($o->getIsRemoteEnabled())->toBeFalse()
        ->and($o->getIsPhpEnabled())->toBeFalse()
        ->and($o->getIsJavascriptEnabled())->toBeFalse();
});

it('no incrusta archivos locales fuera del chroot', function () {
    config(['dompdf.options.chroot' => base_path()]); // una app permisiva: todo el proyecto
    $ruta = storage_path('framework/testing/fuera-del-chroot.png');
    @mkdir(dirname($ruta), 0775, true);
    file_put_contents($ruta, base64_decode(PNG_1X1));
    try {
        $pdf = app(Impresor::class)->pdf('documentos.local', ['rutas' => ['file:///etc/passwd', 'file://'.$ruta]]);
    } finally {
        @unlink($ruta);
    }
    expect(str_starts_with($pdf->bytes, '%PDF-'))->toBeTrue()
        ->and($pdf->bytes)->not->toContain('root:x:0:0')
        ->and($pdf->bytes)->not->toContain('/Subtype /Image');
});

it('el logo del emisor entra como data URI y nunca como ruta', function () {
    Storage::disk('documentos')->put('emisores/A/logo.png', base64_decode(PNG_1X1));
    Emisor::actual()->update(['logo_ruta' => 'emisores/A/logo.png']);
    $html = app(Impresor::class)->html('documentos::documento', ['documento' => documentoListo()]);
    expect($html)->toContain('data:image/png;base64,')->not->toContain('emisores/A/logo.png');
});

it('el QR usa un token aleatorio que no expone el documento ni se guarda en claro', function () {
    $d = documentoListo();
    $v = app(Verificaciones::class);
    $token = $v->emitir($d);
    expect($token)->toMatch('/\A[A-Za-z0-9_-]{43}\z/')->not->toContain($d->id);
    $fila = DB::table('doc_verificaciones')->sole();
    expect($fila->token_hash)->toBe(hash('sha256', $token))
        ->and(json_encode($fila, JSON_THROW_ON_ERROR))->not->toContain($token);
    expect($v->resolver($token)?->getKey())->toBe($d->id)
        ->and($v->resolver('token-que-no-existe'))->toBeNull();
    expect($v->revocar($d))->toBe(1)->and($v->resolver($token))->toBeNull();
});

it('emitir crea la verificación solo si hay URL de verificación configurada', function () {
    documentoListo()->emitir();
    expect(DB::table('doc_verificaciones')->count())->toBe(0);
    config(['documentos.url_verificacion' => 'https://verifica.test/v']);
    $d = documentoListo()->emitir();
    expect(DB::table('doc_verificaciones')->where('origen_id', $d->id)->count())->toBe(1);
});
```

Fixtures en `tests/Generador/Modulos/Documentos/fixtures/views/documentos/`:
- `prueba.blade.php`, con `@extends('documentos::base')` y una sección que imprime `VISTA-DE-LA-APP`;
- `remoto.blade.php`, un HTML suelto con `<img alt="remoto" src="{{ $url }}">`;
- `local.blade.php`, un HTML suelto con un `<img alt="local" src="{{ $r }}">` por cada `$r` de `$rutas`.

> El test de chroot es el que prueba el endurecimiento: con el `chroot` por omisión de laravel-dompdf (`base_path()`), el PNG dentro de `storage/` se incrustaría y aparecería `/Subtype /Image`. El de peticiones fuerza `enable_remote = true` en la config para simular una app permisiva: sin las opciones fijadas en `motor()`, dompdf se conectaría al socket.

### Pasos
Igual que en la Tarea 1, con `verificar.sh nucleo-articulos-documentos 6` sobre `ImpresionTest.php`. Commit: `feat(documentos): impresor PDF endurecido con QR de token aleatorio, archivo emitido inmutable y vista previa en borrador`.

## Tarea 7 — Anulación por documento o por transición

**Archivos:**
- `Documentos::anularConDocumento(Documento $original, string $tipoAnulacion, string $motivo, ?\Closure $alEmitir = null): Documento`. Valida, en este orden:
  1. el original está emitido; si no, `\DomainException` («Solo se anula un documento emitido»);
  2. `obtener($original->tipo)->anulacion === 'documento'`; si es `transicion`, `\LogicException` («Este tipo se anula con una transición»);
  3. `$motivo` no vacío; si no, `\InvalidArgumentException`;
  4. si ya existe un documento con `referencia_documento_id` = original y tipo `$tipoAnulacion`, `\DomainException` («El documento ya fue anulado»).

  Luego crea un documento de la clase registrada para `$tipoAnulacion`, copia las líneas (mismas instantáneas, cantidades y descuentos), fija `referencia_documento_id` y `motivo`, y lo emite con `$alEmitir`.

  El original **no se toca**; su cambio de estado lo hace la vertical, en `$alEmitir` o después.
- Fixture `AnulacionDePrueba` (`const TIPO = 'anulacion_prueba'`, sin máquina) registrado en `Arranque` con el prefijo `ANU-`. Además, en el test se registra un tipo `cotizacion_prueba` con `anulacion: 'transicion'`, con su clase fixture `CotizacionDePrueba` (`const TIPO = 'cotizacion_prueba'`).

### Test de aceptación — `tests/Generador/Modulos/Documentos/AnulacionTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Dinero\Cantidad;
use Hefesto\Modulos\Documentos\Documentos;
use Hefesto\Modulos\Documentos\Emisor;
use Hefesto\Modulos\Documentos\Tipos\TipoDeDocumento;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Facades\Storage;
use Tests\Generador\Modulos\Documentos\Arranque;
use Tests\Generador\Modulos\Documentos\Fixtures\CotizacionDePrueba;
use Tests\Generador\Modulos\Documentos\Fixtures\DocumentoDePrueba;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    Storage::fake('documentos');
    config(['documentos.disco' => 'documentos']);
    Queue::fake();
    Emisor::create(['razon_social' => 'Hefesto SpA', 'rut' => '76.111.111-6']);
});

function emitidoDePrueba(): DocumentoDePrueba
{
    $d = DocumentoDePrueba::create(['estado' => 'borrador', 'fecha' => '2026-12-01']);
    $d->agregarLinea(['nombre' => 'A', 'sku' => 'A', 'unidad' => 'un', 'precio_unitario' => 1000, 'precio_incluye_iva' => false, 'afecto' => true], Cantidad::unidades(3));

    return $d->emitir();
}

it('anula con un documento propio que referencia el original sin tocarlo', function () {
    $o = emitidoDePrueba();
    $a = app(Documentos::class)->anularConDocumento($o, 'anulacion_prueba', 'Error en el precio');
    expect($a->numero)->toBe('ANU-1')->and($a->referencia_documento_id)->toBe($o->id)->and($a->motivo)->toBe('Error en el precio')
        ->and($a->total->clp)->toBe($o->total->clp)->and($a->lineas()->count())->toBe(1)
        ->and($o->fresh()->estado)->toBe('borrador');
});

it('no anula dos veces, ni un borrador, ni sin motivo', function () {
    $s = app(Documentos::class);
    $o = emitidoDePrueba();
    $s->anularConDocumento($o, 'anulacion_prueba', 'x');
    expect(fn () => $s->anularConDocumento($o, 'anulacion_prueba', 'y'))->toThrow(DomainException::class, 'El documento ya fue anulado');
    $b = DocumentoDePrueba::create(['estado' => 'borrador', 'fecha' => '2026-12-01']);
    expect(fn () => $s->anularConDocumento($b, 'anulacion_prueba', 'x'))->toThrow(DomainException::class, 'Solo se anula un documento emitido');
    expect(fn () => $s->anularConDocumento(emitidoDePrueba(), 'anulacion_prueba', ''))->toThrow(InvalidArgumentException::class);
});

it('un tipo con anulación por transición no acepta contradocumento', function () {
    app(Documentos::class)->registrarTipo(new TipoDeDocumento('cotizacion_prueba', CotizacionDePrueba::class, 'CP-', anulacion: 'transicion'));
    $c = CotizacionDePrueba::create(['estado' => 'borrador', 'fecha' => '2026-12-01']);
    $c->agregarLinea(['nombre' => 'A', 'sku' => null, 'unidad' => 'un', 'precio_unitario' => 1, 'precio_incluye_iva' => false, 'afecto' => true], Cantidad::unidades(1));
    $c->emitir();
    app(Documentos::class)->anularConDocumento($c, 'anulacion_prueba', 'x');
})->throws(LogicException::class, 'Este tipo se anula con una transición');
```

### Pasos
Igual que en la Tarea 1, con `verificar.sh nucleo-articulos-documentos 7` sobre `AnulacionTest.php`. Commit: `feat(documentos): anulación con documento propio que referencia el original`.

## Tarea 8 — `Documento` como `Cobrable` (con caja instalada; falla cerrado sin ella)

Decisión 3 del arquitecto; cierra el hueco H1 de la respuesta a dev-6a. Se construye con `nucleo-caja` ya aprobado.

**Archivos:**
- `Tests\Generador\Modulos\Documentos\Arranque`:
  - `registrarAutoload()` llama además a `\Tests\Generador\Modulos\Caja\Arranque::registrarAutoload()`. Desde esta tarea `Documento` implementa una interfaz de caja, así que el autoload es obligatorio;
  - el `--path` de `migrate:fresh` suma `presets/modulos/caja/database/migrations`;
  - **no** registra `CajaServiceProvider`: «caja instalada» es justamente que ese provider esté registrado, y el test de falla cerrada lo necesita ausente.
- `src/CajaNoInstalada.php`: `\LogicException` («documentos necesita el módulo caja para cobrar»).
- `Documento implements \Hefesto\Modulos\Caja\Contratos\Cobrable`:
  - **«caja instalada»** = `app()->bound(\Hefesto\Modulos\Caja\Caja::class)`, que es true solo si `CajaServiceProvider` registró su singleton. El autowiring del contenedor no cuenta;
  - `saldoPendiente(Naturaleza $n): Dinero`:
    - sin caja instalada, `CajaNoInstalada`;
    - `Custodia` → `Dinero::clp(0)`. Un documento no recibe garantías; la vertical que las necesite sobrescribe;
    - `Ingreso` → `total − app(Caja::class)->pagadoNeto($this, Naturaleza::Ingreso)`;
  - `admiteCobro(TipoCobro $t, Naturaleza $n): bool`, que nunca lanza:
    - false sin caja instalada;
    - false si el `TipoDeDocumento` registrado de `$this->tipo` no es `cobrable` (o el tipo no está registrado). Así un `informe_visita` no recibe cobros (MAN P-4);
    - false si `$n` es `Custodia`;
    - `Abono` → `estaEmitido()`; `Reembolso` → true (caja valida que no supere lo pagado); cualquier otro tipo → false;
    - la subclase de la vertical puede sobrescribir `admiteCobro`, por ejemplo para rechazar abonos a un documento anulado por transición;
  - `mediosPermitidos(): array` = todos los casos de `Medio` menos `Desconocido`, sobrescribible por subclase. Como cada tipo es una subclase (STI), esto y `config('caja.efectivo_sin_sesion')` distinguen `pedido` de `cotizacion` (respuesta a dev-6a #15).
- Fixture `tests/Generador/Modulos/Documentos/Fixtures/PedidoDePrueba.php`: `extends Documento`, `const TIPO = 'pedido_prueba'`, sin máquina de estados.

### Test de aceptación — `tests/Generador/Modulos/Documentos/CobrableTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Caja\Caja;
use Hefesto\Modulos\Caja\CajaServiceProvider;
use Hefesto\Modulos\Caja\Contratos\Cobrable;
use Hefesto\Modulos\Caja\Enums\Medio;
use Hefesto\Modulos\Caja\Enums\Naturaleza;
use Hefesto\Modulos\Caja\Enums\TipoCobro;
use Hefesto\Modulos\Caja\Excepciones\CobroNoAdmitido;
use Hefesto\Modulos\Caja\Excepciones\PagoSuperaSaldo;
use Hefesto\Modulos\Caja\Solicitudes\PagoSolicitado;
use Hefesto\Modulos\Caja\Solicitudes\SolicitudDeCobro;
use Hefesto\Modulos\Comun\Dinero\Cantidad;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Hefesto\Modulos\Documentos\CajaNoInstalada;
use Hefesto\Modulos\Documentos\Documento;
use Hefesto\Modulos\Documentos\Documentos;
use Hefesto\Modulos\Documentos\Emisor;
use Hefesto\Modulos\Documentos\Tipos\TipoDeDocumento;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Facades\Storage;
use Tests\Generador\Modulos\Documentos\Arranque;
use Tests\Generador\Modulos\Documentos\Fixtures\DocumentoDePrueba;
use Tests\Generador\Modulos\Documentos\Fixtures\PedidoDePrueba;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    Storage::fake('documentos');
    config(['documentos.disco' => 'documentos']);
    Queue::fake();
    Emisor::create(['razon_social' => 'Hefesto SpA', 'rut' => '76.111.111-6']);
    app(Documentos::class)->registrarTipo(new TipoDeDocumento('pedido_prueba', PedidoDePrueba::class, 'PED-', cobrable: true));
});

function conLineaExenta(Documento $d, int $precio): Documento
{
    $d->agregarLinea(['nombre' => 'Pedido', 'sku' => null, 'unidad' => 'un', 'precio_unitario' => $precio, 'precio_incluye_iva' => false, 'afecto' => false], Cantidad::unidades(1));

    return $d;
}

function pedidoEmitido(int $precio = 10000): PedidoDePrueba
{
    /** @var PedidoDePrueba */
    return conLineaExenta(PedidoDePrueba::create(['estado' => 'borrador', 'fecha' => '2026-12-01']), $precio)->emitir();
}

function transferencia(Documento&Cobrable $d, int $monto, string $clave): SolicitudDeCobro
{
    return new SolicitudDeCobro(destino: $d, monto: Dinero::clp($monto),
        pagos: [new PagoSolicitado(Medio::Transferencia, Dinero::clp($monto), 'TRX-'.$clave)], claveIdempotencia: $clave);
}

it('sin caja instalada un documento no admite cobros y su saldo falla cerrado', function () {
    $d = pedidoEmitido();
    expect($d)->toBeInstanceOf(Cobrable::class)
        ->and($d->admiteCobro(TipoCobro::Abono, Naturaleza::Ingreso))->toBeFalse()
        ->and($d->admiteCobro(TipoCobro::Reembolso, Naturaleza::Ingreso))->toBeFalse();
    $d->saldoPendiente(Naturaleza::Ingreso);
})->throws(CajaNoInstalada::class);

it('con caja instalada el saldo es el total menos lo pagado neto y no se cobra de más', function () {
    app()->register(CajaServiceProvider::class);
    $d = pedidoEmitido(10000);
    expect($d->saldoPendiente(Naturaleza::Ingreso)->clp)->toBe(10000);
    app(Caja::class)->cobrar(transferencia($d, 4000, 'c1'));
    expect($d->fresh()->saldoPendiente(Naturaleza::Ingreso)->clp)->toBe(6000)
        ->and($d->saldoPendiente(Naturaleza::Custodia)->clp)->toBe(0);
    expect(fn () => app(Caja::class)->cobrar(transferencia($d->fresh(), 6001, 'c2')))->toThrow(PagoSuperaSaldo::class);
});

it('un borrador no admite abono y un tipo no cobrable nunca admite cobros', function () {
    app()->register(CajaServiceProvider::class);
    $borrador = conLineaExenta(PedidoDePrueba::create(['estado' => 'borrador', 'fecha' => '2026-12-01']), 1000);
    expect($borrador->admiteCobro(TipoCobro::Abono, Naturaleza::Ingreso))->toBeFalse()
        ->and($borrador->admiteCobro(TipoCobro::Reembolso, Naturaleza::Ingreso))->toBeTrue()
        ->and(pedidoEmitido()->admiteCobro(TipoCobro::Abono, Naturaleza::Custodia))->toBeFalse();
    $informe = conLineaExenta(DocumentoDePrueba::create(['estado' => 'borrador', 'fecha' => '2026-12-01']), 1000)->emitir();
    expect($informe->admiteCobro(TipoCobro::Abono, Naturaleza::Ingreso))->toBeFalse()
        ->and($informe->admiteCobro(TipoCobro::Reembolso, Naturaleza::Ingreso))->toBeFalse();
    app(Caja::class)->cobrar(transferencia($informe, 1000, 'c3'));
})->throws(CobroNoAdmitido::class);

it('los medios permitidos excluyen desconocido', function () {
    expect(pedidoEmitido()->mediosPermitidos())->toContain(Medio::Efectivo)->not->toContain(Medio::Desconocido);
});
```

### Pasos
1. Rojo: `bash $S/verificar.sh nucleo-articulos-documentos 8 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Documentos/CobrableTest.php'`
2. Implementar.
3. Verde: el mismo comando sin `--rojo`, y además toda la suite del módulo (el autoload nuevo no debe romper las tareas anteriores): `bash $S/verificar.sh nucleo-articulos-documentos 8 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Documentos'`
4. PHPStan completo y Pint como en la Tarea 1.
5. Commit: `feat(documentos): Documento como Cobrable con saldo por Caja::pagadoNeto y falla cerrada sin caja`.

## Tarea 9 — Seudonimización de la instantánea del cliente y de los PDF emitidos (`FuenteDocumentos`)

Decisión 3 del arquitecto; cierra el hueco H2 de la respuesta a dev-6a y el anexo E de la spec («PDF emitidos de una persona suprimida»). Se construye con `nucleo-clientes` ya aprobado.

**Archivos:**
- `Tests\Generador\Modulos\Documentos\Arranque`:
  - suma el autoload de `clientes` (`\Tests\Generador\Modulos\Clientes\Arranque::registrarAutoload()`) y registra `ClientesServiceProvider` **antes** de `DocumentosServiceProvider`;
  - el `--path` suma `presets/modulos/clientes/database/migrations`;
  - fija `comun.indice.actual = 1` y `comun.indice.claves = [1 => base64_encode(str_repeat('k', 32))]`.
- `Documento::asignarCliente(\Hefesto\Modulos\Clientes\Modelos\Cliente $c): void`: fija `cliente_id` y `instantanea_cliente = ['nombre', 'rut', 'correo', 'telefono', 'direccion']` tomados del cliente. Sobre un emitido lanza `DocumentoEmitidoInmutable` (la regla de la Tarea 5).
- `Documento::emitir()` pasa el titular a `ArchivoEmitido::guardar`: el `Cliente` de `cliente_id`, solo si `class_exists(Cliente::class)` y existe en el tenant. Si no, null.
- `src/Privacidad/SupresionEnCurso.php`: guardia de proceso, **no** un campo editable:
  - `static ejecutar(\Closure $op): mixed` activa una bandera estática privada, corre `$op` y la apaga en un `finally`;
  - `static activa(): bool`.
- Inmutabilidad (amplía la Tarea 5): mientras `SupresionEnCurso::activa()`, un `Documento` emitido acepta cambios **solo** en `instantanea_cliente` y `updated_at`. Fuera de esa operación, nada cambia respecto de la Tarea 5.
- `ArchivoEmitido::reemplazarPorSupresion(PdfGenerado $nuevo, string $fundamento): void`, la única salida a la inmutabilidad:
  - si `! SupresionEnCurso::activa()`, `\LogicException`;
  - primero `leer()` el actual: si fue alterado, `ArchivoAlterado` y no se toca nada (falla cerrado);
  - escribe el PDF nuevo en una **ruta nueva** (`documentos/{tenant}/{ulid nuevo}.pdf`) y actualiza `ruta` y `sha256` de la misma fila. El `updating` lo permite solo con la bandera activa;
  - registra `activity()->performedOn($this)->withProperties(['sha256_anterior' => …, 'sha256_nuevo' => …, 'fundamento' => $fundamento])->log('documentos.pdf_reemplazado_por_supresion')`, sin PII;
  - borra el archivo anterior con `DB::afterCommit`. Si la transacción de la supresión se revierte, la fila sigue apuntando al PDF anterior, que no se borró, y el nuevo queda huérfano pero seudonimizado.
- `src/Privacidad/Seudonimo.php`:
  - `rut(string $semilla): string`: HMAC-SHA256 de `'doc.seudonimo.rut:'.$semilla` con la clave vigente de `config('comun.indice.claves')[config('comun.indice.actual')]` (decodificada de base64; sin clave, `\LogicException`, falla cerrado; nunca `APP_KEY`). El cuerpo es `50_000_000 + (hexdec(substr($hmac, 0, 8)) % 40_000_000)` y el DV se calcula por módulo 11. Devuelve `Rut::parse(...)->canonical()`, así que el formato siempre es válido y el valor es determinista;
  - `instantanea(Cliente $c): array` = `['nombre' => 'Cliente anonimizado '.substr($c->id, -6), 'rut' => self::rut($c->id), 'correo' => null, 'telefono' => null, 'direccion' => null]`.
- `src/Integraciones/FuenteDocumentos.php`, `implements \Hefesto\Modulos\Clientes\Privacidad\FuenteDeDatosDelCliente`:
  - `clave()` = `'documentos'`;
  - `exportar(Cliente $c)`: lista de `['tipo', 'numero', 'fecha' (Y-m-d), 'total' (aArray)]` de los documentos del cliente en el tenant, ordenada por fecha y número. Sin instantáneas ni líneas;
  - `suprimir(Cliente $c)`, dentro de `SupresionEnCurso::ejecutar`, por cada documento con `cliente_id = $c->id`:
    - reemplaza `instantanea_cliente` por `Seudonimo::instantanea($c)`;
    - si está emitido y tiene `archivo_id`, regenera el PDF con el `Impresor`: misma vista resuelta, `['documento' => $doc, 'emisor' => $doc->instantanea_emisor]`. Si `url_verificacion` está configurada, el QR usa un token **nuevo** de `Verificaciones::emitir($doc)`; los tokens viejos siguen válidos para el papel ya impreso. Luego llama a `ArchivoEmitido::reemplazarPorSupresion($pdf, 'supresion_arcop')`;
    - cualquier excepción se propaga, y `Cliente::anonimizar()` revierte todo (regla de `nucleo-clientes`, Tarea 3);
  - `impideSupresion(Cliente $c)` = null. Documentos no veta: la conservación tributaria se cumple con el documento seudonimizado.
- `DocumentosServiceProvider::boot()`: si `interface_exists(FuenteDeDatosDelCliente::class)` y `app()->bound(FuentesDeClientes::class)`, `Clientes::registrarFuente(app(FuenteDocumentos::class))`. La clase `FuenteDocumentos` solo se carga en esa rama, así que un sistema sin `clientes` no la toca.

### Test de aceptación — `tests/Generador/Modulos/Documentos/SupresionTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Chile\Rut;
use Hefesto\Modulos\Clientes\Modelos\Cliente;
use Hefesto\Modulos\Comun\Dinero\Cantidad;
use Hefesto\Modulos\Documentos\ArchivoAlterado;
use Hefesto\Modulos\Documentos\ArchivoEmitido;
use Hefesto\Modulos\Documentos\DocumentoEmitidoInmutable;
use Hefesto\Modulos\Documentos\Emisor;
use Hefesto\Modulos\Documentos\Impresion\Impresor;
use Hefesto\Modulos\Documentos\Impresion\PdfGenerado;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Facades\Storage;
use Tests\Generador\Modulos\Documentos\Arranque;
use Tests\Generador\Modulos\Documentos\Fixtures\DocumentoDePrueba;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('A');
    Storage::fake('documentos');
    config(['documentos.disco' => 'documentos']);
    Queue::fake();
    Emisor::create(['razon_social' => 'Hefesto SpA', 'rut' => '76.111.111-6']);
    $this->cliente = Cliente::create(['tipo' => 'persona', 'nombre' => 'Ana Rojas', 'rut' => '11.111.111-1', 'correo' => 'ana@x.cl']);
});

function emitidoPara(Cliente $c): DocumentoDePrueba
{
    $d = DocumentoDePrueba::create(['estado' => 'borrador', 'fecha' => '2026-12-01']);
    $d->asignarCliente($c);
    $d->agregarLinea(['nombre' => 'Servicio', 'sku' => 'S1', 'unidad' => 'un', 'precio_unitario' => 10000, 'precio_incluye_iva' => false, 'afecto' => true], Cantidad::unidades(1));

    return $d->emitir();
}

it('al emitir, el PDF queda ligado al cliente como titular', function () {
    $d = emitidoPara($this->cliente);
    expect(ArchivoEmitido::delTitular($this->cliente)->pluck('id')->all())->toBe([$d->archivo_id]);
});

it('la exportación ARCOP del cliente trae sus documentos sin instantáneas', function () {
    emitidoPara($this->cliente);
    expect($this->cliente->exportarDatosPersonales()['fuentes']['documentos'])
        ->toBe([['tipo' => 'prueba', 'numero' => 'PRB-1', 'fecha' => '2026-12-01', 'total' => ['cantidad' => 11900, 'unidad' => 'clp']]]);
});

it('suprimir al cliente seudonimiza la instantánea y regenera el PDF', function () {
    $d = emitidoPara($this->cliente);
    $antes = ArchivoEmitido::query()->findOrFail($d->archivo_id);
    $shaAntes = $antes->sha256;

    $this->cliente->anonimizar();

    $f = $d->fresh();
    $inst = $f->instantanea_cliente;
    expect(json_encode($inst, JSON_THROW_ON_ERROR))->not->toContain('Ana')->not->toContain('11111111')->not->toContain('ana@x.cl')
        ->and(Rut::parse($inst['rut'])->canonical())->toBe($inst['rut'])
        ->and($f->numero)->toBe('PRB-1');
    $despues = ArchivoEmitido::query()->findOrFail($f->archivo_id);
    expect($despues->sha256)->not->toBe($shaAntes)
        ->and($despues->ruta)->not->toBe($antes->ruta)
        ->and(hash('sha256', $despues->leer()))->toBe($despues->sha256);
    $log = (string) DB::table('activity_log')->where('description', 'documentos.pdf_reemplazado_por_supresion')->value('properties');
    expect($log)->toContain($shaAntes)->not->toContain('Ana');
    expect(app(Impresor::class)->html('documentos::documento', ['documento' => $f, 'emisor' => $f->instantanea_emisor]))
        ->not->toContain('Ana Rojas')->not->toContain('11111111');
});

it('fuera de la supresión, la instantánea y el PDF emitidos siguen inmutables', function () {
    $d = emitidoPara($this->cliente);
    expect(fn () => $d->update(['instantanea_cliente' => ['nombre' => 'X']]))->toThrow(DocumentoEmitidoInmutable::class);
    $a = ArchivoEmitido::query()->findOrFail($d->archivo_id);
    expect(fn () => $a->reemplazarPorSupresion(new PdfGenerado('%PDF-x', hash('sha256', '%PDF-x')), 'x'))->toThrow(LogicException::class);
});

it('si regenerar falla, el cliente no se anonimiza', function () {
    $d = emitidoPara($this->cliente);
    Storage::disk('documentos')->put(ArchivoEmitido::query()->findOrFail($d->archivo_id)->ruta, '%PDF-alterado');
    expect(fn () => $this->cliente->anonimizar())->toThrow(ArchivoAlterado::class);
    expect($this->cliente->fresh()->anonimizado_en)->toBeNull()
        ->and($d->fresh()->instantanea_cliente['nombre'])->toBe('Ana Rojas');
});
```

> El borrado diferido del PDF anterior (`DB::afterCommit`) no se observa en SQLite, porque la transacción del `Arranque` nunca hace commit. El constructor lo anota en `reporte.md` como «cubierto por revisión, no por test».

### Pasos
1. Rojo: `bash $S/verificar.sh nucleo-articulos-documentos 9 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Documentos/SupresionTest.php'`
2. Implementar.
3. Verde: el mismo comando sin `--rojo`, la suite del módulo y la de clientes: `bash $S/verificar.sh nucleo-articulos-documentos 9 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Documentos tests/Generador/Modulos/Clientes'`
4. PHPStan completo y Pint como en la Tarea 1.
5. Commit: `feat(documentos): fuente ARCOP que seudonimiza la instantánea del cliente y regenera sus PDF emitidos`.

## Verificación final

- `bash $S/verificar.sh nucleo-articulos-documentos final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Documentos tests/Generador/Modulos/Comun tests/Generador/Modulos/Clientes tests/Generador/Modulos/Caja'`
- `bash $S/verificar.sh nucleo-articulos-documentos final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh nucleo-articulos-documentos final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-articulos-documentos final 'universal-pattern-detector --with-semgrep .'`

MariaDB y Postgres los corre el CI del PR. El test de bloqueo de la numeración vive ahora en `nucleo-comun-secuencias`.

## Fuera de alcance

- La caja en sí (`pagadoNeto`, cobros, sesiones): `nucleo-caja`. Aquí solo se implementa `Cobrable` sobre `Documento` (Tarea 8).
- Instantánea desde `Cliente` más allá de `asignarCliente`, y el recurso Filament: plan de UI de las piezas.
- Borrar en vez de regenerar los PDF de tipos sin conservación tributaria (anexo E): se agrega cuando una vertical lo pida; hoy siempre se regeneran seudonimizados.
- Ruta pública de verificación `/v/{token}` (la expone la vertical o el portal con `Verificaciones::resolver`), recursos Filament y `ExtensionesDeRecurso`: plan de UI de las piezas.
- Devoluciones parciales (POS), listas de precio y precio por cliente (distribuidora, pedido #9 de dev-6a): verticales. El costo de lo vendido no entra en `doc_lineas` (pedido #14): sale del movimiento `venta` de inventario.
- `Contacto` como titular: fuera de este plan (ver `nucleo-clientes`).
- Módulo `archivos` (adjuntos e imágenes, pedido #3 de dev-6a): plan aparte.
- DTE: R2 escucha `documento.emitido`.
- Docker, navegador, subir el cupo de carga-segura, `pkill -f`.

## Regla de evidencia (dev-8a, 2-dic)

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO
