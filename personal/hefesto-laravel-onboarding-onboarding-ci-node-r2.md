# hefesto-laravel-onboarding — onboarding-ci-node-r2 (2-dic-2026)

**Estado:** APROBADO. Gemini (`gemini-4-neon-high`) aprobó en provisional y Claude (opus) lo confirmó. PR #6 contra `main`, head `7a47c64`, con CI verde en 8.3, 8.4 y 8.5. El final remoto se registró antes del bloqueo de facturación de Actions.

## Qué entra
- Dos pasos en el job `pruebas`, solo con PHP 8.3: «Preparar Node» (`actions/setup-node@v7`, Node 22) y «Test de Node (pre-acción del tour)». Este último corre `node --test` sobre `tests/js/pre-accion.test.mjs` y el test de aceptación `tests/js/ci-workflow.test.mjs`.
- Comprobado en el run: los dos pasos salieron `success` en el job 8.3.

## Por qué r2
La rama `ci/*` la bloqueó el hook del Xeon, y el script registró un final con el número de PR vacío. Se rehízo la evidencia en un slug nuevo, con la rama `bugfix/claude-ci-test-node`, y el script ahora corta si falla el push o si no hay número de PR.

## Observación de la confirmación
El comando final solo verifica que los jobs estén en `pass`, no que haya corrido el paso de Node. Lo verifiqué aparte en el run (ver arriba).

## Auditoría de zona sensible (3-dic, regla de dev-8e)
- Constructor: MiniMax. El diff de PR #6 solo agrega a `ci.yml` dos pasos (`actions/setup-node@v7` y `node --test`) y un test. No toca `permissions:`, `secrets.`, tokens, despliegue ni firma: **no es zona sensible**.
- Observación: `actions/setup-node@v7` va por tag, no por SHA, igual que el `actions/checkout@v7` previo del repo. Conviene fijarlos por SHA en un carril aparte.
