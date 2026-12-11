# Plan: quitar el enlace a Ordenia de hefesto-studio.cl

Rama `bugfix/claude-quitar-enlace-ordenia` desde `origin/main` a4ef8b0. Decisión de César (1-dic): el enlace
«Sitio en vivo» / «Abrir aplicación» de Ordenia apunta a un preview de `chatgpt.site` cuyo subdominio expone el
identificador de su cuenta; se quita hasta que Ordenia tenga URL definitiva. Solo datos y HTML estático.

Sellado con `ARQ_CRITICA_PLAN=0`: crítica de la skill = DeepSeek sin saldo; no es zona sensible (texto público, sin
auth, datos personales de usuarios, pagos, infraestructura ni migraciones). Revisa Codex (respaldo Gemini).

## Reglas de aislamiento (obligatorias)

- Prohibido docker/podman, inspeccionar contenedores o procesos ajenos, leer `.env`, entornos o credenciales ajenas.
- Prohibido editar a mano `verificacion.txt` y cambiar el test de aceptación o el motor de tests para que pase.
- No correr `npm ci`, builds ni suites completas: no hacen falta. Nunca `CARGA_MAX*`, nice ni ionice.
- Si algo es imposible, escribirlo en `.superpowers/minimax/quitar-enlace-ordenia/bloqueo.md`.

## Diagnóstico

Únicas apariciones de `ordenia-asistente-personal` en el árbol versionado (`git grep -n -F`):
- `content/products.json:80`: `"live": "https://ordenia-asistente-personal…"`.
- `content/additional-projects.json:7`: `"url": "https://ordenia-asistente-personal…"`.
- `scripts/build-products.py:10`: `'live':'https://ordenia-asistente-personal…'`.
- `dist/casos/ordenia/index.html:36-38`: `<a class="button ghost" href="…" …>Sitio en vivo ↗</a>`.
- `dist/proyectos/ordenia/index.html:63-65`: `<a class="button ghost" … href="…"><span …>Abrir aplicación ↗</span></a>`.

Los renderizadores ya omiten el botón cuando el valor es nulo: `src/components/studio/ProductPage.astro:101`
(`{p.live && (…)}`), `scripts/build-products.py:21` (`if p['live']:`) y `src/lib/hefesto-scaffolding.ts:295`
(cadena vacía o no-cadena → `null`).

## Patrones de diseño (Refactoring Guru)

No aplica: cambio de datos y borrado de un enlace.

## Tarea 1: quitar el enlace y prueba guardiana

Test de aceptación (crear tal cual) `portable/tests/sin-enlace-ordenia.test.mjs`:

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { execFileSync } from 'node:child_process';
import { readFileSync } from 'node:fs';

const raiz = new URL('../../', import.meta.url);
const leer = (f) => readFileSync(new URL(f, raiz), 'utf8');

test('ningún archivo versionado enlaza el preview de Ordenia', () => {
  let salida = '';
  try {
    salida = execFileSync('git', ['grep', '-l', '-F', 'ordenia-asistente-personal', '--', '.', ':!portable/tests/sin-enlace-ordenia.test.mjs', ':!.superpowers'], { cwd: raiz, encoding: 'utf8' });
  } catch (e) {
    if (e.status !== 1) throw e; // 1 = sin coincidencias
  }
  assert.equal(salida.trim(), '');
});

test('los datos de Ordenia quedan sin URL en vivo y siguen siendo JSON válido', () => {
  const productos = JSON.parse(leer('content/products.json'));
  const lista = Array.isArray(productos) ? productos : (productos.products ?? Object.values(productos));
  const ordenia = lista.find((p) => p && (p.slug === 'ordenia' || p.id === 'ordenia' || p.quote === 'ordenia'));
  assert.ok(ordenia, 'Ordenia sigue en el catálogo');
  assert.equal(ordenia.live, null);
  const extra = JSON.parse(leer('content/additional-projects.json')).projects.find((p) => p.id === 'ordenia');
  assert.ok(extra, 'Ordenia sigue en additional-projects');
  assert.equal(extra.url, null);
});

test('las páginas de Ordenia ya no tienen el botón al sitio en vivo', () => {
  const caso = leer('dist/casos/ordenia/index.html');
  const proyecto = leer('dist/proyectos/ordenia/index.html');
  assert.doesNotMatch(caso, /Sitio en vivo/);
  assert.doesNotMatch(proyecto, /Abrir aplicación/);
  assert.match(caso, /Ver vista completa del proyecto/);
  assert.match(proyecto, /Cotizar este producto/);
});

test('el generador de productos deja live en None para Ordenia', () => {
  assert.doesNotMatch(leer('scripts/build-products.py'), /'live':'https:\/\/ordenia/);
});
```

Cambios (reemplazos de cadena exactos, sin reformatear nada; JSON con `str.replace`, nunca `json.dump`):
1. `content/products.json:80`: `"live": "https://ordenia-asistente-personal.cbm3lla.chatgpt.site",` → `"live": null,`.
2. `content/additional-projects.json:7`: `"url": "https://ordenia-asistente-personal.cbm3lla.chatgpt.site",` → `"url": null,`.
3. `scripts/build-products.py:10`: `'live':'https://ordenia-asistente-personal.cbm3lla.chatgpt.site'` → `'live':None`.
4. `dist/casos/ordenia/index.html`: borrar el elemento `<a class="button ghost" href="https://ordenia-asistente-personal…" target="_blank" rel="noopener noreferrer">` … `</a>` completo (líneas 36-38), dejando intacto el `<a class="button" …>Ver vista completa…</a>` y el `</div>` de `.actions`.
5. `dist/proyectos/ordenia/index.html`: borrar el `<a class="button ghost" target="_blank" rel="noopener noreferrer" href="https://ordenia-asistente-personal…">` … `</a>` completo (líneas 63-65), dejando intacto el botón «Cotizar este producto».

Verificación (en orden):
- Rojo antes: `node --test portable/tests/sin-enlace-ordenia.test.mjs` → salida ≠ 0 (4 fallos).
- Verde: `node --test portable/tests/sin-enlace-ordenia.test.mjs` → 0.
- `node --test portable/tests/legal-vigencia.test.mjs` → 0 (no se rompe la guardia legal).
- Alcance: `test "$(git diff --name-only origin/main | sort | paste -sd,)" = "content/additional-projects.json,content/products.json,dist/casos/ordenia/index.html,dist/proyectos/ordenia/index.html,portable/tests/sin-enlace-ordenia.test.mjs,scripts/build-products.py"` → 0 (después del commit).

Commit único, en español: «fix(sitio): quita el enlace al preview de Ordenia» con el porqué (expone el identificador
de la cuenta; vuelve con la URL definitiva). Sin Co-Authored-By ni atribución a IA.

## Verificación final

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh quitar-enlace-ordenia final` con: el test
guardián, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`, por separado, cada uno salida 0.

## Fuera de alcance

El campo `evidence` de additional-projects.json, el resto de las páginas de Ordenia, el host de preview de plantillas
(`hefesto-studio.cbm3lla…`, lo cubre el carril exposicion-interna) y la reescritura del historial.

PLAN_LISTO
