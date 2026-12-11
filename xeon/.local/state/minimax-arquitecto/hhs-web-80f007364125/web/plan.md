# Plan sellado — carril `web` de hefesto-home-sentinel (PWA «🏠 Mi Casa»)

Entidad: **Hefesto / personal**. Rama `feature/web`, worktree `/home/cesar/Dev/worktrees/hhs-web`.
Solo se toca `web/` (y `.superpowers/minimax/web/`). Nada en `docs/`, `services/`, `deploy/`, `config/`.

## Diagnóstico

**Qué existe.** Repo nuevo: un solo commit (`87b36c2`, «Diseño y contratos iniciales de home-sentinel») con
`docs/superpowers/specs/2026-11-22-home-sentinel-design.md`, `docs/contracts/contratos.md`, `README.md` y
`.gitignore`. No existe `web/` ni ningún `package.json`. No hay código que seguir como patrón: este carril lo funda.

**Qué entrega este carril** (`docs/superpowers/specs/2026-11-22-home-sentinel-design.md:103`): «PWA: panel "Mi Casa",
vista en vivo WebRTC con micrófono, accesible WCAG 2.2 AA». Es estática, sin framework ni build
(spec `:48-49`: «PWA estática sin framework»); la sirve `sentinel-core` desde `/app/web`
(`docs/contracts/contratos.md:85`) y solo se alcanza por `tailscale serve` (spec `:72-74`, `:79-81`).

**Contrato que implementa (lado cliente), `docs/contracts/contratos.md`:**

| Qué | Línea | Lo que hace la PWA |
|---|---|---|
| Ids `^[a-z0-9_]{1,32}$` (cámara, relé) | `:19-21` | valida todo id antes de armar una ruta; nunca arma un host |
| `GET /` y `GET /live/{camera}` → archivos de `web/` | `:85` | `index.html` y `live.html` |
| `GET /pwa/state` → `{"mode","floor","cameras","relays","phrases"}` | `:76`, `:86` | sondeo (no hay canal push en el contrato) |
| `PUT /pwa/mode` `{"mode","by"}` → 200 · 422 | `:77`, `:86` | tres botones; `by` siempre `"pwa"` (`:58`) |
| `POST /pwa/relays/{id}` `{"state":"on"\|"off"}` o `{}` (pulse) → 200 · 404 | `:79`, `:86` | toggle: Encender/Apagar; pulse: confirmación |
| `POST /pwa/phrases/{id}?camera=` | `:86` | frase rápida con selector de cámara |
| `POST /pwa/audio/floor/acquire` `{"holder","camera","ttl_s":1..600}` → `<floor>` | `:80`, `:87` | siempre `holder:"owner"` |
| `POST /pwa/audio/floor/release` `{"holder","generation"}` → `<floor>` · 409 generación vieja | `:81`, `:87` | Devolver al Bot, Colgar, `pagehide` |
| `<floor>` = `{"holder":"idle"\|"bot"\|"owner","generation":int,"camera":str\|null,"expires_at":ISO\|null}` | `:61` | estado del piso de audio |
| `POST /pwa/live/{camera}/webrtc`, cuerpo SDP offer `application/sdp` ≤ 64 KiB → SDP answer | `:88-89` | una sola petición, sin trickle |
| CSRF: toda mutación lleva `X-Sentinel-CSRF` igual a la cookie `sentinel_csrf` | `:90` | cabecera en toda petición que no sea GET |

**Piso de audio** (spec `:66-68`): `owner` siempre expropia a `bot`; cada cambio sube la generación. Anti-objetivo
(spec `:19-22`): doble voz. De ahí la invariante central de este carril: **la pista del micrófono solo está
habilitada cuando la PWA tiene el piso `owner` y el usuario está pidiendo hablar.**

**go2rtc, verificado contra el código y la documentación oficial (22-nov, última versión `v1.9.15`,
<https://github.com/AlexxIT/go2rtc/releases/latest>):**

- `POST /api/webrtc?src=<stream>` con `Content-Type: application/sdp` es intercambio WHEP y **responde 201** con
  la respuesta SDP (`outputWebRTC`, <https://github.com/AlexxIT/go2rtc/blob/master/internal/webrtc/server.go>).
  El contrato no dice el código de estado: el cliente acepta cualquier 2xx.
- En esa ruta HTTP **no hay trickle ICE**: `PATCH` responde 405 (`// TODO: WHEP/WHIP` en el mismo archivo) y la
  respuesta sale de `GetCompleteAnswer` (respuesta completa, con todos los candidatos del servidor). Por lo tanto
  la PWA **espera a que termine la recolección ICE y envía `pc.localDescription.sdp`** (con sus candidatos), no la
  oferta de `createOffer()`. La documentación oficial no dice lo contrario; el trickle solo existe en la API
  WebSocket (`/api/ws`), que el contrato no proxifica
  (<https://github.com/AlexxIT/go2rtc/blob/master/internal/webrtc/README.md>).
- Una oferta con audio `sendrecv` es válida: go2rtc la desdobla en un medio `recvonly` y otro `sendonly`
  (`UnmarshalMedias`, <https://github.com/AlexxIT/go2rtc/blob/master/pkg/webrtc/helpers.go>). Con video
  `recvonly` la conexión se trata como consumidor (`IsConsumer`,
  <https://github.com/AlexxIT/go2rtc/blob/master/internal/webrtc/webrtc.go>).
- Como no hay renegociación por HTTP, el transceptor de audio `sendrecv` se declara desde la primera oferta **sin
  pista**, y el micrófono se engancha después con `sender.replaceTrack()` (no renegocia). Así el permiso de
  micrófono se pide recién cuando el usuario quiere hablar, y ver la cámara no exige micrófono.
- `iceServers: []`: en la tailnet no hace falta STUN y ningún paquete sale a internet (spec `:69`, `:72`).

**Guías web consultadas (skill `modern-web-guidance`, guías `dialog`, `forms`, `accessibility`, `dark-mode`, `color`,
`security`, `install-web-app`):** `<dialog>` nativo con `showModal()` y `<form method="dialog">`, sin `role`,
`aria-modal`, trampa de foco ni manejador de `Esc`; foco inicial en la acción segura; leer y limpiar `returnValue`;
`overscroll-behavior: contain` en `dialog:modal` y `::backdrop`. Una sola región `polite` y una sola `role="alert"`
por página. `<meta name="color-scheme" content="light dark">` + `color-scheme` en `:root`. `:focus-visible` con
`outline`. `textContent`, nunca `innerHTML`. Manifest con `id` estable. `light-dark()` no se usa (Baseline 2024, aún
no «widely available»): los temas van con `@media (prefers-color-scheme: dark)`. Los comandos declarativos
(`command`/`commandfor`) tampoco: el diálogo se abre desde JS.

**Herramientas comprobadas en este Xeon:** `node v22.23.4` (`/home/cesar/.nvm/versions/node/v22.23.4/bin/node`),
`red-team-fuzzer` y `universal-pattern-detector` en `/usr/local/bin`. **Cero dependencias npm**: no hay
`node_modules` ni `package-lock.json`; los tests usan solo `node:test`, `node:assert`, `node:vm`, `node:http`.
En Node 22 `node --test tests/` (directorio) falla: el comando correcto es `node --test "tests/*.test.js"`
(comprobado).

**Todos los tests de este plan se ejecutaron antes de sellar** contra una implementación de referencia fuera del
repo: 100 tests en verde, 6 corridas seguidas sin intermitencia; 18 mutaciones deliberadas (quitar el CSRF, habilitar
la pista antes del piso, no esperar ICE, cachear una navegación, `style=` en el HTML, etc.) fueron detectadas. Los dos
escáneres salieron 0 sobre esa referencia. Las páginas de referencia cargaron sin errores de consola bajo la CSP
estricta del doble (Tarea 6).

**Supuestos sobre lo que el contrato no define** (no se cambia el contrato; van al informe del arquitecto):

1. Rutas de los estáticos: se asume que core sirve `web/` en la raíz con la misma ruta relativa (`/index.html`,
   `/live.html`, `/sw.js`, `/manifest.webmanifest`, `/css/*`, `/js/*`, `/icons/*`) y **no** sirve `tests/` ni
   `package.json`. Por eso todo recurso se referencia con ruta absoluta desde `/` (una relativa se rompe en
   `/live/<cam>`).
2. La cookie `sentinel_csrf` la pone core al servir `/` y `/live/{camera}`, legible por JS (sin `HttpOnly`).
3. `POST /pwa/phrases/{id}?camera=` no tiene equivalente interno: se envía **sin cuerpo** y se acepta cualquier 2xx.
4. `mode` en `/pwa/state` puede venir como cadena o como objeto `<mode>`: se aceptan ambos.
5. Renovar el piso = volver a llamar a `acquire`; la PWA adopta la generación nueva que devuelva.

### Reglas para el constructor (valen para todas las tareas)

- **Los archivos de test se extraen del plan, no se reescriben.** Cada test está abajo entre una marca
  `<!-- archivo: RUTA -->` y un bloque de código. Extraer con esta función (desde la raíz del worktree):

  ```bash
  extraer() { mkdir -p "$(dirname "$1")" && awk -v m="<!-- archivo: $1 -->" '$0==m{w=1;next} w&&/^```/{n++;if(n==2)exit;next} w&&n==1' .superpowers/minimax/web/plan.md > "$1"; }
  ```

  Cada comando de verificación comprueba el `sha256` del test: **no se edita ningún archivo de `web/tests/*.test.js`**.
  Si un test parece imposible de cumplir, se escribe `.superpowers/minimax/web/bloqueo.md` con el motivo exacto; no se
  toca el test.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo comando se registra con
  `bash $S/verificar.sh web <N|final> [--rojo] '<comando>'` desde la raíz del worktree. **El número de tarea es
  obligatorio en cada llamada.**
- TDD por tarea: extraer el test → verificar en `--rojo` → implementar lo mínimo → verificar en verde → commit.
- Commits: en español, con el porqué, **sin ninguna atribución a IA** (`Co-Authored-By` prohibido),
  `git commit --only -- <rutas>`. Nada de `push`, nada de `--no-verify`.
- Sin dependencias: no se crea `node_modules`, `package-lock.json`, bundler, TypeScript ni framework. Vue, Svelte,
  jQuery y React están vetados.
- JS: módulos ES (`web/package.json` declara `"type": "module"`), imports solo relativos `./x.js`. Prohibido en
  `web/js/*.js` y `web/sw.js`: `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `eval`,
  `new Function`, `.style` / `setAttribute('style'…)` (los estados visuales van con clases, `hidden` y atributos
  `data-*`/`aria-*`), cualquier `http://`/`https://`/`stun:`/`turn:`, `localStorage`/`sessionStorage`/`indexedDB`.
- Ningún dato del servidor llega al DOM sin pasar por `normalizeState`/`normalizeFloor` y `textContent`.
- Textos de interfaz en español. Nada de PII ni tokens en `console.*`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, porque el controlador del micrófono se reduce a una sola
  invariante (`pista habilitada = piso owner ∧ pidiendo hablar`) sobre cuatro banderas, sin `switch` por estado ni
  comportamiento distinto por estado; funciones puras con dependencias inyectadas bastan y son las que se prueban.
- Razón: no hay tres casos concretos ni acoplamiento probado que justifiquen State, Strategy u Observer; el
  `onChange` es un único callback, no una lista de suscriptores.
- Los avisos BAJO de `universal-pattern-detector` del tipo «Lista larga de parámetros → Builder» sobre funciones que
  reciben **un objeto de opciones desestructurado** (`createMic({...})`, `connect({...})`) son falsos positivos: ya
  es un Parameter Object. No se refactoriza por ellos.

## Tarea 1 — Base del carril y módulo puro de estado (`state.js`)

**Archivos:** `web/package.json`, `web/tests/state.test.js` (extraídos del plan), `web/js/state.js` (nuevo).

<!-- archivo: web/package.json -->
```json
{
  "name": "hefesto-home-sentinel-web",
  "private": true,
  "type": "module",
  "engines": { "node": ">=22 <23" },
  "scripts": { "test": "node --test \"tests/*.test.js\"" }
}
```

**Contrato de `web/js/state.js`** (sin DOM, sin red, sin efectos):

```js
export const ID_RE;                       // /^[a-z0-9_]{1,32}$/
export const MODES;                       // congelado: [{id:'armed_away',label:'Fuera de casa',icon}, {id:'night',label:'Noche',icon}, {id:'home',label:'En casa',icon}]
export function isValidId(v);             // string que cumple ID_RE
export function modeLabel(id);            // etiqueta o 'Desconocido'
export function normalizeFloor(raw);      // <floor> válido, o {holder:'idle',generation:0,camera:null,expires_at:null}
export function normalizeState(raw);      // {mode,floor,cameras,relays,phrases}; TypeError si raw no es objeto plano
export function floorLabel(floor, cameras = []); // 'Audio libre: nadie habla' | 'Habla el asistente automático (Portón)' | 'Hablas tú (Portón)'
export function floorIcon(floor);         // un emoji distinto por holder
export function describeChanges(prev, next); // string[] para la región aria-live; [] si prev es null o nada cambió
export function cameraFromPath(pathname); // '/live/porton' → 'porton'; cualquier otra cosa → null
export function liveHref(id);             // '/live/<id>'; TypeError si el id no es válido
export function withoutToken(href);       // quita solo ?t= y devuelve ruta relativa (pathname+search+hash)
```

Reglas de `normalizeState`: `mode` acepta cadena u objeto `{mode}`; un modo fuera de `MODES` queda `'unknown'`.
Se descartan las entradas que no sean objeto o cuyo `id` no cumpla `ID_RE`; relés con `kind` distinto de
`toggle`/`pulse` se descartan; `name` se convierte a cadena y se corta a 80 caracteres, `text` a 200.
`describeChanges` anuncia `Modo: <etiqueta>` y/o `floorLabel(...)` solo cuando cambia el modo, o el `holder` o la
`camera` del piso (un cambio solo de `generation`/`expires_at` no se anuncia).

<!-- archivo: web/tests/state.test.js -->
```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import {
  ID_RE, MODES, isValidId, modeLabel, normalizeFloor, normalizeState,
  floorLabel, floorIcon, describeChanges, cameraFromPath, liveHref, withoutToken,
} from '../js/state.js';

const RAW = {
  mode: 'night',
  floor: { holder: 'bot', generation: 7, camera: 'porton', expires_at: '2026-11-22T03:10:00Z' },
  cameras: [{ id: 'porton', name: 'Portón' }, { id: 'patio_2', name: 'Patio' }],
  relays: [
    { id: 'luz_patio', name: 'Luz patio', kind: 'toggle' },
    { id: 'sirena', name: 'Sirena', kind: 'pulse' },
  ],
  phrases: [{ id: 'paquete', text: 'Hola, deja el paquete en la reja, gracias.' }],
};

test('ID_RE es la regex del contrato', () => {
  assert.equal(ID_RE.source, '^[a-z0-9_]{1,32}$');
  assert.equal(isValidId('porton'), true);
  assert.equal(isValidId('a'.repeat(32)), true);
  for (const malo of ['', 'a'.repeat(33), 'Porton', 'por-ton', '../x', 'a/b', 'a b', 'a?b', null, undefined, 7, {}]) {
    assert.equal(isValidId(malo), false, `debe rechazar ${String(malo)}`);
  }
});

test('MODES trae los tres modos del contrato con texto e ícono', () => {
  assert.deepEqual(MODES.map((m) => m.id), ['armed_away', 'night', 'home']);
  for (const m of MODES) {
    assert.ok(m.label.length > 0);
    assert.ok(m.icon.length > 0);
  }
  assert.equal(modeLabel('armed_away'), 'Fuera de casa');
  assert.equal(modeLabel('night'), 'Noche');
  assert.equal(modeLabel('home'), 'En casa');
  assert.equal(modeLabel('otro'), 'Desconocido');
  assert.ok(Object.isFrozen(MODES));
});

test('normalizeFloor valida y cae a idle', () => {
  assert.deepEqual(normalizeFloor(RAW.floor), RAW.floor);
  const idle = { holder: 'idle', generation: 0, camera: null, expires_at: null };
  assert.deepEqual(normalizeFloor(null), idle);
  assert.deepEqual(normalizeFloor('x'), idle);
  assert.deepEqual(normalizeFloor({ holder: 'root', generation: 3 }), idle);
  assert.deepEqual(normalizeFloor({ holder: 'owner', generation: -1 }), idle);
  assert.deepEqual(normalizeFloor({ holder: 'owner', generation: 1.5 }), idle);
  assert.deepEqual(
    normalizeFloor({ holder: 'owner', generation: 2, camera: '../etc', expires_at: 5 }),
    { holder: 'owner', generation: 2, camera: null, expires_at: null },
  );
});

test('normalizeState acepta el contrato y descarta lo inválido', () => {
  const s = normalizeState(RAW);
  assert.equal(s.mode, 'night');
  assert.deepEqual(s.floor, RAW.floor);
  assert.deepEqual(s.cameras, RAW.cameras);
  assert.deepEqual(s.relays, RAW.relays);
  assert.deepEqual(s.phrases, RAW.phrases);

  // el modo puede venir como objeto <mode> del contrato
  assert.equal(normalizeState({ ...RAW, mode: { mode: 'home', changed_at: 'x', by: 'pwa' } }).mode, 'home');
  assert.equal(normalizeState({ ...RAW, mode: 'pirata' }).mode, 'unknown');

  const sucio = normalizeState({
    mode: 'home',
    cameras: [{ id: '../x', name: 'mala' }, { id: 'ok', name: 42 }, null, 'x', { id: 'larga', name: 'n'.repeat(500) }],
    relays: [{ id: 'r1', name: 'R', kind: 'explode' }, { id: 'r2', name: 'R2', kind: 'pulse' }],
    phrases: [{ id: 'BAD ID', text: 'x' }, { id: 'f1', text: 't'.repeat(999) }],
  });
  assert.deepEqual(sucio.cameras.map((c) => c.id), ['ok', 'larga']);
  assert.equal(sucio.cameras[0].name, '42');
  assert.equal(sucio.cameras[1].name.length, 80);
  assert.deepEqual(sucio.relays, [{ id: 'r2', name: 'R2', kind: 'pulse' }]);
  assert.deepEqual(sucio.phrases.map((p) => p.id), ['f1']);
  assert.equal(sucio.phrases[0].text.length, 200);
  assert.equal(sucio.floor.holder, 'idle');

  assert.throws(() => normalizeState(null), TypeError);
  assert.throws(() => normalizeState('hola'), TypeError);
  assert.throws(() => normalizeState([]), TypeError);
});

test('floorLabel y floorIcon dan texto e ícono distintos por tenedor', () => {
  const cams = RAW.cameras;
  const idle = floorLabel({ holder: 'idle', generation: 1, camera: null, expires_at: null }, cams);
  const bot = floorLabel({ holder: 'bot', generation: 2, camera: 'porton', expires_at: null }, cams);
  const owner = floorLabel({ holder: 'owner', generation: 3, camera: 'porton', expires_at: null }, cams);
  assert.equal(idle, 'Audio libre: nadie habla');
  assert.equal(bot, 'Habla el asistente automático (Portón)');
  assert.equal(owner, 'Hablas tú (Portón)');
  assert.equal(floorLabel({ holder: 'owner', generation: 3, camera: null, expires_at: null }, cams), 'Hablas tú');
  assert.equal(floorLabel({ holder: 'bot', generation: 3, camera: 'otra', expires_at: null }, cams), 'Habla el asistente automático (otra)');
  const iconos = new Set(['idle', 'bot', 'owner'].map((h) => floorIcon({ holder: h })));
  assert.equal(iconos.size, 3);
});

test('describeChanges solo anuncia lo que cambió', () => {
  const a = normalizeState(RAW);
  assert.deepEqual(describeChanges(null, a), []);
  assert.deepEqual(describeChanges(a, a), []);
  const b = { ...a, mode: 'home' };
  assert.deepEqual(describeChanges(a, b), ['Modo: En casa']);
  const c = { ...a, floor: { ...a.floor, holder: 'owner', generation: 8 } };
  assert.deepEqual(describeChanges(a, c), ['Hablas tú (Portón)']);
  // un cambio solo de generación o de vencimiento no se anuncia (evita ruido en el lector de pantalla)
  const d = { ...a, floor: { ...a.floor, generation: 99, expires_at: '2026-11-22T03:20:00Z' } };
  assert.deepEqual(describeChanges(a, d), []);
  const e = { ...b, floor: c.floor };
  assert.deepEqual(describeChanges(a, e), ['Modo: En casa', 'Hablas tú (Portón)']);
});

test('cameraFromPath solo acepta /live/<id válido>', () => {
  assert.equal(cameraFromPath('/live/porton'), 'porton');
  assert.equal(cameraFromPath('/live/porton/'), 'porton');
  for (const malo of ['/', '/live', '/live/', '/live/Porton', '/live/a/b', '/live/..', '/live/%2e%2e', '/otra/porton', '/live/' + 'a'.repeat(33)]) {
    assert.equal(cameraFromPath(malo), null, malo);
  }
});

test('liveHref construye solo rutas relativas válidas', () => {
  assert.equal(liveHref('porton'), '/live/porton');
  assert.throws(() => liveHref('../x'), TypeError);
  assert.throws(() => liveHref('https://evil.example'), TypeError);
});

test('withoutToken quita solo el parámetro t y devuelve ruta relativa', () => {
  assert.equal(withoutToken('https://casa.example.ts.net/live/porton?t=abc.def'), '/live/porton');
  assert.equal(withoutToken('https://casa.example.ts.net/live/porton?t=abc&x=1#h'), '/live/porton?x=1#h');
  assert.equal(withoutToken('https://casa.example.ts.net/live/porton'), '/live/porton');
});
```

**Verificación:**

```bash
extraer web/package.json && extraer web/tests/state.test.js
bash $S/verificar.sh web 1 --rojo 'echo "4ec74f7fb2c63dc92a36ef3eeb1388d1a183c876637687610b0a8c53851c050c  web/tests/state.test.js" | sha256sum -c - && cd web && node --test tests/state.test.js'   # rojo: no existe js/state.js
# … implementar web/js/state.js …
bash $S/verificar.sh web 1 'echo "4ec74f7fb2c63dc92a36ef3eeb1388d1a183c876637687610b0a8c53851c050c  web/tests/state.test.js" | sha256sum -c - && cd web && node --test tests/state.test.js'
```

Salida esperada en verde: `# pass 9`, `# fail 0`, código 0.

**Criterios de aceptación:** los 9 tests pasan sin modificar el test; `state.js` no importa nada ni toca
`document`/`window`/`fetch`; `MODES` y sus elementos están congelados.

Commit: `git commit --only -- web/package.json web/tests/state.test.js web/js/state.js`.

## Tarea 2 — Cliente de la API `/pwa/*` con CSRF (`api.js`)

**Archivos:** `web/tests/api.test.js` (extraído), `web/js/api.js` (nuevo). Importa solo de `./state.js`.

**Contrato de `web/js/api.js`:**

```js
export const MAX_SDP_BYTES = 65536;
export class ApiError extends Error { code; status; }   // new ApiError(code, status = 0)
// code ∈ invalid | csrf | network | timeout | unauthorized | not_found | conflict | unprocessable | too_large | server | bad_response
export function readCookie(cookieString, name);         // valor decodificado o null (nombre exacto; '' o codificación rota → null)
export function messageFor(error);                      // texto en español por código; cualquier otro error → 'Ocurrió un error inesperado.'
export function createApi({ fetch, getCookie, timeoutMs = 8000 });
// → { getState(), setMode(mode), setRelay(id, state /* 'on' | 'off' | null */), sayPhrase(id, camera),
//     acquireFloor(camera, ttlS = 300), releaseFloor(generation, { keepalive = false } = {}), sendOffer(camera, sdp) }
```

| Método | Petición | Devuelve |
|---|---|---|
| `getState()` | `GET /pwa/state` | `normalizeState(json)` (`bad_response` si no es JSON u objeto) |
| `setMode(m)` | `PUT /pwa/mode` `{"mode":m,"by":"pwa"}` | JSON o `null` si el cuerpo viene vacío |
| `setRelay(id, s)` | `POST /pwa/relays/<id>` con `{"state":s}`; `s === null` → `{}` | JSON o `null` |
| `sayPhrase(id, cam)` | `POST /pwa/phrases/<id>?camera=<cam>` **sin cuerpo** | JSON o `null` |
| `acquireFloor(cam, ttl)` | `POST /pwa/audio/floor/acquire` `{"holder":"owner","camera":cam,"ttl_s":ttl}` | `normalizeFloor(json)` |
| `releaseFloor(g, {keepalive})` | `POST /pwa/audio/floor/release` `{"holder":"owner","generation":g}` | `normalizeFloor(json)` |
| `sendOffer(cam, sdp)` | `POST /pwa/live/<cam>/webrtc`, `Content-Type: application/sdp`, cuerpo = `sdp` | texto de la respuesta |

Reglas:

- Toda petición: URL **relativa** que empieza por `/pwa/`, `credentials: 'same-origin'`, `cache: 'no-store'`,
  `redirect: 'error'`, y `signal: AbortSignal.timeout(timeoutMs)` salvo con `keepalive` (ahí va `keepalive: true` y
  **sin** `signal`).
- Toda petición que no sea GET lleva `X-Sentinel-CSRF` = `readCookie(getCookie(), 'sentinel_csrf')`. Si no hay
  cookie: `ApiError('csrf')` **sin llamar a `fetch`**.
- Validación **antes** de llamar a la red (`ApiError('invalid')`): ids con `isValidId`; `mode` ∈ `MODES`;
  `state` ∈ `'on' | 'off' | null`; `ttlS` entero 1..600; `generation` entero ≥ 0; `sdp` cadena no vacía.
- `sendOffer`: si la oferta pesa más de `MAX_SDP_BYTES` en UTF-8 (`TextEncoder`) → `ApiError('too_large')` sin
  enviar; la respuesta debe empezar por `v=0` (si no, `bad_response`). Acepta 200 y 201.
- Estados HTTP → código: 401 y 403 `unauthorized`, 404 `not_found`, 409 `conflict`, 413 `too_large`,
  422 `unprocessable`, cualquier otro no-2xx `server`; `e.status` lleva el número.
- `fetch` que rechaza con `TimeoutError`/`AbortError` → `timeout`; cualquier otro rechazo → `network`.
- `messageFor` nunca devuelve el mensaje crudo del error (no filtra direcciones ni detalles internos).

<!-- archivo: web/tests/api.test.js -->
```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { ApiError, MAX_SDP_BYTES, createApi, messageFor, readCookie } from '../js/api.js';

const CSRF = 'tok_123-abc';
const FLOOR = { holder: 'owner', generation: 9, camera: 'porton', expires_at: '2026-11-22T03:15:00Z' };

function harness(responder, cookie = `otra=1; sentinel_csrf=${CSRF}; z=2`) {
  const calls = [];
  const fetch = async (url, init = {}) => {
    calls.push({ url, init });
    return responder(url, init);
  };
  const api = createApi({ fetch, getCookie: () => cookie, timeoutMs: 50 });
  return { api, calls };
}
const json = (body, status = 200) => new Response(JSON.stringify(body), { status, headers: { 'Content-Type': 'application/json' } });
const header = (init, name) => new Headers(init.headers).get(name);

test('readCookie lee el nombre exacto y decodifica', () => {
  assert.equal(readCookie('a=1; sentinel_csrf=abc; b=2', 'sentinel_csrf'), 'abc');
  assert.equal(readCookie('sentinel_csrf=a%20b', 'sentinel_csrf'), 'a b');
  assert.equal(readCookie('xsentinel_csrf=no; sentinel_csrfx=no', 'sentinel_csrf'), null);
  assert.equal(readCookie('', 'sentinel_csrf'), null);
  assert.equal(readCookie('sentinel_csrf=', 'sentinel_csrf'), null);
  assert.equal(readCookie('sentinel_csrf=%E0%A4%A', 'sentinel_csrf'), null); // codificación rota
});

test('getState: GET /pwa/state sin CSRF, mismas credenciales, sin caché', async () => {
  const { api, calls } = harness(() => json({ mode: 'home', floor: FLOOR, cameras: [{ id: 'porton', name: 'Portón' }], relays: [], phrases: [] }));
  const s = await api.getState();
  assert.equal(s.mode, 'home');
  assert.equal(s.cameras[0].id, 'porton');
  assert.equal(calls.length, 1);
  assert.equal(calls[0].url, '/pwa/state');
  assert.equal(calls[0].init.method ?? 'GET', 'GET');
  assert.equal(header(calls[0].init, 'X-Sentinel-CSRF'), null);
  assert.equal(calls[0].init.credentials, 'same-origin');
  assert.equal(calls[0].init.cache, 'no-store');
  assert.equal(calls[0].init.redirect, 'error');
  assert.ok(calls[0].init.signal instanceof AbortSignal);
});

test('toda mutación lleva X-Sentinel-CSRF igual a la cookie y va a /pwa/', async () => {
  const { api, calls } = harness((url) => (url.includes('/webrtc') ? new Response('v=0\r\n', { status: 201 }) : json(FLOOR)));
  await api.setMode('night');
  await api.setRelay('luz_patio', 'on');
  await api.setRelay('sirena', null);
  await api.sayPhrase('paquete', 'porton');
  await api.acquireFloor('porton', 300);
  await api.releaseFloor(9);
  await api.sendOffer('porton', 'v=0\r\nm=video 9 UDP/TLS/RTP/SAVPF 96\r\n');
  assert.equal(calls.length, 7);
  for (const c of calls) {
    assert.ok(c.url.startsWith('/pwa/'), c.url);
    assert.ok(!/^[a-z]+:|^\/\//i.test(c.url), 'la URL nunca lleva host');
    assert.equal(header(c.init, 'X-Sentinel-CSRF'), CSRF);
    assert.equal(c.init.credentials, 'same-origin');
    assert.equal(c.init.redirect, 'error');
  }
  assert.deepEqual(calls.map((c) => [c.init.method, c.url]), [
    ['PUT', '/pwa/mode'],
    ['POST', '/pwa/relays/luz_patio'],
    ['POST', '/pwa/relays/sirena'],
    ['POST', '/pwa/phrases/paquete?camera=porton'],
    ['POST', '/pwa/audio/floor/acquire'],
    ['POST', '/pwa/audio/floor/release'],
    ['POST', '/pwa/live/porton/webrtc'],
  ]);
  assert.deepEqual(JSON.parse(calls[0].init.body), { mode: 'night', by: 'pwa' });
  assert.deepEqual(JSON.parse(calls[1].init.body), { state: 'on' });
  assert.deepEqual(JSON.parse(calls[2].init.body), {});
  assert.equal(calls[3].init.body, undefined);
  assert.deepEqual(JSON.parse(calls[4].init.body), { holder: 'owner', camera: 'porton', ttl_s: 300 });
  assert.deepEqual(JSON.parse(calls[5].init.body), { holder: 'owner', generation: 9 });
  assert.equal(header(calls[0].init, 'Content-Type'), 'application/json');
  assert.equal(header(calls[6].init, 'Content-Type'), 'application/sdp');
  assert.equal(calls[6].init.body, 'v=0\r\nm=video 9 UDP/TLS/RTP/SAVPF 96\r\n');
});

test('sin cookie CSRF no se envía nada y el error es csrf', async () => {
  const { api, calls } = harness(() => json(FLOOR), 'otra=1');
  await assert.rejects(api.setMode('home'), (e) => e instanceof ApiError && e.code === 'csrf');
  await assert.rejects(api.acquireFloor('porton', 60), (e) => e.code === 'csrf');
  assert.equal(calls.length, 0);
});

test('ids y valores inválidos se rechazan antes de llamar a la red', async () => {
  const { api, calls } = harness(() => json(FLOOR));
  const invalid = (e) => e instanceof ApiError && e.code === 'invalid';
  await assert.rejects(api.setMode('root'), invalid);
  await assert.rejects(api.setRelay('../x', 'on'), invalid);
  await assert.rejects(api.setRelay('luz', 'toggle'), invalid);
  await assert.rejects(api.sayPhrase('paquete', 'por/ton'), invalid);
  await assert.rejects(api.sayPhrase('pa quete', 'porton'), invalid);
  await assert.rejects(api.acquireFloor('PORTON', 60), invalid);
  await assert.rejects(api.acquireFloor('porton', 0), invalid);
  await assert.rejects(api.acquireFloor('porton', 601), invalid);
  await assert.rejects(api.acquireFloor('porton', 1.5), invalid);
  await assert.rejects(api.releaseFloor(-1), invalid);
  await assert.rejects(api.releaseFloor('9'), invalid);
  await assert.rejects(api.sendOffer('http://evil.example', 'v=0\r\n'), invalid);
  await assert.rejects(api.sendOffer('porton', ''), invalid);
  assert.equal(calls.length, 0);
});

test('la oferta SDP mayor a 64 KiB no se envía', async () => {
  const { api, calls } = harness(() => new Response('v=0\r\n'));
  assert.equal(MAX_SDP_BYTES, 65536);
  const grande = 'v=0\r\n' + 'ñ'.repeat(40000); // 80 000 bytes en UTF-8, 40 005 caracteres
  await assert.rejects(api.sendOffer('porton', grande), (e) => e.code === 'too_large');
  assert.equal(calls.length, 0);
});

test('sendOffer acepta 200 o 201 y exige que la respuesta sea SDP', async () => {
  for (const status of [200, 201]) {
    const { api } = harness(() => new Response('v=0\r\no=- 1 1 IN IP4 0.0.0.0\r\n', { status }));
    assert.match(await api.sendOffer('porton', 'v=0\r\n'), /^v=0/);
  }
  const { api } = harness(() => new Response('<html>error</html>', { status: 200 }));
  await assert.rejects(api.sendOffer('porton', 'v=0\r\n'), (e) => e.code === 'bad_response');
});

test('los códigos HTTP se traducen a códigos de error', async () => {
  const casos = [[401, 'unauthorized'], [403, 'unauthorized'], [404, 'not_found'], [409, 'conflict'], [413, 'too_large'], [422, 'unprocessable'], [500, 'server'], [502, 'server']];
  for (const [status, code] of casos) {
    const { api } = harness(() => json({ detail: 'x' }, status));
    await assert.rejects(api.setMode('home'), (e) => e instanceof ApiError && e.code === code && e.status === status, `${status}`);
  }
});

test('red caída, tiempo agotado y JSON roto', async () => {
  const caida = harness(() => { throw new TypeError('fetch failed'); });
  await assert.rejects(caida.api.getState(), (e) => e.code === 'network');
  const lenta = harness((url, init) => new Promise((_, reject) => {
    // AbortSignal.timeout no mantiene vivo el bucle de eventos de Node: este temporizador sí.
    const vivo = setTimeout(() => {}, 5000);
    init.signal.addEventListener('abort', () => { clearTimeout(vivo); reject(init.signal.reason); });
  }));
  await assert.rejects(lenta.api.getState(), (e) => e.code === 'timeout');
  const rota = harness(() => new Response('<html>', { status: 200 }));
  await assert.rejects(rota.api.getState(), (e) => e.code === 'bad_response');
});

test('respuesta 2xx sin cuerpo en relé y frase devuelve null', async () => {
  const { api } = harness(() => new Response(null, { status: 200 }));
  assert.equal(await api.setRelay('sirena', null), null);
  assert.equal(await api.sayPhrase('paquete', 'porton'), null);
});

test('acquireFloor y releaseFloor devuelven el piso normalizado', async () => {
  const { api } = harness(() => json({ ...FLOOR, camera: '../x' }));
  assert.deepEqual(await api.acquireFloor('porton', 300), { ...FLOOR, camera: null });
  assert.deepEqual(await api.releaseFloor(9), { ...FLOOR, camera: null });
});

test('releaseFloor con keepalive: fetch keepalive y sin señal de aborto', async () => {
  const { api, calls } = harness(() => json(FLOOR));
  await api.releaseFloor(4, { keepalive: true });
  assert.equal(calls[0].init.keepalive, true);
  assert.equal(calls[0].init.signal, undefined);
  assert.equal(header(calls[0].init, 'X-Sentinel-CSRF'), CSRF);
});

test('messageFor da un texto en español por código, sin filtrar detalles', () => {
  const codigos = ['invalid', 'csrf', 'network', 'timeout', 'unauthorized', 'not_found', 'conflict', 'unprocessable', 'too_large', 'server', 'bad_response'];
  const textos = codigos.map((c) => messageFor(new ApiError(c, 0)));
  for (const t of textos) assert.ok(typeof t === 'string' && t.length > 10);
  assert.equal(new Set(textos).size, codigos.length);
  assert.equal(messageFor(new Error('ECONNREFUSED 10.0.0.1')), 'Ocurrió un error inesperado.');
});
```

**Verificación:**

```bash
extraer web/tests/api.test.js
bash $S/verificar.sh web 2 --rojo 'echo "50eb824eea114d5540ea127c8da4da564232897e3fd3e49b1b211acd233c27d4  web/tests/api.test.js" | sha256sum -c - && cd web && node --test tests/api.test.js'
# … implementar web/js/api.js …
bash $S/verificar.sh web 2 'echo "50eb824eea114d5540ea127c8da4da564232897e3fd3e49b1b211acd233c27d4  web/tests/api.test.js" | sha256sum -c - && cd web && node --test tests/state.test.js tests/api.test.js'
```

Salida esperada en verde: `# pass 22`, `# fail 0`, `# cancelled 0`.

**Criterios de aceptación:** los 13 tests de `api.test.js` pasan; ninguna URL lleva esquema ni host; sin cookie CSRF
no sale ninguna mutación; el cliente nunca elige host.

Commit: `git commit --only -- web/tests/api.test.js web/js/api.js`.

## Tarea 3 — Vista en vivo sin navegador: SDP, micrófono/piso y mantener-para-hablar

**Archivos:** `web/tests/sdp.test.js`, `web/tests/ptt.test.js`, `web/tests/mic.test.js` (extraídos);
`web/js/sdp.js`, `web/js/ptt.js`, `web/js/mic.js` (nuevos). `mic.js` importa `ApiError` y `messageFor` de
`./api.js`; `sdp.js` y `ptt.js` no importan nada.

### `web/js/sdp.js`

```js
export function waitForIce(pc, { timeoutMs = 3000, setTimer = setTimeout, clearTimer = clearTimeout } = {}); // Promise<'complete' | 'timeout'>
export async function connect({ pc, api, camera, iceTimeoutMs = 3000, setTimer, clearTimer });               // Promise<{ audioSender }>
```

- `waitForIce`: resuelve `'complete'` de inmediato si `pc.iceGatheringState === 'complete'`; si no, escucha
  `icegatheringstatechange` y arma el temporizador. Al resolver quita el listener y limpia el temporizador.
- `connect`, en este orden exacto: `pc.addTransceiver('video', { direction: 'recvonly' })` →
  `pc.addTransceiver('audio', { direction: 'sendrecv' })` → `createOffer()` → `setLocalDescription(offer)` →
  `waitForIce` → `api.sendOffer(camera, pc.localDescription.sdp)` (**la descripción local final, con candidatos**) →
  `pc.setRemoteDescription({ type: 'answer', sdp })`. Devuelve `{ audioSender }` = el `sender` del transceptor de audio.
- Si el tiempo se agota y la descripción local no tiene ningún `a=candidate:` → lanza un `Error` cuyo mensaje
  empieza por `ice` y **no llama a la red**. Si se agota pero hay candidatos, continúa.
- Los errores de `api.sendOffer` se propagan sin envolver.

### `web/js/ptt.js`

```js
export function bindHoldToTalk(el, { onStart, onStop }); // devuelve unbind()
```

- `pointerdown` con `button === 0` y puntero primario (`isPrimary !== false`): `el.setPointerCapture?.(pointerId)` y
  `onStart`. `pointerup`, `pointercancel`, `lostpointercapture` y `blur`: `onStop`.
- `keydown` de la barra espaciadora (`key === ' '` o `code === 'Space'`): `preventDefault()` siempre y `onStart`
  solo si `!repeat`. `keyup` de espacio: `preventDefault()` y `onStop`. Otras teclas: nada.
- `contextmenu`: `preventDefault()` (el toque largo en móvil no abre el menú).
- Nunca dos `onStart` ni dos `onStop` seguidos. `unbind()` quita todos los listeners y, si estaba activo, llama a
  `onStop`.

### `web/js/mic.js`

```js
export const AUDIO_CONSTRAINTS; // congelado: { audio: { echoCancellation: true, noiseSuppression: true, autoGainControl: true }, video: false }
export function micErrorMessage(err);
export function createMic({ api, camera, sender, getUserMedia, onChange = () => {},
                            now = Date.now, setTimer = setTimeout, clearTimer = clearTimeout,
                            ttlS = 300, renewMarginMs = 30000 });
// → { state (getter), startTalking(), stopTalking(), setMode(mode), handBack(), hangUp(), pageHide(), syncFloor(floor) }
```

`state` es una copia congelada:
`{ mode: 'ptt'|'open', talking, transmitting, hasFloor, generation, busy, closed, error, notice }`
(inicial: `ptt`, todo `false`/`null`). `transmitting` = hay pista y `track.enabled`. `onChange(state)` se llama en
cada cambio real, nunca cuando nada cambió.

**Invariante que no se rompe en ningún instante:** `track.enabled === (talking && hasFloor && !closed)`.
La pista recién obtenida se pone `enabled = false` **antes** de cualquier `await`.

- `startTalking()`: si `closed`, no hace nada. Marca `talking`, limpia `error`/`notice`, `busy = true`. Luego, en una
  única promesa compartida (dos llamadas simultáneas no duplican peticiones): **primero el micrófono**
  (`getUserMedia(AUDIO_CONSTRAINTS)`, primera pista de audio, `enabled = false`, `sender.replaceTrack(track)`),
  **después el piso** (`api.acquireFloor(camera, ttlS)`). El orden importa: no se corta al bot mientras el usuario
  todavía mira el aviso de permiso. Con el piso: `hasFloor = true`, guarda `generation`, programa la renovación.
  Si falla: `talking = false`, `error = micErrorMessage(e)`, pista apagada. Si ya había pista y piso, solo aplica la
  invariante (no vuelve a pedir nada).
- `stopTalking()`: `talking = false` y pista apagada **en síncrono**. Conserva pista y piso (entre frases el bot no
  debe volver a hablar).
- `setMode('ptt'|'open')`: cambia el modo y deja de transmitir; no suelta el piso. Otro valor → `TypeError`.
- `handBack()` («🤖 Devolver al Bot»): en síncrono apaga y **cierra** la pista (`track.stop()`), `replaceTrack(null)`,
  cancela la renovación, y si tenía piso llama `api.releaseFloor(generation)`. Un 409 (`ApiError` `conflict`) no es
  error: el piso ya no era nuestro. Otro fallo deja `notice` con un texto que contiene «caducará». Después se puede
  volver a hablar (pide pista y piso nuevos).
- `hangUp()` («🔴 Colgar»): igual que `handBack()` y deja `closed = true`.
- `pageHide()`: lo mismo en síncrono, y `api.releaseFloor(generation, { keepalive: true })` **invocado dentro de la
  misma llamada** (sin `await` previo ni microtarea), con el rechazo capturado.
- Carreras con `handBack`/`hangUp`/`pageHide` durante un `startTalking` en curso (usar un contador de época): la pista
  que llegue tarde se cierra sin engancharse; el piso que llegue tarde se libera con su generación.
- Renovación: temporizador a `max(5000, expires_at − now() − renewMarginMs)` ms. Al disparar, si aún hay piso,
  vuelve a llamar a `acquireFloor`, adopta la generación nueva y reprograma. Si falla: se pierde el piso.
- `syncFloor(floor)` (lo llama el sondeo de `/pwa/state`): solo actúa si `hasFloor`. Ignora lecturas viejas
  (`floor.generation < generation`) y la propia (`generation` igual y `holder === 'owner'`). En cualquier otro caso
  **se perdió el piso**: `hasFloor = false`, `generation = null`, `talking = false`, pista apagada pero no cerrada,
  renovación cancelada, `notice` con un texto que contiene «Perdiste», y **no** se llama a `release`.
- Evento `ended` de la pista (se desconectó el micrófono): se olvida la pista y `talking = false`.
- `micErrorMessage`: `NotAllowedError` → texto con «permiso»; `NotFoundError` → «No se encontró…»;
  `NotReadableError` → «…otra aplicación»; `SecurityError` → «…HTTPS»; `ApiError` → `messageFor(err)`; resto →
  texto genérico distinto de los anteriores.

<!-- archivo: web/tests/sdp.test.js -->
```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { connect, waitForIce } from '../js/sdp.js';

const OFFER = 'v=0\r\nm=video 9 UDP/TLS/RTP/SAVPF 96\r\na=recvonly\r\nm=audio 9 UDP/TLS/RTP/SAVPF 111\r\na=sendrecv\r\n';
const CAND = 'a=candidate:1 1 udp 2122260223 100.64.0.2 50000 typ host\r\n';

class FakePc extends EventTarget {
  constructor({ gatherAfterMs = 0, candidates = true } = {}) {
    super();
    this.iceGatheringState = 'new';
    this.localDescription = null;
    this.remoteDescription = null;
    this.transceivers = [];
    this.log = [];
    this.gatherAfterMs = gatherAfterMs;
    this.candidates = candidates;
  }
  addTransceiver(kind, init) {
    const t = { kind, direction: init?.direction, sender: { kind, replaceTrack: async () => {} } };
    this.transceivers.push(t);
    this.log.push(`addTransceiver:${kind}:${init?.direction}`);
    return t;
  }
  async createOffer() {
    this.log.push('createOffer');
    return { type: 'offer', sdp: OFFER };
  }
  async setLocalDescription(desc) {
    this.log.push('setLocalDescription');
    this.localDescription = { type: 'offer', sdp: (desc ?? { sdp: OFFER }).sdp };
    this.iceGatheringState = 'gathering';
    if (this.gatherAfterMs === null) return; // nunca termina
    setTimeout(() => {
      if (this.candidates) this.localDescription = { type: 'offer', sdp: OFFER + CAND };
      this.iceGatheringState = 'complete';
      this.dispatchEvent(new Event('icegatheringstatechange'));
    }, this.gatherAfterMs);
  }
  async setRemoteDescription(desc) {
    this.log.push('setRemoteDescription');
    this.remoteDescription = desc;
  }
}

function fakeApi(answer = 'v=0\r\nanswer\r\n') {
  const calls = [];
  return { calls, sendOffer: async (camera, sdp) => { calls.push({ camera, sdp }); return answer; } };
}

test('waitForIce resuelve complete si ya terminó o cuando llega el evento', async () => {
  const pc = new FakePc();
  pc.iceGatheringState = 'complete';
  assert.equal(await waitForIce(pc, { timeoutMs: 1000 }), 'complete');
  const pc2 = new FakePc({ gatherAfterMs: 5 });
  await pc2.setLocalDescription();
  assert.equal(await waitForIce(pc2, { timeoutMs: 1000 }), 'complete');
});

test('waitForIce resuelve timeout con el temporizador inyectado y limpia el listener', async () => {
  const pc = new FakePc({ gatherAfterMs: null });
  await pc.setLocalDescription();
  let fire;
  const removed = [];
  const original = pc.removeEventListener.bind(pc);
  pc.removeEventListener = (type, fn) => { removed.push(type); original(type, fn); };
  const p = waitForIce(pc, { timeoutMs: 3000, setTimer: (fn, ms) => { assert.equal(ms, 3000); fire = fn; return 1; }, clearTimer: () => {} });
  fire();
  assert.equal(await p, 'timeout');
  assert.deepEqual(removed, ['icegatheringstatechange']);
});

test('connect: video recvonly + audio sendrecv, espera ICE completo y manda la oferta CON candidatos', async () => {
  const pc = new FakePc({ gatherAfterMs: 5 });
  const api = fakeApi();
  const out = await connect({ pc, api, camera: 'porton', iceTimeoutMs: 1000 });
  assert.deepEqual(pc.log, [
    'addTransceiver:video:recvonly',
    'addTransceiver:audio:sendrecv',
    'createOffer',
    'setLocalDescription',
    'setRemoteDescription',
  ]);
  assert.equal(api.calls.length, 1);
  assert.equal(api.calls[0].camera, 'porton');
  assert.ok(api.calls[0].sdp.includes('a=candidate:'), 'la oferta enviada es la localDescription final, no la de createOffer');
  assert.deepEqual(pc.remoteDescription, { type: 'answer', sdp: 'v=0\r\nanswer\r\n' });
  assert.equal(out.audioSender, pc.transceivers[1].sender);
});

test('connect: si ICE no termina a tiempo pero hay candidatos, sigue', async () => {
  const pc = new FakePc({ gatherAfterMs: null });
  const original = pc.setLocalDescription.bind(pc);
  pc.setLocalDescription = async (d) => { await original(d); pc.localDescription = { type: 'offer', sdp: OFFER + CAND }; };
  const api = fakeApi();
  await connect({ pc, api, camera: 'porton', iceTimeoutMs: 10 });
  assert.equal(api.calls.length, 1);
});

test('connect: sin ningún candidato tras el tiempo límite falla y no llama a la red', async () => {
  const pc = new FakePc({ gatherAfterMs: null });
  const api = fakeApi();
  await assert.rejects(connect({ pc, api, camera: 'porton', iceTimeoutMs: 10 }), /ice/);
  assert.equal(api.calls.length, 0);
  assert.equal(pc.remoteDescription, null);
});

test('connect: un error de la API se propaga tal cual y no se fija la respuesta', async () => {
  const pc = new FakePc({ gatherAfterMs: 1 });
  const boom = new Error('conflict');
  const api = { sendOffer: async () => { throw boom; } };
  await assert.rejects(connect({ pc, api, camera: 'porton', iceTimeoutMs: 1000 }), (e) => e === boom);
  assert.equal(pc.remoteDescription, null);
});
```

<!-- archivo: web/tests/ptt.test.js -->
```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { bindHoldToTalk } from '../js/ptt.js';

function setup() {
  const el = new EventTarget();
  el.captured = [];
  el.setPointerCapture = (id) => el.captured.push(id);
  const log = [];
  const unbind = bindHoldToTalk(el, { onStart: () => log.push('start'), onStop: () => log.push('stop') });
  const fire = (type, props = {}) => {
    const ev = Object.assign(new Event(type, { cancelable: true }), props);
    el.dispatchEvent(ev);
    return ev;
  };
  return { el, log, fire, unbind };
}

test('puntero: presionar empieza, soltar termina, con captura del puntero', () => {
  const { el, log, fire } = setup();
  fire('pointerdown', { pointerId: 7, button: 0, isPrimary: true });
  assert.deepEqual(log, ['start']);
  assert.deepEqual(el.captured, [7]);
  fire('pointerup', { pointerId: 7 });
  assert.deepEqual(log, ['start', 'stop']);
});

test('puntero: botón secundario o puntero no primario no activan', () => {
  const { log, fire } = setup();
  fire('pointerdown', { pointerId: 1, button: 2, isPrimary: true });
  fire('pointerdown', { pointerId: 2, button: 0, isPrimary: false });
  assert.deepEqual(log, []);
});

test('pointercancel, lostpointercapture y blur sueltan; nunca hay stop doble', () => {
  for (const tipo of ['pointercancel', 'lostpointercapture', 'blur']) {
    const { log, fire } = setup();
    fire('pointerdown', { pointerId: 1, button: 0, isPrimary: true });
    fire(tipo);
    fire('pointerup', { pointerId: 1 });
    fire('blur');
    assert.deepEqual(log, ['start', 'stop'], tipo);
  }
});

test('teclado: espacio mantiene, la repetición no reinicia y soltar termina', () => {
  const { log, fire } = setup();
  const down = fire('keydown', { key: ' ', code: 'Space', repeat: false });
  assert.equal(down.defaultPrevented, true, 'evita el scroll y el click nativo del botón');
  fire('keydown', { key: ' ', code: 'Space', repeat: true });
  fire('keydown', { key: ' ', code: 'Space', repeat: true });
  assert.deepEqual(log, ['start']);
  const up = fire('keyup', { key: ' ', code: 'Space' });
  assert.equal(up.defaultPrevented, true);
  assert.deepEqual(log, ['start', 'stop']);
});

test('teclado: otras teclas no hacen nada', () => {
  const { log, fire } = setup();
  const ev = fire('keydown', { key: 'a', code: 'KeyA', repeat: false });
  fire('keyup', { key: 'a', code: 'KeyA' });
  assert.equal(ev.defaultPrevented, false);
  assert.deepEqual(log, []);
});

test('el menú contextual del toque largo se anula y unbind quita todo', () => {
  const { log, fire, unbind } = setup();
  assert.equal(fire('contextmenu').defaultPrevented, true);
  fire('pointerdown', { pointerId: 1, button: 0, isPrimary: true });
  unbind();
  assert.deepEqual(log, ['start', 'stop'], 'unbind suelta si estaba presionado');
  fire('pointerdown', { pointerId: 1, button: 0, isPrimary: true });
  fire('keydown', { key: ' ', code: 'Space', repeat: false });
  assert.deepEqual(log, ['start', 'stop']);
});
```

<!-- archivo: web/tests/mic.test.js -->
```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { AUDIO_CONSTRAINTS, createMic, micErrorMessage } from '../js/mic.js';
import { ApiError } from '../js/api.js';

const T0 = Date.parse('2026-11-22T03:00:00Z');
const iso = (ms) => new Date(ms).toISOString();

function deferred() {
  let resolve, reject;
  const promise = new Promise((res, rej) => { resolve = res; reject = rej; });
  return { promise, resolve, reject };
}

function fakeTrack() {
  const t = new EventTarget();
  t.enabled = true; // como lo entrega getUserMedia: el controlador debe apagarla
  t.stopped = false;
  t.stop = () => { t.stopped = true; };
  return t;
}

function harness(overrides = {}) {
  const h = {
    now: T0,
    generation: 10,
    tracks: [],
    gumCalls: [],
    replaced: [],
    acquire: [],
    release: [],
    timers: [],
    changes: [],
  };
  h.getUserMedia = overrides.getUserMedia ?? (async (constraints) => {
    h.gumCalls.push(constraints);
    const track = fakeTrack();
    h.tracks.push(track);
    return { getAudioTracks: () => [track] };
  });
  h.api = {
    acquireFloor: overrides.acquireFloor ?? (async (camera, ttlS) => {
      h.acquire.push({ camera, ttlS });
      h.generation += 1;
      return { holder: 'owner', generation: h.generation, camera, expires_at: iso(h.now + ttlS * 1000) };
    }),
    releaseFloor: overrides.releaseFloor ?? (async (generation, opts) => {
      h.release.push({ generation, opts });
      return { holder: 'idle', generation: generation + 1, camera: null, expires_at: null };
    }),
  };
  h.sender = { replaceTrack: async (t) => { h.replaced.push(t); } };
  h.mic = createMic({
    api: h.api,
    camera: 'porton',
    sender: h.sender,
    getUserMedia: h.getUserMedia,
    onChange: (s) => h.changes.push(s),
    now: () => h.now,
    setTimer: (fn, ms) => { const t = { fn, ms, cleared: false }; h.timers.push(t); return t; },
    clearTimer: (t) => { if (t) t.cleared = true; },
    ttlS: 300,
    renewMarginMs: 30000,
  });
  h.liveTimers = () => h.timers.filter((t) => !t.cleared);
  /** Dispara un temporizador como lo haría el reloj: deja de estar pendiente y corre su función. */
  h.fire = (t) => { t.cleared = true; return t.fn(); };
  return h;
}

/** Invariante central: la pista solo transmite con piso owner Y con el usuario pidiendo hablar. */
function assertInvariant(h) {
  const s = h.mic.state;
  for (const t of h.tracks) {
    if (t.enabled) assert.ok(s.hasFloor && s.talking && !t.stopped, 'pista habilitada sin piso o sin pedir hablar');
  }
  assert.equal(s.transmitting, h.tracks.some((t) => t.enabled && !t.stopped));
}

test('restricciones de audio exactas', () => {
  assert.deepEqual(AUDIO_CONSTRAINTS, {
    audio: { echoCancellation: true, noiseSuppression: true, autoGainControl: true },
    video: false,
  });
  assert.ok(Object.isFrozen(AUDIO_CONSTRAINTS));
});

test('estado inicial: sin pista, sin piso, modo mantener para hablar', () => {
  const h = harness();
  assert.deepEqual(h.mic.state, {
    mode: 'ptt', talking: false, transmitting: false, hasFloor: false,
    generation: null, busy: false, closed: false, error: null, notice: null,
  });
  assert.equal(h.gumCalls.length, 0, 'no se pide el micrófono hasta que el usuario quiere hablar');
});

test('startTalking: pide micrófono, lo deja apagado, adquiere piso owner y recién ahí habilita', async () => {
  const gum = deferred();
  const acq = deferred();
  const h = harness({ getUserMedia: () => gum.promise, acquireFloor: () => acq.promise });
  const p = h.mic.startTalking();
  assert.equal(h.mic.state.busy, true);
  const track = fakeTrack();
  h.tracks.push(track);
  gum.resolve({ getAudioTracks: () => [track] });
  await new Promise((r) => setImmediate(r));
  assert.equal(track.enabled, false, 'la pista queda deshabilitada mientras no hay piso');
  assert.deepEqual(h.replaced, [track]);
  assertInvariant(h);
  acq.resolve({ holder: 'owner', generation: 42, camera: 'porton', expires_at: iso(T0 + 300000) });
  await p;
  assert.equal(track.enabled, true);
  assert.equal(h.mic.state.hasFloor, true);
  assert.equal(h.mic.state.generation, 42);
  assert.equal(h.mic.state.transmitting, true);
  assert.equal(h.mic.state.busy, false);
  assertInvariant(h);
});

test('usa las restricciones y los parámetros del piso', async () => {
  const h = harness();
  await h.mic.startTalking();
  assert.deepEqual(h.gumCalls, [AUDIO_CONSTRAINTS]);
  assert.deepEqual(h.acquire, [{ camera: 'porton', ttlS: 300 }]);
});

test('stopTalking apaga la pista al instante y conserva piso y pista', async () => {
  const h = harness();
  await h.mic.startTalking();
  h.mic.stopTalking();
  assert.equal(h.tracks[0].enabled, false);
  assert.equal(h.tracks[0].stopped, false);
  assert.equal(h.mic.state.hasFloor, true);
  assert.equal(h.release.length, 0);
  assertInvariant(h);
  await h.mic.startTalking();
  assert.equal(h.tracks.length, 1, 'no vuelve a pedir el micrófono');
  assert.equal(h.acquire.length, 1, 'no vuelve a pedir el piso');
  assert.equal(h.tracks[0].enabled, true);
  assertInvariant(h);
});

test('carrera: soltar antes de que llegue el piso deja la pista apagada', async () => {
  const acq = deferred();
  const h = harness({ acquireFloor: () => acq.promise });
  const p = h.mic.startTalking();
  await new Promise((r) => setImmediate(r));
  h.mic.stopTalking();
  acq.resolve({ holder: 'owner', generation: 5, camera: 'porton', expires_at: iso(T0 + 300000) });
  await p;
  assert.equal(h.tracks[0].enabled, false);
  assert.equal(h.mic.state.hasFloor, true);
  assert.equal(h.mic.state.talking, false);
  assertInvariant(h);
});

test('dos startTalking simultáneos comparten una sola petición de micrófono y de piso', async () => {
  const h = harness();
  await Promise.all([h.mic.startTalking(), h.mic.startTalking()]);
  assert.equal(h.gumCalls.length, 1);
  assert.equal(h.acquire.length, 1);
  assertInvariant(h);
});

test('permiso denegado: error en texto, sin piso y sin pista', async () => {
  const err = Object.assign(new Error('denied'), { name: 'NotAllowedError' });
  const h = harness({ getUserMedia: async () => { throw err; } });
  await h.mic.startTalking();
  assert.equal(h.mic.state.error, micErrorMessage(err));
  assert.equal(h.mic.state.talking, false);
  assert.equal(h.mic.state.hasFloor, false);
  assert.equal(h.acquire.length, 0, 'no se corta al bot si no hay micrófono');
  assertInvariant(h);
});

test('micErrorMessage distingue los errores de getUserMedia', () => {
  const m = (name) => micErrorMessage(Object.assign(new Error('x'), { name }));
  assert.match(m('NotAllowedError'), /permiso/i);
  assert.match(m('NotFoundError'), /no se encontró/i);
  assert.match(m('NotReadableError'), /otra aplicación/i);
  assert.match(m('SecurityError'), /HTTPS/);
  assert.match(micErrorMessage(new ApiError('network')), /conexión/i);
  assert.equal(new Set(['NotAllowedError', 'NotFoundError', 'NotReadableError', 'SecurityError', 'Otro'].map(m)).size, 5);
});

test('fallo al adquirir el piso: pista apagada, error visible, se puede reintentar', async () => {
  let falla = true;
  const h = harness();
  const real = h.api.acquireFloor;
  h.api.acquireFloor = async (...a) => { if (falla) throw new ApiError('network'); return real(...a); };
  await h.mic.startTalking();
  assert.ok(h.mic.state.error);
  assert.equal(h.mic.state.talking, false);
  assert.equal(h.tracks[0].enabled, false);
  assertInvariant(h);
  falla = false;
  await h.mic.startTalking();
  assert.equal(h.mic.state.error, null);
  assert.equal(h.tracks[0].enabled, true);
  assertInvariant(h);
});

test('handBack (Devolver al Bot): apaga y cierra la pista, la quita del emisor y libera con la generación', async () => {
  const h = harness();
  await h.mic.startTalking();
  const gen = h.mic.state.generation;
  await h.mic.handBack();
  const t = h.tracks[0];
  assert.equal(t.enabled, false);
  assert.equal(t.stopped, true);
  assert.equal(h.replaced.at(-1), null);
  assert.equal(h.release.length, 1);
  assert.equal(h.release[0].generation, gen);
  assert.equal(h.mic.state.hasFloor, false);
  assert.equal(h.mic.state.generation, null);
  assert.equal(h.mic.state.closed, false);
  assert.equal(h.liveTimers().length, 0, 'no queda renovación programada');
  assertInvariant(h);
  // se puede volver a tomar el micrófono
  await h.mic.startTalking();
  assert.equal(h.tracks.length, 2);
  assert.equal(h.tracks[1].enabled, true);
  assertInvariant(h);
});

test('handBack sin piso no llama a release', async () => {
  const h = harness();
  await h.mic.handBack();
  assert.equal(h.release.length, 0);
});

test('handBack con 409 (generación vieja) no es error; otro fallo deja aviso', async () => {
  const h = harness({ releaseFloor: async () => { throw new ApiError('conflict', 409); } });
  await h.mic.startTalking();
  await h.mic.handBack();
  assert.equal(h.mic.state.error, null);
  assert.equal(h.mic.state.notice, null);
  const h2 = harness({ releaseFloor: async () => { throw new ApiError('network'); } });
  await h2.mic.startTalking();
  await h2.mic.handBack();
  assert.match(h2.mic.state.notice, /caduc/i);
  assert.equal(h2.mic.state.hasFloor, false);
  assert.equal(h2.tracks[0].stopped, true);
});

test('hangUp (Colgar): como handBack y además deja el controlador cerrado', async () => {
  const h = harness();
  await h.mic.startTalking();
  const gen = h.mic.state.generation;
  await h.mic.hangUp();
  assert.equal(h.tracks[0].stopped, true);
  assert.deepEqual(h.release.map((r) => r.generation), [gen]);
  assert.equal(h.mic.state.closed, true);
  await h.mic.startTalking();
  assert.equal(h.tracks.length, 1, 'cerrado: ya no pide micrófono');
  assert.equal(h.acquire.length, 1);
  assertInvariant(h);
});

test('carrera: handBack mientras se espera el micrófono cierra la pista recién llegada y no pide piso', async () => {
  const gum = deferred();
  const h = harness({ getUserMedia: () => gum.promise });
  const p = h.mic.startTalking();
  const back = h.mic.handBack();
  const track = fakeTrack();
  h.tracks.push(track);
  gum.resolve({ getAudioTracks: () => [track] });
  await Promise.all([p, back]);
  assert.equal(track.stopped, true);
  assert.equal(track.enabled, false);
  assert.equal(h.acquire.length, 0);
  assert.equal(h.mic.state.hasFloor, false);
  assertInvariant(h);
});

test('carrera: handBack mientras se espera el piso libera la generación recién concedida', async () => {
  const acq = deferred();
  const h = harness({ acquireFloor: () => acq.promise });
  const p = h.mic.startTalking();
  await new Promise((r) => setImmediate(r));
  const back = h.mic.handBack();
  acq.resolve({ holder: 'owner', generation: 77, camera: 'porton', expires_at: iso(T0 + 300000) });
  await Promise.all([p, back]);
  assert.deepEqual(h.release.map((r) => r.generation), [77]);
  assert.equal(h.mic.state.hasFloor, false);
  assert.equal(h.tracks[0].stopped, true);
  assertInvariant(h);
});

test('pageHide: corta en síncrono y libera con keepalive', async () => {
  const h = harness();
  await h.mic.startTalking();
  const gen = h.mic.state.generation;
  h.mic.pageHide();
  // sin await: todo lo importante ocurrió ya
  assert.equal(h.tracks[0].enabled, false);
  assert.equal(h.tracks[0].stopped, true);
  assert.deepEqual(h.release, [{ generation: gen, opts: { keepalive: true } }]);
  assert.equal(h.mic.state.hasFloor, false);
  assertInvariant(h);
});

test('pageHide sin piso no llama a la red y un fallo del keepalive no revienta', async () => {
  const h = harness();
  h.mic.pageHide();
  assert.equal(h.release.length, 0);
  const h2 = harness({ releaseFloor: async () => { throw new ApiError('network'); } });
  await h2.mic.startTalking();
  h2.mic.pageHide();
  await new Promise((r) => setImmediate(r)); // no debe haber rechazo sin capturar
});

test('renovación: se programa antes del vencimiento y actualiza la generación', async () => {
  const h = harness();
  await h.mic.startTalking();
  const [timer] = h.liveTimers();
  assert.equal(timer.ms, 270000, 'ttl 300 s menos margen de 30 s');
  const antes = h.mic.state.generation;
  h.now += 270000;
  await h.fire(timer);
  assert.equal(h.acquire.length, 2);
  assert.equal(h.mic.state.generation, antes + 1);
  assert.equal(h.mic.state.hasFloor, true);
  assert.equal(h.liveTimers().length, 1, 'queda programada la siguiente');
  assert.equal(h.tracks[0].enabled, true);
  assertInvariant(h);
});

test('renovación fallida: se pierde el piso y la pista se apaga', async () => {
  const h = harness();
  await h.mic.startTalking();
  const [timer] = h.liveTimers();
  h.api.acquireFloor = async () => { throw new ApiError('network'); };
  await h.fire(timer);
  assert.equal(h.mic.state.hasFloor, false);
  assert.equal(h.mic.state.talking, false);
  assert.equal(h.tracks[0].enabled, false);
  assert.match(h.mic.state.notice, /perdi/i);
  assertInvariant(h);
});

test('syncFloor: otro tomó el piso (generación mayor) → se pierde y se apaga', async () => {
  const h = harness();
  await h.mic.startTalking();
  const gen = h.mic.state.generation;
  h.mic.syncFloor({ holder: 'bot', generation: gen + 1, camera: 'porton', expires_at: null });
  assert.equal(h.mic.state.hasFloor, false);
  assert.equal(h.mic.state.talking, false);
  assert.equal(h.tracks[0].enabled, false);
  assert.equal(h.tracks[0].stopped, false, 'la pista sigue lista para volver a hablar');
  assert.match(h.mic.state.notice, /perdi/i);
  assert.equal(h.liveTimers().length, 0);
  assert.equal(h.release.length, 0, 'no se libera un piso que ya no es nuestro');
  assertInvariant(h);
});

test('syncFloor: otro owner con generación mayor también nos quita el piso', async () => {
  const h = harness();
  await h.mic.startTalking();
  h.mic.syncFloor({ holder: 'owner', generation: h.mic.state.generation + 3, camera: 'patio', expires_at: null });
  assert.equal(h.mic.state.hasFloor, false);
  assertInvariant(h);
});

test('syncFloor: misma generación con holder idle (venció) → se pierde', async () => {
  const h = harness();
  await h.mic.startTalking();
  h.mic.syncFloor({ holder: 'idle', generation: h.mic.state.generation, camera: null, expires_at: null });
  assert.equal(h.mic.state.hasFloor, false);
  assertInvariant(h);
});

test('syncFloor: una lectura vieja (generación menor) o la nuestra no cambia nada', async () => {
  const h = harness();
  await h.mic.startTalking();
  const gen = h.mic.state.generation;
  const n = h.changes.length;
  h.mic.syncFloor({ holder: 'bot', generation: gen - 1, camera: 'porton', expires_at: null });
  h.mic.syncFloor({ holder: 'owner', generation: gen, camera: 'porton', expires_at: iso(T0 + 1) });
  assert.equal(h.mic.state.hasFloor, true);
  assert.equal(h.tracks[0].enabled, true);
  assert.equal(h.changes.length, n, 'sin cambios no se notifica');
  assertInvariant(h);
});

test('syncFloor sin piso propio no hace nada', () => {
  const h = harness();
  h.mic.syncFloor({ holder: 'bot', generation: 3, camera: 'porton', expires_at: null });
  assert.equal(h.changes.length, 0);
});

test('setMode cambia entre ptt y open, deja de transmitir y rechaza otros valores', async () => {
  const h = harness();
  await h.mic.startTalking();
  h.mic.setMode('open');
  assert.equal(h.mic.state.mode, 'open');
  assert.equal(h.mic.state.talking, false);
  assert.equal(h.tracks[0].enabled, false);
  assert.equal(h.mic.state.hasFloor, true, 'cambiar de modo no suelta el piso');
  assert.throws(() => h.mic.setMode('siempre'), TypeError);
  assertInvariant(h);
});

test('si el dispositivo termina la pista (ended) se limpia el estado', async () => {
  const h = harness();
  await h.mic.startTalking();
  h.tracks[0].stopped = true;
  h.tracks[0].enabled = false;
  h.tracks[0].dispatchEvent(new Event('ended'));
  assert.equal(h.mic.state.talking, false);
  assert.equal(h.mic.state.transmitting, false);
  await h.mic.startTalking();
  assert.equal(h.tracks.length, 2, 'pide una pista nueva');
  assertInvariant(h);
});

test('onChange recibe una copia inmutable del estado en cada cambio', async () => {
  const h = harness();
  await h.mic.startTalking();
  assert.ok(h.changes.length >= 2);
  assert.ok(Object.isFrozen(h.changes.at(-1)));
  assert.deepEqual(h.changes.at(-1), h.mic.state);
});
```

**Verificación:**

```bash
extraer web/tests/sdp.test.js && extraer web/tests/ptt.test.js && extraer web/tests/mic.test.js
bash $S/verificar.sh web 3 --rojo 'printf "%s\n" "8aaa94039389dc8219adaa95ea3eeda1bd022da5557f0223e9eedb895da02e10  web/tests/sdp.test.js" "d91c6978f06dcb547e0f3bfa5596d0f986bc21fcc642532908289f6c7cea4049  web/tests/ptt.test.js" "dcab1a5b8c21caf3d15741ce07fd87372c986696339865ebc9c95ccf3ea22854  web/tests/mic.test.js" | sha256sum -c - && cd web && node --test tests/sdp.test.js tests/ptt.test.js tests/mic.test.js'
# … implementar web/js/sdp.js, web/js/ptt.js, web/js/mic.js …
bash $S/verificar.sh web 3 'printf "%s\n" "8aaa94039389dc8219adaa95ea3eeda1bd022da5557f0223e9eedb895da02e10  web/tests/sdp.test.js" "d91c6978f06dcb547e0f3bfa5596d0f986bc21fcc642532908289f6c7cea4049  web/tests/ptt.test.js" "dcab1a5b8c21caf3d15741ce07fd87372c986696339865ebc9c95ccf3ea22854  web/tests/mic.test.js" | sha256sum -c - && cd web && node --test tests/state.test.js tests/api.test.js tests/sdp.test.js tests/ptt.test.js tests/mic.test.js'
```

Salida esperada en verde: `# pass 62`, `# fail 0`, `# cancelled 0`.

**Criterios de aceptación:** 6 + 6 + 28 tests nuevos en verde; ningún módulo toca `document`, `window` ni
`navigator` (todo llega inyectado); la invariante de la pista se cumple en cada paso de cada test.

Commit: `git commit --only -- web/tests/sdp.test.js web/tests/ptt.test.js web/tests/mic.test.js web/js/sdp.js web/js/ptt.js web/js/mic.js`.

## Tarea 4 — Service worker versionado que cachea solo el shell

**Archivos:** `web/tests/sw.test.js` (extraído), `web/sw.js` (nuevo, **script clásico**: sin `import`/`export` ni
`importScripts`, porque el test lo carga con `node:vm` y se registra sin `type: 'module'`).

Fragmento exacto del inicio de `web/sw.js` (el test lee estas dos constantes del texto fuente):

```js
const VERSION = 'v1';
const CACHE_PREFIX = 'sentinel-shell-';
const CACHE = CACHE_PREFIX + VERSION;
const SHELL = [
  '/index.html',
  '/live.html',
  '/manifest.webmanifest',
  '/css/app.css',
  '/icons/icon.svg',
  '/icons/icon-maskable.svg',
  '/js/state.js',
  '/js/api.js',
  '/js/mic.js',
  '/js/sdp.js',
  '/js/ptt.js',
  '/js/ui.js',
  '/js/app-index.js',
  '/js/app-live.js',
  '/js/register-sw.js'
];
```

Comportamiento (el SW usa de la petición únicamente `request.url`, `request.method` y `request.mode`):

- `install`: `caches.open(CACHE)` → `cache.addAll(SHELL)` → `self.skipWaiting()`, dentro de `event.waitUntil`.
- `activate`: borra toda caché cuyo nombre empiece por `CACHE_PREFIX` y no sea `CACHE`; luego `self.clients.claim()`.
- `fetch` — **no llama a `event.respondWith`** (el navegador va directo a la red) cuando: el método no es `GET`; el
  origen no es `self.location.origin`; la ruta es `/pwa` o empieza por `/pwa/` (guarda explícita
  `url.pathname.startsWith('/pwa/')`, antes de mirar la lista); o la ruta no es del shell.
- Navegación (`request.mode === 'navigate'`) a `/` o a `/live/<id válido>`: `fetch(request)` y, solo si la red
  falla, `caches.match('/index.html')` o `caches.match('/live.html')`. **Una navegación nunca se escribe en caché**
  (su URL puede traer `?t=<token>`). Otras navegaciones no se interceptan.
- Recurso del shell (ruta exacta en `SHELL`, sin query string): primero red; si la respuesta es `ok`, se guarda una
  copia con la **ruta** como clave (`cache.put(url.pathname, copia)` dentro de `event.waitUntil`); si la red falla,
  se sirve la copia. Una respuesta no-`ok` se entrega tal cual y no se guarda.
- Subir `VERSION` en cada cambio del shell es la regla de despliegue (queda como comentario en el archivo).

<!-- archivo: web/tests/sw.test.js -->
```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import vm from 'node:vm';

const SRC = readFileSync(new URL('../sw.js', import.meta.url), 'utf8');
const ORIGIN = 'https://casa.example.ts.net';

/** Carga sw.js en un contexto aislado con dobles de caches/fetch. Sin red. */
function loadSw({ online = true, preexisting = [] } = {}) {
  const handlers = {};
  const stores = new Map(preexisting.map((n) => [n, new Map()]));
  const puts = [];
  const fetched = [];
  const state = { online, status: 200 };
  const urlOf = (r) => new URL(typeof r === 'string' ? r : r.url, ORIGIN).href;
  const cacheApi = (name) => ({
    async addAll(list) { for (const u of list) stores.get(name).set(urlOf(u), new Response(`precache ${u}`)); },
    async put(req, res) { puts.push(urlOf(req)); stores.get(name).set(urlOf(req), res); },
    async match(req) { return stores.get(name).get(urlOf(req)); },
  });
  const caches = {
    async open(name) { if (!stores.has(name)) stores.set(name, new Map()); return cacheApi(name); },
    async keys() { return [...stores.keys()]; },
    async delete(name) { return stores.delete(name); },
    async match(req) {
      for (const s of stores.values()) { const hit = s.get(urlOf(req)); if (hit) return hit; }
      return undefined;
    },
  };
  const self = {
    location: new URL('/sw.js', ORIGIN),
    addEventListener: (type, fn) => { handlers[type] = fn; },
    skipWaiting: async () => {},
    clients: { claim: async () => {} },
  };
  const fetch = async (req) => {
    fetched.push(urlOf(req));
    if (!state.online) throw new TypeError('offline');
    return new Response(`red ${urlOf(req)}`, { status: state.status });
  };
  vm.runInNewContext(SRC, { self, caches, fetch, URL, Response, Request, Headers, Promise, console }, { filename: 'sw.js' });

  async function lifecycle(type) {
    const waits = [];
    handlers[type]({ waitUntil: (p) => waits.push(p) });
    await Promise.all(waits);
  }
  /** Devuelve la Response con que respondió el SW, o null si NO interceptó (el navegador va directo a la red). */
  async function request(path, { method = 'GET', mode = 'cors' } = {}) {
    let responded = null;
    const waits = [];
    const event = {
      request: { url: new URL(path, ORIGIN).href, method, mode, headers: new Headers() },
      respondWith: (p) => { responded = Promise.resolve(p); },
      waitUntil: (p) => waits.push(p),
    };
    handlers.fetch(event);
    const res = responded ? await responded : null;
    await Promise.all(waits);
    return res;
  }
  return { handlers, stores, puts, fetched, state, lifecycle, request };
}

const version = /const VERSION = '([^']+)';/.exec(SRC)?.[1];
const shell = JSON.parse(/const SHELL = (\[[^\]]*\]);/s.exec(SRC)?.[1].replaceAll("'", '"').replace(/,\s*\]/, ']') ?? 'null');

test('sw.js es un script clásico, versionado, con lista SHELL literal', () => {
  assert.match(version ?? '', /^v\d+$/, "const VERSION = 'vN';");
  assert.ok(Array.isArray(shell) && shell.length >= 8);
  assert.doesNotMatch(SRC, /^\s*(import|export)\s/m, 'sin import/export: se registra como script clásico');
  assert.doesNotMatch(SRC, /importScripts/);
  assert.match(SRC, /startsWith\('\/pwa\/'\)/, 'guarda explícita: /pwa/ se descarta antes de mirar la lista');
});

test('el shell solo tiene rutas propias y nunca /pwa/ ni medios', () => {
  for (const u of shell) {
    assert.match(u, /^\/[a-z0-9._/-]*$/, u);
    assert.ok(!u.startsWith('/pwa'), u);
    assert.ok(!u.startsWith('/live/'), u);
    assert.doesNotMatch(u, /\.(mp4|webm|m4s|ts|jpg|jpeg|png|mp3|wav|ogg)$/, u);
  }
  for (const necesario of ['/index.html', '/live.html', '/css/app.css', '/manifest.webmanifest', '/icons/icon.svg',
    '/js/state.js', '/js/api.js', '/js/mic.js', '/js/sdp.js', '/js/ptt.js', '/js/app-index.js', '/js/app-live.js', '/js/register-sw.js']) {
    assert.ok(shell.includes(necesario), `falta ${necesario} en SHELL`);
  }
  assert.equal(new Set(shell).size, shell.length);
});

test('install precachea exactamente SHELL en la caché versionada', async () => {
  const sw = loadSw();
  await sw.lifecycle('install');
  const name = `sentinel-shell-${version}`;
  assert.deepEqual([...sw.stores.keys()], [name]);
  assert.deepEqual([...sw.stores.get(name).keys()].sort(), shell.map((u) => ORIGIN + u).sort());
});

test('activate borra las cachés de versiones anteriores', async () => {
  const sw = loadSw({ preexisting: ['sentinel-shell-v0', 'sentinel-shell-viejo'] });
  await sw.lifecycle('install');
  await sw.lifecycle('activate');
  assert.deepEqual([...sw.stores.keys()], [`sentinel-shell-${version}`]);
});

test('NUNCA intercepta /pwa/*, mutaciones, otros orígenes ni rutas fuera del shell', async () => {
  const sw = loadSw();
  await sw.lifecycle('install');
  const noInterceptadas = [
    ['/pwa/state', {}],
    ['/pwa/state?x=1', {}],
    ['/pwa/live/porton/webrtc', { method: 'POST' }],
    ['/pwa/mode', { method: 'PUT' }],
    ['/pwa/audio/floor/release', { method: 'POST' }],
    ['/pwa', {}],
    ['/index.html', { method: 'POST' }],
    ['/api/state', {}],
    ['/clip.mp4', {}],
    ['/media/snapshot.jpg', {}],
    ['https://otro.example/js/api.js', {}],
  ];
  for (const [path, opts] of noInterceptadas) {
    assert.equal(await sw.request(path, opts), null, `no debe interceptar ${opts.method ?? 'GET'} ${path}`);
  }
  assert.deepEqual(sw.fetched, [], 'el SW no hizo ninguna petición por su cuenta');
  assert.deepEqual(sw.puts, []);
});

test('recurso del shell: primero red y refresca la caché; sin red, sirve la copia', async () => {
  const sw = loadSw();
  await sw.lifecycle('install');
  const online = await sw.request('/js/api.js');
  assert.equal(await online.text(), `red ${ORIGIN}/js/api.js`);
  assert.deepEqual(sw.puts, [`${ORIGIN}/js/api.js`]);
  sw.state.online = false;
  const offline = await sw.request('/css/app.css');
  assert.equal(await offline.text(), 'precache /css/app.css');
});

test('navegación: siempre a la red y jamás se guarda (la URL puede traer ?t=token)', async () => {
  const sw = loadSw();
  await sw.lifecycle('install');
  const live = await sw.request('/live/porton?t=secreto.firmado', { mode: 'navigate' });
  assert.equal(await live.text(), `red ${ORIGIN}/live/porton?t=secreto.firmado`);
  const home = await sw.request('/', { mode: 'navigate' });
  assert.equal(await home.text(), `red ${ORIGIN}/`);
  assert.deepEqual(sw.puts, [], 'las navegaciones no se escriben en caché');
});

test('navegación sin red: cae al HTML del shell que corresponde', async () => {
  const sw = loadSw({ online: false });
  await sw.lifecycle('install');
  assert.equal(await (await sw.request('/', { mode: 'navigate' })).text(), 'precache /index.html');
  assert.equal(await (await sw.request('/live/porton?t=x', { mode: 'navigate' })).text(), 'precache /live.html');
});

test('navegación a una ruta que no es del shell no se intercepta', async () => {
  const sw = loadSw();
  await sw.lifecycle('install');
  assert.equal(await sw.request('/pwa/state', { mode: 'navigate' }), null);
  assert.equal(await sw.request('/live/NO-VALIDA', { mode: 'navigate' }), null);
  assert.equal(await sw.request('/otra', { mode: 'navigate' }), null);
});

test('una respuesta de error de la red se entrega tal cual pero no pisa la copia buena', async () => {
  const sw = loadSw();
  await sw.lifecycle('install');
  sw.state.status = 401; // sesión vencida
  const res = await sw.request('/js/api.js');
  assert.equal(res.status, 401);
  assert.deepEqual(sw.puts, []);
  sw.state.online = false;
  assert.equal(await (await sw.request('/js/api.js')).text(), 'precache /js/api.js');
});

test('tras todos los escenarios ninguna clave de caché contiene /pwa/ ni un token', async () => {
  const sw = loadSw();
  await sw.lifecycle('install');
  await sw.lifecycle('activate');
  await sw.request('/pwa/state');
  await sw.request('/live/porton?t=abc', { mode: 'navigate' });
  await sw.request('/js/mic.js');
  for (const store of sw.stores.values()) {
    for (const key of store.keys()) {
      assert.ok(!key.includes('/pwa'), key);
      assert.ok(!key.includes('t='), key);
      assert.ok(!key.includes('?'), key);
    }
  }
});
```

**Verificación:**

```bash
extraer web/tests/sw.test.js
bash $S/verificar.sh web 4 --rojo 'echo "145ffa9b2d72a22e449db58a438903f2d26bca394fe3f0090d841c67120c7b29  web/tests/sw.test.js" | sha256sum -c - && cd web && node --test tests/sw.test.js'
# … implementar web/sw.js …
bash $S/verificar.sh web 4 'echo "145ffa9b2d72a22e449db58a438903f2d26bca394fe3f0090d841c67120c7b29  web/tests/sw.test.js" | sha256sum -c - && cd web && node --test tests/sw.test.js'
```

Salida esperada en verde: `# pass 11`, `# fail 0`.

**Criterios de aceptación:** los 11 tests pasan; ninguna clave de caché contiene `/pwa`, `?` ni un token; el SW no
hace peticiones por su cuenta fuera de `install`.

Commit: `git commit --only -- web/tests/sw.test.js web/sw.js`.

## Tarea 5 — Shell estático accesible: páginas, estilos, manifest, íconos y pegamento DOM

**Archivos:** `web/tests/shell.test.js`, `web/index.html`, `web/live.html`, `web/css/app.css`,
`web/manifest.webmanifest`, `web/icons/icon.svg`, `web/icons/icon-maskable.svg`, `web/js/register-sw.js`
(todos **extraídos del plan** con `extraer`); `web/js/ui.js`, `web/js/app-index.js`, `web/js/app-live.js` (nuevos,
los escribe el constructor).

Los estáticos extraídos son la decisión de diseño del arquitecto (paleta con contraste calculado, estructura
semántica, ids que usa el pegamento). Se copian tal cual; solo se ajustan si un test lo exige o si la revisión
visual encuentra un defecto, y el commit lo dice.

### `web/js/ui.js` (ayudantes de DOM, sin lógica de negocio)

Exporta como mínimo: `$(id)`; `el(tag, opciones, hijos)` que crea nodos con `createElement`, `textContent` y
`setAttribute` (nunca HTML en cadena); `setText(node, value)` que solo escribe si el texto cambió;
`announce(mensajes)` que escribe en `#announcer` (región `polite` única) con un retraso corto para no pisar al
lector de pantalla; `showError(errorOTexto)` que escribe en `#error` (`role="alert"`) el texto de `messageFor`
precedido de «⚠️ » (o lo vacía); `poll(fn, cadaMs)` que sondea solo con la página visible (`visibilitychange`).

### `web/js/app-index.js` («🏠 Mi Casa»)

- `createApi({ fetch: (u, i) => fetch(u, i), getCookie: () => document.cookie })`.
- Sondea `api.getState()` cada 5 s con la página visible y al cargar. Pinta: `#mode-icon`/`#mode-text`
  («Modo actual: …»), `aria-pressed` de los tres botones `[data-mode]`, `#floor-icon`/`#floor-text`
  (`floorIcon`/`floorLabel`), y las listas. Las listas solo se reconstruyen cuando cambian (no robar el foco cada 5 s).
- Cámaras: `<li><a class="button" href="${liveHref(id)}">📹 <nombre>: ver en vivo</a></li>` (ícono en
  `<span aria-hidden="true">`).
- Relés `toggle`: dos botones «Encender <nombre>» / «Apagar <nombre>» → `api.setRelay(id, 'on'|'off')` (el contrato
  no expone el estado del relé, así que no se finge un interruptor). Relés `pulse`: un botón «Activar <nombre>» que
  abre `#confirm-dialog` con `showModal()`; solo si `dialog.returnValue === 'ok'` llama a `api.setRelay(id, null)`;
  tras leerlo, `dialog.returnValue = ''`. No se añade trampa de foco ni manejador de `Esc`.
- Frases: `<select id="phrase-camera">` con las cámaras y un `<button type="submit" name="phrase" value="<id>">` por
  frase dentro de `#phrase-form`; en `submit`: `preventDefault()` y `api.sayPhrase(event.submitter.value, camara)`.
- Modo: clic en `[data-mode]` → `api.setMode(...)` y refresco inmediato.
- Cada acción: limpia el error, y si falla muestra `showError(e)`. Los cambios de modo y de piso se anuncian con
  `announce(describeChanges(anterior, nuevo))`. Los mensajes `#camera-empty`/`#relay-empty`/`#phrase-empty` se
  muestran con el atributo `hidden`.

### `web/js/app-live.js` (`/live/<cam>`)

- `camera = cameraFromPath(location.pathname)`; si es `null`, muestra «Cámara no válida» y no hace nada más.
- Lo primero: `history.replaceState(null, '', withoutToken(location.href))` (el token de un solo uso no queda en el
  historial).
- Si no hay `RTCPeerConnection` o `navigator.mediaDevices.getUserMedia`: mensaje en texto y fin.
- `pc = new RTCPeerConnection({ iceServers: [] })`; en `track` añade la pista a un `MediaStream` puesto en
  `video.srcObject`; `connect({ pc, api, camera })` de `./sdp.js`; con `audioSender` crea
  `createMic({ api, camera, sender: audioSender, getUserMedia: (c) => navigator.mediaDevices.getUserMedia(c), onChange })`.
- Estado de conexión en `#conn-icon` + `#conn-text` (texto e ícono, nunca solo color) según
  `pc.connectionState`; los cambios se anuncian. Si pasa a `failed`, se comporta como Colgar.
- `#talk`, `#hand-back` y `#hang-up` nacen `disabled` y se habilitan al conectar; se deshabilitan al colgar.
- Modo `ptt` (radio `#mic-mode-ptt`, por defecto): `bindHoldToTalk(#talk, { onStart: mic.startTalking, onStop: mic.stopTalking })`.
  Modo `open` (radio `#mic-mode-open`): se hace `unbind()` y `#talk` pasa a conmutador de un toque con
  `aria-pressed` y etiqueta «Abrir micrófono» / «Cerrar micrófono» — es la alternativa a mantener presionado
  (WCAG 2.5.1). Cambiar de radio llama a `mic.setMode(valor)`.
- `onChange(state)`: `#talk` con `data-live="true|false"`; `#mic-icon` + `#mic-text` («Micrófono al aire: te están
  escuchando» / «Preparando micrófono…» / «Micrófono apagado»); anuncia el paso a/desde «al aire» y los `notice`;
  `showError(state.error)`.
- `#hand-back` → `mic.handBack()`; `#hang-up` → `mic.hangUp()`, `pc.close()`, `video.srcObject = null`, muestra
  `#reconnect`; `#reconnect` → vuelve a conectar desde cero.
- `#sound-toggle`: conmuta `video.muted` y refleja `aria-pressed` (el video arranca en silencio para que el
  autoplay funcione).
- `window.addEventListener('pagehide', …)`: `mic.pageHide()` y `pc.close()`. En `pageshow` con `event.persisted`
  reconecta.
- Sondeo de `api.getState()` cada 2 s con la página visible: pinta el piso, pone el nombre de la cámara en
  `#live-title`, anuncia cambios y llama a `mic.syncFloor(state.floor)`.

<!-- archivo: web/index.html -->
```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="color-scheme" content="light dark">
  <meta name="referrer" content="no-referrer">
  <title>Mi Casa</title>
  <link rel="manifest" href="/manifest.webmanifest">
  <link rel="icon" href="/icons/icon.svg" type="image/svg+xml">
  <link rel="stylesheet" href="/css/app.css">
  <script type="module" src="/js/app-index.js"></script>
  <script type="module" src="/js/register-sw.js"></script>
</head>
<body>
  <a class="skip-link" href="#contenido">Saltar al contenido</a>
  <header class="top">
    <h1><span aria-hidden="true">🏠</span> Mi Casa</h1>
  </header>
  <main id="contenido" tabindex="-1">
    <p id="announcer" class="visually-hidden" role="status" aria-live="polite" aria-atomic="true"></p>
    <p id="error" class="error" role="alert"></p>

    <section class="card" aria-labelledby="h-modo">
      <h2 id="h-modo">Modo</h2>
      <p id="mode-current" class="state-line"><span id="mode-icon" aria-hidden="true">⏳</span> <span id="mode-text">Cargando…</span></p>
      <div class="button-row" role="group" aria-labelledby="h-modo">
        <button type="button" class="button" data-mode="armed_away" aria-pressed="false"><span aria-hidden="true">🔒</span> Fuera de casa</button>
        <button type="button" class="button" data-mode="night" aria-pressed="false"><span aria-hidden="true">🌙</span> Noche</button>
        <button type="button" class="button" data-mode="home" aria-pressed="false"><span aria-hidden="true">🏠</span> En casa</button>
      </div>
    </section>

    <section class="card" aria-labelledby="h-audio">
      <h2 id="h-audio">Audio</h2>
      <p id="floor-current" class="state-line"><span id="floor-icon" aria-hidden="true">⏳</span> <span id="floor-text">Cargando…</span></p>
    </section>

    <section class="card" aria-labelledby="h-camaras">
      <h2 id="h-camaras">Cámaras</h2>
      <ul id="camera-list" class="plain-list"></ul>
      <p id="camera-empty" hidden>No hay cámaras configuradas.</p>
    </section>

    <section class="card" aria-labelledby="h-reles">
      <h2 id="h-reles">Relés</h2>
      <ul id="relay-list" class="plain-list"></ul>
      <p id="relay-empty" hidden>No hay relés configurados.</p>
    </section>

    <section class="card" aria-labelledby="h-frases">
      <h2 id="h-frases">Frases con tu voz</h2>
      <form id="phrase-form">
        <label for="phrase-camera">Cámara donde suena</label>
        <select id="phrase-camera" name="camera" required></select>
        <div id="phrase-list" class="button-column"></div>
      </form>
      <p id="phrase-empty" hidden>No hay frases configuradas.</p>
    </section>
  </main>

  <dialog id="confirm-dialog" aria-labelledby="confirm-title" aria-describedby="confirm-text">
    <h2 id="confirm-title">¿Activar?</h2>
    <p id="confirm-text"></p>
    <form method="dialog" class="button-row">
      <button type="submit" class="button" value="cancel" autofocus>Cancelar</button>
      <button type="submit" class="button danger" value="ok">Activar</button>
    </form>
  </dialog>
</body>
</html>
```

<!-- archivo: web/live.html -->
```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="color-scheme" content="light dark">
  <meta name="referrer" content="no-referrer">
  <title>En vivo · Mi Casa</title>
  <link rel="manifest" href="/manifest.webmanifest">
  <link rel="icon" href="/icons/icon.svg" type="image/svg+xml">
  <link rel="stylesheet" href="/css/app.css">
  <script type="module" src="/js/app-live.js"></script>
  <script type="module" src="/js/register-sw.js"></script>
</head>
<body>
  <a class="skip-link" href="#contenido">Saltar al contenido</a>
  <header class="top">
    <a class="button" href="/"><span aria-hidden="true">←</span> Mi Casa</a>
    <h1 id="live-title">En vivo</h1>
  </header>
  <main id="contenido" tabindex="-1">
    <p id="announcer" class="visually-hidden" role="status" aria-live="polite" aria-atomic="true"></p>
    <p id="error" class="error" role="alert"></p>

    <p id="conn-status" class="state-line"><span id="conn-icon" aria-hidden="true">⏳</span> <span id="conn-text">Conectando…</span></p>
    <div class="video-frame">
      <video id="video" playsinline muted autoplay aria-label="Video en vivo de la cámara"></video>
    </div>
    <button type="button" id="sound-toggle" class="button" aria-pressed="false"><span aria-hidden="true">🔈</span> Sonido de la cámara</button>

    <section class="card" aria-labelledby="h-hablar">
      <h2 id="h-hablar">Hablar por la cámara</h2>
      <p id="floor-current" class="state-line"><span id="floor-icon" aria-hidden="true">⏳</span> <span id="floor-text">Cargando…</span></p>
      <fieldset id="mic-mode" class="choice">
        <legend>Modo del micrófono</legend>
        <label class="choice-item" for="mic-mode-ptt"><input type="radio" name="mic-mode" id="mic-mode-ptt" value="ptt" checked> Mantener para hablar</label>
        <label class="choice-item" for="mic-mode-open"><input type="radio" name="mic-mode" id="mic-mode-open" value="open"> Micrófono abierto</label>
      </fieldset>
      <button type="button" id="talk" class="button talk" aria-describedby="talk-help" disabled><span aria-hidden="true">🎙️</span> <span id="talk-label">Mantén para hablar</span></button>
      <p id="talk-help">Mantén presionado el botón o la barra espaciadora mientras hablas. Si no puedes mantener presionado, elige «Micrófono abierto» y el botón pasa a ser de un toque.</p>
      <p id="mic-status" class="state-line"><span id="mic-icon" aria-hidden="true">🔇</span> <span id="mic-text">Micrófono apagado</span></p>
      <div class="button-row">
        <button type="button" id="hand-back" class="button" disabled><span aria-hidden="true">🤖</span> Devolver al Bot</button>
        <button type="button" id="hang-up" class="button danger" disabled><span aria-hidden="true">🔴</span> Colgar</button>
        <button type="button" id="reconnect" class="button" hidden><span aria-hidden="true">🔄</span> Volver a conectar</button>
      </div>
    </section>
  </main>
</body>
</html>
```

<!-- archivo: web/css/app.css -->
```css
:root {
  color-scheme: light dark;
  --bg: #ffffff;
  --surface: #f3f4f6;
  --text: #111827;
  --muted: #4b5563;
  --border: #6b7280;
  --accent: #1d4ed8;
  --on-accent: #ffffff;
  --danger: #b91c1c;
  --on-danger: #ffffff;
  --ok: #166534;
  --focus: #1d4ed8;
  --video-bg: #000000;
  --on-video: #ffffff;
  --target: 44px;
  --radius: 0.75rem;
  --gap: 1rem;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0b1220;
    --surface: #1f2937;
    --text: #f9fafb;
    --muted: #d1d5db;
    --border: #9ca3af;
    --accent: #93c5fd;
    --on-accent: #0b1220;
    --danger: #fca5a5;
    --on-danger: #0b1220;
    --ok: #86efac;
    --focus: #93c5fd;
    --video-bg: #000000;
    --on-video: #ffffff;
  }
}

*, *::before, *::after { box-sizing: border-box; }

body {
  margin: 0;
  padding: var(--gap);
  background: var(--bg);
  color: var(--text);
  font: 1rem/1.5 system-ui, sans-serif;
  max-inline-size: 40rem;
  margin-inline: auto;
}

h1 { font-size: 1.5rem; margin: 0; }
h2 { font-size: 1.125rem; margin: 0 0 0.5rem; }

.top { display: flex; align-items: center; gap: var(--gap); margin-block-end: var(--gap); }

.card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: var(--gap);
  margin-block-end: var(--gap);
}

.state-line { font-weight: 600; margin: 0 0 0.75rem; }
.plain-list { list-style: none; margin: 0; padding: 0; display: grid; gap: 0.5rem; }
.button-row { display: flex; flex-wrap: wrap; gap: 0.5rem; }
.button-column { display: grid; gap: 0.5rem; margin-block-start: 0.75rem; }

.button, select {
  min-block-size: var(--target);
  min-inline-size: var(--target);
  padding: 0.5rem 1rem;
  border: 2px solid var(--border);
  border-radius: var(--radius);
  background: var(--bg);
  color: var(--text);
  font: inherit;
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
}

.button[aria-pressed="true"] {
  background: var(--accent);
  border-color: var(--accent);
  color: var(--on-accent);
  text-decoration: underline;
}

.button.danger { background: var(--danger); border-color: var(--danger); color: var(--on-danger); }
.button:disabled { cursor: not-allowed; border-style: dashed; background: var(--surface); color: var(--muted); }

.talk { inline-size: 100%; min-block-size: 5rem; justify-content: center; font-size: 1.25rem; touch-action: manipulation; user-select: none; -webkit-user-select: none; -webkit-touch-callout: none; }
.talk[data-live="true"] { background: var(--danger); border-color: var(--danger); color: var(--on-danger); }

.choice { border: 1px solid var(--border); border-radius: var(--radius); margin: 0 0 0.75rem; padding: 0.5rem; }
.choice-item { display: flex; align-items: center; gap: 0.5rem; min-block-size: var(--target); padding-inline: 0.5rem; }
.choice-item input { inline-size: 1.5rem; block-size: 1.5rem; accent-color: var(--accent); }

label { display: block; margin-block-end: 0.25rem; }

.video-frame { background: var(--video-bg); color: var(--on-video); border-radius: var(--radius); overflow: hidden; aspect-ratio: 16 / 9; margin-block-end: var(--gap); }
.video-frame video { inline-size: 100%; block-size: 100%; display: block; object-fit: contain; }

.error { color: var(--danger); font-weight: 600; }
.error:empty { display: none; }

.skip-link { position: absolute; inset-inline-start: -999rem; }
.skip-link:focus { position: static; display: inline-flex; min-block-size: var(--target); align-items: center; color: var(--accent); }

.visually-hidden { position: absolute; inline-size: 1px; block-size: 1px; margin: -1px; padding: 0; overflow: hidden; clip-path: inset(50%); white-space: nowrap; border: 0; }

:focus-visible { outline: 3px solid var(--focus); outline-offset: 3px; }

dialog { border: 2px solid var(--border); border-radius: var(--radius); background: var(--bg); color: var(--text); padding: var(--gap); max-inline-size: min(90vw, 28rem); }
dialog:modal { overscroll-behavior: contain; }
dialog::backdrop { background: var(--video-bg); opacity: 0.6; overflow: hidden; overscroll-behavior: contain; }

[hidden] { display: none !important; }

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; animation-iteration-count: 1 !important; transition-duration: 0.01ms !important; scroll-behavior: auto !important; }
}

@media (forced-colors: active) {
  .button[aria-pressed="true"], .talk[data-live="true"] { border-width: 4px; border-style: double; }
  :focus-visible { outline-color: Highlight; }
}
```

<!-- archivo: web/manifest.webmanifest -->
```json
{
  "id": "/",
  "name": "Mi Casa",
  "short_name": "Mi Casa",
  "description": "Panel de seguridad de la casa.",
  "lang": "es",
  "dir": "ltr",
  "start_url": "/",
  "scope": "/",
  "display": "standalone",
  "background_color": "#0b1220",
  "theme_color": "#0b1220",
  "icons": [
    { "src": "/icons/icon.svg", "sizes": "any", "type": "image/svg+xml", "purpose": "any" },
    { "src": "/icons/icon-maskable.svg", "sizes": "any", "type": "image/svg+xml", "purpose": "maskable" }
  ]
}
```

<!-- archivo: web/icons/icon.svg -->
```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512" role="img" aria-label="Mi Casa">
  <rect width="512" height="512" rx="96" fill="#0b1220"/>
  <path d="M256 112 96 248h48v152h80v-96h64v96h80V248h48z" fill="#93c5fd"/>
</svg>
```

<!-- archivo: web/icons/icon-maskable.svg -->
```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512" role="img" aria-label="Mi Casa">
  <rect width="512" height="512" fill="#0b1220"/>
  <path d="M256 160 152 248h32v104h52v-64h40v64h52V248h32z" fill="#93c5fd"/>
</svg>
```

<!-- archivo: web/js/register-sw.js -->
```js
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js', { scope: '/' }).catch(() => {
    // Sin service worker la app funciona igual: solo se pierde el shell sin conexión.
  });
}
```

<!-- archivo: web/tests/shell.test.js -->
```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { execFileSync } from 'node:child_process';
import { existsSync, readFileSync, readdirSync, statSync } from 'node:fs';
import { fileURLToPath } from 'node:url';
import path from 'node:path';

const ROOT = fileURLToPath(new URL('..', import.meta.url));
const read = (rel) => readFileSync(path.join(ROOT, rel), 'utf8');
const PAGES = ['index.html', 'live.html'];

function walk(dir, out = []) {
  for (const name of readdirSync(path.join(ROOT, dir))) {
    const rel = path.posix.join(dir, name);
    if (statSync(path.join(ROOT, rel)).isDirectory()) {
      if (rel === 'tests' || rel === 'node_modules') continue;
      walk(rel, out);
    } else out.push(rel);
  }
  return out;
}
const FILES = walk('.').map((f) => f.replace(/^\.\//, ''));
const JS = [...FILES.filter((f) => f.startsWith('js/') && f.endsWith('.js')), 'sw.js'];

const tags = (html, name) => [...html.matchAll(new RegExp(`<${name}\\b[^>]*>`, 'gi'))].map((m) => m[0]);
const attr = (tag, name) => new RegExp(`\\s${name}="([^"]*)"`, 'i').exec(tag)?.[1] ?? null;
const has = (tag, name) => new RegExp(`\\s${name}(=|\\s|>|/)`, 'i').test(tag);
const ids = (html) => new Set([...html.matchAll(/\sid="([^"]+)"/g)].map((m) => m[1]));

// ---------- HTML: lo que una CSP estricta (default-src 'self') exige ----------

for (const page of PAGES) {
  test(`${page}: sin script inline, sin on*=, sin style= ni <style>`, () => {
    const html = read(page);
    assert.doesNotMatch(html, /<style\b/i, 'sin <style>');
    assert.doesNotMatch(html, /<[^>]+\sstyle\s*=/i, 'sin atributo style=');
    assert.doesNotMatch(html, /<[^>]+\son[a-z]+\s*=/i, 'sin manejadores on*=');
    assert.doesNotMatch(html, /javascript:/i);
    const scripts = [...html.matchAll(/<script\b([^>]*)>([\s\S]*?)<\/script>/gi)];
    assert.ok(scripts.length >= 1);
    for (const [, attrs, body] of scripts) {
      assert.equal(body.trim(), '', 'script con contenido inline');
      assert.match(attrs, /\stype="module"/, 'todo script es type="module"');
      assert.match(attrs, /\ssrc="\/js\/[a-z0-9-]+\.js"/, 'src absoluto bajo /js/');
    }
    assert.doesNotMatch(html, /<(iframe|object|embed|base)\b/i);
  });

  test(`${page}: solo recursos propios que existen`, () => {
    const html = read(page);
    const refs = [...html.matchAll(/\s(?:src|href)="([^"]*)"/g)].map((m) => m[1]);
    assert.ok(refs.length >= 4);
    for (const ref of refs) {
      assert.doesNotMatch(ref, /^(?:[a-z][a-z0-9+.-]*:|\/\/)/i, `recurso externo: ${ref}`);
      if (ref.startsWith('#')) {
        assert.ok(ids(html).has(ref.slice(1)), `ancla sin destino: ${ref}`);
      } else if (ref !== '/') {
        assert.ok(ref.startsWith('/'), `ruta relativa (rompe en /live/<cam>): ${ref}`);
        assert.ok(existsSync(path.join(ROOT, ref)), `no existe ${ref}`);
      }
    }
  });

  test(`${page}: base accesible (idioma, viewport, título, landmarks, regiones vivas)`, () => {
    const html = read(page);
    assert.match(html, /^<!doctype html>/i);
    assert.match(html, /<html lang="es">/);
    const viewport = tags(html, 'meta').find((t) => attr(t, 'name') === 'viewport');
    assert.ok(viewport, 'meta viewport');
    assert.doesNotMatch(viewport, /user-scalable\s*=\s*no|maximum-scale/i, 'no bloquear el zoom (WCAG 1.4.4)');
    assert.ok(tags(html, 'meta').some((t) => attr(t, 'name') === 'color-scheme' && attr(t, 'content') === 'light dark'));
    assert.ok(tags(html, 'meta').some((t) => attr(t, 'name') === 'referrer' && attr(t, 'content') === 'no-referrer'));
    assert.match(html, /<title>[^<]*Mi Casa[^<]*<\/title>/);
    assert.equal(tags(html, 'h1').length, 1, 'un solo h1');
    assert.equal(tags(html, 'main').length, 1);
    assert.equal(attr(tags(html, 'main')[0], 'id'), 'contenido');
    assert.match(html, /<a[^>]+href="#contenido"/, 'enlace para saltar al contenido');
    assert.equal(tags(html, '[a-z0-9]+').filter((t) => attr(t, 'aria-live') === 'polite').length, 1, 'una sola región polite');
    assert.equal(tags(html, '[a-z0-9]+').filter((t) => attr(t, 'role') === 'alert').length, 1, 'una sola región de alerta');
    assert.doesNotMatch(html, /\stabindex="[1-9]/, 'sin tabindex positivo');
    assert.ok(tags(html, 'link').some((t) => attr(t, 'rel') === 'manifest' && attr(t, 'href') === '/manifest.webmanifest'));
  });

  test(`${page}: controles con tipo, nombre y etiqueta`, () => {
    const html = read(page);
    for (const b of tags(html, 'button')) assert.match(b, /\stype="(button|submit)"/, `button sin type: ${b}`);
    const labels = new Set(tags(html, 'label').map((t) => attr(t, 'for')));
    for (const c of [...tags(html, 'input'), ...tags(html, 'select'), ...tags(html, 'textarea')]) {
      const id = attr(c, 'id');
      assert.ok(id && labels.has(id), `control sin <label for>: ${c}`);
    }
    for (const img of tags(html, 'img')) assert.ok(has(img, 'alt'), `img sin alt: ${img}`);
    for (const t of tags(html, '[a-z0-9]+')) {
      for (const ref of ['aria-labelledby', 'aria-describedby']) {
        const v = attr(t, ref);
        if (v) for (const id of v.split(/\s+/)) assert.ok(ids(html).has(id), `${ref} apunta a id inexistente: ${id}`);
      }
    }
    const all = [...html.matchAll(/\sid="([^"]+)"/g)].map((m) => m[1]);
    assert.equal(new Set(all).size, all.length, 'ids duplicados');
  });
}

test('index.html: tres botones de modo con estado, listas y diálogo nativo de confirmación', () => {
  const html = read('index.html');
  const modos = tags(html, 'button').filter((b) => has(b, 'data-mode'));
  assert.deepEqual(modos.map((b) => attr(b, 'data-mode')), ['armed_away', 'night', 'home']);
  for (const b of modos) assert.equal(attr(b, 'aria-pressed'), 'false', 'el estado va en aria-pressed, no solo en color');
  for (const id of ['announcer', 'error', 'mode-text', 'mode-icon', 'floor-text', 'floor-icon', 'camera-list', 'relay-list', 'phrase-form', 'phrase-camera', 'phrase-list', 'confirm-dialog', 'confirm-title', 'confirm-text']) {
    assert.ok(ids(html).has(id), `falta #${id}`);
  }
  const dialog = tags(html, 'dialog');
  assert.equal(dialog.length, 1);
  assert.equal(attr(dialog[0], 'aria-labelledby'), 'confirm-title');
  assert.ok(!has(dialog[0], 'role') && !has(dialog[0], 'aria-modal') && !has(dialog[0], 'open'), 'dialog nativo: sin role, aria-modal ni open');
  const inner = /<dialog\b[\s\S]*?<\/dialog>/i.exec(html)[0];
  assert.match(inner, /<form[^>]+method="dialog"/);
  const cancelar = tags(inner, 'button').find((b) => attr(b, 'value') === 'cancel');
  assert.ok(cancelar && has(cancelar, 'autofocus'), 'el foco inicial va a la acción segura (Cancelar)');
  assert.ok(tags(inner, 'button').some((b) => attr(b, 'value') === 'ok'));
  assert.match(html, /🏠/);
});

test('live.html: video, micrófono en dos modos, Devolver al Bot y Colgar', () => {
  const html = read('live.html');
  const video = tags(html, 'video');
  assert.equal(video.length, 1);
  for (const a of ['playsinline', 'muted', 'autoplay', 'aria-label']) assert.ok(has(video[0], a), `video sin ${a}`);
  for (const id of ['announcer', 'error', 'live-title', 'conn-text', 'conn-icon', 'video', 'sound-toggle', 'floor-text', 'floor-icon', 'mic-mode-ptt', 'mic-mode-open', 'talk', 'talk-label', 'talk-help', 'mic-text', 'mic-icon', 'hand-back', 'hang-up', 'reconnect']) {
    assert.ok(ids(html).has(id), `falta #${id}`);
  }
  const radios = tags(html, 'input').filter((i) => attr(i, 'type') === 'radio' && attr(i, 'name') === 'mic-mode');
  assert.deepEqual(radios.map((r) => attr(r, 'value')), ['ptt', 'open']);
  assert.ok(has(radios[0], 'checked'), 'por defecto: mantener para hablar');
  assert.match(html, /<fieldset[\s\S]*<legend>[^<]+<\/legend>[\s\S]*mic-mode-ptt/);
  const talk = tags(html, 'button').find((b) => attr(b, 'id') === 'talk');
  assert.equal(attr(talk, 'aria-describedby'), 'talk-help');
  assert.match(html, /id="hand-back"[^>]*>[\s\S]*?🤖[\s\S]*?Devolver al Bot/);
  assert.match(html, /id="hang-up"[^>]*>[\s\S]*?🔴[\s\S]*?Colgar/);
  assert.match(html, /<a[^>]+href="\/"/, 'enlace de vuelta a Mi Casa');
});

// ---------- JavaScript ----------

test('todo el JS compila, solo importa módulos propios y no usa sumideros peligrosos', () => {
  assert.ok(JS.length >= 9);
  for (const file of JS) {
    execFileSync(process.execPath, ['--check', path.join(ROOT, file)], { stdio: 'pipe' });
    const src = read(file);
    for (const m of src.matchAll(/\bfrom\s+['"]([^'"]+)['"]|\bimport\s*\(\s*['"]([^'"]+)['"]/g)) {
      assert.match(m[1] ?? m[2], /^\.\/[a-z0-9-]+\.js$/, `${file}: import no local ${m[1] ?? m[2]}`);
    }
    assert.doesNotMatch(src, /\bimport\s*\(\s*[^'"\s]/, `${file}: import dinámico con variable`);
    assert.doesNotMatch(src, /innerHTML|outerHTML|insertAdjacentHTML|document\.write|\beval\s*\(|new\s+Function|setHTMLUnsafe/, `${file}: sumidero de HTML o eval`);
    assert.doesNotMatch(src, /\.style\b|setAttribute\(\s*['"](style|on)/, `${file}: estilos o eventos inline desde JS`);
    assert.doesNotMatch(src, /https?:\/\/|wss?:\/\/|\bstun:|\bturn:/, `${file}: host o URL absoluta en el cliente`);
    assert.doesNotMatch(src, /localStorage|sessionStorage|indexedDB/, `${file}: no se guarda nada en el dispositivo`);
  }
});

test('el pegamento conecta los módulos probados', () => {
  const live = read('js/app-live.js');
  for (const mod of ['./api.js', './mic.js', './sdp.js', './ptt.js', './state.js']) assert.ok(live.includes(`'${mod}'`), `app-live.js no importa ${mod}`);
  for (const uso of ['createMic(', 'connect(', 'bindHoldToTalk(', 'cameraFromPath(', 'withoutToken(', 'history.replaceState(', "'pagehide'", '.pageHide()', '.handBack()', '.hangUp()', '.syncFloor(', 'getUserMedia', 'iceServers: []', 'document.cookie']) {
    assert.ok(live.includes(uso), `app-live.js no usa ${uso}`);
  }
  const index = read('js/app-index.js');
  for (const uso of ['createApi(', '.getState()', '.setMode(', '.setRelay(', '.sayPhrase(', 'liveHref(', 'describeChanges(', '.showModal()', 'returnValue', 'document.cookie']) {
    assert.ok(index.includes(uso), `app-index.js no usa ${uso}`);
  }
  assert.match(read('js/register-sw.js'), /serviceWorker\.register\(\s*'\/sw\.js'/);
});

// ---------- Manifest e íconos ----------

test('manifest.webmanifest instalable, con íconos SVG propios', () => {
  const m = JSON.parse(read('manifest.webmanifest'));
  assert.equal(m.id, '/');
  assert.equal(m.start_url, '/');
  assert.equal(m.scope, '/');
  assert.equal(m.display, 'standalone');
  assert.equal(m.lang, 'es');
  assert.equal(m.name, 'Mi Casa');
  assert.ok(m.short_name.length <= 12);
  for (const c of [m.background_color, m.theme_color]) assert.match(c, /^#[0-9a-f]{6}$/);
  assert.ok(m.icons.length >= 2);
  for (const i of m.icons) {
    assert.match(i.src, /^\/icons\/[a-z0-9-]+\.svg$/);
    assert.equal(i.type, 'image/svg+xml');
    assert.equal(i.sizes, 'any');
    assert.ok(existsSync(path.join(ROOT, i.src)));
  }
  assert.ok(m.icons.some((i) => i.purpose === 'maskable'));
  assert.ok(m.icons.some((i) => (i.purpose ?? 'any') === 'any'));
  assert.doesNotMatch(JSON.stringify(m), /https?:/);
});

test('íconos SVG sin scripts ni referencias externas', () => {
  const svgs = FILES.filter((f) => f.endsWith('.svg'));
  assert.ok(svgs.length >= 2);
  for (const f of svgs) {
    const svg = read(f);
    assert.match(svg.trim(), /^<svg\b[^>]*\sviewBox="0 0 \d+ \d+"/);
    assert.doesNotMatch(svg, /<script|<foreignObject|\son[a-z]+\s*=|href\s*=|url\s*\(/i, f);
    assert.equal(svg.replaceAll('http://www.w3.org/2000/svg', '').includes('http'), false, f);
  }
});

// ---------- El service worker cubre exactamente los archivos públicos ----------

test('SHELL del service worker == archivos públicos de web/', () => {
  const sw = read('sw.js');
  const shell = JSON.parse(/const SHELL = (\[[^\]]*\]);/s.exec(sw)[1].replaceAll("'", '"').replace(/,\s*\]/, ']'));
  const publicos = FILES.filter((f) => !['sw.js', 'package.json', 'package-lock.json'].includes(f)).map((f) => `/${f}`).sort();
  assert.deepEqual([...shell].sort(), publicos);
});

// ---------- CSS: WCAG 2.2 AA comprobable sin navegador ----------

const css = read('css/app.css');
const block = (from) => /:root\s*\{([^}]*)\}/.exec(css.slice(from))?.[1] ?? '';
const tokens = (body) => Object.fromEntries([...body.matchAll(/--([a-z0-9-]+)\s*:\s*([^;]+);/g)].map((m) => [m[1], m[2].trim()]));
const darkAt = css.search(/@media\s*\(prefers-color-scheme:\s*dark\)/);
const LIGHT = tokens(block(0));
const DARK = { ...LIGHT, ...tokens(block(darkAt)) };

function luminance(hex) {
  const n = parseInt(hex.slice(1), 16);
  const [r, g, b] = [(n >> 16) & 255, (n >> 8) & 255, n & 255].map((v) => {
    const c = v / 255;
    return c <= 0.04045 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4;
  });
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
}
function contrast(a, b) {
  const [hi, lo] = [luminance(a), luminance(b)].sort((x, y) => y - x);
  return (hi + 0.05) / (lo + 0.05);
}

test('CSS: tokens de color completos en claro y en oscuro', () => {
  assert.ok(darkAt > 0, 'falta @media (prefers-color-scheme: dark)');
  assert.ok(css.indexOf(':root') < darkAt, 'el primer :root es el tema claro');
  assert.match(block(0), /color-scheme:\s*light dark/);
  const necesarios = ['bg', 'surface', 'text', 'muted', 'border', 'accent', 'on-accent', 'danger', 'on-danger', 'ok', 'focus', 'video-bg', 'on-video'];
  const oscuros = tokens(block(darkAt));
  for (const t of necesarios) {
    assert.match(LIGHT[t] ?? '', /^#[0-9a-f]{6}$/, `--${t} claro debe ser #rrggbb`);
    assert.match(oscuros[t] ?? '', /^#[0-9a-f]{6}$/, `--${t} oscuro debe ser #rrggbb`);
  }
  assert.equal(LIGHT.target, '44px');
});

test('CSS: contraste AA (4.5:1 texto, 3:1 bordes y foco) en ambos temas', () => {
  const texto = [['text', 'bg'], ['text', 'surface'], ['muted', 'bg'], ['muted', 'surface'], ['on-accent', 'accent'], ['on-danger', 'danger'],
    ['accent', 'bg'], ['accent', 'surface'], ['danger', 'bg'], ['danger', 'surface'], ['ok', 'bg'], ['ok', 'surface'], ['on-video', 'video-bg']];
  const ui = [['border', 'bg'], ['border', 'surface'], ['focus', 'bg'], ['focus', 'surface'], ['accent', 'bg'], ['danger', 'bg']];
  for (const [nombre, t] of [['claro', LIGHT], ['oscuro', DARK]]) {
    for (const [fg, bg] of texto) {
      const r = contrast(t[fg], t[bg]);
      assert.ok(r >= 4.5, `${nombre}: --${fg} sobre --${bg} = ${r.toFixed(2)} (< 4.5)`);
    }
    for (const [fg, bg] of ui) {
      const r = contrast(t[fg], t[bg]);
      assert.ok(r >= 3, `${nombre}: --${fg} sobre --${bg} = ${r.toFixed(2)} (< 3)`);
    }
  }
});

test('CSS: ningún color fuera de los tokens', () => {
  const sinTokens = css.replace(/:root\s*\{[^}]*\}/g, '');
  assert.doesNotMatch(sinTokens, /#[0-9a-f]{3,8}\b/i, 'color hexadecimal fuera de :root');
  assert.doesNotMatch(sinTokens, /\b(rgb|rgba|hsl|hsla|oklch|oklab|lab|lch|color-mix|light-dark)\s*\(/i);
  assert.doesNotMatch(sinTokens, /:\s*(white|black|red|green|blue|gray|grey|yellow|orange)\s*[;}]/i);
});

test('CSS: foco visible, objetivos de 44 px, movimiento reducido, colores forzados, diálogo', () => {
  assert.match(css, /:focus-visible\s*\{[^}]*outline:\s*3px solid var\(--focus\)[^}]*outline-offset:\s*[2-9]px/);
  assert.doesNotMatch(css, /outline\s*:\s*(none|0)\b/, 'nunca quitar el foco');
  assert.match(css, /\.button[^{]*\{[^}]*min-block-size:\s*var\(--target\)[^}]*min-inline-size:\s*var\(--target\)/);
  assert.match(css, /\.choice-item\s*\{[^}]*min-block-size:\s*var\(--target\)/);
  assert.match(css, /@media\s*\(prefers-reduced-motion:\s*reduce\)/);
  assert.match(css, /@media\s*\(forced-colors:\s*active\)/);
  assert.match(css, /\.visually-hidden\s*\{/);
  assert.match(css, /dialog:modal\s*\{[^}]*overscroll-behavior:\s*contain/);
  assert.match(css, /dialog::backdrop\s*\{[^}]*overscroll-behavior:\s*contain/);
  assert.doesNotMatch(css, /position\s*:\s*(fixed|sticky)/, 'sin cabeceras fijas que tapen el foco (WCAG 2.4.11)');
  assert.doesNotMatch(css, /@import|url\s*\(/, 'sin recursos externos ni fuentes remotas');
  assert.match(css, /\.button\[aria-pressed="true"\]\s*\{[^}]*(text-decoration|border-style|font-weight|outline)/, 'el estado activo no depende solo del color');
  assert.doesNotMatch(css, /font-size:\s*\d+px/, 'tamaños de letra en rem para respetar el zoom de texto');
});
```

**Verificación:**

```bash
extraer web/tests/shell.test.js
bash $S/verificar.sh web 5 --rojo 'echo "6bd4807f84a387e2c58b17c67db84bf32b3879770fb002d6cc6a5d35e165ce8e  web/tests/shell.test.js" | sha256sum -c - && cd web && node --test tests/shell.test.js'
for f in web/index.html web/live.html web/css/app.css web/manifest.webmanifest web/icons/icon.svg web/icons/icon-maskable.svg web/js/register-sw.js; do extraer "$f"; done
# … escribir web/js/ui.js, web/js/app-index.js, web/js/app-live.js …
bash $S/verificar.sh web 5 'echo "6bd4807f84a387e2c58b17c67db84bf32b3879770fb002d6cc6a5d35e165ce8e  web/tests/shell.test.js" | sha256sum -c - && cd web && node --test tests/state.test.js tests/api.test.js tests/sdp.test.js tests/ptt.test.js tests/mic.test.js tests/sw.test.js tests/shell.test.js'
```

Salida esperada en verde: `# pass 92`, `# fail 0`, `# cancelled 0`.

**Criterios de aceptación:**

- Los 19 tests de `shell.test.js` pasan: ningún HTML tiene `<script>` inline, `on*=`, `style=` ni `<style>`; todo
  recurso es propio, con ruta absoluta y existe; `SHELL` del service worker coincide exactamente con los archivos
  públicos de `web/` (todo menos `sw.js`, `package.json` y `tests/`).
- WCAG 2.2 AA comprobado por test: contraste ≥ 4.5:1 (texto) y ≥ 3:1 (bordes, foco) en claro y oscuro; foco
  visible con `outline`; objetivos ≥ 44×44 (`--target`); estado con texto + ícono (`aria-pressed`, nunca solo
  color); una región `polite` y una `alert` por página; `prefers-reduced-motion` y `forced-colors`; labels en todo
  control; zoom no bloqueado; sin cabeceras fijas.
- El pegamento usa los módulos probados (lo comprueba el test «el pegamento conecta los módulos probados») y no
  duplica su lógica: nada de `fetch('/pwa/…')` directo ni de tocar `track.enabled` fuera de `mic.js`.

Commit: `git commit --only -- web/tests/shell.test.js web/index.html web/live.html web/css/app.css web/manifest.webmanifest web/icons/icon.svg web/icons/icon-maskable.svg web/js/register-sw.js web/js/ui.js web/js/app-index.js web/js/app-live.js`.

## Tarea 6 — Doble de `sentinel-core` para revisión visual y prueba de contrato de extremo a extremo

**Archivos:** `web/tests/dev-server.test.js` (extraído), `web/tests/dev-server.mjs` (nuevo). Solo `node:http`,
`node:crypto`, `node:fs/promises`, `node:path`, `node:url`. **No es el servidor real**: lo dice un comentario en la
primera línea. Sirve para que el orquestador revise la interfaz en un navegador sin core, y para probar el cliente
real (`js/api.js`) contra el contrato por HTTP en loopback (sin red externa).

```js
export function createDevServer(); // http.Server sin escuchar; el estado vive en memoria por instancia
// ejecutado directamente: escucha en 127.0.0.1 y en PORT (o un puerto libre) e imprime la URL
```

- Solo `127.0.0.1`. Nunca `0.0.0.0`.
- Estáticos por **lista blanca con regex** (no por unión de rutas del cliente): `/`→`index.html`,
  `/live/<id>`→`live.html` solo si la cámara existe en el doble, y
  `^/(?:(?:js|css|icons)/[a-z0-9-]+\.(?:js|css|svg)|sw\.js|manifest\.webmanifest|index\.html|live\.html)$`.
  Todo lo demás 404 (incluidos `tests/`, `package.json`, `..` codificado).
- Tipos: `.html` `text/html; charset=utf-8`, `.js` `text/javascript; charset=utf-8`, `.css` `text/css; charset=utf-8`,
  `.svg` `image/svg+xml`, `.webmanifest` `application/manifest+json`.
- Cabeceras en toda respuesta: `Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self';
  img-src 'self'; connect-src 'self'; media-src 'self' blob:; manifest-src 'self'; worker-src 'self';
  frame-ancestors 'none'; base-uri 'none'; form-action 'self'`, `X-Content-Type-Options: nosniff`,
  `Referrer-Policy: no-referrer`, `Permissions-Policy: microphone=(self), camera=(), geolocation=()`.
- Al servir un estático pone `Set-Cookie: sentinel_csrf=<aleatorio por instancia>; Path=/; SameSite=Strict` (sin
  `HttpOnly`).
- `/pwa/*` en memoria, respuestas JSON con `Cache-Control: no-store`: `GET /pwa/state`; mutaciones con
  `X-Sentinel-CSRF` comparado en tiempo constante (`timingSafeEqual`) → 403 si falta o difiere; cuerpo máximo
  64 KiB → 413; `PUT /pwa/mode` (422 si el modo no vale); `POST /pwa/relays/<id>` (404 si no existe);
  `POST /pwa/phrases/<id>?camera=` (404 si frase o cámara no existen); `acquire` (422 datos inválidos, 404 cámara
  desconocida; sube la generación en 1 y pone `expires_at`); `release` (409 si la generación no es la vigente; si
  coincide, `idle` y generación + 1); `POST /pwa/live/<cam>/webrtc` (404 cámara, 415 si no es `application/sdp`,
  y **502** porque el doble no tiene go2rtc).
- Datos del doble: cámaras `porton` («Portón») y `patio`; relés `luz_patio` (toggle) y `sirena` (pulse); las tres
  frases de `docs/contracts/contratos.md:48-50`.

<!-- archivo: web/tests/dev-server.test.js -->
```js
import { test, before, after } from 'node:test';
import assert from 'node:assert/strict';
import { createDevServer } from './dev-server.mjs';
import { ApiError, createApi } from '../js/api.js';

let server;
let base;

before(async () => {
  server = createDevServer();
  await new Promise((resolve) => server.listen(0, '127.0.0.1', resolve));
  base = `http://127.0.0.1:${server.address().port}`;
});
after(() => new Promise((resolve) => server.close(resolve)));

const get = (path, init) => fetch(base + path, { redirect: 'manual', ...init });

/** El cliente real (js/api.js) hablando con el doble: fetch con base fija y tarro de cookies mínimo. */
async function client() {
  const first = await get('/');
  const cookie = first.headers.getSetCookie().map((c) => c.split(';')[0]).join('; ');
  await first.arrayBuffer();
  const api = createApi({
    fetch: (path, init) => fetch(base + path, { ...init, headers: { ...init.headers, Cookie: cookie } }),
    getCookie: () => cookie,
    timeoutMs: 2000,
  });
  return { api, cookie };
}

test('solo escucha en loopback', () => {
  assert.equal(server.address().address, '127.0.0.1');
});

test('sirve el shell con cabeceras de seguridad y la cookie CSRF legible por JS', async () => {
  const res = await get('/');
  assert.equal(res.status, 200);
  assert.match(res.headers.get('content-type'), /^text\/html/);
  const csp = res.headers.get('content-security-policy');
  for (const d of ["default-src 'self'", "script-src 'self'", "style-src 'self'", "connect-src 'self'", "frame-ancestors 'none'", "base-uri 'none'", "form-action 'self'"]) {
    assert.ok(csp.includes(d), `CSP sin ${d}`);
  }
  assert.doesNotMatch(csp, /unsafe-inline|unsafe-eval|\*/);
  assert.equal(res.headers.get('x-content-type-options'), 'nosniff');
  assert.equal(res.headers.get('referrer-policy'), 'no-referrer');
  assert.match(res.headers.get('permissions-policy'), /microphone=\(self\)/);
  const cookie = res.headers.getSetCookie().find((c) => c.startsWith('sentinel_csrf='));
  assert.ok(cookie, 'falta la cookie sentinel_csrf');
  assert.match(cookie, /Path=\//);
  assert.match(cookie, /SameSite=Strict/);
  assert.doesNotMatch(cookie, /HttpOnly/i, 'la PWA debe poder leerla');
  assert.match(await res.text(), /Mi Casa/);
});

test('rutas del contrato: / y /live/<cam> válidos; lo demás 404', async () => {
  const live = await get('/live/porton');
  assert.equal(live.status, 200);
  assert.match(await live.text(), /id="talk"/);
  for (const p of ['/live/NOPE', '/live/desconocida', '/live/porton/extra', '/nada.html']) {
    const r = await get(p);
    assert.equal(r.status, 404, p);
    await r.arrayBuffer();
  }
});

test('estáticos con tipo correcto; nunca tests/, package.json ni fuera de web/', async () => {
  const tipos = { '/js/api.js': /javascript/, '/css/app.css': /^text\/css/, '/manifest.webmanifest': /^application\/manifest\+json/, '/icons/icon.svg': /^image\/svg\+xml/, '/sw.js': /javascript/ };
  for (const [p, tipo] of Object.entries(tipos)) {
    const r = await get(p);
    assert.equal(r.status, 200, p);
    assert.match(r.headers.get('content-type'), tipo, p);
    await r.arrayBuffer();
  }
  for (const p of ['/tests/dev-server.mjs', '/tests/api.test.js', '/package.json', '/..%2f..%2fREADME.md', '/js/..%2f..%2f..%2fREADME.md', '/%2e%2e/%2e%2e/etc/passwd', '/js/', '/.gitignore']) {
    const r = await get(p);
    assert.equal(r.status, 404, p);
    await r.arrayBuffer();
  }
});

test('las mutaciones exigen X-Sentinel-CSRF igual a la cookie', async () => {
  const { cookie } = await client();
  const sin = await get('/pwa/mode', { method: 'PUT', headers: { Cookie: cookie, 'Content-Type': 'application/json' }, body: '{"mode":"home","by":"pwa"}' });
  assert.equal(sin.status, 403);
  const mala = await get('/pwa/mode', { method: 'PUT', headers: { Cookie: cookie, 'X-Sentinel-CSRF': 'otra', 'Content-Type': 'application/json' }, body: '{"mode":"home","by":"pwa"}' });
  assert.equal(mala.status, 403);
});

test('el cliente real recorre el contrato /pwa/* contra el doble', async () => {
  const { api } = await client();
  const s = await api.getState();
  assert.ok(s.cameras.some((c) => c.id === 'porton'));
  assert.ok(s.relays.some((r) => r.kind === 'pulse') && s.relays.some((r) => r.kind === 'toggle'));
  assert.ok(s.phrases.length >= 1);

  await api.setMode('night');
  assert.equal((await api.getState()).mode, 'night');

  await api.setRelay(s.relays.find((r) => r.kind === 'toggle').id, 'on');
  await api.setRelay(s.relays.find((r) => r.kind === 'pulse').id, null);
  await assert.rejects(api.setRelay('no_existe', 'on'), (e) => e instanceof ApiError && e.code === 'not_found');

  await api.sayPhrase(s.phrases[0].id, 'porton');
  await assert.rejects(api.sayPhrase('no_existe', 'porton'), (e) => e.code === 'not_found');

  const a = await api.acquireFloor('porton', 300);
  assert.equal(a.holder, 'owner');
  assert.equal(a.camera, 'porton');
  assert.ok(Date.parse(a.expires_at) > Date.now());
  assert.equal((await api.getState()).floor.generation, a.generation);
  const b = await api.acquireFloor('porton', 300);
  assert.ok(b.generation > a.generation, 'cada adquisición sube la generación');
  await assert.rejects(api.releaseFloor(a.generation), (e) => e.code === 'conflict');
  const libre = await api.releaseFloor(b.generation);
  assert.equal(libre.holder, 'idle');
  assert.ok(libre.generation > b.generation);

  await assert.rejects(api.acquireFloor('desconocida', 60), (e) => e.code === 'not_found');
});

test('WebRTC en el doble: valida y responde 502 (no hay go2rtc)', async () => {
  const { api, cookie } = await client();
  await assert.rejects(api.sendOffer('porton', 'v=0\r\n'), (e) => e.code === 'server' && e.status === 502);
  const csrf = /sentinel_csrf=([^;]+)/.exec(cookie)[1];
  const grande = await get('/pwa/live/porton/webrtc', { method: 'POST', headers: { Cookie: cookie, 'X-Sentinel-CSRF': csrf, 'Content-Type': 'application/sdp' }, body: 'v=0\r\n' + 'a'.repeat(70000) });
  assert.equal(grande.status, 413);
  const tipo = await get('/pwa/live/porton/webrtc', { method: 'POST', headers: { Cookie: cookie, 'X-Sentinel-CSRF': csrf, 'Content-Type': 'text/plain' }, body: 'v=0\r\n' });
  assert.equal(tipo.status, 415);
});

test('las respuestas /pwa/* no se pueden cachear', async () => {
  const r = await get('/pwa/state');
  assert.equal(r.headers.get('cache-control'), 'no-store');
  await r.arrayBuffer();
});
```

**Verificación:**

```bash
extraer web/tests/dev-server.test.js
bash $S/verificar.sh web 6 --rojo 'echo "90516daca882868ef0fc60967b8449c1c1ad58bed5024f3073a503039251d758  web/tests/dev-server.test.js" | sha256sum -c - && cd web && node --test tests/dev-server.test.js'
# … implementar web/tests/dev-server.mjs …
bash $S/verificar.sh web 6 'echo "90516daca882868ef0fc60967b8449c1c1ad58bed5024f3073a503039251d758  web/tests/dev-server.test.js" | sha256sum -c - && cd web && node --test "tests/*.test.js"'
```

Salida esperada en verde: `# tests 100`, `# pass 100`, `# fail 0`, `# cancelled 0`.

**Criterios de aceptación:** los 8 tests pasan; el doble no sirve nada fuera de la lista blanca; el cliente real
recorre todo el contrato `/pwa/*` contra él.

Commit: `git commit --only -- web/tests/dev-server.test.js web/tests/dev-server.mjs`.

## Verificación final

Desde la raíz del worktree, con todo commiteado:

```bash
bash $S/verificar.sh web final 'printf "%s\n" "4ec74f7fb2c63dc92a36ef3eeb1388d1a183c876637687610b0a8c53851c050c  web/tests/state.test.js" "50eb824eea114d5540ea127c8da4da564232897e3fd3e49b1b211acd233c27d4  web/tests/api.test.js" "8aaa94039389dc8219adaa95ea3eeda1bd022da5557f0223e9eedb895da02e10  web/tests/sdp.test.js" "d91c6978f06dcb547e0f3bfa5596d0f986bc21fcc642532908289f6c7cea4049  web/tests/ptt.test.js" "dcab1a5b8c21caf3d15741ce07fd87372c986696339865ebc9c95ccf3ea22854  web/tests/mic.test.js" "145ffa9b2d72a22e449db58a438903f2d26bca394fe3f0090d841c67120c7b29  web/tests/sw.test.js" "6bd4807f84a387e2c58b17c67db84bf32b3879770fb002d6cc6a5d35e165ce8e  web/tests/shell.test.js" "90516daca882868ef0fc60967b8449c1c1ad58bed5024f3073a503039251d758  web/tests/dev-server.test.js" | sha256sum -c -'
bash $S/verificar.sh web final 'cd web && node --test "tests/*.test.js"'
bash $S/verificar.sh web final 'test -z "$(git diff --name-only 87b36c2680dc HEAD | grep -v -E "^(web/|\.superpowers/)")"'
bash $S/verificar.sh web final 'test ! -e web/node_modules && test ! -e web/package-lock.json && test -z "$(git status --porcelain -- web)"'
bash $S/verificar.sh web final 'red-team-fuzzer .'
bash $S/verificar.sh web final 'universal-pattern-detector --with-semgrep .'
```

Esperado: todos con código 0; la suite completa `# pass 100`, `# fail 0`. Un hallazgo ALTO de un escáner (salida 1)
se corrige en el código, no se silencia. Los avisos BAJO descritos en «Patrones de diseño» no se atienden.

Revisión visual (la hace el orquestador, **no** es parte de la verificación obligatoria del constructor):
`cd web && PORT=8791 node tests/dev-server.mjs`, abrir `http://127.0.0.1:8791/` y `/live/porton`; capturas en
escritorio y móvil, claro y oscuro; recorrido completo por teclado; consola sin errores de CSP (el 502 de WebRTC
del doble es esperado).

## Fuera de alcance

- Cualquier archivo fuera de `web/` y de `.superpowers/minimax/web/`: nada en `docs/`, `services/`, `deploy/`,
  `config/`, `README.md` ni `.gitignore`. El contrato no se toca.
- El servidor real: rutas de estáticos, cabeceras CSP, cookie CSRF, sesión y canje de `?t=` son del carril `core`.
- E2E con navegador (Playwright) y prueba con cámara, go2rtc o micrófono reales: opcionales, no forman parte de este plan.
- Notificaciones push, modo sin conexión con datos, reproducción de clips o snapshots, historial de alertas,
  transcripciones, multiusuario, selector de tema manual.
- Íconos PNG / `apple-touch-icon` (el pedido fija íconos SVG; iOS no los usa para la pantalla de inicio).
- Subtítulos en vivo del audio de la cámara.
- Frameworks, bundlers, TypeScript, dependencias npm, CDN o fuentes remotas.
- `git push`, PR, merge o despliegue.

PLAN_LISTO
