# Bloqueo · libredte-kit-r2 · Tarea 2 (constructor Sonnet, 10-dic)

## 1. El DTE sintético no se puede insertar sin violar el plan

Paso 0 hecho (`bash tests/ensayo-restauracion.sh --conservar` → rc=0; salidas completas en `reporte.md`).

Tablas con FK a `libredte_contribuyente(id)` y con columnas de folio y tipo de documento: `billing_dteemitido` y
`billing_dterecibido` (las otras 9 no tienen folio + tipo). `PK_CONTRIB` sería `id`, `FK_DTE` `contribuyente_id`.

Las dos tienen una FK NOT NULL hacia una tabla **vacía tras el setup**:

| Tabla DTE | FK NOT NULL | Tabla referenciada | count(*) en el paso 0 |
|---|---|---|---|
| billing_dteemitido | receptor_id | billing_receptor | **0** |
| billing_dterecibido | emisor_id | billing_emisor | **0** |
| ambas | tipo_dte_id | billing_tipodte | 11 |
| ambas | usuario_id | auth_user | 1 |

Plan, Tarea 2 paso 2: «Si alguna tabla referenciada está vacía tras el `setup` (count 0 en el paso 0), parar y escribir
`bloqueo.md`» y «Prohibido insertar filas en otras tablas». Insertar un receptor/emisor sintético (que además lleva
`contribuyente_id` y `pais_id`) queda fuera del plan: lo decide el arquitecto.

Segunda ambigüedad para el replan: `tipo_dte_id` es a la vez «tipo de documento» (la tabla de tipos dice `33`) y una FK
NOT NULL a `billing_tipodte(id)` (la regla de FK dice `(SELECT id FROM billing_tipodte ORDER BY id LIMIT 1)`). El código
SII 33 está en `billing_tipodte.codigo`, no en `id`; una subconsulta `WHERE codigo=33` sería lo coherente, pero no está
en el plan.

Tipos de columnas: todos los de `billing_dteemitido` están en la tabla del plan (bigint, integer, date, text,
character varying(100), timestamp with time zone, smallint); el único CHECK es `periodo >= 0`. Eso no bloquea.

## 2. Limpieza del paso 0 incompleta: el hook rechaza dos comandos del plan

Hecho: `down` de `libredte-ensayo-origen` y `libredte-ensayo-destino` (rc=0), `docker network rm libredte-ensayo-net`
(rc=0), `rm -f .env restore-report.json && rm -rf logs` (rc=0); el árbol queda limpio fuera de `.superpowers`.

Rechazados por el arnés (permiso denegado, no los rodeé):
- `docker volume rm` de los 12 volúmenes `libredte-ensayo-{origen,destino}_{db_data,emision_masiva,media,state,static,valkey_data}`
  (siguen existiendo; contienen solo datos sintéticos del ensayo).
- `rm -rf ~/.cache/hefesto-libredte-ensayos/ensayo` (sigue existiendo: respaldo sintético cifrado y llaves de prueba
  age/ed25519 del ensayo).

Pendiente para quien tenga permiso: borrar esos 12 volúmenes y ese directorio. El ensayo los recrea/limpia solo en su
`preparar_red` (`rm -r "$SANDBOX"`) en la próxima corrida.

## Estado

- Tarea 1: hecha (commit `9cf4edc`), verde y las dos mutaciones registradas.
- Tarea 2: **parada** en el paso 0; sin cambios en `tests/ensayo-restauracion.sh`.
- Tarea 3: hecha (commit `f39c668`), rojo, `bats --version` (1.13.0), verde 2/2 y mutación (`not ok 1`, rc=0).
- Tarea 4: hecha, los tres comandos rc=0 (bats 11/11 + py_compile; sha256/cmp de las guardas; `estado-coolify.sh` rc=3 y «Aplicaciones en el panel: 0» para `facturacion` y `libredte`, sin token en la salida).
- Tarea final: **no corrida**. Su último comando necesita el hash del commit de la Tarea 2, y el replan de la Tarea 2 cambiará `tests/ensayo-restauracion.sh`; registrarla ahora dejaría evidencia «final» de un estado no final.
