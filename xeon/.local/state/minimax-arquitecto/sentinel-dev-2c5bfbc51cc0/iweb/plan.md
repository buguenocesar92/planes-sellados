# Plan iweb — contrato v2 en la PWA (`web/`)

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los comandos corren desde la raíz del worktree
(`/home/cesar/Dev/worktrees/hhs-iweb`, rama `feature/iweb`). Herramientas comprobadas en este Xeon: `node` v22.23.4
(`web/package.json` exige `>=22 <23`), `red-team-fuzzer` y `universal-pattern-detector` en `/usr/local/bin`.
No hay dependencias nuevas: la PWA es JavaScript sin paquetes y los tests usan solo `node:test`.

Este plan se prototipó completo fuera del repo antes de sellar: los tres archivos de test de abajo fallan contra el
código actual (9, 8 y 3 fallos) y la suite queda en 118, 128 y 132 pruebas en verde tras las tareas 1, 2 y 3.

## Diagnóstico

Contrato que se implementa: `docs/contracts/contratos.md`, sección «Contrato v2», puntos B (líneas 125-135),
C (137-148) y E (156-158). Solo toca `web/`.

1. **«Devolver al Bot» hoy solo hace `release`.** El botón (`web/js/app-live.js:198-208`) llama a `mic.handBack()`,
   que cierra la pista y llama a `api.releaseFloor(gen)` (`web/js/mic.js:258-280`). Con eso el piso queda `idle` y
   nadie arranca al asistente. El contrato v2 (C, línea 146-148) pide `POST /pwa/audio/floor/handback`
   `{"camera","generation"}`: core suelta `owner` (409 si la generación no coincide), toma `bot`, publica
   `agent/control start` y responde el piso nuevo. El cliente no tiene ese método (`web/js/api.js:196-213` solo
   conoce `acquire` y `release`).
2. **«Colgar» comparte el mismo camino** (`web/js/mic.js:283-286`: `hangUp` llama a `handBack`) y `pageHide`
   también hace `release` (`web/js/mic.js:289-299`). Ambos deben seguir exactamente así.
3. **La vista no pinta el piso que devuelve una mutación**: solo lo pinta el sondeo de 2 s
   (`web/js/app-live.js:251-252`). Tras el handback hay que mostrar el piso nuevo sin esperar al sondeo.
4. **El doble `web/tests/dev-server.mjs` no cumple v2:**
   - no existe la ruta de handback (rutas de piso en `:243-280`);
   - `Permissions-Policy` trae un tercer valor que el contrato no nombra (`:53`); el contrato (B, línea 133) fija
     `microphone=(self), camera=()`;
   - `?t=` se ignora: `/` y `/live/<cam>` responden 200 con el token en la URL (`:313-325`); el contrato pide 303 a
     la URL sin token;
   - la cookie `sentinel_csrf` sale con `SameSite=Strict`, sin `Secure`, y en **todos** los estáticos (`:171-175`);
     el contrato pide `Secure`, `SameSite=Lax`, sin `HttpOnly`, puesta al servir `/` y `/live/{camera}`;
   - las cámaras son `porton` y `patio` (`:130-133`), que en v2 son nombres de zona (E).
5. **Fixtures de los tests existentes** usan `porton`/`patio` como cámara (`api.test.js`, `app-live.test.js`,
   `dev-server.test.js`, `mic.test.js`, `sdp.test.js`, `state.test.js`, `sw.test.js`).
6. **Regla de despliegue del shell**: `web/sw.js:11` exige subir `VERSION` (`:14`, hoy `v1`) cuando cambia el shell;
   las tareas 2 y 3 cambian tres archivos del shell.

Decisiones de diseño (tomadas aquí, no se rediscuten al construir):

- `mic.handBack()` **se conserva tal cual** (suelta micrófono + `release`): es el camino de «Colgar» y los tests
  existentes de `mic.test.js` no se tocan en su lógica. Se agrega `mic.handBackToBot()` para el botón.
- La pista se cierra **en síncrono antes** de salir a la red (mismo `releaseLocal()` de hoy): con 409 o red caída
  el micrófono ya está cerrado.
- `handBackToBot()` no lanza: devuelve el piso o `null`, y el motivo queda en `state.error` (texto en español, sin
  el detalle del servidor), que la vista ya pinta en `#error` (`role="alert"`) por `pintarMicrofono`.
- Sin piso propio (`generation === null`) no se llama a la red: no hay generación que mandar. Se dice en texto.
- El doble no valida el token ni crea sesión: eso es de core. Solo imita el 303.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una ruta nueva en el cliente, un método en el controlador
  del micrófono y cuatro ajustes en un doble de pruebas: no hay tres casos que varíen ni acoplamiento que romper.

## Tarea 1 — Doble de desarrollo v2 (B, C, E) y fixtures

Archivos: `web/tests/v2-dev-server.test.js` (nuevo), `web/tests/dev-server.mjs`, y por renombre de fixtures
`web/tests/api.test.js`, `app-live.test.js`, `dev-server.test.js`, `mic.test.js`, `sdp.test.js`, `state.test.js`,
`sw.test.js`.

**Paso 1 — test nuevo, completo** (`web/tests/v2-dev-server.test.js`):

```js
/**
 * Contrato v2 en el doble de desarrollo (`tests/dev-server.mjs`):
 * B (cabeceras, 303 tras `?t=`, cookie CSRF), C (handback) y E (cámaras).
 */

import { test, before, after } from 'node:test';
import assert from 'node:assert/strict';
import { readdirSync, readFileSync } from 'node:fs';
import path from 'node:path';
import { fileURLToPath } from 'node:url';
import { createDevServer } from './dev-server.mjs';

const WEB = fileURLToPath(new URL('..', import.meta.url));

let server;
let base;

before(async () => {
  server = createDevServer();
  await new Promise((resolve) => server.listen(0, '127.0.0.1', resolve));
  base = `http://127.0.0.1:${server.address().port}`;
});
after(() => new Promise((resolve) => server.close(resolve)));

const get = (ruta, init) => fetch(base + ruta, { redirect: 'manual', ...init });

/** Cookie CSRF tal como la entrega `/`, y un POST JSON que la lleva. */
async function sesion() {
  const first = await get('/');
  await first.arrayBuffer();
  const cookie = first.headers.getSetCookie().map((c) => c.split(';')[0]).join('; ');
  const csrf = /sentinel_csrf=([^;]+)/.exec(cookie)[1];
  const post = (ruta, body, { conCsrf = true } = {}) => {
    const headers = { Cookie: cookie, 'Content-Type': 'application/json' };
    if (conCsrf) headers['X-Sentinel-CSRF'] = csrf;
    return get(ruta, { method: 'POST', headers, body: JSON.stringify(body) });
  };
  return { post };
}

async function estado() {
  const r = await get('/pwa/state');
  return r.json();
}

test('E: las cámaras del doble son entrada y trasera', async () => {
  const s = await estado();
  assert.deepEqual(s.cameras.map((c) => c.id), ['entrada', 'trasera']);
  for (const c of s.cameras) assert.ok(c.name, `cámara ${c.id} sin nombre`);
  const viva = await get('/live/entrada');
  assert.equal(viva.status, 200);
  await viva.arrayBuffer();
  const vieja = await get(`/live/${['por', 'ton'].join('')}`);
  assert.equal(vieja.status, 404, 'el nombre viejo ya no es una cámara');
  await vieja.arrayBuffer();
});

test('E: ningún archivo de web/ usa un nombre de zona como cámara', () => {
  const viejo = new RegExp(['por', 'ton'].join(''), 'i');
  // Armada por partes para que este archivo no se encuentre a sí mismo.
  const zona = ['pa', 'tio'].join('');
  const patio = new RegExp(`(?:id|camera): '${zona}[^']*'|'${zona}_2'`);
  const archivos = ['index.html', 'live.html', 'sw.js'];
  for (const dir of ['js', 'tests']) {
    for (const f of readdirSync(path.join(WEB, dir))) archivos.push(`${dir}/${f}`);
  }
  assert.ok(archivos.length > 15, 'se recorrieron los archivos de web/');
  for (const f of archivos) {
    const src = readFileSync(path.join(WEB, f), 'utf8');
    assert.doesNotMatch(src, viejo, `${f}: usa el nombre viejo de cámara`);
    assert.doesNotMatch(src, patio, `${f}: usa «patio» como cámara`);
  }
});

test('B: Permissions-Policy exacta del contrato en HTML, estáticos y API', async () => {
  for (const ruta of ['/', '/live/entrada', '/js/api.js', '/pwa/state', '/no-existe']) {
    const r = await get(ruta);
    assert.equal(r.headers.get('permissions-policy'), 'microphone=(self), camera=()', ruta);
    await r.arrayBuffer();
  }
});

test('B: la CSP sigue sin inline ni comodines', async () => {
  for (const ruta of ['/', '/live/entrada']) {
    const r = await get(ruta);
    const csp = r.headers.get('content-security-policy');
    assert.ok(csp.includes("script-src 'self'") && csp.includes("style-src 'self'"), ruta);
    assert.doesNotMatch(csp, /unsafe-inline|unsafe-eval|\*|data:/, ruta);
    await r.arrayBuffer();
  }
});

test('B: cookie sentinel_csrf con Secure y SameSite=Lax, sin HttpOnly, solo en / y /live/{camera}', async () => {
  for (const ruta of ['/', '/live/entrada']) {
    const r = await get(ruta);
    await r.arrayBuffer();
    const cookies = r.headers.getSetCookie().filter((c) => c.startsWith('sentinel_csrf='));
    assert.equal(cookies.length, 1, `${ruta}: una sola cookie CSRF`);
    const atributos = cookies[0].split(';').slice(1).map((a) => a.trim().toLowerCase());
    assert.deepEqual([...atributos].sort(), ['path=/', 'samesite=lax', 'secure'], ruta);
    assert.match(cookies[0], /^sentinel_csrf=[0-9a-f]{32,}/, ruta);
  }
  for (const ruta of ['/js/api.js', '/css/app.css', '/sw.js', '/pwa/state', '/index.html']) {
    const r = await get(ruta);
    await r.arrayBuffer();
    assert.deepEqual(r.headers.getSetCookie(), [], `${ruta}: no debe poner cookies`);
  }
});

test('B: el canje de ?t= responde 303 a la misma ruta sin el token', async () => {
  const casos = [
    ['/?t=abc.def', '/'],
    ['/live/entrada?t=abc.def', '/live/entrada'],
    ['/live/trasera?t=abc&x=1', '/live/trasera?x=1'],
    ['/?x=1&t=abc&t=otro', '/?x=1'],
    ['/?t=', '/'],
  ];
  for (const [ruta, destino] of casos) {
    const r = await get(ruta);
    assert.equal(r.status, 303, ruta);
    assert.equal(r.headers.get('location'), destino, ruta);
    assert.equal(r.headers.get('cache-control'), 'no-store', ruta);
    assert.equal(r.headers.get('referrer-policy'), 'no-referrer', ruta);
    assert.equal(await r.text(), '', `${ruta}: el 303 no lleva cuerpo`);
  }
});

test('B: el 303 nunca sale del sitio ni redirige rutas que no existen', async () => {
  for (const ruta of ['/live/desconocida?t=abc', '/live/MALA?t=abc', '/nada.html?t=abc', '/live/entrada/extra?t=abc']) {
    const r = await get(ruta);
    assert.equal(r.status, 404, ruta);
    assert.equal(r.headers.get('location'), null, ruta);
    await r.arrayBuffer();
  }
  // Una ruta que empieza con dos barras no puede acabar en un Location hacia otro host.
  const doble = await get('//otro.invalid/?t=abc');
  assert.equal(doble.headers.get('location'), '/', 'Location es la ruta validada, no lo que mandó el cliente');
  await doble.arrayBuffer();
  // Un estático con ?t= no es un canje: se sirve tal cual.
  const js = await get('/js/api.js?t=abc');
  assert.notEqual(js.status, 303);
  await js.arrayBuffer();
});

test('C: handback exige CSRF', async () => {
  const { post } = await sesion();
  const r = await post('/pwa/audio/floor/handback', { camera: 'entrada', generation: 0 }, { conCsrf: false });
  assert.equal(r.status, 403);
  await r.arrayBuffer();
});

test('C: handback con la generación vigente suelta owner, toma bot y responde el piso nuevo', async () => {
  const { post } = await sesion();
  const tomado = await (await post('/pwa/audio/floor/acquire', { holder: 'owner', camera: 'entrada', ttl_s: 300 })).json();
  assert.equal(tomado.holder, 'owner');

  const r = await post('/pwa/audio/floor/handback', { camera: 'entrada', generation: tomado.generation });
  assert.equal(r.status, 200);
  assert.equal(r.headers.get('cache-control'), 'no-store');
  const piso = await r.json();
  assert.deepEqual(Object.keys(piso).sort(), ['camera', 'expires_at', 'generation', 'holder']);
  assert.equal(piso.holder, 'bot');
  assert.equal(piso.camera, 'entrada');
  assert.equal(piso.generation, tomado.generation + 1);
  assert.ok(Date.parse(piso.expires_at) > Date.now());
  assert.deepEqual((await estado()).floor, piso);

  // La misma generación ya no vale: el piso es del bot.
  const repetido = await post('/pwa/audio/floor/handback', { camera: 'entrada', generation: tomado.generation });
  assert.equal(repetido.status, 409);
  await repetido.arrayBuffer();
  const delBot = await post('/pwa/audio/floor/handback', { camera: 'entrada', generation: piso.generation });
  assert.equal(delBot.status, 409, 'solo se devuelve un piso owner');
  await delBot.arrayBuffer();
  assert.deepEqual((await estado()).floor, piso, 'un 409 no cambia el piso');
});

test('C: handback con generación vieja, otra cámara o piso libre responde 409 y no cambia nada', async () => {
  const { post } = await sesion();
  const libre = await (await post('/pwa/audio/floor/release', { holder: 'owner', generation: (await estado()).floor.generation })).json();
  assert.equal(libre.holder, 'idle');
  const enLibre = await post('/pwa/audio/floor/handback', { camera: 'entrada', generation: libre.generation });
  assert.equal(enLibre.status, 409, 'sin piso owner no hay nada que devolver');
  await enLibre.arrayBuffer();

  const tomado = await (await post('/pwa/audio/floor/acquire', { holder: 'owner', camera: 'entrada', ttl_s: 300 })).json();
  for (const body of [
    { camera: 'entrada', generation: tomado.generation - 1 },
    { camera: 'entrada', generation: tomado.generation + 1 },
    { camera: 'trasera', generation: tomado.generation },
  ]) {
    const r = await post('/pwa/audio/floor/handback', body);
    assert.equal(r.status, 409, JSON.stringify(body));
    await r.arrayBuffer();
  }
  assert.deepEqual((await estado()).floor, tomado);
});

test('C: handback valida el cuerpo: 422 lo mal formado, 404 la cámara desconocida', async () => {
  const { post } = await sesion();
  for (const body of [
    {},
    { camera: 'entrada' },
    { generation: 1 },
    { camera: 'entrada', generation: '1' },
    { camera: 'entrada', generation: 1.5 },
    { camera: 'entrada', generation: -1 },
    { camera: 'MALA', generation: 1 },
    { camera: '../x', generation: 1 },
    { camera: 7, generation: 1 },
  ]) {
    const r = await post('/pwa/audio/floor/handback', body);
    assert.equal(r.status, 422, JSON.stringify(body));
    await r.arrayBuffer();
  }
  const desconocida = await post('/pwa/audio/floor/handback', { camera: 'desconocida', generation: 1 });
  assert.equal(desconocida.status, 404);
  await desconocida.arrayBuffer();
});
```

Rojo: `bash $S/verificar.sh iweb 1 --rojo 'cd web && node --test tests/v2-dev-server.test.js'` → falla (9 de 11).

**Paso 2 — renombre de fixtures (E).** Un solo comando, exacto, desde la raíz:

```bash
cd web/tests && sed -i -e 's/porton/entrada/g' -e 's/Portón/Entrada/g' -e 's/Porton/Entrada/g' \
  -e 's/PORTON/ENTRADA/g' -e "s/'patio_2'/'trasera'/g" -e "s/name: 'Patio'/name: 'Trasera'/g" \
  -e "s/camera: 'patio'/camera: 'trasera'/g" -e "s/id: 'patio'/id: 'trasera'/g" \
  api.test.js app-live.test.js dev-server.test.js mic.test.js sdp.test.js state.test.js sw.test.js dev-server.mjs
```

Ajustes a tests existentes, todos por el contrato v2 y ninguno debilita una aserción:
- los siete archivos de arriba: solo cambia el **nombre** de la cámara de ejemplo (E). El relé `luz_patio` no se
  toca (no es cámara). Las cadenas inválidas siguen siendo inválidas (`'/live/Entrada'`, `'ENTRADA'` en mayúsculas).
- `dev-server.test.js`, test «sirve el shell con cabeceras de seguridad y la cookie CSRF legible por JS»: la línea
  `assert.match(cookie, /SameSite=Strict/);` pasa a `assert.match(cookie, /SameSite=Lax/);` (B). El resto igual.

**Paso 3 — `web/tests/dev-server.mjs`** (diff sobre el archivo ya renombrado; aplicar tal cual):

```diff
--- a/web/tests/dev-server.mjs
+++ b/web/tests/dev-server.mjs
@@ -32,4 +32,6 @@
 const MAX_BODY = 64 * 1024;
 const MAX_DRAIN = 1024 * 1024;
+/** TTL del piso `bot` tras un handback: valor del doble, no del contrato. */
+const BOT_TTL_S = 120;
 
 const CSP = [
@@ -51,5 +53,5 @@
   res.setHeader('X-Content-Type-Options', 'nosniff');
   res.setHeader('Referrer-Policy', 'no-referrer');
-  res.setHeader('Permissions-Policy', 'microphone=(self), camera=(), geolocation=()');
+  res.setHeader('Permissions-Policy', 'microphone=(self), camera=()');
 }
 
@@ -158,5 +160,5 @@
   }
 
-  async function estatico(res, relativo) {
+  async function estatico(res, relativo, { conCookie = false } = {}) {
     // `relativo` sale de la lista blanca: no puede salir de web/.
     const archivo = path.join(WEB, relativo);
@@ -169,12 +171,30 @@
     }
     cabecerasSeguridad(res);
-    res.writeHead(200, {
-      'Content-Type': TIPOS[path.extname(archivo)] ?? 'application/octet-stream',
-      // Sin HttpOnly: la PWA tiene que poder leerla para mandar el CSRF.
-      'Set-Cookie': `sentinel_csrf=${csrf}; Path=/; SameSite=Strict`,
-    });
+    const cabeceras = { 'Content-Type': TIPOS[path.extname(archivo)] ?? 'application/octet-stream' };
+    // Contrato v2 (B): la cookie se pone solo al servir `/` y `/live/{camera}`.
+    // Sin HttpOnly: la PWA tiene que poder leerla para mandar el CSRF.
+    if (conCookie) cabeceras['Set-Cookie'] = `sentinel_csrf=${csrf}; Path=/; Secure; SameSite=Lax`;
+    res.writeHead(200, cabeceras);
     res.end(contenido);
   }
 
+  /**
+   * Contrato v2 (B): el canje de `?t=` responde 303 a la misma ruta sin el
+   * token. `ruta` ya está validada por quien llama (es `/` o `/live/<id>`),
+   * así que `Location` nunca puede apuntar a otro host. El doble no valida el
+   * token ni crea sesión: eso es de core.
+   */
+  function canjear(res, ruta, url) {
+    const resto = new URLSearchParams(url.searchParams);
+    resto.delete('t');
+    const consulta = resto.toString();
+    cabecerasSeguridad(res);
+    res.writeHead(303, {
+      Location: ruta + (consulta ? `?${consulta}` : ''),
+      'Cache-Control': 'no-store',
+    });
+    res.end();
+  }
+
   function csrfOk(req) {
     const cabecera = req.headers['x-sentinel-csrf'];
@@ -280,4 +300,34 @@
     }
 
+    if (method === 'POST' && pathname === '/pwa/audio/floor/handback') {
+      const body = await leerJson(req);
+      if (typeof body.camera !== 'string' || !/^[a-z0-9_]{1,32}$/.test(body.camera)) {
+        json(res, 422, { detail: 'cámara inválida' });
+        return;
+      }
+      if (!Number.isInteger(body.generation) || body.generation < 0) {
+        json(res, 422, { detail: 'generación inválida' });
+        return;
+      }
+      if (!state.cameras.some((c) => c.id === body.camera)) {
+        json(res, 404, { detail: 'cámara desconocida' });
+        return;
+      }
+      const { floor } = state;
+      if (floor.holder !== 'owner' || floor.generation !== body.generation || floor.camera !== body.camera) {
+        json(res, 409, { detail: 'el piso no es owner con esa generación' });
+        return;
+      }
+      // Core además publica `agent/control start`; el doble no tiene MQTT.
+      state.floor = {
+        holder: 'bot',
+        generation: floor.generation + 1,
+        camera: body.camera,
+        expires_at: new Date(Date.now() + BOT_TTL_S * 1000).toISOString(),
+      };
+      json(res, 200, state.floor);
+      return;
+    }
+
     const live = /^\/pwa\/live\/([a-z0-9_]{1,32})\/webrtc$/.exec(pathname);
     if (method === 'POST' && live) {
@@ -312,5 +362,9 @@
       }
       if (url.pathname === '/') {
-        await estatico(res, 'index.html');
+        if (url.searchParams.has('t')) {
+          canjear(res, '/', url);
+          return;
+        }
+        await estatico(res, 'index.html', { conCookie: true });
         return;
       }
@@ -321,5 +375,9 @@
           return;
         }
-        await estatico(res, 'live.html');
+        if (url.searchParams.has('t')) {
+          canjear(res, `/live/${live[1]}`, url);
+          return;
+        }
+        await estatico(res, 'live.html', { conCookie: true });
         return;
       }
```

Contrato de la ruta nueva del doble: `POST /pwa/audio/floor/handback` con CSRF (si no, 403, como toda mutación);
422 si `camera` no cumple `^[a-z0-9_]{1,32}$` o `generation` no es entero ≥ 0; 404 si la cámara no existe; 409 si
el piso no es `owner` con esa generación y esa cámara; 200 con `<floor>` `holder=bot`, `generation+1`.
`Location` del 303 se arma solo con la ruta ya validada (`/` o `/live/<id>`) y el resto de la consulta: nunca con
el host ni con la ruta cruda del cliente.

Verde: `bash $S/verificar.sh iweb 1 'cd web && node --test "tests/*.test.js"'` → `# pass 118`, `# fail 0`.

Criterios de aceptación: los 11 tests nuevos pasan; los 107 existentes pasan; `grep -rn "porton" web/` no devuelve
nada; la CSP del doble no cambia. Commit: `git commit --only -- web/tests` con mensaje en español, sin atribución.

## Tarea 2 — Cliente `handBackFloor` y micrófono `handBackToBot`

Archivos: `web/tests/v2-handback.test.js` (nuevo), `web/js/api.js`, `web/js/mic.js`.

**Paso 1 — test nuevo, completo** (`web/tests/v2-handback.test.js`):

```js
/**
 * Contrato v2 (C): «Devolver al Bot» es `POST /pwa/audio/floor/handback`
 * `{camera, generation}`. Aquí el cliente (`js/api.js`) y el controlador del
 * micrófono (`js/mic.js`); el pegamento con el DOM va en `v2-live.test.js`.
 */

import { test } from 'node:test';
import assert from 'node:assert/strict';
import { ApiError, createApi } from '../js/api.js';
import { createMic } from '../js/mic.js';
import { createDevServer } from './dev-server.mjs';

const CSRF_COOKIE = 'valor_de_prueba';
const BOT = { holder: 'bot', generation: 12, camera: 'entrada', expires_at: '2026-11-22T03:02:00Z' };

const json = (body, status = 200) =>
  new Response(JSON.stringify(body), { status, headers: { 'Content-Type': 'application/json' } });

function cliente(responder, cookie = `sentinel_csrf=${CSRF_COOKIE}`) {
  const calls = [];
  const api = createApi({
    fetch: async (url, init = {}) => {
      calls.push({ url, init });
      return responder(url, init);
    },
    getCookie: () => cookie,
    timeoutMs: 50,
  });
  return { api, calls };
}

// ---------- js/api.js ----------

test('handBackFloor: POST /pwa/audio/floor/handback con {camera, generation} y CSRF', async () => {
  const { api, calls } = cliente(() => json(BOT));
  const piso = await api.handBackFloor('entrada', 11);
  assert.deepEqual(piso, BOT);
  assert.equal(calls.length, 1);
  assert.equal(calls[0].url, '/pwa/audio/floor/handback');
  assert.equal(calls[0].init.method, 'POST');
  assert.deepEqual(JSON.parse(calls[0].init.body), { camera: 'entrada', generation: 11 });
  const headers = new Headers(calls[0].init.headers);
  assert.equal(headers.get('X-Sentinel-CSRF'), CSRF_COOKIE);
  assert.equal(headers.get('Content-Type'), 'application/json');
  assert.equal(calls[0].init.credentials, 'same-origin');
  assert.equal(calls[0].init.redirect, 'error');
  assert.ok(calls[0].init.signal instanceof AbortSignal, 'lleva tiempo máximo');
});

test('handBackFloor: datos inválidos no salen a la red', async () => {
  const { api, calls } = cliente(() => json(BOT));
  const invalid = (e) => e instanceof ApiError && e.code === 'invalid';
  await assert.rejects(api.handBackFloor('MALA', 1), invalid);
  await assert.rejects(api.handBackFloor('../x', 1), invalid);
  await assert.rejects(api.handBackFloor('', 1), invalid);
  await assert.rejects(api.handBackFloor('entrada', -1), invalid);
  await assert.rejects(api.handBackFloor('entrada', 1.5), invalid);
  await assert.rejects(api.handBackFloor('entrada', '1'), invalid);
  await assert.rejects(api.handBackFloor('entrada', null), invalid);
  assert.equal(calls.length, 0);
});

test('handBackFloor: sin cookie CSRF no se envía; 409 es conflict; el piso llega normalizado', async () => {
  const sin = cliente(() => json(BOT), 'otra=1');
  await assert.rejects(sin.api.handBackFloor('entrada', 1), (e) => e.code === 'csrf');
  assert.equal(sin.calls.length, 0);

  const viejo = cliente(() => json({ detail: 'generación vieja' }, 409));
  await assert.rejects(viejo.api.handBackFloor('entrada', 1), (e) => e.code === 'conflict' && e.status === 409);

  const raro = cliente(() => json({ ...BOT, camera: '<b>', extra: 'x' }));
  assert.deepEqual(await raro.api.handBackFloor('entrada', 1), { ...BOT, camera: null });
});

// ---------- js/mic.js ----------

function fakeTrack() {
  const t = new EventTarget();
  t.enabled = true;
  t.stopped = false;
  t.stop = () => { t.stopped = true; };
  return t;
}

function harness(overrides = {}) {
  const h = { generation: 10, tracks: [], replaced: [], acquire: [], release: [], handback: [], timers: [], changes: [] };
  h.api = {
    acquireFloor: async (camera, ttlS) => {
      h.acquire.push({ camera, ttlS });
      h.generation += 1;
      return { holder: 'owner', generation: h.generation, camera, expires_at: null };
    },
    releaseFloor: async (generation, opts) => {
      h.release.push({ generation, opts });
      return { holder: 'idle', generation: generation + 1, camera: null, expires_at: null };
    },
    handBackFloor: async (camera, generation) => {
      // Lo que importa del orden: al salir a la red la pista ya está cerrada.
      h.handback.push({ camera, generation, pistas: h.tracks.map((t) => ({ enabled: t.enabled, stopped: t.stopped })) });
      if (overrides.handBackFloor) return overrides.handBackFloor(camera, generation);
      return { holder: 'bot', generation: generation + 1, camera, expires_at: null };
    },
  };
  h.mic = createMic({
    api: h.api,
    camera: 'entrada',
    sender: { replaceTrack: async (t) => { h.replaced.push(t); } },
    getUserMedia: async () => {
      const track = fakeTrack();
      h.tracks.push(track);
      return { getAudioTracks: () => [track] };
    },
    onChange: (s) => h.changes.push(s),
    setTimer: (fn, ms) => { const t = { fn, ms, cleared: false }; h.timers.push(t); return t; },
    clearTimer: (t) => { if (t) t.cleared = true; },
  });
  return h;
}

test('handBackToBot: cierra la pista antes de la red y llama a handback con la generación propia', async () => {
  const h = harness();
  await h.mic.startTalking();
  const gen = h.mic.state.generation;
  assert.equal(h.tracks[0].enabled, true, 'estaba al aire');

  const piso = await h.mic.handBackToBot();

  assert.deepEqual(h.handback.map(({ camera, generation }) => ({ camera, generation })), [{ camera: 'entrada', generation: gen }]);
  assert.deepEqual(h.handback[0].pistas, [{ enabled: false, stopped: true }], 'la pista se cerró antes de salir a la red');
  assert.equal(h.release.length, 0, 'devolver al Bot no es release');
  assert.deepEqual(piso, { holder: 'bot', generation: gen + 1, camera: 'entrada', expires_at: null });
  assert.equal(h.replaced.at(-1), null, 'la pista se quita del emisor');
  const s = h.mic.state;
  assert.equal(s.hasFloor, false);
  assert.equal(s.generation, null);
  assert.equal(s.transmitting, false);
  assert.equal(s.closed, false, 'se puede volver a hablar');
  assert.equal(s.error, null);
  assert.equal(h.timers.filter((t) => !t.cleared).length, 0, 'no queda renovación programada');

  await h.mic.startTalking();
  assert.equal(h.tracks.length, 2);
  assert.equal(h.tracks[1].enabled, true);
});

test('handBackToBot con 409: error en texto, pista cerrada, sin release', async () => {
  const h = harness({ handBackFloor: async () => { throw new ApiError('conflict', 409); } });
  await h.mic.startTalking();

  const piso = await h.mic.handBackToBot();

  assert.equal(piso, null);
  assert.equal(h.handback.length, 1);
  assert.equal(h.release.length, 0);
  assert.equal(h.tracks[0].stopped, true);
  assert.equal(h.tracks[0].enabled, false);
  const s = h.mic.state;
  assert.equal(typeof s.error, 'string');
  assert.match(s.error, /No se pudo devolver al Bot/);
  assert.match(s.error, /cambió de manos/);
  assert.equal(s.hasFloor, false);
  assert.equal(s.transmitting, false);
  assert.equal(h.changes.at(-1).error, s.error, 'el error se notifica a la vista');
});

test('handBackToBot con la red caída: error en texto sin detalles internos, pista cerrada', async () => {
  const h = harness({ handBackFloor: async () => { throw new ApiError('network'); } });
  await h.mic.startTalking();
  assert.equal(await h.mic.handBackToBot(), null);
  assert.equal(h.tracks[0].stopped, true);
  assert.equal(h.mic.state.error, 'No se pudo devolver al Bot. No hay conexión con la casa. Revisa la red.');

  const raro = harness({ handBackFloor: async () => { throw new Error('ECONNREFUSED 10.0.0.7:8443'); } });
  await raro.mic.startTalking();
  assert.equal(await raro.mic.handBackToBot(), null);
  assert.doesNotMatch(raro.mic.state.error, /ECONNREFUSED|10\.0\.0\.7/);
  assert.equal(raro.tracks[0].stopped, true);
});

test('handBackToBot sin piso propio: no sale a la red y lo dice en texto', async () => {
  const h = harness();
  assert.equal(await h.mic.handBackToBot(), null);
  assert.equal(h.handback.length, 0);
  assert.equal(h.release.length, 0);
  assert.match(h.mic.state.error, /No tienes el audio/);
});

test('hangUp (Colgar) sigue con release y nunca llama a handback', async () => {
  const h = harness();
  await h.mic.startTalking();
  const gen = h.mic.state.generation;
  await h.mic.hangUp();
  assert.deepEqual(h.release.map((r) => r.generation), [gen]);
  assert.equal(h.handback.length, 0);
  assert.equal(h.tracks[0].stopped, true);
  assert.equal(h.mic.state.closed, true);
});

test('pageHide sigue con release keepalive y nunca llama a handback', async () => {
  const h = harness();
  await h.mic.startTalking();
  const gen = h.mic.state.generation;
  h.mic.pageHide();
  assert.deepEqual(h.release, [{ generation: gen, opts: { keepalive: true } }]);
  assert.equal(h.handback.length, 0);
});

// ---------- cliente real contra el doble ----------

test('el cliente real hace el relevo owner → bot contra el doble', async (t) => {
  const server = createDevServer();
  await new Promise((resolve) => server.listen(0, '127.0.0.1', resolve));
  t.after(() => new Promise((resolve) => server.close(resolve)));
  const base = `http://127.0.0.1:${server.address().port}`;
  const first = await fetch(`${base}/`);
  await first.arrayBuffer();
  const cookie = first.headers.getSetCookie().map((c) => c.split(';')[0]).join('; ');
  const api = createApi({
    fetch: (ruta, init) => fetch(base + ruta, { ...init, headers: { ...init.headers, Cookie: cookie } }),
    getCookie: () => cookie,
    timeoutMs: 2000,
  });

  const tomado = await api.acquireFloor('entrada', 300);
  await assert.rejects(api.handBackFloor('entrada', tomado.generation - 1), (e) => e.code === 'conflict');
  await assert.rejects(api.handBackFloor('trasera', tomado.generation), (e) => e.code === 'conflict');
  assert.equal((await api.getState()).floor.holder, 'owner', 'un 409 no suelta el piso');

  const piso = await api.handBackFloor('entrada', tomado.generation);
  assert.equal(piso.holder, 'bot');
  assert.equal(piso.camera, 'entrada');
  assert.equal(piso.generation, tomado.generation + 1);
  assert.deepEqual((await api.getState()).floor, piso);
  await assert.rejects(api.handBackFloor('entrada', tomado.generation), (e) => e.code === 'conflict');
});
```

Rojo: `bash $S/verificar.sh iweb 2 --rojo 'cd web && node --test tests/v2-handback.test.js'` → falla (8 de 10).

**Paso 2 — `web/js/api.js`**: método nuevo, mismas reglas que los demás (URL relativa, validar antes de la red,
CSRF por `postJson`, tiempo máximo, piso normalizado):

```diff
--- a/web/js/api.js
+++ b/web/js/api.js
@@ -213,4 +213,15 @@
     },
 
+    /**
+     * «Devolver al Bot» (contrato v2, C): core suelta el piso `owner` de esa
+     * generación, toma `bot` y arranca al asistente. Devuelve el piso nuevo.
+     */
+    async handBackFloor(camera, generation) {
+      if (!isValidId(camera)) throw new ApiError('invalid');
+      if (!Number.isInteger(generation) || generation < 0) throw new ApiError('invalid');
+      const response = await postJson('/pwa/audio/floor/handback', { camera, generation });
+      return normalizeFloor(await readJson(response));
+    },
+
     /** Oferta SDP del navegador; devuelve la respuesta SDP del servidor. */
     async sendOffer(camera, sdp) {
```

**Paso 3 — `web/js/mic.js`**: `handBack` no cambia de código (solo su comentario); se agrega `handBackToBot`:

```diff
--- a/web/js/mic.js
+++ b/web/js/mic.js
@@ -255,5 +255,5 @@
   }
 
-  /** «Devolver al Bot»: cierra la pista y devuelve el piso. */
+  /** Suelta el micrófono y libera el piso (`release`): lo usa «Colgar». */
   async function handBack() {
     const { oldTrack, gen } = releaseLocal();
@@ -280,5 +280,44 @@
   }
 
-  /** «Colgar»: como devolver al Bot, pero además deja el controlador cerrado. */
+  /**
+   * «Devolver al Bot» (contrato v2, C): cierra la pista **antes** de salir a la
+   * red y pide a core el relevo `owner → bot` con la generación propia.
+   * Devuelve el piso nuevo, o `null` si no había piso propio o core lo negó;
+   * en ese caso el motivo queda en `state.error` (texto) y la pista ya está
+   * cerrada. Nunca hace `release`.
+   */
+  async function handBackToBot() {
+    error = null;
+    notice = null;
+    const { oldTrack, gen } = releaseLocal();
+    const detachment = oldTrack ? sender.replaceTrack(null) : null;
+    const handed = gen !== null ? api.handBackFloor(camera, gen) : null;
+    if (detachment) {
+      try {
+        await detachment;
+      } catch {
+        // El emisor ya estaba vacío.
+      }
+    }
+    if (!handed) {
+      error = 'No tienes el audio: no hay nada que devolver al Bot.';
+      notify();
+      return null;
+    }
+    try {
+      const floor = await handed;
+      notify();
+      return floor;
+    } catch (err) {
+      error =
+        err instanceof ApiError && err.code === 'conflict'
+          ? 'No se pudo devolver al Bot: el audio ya cambió de manos.'
+          : `No se pudo devolver al Bot. ${messageFor(err)}`;
+      notify();
+      return null;
+    }
+  }
+
+  /** «Colgar»: suelta micrófono y piso, y además deja el controlador cerrado. */
   async function hangUp() {
     closed = true;
@@ -351,4 +390,5 @@
 
     handBack,
+    handBackToBot,
     hangUp,
     pageHide,
```

Verde: `bash $S/verificar.sh iweb 2 'cd web && node --test "tests/*.test.js"'` → `# pass 128`, `# fail 0`.

Criterios de aceptación: la invariante de `mic.js` (`track.enabled === talking && hasFloor && !closed`) se
mantiene; `handBackToBot` nunca llama a `releaseFloor`; `hangUp` y `pageHide` nunca llaman a `handBackFloor`; el
texto de error no contiene el mensaje crudo del servidor ni direcciones. Ningún test existente se modifica en esta
tarea. Commit: `git commit --only -- web/js/api.js web/js/mic.js web/tests/v2-handback.test.js`.

## Tarea 3 — Vista en vivo: el botón usa handback y muestra el piso nuevo

Archivos: `web/tests/v2-live.test.js` (nuevo), `web/js/app-live.js`, `web/sw.js`, `web/tests/shell.test.js`.
`web/live.html` y `web/css/app.css` **no cambian** (los botones ya existen con ícono y texto).

**Paso 1 — test nuevo, completo** (`web/tests/v2-live.test.js`):

```js
/**
 * Contrato v2 (C) en la vista en vivo (`js/app-live.js`), con un DOM mínimo:
 * «🤖 Devolver al Bot» llama a handback con la generación propia y pinta el
 * piso nuevo; un 409 se dice en texto y deja la pista cerrada; «🔴 Colgar»
 * sigue con release y nunca llama a handback.
 */

import { test, after } from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';

const WEB = fileURLToPath(new URL('..', import.meta.url));

const GLOBALES = ['document', 'window', 'location', 'history', 'navigator', 'fetch', 'RTCPeerConnection', 'MediaStream'];
const ORIGINALES = new Map(GLOBALES.map((n) => [n, Object.getOwnPropertyDescriptor(globalThis, n)]));

after(() => {
  for (const [nombre, desc] of ORIGINALES) {
    if (desc) Object.defineProperty(globalThis, nombre, desc);
    else delete globalThis[nombre];
  }
});

function definir(nombre, valor) {
  Object.defineProperty(globalThis, nombre, { value: valor, configurable: true, writable: true });
}

class FakeElement {
  constructor(id = '') {
    this.id = id;
    this.attributes = new Map();
    this.listeners = new Map();
    this._text = '';
    this.hidden = false;
    this.disabled = false;
    this.checked = false;
    this.value = '';
  }
  get textContent() { return this._text; }
  set textContent(valor) { this._text = valor === null || valor === undefined ? '' : String(valor); }
  setAttribute(nombre, valor) { this.attributes.set(nombre, String(valor)); }
  getAttribute(nombre) { return this.attributes.has(nombre) ? this.attributes.get(nombre) : null; }
  removeAttribute(nombre) { this.attributes.delete(nombre); }
  addEventListener(tipo, fn) {
    if (!this.listeners.has(tipo)) this.listeners.set(tipo, []);
    this.listeners.get(tipo).push(fn);
  }
  removeEventListener(tipo, fn) {
    const lista = this.listeners.get(tipo) ?? [];
    const i = lista.indexOf(fn);
    if (i >= 0) lista.splice(i, 1);
  }
  click() {
    for (const fn of [...(this.listeners.get('click') ?? [])]) fn({ type: 'click', target: this, preventDefault() {} });
  }
  querySelector() { return null; }
}

const GEN = 7;
const OWNER = { holder: 'owner', generation: GEN, camera: 'entrada', expires_at: null };
const BOT = { holder: 'bot', generation: GEN + 1, camera: 'entrada', expires_at: null };
const IDLE = { holder: 'idle', generation: GEN + 1, camera: null, expires_at: null };
const ESTADO = {
  mode: 'home',
  floor: { holder: 'idle', generation: GEN - 1, camera: null, expires_at: null },
  cameras: [{ id: 'entrada', name: 'Entrada' }, { id: 'trasera', name: 'Trasera' }],
  relays: [],
  phrases: [],
};

const json = (body, status = 200) =>
  new Response(JSON.stringify(body), { status, headers: { 'Content-Type': 'application/json' } });

let contador = 0;

/**
 * Levanta `app-live.js` en `/live/entrada`, en modo «micrófono abierto» (un
 * toque), y deja a la persona hablando con el piso `owner` de generación 7.
 */
async function alAire({ handback = () => json(BOT) } = {}) {
  const elementos = new Map();
  for (const id of ['video', 'talk', 'talk-label', 'hand-back', 'hang-up', 'reconnect', 'sound-toggle', 'conn-icon',
    'conn-text', 'mic-icon', 'mic-text', 'floor-icon', 'floor-text', 'live-title', 'announcer', 'error',
    'mic-mode-ptt', 'mic-mode-open']) {
    elementos.set(id, new FakeElement(id));
  }
  for (const id of ['talk', 'hand-back', 'hang-up']) elementos.get(id).disabled = true;
  elementos.get('reconnect').hidden = true;
  elementos.get('mic-mode-ptt').value = 'ptt';
  elementos.get('mic-mode-open').value = 'open';
  elementos.get('mic-mode-open').checked = true;

  // Visible una sola vez: el sondeo hace su primera lectura y no se rearma.
  let visibles = 1;
  definir('document', {
    cookie: 'sentinel_csrf=valor_de_prueba',
    get visibilityState() { return visibles-- > 0 ? 'visible' : 'hidden'; },
    getElementById: (id) => elementos.get(id) ?? null,
    querySelectorAll: (sel) =>
      (sel === 'input[name="mic-mode"]' ? [elementos.get('mic-mode-ptt'), elementos.get('mic-mode-open')] : []),
    addEventListener() {},
    removeEventListener() {},
  });
  definir('window', { addEventListener() {}, removeEventListener() {} });
  definir('history', { replaceState() {} });
  definir('location', { pathname: '/live/entrada', href: 'https://casa.example.ts.net/live/entrada' });

  const pistas = [];
  definir('navigator', {
    mediaDevices: {
      getUserMedia: async () => {
        const pista = new FakeElement('pista');
        pista.enabled = true;
        pista.stopped = false;
        pista.stop = () => { pista.stopped = true; };
        pistas.push(pista);
        return { getAudioTracks: () => [pista] };
      },
    },
  });

  const conexiones = [];
  definir('RTCPeerConnection', class {
    constructor() {
      this.iceGatheringState = 'new';
      this.localDescription = null;
      this.closed = false;
      conexiones.push(this);
    }
    addEventListener() {}
    removeEventListener() {}
    addTransceiver(kind, init) { return { kind, direction: init?.direction, sender: { replaceTrack: async () => {} } }; }
    async createOffer() { return { type: 'offer', sdp: 'v=0\r\nm=video 9 UDP/TLS/RTP/SAVPF 96\r\n' }; }
    async setLocalDescription(desc) {
      this.localDescription = { type: 'offer', sdp: desc?.sdp ?? '' };
      this.iceGatheringState = 'complete';
    }
    async setRemoteDescription() {}
    close() { this.closed = true; }
  });
  definir('MediaStream', class { addTrack() {} });

  const llamadas = [];
  definir('fetch', async (url, init = {}) => {
    const llamada = { url, method: init.method ?? 'GET', body: typeof init.body === 'string' ? init.body : null };
    llamadas.push(llamada);
    if (url.startsWith('/pwa/live/')) return new Response('v=0\r\nanswer\r\n', { status: 201 });
    if (url === '/pwa/audio/floor/acquire') return json(OWNER);
    if (url === '/pwa/audio/floor/handback') return handback(llamada);
    if (url === '/pwa/audio/floor/release') return json(IDLE);
    if (url === '/pwa/state') return json(ESTADO);
    return json({ detail: 'ruta desconocida' }, 404);
  });

  contador += 1;
  await import(`../js/app-live.js?v2=${contador}`);

  const texto = (id) => elementos.get(id).textContent;
  await esperar(() => !elementos.get('talk').disabled && texto('floor-text') !== '', 'la vista conecta y lee el estado');
  elementos.get('talk').click();
  await esperar(() => texto('mic-text') === 'Micrófono al aire: te están escuchando', 'el micrófono sale al aire');
  assert.equal(pistas.length, 1);
  assert.equal(pistas[0].enabled, true);

  const a = (ruta) => llamadas.filter((l) => l.url === ruta);
  return { elementos, texto, pistas, llamadas, conexiones, a };
}

async function esperar(condicion, que, limiteMs = 3000) {
  const inicio = Date.now();
  while (!condicion()) {
    if (Date.now() - inicio > limiteMs) throw new Error(`tiempo agotado esperando: ${que}`);
    await new Promise((r) => setImmediate(r));
  }
}

test('«Devolver al Bot» llama a handback con la cámara y la generación propia, y muestra el piso nuevo', async () => {
  const v = await alAire();
  assert.equal(v.texto('floor-text'), 'Audio libre: nadie habla', 'lo último que dijo el sondeo');

  v.elementos.get('hand-back').click();
  await esperar(() => v.a('/pwa/audio/floor/handback').length === 1, 'la llamada a handback');
  await esperar(() => v.texto('floor-text') !== 'Audio libre: nadie habla', 'el piso nuevo en pantalla');

  const [llamada] = v.a('/pwa/audio/floor/handback');
  assert.equal(llamada.method, 'POST');
  assert.deepEqual(JSON.parse(llamada.body), { camera: 'entrada', generation: GEN });
  assert.equal(v.a('/pwa/audio/floor/release').length, 0, 'devolver al Bot no es release');

  assert.equal(v.texto('floor-text'), 'Habla el asistente automático (Entrada)');
  assert.equal(v.texto('floor-icon'), '🤖');
  assert.equal(v.pistas[0].stopped, true);
  assert.equal(v.pistas[0].enabled, false);
  assert.equal(v.texto('mic-text'), 'Micrófono apagado');
  assert.equal(v.texto('error'), '');
  assert.equal(v.conexiones[0].closed, false, 'la cámara se sigue viendo');
  await esperar(() => v.elementos.get('hand-back').disabled === false, 'el botón vuelve a quedar disponible');
  await esperar(() => v.texto('announcer') === 'Habla el asistente automático (Entrada)', 'el anuncio al lector de pantalla');
});

test('handback con 409: el error se muestra en texto y la pista queda cerrada', async () => {
  const v = await alAire({ handback: () => json({ detail: 'generación vieja' }, 409) });

  v.elementos.get('hand-back').click();
  await esperar(() => v.texto('error') !== '', 'el error en pantalla');

  assert.equal(v.a('/pwa/audio/floor/handback').length, 1);
  assert.match(v.texto('error'), /^⚠️ No se pudo devolver al Bot: el audio ya cambió de manos\.$/);
  assert.doesNotMatch(v.texto('error'), /409|generación vieja|detail/, 'sin detalles del servidor');
  assert.equal(v.pistas[0].stopped, true, 'la pista queda cerrada');
  assert.equal(v.pistas[0].enabled, false);
  assert.equal(v.texto('mic-text'), 'Micrófono apagado');
  assert.equal(v.texto('floor-text'), 'Audio libre: nadie habla', 'no se pinta un piso que core no concedió');
  assert.equal(v.a('/pwa/audio/floor/release').length, 0);
  await esperar(() => v.elementos.get('hand-back').disabled === false, 'el botón vuelve a quedar disponible');
});

test('«Colgar» sigue con release y no llama a handback', async () => {
  const v = await alAire();

  v.elementos.get('hang-up').click();
  await esperar(() => v.conexiones[0].closed, 'la conexión cerrada');

  const sueltas = v.a('/pwa/audio/floor/release');
  assert.equal(sueltas.length, 1);
  assert.deepEqual(JSON.parse(sueltas[0].body), { holder: 'owner', generation: GEN });
  assert.equal(v.a('/pwa/audio/floor/handback').length, 0, 'Colgar no arranca al Bot');
  assert.equal(v.pistas[0].stopped, true);
  assert.equal(v.elementos.get('hand-back').disabled, true);
  assert.equal(v.elementos.get('reconnect').hidden, false);
});

test('el shell cambió: el service worker sube de versión y el HTML sigue sin inline', () => {
  const sw = readFileSync(`${WEB}sw.js`, 'utf8');
  assert.match(sw, /const VERSION = 'v2';/);
  const html = readFileSync(`${WEB}live.html`, 'utf8');
  assert.doesNotMatch(html, /<script(?![^>]*\bsrc=)[^>]*>|<style\b|\sstyle=|\son[a-z]+=/i, 'live.html sin script, estilo ni eventos inline');
  assert.match(html, /id="hand-back"[^>]*>[\s\S]*?🤖[\s\S]*?Devolver al Bot/);
  assert.match(html, /id="hang-up"[^>]*>[\s\S]*?🔴[\s\S]*?Colgar/);
});
```

Rojo: `bash $S/verificar.sh iweb 3 --rojo 'cd web && node --test tests/v2-live.test.js'` → falla (3 de 4).

**Paso 2 — `web/js/app-live.js`**:

```diff
--- a/web/js/app-live.js
+++ b/web/js/app-live.js
@@ -53,4 +53,10 @@
 }
 
+/** Quién tiene el audio: ícono y texto, nunca solo color. */
+function pintarPiso(floor, cameras) {
+  setText($('#floor-icon'), floorIcon(floor));
+  setText($('#floor-text'), floorLabel(floor, cameras));
+}
+
 /** Estado del micrófono: texto e ícono, nunca solo color. */
 function pintarMicrofono(state) {
@@ -200,8 +206,18 @@
     showError(null);
     if (!mic) return;
+    handBack.disabled = true;
     try {
-      await mic.handBack();
+      // El error, si lo hay, llega en texto por `pintarMicrofono`.
+      const floor = await mic.handBackToBot();
+      if (floor) {
+        const cameras = anterior ? anterior.cameras : [];
+        pintarPiso(floor, cameras);
+        announce([floorLabel(floor, cameras)]);
+        if (anterior) anterior = { ...anterior, floor };
+      }
     } catch (error) {
       showError(error);
+    } finally {
+      handBack.disabled = pc === null;
     }
   });
@@ -249,6 +265,5 @@
       const camara = state.cameras.find((c) => c.id === camera);
       setText($('#live-title'), camara ? `${camara.name || camara.id} · En vivo` : 'En vivo');
-      setText($('#floor-icon'), floorIcon(state.floor));
-      setText($('#floor-text'), floorLabel(state.floor, state.cameras));
+      pintarPiso(state.floor, state.cameras);
       announce(describeChanges(anterior, state));
       anterior = state;
```

El botón se bloquea mientras dura la llamada (evita el doble toque) y se restaura según haya conexión. El piso
nuevo se anuncia en la región `polite` y se guarda en `anterior` para que el sondeo no lo repita. Nada de estilos ni
eventos inline: todo sigue por `addEventListener` y `textContent` (lo vigila `shell.test.js`).

**Paso 3 — `web/sw.js`**: `const VERSION = 'v1';` → `const VERSION = 'v2';` (regla de despliegue, `sw.js:11`).

**Paso 4 — ajuste de un test existente** por el contrato v2 (C): en `web/tests/shell.test.js`, test «el pegamento
conecta los módulos probados», la lista de usos cambia `'.handBack()'` por `'.handBackToBot()'` (el botón ya no
llama a `release`). No se quita ningún otro elemento de la lista.

Verde: `bash $S/verificar.sh iweb 3 'cd web && node --test "tests/*.test.js"'` → `# pass 132`, `# fail 0`.

Criterios de aceptación: «Devolver al Bot» manda `{camera, generation}` con la generación del piso propio y no
llama a `release`; con 409 `#error` muestra `⚠️ No se pudo devolver al Bot: el audio ya cambió de manos.` y la pista
queda `stopped` y `enabled=false`; «Colgar» llama a `release` y nunca a handback; la conexión de video no se cierra
al devolver. Commit: `git commit --only -- web/js/app-live.js web/sw.js web/tests/shell.test.js web/tests/v2-live.test.js`.

## Verificación final

```bash
bash $S/verificar.sh iweb final 'cd web && node --test "tests/*.test.js"'
bash $S/verificar.sh iweb final 'for f in web/js/*.js web/sw.js web/tests/*.mjs; do node --check "$f" || exit 1; done'
bash $S/verificar.sh iweb final 'red-team-fuzzer .'
bash $S/verificar.sh iweb final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh iweb final 'test -z "$(git status --porcelain -- . ":!web" ":!.superpowers")"'
```

Esperado: 132 pruebas, 0 fallos; los dos escáneres con salida 0 (salida 1 = hallazgo alto, se corrige); el último
comando confirma que no se tocó nada fuera de `web/`. Los commits son en español, sin `Co-Authored-By` ni otra
atribución, con `git commit --only -- <rutas>`, y sin push.

## Fuera de alcance

- `services/`, `deploy/`, `config/` y `docs/`: core implementa la ruta real, el puerto 8443 y
  `PWA_TRUST_TAILSCALE_HEADER` en su carril.
- `web/index.html`, `web/live.html`, `web/css/app.css`, `web/js/app-index.js`, `web/js/state.js`, `web/js/sdp.js`,
  `web/js/ptt.js`, `web/js/ui.js`: no cambian.
- Validar el token `?t=` o crear la cookie de sesión en el doble.
- Llamar a handback cuando la PWA no tiene el piso (el contrato exige la generación de un piso `owner`).
- Puntos A, D y F del contrato v2; push y PR.

PLAN_LISTO
