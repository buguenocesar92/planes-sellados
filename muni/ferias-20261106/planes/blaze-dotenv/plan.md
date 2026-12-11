# Plan: parámetros versionados de Cloud Functions (fase 1 Blaze)

## Diagnóstico
- `app/functions/index.js` declara 4 `defineBoolean` (EXIGIR_MFA, ADMIN_EXIGIR_MFA, VENTAS_EXIGIR_MFA, REPORTES_EXIGIR_MFA); ningún secreto.
- `firebase deploy --only functions` no interactivo aborta si un parámetro no tiene valor; `app/functions/.env.ferias-graneros` no existe y `.gitignore` ignora `.env*`.
- Decisión del arquitecto (fase 1): los cuatro en `false`; fase 2 los pasa a `true` tras enrolar MFA a operadores. No contienen secretos: son interruptores, se versionan.

## Patrones de diseño (Refactoring Guru)
- Ninguno nuevo: configuración declarativa por entorno.

## Tarea 1
- `.gitignore`: excepción explícita `!app/functions/.env.ferias-graneros` (sin abrir otros `.env`).
- Crear `app/functions/.env.ferias-graneros` con exactamente: `EXIGIR_MFA=false`, `ADMIN_EXIGIR_MFA=false`, `VENTAS_EXIGIR_MFA=false`, `REPORTES_EXIGIR_MFA=false` y un comentario de cabecera «interruptores de fase 1, no poner secretos acá».
- Test `app/functions/test/paramsVersionados.test.js`: lee `index.js`, extrae los nombres de `defineBoolean(...)`/`defineString(...)`/`defineInt(...)`, y afirma que (a) cada uno tiene clave en `.env.ferias-graneros`, (b) el archivo no tiene claves extra, (c) ninguna clave coincide con `/KEY|SECRET|TOKEN|PASSWORD/i`, (d) `git check-ignore app/functions/.env.ferias-graneros` sale 1.
- Verificación: `cd app/functions && npm test`, `--rojo` antes de crear el archivo.
- Documentación: `docs/deploy-produccion.md` agrega la tabla de los 4 parámetros con su valor de fase 1 y 2.

## Fuera de alcance
- Activar `vars.DEPLOY_FUNCTIONS`, desplegar, Identity Platform, `usuariosServidor` (los hace el coordinador).
- Cualquier otro `.env`.

PLAN_LISTO
