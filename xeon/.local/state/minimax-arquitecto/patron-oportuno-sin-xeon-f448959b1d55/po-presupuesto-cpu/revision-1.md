### Evaluación contra el plan sellado

Se revisó la implementación de MiniMax en la rama `bugfix/po-presupuesto-cpu` contra el [plan.md](file:///home/cesar/.local/state/minimax-arquitecto/po-presupuesto-cpu-39d65ca7f72c/po-presupuesto-cpu/plan.md), contrastando el [diff.patch](file:///home/cesar/.local/state/minimax-arquitecto/po-presupuesto-cpu-39d65ca7f72c/po-presupuesto-cpu/diff.patch), el historial de commits en [log.txt](file:///home/cesar/.local/state/minimax-arquitecto/po-presupuesto-cpu-39d65ca7f72c/po-presupuesto-cpu/log.txt) y la evidencia de ejecución en [verificacion.txt](file:///home/cesar/.local/share/ai-worktrees/po-presupuesto-cpu/.superpowers/minimax/po-presupuesto-cpu/verificacion.txt).

---

#### 1. Cumplimiento de criterios de aceptación

- **Tarea 1 ([presupuesto.py](file:///home/cesar/.local/share/ai-worktrees/po-presupuesto-cpu/src/patron_oportuno/presupuesto.py) y [hook.py](file:///home/cesar/.local/share/ai-worktrees/po-presupuesto-cpu/src/patron_oportuno/hook.py)):**
  - Se creó el módulo `presupuesto.py` sin dependencias del resto del paquete.
  - Implementa las funciones puras `cpu_por_defecto`, `limites_cpu`, `limite_memoria`, `mensaje_cpu`, `mensaje_memoria` y `memoria_agotada`, además de `fijar` y `acotar`.
  - `hook._limitar_recursos()` delega en `presupuesto.fijar((5, 5), 1024**3)` conservando exactamente sus límites originales, sin instalar manejador de señal ni alterar su salida 0.
- **Tarea 2 ([cli.py](file:///home/cesar/.local/share/ai-worktrees/po-presupuesto-cpu/src/patron_oportuno/cli.py)):**
  - Se agregaron los argumentos `--max-cpu` (1..86400) y `--max-memoria` (128..1048576 MB, default 2048 MB) a los subparsers `medidas` y `revisar`.
  - Los comandos `hook`, `silenciar` y `diagnostico` se despachan antes y no aceptan ni aplican estos límites.
  - El valor por defecto de `--max-cpu` es 60 s en archivo único y `min(60 + ceil(max_segundos), 86400)` en modo árbol.
  - Se captura `MemoryError` alrededor de la extracción devolviendo código `3` a través de `memoria_agotada()`.
  - Se actualizó el help de `--max-segundos` señalando que el tope duro es `--max-cpu`.
- **Tarea 3 ([herramientas.py](file:///home/cesar/.local/share/ai-worktrees/po-presupuesto-cpu/src/patron_oportuno/herramientas.py) y [test_herramientas_revisar.py](file:///home/cesar/.local/share/ai-worktrees/po-presupuesto-cpu/tests/test_herramientas_revisar.py)):**
  - `revisar_cambio` pasa `--max-cpu` calculado con `_cpu_mcp(timeout)` (80% del plazo de pared, acotado a 86400) y `--max-memoria 1024`.
  - El código de salida 3 se traduce limpiamente al diccionario `{"error": "presupuesto"}`.
  - Se actualizó el caso de fallo genérico `exit 3` a `exit 4` en las pruebas existentes y se documentó `presupuesto` en el docstring.

---

#### 2. Calidad de las pruebas y verificaciones

- Cada tarea cuenta con su ciclo estricto TDD (rojo y verde) verificado en [verificacion.txt](file:///home/cesar/.local/share/ai-worktrees/po-presupuesto-cpu/.superpowers/minimax/po-presupuesto-cpu/verificacion.txt):
  - **Tarea 1**: Rojo por `ImportError`, verde con 76 passed.
  - **Tarea 2**: Rojo por argumentos no reconocidos, verde con 79 passed.
  - **Tarea 3**: Rojo por ausencia de flags y error no traducido, verde con 65 passed.
- **Tarea final**:
  - Suite completa: **771 passed** (0 fallos).
  - Linter: `ruff check src tests scripts` limpio (exit 0).
  - Seguridad: `red-team-fuzzer --base 020b4eb .` con **0 ALTO, 0 MEDIO**.
  - Olores de código: `universal-pattern-detector --with-semgrep --base 020b4eb .` con **0 ALTO, 0 MEDIO**, sin olores nuevos introducidos por el cambio.
- Las pruebas en [test_presupuesto.py](file:///home/cesar/.local/share/ai-worktrees/po-presupuesto-cpu/tests/test_presupuesto.py) y [test_herramientas_revisar.py](file:///home/cesar/.local/share/ai-worktrees/po-presupuesto-cpu/tests/test_herramientas_revisar.py) prueban de forma real:
  - Corte efectivo por CPU infinita devolviendo código 3 en <10 s de pared.
  - Consumo hostil de memoria devolviendo código 3.
  - No elevación de límites duros heredados.
  - Rechazo con código 2 de argumentos fuera de rango o inválidos.

---

#### 3. Desviaciones controladas y alcance

MiniMax documentó tres adaptaciones necesarias respecto al borrador del plan:
1. `_plazo(timeout)` en `herramientas.py`: acota el timeout de pared a `PLAZO_MAX_SEGUNDOS` (~24.8 días) para evitar que `selectors.PollSelector.select` lance `OverflowError` al convertir milisegundos a un entero de C de 32 bits con `timeout=1e9`.
2. Ubicación del import `from patron_oportuno.cli import main` al inicio de `test_presupuesto.py` para cumplir la regla `E402` de `ruff`.
3. Extracción de `_argv_revision` en `herramientas.py` para mantener `revisar_cambio` por debajo de los umbrales de complejidad ciclomática y longitud de función.

El diff modifica exclusivamente los 4 archivos de código y 2 archivos de prueba definidos en el alcance. No se detectaron vulnerabilidades de seguridad, inyecciones ni fugas de información.

VEREDICTO: APROBADO
