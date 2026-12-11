# hefesto-s3-gateway-rclone-gdrive · rclone-kit-r2 (10-dic-2026)

- Rama `feature/guards-firma-rclone` → PR #4 a `develop` (abierta, SIN merge: zona sensible).
- Commits: e7e1b16 (contrato de respaldo firmado + permisos), ee3ce33 (catálogo y deploy/README), 4c83bbe (CI).
- Verificación local: bats 28/28, contrato de respaldo OK, shellcheck, actionlint, gitleaks, escáneres sin ALTO/MEDIO.
- Revisión: Opus, ronda 1, APROBADO. CI de GitHub verde (ci-github.sh registrado en verificacion.txt).
- Pendiente: confirmación de otra casa; clave pública de producción sin instalar; override `RESPALDO_FIRMA_CLAVE_PUBLICA`
  aceptado en cualquier entorno (flota); `restore.py` relee el manifiesto tras la firma (ventana de carrera, observación
  no bloqueante de la revisión); docstring de `respaldo_firma.py` cita un subcomando sin `__main__`.
