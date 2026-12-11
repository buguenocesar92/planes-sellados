# conflicto-145 — feria-graneros PR #145 contra develop

Repo: `muni-graneros/feria-graneros`. Worktree: `/home/cesar/ai-worktrees/feria-graneros-conflicto-145`, rama
`bugfix/claude-sentry-enteros-20261123`. Todo se corre desde la raíz del worktree.

## Constantes (fijadas por el arquitecto el 29-nov tras `fetch`; no se recalculan)

| Nombre | SHA | Qué es |
|---|---|---|
| `OLD` | `f51a655a77b80b8611633bb0a26842da4657757e` | cabeza del PR (local = `origin/bugfix/claude-sentry-enteros-20261123`) |
| `DEV` | `514581a34ecbf213f12df23fed1d41bd09327143` | `origin/develop` tras el fetch (Merge PR #155); 16 commits que el PR no tiene |
| `MB`  | `c3d5fe15183a2891b66648d2243cd74d680caf01` | base común |

Se fusiona **el SHA `DEV`**, nunca la referencia móvil `origin/develop`.

- `V=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh` (en los comandos va siempre la
  ruta absoluta, no la variable). `P=.superpowers/minimax/conflicto-145` (ídem: ruta literal).
- Varios comandos de verificación llevan comillas simples: pasarlos a `verificar.sh` con un heredoc literal,
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh conflicto-145 1 "$(cat <<'CMD'`
  ⏎ `<comando tal cual>` ⏎ `CMD` ⏎ `)"`, sin reescribirlos.
- Git siempre con `-c core.fsmonitor=`. Lo pesado por `/home/cesar/bin/carga-segura <nombre> -- <cmd>`, de a uno.
- GitHub: `GH_TOKEN="$(gh auth token --user muni-graneros)" gh … -R muni-graneros/feria-graneros` (nunca `gh auth switch`).
- Herramientas que dejó el arquitecto en `.superpowers/minimax/conflicto-145/` (probadas; el constructor **no** las edita):
  - `ci-php.sh` — entorno equivalente al job `tests` de `.github/workflows/ci.yml` de `DEV`: imagen
    `ci-php85-conflictos:8.5.13` (runtime de producción `muni-php-runtime:1.13.6-php8.5`, PHP 8.5.13 con
    `pdo_mysql, pcntl, opcache, redis, zip, gd, intl` + git + Composer 2.11.3; receta en
    `/home/cesar/.cache/ci-composer/Dockerfile.ci-php85`). PHP 8.5.13 y Composer 2.11.3 son exactamente lo que
    `setup-php` instaló en el run 46258806408 de develop (29-nov). El host tiene PHP 8.4.28 y Composer 2.8.9: no se
    usan. `arriba`/`abajo` levantan y borran MariaDB 11 + Redis 7 (efímeros, red docker propia, sin puertos
    publicados, contraseña aleatoria por corrida); `composer …` pasa `COMPOSER_AUTH` solo si viene en esa llamada;
    cualquier otro comando corre sin `COMPOSER_AUTH`.
  - `resolucion.sh <archivo>` — imprime el contenido exacto resuelto de cada archivo en conflicto (lee solo objetos
    git por SHA; aborta con 3 si la forma del conflicto cambió).
  - `verificar_merge.sh` — aceptación final del merge (padres, archivos, contenido, marcadores, mensaje).

## Diagnóstico

`git merge-tree --write-tree OLD DEV` (sin tocar el árbol): dos conflictos de contenido, ambos «los dos lados
insertaron en el mismo punto». El resto (`config/queue.php`, `composer.lock`, `.github/workflows/ci.yml`, assets de
Filament 5.12 en `public/`, `tests/Unit/CiSinTokenEnDiscoTest.php`, `tests/Unit/ClaveDeTemaDelPanelEnE2eTest.php`,
`e2e/`) se fusiona solo. Develop no toca `composer.json`, `app/Support/VariableDeEntorno.php`, `config/sentry.php`
ni `tests/Unit/VariableDeEntornoTest.php`.

1. `CHANGELOG.md` — bajo `## Sin publicar` (línea 4 de `MB`) cada lado inserta 4 líneas: el PR
   `### 2026-11-23 · Configuración` + viñeta de `SENTRY_ORG_ID`/`SENTRY_LOG_FLUSH_THRESHOLD`; develop (`02448df`)
   `### 2026-11-23 · Corrección` + viñeta de `*_QUEUE_RETRY_AFTER`. Independientes.
2. `tests/Unit/ConfigEnvVaciaTest.php` — `MB` termina en la línea 281 (`});`); cada lado agrega 26 líneas al final
   (línea en blanco + un `describe` con sus dos cierres `    });` / `});`): el PR el `describe('SENTRY_ORG_ID y
   SENTRY_LOG_FLUSH_THRESHOLD', …)` y develop (`5b7b398`) el `describe('DB_QUEUE_RETRY_AFTER,
   BEANSTALKD_QUEUE_RETRY_AFTER y REDIS_QUEUE_RETRY_AFTER', …)`. Git ve como comunes los dos cierres finales y por eso
   choca. Resultado: los dos `describe` como bloques hermanos, primero el del PR y después el de develop, cada uno
   completo con sus propios cierres. Ninguna aserción cambia.

Sin choque semántico: `enteroPositivoONulo()` (PR) se apoya en `entero()` y convive con `enteroPositivo()`, que ya
está en `MB`. El arquitecto simuló el merge completo en un clon `--shared` desechable: `resolucion.sh` produce
archivos sin marcadores, `php -l` limpio, y `verificar_merge.sh` sale 0 con todos los chequeos en `OK`.

## Patrones de diseño (Refactoring Guru)

**No.** El cambio es de dependencias, resolución de merge o ajuste de tests a la API real del paquete; no introduce clases ni colaboraciones nuevas que diseñar.

## Tarea 1 — Merge de DEV con resolución

1. **Precondiciones (si alguna falla: detenerse y reportar; no `merge --abort`, no `checkout`, no `reset`, no
   `stash`).**
   `/home/cesar/Dev/scripts/sesion estado .` (informativo) y luego:
   `test "$(git -c core.fsmonitor= rev-parse HEAD)" = f51a655a77b80b8611633bb0a26842da4657757e && ! test -e "$(git -c core.fsmonitor= rev-parse --git-path MERGE_HEAD)" && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all)" && ! test -e .env`
   (`.superpowers/` está ignorado y no aparece en `status`.)
2. **Fetch y comprobación de DEV**:
   `git -c core.fsmonitor= -c url.git@github-graneros:.insteadOf=https://github.com/ fetch origin` y
   `git -c core.fsmonitor= cat-file -e 514581a34ecbf213f12df23fed1d41bd09327143^{commit}`. Si
   `git rev-parse origin/develop` ya no es `DEV`, se sigue igual con `DEV` y se anota en el reporte (el orquestador
   decide si hace falta otra ronda).
3. **Merge del SHA fijado** (prohibido rebase):
   `git -c core.fsmonitor= merge --no-commit --no-ff 514581a34ecbf213f12df23fed1d41bd09327143`.
   Los conflictos tienen que ser exactamente estos dos:
   `test "$(git -c core.fsmonitor= diff --name-only --diff-filter=U | LC_ALL=C sort | tr '\n' ' ')" = "CHANGELOG.md tests/Unit/ConfigEnvVaciaTest.php "`.
   Si no, `git -c core.fsmonitor= merge --abort` (el árbol estaba limpio en el paso 1, así que no se pierde nada) y
   reportar.
4. **Resolución** (no se edita a mano):
   `bash .superpowers/minimax/conflicto-145/resolucion.sh CHANGELOG.md > CHANGELOG.md.res && mv CHANGELOG.md.res CHANGELOG.md`
   `bash .superpowers/minimax/conflicto-145/resolucion.sh tests/Unit/ConfigEnvVaciaTest.php > tests/Unit/ConfigEnvVaciaTest.php.res && mv tests/Unit/ConfigEnvVaciaTest.php.res tests/Unit/ConfigEnvVaciaTest.php`
   Si `resolucion.sh` sale distinto de 0, detenerse y reportar. Luego
   `git -c core.fsmonitor= add CHANGELOG.md tests/Unit/ConfigEnvVaciaTest.php`.
5. **Entorno equivalente al CI** (`vendor/`, `bootstrap/cache/` están ignorados; no se crea `.env`: feria usa el
   `.env.testing` versionado y `--env=testing`, como el CI):
   `/home/cesar/bin/carga-segura f145-arriba -- bash .superpowers/minimax/conflicto-145/ci-php.sh arriba`
   Instalación con el mismo comando del paso «Install Composer Dependencies» (con scripts: `package:discover` y
   `filament:upgrade` corren como en el CI; `post-install-cmd` no toca git porque en un worktree `.git` es archivo).
   El token va **solo en línea** en esta orden, nunca `export`, nunca impreso, nunca a archivo:
   `COMPOSER_AUTH="$(printf '{"github-oauth":{"github.com":"%s"}}' "$(gh auth token --user muni-graneros)")" /home/cesar/bin/carga-segura f145-install -- bash .superpowers/minimax/conflicto-145/ci-php.sh composer install --no-progress --prefer-dist --optimize-autoloader`
   Sin `--ignore-platform-reqs` ni `--no-scripts`. Si falla por plataforma o por un aviso de seguridad, detenerse y
   reportar (no se fuerza).
6. Verificación de la Tarea 1 (abajo) en verde, en orden.
7. **Commit del merge** (solo si todo lo anterior está en verde):
   `/home/cesar/bin/carga-segura f145-commit -- git -c core.fsmonitor= commit -m "merge: integra develop en la corrección de enteros de Sentry" -m "Conflictos en CHANGELOG y ConfigEnvVaciaTest: se conservan la entrada y el candado de Sentry del PR y los de retry_after de develop."`
   Sin `Co-Authored-By` ni ninguna atribución a IA. Sin push (lo hace el orquestador).
8. Verificación final (abajo) y después
   `bash .superpowers/minimax/conflicto-145/ci-php.sh abajo`.

### Verificación Tarea 1

Cada una con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh conflicto-145 1 '<cmd>'`
desde la raíz del worktree, en este orden (las de base de datos preparan el esquema igual que el CI antes de Pest):

1. Resolución exacta: `cmp CHANGELOG.md <(bash .superpowers/minimax/conflicto-145/resolucion.sh CHANGELOG.md) && cmp tests/Unit/ConfigEnvVaciaTest.php <(bash .superpowers/minimax/conflicto-145/resolucion.sh tests/Unit/ConfigEnvVaciaTest.php)` → exit 0.
2. Sin conflictos en ningún archivo: `test -z "$(git -c core.fsmonitor= ls-files -u)" && ! git -c core.fsmonitor= grep -n -E '^(<<<<<<<|>>>>>>>|\|\|\|\|\|\|\|)( |$)|^=======$' && git -c core.fsmonitor= diff --cached --check 514581a34ecbf213f12df23fed1d41bd09327143` → exit 0.
   (Variante estricta de la regex común `^(<<<<<<<|=======|>>>>>>>|\|\|\|\|\|\|\|)`: exige fin de línea o espacio
   tras el marcador, que es como Git los escribe. Con la regex común, `DEV` ya da 0 coincidencias en feria, así que en
   este repo ambas son equivalentes.)
3. La instalación no tocó nada versionado ni dejó archivos nuevos: `git -c core.fsmonitor= diff --quiet && test -z "$(git -c core.fsmonitor= ls-files --others --exclude-standard)" && ! test -e .env` → exit 0.
4. `bash .superpowers/minimax/conflicto-145/ci-php.sh composer check-platform-reqs` → exit 0.
5. Candados dirigidos (los del PR y los nuevos de develop): `/home/cesar/bin/carga-segura f145-foco -- bash .superpowers/minimax/conflicto-145/ci-php.sh php artisan test --env=testing tests/Unit/ConfigEnvVaciaTest.php tests/Unit/VariableDeEntornoTest.php tests/Unit/CiSinTokenEnDiscoTest.php tests/Unit/ClaveDeTemaDelPanelEnE2eTest.php` → exit 0; la salida incluye los tests de `SENTRY_ORG_ID` y de `DB_QUEUE_RETRY_AFTER` y ninguno sale `skipped`/`todo`.
6. `/home/cesar/bin/carga-segura f145-migrate -- bash .superpowers/minimax/conflicto-145/ci-php.sh php artisan migrate --env=testing --force` → exit 0.
7. `/home/cesar/bin/carga-segura f145-shield -- bash .superpowers/minimax/conflicto-145/ci-php.sh php artisan shield:generate --all --option=permissions --panel=feria --no-interaction --env=testing` → exit 0.
8. `/home/cesar/bin/carga-segura f145-seed -- bash .superpowers/minimax/conflicto-145/ci-php.sh php artisan db:seed --env=testing --force` → exit 0.
9. `/home/cesar/bin/carga-segura f145-snapshot -- bash .superpowers/minimax/conflicto-145/ci-php.sh php artisan db:seed --class=SnapshotSeeder --env=testing --force` → exit 0.
10. Suite Pest completa, el mismo comando del paso «Run Pest Tests»: `/home/cesar/bin/carga-segura f145-pest -- bash .superpowers/minimax/conflicto-145/ci-php.sh php artisan test --env=testing` → exit 0.
11. PHPStan nivel 8, comando del CI: `/home/cesar/bin/carga-segura f145-stan -- bash .superpowers/minimax/conflicto-145/ci-php.sh ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` → exit 0.
12. Pint del CI: `/home/cesar/bin/carga-segura f145-pint -- bash .superpowers/minimax/conflicto-145/ci-php.sh ./vendor/bin/pint --test` → exit 0.
13. Pint del `CLAUDE.md` del repo (`vendor/bin/pint --dirty --format agent`) sin cambios resultantes: `bash .superpowers/minimax/conflicto-145/ci-php.sh ./vendor/bin/pint --dirty --format agent && git -c core.fsmonitor= diff --quiet` → exit 0. Si Pint reformatea algo, detenerse y reportar (no se commitea formato sobre archivos de develop).
14. Auditoría del CI: `bash .superpowers/minimax/conflicto-145/ci-php.sh composer audit --no-dev --format=plain` → exit 0.

**Qué NO se corre localmente (queda para el CI, y se dice así en el reporte):** el paso «Prueba de arranque de Redis
(ACL real)» (`tests/compose/redis-arranque.sh`, levanta el servicio `redis` del compose: no es Pest y no se ejecuta
en el Xeon fuera del CI), el job `seguridad` (Trivy), el job Playwright E2E y el job de imagen de producción. La
suite Pest sí corre completa, contra MariaDB 11 y Redis 7 reales.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh conflicto-145 final '<cmd>'`:

1. `bash .superpowers/minimax/conflicto-145/verificar_merge.sh` → exit 0 y `fallas=0`. Comprueba: `HEAD` con dos
   padres, `HEAD^1 = OLD`, `HEAD^2 = DEV`; árbol limpio incluyendo no rastreados; índice sin entradas sin fusionar;
   `git diff --name-only DEV HEAD` = exactamente los 5 archivos del PR (`CHANGELOG.md`,
   `app/Support/VariableDeEntorno.php`, `config/sentry.php`, `tests/Unit/ConfigEnvVaciaTest.php`,
   `tests/Unit/VariableDeEntornoTest.php`); los tres que develop no tocó, idénticos a `OLD`; los dos resueltos,
   byte a byte iguales a `resolucion.sh`; sin marcadores en todo el árbol de `HEAD`; `git diff --check DEV HEAD`
   limpio; mensaje sin `Co-Authored-By` ni atribución a IA; sin `skip`/`todo` en `ConfigEnvVaciaTest`.

## Fuera de alcance

- Cambiar lógica de `VariableDeEntorno`, `config/sentry.php`, `config/queue.php` o cualquier aserción.
- `composer update`, tocar `composer.json`/`composer.lock` (el merge trae el lock de develop tal cual; la
  verificación final exige que no difiera de `DEV`).
- Editar `ci-php.sh`, `resolucion.sh` o `verificar_merge.sh`. Si fallan por un motivo del entorno, se reporta.
- Rebase, `push`, `push --force`, PR, merge a develop: no en este plan.
- Ningún archivo bajo `~/.claude`, la skill ni `.superpowers/` salvo `conflicto-145/`.

## Respuesta a la crítica

Correcciones comunes pedidas por César (a–h), aplicadas: (a) `DEV` fijado tras fetch y fusionado por SHA; líneas
recalculadas contra él. (b) sin `--ignore-platform-reqs` ni `--no-scripts`; PHP 8.5.13 + Composer 2.11.3, los del
CI según su log; ya no se llama «Composer del CI» a una imagen arbitraria. (c) `COMPOSER_AUTH` solo en línea en la
orden composer, nunca `export`; `ci-php.sh` lo pasa por nombre y únicamente al subcomando `composer`. (d)
precondición que aborta; sin `checkout --`, sin `cp .env.example .env` (feria usa `.env.testing`). (e) marcadores en
todo el árbol. (f) `verificar_merge.sh`. (g) Pest completo con MariaDB y Redis reales, PHPStan 8, Pint del CI y del
`CLAUDE.md`, candados nuevos de develop. (h) no aplica `lock_igual`: el PR no toca el lock; la verificación final
exige que `composer.lock` y `composer.json` sean los de `DEV` (no figuran en el diff contra `DEV`), y la instalación
corre con scripts, así que `package:discover` ya ocurre.

1. **Referencia de develop desactualizada** — aplicada: `DEV = 514581a`, merge por SHA, `HEAD^2 = DEV` en la
   aceptación.
2. **Líneas 333-334 inexistentes** — aplicada: el diagnóstico describe la estructura (MB termina en 281, cada lado
   agrega 26 líneas) y la resolución la produce `resolucion.sh` desde objetos fijados, sin números de línea del
   archivo con marcadores.
3. **No se demuestra que se conservan las aserciones** — aplicada: comparación byte a byte contra la resolución
   esperada (verificación 1 y final), rechazo de `skip`/`todo`, `git diff --check`.
4. **Búsqueda de conflictos estrecha** — aplicada: `ls-files -u`, `git grep` en todo el árbol y `diff --check`.
5. **La instalación no replica el CI** — aplicada: PHP 8.5.13 con las extensiones del job, Composer 2.11.3, mismo
   comando con scripts, `check-platform-reqs`.
6. **«Si algún test lo pide» ambiguo** — aplicada: se elimina; no se crea `.env` y se usa `--env=testing` como el CI;
   el bootstrap ve `graneros_test`.
7. **No se corre `CiSinTokenEnDiscoTest`** — aplicada: va en los candados dirigidos (junto con
   `ClaveDeTemaDelPanelEnE2eTest`) y además corre la suite completa.
8. **Secreto exportado** — aplicada: asignación en línea solo para esa orden; nada que `unset`.
9. **Padres del merge** — aplicada: `HEAD^1 = OLD` y `HEAD^2 = DEV` en `verificar_merge.sh`.

> Crítica del plan (29-nov): codex con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
