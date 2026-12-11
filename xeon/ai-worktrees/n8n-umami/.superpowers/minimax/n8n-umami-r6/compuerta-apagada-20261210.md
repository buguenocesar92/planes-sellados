# Compuerta de entrega apagada (10-dic, arquitecto)

`revisar` (revision-1) devolvió CAMBIOS solo por la compuerta mecánica «Tarea 1 sin verificación en verde». El plan
sellado define la Tarea 1 como solo rojo: crea el contrato (`kit.json` y el test), y el test no puede pasar hasta que
la Tarea 2 cree el workflow. Su única verificación es `--rojo` (plan, «Verificación (rojo esperado, salida ≠ 0)»).
El verde del mismo test (`node --test n8n/test/workflows.test.mjs`, 16/16) quedó registrado en las Tareas 2, 3 y
final. Se repite `revisar` con `ARQ_COMPUERTA_ENTREGA=0`.
