# Plan: hefesto-studio.cl queda con la tesis tecnológica y el ingreso; lo comercial se va con 301

> **ESTADO: BLOQUEADO (ronda 6, 10-dic).** La ronda 6 (opus) dejó objeciones mayores: `pie.derechos` choca con el test de la Tarea 2, y `tests/Feature/Landing/LandingTest.php` y los e2e Blade (`sitio.spec.ts`, `asistente.spec.ts`) quedan en rojo sin autorización para tocarlos. Se aplicaron en
> `## Correcciones de la ronda 6`, que PREVALECE sobre cualquier texto anterior del plan. No hay ronda 7: no se
> sella ni se construye hasta que César decida. Crítica: `objeciones-ronda6.md`.

- Repo: `hefesto-portal` (Hefesto, personal). Worktree `~/ai-worktrees/hefesto-portal-ingreso`, rama `feature/hefesto-ingreso-sso`, desde `origin/develop` @ a65ab18.
- Requisitos de César (2026-12-10, obligatorios):
  - hefesto-studio.cl SOLO explica la tesis tecnológica (de qué se trata Hefesto, motor, seguridad, gobernanza, ecosistema) y da el ingreso.
  - PROHIBIDO en hefesto-studio.cl: precios, catálogo y formularios de cotización.
  - Herramientas e IA van a Next-IA (`next-ia.cl`); webs, MVPs y estudio, a Next-IA Sitios (`sitios.next-ia.cl`).
  - Matriz 301 de una fila por ruta, con y sin `/` final, conservando la query y nunca en bloque a `/`.
  - Actualizar sitemap, robots y canonical.
- Matriz: `docs/matriz-ecosistema-hefesto.md` (este worktree). Fuente ejecutable: `resources/redirecciones-comerciales.json` (Tarea 4).
- Spec: `~/ai-worktrees/hefesto-express/docs/superpowers/specs/2026-12-10-hefesto-sso-fundadores-design.md` §1-§2 y §7.
- Regla del 15-nov: sitio público en Astro (`frontend-astro/`); ingreso en Laravel (Blade).
- Restricción del repo (CLAUDE.md): la animación usa **Motion** (`motion` ^13). GSAP, anime.js y AOS están prohibidos. three.js ya se usa (`resources/js/sitio/forja.js`).

## Datos de cliente: no

## Docker permitido

Solo para `tools/dev/test-aislado.sh` (Pest en `docker run --rm` con base propia; CLAUDE.md del repo, línea 321). Ningún otro uso de Docker.

## Diagnóstico

1. Portada Astro que vende «Hefesto Studio»:
   - `frontend-astro/src/pages/index.astro:28-31` compone Hero, Estudio, Proyectos y Contacto.
   - Blade: doce bloques comerciales en `resources/views/sitio/portada.blade.php:8-20`.
   - La marca escrita es «hefesto studio» (`frontend-astro/src/components/Cabecera.astro:52`, `Pie.astro:32`).
2. Los textos salen de `lang/{es,en}/sitio.php` (`hero` en `lang/es/sitio.php:50`). Pasan a la base por `SiteContentSeeder::PAGINA_POR_SECCION` (`database/seeders/SiteContentSeeder.php:27-32`) y a los fixtures del Astro por `frontend-astro/scripts/generar-fixtures.php:31-37`. Una sección nueva va en los tres lugares.
3. CSP del Astro: sin `style=""` ni JS en línea (`astro.config.mjs`, `inlineStylesheets: 'never'`). `e2e/sitio.e2e.ts:7-27` aplica la CSP real de `dist/_headers`.
4. Forja three.js en Laravel:
   - Archivos: `resources/js/sitio/forja.js`, `logo-contornos.js` y `guardas.js`.
   - Su contrato de movimiento es `resources/js/sitio.js:23-53`: `movimiento.pausado`/`alCambiar`; el botón `[data-movimiento]` nace `hidden`; `data-texto-pausar`/`data-texto-activar`; `body.movimiento-pausado`.
   - La imagen de respaldo usa la clase `scene-fallback`.
   - El Astro no la trae (`Hero.astro:9-11`) ni tiene `motion` ni `three` en su `package.json`.
5. «Ingresar» en el Astro:
   - El Astro se publica en Cloudflare Pages (`docs/API-PUBLICA.md:3`) y `/ingresar` vive en Laravel.
   - La cabecera arma `${portal}/ingresar` con `portal = PUBLIC_APP_URL || PUBLIC_SITE_URL` (`Cabecera.astro:25,61,100`).
6. Rutas comerciales:
   - Astro: `src/lib/rutas.ts` (`RUTAS`) y `src/pages/`.
   - Blade: `routes/sitio.php:42-44` y `:61-63`. Van por nombre `sitio.plataforma|estudio|precios`, que resuelve `app/Support/Sitio/Idioma.php:29,44-54` y usan `resources/views/components/sitio/cabecera.blade.php:23-27,62,71` y `resources/views/sitio/partials/hero.blade.php:23`.
   - Contacto Blade: `routes/web.php:202-214` (GET y POST, nombres `sitio.contacto*` y `sitio.en.contacto*`).
   - Página del asistente: `routes/web.php:170-178`, dentro del grupo `feature:asistente-ia`.
7. Sitemap y robots:
   - Astro: `frontend-astro/scripts/escribir-estaticos.mjs:93-111` (`PAGINAS`, dieciséis).
   - Laravel: `app/Providers/AppServiceProvider.php:197-210` (`Sitemap::agregar`).
   - `BuscadoresController::sitemap` responde 404 sin `Indexacion::permitida` (ver `tests/Feature/Sitio/SitemapTest.php:16-20`).
8. Tests que fijan lo que cambia:
   - `frontend-astro/tests/dist.test.ts:9-29` (`RUTAS_ESPERADAS`).
   - `dist.test.ts:122-172`: secciones, h1 «Forjamos tu», «sin canvas» y enlace a `/contacto`.
   - `estaticos.test.ts:79-99`: dieciséis URLs y ≥ 16 HTML.
   - Otros archivos Astro: `paginas.test.ts`, `rutas.test.ts`, `planes.test.ts`, `contacto.test.ts`, `formulario.test.tsx` y `e2e/rutas.ts`.
   - Laravel: `tests/Feature/Sitio/*` y `tests/Feature/Contacto/*`.
9. Ingreso Blade:
   - `resources/views/components/cuenta/layout.blade.php:6-32` usa la cabecera del sitio y no tiene panel de marca.
   - Los textos genéricos se quedan: «Correo o contraseña incorrectos.» (`app/Http/Controllers/Cuenta/IngresoController.php:63`) y «Demasiados intentos. Espera un minuto y vuelve a intentarlo.» (:58).
10. MFA con voseo: `resources/views/livewire/verificar-mfa.blade.php:30` («Revisá… pedí») y `app/Livewire/VerificarMfa.php:200` («Esperá»). No existe `resources/views/errors/429.blade.php`.
11. Legal:
    - `resources/legal/borradores/subencargados.md:16-18` lista a Cloudflare (DNS/proxy, R2 y Turnstile), pero en borrador: razón social, país y DPA siguen «por confirmar».
    - Los textos de la portada no pueden prometer más que la política aprobada.
12. Verificación PHP:
    - En un worktree sin `.env`, Pest sale 0 con warnings, y `RefreshDatabase` en sqlite falla.
    - La vía es `tools/dev/test-aislado.sh <nombre> [args]`. Deduce la imagen de `<prefijo>-app-frankenphp` y necesita `<prefijo>-app-mariadb` corriendo (`tools/dev/test-aislado.sh:84-94`); si no corren, sale 1 con «No pude deducir la imagen…» o «No corre …».
13. La marca vieja también vive fuera de `corporativo`: `meta.nombre` = «Hefesto Studio» (`lang/es/sitio.php:18`, usado por `Seo.astro` en `<title>`, `og:site_name` y JSON-LD), `meta.descripcion` (:21, comercial) y `nav.inicio_marca` = «Hefesto Studio, inicio» (:30, `aria-label` del logo en `Cabecera.astro:47` y `Pie.astro:27`). En Blade, `config('sitio.nombre')` (`cuenta/layout.blade.php:14`) sale de `env('SITIO_NOMBRE') ?: env('APP_NAME', 'Sistema')` (`config/sitio.php:16`): depende del `.env` de producción, que este plan no toca.
14. Tests que fijan lo retirado y no son de 301:
    - `frontend-astro/tests/dist.test.ts:224-227` («la navegación marca la página actual», sobre `/precios`).
    - `frontend-astro/e2e/sitio.e2e.ts`: `:80-96` (cuenta 7 enlaces), `:98-130` (usan `/precios`), `:132-140` (`/plataforma`), `:142-158` (pestañas), `:160-171` (sin JS en `/plataforma`, `/preguntas`, `/contacto`), `:193-218` (formulario de contacto). Los títulos de `:37` son `${pantalla.ruta} en ${tema}: …`. `astro preview` no aplica `_redirects`, así que en e2e una ruta retirada no se puede probar como 301.
    - `tests/Feature/Contacto/CupoDeContactoTest.php:86-123` hace `post('/contacto')` (formulario web); el limitador `contacto` (`AppServiceProvider.php:514`) también lo usa la API (`routes/api-publica.php:31`), que se queda.
    - `tests/Feature/Contacto/BordeDeLosCamposTest.php:11-25` lee `views/contacto/formulario.blade.php`.
    - `tests/Feature/Sitio/{PortadaTest,SitioStudioTest,SitioRedisenoTest,CacheDeLaPortadaTest,PaletaHefestoStudioTest}.php` aseveran secciones de `/`, que NO es una página retirada.
15. Blade comercial: vistas `resources/views/sitio/{plataforma,estudio,precios,asistente}.blade.php`, partials de `resources/views/sitio/partials/` (hero, platform, studio, plans, contact, faq, projects, process, products, path, experience, integrations y otros) y controladores `app/Http/Controllers/Sitio/{Plataforma,Estudio,Precios}Controller.php` y `app/Http/Controllers/Asistente/PaginaDelAsistenteController.php`.
17. `SiteContentSeeder.php:85-89` solo crea filas que faltan (`firstOrNew` + `continue` si existe): no actualiza textos ya sembrados. Tabla del modelo `SiteContent` (`content_key`, `locale`, `body`).
18. `tests/Feature/Asistente/WidgetDelFaqTest.php` asevera `/asistente` (404 en `:37`, 503 en `:44`, 200 en `:62` y `:76`), la tarjeta del asistente en `/` (`:50-53`) y `from('/asistente')` (`:117`, `:140`). `ConsultaFaqController.php:36` renderiza `sitio.asistente`.
19. `Cabecera.astro:92` y `:101` tienen el CTA «Conversemos» a `ruta('estudio')`; el menú móvil está en `:94-108`. `Pie.astro:34-51` pinta `pie.ley`, `pie.persona`, `pie.servicios`, `pie.derechos` y `pie.lema`. `dist.test.ts:83` busca claves crudas solo en `(?:hero|nav|pie|planes|paginas|consulta|meta)`. `dist.test.ts:154-157` usa `seccion(es, 'proyectos')`; `:193-214` prueba páginas interiores.
20. `forja.js:214,328` escuchan `hefesto:tema` en `window`; el portal lo emite en `window` (`resources/js/sitio.js:84`).
16. En modo `live` el Astro lee los textos de `/api/v1/publico` (la base que llena `SiteContentSeeder`). `frontend-astro/src/scripts/sitio.ts:30-50` (`aplicarTema`) no emite `hefesto:tema`, que `forja.js` escucha para cambiar de color.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son vistas, textos, un mapa de redirecciones validado por una función pura y un módulo de animación portado; no hay tres variantes de un mismo comportamiento ni un acoplamiento probado.

## Convenciones de verificación (todas las tareas)

- PHP:
  - Se corre con `tools/dev/test-aislado.sh portada-ingreso <rutas de test>`.
  - Requisito: el stack del checkout principal corriendo (`<prefijo>-app-frankenphp` y `<prefijo>-app-mariadb`). Antes de la primera verificación PHP se comprueba con `docker inspect`. Si no corre, el constructor NO levanta contenedores: puede fijar `TEST_AISLADO_IMAGEN` a la imagen de `docker-compose.yml` si ya existe localmente; si tampoco, anota `PENDIENTE: stack sin levantar` en `bloqueo.md`, sigue con las verificaciones Astro y lo informa. Eso es pendiente, nunca verde.
  - La salida no puede traer `failed` ni `warning`. Cada comando PHP termina en `2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/pi.log && grep -qE "[0-9]+ passed" /tmp/pi.log`.
  - Después de la última suite, `git checkout -- resources/js/consola/types/typescript-transformer-manifest.json` si cambió.
- Astro:
  - Todo build es `PUBLIC_API_MODE=mock npm run build`, antes de cualquier `vitest` que lea `dist/`.
  - Playwright corre en local. Si no hay navegador, anotar `PENDIENTE: e2e sin navegador` en `bloqueo.md`: es pendiente, no verde.
  - El `--grep` de Playwright se compara con el título completo (proyecto, archivo y título), así que nunca se ancla con `^`. Un comando de Playwright que imprime «No tests found» es rojo.
- **Rojo PHP:** un comando `--rojo` de PHP solo vale si el rojo viene de tests que fallan, no de un stack caído. Forma única: `tools/dev/test-aislado.sh portada-ingreso <tests> 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ failed" /tmp/pi.log` (sale 1 solo si hay `N failed`; con `--rojo`, eso es el rojo válido).
- Formato PHP: `vendor/bin/pint --format agent` sobre los PHP cambiados respecto de `origin/develop`, seguido de `git diff --exit-code -- '*.php'` (la regla del repo prohíbe `pint --test`). PHPStan nivel 8 corre en GitHub con `ci-github.sh` cuando el coordinador publique; no va en la verificación local.
- Tests existentes:
  - Se cambian SOLO las aserciones listadas en cada tarea, al valor indicado.
  - Un test de una página retirada se convierte en test de su 301 (Tarea 4), no se borra.
  - Solo se borran los archivos de test que la tarea nombra.

## Tarea 1: textos de la portada corporativa en la fuente única

Archivos:
- `lang/es/sitio.php` y `lang/en/sitio.php`: sección nueva `corporativo`.
- `database/seeders/SiteContentSeeder.php` y `frontend-astro/scripts/generar-fixtures.php`: agregar `'corporativo' => 'portada'` en los dos `PAGINA_POR_SECCION`.
- `frontend-astro/src/fixtures/contenido-{es,en}.json`: regenerados con `php frontend-astro/scripts/generar-fixtures.php`, nunca a mano.
- Test nuevo `frontend-astro/tests/corporativo-contenido.test.ts`.

Textos en español, literales. Todas las claves llevan el prefijo `corporativo.`:

- Portada y navegación:
  - `titulo`: «La empresa detrás de Next-IA.»
  - `bajada`: «Hefesto es la empresa de software que construye y opera Next-IA: herramientas para operar una PyME y webs listas en poco tiempo. Una sola cuenta y servidores que administramos.»
  - `cta_lineas`: «Conocer el ecosistema»
  - `ingresar`: «Ingresar»
  - `nav_que_es`: «De qué se trata»
  - `nav_ecosistema`: «Ecosistema»
  - `nav_confianza`: «Confianza»
- Qué es Hefesto:
  - `que_es_titulo`: «De qué se trata Hefesto»
  - `que_es_texto`: «Escribimos el código de Next-IA, lo revisamos antes de publicarlo y lo operamos en servidores que administramos. No revendemos plataformas ajenas: lo que ofrecemos lo podemos auditar y responder por él.»
  - `vision_texto`: «Que una PyME tenga software tan cuidado como el de una gran empresa, sin quedar atada a herramientas que no puede revisar.»
  - `vision_etiqueta`: «Nuestra visión»
- Tesis:
  - `tesis_motor_titulo`: «Motor». `tesis_motor_texto`: «Una sola base de código, probada en cada cambio, de la que nacen las herramientas y los sitios.»
  - `tesis_seguridad_titulo`: «Seguridad». `tesis_seguridad_texto`: «Segundo factor, sesiones acotadas y revisión de cada cambio antes de publicarlo.»
  - `tesis_gobernanza_titulo`: «Gobernanza». `tesis_gobernanza_texto`: «La IA propone y una persona aprueba. Cada acción queda registrada.»
  - `tesis_ecosistema_titulo`: «Ecosistema». `tesis_ecosistema_texto`: «Next-IA y Next-IA Sitios corren sobre el mismo motor, con una sola cuenta.»
- Ecosistema:
  - `lineas_titulo`: «El ecosistema»
  - `lineas_texto`: «Next-IA es la marca, en dos líneas. Las dos funcionan con Hefesto por debajo.»
  - `nextia_texto`: «Herramientas de IA, agentes y automatización para operar una PyME.»
  - `nextia_enlace`: «Ir a next-ia.cl»
  - `sitios_nombre`: «Next-IA Sitios»
  - `sitios_texto`: «Desarrollo web, MVPs y landings, con el mismo cuidado técnico que las herramientas.»
  - `sitios_enlace`: «Ir a sitios.next-ia.cl»
  - `sitios_pendiente`: «Video o captura de Next-IA Sitios, pendiente»
- Confianza:
  - `confianza_titulo`: «Infraestructura y confianza»
  - `confianza_texto`: «Así viaja una visita hasta tus datos, en Next-IA y en Next-IA Sitios.»
  - `paso_navegador_titulo`: «Tu navegador». `paso_navegador_texto`: «Conexión cifrada.»
  - `paso_cloudflare_titulo`: «Cloudflare». `paso_cloudflare_texto`: «DNS, certificados y filtro de ataques. Los formularios usan Turnstile, sin imágenes que resolver.»
  - `paso_islas_titulo`: «Islas propias». `paso_islas_texto`: «Cada sistema corre aislado en servidores que administramos.»
  - `paso_datos_titulo`: «Tus datos». `paso_datos_texto`: «Pedimos lo mínimo necesario y para una finalidad declarada. El detalle está en nuestra política de privacidad.»
  - `privacidad_texto`: «Política de privacidad»
- Pie y animación:
  - `pie`: «Hefesto. Software con oficio. Next-IA es una marca de Hefesto.»
  - `pausar`: «Pausar animaciones»
  - `reanudar`: «Reanudar animaciones»
  - `forja_alt`: «Logo de Hefesto: el herrero con su martillo, forjado en metal»

Claves existentes que cambian (es; en en paralelo):
- `meta.nombre`: «Hefesto» (en: «Hefesto»).
- `meta.titulo_portada`: «La empresa detrás de Next-IA.» (en: «The company behind Next-IA.»).
- `meta.descripcion`: «Hefesto es la empresa de software detrás de Next-IA: un motor propio, seguridad y gobernanza en cada cambio.» (en: «Hefesto is the software company behind Next-IA: its own engine, with security and governance in every change.»).
- `nav.inicio_marca`: «Hefesto, inicio» (en: «Hefesto, home»).
- Como el seeder no actualiza filas existentes, la Tarea 1 agrega la migración de datos `database/migrations/2026_12_11_000100_actualizar_marca_de_textos_del_sitio.php`: para `meta.nombre`, `meta.titulo_portada`, `meta.descripcion` y `nav.inicio_marca`, en `es` y `en`, actualiza `site_contents.body` al valor nuevo SOLO si `body` sigue siendo el valor viejo literal de `lang/{es,en}/sitio.php` en `origin/develop` (una edición hecha en el panel no se pisa). `down()` no hace nada. Su test va completo más abajo.
- En esta tarea ya se permite cambiar, en `tests/Feature/Sitio/*` y en `frontend-astro/tests/*`, los literales «Hefesto Studio» → «Hefesto» y los de `meta.descripcion`/`meta.titulo_portada` viejos por los nuevos; ninguna otra aserción.

Reglas de los textos:
- No se promete nada que la política de privacidad no diga: ningún «según la Ley 21.719» ni lista de derechos. La mención legal la valida César (D7 de la spec).
- En inglés van las mismas claves traducidas, sin primera persona singular (`tests/voz.test.ts`).
- «Next-IA», «Next-IA Sitios», «Hefesto», «Cloudflare» y «Turnstile» no se traducen.
- `paso_datos_texto` en inglés: «We ask for the minimum needed, for a stated purpose. The details are in our privacy policy.»
- Ningún texto `corporativo.*` habla de precios, planes, catálogo ni cotización.

Test (primero), `frontend-astro/tests/corporativo-contenido.test.ts`:

```ts
import { readFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';
import { describe, expect, it } from 'vitest';

const SITIO = fileURLToPath(new URL('../', import.meta.url));
const claves = (idioma: 'es' | 'en'): Map<string, { texto: string; pagina: string }> =>
    new Map(
        (JSON.parse(readFileSync(`${SITIO}src/fixtures/contenido-${idioma}.json`, 'utf8')) as {
            data: { attributes: { clave: string; texto: string; pagina: string } }[];
        }).data.map((f) => [f.attributes.clave, { texto: f.attributes.texto, pagina: f.attributes.pagina }]),
    );

const REQUERIDAS = [
    'titulo', 'bajada', 'cta_lineas', 'ingresar', 'nav_que_es', 'nav_ecosistema', 'nav_confianza',
    'que_es_titulo', 'que_es_texto', 'vision_texto', 'vision_etiqueta',
    'tesis_motor_titulo', 'tesis_motor_texto', 'tesis_seguridad_titulo', 'tesis_seguridad_texto',
    'tesis_gobernanza_titulo', 'tesis_gobernanza_texto', 'tesis_ecosistema_titulo', 'tesis_ecosistema_texto',
    'lineas_titulo', 'lineas_texto', 'nextia_texto', 'nextia_enlace', 'sitios_nombre', 'sitios_texto',
    'sitios_enlace', 'sitios_pendiente', 'confianza_titulo', 'confianza_texto',
    'paso_navegador_titulo', 'paso_navegador_texto', 'paso_cloudflare_titulo', 'paso_cloudflare_texto',
    'paso_islas_titulo', 'paso_islas_texto', 'paso_datos_titulo', 'paso_datos_texto',
    'privacidad_texto', 'pie', 'pausar', 'reanudar', 'forja_alt',
].map((c) => `corporativo.${c}`);

const corporativo = (idioma: 'es' | 'en'): string =>
    [...claves(idioma).entries()].filter(([c]) => c.startsWith('corporativo.')).map(([, v]) => v.texto).join('\n');

describe('textos de la portada corporativa', () => {
    for (const idioma of ['es', 'en'] as const) {
        it(`trae todas las claves en ${idioma}, en la página portada y sin vacíos`, () => {
            const mapa = claves(idioma);
            for (const clave of REQUERIDAS) {
                expect(mapa.has(clave), clave).toBe(true);
                expect(mapa.get(clave)?.pagina, clave).toBe('portada');
                expect(mapa.get(clave)?.texto.trim().length, clave).toBeGreaterThan(0);
            }
        });

        it(`no habla de precios, catálogo ni cotización (${idioma})`, () => {
            expect(corporativo(idioma)).not.toMatch(/\$|CLP|\bUF\b|precio|price|cotiza|quote|cat[aá]logo|catalog|plan(es)? (desde|from)/iu);
        });

        it(`no promete derechos ni cumplimiento que la política no diga (${idioma})`, () => {
            expect(corporativo(idioma)).not.toMatch(/según la Ley|derechos de acceso|rectificaci|supresi|compliant|right to access/iu);
        });
    }

    it('usa los textos aprobados en español', () => {
        const es = claves('es');
        expect(es.get('corporativo.titulo')?.texto).toBe('La empresa detrás de Next-IA.');
        expect(es.get('corporativo.tesis_gobernanza_texto')?.texto).toBe('La IA propone y una persona aprueba. Cada acción queda registrada.');
        expect(es.get('corporativo.sitios_nombre')?.texto).toBe('Next-IA Sitios');
    });

    it('no nombra una marca web provisional', () => {
        for (const idioma of ['es', 'en'] as const) {
            expect(corporativo(idioma)).not.toMatch(/\[MARCA-WEB\]|Hefesto Express|Hefesto Studio/u);
        }
    });

    it('la marca de la página es Hefesto, con descripción corporativa', () => {
        for (const idioma of ['es', 'en'] as const) {
            const mapa = claves(idioma);
            expect(mapa.get('meta.nombre')?.texto, idioma).toBe('Hefesto');
            expect(mapa.get('nav.inicio_marca')?.texto, idioma).toMatch(/^Hefesto, /u);
            expect(mapa.get('meta.descripcion')?.texto, idioma).not.toMatch(/Studio|Plataforma|Estudio|precio|price/iu);
        }
    });
});
```

Test (primero), `tests/Feature/Sitio/MarcaDeLosTextosDelSitioTest.php`:

```php
<?php

use App\Models\SiteContent;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('la migración actualiza la marca vieja y respeta lo editado en el panel', function () {
    // Sin funciones globales en archivos de test (tests/Pest.php:60-61).
    $viejo = [
        'es' => ['meta.nombre' => 'Hefesto Studio', 'nav.inicio_marca' => 'Hefesto Studio, inicio'],
        'en' => ['meta.nombre' => 'Hefesto Studio', 'nav.inicio_marca' => 'Hefesto Studio, home'],
    ];
    foreach (['es', 'en'] as $idioma) {
        foreach (['meta.nombre', 'nav.inicio_marca'] as $clave) {
            SiteContent::query()->create(['content_key' => $clave, 'locale' => $idioma, 'page' => 'portada', 'position' => 1, 'is_published' => true, 'body' => $viejo[$idioma][$clave]]);
        }
    }
    SiteContent::query()->create(['content_key' => 'meta.descripcion', 'locale' => 'es', 'page' => 'portada', 'position' => 2, 'is_published' => true, 'body' => 'Texto editado a mano en el panel.']);

    (require database_path('migrations/2026_12_11_000100_actualizar_marca_de_textos_del_sitio.php'))->up();

    foreach (['es', 'en'] as $idioma) {
        expect(SiteContent::query()->where(['content_key' => 'meta.nombre', 'locale' => $idioma])->value('body'))->toBe('Hefesto')
            ->and(SiteContent::query()->where(['content_key' => 'nav.inicio_marca', 'locale' => $idioma])->value('body'))->toStartWith('Hefesto, ')->not->toContain('Studio');
    }
    expect(SiteContent::query()->where(['content_key' => 'meta.descripcion', 'locale' => 'es'])->value('body'))->toBe('Texto editado a mano en el panel.');
});
```

Los valores viejos de `$viejo` se copian literales de `lang/{es,en}/sitio.php` en `origin/develop` (si el inglés de `nav.inicio_marca` es otro, se usa el real); la migración cubre además `meta.titulo_portada` y `meta.descripcion` con la misma regla. Si el modelo exige otras columnas, se ajusta SOLO el `create`.

Si las claves `meta.*` o `nav.*` no viajan en los fixtures (su sección no está en `PAGINA_POR_SECCION`), el último `it` lee `lang/{es,en}/sitio.php` con `php -r` vía `execFileSync` en lugar de los fixtures; las aserciones no cambian.

Verificación:
- Rojo: `bash $S/verificar.sh hefesto-portada-ingreso 1 --rojo 'cd frontend-astro && npx vitest run tests/corporativo-contenido.test.ts'`
- Verde: `bash $S/verificar.sh hefesto-portada-ingreso 1 'php frontend-astro/scripts/generar-fixtures.php && cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx vitest run tests/corporativo-contenido.test.ts tests/fixtures.test.ts tests/contenido.test.ts tests/voz.test.ts'`
- `bash $S/verificar.sh hefesto-portada-ingreso 1 'tools/dev/test-aislado.sh portada-ingreso tests/Feature/Sitio 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/pi.log && grep -qE "[0-9]+ passed" /tmp/pi.log'`

## Tarea 2: portada Astro breve (tesis, ecosistema y confianza) con marca «Hefesto»

Archivos:
- `frontend-astro/src/pages/index.astro` y `src/pages/en/index.astro`.
- Nuevos `frontend-astro/src/components/corporativo/{Hero,QueEs,Lineas,Confianza}.astro`.
- `frontend-astro/src/components/Cabecera.astro` y `Pie.astro`.
- Assets copiados de `~/Dev/personal/next-ia/astro-front/public/` (misma entidad, Hefesto):
  - `brand/next-ia-logo-navbar.svg` a `frontend-astro/public/imagenes/next-ia/next-ia-logo-navbar.svg`;
  - `video/hero-loop.webm`, `hero-loop.mp4` y `hero-poster.webp` a `frontend-astro/public/video/next-ia/`.
- Estilos: en la hoja del sitio Astro, solo con clases.
- Test nuevo `frontend-astro/tests/portada-corporativa.test.ts` y los cambios exactos en `tests/dist.test.ts` que se listan más abajo.

Contrato del documento (la única fuente es este contrato escrito):

- **Orden.** `index.astro` compone SOLO cuatro secciones, ni una más:
  - `corporativo/Hero` (`<section id="inicio">`);
  - `corporativo/QueEs` (`id="hefesto"`);
  - `corporativo/Lineas` (`id="lineas"`);
  - `corporativo/Confianza` (`id="confianza"`).
- **Hero.**
  - La sección es `<section id="inicio" class="hero">`.
  - Un `<h1>` con `titulo`, un `<p>` con `bajada` y dos enlaces:
    - `#lineas` con `cta_lineas`: botón primario, fondo de acento.
    - `${portal}/ingresar` con `ingresar`: botón secundario con borde.
  - A la derecha, `<div class="scene" id="forge-scene" role="img" aria-label={forja_alt}>` (la clase `scene` es la que usa `.scene.is-ready .scene-fallback`, `studio.css:416`), que contiene:
    - `<img class="scene-fallback" src="/imagenes/sitio/hefesto-logo.webp" width="447" height="447" alt="">`, sin `loading="lazy"` porque es candidato a LCP;
    - `<canvas id="forge-canvas" aria-hidden="true">`.
  - Además, `<canvas id="fire-background" hidden aria-hidden="true">` dentro de la sección.
  - El `<h1>` no se anima desde opacidad 0.
- **QueEs.**
  - `<h2>` y `<p>`.
  - Una `<dl>` con cuatro `<div>`, cada uno con `<dt>` y `<dd>`: Motor, Seguridad, Gobernanza y Ecosistema. Cada uno lleva una línea superior de 2 px en el color de texto.
  - Rejilla de 4 columnas desde 760 px de ancho y de 2 por debajo.
  - Luego `<figure>` con `<blockquote>` (`vision_texto`, 22-30 px, peso 600) y `<figcaption>` (`vision_etiqueta`), con borde izquierdo de 4 px en el acento.
  - Sin tarjetas.
- **Lineas.**
  - `<h2>`, `<p>` y dos `<article>`.
  - Next-IA:
    - `<video muted loop playsinline preload="none" poster="/video/next-ia/hero-poster.webp" aria-hidden="true" width="1280" height="720">` con `<source>` webm y mp4;
    - `<img src="/imagenes/next-ia/next-ia-logo-navbar.svg" alt="Next-IA" width="160" height="44">`;
    - el texto y `<a href="https://next-ia.cl">`.
  - Next-IA Sitios:
    - un bloque decorativo `aria-hidden="true"` con `sitios_pendiente`;
    - el nombre en texto (ningún logo inventado), el texto y `<a href="https://sitios.next-ia.cl">`.
  - Los dos medios llevan `aspect-ratio: 16 / 9` por clase.
- **Confianza.**
  - Fondo tinta `#1b252b`; texto papel `#e9e1db` (12,08:1); secundario `#c4bbb3` (8,25:1); enlaces `#feaf84` (8,4:1 sobre tinta).
  - Una `<ol>` de cuatro `<li>`, porque es una secuencia real.
  - Al final, un enlace `privacidad_texto` a `/legal/privacidad`.
- **Cabecera.**
  - El logo lleva el texto «Hefesto», no «hefesto studio».
  - La navegación apunta a `#hefesto`, `#lineas` y `#confianza`; fuera de la portada, a `/#hefesto` en español y `/en#hefesto` en inglés (sin barra antes del `#`, como el canonical de `/en`, `dist.test.ts:43`), y a `${portal}/ingresar`.
  - Salen los enlaces de `Cabecera.astro:27-34` y el CTA «Conversemos» de `:92` y `:101`.
  - El menú móvil (`:94-108`) lleva lo mismo: los tres anclas, ingresar y el botón de tema.
  - Se conservan el selector de idioma y el botón de tema.
  - La barra de escritorio (`.desktop-nav`, con los tres anclas e ingresar) aparece desde 1320 px, como hoy (`e2e/sitio.e2e.ts:81`); por debajo, el menú móvil.
  - Hay UN solo `button[data-movimiento]`, en `.header-actions`, fuera del `<details>` del menú móvil, visible desde 320 px.
  - Área táctil de al menos 44×44.
- **Pie.**
  - La marca es «Hefesto», no «hefesto studio» (`Pie.astro:32`), y el texto es `corporativo.pie`.
  - Se quedan `pie.legal`, `pie.terminos`, `pie.privacidad`, `pie.en_espanol`, `pie.derechos` y `pie.arriba`. Salen del pie `pie.ley`, `pie.persona`, `pie.servicios` y `pie.lema` (sus claves en `lang` se quedan).
  - Enlaces a `https://next-ia.cl`, `https://sitios.next-ia.cl`, `/legal/privacidad` y `/legal/terminos`.
  - Sin enlaces a páginas retiradas.
- **Tokens.**
  - Se usan los de `resources/css/hefesto-identidad.css`, que el Astro ya consume.
  - Claro: acento `#b74322` (5,47:1), texto `#18202b`, secundario `#566170` (6,29:1).
  - Oscuro: acento `#ff744b` (6,44:1), texto `#f0f0e8`.
  - Tinta y papel se declaran una vez como custom properties.
  - Foco con `outline` de 3 px y `offset` de 2 px.
- Sin `style=""` en ningún elemento.

Cambios en `frontend-astro/tests/dist.test.ts` (los únicos permitidos en esta tarea):
- `:122-127`: los ids pasan a `['inicio', 'hefesto', 'lineas', 'confianza']`.
- `:129-135`: `h1(es)` contiene `'La empresa detrás de Next-IA.'`; `h1(en)` no contiene «empresa» y tiene más de 5 caracteres.
- `:159-167`: «sin three en el HTML y con canvas solo forge-canvas y fire-background».
  - Aserción: `[...es.matchAll(/<canvas[^>]*id="([^"]+)"/g)].map((m) => m[1]).sort()` es igual a `['fire-background', 'forge-canvas']`, más `expect(es).not.toMatch(/three/i)`.
  - La parte de las imágenes no cambia.
- `:169-172`: «enlaza al ingreso», `expect(es).toMatch(/href="[^"]*\/ingresar"/)`, y lo mismo en `en`.
- `:83`: la regex de claves crudas pasa a `(?:hero|nav|pie|planes|paginas|consulta|meta|corporativo)`.
- `:154-157` (`seccion(es, 'proyectos')`): se borra.
- `:224-227` («la navegación marca la página actual»): pasa a «la portada no marca aria-current en enlaces de ancla», `expect(html('/')).not.toMatch(/<a[^>]+href="[^"]*#[^"]*"[^>]*aria-current="page"/)`.

Test (primero), `frontend-astro/tests/portada-corporativa.test.ts`:

```ts
import { describe, expect, it } from 'vitest';
import { html } from './ayuda-dist';

const portada = (): string => html('/');

describe('portada corporativa', () => {
    it('presenta a Hefesto como la empresa detrás de Next-IA, con la tesis', () => {
        const p = portada();
        expect(p).toMatch(/<h1[^>]*>[^<]*La empresa detrás de Next-IA\./u);
        expect((p.match(/<dt\b/gu) ?? []).length).toBe(4);
        for (const t of ['Motor', 'Seguridad', 'Gobernanza', 'Ecosistema']) expect(p).toContain(`>${t}</dt>`);
        expect(p).toContain('Nuestra visión');
    });

    it('es breve: cuatro secciones y nada comercial', () => {
        const p = portada();
        expect((p.match(/<section\b/gu) ?? []).length).toBe(4);
        for (const viejo of ['/plataforma', '/estudio', '/precios', '/como-trabajamos', '/preguntas', '/contacto']) {
            expect(p, viejo).not.toContain(`href="${viejo}"`);
        }
        expect(p).not.toMatch(/precio|cotiza|\$\s?\d|<form\b/iu);
    });

    it('enlaza al ingreso del portal en la cabecera y en el hero', () => {
        expect((portada().match(/<a[^>]+href="[^"]*\/ingresar"/gu) ?? []).length).toBeGreaterThanOrEqual(2);
    });

    it('enlaza a las dos líneas de Next-IA', () => {
        const p = portada();
        expect(p).toContain('href="https://next-ia.cl"');
        expect(p).toContain('href="https://sitios.next-ia.cl"');
    });

    it('carga el video de Next-IA sin descargarlo de entrada y con póster', () => {
        const p = portada();
        expect(p).toMatch(/<video[^>]*preload="none"/u);
        expect(p).toMatch(/<video[^>]*poster="\/video\/next-ia\/hero-poster\.webp"/u);
        expect(p).toContain('src="/video/next-ia/hero-loop.webm"');
    });

    it('trae la forja con su respaldo en imagen y nombre accesible', () => {
        const p = portada();
        expect(p).toMatch(/id="forge-scene"[^>]*role="img"|role="img"[^>]*id="forge-scene"/u);
        expect(p).toMatch(/class="scene"[^>]*id="forge-scene"|id="forge-scene"[^>]*class="scene"/u);
        expect(p).toMatch(/<section[^>]*id="inicio"[^>]*class="hero"|<section[^>]*class="hero"[^>]*id="inicio"/u);
        expect(p).toMatch(/<img[^>]*class="scene-fallback"[^>]*src="\/imagenes\/sitio\/hefesto-logo\.webp"|<img[^>]*src="\/imagenes\/sitio\/hefesto-logo\.webp"[^>]*class="scene-fallback"/u);
    });

    it('no inventa logo de Next-IA Sitios, no usa estilos en línea y la marca es Hefesto', () => {
        const p = portada();
        expect(p).not.toMatch(/sitios[^"]*\.(svg|png|webp)/iu);
        expect(p).not.toMatch(/\sstyle="/u);
        expect(p).not.toMatch(/hefesto studio/iu);
    });

    it('la ruta de confianza es una lista ordenada de cuatro pasos con enlace a la privacidad', () => {
        const bloque = portada().match(/id="confianza"[\s\S]*?<\/section>/u)?.[0] ?? '';
        expect(bloque).toMatch(/<ol\b/u);
        expect((bloque.match(/<li\b/gu) ?? []).length).toBe(4);
        expect(bloque).toContain('href="/legal/privacidad"');
    });
});
```

Verificación:
- Rojo: `bash $S/verificar.sh hefesto-portada-ingreso 2 --rojo 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx vitest run tests/portada-corporativa.test.ts'`
- Verde: `bash $S/verificar.sh hefesto-portada-ingreso 2 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx vitest run tests/portada-corporativa.test.ts tests/dist.test.ts tests/corporativo-contenido.test.ts tests/voz.test.ts && npm run check'`
- `bash $S/verificar.sh hefesto-portada-ingreso 2 'cd frontend-astro && npx playwright test e2e/sitio.e2e.ts --grep "(/|/en) en (claro|oscuro):"'`: axe sin violaciones en la portada en español e inglés, clara y oscura, en escritorio, bajo la CSP real. El proyecto de Playwright es solo `chromium` de escritorio; el móvil lo cubren las pruebas de desborde existentes y la de área táctil de la Tarea 3.

## Tarea 3: animación con mejora progresiva (Motion y forja three.js) y botón de pausa

Archivos:
- `frontend-astro/package.json` y el lock: `"three": "0.186.1"` y `"motion": "^13.2.0"`, exactamente como el portal (`package.json:31,35`). **Nada de `gsap`.**
- `frontend-astro/src/scripts/forja/{forja.js,logo-contornos.js,guardas.js}`: copias de `resources/js/sitio/` sin cambios de lógica.
- `frontend-astro/src/scripts/movimiento.ts`: portado de `resources/js/sitio.js:23-53`.
- Estilos de la forja: se portan a la hoja del Astro, solo con clases e ids, las reglas de `resources/css/sitio/studio.css:322-416` para `.hero`, `#fire-background`, `.fire-shade`, `.scene`/`#forge-scene`, `.scene canvas`, `#forge-canvas`, `.scene-fallback` (`:406`) y `.scene.is-ready .scene-fallback { display: none; }` (`:416`), junto con las variables `--hs-*` que usan: `#inicio` con `position: relative`, el fondo absoluto detrás del contenido, el canvas absoluto sobre la imagen y `#forge-scene` con `aspect-ratio: 1 / 1` y ancho fijo por breakpoint, para que encender la forja no mueva nada.
- `frontend-astro/src/scripts/sitio.ts`: lo llama.
- El botón de pausa va en `Cabecera.astro`.
- `frontend-astro/scripts/comprobar-bundle-inicial.mjs`.
- Tests nuevos `frontend-astro/tests/{movimiento,guardas-forja,bundle-inicial}.test.ts`.

Contrato:
- **`movimiento.ts`** porta el bloque de `sitio.js:23-53` con el mismo contrato que espera `forja.js:44-47`:
  - `movimiento.pausado()`, `movimiento.alCambiar(fn)` y `body.movimiento-pausado`;
  - el botón `[data-movimiento]` nace `hidden` y el módulo lo muestra;
  - en Astro el texto es FIJO, `corporativo.pausar` («Pausar animaciones»), y `aria-pressed="true"` cuando está pausado (un texto que alterna junto con `aria-pressed` se anunciaría «Reanudar animaciones, presionado»). La portada Blade conserva el contrato de hoy: texto que alterna con `data-texto-pausar`/`data-texto-activar` (`corporativo.pausar`/`reanudar`) y sin `aria-pressed`.
- **Para el test**, exporta `crearMovimiento(reducido: { matches: boolean; addEventListener(t: 'change', f: () => void): void })`, que devuelve `{ pausado(), alternar(), alCambiar(fn) }`. Es la base del objeto `movimiento`.
- **Sin efectos al importar.** `movimiento.ts` no toca `document`, `window` ni `matchMedia` en el nivel superior del módulo (Vitest corre en `node`, `vitest.config.ts:12`); todo acceso al DOM va dentro de `encender(doc)`.
- **Qué se anima.** `.pt-anim` va SOLO en la bajada y en los dos CTA del Hero. Nunca en el `<h1>`, en `#forge-scene` ni en la imagen LCP.
- **Tema.** `aplicarTema` (`src/scripts/sitio.ts:30-50`) emite `window.dispatchEvent(new Event('hefesto:tema'))` al final, como el portal (`resources/js/sitio.js:84`), porque `forja.js:214,328` escucha en `window`.
- **`encender(doc)`**:
  - Si `!movimiento.pausado()` y `!navigator.connection?.saveData`, hace `const { animate, stagger } = await import('motion')`.
  - Ejecuta UNA sola entrada: `animate('.pt-anim', { y: [18, 0] }, { delay: stagger(0.12), duration: 0.7 })`, sin opacidad. Guarda los controles, y `alCambiar` los pausa o reanuda con `pause()` y `play()`.
  - Tras `load`, en `requestIdleCallback` (o, si no existe, `setTimeout` de 1200 ms), importa `./forja/forja.js` solo si `puedeEncenderForja()` y hay WebGL. Luego llama a `encenderForja(movimiento)`.
  - Video: un `IntersectionObserver` (umbral 0,25) llama a `play()` solo si el video está visible, `!navigator.connection?.saveData` y `!movimiento.pausado()`, y a `pause()` al salir de la vista; `alCambiar` lo pausa y lo reanuda con las mismas condiciones. Nunca se llama a `play()` al cargar.
  - Un error de import se traga y queda la imagen.
- `motion` y `three` nunca entran al bundle inicial: solo por `import()` dinámico.
- **`comprobar-bundle-inicial.mjs <dist>`**:
  - Por cada `<script src>` de `dist/index.html` y `dist/en/index.html`, recorre de forma recursiva los `import` **estáticos** (`import"./x.js"`, `import{…}from"./x.js"`) e ignora los `import(` dinámicos.
  - Sale 1 si algún archivo alcanzado contiene `WebGLRenderer` o la firma de motion (`motion-dom` o `animateValue`; el constructor confirma la firma real con un build y la anota en el script).
  - Además sale 1 con «firma no encontrada» (escrito en stderr) si en TODO `dist/_astro` no aparece la firma de three (`WebGLRenderer`) o la de motion: así se prueba que las firmas sobreviven a la minificación y el chequeo no es un verde vacío.
  - Si no, sale 0 e imprime «bundle inicial limpio».

Tests (primero).

`frontend-astro/tests/guardas-forja.test.ts`:

```ts
import { describe, expect, it } from 'vitest';
import { puedeEncenderForja } from '../src/scripts/forja/guardas.js';

const medios = (reduce: boolean) => (q: string) => ({ matches: reduce && q.includes('reduce') }) as MediaQueryList;

describe('guardas de la forja', () => {
    it('enciende en un equipo capaz', () => {
        expect(puedeEncenderForja({ hardwareConcurrency: 8, deviceMemory: 8 } as unknown as Navigator, medios(false))).toBe(true);
    });
    it('no enciende con menos movimiento, ahorro de datos, poca memoria o pocos núcleos', () => {
        expect(puedeEncenderForja({ hardwareConcurrency: 8, deviceMemory: 8 } as unknown as Navigator, medios(true))).toBe(false);
        expect(puedeEncenderForja({ connection: { saveData: true }, hardwareConcurrency: 8 } as unknown as Navigator, medios(false))).toBe(false);
        expect(puedeEncenderForja({ deviceMemory: 2, hardwareConcurrency: 8 } as unknown as Navigator, medios(false))).toBe(false);
        expect(puedeEncenderForja({ deviceMemory: 8, hardwareConcurrency: 2 } as unknown as Navigator, medios(false))).toBe(false);
    });
});
```

Si la firma real de `puedeEncenderForja` en `resources/js/sitio/guardas.js` es otra, se adapta SOLO la forma de llamarla, con las mismas cinco situaciones y los mismos resultados.

`frontend-astro/tests/movimiento.test.ts`:

```ts
import { describe, expect, it, vi } from 'vitest';
import { crearMovimiento } from '../src/scripts/movimiento';

const reducido = (matches: boolean) => ({ matches, addEventListener: vi.fn() });

describe('movimiento', () => {
    it('alternar pausa y reanuda, y avisa a quien escucha', () => {
        const m = crearMovimiento(reducido(false));
        const oyente = vi.fn();
        m.alCambiar(oyente);
        expect(m.pausado()).toBe(false);
        m.alternar();
        expect(m.pausado()).toBe(true);
        m.alternar();
        expect(m.pausado()).toBe(false);
        expect(oyente).toHaveBeenCalledTimes(2);
    });

    it('con reducción de movimiento queda pausado aunque nadie lo pause', () => {
        expect(crearMovimiento(reducido(true)).pausado()).toBe(true);
    });
});
```

`frontend-astro/tests/bundle-inicial.test.ts`:

```ts
import { execFileSync } from 'node:child_process';
import { mkdtempSync, mkdirSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { fileURLToPath } from 'node:url';
import { describe, expect, it } from 'vitest';

const SCRIPT = fileURLToPath(new URL('../scripts/comprobar-bundle-inicial.mjs', import.meta.url));

function distFalso(chunk: string): string {
    const d = mkdtempSync(join(tmpdir(), 'bundle-'));
    mkdirSync(join(d, 'en'));
    mkdirSync(join(d, '_astro'));
    const html = '<script type="module" src="/_astro/a.js"></script>';
    writeFileSync(join(d, 'index.html'), html);
    writeFileSync(join(d, 'en', 'index.html'), html);
    writeFileSync(join(d, '_astro', 'a.js'), 'import"./b.js";const x=()=>import("./c.js");');
    writeFileSync(join(d, '_astro', 'b.js'), chunk);
    writeFileSync(join(d, '_astro', 'c.js'), 'new WebGLRenderer();animateValue();motion-dom');
    return d;
}

describe('comprobar-bundle-inicial', () => {
    it('sigue los import estáticos y detecta three en el bundle inicial', () => {
        expect(() => execFileSync('node', [SCRIPT, distFalso('class WebGLRenderer{}')])).toThrow();
    });

    it('ignora los import dinámicos', () => {
        expect(execFileSync('node', [SCRIPT, distFalso('export const ok=1')]).toString()).toContain('bundle inicial limpio');
    });

    it('falla si las firmas no aparecen en ningún archivo (chequeo vacío)', () => {
        const d = distFalso('export const ok=1');
        writeFileSync(join(d, '_astro', 'c.js'), 'export const nada=1');
        expect(() => execFileSync('node', [SCRIPT, d], { stdio: 'pipe' })).toThrow(/firma no encontrada/);
    });
});
```

E2E agregadas a `frontend-astro/e2e/sitio.e2e.ts` (no reemplazan las existentes):

```ts
test('portada: con menos movimiento no hay forja ni video en marcha', async ({ page }) => {
    await page.emulateMedia({ reducedMotion: 'reduce' });
    await page.goto('/');
    await page.waitForLoadState('load');
    await page.waitForTimeout(2000);
    await expect(page.locator('#forge-scene')).not.toHaveClass(/is-ready/);
    expect(await page.locator('video').evaluate((v: HTMLVideoElement) => v.paused)).toBe(true);
    await expect(page.locator('#forge-scene img.scene-fallback')).toBeVisible();
});

test('portada: el video arranca solo al verse y se pausa con el botón', async ({ page }) => {
    await page.goto('/');
    const video = page.locator('#lineas video');
    expect(await video.evaluate((v: HTMLVideoElement) => v.paused)).toBe(true);
    await video.scrollIntoViewIfNeeded();
    await expect.poll(() => video.evaluate((v: HTMLVideoElement) => !v.paused && v.currentTime > 0), { timeout: 5000 }).toBe(true);
    await page.locator('button[data-movimiento]').click();
    await expect.poll(() => video.evaluate((v: HTMLVideoElement) => v.paused)).toBe(true);
});

test('portada: áreas táctiles de 44 px en la navegación y en el botón de pausa', async ({ browser }) => {
    for (const viewport of [{ width: 1440, height: 900 }, { width: 390, height: 844 }]) {
        const page = await browser.newPage({ viewport });
        await page.goto('/');
        await expect(page.locator('button[data-movimiento]')).toHaveCount(1);
        const objetivos = viewport.width >= 1320
            ? page.locator('.desktop-nav a:visible, button[data-movimiento]:visible')
            : page.locator('button[data-movimiento]:visible');
        const n = await objetivos.count();
        expect(n).toBeGreaterThan(0);
        for (let i = 0; i < n; i++) {
            const caja = await objetivos.nth(i).boundingBox();
            expect(caja?.width ?? 0).toBeGreaterThanOrEqual(44);
            expect(caja?.height ?? 0).toBeGreaterThanOrEqual(44);
        }
        await page.close();
    }
});

test('portada: encender la forja no mueve el diseño', async ({ page }) => {
    await page.addInitScript(() => {
        (window as unknown as { __cls: number }).__cls = 0;
        new PerformanceObserver((lista) => {
            for (const e of lista.getEntries() as unknown as { value: number; hadRecentInput: boolean }[]) {
                if (!e.hadRecentInput) (window as unknown as { __cls: number }).__cls += e.value;
            }
        }).observe({ type: 'layout-shift', buffered: true });
    });
    await page.goto('/');
    const antes = await page.locator('#forge-scene').boundingBox();
    await page.waitForLoadState('load');
    await page.waitForTimeout(3000);
    const despues = await page.locator('#forge-scene').boundingBox();
    expect(Math.abs((despues?.width ?? 0) - (antes?.width ?? 0))).toBeLessThanOrEqual(1);
    expect(Math.abs((despues?.height ?? 0) - (antes?.height ?? 0))).toBeLessThanOrEqual(1);
    expect(await page.evaluate(() => (window as unknown as { __cls: number }).__cls)).toBeLessThan(0.1);
    expect(await page.evaluate(() => document.documentElement.scrollWidth <= window.innerWidth)).toBe(true);
});

test('portada: el botón de pausa se usa con teclado', async ({ page }) => {
    await page.goto('/');
    const boton = page.locator('button[data-movimiento]');
    await expect(boton).toBeVisible();
    await boton.focus();
    await page.keyboard.press('Enter');
    await expect(boton).toHaveAttribute('aria-pressed', 'true');
});
```

Verificación:
- Rojo: `bash $S/verificar.sh hefesto-portada-ingreso 3 --rojo 'cd frontend-astro && npx vitest run tests/movimiento.test.ts tests/guardas-forja.test.ts tests/bundle-inicial.test.ts'`
- Verde: `bash $S/verificar.sh hefesto-portada-ingreso 3 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx vitest run tests/movimiento.test.ts tests/guardas-forja.test.ts tests/bundle-inicial.test.ts tests/portada-corporativa.test.ts tests/dist.test.ts && node scripts/comprobar-bundle-inicial.mjs dist && npm run check'`
- `bash $S/verificar.sh hefesto-portada-ingreso 3 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx playwright test e2e/sitio.e2e.ts --grep "portada: "'`. Las seis pruebas nuevas (incluida «portada: capturas») se titulan «portada: …»; «No tests found» es rojo.

## Tarea 4: retirar lo comercial con 301 (matriz única en Astro y Blade), con sitemap, robots y canonical

Archivos nuevos:
- `resources/redirecciones-comerciales.json`: la ÚNICA fuente del mapa.
- `docs/matriz-ecosistema-hefesto.md` (hoy sin seguimiento): se commitea junto con el JSON en esta tarea, sin cambiar su contenido salvo que contradiga al plan (el plan manda).
- `app/Support/Sitio/RedireccionesComerciales.php`: `public static function validar(array $mapa): array` y `public static function cargar(): array` (lee el JSON y lo valida).
- `app/Http/Controllers/Sitio/RedireccionComercialController.php`: controlador invocable.
- `resources/views/sitio/partials/corporativo.blade.php`.
- Tests: `tests/Feature/Sitio/RedireccionesComercialesTest.php`, `tests/Feature/Sitio/ValidacionDeRedireccionesTest.php` y `frontend-astro/tests/redirecciones.test.ts`.

Rutas, vistas y sitemap en Laravel:
- `routes/sitio.php`: salen las rutas de `:42-44` y `:61-63` y se registra el mapa.
- `routes/web.php:170-178`: se borra `Route::get('/', PaginaDelAsistenteController::class)` del grupo. `POST /asistente/faq` no se toca, y la vista `resources/views/sitio/asistente.blade.php` se CONSERVA porque la renderiza `ConsultaFaqController.php:36`.
- Efecto conocido (va al informe para César): sin JavaScript, el error de validación de `POST /asistente/faq` redirige a `/asistente#…`, que ahora rebota a next-ia.cl. Retirar también `POST /asistente/faq` lo decide César; este plan no lo hace.
- `routes/web.php:202-214`: salen los GET y POST públicos de contacto y sus nombres.
- `app/Support/Sitio/Idioma.php:29`: `PAGINAS_BILINGUES = ['portada']`. `ruta()` (`:44-54`) NO se toca: también resuelve `legal.*`, y una página retirada ya falla sola con `RouteNotFoundException` (lo vigila el `git grep` de esta tarea).
- `resources/views/components/sitio/cabecera.blade.php` y `pie.blade.php`: la misma navegación y el mismo pie corporativos de la Tarea 2. El botón de movimiento (hoy en `resources/views/sitio/partials/hero.blade.php:38-39`, que se retira) pasa a la cabecera, dentro de `.header-actions`, uno solo: `<button type="button" data-movimiento hidden data-texto-pausar="{{ __('sitio.corporativo.pausar') }}" data-texto-activar="{{ __('sitio.corporativo.reanudar') }}">`, sin `aria-pressed` (contrato de `resources/js/sitio.js:23-53`).
- `resources/views/sitio/portada.blade.php`: incluye SOLO `sitio.partials.corporativo`, y su descripción usa `__('sitio.meta.descripcion')` en los dos idiomas (hoy `:7` usa `config('sitio.descripcion')` en español, que por defecto es comercial, `config/sitio.php:43`).
- `resources/views/sitio/partials/corporativo.blade.php`:
  - pinta Hero, QueEs, Lineas y Confianza con las claves `corporativo.*`, con el mismo orden e ids de la Tarea 2;
  - usa el mismo marcado del Hero que Astro: `<section id="inicio" class="hero">`, `<div class="scene" id="forge-scene" …>` con `img.scene-fallback`, `#forge-canvas` y `#fire-background`, que ya estilan `resources/css/sitio/studio.css:322-416` (`.hero`, `.scene`, `.fire-shade`, `.scene canvas`) y `forja.js`;
  - tiene un solo `<h1>`.
- `app/Providers/AppServiceProvider.php:197-210`: el sitemap deja solo `/`, `/en`, `/legal/terminos` y `/legal/privacidad`. La entrada condicional de subencargados (:214) se queda.

Astro:
- `frontend-astro/scripts/escribir-estaticos.mjs`:
  - lee el JSON de `process.env.REDIRECCIONES_JSON` o, por defecto, de `../../resources/redirecciones-comerciales.json` resuelto relativo al propio script (`new URL(…, import.meta.url)`), nunca relativo al `cwd`;
  - lo valida igual que `RedireccionesComerciales::validar` (mismas reglas, incluidos los prefijos protegidos); si falla, `process.exit(1)` ANTES de escribir nada en `dist/`;
  - escribe `dist/_redirects`;
  - la CSP que escribe (`:67,72`) deja de autorizar `challenges.cloudflare.com`: sin el formulario de contacto, Turnstile ya no se usa en el Astro. `tests/estaticos.test.ts:61` pasa de exigirlo a prohibirlo;
  - `PAGINAS` (:93-111) queda en `['/', '/en', '/legal/terminos', '/legal/privacidad']`, con el comentario «cuatro páginas».
- Se borran de Laravel, después de confirmar con `git grep` que nada más los usa:
  - las vistas `resources/views/sitio/{plataforma,estudio,precios}.blade.php` (NO `asistente.blade.php`);
  - los controladores `app/Http/Controllers/Sitio/{Plataforma,Estudio,Precios}Controller.php` y `app/Http/Controllers/Asistente/PaginaDelAsistenteController.php`;
  - cada partial de `resources/views/sitio/partials/` que, tras el cambio, ningún `@include` ni componente nombre (`git grep` vacío), salvo `corporativo.blade.php`;
  - `resources/views/contacto/formulario.blade.php` si queda sin uso.
  - Se conservan `RateLimiter::for('contacto')` (lo usa `routes/api-publica.php:31`), `resources/catalog/estudio.json` y todo lo de «Fuera de alcance».
- Se borran del Astro:
  - las páginas `src/pages/{plataforma,estudio,precios,como-trabajamos,preguntas,contacto}.astro`, `src/pages/contacto/enviado.astro`, `src/pages/en/{platform,studio,pricing,how-we-work,faq,contact}.astro` y `src/pages/en/contact/sent.astro`;
  - en `src/lib/rutas.ts`, todas las entradas de `RUTAS` salvo `portada`;
  - los componentes que queden sin uso (`git grep` vacío), entre ellos `FormularioContacto.tsx`, `CatalogoEstudio.astro`, `Planes.astro` y las secciones viejas.

Tests existentes del Astro:
- `tests/dist.test.ts:9-29`: `RUTAS_ESPERADAS` queda con `/`, `/en`, `/legal/terminos`, `/legal/privacidad` y `/legal/terminos/v1`.
- `tests/dist.test.ts`: salen los `it` de páginas retiradas (`:137-153`), los tres `it` de `:193-214` (el `describe('páginas interiores')` de `:192-232` SE QUEDA con `:216-231`: legal, el `aria-current` reescrito en la Tarea 2 y el 404) y el `describe('contacto')`.
- `tests/estaticos.test.ts`: caso nuevo «rechaza un mapa inválido sin escribir _redirects». Por cada destino malo (`https://next-ia.cl.evil.com/x`, `http://next-ia.cl/x`, `https://next-ia.cl:8443/x`, `https://next-ia.cl/`, `https://next-ia.cl/x?a=1`) y por el `desde` `/ingresar`, escribe un JSON temporal, ejecuta el script con el mismo arnés del archivo (`DIST_DIR` temporal, `:37-40`) más `REDIRECCIONES_JSON`, y espera código distinto de 0 y que `<DIST_DIR>/_redirects` no exista.
- `tests/estaticos.test.ts:79-99`:
  - la lista del sitemap pasa a las cuatro páginas;
  - `paginas.length` debe ser ≥ 5;
  - el chequeo de peso deja de exceptuar contacto: todas las páginas pesan menos de 20 KiB de JS inicial.
- `e2e/rutas.ts`: quedan solo portada, en-portada y las legales.
- Se **borran** `tests/planes.test.ts`, `tests/contacto.test.ts` y `tests/formulario.test.tsx`, que solo prueban lo retirado.
- `tests/paginas.test.ts` y `tests/rutas.test.ts` se ajustan a las páginas que quedan.

Tests existentes de Laravel, archivo por archivo:
- `tests/Feature/Contacto/ContactoTest.php`: cada `it` que hace GET a `/contacto` o `/en/contact` pasa a comprobar el 301 con el `Location` del mapa; cada `it` que hace POST al formulario web se borra. Se agrega uno: `post('/contacto', [...])` responde 405 y no crea ningún mensaje de contacto.
- `tests/Feature/Contacto/CupoDeContactoTest.php`:
  - `:83-93` y `:95-113` (los dos `it` del formulario Blade): se BORRAN. Solo prueban el controlador retirado; pasados a la API, uno repetiría `:52-64` y el otro pasaría en vacío porque la API encola el correo y el `beforeEach` hace `Queue::fake()`.
  - `:115-127`: dos `postJson('/api/v1/publico/contacto', …)` completos, el primero 202 y el segundo 429, con `Mail::assertNothingSent()`. Si la API responde otro estado de éxito, se usa el que asevera `tests/Feature/ApiPublica/ContactoPorLaApiTest.php`.
  - Los demás `it` no cambian.
- El controlador del formulario web de contacto (el de `routes/web.php:202-214`) queda sin rutas y se borra, salvo que `git grep` muestre otro uso.
- `tests/Feature/Asistente/WidgetDelFaqTest.php`:
  - `:37` y `:44` (`/asistente` 404 y 503 con la feature apagada o caída): pasan a 301 con `Location` `https://next-ia.cl/asistente`, porque la redirección vive fuera del grupo de la feature.
  - `:62` y `:76` (`/asistente` 200): pasan a la misma aserción de 301.
  - `:50-53` (tarjeta del asistente en `/`): pasa a comprobar que la portada NO trae la tarjeta.
  - `:117` y `:140` (`from('/asistente')`): no cambian.
  - `:144` (`get('/asistente')->assertSee('Error:', false)`): pasa a `assertStatus(301)` con `Location` `https://next-ia.cl/asistente`. Se pierde el error en texto sin JavaScript (mismo efecto ya declarado para César).
- `tests/Feature/Contacto/BordeDeLosCamposTest.php`: se borra el `it` de `:11-25` (lee la vista retirada); el de `:27` se queda.
- `tests/Feature/Sitio/PortadaTest.php`: se reescribe contra la portada nueva (`<h1>` «La empresa detrás de Next-IA.», ids `inicio`, `hefesto`, `lineas` y `confianza`, sin enlaces a rutas retiradas).
- `tests/Feature/Sitio/SitioStudioTest.php`: el dataset de `:54-63` queda en `['/', '/en']` más las páginas legales (los 301 los cubre `RedireccionesComercialesTest`).
- `tests/Feature/Sitio/SitioStudioTest.php` y `SitioRedisenoTest.php`: se borran SOLO los `it` que aseveran bloques retirados (plataforma, estudio, planes, proyectos, proceso, preguntas, contacto, integraciones, experiencia). Se quedan los de forja, `scene-fallback`, botón de movimiento, paleta, CSP y cabeceras, ajustando solo literales de marca («Hefesto Studio» → «Hefesto»).
- `tests/Feature/Sitio/CacheDeLaPortadaTest.php` y `PaletaHefestoStudioTest.php`: no cambian, salvo literales de marca o de texto de la portada.
- Cualquier otro test de `tests/Feature/Sitio/*` que visite una ruta retirada pasa a comprobar su 301.
- Barrido obligatorio: `git grep -nE "/(plataforma|estudio|precios|contacto|preguntas|como-trabajamos|asistente)['\"/?]|en/(platform|studio|pricing|contact|faq|how-we-work)|sitio\.(en\.)?(plataforma|estudio|precios|contacto)" -- tests e2e frontend-astro/e2e frontend-astro/tests`. Cada coincidencia que haga GET a una ruta retirada pasa a probar su 301 (PHP) o se reescribe sobre `/` (e2e, donde no hay `_redirects`); `POST /asistente/faq` y `/api/v1/publico/contacto` no cuentan. En particular, `e2e/tests/sitio.spec.ts:45` cambia `/plataforma` por `/legal/privacidad`.
- No cambian los tests del backend de mensajes: `MensajesDeContactoTest`, `ExportarMensajesDeContactoTest`, `SuprimirMensajesDeContactoTest`, `IndiceDeCorreo*` y `Admin/MensajesDeContactoPanelTest`. El modelo, el panel y la exportación se quedan.

Contrato:

`resources/redirecciones-comerciales.json`, literal (igual a `docs/matriz-ecosistema-hefesto.md`):

```json
{
    "/plataforma": "https://next-ia.cl/plataforma",
    "/en/platform": "https://next-ia.cl/plataforma",
    "/precios": "https://next-ia.cl/precios",
    "/en/pricing": "https://next-ia.cl/precios",
    "/preguntas": "https://next-ia.cl/preguntas",
    "/en/faq": "https://next-ia.cl/preguntas",
    "/asistente": "https://next-ia.cl/asistente",
    "/estudio": "https://sitios.next-ia.cl/estudio/",
    "/en/studio": "https://sitios.next-ia.cl/estudio/",
    "/como-trabajamos": "https://sitios.next-ia.cl/estudio/",
    "/en/how-we-work": "https://sitios.next-ia.cl/estudio/",
    "/contacto": "https://sitios.next-ia.cl/estudio/",
    "/contacto/enviado": "https://sitios.next-ia.cl/estudio/",
    "/en/contact": "https://sitios.next-ia.cl/estudio/",
    "/en/contact/sent": "https://sitios.next-ia.cl/estudio/"
}
```

- Destinos conciliados con `~/ai-worktrees/hefesto-express/docs/matriz-ecosistema-sitios.md` (agente de Next-IA Sitios): Sitios usa canónica con `/` final y solo planifica `/`, `/estudio/` (branding, MVP, etapas y formulario de alcance) y `/precios/`; por eso `/como-trabajamos` y `/contacto` van a `/estudio/`. `/precios` sigue a `https://next-ia.cl/precios` (su contenido principal son los planes de la plataforma); el agente de Sitios propone `https://sitios.next-ia.cl/precios/`: lo decide César (D9) y, si cambia, se cambia SOLO el JSON.
- `validar` acepta una entrada solo si se cumple todo esto; si no, lanza `InvalidArgumentException`:
  - `desde` casa con `#^/[a-z0-9/-]+$#` y no termina en `/`;
  - `desde` no es `/en` ni empieza por `/ingresar`, `/recuperar-clave`, `/registro`, `/app`, `/api`, `/admin`, `/consola`, `/legal`, `/.well-known`, `/oauth`, `/herramientas`, `/verificar-mfa`, `/livewire`, `/asistente/`, `/correo`, `/cuenta`, `/logout`, `/up`, `/internal`, `/webhooks`, `/maquetas`, `/storage` ni `/build` (no puede desviar el ingreso, la API ni lo legal). `escribir-estaticos.mjs` usa la misma lista;
  - `parse_url($hacia)` tiene `scheme === 'https'` y `host` exactamente `next-ia.cl` o `sitios.next-ia.cl`;
  - no trae `user`, `pass`, `port`, `query` ni `fragment`;
  - `path` no es vacío ni `/`.
- Laravel:
  - `RedireccionesComerciales::cargar()` se registra en `routes/sitio.php`, dentro del grupo `sitio` (sin sesión) y **fuera** de cualquier middleware de feature. Cada entrada se registra con `Route::get($desde, RedireccionComercialController::class)->defaults('hacia', $hacia)`.
  - El controlador responde `redirect()->away($hacia.($q !== '' ? '?'.$q : ''), 301)` con `$q = (string) $request->server->get('QUERY_STRING', '')`: la query cruda, en su orden. `getQueryString()` no sirve porque normaliza y ordena las claves; el test usa el orden `utm_source, utm_medium, x`, que el ordenamiento alteraría.
  - Con y sin `/` final, el router resuelve igual; el test lo prueba.
- Astro:
  - `dist/_redirects` lleva dos líneas por entrada, `<desde> <hacia> 301` y `<desde>/ <hacia> 301`, en el orden del JSON.
  - Según la documentación de Pages (context7), las redirecciones se aplican aunque exista un asset, y el destino puede ser absoluto.
  - Que Pages reenvíe la query no está en su documentación: se verifica con `curl` tras desplegar (pendiente de César, ver la matriz).
- SEO:
  - `/sitemap.xml`, tanto en Blade como en Astro, lista solo las cuatro páginas.
  - `robots.txt` de producción trae `Sitemap: <origen>/sitemap.xml`. Ya lo hace `escribir-estaticos.mjs:90` en modo live; en Laravel se comprueba con test.
  - Cada página que queda tiene `<link rel="canonical">` absoluto a sí misma, nunca a next-ia.cl. `DireccionCanonicaTest` sigue verde.
- `git grep -nE "Idioma::ruta\('(plataforma|estudio|precios|contacto)'|sitio\.(en\.)?(plataforma|estudio|precios|contacto)|asistente\.pagina"` sobre `app resources routes` queda vacío.

Tests (primero).

`tests/Feature/Sitio/ValidacionDeRedireccionesTest.php` (en `Feature`, porque `tests/Pest.php:20-22` solo arranca Laravel ahí y `cargar()` usa `resource_path()`):

```php
<?php

use App\Support\Sitio\RedireccionesComerciales;

it('acepta el mapa versionado', function () {
    expect(RedireccionesComerciales::cargar())->toHaveCount(15);
});

it('rechaza destinos que abrirían una redirección abierta', function (string $hacia) {
    RedireccionesComerciales::validar(['/plataforma' => $hacia]);
})->throws(InvalidArgumentException::class)->with([
    'https://next-ia.cl.evil.com/x',
    'https://next-ia.cl@evil.com/x',
    '//evil.com/x',
    'http://next-ia.cl/x',
    'https://next-ia.cl:8443/x',
    'https://next-ia.cl/',
    'https://next-ia.cl',
    'https://next-ia.cl/x?a=1',
    'javascript:alert(1)',
]);

it('rechaza orígenes mal formados', function (string $desde) {
    RedireccionesComerciales::validar([$desde => 'https://next-ia.cl/x']);
})->throws(InvalidArgumentException::class)->with(['plataforma', '/plataforma/', '/../x', '/PLATAFORMA', '']);

it('ninguna entrada del mapa pisa otra ruta GET del portal', function () {
    $rutas = collect(app('router')->getRoutes()->getRoutes());
    foreach (array_keys(RedireccionesComerciales::cargar()) as $desde) {
        $mismas = $rutas->filter(fn ($r) => in_array('GET', $r->methods(), true) && '/'.ltrim($r->uri(), '/') === $desde);
        expect($mismas)->toHaveCount(1, $desde)
            ->and($mismas->first()->getActionName())->toContain('RedireccionComercialController');
    }
});

it('no deja que el mapa pise rutas vivas', function (string $desde) {
    RedireccionesComerciales::validar([$desde => 'https://next-ia.cl/x']);
})->throws(InvalidArgumentException::class)->with([
    '/en', '/ingresar', '/recuperar-clave', '/registro', '/app', '/app/mi-sistema', '/api/v1/publico/contacto',
    '/admin', '/consola', '/legal/privacidad', '/oauth/authorize', '/herramientas', '/asistente/faq',
    '/correo', '/cuenta', '/logout', '/up', '/internal/health', '/webhooks/flow', '/maquetas',
]);
```

`tests/Feature/Sitio/RedireccionesComercialesTest.php`:

```php
<?php

use App\Support\Sitio\RedireccionesComerciales;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\File;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('app.url', 'https://sistema.ejemplo.cl');
    config()->set('sitio.dominios_indexables', ['sistema.ejemplo.cl']);
    Cache::forget('sitio:sitemap');
});

dataset('rutas comerciales', fn () => collect(json_decode(
    (string) file_get_contents(dirname(__DIR__, 3).'/resources/redirecciones-comerciales.json'), true, flags: JSON_THROW_ON_ERROR,
))
    ->flatMap(fn ($hacia, $desde) => [
        "$desde" => [$desde, $hacia],
        "$desde/" => [$desde.'/', $hacia],
    ])->all());

it('el dataset es el mismo mapa que carga la aplicación', function () {
    expect(json_decode((string) file_get_contents(base_path('resources/redirecciones-comerciales.json')), true))
        ->toBe(RedireccionesComerciales::cargar());
});

it('responde 301 con Location exacto', function (string $desde, string $hacia) {
    // $this->get() recorta la barra final (prepareUrlForRequest); la variante con barra pasa por el kernel directo.
    $r = str_ends_with($desde, '/')
        ? \Illuminate\Testing\TestResponse::fromBaseResponse($this->app->make(\Illuminate\Contracts\Http\Kernel::class)->handle(\Illuminate\Http\Request::create('http://localhost'.$desde)))
        : $this->get($desde);
    $r->assertStatus(301);
    expect($r->headers->get('Location'))->toBe($hacia);
})->with('rutas comerciales');

it('conserva la query string y las UTM', function (string $desde, string $hacia) {
    $r = $this->get($desde.'?utm_source=boletin&utm_medium=correo&x=1');
    $r->assertStatus(301);
    expect($r->headers->get('Location'))->toBe($hacia.'?utm_source=boletin&utm_medium=correo&x=1');
})->with('rutas comerciales');

it('no hay bucles ni redirección a la raíz', function () {
    $propio = parse_url((string) config('app.url'), PHP_URL_HOST);
    foreach (RedireccionesComerciales::cargar() as $desde => $hacia) {
        $host = parse_url($hacia, PHP_URL_HOST);
        $camino = (string) parse_url($hacia, PHP_URL_PATH);
        expect($host, $desde)->toBeIn(['next-ia.cl', 'sitios.next-ia.cl'])
            ->and($host, $desde)->not->toBe($propio)
            ->and($camino, $desde)->not->toBeIn(['', '/']);
    }
});

it('lo corporativo sigue en pie', function (string $ruta) {
    $this->get('https://sistema.ejemplo.cl'.$ruta)->assertOk();
})->with(['/', '/en', '/legal/terminos', '/legal/privacidad', '/ingresar', '/robots.txt', '/sitemap.xml']);

it('la portada Blade es la tesis, sin nada comercial', function () {
    $html = $this->get('/')->assertOk()->getContent();

    expect($html)->toContain('La empresa detrás de Next-IA.')
        ->toContain('>Gobernanza</dt>')
        ->toContain('https://sitios.next-ia.cl')
        ->and(substr_count($html, '<h1'))->toBe(1)
        ->and(substr_count($html, 'data-movimiento'))->toBe(1)
        ->and($html)->toContain('<meta name="description" content="Hefesto es la empresa de software detrás de Next-IA');
    foreach (['/plataforma', '/estudio', '/precios', '/contacto', '/preguntas', '/como-trabajamos'] as $viejo) {
        expect($html, $viejo)->not->toContain('href="'.$viejo.'"')->not->toContain('href="https://sistema.ejemplo.cl'.$viejo.'"');
    }
    expect($html)->not->toMatch('/<form\b[^>]*action="[^"]*contact/i');
});

it('el sitemap lista solo lo que queda', function () {
    $xml = $this->get('https://sistema.ejemplo.cl/sitemap.xml')->assertOk()->getContent();
    preg_match_all('#<loc>https://sistema\.ejemplo\.cl([^<]*)</loc>#', $xml, $m);
    $caminos = collect($m[1])->map(fn ($c) => ($c === '' || $c === '/') ? '/' : rtrim($c, '/'))->sort()->values()->all();

    expect(array_values(array_diff($caminos, ['/legal/subencargados'])))
        ->toBe(collect(['/', '/en', '/legal/privacidad', '/legal/terminos'])->sort()->values()->all());
});

it('robots apunta al sitemap y las páginas que quedan tienen canonical propio', function () {
    expect($this->get('https://sistema.ejemplo.cl/robots.txt')->assertOk()->getContent())->toContain('Sitemap: ');

    foreach (['/', '/en', '/legal/privacidad'] as $ruta) {
        $html = $this->get('https://sistema.ejemplo.cl'.$ruta)->assertOk()->getContent();
        expect($html, $ruta)->toMatch('#<link rel="canonical" href="https://sistema\.ejemplo\.cl'.preg_quote($ruta === '/' ? '' : $ruta, '#').'/?"#')
            ->and($html, $ruta)->not->toMatch('#rel="canonical" href="https://(sitios\.)?next-ia\.cl#');
    }
});

it('el backend vivo no se tocó', function () {
    expect(route('asistente.faq', absolute: false))->toBe('/asistente/faq')
        ->and(File::exists(resource_path('catalog/estudio.json')))->toBeTrue()
        ->and(app('router')->getRoutes()->getByName('asistente.pagina'))->toBeNull();
});
```

Ajustes permitidos sobre este test:
- Si `robots.txt` de Laravel no trae `Sitemap:` hoy, se agrega en `BuscadoresController::robots`.
- Si el canonical real tiene otra forma (comillas u orden de atributos), se ajusta SOLO la regex a la forma que fija `tests/Feature/Sitio/DireccionCanonicaTest.php`.

`frontend-astro/tests/redirecciones.test.ts`:

```ts
import { readFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';
import { describe, expect, it } from 'vitest';
import { archivoDe, DIST } from './ayuda-dist';

const MAPA = JSON.parse(
    readFileSync(fileURLToPath(new URL('../../resources/redirecciones-comerciales.json', import.meta.url)), 'utf8'),
) as Record<string, string>;
const lineas = (): string[] => readFileSync(`${DIST}_redirects`, 'utf8').split('\n').map((l) => l.trim()).filter(Boolean);

describe('redirecciones comerciales del sitio Astro', () => {
    for (const [desde, hacia] of Object.entries(MAPA)) {
        it(`${desde} → ${hacia} con 301, con y sin barra final`, () => {
            expect(lineas()).toContain(`${desde} ${hacia} 301`);
            expect(lineas()).toContain(`${desde}/ ${hacia} 301`);
        });
        it(`${desde} ya no es una página del build`, () => {
            expect(archivoDe(desde)).toBeNull();
        });
    }

    it('cada línea va a un dominio de Next-IA, nunca a la raíz ni al propio sitio', () => {
        for (const linea of lineas()) {
            expect(linea).toMatch(/^\/[a-z0-9/-]+\/? https:\/\/(sitios\.)?next-ia\.cl\/[a-z0-9-]+[a-z0-9/-]* 301$/u);
            expect(new URL(linea.split(' ')[1] ?? '').host).not.toMatch(/hefesto-studio\.cl$/u);
        }
    });

    it('el sitemap no lista ninguna ruta del mapa', () => {
        const xml = readFileSync(`${DIST}sitemap.xml`, 'utf8');
        for (const desde of Object.keys(MAPA)) expect(xml).not.toMatch(new RegExp(`<loc>[^<]*${desde.replace(/[/-]/g, '\\$&')}/?</loc>`));
    });

    it('la portada y las páginas legales siguen en el build', () => {
        for (const ruta of ['/', '/en', '/legal/privacidad', '/legal/terminos']) expect(archivoDe(ruta), ruta).not.toBeNull();
    });
});
```

Verificación:
- Rojo: `bash $S/verificar.sh hefesto-portada-ingreso 4 --rojo 'tools/dev/test-aislado.sh portada-ingreso tests/Feature/Sitio/ValidacionDeRedireccionesTest.php tests/Feature/Sitio/RedireccionesComercialesTest.php 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ failed" /tmp/pi.log'`
- Suite PHP completa, no solo Sitio: `bash $S/verificar.sh hefesto-portada-ingreso 4 'tools/dev/test-aislado.sh portada-ingreso 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/pi.log && grep -qE "[0-9]+ passed" /tmp/pi.log'`
- Astro: `bash $S/verificar.sh hefesto-portada-ingreso 4 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx vitest run && npm run check'`
- Sin referencias a lo retirado: `bash $S/verificar.sh hefesto-portada-ingreso 4 '! git grep -nE "Idioma::ruta\((\x27|\")(plataforma|estudio|precios|contacto)|sitio\.(en\.)?(plataforma|estudio|precios|contacto)|asistente\.pagina" -- app resources routes'`
- `bash $S/verificar.sh hefesto-portada-ingreso 4 'cd frontend-astro && npx playwright test e2e/sitio.e2e.ts'`, después de estos cambios en `e2e/sitio.e2e.ts` (los únicos permitidos):
  - `:80-96`: la cabecera tiene 4 enlaces (`#hefesto`, `#lineas`, `#confianza` e ingresar) y ninguno se parte en dos líneas.
  - `:98-130`: `/precios` y `/en/pricing` pasan a `/` y `/en`; el cambio de idioma se prueba entre `/` y `/en`.
  - `:132-140`: `/plataforma` pasa a `/`.
  - `:142-158` (pestañas) y `:193-218` (formulario de contacto): se borran.
  - `:160-171`: se reescribe sobre `/`: sin JavaScript se ven el `<h1>`, la tesis (`<dl>`), las dos líneas y la ruta de confianza.

## Tarea 5: pantallas de ingreso con la marca Hefesto

Archivos:
- `resources/views/components/cuenta/layout.blade.php`.
- La hoja que compila el sitio (`resources/css/sitio.css`, o la que cargue `@vite` en el layout): solo clases.
- Test nuevo `tests/Feature/Auth/MarcaDelIngresoTest.php`.

Contrato. El layout de cuenta deja de usar `<x-sitio.cabecera />` y `<x-sitio.pie />` y pasa a tener:
- **Franja de marca.** `<div aria-hidden="true" class="franja-marca">` de 5 px, en tres bandas `#dd7f4b`, `#44566c` y `#eab02c`. `aria-hidden` va antes de `class`.
- **Escritorio (≥ 1024 px).**
  - Panel izquierdo de 460 px, fondo `#1b252b` y texto `#e9e1db`.
  - Contiene `<a href="{{ \App\Support\Sitio\Idioma::ruta('portada') }}">` con `<img src="/imagenes/sitio/hefesto-logo.webp" alt="Hefesto" width="232" height="232">`.
  - Debajo, «Software con oficio.» y «Tu cuenta para entrar a Next-IA y a Next-IA Sitios.» en `#c4bbb3`.
  - Al pie del panel, «Por ahora el ingreso está abierto solo para fundadores.».
  - Columna derecha con el contenido, de 400 px de ancho máximo y centrada.
- **Móvil.** Banda `#1b252b` con un enlace a la portada que contiene `<img src="/imagenes/sitio/hefesto-logo-128.webp" alt="Hefesto" width="56" height="56">`, «Hefesto» y «Software con oficio.».
- **Pie mínimo** bajo el formulario: «Privacidad» (`/legal/privacidad`) y «Términos» (`/legal/terminos`).
- **Se conservan** «Saltar al contenido», `<main id="contenido" tabindex="-1">`, el `<h1>` con `$titulo`, el `role="status"` de `session('estado')`, `noindex` y la ausencia de JavaScript.
- Next-IA aparece solo como texto, sin logo ni color propio.
- Campos y botón principal de al menos 48 px de alto.
- Los textos de error no cambian.

Test (primero), `tests/Feature/Auth/MarcaDelIngresoTest.php`:

```php
<?php

use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', false);
    config()->set('seguridad.ingreso_duracion_minima_us', 0);
});

it('el ingreso lleva la marca Hefesto con el logo real', function (string $ruta) {
    $html = $this->get(route($ruta))->assertOk()->getContent();

    expect($html)
        ->toContain('src="/imagenes/sitio/hefesto-logo.webp"')
        ->toContain('alt="Hefesto"')
        ->toContain('Software con oficio.')
        ->toContain('Saltar al contenido')
        ->toContain('id="contenido"')
        ->toContain('href="/legal/privacidad"');
})->with(['ingresar', 'cuenta.recuperar']);

it('Next-IA aparece solo como texto, nunca como logo', function () {
    $html = $this->get(route('ingresar'))->getContent();

    expect($html)->not->toMatch('/<img[^>]+next-ia/i')
        ->and($html)->not->toMatch('/<svg[^>]*aria-label="[^"]*Next-IA/i');
});

it('la franja de marca es decorativa', function () {
    expect($this->get(route('ingresar'))->getContent())->toMatch('/<div[^>]+aria-hidden="true"[^>]*class="[^"]*franja-marca/i');
});

it('el error de credenciales sigue siendo genérico', function () {
    $this->post(route('ingresar.intentar'), ['email' => 'nadie@ejemplo.cl', 'password' => 'equivocada-123456'])
        ->assertSessionHasErrors(['email' => 'Correo o contraseña incorrectos.']);
});
```

Verificación:
- Rojo: `bash $S/verificar.sh hefesto-portada-ingreso 5 --rojo 'tools/dev/test-aislado.sh portada-ingreso tests/Feature/Auth/MarcaDelIngresoTest.php 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ failed" /tmp/pi.log'`
- Verde: `bash $S/verificar.sh hefesto-portada-ingreso 5 'tools/dev/test-aislado.sh portada-ingreso tests/Feature/Auth 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/pi.log && grep -qE "[0-9]+ passed" /tmp/pi.log'`
- `bash $S/verificar.sh hefesto-portada-ingreso 5 'npm run build'`

## Tarea 6: MFA en tuteo y página 429 propia

Archivos:
- `resources/views/livewire/verificar-mfa.blade.php:30` y `app/Livewire/VerificarMfa.php:200`.
- Nuevo `resources/views/errors/429.blade.php`.
- `resources/views/components/cuenta/layout.blade.php`: prop `panel`.
- Test nuevo `tests/Feature/Auth/TextosDelIngresoTest.php`.

Contrato:
- MFA:
  - `:30` queda «así que no generamos uno nuevo. Revisa ese correo o pide otro con el botón de abajo.»
  - `:200` queda `"Demasiados intentos. Espera {$resultado->segundosDeEspera} segundos antes de volver a probar."`
  - Ningún otro texto del MFA cambia.
- Página 429. Sirve a todos los `throttle`, no solo al ingreso:
  - Usa `<x-cuenta.layout titulo="Demasiados intentos" :panel="false">`. Esta tarea agrega al layout la prop `panel` (por defecto `true`); con `false` se pintan la franja, el logo enlazado y el pie mínimo, sin «Tu cuenta para entrar…» ni «…solo para fundadores».
  - Con `role="status"`, dice «Hubo demasiados intentos seguidos. Espera un momento y vuelve a intentarlo.».
  - Si existe `$exception->getHeaders()['Retry-After']`, agrega «Podrás intentarlo de nuevo en N segundos.», con N igual a ese valor pasado por `(int)`.
  - Trae un enlace «Volver al inicio» a `Idioma::ruta('portada')`.
  - No menciona cuentas, correos ni el ingreso.

Test (primero), `tests/Feature/Auth/TextosDelIngresoTest.php`:

```php
<?php

use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Route;

it('el MFA no usa voseo', function () {
    $vista = File::get(resource_path('views/livewire/verificar-mfa.blade.php'));
    $componente = File::get(app_path('Livewire/VerificarMfa.php'));

    expect($vista.$componente)->not->toMatch('/(?<!\p{L})(Revisá|pedí|Esperá|probá|ingresá)(?!\p{L})/u')
        ->and($vista)->toContain('Revisa ese correo o pide otro con el botón de abajo.')
        ->and($componente)->toContain('Demasiados intentos. Espera {$resultado->segundosDeEspera} segundos antes de volver a probar.');
});

it('el 429 tiene página propia, genérica, en español y con la espera', function () {
    Route::middleware(['web', 'throttle:1,1'])->get('/_prueba-429', fn () => 'ok');

    $this->get('/_prueba-429')->assertOk();
    $respuesta = $this->get('/_prueba-429');

    $respuesta->assertStatus(429)
        ->assertSee('Demasiados intentos')
        ->assertSee('Hubo demasiados intentos seguidos. Espera un momento y vuelve a intentarlo.')
        ->assertSee('Volver al inicio')
        ->assertDontSee('Too Many Requests')
        ->assertDontSee('Tu cuenta')
        ->assertDontSee('fundadores')
        ->assertDontSee('contraseña');
    expect($respuesta->getContent())->toMatch('/Podrás intentarlo de nuevo en \d+ segundos\./u');
});
```

Antes de cambiar el código, comprobar que el primer test queda en **rojo** contra el código actual.

Verificación:
- Rojo: `bash $S/verificar.sh hefesto-portada-ingreso 6 --rojo 'tools/dev/test-aislado.sh portada-ingreso tests/Feature/Auth/TextosDelIngresoTest.php 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ failed" /tmp/pi.log'`
- Verde: `bash $S/verificar.sh hefesto-portada-ingreso 6 'tools/dev/test-aislado.sh portada-ingreso tests/Feature/Auth tests/Feature/CodigoDeRescateTest.php tests/Feature/CampoDelSegundoFactorTest.php 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/pi.log && grep -qE "[0-9]+ passed" /tmp/pi.log'`

## Verificación de interfaz (Tareas 2 a 6)

- Astro (sin servidor Laravel): en `frontend-astro/e2e/sitio.e2e.ts`, una prueba «portada: capturas» guarda `page.screenshot({ fullPage: true })` de `/` en 1440×900 y 390×844, claro y oscuro, en `.superpowers/minimax/hefesto-portada-ingreso/capturas/astro-<ancho>-<tema>.png`. Pertenece a la Tarea 3 y corre con su grep «portada: ».
- Blade (portada `/`, `/en`, `/ingresar`, `/recuperar-clave`): se agregan esas rutas a la lista de páginas de `e2e/tests/accesibilidad.spec.ts` (axe) y una prueba de capturas equivalente a la de Astro para `/` y `/ingresar` en `e2e/tests/`.  El stack del checkout principal monta el checkout PRINCIPAL, no este worktree, así que esa corrida no prueba este código: el constructor escribe las pruebas, NO las cuenta como verde desde el worktree y anota `PENDIENTE: e2e Blade en CI tras publicar` en `bloqueo.md`. Se verifican en GitHub con `ci-github.sh` cuando el coordinador publique.
- La 429 se cubre con su test Pest (Tarea 6); no va en e2e.

## Tarea final

- `bash $S/verificar.sh hefesto-portada-ingreso final 'tools/dev/test-aislado.sh portada-ingreso 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/pi.log && grep -qE "[0-9]+ passed" /tmp/pi.log'`
- `bash $S/verificar.sh hefesto-portada-ingreso final 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx vitest run && npm run check && node scripts/comprobar-bundle-inicial.mjs dist'`
- `bash $S/verificar.sh hefesto-portada-ingreso final 'vendor/bin/pint --format agent $(git diff --name-only --diff-filter=AM origin/develop -- "*.php") && git diff --exit-code -- "*.php"'`
- PHPStan nivel 8 y las suites en GitHub los corre el coordinador con `ci-github.sh` después de publicar, no el constructor.
- `bash $S/verificar.sh hefesto-portada-ingreso final 'red-team-fuzzer .'`
- `bash $S/verificar.sh hefesto-portada-ingreso final 'universal-pattern-detector --with-semgrep .'`
- Al terminar: `git checkout -- resources/js/consola/types/typescript-transformer-manifest.json` si cambió. Nada de push.

## Correcciones de la ronda 6 (prevalecen sobre el resto del plan)

1. **`pie.derechos` (Tarea 1).** Entra en «Claves existentes que cambian»: `'© :anio Hefesto Studio'` → `'© :anio Hefesto'`
   (es y en), en la migración `2026_12_11_000100_…` con la regla «solo si sigue el valor viejo», y en
   `corporativo-contenido.test.ts`: `expect(mapa.get('pie.derechos')?.texto).not.toMatch(/Studio/)`.
2. **`tests/Feature/Landing/LandingTest.php` (Tarea 4).** Se autoriza tocarlo: el `it` de `:41-50` se reescribe contra
   la portada nueva (`<h1>` y enlaces legales); los `it` de `:68-128` se borran (sus 301 los cubre
   `RedireccionesComercialesTest`); los datasets de `:52-66`, `:130-138` y `:140-144` quedan en
   `['sitio.portada', 'sitio.legal.terminos', 'sitio.legal.privacidad']`. Regla general: todo test fuera de las
   carpetas listadas que asevere contenido viejo de `/` se reescribe contra la portada nueva; barrido obligatorio
   `git grep -nE "Forjamos tu|Quiero mi sistema|#planes|\.dashboard" -- tests e2e` (debe quedar vacío).
3. **e2e Blade (Tarea 4).** `e2e/tests/sitio.spec.ts`: `:64` queda solo `['portada','/']`; `:119-133` se reescribe
   con «La empresa detrás de Next-IA.», `dl`, `#lineas`, `#confianza` y `.scene-fallback`; `:135-140` busca el enlace
   «Ingresar»; `:158-167` se borra. `e2e/tests/asistente.spec.ts` se borra (y su proyecto en
   `e2e/playwright.config.ts`, si existe), declarado en el informe para César. Siguen como `PENDIENTE` en CI.
4. **`WidgetDelFaqTest` (Tarea 4).** Los `it` de `:62` y `:76` se reescriben completos: el primero hace
   `post('/asistente/faq', ['pregunta' => '¿Hay periodo de prueba gratis?', 'cf-turnstile-response' => 'x'])->assertOk()`
   y conserva sobre esa respuesta las aserciones del formulario; el segundo comprueba `no-store` y
   `challenges.cloudflare.com` en la misma respuesta POST. El 301 de `/asistente` va en un `it` aparte.
5. **`PortadaController` (Tarea 4).** Se quitan `CatalogoPublico` y `$planes` (`:26-36`), se conserva `conEtag`.
   Test nuevo: con `FakeRegistryReader->fallarCon(...)`, `/` responde con `Cache-Control` público y `ETag`. Si
   `CacheDeLaPortadaTest` asevera la degradación de `/`, se permite cambiar esa aserción.
6. **`MarcaDelIngresoTest` (Tarea 5).** Sobre `/ingresar`: `->toContain('Por ahora el ingreso está abierto solo para fundadores.')`,
   `->toContain('Tu cuenta para entrar a Next-IA y a Next-IA Sitios.')` y `->toContain('src="/imagenes/sitio/hefesto-logo-128.webp"')`.
7. **Forja encendida (e2e).** Antes de la segunda `boundingBox`:
   `await expect(page.locator('#forge-scene')).toHaveClass(/is-ready/, { timeout: 8000 })`. Sin WebGL en el entorno,
   `PENDIENTE: forja sin WebGL` en `bloqueo.md`, nunca verde.
8. **Sin hex en vistas (Tarea 5).** Los colores pasan a `--hs-tinta`, `--hs-papel`, `--hs-papel-2`, `--hs-franja-1..3`
   en `resources/css/hefesto-identidad.css`, usados desde clases de `resources/css/sitio/studio.css`. Test:
   `expect($html)->not->toMatch('/#[0-9a-f]{6}/i')` sobre el cuerpo del layout.
9. **Enlaces fuera del sitio (Tarea 4).** Cada uso fuera del sitio público se reemplaza por la URL absoluta del
   destino leída con `RedireccionesComerciales::cargar()[$desde]`, nunca escrita a mano. Barrido adicional:
   `git grep -nE "['\"](/plataforma|/precios|/estudio|/contacto)['\"]" -- app resources/views resources/js` (vacío).
10. **Build antes del e2e de la Tarea 2.** El comando antepone `cd frontend-astro && PUBLIC_API_MODE=mock npm run build &&`.
11. **Migrador (Tarea 1).** El test PHP siembra las cinco claves (`meta.nombre`, `meta.titulo_portada`,
    `meta.descripcion`, `nav.inicio_marca`, `pie.derechos`) con su valor viejo en `es` y `en`, asevera las cinco
    nuevas y un caso de fila editada a mano que no se pisa.
12. **Prefijos protegidos.** Semántica de segmento: `$desde === $p || str_starts_with($desde, $p.'/')`, lista sin
    barras finales; `/asistente` sale de la lista y se valida aparte con `str_starts_with($desde, '/asistente/')`.
    `escribir-estaticos.mjs` copia la misma regla. Dataset de rechazo: `/upx` → aceptado, `/up/x` → rechazado (PHP y JS).

## Fuera de alcance

- OIDC/SSO, rol fundador, consentimiento, selector y cierre de sesión único: plan `hefesto-sso-oidc`.
- Cambiar los textos de error del ingreso, la recuperación o el MFA, salvo los dos del voseo.
- Cerrar `/registro` (D8 de la spec) y el texto legal definitivo sobre la Ley 21.719 (D7): los decide César.
- Escribir el contenido comercial en Next-IA o Next-IA Sitios: lo hacen sus repos (spec §7).
- Logo, video o captura de Next-IA Sitios: no existen y no se inventan.
- Borrar backend:
  - el que usan pedidos o Flow: `resources/catalog/estudio.json`, `routes/app.php:83-160` y `routes/api-cliente.php:72-79`;
  - la API pública `routes/api-publica.php`, incluido `POST /api/v1/publico/contacto`;
  - `POST /asistente/faq` y sus controladores;
  - el modelo, el panel y la exportación de mensajes de contacto;
  - las claves viejas de `lang/{es,en}/sitio.php`.
- Hashear `two_factor_code` (R7 de la spec).
- Push, PR, merge y despliegue.
- **Parada antes de desplegar (marca del `.env`).** César confirma que `SITIO_NOMBRE` (o `APP_NAME`) de producción produce «Hefesto». Ningún agente lee el `.env`.
- **Parada antes de desplegar.** Correr las migraciones y `SiteContentSeeder` en producción y comprobar con `curl` que `/api/v1/publico` publica `corporativo.titulo` y `meta.nombre` = «Hefesto»; sin eso, el Astro en modo `live` sale con la marca vieja o sin los textos nuevos.
- **Parada antes de desplegar la Tarea 4.** Cada destino de la matriz debe responder 200 al comprobarlo con `curl -sI`, porque un 301 queda guardado en navegadores y buscadores. César exigió 301, no 302: la compuerta va en la publicación, no en el código.

PLAN_LISTO
