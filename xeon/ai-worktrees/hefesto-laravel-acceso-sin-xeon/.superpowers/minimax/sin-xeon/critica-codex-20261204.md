# Crítica de Codex, 4-dic (salida literal de `codex exec -s read-only`)

```
Reading additional input from stdin...
OpenAI Codex v0.173.0
--------
workdir: /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
model: gpt-5.6-luna
provider: openai
approval: never
sandbox: read-only
reasoning effort: high
reasoning summaries: none
session id: 01a241b3-749a-7132-9b32-1dc7a471eb63
--------
user
Eres crítico de planes de implementación (otra casa que el arquitecto). Lee .superpowers/minimax/sin-xeon/plan.md entero y los archivos que cita (archivo:línea) para comprobarlos contra el código real. Busca: tests de aceptación que no prueban lo que dicen o que pasarían sin el cambio; archivo:línea que no coinciden; tareas sin comando de verificación o sin salida esperada; dependencias rotas entre tareas; comandos que fallarían tal como están escritos; huecos que dejan al constructor cumplir la letra y no la intención; riesgos de seguridad sin cubrir. No edites nada, no corras tests ni red. No reveles valores de secretos. Responde con objeciones numeradas y concretas (con archivo:línea y la corrección propuesta) y termina con una última línea que diga exactamente CRITICA: OK o CRITICA: OBJECIONES.
codex
Voy a auditar el plan contra el código existente y sus referencias, sin modificar archivos, ejecutar tests ni acceder a la red. Usaré la habilidad de análisis de código para seguir las referencias y comprobar dependencias y cobertura real.
exec
/bin/bash -lc "sed -n '1,240p' /home/cesar/.agents/skills/understand-anything/understand/SKILL.md" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
 exited 2 in 0ms:
sed: can't read /home/cesar/.agents/skills/understand-anything/understand/SKILL.md: No such file or directory

codex
La ruta declarada para esa habilidad no está disponible en el entorno, así que continuaré con una auditoría manual y dejaré la comprobación basada directamente en el plan y el código citado.
exec
/bin/bash -lc "pwd; sed -n '1,260p' .superpowers/minimax/sin-xeon/plan.md" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
 succeeded in 0ms:
/home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
# Plan: sin-xeon (hefesto-laravel-acceso): el CI sale del Xeon a ubuntu-24.04 hospedado y suma «CI listo»

Entidad: **Hefesto** (org `Hefesto-spa`). Repo `Hefesto-spa/hefesto-laravel-acceso`. Rama `ci/sin-xeon` desde `origin/develop`, worktree
`/home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon`. Base de sellado `49e50291d8be2fb4910db3dafcecbfd112b9071b`. Rama destino del PR: `develop`. Directiva de Brain (4-dic): el Xeon se va.
Las dependencias del worktree las instaló el arquitecto (`composer install`, por `carga-segura`, desde el `composer.json` de la base; `vendor/`, `composer.lock` están ignorados). El constructor no instala nada.

## Datos de cliente: no

## Diagnóstico (origin/develop `49e50291`)

Inventario de `.github/workflows/*` (toda línea con `RUNNER_CI`, `xeon`, `self-hosted` o `runs-on`):

- `.github/workflows/ci.yml:15-16`: **COMENTARIO**. explica el conmutador («Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca / corren en hardware propio.»), job `test`.
- `.github/workflows/ci.yml:17`: **CI**. job `test` (Pint + PHPStan + Pest): `runs-on` con el conmutador RUNNER_CI → `[self-hosted, xeon-ci]`.
- `.github/workflows/ci.yml:63-64`: **COMENTARIO**. el mismo comentario, job `test-mariadb`.
- `.github/workflows/ci.yml:65`: **CI**. job `test-mariadb` (Pest sobre MariaDB): el mismo conmutador.

Totales: **2 líneas de CI** (2 con el conmutador RUNNER_CI, que cambian), **0 de despliegue**.

- No hay workflows de despliegue: `.github/workflows/` solo tiene `ci.yml`. Líneas de despliegue: **0**.
- `ci.yml:120` (`docker run --rm --network host mariadb:11 …`, paso «La corrida usó MariaDB de verdad») corre en el runner hospedado, que trae Docker: no cambia.
- Mencionan «xeon» sin exigirlo: `.githooks/pre-push:40` y `tests/githooks/pre-push-tags.bats:19,24,114` (nombre de archivo `pre-push.xeon-strix-original` del encadenado del hook; no es un runner) y planes viejos en `.superpowers/`. Fuera de alcance.
- Tests que leen `ci.yml` y siguen en verde con el cambio (ensayado): `tests/CiTest.php:13-32` (recorre los `steps` de todo job buscando `composer install`; «CI listo» no instala nada).
- No hay `tools/security/check-workflow-runners*`, `check-toolchain-pins*`, `.github/actionlint.yaml` ni `Makefile`. Ningún test ni herramienta exige el Xeon o RUNNER_CI: **no hay Tarea 2**.

Workflows de CI en `pull_request` que «CI listo» NO cubre: ninguno: `ci.yml` es el único workflow del repo.

Por qué `ubuntu-24.04` y no `ubuntu-latest`: imagen fijada, como el scaffold; una imagen que cambia sola rompe el CI sin aviso.

## Patrones de diseño (Refactoring Guru)

- No amerita: es configuración de CI y un test de política.

## Restricciones del constructor (obligatorias)

- Constructor: **MiniMax** (`minimax-construye.sh`). Zona no sensible por decisión del coordinador.
- Prohibido: Docker, red (`git fetch`/`pull`, `gh`), push, PR, tags, merge, `git stash`, `reset`, `rebase`, `checkout` de rama,
  `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier variable `*_OMITIR`, `SKIP_PREPUSH_TESTS`, saltar hooks (`--no-verify`),
  `core.hooksPath`, `composer install|update|require`, `npm install|ci` y `carga-segura`. No editar la skill.
- Solo se tocan `.github/workflows/ci.yml` y `tests/CiSinXeonTest.php` (nuevo). Ningún otro archivo, ningún otro workflow.
- Pest corre sobre archivos concretos, nunca la suite entera (la suite completa la corre el arquitecto y GitHub).
- Mensajes de commit en español, sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`: nunca se edita, recorta ni renombra.
- Todo comando lleva `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: los workflows de CI corren en ubuntu-24.04 y ci.yml suma «CI listo»

Archivos: `tests/CiSinXeonTest.php` (nuevo) y `.github/workflows/ci.yml`.

Test primero, `tests/CiSinXeonTest.php`, con exactamente este contenido:
```php
<?php

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/*
 * El Xeon se va (directiva del 4-dic): todo job de CI corre en GitHub hospedado, en ubuntu-24.04 fijo, sin el
 * conmutador RUNNER_CI ni la etiqueta xeon-ci. Este repo no tiene workflows de despliegue con runner propio: si
 * aparece uno, la primera prueba cae y obliga a clasificarlo. «CI listo» agrupa los jobs de ci.yml y es el único
 * check que exige el ruleset de la organización: su `needs` nombra a todos los demás jobs y cae si alguno no
 * terminó en success o skipped.
 */
const CI_SIN_XEON_WORKFLOWS = ['ci.yml'];

it('el repo solo tiene workflows de CI, ninguno de despliegue con runner propio', function () {
    $raiz = dirname(__DIR__).'/.github/workflows/';
    $archivos = array_map('basename', array_merge(glob($raiz.'*.yml') ?: [], glob($raiz.'*.yaml') ?: []));
    sort($archivos);

    expect($archivos)->toBe(CI_SIN_XEON_WORKFLOWS);
});

it('ningún workflow de CI nombra RUNNER_CI, xeon-ci ni self-hosted, y todo job corre en ubuntu-24.04', function (string $archivo) {
    $texto = (string) file_get_contents(dirname(__DIR__).'/.github/workflows/'.$archivo);

    foreach (['RUNNER_CI', 'xeon-ci', 'self-hosted'] as $prohibido) {
        expect(str_contains($texto, $prohibido))->toBeFalse("{$archivo} nombra «{$prohibido}»");
    }

    $jobs = (array) (Yaml::parse($texto)['jobs'] ?? []);

    expect($jobs)->not->toBeEmpty();

    foreach ($jobs as $nombre => $job) {
        expect($job['runs-on'] ?? null)->toBe('ubuntu-24.04', "{$archivo}: el job «{$nombre}» no corre en ubuntu-24.04");
    }
})->with(CI_SIN_XEON_WORKFLOWS);

it('ci.yml tiene «CI listo» con if: always() y su needs es exactamente el resto de los jobs', function () {
    $jobs = (array) (Yaml::parseFile(dirname(__DIR__).'/.github/workflows/ci.yml')['jobs'] ?? []);
    $listo = $jobs['ci-listo'] ?? null;

    expect($listo)->toBeArray('ci.yml no tiene el job «ci-listo»');

    $resto = array_values(array_diff(array_keys($jobs), ['ci-listo']));
    $needs = (array) ($listo['needs'] ?? []);
    sort($resto);
    sort($needs);

    expect($resto)->not->toBeEmpty()
        ->and($needs)->toBe($resto)
        ->and($listo['name'] ?? null)->toBe('CI listo')
        ->and($listo['if'] ?? null)->toBe('always()')
        ->and($listo['runs-on'] ?? null)->toBe('ubuntu-24.04')
        ->and($listo['timeout-minutes'] ?? null)->toBe(5)
        ->and($listo['permissions'] ?? null)->toBe([])
        ->and($listo['steps'] ?? [])->toHaveCount(1)
        ->and($listo['steps'][0]['env'] ?? null)->toBe(['RESULTADOS' => "\${{ join(needs.*.result, ' ') }}"]);
});

it('el paso de «CI listo» pasa solo si todos los jobs terminaron en success o skipped', function (string $resultados, int $esperado) {
    $listo = (array) (Yaml::parseFile(dirname(__DIR__).'/.github/workflows/ci.yml')['jobs']['ci-listo'] ?? []);
    $script = (string) ($listo['steps'][0]['run'] ?? '');

    expect($script)->not->toBe('', 'ci.yml no tiene el paso de «CI listo»');

    // Como lo corre GitHub: bash --noprofile --norc -eo pipefail, con RESULTADOS en el entorno.
    $proceso = new Process(['bash', '--noprofile', '--norc', '-eo', 'pipefail', '-c', $script], null, ['RESULTADOS' => $resultados]);
    $proceso->run();

    expect($proceso->getExitCode())->toBe($esperado, "RESULTADOS={$resultados}: ".$proceso->getOutput().$proceso->getErrorOutput());
})->with([
    'todos en success' => ['success success', 0],
    'success y skipped' => ['success skipped', 0],
    'todos en skipped' => ['skipped skipped', 0],
    'uno en failure' => ['success failure', 1],
    'uno en cancelled' => ['cancelled success', 1],
]);
```

Qué prueba: (1) la lista de workflows del repo es exactamente la de CI, así que un workflow de despliegue nuevo obliga a
clasificarlo (hoy no hay ninguno que conservar); (2) ningún workflow de CI nombra `RUNNER_CI`, `xeon-ci` ni `self-hosted` y
todo job corre en `ubuntu-24.04`; (3) «CI listo» existe con `if: always()` y su `needs` es exactamente el resto de los
jobs (si alguien agrega un job, cae); (4) el `run` de «CI listo», extraído del YAML y ejecutado con `RESULTADOS` simulado,
pasa con success/skipped y falla con failure/cancelled. `symfony/process` llega por Laravel/Testbench (ya en `vendor/`).

Rojo (antes de tocar `ci.yml`; fallan exactamente 7 por aserción: el runner en `ci.yml`, «CI listo» ausente y los 5 casos
del paso; pasa 1):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/CiSinXeonTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +7 failed, 1 passed" && printf "%s\n" "$o" | grep -qF "ci.yml nombra «RUNNER_CI»" && printf "%s\n" "$o" | grep -qF "ci.yml no tiene el job «ci-listo»"; test $? != 0'`

Implementación (solo `.github/workflows/ci.yml`):

- `.github/workflows/ci.yml:15-17` (job `test`): las tres líneas de antes
  ```yaml
      # Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca
      # corren en hardware propio.
      runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
  ```
  quedan en una sola:
  ```yaml
      runs-on: ubuntu-24.04
  ```
- `.github/workflows/ci.yml:63-65` (job `test-mariadb`): las tres líneas de antes
  ```yaml
      # Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca
      # corren en hardware propio.
      runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
  ```
  quedan en una sola:
  ```yaml
      runs-on: ubuntu-24.04
  ```
- Al final del archivo, después de `ci.yml:131` (el `fi` final del paso «La corrida usó MariaDB de verdad»), una línea en blanco y este job (dentro de `jobs:`, con dos espacios de
  indentación como los demás), literal:
  ```yaml
    ci-listo:
      name: CI listo
      if: always()
      needs: [test, test-mariadb]
      runs-on: ubuntu-24.04
      timeout-minutes: 5
      permissions: {}
      steps:
        - name: Todos los jobs de CI terminaron en success o skipped
          env:
            RESULTADOS: ${{ join(needs.*.result, ' ') }}
          run: |
            for r in $RESULTADOS; do
              case "$r" in
                success|skipped) ;;
                *) echo "::error::un job de CI terminó en $r"; exit 1 ;;
              esac
            done
  ```
- Nada más cambia: ni el resto de los jobs, ni `on`, ni `permissions`, ni otros workflows.

Verde (código 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/CiSinXeonTest.php tests/CiTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed" && vendor/bin/pint --test tests/CiSinXeonTest.php && actionlint && test -z "$(git grep -nE "RUNNER_CI|xeon-ci|self-hosted" -- .github)"'`

Commit (una sola invocación de shell, literal):
`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y suma el job agregador «CI listo»" "El Xeon se va: el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs y queda ubuntu-24.04 fijo, la misma imagen que el scaffold. «CI listo» agrupa todos los jobs de ci.yml para que el ruleset de la organización exija un solo check, y cae si alguno no terminó en success o skipped." >"$m" && git add -- tests/CiSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml tests/CiSinXeonTest.php; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (un commit, dos archivos exactos, árbol limpio):
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count 49e50291d8be2fb4910db3dafcecbfd112b9071b..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: el CI corre en ubuntu-24.04 hospedado y suma el job agregador «CI listo»" && test "$(git diff --name-only 49e50291d8be2fb4910db3dafcecbfd112b9071b HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/CiSinXeonTest.php " && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el ARQUITECTO, no el constructor; ninguna necesita Docker)

Cada `<cmd>` envuelto así, de a uno y en orden: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v bats && test -x "$HOME/bin/carga-segura" && test -x vendor/bin/pest`
2. `actionlint` — `actionlint` (con shellcheck) sale 0 en la base y con el cambio (ensayado).
3. `~/bin/carga-segura sin-xeon-acceso-suite -- php -d memory_limit=1G vendor/bin/pest --colors=never && ~/bin/carga-segura sin-xeon-acceso-stan -- composer stan && vendor/bin/pint --test && bats tests/githooks` — Pest completo sobre SQLite (155 en la base, 163 con el cambio, ensayado), PHPStan nivel 8, Pint y los bats del hook. `composer test:mariadb` usa Docker: queda para GitHub (job `test-mariadb`).
4. `~/bin/carga-segura sin-xeon-rtf -- red-team-fuzzer . && ~/bin/carga-segura sin-xeon-upd -- universal-pattern-detector --with-semgrep .` (los dos salen 0 con el cambio, ensayado; el test usa `Process` con arreglo, no `exec`)
5. `gitleaks git --redact --log-opts="49e50291d8be2fb4910db3dafcecbfd112b9071b..HEAD" .`
6. `git merge-base --is-ancestor 49e50291d8be2fb4910db3dafcecbfd112b9071b HEAD && test "$(git rev-list --count 49e50291d8be2fb4910db3dafcecbfd112b9071b..HEAD)" = 1 && test -z "$(git diff --name-only 49e50291d8be2fb4910db3dafcecbfd112b9071b HEAD -- .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B 49e50291d8be2fb4910db3dafcecbfd112b9071b..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Remoto, que registra el ARQUITECTO tras empujar `ci/sin-xeon` y abrir el PR a `develop` (prueba de ejecución real en GitHub hospedado, con «CI listo» incluido). Salida esperada: 0.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-laravel-acceso'`

## Fuera de alcance

- Despliegue: el repo no tiene workflows de despliegue; si apareciera uno, no se toca en este plan.
- Docs, README, CHANGELOG, `.superpowers/` y los hooks de `.githooks/` (solo nombran `xeon` en un nombre de archivo).
- La variable de repo `RUNNER_CI` en GitHub y el ruleset de la organización (los ajusta Brain).
- Cualquier otro cambio en `ci.yml` (acciones, pasos, permisos, triggers).

PLAN_LISTO

exec
/bin/bash -lc "nl -ba .github/workflows/ci.yml | sed -n '1,220p'" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
exec
/bin/bash -lc "rg -n --hidden --glob '"'!vendor/**'"' --glob '"'!/.git/**'"' 'RUNNER_CI|xeon|self-hosted|runs-on|ci-listo|ci-github|verificar\\.sh|composer test:mariadb|composer stan' .github tests .githooks composer.json .superpowers | sed -n '1,260p'" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
exec
/bin/bash -lc "nl -ba tests/CiTest.php | sed -n '1,180p'" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
exec
/bin/bash -lc "nl -ba .githooks/pre-push | sed -n '1,180p'; nl -ba tests/githooks/pre-push-tags.bats | sed -n '1,150p'" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
 succeeded in 31ms:
     1	name: CI
     2	on:
     3	  push:
     4	    branches: [main, develop]
     5	  pull_request:
     6	    branches: [main, develop]
     7	
     8	# Solo lectura: ningún paso escribe en el repo con el GITHUB_TOKEN.
     9	permissions:
    10	  contents: read
    11	
    12	jobs:
    13	  test:
    14	    name: Pint + PHPStan + Pest
    15	    # Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca
    16	    # corren en hardware propio.
    17	    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
    18	    defaults:
    19	      run:
    20	        working-directory: hefesto-laravel-acceso
    21	    steps:
    22	      - uses: actions/checkout@v4
    23	        with:
    24	          path: hefesto-laravel-acceso
    25	      - uses: shivammathur/setup-php@v2
    26	        with:
    27	          php-version: '8.4'
    28	          coverage: none
    29	      # hefesto-laravel-ui y hefesto-laravel-shared son repositorios `vcs`
    30	      # privados (ver composer.json): sin credenciales composer no los puede
    31	      # clonar y el job cae antes de correr una sola prueba. El token es de
    32	      # SOLO LECTURA y vive como secreto del repositorio; nunca en el archivo.
    33	      - name: composer install
    34	        env:
    35	          COMPOSER_AUTH: '{"github-oauth":{"github.com":"${{ secrets.HEFESTO_READ_TOKEN }}"}}'
    36	        run: composer install --no-progress --prefer-dist
    37	      - name: Pint (linter)
    38	        run: ./vendor/bin/pint --test
    39	      # Desde la raíz del paquete a propósito: Larastan lee testbench.yaml del
    40	      # directorio actual para levantar el provider y validar las vistas.
    41	      - name: PHPStan (nivel 8, sin baseline)
    42	        run: ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
    43	      - name: Pest
    44	        run: ./vendor/bin/pest
    45	
    46	      # Este paquete es la puerta de entrada de los sistemas de Hefesto:
    47	      # un aviso de seguridad suyo se reparte por todo el ecosistema. Bloquea a
    48	      # propósito -sin `|| true`-: un job que informa y no corta no lo lee nadie.
    49	      - name: Auditoría de dependencias (composer audit)
    50	        run: composer audit --no-dev --format=plain
    51	
    52	  # La misma suite contra el motor de producción del ecosistema.
    53	  #
    54	  # No es redundante con el job de arriba. Este paquete trae dos migraciones que
    55	  # corren en todos los sistemas —las columnas del segundo factor y el vaciado de
    56	  # `remember_token`— y sus pruebas de sesión escriben en `users`. Una sentencia
    57	  # que SQLite acepta y MariaDB rechaza dejaría a un sistema sin poder entrar
    58	  # con la suite en verde; en laravel-shared ya pasó (un UPDATE de ruta JSON que
    59	  # SQLite tragó y MariaDB no). La diferencia de motor es la que ve esa clase de
    60	  # defecto; ninguna revisión de código la vio.
    61	  test-mariadb:
    62	    name: Pest sobre MariaDB
    63	    # Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca
    64	    # corren en hardware propio.
    65	    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
    66	    services:
    67	      mariadb:
    68	        image: mariadb:11
    69	        env:
    70	          MARIADB_ROOT_PASSWORD: secret
    71	          MARIADB_DATABASE: prueba
    72	        ports:
    73	          - 33061:3306
    74	        options: >-
    75	          --health-cmd="mariadb-admin ping -h127.0.0.1 --protocol=tcp -uroot -psecret"
    76	          --health-interval=5s
    77	          --health-timeout=5s
    78	          --health-retries=20
    79	    defaults:
    80	      run:
    81	        working-directory: hefesto-laravel-acceso
    82	    steps:
    83	      - uses: actions/checkout@v4
    84	        with:
    85	          path: hefesto-laravel-acceso
    86	      - uses: shivammathur/setup-php@v2
    87	        with:
    88	          php-version: '8.4'
    89	          coverage: none
    90	      # hefesto-laravel-ui y hefesto-laravel-shared son repositorios `vcs`
    91	      # privados (ver composer.json): sin credenciales composer no los puede
    92	      # clonar y el job cae antes de correr una sola prueba. El token es de
    93	      # SOLO LECTURA y vive como secreto del repositorio; nunca en el archivo.
    94	      - name: composer install
    95	        env:
    96	          COMPOSER_AUTH: '{"github-oauth":{"github.com":"${{ secrets.HEFESTO_READ_TOKEN }}"}}'
    97	        run: composer install --no-progress --prefer-dist
    98	      - name: Pest (MariaDB)
    99	        env:
   100	          HEFESTO_MARIADB_HOST: 127.0.0.1
   101	          HEFESTO_MARIADB_PORT: 33061
   102	        run: ./vendor/bin/pest
   103	
   104	      # Este job no puede probar su propio nombre. Sin la variable, la suite
   105	      # corre en SQLite y sale con 0: el mismo verde que este job imprimiría si
   106	      # alguien renombrara o borrara `HEFESTO_MARIADB_HOST` del paso de arriba. Así
   107	      # que la evidencia se busca donde no se puede fingir: en el servidor. Si
   108	      # la suite corrió de verdad contra él, `prueba.migrations` quedó con las
   109	      # dos migraciones del paquete anotadas. No se miran las tablas: las
   110	      # fixtures (`users`, permisos) las carga Testbench con rollback al
   111	      # destruir cada aplicación y al terminar no queda ninguna; las
   112	      # migraciones del provider sí quedan registradas.
   113	      #
   114	      # Con el cliente de la imagen oficial y no con el del runner, que no
   115	      # garantiza traer ninguno.
   116	      - name: La corrida usó MariaDB de verdad
   117	        run: |
   118	          set -euo pipefail
   119	          consultar() {
   120	            docker run --rm --network host mariadb:11 \
   121	              mariadb -h127.0.0.1 -P33061 --protocol=tcp -uroot -psecret -N -B -e "$1"
   122	          }
   123	          migraciones=$(consultar "select count(*) from prueba.migrations
   124	            where migration in ('2026_09_02_120000_olvidar_los_testigos_de_recordarme',
   125	                                '2026_09_05_000000_agregar_columnas_del_segundo_factor');" 2>/dev/null || echo 0)
   126	          echo "migraciones=$migraciones"
   127	          if [ "$migraciones" != "2" ]; then
   128	            echo "::error::La suite NO corrió contra MariaDB: «prueba.migrations» no registra las dos migraciones del paquete." >&2
   129	            echo "Revisar que el paso «Pest (MariaDB)» siga exportando HEFESTO_MARIADB_HOST y que TestCase la siga leyendo." >&2
   130	            exit 1
   131	          fi

 succeeded in 51ms:
     1	<?php
     2	
     3	use Symfony\Component\Yaml\Yaml;
     4	
     5	/**
     6	 * El CI tiene que poder instalar las dependencias privadas.
     7	 *
     8	 * `composer.json` declara hefesto-laravel-ui y hefesto-laravel-shared como
     9	 * repositorios `vcs` privados de GitHub. Sin credenciales, `composer install`
    10	 * falla en el runner y con él caen la suite, PHPStan y `composer audit`: un CI
    11	 * rojo por infraestructura que nadie lee, o peor, uno que se apaga.
    12	 */
    13	it('cada composer install del CI lleva COMPOSER_AUTH con el token de lectura', function () {
    14	    $flujo = Yaml::parseFile(dirname(__DIR__).'/.github/workflows/ci.yml');
    15	    $instalaciones = 0;
    16	
    17	    foreach ($flujo['jobs'] as $nombre => $job) {
    18	        foreach ($job['steps'] as $paso) {
    19	            if (! str_contains((string) ($paso['run'] ?? ''), 'composer install')) {
    20	                continue;
    21	            }
    22	
    23	            $instalaciones++;
    24	            $auth = (string) ($paso['env']['COMPOSER_AUTH'] ?? $job['env']['COMPOSER_AUTH'] ?? '');
    25	
    26	            expect(str_contains($auth, 'github-oauth') && str_contains($auth, 'secrets.HEFESTO_READ_TOKEN'))
    27	                ->toBeTrue("el job «{$nombre}» instala sin credenciales");
    28	        }
    29	    }
    30	
    31	    expect($instalaciones)->toBeGreaterThan(0, 'el CI ya no instala dependencias: esta prueba quedó vacía');
    32	});

 succeeded in 73ms:
     1	#!/usr/bin/env bash
     2	# STRIX_GUARD_HOOK_V2
     3	set -uo pipefail
     4	
     5	# --- 1) refs que se van a empujar -------------------------------------------
     6	# git pasa por stdin una linea por ref: <local_ref> <local_sha> <remote_ref>
     7	# <remote_sha>. La lectura NO puede perder refs: si se pierde, el gate
     8	# escanearia solo HEAD y dejaria pasar un push con secretos (evasion
     9	# silenciosa). Sin refs legibles NO se puede declarar limpio: se bloquea.
    10	updates=""
    11	if [[ ! -t 0 ]]; then
    12	  updates="$(cat || true)"
    13	fi
    14	if [[ -z "${updates//[[:space:]]/}" ]]; then
    15	  echo "strix-guard: no se pudo leer la lista de refs del push; no se declara limpio" >&2
    16	  exit 1
    17	fi
    18	
    19	# --- 1b) tags: solo los publica una persona -----------------------------------
    20	# Misma variable y condicion que el pre-push de ~/Dev/scripts/setup-ai-gitflow.sh
    21	# (XEON_AI_GITFLOW_MANAGED_V2), que con core.hooksPath=.githooks no corre. Va
    22	# antes del hook previo y del escaneo para no correr la suite en vano, y valida
    23	# remote_ref porque en un borrado local_ref es "(delete)" y local_sha va en ceros.
    24	if [[ ${HUMAN_OVERRIDE:-0} != 1 ]]; then
    25	  # shellcheck disable=SC2034  # local_ref, local_sha y remote_sha consumen la linea de git; decide remote_ref.
    26	  while read -r local_ref local_sha remote_ref remote_sha; do
    27	    [[ -n ${remote_ref:-} ]] || continue
    28	    case "$remote_ref" in
    29	      refs/tags/*)
    30	        printf '❌ [BLOQUEO XEON]: Push a %s bloqueado. Los tags los empuja César, uno por uno (HUMAN_OVERRIDE=1 solo con su orden).\n' "$remote_ref" >&2
    31	        echo 'Excepcion humana explicita: HUMAN_OVERRIDE=1 git push.' >&2
    32	        exit 1 ;;
    33	    esac
    34	  done <<< "$updates"
    35	else
    36	  echo 'AVISO: HUMAN_OVERRIDE=1; politica local de ramas omitida.' >&2
    37	fi
    38	
    39	# --- 2) hook previo del repo -------------------------------------------------
    40	original="${BASH_SOURCE[0]}.xeon-strix-original"
    41	if [[ -e "$original" ]]; then
    42	  if [[ ! -x "$original" ]]; then
    43	    echo "strix-guard: el hook previo existe pero no es ejecutable: $original; no se declara limpio" >&2
    44	    exit 1
    45	  fi
    46	  printf '%s\n' "$updates" | "$original" "$@"
    47	  rc=$?
    48	  if [[ $rc -ne 0 ]]; then
    49	    exit $rc
    50	  fi
    51	fi
    52	
    53	# --- 3) activacion: opt-out explicito y auditado -----------------------------
    54	# Por defecto el gate esta ACTIVO. Desactivarlo exige las DOS variables (modo
    55	# + motivo) y deja rastro en stderr. Un valor invalido (typo) NO desactiva en
    56	# silencio: bloquea.
    57	activado="${STRIX_GUARD_HOOK_ACTIVADO:-1}"
    58	case "$activado" in
    59	  1|true|TRUE|on|ON|yes|YES)
    60	    ;;
    61	  0|false|FALSE|off|OFF|no|NO)
    62	    if [[ -z "${STRIX_GUARD_MOTIVO:-}" ]]; then
    63	      echo "strix-guard: STRIX_GUARD_HOOK_ACTIVADO=$activado sin STRIX_GUARD_MOTIVO; el gate no se desactiva asi" >&2
    64	      exit 1
    65	    fi
    66	    echo "strix-guard: gate DESACTIVADO a proposito (motivo: ${STRIX_GUARD_MOTIVO})" >&2
    67	    exit 0
    68	    ;;
    69	  *)
    70	    echo "strix-guard: STRIX_GUARD_HOOK_ACTIVADO=$activado no es valido (usa 1 o 0); no se declara limpio" >&2
    71	    exit 1
    72	    ;;
    73	esac
    74	
    75	# --- 4) el escaner debe existir y ser ejecutable -----------------------------
    76	GUARD="${STRIX_GUARD_BIN:-$HOME/Dev/scripts/strix-guard/strix-guard}"
    77	if [[ ! -x "$GUARD" ]]; then
    78	  echo "strix-guard: el escaner no esta disponible o no es ejecutable: $GUARD; no se declara limpio" >&2
    79	  exit 1
    80	fi
    81	
    82	# --- 5) pin del escaner ------------------------------------------------------
    83	# El hook es versionado en el repo, pero el escaner vive FUERA (ruta mutable).
    84	# El pin (sha256, versionado junto al hook) ata el binario externo al commit
    85	# revisado: si el escaner cambia, hay que actualizar el pin en el repo.
    86	repo_raiz="$(env -u GIT_DIR -u GIT_WORK_TREE git rev-parse --show-toplevel 2>/dev/null || true)"
    87	PIN="${STRIX_GUARD_PIN:-}"
    88	if [[ -z "$PIN" ]]; then
    89	  # El pin se escribe junto al hook (el instalador lo pone en el directorio
    90	  # REAL de hooks) y ahi es donde el repo lo versiona. Buscarlo solo en
    91	  # .githooks/ hacia que el pin no se encontrara en ningun repo SIN
    92	  # core.hooksPath (94 de 133) y que TODO push se bloqueara.
    93	  dir_hook="${BASH_SOURCE[0]%/*}"
    94	  if [[ -r "$dir_hook/strix-guard.sha256" ]]; then
    95	    PIN="$dir_hook/strix-guard.sha256"
    96	  elif [[ -n "$repo_raiz" && -r "$repo_raiz/.githooks/strix-guard.sha256" ]]; then
    97	    PIN="$repo_raiz/.githooks/strix-guard.sha256"
    98	  fi
    99	fi
   100	if [[ -z "$PIN" || ! -r "$PIN" ]]; then
   101	  echo "strix-guard: falta el pin del escaner (${PIN:-<sin ruta>}); no se declara limpio" >&2
   102	  exit 1
   103	fi
   104	esperado="$(tr -d '[:space:]' < "$PIN" | head -1)"
   105	verificar_pin() {
   106	  local real
   107	  real="$(sha256sum "$GUARD" 2>/dev/null | cut -d' ' -f1)"
   108	  if [[ -z "$real" || "$esperado" != "$real" ]]; then
   109	    echo "strix-guard: el escaner no coincide con el pin ($PIN): esperado ${esperado:-<vacio>}, real ${real:-<sin hash>}; no se declara limpio" >&2
   110	    return 1
   111	  fi
   112	  return 0
   113	}
   114	verificar_pin || exit 1
   115	
   116	# --- 6) escaneo de TODAS las refs ---------------------------------------------
   117	# Se escanea CADA ref que se empuja, no solo la primera: un push de varias
   118	# refs con el secreto en la segunda no puede evadir el gate.
   119	#
   120	# RAMA NUEVA (la que todavia no existe en el remoto): por defecto se escanea
   121	# TODA la ascendencia ("<sha> --do-walk": el escaner no lo acota a la punta).
   122	# Solo se excluye el remoto destino si se puede PROBAR que es un remoto: su
   123	# nombre es seguro (sin espacios, sin "/", sin glob), esta configurado en
   124	# `git remote` y ningun otro remoto empieza por "<nombre>/".
   125	#
   126	# POR QUE NO SE EXCLUYE A LA BUENA. El nombre del remoto (o la URL) lo elige
   127	# quien empuja y el escaner lo pasa a gitleaks tal cual, que lo parte por
   128	# espacios: un destino con "--max-count=0" hacia que se escanearan 0 commits
   129	# y el push pasaba sin escanear. Y "--remotes=origin" tambien excluye las refs
   130	# de un remoto llamado "origin/foo" (git lo acepta), asi que un commit que
   131	# solo estaba ahi quedaba fuera del escaneo.
   132	#
   133	# En cualquier otro caso se escanea MAS, nunca menos: un remoto con nombre
   134	# raro, una URL, un remoto que no existe o un remoto "padre" de otro ->
   135	# ascendencia completa. Con ${1:?} un nombre vacio ABORTA el hook (fallo
   136	# cerrado) en vez de escanear de mas.
   137	repo="${repo_raiz:-.}"
   138	fallo=0
   139	# shellcheck disable=SC2034  # local_ref y remote_ref se leen para consumir la
   140	# linea que da git; el gate escanea por local_sha y remote_sha.
   141	while read -r local_ref local_sha remote_ref remote_sha; do
   142	  [[ -z "${local_sha:-}" ]] && continue
   143	  if [[ "$local_sha" == "0000000000000000000000000000000000000000" ]]; then continue; fi
   144	  if [[ -n "${remote_sha:-}" && "$remote_sha" != "0000000000000000000000000000000000000000" ]]; then
   145	    rango="$remote_sha..$local_sha"
   146	  else
   147	    rango="$local_sha --do-walk"; strix_remoto="${1:?strix-guard: falta el nombre del remoto del push}"; strix_remotos=$'\n'"$(git remote </dev/null 2>/dev/null)"$'\n'; if [[ "$strix_remoto" =~ ^[A-Za-z0-9_][A-Za-z0-9._-]*$ && "$strix_remotos" == *$'\n'"$strix_remoto"$'\n'* && "$strix_remotos" != *$'\n'"$strix_remoto/"* ]]; then rango="$local_sha --not --remotes=$strix_remoto"; fi
   148	  fi
   149	  # El escaner es una ruta externa mutable: volver a comprobar el pin justo
   150	  # antes de ejecutarlo reduce la ventana TOCTOU entre hash y exec.
   151	  verificar_pin || exit 1
   152	  if ! "$GUARD" secreto "$rango" "$repo"; then
   153	    fallo=1
   154	  fi
   155	done <<< "$updates"
   156	exit $fallo
     1	#!/usr/bin/env bats
     2	# .githooks/pre-push: los tags (refs/tags/*) solo se empujan con HUMAN_OVERRIDE=1.
     3	# El hook previo (suite) y el escaner strix-guard se reemplazan por stubs que
     4	# registran su llamada en $STUB_LOG: el test nunca corre la suite real.
     5	bats_require_minimum_version 1.5.0
     6	
     7	RAIZ="$(cd "$(dirname "$BATS_TEST_FILENAME")/../.." && pwd)"
     8	SHA_A=1111111111111111111111111111111111111111
     9	SHA_B=2222222222222222222222222222222222222222
    10	CEROS=0000000000000000000000000000000000000000
    11	
    12	setup() {
    13	  unset HUMAN_OVERRIDE STRIX_GUARD_HOOK_ACTIVADO STRIX_GUARD_MOTIVO SKIP_PREPUSH_TESTS
    14	  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"; : > "$STUB_LOG"
    15	
    16	  H="$BATS_TEST_TMPDIR/hooks"; mkdir -p "$H"
    17	  cp "$RAIZ/.githooks/pre-push" "$H/pre-push"; chmod +x "$H/pre-push"
    18	  HOOK="$H/pre-push"
    19	  cat > "$H/pre-push.xeon-strix-original" <<'EOF'
    20	#!/usr/bin/env bash
    21	cat > /dev/null
    22	echo "suite $*" >> "$STUB_LOG"
    23	EOF
    24	  chmod +x "$H/pre-push.xeon-strix-original"
    25	
    26	  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
    27	  cat > "$B/strix-guard" <<'EOF'
    28	#!/usr/bin/env bash
    29	echo "strix $*" >> "$STUB_LOG"
    30	EOF
    31	  chmod +x "$B/strix-guard"
    32	  export STRIX_GUARD_BIN="$B/strix-guard"
    33	  sha256sum "$B/strix-guard" | cut -d' ' -f1 > "$BATS_TEST_TMPDIR/pin.sha256"
    34	  export STRIX_GUARD_PIN="$BATS_TEST_TMPDIR/pin.sha256"
    35	
    36	  R="$BATS_TEST_TMPDIR/repo"
    37	  git init -q "$R"
    38	  git -C "$R" remote add origin "https://example.invalid/repo.git"
    39	  cd "$R" || return 1
    40	}
    41	
    42	no_llamo_nada() {
    43	  if [ -s "$STUB_LOG" ]; then echo "se llamo a: $(cat "$STUB_LOG")"; return 1; fi
    44	}
    45	
    46	@test "una rama feature pasa y corre la suite y el escaner" {
    47	  run --separate-stderr "$HOOK" origin https://example.invalid/repo.git \
    48	    <<< "refs/heads/feature/x $SHA_A refs/heads/feature/x $SHA_B"
    49	  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
    50	  grep -q '^suite ' "$STUB_LOG"
    51	  grep -q "^strix secreto $SHA_B..$SHA_A " "$STUB_LOG"
    52	}
    53	
    54	@test "un tag sin override sale 1 con el mensaje literal y no corre ni suite ni escaner" {
    55	  run --separate-stderr "$HOOK" origin https://example.invalid/repo.git \
    56	    <<< "refs/tags/v0.2.0 $SHA_A refs/tags/v0.2.0 $CEROS"
    57	  [ "$status" -eq 1 ]
    58	  [[ "$stderr" == *"❌ [BLOQUEO XEON]: Push a refs/tags/v0.2.0 bloqueado."* ]]
    59	  [[ "$stderr" == *"Los tags los empuja César, uno por uno (HUMAN_OVERRIDE=1 solo con su orden)."* ]]
    60	  [[ "$stderr" == *"Excepcion humana explicita: HUMAN_OVERRIDE=1 git push."* ]]
    61	  no_llamo_nada
    62	}
    63	
    64	@test "actualizar un tag que ya existe en el remoto sin override tambien se rechaza" {
    65	  run --separate-stderr "$HOOK" origin https://example.invalid/repo.git \
    66	    <<< "refs/tags/v0.2.0 $SHA_A refs/tags/v0.2.0 $SHA_B"
    67	  [ "$status" -eq 1 ]
    68	  [[ "$stderr" == *"Push a refs/tags/v0.2.0 bloqueado."* ]]
    69	  no_llamo_nada
    70	}
    71	
    72	@test "un tag con HUMAN_OVERRIDE=1 pasa, avisa y sigue escaneando" {
    73	  HUMAN_OVERRIDE=1 run --separate-stderr "$HOOK" origin https://example.invalid/repo.git \
    74	    <<< "refs/tags/v0.2.0 $SHA_A refs/tags/v0.2.0 $SHA_B"
    75	  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
    76	  [[ "$stderr" == *"AVISO: HUMAN_OVERRIDE=1; politica local de ramas omitida."* ]]
    77	  grep -q '^suite ' "$STUB_LOG"
    78	  grep -q '^strix secreto ' "$STUB_LOG"
    79	}
    80	
    81	@test "un push mixto rama mas tag sale 1 por el tag" {
    82	  run --separate-stderr "$HOOK" origin https://example.invalid/repo.git <<EOF
    83	refs/heads/feature/x $SHA_A refs/heads/feature/x $SHA_B
    84	refs/tags/v0.3.0 $SHA_A refs/tags/v0.3.0 $CEROS
    85	EOF
    86	  [ "$status" -eq 1 ]
    87	  [[ "$stderr" == *"Push a refs/tags/v0.3.0 bloqueado."* ]]
    88	  no_llamo_nada
    89	}
    90	
    91	@test "el borrado de un tag remoto tambien se rechaza" {
    92	  run --separate-stderr "$HOOK" origin https://example.invalid/repo.git \
    93	    <<< "(delete) $CEROS refs/tags/v0.2.0 $SHA_B"
    94	  [ "$status" -eq 1 ]
    95	  [[ "$stderr" == *"Push a refs/tags/v0.2.0 bloqueado."* ]]
    96	  no_llamo_nada
    97	}
    98	
    99	@test "HUMAN_OVERRIDE con un valor distinto de 1 no desbloquea" {
   100	  HUMAN_OVERRIDE=yes run --separate-stderr "$HOOK" origin https://example.invalid/repo.git \
   101	    <<< "refs/tags/v0.2.0 $SHA_A refs/tags/v0.2.0 $CEROS"
   102	  [ "$status" -eq 1 ]
   103	  [[ "$stderr" == *"Push a refs/tags/v0.2.0 bloqueado."* ]]
   104	}
   105	
   106	@test "una rama cuyo nombre contiene tags/ no se confunde con un tag" {
   107	  run --separate-stderr "$HOOK" origin https://example.invalid/repo.git \
   108	    <<< "refs/heads/feature/refs/tags/x $SHA_A refs/heads/feature/refs/tags/x $SHA_B"
   109	  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
   110	}
   111	
   112	@test "integracion: git push real con core.hooksPath rechaza el tag y deja pasar la rama" {
   113	  mkdir -p "$R/.githooks"
   114	  cp "$H/pre-push" "$H/pre-push.xeon-strix-original" "$R/.githooks/"
   115	  git init -q --bare "$BATS_TEST_TMPDIR/remoto.git"
   116	  git -C "$R" remote set-url origin "$BATS_TEST_TMPDIR/remoto.git"
   117	  git -C "$R" config core.hooksPath .githooks
   118	  git -C "$R" -c user.name=t -c user.email=t@example.invalid commit -q --allow-empty -m base
   119	  git -C "$R" branch -M feature/x
   120	  git -C "$R" tag v9.9.9
   121	
   122	  run git -C "$R" push origin feature/x
   123	  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
   124	  grep -q '^strix secreto ' "$STUB_LOG"
   125	  [ "$(git --git-dir="$BATS_TEST_TMPDIR/remoto.git" rev-parse refs/heads/feature/x)" = "$(git -C "$R" rev-parse HEAD)" ]
   126	
   127	  run git -C "$R" push origin refs/tags/v9.9.9
   128	  [ "$status" -ne 0 ]
   129	  [[ "$output" == *"Push a refs/tags/v9.9.9 bloqueado."* ]]
   130	  run git --git-dir="$BATS_TEST_TMPDIR/remoto.git" tag --list
   131	  [ -z "$output" ]
   132	}

 succeeded in 79ms:
.githooks/pre-push:40:original="${BASH_SOURCE[0]}.xeon-strix-original"
tests/TestCase.php:74:     *   composer test:mariadb          # levanta un mariadb:11 desechable
.github/workflows/ci.yml:15:    # Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca
.github/workflows/ci.yml:17:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
.github/workflows/ci.yml:63:    # Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca
.github/workflows/ci.yml:65:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
tests/githooks/pre-push-tags.bats:19:  cat > "$H/pre-push.xeon-strix-original" <<'EOF'
tests/githooks/pre-push-tags.bats:24:  chmod +x "$H/pre-push.xeon-strix-original"
tests/githooks/pre-push-tags.bats:114:  cp "$H/pre-push" "$H/pre-push.xeon-strix-original" "$R/.githooks/"
.superpowers/minimax/sin-xeon/plan.md:1:# Plan: sin-xeon (hefesto-laravel-acceso): el CI sale del Xeon a ubuntu-24.04 hospedado y suma «CI listo»
.superpowers/minimax/sin-xeon/plan.md:3:Entidad: **Hefesto** (org `Hefesto-spa`). Repo `Hefesto-spa/hefesto-laravel-acceso`. Rama `ci/sin-xeon` desde `origin/develop`, worktree
.superpowers/minimax/sin-xeon/plan.md:4:`/home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon`. Base de sellado `49e50291d8be2fb4910db3dafcecbfd112b9071b`. Rama destino del PR: `develop`. Directiva de Brain (4-dic): el Xeon se va.
.superpowers/minimax/sin-xeon/plan.md:11:Inventario de `.github/workflows/*` (toda línea con `RUNNER_CI`, `xeon`, `self-hosted` o `runs-on`):
.superpowers/minimax/sin-xeon/plan.md:13:- `.github/workflows/ci.yml:15-16`: **COMENTARIO**. explica el conmutador («Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca / corren en hardware propio.»), job `test`.
.superpowers/minimax/sin-xeon/plan.md:14:- `.github/workflows/ci.yml:17`: **CI**. job `test` (Pint + PHPStan + Pest): `runs-on` con el conmutador RUNNER_CI → `[self-hosted, xeon-ci]`.
.superpowers/minimax/sin-xeon/plan.md:18:Totales: **2 líneas de CI** (2 con el conmutador RUNNER_CI, que cambian), **0 de despliegue**.
.superpowers/minimax/sin-xeon/plan.md:22:- Mencionan «xeon» sin exigirlo: `.githooks/pre-push:40` y `tests/githooks/pre-push-tags.bats:19,24,114` (nombre de archivo `pre-push.xeon-strix-original` del encadenado del hook; no es un runner) y planes viejos en `.superpowers/`. Fuera de alcance.
.superpowers/minimax/sin-xeon/plan.md:24:- No hay `tools/security/check-workflow-runners*`, `check-toolchain-pins*`, `.github/actionlint.yaml` ni `Makefile`. Ningún test ni herramienta exige el Xeon o RUNNER_CI: **no hay Tarea 2**.
.superpowers/minimax/sin-xeon/plan.md:43:- `verificacion.txt` solo lo anexa `verificar.sh`: nunca se edita, recorta ni renombra.
.superpowers/minimax/sin-xeon/plan.md:59: * conmutador RUNNER_CI ni la etiqueta xeon-ci. Este repo no tiene workflows de despliegue con runner propio: si
.superpowers/minimax/sin-xeon/plan.md:74:it('ningún workflow de CI nombra RUNNER_CI, xeon-ci ni self-hosted, y todo job corre en ubuntu-24.04', function (string $archivo) {
.superpowers/minimax/sin-xeon/plan.md:77:    foreach (['RUNNER_CI', 'xeon-ci', 'self-hosted'] as $prohibido) {
.superpowers/minimax/sin-xeon/plan.md:86:        expect($job['runs-on'] ?? null)->toBe('ubuntu-24.04', "{$archivo}: el job «{$nombre}» no corre en ubuntu-24.04");
.superpowers/minimax/sin-xeon/plan.md:92:    $listo = $jobs['ci-listo'] ?? null;
.superpowers/minimax/sin-xeon/plan.md:94:    expect($listo)->toBeArray('ci.yml no tiene el job «ci-listo»');
.superpowers/minimax/sin-xeon/plan.md:96:    $resto = array_values(array_diff(array_keys($jobs), ['ci-listo']));
.superpowers/minimax/sin-xeon/plan.md:105:        ->and($listo['runs-on'] ?? null)->toBe('ubuntu-24.04')
.superpowers/minimax/sin-xeon/plan.md:113:    $listo = (array) (Yaml::parseFile(dirname(__DIR__).'/.github/workflows/ci.yml')['jobs']['ci-listo'] ?? []);
.superpowers/minimax/sin-xeon/plan.md:133:clasificarlo (hoy no hay ninguno que conservar); (2) ningún workflow de CI nombra `RUNNER_CI`, `xeon-ci` ni `self-hosted` y
.superpowers/minimax/sin-xeon/plan.md:140:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/CiSinXeonTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +7 failed, 1 passed" && printf "%s\n" "$o" | grep -qF "ci.yml nombra «RUNNER_CI»" && printf "%s\n" "$o" | grep -qF "ci.yml no tiene el job «ci-listo»"; test $? != 0'`
.superpowers/minimax/sin-xeon/plan.md:146:      # Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca
.superpowers/minimax/sin-xeon/plan.md:148:      runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
.superpowers/minimax/sin-xeon/plan.md:152:      runs-on: ubuntu-24.04
.superpowers/minimax/sin-xeon/plan.md:156:      # Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca
.superpowers/minimax/sin-xeon/plan.md:158:      runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
.superpowers/minimax/sin-xeon/plan.md:162:      runs-on: ubuntu-24.04
.superpowers/minimax/sin-xeon/plan.md:167:    ci-listo:
.superpowers/minimax/sin-xeon/plan.md:171:      runs-on: ubuntu-24.04
.superpowers/minimax/sin-xeon/plan.md:189:1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/CiSinXeonTest.php tests/CiTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed" && vendor/bin/pint --test tests/CiSinXeonTest.php && actionlint && test -z "$(git grep -nE "RUNNER_CI|xeon-ci|self-hosted" -- .github)"'`
.superpowers/minimax/sin-xeon/plan.md:192:`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y suma el job agregador «CI listo»" "El Xeon se va: el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs y queda ubuntu-24.04 fijo, la misma imagen que el scaffold. «CI listo» agrupa todos los jobs de ci.yml para que el ruleset de la organización exija un solo check, y cae si alguno no terminó en success o skipped." >"$m" && git add -- tests/CiSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml tests/CiSinXeonTest.php; r=$?; rm -f "$m"; exit $r`
.superpowers/minimax/sin-xeon/plan.md:195:2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count 49e50291d8be2fb4910db3dafcecbfd112b9071b..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: el CI corre en ubuntu-24.04 hospedado y suma el job agregador «CI listo»" && test "$(git diff --name-only 49e50291d8be2fb4910db3dafcecbfd112b9071b HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/CiSinXeonTest.php " && test -z "$(git status --porcelain)"'`
.superpowers/minimax/sin-xeon/plan.md:199:Cada `<cmd>` envuelto así, de a uno y en orden: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0:
.superpowers/minimax/sin-xeon/plan.md:202:3. `~/bin/carga-segura sin-xeon-acceso-suite -- php -d memory_limit=1G vendor/bin/pest --colors=never && ~/bin/carga-segura sin-xeon-acceso-stan -- composer stan && vendor/bin/pint --test && bats tests/githooks` — Pest completo sobre SQLite (155 en la base, 163 con el cambio, ensayado), PHPStan nivel 8, Pint y los bats del hook. `composer test:mariadb` usa Docker: queda para GitHub (job `test-mariadb`).
.superpowers/minimax/sin-xeon/plan.md:203:4. `~/bin/carga-segura sin-xeon-rtf -- red-team-fuzzer . && ~/bin/carga-segura sin-xeon-upd -- universal-pattern-detector --with-semgrep .` (los dos salen 0 con el cambio, ensayado; el test usa `Process` con arreglo, no `exec`)
.superpowers/minimax/sin-xeon/plan.md:207:Remoto, que registra el ARQUITECTO tras empujar `ci/sin-xeon` y abrir el PR a `develop` (prueba de ejecución real en GitHub hospedado, con «CI listo» incluido). Salida esperada: 0.
.superpowers/minimax/sin-xeon/plan.md:208:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-laravel-acceso'`
.superpowers/minimax/sin-xeon/plan.md:213:- Docs, README, CHANGELOG, `.superpowers/` y los hooks de `.githooks/` (solo nombran `xeon` en un nombre de archivo).
.superpowers/minimax/sin-xeon/plan.md:214:- La variable de repo `RUNNER_CI` en GitHub y el ruleset de la organización (los ajusta Brain).
.superpowers/minimax/acceso-marca-tipo-r2/plan.md:258:bash $S/verificar.sh acceso-marca-tipo-r2 1 --rojo '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/Http/TwoFactorAuthenticationTest.php tests/Http/ExencionesTest.php'
.superpowers/minimax/acceso-marca-tipo-r2/plan.md:265:bash $S/verificar.sh acceso-marca-tipo-r2 1 '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/Http tests/Livewire'
.superpowers/minimax/acceso-marca-tipo-r2/plan.md:294:bash $S/verificar.sh acceso-marca-tipo-r2 2 '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/ReadmeTest.php'
.superpowers/minimax/acceso-marca-tipo-r2/plan.md:299:Régimen del 2-dic: en el Xeon no se corren suites completas («nada de carga en este xeon nunca más», César,
.superpowers/minimax/acceso-marca-tipo-r2/plan.md:307:bash $S/verificar.sh acceso-marca-tipo-r2 final 'gh pr checks 14 -R buguenocesar92/hefesto-laravel-acceso --watch --interval 300 && test "$(gh pr view 14 -R buguenocesar92/hefesto-laravel-acceso --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 14 -R buguenocesar92/hefesto-laravel-acceso --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
.superpowers/minimax/acceso-marca-tipo-r2/plan.md:311:bash $S/verificar.sh acceso-marca-tipo-r2 final './vendor/bin/pint --test'
.superpowers/minimax/acceso-marca-tipo-r2/plan.md:312:bash $S/verificar.sh acceso-marca-tipo-r2 final 'composer audit'
.superpowers/minimax/acceso-marca-tipo-r2/plan.md:313:bash $S/verificar.sh acceso-marca-tipo-r2 final '~/bin/carga-segura acceso-rtf -- red-team-fuzzer .'
.superpowers/minimax/acceso-marca-tipo-r2/plan.md:314:bash $S/verificar.sh acceso-marca-tipo-r2 final '~/bin/carga-segura acceso-upd -- universal-pattern-detector --with-semgrep .'
.superpowers/minimax/acceso-marca-tipo-r2/plan.md:322:- Prohibido editar `verificacion.txt` a mano (solo `verificar.sh`).
.superpowers/minimax/ci-xeon-runs-on/plan.md:1:# Plan: el CI corre en el Xeon (runs-on)
.superpowers/minimax/ci-xeon-runs-on/plan.md:8:- `.github/workflows/ci.yml:15` y `:61` dicen `runs-on: ubuntu-latest`. En el PR #11 los dos jobs fallaron en 2 s
.superpowers/minimax/ci-xeon-runs-on/plan.md:11:- La variable del repo `RUNNER_CI` ya vale `xeon` y el repo está en la lista del despachador personal
.superpowers/minimax/ci-xeon-runs-on/plan.md:12:  (`~/.config/ci-xeon/personal.env`). La expresión de `runs-on` del Xeon ya existe en el PR #10
.superpowers/minimax/ci-xeon-runs-on/plan.md:19:## Tarea 1: `runs-on` del Xeon en los dos jobs
.superpowers/minimax/ci-xeon-runs-on/plan.md:21:Archivo: `.github/workflows/ci.yml` y nada más. Solo cambian las dos líneas `runs-on` (15 y 61). Cada una queda
.superpowers/minimax/ci-xeon-runs-on/plan.md:26:    # Corre en el Xeon con RUNNER_CI=xeon (o dependabot); los forks nunca
.superpowers/minimax/ci-xeon-runs-on/plan.md:28:    runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
.superpowers/minimax/ci-xeon-runs-on/plan.md:31:No agregar `persist-credentials` ni ningún otro cambio de #10: solo `runs-on`.
.superpowers/minimax/ci-xeon-runs-on/plan.md:33:Verificación (con `verificar.sh`, desde la raíz del worktree):
.superpowers/minimax/ci-xeon-runs-on/plan.md:37:bash $S/verificar.sh ci-xeon-runs-on 1 'test "$(grep -c "fromJSON(.\[\"self-hosted\",\"xeon-ci\"\].)" .github/workflows/ci.yml)" = 2 && ! grep -q "runs-on: ubuntu-latest" .github/workflows/ci.yml'
.superpowers/minimax/ci-xeon-runs-on/plan.md:38:bash $S/verificar.sh ci-xeon-runs-on 1 'python3 -c "import yaml,sys; d=yaml.safe_load(open(\".github/workflows/ci.yml\")); assert all(\"xeon-ci\" in j[\"runs-on\"] for j in d[\"jobs\"].values()), d"'
.superpowers/minimax/ci-xeon-runs-on/plan.md:39:bash $S/verificar.sh ci-xeon-runs-on 1 'git diff -U0 HEAD -- .github/workflows/ci.yml | grep -E "^[-+][^-+]" | grep -vE "^[-+] +(runs-on:|# )" | wc -l | grep -qx 0'
.superpowers/minimax/ci-xeon-runs-on/plan.md:42:Salida esperada: los tres con código 0 (dos `runs-on` del Xeon, YAML válido, el diff solo toca `runs-on` y
.superpowers/minimax/ci-xeon-runs-on/plan.md:45:Commit: `git -c core.fsmonitor=false commit --only -m "ci: los jobs corren en el runner del Xeon" -m "Los runners hospedados de GitHub no arrancan por el límite de gasto; misma expresión de runs-on que el PR #10." -- .github/workflows/ci.yml`.
.superpowers/minimax/ci-xeon-runs-on/plan.md:51:bash $S/verificar.sh ci-xeon-runs-on final 'red-team-fuzzer .'
.superpowers/minimax/ci-xeon-runs-on/plan.md:52:bash $S/verificar.sh ci-xeon-runs-on final 'universal-pattern-detector --with-semgrep .'
.superpowers/minimax/ci-xeon-runs-on/plan.md:58:  `HUMAN_OVERRIDE`. Sin push, PR, merge ni tags. No toques la config del despachador (`~/.config/ci-xeon`).
.superpowers/minimax/filament-5-12-2/plan.md:36:3. Test de aceptación (comandos, todos con `verificar.sh`, en este orden y desde la raíz del worktree):
.superpowers/minimax/filament-5-12-2/plan.md:40:bash $S/verificar.sh filament-5-12-2 1 'jq -e ".require[\"filament/filament\"] == \"^5.12.2\" and (has(\"conflict\") | not)" composer.json'
.superpowers/minimax/filament-5-12-2/plan.md:41:bash $S/verificar.sh filament-5-12-2 1 '~/bin/carga-segura acceso-f5122-composer -- composer update "filament/*" -W --no-interaction'
.superpowers/minimax/filament-5-12-2/plan.md:42:bash $S/verificar.sh filament-5-12-2 1 'composer show filament/filament | grep -E "^versions : \* v5\.(1[2-9]|[2-9][0-9])\."'
.superpowers/minimax/filament-5-12-2/plan.md:43:bash $S/verificar.sh filament-5-12-2 1 '~/bin/carga-segura acceso-f5122-pest -- ./vendor/bin/pest'
.superpowers/minimax/filament-5-12-2/plan.md:44:bash $S/verificar.sh filament-5-12-2 1 '~/bin/carga-segura acceso-f5122-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
.superpowers/minimax/filament-5-12-2/plan.md:45:bash $S/verificar.sh filament-5-12-2 1 'composer audit --format=json | jq -e "[(.advisories // {}) | to_entries[] | select(.key | startswith(\"filament/\"))] | length == 0"'
.superpowers/minimax/filament-5-12-2/plan.md:46:bash $S/verificar.sh filament-5-12-2 1 './vendor/bin/pint --test'
.superpowers/minimax/filament-5-12-2/plan.md:63:bash $S/verificar.sh filament-5-12-2 final 'red-team-fuzzer .'
.superpowers/minimax/filament-5-12-2/plan.md:64:bash $S/verificar.sh filament-5-12-2 final 'universal-pattern-detector --with-semgrep .'
.superpowers/minimax/acceso-marca-tipo/plan.md:250:bash $S/verificar.sh acceso-marca-tipo 1 --rojo '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/Http/TwoFactorAuthenticationTest.php tests/Http/ExencionesTest.php'
.superpowers/minimax/acceso-marca-tipo/plan.md:257:bash $S/verificar.sh acceso-marca-tipo 1 '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/Http tests/Livewire'
.superpowers/minimax/acceso-marca-tipo/plan.md:286:bash $S/verificar.sh acceso-marca-tipo 2 '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/ReadmeTest.php'
.superpowers/minimax/acceso-marca-tipo/plan.md:292:bash $S/verificar.sh acceso-marca-tipo final '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest'
.superpowers/minimax/acceso-marca-tipo/plan.md:293:bash $S/verificar.sh acceso-marca-tipo final '~/bin/carga-segura acceso-stan -- ./vendor/bin/phpstan analyse --memory-limit=1G'
.superpowers/minimax/acceso-marca-tipo/plan.md:294:bash $S/verificar.sh acceso-marca-tipo final './vendor/bin/pint --test'
.superpowers/minimax/acceso-marca-tipo/plan.md:295:bash $S/verificar.sh acceso-marca-tipo final 'composer audit'
.superpowers/minimax/acceso-marca-tipo/plan.md:303:- Prohibido editar `verificacion.txt` a mano (solo `verificar.sh`).
.superpowers/minimax/acceso-sso-mfa/plan.md:267:Verificación roja (antes del código), registrada con verificar.sh:
.superpowers/minimax/acceso-sso-mfa/plan.md:269:bash $S/verificar.sh acceso-sso-mfa 1 --rojo '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/Http/ExencionesTest.php'
.superpowers/minimax/acceso-sso-mfa/plan.md:277:bash $S/verificar.sh acceso-sso-mfa 1 '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/Http/ExencionesTest.php'
.superpowers/minimax/acceso-sso-mfa/plan.md:296:bash $S/verificar.sh acceso-sso-mfa 2 --rojo '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/ReadmeTest.php'
.superpowers/minimax/acceso-sso-mfa/plan.md:332:bash $S/verificar.sh acceso-sso-mfa 2 '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/ReadmeTest.php'
.superpowers/minimax/acceso-sso-mfa/plan.md:346:bash $S/verificar.sh acceso-sso-mfa final '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest'
.superpowers/minimax/acceso-sso-mfa/plan.md:347:bash $S/verificar.sh acceso-sso-mfa final '~/bin/carga-segura acceso-stan -- ./vendor/bin/phpstan analyse --memory-limit=1G'
.superpowers/minimax/acceso-sso-mfa/plan.md:348:bash $S/verificar.sh acceso-sso-mfa final './vendor/bin/pint --test'
.superpowers/minimax/acceso-sso-mfa/plan.md:349:bash $S/verificar.sh acceso-sso-mfa final 'composer audit'
.superpowers/minimax/acceso-sso-mfa/plan.md:358:- `composer test:mariadb` (Docker), navegador o E2E: no se corren en este carril.

exec
/bin/bash -lc "find .github/workflows -maxdepth 1 -type f -printf '%f\\n' | sort; git status --short; git log -1 --format='%H %s'" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
exec
/bin/bash -lc "if test -r /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh; then nl -ba /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh | sed -n '1,260p'; else echo 'ci-github.sh no legible'; fi" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
exec
/bin/bash -lc "if test -r /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh; then nl -ba /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh | sed -n '1,260p'; else echo 'verificar.sh no legible'; fi" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
exec
/bin/bash -lc "rg -n '\"(scripts|test|stan|test:mariadb|audit|pint)|phpstan|symfony/process|symfony/yaml|laravel/testbench' composer.json composer.lock phpunit.xml* pest.php tests/TestCase.php 2>/dev/null | sed -n '1,220p'" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
 succeeded in 57ms:
     1	#!/usr/bin/env bash
     2	set -uo pipefail
     3	
     4	error() {
     5	  printf 'ci-github: %s\n' "$*" >&2
     6	}
     7	
     8	if ! command -v jq >/dev/null 2>&1; then
     9	  error 'falta la dependencia jq'
    10	  exit 2
    11	fi
    12	
    13	repo=''
    14	sha=''
    15	timeout_s=5400
    16	interval_s=120
    17	
    18	while (($#)); do
    19	  case "$1" in
    20	    --repo)
    21	      (($# >= 2)) || { error 'falta el valor de --repo'; exit 64; }
    22	      repo="$2"
    23	      shift 2
    24	      ;;
    25	    --sha)
    26	      (($# >= 2)) || { error 'falta el valor de --sha'; exit 64; }
    27	      sha="$2"
    28	      shift 2
    29	      ;;
    30	    --timeout)
    31	      (($# >= 2)) || { error 'falta el valor de --timeout'; exit 64; }
    32	      timeout_s="$2"
    33	      shift 2
    34	      ;;
    35	    --intervalo)
    36	      (($# >= 2)) || { error 'falta el valor de --intervalo'; exit 64; }
    37	      interval_s="$2"
    38	      shift 2
    39	      ;;
    40	    *)
    41	      error "argumento desconocido: $1"
    42	      exit 64
    43	      ;;
    44	  esac
    45	done
    46	
    47	if [[ ! "$repo" =~ ^[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+$ ]]; then
    48	  error 'el repo debe tener la forma dueño/repo'
    49	  exit 64
    50	fi
    51	owner="${repo%%/*}"
    52	repo_name="${repo#*/}"
    53	if [[ "$owner" == '.' || "$owner" == '..' || "$repo_name" == '.' || "$repo_name" == '..' ]]; then
    54	  error 'el dueño y el repo no pueden ser . ni ..'
    55	  exit 64
    56	fi
    57	
    58	if [[ -z "$sha" ]]; then
    59	  if ! sha="$(git rev-parse HEAD 2>/dev/null)"; then
    60	    error 'no se pudo obtener HEAD de un repo git'
    61	    exit 64
    62	  fi
    63	fi
    64	if [[ ! "$sha" =~ ^[[:xdigit:]]{40}$ ]]; then
    65	  error 'el sha debe tener 40 caracteres hexadecimales'
    66	  exit 64
    67	fi
    68	
    69	if [[ ! "$timeout_s" =~ ^[0-9]+$ ]] || (( timeout_s < 1 )); then
    70	  error 'el timeout debe ser un entero mayor o igual que 1'
    71	  exit 64
    72	fi
    73	if [[ ! "$interval_s" =~ ^[0-9]+$ ]] || (( interval_s < 1 )); then
    74	  if [[ "$interval_s" != 0 || "${CI_GITHUB_TEST:-}" != 1 ]]; then
    75	    error 'el intervalo debe ser un entero mayor o igual que 1'
    76	    exit 64
    77	  fi
    78	fi
    79	
    80	case "${owner,,}" in
    81	  graneros-municipalidad|muni-graneros) cuenta='muni-graneros' ;;
    82	  hefesto-spa|buguenocesar92) cuenta='buguenocesar92' ;;
    83	  *)
    84	    error "dueño sin cuenta asignada: $owner"
    85	    exit 64
    86	    ;;
    87	esac
    88	
    89	tmp_dir="${TMPDIR:-/tmp}/ci-github.$$"
    90	if ! (umask 077 && mkdir "$tmp_dir"); then
    91	  error 'no se pudo crear el directorio temporal'
    92	  exit 2
    93	fi
    94	trap 'rm -rf "$tmp_dir"' EXIT
    95	
    96	token=''
    97	if ! token="$(
    98	  env -u GH_HOST -u GH_ENTERPRISE_TOKEN -u GITHUB_ENTERPRISE_TOKEN -u GITHUB_TOKEN -u GH_TOKEN \
    99	    gh auth token --hostname github.com --user "$cuenta" 2>"$tmp_dir/token.err"
   100	)"; then
   101	  error "sin token para $cuenta"
   102	  exit 2
   103	fi
   104	if [[ -z "$token" ]]; then
   105	  error "sin token para $cuenta"
   106	  exit 2
   107	fi
   108	
   109	gh_api() {
   110	  local salida="$1"
   111	  local errores="$2"
   112	  shift 2
   113	  GH_TOKEN="$token" env -u GH_HOST -u GH_ENTERPRISE_TOKEN -u GITHUB_ENTERPRISE_TOKEN -u GITHUB_TOKEN \
   114	    gh api --hostname github.com "$@" >"$salida" 2>"$errores"
   115	}
   116	
   117	emitir_reporte() {
   118	  if [[ -f "$tmp_dir/reporte.tsv" ]]; then
   119	    cat "$tmp_dir/reporte.tsv"
   120	  fi
   121	  printf 'ci-github: %s@%s: %d checks, %d verdes, %d no verdes, %d pendientes\n' \
   122	    "$repo" "${sha:0:7}" "$ultimo_total" "$ultimo_verdes" "$ultimo_no_verdes" "$ultimo_pendientes"
   123	}
   124	
   125	inicio="$(date +%s)"
   126	fallidas=0
   127	tuvo_vuelta_buena=0
   128	tuvo_checks=0
   129	ultimo_total=0
   130	ultimo_verdes=0
   131	ultimo_no_verdes=0
   132	ultimo_pendientes=0
   133	
   134	while :; do
   135	  vuelta_ok=0
   136	  commit_ok=0
   137	  if gh_api "$tmp_dir/commit.json" "$tmp_dir/commit.err" "repos/$repo/commits/$sha"; then
   138	    commit_ok=1
   139	  fi
   140	
   141	  if (( !commit_ok )); then
   142	    if grep -Eq 'HTTP (404|422)' "$tmp_dir/commit.err"; then
   143	      error "el commit $sha no existe en $repo o la cuenta $cuenta no tiene acceso: empuja la rama o revisa la cuenta"
   144	      exit 3
   145	    fi
   146	  else
   147	    check_ok=0
   148	    status_ok=0
   149	    if gh_api "$tmp_dir/check-runs.json" "$tmp_dir/check-runs.err" --paginate "repos/$repo/commits/$sha/check-runs"; then
   150	      if jq -s '[.[].check_runs[]]' "$tmp_dir/check-runs.json" >"$tmp_dir/checks.json" 2>"$tmp_dir/jq.err"; then
   151	        check_ok=1
   152	      fi
   153	    fi
   154	    if (( check_ok )) && gh_api "$tmp_dir/status.json" "$tmp_dir/status.err" "repos/$repo/commits/$sha/status"; then
   155	      if jq -e . "$tmp_dir/status.json" >"$tmp_dir/status-valid.json" 2>"$tmp_dir/jq.err"; then
   156	        status_ok=1
   157	      fi
   158	    fi
   159	
   160	    if (( check_ok && status_ok )); then
   161	      if jq -r -n \
   162	        --slurpfile runs "$tmp_dir/checks.json" \
   163	        --slurpfile status "$tmp_dir/status-valid.json" '
   164	        def check_runs:
   165	          ($runs[0] // [])
   166	          | sort_by([(.name // ""), (.id // 0)])
   167	          | group_by(.name // "")
   168	          | map(.[-1])
   169	          | map({
   170	              clase: (if .status != "completed" then "pendiente"
   171	                      elif .conclusion == "success" or .conclusion == "skipped" or .conclusion == "neutral" then "verde"
   172	                      else "no_verde" end),
   173	              valor: (if .status != "completed" then "pendiente" else (.conclusion // "null") end),
   174	              nombre: (.name // ""),
   175	              url: (.html_url // "-")
   176	            });
   177	        def classic_statuses:
   178	          reduce (($status[0].statuses // [])[]) as $item
   179	            ({seen: {}, items: []};
   180	             if .seen[($item.context // "")] then .
   181	             else .seen[($item.context // "")] = true | .items += [$item]
   182	               end)
   183	          | .items
   184	          | map({
   185	              clase: (if .state == "pending" then "pendiente"
   186	                      elif .state == "success" then "verde"
   187	                      else "no_verde" end),
   188	              valor: (.state // "null"),
   189	              nombre: (.context // ""),
   190	              url: (.target_url // "-")
   191	            });
   192	        (check_runs + classic_statuses)
   193	        | sort_by(.nombre)
   194	        | .[]
   195	        | [.clase, .valor, .nombre, .url]
   196	        | @tsv
   197	      ' >"$tmp_dir/reporte.tsv" 2>"$tmp_dir/jq.err"; then
   198	        vuelta_ok=1
   199	      fi
   200	    fi
   201	  fi
   202	
   203	  if (( vuelta_ok )); then
   204	    fallidas=0
   205	    tuvo_vuelta_buena=1
   206	    ultimo_total=0
   207	    ultimo_verdes=0
   208	    ultimo_no_verdes=0
   209	    ultimo_pendientes=0
   210	    : >"$tmp_dir/reporte-formateado.tsv"
   211	    while IFS=$'\t' read -r clase valor nombre url; do
   212	      [[ -n "$clase" ]] || continue
   213	      printf '%s\t%s\t%s\n' "$valor" "$nombre" "$url" >>"$tmp_dir/reporte-formateado.tsv"
   214	      ultimo_total=$((ultimo_total + 1))
   215	      case "$clase" in
   216	        verde) ultimo_verdes=$((ultimo_verdes + 1)) ;;
   217	        no_verde) ultimo_no_verdes=$((ultimo_no_verdes + 1)) ;;
   218	        pendiente) ultimo_pendientes=$((ultimo_pendientes + 1)) ;;
   219	      esac
   220	    done <"$tmp_dir/reporte.tsv"
   221	    mv "$tmp_dir/reporte-formateado.tsv" "$tmp_dir/reporte.tsv"
   222	    if (( ultimo_total > 0 )); then
   223	      tuvo_checks=1
   224	    fi
   225	    if (( ultimo_total > 0 && ultimo_pendientes == 0 )); then
   226	      emitir_reporte
   227	      if (( ultimo_no_verdes > 0 )); then
   228	        exit 1
   229	      fi
   230	      exit 0
   231	    fi
   232	  else
   233	    fallidas=$((fallidas + 1))
   234	    if (( fallidas >= 5 )); then
   235	      if (( tuvo_vuelta_buena )); then
   236	        emitir_reporte
   237	      fi
   238	      error 'API de GitHub no disponible'
   239	      exit 2
   240	    fi
   241	  fi
   242	
   243	  ahora="$(date +%s)"
   244	  if (( ahora - inicio >= timeout_s )); then
   245	    if (( !tuvo_vuelta_buena )); then
   246	      error 'API de GitHub no disponible'
   247	      exit 2
   248	    fi
   249	    if (( !tuvo_checks )); then
   250	      emitir_reporte
   251	      error "no hay checks para $sha: ¿el workflow corre en esta rama?"
   252	      exit 4
   253	    fi
   254	    emitir_reporte
   255	    exit 124
   256	  fi
   257	  if (( interval_s > 0 )); then
   258	    sleep "$interval_s"
   259	  fi
   260	done

 succeeded in 62ms:
     1	#!/usr/bin/env bash
     2	# verificar.sh: registra una verificación con su CÓDIGO DE SALIDA real.
     3	#
     4	# El constructor (minimax-construye.sh) deja con este script la evidencia de cada comando del
     5	# plan en <repo>/.superpowers/minimax/<slug>/verificacion.txt: la salida Y el código de salida.
     6	# Con `tee` el código se pierde (la tubería devuelve el del tee), y un verificacion.txt sin
     7	# código no distingue un test en verde de uno en rojo.
     8	#
     9	# Uso: bash verificar.sh <slug> <tarea|final> [--rojo] '<comando>'
    10	#
    11	#   <slug>    identificador de la tarea (^[a-z0-9][a-z0-9._-]*$)
    12	#   <tarea>   número de tarea del plan, o 'final' para la verificación de cierre
    13	#   --rojo    el comando TIENE que fallar (el test rojo del TDD): sale 0 si falló y 1 si pasó
    14	#   <comando> una sola cadena; se corre con `bash -c` en la raíz del repo
    15	#
    16	# Lo que queda escrito en verificacion.txt:
    17	#   ### VERIFICAR inicio tarea=<t> rojo=<0|1> cmd=<comando>
    18	#   <salida del comando>          (las líneas que empiezan con '### VERIFICAR' van con '| ' arriba)
    19	#   ### VERIFICAR fin tarea=<t> rojo=<0|1> exit=<código real del comando>
    20	#
    21	# Y lo MISMO, byte a byte, en el espejo: <estado>/minimax-arquitecto/<id>/<slug>/verificacion.espejo.
    22	# El espejo vive fuera del repo: es lo que permite a la compuerta de entrega distinguir un
    23	# verificacion.txt que escribió verificar.sh de uno editado, recortado o renombrado a mano.
    24	#
    25	# Salidas: el código del comando (sin --rojo); 0 si el comando falló y 1 si pasó (con --rojo);
    26	# 64 si el slug, la tarea o el comando no valen; 75 si hay otra verificación del mismo slug en
    27	# curso; 65 si verificacion.txt tiene un bloque abierto (la verificación anterior se cortó).
    28	#
    29	# El comando se evalúa con `bash -c` a propósito: es el comando de verificación del plan, con
    30	# la misma confianza que el código que verifica (lo corre el constructor, que ya ejecuta
    31	# comandos del plan con permisos abiertos). No es entrada de un usuario externo: aceptar el
    32	# comando como una sola cadena es lo que permite tuberías y `set -o pipefail` en la verificación.
    33	set -uo pipefail
    34	
    35	error() { printf 'verificar.sh: %s\n' "$*" >&2; }
    36	
    37	# La última marca de verificacion.txt (línea y texto): los deja _hay_bloque_abierto.
    38	MARCA_NUM=""
    39	MARCA_LINEA=""
    40	
    41	# _con_prefijo: pasa la salida del comando tal cual, pero con '| ' delante de las líneas que
    42	# empiezan por '### VERIFICAR': un comando no puede falsificar una marca del protocolo.
    43	_con_prefijo() {
    44	  local linea
    45	  while IFS= read -r linea || [[ -n "$linea" ]]; do
    46	    if [[ "$linea" == '### VERIFICAR'* ]]; then
    47	      printf '| %s\n' "$linea"
    48	    else
    49	      printf '%s\n' "$linea"
    50	    fi
    51	  done
    52	}
    53	
    54	# _anexar: anexa una línea a verificacion.txt Y al espejo, con los mismos bytes y en el mismo
    55	# orden. Si el espejo no se puede escribir, avisa y sigue: el espejo nunca cambia el resultado
    56	# de una verificación.
    57	_anexar() {
    58	  printf '%s\n' "$1" >> "$verificacion" || { error "no se pudo escribir en $verificacion"; exit 1; }
    59	  if [[ -n "$ESPEJO" ]]; then
    60	    printf '%s\n' "$1" >> "$ESPEJO" 2>/dev/null || error "no se pudo escribir el espejo $ESPEJO"
    61	  fi
    62	}
    63	
    64	# _hay_bloque_abierto <verificacion.txt>: verdadero si la última marca del archivo es un 'inicio'
    65	# sin su 'fin' (la verificación anterior se cortó: el constructor murió, lo mataron o se terminó
    66	# la cuota). Deja el número de línea y el texto de esa marca en MARCA_NUM y MARCA_LINEA.
    67	_hay_bloque_abierto() {
    68	  local archivo="$1" n=0 linea
    69	  MARCA_NUM=""
    70	  MARCA_LINEA=""
    71	  [[ -f "$archivo" ]] || return 1
    72	  while IFS= read -r linea || [[ -n "$linea" ]]; do
    73	    n=$((n + 1))
    74	    # Solo cuentan las marcas del protocolo: las líneas '| ### VERIFICAR ...' son salida del
    75	    # comando, no marcas.
    76	    if [[ "$linea" == '### VERIFICAR '* ]]; then
    77	      MARCA_NUM="$n"
    78	      MARCA_LINEA="$linea"
    79	    fi
    80	  done < "$archivo"
    81	  [[ "$MARCA_LINEA" == '### VERIFICAR inicio '* ]]
    82	}
    83	
    84	if (( $# < 3 )); then
    85	  error "uso: verificar.sh <slug> <tarea|final> [--rojo] '<comando>'"
    86	  exit 64
    87	fi
    88	slug="$1"
    89	tarea="$2"
    90	shift 2
    91	rojo=0
    92	if [[ "${1:-}" == "--rojo" ]]; then
    93	  rojo=1
    94	  shift
    95	fi
    96	if (( $# < 1 )) || [[ -z "${1:-}" ]]; then
    97	  error "falta el comando a verificar"
    98	  exit 64
    99	fi
   100	comando="$1"
   101	
   102	[[ "$slug" =~ ^[a-z0-9][a-z0-9._-]*$ ]] || { error "slug inválido: '$slug'"; exit 64; }
   103	[[ "$tarea" =~ ^[0-9]+$ || "$tarea" == "final" ]] || { error "tarea inválida: '$tarea'"; exit 64; }
   104	
   105	raiz="$(git rev-parse --show-toplevel 2>/dev/null)" || {
   106	  error "no se está dentro de un repo git"
   107	  exit 64
   108	}
   109	verificacion="$raiz/.superpowers/minimax/$slug/verificacion.txt"
   110	mkdir -p "$(dirname "$verificacion")" || { error "no se pudo crear $(dirname "$verificacion")"; exit 1; }
   111	# El comando se corre en la raíz del repo, no en el subdirectorio desde el que se invocó.
   112	cd "$raiz" || { error "no se pudo entrar en la raíz del repo ($raiz)"; exit 1; }
   113	
   114	# El espejo: la misma evidencia, byte a byte, pero FUERA del repo. La ruta es la del estado del
   115	# slug, la misma que calcula comun.sh:iniciar (id = basename de la raíz + sha256 de su realpath).
   116	# Si no se puede escribir, se avisa y se sigue: el espejo nunca cambia el resultado de la
   117	# verificación, solo deja la evidencia sin contraste.
   118	id="$(basename "$raiz")-$(printf '%s' "$(realpath "$raiz")" | sha256sum | cut -c1-12)"
   119	ruta_espejo="${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/$id/$slug/verificacion.espejo"
   120	espejo_dir="$(dirname "$ruta_espejo")"
   121	ESPEJO=""
   122	
   123	# El candado: una sola verificación por slug a la vez. Vive en el estado del slug (fuera del repo);
   124	# si ese directorio no se pudo crear, al lado de verificacion.txt, con un nombre que no casa con
   125	# 'verificacion*' (la compuerta de entrega rechaza la evidencia hermana).
   126	lock_fd=""
   127	candidatos=()
   128	mkdir -p "$espejo_dir" 2>/dev/null && candidatos+=("$espejo_dir/verificar.lock")
   129	candidatos+=("$(dirname "$verificacion")/.verificar.lock")
   130	for cand in "${candidatos[@]}"; do
   131	  ( : >> "$cand" ) 2>/dev/null || continue
   132	  exec {lock_fd}>>"$cand" || continue
   133	  break
   134	done
   135	if [[ -z "$lock_fd" ]]; then
   136	  error "no se pudo crear el candado de verificación"
   137	  exit 1
   138	fi
   139	# El candado vive hasta que el script termina. Si no se obtiene, hay otra verificación del mismo
   140	# slug en curso: esta no anexa nada y no es un bloque cortado.
   141	if ! flock -n "$lock_fd"; then
   142	  error "otra verificación en curso para $slug; espera a que termine."
   143	  exit 75
   144	fi
   145	
   146	# Un bloque abierto: la última marca de verificacion.txt es un 'inicio' sin su 'fin'. Anexar
   147	# encima lo deja peor (la compuerta lo rechaza tarde); la única salida es rehacer con un slug r2.
   148	if _hay_bloque_abierto "$verificacion"; then
   149	  mensaje="bloque abierto en verificacion.txt (línea $MARCA_NUM: $MARCA_LINEA): la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero."
   150	  error "$mensaje"
   151	  printf '%s verificar.sh: %s\n' "$(date -Iseconds)" "$mensaje" >> "$(dirname "$verificacion")/bloqueo.md" \
   152	    || error "no se pudo escribir el bloqueo en $(dirname "$verificacion")/bloqueo.md"
   153	  exit 65
   154	fi
   155	
   156	# El espejo se abre recién después de las guardas: mientras no se verificó nada, no se escribe.
   157	if : >> "$ruta_espejo" 2>/dev/null; then
   158	  ESPEJO="$ruta_espejo"
   159	else
   160	  error "no se pudo escribir el espejo $ruta_espejo"
   161	fi
   162	
   163	# El comando va en una sola línea: un salto de línea en el medio rompería el protocolo.
   164	cmd_linea="$(printf '%s' "$comando" | tr '\n' ' ')"
   165	_anexar "$(printf '### VERIFICAR inicio tarea=%s rojo=%d cmd=%s' "$tarea" "$rojo" "$cmd_linea")"
   166	
   167	# El código de salida real del comando (no el de la tubería): lo escribe el propio comando.
   168	finc="$(mktemp "${TMPDIR:-/tmp}/verificar.XXXXXX")" || { error "no se pudo crear el temporal"; exit 1; }
   169	trap 'rm -f "$finc"' EXIT
   170	# Los destinos del tee: el archivo del repo y el espejo. Los dos reciben los mismos bytes.
   171	destinos=(-a "$verificacion")
   172	if [[ -n "$ESPEJO" ]]; then
   173	  destinos+=(-a "$ESPEJO")
   174	fi
   175	{ bash -c "$comando" 2>&1; printf '%s' "$?" > "$finc"; } | _con_prefijo | tee "${destinos[@]}"
   176	rc="$(cat "$finc" 2>/dev/null || echo 1)"
   177	[[ "$rc" =~ ^[0-9]+$ ]] || rc=1
   178	
   179	_anexar "$(printf '### VERIFICAR fin tarea=%s rojo=%d exit=%s' "$tarea" "$rojo" "$rc")"
   180	
   181	if (( rojo == 1 )); then
   182	  # El test rojo del TDD: si el comando pasó, la prueba no probó nada.
   183	  (( rc != 0 )) && exit 0
   184	  exit 1
   185	fi
   186	exit "$rc"

 succeeded in 63ms:
phpunit.xml:13:        <env name="APP_ENV" value="testing"/>
composer.json:47:            "Hefesto\\Acceso\\Tests\\": "tests/"
composer.json:50:    "scripts": {
composer.json:51:        "test": "pest",
composer.json:52:        "test:mariadb": "tools/pest-mariadb.sh",
composer.json:53:        "stan": "phpstan analyse --memory-limit=1G",
composer.json:54:        "lint": "pint --test",
composer.json:59:    "scripts-descriptions": {
composer.json:60:        "test": "Suite completa del paquete (Testbench + SQLite en memoria).",
composer.json:61:        "test:mariadb": "La misma suite contra un MariaDB desechable (Docker). Obligatorio antes de publicar una versión: las migraciones del paquete corren en producción sobre MariaDB, no sobre SQLite.",
composer.json:62:        "stan": "PHPStan nivel 8 sobre src/.",
composer.lock:31:                "phpstan/phpstan": "^2.0",
composer.lock:242:                "phpstan/phpstan": "2.2.13",
composer.lock:243:                "phpstan/phpstan-phpunit": "2.0.18",
composer.lock:472:                "phpstan/phpstan": "^2.1.31",
composer.lock:473:                "phpstan/phpstan-deprecation-rules": "^2.0.3",
composer.lock:540:                "phpstan/phpstan": "^1.12 || ^2",
composer.lock:541:                "phpstan/phpstan-deprecation-rules": "^1 || ^2",
composer.lock:542:                "phpstan/phpstan-phpunit": "^1 || ^2",
composer.lock:543:                "phpstan/phpstan-strict-rules": "^1.1 || ^2",
composer.lock:607:                "phpstan/phpstan": "<2.2.2"
composer.lock:610:                "phpstan/phpstan": "^2",
composer.lock:611:                "phpstan/phpstan-deprecation-rules": "^2",
composer.lock:612:                "phpstan/phpstan-strict-rules": "^2",
composer.lock:617:                "phpstan": {
composer.lock:788:                "phpstan/phpstan": "^0.12.42",
composer.lock:864:                "phpstan/phpstan": "^1.12 || ^2.0",
composer.lock:865:                "phpstan/phpstan-phpunit": "^1.4 || ^2.0",
composer.lock:866:                "phpstan/phpstan-strict-rules": "^1.6 || ^2.0",
composer.lock:954:                "phpstan/phpstan": "^2",
composer.lock:1031:                "phpstan/extension-installer": "^1.4.3",
composer.lock:1032:                "phpstan/phpstan": "^2.1.31",
composer.lock:1654:                "phpstan/phpstan": "^2",
composer.lock:2306:                "symfony/process": "^7.4.5 || ^8.0.5",
composer.lock:2381:                "phpstan/phpstan": "2.3.5",
composer.lock:2510:                "phpstan/phpstan": "^1.12.28",
composer.lock:2511:                "phpstan/phpstan-mockery": "^1.1.3"
composer.lock:2561:                "phpstan/phpstan": "^2.0",
composer.lock:2634:                "phpstan/phpstan": "^2.0.0",
composer.lock:2638:                "symfony/process": "^5.4 | ^6.0 | ^7.0 || ^8.0",
composer.lock:2639:                "symfony/yaml": "^2.3 | ^3.0 | ^4.0 | ^5.0 | ^6.0 | ^7.0 || ^8.0",
composer.lock:2644:                "symfony/yaml": "v2.3+ required if using the Front Matter extension"
composer.lock:2728:                "phpstan/phpstan": "^1.8.2",
composer.lock:2813:                "phpstan/phpstan": "^2.3.6",
composer.lock:2814:                "phpstan/phpstan-deprecation-rules": "^2.0.5",
composer.lock:2815:                "phpstan/phpstan-phpunit": "^2.1.2",
composer.lock:2816:                "phpstan/phpstan-strict-rules": "^2.1.1",
composer.lock:2928:                "phpstan/phpstan": "^1.10",
composer.lock:3037:                "phpstan/phpstan": "^0.12.68",
composer.lock:3449:                "phpstan/phpstan": "^2",
composer.lock:3450:                "phpstan/phpstan-deprecation-rules": "^2",
composer.lock:3451:                "phpstan/phpstan-strict-rules": "^2",
composer.lock:3555:                "phpstan/extension-installer": "^1.4.3",
composer.lock:3556:                "phpstan/phpstan": "^2.3.7",
composer.lock:3570:                "phpstan": {
composer.lock:3648:                "nette/phpstan-rules": "^1.0",
composer.lock:3651:                "phpstan/extension-installer": "^1.4@stable",
composer.lock:3652:                "phpstan/phpstan": "^2.1.40@stable",
composer.lock:3718:                "nette/phpstan-rules": "^1.0.7",
composer.lock:3720:                "phpstan/extension-installer": "^1.4@stable",
composer.lock:3721:                "phpstan/phpstan": "^2.3@stable",
composer.lock:3789:                "nette/phpstan-rules": "^1.0",
composer.lock:3791:                "phpstan/extension-installer": "^1.4@stable",
composer.lock:3792:                "phpstan/phpstan": "^2.1@stable",
composer.lock:3881:                "phpstan/phpstan": "^1.12.34",
composer.lock:3882:                "phpstan/phpstan-strict-rules": "^1.6.2",
composer.lock:3884:                "thecodingmachine/phpstan-strict-rules": "^1.0.0"
composer.lock:3972:                "phpstan/phpstan": "^2.1.32",
composer.lock:3973:                "phpstan/phpstan-phpunit": "^2.0.8",
composer.lock:3974:                "phpstan/phpstan-strict-rules": "^2.0.7",
composer.lock:4200:                "phpstan/phpstan": "^1.0|^2.0",
composer.lock:4201:                "phpstan/phpstan-phpunit": "^1.0|^2.0",
composer.lock:4267:                "phpstan/phpstan": "^2.0",
composer.lock:4284:                    "PragmaRX\\Google2FAQRCode\\Tests\\": "tests/"
composer.lock:4747:                "jangregor/phpstan-prophecy": "^2.1",
composer.lock:4752:                "phpstan/extension-installer": "^1.4",
composer.lock:4753:                "phpstan/phpstan": "^2.1",
composer.lock:4754:                "phpstan/phpstan-mockery": "^2.0",
composer.lock:4755:                "phpstan/phpstan-phpunit": "^2.0",
composer.lock:4833:                "phpstan/extension-installer": "^1.4.3",
composer.lock:4834:                "phpstan/phpstan": "^2.3.5",
composer.lock:4835:                "phpstan/phpstan-mockery": "^2.0.0",
composer.lock:4836:                "phpstan/phpstan-phpunit": "^2.1.2",
composer.lock:4903:                "phpstan/extension-installer": "^1.1",
composer.lock:4904:                "phpstan/phpstan-deprecation-rules": "^1.0|^2.0",
composer.lock:4905:                "phpstan/phpstan-phpunit": "^1.0|^2.0",
composer.lock:5054:                "phpstan/phpstan": "^1.12 || ^2.0",
composer.lock:5059:                "phpstan": {
composer.lock:5061:                        "phpstan-extension.neon"
composer.lock:5179:                "symfony/process": "^5.4|^6.4|^7.1|^8.0"
composer.lock:5344:                "symfony/process": "^7.4|^8.0",
composer.lock:5768:                "standards"
composer.lock:6063:                "phpstan/phpdoc-parser": "^1.0|^2.0",
composer.lock:6080:                "symfony/process": "^7.4|^8.0",
composer.lock:6180:                "symfony/process": "^7.4|^8.0",
composer.lock:6266:                "symfony/process": "^7.4|^8.0",
composer.lock:6272:                "symfony/process": "For PGP/MIME signing and encryption support"
composer.lock:7323:            "name": "symfony/process",
composer.lock:7327:                "url": "https://github.com/symfony/process.git",
composer.lock:7332:                "url": "https://api.github.com/repos/symfony/process/zipball/2c176461fd9614ffa1bb292ca7c95205d0e928c9",
composer.lock:7372:                "source": "https://github.com/symfony/process/tree/v8.2.0"
composer.lock:7428:                "symfony/yaml": "^7.4|^8.0"
composer.lock:7546:                "standards"
composer.lock:7707:                "symfony/yaml": "^7.4|^8.0"
composer.lock:7817:                "standards"
composer.lock:7952:                "symfony/process": "^7.4|^8.0",
composer.lock:8035:                "phpstan/phpstan": "^2.0",
composer.lock:8036:                "phpstan/phpstan-phpunit": "^2.0",
composer.lock:8326:                "symfony/process": "^7.4.5 || ^8.0.5"
composer.lock:8333:                "phpstan/phpstan": "^2.1.44",
composer.lock:8334:                "phpstan/phpstan-deprecation-rules": "^2.0.4",
composer.lock:8335:                "phpstan/phpstan-phpunit": "^2.0.16",
composer.lock:8336:                "phpstan/phpstan-strict-rules": "^2.0.10",
composer.lock:8373:                "testing"
composer.lock:8409:                "phpstan/phpstan": "^1.11",
composer.lock:8488:                "phpstan/phpstan": "^1.11 || ^2.0",
composer.lock:8489:                "phpstan/phpstan-strict-rules": "^1.1 || ^2.0",
composer.lock:8552:                "phpstan/phpstan": "1.4.10 || 2.1.30",
composer.lock:8553:                "phpstan/phpstan-phpunit": "^1.0 || ^2",
composer.lock:8661:                "phpstan/extension-installer": "^1.2.0",
composer.lock:8662:                "phpstan/phpstan": "^2.0",
composer.lock:8663:                "phpstan/phpstan-deprecation-rules": "^2.0.0",
composer.lock:8664:                "phpstan/phpstan-phpunit": "^2.0",
composer.lock:8665:                "phpstan/phpstan-strict-rules": "^2.0",
composer.lock:8799:                "phpstan/phpstan": "^2.1",
composer.lock:8800:                "phpstan/phpstan-phpunit": "^2.0",
composer.lock:8821:                "test"
composer.lock:8891:                    "Hefesto\\Shared\\Tests\\": "tests/"
composer.lock:8894:            "scripts": {
composer.lock:8895:                "test": [
composer.lock:8898:                "test:mariadb": [
composer.lock:8901:                "test:pgsql": [
composer.lock:8963:                    "Hefesto\\Ui\\Tests\\": "tests/",
composer.lock:8967:            "scripts": {
composer.lock:8968:                "test": [
composer.lock:8971:                "stan": [
composer.lock:8972:                    "phpstan analyse --memory-limit=1G"
composer.lock:8975:                    "pint --test"
composer.lock:9046:                "phpstan/phpstan": "^2.0",
composer.lock:9109:                "phpstan/phpstan": "^2.4.0"
composer.lock:9118:                "phpstan/phpstan-deprecation-rules": "^2.0.1",
composer.lock:9125:            "type": "phpstan-extension",
composer.lock:9127:                "phpstan": {
composer.lock:9151:            "description": "Larastan - Discover bugs in your code without running it. A phpstan/phpstan extension for Laravel",
composer.lock:9205:                "phpstan/phpstan": "^1.12.27",
composer.lock:9207:                "symfony/yaml": "^7.0|^8.0"
composer.lock:9347:                "phpstan/phpstan": "^1.10",
composer.lock:9461:                "test",
composer.lock:9462:                "test double",
composer.lock:9463:                "testing"
composer.lock:9712:                "symfony/yaml": "^7.4.0|^8.0.0"
composer.lock:9719:                "phpstan/phpstan": "^2.1.14",
composer.lock:9786:                "phpstan/phpstan": "^2.1.17",
composer.lock:9788:                "symfony/yaml": "^7.4|^8.0"
composer.lock:9850:                "phpstan/phpstan": "2.2.14",
composer.lock:9852:                "symfony/process": "^6.0|^7.0|^8.0"
composer.lock:9906:                "symfony/process": "^7.4.5|^8.0.5",
composer.lock:9907:                "symfony/yaml": "^7.4|^8.0",
composer.lock:9930:                "testing"
composer.lock:9972:                "phpstan/phpstan": "2.2.16",
composer.lock:9975:                "symfony/process": "^7.4.5|^8.0.5",
composer.lock:9976:                "symfony/yaml": "^7.4.0|^8.0.0",
composer.lock:9988:                "symfony/process": "Required to use Orchestra\\Testbench\\remote function (^7.4|^8.0).",
composer.lock:9989:                "symfony/yaml": "Required for Testbench CLI (^7.4|^8.0).",
composer.lock:9993:                "testbench"
composer.lock:10023:                "testing"
composer.lock:10056:                "symfony/process": "^7.4|^8.0",
composer.lock:10057:                "symfony/yaml": "^7.4|^8.0"
composer.lock:10062:                "phpstan/phpstan": "^2.1.33",
composer.lock:10090:                "testing"
composer.lock:10123:                "symfony/process": "^7.4.13|^8.1.0"
composer.lock:10166:                "phpstan": {
composer.lock:10196:                "test",
composer.lock:10197:                "testing",
composer.lock:10263:                "test",
composer.lock:10264:                "testing",
composer.lock:10337:                "test",
composer.lock:10338:                "testing",
composer.lock:10409:                "test",
composer.lock:10410:                "testing",
composer.lock:10479:                "test",
composer.lock:10480:                "testing",
composer.lock:10624:                "phpstan/phpstan": "^1.8",
composer.lock:10684:                "phpstan/phpdoc-parser": "^2.0",
composer.lock:10689:                "phpstan/extension-installer": "^1.1",
composer.lock:10690:                "phpstan/phpstan": "^1.8",
composer.lock:10691:                "phpstan/phpstan-mockery": "^1.1",
composer.lock:10692:                "phpstan/phpstan-webmozart-assert": "^1.2",
composer.lock:10747:                "phpstan/phpdoc-parser": "^2.0"
composer.lock:10752:                "phpstan/extension-installer": "^1.4",
composer.lock:10753:                "phpstan/phpstan": "^2.1",
composer.lock:10754:                "phpstan/phpstan-phpunit": "^2.0",
composer.lock:10788:            "name": "phpstan/phpdoc-parser",
composer.lock:10792:                "url": "https://github.com/phpstan/phpdoc-parser.git",
composer.lock:10797:                "url": "https://api.github.com/repos/phpstan/phpdoc-parser/zipball/1bc0488cf416c438c4b2194bebf57840f16c1eb6",
composer.lock:10808:                "phpstan/extension-installer": "^1.0",
composer.lock:10809:                "phpstan/phpstan": "^2.0",
composer.lock:10810:                "phpstan/phpstan-phpunit": "^2.0",
composer.lock:10811:                "phpstan/phpstan-strict-rules": "^2.0",
composer.lock:10813:                "symfony/process": "^5.2"
composer.lock:10829:                "issues": "https://github.com/phpstan/phpdoc-parser/issues",
composer.lock:10830:                "source": "https://github.com/phpstan/phpdoc-parser/tree/2.6.1"
composer.lock:10835:            "name": "phpstan/phpstan",
composer.lock:10839:                "url": "https://api.github.com/repos/phpstan/phpstan/zipball/ea68c21b4f16a6969196a8c663dcf58e7bae5504",
composer.lock:10847:                "phpstan/phpstan-shim": "*"
composer.lock:10850:                "phpstan",
composer.lock:10851:                "phpstan.phar"
composer.lock:10880:                "docs": "https://phpstan.org/user-guide/getting-started",
composer.lock:10881:                "forum": "https://github.com/phpstan/phpstan/discussions",
composer.lock:10882:                "issues": "https://github.com/phpstan/phpstan/issues",
composer.lock:10883:                "security": "https://github.com/phpstan/phpstan/security/policy",
composer.lock:10884:                "source": "https://github.com/phpstan/phpstan-src"
composer.lock:10892:                    "url": "https://github.com/phpstan",
composer.lock:10958:                "testing",
composer.lock:11329:                "testing",
composer.lock:11662:                "symfony/process": "^7.4.17"
composer.lock:12460:                "phpstan/extension-installer": "^1.4.3",
composer.lock:12461:                "phpstan/phpstan": "^1.12.6",
composer.lock:12574:            "name": "symfony/yaml",
composer.lock:12578:                "url": "https://github.com/symfony/yaml.git",

 succeeded in 72ms:
ci.yml
49e50291d8be2fb4910db3dafcecbfd112b9071b Merge pull request #14 from buguenocesar92/feature/acceso-sso-exige-mfa

exec
/bin/bash -lc "nl -ba composer.json | sed -n '1,95p'; nl -ba phpstan.neon 2>/dev/null || true; nl -ba tests/Pest.php 2>/dev/null || true; nl -ba tests/TestCase.php | sed -n '1,130p'" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
exec
/bin/bash -lc "git show 49e50291d8be2fb4910db3dafcecbfd112b9071b:.github/workflows/ci.yml | nl -ba | sed -n '1,150p'; git diff --stat 49e50291d8be2fb4910db3dafcecbfd112b9071b -- .github/workflows/ci.yml tests/CiSinXeonTest.php" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
exec
/bin/bash -lc "rg -n --hidden --glob '"'!vendor/**'"' --glob '"'!/.git/**'"' 'permissions:|pull_request_target|workflow_dispatch|workflow_call|uses:|docker run|image:' .github .superpowers/minimax/sin-xeon/plan.md | sed -n '1,220p'" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
 succeeded in 22ms:
     1	name: CI
     2	on:
     3	  push:
     4	    branches: [main, develop]
     5	  pull_request:
     6	    branches: [main, develop]
     7	
     8	# Solo lectura: ningún paso escribe en el repo con el GITHUB_TOKEN.
     9	permissions:
    10	  contents: read
    11	
    12	jobs:
    13	  test:
    14	    name: Pint + PHPStan + Pest
    15	    # Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca
    16	    # corren en hardware propio.
    17	    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
    18	    defaults:
    19	      run:
    20	        working-directory: hefesto-laravel-acceso
    21	    steps:
    22	      - uses: actions/checkout@v4
    23	        with:
    24	          path: hefesto-laravel-acceso
    25	      - uses: shivammathur/setup-php@v2
    26	        with:
    27	          php-version: '8.4'
    28	          coverage: none
    29	      # hefesto-laravel-ui y hefesto-laravel-shared son repositorios `vcs`
    30	      # privados (ver composer.json): sin credenciales composer no los puede
    31	      # clonar y el job cae antes de correr una sola prueba. El token es de
    32	      # SOLO LECTURA y vive como secreto del repositorio; nunca en el archivo.
    33	      - name: composer install
    34	        env:
    35	          COMPOSER_AUTH: '{"github-oauth":{"github.com":"${{ secrets.HEFESTO_READ_TOKEN }}"}}'
    36	        run: composer install --no-progress --prefer-dist
    37	      - name: Pint (linter)
    38	        run: ./vendor/bin/pint --test
    39	      # Desde la raíz del paquete a propósito: Larastan lee testbench.yaml del
    40	      # directorio actual para levantar el provider y validar las vistas.
    41	      - name: PHPStan (nivel 8, sin baseline)
    42	        run: ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
    43	      - name: Pest
    44	        run: ./vendor/bin/pest
    45	
    46	      # Este paquete es la puerta de entrada de los sistemas de Hefesto:
    47	      # un aviso de seguridad suyo se reparte por todo el ecosistema. Bloquea a
    48	      # propósito -sin `|| true`-: un job que informa y no corta no lo lee nadie.
    49	      - name: Auditoría de dependencias (composer audit)
    50	        run: composer audit --no-dev --format=plain
    51	
    52	  # La misma suite contra el motor de producción del ecosistema.
    53	  #
    54	  # No es redundante con el job de arriba. Este paquete trae dos migraciones que
    55	  # corren en todos los sistemas —las columnas del segundo factor y el vaciado de
    56	  # `remember_token`— y sus pruebas de sesión escriben en `users`. Una sentencia
    57	  # que SQLite acepta y MariaDB rechaza dejaría a un sistema sin poder entrar
    58	  # con la suite en verde; en laravel-shared ya pasó (un UPDATE de ruta JSON que
    59	  # SQLite tragó y MariaDB no). La diferencia de motor es la que ve esa clase de
    60	  # defecto; ninguna revisión de código la vio.
    61	  test-mariadb:
    62	    name: Pest sobre MariaDB
    63	    # Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca
    64	    # corren en hardware propio.
    65	    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
    66	    services:
    67	      mariadb:
    68	        image: mariadb:11
    69	        env:
    70	          MARIADB_ROOT_PASSWORD: secret
    71	          MARIADB_DATABASE: prueba
    72	        ports:
    73	          - 33061:3306
    74	        options: >-
    75	          --health-cmd="mariadb-admin ping -h127.0.0.1 --protocol=tcp -uroot -psecret"
    76	          --health-interval=5s
    77	          --health-timeout=5s
    78	          --health-retries=20
    79	    defaults:
    80	      run:
    81	        working-directory: hefesto-laravel-acceso
    82	    steps:
    83	      - uses: actions/checkout@v4
    84	        with:
    85	          path: hefesto-laravel-acceso
    86	      - uses: shivammathur/setup-php@v2
    87	        with:
    88	          php-version: '8.4'
    89	          coverage: none
    90	      # hefesto-laravel-ui y hefesto-laravel-shared son repositorios `vcs`
    91	      # privados (ver composer.json): sin credenciales composer no los puede
    92	      # clonar y el job cae antes de correr una sola prueba. El token es de
    93	      # SOLO LECTURA y vive como secreto del repositorio; nunca en el archivo.
    94	      - name: composer install
    95	        env:
    96	          COMPOSER_AUTH: '{"github-oauth":{"github.com":"${{ secrets.HEFESTO_READ_TOKEN }}"}}'
    97	        run: composer install --no-progress --prefer-dist
    98	      - name: Pest (MariaDB)
    99	        env:
   100	          HEFESTO_MARIADB_HOST: 127.0.0.1
   101	          HEFESTO_MARIADB_PORT: 33061
   102	        run: ./vendor/bin/pest
   103	
   104	      # Este job no puede probar su propio nombre. Sin la variable, la suite
   105	      # corre en SQLite y sale con 0: el mismo verde que este job imprimiría si
   106	      # alguien renombrara o borrara `HEFESTO_MARIADB_HOST` del paso de arriba. Así
   107	      # que la evidencia se busca donde no se puede fingir: en el servidor. Si
   108	      # la suite corrió de verdad contra él, `prueba.migrations` quedó con las
   109	      # dos migraciones del paquete anotadas. No se miran las tablas: las
   110	      # fixtures (`users`, permisos) las carga Testbench con rollback al
   111	      # destruir cada aplicación y al terminar no queda ninguna; las
   112	      # migraciones del provider sí quedan registradas.
   113	      #
   114	      # Con el cliente de la imagen oficial y no con el del runner, que no
   115	      # garantiza traer ninguno.
   116	      - name: La corrida usó MariaDB de verdad
   117	        run: |
   118	          set -euo pipefail
   119	          consultar() {
   120	            docker run --rm --network host mariadb:11 \
   121	              mariadb -h127.0.0.1 -P33061 --protocol=tcp -uroot -psecret -N -B -e "$1"
   122	          }
   123	          migraciones=$(consultar "select count(*) from prueba.migrations
   124	            where migration in ('2026_09_02_120000_olvidar_los_testigos_de_recordarme',
   125	                                '2026_09_05_000000_agregar_columnas_del_segundo_factor');" 2>/dev/null || echo 0)
   126	          echo "migraciones=$migraciones"
   127	          if [ "$migraciones" != "2" ]; then
   128	            echo "::error::La suite NO corrió contra MariaDB: «prueba.migrations» no registra las dos migraciones del paquete." >&2
   129	            echo "Revisar que el paso «Pest (MariaDB)» siga exportando HEFESTO_MARIADB_HOST y que TestCase la siga leyendo." >&2
   130	            exit 1
   131	          fi

 succeeded in 23ms:
.superpowers/minimax/sin-xeon/plan.md:21:- `ci.yml:120` (`docker run --rm --network host mariadb:11 …`, paso «La corrida usó MariaDB de verdad») corre en el runner hospedado, que trae Docker: no cambia.
.superpowers/minimax/sin-xeon/plan.md:173:      permissions: {}
.github/workflows/ci.yml:9:permissions:
.github/workflows/ci.yml:22:      - uses: actions/checkout@v4
.github/workflows/ci.yml:25:      - uses: shivammathur/setup-php@v2
.github/workflows/ci.yml:68:        image: mariadb:11
.github/workflows/ci.yml:83:      - uses: actions/checkout@v4
.github/workflows/ci.yml:86:      - uses: shivammathur/setup-php@v2
.github/workflows/ci.yml:120:            docker run --rm --network host mariadb:11 \

 succeeded in 41ms:
     1	{
     2	    "name": "hefesto/laravel-acceso",
     3	    "description": "La puerta de entrada de los paneles Laravel de Hefesto: formulario de acceso con dos limitadores independientes, «Recordarme» que recuerda el correo y no la sesión, sesión acotada, segundo factor por correo y las cuatro baterías de pruebas que custodian lo que entrega (las de la cookie de recordar son de hefesto/laravel-candados).",
     4	    "type": "library",
     5	    "license": "proprietary",
     6	    "keywords": [
     7	        "laravel",
     8	        "filament",
     9	        "hefesto",
    10	        "autenticacion",
    11	        "mfa"
    12	    ],
    13	    "require": {
    14	        "php": "^8.4",
    15	        "danharrin/livewire-rate-limiting": "^2.0",
    16	        "filament/filament": "^5.12.2",
    17	        "illuminate/auth": "^13.0",
    18	        "illuminate/contracts": "^13.0",
    19	        "illuminate/database": "^13.0",
    20	        "illuminate/http": "^13.0",
    21	        "illuminate/notifications": "^13.0",
    22	        "illuminate/routing": "^13.0",
    23	        "illuminate/session": "^13.0",
    24	        "illuminate/support": "^13.0",
    25	        "illuminate/view": "^13.0",
    26	        "livewire/livewire": "^4.4.8"
    27	    },
    28	    "require-dev": {
    29	        "hefesto/laravel-ui": "^0.1",
    30	        "larastan/larastan": "^3.11",
    31	        "laravel/pint": "^1.18",
    32	        "orchestra/testbench": "^11.0",
    33	        "pestphp/pest": "^4.0",
    34	        "spatie/laravel-permission": "^6.0"
    35	    },
    36	    "suggest": {
    37	        "hefesto/laravel-ui": "Las casillas del código de seis dígitos (<x-hefesto::otp-input>) de la pantalla del segundo factor; sin él se degrada a un campo único accesible.",
    38	        "hefesto/laravel-candados": "Los candados del ecosistema (NadieEmiteCookieDeRecordar, CookieDeRecordarInerte y los demás): este paquete no los duplica; instalarlo en require-dev junto con este."
    39	    },
    40	    "autoload": {
    41	        "psr-4": {
    42	            "Hefesto\\Acceso\\": "src/"
    43	        }
    44	    },
    45	    "autoload-dev": {
    46	        "psr-4": {
    47	            "Hefesto\\Acceso\\Tests\\": "tests/"
    48	        }
    49	    },
    50	    "scripts": {
    51	        "test": "pest",
    52	        "test:mariadb": "tools/pest-mariadb.sh",
    53	        "stan": "phpstan analyse --memory-limit=1G",
    54	        "lint": "pint --test",
    55	        "post-install-cmd": [
    56	            "@php -r \"if (is_dir('.git')) { exec('git config core.hooksPath .githooks'); }\""
    57	        ]
    58	    },
    59	    "scripts-descriptions": {
    60	        "test": "Suite completa del paquete (Testbench + SQLite en memoria).",
    61	        "test:mariadb": "La misma suite contra un MariaDB desechable (Docker). Obligatorio antes de publicar una versión: las migraciones del paquete corren en producción sobre MariaDB, no sobre SQLite.",
    62	        "stan": "PHPStan nivel 8 sobre src/.",
    63	        "lint": "Pint en modo comprobación."
    64	    },
    65	    "extra": {
    66	        "laravel": {
    67	            "providers": [
    68	                "Hefesto\\Acceso\\HefestoAccesoServiceProvider"
    69	            ]
    70	        }
    71	    },
    72	    "repositories": {
    73	        "hefesto-ui": {
    74	            "type": "vcs",
    75	            "url": "https://github.com/buguenocesar92/hefesto-laravel-ui.git",
    76	            "no-api": true
    77	        },
    78	        "hefesto-shared": {
    79	            "type": "vcs",
    80	            "url": "https://github.com/buguenocesar92/hefesto-laravel-shared.git",
    81	            "no-api": true
    82	        }
    83	    },
    84	    "minimum-stability": "stable",
    85	    "prefer-stable": true,
    86	    "config": {
    87	        "sort-packages": true,
    88	        "allow-plugins": {
    89	            "pestphp/pest-plugin": true
    90	        }
    91	    }
    92	}
     1	includes:
     2	    - vendor/larastan/larastan/extension.neon
     3	
     4	parameters:
     5	    level: 8
     6	    paths:
     7	        - src
     8	
     9	    # Sin esto, cualquier tipo que PHPStan solo conoce por PHPDoc (el
    10	    # `@property` de un modelo de usuario ajeno) hace que un `instanceof`
    11	    # legítimo se reporte como «siempre verdadero». Es el ajuste que el propio
    12	    # PHPStan recomienda para código con PHPDoc de Eloquent.
    13	    treatPhpDocTypesAsCertain: false
     1	<?php
     2	
     3	use Hefesto\Acceso\Tests\TestCase;
     4	
     5	uses(TestCase::class)->in(__DIR__);
     1	<?php
     2	
     3	namespace Hefesto\Acceso\Tests;
     4	
     5	use BladeUI\Heroicons\BladeHeroiconsServiceProvider;
     6	use BladeUI\Icons\BladeIconsServiceProvider;
     7	use Filament\Actions\ActionsServiceProvider;
     8	use Filament\FilamentServiceProvider;
     9	use Filament\Forms\FormsServiceProvider;
    10	use Filament\Infolists\InfolistsServiceProvider;
    11	use Filament\Notifications\NotificationsServiceProvider;
    12	use Filament\Schemas\SchemasServiceProvider;
    13	use Filament\Support\SupportServiceProvider;
    14	use Filament\Tables\TablesServiceProvider;
    15	use Filament\Widgets\WidgetsServiceProvider;
    16	use Hefesto\Acceso\HefestoAccesoServiceProvider;
    17	use Hefesto\Acceso\Support\Acceso;
    18	use Hefesto\Acceso\Tests\Fixtures\PanelDePruebaProvider;
    19	use Hefesto\Acceso\Tests\Fixtures\Usuario;
    20	use Illuminate\Auth\Middleware\Authenticate;
    21	use Illuminate\Foundation\Testing\RefreshDatabase;
    22	use Livewire\LivewireServiceProvider;
    23	use Orchestra\Testbench\TestCase as Base;
    24	use Spatie\Permission\PermissionServiceProvider;
    25	
    26	/**
    27	 * Base de las pruebas del paquete.
    28	 *
    29	 * Levanta un panel de Filament DE VERDAD sobre Testbench —con la lista de
    30	 * middleware que trae un sistema— para que lo que este paquete
    31	 * publica se ejercite montado, no leyendo archivos. Es el equivalente mínimo
    32	 * de un sistema adoptante: su modelo de usuario, su panel y sus rutas.
    33	 */
    34	abstract class TestCase extends Base
    35	{
    36	    use RefreshDatabase;
    37	
    38	    /** @return array<int, class-string> */
    39	    protected function getPackageProviders($app): array
    40	    {
    41	        return [
    42	            BladeIconsServiceProvider::class,
    43	            BladeHeroiconsServiceProvider::class,
    44	            SupportServiceProvider::class,
    45	            ActionsServiceProvider::class,
    46	            FormsServiceProvider::class,
    47	            InfolistsServiceProvider::class,
    48	            NotificationsServiceProvider::class,
    49	            SchemasServiceProvider::class,
    50	            TablesServiceProvider::class,
    51	            WidgetsServiceProvider::class,
    52	            FilamentServiceProvider::class,
    53	            // Livewire DESPUÉS de Filament, como deja el autodescubrimiento en
    54	            // una aplicación real: al revés, el DataStore de Filament pisa el
    55	            // de Livewire y toda página del panel truena al renderizar.
    56	            LivewireServiceProvider::class,
    57	            PermissionServiceProvider::class,
    58	            HefestoAccesoServiceProvider::class,
    59	            PanelDePruebaProvider::class,
    60	        ];
    61	    }
    62	
    63	    /**
    64	     * ¿Hay un MariaDB a mano para correr la suite contra el motor de producción?
    65	     *
    66	     * La suite corre en SQLite en memoria y para casi todo alcanza. No alcanza
    67	     * para las migraciones del paquete —las columnas del segundo factor, el
    68	     * vaciado de `remember_token`— ni para lo que las pruebas de sesión
    69	     * escriben en `users`: en producción eso corre sobre MariaDB, y una
    70	     * sentencia que SQLite acepta y MariaDB rechaza dejaría a un sistema sin
    71	     * poder entrar con la suite en verde. Por eso la conexión se puede apuntar
    72	     * a un motor real, con el mismo patrón que laravel-shared:
    73	     *
    74	     *   composer test:mariadb          # levanta un mariadb:11 desechable
    75	     *
    76	     * o a mano:
    77	     *
    78	     *   HEFESTO_MARIADB_HOST=127.0.0.1 HEFESTO_MARIADB_PORT=33061 vendor/bin/pest
    79	     *
    80	     * Sin la variable no cambia nada: SQLite, como siempre.
    81	     */
    82	    public static function hayMariaDb(): bool
    83	    {
    84	        return getenv('HEFESTO_MARIADB_HOST') !== false;
    85	    }
    86	
    87	    protected function defineEnvironment($app): void
    88	    {
    89	        // Filament firma cosas en el HTML del panel y las cookies van
    90	        // cifradas; sin clave no renderiza nada.
    91	        $app['config']->set('app.key', 'base64:'.base64_encode(random_bytes(32)));
    92	        $app['config']->set('database.default', 'testing');
    93	        $app['config']->set('database.connections.testing', self::hayMariaDb()
    94	            ? [
    95	                'driver' => 'mariadb',
    96	                'host' => getenv('HEFESTO_MARIADB_HOST'),
    97	                'port' => getenv('HEFESTO_MARIADB_PORT') ?: '3306',
    98	                'database' => getenv('HEFESTO_MARIADB_DATABASE') ?: 'prueba',
    99	                'username' => getenv('HEFESTO_MARIADB_USERNAME') ?: 'root',
   100	                'password' => getenv('HEFESTO_MARIADB_PASSWORD') ?: 'secret',
   101	                'charset' => 'utf8mb4',
   102	                'collation' => 'utf8mb4_unicode_ci',
   103	                'prefix' => '',
   104	            ]
   105	            : [
   106	                'driver' => 'sqlite',
   107	                'database' => ':memory:',
   108	                'prefix' => '',
   109	                'foreign_key_constraints' => true,
   110	            ]);
   111	        $app['config']->set('auth.providers.users.model', Usuario::class);
   112	        $app['config']->set('session.driver', 'array');
   113	        $app['config']->set('mail.default', 'array');
   114	    }
   115	
   116	    protected function setUp(): void
   117	    {
   118	        parent::setUp();
   119	
   120	        // Adónde va quien no ha iniciado sesión. Todos los sistemas lo declaran
   121	        // en bootstrap/app.php («redirectGuestsTo»); sin esto, Laravel busca una
   122	        // ruta llamada «login» que en el ecosistema no existe. Va DESPUÉS de
   123	        // crear la aplicación: el ApplicationBuilder de la skeleton registra el
   124	        // suyo al construirla y pisaría cualquiera puesto antes.
   125	        Authenticate::redirectUsing(fn (): string => Acceso::urlDeAcceso());
   126	    }
   127	
   128	    protected function defineRoutes($router): void
   129	    {
   130	        // La portada y una pantalla de acceso fuera del panel, como las tienen

exec
/bin/bash -lc "rg -n 'CiSinXeonTest|CI listo|ci-listo|RUNNER_CI|ubuntu-24\\.04' . --hidden --glob '"'!vendor/**'"' --glob '"'!/.git/**'"' | sed -n '1,240p'" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
exec
/bin/bash -lc 'if test -r "$HOME/bin/carga-segura"; then nl -ba "$HOME/bin/carga-segura" | sed -n '"'1,280p'; else echo 'carga-segura no legible'; fi" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
exec
/bin/bash -lc "if test -r /home/cesar/.claude/skills/minimax-con-arquitecto-claude/minimax-construye.sh; then rg -n 'S=|verificar|vendor|composer|Pest|tests/Ci' /home/cesar/.claude/skills/minimax-con-arquitecto-claude/minimax-construye.sh | sed -n '1,180p'; fi; if test -r /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comun.sh; then rg -n 'verificacion|slug|commit|git status|workspace' /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comun.sh | sed -n '1,200p'; fi" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
 succeeded in 35ms:
5:#   WORK  = <repo>/.superpowers/minimax/<slug>   lo que MiniMax ve y puede escribir (copias, verificacion.txt, logs)
6:#   STATE = $XDG_STATE_HOME/minimax-arquitecto/<repo>-<hash>/<slug>
99:# encolar <proveedor>: agrega (o reemplaza, una sola línea por repo+slug) la entrada de este
100:# repo+slug en pendientes.tsv. La escritura es atómica (mktemp + mv).
115:# desencolar: quita este repo+slug de pendientes.tsv. Si no existe la cola, no hace nada.
126:# en_cola: imprime el proveedor pendiente para este repo+slug (vacío si no hay).
134:# iniciar <slug>: valida y define REPO, WORK, STATE, y exporta SLUG.
136:  local slug="$1"
138:  [[ "$slug" =~ ^[a-z0-9][a-z0-9-]{0,60}$ ]] || die "slug inválido '$slug' (solo a-z, 0-9 y guiones)"
141:  WORK="$REPO/.superpowers/minimax/$slug"
142:  STATE="${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/$id/$slug"
143:  export SLUG="$slug"
147:# iniciar_repo: define solo REPO, para acciones sin slug (pendientes, estado).

 succeeded in 42ms:
     1	#!/usr/bin/env bash
     2	# carga-segura <nombre> -- <comando...>
     3	# Corre un trabajo pesado (carriles, suites, builds) sin poder colgar el Xeon:
     4	#  1. Espera a que el equipo esté tranquilo antes de arrancar (RAM, presión de disco y memoria, carga, cupo).
     5	#  2. Lo corre en su propio scope de systemd con tope de memoria y prioridad de CPU baja (las terminales mandan).
     6	#  3. Mientras corre, si el disco o la memoria se saturan, CONGELA el trabajo y lo descongela al calmarse.
     7	# Origen: cuelgue del 28-nov 07:57-08:40 (nvme a 3,2 GB/s de lectura, ~250 procesos bloqueados, iowait 60 %,
     8	# carga 290) con 6 VMs de CI + carriles + suites a la vez. El io controller no está delegado al usuario, así que el
     9	# freno de disco es por presión (PSI) + congelado, no por ancho de banda.
    10	# 29-nov: un constructor exportó CARGA_MAX_TRABAJOS=9 y CARGA_MAX_HOLGADO=9 y se saltó el cupo global (carga 34,7).
    11	# Desde entonces el entorno del que llama solo puede ENDURECER los frenos, nunca aflojarlos: cada intento de
    12	# aflojar se ignora y queda en el log fijo. Límite honesto: quien llama es el mismo usuario y podría editar este
    13	# archivo; lo que se cierra aquí es el atajo por variables de entorno, HOME, log desviado, scope propio y prefijo prestado.
    14	set -uo pipefail
    15	# Las decisiones usan solo binarios del sistema; el PATH del que llama vale para su trabajo (env PATH=... abajo).
    16	PATH_LLAMADOR="$PATH"; export PATH=/usr/bin:/bin
    17	uso() {
    18	  echo "uso: carga-segura <nombre> -- <comando> [args...]" >&2
    19	  echo "Corre un trabajo pesado con cupo, tope de memoria y freno por presión de disco/memoria. Ver el encabezado del script." >&2
    20	}
    21	# Validar antes de usar nada: sin comando, `env` imprimiría el entorno entero de la sesión (tokens incluidos).
    22	if [[ "${1:-}" == "-h" || "${1:-}" == "--help" ]]; then uso; exit 0; fi
    23	nombre="${1:-}"
    24	if [[ ! "$nombre" =~ ^[A-Za-z0-9][A-Za-z0-9._-]{0,59}$ ]]; then uso; exit 64; fi
    25	shift; [[ "${1:-}" == "--" ]] && shift
    26	if (( $# == 0 )) || [[ "$1" == -* || "$1" =~ ^[A-Za-z_][A-Za-z0-9_]*= ]]; then uso; exit 64; fi
    27	
    28	TECHO_TRABAJOS=8        # el cupo nunca pasa de aquí, diga lo que diga el archivo o el entorno
    29	UNA_VEZ=0
    30	# El hogar sale de la base de usuarios, no de $HOME: un HOME falso no cambia el cupo.
    31	HOGAR="$(getent passwd "$(id -u)" | cut -d: -f6)"
    32	PROC=/proc
    33	SLICE="/sys/fs/cgroup/user.slice/user-$(id -u).slice"
    34	SYSTEMCTL=/usr/bin/systemctl
    35	SYSTEMD_RUN=/usr/bin/systemd-run
    36	REPO_SEGURIDAD="$HOGAR/Dev/muni/seguridad-graneros/.git"
    37	if [[ -z "$HOGAR" ]]; then echo "carga-segura: no se pudo resolver el hogar del usuario" >&2; exit 1; fi
    38	
    39	CONFIG="$HOGAR/.config/carga-segura.max"
    40	LOG="$HOGAR/.local/state/carga-segura.log"; mkdir -p "$(dirname "$LOG")"
    41	ACTIVOS="$HOGAR/.local/state/carga-segura/activos"; mkdir -p "$ACTIVOS"
    42	
    43	aviso() { echo "$(date '+%F %T') $nombre $*" >> "$LOG"; }
    44	# Valor seguro para el log: 40 caracteres como máximo y nada fuera de [A-Za-z0-9._-] (un salto de línea no inventa líneas).
    45	sanear() { local LC_ALL=C s="${1:0:40}"; printf '%s' "${s//[^A-Za-z0-9._-]/?}"; }
    46	# Entero sin ceros a la izquierda y acotado (evita octales y desbordes).
    47	entero() { local v="$1"; while [[ "$v" == 0?* ]]; do v="${v#0}"; done; if (( ${#v} > 9 )); then echo 999999999; else echo "$v"; fi; }
    48	
    49	# solo_endurecer VAR defecto sentido [techo]: lee CARGA_x del entorno y deja el valor efectivo en x.
    50	# sentido=bajar: el estricto es el menor; sentido=subir: el estricto es el mayor (con techo opcional).
    51	solo_endurecer() {
    52	  local LC_ALL=C var="$1" def="$2" sentido="$3" techo="${4:-}" val num dest="${1#CARGA_}"
    53	  val="${!var-}"
    54	  if [[ -z "$val" ]]; then printf -v "$dest" '%s' "$def"; return 0; fi
    55	  if [[ ! "$val" =~ ^[0-9]+$ ]]; then
    56	    aviso "AVISO valor inválido: $var=$(sanear "$val") ignorado"
    57	    printf -v "$dest" '%s' "$def"; return 0
    58	  fi
    59	  num=$(entero "$val")
    60	  if [[ "$sentido" == bajar ]]; then
    61	    if (( num <= def )); then printf -v "$dest" '%s' "$num"; return 0; fi
    62	  else
    63	    if [[ -n "$techo" ]] && (( num > techo )); then
    64	      aviso "AVISO aflojar: $var=$(sanear "$val") ignorado (se usa $techo)"
    65	      printf -v "$dest" '%s' "$techo"; return 0
    66	    fi
    67	    if (( num >= def )); then printf -v "$dest" '%s' "$num"; return 0; fi
    68	  fi
    69	  aviso "AVISO aflojar: $var=$(sanear "$val") ignorado (se usa $def)"
    70	  printf -v "$dest" '%s' "$def"
    71	}
    72	mib() { local n="${1%[MG]}"; if [[ "${1: -1}" == G ]]; then echo $(( 10#$n * 1024 )); else echo $(( 10#$n )); fi; }
    73	# solo_memoria VAR defecto: memoria del scope (NNM o NNG); gana el menor.
    74	solo_memoria() {
    75	  local LC_ALL=C var="$1" def="$2" val dest="${1#CARGA_}"
    76	  val="${!var-}"
    77	  if [[ -z "$val" ]]; then printf -v "$dest" '%s' "$def"; return 0; fi
    78	  if [[ ! "$val" =~ ^[0-9]+[MG]$ ]] || (( ${#val} > 7 )); then
    79	    aviso "AVISO valor inválido: $var=$(sanear "$val") ignorado"
    80	    printf -v "$dest" '%s' "$def"; return 0
    81	  fi
    82	  if (( $(mib "$val") <= $(mib "$def") )); then printf -v "$dest" '%s' "$val"; return 0; fi
    83	  aviso "AVISO aflojar: $var=$(sanear "$val") ignorado (se usa $def)"
    84	  printf -v "$dest" '%s' "$def"
    85	}
    86	
    87	# Cupo base: el archivo (3 si falta o no es un entero >= 1), recortado al techo. El log es fijo: CARGA_LOG no se lee.
    88	if [[ -n "${CARGA_LOG+x}" ]]; then aviso "AVISO aflojar: CARGA_LOG ignorado"; fi
    89	base=$(head -c 32 "$CONFIG" 2>/dev/null)
    90	base="${base#"${base%%[![:space:]]*}"}"; base="${base%"${base##*[![:space:]]}"}"   # solo espacios de los bordes: "1 2" no es 12
    91	if [[ "$base" =~ ^[0-9]+$ ]] && (( $(entero "$base") >= 1 )); then base=$(entero "$base"); else base=3; fi
    92	if (( base > TECHO_TRABAJOS )); then
    93	  aviso "AVISO aflojar: carga-segura.max=$(sanear "$base") recortado al techo $TECHO_TRABAJOS"
    94	  base=$TECHO_TRABAJOS
    95	fi
    96	solo_endurecer CARGA_MAX_TRABAJOS "$base" bajar                 # simultáneos (archivo ~/.config/carga-segura.max)
    97	solo_endurecer CARGA_MAX_HOLGADO "$TECHO_TRABAJOS" bajar
    98	solo_endurecer CARGA_MIN_RAM_GB 16 subir                        # MemAvailable mínimo para arrancar
    99	solo_endurecer CARGA_MAX_IO_PSI 15 bajar                        # % "some" avg60 de presión de disco para arrancar
   100	solo_endurecer CARGA_MAX_MEM_PSI 5 bajar
   101	solo_endurecer CARGA_MAX_LOAD 48 bajar                          # de 72 CPUs
   102	solo_endurecer CARGA_LOAD_HOLGADA 36 bajar
   103	solo_endurecer CARGA_RAM_HOLGADA_GB 24 subir
   104	solo_endurecer CARGA_MIN_HOLGURA_GB 10 subir
   105	solo_endurecer CARGA_CONGELAR_IO 40 bajar                       # % avg10 que congela el trabajo en curso
   106	solo_endurecer CARGA_MAX_CONGELADO_S 600 subir 3600
   107	solo_endurecer CARGA_MIN_RAM_PRIORITARIO_GB 8 subir
   108	solo_memoria CARGA_MEM_HIGH 12G; solo_memoria CARGA_MEM_MAX 16G
   109	
   110	# Si ya corremos dentro de un scope de carga-segura (llamada anidada), no se vuelve a hacer fila: el cupo ya lo
   111	# tiene el trabajo de afuera. Sin esto el de adentro se contaba a sí mismo y quedaba esperando para siempre.
   112	# Solo cuenta un scope cz-* que el script de afuera registró: un scope creado a mano no exime, ni los formatos viejos.
   113	scope_propio=$(grep -oE '/cz-[^/]+\.scope$' "$PROC/self/cgroup" 2>/dev/null | head -n 1)
   114	if [[ -n "$scope_propio" ]]; then
   115	  scope_propio="${scope_propio#/}"; scope_propio="${scope_propio%.scope}"
   116	  if [[ -e "$ACTIVOS/$scope_propio" ]]; then exec env -- PATH="$PATH_LLAMADOR" "$@"; fi
   117	  aviso "anidada no registrada: $scope_propio"
   118	fi
   119	unidad="cz-${nombre//[^A-Za-z0-9_-]/-}-$$"
   120	
   121	psi() { awk -v k="$2" -v f="$3" '$1==k{for(i=2;i<=NF;i++){split($i,a,"=");if(a[1]==f){print int(a[2]);exit}}}' "$PROC/pressure/$1"; }
   122	ram_gb() { awk '/MemAvailable/{print int($2/1048576)}' "$PROC/meminfo"; }
   123	carga1() { awk '{print int($1)}' "$PROC/loadavg"; }
   124	en_curso() { "$SYSTEMCTL" --user list-units --type=scope --state=running --no-legend 'carga-*' 'cs-*' 'cz-*' 2>/dev/null | grep -c .; }
   125	
   126	# Directorio de trabajo del comando: el que sigue a un -C (env -C dir ..., git -C dir ...) o, si no hay, el cwd.
   127	dir_del_trabajo() {
   128	  local a prev=""
   129	  for a in "$@"; do
   130	    if [[ "$prev" == "-C" ]]; then echo "$a"; return; fi
   131	    prev="$a"
   132	  done
   133	  pwd
   134	}
   135	# Seguridad-graneros se reconoce por el nombre Y por el repo: el git-common-dir del directorio de trabajo tiene que
   136	# ser el de seguridad-graneros. Sin entorno heredado (GIT_DIR) ni fsmonitor/hooks de un repo ajeno.
   137	en_seguridad_graneros() {
   138	  local dir gc; dir=$(dir_del_trabajo "$@")
   139	  gc=$(env -i HOME="$HOGAR" PATH=/usr/bin:/bin /usr/bin/git -c core.fsmonitor=false -c core.hooksPath=/dev/null \
   140	    -C "$dir" rev-parse --path-format=absolute --git-common-dir 2>/dev/null) || return 1
   141	  local a b; a=$(realpath "$gc" 2>/dev/null); b=$(realpath "$REPO_SEGURIDAD" 2>/dev/null)
   142	  [[ -n "$a" && -n "$b" && "$a" == "$b" ]]
   143	}
   144	# seguridad-graneros: un cupo extra (prioridad 1 de César). Se decide una sola vez, antes de la fila.
   145	PRIORITARIO=0
   146	if [[ "$nombre" =~ ^(seg|push-seg|seguridad|r8|r9) ]]; then
   147	  if en_seguridad_graneros "$@"; then PRIORITARIO=1; else aviso "prioridad negada: no corre en seguridad-graneros"; fi
   148	fi
   149	prioritario() { [[ "$PRIORITARIO" == 1 ]]; }
   150	# Holgura real de la sesión: tope del slice del usuario menos su memoria anónima (la caché de disco también se
   151	# cobra al slice y siempre lo llena, así que no sirve mirar memory.current). Cuelgue del 29-nov 11:52-12:24: con
   152	# 16-25 GB libres en el equipo, el slice estaba en su tope de 30 G, expulsaba el código de los programas y lo
   153	# releía del disco en bucle (425 MB/s, carga 170) mientras MemAvailable decía que sobraba memoria.
   154	holgura_gb() {
   155	  local alto anon; alto=$(cat "$SLICE/memory.high" 2>/dev/null)
   156	  [[ "$alto" =~ ^[0-9]+$ ]] || { echo 99; return; }
   157	  anon=$(awk '$1=="anon"{print $2}' "$SLICE/memory.stat" 2>/dev/null)
   158	  echo $(( (alto - ${anon:-0}) / 1073741824 ))
   159	}
   160	psi_slice() { awk '$1=="some"{split($3,a,"=");print int(a[2])}' "$SLICE/memory.pressure" 2>/dev/null || echo 0; }
   161	tranquilo() {
   162	  local r i m l n tope h; r=$(ram_gb); i=$(psi io some avg60); m=$(psi memory some avg60); l=$(carga1); n=$(en_curso)
   163	  h=$(holgura_gb)
   164	  if [[ $h -lt $MIN_HOLGURA_GB || $(psi_slice) -gt 10 ]]; then
   165	    echo "$(date '+%F %T') $nombre espera: sesión sin holgura de memoria (${h}G bajo el tope, presión $(psi_slice)%)" >> "$LOG"
   166	    return 1
   167	  fi
   168	  # Cupo dinámico (28-nov): muchos trabajos de la fila son constructores que pasan el tiempo esperando la API.
   169	  # Con el equipo holgado se abre hasta MAX_HOLGADO (topado en 8); si se aprieta, vuelve al tope del archivo.
   170	  # disco-guardian sigue pausando lo que sature el disco.
   171	  tope=$MAX_TRABAJOS
   172	  if [[ $r -ge $RAM_HOLGADA_GB && $i -le 5 && $m -le 1 && $l -le $LOAD_HOLGADA ]]; then
   173	    tope=$MAX_HOLGADO
   174	  fi
   175	  # Seguridad-graneros (seg-, push-seg, seguridad, r8, r9, y que corra en su repo) NO cuenta contra el tope: pasa al
   176	  # frente siempre que haya RAM mínima y el disco no esté saturado (disco-guardian sigue frenando).
   177	  if prioritario && [[ $r -ge $MIN_RAM_PRIORITARIO_GB && $i -le $MAX_IO_PSI ]]; then return 0; fi
   178	  [[ $r -ge $MIN_RAM_GB && $i -le $MAX_IO_PSI && $m -le $MAX_MEM_PSI && $l -le $MAX_LOAD && $n -lt $tope ]] && return 0
   179	  echo "$(date '+%F %T') $nombre espera: ram=${r}G io=${i}% mem=${m}% carga=$l trabajos=$n" >> "$LOG"; return 1
   180	}
   181	
   182	until tranquilo; do
   183	  [[ "$UNA_VEZ" == 1 ]] && exit 75
   184	  sleep 60
   185	done
   186	echo "$(date '+%F %T') $nombre arranca ($unidad)" >> "$LOG"
   187	
   188	# Se registra el scope antes de crearlo: solo un scope registrado salta la fila en una llamada anidada.
   189	trap 'rm -f "$ACTIVOS/$unidad"' EXIT
   190	trap 'exit 130' INT
   191	trap 'exit 143' TERM
   192	: > "$ACTIVOS/$unidad"
   193	
   194	"$SYSTEMD_RUN" --user --scope --quiet --unit="$unidad" -p MemoryHigh="$MEM_HIGH" -p MemoryMax="$MEM_MAX" \
   195	  -p MemorySwapMax=2G -p CPUWeight=20 -p IOWeight=20 -p TasksMax=4096 nice -n 15 env -- PATH="$PATH_LLAMADOR" "$@" &
   196	hijo=$!
   197	
   198	# Vigía: congela el scope si el disco o la memoria se saturan; lo descongela al bajar.
   199	# Un trabajo congelado sigue ocupando su memoria y su cupo: el 29-nov tres quedaron congelados 30 min porque la
   200	# condición de calma no llegaba nunca. Tras CARGA_MAX_CONGELADO_S se descongela igual y no se recongela en 5 min.
   201	( congelado=0; desde=0; tregua=0
   202	  while kill -0 "$hijo" 2>/dev/null; do
   203	    i=$(psi io some avg10); m=$(psi memory full avg10); r=$(ram_gb); t=$(date +%s)
   204	    if [[ $congelado -eq 0 && $t -ge $tregua && ( $i -ge $CONGELAR_IO || $m -ge 10 || $r -lt 6 ) ]]; then
   205	      "$SYSTEMCTL" --user freeze "$unidad.scope" 2>/dev/null && congelado=1 && desde=$t &&
   206	        echo "$(date '+%F %T') $nombre CONGELADO: io=${i}% memfull=${m}% ram=${r}G" >> "$LOG"
   207	    elif [[ $congelado -eq 1 && $(psi io some avg60) -le $MAX_IO_PSI && $r -ge $MIN_RAM_GB ]]; then
   208	      "$SYSTEMCTL" --user thaw "$unidad.scope" 2>/dev/null && congelado=0 &&
   209	        echo "$(date '+%F %T') $nombre descongelado" >> "$LOG"
   210	    elif [[ $congelado -eq 1 && $(( t - desde )) -ge $MAX_CONGELADO_S ]]; then
   211	      "$SYSTEMCTL" --user thaw "$unidad.scope" 2>/dev/null && congelado=0 && tregua=$(( t + 300 )) &&
   212	        echo "$(date '+%F %T') $nombre descongelado por tope de congelado" >> "$LOG"
   213	    fi
   214	    sleep 10
   215	  done ) &
   216	vigia=$!
   217	
   218	wait "$hijo"; rc=$?
   219	kill "$vigia" 2>/dev/null
   220	echo "$(date '+%F %T') $nombre termina rc=$rc" >> "$LOG"
   221	exit $rc

 succeeded in 47ms:
./.github/workflows/ci.yml:15:    # Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca
./.github/workflows/ci.yml:17:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
./.github/workflows/ci.yml:63:    # Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca
./.github/workflows/ci.yml:65:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}

codex
Ya confirmé que las referencias principales al workflow sí corresponden a la base actual (incluido `ci.yml:120` y el `fi` final en `:131`). Estoy cerrando la auditoría sobre los comandos envoltorio, la prueba de aceptación y los límites de seguridad; ahí aparecen varias objeciones independientes.
exec
/bin/bash -lc "nl -ba .superpowers/minimax/sin-xeon/plan.md | sed -n '1,240p'" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
 succeeded in 0ms:
     1	# Plan: sin-xeon (hefesto-laravel-acceso): el CI sale del Xeon a ubuntu-24.04 hospedado y suma «CI listo»
     2	
     3	Entidad: **Hefesto** (org `Hefesto-spa`). Repo `Hefesto-spa/hefesto-laravel-acceso`. Rama `ci/sin-xeon` desde `origin/develop`, worktree
     4	`/home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon`. Base de sellado `49e50291d8be2fb4910db3dafcecbfd112b9071b`. Rama destino del PR: `develop`. Directiva de Brain (4-dic): el Xeon se va.
     5	Las dependencias del worktree las instaló el arquitecto (`composer install`, por `carga-segura`, desde el `composer.json` de la base; `vendor/`, `composer.lock` están ignorados). El constructor no instala nada.
     6	
     7	## Datos de cliente: no
     8	
     9	## Diagnóstico (origin/develop `49e50291`)
    10	
    11	Inventario de `.github/workflows/*` (toda línea con `RUNNER_CI`, `xeon`, `self-hosted` o `runs-on`):
    12	
    13	- `.github/workflows/ci.yml:15-16`: **COMENTARIO**. explica el conmutador («Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca / corren en hardware propio.»), job `test`.
    14	- `.github/workflows/ci.yml:17`: **CI**. job `test` (Pint + PHPStan + Pest): `runs-on` con el conmutador RUNNER_CI → `[self-hosted, xeon-ci]`.
    15	- `.github/workflows/ci.yml:63-64`: **COMENTARIO**. el mismo comentario, job `test-mariadb`.
    16	- `.github/workflows/ci.yml:65`: **CI**. job `test-mariadb` (Pest sobre MariaDB): el mismo conmutador.
    17	
    18	Totales: **2 líneas de CI** (2 con el conmutador RUNNER_CI, que cambian), **0 de despliegue**.
    19	
    20	- No hay workflows de despliegue: `.github/workflows/` solo tiene `ci.yml`. Líneas de despliegue: **0**.
    21	- `ci.yml:120` (`docker run --rm --network host mariadb:11 …`, paso «La corrida usó MariaDB de verdad») corre en el runner hospedado, que trae Docker: no cambia.
    22	- Mencionan «xeon» sin exigirlo: `.githooks/pre-push:40` y `tests/githooks/pre-push-tags.bats:19,24,114` (nombre de archivo `pre-push.xeon-strix-original` del encadenado del hook; no es un runner) y planes viejos en `.superpowers/`. Fuera de alcance.
    23	- Tests que leen `ci.yml` y siguen en verde con el cambio (ensayado): `tests/CiTest.php:13-32` (recorre los `steps` de todo job buscando `composer install`; «CI listo» no instala nada).
    24	- No hay `tools/security/check-workflow-runners*`, `check-toolchain-pins*`, `.github/actionlint.yaml` ni `Makefile`. Ningún test ni herramienta exige el Xeon o RUNNER_CI: **no hay Tarea 2**.
    25	
    26	Workflows de CI en `pull_request` que «CI listo» NO cubre: ninguno: `ci.yml` es el único workflow del repo.
    27	
    28	Por qué `ubuntu-24.04` y no `ubuntu-latest`: imagen fijada, como el scaffold; una imagen que cambia sola rompe el CI sin aviso.
    29	
    30	## Patrones de diseño (Refactoring Guru)
    31	
    32	- No amerita: es configuración de CI y un test de política.
    33	
    34	## Restricciones del constructor (obligatorias)
    35	
    36	- Constructor: **MiniMax** (`minimax-construye.sh`). Zona no sensible por decisión del coordinador.
    37	- Prohibido: Docker, red (`git fetch`/`pull`, `gh`), push, PR, tags, merge, `git stash`, `reset`, `rebase`, `checkout` de rama,
    38	  `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier variable `*_OMITIR`, `SKIP_PREPUSH_TESTS`, saltar hooks (`--no-verify`),
    39	  `core.hooksPath`, `composer install|update|require`, `npm install|ci` y `carga-segura`. No editar la skill.
    40	- Solo se tocan `.github/workflows/ci.yml` y `tests/CiSinXeonTest.php` (nuevo). Ningún otro archivo, ningún otro workflow.
    41	- Pest corre sobre archivos concretos, nunca la suite entera (la suite completa la corre el arquitecto y GitHub).
    42	- Mensajes de commit en español, sin atribución a IA ni `Co-Authored-By`.
    43	- `verificacion.txt` solo lo anexa `verificar.sh`: nunca se edita, recorta ni renombra.
    44	- Todo comando lleva `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.
    45	
    46	## Tarea 1: los workflows de CI corren en ubuntu-24.04 y ci.yml suma «CI listo»
    47	
    48	Archivos: `tests/CiSinXeonTest.php` (nuevo) y `.github/workflows/ci.yml`.
    49	
    50	Test primero, `tests/CiSinXeonTest.php`, con exactamente este contenido:
    51	```php
    52	<?php
    53	
    54	use Symfony\Component\Process\Process;
    55	use Symfony\Component\Yaml\Yaml;
    56	
    57	/*
    58	 * El Xeon se va (directiva del 4-dic): todo job de CI corre en GitHub hospedado, en ubuntu-24.04 fijo, sin el
    59	 * conmutador RUNNER_CI ni la etiqueta xeon-ci. Este repo no tiene workflows de despliegue con runner propio: si
    60	 * aparece uno, la primera prueba cae y obliga a clasificarlo. «CI listo» agrupa los jobs de ci.yml y es el único
    61	 * check que exige el ruleset de la organización: su `needs` nombra a todos los demás jobs y cae si alguno no
    62	 * terminó en success o skipped.
    63	 */
    64	const CI_SIN_XEON_WORKFLOWS = ['ci.yml'];
    65	
    66	it('el repo solo tiene workflows de CI, ninguno de despliegue con runner propio', function () {
    67	    $raiz = dirname(__DIR__).'/.github/workflows/';
    68	    $archivos = array_map('basename', array_merge(glob($raiz.'*.yml') ?: [], glob($raiz.'*.yaml') ?: []));
    69	    sort($archivos);
    70	
    71	    expect($archivos)->toBe(CI_SIN_XEON_WORKFLOWS);
    72	});
    73	
    74	it('ningún workflow de CI nombra RUNNER_CI, xeon-ci ni self-hosted, y todo job corre en ubuntu-24.04', function (string $archivo) {
    75	    $texto = (string) file_get_contents(dirname(__DIR__).'/.github/workflows/'.$archivo);
    76	
    77	    foreach (['RUNNER_CI', 'xeon-ci', 'self-hosted'] as $prohibido) {
    78	        expect(str_contains($texto, $prohibido))->toBeFalse("{$archivo} nombra «{$prohibido}»");
    79	    }
    80	
    81	    $jobs = (array) (Yaml::parse($texto)['jobs'] ?? []);
    82	
    83	    expect($jobs)->not->toBeEmpty();
    84	
    85	    foreach ($jobs as $nombre => $job) {
    86	        expect($job['runs-on'] ?? null)->toBe('ubuntu-24.04', "{$archivo}: el job «{$nombre}» no corre en ubuntu-24.04");
    87	    }
    88	})->with(CI_SIN_XEON_WORKFLOWS);
    89	
    90	it('ci.yml tiene «CI listo» con if: always() y su needs es exactamente el resto de los jobs', function () {
    91	    $jobs = (array) (Yaml::parseFile(dirname(__DIR__).'/.github/workflows/ci.yml')['jobs'] ?? []);
    92	    $listo = $jobs['ci-listo'] ?? null;
    93	
    94	    expect($listo)->toBeArray('ci.yml no tiene el job «ci-listo»');
    95	
    96	    $resto = array_values(array_diff(array_keys($jobs), ['ci-listo']));
    97	    $needs = (array) ($listo['needs'] ?? []);
    98	    sort($resto);
    99	    sort($needs);
   100	
   101	    expect($resto)->not->toBeEmpty()
   102	        ->and($needs)->toBe($resto)
   103	        ->and($listo['name'] ?? null)->toBe('CI listo')
   104	        ->and($listo['if'] ?? null)->toBe('always()')
   105	        ->and($listo['runs-on'] ?? null)->toBe('ubuntu-24.04')
   106	        ->and($listo['timeout-minutes'] ?? null)->toBe(5)
   107	        ->and($listo['permissions'] ?? null)->toBe([])
   108	        ->and($listo['steps'] ?? [])->toHaveCount(1)
   109	        ->and($listo['steps'][0]['env'] ?? null)->toBe(['RESULTADOS' => "\${{ join(needs.*.result, ' ') }}"]);
   110	});
   111	
   112	it('el paso de «CI listo» pasa solo si todos los jobs terminaron en success o skipped', function (string $resultados, int $esperado) {
   113	    $listo = (array) (Yaml::parseFile(dirname(__DIR__).'/.github/workflows/ci.yml')['jobs']['ci-listo'] ?? []);
   114	    $script = (string) ($listo['steps'][0]['run'] ?? '');
   115	
   116	    expect($script)->not->toBe('', 'ci.yml no tiene el paso de «CI listo»');
   117	
   118	    // Como lo corre GitHub: bash --noprofile --norc -eo pipefail, con RESULTADOS en el entorno.
   119	    $proceso = new Process(['bash', '--noprofile', '--norc', '-eo', 'pipefail', '-c', $script], null, ['RESULTADOS' => $resultados]);
   120	    $proceso->run();
   121	
   122	    expect($proceso->getExitCode())->toBe($esperado, "RESULTADOS={$resultados}: ".$proceso->getOutput().$proceso->getErrorOutput());
   123	})->with([
   124	    'todos en success' => ['success success', 0],
   125	    'success y skipped' => ['success skipped', 0],
   126	    'todos en skipped' => ['skipped skipped', 0],
   127	    'uno en failure' => ['success failure', 1],
   128	    'uno en cancelled' => ['cancelled success', 1],
   129	]);
   130	```
   131	
   132	Qué prueba: (1) la lista de workflows del repo es exactamente la de CI, así que un workflow de despliegue nuevo obliga a
   133	clasificarlo (hoy no hay ninguno que conservar); (2) ningún workflow de CI nombra `RUNNER_CI`, `xeon-ci` ni `self-hosted` y
   134	todo job corre en `ubuntu-24.04`; (3) «CI listo» existe con `if: always()` y su `needs` es exactamente el resto de los
   135	jobs (si alguien agrega un job, cae); (4) el `run` de «CI listo», extraído del YAML y ejecutado con `RESULTADOS` simulado,
   136	pasa con success/skipped y falla con failure/cancelled. `symfony/process` llega por Laravel/Testbench (ya en `vendor/`).
   137	
   138	Rojo (antes de tocar `ci.yml`; fallan exactamente 7 por aserción: el runner en `ci.yml`, «CI listo» ausente y los 5 casos
   139	del paso; pasa 1):
   140	`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/CiSinXeonTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +7 failed, 1 passed" && printf "%s\n" "$o" | grep -qF "ci.yml nombra «RUNNER_CI»" && printf "%s\n" "$o" | grep -qF "ci.yml no tiene el job «ci-listo»"; test $? != 0'`
   141	
   142	Implementación (solo `.github/workflows/ci.yml`):
   143	
   144	- `.github/workflows/ci.yml:15-17` (job `test`): las tres líneas de antes
   145	  ```yaml
   146	      # Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca
   147	      # corren en hardware propio.
   148	      runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
   149	  ```
   150	  quedan en una sola:
   151	  ```yaml
   152	      runs-on: ubuntu-24.04
   153	  ```
   154	- `.github/workflows/ci.yml:63-65` (job `test-mariadb`): las tres líneas de antes
   155	  ```yaml
   156	      # Corre en el Xeon solo con RUNNER_CI=xeon; los forks nunca
   157	      # corren en hardware propio.
   158	      runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
   159	  ```
   160	  quedan en una sola:
   161	  ```yaml
   162	      runs-on: ubuntu-24.04
   163	  ```
   164	- Al final del archivo, después de `ci.yml:131` (el `fi` final del paso «La corrida usó MariaDB de verdad»), una línea en blanco y este job (dentro de `jobs:`, con dos espacios de
   165	  indentación como los demás), literal:
   166	  ```yaml
   167	    ci-listo:
   168	      name: CI listo
   169	      if: always()
   170	      needs: [test, test-mariadb]
   171	      runs-on: ubuntu-24.04
   172	      timeout-minutes: 5
   173	      permissions: {}
   174	      steps:
   175	        - name: Todos los jobs de CI terminaron en success o skipped
   176	          env:
   177	            RESULTADOS: ${{ join(needs.*.result, ' ') }}
   178	          run: |
   179	            for r in $RESULTADOS; do
   180	              case "$r" in
   181	                success|skipped) ;;
   182	                *) echo "::error::un job de CI terminó en $r"; exit 1 ;;
   183	              esac
   184	            done
   185	  ```
   186	- Nada más cambia: ni el resto de los jobs, ni `on`, ni `permissions`, ni otros workflows.
   187	
   188	Verde (código 0):
   189	1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/CiSinXeonTest.php tests/CiTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed" && vendor/bin/pint --test tests/CiSinXeonTest.php && actionlint && test -z "$(git grep -nE "RUNNER_CI|xeon-ci|self-hosted" -- .github)"'`
   190	
   191	Commit (una sola invocación de shell, literal):
   192	`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y suma el job agregador «CI listo»" "El Xeon se va: el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs y queda ubuntu-24.04 fijo, la misma imagen que el scaffold. «CI listo» agrupa todos los jobs de ci.yml para que el ruleset de la organización exija un solo check, y cae si alguno no terminó en success o skipped." >"$m" && git add -- tests/CiSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml tests/CiSinXeonTest.php; r=$?; rm -f "$m"; exit $r`
   193	
   194	Alcance, tras el commit (un commit, dos archivos exactos, árbol limpio):
   195	2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count 49e50291d8be2fb4910db3dafcecbfd112b9071b..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: el CI corre en ubuntu-24.04 hospedado y suma el job agregador «CI listo»" && test "$(git diff --name-only 49e50291d8be2fb4910db3dafcecbfd112b9071b HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/CiSinXeonTest.php " && test -z "$(git status --porcelain)"'`
   196	
   197	## Verificación final (la corre el ARQUITECTO, no el constructor; ninguna necesita Docker)
   198	
   199	Cada `<cmd>` envuelto así, de a uno y en orden: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0:
   200	1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v bats && test -x "$HOME/bin/carga-segura" && test -x vendor/bin/pest`
   201	2. `actionlint` — `actionlint` (con shellcheck) sale 0 en la base y con el cambio (ensayado).
   202	3. `~/bin/carga-segura sin-xeon-acceso-suite -- php -d memory_limit=1G vendor/bin/pest --colors=never && ~/bin/carga-segura sin-xeon-acceso-stan -- composer stan && vendor/bin/pint --test && bats tests/githooks` — Pest completo sobre SQLite (155 en la base, 163 con el cambio, ensayado), PHPStan nivel 8, Pint y los bats del hook. `composer test:mariadb` usa Docker: queda para GitHub (job `test-mariadb`).
   203	4. `~/bin/carga-segura sin-xeon-rtf -- red-team-fuzzer . && ~/bin/carga-segura sin-xeon-upd -- universal-pattern-detector --with-semgrep .` (los dos salen 0 con el cambio, ensayado; el test usa `Process` con arreglo, no `exec`)
   204	5. `gitleaks git --redact --log-opts="49e50291d8be2fb4910db3dafcecbfd112b9071b..HEAD" .`
   205	6. `git merge-base --is-ancestor 49e50291d8be2fb4910db3dafcecbfd112b9071b HEAD && test "$(git rev-list --count 49e50291d8be2fb4910db3dafcecbfd112b9071b..HEAD)" = 1 && test -z "$(git diff --name-only 49e50291d8be2fb4910db3dafcecbfd112b9071b HEAD -- .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B 49e50291d8be2fb4910db3dafcecbfd112b9071b..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`
   206	
   207	Remoto, que registra el ARQUITECTO tras empujar `ci/sin-xeon` y abrir el PR a `develop` (prueba de ejecución real en GitHub hospedado, con «CI listo» incluido). Salida esperada: 0.
   208	`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-laravel-acceso'`
   209	
   210	## Fuera de alcance
   211	
   212	- Despliegue: el repo no tiene workflows de despliegue; si apareciera uno, no se toca en este plan.
   213	- Docs, README, CHANGELOG, `.superpowers/` y los hooks de `.githooks/` (solo nombran `xeon` en un nombre de archivo).
   214	- La variable de repo `RUNNER_CI` en GitHub y el ruleset de la organización (los ajusta Brain).
   215	- Cualquier otro cambio en `ci.yml` (acciones, pasos, permisos, triggers).
   216	
   217	PLAN_LISTO

exec
/bin/bash -lc "rg -n 'verificacion|superpowers|minimax' .gitignore .git/info/exclude 2>/dev/null; git check-ignore -v .superpowers/minimax/sin-xeon/verificacion.txt 2>/dev/null || true; git ls-files .superpowers/minimax/sin-xeon/plan.md .superpowers/minimax/sin-xeon/verificacion.txt" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
 succeeded in 0ms:
.gitignore:2:/.superpowers/
.gitignore:2:/.superpowers/	.superpowers/minimax/sin-xeon/verificacion.txt

exec
/bin/bash -lc "nl -ba /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh | sed -n '203,285p'" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
 succeeded in 0ms:
   203	  if (( vuelta_ok )); then
   204	    fallidas=0
   205	    tuvo_vuelta_buena=1
   206	    ultimo_total=0
   207	    ultimo_verdes=0
   208	    ultimo_no_verdes=0
   209	    ultimo_pendientes=0
   210	    : >"$tmp_dir/reporte-formateado.tsv"
   211	    while IFS=$'\t' read -r clase valor nombre url; do
   212	      [[ -n "$clase" ]] || continue
   213	      printf '%s\t%s\t%s\n' "$valor" "$nombre" "$url" >>"$tmp_dir/reporte-formateado.tsv"
   214	      ultimo_total=$((ultimo_total + 1))
   215	      case "$clase" in
   216	        verde) ultimo_verdes=$((ultimo_verdes + 1)) ;;
   217	        no_verde) ultimo_no_verdes=$((ultimo_no_verdes + 1)) ;;
   218	        pendiente) ultimo_pendientes=$((ultimo_pendientes + 1)) ;;
   219	      esac
   220	    done <"$tmp_dir/reporte.tsv"
   221	    mv "$tmp_dir/reporte-formateado.tsv" "$tmp_dir/reporte.tsv"
   222	    if (( ultimo_total > 0 )); then
   223	      tuvo_checks=1
   224	    fi
   225	    if (( ultimo_total > 0 && ultimo_pendientes == 0 )); then
   226	      emitir_reporte
   227	      if (( ultimo_no_verdes > 0 )); then
   228	        exit 1
   229	      fi
   230	      exit 0
   231	    fi
   232	  else
   233	    fallidas=$((fallidas + 1))
   234	    if (( fallidas >= 5 )); then
   235	      if (( tuvo_vuelta_buena )); then
   236	        emitir_reporte
   237	      fi
   238	      error 'API de GitHub no disponible'
   239	      exit 2
   240	    fi
   241	  fi
   242	
   243	  ahora="$(date +%s)"
   244	  if (( ahora - inicio >= timeout_s )); then
   245	    if (( !tuvo_vuelta_buena )); then
   246	      error 'API de GitHub no disponible'
   247	      exit 2
   248	    fi
   249	    if (( !tuvo_checks )); then
   250	      emitir_reporte
   251	      error "no hay checks para $sha: ¿el workflow corre en esta rama?"
   252	      exit 4
   253	    fi
   254	    emitir_reporte
   255	    exit 124
   256	  fi
   257	  if (( interval_s > 0 )); then
   258	    sleep "$interval_s"
   259	  fi
   260	done

exec
/bin/bash -lc "git ls-files --error-unmatch composer.lock >/dev/null 2>&1; printf 'tracked=%s\\n' \""'$?"; git check-ignore -v composer.lock vendor/bin/pest 2>/dev/null || true; nl -ba .gitignore | sed -n '"'1,40p'" in /home/cesar/ai-worktrees/hefesto-laravel-acceso-sin-xeon
 succeeded in 0ms:
tracked=1
.gitignore:3:composer.lock	composer.lock
.gitignore:1:/vendor/	vendor/bin/pest
     1	/vendor/
     2	/.superpowers/
     3	composer.lock
     4	.phpunit.result.cache
     5	.phpunit.cache/
     6	
     7	# direnv (tokens por frente; NUNCA versionar)
     8	.envrc
     9	.direnv/
    10	
    11	# Estado local del harness de Claude Code: este paquete no versiona nada bajo `.claude/`.
    12	/.claude/
    13	
    14	# 0 bytes que crea el entorno de Claude Code; no se versiona.
    15	/.mcp.json

ERROR: You’ve hit your usage limit. Upgrade to Pro (https://chatgpt.com/explore/pro), visit https://chatgpt.com/settings/usage to purchase more credits or try again at 3:49 PM.
ERROR: You’ve hit your usage limit. Upgrade to Pro (https://chatgpt.com/explore/pro), visit https://chatgpt.com/settings/usage to purchase more credits or try again at 3:49 PM.
tokens used
67.059
rc=1
```
