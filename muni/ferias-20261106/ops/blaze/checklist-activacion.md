# Checklist de activación de Cloud Functions (`ferias-graneros`, Blaze activo)

Fuente: rama `release/ferias-front-20261106` (solo lectura, `git show`), contrastada con `orden-activacion.md`,
`variables-deploy.md`, `identity-platform.sh` y `RUNBOOK-DESPLIEGUE.md`. Nada de esto se ejecutó.

```bash
export GH_TOKEN="$(gh auth token --user muni-graneros)"; R=muni-graneros/venta-puestos
FT="npx -y firebase-tools@15.34.0"; P=ferias-graneros; B=/home/cesar/Dev/reports/muni/ferias-20261106/ops/blaze
```

## 0. Hechos verificados en la rama
- Workflow `.github/workflows/ci-cd.yml`: el job `deploy` solo corre con `workflow_dispatch` **sobre `main`** y
  `vars.DEPLOY_FIREBASE == 'true'` (l. 295-298). El paso «Desplegar funciones» (l. 446) lleva `if: vars.DEPLOY_FUNCTIONS == 'true'`
  y ejecuta `firebase-tools@15.34.0 deploy --only functions --non-interactive`. El job y el paso existen.
  La rama de release **no despliega**: hay que mergear a `main` (AUTORIZAR_MAIN=1) y despachar desde `main`.
- `app/firebase.json`: `functions` codebase `default`, runtime `nodejs22`, `predeploy` = `copiarCompartido.mjs --verificar`
  (falla si `functions/compartido` no coincide con la fuente), `ignore` incluye `.env*` (solo la subida).
- `app/functions/package.json`: `engines.node` 22, `firebase-functions 7.4.0`, `firebase-admin 14.5.0`. Región fija
  `southamerica-west1` (`src/config.js`).
- **Funciones exportadas (10, no 6)**, todas `onCall` v2 con App Check: `registrarVenta`, `adminGuardarUsuario`,
  `adminGuardarEquivalencias`, `adminGuardarSectores`, `adminGuardarPlantilla`, `adminCrearFeriaDesdePlantilla`,
  `bitacoraConsultar`, `bitacoraExportar`, `reporteVentas`, `reporteExportar`.
- Parámetros: ningún `defineString` ni `defineSecret`. Cuatro `defineBoolean`, todos con `default: true`:
  `VENTAS_EXIGIR_MFA`, `ADMIN_EXIGIR_MFA`, `EXIGIR_MFA`, **`REPORTES_EXIGIR_MFA`** (este último no figura en
  `variables-deploy.md`).
- `app/functions/.env.ferias-graneros`: **no existe** en la rama; `.gitignore` (l. 8-9) ignora `.env` y `.env.*`, y el
  runner no lo trae.

## 1. Variables de GitHub (fase 1; sin secretos)
| Variable | Valor fase 1 | Hoy |
|---|---|---|
| `DEPLOY_FIREBASE` | `true` | existe |
| `DEPLOY_FUNCTIONS` | `true` | falta |
| `PUBLIC_FUNCIONES_ACTIVAS` | `true` | falta |
| `PUBLIC_VENTAS_SERVIDOR` | `false` | falta |
| `PUBLIC_API_AUTH_MODO` | `firebase` | falta |
| `PUBLIC_EXIGIR_MFA_OPERADORES` | `false` | falta |
| `PUBLIC_API_FERIAS_URL` | sin cambio | existe |

```bash
gh variable list -R $R > $B/vars-antes.txt
for kv in DEPLOY_FUNCTIONS=true PUBLIC_FUNCIONES_ACTIVAS=true PUBLIC_VENTAS_SERVIDOR=false \
          PUBLIC_API_AUTH_MODO=firebase PUBLIC_EXIGIR_MFA_OPERADORES=false; do gh variable set "${kv%%=*}" -b "${kv#*=}" -R $R; done
gh variable list -R $R     # verificar: las 5 nuevas con el valor de la tabla
```
Secretos: los 9 ya existen; no crear ninguno.

## 2. Parámetros de las funciones faltantes (BLOQUEANTE)
En `--non-interactive`, un parámetro sin valor en dotenv aborta el deploy aunque tenga default
(`variables-deploy.md` §3, lectura de `params.js` de 15.34.0). Hay que mergear a `main` **antes** del dispatch una de:
- **A (recomendada):** excepción `!app/functions/.env.ferias-graneros` en `.gitignore` + ese archivo con las **4** líneas:
  `VENTAS_EXIGIR_MFA=true`, `ADMIN_EXIGIR_MFA=false`, `EXIGIR_MFA=false`, `REPORTES_EXIGIR_MFA=false`
  (REPORTES: ver contradicción 3; con `true` y 0 usuarios con MFA, reportes y exportación quedan inutilizables).
- **B:** paso del workflow que escribe ese archivo desde `vars.FN_*` (incluir `FN_REPORTES_EXIGIR_MFA`).
Verificación: `git show origin/main:app/functions/.env.ferias-graneros` existe y tiene 4 claves (no imprimir valores en
informes); `git check-ignore -v app/functions/.env.ferias-graneros` no devuelve nada.

## 3. Comandos en orden
1. Preflight: `sesion estado`, `git log --oneline -3 origin/main`, `$FT projects:list`, `gh run list -R $R -L 3`.
   Verifica: sin run en curso; `$FT functions:list --project $P` vacío.
2. Variables (§1) y parámetros (§2) en `main`.
3. Deploy: `gh workflow run ci-cd.yml --ref main -R $R; gh run watch <id> -R $R`.
   Verifica: hosting y reglas verdes; el paso de funciones muestra `Successful create operation` x10. **Se espera
   rojo final** por política de limpieza (`prompts.js:185`).
4. Política de limpieza (owner): `$FT functions:artifacts:setpolicy --location southamerica-west1 --project $P`.
   Verifica: repetirlo dice sin cambios. Rollback: `--none`.
5. Re-deploy verde: repetir el dispatch. Verifica: job verde y `$FT functions:list --project $P` = 10 funciones v2 en
   `southamerica-west1`; `curl -s -o /dev/null -w '%{http_code}\n' -X POST https://southamerica-west1-ferias-graneros.cloudfunctions.net/registrarVenta -H 'Content-Type: application/json' -d '{"data":{}}'` = 401.
6. App Check en Chrome real (procedimiento de `orden-activacion.md`, 21:50): `exchangeRecaptchaEnterpriseToken` 200 y
   una función admin 200 con `X-Firebase-AppCheck`.
7. Identity Platform (irreversible el upgrade): `$B/identity-platform.sh --dry-run` y luego `--aplicar` (sin
   `--con-totp`). Orden interno: `initializeAuth`, `smsRegionConfig.allowlistOnly ["CL"]`, `mfa ENABLED PHONE_SMS`.
   Verifica: `subtype IDENTITY_PLATFORM`, regiones `["CL"]`, `mfa.state ENABLED`; login con clave sigue funcionando; un
   +54/+1 es rechazado; enrolamiento de César y re-login pide código (conteo `mfaInfo` = 1).
8. Interruptor (un `devs`, DESPUÉS de los pasos 5 y 6 y del build con `PUBLIC_FUNCIONES_ACTIVAS=true`): crear/poner
   `configuracion/funciones { usuariosServidor: true, actualizado: <timestamp> }` (las reglas solo admiten esas dos
   claves, bool). Verifica: un `devs`/admin guarda un usuario por la pantalla (200, bitácora escrita) y un
   `updateDoc` directo a `usuarios/*.feriasAsignadas` desde el navegador da permiso denegado.
   Rollback: `usuariosServidor: false`.
9. Cierre: `gh variable list -R $R > $B/vars-despues.txt`; `$B/identity-platform.sh > $B/ip-despues.txt`.

## 4. Contradicciones entre documentos
1. **6 funciones vs 10.** `orden-activacion.md` (21:30, 21:45, rollback) y `RUNBOOK §6.4` (solo `registrarVenta`)
   esperan 6 o 1; la rama exporta 10 (faltan `bitacoraConsultar/Exportar`, `reporteVentas/Exportar`). Ajustar
   verificaciones y los `functions:delete` de rollback.
2. **Parámetros: 3 vs 4.** `variables-deploy.md` omite `REPORTES_EXIGIR_MFA`; sin su línea en dotenv el deploy aborta.
3. **Reportes en fase 1.** Con `REPORTES_EXIGIR_MFA` en `true` (default) y MFA no exigida/sin enrolar, los reportes
   fallan con `mfa_requerida`; el valor de fase 1 propuesto (`false`) es decisión de César, no está en ningún documento.
4. **Dotenv.** `RUNBOOK §6.4` dice que el default basta y el dotenv es contingencia («NO VERIFICADO»);
   `variables-deploy.md` §3 lo verificó en el código del CLI: es obligatorio. Prevalece `variables-deploy.md`.
5. **`usuariosServidor` ausente de `orden-activacion.md`.** Solo está como deuda al final del RUNBOOK y en
   `docs/deploy-produccion.md` §13 (paso obligatorio). Debe ser el paso 8 de la noche, no «después».
6. **Origen del deploy.** `orden-activacion.md` condiciona a que `main` traiga la integración; esta rama aún no está en
   `main`, y el workflow no despliega desde ramas.
7. **Identity Platform.** `RUNBOOK §6.5` sugiere TOTP opcional; `orden-activacion.md` lo excluye (el front no enrola
   TOTP). Prevalece la orden. Además `RUNBOOK §6.4` pone `setpolicy` *antes* del primer deploy («una vez»); la orden lo
   pone después (el repositorio `gcf-artifacts` no existe hasta el primer deploy). Prevalece la orden.
