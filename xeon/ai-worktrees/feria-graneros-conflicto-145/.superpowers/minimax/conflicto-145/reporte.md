# conflicto-145 — merge de develop en la rama del PR de Sentry

Repo: `muni-graneros/feria-graneros`. Worktree: `/home/cesar/ai-worktrees/feria-graneros-conflicto-145`, rama
`bugfix/claude-sentry-enteros-20261123`. Todo se corrió desde la raíz del worktree.

## Qué se hizo

Merge de `DEV` (SHA fijado `514581a34ecbf213f12df23fed1d41bd09327143`) sobre `OLD`
(`f51a655a77b80b8611633bb0a26842da4657757e`), con `--no-commit --no-ff` y **sin rebase**.

- `git fetch origin` previo: `origin/develop` ya apuntaba exactamente a `DEV`, así que no hubo
  desactualización que anotar.
- Los conflictos fueron exactamente los dos previstos:
  `CHANGELOG.md` y `tests/Unit/ConfigEnvVaciaTest.php`. El resto se fusionó solo
  (`config/queue.php`, `composer.lock`, `.github/workflows/ci.yml`, assets de Filament 5.12 en `public/`,
  `tests/Unit/CiSinTokenEnDiscoTest.php`, `tests/Unit/ClaveDeTemaDelPanelEnE2eTest.php`, `e2e/`).
- Resolución **sin editar a mano**: los dos archivos se escribieron con la salida de
  `resolucion.sh` (que lee solo objetos git por SHA). Resultado: los dos `describe` quedan como
  bloques hermanos en el test —primero el de Sentry del PR, después el de `*_QUEUE_RETRY_AFTER` de
  develop— y en el CHANGELOG la entrada de Configuración del PR antes que la de Corrección de
  develop. Ninguna aserción cambió.
- Commit: `88d94ec` — `merge: integra develop en la corrección de enteros de Sentry`. Sin
  `Co-Authored-By` ni atribución a IA. **Sin push** (queda para el orquestador, según el plan).

## Entorno de verificación

Se usó el carril del arquitecto (`.superpowers/minimax/conflicto-145/ci-php.sh`): PHP 8.5.13 y
Composer 2.11.3 sobre la imagen `ci-php85-conflictos:8.5.13`, con MariaDB 11 y Redis 7 efímeros en
red propia, sin puertos publicados. Instalación con el comando exacto del job `tests`
(`composer install --no-progress --prefer-dist --optimize-autoloader`, con scripts). El token de la
cuenta `muni-graneros` se obtuvo (1 s) y se pasó **solo en línea** en esa orden, por nombre, sin
`export` y sin escribirlo a disco; ningún otro subcomando lo recibió. `composer.json` y
`composer.lock` quedaron sin tocar: son los de `DEV`.

## Verificaciones (todas en verde, `verificacion.txt`)

Las 14 de la Tarea 1 y la final, con salida 0 y sin bloques rojos:

| # | Verificación | Resultado |
|---|---|---|
| 1 | Resolución byte a byte contra `resolucion.sh` | exit 0 |
| 2 | Sin marcadores en todo el árbol; `diff --cached --check` | exit 0 |
| 3 | La instalación no tocó lo versionado ni dejó archivos nuevos | exit 0 |
| 4 | `composer check-platform-reqs` (PHP 8.5.13) | exit 0 |
| 5 | Candados dirigidos (73 tests, 321 aserciones) | exit 0 |
| 6 | `migrate --env=testing --force` | exit 0 |
| 7 | `shield:generate --all --option=permissions --panel=feria` (0 policies, 118 permisos) | exit 0 |
| 8 | `db:seed --env=testing --force` | exit 0 |
| 9 | `db:seed --class=SnapshotSeeder` | exit 0 |
| 10 | Suite Pest completa: **928 passed**, 15 skipped, 5173 aserciones | exit 0 |
| 11 | PHPStan nivel 8 (`--memory-limit=1G`): sin errores | exit 0 |
| 12 | `pint --test` (el del CI): 461 archivos | exit 0 |
| 13 | `pint --dirty --format agent` sin cambios resultantes | exit 0 |
| 14 | `composer audit --no-dev`: sin avisos | exit 0 |
| final | `verificar_merge.sh`: **fallas=0** (15 chequeos) | exit 0 |

Los 15 `skipped` de la suite completa son los que ya traía el repo; los dos `describe` fusionados no
tienen ninguno (`verificar_merge.sh` lo comprueba aparte).

Escáneres estáticos sobre el diff contra `DEV`: `red-team-fuzzer .` → 0 ALTO / 0 MEDIO, y
`universal-pattern-detector --with-semgrep .` → 0 ALTO / 0 MEDIO / 0 BAJO. Los dos salen 0. No
prueban ausencia de vulnerabilidades.

## Qué NO se corrió localmente (queda para el CI)

- «Prueba de arranque de Redis (ACL real)» (`tests/compose/redis-arranque.sh`): levanta el servicio
  `redis` del compose; no es Pest y no se ejecuta en el Xeon fuera del CI.
- Job `seguridad` (Trivy), job de Playwright E2E y job de imagen de producción.

## Estado final

`HEAD` = `88d94ec`, dos padres (`HEAD^1` = `f51a655`, `HEAD^2` = `514581a`), árbol limpio sin no
rastreados. `git diff --name-only DEV HEAD` da exactamente los 5 archivos del PR. Los tres que
develop no tocó son idénticos al PR; los dos resueltos son idénticos a `resolucion.sh`. El carril de
contenedores quedó bajado.

No hubo bloqueos: no existe `bloqueo.md`.
