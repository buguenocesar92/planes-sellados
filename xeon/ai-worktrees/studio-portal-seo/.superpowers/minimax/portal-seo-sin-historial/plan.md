# Plan: los tests de la portada no dependen del historial de git (corrige el CI del PR #15)

Rama `bugfix/claude-sitio-portal-seo` (PR #15), sobre su HEAD c0feff7. El job `validate` del CI (run 46784567644)
falló: `scripts/test-portada-proximamente.cjs:17` hace `git show a4ef8b0:dist/index.html` y el checkout superficial del
CI no tiene ese commit. `scripts/test-unified.cjs:2` tiene el mismo defecto de fondo: compara con el commit raíz
(`git rev-list --max-parents=0 HEAD`), que en un clon superficial es HEAD, así que su comparación queda vacía y pasa
sin probar nada. En local los dos pasaban porque el checkout tiene la historia completa.

Sellado con `ARQ_CRITICA_PLAN=0`: no es zona sensible (tests de una página pública); la crítica de planes está sin
cuota. Revisa Codex (respaldo Gemini/Claude).

## Reglas de aislamiento (obligatorias)

- Prohibido docker/podman, inspeccionar contenedores o procesos ajenos, leer `.env`, entornos o credenciales ajenas.
- Prohibido editar a mano `verificacion.txt`, cambiar el motor de tests o debilitar aserciones para que pasen.
- Lo pesado (`npm ci`, `npm test`, `npm run build`) va por `~/bin/carga-segura portal-seo-sin-historial -- <cmd>`;
  nunca `CARGA_MAX*` ni nice/ionice.
- No commitear la deriva de `dist/rubros` y `dist/soluciones` que deja el build (restaurarla con `git checkout --`).
- Si algo es imposible, escribirlo en `.superpowers/minimax/portal-seo-sin-historial/bloqueo.md`.

## Diagnóstico

- `scripts/test-portada-proximamente.cjs:2,17-18,21`: la línea base de errores sale de `git show a4ef8b0:dist/index.html`.
  Esa línea base dio **0 errores** (la salida del test dice «Errores base: 0»), así que la aserción equivalente sin
  historial es que la portada actual cargue con cero errores.
- `scripts/test-unified.cjs:2-3,5,7`: `before` sale del `dist/index.html` del commit raíz; se usa para exigir que
  sigan existiendo todas las `section[id]` (línea 5) y todos los `<script>` (línea 7, salvo los tres reescritos, que se
  exigen por `id`).
- `scripts/test-sin-dominio-kraftdo.cjs:9` (`git ls-files`) y `portable/tests/sin-enlace-ordenia.test.mjs:12`
  (`git grep`) leen el árbol de trabajo, no la historia: funcionan en un clon superficial y no se tocan.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: se reemplaza una fuente de datos de un test (git) por un archivo fijo versionado; no hay
estructura nueva.

## Tarea 1: tests sin historial y guardia

1. **Fixture fija** `tests/fixtures/portada-original.json`, generada UNA vez en local (historia completa) desde el
   `dist/index.html` del commit raíz, con este formato y nada más:
   `{"origen":"dist/index.html del commit raíz <sha corto>","secciones":["<id>",…],"scripts":{"porId":["hefesto-enhancements","hefesto-assistant","hefesto-bilingual"],"sha256":["<sha256 hex del textContent de cada otro <script>>",…]}}`.
   Generarla con un script de un solo uso que NO se commitea (en `.superpowers/minimax/portal-seo-sin-historial/`),
   usando jsdom y `crypto.createHash('sha256')`. Los `<script>` cuyo `id` está en `porId` no van en `sha256`.
2. `scripts/test-unified.cjs`: quitar `baseCommit`/`original`/`before` y todo uso de git; la línea 5 recorre
   `fixture.secciones`; la línea 7 exige que cada `id` de `fixture.scripts.porId` sea un `<script>` en la portada
   actual y que cada hash de `fixture.scripts.sha256` coincida con el sha256 del `textContent` de algún `<script>`
   actual. El resto del archivo (legales contra `src/data/legal`, plantillas, enlaces) no cambia. Mismo mensaje
   `'original script retained'` en los asserts.
3. `scripts/test-portada-proximamente.cjs`: quitar `BASE`, `execFileSync` y la carga de la línea base; reemplazar la
   aserción de la línea 21 por `assert.deepEqual(errores,[],'errores al cargar la portada')`. El mensaje final deja de
   imprimir «Errores base».
4. **Guardia nueva** `scripts/test-sin-historial.cjs` (agregarla al final del script `test` de `package.json`), tal cual:

```js
const fs=require('fs'),path=require('path'),assert=require('assert/strict');
// Ningún test puede depender de la historia de git: el CI hace checkout superficial (fetch-depth 1).
const dirs=['scripts','tests','portable/tests'];
const archivos=dirs.flatMap(d=>fs.existsSync(d)?fs.readdirSync(d,{recursive:true}).map(f=>path.join(d,String(f))):[])
  .filter(f=>/\.(c?js|mjs|ts)$/.test(f)&&fs.statSync(f).isFile()&&f!==path.join('scripts','test-sin-historial.cjs'));
assert.ok(archivos.length>=8,'pocos archivos de test: '+archivos.length);
const PROHIBIDOS=[
  ['git show <ref>:', /['"`]show['"`]\s*,\s*[`'"][^`'"]*:/],
  ['commit raíz', /--max-parents/],
  ['sha fijo', /\b[0-9a-f]{7,40}:dist\//],
  ['git log/rev-list/merge-base', /['"`](log|rev-list|merge-base|rev-parse)['"`]/],
];
const malos=[];
for(const f of archivos){const t=fs.readFileSync(f,'utf8');for(const [n,re] of PROHIBIDOS)if(re.test(t))malos.push(f+': '+n);}
assert.deepEqual(malos,[],'tests que dependen de la historia de git');
console.log('PASS: ningún test depende de la historia de git ('+archivos.length+' archivos).');
```

5. **Script local de clon superficial** `scripts/test-clon-superficial.sh` (ejecutable, NO va en `npm test` para no
   recursar; se documenta en el README en una línea): clona el HEAD actual con
   `git clone -q --depth 1 "file://$PWD" "$tmp/repo"`, enlaza `node_modules` (`ln -s "$PWD/node_modules" "$tmp/repo/node_modules"`)
   y corre ahí `npm test`, con `trap 'rm -rf "$tmp"' EXIT` y `set -euo pipefail`. Debe salir 0.

Verificación (comandos literales con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh portal-seo-sin-historial 1 [--rojo] '<cmd>'`):
- Rojo, antes de los pasos 2 y 3 (con la guardia ya escrita): `node scripts/test-sin-historial.cjs` → ≠ 0.
- Verde: `node scripts/test-sin-historial.cjs` → 0.
- `node scripts/test-unified.cjs` → 0 y `node scripts/test-portada-proximamente.cjs` → 0.
- `node -e "const j=require('./tests/fixtures/portada-original.json');process.exit(j.secciones.length>=5&&j.scripts.sha256.length>=1&&j.scripts.porId.length===3?0:1)"` → 0.
- `~/bin/carga-segura portal-seo-sin-historial -- bash scripts/test-clon-superficial.sh` → 0 (este es el que habría
  detectado el fallo del CI).

Commit (rutas cerradas: `scripts/test-unified.cjs`, `scripts/test-portada-proximamente.cjs`,
`scripts/test-sin-historial.cjs`, `scripts/test-clon-superficial.sh`, `tests/fixtures/portada-original.json`,
`package.json`, `README.md`): «test(sitio): los tests de la portada dejan de depender del historial de git», con el
porqué (CI superficial, run 46784567644); sin Co-Authored-By ni atribución a IA.

## Verificación final

Con `verificar.sh portal-seo-sin-historial final`, uno a la vez: `~/bin/carga-segura portal-seo-sin-historial -- npm test`
→ 0; `~/bin/carga-segura portal-seo-sin-historial -- bash scripts/test-clon-superficial.sh` → 0;
`git status --short dist public` (solo deriva de rubros/soluciones o nada); `red-team-fuzzer .` → 0;
`universal-pattern-detector --with-semgrep .` → 0.

## Fuera de alcance

Cambiar `fetch-depth` del workflow (se prefiere no depender de la historia); el contenido de la portada; los tests
que leen el árbol de trabajo (`git ls-files`, `git grep`); Ordenia; los archivos del carril exposicion-interna.

PLAN_LISTO
