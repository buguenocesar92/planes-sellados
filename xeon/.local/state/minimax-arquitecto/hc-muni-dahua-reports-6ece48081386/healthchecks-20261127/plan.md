# Plan healthchecks-20261127 (dahua-reports)

## Diagnóstico
Los contenedores listados abajo corren sin `healthcheck` (docker ps no muestra estado de salud; `depends_on` y
Uptime Kuma no pueden saber si están sanos). `restart: unless-stopped` y `mem_limit` ya están en
`docker-compose.yml` y son adecuados (uso medido << límite): NO se tocan. Solo se agrega el bloque `healthcheck:`
(y lo que se indique) dentro del servicio. Los healthchecks fueron probados dentro de los contenedores reales.
No se toca ningún `depends_on` ni otros servicios.

## Patrones de diseño (Refactoring Guru)
No aplica patrón de código: cambio declarativo de configuración (Health Check de contenedor, sin clases).

## Tarea 1 — healthcheck del servicio `dahua-reports`
En `deploy/docker-compose.yml`, dentro del servicio `dahua-reports`, agregar tras `restart: unless-stopped` (4 espacios de indentación):

```yaml
    healthcheck:
      # La imagen no trae curl/wget: se usa python3 y se exige HTTP 200 en /health.
      test: ["CMD", "python3", "-c", "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://localhost:8100/health', timeout=4).status==200 else 1)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s
```
Test de aceptación: el servicio tiene `healthcheck.test` no vacío.
Verificación: `python3 .superpowers/minimax/healthchecks-20261127/chk.py deploy/docker-compose.yml dahua-reports`

## Fuera de alcance
- Cualquier servicio no nombrado, `depends_on`, imágenes, puertos, volúmenes, `mem_limit`, `restart`.
- Otros archivos compose (prod, override, etc.).
- Recrear contenedores (lo hace el arquitecto).

PLAN_LISTO
