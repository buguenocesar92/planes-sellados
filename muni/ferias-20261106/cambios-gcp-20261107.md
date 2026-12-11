# Cambios GCP/Firebase en `ferias-graneros` (paso «funciones: APIs, roles» del RUNBOOK)

Autorizado por César (7-nov). Credencial: CLI firebase de `cbm3lla@gmail.com` (owner), REST directo.
Hora local de Chile (-03:00). Ningún secreto en este archivo. Solo se agregó; no se quitó ningún binding ni dominio.

| Hora | Recurso | Antes | Después |
|---|---|---|---|
| 2026-11-06 22:06:24 → 22:07:34 | serviceusage `projects/806399320643` (`services:batchEnable`, op `acf.p2-806399320643-d1da6bf9-…`) | `cloudfunctions`, `run`, `cloudbuild`, `artifactregistry`, `eventarc`, `compute`, `iam`: DISABLED | las 7 ENABLED (op `done: true`, sin error) |
| 2026-11-06 22:08:43 | IAM proyecto (`setIamPolicy` v3, etag `BwZfpVcD31c=`) | 17 bindings; `firebase-adminsdk-fbsvc` sin rol de funciones; `806399320643-compute` solo `roles/editor` | 18 bindings (etag `BwZfpV60Xhk=`): + `roles/cloudfunctions.admin` → `firebase-adminsdk-fbsvc@…`; + `roles/cloudbuild.builds.builder` → `806399320643-compute@developer.gserviceaccount.com` |
| 2026-11-06 22:08:50 | IAM de la cuenta de servicio `806399320643-compute@developer.gserviceaccount.com` | sin bindings | `roles/iam.serviceAccountUser` → `firebase-adminsdk-fbsvc@…` (acotado a esa cuenta, no a nivel proyecto) |
| 2026-11-06 22:09:13 | reCAPTCHA Enterprise clave `6LdUuP…` (`ferias-graneros-appcheck`, la registrada en App Check) `webSettings.allowedDomains` | `ferias.municipalidadgraneros.cl` | `ferias.municipalidadgraneros.cl`, `ferias-graneros.web.app`, `ferias-graneros.firebaseapp.com` |

## Justificación de cada rol (documentación oficial)

- **`roles/cloudfunctions.admin` y no `.developer`.** <https://docs.cloud.google.com/functions/docs/reference/iam/roles>:
  Developer no incluye `cloudfunctions.functions.setIamPolicy`. Verificado además con `iam v1 roles.get`: Developer
  **no** trae `run.services.setIamPolicy` y Admin sí. Una callable v2 necesita que el deploy deje `run.invoker` público
  en el servicio de Cloud Run, así que Developer no basta. Firebase,
  <https://firebase.google.com/docs/projects/iam/permissions>, dice lo mismo: "Cloud Functions Admin role" + "Service
  Account User role".
- **`roles/iam.serviceAccountUser` sobre la cuenta de compute.** La misma página de GCP lo pide "on the runtime service
  account and the Cloud Build service account". En este proyecto las dos son la misma:
  `cloudbuild v1 …/locations/southamerica-west1/defaultServiceAccount` → `806399320643-compute@…` (el cambio de mayo de 2024 que la doc advierte).
- **`roles/cloudbuild.builds.builder` a la cuenta de Cloud Build (compute).** La doc de GCP: "grant the Cloud Build
  service account the Cloud Build Service Account role (`roles/cloudbuild.builds.builder`) on the project". Hoy la
  cubre `roles/editor`; quedó explícito para que el build siga funcionando si después se le quita Editor.
- **`roles/artifactregistry.reader`: no se asignó.** La doc no lo exige, y `cloudfunctions.admin` ya trae los permisos
  `artifactregistry.*.get/list/downloadArtifacts` (verificado con `roles.get`).

## Lo que NO se hizo (fuera de alcance)
Identity Platform/MFA, despliegue de funciones, variables de GitHub, reglas, usuarios y datos, claves de cuentas de
servicio: nada de eso se tocó. Tampoco `roles/artifactregistry.admin` ni `serviceusage.serviceUsageConsumer`.

## Pendiente
- **Política de limpieza de Artifact Registry** (RUNBOOK §6.4): ninguno de los dos roles de Cloud Functions trae
  `artifactregistry.repositories.update`. César corre `functions:artifacts:setpolicy` con su cuenta tras el primer
  deploy (el repo `gcf-artifacts` aún no existe), o el deploy no interactivo podría fallar en ese paso.
- B3 (variables `DEPLOY_FUNCTIONS`/`PUBLIC_VENTAS_SERVIDOR`), B7 (presupuesto), MFA (§6.5).
- Nota: el RUNBOOK §0.5 recomendaba un solo origen; los dominios `.web.app`/`.firebaseapp.com` se agregaron por pedido
  explícito. Se revierte con un PATCH de `allowedDomains` a solo `ferias.municipalidadgraneros.cl`.

## Recomendación futura
Migrar el deploy a una cuenta dedicada (`gh-deploy-ferias@…`), idealmente con Workload Identity Federation (sin
claves), y sacar `cloudfunctions.admin` y `serviceAccountUser` de `firebase-adminsdk-fbsvc`. Esa cuenta tiene 3 claves
vivas y `firebaseauth.admin`: con estos roles nuevos, quien robe una clave puede desplegar código que corre como
compute (que tiene `roles/editor`). Ver RUNBOOK §0.3.

## Rollback
- Roles: quitar los 3 bindings de arriba (proyecto y cuenta de compute) con `setIamPolicy` y etag.
- APIs: no conviene deshabilitarlas (Compute crea recursos); si hiciera falta, `services:disable` una por una.
2026-11-07T01:27:52-03:00 PRUEBA-2-NOV (oUDExFzjY4gzn7fjFfy6): activa true→false; inscripciones_publicas abierta →false (pendiente: borrado con respaldo en el despliegue)
