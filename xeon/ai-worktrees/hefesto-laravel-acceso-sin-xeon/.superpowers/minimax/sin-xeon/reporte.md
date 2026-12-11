# sin-xeon — informe del constructor (MiniMax)

Repo `Hefesto-spa/hefesto-laravel-acceso`, rama `ci/sin-xeon` (worktree `hefesto-laravel-acceso-sin-xeon`).
Base `49e50291d8be2fb4910db3dafcecbfd112b9071b`. Commit único: `370353d730c19498c91857368671d8fb34ee53a6`.

## Qué se implementó (Tarea 1 del plan)

- `.github/workflows/ci.yml`: los dos jobs (`test` y `test-mariadb`) quedan con `runs-on: ubuntu-24.04` fijo; se
  fueron el conmutador `RUNNER_CI` y las dos líneas de comentario que lo explicaban. Se agrega el job agregador
  `ci-listo` (nombre visible **CI listo**), con `if: always()`, `needs: [test, test-mariadb]`, `timeout-minutes: 5`,
  `permissions: {}` y un único paso que corre el paso canónico sobre `RESULTADOS` (`join(needs.*.result, ' ')`):
  pasa con `success`/`skipped` y corta con `::error::` ante cualquier otro resultado.
- `tests/CiSinXeonTest.php` (nuevo): 9 pruebas (5 `it`, dos con dataset) que fijan la política del CI.

El sha256 del `ci.yml` resultante es `0fc85c50c8b01c71045dff2e30c1edaa26435642b83b71d2cd1f98e39ce1de5a`, idéntico al
que el arquitecto calculó sobre la base: el archivo es byte a byte el que el plan pedía.

## Verificaciones (todas en `verificacion.txt`, con su código real)

| # | Qué | exit |
|---|---|---|
| 1 | Rojo TDD: `tests/CiSinXeonTest.php` contra el `ci.yml` viejo → `Tests: 8 failed, 1 passed` | 1 (esperado en rojo) |
| 1 | Verde: `CiSinXeonTest` + `CiTest` (10 pruebas), `pint --test`, sha256, `actionlint`, sin `RUNNER_CI`/`xeon-ci`/`self-hosted` en `.github` | 0 |
| 1 | Alcance: 1 commit sobre la base, 2 archivos exactos, mensaje exacto, árbol limpio | 0 |
| final | Precondiciones de las herramientas | 0 |
| final | `actionlint` | 0 |
| final | `gitleaks git --redact` sobre el rango del commit | 0 |
| final | `red-team-fuzzer .` → 0 ALTO, 0 MEDIO | 0 |
| final | `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO, 0 BAJO | 0 |
| final | Rango de commits, `.superpowers` sin tocar, árbol limpio, sin atribución a IA | 0 |
| final | Convivencia de archivos de prueba (`CiSinXeonTest`, `CiTest`, `CableadoTest`, `ReadmeTest`, `MotorDePruebaTest`): 22 pruebas en verde | 0 |

## Desviaciones

Ninguna respecto del plan. Dos notas de ejecución:

1. El bloque YAML del job `ci-listo` que el plan muestra dentro de una viñeta está indentado dos espacios de más
   por el marcado del propio plan; se copyió a `ci.yml` con la indentación real de dos espacios que el texto del
   plan exige («dos espacios de indentación como los demás»). La primera transcripción, con cuatro, rompía el
   YAML y daba un sha256 distinto del esperado; el sha256 esperado confirmó cuál es la correcta.
2. `carga-segura` está en la lista de prohibiciones del constructor, así que los dos escáneres se corrieron
   directamente (mismos comandos, sin el envoltorio). El resto de la «verificación final» del plan es del
   arquitecto.

## Lo que queda pendiente (no lo hace el constructor)

- Push de `ci/sin-xeon` y PR a `develop` (prohibido al constructor).
- Suite completa, PHPStan nivel 8, `pint --test` y `bats tests/githooks` por el arquitecto con `carga-segura`;
  `composer test:mariadb` (Docker) y el job `test-mariadb` quedan para GitHub.
- Comprobación remota de que el check `CI listo` existe y sale en `pass` en el PR.
- El ruleset de la organización, que debe exigir ese check, lo ajusta Brain.
