He completado la revisión exhaustiva de la implementación realizada por MiniMax contra el plan sellado ([plan.md](file:///home/cesar/.local/state/minimax-arquitecto/wt-rc-confianza-fix-9786b4765f6c/rc-confianza-fix/plan.md)), el diff ([diff.patch](file:///home/cesar/.local/state/minimax-arquitecto/wt-rc-confianza-fix-9786b4765f6c/rc-confianza-fix/diff.patch)), el historial de commits ([log.txt](file:///home/cesar/.local/state/minimax-arquitecto/wt-rc-confianza-fix-9786b4765f6c/rc-confianza-fix/log.txt)) y el registro de verificaciones ([verificacion.txt](file:///home/cesar/Dev/personal/wt-rc-confianza-fix/.superpowers/minimax/rc-confianza-fix/verificacion.txt)).

---

### 1. Evaluación por Tareas y Componentes

#### Tarea 1 — Gestor: captura visible y diálogo en última línea no vacía (H1)
* **[tmux_manager.py](file:///home/cesar/Dev/personal/wt-rc-confianza-fix/src/xeon_rc/tmux_manager.py#L261-L276)**:
  * Se eliminó el parámetro `-S -40` de `capture-pane`, capturando únicamente la pantalla visible actual.
  * `TRUST_RE` se ajustó a `^Trust .+\? \[y/N\]\s*$` y se valida con `fullmatch` exclusivamente contra la última línea no vacía (`lineas[-1]`), impidiendo que diálogos ya contestados en líneas anteriores sigan contando como pendientes.
  * `answer_trust` mantiene la revalidación de `pending_trust` bajo candado atómico antes de enviar las teclas `send-keys`.
* **[tests/test_confianza_fix_manager.py](file:///home/cesar/Dev/personal/wt-rc-confianza-fix/tests/test_confianza_fix_manager.py)**:
  * Implementa las pruebas solicitadas en el plan (`test_capture_is_visible_screen_only`, `test_prompt_must_be_last_non_empty_line`, `test_prompt_last_line_with_trailing_blank_lines`).
  * En `verificacion.txt`, la fase roja falló como correspondía (3 failed, 2 passed) y tras la implementación pasó a verde (5 passed).

#### Tarea 2 — Bot y servicio: respuesta de un solo uso y rechazo que cierra la ventana (H1, H3)
* **[bot.py](file:///home/cesar/Dev/personal/wt-rc-confianza-fix/src/xeon_rc/bot.py#L705-L745)**:
  * `_ruta_confianza` consume la entrada con `_registry(context).pop(...)`. Dado que ✅ y ❌ comparten la misma clave en el registro, invocar cualquiera de los dos anula inmediatamente el otro, respondiendo `TEXTO_VENCIDO` ante un segundo toque sin interactuar con tmux.
  * La ruta `u:` delega el cierre al servicio y muestra `TEXTO_CERRADA` ("Cerrada sin confiar.") cuando `resultado.get("closed")` es verdadero.
* **[service.py](file:///home/cesar/Dev/personal/wt-rc-confianza-fix/src/xeon_rc/service.py#L240-L265)**:
  * En `Fleet.trust`, cuando `accept=False`, se invoca `self.manager.stop(window_id, expected_pid=expected_pid)` y se devuelve el booleano en `"closed"`. Cuando `accept=True`, `"closed": False`.
* **[tests/test_confianza_fix_bot.py](file:///home/cesar/Dev/personal/wt-rc-confianza-fix/tests/test_confianza_fix_bot.py)** y **[tests/test_trust_service_cli.py](file:///home/cesar/Dev/personal/wt-rc-confianza-fix/tests/test_trust_service_cli.py#L56-L59)**:
  * Cubre reintentos dobles, rechazo tras aceptación y cierre efectivo de la ventana.
  * Se ajustó la aserción de `test_status_and_trust` para incluir `"closed": False` tal como indicaba el plan.
  * En `verificacion.txt`, se evidencia el ciclo TDD completo (rojo con 4 fallos, verde con 4 passed, y corrección de largo de línea detectado por ruff).

#### Tarea 3 — Config, rutas, CLI y registro (H2, H4, H5, H6)
* **[config.py](file:///home/cesar/Dev/personal/wt-rc-confianza-fix/src/xeon_rc/config.py#L70-L98)**:
  * Se retiró `tmux_socket` de `_empty_is_unset` y se añadió el validador `_empty_tmux_socket`: cadenas vacías o de puros espacios retornan a `"rc-fleet"`, permitiendo `None` solo cuando se pasa explícitamente en tests.
* **[paths.py](file:///home/cesar/Dev/personal/wt-rc-confianza-fix/src/xeon_rc/paths.py#L24-L35)**:
  * Se define `CATEGORIAS_PELIGROSAS = frozenset({"Cc", "Cf", "Zl", "Zp", "Co", "Cs"})` y se valida cada carácter en `_caracteres_peligrosos`, rechazando caracteres de dirección bidireccional, ancho cero, C1 y separadores de párrafo/línea.
* **[cli.py](file:///home/cesar/Dev/personal/wt-rc-confianza-fix/src/xeon_rc/cli.py#L275-L285)**:
  * En `_lineas_de_confianza`, el aviso humano ahora incorpora `--pid {pid}` cuando el pid está presente.
* **[security_log.py](file:///home/cesar/Dev/personal/wt-rc-confianza-fix/src/xeon_rc/security_log.py#L28-L51)**:
  * Rotación atómica con `COPIAS = 3`: `.2` pasa a `.3`, `.1` a `.2`, y el actual a `.1` usando `os.replace`, preservando permisos.
* **[README.md](file:///home/cesar/Dev/personal/wt-rc-confianza-fix/README.md#L111-L165)**:
  * Documenta en «Primera vez en un proyecto» que cada botón sirve una sola vez y que rechazar cierra la ventana; actualiza el ejemplo de la CLI con `--pid 1002` y la retención de 3 copias en «Lista blanca».
* **Tests de soporte**:
  * [tests/test_confianza_fix_varios.py](file:///home/cesar/Dev/personal/wt-rc-confianza-fix/tests/test_confianza_fix_varios.py) verifica socket por defecto, rechazo de unicode peligroso, conservación de tildes/ñ, pid en línea humana y las 3 copias de log.
  * [tests/test_config_vacios.py](file:///home/cesar/Dev/personal/wt-rc-confianza-fix/tests/test_config_vacios.py) y [tests/test_security_log_tope.py](file:///home/cesar/Dev/personal/wt-rc-confianza-fix/tests/test_security_log_tope.py) se actualizaron para reflejar el nuevo comportamiento esperado.

---

### 2. Criterios de Aceptación y Verificación

1. **Pruebas y Linters**:
   * `uv run pytest -q`: 291 tests pasando (100% verde).
   * `uv run ruff check .`: sin errores ni advertencias.
   * `shellcheck termux/*.sh`: limpio.
2. **Seguridad**:
   * `red-team-fuzzer`: 0 hallazgos ALTO, 0 hallazgos MEDIO.
   * `universal-pattern-detector`: 0 ALTO, 0 MEDIO. Los 12 olores BAJO corresponden a métricas de tamaño heredadas del código preexistente y alineadas con la decisión del plan ("no amerita patrón de diseño").
   * Sin inyecciones de comandos (invocaciones tmux mediante listas de argumentos), sin IDOR (validación de `window_id` y `expected_pid`), sin SSRF, y sin exposición de secretos.
3. **Flujo Git y Fuera de Alcance**:
   * Commits locales atómicos por tarea (`34a24ba`, `15363b1`, `2779041`, `bd0dad7`), redactados en español y sin mención a asistentes de IA.
   * Sin `git push`.
   * Los archivos reservados para el carril paralelo `rc-cicd` (`.github/`, `scripts/`, `deploy/`, `install.sh`, etc.) no sufrieron modificaciones.

VEREDICTO: APROBADO
