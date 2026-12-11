# Calify — despliegue, estado al 23-nov-2026 de madrugada

Sesión de la cola de carriles (dev-d0). Ejecuta la publicación; revisa dev-9e (integradora); coordina dev-b4.

## Hecho en producción (Contabo)

- **infra-contabo #54 fusionado a main** (3a16f42), con los secretos de calify (#59, #60: sudo, túnel, R2, GHCR, Resend, cuenta de respaldos hefesto, clave restic) y la línea base de los candados de secretos (#62, aprobada con tu rotación de sudo).
- **Firewall aplicado y confirmado** (443 solo desde Cloudflare, IPv4 e IPv6; islas solo desde el borde; DOCKER-USER). Verificado: web por Cloudflare 200, origen directo IPv4 e IPv6 000, n8n por VPN 200, `caddy validate` OK, `make verificar ROL=firewall` verde.
- **Borde aplicado** (Caddy sin reto TLS-ALPN; los 17 sitios usan el certificado de origen de Cloudflare, vence en 2041).
- **SSH público cerrado** (tu decisión): el 22 solo queda en `wg0` y en el puente de Coolify. SSH por la IP pública da timeout; por la VPN funciona.
- Incidente evitado: el primer `apply` del firewall tardó 12 min con la reversión armada a 10; lo confirmé a mano a tiempo. #63 (dev-9e) ya arma la reversión en 45 min al inicio y la rearma en 10 al final.

## En curso

- `make check TAGS=islas VIA=vpn` (paso 2.1 de la isla calify); el diff va a revisión de dev-9e antes del `apply`.
- calify-fit-api release `release/2026-11-22` (#37): con #36 (imagen, Trivy y SBOM en el Xeon) y #38 (tope de registro, 50 por omisión) adentro; CI del Xeon corriendo. Se fusiona a main solo en verde.

## Siguiente (orden)

1. `apply` de islas → secretos en disco (15-16 archivos) → directorios de datos.
2. Release del API a main → build en la isla → `migrate --pretend` → **el SQL va a ti (vía dev-b4) antes del `--force`**.
3. `isla-desplegar <sha>` con `CALIFY_WEBPAY_ENABLED=false`, `CALIFY_REGISTRATION_ENABLED=true` (beta) y `octane:reload`; probar `api-calify.hefesto-studio.cl`.
4. PWA: calify-fit #10 (HEAD 6e78b6f, con el aviso de beta) a main con `PUBLIC_API_MODE=live` y `PUBLIC_API_BASE_URL=https://api-calify.hefesto-studio.cl`, solo cuando el API responda.
5. Respaldos de calify (30 diarios + 12 mensuales, cuenta hefesto) y prueba de restauración antes de datos reales.

## Pendiente de ti

- `CALIFY_REGISTRO_MAX_CUENTAS` (hoy 50 por omisión).
- Aprobar el SQL de las migraciones.

## Carriles de código abiertos (MiniMax construye; Antigravity/Copilot revisa; Claude confirma)

- cobros-consistencia (Enmienda 6: conciliación de rescates con dueño): no se despliega Webpay hasta que entre.
- boveda-lapida (PWA) + boveda-lapida-api: se integran juntas (pwa-integrar-boveda).
- correo-resend (API) y calify-retencion-correo (infra: retención 30+12 y secreto de Resend).
- infra: restaurar-pgrestore, readyz-alertas, cosign-opcional, infra-integracion-aud.
- Codex sin cuota hasta el 27-nov; MiniMax con cortes por uso concurrente.

## Actualización 23-nov 17:15: API desplegada en producción

- Imagen `calify-app:c2517e4` construida en el Xeon (config `sha256:e13fa949…`), cargada en la isla por VPN (tar con sha256 igual en ambos lados), sin `.env`, `.env.host` ni `auth.json`.
- `migrate --force`: 46 migraciones sobre la base vacía. El SQL de `--pretend` está en `calify-migrate-pretend-c2517e4.sql`; César lo autorizó vía dev-b4.
- `isla-desplegar c2517e4` → `DESPLIEGUE_OK etiqueta=c2517e4 anterior=-`. Los 10 servicios están arriba y api, backoffice, worker y scheduler, healthy.
- Túnel: el token del sops traía 29 caracteres de prefijo («token not valid», 530). Corregí a mano el archivo del servidor y cloudflared quedó con 4 conexiones registradas. **PR infra-contabo #64** lo corrige en el sops; está pendiente el merge a main con tu ok.
- Verificado:
  - `APP_DEBUG` OFF y entorno production.
  - Sin rutas de telescope, debugbar, horizon ni log-viewer.
  - `registration_enabled=false` y `webpay.enabled=false`.
  - api-calify responde 401 JSON del gateway en todas las rutas sin clave; no hay 502, 1033 ni 403.
  - admin-calify: 000 desde la IP pública; por VPN `/admin` hace 302 a `/admin/login`, que responde 200.
- `make verificar ROL=islas` da 3 fallas:
  - 2 del portal, que no está desplegado.
  - 1 falso positivo de calify: el test cuenta como escuchas los sockets UDP efímeros en 0.0.0.0 que abre slirp4netns para el QUIC saliente de cloudflared. Las soluciones posibles son filtrar `udp UNCONN` en `verificar-islas.sh` o fijar `--protocol http2` en cloudflared.
- Pendiente con tu ok en el chat:
  - Merge de infra #64 a main.
  - PWA #10 a main con `PUBLIC_API_MODE=live`.
  - Back-merge de la API #44.
- Pendiente sin ok:
  - Respaldos 30+12 y prueba de restauración.
  - El CI de #64 queda en cola mientras el CI personal esté detenido.
