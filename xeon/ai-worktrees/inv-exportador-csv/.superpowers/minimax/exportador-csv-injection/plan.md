# Plan: neutralizar la inyección de fórmulas en la planilla DAF (CWE-1236)

Rama `bugfix/dev-68-exportador-csv-injection` (desde `origin/develop` @ 31078fc). Worktree
`~/ai-worktrees/inv-exportador-csv`. Origen: `~/Dev/reports/muni/inventario-graneros-verificacion-pendientes-20261130.md`, punto (a).

**Ronda 2 (2026-12-01).** Las Tareas 1 y 2 están hechas y aprobadas (commits 8d7bc05 y 738e41e). La revisión
externa del PR #5 (Codex) pidió cambios y el arquitecto decidió ampliar el plan con la **Tarea 3**. Donde la
Tarea 3 contradiga a las Tareas 1 y 2 (reglas de `neutralizar`/`restaurar`, cantidad de tests, «los tests no se
modifican»), **manda la Tarea 3**. Lo único que queda por construir es la Tarea 3.

## Diagnóstico

- `app/Services/Inventario/ExportadorDaf.php:222-230` (`fila()`): cada texto se escribe tal cual en un
  `StringCell`. Eso evita la fórmula **dentro del .xlsx** (todo sale `inlineStr`, 0 celdas `<f>`), pero el
  primer carácter peligroso se conserva. Si DAF guarda la hoja como CSV y la reabre (o la pega en otra
  planilla), Excel y LibreOffice evalúan toda celda que empiece con `=`, `+`, `-`, `@`, TAB (0x09) o CR (0x0D).
  Es CWE-1236 / OWASP «CSV Injection». El verificador lo reprodujo: 9 celdas de usuario salieron crudas en el CSV.
- Textos que escribe una persona y pasan por `fila()`:
  - `app/Services/Inventario/ExportadorDaf.php:135-153` (`filaDeActivo()`): `categoria`, `tipo_equipo`, `marca`,
    `modelo`, `serial_fabricante`, `uuid_equipo`, nombre del recinto, `responsable`, `observaciones`, `motivo_alerta`.
  - `app/Services/Inventario/ExportadorDaf.php:160-195` (`filasDeListas()`): categorías, tipos y nombres de recinto.
- El exportador **no escribe ninguna celda numérica**: no hay montos, cantidades ni fechas como número; hasta
  «Equipos exportados» (`ExportadorDaf.php:84`) es texto. Por eso «no alterar números» se cumple así: un texto que
  es un número literal (`-1500`, `-1500,50`, `+56912345678`) no es una fórmula, no se evalúa a nada distinto de sí
  mismo y **no se neutraliza**.
- OpenSpout 4.32 no tiene `quotePrefix`. Aunque lo tuviera no serviría: `quotePrefix` es un estilo del .xlsx y se
  pierde justo al guardar como CSV, que es el vector. El arreglo que sobrevive al CSV es el de OWASP: un apóstrofo
  literal delante. Consecuencia visible y aceptada (decisión del encargo): DAF ve `'=1+1` en esas celdas.
- La planilla exportada se vuelve a importar (`tests/Feature/Inventario/IdaYVueltaDafTest.php`). Si el importador
  no quita ese apóstrofo, cada ida y vuelta corrompe el dato (`=x` → `'=x` → `''=x`…). El punto único por donde pasa
  toda celda leída es `app/Services/Inventario/Importacion/LectorDePlanillaDeInventario.php:290-309` (`texto()`).
- Otros exportadores: no hay. En `app/` solo `ExportadorDaf` escribe una planilla (`openspout`); no hay `fputcsv`,
  ni `text/csv`, ni exportadores de Filament. El acta de cargo es un PDF (dompdf, texto escapado por Blade) y el
  verificador ya la dio por buena. `LectorDePlanillaDeInventario` solo lee.
- `tests/Feature/Inventario/ExportadorDafTest.php` («un texto que empieza con = se exporta como texto…») afirmaba
  el comportamiento viejo (la celda cruda `=HYPERLINK(…)`): el arquitecto ya la actualizó en el commit de tests.

### Diagnóstico de la ronda 2 (hallazgos de la revisión del PR #5)

- **Alta, apóstrofos reales.** `app/Support/Inventario/FormulasDePlanilla.php:24,39`: `restaurar()` solo quita
  el apóstrofo si lo sigue un gatillo, y `neutralizar()` solo lo antepone a lo «peligroso»
  (`FormulasDePlanilla.php:22`). El contrato dependía de adivinar qué apóstrofo puso el exportador. Decisión
  del arquitecto: el escape pasa a ser **incondicional y reversible**. Al exportar se antepone `'` si el texto
  empieza con un gatillo **o con `'`**; al importar se quita **exactamente un** `'` inicial, sin mirar qué lo
  sigue. Así `restaurar(neutralizar(x)) === x` para todo `x`. Consecuencia aceptada: en la planilla, un
  apóstrofo inicial es siempre la marca de texto (como en Excel al teclear `'hola`); una planilla que no
  salió del exportador y trae un apóstrofo literal inicial lo pierde al importar
  (`app/Services/Inventario/Importacion/LectorDePlanillaDeInventario.php:308`).
- **Media, Unicode.** `FormulasDePlanilla.php:22` solo mira `=`, `+`, `-`, `@` ASCII y espacios ASCII. Faltan
  los gatillos de ancho completo `＝` (U+FF1D), `＋` (U+FF0B), `－` (U+FF0D), `＠` (U+FF20) y los espacios
  Unicode (`\s` y `\p{Z}`, incluido el NBSP U+00A0) antes de un gatillo. Exige el modificador `/u`; con UTF-8
  inválido `preg_match` devuelve `false`: ese caso **se escapa igual** (falla cerrado), y sigue siendo reversible.
- **Media, números.** `ExportadorDaf::fila()` (`app/Services/Inventario/ExportadorDaf.php:227-236`) escribe
  TODO como `StringCell`: no hay celdas numéricas nativas. Entonces la regla va sobre cadenas: una cadena que es
  un número válido no se escapa. `FormulasDePlanilla.php:20` no reconoce `-1e5`, `-1E-3` ni `-.5`. Una cadena
  como `-2+3` o `-A1` sí se escapa.
- **Media, tests.** `tests/Feature/Inventario/ExportadorDafInyeccionDeFormulasTest.php` hablaba de CSV pero solo
  mira el .xlsx, y repetía el patrón de producción. El arquitecto reescribió los textos (dicen qué se prueba y
  qué no) y agregó un test que lee el tipo OOXML de cada celda con un analizador XML (DOM): `t="inlineStr"`,
  sin `<f>` ni `<v>`. **No se usa PhpSpreadsheet**: no está en `composer.json` ni en `composer.lock`, y este
  plan no agrega dependencias. El Reader de openspout no sirve para esto (construye con `Cell::fromValue()`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un arreglo de causa en un punto único de escritura
  (`fila()`) y su inverso en un punto único de lectura (`texto()`): dos funciones puras en una clase de apoyo.
  Hay un solo exportador y un solo lector; no existen 3 casos concretos ni acoplamiento que justifique un patrón.

## Cómo se corren las verificaciones (vale para todas las tareas)

Todo lo pesado pasa por `~/bin/carga-segura inv-e -- …` (prohibido tocar `CARGA_MAX_*`). No se corre la suite
completa: solo los archivos indicados. Los tests usan una base propia (`tools/dev/test-aislado.sh inv_e`).

```bash
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
PEST="~/bin/carga-segura inv-e -- tools/dev/test-aislado.sh inv_e"
EN_IMAGEN='~/bin/carga-segura inv-e -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -w /app -e HOME=/tmp inventario-graneros-app'
```

## Tarea 1

**HECHA en la ronda 1 (commit 8d7bc05). No se rehace; sus reglas las reemplaza la Tarea 3.**

**Clase de apoyo `FormulasDePlanilla`: neutralizar y restaurar.**

Archivo nuevo: `app/Support/Inventario/FormulasDePlanilla.php`.

Contrato (exacto):

```php
<?php

declare(strict_types=1);

namespace App\Support\Inventario;

final class FormulasDePlanilla
{
    /** Antepone `'` si una hoja de cálculo evaluaría $texto como fórmula; si no, lo devuelve igual. */
    public static function neutralizar(string $texto): string;

    /** Inverso exacto de neutralizar(): quita UN apóstrofo inicial, solo si lo sigue un gatillo. */
    public static function restaurar(string $texto): string;
}
```

Reglas (los regex son exactos; sin modificador `/u`, para que un texto con UTF-8 inválido no haga fallar a `preg_match`):

- Número literal, nunca se neutraliza: `/^[+-]?\d+(?:[.,]\d+)?$/`.
- Peligroso (si no es número literal): `/^'*(?:[\t\r]|[ \t\r\n]*[=+\-@])/`. Es decir: cero o más apóstrofos y
  luego TAB o CR, o bien espacios/saltos opcionales seguidos de `=`, `+`, `-` o `@`. Los apóstrofos iniciales
  cuentan para que la operación sea reversible (`'=x` → `''=x` → `'=x`).
- `neutralizar`: número literal → igual; peligroso → `"'".$texto`; el resto → igual.
- `restaurar`: si casa `/^'+(?:[\t\r]|[ \t\r\n]*[=+\-@])/` → `substr($texto, 1)`; si no → igual.
- Funciones puras y estáticas, sin dependencias de Laravel. Docblock de clase que cite CWE-1236 / OWASP CSV
  Injection y explique por qué el apóstrofo es literal (sobrevive al CSV; `quotePrefix` no).

Test de aceptación (ya commiteado por el arquitecto, **no se modifica**):
`tests/Unit/Inventario/FormulasDePlanillaTest.php`.

Verificación:

```bash
# rojo, antes de escribir la clase
bash $S/verificar.sh exportador-csv-injection 1 --rojo "$PEST tests/Unit/Inventario/FormulasDePlanillaTest.php"
# verde
bash $S/verificar.sh exportador-csv-injection 1 "$PEST tests/Unit/Inventario/FormulasDePlanillaTest.php"
```

Salida esperada en verde: `Tests: 74 passed` (0 failed), código de salida 0.

Criterios de aceptación:
- Los 74 casos del test pasan sin tocar el test.
- La clase no importa nada de `Illuminate\…` ni de `OpenSpout\…`.
- Commit local: `git commit --only -- app/Support/Inventario/FormulasDePlanilla.php` con mensaje en español, sin atribución a IA.

## Tarea 2

**HECHA en la ronda 1 (commit 738e41e). No se rehace.**

**El exportador neutraliza toda celda de texto y el lector deshace la neutralización.**

Archivos:
- `app/Services/Inventario/ExportadorDaf.php` — en `fila()` (línea 222), cada `$texto` pasa por
  `FormulasDePlanilla::neutralizar($texto)` antes de decidir `EmptyCell`/`StringCell`. Se aplica a TODA celda que
  escribe el exportador (un solo punto; las cabeceras y la guía son constantes que no empiezan con un gatillo, así
  que no cambian). Se sigue usando `StringCell` explícito: nunca `Row::fromValues()` ni `Cell::fromValue()`.
  Actualizar el docblock de la clase (líneas 25-31) y el de `fila()`: ahora son dos defensas (texto explícito para
  el .xlsx, apóstrofo para el paso por CSV).
- `app/Services/Inventario/Importacion/LectorDePlanillaDeInventario.php` — en `texto()` (línea 290), cuando el
  valor resultante es una cadena, pasa por `FormulasDePlanilla::restaurar()` **antes** del `trim()` de la línea 306
  (orden obligatorio: `'\t=1` → restaurar → `\t=1` → trim → `=1`; al revés el apóstrofo se quedaría). Un comentario
  de una línea que diga por qué.
- No se toca ningún otro archivo de `app/`. No se cambian firmas públicas, ni el orden, nombres o cantidad de hojas
  y columnas.

Tests de aceptación (ya commiteados por el arquitecto, **no se modifican**):
- `tests/Feature/Inventario/ExportadorDafInyeccionDeFormulasTest.php` (nuevo, 4 tests).
- `tests/Feature/Inventario/ExportadorDafTest.php` (el test de `=` ahora espera `'=HYPERLINK(…)`).

Regresión que debe seguir en verde sin tocarla: `tests/Feature/Inventario/IdaYVueltaDafTest.php` y
`tests/Feature/Inventario/Importacion/`.

Verificación:

```bash
# rojo, antes de tocar el exportador (con la Tarea 1 ya hecha)
bash $S/verificar.sh exportador-csv-injection 2 --rojo "$PEST tests/Feature/Inventario/ExportadorDafInyeccionDeFormulasTest.php"
# verde
bash $S/verificar.sh exportador-csv-injection 2 "$PEST tests/Feature/Inventario/ExportadorDafInyeccionDeFormulasTest.php tests/Feature/Inventario/ExportadorDafTest.php tests/Feature/Inventario/IdaYVueltaDafTest.php tests/Feature/Inventario/ExportarInventarioDafTest.php tests/Feature/Inventario/Importacion tests/Unit/Inventario/FormulasDePlanillaTest.php"
```

Salida esperada en verde: 0 failed, código de salida 0.

Criterios de aceptación:
- Los 4 tests nuevos pasan: celdas hostiles (`=1+1`, `+cmd`, `-2+3`, `@SUM(A1)`, `"\t=1"`, `"\r=1"`, DDE) salen
  como texto `inlineStr` con apóstrofo y el original detrás; 0 celdas `<f>`; ninguna celda del libro empieza con
  un gatillo; `-1500`, `-1500,50`, `+56912345678`, `-0.5` salen idénticos; la ida y vuelta devuelve `=1+1` y
  `@SUM(A1)` a la base sin apóstrofo y la segunda exportación es idéntica a la primera.
- Los tests de regresión listados siguen en verde sin modificarlos.
- Commit local: `git commit --only -- app/Services/Inventario/ExportadorDaf.php app/Services/Inventario/Importacion/LectorDePlanillaDeInventario.php`.

## Tarea 3

**Ronda 2: escape reversible, gatillos Unicode y números válidos en `FormulasDePlanilla`.**

Archivos:
- `app/Support/Inventario/FormulasDePlanilla.php`: único archivo con cambio de código.
- `app/Services/Inventario/ExportadorDaf.php` y `app/Services/Inventario/Importacion/LectorDePlanillaDeInventario.php`:
  **solo comentarios**, y solo si quedaron describiendo la regla vieja (por ejemplo «solo si lo sigue un
  gatillo»). Ni una línea de código cambia en ellos: `fila()` ya llama a `neutralizar()` y `texto()` ya llama a
  `restaurar()` antes del `trim()`.
- No se toca ningún archivo de `tests/`, ni `.githooks/`, ni `composer.json`/`composer.lock`, ni el arnés de
  revisión (`~/.claude/skills/…`), ni `.superpowers/…/plan.md`.

Las firmas públicas no cambian (`neutralizar(string): string`, `restaurar(string): string`, estáticas y puras).

Constantes (exactas; reemplazan a `NUMERO_LITERAL`, `PELIGROSO` y `NEUTRALIZADO`):

```php
/** Cadena que es un número válido: signo opcional, decimal con punto o coma, exponente opcional. */
private const string NUMERO = '/^[+-]?(?:\d+(?:[.,]\d+)?|[.,]\d+)(?:[eE][+-]?\d+)?$/D';

/** TAB o CR inicial, o espacios (ASCII o Unicode) opcionales y un gatillo ASCII o de ancho completo. */
private const string GATILLO = '/^(?:[\t\r]|[\s\p{Z}]*[=+\-@\x{FF1D}\x{FF0B}\x{FF0D}\x{FF20}])/u';
```

- `NUMERO` va **sin** `/u` y **con** `/D` (sin `/D`, `$` aceptaría `"-5\n"`).
- `GATILLO` va **con** `/u` (lo exigen `\p{Z}` y `\x{FF1D}`).

Algoritmo (exacto, en este orden):

```php
public static function neutralizar(string $texto): string
{
    // Todo lo que ya empieza con apóstrofo se escapa: es lo que hace reversible a restaurar().
    if (str_starts_with($texto, "'")) {
        return "'".$texto;
    }

    if (preg_match(self::NUMERO, $texto) === 1) {
        return $texto;
    }

    // 1 = gatillo. false = UTF-8 inválido: no se puede analizar y se escapa igual (falla cerrado).
    return preg_match(self::GATILLO, $texto) === 0 ? $texto : "'".$texto;
}

public static function restaurar(string $texto): string
{
    return str_starts_with($texto, "'") ? substr($texto, 1) : $texto;
}
```

Docblock de la clase: se actualiza para decir (a) que el escape es reversible para cualquier texto y por qué
(apóstrofo inicial también se escapa; `restaurar()` quita exactamente uno); (b) que cubre los gatillos de ancho
completo y los espacios Unicode previos; (c) que una cadena que es un número válido no se toca; (d) la
consecuencia aceptada: en la planilla un apóstrofo inicial es siempre marca de texto, así que una planilla ajena
con un apóstrofo literal inicial lo pierde al importar. Los docblocks de los dos métodos se ajustan a lo mismo.
Sigue citando CWE-1236 / OWASP y por qué el apóstrofo es literal.

Tests de aceptación (ya commiteados por el arquitecto en la ronda 2, **no se modifican**):
- `tests/Unit/Inventario/FormulasDePlanillaTest.php`: ida y vuelta de `=1+1`, `'=1+1`, `'hola`, `''x`, `hola` y
  `-5`; ancho completo; espacios Unicode; números válidos (`-5`, `-1.5`, `-1e5`, `-1E-3`, `-.5`); `-2+3` y `-A1`
  escapados; UTF-8 inválido.
- `tests/Feature/Inventario/ExportadorDafInyeccionDeFormulasTest.php`: 6 tests; el tipo de cada celda leído con
  DOM, ancho completo en el .xlsx, números como texto idéntico y la ida y vuelta de los seis textos por el
  importador.

Verificación:

```bash
# rojo, antes de tocar la clase
bash $S/verificar.sh exportador-csv-injection 3 --rojo "$PEST tests/Unit/Inventario/FormulasDePlanillaTest.php tests/Feature/Inventario/ExportadorDafInyeccionDeFormulasTest.php"
# verde
bash $S/verificar.sh exportador-csv-injection 3 "$PEST tests/Unit/Inventario/FormulasDePlanillaTest.php tests/Feature/Inventario/ExportadorDafInyeccionDeFormulasTest.php tests/Feature/Inventario/ExportadorDafTest.php tests/Feature/Inventario/IdaYVueltaDafTest.php tests/Feature/Inventario/ExportarInventarioDafTest.php tests/Feature/Inventario/Importacion"
```

Salida esperada en verde: 0 failed, código de salida 0 (los 2 omitidos de `PlanillaRealTest` son preexistentes).

Criterios de aceptación:
- Todos los tests de los dos archivos de aceptación pasan sin tocarlos, y la regresión listada sigue en verde.
- `restaurar(neutralizar($x)) === $x` para todo `$x` (lo prueban los datasets del test unitario).
- El diff de `ExportadorDaf.php` y `LectorDePlanillaDeInventario.php`, si existe, solo tiene líneas de comentario.
- La clase sigue sin importar nada de `Illuminate\…` ni de `OpenSpout\…`.
- Un solo commit local con `git commit --only -- <rutas tocadas>`, mensaje en español con el porqué, **sin
  atribución a IA** (ni `Co-Authored-By` ni enlaces de sesión).
- Prohibido subir o definir `CARGA_MAX_*`; todo lo pesado va por `~/bin/carga-segura inv-e -- …` tal como está
  en los comandos.

## Verificación final (tarea `final`)

```bash
bash $S/verificar.sh exportador-csv-injection final "$EN_IMAGEN php -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"
bash $S/verificar.sh exportador-csv-injection final "$EN_IMAGEN ./vendor/bin/pint --test app/Support/Inventario/FormulasDePlanilla.php app/Services/Inventario/ExportadorDaf.php app/Services/Inventario/Importacion/LectorDePlanillaDeInventario.php tests/Unit/Inventario/FormulasDePlanillaTest.php tests/Feature/Inventario/ExportadorDafInyeccionDeFormulasTest.php tests/Feature/Inventario/ExportadorDafTest.php"
bash $S/verificar.sh exportador-csv-injection final "red-team-fuzzer ."
bash $S/verificar.sh exportador-csv-injection final "universal-pattern-detector --with-semgrep ."
```

Esperado: PHPStan nivel 8 `[OK] No errors`; Pint sin diferencias; escáneres con salida 0. Si Pint marca un archivo
de `app/`, se corrige con `pint` (sin `--test`) sobre ese archivo y se enmienda en un commit aparte. Si Pint marca
un archivo de `tests/` del arquitecto, se aplica solo el formato (ningún cambio de contenido).

## Fuera de alcance

- Convertir a número celdas que hoy son texto («Equipos exportados») o agregar columnas.
- Otros gatillos fuera de la lista de OWASP y de los cuatro de ancho completo (formas pequeñas `﹦ ﹢ ﹣ ﹫`,
  el signo menos U+2212, caracteres de ancho cero): no se agregan en esta ronda.
- Probar el paso real por CSV con Excel o LibreOffice, y agregar PhpSpreadsheet u otra dependencia para leer el
  .xlsx: los tests leen el XML del libro con DOM.
- Sanear el dato al guardarlo (formularios, API, importador): el dato se guarda tal cual; se neutraliza al exportar.
- El acta de cargo en PDF, la PWA de terreno, Filament y cualquier otro archivo.
- `CHANGELOG.md` (es el historial del scaffold y otro carril lo está editando), README y documentación.
- Dependencias: no se agrega ni se actualiza ningún paquete.
- Push, PR y merge: los hace el arquitecto tras la revisión.

PLAN_LISTO
