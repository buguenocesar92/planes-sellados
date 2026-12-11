# Informe del carril cobro-flow-contrato (hefesto-bundle)

Estado: los tres pasos del plan sellado están implementados y verificados. Este archivo es el único que se escribió a
mano bajo `.superpowers/minimax/` (además del `verificacion.txt`, que solo lo escribe `verificar.sh`, como pide la
enmienda 1). No se tocó `plan.md` ni `enmienda-1.md`.

## Qué se construyó

| Paso | Qué | Verificación |
|---|---|---|
| 1 | El stub de Flow acepta el monto y la moneda manipulados (`amount_crudo` y `currency` pasan TAL CUAL al getStatus, sin `int()`) | `verificar.sh … 1` → exit 0, salida `1` |
| 2 | `tests/n8n/contrato_flow.bash` (helpers) + `tests/n8n/95_contrato_flow.bats` (11 tests del contrato) | `verificar.sh … 2` → exit 0, TAP `1..11` sin `not ok` |
| 3 | `tests/n8n/95_contrato_flow_hallazgos.bats` (6 tests en rojo, grupo aparte, con la referencia de la línea) | `verificar.sh … 3 --rojo` → el comando falla (exit ≠ 0) y todos los tests del archivo salen `not ok` |

Ciclo TDD: los tests se escribieron primero y se corrieron contra el stub sin la capacidad nueva (`verificar.sh … 1
--rojo`, exit=1): fallaron exactamente los tres tests que dependen de ella (el monto en crudo y las dos monedas) y
los otros ocho pasaron. Con el stub ya cambiado, los once pasan.

## Errata del plan corregida (no invalida el plan)

El bloque `no_cuadra` del plan traía la línea

    [ "$(alerta_pago "$ev)" = 1 ]

que **no es bash válido** (faltaba la comilla de cierre de la cadena externa: `bash -n` lo rechaza y `shellcheck`
reporta SC1073). La aserción se dejó tal cual, solo con las comillas correctas:

    [ "$(alerta_pago "$ev")" = 1 ]

El resto del contenido de los dos archivos es el del plan, literalmente. Sin ese cambio, ningún test del archivo
podía correr.

## Lint del CI: falla por una causa que NO es de este carril

`make lint ESTRICTO=1` sale con error en este equipo, y también en el CI del repo (hoy falla el PR de otro carril
`feature/docs-ley-texto-neutro` con el mismo texto). La causa:

- El shellcheck local es **0.11.0**; la regla **SC2329** («esta función nunca se invoca») aparece en 0.10.0.
- Las funciones de `scripts/ciclo/alta.sh` (que se invocan desde otro script que lo carga) quedan marcadas.
- `git diff origin/main -- scripts/ciclo/alta.sh` está vacío: **este carril no toca ese archivo**. El CI de `main`
  pasó verde el 2026-11-04, antes de la actualización del shellcheck.

Consecuencia: el `bats --recursive` del CI (todo `tests/` menos `tests/n8n`) falla en exactamente los dos tests que
llaman a `make lint` (`tests/estaticos/makefile.bats` y `tests/estaticos/secretos.bats`); los otros 373 pasan. Se
registró en `verificacion.txt` el comando del plan con su código de salida real (rojo) y, aparte, la misma comprobación
con la única regla preexistente excluida (verde), para que se vea que lo que este carril agrega está limpio.

Arreglarlo (un `# shellcheck disable=SC2329` o la directiva `source` que corresponde) es de otro carril: toca un
archivo que este plan declara fuera de alcance.

## Enmienda 1 (aplicada)

- Los hallazgos quedan en su propio archivo, con el prefijo `contrato flow hallazgo:` y **sin `skip`**, fuera de la
  suite requerida (`BATS_FILTRO='^contrato flow:'`).
- Cada `@test` de los hallazgos lleva encima su comentario de una línea con la referencia `n8n/workflows/01-flow-procesar.json:<línea>`
  y el vector.
- El archivo se ordenó con la prioridad que pide la enmienda: redondeo del monto → nulos → estado fuera de 1..4 →
  monto como texto → carrera en «Clave canónica».
- Docker: desde la enmienda, solo el arnés (`tests/n8n/correr.sh` por `carga-segura`) y los helpers sobre los
  contenedores de la corrida (`hf-n8n-cfc-*`). Ninguna lectura de entornos ajenos ni de credenciales.
- El archivo de hallazgos trae un `sesion()` propio (el del plan, como el de `88_cobros_unicos_i.bats`): abre una
  sesión de `psql` por la entrada estándar contra `$HF_PG`, que es el Postgres **de la corrida** (`hf-n8n-cfc-pg`),
  para poder mandar el `PREPARE`/`EXECUTE` de la carrera en una sola transacción. No mira ningún otro contenedor.

## Declaración de usos anteriores a la enmienda

Antes de que llegara la enmienda (que se committeó a las 20:16 y se leyó a las 20:45) se hicieron dos cosas fuera del
arnesí, ya cerradas:

1. Descarga de las tres imágenes fijadas por digest (postgres, n8n y python) para no depender de la red durante las
   corridas.
2. Un Postgres de humo en un contenedor desechable, para comprobar en la base real las conversiones de Postgres que
   explican los hallazgos (`100000.5::bigint` = 100001, `99999.5::bigint` = 100000, `'100000.5'::bigint` = error de
   conversión, `NULL` en la comparación = NULL). La contraseña de ese Postgres de humo era un valor inventario
   puesto en la variable de entorno del propio contenedor; **no se leyó ningún `.env`, ni credenciales de Flow, ni el
   entorno de otro proceso**.

Ninguno de esos comandos tocó contenedores, procesos o archivos de otro carril, y ninguno dejó datos en el repo.

## Lo que queda para el arquitecto

- Los seis hallazgos siguen en rojo a propósito (el arreglo se planifica aparte, con la prioridad de la enmienda).
- El carril no hace push ni PR: eso es del arquitecto tras la revisión.
- La duda que el plan dejó abierta (qué rama está desplegada en Coolify: `main` o `bugfix/strix-hefesto-bundle-2026-10-20`)
  no afecta a estos tests: el workflow de cobro es idéntico byte a byte en las dos.
