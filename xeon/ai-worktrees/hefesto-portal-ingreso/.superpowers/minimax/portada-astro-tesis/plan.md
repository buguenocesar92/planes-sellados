# Plan: portada Astro «de qué se trata Hefesto» (tesis, ecosistema, confianza) con animación progresiva

## Correcciones 11-dic

- Nuevo «Paso 0»: rebasar la rama del worktree sobre el `develop` actual (entraron la #65, cookie `hf-tema`/`data-hf-theme`, y la #71, dependencias de Astro) antes de la Tarea 1; el lock de `frontend-astro` se regenera con `npm install`, nunca a mano.
- Líneas del diagnóstico re-verificadas en `develop` (92704f5, 11-dic): `sitio.ts:30-50` (`aplicarTema`), `sitio.js:84` (emite `hefesto:tema`), `forja.js:214,328` y `package.json:31,35` siguen donde el plan dice; la forja lee `data-tema`, no `data-hf-theme`, así que la #65 no cambia el contrato.
- La forja encendida tiene lugar de prueba definido: la e2e de la forja corre en un `describe` propio con Chromium y WebGL por software (SwiftShader); si aun así no hay WebGL, queda PENDIENTE DE CONFIRMAR la decisión de César (CI de GitHub para el Astro, que hoy no existe, o aceptarlo por escrito).
- Nuevo paso del release: en modo `live`, las claves `corporativo.*` solo llegan a producción si se corre `SiteContentSeeder` (los workflows `desplegar.yml`/`migrar.yml` solo migran, verificado). Lo hace quien publica, no el constructor.
- Las frases que son promesas públicas de operación (revisión antes de publicar, registro de cada acción, islas propias, datos mínimos) quedan marcadas para que César las valide junto con D7 antes de publicar; el build no se detiene por eso.

Sub-plan 2 de 4 del plan bloqueado `hefesto-portada-ingreso` (ronda 6). César aprobó partirlo (brief del 11-dic).
Orden: `portada-marca-textos` (se construye antes que este) → **`portada-astro-tesis`** → `portada-sitemap-canonical` → `portada-redirecciones-301`.
Recoge las correcciones 7 y 10 de la ronda 6. Las Tareas 1 a 3 de abajo son las Tareas 1 a 3 del plan original, con estos cambios:
- La Tarea 1 ya NO toca `meta.*`, `nav.*` ni `pie.derechos`, ni crea la migración de marca: eso lo hizo `portada-marca-textos`.
- Esta parte NO retira páginas, NO toca rutas Laravel ni Blade, NO toca el sitemap. Las páginas Astro comerciales (`/plataforma`, `/precios`…) siguen existiendo hasta `portada-redirecciones-301`; solo dejan de estar enlazadas desde la portada, la cabecera y el pie.
- Donde el texto copiado mencione la «Tarea 4», «Tarea 5» o «Tarea 6», se refiere a los otros sub-planes; aquí no se hace.

- Repo `hefesto-portal` (Hefesto, personal). Worktree `~/ai-worktrees/hefesto-portal-ingreso`, rama `feature/hefesto-ingreso-sso`.
- Requisitos de César (2026-12-10): hefesto-studio.cl SOLO explica la tesis tecnológica (de qué se trata Hefesto, motor, seguridad, gobernanza, ecosistema) y da el ingreso. Sin precios, catálogo ni cotización. Herramientas e IA van a Next-IA (`next-ia.cl`); webs, MVPs y estudio, a Next-IA Sitios (`sitios.next-ia.cl`).
- Restricción del repo: la animación usa **Motion** (`motion` ^13). GSAP, anime.js y AOS prohibidos. three.js ya se usa (`resources/js/sitio/forja.js`).

## Datos de cliente: no

## Docker permitido

Solo para `tools/dev/test-aislado.sh` (Pest en `docker run --rm` con base propia). Ningún otro uso de Docker; no se levantan ni reinician contenedores.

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
19. `Cabecera.astro:92` y `:101` tienen el CTA «Conversemos» a `ruta('estudio')`; el menú móvil está en `:94-108`. `Pie.astro:34-51` pinta `pie.ley`, `pie.persona`, `pie.servicios`, `pie.derechos` y `pie.lema`. `dist.test.ts:83` busca claves crudas solo en `(?:hero|nav|pie|planes|paginas|consulta|meta)`. `dist.test.ts:154-157` usa `seccion(es, 'proyectos')`; `:193-214` prueba páginas interiores.
20. `forja.js:214,328` escuchan `hefesto:tema` en `window`; el portal lo emite en `window` (`resources/js/sitio.js:84`).
16. En modo `live` el Astro lee los textos de `/api/v1/publico` (la base que llena `SiteContentSeeder`). `frontend-astro/src/scripts/sitio.ts:30-50` (`aplicarTema`) no emite `hefesto:tema`, que `forja.js` escucha para cambiar de color.
21. (11-dic) Verificado en `develop` 92704f5, ya con la #65 y la #71: las líneas citadas en 4, 16, 19 y 20 siguen en su lugar. La #65 hace que Laravel escriba `data-hf-theme` en el `<html>` desde la cookie `hf-tema` (`app/Support/Tema/TemaDelAnfitrion.php`); el Astro no la usa, y `forja.js:41-42` decide el color con `document.documentElement.dataset.tema`, que es lo que pone `aplicarTema` del Astro. El contrato de tema de este plan no cambia. La rama del worktree puede estar atrasada: por eso el Paso 0.
22. (11-dic) Ningún workflow de `.github/workflows/` corre `frontend-astro` (ni Vitest ni Playwright): la CI de GitHub hoy solo corre las e2e del portal (`e2e/`). `desplegar.yml` y `migrar.yml` corren `migrate`, nunca `db:seed`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son textos, componentes de vista y un módulo de animación portado tal cual; no hay tres variantes de un mismo comportamiento ni un acoplamiento probado que desarmar.

## Convenciones de verificación (todas las tareas)

- Commits por tarea con `git commit --only -- <rutas>`, en español, sin atribución a IA. Dependencias Astro: `cd frontend-astro && npm ci` una vez antes de la primera verificación.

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


## Paso 0: rebasar sobre el develop actual (antes de la Tarea 1)

- En el worktree, con el árbol limpio: `git fetch origin && git rebase origin/develop`. Si hay conflictos, `git rebase --abort`, se anota en `bloqueo.md` qué archivos chocan y no se sigue (no se resuelven conflictos a ciegas).
- Después del rebase se vuelve a comprobar, con `grep -n`, que las líneas citadas en el Diagnóstico (puntos 4, 16, 19 y 20) siguen apuntando a lo mismo. Si alguna se corrió, se ubica por su contenido y se anota la línea nueva en el commit de la tarea que la toca; si el contenido ya no existe, `bloqueo.md`.
- `frontend-astro/package-lock.json` (la #71 lo cambió): en la Tarea 3 se regenera con `npm install three@0.186.1 motion@^13.2.0` sobre el lock ya rebasado; nunca se edita ni se fusiona a mano.
- Registro: `bash $S/verificar.sh portada-astro-tesis 0 'git merge-base --is-ancestor origin/develop HEAD'`.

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


(Las claves `meta.*`, `nav.inicio_marca` y `pie.derechos` ya cambiaron en `portada-marca-textos`; esta tarea no las toca ni crea migraciones.)

Reglas de los textos:
- No se promete nada que la política de privacidad no diga: ningún «según la Ley 21.719» ni lista de derechos. La mención legal la valida César (D7 de la spec).
- Promesas públicas de operación: `que_es_texto` («lo revisamos antes de publicarlo», «lo podemos auditar y responder por él»), `tesis_seguridad_texto` («revisión de cada cambio antes de publicarlo»), `tesis_gobernanza_texto` («Cada acción queda registrada»), `paso_islas_texto` («Cada sistema corre aislado en servidores que administramos») y `paso_datos_texto` («Pedimos lo mínimo necesario…»), en los dos idiomas. Se construyen con estos textos, pero no se publican hasta que César los valide junto con D7.
  PENDIENTE DE CONFIRMAR: César valida (o reescribe) esas cinco claves antes del release. Si cambia alguna, se edita `lang/{es,en}/sitio.php`, se regeneran los fixtures y se ajusta la aserción literal de `usa los textos aprobados en español` si toca `tesis_gobernanza_texto`.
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

});
```

Verificación:
- Rojo: `bash $S/verificar.sh portada-astro-tesis 1 --rojo 'cd frontend-astro && npx vitest run tests/corporativo-contenido.test.ts'`
- Verde: `bash $S/verificar.sh portada-astro-tesis 1 'php frontend-astro/scripts/generar-fixtures.php && cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx vitest run tests/corporativo-contenido.test.ts tests/fixtures.test.ts tests/contenido.test.ts tests/voz.test.ts'`
- `bash $S/verificar.sh portada-astro-tesis 1 'tools/dev/test-aislado.sh portada-ingreso tests/Feature/Sitio 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/pi.log && grep -qE "[0-9]+ passed" /tmp/pi.log'`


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
- Rojo: `bash $S/verificar.sh portada-astro-tesis 2 --rojo 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx vitest run tests/portada-corporativa.test.ts'`
- Verde: `bash $S/verificar.sh portada-astro-tesis 2 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx vitest run tests/portada-corporativa.test.ts tests/dist.test.ts tests/corporativo-contenido.test.ts tests/voz.test.ts && npm run check'`
- `bash $S/verificar.sh portada-astro-tesis 2 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx playwright test e2e/sitio.e2e.ts --grep "(/|/en) en (claro|oscuro):"'`: axe sin violaciones en la portada en español e inglés, clara y oscura, en escritorio, bajo la CSP real. El proyecto de Playwright es solo `chromium` de escritorio; el móvil lo cubren las pruebas de desborde existentes y la de área táctil de la Tarea 3.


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
- Rojo: `bash $S/verificar.sh portada-astro-tesis 3 --rojo 'cd frontend-astro && npx vitest run tests/movimiento.test.ts tests/guardas-forja.test.ts tests/bundle-inicial.test.ts'`
- Verde: `bash $S/verificar.sh portada-astro-tesis 3 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx vitest run tests/movimiento.test.ts tests/guardas-forja.test.ts tests/bundle-inicial.test.ts tests/portada-corporativa.test.ts tests/dist.test.ts && node scripts/comprobar-bundle-inicial.mjs dist && npm run check'`
- `bash $S/verificar.sh portada-astro-tesis 3 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx playwright test e2e/sitio.e2e.ts --grep "portada: "'`. Las seis pruebas nuevas (incluida «portada: capturas») se titulan «portada: …»; «No tests found» es rojo.


Capturas (de «Verificación de interfaz» del plan original): en `frontend-astro/e2e/sitio.e2e.ts`, una prueba «portada: capturas» guarda `page.screenshot({ fullPage: true })` de `/` en 1440×900 y 390×844, claro y oscuro, en `.superpowers/minimax/portada-astro-tesis/capturas/astro-<ancho>-<tema>.png`. Pertenece a la Tarea 3 y corre con su grep «portada: ».

## Correcciones de la ronda 6 que aplican aquí (prevalecen sobre el texto copiado)

1. **Build antes del e2e de la Tarea 2 (corrección 10).** El comando e2e de la Tarea 2 es:
   `bash $S/verificar.sh portada-astro-tesis 2 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx playwright test e2e/sitio.e2e.ts --grep "(/|/en) en (claro|oscuro):"'`.
2. **Forja encendida (corrección 7), con mejora progresiva honesta.** La prueba «portada: encender la forja no mueve el diseño» primero mide si el navegador tiene WebGL:
   `const webgl = await page.evaluate(() => { const c = document.createElement('canvas'); return !!(c.getContext('webgl2') || c.getContext('webgl')); });`
   - Con WebGL: antes de la segunda `boundingBox`, `await expect(page.locator('#forge-scene')).toHaveClass(/is-ready/, { timeout: 8000 })`; el resto de aserciones igual.
   - Sin WebGL: asevera `not.toHaveClass(/is-ready/)` y que `img.scene-fallback` está visible; conserva las aserciones de tamaño, CLS y desborde; y agrega `test.info().annotations.push({ type: 'pendiente', description: 'forja sin WebGL' })`.
   - Si la corrida del entorno trae esa anotación (el Playwright del Xeon suele no tener WebGL), el constructor anota `PENDIENTE: forja sin WebGL` en `bloqueo.md`. No cuenta como prueba de la forja encendida.
   - **Dónde se prueba la forja encendida (11-dic).** Esta prueba va sola en `test.describe('portada: forja', () => { test.use({ launchOptions: { args: ['--use-angle=swiftshader', '--enable-unsafe-swiftshader'] } }); … })` dentro de `e2e/sitio.e2e.ts`: Chromium con WebGL por software (SwiftShader, que trae el propio Chromium de Playwright), en un worker aparte, sin tocar `playwright.config.ts` ni las demás pruebas. El título sigue empezando por «portada: », así que entra en el grep de la Tarea 3. Si con eso la prueba detecta WebGL, la rama «con WebGL» es la que se registra como prueba de la forja encendida.
   - PENDIENTE DE CONFIRMAR: si aun con SwiftShader el Xeon no da WebGL, César decide entre (a) un job de GitHub Actions para `frontend-astro` (hoy ningún workflow lo corre; sería otro plan) o (b) aceptar por escrito que la forja encendida no se prueba en automático y se revisa a mano en el preview. Mientras no decida, la forja encendida queda como `PENDIENTE` en el reporte, nunca como verde.
3. **Marca en toda la página.** El `it` de `portada-corporativa.test.ts` con `not.toMatch(/hefesto studio/iu)` ya puede quedar verde: `pie.derechos` y la marca del pie y la cabecera cambiaron en `portada-marca-textos`. Si aún apareciera «Hefesto Studio» en `/`, viene de un componente viejo que la portada ya no debe incluir.
4. **Tests existentes del Astro: permiso explícito.** Además de los cambios de `dist.test.ts` listados en la Tarea 2, se permite en `frontend-astro/e2e/sitio.e2e.ts` SOLO `:80-96`: la cabecera de escritorio pasa a 4 enlaces (`#hefesto`, `#lineas`, `#confianza` e ingresar) y ninguno se parte en dos líneas. Si una prueba existente de `frontend-astro/tests/*` o `frontend-astro/e2e/*` asevera un enlace de la cabecera o del pie que esta tarea quita (`/plataforma`, «Conversemos», `pie.ley|persona|servicios|lema`), se cambia SOLO esa aserción al enlace nuevo equivalente; se lista cada cambio en el commit. Las pruebas que visitan directamente páginas comerciales siguen igual (las páginas aún existen).
5. **Ninguna regla del plan original sobre Blade aplica aquí.** La portada Blade (`/` en Laravel) no se toca en este sub-plan.

## Tarea final

- `bash $S/verificar.sh portada-astro-tesis final 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx vitest run && npm run check && node scripts/comprobar-bundle-inicial.mjs dist'`
- `bash $S/verificar.sh portada-astro-tesis final 'cd frontend-astro && PUBLIC_API_MODE=mock npm run build && npx playwright test e2e/sitio.e2e.ts'`
- `bash $S/verificar.sh portada-astro-tesis final 'tools/dev/test-aislado.sh portada-ingreso 2>&1 | tee /tmp/pi.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/pi.log && grep -qE "[0-9]+ passed" /tmp/pi.log'`
- `bash $S/verificar.sh portada-astro-tesis final 'tools/dev/test-aislado.sh portada-ingreso --pint && git diff --exit-code -- "*.php"'`
- `bash $S/verificar.sh portada-astro-tesis final 'red-team-fuzzer .'`
- `bash $S/verificar.sh portada-astro-tesis final 'universal-pattern-detector --with-semgrep .'`
- Al terminar: `git checkout -- resources/js/consola/types/typescript-transformer-manifest.json` si cambió. Nada de push.

## Paso del release (no lo hace el constructor)

- En modo `live` el Astro lee `/api/v1/publico`, que sale de `site_contents`. Las claves `corporativo.*` nuevas solo existen ahí si, después de desplegar el portal, se corre `php artisan db:seed --class=SiteContentSeeder --force` en producción. Es idempotente (`firstOrNew`: solo crea las filas que faltan y no pisa lo editado en el panel). Los workflows de despliegue no lo corren (solo `migrate`), así que va como paso explícito del release, antes de publicar el Astro en `live`.
- Antes de ese release, César valida las promesas públicas de la Tarea 1 junto con D7 (ver el PENDIENTE DE CONFIRMAR de la Tarea 1).
- Si se publica el Astro sin sembrar, la portada mostraría claves crudas: `dist.test.ts:83` solo lo detecta en modo `mock`.

## Fuera de alcance

- Marca en `meta.*`, `nav.*`, `pie.derechos`: `portada-marca-textos`.
- Sitemap, robots y canonical: `portada-sitemap-canonical`.
- Borrar páginas Astro o Blade, 301, portada Blade, `routes/*`, `LandingTest`, `e2e/tests/*`: `portada-redirecciones-301`.
- Pantallas de ingreso, MFA en tuteo y 429 (Tareas 5 y 6 del original): sub-plan aparte, no esta noche.
- Texto legal definitivo sobre la Ley 21.719 (D7) y `/registro` (D8): César.
- Logo, video o captura de Next-IA Sitios: no existen y no se inventan.
- Push, PR, merge y despliegue (los hace el arquitecto).

PLAN_LISTO
