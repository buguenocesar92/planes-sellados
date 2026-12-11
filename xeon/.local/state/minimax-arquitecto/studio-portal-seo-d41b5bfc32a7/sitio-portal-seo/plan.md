# Plan: portada sin dominios kraftdo, «Ingresar» → «Próximamente» y SEO real (hefesto-studio-docker)

Rama `bugfix/claude-sitio-portal-seo` (worktree `~/ai-worktrees/studio-portal-seo`) desde `origin/main` a4ef8b0.
Sitio Astro 7 SSG publicado por Cloudflare Pages desde `main` (build `npm run build`); `dist/` está versionado y los
tests DOM (`scripts/test-*.cjs`, jsdom) leen `dist/`, así que cada tarea reconstruye y commitea su parte de `dist/`.

Sellado con `ARQ_CRITICA_PLAN=0`: la crítica de planes de la skill es solo DeepSeek, sin saldo (1-dic). No es zona
sensible (texto público, un botón deshabilitado y archivos SEO; no toca auth real, datos, secretos ni infraestructura).
Cambio de alcance del coordinador incorporado en la Tarea 2: el botón «Ingresar» NO se quita, pasa a «Próximamente»
deshabilitado; el diálogo de acceso sí se quita.

## Reglas de aislamiento (obligatorias)

- Prohibido docker/podman, inspeccionar contenedores o procesos ajenos, leer `.env` (no existe en este worktree; si
  aparece, no abrirlo), entornos o credenciales ajenas. No definir `HEFESTO_API_URL`: el build usa el fallback local.
- Prohibido editar a mano `verificacion.txt` y cambiar los tests de aceptación de este plan para que pasen.
- Lo pesado (`npm ci`, `npm run build`, `npm test`, `npm run check` y los tests jsdom) va por
  `~/bin/carga-segura sitio-portal-seo -- <cmd>`; nunca definir `CARGA_MAX*` ni usar nice/ionice.
- Commits con `git commit --only -- <rutas>`, mensaje en español, sin `Co-Authored-By` ni atribución a IA.
- `npm run build` regenera TODO `dist/`. Tras cada build: `git status --short dist public` y commitear SOLO las rutas
  de la lista «dist permitido» de la tarea. Cualquier otra diferencia de `dist/` (zips de `dist/plantillas/downloads`,
  `_astro/*` con hash nuevo que nadie referencia, `dist/proyectos/ordenia/**`, etc.) se descarta con
  `git checkout -- <ruta>` / `git clean -fd -- dist/<ruta>` y se anota en `bloqueo.md`. Nunca commitear nada de Ordenia.
- No tocar los archivos del carril `exposicion-interna`: `docs/HANDOFF-MAESTRO-ECOSISTEMA.md`, `scaffolding-kit/`,
  `src/lib/hefesto-scaffolding.ts`, `tests/hefesto-scaffolding.test.ts`, `modules/plantillas/scripts/package.py`,
  `scripts/build-kraftdo.py`, la línea 131 de `content/kraftdo.json`. Única excepción coordinada: la línea 7 de
  `scripts/test-unified.cjs` (ver Tarea 2, paso 0), con el cambio idéntico al de ese carril.
- `src/data/studio-fragments.json` es un JSON de una línea por clave. Editarlo SOLO con un script Python que haga
  `json.load`, reemplazos exactos de cadena (`assert old in valor` antes de cada `replace`, una sola aparición salvo que
  el plan diga otra cosa) y `json.dumps(obj, ensure_ascii=False, indent=2)` SIN salto de línea final (así el
  round-trip es byte a byte idéntico; comprobado). Guardar ese script en `.superpowers/minimax/sitio-portal-seo/`
  (no en el repo) para poder reaplicarlo si hay conflicto con el PR de Ordenia.
- Si algo es imposible, escribirlo en `.superpowers/minimax/sitio-portal-seo/bloqueo.md` y seguir con lo independiente.

## Preparación (sin commit)

1. `~/bin/carga-segura sitio-portal-seo -- npm ci`.
2. Línea base: `~/bin/carga-segura sitio-portal-seo -- npm test` y anotar en `bloqueo.md` qué falla ANTES de tocar nada.
   Se espera que `scripts/test-unified.cjs` falle en la línea 7 (compara `dist/legal/*` con el commit raíz `aa16c39`,
   pero privacidad y protección de datos cambiaron por la Ley 21.855) y posiblemente en la línea 5 (compara los
   `<script>` con el commit raíz). Es preexistente; se resuelve en la Tarea 2, paso 0.
3. Deriva del build: `~/bin/carga-segura sitio-portal-seo -- npm run build` sobre el árbol limpio, luego
   `git status --short dist` y anotar en `bloqueo.md` la lista de archivos que cambian sin haber tocado nada (esa
   deriva nunca se commitea). Restaurar con `git checkout -- dist && git clean -fd -- dist`.

## Diagnóstico

Dominios kraftdo (regex `kraftdo\.(cl|com|dev|app)\b|//[^/"'\s]*kraftdo`, comprobada con `git grep -P` sobre
`dist src content scripts`; sin falsos positivos):
- `src/data/studio-fragments.json:8` (`sections.proyectos`): `<div class="kraftdo-links">` con `https://kraftdo.cl/`
  («kraftdo.cl ↗») y `https://app.kraftdo.cl/` («Visitar plataforma ↗»). Se publica en `dist/index.html:176`.
- `content/kraftdo.json:9-10`: `urls.website = https://kraftdo.cl/`, `urls.platform = https://app.kraftdo.cl/`.
  Los consume `src/components/studio/KraftdoPage.astro:139` (hero, «Visitar KraftDo ↗»), `:351` («Conocer KraftDo ↗»),
  `:354` («Entrar a la plataforma ↗») → `dist/proyectos/kraftdo/index.html:63,439,442`; y
  `src/lib/hefesto-scaffolding.ts:420` (`url: kraftdo.urls.website`, archivo excluido) → `src/pages/casos/[slug].astro:54`
  ya protege con `{item.url && (...)}` → `dist/casos/kraftdo/index.html:36` («Sitio en vivo ↗»).
  `getKraftdoCase` (`hefesto-scaffolding.ts:384-400`) toma `urls` siempre del JSON local (la API remota solo pisa
  `stack/features/integrations`), y el tipo exige `website: string; platform: string` (`:82-84`): por eso se dejan
  las claves con `""` en vez de borrarlas (sin tocar el archivo excluido).
- La primera regex del coordinador `//[^"' ]*kraftdo` daría falsos positivos con las URLs propias
  (`https://hefesto-studio.cl/proyectos/kraftdo/` en `sitemap-0.xml`, og:image) y `kraftdo\.cl` sin `\b` con
  `kraftdo.client` (`hefesto-scaffolding.ts:414`). Se usa la versión acotada al host: `//[^/"'\s]*kraftdo` y `\b`.
- `scripts/build-kraftdo.py` (generador antiguo de `dist/proyectos/kraftdo`, hoy lo genera Astro) no contiene URLs
  kraftdo literales; lee `d['urls']` del JSON. Excluido de este carril (ver Fuera de alcance).

Login (todo en `src/data/studio-fragments.json`, publicado en `dist/index.html`):
- `head_inner` (`dist:59`): regla `.login-open{background:transparent;border:0;min-height:42px}`.
- `header_html` (`dist:128`): `<button class="nav-link login-open">Ingresar</button>` dentro de
  `<nav class="desktop-nav ...">`; (`dist:132`) `<button class="login-open text-left">Ingresar a la plataforma</button>`
  dentro de `#mobile-nav`.
- `after_main` (`dist:432`): `<dialog id="login-dialog">` con botones Google/GitHub (`.social-login`), `#login-form`,
  `#login-status` y `#open-client-demo` («Ver demostración del portal»).
- Scripts que lo referencian (todos en IIFE): `dist:575` (`['config-dialog','project-dialog','login-dialog','client-dialog'].forEach`
  → `getElementById` null → TypeError si se quita el diálogo), `:578` (`.login-open` → abre `login-dialog`), `:588-589`
  (`login-form`/`login-dialog` → TypeError), `:593` (`open-client-demo` → TypeError), `:655` (`.social-login`, inocuo
  pero muerto), `:696` (script `hefesto-bilingual`: el concepto «portal» hace `document.querySelector('.login-open').click()`
  y `open-client-demo.click()` → TypeError). El diálogo `client-dialog` (demo «Mi sistema», `dist:433`) solo se alcanza
  por `open-client-demo`; se conserva y se abre directamente desde «Probar el flujo» del concepto portal.
- Asistente (`dist:645`, script `#hefesto-assistant`): respuesta «En “Ingresar” puedes explorar una demostración del
  portal. La autenticación real aún no está conectada…». Diccionario EN (`dist:660`, `hefesto-bilingual`) con
  `"Ingresar"`, `"Ingresar a la plataforma"`, esa respuesta, `"Tu espacio en Hefesto."`, `"Continuar con Google"`,
  `"Continuar con GitHub"`, `"Ver demostración del portal"`, los dos `"Google|GitHub aún no está conectado…"` y el de
  `login-status`. La traducción recorre nodos de texto y `aria-label/title/placeholder/alt` (`dist:667-668`).
- Contraste del rótulo (calculado, WCAG): hereda `.nav-link` `#c2c4ba` sobre `#101110` = 10,72:1 (oscuro) y
  `#46523e` sobre `#f4f2eb` = 7,39:1 (claro); en el menú móvil hereda `--ink` (16,52:1 / 13,68:1; `button{color:inherit}`).
  Área táctil: `min-height:42px` ≥ 24. Se cumple sin cambiar el diseño, a condición de no añadir `opacity` ni color.
- `scripts/test-unified.cjs:5` exige que cada `<script>` del commit raíz siga idéntico en `dist/index.html`; al editar
  `hefesto-enhancements`, `hefesto-assistant` y `hefesto-bilingual` ese test cambia (ajuste en la Tarea 2, para el
  arquitecto). `:7` está roto desde la Ley 21.855 (preexistente).

SEO:
- `astro.config.mjs:8`: `sitemap()` sin opciones → `dist/sitemap-index.xml` + `dist/sitemap-0.xml` (63 `<loc>`).
- `/legal/*` falta porque `src/pages/legal/[slug]/index.html.ts` es un endpoint (`GET`), y `@astrojs/sitemap` solo
  incluye páginas. Slugs locales: `src/data/legal/*.html` (6, mismo listado que `hefesto-scaffolding.ts:493`).
- `/plantillas/` falta porque la copia `scripts/sync-collection.py` corre DESPUÉS de `astro build`.
- No existen `public/robots.txt` ni `sitemap.xml`; Pages sirve la portada como fallback (verificado en vivo en el
  inventario `~/Dev/reports/personal/hefesto-studio-estatico-urls-20261201.md`).
- Del inventario (215 HTML) son publicables: `/`, 6 `/legal/*`, 3 `/proyectos/*`, 3 `/casos/*`, 8 `/soluciones/*`,
  48 `/rubros/*` y `/plantillas/` = 70. NO van al sitemap: `/plantillas/thumbs/*.html` (144) y
  `/plantillas/packs/*/preview-*.html` (288), que son fragmentos para iframes, ni `/plantillas/demo.html`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? Sí, Observer (solo Tarea 2; las Tareas 1 y 3 no).
Patrón: Observer — regla de conveniencia: «usa el patrón cuando los cambios en el estado de un objeto puedan
necesitar cambiar otros objetos y el conjunto de objetos sea desconocido de antemano o cambie dinámicamente».
Enlace oficial: https://refactoring.guru/es/design-patterns/observer

- Tarea 2: **Observer** (evento `hefesto-open-client-demo` en `window`): el script bilingüe deja de pulsar botones de
  otro IIFE (acoplamiento por DOM que hoy lanza TypeError si falta el botón) y emite un evento; el IIFE que posee los
  diálogos se suscribe y abre `client-dialog`. Regla de conveniencia (Refactoring Guru, Observer: «usa el patrón
  cuando los cambios en el estado de un objeto puedan necesitar cambiar otros objetos y el conjunto de objetos sea
  desconocido de antemano o cambie dinámicamente»): aquí el emisor no debe conocer el DOM del otro IIFE.
  Enlace oficial: https://refactoring.guru/es/design-patterns/observer
- Tarea 3: sin patrón GoF; se extiende la integración existente por configuración (`customPages`) en vez de duplicar
  un generador de sitemap, y `sitemap.xml` es una copia del índice que genera la propia integración.
- Tarea 1: no aplica (borrado de enlaces y render condicional).

## Tarea 1: sin URLs a dominios kraftdo

Test de aceptación (crear tal cual) `scripts/test-sin-dominio-kraftdo.cjs`:

```js
const fs=require('fs'),assert=require('assert/strict'),{execFileSync}=require('child_process');
const PROPIO='scripts/test-sin-dominio-kraftdo.cjs';
const BINARIO=/\.(zip|png|jpe?g|webp|avif|gif|ico|woff2?|ttf|otf|pdf|glb|mp4|webm)$/i;
const PATRONES=[/kraftdo\.(cl|com|dev|app)\b/i,/\/\/[^\/"'\s]*kraftdo/i];
const prohibida=t=>PATRONES.some(p=>p.test(t));
// La guarda detecta lo que debe y no confunde las rutas propias del caso de estudio.
for(const t of ['https://app.kraftdo.cl/','https://kraftdo.cl/','kraftdo.cl ↗','//kraftdo.dev/x','https://shop.kraftdo.app','http://www.kraftdo.com'])assert.ok(prohibida(t),t);
for(const t of ['https://hefesto-studio.cl/proyectos/kraftdo/','kraftdo.client','https://www.instagram.com/kraftdonfc/','proyectos/kraftdo/assets/kraftdo-logo.svg'])assert.ok(!prohibida(t),t);
const archivos=execFileSync('git',['ls-files','-z','--','dist','src','content','scripts','public'],{maxBuffer:5e7}).toString().split('\0').filter(Boolean).filter(f=>f!==PROPIO&&!BINARIO.test(f)&&fs.existsSync(f));
const con=[];
for(const f of archivos){const t=fs.readFileSync(f,'utf8');for(const p of PATRONES){const m=t.match(p);if(m){con.push(f+': '+m[0]);break;}}}
assert.deepEqual(con,[],'URLs a dominios kraftdo:\n'+con.join('\n'));
// El caso de estudio KraftDo se conserva (renombrarlo es otro carril).
for(const f of ['content/kraftdo.json','src/pages/proyectos/kraftdo/index.astro','dist/proyectos/kraftdo/index.html','dist/casos/kraftdo/index.html'])assert.ok(fs.existsSync(f),f);
const portada=fs.readFileSync('dist/index.html','utf8');
assert.ok(portada.includes('id="kraftdo"'),'la tarjeta KraftDo sigue en la portada');
assert.ok(portada.includes('class="kraftdo-cta"'),'el enlace al caso de estudio sigue');
assert.ok(!portada.includes('kraftdo-links'),'sin contenedor de enlaces vacío');
for(const f of ['dist/index.html','dist/proyectos/kraftdo/index.html','dist/casos/kraftdo/index.html'])assert.doesNotMatch(fs.readFileSync(f,'utf8'),/href=""/,f+' con href vacío');
const k=JSON.parse(fs.readFileSync('content/kraftdo.json','utf8'));
assert.equal(k.urls.website,'');assert.equal(k.urls.platform,'');assert.match(k.urls.instagram,/^https:\/\/www\.instagram\.com\//);
console.log('PASS: sin URLs a dominios kraftdo en dist/src/content/scripts/public; caso de estudio intacto.');
```

Cambios:
1. `src/data/studio-fragments.json`, clave `sections.proyectos`: quitar el bloque completo
   `<div class="kraftdo-links"><a href="https://kraftdo.cl/" …>kraftdo.cl ↗</a><a href="https://app.kraftdo.cl/" … data-unify-en="Visit platform ↗">Visitar plataforma ↗</a></div>`
   (desde `<div class="kraftdo-links">` hasta su `</div>` inclusive; el `</div>` siguiente cierra `.kraftdo-copy` y se
   queda). Nada más de esa clave cambia (el bloque Ordenia de la misma línea NO se toca).
2. `content/kraftdo.json:9-10`: `"website": ""` y `"platform": ""` (reemplazo de cadena, sin reformatear; la línea
   131 no se toca). Debe seguir siendo JSON válido.
3. `src/components/studio/KraftdoPage.astro`: envolver en `{d.urls.website && ( … )}` los `<a>` de las líneas 139-141
   y 351-353, y en `{d.urls.platform && ( … )}` el de 354-356. En el párrafo de 343-348 cambiar «Descubre KraftDo y
   entra a su plataforma.» → «Descubre KraftDo.» y «Discover KraftDo and visit its platform.» → «Discover KraftDo.»
   (en `data-es`, `data-en` y el texto). Instagram se queda.
4. No tocar `public/kraftdo-feature.css` (las reglas `.kraftdo-links` quedan sin uso; inocuo).
5. Añadir `node scripts/test-sin-dominio-kraftdo.cjs` al final de `test` y de `test:dom` en `package.json`.
6. `~/bin/carga-segura sitio-portal-seo -- npm run build`. dist permitido: `dist/index.html`,
   `dist/proyectos/kraftdo/index.html`, `dist/casos/kraftdo/index.html` (y `dist/_astro/*` solo si uno de esos tres
   HTML referencia el archivo nuevo).

Verificación (en este orden):
- Rojo (antes de los cambios 1-6, con el test ya creado):
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sitio-portal-seo 1 --rojo 'node scripts/test-sin-dominio-kraftdo.cjs'`
  → salida ≠ 0 con `URLs a dominios kraftdo:` listando content/kraftdo.json, dist/index.html, dist/proyectos/kraftdo,
  dist/casos/kraftdo y src/data/studio-fragments.json.
- Verde: `… verificar.sh sitio-portal-seo 1 'node scripts/test-sin-dominio-kraftdo.cjs'` → 0 y `PASS: sin URLs…`.
- `… verificar.sh sitio-portal-seo 1 'node scripts/test-kraftdo.cjs'` → 0.
- `… verificar.sh sitio-portal-seo 1 '~/bin/carga-segura sitio-portal-seo -- npm run check'` → 0.

Commit: `git commit --only -- scripts/test-sin-dominio-kraftdo.cjs package.json src/data/studio-fragments.json content/kraftdo.json src/components/studio/KraftdoPage.astro dist/index.html dist/proyectos/kraftdo/index.html dist/casos/kraftdo/index.html`
con «fix(portada): quita los enlaces a dominios kraftdo» y en el cuerpo el porqué: el nombre está vetado y, si el
dominio vence, cualquiera podría registrarlo y recibir a los visitantes; se añade la guarda.

## Tarea 2: «Ingresar» pasa a «Próximamente» y se quita el diálogo de acceso

Paso 0 (solo si la línea base lo mostró roto): en `scripts/test-unified.cjs:7` reemplazar la comparación con el
commit raíz por exactamente
`for(const p of ['aviso-legal','privacidad','cookies','terminos','accesibilidad','proteccion-datos']){assert.equal(read('dist/legal/'+p+'/index.html'),read('src/data/legal/'+p+'.html'),p);}`
— idéntico al cambio 8 del plan `exposicion-interna`, para que git funda ambos sin conflicto. Nada más en esa línea.

Test de aceptación (crear tal cual) `scripts/test-portada-proximamente.cjs`:

```js
const fs=require('fs'),assert=require('assert/strict'),{execFileSync}=require('child_process'),{JSDOM,VirtualConsole}=require('jsdom');
const BASE='a4ef8b0';
function cargar(html){
  const errores=[],vc=new VirtualConsole();
  vc.on('jsdomError',e=>errores.push(String((e&&e.message)||e)));
  const dom=new JSDOM(html,{url:'https://example.test/',runScripts:'dangerously',pretendToBeVisual:true,virtualConsole:vc,beforeParse(w){
    w.matchMedia=()=>({matches:true,addEventListener(){},removeEventListener(){},addListener(){},removeListener(){}});
    w.IntersectionObserver=class{observe(){}unobserve(){}disconnect(){}};
    w.ResizeObserver=class{observe(){}unobserve(){}disconnect(){}};
    w.HTMLDialogElement.prototype.showModal=function(){this.open=true;};
    w.HTMLDialogElement.prototype.close=function(){this.open=false;this.dispatchEvent(new w.Event('close'));};
    w.HTMLCanvasElement.prototype.getContext=()=>null;
    w.scrollTo=()=>{};w.Element.prototype.scrollIntoView=function(){};
  }});
  return {dom,errores};
}
const base=cargar(execFileSync('git',['show',`${BASE}:dist/index.html`],{maxBuffer:5e7}).toString());
const erroresBase=[...base.errores];base.dom.window.close();
const {dom,errores}=cargar(fs.readFileSync('dist/index.html','utf8'));const w=dom.window,d=w.document;
// Los scripts de la portada cargan sin errores nuevos respecto de main.
assert.deepEqual(errores.filter(e=>!erroresBase.includes(e)),[],'errores nuevos al cargar la portada');
assert.ok(!errores.some(e=>/login|client-demo|social/i.test(e)),'error ligado al acceso');
// Sin diálogo de acceso ni proveedores.
for(const sel of ['.login-open','#login-dialog','#login-form','#login-status','.social-login','#open-client-demo'])assert.equal(d.querySelector(sel),null,sel);
assert.ok(![...d.querySelectorAll('button')].some(b=>/Continuar con (Google|GitHub)|Ver demostración del portal/i.test(b.textContent)),'botones Google/GitHub/demo');
// «Próximamente»: botón deshabilitado, no enlace, no abre diálogos; escritorio y móvil.
const pronto=[...d.querySelectorAll('.portal-soon')];
assert.equal(pronto.length,2,'dos botones Próximamente');
assert.ok(d.querySelector('.desktop-nav .portal-soon'));assert.ok(d.querySelector('#mobile-nav .portal-soon'));
for(const b of pronto){
  assert.equal(b.tagName,'BUTTON');assert.equal(b.getAttribute('type'),'button');
  assert.equal(b.closest('a'),null);assert.ok(!b.hasAttribute('href'));
  assert.equal(b.getAttribute('aria-disabled'),'true');
  assert.match(b.textContent,/Próximamente/);
  b.click();
  assert.deepEqual([...d.querySelectorAll('dialog')].filter(x=>x.open).map(x=>x.id),[],'un click abrió un diálogo');
}
// Contraste y área táctil: la regla no baja color ni opacidad y conserva 42px.
const css=[...d.querySelectorAll('style')].map(s=>s.textContent).join('\n');
const regla=(css.match(/\.portal-soon\{[^}]*\}/)||[''])[0];
assert.ok(regla,'regla .portal-soon');assert.match(regla,/min-height:\s*42px/);
assert.doesNotMatch(regla,/(^|[{;])\s*(opacity|color)\s*:/);
// La demo «Mi sistema» sigue accesible desde el concepto portal.
d.querySelector('.project-open[data-project="portal"]').click();
d.getElementById('project-try').click();
assert.equal(d.getElementById('client-dialog').open,true,'client-dialog desde Probar el flujo');
// Asistente y diccionario: no ofrecen ingresar ni mencionan autenticación.
assert.doesNotMatch(d.getElementById('hefesto-assistant').textContent,/autenticaci[oó]n|Ingresar/i);
const dic=w.hefestoDictionary;assert.ok(dic,'diccionario EN');
for(const [es,en] of Object.entries(dic)){assert.doesNotMatch(es,/autenticaci[oó]n|Ingresar/i,es);assert.doesNotMatch(String(en),/authentication|\bSign in\b/i,es);}
assert.equal(dic['Próximamente'],'Coming soon');
w.hefestoLanguage='en';d.querySelector('[data-language="en"]')?.click();
assert.ok(pronto.every(b=>b.textContent.includes('Coming soon')),'rótulo en inglés');
w.close();
console.log('PASS: Próximamente deshabilitado, sin diálogo de acceso, asistente sin login, sin errores nuevos. Errores base:',erroresBase.length);
```

Cambios (todos en `src/data/studio-fragments.json` con el script Python de las reglas; reemplazos exactos):
1. `head_inner`: `.login-open{background:transparent;border:0;min-height:42px}` →
   `.portal-soon{background:transparent;border:0;min-height:42px;cursor:default}` (sin color ni opacidad).
2. `header_html`: `<button class="nav-link login-open">Ingresar</button>` →
   `<button type="button" class="nav-link portal-soon" aria-disabled="true" aria-label="Portal de clientes: próximamente">Próximamente</button>`;
   `<button class="login-open text-left">Ingresar a la plataforma</button>` →
   `<button type="button" class="portal-soon text-left" aria-disabled="true" aria-label="Portal de clientes: próximamente">Próximamente</button>`.
   (El nombre accesible contiene el texto visible: WCAG 2.5.3.)
3. `after_main`:
   a. Quitar el elemento completo `<dialog id="login-dialog" …>…</dialog>` (desde `<dialog id="login-dialog"` hasta el
      `</dialog>` que precede a `\n  <dialog id="client-dialog"`), dejando intacto `client-dialog`.
   b. `['config-dialog','project-dialog','login-dialog','client-dialog']` → `['config-dialog','project-dialog','client-dialog']`.
   c. Quitar la sentencia `document.querySelectorAll('.login-open').forEach(b=>b.addEventListener('click',()=>open('login-dialog',b)));` con su salto de línea.
   d. Quitar las dos sentencias `document.getElementById('login-form').addEventListener('submit',…);` y
      `document.getElementById('login-dialog').addEventListener('close',…);` (líneas completas, `dist:588-589`).
   e. `document.getElementById('open-client-demo').addEventListener('click',()=>{document.getElementById('login-dialog').close();clientView('tools');open('client-dialog',document.querySelector('.login-open'));});` →
      `window.addEventListener('hefesto-open-client-demo',()=>{clientView('tools');open('client-dialog',document.querySelector('.project-open[data-project="portal"]'));});`
   f. En `hefesto-bilingual` (`dist:696`): `document.querySelector('.login-open').click();document.getElementById('open-client-demo').click();` →
      `window.dispatchEvent(new Event('hefesto-open-client-demo'));`
   g. En `hefesto-assistant`: quitar la sentencia completa `document.querySelectorAll('.social-login').forEach(…);`.
      Reemplazar la respuesta de acceso por
      `'El portal de clientes estará disponible próximamente. No ingreses contraseñas aquí: este asistente no las solicita.'`
      (la regex de la pregunta queda igual).
   h. Diccionario de `hefesto-bilingual`: quitar las entradas `"Ingresar"`, `"Ingresar a la plataforma"`,
      `"Tu espacio en Hefesto."`, `"Continuar con Google"`, `"Continuar con GitHub"`, `"Ver demostración del portal"`,
      `"Google aún no está conectado…"`, `"GitHub aún no está conectado…"`, la del texto de `login-status` («El acceso
      real todavía no está conectado…», si existe) y la de la respuesta antigua del asistente. Añadir
      `"Próximamente": "Coming soon"`, `"Portal de clientes: próximamente": "Client portal: coming soon"` y
      `"El portal de clientes estará disponible próximamente. No ingreses contraseñas aquí: este asistente no las solicita.": "The client portal is coming soon. Do not enter passwords here: this assistant does not ask for them."`.
      El diccionario debe seguir siendo un literal de objeto válido (comas).
   No tocar el comentario `<!-- BLADE: … Conectar autenticación … -->` ni el CSS muerto `.social-login`/`.login-demo`.
4. `scripts/test-unified.cjs:5` (para el arquitecto): el bucle «original script retained» pasa a saltarse los scripts
   cuyo `id` está en `['hefesto-enhancements','hefesto-assistant','hefesto-bilingual']` y, para esos tres, exigir solo
   que exista en `dist/index.html` un `<script>` con el mismo `id`. El resto de scripts sigue exigiéndose idéntico.
   No cambiar ninguna otra aserción de ese archivo (salvo el paso 0).
5. Añadir `node scripts/test-portada-proximamente.cjs` al final de `test` y `test:dom` en `package.json`.
6. `~/bin/carga-segura sitio-portal-seo -- npm run build`. dist permitido: `dist/index.html`.
7. Si al construir el contraste o el área no se pudieran cumplir sin cambiar el diseño (no debería: ver Diagnóstico),
   ocultar ambos botones (quitarlos) y anotarlo en `bloqueo.md`; el test se ajusta solo en ese caso y se dice.

Verificación (en este orden):
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sitio-portal-seo 2 --rojo '~/bin/carga-segura sitio-portal-seo -- node scripts/test-portada-proximamente.cjs'`
  → ≠ 0 (falla en `.login-open`).
- Verde: `… verificar.sh sitio-portal-seo 2 '~/bin/carga-segura sitio-portal-seo -- node scripts/test-portada-proximamente.cjs'` → 0 y `PASS: Próximamente…`.
- `… verificar.sh sitio-portal-seo 2 '~/bin/carga-segura sitio-portal-seo -- node scripts/test-unified.cjs'` → 0.
- `… verificar.sh sitio-portal-seo 2 'node scripts/test-sin-dominio-kraftdo.cjs'` → 0.
- `node -e "JSON.parse(require('fs').readFileSync('src/data/studio-fragments.json','utf8'))"` → 0.

Commit: `git commit --only -- scripts/test-portada-proximamente.cjs scripts/test-unified.cjs package.json src/data/studio-fragments.json dist/index.html`
con «fix(portada): «Ingresar» queda como «Próximamente» hasta abrir el portal» y en el cuerpo: el portal no está
abierto; se quita el diálogo con proveedores no conectados, el asistente deja de ofrecer un ingreso inexistente y se
ajusta test-unified (scripts editados a propósito; legal comparado con su fuente).

## Tarea 3: robots.txt y sitemap.xml reales

Test de aceptación (crear tal cual) `scripts/test-seo.cjs`:

```js
const fs=require('fs'),path=require('path'),assert=require('assert/strict'),{JSDOM}=require('jsdom');
const SITIO='https://hefesto-studio.cl';
const leer=f=>{assert.ok(fs.existsSync(f),'falta '+f);return fs.readFileSync(f,'utf8');};
const noHtml=(t,f)=>assert.doesNotMatch(t.trimStart().slice(0,200),/^(<!doctype html|<html)/i,f+' es HTML');
const robots=leer('dist/robots.txt');noHtml(robots,'robots.txt');
assert.match(robots,/^User-agent:\s*\*$/m);assert.match(robots,/^Allow:\s*\/$/m);
assert.doesNotMatch(robots,/^Disallow:\s*\/\s*$/m);
assert.match(robots,new RegExp('^Sitemap: '+SITIO.replace(/\./g,'\\.')+'/sitemap\\.xml$','m'));
const parse=(t,f)=>{const doc=new JSDOM(t,{contentType:'application/xml'}).window.document;assert.equal(doc.getElementsByTagName('parsererror').length,0,f+' no es XML válido');return doc;};
const idx=leer('dist/sitemap.xml');noHtml(idx,'sitemap.xml');
const di=parse(idx,'sitemap.xml');assert.ok(['urlset','sitemapindex'].includes(di.documentElement.localName));
assert.equal(idx,leer('dist/sitemap-index.xml'),'sitemap.xml = índice de @astrojs/sitemap');
const hijos=[...di.getElementsByTagName('loc')].map(l=>l.textContent.trim());
assert.ok(hijos.length>0);
const locs=[];
for(const h of hijos){assert.ok(h.startsWith(SITIO+'/'),h);const f=path.join('dist',new URL(h).pathname);const t=leer(f);noHtml(t,f);const ds=parse(t,f);assert.equal(ds.documentElement.localName,'urlset');locs.push(...[...ds.getElementsByTagName('loc')].map(l=>l.textContent.trim()));}
for(const u of ['/','/legal/privacidad/','/legal/aviso-legal/','/legal/cookies/','/legal/terminos/','/legal/accesibilidad/','/legal/proteccion-datos/','/plantillas/','/proyectos/kraftdo/','/rubros/cafeteria/','/soluciones/moodle/'])assert.ok(locs.includes(SITIO+u),'falta '+u);
assert.equal(new Set(locs).size,locs.length,'URLs duplicadas');
for(const u of locs){
  const url=new URL(u);
  assert.equal(url.origin,SITIO,'host ajeno: '+u);
  assert.doesNotMatch(u,/chatgpt\.site|localhost|127\.0\.0\.1|\.local\b|\.internal\b|ts\.net|panel\.|xeon|:\d{2,5}\//i,u);
  assert.doesNotMatch(url.pathname,/\/plantillas\/(thumbs|packs)\/|demo\.html$/,'fragmento de iframe: '+u);
  let f=path.join('dist',url.pathname);if(url.pathname.endsWith('/'))f=path.join(f,'index.html');
  assert.ok(fs.existsSync(f),'la URL no existe en dist: '+u);
}
console.log('PASS: robots.txt y sitemap.xml reales;',locs.length,'URLs publicables, todas existentes en dist.');
```

Cambios:
1. Crear `public/robots.txt` (Astro lo copia a `dist/`):
   ```
   User-agent: *
   Allow: /

   Sitemap: https://hefesto-studio.cl/sitemap.xml
   ```
2. `astro.config.mjs`: importar `fs` de `node:fs`; constante `SITE = 'https://hefesto-studio.cl'` usada también en
   `site`; `legalPages` = `fs.readdirSync(new URL('./src/data/legal/', import.meta.url))` filtrado a `*.html`,
   ordenado, mapeado a `${SITE}/legal/<slug>/`; `sitemap({ customPages: [...legalPages, `${SITE}/plantillas/`] })`.
   Comentario de una línea: los legales son endpoints y la biblioteca se copia después del build, por eso la
   integración no los ve. No añadir `filter`/`serialize`.
3. Crear `scripts/seo-postbuild.mjs` (solo `node:fs`): si falta `dist/sitemap-index.xml` o no contiene
   `<sitemapindex`, imprimir el motivo en español y salir 1; copiarlo byte a byte a `dist/sitemap.xml`; si falta
   `dist/robots.txt`, salir 1; imprimir `SEO: dist/sitemap.xml y dist/robots.txt listos.`.
4. `package.json`: `"build": "astro build && python3 scripts/sync-collection.py && node scripts/seo-postbuild.mjs"` y
   añadir `node scripts/test-seo.cjs` al final de `test` y `test:dom`.
5. `public/_redirects`: no se toca (no hace falta redirección: los archivos existen).
6. `~/bin/carga-segura sitio-portal-seo -- npm run build`. dist permitido: `dist/robots.txt`, `dist/sitemap.xml`,
   `dist/sitemap-0.xml`, `dist/sitemap-index.xml` (este último solo si cambió).
   Comprobar que `dist/sitemap-0.xml` tiene 70 `<loc>` (63 actuales + 6 legales + `/plantillas/`); si el número difiere,
   anotar en `bloqueo.md` cuáles sobran o faltan.

Verificación (en este orden):
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sitio-portal-seo 3 --rojo 'node scripts/test-seo.cjs'` → ≠ 0 (`falta dist/robots.txt`).
- Verde: `… verificar.sh sitio-portal-seo 3 'node scripts/test-seo.cjs'` → 0 y `PASS: robots.txt y sitemap.xml reales; 70 URLs…`.
- `… verificar.sh sitio-portal-seo 3 '~/bin/carga-segura sitio-portal-seo -- npm run build'` → 0 (incluye la línea `SEO: … listos.`).
- `… verificar.sh sitio-portal-seo 3 '~/bin/carga-segura sitio-portal-seo -- npm run check'` → 0.

Commit: `git commit --only -- public/robots.txt astro.config.mjs scripts/seo-postbuild.mjs scripts/test-seo.cjs package.json dist/robots.txt dist/sitemap.xml dist/sitemap-0.xml`
(+ `dist/sitemap-index.xml` si cambió) con «feat(seo): robots.txt y sitemap.xml reales con legales y plantillas» y en
el cuerpo: hoy ambas rutas devuelven la portada por el fallback de Pages; los legales (endpoints) y la biblioteca
(copiada tras el build) faltaban en el sitemap.

## Verificación final

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sitio-portal-seo final '<cmd>'`, una entrada
por comando, cada una debe salir 0:
- `node scripts/test-sin-dominio-kraftdo.cjs` (guardián)
- `~/bin/carga-segura sitio-portal-seo -- node scripts/test-portada-proximamente.cjs`
- `node scripts/test-seo.cjs`
- `~/bin/carga-segura sitio-portal-seo -- npm run build`, seguido de `git status --short dist public` vacío salvo la
  deriva preexistente anotada en la Preparación (si el build final cambia algún archivo permitido, falta un commit)
- `~/bin/carga-segura sitio-portal-seo -- npm test`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

## Fuera de alcance

- Renombrar el caso de estudio KraftDo, sus rutas (`/proyectos/kraftdo/`, `/casos/kraftdo/`), archivos, clases CSS
  `kraftdo-*` ni el texto «KraftDo»: es contenido existente; renombrarlo es otro carril. Instagram de KraftDo se queda.
- `scripts/build-kraftdo.py` (carril exposicion-interna; generador antiguo): si alguien lo ejecuta con `urls.website`
  vacío generaría un botón «Visitar KraftDo» con `href=""` en `dist/proyectos/kraftdo`; hoy ese HTML lo produce Astro.
  Avisar al coordinador para que ese carril lo jubile o lo proteja.
- `src/lib/hefesto-scaffolding.ts` (excluido): el tipo sigue declarando `website/platform: string`; no se toca.
- Páginas y enlaces de Ordenia (PR `quitar-enlace-ordenia`). Coordinación de merge: `sections.proyectos` de
  `src/data/studio-fragments.json` es UNA sola línea JSON que contiene a la vez los enlaces KraftDo (Tarea 1) y el
  bloque Ordenia, así que el segundo PR en fusionarse tendrá conflicto en esa línea (y en `dist/index.html` si ambos
  regeneran la portada): resolver reaplicando el script de reemplazos guardado en `.superpowers/` y reconstruyendo.
- `scripts/test-unified.cjs:7`: solo se aplica el cambio idéntico al del carril exposicion-interna; si ese carril
  se fusiona antes, el paso 0 no hace falta.
- Abrir el portal real, autenticación, CSS muerto de login (`.social-login`, `.login-demo`, `.kraftdo-links`), el
  comentario BLADE con «autenticación» (no lo ve el usuario), `noindex` en `/plantillas/thumbs|packs/*`, cabeceras
  `X-Robots-Tag` y la respuesta del asistente sobre integraciones («acceso con Google o GitHub» es una propuesta de
  integración para clientes, no un ingreso a este sitio).
- La deriva de `dist/` que produzca el build sin cambios de fuente (se anota, no se commitea).

PLAN_LISTO
