# vp-sesion-fiscalizador-r3 — objeción bloqueante de la revisión Gemini (agy2 --model gemini-4-neon-high, 7-dic 00:35)

Worktree: ~/ai-worktrees/vp-sesion-fiscalizador, rama feature/claude-vp-sesion-fiscalizador-20261206 (PR #191). Base de esta ronda: c680005e.
La revisión está en ../vp-sesion-fiscalizador/revision-otra-casa.md.

Nota del arquitecto: el HTML Standard despacha `visibilitychange` en `document` con `bubbles: true`, y el padre de `Document` en el recorrido del evento es `Window`. Por eso, en un navegador moderno, el listener en `window` probablemente sí llega. Igual se pasa a `document`: es el objetivo canónico, elimina la duda en WebViews/PWA viejas de iOS y cuesta tres líneas.

## Diagnóstico

- app/src/lib/sesion.js:233 → `superficie = target ?? window`. En :243 y :248, `visibilitychange` se registra y se quita sobre `superficie` (`window` en producción).
- sesion.js:236-240: cuando `revisar()` vence, marca `detenido = true` pero no limpia el intervalo ni el listener. sesion.js:242-243: el `setInterval` se crea antes de `addEventListener`, así que si este lanza, el intervalo queda colgado.
- app/tests/unit/sesionDiaria.test.js siempre inyecta un `target` falso: ningún test despacha `visibilitychange` en `document`.

## Tarea 1 — `visibilitychange` en `document` y limpieza al vencer

En `vigilarFinDeDia` (sesion.js:~231-250):
- Agregar un parámetro opcional `documento` (por defecto `typeof document === "undefined" ? null : document`). Registrar y quitar `visibilitychange` en `documento`; si es null, no registrar.
- `target` sigue siendo la superficie de los timers (`setInterval`/`clearInterval`).
- Registrar el listener ANTES de crear el `setInterval`.
- Extraer una función `limpiar()` que haga `clearInterval` y `removeEventListener`. Se llama al vencer, en `revisar()` cuando `onExpire` se dispara (antes de llamarlo), y desde el limpiador que se devuelve. Tiene que ser idempotente.
- Si `vigilarSesion` reenvía `target` a `vigilarFinDeDia`, reenviar también `documento` cuando venga en los argumentos de inactividad. No cambiar la API de AuthGuard.

Tests de aceptación (en app/tests/unit/sesionDiaria.test.js, usando jsdom: si el archivo no corre en jsdom, crear app/tests/unit/sesionDiariaVisibilidad.test.js con `// @vitest-environment jsdom`):
1. **El aviso en `document` revisa al instante.** `vigilarFinDeDia` con `venceEn` en el pasado cercano respecto del `ahora` simulado, pero recién DESPUÉS de instalar: instalar con `ahora` antes del vencimiento, luego mover el reloj simulado más allá de `venceEn` sin avanzar los timers. Despachar `document.dispatchEvent(new Event("visibilitychange"))`: `onExpire` se llama exactamente 1 vez, sin avanzar timers. Rojo con el código actual (con `target` de timers falso y `documento` por defecto).
2. **Al vencer se limpia el intervalo.** Después de que `onExpire` se dispara, avanzar 10 × `AUTH_DAY_CHECK_INTERVAL_MS`: `onExpire` sigue en 1 llamada y el `clearInterval` del `target` simulado se llamó.
3. **El limpiador quita el listener.** Llamar al limpiador devuelto, despachar `visibilitychange` en `document` con la hora vencida: `onExpire` no se llama.
4. **Sesión de inspector en AuthGuard.** En app/tests/unit/sesionCargaRol.test.js, caso inspector: verificar que se invocó `getIdTokenResult` y que, al avanzar el reloj simulado más allá de las 23:59:59 de Santiago (más un tick del intervalo), `signOut` SÍ se llama con el mensaje de fin de jornada.

Verificación: `npm --prefix app exec -- vitest run tests/unit/sesionDiaria.test.js tests/unit/sesionCargaRol.test.js` (más sesionDiariaVisibilidad.test.js si se creó).

## Verificación final

- `npm --prefix app run test:unit`, en verde.
- `git diff --stat c680005e..HEAD` toca solo sesion.js y los tests. Nada en firestore.rules, firebase.json, functions, useAuth.js ni .github.

## Fuera de alcance

Los menores 3 a 8 de la revisión (idempotencia de `cerrarSesiones`, `user-not-found`, ref de doble clic, marca vieja sin red, aserciones de PII): anotados para después del release. Sin push, sin PR y sin merge.

PLAN_LISTO
