# Plan: quitar del árbol vigente la información interna expuesta (hefesto-studio-docker)

Rama `bugfix/claude-exposicion-interna` desde `origin/main` a4ef8b0 (incluye el PR #12). Solo texto y borrado
de documentación/código huérfano: no cambia el sitio publicado; solo los scripts de empaquetado pasan a apuntar al
dominio público real en vez del preview (cambio intencional). Inventario de origen:
`~/Dev/reports/personal/hefesto-studio-docker-exposicion-inventario-20261201.md`.

Sellado con `ARQ_CRITICA_PLAN=0`: la crítica de planes de la skill es solo DeepSeek, sin saldo (1-dic); Gemini
todavía no está integrado como crítico. Zona sensible (infraestructura): criticado antes de sellar por un subagente
Opus de solo lectura (1-dic): 1 objeción (faltaba `scripts/build-kraftdo.py:10`), incorporada como cambio 6; resto
verificado sin falsos positivos. Segunda crítica, Copilot (orden de César): 7 puntos; incorporados el alcance real
del cambio de URLs, la ruta completa de verificar.sh y la nota de URL base del cliente; descartados 1, 2, 3 y 5
porque la crítica Opus ya verificó con `git grep` sobre todo el árbol (incluido `dist/`) que no quedan otras
apariciones ni referencias, y Copilot no recibió esos archivos. La revisión la hace Codex (respaldo Gemini).

## Reglas de aislamiento (obligatorias)

- Prohibido docker/podman, inspeccionar contenedores o procesos ajenos, leer `.env`, entornos o credenciales ajenas.
- Prohibido editar a mano `verificacion.txt` y cambiar el motor de tests o el test de aceptación para que pase.
- Lo pesado (`npm ci`, `npm test`, `npm run check`) va por `~/bin/carga-segura exposicion-interna -- <cmd>`; nunca
  definir `CARGA_MAX*` ni usar nice/ionice.
- Si algo es imposible, escribirlo en `.superpowers/minimax/exposicion-interna/bloqueo.md`.

## Diagnóstico

- `docs/HANDOFF-MAESTRO-ECOSISTEMA.md`: Account ID y Zone IDs de Cloudflare, correo de la cuenta, rutas
  `/home/cesar/...`, host del equipo local, proyectos de Pages, repos privados, sección de entorno local
  (líneas 10-31, 67-98, 526-540). Ningún build, test ni script lo referencia (`git grep HANDOFF-MAESTRO` vacío fuera de él).
- `scaffolding-kit/` (4 archivos PHP: `app/Http/Controllers/Api/V1/ScaffoldingCmsController.php`,
  `app/Models/Concerns/RebuildsAstroPages.php`, `app/Services/CloudflarePagesRebuilder.php`, `routes/api.php`):
  backend privado, sin referencias desde `package.json`, `tsconfig`, `Dockerfile` ni `scripts/`.
- `src/lib/hefesto-scaffolding.ts:6`: comentario con el host del panel interno.
- `tests/hefesto-scaffolding.test.ts:54,91`: `apiUrl` del mock con el host del panel interno (ninguna aserción usa el host).
- `modules/plantillas/scripts/package.py:31-32`: URLs de un preview `hefesto-studio.cbm3lla.chatgpt.site`.
- `content/kraftdo.json:131`: `source_reviewed` nombra un repo privado y su doc de VPS.
- `scripts/build-kraftdo.py:10`: también usa el host de preview `hefesto-studio.cbm3lla.chatgpt.site`.

## Patrones de diseño (Refactoring Guru)

No aplica: borrado de archivos y reemplazo de cadenas, sin estructura nueva.

## Tarea 1: prueba guardiana y limpieza

Test de aceptación (crear tal cual) `portable/tests/sin-exposicion-interna.test.mjs`:

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { execFileSync } from 'node:child_process';
import { readFileSync, existsSync } from 'node:fs';

const raiz = new URL('../../', import.meta.url);
const archivos = execFileSync('git', ['ls-files'], { cwd: raiz, encoding: 'utf8' })
  .split('\n').filter(Boolean)
  .filter((f) => !f.startsWith('.superpowers/'))
  .filter((f) => f !== 'portable/tests/sin-exposicion-interna.test.mjs')
  .filter((f) => !/\.(zip|png|jpe?g|webp|avif|gif|ico|woff2?|ttf|otf|pdf|glb|mp4|webm)$/i.test(f));

const PROHIBIDOS = [
  ['ruta local', /\/home\/cesar\b/],
  ['documento de traspaso interno', /HANDOFF-MAESTRO/],
  ['panel interno', /panel\.hefesto-studio\.cl/],
  ['preview de plantillas', /hefesto-studio\.cbm3lla\.chatgpt\.site/],
  ['repo privado', /kraftdo-studio:/],
  ['identificador de Cloudflare', /(Zone|Account)\s*ID[^\n]{0,40}[0-9a-f]{32}/i],
];

test('no existen los archivos internos', () => {
  assert.equal(existsSync(new URL('docs/HANDOFF-MAESTRO-ECOSISTEMA.md', raiz)), false);
  assert.equal(existsSync(new URL('scaffolding-kit/', raiz)), false);
});

for (const [nombre, patron] of PROHIBIDOS) {
  test(`sin ${nombre} en archivos versionados`, () => {
    const con = archivos.filter((f) => {
      const ruta = new URL(f, raiz);
      return existsSync(ruta) && patron.test(readFileSync(ruta, 'utf8'));
    });
    assert.deepEqual(con, []);
  });
}
```

Cambios:
1. `git rm docs/HANDOFF-MAESTRO-ECOSISTEMA.md` y `git rm -r scaffolding-kit`.
2. `src/lib/hefesto-scaffolding.ts:6`: `https://panel.hefesto-studio.cl/api/v1` → `https://panel.example.com/api/v1`.
3. `tests/hefesto-scaffolding.test.ts:54` y `:91`: `'https://panel.hefesto-studio.cl/api/v1'` → `'https://panel.example.test/api/v1'`.
4. `modules/plantillas/scripts/package.py:31-32`: `https://hefesto-studio.cbm3lla.chatgpt.site/plantillas/downloads/` →
   `https://hefesto-studio.cl/plantillas/downloads/` (ambas apariciones; nada más en esas líneas).
5. `content/kraftdo.json:131`: valor de `source_reviewed` → `"documentación interna del proyecto"` (reemplazo de cadena,
   sin reformatear el JSON; debe seguir siendo JSON válido).
7. Crear `docs/despliegue.md` (antes de borrar el HANDOFF, para que el dato no quede solo en el historial), con
   exactamente esta información y nada más: el sitio se publica en **Cloudflare Pages**, proyecto `hefesto-studio`,
   desde la rama `main` de este repositorio por la integración de GitHub (despliegue continuo al fusionar; build
   `npm run build`, `NODE_VERSION=24`); dominios `hefesto-studio.cl` y `www.hefesto-studio.cl`; el workflow
   `.github/workflows/docker.yml` solo valida y no despliega; Coolify/compose es una vía alternativa documentada en el
   README, pero el dominio público no pasa por ella; tras cada merge se verifica en vivo. Sin IDs de cuenta ni de
   zona, sin correos, sin rutas locales ni nombres de máquinas. Añadir al test guardián este caso (dentro del archivo
   de test, al final):
   ```js
   test('el despliegue queda documentado sin identificadores de cuenta', () => {
     const doc = readFileSync(new URL('docs/despliegue.md', raiz), 'utf8');
     for (const t of ['Cloudflare Pages', 'hefesto-studio', 'main', 'hefesto-studio.cl', 'www.hefesto-studio.cl']) {
       assert.ok(doc.includes(t), `falta «${t}»`);
     }
     assert.doesNotMatch(doc, /[0-9a-f]{32}/i);
     assert.doesNotMatch(doc, /@[a-z0-9-]+\.[a-z]/i);
   });
   ```
   Y en `## Diagnóstico` del commit: incluir `docs/despliegue.md` entre los archivos del commit.
8. Regresión del PR #12 (detectada después del merge): `scripts/test-unified.cjs:7` exige que cada
   `dist/legal/<p>/index.html` sea idéntico al del commit raíz del repo, así que falla en local desde que la Ley 21.855
   actualizó privacidad y protección de datos (en CI pasa solo porque el checkout superficial hace que el commit raíz
   sea HEAD). Cambiar SOLO esa línea para comparar cada `dist/legal/<p>/index.html` con `src/data/legal/<p>.html`
   (`assert.equal(read('dist/legal/'+p+'/index.html'),read('src/data/legal/'+p+'.html'),p)`), que es el contrato
   real (las páginas legales se publican desde src y pueden actualizarse). Verificación:
   `~/bin/carga-segura exposicion-interna -- node scripts/test-unified.cjs` → 0 (rojo antes del cambio: ≠ 0).
9. (Añadido por el arquitecto tras el `bloqueo.md` de la ronda 1, que fue correcto.) `scripts/test-unified.cjs:6`
   también compara con el commit raíz y falla desde el PR #12, porque la Ley 21.855 cambió el texto del script
   `hefesto-bilingual` de la portada (comprobado: es el único script distinto). Reemplazar SOLO la línea 6 actual
   (`for(const script of before.querySelectorAll('script'))assert.ok(...,'original script retained');`) por estas dos
   líneas, idénticas byte a byte a las del carril sitio-portal-seo para que git funda ambos PR sin conflicto:
   ```js
   const reescritos=['hefesto-enhancements','hefesto-assistant','hefesto-bilingual'];
   for(const script of before.querySelectorAll('script')){if(reescritos.includes(script.id)){assert.ok(d.getElementById(script.id)?.tagName==='SCRIPT','original script retained: '+script.id);continue;}assert.ok([...d.querySelectorAll('script')].some(s=>s.textContent===script.textContent),'original script retained');}
   ```
   Al empezar, mover `bloqueo.md` a `bloqueo-ronda1-resuelto.md`. El commit de la ronda 1 (24b9ee4) se conserva:
   este cambio va en un commit aparte, «test(sitio): la portada admite los scripts reescritos a propósito», con el
   porqué. Verificación (tarea 1, comando literal): `~/bin/carga-segura exposicion-interna -- node scripts/test-unified.cjs` → 0.
6. `scripts/build-kraftdo.py:10`: reemplazar solo el host `hefesto-studio.cbm3lla.chatgpt.site` por `hefesto-studio.cl`;
   el resto de la línea igual. Antes del commit, `git grep -n -F 'hefesto-studio.cbm3lla' -- . ':!.superpowers'` vacío.

NO tocar: el enlace a Ordenia (`ordenia-asistente-personal…chatgpt.site`, decisión pendiente de César), las páginas
legales, `dist/` (salvo que un archivo de `dist/` contenga un patrón prohibido: en ese caso, escribirlo en bloqueo.md),
README/Coolify y el texto comercial de soluciones.

Verificación (en este orden):
- Rojo antes de los cambios: `node --test portable/tests/sin-exposicion-interna.test.mjs` → salida ≠ 0.
- Verde: `node --test portable/tests/sin-exposicion-interna.test.mjs` → 0.
- `node -e "JSON.parse(require('fs').readFileSync('content/kraftdo.json','utf8'))"` → 0.
- `~/bin/carga-segura exposicion-interna -- npm ci` y luego `~/bin/carga-segura exposicion-interna -- npx vitest run tests/hefesto-scaffolding.test.ts` → 0.
- `~/bin/carga-segura exposicion-interna -- npm run check` → 0.

Commit único, mensaje en español: «fix(seguridad): quita del árbol documentación interna, backend privado y hosts
internos», con el porqué en el cuerpo; sin Co-Authored-By ni atribución a IA.

## Verificación final

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh exposicion-interna final` con (cada uno debe salir 0): el test guardián, `red-team-fuzzer .` y
`universal-pattern-detector --with-semgrep .`, cada uno por separado.

## Fuera de alcance

El cliente `fetchScaffoldingResource` envía el token a la URL base configurada: esa URL la fija el entorno de build
(no el usuario), así que no es SSRF; endurecerla (solo HTTPS a un origen permitido) queda como trabajo aparte.
Reescritura del historial de git (decisión de César), el enlace a Ordenia, la privatización del repo (ya hecha),
`portable/README.md`/Coolify y cualquier cambio visual.

PLAN_LISTO
