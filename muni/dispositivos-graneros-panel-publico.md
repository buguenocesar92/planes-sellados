# dispositivos-graneros: panel abierto a internet (2026-11-16)

## Qué se hizo

- **Producción (VPS, Caddy):** el bloque de `dispositivos.municipalidadgraneros.cl` dejó de filtrar por VPN. Todo el sitio
  es público, panel incluido. Respaldo: `/etc/caddy/Caddyfile.antes-panel-publico-20261116103540`.
  - `header_up X-Forwarded-For {client_ip}`: la app ve la IP real del visitante y no la del nodo de Cloudflare.
  - `header_down Set-Cookie … Secure`: parche en el borde; la app entrega la cookie sin `Secure`.
  - El código de inscripción del QR (`/instalar?c=…`) ya no se escribe en el log de acceso.
- **Cuentas:** `informatica@`, `desarrollo@` (municipalidadgraneros.cl) y una cuenta Gmail personal quedaron como
  administradores en los paneles de Seguridad (`administrador`) y Dispositivos (`super_admin`). Las creadas nuevas tienen
  contraseña aleatoria desconocida: cada persona la fija con la recuperación de contraseña.
- **Repo:** rama local `docs/claude-panel-publico-20261116` (worktree `/tmp/ai-worktrees/dispositivos-graneros-panel-publico`),
  sin push. Commits `0e55329` (runbook y manual) y `afd3514` (test `RutasPublicasTest` y comentarios).

## Verificación

- Por la ruta pública (Cloudflare): `/admin/login` 200 con cookies `Secure`, `/instalar` 200, `POST /catalogo/v1/inscripcion` 422;
  en el log, `client_ip` distinto de `remote_ip`. Los demás sitios del VPS siguieron en 200.
- No se probó un ingreso completo con contraseña y código.
- Tests de la rama en verde, PHPStan sin errores, escáneres sin hallazgos. Revisión: Codex aprobó provisional, Claude confirmó.
  El plan v2 que generó el re-plan automático exigía «3 archivos analizados» en `universal-pattern-detector`, inalcanzable
  porque excluye `tests/` y YAML; se reemplazó por el plan original con esa nota.

## Pendiente

- `SESSION_SECURE_COOKIE=true` en `secretos-graneros` y redespliegue; después se quita el parche de Caddy.
- `seguridad.municipalidadgraneros.cl` también pasa por Cloudflare y su bloque de Caddy no entrega la IP real.
- Pasar la cuenta Gmail a una institucional.
- Regenerar el PDF del manual del administrador.
- Comentarios desfasados fuera del alcance del plan: `tests/Unit/DockerComposeProduccionTest.php:51` y otro que cita `@publico`.
- Publicar la rama (push y PR a `develop`) cuando César lo autorice.

# dispositivos-graneros: menú lateral sin ítems (2026-11-16)

- **Síntoma:** en un navegador nuevo, los grupos del menú mostraban el título y ningún ítem; el clic no hacía nada.
- **Causa:** assets de Filament 5.10.2 versionados en `public/` con vistas 5.10.1 de `composer.lock`; cambió la clave de
  `localStorage` del menú. La imagen copiaba `public/` desde git y solo `vendor/` desde la etapa `vendor`.
- **Arreglo:** assets republicados desde la versión instalada; el `Dockerfile` copia `public/{js,css,fonts}/filament` desde la
  etapa `vendor`; paso de control en el CI; tests `AssetsDeFilamentAlineadosTest` y `AssetsDeFilamentEnLaImagenTest`.
- **Publicación:** PR #113 (develop, `aaf6128`) y hotfix PR #114 (main, `ffabe5c`), ambos con CI verde. Despliegue
  43911688237 exitoso.
- **Verificación en producción:** los 25 archivos cambiados coinciden con el repo por la ruta directa y por Cloudflare; el
  JavaScript usa la clave `collapsedGroups`. No se comprobó el menú con una sesión iniciada.
- **Pendiente:** el token `~/.config/cf-graneros.token` no resuelve la zona (no se pudo purgar Cloudflare); revisar el mismo
  desfase de assets en los demás repos municipales; Cloudflare inyecta el beacon de Web Analytics y la CSP lo bloquea.
