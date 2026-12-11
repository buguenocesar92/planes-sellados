# Informe de cierre — carril `icore` de hefesto-home-sentinel (core del contrato v2)

Entidad: **Hefesto / personal** · Repo: `hefesto-home-sentinel` · Rama: `feature/icore`
Worktree: `/home/cesar/Dev/worktrees/hhs-icore` · Base: `6a339c7` · Slug: `icore`

## Qué se entregó

El lado core del «Contrato v2» (`docs/contracts/contratos.md`), más la corrección del arquitecto: separar los
puertos no bastaba, porque cualquier contenedor de la red `sentinel` alcanza los dos.

| Tarea | Qué | Commit |
|---|---|---|
| 1 | Fixtures con cámara y zona de nombres distintos; `alerts/update` con `event_id` y `camera`; QoS 1; la frase toma el piso 20 s y nadie lo suelta | `df3128f` |
| 2 | Dos apps ASGI (API interna 8080, PWA 8443) con el mismo núcleo; la cabecera `Tailscale-User-Login` solo vale si el par TCP está en `PWA_TRUSTED_PEER_IPS` | `b9c792e` |
| — | Test de acceso a la PWA que había quedado fuera del commit anterior | `4f852f4` |
| 3 | Un proceso y un bucle sirven 8080 y 8443; la imagen expone y vigila los dos puertos | `ac36f93` |
| 4 | El núcleo se suscribe a `sentinel/agent/status` y «Devolver al Bot» desde la PWA | `e097c1d` |

## Invariantes centrales

- **Dos pilas, un núcleo.** `app.state.pwa` es la PWA; `create_app` devuelve la app interna. Por 8080 la PWA no
  existe (404) y por 8443 la API interna tampoco, con 404 explícito antes del comodín estático. El `lifespan`
  (mantenimiento y MQTT) cuelga solo de la interna: corre una vez.
- **La cabecera sola no abre nada.** Sin sesión válida, la cabecera de Tailscale exige `PWA_TRUST_TAILSCALE_HEADER=true`
  **y** que el par TCP (`request.client.host`, con `proxy_headers=False`) esté en la lista de IP literales. Nunca se
  lee `X-Forwarded-For`, `Forwarded` ni `X-Real-IP`: el cliente los falsea.
- **El piso tiene un solo dueño y una generación monótona.** La cesión al bot es una transición bajo el candado,
  exige titular `owner`, misma cámara y generación vigente; el fin de sesión del agente solo suelta con generación
  vigente y piso del bot.

## Verificación (todo en `verificacion.txt` con el código de salida real)

- Suite completa: **472 tests en verde** (364 previos + 108 del contrato v2), 0 fallos.
- Rojo real antes del código en cada tarea: 7 fallos (tarea 1), 64 (tarea 2), 2 + 1 error (tarea 3), 33 (tarea 4).
- `ruff check`, `ruff format --check` y `mypy` limpios; `uv lock --check` dice que el lock no cambió.
- `red-team-fuzzer`: 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep`: 0 ALTO, 0 MEDIO, 5 BAJO
  (acoplamiento y listas largas de parámetros en constructores que ya existían; el plan declaró que no amerita patrón).
- Sin cambios fuera de `services/core/`; sin tocar `uv.lock`, `pyproject.toml`, `docs/`, `deploy/`, `config/` ni `web/`.

## Revisión del arquitecto

Ronda 1: **CAMBIOS** por compuertas mecánicas (faltaban las verificaciones en verde de las tareas 2–4, los dos
escáneres y el commit de lo ya construido).
Ronda 2 (Gemini): **APROBADO**, provisional: el diff toca `Dockerfile` y `.env.example`, que son zonas sensibles.
Ronda 3 (Claude Opus, `confirmar`): **APROBADO** — el diff completo contra el plan, sin nada que corregir.

## Fuera de alcance (no se tocó)

`deploy/`, `docs/`, `config/`, `web/`, `uv.lock`, `pyproject.toml`, `git push`, PR, merge y despliegue.

## Pendiente para el orquestador

- **Carril de deploy** (otro carril, `feature/ideploy`): publicar `127.0.0.1:8443:8443` y dejar de publicar 8080,
  healthcheck del compose, `tailscale-serve.sh` apuntando a 8443, `PWA_TRUST_TAILSCALE_HEADER` y
  `PWA_TRUSTED_PEER_IPS` en el `environment` del compose (la IP del gateway de la red docker, no la del host) y
  la ACL de Mosquitto para `sentinel/agent/status`.
  Sin eso, en producción la cabecera de Tailscale queda desactivada por defecto y a la PWA solo se entra con el
  enlace firmado; además, el agente no puede publicar su fin de sesión y el piso de audio nunca se libera solo.
- Revisión visual en navegador de la PWA: la PWA cambió de puerto, así que `web/` y sus pruebas de contrato
  deben apuntar a 8443.
