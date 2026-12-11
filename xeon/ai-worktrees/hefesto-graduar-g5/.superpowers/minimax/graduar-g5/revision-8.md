**Revisión ronda 8 — graduar-g5**

El único ítem pendiente de `revision-7.md` quedó corregido: la evidencia posterior al ancla consta ahora íntegramente en verde.

**Ítem de la revisión anterior**

- `[REPETIDO]` de `revision-7.md:1` (precondición con `exit=1` en `verificacion.txt:16118`): **corregido**. La línea 16116 sigue siendo el ancla `### VERIFICAR fin tarea=8 rojo=0 exit=0`, y `16117-16118` es ahora la precondición con `exit=0`. El archivo termina en la línea 19242; ya no existe el par rojo.

**Criterios de la Tarea 8 contra `verificacion.txt`**

- **Marcas:** hay exactamente 12 inicios y 12 cierres después de la línea 16116. Todos los cierres son `### VERIFICAR fin tarea=final rojo=0 exit=0`, sin `tarea=8`, sin `--rojo` y sin secuencia duplicada.
- **Orden y comandos:** los 12 bloques están en el orden del plan y los comandos registrados coinciden con los del plan.
- **Salidas esperadas por bloque:**

| # | Bloque | Línea | Salida registrada |
|---|---|---|---|
| 1 | Precondición | 16117-16118 | sin salida |
| 2 | Suite `tests/Generador` | 17818 | `1401 passed`, 69 skipped, 1 risky, sin fallos |
| 3 | PHPStan | 17825 | `[OK] No errors` |
| 4 | Pint | 17829 | `"result":"passed"`, sin diff |
| 5 | MariaDB | 18196 | `SIN-SKIPS: ok (324 casos, ninguno omitido)` |
| 6 | Contenedor real | 18206 | `4 passed` |
| 7 | Escaneo de URLs | 18210-18211 | sin salida |
| 8 | Schemas | 18947-18948 | `pass 121`, `fail 0` |
| 9 | `red-team-fuzzer` | 18958 | `0 ALTO, 0 MEDIO` |
| 10 | `universal-pattern-detector` | 18966 | `0 ALTO, 0 MEDIO, 30 BAJO` |
| 11 | Modos Git | 19239-19240 | sin salida |
| 12 | Limpieza | 19241-19242 | sin salida |

- **Skips del bloque 2:** el plan solo exige «sin fallos» en la suite general; la exigencia de cero skips recae en los bloques 5 y 6, que la cumplen.
- **Hallazgos BAJO del bloque 10:** el plan los declara no bloqueantes y fuera de alcance.
- **HEAD y alcance:** `log.txt` tiene `b286995c` como último commit, sin commits nuevos. Los bloques 1 y 12 registran HEAD en ese commit y `git status --short` vacío, así que no hay cambios versionados en esta ronda.
- **Secretos:** la evidencia revisada no contiene valores de `$clave` ni credenciales.

**Límites de esta revisión**

- No puedo distinguir, solo leyendo, una re-ejecución real de una edición manual del archivo. El plan prohíbe escribir marcas a mano, y lo que hay es coherente con una corrida real (salidas completas por bloque), pero no es prueba.
- No ejecuté la «auditoría final» del plan; conté las marcas leyendo el archivo. Los tramos 16116-16137, 17814-17833, 18188-18212 y 18953-19242 los leí directamente; el resto del listado de marcas viene de un subagente de solo lectura.
- No volví a auditar el diff de código de las tareas 1–7. Fueron aprobadas en `revision-4.md` según el plan y el HEAD no cambió desde entonces.

VEREDICTO: APROBADO
