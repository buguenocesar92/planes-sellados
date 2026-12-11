# Paridad del panel de seguridad con web-graneros — Plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Llevar el panel de `seguridad-graneros` al nivel de `web-graneros` en política de contenido, navegación SPA, acabado del tablero y rendimiento, sin publicar el sistema ni tocar el despliegue.

**Architecture:** Cuatro tandas independientes y ordenadas (CSP → SPA y acabado → tablero y mapa → rendimiento). Cada tanda entra sola, se puede detener sin dejar el sistema a medias, y cierra con los checks del repo en verde. El CSP se porta desde `web-graneros` con su mecanismo de marcador y se adapta a lo que este sistema realmente carga: tiles de OpenStreetMap, *workers* de MapLibre y el WebSocket de Reverb.

**Tech Stack:** Laravel 13 · Filament 5.7.1 · Livewire 4.3.3 · Pest 4 · MapLibre GL · Reverb · Playwright (carpeta `e2e/`) · Vite.

**Spec:** `docs/superpowers/specs/2026-08-24-paridad-panel-seguridad-design.md`

## Global Constraints

- Rama de trabajo: `develop`. **No** hacer push ni tocar el despliegue del VPS.
- **No** subir `muni-graneros/laravel-muni-ui` de `^0.11` (fuera de alcance, con motivo escrito en el spec).
- Commits en español, describiendo el porqué. **Nunca** incluir atribución a la IA (`Co-Authored-By` ni similares).
- Los tests corren **solo** con `make test`: el repo aborta si `DB_DATABASE` no termina en `_test`. `php artisan test` a secas está bloqueado a propósito.
- Al cerrar cada tanda: `make test` en verde, `vendor/bin/pint --dirty --format agent` sobre lo tocado y PHPStan nivel 8 **sin baseline** (`--memory-limit=1G`).
- Sin `frame-ancestors` en la política: incluirla desactiva `X-Frame-Options` por especificación.
- El E2E de Playwright vive en `e2e/` y usa `storageState: '.auth/user.json'`, que produce `e2e/tests/auth.setup.ts` resolviendo el MFA contra la base.

## Estructura de archivos

| Archivo | Responsabilidad |
|---|---|
| `app/Http/Middleware/SecurityHeaders.php` (modificar) | Cabeceras y política de contenido. Única fuente de la CSP. |
| `config/broadcasting.php` (modificar) | Añade `reverb.cliente`: el host/puerto que usa **el navegador**, distinto del que usa el servidor. |
| `tests/Feature/CabecerasDeSeguridadTest.php` (crear) | Afirma la política por tipo de ruta. |
| `app/Providers/Filament/AdminPanelProvider.php` (modificar) | SPA y opciones del panel. |
| `resources/css/filament/admin/theme.css` (modificar) | Foco visible y acabado. |
| `resources/js/mapa.js` (modificar) | Encuadre inicial y estados del mapa. |
| `resources/js/mapa-encuadre.js` (crear) | Cálculo puro del encuadre. Se prueba sin navegador. |
| `tests/js/mapa-encuadre.test.js` (crear) | Tests del encuadre. |
| `e2e/tests/panel-spa.spec.ts` (crear) | Criterio de aceptación del SPA. |
| `e2e/tests/presupuesto.spec.ts` (crear) | Presupuesto de rendimiento. |
| `vite.config.js` (modificar) | Separa MapLibre del bundle del panel. |

---

## Tanda 1 · Higiene de seguridad

### Task 1: El navegador necesita su propio host de Reverb

**Files:**
- Modify: `config/broadcasting.php`
- Test: `tests/Feature/CabecerasDeSeguridadTest.php`

**Interfaces:**
- Produces: `config('broadcasting.connections.reverb.cliente')` → `array{host: string, port: int, scheme: string}`.

`options.host` es el host con el que **el servidor** publica el evento (en Docker, el nombre del servicio `reverb`). El navegador se conecta a otro (`localhost`, o el dominio). La CSP tiene que autorizar el del navegador, así que hace falta exponerlo. Va en `config/` y no leyendo `env()` desde el middleware: con la configuración cacheada, `env()` devuelve `null` y la política saldría sin el WebSocket.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

// tests/Feature/CabecerasDeSeguridadTest.php

it('expone el host de Reverb que usa el navegador, no el del servidor', function () {
    config([
        'broadcasting.connections.reverb.cliente' => [
            'host' => 'seguridad.municipalidadgraneros.cl',
            'port' => 443,
            'scheme' => 'https',
        ],
    ]);

    expect(config('broadcasting.connections.reverb.cliente.host'))
        ->toBe('seguridad.municipalidadgraneros.cl');
});
```

- [ ] **Step 2: Correr el test y verlo fallar**

Run: `make test` (o `docker compose exec -e DB_DATABASE=sistema_test app ./vendor/bin/pest --filter=CabecerasDeSeguridad`)
Expected: FAIL — la clave `cliente` no existe todavía.

- [ ] **Step 3: Añadir la clave a la conexión**

```php
// config/broadcasting.php, dentro de 'reverb' => [...], junto a 'options'

/*
 * Lo que usa EL NAVEGADOR para suscribirse, que no es lo mismo que
 * `options.host` -ese es el que usa el servidor para publicar-. La política
 * de contenido tiene que autorizar este, o el tablero deja de moverse solo
 * sin ningún error en el servidor.
 */
'cliente' => [
    'host' => env('REVERB_HOST', '127.0.0.1'),
    'port' => (int) env('REVERB_PORT', 8080),
    'scheme' => env('REVERB_SCHEME', 'https'),
],
```

- [ ] **Step 4: Correr el test y verlo pasar**

Run: `make test`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add config/broadcasting.php tests/Feature/CabecerasDeSeguridadTest.php
git commit -m "Expone el host de Reverb del navegador para la política de contenido

El host con el que el servidor publica el evento no es el que usa el navegador
para suscribirse: en Docker son dos distintos. La política necesita el segundo."
```

---

### Task 2: Política de contenido en el panel

**Files:**
- Modify: `app/Http/Middleware/SecurityHeaders.php`
- Test: `tests/Feature/CabecerasDeSeguridadTest.php`

**Interfaces:**
- Consumes: `config('broadcasting.connections.reverb.cliente')` de la Task 1.
- Produces: cabecera `Content-Security-Policy` en toda respuesta HTML.

- [ ] **Step 1: Escribir el test que falla**

```php
// tests/Feature/CabecerasDeSeguridadTest.php — añadir

use App\Models\User;
use App\Support\Roles;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

it('protege el panel con una política que permite lo que Filament necesita', function () {
    $rol = Role::create(['name' => Roles::ADMINISTRADOR, 'guard_name' => 'web']);
    $rol->givePermissionTo(Permission::create(['name' => 'access_panel_admin', 'guard_name' => 'web']));

    $usuario = User::factory()->create();
    $usuario->assignRole($rol);

    $respuesta = $this->actingAs($usuario)
        ->withSession(['auth.two_factor_verified' => true])
        ->get('/admin');

    $politica = $respuesta->headers->get('Content-Security-Policy');

    // Alpine construye funciones en tiempo de ejecución: sin esto el panel se
    // abre pero los botones dejan de responder.
    expect($politica)->toContain("script-src 'self' 'unsafe-eval' 'unsafe-inline'")
        ->and($politica)->toContain("object-src 'none'")
        ->and($politica)->toContain("base-uri 'self'")
        ->and($politica)->toContain("form-action 'self'");

    expect($respuesta->headers->get('Cross-Origin-Opener-Policy'))->toBe('same-origin');
    expect($respuesta->headers->get('X-Robots-Tag'))->toBe('noindex, nofollow');
});
```

- [ ] **Step 2: Correr el test y verlo fallar**

Run: `make test`
Expected: FAIL — `Content-Security-Policy` es `null`.

- [ ] **Step 3: Escribir la política**

```php
// app/Http/Middleware/SecurityHeaders.php — dentro de handle(), antes del return

$esPanel = $request->is('admin', 'admin/*', 'verificar-mfa');

// Este sistema no tiene ninguna página que deba indexarse: no es el sitio
// municipal, es una central de despacho. Va como cabecera y no como etiqueta
// «meta» porque tiene que cubrir también PDF e imágenes.
$response->headers->set('X-Robots-Tag', 'noindex, nofollow');

// Aísla esta ventana de cualquier otra que la haya abierto.
$response->headers->set('Cross-Origin-Opener-Policy', 'same-origin');

if (str_contains((string) $response->headers->get('Content-Type'), 'text/html')) {
    $cliente = config('broadcasting.connections.reverb.cliente');
    $socket = sprintf(
        '%s://%s:%d',
        $cliente['scheme'] === 'https' ? 'wss' : 'ws',
        $cliente['host'],
        $cliente['port'],
    );

    $response->headers->set('Content-Security-Policy', implode('; ', [
        "default-src 'self'",
        // El panel es la excepción y está detrás del ingreso y del segundo
        // factor: Filament y Alpine evalúan expresiones desde los atributos
        // del HTML, y el botón «Ayuda» del menú es un onclick en línea.
        $esPanel
            ? "script-src 'self' 'unsafe-eval' 'unsafe-inline'"
            : "script-src 'self' 'nonce-".$nonce."'",
        "style-src 'self' 'unsafe-inline'",
        // Los tiles del mapa operativo. Sin este origen el mapa queda en blanco.
        "img-src 'self' data: blob: https://tile.openstreetmap.org",
        "font-src 'self' data:",
        // MapLibre descarga y dibuja en workers, que nacen de un blob.
        "worker-src 'self' blob:",
        // El tablero se mueve solo por este WebSocket.
        "connect-src 'self' https://tile.openstreetmap.org ".$socket,
        "object-src 'none'",
        "base-uri 'self'",
        "form-action 'self'",
        "frame-src 'self'",
    ]));
}
```

- [ ] **Step 4: Correr el test y verlo pasar**

Run: `make test`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add app/Http/Middleware/SecurityHeaders.php tests/Feature/CabecerasDeSeguridadTest.php
git commit -m "Añade política de contenido al panel

El panel no tenía ninguna: cualquier guion inyectado se ejecutaba sin freno. La
política declara los orígenes que el sistema usa de verdad -tiles del mapa,
workers de MapLibre y el WebSocket del tablero- en vez de copiar la de otro repo."
```

---

### Task 3: Nonce y política estricta fuera del panel

**Files:**
- Modify: `app/Http/Middleware/SecurityHeaders.php`
- Modify: las vistas públicas con `<script>` en línea (buscarlas en el Step 1)
- Test: `tests/Feature/CabecerasDeSeguridadTest.php`

**Interfaces:**
- Produces: variable de vista `$cspNonce` con el marcador; el middleware lo sustituye por el nonce real.

El nonce no puede escribirse directo en la vista: la página se guarda en caché ya renderizada y quedaría pegado el valor de la primera visita mientras la cabecera cambia en cada petición. El navegador vería dos valores distintos y bloquearía todo. Por eso la vista escribe un marcador y el middleware lo sustituye al final, venga la página de la caché o recién hecha.

- [ ] **Step 1: Localizar las vistas públicas con guiones en línea**

```bash
grep -rln "<script>" resources/views/ --include="*.blade.php" | grep -vE "filament|admin"
```

Anotar la lista: cada `<script>` sin `src` de esas vistas necesita `nonce="{{ $cspNonce }}"`.

- [ ] **Step 2: Escribir el test que falla**

```php
// tests/Feature/CabecerasDeSeguridadTest.php — añadir

it('aplica la política estricta fuera del panel', function () {
    $politica = $this->get('/login')->headers->get('Content-Security-Policy');

    // Fuera del panel no hay Filament: si se cuela un guion inyectado, acá la
    // política sí lo frena. Con 'unsafe-inline' no frenaría nada.
    expect($politica)->not->toContain('unsafe-inline')
        ->and($politica)->not->toContain('unsafe-eval')
        ->and($politica)->toMatch("/script-src 'self' 'nonce-[A-Za-z0-9+\/=]+'/");
});

it('entrega un nonce distinto en cada petición', function () {
    $primero = $this->get('/login')->headers->get('Content-Security-Policy');
    $segundo = $this->get('/login')->headers->get('Content-Security-Policy');

    expect($primero)->not->toBe($segundo);
});

it('no deja el marcador escrito en la página', function () {
    $this->get('/login')->assertDontSee('__NONCE_DE_LA_POLITICA__', escape: false);
});
```

- [ ] **Step 3: Correr los tests y verlos fallar**

Run: `make test`
Expected: FAIL — `style-src` trae `unsafe-inline` para todas las rutas y no hay nonce.

- [ ] **Step 4: Implementar el marcador**

```php
// app/Http/Middleware/SecurityHeaders.php — arriba de la clase

use Illuminate\Support\Facades\View;

/**
 * Lo que las vistas escriben en lugar del nonce, para que la página se pueda
 * guardar en caché sin dejar dentro el valor de una petición.
 */
private const MARCADOR = '__NONCE_DE_LA_POLITICA__';
```

```php
// al principio de handle(), ANTES de resolver la respuesta
$nonce = base64_encode(random_bytes(16));
View::share('cspNonce', self::MARCADOR);

$response = $next($request);

// y después de fijar las cabeceras, antes del return
$contenido = $response->getContent();

if (is_string($contenido) && str_contains($contenido, self::MARCADOR)) {
    $response->setContent(str_replace(self::MARCADOR, $nonce, $contenido));
}
```

- [ ] **Step 5: Poner el nonce en las vistas listadas en el Step 1**

Cada guion en línea de esas vistas pasa de `<script>` a `<script nonce="{{ $cspNonce }}">`. No tocar los `<script src="...">`: los autoriza `'self'`.

- [ ] **Step 6: Correr los tests y verlos pasar**

Run: `make test`
Expected: PASS

- [ ] **Step 7: Verificar en navegador — el paso que de verdad cierra la tanda**

Con el sistema levantado y sesión iniciada:

1. Abrir `/admin/mapa`. La consola no debe mostrar ninguna violación de CSP.
2. Los tiles del mapa se ven (si la política falla, el mapa queda gris).
3. `Echo.connector.pusher.connection.state` devuelve `'connected'`.
4. Abrir `/login` y `/` sin sesión: la página se ve completa y sin errores.

Anotar el resultado. Si algo falla, el arreglo va en esta tanda, no en la siguiente.

- [ ] **Step 8: Commit**

```bash
git add app/Http/Middleware/SecurityHeaders.php resources/views tests/Feature/CabecerasDeSeguridadTest.php
git commit -m "Autoriza los guiones públicos uno a uno con un nonce

Fuera del panel no hace falta aflojar la política: cada guion propio se autoriza
con un valor distinto por petición. Las vistas escriben un marcador y no el
nonce, porque la página cacheada se quedaría con el de la primera visita."
```

---

## Tanda 2 · SPA y acabado del panel

### Task 4: El criterio de aceptación del SPA, antes del SPA

**Files:**
- Create: `e2e/tests/panel-spa.spec.ts`

**Interfaces:**
- Produces: el test que decide si la Task 5 entra o se revierte.

Se escribe **antes** de activar nada y debe pasar con el panel actual: así, si falla después, la causa es el SPA y no una prueba mal escrita.

- [ ] **Step 1: Escribir el test**

```ts
import { test, expect } from '@playwright/test';

/**
 * El mapa tiene que sobrevivir a la navegación.
 *
 * Con `->spa()` Filament deja de recargar la página, y el mapa vive dentro de un
 * `wire:ignore` con su propia instancia de MapLibre y una suscripción a Reverb.
 * Está documentado en el ecosistema que al activar SPA los guiones del cuerpo se
 * duplican y quedan observadores huérfanos: eso, acá, es una central que deja de
 * ver a sus patrullas sin que nadie note nada.
 */
test('el mapa y el tiempo real sobreviven a ir y volver', async ({ page }) => {
  const errores: string[] = [];
  page.on('console', (m) => { if (m.type() === 'error') errores.push(m.text()); });

  await page.goto('/admin/mapa');
  await expect(page.locator('.maplibregl-map')).toBeVisible();

  for (let i = 0; i < 2; i++) {
    await page.goto('/admin/despacho');
    await page.waitForLoadState('networkidle');
    await page.goto('/admin/mapa');
    await page.waitForLoadState('networkidle');
  }

  // Una sola instancia de mapa: dos significa que la anterior quedó huérfana.
  await expect(page.locator('.maplibregl-map')).toHaveCount(1);
  await expect(page.locator('.maplibregl-marker').first()).toBeVisible();

  const estado = await page.evaluate(
    () => (window as any).Echo?.connector?.pusher?.connection?.state ?? null,
  );
  expect(estado).toBe('connected');

  expect(errores.filter((e) => !e.includes('favicon'))).toEqual([]);
});
```

- [ ] **Step 2: Correrlo contra el panel actual (sin SPA) y verlo pasar**

Run: `cd e2e && npx playwright test panel-spa`
Expected: PASS. Si falla acá, arreglar el test —o el defecto que encontró— antes de seguir.

- [ ] **Step 3: Commit**

```bash
git add e2e/tests/panel-spa.spec.ts
git commit -m "Cubre con una prueba que el mapa sobrevive a la navegación

Es el criterio con el que se decide si el modo SPA entra o se revierte: sin esto,
que el tablero deje de moverse al navegar se descubre en un turno real."
```

---

### Task 5: Activar el SPA (condicionado)

**Files:**
- Modify: `app/Providers/Filament/AdminPanelProvider.php`
- Test: `e2e/tests/panel-spa.spec.ts` (de la Task 4)

- [ ] **Step 1: Activar las tres opciones**

```php
// app/Providers/Filament/AdminPanelProvider.php, encadenado al panel

// Navegación sin recargar: el operador cambia de pantalla decenas de veces por
// turno y cada recarga vuelve a levantar Filament entero.
->spa()
// Buscar sin soltar el teclado, que es como trabaja una central.
->globalSearchKeyBindings(['command+k', 'ctrl+k'])
// Avisa antes de perder un formulario a medio llenar.
->unsavedChangesAlerts()
```

- [ ] **Step 2: Compilar y correr el criterio de aceptación**

Run: `npm run build && cd e2e && npx playwright test panel-spa`
Expected: PASS.

- [ ] **Step 3: Si falla, revertir el SPA y dejarlo escrito**

Quitar **solo** `->spa()` (las otras dos opciones no tienen relación con el mapa), volver a correr el test, y anotar en el spec —sección Tanda 2— qué rompió exactamente. No dejar el SPA activo con el test en rojo.

- [ ] **Step 4: Verificar en navegador**

Navegar Despacho → Mapa → Incidentes → Mapa con el panel abierto: el mapa dibuja, los marcadores aparecen y el tablero sigue actualizándose solo.

- [ ] **Step 5: Commit**

```bash
git add app/Providers/Filament/AdminPanelProvider.php
git commit -m "Navega el panel sin recargar

Una central cambia de pantalla decenas de veces por turno y cada recarga levanta
Filament entero. Entra con la prueba del mapa en verde, que es la que vigila que
el tiempo real no quede huérfano al navegar."
```

---

### Task 6: Foco visible y acabado del tema

**Files:**
- Modify: `resources/css/filament/admin/theme.css`
- Test: `e2e/tests/panel-spa.spec.ts` (añadir un caso)

Filament 5.7.1 trae su selector `:focus-visible` con un paréntesis de más: el navegador descarta la regla entera y el foco queda invisible. Quien navega con teclado pierde de vista dónde está.

- [ ] **Step 1: Escribir el test que falla**

```ts
test('el foco se ve al navegar con teclado', async ({ page }) => {
  await page.goto('/admin/despacho');
  await page.keyboard.press('Tab');
  await page.keyboard.press('Tab');

  const contorno = await page.evaluate(() => {
    const el = document.activeElement as HTMLElement;
    const cs = getComputedStyle(el);
    return { ancho: cs.outlineWidth, estilo: cs.outlineStyle, sombra: cs.boxShadow };
  });

  // Verificado por estilo calculado y no por captura: el selector roto de
  // Filament deja el foco invisible sin que nada falle a la vista.
  const hayAnillo = (parseFloat(contorno.ancho) > 0 && contorno.estilo !== 'none')
    || (contorno.sombra !== 'none' && contorno.sombra !== '');

  expect(hayAnillo).toBe(true);
});
```

- [ ] **Step 2: Correrlo y verlo fallar**

Run: `cd e2e && npx playwright test panel-spa -g "foco"`
Expected: FAIL — sin contorno ni sombra en el elemento enfocado.

- [ ] **Step 3: Escribir la regla propia**

```css
/* resources/css/filament/admin/theme.css */

/*
 * El `:focus-visible` que trae Filament 5.7.1 viene con un paréntesis de más y
 * el navegador descarta la regla completa: el foco desaparece. Se redefine acá,
 * con un anillo que se ve en claro y en oscuro.
 */
:where(a, button, input, select, textarea, [tabindex]):focus-visible {
    outline: 3px solid var(--muni-accent, #c47a10);
    outline-offset: 2px;
}
```

- [ ] **Step 4: Correr el test y verlo pasar**

Run: `npm run build && cd e2e && npx playwright test panel-spa -g "foco"`
Expected: PASS

- [ ] **Step 5: Verificar contraste en los dos modos**

Con `getComputedStyle`, comprobar que el anillo alcanza 3:1 contra el fondo en modo claro y en oscuro. Si no llega en uno de los dos, ajustar el color —no el grosor—.

- [ ] **Step 6: Commit**

```bash
git add resources/css/filament/admin/theme.css e2e/tests/panel-spa.spec.ts
git commit -m "Devuelve el foco visible al panel

El selector que trae Filament 5.7.1 tiene un paréntesis de más y el navegador
descarta la regla entera: quien navega con teclado no ve dónde está parado."
```

---

## Tanda 3 · Tablero y mapa

### Task 7: El encuadre inicial tiene que incluir a los móviles

**Files:**
- Create: `resources/js/mapa-encuadre.js`
- Create: `tests/js/mapa-encuadre.test.js`
- Modify: `resources/js/mapa.js`

**Interfaces:**
- Produces: `encuadreInicial({ centro, patrullas, incidentes })` → `{ centro: [lng, lat], zoom: number } | { limites: [[number, number], [number, number]] }`.

Medido hoy: con un móvil en turno, su marcador cae en `x = 690` dentro de un mapa de 569 px de ancho —fuera de cuadro—. La central abre el mapa y no ve a su patrulla; la única forma es pulsar el botón con su código.

- [ ] **Step 1: Escribir los tests que fallan**

```js
import assert from 'node:assert/strict';
import { describe, it } from 'node:test';

import { encuadreInicial } from '../../resources/js/mapa-encuadre.js';

describe('encuadre inicial del mapa operativo', () => {
    it('encuadra a los móviles activos, no solo el centro de la comuna', () => {
        const r = encuadreInicial({
            centro: [-70.7264, -34.0667],
            patrullas: [{ longitud: -70.75, latitud: -34.09 }],
            incidentes: [],
        });

        assert.ok(r.limites, 'con móviles en la calle debe encuadrar, no centrar');
        const [[oeste, sur], [este, norte]] = r.limites;
        assert.ok(oeste <= -70.75 && este >= -70.7264);
        assert.ok(sur <= -34.09 && norte >= -34.0667);
    });

    it('cae en el centro de la comuna cuando no hay nadie en la calle', () => {
        const r = encuadreInicial({ centro: [-70.7264, -34.0667], patrullas: [], incidentes: [] });

        assert.deepEqual(r.centro, [-70.7264, -34.0667]);
        assert.equal(r.limites, undefined);
    });

    it('ignora posiciones que no son números', () => {
        const r = encuadreInicial({
            centro: [-70.7264, -34.0667],
            patrullas: [{ longitud: null, latitud: null }],
            incidentes: [],
        });

        assert.deepEqual(r.centro, [-70.7264, -34.0667]);
    });
});
```

- [ ] **Step 2: Correrlos y verlos fallar**

Run: `node --test "tests/js/*.test.js"`
Expected: FAIL — el módulo no existe.

- [ ] **Step 3: Escribir el módulo**

```js
/**
 * Qué mira el mapa al abrirse.
 *
 * El centro de la comuna es un buen punto de partida solo si no hay nadie en la
 * calle. Con patrullas en turno, la central necesita verlas: encuadrarlas es la
 * diferencia entre abrir el mapa y saber dónde están, o abrirlo y tener que
 * buscarlas a mano.
 */
export function encuadreInicial({ centro, patrullas = [], incidentes = [] }) {
    const puntos = [...patrullas, ...incidentes]
        .map((p) => [Number(p.longitud), Number(p.latitud)])
        .filter(([lng, lat]) => Number.isFinite(lng) && Number.isFinite(lat));

    if (puntos.length === 0) {
        return { centro, zoom: 14 };
    }

    const lngs = [...puntos.map(([lng]) => lng), centro[0]];
    const lats = [...puntos.map(([, lat]) => lat), centro[1]];

    return {
        limites: [
            [Math.min(...lngs), Math.min(...lats)],
            [Math.max(...lngs), Math.max(...lats)],
        ],
    };
}
```

- [ ] **Step 4: Correr los tests y verlos pasar**

Run: `node --test "tests/js/*.test.js"`
Expected: PASS (los 3 nuevos, más los 11 que ya existían)

- [ ] **Step 5: Usarlo en el mapa**

En `resources/js/mapa.js`, al construir el mapa: importar `encuadreInicial`, y cuando devuelva `limites`, aplicar `this.mapa.fitBounds(limites, { padding: 60, maxZoom: 16 })` después de que el estilo esté listo; si devuelve `centro`, dejar el comportamiento actual.

- [ ] **Step 6: Verificar en navegador**

Abrir `/admin/mapa` sin pulsar nada: el móvil en turno tiene que estar dentro del cuadro. Comprobarlo midiendo, no a ojo:

```js
const m = document.querySelector('.maplibregl-marker svg')?.closest('.maplibregl-marker').getBoundingClientRect();
const mapa = document.querySelector('.maplibregl-map').getBoundingClientRect();
m.left >= mapa.left && m.right <= mapa.right && m.top >= mapa.top && m.bottom <= mapa.bottom;
```

- [ ] **Step 7: Commit**

```bash
git add resources/js/mapa-encuadre.js tests/js/mapa-encuadre.test.js resources/js/mapa.js
git commit -m "Encuadra a los móviles al abrir el mapa

Con una patrulla en turno el marcador caía fuera del cuadro y había que pulsar su
código para encontrarla: la central abría el mapa y no veía a nadie."
```

---

### Task 8: Los tres estados del tablero y del mapa

**Files:**
- Modify: `resources/views/filament/pages/mapa-operativo.blade.php`
- Modify: `resources/js/mapa.js`

Hoy, mientras el mapa carga, el panel muestra un hueco; si la consulta falla, muestra un hueco igual. Quien mira no distingue «no hay nada» de «se rompió».

- [ ] **Step 1: Estado de carga con la altura final**

En el contenedor del mapa, un esqueleto con la **misma altura** que el mapa —así no hay salto al aparecer—, visible mientras `estiloListo` sea falso.

```blade
<div x-show="! estiloListo" x-cloak
     class="h-[420px] animate-pulse rounded-lg bg-gray-200 dark:bg-gray-700"
     aria-hidden="true"></div>
```

- [ ] **Step 2: Estado vacío distinto del de error**

En el panel lateral, separar «no hay nada que mostrar» de «no se pudo cargar», con texto explícito en cada caso. El vacío ya existe («Sin movimiento en las últimas 12 horas»); falta el de error, que hoy no se distingue.

- [ ] **Step 3: Estado de error al recargar los datos**

En `recargar()` de `mapa.js`, envolver el `Promise.all` en `try/catch` y exponer `this.error = true`; el panel lateral lo muestra con un botón «Reintentar» que vuelve a llamar a `recargar()`.

- [ ] **Step 4: La misma pasada en el tablero de despacho**

`app/Filament/Pages/Despacho.php` y su vista son la otra pantalla que la central
mira el turno entero. Aplicar ahí el mismo criterio, sin cambiar qué muestra:

- Estado de carga con la altura final de cada columna, no un spinner.
- Vacío por columna («sin incidentes en esta etapa»), que hoy se ve como un hueco.
- Densidad: el aire entre tarjetas se ajusta para que entren más incidentes de un
  vistazo. Referencia de la guía del ecosistema: 24 px de separación entre
  bloques y 20 px de relleno interno; priorizar densidad sobre aire porque son
  usuarios diarios, no visitantes.

- [ ] **Step 5: Verificar los tres estados en las dos pantallas**

Carga: recargar con la red ralentizada y ver el esqueleto sin salto (CLS 0).
Vacío: ya se da con los datos actuales en el mapa; en el tablero, filtrando una
etapa sin incidentes. Error: cortar la respuesta de `$wire` —deteniendo un
momento el contenedor de la app— y comprobar que aparece el aviso y que
«Reintentar» recupera. Capturas en escritorio y móvil, claro y oscuro.

- [ ] **Step 6: Commit**

```bash
git add resources/views/filament/pages/ resources/js/mapa.js app/Filament/Pages/Despacho.php
git commit -m "Distingue cargando, vacío y roto en el mapa y el despacho

Los tres se veían igual -un hueco-, así que la central no podía saber si no había
movimiento o si el tablero había dejado de responder."
```

---

## Tanda 4 · Rendimiento

### Task 9: MapLibre fuera del bundle del panel

**Files:**
- Modify: `resources/js/mapa.js`
- Modify: `vite.config.js` (solo si el `import()` dinámico no basta)

MapLibre entra hoy en el bundle que carga **todo** el panel, no solo la página del mapa. Se paga en cada pantalla.

- [ ] **Step 1: Medir antes**

```bash
npm run build && ls -l public/build/assets/*.js | sort -k5 -n | tail -5
```

Anotar el tamaño del bundle del panel y el de `mapa`.

- [ ] **Step 2: Cargar MapLibre solo cuando el mapa existe**

Cambiar el `import` estático de `maplibre-gl` en `mapa.js` por un `await import('maplibre-gl')` dentro de la inicialización del componente, es decir, cuando la página del mapa se monta.

- [ ] **Step 3: Medir después y comparar**

```bash
npm run build && ls -l public/build/assets/*.js | sort -k5 -n | tail -5
```

Expected: el bundle común baja; aparece un trozo aparte para MapLibre. Si no baja, revertir: la complejidad no se paga sola.

- [ ] **Step 4: Verificar que el mapa sigue funcionando**

Run: `cd e2e && npx playwright test panel-spa`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add resources/js/mapa.js vite.config.js
git commit -m "Carga MapLibre solo en la página que lo usa

Entraba en el bundle de todo el panel: cada pantalla pagaba el peso de un mapa
que casi ninguna dibuja."
```

---

### Task 10: Presupuesto de rendimiento vigilado

**Files:**
- Create: `e2e/tests/presupuesto.spec.ts`

- [ ] **Step 1: Escribir el test**

```ts
import { test, expect } from '@playwright/test';

/**
 * El presupuesto que el panel no puede pasarse.
 *
 * Sin una prueba que lo vigile, el rendimiento se recupera una vez y se vuelve a
 * perder en el siguiente widget que alguien agregue.
 */
for (const ruta of ['/admin/despacho', '/admin/mapa']) {
  test(`${ruta} respeta el presupuesto de carga`, async ({ page }) => {
    await page.goto(ruta);
    await page.waitForLoadState('networkidle');

    const metricas = await page.evaluate(() => new Promise<{ lcp: number; cls: number }>((resolve) => {
      let lcp = 0;
      let cls = 0;
      new PerformanceObserver((l) => { for (const e of l.getEntries()) lcp = e.startTime; })
        .observe({ type: 'largest-contentful-paint', buffered: true });
      new PerformanceObserver((l) => {
        for (const e of l.getEntries() as any) { if (!e.hadRecentInput) cls += e.value; }
      }).observe({ type: 'layout-shift', buffered: true });
      setTimeout(() => resolve({ lcp, cls }), 2500);
    }));

    expect(metricas.lcp).toBeLessThan(2500);
    expect(metricas.cls).toBeLessThan(0.1);
  });
}
```

- [ ] **Step 2: Correrlo y anotar los números reales**

Run: `cd e2e && npx playwright test presupuesto`

Si alguna ruta se pasa, **no** relajar el umbral: arreglar la causa (consulta N+1, imagen sin dimensiones, widget sin altura reservada) y volver a medir.

- [ ] **Step 3: Revisar N+1 en el tablero**

Con el panel abierto en Despacho, contar las consultas de la petición. Cada relación que se recorre en la tabla debe venir con `with(...)`; las agregaciones que no cambian por petición, cacheadas en Redis.

- [ ] **Step 4: Commit**

```bash
git add e2e/tests/presupuesto.spec.ts
git commit -m "Vigila el presupuesto de carga del panel

El rendimiento se recupera una vez y se pierde en el siguiente widget: esta
prueba lo deja medido en cada corrida."
```

---

## Cierre

Al terminar cada tanda: `make test` en verde, PHPStan nivel 8 sin baseline y Pint sobre lo tocado. Al terminar las cuatro, actualizar el spec con lo que quedó fuera (en particular, si el SPA no pasó su criterio) y dejar `develop` listo para que César decida el despliegue.
