# Barrido 5 — CI e infraestructura
Sin críticos/altos/medios. El diff de dos puntos muestra «borrados» del hotfix CVE-2026-126714, pero `git merge-tree`
conserva todo en la fusión (único conflicto: CHANGELOG.md). composer.lock sin paquetes nuevos, `composer audit` limpio.
Workflows: sin pull_request_target/workflow_run, sin `${{ github.event.* }}` en run:, acciones por SHA, permisos
explícitos, forks a runners de GitHub. instalar-rustup.sh con sha256 fijo verificado. Secretos: 0 reales.
- B-1 baja: develop no tiene el ini ni los COPY del hotfix CVE-2026-126714 (main no volvió a develop). Tras el release,
  fusionar main → develop y comprobar.
- B-2 baja: `.github/workflows/esquemas-ui.yml:34,42` y `motor-declarativo.yml:52,73,96` sin `persist-credentials: false`
  y `npm ci` sin `--ignore-scripts` (contratos-node.yml ya lo hace).
