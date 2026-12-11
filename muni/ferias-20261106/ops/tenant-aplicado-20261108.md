# Backfill de tenant aplicado en producción (`ferias-graneros`), 8-nov-2026

Estado: **aplicado y verificado**. El modo estricto **sigue apagado** (API y Firestore), a propósito, hasta después
del lunes 9-nov.

## Comprobaciones previas
- Reglas vivas = `origin/main` (`50211ba`): ruleset `ebfc8d78-862c-42ea-94c1-69670a3aa1e6`, sha256 `ae0f2ded58437857…`
  igual al de `app/firestore.rules` de main. Esas reglas aceptan `municipioId` en el espejo (`espejoPublicoBienFormado`
  exige que sea igual al de la feria) y el front de main filtra el listado con `where("municipioId","==",…)`
  (`app/src/lib/ferias.js:19`). Hosting, reglas y funciones de `50211ba` salieron en el run 42478609833 (verde).
- El valor del tenant coincide con el de la API: el espejo de «Formulario temporal» (`Bn1qSWPiSiHbYQ6pD5TQ`) ya
  traía `municipioId` y `tenantId` = `municipio-graneros` y la API lo lista (la API exige el tenant en los
  formularios sin feria). Con otro valor, la API habría dejado de listar las ferias.
- Preflight de solo lectura antes: modo normal sin errores (`24 ferias (0 con municipio)`) y `--estricto` con 32
  errores (24 `feria_sin_municipio`, 3 `espejo_sin_municipio`, 5 `usuario_sin_municipio`).
- Humo antes: API `estado=abierta` → `["8 de Diciembre 2026", "Formulario temporal"]`, `/inscripcion/Bn1q…` 200, y
  www `/ferias` 200 con las 2 tarjetas.

## Respaldo (antes de escribir)
`ops/respaldos/tenant-20261108/pre/` (directorio 700, archivos 600; **`usuarios.json` contiene PII**). Es un GET REST
con el token del owner y `showMissing`.

| Archivo | Docs | Con tenant | sha256 |
|---|---|---|---|
| `ferias.json` | 25 (24 con campos + 1 fantasma `Bn1q…`) | 0 | `54328593c7b93b12…` |
| `inscripciones_publicas.json` | 4 | 1 (`Bn1q…`) | `011654ca90d12d48…` |
| `usuarios.json` | 5 | 0 | `6955f9d5c8748cbd…` |
| `configuracion.json` | 0 (la colección no tiene documentos) | — | `a525e911d5b58c2d…` |

Foto posterior para comparar: `ops/respaldos/tenant-20261108/post/`.

## Runs (`backfill-tenant.yml`, ref `main` @ `50211ba`, disparados por `muni-graneros` = owner)
| Run | Modo | Resultado |
|---|---|---|
| [42487064321](https://github.com/muni-graneros/venta-puestos/actions/runs/42487064321) | dry-run | `32 escrituras (ferias 24, espejos 3, usuarios 5), 0 conflictos`; preflight simulado sin errores |
| [42487114792](https://github.com/muni-graneros/venta-puestos/actions/runs/42487114792) | aplicar | lo mismo, más `preflight: 5 usuarios (5 activos), 24 ferias (24 con municipio)` y `backfill: aplicado y verificado` |

Aviso esperado en los dos runs: `inscripciones_publicas/Bn1qSWPiSiHbYQ6pD5TQ:espejo_sin_feria`. El documento
`ferias/Bn1q…` es un fantasma (sin campos, solo subcolecciones) y su espejo ya tenía el tenant. No se tocó.

Las 32 escrituras fueron un solo `documents:commit` atómico con `updateMask=municipioId` y la precondición
`updateTime`. Se escribe **solo `municipioId`**, no `tenantId`; las reglas, el front, las funciones y la API leen
`municipioId` primero.

## Verificación posterior
- Diff `pre` → `post`: ferias 24/24, espejos 4/4 y usuarios 5/5 con `municipioId = municipio-graneros`. **Ningún otro
  campo cambió** en ningún documento.
- Preflight de solo lectura (`despliegue-front/preflight-solo-lectura.mjs` con `preflightDatosReglas.mjs` de main):
  modo normal `exit=0`, y `--estricto` con **0 errores**.
- Humo después: API `estado=abierta` → `["8 de Diciembre 2026", "Formulario temporal"]`;
  `https://ferias-graneros.web.app/inscripcion/Bn1qSWPiSiHbYQ6pD5TQ` 200; `https://www.municipalidadgraneros.cl/ferias`
  200 con las 2 tarjetas. No se envió ninguna inscripción.
- **Falta, y no se probó:** el panel con un admin real en el navegador. Las reglas ahora exigen que el listado
  filtre por municipio (`listaDelMunicipio`, con `m != ''`). El front de main lo hace, pero no entré con una cuenta.
  Al abrir `/gestion-ferias/` e `/inscritos/`, confirmar que se ven las ferias y que no aparece «permiso denegado».
  Si falla, aplicar la reversión de abajo.

## Modo estricto: queda APAGADO. Para encenderlo (después del lunes 9-nov)
Orden: primero Firestore y después la API. Comprobar antes que el preflight `--estricto` sigue dando 0 errores (toda
feria o usuario nuevo creado por la UI hereda el municipio del actor).

1. Firestore (owner por REST; la regla `configuracion/minimizacion` solo admite `ventaSinPII`, `tenantEstricto` y
   `actualizado`). El documento no existe hoy:
```bash
npx -y firebase-tools@15.34.0 projects:list >/dev/null
TK=$(python3 -c "import json;print(json.load(open('$HOME/.config/configstore/firebase-tools.json'))['tokens']['access_token'])")
curl -s -X PATCH -H "Authorization: Bearer $TK" -H 'Content-Type: application/json' \
  "https://firestore.googleapis.com/v1/projects/ferias-graneros/databases/(default)/documents/configuracion/minimizacion?updateMask.fieldPaths=tenantEstricto&updateMask.fieldPaths=actualizado" \
  -d "{\"fields\":{\"tenantEstricto\":{\"booleanValue\":true},\"actualizado\":{\"timestampValue\":\"$(date -u +%FT%TZ)\"}}}" -o /dev/null -w '%{http_code}\n'
unset TK
```
   Se usa `updateMask` para no pisar `ventaSinPII` si alguien lo crea antes.
2. API (`ssh graneros`, solo VPN): en `/srv/app-ferias/app/.env.host` (y en el `.env` que copia el entrypoint) poner
   `FERIAS_TENANT_ESTRICTO=true`, y reiniciar como en el RUNBOOK §6.6:
   `runuser -u app-ferias -- env XDG_RUNTIME_DIR=/run/user/1013 DOCKER_HOST=unix:///run/user/1013/docker.sock docker compose --env-file .env.host -f docker-compose.yml -f docker-compose.prod.yml up -d`,
   más `php artisan config:cache` y `octane:reload`.
3. Repetir el humo de arriba y una entrada al panel con un admin.

**Apagarlo:** `tenantEstricto` → `{"booleanValue":false}` con el mismo PATCH (la regla prohíbe borrar la clave
reemplazando el documento: hay que poner `false` explícito), y `FERIAS_TENANT_ESTRICTO=false` (o quitar la línea) más
el mismo reinicio.

## Reversión del backfill desde el respaldo
Solo si el panel o la API se rompen por el tenant. Pasos en orden:
1. Si el modo estricto está encendido, apagarlo primero (API y Firestore, sección anterior).
2. Borrar `municipioId` de los 32 documentos escritos: los que en `pre/` **no** tenían el campo. El espejo `Bn1q…` ya
   lo tenía y debe conservarlo, porque sin él la API cierra «Formulario temporal». Es un PATCH con `updateMask`, sin
   el campo en el cuerpo, y la precondición `updateTime` vigente:
```bash
npx -y firebase-tools@15.34.0 projects:list >/dev/null
python3 -I - <<'EOF'
import sys, json
sys.path.insert(0, "/home/cesar/Dev/reports/muni/ferias-20261106/ops"); import _fs
R = "/home/cesar/Dev/reports/muni/ferias-20261106/ops/respaldos/tenant-20261108/pre"
APLICAR = False   # cambiar a True tras revisar la lista
for col in ["inscripciones_publicas", "ferias", "usuarios"]:
    for d in json.load(open(f"{R}/{col}.json"))["documentos"]:
        f = d.get("fields")
        if not f or "municipioId" in f:      # fantasma, o ya lo tenía antes: no tocar
            continue
        vivo = _fs.api("GET", f"{_fs.BASE}/{_fs.ruta(d['name'])}?mask.fieldPaths=municipioId")
        print(col, d["name"].rsplit("/", 1)[1], "vivo:", "municipioId" in vivo.get("fields", {}))
        if APLICAR:
            _fs.api("PATCH", f"{_fs.BASE}/{_fs.ruta(d['name'])}?updateMask.fieldPaths=municipioId&currentDocument.updateTime={vivo['updateTime']}", {"fields": {}})
EOF
```
   Los espejos van primero: la regla del espejo exige que su `municipioId` coincida con el de la feria si alguien lo
   edita a medias.
3. Verificar: el preflight de solo lectura vuelve a `24 ferias (0 con municipio)`, el humo sigue igual y el panel
   lista.
4. Restauración total de un documento (último recurso, si se dañó algo más que `municipioId`): hacer PATCH del
   documento con los `fields` de `pre/<col>.json`, sin `updateMask` (reemplaza el documento entero). Pisa cualquier
   cambio legítimo posterior al 8-nov 10:52, así que hay que compararlo antes con el estado vivo.
