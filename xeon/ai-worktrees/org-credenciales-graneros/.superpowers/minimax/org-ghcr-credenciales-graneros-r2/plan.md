# org-ghcr-credenciales-graneros-r2: llevar el cambio de imagen de la organización sobre el develop actual

## Datos de cliente: no

## Diagnóstico

Medido el 2026-12-10 en `/home/cesar/ai-worktrees/org-credenciales-graneros`:

- La rama de la ronda anterior, `bugfix/ghcr-organizacion` (nunca publicada: `git ls-remote --heads origin 'bugfix/ghcr*'` vacío),
  tiene 2 commits sobre `196167e` y quedó 9 commits atrás de `origin/develop` (`git rev-list --left-right --count origin/develop...bugfix/ghcr-organizacion` → `9 2`).
  - `e8dc60a fix(ci): la imagen de producción pasa a ghcr.io/graneros-municipalidad` toca solo `docker-compose.prod.yml` (líneas 15 y 44) y crea
    `tests/Unit/ImagenOrganizacionTest.php` (156 líneas). Sigue siendo necesario: en `origin/develop` (`1cdd855`) `docker-compose.prod.yml:15`
    y `docker-compose.prod.yml:44` todavía dicen `image: ${APP_IMAGE:-ghcr.io/muni-graneros/credenciales-graneros:latest}`.
  - `3633a5f ci: los PR de Dependabot ya no van al runner del Xeon` (Tarea 3 de la ronda anterior) quedó **superado** por
    `e276713 ci: el CI corre siempre en runners de GitHub` (PR #103, ya en develop), que deja `runs-on: ubuntu-latest` en `ci.yml` y `secretos.yml`.
    `git merge-tree --write-tree origin/develop bugfix/ghcr-organizacion` da conflicto en `.github/workflows/ci.yml` y `.github/workflows/secretos.yml`
    precisamente por ese commit. `git grep -nE 'runs-on:.*dependabot' origin/develop -- .github` → sin resultados (rc=1): el caso
    «no manda los PR de Dependabot al runner del Xeon» del test nuevo ya se cumple en develop.
  - Tarea 2 de la ronda anterior (`environment: produccion`): `git grep -n 'environment: produccion' origin/develop -- .github` → sin resultados y este
    repo no tiene jobs `municipal`/`RUTA_DESPLIEGUE`; el test lo verifica con `toBe([])` explícito, como dijo el plan anterior.
- Casos del test, medidos: `git show e8dc60a:tests/Unit/ImagenOrganizacionTest.php | grep -n "^it("` → líneas 35, 47, 66, 83, 119 y 144, los seis casos
  listados en la Tarea 1, incluido «no manda los PR de Dependabot al runner del Xeon» (144). `git show --stat 3633a5f -- tests/Unit/ImagenOrganizacionTest.php`
  → vacío: `3633a5f` no toca el test, así que el cherry-pick de `e8dc60a` trae los seis. Ese caso de Dependabot se solapa con `tests/Unit/CiSinXeonTest.php`
  (ya en develop, más estricto: exige `ubuntu-latest`); se conserva porque es el test aprobado de la ronda anterior y no contradice al otro.
- Honestidad del test: en este repo solo hay `ci.yml` y `secretos.yml`, sin jobs de build, publicación ni despliegue. Los casos de `github.repository`,
  mayúsculas, `IMAGEN` y `environment: produccion` hoy se cumplen sin probar nada (son candados para el futuro). **El único caso que distingue este cambio es
  «deja en la cuenta de usuario solo la imagen base municipal»**, y por eso la verificación local exige además las 2 líneas `image:` con el nombre nuevo.
- Riesgo de despliegue (medido): ningún workflow de este repo publica la imagen. `GH_TOKEN=… gh api /orgs/Graneros-Municipalidad/packages/container/credenciales-graneros`
  → `404 Package not found` (y también `404` en `/users/muni-graneros/...`), pero el token de `muni-graneros` solo tiene scopes `gist, read:org, repo, workflow`
  (sin `read:packages`), así que el 404 no prueba que la imagen no exista. Con `pull_policy: always` (`docker-compose.prod.yml:16,45`), si la imagen nueva no existe
  en ghcr o el VPS no puede leerla, un despliegue sin `APP_IMAGE` falla al bajarla. El diagnóstico de la ronda anterior dice que en el VPS las imágenes ya están
  re-etiquetadas con el nombre nuevo. Mitigación: el PR se abre con la advertencia explícita «no mergear a main hasta confirmar que `ghcr.io/graneros-municipalidad/credenciales-graneros`
  existe y el VPS la puede leer», y se anota que el comentario de `ci.yml:139-141` («la imagen se publique») no ocurre en este repo. No hay merge en esta ronda (zona sensible).
- Referencias a la imagen vieja en todo el árbol: `git grep -nF 'muni-graneros/credenciales-graneros' origin/develop` → solo `docker-compose.prod.yml:15` y `:44`
  (ni Dockerfile, ni docs, ni scripts). `Dockerfile:52` nombra `ghcr.io/muni-graneros/muni-php-runtime`, la imagen base que sigue en la cuenta de usuario (fuera de alcance).
- Claves de `imagenOrgArchivos()` (`e8dc60a`, líneas 12-21): `$contenidos[basename($archivo)] = (string) file_get_contents($archivo);` → devuelve un arreglo **asociativo por nombre
  de archivo** (`ci.yml`, `secretos.yml`, `docker-compose.prod.yml`, `docker-compose.yml`), así que la unión `+` de la línea 68 no descarta el compose (las claves no chocan).
  Objeción de la ronda 4 sobre listas con índices 0, 1…: no aplica a este código.
- Por eso el arquitecto creó la rama `bugfix/ghcr-organizacion-r2` desde `origin/develop` (`1cdd855`), que es la base sellada de este plan.
  Esta ronda solo trae `e8dc60a` encima, sin el commit superado. No hay revisión de modelo previa con objeciones (la `revision-1` fue la compuerta mecánica).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es trasladar un cambio de un valor de configuración (nombre de imagen) y su test; no hay lógica que estructurar.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/org-credenciales-graneros`, rama `bugfix/ghcr-organizacion-r2`. Usa `git -C <ruta>`; no uses `cd`.
- `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de cualquier comando (los comandos entre comillas simples se expanden dentro de `verificar.sh`; sin `export`, `$S` llega vacío). Toda verificación se registra con `bash $S/verificar.sh org-ghcr-credenciales-graneros-r2 <N|final> [--rojo] '<comando>'`
  ejecutado con `env -C /home/cesar/ai-worktrees/org-credenciales-graneros`. Primero el `--rojo`, luego el verde.
- Commit por tarea con `git -C <ruta> commit --only -- <rutas>` y el mensaje literal dado (en español, sin atribución a IA). Para el cherry-pick de la Tarea 1 se usa `git cherry-pick -x`.
- Prohibido: Docker, `composer install`, Pest/PHPStan locales, `--no-verify`, variables `*_OMITIR`, subir `CARGA_MAX`, `git reset --hard`, force-push, push,
  editar `verificacion.txt` a mano, tocar la rama vieja `bugfix/ghcr-organizacion`.
- Si un test o un comando resulta contradictorio con este plan, para y repórtalo en `.superpowers/minimax/org-ghcr-credenciales-graneros-r2/bloqueo.md`; no improvises.

## Tarea 1: traer el commit de la imagen de la organización

**Pasos**
1. Registrar el rojo (hoy el compose todavía apunta a `muni-graneros` y el test no existe):
   `bash $S/verificar.sh org-ghcr-credenciales-graneros-r2 1 --rojo 'bash -c "test \"\$(grep -cF -- \":-ghcr.io/graneros-municipalidad/credenciales-graneros:latest}\" docker-compose.prod.yml)\" = 2"'` y, como segundo rojo separado,
   `bash $S/verificar.sh org-ghcr-credenciales-graneros-r2 1 --rojo 'test -f tests/Unit/ImagenOrganizacionTest.php'`. Cada uno debe salir 0 (el comando interno falla).
   Comprobado a mano por el arquitecto el 10-dic, pasando el comando por las dos capas de bash como hace `verificar.sh:175`: sobre el compose de develop el conteo da 0 y el
   `test` sale 1 (imagen vieja); sobre `git show e8dc60a:docker-compose.prod.yml` en una copia temporal sale 0 (2 líneas). El patrón no contiene `$`, así que no depende de `APP_IMAGE`.
2. `git -C /home/cesar/ai-worktrees/org-credenciales-graneros cherry-pick -x e8dc60a`. No debe haber conflicto (ni `docker-compose.prod.yml` ni el test cambiaron en develop).
   Si hay conflicto: `git cherry-pick --abort` y reportar en `bloqueo.md`.
3. La comprobación de que el commit toca exactamente `docker-compose.prod.yml` y `tests/Unit/ImagenOrganizacionTest.php` (nada en `.github/`) queda registrada en la Verificación 2.

**Tests de aceptación** (los ejecuta el CI del PR; vienen del commit `e8dc60a`, que nunca corrió en CI porque la rama no se publicó; en esta tarea no se modifican, la Tarea 2 corrige cómo localizan los archivos):
- `tests/Unit/ImagenOrganizacionTest.php`, casos:
  - «no arma la imagen con github.repository ni repository_owner sin normalizar» → `expect([])` sobre los workflows (regresión: ya verde en develop).
  - «no tiene mayúsculas en ninguna referencia a ghcr.io» → sin hallazgos (rojo hoy no, regresión).
  - «deja en la cuenta de usuario solo la imagen base municipal» → **rojo hoy** (compose 15 y 44 apuntan a `ghcr.io/muni-graneros/credenciales-graneros`), verde tras el cherry-pick.
  - «define IMAGEN en minúsculas y antes de usarla en cada job» → `toBe([])` (regresión).
  - «declara environment produccion en los jobs que instalan en el VPS» → `toBe([])` (regresión).
  - «no manda los PR de Dependabot al runner del Xeon» → ninguna línea `runs-on:` con `dependabot[bot]` (regresión: ya verde en develop por `e276713`).

**Verificación**
1. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r2 1 'bash -c "! grep -rnF ghcr.io/muni-graneros/ docker-compose*.yml .github/workflows && test \"\$(grep -cF -- \":-ghcr.io/graneros-municipalidad/credenciales-graneros:latest}\" docker-compose.prod.yml)\" = 2 && php -l tests/Unit/ImagenOrganizacionTest.php"'` → exit 0 (exige exactamente 2 líneas `image:` con la imagen nueva, no solo la ausencia de la vieja).
2. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r2 1 'test "$(git rev-list --count 1cdd855..HEAD)" = 1 && test "$(git diff 1cdd855 HEAD | git patch-id --stable | cut -d" " -f1)" = "$(git show e8dc60a | git patch-id --stable | cut -d" " -f1)" && test "$(git diff --name-only 1cdd855 HEAD | sort | paste -sd" ")" = "docker-compose.prod.yml tests/Unit/ImagenOrganizacionTest.php" && git log -1 --format=%B | grep -qF "cherry picked from commit e8dc60a"'` → exit 0: un solo commit sobre la base sellada `1cdd855`, el mismo parche que `e8dc60a` (patch-id), exactamente esos dos archivos y la línea de `-x`. Se registra **inmediatamente después del cherry-pick y antes de la Tarea 2** (después la Tarea 2 cambia el test a propósito).

**Commit**
El cherry-pick ya crea el commit con el mensaje original más la línea `(cherry picked from commit e8dc60a…)`. No se crea otro commit.

## Tarea 2: el test localiza los archivos desde la raíz sin depender de Laravel

**Diagnóstico de la tarea (medido el 10-dic):** `git show e8dc60a:tests/Unit/ImagenOrganizacionTest.php` usa `base_path(...)` en `imagenOrgArchivos()` (línea 16)
y en `imagenOrgJobs()` (línea 27). Pero `tests/Pest.php:16-18` solo enlaza `Tests\TestCase` (la app de Laravel) a `->in('Feature')`: los tests de `tests/Unit`
corren con `PHPUnit\Framework\TestCase` sin aplicación, y ningún test existente de `tests/Unit/` usa `base_path` (`grep -ln base_path tests/Unit/*.php` → vacío).
`base_path()` sin aplicación falla, o resuelve mal y el `glob` devuelve `[]`, con lo que el caso «deja en la cuenta de usuario solo la imagen base municipal»
pasaría con el compose viejo. El patrón del repo es el de `tests/Unit/CiSinXeonTest.php:14`: `dirname(__DIR__, 2).'/...'`.
`git show e8dc60a:tests/Unit/ImagenOrganizacionTest.php | grep -n toBeEmpty` → sin resultados: el test no tiene guardia contra un `glob` vacío
(`CiSinXeonTest.php:22` sí la tiene). Por eso esta tarea agrega una.

**Pasos** (exactamente tres cambios de línea; nada más en el archivo)
1. Rojo: `bash $S/verificar.sh org-ghcr-credenciales-graneros-r2 2 --rojo 'test "$(sha256sum < tests/Unit/ImagenOrganizacionTest.php | cut -d" " -f1)" = afcde31ac8d2bc3f1db9b4fdcadda0cb32611c2107cddd0a7cb9019a2e81d23f'` → sale 0 (hoy el hash es otro).
2. Línea 16, antes: `    foreach (glob(base_path($patron)) ?: [] as $archivo) {`
   después: `    foreach (glob(dirname(__DIR__, 2).'/'.$patron) ?: [] as $archivo) {`
3. Línea 27, antes: `    foreach (glob(base_path('.github/workflows/*.yml')) ?: [] as $archivo) {`
   después: `    foreach (glob(dirname(__DIR__, 2).'/.github/workflows/*.yml') ?: [] as $archivo) {`
4. En el caso `it('deja en la cuenta de usuario solo la imagen base municipal', ...)`, inmediatamente después de la línea 68
   `    $archivos = imagenOrgArchivos('.github/workflows/*.yml') + imagenOrgArchivos('docker-compose*.yml');`
   insertar una línea nueva (4 espacios de sangría):
   `    expect(imagenOrgArchivos('docker-compose*.yml'))->not->toBeEmpty();`
5. No tocar ninguna otra línea (ni `it(...)`, ni aserciones, ni formato). El resultado debe ser byte a byte el archivo que el arquitecto armó y verificó con `php -l`
   en una copia temporal, cuyo SHA-256 es `afcde31ac8d2bc3f1db9b4fdcadda0cb32611c2107cddd0a7cb9019a2e81d23f` (diff contra `e8dc60a`: `16c16`, `27c27`, `68a69`).

**Tests de aceptación**
- Los seis casos de la Tarea 1, sin cambios en sus aserciones, leen `docker-compose.prod.yml` y `.github/workflows/*.yml` desde la raíz (`dirname(__DIR__, 2)` desde `tests/Unit`).
- Nuevo en el caso del compose: `expect(imagenOrgArchivos('docker-compose*.yml'))->not->toBeEmpty()` — falla si el `glob` no encuentra el compose, así un camino mal armado no puede dar verde vacío.
- Comprobación local (rojo hoy, verde tras el cambio): el SHA-256 del archivo es exactamente el esperado; eso fija las tres líneas y prohíbe cualquier otra edición.

**Verificación**
1. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r2 2 'bash -c "test \"\$(sha256sum < tests/Unit/ImagenOrganizacionTest.php | cut -d\" \" -f1)\" = afcde31ac8d2bc3f1db9b4fdcadda0cb32611c2107cddd0a7cb9019a2e81d23f && php -l tests/Unit/ImagenOrganizacionTest.php"'` → exit 0.
2. Tras el commit: `bash $S/verificar.sh org-ghcr-credenciales-graneros-r2 2 'test "$(git diff --name-only HEAD~1 HEAD)" = "tests/Unit/ImagenOrganizacionTest.php" && test "$(git diff --numstat HEAD~1 HEAD | cut -f1,2)" = "$(printf "3\t2")"'` → exit 0 (un archivo, 3 líneas agregadas y 2 quitadas).

**Commit** (literal, con este cuerpo)
`git -C /home/cesar/ai-worktrees/org-credenciales-graneros commit --only -m "test: el candado de la imagen lee los archivos desde la raíz sin depender de Laravel" -m "Los tests de tests/Unit no cargan la aplicación (tests/Pest.php solo enlaza TestCase a Feature), así que base_path() no sirve ahí; mismo patrón que CiSinXeonTest, más una guardia para que un glob vacío no dé verde." -- tests/Unit/ImagenOrganizacionTest.php`

## Tarea final

Sin carga en el Xeon (nada de vendor, Pest, PHPStan ni Docker locales). Registrar con `final`, en este orden:
0. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r2 final 'python3 -c "import yaml"'` (PyYAML 6.0.3 está instalado en el host, medido el 10-dic). Si saliera ≠0, anotarlo en `bloqueo.md`, omitir el paso 1 y seguir con 2 a 5: la validación YAML la cubre el CI (`CiSinXeonTest` parsea los workflows).
1. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r2 final 'python3 -c "import yaml,glob
class L(yaml.SafeLoader): pass
L.add_multi_constructor(\"!\", lambda l,s,n: None)
[yaml.load(open(f),Loader=L) for f in glob.glob(\".github/workflows/*.yml\")+[\"docker-compose.prod.yml\"]]"'` (cargador que tolera las etiquetas propias de Compose `!override` de `docker-compose.prod.yml:24,26,47,64,77`; `safe_load` a secas falla siempre con `ConstructorError`).
2. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r2 final 'bash /home/cesar/.local/share/arquitecto-carriles/lint-workflows.sh'`
3. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r2 final 'php -l tests/Unit/ImagenOrganizacionTest.php'`
4. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r2 final 'red-team-fuzzer .'`
5. `bash $S/verificar.sh org-ghcr-credenciales-graneros-r2 final 'universal-pattern-detector --with-semgrep .'`
Después, el **arquitecto** (no el constructor) empuja la rama, abre el PR a `develop` en `Graneros-Municipalidad/credenciales-graneros` y registra
`env -C /home/cesar/ai-worktrees/org-credenciales-graneros bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh org-ghcr-credenciales-graneros-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/credenciales-graneros --sha "$(git rev-parse HEAD)"'` (rutas absolutas): ahí corren Pest completo
(incluido el test nuevo) y PHPStan nivel 8 del CI.

**Si el CI del PR falla** en `ImagenOrganizacionTest` o en `pint --test` (`ci.yml:102`): el constructor no toca el test por su cuenta; el arquitecto registra el extracto del log
en `bloqueo.md` y replanifica en un r3.
**Comprobaciones del arquitecto tras abrir el PR** (además de `ci-github.sh`, que solo mira conclusiones):
- En el log del job «Pint + Pest» (`gh run view <id> --log -R Graneros-Municipalidad/credenciales-graneros`), confirmar que aparecen los 6 casos de `ImagenOrganizacionTest` como pasados; la guardia `not->toBeEmpty()` de la Tarea 2 asegura que el glob del compose encuentra el archivo, y como las claves son nombres de archivo, la unión de la línea 68 lo incluye.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh org-ghcr-credenciales-graneros-r2 final 'bash -c "GH_TOKEN=\$(gh auth token --user muni-graneros) gh pr view <n> -R Graneros-Municipalidad/credenciales-graneros --json body --jq .body | grep -qF \"no mergear a main hasta confirmar que ghcr.io/graneros-municipalidad/credenciales-graneros existe\""'`
  (con `<n>` el número real del PR). El cuerpo del PR dice además que ningún workflow de este repo publica la imagen.
- En el informe de cierre queda escrito que el rojo del caso «deja en la cuenta de usuario solo la imagen base municipal» se demostró con el `grep` sobre el compose, no ejecutando Pest en local.

## Fuera de alcance

- Workflows (`.github/`): no se tocan en esta ronda; lo de Dependabot ya está en develop.
- La rama vieja `bugfix/ghcr-organizacion` no se borra ni se modifica.
- composer.json/composer.lock, lógica de despliegue, rollback y migraciones.
- Merge a develop: el cambio toca `docker-compose.prod.yml` (zona sensible infra/Docker); el PR queda abierto con CI verde para confirmación de otra casa.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (consultas.log, 14:44-14:52 del 10-dic). Estado de las objeciones de la 5.ª:
- 1 (unión `+` descartaría el compose): **falso positivo**, verificado por el arquitecto con
  `git show e8dc60a:tests/Unit/ImagenOrganizacionTest.php` líneas 12-20: `$contenidos[basename($archivo)] = …`; las claves son
  `ci.yml`, `secretos.yml`, `docker-compose.prod.yml`, `docker-compose.yml` y no chocan, así que el caso lee el compose y
  su regex `#ghcr\.io/muni-graneros/[^\s:@"'}]+#` marca `docker-compose.prod.yml:15` y `:44` de develop.
- 2 (rojo del caso solo con `grep`, no con Pest): **menor**. Con la 1 descartada, el caso sí ve el compose; el rojo con la
  imagen vieja queda demostrado por el `grep` de la Tarea 1 sobre el mismo archivo y la guardia `not->toBeEmpty()` impide el
  verde vacío. Una rama descartable en el CI para ver el rojo con Pest no cambia la construcción; queda opcional para el
  arquitecto al cerrar.
- 3 (`ci-github.sh` sin `env -C`): aplicada (comando de la Tarea final con `env -C` y rutas absolutas).
- 4 (otros archivos con la imagen vieja): aplicada en el Diagnóstico (`git grep` de todo el árbol: solo el compose 15 y 44).
Ninguna objeción pendiente bloquea la construcción ni es de seguridad.

PLAN_LISTO
