# RUNBOOK de despliegue a producción: ferias de Graneros (Blaze activo)

Fecha: 2026-11-07. Lo redacté sin cambiar nada: no toqué configuración, IAM, variables ni secretos.
Cada dato tiene su evidencia: una consulta REST con el token de la CLI `firebase` (cuenta `cbm3lla@gmail.com`, owner),
`gh` con la cuenta `muni-graneros` o `ssh graneros` (solo nombres de variables, nunca valores).
**Ningún secreto aparece en este documento.**

Sistemas que entran en el despliegue:

| Pieza | Repo | Destino | Cómo se despliega |
|---|---|---|---|
| API Laravel | `muni-graneros/ferias-api-graneros` | VPS AncondaWeb, isla `app-ferias` (uid 1013), `/srv/app-ferias/app` | `desplegar.yml` (merge a `main` o `workflow_dispatch`); `.env`/`.env.host` **a mano** en el VPS |
| Front (hosting + reglas) | `muni-graneros/venta-puestos` | Firebase `ferias-graneros` | `ci-cd.yml`, **solo** `workflow_dispatch` en `main` con `DEPLOY_FIREBASE=true` |
| Cloud Function `registrarVenta` | `venta-puestos/app/functions` | `southamerica-west1` | mismo job `deploy`, paso "Desplegar funciones" si `vars.DEPLOY_FUNCTIONS == 'true'` |
| Auth / MFA | consola de Firebase o Identity Toolkit admin v2 | proyecto `ferias-graneros` | a mano (César) |

---

## 0. Estado verificado hoy (evidencia)

### 0.1 Proyecto y facturación
- `ferias-graneros`, número `806399320643`, `ACTIVE`, sin organización padre (`parent: None`).
- `cloudbilling v1 projects/ferias-graneros/billingInfo` → `billingEnabled: true`, cuenta
  **`billingAccounts/01450E-FA4AF3-2F96BB`**.
- `cloudbilling v1 billingAccounts/01450E-…` → *"The caller does not have permission"*: `cbm3lla@gmail.com` es owner
  del proyecto pero **no administra la cuenta de facturación**. El presupuesto (§5) tiene que crearlo quien la
  administre (posiblemente `desarrollogranerosweb@gmail.com`, el otro owner; NO VERIFICADO).
- Firestore `(default)`: `southamerica-west1`, `FIRESTORE_NATIVE`, **PITR deshabilitado**, **protección contra
  borrado deshabilitada**. Coincide con la región de la función (`app/functions/src/config.js`), así que la duda que
  dejó `docs/venta-servidor.md` §Región está resuelta: no hace falta mover la región.

### 0.2 APIs de GCP (`serviceusage v1 …/services/<api>`)

| API | Estado | ¿La pide una función v2 callable? |
|---|---|---|
| `cloudfunctions.googleapis.com` | **DISABLED** | sí |
| `run.googleapis.com` | **DISABLED** | sí: v2 corre sobre Cloud Run |
| `cloudbuild.googleapis.com` | **DISABLED** | sí: construye la imagen |
| `artifactregistry.googleapis.com` | **DISABLED** | sí: guarda la imagen |
| `eventarc.googleapis.com` | **DISABLED** | firebase-tools la habilita en los deploys v2 aunque una callable no la use |
| `pubsub.googleapis.com` | ENABLED | igual que Eventarc |
| `storage.googleapis.com` | ENABLED | sí: sube el código fuente |
| `compute.googleapis.com` | **DISABLED** | da la cuenta de servicio por defecto de compute, que es la de ejecución de v2 (ver §2) |
| `iam.googleapis.com` | **DISABLED** | firebase-tools comprueba `actAs` |
| `secretmanager.googleapis.com` | DISABLED | **no hace falta**: el código no usa `defineSecret` (solo `defineBoolean`) |
| `firebaseappcheck.googleapis.com` | ENABLED | sí |
| `recaptchaenterprise.googleapis.com` | ENABLED | sí: App Check |
| `identitytoolkit.googleapis.com` | ENABLED | sí: MFA |
| `billingbudgets.googleapis.com` | **DISABLED** | no (sirve para crear el presupuesto por API) |
| `cloudbilling.googleapis.com` | **DISABLED** | no |
| `firestore`, `firebase`, `firebasehosting`, `logging`, `runtimeconfig`, `cloudresourcemanager`, `serviceusage` | ENABLED | – |

**Faltan para desplegar funciones v2:** `cloudfunctions`, `run`, `cloudbuild`, `artifactregistry`, `eventarc`,
`compute` e `iam`. firebase-tools intenta habilitarlas solo, pero para eso la cuenta del deploy necesita
`serviceusage.services.enable`, que no tiene. **Las habilita César antes**, con su cuenta de owner:

```bash
gcloud services enable cloudfunctions.googleapis.com run.googleapis.com cloudbuild.googleapis.com \
  artifactregistry.googleapis.com eventarc.googleapis.com compute.googleapis.com iam.googleapis.com \
  --project ferias-graneros
# opcional, solo para crear el presupuesto por API (§5):
gcloud services enable billingbudgets.googleapis.com --project ferias-graneros
```

### 0.3 Cuentas de servicio e IAM (`getIamPolicy` v3 + `iam v1 serviceAccounts`)

Cuentas del proyecto:
- `firebase-adminsdk-fbsvc@ferias-graneros.iam.gserviceaccount.com`: **3 claves de usuario activas**, creadas el
  23-oct 14:37, el 23-oct 14:38 y el 25-oct 13:56.
- `xeon-649@ferias-graneros.iam.gserviceaccount.com`: **sin claves y sin ningún rol de proyecto**.

**La cuenta del secreto `FIREBASE_SERVICE_ACCOUNT` es `firebase-adminsdk-fbsvc`.** Lo deduje sin leer el secreto:
`xeon-649` no tiene clave, así que no puede estar en un JSON de cuenta de servicio, y no tiene roles, así que no
podría desplegar. El secreto se cargó el 26-oct 17:38, después de la tercera clave, y el deploy del 5-nov
(run 42065648685) terminó en success.

Roles de `firebase-adminsdk-fbsvc` hoy:

| Rol actual |
|---|
| `roles/firebase.sdkAdminServiceAgent` |
| `roles/firebaseappcheck.admin` |
| `roles/firebaseauth.admin` |
| `roles/iam.serviceAccountTokenCreator` |

`docs/deploy-produccion.md` §2 dice que hacen falta `firebaserules.admin` y `serviceusage.serviceUsageConsumer`, pero
**ninguno de los dos está asignado explícitamente**. Hosting y reglas despliegan igual, se supone que porque
`sdkAdminServiceAgent` ya trae esos permisos (deducción, NO VERIFICADO permiso por permiso).

**Lo que pide `firebase deploy --only functions`, según la documentación oficial:**
- Firebase, <https://firebase.google.com/docs/projects/iam/permissions> (sección Cloud Functions): *"deployment of
  functions requires a specific configuration of permissions"*. Las opciones son Owner o **Cloud Functions Admin
  (`roles/cloudfunctions.admin`) + Service Account User (`roles/iam.serviceAccountUser`)**.
- Google Cloud, <https://docs.cloud.google.com/functions/docs/reference/iam/roles>: `cloudfunctions.admin` o
  `cloudfunctions.developer`, más `iam.serviceAccountUser` **sobre la cuenta de ejecución** (la de compute por
  defecto: `806399320643-compute@developer.gserviceaccount.com`, que existe recién con Compute habilitado). Además,
  la cuenta de servicio de Cloud Build necesita `roles/cloudbuild.builds.builder` en el proyecto, y el deployer,
  `iam.serviceAccountUser` sobre esa cuenta de Cloud Build. La página avisa que la cuenta por defecto de Cloud Build
  cambió en mayo de 2024: hoy suele ser la de compute.

| Falta en la cuenta de deploy | Para qué |
|---|---|
| `roles/cloudfunctions.admin` (o `.developer`) | crear y actualizar la función |
| `roles/iam.serviceAccountUser` **sobre** `806399320643-compute@…` (no en todo el proyecto) | desplegar con la cuenta de ejecución |
| `roles/artifactregistry.admin` (o crear la política a mano, ver abajo) | firebase-tools configura la **política de limpieza** del repositorio `gcf-artifacts`; sin esa política, el deploy no interactivo puede terminar en error (comportamiento conocido de firebase-tools ≥ 13; NO VERIFICADO con la 15.34.0) |
| `roles/serviceusage.serviceUsageConsumer` | lo pide el doc del repo; asignarlo explícitamente |

Y para la cuenta de Cloud Build/compute: `roles/cloudbuild.builds.builder`.

> **Riesgo y recomendación.** `firebase-adminsdk-fbsvc` ya tiene `firebaseauth.admin` y `serviceAccountTokenCreator`, y
> tres claves vivas; es probable que alguna de ellas sea también la credencial de la API en el VPS (NO VERIFICADO: el hook
> bloquea leer `.env` por shell). Darle además `cloudfunctions.admin` y `serviceAccountUser` haría que cualquiera que
> robe una de esas claves pueda desplegar código con la identidad de compute. **Lo recomendado:** crear una cuenta solo
> para el deploy (`gh-deploy-ferias@…`) con los roles de arriba, guardar su clave **solo** en el secreto
> `FIREBASE_SERVICE_ACCOUNT` y revocar las claves de `firebase-adminsdk-fbsvc` que no se usen. Lo ideal es Workload
> Identity Federation con el OIDC de GitHub, que no necesita ninguna clave. Comandos, para que los corra César:

```bash
P=ferias-graneros; SA=gh-deploy-ferias@$P.iam.gserviceaccount.com; RUNTIME=806399320643-compute@developer.gserviceaccount.com
gcloud iam service-accounts create gh-deploy-ferias --project $P --display-name "GitHub deploy ferias"
for r in roles/cloudfunctions.admin roles/firebasehosting.admin roles/firebaserules.admin \
         roles/serviceusage.serviceUsageConsumer roles/artifactregistry.admin roles/firebaseappcheck.viewer; do
  gcloud projects add-iam-policy-binding $P --member="serviceAccount:$SA" --role="$r" --condition=None
done
gcloud iam service-accounts add-iam-policy-binding $RUNTIME --project $P \
  --member="serviceAccount:$SA" --role=roles/iam.serviceAccountUser
gcloud projects add-iam-policy-binding $P --member="serviceAccount:$RUNTIME" --role=roles/cloudbuild.builds.builder --condition=None
# La clave no se imprime: va directo al secreto (stdin) y se borra.
gcloud iam service-accounts keys create /dev/stdout --iam-account $SA 2>/dev/null \
  | GH_TOKEN="$(gh auth token --user muni-graneros)" gh secret set FIREBASE_SERVICE_ACCOUNT -R muni-graneros/venta-puestos
```

Si se mantiene `firebase-adminsdk-fbsvc`, los mismos binding van a esa cuenta (desaconsejado).
`roles/firebaseappcheck.viewer` lo agregué yo y no viene de ningún documento: lo lee
`scripts/verificarTarifas.mjs`. Si no hace falta, se quita.

### 0.4 Identity Platform (`identitytoolkit admin/v2 projects/ferias-graneros/config`)

| Campo | Valor hoy |
|---|---|
| `subtype` | **`FIREBASE_AUTH`**: no se actualizó a Identity Platform |
| `mfa` | **`{"state":"DISABLED"}`** |
| `smsRegionConfig` | **`{"allowlistOnly":{}}`**: lista de permitidos **vacía**, o sea que no se envía SMS a ninguna región |
| `signIn.email` | `enabled: true, passwordRequired: true` |
| `authorizedDomains` | `ferias-graneros.firebaseapp.com`, `ferias-graneros.web.app`, `ferias.municipalidadgraneros.cl` |
| `blockingFunctions` | `{}` |
| `multiTenant` / tenants | `{}`; `v2/projects/…/tenants` → `INVALID_PROJECT_ID` (sin Identity Platform no hay tenants) |
| Usuarios de Auth (`accounts:query`, solo conteos) | 10 en total; **9 con correo verificado y 1 sin verificar**; 0 con MFA enrolada; 0 deshabilitados |
| `usuarios` en Firestore (máscara `tenantId`, `municipioId`, `activo`) | 5 documentos, **ninguno con `tenantId` ni `municipioId`** |
| `ferias` en Firestore | 25 documentos, ninguno con `tenantId` ni `municipioId` |

La documentación de MFA (<https://firebase.google.com/docs/auth/web/multi-factor>) pide: haber pasado a
Identity Platform, la política de regiones SMS ("fully blocking") y que *"MFA requires email verification"*. **El
usuario sin correo verificado no va a poder enrolar.**

### 0.5 App Check (`firebaseappcheck v1`)
- App web: `1:806399320643:web:52f46693fc7ea6d3fbaaf6` (`ferias-graneros-web`, ACTIVE). Es la única.
- `recaptchaEnterpriseConfig`: **configurado**, site key `6LdUuP…`, `tokenTtl 3600s`, `minValidScore 0.5`.
- `recaptchaV3Config`: solo valores por defecto, sin clave secreta cargada. **No hay v3** y no hace falta: el front
  usa `ReCaptchaEnterpriseProvider` (`app/src/lib/firebase.js:83`).
- `debugTokens`: ninguno.
- Enforcement: Firestore y Identity Toolkit en `UNENFORCED`. Es correcto: no hay que activarlo.
- Claves de reCAPTCHA Enterprise: `6LdUuP…` (`ferias-graneros-appcheck`, SCORE) y `6Ldbuv…` (`ferias-graneros`,
  SCORE). **Las dos con `allowedDomains: ["ferias.municipalidadgraneros.cl"]` y nada más.**

**¿Funcionará `registrarVenta` con `enforceAppCheck: true`?** Sí, con dos condiciones:
1. El panel tiene que usarse desde **`https://ferias.municipalidadgraneros.cl`**. En `ferias-graneros.web.app` y en
   `.firebaseapp.com` reCAPTCHA no emite token, porque el dominio no está en la clave, y la función responde
   `no_autorizado`. Hay dos salidas: agregar esos dos dominios a la clave `6LdUuP…` (consola reCAPTCHA) o aceptar que
   el panel solo funciona en el dominio municipal (recomendado: es un solo origen).
2. El secreto `PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY` tiene que ser `6LdUuP…`, la clave registrada en App Check.
   **NO VERIFICADO**: el secreto no se puede leer y en el bundle de la portada no encontré la clave (se carga en otros
   chunks). Se verifica en el navegador después del deploy (§6.3).

---

## 1. Bloqueantes: lo que falta antes de empezar

| # | Bloqueante | Quién | Paso |
|---|---|---|---|
| B1 | APIs deshabilitadas (cloudfunctions, run, cloudbuild, artifactregistry, eventarc, compute, iam) | César (owner) | antes de §6.4 |
| B2 | Roles de la cuenta de deploy para funciones, idealmente en una cuenta nueva | César | antes de §6.4 |
| B3 | Variables de repo `DEPLOY_FUNCTIONS` y `PUBLIC_VENTAS_SERVIDOR`: **no existen** (`gh variable list` muestra solo `DEPLOY_FIREBASE` y `PUBLIC_API_FERIAS_URL`) | César | §6.4 |
| B4 | Los 5 `usuarios/{uid}` no tienen `tenantId`. Si se define `FERIAS_TENANT_ID`, `UsuarioOperativo::desdeFirebase` (`app/Ferias/UsuarioOperativo.php:81`) **rechaza a los 5 operadores** (exchange y notificar-asignación) | César, consola Firestore | **antes** de §6.1 |
| B5 | Reglas de la rama de integración: 83 de 877 tests en rojo, ninguna venta entra. **No desplegar esas reglas** hasta que estén en verde | constructor | antes de §6.3 |
| B6 | Identity Platform sin actualizar, MFA apagado, política SMS vacía, 1 usuario sin correo verificado | César | §6.5 |
| B7 | Sin alerta de presupuesto | administrador de la cuenta de facturación | antes de §6.4 |
| B8 | Las 2 migraciones nuevas (`2026_11_06_120000_create_firebase_identities_table`, `…120001_create_personal_access_tokens_table`) piden `APLICAR_MIGRACIONES=true` en ese único deploy | César | §6.1 |
| B9 | Front: no hay PR abierta en `venta-puestos`. Las ramas `hotfix/claude-formulario-forasteros-20261106`, `feature/minimax-integracion-origin-main-2026-11-05`, `feature/claude-auth-exchange-20261106` y `feature/claude-venta-servidor-20261106` siguen locales o sin PR | Claude/César | §6.2–6.4 |
| B10 | Merge a `main`: lo bloquea `mavis-main-gate` y pide `AUTORIZAR_MAIN=1` del owner | César | cada merge |

Recomendados, no bloqueantes: activar PITR y protección contra borrado en Firestore antes de la venta por servidor;
decidir los dominios de la clave reCAPTCHA (§0.5).

---

## 2. Valores del `.env` de la API (VPS)

Se editan **`/srv/app-ferias/app/.env.host`** (el preflight y el entrypoint lo copian a `/app/.env`:
`desplegar.yml`, preflight) **y** `/srv/app-ferias/app/.env`, para que coincidan. Están a mano: no hay
`secretos-graneros/ferias` ni `materializar.sh`. Hoy no está definida ninguna de las 6 (verificado el 7-nov por
nombre de variable).

| Variable | Valor | Por qué |
|---|---|---|
| `FERIAS_TENANT_ID` | **`municipio-graneros`** | Es un ID lógico, no el tenant de Identity Platform (`config/ferias.php:29`: *"No se deriva del nombre del proyecto Firebase"*). Cumple el regex `^[A-Za-z0-9][A-Za-z0-9_-]{0,63}$` de reglas y front. Es el valor de los tests (`tests/Unit/Ferias/FormularioSinFeriaTest.php:19`), es estable y no depende del proyecto ni del dominio. Sin él, todo `ferias:formulario-*` falla y el formulario sin feria queda cerrado (`FormularioSinFeria::delTenant`, falla cerrada). **No conviene `ferias-graneros`**: ata el tenant al proyecto Firebase y estorba si se cambia de backend. **Requiere B4 hecho antes.** |
| `FERIAS_LEGACY_FIREBASE_AUTH` | **`true`** (temporal) | Con `false`, `routes/ferias.php:124` exige `auth:sanctum` en `notificar-asignacion`, y el front de `main` todavía manda el ID token de Firebase: el aviso de asignación se rompería. Vuelve a `false` en §6.6. |
| `FERIAS_EXIGIR_MFA_API` | `true` (explícito) | Solo se aplica en `/auth/exchange` (`ApiAuthenticationController.php:47`). Mientras el front no use el exchange no afecta a nadie. **No desplegar el front con exchange antes de §6.5**: con MFA apagado, todos recibirían `mfa_requerida`. |
| `SANCTUM_EXPIRATION_MINUTES` | `480` (explícito) | La jornada de feria; es el default de `config/sanctum.php:19`. |
| `FERIAS_MFA_MAX_AGE_MINUTES` | `720` | Default de `.env.example`. |
| `FERIAS_CONTACTO_DATOS` | buzón real de datos personales (lo define el municipio) | Sin la variable se usa `fomentoproductivo@municipalidadgraneros.cl`. Por la Ley 21.719, que lo confirme la unidad responsable. |

Variable de GitHub: `APLICAR_MIGRACIONES=true` **solo** durante el deploy de §6.1 y de vuelta a `false` apenas termine.

---

## 3. Bloqueante B4: backfill del tenant en `usuarios` (antes de §6.1)

Consola de Firebase → Firestore → colección `usuarios` → en cada uno de los **5** documentos, agregar el campo
`tenantId` (string) = `municipio-graneros`. La consola escribe con permisos de owner y no pasa por las reglas.
- Efecto en las reglas: con `municipioFeria == ''` (ninguna feria declara tenant) `mismoMunicipio` sigue dando
  `true`. Las reglas de `usuarios` validan por `diff().affectedKeys()`, así que un campo extra que no cambia no
  rompe las ediciones posteriores (deducción por lectura de las reglas de `main`; se confirma en §6.1).
- Verificación (solo lectura): con la máscara `tenantId`, los 5 documentos tienen que devolver `municipio-graneros`.
- Rollback: borrar el campo. Inocuo mientras `FERIAS_TENANT_ID` no esté definida.

---

## 4. Alerta de presupuesto (no está creada; la crea quien administre la facturación)

Cuenta: **`01450E-FA4AF3-2F96BB`**. Hacen falta `billing.budgets.create` sobre la cuenta (Billing Account
Administrator o Costs Manager) y la API `billingbudgets` habilitada en el proyecto que se cobra la cuota.
Documentación: <https://docs.cloud.google.com/billing/docs/how-to/budget-api> (`POST
https://billingbudgets.googleapis.com/v1/billingAccounts/<id>/budgets`, cabecera `x-goog-user-project`).

Por consola: Facturación → Presupuestos y alertas → Crear → alcance: proyecto `ferias-graneros` → monto fijo
(sugerido: **USD 20/mes**, ajustable) → umbrales 50 %, 90 % y 100 % (gasto real) y 100 % (gasto previsto) → correo a
los administradores de facturación y a César.

Por API (con un token de un administrador de la cuenta):

```bash
curl -X POST "https://billingbudgets.googleapis.com/v1/billingAccounts/01450E-FA4AF3-2F96BB/budgets" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" -H "x-goog-user-project: ferias-graneros" \
  -H "Content-Type: application/json" -d '{
  "displayName": "ferias-graneros mensual",
  "budgetFilter": {"projects": ["projects/ferias-graneros"]},
  "amount": {"specifiedAmount": {"currencyCode": "USD", "units": "20"}},
  "thresholdRules": [{"thresholdPercent": 0.5},{"thresholdPercent": 0.9},{"thresholdPercent": 1.0},
                     {"thresholdPercent": 1.0, "spendBasis": "FORECASTED_SPEND"}]}'
```

`currencyCode` tiene que ser la moneda de la cuenta (NO VERIFICADA: no tengo acceso a la cuenta). Un presupuesto
**solo avisa, no corta el gasto**. El techo real lo ponen `maxInstances: 10` de la función, la política SMS solo +56
y las cuotas de Identity Toolkit.

**Costos esperados** (<https://cloud.google.com/identity-platform/pricing>, consultado el 7-nov):
- MAU nivel 1 (email): **de 0 a 50.000 gratis** (siguiente tramo USD 0,0055).
- SMS de teléfono y MFA: **Chile (CL) USD 0,03 por SMS**; *"The first ten SMS that you send per day are not
  billed."* Con unos 10 operadores y un SMS por login al día, el costo es prácticamente 0. El riesgo es el abuso (SMS
  pumping), que se cierra con la política solo `CL`.
- Cloud Functions/Run: con el volumen de una feria municipal queda dentro de la capa gratuita (estimación, no
  medida).

---

## 5. Antes de cualquier deploy (cada vez)
1. `/home/cesar/Dev/scripts/sesion estado <repo>` y `git -C <repo> status`: hay otras sesiones paralelas.
2. Un solo deploy a la vez por repo (merge a `main` **o** `workflow_dispatch`, nunca los dos).
3. Línea base: API `a9dd9a8aaa5bab654ebb6693240a62ac866bd4ee`; front `main` `b97336bc` (hosting live del 5-nov
   13:50 hora de Chile).

---

## 6. Orden de despliegue

### 6.1 API (`ferias-api-graneros`): sin feria, forasteros, Sanctum y tablas nuevas
Requisitos: B4 hecho; `.env.host` y `.env` editados como en §2; la release a `main` contiene `develop` con
`feature/claude-api-formulario-sin-feria-20261106` e integración (hoy la única PR abierta es
#27 `release/claude-ferias-api-3-20261104 → main`: **comprobar que incluye esas ramas** o rehacer la release).

```bash
export GH_TOKEN="$(gh auth token --user muni-graneros)"
gh variable set APLICAR_MIGRACIONES -b true -R muni-graneros/ferias-api-graneros
# merge de la release (con AUTORIZAR_MAIN=1 de César) → CI → desplegar.yml por workflow_run
gh run list -R muni-graneros/ferias-api-graneros --workflow desplegar.yml -L 3
gh run watch <id> -R muni-graneros/ferias-api-graneros
gh variable set APLICAR_MIGRACIONES -b false -R muni-graneros/ferias-api-graneros   # SIEMPRE, salga como salga
```

Qué hace el workflow, en orden: respaldo (`backup:run --only-db`), preflight `arranque:comprobar` con el `.env`
real (si falla, no toca nada), `migrate --force` (solo con la variable en true) y `up --wait`. Ante cualquier fallo,
una trampa EXIT vuelve a `.ultimo-sha-desplegado`.

Verificación:
- `ssh graneros` → `runuser -u app-ferias -- env XDG_RUNTIME_DIR=/run/user/1013 DOCKER_HOST=unix:///run/user/1013/docker.sock docker ps --format '{{.Names}} {{.Image}}'`
  muestra el sha nuevo en `frankenphp` y `worker`.
- `curl -fsS https://api-ferias.municipalidadgraneros.cl/up` → 200.
- En el worker: `php artisan migrate:status` incluye las dos tablas de `2026_11_06` como `Ran`.
- `php artisan ferias:formulario-estado <id>` ya no dice "FERIAS_TENANT_ID no está configurado".
- Un operador inicia sesión en el panel actual y avisa una asignación (camino legacy): responde 2xx.

Rollback:
- Imagen: `gh workflow run desplegar.yml --ref main` sobre el commit anterior (el disparo manual queda exento del
  chequeo de ancestro) o el revert de la release. La trampa ya revierte sola si falla la salud.
- Esquema: las dos migraciones solo **crean** tablas; volver a la imagen anterior las deja huérfanas sin romper
  nada. Si hay que deshacerlas: `php artisan migrate:rollback --step=2` en el worker **antes** de volver a la imagen,
  o restaurar el respaldo de esa corrida.
- Variables: quitar `FERIAS_TENANT_ID` del `.env.host` y del `.env`, y reiniciar con
  `docker compose --env-file .env.host … up -d` (vuelve al comportamiento de antes).

### 6.2 Hotfix del front: formulario de forasteros y sin feria (urgente, lunes 9-nov)
Rama `hotfix/claude-formulario-forasteros-20261106` (sale de `main`; trae las reglas de `main`, sin las de
integración).
```bash
# PR hotfix → main, merge con AUTORIZAR_MAIN=1; después, deploy MANUAL:
gh workflow run ci-cd.yml --ref main -R muni-graneros/venta-puestos
gh run watch <id> -R muni-graneros/venta-puestos
```
Verificación: el resumen del job muestra el sha256 de `firestore.rules` (que coincida con
`sha256sum app/firestore.rules` local); Hosting → historial de releases con la hora del run; en
`https://ferias.municipalidadgraneros.cl/inscripcion/<id-del-formulario>` se envía una inscripción de prueba con una
comuna distinta de Graneros (debe entrar) y otra con Graneros, CUT 06106 (debe rechazarse con su mensaje). La consola
del navegador no debe mostrar errores de CSP ni de App Check.
Rollback: Firebase Console → Hosting → release anterior → **Rollback** (instantáneo). Las reglas se vuelven a
publicar con `firebase deploy --only firestore:rules` desde el commit anterior, o con un `workflow_dispatch` tras
revertir en `main`.

### 6.3 Integración del front (`feature/minimax-integracion-origin-main-2026-11-05`)
**Bloqueada por B5.** Requisitos: los 877 tests de reglas en verde (presupuesto de 1.000 expresiones) y **sin**
`apiAuth.js`/exchange (eso va en §6.6).
Deploy igual que en §6.2. Verificación: una venta en el navegador (con la marca `ventaServidor` sin poner) en una
feria de prueba, de punta a punta; historial de reglas; en DevTools, que App Check pida un token a
`content-firebaseappcheck.googleapis.com` y responda 200 (así se confirma que la site key del bundle es `6LdUuP…`).
Rollback: Hosting → release anterior, más el redeploy de las reglas del commit anterior. **Las reglas no tienen
rollback automático en la consola**: guardar el `firestore.rules` vivo antes (Firestore → Reglas → historial).

### 6.4 Cloud Function `registrarVenta`
Requisitos: B1, B2, B7 y §6.3 desplegado; la rama `feature/claude-venta-servidor-20261106` mergeada.
Una vez (César, owner): crear la política de limpieza de Artifact Registry para que el deploy no interactivo no
falle: `npx -y firebase-tools@15.34.0 functions:artifacts:setpolicy --location southamerica-west1 --project ferias-graneros`
(el repositorio `gcf-artifacts` existe recién después del primer deploy; si da error antes, correrlo tras el primero).
```bash
gh variable set DEPLOY_FUNCTIONS -b true -R muni-graneros/venta-puestos
gh workflow run ci-cd.yml --ref main -R muni-graneros/venta-puestos     # paso "Desplegar funciones"
```
Parámetro: `VENTAS_EXIGIR_MFA` (`defineBoolean`, default `true`). En modo no interactivo firebase-tools tiene que
resolverlo con el default; si el deploy pide un valor, agregar `app/functions/.env.ferias-graneros` con
`VENTAS_EXIGIR_MFA=true` (NO VERIFICADO con la 15.34.0. Ojo: `firebase.json` ignora `.env*` al subir, pero la CLI
los lee igual para los parámetros).
Verificación:
- `npx -y firebase-tools@15.34.0 functions:list --project ferias-graneros` → `registrarVenta`, v2, `southamerica-west1`, callable.
- Sin token: `curl -s -X POST https://southamerica-west1-ferias-graneros.cloudfunctions.net/registrarVenta -H 'Content-Type: application/json' -d '{"data":{}}'` → 401 `UNAUTHENTICATED` (lo corta App Check o auth).
- Logs: `firebase functions:log --only registrarVenta`.
- **Todavía no se enciende la venta por servidor**: con MFA apagado, todas las llamadas reales devuelven `no_autorizado`.
Rollback: `gh variable set DEPLOY_FUNCTIONS -b false` (los deploys siguientes no la tocan) y, si hay que sacarla:
`npx -y firebase-tools@15.34.0 functions:delete registrarVenta --region southamerica-west1 --project ferias-graneros --force`.
Mientras ninguna feria tenga `ventaServidor: true`, la función no recibe tráfico.

### 6.5 Identity Platform, MFA y política SMS (César, consola o REST con token de owner)
Requisitos: la pantalla de enrolamiento MFA publicada (rama `feature/claude-auth-exchange-20261106` o la que la
traiga) y el usuario sin correo verificado ya verificado o dado de baja.

1. **Actualizar a Identity Platform:** Firebase Console → Authentication → Settings → *Upgrade to Firebase
   Authentication with Identity Platform*. Hay que tratarlo como **irreversible**: no conozco un downgrade documentado.
   Verificación: `config.subtype` pasa a `IDENTITY_PLATFORM`.
2. **Política SMS solo Chile, ANTES de habilitar SMS:** consola: Authentication → Settings → *SMS region policy* →
   Allow → `Chile (+56)`. Por REST:
   ```bash
   TOKEN=$(gcloud auth print-access-token)
   curl -X PATCH "https://identitytoolkit.googleapis.com/admin/v2/projects/ferias-graneros/config?updateMask=smsRegionConfig" \
     -H "Authorization: Bearer $TOKEN" -H "x-goog-user-project: ferias-graneros" -H "Content-Type: application/json" \
     -d '{"smsRegionConfig":{"allowlistOnly":{"allowedRegions":["CL"]}}}'
   ```
   Códigos CLDR de dos letras; la forma `allowlistOnly.allowedRegions` es la del recurso `identityplatform/config`
   (referencia Pulumi/Terraform: <https://www.pulumi.com/registry/packages/gcp/api-docs/identityplatform/config>). La
   documentación de Firebase (<https://firebase.google.com/docs/auth/web/phone-auth>) solo describe el paso por consola.
   Verificación: `GET …/config` → `smsRegionConfig.allowlistOnly.allowedRegions == ["CL"]`.
3. **Habilitar MFA por SMS:** consola: Authentication → Sign-in method → Advanced → *SMS Multi-factor
   Authentication* → Enable. Agregar 1 o 2 **números de prueba** (la documentación lo recomienda para no gatillar
   el throttling). Por REST:
   ```bash
   curl -X PATCH "https://identitytoolkit.googleapis.com/admin/v2/projects/ferias-graneros/config?updateMask=mfa" \
     -H "Authorization: Bearer $TOKEN" -H "x-goog-user-project: ferias-graneros" -H "Content-Type: application/json" \
     -d '{"mfa":{"state":"ENABLED","enabledProviders":["PHONE_SMS"]}}'
   ```
4. **TOTP (recomendado como segundo factor, sin costo y sin depender de la cobertura):** el SDK web 12.19 lo soporta
   (`docs/MFA.md`, <https://firebase.google.com/docs/auth/web/totp-mfa>). Se activa en el mismo PATCH:
   `"mfa":{"state":"ENABLED","enabledProviders":["PHONE_SMS"],"providerConfigs":[{"state":"ENABLED","totpProviderConfig":{"adjacentIntervals":5}}]}`.
   Solo si la pantalla de enrolamiento ofrece TOTP; si no, queda para después.
5. **Enrolamiento:** cada uno de los 10 usuarios de Auth enrola su factor desde la pantalla publicada. Seguimiento
   con `accounts:query` (contar `mfaInfo`; solo conteo, sin PII).
Rollback: `mfa.state = DISABLED` (PATCH `updateMask=mfa`). La política SMS puede quedarse (es más restrictiva).
El paso a Identity Platform no se revierte.

### 6.6 Exigir MFA en todo: Sanctum y venta por servidor
Requisitos: los 10 usuarios activos con MFA enrolada (o dados de baja).
1. Front con exchange (`feature/claude-auth-exchange-20261106`) desplegado como en §6.2. Verificación: el login de
   un operador con MFA hace `POST /api/v1/auth/exchange` y recibe 200 con token; `GET /api/v1/auth/me` da 200; uno
   sin MFA recibe `mfa_requerida`.
2. API: `.env.host`/`.env` → `FERIAS_LEGACY_FIREBASE_AUTH=false` y reinicio (`docker compose --env-file .env.host
   -f docker-compose.yml -f docker-compose.prod.yml up -d`, más `php artisan config:cache` y `octane:reload` como en
   el workflow). Verificación: `notificar-asignacion` con un ID token de Firebase → 401; con el Bearer de Sanctum → 2xx.
3. Venta por servidor: `gh variable set PUBLIC_VENTAS_SERVIDOR -b true -R muni-graneros/venta-puestos` y nuevo
   `workflow_dispatch`. Después, un usuario `devs` pone `ferias/{feriaDePrueba}.ventaServidor = true`, se vende ahí
   (comprobar `ventaId`, cupo, bitácora `venta_registrada` y `operaciones_venta`) y recién entonces se pasa a ferias
   reales, una por una.
Rollback:
- Venta: `ventaServidor: false` en la feria (instantáneo, sin redeploy; `docs/venta-servidor.md` §Rollback).
- Sanctum: `FERIAS_LEGACY_FIREBASE_AUTH=true` y reinicio.
- Front: Hosting → release anterior.
- MFA en la API, solo en una emergencia: `FERIAS_EXIGIR_MFA_API=false`. Contradice la decisión de César (MFA
  obligatoria): dejarlo registrado.

---

## 7. Pendientes que no bloquean, pero conviene registrar
- `operaciones_venta` sin TTL ni retención, y sin rate limit por operador ni `consumeAppCheckToken`
  (`docs/venta-servidor.md` §Pendiente).
- Firestore sin PITR ni protección contra borrado: activarlos antes de §6.6, porque la venta por servidor escribe con
  Admin SDK y se salta las reglas.
- Tres claves vivas en `firebase-adminsdk-fbsvc`: inventariar cuál usa cada sistema (API en el VPS y deploy) y revocar
  las demás.
- `docs/deploy-produccion.md` §2 no coincide con el IAM real (los roles que lista no están asignados explícitamente):
  corregirlo cuando se cree la cuenta de deploy.

## Paso previo añadido por el arquitecto (7-nov): permisos de los admins actuales
Antes de desplegar `vp-permisos-granulares` (deniega por defecto) y la API sincronizada: asignar en `usuarios/{uid}.permisos`
de cada admin actual los permisos que hoy usa (por defecto, todos los de la lista salvo decisión de César), con el
preflight en verde. Sin esto, los admins pierden botones y el aviso de asignación.
- Formulario del lunes: nombre «Formulario temporal» (César, 7-nov). Crear con ferias:formulario-crear tras el deploy de la API; sin preguntas extra salvo aviso.
- Migración adicional (rama api-textos-notificaciones): 2026_11_06_130000_create_contenido_de_feria_tables. Va en el mismo deploy con APLICAR_MIGRACIONES=true si esa rama entra en el release de la API.

## Deuda registrada (7-nov): tenant en modo compatibilidad
La API acepta ferias/usuarios SIN tenant (proyecto de un solo municipio; 25 ferias y 5 usuarios sin tenant). Revisión de
seguridad automática lo marcó como regresión (FirestoreRest::feriaPerteneceAlTenant). No explotable hoy (no hay datos de
otro municipio). Criterio de salida: backfill de municipioId (slug vp-backfill-tenant) + filtro del listado por municipio
en el panel (slug vp-listado-ferias-tenant) → luego modo estricto (rechazar sin tenant) detrás de una bandera de config.
Bloquea agregar un segundo municipio al proyecto hasta cerrarla.
- Tras integracion-front v2 (acciones nuevas y permiso exportar_contacto en permisos.js): regenerar el contrato JSON de permisos de la API (api-sincronizacion) y correr su test de paridad antes del release 2 de la API.
- Tras desplegar funciones: encender configuracion/funciones.usuariosServidor=true (cierra M-3 de la auditoría de funciones).
- api-contrato-permisos: en pausa hasta que integracion-front quede aprobada; regenerar desde el permisos.js FINAL y decidir el alias configurar_ferias en ambos lados a la vez.

## Deuda: aprobación provisional vieja `revision-rama-2026-11-03` (venta-puestos)
- 7-nov 21:20: `confirmar` con Claude dio CAMBIOS (revision-4.md): faltan corridas verdes registradas tras fb41c48 y acotar el alcance a sus 5 commits. Su código ya está en main vía el release (PR #25, CI completo verde).
- Para el PR #33 de sincronización main→develop se usó `ARQ_PERMITIR_PROVISIONAL=1` (fast-forward de lo ya revisado). Pendiente: re-verificar ese slug o archivarlo.
- 8-nov: retirada por decisión de César la deuda provisional `revision-rama-2026-11-03` (plan de cupo de un solo puesto, superado por la venta multi-puesto en producción; ronda 5 con verificaciones verdes pero plan obsoleto). Copia del registro: `~/.local/state/minimax-arquitecto/pendientes.tsv.bak-20261108`.
