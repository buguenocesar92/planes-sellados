# calify-fit — calify-lighthouse-lcp (2-dic-2026)

**Estado:** APROBADO. Gemini dio el APROBADO-PROVISIONAL (Codex sin turno) y Claude (opus) lo confirmó. PR #20 contra `feature/claude-integracion-20261121`, head `189cd9f`, con CI verde.

## Qué entra
- `.github/workflows/lighthouse.yml`: corre en los PR hacia `main` y por `workflow_dispatch`. Hace una corrida móvil en `ubuntu-24.04` de GitHub, con 15 min como máximo, `contents: read`, sin secretos y sin subir reportes a terceros.
- Reutiliza la compuerta de CF-7 (LCP ≤ 2500 ms, performance 90, accesibilidad 100) con `LH_FORMATS=movil LH_RUNS=1`. `LH_FORMATS` es nuevo y se valida con lista blanca.
- Excepción acotada en `tests/workflows-runner.test.ts` para este job.

## Pendiente
- La prueba real del job es el PR #10 (integración → main). Puede salir rojo si el LCP móvil sigue sobre 2500 ms (la última medición fue de 2741 ms, anterior a las vistas diferidas).
- Con una sola corrida en un runner compartido, el resultado puede variar.

## Auditoría de zona sensible (3-dic, regla de dev-8e)
- Constructor: MiniMax. El diff de PR #20 **declara `permissions:`** en el workflow nuevo `.github/workflows/lighthouse.yml`, con `contents: read` (mínimo, solo lectura). No usa `secrets.`, tokens, despliegue ni firma; `persist-credentials: false` y las acciones fijadas por SHA.
- Por la regla cuenta como infra sensible (toca `permissions:`), con riesgo bajo. La confirmación de otra casa ya existe: Gemini dio el APROBADO-PROVISIONAL y Opus lo confirmó.
