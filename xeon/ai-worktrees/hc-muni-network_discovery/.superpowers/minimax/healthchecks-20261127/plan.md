# Plan healthchecks-20261127 (network_discovery)

## Diagnóstico
Los contenedores listados abajo corren sin `healthcheck` (docker ps no muestra estado de salud; `depends_on` y
Uptime Kuma no pueden saber si están sanos). `restart: unless-stopped` y `mem_limit` ya están en
`docker-compose.yml` y son adecuados (uso medido << límite): NO se tocan. Solo se agrega el bloque `healthcheck:`
(y lo que se indique) dentro del servicio. Los healthchecks fueron probados dentro de los contenedores reales.
No se toca ningún `depends_on` ni otros servicios.

## Patrones de diseño (Refactoring Guru)
No aplica patrón de código: cambio declarativo de configuración (Health Check de contenedor, sin clases).

## Tarea 1 — healthcheck y mem_limit del servicio `smokeping`
En `monitoring/docker-compose.yml`, dentro del servicio `smokeping` (no en uptime-kuma), agregar tras `restart: unless-stopped` del propio smokeping (4 espacios):

```yaml
    mem_limit: 256m
    mem_reservation: 64m
    healthcheck:
      # Nginx de la imagen responde 302 en "/": -f falla con >=400.
      test: ["CMD", "curl", "-fsS", "-o", "/dev/null", "http://localhost/"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
```
Test de aceptación: smokeping tiene `healthcheck.test` y `mem_limit == "256m"`; uptime-kuma no cambia.
Verificación: `python3 .superpowers/minimax/healthchecks-20261127/chk.py monitoring/docker-compose.yml smokeping`

## Fuera de alcance
- Cualquier servicio no nombrado, `depends_on`, imágenes, puertos, volúmenes, `mem_limit`, `restart`.
- Otros archivos compose (prod, override, etc.).
- Recrear contenedores (lo hace el arquitecto).

PLAN_LISTO
