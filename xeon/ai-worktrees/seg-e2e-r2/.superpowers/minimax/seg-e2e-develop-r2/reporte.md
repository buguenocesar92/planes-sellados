# Reporte seg-e2e-develop-r2

- Tarea 1: confirmada (10789632), `retry-all-errors` en /root/.curlrc.
- Tarea 2, punto 3 (`tests` en ubuntu-latest): el job declara `services` mariadb:11 y redis:7-alpine.
  Un grep de `/var/lib/ci-xeon`, `/dev/vdb` y `XEON_` sobre el job no encontró ninguna ruta ni variable del Xeon,
  así que no hizo falta condicionar ningún paso con `runner.environment == 'self-hosted'`.
  El paso «apt y curl robustos» escribe en /etc/apt y /root con sudo, que ubuntu-latest también tiene.
- secretos.yml: sin dependencias del Xeon.
- Nota: el comando de Pest de la r1 usaba `_planes`; en verificacion.txt consta con `_plans`, y las corridas de r2 usan este último con ambos archivos de test.
