# Plan a11y — hallazgos de la auditoría WCAG 2.2 AA en la PWA (`web/`)

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los comandos corren desde la raíz del worktree
(`/home/cesar/Dev/worktrees/hhs-a11y`, rama `feature/a11y`). Herramientas comprobadas en este Xeon: `node` v22.23.4
(`web/package.json` exige `>=22 <23`), `red-team-fuzzer` y `universal-pattern-detector` en `/usr/local/bin`.
No hay dependencias nuevas: la PWA es JavaScript sin paquetes y los tests usan solo `node:test`.

Este plan se prototipó completo fuera del repo antes de sellar. Los cuatro archivos de test de abajo fallan contra el
código actual (el de la tarea 1 no carga, 9 de 10, 4 de 6 y 7 de 7) y la suite queda en 136, 146, 152 y 159 pruebas
en verde tras las tareas 1, 2, 3 y 4 (hoy: 132). El prototipo se comprobó además en Chromium headless contra
`web/tests/dev-server.mjs`, en claro y oscuro: separación de 8 px entre «Encender» y «Apagar», anuncio «Encendido:
Luz patio» y «Frase enviada a Entrada», `:hover` con `box-shadow` + subrayado, `:active` con `scale: 0.97`, la
etiqueta «Abrir micrófono» sin cámara y el foco que se queda en «Volver a conectar» al fallar de nuevo.

Los diffs de cada tarea son el cambio exacto y ya probado: aplícalos tal cual (con las ediciones normales del
editor; si una línea de contexto no calza, lee el archivo y aplica el mismo cambio, sin rediseñar).

## Diagnóstico

Auditoría WCAG 2.2 AA real de la PWA (Playwright headless). El spec pide que `web/` sea «accesible WCAG 2.2 AA»
(`docs/superpowers/specs/2026-11-22-home-sentinel-design.md:103`). El contrato (`docs/contracts/contratos.md`) no
fija textos de interfaz: nada de este plan cambia rutas, cuerpos ni cabeceras. Solo toca `web/`.

1. **(Alta, 4.1.3) Tras «Colgar», el estado sigue «Conectado» y no se anuncia nada.** `colgar()`
   (`web/js/app-live.js:179-194`) llama a `cerrarConexion()` (`:167-177`), que hace `pc.close()`; `close()` no
   dispara `connectionstatechange`, así que `pintarConexion` (`:47-53`) nunca corre y `#conn-text` conserva
   «Conectado». El click (`:226`) no escribe ningún estado.
2. **(Alta, 4.1.3) «Volver a conectar» que falla de nuevo no se anuncia.** `conectar()` (`:116-161`) no limpia
   `#error`; en el `catch` (`:155-160`) `showError(error)` (`web/js/ui.js:69-78`) escribe el mismo texto y
   `setText` (`web/js/ui.js:42-47`) no toca el DOM si el texto no cambió: `role="alert"` no se vuelve a leer. El
   texto «No se pudo conectar con la cámara» se escribe con `setText` (`:158-159`), sin `announce`.
   **Misma causa en la región `polite`:** `announce` (`web/js/ui.js:55-66`) escribe con `setText`; dos avisos
   iguales seguidos (encender dos veces el mismo relé) dejarían callado al lector la segunda vez.
3. **(Media, 4.1.3 / 3.3.1) El error de red del sondeo queda pegado.** El sondeo del panel
   (`web/js/app-index.js:169-175`) hace `showError(error)` al fallar y nunca lo retira cuando `refrescar()`
   (`:137-146`) vuelve a funcionar. La vista en vivo tiene el mismo defecto (`web/js/app-live.js:262-274`).
4. **(Media, 2.4.3) El foco cae a `<body>`.** `cerrarConexion()` bloquea «Colgar» con el foco puesto
   (`web/js/app-live.js:173-175`); «Devolver al Bot» se bloquea a sí mismo mientras espera (`:208`); y al
   reconectar con éxito «Volver a conectar» se esconde con el foco puesto (`:153`).
5. **(Media) Relés y frases no confirman éxito.** `accion()` (`web/js/app-index.js:19-27`) solo habla si falla;
   la usan los relés (`:82-83`, `:130`) y las frases (`:165`).
6. **(Baja, hallazgos 6/7) «Encender» y «Apagar» van pegados (0 px)** y el anillo de foco (3 px + 3 px de offset,
   `web/css/app.css:115`) queda tapado por el botón vecino: los dos botones son hijos directos del mismo `<li>`
   (`web/js/app-index.js:84`) y `.plain-list` (`web/css/app.css:65`) solo separa los `<li>` entre sí.
7. **(Baja, hallazgo 9) Sin cámara, elegir «Micrófono abierto» no cambia la etiqueta de `#talk`.** El oyente del
   radio sale si no hay micrófono (`web/js/app-live.js:198`) y `enlazarTalk()` también (`:96`).
8. **(Info, hallazgo 10) `.button` no tiene `:hover` ni `:active`** (`web/css/app.css:69-93`).

Guía consultada (`modern-web-guidance`, guías `accessibility` y `natural-interactions`), que fija cuatro decisiones:
una sola región `polite` central con retraso corto; no anunciar estados intermedios («Conectando…» no se anuncia al
reintentar, solo el resultado); `aria-disabled` y no `disabled` para un botón ocupado que debe conservar el foco
(«you must also prevent activation in JavaScript»); y hover, press y foco con propiedades distintas (sombra,
escala, contorno) para que se distingan combinados.

Decisiones de diseño:
- **Textos de éxito sin género:** «Encendido: Luz patio», «Apagado: Luz patio», «Activado: Sirena», «Frase enviada
  a Entrada». El nombre va al final porque los relés son configurables y «Bomba encendido» / «Timbre encendida»
  sería incorrecto según el nombre.
- **Destino del foco:** al bloquearse los botones de la conexión → «Volver a conectar» (recién visible); al
  esconderse «Volver a conectar» → el botón de hablar (recién habilitado). El foco solo se mueve si estaba en un
  control que deja de poder usarse: al cargar la página no se le roba a nadie.
- **Sin archivos públicos nuevos:** las funciones puras van a `state.js` y `ui.js`, así `SHELL` de `sw.js` no
  cambia de lista. Como el shell sí cambia de contenido, `VERSION` sube de `v2` a `v3` (regla de `web/sw.js:11`).
- **Tests del pegamento:** los módulos `app-live.js` y `app-index.js` se prueban con un DOM mínimo de mentira, como
  ya hace `web/tests/app-live.test.js`. El doble nuevo (`web/tests/a11y-dom.mjs`) agrega lo que la accesibilidad
  necesita observar: `document.activeElement` y el historial de textos escritos en cada nodo.
- **Nombres en los tests:** `web/tests/v2-dev-server.test.js:58-70` prohíbe en todo `web/` el nombre viejo de
  cámara y usar una zona como id de cámara. Los tests de abajo ya lo cumplen (cámaras `entrada` y `trasera`): no
  cambies ids ni nombres.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son arreglos de causa en el pegamento (un texto que no se
  escribía, un foco que no se movía, una regla CSS que faltaba); las dos piezas reutilizadas son funciones puras
  y un cierre de tres líneas, sin jerarquía ni variantes que justifiquen un patrón.

## Tarea 1 — Región viva que repite, aviso de sondeo y textos de éxito

Archivos: `web/tests/a11y-dom.mjs` (nuevo, doble de DOM), `web/tests/a11y-base.test.js` (nuevo), `web/js/ui.js`,
`web/js/state.js`.

Firmas nuevas:
- `ui.js`: `announce(mensajes)` — misma firma; ahora vacía `#announcer` antes de programar el texto.
- `ui.js`: `createPollNotice() → { failed(error): void, recovered(): boolean }`.
- `state.js`: `relayDoneLabel(relay, action) → string` (`action`: `'on'`, `'off'` o `null` para pulso) y
  `phraseDoneLabel(cameraId, cameras = []) → string`.

Primero el doble, `web/tests/a11y-dom.mjs` (completo; lo usan las tareas 1, 2 y 3):

```js
/**
 * DOM mínimo para probar el pegamento (`app-live.js`, `app-index.js`) sin
 * navegador. Además de lo que ya hacían los dobles de `app-live.test.js`,
 * este recuerda dos cosas que la accesibilidad necesita observar: quién
 * tiene el foco (`document.activeElement`) y cada texto que se escribió en
 * un nodo (`historial`), porque una región viva solo se anuncia si su
 * contenido cambia.
 */

const GLOBALES = ['document', 'window', 'location', 'history', 'navigator', 'fetch', 'RTCPeerConnection', 'MediaStream'];
const ORIGINALES = new Map(GLOBALES.map((n) => [n, Object.getOwnPropertyDescriptor(globalThis, n)]));

/** Devuelve los globales a como estaban antes de las pruebas. */
export function restaurarGlobales() {
  for (const [nombre, desc] of ORIGINALES) {
    if (desc) Object.defineProperty(globalThis, nombre, desc);
    else delete globalThis[nombre];
  }
}

export function definir(nombre, valor) {
  Object.defineProperty(globalThis, nombre, { value: valor, configurable: true, writable: true });
}

export class FakeElement {
  constructor(tag = 'div', attrs = {}) {
    this.tagName = String(tag).toUpperCase();
    this.attributes = new Map();
    this.listeners = new Map();
    this.children = [];
    this.historial = [];
    this._text = '';
    this.hidden = false;
    this.disabled = false;
    this.checked = false;
    this.value = '';
    this.returnValue = '';
    for (const [k, v] of Object.entries(attrs)) this.setAttribute(k, v);
  }
  get textContent() { return this._text; }
  set textContent(valor) {
    this._text = valor === null || valor === undefined ? '' : String(valor);
    this.historial.push(this._text);
  }
  setAttribute(nombre, valor) {
    const texto = valor === true ? '' : String(valor);
    this.attributes.set(nombre, texto);
    if (nombre === 'id' || nombre === 'value') this[nombre] = texto;
  }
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
  dispatchEvent(ev) {
    ev.target = ev.target ?? this;
    for (const fn of [...(this.listeners.get(ev.type) ?? [])]) fn(ev);
    return true;
  }
  /** Como el navegador: un control bloqueado o escondido no recibe el foco. */
  focus() {
    if (this.disabled || this.hidden) return;
    globalThis.document.activeElement = this;
  }
  click() { this.dispatchEvent(evento('click')); }
  append(...nodos) { this.children.push(...nodos); }
  replaceChildren(...nodos) { this.children = [...nodos]; }
  querySelector() { return null; }
  /** Diálogo nativo: `cerrarCon` responde como si la persona eligiera un botón. */
  showModal() { this.open = true; }
  cerrarCon(valor) {
    this.open = false;
    this.returnValue = valor;
    const oyentes = [...(this.listeners.get('close') ?? [])];
    this.listeners.set('close', []);
    for (const fn of oyentes) fn(evento('close'));
  }
}

export function evento(tipo, extra = {}) {
  return { type: tipo, defaultPrevented: false, preventDefault() { this.defaultPrevented = true; }, ...extra };
}

export const json = (body, status = 200) =>
  new Response(JSON.stringify(body), { status, headers: { 'Content-Type': 'application/json' } });

/**
 * Documento de mentira con los ids pedidos. `selectores` responde a
 * `querySelectorAll`. `dom.visible` gobierna `visibilityState`: con `false`
 * el sondeo se detiene y la prueba puede terminar.
 */
export function crearDocumento(ids, selectores = {}) {
  const elementos = new Map();
  for (const id of ids) elementos.set(id, new FakeElement('div', { id }));
  const body = new FakeElement('body');
  const dom = { elementos, body, visible: true };
  const document = {
    cookie: 'sentinel_csrf=valor_de_prueba',
    body,
    activeElement: body,
    get visibilityState() { return dom.visible ? 'visible' : 'hidden'; },
    getElementById: (id) => elementos.get(id) ?? null,
    querySelectorAll: (sel) => (selectores[sel] ? selectores[sel](elementos) : []),
    createElement: (tag) => new FakeElement(tag),
    createTextNode: (texto) => String(texto),
    addEventListener() {},
    removeEventListener() {},
  };
  dom.document = document;
  definir('document', document);
  definir('window', { addEventListener() {}, removeEventListener() {} });
  definir('history', { replaceState() {} });
  dom.texto = (id) => elementos.get(id).textContent;
  dom.historial = (id) => elementos.get(id).historial;
  /** El foco está en un control que se puede usar (no en <body>, ni bloqueado, ni escondido). */
  dom.focoUtil = () => {
    const a = document.activeElement;
    return a !== body && a !== null && !a.disabled && !a.hidden;
  };
  return dom;
}

/** Espera a que se cumpla una condición sin depender de temporizadores. */
export async function esperar(condicion, que, limiteMs = 3000) {
  const inicio = Date.now();
  while (!condicion()) {
    if (Date.now() - inicio > limiteMs) throw new Error(`tiempo agotado esperando: ${que}`);
    await new Promise((r) => setImmediate(r));
  }
}

/** Deja correr las promesas pendientes. */
export async function asentar(vueltas = 20) {
  for (let i = 0; i < vueltas; i += 1) await new Promise((r) => setImmediate(r));
}
```

Test, `web/tests/a11y-base.test.js` (completo):

```js
/**
 * Piezas comunes de los arreglos de accesibilidad (auditoría WCAG 2.2 AA):
 * la región `polite` repite un mensaje igual al anterior, el aviso de un
 * sondeo fallido se retira solo al recuperarse, y los textos de éxito de
 * relés y frases salen de funciones puras.
 */

import { test, after } from 'node:test';
import assert from 'node:assert/strict';
import { crearDocumento, restaurarGlobales } from './a11y-dom.mjs';
import { phraseDoneLabel, relayDoneLabel } from '../js/state.js';

after(restaurarGlobales);

const CAMARAS = [{ id: 'entrada', name: 'Entrada' }, { id: 'trasera', name: '' }];
const ERROR_RED = '⚠️ No hay conexión con la casa. Revisa la red.';

test('announce: repetir el mismo mensaje lo vuelve a escribir (si no, el lector calla)', async (t) => {
  t.mock.timers.enable({ apis: ['setTimeout'] });
  const dom = crearDocumento(['announcer', 'error']);
  const ui = await import('../js/ui.js');

  ui.announce('Encendido: Luz patio');
  t.mock.timers.tick(60);
  ui.announce(['Encendido: Luz patio']);
  assert.equal(dom.texto('announcer'), '', 'se vacía antes de repetir');
  t.mock.timers.tick(60);
  assert.deepEqual(dom.historial('announcer'), ['Encendido: Luz patio', '', 'Encendido: Luz patio']);

  const antes = dom.historial('announcer').length;
  ui.announce([]);
  ui.announce('');
  t.mock.timers.tick(60);
  assert.equal(dom.historial('announcer').length, antes, 'sin mensaje no se toca la región');
});

test('createPollNotice: el aviso del sondeo se retira al recuperarse y avisa una sola vez', async () => {
  const dom = crearDocumento(['announcer', 'error']);
  const ui = await import('../js/ui.js');
  const sondeo = ui.createPollNotice();

  assert.equal(sondeo.recovered(), false, 'sin fallo previo no hay nada que recuperar');
  sondeo.failed({ code: 'network' });
  assert.equal(dom.texto('error'), ERROR_RED);
  sondeo.failed({ code: 'network' });
  assert.equal(dom.historial('error').length, 1, 'el mismo error no se reescribe en cada sondeo');
  assert.equal(sondeo.recovered(), true);
  assert.equal(dom.texto('error'), '');
  assert.equal(sondeo.recovered(), false, 'solo avisa una vez');
});

test('createPollNotice: no borra un error que escribió otra acción', async () => {
  const dom = crearDocumento(['announcer', 'error']);
  const ui = await import('../js/ui.js');
  const sondeo = ui.createPollNotice();

  sondeo.failed({ code: 'network' });
  ui.showError({ code: 'server' });
  assert.equal(sondeo.recovered(), true, 'la casa volvió');
  assert.equal(dom.texto('error'), '⚠️ La casa tuvo un problema. Intenta de nuevo.', 'el error ajeno sigue a la vista');
});

test('H5: las etiquetas de éxito salen de funciones puras', () => {
  const luz = { id: 'luz_patio', name: 'Luz patio', kind: 'toggle' };
  assert.equal(relayDoneLabel(luz, 'on'), 'Encendido: Luz patio');
  assert.equal(relayDoneLabel(luz, 'off'), 'Apagado: Luz patio');
  assert.equal(relayDoneLabel({ id: 'sirena', name: 'Sirena', kind: 'pulse' }, null), 'Activado: Sirena');
  assert.equal(relayDoneLabel({ id: 'timbre', name: '', kind: 'pulse' }, null), 'Activado: timbre', 'sin nombre se usa el id');
  assert.equal(phraseDoneLabel('entrada', CAMARAS), 'Frase enviada a Entrada');
  assert.equal(phraseDoneLabel('trasera', CAMARAS), 'Frase enviada a trasera', 'sin nombre se usa el id');
  assert.equal(phraseDoneLabel('otra', undefined), 'Frase enviada a otra');
});
```

Rojo: `bash $S/verificar.sh a11y 1 --rojo 'cd web && node --test tests/a11y-base.test.js'` → falla (el archivo no
carga: `state.js` no exporta `phraseDoneLabel`).

Implementación, `web/js/ui.js`:

```diff
--- a/web/js/ui.js
+++ b/web/js/ui.js
@@ -52,4 +52,7 @@
  * Escribe en la región `polite` (#announcer). Con un retraso corto: si se
  * anuncian varias cosas seguidas, el lector de pantalla no se pisa.
+ *
+ * La región se vacía antes de escribir: un mensaje igual al anterior no
+ * cambiaría el DOM y el lector de pantalla no lo repetiría.
  */
 export function announce(mensajes) {
@@ -60,4 +63,5 @@
   if (!texto) return;
   if (announceTimer !== null) clearTimeout(announceTimer);
+  setText(node, '');
   announceTimer = setTimeout(() => {
     announceTimer = null;
@@ -78,4 +82,28 @@
 }
 
+/**
+ * Aviso de un sondeo fallido. `failed` muestra el error y lo recuerda;
+ * `recovered` lo retira cuando la casa vuelve a responder y devuelve `true`
+ * solo esa vez, para anunciar la recuperación. Si entre medio otra acción
+ * escribió su propio error, ese no se toca.
+ */
+export function createPollNotice() {
+  let aviso = null;
+  return {
+    failed(error) {
+      showError(error);
+      const node = $('#error');
+      aviso = node ? node.textContent : '';
+    },
+    recovered() {
+      if (aviso === null) return false;
+      const node = $('#error');
+      if (node && node.textContent === aviso) showError(null);
+      aviso = null;
+      return true;
+    },
+  };
+}
+
 /**
  * Sondea `fn` cada `cadaMs` milisegundos, pero solo con la página visible:
```

Implementación, `web/js/state.js`:

```diff
--- a/web/js/state.js
+++ b/web/js/state.js
@@ -131,4 +131,24 @@
 }
 
+/**
+ * Confirmación de un relé para el lector de pantalla. `action` es `'on'`,
+ * `'off'` o `null` (pulso). El nombre va al final para no tener que
+ * concordar el género («Encendido: Luz patio», «Encendido: Bomba»).
+ */
+export function relayDoneLabel(relay, action) {
+  const r = isPlainObject(relay) ? relay : {};
+  const nombre = r.name ? String(r.name) : String(r.id ?? '');
+  if (action === 'on') return `Encendido: ${nombre}`;
+  if (action === 'off') return `Apagado: ${nombre}`;
+  return `Activado: ${nombre}`;
+}
+
+/** Confirmación de una frase enviada, con el nombre de la cámara donde suena. */
+export function phraseDoneLabel(cameraId, cameras = []) {
+  const camera = asList(cameras).find((c) => isPlainObject(c) && c.id === cameraId);
+  const nombre = camera && camera.name ? String(camera.name) : String(cameraId ?? '');
+  return `Frase enviada a ${nombre}`;
+}
+
 /** Cámara de la ruta `/live/<id>`; cualquier otra cosa no es una cámara. */
 export function cameraFromPath(pathname) {
```

Verde: `bash $S/verificar.sh a11y 1 'cd web && node --test "tests/*.test.js"'` → `# pass 136`, `# fail 0`.

Criterios de aceptación: `announce` con el mismo texto dos veces deja el historial `[texto, '', texto]`; sin
mensaje no toca la región; `createPollNotice` retira solo el error que él escribió y devuelve `true` una única vez;
los cinco tests existentes que leen `#announcer` siguen verdes sin tocarlos. Commit:
`git commit --only -- web/js/ui.js web/js/state.js web/tests/a11y-dom.mjs web/tests/a11y-base.test.js`.

## Tarea 2 — Vista en vivo: estado tras colgar, reintento anunciado, foco y etiqueta de hablar

Archivos: `web/tests/a11y-live.test.js` (nuevo), `web/js/app-live.js`. Cubre los hallazgos 1, 2, 3 (vista en vivo),
4 y 9.

Test, `web/tests/a11y-live.test.js` (completo):

```js
/**
 * Accesibilidad de la vista en vivo (`js/app-live.js`), hallazgos de la
 * auditoría WCAG 2.2 AA: lo que pasa tras «Colgar» se dice y se anuncia
 * (4.1.3), reintentar y volver a fallar se vuelve a anunciar (4.1.3), el
 * foco nunca cae a <body> cuando un botón se bloquea o se esconde (2.4.3) y
 * el botón de hablar refleja el modo elegido aunque no haya cámara.
 */

import { test, after } from 'node:test';
import assert from 'node:assert/strict';
import { FakeElement, asentar, crearDocumento, definir, esperar, evento, json, restaurarGlobales } from './a11y-dom.mjs';

after(restaurarGlobales);

const GEN = 7;
const ESTADO = {
  mode: 'home',
  floor: { holder: 'idle', generation: GEN - 1, camera: null, expires_at: null },
  cameras: [{ id: 'entrada', name: 'Entrada' }],
  relays: [],
  phrases: [],
};
const ERROR_SERVIDOR = '⚠️ La casa tuvo un problema. Intenta de nuevo.';
const ERROR_RED = '⚠️ No hay conexión con la casa. Revisa la red.';

let contador = 0;

/**
 * Levanta `app-live.js` en `/live/entrada`. `red` se puede cambiar durante la
 * prueba: `webrtc` ('ok' | 'fallo'), `estado` ('ok' | 'caida') y `handback`
 * (función que responde a «Devolver al Bot»).
 */
async function cargar({ webrtc = 'ok', estado = 'ok', sondeoVivo = false } = {}) {
  const dom = crearDocumento(
    ['video', 'talk', 'talk-label', 'hand-back', 'hang-up', 'reconnect', 'sound-toggle', 'conn-icon', 'conn-text',
      'mic-icon', 'mic-text', 'floor-icon', 'floor-text', 'live-title', 'announcer', 'error', 'mic-mode-ptt', 'mic-mode-open'],
    { 'input[name="mic-mode"]': (e) => [e.get('mic-mode-ptt'), e.get('mic-mode-open')] },
  );
  const { elementos } = dom;
  for (const id of ['talk', 'hand-back', 'hang-up']) elementos.get(id).disabled = true;
  elementos.get('reconnect').hidden = true;
  elementos.get('mic-mode-ptt').value = 'ptt';
  elementos.get('mic-mode-ptt').checked = true;
  elementos.get('mic-mode-open').value = 'open';
  // Sin `sondeoVivo`, el sondeo lee el estado una vez y no se rearma.
  let lecturas = 0;
  if (!sondeoVivo) {
    Object.defineProperty(dom.document, 'visibilityState', { get: () => (lecturas++ < 1 ? 'visible' : 'hidden') });
  }

  const red = { webrtc, estado, handback: () => json({ holder: 'bot', generation: GEN + 1, camera: 'entrada', expires_at: null }) };
  const llamadas = [];
  const conexiones = [];
  definir('location', { pathname: '/live/entrada', href: 'https://casa.example.ts.net/live/entrada' });
  definir('navigator', {
    mediaDevices: {
      getUserMedia: async () => {
        const pista = new FakeElement('pista');
        pista.enabled = true;
        pista.stop = () => {};
        return { getAudioTracks: () => [pista] };
      },
    },
  });
  definir('RTCPeerConnection', class {
    constructor() {
      this.listeners = new Map();
      this.iceGatheringState = 'new';
      this.localDescription = null;
      this.closed = false;
      conexiones.push(this);
    }
    addEventListener(tipo, fn) {
      if (!this.listeners.has(tipo)) this.listeners.set(tipo, []);
      this.listeners.get(tipo).push(fn);
    }
    removeEventListener() {}
    addTransceiver(kind, init) { return { kind, direction: init?.direction, sender: { replaceTrack: async () => {} } }; }
    async createOffer() { return { type: 'offer', sdp: 'v=0\r\nm=video 9 UDP/TLS/RTP/SAVPF 96\r\n' }; }
    async setLocalDescription(desc) {
      this.localDescription = { type: 'offer', sdp: desc?.sdp ?? '' };
      this.iceGatheringState = 'complete';
    }
    async setRemoteDescription() {}
    close() { this.closed = true; }
    /** El navegador avisa un cambio de estado de la conexión. */
    estado(valor) {
      for (const fn of [...(this.listeners.get('connectionstatechange') ?? [])]) fn({ target: { connectionState: valor } });
    }
  });
  definir('MediaStream', class { addTrack() {} });
  definir('fetch', async (url, init = {}) => {
    llamadas.push({ url, method: init.method ?? 'GET' });
    if (url.startsWith('/pwa/live/')) {
      return red.webrtc === 'fallo' ? new Response('error', { status: 500 }) : new Response('v=0\r\nanswer\r\n', { status: 201 });
    }
    if (url === '/pwa/audio/floor/acquire') return json({ holder: 'owner', generation: GEN, camera: 'entrada', expires_at: null });
    if (url === '/pwa/audio/floor/handback') return red.handback();
    if (url === '/pwa/audio/floor/release') return json({ holder: 'idle', generation: GEN + 1, camera: null, expires_at: null });
    if (url === '/pwa/state') {
      if (red.estado === 'caida') throw new TypeError('fetch failed');
      return json(ESTADO);
    }
    return json({ detail: 'ruta desconocida' }, 404);
  });

  contador += 1;
  await import(`../js/app-live.js?a11y=${contador}`);
  const a = (ruta) => llamadas.filter((l) => l.url === ruta);
  return { ...dom, dom, red, llamadas, conexiones, a, el: (id) => elementos.get(id) };
}

/** Vista conectada: el navegador ya avisó `connected`. */
async function conectada(opciones) {
  const v = await cargar(opciones);
  await esperar(() => !v.el('talk').disabled, 'la vista conecta');
  v.conexiones.at(-1).estado('connected');
  await esperar(() => v.texto('announcer') === 'Conectado', 'el anuncio de conexión');
  return v;
}

test('H1: tras «Colgar» el estado deja de decir «Conectado» y se anuncia', async () => {
  const v = await conectada();
  assert.equal(v.texto('conn-text'), 'Conectado');
  assert.equal(v.document.activeElement, v.body, 'al cargar no se le roba el foco a nadie');

  v.el('hang-up').focus();
  v.el('hang-up').click();
  await esperar(() => v.conexiones[0].closed, 'la conexión cerrada');
  await esperar(() => v.texto('conn-text') === 'Desconectado', 'el estado visible tras colgar');

  assert.notEqual(v.texto('conn-icon'), '✅', 'el ícono tampoco dice conectado');
  assert.notEqual(v.texto('conn-icon'), '');
  await esperar(() => v.texto('announcer') === 'Desconectado', 'el anuncio al lector de pantalla');
});

test('H4: al colgar, el foco pasa de «Colgar» (ya bloqueado) a «Volver a conectar»', async () => {
  const v = await conectada();
  v.el('hang-up').focus();
  v.el('hang-up').click();
  await esperar(() => v.conexiones[0].closed && v.el('hang-up').disabled, 'la vista colgada');
  await asentar();

  assert.equal(v.document.activeElement, v.el('reconnect'), 'el foco queda en «Volver a conectar»');
  assert.ok(v.focoUtil(), 'el foco no queda en <body> ni en un control bloqueado');
});

test('H1/H4: si la conexión falla sola, el estado dice que falló (no «Desconectado») y el foco no se pierde', async () => {
  const v = await conectada();
  v.el('talk').focus();
  v.conexiones[0].estado('failed');
  await esperar(() => v.conexiones[0].closed && v.el('talk').disabled, 'la vista cerrada por el fallo');
  await asentar();

  assert.equal(v.texto('conn-text'), 'La conexión con la cámara falló');
  assert.equal(v.document.activeElement, v.el('reconnect'));
  await esperar(() => v.texto('announcer') === 'La conexión con la cámara falló', 'el anuncio del fallo');
});

test('H1: si la conexión falla con el micrófono al aire, lo último que se anuncia es el fallo', async () => {
  const v = await conectada();
  v.el('mic-mode-open').checked = true;
  v.el('mic-mode-open').dispatchEvent(evento('change'));
  v.el('talk').click();
  await esperar(() => v.texto('mic-text') === 'Micrófono al aire: te están escuchando', 'el micrófono al aire');

  v.conexiones[0].estado('failed');
  await esperar(() => v.a('/pwa/audio/floor/release').length === 1 && v.el('talk').disabled, 'la vista cerrada por el fallo');
  await asentar();
  await esperar(() => v.texto('announcer') !== '', 'el último anuncio');
  // «Micrófono apagado» sale al soltar el piso y no puede tapar el motivo.
  assert.equal(v.texto('announcer'), 'La conexión con la cámara falló');
  assert.equal(v.texto('conn-text'), 'La conexión con la cámara falló');
});

test('H4: un fallo al cargar no mueve el foco (nadie estaba en los botones)', async () => {
  const v = await cargar({ webrtc: 'fallo' });
  await esperar(() => v.el('reconnect').hidden === false, 'se ofrece reconectar');
  await asentar();
  assert.equal(v.document.activeElement, v.body);
});

test('H2: «Volver a conectar» que falla de nuevo se vuelve a anunciar', async () => {
  const v = await cargar({ webrtc: 'fallo' });
  await esperar(() => v.texto('error') === ERROR_SERVIDOR, 'el primer error');
  await esperar(() => v.texto('announcer') === 'No se pudo conectar con la cámara', 'el primer anuncio');
  const erroresAntes = v.historial('error').length;
  const anunciosAntes = v.historial('announcer').length;

  v.el('reconnect').focus();
  v.el('reconnect').click();
  await esperar(() => v.a('/pwa/live/entrada/webrtc').length === 2, 'el segundo intento');
  await esperar(() => v.texto('error') === ERROR_SERVIDOR && v.historial('error').length > erroresAntes, 'el segundo error');
  await esperar(() => v.texto('announcer') === 'No se pudo conectar con la cámara' && v.historial('announcer').length > anunciosAntes, 'el segundo anuncio');

  // Una región viva solo se lee si cambia: el texto tuvo que vaciarse y volver.
  assert.deepEqual(v.historial('error').slice(erroresAntes), ['', ERROR_SERVIDOR], '#error se limpia antes de reintentar');
  assert.deepEqual(v.historial('announcer').slice(anunciosAntes), ['', 'No se pudo conectar con la cámara']);
  assert.equal(v.texto('conn-text'), 'No se pudo conectar con la cámara');
  assert.equal(v.document.activeElement, v.el('reconnect'), 'el foco sigue en «Volver a conectar»');
});

test('H4: al reconectar con éxito, el foco pasa de «Volver a conectar» (ya escondido) al botón de hablar', async () => {
  const v = await cargar({ webrtc: 'fallo' });
  await esperar(() => v.el('reconnect').hidden === false, 'se ofrece reconectar');

  v.red.webrtc = 'ok';
  v.el('reconnect').focus();
  v.el('reconnect').click();
  await esperar(() => !v.el('talk').disabled, 'la vista conecta');
  await asentar();

  assert.equal(v.el('reconnect').hidden, true);
  assert.equal(v.texto('error'), '', 'el error anterior ya no está');
  assert.equal(v.document.activeElement, v.el('talk'));
  assert.ok(v.focoUtil());
});

test('H4: «Devolver al Bot» no se bloquea con `disabled` mientras espera: conserva el foco y no se repite', async () => {
  const v = await cargar();
  await esperar(() => !v.el('talk').disabled, 'la vista conecta');
  // Micrófono abierto y al aire: solo así hay piso que devolver.
  v.el('mic-mode-open').checked = true;
  v.el('mic-mode-open').dispatchEvent(evento('change'));
  v.el('talk').click();
  await esperar(() => v.texto('mic-text') === 'Micrófono al aire: te están escuchando', 'el micrófono al aire');

  let responder;
  v.red.handback = () => new Promise((resolve) => { responder = resolve; });
  const boton = v.el('hand-back');
  boton.focus();
  boton.click();
  await esperar(() => v.a('/pwa/audio/floor/handback').length === 1, 'la llamada a handback');

  assert.equal(boton.disabled, false, 'no se usa `disabled`: sacaría el foco del botón');
  assert.equal(boton.getAttribute('aria-disabled'), 'true', 'el estado ocupado se dice con aria-disabled');
  boton.click();
  await asentar();
  assert.equal(v.a('/pwa/audio/floor/handback').length, 1, 'un segundo toque mientras espera no repite la llamada');

  responder(json({ holder: 'bot', generation: GEN + 1, camera: 'entrada', expires_at: null }));
  await esperar(() => boton.getAttribute('aria-disabled') === null, 'el botón vuelve a quedar disponible');
  assert.equal(v.document.activeElement, boton, 'el foco nunca salió del botón');
  assert.equal(boton.disabled, false);
  await esperar(() => v.texto('announcer') === 'Habla el asistente automático (Entrada)', 'el anuncio del piso nuevo');
});

test('H9: sin cámara conectada, elegir «Micrófono abierto» cambia la etiqueta del botón de hablar', async () => {
  for (const preparar of ['colgada', 'nunca conectó']) {
    const v = await cargar({ webrtc: preparar === 'colgada' ? 'ok' : 'fallo' });
    if (preparar === 'colgada') {
      await esperar(() => !v.el('talk').disabled, 'la vista conecta');
      v.el('hang-up').click();
    }
    await esperar(() => v.el('reconnect').hidden === false && v.el('talk').disabled, `vista sin cámara (${preparar})`);
    await asentar();

    v.el('mic-mode-ptt').checked = false;
    v.el('mic-mode-open').checked = true;
    v.el('mic-mode-open').dispatchEvent(evento('change'));
    assert.equal(v.texto('talk-label'), 'Abrir micrófono', preparar);
    assert.equal(v.el('talk').getAttribute('aria-pressed'), 'false', preparar);

    v.el('mic-mode-open').checked = false;
    v.el('mic-mode-ptt').checked = true;
    v.el('mic-mode-ptt').dispatchEvent(evento('change'));
    assert.equal(v.texto('talk-label'), 'Mantén para hablar', preparar);
    assert.equal(v.el('talk').getAttribute('aria-pressed'), null, preparar);
    assert.equal(v.el('talk').disabled, true, 'sigue bloqueado: no hay cámara');
  }
});

test('H3 (vista en vivo): el error de red del sondeo se retira al recuperarse y se anuncia', async (t) => {
  t.mock.timers.enable({ apis: ['setTimeout'] });
  const v = await cargar({ estado: 'caida', sondeoVivo: true });
  t.after(() => { v.dom.visible = false; });
  await esperar(() => v.texto('error') === ERROR_RED, 'el error de red del sondeo');

  v.red.estado = 'ok';
  t.mock.timers.tick(2000);
  await esperar(() => v.texto('error') === '', 'el error se retira');
  t.mock.timers.tick(60);
  assert.equal(v.texto('announcer'), 'Conexión recuperada');

  const anuncios = v.historial('announcer').length;
  t.mock.timers.tick(2000);
  await esperar(() => v.a('/pwa/state').length >= 3, 'otro sondeo correcto');
  await asentar();
  t.mock.timers.tick(60);
  assert.equal(v.historial('announcer').length, anuncios, 'solo se anuncia una vez');
});
```

Rojo: `bash $S/verificar.sh a11y 2 --rojo 'cd web && node --test tests/a11y-live.test.js'` → falla (9 de 10; el
test «un fallo al cargar no mueve el foco» ya pasa: es la guarda de que el arreglo no robe el foco).

Implementación, `web/js/app-live.js`:

```diff
--- a/web/js/app-live.js
+++ b/web/js/app-live.js
@@ -12,5 +12,5 @@
 import { bindHoldToTalk } from './ptt.js';
 import { cameraFromPath, describeChanges, floorIcon, floorLabel, withoutToken } from './state.js';
-import { $, announce, poll, setText, showError } from './ui.js';
+import { $, announce, createPollNotice, poll, setText, showError } from './ui.js';
 
 const api = createApi({ fetch: (u, i) => fetch(u, i), getCookie: () => document.cookie });
@@ -45,10 +45,17 @@
 };
 
-function pintarConexion(estado) {
-  const [icono, texto] = ESTADOS[estado] ?? ['⏳', 'Conectando…'];
+/** Estado de la conexión: ícono, texto visible y anuncio al lector de pantalla. */
+function pintarEstado(icono, texto) {
   setText($('#conn-icon'), icono);
   setText($('#conn-text'), texto);
   announce([texto]);
-  if (estado === 'failed') colgar();
+}
+
+function pintarConexion(estado) {
+  const [icono, texto] = ESTADOS[estado] ?? ['⏳', 'Conectando…'];
+  pintarEstado(icono, texto);
+  // Colgar anuncia «Micrófono apagado» si se estaba al aire: el motivo se
+  // repite al final para que sea lo último que diga el lector de pantalla.
+  if (estado === 'failed') colgar().then(() => announce([texto]));
 }
 
@@ -84,4 +91,27 @@
 }
 
+/** Modo del micrófono: el del controlador o, sin cámara, el radio elegido. */
+function modoElegido() {
+  if (mic) return mic.state.mode;
+  const abierto = $('#mic-mode-open');
+  return abierto && abierto.checked ? 'open' : 'ptt';
+}
+
+/**
+ * El botón de hablar dice el modo elegido aunque no haya cámara: si no, la
+ * persona elige «Micrófono abierto» y el botón sigue diciendo «Mantén».
+ */
+function pintarEtiquetaTalk() {
+  if (modoElegido() === 'open') {
+    const hablando = mic ? mic.state.talking : false;
+    setText(talkLabel, hablando ? 'Cerrar micrófono' : 'Abrir micrófono');
+    talk.setAttribute('aria-pressed', hablando ? 'true' : 'false');
+    return;
+  }
+  // Mantener para hablar no es un interruptor: no lleva estado que anunciar.
+  talk.removeAttribute('aria-pressed');
+  setText(talkLabel, 'Mantén para hablar');
+}
+
 /** Enlaza el botón de hablar según el modo: mantener presionado o un toque. */
 function enlazarTalk() {
@@ -94,8 +124,7 @@
     toggleTalk = null;
   }
+  pintarEtiquetaTalk();
   if (!mic) return;
   if (mic.state.mode === 'open') {
-    setText(talkLabel, mic.state.talking ? 'Cerrar micrófono' : 'Abrir micrófono');
-    talk.setAttribute('aria-pressed', mic.state.talking ? 'true' : 'false');
     toggleTalk = () => {
       if (mic.state.talking) mic.stopTalking();
@@ -105,7 +134,4 @@
     return;
   }
-  // Mantener para hablar no es un interruptor: no lleva estado que anunciar.
-  talk.removeAttribute('aria-pressed');
-  setText(talkLabel, 'Mantén para hablar');
   unbindTalk = bindHoldToTalk(talk, {
     onStart: () => mic.startTalking(),
@@ -121,4 +147,7 @@
   }
   video.srcObject = null;
+  // Se limpia el error anterior: si el intento vuelve a fallar, la alerta
+  // cambia de vacío a texto y el lector de pantalla la lee otra vez.
+  showError(null);
   setText($('#conn-icon'), '⏳');
   setText($('#conn-text'), 'Conectando…');
@@ -151,11 +180,13 @@
     handBack.disabled = false;
     hangUp.disabled = false;
+    // «Volver a conectar» se esconde: si tenía el foco, pasa al botón de hablar.
+    const volvia = document.activeElement === reconnect;
     reconnect.hidden = true;
     enlazarTalk();
+    if (volvia) talk.focus();
   } catch (error) {
     showError(error);
     cerrarConexion();
-    setText($('#conn-icon'), '⚠️');
-    setText($('#conn-text'), 'No se pudo conectar con la cámara');
+    pintarEstado('⚠️', 'No se pudo conectar con la cámara');
   }
 }
@@ -163,5 +194,6 @@
 /**
  * Cierra la conexión y deja la vista sin cámara: los botones se bloquean y
- * aparece «Volver a conectar».
+ * aparece «Volver a conectar». Un botón bloqueado pierde el foco y lo manda
+ * a <body>: si el foco estaba en uno de ellos, pasa a «Volver a conectar».
  */
 function cerrarConexion() {
@@ -171,8 +203,10 @@
   }
   video.srcObject = null;
+  const teniaFoco = [talk, handBack, hangUp].includes(document.activeElement);
   talk.disabled = true;
   handBack.disabled = true;
   hangUp.disabled = true;
   reconnect.hidden = false;
+  if (teniaFoco) reconnect.focus();
 }
 
@@ -196,6 +230,6 @@
 for (const radio of document.querySelectorAll('input[name="mic-mode"]')) {
   radio.addEventListener('change', () => {
-    if (!radio.checked || !mic) return;
-    mic.setMode(radio.value);
+    if (!radio.checked) return;
+    if (mic) mic.setMode(radio.value);
     enlazarTalk();
   });
@@ -203,8 +237,13 @@
 
 if (handBack) {
+  // Mientras espera, el botón se marca con `aria-disabled` y no con
+  // `disabled`: así conserva el foco y el lector dice que está ocupado.
+  let devolviendo = false;
   handBack.addEventListener('click', async () => {
+    if (devolviendo) return;
     showError(null);
     if (!mic) return;
-    handBack.disabled = true;
+    devolviendo = true;
+    handBack.setAttribute('aria-disabled', 'true');
     try {
       // El error, si lo hay, llega en texto por `pintarMicrofono`.
@@ -219,10 +258,17 @@
       showError(error);
     } finally {
-      handBack.disabled = pc === null;
+      devolviendo = false;
+      handBack.removeAttribute('aria-disabled');
     }
   });
 }
 
-if (hangUp) hangUp.addEventListener('click', () => colgar());
+if (hangUp) {
+  hangUp.addEventListener('click', async () => {
+    await colgar();
+    // `pc.close()` no dispara `connectionstatechange`: el estado se pinta aquí.
+    pintarEstado('🔌', 'Desconectado');
+  });
+}
 if (reconnect) reconnect.addEventListener('click', () => conectar());
 
@@ -260,4 +306,5 @@
   });
 
+  const sondeo = createPollNotice();
   poll(async () => {
     try {
@@ -266,9 +313,9 @@
       setText($('#live-title'), camara ? `${camara.name || camara.id} · En vivo` : 'En vivo');
       pintarPiso(state.floor, state.cameras);
-      announce(describeChanges(anterior, state));
+      announce([sondeo.recovered() ? 'Conexión recuperada' : null, ...describeChanges(anterior, state)]);
       anterior = state;
       if (mic) mic.syncFloor(state.floor);
     } catch (error) {
-      showError(error);
+      sondeo.failed(error);
     }
   }, 2000);
```

Notas que no se ven en el diff:
- `pintarEstado` anuncia; `conectar()` al empezar sigue usando `setText` para «Conectando…» a propósito (estado
  intermedio, no se anuncia).
- En `failed`, `colgar()` puede anunciar «Micrófono apagado» al soltar el piso; por eso el motivo se repite con
  `.then(() => announce([texto]))`. No lo cambies por un `await`: `pintarConexion` es un oyente síncrono.
- `handBack.disabled` solo lo escriben `conectar()` y `cerrarConexion()`. El oyente del click ya no lo toca.
- `web/tests/shell.test.js:161-172` exige que `app-live.js` siga usando `.handBackToBot()`, `.hangUp()`,
  `'pagehide'`, etc.: el diff no quita ninguno.

Verde: `bash $S/verificar.sh a11y 2 'cd web && node --test "tests/*.test.js"'` → `# pass 146`, `# fail 0`.

Criterios de aceptación: tras «Colgar», `#conn-text` dice «Desconectado», `#announcer` lo anuncia y el foco queda en
`#reconnect`; un `failed` conserva «La conexión con la cámara falló» y es lo último anunciado; reintentar y fallar
deja en `#error` el historial `['', error]`; reconectar con éxito lleva el foco a `#talk`; «Devolver al Bot» nunca
queda `disabled` por su propio click, lleva `aria-disabled="true"` mientras espera y no repite la llamada; el radio
cambia la etiqueta de `#talk` sin cámara; los tests existentes `app-live.test.js` y `v2-live.test.js` siguen verdes
sin tocarlos. Commit: `git commit --only -- web/js/app-live.js web/tests/a11y-live.test.js`.

## Tarea 3 — Panel «Mi Casa»: confirmación de relés y frases, y recuperación del sondeo

Archivos: `web/tests/a11y-index.test.js` (nuevo), `web/js/app-index.js`. Cubre los hallazgos 3 y 5.

Test, `web/tests/a11y-index.test.js` (completo):

```js
/**
 * Accesibilidad del panel «Mi Casa» (`js/app-index.js`), hallazgos de la
 * auditoría WCAG 2.2 AA: relés y frases confirman el resultado por la región
 * `polite` (4.1.3) y el error de red del sondeo se retira al recuperarse
 * (4.1.3 / 3.3.1).
 */

import { test, after } from 'node:test';
import assert from 'node:assert/strict';
import { FakeElement, asentar, crearDocumento, definir, esperar, evento, json, restaurarGlobales } from './a11y-dom.mjs';

after(restaurarGlobales);

const ESTADO = {
  mode: 'home',
  floor: { holder: 'idle', generation: 0, camera: null, expires_at: null },
  cameras: [{ id: 'entrada', name: 'Entrada' }, { id: 'trasera', name: '' }],
  relays: [{ id: 'luz_patio', name: 'Luz patio', kind: 'toggle' }, { id: 'sirena', name: 'Sirena', kind: 'pulse' }],
  phrases: [{ id: 'ya_voy', text: 'Ya voy' }],
};
const ERROR_RED = '⚠️ No hay conexión con la casa. Revisa la red.';
const ERROR_SERVIDOR = '⚠️ La casa tuvo un problema. Intenta de nuevo.';

let contador = 0;

/**
 * Levanta `app-index.js` con los temporizadores de mentira de la prueba: el
 * sondeo (5 s) y el retraso del anuncio (60 ms) se adelantan con `tick`.
 */
async function cargar(t, { estado = 'ok' } = {}) {
  t.mock.timers.enable({ apis: ['setTimeout'] });
  const modos = ['armed_away', 'night', 'home'].map((m) => new FakeElement('button', { 'data-mode': m }));
  const dom = crearDocumento(
    ['mode-icon', 'mode-text', 'floor-icon', 'floor-text', 'camera-list', 'camera-empty', 'relay-list', 'relay-empty',
      'phrase-form', 'phrase-camera', 'phrase-list', 'phrase-empty', 'confirm-dialog', 'confirm-text', 'announcer', 'error'],
    { '[data-mode]': () => modos },
  );
  t.after(() => { dom.visible = false; });

  const red = { estado, acciones: 'ok' };
  const llamadas = [];
  definir('location', { pathname: '/', href: 'https://casa.example.ts.net/' });
  definir('fetch', async (url, init = {}) => {
    llamadas.push({ url, method: init.method ?? 'GET', body: typeof init.body === 'string' ? init.body : null });
    if (url === '/pwa/state') {
      if (red.estado === 'caida') throw new TypeError('fetch failed');
      return json(ESTADO);
    }
    if (red.acciones === 'fallo') return json({ detail: 'interno' }, 500);
    return json({ ok: true });
  });

  contador += 1;
  await import(`../js/app-index.js?a11y=${contador}`);
  const v = {
    ...dom,
    dom,
    red,
    llamadas,
    el: (id) => dom.elementos.get(id),
    /** Botón de un relé por su texto visible. */
    boton: (texto) => {
      for (const li of dom.elementos.get('relay-list').children) {
        for (const b of li.children) if (b.textContent === texto) return b;
      }
      throw new Error(`no hay botón «${texto}»`);
    },
    /** Deja pasar la acción y el retraso del anuncio. */
    anunciado: async () => {
      await asentar();
      t.mock.timers.tick(60);
      return dom.texto('announcer');
    },
  };
  if (estado === 'ok') await esperar(() => dom.elementos.get('relay-list').children.length === 2, 'el panel pintado');
  return v;
}

test('H5: encender y apagar un relé se confirma por #announcer, también si se repite', async (t) => {
  const v = await cargar(t);

  v.boton('Encender Luz patio').click();
  assert.equal(await v.anunciado(), 'Encendido: Luz patio');
  assert.deepEqual(JSON.parse(v.llamadas.at(-1).body), { state: 'on' });

  const antes = v.historial('announcer').length;
  v.boton('Encender Luz patio').click();
  assert.equal(await v.anunciado(), 'Encendido: Luz patio');
  assert.deepEqual(v.historial('announcer').slice(antes), ['', 'Encendido: Luz patio'], 'el mismo aviso se vuelve a escribir');

  v.boton('Apagar Luz patio').click();
  assert.equal(await v.anunciado(), 'Apagado: Luz patio');
  assert.equal(v.texto('error'), '');
});

test('H5: un pulso confirmado se anuncia; uno cancelado no', async (t) => {
  const v = await cargar(t);
  const antes = v.historial('announcer').length;

  v.boton('Activar Sirena').click();
  assert.equal(v.el('confirm-dialog').open, true);
  v.el('confirm-dialog').cerrarCon('cancel');
  await v.anunciado();
  assert.equal(v.historial('announcer').length, antes, 'cancelar no anuncia nada');
  assert.equal(v.llamadas.filter((l) => l.url === '/pwa/relays/sirena').length, 0);

  v.boton('Activar Sirena').click();
  v.el('confirm-dialog').cerrarCon('ok');
  assert.equal(await v.anunciado(), 'Activado: Sirena');
  assert.equal(v.llamadas.filter((l) => l.url === '/pwa/relays/sirena').length, 1);
});

test('H5: una frase enviada se confirma con el nombre de la cámara', async (t) => {
  const v = await cargar(t);
  v.el('phrase-camera').value = 'entrada';
  v.el('phrase-form').dispatchEvent(evento('submit', { submitter: { value: 'ya_voy' } }));
  assert.equal(await v.anunciado(), 'Frase enviada a Entrada');
  assert.equal(v.llamadas.at(-1).url, '/pwa/phrases/ya_voy?camera=entrada');
});

test('H5: si la acción falla hay error y no se anuncia éxito', async (t) => {
  const v = await cargar(t);
  const antes = v.historial('announcer').length;
  v.red.acciones = 'fallo';

  v.boton('Encender Luz patio').click();
  await v.anunciado();
  assert.equal(v.texto('error'), ERROR_SERVIDOR);
  v.el('phrase-camera').value = 'entrada';
  v.el('phrase-form').dispatchEvent(evento('submit', { submitter: { value: 'ya_voy' } }));
  await v.anunciado();
  assert.equal(v.texto('error'), ERROR_SERVIDOR);
  assert.equal(v.historial('announcer').length, antes, 'ningún aviso de éxito');
});

test('H3: el error de red del sondeo se retira en el primer sondeo correcto y se anuncia «Conexión recuperada»', async (t) => {
  const v = await cargar(t, { estado: 'caida' });
  await esperar(() => v.texto('error') === ERROR_RED, 'el error de red del sondeo');

  t.mock.timers.tick(5000);
  await asentar();
  assert.equal(v.texto('error'), ERROR_RED, 'mientras siga caída, el error sigue');

  v.red.estado = 'ok';
  t.mock.timers.tick(5000);
  await esperar(() => v.texto('error') === '', 'el error se retira');
  assert.equal(await v.anunciado(), 'Conexión recuperada');

  const anuncios = v.historial('announcer').length;
  t.mock.timers.tick(5000);
  await esperar(() => v.llamadas.filter((l) => l.url === '/pwa/state').length >= 4, 'otro sondeo correcto');
  await v.anunciado();
  assert.equal(v.historial('announcer').length, anuncios, 'la recuperación se anuncia una sola vez');
});

test('H3: un sondeo correcto no borra el error de una acción', async (t) => {
  const v = await cargar(t);
  v.red.acciones = 'fallo';
  v.boton('Encender Luz patio').click();
  await v.anunciado();
  assert.equal(v.texto('error'), ERROR_SERVIDOR);

  const sondeos = v.llamadas.filter((l) => l.url === '/pwa/state').length;
  t.mock.timers.tick(5000);
  await esperar(() => v.llamadas.filter((l) => l.url === '/pwa/state').length > sondeos, 'otro sondeo correcto');
  await asentar();
  assert.equal(v.texto('error'), ERROR_SERVIDOR, 'el error de la acción sigue a la vista');
});
```

Rojo: `bash $S/verificar.sh a11y 3 --rojo 'cd web && node --test tests/a11y-index.test.js'` → falla (4 de 6; los dos
que ya pasan son guardas: un fallo no anuncia éxito y un sondeo correcto no borra el error de una acción).

Implementación, `web/js/app-index.js`:

```diff
--- a/web/js/app-index.js
+++ b/web/js/app-index.js
@@ -7,6 +7,6 @@
 
 import { createApi } from './api.js';
-import { MODES, describeChanges, floorIcon, floorLabel, liveHref } from './state.js';
-import { $, announce, el, poll, setText, showError } from './ui.js';
+import { MODES, describeChanges, floorIcon, floorLabel, liveHref, phraseDoneLabel, relayDoneLabel } from './state.js';
+import { $, announce, createPollNotice, el, poll, setText, showError } from './ui.js';
 
 const api = createApi({ fetch: (u, i) => fetch(u, i), getCookie: () => document.cookie });
@@ -17,9 +17,14 @@
 let firmaFrases = null;
 
-/** Ejecuta una acción: limpia el error anterior y lo muestra si falla. */
-async function accion(fn) {
+/**
+ * Ejecuta una acción: limpia el error anterior y lo muestra si falla. Si
+ * sale bien y hay texto de `exito`, lo anuncia: sin eso, quien no ve la
+ * pantalla no sabe si el relé o la frase llegaron.
+ */
+async function accion(fn, exito = null) {
   showError(null);
   try {
     await fn();
+    if (exito) announce([exito]);
   } catch (error) {
     showError(error);
@@ -80,6 +85,6 @@
         const encender = el('button', { type: 'button', class: 'button', text: `Encender ${nombre}` });
         const apagar = el('button', { type: 'button', class: 'button', text: `Apagar ${nombre}` });
-        encender.addEventListener('click', () => accion(() => api.setRelay(relay.id, 'on')));
-        apagar.addEventListener('click', () => accion(() => api.setRelay(relay.id, 'off')));
+        encender.addEventListener('click', () => accion(() => api.setRelay(relay.id, 'on'), relayDoneLabel(relay, 'on')));
+        apagar.addEventListener('click', () => accion(() => api.setRelay(relay.id, 'off'), relayDoneLabel(relay, 'off')));
         return el('li', {}, [encender, apagar]);
       }),
@@ -128,5 +133,5 @@
           return;
         }
-        accion(() => api.setRelay(relay.id, null)).then(resolve, resolve);
+        accion(() => api.setRelay(relay.id, null), relayDoneLabel(relay, null)).then(resolve, resolve);
       },
       { once: true },
@@ -135,6 +140,6 @@
 }
 
-async function refrescar() {
-  const state = await api.getState();
+/** Pinta el estado. `avisos` son mensajes extra que se anuncian junto con los cambios. */
+function pintar(state, avisos = []) {
   pintarModo(state);
   pintarPiso(state);
@@ -142,8 +147,12 @@
   pintarRelays(state.relays);
   pintarFrases(state.phrases, state.cameras);
-  announce(describeChanges(anterior, state));
+  announce([...avisos, ...describeChanges(anterior, state)]);
   anterior = state;
 }
 
+async function refrescar() {
+  pintar(await api.getState());
+}
+
 for (const boton of document.querySelectorAll('[data-mode]')) {
   boton.addEventListener('click', () => {
@@ -163,13 +172,16 @@
     const camara = $('#phrase-camera') ? $('#phrase-camera').value : '';
     if (!frase || !camara) return;
-    accion(() => api.sayPhrase(frase, camara));
+    accion(() => api.sayPhrase(frase, camara), phraseDoneLabel(camara, anterior ? anterior.cameras : []));
   });
 }
 
+const sondeo = createPollNotice();
+
 poll(async () => {
   try {
-    await refrescar();
+    const state = await api.getState();
+    pintar(state, sondeo.recovered() ? ['Conexión recuperada'] : []);
   } catch (error) {
-    showError(error);
+    sondeo.failed(error);
   }
 }, 5000);
```

Notas: `refrescar()` se parte en `pintar(state, avisos)` + `refrescar()` porque `sondeo.recovered()` solo puede
llamarse cuando `getState()` ya respondió bien. El anuncio del pulso sale después de cerrarse el diálogo, así que
nunca se escribe con la página inerte. `web/tests/shell.test.js:168-171` exige que `app-index.js` siga usando
`.getState()`, `.setRelay(`, `.sayPhrase(`, `.showModal()` y `returnValue`: el diff no quita ninguno.

Verde: `bash $S/verificar.sh a11y 3 'cd web && node --test "tests/*.test.js"'` → `# pass 152`, `# fail 0`.

Criterios de aceptación: cada relé y cada frase que la casa acepta se anuncia con su texto; repetir la misma acción
se vuelve a anunciar; cancelar el pulso no anuncia; un fallo muestra `#error` y no anuncia éxito; el error de red
del sondeo se retira en el primer sondeo correcto con «Conexión recuperada», una sola vez; el error de una acción
no lo borra el sondeo. Commit: `git commit --only -- web/js/app-index.js web/tests/a11y-index.test.js`.

## Tarea 4 — CSS: separación de botones, hover, active y estado ocupado; versión del shell

Archivos: `web/tests/a11y-css.test.js` (nuevo), `web/css/app.css`, `web/sw.js`, `web/tests/v2-live.test.js`.
Cubre los hallazgos 6, 7 y 10, y el aspecto del `aria-disabled` de la tarea 2.

Test, `web/tests/a11y-css.test.js` (completo):

```js
/**
 * Hallazgos de la auditoría WCAG 2.2 AA que se resuelven en el CSS y el
 * shell: botones vecinos separados (2.5.8 y anillo de foco a la vista,
 * 2.4.7), `:hover` y `:active` que no dependen solo del color, y el estado
 * ocupado (`aria-disabled`) con el mismo aspecto que `disabled`.
 */

import { test } from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';

const leer = (rel) => readFileSync(new URL(`../${rel}`, import.meta.url), 'utf8');
const css = leer('css/app.css');

/** Cuerpo de la primera regla cuyo selector cumple `selector`. */
function regla(selector) {
  for (const m of css.matchAll(/([^{}]+)\{([^{}]*)\}/g)) {
    if (selector.test(m[1].trim())) return m[2];
  }
  return null;
}

/** Longitud CSS en px (1rem = 16px). */
function px(valor) {
  const m = /^(\d*\.?\d+)(rem|px)$/.exec(String(valor).trim());
  assert.ok(m, `longitud no reconocida: ${valor}`);
  return Number(m[1]) * (m[2] === 'rem' ? 16 : 1);
}

const NO_SOLO_COLOR = /(^|[;\s])(box-shadow|text-decoration|outline|border-width|border-style|scale|transform|font-weight)\s*:/;
const SIN_BLOQUEADOS = /:not\(\s*:disabled\s*,\s*\[aria-disabled="true"\]\s*\)/;

test('H6/H7: los botones de un mismo relé quedan separados al menos 8 px', () => {
  const li = regla(/^\.plain-list\s*>\s*li$/);
  assert.ok(li, 'falta la regla `.plain-list > li`');
  assert.match(li, /display:\s*flex/);
  assert.match(li, /flex-wrap:\s*wrap/, 'en 320 px los botones bajan de línea en vez de desbordar');
  const gap = /(?:^|[;\s])gap:\s*([^;]+);/.exec(li);
  assert.ok(gap, '`.plain-list > li` sin gap');
  assert.ok(px(gap[1]) >= 8, `separación de ${px(gap[1])} px (< 8)`);
});

test('H7: el anillo de foco cabe en la separación (no lo tapa el botón vecino)', () => {
  const foco = regla(/^:focus-visible$/);
  const ancho = px(/outline:\s*(\S+)\s+solid/.exec(foco)[1]);
  const offset = px(/outline-offset:\s*([^;]+);/.exec(foco)[1]);
  const gap = px(/(?:^|[;\s])gap:\s*([^;]+);/.exec(regla(/^\.plain-list\s*>\s*li$/))[1]);
  assert.ok(ancho + offset <= gap, `anillo de ${ancho + offset} px en una separación de ${gap} px`);
});

test('H10: .button tiene :hover visible sin depender solo del color, y solo donde hay puntero', () => {
  const bloque = /@media\s*\(hover:\s*hover\)\s*\{([\s\S]*?\})\s*\}/.exec(css);
  assert.ok(bloque, 'falta @media (hover: hover): en táctil el hover se queda pegado');
  const m = /(\.button:hover[^{]*)\{([^}]*)\}/.exec(bloque[1]);
  assert.ok(m, 'falta .button:hover');
  assert.match(m[1], SIN_BLOQUEADOS, 'un botón bloqueado no reacciona al puntero');
  assert.match(m[2], NO_SOLO_COLOR);
});

test('H10: .button tiene :active visible sin depender solo del color', () => {
  const sinForzados = css.slice(0, css.search(/@media\s*\(forced-colors:\s*active\)/));
  const m = /(\.button:active[^{]*)\{([^}]*)\}/.exec(sinForzados);
  assert.ok(m, 'falta .button:active');
  assert.match(m[1], SIN_BLOQUEADOS);
  assert.match(m[2], NO_SOLO_COLOR);
  assert.doesNotMatch(css, /transition\s*:/, 'sin transiciones: el cambio es inmediato y no hay movimiento que reducir');
});

test('H10: con colores forzados (sin box-shadow) hover y active siguen viéndose', () => {
  const forzados = css.slice(css.search(/@media\s*\(forced-colors:\s*active\)/));
  assert.match(forzados, /\.button:hover[^{]*\{[^}]*border-color:\s*Highlight/);
  assert.match(forzados, /\.button:active[^{]*\{[^}]*border-color:\s*Highlight/);
});

test('H4: aria-disabled="true" se ve igual que disabled (y no solo por color)', () => {
  const m = /([^{}]*\.button\[aria-disabled="true"\][^{}]*)\{([^}]*)\}/.exec(css);
  assert.ok(m, 'falta el estilo de .button[aria-disabled="true"]');
  assert.match(m[1], /\.button:disabled/, 'misma regla que :disabled');
  assert.match(m[2], /border-style:\s*dashed/);
  assert.match(m[2], /cursor:\s*not-allowed/);
});

test('el shell cambió: el service worker sube a v3 y las páginas siguen sin inline', () => {
  assert.match(leer('sw.js'), /const VERSION = 'v3';/);
  for (const pagina of ['index.html', 'live.html']) {
    assert.doesNotMatch(leer(pagina), /<script(?![^>]*\bsrc=)[^>]*>|<style\b|\sstyle=|\son[a-z]+=/i, `${pagina} sin script, estilo ni eventos inline`);
  }
  for (const js of ['js/app-live.js', 'js/app-index.js', 'js/ui.js', 'js/state.js']) {
    assert.doesNotMatch(leer(js), /\.style\b|innerHTML|setAttribute\(\s*['"](style|on)/, `${js} sin estilos ni HTML inline`);
  }
});
```

Rojo: `bash $S/verificar.sh a11y 4 --rojo 'cd web && node --test tests/a11y-css.test.js'` → falla (7 de 7).

Implementación, `web/css/app.css`:

```diff
--- a/web/css/app.css
+++ b/web/css/app.css
@@ -64,4 +64,5 @@
 .state-line { font-weight: 600; margin: 0 0 0.75rem; }
 .plain-list { list-style: none; margin: 0; padding: 0; display: grid; gap: 0.5rem; }
+.plain-list > li { display: flex; flex-wrap: wrap; gap: 0.5rem; }
 .button-row { display: flex; flex-wrap: wrap; gap: 0.5rem; }
 .button-column { display: grid; gap: 0.5rem; margin-block-start: 0.75rem; }
@@ -91,5 +92,10 @@
 
 .button.danger { background: var(--danger); border-color: var(--danger); color: var(--on-danger); }
-.button:disabled { cursor: not-allowed; border-style: dashed; background: var(--surface); color: var(--muted); }
+.button:disabled, .button[aria-disabled="true"] { cursor: not-allowed; border-style: dashed; background: var(--surface); color: var(--muted); }
+
+@media (hover: hover) {
+  .button:hover:not(:disabled, [aria-disabled="true"]) { box-shadow: inset 0 0 0 2px currentColor; text-decoration: underline; }
+}
+.button:active:not(:disabled, [aria-disabled="true"]) { box-shadow: inset 0 0 0 4px currentColor; scale: 0.97; }
 
 .talk { inline-size: 100%; min-block-size: 5rem; justify-content: center; font-size: 1.25rem; touch-action: manipulation; user-select: none; -webkit-user-select: none; -webkit-touch-callout: none; }
@@ -127,4 +133,5 @@
 @media (forced-colors: active) {
   .button[aria-pressed="true"], .talk[data-live="true"] { border-width: 4px; border-style: double; }
+  .button:hover:not(:disabled, [aria-disabled="true"]), .button:active:not(:disabled, [aria-disabled="true"]) { border-color: Highlight; }
   :focus-visible { outline-color: Highlight; }
 }
```

Implementación, `web/sw.js`:

```diff
--- a/web/sw.js
+++ b/web/sw.js
@@ -12,5 +12,5 @@
  */
 
-const VERSION = 'v2';
+const VERSION = 'v3';
 const CACHE_PREFIX = 'sentinel-shell-';
 const CACHE = CACHE_PREFIX + VERSION;
```

**Único test existente que se ajusta**, `web/tests/v2-live.test.js:236`: afirmaba la versión exacta `v2` del
service worker. El shell cambió otra vez, así que la regla de despliegue obliga a subirla; la aserción pasa a
exigir «v3 o mayor» (no se debilita: sigue fallando si alguien vuelve a `v2`):

```diff
--- a/web/tests/v2-live.test.js
+++ b/web/tests/v2-live.test.js
@@ -234,5 +234,5 @@
 test('el shell cambió: el service worker sube de versión y el HTML sigue sin inline', () => {
   const sw = readFileSync(`${WEB}sw.js`, 'utf8');
-  assert.match(sw, /const VERSION = 'v2';/);
+  assert.match(sw, /const VERSION = 'v(?:[3-9]|[1-9]\d+)';/, 'el shell cambió después de v2: la versión solo sube');
   const html = readFileSync(`${WEB}live.html`, 'utf8');
   assert.doesNotMatch(html, /<script(?![^>]*\bsrc=)[^>]*>|<style\b|\sstyle=|\son[a-z]+=/i, 'live.html sin script, estilo ni eventos inline');
```

Notas del CSS: los colores salen de `currentColor` y de `Highlight` (ya usado en `:focus-visible`); no agregues
hexadecimales, `rgb()` ni `transition` — `web/tests/shell.test.js:269-274` prohíbe colores fuera de los tokens.
`scale` es una propiedad propia (Baseline 2022), no `transform`. El `@media (hover: hover)` evita el hover pegado
en pantallas táctiles. Sin `position: fixed|sticky`, sin `outline: none`.

Verde: `bash $S/verificar.sh a11y 4 'cd web && node --test "tests/*.test.js"'` → `# pass 159`, `# fail 0`.

Criterios de aceptación: `.plain-list > li` separa sus botones 8 px y el anillo de foco (6 px) cabe; `.button`
tiene `:hover` y `:active` con una propiedad que no es color, ambos excluyen `:disabled` y `[aria-disabled="true"]`;
con colores forzados cambian el borde; `aria-disabled="true"` comparte la regla de `:disabled`; `sw.js` en `v3`;
HTML y JS siguen sin inline (CSP `default-src 'self'` intacta). Commit:
`git commit --only -- web/css/app.css web/sw.js web/tests/a11y-css.test.js web/tests/v2-live.test.js`.

## Verificación final

```bash
bash $S/verificar.sh a11y final 'cd web && node --test "tests/*.test.js"'
bash $S/verificar.sh a11y final 'for f in web/js/*.js web/sw.js web/tests/*.mjs; do node --check "$f" || exit 1; done'
bash $S/verificar.sh a11y final 'red-team-fuzzer .'
bash $S/verificar.sh a11y final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh a11y final 'test -z "$(git status --porcelain -- . ":!web" ":!.superpowers")"'
```

Salida esperada: `# pass 159`, `# fail 0`; los demás comandos salen 0. Commits: uno por tarea, en español, con el
porqué, sin ninguna atribución a IA (`Co-Authored-By` prohibido), con `git commit --only -- <rutas>`, y sin push.

## Fuera de alcance

- Cualquier archivo fuera de `web/` (y de `.superpowers/minimax/a11y/`); nada en `docs/`.
- `web/index.html`, `web/live.html`, `web/js/api.js`, `web/js/mic.js`, `web/js/ptt.js`, `web/js/sdp.js` y
  `web/tests/dev-server.mjs`: no se tocan. No hay archivos públicos nuevos ni cambia la lista `SHELL`.
- Borrar o debilitar tests existentes. El único ajuste es la línea 236 de `web/tests/v2-live.test.js`.
- El hallazgo 8 de la auditoría (no está en el encargo) y el foco cuando el sondeo reconstruye la lista de relés.
- Anunciar el cambio de modo cuando se pulsa el modo que ya está activo.
- Dependencias, empaquetadores, frameworks, `localStorage` o cualquier recurso externo.
- Push, PR o despliegue.

PLAN_LISTO
