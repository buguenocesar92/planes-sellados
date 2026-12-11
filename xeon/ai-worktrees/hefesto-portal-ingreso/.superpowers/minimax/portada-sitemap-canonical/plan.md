# Plan: el sitemap anuncia solo lo corporativo; robots y canonical quedan fijados por test

## Correcciones 11-dic

- Log propio del slug: todo comando escribe en `/tmp/portada-sitemap-canonical*.log` (antes `/tmp/pi.log`, compartido), y la base aislada usa el nombre `portada-sitemap` (antes `portada-ingreso`, compartido con los otros sub-planes).
- El rojo de Astro queda atado al test: solo cuenta si el build pasó y el reporte JSON de Vitest marca como `failed` el `it` «anuncia exactamente la portada en los dos idiomas y lo legal».
- El barrido de tests ya no da permiso abierto: lista cerrada de tres archivos con su línea (verificada en `develop` el 11-dic); cualquier otra aserción que aparezca va a `bloqueo.md` y no se toca.
- Se quitan los ajustes condicionales: se leyeron `RobotsTest.php`, `DireccionCanonicaTest.php`, `PortadaTest.php` y `App\Support\Sitio\Sitemap`; la configuración de robots y la forma del canonical quedan fijadas en el plan, y la portada `/` la pone `Sitemap::reiniciar()` (sin rama «si no fuera así»).
- El test de Astro usa `archivoDe` de `tests/ayuda-dist.ts` desde el principio (existe en `develop`), sin armar rutas a mano.
- El verde PHP se limita a `tests/Feature/Sitio` y a los dos tests de otras carpetas que tocan sitemap/robots; la suite completa queda para la CI del PR.
- Nota de la regla de César: migrar a `spatie/laravel-sitemap` / `@astrojs/sitemap` queda para un plan futuro de SEO (aquí solo se acortan dos listas).

Sub-plan 3 de 4 del plan bloqueado `hefesto-portada-ingreso` (ronda 6). César aprobó partirlo (brief del 11-dic).
Orden: `portada-marca-textos` → `portada-astro-tesis` → **`portada-sitemap-canonical`** → `portada-redirecciones-301`.
Va ANTES de los 301 a propósito: sacar del sitemap las páginas comerciales no rompe nada (siguen respondiendo 200 hasta el sub-plan 4), y así el sub-plan de 301 no arrastra cambios de SEO.

- Repo `hefesto-portal` (Hefesto, personal). Worktree `~/ai-worktrees/hefesto-portal-ingreso`, rama `feature/hefesto-ingreso-sso`.
- Requisito de César (2026-12-10): «Actualizar sitemap, robots y canonical». hefesto-studio.cl queda con la portada (`/`, `/en`) y lo legal.

## Datos de cliente: no

## Docker permitido

Solo para `tools/dev/test-aislado.sh` (Pest en `docker run --rm` con base propia). Ningún otro uso de Docker; no se levantan ni reinician contenedores.

## Diagnóstico

1. Laravel: `app/Providers/AppServiceProvider.php:197-210` registra en `Sitemap::agregar` once URLs: `/plataforma`, `/estudio`, `/precios`, `/contacto`, `/legal/terminos`, `/legal/privacidad`, `/en`, `/en/platform`, `/en/studio`, `/en/pricing` y `/en/contact` (más la portada `/`, que pone `Sitemap::reiniciar()` en `:196`; ver `app/Support/Sitio/Sitemap.php`, que siempre registra `/` primero). `:214-216` agrega `/legal/subencargados` solo si hay versión aprobada (se queda). Líneas verificadas en `develop` (92704f5) el 11-dic; si en la rama del worktree están corridas, se ubica el bloque por su contenido, no por el número.
2. Astro: `frontend-astro/scripts/escribir-estaticos.mjs:93-111` (`PAGINAS`, «las dieciséis direcciones públicas») genera `dist/sitemap.xml`.
3. Robots: Laravel `BuscadoresController::robots` (`app/Http/Controllers/*/BuscadoresController.php:21-36`) ya escribe `Sitemap: <absoluta>/sitemap.xml` cuando `Indexacion::permitida`; Astro, `escribir-estaticos.mjs:89-91`, solo en modo live (`enVivo`). Hoy no hay test Laravel que asevere la línea `Sitemap:` junto con la lista nueva.
   La configuración que enciende `Indexacion::permitida` en tests es la de `tests/Feature/Sitio/RobotsTest.php`: `app.url = https://sistema.ejemplo.cl` y `sitio.dominios_indexables = ['sistema.ejemplo.cl']`; con eso robots trae `Sitemap: https://sistema.ejemplo.cl/sitemap.xml\n`. Es la que usa el test nuevo.
4. Canonical: Astro lo prueba `frontend-astro/tests/dist.test.ts:38-43` (absoluto, por ruta). Laravel: `tests/Feature/Sitio/DireccionCanonicaTest.php` (desde `app.url`). Forma fijada en Laravel: `resources/views/components/sitio/seo.blade.php:46` escribe `<link rel="canonical" href="{{ $canonica }}">` con `Direccion::canonica(request())`; la portada queda con barra final (`href="https://sistema.ejemplo.cl/"`, ver `PortadaTest.php:98`) y el resto sin barra (`href="https://…/en"`). Las páginas legales usan el mismo layout (`resources/views/sitio/legal.blade.php`).
5. Tests que fijan la lista vieja del sitemap:
   - `frontend-astro/tests/estaticos.test.ts:79-85` («el sitemap lista las dieciséis páginas públicas…»).
   - `frontend-astro/tests/paginas.test.ts:104-109` («el sitemap trae las páginas nuevas»: `/como-trabajamos`, `/preguntas`, `/en/how-we-work`, `/en/faq`).
   - `tests/Feature/Sitio/SitioStudioTest.php:253-261` («el sitemap anuncia también las páginas en inglés», asevera `/en/platform`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es acortar dos listas literales y fijarlas con tests; no hay variantes de comportamiento.

## Convenciones de verificación

- PHP: `tools/dev/test-aislado.sh portada-sitemap <rutas>` (nombre propio: base `sistema_def_portada_sitemap_test`, que no comparte con los otros sub-planes); todo comando PHP termina en `2>&1 | tee /tmp/portada-sitemap-canonical.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/portada-sitemap-canonical.log && grep -qE "[0-9]+ passed" /tmp/portada-sitemap-canonical.log`. Rojo PHP válido solo con `N failed`: `… 2>&1 | tee /tmp/portada-sitemap-canonical.log; ! grep -qE "[0-9]+ failed" /tmp/portada-sitemap-canonical.log` con `--rojo`. Ningún comando de este plan escribe en `/tmp/pi.log` ni en otro log que no lleve el slug. Si el stack (`hefesto-portal-app-frankenphp`, `-mariadb`) no corre, no se levanta: `PENDIENTE: stack sin levantar` en `bloqueo.md`.
- Astro: `cd frontend-astro && npm ci` si falta `node_modules`; todo build es `PUBLIC_API_MODE=mock npm run build` antes de `vitest`.
- Commits con `git commit --only -- <rutas>`, en español, sin atribución a IA.

## Tarea 1: sitemap de cuatro páginas en Laravel y Astro, con robots y canonical fijados

Archivos:
- `app/Providers/AppServiceProvider.php:197-210`: el primer `Sitemap::agregar` queda con, en este orden:
  `new UrlDelSitemap('/legal/terminos', changefreq: 'monthly', priority: 0.3)`, `new UrlDelSitemap('/legal/privacidad', changefreq: 'monthly', priority: 0.3)` y `new UrlDelSitemap('/en', changefreq: 'weekly', priority: 0.7)`. La portada `/` NO se agrega aquí: la pone `Sitemap::reiniciar()` (verificado en `app/Support/Sitio/Sitemap.php`). El comentario `// Versión en inglés…` se conserva sobre `/en`. El bloque condicional de subencargados no cambia.
- `frontend-astro/scripts/escribir-estaticos.mjs:92-111`: `PAGINAS = ['/', '/en', '/legal/terminos', '/legal/privacidad']`, con el comentario «Las cuatro direcciones corporativas: …».
- Tests nuevos `tests/Feature/Sitio/SitemapCorporativoTest.php` y `frontend-astro/tests/sitemap-corporativo.test.ts`.

Permiso explícito sobre tests existentes (los únicos cambios permitidos):
- `frontend-astro/tests/estaticos.test.ts:79-85`: el título pasa a «el sitemap lista las cuatro páginas corporativas y ninguna otra» y la lista esperada a `['/', '/en', '/legal/privacidad', '/legal/terminos']`. El `it` de peso (`:87-99`) NO cambia aquí (las páginas siguen en el build).
- `frontend-astro/tests/paginas.test.ts:104-109`: pasa a «el sitemap no anuncia páginas comerciales» y asevera `not.toMatch` para `/como-trabajamos`, `/preguntas`, `/en/how-we-work` y `/en/faq`.
- `tests/Feature/Sitio/SitioStudioTest.php:253-261`: se queda la aserción de `/en`; la de `/en/platform` pasa a `->not->toContain('<loc>https://hefesto.ejemplo.cl/en/platform</loc>')`.
- No hay más permisos. El barrido `git grep -nE "sitemap" -- tests frontend-astro/tests` en `develop` (11-dic) solo encontró esos tres tests con páginas comerciales dentro del sitemap; los demás que nombran el sitemap (`tests/Feature/Sitio/SitemapTest.php`, `RobotsTest.php`, `PortalSinIndexarAlLanzarTest.php`, `DireccionCanonicaTest.php`, `tests/Feature/Legal/PaginaDeSubencargadosTest.php:108-126`, `tests/Feature/Seguridad/HerenciaDelScaffoldTest.php:51`) no exigen páginas comerciales y NO se tocan.
- Barrido obligatorio antes del verde, solo para detectar: se corre el mismo `git grep` en la rama del worktree. Si aparece una aserción que exija una página comercial dentro del sitemap y no está en la lista de arriba, NO se modifica: se anota archivo y línea en `bloqueo.md` y la tarea se detiene hasta que el arquitecto amplíe el permiso.

Test (primero), `tests/Feature/Sitio/SitemapCorporativoTest.php`:

```php
<?php

use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('app.url', 'https://sistema.ejemplo.cl');
    config()->set('sitio.dominios_indexables', ['sistema.ejemplo.cl']);
    Cache::forget('sitio:sitemap');
});

it('el sitemap lista solo la portada en los dos idiomas y lo legal', function () {
    $xml = $this->get('https://sistema.ejemplo.cl/sitemap.xml')->assertOk()->getContent();
    preg_match_all('#<loc>https://sistema\.ejemplo\.cl([^<]*)</loc>#', (string) $xml, $m);
    $caminos = collect($m[1])->map(fn ($c) => ($c === '' || $c === '/') ? '/' : rtrim($c, '/'))->sort()->values()->all();

    expect(array_values(array_diff($caminos, ['/legal/subencargados'])))
        ->toBe(collect(['/', '/en', '/legal/privacidad', '/legal/terminos'])->sort()->values()->all());
});

it('ninguna página comercial queda en el sitemap', function (string $comercial) {
    $xml = (string) $this->get('https://sistema.ejemplo.cl/sitemap.xml')->assertOk()->getContent();
    expect($xml)->not->toContain('<loc>https://sistema.ejemplo.cl'.$comercial.'</loc>');
})->with(['/plataforma', '/estudio', '/precios', '/contacto', '/en/platform', '/en/studio', '/en/pricing', '/en/contact']);

it('robots apunta al sitemap absoluto en el dominio indexable', function () {
    expect($this->get('https://sistema.ejemplo.cl/robots.txt')->assertOk()->getContent())
        ->toContain('Sitemap: https://sistema.ejemplo.cl/sitemap.xml');
});

it('cada página que queda tiene canonical absoluto a sí misma y nunca a Next-IA', function (string $ruta) {
    $html = (string) $this->get('https://sistema.ejemplo.cl'.$ruta)->assertOk()->getContent();
    expect($html)->toMatch('#<link rel="canonical" href="https://sistema\.ejemplo\.cl'.preg_quote($ruta === '/' ? '' : $ruta, '#').'/?"#')
        ->and($html)->not->toMatch('#rel="canonical" href="https://(sitios\.)?next-ia\.cl#');
})->with(['/', '/en', '/legal/terminos', '/legal/privacidad']);
```

Sin ajustes condicionales: la configuración de `beforeEach` es la de `RobotsTest.php` y la regex del canonical calza con la forma de `seo.blade.php:46` (comillas dobles, `rel` antes de `href`; barra final solo en la portada, que la regex acepta con `/?`). Si aun así un caso falla en verde por la forma del HTML, no se ajusta la regex: se anota en `bloqueo.md`.

Test (primero), `frontend-astro/tests/sitemap-corporativo.test.ts`:

```ts
import { readFileSync } from 'node:fs';
import { describe, expect, it } from 'vitest';
import { DIST, html } from './ayuda-dist';

const caminos = (): string[] =>
    [...readFileSync(`${DIST}sitemap.xml`, 'utf8').matchAll(/<loc>([^<]+)<\/loc>/g)]
        .map((m) => new URL(m[1] ?? '').pathname.replace(/\/$/, '') || '/')
        .sort();

describe('sitemap corporativo del Astro', () => {
    it('anuncia exactamente la portada en los dos idiomas y lo legal', () => {
        expect(caminos()).toEqual(['/', '/en', '/legal/privacidad', '/legal/terminos'].sort());
    });

    it('no anuncia ninguna página comercial', () => {
        for (const c of ['/plataforma', '/estudio', '/precios', '/como-trabajamos', '/preguntas', '/contacto',
            '/en/platform', '/en/studio', '/en/pricing', '/en/how-we-work', '/en/faq', '/en/contact']) {
            expect(caminos(), c).not.toContain(c);
        }
    });

    it('cada página anunciada tiene canonical absoluto a sí misma', () => {
        for (const c of caminos()) {
            const pagina = html(c);
            const canonical = /<link rel="canonical" href="([^"]+)"/.exec(pagina)?.[1] ?? '';
            expect(new URL(canonical).pathname.replace(/\/$/, '') || '/', c).toBe(c);
            expect(canonical, c).not.toMatch(/next-ia\.cl/u);
        }
    });
});
```

`html()` y `DIST` vienen de `frontend-astro/tests/ayuda-dist.ts` (existe en `develop`): resuelve tanto `ruta.html` como `ruta/index.html`, así que el test no depende del formato del build.

Verificación:
- Rojo PHP: `bash $S/verificar.sh portada-sitemap-canonical 1 --rojo 'tools/dev/test-aislado.sh portada-sitemap tests/Feature/Sitio/SitemapCorporativoTest.php 2>&1 | tee /tmp/portada-sitemap-canonical.log; ! grep -qE "[0-9]+ failed" /tmp/portada-sitemap-canonical.log'`
- Rojo Astro (atado al `it`): el comando solo sale distinto de 0 si el build terminó bien Y el reporte JSON de Vitest trae el `it` «anuncia exactamente la portada en los dos idiomas y lo legal» con estado `failed`. Si el build se cae, el comando sale 0 y el rojo NO se registra (hay que ver `/tmp/portada-sitemap-canonical-build.log`).
  `bash $S/verificar.sh portada-sitemap-canonical 1 --rojo 'cd frontend-astro && rm -f /tmp/portada-sitemap-canonical-rojo.json && { PUBLIC_API_MODE=mock npm run build > /tmp/portada-sitemap-canonical-build.log 2>&1 || exit 0; } && { npx vitest run tests/sitemap-corporativo.test.ts --reporter=json --outputFile=/tmp/portada-sitemap-canonical-rojo.json || true; } && ! node -e "const r=require(\"/tmp/portada-sitemap-canonical-rojo.json\");const t=r.testResults.flatMap((f)=>f.assertionResults);process.exit(t.some((a)=>a.title===\"anuncia exactamente la portada en los dos idiomas y lo legal\"&&a.status===\"failed\")?0:1)"'`
- Verde Astro: `bash $S/verificar.sh portada-sitemap-canonical 1 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build > /tmp/portada-sitemap-canonical-build.log 2>&1 && npx vitest run && npm run check'`
- Verde PHP (acotado, por carga del Xeon): `bash $S/verificar.sh portada-sitemap-canonical 1 'tools/dev/test-aislado.sh portada-sitemap tests/Feature/Sitio tests/Feature/Legal/PaginaDeSubencargadosTest.php tests/Feature/Seguridad/HerenciaDelScaffoldTest.php 2>&1 | tee /tmp/portada-sitemap-canonical.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/portada-sitemap-canonical.log && grep -qE "[0-9]+ passed" /tmp/portada-sitemap-canonical.log'`. La suite PHP completa no se corre en el Xeon en este plan: la corre la CI del PR que abre el arquitecto.

Criterios: los dos sitemaps listan las cuatro páginas (más subencargados condicional en Laravel); robots y canonical fijados por test; ningún test cambió fuera del permiso.

## Tarea final

- `bash $S/verificar.sh portada-sitemap-canonical final 'tools/dev/test-aislado.sh portada-sitemap --pint && git diff --exit-code -- "*.php"'`
- `bash $S/verificar.sh portada-sitemap-canonical final 'red-team-fuzzer .'`
- `bash $S/verificar.sh portada-sitemap-canonical final 'universal-pattern-detector --with-semgrep .'`
- Al terminar: `git checkout -- resources/js/consola/types/typescript-transformer-manifest.json` si cambió. Nada de push.

## Fuera de alcance

- Retirar páginas, 301, `_redirects`, rutas Laravel: `portada-redirecciones-301`.
- Cambiar `robots.txt` del modo mock del Astro (sigue `Disallow: /`).
- Desplegar: el sitemap nuevo se publica con el release, no esta noche.
- Push, PR, merge (los hace el arquitecto).
- Migrar el generador propio a `spatie/laravel-sitemap` (Laravel) y `@astrojs/sitemap` (Astro), proyectos mantenidos por la comunidad: queda como nota para un plan futuro de SEO. Aquí no se justifica, porque solo se acortan dos listas del generador que ya existe (regla de César: no reinventar, pero tampoco migrar sin mejora).

PLAN_LISTO
