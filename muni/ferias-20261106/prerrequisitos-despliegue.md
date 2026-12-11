# Prerrequisitos de despliegue — ferias (2026-11-06, solo lectura)

## 1. API ferias-api-graneros (isla app-ferias, uid 1013, /srv/app-ferias/app)

| Check | Estado | Evidencia |
|---|---|---|
| Imagen en ejecución = main | OK | frankenphp y worker corren `ghcr.io/muni-graneros/ferias-api-graneros:a9dd9a8a...` (healthy, 12 h); main = a9dd9a8a; último run "Despliegue" success 2026-11-06 09:59Z |
| Salud URL_SALUD | OK | `https://api-ferias.municipalidadgraneros.cl/up` responde 200 |
| FIREBASE_PROJECT_ID en .env | OK | `ferias-graneros` |
| FIREBASE_PROJECT_NUMBER | OK | `806399320643` |
| FERIAS_CORS_ORIGENES | OK | `https://ferias.municipalidadgraneros.cl,https://ferias-graneros.web.app` |
| FERIAS_CONTACTO_DATOS | FALTA | no definida (el código usa `?: null`) |
| FERIAS_TENANT_ID | FALTA | no definida (null; el .env.example la trae comentada) |
| FERIAS_LEGACY_FIREBASE_AUTH | FALTA (usa default) | no definida; default del código `false` |
| FERIAS_EXIGIR_MFA_API | FALTA (usa default) | no definida; default del código `true` |
| SANCTUM_EXPIRATION_MINUTES | FALTA (usa default) | no definida; default `480` (config/sanctum.php:19) |
| Migraciones pendientes en la imagen actual | OK | `migrate:status` en el worker: 0 pendientes (última: 2026_11_03_120001) |
| Tablas `personal_access_tokens` / `firebase_identities` | FALTA | las migraciones `2026_11_06_120000_create_firebase_identities_table` y `2026_11_06_120001_create_personal_access_tokens_table` existen solo en el árbol local, NO están en la imagen en producción |
| `APLICAR_MIGRACIONES` | FALTA | variable = `false`: al desplegar una imagen con esas 2 migraciones el deploy se detiene en rojo; hay que ponerla en `true` (o aplicar a mano) y devolverla a `false` |
| Variables GitHub | OK | RUTA_DESPLIEGUE=/srv/app-ferias/app, URL_SALUD (arriba), RUNNER_CI=xeon, APLICAR_MIGRACIONES=false; secreto COMPOSER_GH_TOKEN existe |
| Runner de la isla | OK | `ferias-api-isla` online, no ocupado, labels self-hosted,linux,x64,despliegue |
| Materialización del .env | HALLAZGO | `ferias-api-graneros` NO usa `secretos-graneros`: no existe carpeta `ferias` en `~/Dev/muni/secretos-graneros` (solo atencion, dispositivos, inclusion, seguridad, web-graneros) y `desplegar.yml` no llama a `materializar.sh`. El `.env` y `.env.host` (modo 600, 12192 B, 2026-10-31) son archivos a mano en el host; `desplegar.yml` solo exige que `.env.host` exista. Por tanto las variables nuevas se agregan editando `/srv/app-ferias/app/.env` Y `.env.host` en el VPS (no hay secreto cifrado que tocar). `sops` está instalado (~/.local/bin/sops) pero no aplica aquí. |

Nota: ninguna de las 5 variables faltantes es obligatoria por código (todas tienen default), pero hay que definirlas explícitamente si el release las espera (tenant, contacto de datos, MFA, expiración, legacy).

## 2. Frontend venta-puestos

| Check | Estado | Evidencia |
|---|---|---|
| Variable DEPLOY_FIREBASE | OK | `true` (2026-10-26) |
| Variable PUBLIC_API_FERIAS_URL | OK | `https://api-ferias.municipalidadgraneros.cl` |
| Secretos FIREBASE_PROJECT_ID, FIREBASE_SERVICE_ACCOUNT | OK | existen (solo existencia verificada) |
| PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY | OK | existe (creada 2026-10-30; ya no es bloqueante) |
| PUBLIC_FIREBASE_* (API_KEY, APP_ID, AUTH_DOMAIN, MESSAGING_SENDER_ID, PROJECT_ID, STORAGE_BUCKET) | OK | los 6 existen |
| Runner de deploy | OK | `venta-puestos-munigraneros` online (labels munigraneros,despliegue) y `venta-puestos-municipal-pr` online |
| Último deploy | OK | run 42065648685 workflow_dispatch en main, success, 2026-11-05 16:33Z, sha b97336bc = main actual |
| Hosting live | OK | canal `live` última release 2026-11-05 13:50:49 (hora Chile), coincide con ese run; `ferias-graneros.web.app` y `ferias.municipalidadgraneros.cl` responden 200 |
| Modo de deploy | INFO | solo manual (`workflow_dispatch` en main + DEPLOY_FIREBASE=true); un push a main NO publica |

## 3. feria-graneros

| Check | Estado | Evidencia |
|---|---|---|
| Sin despliegue automático | OK | workflows: solo `ci.yml` y `secretos.yml`; variables solo RUNNER_CI y COMPOSER_GH_TOKEN, sin RUTA_DESPLIEGUE |
| Contenedor `feria-graneros` en el VPS | OK (no corre) | revisados los docker rootless de uid 1003-1013: ninguno llamado feria-graneros; solo `ferias-api-graneros-*` (app-ferias). NO VERIFICADO el uid 1007/1009/1012 (existen en /run/user, no los consulté) |

## 4. Runners

| Repo | Runner | Estado |
|---|---|---|
| ferias-api-graneros | ferias-api-isla | online, idle |
| venta-puestos | venta-puestos-municipal-pr | online, idle |
| venta-puestos | venta-puestos-munigraneros | online, idle |
| feria-graneros | (ninguno self-hosted; RUNNER_CI=xeon, runners efímeros) | NO VERIFICADO el Xeon |
