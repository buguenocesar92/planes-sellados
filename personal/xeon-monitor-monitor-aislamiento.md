# xeon-monitor — monitor-aislamiento (aprobado 2026-11-17, Claude Opus, ronda 1)

- Se eliminó `dockerproxy` (publicaba 127.0.0.1:23750; con CONTAINERS=1 dejaba leer el entorno —secretos— de todos los contenedores a cualquier proceso local).
- `web` (expuesto en Tailscale) ya no monta `/` ni el socket de Docker. Docker (lista blanca: `/containers/json` y `/containers/<id>/stats?stream=false`) y uso de disco los recolecta `smart`, sin red, y los deja en el volumen compartido.
- Verificado: puerto 23750 cerrado, montajes de `web` sin docker.sock ni `/host/root`, métricas vivas OK.
