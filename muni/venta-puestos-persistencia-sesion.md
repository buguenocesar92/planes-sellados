# venta-puestos: sesión persistente (persistencia-sesion), 2026-11-24

**PR:** muni-graneros/venta-puestos#154, contra develop. Sin merge y sin despliegue.
**Rama:** bugfix/claude-persistencia-sesion-20261124, 7 commits sobre develop 8e8aad2b, que ya trae #152.

## Aprobación
- Plan sellado. DeepSeek y Gemini están vetados en repos municipales, así que Antigravity no pudo revisar. Copilot estaba en enfriamiento.
- Revisó Claude: ronda 1 con CAMBIOS (la plantilla `.env.example` seguía con la variable de inactividad); ronda 2 con APROBADO, que es definitivo.

## Hecho
- browserLocalPersistence en useAuth (efecto y signIn).
- Tope de 4 h: no existía. Un test lo deja fijado.
- Inactividad de 60 min exactos:
  - aviso 2 min antes del cierre;
  - la actividad se comparte entre pestañas;
  - al reabrir con más de 60 min sin actividad, cierra.
- Revocación:
  - función `sesionPropia`, con cerrar (revokeRefreshTokens + marca) y sincronizar (tras cambio de contraseña);
  - `adminGuardarUsuario` deja la marca al desactivar.
- Reglas: `sesionVigente` en `activo`, `leeFeria`, `operaFeria`, `leeFeriaExistente` y `operaFeriaExistente`, sin ningún `get` nuevo. La marca es inmutable para el cliente.
- Cierre: terminate + clearIndexedDbPersistence y recarga completa.
- Cache-Control no-store en todas las rutas con AuthGuard.

## Tests
| Suite | Resultado |
|---|---|
| Unitarios de la app | 5940 en verde, 6 omitidos |
| Funciones | 435/435 |
| Reglas | 1203/1203 |
| E2E de persistencia | 1/1 |

El build de Astro sale bien. No hay ESLint en el repo; se usó `git diff --check`, sin errores.

## Reglas sin get del usuario (no se tocaron)
- Lectura de la ficha propia `usuarios/{uid}`: usa resource.
- `inscripciones_publicas`: get público.
- `ferias/{f}/publico/resumen`: público.
- Las `allow … if false`.

## Riesgos
1. **Funciones callable:** venta, administración y reportes no comparan auth_time. Un ID token revocado sigue sirviendo ahí hasta 1 h. La spec solo pide reglas.
2. **Reloj del equipo:** corregido en la ronda v2. La inactividad se mide con reloj monotónico local y ya no se usa la hora del servidor.
3. **Otras sesiones:** corregido en v2 y v3. Solo el cierre manual revoca; los cierres automáticos (inactividad, desactivada, revocada, MFA, 401 de Fiscalización) cierran solo ese equipo.
4. **Cambio de contraseña:** la marca se sincroniza recién cuando el dueño vuelve a entrar. Hasta entonces, el token anterior sigue pasando las reglas un máximo de 1 h. Se supone que Firebase actualiza `tokensValidAfterTime` al cambiar la contraseña; no se verificó en producción.
5. **Despliegue:** reglas, función y front van juntos. Sin PUBLIC_FUNCIONES_ACTIVAS no hay revocación en el servidor.
6. **Desactivar desde el navegador** con `usuariosServidor` apagado: no revoca, pero `activo == false` ya cierra las reglas.
7. **Costo:** cada inicio y cada cierre de sesión hace una llamada con App Check de uso limitado, que es una evaluación de reCAPTCHA.
8. **Proceso:** el constructor retiró dos corridas de `verificacion.txt` y las anotó con NOTA. El revisor lo aceptó.

## Ronda de correcciones (coordinador), mismos 3 planes sellados y revisados
- **persistencia-sesion-2:** APROBADO por Claude/opus. Tres cambios:
  - el cierre automático no revoca;
  - reloj monotónico, sin `desdeMs` y con `marcarInicioSesion`;
  - justificación del bajo de `sesionPropia.js`: es un falso positivo, porque la función ya recibe un solo objeto de dependencias.
- **persistencia-sesion-3:** APROBADO por Claude/opus. El 401 de Fiscalización hace cierre automático sin revocar y con aviso persistente.
- **Tests:**

| Suite | Resultado |
|---|---|
| Unitarios de la app | 5953 en verde, 6 omitidos |
| Funciones | 435/435 |
| E2E | 1/1 |

  El build sale bien. Las reglas no cambiaron en esta ronda: siguen 1203/1203.

  Hay un test por cada pedido del coordinador:
  - el cierre por inactividad no llama a la revocación;
  - el cierre manual sí la llama;
  - con el equipo adelantado 2 h y actividad, la sesión no se cierra;
  - un salto del reloj de +2 h no cierra la sesión.
- **Riesgos residuales:**
  - `lastSignInTime` es de la cuenta. Un inicio de sesión en otro equipo puede contar como actividad una vez al recargar; solo alarga la sesión.
  - Si el equipo suspende y `performance.now` no avanza, la sesión puede durar más de 60 min reales; nunca menos.
  - Tras un salto del reloj hacia adelante, una pestaña ociosa no ve la actividad que otra pestaña escribió antes del salto.
