# Plan: la marca del sitio pasa de «Hefesto Studio» a «Hefesto» (textos del pie, meta y navegación)

Sub-plan 1 de 4 del plan bloqueado `hefesto-portada-ingreso` (ronda 6). César aprobó partirlo (brief del 11-dic).
Orden de construcción: `portada-marca-textos` → `portada-astro-tesis` → `portada-sitemap-canonical` → `portada-redirecciones-301`.
Recoge las correcciones 1 y 11 de la ronda 6 (`hefesto-portada-ingreso/objeciones-ronda6.md`).

- Repo `hefesto-portal` (Hefesto, personal). Worktree `~/ai-worktrees/hefesto-portal-ingreso`, rama `feature/hefesto-ingreso-sso`, al día con `origin/develop` (5416818).
- Requisito de César (2026-12-10): hefesto-studio.cl presenta a la empresa como «Hefesto»; «Next-IA» es su marca comercial.

## Datos de cliente: no

## Docker permitido

Solo para `tools/dev/test-aislado.sh` (Pest en `docker run --rm` con base propia; CLAUDE.md del repo). Ningún otro uso de Docker. No se levantan ni se reinician contenedores.

## Diagnóstico

1. `lang/es/sitio.php:18` `meta.nombre` = «Hefesto Studio»; `:20` `meta.titulo_portada`; `:21` `meta.descripcion` (comercial: «Conoce Hefesto Plataforma y Hefesto Estudio»); `:30` `nav.inicio_marca` = «Hefesto Studio, inicio»; `:450` `pie.derechos` = «© :anio Hefesto Studio». Lo mismo en `lang/en/sitio.php:18,20,21,30,450`.
2. `meta`, `nav` y `pie` viajan a la base (`SiteContentSeeder::PAGINA_POR_SECCION`, `database/seeders/SiteContentSeeder.php:27-32`) y a los fixtures del Astro (`frontend-astro/scripts/generar-fixtures.php:30-37`, página `comun`).
3. `SiteContentSeeder.php:85-89` solo crea filas que faltan: no actualiza textos ya sembrados. Por eso hace falta una migración de datos (tabla de `App\Models\SiteContent`: `content_key`, `locale`, `body`).
4. La marca escrita a mano: `frontend-astro/src/components/Cabecera.astro:52` y `Pie.astro:32` («hefesto studio»).
5. `meta.nombre` lo usa `Seo.astro` en `<title>`, `og:site_name` y JSON-LD; `nav.inicio_marca` es el `aria-label` del logo (`Cabecera.astro:47`, `Pie.astro:27`).
6. En Blade, `config('sitio.nombre')` sale de `.env` (`config/sitio.php:16`): fuera de este plan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son cinco textos, una migración de datos condicional y dos literales en componentes; no hay variantes de comportamiento ni acoplamiento que desarmar.

## Convenciones de verificación

- PHP: `tools/dev/test-aislado.sh portada-ingreso <rutas>`. Requiere `hefesto-portal-app-frankenphp` y `hefesto-portal-app-mariadb` corriendo (hoy corren). Si no corren, el constructor NO los levanta: anota `PENDIENTE: stack sin levantar` en `bloqueo.md`. Eso es pendiente, nunca verde.
- Todo comando PHP termina en `2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/pi.log && grep -qE "[0-9]+ passed" /tmp/pi.log`. Un rojo PHP solo vale con `N failed`: `… 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ failed" /tmp/pi.log` con `--rojo`.
- Astro: dependencias con `cd frontend-astro && npm ci` (una vez). Todo build es `PUBLIC_API_MODE=mock npm run build`, antes de cualquier `vitest` que lea `dist/`.
- Formato PHP: `tools/dev/test-aislado.sh portada-ingreso --pint` y después `git diff --exit-code -- '*.php'`.
- Tras la última suite PHP: `git checkout -- resources/js/consola/types/typescript-transformer-manifest.json` si cambió.
- Commits: `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: cinco claves de marca, su migración de datos y los literales de Cabecera y Pie

Archivos:
- `lang/es/sitio.php` y `lang/en/sitio.php`: solo las cinco claves de abajo.
- Nuevo `database/migrations/2026_12_11_000100_actualizar_marca_de_textos_del_sitio.php`.
- `frontend-astro/src/components/Cabecera.astro:52` y `Pie.astro:32`: el texto visible de la marca pasa a «Hefesto».
- `frontend-astro/src/fixtures/contenido-{es,en}.json`: regenerados con `php frontend-astro/scripts/generar-fixtures.php`, nunca a mano.
- Tests nuevos `frontend-astro/tests/marca.test.ts` y `tests/Feature/Sitio/MarcaDeLosTextosDelSitioTest.php`.

Claves que cambian (literales):

| Clave | es | en |
|---|---|---|
| `meta.nombre` | `Hefesto` | `Hefesto` |
| `meta.titulo_portada` | `La empresa detrás de Next-IA.` | `The company behind Next-IA.` |
| `meta.descripcion` | `Hefesto es la empresa de software detrás de Next-IA: un motor propio, seguridad y gobernanza en cada cambio.` | `Hefesto is the software company behind Next-IA: its own engine, with security and governance in every change.` |
| `nav.inicio_marca` | `Hefesto, inicio` | `Hefesto, home` |
| `pie.derechos` | `© :anio Hefesto` | `© :anio Hefesto` |

Migración de datos:
- Para cada una de las cinco claves, en `es` y `en`: `UPDATE site_contents SET body = <nuevo> WHERE content_key = ? AND locale = ? AND body = <viejo>`.
- `<viejo>` es el valor literal de `git show origin/develop:lang/{es,en}/sitio.php` para esa clave (no se reescribe de memoria). Una fila editada en el panel no se pisa.
- Los valores van escritos en la migración (no se leen de `lang/` en tiempo de ejecución: la migración debe dar el mismo resultado mañana).
- `down()` no hace nada.

Permiso explícito sobre tests existentes (los únicos cambios permitidos):
- Solo los literales que fallan por estas cinco claves o por la marca de Cabecera/Pie: «Hefesto Studio» → «Hefesto», y el valor viejo de `meta.titulo_portada`, `meta.descripcion`, `nav.inicio_marca` o `pie.derechos` → el nuevo.
- Archivos donde se permite: `tests/Feature/**` (incluido `tests/Feature/Landing/LandingTest.php`), `frontend-astro/tests/*`, `frontend-astro/e2e/*`, `e2e/tests/sitio.spec.ts` y `e2e/tests/asistente.spec.ts`. Los comentarios que dicen «diseño Hefesto Studio» no se tocan.
- Otros textos que nombran «Hefesto Studio» (`estudio.cuerpo`, `pie.persona`, FAQ, `paginas.*`) NO cambian aquí: los retira `portada-redirecciones-301`. Un test que los asevera sigue igual.

Test (primero), `frontend-astro/tests/marca.test.ts`:

```ts
import { readFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';
import { describe, expect, it } from 'vitest';

const SITIO = fileURLToPath(new URL('../', import.meta.url));
const claves = (idioma: 'es' | 'en'): Map<string, string> =>
    new Map(
        (JSON.parse(readFileSync(`${SITIO}src/fixtures/contenido-${idioma}.json`, 'utf8')) as {
            data: { attributes: { clave: string; texto: string } }[];
        }).data.map((f) => [f.attributes.clave, f.attributes.texto]),
    );

describe('marca del sitio', () => {
    for (const idioma of ['es', 'en'] as const) {
        it(`meta, navegación y pie dicen Hefesto (${idioma})`, () => {
            const m = claves(idioma);
            expect(m.get('meta.nombre')).toBe('Hefesto');
            expect(m.get('nav.inicio_marca')).toMatch(/^Hefesto, /u);
            expect(m.get('pie.derechos')).toBe('© :anio Hefesto');
            expect(m.get('meta.descripcion')).not.toMatch(/Studio|Plataforma|Platform|Estudio|precio|price/iu);
            expect(m.get('meta.titulo_portada')).toMatch(/Next-IA\.$/u);
        });
    }

    it('la cabecera y el pie escriben la marca Hefesto, no hefesto studio', () => {
        for (const c of ['Cabecera', 'Pie']) {
            const fuente = readFileSync(`${SITIO}src/components/${c}.astro`, 'utf8');
            expect(fuente, c).not.toMatch(/hefesto studio/iu);
            expect(fuente, c).toMatch(/>\s*Hefesto\s*</u);
        }
    });

    it('el título y og:site_name del build usan la marca nueva', () => {
        const html = readFileSync(`${SITIO}dist/index.html`, 'utf8');
        expect(html).toMatch(/<meta[^>]+property="og:site_name"[^>]+content="Hefesto"/u);
        expect(html).not.toMatch(/<title>[^<]*Hefesto Studio/u);
    });
});
```

Si la forma real de `og:site_name` en `Seo.astro` tiene otro orden de atributos, se ajusta SOLO esa regex, conservando `content="Hefesto"`.

Test (primero), `tests/Feature/Sitio/MarcaDeLosTextosDelSitioTest.php`:

```php
<?php

use App\Models\SiteContent;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('la migración actualiza las cinco claves de marca en los dos idiomas y respeta lo editado en el panel', function () {
    // Valores viejos: literales de origin/develop (lang/{es,en}/sitio.php). Sin funciones globales (tests/Pest.php).
    $viejo = [
        'es' => [
            'meta.nombre' => 'Hefesto Studio',
            'meta.titulo_portada' => '<copiar de origin/develop:lang/es/sitio.php>',
            'meta.descripcion' => '<copiar de origin/develop:lang/es/sitio.php>',
            'nav.inicio_marca' => 'Hefesto Studio, inicio',
            'pie.derechos' => '© :anio Hefesto Studio',
        ],
        'en' => [
            'meta.nombre' => 'Hefesto Studio',
            'meta.titulo_portada' => '<copiar de origin/develop:lang/en/sitio.php>',
            'meta.descripcion' => '<copiar de origin/develop:lang/en/sitio.php>',
            'nav.inicio_marca' => 'Hefesto Studio, home',
            'pie.derechos' => '© :anio Hefesto Studio',
        ],
    ];
    $nuevo = [
        'es' => [
            'meta.nombre' => 'Hefesto',
            'meta.titulo_portada' => 'La empresa detrás de Next-IA.',
            'meta.descripcion' => 'Hefesto es la empresa de software detrás de Next-IA: un motor propio, seguridad y gobernanza en cada cambio.',
            'nav.inicio_marca' => 'Hefesto, inicio',
            'pie.derechos' => '© :anio Hefesto',
        ],
        'en' => [
            'meta.nombre' => 'Hefesto',
            'meta.titulo_portada' => 'The company behind Next-IA.',
            'meta.descripcion' => 'Hefesto is the software company behind Next-IA: its own engine, with security and governance in every change.',
            'nav.inicio_marca' => 'Hefesto, home',
            'pie.derechos' => '© :anio Hefesto',
        ],
    ];
    $pos = 1;
    foreach ($viejo as $idioma => $filas) {
        foreach ($filas as $clave => $body) {
            SiteContent::query()->create(['content_key' => $clave, 'locale' => $idioma, 'page' => 'comun', 'position' => $pos++, 'is_published' => true, 'body' => $body]);
        }
    }
    SiteContent::query()->where(['content_key' => 'meta.descripcion', 'locale' => 'en'])->update(['body' => 'Edited by hand in the panel.']);

    (require database_path('migrations/2026_12_11_000100_actualizar_marca_de_textos_del_sitio.php'))->up();

    foreach ($nuevo as $idioma => $filas) {
        foreach ($filas as $clave => $body) {
            $esperado = ($idioma === 'en' && $clave === 'meta.descripcion') ? 'Edited by hand in the panel.' : $body;
            expect(SiteContent::query()->where(['content_key' => $clave, 'locale' => $idioma])->value('body'))->toBe($esperado, "$idioma $clave");
        }
    }
});

it('los textos del sitio ya traen la marca nueva', function () {
    expect(__('sitio.meta.nombre', [], 'es'))->toBe('Hefesto')
        ->and(__('sitio.pie.derechos', ['anio' => 2026], 'en'))->toBe('© 2026 Hefesto')
        ->and(__('sitio.nav.inicio_marca', [], 'en'))->toBe('Hefesto, home');
});
```

Los `<copiar de …>` se reemplazan por el literal exacto de `origin/develop` antes del rojo; no se deja ningún marcador. Si el modelo exige otras columnas, se ajusta SOLO el `create`.

Verificación:
- Rojo Astro: `bash $S/verificar.sh portada-marca-textos 1 --rojo 'cd frontend-astro && npx vitest run tests/marca.test.ts'`
- Rojo PHP: `bash $S/verificar.sh portada-marca-textos 1 --rojo 'tools/dev/test-aislado.sh portada-ingreso tests/Feature/Sitio/MarcaDeLosTextosDelSitioTest.php 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ failed" /tmp/pi.log'`
- Verde Astro (suite completa): `bash $S/verificar.sh portada-marca-textos 1 'php frontend-astro/scripts/generar-fixtures.php && cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx vitest run && npm run check'`
- Verde PHP (suite completa): `bash $S/verificar.sh portada-marca-textos 1 'tools/dev/test-aislado.sh portada-ingreso 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/pi.log && grep -qE "[0-9]+ passed" /tmp/pi.log'`
- e2e Astro: `bash $S/verificar.sh portada-marca-textos 1 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx playwright test e2e/sitio.e2e.ts'`

Criterios de aceptación: las cinco claves con los valores de la tabla en los dos idiomas; la migración no pisa filas editadas; ningún test cambió fuera del permiso; suites Astro y PHP completas en verde. Los e2e Blade (`e2e/tests/*`) no se pueden correr desde el worktree (el stack monta el checkout principal): si se tocaron, anotar `PENDIENTE: e2e Blade en CI tras publicar` en `bloqueo.md`.

## Tarea final

- `bash $S/verificar.sh portada-marca-textos final 'tools/dev/test-aislado.sh portada-ingreso --pint && git diff --exit-code -- "*.php"'`
- `bash $S/verificar.sh portada-marca-textos final 'red-team-fuzzer .'`
- `bash $S/verificar.sh portada-marca-textos final 'universal-pattern-detector --with-semgrep .'`
- Nada de push.

## Fuera de alcance

- Portada nueva, sección `corporativo.*`, animación: `portada-astro-tesis`.
- Sitemap, robots y canonical: `portada-sitemap-canonical`.
- 301, retirar páginas comerciales, `LandingTest` por rutas retiradas, `sitio.spec.ts` por contenido de `/`, `asistente.spec.ts` por `/asistente`: `portada-redirecciones-301`.
- Pantallas de ingreso, MFA en tuteo, página 429 (Tareas 5 y 6 del plan original): sub-plan aparte, no esta noche.
- `config('sitio.nombre')` y el `.env` de producción (lo confirma César antes del release).
- Push, PR, merge y despliegue (los hace el arquitecto).

PLAN_LISTO
