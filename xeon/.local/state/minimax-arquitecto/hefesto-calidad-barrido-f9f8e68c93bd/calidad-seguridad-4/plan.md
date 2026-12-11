# calidad-seguridad-4: la API headless no rompe la transacción en PostgreSQL

Repo: `/home/cesar/ai-worktrees/hefesto-calidad-barrido`, rama `feature/calidad-barrido-20261201`. La base es el
HEAD actual, a786bb228cc1c5b099937f94198ffa95a32e7d3b, con calidad-seguridad-r3 ya APROBADO. PR #189 a develop.
Hefesto (cuenta personal). PostgreSQL es el motor por omisión de los proyectos que genera el scaffold (`--db=postgres`).

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

La confirmación de Opus (revisor-rama) sobre 53cd159d y ac6a8c51 encontró:

1. **MEDIO.** `app/Http/Controllers/Api/V1/AutoFilamentApiController.php:219-224` (`store`: `create()` dentro de
   `try/catch (QueryException)`) y `:257-261` (`update`: `save()` dentro de `try/catch`) atrapan la excepción sin una
   transacción propia.
   - En PostgreSQL, una sentencia que falla deja abortada la transacción que la contiene. En los tests es la de
     `RefreshDatabase`; en producción, la de cualquier llamador que haya abierto una.
   - Desde ahí, toda consulta responde `SQLSTATE 25P02`. En el test fallarían `OnboardingTour::count()` y
     `$segundo->fresh()` de `tests/Feature/HeadlessApiEscrituraInvalidaTest.php:43,53,64`.
   - **Por qué no lo detecta el CI:** el job `tests` de `.github/workflows/ci.yml` corre la suite solo con `DB_CONNECTION: mariadb`,
     y el servicio postgres de ese job (`postgres:17-alpine`) sirve solo a `MigracionesPortablesTest`.
   - **Arreglo:** cada escritura en su propia transacción. Dentro de otra transacción, Laravel la convierte en un
     SAVEPOINT y al fallar hace `ROLLBACK TO SAVEPOINT`, con lo que PostgreSQL se recupera. Fuera de una transacción es
     una transacción corta, sin cambio visible.
2. **BAJO.** Ningún test prueba que el camino que relanza (`invalidPayloadResponse`, `:392-396`) siga dando 500 ante
   un error de infraestructura, ni la rama 22xxx.
3. **BAJO.** `esViolacionDeIntegridad` (`:413-423`) mira el código 1364 de MariaDB, pero no el 1366
   (`ER_TRUNCATED_WRONG_VALUE_FOR_FIELD`: valor que no calza con el tipo de la columna), que MariaDB entrega con
   SQLSTATE `HY000`. PostgreSQL entrega ese mismo caso como `22P02`, que ya da 422: el mismo payload da 422 en un motor
   y 500 en el otro.
   - **Decisión del arquitecto:** mapear el 1366 a 422, por paridad entre motores. Es dato inválido, no
     infraestructura.
4. **BAJO.** `tests/Feature/HeadlessTokenRechazosTest.php:75-80` (API apagada) solo comprueba el 404, que también
   saldría si la ruta no existiera.
   - El corte real está en `app/Http/Middleware/EnsureVpnOrTunnelAccess.php:57` (`headless.enabled === false`), antes
     del `forceFill(['last_used_at' => now()])` de `:107`.
   - Comprobar que `last_used_at` siga en `null` prueba que la petición se cortó antes de aceptar el token.

El patrón del job nuevo de CI es el job `test-pgsql` («Pest sobre PostgreSQL») de
`~/Dev/personal/hefesto-laravel-shared/.github/workflows/ci.yml:102-151`, que ya está en verde. Se adaptó para no usar
docker (la comprobación se hace con PDO desde php) y para usar el mismo `runs-on` y las mismas acciones fijadas por sha
que el job `tests` de este repo.

## Patrones de diseño (Refactoring Guru)

No amerita un patrón. El cambio envuelve dos llamadas en `Connection::transaction` y agrega un código a una lista.
- Un *Unit of Work* propio o un *Decorator* del repositorio sumaría una capa para dos llamadas.
- Un *Strategy* por motor para clasificar los errores sería para una lista de tres condiciones.

Cualquiera de los dos violaría YAGNI. `universal-pattern-detector` ya marca `AutoFilamentApiController` como clase grande
(455 líneas). El cambio suma unas 6 líneas y no la divide: extraer el manejo de escrituras a otra clase es un
refactor aparte y queda fuera de este plan.

## Reglas del constructor (Claude headless)

- Lo construye Claude sonnet sin interfaz. No usar MiniMax.
- **Prohibido:** `git commit --no-verify` o saltarse el hook `.githooks/pre-commit` de cualquier otra forma, `git reset`,
  `git stash`, `git checkout -- <ruta>`, `git switch` de rama, `push`, PR, docker, `pkill`, subir `CARGA_MAX_*`,
  editar `verificacion.txt`, tocar `~/.local/state`, la skill, `phpstan.neon`, `pint.json`, `.githooks` y `composer.*`.
- Si el hook rechaza un commit, se corrige la causa y se vuelve a commitear normalmente.
- No hay base de datos local: no corras tests Feature (necesitan base), ni la suite completa, ni PHPStan completo. Los
  Feature y PHPStan completo los corre el CI.
- Commit local por tarea con `git commit --only -- <rutas>`, mensaje en español, sin ninguna atribución a la IA.
- Los tests de `aceptacion/` se copian TAL CUAL (`cp`): `diff -q` contra ellos tiene que salir vacío.
- No ejecutes los pasos de «Verificación del arquitecto» ni los `final`: los corre el arquitecto.

## Tarea 1: tests nuevos y job «Pest sobre PostgreSQL» en el CI, SIN el arreglo

Archivos (solo estos):
- `cp .superpowers/minimax/calidad-seguridad-4/aceptacion/HeadlessApiEscrituraInvalidaTest.php tests/Feature/HeadlessApiEscrituraInvalidaTest.php`
- `cp .superpowers/minimax/calidad-seguridad-4/aceptacion/HeadlessTokenRechazosTest.php tests/Feature/HeadlessTokenRechazosTest.php`
- `cp .superpowers/minimax/calidad-seguridad-4/aceptacion/ClasificacionErroresApiHeadlessTest.php tests/Unit/ClasificacionErroresApiHeadlessTest.php`
- `.github/workflows/ci.yml`: agregar al final de `jobs:` (después del último job existente, con la misma sangría de
  dos espacios que `tests:`) este job, literal:

```yaml
  # La suite Headless también sobre PostgreSQL, el motor por omisión de los
  # proyectos Hefesto. Ahí una sentencia fallida aborta la transacción que la
  # contiene (25P02 en lo que sigue): el job `tests` corre sobre MariaDB y no lo
  # ve. Mismo patrón que «Pest sobre PostgreSQL» de hefesto-laravel-shared.
  tests-pgsql:
    name: Pest sobre PostgreSQL
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
    timeout-minutes: 20
    services:
      postgres:
        image: postgres:17-alpine
        env:
          POSTGRES_DB: sistema_test
          POSTGRES_USER: sistema
          POSTGRES_PASSWORD: <CLAVE_DE_PRUEBA>
        ports:
          - 5432:5432
        options: >-
          --health-cmd="pg_isready -U sistema -d sistema_test" --health-interval=10s
          --health-timeout=5s --health-retries=10
      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379
        options: >-
          --health-cmd="redis-cli ping" --health-interval=10s
          --health-timeout=5s --health-retries=5
    env:
      DB_CONNECTION: pgsql
      DB_HOST: 127.0.0.1
      DB_PORT: 5432
      DB_DATABASE: sistema_test
      DB_USERNAME: sistema
      DB_PASSWORD: <CLAVE_DE_PRUEBA>
      REDIS_HOST: 127.0.0.1
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Setup PHP
        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
        with:
          php-version: '8.5'
          extensions: pdo_pgsql, pdo_sqlite, redis, gd, intl, zip, pcntl, bcmath, opcache
          coverage: none
          tools: composer:v2
          github-token: ''

      - name: Cache de dependencias Composer
        uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
        with:
          path: vendor
          key: composer-${{ runner.os }}-${{ hashFiles('composer.lock') }}
          restore-keys: composer-${{ runner.os }}-

      # Sin secretos en ningún evento: este job solo necesita los paquetes públicos.
      - name: Instalar dependencias
        run: |
          composer config policy.advisories.block false
          composer install --no-interaction --prefer-dist --no-progress

      - name: Preparar entorno
        run: |
          cp .env.example .env
          php artisan key:generate

      - name: Pest (PostgreSQL, suite Headless)
        run: php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Headless*Test.php tests/Unit/ClasificacionErroresApiHeadlessTest.php

      # Misma salvaguarda que hefesto-laravel-shared: si la variable no llegara,
      # la suite correría en otro motor y el verde no probaría nada. Corre aunque
      # Pest falle, para que un rojo también muestre el motor.
      - name: La corrida usó PostgreSQL de verdad
        if: ${{ !cancelled() }}
        run: |
          php <<'PHP'
          <?php
          $pdo = new PDO('pgsql:host=127.0.0.1;port=5432;dbname=sistema_test', 'sistema', 'CLAVE_DE_PRUEBA');
          $n = (int) $pdo->query("select count(*) from information_schema.tables where table_name in ('headless_api_tokens', 'onboarding_tours')")->fetchColumn();
          if ($n !== 2) {
              fwrite(STDERR, "::error::La suite NO corrió contra PostgreSQL: faltan tablas en sistema_test.\n");
              exit(1);
          }
          echo "PostgreSQL de verdad: {$n} tablas del esquema.\n";
          PHP
```

`CLAVE_DE_PRUEBA` (en YAML, `<CLAVE_DE_PRUEBA>` sin los `<>`) va en tres lugares: `POSTGRES_PASSWORD`, `DB_PASSWORD` y el `new PDO(...)`. Reemplázala por el valor
literal de `POSTGRES_PASSWORD` del servicio `postgres` del job `tests` en `ci.yml`. Es la clave desechable del
servicio de CI, no un secreto. Acá no está escrita para que el plan pueda salir hacia la crítica externa.

Antes de escribir el job, comprueba que las líneas `uses:` del job `tests` siguen siendo esas mismas, con el mismo
sha: `grep -n 'uses:' .github/workflows/ci.yml`. Si alguna difiere, usa la del job `tests`.

NO toques `app/` en esta tarea. El commit de la Tarea 1 es el que el CI tiene que ver en ROJO.

Commit: `git commit --only -- .github/workflows/ci.yml tests/Feature/HeadlessApiEscrituraInvalidaTest.php tests/Feature/HeadlessTokenRechazosTest.php tests/Unit/ClasificacionErroresApiHeadlessTest.php`
con el mensaje «ci: la suite Headless también sobre PostgreSQL, y pruebas de los caminos 22xxx, 500 y API apagada».

Verificación de la Tarea 1 (constructor, con `V="bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-4"`):
```
$V 1 --rojo '~/bin/carga-segura cs4-unit -- ./vendor/bin/pest tests/Unit/ClasificacionErroresApiHeadlessTest.php'
$V 1 'actionlint -ignore SC2016 .github/workflows/ci.yml'
$V 1 'for f in Feature/HeadlessApiEscrituraInvalidaTest Feature/HeadlessTokenRechazosTest Unit/ClasificacionErroresApiHeadlessTest; do diff -q .superpowers/minimax/calidad-seguridad-4/aceptacion/$(basename $f).php tests/$f.php || exit 1; done'
$V 1 '~/bin/carga-segura cs4-pint1 -- ./vendor/bin/pint --test tests/Feature/HeadlessApiEscrituraInvalidaTest.php tests/Feature/HeadlessTokenRechazosTest.php tests/Unit/ClasificacionErroresApiHeadlessTest.php'
```
`-ignore SC2016`: en la base, actionlint ya marca un aviso SC2016 (nivel info) en el paso «Crear la base de
portabilidad en MariaDB» (un `php -r '...$pdo...'`). Las comillas simples son a propósito. Con ese aviso
ignorado, el archivo de la base pasa limpio.

Se espera ese rojo local: el caso «tipo inválido en MariaDB (HY000/1366)» falla, y los otros 12 pasan.

## Tarea 2: el arreglo

`app/Http/Controllers/Api/V1/AutoFilamentApiController.php`:

1. En `store`, la creación va dentro de una transacción de la conexión del modelo. Las respuestas no cambian:
   ```php
   try {
       /** @var Model $created */
       $created = $instance->getConnection()->transaction(
           static fn (): Model => $modelClass::query()->create($payload)
       );
   } catch (QueryException $e) {
       return $this->invalidPayloadResponse($e);
   }
   ```
2. En `update`, el `save()` va dentro de una transacción de la conexión del registro:
   ```php
   try {
       $record->getConnection()->transaction(static fn (): bool => $record->save());
   } catch (QueryException $e) {
       return $this->invalidPayloadResponse($e);
   }
   ```
3. En `esViolacionDeIntegridad`, se acepta también el código 1366: `return in_array($codigoDelMotor, [1364, 1366], true);`.
   En el docblock se agrega una viñeta: «Código 1366 (`ER_TRUNCATED_WRONG_VALUE_FOR_FIELD`): MariaDB entrega con
   `HY000` un valor que no calza con el tipo de la columna, lo mismo que PostgreSQL entrega como 22P02.»
4. Se agrega un comentario corto sobre el `try` de `store`, con el porqué de la transacción: «En PostgreSQL una
   sentencia fallida aborta la transacción que la contiene; la transacción propia (un savepoint si ya hay una abierta)
   deja la conexión usable después del 422.»
5. `CHANGELOG.md`, bajo `## Sin publicar`, en la entrada «### Seguridad: el panel exige la VPN también en sus acciones,
   y la API headless responde 422 a escrituras inválidas». Al final de la viñeta de `AutoFilamentApiController`, agregar
   la frase: «Cada escritura va en su propia transacción: en PostgreSQL, una sentencia fallida dejaba abortada la
   transacción del llamador (25P02) y la conexión inservible después del 422. El código 1366 de MariaDB (tipo inválido)
   también da 422, igual que su par 22P02 de PostgreSQL. Un job nuevo, «Pest sobre PostgreSQL», corre la suite Headless
   sobre ese motor.»

Si PHPStan nivel 8 rechaza la forma exacta del cierre (tipo de retorno o `static`), ajústala lo mínimo para que
pase, sin cambiar el comportamiento, y deja el porqué en `reporte.md`.

Commit: `git commit --only -- app/Http/Controllers/Api/V1/AutoFilamentApiController.php CHANGELOG.md` con el mensaje
«seguridad: cada escritura de la API headless en su transacción, para que PostgreSQL no quede abortado tras un 422».

Verificación de la Tarea 2 (constructor):
```
$V 2 '~/bin/carga-segura cs4-unit2 -- ./vendor/bin/pest tests/Unit/ClasificacionErroresApiHeadlessTest.php'
$V 2 '~/bin/carga-segura cs4-pint2 -- ./vendor/bin/pint --test app/Http/Controllers/Api/V1/AutoFilamentApiController.php'
$V 2 '~/bin/carga-segura cs4-stan2 -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/Api/V1/AutoFilamentApiController.php'
```

Al terminar, escribe `.superpowers/minimax/calidad-seguridad-4/reporte.md` con los shas de los dos commits y cualquier
ajuste que hayas hecho.

## Verificación del arquitecto (no la corre el constructor)

Con Actions de vuelta y `J=/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/ci-job.sh`:

1. Push del sha de la Tarea 1 solo: `git push origin <sha-T1>:feature/calidad-barrido-20261201`. Luego el rojo
   remoto, registrado como tarea 2:
   `GH_TOKEN="$(gh auth token --user buguenocesar92)" $V 2 --rojo "$J buguenocesar92/hefesto-scaffold <sha-T1> 'Pest sobre PostgreSQL'"`.
   - Se espera `failure`, con fallas de `HeadlessApiEscrituraInvalidaTest` por `25P02`.
   - Si sale `success` (o sea, el rojo no se reproduce), el hallazgo era falso: el arquitecto para y avisa al
     coordinador antes de subir el arreglo.
   - Si fallan tests Headless por otra causa propia de PostgreSQL, también para y avisa. Eso queda fuera de este plan.
   - Una salida 99 (el run no arrancó) no es un rojo: se relanza con `gh run rerun <id> --failed`.
2. Push de HEAD y verde remoto del job nuevo, registrado como tarea 2:
   `GH_TOKEN="$(gh auth token --user buguenocesar92)" $V 2 "$J buguenocesar92/hefesto-scaffold <sha-T2> 'Pest sobre PostgreSQL'"`.
3. Finales locales:
   - `$V final 'for f in Feature/HeadlessApiEscrituraInvalidaTest Feature/HeadlessTokenRechazosTest Unit/ClasificacionErroresApiHeadlessTest; do diff -q .superpowers/minimax/calidad-seguridad-4/aceptacion/$(basename $f).php tests/$f.php || exit 1; done'`
   - `$V final '~/bin/carga-segura cs4-pintf -- ./vendor/bin/pint --test app/Http/Controllers/Api/V1/AutoFilamentApiController.php tests/Feature/HeadlessApiEscrituraInvalidaTest.php tests/Feature/HeadlessTokenRechazosTest.php tests/Unit/ClasificacionErroresApiHeadlessTest.php'`
   - `$V final '~/bin/carga-segura cs4-audit -- composer audit --locked --no-interaction'`
   - `$V final 'red-team-fuzzer .'`
   - `$V final 'universal-pattern-detector --with-semgrep .'`
   - `$V final 'actionlint -ignore SC2016 .github/workflows/ci.yml'`
   - `$V final 'test -z "$(git -c core.fsmonitor=false status --porcelain -- app tests .github CHANGELOG.md)"'`
4. Final remoto, con todo el CI del PR (Pint, PHPStan completo y Pest sobre MariaDB y sobre PostgreSQL), `headRefOid`
   igual a HEAD y todos los checks en pass o skipping:
   `GH_TOKEN="$(gh auth token --user buguenocesar92)" $V final '/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/evidencia-pr.sh hefesto-scaffold 189'`.

## Fuera de alcance

- Correr toda la suite Feature sobre PostgreSQL: el job nuevo se limita a `tests/Feature/Headless*Test.php` y al test
  unitario nuevo. Ampliarlo es otra decisión, porque puede destapar otras diferencias entre motores.
- Cambiar el mensaje o la forma del 422.
- S3 (un delegado asigna roles con más permisos que los suyos) y el vencimiento por omisión de los tokens: siguen
  esperando la decisión de César.
- `tools/aplicar-motor-db.php` y los proyectos generados con `--db=postgres`: su CI ya corre la suite completa sobre
  PostgreSQL. Este job cubre el repo del scaffold, cuyo CI corre sobre MariaDB.

PLAN_LISTO
