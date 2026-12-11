# Túnel privado para Astro

El túnel usa credenciales de un túnel administrado y enruta únicamente
`/api/v1/*` hacia `app:8000`. El `catch-all` devuelve `404`, por lo que no
publica `/admin`, `/health`, archivos ni otros endpoints.

1. Protege el hostname del API con una política Cloudflare Access `Service Auth`.
2. Descarga el JSON de credenciales en el host privado; nunca lo versiones.
3. Define `CLOUDFLARE_TUNNEL_ID` y `CLOUDFLARE_TUNNEL_CREDENTIALS_FILE`.
4. Arranca `docker compose -f docker-compose.yml -f docker-compose.tunnel.yml up -d`.

El builder usa `HEFESTO_API_URL`, `CF_ACCESS_CLIENT_ID`,
`CF_ACCESS_CLIENT_SECRET` y `HEFESTO_API_TOKEN`; no se publica ningún puerto
del backend en `0.0.0.0`.
