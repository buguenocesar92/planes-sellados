# Plan webmic: el micrófono de la PWA no se corta solo ni queda mudo con el piso tomado

## Diagnóstico

Auditoría del 23-nov (18:30) sobre develop `feffa42`; los puntos 1 y 2 se reprodujeron ejecutando el `mic.js` real
con dobles mínimos.

- `web/js/mic.js:158-179` (`renew`) y `:341-352` (`syncFloor`): `renew()` vuelve a llamar a `api.acquireFloor`, y
  core sube la generación en cada toma (`services/core/src/sentinel_core/floor.py`). Si el sondeo de 2 s lee esa
  generación nueva antes de que llegue la respuesta de `acquireFloor`, `syncFloor` ve `generation` mayor que la
  local y la toma como ajena: apaga la pista y avisa «Perdiste el piso». Después `renew()` encuentra
  `hasFloor === false` y **libera** la generación renovada, que era suya. A los ~4,5 min de hablar, a César se le
  corta el micrófono y el bot vuelve a hablar.
- `web/js/mic.js:361-364` (`startTalking`): `if (pending) return pending;` sale antes de `talking = true`. En la
  primera pulsación aparece el permiso del micrófono (provoca `blur` → `stopTalking`); César vuelve a presionar y
  mantiene, el piso se toma (el bot queda mudo y se renueva sin fin), pero la pista queda apagada.
- `web/js/app-live.js:142-192` (`conectar`) y `:273` (botón «Volver a conectar»): el botón sigue pulsable mientras
  conecta. Con dos toques, el segundo cierra el `pc` del primero; el `catch` del primero llama a `cerrarConexion()`
  sobre el `pc` global, que ya es el del segundo: error visible, botones habilitados y un `mic` atado a una conexión
  cerrada.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: tres guardas de concurrencia en módulos existentes.

## Tarea 1: la renovación del piso no compite con el sondeo

Archivos: `web/js/mic.js`, `web/tests/mic.test.js` (usar `harness`, `deferred`, `fakeTrack` del archivo).

Contrato:
- `mic.js` guarda `renewing` (booleano) mientras hay un `acquireFloor` de renovación en vuelo.
- `syncFloor(floor)` con `renewing === true` y lectura `holder === 'owner'` **no** quita el piso (la generación
  nueva puede ser la de la propia renovación). Cualquier otra lectura (holder `bot` o `idle`) sí lo quita, como hoy.
- Al resolverse la renovación, la generación local pasa a la devuelta; la siguiente lectura del sondeo se evalúa
  con la regla de siempre.
- Si `renew` falla, `renewing` vuelve a `false` (en `finally`).

Tests (aserciones obligatorias):

```js
test('renovación en vuelo: una lectura owner con generación nueva no corta el micrófono', async () => {
  // armar con harness: tomar el piso (generación 1) con la pista encendida; capturar el temporizador de
  // renovación y dispararlo; acquireFloor de la renovación queda en un deferred.
  // h.mic.syncFloor({ holder: 'owner', generation: 2, camera: 'entrada', expires_at: <futuro> });
  // resolver el deferred con { holder: 'owner', generation: 2, ... }.
  // assert.equal(h.mic.state.hasFloor, true);
  // assert.equal(track.enabled, true);
  // assert.deepEqual(llamadas a releaseFloor, []);
});

test('renovación en vuelo: una lectura bot sí quita el piso', async () => {
  // igual, pero syncFloor({ holder: 'bot', generation: 2, ... }) → hasFloor false y pista apagada
});
```

Verificación:
- Rojo: `bash $S/verificar.sh webmic 1 --rojo 'cd web && node --test tests/mic.test.js'`
- Verde: `bash $S/verificar.sh webmic 1 'cd web && npm test'`

## Tarea 2: volver a presionar mientras se toma el piso transmite

Archivos: `web/js/mic.js`, `web/tests/mic.test.js`.

Contrato:
- `startTalking()` con una toma en vuelo (`pending`) pone `talking = true`, limpia `error`/`notice`, aplica el
  invariante y notifica, y devuelve la misma promesa (no pide otro micrófono ni otro piso).
- Al terminar la toma, la pista queda encendida si y solo si la **última** intención fue hablar (`talking`).
- El test existente «dos startTalking simultáneos comparten una sola petición de micrófono y de piso» y
  «carrera: soltar antes de que llegue el piso deja la pista apagada» siguen verdes.

Tests:

```js
test('presionar, soltar y volver a presionar antes del piso deja la pista encendida', async () => {
  // acquireFloor en deferred; mic.startTalking(); await tick; mic.stopTalking(); mic.startTalking();
  // resolver el piso; await la promesa
  // assert.equal(h.mic.state.talking, true); assert.equal(track.enabled, true);
  // getUserMedia y acquireFloor llamados una sola vez
});
```

Verificación:
- Rojo: `bash $S/verificar.sh webmic 2 --rojo 'cd web && node --test tests/mic.test.js'`
- Verde: `bash $S/verificar.sh webmic 2 'cd web && npm test'`

## Tarea 3: «Volver a conectar» no abre dos conexiones a la vez

Archivos: `web/js/app-live.js`, `web/tests/app-live.test.js` (usar `cargar`, `esperar`, `evento` y el DOM falso
del archivo).

Contrato:
- `conectar()` lleva un número de intento (`intento += 1` al empezar). Mientras conecta, el botón «Volver a
  conectar» queda `disabled` (y vuelve a habilitarse si el intento falla). Una segunda llamada mientras hay una en
  curso devuelve la misma promesa y no crea otro `RTCPeerConnection`.
- Un intento que ya no es el vigente no toca el estado global en su `catch` ni en su éxito: cierra **su propia**
  conexión y sale.
- El foco no se pierde en `<body>`: si «Volver a conectar» tenía el foco cuando se deshabilita, se conserva la
  regla actual (al conectar, el foco pasa al botón de hablar; al fallar, vuelve a «Volver a conectar»).

Tests:

```js
test('dos clics seguidos en «Volver a conectar» abren una sola conexión', async () => {
  // cargar con webrtc lento (o un doble de connect en deferred); provocar un fallo para que aparezca reconnect;
  // dos clicks seguidos; resolver; contar RTCPeerConnection creados después de los clics === 1;
  // sin error visible; botón de hablar habilitado
});

test('mientras conecta, «Volver a conectar» está deshabilitado', async () => {
  // tras el clic y antes de resolver: reconnect.disabled === true
});
```

(Adaptar a la forma real del DOM falso y del doble de `RTCPeerConnection` del archivo.)

Verificación:
- Rojo: `bash $S/verificar.sh webmic 3 --rojo 'cd web && node --test tests/app-live.test.js'`
- Verde: `bash $S/verificar.sh webmic 3 'cd web && npm test'`

## Verificación final

- `bash $S/verificar.sh webmic final 'cd web && npm test'`
- `bash $S/verificar.sh webmic final 'red-team-fuzzer .'`
- `bash $S/verificar.sh webmic final 'universal-pattern-detector --with-semgrep .'`

Commits por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- E2E con Playwright en navegador real (carril aparte).
- Cambios en core (la generación sube en cada toma; no se toca).
- CSS, textos y estructura de `live.html` salvo lo que pida el estado `disabled`.

PLAN_LISTO
