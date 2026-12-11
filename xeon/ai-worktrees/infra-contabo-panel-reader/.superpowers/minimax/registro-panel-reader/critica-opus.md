## 3. registro-panel-reader (plan + anexo)

1. **Alta: contradice al carril registro-tls.** El Diagnóstico 2 y los puntos 2 a 4 del pedido a dev-64 meten `portal_panel_reader` por el socket (`local hefesto_registry portal_panel_reader scram-sha-256`) y mantienen `host all all all scram-sha-256`. El anexo de registro-tls rechaza a ese rol en `local` y lo obliga a `hostssl` por la red `pgtls`. dev-64 recibiría dos contratos incompatibles.
   **Corrección:** reemplazar los puntos 2 a 4 por una referencia al pg_hba final de registro-tls. El test de `20_arranque` debe conectar con `verify-full`. Borrar "pgproxy no tiene TLS a propósito" (plan 383-385).

2. **Alta: un test choca con registro-tls.** La línea 156 exige que el portal no tenga `secretos_archivos`, y registro-tls (Tarea 4) agrega `secretos_archivos.app.registro_ca` en `islas/portal.yml`. El carril que se mergee segundo queda en rojo.
   **Corrección:** comprobar en cambio que `pg_portal_panel_reader` no aparece entre las variables de `secretos_archivos` ni en `env`, y corregir la frase "solo lo usa calify" del Diagnóstico 4.

3. **Media: `validar_real` también se rompe con registro-tls.** Usa `secretos-prueba.json` con las islas reales, así que sufre la misma regresión que el hallazgo 2.2 si registro-tls entra primero.
   **Corrección:** basar el carril en la rama ya integrada, o actualizar el fixture con los `REGISTRO_TLS_*` de prueba descritos en 2.2.

4. **Media: el orden del anexo omite los pasos que hacen efectivo el secreto.** Después de `make apply`, el rol sigue NOLOGIN hasta que corra el `init` de control, y el portal no lee el `.env` nuevo hasta recrearse.
   **Corrección:** el runbook y su test de orden deben exigir: apply → `docker compose up -d` de control (init fija la clave) → recrear app, worker y scheduler del portal.

5. **Media: la documentación empuja a crear el secreto antes de tiempo.** Sumar `pg_portal_panel_reader` al `make isla-secretos COMPARTIDO=…` masivo de `docs/islas-hefesto-ejemplo.yml:10`, y el AVISO de validar con el comando listo para copiar, llevan a César a crearlo antes de la migración 0022, contra el orden del anexo.
   **Corrección:** dejarlo fuera del comando masivo y agregar al AVISO "solo después de aplicar la migración 0022".

6. **Baja: el test de orden del runbook puede pasar sin probar el orden.**
   **Corrección:** limitar los grep a la sección del runbook con un rango de `sed`, exigir que cada número de línea exista y sea único, y recién entonces comparar.

7. **Baja: la regla 2 solo compara con `pg_portal_reader`.**
   **Corrección:** rechazar también que repita la clave de `pg_n8n_writer` o de cualquier otro compartido de la isla.

