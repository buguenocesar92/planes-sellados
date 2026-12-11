# Activación de Blaze en producción: domingo 8-nov, noche (fase 1)

Proyecto `ferias-graneros` · repo `muni-graneros/venta-puestos` · hora de Chile (-03:00).
Alcance de esta noche: **fase 1** (funciones desplegadas, pantallas activas, MFA habilitada pero no exigida) más el
paso a Identity Platform y el enrolamiento de prueba. La fase 2 (MFA exigida, sanctum, venta por servidor) va después,
cuando los 10 usuarios hayan enrolado (RUNBOOK §6.6). Nada de esto se ejecutó al redactarlo.

```bash
export GH_TOKEN="$(gh auth token --user muni-graneros)"; R=muni-graneros/venta-puestos
FT="npx -y firebase-tools@15.34.0"; P=ferias-graneros; B=/home/cesar/Dev/reports/muni/ferias-20261106/ops/blaze
```

## Condiciones para empezar (si una falla, no se empieza)
- [ ] `main` de `venta-puestos` trae la integración del front con las reglas en verde (B5 del RUNBOOK) y la pantalla
      de enrolamiento MFA.
- [ ] `main` trae la solución al dotenv de parámetros (variables-deploy.md §3, opción A o B). **Sin eso, el paso
      21:15 falla siempre.**
- [ ] B1/B2 hechos (APIs y roles, cambios-gcp-20261107.md). B7 (presupuesto) creado o aceptado como riesgo por César.
- [ ] El usuario de Auth sin correo verificado ya verificó o fue dado de baja (MFA lo exige).
- [ ] César con su teléfono +56 a mano (SMS de prueba) y un navegador Chrome sin extensiones de bloqueo.

| Hora | Paso | Verificación | Rollback |
|---|---|---|---|
| 21:00 | **Preflight.** `/home/cesar/Dev/scripts/sesion estado <checkout venta-puestos>`; `git log --oneline -3 origin/main`; `$FT projects:list` (renueva el token); `gh run list -R $R -L 3` (ningún deploy en curso). | sin marcador ajeno; sha de `main` anotado; ningún run `in_progress`. | — |
| 21:05 | **Línea base.** Anotar la release viva de Hosting (consola → Hosting → historial) y copiar las reglas vivas (Firestore → Reglas → historial) a `$B/reglas-vivas-20261108.rules`. `$FT functions:list --project $P` → vacío. `gh variable list -R $R > $B/vars-antes.txt`. `$B/identity-platform.sh > $B/ip-antes.txt`. | archivos creados; `functions:list` vacío; `subtype FIREBASE_AUTH`. | — |
| 21:10 | **Variables fase 1** (comandos en variables-deploy.md §5). | `gh variable list -R $R`: `DEPLOY_FUNCTIONS=true`, `PUBLIC_FUNCIONES_ACTIVAS=true`, `PUBLIC_VENTAS_SERVIDOR=false`, `PUBLIC_API_AUTH_MODO=firebase`, `PUBLIC_EXIGIR_MFA_OPERADORES=false`. | `gh variable delete` de las nuevas (o restaurar `vars-antes.txt`). |
| 21:15 | **Primer deploy.** `gh workflow run ci-cd.yml --ref main -R $R`; `gh run watch <id> -R $R` (~15 min: build, hosting+reglas, funciones). | ver la fila siguiente. | Hosting → release anterior → **Rollback**; reglas: `firebase deploy --only firestore:rules` desde el commit anterior o pegar `reglas-vivas-20261108.rules` en la consola. |
| 21:30 | **Resultado esperado del paso «Desplegar funciones»: ROJO al final.** firebase-tools 15.34.0 crea las funciones y después, en `--non-interactive` y sin política de limpieza en `gcf-artifacts`, lanza *"Functions successfully deployed but could not set up cleanup policy…"* (`lib/deploy/functions/prompts.js:185`). Si el error es otro (permiso de Cloud Build/Eventarc recién habilitado, propagación IAM), esperar 5 min y relanzar el dispatch una vez. | el log muestra las 6 funciones `Successful create operation` antes del error de limpieza. | igual que 21:15; las funciones: `$FT functions:delete <nombre> --region southamerica-west1 --project $P --force` + `DEPLOY_FUNCTIONS=false`. |
| 21:32 | **Política de limpieza** (César, cuenta owner; la cuenta del deploy no tiene `artifactregistry.repositories.update`): `$FT functions:artifacts:setpolicy --location southamerica-west1 --project $P` (sin `--location` usaría `us-central1`; borra imágenes de más de 1 día por defecto). | termina con *"cleanup policy"* configurada; un segundo `setpolicy` dice que no hay cambios. | `$FT functions:artifacts:setpolicy --none --location southamerica-west1 --project $P` (opt-out). |
| 21:35 | **Re-deploy en verde.** `gh workflow run ci-cd.yml --ref main -R $R` + `watch`. | job verde completo; resumen con sha256 de reglas = `sha256sum app/firestore.rules` de `main`. | igual que 21:15. |
| 21:45 | **Funciones vivas.** `$FT functions:list --project $P`. Sin token: `curl -s -o /dev/null -w '%{http_code}\n' -X POST https://southamerica-west1-ferias-graneros.cloudfunctions.net/registrarVenta -H 'Content-Type: application/json' -d '{"data":{}}'`. | 6 funciones v2 en `southamerica-west1`, callable: `registrarVenta`, `adminGuardarUsuario`, `adminGuardarEquivalencias`, `adminGuardarSectores`, `adminGuardarPlantilla`, `adminCrearFeriaDesdePlantilla`. El curl da **401** (App Check/auth), nunca 200 ni 404. | `functions:delete` de las 6 + `DEPLOY_FUNCTIONS=false`. Las pantallas se apagan con `PUBLIC_FUNCIONES_ACTIVAS=false` + dispatch, o Hosting → release anterior. |
| 21:50 | **App Check con reCAPTCHA Enterprise en navegador real** (ver procedimiento abajo). | token de App Check 200 y llamada a una función administrativa 200. | si falla: no seguir con 22:05; dejar `PUBLIC_FUNCIONES_ACTIVAS=false` + dispatch (las pantallas vuelven a la ruta sin funciones). |
| 22:05 | **Identity Platform, dry-run.** `$B/identity-platform.sh --dry-run`. | `subtype FIREBASE_AUTH`, `mfa DISABLED`, `smsRegionConfig.allowlistOnly {}`. | — |
| 22:07 | **Aplicar (IRREVERSIBLE el upgrade).** `$B/identity-platform.sh --aplicar` (sin `--con-totp`: el front no enrola TOTP). Orden interno: `initializeAuth` → `smsRegionConfig` [CL] → `mfa ENABLED PHONE_SMS`; el script se corta si la política SMS no quedó en `[CL]`. | salida final: `subtype IDENTITY_PLATFORM`, `smsRegionConfig.allowlistOnly.allowedRegions ["CL"]`, `mfa.state ENABLED`, `enabledProviders ["PHONE_SMS"]`. Login normal con correo/clave sigue funcionando (MFA habilitada ≠ exigida). | MFA: `PATCH …/config?updateMask=mfa` con `{"mfa":{"state":"DISABLED"}}`. La política SMS se deja (es más restrictiva). El upgrade **no tiene vuelta atrás**. |
| 22:15 | **Enrolamiento de prueba.** César entra al panel en `https://ferias.municipalidadgraneros.cl`, abre la pantalla de enrolamiento, registra su +56, recibe el SMS y confirma. Luego cierra sesión y vuelve a entrar: debe pedir el código. | `accounts:query` (solo conteo de usuarios con `mfaInfo`) = 1. Un número no chileno debe ser rechazado (prueba opcional con un +54/+1 de un colaborador: error de región). | borrar el factor del usuario desde la consola (Authentication → usuario → MFA) o `mfa DISABLED`. |
| 22:25 | **Función administrativa con MFA no exigida.** Un `devs` sin MFA guarda una equivalencia o sectores en la feria de prueba. | 200; bitácora escrita; en logs de la función no hay `mfa_requerida`. | `PUBLIC_FUNCIONES_ACTIVAS=false` + dispatch. |
| 22:30 | **Cierre.** `gh variable list -R $R > $B/vars-despues.txt`; `$B/identity-platform.sh > $B/ip-despues.txt`; `sesion soltar`; informe corto y `avisar-telegram "venta-puestos: blaze fase 1 activo"` solo si todo lo anterior quedó verificado. | archivos guardados. | — |

Margen: si a las 23:00 no se llegó a 22:05, se deja la fase 1 de funciones y el upgrade de Identity Platform pasa a
otra noche (es irreversible; no se hace con apuro).

## App Check con reCAPTCHA Enterprise en un navegador real (21:50)
App Check se inicializa **solo al llamar una función** (`funcionesCliente.js:52`, `ventaServidorCliente.js:11`), no
al cargar la portada.
1. Chrome, ventana normal (no incógnito con bloqueadores), `https://ferias.municipalidadgraneros.cl` (no `.web.app`:
   ahí también funciona desde el 6-nov, pero se prueba el dominio de producción). DevTools → Network con *Preserve log*.
2. Entrar como `devs` y abrir una pantalla administrativa nueva (equivalencias o sectores) en la feria de prueba.
3. En Network, filtrar:
   - `recaptcha/enterprise` → se carga `enterprise.js?render=6LdUuP…` (comprueba que el secreto
     `PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY` es la clave registrada; basta ver el prefijo, no copiar la clave entera).
   - `exchangeRecaptchaEnterpriseToken` → POST a `content-firebaseappcheck.googleapis.com` con respuesta **200**.
     Un 403 = clave/dominio no coinciden; un 400 *"App attestation failed"* = score bajo o clave equivocada.
4. Guardar un cambio en esa pantalla: la request a `…cloudfunctions.net/adminGuardar…` (o `…run.app`) lleva la
   cabecera `X-Firebase-AppCheck` y responde **200**.
5. Console sin errores de CSP (`connect-src`/`script-src` hacia `recaptcha` o `firebaseappcheck`) ni
   `appCheck/fetch-status-error`.
6. Consola Firebase → App Check → APIs → Cloud Functions: aparecen requests **verificadas** en la última hora.
7. Contraprueba: el `curl` sin token de 21:45 sigue en 401.

## Después de esta noche (fase 2, otra ventana)
Cuando `accounts:query` cuente MFA en los 10 usuarios activos: variables de fase 2 + parámetros en `true` + API con
`FERIAS_LEGACY_FIREBASE_AUTH=false` (RUNBOOK §6.6), redeploy, y venta por servidor feria por feria.
