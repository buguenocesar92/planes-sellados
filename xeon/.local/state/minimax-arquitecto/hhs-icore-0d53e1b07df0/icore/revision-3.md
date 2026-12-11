Aprobado. Revisé el diff completo desde `6a339c7` contra el plan sellado y no encontré nada que corregir. La revisión anterior no dejó ítems pendientes, así que no hay nada marcado como [REPETIDO].

**Alcance y reglas**
- Los cinco commits, uno por tarea más uno que agrega un test olvidado, solo tocan `services/core/`. Están en español y sin `Co-Authored-By`.
- No cambian `uv.lock`, `pyproject.toml`, `deploy/`, `docs/`, `config/` ni `web/`.
- Ojo: `archivos.txt` lista todo el repo, pero el diff real solo contiene `services/core`.

**Tarea 1: fixtures, `alerts/update` y TTL de frases**
- El tiempo que el dueño retiene el piso al decir una frase (TTL) baja a 20 s en `config.py` y en `.env.example`.
- `hablar()` ya no suelta el piso si voice falla: vence solo.
- `alerts/update` lleva las cinco claves (`event_id` y `camera` incluidas) en `actions.py` y en `alerts.py`.
- El renombrado de cámaras a `entrada`/`trasera` está bien hecho: las zonas siguen siendo `porton`, `antejardin` y `patio`, y `200.1-patio` volvió a la zona `["patio"]`.
- Las seis comparaciones exactas ahora usan `actualizacion()`. Los únicos asserts que cambiaron de valor son los dos que el contrato v2 exige (`expires_at` y `["owner"]`); ninguno se relajó.

**Tarea 2: dos apps y quién entra a la PWA**
- La lista `pwa_trusted_peer_ips` solo admite IP literales y se normaliza.
- `_par_de_confianza` usa solo `request.client.host` y nunca lee `X-Forwarded-For`, `Forwarded` ni `X-Real-IP`.
- Sin sesión y sin par de confianza, la respuesta es 401 aunque venga la cabecera de Tailscale.
- Hay dos `AppEndurecida` y el lifespan cuelga solo de la interna.
- En 8443, `/api` y `/api/{resto:path}` responden 404 explícito antes del comodín estático, y `/ready` no se registra ahí.
- `Permissions-Policy` coincide con el contrato.
- Los ajustes de `conftest.py` (`DosPuertos`, los fixtures de cliente y trust=true con `127.0.0.1` solo en tests) son los que pidió el plan.

**Tarea 3: dos listeners e imagen**
- `main.py` coincide con el plan: `proxy_headers=False`, `server_header=False`, `workers=1`, y si cae un servidor se cierra el otro.
- El `Dockerfile` expone 8080 y 8443, y el healthcheck vigila `8080/ready` y `8443/health`.
- `test_packaging.py` se reescribió tal como indicaba el plan.

**Tarea 4: fin de sesión del agente y «Devolver al Bot»**
- `fin_del_agente` valida el estado, una generación entera que no sea booleana y la cámara, y no registra el contenido del mensaje.
- `ceder_al_bot` hace una sola transición bajo el candado, después de aplicar el vencimiento.
- `_arrancar_agente` se extrajo sin cambiar lo que hace `_bot()`.
- El handback exige identidad y CSRF, rechaza campos extra y cámaras no declaradas.

**Tests y verificación**
- Los cuatro `test_v2_*.py` coinciden línea por línea con el plan.
- Según `verificacion.txt`, hubo rojo real en cada tarea (7, 64 y 33 fallos en las tareas 1, 2 y 4) y luego verde con 372 y 472 tests pasados.
- La corrida final da `uv lock --check` ok, 472 tests pasados, ruff y mypy limpios, y los dos escáneres con 0 hallazgos ALTO y 0 MEDIO. Los cinco BAJO son olores de acoplamiento en código que ya existía.
- Esas cifras coinciden con el diff y con lo que el plan esperaba.

**Seguridad**
- No hay IDOR: el handback exige ser el dueño, con la misma cámara y la generación vigente.
- No hay SSRF ni inyección nuevas, ni secretos en el código.
- La falsificación de la cabecera desde otro contenedor queda cerrada por la lista de pares.

**Pendiente, fuera de este plan:** la parte de `deploy/` (publicar `127.0.0.1:8443`, las variables `PWA_TRUST_*` en el compose y la ACL de Mosquitto para `sentinel/agent/status`). Sin eso, en producción la cabecera de Tailscale queda desactivada por defecto y a la PWA solo se entra con el enlace firmado.

VEREDICTO: APROBADO
