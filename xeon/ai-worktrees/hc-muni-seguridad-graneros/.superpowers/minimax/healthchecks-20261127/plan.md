# Plan healthchecks-20261127 (seguridad-graneros)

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

Test de aceptación (rojo antes, verde después): idem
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
El servicio redis ya tiene `command:`; no tocarlo.
Test de aceptación (rojo antes, verde después): idem
Verificación: `python3 .superpowers/minimax/healthchecks-20261127/chk.py docker-compose.yml redis`
## Tarea 3 — healthcheck del servicio `osrm`
En `docker-compose.yml`, dentro del servicio `osrm` (no en otro), agregar justo después de la línea `restart: unless-stopped` de ese servicio (o el lugar equivalente), con indentación de 4 espacios para la clave:

```yaml
    healthcheck:
      # osrm-routed no trae curl/wget: se usa bash con /dev/tcp (pide /nearest y exige HTTP 200).
      test: ["CMD", "bash", "-c", "exec 3<>/dev/tcp/127.0.0.1/5000 && printf 'GET /nearest/v1/driving/-70.7,-34.07 HTTP/1.0\\r\\n\\r\\n' >&3 && head -1 <&3 | grep -q ' 200 '"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s
```

Test de aceptación (rojo antes, verde después): idem
Verificación: `python3 .superpowers/minimax/healthchecks-20261127/chk.py docker-compose.yml osrm `

## Fuera de alcance
- Cualquier servicio no nombrado, `depends_on`, imágenes, puertos, volúmenes, `mem_limit`, `restart`.
- Otros archivos compose (prod, override, etc.).
- Recrear contenedores (lo hace el arquitecto).

PLAN_LISTO
