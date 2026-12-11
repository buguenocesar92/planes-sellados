# seg-tel-f5a — reporte del constructor

Commits: f86381f (T1 puente), la T2 (fragmentos cifrados), c7148dd (T3 dialplan y humo), 5c2f289 (T4 docs).

## Desviaciones del plan (todas justificadas en el código)
- **Patrón único en el dialplan.** Un canal Local exige que la extensión exista (`i` no sirve: «No such extension/context»). El
  contexto `transcribir-1511` lleva un patrón de 32 dígitos (8-4-4-4-12); solo existe con `TRANSCRIBIR_LAB=1`. d1 y el humo
  admiten solo ese patrón.
- **`System(… &)` + `asterisk -rx "channel originate"`** (script `iniciar-transcripcion.sh`) en vez de `Originate()`: no bloquea el canal.
  Documentado en el README del laboratorio.
- **Con `TRANSCRIBIR_LAB≠1` el entrypoint borra los bloques `>>> TRANSCRIBIR`**: el dialplan en ejecución no tiene ninguna línea de transcripción.
- **Puente y transcriptor en la red `lab` / `transcripcion` (interna).** El puente necesita salida para llegar a Laravel; el transcriptor, no.
  El receptor del humo comparte la red del puente (`127.0.0.1:8080`) porque el puente exige https o 127.0.0.1/tailnet.
- **Subred fija `LAB_SUBNET`** (por omisión 172.29.15.0/24) para el origen permitido del puente: la red de `asterisk-1511` cambia en su próximo `up`.
- p4 cubre transcriptor Y Laravel caídos. `parcial` se valida pero no se guarda.
- La verificación del humo se corrió con las variables de la corrección 12 (`humoenv`: ASTERISK_CONTENEDOR=asterisk-f5, COMPOSE_PROJECT_NAME=asterisk-f5, puertos 15060/15061/11000/12000, LAB_SUBNET=172.29.16.0/24, TRANSCRIBIR_LAB=1); `verificar.sh` no las repite en la línea del comando.
- Se retiró de `verificacion.txt` un bloque de la T3 sin cierre (corrida cortada por el plazo del shell); queda una nota.

## Medición (3 llamadas, frase ficticia espeak-ng ~5 s, modelo urgente)
Latencia fin de frase → texto: 5,1 / 4,7 / 4,9 s (mediana ≈ 4,9 s, < 6 s: sin hallazgo). Puente ~20 % CPU, ~60 MiB; transcriptor hasta ~200 % CPU, ~2,1 GiB.

## Hallazgos / pendientes
- `llamadas_1511` no tiene purga por plazo (vacío de F1), anotado en CHANGELOG y DESPLIEGUE.
- `PUENTE_MODO` en producción comparte candado con los dictados de terreno: decisión pendiente.
- La imagen del puente se construyó y corrió en el humo; el escáner `universal-pattern-detector` sale 0 con 62 BAJO ajenos a esta tarea.
- Incidente de proceso: un heredoc anidado mío ejecutó líneas sueltas (sin efecto: variables vacías). `asterisk-1511` fue recreado por OTRA sesión (worktree seg-asterisk) a las 21:09 UTC, no por mí; yo nunca lo toqué.
