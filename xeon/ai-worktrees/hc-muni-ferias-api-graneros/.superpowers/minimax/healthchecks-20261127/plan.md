# Plan healthchecks-20261127 (ferias-api-graneros)

## Diagnóstico
Los contenedores listados abajo corren sin `healthcheck` (docker ps no muestra estado de salud; `depends_on` y
Uptime Kuma no pueden saber si están sanos). `restart: unless-stopped` y `mem_limit` ya están en
`docker-compose.yml` y son adecuados (uso medido << límite): NO se tocan. Solo se agrega el bloque `healthcheck:`
(y lo que se indique) dentro del servicio. Los healthchecks fueron probados dentro de los contenedores reales.
No se toca ningún `depends_on` ni otros servicios.

## Patrones de diseño (Refactoring Guru)
No aplica patrón de código: cambio declarativo de configuración (Health Check de contenedor, sin clases).

## Tarea 1 — healthcheck del servicio `db`
En `docker-compose.yml`, dentro del servicio `db` (no en otro), agregar justo después de la línea `restart: unless-stopped` de ese servicio (o el lugar equivalente), con indentación de 4 espacios para la clave:

```yaml
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 6
      start_period: 30s
```

Test de aceptación (rojo antes, verde después): el servicio `db` tiene `healthcheck.test` que empieza con `healthcheck.sh`.
Verificación: `python3 .superpowers/minimax/healthchecks-20261127/chk.py docker-compose.yml db `
## Tarea 2 — healthcheck del servicio `redis`
En `docker-compose.yml`, dentro del servicio `redis` (no en otro), agregar justo después de la línea `restart: unless-stopped` de ese servicio (o el lugar equivalente), con indentación de 4 espacios para la clave:

```yaml
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 5s
```

Test de aceptación (rojo antes, verde después): el servicio `redis` tiene `healthcheck.test == [CMD, redis-cli, ping]`.
Verificación: `python3 .superpowers/minimax/healthchecks-20261127/chk.py docker-compose.yml redis`

## Fuera de alcance
- Cualquier servicio no nombrado, `depends_on`, imágenes, puertos, volúmenes, `mem_limit`, `restart`.
- Otros archivos compose (prod, override, etc.).
- Recrear contenedores (lo hace el arquitecto).

PLAN_LISTO
