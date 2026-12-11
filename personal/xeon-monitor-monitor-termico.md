# xeon-monitor — monitor térmico del Xeon (2026-11-17)

Dashboard web móvil, en vivo cada 2 s, del estado térmico y de rendimiento del Xeon E5-2699 v3.
Acceso **solo por Tailscale**: `http://100.88.136.51:8095/`.

## Qué se entregó

| Archivo | Rol |
|---------|-----|
| `app/collect.py` | Funciones puras: coretemp por paquete, resumen SMART, CPU/RAM de Docker, tasas de red |
| `app/alerts.py` | Cooldown por nivel, mensaje de alerta y envío a Telegram (host fijo, token fuera de logs) |
| `app/main.py` | FastAPI: `/`, `/api/metrics`, `/api/stream` (SSE), `/api/test-alert` |
| `app/smart.py` | Servicio SMART sin red, escritura atómica de `/shared/smart.json` |
| `app/templates/dashboard.html` | Dashboard de un archivo, sin recursos externos, claro/oscuro, accesible |
| `Dockerfile`, `docker-compose.yml`, `.env.example`, `scripts/generar-env.sh`, `README.md` | Despliegue |

## Estado

- Tres servicios `running` (`web`, `smart`, `dockerproxy`) con `restart: unless-stopped`.
- Puerto 8095 escuchando **solo** en `100.88.136.51`; en loopback responde `000`.
- 20 tests verdes; `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`: 0 altos, 0 medios.
- Evidencia completa en `.superpowers/minimax/monitor-termico/verificacion.txt` y `reporte.md` en el repo.

## Ronda de corrección (revisión 1)

Dos hallazgos de la revisión, ambos resueltos con test antes que código:

1. La hora de la última alerta se publicaba con el reloj monotónico del cooldown (el panel la pintaba
   como 1970). Ahora `alerts.last_sent_ts` es el epoch real del envío y `AlertState.last_sent_monotonic`
   deja claro que su reloj es el del cooldown.
2. El estado de cada núcleo se comunicaba solo con color. Ahora cada celda de la grilla muestra su
   estado en texto (`OK` / `ALTA` / `CRÍTICA`) en una línea propia.

Commits `03ae3d4` y `05409a6`; stack redeployado y verificado (métricas reales, `403` sin cabecera,
0 secretos en logs). Comprobación en navegador real: cada celda muestra `86° Core 0 CRÍTICA` /
`52° Core 9 OK` y la hora del último envío sale como hora real. Capturas en
`movil-claro-estado.png`, `movil-oscuro-estado.png` y `escritorio-claro-estado.png` del repo.

## Arquitectura de seguridad

`web` (usuario 65534, sin capacidades, solo lectura) nunca ve `/var/run/docker.sock`: el socket vive
solo en `dockerproxy`, publicado en `127.0.0.1:23750` con `POST=0`. SMART corre en un servicio aparte
sin red con `CAP_SYS_ADMIN`/`CAP_SYS_RAWIO` y escribe en un volumen que `web` monta en solo lectura.
`TrustedHostMiddleware` bloquea hosts ajenos (defensa DNS-rebinding) y la alerta de prueba exige
`X-Requested-With: xeon-monitor` con 30 s de intervalo.

## Desviaciones del plan (documentadas en el repo)

1. Subred fija `10.255.0.0/24` para la red del proyecto: el host tiene agotadas las subredes por
   defecto de Docker y `docker compose up` fallaba. No hizo falta quitar `/sys:/sys:ro`.
2. `parse_smart` prefiere los atributos ATA 231/233 sobre 177, como exige el test del propio plan.
3. El semáforo visual usa 75/85 °C y los umbrales de alerta a Telegram 78/85 °C.

## Pendiente para el arquitecto

- La **alerta de prueba real a Telegram no se envió** (queda para el cierre de la revisión).
- Revisar el **swap al 100 %** (8,0 GB de 8,0 GB) del host y la partición `/` al 83 %.
