# Plan: parámetros versionados de Cloud Functions (fase 1 Blaze)

## Diagnóstico
- `app/functions/src/index.js:57,60,63,128` declara 4 `defineBoolean` (EXIGIR_MFA, ADMIN_EXIGIR_MFA, VENTAS_EXIGIR_MFA, REPORTES_EXIGIR_MFA); ningún secreto.
- `firebase deploy --only functions` no interactivo aborta si un parámetro no tiene valor; `app/functions/.env.ferias-graneros` no existe y `.gitignore` ignora `.env*`.
- Decisión del arquitecto (fase 1): los cuatro en `false`; fase 2 los pasa a `true` tras enrolar MFA a operadores. No contienen secretos: son interruptores, se versionan.

## Patrones de diseño (Refactoring Guru)
- ¿Amerita patrón? No: es configuración declarativa por entorno (un archivo de valores y un test de paridad); un patrón solo agregaría indirección.

## Tarea 1
- `.gitignore` (raíz, líneas 8-9 `.env` y `.env.*`): excepción explícita `!app/functions/.env.ferias-graneros` (sin abrir otros `.env`).
- Crear `app/functions/.env.ferias-graneros` con exactamente: `EXIGIR_MFA=false`, `ADMIN_EXIGIR_MFA=false`, `VENTAS_EXIGIR_MFA=false`, `REPORTES_EXIGIR_MFA=false` y un comentario de cabecera «interruptores de fase 1, no poner secretos acá».
- Test `app/functions/tests/unit/paramsVersionados.test.js` (vitest): lee `app/functions/src/index.js`, extrae los nombres de `defineBoolean(...)`/`defineString(...)`/`defineInt(...)`, y afirma que (a) cada uno tiene clave en `.env.ferias-graneros`, (b) el archivo no tiene claves extra, (c) ninguna clave coincide con `/KEY|SECRET|TOKEN|PASSWORD/i`, (d) `git check-ignore app/functions/.env.ferias-graneros` sale 1.
- Verificación: `cd app/functions && npm run test:unit` (suite completa en verde), `--rojo` antes de crear el archivo.
- Documentación: `docs/deploy-produccion.md` agrega la tabla de los 4 parámetros con su valor de fase 1 y 2.

## Fuera de alcance
- Activar `vars.DEPLOY_FUNCTIONS`, desplegar, Identity Platform, `usuariosServidor` (los hace el coordinador).
- Cualquier otro `.env`.

PLAN_LISTO
