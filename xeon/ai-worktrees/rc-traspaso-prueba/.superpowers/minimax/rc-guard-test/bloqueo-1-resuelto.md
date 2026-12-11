# Bloqueo rc-guard-test — la suite completa no queda verde sin un cambio fuera de alcance

Fecha: 2026-11-22. Rama `feat/rc-pulido`. Commit de la tarea 1 ya creado: `a19d093`.

## Qué se cumplió

- `tests/test_bot_wiring.py` escrito con el código del plan (solo reformateado, ver desvíos).
- Rojo válido contra `develop`: `TypeError: TypeHandler.__init__() got an unexpected keyword argument 'group'`
  (`verificar.sh rc-guard-test 1 --rojo`, exit del comando 1).
- Verde aislado: `uv run pytest -q tests/test_bot_wiring.py` → `2 passed`.
- `uv run ruff check .` → `All checks passed!`.

## Qué NO se cumple

Criterio de aceptación «`uv run pytest -q` verde»: **1 failed, 211 passed**.

```
FAILED tests/test_bot_wiring.py::test_build_application_does_not_raise_and_guard_is_first
src/xeon_rc/bot.py:357: in guard
    _log.warning("update_denegado", ...)
.venv/.../structlog/_output.py:113: ValueError: I/O operation on closed file.
```

## Causa exacta (verificada)

Contaminación de estado global entre tests, no un fallo de `src/`:

1. `tests/test_bot_robustez.py::test_main_hides_rejected_token` (línea 108) llama a `bot.main(...)`.
2. `bot.main` llama a `_configurar_log()` (`src/xeon_rc/bot.py:821` y `:835-845`), que hace
   `structlog.configure(logger_factory=PrintLoggerFactory(file=sys.stderr), cache_logger_on_first_use=True)`.
   En ese momento `sys.stderr` es el stream capturado por pytest para ESE test, que se cierra al terminar.
3. La configuración de structlog es global y nadie la restablece. El test nuevo corre justo después
   (orden alfabético: `test_bot_robustez.py` → `test_bot_wiring.py`) y es el primero de la suite que ejecuta el
   camino de denegación del guard, que escribe con `_log.warning` → stream cerrado → `ValueError` en vez de
   `ApplicationHandlerStop`.

Comprobaciones:

- `uv run pytest -q tests/test_bot_robustez.py::test_main_hides_rejected_token tests/test_bot_wiring.py` → 1 failed, 2 passed.
- `uv run pytest -q --deselect tests/test_bot_robustez.py::test_main_hides_rejected_token` → 211 passed.

## Por qué me detuve

El arreglo está en la infraestructura de tests, no en el test nuevo ni en `src/`, y el plan declara fuera de alcance
«cualquier otro cambio» y solo permite tocar `src/` si el test revela un fallo real (este no lo es: en producción
`_configurar_log()` corre una vez con el stderr real). No improvisé.

## Arreglo mínimo propuesto (lo decide el arquitecto)

Opción A (recomendada), en `tests/conftest.py`: fixture autouse que deje structlog en sus valores por defecto
después de cada test.

```python
@pytest.fixture(autouse=True)
def structlog_limpio() -> Iterator[None]:
    yield
    structlog.reset_defaults()
```

Opción B, solo en `tests/test_bot_robustez.py::test_main_hides_rejected_token`: `monkeypatch.setattr(bot, "_configurar_log", lambda: None)`
(más acotado, pero deja la trampa armada para el próximo test que llame a `bot.main`).

No probé ninguna de las dos: ambas tocan archivos fuera de alcance.

## Desvíos respecto del plan (para la revisión)

1. **Comando del rojo:** el literal del plan falla con
   `fatal: 'develop' is already used by worktree at '/home/cesar/Dev/personal/wt-rc-develop'`. Esa primera corrida
   quedó registrada en `verificacion.txt` como rojo inválido (exit del comando 0). Lo repetí agregando solo
   `--detach` a `git worktree add`; mismo commit de `develop`, mismo test, mismo `grep`. Esa es la evidencia válida.
2. **Formato del test:** el código literal del plan no pasa `ruff` (3 × E501 con límite 110 y 1 × I001). Apliqué
   `ruff format` + `ruff check --fix` sobre el archivo: solo saltos de línea, sin cambio semántico. El rojo se
   registró con la versión sin formatear; el verde, con la formateada.
3. **Orden:** hice el commit `a19d093` antes de correr la suite completa. El commit contiene un test que pasa
   aislado y falla en la suite por la causa de arriba. No lo revertí.

## Estado del repo

- `/tmp/wt-guard-rojo` eliminado; no quedan worktrees extra.
- Sin push, sin merge, sin stash, sin cambio de rama.
