# Servidor municipal (AncondaWeb): parchado de seguridad y reinicio controlado (2026-11-16)

Hecho el 16-11-2026. Estado verificado en solo lectura el 17-11-2026 (`ssh graneros`).

## Qué se hizo y por qué

El servidor (AlmaLinux 9.8) había tenido un reinicio no planificado esa madrugada (arranque a las 04:02, aún con el kernel anterior) y arrastraba actualizaciones de seguridad pendientes. Se aplicó el parchado completo con reinicio controlado:

1. **Actualización de seguridad del SO**: `dnf update --security` el 16-11 de 06:36 a 06:44 (historial dnf #132, código de retorno Success): **231 paquetes actualizados y 6 instalados**, entre ellos un **kernel nuevo** (`5.14.0-687.66.2.el9_8`).
2. **Módulo de OpenVPN recompilado**: el DKMS viejo de `ovpn-dco` no compila contra el kernel de 9.8. Se actualizó `kmod-ovpn-dco` y `dkms` (historial #133, 06:45) y se instaló el módulo para el kernel nuevo **antes** de reiniciar. Actualizar ese paquete corta un momento la VPN.
3. **Reinicio controlado** a las 07:00, ya con el kernel nuevo.

## Incidente: Caddy detenido por un scriptlet de cPanel

El servidor tiene cPanel instalado pero apagado (cientos de paquetes `cpanel-*`/`ea-*`/`alt-*`, `httpd` enmascarado). Sus scriptlets corren en cada `dnf update`, intentan arrancar `httpd` y **terminaron con SIGTERM al proceso que ocupa el puerto 80, que es Caddy**: los sitios dieron 521. Como terminó con salida 0, la política `Restart=on-abnormal` no lo levantó.

**Ajuste**: drop-in `/etc/systemd/system/caddy.service.d/10-restart-siempre.conf` (creado 16-11 06:45) con `Restart=always` y `RestartSec=2`; un stop manual sigue funcionando.

## Evidencia verificada hoy

| Qué | Resultado |
|---|---|
| Kernel en uso | `5.14.0-687.66.2.el9_8.x86_64`; encendido desde el 16-11 07:00 |
| Historial dnf | #132 `update --security` (231 actualizados, 6 instalados, Success) y #133 `update kmod-ovpn-dco…` |
| DKMS | `ovpn-dco/0.2.20261112.1.el9` instalado para el kernel nuevo (y el anterior); módulo `ovpn_dco_v2` cargado |
| Servicios | `caddy`, `firewalld` y `openvpn-server@server` activos |
| Fallidos | solo `nftables.service`, ruido conocido: el firewall real es `firewalld` |
| Drop-in de Caddy | presente con `Restart=always` |
| Reinicio pendiente | `needs-restarting -r`: no es necesario |
| Isla | los contenedores de las islas consultadas están arriba (ver informes de Redis) |

## Cómo se comprobó

`uname`, `uptime -s`, `rpm -q`, `dkms status`, `systemctl`, `dnf history info 132` y `needs-restarting`, todos de lectura.

## No verificado por mí hoy

- La causa exacta del SIGTERM a Caddy: el journal de la sesión anterior no se conserva en el arranque actual; la atribución a los scriptlets de cPanel viene de la nota operativa del día y se sostiene por la presencia del drop-in, no por un log que haya leído.
- La reconexión de la VPN del Xeon tras el reinicio no la medí; la nota dice ~1 minuto.

## Pendientes y riesgos

- **Avisos de seguridad pendientes ahora**: `dnf updateinfo list security` lista **36 avisos** (22 Importantes, 14 Moderados), incluidos paquetes de kernel, porque el repositorio ya ofrece la versión 9.9. Hay que planificar otra ronda de parchado.
- Cada `dnf` repite el riesgo de cPanel: verificar Caddy al terminar. Lanzar `dnf` con `systemd-run --unit=…` y log a archivo, por si se corta la sesión SSH.
- Con kernel nuevo hay que recompilar `ovpn-dco` **antes** de reiniciar, o la VPN no vuelve.
- Ruta de respaldo si cae la VPN: Tailscale (el puerto 22 no está abierto a internet).
- Existen unos 950 paquetes de cPanel sin uso: retirarlos eliminaría la causa raíz del incidente; no se evaluó.
