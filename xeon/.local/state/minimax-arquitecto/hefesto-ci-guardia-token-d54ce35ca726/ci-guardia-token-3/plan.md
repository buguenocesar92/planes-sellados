# Plan ci-guardia-token-3 — el token de Composer vive solo en el paso que instala

Worktree `~/ai-worktrees/hefesto-ci-guardia-token` · rama `fix/ci-guardia-token` · base: HEAD actual (`4528431`).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

- Pedido de dev-1e (28-nov, mismo patrón que dev-74 quitó en los repos muni): los pasos «(push/manual confiable)»
  hacen `composer config --global github-oauth.github.com "$COMPOSER_GH_TOKEN"` (`ci.yml` ×2, `generador.yml` ×2
  —el de la raíz y el del proyecto generado en `/tmp/sistema-de-prueba`—, `integracion-nucleo.yml` ×1). Eso escribe el
  token en `COMPOSER_HOME/auth.json`, legible por TODO paso y acción de terceros posterior del job.
- `shivammathur/setup-php` (pin `eb7c497`, 2.40.0) tiene el input `github-token` con default `${{ github.token }}`
  (`action.yml:30-32`) y con él escribe `github-oauth` en `$composer_home/auth.json`
  (`src/scripts/tools/add_tools.sh:92-116`). Los cuatro usos (`ci.yml:82`, `ci.yml:263`, `generador.yml:107`,
  `integracion-nucleo.yml:59`) no lo vacían: el `GITHUB_TOKEN` del job también queda en disco para todo el job.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es el mismo ajuste de configuración repetido en varios pasos.

## Contrato

1. Cada `uses: shivammathur/setup-php@…` de `ci.yml`, `generador.yml` e `integracion-nucleo.yml` agrega en su `with:`
   la línea `github-token: ''` (cadena vacía, con comillas simples).
2. En cada paso que hoy hace `composer config --global github-oauth.github.com "$COMPOSER_GH_TOKEN"`, esa línea se
   reemplaza por:
   ```bash
              export COMPOSER_AUTH="$(jq -cn --arg t "$COMPOSER_GH_TOKEN" '{"github-oauth":{"github.com":$t}}')"
   ```
   (misma indentación que la línea reemplazada, dentro del mismo `if [ -n "$COMPOSER_GH_TOKEN" ]; then … else … fi`).
   `COMPOSER_AUTH` vive solo en el proceso de ese paso: no se escribe nada en `COMPOSER_HOME`, no se exporta a
   `$GITHUB_ENV` y no se imprime. El resto del paso (incluida la guardia «token en vendor» donde existe) no cambia.
3. Ninguna otra línea de ningún workflow cambia.

## Tarea 1 — prueba local (rojo primero)

Archivo nuevo `tools/ci/probar-auth-composer.sh` (ejecutable, `set -uo pipefail`), que sobre
`.github/workflows/{ci,generador,integracion-nucleo}.yml`:
1. Falla (salida 1, con el archivo:línea) si alguno contiene `composer config --global github-oauth`.
2. Falla si algún `uses: shivammathur/setup-php@` no tiene, dentro de su bloque `with:` (hasta el siguiente `- name:` o
   `- uses:`), una línea `github-token: ''`.
3. Falla si el número de líneas `export COMPOSER_AUTH="$(jq -cn --arg t "$COMPOSER_GH_TOKEN"` no es igual al número de
   pasos que declaran `COMPOSER_GH_TOKEN: ${{ secrets.COMPOSER_GH_TOKEN }}` en esos tres archivos.
4. Toma la primera de esas líneas `export COMPOSER_AUTH=…` tal cual está en `ci.yml`, la ejecuta en un subshell con
   `COMPOSER_GH_TOKEN='ghp_falso.123+abc'` y `COMPOSER_HOME` apuntando a un `mktemp -d` vacío, y comprueba que:
   `COMPOSER_AUTH` es JSON válido (`jq -e '."github-oauth"."github.com" == "ghp_falso.123+abc"'`), que el
   `COMPOSER_HOME` temporal sigue vacío y que nada de lo que el script imprime contiene `ghp_falso.123+abc`.
5. Imprime `auth OK` y sale 0 solo si todo pasa.

Rojo (antes de tocar los workflows; falla el punto 1):
`bash $S/verificar.sh ci-guardia-token-3 1 --rojo 'bash tools/ci/probar-auth-composer.sh'`

## Tarea 2 — aplicar el contrato en los tres workflows

Verificación:
- `bash $S/verificar.sh ci-guardia-token-3 2 'actionlint .github/workflows/ci.yml .github/workflows/generador.yml .github/workflows/integracion-nucleo.yml && bash tools/ci/probar-auth-composer.sh && bash tools/ci/probar-guardia-token.sh'`
- `bash $S/verificar.sh ci-guardia-token-3 2 '! git grep -n "composer config --global github-oauth" -- .github/workflows'`

Nota: `tools/ci/probar-guardia-token.sh` debe seguir en verde sin cambios (la guardia sigue en los mismos cuatro pasos).

## Tarea final

- `bash $S/verificar.sh ci-guardia-token-3 final 'actionlint .github/workflows/ci.yml .github/workflows/generador.yml .github/workflows/integracion-nucleo.yml && bash tools/ci/probar-auth-composer.sh && bash tools/ci/probar-guardia-token.sh && shellcheck tools/ci/probar-auth-composer.sh tools/ci/probar-guardia-token.sh'`
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` registrados con `verificar.sh … final`.
- Commits locales en español, sin atribución a IA. Sin push (va en PR después de #147).

## Fuera de alcance

- `desplegar.yml` y demás workflows, el despliegue, la config del CI del Xeon y el despachador, la rotación del token.

PLAN_LISTO
