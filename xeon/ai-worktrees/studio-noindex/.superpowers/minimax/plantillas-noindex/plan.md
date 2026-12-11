# Plan: noindex en los fragmentos de la biblioteca de plantillas (hefesto-studio-docker)

Rama `bugfix/claude-plantillas-noindex` (worktree `~/ai-worktrees/studio-noindex`), que parte de la rama del PR #15
(c0feff7: `public/robots.txt`, sitemap con `customPages` y `scripts/test-seo.cjs`). Sitio Astro 7 SSG publicado por
Cloudflare Pages; `dist/` está versionado y los tests `scripts/test-*.cjs` leen `dist/`.

Sellado con `ARQ_CRITICA_PLAN=0`: la crítica de planes de la skill es solo DeepSeek, sin saldo (1-dic). No es zona
sensible (SEO de páginas públicas: una etiqueta `<meta>` en HTML estático de demostración; no toca auth, datos,
secretos ni infraestructura).

## Reglas de aislamiento (obligatorias)

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

- Prohibido docker/podman, inspeccionar contenedores o procesos ajenos, leer `.env` (no existe en este worktree; si
  aparece, no abrirlo), entornos o credenciales ajenas. No definir `HEFESTO_API_URL`: el build usa el fallback local.
- Prohibido editar a mano `verificacion.txt` y cambiar el test de aceptación de este plan para que pase.
- Lo pesado (`npm ci`, `npm run build`, `npm test`) va por `~/bin/carga-segura plantillas-noindex -- <cmd>`; nunca
  definir `CARGA_MAX*` ni usar nice/ionice.
- Commits con `git commit --only -- <rutas>`, mensaje en español, sin `Co-Authored-By` ni atribución a IA.
- `npm run build` regenera TODO `dist/`. Tras cada build: `git status --short dist public` y commitear SOLO la lista
  cerrada de la Tarea 1. Cualquier otra diferencia (`dist/rubros/**`, `dist/soluciones/**`, `dist/_astro/*` con hash
  nuevo, zips de `dist/plantillas/downloads`, `dist/proyectos/ordenia/**`, etc.) es deriva: NO se commitea, se
  restaura con `git checkout -- <ruta>` / `git clean -fd -- dist/<ruta>` y se anota en `bloqueo.md`.
- No ejecutar el build de la biblioteca (`modules/plantillas`: `npm run build`, `build-design.cjs`,
  `export-packs.cjs`, `package.py`) ni tocar nada bajo `modules/plantillas/`.
- No tocar los archivos del carril `exposicion-interna`: `docs/HANDOFF-MAESTRO-ECOSISTEMA.md`, `scaffolding-kit/`,
  `src/lib/hefesto-scaffolding.ts`, `tests/hefesto-scaffolding.test.ts`, `modules/plantillas/scripts/package.py`,
  `scripts/build-kraftdo.py`, `content/kraftdo.json`.
- Si algo es imposible, escribirlo en `.superpowers/minimax/plantillas-noindex/bloqueo.md` y seguir con lo independiente.

## Preparación (sin commit)

1. `~/bin/carga-segura plantillas-noindex -- npm ci` (el worktree no tiene `node_modules`).
2. Deriva del build sobre el árbol limpio: `~/bin/carga-segura plantillas-noindex -- npm run build`, luego
   `git status --short dist public` y anotar en `bloqueo.md` lo que cambia sin haber tocado nada. Restaurar con
   `git checkout -- dist && git clean -fd -- dist`.

## Diagnóstico

Cadena de generación (comprobada con `git grep`/`git ls-files`):
- `modules/plantillas/scripts/build-design.cjs:19` escribe `modules/plantillas/dist/thumbs/<pack>-<estilo>.html`
  (48 × 3 = 144) con `E.render(p,{},s.id,'web',{thumbnail:true,…})` de `design-engine.js`.
- `modules/plantillas/scripts/export-packs.cjs:13-14` escribe `modules/plantillas/dist/packs/<rubro>/preview-*.html`
  (48 × 6 = 288) con `template-engine.js:12-14`, que delega en `design-engine` (web) o `system-engine` (sistemas).
- `modules/plantillas/dist/demo.html:1` es estático (sin generador); lo usa la galería como iframe
  (`modules/plantillas/dist/app.js:27`). Los thumbs se cargan en iframes en `app.js:7`.
- `<head>` de origen: `modules/plantillas/src/design-engine.js:114` (`<head><meta charset="UTF-8">…`),
  `modules/plantillas/src/system-engine.js:19` (`<head><meta charset="utf-8">…`), `demo.html:1` (igual). Las 433
  copias de `dist/plantillas` cumplen `<head>\s*<meta charset="[^"]*">` (0 excepciones) y ninguna tiene CRLF ni
  `name="robots"`.
- `package.json:11`: `build` = `astro build && python3 scripts/sync-collection.py && node scripts/seo-postbuild.mjs`.
  `scripts/sync-collection.py:5-6` copia TODO `modules/plantillas/dist` → `dist/plantillas` (`copytree`,
  `dirs_exist_ok=True`) y luego reescribe `index.html`, `app.js` y `styles.css` (`:7-14`). Hoy `dist/plantillas`
  solo difiere de `modules/plantillas/dist` en esos tres archivos: thumbs, previews y demo son copias exactas.
- Ambos árboles están versionados (`git ls-files`: 144 thumbs y 288 previews en cada uno); `public/` no contiene
  nada de plantillas.

Dónde inyectar (decisión):
- NO en `design-engine`/`template-engine`: el mismo `E.render` produce la descarga HTML que se entrega al cliente
  (`modules/plantillas/dist/app.js:54`, botón `#html-download`) y `package.py:31-32` empaqueta `modules/plantillas/dist`
  en los ZIP de descarga. Un `noindex` ahí acabaría en los sitios que publique el cliente. Tampoco en
  `build-design.cjs`/`export-packs.cjs` por lo mismo (sus salidas van a los ZIP).
- SÍ en `scripts/sync-collection.py`, el paso que publica la biblioteca en el sitio: corre en cada `npm run build`
  después del `copytree`, así que una regeneración de la biblioteca nunca pierde el `noindex` en `dist/` y la fuente
  del cliente queda limpia. Los 433 HTML versionados de `dist/plantillas` se actualizan corriendo el build.

SEO actual:
- `public/robots.txt:1-4`: `User-agent: *`, `Allow: /`, `Sitemap: …`; sin `Disallow` (correcto: un `Disallow`
  impediría a los buscadores leer el `noindex`).
- `astro.config.mjs:17`: `customPages` solo agrega legales y `/plantillas/`; `scripts/test-seo.cjs:23` ya exige que
  ningún `<loc>` sea `thumbs|packs|demo.html`. `dist/sitemap-index.xml` → `dist/sitemap-0.xml`.
- `package.json:15-16`: `test:dom` y `test` encadenan `node scripts/test-*.cjs`; el último es `test-seo.cjs`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: es un paso de posprocesado de unas diez líneas dentro de un script lineal que ya posprocesa
la copia (`sync-collection.py:7-14`); no hay familias de objetos, algoritmos intercambiables ni estado que observar.
Se sigue el patrón existente del propio script (leer, reemplazar una vez, escribir).

## Tarea 1: noindex en thumbs, previews y demo.html publicados

Test de aceptación (crear tal cual) `scripts/test-noindex.cjs`:

```js
const fs=require('fs'),path=require('path'),assert=require('assert/strict');
const D='dist/plantillas',M='modules/plantillas/dist',SITIO='https://hefesto-studio.cl';
const leer=f=>{assert.ok(fs.existsSync(f),'falta '+f);return fs.readFileSync(f,'utf8');};
const ROBOTS=/<meta\s+name=["']robots["'][^>]*>/gi;
const html=d=>fs.existsSync(d)?fs.readdirSync(d).filter(f=>f.endsWith('.html')).sort().map(f=>path.join(d,f)):[];
// (1) Cada fragmento de iframe lleva exactamente un meta robots noindex dentro de <head>.
const thumbs=html(D+'/thumbs');
const previews=fs.readdirSync(D+'/packs',{withFileTypes:true}).filter(e=>e.isDirectory()).map(e=>e.name).sort()
  .flatMap(r=>html(path.join(D,'packs',r)).filter(f=>/^preview-[^/]+\.html$/.test(path.basename(f))));
assert.ok(thumbs.length>=144,'thumbs encontrados: '+thumbs.length);
assert.ok(previews.length>=288,'previews encontrados: '+previews.length);
const fragmentos=[...thumbs,...previews,D+'/demo.html'];
const conNoindex=new Set();
for(const f of fragmentos){
  const t=leer(f);
  const todas=t.match(ROBOTS)||[];
  assert.equal(todas.length,1,f+': '+todas.length+' meta robots');
  const head=t.match(/<head(?:\s[^>]*)?>([\s\S]*?)<\/head>/i);
  assert.ok(head,f+' sin <head>');
  const dentro=head[1].match(ROBOTS)||[];
  assert.equal(dentro.length,1,f+': meta robots fuera de <head>');
  assert.match(dentro[0],/content=["'][^"']*\bnoindex\b/i,f+': meta robots sin noindex');
  // Nada más cambia: sin el meta, el fragmento es idéntico a su fuente (que queda limpia para las descargas).
  const fuente=path.join(M,path.relative(D,f));
  assert.equal(t.replace(dentro[0],''),leer(fuente),f+' difiere de '+fuente+' además del meta');
  conNoindex.add(path.resolve(f));
}
// (2) Ninguna URL del sitemap apunta a un HTML con noindex.
const sitemaps=fs.readdirSync('dist').filter(f=>/^sitemap-.*\.xml$/.test(f));
assert.ok(sitemaps.length>0,'sin dist/sitemap-*.xml');
const locs=sitemaps.flatMap(f=>[...leer(path.join('dist',f)).matchAll(/<loc>([^<]+)<\/loc>/g)].map(m=>m[1].trim()))
  .filter(u=>!u.endsWith('.xml'));
assert.ok(locs.length>=70,'URLs en el sitemap: '+locs.length);
for(const u of locs){
  const url=new URL(u);assert.equal(url.origin,SITIO,'host ajeno: '+u);
  let f=path.join('dist',decodeURIComponent(url.pathname));if(url.pathname.endsWith('/'))f=path.join(f,'index.html');
  const t=leer(f);
  assert.ok(!conNoindex.has(path.resolve(f)),'fragmento noindex en el sitemap: '+u);
  assert.doesNotMatch(t,/<meta\s+name=["']robots["'][^>]*noindex/i,'URL del sitemap con noindex: '+u);
}
// (3) robots.txt no bloquea /plantillas (si lo bloqueara, nadie leería el noindex).
for(const f of ['dist/robots.txt','public/robots.txt']){
  const r=leer(f);
  assert.doesNotMatch(r,/^\s*Disallow:\s*\/(plantillas\b[^\n]*)?\s*$/im,f+' bloquea /plantillas');
  assert.match(r,/^Allow:\s*\/$/m,f);
}
console.log('PASS: noindex en',thumbs.length,'thumbs,',previews.length,'previews y demo.html;',locs.length,'URLs del sitemap indexables; robots.txt sin Disallow.');
```

Cambios:
1. `scripts/sync-collection.py`: añadir `import re` junto a los imports (`:2-3`) y, justo después del `copytree`
   (`:6`) y antes de reescribir `index.html` (`:7`), este bloque (bytes, para no alterar nada más del HTML):
   ```python
   NOINDEX=b'<meta name="robots" content="noindex">'
   HEAD=re.compile(rb'<head>\s*<meta charset="[^"]*">',re.I)
   fragmentos=[*sorted((target/'thumbs').glob('*.html')),*sorted((target/'packs').glob('*/preview-*.html')),target/'demo.html']
   for f in fragmentos:
     s=f.read_bytes()
     if s.count(b'name="robots"')==1 and NOINDEX in s:continue
     if b'name="robots"' in s:raise SystemExit(f'noindex: {f} ya trae otro meta robots; revisar la fuente')
     s,n=HEAD.subn(lambda m:m.group(0)+NOINDEX,s,count=1)
     if n!=1:raise SystemExit(f'noindex: {f} sin <head><meta charset>')
     f.write_bytes(s)
   if len(fragmentos)<433:raise SystemExit(f'noindex: solo {len(fragmentos)} fragmentos (se esperan 433)')
   print(f'noindex en {len(fragmentos)} fragmentos de la biblioteca (thumbs, previews, demo).')
   ```
   El resto del script no cambia.
2. `package.json`: añadir ` && node scripts/test-noindex.cjs` al final de `test:dom` y de `test` (`:15-16`).
3. `~/bin/carga-segura plantillas-noindex -- npm run build` (debe imprimir `noindex en 433 fragmentos…`).

Lista cerrada de rutas a commitear (nada más):
- `scripts/sync-collection.py`, `scripts/test-noindex.cjs`, `package.json`
- `dist/plantillas/thumbs/*.html` (144), `dist/plantillas/packs/*/preview-*.html` (288), `dist/plantillas/demo.html`

Verificación (en este orden):
- Rojo (test creado, antes de los cambios 1-3):
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plantillas-noindex 1 --rojo 'node scripts/test-noindex.cjs'`
  → salida ≠ 0 con `dist/plantillas/thumbs/abogados-boutique.html: 0 meta robots`.
- Verde:
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plantillas-noindex 1 'node scripts/test-noindex.cjs'`
  → 0 y `PASS: noindex en 144 thumbs, 288 previews y demo.html; 70 URLs del sitemap indexables; robots.txt sin Disallow.`
  (si el número de URLs difiere de 70 pero es ≥ 70, anotarlo en `bloqueo.md`).
- Regeneración idempotente (un segundo build no duplica ni pierde el meta):
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plantillas-noindex 1 '~/bin/carga-segura plantillas-noindex -- npm run build'` → 0,
  y luego otra vez `… verificar.sh plantillas-noindex 1 'node scripts/test-noindex.cjs'` → 0.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plantillas-noindex 1 'node scripts/test-seo.cjs'` → 0.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plantillas-noindex 1 'node scripts/test-unified.cjs'` → 0
  (lee `dist/plantillas/demo.html`; si ya fallaba en la línea base, anotarlo en `bloqueo.md` y no tocarlo).

Commit:
`git commit --only -- scripts/sync-collection.py scripts/test-noindex.cjs package.json 'dist/plantillas/thumbs/*.html' 'dist/plantillas/packs/*/preview-*.html' dist/plantillas/demo.html`
con «fix(seo): noindex en los fragmentos de la biblioteca de plantillas» y en el cuerpo el porqué: thumbs, previews
y demo son documentos para iframes, no páginas de destino; se publicaban indexables. Se inyecta al publicar la
biblioteca (sync-collection) y no en el motor, para que las descargas del cliente no lleven noindex; robots.txt no
los bloquea a propósito, para que los buscadores lean la etiqueta. Comprobar después con
`git show --stat HEAD | tail -1` que son 436 archivos.

## Verificación final

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plantillas-noindex final '<cmd>'`, una entrada
por comando, cada una debe salir 0:
- `node scripts/test-noindex.cjs`
- `~/bin/carga-segura plantillas-noindex -- npm test`
- `~/bin/carga-segura plantillas-noindex -- npm run build`
- `git status --short dist public` (registrado con `verificar.sh`; su salida debe ser vacía o solo la deriva anotada
  en la Preparación; si aparece algún archivo de la lista cerrada, falta un commit)
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

## Fuera de alcance

- Contenido y diseño de las plantillas (`modules/plantillas/**`, motores, catálogo, generadores, ZIP de descarga y la
  descarga HTML de la galería): siguen sin `noindex` a propósito.
- Sitemap y `astro.config.mjs` (`customPages`), `public/robots.txt` (no se añade `Disallow`), `seo-postbuild.mjs`.
- Cabecera `X-Robots-Tag` en `public/_headers` (alternativa equivalente para Cloudflare Pages; se pidió el meta).
- `noindex` en `/plantillas/index.html` (la galería sí es página de destino y está en el sitemap).
- Páginas y enlaces de Ordenia (`dist/proyectos/ordenia/**`, PR propio).
- Archivos del carril `exposicion-interna` (lista en las reglas), incluido `modules/plantillas/scripts/package.py`.
- La deriva de `dist/` que produzca el build sin cambios de fuente (se anota, no se commitea).

PLAN_LISTO
