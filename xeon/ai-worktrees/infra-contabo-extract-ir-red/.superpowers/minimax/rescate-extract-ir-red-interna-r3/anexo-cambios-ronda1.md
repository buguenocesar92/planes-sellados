# Anexo: cambios de la ronda 1 (revisión de Codex) — 11-dic-2026

La revisión de la ronda 1 (Codex, `revision-1.md` del estado) dio **VEREDICTO:
CAMBIOS** con siete puntos. Este anexo dice qué se cambió, por qué y con qué
prueba. Nada de esto sale del alcance del plan: los siete puntos caen en los
motivos que el plan ya declara (`tercer_servicio`, `alias_tercero`,
`token_archivo_suelto`, `token_otro_servicio`, `extract_ir_sin_endurecer`) o
en la robustez del canal por el que salen los motivos.

## 1 · La red se decide por su nombre efectivo (no por su clave lógica)

**Qué:** la pertenencia a `rescate-ir` se comparaba por la **clave** de la red
en el compose. Dos claves distintas pueden apuntar a la misma red física
(`name:` explícito, o una red externa cuya clave ya es el nombre): un tercer
servicio se colaba en la red interna sin que el recuento lo viera.

**Cómo:** se compara el **nombre efectivo** de cada red a la que se engancha un
servicio (el `name` que declara la red de nivel superior; si no, el que le da
compose: `proyecto_clave`, o la clave misma si la red es externa). La red
interna se sigue exigiendo con `name: <proyecto>_rescate-ir`.

**Prueba:** dos casos nuevos en `tests/isla-red-interna-def.bats`
(`tercer_servicio`): una red con otra clave y el mismo `name`, y una red
externa cuya clave ya es el nombre de la red interna.

## 2 · Los alias y los `extra_hosts` se comparan sin distinguir mayúsculas

**Qué:** la resolución de nombres de host **no** distingue mayúsculas
(`/etc/hosts` y el DNS interno de Docker tampoco), pero el candado sí: un
`extra_hosts` con `EXTRACT-IR` pasaba y podía redirigir la URL permitida
(`http://extract-ir:8000/...`) a otra IP, con el token del rescate.

**Cómo:** los nombres comparados (hostname, container_name, aliases,
`extra_hosts`, `links`, `external_links`) se comparan en minúsculas.

**Prueba:** seis casos nuevos (`alias_tercero`).

## 3 · Los montajes del par también se resuelven con `realpath`

**Qué:** el chequeo `f` resolvía con `realpath` los orígenes de un **tercero**,
pero no los del par: un bind extra del **cliente** que llegaba al token por un
enlace de nombre neutro (el texto no lo delata) pasaba.

**Cómo:** los orígenes del par se resuelven también; el que el cliente
legítimamente monta (el que declara `desplegar.json`) se excluye por su texto
exacto. Un montaje del token que no es el declarado es un montaje suelto del
token: motivo `token_archivo_suelto` (el del contrato para ese caso).

**Prueba:** un test nuevo con un enlace de nombre neutro, y el caso de que un
bind a una **carpeta hermana** (que no es ancestro del token) sigue pasando.

## 4 · Las rutas viajan como registro íntegro y los motivos van en su canal

**Qué:** dos problemas del canal:

- Las rutas se procesaban **por líneas**: un salto de línea en una ruta la
  partía en dos y la primera mitad (benigna) era la que se resolvía. Un enlace
  con salto de línea hacia la carpeta del token pasaba.
- El canal de los motivos (`@red <motivo>`) era el mismo que el de los nombres
  de archivo: un secreto faltante llamado `@red algo` se convertía en un
  motivo ajeno al contrato.

**Cómo:** cada origen viaja como registro íntegro (base64) y se decodifica
antes de resolverse; y el canal de los motivos solo acepta los códigos del
contrato (`MOTIVOS_RED`): un nombre de archivo que se parezca a un motivo se
queda siendo un secreto que falta.

**Prueba:** un test nuevo con un salto de línea en la ruta, y otro con un
secreto que se hace pasar por un motivo.

## 5 · Los límites y el healthcheck tienen que ser efectivos

**Qué:** el endurecimiento de `extract-ir` comprobaba la **presencia** de
`cpus`, `mem_limit` y `pids_limit` (0 es ilimitado en Docker) y que
`healthcheck.test` no fuera nulo (`["NONE"]` lo desactiva).

**Cómo:** los tres límites tienen que ser positivos (número o texto con
número y unidad) y el healthcheck tiene que estar habilitado (no `NONE`, no
`disable`).

**Prueba:** cinco casos nuevos (`extract_ir_sin_endurecer`).

## 6 · Un segundo centinela de confidencialidad

**Qué:** el centinela (el valor del token) solo estaba en el archivo del
token: la prueba no detectaría que el script imprimiera el JSON de compose con
los valores interpolados.

**Cómo:** un centinela sintético más en el entorno del compose simulado, y su
ausencia se comprueba en stdout, stderr y buzón, en un despliegue válido y en
uno rechazado.

**Prueba:** un test nuevo (con `run --separate-stderr`).

## 7 · La evidencia

La evidencia local de la Tarea 4 era anterior a los dos commits que corrigieron
el chequeo `f` (`d89c679`, `de7b949`): enumeraba 11 pruebas y el archivo ya
tenía 13. La evidencia remota solo comprobaba que el check se llamara
`pass`, sin mostrar las pruebas.

- **Local:** se vuelve a correr la suite del carril (hoy 17 pruebas en el
  archivo de la Tarea 4: las 13 de antes más 4 nuevas) y queda registrada con
  su código de salida real en `verificacion.txt`.
- **Remoto:** el CI del SHA revisado (`de7b949`, run `47363063730` del
  4-dic) tiene la línea de las **13** pruebas de la Tarea 4, incluida la de
  paridad con docker compose real:
  `ok 1003 paridad (solo CI): el motivo sobre renderizar_fixture es el de
  docker compose config real, fixture por fixture`. Los tres checks de ese run
  (Tests, Lint, Secretos) están en `success`.
