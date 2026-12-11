## Plan 2: islas-runner-off

1. **Alta. El test del runbook no puede pasar con el contenido que manda el plan.**
   - Evidencia: el test (plan:433-439) exige que la primera aparición de `sudo -u isla-portal` venga después de `Settings → Actions → Runners`. Pero el paso 1 del runbook (plan:461) obliga a escribir `sudo -u isla-portal … docker compose ls` en la misma línea que `docker compose ls`, antes de cualquier `make`. El paso 3 también usa comandos «como cada isla». Resultado: «fuera de orden: sudo -u isla-portal».
   - Corrección: en los pasos 1 y 3 escribe `sudo --user=isla-portal …` y `sudo --user=isla-control …`, y deja `sudo -u isla-portal` / `sudo -u isla-control` solo en el paso 5. El arquitecto debería acotar el test a la sección del paso 5.

2. **Baja. El runbook promete un diff que `make check` no muestra.** Las tareas que paran el runner y borran sus archivos y credenciales llevan `not ansible_check_mode` (`roles/islas/tasks/isla.yml:570,583,599`), así que en `make check` se saltan. En el paso 3, en vez de prometer ese diff, di que `make check` no los muestra y que se comprueban después del apply (`systemctl --user status`, `ls -A ~/runner`).

3. **Sin contradicción con el anexo.** Las rutas citadas de los tests coinciden con el código (`hefesto-esquema.py:64-68` da «no cumple const» y «is a required property»; `tarea_json`, `V` y `L` existen).

