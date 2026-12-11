**Revisión ronda 1 — watcher-autoheal: aprobado, sin cambios pendientes.**

Revisé el plan sellado, el diff completo (13 archivos), el log de 6 commits y `verificacion.txt`. No ejecuté comandos; las cifras de la verificación las contrasté con el diff.

**Por tarea:**
- **Tarea 1 (inventario):** sigue la decisión del arquitecto, que prevalece sobre la tarea escrita.
  - Los 5 contenedores `inventario-graneros-*` quedan como `on_demand` mediante un patrón en `config/inventory.yaml`. No se agregaron servicios `active_internal`, así que siguen siendo 19 activos y el test del inventario conserva `len == 19`.
  - Se agregaron los stacks `inventario` y `rrhh`, sin servicios.
  - Un test nuevo (`tests/test_muni_ops_snapshot.py:695`) comprueba que esos 5 contenedores son `on_demand`, que no están en `inv.servicios` ni en `cierre(activos)` y que, detenidos, no generan anomalías. El sanador salta todo nombre que no esté en `inv.servicios` (`muni_healer.py:134-136`), así que no puede actuar sobre ellos.
  - Nada de `recordatorios` ni de `personal/` aparte de `cas`. `cmp` del fixture sale 0.
- **Tarea 2 (`muni_promocion.py`):** cumple el contrato.
  - Un archivo corrupto lanza `ValueError` y nunca se reescribe. `version` se valida sin aceptar bool y las claves de cada promoción son exactas.
  - `aplicar` no modifica el inventario original y respeta que el YAML manda.
  - `actualizar` reinicia las rachas si las corridas no son seguidas y compara el `working_dir` resuelto contra los stacks declarados.
  - Solo usa stdlib, `entidades.state_dir` y `daemon_common.guardar_json`; no llama a subprocess, Docker ni la red. 106 líneas, dentro del límite de 110. Los tests son literalmente los del plan.
- **Tarea 3 (integración en el watcher):** los cambios coinciden con el plan.
  - Se expone `planned_healthy`, que se retira del informe con `pop` antes de guardarlo.
  - La promoción corre solo si no hay errores de Docker, el estado se guarda solo si cambió, y lo promovido sale de `planned_running`.
  - El `.md` tiene la sección `## Informativo`.
  - La huella ahora incluye `promoted` y `escalated` (con el `isinstance` que pedía el plan). Así, abrir el breaker vuelve a avisar aunque la anomalía ya se hubiera notificado.
- **Tarea 4 (digest):** lo promovido aparece como informativo, con el escape HTML probado en el test.
- **Tarea 5 (cron y documentación):** se quitó `--sin-auto-heal` de `install_xeon.py`, el test se renombró con sus aserciones nuevas y `XEON-DAEMONS.md` documenta la escalada, la auto-promoción y la exclusión de Hefesto.

**Verificaciones:**
- Hay rojo registrado antes de cada tarea y verde después, con los fallos esperados.
- La primera corrida final falló por un E501. Se corrigió en el commit `0a5c31b` y la segunda corrida final pasa entera: 598 tests, que cuadra con 569 de base más 29 nuevos; `ruff` limpio; `cmp` sin salida; `red-team-fuzzer` sin hallazgos altos ni medios; `universal-pattern-detector` sale 0, solo con hallazgos BAJO.

**Seguridad:** no encontré inyección, IDOR, SSRF ni secretos. El `working_dir` y el `service` que vienen de las labels de Docker solo se comparan como rutas y se guardan como datos; para fijar esas labels hace falta acceso a Docker, que ya equivale a root. El fixture viene anonimizado (`@DEV@`, `@HOME@`, sin el nombre de usuario).

**Fuera de alcance:** no hay cambios fuera del plan. El cron real no se reinstaló, como indica el plan: queda como paso posterior al merge con `setup_xeon_daemons.sh`.

Una observación que no bloquea: en `tests/test_muni_ops_snapshot.py:707-708` la intersección `afectados` siempre queda vacía, porque `issues == []` ya se afirmó antes. La protección real la dan las aserciones sobre `inv.servicios` y `cierre`.

VEREDICTO: APROBADO
