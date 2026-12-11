# Variables y parámetros del release del front con funciones (`muni-graneros/venta-puestos`)

Verificado el 2026-11-07 contra `vp-integracion-front-20261106` (HEAD `5ba1043`):
`.github/workflows/ci-cd.yml` (líneas 187–198, 296, 430–445) y `app/functions/src/index.js` (45, 48, 67).
Estado de GitHub leído con `gh variable list` / `gh secret list` (solo nombres). No se fijó nada.

## 1. Variables de repo (GitHub → `vars.*`)

| Variable | Dónde se usa | Hoy | Fase 1 (funciones + pantallas, MFA no exigida) | Fase 2 (MFA exigida, sanctum) |
|---|---|---|---|---|
| `DEPLOY_FIREBASE` | `if:` del job deploy (l. 296) | `true` | `true` | `true` |
| `DEPLOY_FUNCTIONS` | paso «Desplegar funciones» (l. 431), solo el literal `true` | **no existe** | `true` | `true` |
| `PUBLIC_FUNCIONES_ACTIVAS` | build (l. 198) → `funcionesCliente.js` (solo `"true"` exacto) | **no existe** (= apagado) | `true` | `true` |
| `PUBLIC_VENTAS_SERVIDOR` | build (l. 197) → `ventaServidorCliente.js`; además cada feria necesita `ventaServidor: true` | **no existe** (= apagado) | `false` (recomendado; ver §4) | `true` |
| `PUBLIC_API_AUTH_MODO` | build (l. 195), default `firebase`; solo `"sanctum"` exacto activa el exchange (`apiAuth.js:66`) | **no existe** (= `firebase`) | `firebase` | `sanctum` |
| `PUBLIC_EXIGIR_MFA_OPERADORES` | build (l. 196), default `false`; `mfa.js:58`: exige MFA si `"true"` **o** si modo = `sanctum` | **no existe** (= `false`) | `false` | `true` (redundante con sanctum; dejarlo explícito) |
| `PUBLIC_API_FERIAS_URL` | build y verificador del bundle | `https://api-ferias.municipalidadgraneros.cl` | sin cambio | sin cambio |

Las `PUBLIC_*` se hornean en el bundle: **cambiar una exige un `workflow_dispatch` nuevo** (build + deploy).

## 2. Secretos de repo (solo nombres; no hay secretos ni variables en el environment `production`)

`FIREBASE_PROJECT_ID`, `FIREBASE_SERVICE_ACCOUNT`, `PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY`, `PUBLIC_FIREBASE_API_KEY`,
`PUBLIC_FIREBASE_APP_ID`, `PUBLIC_FIREBASE_AUTH_DOMAIN`, `PUBLIC_FIREBASE_MESSAGING_SENDER_ID`,
`PUBLIC_FIREBASE_PROJECT_ID`, `PUBLIC_FIREBASE_STORAGE_BUCKET`. Están todos; ninguno hay que crearlo.
Pendiente de verificar (no se puede leer): que `PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY` sea `6LdUuP…` (la registrada
en App Check). Se comprueba en el navegador (orden-activacion.md, paso 21:50).

## 3. Parámetros de las funciones (`defineBoolean`, default `true`)

| Parámetro | Funciones | Fase 1 | Fase 2 |
|---|---|---|---|
| `VENTAS_EXIGIR_MFA` | `registrarVenta` | `true` (sin tráfico mientras `PUBLIC_VENTAS_SERVIDOR=false`) | `true` |
| `ADMIN_EXIGIR_MFA` | `adminGuardarUsuario` | `false` | `true` |
| `EXIGIR_MFA` | `adminGuardarEquivalencias`, `adminGuardarSectores`, `adminGuardarPlantilla`, `adminCrearFeriaDesdePlantilla` | `false` | `true` |

### BLOQUEANTE: hoy el deploy de funciones falla en CI
Verificado en el código de firebase-tools 15.34.0 (`lib/deploy/functions/params.js`, `resolveParams`): en
`--non-interactive`, **un parámetro sin valor en un dotenv aborta el deploy aunque tenga `default`**
(*"In non-interactive mode but have no value for the following environment variables: …"*). El RUNBOOK §6.4 suponía
lo contrario. El CLI lee `app/functions/.env` y `app/functions/.env.ferias-graneros`, pero **el `.gitignore` raíz
ignora `.env` y `.env.*`** (`git check-ignore`: líneas 8 y 9), así que el checkout del runner no trae ninguno.
(`firebase.json` ignora `.env*` solo para la subida del código; el CLI igual los lee.)

Dos salidas (hay que elegir una y mergearla a `main` antes del domingo; ambas pasan por plan + `AUTORIZAR_MAIN=1`):
- **A. Archivo versionado** (recomendada por simple): excepción `!app/functions/.env.ferias-graneros` en
  `.gitignore` y el archivo con las 3 líneas `VENTAS_EXIGIR_MFA=true`, `ADMIN_EXIGIR_MFA=false`, `EXIGIR_MFA=false`.
  No son secretos. Pasar a fase 2 = commit que las deja en `true` + merge + `workflow_dispatch`.
- **B. Desde variables de repo**: un paso del workflow escribe `functions/.env.ferias-graneros` desde
  `vars.FN_VENTAS_EXIGIR_MFA` / `vars.FN_ADMIN_EXIGIR_MFA` / `vars.FN_EXIGIR_MFA` (con default `true` en el
  workflow). Fase 2 sin commit, pero cambia `ci-cd.yml` y abre una vía para apagar MFA sin revisión de código.

Los parámetros se resuelven **en el deploy**: cambiar de fase exige redeploy de funciones (`DEPLOY_FUNCTIONS=true`).

## 4. Decisión abierta en fase 1
`PUBLIC_VENTAS_SERVIDOR`: lo dejo en `false` (RUNBOOK §6.6: la venta por servidor entra con MFA). Si César quiere la
venta por servidor ya en fase 1, hay que bajar `VENTAS_EXIGIR_MFA` a `false` también, y eso contradice su decisión de
MFA obligatoria para vender.

## 5. Comandos (no ejecutados)

```bash
export GH_TOKEN="$(gh auth token --user muni-graneros)"; R=muni-graneros/venta-puestos
# Fase 1
gh variable set DEPLOY_FUNCTIONS             -b true     -R $R
gh variable set PUBLIC_FUNCIONES_ACTIVAS     -b true     -R $R
gh variable set PUBLIC_VENTAS_SERVIDOR       -b false    -R $R
gh variable set PUBLIC_API_AUTH_MODO         -b firebase -R $R
gh variable set PUBLIC_EXIGIR_MFA_OPERADORES -b false    -R $R
# (opción B, si se elige) gh variable set FN_EXIGIR_MFA -b false -R $R; FN_ADMIN_EXIGIR_MFA false; FN_VENTAS_EXIGIR_MFA true

# Fase 2 (todos los operadores con MFA enrolada + API con FERIAS_LEGACY_FIREBASE_AUTH=false, RUNBOOK §6.6)
gh variable set PUBLIC_API_AUTH_MODO         -b sanctum  -R $R
gh variable set PUBLIC_EXIGIR_MFA_OPERADORES -b true     -R $R
gh variable set PUBLIC_VENTAS_SERVIDOR       -b true     -R $R
# + parámetros de funciones en true (commit opción A, o vars opción B)

gh variable list -R $R      # verificación
gh workflow run ci-cd.yml --ref main -R $R
```

Rollback de variables: `gh variable set <NOMBRE> -b <valor anterior>` + `workflow_dispatch`, o
`gh variable delete <NOMBRE> -R $R` (vuelve al default del workflow). El front anterior se recupera al instante con
Hosting → release anterior → Rollback.
