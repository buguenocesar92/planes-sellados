**Objeción 1 — Estado del código no coincide con la base declarada (afecta Tareas 1, 2 y 3).**  
El plan parte de `5ed14f1` con el código original, pero el contexto entregado ya muestra las correcciones aplicadas:
- `src/patron_oportuno/mcp_servidor.py:42-72` ya firma `revisar_cambio(archivo: Texto = None, sombra: Booleano = False)` (Tarea 1).
- `README.md:103-135` ya incluye la línea de `argumento_invalido` (Tarea 1).
- `tests/test_presupuesto.py:26-56` ya tiene `(60, 30, (28, 30))`, `test_aviso_cpu` y los demás tests nuevos (Tarea 2).
- `.github/workflows/ci.yml:6-37` ya contiene `GIT_AUTHOR_*`/`GIT_COMMITTER_*` y no contiene `git config --global` (Tarea 3).

Por tanto, las tareas de modificación no son ejecutables: el rojo esperado no se producirá, los commits quedarán vacíos y no se puede cumplir “test rojo → mínimo → verde → commit”.  
Corrección exacta: rebobinar los archivos a su estado en `5ed14f1` antes de ejecutar el plan, o actualizar las Tareas 1-3 para que sean de verificación/no-op en lugar de modificación.

**Objeción 2 — Comandos de verificación inejecutables por entidad HTML (Tarea 3 y Tarea final).**  
Los comandos contienen `&amp;&amp;` literal en lugar de `&&`; el shell no lo interpretará como operador y el comando fallará.  
Corrección exacta: en la Tarea 3, sustituir `.venv/bin/pytest -q tests/test_ci.py &amp;&amp; GIT_CONFIG_GLOBAL=...` por `.venv/bin/pytest -q tests/test_ci.py && GIT_CONFIG_GLOBAL=...`; en la Tarea final, sustituir `--python .venv -e ".[dev,mcp]" &amp;&amp; .venv/bin/pytest -q` por `--python .venv -e ".[dev,mcp]" && .venv/bin/pytest -q`.

Sugerencias:
- En la Tarea 3, la regresión podría incluir `GIT_CONFIG_NOSYSTEM=1` para igualar el aislamiento de `tests/ayudas.py:ENV_GIT_TEST`.
- En la Tarea 1, el test de CI que prohíbe `"--global"` en todo el YAML es frágil si en el futuro aparece un `--global` legítimo; sería más robusto verificar específicamente `git config --global`.

CRITICA: OBJECIONES
