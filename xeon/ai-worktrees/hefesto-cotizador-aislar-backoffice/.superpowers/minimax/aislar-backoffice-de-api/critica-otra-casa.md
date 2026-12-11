revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-06T19:58:43-03:00 contexto: git archive HEAD a311244 + .superpowers/minimax/aislar-backoffice-de-api/plan.md
---
Revisión del plan [plan.md](file:///home/cesar/.cache/agy1.Q0sSID/.superpowers/minimax/aislar-backoffice-de-api/plan.md) contra la copia de solo lectura del repo.

### Evaluación por criterio

1. **Corrección técnica**: correcta.
   - **Cierre del hueco**: `api` (`net-api-core`, `net-data-vault`, `net-obs-api`, las tres `internal: true`) y `backoffice` (`net-private-admin`, `net-data-admin`, `net-obs-admin`) quedan sin redes en común y `api` sin salida hacia el puerto publicado del host. Como defensa en profundidad, `backoffice` solo confía en `${ISLA_REDES_PREFIJO:-172.30.77}.32/28` (`net-private-admin`), donde es el único contenedor.
   - **Sin regresiones**:
     - **Acceso admin por VPN vía Caddy del host + puerto publicado en Docker rootless**: `net-private-admin` es la única red no interna de `backoffice`; el tráfico publicado entra por su puerta de enlace (`.33`), cubierta por `.32/28`. `TrustProxies` acepta `X-Forwarded-For` / `X-Forwarded-Proto` ([ProxiesDeConfianza.php](file:///home/cesar/.cache/agy1.Q0sSID/app/Support/Seguridad/ProxiesDeConfianza.php#L64-L68)) y [EnsureVpnOrTunnelAccess.php](file:///home/cesar/.cache/agy1.Q0sSID/app/Http/Middleware/EnsureVpnOrTunnelAccess.php#L44-L52) evalúa la IP real de la VPN.
     - **`TRUSTED_PROXIES` en arranque de producción**: [ProxiesDeConfianza.php](file:///home/cesar/.cache/agy1.Q0sSID/app/Support/Seguridad/ProxiesDeConfianza.php#L34) fija `PREFIJO_MINIMO_IPV4 = 16`, por lo que `.16/28` y `.32/28` son aceptadas. `worker` y `scheduler` sin `TRUSTED_PROXIES` quedan con lista vacía (fallo cerrado) y [ArranqueDeProduccion.php](file:///home/cesar/.cache/agy1.Q0sSID/app/Support/Seguridad/ArranqueDeProduccion.php#L43-L70) no falla.
     - **Subredes `/28`**: los nueve bloques `.0`, `.16`, `.32`, `.48`, `.64`, `.80`, `.96`, `.112`, `.128` son disjuntos, alineados a `/28` y fuera del pool del dockerd de la isla (`10.210.11.0/25`) y de `172.31.251.0/24`.
     - **Correo, `readyz` y observabilidad**: `worker` conserva `net-egress`, `net-workers` y `net-data-vault`; tanto `api` (por `net-data-vault`) como `backoffice` (por `net-data-admin`) alcanzan `db` y `redis`, por lo que [ObservabilityController.php](file:///home/cesar/.cache/agy1.Q0sSID/app/Http/Controllers/ObservabilityController.php#L76-L81) (`/readyz`) sigue operativo; dividir `net-observability` (sin colector en este compose) en `net-obs-api` y `net-obs-admin` internas no rompe nada.
2. **Archivo:línea del diagnóstico**: todas las citas locales coinciden exactamente:
   - [docker-compose.endurecido.yml](file:///home/cesar/.cache/agy1.Q0sSID/docker-compose.endurecido.yml#L79) (`TRUSTED_PROXIES` en `x-laravel-entorno`), [L197-L200](file:///home/cesar/.cache/agy1.Q0sSID/docker-compose.endurecido.yml#L197-L200) (`api`), [L217-L220](file:///home/cesar/.cache/agy1.Q0sSID/docker-compose.endurecido.yml#L217-L220) (`backoffice`), [L342-L375](file:///home/cesar/.cache/agy1.Q0sSID/docker-compose.endurecido.yml#L342-L375) (`networks`).
   - [EnsureVpnOrTunnelAccess.php](file:///home/cesar/.cache/agy1.Q0sSID/app/Http/Middleware/EnsureVpnOrTunnelAccess.php#L44-L49).
   - [config/proxies.php](file:///home/cesar/.cache/agy1.Q0sSID/config/proxies.php#L36) y [ProxiesDeConfianza.php](file:///home/cesar/.cache/agy1.Q0sSID/app/Support/Seguridad/ProxiesDeConfianza.php#L74-L113).
   - [HigieneDeDespliegueTest.php](file:///home/cesar/.cache/agy1.Q0sSID/tests/Feature/HigieneDeDespliegueTest.php#L200).
3. **Tests**: los 8 casos literales de `BackofficeAisladoDeLaApiTest.php` fallan todos antes del cambio y pasan todos después (31 aserciones), y el paso 5 fija los valores exactos para ajustar los tests que herede de la r3 ([DespliegueEndurecidoTest.php](file:///home/cesar/.cache/agy1.Q0sSID/tests/Feature/DespliegueEndurecidoTest.php), [DocumentacionDelDespliegueEndurecidoTest.php](file:///home/cesar/.cache/agy1.Q0sSID/tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php)).
4. **Verificación**: todos los comandos de Tarea 0, Tarea 1 (incluyendo `git diff --name-only "$B"` sobre el nuevo test ya staged en el paso 2, el `grep` negado y el `commit --only`), Verificación final y criterio post-despliegue son sintácticamente válidos y ejecutables.
5. **Fuera de alcance y riesgos**: bien delimitados; declara explícitamente el riesgo residual de credenciales compartidas de BD/Redis y `APP_KEY` entre `api` y `backoffice`, y el alcance de procesos locales del host sobre el puerto publicado.

---

### Objeciones

No hay objeciones de **FONDO**. Solo tres detalles de **FORMA** (no bloqueantes):

1. **FORMA — Idempotencia de copia de `vendor` en Tarea 0** ([plan.md](file:///home/cesar/.cache/agy1.Q0sSID/.superpowers/minimax/aislar-backoffice-de-api/plan.md#L71)):
   - Si el constructor reejecuta la línea cuando `vendor/` ya existe, `cp -a --reflink=auto "$d/vendor" vendor` copiará dentro de `vendor/vendor`.
   - **Corrección concreta**: anteponer `test -d vendor || ` al bucle `for`.

2. **FORMA — Comentario de cabecera en `docker-compose.endurecido.yml` y punto de «Siete redes por isla» en `README-despliegue.md`** ([docker-compose.endurecido.yml](file:///home/cesar/.cache/agy1.Q0sSID/docker-compose.endurecido.yml#L27), [README-despliegue.md](file:///home/cesar/.cache/agy1.Q0sSID/README-despliegue.md#L208-L209), [plan.md](file:///home/cesar/.cache/agy1.Q0sSID/.superpowers/minimax/aislar-backoffice-de-api/plan.md#L407-L412)):
   - Si la r3 conserva el comentario de línea 27 del compose (que lista `TRUSTED_PROXIES` en `--env-file`) o el punto 2 de `### Qué exige del host` en el README («Siete redes por isla… `default-address-pools`… siete subredes dentro de `ISLA_SUBRED`»), quedarán desactualizados respecto a las nueve redes con subred fija bajo `ISLA_REDES_PREFIJO`.
   - **Corrección concreta**: añadir una nota breve en el paso 5 para actualizar ambos textos si la r3 los conservó.

3. **FORMA — Cobertura HTTP en vivo del escenario de `X-Forwarded-For` con `.32/28`** ([plan.md](file:///home/cesar/.cache/agy1.Q0sSID/.superpowers/minimax/aislar-backoffice-de-api/plan.md#L226-L236)):
   - El caso 8 verifica `ProxiesDeConfianza::comprobar()` para las `/28` de `api` y `backoffice`, apoyándose en [ProxiesDeConfianzaTest.php](file:///home/cesar/.cache/agy1.Q0sSID/tests/Feature/ProxiesDeConfianzaTest.php) para el comportamiento HTTP de `TrustProxies`. No es bloqueante porque el middleware ya está cubierto allí, pero un caso adicional que compruebe que con `.32/28` una petición desde `.33` acepta `X-Forwarded-For` y una desde `.50` (subred `net-data-vault`) lo ignora cerraría el contrato de punta a punta en el mismo archivo.

VEREDICTO: SIN OBJECIONES DE FONDO
--- rc=0
