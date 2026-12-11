# Revisión de otra casa — vp-sesion-fiscalizador (22480c28..44963dc0)

- Cuenta: agy cuenta 2 (credencial propia de esa cuenta), invocación directa, repo en solo lectura (bwrap)
- Casa: Google Antigravity / Gemini, ARQ_GEMINI_MUNI=1 — no Claude
- Fecha: 2026-12-07 00:03 -0300
- Plan: sha256 d859c2e6a7a1bba4

revisor=agy cuenta 2 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T00:00:27-03:00 contexto: git archive HEAD 44963dc0 + .superpowers/minimax/vp-sesion-fiscalizador/diff-revision.patch .superpowers/minimax/vp-sesion-fiscalizador/plan.md
---
Voy a leer el plan y el diff primero.
El diff calza casi literalmente con el plan. Ahora verifico contra el código real: servidor (autorización, bitácora, revocación) y cliente (vigilancia).
La terminal no está disponible; uso lectura de archivos.
Servidor revisado. Ahora el cliente: `sesion.js` completo, `AuthGuard.jsx` y `sesionPropia.js`.
Hallazgo importante en ciernes: `useAuth` publica `user` antes que `rol` (`useAuth.js:109,113` vs `:147`). Verifico el contexto del botón y `ConfirmModal`.
Revisé el diff contra el plan y contra el código de HEAD. La terminal no funcionó (`fork/exec … operation not permitted`), así que no corrí los tests. Todo lo que sigue sale de leer el código. El diff calza con el plan casi literalmente y no toca nada fuera de su alcance: `firestore.rules`, `index.js`, `firebase.json`, `permisos.js` y los workflows quedan iguales. Pero el plan arrastra un bug de integración que los tests no detectan.

## Hallazgos

**[BLOQUEANTE] 1. El Fiscalizador queda fuera "por inactividad" al recargar o reabrir la app una hora después de iniciar sesión.** Esto rompe el objetivo 1 del plan.
- **Orden de carga:** `useAuth` entrega `user` antes que `rol`. Publica el usuario y limpia el rol a `null` ([useAuth.js:109-113](file:///home/cesar/.cache/agy2.kCWyuY/app/src/hooks/useAuth.js#L109-L113)). El rol real llega recién después de `await getDoc` y `confirmarRequiereMfaOperador` ([useAuth.js:118](file:///home/cesar/.cache/agy2.kCWyuY/app/src/hooks/useAuth.js#L118), [:137](file:///home/cesar/.cache/agy2.kCWyuY/app/src/hooks/useAuth.js#L137), [:147](file:///home/cesar/.cache/agy2.kCWyuY/app/src/hooks/useAuth.js#L147)).
- **Arranque con rol nulo:** el efecto de [AuthGuard.jsx:420-433](file:///home/cesar/.cache/agy2.kCWyuY/app/src/components/AuthGuard.jsx#L420-L433) corre antes del `if (loading)`. Con `rol === null`, `vigilarSesion` instala `vigilarInactividad` ([sesion.js:466](file:///home/cesar/.cache/agy2.kCWyuY/app/src/lib/sesion.js#L466)).
- **Marca vieja:** `vigilarInactividad` hereda la marca `vp_ultima_actividad` de localStorage ([sesion.js:94-107](file:///home/cesar/.cache/agy2.kCWyuY/app/src/lib/sesion.js#L94-L107)). Para el inspector esa marca ya no se actualiza nunca: solo la escribe `marcarInicioSesion` en el primer login ([sesion.js:172-176](file:///home/cesar/.cache/agy2.kCWyuY/app/src/lib/sesion.js#L172-L176)), y `vigilarFinDeDia` no escribe nada.
- **Resultado:** pasada una hora desde el login, `programar()` agenda `setTimeout(…, 0)` ([sesion.js:111-112](file:///home/cesar/.cache/agy2.kCWyuY/app/src/lib/sesion.js#L111-L112)). Ese timeout se dispara antes de que vuelva el `getDoc`, y `alVencer` llama a `onExpire` ([sesion.js:129-131](file:///home/cesar/.cache/agy2.kCWyuY/app/src/lib/sesion.js#L129-L131)), que cierra la sesión.
- **Frecuencia:** AuthGuard es una isla de Astro con `client="load"` ([AuthGuard.jsx:24](file:///home/cesar/.cache/agy2.kCWyuY/app/src/components/AuthGuard.jsx#L24)). Cada recarga, navegación o reapertura de la PWA lo vuelve a montar, así que es justo el caso del teléfono en el bolsillo.
- **Corrección sugerida:** no instalar ninguna vigilancia mientras `sessionState === COMPROBANDO` o `rol` no esté resuelto. Otra opción es que `vigilarSesion` trate `rol == null` como "esperar".
- **Test que falta:** uno de AuthGuard que simule el paso de `rol: null` a `"inspector"` con una marca de hace más de 60 min.

**[MENOR] 2. Si algo falla al instalar la vigilancia diaria, el inspector se queda sin ningún tope.** En [sesion.js:474-480](file:///home/cesar/.cache/agy2.kCWyuY/app/src/lib/sesion.js#L474-L480), `porInactividad` es el `onRejected` del mismo `.then`. Si `venceSesionDiaria`/`Intl` o `vigilarFinDeDia` lanzan dentro del `onFulfilled`, el error no llega ahí: queda como rechazo no manejado y no se instala ninguna vigilancia. Conviene `.then(...).catch(porInactividad)`.

**[MENOR] 3. Sin red, el inspector cae a los 60 min de inactividad y no se vuelve a intentar.** Si `getIdTokenResult()` falla (token vencido sin señal en terreno), [sesion.js:469-471](file:///home/cesar/.cache/agy2.kCWyuY/app/src/lib/sesion.js#L469-L471) pasa a 60 min de inactividad y no reintenta leer `authTime` cuando vuelve la conexión. Es restrictivo, que está bien, pero contradice el objetivo en zonas de mala señal.

**[MENOR] 4. El tope de medianoche se aplica solo en el cliente.** Usa `Date.now()` del equipo ([sesion.js:440-447](file:///home/cesar/.cache/agy2.kCWyuY/app/src/lib/sesion.js#L440-L447)). El plan lo acepta (riesgo 2, fuera de alcance) y lo dejo anotado. Un tzdata viejo en el teléfono (Chile cambió sus reglas en 2022) puede correr el vencimiento una hora los días de cambio de horario. El cálculo por bisección y los casos de 23 h y 25 h en sí están bien.

**[MENOR] 5. `cerrarSesiones` se salta la defensa en profundidad de roles.** El early-return de [nucleo.js:208-211](file:///home/cesar/.cache/agy2.kCWyuY/app/functions/src/usuarios/nucleo.js#L208-L211) omite el equivalente de `ROLES_SEGUNDO_FACTOR_SOLO_DEVS` ([nucleo.js:217](file:///home/cesar/.cache/agy2.kCWyuY/app/functions/src/usuarios/nucleo.js#L217)). Hoy no se puede explotar, porque `gestionar_usuarios` es solo de `devs`. Si mañana se abre a `admin`, un admin podría cerrar las sesiones de un `devs`. Además, la autoprotección devuelve un mensaje genérico ("No puedes quitarte el rol de superadmin…", [nucleo.js:31](file:///home/cesar/.cache/agy2.kCWyuY/app/functions/src/usuarios/nucleo.js#L31)) que no corresponde a esta acción.

**[MENOR] 6. La idempotencia de `cerrarSesiones` está incompleta.**
- El resultado `sesionesCerradas` no se guarda en `operaciones_admin` (compárese con [adminGuardarUsuario.js:186](file:///home/cesar/.cache/agy2.kCWyuY/app/functions/src/usuarios/adminGuardarUsuario.js#L186)).
- Un reintento con la misma clave devuelve la respuesta sin ese campo y no vuelve a revocar ([adminGuardarUsuario.js:239-250](file:///home/cesar/.cache/agy2.kCWyuY/app/functions/src/usuarios/adminGuardarUsuario.js#L239-L250)). El panel lo mostraría como error aunque se haya revocado.
- El impacto es bajo porque el panel genera una clave nueva en cada pulsación.

**[MENOR] 7. La bitácora puede registrar algo que no pasó.** Se escribe "Sesiones del usuario cerradas" antes de llamar a Auth ([adminGuardarUsuario.js:228-231](file:///home/cesar/.cache/agy2.kCWyuY/app/functions/src/usuarios/adminGuardarUsuario.js#L228-L231) frente a [:258-262](file:///home/cesar/.cache/agy2.kCWyuY/app/functions/src/usuarios/adminGuardarUsuario.js#L258-L262)). Si la revocación falla, la auditoría afirma algo falso y el fallo queda solo en el log. El plan lo acepta (riesgo 4).

**[MENOR] 8. Un usuario con ficha pero sin cuenta de Auth da error en el panel.** El `user-not-found` de `revokeRefreshTokens` se ignora, pero `marcarSesionValidaDesde` llama a `auth.getUser` ([sesionPropia.js:29](file:///home/cesar/.cache/agy2.kCWyuY/app/functions/src/usuarios/sesionPropia.js#L29)), que vuelve a fallar. Resultado: `sesionesCerradas: false` y el panel muestra error.

**[MENOR] 9. Hay tests que pasarían aunque el código estuviera mal.**
- `not.toContain("fiscal@")` ([cerrarSesiones.test.js:232](file:///home/cesar/.cache/agy2.kCWyuY/app/functions/tests/unit/cerrarSesiones.test.js#L232)) pasa siempre, porque el `FISCAL` del fixture no tiene `email` ([:156](file:///home/cesar/.cache/agy2.kCWyuY/app/functions/tests/unit/cerrarSesiones.test.js#L156)).
- Ningún test cubre la conexión en AuthGuard: el `Date.parse(authTime)` de [AuthGuard.jsx:427](file:///home/cesar/.cache/agy2.kCWyuY/app/src/components/AuthGuard.jsx#L427), el cambio de `rol` ni el hallazgo 1.
- No hay test con un objetivo `devs`/`admin` para `cerrarSesiones`.

**[MENOR] 10. Comentarios y textos desactualizados o que se contradicen.**
- [sesionPropia.js:5](file:///home/cesar/.cache/agy2.kCWyuY/app/functions/src/usuarios/sesionPropia.js#L5) sigue diciendo que la marca se escribe "solo al desactivar".
- En [GestionUsuarios.jsx:1587](file:///home/cesar/.cache/agy2.kCWyuY/app/src/components/GestionUsuarios.jsx#L1587) el texto de ayuda dice "con su contraseña", mientras el modal dice "contraseña y su segundo factor".

**Sin hallazgos en:**
- **Autorización en el servidor:** permiso `gestionar_usuarios`, mismo municipio, no sobre la propia cuenta, App Check y MFA heredados, `exigirSesionVigente`.
- **Datos personales:** los logs llevan solo uids y códigos.
- **Inyección:** el nombre se interpola como texto de React.
- **Secretos:** no vi ninguno en el diff.
- **Botón del panel:** solo aparece con `usuarioEditando.id !== user?.uid` ([GestionUsuarios.jsx:1563](file:///home/cesar/.cache/agy2.kCWyuY/app/src/components/GestionUsuarios.jsx#L1563)), y el servidor lo vuelve a comprobar.

REVISION: OBJECIONES
--- rc=0
