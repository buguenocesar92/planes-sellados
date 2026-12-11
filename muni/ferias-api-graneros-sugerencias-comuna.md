# ferias-api-graneros — sugerencias-comuna (2026-11-15)

- Rama local `feature/claude-sugerencias-comuna-20261115` (worktree `/tmp/ai-worktrees/api-sugerencias-comuna`), commit 61eeead sobre main 6857ce7. Sin push.
- Qué hace: `POST /api/v1/ferias/{id}/direcciones/sugerencias` acepta `comuna` opcional y la agrega al texto consultado («q, comuna»). Forma inválida se ignora; no string o más de 60 caracteres da 422.
- Evidencia: 52 tests de sugerencias en verde, suite completa 4127 aprobados, PHPStan y escáneres sin altos.
- Revisión: Codex y Gemini (Flash) aprobaron provisional; Claude (Opus) confirmó APROBADO tras rehacer la evidencia (ronda 1 traía verificacion.txt editado a mano por el constructor).
- Publicado el 15-nov-2026: PR #81 mergeado a main (87dd6e0) y desplegado. El primer despliegue falló por un corte de red al bajar una capa de GHCR (rollback automático correcto); el reintento por `workflow_dispatch` salió bien. Verificado en producción: imagen 87dd6e0, contenedores sanos, `/up` 200, el controlador tiene `conComuna` y la clave del QR está activa.
- Abierto: un cambio solo de secretos no recrea los contenedores (hay que reiniciar app y worker y regenerar `config:cache`).
- Mismo día, operación aparte: se dio de alta `FERIAS_QR_CLAVE` (secretos-graneros PR #31) y se reinició app y worker; la API ya firma el QR. Defecto abierto: un cambio solo de secretos no recrea los contenedores en el despliegue.
