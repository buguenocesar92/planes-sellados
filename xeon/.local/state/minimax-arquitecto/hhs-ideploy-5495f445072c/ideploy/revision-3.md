Revisé el diff completo desde `6a339c7` contra el plan sellado y contra la revisión 2. La revisión 2 aprobó sin dejar ítems abiertos, así que en esta ronda no hay nada marcado como [REPETIDO]. No encontré problemas.

**Alcance y commits**
- Hay 3 commits, uno por tarea, con los mensajes exactos del plan y sin atribución a IA.
- El diff solo toca `deploy/` y `config/`. No cambian `services/`, `web/`, `docs/`, `README.md`, `pyproject.toml` ni `uv.lock`.

**Tarea 1** (`deploy/docker-compose.yml`, `deploy/.env.example`, `deploy/tests/test_compose.py`, `deploy/tests/test_v2_entorno.py`)
- Los cambios coinciden línea por línea con los parches del plan.
- Ya no aparece ningún nombre v1: `LIVE_LINK_SECRET`, `DATA_DIR`, `AGENT_URL`, `GO2RTC_RTSP_URL` ni `agent_data`.
- core publica solo `127.0.0.1:8443:8443` y su healthcheck sigue en `8080`.
- Por defecto, `PWA_TRUST_TAILSCALE_HEADER` vale `false`, y `PWA_TRUSTED_PEER_IPS` y `PWA_ALLOWED_LOGINS` quedan vacías.
- La red usa la subred fija `10.213.87.0/24` con gateway `10.213.87.1`, documentado en el compose y en `deploy/.env.example`.
- Los tests nuevos leen los `config.py` con `ast` y comprueban la interpolación real con `docker compose config`. Prueban el comportamiento, no son tests vacíos.
- En `test_compose.py` solo cambian los tres valores que el plan autoriza.

**Tarea 2** (`deploy/tailscale-serve.sh`, `config/mosquitto/acl`, `deploy/tests/test_tailscale_serve.py`, `deploy/tests/test_mosquitto.py`)
- El guion apunta solo a `http://127.0.0.1:8443`, y el test ahora prohíbe también el `8080`.
- La ACL agrega solo `topic write sentinel/agent/status` para agent. `PUBLISHERS` y `READERS` lo cubren.

**Tarea 3** (`deploy/docker-compose.smoke.yml`, `deploy/smoke.sh`, `deploy/tests/test_v2_smoke.py`)
- Los tres archivos son idénticos al plan, y `deploy/smoke.sh` tiene permisos de ejecución (modo `100755`).
- El humo queda aislado en el proyecto `hhs-smoke` con la subred `10.213.88.0/24`.
- Docker corre con `env -i`, el `.env` efímero se crea con `umask 077`, y un `trap` hace `down -v` siempre al salir.

**Verificaciones según `verificacion.txt`** (salida producida por MiniMax, contrastada con el diff)
- Hay rojo registrado en cada tarea, con fallos coherentes con lo que faltaba en ese momento.
- Los verdes cuentan 155, 157 y 170 puntos de test, que son los totales esperados del plan. pytest no imprime la línea «N passed», pero eso pasa igual en las corridas rojas, así que es del registro y no levanta sospecha.
- `ruff`, `mypy` y `shellcheck` salen limpios, y `docker compose config -q` sale 0.
- `red-team-fuzzer` y `universal-pattern-detector` reportan 0 hallazgos.
- `deploy/smoke.sh --sin-pwa` corrió dos veces y llegó a `== SMOKE OK` con limpieza completa. La comprobación posterior no encontró contenedores ni red del humo, y `git status` quedó limpio.

**Seguridad**
- No hay credenciales reales: solo `changeme` en los ejemplos y valores aleatorios de una sola corrida en el humo.
- No encontré inyección: los argumentos van entre comillas y el puerto del humo se valida como numérico.
- No hay SSRF ni IDOR que aplique a estos cambios. La falsificación de la cabecera `Tailscale-User-Login` queda mitigada por diseño, porque core no confía en ningún par mientras `PWA_TRUSTED_PEER_IPS` esté vacía.

Queda pendiente, por plan: la versión completa de `deploy/smoke.sh`, sin `--sin-pwa`, se corre después de integrar el carril de core. Hoy se espera que falle en «GET /pwa/state respondió 000».

VEREDICTO: APROBADO
