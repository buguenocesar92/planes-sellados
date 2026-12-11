# Bloqueo — Tarea 2: hay respuestas 500 por 1020, pero sólo bajo saturación artificial

El plan manda escribir esto si ALGUNA respuesta es 500 y no arreglarlo por cuenta propia. No se arregló nada.

## Qué se midió

MariaDB 11.8.9, `innodb_snapshot_isolation=ON`, REPEATABLE READ. 8 procesos × 20 lotes × 50 puntos del MISMO móvil por
el núcleo HTTP, más los procesos ajenos indicados (2 por tipo). 160 lotes por fila. Sonda sobre
`RastroDuranteRelevosTest`, variando pausa y tipo de proceso (la sonda se borró).

| Procesos ajenos | Pausa | Relevos | Despachos | 1020 en lotes | Reintentos | Peor lote | Fuera de 2xx |
|---|---|---|---|---|---|---|---|
| ninguno (control) | — | 0 | 0 | 0 | 0 | 0 | 0 |
| relevo + despacho | 2000 ms | 3 | 1 | 2 | 2 | 1 | 0 |
| relevo + despacho | 1000 ms | 3 | 2 | 2 | 2 | 1 | 0 |
| relevo | 250 ms | 7 | 0 | 2 | 2 | 1 | 0 |
| despacho | 250 ms | 0 | 4 | 7 | 7 | 1 | 0 |
| relevo + despacho | 250 ms (6 corridas) | 6–11 | 4–6 | 9–12 | 9–12 | 3 | 0 |
| despacho | 0 (6 corridas) | 0 | 17–18 | 23–30 | 23–30 | 2 | 0 |
| **relevo** | **0** | **2129** | 0 | **800** | **800** | **5** | **160 (500)** |
| **relevo + despacho** | **0** | **982** | 0 | **719** | **719** | **5** | **131 (500)** |

Dos corridas previas de la versión completa sin pausa, en el test original, dieron 127 y 135 respuestas 500. En la
última fila, además, un despacho falló con 1020 sobre `turnos` (agotó sus 3 intentos).

## Cómo leerlo

- El mecanismo está probado con un solo intento: la foto la abre `Turno::conductorId()` y el `upsert` comprueba la clave
  foránea de `turnos` y de `users` (`CandadoDelMovilAntesDeLeerTest`, «límite medido», 4 casos).
- Los 500 sólo salieron con `ReporteroDelTurno::entregar()` llamado POR REFLEXIÓN en bucle sin pausa (cientos por segundo
  sobre un turno). El servicio no puede hacerlo: un relevo exige 20 s de candidato o 120 s de retención.
- A 250 ms el peor lote usó 3 de 4 reintentos: hay margen, pero no es infinito.

## Qué tiene que decidir el arquitecto

1. Aceptar el límite medido (los tests versionados fijan 0 respuestas fuera de 2xx a ritmo de un cambio por segundo y
   con despachos sin pausa), o
2. planificar el arreglo en otra tarea. Candidato NO probado: leer el conductor antes de abrir la transacción, para que
   la foto no exista al comprobar la clave foránea. El candado del turno cambiaría el orden de candados con el
   Despachador (turno → incidente), y habría que medir deadlocks.

## Primera activación concurrente: no bloquea

16 procesos × 10 vueltas × 4 corridas, `features` sin la fila: 640 de 640 llamadas sin error y UNA fila `true` por
vuelta. Quedan 16 auditorías IGUALES (false → true) por vuelta, ninguna contradictoria. Límite, no bloqueo.
