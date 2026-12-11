# Revisión de otra casa — vp-sesion-fiscalizador (22480c28..c680005e)

- Cuenta: agy cuenta 2 (credencial propia de esa cuenta), invocación directa, repo en solo lectura (bwrap)
- Casa: Google Antigravity, modelo --model gemini-4-neon-high, ARQ_GEMINI_MUNI=1
- Fecha: 2026-12-07 00:35 -0300
- Plan: sha256 d859c2e6a7a1bba4

revisor=agy cuenta 2 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T00:29:23-03:00 contexto: git archive HEAD c680005e + .superpowers/minimax/vp-sesion-fiscalizador/diff-revision.patch .superpowers/minimax/vp-sesion-fiscalizador/plan.md
---
### Hallazgos de la revisión (`22480c28..c680005e`)

#### `[BLOQUEANTE]`

1. **[BLOQUEANTE] `visibilitychange` se suscribe en `window` en vez de `document` (listener muerto en navegadores reales)** — [sesion.js](file:///home/cesar/.cache/agy2.EosTCQ/app/src/lib/sesion.js#L232-L250), [AuthGuard.jsx](file:///home/cesar/.cache/agy2.EosTCQ/app/src/components/AuthGuard.jsx#L428-L435)
   - `vigilarFinDeDia` asigna `superficie = target ?? (typeof window === "undefined" ? null : window)` y registra `superficie.addEventListener("visibilitychange", revisar)` (sin `capture: true`). En producción `AuthGuard` no pasa `target`, así que se registra en `window`.
   - Según el estándar HTML (Page Visibility API), `visibilitychange` se despacha sobre `document` con `bubbles: false`. Un listener en fase de burbujeo sobre `window` **nunca se dispara** en Chrome, Safari/iOS ni Firefox.
   - Consecuencia: el comportamiento documentado en [sesion.js](file:///home/cesar/.cache/agy2.EosTCQ/app/src/lib/sesion.js#L241) (*«El intervalo se congela con el teléfono dormido: al volver a primer plano se revisa de inmediato»*) no funciona. Al despertar el teléfono tras la medianoche, el Fiscalizador puede operar hasta el siguiente tick de `setInterval` (30 s, o más si el SO difiere timers en la PWA).
   - **Test que no lo detecta:** [sesionDiaria.test.js](file:///home/cesar/.cache/agy2.EosTCQ/app/tests/unit/sesionDiaria.test.js#L17-L44) siempre inyecta un `target` falso y nunca despacha un evento `visibilitychange` real sobre `document`.
   - **Corrección sugerida:** suscribir y limpiar `visibilitychange` sobre `document` (con inyección opcional para pruebas) y añadir un test en `jsdom` que dispare `document.dispatchEvent(new Event("visibilitychange"))` tras pasar la medianoche.

---

#### `[MENOR]`

2. **[MENOR] Fuga de `setInterval` en `vigilarFinDeDia` si falla la instalación (y test que pasa pese a la fuga)** — [sesion.js](file:///home/cesar/.cache/agy2.EosTCQ/app/src/lib/sesion.js#L242-L250), [sesion.js](file:///home/cesar/.cache/agy2.EosTCQ/app/src/lib/sesion.js#L268-L275), [sesionDiaria.test.js](file:///home/cesar/.cache/agy2.EosTCQ/app/tests/unit/sesionDiaria.test.js#L135-L160)
   - En `vigilarFinDeDia`, `superficie.setInterval(revisar, AUTH_DAY_CHECK_INTERVAL_MS)` (L242) se ejecuta antes de `superficie.addEventListener("visibilitychange", revisar)` (L243) y `revisar()` (L244). Si L243 lanza (o si `onExpire()` lanza sincrónicamente en L244), `vigilarFinDeDia` sale por excepción sin devolver el limpiador: el `intervalo` queda fugado permanentemente y `.catch(porInactividad)` instala además `vigilarInactividad`.
   - Además, cuando `revisar()` vence normalmente (L236-L240), pone `detenido = true` pero no limpia `intervalo` ni el listener hasta que se invoque el limpiador.
   - **Test que pasa aunque el código fugue:** [sesionDiaria.test.js](file:///home/cesar/.cache/agy2.EosTCQ/app/tests/unit/sesionDiaria.test.js#L135-L160) solo avanza `AUTH_IDLE_TIMEOUT_MS + MIN` (antes de medianoche) y nunca comprueba `clearInterval` ni que `onFinDeDia` no se dispare después de `detener()`.

3. **[MENOR] Contrato de idempotencia roto en reintentos con la misma `idempotencyKey` para `cerrarSesiones`** — [adminGuardarUsuario.js](file:///home/cesar/.cache/agy2.EosTCQ/app/functions/src/usuarios/adminGuardarUsuario.js#L201-L210), [adminGuardarUsuario.js](file:///home/cesar/.cache/agy2.EosTCQ/app/functions/src/usuarios/adminGuardarUsuario.js#L232-L265)
   - En la transacción (L232-L233) `opRef` guarda `{ ok: true, accion: "cerrarSesiones", uid }` **sin** `sesionesCerradas`. Luego (L258-L262) `respuesta.sesionesCerradas = marcado` solo se asigna en memoria y no se persiste en `opRef`, y el bloque `if (respuesta.idempotentReplay)` (L239-L250) no contempla `cerrarSesiones` (a diferencia de `restablecerSegundoFactor` en L181-L188, L205-L208 y L246-L248).
   - Si un cliente o reintento de transporte reenvía la misma `idempotencyKey`, recibe `sesionesCerradas: undefined` (que el panel interpreta como error en [GestionUsuarios.jsx](file:///home/cesar/.cache/agy2.EosTCQ/app/src/components/GestionUsuarios.jsx#L528)), y si la primera llamada falló tras la transacción nunca reintenta la revocación en Auth. (El panel actual genera clave nueva por clic, lo que mitiga el reintento manual a costa de duplicar bitácora, tal como asumió el plan.)
   - **Test ausente:** [cerrarSesiones.test.js](file:///home/cesar/.cache/agy2.EosTCQ/app/functions/tests/unit/cerrarSesiones.test.js#L113-L137) no prueba el replay idempotente.

4. **[MENOR] Inconsistencia con `auth/user-not-found` entre revocación y `marcarSesionValidaDesde`** — [adminGuardarUsuario.js](file:///home/cesar/.cache/agy2.EosTCQ/app/functions/src/usuarios/adminGuardarUsuario.js#L259-L260), [sesionPropia.js](file:///home/cesar/.cache/agy2.EosTCQ/app/functions/src/usuarios/sesionPropia.js#L28-L30)
   - En L259 `intentarAuth` ignora `["auth/user-not-found"]` y devuelve `revocado = true`, pero acto seguido L260 llama a `marcarSesionValidaDesde`, que ejecuta `await auth.getUser(uid)` sin ignorar `auth/user-not-found`. Si existe ficha en Firestore sin cuenta en Auth, L260 falla, escribe un `warn` espurio (`usuario_marca_sesion_fallida`) y devuelve `sesionesCerradas: false`.

5. **[MENOR] Falta bloqueo sincrónico por `ref` y limpieza de `enviandoCierre` al cerrar el diálogo** — [GestionUsuarios.jsx](file:///home/cesar/.cache/agy2.EosTCQ/app/src/components/GestionUsuarios.jsx#L196-L197), [GestionUsuarios.jsx](file:///home/cesar/.cache/agy2.EosTCQ/app/src/components/GestionUsuarios.jsx#L476-L489), [GestionUsuarios.jsx](file:///home/cesar/.cache/agy2.EosTCQ/app/src/components/GestionUsuarios.jsx#L521-L538)
   - `confirmarCerrarSesiones` verifica el estado React `enviandoCierre` (L524) en lugar de un `useRef` (como sí hace `enviandoFactorRef` en L497-L498). Un doble clic rápido en «Cerrar sesiones» dentro de `ConfirmModal` antes del re-render puede disparar dos llamadas concurrentes con claves de idempotencia distintas y duplicar registros en `historial`.
   - `cerrarEdicion` (L476-L489) no restablece `enviandoCierre` ni controla `sesionEdicionRef` en el `finally` (L536): si se cierra el diálogo mientras la petición sigue en curso y se abre otro usuario, el botón aparece deshabilitado para ese otro usuario hasta que termine la petición anterior.

6. **[MENOR] Fallback a inactividad del Fiscalizador hereda una marca vieja en `localStorage` y puede cerrar de inmediato** — [sesion.js](file:///home/cesar/.cache/agy2.EosTCQ/app/src/lib/sesion.js#L261-L274), [AuthGuard.jsx](file:///home/cesar/.cache/agy2.EosTCQ/app/src/components/AuthGuard.jsx#L424-L435)
   - Mientras el Fiscalizador opera bajo `vigilarFinDeDia`, `CLAVE_ULTIMA_ACTIVIDAD` no se actualiza (queda fija en la hora del login). Si más de 60 min después falla `obtenerAuthTimeMs()` (p. ej., token expirado con mala señal al recargar la PWA), `vigilarSesion` cae a `vigilarInactividad`, que lee la marca vieja de `localStorage` y expira en `0 ms` en lugar de dar 60 min de gracia. Es conservador (falla cerrado), pero distinto de lo que prueba [sesionDiaria.test.js](file:///home/cesar/.cache/agy2.EosTCQ/app/tests/unit/sesionDiaria.test.js#L128-L133) (que pasa `almacen: null`).

7. **[MENOR] Aserciones débiles en tests nuevos (pasarían aunque hubiera regresiones)**
   - [cerrarSesiones.test.js](file:///home/cesar/.cache/agy2.EosTCQ/app/functions/tests/unit/cerrarSesiones.test.js#L130-L136): el test anuncia *«lo registra sin PII»*, pero solo usa `expect.objectContaining({ uid: "i1", codigoAuth: "auth/internal-error" })`; nunca verifica que `JSON.stringify(e.log.warn.mock.calls)` no contenga `fiscal@ejemplo.test` ni `Fiscal Sintético`. Tampoco hay test para fallo de `marcarSesionValidaDesde` con revocación exitosa ni para actor `devs` inactivo.
   - [sesionDiaria.test.js](file:///home/cesar/.cache/agy2.EosTCQ/app/tests/unit/sesionDiaria.test.js#L110-L116): avanza `31 * 1000` (más que `AUTH_DAY_CHECK_INTERVAL_MS = 30 s`), por lo que pasaría incluso si se borrara la llamada inmediata `revisar()` de [sesion.js](file:///home/cesar/.cache/agy2.EosTCQ/app/src/lib/sesion.js#L244).
   - [sesionCargaRol.test.js](file:///home/cesar/.cache/agy2.EosTCQ/app/tests/unit/sesionCargaRol.test.js#L59-L70): en el caso de `inspector` nunca verifica que `getIdTokenResult` se haya invocado ni que tras medianoche sí se llame a `signOut`; pasaría aunque `AuthGuard` dejara sin vigilancia al `inspector`.

8. **[MENOR] Desviaciones respecto a `plan.md` (dentro del alcance del cambio, pero no reflejadas en el plan)**
   - El diff añade la guarda `if (sessionState === ESTADOS_SESION.COMPROBANDO) return undefined;` + dependencia `sessionState` en [AuthGuard.jsx](file:///home/cesar/.cache/agy2.EosTCQ/app/src/components/AuthGuard.jsx#L425-L436) junto con [sesionCargaRol.test.js](file:///home/cesar/.cache/agy2.EosTCQ/app/tests/unit/sesionCargaRol.test.js#L1-L82), cambia el `.then(..., porInactividad)` a `.catch(porInactividad)` en [sesion.js](file:///home/cesar/.cache/agy2.EosTCQ/app/src/lib/sesion.js#L273-L274) con un test extra en [sesionDiaria.test.js](file:///home/cesar/.cache/agy2.EosTCQ/app/tests/unit/sesionDiaria.test.js#L135-L160), y corrige la ficha `FISCAL` agregando `email` en [cerrarSesiones.test.js](file:///home/cesar/.cache/agy2.EosTCQ/app/functions/tests/unit/cerrarSesiones.test.js#L52). Todas son correcciones legítimas (ronda r2) dentro del alcance; no se tocó ningún archivo prohibido (`firestore.rules`, `firebase.json`, `functions/src/index.js`, `permisos.js`, `.github`).

---

### Verificaciones sin hallazgos bloqueantes

- **Zona horaria `America/Santiago`, DST y medianoche ([sesion.js](file:///home/cesar/.cache/agy2.EosTCQ/app/src/lib/sesion.js#L201-L229)):** la búsqueda binaria sobre `Intl.DateTimeFormat(..., { timeZone: "America/Santiago" })` con cota de 26 h maneja correctamente días normales (verano UTC-3 e invierno UTC-4), el día de 25 h (4-abr-2026, incluida la hora 23 repetida) y el día de 23 h (6-sep-2026), sin depender de offsets fijos ni del formato textual de `en-CA`.
- **Seguridad del servidor ([adminGuardarUsuario.js](file:///home/cesar/.cache/agy2.EosTCQ/app/functions/src/usuarios/adminGuardarUsuario.js#L190-L293), [nucleo.js](file:///home/cesar/.cache/agy2.EosTCQ/app/functions/src/usuarios/nucleo.js#L130-L224)):** `cerrarSesiones` hereda `verificarSesionAdmin` (sesión, App Check y MFA), `exigirSesionVigente` del actor, validación estricta de campos (`uid` con `RE_ID`), autorización por `gestionar_usuarios` (solo `devs` activo en [permisos.js](file:///home/cesar/.cache/agy2.EosTCQ/app/functions/compartido/permisos.js#L91)), aislamiento por municipio (`municipioDe(actor) === municipioDe(objetivo)`), autoprotección (`actorUid === solicitud.uid`) y escritura de bitácora `usuario_sesiones_cerradas` (`escritor: "servidor"`, no falsificable por cliente) sin correo ni PII en logs ni secretos expuestos. Las copias en `app/functions/compartido/` coinciden byte a byte con `app/src/lib/`.

REVISION: OBJECIONES
--- rc=0
