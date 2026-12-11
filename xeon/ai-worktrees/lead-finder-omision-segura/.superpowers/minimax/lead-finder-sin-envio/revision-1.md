Sigue corriendo el subagente que revisa los tres runbooks. Mientras tanto ya tengo cuatro observaciones sobre tests de Caddy y compose; las entrego cuando llegue su resultado.

Esta es la revisión de la ronda 1 de `lead-finder-sin-envio`, comparando el diff y los tests con el plan sellado.

**Lo que cumple el plan:**
- **Tareas 2 y 3:** `dnc.run_sweep` y la tarea `app.dnc.sweep` existen, en la cola `low` y cada 900 s. `lift` ya no toca listmonk y la auditoría no guarda la clave `listmonk`. El backend de envío está borrado. `test_no_sending.py` y `test_dnc_sweep_task.py` coinciden con el plan.
- **Tarea 4:** el frontend ya no tiene campañas. Las etiquetas se movieron a `labels.ts`.
- **Tarea 5:**
  - `db-init` usa la misma imagen de Postgres que el compose de producción.
  - Los workflows cambian solo en las 5 líneas autorizadas.
  - Caddy responde 410 desde un `handle`, y siguen el enmascarado de UUID y el blanqueo de las claves `LISTMONK_*`.
- **`verificacion.txt`:** tiene un rojo real antes de cada verde. Al final da código 0 en todo, sin hallazgos altos en los escáneres y sin bloques abiertos.
- **Datos:** no hay migración nueva ni ningún `DROP`.
- **Clave HMAC de `scripts/demo.py`:** es desechable y solo sirve a una base SQLite temporal, así que no es un secreto filtrado.
- **Umbrales del frontend:** bajar `layoutOverflow` y `targetSize` es consecuencia forzada de las vistas borradas y el commit lo declara. Lo acepto.

**CAMBIOS**

1. **`tests/test_caddy.py:1182-1192` (`test_live_proxy_errors_do_not_dump_secrets`):** quedó reescrito para pedir un enlace viejo con 410, y eso no está entre las ediciones enumeradas. Una respuesta 410 no pasa por el `log default` de Caddy, que es donde salen los errores del proxy con la petición entera. Ya no hay ninguna prueba en vivo de que un error real del proxy no vuelque el secreto de la query ni las cabeceras. Es una pérdida de cobertura de seguridad.
   - **Corrección:** que el test vuelva a provocar un 502 real contra el backend.
     - Crear una instancia propia con `_start_caddy(tmp_path, "err", "10.97.0.0/24", "")`.
     - Cerrar `inst.backend` antes de la petición.
     - Llamar a `_secret_request(inst, "/api/x", secret)` y afirmar que el estado es 502, que `secret` no aparece en `inst.logs()` y que `lf_session=` tampoco.
     - Al final, `subprocess.run(["docker","rm","-f",inst.name])`.
   - La comprobación del 410 sin secretos puede quedar como un caso aparte, sin reemplazar a este.

2. **`tests/test_caddy.py:272` y `:359`:** hay dos tests renombrados (`test_spa_routes_are_not_swallowed_by_the_old_link_rules` y `test_compression_only_for_static_files_never_api`). La regla 4 prohíbe renombrar tests, y el único renombre permitido es `test_db_init_respects_db_init_roles_flag`.
   - **Corrección:** devolverles sus nombres originales, `test_spa_routes_are_not_swallowed_by_listmonk_rules` y `test_compression_only_for_static_files_never_api_or_listmonk`. Los cuerpos quedan como están.

3. **`tests/test_compose_prod.py:170`:** la comprobación de versión fijada se aflojó para todos los Dockerfiles: pasó de exigir `X.Y.Z` a aceptar `(\.\d+)?`. Ese cambio no está en el plan y relaja también `Dockerfile.backend`.
   - **Corrección:** restaurar `re.match(r"v?\d+\.\d+\.\d+", tag)` para todos, con una sola excepción: aceptar `deploy/db-init/Dockerfile` solo si su `FROM` es exactamente `PROD["services"]["postgres"]["image"]`.

4. **`docs/deployment-coolify.md:215-231` y `docs/deployment.md:220-236`:** la sección «Al actualizar a esta versión (sin envío)» no trae los 10 pasos de la Tarea 6, que el plan exige en los tres documentos de despliegue.
   - En los dos faltan los pasos 2 (orden con el carril hermano: 0014 y 0015 primero), 4 (limpieza opcional con `OUTREACH_REMOTE_CLEANUP_DAYS=1`), 8 (reversión manual) y 9 (borrar `LISTMONK_*` y `OUTREACH_*` queda como decisión de César).
   - El paso 3 no nombra los estados `running`, `paused`, `start_unknown` ni las campañas programadas.
   - Lo más grave: en `deployment-coolify.md` falta el paso 6, que pide comprobar a mano que los contenedores `listmonk` y `listmonk-init` quedaron detenidos y eliminados. Coolify no usa `--remove-orphans`, así que listmonk seguiría corriendo.
   - **Corrección:** copiar los pasos 1-10 de `docs/deployment-contabo.md:301-366`, adaptando los comandos a cada plataforma. El paso 6 de Coolify debe decir explícitamente que esos dos contenedores se detienen y se eliminan desde la interfaz de Coolify.

5. **`docs/deployment-contabo.md:323`:** el paso 6 solo menciona `--remove-orphans` para Contabo.
   - **Corrección:** agregar la frase del plan: «En Coolify comprobar a mano que los contenedores `listmonk` y `listmonk-init` quedaron detenidos y eliminados», junto con la nota sobre los mensajes viejos `app.outreach.*` en la cola.

6. **`frontend/Caddyfile:86`:** el comentario quedó truncado («…a lo que viene del backend y.»).
   - **Corrección:** `# El proxy de Caddy añade \`Via: 1.1 Caddy\` a lo que viene del backend.`

Fuera del alcance de este carril: `docs/architecture.md:155` y `:362` todavía describen `email_suppressions` como SHA-256 plano, lo que contradice la migración a HMAC. Es un problema que ya existía y lo dejo como aviso, no como cambio exigido.

VEREDICTO: CAMBIOS
