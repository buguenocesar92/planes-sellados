# Plan: el sitemap anuncia solo lo corporativo; robots y canonical quedan fijados por test

Sub-plan 3 de 4 del plan bloqueado `hefesto-portada-ingreso` (ronda 6). César aprobó partirlo (brief del 11-dic).
Orden: `portada-marca-textos` → `portada-astro-tesis` → **`portada-sitemap-canonical`** → `portada-redirecciones-301`.
Va ANTES de los 301 a propósito: sacar del sitemap las páginas comerciales no rompe nada (siguen respondiendo 200 hasta el sub-plan 4), y así el sub-plan de 301 no arrastra cambios de SEO.

- Repo `hefesto-portal` (Hefesto, personal). Worktree `~/ai-worktrees/hefesto-portal-ingreso`, rama `feature/hefesto-ingreso-sso`.
- Requisito de César (2026-12-10): «Actualizar sitemap, robots y canonical». hefesto-studio.cl queda con la portada (`/`, `/en`) y lo legal.

## Datos de cliente: no

## Docker permitido

Solo para `tools/dev/test-aislado.sh` (Pest en `docker run --rm` con base propia). Ningún otro uso de Docker; no se levantan ni reinician contenedores.

## Diagnóstico

1. Laravel: `app/Providers/AppServiceProvider.php:197-210` registra en `Sitemap::agregar` trece URLs, entre ellas `/plataforma`, `/estudio`, `/precios`, `/contacto`, `/en/platform`, `/en/studio`, `/en/pricing` y `/en/contact`. `:214-216` agrega `/legal/subencargados` solo si hay versión aprobada (se queda).
2. Astro: `frontend-astro/scripts/escribir-estaticos.mjs:93-111` (`PAGINAS`, «las dieciséis direcciones públicas») genera `dist/sitemap.xml`.
3. Robots: Laravel `BuscadoresController::robots` (`app/Http/Controllers/*/BuscadoresController.php:21-36`) ya escribe `Sitemap: <absoluta>/sitemap.xml` cuando `Indexacion::permitida`; Astro, `escribir-estaticos.mjs:89-91`, solo en modo live (`enVivo`). Hoy no hay test Laravel que asevere la línea `Sitemap:` junto con la lista nueva.
4. Canonical: Astro lo prueba `frontend-astro/tests/dist.test.ts:38-43` (absoluto, por ruta). Laravel: `tests/Feature/Sitio/DireccionCanonicaTest.php` (desde `app.url`).
5. Tests que fijan la lista vieja del sitemap:
   - `frontend-astro/tests/estaticos.test.ts:79-85` («el sitemap lista las dieciséis páginas públicas…»).
   - `frontend-astro/tests/paginas.test.ts:104-109` («el sitemap trae las páginas nuevas»: `/como-trabajamos`, `/preguntas`, `/en/how-we-work`, `/en/faq`).
   - `tests/Feature/Sitio/SitioStudioTest.php:253-261` («el sitemap anuncia también las páginas en inglés», asevera `/en/platform`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es acortar dos listas literales y fijarlas con tests; no hay variantes de comportamiento.

## Convenciones de verificación

- PHP: `tools/dev/test-aislado.sh portada-ingreso <rutas>`; todo comando PHP termina en `2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/pi.log && grep -qE "[0-9]+ passed" /tmp/pi.log`. Rojo PHP válido solo con `N failed`: `… 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ failed" /tmp/pi.log` con `--rojo`. Si el stack (`hefesto-portal-app-frankenphp`, `-mariadb`) no corre, no se levanta: `PENDIENTE: stack sin levantar` en `bloqueo.md`.
- Astro: `cd frontend-astro && npm ci` si falta `node_modules`; todo build es `PUBLIC_API_MODE=mock npm run build` antes de `vitest`.
- Commits con `git commit --only -- <rutas>`, en español, sin atribución a IA.

## Tarea 1: sitemap de cuatro páginas en Laravel y Astro, con robots y canonical fijados

Archivos:
- `app/Providers/AppServiceProvider.php:197-210`: el primer `Sitemap::agregar` queda con, en este orden:
  `new UrlDelSitemap('/legal/terminos', changefreq: 'monthly', priority: 0.3)`, `new UrlDelSitemap('/legal/privacidad', changefreq: 'monthly', priority: 0.3)` y `new UrlDelSitemap('/en', changefreq: 'weekly', priority: 0.7)`. La portada `/` ya la pone `Sitemap` como primera URL (comentario de `:194-195`; si no fuera así, se agrega `new UrlDelSitemap('/', changefreq: 'weekly', priority: 1.0)` al inicio). El bloque condicional de subencargados no cambia.
- `frontend-astro/scripts/escribir-estaticos.mjs:92-111`: `PAGINAS = ['/', '/en', '/legal/terminos', '/legal/privacidad']`, con el comentario «Las cuatro direcciones corporativas: …».
- Tests nuevos `tests/Feature/Sitio/SitemapCorporativoTest.php` y `frontend-astro/tests/sitemap-corporativo.test.ts`.

Permiso explícito sobre tests existentes (los únicos cambios permitidos):
- `frontend-astro/tests/estaticos.test.ts:79-85`: el título pasa a «el sitemap lista las cuatro páginas corporativas y ninguna otra» y la lista esperada a `['/', '/en', '/legal/privacidad', '/legal/terminos']`. El `it` de peso (`:87-99`) NO cambia aquí (las páginas siguen en el build).
- `frontend-astro/tests/paginas.test.ts:104-109`: pasa a «el sitemap no anuncia páginas comerciales» y asevera `not.toMatch` para `/como-trabajamos`, `/preguntas`, `/en/how-we-work` y `/en/faq`.
- `tests/Feature/Sitio/SitioStudioTest.php:253-261`: se queda la aserción de `/en`; la de `/en/platform` pasa a `->not->toContain('<loc>https://hefesto.ejemplo.cl/en/platform</loc>')`.
- Barrido obligatorio antes del verde: `git grep -nE "sitemap" -- tests frontend-astro/tests`. Cualquier otra aserción que exija una página comercial (`/plataforma`, `/estudio`, `/precios`, `/contacto`, `/como-trabajamos`, `/preguntas`, `/en/platform|studio|pricing|contact|how-we-work|faq`) DENTRO del sitemap se invierte a «no está»; nada más.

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

Ajuste permitido: si el canonical real tiene otra forma (comillas u orden de atributos), se ajusta SOLO la regex a la forma que fija `tests/Feature/Sitio/DireccionCanonicaTest.php`. Si `robots` con `Indexacion::permitida` necesita otra configuración, se copia la de `tests/Feature/Sitio/RobotsTest.php`.

Test (primero), `frontend-astro/tests/sitemap-corporativo.test.ts`:

```ts
import { readFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';
import { describe, expect, it } from 'vitest';

const DIST = fileURLToPath(new URL('../dist/', import.meta.url));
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
            const archivo = c === '/' ? 'index.html' : `${c.slice(1)}/index.html`;
            const html = readFileSync(`${DIST}${archivo}`, 'utf8');
            const canonical = /<link rel="canonical" href="([^"]+)"/.exec(html)?.[1] ?? '';
            expect(new URL(canonical).pathname.replace(/\/$/, '') || '/', c).toBe(c);
            expect(canonical, c).not.toMatch(/next-ia\.cl/u);
        }
    });
});
```

Si el build escribe las páginas como `ruta.html` en vez de `ruta/index.html`, se usa `archivoDe` de `tests/ayuda-dist.ts` en lugar de armar la ruta; las aserciones no cambian.

Verificación:
- Rojo PHP: `bash $S/verificar.sh portada-sitemap-canonical 1 --rojo 'tools/dev/test-aislado.sh portada-ingreso tests/Feature/Sitio/SitemapCorporativoTest.php 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ failed" /tmp/pi.log'`
- Rojo Astro: `bash $S/verificar.sh portada-sitemap-canonical 1 --rojo 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx vitest run tests/sitemap-corporativo.test.ts'`
- Verde Astro: `bash $S/verificar.sh portada-sitemap-canonical 1 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx vitest run && npm run check'`
- Verde PHP (suite completa): `bash $S/verificar.sh portada-sitemap-canonical 1 'tools/dev/test-aislado.sh portada-ingreso 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/pi.log && grep -qE "[0-9]+ passed" /tmp/pi.log'`

Criterios: los dos sitemaps listan las cuatro páginas (más subencargados condicional en Laravel); robots y canonical fijados por test; ningún test cambió fuera del permiso.

## Tarea final

- `bash $S/verificar.sh portada-sitemap-canonical final 'tools/dev/test-aislado.sh portada-ingreso --pint && git diff --exit-code -- "*.php"'`
- `bash $S/verificar.sh portada-sitemap-canonical final 'red-team-fuzzer .'`
- `bash $S/verificar.sh portada-sitemap-canonical final 'universal-pattern-detector --with-semgrep .'`
- Al terminar: `git checkout -- resources/js/consola/types/typescript-transformer-manifest.json` si cambió. Nada de push.

## Fuera de alcance

- Retirar páginas, 301, `_redirects`, rutas Laravel: `portada-redirecciones-301`.
- Cambiar `robots.txt` del modo mock del Astro (sigue `Disallow: /`).
- Desplegar: el sitemap nuevo se publica con el release, no esta noche.
- Push, PR, merge (los hace el arquitecto).

PLAN_LISTO
