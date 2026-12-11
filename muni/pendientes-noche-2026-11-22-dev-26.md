# Pendientes y estado — noche 22→23 nov (sesión dev-26)

## Hecho y verificado
- VPS municipal parchado y reiniciado 22:37 (kernel 5.14.0-741.24.1, 314 paquetes, cPanel excluido y su plugin
  universal-hooks desactivado solo para ese dnf). Islas arriba sin unhealthy, Caddy activo, sitios 200.
  Logs en el VPS: /root/parche-202611222212.log.
- Releases a main del día: dispositivos #130, credenciales #82, licencias #158, atencionvecino #173, plataforma #123,
  paginaweb #172, ferias-api #122, rrhh #114, feria #142.
- Kuma (isla app-monitoreo) instalado: http://172.16.87.10:9150 solo por VPN.

## En curso (sigue solo)
- discapacidad-graneros PR #124: APROBADO y mergeado a develop (e95b20a, 03:44); sale a producción en la release #126 de dev-c9 (APLICAR_MIGRACIONES=true por MFA 1.26); le pasé el checklist post-deploy.
- scaffold release #180: MERGEADA a main (c60d547, 00:55). Back-merge main→develop en PR #182 con auto-merge al quedar verde
  (log: scratchpad/f/release-scaffold.log). CI/Generador de main quedaron en cola tras el mantenimiento.
