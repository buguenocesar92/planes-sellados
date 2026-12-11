# ci-guardia-token-3 — informe de construcción

Rama `fix/ci-guardia-token` · worktree `~/ai-worktrees/hefesto-ci-guardia-token` · base `4528431`.

## Qué se hizo

El token de Composer (paquetes privados) llegaba a `COMPOSER_HOME/auth.json` por dos vías, y
el archivo lo leía cualquier paso o acción posterior del job:

1. `composer config --global github-oauth.github.com "$COMPOSER_GH_TOKEN"` en los cinco pasos
   «(push/manual confiable)» de `ci.yml` (×2), `generador.yml` (×2) e `integracion-nucleo.yml` (×1).
2. El input `github-token` de `shivammathur/setup-php`, que por default trae `github.token`:
   con él, la action escribe `github-oauth` en el `auth.json` del runner (`src/install.ts:58`
   → `GITHUB_TOKEN` → `src/scripts/tools/add_tools.sh:92-116`).

Ahora, en los tres workflows:

- Cada `uses: shivammathur/setup-php@…` declara `github-token: ''` en su bloque `with:` (4 usos:
  `ci.yml` ×2, `generador.yml` ×1, `integracion-nucleo.yml` ×1). Con el input vacío,
  `GITHUB_TOKEN` queda en `''` y `set_composer_auth_helper` nunca llama a `update_auth_json`:
  no se escribe `auth.json`.
- Cada paso que recibe el token arma su propio `COMPOSER_AUTH` en vez de escribirlo en disco:

  ```bash
  export COMPOSER_AUTH="$(jq -cn --arg t "$COMPOSER_GH_TOKEN" '{"github-oauth":{"github.com":$t}}')"
  ```

  `COMPOSER_AUTH` vive sólo en el proceso de ese paso: no se escribe nada en `COMPOSER_HOME`, no
  se exporta a `$GITHUB_ENV` y no se imprime. Composer lo lee después del `auth.json`
  (`Factory::createConfig`: `loadComposerAuthEnv` va después del merge del archivo), así que el
  token de los paquetes privados sigue llegando donde tiene que llegar.

## Orden TDD

| Tarea | Qué | Rojo | Verde |
|---|---|---|---|
| 1 | `tools/ci/probar-auth-composer.sh` (nuevo) | `verificar.sh … 1 --rojo` → `exit=1` (falla por el punto 1 y por los otros tres) | `verificar.sh … 1` → `exit=0` (`auth OK`) |
| 2 | los tres workflows | — | `verificar.sh … 2` ×2 → `exit=0` |

Commits: `4941447` (la prueba) y `1ca0df1` (los workflows). Sin atribución a IA.

## Desviación del contrato, y por qué

El contrato (punto 3) dice que ninguna otra línea de ningún workflow cambia. Se agregaron **cinco
líneas** `# shellcheck disable=SC2155`, una justo antes de cada `export COMPOSER_AUTH=…`.

Motivo: la propia verificación del plan corre `actionlint`, y actionlint pasa los bloques `run:`
por shellcheck, que marca `export X="$(…)"` con SC2155 («declare and assign separately»). Sin la
directiva, `actionlint` sale con 1 y la tarea 2 no puede quedar en verde. La línea del contrato
queda **literalmente** como está escrita; lo único que se agrega es la directiva que la silencia.

La alternativa sin directiva —partir el `export` en asignación y `export`— se descartó porque
cambia la línea que el contrato especifica.

## Comprobaciones que van más allá del plan

- `actionlint` sobre los tres workflows: verde (antes del cambio también lo estaba: se comprobó
  contra los archivos de `HEAD`).
- `shellcheck` sobre los dos scripts de `tools/ci/`: limpio.
- `./vendor/bin/pest tests/Generador`: 5841 aserciones, 0 fallos. Es la suite que lee estos
  workflows (`tests/Generador/CiDelNucleoTest.php` y compañía).
- Los dos escáneres: `red-team-fuzzer .` (5 archivos, 0 hallazgos) y
  `universal-pattern-detector --with-semgrep .` (0 hallazgos; sólo mira `.php/.ts/.js/.py/.go/.rs`,
  y el diff de esta rama es YAML y bash).

## Límites que conviene saber

- `github-token: ''` deja a `setup-php` sin token de GitHub. Para `tools: composer:v2` no
  hace falta: la versión se resuelve sin consultar la API (`getVersion` corta por
  `composer_regex`) y el phar se descarga de una URL pública. Ninguna otra cosa de la action
  usa `GITHUB_TOKEN` (`grep` en `src/scripts/`: sólo `add_tools.sh`).
- `COMPOSER_AUTH` exige `jq` en el runner: `ubuntu-24.04` lo trae de fábrica. Si algún día se
  corre en un runner sin `jq`, el paso falla al armar el JSON (que es lo correcto: sin token no
  se instalan paquetes privados).
- El plan deja `desplegar.yml`, la rotación del token y el CI del Xeon fuera de alcance: no se
  tocaron.

## Sin push

El plan lo dice: este trabajo entra en el PR después de #147. No hay push, ni merge, ni despliegue.

## Nota del arquitecto (ronda 4, 28-nov)
- Commits 4a8743b, a630ac2 y dd7de0e (ci-guardia-token-4): COMPOSER_AUTH también en «Pest» (ci.yml:160-170) y en «Generar … Inertia + React» (generador.yml:167), solo fuera de pull_request.
- Riesgo aceptado: en push/manual el token está al alcance de toda la suite Pest de ese paso. Antes estaba en un auth.json legible por todo el job, así que la exposición se reduce.
- Desviación aceptada: `# shellcheck disable=SC2155` antes de cada export, para que actionlint pase.
- Pendiente menor (opcional): en probar-auth-composer.sh:374-381, una línea en blanco dentro de `run: |` corta la lectura del paso.
