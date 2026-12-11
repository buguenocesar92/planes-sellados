# credenciales-graneros — org-ghcr-credenciales-graneros-r4 (r3 → r4), 10-dic

- PR #115 → develop, fusionado con `--merge --match-head-commit 376a673` (merge `6a1cd09`). CI 4/4 verde en `376a673` tras `update-branch` (behind_by 0).
- Revisión: Opus APROBADO (`revision-1.md`, consultas.log `revision claude-opus ok`). Confirmación Gemini (agy cuenta 2, gemini-4-neon-high): APROBADO, los 4 bloqueantes previos RESUELTOS.
- Cambios: `APP_IMAGE` obligatoria en `docker-compose.prod.yml` (`${APP_IMAGE:?…}`); `.env.example` la documenta; `ImagenOrganizacionTest` con guardia de globs,
  lista blanca de dueños `ghcr.io/graneros-municipalidad` (host en mayúsculas y con puerto), imagen exacta en app/worker y `runs-on` parseado del YAML con lista
  blanca `ubuntu-*`; `RedisEndurecidoTest` pasa `APP_IMAGE` y comprueba que Compose se detiene sin ella.
- Rojo en CI sobre `3b4fa74` (15 fallos esperados), verde sobre `7f48a29`.
- GHCR: `ghcr.io/graneros-municipalidad/credenciales-graneros` y `ghcr.io/muni-graneros/credenciales-graneros` no existen (NAME_UNKNOWN); ningún workflow publica la imagen.
- Pendiente de César antes de pasar a main: definir `APP_IMAGE` en el `.env` del VPS con una imagen existente y legible; sin ella ningún comando de Compose de producción funciona.
  Decidir si anular `build:` en producción (riesgo no comprobado de build local silencioso).
- Incidencia: el r3 quedó con un bloque abierto en `verificacion.txt` (el constructor cortó una espera del CI); la evidencia se rehízo en el r4.
- `universal-pattern-detector` analizó 0 archivos (comparó contra `fd777a2`): no cubrió este diff.
