# ESTADO scaffold-compose-redes-aisladas (6-dic)

- Plan sellado sobre la base `8b0321ca`. Falta `critica-otra-casa.md`: la crítica de agy está en cola detrás de RLS r4. Si agy vuelve a dar 429, la hace Codex el 10-dic.
- Alineado con dev-71 (6-dic):
  - el cotizador adopta `ISLA_REDES_PREFIJO` (172.30.77) y la tabla de 9 subredes /28 tal cual;
  - calify mantiene sus números (private-admin .64, data-admin .144), porque ya están en producción y no lo genera el scaffold;
  - HEFESTO_GW_TRUSTED_PROXIES no se cambia.
- Criterios post-despliegue (los corre el arquitecto, no el constructor):
  1. Desde el contenedor api: `curl -sS -o /dev/null -w '%{http_code}' -H 'X-Forwarded-For: <ip VPN>' http://backoffice:8000/` → `000`.
  2. En el scaffold, el backoffice se entra por cloudflared-admin, que está en `net-private-admin` (.32/28): la IP de origen que ve el backoffice tiene que caer en `….32/28`. Entrar por Cloudflare Access debe devolver 200 o 302, no 403. En Docker rootless, revisar el log de la petición para confirmar que `request()->ip()` es la IP real y no la de cloudflared-admin.
