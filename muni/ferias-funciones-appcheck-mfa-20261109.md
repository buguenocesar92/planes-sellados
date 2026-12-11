# ferias-graneros: Cloud Functions con 401 por App Check y MFA apagada (9-nov-2026)

Proyecto Firebase `ferias-graneros`. Sin llaves ni valores de entorno. Auditoría de MFA completa: `/tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/mfa-auditoria.md`.

## Qué se pidió
Revisar por qué las funciones del panel de ventas fallaban y auditar si la MFA se exigía de verdad.

## Diagnóstico
1. **401 en todas las llamadas desde el 8-nov 01:47.** `firebaseappcheck.appCheckTokens.verify` estaba denegado a la cuenta de servicio `806399320643-compute@developer.gserviceaccount.com`, que tenía solo `roles/editor` (no incluye ese permiso). Las funciones no podían verificar los tokens de App Check y respondían 401.
2. **`EXIGIR_MFA` en `false` en producción.** El workflow `ci-cd.yml` (L458-480 según la auditoría) usa `EXIGIR_MFA=$FUNCIONES_EXIGIR_MFA` con default `'false'`, y esa variable de GitHub nunca existió. Las funciones administrativas «generales» (`opcionesAdmin`, default true en código) quedaron con MFA apagada. Las variables `FUNCIONES_ADMIN_/VENTAS_/REPORTES_EXIGIR_MFA` sí estaban en `true`.
3. Del lado API y panel la MFA sí se exigía en servidor: `ApiAuthenticationController::exchange` responde 403 `mfa_requerida` si el ID token no trae segundo factor (`ferias.exigir_mfa_api` true, ventana 720 min).

## Qué se cambió
- IAM del proyecto: a la cuenta de servicio de cómputo se le dio `roles/firebaseappcheck.tokenVerifier`.
- Variable de GitHub `FUNCIONES_EXIGIR_MFA` definida en `true`.
- `firebase deploy` saltó las funciones «sin cambios», así que se parchó `serviceConfig.environmentVariables.EXIGIR_MFA=true` en las **10 funciones** con la API de Cloud Functions v2. Todas quedaron ACTIVE.

## Verificación
- Hecha: las 10 funciones en estado ACTIVE con el entorno parchado; el permiso IAM aplicado.
- **No hecha:** una prueba real de crear un usuario (con MFA) tras el cambio. Pendiente de confirmar.

## Estado en producción
Funciones aceptando App Check y con MFA exigida (según la API de configuración, no según una llamada real).

## Pendientes
- Prueba real: crear un usuario desde el panel y confirmar que ya no da 401 y que pide segundo factor.
- Auditoría de cuentas (11 en Auth, 6 con ficha): de 5 operativas, 2 tienen factor TOTP; faltan la cuenta `fom...` (devs), la `sop...` (devs, correo sin verificar, no puede enrolar) y la vendedora `ren...`.
- Poner `PUBLIC_EXIGIR_MFA_OPERADORES=true` (hoy `false`; sanctum lo suple por `||`).
- Revisar `firestore.rules`/storage para exigir `sign_in_second_factor` (acceso directo por SDK sin verificar).
- Eliminar o deshabilitar 5 cuentas sin ficha; confirmar quién administra (no hay cuentas con rol `admin`).
- Que el default del workflow para `FUNCIONES_EXIGIR_MFA` sea `true`, para que un deploy futuro no la apague si se pierde la variable.
