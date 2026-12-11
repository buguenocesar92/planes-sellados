# Fase 2 aplicada en producción (`ferias-graneros` + `ferias-api-graneros`), 8-nov-2026

Autorización: César, «Termina todo lo que te queda de la fase 2» (8-nov) y «te doy permisos de desplegar todo».
Humo después de cada paso (`humo.sh`, solo GET; **no se envió ninguna inscripción**): formulario temporal en
`ferias-graneros.web.app` y en `ferias.municipalidadgraneros.cl` → 200; API `/api/v1/ferias?estado=abierta` → 200 con
`["8 de Diciembre 2026", "Formulario temporal"]`.

| Hora (UTC) | Momento | Formulario (web.app / dominio) | API | Ferias |
|---|---|---|---|---|
| 15:31:35 | línea base | 200 / 200 | 200 | las 2 |
| 15:35:08 | tras paso 1 | 200 / 200 | 200 | las 2 |
| 15:35:59 | tras paso 2 (Firestore) | 200 / 200 | 200 | las 2 |
| 15:37:05 | tras paso 2 (API reiniciada) | 200 / 200 | 200 | las 2 |
| 16:06:24 | tras paso 3 (run de deploy) | 200 / 200 | 200 | las 2 |

## Estado de partida (leído, sin PII)
- `origin/main` venta-puestos = `91cef5b` (sobre `50211ba`, lo desplegado, solo agrega `puertosLibres` del CI).
- API en la isla: imagen `997bee9` (= `origin/main` de ferias-api-graneros).
- Fichas `usuarios`: 5 → 3 `devs`, 1 `vendedor`, 1 `alcalde` (ningún `admin`), todas activas. Auth: 10 cuentas;
  **0 con segundo factor inscrito** (conteo de `mfaInfo`; 5 cuentas de Auth no tienen ficha).
- `configuracion/funciones` y `configuracion/minimizacion`: no existían (404).

## Paso 1 — App Check y `usuariosServidor`: ACTIVADO
**App Check (sin iniciar sesión):**
- Playwright (Chromium headless): `exchangeRecaptchaEnterpriseToken` → **403 `App attestation failed`** y
  `appCheck/initial-throttle`. Es el puntaje de reCAPTCHA Enterprise de un navegador automatizado sin cabeza, no la
  configuración: en Chrome real el mismo código da 200.
- Chrome real (claude-in-chrome), panel `ferias.municipalidadgraneros.cl`, forzando `obtenerAppCheck()` del bundle
  (el panel lo inicializa en forma perezosa; el site key del bundle es `6LdUuP…`): intercambio → **200**, sin errores
  `appCheck` ni de CSP. Formulario temporal (`/inscripcion/Bn1q…`): intercambio → **200**, renderiza
  «Inscripción: Formulario temporal».
- Sin sesión: `adminGuardarUsuario`, `registrarVenta`, `reporteVentas`, `bitacoraConsultar`,
  `adminGuardarSectores` → **401**.

**Qué hace el interruptor (código de `origin/main`):** `firestore.rules:1021-1044` — con
`configuracion/funciones.usuariosServidor == true` se niegan `create`, `update` y `delete` de `usuarios/{uid}` desde
el navegador (lectura sin cambios). Con `PUBLIC_FUNCIONES_ACTIVAS=true` (variable vigente) el panel ya manda todas
esas escrituras a `adminGuardarUsuario`: crear y editar (`GestionUsuarios.jsx:259-262`), editar datos (`:440-442`),
activar/desactivar (`:504-506`), eliminar (`:346-348`) y asignar ferias a vendedores (`GestionFerias.jsx:706-708`,
acción `asignarFeria`). Nadie más escribe `usuarios` desde el cliente (`useAuth`, `AuthGuard`, `useFirestore` y
`plantillasCliente` solo leen). La API y las funciones usan Admin SDK (no pasan por reglas).

**Escritura** (owner por REST, `documents:commit` con `currentDocument.exists=false` y `actualizado` = hora del
servidor): commit `2026-11-08T15:35:07.702575Z`. Releído: `{usuariosServidor: true, actualizado: 2026-11-08T15:35:07.685Z}`.

**Reversión:** con el token del owner, `PATCH …/documents/configuracion/funciones?updateMask.fieldPaths=usuariosServidor&updateMask.fieldPaths=actualizado`
cuerpo `{"fields":{"usuariosServidor":{"booleanValue":false},"actualizado":{"timestampValue":"<ahora>"}}}`.

## Paso 2 — Modo estricto de tenant: ACTIVADO
- Preflight de solo lectura (`preflightDatosReglas.mjs` de `origin/main`) **antes**: `5 usuarios (5 activos), 24
  ferias (24 con municipio)`, `--estricto: 0 errores`, exit 0.
- **Firestore** (primero, como manda `tenant-aplicado-20261108.md`): `documents:commit` con
  `updateMask=[tenantEstricto]` + `actualizado` hora del servidor (no toca `ventaSinPII`; no existía). Commit
  `2026-11-08T15:35:58.528888Z`; releído `{tenantEstricto: true, actualizado: …15:35:58.513Z}`.
- **API**: el contenedor lee `/srv/app-ferias/app/.env` (montado como `/app/.env.host:ro`; el entrypoint lo copia a
  `/app/.env` y hace `config:cache`); `.env.host` del host es el `--env-file` de compose. No hay materialización desde
  secretos de GitHub para esta isla. Se agregó la línea `FERIAS_TENANT_ESTRICTO=true` en **ambos** (no existía), sin
  leer ni imprimir otros valores. Respaldos 600 `app-ferias`: `.env.bak-fase2-20261108` y
  `.env.host.bak-fase2-20261108`.
- Reinicio: el `docker compose … up -d` del runbook **falla sin `APP_IMAGE`** (lo exporta el workflow) y, aun con
  ella, `up -d` no recrea por un cambio de contenido del archivo montado. Se usó `docker compose restart app worker`
  con `APP_IMAGE=ghcr.io/muni-graneros/ferias-api-graneros:$(cat .ultimo-sha-desplegado)` (= `997bee9`): el entrypoint
  vuelve a copiar el `.env` y a cachear la config. `app=healthy worker=healthy`.
- Verificación: `config('ferias.tenant_estricto')` → `true` en `frankenphp` y `worker`; catálogo
  `?estado=abierta` **byte a byte igual** al de la línea base (`cmp`); `/api/v1/ferias` y `?estado=todas` 200;
  formulario 200 y renderiza en Chrome real; preflight `--estricto` **después**: 0 errores, exit 0.

**Reversión** (en este orden: API y después Firestore no importa para el apagado; ambos):
1. API: `ssh graneros`, en `/srv/app-ferias/app` cambiar la línea a `FERIAS_TENANT_ESTRICTO=false` en `.env` y en
   `.env.host` (o restaurar los `.bak-fase2-20261108`, que no la tenían), y
   `runuser -u app-ferias -- env APP_IMAGE=ghcr.io/muni-graneros/ferias-api-graneros:$(cat .ultimo-sha-desplegado) XDG_RUNTIME_DIR=/run/user/1013 DOCKER_HOST=unix:///run/user/1013/docker.sock docker compose --env-file .env.host -f docker-compose.yml -f docker-compose.prod.yml restart app worker`.
2. Firestore: `PATCH …/configuracion/minimizacion?updateMask.fieldPaths=tenantEstricto&updateMask.fieldPaths=actualizado`
   con `{"tenantEstricto":{"booleanValue":false}, "actualizado": …}` (la regla prohíbe borrar la clave).

## Paso 3 — MFA en Cloud Functions: PARCIAL (3 de 4)
Qué chequea cada parámetro (`app/functions/src/index.js` de `origin/main`):

| Parámetro | Funciones | Roles que llegan | ¿Exime al alcalde? | Decisión |
|---|---|---|---|---|
| `VENTAS_EXIGIR_MFA` | `registrarVenta` (`:66-69`) | vendedor/devs/admin con permiso `ventas` | no aplica | **true** |
| `ADMIN_EXIGIR_MFA` | `adminGuardarUsuario` (`:77-80`) | devs, admin | no aplica | **true** |
| `REPORTES_EXIGIR_MFA` | `reporteVentas`, `reporteExportar` (`:128-139`) | devs, alcalde (`permisos.js:77,80`) | **sí**: `reportes/nucleo.js:79` `perfil?.rol !== "alcalde"` | **true** |
| `EXIGIR_MFA` | equivalencias, sectores, plantillas (×2), **`bitacoraConsultar`**, `bitacoraExportar` (`:65`) | devs, admin y **alcalde** (`ver_historial`, `permisos.js:73`) | **no**: `bitacora/nucleo.js:117` | **NO se enciende** |

- El brief suponía que `REPORTES` dejaba fuera al alcalde; el código lo exime explícitamente. El que lo deja fuera es
  `EXIGIR_MFA`: el alcalde (no está en `ROLES_OPERADORES_MFA = devs/admin/vendedor`, `mfa.js:16`, así que el panel no
  le pide inscribir factor) perdería el **historial** (`ConsultaBitacora.jsx:60` → `bitacoraConsultar`). Para
  encenderlo hay que decidir antes: o el alcalde inscribe MFA, o se le agrega la misma exención en la bitácora (cambio
  de código con plan).
- Los otros tres no dejan a nadie fuera: con `PUBLIC_API_AUTH_MODO=sanctum` el panel exige que devs/admin/vendedor
  inscriban factor al entrar (`requiereMfaOperador`, `mfa.js:103-105`) y después cierra la sesión para volver a
  entrar resolviendo el desafío (`AuthGuard.jsx:474-486`), así que el token que llega a las funciones trae
  `sign_in_second_factor`. **Ojo:** hoy nadie tiene factor inscrito (0 de 10), así que cada operador inscribirá el
  suyo en su próxima entrada (eso ya lo exigía el panel desde que se publicó el modo `sanctum`, no lo introduce este paso).
- Variables (respaldo previo en `ops/vars-antes-fase2-20261108.txt`): `FUNCIONES_VENTAS_EXIGIR_MFA`,
  `FUNCIONES_ADMIN_EXIGIR_MFA`, `FUNCIONES_REPORTES_EXIGIR_MFA` = `true` (15:37:56-57Z). `FUNCIONES_EXIGIR_MFA` sin
  definir ⇒ el workflow escribe `false`.
- Deploy: `gh workflow run ci-cd.yml --ref main` → run [42495793953](https://github.com/muni-graneros/venta-puestos/actions/runs/42495793953) sobre `91cef5b`: **success** en los 4 jobs (aislamiento, tests, build, deploy). Log del job: entorno `FUNCIONES_EXIGIR_MFA: false`, `FUNCIONES_ADMIN/VENTAS/REPORTES_EXIGIR_MFA: true`; preflight `5 usuarios (5 activos), 24 ferias (24 con municipio)`; las 10 funciones `Successful update operation`; `Deploy complete!` (hosting + reglas, índices, funciones). Después: las 6 funciones probadas sin sesión → **401**; `configuracion/funciones` y `configuracion/minimizacion` siguen en `true`.

**Reversión:** `gh variable delete FUNCIONES_VENTAS_EXIGIR_MFA FUNCIONES_ADMIN_EXIGIR_MFA FUNCIONES_REPORTES_EXIGIR_MFA`
(uno por uno, con `GH_TOKEN="$(gh auth token --user muni-graneros)"` y `-R muni-graneros/venta-puestos`; ausentes ⇒
`false`) y `gh workflow run ci-cd.yml --ref main -R muni-graneros/venta-puestos`. El mismo run vuelve a publicar
hosting y reglas desde `main` (sin cambios de fuente respecto de `50211ba` más allá del CI).

## Paso 4 — Venta en servidor: NO activada
`PUBLIC_VENTAS_SERVIDOR` sigue `false`. El RUNBOOK la pone en §6.6 («Exigir MFA en todo: Sanctum y venta por
servidor»), cuyo requisito es **todos los usuarios activos con MFA inscrita** (hoy 0 de 10), más PITR y protección
contra borrado de Firestore (§7) y la prueba en una feria de prueba antes de las reales. No es requisito para lo
activado hoy. Queda para después de la feria, con esos requisitos cumplidos.

## Pendiente / riesgos
- **No probado con sesión real**: el panel con un devs (y con el alcalde) tras el modo estricto y el interruptor.
  Al entrar, confirmar: `/gestion-ferias/` e `/inscritos/` listan sin «permiso denegado"; guardar un usuario por la
  pantalla da 200 y deja bitácora; el alcalde ve historial y reportes. Si algo falla, aplicar la reversión del paso
  correspondiente.
- `tenant-aplicado-20261108.md` había dejado el estricto **apagado a propósito hasta después del lunes 9-nov**; se
  encendió hoy por la orden de César. El listado público y el formulario se verificaron iguales; el envío de una
  inscripción no se probó (POST exige token de App Check y crearía un registro real). La evidencia indirecta es que
  la API, en estricto, sigue listando «Formulario temporal», y para eso aplica la misma regla de tenant.
- El RUNBOOK §2/§6.6 dice «`docker compose … up -d`» para recargar el `.env`: no sirve tal cual (falta `APP_IMAGE`
  y `up -d` no recrea). Corregir el runbook a `restart app worker` con `APP_IMAGE`.
- App Check en Playwright headless siempre dará 403 (puntaje bajo de reCAPTCHA): los humos automatizados de App Check
  tienen que ir en Chrome real.
