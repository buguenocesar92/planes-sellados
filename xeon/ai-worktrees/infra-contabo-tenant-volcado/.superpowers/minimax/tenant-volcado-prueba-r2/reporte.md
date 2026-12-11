# Reporte del constructor — tenant-volcado-prueba-r2 (3-dic)

| Tarea | Commit | Verificación local |
|---|---|---|
| 1 `probar`, ayudante y descarga en el stub | 2aef3c1 | rojo exit=1 · bats 9/9 exit=0 · shellcheck exit=0 (la primera corrida dio SC2016 info en el filtro jq; se silenció con comentario y se repitió el mismo comando) |
| 2 `muestra` y aviso | 59801b0 | rojo exit=1 (5/6) · bats 6/6 exit=0 · shellcheck exit=0 · bats de la tarea 1 repetido sobre el script nuevo exit=0 |
| 3 README y aislamiento | b7a753f | rojo exit=1 · verde **exit=1**: 3/4; la prueba 1 no puede pasar como está en el plan (ver bloqueo.md) |
| final | — | red-team-fuzzer exit=0 (0 hallazgos) · universal-pattern-detector exit=0 pero con **0 archivos analizados** (solo mira php/ts/js/py: su verde no prueba nada en este repo) |

## Pendiente

- **Bloqueo de la Tarea 3** (bloqueo.md): el título de la prueba 1 de `tests/retiro-prueba-aislamiento.bats` contiene los
  fragmentos que la misma prueba prohíbe en los archivos del carril, que la incluyen. Hace falta que el arquitecto cambie
  ese título.
- **Final remoto**: falta (CI de la cuenta personal pausado; regla (e)). Lo corre el arquitecto.
- Queda para el CI del PR: la suite bats completa, en particular `tests/acciones-retiro-volcado.bats` por el cambio de la
  rama `copyto` del stub `retiro-rclone` (la subida conserva el comportamiento anterior; no lo corrí por la regla de carga),
  más `make shellcheck` y `make secretos`.
- Sin probar contra binarios reales: `rclone` real (el stub ignora `--contimeout/--timeout/--retries`; el rclone real
  descarga primero a un `*.partial` dentro de `trabajo/`, que sigue cifrado) y el formato exacto de `tar -tv` del
  VPS (el parser toma 5 campos y luego el nombre; nombres con caracteres especiales salen escapados por
  `--quoting-style=escape` y no calzarían con el nombre crudo de un volumen del manifiesto → `volumen_distinto`).
