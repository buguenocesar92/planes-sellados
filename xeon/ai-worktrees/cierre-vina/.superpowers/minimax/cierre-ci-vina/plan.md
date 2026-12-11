# Plan `cierre-ci-vina` (hefesto-app-vina): la API arranca desde un clon limpio, la CI de GitHub corre la suite real sin privilegios y la web compila

Arquitecto: dev-c9 (Opus), 6-dic. Constructor: MiniMax (zona NO sensible). Revisor: MiniMax meticuloso.
Base: `origin/main` en `7a9e23b` (el repo no tiene `develop`; el coordinador lo crea desde `main` antes del PR).
Rama `feature/ci-vina`, worktree `/home/cesar/ai-worktrees/cierre-vina` (abreviado `W` abajo).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Crítica: Opus (último recurso: agy vetado desde el arnés,
DeepSeek sin saldo, Copilot sin respuesta, 6-dic); sus 11 objeciones están incorporadas abajo.

## Sellado
Con ARQ_CRITICA_PLAN=0 (6-dic): la crítica de Opus (critica-plan.md, veredicto OBJECIONES, 11 puntos) ya está incorporada en este texto; no se repite la ronda para gastar lo mínimo de Claude.

## Precondición (lo primero que corre el constructor)
```bash
git -C /home/cesar/ai-worktrees/cierre-vina rev-parse --abbrev-ref HEAD            # feature/ci-vina
git -C /home/cesar/ai-worktrees/cierre-vina merge-base --is-ancestor origin/main HEAD && echo ok
command -v actionlint && command -v php && command -v composer && command -v npm
git -C /home/cesar/ai-worktrees/hefesto-app-parqueadero cat-file -e origin/develop:.github/workflows/ci.yml && echo plantilla-ok
```
Si algo falla: `bloqueo.md` y detente. `gitleaks` es opcional (ver Tarea final).

El worktree trae trabajo sin commitear de una sesión anterior cortada, que es el comienzo de este mismo cierre:
- modificados: `api/.gitignore`, `api/app/Models/EtapaVinificacion.php`, `api/composer.json` (tinker ^3.2) y `api/phpunit.xml` (DB_PASSWORD);
- sin trackear: el esqueleto.

**Retómalo**: nada de `reset`, `checkout`, `stash` ni `clean`. Revisa cada cambio y conserva lo que sirve.

**Commits:** primero `git add -- <rutas exactas>` y después `git -c core.fsmonitor=false commit --only -- <mismas rutas>`.
Prohibido `git add -A`, `git add .` y `git add api/storage` (podría arrastrar `storage/app/private/`).

## Diagnóstico
- Sin `.github/workflows/` ni `scripts/install-ci.sh`: ninguna prueba ha corrido nunca en GitHub.
- Faltan en `origin/main`: `api/artisan`, `api/public/index.php`, `api/composer.lock`, `api/app/Http/Controllers/Controller.php`
  y los `.gitignore` de `api/storage/**`. `api/bootstrap/app.php` y `api/bootstrap/cache/.gitignore` ya están versionados.
  El despliegue es FrankenPHP: no se crea `.htaccess` ni `bootstrap/providers.php`. `api/.gitignore:4` dice «El esqueleto
  de Laravel lo genera Composer», lo que es falso y se corrige.
- **Defecto real:** `api/app/Models/EtapaVinificacion.php` declara `App\Models\EtapaVinificacion` e importa
  `use App\Enums\EtapaVinificacion;`, así que PHP aborta al compilar el modelo («… because the name is already in use»).
  Toda etapa de vinificación da 500.
- Plantilla probada: `hefesto-app-parqueadero`, `origin/develop` (`.github/workflows/ci.yml`, `scripts/install-ci.sh`).
  Léela con `git -C /home/cesar/ai-worktrees/hefesto-app-parqueadero show origin/develop:<ruta>`.
- Datos propios de viña que mandan sobre la plantilla:
  - PostgreSQL `postgres:17.6-alpine` (`deploy/docker-compose.dev.yml:17`);
  - script de rol `deploy/postgres/inicializar-rol.sh` (variables `APP_DB_ROLE`/`APP_DB_PASSWORD`, `docker-compose.dev.yml:39`);
  - base `vina_test` y usuario `vina_app` (`api/phpunit.xml:77-80`);
  - candado de PHP ≥ 8.4.27 (`tests/Unit/MitigacionPhp2ShellVinaTest.php:40`).

## Patrones de diseño (Refactoring Guru)
No aplica: es infraestructura de CI y un conflicto de nombres. Ningún patrón mejora el cambio.

## Datos de cliente: no
Sin datos reales: solo fábricas y la base efímera del runner.

## Tarea 1: el modelo de etapas carga (defecto real), con test de regresión sin base
Test de aceptación nuevo `api/tests/Unit/ModeloEtapaVinificacionTest.php`:
- extiende `PHPUnit\Framework\TestCase` y no usa base de datos;
- crea `new \App\Models\EtapaVinificacion()`;
- afirma `getCasts()['etapa'] === \App\Enums\EtapaVinificacion::class`.

Con `composer install` hecho en `api/`. El rojo solo vale si aparece el mensaje concreto:
```bash
git -C /home/cesar/ai-worktrees/cierre-vina show origin/main:api/app/Models/EtapaVinificacion.php > /home/cesar/ai-worktrees/cierre-vina/.superpowers/minimax/cierre-ci-vina/EtapaOriginal.php.txt
bash $S/verificar.sh cierre-ci-vina 1 --rojo 'out=$(env -C /home/cesar/ai-worktrees/cierre-vina/api php -r "require \"vendor/autoload.php\"; require \"../.superpowers/minimax/cierre-ci-vina/EtapaOriginal.php.txt\";" 2>&1); echo "$out"; ! printf "%s" "$out" | command grep -q "already in use"'
```
Fix: el enum se importa con alias (`use App\Enums\EtapaVinificacion as EtapaVinificacionEnum;`), como dejó la sesión
anterior. Verde:
```bash
bash $S/verificar.sh cierre-ci-vina 1 'env -C /home/cesar/ai-worktrees/cierre-vina/api php vendor/bin/phpunit --testsuite=Unit'
```
Commit (modelo + test): `API: el modelo de etapas de vinificación ya no choca con el enum del mismo nombre`.

## Tarea 2: esqueleto versionado, instalación desde lockfiles y web que compila
**Versionar exactamente esta lista y nada más:**
- `api/artisan`
- `api/public/index.php`
- `api/composer.lock`
- `api/app/Http/Controllers/Controller.php`
- los `.gitignore` de `api/storage/**`, uno por uno
- `scripts/install-ci.sh`
- `web/package-lock.json`

Además se modifican `api/.gitignore` (corregir el comentario de la línea 4) y, si hace falta, `web/.gitignore`.

**Controller base:**
- Debe ser exactamente el del esqueleto Laravel: `abstract class Controller { }`, sin traits.
- **No agregues `AuthorizesRequests`.** Eso es el paso 2, zona sensible, y espera a Codex (10-dic).
- Las acciones que llaman `$this->authorize` seguirán dando 500 hasta entonces. Es conocido.

**`scripts/install-ci.sh`:**
- Copia de la plantilla, con el mismo contrato: `api|web|todo`, `set -euo pipefail` y salida 64 si el uso es inválido.
- `web/` no tiene lockfile. Genera `web/package-lock.json` con `npm install --package-lock-only` y versiónalo.
- `web/.gitignore` debe cubrir `node_modules/`, `.nuxt/` y `.output/`.

**`laravel/tinker`, decisión verificable:**
1. Restaura temporalmente la restricción de `origin/main` (`git show origin/main:api/composer.json`).
2. Corre `composer update laravel/tinker --dry-run` en `api/`.
3. Si sale distinto de 0, deja `^3.2` y pega la salida en el reporte. Si sale 0, revierte a la de `main`.
4. Regístralo:
```bash
bash $S/verificar.sh cierre-ci-vina 2 'env -C /home/cesar/ai-worktrees/cierre-vina/api composer validate --no-check-publish'
```
**Verificación:** sobre HEAD exportado, es decir, un clon limpio, después de commitear.
```bash
bash $S/verificar.sh cierre-ci-vina 2 'd=$(mktemp -d); git -C /home/cesar/ai-worktrees/cierre-vina archive HEAD | tar -x -C "$d" && bash "$d/scripts/install-ci.sh" api && env -C "$d/api" php artisan --version'
bash $S/verificar.sh cierre-ci-vina 2 'bash /home/cesar/ai-worktrees/cierre-vina/scripts/install-ci.sh nada; test $? -eq 64'
bash $S/verificar.sh cierre-ci-vina 2 'bash /home/cesar/ai-worktrees/cierre-vina/scripts/install-ci.sh web && env -C /home/cesar/ai-worktrees/cierre-vina/web npm run typecheck'
bash $S/verificar.sh cierre-ci-vina 2 'git -C /home/cesar/ai-worktrees/cierre-vina ls-files --error-unmatch web/package-lock.json api/composer.lock api/artisan api/public/index.php'
```
**Si el typecheck de la web falla por errores de tipo reales:** corrígelos solo si son defectos de pantalla evidentes y
explícalos en el reporte. Si son muchos o dudosos, `bloqueo.md` con la lista y sigue con la Tarea 3; el job web quedará rojo.

**Commit:** `API: versiona el esqueleto Laravel y los lockfiles para que un clon limpio arranque`.

## Tarea 3: workflow de CI con la suite real y un rol sin privilegios comprobado
`.github/workflows/ci.yml` adaptado de la plantilla.

**Estructura general:**
- Jobs `api` («API PHPUnit»), `web` («Nuxt typecheck») y `secretos` («Gitleaks»).
- Acciones fijadas por SHA, como en la plantilla, con `permissions: contents: read` y `persist-credentials: false`.
- Disparadores: los de la plantilla.

**Job `api`:**
- Servicio `postgres:17.6-alpine` con base `vina_test`.
- `setup-php` con `php-version: '8.4'` y `extensions: mbstring, pdo_pgsql, zip, bcmath, intl`.
- Un paso que falle si `PHP_VERSION` es menor que 8.4.27: `php -r 'exit(version_compare(PHP_VERSION,"8.4.27",">=")?0:1);'`.
- Instalación con `bash scripts/install-ci.sh api` y un paso `php artisan --version`.

**Rol de la aplicación:**
- Créalo con `deploy/postgres/inicializar-rol.sh`, con `APP_DB_ROLE=vina_app` y `APP_DB_PASSWORD` igual a la de prueba de `phpunit.xml`, que no es un secreto. Si el script no sirve fuera de docker, créalo con `psql` con `NOSUPERUSER NOBYPASSRLS NOCREATEROLE NOCREATEDB`, explicándolo en el reporte.
- Después: `ALTER DATABASE vina_test OWNER TO vina_app`.

**Antes de PHPUnit:**
- Un paso que falle si el rol tiene privilegios: `psql -h 127.0.0.1 -U vina_app -d vina_test -tAc "select rolsuper or rolbypassrls from pg_roles where rolname=current_user"` debe devolver `f`.
- Migraciones con ese rol si la suite no las corre sola, como en la plantilla.

**Suite:** `php vendor/bin/phpunit` con `DB_USERNAME: vina_app`. **Nunca `DB_USERNAME: postgres`** en el paso de la suite.

**Sin atajos:** nada de `continue-on-error`, `|| true` ni listas de fallos tolerados.

**Verificación:**
```bash
bash $S/verificar.sh cierre-ci-vina 3 'actionlint /home/cesar/ai-worktrees/cierre-vina/.github/workflows/ci.yml'
bash $S/verificar.sh cierre-ci-vina 3 'f=/home/cesar/ai-worktrees/cierre-vina/.github/workflows/ci.yml; command grep -q "vendor/bin/phpunit" $f && command grep -q "rolbypassrls" $f && command grep -q "postgres:17.6-alpine" $f && ! command grep -nE "DB_USERNAME:\s*postgres|continue-on-error|\|\| true" $f'
```
**Commit:** `CI: corre la suite real de la API con un rol sin privilegios comprobado, el typecheck de la web y gitleaks`.

## Tarea final: alcance, secretos y escáneres
```bash
bash $S/verificar.sh cierre-ci-vina final 'red-team-fuzzer /home/cesar/ai-worktrees/cierre-vina'
bash $S/verificar.sh cierre-ci-vina final 'universal-pattern-detector --with-semgrep /home/cesar/ai-worktrees/cierre-vina'
bash $S/verificar.sh cierre-ci-vina final 'test -z "$(git -C /home/cesar/ai-worktrees/cierre-vina status --porcelain -- . ":!.superpowers")"'
```
**Gitleaks:** si `command -v gitleaks` existe, corre:
```bash
bash $S/verificar.sh cierre-ci-vina final 'gitleaks dir /home/cesar/ai-worktrees/cierre-vina --no-banner'
```
Si marca `api/phpunit.xml` (por ejemplo `DB_PASSWORD` o `AUTHENTIK_CLIENT_SECRET="secreto-de-pruebas-no-real"`), agrega un `.gitleaks.toml` con una allowlist limitada a ese archivo y esas claves. No desactives reglas globales. Cualquier otro hallazgo va a `bloqueo.md`.

**Reporte** en `.superpowers/minimax/cierre-ci-vina/reporte.md` con:
- qué conservaste del trabajo previo y por qué;
- la decisión sobre tinker, con la salida del dry-run;
- qué hiciste con el rol.

**Evidencia remota:** el push, el PR y `ci-github.sh` los hace el coordinador. Si la suite remota sale roja, el arquitecto abre un plan `-r2` con los fallos reales; no adivines fallos que no viste.

## Reglas del constructor
- Sin docker, `gh`, push ni red, salvo `composer` y `npm` contra sus registros.
- Sin PostgreSQL local: la suite con base va en GitHub.
- No leas ni crees archivos de entorno reales. `verificacion.txt` es de solo anexar.
- No toques este plan. Si es imposible de cumplir, escribe `bloqueo.md` y detente.
- Si aparece algo de autorización, pagos, cifrado o datos personales, no lo cambies: anótalo en `bloqueo.md`.

## Fuera de alcance
- `AuthorizesRequests` en el Controller base: es el paso 2, sensible, y espera a Codex.
- Arreglar pruebas o producto más allá de la Tarea 1. Eso va en `-r2`, con el log real de la CI.
- Despliegue e isla en infra-contabo.
- Crear `develop`, el PR y el merge: lo hace el coordinador.

PLAN_LISTO
