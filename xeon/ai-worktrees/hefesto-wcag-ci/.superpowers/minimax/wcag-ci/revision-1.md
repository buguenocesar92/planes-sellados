1. `e2e/wcag/informe.ts:110`: `validarExcepciones()` no devuelve las entradas “tal cual”; reconstruye `{ id, url, motivo, vence }` y elimina cualquier clave adicional. Debe validar los campos y devolver el objeto original sin modificar sus claves.

2. `log.txt:1`: hay cuatro commits; el plan exige exactamente uno por tarea. El commit `973983ac…` debe integrarse en el commit de la tarea 1, dejando tres commits ordenados por tarea.

VEREDICTO: CAMBIOS
1. `e2e/wcag/informe.ts:110`: `validarExcepciones()` no devuelve las entradas “tal cual”; reconstruye `{ id, url, motivo, vence }` y elimina cualquier clave adicional. Debe validar los campos y devolver el objeto original sin modificar sus claves.

2. `log.txt:1`: hay cuatro commits; el plan exige exactamente uno por tarea. El commit `973983ac…` debe integrarse en el commit de la tarea 1, dejando tres commits ordenados por tarea.

VEREDICTO: CAMBIOS
