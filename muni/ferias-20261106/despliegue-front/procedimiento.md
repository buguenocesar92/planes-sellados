# Procedimiento: release `release/ferias-front-20261106` a producción (`ferias-graneros`, Blaze)

Preparado el 2026-11-07 en modo solo lectura (`git show` sobre la rama, `gh` de lectura y GET a las APIs de Firebase
con el token de firebase-tools de César). **No se ejecutó ningún paso que escriba.** Hora: Chile (-03:00).

```bash
export GH_TOKEN="$(gh auth token --user muni-graneros)"; R=muni-graneros/venta-puestos
FT="npx -y firebase-tools@15.34.0"; P=ferias-graneros; REL=release/ferias-front-20261106
B=/home/cesar/Dev/reports/muni/ferias-20261106/ops/blaze; D=/home/cesar/Dev/reports/muni/ferias-20261106/despliegue-front
V=/home/cesar/Dev/muni/venta-puestos
```

## BLOQUEANTE NUEVO (encontrado al preparar esto)

**Con los datos de hoy, el preflight del job deploy falla y no publica nada.** Lo corrí en modo lectura con la lógica
exacta del release (`$D/preflight-solo-lectura.mjs`):

```
21 errores claves_no_autorizadas (ferias): 21 × `id`, más `categorias`+`preciosCategorias` (K3MH…) y `administradores` (mTwb…)
::notice::preflight: 5 usuarios (5 activos), 25 ferias (0 con municipio)
--estricto: 55 errores {claves_no_autorizadas:21, feria_sin_municipio:25, espejo_sin_municipio:4, usuario_sin_municipio:5}
```

- **No lo bloquea el tenant.** En modo normal (el del deploy) los 5 usuarios sin tenant y las 25 ferias sin
  municipio pasan: ningún admin o alcalde tiene tenant y ninguna feria lo tiene. Lo que bloquea es `id`, el campo
  redundante que escribía el panel viejo (`GestionFerias.jsx:20`, nota 4). En las 21 ferias es **idéntico al id del
  documento** (lo comprobé sin imprimir valores), así que se puede borrar sin perder nada.
- Por qué el bloqueo es correcto: `clavesFeriaAutorizadas()` (`firestore.rules:174`) hace `hasOnly` sobre la imagen
  completa del documento después de escribir (`request.resource.data`). Si el `id` sigue guardado, **ninguna de las
  21 ferias se podría editar desde el panel** con las reglas nuevas.
- `categorias` / `preciosCategorias` (arrays de 8 y 7 elementos) y `administradores` (array de 4) son campos
  heredados: **decide César** si se borran (respaldo antes) o si se agregan a la lista blanca, lo que exige un
  cambio de reglas y de preflight con su plan.
- **`B4` del RUNBOOK (§3: poner `tenantId` solo en los 5 usuarios) está CONTRAINDICADO con este release.** Si
  `devs`, `admin` o `alcalde` tienen tenant y hay ferias sin municipio, el preflight da
  `ferias_sin_municipio_fuera_del_listado` y vuelve a bloquear. El tenant se pone después, con el backfill atómico
  (paso 8).

## 0. Estado del repo y de producción (leído hoy)

| Hecho | Valor |
|---|---|
| `origin/main` | `fef8667` (PR #24, hotfix CSP, 7-nov 07:03) |
| `origin/develop` | `7e1b11e` (PR #22, 6-nov) |
| `git log --oneline origin/main..$REL \| wc -l` | **334** (main 0 por delante) |
| `git merge-base origin/main $REL` | `fef8667` = `origin/main`: el release contiene todo `main` |
| `develop..$REL` / `$REL..develop` | 649 / **0**: el release contiene todo `develop` |
| `develop` vs `main` | 124 commits en develop que no están en main y 439 en main que no están en develop. Ambos quedan dentro del release |
| Workflows del release | solo `ci-cd.yml`. **No hay job `backfill-tenant`**: está en `feature/claude-backfill-tenant-v2-20261107` (7 commits por delante del release, sin mergear) |
| Hosting `live` | `sites/ferias-graneros/versions/f22490cd13ab3fad`, release 2026-11-07T10:38:33Z (**línea base para el rollback**) |
| Reglas vivas | `projects/ferias-graneros/rulesets/1c6c57d1-79a2-445b-a9ba-a39beae61fd2` (sha256 del archivo en `main` = `4810bc22…801b`; en el release = `26f31f6e…0ef0`) |
| Cloud Functions | 0 |
| `configuracion/funciones` | no existe (404) |
| Último run | 42362309934 `workflow_dispatch` main, success; ninguno en curso; 0 PR abiertas |
| Environment `production` | sin reglas de protección, sin variables ni secretos propios |

## 1. Cómo se despliega

`ci-cd.yml` del release: `aislamiento` → `test` → `build`, los tres en el runner `municipal-pr`; luego `deploy`, en
`munigraneros`, que corre **solo con `workflow_dispatch` sobre `refs/heads/main` y `DEPLOY_FIREBASE == 'true'`**.
Un push a main no despliega. Los pasos de `deploy`, en orden:

1. Comprueba que la definición del workflow viene de main y descarga `dist-produccion` (no recompila). Corre `verificarBundle`.
2. «Desplegar»: `verificarTarifas` (aviso), **`preflightDatosReglas.mjs` (bloqueante)** y
   `deploy --only hosting,firestore:rules`. Hosting y reglas salen juntos y no se pueden separar.
3. Constancia: el sha256 de las reglas queda en el resumen del job.
4. Índices: solo si `DEPLOY_INDEXES == 'true'`. Hoy no está definida, así que no se despliegan.
5. Funciones: solo si `DEPLOY_FUNCTIONS == 'true'`. Genera `functions/.env.ferias-graneros` desde
   `FUNCIONES_*_EXIGIR_MFA` y corre `deploy --only functions`, que publica **10 callables v2** en
   `southamerica-west1`.
6. Borra la credencial y el dotenv (`always()`).

**Pasos (después del paso 0 de limpieza de datos, §3):**

```bash
# 1a. PR release → main (sin --delete-branch)
gh pr create -R $R --base main --head $REL --title "release: front ferias 2026-11-06" --body "Ver procedimiento.md"
gh pr checks <N> -R $R --watch          # aislamiento/test/build verdes; deploy = skipped
# 1b. merge (gate mavis: César)
AUTORIZAR_MAIN=1 gh pr merge <N> -R $R --merge --match-head-commit "$(git -C $V rev-parse origin/$REL)"
gh pr view <N> -R $R --json state,mergeCommit   # MERGED + oid; anotar el sha
# 1c. sincronizar develop (develop ⊂ main tras el merge ⇒ fast-forward)
git -C $V fetch origin && git -C $V merge-base --is-ancestor origin/develop origin/main && echo FF-OK
gh pr create -R $R --base develop --head main --title "sync: main → develop tras release front"   # merge con --merge
```
Verificación: `git log --oneline origin/main..origin/$REL | wc -l` = 0 y `git log origin/main..origin/develop` vacío
tras el sync.

## 2. Variables de GitHub

Hoy existen solo **`DEPLOY_FIREBASE=true`** y **`PUBLIC_API_FERIAS_URL=https://api-ferias.municipalidadgraneros.cl`**.
Los 9 secretos están: `FIREBASE_PROJECT_ID`, `FIREBASE_SERVICE_ACCOUNT`, `PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY`,
`PUBLIC_FIREBASE_{API_KEY,APP_ID,AUTH_DOMAIN,MESSAGING_SENDER_ID,PROJECT_ID,STORAGE_BUCKET}`.

| Variable (`vars.*` que lee el workflow) | Fase 1 | Si no se define |
|---|---|---|
| `DEPLOY_FIREBASE` | `true` (ya está) | no despliega |
| `PUBLIC_API_FERIAS_URL` | ya está | el build falla |
| `DEPLOY_FUNCTIONS` | **`true`** | no publica las funciones |
| `PUBLIC_FUNCIONES_ACTIVAS` | **`true`** | vacío ⇒ pantallas por la ruta sin funciones |
| `PUBLIC_VENTAS_SERVIDOR` | **`false`** (explícito) | vacío ⇒ apagado |
| `PUBLIC_API_AUTH_MODO` | `firebase` | default `firebase` |
| `PUBLIC_EXIGIR_MFA_OPERADORES` | `false` | default `false` |
| `FUNCIONES_EXIGIR_MFA`, `FUNCIONES_ADMIN_EXIGIR_MFA`, `FUNCIONES_REPORTES_EXIGIR_MFA` | sin definir | `false` |
| `FUNCIONES_VENTAS_EXIGIR_MFA` | **recomiendo `true`** (ver §6) | `false` |
| `DEPLOY_INDEXES` | sin definir (decisión, §6) | no publica índices |

```bash
gh variable list -R $R > $D/vars-antes.txt
for kv in DEPLOY_FUNCTIONS=true PUBLIC_FUNCIONES_ACTIVAS=true PUBLIC_VENTAS_SERVIDOR=false \
          PUBLIC_API_AUTH_MODO=firebase PUBLIC_EXIGIR_MFA_OPERADORES=false; do gh variable set "${kv%%=*}" -b "${kv#*=}" -R $R; done
# opcional (recomendado): gh variable set FUNCIONES_VENTAS_EXIGIR_MFA -b true -R $R
gh variable list -R $R      # verificar valores exactos (true/false en minúsculas: el paso de funciones aborta con otro valor)
```
Rollback: `gh variable delete <NOMBRE> -R $R` y un dispatch nuevo (las `PUBLIC_*` se hornean en el bundle).

## 3. Preflight de datos, limpieza y orden

**Cómo correr el preflight en modo lectura** (con el token de firebase-tools de César, solo GET; no usa el JSON de la
cuenta de servicio ni lo necesita en local):
```bash
$FT projects:list >/dev/null      # renueva el token
M=$(mktemp -d); git -C $V show origin/$REL:app/scripts/preflightDatosReglas.mjs > $M/preflight.mjs
echo 'export async function tokenDeAcceso(){return null}' > $M/verificarTarifas.mjs
node $D/preflight-solo-lectura.mjs $M/preflight.mjs $P ; echo "exit=$?"   # hoy: exit=1, 21 claves_no_autorizadas
```
En CI el mismo script usa `FIREBASE_SERVICE_ACCOUNT` (`firebase-adminsdk-fbsvc`) vía `tokenDeAcceso` y el alcance
`datastore`. Esa cuenta tiene `firebase.sdkAdminServiceAgent`, pero `docs/deploy-produccion.md` pide
`datastore.viewer`. Lo confirma la primera corrida: con un 403 falla cerrado y no publica nada.

**Orden correcto:**
1. **Respaldo** (lectura): exportar las 25 ferias con `ops/_fs.py` o un GET de la colección a
   `ops/respaldos/limpieza-claves-ferias/ferias-AAAAMMDD.json` (modo 600; contiene datos de negocio, no PII de
   usuarios).
2. **Limpieza de claves (owner, autoriza César).** Por cada feria marcada, un PATCH REST que borra los campos
   (`updateMask.fieldPaths=id` sin el campo en el cuerpo; el campo se elimina). Lleva la precondición
   `currentDocument.updateTime=<el leído>` para no pisar una edición concurrente:
   `PATCH https://firestore.googleapis.com/v1/projects/ferias-graneros/databases/(default)/documents/ferias/<ID>?updateMask.fieldPaths=id&currentDocument.updateTime=<ts>`
   con cuerpo `{"fields":{}}`. `categorias`, `preciosCategorias` y `administradores` solo se borran si César lo
   decide. El script no existe: hay que escribirlo con plan (flujo único) o hacerlo a mano desde la consola en 21
   documentos. Las reglas vivas de main no se ven afectadas por quitar `id`.
   Verificación: el preflight de lectura da **exit=0** (`25 ferias (0 con municipio)`, sin errores).
3. Variables (§2) → PR y merge (§1) → `gh workflow run ci-cd.yml --ref main -R $R` y `gh run watch <id> -R $R`.
   Hosting, reglas y funciones salen en el mismo run. El preflight corre de nuevo dentro del job.
4. **Backfill del tenant: después, en otro PR.** `feature/claude-backfill-tenant-v2-20261107` → main, merge
   con `AUTORIZAR_MAIN=1`. Después `gh workflow run backfill-tenant.yml --ref main -f modo=dry-run -f tenant=municipio-graneros -R $R`.
   Revisar en el log `::notice::backfill: <n> escrituras (ferias 25, espejos ≤5, usuarios 5)` y que no haya
   conflictos. El script simula el estado final y corre el preflight antes de escribir, así que **sin la limpieza
   del paso 2 se niega**. Después, `-f modo=aplicar`; solo lo acepta si lo dispara el owner. Tiene que ir **después
   de las reglas nuevas**: las reglas de main rechazan `municipioId` en los espejos (plan vp-backfill-tenant,
   diagnóstico 6). Verificación: el preflight de lectura `--estricto` da 0 errores. El modo estricto de la API
   (`FERIAS_TENANT_ESTRICTO`) se enciende recién entonces.
   Rollback: borrar `municipioId` de los documentos con el mismo PATCH y su respaldo.

## 4. CSP y headers (`app/firebase.json` del release)

- Páginas del release (`app/src/pages`): `/`, `dashboard`, `gestion-puestos`, `presentacion`, `inscritos`,
  `usuarios`, `historial`, `reportes`, `formularios` e `inscripcion`. **No hay páginas propias de bitácora ni de
  plantillas**: viven dentro de las páginas anteriores.
- Todas tienen bloque CSP más `X-Frame-Options`: un bloque explícito para cada una, más `/!(inscripcion)/**`, `/` y
  `/index.html`. `/inscripcion/**` tiene su propio bloque, que permite el iframe desde `municipalidadgraneros.cl`.
- `connect-src` del panel incluye **`https://southamerica-west1-ferias-graneros.cloudfunctions.net`**, además de
  `content-firebaseappcheck`, `identitytoolkit`, `securetoken`, `www.google.com` y la API.
  **`run.app` no está, y no hace falta:** el cliente usa `httpsCallable(nombre)` (`funcionesCliente.js:57`,
  `ventaServidorCliente.js:26`), que va al dominio `cloudfunctions.net`. Solo se necesitaría con
  `httpsCallableFromURL`. `/inscripcion/**` no llama funciones y no tiene el dominio, y está bien que no lo tenga.
- Verificación post-deploy (las rutas sin barra final pueden redirigir: probar ambas):
```bash
for p in / /dashboard/ /gestion-puestos/ /presentacion/ /inscritos/ /usuarios/ /historial/ /reportes/ /formularios/ /inscripcion/ /reportes; do
  printf '%-18s ' $p; curl -s -o /dev/null -D - "https://ferias.municipalidadgraneros.cl$p" | awk 'NR==1{printf $2" "} tolower($0)~/^content-security-policy/{printf (index($0,"cloudfunctions.net")?"CSP+fn":"CSP")}' ; echo
done   # esperado: 200 (o 301→200) y CSP en todas; CSP+fn en todas salvo /inscripcion/
```

## 5. Post-deploy

| # | Paso | Comando | Verificación | Rollback |
|---|---|---|---|---|
| 5.1 | Primer dispatch | `gh workflow run ci-cd.yml --ref main -R $R` | Hosting y reglas en verde; resumen con sha256 de reglas = `26f31f6e…`. El paso de funciones muestra 10 `Successful create operation` y **luego rojo esperado** por la política de limpieza (`Functions successfully deployed but could not set up cleanup policy`) | Hosting: `$FT hosting:clone $P:f22490cd13ab3fad $P:live`. Reglas: consola → Reglas → historial → ruleset `1c6c57d1…`, o deploy de `firestore:rules` desde `fef8667` |
| 5.2 | Política de artefactos (César, owner) | `$FT functions:artifacts:setpolicy --location southamerica-west1 --project $P` | Si se repite, dice que no hay cambios | `… setpolicy --none --location southamerica-west1 --project $P` |
| 5.3 | Re-dispatch | igual que 5.1 | Job verde; `$FT functions:list --project $P` = **10**: `registrarVenta`, `adminGuardarUsuario`, `adminGuardarEquivalencias`, `adminGuardarSectores`, `adminGuardarPlantilla`, `adminCrearFeriaDesdePlantilla`, `bitacoraConsultar`, `bitacoraExportar`, `reporteVentas`, `reporteExportar` | `$FT functions:delete <las 10> --region southamerica-west1 --project $P --force` + `DEPLOY_FUNCTIONS=false` |
| 5.4 | Humo | curl de §4; `curl -s -o /dev/null -w '%{http_code}' -X POST https://southamerica-west1-ferias-graneros.cloudfunctions.net/registrarVenta -H 'Content-Type: application/json' -d '{"data":{}}'` | Páginas en 200 con CSP; el callable sin token responde **401** (nunca 200 ni 404) | — |
| 5.5 | App Check en Chrome real | Procedimiento 21:50 de `$B/orden-activacion.md` | `exchangeRecaptchaEnterpriseToken` 200; `reporteVentas` o `adminGuardarSectores` 200 con `X-Firebase-AppCheck`; consola sin violaciones de CSP | `PUBLIC_FUNCIONES_ACTIVAS=false` + dispatch |
| 5.6 | Identity Platform (el upgrade es **irreversible**) | `$B/identity-platform.sh --dry-run`, luego `--aplicar` (sin TOTP) | `subtype IDENTITY_PLATFORM`, `smsRegionConfig.allowlistOnly.allowedRegions ["CL"]`, `mfa ENABLED PHONE_SMS`; el login con clave sigue funcionando; un número +54 o +1 se rechaza; César enrola y al volver a entrar le pide el código | MFA: `PATCH …/config?updateMask=mfa` `{"mfa":{"state":"DISABLED"}}`. El upgrade no se puede revertir |
| 5.7 | Interruptor (un `devs`, **después** de 5.3 y 5.5) | Consola: `configuracion/funciones` = `{ usuariosServidor: true, actualizado: <timestamp> }`. Las reglas (`:1808`) solo aceptan esas dos claves | Guardar un usuario por la pantalla da 200 y queda en la bitácora; un `updateDoc` directo a `usuarios/*.feriasAsignadas` da permiso denegado | `usuariosServidor: false` |
| 5.8 | Cierre | `gh variable list -R $R > $D/vars-despues.txt`; `$B/identity-platform.sh > $D/ip-despues.txt`; informe y `avisar-telegram "venta-puestos: release front desplegado"` | — | — |

## 6. Riesgos y decisiones abiertas

1. **(Bloqueante) Limpieza de las 21 ferias.** Quitar `id` es seguro. Falta que César decida qué hacer con
   `categorias`, `preciosCategorias` y `administradores`, y si la limpieza se hace a mano en la consola o con un
   script con plan.
2. **B4 del RUNBOOK §3 debe anularse.** Poner `tenantId` solo en los usuarios bloquea este deploy. El tenant entra
   por el backfill atómico, después de las reglas.
3. **`FUNCIONES_VENTAS_EXIGIR_MFA` sin definir = `false`.** El front no llama a `registrarVenta` con
   `PUBLIC_VENTAS_SERVIDOR=false`, pero el callable queda publicado. Un vendedor autenticado y con App Check podría
   invocarlo sin MFA. La decisión anterior de César es MFA obligatoria para vender: recomiendo `true`.
   `REPORTES` en `false` en fase 1; con `true`, los reportes fallan hasta que todos enrolen.
4. **Hosting y reglas salen juntos.** Los clientes con el service worker viejo pegan contra las reglas nuevas
   hasta recargar. Conviene desplegar fuera del horario de feria y pedir a los operadores que recarguen.
5. **Lectura de Firestore por la cuenta de deploy** sin verificar (§3). Un 403 falla cerrado, sin daño, pero hay que
   asignar `roles/datastore.viewer` a `firebase-adminsdk-fbsvc`.
6. **Índices.** `DEPLOY_INDEXES` no está definida. Si las pantallas nuevas (reportes, bitácora, formularios)
   necesitan índices compuestos que no existen, las consultas fallan en producción. Hay que comparar
   `app/firestore.indexes.json` del release con `$FT firestore:indexes --project $P` antes del dispatch y decidir si
   se enciende `DEPLOY_INDEXES` una vez.
7. **Primer run en rojo esperado** (política de limpieza): no relanzar a ciegas. Primero 5.2.
8. Siguen pendientes de RUNBOOK: el presupuesto B7, las 3 claves vivas de `fbsvc`, PITR y protección contra borrado
   antes de la venta por servidor.
9. Gates: el merge a main requiere `AUTORIZAR_MAIN=1` de César. El `aplicar` del backfill solo lo dispara el owner.
   El environment `production` no tiene revisores, así que el único freno es el dispatch manual.
