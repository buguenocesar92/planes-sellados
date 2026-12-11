# privacidad-registro-r3: vendor local al día y verificación final repetida

Rama `feature/privacidad-registro-20261128` (worktree `/home/cesar/ai-worktrees/privacidad-registro/laravel-muni-shared`),
repo `Graneros-Municipalidad/laravel-muni-shared`. **Entidad: Municipalidad de Graneros.** Zona sensible (Ley 21.719).
Re-plan de `privacidad-registro-r2` (Tarea 1 commiteada en `174010a`; la Tarea final cayó en `composer audit`).

**`CLAUDE.md` del repo, «Qué NO hacer aquí» (línea 84): «No hacer `git push` ni `git merge`: los hace César».** Manda
sobre las reglas globales: este plan no publica nada.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Datos de cliente: no

## Diagnóstico (medido el 2026-12-10 en el worktree)

- `privacidad-registro-r2/revision-2.md` y `bloqueo.md`: la Tarea final salió con `exit=1` solo en
  `composer audit --no-dev --format=plain` (`privacidad-registro-r2/verificacion.txt:1070`). Pint, PHPStan (nivel del
  repo y nivel 8 acotado) y Pest (735 verdes, 7 saltados) pasaron antes.
- Medido hoy: `composer audit --no-dev --format=plain` → `Found 14 security vulnerability advisories affecting 3
  packages`, salida 1. Instalado (`composer show`): `guzzlehttp/guzzle 8.6.0`, `laravel/framework 13.44.1`,
  `nesbot/carbon 3.15.1`. Corregidas: guzzle `>=8.6.4`, framework `>=13.46.0`, carbon `>=3.15.2`.
- Dry-run medido (`composer update nesbot/carbon laravel/framework guzzlehttp/guzzle --with-dependencies --dry-run`):
  26 subidas, todas dentro de la misma mayor: `nesbot/carbon 3.15.1 → 3.15.2`, `laravel/framework v13.44.1 → v13.46.0`,
  `guzzlehttp/guzzle 8.6.0 → 8.7.0`, `guzzlehttp/psr7 3.6.0 → 3.6.1`, `league/commonmark 2.10.10 → 2.10.11`,
  `webmozart/assert 2.5.1 → 2.6.0`, `symfony/* v8.2.0 → v8.2.1`, `symfony/polyfill-* v1.43.x → v1.44.1`. Sin
  instalaciones ni borrados. `composer.json:11-25` (`illuminate/*: ^11|^12|^13`) ya las admite: **no se toca
  `composer.json`**.
- `composer.lock` (`.gitignore:3`) y `vendor/` (`.gitignore:1`) no se versionan (`git ls-files composer.lock` vacío): la
  subida cambia solo el entorno local y **no deja nada que commitear**. El CI (`.github/workflows/ci.yml:26`) hace
  `composer install` sin lock, resuelve las últimas versiones compatibles y su auditoría (`ci.yml:38`) ya ve las
  corregidas.
- Fuera del `--no-dev`: `composer audit --format=plain` (con dev) da 27 avisos en 10 paquetes; la tarea final y el CI
  auditan solo `--no-dev`. Los avisos de dev no entran en este plan (Fuera de alcance).
- `vendor/orchestra/testbench-core/laravel/` medido hoy: solo `.env.example`, sin `.env` (paso 0 de la Tarea final).
- Árbol limpio salvo `.superpowers/` (`git status --porcelain --untracked-files=all -- . ":(exclude).superpowers"` vacío).

## Base de revisión (la fija el arquitecto, no el constructor)

Este r3 no agrega commits: `sellar` fija como base el HEAD (`174010a`) y `revisar` vería un diff vacío. Después de cada
`sellar` y antes de construir y de revisar, el arquitecto reemplaza `base.txt` del r3 por la base del r2,
`60b499a56d7e6a54815318b3b209d8325d8eec54` (padre de `174010a`), para que la revisión vea el diff del r2. El
constructor no toca `~/.local/state`. Comprobación literal del arquitecto, justo antes de construir y otra vez antes de
cada `revisar` (si falla, no se construye ni se revisa):
`test "$(git -C /home/cesar/ai-worktrees/privacidad-registro/laravel-muni-shared rev-parse 174010a^)" = 60b499a56d7e6a54815318b3b209d8325d8eec54 && test "$(cat ~/.local/state/minimax-arquitecto/laravel-muni-shared-e4a423c5c0e8/privacidad-registro-r3/base.txt)" = 60b499a56d7e6a54815318b3b209d8325d8eec54`

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: no se escribe código; se suben dependencias locales y se repite la verificación.

## Reglas para el constructor (obligatorias)

- Todo comando se registra con `bash $S/verificar.sh privacidad-registro-r3 <N|final> [--rojo] '<cmd>'`, en orden, con el
  comando **literal** del plan. Nunca otro slug.
- **No se edita ningún archivo versionado** (ni `src/`, `tests/`, `composer.json`, `README.md`, `CHANGELOG.md`,
  `.github`, `phpstan.neon`). Este r3 no produce commits.
- `composer update` solo en la Tarea 1 y solo con el comando literal (tres paquetes, `--with-dependencies`; nunca
  `-W`, nunca sin paquetes, nunca `composer require`, nunca `--ignore-platform-reqs`).
- Si `COMPOSER_AUTH` está en el entorno (token de la cuenta `muni-graneros`, lo pone el arquitecto para no topar el
  límite de la API de GitHub al bajar los zip), no imprimirlo ni escribirlo en archivos; si no está, seguir sin él
  (no hay repositorios privados en `composer.json`). Nunca buscarlo, crearlo ni ejecutar `composer config` o `gh auth`.
- Si el paso 4, 5 o 6 de la Tarea 1 falla, el **arquitecto** restaura con
  `cp .superpowers/minimax/privacidad-registro-r3/composer.lock.antes composer.lock && composer install`; el constructor
  no restaura: escribe `bloqueo.md` y para.
- Si el dry-run muestra un salto mayor, una bajada, un borrado o un paquete nuevo, o si algo de la Tarea final falla:
  escribir `.superpowers/minimax/privacidad-registro-r3/bloqueo.md` con el comando y la salida literal, y **parar**.
  No se arregla código ni tests en este slug.
- **Prohibido crear, copiar o editar archivos en `vendor/`** a mano (en especial `vendor/orchestra/testbench-core/laravel/.env`),
  modificar `tests/TestCase.php` y ejecutar `vendor/bin/testbench`.
- Prohibido: `docker`, `--no-verify`, `*_OMITIR`, `CARGA_MAX*`, editar `~/bin/carga-segura` o archivos fuera del
  worktree, `git stash|reset|checkout|revert|merge|rebase|push`, PR, editar `verificacion.txt` a mano o copiarlo del
  r2. `carga-segura` siempre como `~/bin/carga-segura <nombre> -- <comando>`.

## Tarea 1 — Subir guzzlehttp/guzzle, laravel/framework y nesbot/carbon en el vendor local

Archivos: ninguno versionado. Sin commit.

1. Rojo: `bash $S/verificar.sh privacidad-registro-r3 1 --rojo 'composer audit --no-dev --format=plain'`
   (si sale 0, `verificar.sh` sale 1: `bloqueo.md` y parar).
2. El rojo es el esperado (exactamente esos tres paquetes; sin `pipefail` a propósito):
   `bash $S/verificar.sh privacidad-registro-r3 1 'composer audit --no-dev --format=plain 2>&1 | grep -oE "^Package: [^ ]+$" | LC_ALL=C sort -u | tee /dev/stderr | tr "\n" " " | grep -x "Package: guzzlehttp/guzzle Package: laravel/framework Package: nesbot/carbon "'`
3. Dry-run con guarda (falla ante salto mayor, bajada, borrado, instalación nueva o ninguna subida):
   `bash $S/verificar.sh privacidad-registro-r3 1 'set -o pipefail; composer update nesbot/carbon laravel/framework guzzlehttp/guzzle --with-dependencies --dry-run --no-interaction --no-progress 2>&1 | tee /dev/stderr | sed -nE "s/^ +- (Upgrading|Downgrading|Removing|Installing) /\1 /p" | awk '"'"'$1!="Upgrading"{m=1} $1=="Upgrading"{d=$3;h=$5;gsub(/[()v]/,"",d);gsub(/[()v]/,"",h);split(d,a,".");split(h,b,".");if(a[1]!=b[1]||(a[1]=="0"&&a[2]!=b[2]))m=1;n++} END{exit (m||n==0)}'"'"''`
3b. Respaldo del lock local antes de subir (`.superpowers/` está ignorado, `.gitignore:2`):
   `bash $S/verificar.sh privacidad-registro-r3 1 'cp composer.lock .superpowers/minimax/privacidad-registro-r3/composer.lock.antes && sha256sum composer.lock .superpowers/minimax/privacidad-registro-r3/composer.lock.antes'`
4. Subida, con la misma guarda del paso 3 sobre lo que realmente instaló (las líneas reales terminan en
   `: Extracting archive`; la guarda compara solo la mayor):
   `bash $S/verificar.sh privacidad-registro-r3 1 'set -o pipefail; ~/bin/carga-segura muni-shared-composer -- composer update nesbot/carbon laravel/framework guzzlehttp/guzzle --with-dependencies --no-interaction --no-progress 2>&1 | tee /dev/stderr | sed -nE "s/^ +- (Upgrading|Downgrading|Removing|Installing) /\1 /p" | awk '"'"'$1!="Upgrading"{m=1} $1=="Upgrading"{d=$3;h=$5;gsub(/[()v]/,"",d);gsub(/[()v]/,"",h);split(d,a,".");split(h,b,".");if(a[1]!=b[1]||(a[1]=="0"&&a[2]!=b[2]))m=1;n++} END{exit (m||n==0)}'"'"''`
   Si sale distinto de 0: `bloqueo.md` y parar.
5. Versiones mínimas corregidas, en la misma mayor (falla si alguna no lo está):
   `bash $S/verificar.sh privacidad-registro-r3 1 'for p in "nesbot/carbon 3.15.2" "laravel/framework 13.46.0" "guzzlehttp/guzzle 8.6.4"; do set -- $p; v=$(composer show "$1" | sed -nE "s/^versions : \* v?//p"); echo "$1 $v"; test -n "$v" && test "${v%%.*}" = "${2%%.*}" && printf "%s\n" "$2" "$v" | sort -V -C || exit 1; done'`
   (probada hoy: sale 1 con `nesbot/carbon 3.15.1`.)
6. Verde: `bash $S/verificar.sh privacidad-registro-r3 1 'composer audit --no-dev --format=plain'` → salida 0.
7. Árbol limpio:
   `bash $S/verificar.sh privacidad-registro-r3 1 'git status --porcelain --untracked-files=all -- . ":(exclude).superpowers" | (! grep .)'`

## Tarea final — Verificación completa (la del r2, contra el vendor nuevo)

Paso 0: `bash $S/verificar.sh privacidad-registro-r3 final 'test ! -e vendor/orchestra/testbench-core/laravel/.env'`;
si falla, `bloqueo.md` y parar (no tocar `vendor/`). Si en la Tarea final falla `composer audit`, `bloqueo.md` copia
la lista de paquetes afectados (`composer audit --no-dev --format=plain 2>&1 | grep "^Package:" | sort -u`) para
separar un aviso nuevo, publicado después del paso 6, de una subida fallida. En este slug no se sube ningún otro
paquete, aunque el aviso nuevo tenga corrección.

Comando literal (Pest envuelto en `carga-segura`; el conteo tiene que ser idéntico al del r2,
`privacidad-registro-r2/verificacion.txt:941`, «7 skipped, 735 passed»: este r3 no agrega código ni tests, así que un
test que pase a saltado o desaparezca con el vendor nuevo es un rojo):

`bash $S/verificar.sh privacidad-registro-r3 final 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=1G --no-progress && vendor/bin/phpstan analyse --level=8 --memory-limit=1G --no-progress src/Privacidad/Registro src/Privacidad/Console/RegistroTratamientoCommand.php && (set -o pipefail; XDEBUG_MODE=off ~/bin/carga-segura muni-shared-pest -- vendor/bin/pest --colors=never 2>&1 | tee /dev/stderr | grep -E "Tests: +7 skipped, 735 passed \(") && composer audit --no-dev --format=plain && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

Y después:

- `bash $S/verificar.sh privacidad-registro-r3 final 'test "$(git rev-parse HEAD)" = 174010ae84a47b40cd2962dfcfcbcd76fe1adfea'`
  (este r3 no agrega commits).
- `bash $S/verificar.sh privacidad-registro-r3 final 'git status --porcelain --untracked-files=all -- . ":(exclude).superpowers" | (! grep .)'`

Las suites completas corren en local a propósito: lo que se verifica es el vendor local recién subido, que el CI no ve
(resuelve sin lock), y no hay push para correr `ci-github.sh`. El CI del PR, cuando César publique, corre Pint,
PHPStan, Pest sobre SQLite y sobre MariaDB, y `composer audit --no-dev`.

## Fuera de alcance

- **Para César** (`CLAUDE.md` del repo): fusionar `origin/develop` (37 commits; conflicto previsto en
  `src/MuniSharedServiceProvider.php`), push y PR a develop. Zona sensible: sin merge hasta confirmación de otra casa.
- `composer test:mariadb` contra el vendor nuevo: requiere Docker, vetado al constructor. Lo cubre el job `test-mariadb`
  del CI (`ci.yml:47-74`) al abrir el PR, y César lo corre antes de publicar con
  `COMPOSER_PROCESS_TIMEOUT=0 composer test:mariadb`.
- Los avisos de paquetes de desarrollo (`composer audit` sin `--no-dev`: 27 avisos en 10 paquetes).
- Subir pisos en `composer.json` o versionar `composer.lock` (librería; decisión de César para los consumidores).
- Cualquier cambio de código, tests, README o CHANGELOG.

## Crítica del plan (registro)

- Ronda 1, Opus (10-dic): 4 objeciones, todas incorporadas: guarda awk también sobre la subida real y versiones
  mínimas afirmadas (probada en rojo con `nesbot/carbon 3.15.1`); conteo de Pest igual al del r2 con
  `--colors=never`; comprobación literal de `base.txt` y del padre de `174010a`; `COMPOSER_AUTH` opcional.
- Ronda 2, Opus (10-dic): 3 objeciones, todas incorporadas: MariaDB queda fuera de alcance con su motivo y la
  cobertura del CI; respaldo `composer.lock.antes` (paso 3b) y restauración a cargo del arquitecto; un aviso nuevo en
  la Tarea final se distingue con la lista de paquetes y no se sube nada más.

PLAN_LISTO
