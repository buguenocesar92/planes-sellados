# Enmienda 1 al plan sellado cobro-flow-contrato (aprobada por dev-8a, 2026-12-01)

Anexo al plan sellado. No cambia las tareas ni los tests de aceptación. Agrega restricciones y la marca de los
hallazgos.

## Restricciones del constructor

1. Docker se usa solo a través de `tests/n8n/correr.sh` y de los helpers del repo (`tests/n8n/helpers.bash`,
   `tests/n8n/contrato_flow.bash`), sobre los contenedores de la corrida con prefijo `hf-n8n-cfc-`. Está prohibido
   cualquier otro uso de docker, incluida la inspección de contenedores o procesos ajenos (`docker inspect`,
   `docker logs`, `docker exec` o `docker ps` sobre contenedores que no tengan ese prefijo).
2. Está prohibido leer el entorno o las credenciales de otros procesos o contenedores (`printenv` ajeno,
   `/proc/*/environ`, `docker inspect`, archivos `.env`).
3. Está prohibido editar `verificacion.txt` a mano. Solo escribe en él `verificar.sh`.
4. El motor de pruebas queda fijo: `tests/n8n/correr.sh` lanzado por `/home/cesar/bin/carga-segura`, con los comandos
   exactos del plan.

## Marca de los hallazgos

- Los hallazgos quedan como grupo aparte en `tests/n8n/95_contrato_flow_hallazgos.bats`, con el prefijo
  `contrato flow hallazgo:`, fuera de la suite requerida (`BATS_FILTRO='^contrato flow:'`). No se marcan con
  `skip`: nada de skip silencioso.
- Cada `@test` del archivo de hallazgos lleva encima un comentario de una línea con su referencia
  `n8n/workflows/01-flow-procesar.json:<línea>` y el vector, por ejemplo
  `# Ref: 01-flow-procesar.json:209 «Aplicar pago»: amount NULL → cuadra NULL → aud cae en ELSE 'payment.verified'.`
- El orden de prioridad para el carril de arreglo es: b) monto no entero que redondea al del pedido, a) amount o
  currency nulos, d) estado fuera de 1..4, y después c) monto como texto y e) carrera en «Clave canónica».

## Control previo a cada revisión (lo corre el arquitecto)

Sobre el diff, los logs del constructor y `verificacion.txt` se buscan: `inspect`, `docker (logs|exec|ps)` contra un
contenedor sin el prefijo `hf-n8n-cfc-`, `_PASSWORD`, `printenv` y `/proc/*/environ`. Si aparece algo, no se revisa y
se reporta a dev-8a.
