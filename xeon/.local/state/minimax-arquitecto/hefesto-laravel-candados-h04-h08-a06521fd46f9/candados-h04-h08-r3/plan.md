# Plan candados-h04-h08-r2 — cerrar los falsos verdes MEDIA de la auditoría del 1-dic (H-04 a H-08)

Paquete `hefesto/laravel-candados` (entidad Hefesto, personal). Rama `feature/candados-h04-h08-r2` desde
`origin/develop` @ `641ef01`, worktree `/home/cesar/ai-worktrees/hefesto-laravel-candados-h04-h08-r2`. Stack: PHP 8.4,
Laravel 13.45, Pest 4.7, Filament 5.12 (dev), Testbench 11. Línea base: 161 tests verdes. Fuente:
`/home/cesar/Dev/reports/personal/auditoria-hefesto-hefesto-laravel-candados-20261201.md`, H-04 a H-08. El riesgo
común de los cinco es el **falso verde**: el candado da verde con una forma plausible de la violación que promete
atrapar. Cada tarea arregla la causa en el candado (no reescribe el candado) y agrega la contraprueba que hoy pasa en
verde. No se cambia ninguna firma pública existente: solo se agregan parámetros opcionales AL FINAL de constructores y
de la fachada `Candados`.

## Estado al re-sellar (r3, 2-dic)

Este plan es el de `candados-h04-h08-r2` (sellado sobre 5adde84), re-sellado como `candados-h04-h08-r3` con la verificación final adaptada al régimen del 2-dic. No se reconstruye código. Las tareas ya están construidas en estos commits de la rama `feature/candados-h04-h08-r2-rb` (PR #20):
- 60ce00f fix(candados): ProxiesDeConfianza ve /0, REMOTE_ADDR, listas con comas y el valor de producción
- cd3894d fix(candados): ErroresNoSalenDelPais atrapa el punto final, GlitchTip en la nube y la llamada de adorno
- 183ad2f fix(candados): HigieneDeLaEtapaDeAssets juzga lo que ejecuta la shell en todas las etapas Node
- 9fde0e9 fix(candados): PwaSinRestosDelScaffold mira el hash antes que el uso y el registro de verdad
- a358c4d fix(candados): CookieDeRecordarInerte prueba todas las rutas de acceso y todos los paneles
- a3e4851 docs(changelog): candados H-04 a H-08
El rojo de cada tarea quedó registrado en `candados-h04-h08-r2/verificacion.txt`. En este slug se registran desde cero los verdes puntuales de cada tarea y la verificación final.

## Diagnóstico

Rutas relativas a la raíz del worktree; líneas verificadas en `641ef01`.

### H-04 ProxiesDeConfianza
- `src/Candados/ProxiesDeConfianza.php:36` — `COMODINES = ['*', '**']`: no incluye `REMOTE_ADDR` ni CIDR `/0`.
- `src/Candados/ProxiesDeConfianza.php:73-75` — un string se compara entero con `in_array`: `'127.0.0.1, 0.0.0.0/0'`
  no es comodín para el candado, pero Laravel lo parte por comas.
- `src/Candados/ProxiesDeConfianza.php:70-71` — lee `TrustProxies::$alwaysTrustProxies`, que en la suite es el valor
  de `testing` (`config('proxies.confiables')` ← `env` del proceso de test). El valor de producción (plantilla de
  despliegue o valor por omisión de `config/proxies.php`) no se mira nunca.
- Comportamiento real verificado en el vendor:
  `vendor/laravel/framework/src/Illuminate/Http/Middleware/TrustProxies.php:82-92` (solo `'*'`/`'**'` exactos van a
  «confiar en quien llama»; cualquier otro string se hace `explode(',')` + `trim`), `:105-107` (`'REMOTE_ADDR'` se
  reemplaza por la IP que conecta = confiar en cualquiera), `:166` (`proxies()` usa `?:`);
  `vendor/symfony/http-foundation/Request.php:684-691` (también traduce `REMOTE_ADDR`);
  `vendor/symfony/http-foundation/IpUtils.php:143-145` (IPv4 con máscara `'0'` calza con TODA IPv4 si la dirección es
  válida, p. ej. `10.0.0.1/0`) y `:199-200` (IPv6 `/0` calza con toda IPv6).
- La fachada `src/Candados.php:128-134` construye el candado con tres argumentos posicionales.

### H-05 ErroresNoSalenDelPais
- `src/Candados/ErroresNoSalenDelPais.php:38-45` — `DSN_AJENOS` solo tiene hosts `*.sentry.io` bien escritos: una clase
  que no normaliza el punto final (`o1.ingest.sentry.io.`, que DNS resuelve igual) o que solo vigila `sentry.io`
  (GlitchTip en la nube, `app.glitchtip.com`) pasa todas las pruebas.
- `tests/Fixtures/App/Support/ReporteDeErrores.php:19` (`AJENOS = ['sentry.io']`) y `:35-41` (sin quitar el punto
  final): la fixture que «cumple» codifica el propio defecto; el `ReporteDeErrores` real de `laravel-shared` es idéntico.
- `src/Candados/ErroresNoSalenDelPais.php:194-205` (`:202`) — `str_contains` de `ReporteDeErrores::vaADestinoPropio()`
  sobre el archivo entero: vale en un comentario o anulada con `|| true`.

### H-06 HigieneDeLaEtapaDeAssets
- `src/Candados/HigieneDeLaEtapaDeAssets.php:91` — solo cuenta líneas que empiezan con `RUN npm ci`: otro
  `RUN npm install x` en la etapa no se ve.
- `:99-113` — `assertStringContainsString` del flag sobre la línea: `RUN npm ci # --omit=dev --ignore-scripts`
  (el `#` comenta los flags en la shell) y `RUN npm ci --omit=dev --ignore-scripts && npm rebuild` pasan.
- `:182-193` (`:190`) — solo la etapa `FROM node:… AS assets`; una segunda etapa Node con otro nombre, o un `FROM`
  con `--platform=`/prefijo de registro, no se mira. `:184-188` une continuaciones sin quitar antes las líneas de
  comentario (Docker sí las quita).

### H-07 PwaSinRestosDelScaffold
- `src/Candados/PwaSinRestosDelScaffold.php:179-185` — si el nombre aparece en CUALQUIER parte del texto de las vistas
  (`str_contains`), retorna antes de mirar el hash del andamio (`:205`): el `sw.js` del scaffold registrado (el caso
  que el docblock `:97-103` describe como el peligroso) o mencionado en un `{{-- --}}` pasa en verde.
- `:110` y `:275-278` — `glob('public/sw*.js')`: no ve `service-worker.js` ni nada bajo `public/js/`.
- `:355-376` — `textoDeLasVistas()` no quita comentarios Blade/HTML/JS.
- La fixture `tests/Fixtures/NoCumple/public/sw.js` tiene SHA-256 `6196d497…eb43` = `HASH_SW_DEL_SCAFFOLD` (`:61`):
  verificado con `sha256sum`.

### H-08 CookieDeRecordarInerte
- `src/Candados/CookieDeRecordarInerte.php:124-126` y `:222-224` — solo prueban la ruta con nombre `ingresar` /
  `ingresar.post`; la ruta estándar `login` o una ruta `guest` sin nombre se omiten (skipped = verde en CI).
- `:144-156` + `:376-403` (`:396`) — solo `Filament::getCurrentOrDefaultPanel()`: un segundo panel (`/operador`) sin
  el middleware que vence la cookie queda sin probar.
- Consumidores (`calify-fit-api`, `hefesto-cotizador`, `hefesto-scaffold`, `portafolio-backend`): ninguno tiene ruta
  `ingresar` ni `login` (grep de `routes/`), todos tienen un solo `AdminPanelProvider`.

## Patrones de diseño (Refactoring Guru)

- **No**: son cinco arreglos locales, cada uno en su propia clase y con un algoritmo distinto; no hay tres casos
  concretos de la misma variación que justifiquen un patrón.

## Reglas para el constructor (obligatorias)

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Trabajar solo en
  `/home/cesar/ai-worktrees/hefesto-laravel-candados-h04-h08-r2`. El worktree NO tiene `vendor`: antes de la Tarea 1,
  `~/bin/carga-segura candados-composer -- composer install --no-interaction --no-progress` (sin `update`).
- Los tests de aceptación de este plan se copian **literalmente** (incluidos nombres, datasets y mensajes). Se agregan
  al FINAL del archivo de test indicado salvo que la tarea diga otro archivo. Las funciones helper globales tienen
  sufijo `H04`…`H08` y no se renombran (Pest las comparte entre archivos).
- Orden por tarea, sin saltarse pasos:
  1. fixtures + tests de la tarea;
  2. `bash $S/verificar.sh candados-h04-h08-r3 <N> --rojo '<comando de la tarea>'` (tiene que salir ≠ 0);
  3. código en `src/` (y fixture que cumple si la tarea lo indica);
  4. `bash $S/verificar.sh candados-h04-h08-r3 <N> '<comando de la tarea>'` (tiene que salir 0), con el comando
     EXACTAMENTE igual al del paso 2;
  5. commit local: si la tarea crea archivos nuevos, primero `git -c core.fsmonitor=false add -- <archivos nuevos>`
     (`commit --only` falla con pathspec sobre archivos sin rastrear); después
     `git -c core.fsmonitor=false commit --only -- <rutas de la tarea>`; mensaje en español,
     Conventional Commits (`fix(candados): …`, `docs(changelog): …`), **sin** `Co-Authored-By` ni ninguna atribución a IA.
- PROHIBIDO: exportar o subir `CARGA_MAX_*`, editar `~/bin/carga-segura`, `~/.config/carga-segura.max` o la skill
  `minimax-con-arquitecto-claude`; `git stash`, `git reset --hard`, `git push`; leer cualquier `.env` (las plantillas
  `.env*.example` solo las lee el candado en el sistema consumidor; los tests de este plan usan archivos temporales);
  tocar tests existentes salvo lo que una tarea justifique explícitamente.
- PROHIBIDO usar `docker` e inspeccionar contenedores o procesos ajenos; PROHIBIDO leer el entorno o las credenciales
  de otros procesos o contenedores (`/proc/*/environ`, `docker inspect`, etc.).
- PROHIBIDO editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- El motor de pruebas queda fijo: `./vendor/bin/pest` con los comandos LITERALES de este plan; no se cambia
  `phpunit.xml`, ni el runner, ni se agregan filtros u opciones a los comandos.
- Antes de pedir `revisar` (lo corre quien orquesta, no el constructor), grep obligatorio y en cero:
  `grep -nE 'CARGA_MAX|docker|/proc/[0-9]+/environ' .superpowers/minimax/candados-h04-h08-r2/verificacion.txt`,
  `git -C ~/.claude/skills/minimax-con-arquitecto-claude status --short` sin cambios, y
  `git diff --stat 641ef01 -- phpunit.xml composer.json composer.lock .github` vacío. Si algo aparece, no se revisa:
  se diagnostica primero.
- PHPStan nivel 8 sin baseline y sin `@phpstan-ignore` nuevos. Pint en verde. No agregar dependencias a `composer.json`
  (en particular NO usar `nikic/php-parser` en `src/`: es transitiva; para comentarios PHP se usa `token_get_all`).
- Mensajes de error y textos de los candados en español, en el mismo tono de los existentes.

## Tarea 1 — H-04: ProxiesDeConfianza ve comodines equivalentes y el valor de producción

**Archivos:** `src/Candados/ProxiesDeConfianza.php`, `src/Candados.php`, `tests/Candados/ProxiesDeConfianzaTest.php`.
Sin fixtures nuevas en disco (los tests escriben temporales; no se crea ningún `.env*` en el repo).

**Vía elegida para «el valor de producción»:** el candado no ve el entorno de producción. Lee, como TEXTO (sin
`require`, sin ejecutar `env()`): (a) las plantillas de despliegue del consumidor `.env.example` y `.env.*.example`
de la raíz (nunca `.env`), buscando la asignación de `TRUSTED_PROXIES`; (b) el valor por omisión de
`env('TRUSTED_PROXIES', '…')` en `config/<primer segmento de la clave>.php`. Si alguno es comodín, falla. Lo que se
inyecte en el despliegue real (secretos del VPS) queda fuera de alcance.

### Contrato
- `COMODINES = ['*', '**', 'REMOTE_ADDR']` (privada).
- Nuevo método privado estático `esComodin(mixed $confiables): bool`: si es string, `array_map(trim(...),
  explode(',', $s))`; si es array, sus elementos (a los string se les aplica `trim` también); cualquier otro tipo →
  `false`. Devuelve `true` si algún elemento string
  está en `COMODINES` (comparación estricta) o calza `#/0+$#` (CIDR de longitud cero, IPv4 o IPv6). `/10`, `/8`,
  `/16`, `/64` NO son comodín.
- `noSeConfiaEnCualquierProxy()` usa `esComodin()`; el mensaje no cambia
  (`'se confía en cualquier proxy: cualquiera puede declarar su dirección de origen y evadir lo que se cuente por IP'`).
- Constructor: se agregan AL FINAL `private readonly ?array $plantillas = null` (`@param list<string>|null`, rutas
  absolutas), `private readonly ?string $configuracion = null`, `private readonly string $variableDeEntorno =
  'TRUSTED_PROXIES'`. La fachada `Candados::proxiesDeConfianza()` recibe los mismos tres parámetros opcionales al final
  y los pasa por nombre.
- Nuevo método público `lasPlantillasDeDespliegueNoConfianEnCualquierProxy(): void`, registrado en `registrar()` como
  `it('las plantillas de despliegue y el valor por omisión no confían en cualquier proxy', …)` (después del primer `it`).
  Algoritmo:
  1. Plantillas: `$this->plantillas` o, por omisión, `glob($this->ruta('.env.example'))` ∪
     `glob($this->ruta('.env.*.example'))` (solo `is_file`). Por cada archivo y cada línea que calce
     `/^\s*(?:export\s+)?VAR\s*=\s*(.*)$/m` (VAR = `preg_quote($this->variableDeEntorno, '/')`; las líneas comentadas
     con `#` NO calzan): valor = si empieza con `"` o `'`, lo que hay hasta la comilla de cierre; si no, se quita el
     comentario con `/\s+#.*$/` (espacio O tabulador antes de `#`) y se aplica `trim`. Si `esComodin($valor)` → ofensor
     `"«{$archivo}» fija {$variable}={$valor}"`.
  2. Configuración: `$this->configuracion` o, por omisión,
     `$this->ruta('config/'.explode('.', $this->claveDeConfiguracion)[0].'.php')`. Si `is_file`, leer texto, quitar
     los comentarios PHP con `token_get_all` (cada `T_COMMENT`/`T_DOC_COMMENT` → un espacio) y buscar TODAS las
     apariciones de dos formas, con VAR = `preg_quote($this->variableDeEntorno, '/')`:
     (a) segundo argumento literal: `preg_match_all('/env\(\s*[\'"]VAR[\'"]\s*,\s*(?:\'([^\']*)\'|"([^"]*)")\s*,?\s*\)/', …)`
     — el literal no puede cruzar su comilla de cierre (`[^']*` / `[^"]*`), y si el segundo argumento es una expresión
     compuesta (`'a' . 'b'`) el patrón exige `)` tras el literal y no calza; admite coma final y saltos de línea (`\s`);
     (b) valor de respaldo con operador: `preg_match_all('/env\(\s*[\'"]VAR[\'"]\s*\)\s*(?:\?:|\?\?)\s*(?:\'([^\']*)\'|"([^"]*)")/', …)`
     (`env('TRUSTED_PROXIES') ?: '*'` y `?? '*'`).
     Ambas llamadas con `PREG_SET_ORDER | PREG_UNMATCHED_AS_NULL`: el valor es el grupo 1 si no es `null`; si no, el
     grupo 2 (así `''` entre comillas simples se distingue de un grupo que no participó). Por cada valor que sea comodín → ofensor
     `"el valor por omisión de {$variable} en «{$archivo}» es {$valor}"`. Si el archivo no existe, no se dice nada
     (ya lo cubre `laListaDeProxiesSaleDeLaConfiguracion`).
  3. Siempre: `Assert::assertSame([], $ofensores, 'fuera de las pruebas se confiaría en cualquier proxy (lo que corre
     en producción si nadie cambia la plantilla): '.implode('; ', $ofensores))` — deja constancia aunque no haya
     archivos.

### Tests de aceptación (agregar al final de `tests/Candados/ProxiesDeConfianzaTest.php`)

```php
/*
 * H-04 (auditoría 2026-12-01): comodines que Laravel y Symfony tratan igual que «*»,
 * y el valor que llega a producción, que no es el de la suite.
 */
function plantillaDeProxiesH04(string $contenido, string $prefijo = 'h04-plantilla-'): string
{
    $ruta = (string) tempnam(sys_get_temp_dir(), $prefijo);
    file_put_contents($ruta, $contenido);

    return $ruta;
}

it('detecta los comodines equivalentes a «*» (H-04)', function (array|string $valor) use ($cumple): void {
    TrustProxies::at($valor);

    expect(fn () => $cumple->noSeConfiaEnCualquierProxy())
        ->toThrow(AssertionFailedError::class, 'se confía en cualquier proxy');
})->with([
    'IPv4 /0' => ['0.0.0.0/0'],
    'IPv6 /0' => ['::/0'],
    'cualquier dirección con /0' => [['10.0.0.1/0']],
    'REMOTE_ADDR' => [['REMOTE_ADDR']],
    '/0 escondido en una lista' => [['10.0.0.0/8', '0.0.0.0/0']],
    'cadena con comas y /0' => ['127.0.0.1, 0.0.0.0/0'],
    'cadena con comas y REMOTE_ADDR' => ['10.0.0.1,REMOTE_ADDR'],
    'cadena con comas y comodín' => ['10.0.0.1,*'],
]);

it('no confunde rangos acotados con un comodín (H-04)', function (array|string $valor) use ($cumple): void {
    TrustProxies::at($valor);

    $cumple->noSeConfiaEnCualquierProxy();

    expect(true)->toBeTrue();
})->with([
    'rangos privados' => [['127.0.0.1', '::1', '10.0.0.0/8', '172.16.0.0/12', '192.168.0.0/16']],
    'cadena con comas acotada' => ['127.0.0.1, 10.0.0.0/8'],
    'subred de una isla' => ['172.20.0.0/16'],
    'una /10 no es /0' => [['100.64.0.0/10']],
    'IPv6 /64' => [['fd00::/64']],
]);

it('detecta el comodín en la plantilla de despliegue, que es lo que llega a producción (H-04)', function (string $linea) use ($fixtures): void {
    $candado = new ProxiesDeConfianza(
        bootstrap: $fixtures.'/Cumple/bootstrap/app.php',
        proveedor: $fixtures.'/Cumple/app/Providers/AppServiceProvider.php',
        plantillas: [plantillaDeProxiesH04("APP_ENV=production\n{$linea}\nLOG_LEVEL=warning\n")],
        configuracion: $fixtures.'/Cumple/config/no-existe.php',
    );

    expect(fn () => $candado->lasPlantillasDeDespliegueNoConfianEnCualquierProxy())
        ->toThrow(AssertionFailedError::class, 'TRUSTED_PROXIES');
})->with([
    'TRUSTED_PROXIES=*',
    'TRUSTED_PROXIES="*"',
    "TRUSTED_PROXIES='0.0.0.0/0,::/0'",
    'export TRUSTED_PROXIES=REMOTE_ADDR',
    'TRUSTED_PROXIES=10.0.0.1,** # temporal',
]);

it('detecta el comodín como valor por omisión en config/proxies.php (H-04)', function () use ($fixtures): void {
    $configuracion = plantillaDeProxiesH04(
        "<?php\n\nreturn [\n    'confiables' => env('TRUSTED_PROXIES', '*'),\n];\n",
        'h04-config-'
    );

    $candado = new ProxiesDeConfianza(
        bootstrap: $fixtures.'/Cumple/bootstrap/app.php',
        proveedor: $fixtures.'/Cumple/app/Providers/AppServiceProvider.php',
        plantillas: [],
        configuracion: $configuracion,
    );

    expect(fn () => $candado->lasPlantillasDeDespliegueNoConfianEnCualquierProxy())
        ->toThrow(AssertionFailedError::class, 'el valor por omisión de TRUSTED_PROXIES');
});

it('acepta plantillas y valores por omisión acotados o vacíos, y las líneas comentadas no cuentan (H-04)', function () use ($fixtures): void {
    $candado = new ProxiesDeConfianza(
        bootstrap: $fixtures.'/Cumple/bootstrap/app.php',
        proveedor: $fixtures.'/Cumple/app/Providers/AppServiceProvider.php',
        plantillas: [
            plantillaDeProxiesH04("TRUSTED_PROXIES=\n"),
            plantillaDeProxiesH04("# TRUSTED_PROXIES=* nunca en producción\nTRUSTED_PROXIES=127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16\n"),
        ],
        configuracion: plantillaDeProxiesH04(
            "<?php\n\nreturn [\n    'confiables' => array_map(trim(...), explode(',', (string) env(\n        'TRUSTED_PROXIES',\n        '127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16'\n    ))),\n];\n",
            'h04-config-'
        ),
    );

    $candado->lasPlantillasDeDespliegueNoConfianEnCualquierProxy();

    $vacio = new ProxiesDeConfianza(
        bootstrap: $fixtures.'/Cumple/bootstrap/app.php',
        proveedor: $fixtures.'/Cumple/app/Providers/AppServiceProvider.php',
        plantillas: [],
        configuracion: plantillaDeProxiesH04(
            "<?php\n\nreturn ['confiables' => ProxiesDeConfianza::desde((string) env('TRUSTED_PROXIES', ''))];\n",
            'h04-config-'
        ),
    );

    $vacio->lasPlantillasDeDespliegueNoConfianEnCualquierProxy();

    expect(true)->toBeTrue();
});

it('el valor por omisión con coma final o repetido se revisa entero, y los comentarios no cuentan (H-04)', function (string $configuracion, bool $esComodin) use ($fixtures): void {
    $candado = new ProxiesDeConfianza(
        bootstrap: $fixtures.'/Cumple/bootstrap/app.php',
        proveedor: $fixtures.'/Cumple/app/Providers/AppServiceProvider.php',
        plantillas: [],
        configuracion: plantillaDeProxiesH04($configuracion, 'h04-config-'),
    );

    if ($esComodin) {
        expect(fn () => $candado->lasPlantillasDeDespliegueNoConfianEnCualquierProxy())
            ->toThrow(AssertionFailedError::class, 'el valor por omisión de TRUSTED_PROXIES');

        return;
    }

    $candado->lasPlantillasDeDespliegueNoConfianEnCualquierProxy();

    expect(true)->toBeTrue();
})->with([
    'multilínea con coma final' => ["<?php\n\nreturn [\n    'confiables' => env(\n        'TRUSTED_PROXIES',\n        '0.0.0.0/0',\n    ),\n];\n", true],
    'segunda aparición con comodín' => ["<?php\n\nreturn [\n    'confiables' => env('TRUSTED_PROXIES', '10.0.0.0/8'),\n    'otra' => env('TRUSTED_PROXIES', '*'),\n];\n", true],
    'comodín solo en un comentario' => ["<?php\n\n// Antes: env('TRUSTED_PROXIES', '*')\nreturn [\n    'confiables' => env('TRUSTED_PROXIES', ''),\n];\n", false],
    'respaldo con ?:' => ["<?php\n\nreturn [\n    'confiables' => env('TRUSTED_PROXIES') ?: '*',\n];\n", true],
    'respaldo con ??' => ["<?php\n\nreturn [\n    'confiables' => env('TRUSTED_PROXIES') ?? \"0.0.0.0/0\",\n];\n", true],
    'literal compuesto acotado seguido de otra clave' => ["<?php\n\nreturn [\n    'confiables' => env('TRUSTED_PROXIES', '127.0.0.1' . ',::1'),\n    'nota' => 'cualquier cosa, incluso *',\n];\n", false],
]);

it('la plantilla con comentario tras un tabulador se lee sin el comentario (H-04)', function () use ($fixtures): void {
    $candado = new ProxiesDeConfianza(
        bootstrap: $fixtures.'/Cumple/bootstrap/app.php',
        proveedor: $fixtures.'/Cumple/app/Providers/AppServiceProvider.php',
        plantillas: [plantillaDeProxiesH04("TRUSTED_PROXIES=*\t# temporal\n")],
        configuracion: $fixtures.'/Cumple/config/no-existe.php',
    );

    expect(fn () => $candado->lasPlantillasDeDespliegueNoConfianEnCualquierProxy())
        ->toThrow(AssertionFailedError::class, 'TRUSTED_PROXIES=*');
});

it('detecta los comodines con espacios dentro de una lista (H-04)', function () use ($cumple): void {
    TrustProxies::at(['10.0.0.0/8', ' 0.0.0.0/0 ']);

    expect(fn () => $cumple->noSeConfiaEnCualquierProxy())
        ->toThrow(AssertionFailedError::class, 'se confía en cualquier proxy');
});

it('registrar() y la fachada exponen la comprobación de plantillas a los consumidores (H-04)', function (): void {
    // Sin esto, el método nuevo podría existir y probarse acá sin que ningún sistema lo corra.
    $registrar = new ReflectionMethod(ProxiesDeConfianza::class, 'registrar');
    $fuente = implode('', array_slice(
        (array) file((string) $registrar->getFileName()),
        (int) $registrar->getStartLine() - 1,
        (int) $registrar->getEndLine() - (int) $registrar->getStartLine() + 1,
    ));

    expect($fuente)->toContain('lasPlantillasDeDespliegueNoConfianEnCualquierProxy()');

    $parametros = array_map(
        fn (ReflectionParameter $p): string => $p->getName(),
        (new ReflectionMethod(Candados::class, 'proxiesDeConfianza'))->getParameters(),
    );

    expect($parametros)->toBe(['claveDeConfiguracion', 'bootstrap', 'proveedor', 'plantillas', 'configuracion', 'variableDeEntorno']);

    // Y que los reenvía al constructor, no que solo los declara.
    $fachada = new ReflectionMethod(Candados::class, 'proxiesDeConfianza');
    $cuerpo = implode('', array_slice(
        (array) file((string) $fachada->getFileName()),
        (int) $fachada->getStartLine() - 1,
        (int) $fachada->getEndLine() - (int) $fachada->getStartLine() + 1,
    ));

    expect($cuerpo)
        ->toContain('plantillas: $plantillas')
        ->toContain('configuracion: $configuracion')
        ->toContain('variableDeEntorno: $variableDeEntorno');
});

it('sin plantillas ni config en la raíz deja constancia de que revisó (H-04)', function () use ($cumple): void {
    // La raíz de la fixture que cumple no tiene .env*.example ni config/proxies.php.
    $antes = Assert::getCount();

    $cumple->lasPlantillasDeDespliegueNoConfianEnCualquierProxy();

    expect(Assert::getCount())->toBeGreaterThan($antes);
});
```

Agregar `use Hefesto\Candados\Candados;` y `use PHPUnit\Framework\Assert;` en los `use` del archivo (es la única
edición fuera del final del archivo). Contrato de la fachada: `Candados::proxiesDeConfianza()` pasa los seis
argumentos al constructor por nombre (`plantillas: $plantillas`, etc.).

**Comandos** (rojo y verde, idénticos): `XDEBUG_MODE=off ./vendor/bin/pest tests/Candados/ProxiesDeConfianzaTest.php`
y, solo en verde, también `XDEBUG_MODE=off ./vendor/bin/pest tests/Adopcion`.

**Criterios de aceptación:** los 8 casos del primer dataset y los 5 del de plantillas fallan hoy (hoy: los primeros
pasan en verde porque `in_array` no los ve; los de plantilla/config dan `Error` por parámetro desconocido) y quedan en
verde tras el arreglo; los casos acotados siguen verdes; los 8 tests previos del archivo intactos; `tests/Adopcion`
verde con 0 failed y un test más que antes (el `it()` nuevo de `registrar()`; la raíz `tests/Fixtures/Cumple` no tiene
plantillas).

## Tarea 2 — H-05: ErroresNoSalenDelPais atrapa el punto final, otro SaaS y la llamada de adorno

**Archivos:** `src/Candados/ErroresNoSalenDelPais.php`, `tests/Fixtures/App/Support/ReporteDeErrores.php`,
`tests/Candados/ErroresNoSalenDelPaisTest.php`.

### Contrato
- `DSN_AJENOS` agrega, al final y en este orden:
  `'https://clave@o123456.ingest.sentry.io./4501'` (comentario: host con punto final, DNS lo resuelve igual),
  `'https://clave@O123456.INGEST.SENTRY.IO/4501'`, `'https://clave@app.glitchtip.com/4501'` (comentario: GlitchTip
  en la nube también es extranjero; el propio es autoalojado). `DSN_PROPIOS` y `DSN_ILEGIBLES` no cambian.
- Fixture que cumple (`tests/Fixtures/App/Support/ReporteDeErrores.php`): `AJENOS = ['sentry.io', 'glitchtip.com']` y
  `$host = rtrim(strtolower($host), '.');`. **Justificación de tocar una fixture existente:** codifica el defecto
  (acepta el punto final y la nube de GlitchTip); el primer test del archivo, que recorre `DSN_AJENOS`, la ejercita.
- `elBootstrapUsaLaComprobacion()`:
  1. `$codigo` = el bootstrap tras `token_get_all`, reemplazando cada token `T_COMMENT`/`T_DOC_COMMENT` por un espacio.
  2. `Assert::assertStringContainsString($this->llamada(), $codigo, …)` con el mensaje ACTUAL
     (`'bootstrap/app.php engancha Sentry sin comprobar a dónde van las trazas: falta '.$this->llamada()`): así la
     aserción siempre cuenta.
  3. Con `$l = preg_quote($this->llamada(), '/')` y `$ns = '(?:\\\\?[A-Za-z_]\w*\\\\)*'`: si
     `preg_match("/(?:\|\||\bor\b)[\s(]*{$ns}{$l}|{$l}[\s)]*(?:\|\||\bor\b)/i", $codigo) === 1` (los paréntesis
     opcionales cubren `(… && X::f()) || true` y `true || (X::f())`; no cruza `{`, así que no confunde un `||` del cuerpo
     del `if`) → `Assert::fail('bootstrap/app.php
     consulta '.$this->llamada().' pero la combina con «||»/«or»: el enganche ya no depende de a dónde van las trazas')`.
  4. Si `preg_match("/!\s*\(*\s*{$ns}{$l}/", $codigo) === 1` → `Assert::fail('bootstrap/app.php niega
     '.$this->llamada().': engancha Sentry justo cuando las trazas salen del país')` (crítica de Copilot, ronda 1).

### Tests de aceptación (agregar al final de `tests/Candados/ErroresNoSalenDelPaisTest.php`)

```php
/*
 * H-05 (auditoría 2026-12-01): la lista de ajenos tiene que atrapar a la clase que solo
 * mira «sentry.io» sin normalizar, y el bootstrap no se conforma con la llamada de adorno.
 */
function bootstrapH05(string $codigo): string
{
    $ruta = (string) tempnam(sys_get_temp_dir(), 'h05-bootstrap-');
    file_put_contents($ruta, "<?php\n\n".$codigo."\n");

    return $ruta;
}

it('la lista de DSN ajenos atrapa a la clase que solo mira sentry.io sin normalizar el host (H-05)', function (): void {
    $soloSentry = new class
    {
        public static function vaADestinoPropio(): bool
        {
            $dsn = trim((string) config('sentry.dsn'));
            $host = $dsn === '' ? null : parse_url($dsn, PHP_URL_HOST);

            if (! is_string($host) || $host === '') {
                return false;
            }

            $host = strtolower($host);

            return $host !== 'sentry.io' && ! str_ends_with($host, '.sentry.io');
        }
    };

    $candado = new ErroresNoSalenDelPais(clase: $soloSentry::class);
    $atrapados = [];

    foreach (ErroresNoSalenDelPais::DSN_AJENOS as $dsn) {
        try {
            $candado->rechazaUnDsnAjeno($dsn);
        } catch (AssertionFailedError) {
            $atrapados[] = $dsn;
        }
    }

    expect($atrapados)
        ->toContain('https://clave@o123456.ingest.sentry.io./4501')
        ->toContain('https://clave@app.glitchtip.com/4501');
});

it('la lista de DSN ajenos atrapa a la clase que no pasa el host a minúsculas (H-05)', function (): void {
    $sinMinusculas = new class
    {
        public static function vaADestinoPropio(): bool
        {
            $dsn = trim((string) config('sentry.dsn'));
            $host = $dsn === '' ? null : parse_url($dsn, PHP_URL_HOST);

            if (! is_string($host) || $host === '') {
                return false;
            }

            $host = rtrim($host, '.');

            return $host !== 'sentry.io' && ! str_ends_with($host, '.sentry.io')
                && $host !== 'glitchtip.com' && ! str_ends_with($host, '.glitchtip.com');
        }
    };

    $candado = new ErroresNoSalenDelPais(clase: $sinMinusculas::class);
    $atrapados = [];

    foreach (ErroresNoSalenDelPais::DSN_AJENOS as $dsn) {
        try {
            $candado->rechazaUnDsnAjeno($dsn);
        } catch (AssertionFailedError) {
            $atrapados[] = $dsn;
        }
    }

    expect($atrapados)->toBe(['https://clave@O123456.INGEST.SENTRY.IO/4501']);
});

it('la clase que cumple rechaza el host con punto final, en mayúsculas y la nube de GlitchTip (H-05)', function (string $dsn) use ($cumple): void {
    $cumple->rechazaUnDsnAjeno($dsn);

    expect(true)->toBeTrue();
})->with([
    'https://clave@o123456.ingest.sentry.io./4501',
    'https://clave@O123456.INGEST.SENTRY.IO./4501',
    'https://clave@app.glitchtip.com/4501',
    'https://clave@glitchtip.com/4501',
]);

it('no se conforma con la llamada en un comentario ni anulada con || (H-05)', function (string $codigo): void {
    $candado = new ErroresNoSalenDelPais(clase: ReporteDeErrores::class, bootstrap: bootstrapH05($codigo));

    expect(fn () => $candado->elBootstrapUsaLaComprobacion())
        ->toThrow(AssertionFailedError::class, 'ReporteDeErrores::vaADestinoPropio()');
})->with([
    'comentario de línea' => ["// ReporteDeErrores::vaADestinoPropio()\nif (class_exists(Integration::class)) {\n    Integration::handles(\$exceptions);\n}"],
    'comentario de bloque' => ["/* if (ReporteDeErrores::vaADestinoPropio()) */\nIntegration::handles(\$exceptions);"],
    'anulada con || true' => ["if (ReporteDeErrores::vaADestinoPropio() || true) {\n    Integration::handles(\$exceptions);\n}"],
    'anulada con true ||' => ["if (true || ReporteDeErrores::vaADestinoPropio()) {\n    Integration::handles(\$exceptions);\n}"],
    'anulada con or' => ["if (ReporteDeErrores::vaADestinoPropio() or true) {\n    Integration::handles(\$exceptions);\n}"],
    'anulada tras un paréntesis' => ["if ((class_exists(Integration::class) && ReporteDeErrores::vaADestinoPropio()) || true) {\n    Integration::handles(\$exceptions);\n}"],
    'anulada antes de un paréntesis' => ["if (true || (ReporteDeErrores::vaADestinoPropio())) {\n    Integration::handles(\$exceptions);\n}"],
    'negada con !' => ["if (! ReporteDeErrores::vaADestinoPropio()) {\n    Integration::handles(\$exceptions);\n}"],
    'negada con nombre completo y paréntesis' => ["if (!(\\Hefesto\\Shared\\Errores\\ReporteDeErrores::vaADestinoPropio())) {\n    Integration::handles(\$exceptions);\n}"],
]);

it('acepta la llamada real, también junto a class_exists con && y con nombre completo (H-05)', function (string $codigo): void {
    $candado = new ErroresNoSalenDelPais(clase: ReporteDeErrores::class, bootstrap: bootstrapH05($codigo));

    $candado->elBootstrapUsaLaComprobacion();

    expect(true)->toBeTrue();
})->with([
    'sola' => ["if (ReporteDeErrores::vaADestinoPropio()) {\n    Integration::handles(\$exceptions);\n}"],
    'con class_exists &&' => ["if (class_exists(Integration::class) && ReporteDeErrores::vaADestinoPropio()) {\n    Integration::handles(\$exceptions);\n}"],
    'nombre completo' => ["if (\\Hefesto\\Shared\\Errores\\ReporteDeErrores::vaADestinoPropio()) {\n    Integration::handles(\$exceptions);\n}"],
    'comentario que la nombra además de la llamada' => ["// Ver ReporteDeErrores::vaADestinoPropio()\nif (ReporteDeErrores::vaADestinoPropio()) {\n    Integration::handles(\$exceptions);\n}"],
    'un || en el cuerpo del if no cuenta' => ["if (ReporteDeErrores::vaADestinoPropio()) {\n    \$activo = \$a || \$b;\n    Integration::handles(\$exceptions);\n}"],
]);
```

**Comando** (rojo y verde): `XDEBUG_MODE=off ./vendor/bin/pest tests/Candados/ErroresNoSalenDelPaisTest.php`.

**Criterios:** los casos defectuosos (lista sin los ajenos nuevos, incluida la entrada en mayúsculas; fixture que acepta
el punto final; los 9 bootstraps de adorno) fallan hoy y pasan tras el arreglo; los 5 bootstraps correctos y los 10
tests previos siguen verdes (el primero requiere la fixture actualizada). `0 failed`.

## Tarea 3 — H-06: HigieneDeLaEtapaDeAssets mira lo que ejecuta la shell, en todas las etapas Node

**Archivos:** `src/Candados/HigieneDeLaEtapaDeAssets.php`, `tests/Candados/HigieneDeLaEtapaDeAssetsTest.php`.

### Contrato (algoritmo de `laEtapaNoInstalaDeMas()`; firma pública y mensajes existentes se mantienen)
1. Leer el Dockerfile (`contenidoDe`, mensaje `'el Dockerfile'` igual que hoy). Quitar las líneas cuyo primer carácter
   no blanco es `#` (`/^[ \t]*#[^\n]*\n?/m`), como hace Docker, y DESPUÉS unir continuaciones (`/\\\\\s*\n\s*/` → `' '`).
2. Partir en etapas con `preg_split('/^(?=FROM\s)/mi', …)`. Una etapa es Node si su línea `FROM` calza
   `/^FROM\s+(?:--\S+\s+)*(?:\S+\/)?node[:@\s]/i` (acepta `--platform=…` y prefijo de registro). La etapa de assets es
   la etapa Node cuya LÍNEA `FROM` (solo la primera línea de la etapa) calza `/\bAS\s+assets\b/i`. Si no hay, falla con
   el mensaje ACTUAL («ya no tiene una etapa…»).
3. Comandos de shell de cada etapa Node (todas las líneas tras el `FROM`):
   - línea `RUN …`: al cuerpo se le quitan primero los flags de BuildKit iniciales (`/^(?:--\S+\s+)*/`, p. ej.
     `--mount=type=cache,target=/root/.npm`, `--network=…`). Luego:
     - si empieza con `[` es forma exec → `json_decode`; si no es lista de strings, se ignora. Si el primer elemento
       (por `basename`) es `sh`, `bash`, `ash` o `dash`: recorrer los elementos siguientes mientras empiecen con `-`
       hasta encontrar uno que calce `/^-[a-zA-Z]*c$/` (`-c`, `-ec`, `-lc`, `-euc`; también `-e`, `-c` separados);
       el elemento SIGUIENTE a ese se analiza como cuerpo shell (regla de abajo). Si no aparece ningún `-…c`, o el
       programa no es una shell, los elementos del array SON los tokens de un único comando (sin `implode` ni re-partir,
       sin cortar comentarios);
     - si contiene un heredoc (`/<<-?\s*([\'"]?)(\w+)\1/`): se recuerda el delimitador (grupo 2), se quita el marcador
       y lo que quede en la misma línea (p. ej. `&& npm install x`) se analiza como cuerpo shell;
     - si no, cuerpo shell.
   - Estado del heredoc: mientras haya un delimitador abierto por un `RUN`, TODAS las líneas siguientes son cuerpo shell,
     SIN aplicar ningún filtro de instrucciones Dockerfile (una línea `env NODE_ENV=production npm install x` es shell,
     no la instrucción `ENV`), hasta la línea que calce `/^\s*DELIM\s*$/` (con `preg_quote(DELIM, '/')`), que cierra.
     Si el heredoc lo abre otra instrucción (`COPY <<EOF …`, `ADD <<EOF …`), sus líneas se SALTAN hasta el cierre (son
     contenido de archivo, no shell). Fuera de un heredoc, solo las líneas `RUN` aportan comandos.
   - cuerpo shell: cortar comentarios con `/(^|[ \t])#[^\n]*/m` → `'$1'` (SIN `/s`: cada comentario llega solo hasta el
     fin de SU línea, así un `sh -c` multilínea no pierde las líneas siguientes); partir en comandos por
     `/&&|\|\||[;|&\n]/` (incluye `&` simple: `npm ci … & npm install x` son dos comandos); tokens por `/\s+/` sin
     vacíos.
   - Shell anidada en forma shell: si tras los descartes de abajo el programa es `sh`, `bash`, `ash` o `dash` y alguna
     de sus opciones iniciales calza `/^-[a-zA-Z]*c$/`, el resto del comando DESPUÉS de esa opción (en el texto
     original del comando, no en los tokens) se analiza como cuerpo shell, quitando una capa de comillas simples o
     dobles que lo envuelvan; un solo nivel de anidamiento (crítica de Copilot, ronda 2: `RUN sh -c 'npm install x'`).
   - Para cada comando que venga de un cuerpo shell: antes de lo siguiente, quitar del primer token los `(`, `{` y `!`
     iniciales (si el token queda vacío, se descarta) y descartar en bucle las palabras reservadas iniciales `then`,
     `do`, `else`, `elif`, `if`, `while`, `until`, `time` y `exec`; quitar también `)` y `}` finales del último token
     (crítica de Copilot, ronda 1: `if true; then npm install x; fi` y `RUN (npm install x)` daban verde).
   - Para TODO comando (shell o exec): descartar en bucle, mientras el primer token sea uno de ellos, tokens
     `VAR=valor` (`/^[A-Za-z_]\w*=/`), `env` (por `basename`) y las opciones de `env` que empiezan con `-`; si la opción
     es `-u`, `--unset`, `-C` o `--chdir` (sin `=`), se descarta también el token siguiente, que es su argumento
     Si la opción es `-S`, `--split-string` o empieza con `--split-string=`, el comando se clasifica como prohibido
     sin analizar más (rechazo conservador, crítica de Copilot ronda 3). Programa = `basename`
     del primer token restante.
4. Clasificar: `npm` con primer argumento no-opción `ci` → instalación `npm ci`; `npm` con `run`/`run-script` → permitido;
   cualquier otro `npm` (install, i, add, rebuild, update, exec, x, link…) y `npx`, `pnpm`, `pnpx`, `yarn`, `bun`,
   `bunx`, `corepack` → prohibido.
5. Aserciones, en este orden:
   - número de `npm ci` en la etapa de assets === 1 (mensaje ACTUAL: «la etapa de assets tiene N invocaciones de
     «npm ci» y debería tener exactamente una»);
   - por cada `npm ci` de CUALQUIER etapa Node (en orden), `$npmCi` = `implode(' ', $tokens)`; antes, normalizar el
     par de tokens `--omit` `dev` a un único `--omit=dev`. Luego
     `Assert::assertContains('--omit=dev', $tokens, <mensaje ACTUAL del --omit=dev, con demo-engine>)` y
     `Assert::assertContains('--ignore-scripts', $tokens, <mensaje ACTUAL>)`. Se usa `assertContains` (y no
     `assertTrue`) a propósito: el texto de PHPUnit («…contains '--omit=dev'») es lo que hace que el test existente
     `detecta el «npm ci» a secas…` encuentre `--omit=dev` en el mensaje;
   - `Assert::assertSame([], $prohibidos, 'esto vuelve a instalar o a reconstruir paquetes dentro de una etapa Node y
     deshace --omit=dev/--ignore-scripts, o ejecuta código de terceros durante el build: '.implode('; ', $prohibidos))`.
- `etapaDeAssets()` puede reemplazarse por los helpers nuevos; `loQueNecesitaElBundleEstaEnDependencies()` y
  `produccionSoloHablaConElRegistroDeNpm()` no cambian.

### Tests de aceptación (agregar al final de `tests/Candados/HigieneDeLaEtapaDeAssetsTest.php`)

```php
/*
 * H-06 (auditoría 2026-12-01): el flag se juzga por lo que ejecuta la shell, no por la
 * línea, y en todas las etapas Node.
 */
function dockerfileH06(string $contenido): string
{
    $ruta = (string) tempnam(sys_get_temp_dir(), 'h06-dockerfile-');
    file_put_contents($ruta, $contenido);

    return $ruta;
}

it('no se conforma con flags comentados ni con instalaciones de más en una etapa Node (H-06)', function (string $dockerfile, string $mensaje) use ($fixtures): void {
    $candado = new HigieneDeLaEtapaDeAssets(
        dockerfile: dockerfileH06($dockerfile),
        packageJson: $fixtures.'/Cumple/package-assets.json',
        packageLock: $fixtures.'/Cumple/package-lock-assets.json',
    );

    expect(fn () => $candado->laEtapaNoInstalaDeMas())
        ->toThrow(AssertionFailedError::class, $mensaje);
})->with([
    'flags dentro de un comentario' => [
        "FROM node:22-alpine AS assets\nRUN npm ci # --omit=dev --ignore-scripts\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        '--omit=dev',
    ],
    'npm rebuild encadenado' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts && npm rebuild\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'npm install encadenado' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts && npm install ffmpeg-static\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'otro RUN npm install en la etapa' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN npm install ffmpeg-static\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'npx que descarga un paquete' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN npx --yes cowsay hola\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'heredoc con npm install' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN <<EOF\nnpm install ffmpeg-static\nEOF\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'install con flag de BuildKit' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN --mount=type=cache,target=/root/.npm npm install ffmpeg-static\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'install en forma exec con sh -c' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN [\"sh\", \"-c\", \"npm install ffmpeg-static\"]\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'install detrás de env VAR=' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN env NODE_ENV=production npm install ffmpeg-static\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'install encadenado a un heredoc' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN <<EOF && npm install ffmpeg-static\necho hola\nEOF\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'sh -c multilínea con un comentario antes del install' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN [\"sh\", \"-c\", \"echo ok # nota\\nnpm install ffmpeg-static\"]\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'sh -ec en forma exec' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN [\"sh\", \"-ec\", \"npm install ffmpeg-static\"]\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'env -u con argumento delante del install' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN env -u CI npm install ffmpeg-static\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'env dentro de un heredoc' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN <<EOF\nenv NODE_ENV=production npm install ffmpeg-static\nEOF\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'install dentro de un if de shell' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN if true; then npm install ffmpeg-static; fi\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'install en segundo plano con & simple' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts & npm install ffmpeg-static\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'install dentro de sh -c en forma shell' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN sh -c 'npm install ffmpeg-static'\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'env -S que divide y ejecuta un install' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN env -S \"npm install ffmpeg-static\"\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'install dentro de un subshell' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN (npm install ffmpeg-static)\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        'vuelve a instalar o a reconstruir',
    ],
    'flags como un solo argumento de la forma exec' => [
        "FROM node:22-alpine AS assets\nRUN [\"npm\", \"ci\", \"--omit=dev --ignore-scripts\"]\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n",
        '--omit=dev',
    ],
    'segunda etapa Node con npm ci a secas' => [
        "FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN npm run build\nFROM node:22-alpine AS otra\nRUN npm ci\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\nCOPY --from=otra /app/public/build /app/public/build\n",
        '--omit=dev',
    ],
]);

it('acepta la etapa correcta escrita de otras formas válidas (H-06)', function (string $dockerfile) use ($fixtures): void {
    $candado = new HigieneDeLaEtapaDeAssets(
        dockerfile: dockerfileH06($dockerfile),
        packageJson: $fixtures.'/Cumple/package-assets.json',
        packageLock: $fixtures.'/Cumple/package-lock-assets.json',
    );

    $candado->laEtapaNoInstalaDeMas();

    expect(true)->toBeTrue();
})->with([
    'flags partidos con continuación' => ["FROM node:22-alpine AS assets\nWORKDIR /app\nRUN npm ci \\\n    --omit=dev \\\n    --ignore-scripts\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\nCOPY --from=assets /app/public/build /app/public/build\n"],
    'comentario de línea dentro de la continuación' => ["FROM node:22-alpine AS assets\nRUN npm ci \\\n    # sin devDependencies ni postinstall\n    --omit=dev --ignore-scripts\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n"],
    'comentario después de los flags' => ["FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts # sin postinstall\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n"],
    'omit con espacio' => ["FROM node:22-alpine AS assets\nRUN npm ci --omit dev --ignore-scripts\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n"],
    'build encadenado' => ["FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts && npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n"],
    'plataforma y registro en el FROM' => ["FROM --platform=\$BUILDPLATFORM docker.io/library/node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n"],
    'npm ci con caché de BuildKit' => ["FROM node:22-alpine AS assets\nRUN --mount=type=cache,target=/root/.npm npm ci --omit=dev --ignore-scripts\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n"],
    'npm ci en forma exec' => ["FROM node:22-alpine AS assets\nRUN [\"npm\", \"ci\", \"--omit=dev\", \"--ignore-scripts\"]\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n"],
    'heredoc de COPY con texto que parece un install' => ["FROM node:22-alpine AS assets\nCOPY <<EOF /app/LEEME.txt\nnpm install no se usa en esta imagen\nEOF\nRUN npm ci --omit=dev --ignore-scripts\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n"],
    'otra etapa nombra assets en su cuerpo' => ["FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\nLABEL nota=\"copiado desde la etapa AS assets\"\nCOPY --from=assets /app/public/build /app/public/build\n"],
    'la imagen final instala node con apk' => ["FROM node:22-alpine AS assets\nRUN npm ci --omit=dev --ignore-scripts\nRUN npm run build\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\nRUN apk add --no-cache curl nodejs npm\nCOPY --from=assets /app/public/build /app/public/build\n"],
]);
```

**Comando** (rojo y verde): `XDEBUG_MODE=off ./vendor/bin/pest tests/Candados/HigieneDeLaEtapaDeAssetsTest.php`.

**Criterios:** los 21 casos defectuosos fallan tras el arreglo con el mensaje indicado (hoy 20 pasan en verde por
`str_contains` de línea o porque la etapa/comando extra no se mira; `flags como un solo argumento de la forma exec` hoy
falla por otro mensaje, «0 invocaciones»); los 11 válidos pasan (hoy `omit con espacio`, `plataforma y registro`,
`npm ci con caché de BuildKit` y `npm ci en forma exec` fallan: es ampliación, no regresión); los 11 tests previos
intactos; `0 failed`. Los Dockerfile de los cuatro consumidores
(etapa `assets` con `npm ci --omit=dev --ignore-scripts` y `npm run build`, sin otra etapa Node) siguen pasando.

## Tarea 4 — H-07: PwaSinRestosDelScaffold mira el hash primero, el registro de verdad y otros nombres

**Archivos:** `src/Candados/PwaSinRestosDelScaffold.php`, `tests/Candados/PwaSinRestosDelScaffoldTest.php`.

### Contrato
- `textoDeLasVistas()` devuelve el texto SIN comentarios: quitar `/\{\{--.*?--\}\}/s`, `/<!--.*?-->/s`,
  `/\/\*.*?\*\//s` y los comentarios de línea JS `/(^|[\s;{}()>])\/\/[^\n]*/m` → `'$1'` (exige antes inicio de línea,
  blanco o `; { } ( ) >`, así que respeta `http://`, `https://` y `src="//…"`, donde antes de `//` hay `:` o `"`).
  (Lo usan las tres comprobaciones.)
- Service workers candidatos (reemplaza `archivos('sw*.js')` en `noSeSirveNingunServiceWorkerQueNadieRegistre`):
  recorrido recursivo de `public/` excluyendo los subdirectorios de primer nivel `build`, `vendor`, `storage`; entra todo
  `.js` cuyo nombre calce `/^(sw.*|.*service-?worker.*)\.js$/i` **o** cuyo contenido calce
  `/addEventListener\s*\(\s*[\'"]fetch[\'"]|\bonfetch\s*=/`. Ordenados por ruta. El caso vacío conserva
  `dejarConstanciaSiNoHayNadaQueRevisar(…, 'sw*.js')` (mensaje igual).
- La «ruta relativa» de un archivo es su ruta respecto de `public/` con `/` (en la raíz = el nombre de siempre). Los
  mensajes usan `«public/{$relativa}»`; `excepciones` se busca por `$relativa` (compatible: en la raíz es el nombre).
- Manifests: sin cambio de alcance (`manifest*.webmanifest` en la raíz).
- `evaluarArchivoSinUso()` — nuevo ORDEN: (1) excepción declarada (igual que hoy, incluido el mensaje «no trae motivo»);
  (2) hash del andamio: si calza, `Assert::fail` SIEMPRE, esté o no usado. Prefijo: si está usado
  `"se sirve «public/{$relativa}» y una vista {$verbo}: "`, si no, el actual
  `"se sirve «public/{$relativa}» pero ninguna vista {$verbo}: "`; cuerpo del mensaje igual al actual (contiene
  «BYTE A BYTE» y «Bórralo»); (3) si está usado → `Assert::assertTrue($usado, …)` (aserción real) y `return`; (4) test dedicado; (5) ambiguo (ambos mensajes actuales).
- «Usado» se decide así. Regla de borde común, como regex completa:
  `'/(?<=^|[\'"\x60(=])\/?'.preg_quote($relativa, '/').'(?![\w.\/-])/'`: la ruta va precedida por inicio de texto,
  comilla, acento grave, `(` o `=`, y una barra opcional, y NO va seguida por `[\w.\/-]`. Se aplica SIEMPRE sobre un
  texto que conserva sus delimitadores (las comillas del argumento, o `href=` con sus comillas): nunca sobre el valor
  ya desnudo. Así `'/js/sw.js'` no cuenta
  como registro de `public/sw.js` (antes de `sw.js` hay `/js/`, no un delimitador). Para `{{ asset('sw.js') }}` el
  delimitador es la `'` de `asset(`.
  - worker → en el texto sin comentarios, por cada `serviceWorker\s*\.\s*register\s*\(`, se toma el PRIMER argumento:
    desde el `(` hasta la primera `,` o `)` de nivel cero, admitiendo saltos de línea y paréntesis anidados de
    `asset(...)`, acotado a 300 caracteres. El worker está usado si algún primer argumento cumple la regla de borde.
    Nada de lo que venga después del primer argumento (otras sentencias en la misma línea) cuenta.
  - manifest → existe una etiqueta `/<link\b[^>]*>/i` que contenga `rel\s*=\s*["\']?manifest(?=["\'\s>/])` (el token completo: `manifest-icon` no vale; crítica de Copilot, ronda 1) y cuyo atributo,
    extraído CON su `href=` y sus comillas por `/\bhref\s*=\s*("[^"]*"|\'[^\']*\'|[^\s>]+)/i` (se toma el match
    completo, grupo 0), cumpla la regla de borde. Vale `href="/m.webmanifest"`, `href=/m.webmanifest` (precede `=`) y
    `href="{{ asset('m.webmanifest') }}"` (precede `'`). Un `<a href>` o un comentario no cuentan.
  Ya no vale `str_contains` del nombre.
- `cadaServiceWorkerRegistradoExiste()` no cambia salvo que lee el texto sin comentarios.

### Tests de aceptación (agregar al final de `tests/Candados/PwaSinRestosDelScaffoldTest.php`)

```php
/*
 * H-07 (auditoría 2026-12-01): el sw.js del andamio registrado era el caso peligroso y
 * pasaba en verde; una mención en un comentario bastaba; otros nombres y public/js/ no
 * se revisaban.
 */
function directorioH07(): string
{
    $directorio = sys_get_temp_dir().'/h07-'.uniqid('', true);
    mkdir($directorio, 0777, true);

    return $directorio;
}

it('rechaza el service worker del scaffold aunque una vista lo registre o lo nombre (H-07)', function (string $vista) use ($fixtures): void {
    [$publico, $vistas] = [directorioH07(), directorioH07()];
    copy($fixtures.'/NoCumple/public/sw.js', $publico.'/sw.js');
    file_put_contents($vistas.'/app.blade.php', $vista);

    $candado = new PwaSinRestosDelScaffold($publico, $vistas, $fixtures.'/pwa-tests-vacio');

    expect(fn () => $candado->noSeSirveNingunServiceWorkerQueNadieRegistre())
        ->toThrow(AssertionFailedError::class, 'BYTE A BYTE');
})->with([
    'registrado de verdad' => ["<script>navigator.serviceWorker.register('/sw.js')</script>"],
    'mencionado en un comentario Blade' => ['{{-- sw.js ya no se usa --}}'],
    'registro dentro de un comentario HTML' => ["<!-- <script>navigator.serviceWorker.register('/sw.js')</script> -->"],
]);

it('no se conforma con una mención en comentario y revisa otros nombres y subdirectorios (H-07)', function (string $archivo, string $vista) use ($fixtures): void {
    [$publico, $vistas] = [directorioH07(), directorioH07()];
    @mkdir(dirname($publico.'/'.$archivo), 0777, true);
    file_put_contents($publico.'/'.$archivo, "self.addEventListener('fetch', (e) => e.respondWith(caches.match(e.request)));\n");
    file_put_contents($vistas.'/app.blade.php', $vista);

    $candado = new PwaSinRestosDelScaffold($publico, $vistas, $fixtures.'/pwa-tests-vacio');

    expect(fn () => $candado->noSeSirveNingunServiceWorkerQueNadieRegistre())
        ->toThrow(AssertionFailedError::class, "«public/{$archivo}» pero ninguna vista lo registra");
})->with([
    'sw propio nombrado solo en un comentario Blade' => ['sw-propio.js', '{{-- sw-propio.js queda para después --}}'],
    'service-worker.js en la raíz' => ['service-worker.js', '<html></html>'],
    'worker en public/js/' => ['js/sw.js', '<html></html>'],
    'worker con otro nombre, reconocido por el evento fetch' => ['js/offline.js', '<html></html>'],
    'registro comentado con // tras código' => ['sw-propio.js', "<script>iniciar(); // navigator.serviceWorker.register('/sw-propio.js')</script>"],
    'registro comentado con // al abrir el script' => ['sw-propio.js', "<script>// navigator.serviceWorker.register('/sw-propio.js')</script>"],
    'otro worker registrado con el mismo nombre en un subdirectorio' => ['sw.js', "<script>navigator.serviceWorker.register('/js/sw.js');</script>"],
    'nombrado en otra sentencia de la misma línea' => ['sw-huerfano.js', "<script>navigator.serviceWorker.register('/sw-app.js'); const viejo = '/sw-huerfano.js';</script>"],
]);

it('acepta el worker propio registrado de verdad y no confunde otro JS con un worker (H-07)', function (string $archivo, string $contenido, string $vista) use ($fixtures): void {
    [$publico, $vistas] = [directorioH07(), directorioH07()];
    @mkdir(dirname($publico.'/'.$archivo), 0777, true);
    file_put_contents($publico.'/'.$archivo, $contenido);
    file_put_contents($vistas.'/app.blade.php', $vista);

    $candado = new PwaSinRestosDelScaffold($publico, $vistas, $fixtures.'/pwa-tests-vacio');

    $candado->noSeSirveNingunServiceWorkerQueNadieRegistre();

    expect(true)->toBeTrue();
})->with([
    'raíz con scope' => ['sw-app.js', "self.addEventListener('fetch', () => {});\n", "<script>navigator.serviceWorker.register('/sw-app.js', { scope: '/app/' }).catch(() => {});</script>"],
    'registrado con asset()' => ['sw-app.js', "self.addEventListener('fetch', () => {});\n", "<script>navigator.serviceWorker.register(\"{{ asset('sw-app.js') }}\");</script>"],
    'subdirectorio registrado' => ['js/service-worker.js', "self.addEventListener('fetch', () => {});\n", "<script>navigator.serviceWorker.register('/js/service-worker.js');</script>"],
    'registro en varias líneas' => ['sw-app.js', "self.addEventListener('fetch', () => {});\n", "<script>\n    navigator.serviceWorker.register(\n        '/sw-app.js',\n        { scope: '/app/' }\n    );\n</script>"],
    'URL https en la misma vista no se toma por comentario' => ['sw-app.js', "self.addEventListener('fetch', () => {});\n", "<a href=\"https://example.com\">x</a><script>navigator.serviceWorker.register('/sw-app.js');</script>"],
    'JS que llama a fetch() no es un worker' => ['js/app.js', "fetch('/api/estado').then((r) => r.json());\n", '<html></html>'],
    'lo compilado en build/ queda fuera' => ['build/sw.js', "self.addEventListener('fetch', () => {});\n", '<html></html>'],
]);

/*
 * El manifest del andamio enlazado no tiene test propio: ninguna fixture tiene su SHA-256
 * (`tests/Fixtures/NoCumple/public/manifest.webmanifest` da 1a4c…, no 5dca…) y no se copia
 * el original desde un repo de otra entidad. El orden «hash antes que uso» vive en
 * `evaluarArchivoSinUso()`, compartido por worker y manifest, y lo prueba el test del sw.js.
 */
it('no da por enlazado un manifest propio nombrado en un comentario o en un <a href> (H-07)', function (string $vista) use ($fixtures): void {
    [$publico, $vistas] = [directorioH07(), directorioH07()];
    file_put_contents($publico.'/manifest-propio.webmanifest', '{"name":"Sistema propio","start_url":"/app/"}');
    file_put_contents($vistas.'/app.blade.php', $vista);

    $candado = new PwaSinRestosDelScaffold($publico, $vistas, $fixtures.'/pwa-tests-vacio');

    expect(fn () => $candado->noSeSirveNingunManifestQueNadieEnlace())
        ->toThrow(AssertionFailedError::class, '«public/manifest-propio.webmanifest» pero ninguna vista lo enlaza');
})->with([
    'en un comentario Blade' => ['{{-- <link rel="manifest" href="/manifest-propio.webmanifest"> --}}'],
    'en un enlace común' => ['<a href="/manifest-propio.webmanifest">descargar</a>'],
    'en un link con rel parecido' => ['<link rel="manifest-icon" href="/manifest-propio.webmanifest">'],
]);

it('acepta el manifest propio enlazado de verdad (H-07)', function (string $vista) use ($fixtures): void {
    [$publico, $vistas] = [directorioH07(), directorioH07()];
    file_put_contents($publico.'/manifest-propio.webmanifest', '{"name":"Sistema propio","start_url":"/app/"}');
    file_put_contents($vistas.'/app.blade.php', $vista);

    $candado = new PwaSinRestosDelScaffold($publico, $vistas, $fixtures.'/pwa-tests-vacio');

    $candado->noSeSirveNingunManifestQueNadieEnlace();

    expect(true)->toBeTrue();
})->with([
    'href con barra' => ['<link rel="manifest" href="/manifest-propio.webmanifest">'],
    'href sin comillas' => ['<link rel=manifest href=/manifest-propio.webmanifest>'],
    'href con asset()' => ["<link rel=\"manifest\" href=\"{{ asset('manifest-propio.webmanifest') }}\">"],
    'atributos en otro orden' => ['<link href="/manifest-propio.webmanifest" rel="manifest">'],
]);
```

**Comando** (rojo y verde): `XDEBUG_MODE=off ./vendor/bin/pest tests/Candados/PwaSinRestosDelScaffoldTest.php`
y, solo en verde, también `XDEBUG_MODE=off ./vendor/bin/pest tests/Adopcion`.

**Criterios:** los 3 + 8 casos defectuosos de workers y los 3 de manifest pasan hoy en verde (`str_contains` del
nombre, glob de raíz) y fallan tras el arreglo con el mensaje indicado; los 7 válidos de workers y los 4 de manifest
pasan; los 11 tests previos intactos; `0 failed` (el de la excepción con motivo
sigue verde porque la excepción va antes del hash; los de NoCumple siguen diciendo «ninguna vista lo registra/enlaza»).
Consumidores: `public/` de los cuatro solo tiene `js/filament/**` y ningún `.js` con evento `fetch` (grep verificado).

## Tarea 5 — H-08: CookieDeRecordarInerte prueba todas las rutas de acceso y todos los paneles

**Archivos:** `src/Candados/CookieDeRecordarInerte.php`; nuevos `tests/Candados/CookieDeRecordarInerteTest.php`,
`tests/TestCaseDosPaneles.php`, `tests/TestCaseSegundoPanelSinCandado.php`,
`tests/Fixtures/App/Providers/PanelOperadorProvider.php`,
`tests/Fixtures/App/Providers/PanelOperadorSinCandadoProvider.php`, `tests/DosPaneles/CookieDeRecordarInerteTest.php`,
`tests/SegundoPanelSinCandado/CookieDeRecordarInerteTest.php`; editar `tests/Pest.php` (dos líneas).

### Contrato
- Constante privada `RUTAS_DE_ACCESO_CONOCIDAS = ['ingresar', 'login']`. Constructor y fachada sin cambios.
- Helper privado `rutasDeAccesoFuera(): list<\Illuminate\Routing\Route>`: de `Route::getRoutes()->getRoutes()`, las que
  tienen `GET` en `methods()`, sin `{` en `uri()`, cuyo nombre no empieza con `filament.`, y que (a) tienen nombre en
  `array_unique([$this->rutaDeAccesoFuera, ...RUTAS_DE_ACCESO_CONOCIDAS])`, o (b) cuyo `gatherMiddleware()` contiene
  `'guest'`, algo que empieza con `'guest:'` o `RedirectIfAuthenticated::class`. Únicas por `uri()`, en el orden de la
  colección.
- Helper privado `empezarDeCero(): void` que corre ANTES DE CADA petición de los tres bucles de abajo:
  `Auth::forgetGuards(); session()->flush(); Cookie::flushQueuedCookies();` (`Illuminate\Support\Facades\Cookie`).
  Motivo, verificado en el vendor: `Session\Store::loadSession()` (`Store.php:116`) hace `array_replace` sobre los
  atributos que ya tenía el store, así que el `login_web_*` de la petición anterior sobrevive con el driver `array`; y
  `AddQueuedCookiesToResponse` (`:38`) lee la cola del `CookieJar` sin vaciarla, así que el `Cookie::forget()` de la
  primera ruta o panel aparecería en la respuesta de la siguiente y haría pasar `assertCookieExpired` en falso.
- `laPantallaDeAccesoDeFueraDelPanelTampocoAutenticaDesdeLaCookie()`: si la lista está vacía → `omitir()` con el
  mensaje actual. Crear la persona y la cookie UNA vez; por cada ruta: `empezarDeCero()`; `get(url('/'.ltrim(uri,'/')))`
  con la cookie; `Assert::assertFalse($this->guard()->check(), "el acceso de fuera del panel «/{$uri}» dejó la sesión
  autenticada desde la cookie")`; `$respuesta->assertCookieExpired($nombre)`. (Se quita `assertOk()`: una ruta `guest`
  puede redirigir por diseño; lo que importa es que no autentique y que vence la cookie. Justificación explícita.)
- Constante privada `RUTAS_POST_DE_ACCESO_CONOCIDAS = ['ingresar.post', 'login', 'login.post', 'login.store']`.
- `elFormularioDeAccesoDeFueraDelPanelNoDejaCookieDeRecordarAunqueLaPidan()`: candidatos POST = rutas con `POST` en
  `methods()`, sin `{` en `uri()`, cuyo nombre no empieza con `filament.`, y que (a) tienen nombre en
  `array_unique([$this->rutaDeAccesoFueraPost, ...RUTAS_POST_DE_ACCESO_CONOCIDAS])`, o (b) cuyo `uri()` es el de alguna
  `rutasDeAccesoFuera()`. Únicas por `uri()`. Así entran `POST /login/autenticar` con nombre `login.store` y un
  `POST /login` sin GET. Vacío → `omitir()` con el mensaje actual. Persona creada UNA vez; por cada candidato:
  `empezarDeCero()`, POST con `email`/`password`/`remember=1`, `assertRedirect()`, luego
  `Assert::assertNull($this->testigoGuardado($persona), "el acceso de fuera del panel «/{$uri}» sigue emitiendo el
  testigo de recordar")` y después `assertCookieMissing($nombre)` (el testigo va primero para que el mensaje nombre la
  ruta).
- `elPanelVenceLaCookieAdemasDeRechazarla()`: si `urlDelPanel` se pasó explícita, comportamiento actual (un panel). Si
  no, recorre `Filament::getPanels()` (falla con el mensaje actual de «no hay ningún panel…» si está vacío o sin
  Filament). Por cada panel: `empezarDeCero()`; `get((string) $panel->getUrl())` con la cookie;
  `Assert::assertFalse($this->guard()->check(), "el panel «{$panel->getId()}» dejó la sesión autenticada desde la
  cookie")`; `assertCookieExpired($nombre)`; si `$panel->getLoginUrl()` no es null `assertRedirect($loginUrl)`, si no
  `assertRedirect()`.
- `laPortadaNoAutenticaDesdeLaCookieYLaVenceEnElNavegador()` no cambia.
- `tests/Pest.php`: agregar al final
  `pest()->extend(TestCaseDosPaneles::class)->in('DosPaneles');` y
  `pest()->extend(TestCaseSegundoPanelSinCandado::class)->in('SegundoPanelSinCandado');` con sus `use`.

### Fixtures (contenido exacto)

`tests/Fixtures/App/Providers/PanelOperadorProvider.php`:
```php
<?php

declare(strict_types=1);

namespace Hefesto\Candados\Tests\Fixtures\App\Providers;

use Filament\Http\Middleware\Authenticate;
use Filament\Panel;

/**
 * Un segundo panel (`/operador`), protegido igual que el principal: el candado
 * tiene que recorrerlo y no conformarse con el panel por omisión.
 */
class PanelOperadorProvider extends PanelDePruebaProvider
{
    public function panel(Panel $panel): Panel
    {
        return $panel
            ->id('operador')
            ->path('operador')
            ->login()
            ->middleware($this->middlewareDelPanel())
            ->authMiddleware([
                Authenticate::class,
            ]);
    }
}
```

`tests/Fixtures/App/Providers/PanelOperadorSinCandadoProvider.php`:
```php
<?php

declare(strict_types=1);

namespace Hefesto\Candados\Tests\Fixtures\App\Providers;

/**
 * El segundo panel que alguien agrega sin el middleware que vence la cookie de
 * recordar: con ella, Authenticate abre la sesión y el MFA se salta.
 */
class PanelOperadorSinCandadoProvider extends PanelOperadorProvider
{
    protected function middlewareDelPanel(): array
    {
        return $this->middlewareHeredadoDeFilament();
    }
}
```

`tests/TestCaseDosPaneles.php`:
```php
<?php

declare(strict_types=1);

namespace Hefesto\Candados\Tests;

use Hefesto\Candados\Tests\Fixtures\App\Providers\PanelOperadorProvider;

/**
 * La aplicación que cumple, con un segundo panel también protegido.
 */
abstract class TestCaseDosPaneles extends TestCase
{
    /**
     * @return array<int, class-string>
     */
    protected function getPackageProviders($app): array
    {
        return [...parent::getPackageProviders($app), PanelOperadorProvider::class];
    }
}
```

`tests/TestCaseSegundoPanelSinCandado.php`:
```php
<?php

declare(strict_types=1);

namespace Hefesto\Candados\Tests;

use Hefesto\Candados\Tests\Fixtures\App\Providers\PanelOperadorSinCandadoProvider;

/**
 * La aplicación que cumple en todo salvo en un segundo panel sin el middleware
 * que vence la cookie de recordar.
 */
abstract class TestCaseSegundoPanelSinCandado extends TestCase
{
    /**
     * @return array<int, class-string>
     */
    protected function getPackageProviders($app): array
    {
        return [...parent::getPackageProviders($app), PanelOperadorSinCandadoProvider::class];
    }
}
```

### Tests de aceptación

`tests/Candados/CookieDeRecordarInerteTest.php` (archivo nuevo, corre sobre la aplicación que cumple):
```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados\CookieDeRecordarInerte;
use Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse;
use Illuminate\Cookie\Middleware\EncryptCookies;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Session\Middleware\StartSession;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Route;
use PHPUnit\Framework\AssertionFailedError;

/*
 * H-08 (auditoría 2026-12-01): «ninguna ruta» se probaba en tres. La ruta de acceso
 * estándar «login», o una «guest» sin nombre, fuera del grupo «web» quedaban omitidas.
 */
uses(RefreshDatabase::class);

/** Acceso fuera del grupo «web»: sin el middleware que vence la cookie de recordar. */
function accesoSinCandadoH08(?string $nombre): void
{
    $ruta = Route::middleware([EncryptCookies::class, AddQueuedCookiesToResponse::class, StartSession::class, 'guest'])
        ->get('/acceso-h08', fn (): string => 'pantalla de acceso');

    if ($nombre !== null) {
        $ruta->name($nombre);
    }

    Route::getRoutes()->refreshNameLookups();
}

it('prueba también la ruta de acceso estándar «login», no solo «ingresar» (H-08)', function (): void {
    accesoSinCandadoH08('login');

    expect(fn () => (new CookieDeRecordarInerte)->laPantallaDeAccesoDeFueraDelPanelTampocoAutenticaDesdeLaCookie())
        ->toThrow(AssertionFailedError::class, '«/acceso-h08» dejó la sesión autenticada desde la cookie');
});

it('prueba también una ruta «guest» sin nombre (H-08)', function (): void {
    accesoSinCandadoH08(null);

    expect(fn () => (new CookieDeRecordarInerte)->laPantallaDeAccesoDeFueraDelPanelTampocoAutenticaDesdeLaCookie())
        ->toThrow(AssertionFailedError::class, '«/acceso-h08» dejó la sesión autenticada desde la cookie');
});

it('la ruta «login» dentro del grupo web, que vence la cookie, pasa (H-08)', function (): void {
    Route::middleware(['web', 'guest'])->get('/acceso-h08', fn (): string => 'pantalla de acceso')->name('login');
    Route::getRoutes()->refreshNameLookups();

    (new CookieDeRecordarInerte)->laPantallaDeAccesoDeFueraDelPanelTampocoAutenticaDesdeLaCookie();

    expect(true)->toBeTrue();
});

/** POST de acceso fuera del grupo «web», con «guest» como en Laravel, que honra «remember». */
function postDeAccesoQueRecuerdaH08(string $uri, ?string $nombre): void
{
    $ruta = Route::middleware([EncryptCookies::class, AddQueuedCookiesToResponse::class, StartSession::class, 'guest'])
        ->post($uri, function (Request $request): RedirectResponse {
            Auth::attempt(
                ['email' => $request->string('email')->toString(), 'password' => $request->string('password')->toString()],
                $request->boolean('remember'),
            );

            return redirect('/');
        });

    if ($nombre !== null) {
        $ruta->name($nombre);
    }

    Route::getRoutes()->refreshNameLookups();
}

it('prueba también el POST de la ruta de acceso estándar, aunque el POST anterior haya abierto sesión (H-08)', function (): void {
    // El POST de «ingresar.post» de la aplicación que cumple corre antes y autentica sin
    // recordar: si la sesión se arrastrara, el «guest» de este POST redirigiría sin ejecutar
    // el acceso y el candado daría verde en falso.
    accesoSinCandadoH08('login');
    postDeAccesoQueRecuerdaH08('/acceso-h08', null);

    expect(fn () => (new CookieDeRecordarInerte)->elFormularioDeAccesoDeFueraDelPanelNoDejaCookieDeRecordarAunqueLaPidan())
        ->toThrow(AssertionFailedError::class, '«/acceso-h08» sigue emitiendo el testigo de recordar');
});

it('prueba el POST de acceso con nombre conocido aunque su URI no tenga GET (H-08)', function (): void {
    postDeAccesoQueRecuerdaH08('/acceso-h08/autenticar', 'login.store');

    expect(fn () => (new CookieDeRecordarInerte)->elFormularioDeAccesoDeFueraDelPanelNoDejaCookieDeRecordarAunqueLaPidan())
        ->toThrow(AssertionFailedError::class, '«/acceso-h08/autenticar» sigue emitiendo el testigo de recordar');
});

it('el POST de la aplicación que cumple sigue pasando (H-08)', function (): void {
    (new CookieDeRecordarInerte)->elFormularioDeAccesoDeFueraDelPanelNoDejaCookieDeRecordarAunqueLaPidan();

    expect(true)->toBeTrue();
});
```

`tests/DosPaneles/CookieDeRecordarInerteTest.php`:
```php
<?php

declare(strict_types=1);

use Filament\Facades\Filament;
use Hefesto\Candados\Candados\CookieDeRecordarInerte;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('con dos paneles protegidos, el candado los recorre y pasa (H-08)', function (): void {
    expect(array_keys(Filament::getPanels()))->toContain('admin')->toContain('operador');

    (new CookieDeRecordarInerte)->elPanelVenceLaCookieAdemasDeRechazarla();
});
```

`tests/SegundoPanelSinCandado/CookieDeRecordarInerteTest.php`:
```php
<?php

declare(strict_types=1);

use Filament\Facades\Filament;
use Hefesto\Candados\Candados\CookieDeRecordarInerte;
use Illuminate\Foundation\Testing\RefreshDatabase;
use PHPUnit\Framework\AssertionFailedError;

uses(RefreshDatabase::class);

it('detecta el segundo panel que deja entrar con la cookie (H-08)', function (): void {
    expect(array_keys(Filament::getPanels()))->toContain('operador');

    expect(fn () => (new CookieDeRecordarInerte)->elPanelVenceLaCookieAdemasDeRechazarla())
        ->toThrow(AssertionFailedError::class, 'el panel «operador» dejó la sesión autenticada desde la cookie');
});
```

**Comando** (rojo y verde, idéntico):
`XDEBUG_MODE=off ./vendor/bin/pest tests/Candados/CookieDeRecordarInerteTest.php tests/DosPaneles tests/SegundoPanelSinCandado tests/NoCumple/CookieDeRecordarInerteTest.php tests/Adopcion`

**Criterios:** hoy el candado solo mira `ingresar`/`ingresar.post` y el panel por omisión, así que los tests de `login`,
de la ruta `guest` sin nombre, de los dos POST y del segundo panel sin candado pasan en verde → rojo esperado (y los de
`DosPaneles`/`SegundoPanelSinCandado` pueden fallar además porque la carpeta aún no está mapeada: aceptable para el
rojo). Tras el arreglo: `0 failed`, `tests/NoCumple/CookieDeRecordarInerteTest.php` (7 tests) intacto y
`tests/Adopcion` sin ningún test omitido nuevo. Los archivos nuevos se agregan con `git -c core.fsmonitor=false add --`
antes del `commit --only`. Si al construir se ve que el segundo panel NO autentica desde la cookie
en el arnés (p. ej. por algo de Testbench), detenerse y reportarlo con la salida: no ajustar el test para que pase.

## Tarea 6 — CHANGELOG y verificación final

**Archivo:** `CHANGELOG.md`. Bajo `## [Sin publicar]`, agregar `### Seguridad` ANTES de `### Pruebas`, con una viñeta
por hallazgo (H-04…H-08), cada una diciendo qué forma de la violación pasaba en verde y qué mira ahora el candado.
Incluir una viñeta de **impacto en consumidores**: H-05 pone en rojo a los sistemas cuyo `ReporteDeErrores` (el de
`hefesto/laravel-shared`) no normaliza el punto final ni rechaza `glitchtip.com`, hasta actualizar ese paquete. Esa
viñeta dice textualmente que **requisito de publicación: esta versión exige la versión de `hefesto/laravel-shared`
que corrige `ReporteDeErrores` (punto final del host y GlitchTip en la nube)** y que los consumidores deben subir
shared antes o junto con candados (candados no depende de shared en `composer.json`; el requisito lo impone el propio
candado al ponerse en rojo). Sin subir versión ni tocar `composer.json`.

## Verificación final

Régimen del 2-dic: en el Xeon no se corren suites completas («nada de carga en este xeon nunca más», César,
2-dic 02:30). PHPStan y Pest completos se verifican en el CI del PR (jobs «Pest + PHPStan + Pint + audit (8.4)» y «Pest + PHPStan + Pint + audit (8.5)»), por el régimen del 2-dic "nada de
carga en el Xeon" (César); evidencia remota decidida por Brain/dev-1f y validada por dev-74. Esos jobs corren
`./vendor/bin/phpstan analyse` y `./vendor/bin/pest` completos. Esta sección reemplaza a los comandos de verificación final del plan original.

Remoto (CI del PR #20 en HEAD, todo pass/skipping, headRefOid = HEAD), con el comando literal del coordinador:
```bash
bash $S/verificar.sh candados-h04-h08-r3 final 'gh pr checks 20 -R buguenocesar92/hefesto-laravel-candados --watch --interval 300 && test "$(gh pr view 20 -R buguenocesar92/hefesto-laravel-candados --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 20 -R buguenocesar92/hefesto-laravel-candados --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```
Local (livianos):
```bash
bash $S/verificar.sh candados-h04-h08-r3 final './vendor/bin/pint --test'
bash $S/verificar.sh candados-h04-h08-r3 final 'composer audit'
bash $S/verificar.sh candados-h04-h08-r3 final '~/bin/carga-segura candados-h04-h08-r3-rtf -- red-team-fuzzer .'
bash $S/verificar.sh candados-h04-h08-r3 final '~/bin/carga-segura candados-h04-h08-r3-upd -- universal-pattern-detector --with-semgrep .'
```
Todo exit 0. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Crítica del plan (registro)

- Ronda 1 (Gemini): se aplicaron las 8 objeciones tras verificarlas contra el código y el vendor (fuga de sesión y de
  la cola del `CookieJar` en H-08, POST con `guest` y con otra URI; parser de `RUN` con BuildKit, exec `sh -c`, `env`,
  heredoc encadenado y `AS assets` en la línea `FROM`; regla de registro de H-07 por primer argumento y con delimitador,
  y `//` tras código; en H-04, test de `registrar()`/fachada, comentarios PHP, `preg_match_all`, coma final y `trim` en
  arreglos; en H-05, test de la entrada en mayúsculas y paréntesis alrededor de `||`/`or`; `git add` de archivos nuevos;
  conteos 8/10/11 y `0 failed`). Solo se dejó fuera el valor por omisión con arreglo (`env('X', ['*'])`), porque no es
  una forma válida de `env()` en los consumidores; queda en Fuera de alcance.
- Ronda 2 (Gemini): se aplicaron las 6 objeciones tras verificarlas: en H-06, recorte de comentarios por línea (sin
  `/s`), heredoc con estado del delimitador (cuerpo sin filtro de instrucciones; heredocs de `COPY`/`ADD` saltados),
  `sh -ec`/`-lc`/`-e -c` y opciones de `env` con argumento (`-u`, `-C`), con 4 casos defectuosos y 1 válido nuevos; en
  H-07, tests de `noSeSirveNingunManifestQueNadieEnlace()` (2 defectuosos, 3 válidos) y regla de borde como regex
  completa aplicada conservando `href=`/comillas; en H-04, literales que no cruzan comillas, `preg_quote(…, '/')`,
  comentario de plantilla tras tabulador y cobertura de `env('VAR') ?: '*'` / `?? '*'`, con tests; test de que la
  fachada reenvía los parámetros nuevos. No se agregó test del manifest del andamio ENLAZADO: ninguna fixture tiene su
  SHA-256 y no se copia el original desde un repo de otra entidad (el orden hash-antes-que-uso es código compartido y
  lo prueba el caso del sw.js). `env -S` quedó fuera de alcance.
- Ronda 3 (Copilot, zona sensible; regla vigente de dev-8a: los candados los critica Copilot y Gemini solo revisa).
  Veredicto OBJECIONES con 5 puntos. Aplicados: (1) H-05 negación `! X::f()` con contrato y 2 casos; (2) H-06 palabras
  reservadas de shell y subshell (`then`, `do`, `(`, `{`, `!`…) con 2 casos; (3) H-07 token `manifest` exacto
  (`manifest-icon` no cuenta) con un caso defectuoso y uno válido con atributos en otro orden. No aplicados: el análisis
  sintáctico completo de la condición de H-05 y de la gramática de shell (queda declarado en Fuera de alcance; las formas
  concretas que Copilot citó sí quedan cubiertas); `npm run build` que ejecute instalaciones dentro del script de
  `package.json` (fuera de alcance); H-08 rutas con parámetros (ya en Fuera de alcance); el punto 5 pide adjuntar lock y
  vendor, que no forman parte del plan (`composer.lock` está en `.gitignore` y el constructor corre `composer install`).
- Ronda 4 (Copilot, ronda 2 de Copilot): OBJECIONES con 9 puntos. Aplicado: (1) H-06 `&` simple como separador y
  `sh -c '…'` en forma shell analizado como cuerpo (un nivel), con 2 casos; (8) conteos corregidos tras contar los
  datasets (H-06: 20 defectuosos y 11 válidos; H-07: 3 + 8 de workers y 3 de manifest defectuosos, 7 y 4 válidos);
  (9) la viñeta del CHANGELOG habla de requisito de publicación, no de una restricción de `composer.json`; (2) y (6)
  alcance acotado por escrito en Fuera de alcance (H-06 mira los comandos directos del Dockerfile; H-04 mira plantillas
  y valores estáticos por omisión, no el entorno desplegado). No aplicado, con motivo: (3) `public/build` lo genera Vite
  en el build y no está versionado; (4) test del hash del manifest del andamio: sin fixture con ese SHA-256 y sin
  copiar desde otra entidad (ya registrado); (5) y (7) piden análisis sintáctico completo del `if` y descubrimiento de
  rutas parametrizadas, declarados en Fuera de alcance; (9, preflight) `tests/Pest.php`, `TestCase` y vendor existen en
  el repo y el constructor corre `composer install` antes de empezar.
- Ronda 5 (Copilot, ronda 3 de Copilot; tope de 3 rondas alcanzado): OBJECIONES con 7 puntos. Aplicado: (2) `env -S`
  / `--split-string` se rechaza de forma conservadora, con un caso (el conteo de H-06 pasa a 21 defectuosos); (6)
  `PREG_UNMATCHED_AS_NULL` para elegir el grupo de captura en H-04. No aplicado, con motivo y en Fuera de alcance: (1)
  literales PHP y llamada suelta fuera de la condición en H-05 (requiere el parser de PHP); (3) `public/build` lo genera
  Vite y no está versionado; (4) comentario JS pegado a código sin separador; (5) POST de acceso con `guest` sin nombre
  ni GET equivalente (incluirlo haría que el candado ejerza rutas de registro); (7) repite el punto de reproducibilidad.
- Prerrequisito de publicación: la entrada de CHANGELOG de la Tarea 6 debe decir que esta versión exige la versión de
  `hefesto/laravel-shared` con el arreglo de `ReporteDeErrores` (slug aparte en ese repo). Esta versión no se publica
  antes que ese arreglo.

## Fuera de alcance

- H-01, H-02 y H-03: van en el slug `candados-h01-h03` (otro worktree, ya en curso). H-09 a H-12: no se tocan.
- Gemelo municipal `laravel-muni-candados`: es otra entidad; no se toca ni se le porta nada desde acá.
- Versión, tag, release, push, PR y publicación del paquete.
- Actualizar `hefesto/laravel-shared` (`ReporteDeErrores`: punto final y `glitchtip.com`, o lista blanca): es
  PRERREQUISITO antes de publicar la versión de este paquete, o los cuatro consumidores quedan en rojo por H-05.
- H-04: valores por omisión de `env()` escritos como arreglo (`env('TRUSTED_PROXIES', ['*'])`); lo que inyecte el
  despliegue real fuera del repo (secretos del VPS, `docker-compose` con `${TRUSTED_PROXIES:-*}`),
  la comprobación en el arranque con `APP_ENV=production`, y prefijos anchos distintos de `/0` (p. ej. `/1`, `/8`
  públicos).
- H-05: condiciones muertas como `false && X::f()` o la llamada dentro de una cadena (requieren el parser de PHP).
- H-05 (d): transacciones de rendimiento y canal de log `sentry` que no pasan por el enganche de excepciones; `(true || $x) && X::f()` u otras formas de anular la condición distintas de
  `||`/`or` junto a la llamada (un análisis completo del `if` con un parser de PHP queda para otra ronda).
- H-06: dependencias `file:`/`link:` del lock sin `resolved`; etapas que heredan de una etapa Node por nombre
  (`FROM assets AS otra`); `.npmrc` que cambia el registro; `npm run <script>` cuyo script de `package.json` instale paquetes; gramática completa de shell (`case`, funciones, `eval`);
  scripts invocados con `sh archivo.sh`.
- H-06: la garantía cubre los comandos que el Dockerfile ejecuta directamente, no lo que hagan los scripts del proyecto.
- H-04: la garantía cubre plantillas y valores estáticos por omisión; no demuestra el valor efectivo en producción.
- H-07: comentario JS pegado a código sin separador (`x=1// …`); `serviceWorker.register(...)` escrito dentro de un literal de cadena; workers generados en `public/build`, `public/vendor`, `public/storage`; manifests fuera de la raíz de `public/`.
- H-08: que el candado FALLE (en vez de omitir) cuando no hay ninguna ruta de acceso fuera del panel, con opt-out
  explícito con motivo: hoy los cuatro consumidores no tienen ninguna y pasarían a rojo; lo decide César. POST de acceso con `guest` sin nombre
  conocido ni GET en la misma URI. Rutas de acceso con parámetros y rutas con sesión fuera del grupo `web` que no usan `guest`.

PLAN_LISTO

## Bloqueo de crítica directa (11-dic-2026)

El sellado automático terminó con rc=6 porque Copilot y DeepSeek fueron omitidos por
la validación de datos de cliente. Se intentó la crítica directa autorizada con
`agy2 --model gemini-4-neon-high`; la CLI no respondió tras varios minutos y no
entregó crítica, por lo que se interrumpió. Se continúa con la revisión-1 ya
disponible y la evidencia existente, y se sella con `ARQ_CRITICA_PLAN=0` por este
bloqueo técnico.

## Rehecho como r2 (2-dic 04:50)
El primer constructor (MiniMax, slug `candados-h04-h08`, rama `feature/candados-h04-h08`) lanzó verificaciones en
paralelo, mató cuatro de ellas y dejó cinco bloques `VERIFICAR inicio` sin `fin`. Por la regla de dev-8c el slug va a
r2 y se rehace aquí desde `bad744f`, construido solo por Claude (candados es zona sensible).
Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Reglas adicionales para este constructor (mandan sobre los pasos de verificación final que impliquen carga):
- Un `verificar.sh` a la vez, nunca en paralelo ni en segundo plano; nunca matar procesos de verificación.
- `verificacion.txt` solo crece por `verificar.sh`: nunca borrarlo, moverlo, truncarlo ni regenerarlo.
- En local, solo los tests puntuales de cada tarea y `pint --test`, con `~/bin/carga-segura`. La suite completa,
  PHPStan, composer audit y los detectores los corre el CI del PR (los registra el arquitecto en `final`).
- El `vendor/` ya está en el worktree; no correr `composer install` ni `update`.
