# kit-densidad-acotada-r2 — correcciones de la crítica al plan ya construido

Plan (2026-12-03). Repo `hefesto-laravel-ui`, rama `feature/claude-kit-densidad-acotada`, worktree
`~/ai-worktrees/hefesto-laravel-ui-densidad` (nunca `/tmp`). PR #26 (borrador, contra `develop`).
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

**Base: `deda85d`.** El plan `kit-densidad-acotada` está construido y verificado en esa rama: `1bd908d` (tokens de
espaciado y densidad y su candado), `3aab187` (documentación) y `deda85d` (banco
`tests/navegador/espaciado-y-densidad.py` con capturas). Después una crítica (Opus) objetó seis puntos
(`~/.local/state/minimax-arquitecto/hefesto-laravel-ui-densidad-9c85c6817acf/kit-densidad-acotada/critica-plan.md`).
Un plan construido se corrige con un carril rN: este r2 resuelve las objeciones 2 a 6 sobre `deda85d`, sin rehacer
nada de r1. **El constructor no toca ninguna tarea de r1.**

Guardas antes de la tarea 1 (si alguna falla, `bloqueo.md` con la línea y PARA):
`test "$(git rev-parse HEAD)" = "$(git rev-parse deda85d)"`, `git diff --quiet`, `git diff --cached --quiet`, `test ! -L vendor` (el `vendor` del worktree es copia real; con enlace,
Pest corre con la raíz de otro worktree) y que existan `tests/EspaciadoYDensidadTest.php`,
`tests/EspaciadoYDensidadNavegadorTest.php`, `tests/navegador/espaciado-y-densidad.py` y
`tests/DocumentacionDeDensidadTest.php`.

Zona sensible: no. Toca solo pruebas, un guion de banco y una regla de `DESIGN.md`. Sin CSS, componentes, auth,
datos, rutas, middleware, migraciones, CSP ni workflow.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Antes de la Tarea 1 se corre `test -x "$S/verificar.sh"`. Si falla, escribe `bloqueo.md` y PARA.

**Sellado con la excepción de Brain del 4-dic:** agy sin sesión, Copilot no responde y DeepSeek da 402. Se sella con la
crítica de Codex registrada (`critica-codex.txt`, veredicto literal al final) y `ARQ_CRITICA_PLAN=0`. Las objeciones se
incorporaron antes de sellar: ver «Respuesta a la crítica de Codex (4-dic)».

## Datos de cliente: no

Tokens CSS, documentación y pruebas del kit; sin datos de clientes ni de la municipalidad.

## Diagnóstico

Verificado en `deda85d` (líneas releídas; mediciones en copias del scratchpad del arquitecto, ver «Notas»).

- **Obj. 2 (nombres globales).** `tests/ArchivosDePruebaIndependientesTest.php:41-102` lee los fuentes con
  `token_get_all` y `:174-187` caza llamadas cruzadas entre archivos, pero **ningún** candado caza una misma función o
  constante declarada en dos archivos. Medido con el tokenizador sobre los 128 `.php` de `tests/` (raíz, `Helpers/`,
  `navegador/`, `Fixtures/`): 473 nombres globales (funciones fuera de clase, `const` de nivel superior y `define()`),
  **cero duplicados**, **cero** declaraciones protegidas con `function_exists`/`defined` (no existe ese patrón hoy) y
  cero funciones anidadas dentro de closures. Los 7 archivos con `namespace` son de `Fixtures/` y solo declaran clases.
  Por eso no hay lista de excepciones: la prueba nueva arranca con `[]` y no admite ninguna.
- **Obj. 3 (un solo `:root`).** `tests/EspaciadoYDensidadTest.php:44-50`: `reglasConSelector()` devuelve la **lista**
  de reglas sin media con ese selector exacto (filtra `reglasDeHoja()`, `tests/Helpers/TokensDeTema.php:54-118`, que
  entrega `media`, `selector`, `cuerpo`, `orden`). El `+=` está en la prueba (`:56-58`), no en la función: junta todos
  los `:root` y por eso un segundo `:root` con tokens pasa. Contar la lista **sí** funciona. Medido:
  `reglasConSelector(filament, ':root')` = 1 regla (`hefesto-ui-filament.css:8-168`, tokens en `:155-167`; el
  `:root` de `:179` está dentro de `@media (prefers-reduced-motion)` y no cuenta). En `hefesto-ui.css` hay 4 `:root`
  sin media (`:38`, `:60`, `:73`, `:112`) y solo `:112-125` declara tokens. Hueco medido: moviendo
  `--hf-fila-px: 12px;` del `:root{` del panel a un `:root{--hf-fila-px: 12px;}` al final de la hoja, la prueba actual
  da **2 passed** (`tests/TemaFilamentTest.php:148-149` tampoco lo ve: `bloqueDelTema(':root{')` recorta el primero).
- **Obj. 4 (la sonda).** `tests/EspaciadoYDensidadNavegadorTest.php:46-78` genera las 8 páginas (estilo propio
  `:65-66`, `<section>` `:67`, comprobaciones `:70-77`); el umbral es `224 * count(motoresDeBancos())` (`:102-103`) y
  las piezas del candado estático están en `:127`. `tests/navegador/espaciado-y-densidad.py:89-127` mide tokens en
  `<html>` (`:104-107`), la caja del botón (`:109`, `:119-121`), desborde y consola; **ningún** descendiente lee
  `--hf-campo-*`. Cuenta actual por motor: por base y ancho, 2 densidades × (12 tokens + consola [+ desborde a 390])
  + 1 botón = 27 a 1440 y 29 a 390 → 56 × 4 bases = 224. Valores reales de la hoja: cómoda `--hf-campo-py: 10px`,
  `--hf-campo-px: 12px` (`hefesto-ui.css:121-122`, `hefesto-ui-filament.css:164-165`); compacta `6px`, `10px`
  (`hefesto-ui.css:338-339`, `hefesto-ui-filament.css:250-251`).
- **Obj. 5 (pisos fuera de las tablas).** `DESIGN.md:132-162` («### Densidad»), reglas que no se negocian en
  `:152-160`. `tests/DocumentacionDeDensidadTest.php:10-18` (`seccionDeDesign`) corta la sección hasta el siguiente
  `##`. Ninguna prueba cuenta secciones ni líneas de `DESIGN.md`: `tests/TipografiaYMarcaTest.php:152-167` toma el
  primer «Son N.» y exige cada token de `hefesto-ui.css` entre comillas invertidas, y `:57-61` veta nombres de fuentes
  web. El texto nuevo no tiene «Son », ni fuentes, ni tokens nuevos.
- **Obj. 6 (filtros por subcadena).** Pest 4.7.8 convierte la descripción en `__pest_evaluable_it_<texto con _>`, y
  `--list-tests` **respeta** `--exclude-filter` (medido). Con los archivos del verde de la tarea 3: 22 pruebas listadas,
  21 con `--exclude-filter "en Chromium y Firefox"`, y `grep -cE "en_Chromium_y_Firefox"` = 1. Con los diez archivos
  del verde 1 de r1: 99, 96 con `"genera el banco|Chromium y Firefox|reja de accesibilidad"`, y las tres excluidas son
  exactamente las de `DensidadDeTablaTest` (`genera_el_banco_de_navegador…`, `en_Chromium_y_Firefox__la_fila_encoge…`,
  `la_reja_de_accesibilidad_pasa…`). El grep va con `_`, no con espacios.
- **Nombre del job de bancos (adición del coordinador).** `.github/workflows/bancos-navegador.yml:66-67`: job
  `bancos`, `name: Bancos de navegador`. `gh pr checks 26 --json name,bucket` hoy devuelve
  `Bancos de navegador`/`fail`, `Pint + PHPStan + Pest`/`fail` y `Aviso de PR desde un fork`/`skipping`; la forma del
  jq probada da `fail` (sale 1, como debe).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son aserciones nuevas en pruebas existentes, un candado de
  tokenizador con el mismo esqueleto que `ArchivosDePruebaIndependientesTest`, dos mediciones más en un banco y una
  línea de documentación; no hay objetos ni colaboración que ordenar.

## Decisiones

1. **Rojo de las tareas 1 y 2 por mutante.** No hay duplicados ni segundo `:root` hoy, así que el rojo es un
   comando que siembra el defecto (un archivo temporal `tests/ZzNombreRepetidoTemporal.php` que redeclara
   `reglasConSelector`; o el `--hf-fila-px` movido a un segundo `:root` del panel), corre la prueba y exige que caiga
   **con el mensaje esperado**. Sobre `deda85d` sin cambios ese comando sale 1 (medido: la prueba no existe o pasa
   con el defecto), así que `--rojo` lo registra; con la tarea hecha sale 0. El mismo comando, sin `--rojo`, es parte
   del verde. Cada mutante restaura con `trap … EXIT` y no usa git.
2. **Prueba de nombres con fuentes simuladas, además.** La tarea 1 también trae casos permanentes que pasan fuentes
   escritas en un directorio temporal (como `ArchivosDePruebaIndependientesTest:209-233`): el candado se prueba a sí
   mismo sin tocar `tests/`.
3. **Protegidas:** solo cuenta como protegida la declaración envuelta por un `if` cuya condición llama
   `function_exists('mismo nombre')` o `defined('MISMO_NOMBRE')` con literal. Un `function_exists('otra')` no protege.
4. **Sonda:** dos mediciones por página (paddingTop y paddingLeft) → +4 por base y ancho, +32 por motor:
   **256 por motor**. (La crítica decía 232 = +8; eso contaría una medición por base y ancho, y aquí se mide cada
   densidad por separado.) Los esperados se toman de los mismos diccionarios `ESCALA`/`COMPACTA` del guion, no de
   literales nuevos.
5. **Obj. 6 sin tarea propia de código:** no hay nada del repo que cambiar; se resuelve con un comando de conteo
   antes de cada verde con `--exclude-filter` (tarea 3 y re-medición de los verdes de r1 en la Verificación final).
   Ver «Respuesta a la crítica».

## Tarea 1 — Candado permanente: ningún nombre global en dos archivos de `tests/` (obj. 2)

**Archivos:** `tests/NombresGlobalesDePruebasUnicosTest.php` (nuevo). Nada más.

**Test (escribirlo primero; es la tarea entera) — `tests/NombresGlobalesDePruebasUnicosTest.php`:**

```php
<?php

/*
|--------------------------------------------------------------------------
| Ningún nombre global se declara en dos archivos de tests/
|--------------------------------------------------------------------------
|
| kit-densidad-acotada-r2, objeción 2 de la crítica. Los archivos de prueba
| declaran funciones y constantes GLOBALES (`reglasConSelector()`,
| `ESCALA_Y_DENSIDAD`…). Pest carga todos los `*Test.php` en un mismo proceso:
| si dos archivos declaran el mismo nombre, la suite entera muere con «Cannot
| redeclare», y eso solo se ve en CI, porque en local se corre un puñado de
| archivos. Este candado recorre todos los `.php` bajo tests/ (Helpers y
| navegador incluidos), lee el código con el tokenizador de PHP (no con grep:
| los nombres aparecen en comentarios, cadenas y heredocs) y cae si una función
| global, una constante de nivel superior o un `define()` aparece en más de un
| archivo.
|
| No cuentan como duplicado las declaraciones envueltas en un
| `if (! function_exists('nombre'))` o un `if (! defined('NOMBRE'))` que nombra
| exactamente lo que protege. En deda85d no hay ninguna: la excepción existe
| para no castigar el patrón correcto si alguien lo usa.
|
| Las funciones se comparan en minúsculas (PHP no distingue); las constantes,
| tal cual. Lo declarado bajo `namespace X;` se registra como `x\nombre`.
*/

/**
 * Las declaraciones globales SIN protección de un fuente PHP:
 * `clave => [línea, ...]`, con clave `función nombre` o `constante NOMBRE`.
 *
 * @return array<string, list<int>>
 */
function declaracionesGlobalesDelFuente(string $codigo): array
{
    $tokens = array_values(array_filter(
        token_get_all($codigo),
        fn ($t) => ! is_array($t) || ! in_array($t[0], [T_WHITESPACE, T_COMMENT, T_DOC_COMMENT], true),
    ));

    $tipo = fn ($t) => is_array($t) ? $t[0] : $t;
    $texto = fn ($t) => is_array($t) ? $t[1] : (string) $t;
    $declara = [];
    $pila = [];        // cada bloque abierto: ['clase' => bool, 'protege' => list<string>]
    $abreClase = false;
    $cabecera = [];    // tokens desde el último `;`, `{` o `}`
    $espacio = '';
    $enConst = false;

    $enClase = function () use (&$pila): bool {
        foreach ($pila as $bloque) {
            if ($bloque['clase']) {
                return true;
            }
        }

        return false;
    };

    $protegido = function (string $clave) use (&$pila): bool {
        foreach ($pila as $bloque) {
            if (in_array($clave, $bloque['protege'], true)) {
                return true;
            }
        }

        return false;
    };

    foreach ($tokens as $i => $token) {
        $actual = $tipo($token);
        $previo = $i > 0 ? $tipo($tokens[$i - 1]) : null;

        if ($actual === T_NAMESPACE && in_array($tipo($tokens[$i + 1] ?? null), [T_STRING, T_NAME_QUALIFIED], true)) {
            $espacio = strtolower($texto($tokens[$i + 1])).'\\';
        }

        if (in_array($actual, [T_CLASS, T_INTERFACE, T_TRAIT, T_ENUM], true) && $previo !== T_DOUBLE_COLON) {
            $abreClase = true;
        }

        if (in_array($actual, ['{', T_CURLY_OPEN, T_DOLLAR_OPEN_CURLY_BRACES], true)) {
            // Lo que protege un `if (! function_exists('x'))` / `if (! defined('X'))` justo antes de este `{`.
            $protege = [];

            if (in_array(T_IF, array_map($tipo, $cabecera), true)) {
                foreach ($cabecera as $k => $t) {
                    $llamada = strtolower(ltrim($texto($t), '\\'));
                    $literal = $cabecera[$k + 2] ?? null;

                    if (in_array($llamada, ['function_exists', 'defined'], true)
                        && ($cabecera[$k - 1] ?? null) === '!'
                        && ($cabecera[$k + 1] ?? null) === '('
                        && $tipo($literal) === T_CONSTANT_ENCAPSED_STRING) {
                        $valor = trim($texto($literal), '\'"');
                        $protege[] = $llamada === 'defined' ? 'constante '.$valor : 'función '.strtolower($valor);
                    }
                }
            }

            $pila[] = ['clase' => $abreClase && $actual === '{', 'protege' => $protege];
            $abreClase = $abreClase && $actual !== '{';
            $cabecera = [];

            continue;
        }

        if ($actual === '}') {
            array_pop($pila);
            $cabecera = [];

            continue;
        }

        if ($actual === ';') {
            $cabecera = [];
            $enConst = false;

            continue;
        }

        $cabecera[] = $token;

        if ($actual === T_CONST) {
            $enConst = ! $enClase();

            continue;
        }

        if ($actual !== T_STRING && $actual !== T_NAME_FULLY_QUALIFIED) {
            continue;
        }

        $esFuncion = $previo === T_FUNCTION
            || (in_array($previo, ['&', T_AMPERSAND_NOT_FOLLOWED_BY_VAR_OR_VARARG], true) && $i > 1 && $tipo($tokens[$i - 2]) === T_FUNCTION);

        if ($esFuncion) {
            if ($enClase()) {
                continue;
            }

            $clave = 'función '.$espacio.strtolower($token[1]);
        } elseif ($enConst && ($tokens[$i + 1] ?? null) === '=') {
            $clave = 'constante '.$espacio.$token[1];
        } elseif (strtolower(ltrim($token[1], '\\')) === 'define'
            && ($tokens[$i + 1] ?? null) === '('
            && ! in_array($previo, [T_OBJECT_OPERATOR, T_NULLSAFE_OBJECT_OPERATOR, T_DOUBLE_COLON, T_FUNCTION, T_NEW], true)
            && $tipo($tokens[$i + 2] ?? null) === T_CONSTANT_ENCAPSED_STRING) {
            $clave = 'constante '.trim($texto($tokens[$i + 2]), '\'"');
        } else {
            continue;
        }

        if (! $protegido($clave)) {
            $declara[$clave][] = $token[2];
        }
    }

    return $declara;
}

/**
 * Cada nombre global sin protección declarado en más de un archivo `.php` bajo
 * `$dir`, como frase legible y ordenada, y cuántos archivos se leyeron.
 *
 * @return array{repetidos: list<string>, archivos: int}
 */
function nombresGlobalesRepetidos(string $dir): array
{
    $dir = rtrim($dir, '/');
    $donde = [];
    $archivos = 0;

    $iterador = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($dir, FilesystemIterator::SKIP_DOTS));

    foreach ($iterador as $archivo) {
        if (! str_ends_with($archivo->getPathname(), '.php') || $archivo->isLink()) {
            continue;
        }

        // Nada fuera de $dir: ni por enlace ni por ruta relativa.
        $real = realpath($archivo->getPathname());
        if ($real === false || ! str_starts_with($real, (string) realpath($dir).'/')) {
            continue;
        }

        $archivos++;
        $relativa = substr($archivo->getPathname(), strlen($dir) + 1);

        foreach (declaracionesGlobalesDelFuente((string) file_get_contents($archivo->getPathname())) as $clave => $lineas) {
            $donde[$clave][$relativa] = $lineas[0];
        }
    }

    ksort($donde);
    $repetidos = [];

    foreach ($donde as $clave => $porArchivo) {
        if (count($porArchivo) > 1) {
            ksort($porArchivo);
            $lugares = array_map(fn (string $a, int $l) => "{$a}:{$l}", array_keys($porArchivo), $porArchivo);
            $repetidos[] = "{$clave} en ".implode(', ', $lugares);
        }
    }

    return ['repetidos' => $repetidos, 'archivos' => $archivos];
}

it('ninguna función ni constante global se declara en dos archivos de tests/', function () {
    $resultado = nombresGlobalesRepetidos(__DIR__);

    // En deda85d hay 128 archivos .php bajo tests/: si el recorrido ve menos de cien, está ciego.
    expect($resultado['archivos'])->toBeGreaterThan(100, 'El candado no encontró los archivos de tests/: está mirando otro directorio.');

    expect($resultado['repetidos'])->toBe([],
        "Nombres globales declarados en más de un archivo bajo tests/: la suite entera muere con «Cannot redeclare».\n"
        ."Renombra uno, o deja la declaración en tests/Helpers/ y bórrala de los demás:\n  · "
        .implode("\n  · ", $resultado['repetidos'])
    );
});

it('el lector distingue funciones, constantes, métodos, protegidas y espacios de nombres', function () {
    $declara = declaracionesGlobalesDelFuente(<<<'PHP'
    <?php
    // function enUnComentario() {}
    const UNA = 1, OTRA = 2;
    function Global_(): void {}
    function &porReferencia(): array { static $a = []; return $a; }
    define('DEFINIDA', 1);
    if (! function_exists('protegida')) { function protegida(): void {} }
    if (! defined('PROTEGIDA')) { define('PROTEGIDA', 1); }
    if (! function_exists('otra')) { function malProtegida(): void {} }
    if (function_exists('sinNegar')) { function sinNegar(): void {} }
    \define('CALIFICADA', 1);
    $x = new class { const DE_CLASE = 1; public function metodo(): void {} };
    enum Tono { case Ok; const TAMBIEN_DE_CLASE = 2; public function etiqueta(): string { return 'ok'; } }
    it('mensaje con function falsa() adentro', function () {
        function dentroDeClosure(): void {}
    });
    $s = "function enUnaCadena() {}";
    PHP);

    expect(array_keys($declara))->toEqualCanonicalizing([
        'constante UNA', 'constante OTRA', 'función global_', 'función porreferencia', 'constante DEFINIDA',
        'función malprotegida', 'función dentrodeclosure', 'función sinnegar', 'constante CALIFICADA',
    ]);

    expect(array_keys(declaracionesGlobalesDelFuente("<?php\nnamespace Hefesto\\Ui\\Tests;\nfunction ayuda(): void {}\nconst X = 1;\n")))
        ->toBe(['función hefesto\\ui\\tests\\ayuda', 'constante hefesto\\ui\\tests\\X']);
});

it('el candado caza un nombre repetido entre dos archivos y deja pasar los protegidos', function () {
    $dir = sys_get_temp_dir().'/hefesto-ui-nombres-'.bin2hex(random_bytes(6));
    mkdir($dir.'/Helpers', 0777, true);

    $fuentes = [
        'UnoTest.php' => "<?php\nconst REPETIDA = 1;\nfunction repetida(): void {}\nfunction soloDeUno(): void {}\nif (! function_exists('compartida')) { function compartida(): void {} }\n",
        'DosTest.php' => "<?php\ndefine('REPETIDA', 2);\nfunction Repetida(): void {}\nif (! function_exists('compartida')) { function compartida(): void {} }\n",
        'Helpers/Tres.php' => "<?php\nfunction soloDeUno(): void {}\n",
    ];

    foreach ($fuentes as $nombre => $codigo) {
        file_put_contents($dir.'/'.$nombre, $codigo);
    }

    try {
        $resultado = nombresGlobalesRepetidos($dir);
    } finally {
        foreach (array_keys($fuentes) as $nombre) {
            @unlink($dir.'/'.$nombre);
        }
        @rmdir($dir.'/Helpers');
        @rmdir($dir);
    }

    expect($resultado['archivos'])->toBe(3);
    expect($resultado['repetidos'])->toBe([
        'constante REPETIDA en DosTest.php:2, UnoTest.php:2',
        'función repetida en DosTest.php:3, UnoTest.php:3',
        'función solodeuno en Helpers/Tres.php:2, UnoTest.php:4',
    ]);
});
```

**Verificación:**

- Rojo (con el archivo de prueba YA escrito; crítica de Codex 4-dic, obj. 1). El comando siembra un duplicado
  temporal y sale distinto de 0 **solo** si la prueba cae nombrando ese duplicado. Por cualquier otra razón sale 0, y
  `--rojo` lo registra como «no falló»:
  `bash $S/verificar.sh kit-densidad-acotada-r2 1 --rojo 'trap "rm -f tests/ZzNombreRepetidoTemporal.php" EXIT; printf "<?php\nfunction reglasConSelector(): void {}\n" > tests/ZzNombreRepetidoTemporal.php; o="$(vendor/bin/pest tests/NombresGlobalesDePruebasUnicosTest.php --fail-on-incomplete --fail-on-skipped 2>&1)"; rc=$?; printf "%s\n" "$o"; test "$rc" -ne 0 && printf "%s" "$o" | grep -qF "función reglasconselector en EspaciadoYDensidadTest.php:44, ZzNombreRepetidoTemporal.php:2" && exit 1; exit 0'`
  → sale 1: la prueba cae nombrando el duplicado, y `verificar.sh` sale 0.
- Mutante muere (mismo seeding, en positivo):
  `bash $S/verificar.sh kit-densidad-acotada-r2 1 'trap "rm -f tests/ZzNombreRepetidoTemporal.php" EXIT; printf "<?php\nfunction reglasConSelector(): void {}\n" > tests/ZzNombreRepetidoTemporal.php; o="$(vendor/bin/pest tests/NombresGlobalesDePruebasUnicosTest.php --fail-on-incomplete --fail-on-skipped 2>&1)"; rc=$?; printf "%s\n" "$o"; test "$rc" -ne 0 && printf "%s" "$o" | grep -qF "función reglasconselector en EspaciadoYDensidadTest.php:44, ZzNombreRepetidoTemporal.php:2"'`
  → medido: rc=0; la salida muestra «función reglasconselector en EspaciadoYDensidadTest.php:44,
  ZzNombreRepetidoTemporal.php:2» y el archivo temporal ya no está.
- Verde: `bash $S/verificar.sh kit-densidad-acotada-r2 1 'vendor/bin/pest tests/NombresGlobalesDePruebasUnicosTest.php tests/ArchivosDePruebaIndependientesTest.php tests/SinSaltasSinMotivoTest.php --fail-on-incomplete --fail-on-skipped'`
  → medido: 7 passed (14 assertions).

**Criterios de aceptación:** las tres pruebas en verde; `tests/ZzNombreRepetidoTemporal.php` no existe al terminar
(`test ! -e tests/ZzNombreRepetidoTemporal.php`); sin lista de excepciones.

**Commit:** `git -c core.fsmonitor=false commit --only -- tests/NombresGlobalesDePruebasUnicosTest.php` con
`test(candado): ningún nombre global se declara en dos archivos de tests/` (cuerpo: por qué — «Cannot redeclare» solo
se veía en CI; objeción 2 de la crítica a kit-densidad-acotada).

## Tarea 2 — Un solo `:root` con los tokens; en el panel, el único (obj. 3)

**Archivos:** `tests/EspaciadoYDensidadTest.php` (solo la prueba «la escala y la densidad son invariantes»,
`:52-80`). Ninguna hoja CSS cambia.

**Contrato:** en esa prueba, inmediatamente después del bucle de `:56-58`, insertar exactamente:

```php
    // Un solo `:root` sin media declara los doce (objeción 3 de la crítica, r2).
    // `reglasConSelector()` devuelve la LISTA de reglas: el `+=` de arriba es de
    // esta prueba y junta todas, así que dos `:root` con tokens pasaban igual.
    $raicesConTokens = array_values(array_filter(
        reglasConSelector($css, ':root'),
        fn (array $r): bool => array_intersect_key(declaracionesDe($r['cuerpo']), ESCALA_Y_DENSIDAD) !== []
    ));

    expect($raicesConTokens)->toHaveCount(1, "{$hoja}: los doce tokens van en UN solo :root sin media.");

    if ($hoja === 'filament') {
        // TemaFilamentTest:148-149 recorta el PRIMER `:root{` del panel: un segundo
        // `:root` quedaría fuera de su vista. El panel tiene uno y es el del tema claro.
        expect(reglasConSelector($css, ':root'))->toHaveCount(1, 'filament: el panel tiene un único :root sin media.');
        expect(declaracionesDe($raicesConTokens[0]['cuerpo']))->toHaveKey('--hf-text');
    }
```

**Verificación:**

- Rojo (mutante: mueve `--hf-fila-px: 12px;` a un segundo `:root` del panel, corre la prueba y exige el mensaje
  nuevo; restaura la hoja con `trap`):
  `bash $S/verificar.sh kit-densidad-acotada-r2 2 --rojo 'b="$(mktemp)"; cp resources/css/hefesto-ui-filament.css "$b"; trap "cp $b resources/css/hefesto-ui-filament.css; rm -f $b" EXIT; sed -i "/^ *--hf-fila-px: 12px;$/d" resources/css/hefesto-ui-filament.css && printf ":root{--hf-fila-px: 12px;}\n" >> resources/css/hefesto-ui-filament.css && ! grep -qE "^ +--hf-fila-px: 12px;$" resources/css/hefesto-ui-filament.css && o="$(vendor/bin/pest tests/EspaciadoYDensidadTest.php --filter "la escala y la densidad son invariantes" --fail-on-incomplete --fail-on-skipped 2>&1)"; rc=$?; printf "%s\n" "$o"; test "$rc" -ne 0 && printf "%s" "$o" | grep -qF "filament: los doce tokens van en UN solo :root sin media."'`
  → medido en `deda85d` sin cambios: rc=1, la prueba actual da «2 passed» con el defecto sembrado (ese es el hueco).
- Mutante muere (con la aserción escrita, mismo comando sin `--rojo`):
  `bash $S/verificar.sh kit-densidad-acotada-r2 2 'b="$(mktemp)"; cp resources/css/hefesto-ui-filament.css "$b"; trap "cp $b resources/css/hefesto-ui-filament.css; rm -f $b" EXIT; sed -i "/^ *--hf-fila-px: 12px;$/d" resources/css/hefesto-ui-filament.css && printf ":root{--hf-fila-px: 12px;}\n" >> resources/css/hefesto-ui-filament.css && ! grep -qE "^ +--hf-fila-px: 12px;$" resources/css/hefesto-ui-filament.css && o="$(vendor/bin/pest tests/EspaciadoYDensidadTest.php --filter "la escala y la densidad son invariantes" --fail-on-incomplete --fail-on-skipped 2>&1)"; rc=$?; printf "%s\n" "$o"; test "$rc" -ne 0 && printf "%s" "$o" | grep -qF "filament: los doce tokens van en UN solo :root sin media."'`
  → medido: rc=0, «filament: los doce tokens van en UN solo :root sin media. Failed asserting that actual size 2
  matches expected size 1.»
- `bash $S/verificar.sh kit-densidad-acotada-r2 2 'git diff --quiet -- resources/css/'` → sale 0: la hoja quedó
  restaurada.
- Verde: `bash $S/verificar.sh kit-densidad-acotada-r2 2 'vendor/bin/pest tests/EspaciadoYDensidadTest.php tests/TemaFilamentTest.php tests/TipografiaYMarcaTest.php tests/TokensDeTemaTest.php tests/NombresGlobalesDePruebasUnicosTest.php --fail-on-incomplete --fail-on-skipped'`
  → medido: 40 passed (826 assertions).

**Criterios de aceptación:** `resources/css/` sin cambios; la prueba solo gana aserciones.

**Commit:** `git -c core.fsmonitor=false commit --only -- tests/EspaciadoYDensidadTest.php` con
`test(densidad): un solo :root con los tokens y, en el panel, el único` (por qué: el `+=` juntaba dos `:root`).

## Tarea 3 — Sonda de relleno en el banco (obj. 4; obj. 6 en su verde)

**Archivos:** `tests/EspaciadoYDensidadNavegadorTest.php`, `tests/navegador/espaciado-y-densidad.py`. Ningún otro
(el workflow ya se dispara con ese archivo: `bancos-navegador.yml` lo tiene en `paths:`).

**Test (escribirlo primero) — cinco reemplazos exactos en `tests/EspaciadoYDensidadNavegadorTest.php`:**

1. Antes:

```php
 * y compacta, para el artefacto «bancos-navegador». Banco estático en
```

   Después:

```php
 * y compacta, para el artefacto «bancos-navegador». La sonda `#v-sonda` lee
 * `padding: var(--hf-campo-py) var(--hf-campo-px)`: prueba que el valor compacto
 * baja de `<html>` a un descendiente (r2, objeción 4). Banco estático en
```

2. Antes:

```php
            .'section{padding:var(--hf-esp-6);background:var(--hf-surface)}</style>'
            .'</head><body><main><section>'.$contenido.'</section></main></body></html>');
```

   Después:

```php
            .'section{padding:var(--hf-esp-6);background:var(--hf-surface)}'
            .'#v-sonda{padding:var(--hf-campo-py) var(--hf-campo-px)}</style>'
            .'</head><body><main><section>'.$contenido.'<div id="v-sonda">Sonda de relleno</div></section></main></body></html>');
```

3. Antes:

```php
        expect(str_contains($escrito, 'id="v-boton"'))->toBeTrue("El banco {$nombre} no trae #v-boton.");
```

   Después:

```php
        expect(str_contains($escrito, 'id="v-boton"'))->toBeTrue("El banco {$nombre} no trae #v-boton.");
        expect(str_contains($escrito, '<div id="v-sonda">'))->toBeTrue("El banco {$nombre} no trae la sonda #v-sonda.");
        expect(str_contains($escrito, '#v-sonda{padding:var(--hf-campo-py) var(--hf-campo-px)}'))
            ->toBeTrue("La sonda de {$nombre} no lee --hf-campo-py y --hf-campo-px.");
```

4. Antes:

```php
    // 224 mediciones por motor (4 páginas base × 1440/390 × cómoda/compacta): nunca un número fijo de navegadores (LECCIÓN 19).
    expect((int) $m[1])->toBeGreaterThanOrEqual(224 * count(motoresDeBancos()), "El banco midió muy poco:\n".$salida);
```

   Después:

```php
    // 256 mediciones por motor: 224 de r1 (4 páginas base × 1440/390 × cómoda/compacta)
    // + 32 de la sonda (paddingTop y paddingLeft × 2 densidades × 2 anchos × 4 bases).
    // Nunca un número fijo de navegadores (LECCIÓN 19).
    expect((int) $m[1])->toBeGreaterThanOrEqual(256 * count(motoresDeBancos()), "El banco midió muy poco:\n".$salida);
```

5. Antes:

```php
'data-hf-densidad', '#v-boton', 'scrollWidth',```

   Después:

```php
'data-hf-densidad', '#v-boton', '#v-sonda', 'paddingTop', 'paddingLeft', 'scrollWidth',```

**Guion — cuatro reemplazos exactos en `tests/navegador/espaciado-y-densidad.py`:**

1. Antes:

```python
  · el botón (lista vetada) mide lo mismo con y sin el modo compacto;
```

   Después:

```python
  · la sonda `#v-sonda` (`padding: var(--hf-campo-py) var(--hf-campo-px)`)
    mide 10px/12px en cómoda y 6px/10px en compacta: el valor baja de `<html>`
    a un descendiente;
  · el botón (lista vetada) mide lo mismo con y sin el modo compacto;
```

2. Antes:

```python
def recorrer(navegador,```

   Después:

```python
def rellenos(pagina, selector: str) -> dict[str, str]:
    el = pagina.query_selector(selector)
    if el is None:
        raise LookupError(f"no está {selector}")
    return el.evaluate("e => { const c = getComputedStyle(e); return {arriba: c.paddingTop, izquierda: c.paddingLeft}; }")


def recorrer(navegador,```

3. Antes:

```python
            botones[densidad] = caja(pagina, "#v-boton")
```

   Después:

```python
            # La sonda lee los dos tokens de campo: su relleno es el valor que GANA en un descendiente.
            sonda = rellenos(pagina, "#v-sonda")
            reg.comprobar(sonda["arriba"] == esperado["--hf-campo-py"], f"{etiqueta} sonda paddingTop",
                          f"{sonda['arriba']!r} (esperado {esperado['--hf-campo-py']})")
            reg.comprobar(sonda["izquierda"] == esperado["--hf-campo-px"], f"{etiqueta} sonda paddingLeft",
                          f"{sonda['izquierda']!r} (esperado {esperado['--hf-campo-px']})")

            botones[densidad] = caja(pagina, "#v-boton")
```

4. Antes:

```python
`TOTAL OK <n>`. Devuelve 0 si todo pasa, 1 con fallos y 2 si el banco no está.
```

   Después:

```python
`TOTAL OK <n>` (256 por motor). Devuelve 0 si todo pasa, 1 con fallos y 2 si el
banco no está.
```

Nada más cambia en el guion: la sonda usa `esperado`, que ya existe en `recorrer()` antes de la línea del botón, y un
`#v-sonda` ausente lanza `LookupError`, que el `except` existente anota como fallo.

**Verificación (el banco no corre en local: el rojo es el candado estático y el generador):**

- Conteo del filtro (obj. 6), antes del rojo y del verde:
  `bash $S/verificar.sh kit-densidad-acotada-r2 3 'F="tests/EspaciadoYDensidadNavegadorTest.php tests/BancosDeNavegadorEnCiTest.php tests/SinSaltasSinMotivoTest.php tests/ArchivosDePruebaIndependientesTest.php"; t="$(vendor/bin/pest $F --list-tests | grep -c "::__pest_evaluable_")"; e="$(vendor/bin/pest $F --exclude-filter "en Chromium y Firefox" --list-tests | grep -c "::__pest_evaluable_")"; x="$(vendor/bin/pest $F --list-tests | grep -E "en_Chromium_y_Firefox")"; printf "listadas=%s con_filtro=%s\n%s\n" "$t" "$e" "$x"; test "$t" = 22 && test "$e" = 21 && test "$(printf "%s\n" "$x" | grep -c "EspaciadoYDensidadNavegadorTest::")" = 1 && test "$(comm -23 <(vendor/bin/pest $F --list-tests | grep "::__pest_evaluable_" | sort) <(vendor/bin/pest $F --exclude-filter "en Chromium y Firefox" --list-tests | grep "::__pest_evaluable_" | sort))" = "$(printf "%s\n" "$x" | grep "::__pest_evaluable_" | sort)"'`
  → medido (igual en `deda85d` y con la tarea hecha): 22 listadas, 21 con el filtro, una sola coincidencia
  `en_Chromium_y_Firefox`.
- Rojo (con la prueba ya editada y el `.py` todavía sin tocar):
  `bash $S/verificar.sh kit-densidad-acotada-r2 3 --rojo 'o="$(vendor/bin/pest tests/EspaciadoYDensidadNavegadorTest.php --exclude-filter "en Chromium y Firefox" --fail-on-incomplete --fail-on-skipped 2>&1)"; rc=$?; printf "%s\n" "$o"; test "$rc" -ne 0 && printf "%s" "$o" | grep -qF "espaciado-y-densidad.py no contiene" && exit 1; exit 0'`
  → medido: 1 failed («espaciado-y-densidad.py no contiene «#v-sonda».»), 1 passed (el generador ya escribe la
  sonda porque es la prueba la que genera la página).
- Verde: `bash $S/verificar.sh kit-densidad-acotada-r2 3 'vendor/bin/pest tests/EspaciadoYDensidadNavegadorTest.php tests/BancosDeNavegadorEnCiTest.php tests/SinSaltasSinMotivoTest.php tests/ArchivosDePruebaIndependientesTest.php --exclude-filter "en Chromium y Firefox" --fail-on-incomplete --fail-on-skipped'`
  → medido: 21 passed (162 assertions).
- `bash $S/verificar.sh kit-densidad-acotada-r2 3 'python3 -c "import ast; ast.parse(open(\"tests/navegador/espaciado-y-densidad.py\").read())"'`
  → sin salida (no ejecuta el guion ni abre navegador).

**Criterios de aceptación:** candado estático y generador en verde; el umbral del caso de navegador es
`256 * count(motoresDeBancos())`; las 8 páginas generadas traen `<div id="v-sonda">` y la regla `#v-sonda{…}`; el
caso de navegador lo mide el job de bancos del PR.

**Commit:** `git -c core.fsmonitor=false commit --only -- tests/EspaciadoYDensidadNavegadorTest.php tests/navegador/espaciado-y-densidad.py`
con `test(navegador): sonda de relleno que prueba que el compacto llega a un descendiente`.

## Tarea 4 — La regla de los pisos para la primera ola, en DESIGN y con prueba (obj. 5)

**Archivos:** `DESIGN.md` (solo la lista «Reglas que no se negocian…» de «### Densidad»),
`tests/DocumentacionDeDensidadTest.php` (una prueba al final).

**Test (escribirlo primero) — agregar al final de `tests/DocumentacionDeDensidadTest.php`:**

```php
it('«Densidad» exige que la primera ola que lea los tokens extienda los pisos y traiga su banco', function () {
    // r2, objeción 5: los puntos 3 y 4 de DensidadDeTablaTest solo vigilan las dos tablas.
    $seccion = (string) preg_replace('/\s+/', ' ', seccionDeDesign('Densidad'));

    expect($seccion)
        ->toContain('La primera ola que haga leer `--hf-campo-*` o `--hf-fila-*` a un componente extiende a ese componente las pruebas de los puntos 3 y 4 de `DensidadDeTablaTest` (piso de objetivo y sin `height` fija), con su banco. Sin eso no se fusiona.');
});

it('ningún archivo del paquete lee los tokens de densidad sin estar en la lista de lectores', function () {
    // r2, crítica de Codex 4-dic, obj. 4: la regla de arriba se hace cumplir, no solo se escribe.
    // Para sumar un lector: agrégalo a $lectores EN EL MISMO PR que extiende a ese componente los
    // puntos 3 y 4 de DensidadDeTablaTest (piso de objetivo y sin `height` fija) y le da su banco.
    $lectores = []; // en deda85d ningún archivo de resources/ ni src/ lee --hf-campo-* ni --hf-fila-*
    $encontrados = [];
    $base = dirname(__DIR__);

    foreach (['resources', 'src'] as $raiz) {
        $archivos = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($base.'/'.$raiz, FilesystemIterator::SKIP_DOTS));

        foreach ($archivos as $archivo) {
            if ($archivo->isLink() || ! preg_match('/\.(php|css|js)$/', $archivo->getFilename())) {
                continue;
            }

            if (preg_match('/var\(\s*--hf-(campo|fila)-/', (string) file_get_contents($archivo->getPathname()))) {
                $encontrados[] = substr($archivo->getPathname(), strlen($base) + 1);
            }
        }
    }

    sort($encontrados);

    expect($encontrados)->toBe($lectores,
        'Un archivo lee --hf-campo-* o --hf-fila-* sin estar en $lectores. Súmalo a la lista en el mismo PR que le '
        .'extiende los puntos 3 y 4 de DensidadDeTablaTest y le da su banco (DESIGN, «Densidad»).');
});
```

La segunda prueba es una guarda: en `deda85d` pasa (nadie lee esos tokens; se comprobó con
`grep -rnE "var\(--hf-(campo|fila)-" resources src`, que sale vacío). El rojo de la tarea lo da la primera.

**Contrato — `DESIGN.md`, reemplazo exacto (`:159-160` y lo que sigue):**

Antes:

```markdown
- `data-table` y `sortable-table` conservan sus variables locales (`--mdt-*`, `--mst-*`) y su
  prop `densidad`; adoptan estos tokens cuando su rama lo decida.
```

Después:

```markdown
- `data-table` y `sortable-table` conservan sus variables locales (`--mdt-*`, `--mst-*`) y su
  prop `densidad`; adoptan estos tokens cuando su rama lo decida.
- **Quien adopta, trae su candado.** La primera ola que haga leer `--hf-campo-*` o `--hf-fila-*`
  a un componente extiende a ese componente las pruebas de los puntos 3 y 4 de
  `DensidadDeTablaTest` (piso de objetivo y sin `height` fija), con su banco. Sin eso no se
  fusiona.
```

**Verificación:**

- Rojo (con la prueba escrita y `DESIGN.md` sin tocar):
  `bash $S/verificar.sh kit-densidad-acotada-r2 4 --rojo 'o="$(vendor/bin/pest tests/DocumentacionDeDensidadTest.php --fail-on-incomplete --fail-on-skipped 2>&1)"; rc=$?; printf "%s\n" "$o"; test "$rc" -ne 0 && printf "%s" "$o" | grep -qF "primera ola que lea los tokens" && exit 1; exit 0'`
  → 1 failed (la de la frase), 5 passed (las 4 de antes y la guarda de lectores).
- Verde: `bash $S/verificar.sh kit-densidad-acotada-r2 4 'vendor/bin/pest tests/DocumentacionDeDensidadTest.php tests/TipografiaYMarcaTest.php tests/EspaciadoYDensidadTest.php --fail-on-incomplete --fail-on-skipped'`
  → 27 passed: las 26 medidas antes más la guarda de lectores. Incluye `TipografiaYMarcaTest` («Son 77.» y fuentes web) sin cambios.

**Criterios de aceptación:** la regla está en la sección «Densidad» y en `## Fuera de alcance` de este plan, con el
mismo texto; `TipografiaYMarcaTest` en verde.

**Commit:** `git -c core.fsmonitor=false commit --only -- DESIGN.md tests/DocumentacionDeDensidadTest.php` con
`docs(densidad): la primera ola que lea los tokens trae los pisos y su banco`.

## Verificación final (regla del 2-dic: en local nada de suites, PHPStan completo, builds ni navegador)

**Constructor (local):**

- Antes: `command -v red-team-fuzzer && command -v universal-pattern-detector`; si falta alguno, se escribe
  `.superpowers/minimax/kit-densidad-acotada-r2/bloqueo.md` con el nombre del que falta y no se sigue.
- Re-medición de los verdes de r1 con su conteo (obj. 6): los tres filtros de r1 excluyen exactamente lo previsto.
  - `bash $S/verificar.sh kit-densidad-acotada-r2 final 'F="tests/EspaciadoYDensidadTest.php tests/DensidadDeTablaTest.php tests/TipografiaYMarcaTest.php tests/TemaFilamentTest.php tests/TokensEsperadosTest.php tests/TokensDeTemaTest.php tests/EspecificidadDeTemaTest.php tests/TokensEnCapasTest.php tests/TemaForjaTest.php tests/ArchivosDePruebaIndependientesTest.php"; t="$(vendor/bin/pest $F --list-tests | grep -c "::__pest_evaluable_")"; e="$(vendor/bin/pest $F --exclude-filter "genera el banco|Chromium y Firefox|reja de accesibilidad" --list-tests | grep -c "::__pest_evaluable_")"; x="$(vendor/bin/pest $F --list-tests | grep -E "genera_el_banco|Chromium_y_Firefox|reja_de_accesibilidad")"; printf "listadas=%s con_filtro=%s\n%s\n" "$t" "$e" "$x"; test "$t" = 99 && test "$e" = 96 && test "$(printf "%s\n" "$x" | grep -c "DensidadDeTablaTest::")" = 3 && test "$(printf "%s\n" "$x" | wc -l)" = 3 && test "$(comm -23 <(vendor/bin/pest $F --list-tests | grep "::__pest_evaluable_" | sort) <(vendor/bin/pest $F --exclude-filter "genera el banco|Chromium y Firefox|reja de accesibilidad" --list-tests | grep "::__pest_evaluable_" | sort))" = "$(printf "%s\n" "$x" | grep "::__pest_evaluable_" | sort)"'`
    → medido: 99 listadas, 96 con el filtro, 3 coincidencias (las tres de `DensidadDeTablaTest`).
  - `bash $S/verificar.sh kit-densidad-acotada-r2 final 'vendor/bin/pest tests/EspaciadoYDensidadTest.php tests/DensidadDeTablaTest.php tests/TipografiaYMarcaTest.php tests/TemaFilamentTest.php tests/TokensEsperadosTest.php tests/TokensDeTemaTest.php tests/EspecificidadDeTemaTest.php tests/TokensEnCapasTest.php tests/TemaForjaTest.php tests/ArchivosDePruebaIndependientesTest.php --exclude-filter "genera el banco|Chromium y Firefox|reja de accesibilidad" --fail-on-incomplete --fail-on-skipped'`
    → medido con r2 aplicado: 96 passed (2030 assertions).
  - El verde 3 de r1 es el mismo conjunto que el verde de la tarea 3 (su conteo ya está en la tarea 3).
- `bash $S/verificar.sh kit-densidad-acotada-r2 final 'test ! -e tests/ZzNombreRepetidoTemporal.php && git diff --quiet deda85d -- resources/ .github/'`
  → sale 0: ningún mutante quedó vivo y r2 no tocó hojas, componentes ni workflow.
- `bash $S/verificar.sh kit-densidad-acotada-r2 final 'vendor/bin/pint --test'` → limpio (medido en la copia: passed).
- `bash $S/verificar.sh kit-densidad-acotada-r2 final 'red-team-fuzzer .'` → sin hallazgo alto.
- `bash $S/verificar.sh kit-densidad-acotada-r2 final 'universal-pattern-detector --with-semgrep .'` → sin hallazgo alto.

**Arquitecto (remoto, tras empujar la rama del PR #26 contra `develop`):**

El número real (#26) quedó puesto antes de sellar (LECCIONES 21 y 23).

- `bash $S/verificar.sh kit-densidad-acotada-r2 final 'gh pr checks 26 -R Hefesto-spa/hefesto-laravel-ui --watch --interval 300 && test "$(gh pr view 26 -R Hefesto-spa/hefesto-laravel-ui --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 26 -R Hefesto-spa/hefesto-laravel-ui --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && test "$(gh pr checks 26 -R Hefesto-spa/hefesto-laravel-ui --json name,bucket -q ".[] | select(.name == \"Bancos de navegador\") | .bucket")" = pass'`
  → al menos un check y todos en bucket `pass` o `skipping` (un `cancel` no vale aunque salga 0; una lista vacía
  tampoco), con el `headRefOid` del PR igual a `git rev-parse HEAD`, **y** el job «Bancos de navegador»
  (`bancos-navegador.yml:67`) exactamente en `pass`: un `skipping` del job de bancos no cuenta como verde. HEAD
  empujado antes; esperar a que aparezcan los checks; un rojo remoto solo con checks terminados; al pedir el merge,
  el log del final muestra la lista de checks.
- Los checks son `ci.yml` (`composer install`, `pint --test`, `phpstan analyse --memory-limit=1G`, `npm ci` y
  `vendor/bin/pest` completo, que incluye `NombresGlobalesDePruebasUnicosTest` sobre toda la suite) y
  `bancos-navegador.yml` (`vendor/bin/pest --group=bancos --fail-on-skipped`, Chromium hacia `develop`), donde corre
  la sonda con el umbral 256 por motor.
- Antes de pedir el merge (crítica de Codex 4-dic, obj. 5), dos comandos literales del arquitecto:
  - `! command grep -qF "(0 assertions)" .superpowers/minimax/kit-densidad-acotada-r2/verificacion.txt` → sale 0.
  - `R=Hefesto-spa/hefesto-laravel-ui; id="$(gh run list -R $R --workflow bancos-navegador.yml --branch feature/claude-kit-densidad-acotada --limit 1 --json databaseId,headSha -q ".[] | select(.headSha == \"$(git rev-parse HEAD)\") | .databaseId")"; test -n "$id" && d="$(mktemp -d)" && gh run download "$id" -R $R -n bancos-navegador -D "$d" && test -n "$(find "$d" -path "*espaciado-y-densidad/capturas/*.png" -size +0)"`
    → sale 0: el artefacto del run de bancos de ESTE HEAD trae capturas no vacías de `espaciado-y-densidad`. Las
    capturas se revisan a mano (claro/oscuro × 1440/390).

**Criterios de aceptación del plan:** las cuatro tareas con su rojo registrado y su verde; los dos mutantes mueren;
ninguna hoja CSS, componente ni workflow cambia; la suite remota en verde con el job de bancos en `pass`.

## Prohibiciones del entorno

- Motor de pruebas fijo: Pest con Testbench y SQLite en memoria (`tests/TestCase.php:76-79`). No se usa MariaDB,
  Postgres ni ningún servicio externo, ni se cambia esa configuración.
- Prohibido usar `docker` o `podman` de cualquier forma (este plan no trae `## Docker permitido`).
- Prohibido inspeccionar procesos, contenedores o servicios ajenos (`ps`, `pgrep`, `docker inspect`, `systemctl`
  sobre lo que no lanzó el propio constructor).
- Prohibido leer `.env`, variables de entorno, credenciales o llaves (de este repo, de otros repos, servicios o
  usuarios); `HF_BANCOS_MOTORES` no se fija ni se lee a mano en local.
- `verificacion.txt` es de solo anexar: solo lo escribe `verificar.sh`; nunca se edita a mano.
- En local, solo los comandos literales de cada tarea, siempre por `verificar.sh`: sin suite completa, sin PHPStan
  completo, sin builds (`npm run …`, `npm install`), sin `carga-segura` ni cambiar su cupo (`CARGA_MAX_*`), sin navegador
  ni Playwright (no se ejecuta `espaciado-y-densidad.py`), sin `npm run a11y:instalar` ni crear `.venv-a11y` o
  `node_modules`.
- Si alguna verificación del plan pareciera exigir algo de lo anterior, se escribe `bloqueo.md` con el motivo y no se
  sigue con esa tarea.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Los mutantes de las tareas 1 y 2 se corren solo con el comando literal (restauran con `trap`); prohibido sembrar
  un defecto a mano, dejar `tests/ZzNombreRepetidoTemporal.php` o commitear `resources/css/`.
- Commits locales con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensajes en español, sin `Co-Authored-By` ni ninguna atribución
  a una IA.

## Respuesta a la crítica de Codex (4-dic)

1. Rojos: el de la Tarea 1 corre con el archivo de prueba ya escrito. Los rojos 1, 3 y 4 salen distinto de 0 solo si
   aparece el diagnóstico esperado; por cualquier otra causa salen 0, y `--rojo` lo registra como «no falló».
2. Tokenizador: la protección exige el `!` justo antes de `function_exists`/`defined`. `\define(` se reconoce como
   nombre totalmente calificado. El fixture suma los dos casos positivos (`sinNegar`, `CALIFICADA`).
3. Filtros: además de las cantidades, `comm -23` entre el listado sin filtro y el filtrado tiene que ser exactamente
   el conjunto esperado.
4. La regla de los pisos es ejecutable: la guarda de lectores de la Tarea 4 cae si un archivo de `resources/` o
   `src/` lee los tokens sin estar en la lista.
5. Final: hay comandos literales para «(0 assertions)» y para las capturas del artefacto del run de bancos de este HEAD.
6. Guardas: `HEAD == deda85d`, `git diff --quiet` y `git diff --cached --quiet`.
7. El candado ignora los enlaces simbólicos y todo lo que tenga un `realpath` fuera del directorio recorrido.

## Fuera de alcance

- Todo lo de r1 (`1bd908d`, `3aab187`, `deda85d`): hojas CSS, `DensidadDeTablaTest.php`, `README.md`, `CHANGELOG.md`,
  el workflow y los bancos ajenos. r2 no los edita; si una tarea pareciera exigirlo, `bloqueo.md`.
- `tests/Helpers/*` y `ArchivosDePruebaIndependientesTest.php`: el candado nuevo tiene su propio lector (no llama al
  de otro archivo, que es justo lo que veta `ArchivosDePruebaIndependientesTest`).
- La primera ola que haga leer `--hf-campo-*` o `--hf-fila-*` a un componente extiende a ese componente las pruebas de
  los puntos 3 y 4 de `DensidadDeTablaTest` (piso de objetivo y sin `height` fija), con su banco. Sin eso no se
  fusiona.
- **Versión y tag:** no se edita `composer.json`, `CHANGELOG.md` ni se crea tag.
- El constructor no hace push, PR ni merge (los hace el arquitecto tras la tarea final). `.githooks/` y `.env` no se
  tocan. `vendor/` del worktree no se actualiza ni se commitea.

## Respuesta a la crítica

1. **«El plan ya está ejecutado y no lo dice».** No aplica a r1 como defecto: la crítica se pidió **después** de
   construir, así que describe un estado que el plan no tenía que anticipar (sus `--rojo` sí salieron en rojo cuando
   se corrieron, sobre `42dddbc`). Lo que sí se toma: este r2 declara su base `deda85d`, dice qué commits ya existen y
   prohíbe rehacer r1 (encabezado y «Fuera de alcance»).
2. **Unicidad de nombres globales.** En vez de un grep suelto por tarea, la tarea 1 agrega
   `tests/NombresGlobalesDePruebasUnicosTest.php`: tokenizador sobre los 128 `.php` de `tests/`, funciones, `const` de
   nivel superior y `define()`, protegidas excluidas solo si el `if` nombra lo mismo. Hoy: cero duplicados (sin
   excepciones). Rojo por mutante con un archivo temporal que redeclara `reglasConSelector`.
3. **Un solo `:root`.** `reglasConSelector()` devuelve una lista (el `+=` es de la prueba), así que se cuenta: un único
   `:root` sin media declara los doce en cada hoja y, en el panel, `reglasConSelector($css, ':root')->toHaveCount(1)`
   y ese bloque declara `--hf-text`. Rojo por mutante (segundo `:root` con `--hf-fila-px`), que hoy pasa.
4. **Sonda.** `#v-sonda` con `padding: var(--hf-campo-py) var(--hf-campo-px)` en las 8 páginas; el guion mide
   `paddingTop`/`paddingLeft` = 10px/12px en cómoda y 6px/10px en compacta (valores de las hojas). Candado estático con
   `#v-sonda`, `paddingTop`, `paddingLeft`; umbral **256** por motor (+32, no +8: se mide cada densidad).
5. **Pisos fuera de las tablas.** La regla va en «Densidad» de `DESIGN.md` y en «Fuera de alcance», con texto
   idéntico, y `DocumentacionDeDensidadTest` la exige. Ninguna prueba cuenta líneas ni secciones de `DESIGN.md`.
6. **Filtros por subcadena.** Cada verde con `--exclude-filter` va precedido de un conteo que prueba, con
   `--list-tests`, cuántas pruebas quita el filtro y cuáles (por nombre con `_`): tarea 3 (22→21, una) y re-medición de
   los verdes de r1 en la Verificación final (99→96, las tres de `DensidadDeTablaTest`). No tiene tarea de código
   propia ni rojo: no hay nada del repo que cambiar, y un rojo inventado no probaría nada; el conteo es la compuerta.
7. **Adición del coordinador (otra crítica): el final aceptaba el job de bancos en `skipping`.** El final remoto
   exige ahora, dentro de las mismas comillas, que el check «Bancos de navegador» (nombre exacto de
   `bancos-navegador.yml:67`) esté en `pass`. Forma del jq probada contra el PR #26: hoy devuelve `fail` y la condición
   sale 1.

## Notas del arquitecto (3-dic)

- Todas las mediciones se hicieron con `carga-segura kit-densidad-r2-plan` en tres copias (`cp -a` del worktree,
  `vendor` real) en el scratchpad: `densidad-r2-base` (= `deda85d` sin cambios: mutantes 1 y 2, conteos),
  `densidad-r2-rojo` (`deda85d` + solo las pruebas de r2: rojos 3 y 4, mutantes vivos→muertos) y
  `densidad-r2-prueba` (contrato completo: verdes, conteos, `pint --test` passed). Tras cada mutante la hoja del panel
  quedó con el mismo md5 (`f4edb6a6…`) y sin `tests/Zz*`. El `.py` compila; no se ejecutó (sin navegador en local).
- Riesgo remoto conocido: hoy los checks del PR #26 en `deda85d` están en `fail` a los 3 s (los dos jobs); parece de
  infraestructura (runner/cuota), no de código. Hay que resolverlo antes de que el final pueda salir en verde; no es
  trabajo del constructor.
- Si el job de bancos se reintenta y aparecen dos checks con el mismo nombre, el jq devuelve dos líneas y la condición
  falla: es lo deseado (se espera a que quede uno solo en `pass`).

## Veredicto literal de la crítica de Codex (agy sin sesión, 4-dic)

Copia de `critica-codex.txt`. Las objeciones se responden en «Respuesta a la crítica de Codex (4-dic)».

```text
# Crítica de Codex (manual, codex_lectura aislado)
fecha: 2026-12-04T01:23:21-03:00
slug: kit-densidad-acotada-r2
plan: /home/cesar/ai-worktrees/hefesto-laravel-ui-densidad/.superpowers/minimax/kit-densidad-acotada-r2/plan.md
sha256 del plan criticado: d2b7cabdb6f6e5c256076a0d9855c0f829dcff2ad448bee71318ec6ddbbf10fb
HEAD del repo: deda85df803e74d534c1c7f6cc2895da67a3778b
rc de codex_lectura: 0
----
Encontré estas objeciones:

1. **Los rojos no prueban la causa declarada.** `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:382-384,598-600,652-654` acepta cualquier salida no cero porque `verificar.sh:181-184` convierte cualquier fallo en rojo válido. La tarea 1 incluso falla porque el archivo de test todavía no existe. Corrección: escribir primero el test, filtrar el caso exacto y hacer que el comando devuelva no cero únicamente si aparece el diagnóstico esperado; en caso contrario, devolver cero.

2. **El tokenizador marca como protegidas declaraciones peligrosas.** `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:123-125,190-200` no comprueba el `!`, por lo que acepta `if (function_exists('x')) { function x() {} }`, que puede redeclarar. Además, `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:248-252` solo detecta `define` como `T_STRING`, omitiendo `\define()`. Corrección: exigir la negación y la condición exacta, soportar nombres cualificados y añadir fixtures para ambos casos positivos.

3. **El control de filtros no demuestra qué pruebas fueron excluidas.** `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:594-596,671-674` obtiene `x` del listado sin filtro; solo compara cantidades. Un filtro que excluya pruebas equivocadas manteniendo 22→21 o 99→96 pasaría. Corrección: comparar la diferencia entre los listados filtrado y sin filtro contra los identificadores esperados.

4. **La regla futura de pisos queda como texto no ejecutable.** `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:621-627,658-659` solo verifica una frase. `tests/DensidadDeTablaTest.php:543-573` sigue comprobando únicamente las dos tablas, así que un constructor puede hacer que otro componente lea los tokens sin añadir realmente piso, ausencia de `height` fija ni banco. Corrección: añadir un registro/candado que enumere componentes lectores y exija sus pruebas de piso, altura y banco.

5. **La verificación final omite dos criterios de aceptación.** `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:686-697` comprueba el estado remoto, el job de bancos y `headRefOid`, pero no ejecuta ningún comando que verifique el artefacto de capturas ni que `verificacion.txt` carezca de bloques verdes con `(0 assertions)`. Corrección: agregar comandos literales que inspeccionen ambos artefactos y fallen si faltan o están vacíos.

6. **Las guardas permiten una base distinta y cambios previos.** `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:14-18` solo exige que `deda85d` sea ancestro y no comprueba árbol limpio. Luego los commits con `--only` (`:395-397`) podrían incluir cambios preexistentes del constructor. Corrección: exigir `HEAD == deda85d` o una lista explícita de commits permitidos, además de `git diff --quiet` y `git diff --cached --quiet`.

7. **El nuevo candado puede leer destinos externos mediante symlinks.** `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:271-289` recorre cualquier ruta terminada en `.php` y llama `file_get_contents` sin rechazar enlaces simbólicos, en tensión con la prohibición de leer credenciales de `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:709-710`. Corrección: omitir symlinks y validar que el `realpath` permanezca dentro de `tests/`.

CRITICA: OBJECIONES
Encontré estas objeciones:

1. **Los rojos no prueban la causa declarada.** `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:382-384,598-600,652-654` acepta cualquier salida no cero porque `verificar.sh:181-184` convierte cualquier fallo en rojo válido. La tarea 1 incluso falla porque el archivo de test todavía no existe. Corrección: escribir primero el test, filtrar el caso exacto y hacer que el comando devuelva no cero únicamente si aparece el diagnóstico esperado; en caso contrario, devolver cero.

2. **El tokenizador marca como protegidas declaraciones peligrosas.** `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:123-125,190-200` no comprueba el `!`, por lo que acepta `if (function_exists('x')) { function x() {} }`, que puede redeclarar. Además, `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:248-252` solo detecta `define` como `T_STRING`, omitiendo `\define()`. Corrección: exigir la negación y la condición exacta, soportar nombres cualificados y añadir fixtures para ambos casos positivos.

3. **El control de filtros no demuestra qué pruebas fueron excluidas.** `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:594-596,671-674` obtiene `x` del listado sin filtro; solo compara cantidades. Un filtro que excluya pruebas equivocadas manteniendo 22→21 o 99→96 pasaría. Corrección: comparar la diferencia entre los listados filtrado y sin filtro contra los identificadores esperados.

4. **La regla futura de pisos queda como texto no ejecutable.** `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:621-627,658-659` solo verifica una frase. `tests/DensidadDeTablaTest.php:543-573` sigue comprobando únicamente las dos tablas, así que un constructor puede hacer que otro componente lea los tokens sin añadir realmente piso, ausencia de `height` fija ni banco. Corrección: añadir un registro/candado que enumere componentes lectores y exija sus pruebas de piso, altura y banco.

5. **La verificación final omite dos criterios de aceptación.** `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:686-697` comprueba el estado remoto, el job de bancos y `headRefOid`, pero no ejecuta ningún comando que verifique el artefacto de capturas ni que `verificacion.txt` carezca de bloques verdes con `(0 assertions)`. Corrección: agregar comandos literales que inspeccionen ambos artefactos y fallen si faltan o están vacíos.

6. **Las guardas permiten una base distinta y cambios previos.** `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:14-18` solo exige que `deda85d` sea ancestro y no comprueba árbol limpio. Luego los commits con `--only` (`:395-397`) podrían incluir cambios preexistentes del constructor. Corrección: exigir `HEAD == deda85d` o una lista explícita de commits permitidos, además de `git diff --quiet` y `git diff --cached --quiet`.

7. **El nuevo candado puede leer destinos externos mediante symlinks.** `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:271-289` recorre cualquier ruta terminada en `.php` y llama `file_get_contents` sin rechazar enlaces simbólicos, en tensión con la prohibición de leer credenciales de `.superpowers/minimax/kit-densidad-acotada-r2/plan.md:709-710`. Corrección: omitir symlinks y validar que el `realpath` permanezca dentro de `tests/`.

CRITICA: OBJECIONES
```

PLAN_LISTO
