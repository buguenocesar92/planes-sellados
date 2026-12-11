# ui-api-y-docs-coherentes — registro fiel, README generado, documentación veraz y el primer tramo de props en inglés

Carril 8 (el último) de la auditoría `~/Dev/reports/personal/hefesto-ui-auditoria-20261129.md` (H-04, H-13 a H-18).
Repo `hefesto-laravel-ui`, rama `feature/claude-ui-api-y-docs-coherentes` (worktree propio, base `origin/develop`).
Stack leído: PHP ^8.4, illuminate ^13, Pest ^4, Testbench ^11, Livewire 4.4.8 en el vendor (llega con filament ^5.10.1),
Python 3 para `scripts/gen-registry.py`. Convenciones: `DESIGN.md`, `SKILL.md` y la skill `blade-livewire-design`.

> **Este carril corre después de los otros siete y del PR #12 del botón.** Todo `archivo:línea` y todo conteo de este
> plan se midió el 2026-11-30 sobre `develop` + el commit de documentación `832b69a`. Cuando se construya, las líneas
> y los números habrán cambiado: los tests de este plan **calculan** el inventario leyendo el disco, y el constructor
> lo vuelve a generar (Tarea 1, paso 0). Ningún número del diagnóstico se copia a un test ni a un documento.

> **El renombrado se parte en dos, a propósito.** Este plan deja el mecanismo de alias, lo aplica a `nav-grupo` (el
> ejemplo que cita la auditoría) y pone un candado que impide props nuevas en español. Las otras 52 declaraciones en
> español, en 12 componentes, quedan como deuda declarada en un archivo que el candado vigila y van en un carril
> siguiente, `ui-props-alias-resto` (ver «Fuera de alcance»). Motivo: 9 de esos componentes son de sesión, bloqueo y
> agenda, con tests que leen su fuente; meterlos junto con el generador y la documentación haría un plan que no se
> puede revisar.

## Diagnóstico

**Idioma de las props (medido con un lector propio que respeta comentarios y cadenas; ver H-15):**

- 90 componentes, **559 declaraciones de props, 279 nombres distintos**.
- **En inglés o neutras: 504 declaraciones (90,2 %), 231 nombres. En español: 55 declaraciones (9,8 %), 48 nombres**,
  concentradas en 13 componentes: `pantalla-bloqueo` 15 de 17, `sesion-guardia` 8 de 8, `agenda-horas` 8 de 12,
  `plantilla-pantalla` 5 de 15, `ajustes-cuenta` 4 de 23, `nav-grupo` 3 de 3, `nav-menu` 3 de 5,
  `formulario-tramite` 3 de 20, `tabs-ruta` 2 de 4, `data-table` 1, `sortable-table` 1, `record-item` 1, `topbar` 1.
  13 de los 48 nombres mezclan los dos idiomas en la misma palabra (`avisoTitle`, `otroUrl`, `peligroLabel`,
  `requisitosNote`, `renovarUrl`…).
- **Gana el inglés.** Lo usa el 90 % de las declaraciones; `SKILL.md` documenta toda la API en inglés (`title`,
  `system`, `tone`, `active`, `href`); es el idioma de Blade y de Filament; y es la regla del dueño: código y nombres
  en inglés, texto de interfaz en español. `DESIGN.md` §10 («No renombrar props ni tokens. Todo cambio es aditivo»)
  no se contradice: el alias es aditivo, la prop vieja sigue funcionando.
- **Pares que chocan** (el mismo concepto con dos nombres dentro del kit):
  `titulo` (`nav-grupo.blade.php:4`, `pantalla-bloqueo.blade.php:12`) / `title` (18 componentes) ·
  `abierto` (`nav-grupo:7`, `pantalla-bloqueo:6`) / `open` (`accordion-item`) ·
  `icono` (`nav-grupo:10`) / `icon` (6 componentes) ·
  `densidad` / `density` **en el mismo componente** y con valores distintos (`data-table.blade.php:24` `normal|compact`,
  `:32` `comoda|compacta`; `sortable-table.blade.php:40` solo `densidad`) ·
  `etiqueta` (`pantalla-bloqueo:10`) / `label` (30) · `mensaje` (`:13`) / `message` (3) · `nombre` (`:2`) / `name` (23) ·
  `modo` (`:5`) / `mode` (`empty-state`) · `autofoco` (`:18`) / `autofocus` (`pantalla-resultado`) ·
  `nivel` (`nav-menu.blade.php:13`) / `level` (5) · `prefijo` (`nav-menu:14`) / `prefix` (`error-summary`) ·
  `actual` (`nav-menu:9`, `tabs-ruta.blade.php:11`) / `current` (`pagination`, `stepper`, `asistente`) ·
  `accion` con dos significados (`agenda-horas.blade.php:9` es el texto del botón; `pantalla-bloqueo:8` es una URL)
  frente a `action` (4 componentes, siempre URL) · `franja` con dos significados (`agenda-horas:7`, `topbar`).

**El registro pierde props (hallazgo nuevo; explica el «sin verificar» de `docs/PENDIENTE.md:28-29`):**

- `scripts/gen-registry.py:124-134`: `props_de()` parte el bloque por comas **antes** de quitar los comentarios `//`.
  Un comentario de línea con coma (`'titulo', // rótulo del grupo, obligatorio`, `nav-grupo.blade.php:4`) se come la
  prop siguiente. Medido: el registro declara 535 props y el fuente 559; **faltan 24 props en 18 componentes**
  (`nav-grupo` pierde `abierto` e `icono`; `kpi` pierde `label` y `tone`; `pantalla-bloqueo`, `cargo` y `modo`;
  `radio-group`, `value` y `error`; `sesion-guardia`, `duracion`; etc.). El `re.sub(r"//[^\n]*", …)` de la línea 129
  además cortaría una URL (`'https://…'`) escrita como valor por defecto.
- `tests/AlertaRolEIconoTest.php:244-250` declara `rutaDePython()` dentro de un archivo de prueba; otro test que la
  use rompe el candado de `tests/ArchivosDePruebaIndependientesTest.php:174`.

**README y guía (H-13, H-16):**

- `README.md:172-289`: tres tablas escritas a mano. Seis componentes repetidos con props distintas: `stat` (`:179` y
  `:257`), `alert` (`:182`, `:258`), `data-table` (`:188`, `:267`), `modal` (`:196`, `:261`), `toast-host` (`:202`,
  `:266`), `command-palette` (`:248`, `:260`). Además una fila que no es un componente (`--hf-overlay-border`, `:282`).
- `README.md:241` documenta `nav-grupo` con `titulo`, `abierto`, `icono`.
- `README.md:293-294`: «Alpine 3 core (sin plugins)» y «en apps sin Filament, `npm i alpinejs`». El generador
  cuenta hoy 9 componentes con plugin (`x-trap` es del plugin Focus) y la regla del ecosistema es que Alpine llega
  con Livewire y no se instala aparte.
- `README.md:60-68`: la única instalación de CSS documentada usa `@import "tailwindcss"` y `@source` (sintaxis de
  Tailwind v4). `resources/css/hefesto-ui.css` es CSS plano (sin `@import` ni `@font-face`) y
  `resources/css/hefesto-ui-tailwind.css:1-9` dice que es un puente opcional solo para v4.
- `SKILL.md:11`: «El paquete trae 54 componentes» (son 90). `SKILL.md:14-21`: manda a leer
  `vendor/hefesto/laravel-ui/registry.json`, que no existe en un sistema: `registry.json` está en `.gitignore` y
  `/scripts` va con `export-ignore` (`.gitattributes:7`), así que el consumidor tampoco puede generarlo.
  `SKILL.md:176`: dice que `registry.json` sale de `workbench/ejemplos.php`; sale de los componentes.

**`GAP-ANALYSIS` (H-14):**

- `git log --all --diff-filter=D --name-only -- '*GAP*'` y `git log --all -- '*GAP*' '*gap*'`, corridos en el
  worktree sobre las 66 revisiones de todas las ramas, **no devuelven nada**: el archivo nunca estuvo versionado en
  este repositorio. No hay nada que restaurar. Lo mismo pasa con `docs/INVENTORY.md`.
- Lo citan 38 líneas: `README.md:290`, 8 componentes (`modal.blade.php:5`, `pii.blade.php:52`, `stepper:10`,
  `ajustes-cuenta:44`, `pantalla-bloqueo:27`, `input-password:19`, `input:70`, `asistente:38`), 27 archivos de
  `tests/`, `workbench/routes/web.php:14` y `testbench.yaml:1`. `docs/INVENTORY.md` lo citan
  `tests/PatronPestanasTest.php:10`, `tests/AnuncioYResumenTest.php:18,179`, `tests/GrupoDeCasillasTest.php:348` y
  `field.blade.php:8`.
- `README.md:289-290` afirma «Casi todos respetan `prefers-reduced-motion` y tienen `:focus-visible`. Casi, no
  todos: `docs/GAP-ANALYSIS.md` lista los que no». Esa lista no existe. Medido sobre el fuente: de los 58
  componentes que declaran `transition` o `animation`, ninguno usa una duración literal distinta de `0s` fuera de un
  token; las reglas generales las vigilan `tests/FocoVisibleTest.php:36,59` y `tests/MovimientoReducidoEnPanelTest.php`.

**CSP (H-04), leído en el código:**

- 87 bloques `<style>` en 78 componentes, todos con `{!! \Hefesto\Ui\Support\Nonce::attr() !!}`
  (`src/Support/Nonce.php:19-24`; lo vigila `tests/NonceCspEnLineaTest.php`). El nonce sale de `Vite::cspNonce()`.
- **251 atributos `style="…"` estáticos en 53 componentes**, más 2 `:style` de Alpine, más uno en
  `src/Filament/HefestoPanel.php:107`. Un atributo no puede llevar nonce.
- 0 etiquetas `<script>` y 0 manejadores en línea (`onclick=`…) en los componentes. 41 componentes con `x-data`:
  expresiones de Alpine escritas en el HTML (`nav-grupo.blade.php:65-66`, `x-data="{ abierto: … }"` y
  `@click="abierto = ! abierto"`).
- Sin `url(…)`, `data:` ni `@font-face` en los componentes ni en `hefesto-ui.css`.
- `hefesto-scaffold/app/Support/Csp/PoliticaBase.php:36` usa `style-src 'self' 'unsafe-inline'` sin nonce, con el
  comentario «un nonce acá haría que el navegador ignorara `'unsafe-inline'`».
- `vendor/livewire/livewire/config/livewire.php:263`: `'csp_safe' => false` (cambia el Alpine del bundle por su
  versión para CSP estricta). El kit no está escrito para esa versión.
- Ningún documento del paquete dice qué directivas necesita el anfitrión (`grep -n "style-src\|unsafe-eval"` en
  `README.md`, `DESIGN.md`, `SKILL.md` y `docs/`: solo el docblock de `Nonce.php:10`).

**Vocabulario (H-18) e i18n (H-17):**

- Las 127 menciones de «vecino», «funcionario», «mesón» y «municip…» en 41 componentes están **todas en
  comentarios**: fuera de comentarios, 0. Lo que sí llega al usuario: `asistente.blade.php:20`
  (`'submitLabel' => 'Enviar solicitud'`), `formulario-tramite.blade.php:28` (`'Ingresar solicitud'`) y `:24`
  (`'requisitosTitle' => 'Requisitos para ingresar'`). `tests/AsistenteDePasosTest.php:491` afirma el texto
  «Enviar solicitud».
- La vitrina habla de municipio: 55 apariciones de «patente», «contribuyente», «trámite», «vecino», «funcionario» o
  «mesón» en el código de `tests/GeneraVitrinaTest.php` (`ejemplosDeVitrina()` en `:34`, `ejemplosDeDialogo()` en
  `:318`), 16 en 12 de los 41 ejemplos de `workbench/ejemplos.php` y 10 en `SKILL.md`.
- H-17: solo `toast-host` usa `__()`. No hay `lang/`. Queda fuera de alcance, con motivo.

**Consumidores internos y tests que leen fuente (lección 3):**

- `nav-grupo` lo usa `resources/views/components/nav-menu.blade.php:178-183` (`:titulo`, `:icono`, `:abierto`, `:id`),
  `workbench/ejemplos.php:92` y `tests/Helpers/PropsObligatorias.php:15`.
- `tests/NavegacionDeclarativaTest.php:170-203` rinde `nav-grupo` con `titulo="…"` y lee su fuente
  (`:class="{ 'hf-navg--abierto': abierto }"`, `:aria-expanded="abierto`). **No se toca**: es la prueba de que la prop
  vieja sigue funcionando y de que el estado interno de Alpine no cambió.
- `workbench/routes/web.php:55-57` detecta las props obligatorias con una expresión regular sobre el bloque de props.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son un arreglo de causa en un script, un bloque generado en el
  README, un helper estático de 30 líneas que elige entre dos atributos y tres candados de prueba. No hay jerarquía
  de objetos ni interfaces incompatibles que un patrón resuelva; envolver el alias en un Adapter o un Decorator
  agregaría clases sin quitar acoplamiento.

## Tarea 1 — El registro declara todas las props, y un lector en PHP lo comprueba

**Archivos:** `scripts/gen-registry.py`, `tests/Helpers/RegistroDelPaquete.php` (nuevo),
`tests/AlertaRolEIconoTest.php` (solo se borra su `rutaDePython()`, líneas 244-250), `tests/RegistroFielTest.php` (nuevo).

**Paso 0 (antes de escribir nada): inventario al construir.** Con el helper de esta tarea ya escrito, el constructor
deja en `.superpowers/minimax/ui-api-y-docs-coherentes/inventario.md` (no se versiona): número de componentes, total
de declaraciones de props, nombres distintos, y la lista de componentes cuyas props difieren entre el registro y el
fuente **antes** del arreglo. Ese archivo se completa en la Tarea 4 con el idioma. Los números de este plan son de
`develop` + `832b69a`; si difieren, mandan los del inventario.

**Contrato:**

- `props_de()` quita los comentarios `/* … */` y `// …` con un recorrido que distingue cadenas (comillas simples y
  dobles, con escape), **antes** de partir por comas. Un `//` dentro de una cadena no es un comentario.
- Nada más cambia en la salida: mismas claves, mismo orden, mismo JSON. `python3 scripts/gen-registry.py <raíz>
  <salida>` sigue funcionando con dos argumentos (lo llama `tests/AlertaRolEIconoTest.php:273`).
- `rutaDePython()` se muda al helper compartido, sin cambiar su cuerpo.

**Helper (crear `tests/Helpers/RegistroDelPaquete.php`, tal cual):**

```php
<?php

/*
|--------------------------------------------------------------------------
| Lector de props en PHP y arnés del generador del registro
|--------------------------------------------------------------------------
|
| Los usan varios archivos de prueba, así que viven acá (lo exige
| ArchivosDePruebaIndependientesTest). El lector NO comparte código con
| scripts/gen-registry.py a propósito: es la segunda opinión que detecta un
| generador que pierde props.
*/

/** Ruta del binario de python3, o null si esta máquina no lo tiene. */
function rutaDePython(): ?string
{
    $ruta = trim((string) shell_exec('command -v python3 2>/dev/null'));

    return $ruta === '' ? null : $ruta;
}

/** Un documento de la raíz del paquete (README.md, SKILL.md, docs/PENDIENTE.md…). */
function documentoDelPaquete(string $ruta): string
{
    return (string) file_get_contents(dirname(__DIR__, 2).'/'.$ruta);
}

/** El HTML que rinde un Blade sin sus bloques <style> (Blade::render reinicia el bloque de estilos y lo repite). */
function rindeSinEstilos(string $blade, array $datos = []): string
{
    return (string) preg_replace('#<style\b.*?</style>#s', '', \Illuminate\Support\Facades\Blade::render($blade, $datos));
}

/**
 * Corre scripts/gen-registry.py. Devuelve [código de salida, salida de texto].
 *
 * @param  list<string>  $extra  argumentos que van después de <raíz> <salida>
 * @return array{0: int, 1: string}
 */
function correrGeneradorDelRegistro(string $raiz, string $salida, array $extra = []): array
{
    $python = rutaDePython();

    expect($python)->not->toBeNull(
        'No hay python3 en esta máquina: el registro se genera con scripts/gen-registry.py y sin ejecutarlo la prueba no comprobaría nada.'
    );

    $orden = escapeshellarg((string) $python).' '.escapeshellarg(dirname(__DIR__, 2).'/scripts/gen-registry.py')
        .' '.escapeshellarg($raiz).' '.escapeshellarg($salida);

    foreach ($extra as $argumento) {
        $orden .= ' '.escapeshellarg($argumento);
    }

    $lineas = [];
    $codigo = 0;
    exec($orden.' 2>&1', $lineas, $codigo);

    return [$codigo, implode("\n", $lineas)];
}

/**
 * El registro tal como lo escribiría `npm run registro` HOY, leyendo el disco. Una vez por proceso.
 *
 * @return array<string, mixed>
 */
function registroRecienGenerado(): array
{
    static $registro = null;

    if ($registro === null) {
        $salida = sys_get_temp_dir().'/hf-registro-'.bin2hex(random_bytes(6)).'.json';
        [$codigo, $texto] = correrGeneradorDelRegistro(dirname(__DIR__, 2), $salida);

        expect($codigo)->toBe(0, "scripts/gen-registry.py reventó:\n".$texto);

        $registro = json_decode((string) file_get_contents($salida), true, 512, JSON_THROW_ON_ERROR);
        @unlink($salida);
    }

    return $registro;
}

/**
 * Las props que declara el bloque de props de un fuente Blade, en orden, leídas con el
 * tokenizador de PHP (no con expresiones regulares: los comentarios traen comas y «=>»).
 *
 * @return list<array{name: string, required: bool}>
 */
function propsDeclaradasEn(string $fuente): array
{
    $fuente = (string) preg_replace('/\{\{--.*?--\}\}/s', '', $fuente);
    $inicio = strpos($fuente, '@props(');

    if ($inicio === false) {
        return [];
    }

    $tokens = token_get_all('<?php x'.substr($fuente, $inicio + strlen('@props')));
    $ruido = [T_WHITESPACE, T_COMMENT, T_DOC_COMMENT];
    $props = [];
    $nivel = 0;
    $total = count($tokens);

    for ($i = 0; $i < $total; $i++) {
        $token = $tokens[$i];
        $texto = is_array($token) ? $token[1] : $token;

        if ($texto === '(' || $texto === '[') {
            $nivel++;

            continue;
        }

        if ($texto === ')' || $texto === ']') {
            $nivel--;

            if ($nivel === 0) {
                break;
            }

            continue;
        }

        // Nivel 2 = dentro de «([ … ])»: ahí viven las claves del arreglo de props.
        if ($nivel !== 2 || ! is_array($token) || $token[0] !== T_CONSTANT_ENCAPSED_STRING) {
            continue;
        }

        // Solo cuenta la cadena que ABRE un elemento: lo anterior con significado es «[» o «,».
        $antes = $i - 1;
        while ($antes >= 0 && is_array($tokens[$antes]) && in_array($tokens[$antes][0], $ruido, true)) {
            $antes--;
        }
        $previo = is_array($tokens[$antes]) ? $tokens[$antes][1] : $tokens[$antes];

        if ($previo !== '[' && $previo !== ',') {
            continue;
        }

        $despues = $i + 1;
        while ($despues < $total && is_array($tokens[$despues]) && in_array($tokens[$despues][0], $ruido, true)) {
            $despues++;
        }
        $siguiente = $tokens[$despues] ?? '';

        $props[] = [
            'name' => substr($token[1], 1, -1),
            'required' => ! (is_array($siguiente) && $siguiente[0] === T_DOUBLE_ARROW),
        ];
    }

    return $props;
}

/**
 * Las props que declara un componente del paquete.
 *
 * @return list<array{name: string, required: bool}>
 */
function propsDeclaradas(string $componente): array
{
    return propsDeclaradasEn(fuenteDeLaVista($componente));
}
```

(El lector se probó contra los 90 componentes de `develop`: 559 props, cero diferencias con una segunda lectura
independiente.)

**Test (escribirlo primero, tal cual, en `tests/RegistroFielTest.php`):**

```php
<?php

use Illuminate\Support\Facades\File;

/*
 * El registro perdía props: scripts/gen-registry.py partía el bloque de props por comas
 * antes de quitar los comentarios de línea, y un comentario con coma se comía la prop
 * siguiente (24 props en 18 componentes, medido el 2026-11-30). De ese registro sale la
 * tabla del README, así que primero tiene que decir la verdad.
 */

it('el registro nombra las mismas props que declara el fuente de cada componente', function () {
    $porNombre = array_column(registroRecienGenerado()['components'], null, 'name');
    $componentes = array_keys(componentesDelPaquete());

    expect(array_keys($porNombre))->toEqualCanonicalizing($componentes);

    $diferencias = [];

    foreach ($componentes as $nombre) {
        $delFuente = array_column(propsDeclaradas($nombre), 'name');
        $delRegistro = array_column($porNombre[$nombre]['props'], 'name');

        if ($delFuente !== $delRegistro) {
            $diferencias[$nombre] = [
                'faltan en el registro' => array_values(array_diff($delFuente, $delRegistro)),
                'sobran en el registro' => array_values(array_diff($delRegistro, $delFuente)),
            ];
        }
    }

    expect($diferencias)->toBe([]);
});

it('el generador no pierde la prop que sigue a un comentario con coma, ni corta una URL', function () {
    $raiz = sys_get_temp_dir().'/hf-registro-fiel-'.bin2hex(random_bytes(6));
    $salida = $raiz.'/registro.json';
    mkdir($raiz.'/resources/views/components', 0775, true);

    file_put_contents($raiz.'/resources/views/components/demo.blade.php', implode("\n", [
        '@props([',
        "    'first', // rótulo del grupo, obligatorio",
        "    'second' => 'https://ejemplo.test/a,b', // enlace por defecto, con coma y dos barras",
        '    /* un comentario de bloque, con comas => y flechas */',
        "    'third' => ['a' => 1, 'b' => [2, 3]], // arreglo anidado, con comas",
        "    'fourth' => false, // el último, con coma en el comentario",
        '])',
        '<div>{{ $slot }}</div>',
        '',
    ]));

    [$codigo, $texto] = correrGeneradorDelRegistro($raiz, $salida);
    $registro = $codigo === 0 ? json_decode((string) file_get_contents($salida), true, 512, JSON_THROW_ON_ERROR) : null;
    File::deleteDirectory($raiz);

    expect($codigo)->toBe(0, "El generador reventó sobre el componente de prueba:\n".$texto);

    $props = array_column($registro['components'][0]['props'], null, 'name');

    expect(array_keys($props))->toBe(['first', 'second', 'third', 'fourth']);
    expect($props['first']['required'])->toBeTrue();
    expect($props['second']['required'])->toBeFalse();
    expect($props['second']['default'])->toBe('https://ejemplo.test/a,b');
    expect($props['third']['type'])->toBe('array');
    expect($props['fourth']['type'])->toBe('bool');
});

it('el lector en PHP entiende comentarios, cadenas con comas y arreglos anidados', function () {
    $props = propsDeclaradasEn(implode("\n", [
        '{{-- un comentario Blade que nombra @props([\'fantasma\']) --}}',
        '@props([',
        "    'first', // uno, dos",
        "    'second' => 'a, b => c',",
        "    'third' => ['x' => 'y', 'z'],",
        '])',
    ]));

    expect($props)->toBe([
        ['name' => 'first', 'required' => true],
        ['name' => 'second', 'required' => false],
        ['name' => 'third', 'required' => false],
    ]);
});
```

**Verificación:**

- Rojo antes del código: `bash $S/verificar.sh ui-api-y-docs-coherentes 1 --rojo 'vendor/bin/pest tests/RegistroFielTest.php'`
  (los dos primeros tests fallan; el tercero pasa en cuanto existe el helper).
- Verde: `bash $S/verificar.sh ui-api-y-docs-coherentes 1 'vendor/bin/pest tests/RegistroFielTest.php tests/AlertaRolEIconoTest.php tests/ArchivosDePruebaIndependientesTest.php'`
  → todo en verde, 0 fallos.

**Criterios de aceptación:** los tres tests pasan; `AlertaRolEIconoTest` y el candado de archivos independientes
siguen verdes; el JSON del registro solo cambia en que aparecen las props que faltaban.

**Commit:** `fix(registro): el generador ya no pierde la prop que sigue a un comentario con coma`.

## Tarea 2 — El README se genera desde el código, y un candado impide que se desincronice

**Archivos:** `scripts/gen-registry.py`, `package.json` (script `registro`), `README.md`, `SKILL.md`,
`docs/PENDIENTE.md` (la viñeta «`registry.json`… ni se comprobó» de `:28-29` se borra: ahora lo comprueban dos tests),
`tests/ReadmeGeneradoTest.php` (nuevo), `CHANGELOG.md`.

Antes de tocar el README: `grep -rn "README" tests scripts workbench` y revisar cada resultado. Al 2026-11-30 ningún
test lee `README.md` del disco (los que lo nombran lo hacen en comentarios); si eso cambió, se cita en el commit.

**Contrato del generador:**

- Argumento opcional `--readme RUTA`, después de `<raíz> <salida>`. Con él, además de escribir el JSON, reemplaza en
  `RUTA` lo que hay entre la línea `<!-- registro:inicio -->` y la línea `<!-- registro:fin -->`, y nada más. Si falta
  alguno de los dos marcadores, o hay más de un par, sale con código distinto de 0, escribe el motivo y **no toca el
  archivo**. Sin el argumento se comporta igual que hoy.
- `package.json`: `"registro": "python3 scripts/gen-registry.py . registry.json --readme README.md"`.
- Contenido del bloque, determinista (sin fecha, sin versión de git, orden alfabético por nombre):
  una línea `_Generado por \`npm run registro\` desde el código de los componentes: N componentes. No se edita a mano._`,
  una línea en blanco y una tabla `| Componente | Qué es | Props | Ranuras | Alpine |`, con una fila por componente:
  - **Componente:** `` `<x-hefesto::NOMBRE>` `` (la fila empieza exactamente por ``| `<x-hefesto::NOMBRE>` |``).
  - **Qué es:** el campo `description` del registro.
  - **Props:** cada prop como `` `nombre` ``; si es obligatoria agrega ` (obligatoria)`; si su valor por defecto es
    un escalar no vacío de hasta 30 caracteres (y no es `null`) agrega `` = `valor` ``. Separadas por `, `. Sin
    props: `—`.
  - **Ranuras:** los nombres, o `—`. **Alpine:** `—`, `sí`, o `sí + plugin` con el nombre de cada plugin.
  - Todo `|` dentro de una celda se escribe `\|`; ninguna celda lleva salto de línea.
- `registry.json` sigue sin versionarse (`.gitignore` no cambia).

**Contrato del README y de la guía:**

- Las tres tablas escritas a mano de `## Componentes` (hoy `README.md:172-289`) se reemplazan por el bloque generado.
  No queda ninguna fila de componente fuera del bloque. La fila de `--hf-overlay-border` pasa a ser un párrafo bajo
  la tabla, con el mismo texto. Los dos ejemplos Blade (modal y avisos, hoy `:203-219`) se conservan bajo un
  subtítulo `### Ejemplos`.
- Las cifras de componentes del README (`:4`, `:22`) y de `SKILL.md:11` dicen el número real del disco.
- `SKILL.md:14-21`: el inventario que lee quien construye una pantalla en un sistema es la tabla del README que viaja
  en `vendor/hefesto/laravel-ui/README.md`. `registry.json` se genera solo dentro del paquete (`npm run registro`),
  porque `scripts/` no viaja. `SKILL.md:176`: «Correr `npm run registro` (regenera la tabla del README) y agregar un
  ejemplo en `workbench/ejemplos.php` (de ahí sale la vitrina)».
- El párrafo de `README.md:289-295` no se toca en esta tarea (es de la Tarea 3).

**Test (escribirlo primero, tal cual, en `tests/ReadmeGeneradoTest.php`):**

```php
<?php

/*
 * H-13 de la auditoría del 2026-11-29: el README repetía filas con props distintas
 * porque se escribía a mano. Ahora la tabla sale de scripts/gen-registry.py y este
 * archivo es el candado: regenera y compara.
 */

/** [antes, bloque generado, después] del README. */
function partesDelReadmeGenerado(): array
{
    $ok = preg_match(
        '/\A(.*?)^<!-- registro:inicio -->\n(.*?)\n<!-- registro:fin -->$(.*)\z/ms',
        documentoDelPaquete('README.md'),
        $m
    );

    expect($ok)->toBe(1, 'El README no tiene el bloque <!-- registro:inicio --> … <!-- registro:fin -->.');

    return [$m[1], $m[2], $m[3]];
}

/** nombre del componente => lista de sus filas en el bloque generado. */
function filasDelReadmeGenerado(): array
{
    [, $bloque] = partesDelReadmeGenerado();
    preg_match_all('/^\| `<x-hefesto::([a-z0-9-]+)>` \|.*$/m', $bloque, $m, PREG_SET_ORDER);

    $filas = [];

    foreach ($m as $fila) {
        $filas[$fila[1]][] = $fila[0];
    }

    return $filas;
}

it('regenerar el README desde el código no le cambia ni un byte', function () {
    $raiz = dirname(__DIR__);
    $copia = sys_get_temp_dir().'/hf-readme-'.bin2hex(random_bytes(6)).'.md';
    $registro = sys_get_temp_dir().'/hf-registro-'.bin2hex(random_bytes(6)).'.json';
    copy($raiz.'/README.md', $copia);

    [$codigo, $texto] = correrGeneradorDelRegistro($raiz, $registro, ['--readme', $copia]);
    $regenerado = (string) file_get_contents($copia);
    @unlink($copia);
    @unlink($registro);

    expect($codigo)->toBe(0, "El generador reventó:\n".$texto);
    expect($regenerado === documentoDelPaquete('README.md'))->toBeTrue(
        'El README quedó atrás del código: corre `npm run registro` y commitea el README.'
    );
});

it('cada componente tiene exactamente una fila, y ninguna fuera del bloque generado', function () {
    [$antes, , $despues] = partesDelReadmeGenerado();
    $filas = filasDelReadmeGenerado();

    expect(array_keys($filas))->toEqualCanonicalizing(array_keys(componentesDelPaquete()));
    expect(array_keys(array_filter($filas, fn (array $f) => count($f) !== 1)))->toBe([]);
    expect(preg_match('/^\|\s*`<x-hefesto::/m', $antes.$despues))->toBe(
        0,
        'Hay filas de componentes escritas a mano fuera del bloque generado: así volvieron las filas repetidas.'
    );
    expect(substr_count(documentoDelPaquete('README.md'), '<!-- registro:inicio -->'))->toBe(1);
});

it('la fila de cada componente nombra todas las props que declara su fuente', function () {
    $filas = filasDelReadmeGenerado();
    $faltan = [];

    foreach (array_keys(componentesDelPaquete()) as $nombre) {
        foreach (array_column(propsDeclaradas($nombre), 'name') as $prop) {
            if (! str_contains($filas[$nombre][0] ?? '', '`'.$prop.'`')) {
                $faltan[] = $nombre.'.'.$prop;
            }
        }
    }

    expect($faltan)->toBe([]);
});

it('las cifras de componentes que citan el README y SKILL.md son las del disco', function (string $documento) {
    $real = count(componentesDelPaquete());

    preg_match_all('/\b(\d+) (?:componentes|vistas en `resources)/u', documentoDelPaquete($documento), $m);

    expect($m[1])->not->toBeEmpty("{$documento} ya no dice cuántos componentes trae el paquete.");
    expect(array_values(array_unique(array_map('intval', $m[1]))))->toBe(
        [$real],
        "{$documento} cita una cifra de componentes que no es la del disco ({$real})."
    );
})->with(['README.md', 'SKILL.md']);

it('sin marcadores el generador se niega y no toca el archivo', function () {
    $copia = sys_get_temp_dir().'/hf-readme-'.bin2hex(random_bytes(6)).'.md';
    $registro = sys_get_temp_dir().'/hf-registro-'.bin2hex(random_bytes(6)).'.json';
    file_put_contents($copia, "# Sin bloque\n");

    [$codigo] = correrGeneradorDelRegistro(dirname(__DIR__), $registro, ['--readme', $copia]);
    $despues = (string) file_get_contents($copia);
    @unlink($copia);
    @unlink($registro);

    expect($codigo)->not->toBe(0);
    expect($despues)->toBe("# Sin bloque\n");
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-api-y-docs-coherentes 2 --rojo 'vendor/bin/pest tests/ReadmeGeneradoTest.php'`
- Verde: `bash $S/verificar.sh ui-api-y-docs-coherentes 2 'vendor/bin/pest tests/ReadmeGeneradoTest.php tests/RegistroFielTest.php tests/AlertaRolEIconoTest.php tests/ArchivosDePruebaIndependientesTest.php'`
  → todo verde.
- `bash $S/verificar.sh ui-api-y-docs-coherentes 2 'npm run registro && git diff --exit-code README.md'` → sin diferencias
  (correr el generador sobre el README ya commiteado no lo cambia).

**Criterios de aceptación:** los tests pasan; el README tiene una sola tabla de componentes y sale del generador; un
cambio de props en cualquier componente sin correr `npm run registro` deja la suite en rojo.

**Commit:** `docs(readme): la tabla de componentes se genera desde el código y un test la vigila`.

## Tarea 3 — La documentación dice lo que el código cumple: `GAP-ANALYSIS`, CSP medida y requisitos

**Archivos:** `README.md`, `DESIGN.md` (§1 y §7: una frase que remite a la sección de CSP del README), `SKILL.md`
(no en esta tarea salvo que cite un documento inexistente), `docs/PENDIENTE.md`, `src/Support/Nonce.php` (solo el
docblock), `tests/DocumentacionVerazTest.php` (nuevo), `tests/CspDelKitNavegadorTest.php` (nuevo),
`tests/navegador/csp-del-kit.py` (nuevo), `CHANGELOG.md`.

**Contrato — documentos citados (H-14):**

- `GAP-ANALYSIS.md` **no se restaura** (nunca estuvo en la historia de este repositorio) y **no se crea un archivo
  de relleno**. Se reemplaza por `docs/PENDIENTE.md`, que gana la sección
  `## Documentos citados que no están en este repositorio`. Ahí se listan, cada uno entre comillas invertidas,
  `docs/GAP-ANALYSIS.md` y `docs/INVENTORY.md`, con tres frases: eran documentos de trabajo del origen del kit; nunca
  se versionaron acá (`git log --all` no los encuentra); las «fichas» que nombran los comentarios de componentes y
  tests son procedencia histórica, y lo que hoy está abierto vive en `docs/PENDIENTE.md`.
- Los comentarios de los 8 componentes y de los 27 archivos de `tests/` **no se editan**.
- `README.md:289-292` deja de nombrar `GAP-ANALYSIS` y de prometer una lista. Dice lo que es cierto: las reglas de
  foco visible y de movimiento reducido las vigila la suite (`tests/FocoVisibleTest.php`,
  `tests/MovimientoReducidoEnPanelTest.php`) y lo que queda abierto está en `docs/PENDIENTE.md`.
- `README.md`, `DESIGN.md` y `SKILL.md` no citan ningún `docs/*.md` que no exista.

**Contrato — CSP (H-04).** Sección nueva `## Política de seguridad de contenido (CSP)` en `README.md`, corta, con
esto y nada más:

1. Qué emite el kit: bloques `<style>` con el nonce de `Vite::useCspNonce()` cuando el anfitrión lo configura;
   atributos `style="…"` en línea, que no pueden llevar nonce; ningún `<script>` ni manejador en línea; expresiones
   de Alpine en el HTML (`x-data`, `x-on`).
2. Qué necesita hoy el anfitrión, en dos opciones para los estilos:
   **(a)** `style-src 'self' 'unsafe-inline'` **sin** nonce ni hash en esa directiva (es lo que hace
   `hefesto-scaffold`); o **(b)** `style-src 'self' 'nonce-…'` más `style-src-attr 'unsafe-inline'`.
   Con un nonce en `style-src` y sin `style-src-attr`, el navegador ignora `'unsafe-inline'` y descarta los
   atributos `style`: los componentes quedan sin maquetación.
3. Para los scripts: el kit no agrega ninguno, pero sus expresiones de Alpine necesitan `'unsafe-eval'` en
   `script-src` con el Alpine normal que trae Livewire. La opción `csp_safe` de Livewire cambia ese Alpine por otro
   para el que el kit **no está escrito ni probado**.
4. Lo que el kit **no** promete: funcionar con una CSP que prohíba los estilos en línea en atributos. Pasar el
   estilo base a clases es trabajo pendiente y se anota en `docs/PENDIENTE.md`.
5. En qué navegador se midió (el que corra el banco de abajo, con su versión). No se menciona ningún navegador que
   el banco no haya abierto.

`src/Support/Nonce.php`: el docblock agrega una línea: el nonce cubre los bloques `<style>`, no los atributos
`style`; remite a la sección del README. `DESIGN.md` §1 y §7: una frase cada uno con la misma remisión.

**Contrato — requisitos (H-16):**

- `README.md:60-68`: se agrega la instalación sin Tailwind v4 (la hoja `hefesto-ui.css` es CSS plano: se importa o se
  enlaza sola) y se dice que `hefesto-ui-tailwind.css` es un puente opcional solo para Tailwind v4.
- `README.md:293-295`: se quita `npm i alpinejs`. Alpine es el que trae Livewire; el kit no se instala en una
  aplicación sin Livewire. Se quita «(sin plugins)»: la columna «Alpine» de la tabla generada dice qué componente
  usa el plugin Focus.

**Banco de navegador (lección 9; patrón de `tests/navegador/rotulo-del-atajo.py` + `tests/RotuloDelAtajoTest.php:388-470`).**
El banco es estático, en `build/csp-del-kit/`, una página por política, con la política en un
`<meta http-equiv="Content-Security-Policy">`. `tests/navegador/csp-del-kit.py` **solo mide e imprime**; las
expectativas están en el test de Pest. Por cada página imprime una línea
`NOMBRE: atributos=si|no bloques=si|no alpine=si|no`:

- `atributos`: el botón `#sonda-boton` tiene un atributo `style` no vacío (si no, la medición es vacía y el script
  sale con 1) y `element.style.length > 0` (el navegador aplicó sus declaraciones).
- `bloques`: todo `<style>` dentro de `<main>` tiene `sheet` distinto de `null` y al menos una regla; debe haber al
  menos uno (si no, sale con 1).
- `alpine`: tras un clic en `#sonda-alpine` y 300 ms, su texto es `1`.
- Chromium siempre; `--navegadores chromium,firefox` si se pide. Imprime además `navegador: NOMBRE VERSIÓN`.
  Cada navegador se cierra en un `finally`; un `TimeoutError` es fallo (código 1); banco ausente, código 2.
  Los errores de consola por violación de CSP son lo que se mide: no cuentan como fallo.

**Si alguna línea medida no coincide con la esperada del test, el constructor no ajusta el test ni redacta el README
a ojo: escribe `bloqueo.md` con las cuatro líneas medidas y se detiene en esta tarea.**

**Test estático (escribirlo primero, tal cual, en `tests/DocumentacionVerazTest.php`):**

```php
<?php

/*
 * H-04, H-14 y H-16 de la auditoría del 2026-11-29: el README citaba un documento que
 * no existe, no decía qué CSP necesita el kit y mandaba a instalar Alpine aparte.
 */

/** Las rutas `docs/ALGO.md` que cita un texto. */
function documentosCitadosEn(string $texto): array
{
    preg_match_all('#docs/[A-Za-z0-9_.-]+\.md#', $texto, $m);

    return array_values(array_unique($m[0]));
}

/** La sección de CSP del README, sin su título. */
function seccionDeCspDelReadme(): string
{
    $ok = preg_match(
        '/^## Política de seguridad de contenido \(CSP\)\n(.*?)(?=^## |\z)/ms',
        documentoDelPaquete('README.md'),
        $m
    );

    expect($ok)->toBe(1, 'El README no tiene la sección «## Política de seguridad de contenido (CSP)».');

    return $m[1];
}

it('todo docs/*.md citado existe, o PENDIENTE.md declara que no está en este repositorio', function () {
    $raiz = dirname(__DIR__);

    $ok = preg_match(
        '/^## Documentos citados que no están en este repositorio\n(.*?)(?=^## |\z)/ms',
        documentoDelPaquete('docs/PENDIENTE.md'),
        $seccion
    );
    expect($ok)->toBe(1, 'docs/PENDIENTE.md no tiene la sección «Documentos citados que no están en este repositorio».');

    preg_match_all('#`(docs/[A-Za-z0-9_.-]+\.md)`#', $seccion[1], $d);
    $declarados = array_values(array_unique($d[1]));

    $archivos = array_merge(glob($raiz.'/*.md') ?: [], [$raiz.'/testbench.yaml']);

    foreach (['docs', 'resources', 'src', 'tests', 'workbench'] as $carpeta) {
        $recorrido = new RecursiveIteratorIterator(
            new RecursiveDirectoryIterator($raiz.'/'.$carpeta, FilesystemIterator::SKIP_DOTS)
        );

        foreach ($recorrido as $archivo) {
            if ($archivo->isFile() && in_array($archivo->getExtension(), ['php', 'md', 'py', 'css', 'js', 'yaml'], true)) {
                $archivos[] = $archivo->getPathname();
            }
        }
    }

    $citados = [];

    foreach ($archivos as $ruta) {
        // Quien declara la deuda y este candado nombran los documentos sin citarlos.
        if ($ruta === $raiz.'/docs/PENDIENTE.md' || $ruta === __FILE__) {
            continue;
        }

        foreach (documentosCitadosEn((string) file_get_contents($ruta)) as $documento) {
            $citados[$documento][] = substr($ruta, strlen($raiz) + 1);
        }
    }

    $huerfanos = array_filter(
        $citados,
        fn (string $documento) => ! is_file($raiz.'/'.$documento) && ! in_array($documento, $declarados, true),
        ARRAY_FILTER_USE_KEY
    );
    expect($huerfanos)->toBe([]);

    foreach ($declarados as $documento) {
        expect(is_file($raiz.'/'.$documento))->toBeFalse("{$documento} ya existe: sácalo de la sección de PENDIENTE.md.");
        expect(isset($citados[$documento]))->toBeTrue("Nadie cita ya {$documento}: sácalo de la sección de PENDIENTE.md.");
    }

    foreach (['README.md', 'DESIGN.md', 'SKILL.md'] as $guia) {
        $rotos = array_values(array_filter(
            documentosCitadosEn(documentoDelPaquete($guia)),
            fn (string $documento) => ! is_file($raiz.'/'.$documento)
        ));
        expect($rotos)->toBe([], "{$guia} manda a leer un documento que no existe.");
    }
});

it('la sección de CSP del README exige lo que el código necesita hoy', function () {
    $csp = seccionDeCspDelReadme();
    $conEstiloEnLinea = 0;
    $conAlpine = 0;
    $conScript = [];
    $conManejador = [];

    foreach (array_keys(componentesDelPaquete()) as $nombre) {
        $fuente = (string) preg_replace('/\{\{--.*?--\}\}/s', '', fuenteDeLaVista($nombre));
        $fuente = (string) preg_replace('#/\*.*?\*/#s', '', $fuente);

        $conEstiloEnLinea += (int) (bool) preg_match('/(?<![:\w.-])style="/', $fuente);
        $conAlpine += (int) str_contains($fuente, 'x-data');

        if (preg_match('/<script\b/i', $fuente)) {
            $conScript[] = $nombre;
        }

        if (preg_match('/\son[a-z]+="/', $fuente)) {
            $conManejador[] = $nombre;
        }
    }

    // El README promete «ningún <script> ni manejador en línea»: si esto cambia, la sección miente.
    expect($conScript)->toBe([]);
    expect($conManejador)->toBe([]);

    // Mientras haya atributos style y expresiones de Alpine, el README tiene que pedir estas dos cosas.
    // Si algún día el conteo llega a cero, este test cae para que la sección se reescriba, no para borrarlo.
    expect($conEstiloEnLinea)->toBeGreaterThan(0, 'Ya ningún componente escribe style="…": reescribe la sección de CSP.');
    expect($conAlpine)->toBeGreaterThan(0, 'Ya ningún componente usa x-data: reescribe la sección de CSP.');

    expect(str_contains($csp, "style-src-attr 'unsafe-inline'"))->toBeTrue('Falta la directiva style-src-attr.');
    expect(str_contains($csp, "style-src 'self' 'unsafe-inline'"))->toBeTrue('Falta la opción sin nonce en style-src.');
    expect(str_contains($csp, "'unsafe-eval'"))->toBeTrue('Falta decir que las expresiones de Alpine piden unsafe-eval.');
    expect(str_contains($csp, 'csp_safe'))->toBeTrue('Falta decir que el kit no está probado con csp_safe de Livewire.');
    expect(str_contains($csp, 'Vite::useCspNonce'))->toBeTrue('Falta decir de dónde sale el nonce de los <style>.');
});

it('el README no manda a instalar Alpine aparte, no niega los plugins que el kit usa y no cita GAP-ANALYSIS', function () {
    $readme = documentoDelPaquete('README.md');

    expect(str_contains($readme, 'npm i alpinejs') || str_contains($readme, 'npm install alpinejs'))->toBeFalse(
        'Alpine llega con Livewire: no se instala aparte.'
    );
    expect(str_contains($readme, 'GAP-ANALYSIS'))->toBeFalse('El README sigue citando un documento que no existe.');

    $conPlugin = array_filter(
        array_keys(componentesDelPaquete()),
        fn (string $nombre) => str_contains(fuenteDeLaVista($nombre), 'x-trap')
    );

    if ($conPlugin !== []) {
        expect(str_contains($readme, '(sin plugins)'))->toBeFalse('Hay componentes con x-trap: el README no puede decir «sin plugins».');
    }

    expect(str_contains($readme, 'hefesto-ui-tailwind.css'))->toBeTrue('Falta decir que el puente de Tailwind v4 es opcional.');
});
```

**Test de navegador (escribirlo primero, tal cual, en `tests/CspDelKitNavegadorTest.php`):**

```php
<?php

use Illuminate\Support\Facades\Blade;
use Illuminate\Support\Facades\Vite;

/*
 * H-04: lo que la sección de CSP del README afirma se mide en un navegador, no se deduce.
 * Una página por política; tests/navegador/csp-del-kit.py mide e imprime, y acá está lo esperado.
 */

/** El Python del entorno de la reja (`npm run a11y:instalar`), o null si no está. */
function pythonDelBancoDeCsp(): ?string
{
    $ruta = __DIR__.'/../.venv-a11y/bin/python';

    return is_executable($ruta) ? $ruta : null;
}

/** nombre de la página => [política de su <meta>, línea que el banco debe medir]. */
function politicasDelBancoDeCsp(): array
{
    $n = "'nonce-banco'";

    return [
        'sin-nonce-en-estilos' => [
            "default-src 'none'; style-src 'unsafe-inline'; script-src {$n} 'unsafe-eval'",
            'atributos=si bloques=si alpine=si',
        ],
        'nonce-en-estilos' => [
            "default-src 'none'; style-src {$n} 'unsafe-inline'; script-src {$n} 'unsafe-eval'",
            'atributos=no bloques=si alpine=si',
        ],
        'nonce-mas-style-src-attr' => [
            "default-src 'none'; style-src {$n}; style-src-attr 'unsafe-inline'; script-src {$n} 'unsafe-eval'",
            'atributos=si bloques=si alpine=si',
        ],
        'sin-unsafe-eval' => [
            "default-src 'none'; style-src {$n}; style-src-attr 'unsafe-inline'; script-src {$n}",
            'atributos=si bloques=si alpine=no',
        ],
    ];
}

it('genera el banco de CSP en build/csp-del-kit/', function () {
    $alpine = fuenteDeAlpine();

    if ($alpine === null) {
        $this->markTestSkipped('Sin node_modules (npm install) el banco sale sin Alpine: se salta, no se da por hecho.');
    }

    $dir = __DIR__.'/../build/csp-del-kit';

    if (! is_dir($dir)) {
        mkdir($dir, 0775, true);
    }

    Vite::useCspNonce('banco');

    // El botón es la sonda de estilos: trae atributo style y su bloque <style> con nonce.
    // La segunda sonda es una expresión de Alpine en el HTML, la misma forma que usan los componentes.
    $piezas = Blade::render('<x-hefesto::button id="sonda-boton">Guardar</x-hefesto::button>')
        .'<button type="button" id="sonda-alpine" x-data="{ n: 0 }" x-on:click="n++" x-text="n">0</button>';

    expect(str_contains($piezas, '<style nonce="banco">'))->toBeTrue('El botón no emitió su <style> con el nonce del banco.');

    foreach (politicasDelBancoDeCsp() as $nombre => [$politica]) {
        $pagina = '<!doctype html><html lang="es" data-hf-theme="light"><head><meta charset="utf-8">'
            .'<meta http-equiv="Content-Security-Policy" content="'.e($politica).'">'
            .'<meta name="viewport" content="width=device-width,initial-scale=1">'
            .'<title>Banco de CSP — '.$nombre.'</title>'
            .'<style nonce="banco">'.cssHefestoUi().'</style></head>'
            .'<body><main>'.$piezas.'</main><script nonce="banco">'.$alpine.'</script></body></html>';

        file_put_contents($dir.'/'.$nombre.'.html', $pagina);

        expect(is_file($dir.'/'.$nombre.'.html'))->toBeTrue('No se escribió el banco '.$nombre.'.');
    }
});

it('en Chromium: qué deja pasar y qué bloquea cada política', function () {
    $python = pythonDelBancoDeCsp();

    if ($python === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) no hay Chromium: la medición se salta, no se da por hecha.');
    }

    if (fuenteDeAlpine() === null) {
        $this->markTestSkipped('Sin node_modules (npm install) el banco no existe: se salta, no se da por hecho.');
    }

    $lineas = [];
    $codigo = 0;

    exec(
        escapeshellarg($python).' '.escapeshellarg(__DIR__.'/navegador/csp-del-kit.py').' '
        .escapeshellarg(__DIR__.'/../build/csp-del-kit').' 2>&1',
        $lineas,
        $codigo,
    );

    expect($codigo)->toBe(0, "El banco de CSP no pudo medir:\n".implode("\n", $lineas));

    foreach (politicasDelBancoDeCsp() as $nombre => [, $esperado]) {
        expect(in_array($nombre.': '.$esperado, $lineas, true))->toBeTrue(
            "Con la política «{$nombre}» se esperaba «{$esperado}». Medido:\n".implode("\n", $lineas)
        );
    }
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-api-y-docs-coherentes 3 --rojo 'vendor/bin/pest tests/DocumentacionVerazTest.php'`
- Verde: `bash $S/verificar.sh ui-api-y-docs-coherentes 3 'vendor/bin/pest tests/DocumentacionVerazTest.php tests/CspDelKitNavegadorTest.php tests/ReadmeGeneradoTest.php tests/NonceCspEnLineaTest.php'`
  → todo verde y **sin tests saltados en `CspDelKitNavegadorTest`** (el entorno `.venv-a11y` debe estar instalado en el
  worktree; un test saltado no cuenta como medición).
- `bash $S/verificar.sh ui-api-y-docs-coherentes 3 './vendor/bin/phpstan analyse --memory-limit=2G'` → sin errores
  (se tocó `src/Support/Nonce.php`).

**Criterios de aceptación:** los tests pasan; las cuatro líneas del banco coinciden con lo esperado; la sección de CSP
nombra solo navegadores que el banco abrió; ningún proceso de navegador queda vivo.

**Commit:** `docs(csp): el README dice qué CSP necesita el kit, medido en navegador, y deja de citar documentos que no existen`.

## Tarea 4 — Alias deprecados: el mecanismo, `nav-grupo` en inglés y el candado de idioma

**Archivos:** `src/Support/PropAlias.php` (nuevo), `resources/views/components/nav-grupo.blade.php`,
`resources/views/components/nav-menu.blade.php` (el consumidor interno, hoy `:178-183`), `scripts/gen-registry.py`,
`workbench/ejemplos.php` (hoy `:92`), `tests/Helpers/PropsObligatorias.php` (hoy `:15`),
`tests/Helpers/RegistroDelPaquete.php` (se agrega `aliasDeprecados()`), `tests/AliasDePropsTest.php` (nuevo),
`tests/IdiomaDePropsTest.php` (nuevo), `tests/Fixtures/vocabulario-de-props.txt` (nuevo, generado al construir),
`tests/Fixtures/props-en-espanol.php` (nuevo, generado al construir), `README.md` (regenerado), `DESIGN.md` §10,
`docs/PENDIENTE.md`, `CHANGELOG.md`.

`tests/NavegacionDeclarativaTest.php` **no se toca**: sigue usando `titulo="…"` y leyendo el fuente, y tiene que
pasar tal como está. Si el carril de iconos ya cambió `icono` en `nav-grupo`, este contrato se aplica sobre lo que
haya: la prop en español que exista gana su nombre en inglés por alias; no se rehace lo que ese carril decidió.

**Contrato de `Hefesto\Ui\Support\PropAlias` (clase `final`, solo métodos estáticos):**

```php
/**
 * @param  array<string, mixed>  $given  $attributes->getAttributes() tomado ANTES del bloque de props
 */
public static function resolve(
    string $component, array $given,
    string $name, mixed $value,
    string $deprecated, mixed $deprecatedValue,
    bool $required = false,
): mixed;

/** Olvida qué avisos ya se dieron en este proceso (para las pruebas). */
public static function forget(): void;
```

1. De `$given` solo se miran las **claves** (qué escribió el consumidor), nunca los valores: el atributo enlazado
   llega ahí ya escapado y usarlo lo escaparía dos veces. Una prop «vino» si `$given` tiene la clave con su nombre o
   con su forma kebab (`expiresAt` / `expires-at`) **y** su valor recibido no es `null`. Un `null` explícito cuenta
   como no pasada, igual que hoy en todo el kit.
2. Si vino la nueva: devuelve `$value`. Si no, y vino la vieja: avisa y devuelve `$deprecatedValue`. Si no vino
   ninguna y `$required` es verdadero: lanza `InvalidArgumentException` con el mensaje
   `<x-hefesto::COMPONENTE> necesita la prop «NOMBRE».`. Si no: devuelve `$value` (el valor por defecto declarado).
3. Por qué mirar las claves y no las variables: el bloque de props de Blade conserva una variable que ya exista en
   el ámbito (lo documentan `error-summary.blade.php:15` y `asistente.blade.php:265`). Un anfitrión que comparte
   `title` con todas las vistas haría que la prop nueva «pareciera» pasada y le ganara a la vieja.
4. El aviso: `Log::warning()` con **un solo argumento**, el texto
   `hefesto-ui: la prop «VIEJA» de <x-hefesto::COMPONENTE> está obsoleta; usa «NUEVA».`. Solo si
   `app()->environment('local', 'testing')`; en cualquier otro entorno no se escribe nada. Una vez por par
   componente-prop y por proceso (en Octane, una vez por worker). El aviso nunca lanza ni cambia el resultado. No se
   usa `trigger_error`.

**Contrato del componente con alias (el patrón que copiará el carril siguiente):**

- Primera línea del archivo, antes del bloque de props: `@php $hfDadas = $attributes->getAttributes(); @endphp`.
- En el bloque de props, la prop nueva conserva el valor por defecto real (`'open' => false`, `'icon' => null`); una
  prop nueva obligatoria se declara `=> null` y la obligatoriedad la impone `required: true`. La prop vieja queda
  declarada con `=> null` y un comentario `// obsoleta: usar NUEVA`.
- Justo después, en el bloque `@php` existente, una llamada por alias, **escrita en una sola línea y con esta forma
  exacta** (el generador y los tests la leen con una expresión regular):
  `$titulo = \Hefesto\Ui\Support\PropAlias::resolve('nav-grupo', $hfDadas, 'title', $title, 'titulo', $titulo, required: true);`
- La variable interna conserva su nombre (`$titulo`, `$abierto`, `$icono`): el resto del componente, el estado de
  Alpine (`abierto`) y las clases CSS (`hf-navg--abierto`) **no cambian**. No se escribe `??` sobre una prop: el
  generador cuenta cada `$x ??` como una ranura.
- `nav-grupo`: `titulo` → `title` (obligatoria), `abierto` → `open`, `icono` → `icon`.
- `nav-menu` pasa a `nav-grupo` las props nuevas (`:title`, `:icon`, `:open`). Las claves del árbol de datos
  (`'etiqueta'`, `'icono'`, `'abierto'`) no cambian.
- `workbench/ejemplos.php` y `tests/Helpers/PropsObligatorias.php` usan `title="…"`.
- Riesgo que se declara en `CHANGELOG.md`: `title` deja de ser un atributo HTML en `nav-grupo` (lección 2). Quien le
  pasaba `titulo="…"` junto con un `title="…"` de ayuda emergente verá ese texto como rótulo. Ningún consumidor
  interno lo hace.

**Contrato del registro y del README:** cada prop del registro gana `deprecated` (bool) y `replacedBy` (nombre o
`null`), leídos de la llamada `PropAlias::resolve(...)` del fuente; la prop nueva con `required: true` sale con
`"required": true`. En la celda «Props» de la tabla, las obsoletas van al final: `` · obsoletas: `titulo` → `title` ``.

**Contrato del candado de idioma (los dos archivos se generan al construir, no se copian del plan):**

- `tests/Fixtures/vocabulario-de-props.txt`: una palabra por línea, en minúsculas, ordenada y sin repetir. Son los
  trozos (un nombre camelCase se corta en sus palabras) de todas las props vigentes que están en inglés o son
  términos técnicos universales (`csrf`, `href`, `url`, `id`, `src`, `mb`, `enctype`, `maxlength`, `describedby`…).
- `tests/Fixtures/props-en-espanol.php`: `return ['componente' => ['prop', …], …];` con la deuda: toda prop vigente
  que lleve algún trozo fuera del vocabulario. Hoy serían 52 declaraciones en 12 componentes; la cifra real sale del
  inventario.
- Regla para una palabra que no está en la lista de piso del test: entra al vocabulario solo si es inglés o técnica;
  si es español, su prop va a la deuda. Las dudosas se anotan en `inventario.md` bajo «dudosas» y no entran al
  vocabulario: las decide el arquitecto en la revisión. `inventario.md` gana además los conteos por idioma al
  construir.
- `DESIGN.md` §10 agrega la regla: las props nuevas se nombran en inglés; una prop en español solo se retira con
  alias (`PropAlias::resolve`), nunca renombrándola; el candado es `tests/IdiomaDePropsTest.php`.
- `docs/PENDIENTE.md`: fila nueva para el carril `ui-props-alias-resto`, con los componentes que queden en la deuda.

**Helper (agregar a `tests/Helpers/RegistroDelPaquete.php`):**

```php
/**
 * Los alias de props que declaran los fuentes, leídos de sus llamadas a PropAlias::resolve().
 *
 * `file` es el componente donde está la llamada; `component`, el que la llamada nombra.
 *
 * @return list<array{component: string, name: string, deprecated: string, required: bool, file: string}>
 */
function aliasDeprecados(): array
{
    $patron = '/PropAlias::resolve\(\s*\'([a-z0-9-]+)\'\s*,\s*\$\w+\s*,\s*\'(\w+)\'\s*,\s*\$\w+\s*,\s*\'(\w+)\'\s*,\s*\$\w+\s*(,\s*required:\s*true\s*)?\)/';
    $alias = [];

    foreach (array_keys(componentesDelPaquete()) as $componente) {
        preg_match_all($patron, fuenteDeLaVista($componente), $m, PREG_SET_ORDER);

        foreach ($m as $llamada) {
            $alias[] = [
                'component' => $llamada[1],
                'name' => $llamada[2],
                'deprecated' => $llamada[3],
                'required' => ($llamada[4] ?? '') !== '',
                'file' => $componente,
            ];
        }
    }

    return $alias;
}
```

**Test de alias (escribirlo primero, tal cual, en `tests/AliasDePropsTest.php`):**

```php
<?php

use Hefesto\Ui\Support\PropAlias;
use Illuminate\Support\Facades\Blade;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\View;

/*
 * H-15 de la auditoría del 2026-11-29: props en dos idiomas. El inglés gana y la prop en
 * español sigue funcionando como alias. Este archivo prueba que el alias no rompe a nadie.
 */

beforeEach(fn () => PropAlias::forget());

/** El HTML sin estilos, o «EXCEPCIÓN: mensaje» si revienta: dos formas se comparan aunque fallen igual. */
function rindeOExplica(string $blade, array $datos = []): string
{
    try {
        return rindeSinEstilos($blade, $datos);
    } catch (Throwable $e) {
        return 'EXCEPCIÓN: '.preg_replace('/\s*\(View: [^)]*\)/', '', $e->getMessage());
    }
}

/**
 * Un caso por alias: [solo la vieja, solo la nueva, las dos con valores distintos, lo que debe rendir «las dos»].
 * Quien agregue un alias a un componente agrega acá su caso: el último test de este archivo lo exige.
 */
function casosDeAlias(): array
{
    return [
        'nav-grupo.titulo' => [
            '<x-hefesto::nav-grupo titulo="Operaciones">x</x-hefesto::nav-grupo>',
            '<x-hefesto::nav-grupo title="Operaciones">x</x-hefesto::nav-grupo>',
            '<x-hefesto::nav-grupo title="Ventas" titulo="Operaciones">x</x-hefesto::nav-grupo>',
            '<x-hefesto::nav-grupo title="Ventas">x</x-hefesto::nav-grupo>',
        ],
        'nav-grupo.abierto' => [
            '<x-hefesto::nav-grupo title="Ventas" abierto>x</x-hefesto::nav-grupo>',
            '<x-hefesto::nav-grupo title="Ventas" open>x</x-hefesto::nav-grupo>',
            '<x-hefesto::nav-grupo title="Ventas" :open="false" abierto>x</x-hefesto::nav-grupo>',
            '<x-hefesto::nav-grupo title="Ventas" :open="false">x</x-hefesto::nav-grupo>',
        ],
        'nav-grupo.icono' => [
            '<x-hefesto::nav-grupo title="Ventas" icono="search">x</x-hefesto::nav-grupo>',
            '<x-hefesto::nav-grupo title="Ventas" icon="search">x</x-hefesto::nav-grupo>',
            '<x-hefesto::nav-grupo title="Ventas" icon="search" icono="user">x</x-hefesto::nav-grupo>',
            '<x-hefesto::nav-grupo title="Ventas" icon="search">x</x-hefesto::nav-grupo>',
        ],
    ];
}

it('la prop vieja rinde lo mismo que la nueva, y la nueva gana si vienen las dos', function (string $vieja, string $nueva, string $ambas, string $esperado) {
    Log::spy();

    $conNueva = rindeOExplica($nueva);

    expect(str_starts_with($conNueva, 'EXCEPCIÓN'))->toBeFalse('La forma nueva no rinde: '.$conNueva);
    expect(rindeOExplica($vieja))->toBe($conNueva);
    expect(rindeOExplica($ambas))->toBe(rindeOExplica($esperado));
})->with(casosDeAlias());

it('nav-grupo en inglés: title rotula, open abre, y ninguna prop se escapa como atributo', function () {
    $abierto = rindeSinEstilos('<x-hefesto::nav-grupo title="Ventas" open>x</x-hefesto::nav-grupo>');
    $cerrado = rindeSinEstilos('<x-hefesto::nav-grupo title="Ventas">x</x-hefesto::nav-grupo>');
    $viejo = rindeSinEstilos('<x-hefesto::nav-grupo titulo="Ventas" abierto>x</x-hefesto::nav-grupo>');

    expect($abierto)->toContain('Ventas')->toContain('aria-expanded="true"')->toContain('hf-navg--abierto');
    expect($cerrado)->toContain('aria-expanded="false"');
    expect($cerrado)->not->toBe($abierto);

    foreach ([$abierto, $cerrado, $viejo] as $html) {
        expect((bool) preg_match('/<(?:div|button)\b[^>]*\s(?:titulo|abierto|icono|title|open|icon)=/', $html))->toBeFalse(
            'Una prop del grupo salió como atributo HTML: '.$html
        );
    }
});

it('la prop vieja avisa una sola vez, en testing y en local', function (string $entorno) {
    $this->app['env'] = $entorno;
    Log::spy();

    Blade::render('<x-hefesto::nav-grupo titulo="Operaciones">x</x-hefesto::nav-grupo>');
    Blade::render('<x-hefesto::nav-grupo titulo="Operaciones">x</x-hefesto::nav-grupo>');

    Log::shouldHaveReceived('warning')
        ->withArgs(fn (string $mensaje) => str_contains($mensaje, 'nav-grupo') && str_contains($mensaje, 'titulo') && str_contains($mensaje, 'title'))
        ->once();
})->with(['testing', 'local']);

it('en producción la prop vieja funciona y no escribe ningún aviso', function () {
    $this->app['env'] = 'production';
    Log::spy();

    $html = rindeSinEstilos('<x-hefesto::nav-grupo titulo="Operaciones" abierto icono="search">x</x-hefesto::nav-grupo>');

    expect($html)->toContain('Operaciones')->toContain('aria-expanded="true"');
    Log::shouldNotHaveReceived('warning');
});

it('la prop nueva no avisa, y el kit no usa sus propios alias', function () {
    Log::spy();

    Blade::render('<x-hefesto::nav-grupo title="Ventas" open icon="search">x</x-hefesto::nav-grupo>');

    $menu = rindeSinEstilos('<x-hefesto::nav-menu :items="$arbol" actual="ventas.pedidos" />', ['arbol' => [[
        'tipo' => 'grupo',
        'etiqueta' => 'Ventas',
        'items' => [['etiqueta' => 'Pedidos', 'href' => '/pedidos', 'clave' => 'ventas.pedidos']],
    ]]]);

    expect($menu)->toContain('Ventas')->toContain('Pedidos')->toContain('aria-expanded="true"');
    Log::shouldNotHaveReceived('warning');
});

it('sin title ni titulo el grupo revienta diciendo qué prop falta', function () {
    expect(fn () => Blade::render('<x-hefesto::nav-grupo>x</x-hefesto::nav-grupo>'))->toThrow(Throwable::class, 'title');
});

it('una variable compartida llamada title no le gana a la prop vieja', function () {
    View::share('title', 'Mi sistema');
    Log::spy();

    $html = rindeSinEstilos('<x-hefesto::nav-grupo titulo="Operaciones">x</x-hefesto::nav-grupo>');

    expect($html)->toContain('Operaciones')->not->toContain('Mi sistema');
});

it('un valor enlazado pasa por el alias sin escaparse dos veces', function () {
    Log::spy();

    $vieja = rindeSinEstilos('<x-hefesto::nav-grupo :titulo="$t">x</x-hefesto::nav-grupo>', ['t' => 'Cámaras & Rondas']);
    $nueva = rindeSinEstilos('<x-hefesto::nav-grupo :title="$t">x</x-hefesto::nav-grupo>', ['t' => 'Cámaras & Rondas']);

    expect($vieja)->toBe($nueva);
    expect($nueva)->toContain('Cámaras &amp; Rondas')->not->toContain('&amp;amp;');
});

it('PropAlias decide por lo que el consumidor escribió', function () {
    Log::spy();

    expect(PropAlias::resolve('demo', ['title' => 'x'], 'title', 'Nueva', 'titulo', null))->toBe('Nueva');
    expect(PropAlias::resolve('demo', ['titulo' => 'x'], 'title', 'Colada', 'titulo', 'Vieja'))->toBe('Vieja');
    expect(PropAlias::resolve('demo', ['title' => 'x', 'titulo' => 'y'], 'title', 'Nueva', 'titulo', 'Vieja'))->toBe('Nueva');
    expect(PropAlias::resolve('demo', [], 'open', false, 'abierto', null))->toBeFalse();
    expect(PropAlias::resolve('demo', ['open' => 'x', 'abierto' => 'y'], 'open', false, 'abierto', true))->toBeFalse();
    expect(PropAlias::resolve('demo', ['expires-at' => 'x'], 'expiresAt', 'Nueva', 'expiraEn', null))->toBe('Nueva');
    expect(PropAlias::resolve('demo', ['expira-en' => 'x'], 'expiresAt', null, 'expiraEn', 'Vieja'))->toBe('Vieja');
    expect(PropAlias::resolve('demo', ['title' => 'x', 'titulo' => 'y'], 'title', null, 'titulo', 'Vieja'))->toBe('Vieja');
    expect(fn () => PropAlias::resolve('demo', [], 'title', null, 'titulo', null, required: true))
        ->toThrow(InvalidArgumentException::class, 'title');
});

it('el registro y el README marcan la prop obsoleta y su reemplazo', function () {
    $navGrupo = array_column(registroRecienGenerado()['components'], null, 'name')['nav-grupo'];
    $props = array_column($navGrupo['props'], null, 'name');

    expect($props['titulo']['deprecated'])->toBeTrue();
    expect($props['titulo']['replacedBy'])->toBe('title');
    expect($props['abierto']['replacedBy'])->toBe('open');
    expect($props['icono']['replacedBy'])->toBe('icon');
    expect($props['title']['deprecated'])->toBeFalse();
    expect($props['title']['required'])->toBeTrue();

    expect((bool) preg_match('/^\| `<x-hefesto::nav-grupo>` \|.*$/m', documentoDelPaquete('README.md'), $fila))->toBeTrue();
    expect($fila[0])->toContain('`titulo` → `title`')->toContain('`abierto` → `open`')->toContain('`icono` → `icon`');
});

it('todo alias del fuente declara las dos props, deja la vieja sin valor propio y tiene su caso de prueba', function () {
    $alias = aliasDeprecados();

    expect($alias)->not->toBeEmpty();

    foreach ($alias as $a) {
        $quien = $a['file'].'.'.$a['deprecated'];
        $fuente = fuenteDeLaVista($a['file']);
        $declaradas = array_column(propsDeclaradas($a['file']), 'name');

        expect($a['component'])->toBe($a['file'], "La llamada de {$quien} nombra a otro componente.");
        expect(in_array($a['name'], $declaradas, true) && in_array($a['deprecated'], $declaradas, true))->toBeTrue(
            "{$quien}: la prop nueva y la vieja tienen que estar las dos en el bloque de props."
        );
        expect((bool) preg_match("/'".preg_quote($a['deprecated'], '/')."'\s*=>\s*null\b/", $fuente))->toBeTrue(
            "{$quien}: la prop vieja se declara con null; el valor por defecto vive en la nueva."
        );

        $foto = strpos($fuente, '$attributes->getAttributes()');
        expect($foto !== false && $foto < strpos($fuente, '@props('))->toBeTrue(
            "{$quien}: falta tomar \$attributes->getAttributes() antes del bloque de props."
        );
        expect(array_key_exists($quien, casosDeAlias()))->toBeTrue("Falta el caso de prueba «{$quien}» en casosDeAlias().");
    }
});
```

**Test del candado de idioma (escribirlo primero, tal cual, en `tests/IdiomaDePropsTest.php`):**

```php
<?php

/*
 * H-15: el inglés gana. Este candado impide que entre una prop nueva en español y obliga
 * a borrar de la deuda cada prop que ya tiene su alias. Los dos archivos de Fixtures se
 * generan desde el inventario al construir; la lista de abajo es solo el piso medido el
 * 2026-11-30, para que nadie «apruebe» una palabra en español metiéndola al vocabulario.
 */

/** Trozos en español medidos en las props de develop el 2026-11-30. */
function trozosEnEspanolConocidos(): array
{
    return [
        'abierto', 'accion', 'actual', 'ahora', 'armazon', 'autofoco', 'avisar', 'aviso', 'campo', 'cargo',
        'densidad', 'dialogo', 'dias', 'duracion', 'entrar', 'etiqueta', 'evento', 'expira', 'franja', 'franjas',
        'icono', 'inactividad', 'ingresar', 'mensaje', 'mes', 'metodo', 'migas', 'modo', 'navegar', 'nivel',
        'nombre', 'operacion', 'otro', 'peligro', 'perfil', 'preferencias', 'prefijo', 'renovar', 'requisitos',
        'rotulo', 'salir', 'seguridad', 'titulo',
    ];
}

/** «avisoTitle» → ['aviso', 'title']. */
function trozosDeProp(string $prop): array
{
    preg_match_all('/[A-Z]?[a-z0-9]+|[A-Z]+(?![a-z])/', $prop, $m);

    return array_map('strtolower', $m[0]);
}

/** Las palabras aprobadas para nombrar props. */
function vocabularioDeProps(): array
{
    return file(__DIR__.'/Fixtures/vocabulario-de-props.txt', FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES) ?: [];
}

/** componente => props en español que todavía no tienen alias. */
function deudaDeIdioma(): array
{
    return require __DIR__.'/Fixtures/props-en-espanol.php';
}

/** «componente.prop» => true, por cada prop obsoleta con alias. */
function propsObsoletas(): array
{
    $obsoletas = [];

    foreach (aliasDeprecados() as $a) {
        $obsoletas[$a['file'].'.'.$a['deprecated']] = true;
    }

    return $obsoletas;
}

it('el vocabulario aprobado está ordenado, sin repetidos y sin español', function () {
    $vocabulario = vocabularioDeProps();
    $ordenado = array_values(array_unique($vocabulario));
    sort($ordenado);

    expect($vocabulario)->not->toBeEmpty();
    expect($vocabulario)->toBe($ordenado);
    expect(array_values(array_intersect($vocabulario, trozosEnEspanolConocidos())))->toBe([]);
});

it('toda prop vigente se nombra con palabras aprobadas, salvo la deuda declarada', function () {
    $vocabulario = array_flip(vocabularioDeProps());
    $deuda = deudaDeIdioma();
    $obsoletas = propsObsoletas();
    $fuera = [];

    foreach (array_keys(componentesDelPaquete()) as $componente) {
        foreach (array_column(propsDeclaradas($componente), 'name') as $prop) {
            if (isset($obsoletas[$componente.'.'.$prop]) || in_array($prop, $deuda[$componente] ?? [], true)) {
                continue;
            }

            foreach (trozosDeProp($prop) as $trozo) {
                if (! isset($vocabulario[$trozo])) {
                    $fuera[] = "{$componente}.{$prop} («{$trozo}»)";
                }
            }
        }
    }

    // Una prop nueva en inglés con una palabra nueva: agrégala a tests/Fixtures/vocabulario-de-props.txt.
    // Una prop nueva en español: renómbrala. La deuda no crece.
    expect($fuera)->toBe([]);
});

it('la deuda declarada es exacta: cada entrada existe, sigue sin alias y lleva una palabra fuera del vocabulario', function () {
    $vocabulario = array_flip(vocabularioDeProps());
    $obsoletas = propsObsoletas();
    $sobran = [];

    foreach (deudaDeIdioma() as $componente => $props) {
        $declaradas = array_column(propsDeclaradas($componente), 'name');

        foreach ($props as $prop) {
            $enEspanol = array_filter(trozosDeProp($prop), fn (string $trozo) => ! isset($vocabulario[$trozo])) !== [];

            if (! in_array($prop, $declaradas, true) || isset($obsoletas[$componente.'.'.$prop]) || ! $enEspanol) {
                $sobran[] = $componente.'.'.$prop;
            }
        }
    }

    expect($sobran)->toBe([]);
});

it('nav-grupo ya no tiene deuda: sus props vigentes están en inglés', function () {
    $obsoletas = propsObsoletas();
    $vigentes = array_values(array_filter(
        array_column(propsDeclaradas('nav-grupo'), 'name'),
        fn (string $prop) => ! isset($obsoletas['nav-grupo.'.$prop])
    ));

    expect(deudaDeIdioma())->not->toHaveKey('nav-grupo');
    expect($vigentes)->toContain('title', 'open', 'icon');
    expect(array_values(array_intersect($vigentes, ['titulo', 'abierto', 'icono'])))->toBe([]);
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-api-y-docs-coherentes 4 --rojo 'vendor/bin/pest tests/AliasDePropsTest.php tests/IdiomaDePropsTest.php'`
- Verde: `bash $S/verificar.sh ui-api-y-docs-coherentes 4 'vendor/bin/pest tests/AliasDePropsTest.php tests/IdiomaDePropsTest.php tests/NavegacionDeclarativaTest.php tests/ReadmeGeneradoTest.php tests/RegistroFielTest.php tests/NonceCspEnLineaTest.php tests/VitrinaNavegableTest.php tests/GeneraVitrinaTest.php tests/ArchivosDePruebaIndependientesTest.php'`
  → todo verde.
- `bash $S/verificar.sh ui-api-y-docs-coherentes 4 './vendor/bin/phpstan analyse --memory-limit=2G'` → sin errores
  (`PropAlias` es código de `src/`).

**Criterios de aceptación:** los tests pasan; `tests/NavegacionDeclarativaTest.php` pasa **sin haberlo editado**; el
HTML de `nav-grupo` con las props viejas es idéntico byte a byte al de las nuevas; el README regenerado muestra las
obsoletas; `inventario.md` trae los conteos por idioma y las palabras dudosas.

**Commit:** `feat(api): alias deprecados de props, nav-grupo en inglés y candado de idioma`.

## Tarea 5 — Vocabulario de pyme en los textos por defecto y en la vitrina

**Archivos:** `resources/views/components/asistente.blade.php` (hoy `:20`),
`resources/views/components/formulario-tramite.blade.php` (hoy `:24` y `:28`), `tests/AsistenteDePasosTest.php` (solo
la aserción de `:491`), `tests/Helpers/Vocabulario.php` (nuevo), `tests/VocabularioDePymeTest.php` (nuevo),
`tests/GeneraVitrinaTest.php` (los textos de `ejemplosDeVitrina()` y `ejemplosDeDialogo()`, más un test al final),
`workbench/ejemplos.php`, `SKILL.md`, `README.md` (el ejemplo de `## Uso` y la tabla regenerada), `CHANGELOG.md`.

**Contrato:**

- Textos por defecto: `asistente` `submitLabel` → `'Enviar'`; `formulario-tramite` `submitLabel` → `'Enviar'` y
  `requisitosTitle` → `'Requisitos'`. Quien quiera el texto anterior lo pasa por la prop. Va en `CHANGELOG.md` como
  cambio visible.
- `tests/AsistenteDePasosTest.php:491` pasa a afirmar `'Enviar'`. Ninguna otra aserción de ese archivo cambia.
- La vitrina medida (`ejemplosDeVitrina()`, `ejemplosDeDialogo()`), la vitrina navegable (`workbench/ejemplos.php`)
  y `SKILL.md` dejan de usar «vecino», «funcionario», «mesón», «municipal/municipalidad», «contribuyente»,
  «patente», «trámite» y «alcaldía». Glosario: vecino o contribuyente → cliente; funcionario → usuario o «quien
  atiende»; mesón → mostrador o caja; municipalidad → empresa; patente morosa → factura vencida; trámite o
  solicitud → pedido o documento; Rentas → Ventas. Solo cambian **textos**: ni la estructura de los ejemplos, ni el
  número de piezas, ni los ids, ni los comentarios.
- Datos ficticios, escritos a mano; los RUT conservan su dígito verificador válido (lo comprueba
  `tests/VitrinaNavegableTest.php`). Ningún dato de una persona o empresa real.
- Antes de cambiar un texto: `grep -rn "<texto>" tests scripts workbench`. Si otro test o un script de
  `tests/navegador/` lo busca **en la vitrina**, se actualiza junto. Los bancos propios de otros tests (sus datos de
  prueba internos, `tests/Helpers/PropsObligatorias.php`) no se tocan.
- La sección ARCOP del README conserva «mesón»: describe un flujo legal, no un ejemplo de interfaz.

**Helper (crear `tests/Helpers/Vocabulario.php`, tal cual):**

```php
<?php

/**
 * Las palabras del origen municipal del kit que aparecen en un texto. Los nombres de
 * componente (`formulario-tramite`) no cuentan: se quitan antes de buscar.
 *
 * @return list<string>
 */
function palabrasDeMunicipioEn(string $texto): array
{
    $texto = (string) preg_replace('#</?x-hefesto::[a-z0-9-]+#', '', $texto);

    preg_match_all(
        '/\b(?:vecin[oa]s?|funcionari[oa]s?|mes[oó]n|municip\w*|contribuyentes?|patentes?|tr[aá]mites?|alcald\w*)\b/iu',
        $texto,
        $m
    );

    return array_values(array_unique(array_map('mb_strtolower', $m[0])));
}
```

**Test (escribirlo primero, tal cual, en `tests/VocabularioDePymeTest.php`):**

```php
<?php

/*
 * H-18 de la auditoría del 2026-11-29: el kit viene de un sistema municipal y lo delataban
 * dos textos por defecto y los ejemplos de la vitrina. Una pyme dice cliente, pedido, documento.
 */

it('el helper reconoce el vocabulario municipal y no confunde el nombre de un componente', function () {
    expect(palabrasDeMunicipioEn('Tipo de trámite en el mesón; Patentes de vecinas, Municipalidad'))
        ->toBe(['trámite', 'mesón', 'patentes', 'vecinas', 'municipalidad']);
    expect(palabrasDeMunicipioEn('<x-hefesto::formulario-tramite title="Nuevo pedido">Cliente</x-hefesto::formulario-tramite>'))
        ->toBe([]);
});

it('los botones de envío por defecto dicen «Enviar»', function () {
    $porNombre = array_column(registroRecienGenerado()['components'], null, 'name');

    foreach (['asistente', 'formulario-tramite'] as $componente) {
        $porDefecto = array_column($porNombre[$componente]['props'], 'default', 'name');

        expect($porDefecto['submitLabel'])->toBe('Enviar', "El texto por defecto de {$componente} no es «Enviar».");
    }

    $html = rindeSinEstilos('<x-hefesto::formulario-tramite action="/pedidos" :csrf="false">Datos del pedido</x-hefesto::formulario-tramite>');

    expect($html)->toContain('Enviar')->not->toContain('solicitud');
});

it('ningún texto por defecto de una prop habla de municipio ni de solicitudes', function () {
    $hallazgos = [];

    foreach (registroRecienGenerado()['components'] as $componente) {
        foreach ($componente['props'] as $prop) {
            if (! is_string($prop['default'])) {
                continue;
            }

            $malas = palabrasDeMunicipioEn($prop['default']);

            if (preg_match('/\bsolicitud(?:es)?\b/iu', $prop['default'])) {
                $malas[] = 'solicitud';
            }

            if ($malas !== []) {
                $hallazgos[$componente['name'].'.'.$prop['name']] = $malas;
            }
        }
    }

    expect($hallazgos)->toBe([]);
});

it('los ejemplos de la vitrina navegable hablan de clientes y pedidos', function () {
    $hallazgos = [];

    foreach (require dirname(__DIR__).'/workbench/ejemplos.php' as $nombre => $blade) {
        if (is_string($blade) && ($malas = palabrasDeMunicipioEn($blade)) !== []) {
            $hallazgos[$nombre] = $malas;
        }
    }

    expect($hallazgos)->toBe([]);
});

it('la guía para construir pantallas no habla de municipio', function () {
    expect(palabrasDeMunicipioEn(documentoDelPaquete('SKILL.md')))->toBe([]);
});
```

**Test (agregar al final de `tests/GeneraVitrinaTest.php`; va ahí porque `ejemplosDeVitrina()` y
`ejemplosDeDialogo()` se declaran en ese archivo):**

```php
it('los ejemplos de la vitrina medida hablan de clientes y pedidos, no de vecinos ni trámites', function () {
    $hallazgos = [];

    foreach (array_merge(ejemplosDeVitrina(), ejemplosDeDialogo()) as $nombre => $blade) {
        if (is_string($blade) && ($malas = palabrasDeMunicipioEn($blade)) !== []) {
            $hallazgos[$nombre] = $malas;
        }
    }

    expect($hallazgos)->toBe([]);
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-api-y-docs-coherentes 5 --rojo 'vendor/bin/pest tests/VocabularioDePymeTest.php tests/GeneraVitrinaTest.php'`
- Verde: `bash $S/verificar.sh ui-api-y-docs-coherentes 5 'vendor/bin/pest tests/VocabularioDePymeTest.php tests/GeneraVitrinaTest.php tests/VitrinaNavegableTest.php tests/AsistenteDePasosTest.php tests/FormularioDeTramiteTest.php tests/ReadmeGeneradoTest.php tests/ArchivosDePruebaIndependientesTest.php'`
  → todo verde.
- `bash $S/verificar.sh ui-api-y-docs-coherentes 5 'npm run a11y:vitrina'` → sin infracciones nuevas (los textos
  cambian de largo; la reja mide que nada se desborde ni pierda contraste).

**Verificación final (todo por `verificar.sh ui-api-y-docs-coherentes final`; lo pesado por `~/bin/carga-segura <nombre> --`):**

- `~/bin/carga-segura ui-api-docs-pest -- bash $S/verificar.sh ui-api-y-docs-coherentes final 'vendor/bin/pest --compact'`
  → 0 fallos. Si al construir sigue fallando en `origin/develop` sin tocar el test de Firefox de
  `PlantillaDePantallaTest` («salto, recorrido, foco bajo la cabecera»), se corre con
  `--exclude-filter='salto, recorrido, foco bajo la cabecera'` y se dice en el informe; no se excluye nada más.
- `bash $S/verificar.sh ui-api-y-docs-coherentes final './vendor/bin/phpstan analyse --memory-limit=2G'` → sin errores.
- `bash $S/verificar.sh ui-api-y-docs-coherentes final 'vendor/bin/pint --test'` → limpio.
- `bash $S/verificar.sh ui-api-y-docs-coherentes final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh ui-api-y-docs-coherentes final 'universal-pattern-detector --with-semgrep .'` → sin hallazgo alto.
- `bash $S/verificar.sh ui-api-y-docs-coherentes final 'npm run registro && git diff --exit-code README.md'` → sin diferencias.

**Criterios de aceptación:** los tests pasan; el número de piezas de la vitrina no cambia; la reja no reporta
infracciones nuevas; el README regenerado refleja los textos por defecto nuevos.

**Commit:** `feat(vocabulario): textos por defecto neutros y vitrina con ejemplos de pyme`.

## Fuera de alcance

- **El resto de los alias** (carril siguiente, `ui-props-alias-resto`): las props en español de `pantalla-bloqueo`,
  `sesion-guardia`, `agenda-horas`, `plantilla-pantalla`, `ajustes-cuenta`, `nav-menu`, `formulario-tramite`,
  `tabs-ruta`, `record-item`, `topbar`, `data-table` y `sortable-table`. Quedan funcionando igual y declaradas en
  `tests/Fixtures/props-en-espanol.php`. La unificación de `density`/`densidad` va ahí: cambia valores, no solo el
  nombre.
- **Valores enumerados en español** (`modo="capa|pagina"`, `densidad="comoda|compacta"`, `armazon="dashboard|app"`,
  `operacion="reservar|…"`), **claves de los arreglos de datos** (`'etiqueta'`, `'clave'`, `'icono'` en el árbol de
  `nav-menu`), nombres de archivo de componentes (`asistente`, `sesion-guardia`, `nav-grupo`), clases CSS, atributos
  `data-hf-*`, eventos (`hf-agenda:mes`) y variables internas de Alpine.
- **Marcar el componente canónico de cada par** (`kpi`/`stat`): necesita una decisión de César sobre cuál queda.
  `data-table`/`sortable-table` y los tres armazones ya documentan usos distintos en su fuente.
- **i18n (H-17):** sin `lang/` ni `__()`. El mercado es solo Chile y los textos por defecto se sobrescriben por
  prop; se reabre si aparece otro mercado.
- **Mover los estilos en línea a clases (H-04, mediano plazo)** y cualquier compatibilidad con `csp_safe` de Livewire
  o con una CSP sin `'unsafe-inline'` para atributos. Este carril documenta y mide; no cambia cómo se estila.
- **Versionar `registry.json`** y publicar `scripts/` en el paquete: la proyección versionada es la tabla del README.
- **Restaurar o recrear `GAP-ANALYSIS.md` / `INVENTORY.md`**, y editar los comentarios de componentes y tests que
  los citan.
- Los componentes nuevos y los cambios de los otros siete carriles y del PR #12 (`disabled`, `loading`,
  `loading-target` del botón): este carril los inventaría, no los modifica.
- `tests/NavegacionDeclarativaTest.php` y los bancos de datos internos de otros tests: no se editan.
- `.githooks/`: no se toca. Sin push, sin PR, sin merge: solo commits locales por tarea (`git commit --only -- <rutas>`),
  con Conventional Commits en español y sin atribución a ninguna IA.

PLAN_LISTO
