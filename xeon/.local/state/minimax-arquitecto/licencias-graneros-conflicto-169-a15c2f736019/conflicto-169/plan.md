# conflicto-169 — licencias-graneros PR #169 contra develop

Repo: `muni-graneros/licencias-graneros`. Worktree: `/home/cesar/ai-worktrees/licencias-graneros-conflicto-169`,
rama `bugfix/claude-primario-aa-20261123`. Todo se corre desde la raíz del worktree.

## Constantes (fijadas por el arquitecto el 29-nov tras `fetch`; no se recalculan)

| Nombre | SHA | Qué es |
|---|---|---|
| `OLD` | `e4ba411225cde04bd5573d31d611cd6b5d80b688` | cabeza del PR (local = `origin/bugfix/claude-primario-aa-20261123`) |
| `DEV` | `01423a62f80315cf6bef94cf412647e9df99687b` | `origin/develop` tras el fetch; 12 commits que el PR no tiene |
| `MB`  | `b7dc90d5b353c5f92a25e839a6f5601fc80e8b58` | base común |

Se fusiona **el SHA `DEV`**, nunca la referencia móvil `origin/develop`.

- `verificar.sh` va siempre con ruta absoluta:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh conflicto-169 <N|final> '<cmd>'`.
  Los comandos con comillas simples se pasan con heredoc literal: `… conflicto-169 1 "$(cat <<'CMD'` ⏎ `<comando tal
  cual>` ⏎ `CMD` ⏎ `)"`, sin reescribirlos.
- Git siempre con `-c core.fsmonitor=`. Lo pesado por `/home/cesar/bin/carga-segura <nombre> -- <cmd>`, de a uno.
- GitHub: `GH_TOKEN="$(gh auth token --user muni-graneros)" gh … -R muni-graneros/licencias-graneros` (nunca `gh auth switch`).
- Herramientas que dejó el arquitecto en `.superpowers/minimax/conflicto-169/` (probadas; el constructor **no** las edita):
  - `ci-php.sh` — entorno equivalente al job `tests` de `.github/workflows/ci.yml` de `DEV`: imagen
    `ci-php85-conflictos:8.5.13` (runtime de producción `muni-php-runtime:1.13.6-php8.5`, PHP 8.5.13 con las
    extensiones del job `pdo_mysql, redis, gd, intl, zip, pcntl, bcmath, opcache` + git + Composer 2.11.3; receta en
    `/home/cesar/.cache/ci-composer/Dockerfile.ci-php85`). PHP 8.5.13 y Composer 2.11.3 son lo que `setup-php`
    (`php-version: '8.5'`, `tools: composer:v2`) instaló el 29-nov en los runs de develop (run 46258806408 de
    feria-graneros, mismo workflow municipal). El host (PHP 8.4.28, Composer 2.8.9) no se usa. `arriba`/`abajo`
    levantan y borran MariaDB 11, Redis 7 y Typesense 30.2 (los tres `services:` del job; efímeros, red docker
    propia, sin puertos publicados, contraseña de BD aleatoria). Pasa las variables `env:` del job
    (`DB_CONNECTION=mariadb`, `SCOUT_DRIVER=typesense`, `OCR_REMOTO_ENABLED=false`, `MFA_ENABLED=false`, …) apuntando
    a esos contenedores. `composer …` pasa `COMPOSER_AUTH` solo si viene en esa llamada; ningún otro comando lo recibe.
  - `resolucion.sh CHANGELOG.md` — imprime el CHANGELOG resuelto exacto (lee solo objetos git por SHA; sale 3 si la
    forma del conflicto cambió).
  - `verificar_merge.sh` — aceptación final del merge.

## Diagnóstico

`git merge-tree --write-tree OLD DEV` (sin tocar el árbol): **un** conflicto. Develop trae Sentry
(`config/sentry.php`, `app/Support/EnteroDeEntorno.php`, `tests/Unit/EnteroDeEntornoTest.php`,
`tests/Unit/ConfigEnvVaciaTest.php`), el token de Composer por `COMPOSER_AUTH` (`ci.yml`, `cd.yml`,
`tests/Unit/CiSinTokenEnDiscoTest.php`), `composer.lock` (symfony/league-csv y menores #162, Filament 5.12) y los
assets de Filament 5.12 en `public/`; todo se fusiona solo. Develop no toca `composer.json`,
`app/Providers/Filament/AdminPanelProvider.php` ni `tests/Feature/PaletaDelPanelConContrasteTest.php`.

1. `CHANGELOG.md` — en `MB`, `## Sin publicar` está en la línea 3 y la primera viñeta en la 5; cada lado inserta
   **una** viñeta tras la línea 4: el PR la de accesibilidad AA de la paleta (`Color::generateV3Palette()`, primario
   `#0f766e`, advertencia `#b45309`, `PaletaDelPanelConContrasteTest`) y develop (`e40a6d3`) la de
   `SENTRY_ORG_ID`/`SENTRY_LOG_FLUSH_THRESHOLD`. Resultado: primero la del PR, luego la de develop, luego el resto
   sin cambios.

Riesgo a vigilar: develop sube Filament a 5.12.0; el candado de contraste del PR tiene que seguir en verde con esa
versión. Si falla, es hallazgo para el arquitecto: en este plan no se ajustan colores, umbrales ni aserciones.
El arquitecto simuló el merge completo en un clon `--shared` desechable: `verificar_merge.sh` sale 0.

## Patrones de diseño (Refactoring Guru)

**No.** El cambio es de dependencias, resolución de merge o ajuste de tests a la API real del paquete; no introduce clases ni colaboraciones nuevas que diseñar.

## Tarea 1 — Merge de DEV con resolución

1. **Precondiciones (si alguna falla: detenerse y reportar; no `merge --abort`, no `checkout`, no `reset`, no
   `stash`).** `/home/cesar/Dev/scripts/sesion estado .` (informativo) y luego:
   `test "$(git -c core.fsmonitor= rev-parse HEAD)" = e4ba411225cde04bd5573d31d611cd6b5d80b688 && ! test -e "$(git -c core.fsmonitor= rev-parse --git-path MERGE_HEAD)" && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all)" && ! test -e .env`
   (`.superpowers/` está ignorado. El `! test -e .env` importa: el paso 6 crea un `.env` y no puede pisar uno ajeno.)
2. **Fetch y comprobación de DEV**:
   `git -c core.fsmonitor= -c url.git@github-graneros:.insteadOf=https://github.com/ fetch origin` y
   `git -c core.fsmonitor= cat-file -e 01423a62f80315cf6bef94cf412647e9df99687b^{commit}`. Si `origin/develop` ya
   no es `DEV`, se sigue con `DEV` y se anota en el reporte.
3. **Merge del SHA fijado** (prohibido rebase):
   `git -c core.fsmonitor= merge --no-commit --no-ff 01423a62f80315cf6bef94cf412647e9df99687b`, y
   `test "$(git -c core.fsmonitor= diff --name-only --diff-filter=U | tr '\n' ' ')" = "CHANGELOG.md "`.
   Si hay otro conflicto: `git -c core.fsmonitor= merge --abort` (el árbol estaba limpio) y reportar.
4. **Resolución** (no a mano):
   `bash .superpowers/minimax/conflicto-169/resolucion.sh CHANGELOG.md > CHANGELOG.md.res && mv CHANGELOG.md.res CHANGELOG.md && git -c core.fsmonitor= add CHANGELOG.md`.
   Si `resolucion.sh` sale distinto de 0, detenerse y reportar.
5. **Entorno equivalente al CI**:
   `/home/cesar/bin/carga-segura l169-arriba -- bash .superpowers/minimax/conflicto-169/ci-php.sh arriba`
   Instalación igual que el paso «Instalar dependencias», con scripts (`package:discover` y `filament:upgrade`
   corren como en el CI). El CI antes hace `composer config policy.advisories.block false`; aquí se omite porque
   `composer.json` ya trae `config.policy.advisories.block: false` y esa orden reescribiría un archivo versionado.
   El token va **solo en línea**, nunca `export`, nunca impreso, nunca a archivo:
   `COMPOSER_AUTH="$(printf '{"github-oauth":{"github.com":"%s"}}' "$(gh auth token --user muni-graneros)")" /home/cesar/bin/carga-segura l169-install -- bash .superpowers/minimax/conflicto-169/ci-php.sh composer install --no-interaction --prefer-dist --no-progress`
   Sin `--ignore-platform-reqs` ni `--no-scripts`. Si falla, detenerse y reportar (no se fuerza ni se toca el lock).
6. «Preparar entorno» del CI (`.env` está ignorado y el paso 1 garantizó que no existía):
   `cp .env.example .env && bash .superpowers/minimax/conflicto-169/ci-php.sh php artisan key:generate`.
7. Verificación de la Tarea 1 (abajo) en verde, en orden.
8. **Commit del merge** (solo con todo en verde):
   `/home/cesar/bin/carga-segura l169-commit -- git -c core.fsmonitor= commit -m "merge: integra develop en la paleta AA del panel" -m "Conflicto solo en CHANGELOG: se conservan la entrada de contraste del PR y la de enteros de Sentry de develop."`
   Sin `Co-Authored-By` ni atribución a IA. Sin push.
9. Verificación final (abajo) y limpieza de lo que creó este plan:
   `bash .superpowers/minimax/conflicto-169/ci-php.sh abajo && rm -f .env`.

### Verificación Tarea 1

Cada una con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh conflicto-169 1 '<cmd>'`
desde la raíz del worktree, en este orden:

1. Resolución exacta: `cmp CHANGELOG.md <(bash .superpowers/minimax/conflicto-169/resolucion.sh CHANGELOG.md)` → exit 0.
2. Sin conflictos en ningún archivo: `test -z "$(git -c core.fsmonitor= ls-files -u)" && ! git -c core.fsmonitor= grep -n -E '^(<<<<<<<|>>>>>>>|\|\|\|\|\|\|\|)( |$)|^=======$' && git -c core.fsmonitor= diff --cached --check 01423a62f80315cf6bef94cf412647e9df99687b` → exit 0.
   (Variante estricta de la regex común: exige espacio o fin de línea tras el marcador, como los escribe Git. En
   licencias la regex común también da 0 coincidencias sobre `DEV`.)
3. La instalación no cambió nada versionado ni dejó archivos nuevos (incluye el paso del CI «Assets de Filament al
   día con composer.lock»): `git -c core.fsmonitor= diff --quiet && test -z "$(git -c core.fsmonitor= ls-files --others --exclude-standard)"` → exit 0.
4. `bash .superpowers/minimax/conflicto-169/ci-php.sh composer check-platform-reqs` → exit 0.
5. Candados dirigidos (el del PR y los que trae develop): `/home/cesar/bin/carga-segura l169-foco -- bash .superpowers/minimax/conflicto-169/ci-php.sh php -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Feature/PaletaDelPanelConContrasteTest.php tests/Unit/EnteroDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php tests/Unit/CiSinTokenEnDiscoTest.php tests/Feature/AssetsDeFilamentAlineadosTest.php` → exit 0, sin `skipped`.
   (Los de `tests/Feature` necesitan la BD: si alguno falla por tablas inexistentes, correr primero la 6 y repetir;
   el orden del CI es migrar y luego Pest.)
6. «Migraciones» del CI: `/home/cesar/bin/carga-segura l169-migrate -- bash .superpowers/minimax/conflicto-169/ci-php.sh php artisan migrate --force` → exit 0.
7. Suite Pest completa, el comando del paso «Pest»: `/home/cesar/bin/carga-segura l169-pest -- bash .superpowers/minimax/conflicto-169/ci-php.sh php -d memory_limit=1G ./vendor/bin/pest` → exit 0 (con Typesense arriba, `StemmingEspanolTest` corre y no se salta).
8. PHPStan nivel 8, comando del CI: `/home/cesar/bin/carga-segura l169-stan -- bash .superpowers/minimax/conflicto-169/ci-php.sh ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` → exit 0.
9. Pint del CI: `/home/cesar/bin/carga-segura l169-pint -- bash .superpowers/minimax/conflicto-169/ci-php.sh ./vendor/bin/pint --test` → exit 0.
10. Pint del `CLAUDE.md` del repo (`vendor/bin/pint --dirty --format agent`) sin cambios resultantes: `bash .superpowers/minimax/conflicto-169/ci-php.sh ./vendor/bin/pint --dirty --format agent && git -c core.fsmonitor= diff --quiet` → exit 0. Si Pint reformatea algo, detenerse y reportar.
11. Auditoría del CI: `bash .superpowers/minimax/conflicto-169/ci-php.sh composer audit --no-dev --format=plain` → exit 0.

**Qué NO se corre localmente (queda para el CI y se dice en el reporte):** el job `seguridad` (Trivy) y el job
Playwright E2E (npm, Vite, navegadores). Del job `tests` se corre todo, incluido Pest completo contra MariaDB 11,
Redis 7 y Typesense 30.2 reales.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh conflicto-169 final '<cmd>'`:

1. `bash .superpowers/minimax/conflicto-169/verificar_merge.sh` → exit 0 y `fallas=0`. Comprueba: dos padres,
   `HEAD^1 = OLD`, `HEAD^2 = DEV`; árbol limpio incluyendo no rastreados; índice sin entradas sin fusionar;
   `git diff --name-only DEV HEAD` = exactamente `CHANGELOG.md`, `app/Providers/Filament/AdminPanelProvider.php`,
   `tests/Feature/PaletaDelPanelConContrasteTest.php`; proveedor y test idénticos a `OLD`; CHANGELOG byte a byte igual
   a `resolucion.sh`; sin marcadores en todo `HEAD`; `git diff --check DEV HEAD` limpio; mensaje sin
   `Co-Authored-By` ni atribución a IA; el candado de contraste sin `skip`/`todo`.

## Fuera de alcance

- Cambiar colores, umbrales de contraste o aserciones del PR; adaptar a Filament 5.12 más allá de lo que trae el merge.
- `composer update`, `composer config`, `composer.json`/`composer.lock`, assets de `public/` (vienen de develop tal cual).
- Editar `ci-php.sh`, `resolucion.sh` o `verificar_merge.sh`.
- Rebase, push, PR, merge a develop. `~/.claude`, la skill y `.superpowers/` salvo `conflicto-169/`.
- Nota para el orquestador: #167 (mismo repo) inserta en la misma línea del CHANGELOG; el que entre segundo a develop
  volverá a chocar ahí.

## Respuesta a la crítica

Correcciones comunes (a–h), aplicadas: (a) `DEV = 01423a6` fijado tras fetch y fusionado por SHA; diagnóstico
recalculado contra él (12 commits, no 6). (b) sin `--ignore-platform-reqs` ni `--no-scripts`; PHP 8.5.13 + Composer
2.11.3, los que instala `setup-php` hoy; ya no se llama «Composer del CI» a `composer:2.11.1`. (c) `COMPOSER_AUTH`
solo en línea en la orden composer. (d) precondición que aborta; sin `checkout --`; el `.env` solo se crea si no
existía y se borra al final. (e) marcadores en todo el árbol. (f) `verificar_merge.sh`. (g) job `tests` completo:
install, chequeo de assets, Pint, PHPStan 8, audit, migraciones, Pest completo con los tres servicios; Pint del
`CLAUDE.md`; candados nuevos de develop. (h) el PR no toca el lock: la aceptación exige que `composer.lock` sea el de
`DEV` (no aparece en el diff contra `DEV`); la instalación corre con scripts, así que `package:discover` ocurre.

1. **Diagnóstico desactualizado (6 vs 12 commits)** — aplicada: recalculado contra `DEV`, lista de lo que trae.
2. **Verificación solo de la paleta** — aplicada: candados dirigidos `EnteroDeEntornoTest`, `ConfigEnvVaciaTest`,
   `CiSinTokenEnDiscoTest`, `AssetsDeFilamentAlineadosTest` y todo el job `tests` del CI con MariaDB/Redis/Typesense.
3. **Falsos positivos en `PaletaDelPanelConContrasteTest`** — rechazada en este plan: el test es contenido del PR
   y este plan solo resuelve el conflicto con develop; reescribir sus aserciones cambiaría el PR sin revisión propia y
   contradice «no se cambia ninguna aserción». Queda como observación para la revisión del PR #169 (el orquestador la
   recibe en el reporte). El riesgo de Filament 5.12 sí se cubre: el candado corre contra el `vendor/` real de `DEV`.
4. **Marcadores solo en CHANGELOG y sin `|||||||`** — aplicada: `git grep` en todo el árbol (con `|||||||`),
   `ls-files -u` y `diff --check`.
5. **La aceptación solo compara nombres** — aplicada: padres exactos, contenido byte a byte del CHANGELOG, proveedor y
   test idénticos a `OLD`, mensaje sin atribución.
6. **«Composer del CI» y `--ignore-platform-reqs`** — aplicada (ver b).
7. **`COMPOSER_AUTH` exportada** — aplicada: solo en línea. Sobre el demonio Docker: `ci-php.sh` lo pasa con
   `-e COMPOSER_AUTH` (por nombre, el valor no está en la línea de comandos); Docker lo guarda en la configuración del
   contenedor mientras existe y el contenedor es `--rm`. No se afirma más que eso.
8. **`git checkout -- composer.lock` destructivo** — aplicada: eliminado; si la instalación cambia algo versionado,
   la verificación 3 falla y se reporta.
9. **`V` sin exportar** — aplicada: ruta absoluta de `verificar.sh` en cada comando.

> Crítica del plan (29-nov): codex con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
