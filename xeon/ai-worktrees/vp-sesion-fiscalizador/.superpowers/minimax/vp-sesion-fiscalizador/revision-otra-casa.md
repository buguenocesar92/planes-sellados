# Revisión de otra casa — vp-sesion-fiscalizador (22480c28..7863d737)

- Cuenta: agy cuenta 2 (credencial propia de esa cuenta), invocación directa, repo en solo lectura (bwrap)
- Casa: Google Antigravity, modelo --model gemini-4-neon-high, ARQ_GEMINI_MUNI=1
- Fecha: 2026-12-07 00:57 -0300
- Plan: sha256 d859c2e6a7a1bba4

revisor=agy cuenta 2 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T00:49:44-03:00 contexto: git archive HEAD 7863d737 + .superpowers/minimax/vp-sesion-fiscalizador/diff-revision.patch .superpowers/minimax/vp-sesion-fiscalizador/plan.md
---
Revisión del diff `22480c28..7863d737` ([diff-revision.patch](file:///home/cesar/.cache/agy2.WGsBzP/.superpowers/minimax/vp-sesion-fiscalizador/diff-revision.patch)) contra [plan.md](file:///home/cesar/.cache/agy2.WGsBzP/.superpowers/minimax/vp-sesion-fiscalizador/plan.md) y el código actual en `HEAD`.

### Verificación general (seguridad, zona horaria y alcance)

- **Seguridad servidor**: `cerrarSesiones` hereda App Check (con consumo de token de un solo uso), MFA administrativo (`ADMIN_EXIGIR_MFA`, por defecto `true`), `exigirSesionVigente` del actor, validación estricta de forma (`CAMPOS_POR_ACCION` solo `uid` con `RE_ID`), autorización por `gestionar_usuarios` (solo `devs` activo), aislamiento por `municipioId` y bloqueo de autoprotección (`actorUid === solicitud.uid`) en [adminGuardarUsuario.js:199-214](file:///home/cesar/.cache/agy2.WGsBzP/app/functions/src/usuarios/adminGuardarUsuario.js#L199-L214) y [nucleo.js:197-211](file:///home/cesar/.cache/agy2.WGsBzP/app/functions/src/usuarios/nucleo.js#L197-L211). La bitácora `usuario_sesiones_cerradas` queda marcada `escritor: "servidor"` (inaceptable desde el navegador por reglas) y los logs no imprimen correo, nombre ni secretos.
- **Zona horaria `America/Santiago` / DST / medianoche**: la búsqueda binaria de [finDelDiaSantiago](file:///home/cesar/.cache/agy2.WGsBzP/app/src/lib/sesion.js#L213-L223) sobre `Intl.DateTimeFormat` con cota de 26 h maneja correctamente días de 24 h (verano/invierno), 25 h (atraso de abril, incluida la hora 23 repetida) y 23 h (adelanto de septiembre), así como la medianoche exacta.
- **Alcance**: no se tocó ningún archivo prohibido (`app/firestore.rules`, `app/firebase.json`, `.github/*`, `app/functions/src/index.js`, `app/src/lib/permisos.js`). Las copias en `app/functions/compartido/` coinciden con `app/src/lib/`. Las adiciones respecto al plan original (`r2` en [AuthGuard.jsx:425-427](file:///home/cesar/.cache/agy2.WGsBzP/app/src/components/AuthGuard.jsx#L425-L427) + [sesionCargaRol.test.js](file:///home/cesar/.cache/agy2.WGsBzP/app/tests/unit/sesionCargaRol.test.js) y `r3` en [sesion.js:235-263](file:///home/cesar/.cache/agy2.WGsBzP/app/src/lib/sesion.js#L235-L263) + [sesionDiariaVisibilidad.test.js](file:///home/cesar/.cache/agy2.WGsBzP/app/tests/unit/sesionDiariaVisibilidad.test.js)) corrigen bugs reales dentro del mismo alcance (`visibilitychange` en `document` en lugar de `window`, limpieza del intervalo al vencer y guarda de `COMPROBANDO` para evitar cierre prematuro del Fiscalizador al recargar).

---

### Hallazgos

No se encontraron hallazgos `[BLOQUEANTE]`.

1. **[MENOR] Contrato de `idempotentReplay` incompleto para `cerrarSesiones` en el servidor** — [adminGuardarUsuario.js:201-210](file:///home/cesar/.cache/agy2.WGsBzP/app/functions/src/usuarios/adminGuardarUsuario.js#L201-L210), [adminGuardarUsuario.js:232-234](file:///home/cesar/.cache/agy2.WGsBzP/app/functions/src/usuarios/adminGuardarUsuario.js#L232-L234), [adminGuardarUsuario.js:239-250](file:///home/cesar/.cache/agy2.WGsBzP/app/functions/src/usuarios/adminGuardarUsuario.js#L239-L250) y [adminGuardarUsuario.js:258-262](file:///home/cesar/.cache/agy2.WGsBzP/app/functions/src/usuarios/adminGuardarUsuario.js#L258-L262).
   - A diferencia de `eliminar` y `restablecerSegundoFactor`, `cerrarSesiones` no persiste `respuesta.sesionesCerradas` en `opRef` ni reintenta Auth/marca cuando llega un `idempotentReplay` con la misma `idempotencyKey`.
   - En la UI actual no impacta porque [GestionUsuarios.jsx:527](file:///home/cesar/.cache/agy2.WGsBzP/app/src/components/GestionUsuarios.jsx#L527) genera una clave nueva por pulsación (como diseñó el plan), pero cualquier reintento con la misma `idempotencyKey` devolvería `sesionesCerradas: undefined` (que el cliente interpretaría como error) y, si el primer intento falló tras la transacción, no reintentaría revocar las sesiones.

2. **[MENOR] `auth/user-not-found` ignorado en `revokeRefreshTokens` pero rechazado justo después en `marcarSesionValidaDesde`** — [adminGuardarUsuario.js:259-260](file:///home/cesar/.cache/agy2.WGsBzP/app/functions/src/usuarios/adminGuardarUsuario.js#L259-L260) y [sesionPropia.js:29](file:///home/cesar/.cache/agy2.WGsBzP/app/functions/src/usuarios/sesionPropia.js#L29).
   - La línea 259 ignora `["auth/user-not-found"]` (dejando `revocado = true`), pero la línea 260 llama a `marcarSesionValidaDesde`, que ejecuta `await auth.getUser(uid)` sin ignorar `auth/user-not-found`. Para una ficha sin cuenta de Auth, registra `usuario_marca_sesion_fallida` y responde `sesionesCerradas: false` en bucle aunque no exista ninguna sesión que revocar.

3. **[MENOR] Carrera de doble clic y estado `enviandoCierre` no reiniciado al cerrar el modal de edición** — [GestionUsuarios.jsx:196-197](file:///home/cesar/.cache/agy2.WGsBzP/app/src/components/GestionUsuarios.jsx#L196-L197), [GestionUsuarios.jsx:476-489](file:///home/cesar/.cache/agy2.WGsBzP/app/src/components/GestionUsuarios.jsx#L476-L489) y [GestionUsuarios.jsx:521-538](file:///home/cesar/.cache/agy2.WGsBzP/app/src/components/GestionUsuarios.jsx#L521-L538).
   - `confirmarCerrarSesiones` solo verifica el estado React `enviandoCierre` (sin un `useRef` síncrono como `enviandoFactorRef` en [GestionUsuarios.jsx:192-193](file:///home/cesar/.cache/agy2.WGsBzP/app/src/components/GestionUsuarios.jsx#L192-L193)). Un doble clic rápido sobre el botón de confirmación antes del re-render dispara dos llamadas simultáneas con dos `idempotencyKey` distintas, duplicando el evento en `historial`.
   - Además, `cerrarEdicion` no limpia `enviandoCierre` ni lo acota a `sesionEdicionRef.current`: si el operador cierra la edición mientras una revocación está en curso y abre otro usuario, el botón «Cerrar sesiones» aparece deshabilitado hasta que termine la llamada anterior.

4. **[MENOR] Mensaje genérico de autoprotección y ausencia de guarda de defensa en profundidad por rol destino en `cerrarSesiones`** — [nucleo.js:31](file:///home/cesar/.cache/agy2.WGsBzP/app/functions/src/usuarios/nucleo.js#L31) y [nucleo.js:208-219](file:///home/cesar/.cache/agy2.WGsBzP/app/functions/src/usuarios/nucleo.js#L208-L219).
   - Al intentar `cerrarSesiones` sobre la propia cuenta, se devuelve `MENSAJES_ADMIN.autoproteccion` (`"No puedes quitarte el rol de superadmin ni desactivar o eliminar tu propia cuenta."`), que no menciona el cierre de sesiones.
   - A diferencia de `restablecerSegundoFactor` ([nucleo.js:217](file:///home/cesar/.cache/agy2.WGsBzP/app/functions/src/usuarios/nucleo.js#L217)), no incluye defensa en profundidad por rol objetivo (`admin`/`devs`) en caso de que `gestionar_usuarios` se abra a `admin` en el futuro (hoy es inalcanzable porque `gestionar_usuarios` es exclusivo de `devs`).

5. **[MENOR] Casos de borde menores en `sesion.js`** — [sesion.js:226-229](file:///home/cesar/.cache/agy2.WGsBzP/app/src/lib/sesion.js#L226-L229), [sesion.js:259-260](file:///home/cesar/.cache/agy2.WGsBzP/app/src/lib/sesion.js#L259-L260) y [sesion.js:283](file:///home/cesar/.cache/agy2.WGsBzP/app/src/lib/sesion.js#L283).
   - `venceSesionDiaria` lanza `RangeError: Invalid time value` (en vez de devolver `null`) si recibe un número finito fuera del rango de `Date` (`> 8.64e15 - DIA_MAXIMO_MS`). En `vigilarSesion` queda absorbido por `.catch(porInactividad)`.
   - En `vigilarFinDeDia`, si `superficie.setInterval` lanzara tras registrar `visibilitychange`, el listener en `documento` quedaría sin remover; y en [sesion.js:283](file:///home/cesar/.cache/agy2.WGsBzP/app/src/lib/sesion.js#L283) el ternario `inactividad.documento ? ...` ignora un `documento: null` explícito y vuelve al `document` global.

6. **[MENOR] Aserciones de pruebas más débiles que su enunciado (pasarían con regresiones puntuales)** — [cerrarSesiones.test.js:130-136](file:///home/cesar/.cache/agy2.WGsBzP/app/functions/tests/unit/cerrarSesiones.test.js#L130-L136), [sesionDiaria.test.js:110-116](file:///home/cesar/.cache/agy2.WGsBzP/app/tests/unit/sesionDiaria.test.js#L110-L116) y [cerrarSesionesGestionUsuarios.test.js:72-79](file:///home/cesar/.cache/agy2.WGsBzP/app/tests/unit/cerrarSesionesGestionUsuarios.test.js#L72-L79).
   - En [cerrarSesiones.test.js:130-134](file:///home/cesar/.cache/agy2.WGsBzP/app/functions/tests/unit/cerrarSesiones.test.js#L130-L134), el test afirma `"lo registra sin PII"`, pero solo usa `expect.objectContaining({ uid: "i1", codigoAuth: "auth/internal-error" })`: pasaría incluso si `log.warn` incluyera `email` o `nombre` del usuario (se verificó manualmente que el código real no los registra). Tampoco hay tests para `idempotentReplay` ni para fallo de `marcarSesionValidaDesde` tras revocar.
   - En [sesionDiaria.test.js:110-116](file:///home/cesar/.cache/agy2.WGsBzP/app/tests/unit/sesionDiaria.test.js#L110-L116), avanzar `31 * 1000` ms supera el intervalo de 30 s, por lo que el test pasaría aunque se eliminara la comprobación inmediata al montar (`revisar()` en [sesion.js:261](file:///home/cesar/.cache/agy2.WGsBzP/app/src/lib/sesion.js#L261)).
   - En [cerrarSesionesGestionUsuarios.test.js:72-79](file:///home/cesar/.cache/agy2.WGsBzP/app/tests/unit/cerrarSesionesGestionUsuarios.test.js#L72-L79), no se comprueba que el aviso sea de tipo error ni el comportamiento ante doble clic en vuelo o rechazo de `llamarFuncion`.

REVISION: APROBADO
--- rc=0
