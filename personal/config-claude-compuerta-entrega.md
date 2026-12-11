# config-claude: compuerta de entrega

Fecha: 2026-11-01. Estado: aprobado (salida 0, Claude Opus) e integrado a `main` (`d182bc8`).

## Cambios
- `verificar.sh`: registra cada verificación con su código de salida real.
- `comprobar-entrega.sh`: `revisar` rechaza sin gastar modelo si hay comandos en rojo, tareas sin verificar, escáneres faltantes o cambios sin commit.
- Los rechazos mecánicos no gastan rondas de modelo; tope de 6 por plan.
- Aviso al sellar con más de 6 tareas y regla de planes de menos de 20 KB de diff.
- `metricas.tsv` y `claude-arquitecto.sh metricas`.
- Corregido: el constructor tomaba como aprobada una revisión que solo citaba `VEREDICTO: APROBADO`.

## Línea base
447 corridas: 27% aprobadas en la primera revisión. Con diff menor a 20 KB cierra en una ronda el 50%; con diff mayor, el 16%.

## Verificación
280 de 280 tests bats, repetidos por el arquitecto sobre el commit final, más casos frontera con los scripts reales.

## Límites
La compuerta filtra, no autentica: `verificacion.txt` lo escribe el constructor. Un comando fallido que no se repita en verde sigue bloqueando hasta correrlo de nuevo.
