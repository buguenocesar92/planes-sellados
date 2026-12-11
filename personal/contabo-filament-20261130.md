# Contabo: Filament desplegado (lectura 1-dic, solo lectura, sin secretos)

Fuente: `ssh contabo` como `deploy` (sin acceso a los dockerd rootless de las islas ni a root), lockfiles de las ramas en GitHub y sondas HTTP desde el Xeon, que no está en la WireGuard de Contabo.

| App (isla) | Qué corre | Filament | Exposición |
|---|---|---|---|
| calify (`isla-calify`, repo calify-fit-api) | octane/frankenphp, queue, scheduler y cloudflared | **v5.11.0 (VULNERABLE, < 5.12.1)**: lock de `main` @ c2517e45, la última imagen de main (23-nov). develop ya tiene v5.12.2, sin publicar en main. | API pública por túnel (`api-calify.hefesto-studio.cl`): `/admin` responde 401 JSON, sin login de Filament. El panel está en `admin-calify.hefesto-studio.cl` con `solo_vpn: true` (islas/calify.yml:24); desde fuera de la VPN no conecta. |
| portal (`isla-portal`, hefesto-portal) | dockerd de la isla sin procesos PHP visibles | main sin composer.lock; develop v5.12.2 | `hefesto-studio.cl` sirve un sitio con fallback 200 para cualquier ruta (`/admin/login` y `/livewire/livewire.js` devuelven el HTML de la landing): ningún Filament expuesto. |
| control (`isla-control`, hefesto-registro) | dockerd de la isla, sin PHP | sin composer.lock (no es Laravel) | n8n solo VPN |
| **Contenedor root sin identificar** (docker del sistema, id 5a7203ab86b9) | horizon, reverb y schedule como uid 9999; octane en `10.77.0.1:8000`, reverb `:6001/:6002` | **desconocida**: sin permisos para `docker inspect` ni para leer `environ` | escucha solo en 10.77.0.1 (WireGuard); no visible desde Internet en la lectura de puertos |

## Conclusión
- El único Filament vulnerable confirmado es **calify (5.11.0)**, y está detrás de VPN. Riesgo residual: un usuario de VPN o un usuario autenticado del panel (bypass de autorización en acciones montadas, XSS de RichEditor). La enumeración de correos del login no es alcanzable desde Internet.
- Arreglo (sesión dueña de calify): llevar develop (5.12.2) a main por el flujo normal y desplegar.
- Pendiente con sudo/root (César): identificar el contenedor root 5a7203ab y leer su `composer show filament/filament`. Lectura: `docker inspect --format '{{.Config.Image}}' 5a7203ab86b9` y `docker exec 5a7203ab86b9 composer show filament/filament`.
