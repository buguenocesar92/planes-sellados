# Plan ci-guardia-token-4 — COMPOSER_AUTH también donde se resuelven los repositorios privados fuera de la instalación

Worktree `~/ai-worktrees/hefesto-ci-guardia-token` · rama `fix/ci-guardia-token` · base: HEAD actual.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico (revisión 2 de ci-guardia-token-3, Opus: CAMBIOS)

`ci-guardia-token-3` quitó el `auth.json` global (bien), pero dos pasos de `push`/manual lo usaban sin declararlo:

1. `.github/workflows/generador.yml` paso «Generar un proyecto hefesto (…) con la consola Inertia + React» (`:167-177`):
   en `push` corre `php bin/scaffold new … --frontend=inertia-react --shared=hefesto`, que ejecuta
   `composer update … --no-install` (`tools/aplicar-frontend-inertia-react.php:530-534`) contra los vcs privados
   `hefesto-laravel-{shared,ui,candados}` (`composer.json:99-112`). Sin credenciales, el job `generado` falla en cada
   `push`/manual. (En PR usa `astro-react` y no necesita token: no cambia.)
2. `.github/workflows/ci.yml` paso «Pest» (`:160-161`): `tests/Generador/Nucleo/ComandoNewTest.php:450-459` sondea los
   vcs privados con `composer show --all` (Symfony Process hereda el entorno) y, si falla, `markTestSkipped`. Sin
   credenciales, en `push` ese test se salta en silencio y `main` deja de probar la sincronización de locks.
3. Menor (aceptado por el arquitecto): `ci-guardia-token-3` agregó `# shellcheck disable=SC2155` antes de cada
   `export COMPOSER_AUTH=…` para que `actionlint` pase. Se acepta y se anota en `reporte.md`.

Decisión del arquitecto para (2): opción (a) — el paso Pest recibe el token SOLO fuera de `pull_request` (código de
la rama `main`/manual, confiable; mismo nivel de confianza que el paso de instalación, donde ya corren plugins de
Composer). En `pull_request` sigue sin token.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es el mismo bloque de configuración en dos pasos más.

## Contrato

En cada uno de los dos pasos de arriba:
- `env:` agrega `COMPOSER_GH_TOKEN: ${{ github.event_name != 'pull_request' && secrets.COMPOSER_GH_TOKEN || '' }}`
  (si el paso no tiene `env:`, se crea).
- Al inicio del `run:` (en `generador.yml`, dentro de la rama que NO es `pull_request`, antes de `php bin/scaffold new`;
  en `ci.yml`, antes de `./vendor/bin/pest`), con la misma forma que los pasos de instalación (incluida la directiva
  SC2155 si `actionlint` la exige):
  ```bash
  if [ -n "$COMPOSER_GH_TOKEN" ]; then
      # shellcheck disable=SC2155
      export COMPOSER_AUTH="$(jq -cn --arg t "$COMPOSER_GH_TOKEN" '{"github-oauth":{"github.com":$t}}')"
  fi
  ```
  En `ci.yml` el `run:` del paso Pest pasa a ser un bloque `run: |`.
- Nada más cambia.

## Tarea 1 — la prueba detecta los dos huecos (rojo primero)

Extender `tools/ci/probar-auth-composer.sh`:
- Nuevo chequeo: todo paso cuyo `run:` contenga `bin/scaffold new` y `inertia-react`, y el paso cuyo `run:` contenga
  `./vendor/bin/pest` en el job de la raíz de `ci.yml` (no el de `packages/hefesto-php`), deben declarar
  `COMPOSER_GH_TOKEN: ${{ github.event_name != 'pull_request' && secrets.COMPOSER_GH_TOKEN || '' }}` y contener una línea
  `export COMPOSER_AUTH="$(jq -cn --arg t "$COMPOSER_GH_TOKEN"`. Si falta, salida 1 con archivo:línea.
- El chequeo 3 actual (número de `export COMPOSER_AUTH` = número de pasos con el secreto) cuenta también las
  declaraciones condicionales `secrets.COMPOSER_GH_TOKEN || ''`, de modo que siga cuadrando.
- Los chequeos 1, 2, 4 y 5 actuales no cambian.

Rojo: `bash $S/verificar.sh ci-guardia-token-4 1 --rojo 'bash tools/ci/probar-auth-composer.sh'`

## Tarea 2 — aplicar el contrato

Verificación:
- `bash $S/verificar.sh ci-guardia-token-4 2 'actionlint .github/workflows/ci.yml .github/workflows/generador.yml .github/workflows/integracion-nucleo.yml && bash tools/ci/probar-auth-composer.sh && bash tools/ci/probar-guardia-token.sh'`

## Tarea final

- `bash $S/verificar.sh ci-guardia-token-4 final 'actionlint .github/workflows/ci.yml .github/workflows/generador.yml .github/workflows/integracion-nucleo.yml && bash tools/ci/probar-auth-composer.sh && bash tools/ci/probar-guardia-token.sh && shellcheck tools/ci/probar-auth-composer.sh tools/ci/probar-guardia-token.sh'`
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` registrados con `verificar.sh … final`.
- `reporte.md` anota la directiva SC2155 de la ronda 3 como desviación aceptada.
- Commits locales en español, sin atribución a IA. Sin push.

## Fuera de alcance

- Los pasos de `pull_request` (siguen sin token), `desplegar.yml`, otros workflows, la config del CI del Xeon.
- `ComandoNewTest.php` y el generador (no cambian).

PLAN_LISTO
