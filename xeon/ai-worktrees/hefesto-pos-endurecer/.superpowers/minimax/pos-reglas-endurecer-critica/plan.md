## Datos de cliente: no

> Copia para la crítica post hoc con Gemini (3-dic). El plan sellado de `pos-reglas-endurecer` no se toca. Los datos son de prueba e inventados: el fixture usa «Cliente de demostración» y RUT 11.111.111-1.

# Plan: POS del núcleo, carril `pos-reglas-endurecer` (seis hallazgos MENOR de la confirmación Opus de `pos-reglas`)

Origen: la confirmación Opus del carril `pos-reglas` (PR #196) dejó seis hallazgos MENOR sobre código puro del módulo
POS; este carril los cierra, uno por tarea, cada uno con un test nuevo que hoy falla por su aserción.
Entidad Hefesto. Base `f3ceffb6` (punta de `feature/pos-reglas`). Rama `feature/pos-reglas-endurecer`, worktree
`~/ai-worktrees/hefesto-pos-endurecer`. Sin cambios de alcance funcional: nada de tablas, operaciones ni pantallas.

## Diagnóstico

Todo leído en `f3ceffb6`. Las líneas son las de ese commit.

1. **`esHash` acepta un salto de línea final.** `presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php:82` usa
   `preg_match('/^[0-9a-f]{64}$/', $valor)`; en PCRE `$` también calza antes de un `\n` final, así que
   `hash(GENESIS."\n", $fila)` (`:24-40`) pasa la guarda de `:26` y devuelve un hash de `"GENESIS\n\n{json}"` en vez de
   lanzar `InvalidArgumentException('El hash anterior debe ser sha256 hexadecimal')`. `primeraRota` no se ve afectada
   en la práctica (un `\n` de más nunca cuadra con `$esperadoAnterior` de `:59` ni con `hash_equals` de `:69`), pero
   `hash()` es la API que usará POS-1 para escribir filas. Es el mismo defecto que ya se corrigió en `Pagos`
   (`aa739224`, `\z`).
2. **`primeraRota` puede lanzar.** `CadenaDeBitacora.php:63-67` solo atrapa `InvalidArgumentException`. Un campo
   escalar con UTF-8 inválido pasa `normalizar` (`:99-103`) y `json_encode(..., JSON_THROW_ON_ERROR)` de `:38` lanza
   `\JsonException` («Malformed UTF-8»), que escapa. Una fila `stdClass` (p. ej. una fila de `DB::table()->get()`)
   revienta en `:53` con `Error: Cannot use object of type stdClass as array`. Un verificador de integridad debe
   devolver el índice de la primera fila que no puede verificar, nunca lanzar.
   **Decisión:** no se convierte `stdClass` a arreglo (cerrado ante la duda): el contrato es «filas como arreglo»; una
   fila de otro tipo cuenta como rota y se devuelve su índice. Convertir con `(array)` aceptaría en silencio cualquier
   objeto (un modelo Eloquent convertido así trae propiedades protegidas con claves `\0*\0…`), y la verificación
   daría falsos «íntegro/roto» sin explicación. POS-1 pasa arreglos (`(array) $fila` o `->toArray()`) de forma
   explícita. El PHPDoc lo dice.
3. **Suma de importes sin control de desborde.** `presets/modulos/pos/src/Reglas/TotalesDeVenta.php:62`
   (`$subtotal += $total;`) y `presets/modulos/pos/src/Reglas/ProrrateoDeDevolucion.php:32` (`$subtotal += $linea;`)
   suman enteros sin tope: al pasar `PHP_INT_MAX` PHP convierte a `float`. En `TotalesDeVenta` el `float` llega a
   `new ResumenDeVenta(...)` (`:79`, propiedades `int`, archivo con `strict_types`) → `TypeError`. En
   `ProrrateoDeDevolucion::presupuestos` el `float` llega a `Checkout::portion($total, $acumulado, $subtotal)` (`:44`)
   → `TypeError`. Cada `lineTotal` individual sí está protegido (`packages/hefesto-php/src/Chile/Checkout.php:14-44`),
   la suma no. El error debe ser `ReglaDePosIncumplida('Importe inválido')`, como el resto de importes del módulo.
   Se usa una comparación explícita `$x > PHP_INT_MAX - $subtotal` (la misma que `Checkout::saleTotals`, `:69`) en vez
   de llamar a `saleTotals`, para no cambiar el orden de comprobaciones ni los mensajes de descuento ya probados.
4. **`ProrrateoDeDevolucion::reembolso` no valida sus entradas.** `ProrrateoDeDevolucion.php:55-66` solo comprueba
   `$aDevolver <= 0` y el pendiente. Con `$yaDevuelto < 0` o `$presupuesto < 0` la llamada a `Checkout::portion`
   (`:65-66`; `Checkout.php:133-135`) lanza `Hefesto\Core\NucleoException('negative_amount')` sin traducir. Con
   `$cantidadLinea <= 0` la respuesta es `Cantidad mayor que la pendiente`, que describe mal el problema.
   **Decisión de mensajes:** cantidades (`cantidadLinea <= 0`, `yaDevuelto < 0`) → `Cantidad inválida`; dinero
   (`presupuesto < 0`) → `Importe inválido`, igual que `presupuestos()` (`:30`, `:36`) y `TotalesDeVenta` (`:52`).
5. **`Pagos::validar` acepta totales cero o negativos.** `presets/modulos/pos/src/Reglas/Pagos.php:45-53`:
   `credito_cliente` devuelve un `ResumenDePago` con `monto` = total sea cual sea; `tarjeta_externa`/`transferencia`
   (`:79-94`) aceptan un pago con `monto === $total` aunque sea `0` o negativo; `efectivo` con total 0 y recibido 0
   pasa (`Checkout::changeDue(0, 0)` = 0). Ningún test existente usa un total ≤ 0 (leídos `TotalesYPagosTest.php` y
   `ReferenciaDePagoTest.php`), y `Pagos::validar` no tiene otros llamadores en `presets/` ni `app/`. La guarda va
   **después** de la de medio desconocido (`:37-39`), para que `validar('cheque', 4000, 4000)` siga diciendo
   `Medio de pago inválido`.
6. **Formas inválidas del origen dan warning en vez de `OrigenInvalido`.**
   - `presets/modulos/pos/src/Importacion/Origen/LectorPosStores.php:44-46`: `$estado[$coleccion] ??= []` solo cubre
     ausencia o `null`; una colección opcional que es texto, número u objeto JSON pasa el lector.
   - `presets/modulos/pos/src/Importacion/Origen/CuadraturaDeOrigen.php`: `foreach` sobre `$venta['lines'] ?? []`
     (`:44`), `$venta['tenders'] ?? [...]` (`:62-63`) y `$sesion['adjustments'] ?? []` (`:116`) sin comprobar que sean
     listas → «foreach() argument must be of type array|object» (warning, `ErrorException` bajo Laravel) o iteración
     de un objeto como si fuera lista. Los 13 `(string) ($x['…'] ?? '')` de `:36, :60, :71, :79, :81, :89, :106,
     :114, :135, :139, :144, :152, :161` convierten un identificador arreglo con «Array to string conversion».
   - Desborde: `CuadraturaDeOrigen.php:59` (`$totalVentas += $total`), `:120-124` (`$recalculado`) y `milesimas()`
     `:210` (`(int) round($valor * 1000)` con un `float` fuera de rango) no controlan el rango del entero (objeción 4
     de la crítica Opus; detalle en la Tarea 6).
   - El MVP (`hefesto-pos/lib/pos.ts:170`, tipo `State`) declara todas esas colecciones y `lines`/`tenders`/
     `adjustments` como arreglos, y los identificadores como `string`; el fixture
     `tests/Generador/Modulos/Pos/fixtures/pos-stores-payload.json` los trae todos como listas y cadenas, así que exigir
     lista no rompe un origen real.

Ninguno de los seis cambia un resultado correcto de hoy: solo convierten una excepción técnica, un warning o una
aceptación indebida en el error de dominio que corresponde.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son seis guardas de validación de entrada sobre funciones puras
  ya existentes (enteros, cadenas y un JSON decodificado), más dos ayudantes privados de una línea en
  `CuadraturaDeOrigen`. No hay variación de comportamiento ni acoplamiento que una jerarquía resuelva.

## Global

- Namespace `Hefesto\Modulos\Pos\`, carpeta `presets/modulos/pos/`. Tests en `tests/Generador/Modulos/Pos/`, cada uno
  con `require_once __DIR__.'/Arranque.php';` y `beforeEach(fn () => Arranque::preparar());`.
- **Un archivo de test nuevo por tarea, copia literal de este plan.** No se tocan los tests existentes
  (`MaquinasPosTest`, `TotalesYPagosTest`, `ReferenciaDePagoTest`, `DevolucionReglasTest`, `CajaFiadoDiaCsvTest`,
  `CadenaDeBitacoraTest`, `OrigenDelMvpTest`) ni el fixture. Los tests nuevos **no declaran funciones globales**
  (las de los tests existentes, `lineaPos`, `filaDeBitacora`, `payloadDelMvp`, etc., chocarían al correr la carpeta).
- Todo `final`, `declare(strict_types=1)`, PHP ^8.4. Dinero en `int` CLP y cantidades en `int` milésimas.
- Mensajes de error en español, exactos como en este plan (los tests comparan el texto).
- Prohibido: tablas, migraciones, modelos, rutas, controladores, pantallas; `float` en cálculo de dinero;
  tocar `packages/`, `core-rs/`, otros módulos o el repo `hefesto-pos`; cambiar firmas públicas salvo el PHPDoc de
  `primeraRota` que indica la Tarea 2.
- PHPStan nivel 8 sin baseline nuevo ni `@phpstan-ignore` (prohibido siempre). Pint en verde. **PHPStan solo lo
  valida el CI del PR; correrlo en local está prohibido.** Si el CI lo da en rojo, el arquitecto devuelve la ronda al
  constructor. El único `/** @var … */` en línea autorizado de antemano es el de la Tarea 2.
- Commits en español, uno por tarea, `git commit --only -- <rutas>`, **sin atribución a IA** (ni `Co-Authored-By`).
- Carga: todo lo pesado va por `~/bin/carga-segura` (ya está en los comandos). **No definir ni subir
  `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` ni ninguna variable `CARGA_*`.** Nada de docker. Nunca `pkill -f`.
- Si falta `vendor/`: `~/bin/carga-segura pos-reglas-endurecer -- composer install --no-interaction --no-progress` antes de la
  Tarea 1 (no cuenta como tarea). No copiar `vendor/` de otro worktree.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Los tests de cada tarea son **copia literal** de este
  plan; no se renombran ni se cambian valores.
- No editar nada bajo `~/.claude`, `~/.config-claude` ni el estado del arquitecto.
- **Enmienda de seguridad del entorno (regla del coordinador para todo plan sellado, 1-dic, tras un incidente):**
  - prohibido usar `docker`, `podman`, `docker inspect`, `docker exec` o cualquier inspección de contenedores, y
    prohibido inspeccionar procesos ajenos (`ps e`, `/proc/<pid>/environ`, `/proc/<pid>/cmdline` de otros procesos);
  - prohibido leer el entorno o las credenciales de otros: `.env` de cualquier repo, `~/.config/*` con claves,
    `auth.json`, `*.key`, `env`/`printenv` volcados a archivos o logs;
  - prohibido editar `verificacion.txt` a mano: solo lo escribe `bash $S/verificar.sh`;
  - **motor de pruebas fijo:** SQLite en memoria (`DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`), exactamente como
    en los comandos de este plan. Ninguna tarea necesita MariaDB, Postgres, Redis ni otro servicio. Si algo parece
    exigirlos, se detiene y se escribe `.superpowers/minimax/pos-reglas-endurecer/bloqueo.md` con el error literal; no
    se busca una base, un contenedor ni una credencial alternativa.
- Toda propiedad, parámetro o retorno `array` lleva su forma en PHPDoc (`@var list<int>`, `@param list<array{…}>`,
  `@return list<mixed>`…), con las formas que este plan da: PHPStan nivel 8 lo exige.
- Si una verificación se corta, se repite y se deja la interrupción como está. Prohibido anteponer a una marca
  cualquier texto («RETIRADO» u otro).
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Tarea 1 — `esHash` ancla con `\z`

**Archivo:** `presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php`, línea 82: cambiar el patrón a
`'/^[0-9a-f]{64}\z/'`. Nada más.

**Por qué el rojo falla hoy:** con `$`, `GENESIS."\n"` pasa `esHash`, `hash()` devuelve un sha256 y no lanza; Pest
informa «Exception "InvalidArgumentException" not thrown» (aserción). La primera aserción del test (el hash sin salto)
pasa hoy y después.

### Test de aceptación — `tests/Generador/Modulos/Pos/HashAnteriorConSaltoDeLineaTest.php`

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Seguridad\CadenaDeBitacora;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

it('un hash anterior con salto de línea final se rechaza', function () {
    $fila = [
        'tenant_id' => 'T1',
        'caja_id' => 'CAJA-A',
        'sesion_caja_id' => null,
        'operacion' => 'abrir_sesion',
        'actor_id' => 7,
        'autorizador_id' => null,
        'clave_idempotencia' => '01JABCDEFGHJKMNPQRSTVWXYZ0',
        'objeto_tipo' => null,
        'objeto_id' => null,
        'monto' => 20000,
        'resultado' => 'ok',
        'codigo_error' => null,
        'ip_hash' => str_repeat('a', 64),
        'ocurrio_en' => '2026-12-01T15:00:00Z',
    ];
    $cadena = new CadenaDeBitacora;

    expect($cadena->hash(CadenaDeBitacora::GENESIS, $fila))->toMatch('/^[0-9a-f]{64}\z/');
    expect(fn () => $cadena->hash(CadenaDeBitacora::GENESIS."\n", $fila))
        ->toThrow(InvalidArgumentException::class, 'El hash anterior debe ser sha256 hexadecimal');
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-reglas-endurecer 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/HashAnteriorConSaltoDeLineaTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-reglas-endurecer 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/HashAnteriorConSaltoDeLineaTest.php'`
4. Verde de lo existente: `bash $S/verificar.sh pos-reglas-endurecer 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/CadenaDeBitacoraTest.php'`
5. Commit: `fix(pos): el hash anterior de la bitácora ya no acepta un salto de línea final`.

**Criterios:** los dos comandos verdes; `grep -n "{64}\$/" presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php` no
devuelve nada.

## Tarea 2 — `primeraRota` nunca lanza

**Archivo:** `presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php`.

- PHPDoc de `primeraRota` (`:43-47`): `@param  iterable<mixed>  $filas` y una línea que diga: «Cada fila debe ser un
  arreglo; una fila de otro tipo (incluido `stdClass`) o que no se puede serializar cuenta como rota.»
- Primera instrucción del `foreach` (antes de `:53`):
  `if (! is_array($fila)) { return $indice; }`
- `:65`: `} catch (InvalidArgumentException|\JsonException) {` (o `JsonException` con su `use`).
- PHPDoc de `hash()` (`:19-23`): añadir `@throws \JsonException` (sin cambiar el código de `hash()`).
- No se convierte `stdClass` (ver Diagnóstico 2). **Autorizado de antemano:** un `/** @var array<string, mixed> $fila */`
  en línea justo después del `is_array`, por si el PHPStan del CI rechaza pasar el `array` estrechado a
  `hash(array<string, mixed>)`; **nunca** `@phpstan-ignore`.
- La línea `json_encode(..., JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR)` de `hash()` (`:38`)
  no se toca: nada de `JSON_INVALID_UTF8_SUBSTITUTE` ni `JSON_INVALID_UTF8_IGNORE` (cambiarían el hash en silencio). El
  test lo vigila: `hash()` con UTF-8 inválido debe seguir lanzando `JsonException`.

**Por qué el rojo falla hoy:** el test atrapa cualquier `Throwable` y lo convierte en el texto `lanzó <clase>`; hoy la
primera prueba obtiene `lanzó JsonException` y la segunda `lanzó Error`, y `toBe(1)` falla (aserción, no error de
carga). Las aserciones con `'texto'` y `42`, y la de `hash()` lanzando `JsonException`, pasan hoy y después (guardas).

### Test de aceptación — `tests/Generador/Modulos/Pos/CadenaDeBitacoraFilasIlegiblesTest.php`

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Seguridad\CadenaDeBitacora;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

it('una fila con texto que no es UTF-8 válido da su índice y no lanza', function () {
    $cadena = new CadenaDeBitacora;
    $fila = [
        'tenant_id' => 'T1',
        'caja_id' => 'CAJA-A',
        'sesion_caja_id' => null,
        'operacion' => 'abrir_sesion',
        'actor_id' => 7,
        'autorizador_id' => null,
        'clave_idempotencia' => '01JABCDEFGHJKMNPQRSTVWXYZ0',
        'objeto_tipo' => null,
        'objeto_id' => null,
        'monto' => 20000,
        'resultado' => 'ok',
        'codigo_error' => null,
        'ip_hash' => str_repeat('a', 64),
        'ocurrio_en' => '2026-12-01T15:00:00Z',
    ];
    $primera = $fila + ['hash_anterior' => CadenaDeBitacora::GENESIS, 'hash' => $cadena->hash(CadenaDeBitacora::GENESIS, $fila)];
    $segunda = ['operacion' => "registrar_venta\xB1"] + $fila + ['hash_anterior' => $primera['hash'], 'hash' => str_repeat('b', 64)];

    $resultado = 'sin evaluar';
    try {
        $resultado = $cadena->primeraRota([$primera, $segunda]);
    } catch (Throwable $e) {
        $resultado = 'lanzó '.$e::class;
    }

    expect($resultado)->toBe(1);
    expect(fn () => $cadena->hash(CadenaDeBitacora::GENESIS, ['operacion' => "registrar_venta\xB1"] + $fila))
        ->toThrow(JsonException::class);
});

it('una fila que no es arreglo da su índice y no lanza', function () {
    $cadena = new CadenaDeBitacora;
    $fila = [
        'tenant_id' => 'T1',
        'caja_id' => 'CAJA-A',
        'sesion_caja_id' => null,
        'operacion' => 'abrir_sesion',
        'actor_id' => 7,
        'autorizador_id' => null,
        'clave_idempotencia' => '01JABCDEFGHJKMNPQRSTVWXYZ0',
        'objeto_tipo' => null,
        'objeto_id' => null,
        'monto' => 20000,
        'resultado' => 'ok',
        'codigo_error' => null,
        'ip_hash' => str_repeat('a', 64),
        'ocurrio_en' => '2026-12-01T15:00:00Z',
    ];
    $primera = $fila + ['hash_anterior' => CadenaDeBitacora::GENESIS, 'hash' => $cadena->hash(CadenaDeBitacora::GENESIS, $fila)];
    $datos = ['operacion' => 'registrar_venta', 'monto' => 5500] + $fila;
    $segunda = $datos + ['hash_anterior' => $primera['hash'], 'hash' => $cadena->hash($primera['hash'], $datos)];

    expect($cadena->primeraRota([$primera, $segunda]))->toBeNull();

    foreach ([(object) $segunda, 'texto', 42] as $noArreglo) {
        $resultado = 'sin evaluar';
        try {
            $resultado = $cadena->primeraRota([$primera, $noArreglo]);
        } catch (Throwable $e) {
            $resultado = 'lanzó '.$e::class;
        }

        expect($resultado)->toBe(1);
    }
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-reglas-endurecer 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/CadenaDeBitacoraFilasIlegiblesTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-reglas-endurecer 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/CadenaDeBitacoraFilasIlegiblesTest.php'`
4. Verde de lo existente: `bash $S/verificar.sh pos-reglas-endurecer 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/CadenaDeBitacoraTest.php'`
5. Commit: `fix(pos): la verificación de la bitácora devuelve el índice de una fila ilegible en vez de lanzar`.

**Criterios:** verdes; `primeraRota` no contiene `(array)` ni `get_object_vars`; la línea `json_encode` de `hash()` no
cambia (`git diff f3ceffb6 -- presets/modulos/pos/src/Seguridad/CadenaDeBitacora.php` no la toca).

## Tarea 3 — Desborde en la suma de importes

**Archivos (`presets/modulos/pos/src/Reglas/`):**
- `TotalesDeVenta.php`, en el bucle de `:48-63`, justo antes de `$subtotal += $total;` (`:62`):
  `if ($total > PHP_INT_MAX - $subtotal) { throw new ReglaDePosIncumplida('Importe inválido'); }`
- `ProrrateoDeDevolucion.php`, en `presupuestos()`, después de la guarda de línea negativa (`:29-31`) y antes de
  `$subtotal += $linea;` (`:32`): `if ($linea > PHP_INT_MAX - $subtotal) { throw new ReglaDePosIncumplida('Importe inválido'); }`
- No se cambia el orden del resto de comprobaciones ni ningún otro mensaje. No se usa `float` ni `round`.

**Por qué el rojo falla hoy:** `5·10¹⁸ + 5·10¹⁸` excede `PHP_INT_MAX` (≈ 9,22·10¹⁸) y la suma pasa a `float`; en
`calcular` el `float` llega a `ResumenDeVenta` (propiedades `int`) y en `presupuestos` a `Checkout::portion(int …)`:
ambos lanzan `TypeError`. Pest atrapa el `TypeError` en `toThrow` y falla la aserción de mensaje/clase
(«Failed asserting that '…' contains "Importe inválido"»). El tercer test (subtotal exactamente `PHP_INT_MAX`) pasa
hoy y debe seguir pasando: protege contra una guarda con `>=` o con un tope menor.

### Test de aceptación — `tests/Generador/Modulos/Pos/DesbordeDeImportesTest.php`

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida;
use Hefesto\Modulos\Pos\Reglas\ProrrateoDeDevolucion;
use Hefesto\Modulos\Pos\Reglas\TotalesDeVenta;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

it('un carrito cuyo subtotal desborda el entero se rechaza como importe inválido', function () {
    $lineas = [
        ['articulo' => 'a', 'precio' => 5_000_000_000_000_000_000, 'cantidad_milesimas' => 1000],
        ['articulo' => 'b', 'precio' => 5_000_000_000_000_000_000, 'cantidad_milesimas' => 1000],
    ];

    expect(fn () => TotalesDeVenta::calcular($lineas, 0))
        ->toThrow(ReglaDePosIncumplida::class, 'Importe inválido');
});

it('unos presupuestos cuyo subtotal desborda el entero se rechazan como importe inválido', function () {
    expect(fn () => ProrrateoDeDevolucion::presupuestos([5_000_000_000_000_000_000, 5_000_000_000_000_000_000], 100))
        ->toThrow(ReglaDePosIncumplida::class, 'Importe inválido');
});

it('un subtotal que llega justo al máximo entero sigue siendo válido', function () {
    $resumen = TotalesDeVenta::calcular([
        ['articulo' => 'a', 'precio' => 4_611_686_018_427_387_903, 'cantidad_milesimas' => 1000],
        ['articulo' => 'b', 'precio' => 4_611_686_018_427_387_904, 'cantidad_milesimas' => 1000],
    ], 0);

    expect($resumen->subtotal)->toBe(PHP_INT_MAX)
        ->and($resumen->total)->toBe(PHP_INT_MAX);
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-reglas-endurecer 3 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/DesbordeDeImportesTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-reglas-endurecer 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/DesbordeDeImportesTest.php'`
4. Verde de lo existente:
   - `bash $S/verificar.sh pos-reglas-endurecer 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/TotalesYPagosTest.php'`
   - `bash $S/verificar.sh pos-reglas-endurecer 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/DevolucionReglasTest.php'`
5. Commit: `fix(pos): la suma de importes de venta y de presupuestos rechaza el desborde del entero`.

**Criterios:** verdes; `grep -rnE 'round\(|floor\(|ceil\(|\(float\)|floatval' presets/modulos/pos/src/Reglas` no
devuelve nada.

## Tarea 4 — `reembolso` valida cantidades e importe antes de calcular

**Archivo:** `presets/modulos/pos/src/Reglas/ProrrateoDeDevolucion.php`, método `reembolso` (`:55-67`). Orden final
de comprobaciones:
1. `$aDevolver <= 0` → `Cantidad inválida` (ya existe, `:57-59`);
2. **nuevo:** `$cantidadLinea <= 0 || $yaDevuelto < 0` → `ReglaDePosIncumplida('Cantidad inválida')`;
3. **nuevo:** `$presupuesto < 0` → `ReglaDePosIncumplida('Importe inválido')`;
4. **cambia la condición de `:61`:** `$aDevolver > $cantidadLinea - $yaDevuelto` → `Cantidad mayor que la pendiente`
   (mismo mensaje, `:61-63`). Hoy `:61` suma `$yaDevuelto + $aDevolver`, que cerca de `PHP_INT_MAX` desborda a
   `float` (`PHP_INT_MAX + 90 > PHP_INT_MAX` da `false` al compararse como `float`) y termina en `TypeError` dentro de
   `Checkout::portion`. Tras las guardas 2 y 3 (`cantidadLinea > 0`, `yaDevuelto >= 0`) la resta no desborda. Los casos
   existentes `(4357, 3000, 3000, 1000)` y `(4357, 3000, 2500, 501)` siguen dando `Cantidad mayor que la pendiente`;
5. el cálculo con `Checkout::portion` sin cambios (`:65-66`): con el paso 4, `$yaDevuelto + $aDevolver ≤ $cantidadLinea`
   y ya no desborda.

Firma real (`:55`): `reembolso(int $presupuesto, int $cantidadLinea, int $yaDevuelto, int $aDevolver): int`.
`presupuesto = 0` sigue siendo válido (una línea de total 0 reembolsa 0).

**Por qué el rojo falla hoy:** `yaDevuelto = -500` llega a `Checkout::portion(1000, -500, 1000)` → `NucleoException`
con mensaje `negative_amount`; `cantidadLinea` 0 o −1000 responde `Cantidad mayor que la pendiente`; `presupuesto = -1`
→ `NucleoException('negative_amount')`; `reembolso(1000, PHP_INT_MAX, PHP_INT_MAX - 10, 100)` pasa la comparación de
`:61` como `float` y lanza `TypeError` en `Checkout::portion`. En todos los casos `toThrow` falla por mensaje o clase
(aserción).

### Test de aceptación — `tests/Generador/Modulos/Pos/ReembolsoConDatosInvalidosTest.php`

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida;
use Hefesto\Modulos\Pos\Reglas\ProrrateoDeDevolucion;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

it('una devolución con cantidades imposibles se rechaza como cantidad inválida', function (int $presupuesto, int $cantidadLinea, int $yaDevuelto, int $aDevolver) {
    expect(fn () => ProrrateoDeDevolucion::reembolso($presupuesto, $cantidadLinea, $yaDevuelto, $aDevolver))
        ->toThrow(ReglaDePosIncumplida::class, 'Cantidad inválida');
})->with([
    'ya devuelto negativo' => [1000, 1000, -500, 500],
    'cantidad de la línea cero' => [1000, 0, 0, 500],
    'cantidad de la línea negativa' => [1000, -1000, 0, 500],
]);

it('un presupuesto negativo se rechaza como importe inválido', function () {
    expect(fn () => ProrrateoDeDevolucion::reembolso(-1, 1000, 0, 500))
        ->toThrow(ReglaDePosIncumplida::class, 'Importe inválido');
});

it('un presupuesto cero sigue reembolsando cero', function () {
    expect(ProrrateoDeDevolucion::reembolso(0, 1000, 0, 500))->toBe(0);
});

it('una devolución que desbordaría el entero se rechaza como cantidad mayor que la pendiente', function () {
    expect(fn () => ProrrateoDeDevolucion::reembolso(1000, PHP_INT_MAX, PHP_INT_MAX - 10, 100))
        ->toThrow(ReglaDePosIncumplida::class, 'Cantidad mayor que la pendiente');
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-reglas-endurecer 4 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/ReembolsoConDatosInvalidosTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-reglas-endurecer 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/ReembolsoConDatosInvalidosTest.php'`
4. Verde de lo existente: `bash $S/verificar.sh pos-reglas-endurecer 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/DevolucionReglasTest.php'`
5. Commit: `fix(pos): el reembolso parcial rechaza cantidades e importes negativos con el error de la regla`.

**Criterios:** verdes; `reembolso` no atrapa `NucleoException` (las guardas van antes del cálculo); `reembolso` no
suma `$yaDevuelto + $aDevolver` antes de comparar (la comparación de pendiente es `$aDevolver > $cantidadLinea - $yaDevuelto`).

## Tarea 5 — `Pagos::validar` rechaza un total cero o negativo

**Archivo:** `presets/modulos/pos/src/Reglas/Pagos.php`, método `validar` (`:35-54`). Inmediatamente después de la
guarda de medio desconocido (`:37-39`) y antes del `if ($metodo === 'efectivo')` (`:41`):
`if ($total <= 0) { throw new ReglaDePosIncumplida('Importe inválido'); }`. Nada más.

**Por qué el rojo falla hoy:** los cinco casos devuelven un `ResumenDePago` sin lanzar (fiado con monto 0 o negativo;
tarjeta/transferencia con `monto === total`; efectivo 0 con recibido 0 y vuelto 0): Pest informa «Exception
"…ReglaDePosIncumplida" not thrown» (aserción). El segundo test (medio desconocido primero y efectivo de 1 peso) pasa
hoy y fija el orden de las guardas.

### Test de aceptación — `tests/Generador/Modulos/Pos/PagoDeTotalNoPositivoTest.php`

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida;
use Hefesto\Modulos\Pos\Reglas\Pagos;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

it('un total cero o negativo se rechaza en cualquier medio', function (string $metodo, int $total, ?int $recibido, array $pagos) {
    expect(fn () => Pagos::validar($metodo, $total, $recibido, $pagos))
        ->toThrow(ReglaDePosIncumplida::class, 'Importe inválido');
})->with([
    'fiado en cero' => ['credito_cliente', 0, null, []],
    'fiado negativo' => ['credito_cliente', -4000, null, []],
    'tarjeta en cero' => ['tarjeta_externa', 0, null, [['medio' => 'tarjeta_externa', 'monto' => 0, 'referencia' => 'AUT123']]],
    'transferencia negativa' => ['transferencia', -1590, null, [['medio' => 'transferencia', 'monto' => -1590, 'referencia' => 'TRX0001']]],
    'efectivo en cero' => ['efectivo', 0, 0, []],
]);

it('el medio desconocido se informa antes que el importe y un peso sigue siendo cobrable', function () {
    expect(fn () => Pagos::validar('cheque', 0, null))
        ->toThrow(ReglaDePosIncumplida::class, 'Medio de pago inválido');

    $resumen = Pagos::validar('efectivo', 1, 1);

    expect($resumen->vuelto)->toBe(0)
        ->and($resumen->recibido)->toBe(1);
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-reglas-endurecer 5 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/PagoDeTotalNoPositivoTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-reglas-endurecer 5 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/PagoDeTotalNoPositivoTest.php'`
4. Verde de lo existente:
   - `bash $S/verificar.sh pos-reglas-endurecer 5 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/TotalesYPagosTest.php'`
   - `bash $S/verificar.sh pos-reglas-endurecer 5 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/ReferenciaDePagoTest.php'`
5. Commit: `fix(pos): el pago de un total cero o negativo se rechaza en todos los medios`.

**Criterios:** verdes; la guarda aparece una sola vez, en `validar`, después de la de medio desconocido.

## Tarea 6 — El origen con formas inválidas da `OrigenInvalido`

**Archivos (`presets/modulos/pos/src/Importacion/Origen/`):**

- `LectorPosStores.php`, bucle de `:44-46`. Queda:
  ```php
  foreach (self::OPCIONALES as $coleccion) {
      $estado[$coleccion] ??= [];
      if (! is_array($estado[$coleccion]) || ! array_is_list($estado[$coleccion])) {
          throw new OrigenInvalido("La colección {$coleccion} no es una lista");
      }
  }
  ```
  (`null` o ausente sigue contando como `[]`; `{}` decodificado es `[]` y pasa.)
- `CuadraturaDeOrigen.php`, dos ayudantes privados nuevos, junto a `monto()`:
  ```php
  /**
   * @return list<mixed>
   */
  private static function lista(mixed $valor, string $campo): array
  {
      if (! is_array($valor) || ! array_is_list($valor)) {
          throw new OrigenInvalido("El campo {$campo} no es una lista en el origen");
      }

      return $valor;
  }

  private static function id(mixed $valor): string
  {
      if ($valor === null) {
          return '';
      }

      if (is_string($valor) || is_int($valor)) {
          return (string) $valor;
      }

      throw new OrigenInvalido('Identificador inválido en el origen');
  }
  ```
  y su uso:
  - `:44` → `foreach (self::lista($venta['lines'] ?? [], 'lines') as $linea) {`
  - `:62` → `$pagos = self::lista($venta['tenders'] ?? [['method' => $venta['method'] ?? '', 'amount' => $total]], 'tenders');`
  - `:116` → `foreach (self::lista($sesion['adjustments'] ?? [], 'adjustments') as $ajuste) {`
  - los 13 `(string) ($x['campo'] ?? '')` de `:36, :60, :71, :79, :81, :89, :106, :114, :135, :139, :144, :152, :161`
    → `self::id($x['campo'] ?? null)`, con el mismo `$x` y `campo` de cada línea.
- **Desborde en `CuadraturaDeOrigen`.** Hoy `$totalVentas += $total;` (`:59`) y la suma de `$recalculado`
  (`:120-124`) pasan a `float` al exceder `PHP_INT_MAX`: el `float` de `:59` llega a `InformeDeOrigen::$totalVentas`
  (`int`, archivo con `strict_types`) → `TypeError`; el de `:120-124` se guarda en `esperadoPorSesion` y la sesión
  aparece descuadrada sin error. En `milesimas()` (`:210`), `(int) round($valor * 1000)` con un `float` fuera de rango
  da un entero sin sentido (o un warning, según la versión de PHP). Dos ayudantes privados más, junto a `monto()`:
  ```php
  private static function sumar(int $a, int $b): int
  {
      $resultado = $a + $b;
      if (! is_int($resultado)) {
          throw new OrigenInvalido('Monto fuera de rango en el origen');
      }

      return $resultado;
  }

  private static function restar(int $a, int $b): int
  {
      $resultado = $a - $b;
      if (! is_int($resultado)) {
          throw new OrigenInvalido('Monto fuera de rango en el origen');
      }

      return $resultado;
  }
  ```
  y su uso:
  - `:59` → `$totalVentas = self::sumar($totalVentas, $total);`
  - `:120-124` → `$recalculado = self::sumar(self::sumar(self::restar(self::sumar(self::monto($sesion['opening'] ?? null), $efectivoPorSesion[$id] ?? 0), $devueltoEfectivoPorSesion[$id] ?? 0), $abonosPorSesion[$id] ?? 0), $ajustes);`
    (mismo orden de operaciones que hoy: apertura + efectivo − devuelto en efectivo + abonos + ajustes).
  - `milesimas()` (`:204-211`) queda:
    ```php
    $escalado = round($valor * 1000);
    if (! is_finite($escalado) || abs($escalado) >= 9.2233720368547758E18) {
        throw new OrigenInvalido('Monto fuera de rango en el origen');
    }

    return (int) $escalado;
    ```
    (`9.2233720368547758E18` = 2⁶³ como `float`; el `round(` sigue siendo el único del módulo.)
  - Las demás sumas del archivo (`:37`, `:54`, `:65`, `:72`, `:80`, `:82`, `:107`, `:117`, `:140`, `:145`, `:153`) no
    entran en este carril (ver Fuera de alcance).
- Mensajes exactos: `La colección <nombre> no es una lista`, `El campo <lines|tenders|adjustments> no es una lista en
  el origen`, `Identificador inválido en el origen`, `Monto fuera de rango en el origen`.
- No cambia ningún cálculo ni el informe: el fixture sigue dando las mismas cifras (`OrigenDelMvpTest`).

**Por qué el rojo falla hoy:** en el primer test el lector acepta la colección opcional mal formada y no lanza
(«Exception "…OrigenInvalido" not thrown»). En el segundo, `lines`/`tenders` no arreglo y los identificadores arreglo
producen un warning de PHP («foreach() argument must be of type array|object», «Array to string conversion») que
Laravel convierte en `ErrorException`: `toThrow` falla por mensaje y clase; `adjustments` como objeto se itera sin
lanzar y falla por «not thrown». En el tercer test, el total de ventas desbordado lanza `TypeError` al construir
`InformeDeOrigen` (falla por mensaje y clase), la apertura desbordada solo descuadra la sesión y el stock fuera de rango
da un entero sin sentido o un warning (fallan por «not thrown» o por mensaje y clase). Todos son fallos de aserción.

### Test de aceptación — `tests/Generador/Modulos/Pos/OrigenConFormasInvalidasTest.php`

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Arranque.php';

use Hefesto\Modulos\Pos\Importacion\Origen\CuadraturaDeOrigen;
use Hefesto\Modulos\Pos\Importacion\Origen\LectorPosStores;
use Hefesto\Modulos\Pos\Importacion\Origen\OrigenInvalido;
use Tests\Generador\Modulos\Pos\Arranque;

beforeEach(fn () => Arranque::preparar());

it('el lector rechaza una colección opcional que no es lista', function (Closure $cambio, string $mensaje) {
    $estado = json_decode((string) file_get_contents(base_path('tests/Generador/Modulos/Pos/fixtures/pos-stores-payload.json')), true, flags: JSON_THROW_ON_ERROR);
    $json = json_encode($cambio($estado), JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);

    expect(fn () => (new LectorPosStores)->leer($json))->toThrow(OrigenInvalido::class, $mensaje);
})->with([
    'returns es texto' => [function (array $e) {
        $e['returns'] = 'x';

        return $e;
    }, 'La colección returns no es una lista'],
    'held es un objeto' => [function (array $e) {
        $e['held'] = ['h1' => ['id' => 'h1', 'customer' => '']];

        return $e;
    }, 'La colección held no es una lista'],
    'processed es un número' => [function (array $e) {
        $e['processed'] = 5;

        return $e;
    }, 'La colección processed no es una lista'],
]);

it('la cuadratura rechaza listas y identificadores mal formados', function (Closure $cambio, string $mensaje) {
    $estado = json_decode((string) file_get_contents(base_path('tests/Generador/Modulos/Pos/fixtures/pos-stores-payload.json')), true, flags: JSON_THROW_ON_ERROR);
    $json = json_encode($cambio($estado), JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);

    expect(fn () => (new CuadraturaDeOrigen)->calcular((new LectorPosStores)->leer($json)))
        ->toThrow(OrigenInvalido::class, $mensaje);
})->with([
    'lines es texto' => [function (array $e) {
        $e['sales'][0]['lines'] = 'x';

        return $e;
    }, 'El campo lines no es una lista en el origen'],
    'tenders es un número' => [function (array $e) {
        $e['sales'][0]['tenders'] = 5;

        return $e;
    }, 'El campo tenders no es una lista en el origen'],
    'adjustments es un objeto' => [function (array $e) {
        $e['sessions'][0]['adjustments'] = ['a1' => ['id' => 'a1', 'amount' => -10000]];

        return $e;
    }, 'El campo adjustments no es una lista en el origen'],
    'venta de una devolución es arreglo' => [function (array $e) {
        $e['returns'][0]['sale'] = ['v1'];

        return $e;
    }, 'Identificador inválido en el origen'],
    'sesión de una venta es arreglo' => [function (array $e) {
        $e['sales'][0]['session'] = ['s1'];

        return $e;
    }, 'Identificador inválido en el origen'],
    'id de una venta a crédito es arreglo' => [function (array $e) {
        $e['sales'][2]['id'] = ['v3'];

        return $e;
    }, 'Identificador inválido en el origen'],
    'id de un cliente es arreglo' => [function (array $e) {
        $e['customers'][1]['id'] = ['c2'];

        return $e;
    }, 'Identificador inválido en el origen'],
    'producto de un movimiento es arreglo' => [function (array $e) {
        $e['movements'][0]['product'] = ['p1'];

        return $e;
    }, 'Identificador inválido en el origen'],
]);

it('la cuadratura rechaza montos y cantidades fuera de rango', function (Closure $cambio) {
    $estado = json_decode((string) file_get_contents(base_path('tests/Generador/Modulos/Pos/fixtures/pos-stores-payload.json')), true, flags: JSON_THROW_ON_ERROR);
    $json = json_encode($cambio($estado), JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);

    expect(fn () => (new CuadraturaDeOrigen)->calcular((new LectorPosStores)->leer($json)))
        ->toThrow(OrigenInvalido::class, 'Monto fuera de rango en el origen');
})->with([
    'total de ventas que desborda' => [function (array $e) {
        $e['sales'][1]['total'] = PHP_INT_MAX;

        return $e;
    }],
    'apertura de sesión que desborda el esperado' => [function (array $e) {
        $e['sessions'][0]['opening'] = PHP_INT_MAX;

        return $e;
    }],
    'stock fuera de rango' => [function (array $e) {
        $e['products'][0]['stock'] = 1.0e17;

        return $e;
    }],
]);

it('una colección opcional nula sigue contando como vacía', function () {
    $estado = json_decode((string) file_get_contents(base_path('tests/Generador/Modulos/Pos/fixtures/pos-stores-payload.json')), true, flags: JSON_THROW_ON_ERROR);
    $estado['held'] = null;

    $leido = (new LectorPosStores)->leer(json_encode($estado, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE));

    expect($leido->estado['held'])->toBe([]);
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-reglas-endurecer 6 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/OrigenConFormasInvalidasTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-reglas-endurecer 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/OrigenConFormasInvalidasTest.php'`
4. Verde de lo existente: `bash $S/verificar.sh pos-reglas-endurecer 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos/OrigenDelMvpTest.php'`
5. Commit: `fix(pos): el importador rechaza colecciones, listas, identificadores mal formados y montos fuera de rango del origen con su motivo`.

**Criterios:** verdes; `grep -n "(string) (" presets/modulos/pos/src/Importacion/Origen/CuadraturaDeOrigen.php` no
devuelve nada; el fixture sin cambios (`git diff --stat f3ceffb6 -- tests/Generador/Modulos/Pos/fixtures` vacío).

## Verificación final

**Enmienda 2-dic (orden de César vía el coordinador: «nada de carga en este Xeon, todo por GitHub, solo construcción
de código»).** En el Xeon solo corren el test puntual de cada tarea, `pint` acotado y los dos escáneres estáticos.
PHPStan completo y la suite `Generador` los corre el CI del PR en GitHub Actions (`.github/workflows/ci.yml`:
`pint --test`, `phpstan analyse`, `pest`). Prohibido correr en local `phpstan` completo, `pest --testsuite=Generador`,
`pest` sin ruta, docker, E2E o builds.

El constructor corre, cada una con `bash $S/verificar.sh pos-reglas-endurecer final '<comando>'`, en este orden y en verde:

1. `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-endurecer -- ./vendor/bin/pest tests/Generador/Modulos/Pos`
2. `./vendor/bin/pint --test presets/modulos/pos tests/Generador/Modulos/Pos`
3. `~/bin/carga-segura pos-reglas-endurecer -- red-team-fuzzer .`
4. `~/bin/carga-segura pos-reglas-endurecer -- universal-pattern-detector --with-semgrep .`

Después, el **arquitecto** (no el constructor, que nunca hace push) empuja `feature/pos-reglas-endurecer`, abre el PR
en `buguenocesar92/hefesto-scaffold` (a `develop` si #196 ya entró; si no, a `feature/pos-reglas`) y registra la
evidencia del CI:

5. `bash $S/verificar.sh pos-reglas-endurecer final 'gh pr checks P -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks P -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`
   (el `!` va sobre `printf`, no sobre `gh`: si `gh` falla, la asignación sale distinta de 0 y la cadena no da verde;
   las comillas internas son dobles porque el comando entero va entre simples)
   (P = número del PR, por definir; HEAD empujado y checks ya registrados antes de correrlo)
   con todos los checks en `pass` o `skipping` y `headRefOid` igual al HEAD local.

Si el CI falla en un test que ya fallaba en la base del PR sin este cambio, se demuestra con el run de esa base y se
anota; no se arregla aquí.

## Fuera de alcance

- El ancla externa de la bitácora (issue #210): la cadena sigue verificándose solo contra `GENESIS`; truncar el final
  de la bitácora no se detecta aquí.
- POS-1 y siguientes: tablas `pos_*`, migraciones, modelos, `EjecutorDeOperaciones`, operaciones, `EscenarioPos`,
  `PosAislamientoTest`; el paso de filas de base de datos a `primeraRota` como arreglos lo hace POS-1.
- Los puntos 7 y 8 de la confirmación Opus (informativos, sin cambio de código).
- Cambiar mensajes o comportamiento de lo que hoy ya responde bien; validar el contenido de cada elemento de las
  colecciones del origen más allá de lo descrito en la Tarea 6 (un elemento que no es arreglo ya termina en
  `OrigenInvalido` vía `monto()`).
- Cambios en `packages/hefesto-php`, `core-rs`, `schemas/` o en el repo `hefesto-pos`.
- El control de desborde de las demás sumas de `CuadraturaDeOrigen` (`:37`, `:54`, `:65`, `:72`, `:80`, `:82`, `:107`,
  `:117`, `:140`, `:145`, `:153`): queda para el importador de POS-7.

## Crítica antes de sellar

Crítica Opus 2-dic: 5 objeciones aplicadas. Se sella con ARQ_CRITICA_PLAN=0 porque DeepSeek y Copilot están sin cuota y la crítica en zona sensible ya la hizo Opus.

PLAN_LISTO
