# Plan: el importador no guarda nunca el texto de una fórmula (PENDIENTE #21)

- Repo: `muni-graneros/inventario-graneros` · worktree `~/ai-worktrees/inv-importador-formulas`
- Rama: `bugfix/dev-68-importador-formulas`, creada desde `origin/develop` @ `1c08029`
- Slug: `inv-importador-formulas`

## Diagnóstico

**Síntoma.** Si una celda de la planilla que se importa trae una fórmula real de Excel
(`<c><f>CONCATENATE("De","ll")</f><v>Dell</v></c>`), en la base queda el texto `=CONCATENATE("De","ll")` y no
`Dell` (`docs/PENDIENTE.md:50`).

**El lector usa openspout 4.32, no PhpSpreadsheet.** `phpoffice/phpspreadsheet` no está en `composer.json` ni en
`composer.lock` ni en `vendor/`; este plan **no agrega dependencias**. No existe `getOldCalculatedValue()`: la
API real es `OpenSpout\Common\Entity\Cell\FormulaCell::getValue()` (el texto `=…`) y `::getComputedValue()` (lo
que Excel dejó calculado en `<v>`). openspout **no tiene motor de cálculo**: nunca evalúa una fórmula, ni abre
red, ni resuelve libros externos. Lo de seguridad («no se evalúa nunca») se cumple por construcción y se deja
fijado con un test.

**Causa, con archivo:línea (rutas del worktree):**

1. `app/Services/Inventario/Importacion/LectorDePlanillaDeInventario.php:229-233` — `filasDeDatos()` hace
   `$fila->toArray()` y pasa cada valor a `self::texto()`.
2. `vendor/openspout/openspout/src/Common/Entity/Row.php:148-153` — `toArray()` devuelve `$cell->getValue()`,
   que en una `FormulaCell` es el texto `=…`. El valor calculado se pierde ahí.
3. `app/Services/Inventario/Importacion/LectorDePlanillaDeInventario.php:290-309` — `texto()` recibe ese string
   y lo deja pasar (`is_scalar`). Lo mismo ocurre con las cabeceras en `indicesDeCabecera()`, líneas 262-263.
4. `app/Services/Inventario/Importacion/ImportarPlanillaDeInventario.php:52` lee con el lector y `:113-128`
   guarda los campos tal cual: **el importador no necesita cambios**, el arreglo va entero en el lector.

**Lo que entrega openspout 4.32 al leer (comprobado con una sonda PHP contra `vendor/`, 2026-12-01):**

| Celda en el xlsx | Clase que entrega el Reader | `getValue()` | `getComputedValue()` |
|---|---|---|---|
| fórmula con caché de texto (`t="str"`, `<v>Dell</v>`) | `FormulaCell` | `=CONCATENATE("De","ll")` | `'Dell'` |
| fórmula con caché numérica (`<v>2</v>`) | `FormulaCell` | `=1+1` | `2` (int) |
| fórmula **sin** `<v>` (sin caché) | `FormulaCell` | `=1+1` | **`0` (int)** |
| fórmula con caché `0` | `FormulaCell` | `=0*1` | `0` (int) |
| fórmula con error en caché (`t="e"`, `#NAME?`) | `FormulaCell` | `=NOEXISTE()` | `null` |
| fórmula con caché de texto vacío (`t="str"`, `<v></v>`) | `FormulaCell` | `=""` | `''` |
| **texto literal** que empieza con `=` (`t="inlineStr"`) | **`FormulaCell`** | `=1+1` | `null` |
| texto normal | `StringCell` | `texto` | — |

Por qué: `vendor/openspout/openspout/src/Reader/XLSX/Helper/CellValueFormatter.php:99-108` construye la
`FormulaCell` con lo que haya en `<v>` (un `ErrorCell` pasa a `null`); sin `<v>` y con tipo numérico,
`formatNumericCellValue()` (`:191-205`) hace `(int) ''` → `0`. Y una celda de texto sin `<f>` pasa por
`Cell::fromValue()` (`:110-120`), que convierte toda cadena que empieza con `=` en `FormulaCell` con calculado
`null` (`vendor/openspout/openspout/src/Common/Entity/Cell.php:59-61`).

**Dos límites de la librería que el plan asume a propósito (falla cerrado):**

- openspout no deja distinguir «fórmula sin caché» de «fórmula cuyo resultado es 0»: las dos se rechazan. En las
  columnas del inventario (códigos, marcas, modelos, seriales, textos) un 0 calculado no es un dato válido.
- Tampoco deja distinguir «texto literal que empieza con `=`» de «fórmula con error en caché»: las dos se
  rechazan, con un mensaje que explica las dos salidas. Distinguirlas exigiría un segundo recorrido propio del
  XML del zip (más superficie de ataque para un caso que hoy no existe en la planilla): queda fuera de alcance.

**Cruce con el PR #5 (`bugfix/dev-68-exportador-csv-injection`, sin fusionar).** Su diff sobre este archivo es:
un `use App\Support\Inventario\FormulasDePlanilla;` después de la línea 7 y, en `texto()`, la línea 306
`trim($texto)` → `trim(FormulasDePlanilla::restaurar($texto))`.

- **Decisión: este carril se basa en `origin/develop` y NO depende del PR #5.** No toca `texto()` ni la línea 7-8
  de imports; el cambio va antes de `texto()` (resolver la celda) y el import nuevo va junto a los
  `use OpenSpout\…` (línea 11). Los hunks no se tocan: el merge debe ser limpio y la verificación final lo
  comprueba con `git merge-tree`.
- No hay choque de comportamiento: el PR #5 exporta el texto hostil como `'=…` (empieza con apóstrofo, llega
  como `StringCell`), este carril no lo toca y `restaurar()` le quita el apóstrofo después. La ida y vuelta del
  PR #5 sigue funcionando.
- **Orden de fusión recomendado: primero el PR #5, después este** (rebase trivial). Si este entrara antes, una
  exportación DAF de `develop` con un texto que empieza con `=` (hoy sale como texto literal) dejaría de poder
  re-importarse hasta que entre el PR #5: se rechazaría con el mensaje claro, no se guardaría nada malo.

**Construir el xlsx en los tests.** El Writer de openspout escribe una cadena que empieza con `=` como
`<c r="D2" s="0"><f>…</f></c>`: fórmula **sin** `<v>`
(`vendor/openspout/openspout/src/Writer/XLSX/Manager/WorksheetManager.php:200-201`). Eso da gratis el caso «sin
caché». Para el caso «con caché» el test retoca el XML de la hoja con `ZipArchive` (ext-zip ya es requisito de
openspout): clase de apoyo `Tests\Support\Inventario\FormulasEnPlanilla` de la Tarea 1. Los tests de abajo se
corrieron en una sonda fuera del repo contra el lector actual (rojo) y contra una copia parchada (verde).

### Nota de rebase (2026-12-01): `develop` ya trae el PR #5

El PR #5 se fusionó en `develop` (merge `1c9b446`) y el arquitecto lo trajo a esta rama con un merge de
`origin/develop` **antes** de volver a sellar: la base sellada ya lo incluye y el constructor no fusiona nada.
Lo que cambia respecto del texto de arriba (escrito contra `1c08029`):

- **Líneas.** `LectorDePlanillaDeInventario.php` ganó una línea de import (`use
  App\Support\Inventario\FormulasDePlanilla;`, línea 8): `filasDeDatos()` hace el `toArray()` en **230-234**,
  `indicesDeCabecera()` en **263-264**, `texto()` está en **291-311** y los `use OpenSpout\…` empiezan en la
  **línea 12**. Las referencias «229-233», «262-263», «290-309» y «línea 11» del diagnóstico son las de antes del
  merge; el contrato de la Tarea 1 ya cita las nuevas.
- **`texto()` ya quita SIEMPRE un apóstrofo inicial** (`trim(FormulasDePlanilla::restaurar($texto))`, línea 308).
  Este carril sigue sin tocar `texto()`. Consecuencias comprobadas leyendo el código fusionado:
  - `ExportadorDaf::fila()` escribe todo como `StringCell` y antepone `'` a lo que empieza con un gatillo: un
    `=1+1` guardado en la base sale como `'=1+1`, llega al lector como `StringCell` (no empieza con `=`),
    `valorDeCelda()` lo devuelve tal cual y `texto()` le quita el apóstrofo. **La exportación DAF se reimporta
    idéntica**; lo fija el test ya existente «la ida y vuelta conserva el dato…» de
    `tests/Feature/Inventario/ExportadorDafInyeccionDeFormulasTest.php`, que entra a la verificación final.
  - El valor calculado de una fórmula también pasa por `texto()`: si empezara con `'` lo pierde, igual que
    cualquier otro texto de la planilla (consecuencia ya aceptada en el docblock de `FormulasDePlanilla`).
  - El riesgo de orden de fusión descrito arriba («si este entrara antes…») ya no existe.
- **Verificación final.** La rama del PR #5 ya está fusionada: la comprobación de merge limpio se hace contra
  `origin/develop`, y se agrega una corrida de Pest de los tests del PR #5 (exportador, ida y vuelta y
  `FormulasDePlanilla`), que deben seguir en verde **sin modificarlos**.
- **Alcance.** Nada más cambia: los mismos cuatro archivos, los mismos tests, el mismo contrato. Los archivos
  del PR #5 (`ExportadorDaf.php`, `FormulasDePlanilla.php` y sus tests) no se tocan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un arreglo de causa en el único punto donde el lector
  convierte una celda en valor: una función privada que resuelve la celda antes de `texto()`. Hay un solo lector
  y un solo formato (xlsx); no existen 3 casos concretos ni un acoplamiento probado que justifique un patrón.

## Cómo se corren las verificaciones (vale para todas las tareas)

Todo lo pesado pasa por `~/bin/carga-segura inv-f -- …`. No se corre la suite completa: solo los archivos
indicados. Los tests usan una base propia (`tools/dev/test-aislado.sh inv_f`).

```bash
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
PEST="~/bin/carga-segura inv-f -- tools/dev/test-aislado.sh inv_f"
EN_IMAGEN='~/bin/carga-segura inv-f -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -w /app -e HOME=/tmp inventario-graneros-app'
```

**Entorno:** `git` se invoca siempre como `/usr/bin/git` (un hook reescribe `git` hacia `rtk`, que ya no existe).

**Prohibiciones (valen para todo el plan):**

- Prohibido definir, exportar o subir cualquier `CARGA_MAX_*`, y prohibido llamar a los comandos pesados sin
  `carga-segura`. Si `carga-segura` hace esperar, se espera.
- Prohibido tocar `.githooks/`, `.env`, `.env.*`, `phpunit.xml`, `composer.json`, `composer.lock`,
  `tools/dev/test-aislado.sh` y el arnés de la skill (`~/.claude/skills/**`, `~/.local/state/minimax-arquitecto/**`).
- Prohibido `composer install`/`update`/`require`: `vendor/` es una copia con enlaces duros de
  `~/ai-worktrees/inv-verif-ola3/vendor` (mismo `composer.lock`). No se agrega PhpSpreadsheet ni ninguna otra
  dependencia.
- Prohibido `git push`, abrir PR o tocar otras ramas. Commit local por tarea con `git commit --only -- <rutas>`,
  mensaje en español, sin atribución a ninguna IA.
- Los tests de este plan se copian **tal cual**. No se cambian aserciones, datos ni nombres de test; no se usa
  `skip`, `todo` ni `markTestIncomplete`. Pint puede reformatearlos (solo formato).

## Tarea 1

**Objetivo.** El lector entrega el valor calculado de las celdas con fórmula; rechaza con un error claro las que
no lo traen y las que traen datos de fuera de la planilla; nunca entrega el texto `=…`.

**Archivos (exactamente estos cuatro):**

- crear `tests/Support/Inventario/FormulasEnPlanilla.php`
- crear `tests/Feature/Inventario/Importacion/LectorDePlanillaFormulasTest.php`
- crear `tests/Feature/Inventario/Importacion/ImportarPlanillaConFormulasTest.php`
- modificar `app/Services/Inventario/Importacion/LectorDePlanillaDeInventario.php`

### Contrato del cambio en `LectorDePlanillaDeInventario`

1. Imports nuevos, junto a los demás `use OpenSpout\…` (línea 12 en adelante; no tocar las líneas 7-11):
   `use OpenSpout\Common\Entity\Cell;` y `use OpenSpout\Common\Entity\Cell\FormulaCell;`.
2. Tres constantes nuevas (los textos son exactos; los tests los comparan):

```php
public const string FORMULA_SIN_VALOR = 'la celda empieza con «=» y no trae un valor calculado que se pueda importar. Si es una fórmula, abre la planilla en Excel, guárdala y vuelve a importarla, o pega el valor en vez de la fórmula; si es un texto, quítale el «=» inicial.';

public const string FORMULA_EXTERNA = 'la fórmula trae datos de fuera de la planilla (WEBSERVICE, RTD, DDE o una referencia a otro libro) y no se importa: reemplázala por su valor.';

private const string DATOS_EXTERNOS = '/\b(?:WEBSERVICE|RTD)\s*\(|\[[^\[\]]+\][^!\[\]\']*\'?!|[A-Za-z_][\w.]*\|(?:\'[^\']*\'|[^!\'\s]+)!/iu';
```

3. Función nueva, privada y estática, **antes** de `texto()` (que no se modifica):

```php
private static function valorDeCelda(?Cell $celda, string $hoja, int $fila, string $columna): mixed
```

   Reglas, en este orden:
   - Si `$celda` no es `FormulaCell`: devuelve `$celda?->getValue()` (comportamiento actual, sin cambios).
   - `$lugar = "Hoja «{$hoja}», fila {$fila}, columna {$columna}: "`.
   - Si la fórmula trae datos externos → `throw new ImportacionInvalida($lugar.self::FORMULA_EXTERNA)`, **tenga o
     no valor calculado** (ese valor vino de la red o de otro libro en un momento que no se puede verificar).
     Se decide así: a `getValue()` se le reemplazan los literales de texto con
     `preg_replace('/"(?:[^"]|"")*"/u', '""', $formula)` (para que `="WEBSERVICE("` no dé falso positivo) y
     sobre el resultado se aplica `self::DATOS_EXTERNOS`. Cubre `WEBSERVICE(` y `_xlfn.WEBSERVICE(`, `RTD(`,
     referencia a otro libro (`[1]Hoja1!A1`, `'C:\ruta\[otro.xlsx]Hoja 1'!A1`) y DDE (`cmd|'/c calc'!A0`).
     No debe marcar referencias estructuradas de tabla (`Tabla1[Marca]`, `Tabla1[[#This Row],[Marca]]`) ni
     referencias a otra hoja del mismo libro (`Listas!A1`, `'Hoja con espacio'!A1`).
   - `$calculado = $celda->getComputedValue()`. Si es `null`, `0` o `0.0` →
     `throw new ImportacionInvalida($lugar.self::FORMULA_SIN_VALOR)`.
   - En cualquier otro caso devuelve `$calculado` (un `''` calculado sigue y `texto()` lo deja en `null`: celda vacía).
   - **Nunca** devuelve `getValue()` de una `FormulaCell`. **Ningún mensaje incluye el texto de la fórmula ni el
     valor de la celda** (puede ser un dato personal de «Responsable» o una URL: Ley 21.719).
   - `HYPERLINK(…)` no se trata como externa: no se evalúa (nada se evalúa) y su valor calculado es la etiqueta
     visible, que es un dato de la propia planilla.
4. `filasDeDatos()` (hoy líneas 230-234): usar `$fila->getCells()` en vez de `toArray()` y, **solo para las
   columnas pedidas** (`$indices`), `self::texto(self::valorDeCelda($celdas[$indice] ?? null, $nombre, $numero, "«{$columna}»"))`.
   Una fórmula en una columna que no se lee (p. ej. «URL ficha») no se mira y no rechaza nada.
5. `indicesDeCabecera()` (hoy líneas 263-264): usar `$fila?->getCells() ?? []` y
   `self::texto(self::valorDeCelda($celda, $hoja, 1, (string) ($indice + 1)))` (la columna se cita por su
   número, porque todavía no tiene nombre).
6. No se toca `texto()`, `leer()`, `leerInventario()`, `leerDisponibles()` ni `acortar()`. No se toca
   `ImportarPlanillaDeInventario.php`. El lector sigue sin estado entre llamadas (Octane).
7. Actualizar el docblock de la clase con una frase: las fórmulas se importan por su valor calculado, nunca se
   evalúan, y las que traen datos externos o no traen valor se rechazan.

### Apoyo de tests — `tests/Support/Inventario/FormulasEnPlanilla.php` (completo)

```php
<?php

declare(strict_types=1);

namespace Tests\Support\Inventario;

use Closure;
use RuntimeException;
use ZipArchive;

/**
 * Retoca UNA celda con fórmula de un xlsx ya escrito por PlanillaSintetica, para dejarla como la
 * guardaría Excel. Hace falta porque el Writer de openspout 4.32 escribe toda cadena que empieza
 * con «=» como `<c r="D2" s="0"><f>…</f></c>`: fórmula SIN valor calculado (`<v>`), y no tiene
 * forma de escribir el valor en caché ni un texto literal que empiece con «=».
 *
 * Solo para tests. La celda se nombra como en Excel («D2») y debe existir exactamente una vez
 * entre todas las hojas como fórmula sin valor: si no, lanza (un test que no retocó nada no prueba nada).
 */
final class FormulasEnPlanilla
{
    /** Agrega el valor que Excel deja calculado: texto (`t="str"`) o número. */
    public static function conValorCalculado(string $ruta, string $celda, string|int|float $valor): void
    {
        $tipo = is_string($valor) ? ' t="str"' : '';
        $v = htmlspecialchars((string) $valor, ENT_XML1 | ENT_QUOTES, 'UTF-8');

        self::reemplazar($ruta, $celda, fn (string $estilo, string $formula): string => "<c r=\"{$celda}\"{$estilo}{$tipo}><f>{$formula}</f><v>{$v}</v></c>");
    }

    /** Agrega un error calculado (`t="e"`), como el de una fórmula con una función que no existe. */
    public static function conErrorCalculado(string $ruta, string $celda, string $error = '#NAME?'): void
    {
        self::reemplazar($ruta, $celda, fn (string $estilo, string $formula): string => "<c r=\"{$celda}\"{$estilo} t=\"e\"><f>{$formula}</f><v>{$error}</v></c>");
    }

    /** Convierte la fórmula en un TEXTO literal que empieza con «=» (lo que deja Excel al teclear `'=…`). */
    public static function comoTexto(string $ruta, string $celda): void
    {
        self::reemplazar($ruta, $celda, fn (string $estilo, string $formula): string => "<c r=\"{$celda}\"{$estilo} t=\"inlineStr\"><is><t>={$formula}</t></is></c>");
    }

    /** @param  Closure(string, string): string  $nueva  recibe el atributo de estilo y la fórmula ya escapada */
    private static function reemplazar(string $ruta, string $celda, Closure $nueva): void
    {
        $zip = new ZipArchive;
        if ($zip->open($ruta) !== true) {
            throw new RuntimeException("No se pudo abrir «{$ruta}» como zip.");
        }

        $patron = '#<c r="'.preg_quote($celda, '#').'"( s="\d+")?><f>([^<]*)</f></c>#';
        $hechos = 0;

        for ($i = 0; $i < $zip->numFiles; $i++) {
            $nombre = (string) $zip->getNameIndex($i);
            if (preg_match('#^xl/worksheets/sheet\d+\.xml$#', $nombre) !== 1) {
                continue;
            }

            $xml = (string) $zip->getFromName($nombre);
            $cambiado = (string) preg_replace_callback(
                $patron,
                fn (array $m): string => $nueva($m[1], $m[2]),
                $xml,
                -1,
                $cuantos,
            );

            if ($cuantos > 0) {
                $zip->addFromString($nombre, $cambiado);
                $hechos += $cuantos;
            }
        }

        $zip->close();

        if ($hechos !== 1) {
            throw new RuntimeException("Se esperaba una sola celda {$celda} con fórmula sin valor y hubo {$hechos}.");
        }
    }
}
```

Columnas de la hoja «Inventario» (`PlanillaSintetica::CABECERAS`): A «ID», B «Categoría», C «Tipo de equipo»,
D «Marca», E «Modelo», F «Serial fabricante», G «UUID / ID Windows», H «Ubicación», I «Responsable», J «Estado»,
K «Situación», L «Observaciones», M «Alertas de revisión», N «URL ficha». La fila 1 es la cabecera y la primera
fila de datos es la 2.

### Test del lector — `tests/Feature/Inventario/Importacion/LectorDePlanillaFormulasTest.php` (completo)

```php
<?php

declare(strict_types=1);

use App\Services\Inventario\Importacion\ImportacionInvalida;
use App\Services\Inventario\Importacion\LectorDePlanillaDeInventario;
use Tests\Support\Inventario\FormulasEnPlanilla;
use Tests\Support\Inventario\PlanillaSintetica;

/**
 * PENDIENTE #21: una celda con fórmula se importa por su valor calculado, nunca por su texto «=…».
 * openspout no evalúa fórmulas; lo que no trae valor calculado, o lo trae de fuera de la planilla, se rechaza.
 */
afterEach(fn () => PlanillaSintetica::limpiar());

function lectorDeFormulas(): LectorDePlanillaDeInventario
{
    return app(LectorDePlanillaDeInventario::class);
}

/** Planilla con una sola fila de datos (la 2) y $formula en $columna: queda SIN valor calculado. */
function planillaConFormula(string $columna, string $formula): string
{
    return PlanillaSintetica::escribir([PlanillaSintetica::fila([$columna => $formula])]);
}

it('una fórmula con valor calculado de texto se importa con ese valor', function () {
    $ruta = planillaConFormula('Marca', '=CONCATENATE("De","ll")');
    FormulasEnPlanilla::conValorCalculado($ruta, 'D2', 'Dell');

    expect(lectorDeFormulas()->leer($ruta)->activos[0]->marca)->toBe('Dell');
});

it('una fórmula con valor calculado numérico se importa como texto sin decimales', function () {
    $ruta = planillaConFormula('Serial fabricante', '=12300+45');
    FormulasEnPlanilla::conValorCalculado($ruta, 'F2', 12345);

    expect(lectorDeFormulas()->leer($ruta)->activos[0]->serial)->toBe('12345');
});

it('una fórmula sin valor calculado rechaza la fila citando hoja, fila y columna', function () {
    $ruta = planillaConFormula('Marca', '=CONCATENATE("De","ll")');

    try {
        lectorDeFormulas()->leer($ruta);
        $this->fail('Debió rechazar la fórmula sin valor calculado.');
    } catch (ImportacionInvalida $e) {
        expect($e->getMessage())
            ->toBe('Hoja «Inventario», fila 2, columna «Marca»: '.LectorDePlanillaDeInventario::FORMULA_SIN_VALOR)
            ->toContain('no trae un valor calculado')
            ->not->toContain('CONCATENATE');
    }
});

it('una fórmula con un error calculado se rechaza igual que una sin valor', function () {
    $ruta = planillaConFormula('Marca', '=NOEXISTE()');
    FormulasEnPlanilla::conErrorCalculado($ruta, 'D2', '#NAME?');

    expect(fn () => lectorDeFormulas()->leer($ruta))->toThrow(
        ImportacionInvalida::class,
        'Hoja «Inventario», fila 2, columna «Marca»: '.LectorDePlanillaDeInventario::FORMULA_SIN_VALOR,
    );
});

it('una fórmula cuyo valor calculado es 0 se rechaza: openspout no la distingue de una sin valor', function () {
    $ruta = planillaConFormula('Serial fabricante', '=5-5');
    FormulasEnPlanilla::conValorCalculado($ruta, 'F2', 0);

    expect(fn () => lectorDeFormulas()->leer($ruta))->toThrow(
        ImportacionInvalida::class,
        'Hoja «Inventario», fila 2, columna «Serial fabricante»: '.LectorDePlanillaDeInventario::FORMULA_SIN_VALOR,
    );
});

it('una fórmula cuyo valor calculado es un texto vacío queda como celda vacía', function () {
    $ruta = planillaConFormula('Observaciones', '=IF(1=2,"x","")');
    FormulasEnPlanilla::conValorCalculado($ruta, 'L2', '');

    expect(lectorDeFormulas()->leer($ruta)->activos[0]->observaciones)->toBeNull();
});

it('un texto literal que empieza con «=» se rechaza: nunca se guarda un «=…»', function () {
    $ruta = planillaConFormula('Modelo', '=OptiPlex');
    FormulasEnPlanilla::comoTexto($ruta, 'E2');

    expect(fn () => lectorDeFormulas()->leer($ruta))->toThrow(
        ImportacionInvalida::class,
        'Hoja «Inventario», fila 2, columna «Modelo»: '.LectorDePlanillaDeInventario::FORMULA_SIN_VALOR,
    );
});

it('un texto normal se importa igual que antes, también con un «=» en medio', function () {
    $ruta = PlanillaSintetica::escribir([
        PlanillaSintetica::fila(['Marca' => 'Dell', 'Modelo' => 'X=1 +2', 'Observaciones' => 'a = b']),
    ]);

    $fila = lectorDeFormulas()->leer($ruta)->activos[0];

    expect($fila->marca)->toBe('Dell')
        ->and($fila->modelo)->toBe('X=1 +2')
        ->and($fila->observaciones)->toBe('a = b');
});

it('una fórmula que trae datos de fuera de la planilla se rechaza aunque tenga valor calculado', function (string $formula) {
    $ruta = planillaConFormula('Marca', $formula);
    FormulasEnPlanilla::conValorCalculado($ruta, 'D2', 'respuesta');

    try {
        lectorDeFormulas()->leer($ruta);
        $this->fail('Debió rechazar la fórmula con datos externos.');
    } catch (ImportacionInvalida $e) {
        expect($e->getMessage())
            ->toBe('Hoja «Inventario», fila 2, columna «Marca»: '.LectorDePlanillaDeInventario::FORMULA_EXTERNA)
            ->not->toContain('127.0.0.1')
            ->not->toContain('respuesta');
    }
})->with([
    'WEBSERVICE' => ['=WEBSERVICE("http://127.0.0.1:9/inventario")'],
    'WEBSERVICE con prefijo de Excel' => ['=_xlfn.WEBSERVICE("http://127.0.0.1:9/x")'],
    'WEBSERVICE anidada' => ['=IF(1=1,WEBSERVICE("http://127.0.0.1:9/x"),"")'],
    'referencia a otro libro' => ['=[1]Hoja1!A1'],
    'referencia a otro libro con ruta' => ["='C:\\ruta\\[otro.xlsx]Hoja 1'!A1"],
    'DDE' => ["=cmd|'/c calc'!A0"],
    'RTD' => ['=RTD("prog.id",,"tema")'],
]);

it('WEBSERVICE no se evalúa nunca: se rechaza sin abrir ninguna conexión', function () {
    $servidor = stream_socket_server('tcp://127.0.0.1:0');
    expect($servidor)->not->toBeFalse();
    $puerto = (int) substr((string) strrchr((string) stream_socket_get_name($servidor, false), ':'), 1);

    $ruta = planillaConFormula('Marca', '=WEBSERVICE("http://127.0.0.1:'.$puerto.'/inventario")');

    expect(fn () => lectorDeFormulas()->leer($ruta))->toThrow(
        ImportacionInvalida::class,
        'Hoja «Inventario», fila 2, columna «Marca»: '.LectorDePlanillaDeInventario::FORMULA_EXTERNA,
    );

    expect(@stream_socket_accept($servidor, 0.2))->toBeFalse();
    fclose($servidor);
});

it('las fórmulas que solo usan datos de la propia planilla se importan por su valor calculado', function (string $formula) {
    $ruta = planillaConFormula('Marca', $formula);
    FormulasEnPlanilla::conValorCalculado($ruta, 'D2', 'Dell');

    expect(lectorDeFormulas()->leer($ruta)->activos[0]->marca)->toBe('Dell');
})->with([
    'nombres peligrosos dentro de un texto' => ['=CONCATENATE("WEBSERVICE(","[1]Hoja1!A1")'],
    'barra y exclamación dentro de un texto' => ['="cmd|x!"&"a"'],
    'HYPERLINK: se importa la etiqueta' => ['=HYPERLINK("https://example.test/ficha","Dell")'],
    'referencia estructurada de tabla' => ['=Tabla1[Marca]'],
    'referencia estructurada a la fila' => ['=Tabla1[[#This Row],[Marca]]'],
    'otra hoja del mismo libro' => ['=Listas!A1'],
    'otra hoja con espacios' => ["='Hoja con espacio'!A1"],
]);

it('una fórmula en una columna que no se lee no rechaza nada', function () {
    $ruta = planillaConFormula('URL ficha', '=HYPERLINK("https://example.test/ficha/1","Abrir ficha")');

    expect(lectorDeFormulas()->leer($ruta)->activos)->toHaveCount(1);
});

it('una cabecera con fórmula vale por su valor calculado y sin él se rechaza citando la fila 1', function () {
    $cabeceras = PlanillaSintetica::CABECERAS;
    $cabeceras[3] = '="Mar"&"ca"';

    $conValor = PlanillaSintetica::escribir([PlanillaSintetica::fila()], $cabeceras);
    FormulasEnPlanilla::conValorCalculado($conValor, 'D1', 'Marca');
    expect(lectorDeFormulas()->leer($conValor)->activos[0]->marca)->toBe('Dell');

    $sinValor = PlanillaSintetica::escribir([PlanillaSintetica::fila()], $cabeceras);
    expect(fn () => lectorDeFormulas()->leer($sinValor))->toThrow(
        ImportacionInvalida::class,
        'Hoja «Inventario», fila 1, columna 4: '.LectorDePlanillaDeInventario::FORMULA_SIN_VALOR,
    );
});

it('la hoja «IDs disponibles» sigue la misma regla', function () {
    $conValor = PlanillaSintetica::escribir(disponibles: ['=CONCATENATE("MUNG-","000420")']);
    FormulasEnPlanilla::conValorCalculado($conValor, 'A2', 'MUNG-000420');
    expect(lectorDeFormulas()->leer($conValor)->disponibles)->toBe([2 => 'MUNG-000420']);

    $sinValor = PlanillaSintetica::escribir(disponibles: ['=CONCATENATE("MUNG-","000420")']);
    expect(fn () => lectorDeFormulas()->leer($sinValor))->toThrow(
        ImportacionInvalida::class,
        'Hoja «IDs disponibles», fila 2, columna «ID sin asignar»: '.LectorDePlanillaDeInventario::FORMULA_SIN_VALOR,
    );
});
```

### Test de punta a punta — `tests/Feature/Inventario/Importacion/ImportarPlanillaConFormulasTest.php` (completo)

```php
<?php

declare(strict_types=1);

use App\Models\Activo;
use App\Models\CodigoDisponible;
use App\Services\Inventario\Importacion\ImportacionInvalida;
use App\Services\Inventario\Importacion\ImportarPlanillaDeInventario;
use App\Services\Inventario\Importacion\LectorDePlanillaDeInventario;
use Database\Seeders\EstructuraMunicipalSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\Support\Inventario\FormulasEnPlanilla;
use Tests\Support\Inventario\PlanillaSintetica;

uses(RefreshDatabase::class);

beforeEach(fn () => $this->seed(EstructuraMunicipalSeeder::class));
afterEach(fn () => PlanillaSintetica::limpiar());

it('guarda el valor calculado de las fórmulas y ningún campo queda con un «=…»', function () {
    $ruta = PlanillaSintetica::escribir([PlanillaSintetica::fila([
        'Marca' => '=CONCATENATE("De","ll")',
        'Serial fabricante' => '=12300+45',
    ])]);
    FormulasEnPlanilla::conValorCalculado($ruta, 'D2', 'Dell');
    FormulasEnPlanilla::conValorCalculado($ruta, 'F2', 12345);

    app(ImportarPlanillaDeInventario::class)->ejecutar($ruta);

    $activo = Activo::query()->where('codigo_municipal', 'MUNG-000100')->firstOrFail();
    $conIgual = array_filter(
        $activo->getAttributes(),
        fn (mixed $valor): bool => is_string($valor) && str_starts_with(ltrim($valor), '='),
    );

    expect($activo->marca)->toBe('Dell')
        ->and($activo->serial_fabricante)->toBe('12345')
        ->and($conIgual)->toBe([]);
});

it('una fórmula sin valor calculado aborta la importación y no guarda nada', function () {
    $ruta = PlanillaSintetica::escribir([
        PlanillaSintetica::fila(['ID' => 'MUNG-000100']),
        PlanillaSintetica::fila(['ID' => 'MUNG-000101', 'Marca' => '=CONCATENATE("De","ll")']),
    ]);

    expect(fn () => app(ImportarPlanillaDeInventario::class)->ejecutar($ruta))->toThrow(
        ImportacionInvalida::class,
        'Hoja «Inventario», fila 3, columna «Marca»: '.LectorDePlanillaDeInventario::FORMULA_SIN_VALOR,
    );

    expect(Activo::count())->toBe(0)->and(CodigoDisponible::count())->toBe(0);
});
```

### Verificación de la Tarea 1

```bash
# 1) ROJO: con los tres archivos de tests creados y ANTES de tocar el lector
bash $S/verificar.sh inv-importador-formulas 1 --rojo "$PEST tests/Feature/Inventario/Importacion/LectorDePlanillaFormulasTest.php tests/Feature/Inventario/Importacion/ImportarPlanillaConFormulasTest.php"
# 2) VERDE: después de modificar el lector (los archivos nuevos y los del importador que ya existían)
bash $S/verificar.sh inv-importador-formulas 1 "$PEST tests/Feature/Inventario/Importacion tests/Feature/Inventario/IdaYVueltaDafTest.php"
```

Salida esperada: en (1) Pest falla (en rojo casi todos los tests de los dos archivos nuevos: el lector actual
devuelve el texto `=…` y no existen las constantes) y `verificar.sh --rojo` sale 0. En (2) Pest sale 0, sin
fallos ni tests nuevos saltados (`PlanillaRealTest` puede saltarse si la planilla real no está: es lo normal).

**Criterios de aceptación:**

- Los tres archivos de tests existen con el contenido exacto de este plan.
- Fórmula con valor calculado → se importa ese valor. Fórmula sin valor, con error, con 0 o texto literal `=…`
  → `ImportacionInvalida` con hoja, fila y columna. Datos externos → `ImportacionInvalida` aunque haya valor.
- Ninguna ruta del lector devuelve `getValue()` de una `FormulaCell`; ningún mensaje lleva la fórmula ni el valor.
- Los tests que ya existían en `tests/Feature/Inventario/Importacion` e `IdaYVueltaDafTest` siguen en verde sin
  haberlos modificado.
- `git diff --stat` contra la base muestra solo los cuatro archivos de la tarea (más este plan).

## Verificación final (tarea `final`)

```bash
bash $S/verificar.sh inv-importador-formulas final "$EN_IMAGEN php -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"
bash $S/verificar.sh inv-importador-formulas final "$EN_IMAGEN ./vendor/bin/pint --test app/Services/Inventario/Importacion/LectorDePlanillaDeInventario.php tests/Support/Inventario/FormulasEnPlanilla.php tests/Feature/Inventario/Importacion/LectorDePlanillaFormulasTest.php tests/Feature/Inventario/Importacion/ImportarPlanillaConFormulasTest.php"
bash $S/verificar.sh inv-importador-formulas final "$PEST tests/Feature/Inventario/ExportadorDafInyeccionDeFormulasTest.php tests/Feature/Inventario/ExportadorDafTest.php tests/Feature/Inventario/IdaYVueltaDafTest.php tests/Unit/Inventario/FormulasDePlanillaTest.php"
bash $S/verificar.sh inv-importador-formulas final "/usr/bin/git merge-tree --write-tree HEAD origin/develop"
bash $S/verificar.sh inv-importador-formulas final "red-team-fuzzer ."
bash $S/verificar.sh inv-importador-formulas final "universal-pattern-detector --with-semgrep ."
```

Salida esperada: PHPStan nivel 8 sin errores (comando completo, sin acotar rutas); Pint sin diferencias (si las
hay, se corrige el formato y se repite); el Pest de los tests del PR #5 sale 0 sin haberlos modificado (incluye
«la ida y vuelta conserva el dato…»: la exportación DAF con el escape se reimporta idéntica); `git merge-tree`
sale 0 e imprime solo el hash del árbol (sin `CONFLICT` con `origin/develop`); los dos escáneres salen 0. Si
`merge-tree` da conflicto, el constructor no fusiona nada: escribe `bloqueo.md` y lo resuelve el arquitecto.
En este entorno `git` se invoca como `/usr/bin/git` (un hook reescribe `git` hacia un binario que ya no existe).

## Fuera de alcance

- Agregar PhpSpreadsheet u otra dependencia, o evaluar fórmulas de cualquier forma.
- Distinguir «fórmula sin caché» de «resultado 0», y «texto literal `=…`» de «fórmula con error», leyendo el
  XML del zip por cuenta propia. Si César lo pide, es otro carril.
- `texto()`, el escape y la restauración del apóstrofo, `ExportadorDaf` y `FormulasDePlanilla`: son del PR #5.
- `ImportarPlanillaDeInventario`, el comando `ImportarExcelDelInventario`, migraciones, panel y consola.
- `docs/PENDIENTE.md` (lo actualiza el carril de documentación; el cierre del punto 21 se anota en el PR).
- Fusionar o rebasar (el merge de `origin/develop` con el PR #5 ya lo hizo el arquitecto antes de re-sellar), `git push`, abrir el PR y cualquier despliegue.
- Subir o definir `CARGA_MAX_*`; tocar `.githooks/`, `.env`, `phpunit.xml`, `composer.*` o el arnés de la skill.

PLAN_LISTO
