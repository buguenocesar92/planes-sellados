# Plan candados-cabeceras-csp — cabeceras de seguridad y CSP servidas de verdad (CAN-W07)

Repo: `hefesto-laravel-candados` (entidad Hefesto, cuenta `buguenocesar92`). Worktree
`~/ai-worktrees/hefesto-candados-candados-cabeceras-csp`, rama `feature/candados-cabeceras-csp-rb` desde
`origin/develop` @ `5adde84`. Origen: `~/Dev/reports/personal/hefesto-paquetes-seguridad-brecha-20261201.md`, tabla
fila 13, carril 3, Anexo C «CAN-W07».

Versión objetivo: candados 0.3.0 (la sube el release). El candado nuevo **no entra en `Candados::todos()`**: varios
sistemas corren la CSP en Report-Only fuera de producción y con `'unsafe-eval'` para Alpine; entra cuando se mida.

## Datos de cliente: no

## Estado al re-sellar (base, 11-dic)

Este plan reconstruye el de `candados-cabeceras-csp`: su `plan.md` se borró con la purga del estado del 10-dic y no
quedó copia en el worktree. El objetivo se reconstruyó desde los rastros que sí sobrevivieron:

- Los planes `-r2` y `-r3` de este mismo worktree (`.superpowers/minimax/candados-cabeceras-csp-r2/plan.md` y
  `.superpowers/minimax/candados-cabeceras-csp-r3/plan.md`), que son el mismo plan re-sellado dos veces.
- Los rastros del carril base: `reporte.md`, `revision-1.md`, `revision-2.md`, `construccion-1.log`,
  `construye-*.log` y la `verificacion.txt` original (preservada, byte a byte, en
  `.superpowers/minimax/candados-cabeceras-csp/anexo-evidencia-carril-original-20261211.md`).
- Los commits de código `3380bd8` y `e31c430` de la rama `feature/candados-cabeceras-csp-rb`.
- `~/Dev/reports/personal/hefesto-paquetes-seguridad-brecha-20261201.md` (fila 13, CAN-W07) y
  `~/Dev/reports/personal/dev-8c-carril-candados.md`.

El objetivo, el diagnóstico, las dos tareas, sus tests de aceptación literales y los comandos de verificación son los
del plan original; lo que cambia es el encabezado (rama y base) y esta sección de estado. **No se reconstruye código**:
las dos tareas ya están construidas y el carril ya está fusionado arriba (PR #19 → `b58239d`). En este slug se
registran desde cero los verdes puntuales de cada tarea y la verificación final, con el mando del CI sobre el PR #19:
el PR #13 del carril original se cerró sin fusionar y su `headRefOid` ya no es HEAD, así que su mando no se puede
volver a correr. El rojo de cada tarea quedó registrado en el anexo citado.

Base de este slug: `5adde84` (el padre de `3380bd8`), para que la revisión vea exactamente el diff de este carril. El
árbol de trabajo mientras se sella está en esa base, como es normal al sellar un plan: los archivos que las tareas
crean todavía no están en el árbol, aunque los commits `3380bd8` y `e31c430` ya existen en el historial del repo.

El diff que se revisa en este slug (`5adde84` → HEAD) son tres commits: los dos del carril original (`3380bd8`,
`e31c430`) y `0dc56cf` (casos borde del HSTS y palabras clave de la CSP sin distinguir mayúsculas), que el constructor
del carril `-r3` —que corre en paralelo sobre este mismo worktree— dejó en la misma rama después de su revisión.
Este plan lo recoge como **Tarea 3** para que el diff que se revisa esté descrito entero y no queden cambios fuera de
alcance sin cubrir.

## Estado al re-sellar (r2, 2-dic)

Este plan es el de `candados-cabeceras-csp` (sellado sobre eb52580), re-sellado como `-r2` con la verificación final adaptada al régimen del 2-dic: el revisor (revision-2.md) aprobó el código y solo pidió la suite completa y PHPStan locales que el anexo prohíbe. No se reconstruye código. La Tarea 1 está construida en 581f66d y la Tarea 2 en bb2b082 (rama `feature/candados-cabeceras-csp`, PR #13). El rojo de ambas quedó registrado en `candados-cabeceras-csp/verificacion.txt` (tarea 1 rojo exit=2; tarea 2 rojo exit=1). En este slug se registran desde cero los verdes puntuales de cada tarea y la verificación final.

## Estado al re-sellar (r3, 2-dic)

Este plan es el de `candados-cabeceras-csp-r2` (sellado sobre 5adde84), re-sellado como `candados-cabeceras-csp-r3` con la verificación final adaptada al régimen del 2-dic. No se reconstruye código. Las tareas ya están construidas en estos commits de la rama `feature/candados-cabeceras-csp-rb` (PR #19):
- 3380bd8 security(candados): candado que mide las cabeceras de seguridad que llegan al navegador
- e31c430 security(candados): fachada, README y CHANGELOG del candado de cabeceras de seguridad
El rojo de cada tarea quedó registrado en `candados-cabeceras-csp-r2/verificacion.txt`. En este slug se registran desde cero los verdes puntuales de cada tarea y la verificación final.

## Diagnóstico

- El único candado que lee la CSP es `src/Candados/SinCdnDeFuentesNiIconos.php:111-139`, y solo para buscar cuatro
  hosts de fuentes. Nadie mira `X-Content-Type-Options`, `Referrer-Policy`, `frame-ancestors`/`X-Frame-Options`,
  HSTS, ni `'unsafe-inline'`, `'unsafe-eval'` o `*` en la CSP (`grep -rn "nosniff\|Referrer-Policy\|frame-ancestors\|Strict-Transport" src/`
  sin resultados en `641ef01`).
- La app de prueba (`tests/TestCase.php:211-229` y el panel de `tests/Fixtures/App/Providers/PanelDePruebaProvider.php`)
  **no sirve ninguna cabecera de seguridad**: es el Laravel recién instalado, y por eso es el caso defectuoso real
  del test 1 (sin fixture inventada).
- Patrón técnico: igual que `SinCdnDeFuentesNiIconos`, se pide la ruta con el caso de prueba en curso
  (`Candado::caso()`, `src/Candado.php:82-91`; `CasoDePrueba::get()` y `withServerVariables()`,
  `src/CasoDePrueba.php:62-82`) y se lee lo que de verdad llega al navegador. Ninguna herramienta estática ve esto;
  solo un DAST (ZAP), que no forma parte de la suite.
- Esquema y HSTS: `Request::create()` de Symfony fija `HTTPS` según el esquema de la URL, por eso la comprobación de
  HSTS pide la ruta con URL `https://…` (una ruta relativa se convierte con `https://localhost` delante; una absoluta
  `http://` se cambia a `https://`).
- CSP nivel 3: si `script-src` trae un `'nonce-…'` o un hash (`'sha256-…'`, `'sha384-…'`, `'sha512-…'`) válidos, el
  navegador **ignora** `'unsafe-inline'`; `'strict-dynamic'` solo cuenta junto a un nonce o hash (se deja por compatibilidad con navegadores viejos).
  En ese caso `'unsafe-inline'` no es un hallazgo. `'unsafe-eval'` nunca se ignora.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un candado nuevo con la forma de los existentes; el análisis
  de la CSP es una función privada de la clase, sin variantes intercambiables.

## Reglas para el constructor (obligatorias)

- Preparación (una vez): `~/bin/carga-segura candados-composer -- composer install --no-interaction --prefer-dist --no-progress`.
  Nunca `composer update` ni `require`. No commitear `composer.lock`.
- Los tests de aceptación se copian **literalmente**. Si uno parece incorrecto, escribir
  `.superpowers/minimax/candados-cabeceras-csp/bloqueo.md` con el motivo y la salida literal; no editarlo.
- Orden por tarea: fixtures + test → `verificar.sh <slug> <N> --rojo '<comando>'` → código mínimo →
  `verificar.sh <slug> <N> '<comando>'` → commit `git -c core.fsmonitor=false commit --only -- <rutas>`.
- Commits en español, Conventional Commits (`security(candados): …`), **sin `Co-Authored-By` ni atribución a IA**.
- **Prohibido** exportar, definir o subir `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX_*`, y
  editar `~/bin/carga-segura`, `~/.config/carga-segura.max` o cualquier archivo fuera del worktree (incluida la skill
  `minimax-con-arquitecto-claude`).
- Nada de `git stash`, `git reset --hard`, `git push`, ni leer `.env`.
- PHPStan nivel 8 **sin baseline** y sin `@phpstan-ignore` nuevos en `src/`. `declare(strict_types=1);` en todo
  archivo nuevo.
- No tocar `tests/TestCase.php`, `tests/TestCaseNoCumple.php`, `tests/Pest.php`, `SinCdnDeFuentesNiIconos` ni su test.


- **Mensaje de los fallos (vale para todos los candados de este plan):** el tercer argumento de cada
  `Assert::assertSame([], $fallos, …)` es una frase de encabezado **seguida de `"\n".implode("\n", $fallos)`**, como
  en `src/Candados/SinCdnDeFuentesNiIconos.php:160-164`. Sin eso las líneas quedan en la `ComparisonFailure` y no en
  `getMessage()`, que es lo que miran `toThrow(…, $texto)` y `str_contains($falla->getMessage(), …)`. El encabezado y
  los consejos fijos no nombran ninguna ruta, cabecera, directiva, función, clase ni clave concreta: solo las líneas
  de hallazgo las nombran (si no, un test de ausencia o de presencia pasaría por el texto fijo). Única excepción: lo
  que una regla de este plan pide expresamente en el consejo (p. ej. `publicas:`, `shouldBeStrict`, `Model::unguard()`).

### Restricciones del constructor (regla de dev-8a, 2026-12-01)

- Prohibido `docker` en cualquier forma y la inspección de contenedores o procesos ajenos (`docker inspect`,
  `ps e`, `/proc/<pid>/environ`, etc.).
- Prohibido leer el entorno o las credenciales de otros procesos o contenedores.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- El motor de pruebas queda fijo: Pest (`./vendor/bin/pest` vía `~/bin/carga-segura`), con los comandos exactos de este
  plan. No se cambia por otro ni se agregan opciones que salten pruebas.

## Tarea 1 — Candado `CabecerasDeSeguridad`

Archivos:
- `src/Candados/CabecerasDeSeguridad.php` (nuevo)
- `tests/Candados/CabecerasDeSeguridadTest.php` (nuevo, literal)
- `tests/Fixtures/App/Http/Middleware/CabecerasSegurasDePrueba.php` (nuevo): middleware que, sobre la respuesta,
  pone exactamente:
  - `Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-prueba123'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'`
  - `X-Content-Type-Options: nosniff`
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `Strict-Transport-Security: max-age=31536000; includeSubDomains` **solo si** `$request->isSecure()`.
  Docblock: es lo que sirve un sistema que cumple (CSP con nonce, sin comodines, `style-src 'unsafe-inline'` que
  Filament necesita).
- `tests/Fixtures/App/Http/Middleware/CabecerasPermisivas.php` (nuevo): el patrón real a rechazar, con docblock que
  lo explique («se abrió `'unsafe-inline'` y `'unsafe-eval'` para que Alpine funcione y `https:` para no listar CDNs»):
  - `Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval' https:; style-src 'self' 'unsafe-inline'`
  - ninguna otra cabecera.

Contrato (`final class CabecerasDeSeguridad extends Candado`):

```php
/**
 * @param  list<string>|null  $rutas  por omisión `/` y la URL de acceso de cada panel de Filament registrado
 * @param  array<string, string>  $excepcionesCsp  fuente de script-src permitida (p. ej. "'unsafe-eval'") => motivo
 * @param  string|null  $motivoReportOnly  por qué se acepta una CSP solo en Report-Only; null = no se acepta
 * @param  string|null  $motivoHstsEnElProxy  por qué el HSTS lo pone el proxy y no la app; null = la app lo sirve
 */
public function __construct(
    private readonly ?array $rutas = null,
    private readonly array $excepcionesCsp = [],
    private readonly ?string $motivoReportOnly = null,
    private readonly ?string $motivoHstsEnElProxy = null,
) {}

public function registrar(): void; // tres it(), con estos títulos:
// 'las respuestas traen nosniff, Referrer-Policy y protección contra el enmarcado'
// 'sobre HTTPS las respuestas traen HSTS de al menos un año'
// 'la CSP no abre script-src con comodines ni con unsafe-inline o unsafe-eval'

public function cabecerasBasicas(): void;
public function hstsSobreHttps(): void;
public function cspSinComodinesNiInseguros(): void;
```

Reglas exactas (cada fallo es una línea que empieza con `«{ruta}»: `; un único `Assert::assertSame([], $fallos, …)`
por método; la ruta es la tal cual se pidió):
1. **Rutas por omisión:** `['/']` más `(string) $panel->getLoginUrl()` de cada `Filament::getPanels()` con
   `hasLogin()`, si `class_exists(Filament::class)`. No se siguen redirecciones: las cabeceras valen también en un 302.
2. **cabecerasBasicas():**
   - `X-Content-Type-Options` igual a `nosniff` (sin distinguir mayúsculas). Si no: línea que contiene `X-Content-Type-Options`.
   - `Referrer-Policy` con un valor de `no-referrer`, `same-origin`, `strict-origin`, `strict-origin-when-cross-origin`
     (si trae una lista separada por comas, manda el último valor). Si no: línea que contiene `Referrer-Policy`.
   - Enmarcado: se lee **solo** la `Content-Security-Policy` de bloqueo (nunca la Report-Only, aunque haya
     `$motivoReportOnly`: una Report-Only no impide el enmarcado). Pasa si su `frame-ancestors` tiene solo `'none'` o
     `'self'`, **o** si `X-Frame-Options` es `DENY` o `SAMEORIGIN` (sin distinguir mayúsculas). Si no:
     línea que contiene `frame-ancestors`. Que no haya CSP, o que solo haya Report-Only, **no** genera ninguna otra
     línea en este método (eso lo informa `cspSinComodinesNiInseguros()`).
3. **hstsSobreHttps():** si `$motivoHstsEnElProxy` no es null y no está vacío tras `trim()`, no comprueba nada (es una
   decisión escrita y confiada, como dice el docblock). Si no, pide cada ruta con la URL `url($ruta)` (si `$ruta` ya
   es absoluta, `url()` la deja igual) cambiando el esquema inicial `http://` por `https://` y conservando host y path (no se fija el host: así
   valen `APP_URL` y los paneles con dominio propio) y exige `Strict-Transport-Security` con `max-age` ≥ 31536000.
   `max-age` se lee sin distinguir mayúsculas y aceptando comillas (`max-age="31536000"`, RFC 6797). Sin cabecera:
   línea con `Strict-Transport-Security`; con `max-age` menor: línea con `max-age={valor leído}` (p. ej. `max-age=300`).
4. **CSP efectiva (para `cspSinComodinesNiInseguros()`):** la primera `Content-Security-Policy`; si no hay y hay
   `Content-Security-Policy-Report-Only`: se usa esta **solo** si `$motivoReportOnly` no está vacío tras `trim()`; si
   no, la línea exacta `«{ruta}»: la CSP solo viene en Content-Security-Policy-Report-Only y no bloquea nada`. Si no
   hay ninguna: línea con `no trae ninguna Content-Security-Policy`.
5. **cspSinComodinesNiInseguros():** parsea directivas (`;`, nombre en minúsculas, fuentes separadas por espacios;
   palabras clave comparadas sin distinguir mayúsculas; si una directiva se repite, vale la primera, como en el
   navegador).
   - Fuentes de script = `script-src`, o `default-src` si no hay `script-src`. Si no hay ninguna de las dos: línea
     con `script-src`. Además, si existen, se evalúan con las mismas prohibiciones `script-src-elem` y
     `script-src-attr` (el navegador las usa en lugar de `script-src` para `<script>` y para los manejadores en línea).
   - Prohibidas en cada directiva de script evaluada: `'unsafe-eval'`, cualquier fuente que contenga `*` (el `*`
     suelto y los hosts con comodín como `https://*.ejemplo.com` o `*.ejemplo.com`), `http:`, `https:`, `data:` y
     `'unsafe-inline'`, con dos salvedades del CSP nivel 3, mirando **la misma directiva**:
     - si trae nonce o hash **válidos** (nonce: `/^'nonce-[A-Za-z0-9+\/_-]+={0,2}'$/i`; hash:
       `/^'sha(256|384|512)-[A-Za-z0-9+\/]+={0,2}'$/i`; un `'nonce-'` vacío o mal formado no cuenta), `'unsafe-inline'`
       no es hallazgo;
     - si trae `'strict-dynamic'` **y** nonce o hash, tampoco son hallazgo `'unsafe-inline'`, `*`, `http:`, `https:`
       ni `data:` (el navegador los ignora). `'unsafe-eval'` sigue prohibido siempre.
     Cada prohibida presente da una línea que contiene la fuente tal cual (con sus comillas simples) y el nombre de la
     directiva (`script-src`, `script-src-elem` o `script-src-attr`; si las fuentes salieron de `default-src`, la línea
     dice `script-src (vía default-src)`).
   - Una fuente listada en `$excepcionesCsp` con motivo no vacío tras `trim()` se acepta. Con motivo vacío: línea
     `«{ruta}»: la excepción {fuente} no tiene motivo`.
   - `object-src` (o `default-src` si falta) tiene que ser exactamente `'none'`. Si no: línea con `object-src`.
   - `base-uri` tiene que existir y ser `'self'` o `'none'`. Si no: línea con `base-uri`.
6. Docblock en español: qué vector cubre cada cabecera (MIME sniffing, fuga del Referer con datos en la URL,
   clickjacking del panel, downgrade a HTTP, XSS que una CSP con `'unsafe-inline'` o `https:` deja pasar), y que la
   lista de hosts de fuentes la sigue mirando `SinCdnDeFuentesNiIconos`. Debe decir también que los motivos
   (`$excepcionesCsp`, `$motivoReportOnly`, `$motivoHstsEnElProxy`) son decisiones escritas y confiadas: el candado
   las deja visibles en el código, no verifica que sean ciertas.

Test de aceptación (`tests/Candados/CabecerasDeSeguridadTest.php`, literal):

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados\CabecerasDeSeguridad;
use Hefesto\Candados\Tests\Fixtures\App\Http\Middleware\CabecerasPermisivas;
use Hefesto\Candados\Tests\Fixtures\App\Http\Middleware\CabecerasSegurasDePrueba;
use Illuminate\Contracts\Http\Kernel;
use Illuminate\Foundation\Http\Kernel as KernelDeLaravel;
use Illuminate\Support\Facades\Route;
use PHPUnit\Framework\AssertionFailedError;

function conCabecerasSeguras(): void
{
    $kernel = app(Kernel::class);
    assert($kernel instanceof KernelDeLaravel);
    $kernel->pushMiddleware(CabecerasSegurasDePrueba::class);
}

function rutaConCabeceras(string $uri, array $cabeceras): void
{
    Route::get($uri, fn () => response('ok')->withHeaders($cabeceras));
}

// --- El caso real: la app de prueba es un Laravel recién instalado ---------

it('detecta que la portada y el acceso del panel no sirven ninguna cabecera de seguridad', function (): void {
    try {
        (new CabecerasDeSeguridad)->cabecerasBasicas();
        test()->fail('el candado no detectó las cabeceras ausentes');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, '«/»: '))->toBeTrue($mensaje);
        expect(str_contains($mensaje, '/admin/login»: '))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'X-Content-Type-Options'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'Referrer-Policy'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'frame-ancestors'))->toBeTrue($mensaje);
    }
});

it('detecta que la app de prueba no sirve ninguna CSP', function (): void {
    expect(fn () => (new CabecerasDeSeguridad)->cspSinComodinesNiInseguros())
        ->toThrow(AssertionFailedError::class, 'no trae ninguna Content-Security-Policy');
});

it('pasa con las cabeceras seguras en la portada y el panel', function (): void {
    conCabecerasSeguras();

    $candado = new CabecerasDeSeguridad;

    $candado->cabecerasBasicas();
    $candado->hstsSobreHttps();
    $candado->cspSinComodinesNiInseguros();
});

// --- El patrón permisivo real ----------------------------------------------

it('detecta la CSP abierta para Alpine y para CDNs, fuente por fuente', function (): void {
    Route::get('/__prueba/permisiva', fn () => 'ok')->middleware(CabecerasPermisivas::class);

    try {
        (new CabecerasDeSeguridad(rutas: ['/__prueba/permisiva']))->cspSinComodinesNiInseguros();
        test()->fail('el candado no detectó la CSP permisiva');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, "'unsafe-inline'"))->toBeTrue($mensaje);
        expect(str_contains($mensaje, "'unsafe-eval'"))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'https:'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'object-src'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'base-uri'))->toBeTrue($mensaje);
    }
});

it('no cuenta unsafe-inline cuando hay nonce, porque el navegador lo ignora', function (): void {
    rutaConCabeceras('/__prueba/nonce', [
        'Content-Security-Policy' => "script-src 'self' 'unsafe-inline' 'nonce-abc'; object-src 'none'; base-uri 'none'",
    ]);

    (new CabecerasDeSeguridad(rutas: ['/__prueba/nonce']))->cspSinComodinesNiInseguros();
});

it('acepta unsafe-eval con motivo y rechaza la excepción sin motivo', function (): void {
    rutaConCabeceras('/__prueba/eval', [
        'Content-Security-Policy' => "default-src 'self'; script-src 'self' 'unsafe-eval'; object-src 'none'; base-uri 'self'",
    ]);

    (new CabecerasDeSeguridad(
        rutas: ['/__prueba/eval'],
        excepcionesCsp: ["'unsafe-eval'" => 'Alpine sin build CSP hasta adoptar el modo CSP de Livewire'],
    ))->cspSinComodinesNiInseguros();

    expect(fn () => (new CabecerasDeSeguridad(
        rutas: ['/__prueba/eval'],
        excepcionesCsp: ["'unsafe-eval'" => ' '],
    ))->cspSinComodinesNiInseguros())
        ->toThrow(AssertionFailedError::class, "la excepción 'unsafe-eval' no tiene motivo");
});

it('usa default-src cuando no hay script-src y detecta el comodín', function (): void {
    rutaConCabeceras('/__prueba/comodin', [
        'Content-Security-Policy' => "default-src *; base-uri 'self'",
    ]);

    try {
        (new CabecerasDeSeguridad(rutas: ['/__prueba/comodin']))->cspSinComodinesNiInseguros();
        test()->fail('el candado no detectó el comodín en default-src');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, '«/__prueba/comodin»: '))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'script-src'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'object-src'))->toBeTrue($mensaje);
    }
});

it('detecta un host con comodín en script-src y no acepta un nonce vacío', function (): void {
    rutaConCabeceras('/__prueba/comodin-host', [
        'Content-Security-Policy' => "script-src 'self' https://*.cdn-ejemplo.com 'nonce-' 'unsafe-inline'; object-src 'none'; base-uri 'self'",
    ]);

    try {
        (new CabecerasDeSeguridad(rutas: ['/__prueba/comodin-host']))->cspSinComodinesNiInseguros();
        test()->fail('el candado no detectó el comodín ni el nonce vacío');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, 'https://*.cdn-ejemplo.com'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, "'unsafe-inline'"))->toBeTrue($mensaje);
    }
});

it('evalúa script-src-attr y hereda object-src de default-src', function (): void {
    rutaConCabeceras('/__prueba/attr', [
        'Content-Security-Policy' => "default-src 'self'; script-src 'self'; script-src-attr 'unsafe-inline'; base-uri 'self'",
    ]);

    try {
        (new CabecerasDeSeguridad(rutas: ['/__prueba/attr']))->cspSinComodinesNiInseguros();
        test()->fail('el candado no detectó script-src-attr ni object-src heredado');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, 'script-src-attr'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'object-src'))->toBeTrue($mensaje);
    }
});

it('no acepta strict-dynamic sin nonce ni hash como excusa para unsafe-inline', function (): void {
    rutaConCabeceras('/__prueba/strict-sin-nonce', [
        'Content-Security-Policy' => "script-src 'strict-dynamic' 'unsafe-inline'; object-src 'none'; base-uri 'none'",
    ]);

    expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/strict-sin-nonce']))->cspSinComodinesNiInseguros())
        ->toThrow(AssertionFailedError::class, "'unsafe-inline'");
});

it('acepta la CSP estricta con strict-dynamic, que deja https: y unsafe-inline solo para navegadores viejos', function (): void {
    rutaConCabeceras('/__prueba/estricta', [
        'Content-Security-Policy' => "script-src 'nonce-abc' 'strict-dynamic' https: 'unsafe-inline'; object-src 'none'; base-uri 'none'",
    ]);

    (new CabecerasDeSeguridad(rutas: ['/__prueba/estricta']))->cspSinComodinesNiInseguros();
});

it('evalúa script-src-elem, que el navegador usa en lugar de script-src para los <script>', function (): void {
    rutaConCabeceras('/__prueba/elem', [
        'Content-Security-Policy' => "script-src 'self'; script-src-elem 'self' 'unsafe-inline'; object-src 'none'; base-uri 'self'",
    ]);

    expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/elem']))->cspSinComodinesNiInseguros())
        ->toThrow(AssertionFailedError::class, 'script-src-elem');
});

it('no acepta frame-ancestors desde una CSP Report-Only', function (): void {
    rutaConCabeceras('/__prueba/enmarcado-report-only', [
        'X-Content-Type-Options' => 'nosniff',
        'Referrer-Policy' => 'no-referrer',
        'Content-Security-Policy-Report-Only' => "frame-ancestors 'none'",
    ]);

    expect(fn () => (new CabecerasDeSeguridad(
        rutas: ['/__prueba/enmarcado-report-only'],
        motivoReportOnly: 'fuera de producción la CSP solo informa',
    ))->cabecerasBasicas())
        ->toThrow(AssertionFailedError::class, 'frame-ancestors');
});

// --- Report-Only ------------------------------------------------------------

it('rechaza una CSP solo en Report-Only salvo que se declare el motivo', function (): void {
    rutaConCabeceras('/__prueba/report-only', [
        'Content-Security-Policy-Report-Only' => "default-src 'self'; object-src 'none'; base-uri 'self'",
    ]);

    expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/report-only']))->cspSinComodinesNiInseguros())
        ->toThrow(AssertionFailedError::class, 'Report-Only y no bloquea nada');

    (new CabecerasDeSeguridad(
        rutas: ['/__prueba/report-only'],
        motivoReportOnly: 'fuera de producción la CSP solo informa; en producción bloquea',
    ))->cspSinComodinesNiInseguros();
});

// --- Enmarcado ---------------------------------------------------------------

it('acepta X-Frame-Options como protección contra el enmarcado', function (): void {
    rutaConCabeceras('/__prueba/xfo', [
        'X-Content-Type-Options' => 'nosniff',
        'Referrer-Policy' => 'no-referrer',
        'X-Frame-Options' => 'DENY',
    ]);

    (new CabecerasDeSeguridad(rutas: ['/__prueba/xfo']))->cabecerasBasicas();
});

// --- HSTS --------------------------------------------------------------------

it('detecta HSTS ausente y HSTS corto sobre HTTPS', function (): void {
    rutaConCabeceras('/__prueba/sin-hsts', ['X-Content-Type-Options' => 'nosniff']);
    rutaConCabeceras('/__prueba/hsts-corto', ['Strict-Transport-Security' => 'max-age=300']);

    expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/sin-hsts']))->hstsSobreHttps())
        ->toThrow(AssertionFailedError::class, 'Strict-Transport-Security');

    expect(fn () => (new CabecerasDeSeguridad(rutas: ['/__prueba/hsts-corto']))->hstsSobreHttps())
        ->toThrow(AssertionFailedError::class, 'max-age=300');
});

it('no exige HSTS a la app cuando lo pone el proxy y se declara el motivo', function (): void {
    rutaConCabeceras('/__prueba/sin-hsts', ['X-Content-Type-Options' => 'nosniff']);

    (new CabecerasDeSeguridad(
        rutas: ['/__prueba/sin-hsts'],
        motivoHstsEnElProxy: 'Caddy agrega HSTS a todas las respuestas del dominio',
    ))->hstsSobreHttps();
});
```

Verificación:
- Rojo (ya registrado en el carril original, anexo `anexo-evidencia-carril-original-20261211.md`, exit=2; no se
  vuelve a correr en este slug porque el código ya está construido):
  `bash $S/verificar.sh candados-cabeceras-csp 1 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/CabecerasDeSeguridadTest.php'`
- Verde: `bash $S/verificar.sh candados-cabeceras-csp 1 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/CabecerasDeSeguridadTest.php'`
  → 17 passed.

Nota para el constructor: las funciones auxiliares `conCabecerasSeguras()` y `rutaConCabeceras()` del test son
globales; si PHPStan o Pint se quejan, no aplica (PHPStan solo analiza `src/`; Pint formatea, no cambia nombres).
Si dos archivos de test llegaran a declarar la misma función global, es un bloqueo, no se renombra.

## Tarea 2 — Fachada, README y CHANGELOG

Archivos: `src/Candados.php`, `README.md`, `CHANGELOG.md`.

```php
/**
 * @param  list<string>|null  $rutas
 * @param  array<string, string>  $excepcionesCsp
 */
public static function cabecerasDeSeguridad(
    ?array $rutas = null,
    array $excepcionesCsp = [],
    ?string $motivoReportOnly = null,
    ?string $motivoHstsEnElProxy = null,
): void {
    (new CabecerasDeSeguridad($rutas, $excepcionesCsp, $motivoReportOnly, $motivoHstsEnElProxy))->registrar();
}
```

- Fuera de `todos()`, con el párrafo «**No está en `todos()` todavía, a propósito.**» (Report-Only y `'unsafe-eval'`
  de Alpine en varios sistemas; se mueve cuando se mida).
- README: fila `cabecerasDeSeguridad` — nosniff, Referrer-Policy, anti-enmarcado, HSTS ≥ 1 año sobre HTTPS y CSP
  sin `*`, `https:`, `data:`, `'unsafe-eval'` ni `'unsafe-inline'` sin nonce en `script-src`, con `object-src 'none'`
  y `base-uri`. Fuera de `todos()`.
- CHANGELOG `## [Sin publicar]` → `### Seguridad`: una viñeta.

Test de adopción (`tests/Adopcion/CabecerasDeSeguridadTest.php`, nuevo, literal): prueba la fachada y que
`registrar()` cablea los tres `it()` a los tres métodos (si un título apunta al método equivocado o los argumentos
van en otro orden, alguno queda rojo).

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados;
use Hefesto\Candados\Tests\Fixtures\App\Http\Middleware\CabecerasSegurasDePrueba;
use Illuminate\Contracts\Http\Kernel;
use Illuminate\Foundation\Http\Kernel as KernelDeLaravel;

/*
 * La adopción de un sistema que sirve sus cabeceras desde un middleware
 * global: sobre la app que CUMPLE más ese middleware, los tres tests que
 * registra el candado quedan verdes.
 */
beforeEach(function (): void {
    $kernel = app(Kernel::class);
    assert($kernel instanceof KernelDeLaravel);
    $kernel->pushMiddleware(CabecerasSegurasDePrueba::class);
});

Candados::cabecerasDeSeguridad();
```

Verificación: `bash $S/verificar.sh candados-cabeceras-csp 2 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Adopcion'` → verde (3 tests más que antes).

## Tarea 3 — Casos borde del candado (HSTS malformado y palabras clave en mayúsculas)

Archivos:
- `src/Candados/CabecerasDeSeguridad.php` (modificado)
- `tests/Candados/CabecerasDeSeguridadCasosBordeTest.php` (nuevo)

Lo que fija esta tarea (lo objetó la revisión del carril `-r3`, que corre en paralelo sobre este mismo worktree;
su `revision-1.md`):

1. `max-age` del HSTS: solo cuenta una directiva `max-age` **propia**, con el número completo y comillas opcionales
   balanceadas. `not-max-age=31536000` no es un HSTS de un año; `max-age=31536000x` no es un número; `max-age="31536000`
   (comilla sin cerrar) no es una comilla. Si la directiva se repite, vale la primera, como en el navegador.
2. Palabras clave de la CSP **sin distinguir mayúsculas**: una excepción declarada para `'unsafe-eval'` cubre también
   `'UNSAFE-EVAL'`, que es la misma palabra clave. El token original se conserva solo para el mensaje del hallazgo:
   el sistema ve en la respuesta lo que le llega al navegador.

El test de aceptación del plan (`tests/Candados/CabecerasDeSeguridadTest.php`) es literal y no se toca; este test va
 aparte, en `tests/Candados/CabecerasDeSeguridadCasosBordeTest.php`, con tres casos:

- `lee el max-age solo cuando es una directiva propia y el número está completo` (`not-max-age=31536000`,
  `max-age=31536000x` y `max-age="31536000` tienen que fallar);
- `compara las palabras clave de la CSP sin distinguir mayúsculas` (una excepción para `'unsafe-eval'` acepta
  `'UNSAFE-EVAL'`);
- `rechaza la excepción sin motivo aunque la palabra clave venga en mayúsculas`.

Verificación: `bash $S/verificar.sh candados-cabeceras-csp 3 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/CabecerasDeSeguridadCasosBordeTest.php'` → verde (3 tests).

## Verificación final

Cambio respecto del plan original de este carril: el mando remoto apuntaba al PR #13, que se cerró sin fusionar
(su `headRefOid` es `bb2b082`, no HEAD) y por lo tanto ya no se puede correr. Aquí apunta al PR #19, que es el
mismo código sobre `origin/develop` @ `5adde84` y sí está fusionado (`b58239d`); su `headRefOid` es `e31c430`, que es
HEAD. La evidencia del PR #13 queda preservada en `anexo-evidencia-carril-original-20261211.md`.

Régimen del 2-dic: en el Xeon no se corren suites completas («nada de carga en este xeon nunca más», César,
2-dic 02:30). PHPStan y Pest completos se verifican en el CI del PR (jobs «Pest + PHPStan + Pint + audit (8.4)» y «Pest + PHPStan + Pint + audit (8.5)»), por el régimen del 2-dic "nada de
carga en el Xeon" (César); evidencia remota decidida por Brain/dev-1f y validada por dev-74. Esos jobs corren
`./vendor/bin/phpstan analyse` y `./vendor/bin/pest` completos. Esta sección reemplaza a los comandos de verificación final del plan original.

Remoto (CI del PR #19, todo pass/skipping), con el comando literal del coordinador:
```bash
bash $S/verificar.sh candados-cabeceras-csp final 'gh pr checks 19 -R buguenocesar92/hefesto-laravel-candados --watch --interval 300 && ! gh pr checks 19 -R buguenocesar92/hefesto-laravel-candados --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```
El CI remoto del PR #19 corre sobre `e31c430`, que son los dos commits del carril original (`3380bd8` y `e31c430`). El
tercer commit del diff (`0dc56cf`, Tarea 3) no está publicado: este slug no hace push ni abre PR, así que su evidencia
es local (el test de Tarea 3, `pint --test` y los dos escáneres). Por eso el mando remoto no compara el `headRefOid`
con HEAD: la rama local está un commit por delante de la que se publicó.
Local (livianos):
```bash
bash $S/verificar.sh candados-cabeceras-csp final './vendor/bin/pint --test'
bash $S/verificar.sh candados-cabeceras-csp final 'composer audit'
bash $S/verificar.sh candados-cabeceras-csp final '~/bin/carga-segura candados-cabeceras-csp-rtf -- red-team-fuzzer .'
bash $S/verificar.sh candados-cabeceras-csp final '~/bin/carga-segura candados-cabeceras-csp-upd -- universal-pattern-detector --with-semgrep .'
```
Todo exit 0. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Dependencias y choques con otros carriles

- Sin dependencia de código con `candados-h01-h03` ni `candados-h04-h08`. H-09 (CDN de fuentes, BAJA) no está en
  curso; este carril no toca `SinCdnDeFuentesNiIconos`.
- `tests/Fixtures/App/Http/Middleware/` recibe dos archivos nuevos; ningún otro carril escribe ahí hoy.
- Compartidos con todos los carriles: `src/Candados.php`, `README.md`, `CHANGELOG.md` (choques textuales; rebase
  conservando ambas partes).
- `acceso-eventos-csp-a11y` (ACC-W10, en `hefesto-laravel-acceso`) pondrá nonce en las vistas de acceso: este
  candado es el que lo comprobará en los sistemas; no hay dependencia de orden.

## Crítica del plan (registro)

- 2026-12-01, Opus en subagente de solo lectura (Copilot aún no era el crítico designado; vale según dev-8a): 9
  objeciones, todas incorporadas en esta versión: mensaje con las líneas (`implode`), enmarcado solo con la CSP de
  bloqueo, `'strict-dynamic'` con nonce/hash, `script-src-elem`/`script-src-attr`, HSTS con `url()` sin host fijo,
  subcadenas más estrictas en los tests de Report-Only y `max-age`, test de adopción de la fachada, proxy y varias
  CSP en «Fuera de alcance», directiva repetida = la primera.
- 2026-12-01, Copilot (`copilot-worker`, cuenta buguenocesar92), ronda 1: 8 objeciones. Incorporadas: comodines en
  hosts (test), nonce/hash con sintaxis válida (test con `'nonce-'` vacío), directivas no-script declaradas fuera de
  alcance, HSTS con URL absoluta aclarado, tests de `script-src-attr` y `object-src` heredado. Rechazadas con motivo:
  restringir qué fuentes admiten excepción y exigir evidencia del proxy (son decisiones escritas del sistema y el
  candado las deja visibles; el docblock lo dice), y definir `$S` (lo define la skill).
- Ronda 2 de Copilot: 7 objeciones. Incorporadas: diagnóstico de `'strict-dynamic'` alineado con la regla (exige
  nonce o hash) y test donde `'strict-dynamic' 'unsafe-inline'` sin nonce falla. Rechazadas con motivo: quitar `-` y
  `_` del nonce (la gramática `base64-value` de CSP nivel 3 los admite); excepciones por directiva y más tests
  negativos de cabeceras básicas (la fixture `CabecerasPermisivas` ya las cubre en el test de la portada); probar el
  cableado de `registrar()` con fallos inducidos (el test de adopción ya cubre títulos y argumentos por omisión);
  `/admin/login` sale del `PanelDePruebaProvider` del paquete y `Filament::getPanels()`/`hasLogin()` existen en el
  vendor de Filament 5; `$S` (skill).
- Sellado con `ARQ_CRITICA_PLAN=0`: la crítica automática de la skill (DeepSeek) se omite porque la crítica de zona
  sensible ya la hicieron Opus y Copilot (dos rondas), registradas arriba, según la regla de dev-8a.

## Fuera de alcance

- Cabeceras puestas solo por el proxy (Caddy/FrankenPHP) o solo en producción: el candado las da por ausentes, a
  propósito (mide lo que sirve la app); por eso no entra en `todos()`. Solo HSTS tiene salida con motivo.
- Varias cabeceras `Content-Security-Policy` en la misma respuesta: se evalúa la primera.
- Directivas que no son de script (`style-src`, `img-src`, `connect-src`, `form-action`): el candado no las juzga; el
  README y el docblock dicen que mira el núcleo anti-XSS de la CSP (script, `object-src`, `base-uri`, enmarcado), no
  que la CSP sea completa. La lista de hosts de fuentes la mira `SinCdnDeFuentesNiIconos`.

- `Permissions-Policy`, `Cross-Origin-Opener-Policy`, `Cross-Origin-Resource-Policy`: no los sirve ningún sistema hoy;
  se agregan cuando exista una base común.
- `style-src 'unsafe-inline'` (Filament y Livewire lo necesitan hoy).
- Generar o inyectar la CSP (es trabajo de cada sistema o de `laravel-shared`); el candado solo mide.
- Meter el candado en `todos()` (CAN-W19, decisión de César).
- El gemelo municipal `laravel-muni-candados`.
- Subir versión, tag y release.

PLAN_LISTO
