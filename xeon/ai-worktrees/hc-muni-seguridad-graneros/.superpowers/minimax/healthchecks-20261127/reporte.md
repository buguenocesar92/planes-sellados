# Reporte healthchecks-20261127

Rama: feature/healthchecks-20261127 (commits locales, sin push ni merge).

| Tarea | Servicio | Commit |
|---|---|---|
| 1 | db | 5ddd9ef8 |
| 2 | redis | 2f7ee538 |
| 3 | osrm | 9aed19b6 |

- Rojo previo: `chk.py` falla para db, redis y osrm ("sin healthcheck").
- Verde: `chk.py` OK para los tres; `yaml.safe_load` del compose válido.
- Solo se tocó `docker-compose.yml` (bloques `healthcheck:` añadidos, nada más).
- No verificado aquí: el comando de osrm (bash /dev/tcp) no se ejecutó contra un contenedor vivo en este entorno; el plan dice que se probó en los contenedores reales. Los contenedores no se recrearon (lo hace el arquitecto).
