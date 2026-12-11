### Revisión de Implementación — Ronda 2 de 4

#### 1. Seguimiento de la Revisión 1 (Compuertas Mecánicas)
En la revisión anterior se identificaron 3 ejecuciones con `rojo=0` que salieron con `exit=1` debido a longitud de línea (`E501 Line too long` en tests):
1. **Tarea 3 (`rojo=0`, exit 1)**: `tests/test_trust_bot.py` corregido y re-verificado limpiamente con `exit=0` (líneas 1574-1581 de `verificacion.txt`).
2. **Tarea 4 (`rojo=0`, exit 1)**: `tests/test_termux_trust.py` corregido y re-verificado limpiamente con `exit=0` (líneas 1582-1589 de `verificacion.txt`).
3. **Tarea final (`rojo=0`, exit 1)**: `tests/test_termux_trust.py` corregido y re-verificado limpiamente con `exit=0` (líneas 1590-1597 de `verificacion.txt`).

Los 3 ítems quedaron completamente resueltos y la evidencia está registrada en `verificacion.txt`.

---

#### 2. Cumplimiento contra el Plan y Criterios de Aceptación

- **Tarea 1 — Gestor (`src/xeon_rc/tmux_manager.py` y `tests/helpers.py`)**:
  - `pending_trust` captura el pane (`-p -J -S -40`) y valida contra `TRUST_RE` solo si la ventana existe y no está muerta.
  - `answer_trust` corre dentro de `_candado()`, valida `expected_pid` y no envía teclas (`y`/`n`) si `pending_trust` es falso.
  - `stop` corre dentro del candado y valida `expected_pid`, arrojando `ValueError` si el PID no coincide antes de matar la ventana.
  - Pruebas en [test_trust_manager.py](file:///home/cesar/Dev/personal/wt-rc-trust/tests/test_trust_manager.py) cubren detección, texto espurio, ventana muerta, ventana inválida y validación de PID.

- **Tarea 2 — Servicio y CLI (`src/xeon_rc/service.py` y `src/xeon_rc/cli.py`)**:
  - `Fleet.__init__` soporta `trust_wait` y `sleep` inyectables.
  - `start` y `resume_recent` realizan una sola espera agrupada (`sleep(trust_wait)`) si hay ventanas arrancadas, reportando `needs_trust` correctamente.
  - `rc-fleet trust` implementa `--accept`, `--reject`, entrada por argumento o `--stdin`, y enlace seguro mediante `--pid`.
  - Pruebas en [test_trust_service_cli.py](file:///home/cesar/Dev/personal/wt-rc-trust/tests/test_trust_service_cli.py) validan flujos humanos y estructurados en JSON.

- **Tarea 3 — Bot (`src/xeon_rc/bot.py`)**:
  - `Fleet` instanciado con `trust_wait=6.0`.
  - `TEXTO_CONFIANZA` escapa adecuadamente el `label` con `html.escape`.
  - Teclado inline `_teclado_confianza` enlaza `window_id:pid` en el registro de callbacks (`t:<token>` y `u:<token>`).
  - `_ruta_confianza` comprueba la vigencia de la ventana y su PID; en rechazo ejecuta `stop(wid, expected_pid=pid)`.
  - `format_status` incluye `⏳ espera confianza`.
  - Pruebas en [test_trust_bot.py](file:///home/cesar/Dev/personal/wt-rc-trust/tests/test_trust_bot.py) cubren aceptación, rechazo, stale PID y visualización de estado.

- **Tarea 4 — Atajos Termux (`termux/Nuevo-Claude.sh` y `termux/Reanudar-Claude.sh`)**:
  - La llamada a `resume-recent` incluye `< /dev/null` para no consumir la entrada estándar.
  - Se implementó un registro de máquina dedicado (`rc-fleet trust @<id> --accept --pid <pid>`) validado estrictamente con expresiones regulares, previniendo que etiquetas de proyecto con saltos o caracteres engañosos suplanten el ID de la ventana.
  - El ID viaja siempre por `stdin` y el PID por argumento validado (`^[0-9]+$`), impidiendo inyección de comandos remotos.
  - Pruebas en [test_termux_trust.py](file:///home/cesar/Dev/personal/wt-rc-trust/tests/test_termux_trust.py) y [test_termux.py](file:///home/cesar/Dev/personal/wt-rc-trust/tests/test_termux.py) pasan íntegramente.

- **Documentación**:
  - [README.md](file:///home/cesar/Dev/personal/wt-rc-trust/README.md) documenta la sección «Primera vez en un proyecto», el diálogo de confianza, los botones de Telegram y el comando `rc-fleet trust`.

- **Seguridad y Límites de Alcance**:
  - Sin inyecciones de comandos (sin shells inseguros, IDs validados con `^@[0-9]+$`, PIDs numéricos).
  - Sin exposición de credenciales o secretos.
  - Prevención de TOCTOU / reutilización de IDs de tmux vinculando el PID esperado.
  - Archivos fuera de alcance (`config.py`, `security_log.py` y sus tests) permanecieron intactos.
  - Análisis estático de seguridad: `red-team-fuzzer` con 0 ALTO y 0 MEDIO; `universal-pattern-detector` sin nuevos hallazgos; suite completa de 261 tests pasando; `ruff` y `shellcheck` limpios.

VEREDICTO: APROBADO
