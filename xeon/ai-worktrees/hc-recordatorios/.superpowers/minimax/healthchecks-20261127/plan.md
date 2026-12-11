# Plan healthchecks-20261127 (recordatorios)

## Diagnóstico
Los servicios `db` (MariaDB) y `redis` de `docker-compose.yml` no declaran `healthcheck` (docker inspect: Healthcheck nil), así que `docker ps` no distingue arrancado de listo. Ambos ya tienen `restart: unless-stopped` y `mem_limit` (db 1g, redis 256m; uso real 28-36 MiB y 5-9 MiB; no se bajan: InnoDB y el fork de RDB necesitan holgura). Verificado en el contenedor vivo: `healthcheck.sh --connect --innodb_initialized` sale 0 (existe /var/lib/mysql/.my-healthcheck.cnf) y `redis-cli ping` devuelve PONG (sin contraseña; el servicio arranca con `redis-server` pelado).

## Patrones de diseño (Refactoring Guru)
No aplica: cambio declarativo de configuración, sin código.

## Tarea 1
En `docker-compose.yml` añade, dentro del servicio `db`, justo antes de su clave `networks:`, EXACTAMENTE:

```yaml
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 60s
```

y dentro del servicio `redis`, justo antes de su clave `networks:`, EXACTAMENTE:

```yaml
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
```

No toques ningún otro servicio ni comentario. Aceptación (test): `docker compose config` resuelve ambos healthchecks con esos `test`.
Verificación: `docker compose -f docker-compose.yml config --format json | python3 -c 'import json,sys;c=json.load(sys.stdin)["services"];assert c["db"]["healthcheck"]["test"]==["CMD","healthcheck.sh","--connect","--innodb_initialized"];assert c["redis"]["healthcheck"]["test"]==["CMD","redis-cli","ping"];print("OK")'`
Commit: `git commit --only -- docker-compose.yml -m "chore(docker): healthcheck de mariadb y redis para distinguir arrancado de listo"`

## Fuera de alcance
Cambiar límites de memoria, imágenes, puertos, el servicio app/worker, recrear contenedores, tocar .env o secretos.

PLAN_LISTO
