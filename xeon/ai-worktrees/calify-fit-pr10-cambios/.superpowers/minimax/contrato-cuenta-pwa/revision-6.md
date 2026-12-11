Revisión incremental completada sobre [diff-incremental.patch](file:///home/cesar/.local/state/minimax-arquitecto/calify-fit-claude-integracion-20261121-4a042cac7f3f/contrato-cuenta-pwa/diff-incremental.patch) contra [plan.md](file:///home/cesar/.local/state/minimax-arquitecto/calify-fit-claude-integracion-20261121-4a042cac7f3f/contrato-cuenta-pwa/plan.md) y los tres ítems pendientes de [revision-3.md](file:///home/cesar/.local/state/minimax-arquitecto/calify-fit-claude-integracion-20261121-4a042cac7f3f/contrato-cuenta-pwa/revision-3.md).

### Verificación de ítems de la revisión anterior
1. **`429` sin cuerpo JSON en rutas de cuenta ([api.ts](file:///tmp/ai-worktrees/calify-fit-claude-integracion-20261121/src/services/api.ts#L292-L298)):** corregido. En `ApiClient.request`, el estado `429` sobre `ACCOUNT_ROUTES` se intercepta antes de `response.json()`, leyendo `code` de `response.clone().json()` en un `try/catch` tolerante y lanzando `ApiError` con `tooManyAttemptsMessage(response.headers.get('Retry-After'))`. Quedó cubierto por la nueva prueba de regresión en [api-contrato-cuenta.test.ts](file:///tmp/ai-worktrees/calify-fit-claude-integracion-20261121/tests/api-contrato-cuenta.test.ts#L59-L68) (confirmada en rojo antes del arreglo y en verde después).
2. **`syncNow` en [sync.ts](file:///tmp/ai-worktrees/calify-fit-claude-integracion-20261121/e2e/support/sync.ts#L62-L72):** corregido. Se eliminaron las comprobaciones silenciosas con `isVisible()` y `.catch(() => undefined)`; ahora ejecuta el clic en `Mis metas` y `Sincronizar ahora` con timeout de 5 s y únicamente tolera el error cuando el encabezado `'Bienvenido de nuevo.'` se vuelve visible (máximo 5 s); cualquier otro fallo se propaga. Además se agregó la prueba en [cuenta-contrato.e2e.ts](file:///tmp/ai-worktrees/calify-fit-claude-integracion-20261121/e2e/cuenta-contrato.e2e.ts#L116-L125) que comprueba que `syncNow` rechaza en modo demo (sin panel ni puerta de acceso).
3. **Verificaciones y escáneres sobre el código final ([verificacion.txt](file:///tmp/ai-worktrees/calify-fit-claude-integracion-20261121/.superpowers/minimax/contrato-cuenta-pwa/verificacion.txt#L1829-L2214)):** corregido. Tras el último commit de código/tests (`fdabf71`), figuran con `exit=0`:
   - `npx vitest run`: `55 passed (55)`, `454 passed (454)`.
   - `npm run check`: `0 errors`, `0 warnings`, `2 hints` preexistentes.
   - `npm run build`: `0 errors`, build completado con precaché y cabeceras.
   - `red-team-fuzzer .`: `0 ALTO, 1 MEDIO` (el falso positivo conocido en `.superpowers/minimax/contrato-cuenta-pwa/plan.md:141`).
   - `universal-pattern-detector --with-semgrep .`: `0 ALTO, 0 MEDIO, 9 BAJO`.
   - `npx playwright test --project=chromium`: `79 passed` (tanto en `E2E_PORT=4523` como en la corrida final por defecto).

No se detectaron cambios fuera de alcance ni hallazgos de seguridad en el incremento revisado.

VEREDICTO: APROBADO
