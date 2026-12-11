Revisión completada contra el plan sellado (`ci-guardia-token-3`):

- **Contrato en workflows ([ci.yml](file:///home/cesar/ai-worktrees/hefesto-ci-guardia-token/.github/workflows/ci.yml), [generador.yml](file:///home/cesar/ai-worktrees/hefesto-ci-guardia-token/.github/workflows/generador.yml), [integracion-nucleo.yml](file:///home/cesar/ai-worktrees/hefesto-ci-guardia-token/.github/workflows/integracion-nucleo.yml))**:
  - Los 4 usos de `shivammathur/setup-php` declaran `github-token: ''` en su bloque `with:`.
  - Los 5 pasos que reciben `COMPOSER_GH_TOKEN` reemplazan `composer config --global github-oauth.github.com "$COMPOSER_GH_TOKEN"` por `export COMPOSER_AUTH="$(jq -cn --arg t "$COMPOSER_GH_TOKEN" '{"github-oauth":{"github.com":$t}}')"` (con `# shellcheck disable=SC2155` para satisfacer `actionlint`/`shellcheck` sin separar la línea).
  - La guardia de token en `vendor` permanece intacta en los 4 pasos correspondientes y no hay cambios fuera de alcance.
- **Prueba local ([probar-auth-composer.sh](file:///home/cesar/ai-worktrees/hefesto-ci-guardia-token/tools/ci/probar-auth-composer.sh))**:
  - Ejecutable (`100755`), con `set -uo pipefail`.
  - Verifica ausencia de `composer config --global github-oauth`, presencia de `github-token: ''` en cada `setup-php`, paridad entre pasos con `COMPOSER_GH_TOKEN` y líneas `export COMPOSER_AUTH=…`, y ejecución real en subshell validando el JSON con `jq`, que `COMPOSER_HOME` quede vacío y que no se imprima el token de prueba.
- **Verificaciones y commits**:
  - [verificacion.txt](file:///home/cesar/ai-worktrees/hefesto-ci-guardia-token/.superpowers/minimax/ci-guardia-token-3/verificacion.txt) registra la falla inicial en rojo (Tarea 1) y el paso en verde de `actionlint`, `probar-auth-composer.sh`, `probar-guardia-token.sh`, `shellcheck`, `git grep`, `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`.
  - Commits en español y sin atribución a IA.

VEREDICTO: APROBADO
