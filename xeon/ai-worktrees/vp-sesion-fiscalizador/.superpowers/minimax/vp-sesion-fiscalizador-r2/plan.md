# vp-sesion-fiscalizador-r2 — corrección de la objeción bloqueante de la revisión de otra casa (agy cuenta 2, 7-dic)

Repo: venta-puestos. Worktree: ~/ai-worktrees/vp-sesion-fiscalizador, rama feature/claude-vp-sesion-fiscalizador-20261206 (PR #191). Base de esta ronda: 44963dc0.
La revisión está en ../vp-sesion-fiscalizador/revision-otra-casa.md. Esta ronda corrige el hallazgo 1 [BLOQUEANTE] y los menores 2 y 9a. Nada más.

## Diagnóstico

- app/src/hooks/useAuth.js:109-113 publica `user` con `rol=null` y `sessionState=COMPROBANDO`, y el rol real llega en :147, después de `await getDoc` y de `confirmarRequiereMfaOperador`.
- app/src/components/AuthGuard.jsx:420-433: el efecto llama a `vigilarSesion({ rol, ... })` en cuanto existe `user?.uid`, con `rol === null` → `vigilarSesion` (app/src/lib/sesion.js:258) instala `vigilarInactividad`. Esta hereda la marca `vp_ultima_actividad` de localStorage. Si tiene más de 60 min, agenda `setTimeout(…, 0)` y cierra la sesión del inspector antes de que llegue su rol. Pasa en cada recarga o reapertura de la PWA pasada una hora del login.
- app/src/lib/sesion.js:264-272: `porInactividad` es el `onRejected` del mismo `.then`. Una excepción dentro del `onFulfilled` (`venceSesionDiaria`/`vigilarFinDeDia`) no lo alcanza y deja al inspector sin ninguna vigilancia.
- app/functions/tests/unit/cerrarSesiones.test.js:232: `not.toContain("fiscal@")` pasa siempre porque el fixture `FISCAL` (:156) no tiene `email`.

## Tarea 1 — no vigilar mientras la sesión se comprueba

Cambio en AuthGuard.jsx, en el efecto de las líneas 420-433:
- Tomar `sessionState` del `useAuth()` (ya está desestructurado en :397).
- Justo después de `marcarInicioSesion(...)`, agregar `if (sessionState === ESTADOS_SESION.COMPROBANDO) return undefined;`.
- Agregar `sessionState` a las dependencias del efecto. Si `ESTADOS_SESION` no está importado en AuthGuard, importarlo del mismo módulo que ya usa `cerrarPor`.
- No tocar useAuth.js.

Tests de aceptación: un test nuevo, app/tests/unit/sesionCargaRol.test.js. Seguir el patrón de mocks de useAuth/firebase de app/tests/unit/avisoInactividad.test.js (leerlo primero) y usar timers falsos de vitest.
1. **El inspector no cae al recargar.** Montar AuthGuard con un useAuth simulado que entrega `user` con uid, `rol: null` y `sessionState: COMPROBANDO`. En localStorage, `vp_ultima_actividad` (la clave real que usa sesion.js; verificarla en el código) con una marca de hace 2 horas y la misma `marcaLogin` que calcula AuthGuard, para que `marcarInicioSesion` no la reinicie. Avanzar 1 s: `signOut` no se llamó. Volver a renderizar con `rol: "inspector"` y `sessionState: AUTENTICADA`, con `getIdTokenResult` simulado que devuelve un `authTime` de hoy (America/Santiago, 10:00). Avanzar 5 s: `signOut` sigue sin llamarse.
2. **Regresión, rol no inspector.** El mismo escenario con `rol: "admin"` al terminar la comprobación y la marca de hace 2 horas: `signOut` se llama (sigue el cierre por inactividad de 60 min).
3. **Rojo antes del cambio.** Con el cambio revertido, el test 1 tiene que fallar. Dejar la evidencia con `verificar.sh --rojo`.

Verificación: `npm --prefix app run test:unit -- tests/unit/sesionCargaRol.test.js tests/unit/avisoInactividad.test.js tests/unit/sesionDiaria.test.js`

## Tarea 2 — un error al instalar el tope diario cae a inactividad

En sesion.js:264-272, reemplazar `.then(onFulfilled, porInactividad)` por `.then(onFulfilled).catch(porInactividad)`.

Test de aceptación, nuevo caso en app/tests/unit/sesionDiaria.test.js: `vigilarSesion` con `rol: "inspector"` y `obtenerAuthTimeMs` que resuelve un valor válido, pero con `ahora` o un stub tal que `vigilarFinDeDia` lance (por ejemplo, `target` sin `addEventListener` si eso hace lanzar; si no, mockear `venceSesionDiaria` con `vi.spyOn` sobre el módulo, como permita el diseño actual). Esperar que se instale la vigilancia de inactividad: avanzar más de 60 min y `onExpire` se llama. Rojo antes del cambio.

Verificación: `npm --prefix app run test:unit -- tests/unit/sesionDiaria.test.js`

## Tarea 3 — test de cerrarSesiones que pasaba siempre

En app/functions/tests/unit/cerrarSesiones.test.js, darle al fixture `FISCAL` un `email` ficticio (`fiscal@ejemplo.test`) para que la aserción `not.toContain("fiscal@")` de la línea 232 compruebe algo de verdad. Si al hacerlo el test falla, NO tocar el código de producción: reportarlo.

Verificación: `npm --prefix app/functions run test:unit -- tests/unit/cerrarSesiones.test.js`

## Verificación final

- `npm --prefix app run test:unit` (suite completa) y `npm --prefix app/functions run test:unit`, en verde.
- `git diff 44963dc0..HEAD --stat` toca solo AuthGuard.jsx, sesion.js, los tests nuevos y modificados. No toca firestore.rules, firebase.json, functions/index.js, useAuth.js ni .github.

## Fuera de alcance

Los hallazgos menores 3 a 8 y 10 de la revisión: anotados para una ronda posterior. Sin push, sin PR y sin merge: eso lo hace el arquitecto.

PLAN_LISTO
