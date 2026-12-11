Los dos puntos pendientes de [revision-4.md](file:///home/cesar/.local/state/minimax-arquitecto/hefesto-portal-signudoc-c03dae97159a/signudoc-cliente/revision-4.md) quedaron resueltos en el commit `2daa084` y verificados en [verificacion.txt](file:///home/cesar/ai-worktrees/hefesto-portal-signudoc/.superpowers/minimax/signudoc-cliente/verificacion.txt):

1. **Verificación sobre `HEAD` actual ([verificacion.txt](file:///home/cesar/ai-worktrees/hefesto-portal-signudoc/.superpowers/minimax/signudoc-cliente/verificacion.txt#L11267-L16459)):**
   - Tests de `Firma` y aislamiento (`28 passed` en Tarea 1, `71 passed` en Tarea 2).
   - PHPStan (`515/515`, 0 errores), Pint (`passed`) y suite completa de Pest (`2695 passed`, `85 failed` igual a la línea base de `develop`, 0 fallas en `Firma`).
   - `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` en 0 hallazgos altos/medios (con [SignuDocClient.php](file:///home/cesar/ai-worktrees/hefesto-portal-signudoc/app/Services/Firma/SignuDocClient.php#L47) reflejando la línea actual).
2. **Documentación alineada con la `Idempotency-Key` derivada por tenant:**
   - [docs/firma-signudoc.md](file:///home/cesar/ai-worktrees/hefesto-portal-signudoc/docs/firma-signudoc.md#L77-L94), [DocumentoFirmable.php](file:///home/cesar/ai-worktrees/hefesto-portal-signudoc/app/Firma/DocumentoFirmable.php#L19-L21) y [CHANGELOG.md](file:///home/cesar/ai-worktrees/hefesto-portal-signudoc/CHANGELOG.md#L16-L17) documentan que la referencia es única dentro del tenant y que la clave enviada a SignuDoc es `hp:` + `sha256(tenant_uuid en minúsculas + "\n" + referencia)`.

VEREDICTO: APROBADO
