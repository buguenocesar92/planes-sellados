1. [REPETIDO] `app/firestore.rules:205-217` — `cupoSubeLoVendido()` solo verifica que la clave del puesto actual exista. Permite añadir claves falsas o valores distintos de `true`, inflando `vendidos` sin vender esos puestos. Falta el caso adversarial en `app/tests/reglas/panelVentas.rules.test.js:191-219`. Corrección: hacer que cada clave nueva sea verificable como un puesto que pasa a `vendido` en el mismo commit, validar sus valores y añadir un test de rechazo para claves extra; si las reglas no pueden iterar el mapa, rediseñar el protocolo mediante una escritura confiable por servidor.

2. `log.txt:5` — El commit usa `refactor(ventas)`, tipo no permitido por AGENTS.md. Corrección exacta: renombrarlo a un tipo autorizado, por ejemplo `chore(ventas): lee el cupo del día una sola vez en la transacción`.

VEREDICTO: CAMBIOS
1. [REPETIDO] `app/firestore.rules:205-217` — `cupoSubeLoVendido()` solo verifica que la clave del puesto actual exista. Permite añadir claves falsas o valores distintos de `true`, inflando `vendidos` sin vender esos puestos. Falta el caso adversarial en `app/tests/reglas/panelVentas.rules.test.js:191-219`. Corrección: hacer que cada clave nueva sea verificable como un puesto que pasa a `vendido` en el mismo commit, validar sus valores y añadir un test de rechazo para claves extra; si las reglas no pueden iterar el mapa, rediseñar el protocolo mediante una escritura confiable por servidor.

2. `log.txt:5` — El commit usa `refactor(ventas)`, tipo no permitido por AGENTS.md. Corrección exacta: renombrarlo a un tipo autorizado, por ejemplo `chore(ventas): lee el cupo del día una sola vez en la transacción`.

VEREDICTO: CAMBIOS
