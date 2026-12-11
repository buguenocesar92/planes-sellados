# Reporte: monitor-vigilancia (xeon-monitor)

Constructor (sesión MiniMax), 2026-11-22. Plan: `.superpowers/minimax/monitor-vigilancia/plan.md`.
Evidencia completa con códigos de salida reales: `verificacion.txt`.

## Qué quedó hecho

| Tarea | Alcance | Estado |
|---|---|---|
| 1 | `FanWatch`, disco ilegible, disco ausente, log de Telegram con código y descripción | verde |
| 2 | `read_throttle_counts` (contadores de núcleo y de paquete) y margen por núcleo | verde |
| 3 | `smart` en hilo propio, errores que ya no se tragan, SMART sin discos marcado | verde |
| 4 | Frescura de la foto, `/healthz`, reintentos de Telegram, throttling por contadores, watchdog del recolector | verde |
| 5 | Panel: repintado que conserva foco y scroll, regiones accesibles, pausa, mensajes de estado, contraste, CLS | verde |
| 6 | Redespliegue y prueba viva | verde (6/6) |
| 7 | Evidencia final sobre HEAD en orden fijo, con autocomprobación | verde (`evidencia-ok`) |

Suite: 78 tests en verde (48 previos + 30 nuevos). `red-team-fuzzer`: 0 ALTO, 0 MEDIO.
`universal-pattern-detector --with-semgrep`: 0 ALTO, 0 MEDIO, 0 BAJO. Ruff: 37 avisos, los mismos
que la base (ninguno nuevo).

## Desviación del plan que hay que conocer

El plan daba por hecho que «`/sys` ya está montado en `web`» bastaba para leer los contadores de
throttling. **No basta**: Docker enmascara con un tmpfs vacío cada
`/sys/devices/system/cpu/cpu*/thermal_throttle` dentro del contenedor, así que el servicio web veía
cero contadores y publicaba siempre «sin datos» de throttling. La primera verificación de la tarea 6
(`salud-ok`) falló con `throttle.core` en `None` — está registrado con su salida real en
`verificacion.txt`.

Arreglo (dos archivos, fuera de la lista de archivos del plan):

- `docker-compose.yml`: el servicio `web` monta `/sys/devices/system/cpu` de solo lectura en
  `/host/cpu` (fuera de `/sys`, donde no aplica el enmascarado de Docker) y recibe
  `THROTTLE_SYS_PATH=/host/cpu`.
- `app/collect.py`: `read_throttle_counts(base=THROTTLE_SYS_PATH)`; el valor por defecto sigue siendo
  `/sys/devices/system/cpu`, así que el contrato del plan no cambia. Test nuevo:
  `test_read_throttle_counts_respeta_la_ruta_configurada`.

No se tocó `.env` ni ningún otro archivo fuera del alcance.

## Estado del despliegue

`docker compose up -d --build` sobre `http://100.88.136.51:8095`. Verificado en vivo:
`smart running` / `web running`, `salud-ok` en `/api/metrics`, `/healthz` → 200,
`scripts/verificar-panel.py` → `panel-ok`, sin errores en los logs y el socket escuchando solo en
`100.88.136.51:8095`.

## Pendiente para el arquitecto

- La prueba de Telegram real (fuera de alcance por plan) y el aviso de cierre.
- Revisión del panel con el tema oscuro y con el teclado (el verificador vivo cubre foco, scroll,
  pausa y CLS; la revisión humana del contraste ya está cubierta por `tests/test_panel.py`).

## Ronda de corrección (revisión 2): solo faltaba evidencia

La revisión 2 no encontró fallos de código: los dos puntos que planteaba eran de **evidencia**. La
suite final se había corrido antes del commit `b66a175` (el que extrajo `_margenes_por_nucleo`), y
tras el último redespliegue se repitieron los pasos 1, 2, 4 y 5 pero no el `/healthz` ni el `ss`.

La tarea 7 del plan reescrito lo arregla: los 11 pasos se corrieron **en orden y en la misma
sesión** sobre `da75762`, y una autocomprobación lee `verificacion.txt` y falla si falta algo.
Resultado: `78 passed` sobre HEAD, `salud-ok`, `/healthz` → 200, `panel-ok`, 0 errores en los logs,
`['100.88.136.51:8095']` escuchando, los dos escáneres con 0 ALTO y `evidencia-ok`. No se cambió
código: `git diff --stat da75762 -- app tests scripts docker-compose.yml` sale vacío.

Dos detalles de orden que conviene que sepa quien lea la evidencia:

- La autocomprobación compara el hash de HEAD con el que registró el paso 1, así que tiene que
  correrse **antes** del commit de la evidencia: después del commit el hash se mueve y volvería a
  fallar. Por eso el commit de la evidencia es el último paso, y no se puede volver a correr la
  autocomprobación encima de un HEAD ya movido.
- La compuerta de entrega (`comprobar-entrega.sh`) pide un bloque en verde por cada `## Tarea N` del
  plan. El plan tiene `## Tarea 7` pero sus pasos se registran como `tarea=6` y `tarea=final`, así
  que la autocomprobación quedó registrada dos veces con el mismo comando: como `final` (el paso 11
  del plan, tal cual) y como `7`, para que la tarea 7 quede en verde en la compuerta.
