# Plan healthchecks-20261127 (xeon-monitor)

## Diagnóstico
Los servicios `web` y `smart` de `docker-compose.yml` no tienen `healthcheck` ni `mem_limit` (mem_limit=0; uso real web 41 MiB, smart 15 MiB). `restart: unless-stopped` ya viene del ancla `x-common`. `web` escucha en la IP de Tailscale (`TAILSCALE_BIND_IP`, `PORT` del .env, network_mode host) y expone `GET /healthz` (app/main.py:555, 503 si la foto está congelada); TrustedHostMiddleware admite `TAILSCALE_BIND_IP`. La imagen tiene `python` (sin curl/wget). `smart` (network_mode none) reescribe `/shared/docker.json` cada ~10 s (FAST_INTERVAL_SEC), así que su mtime reciente prueba que el bucle sigue vivo.

## Patrones de diseño (Refactoring Guru)
No aplica: cambio declarativo de configuración.

## Tarea 1
En el servicio `web`, tras la línea `    tmpfs: [/tmp]` y antes de `    depends_on: [smart]`, añade EXACTAMENTE:

```yaml
    mem_limit: 128m
    healthcheck:
      test: ["CMD", "python", "-c", "import os,urllib.request;urllib.request.urlopen('http://%s:%s/healthz' % (os.environ['TAILSCALE_BIND_IP'], os.environ['PORT']), timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
```

En el servicio `smart`, tras su línea `    tmpfs: [/tmp]` (la última del servicio, antes de `volumes:` de nivel superior y su línea en blanco), añade EXACTAMENTE:

```yaml
    mem_limit: 64m
    healthcheck:
      test: ["CMD", "python", "-c", "import os,sys,time;sys.exit(0 if time.time() - os.path.getmtime('/shared/docker.json') < 90 else 1)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
```

No toques nada más. Aceptación: `docker compose config` resuelve ambos.
Verificación: `docker compose -f docker-compose.yml config --format json | python3 -c 'import json,sys;c=json.load(sys.stdin)["services"];assert c["web"]["healthcheck"]["test"][0]=="CMD" and "healthz" in c["web"]["healthcheck"]["test"][2];assert "docker.json" in c["smart"]["healthcheck"]["test"][2];print("OK")'` (si falta `./.env`, crea uno vacío temporal fuera del commit o usa `--env-file /dev/null`; la verificación no debe leer secretos).
Commit: `git commit --only -- docker-compose.yml -m "chore(docker): healthcheck y mem_limit de web y smart"`

## Fuera de alcance
Cambiar código de app/, endpoints, privilegios, recrear contenedores, .env.

PLAN_LISTO
