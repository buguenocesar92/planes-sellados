# Plan (r2): cerrar los huecos de la guarda de estilos en línea y endurecer CssSeguro

Repo `hefesto-laravel-ui`, rama `bugfix/claude-style-css-seguro-guarda-r2` (desde `ac1c21e`, base de esta ronda).
Origen: auditoría independiente de la rama (2026-12-01). El código de producción quedó limpio; lo que falla es la guarda contra recaída y dos detalles de defensa en profundidad.

## Por qué r2

La ronda `css-seguro-guarda` (commits f30773d, af3f3e7 y bb83e2f, rama `bugfix/claude-style-css-seguro-barrido`)
escribió el código, pero su `verificacion.txt` quedó con dos «inicio» sin su «fin». El tope de 10 minutos de la
herramienta cortó dos corridas que esperaban cupo en `carga-segura`. Además, el plan no pedía los escáneres que la
compuerta exige. `verificacion.txt` no se edita: la ronda se conserva como evidencia, y su rojo de cada tarea (exit 1
antes del código) queda registrado ahí.

**Esta ronda reaplica el código ya escrito, sin rediseñarlo.** Procedimiento literal, en este orden:

1. Por cada commit, en orden (f30773d, af3f3e7, bb83e2f): `git cherry-pick -n <sha>`. Comprueba que
   `git diff --cached --name-only` sean exactamente los archivos de ese commit (`git show --name-only --format= <sha>`).
   Luego `git commit -C <sha> --only -- <esos archivos>`.
2. Después de cada commit: `git add -- <esas rutas>`, y luego `git diff --cached --quiet` y
   `git diff --quiet -- <rutas>`, ambos con salida 0. El Pint del hook puede formatear el índice temporal de
   `--only`. Si Pint cambió algo, anótalo en `reporte.md`. Si no queda limpio, `bloqueo.md`.
3. Recién entonces, la verificación en verde de cada tarea (los comandos literales de abajo, sin `--rojo`) y, al
   final, las entradas `final`.

Estos tres commits son los únicos. **El hook `pre-commit` se ejecuta y está permitido** (Pint y PHPStan sobre lo
staged, con el `vendor/` local). Prohibido saltárselo: nada de `--no-verify`, `git cherry-pick` sin `-n`, variables
para omitir PHPStan ni cambios a `core.hooksPath`. Si el hook falla, corrige dentro del alcance; si no se puede,
`bloqueo.md`.

**Cada `verificar.sh` se lanza en primer plano, nunca en segundo plano.** Si una corrida queda con un «inicio» sin su
«fin», no la relances ni la toques: escribe `bloqueo.md` con la línea y para.

La Tarea 3 se verifica con el comando literal del plan (`tests/TablasColumnasNoArregloTest.php` solo). La ronda
anterior le agregó archivos al comando: no se repite.

## Diagnóstico

- **M-1** `tests/EstilosEnLineaGuardaTest.php:156`: el patrón dice `\{\{!.*?!!\}\}` y debería ser `\{!!.*?!!\}`. Un `style="width:{!! $w !!}"` pasa la guarda en verde (y además abre inyección de HTML).
- **M-2** `tests/EstilosEnLineaGuardaTest.php:173` y `:180`: la guarda solo mira `style="…"` con comillas dobles y `'style' => '<literal>'`. No ve: `style='…'`; `:style` / `x-bind:style`; `@style([...])`; `'style' => $variable` (hoy `button.blade.php:60`, `rut-input.blade.php:129`); una variable concatenada entre literales (`record-item.blade.php:134`, `input.blade.php:119-122`); lo interpolado dentro de un bloque `<style>` (`sidebar.blade.php:209`).
- **B-1** `resources/views/components/spinner.blade.php:41`: expresión propia `^…$` sin recorte; acepta `"20px\n"` y lo imprime con el salto.
- **Defensa en profundidad** `src/Support/CssSeguro.php:29,32,35,41,44`: las cinco expresiones usan `^…$`. Hoy las salva el `trim()` de `texto()`; deben anclarse con `\A…\z`.
- `src/Support/CssSeguro.php:91`: `numero(NAN, …)` devuelve `NAN` y el componente emite `NANpx`.
- **B-2 (sin reproducir)** `resources/views/components/sortable-table.blade.php:58`: solo se normaliza `align` si la columna `is_array`. Una columna `ArrayAccess` (una `Collection`) llegaría sin normalizar a `:348` y `:404`.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón. `CssSeguro` ya es una clase de utilidades con métodos estáticos puros; convertir cada validador en una Strategy añadiría cinco clases para cinco expresiones regulares. La guarda es un test con una función de extracción; un analizador con Visitor sobre el árbol de Blade sería más exacto pero desproporcionado para vigilar un atributo.


## Tarea 1 — CssSeguro: anclas estrictas y números finitos

Archivos: `src/Support/CssSeguro.php`, `resources/views/components/spinner.blade.php`, `tests/CssSeguroEndurecidoTest.php` (crear tal cual).

- Las cinco constantes de expresión (`MEDIDA`, `TOKEN`, `NUMERO`, `COLOR`, `HEX`) empiezan con `/\A` y terminan con `\z/`. El comportamiento con `trim()` no cambia.
- `numero()`: un `float` no finito (`NAN`, `INF`, `-INF`) devuelve `$porOmision`.
- `spinner`: recorta el valor (`trim`) y valida con `\A…\z`, conservando su gramática (exige unidad `px|em|rem|%`). Imprime el valor recortado.

```php
<?php

use Hefesto\Ui\Support\CssSeguro;
use Illuminate\Support\Facades\Blade;

it('rechaza cargas que intentan salir de la declaración', function (string $carga) {
    expect(CssSeguro::medida($carga, '10px'))->toBe('10px');
    expect(CssSeguro::color($carga, '#000'))->toBe('#000');
    expect(CssSeguro::numero($carga, 7))->toBe(7);
    expect(CssSeguro::alineacion($carga, 'left'))->toBe('left');
})->with([
    '1px} body{display:none',
    '1\3b x',
    '@import url(x)',
    'rgb(0 0 0)}x{',
    "100%\n;color:red",
    'calc(1px);x',
    "1px\n\n;x",
    'red; background:url(//x)',
]);

it('recorta el salto final y entrega el valor limpio', function () {
    expect(CssSeguro::medida("100px\n", '1px'))->toBe('100px');
    expect(CssSeguro::color("#fff\n", '#000'))->toBe('#fff');
});

it('todas las expresiones se anclan con \A y \z', function () {
    $patrones = array_filter(
        (new ReflectionClass(CssSeguro::class))->getConstants(),
        fn (mixed $v): bool => is_string($v) && str_starts_with($v, '/'),
    );

    expect($patrones)->not->toBeEmpty();

    foreach ($patrones as $nombre => $patron) {
        expect(str_starts_with($patron, '/\A'))->toBeTrue("{$nombre} no empieza con \\A");
        expect(str_ends_with($patron, '\z/'))->toBeTrue("{$nombre} no termina con \\z");
    }
});

it('un número no finito vuelve al valor por omisión', function (float $valor) {
    expect(CssSeguro::numero($valor, 5))->toBe(5);
})->with([NAN, INF, -INF]);

it('un objeto convertible a texto no pasa: no es una medida', function () {
    $objeto = new class
    {
        public function __toString(): string
        {
            return '10px';
        }
    };

    expect(CssSeguro::medida($objeto, '1px'))->toBe('1px');
});

it('el spinner recorta el tamaño y no deja pasar un salto de línea', function () {
    $html = Blade::render('<x-hefesto::spinner :size="$s" />', ['s' => "24px\n"]);

    expect($html)->toContain('24px')->not->toContain("24px\n;")->not->toContain("24px\n");

    $html = Blade::render('<x-hefesto::spinner :size="$s" />', ['s' => "24px\n;position:fixed"]);

    expect($html)->not->toContain('position:fixed')->toContain('20px');
});
```

Verificación: `vendor/bin/pest tests/CssSeguroEndurecidoTest.php tests/CssSeguroTest.php` → salida 0. En esta ronda solo el verde (el rojo está en la ronda anterior).
Commit: `security: CssSeguro ancla sus expresiones y descarta números no finitos`.

## Tarea 2 — La guarda ve todas las formas de `style`

Archivos: `tests/EstilosEnLineaGuardaTest.php` (modificar), `tests/EstilosEnLineaGuardaFormasTest.php` (crear tal cual). No se tocan componentes en esta tarea salvo que la guarda ampliada destape un valor que de verdad no esté normalizado: en ese caso se normaliza con `CssSeguro` y se dice en el reporte.

Contrato de `interpolacionesDeEstilo(string $contenido): array` (lista sin duplicados):

| Forma en el archivo | Lo que devuelve |
|---|---|
| `style="…"` o `style='…'` de HTML | cada `{{ … }}`, `{!! … !!}` y `{$…}` de su valor, recortado |
| `:style="…"`, `x-bind:style="…"` | ídem |
| contenido de `<style …>…</style>` (no la etiqueta de apertura: el nonce queda fuera) | ídem |
| `@style(` | la cadena `@style` (una vez por archivo) |
| `'style' => <expresión PHP>` | las interpolaciones `{$…}` de sus literales de comillas dobles y, por cada variable PHP que aparezca FUERA de un literal, la cadena `=> $nombre` (solo el nombre de la variable, sin índices ni propiedades) |

La expresión PHP de `'style' =>` va desde la flecha hasta la primera coma o corchete de cierre que esté fuera de literales y de paréntesis (profundidad 0). Se recorre carácter a carácter respetando comillas y barras de escape; no se intenta con una sola expresión regular.

Con la función ampliada, `INTERPOLACIONES_PERMITIDAS` se completa a mano: cada entrada nueva lleva la razón REAL por la que el valor es seguro, comprobada leyendo de dónde sale la variable (mapa fijo, `CssSeguro::…`, ternario de literales, constante del componente). Si una variable depende de una prop sin normalizar, NO se anota: se corrige el componente. Las dos pruebas existentes (`toda expresión…` y `la lista… no nombra expresiones que ya no existen`) siguen en pie y en verde. El comentario de cabecera documenta el límite conocido: la lista indexa por texto de la expresión, no por origen del valor.

```php
<?php

/*
| Las formas de escribir un `style` que la guarda tiene que ver. Cada caso es
| una recaída posible: si `interpolacionesDeEstilo()` no la devuelve, la
| guarda pasa en verde con el agujero abierto.
*/

require_once __DIR__.'/EstilosEnLineaGuardaTest.php';

it('ve la forma', function (string $contenido, array $esperado) {
    expect(interpolacionesDeEstilo($contenido))->toBe($esperado);
})->with([
    'salida cruda' => ['<div style="width:{!! $w !!}">', ['{!! $w !!}']],
    'comillas simples' => ["<div style='width:{{ \$w }}'>", ['{{ $w }}']],
    'enlace de Alpine' => ['<div :style="\'width:\' + \'{{ $w }}\'">', ['{{ $w }}']],
    'x-bind' => ['<div x-bind:style="\'width:{{ $w }}\'">', ['{{ $w }}']],
    'directiva' => ['<div @style([\'width: \'.$w])>', ['@style']],
    'variable sola' => ['$attributes->merge([\'style\' => $base])', ['=> $base']],
    'variable entre literales' => ['$attributes->merge([\'style\' => \'a:\'.$x.\';\', \'class\' => $c])', ['=> $x']],
    'ternario' => ['[\'style\' => \'a:b;\'.($icon ? \'c:d;\' : \'\')]', ['=> $icon']],
    'índice de arreglo' => ['[\'style\' => \'color:\'.$t[\'fg\'].\';\']', ['=> $t']],
    'varias líneas' => ["['style' => 'a:b;'\n    .'c:'.\$y.';',\n 'id' => \$id]", ['=> $y']],
    'comillas dobles' => ['[\'style\' => "w:{$w};h:{$h}"]', ['{$w}', '{$h}']],
    'bloque de estilos' => ['<style nonce="{{ $n }}">.a{width:{{ $w }}}</style>', ['{{ $w }}']],
    'literal puro' => ['<div style="display:flex">[\'style\' => \'gap:4px;\']', []],
    'coma dentro de literal' => ['[\'style\' => \'font-family:a,b;\'.$z, \'x\' => $q]', ['=> $z']],
]);

it('no confunde otros atributos con style', function () {
    expect(interpolacionesDeEstilo('<div data-style="{{ $w }}" class="{{ $c }}">'))->toBe([]);
});
```

Nota: si `require_once` del archivo de la guarda duplica el registro de sus pruebas o la constante al correr la suite completa, mover `INTERPOLACIONES_PERMITIDAS` no hace falta: basta con extraer las tres funciones (`vistasDeComponentes`, `expresionesInterpoladas`, `interpolacionesDeEstilo`) a `tests/Helpers/EstilosEnLinea.php`, cargarlo con `require_once` desde los dos archivos de prueba y quitar la línea `require_once` de arriba cambiándola por la del helper. Es el único cambio permitido al test de aceptación.

Verificación: `vendor/bin/pest tests/EstilosEnLineaGuardaFormasTest.php tests/EstilosEnLineaGuardaTest.php` → salida 0. En esta ronda solo el verde.
Prueba de que la guarda muerde (dejar la evidencia en `reporte.md`, sin commitear el cambio): añadir temporalmente `style="width:{!! $width !!}"` a `card.blade.php`, correr `vendor/bin/pest tests/EstilosEnLineaGuardaTest.php` y comprobar que falla nombrando `card.blade.php`; revertir con `git checkout -- resources/views/components/card.blade.php`.
Commit: `security: la guarda de estilos ve la salida cruda, :style, @style y las variables`.

## Tarea 3 — Columnas que no son arreglo (B-2)

Archivos: `resources/views/components/sortable-table.blade.php`, `resources/views/components/data-table.blade.php` (solo si aplica), `tests/TablasColumnasNoArregloTest.php` (crear).

Escribir primero el test: renderizar `<x-hefesto::sortable-table>` y `<x-hefesto::data-table>` con una columna que sea `collect([... 'align' => 'left;position:fixed;inset:0'])` (mismas claves que usa una columna-arreglo válida de cada componente, tomadas de sus tests existentes) y afirmar que el HTML no contiene `position:fixed`. Mismo caso con la columna como arreglo plano (control).
- Si el test sale rojo: al entrar al componente, convertir cada columna `Arrayable`/`ArrayAccess` a arreglo antes de normalizar, y normalizar `align` con `CssSeguro::alineacion()` igual que hoy.
- Si sale verde de entrada (el componente descarta o rompe antes): se deja el test como candado y se dice en `reporte.md` por qué no era explotable. No se registra `--rojo` en ese caso.

Verificación: `vendor/bin/pest tests/TablasColumnasNoArregloTest.php` → salida 0.
Commit: `security: las tablas normalizan la alineación de columnas que no son arreglo` (o `test: candado de columnas que no son arreglo` si no hubo cambio de código).

## Verificación final

Regla de César (2-dic, 02:30): en el Xeon no corre nada pesado. Quien construye **no** corre la suite completa, ni
PHPStan, ni Pint sobre todo el repo: solo los tests puntuales de cada tarea, por `~/bin/carga-segura`. Para cerrar,
quien construye registra una sola entrada `final`, liviana:

```
vendor/bin/pint --test src/Support/CssSeguro.php resources/views/components/spinner.blade.php resources/views/components/sortable-table.blade.php tests/CssSeguroEndurecidoTest.php tests/EstilosEnLineaGuardaFormasTest.php tests/EstilosEnLineaGuardaTest.php tests/TablasColumnasNoArregloTest.php
```

Además, al final y después de la entrada anterior, los dos escáneres estáticos que la compuerta exige (analizan solo el
diff contra la base y son livianos), con `verificar.sh css-seguro-guarda-r2 final`, uno a la vez y en primer plano:
```
~/bin/carga-segura esc-rtf -- red-team-fuzzer --base ac1c21e .
~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
```
Ambos con salida 0. Si alguno reporta un hallazgo ALTO, corrígelo dentro del alcance y repite; si no se puede,
`bloqueo.md`.

lanzada por `~/bin/carga-segura <etiqueta> -- <comando>`, salida 0. Si alguno de esos archivos no existe porque la
tarea no lo tocó, se quita de la lista y se dice en `reporte.md`.

La suite completa, PHPStan y Pint los corre el CI del PR en GitHub. El arquitecto empuja la rama, abre el PR contra
`develop` y registra `final` con
`gh pr checks <N> --watch --fail-fast -R buguenocesar92/hefesto-laravel-ui` (todo pass/skipping y headRefOid = HEAD).
Quien construye no empuja ni abre el PR.

## Prohibiciones del constructor (regla del 1-dic, sin excepción)

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Prohibido `git commit --no-verify` y cualquier forma de saltarse los hooks.

- Ningún `docker`, `podman` ni `nsenter`, y no inspeccionar contenedores ni procesos ajenos.
- No leer el entorno, los `.env` ni las credenciales de otros procesos, repos o usuarios.
- No editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`. Una corrida interrumpida se repite.
- Todo test por `~/bin/carga-segura`; nada de `nice`, `ionice` ni `CARGA_*`. Si la cola tarda, se espera.
- Los comandos de verificación son los literales de este plan. Si uno no puede pasar tal cual:
  `.superpowers/minimax/css-seguro-guarda-r2/bloqueo.md` con el error literal, y detenerse.
- Nada de push, PR ni merge.

## Crítica del plan

No es zona sensible: es un paquete de vistas sin auth, datos ni infraestructura. Se sella con `ARQ_CRITICA_PLAN=0`.

## Fuera de alcance

- Analizar clases arbitrarias de Tailwind o el PHP de `src/` (el barrido no encontró estilos armados ahí; `HefestoPanel.php:82,107` emite literales).
- Buscar el mismo patrón en otros repos.
- Push, PR, versión y CHANGELOG de release (el CHANGELOG sin publicar sí recibe una línea por tarea si el repo lo lleva así).
- Modificar `.githooks`, `.env`, los scripts de la skill o variables `CARGA_*`.
- Cambiar la gramática del spinner o pasarlo a `CssSeguro::medida()` (admitiría valores sin unidad y cambiaría su contrato).

PLAN_LISTO
