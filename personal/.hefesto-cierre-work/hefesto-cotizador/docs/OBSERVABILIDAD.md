# Observabilidad operativa

Este scaffold incorpora una capa pequeña de observabilidad sin agregar tablas,
outbox ni workflows. Está pensada para que el backend siga detrás de VPN/Tailscale
o Cloudflare Tunnel.

## Endpoints

| Endpoint | Acceso | Uso |
| --- | --- | --- |
| `GET /api/health/live` | Público, sin datos internos | Liveness: confirma que el proceso HTTP responde. No consulta la base de datos. |
| `GET /api/health/ready` | VPN/Tunnel + token `read:ssg` | Readiness: API, frontera de red, último build, base de datos y caché opcional. Devuelve `503` si un check obligatorio falla. |
| `GET /api/observability/metrics` | VPN/Tunnel + token `read:ssg` | Métricas Prometheus básicas del proceso y de las peticiones. |

Los endpoints protegidos usan el mismo `EnsureVpnOrTunnelAccess` que la API
headless. El token se crea, rota y revoca con el comando existente:

```bash
php artisan hefesto:api-token create observability --scopes=read:ssg --json
```

Ejemplo de comprobación desde la red privada:

```bash
curl -fsS https://backend.internal/api/health/live
curl -fsS -H "Authorization: Bearer $HEFESTO_OBSERVABILITY_TOKEN" \
  https://backend.internal/api/health/ready
curl -fsS -H "Authorization: Bearer $HEFESTO_OBSERVABILITY_TOKEN" \
  https://backend.internal/api/observability/metrics
```

## IDs y logs estructurados

Las rutas de API, sitio público y onboarding agregan o preservan:

- `X-Request-ID`: identificador único de la petición.
- `X-Correlation-ID`: identificador que puede viajar entre Astro, Cloudflare
  Tunnel, API y servicios internos.

Los valores entrantes solo se aceptan si contienen entre 8 y 128 caracteres
alfanuméricos, punto, guion o guion bajo. Si no son válidos se genera un UUID
nuevo; nunca se refleja texto arbitrario en la respuesta.

El canal de logs por defecto es JSON hacia `stderr`. Los eventos relevantes son:

- `http.request.completed` para peticiones lentas, cuando
  `OBSERVABILITY_LOG_REQUESTS=true`, o para respuestas `5xx`.
- `http.request.exception` para excepciones no controladas.
- `observability.readiness.failed` para readiness degradado.

El contexto de cada evento incluye `request_id`, `correlation_id`, método, ruta,
estado y duración. No se escriben tokens, cookies ni cabeceras de autenticación.

## Variables de operación

```dotenv
# Logs JSON en stderr (el default de `stack` ya usa `structured`)
LOG_CHANNEL=stack
LOG_STACK=structured
LOG_LEVEL=info
OBSERVABILITY_LOG_REQUESTS=false
OBSERVABILITY_SLOW_REQUEST_MS=1000

# Checks de readiness
OBSERVABILITY_HEALTH_DATABASE=true
OBSERVABILITY_HEALTH_CACHE=false
OBSERVABILITY_HEALTH_EXPOSE_DETAILS=false

# Metadatos inyectados por el sistema de build/deploy, nunca secretos
OBSERVABILITY_BUILD_SHA=unknown
OBSERVABILITY_BUILD_STATUS=unknown
OBSERVABILITY_BUILD_DEPLOYED_AT=
```

`OBSERVABILITY_HEALTH_EXPOSE_DETAILS` debe permanecer en `false` en Internet.
Los detalles (`database_unavailable`, `last_build_failed`, etc.) son útiles para
un monitor interno, pero no deben convertirse en una fuente pública de
fingerprinting.

## Alertas recomendadas

El scaffold no crea reglas de Prometheus ni workflows: deja señales estables
para que el sistema de monitorización elegido las consuma.

### API

Alertar cuando, durante 5 minutos:

```promql
sum(rate(hefesto_http_requests_total{status=~"5.."}[5m])) > 0
```

También conviene alertar si la latencia promedio supera el SLO del sistema. El
registro de duración se expone como suma/recuento:

```promql
sum(rate(hefesto_http_request_duration_seconds_sum[5m]))
/
sum(rate(hefesto_http_request_duration_seconds_count[5m])) > 1
```

### Túnel/VPN

Alertar con severidad alta si `/api/health/ready` devuelve `503` por dos
sondeos consecutivos, o si desaparece el `read:ssg` token del monitor. Un
`403 network_restricted` debe alertar como configuración del túnel; un `401`
debe alertar como rotación o expiración del token.

### Builds y Pages

El despliegue debe inyectar `OBSERVABILITY_BUILD_SHA` y
`OBSERVABILITY_BUILD_STATUS=success` desde el commit realmente publicado.
Si el sistema de build informa `failed`, `error` o `unhealthy`, readiness lo
marca como fallido y emite `observability.readiness.failed`. Alertar cuando el
SHA publicado no cambie dentro de la ventana de despliegue esperada o cuando
aparezcan repetidamente respuestas `5xx` después de un cambio.

### Correlación de incidentes

Guardar el `X-Correlation-ID` en el monitor y buscarlo en los logs JSON. Para
un incidente de Pages → Tunnel → API, esa búsqueda debe cubrir el build, la
petición de Astro y la consulta headless sin copiar tokens ni datos personales.

## Limitación deliberada de métricas

El registro es de proceso y no requiere Redis ni una migración. En PHP-FPM los
contadores se reinician al reciclar el worker; en Octane/FrankenPHP viven lo que
dure el worker. El recolector externo debe agregar las series. Esto evita que la
observabilidad se convierta en una dependencia adicional que pueda impedir el
arranque o exponer el backend.
