# Post-despliegue front ferias (`ferias-graneros`) — 2026-11-07/08

Base: main `7b32432`, run 42428823317 (hosting, reglas, índices OK; funciones rojo) + publicación manual de las 10
funciones por el owner. Credencial: token de la CLI del owner vía archivo de cabeceras 600 (nunca impreso).

## 1. Política de limpieza de artefactos — OK (sin cambios)
`GET artifactregistry …/locations/southamerica-west1/repositories/gcf-artifacts`:
`cleanupPolicies.firebase-functions-cleanup = {action: DELETE, tagState: ANY, olderThan: 86400s}`, labels
`goog-managed-by=cloudfunctions`. Ya está puesta (la dejó el `--force` del deploy manual); no se ejecutó `setpolicy`.

## 2. Cuenta de servicio del CI y `billingInfo` — no era un permiso
- Error del run: `Failed to make request to https://cloudbilling.googleapis.com/v1/projects/***/billingInfo`.
  En firebase-tools 15.34.0 (`lib/apiv2.js:338`) ese texto sale **solo cuando `fetch` lanza** (fallo de red/socket);
  un 403 de IAM se reporta como `HTTP Error: 403`. No hay `firebase-debug.log` en el runner para ver la causa exacta.
- Permiso documentado para `projects.getBillingInfo`: `resourcemanager.projects.get` (doc oficial de Cloud Billing
  REST; "can be granted by assigning the Project Viewer role"). La SA `firebase-adminsdk-fbsvc@…` **ya lo tiene**:
  lo incluyen `roles/firebase.sdkAdminServiceAgent`, `roles/cloudfunctions.admin` y `roles/firebaseauth.admin`
  (permisos leídos con `GET iam.googleapis.com/v1/roles/<rol>`).
- Roles de deploy de funciones documentados por Firebase (`/docs/projects/iam/permissions`):
  `roles/cloudfunctions.admin` (a nivel proyecto: sí) + `roles/iam.serviceAccountUser` (sí, sobre la SA de runtime
  `806399320643-compute@…`, que es la que usan las 10 funciones).
- API `cloudbilling.googleapis.com` habilitada; desde este host la URL responde (401 sin token, `billingEnabled:true`
  con el del owner), IPv6 OK.
- **No se cambió IAM** (no hacía falta; agregar Viewer habría sido ampliar sin motivo). Verificación: re-dispatch
  run 42436099847 (ver §6).
- Limitación: no se pudo probar como la SA (el owner no tiene `iam.serviceAccounts.getAccessToken` sobre ella, y la
  Policy Troubleshooter API está deshabilitada; no se habilitó). Que el secreto `FIREBASE_SERVICE_ACCOUNT` sea esta SA
  se infiere del enunciado, no se leyó el secreto.

## 3. Identity Platform — APLICADO
`identity-platform.sh --dry-run` y luego `--aplicar` (sin `--con-totp`). Antes: `subtype FIREBASE_AUTH`, `mfa DISABLED`,
`smsRegionConfig.allowlistOnly {}`. Después (re-lectura independiente en `ip-despues.txt`):
`subtype IDENTITY_PLATFORM` (upgrade **irreversible**), `smsRegionConfig.allowlistOnly.allowedRegions ["CL"]`,
`mfa {state: ENABLED, enabledProviders: [PHONE_SMS]}`. Login con clave sigue habilitado (`email.enabled/passwordRequired`
true). No se exige MFA a nadie: no hay blocking functions y las funciones siguen con `*_EXIGIR_MFA=false` (variables
`FUNCIONES_*` sin definir → `false` en el workflow).
Pendiente manual (navegador real): un +54/+1 rechazado, enrolamiento de César y re-login con código (`mfaInfo` = 1).
Rollback MFA: `PATCH …/config?updateMask=mfa {"mfa":{"state":"DISABLED"}}`.
Costo: Identity Platform cobra por MAU sobre el tramo gratis y cada SMS se cobra (la allowlist CL limita el pumping).

## 4. Interruptor `configuracion/funciones` — NO aplicado
El checklist (§3 paso 8) y el procedimiento (5.7) lo condicionan a 5.3 (re-dispatch del CI en verde) **y** 5.5 (App
Check en Chrome real: `exchangeRecaptchaEnterpriseToken` 200 y una función admin 200 con `X-Firebase-AppCheck`).
5.3 quedó cumplido (§6), pero 5.5 no tiene evidencia (requiere una sesión `devs` en un navegador real). Hasta entonces `usuariosServidor`
queda como esté; activarlo antes dejaría la pantalla de usuarios dependiendo de funciones sin App Check verificado.

## 5. Logs de la última hora (Cloud Logging, severity>=WARNING, 22:56 -03)
21 entradas: 13 WARNING de requests HTTP (10×401 = humo sin sesión, esperado; 3×403 a las 01:47:19-20Z en
`registrarventa`, `adminguardarusuario`, `bitacoraconsultar`, antes del `run.invoker` a `allUsers`) y 7 ERROR de
auditoría `CreateFunction` del owner a las 01:43-01:44Z (`Could not create bucket gcf-v2-sources-…` y `Build failed …
unexpected error`), del primer intento manual. Las 10 funciones están `ACTIVE` con `updateTime` 01:45-01:47Z, así que
fueron superados por el reintento. Sin errores de ejecución de código.

## 6. Re-dispatch del CI (verificación de §2 y paso 5.3)
Run 42436099847 (workflow_dispatch, main): **success** en los 4 jobs. Paso de funciones: billingInfo pasó, las 10
`Skipped (No changes detected)` y `Deploy complete!` (02:16:34Z). Confirma que el fallo anterior fue transitorio de red,
no de IAM. Con esto 5.3 queda cumplido; para el interruptor sigue faltando 5.5.

## Riesgo detectado (fuera de alcance, no tocado)
El runner `/home/cesar/actions-runner-venta-puestos` (usuario `cesar`) fue lanzado con `nohup ./run.sh` desde una
sesión de Claude Code: su entorno trae `ANTHROPIC_AUTH_TOKEN`, `TELEGRAM_BOT_TOKEN`, `GEMINI_CLI_IDE_AUTH_TOKEN`,
`CLAUDE_CODE_MESSAGING_TOKEN`, etc., y los jobs heredan ese entorno, incluidos los PR de Dependabot. Conviene
relanzarlo como servicio con entorno limpio (como `actions-runner-muni.service`, usuario `runner-muni`).
