# CI al Xeon: lo que quedaba de Calify y repos públicos (23-nov)

## Hecho
- **calify-fit-api PR #39 → develop (merge `ef8de5f`)**: el job `provenance` (attestation SLSA) era el último con
  `runs-on: ubuntu-24.04` fijo; ahora usa la expresión de `RUNNER_CI` como el resto. El candado
  `CiInstalaConTokenAcotadoTest` (de dev-d0, PR #36) tenía esa excepción a propósito; se vació `JOBS_SOLO_EN_GITHUB`
  según la decisión de César del 22-nov (firma y attestation también al Xeon). dev-d0 estuvo de acuerdo. El `if:` que
  omite el job en repos privados se mantiene. CI completo verde en el Xeon (slots 4 y 5).
- **hefesto-app-veterinaria (público)**: el workflow `CI` estaba activo; quedó `disabled_manually`.
- **recordatorios (público)**: `CI` y `Despliegue` ya estaban desactivados.
- Plan sellado `provenance-xeon` (3 tareas), criticado por Copilot (Antigravity sin cuota ~131 h, DeepSeek bloqueado
  por su filtro de secretos), construido por Sonnet headless (MiniMax sin saldo), aprobado por el arquitecto.

## Lo que todavía corre en GitHub y por qué
- **main de calify-fit-api**: workflows viejos con `ubuntu-latest`. Se resuelve cuando entre la release #37.
- **main de calify-fit**: se resuelve cuando entre la integración #10 (trae `pages.yml` al Xeon por el #14 de dev-d0).
- **Ramas de PR viejas** (calify-fit-api #27, #32, #34; calify-fit #9): traen workflows anteriores con runners fijos.
  Si se relanzan (a mano o el resucitador) caen en GitHub y fallan sin pasos. Se arregla actualizándolas desde
  `develop`/`main`; son ramas de otras sesiones y no las toqué.

## Observaciones
- El CI de la #39 se colgó dos veces 29 min en `shivammathur/setup-php` (Pest y E2E) hasta el timeout de 30 min; al
  relanzar pasó en 8-10 min. Intermitente de la VM, no del código. Si se repite, mirar red/caché de setup-php en las VMs.
- Error mío en el plan (Tarea 1): el dataset de Pest usaba `base_path()` en tiempo de recolección → `DatasetMissing`.
  Corregido en la Tarea 2 y luego el test se eliminó por duplicado en la Tarea 3.

## Pendiente
- Nada en este carril. Las ramas viejas y las releases dependen de sus dueños.
