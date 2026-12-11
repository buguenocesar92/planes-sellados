Revisé el diff de `monitoring/docker-compose.yml` contra la Tarea 1 del plan. No encontré nada que corregir.

- **Corrección y alcance:** las 9 líneas nuevas son textualmente las del plan. Quedan dentro de `smokeping`, justo después de su `restart: unless-stopped`, con 4 espacios. `uptime-kuma` no cambia y no se tocó ningún otro archivo; el commit `3e48896` solo modifica `monitoring/docker-compose.yml`.
- **`mem_limit`:** el plan lo pone en "Fuera de alcance", pero la Tarea 1 pide `mem_limit: 256m` de forma explícita. Que sea la tarea quien decida no es una desviación. Vale la pena dejar de redactar así los planes siguientes.
- **Verificación:** `verificacion.txt` registra:
  - el rojo (sin healthcheck, `exit=1`) y luego el verde con el comando del plan (`exit=0`);
  - la aceptación (`mem_limit=256m`, uptime-kuma intacto);
  - `docker compose config` correcto, `pytest` y `ruff` en verde;
  - los dos escáneres sin hallazgos.

  Todo coincide con el diff. El chequeo `healthy` se corrió contra la copia de `/home/cesar/Dev/muni/network_discovery` y no contra este worktree. Es dato informativo: recrear los contenedores le toca al arquitecto, no a MiniMax.
- **Seguridad:** el healthcheck consulta `localhost` dentro del propio contenedor. No agrega puertos ni binds, no hay secretos y no tiene superficie de SSRF ni de inyección.

VEREDICTO: APROBADO
