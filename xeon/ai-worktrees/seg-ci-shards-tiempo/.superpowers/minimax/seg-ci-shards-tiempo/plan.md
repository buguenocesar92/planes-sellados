# seg-ci-shards-tiempo — Pest en 8 fragmentos balanceados por tiempo, Vitest repartido, Pint y PHPStan en su propio job

Worktree `/home/cesar/ai-worktrees/seg-ci-shards-tiempo`, rama `ci/pest-shards-por-tiempo`. Base: `80ef7e9f` (develop).

## Diagnóstico (medido en el CI, no en local)

- Run `47357768697` (PR #418, `ubuntu-latest`, 2 vCPU, Pest en serie). Duración de los jobs:
  - `Pint + Pest (1/4)`: 1373 s;
  - `(2/4)`: 1176 s;
  - `(3/4)`: 1133 s;
  - `(4/4)`: 974 s.
  - El PR típico tarda 23 min y su camino crítico es el fragmento 1.
- **Tiempos por test.** Salen del log de cada job (`gh run view 47357768697 --log --job <id>`): Pest imprime cada test con su duración, bajo `PASS  Tests\…\Clase`. Los 4 logs están en `.superpowers/minimax/seg-ci-shards-tiempo/logs/` (`145126921797.log`, `145126921826.log`, `145126921909.log`, `145126921932.log`).
  - Suma por fragmento:
    - 1/4: 736 s;
    - 2/4: 1120 s;
    - 3/4: 1075 s;
    - 4/4: 916 s.
  - Coincide con el paso «Pest» de cada job (728 / 1127 / 1081 / 920 s).
  - Total: **3847 s**, en 1041 clases.
  - Hoy `--shard` reparte por cantidad de tests (`array_chunk`, `vendor/pestphp/pest/src/Plugins/Shard.php:134`), no por tiempo. Por eso la diferencia entre fragmentos llega a 384 s.
- **Clases más lentas:**
  - `RastroSin500Test`: 325 s;
  - `Interruptores\PrimeraActivacionConcurrenteTest`: 264 s;
  - `DemoPrepararContextoTest`: 205 s;
  - `LimitesEnLasPuertasTest`: 101 s.
  - Las dos primeras son de concurrencia real (`Process::pool`): no se tocan. El máximo, 325 s, cabe en cualquier fragmento de 8.
- **Reparto por tiempo nativo de Pest 4.7.8.** Si existe `tests/.pest/shards.json` con `{"timings": {"Tests\\…\\Clase": segundos}}`, `--shard=k/N` reparte las clases por LPT (`Shard.php:119-133`, `partitionByTime`). Las clases que no están en el archivo se reparten en ronda.
  - `--update-shards` exige una corrida completa en un solo proceso (64 min en serie en GitHub, por encima del tope de 55). Por eso el archivo se genera desde los logs con un script propio.
  - Proyección LPT con los tiempos medidos: 4 → 962 s; 6 → 641 s; **8 → 481 s**.
- **El fragmento 1 carga, además, 645 s de pasos únicos:**
  - Pint: 68 s;
  - PHPStan: 28 s;
  - prefork: 18 s;
  - Node: 12 s;
  - terreno: 34 s;
  - tsc: 5 s;
  - **Vitest: 430 s** (420 archivos, 4292 tests).
  - El reparto de Pest no puede compensarlo. Con 8 fragmentos sin mover nada, el 1 quedaría en ~19 min.
- **Decisión:**
  1. Pest en **8** fragmentos con `tests/.pest/shards.json`.
  2. Vitest con `--shard=k/8` en los 8 fragmentos (Vitest 4.1 lo soporta: `vitest --help`, `--shard <index>/<count>`). Por eso `Setup Node.js` y `npm ci` pasan a correr en todos.
  3. Pint, PHPStan y `composer audit` salen a un job nuevo, `estaticos` («Pint + PHPStan»), sin servicios.
  4. Prefork, `npm audit`, terreno y tsc siguen solo en el fragmento 1.
  - Proyección por fragmento: ~40 s de arranque + 481 s de Pest + 12 s de Node + ~54 s de Vitest ≈ 10 min. El fragmento 1 suma unos 60 s más (≈ 11 min).
  - `estaticos` dura ≈ 2,5 min.
- **Candados afectados:**
  - `tests/Feature/PestEnFragmentosTest.php` (se reescribe);
  - `tests/Feature/ReleaseSinRepetirLaSuiteTest.php` (nombres de `JOBS_PESADOS` en `:147-151` y en el fixture de `:404-416`);
  - `tests/Feature/JobsLivianosEnGitHubTest.php` (`jobsLivianosDelCi()`, `:30-40`: se agrega `estaticos`);
  - `tests/Unit/FiltrosPorRutaDelCiTest.php` (pares de salto, `:278`, `:495`, `:527`, y la estructura de `ci-listo`);
  - `tools/ci/ci-listo.sh:7` (`PARES_DE_SALTO`).
- `e2e-android` (`ci.yml:1183-1187`) sigue dependiendo solo de `tests`. No cambia.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**: es configuración de CI, un generador de datos y sus tests.

## Datos de cliente: no

Logs del CI con nombres de tests y duraciones, sin datos personales.

## Hooks omitidos: ninguno

Commits con `git -c core.fsmonitor=false commit --only -- <rutas>`, sin `--no-verify`. **Sin Docker**: todo lo de este plan corre con `php` local.

## Tarea 1 — Generador de tiempos y `tests/.pest/shards.json`

### Cambios

1. `tools/ci/tiempos-de-pest.php` (nuevo, PHP 8.4, `declare(strict_types=1);`). Uso:

   `php tools/ci/tiempos-de-pest.php [--excluir=Clase1,Clase2] <log>...`

   Escribe el JSON por stdout. Hace lo siguiente:
   - lee cada log línea a línea;
   - quita las secuencias ANSI, tanto el ESC real (`\x1b\[[0-9;]*m`) como el literal `^[[…m`;
   - si la línea tiene el formato de `gh run view --log` (`<job>\t<paso>\t<timestamp> <cuerpo>`), toma solo `<cuerpo>`;
   - con `/^\s+([A-Z]{4,5})\s+(Tests\\\S+)/` fija la clase actual (cubre PASS, FAIL, WARN, DEPR, NOTI, INFO, RISKY: en `logs/145126921797.log:1510` hay una cabecera `DEPR`);
   - al ver una cabecera, registra la clase con `0.0` aunque después no sume nada (hay tests sin duración impresa, `logs/145126921797.log:1504-1508`);
   - con `/^\s+(Tests|Duration|Shard):/` deja la clase actual vacía (fin de la corrida de Pest: lo que sigue en el log —prefork, Vitest— no se suma a nadie);
   - con `/^\s+\S+\s.*\s(\d+\.\d+)s\s*$/u` suma la duración a la clase actual, si existe;
   - suma una misma clase aunque aparezca en varios logs;
   - descarta las clases de `--excluir`;
   - redondea a 3 decimales;
   - con `ksort`, imprime `json_encode(['timings' => $tiempos], JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES)."\n"`.

   Sale con 1 y escribe un mensaje en stderr en estos casos:
   - sin logs;
   - un log que no se puede leer;
   - cero clases encontradas.

2. `tests/.pest/shards.json`: generado con

   `php tools/ci/tiempos-de-pest.php --excluir='Tests\Feature\QueuePrefork\HorizonPreforkProcesaJobsTest' .superpowers/minimax/seg-ci-shards-tiempo/logs/*.log > tests/.pest/shards.json`

   Esa clase es del grupo `prefork`, que corre aparte. Se commitea así, sin editar a mano.

3. `tests/Unit/TiemposDePestTest.php` (nuevo; en `tests/Unit` no hay app de Laravel: `tests/Pest.php:46-48`). La raíz es `dirname(__DIR__, 2)`, como en `tests/Unit/QueuePreforkSinZmqEnElCiTest.php:19`; nada de `base_path()`. Fixtures en línea, escritos a un directorio temporal con `sys_get_temp_dir()` + `uniqid()`; el script se ejecuta con `new Process([PHP_BINARY, 'tools/ci/tiempos-de-pest.php', ...], dirname(__DIR__, 2))`. Casos:
   - a) Este log literal (cada línea empieza con `P\tUNKNOWN STEP\t2026-12-04T14:50:54.0716575Z `; `^[` son los dos caracteres literales `^` y `[`, como en los logs reales):
     ```
     ^[[30;42;1m PASS ^[[39;49;22m^[[39m Tests\Feature\A^[[39m
       ^[[32;1m✓^[[39;22m^[[90m it uno ^[[39m ^[[90m0.40s^[[39m  
       ^[[32;1m✓^[[39;22m^[[90m it dos ^[[39m ^[[90m1.10s^[[39m  
       ^[[33;1m-^[[39;22m^[[90m it saltado sin duración^[[39m
     ^[[30;43;1m DEPR ^[[39;49;22m^[[39m Tests\Unit\B^[[39m
       ^[[33;1m!^[[39;22m^[[90m it deprecado ^[[39m ^[[90m0.25s^[[39m  
       Tests:    3 passed (5 assertions)
       Duration: 736.12s
       ✓ línea de Vitest posterior  9.99s
     ```
     Sale exactamente `{"timings":{"Tests\\Feature\\A":1.5,"Tests\\Unit\\B":0.25}}` (comparado decodificado): ni `Duration` ni la línea posterior se suman.
   - b) La misma clase en dos logs: se suma.
   - c) `--excluir` saca la clase.
   - d) Sin argumentos: sale 1. Log inexistente: sale 1. Log sin clases: sale 1.
   - e) **Candado del archivo commiteado:**
     - `tests/.pest/shards.json` es JSON válido, con la clave `timings` y más de 900 clases;
     - ningún valor es negativo;
     - no contiene `Tests\Feature\QueuePrefork\HorizonPreforkProcesaJobsTest`;
     - al menos el 95 % de las claves corresponde a un archivo existente (`Tests\X\Y` → `tests/X/Y.php`). No el 100 %: Pest ignora las claves de clases borradas (`Shard.php:122`), y exigir todas trabaría cualquier PR que borre o renombre un test;
     - contiene `Tests\Unit\VersionAceptableDelApkTest` (la clase con cabecera `DEPR`).

### Entorno (antes del rojo)

El `vendor/` del worktree viene de otro worktree con `laravel-muni-mfa` v1.26.3 (el `composer.lock` difiere en paquetes ajenos a estos tests). No hay `composer install`. Se registra:

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo 1 'php -v && test -f vendor/bin/pest && php vendor/bin/pest --configuration=phpunit.xml tests/Feature/PestEnFragmentosTest.php'`

Si falla por el entorno (clase no encontrada, `.env`) y no por una aserción, se escribe `bloqueo.md`. No se improvisa Docker ni `composer install`.

### Rojo

Primero se escribe solo el test y se registra:

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo 1 --rojo 'php vendor/bin/pest --configuration=phpunit.xml tests/Unit/TiemposDePestTest.php'`

### Verificación

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo 1 'php vendor/bin/pest --configuration=phpunit.xml tests/Unit/TiemposDePestTest.php'`
- **Reparto real, disjunto y completo** (sin Docker):

  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo 1 'bash .superpowers/minimax/seg-ci-shards-tiempo/fragmentos-cubren-todo.sh 8'`

  Ese script ya está en la carpeta del plan y no se modifica.
- **Los tiempos sirven** (cobertura ≥ 98 % de las clases listadas, suma entre 3700 y 3900 s, LPT de 8 con el más cargado ≤ 520 s; el arquitecto lo probó con los mismos logs: 1041/1041, 3833 s, 479 s):

  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo 1 'php .superpowers/minimax/seg-ci-shards-tiempo/tiempos-validos.php'`

### Commit

`git -c core.fsmonitor=false add -- tools/ci/tiempos-de-pest.php tests/.pest/shards.json tests/Unit/TiemposDePestTest.php`, y después:

`git -c core.fsmonitor=false commit --only -m "Tiempos de Pest por clase medidos en el CI para repartir los fragmentos por tiempo" -- tools/ci/tiempos-de-pest.php tests/.pest/shards.json tests/Unit/TiemposDePestTest.php`

El cuerpo cita el run `47357768697` y los 3847 s.

## Tarea 2 — 8 fragmentos, Vitest repartido y job `estaticos`

### Cambios exactos en `.github/workflows/ci.yml`

1. **Job `tests`:**
   - `name: Pest + Vitest (${{ matrix.shard }}/8)`;
   - `matrix.shard: [1, 2, 3, 4, 5, 6, 7, 8]`;
   - en el paso «Pest», `PEST_FRAGMENTO: ${{ matrix.shard }}/8`.

   Encima de `strategy:`, un comentario de 4-5 líneas con:
   - que con el Xeon como runner (`RUNNER_CI=xeon` o Dependabot) son 8 VM con MariaDB más `estaticos` y las E2E sobre 7 ranuras: hacen cola, y se acepta;
   - los números del diagnóstico (3847 s, LPT 8 → 481 s);
   - que el reparto sale de `tests/.pest/shards.json`;
   - cómo regenerarlo: `tools/ci/tiempos-de-pest.php` sobre los logs de una corrida verde.

2. **Pasos que salen del job `tests`** (se borran de ahí):
   - «Verificar formato (Pint)»;
   - «Análisis estático (PHPStan nivel 8, sin baseline)»;
   - «Auditoría de dependencias (composer audit)».

3. **«Setup Node.js» e «Instalar dependencias de Node»** pierden su `if:` y corren en los 8 fragmentos.

4. **«Pruebas del cliente (Vitest)»:**
   - pierde su `if:`;
   - recibe `env: { VITEST_FRAGMENTO: '${{ matrix.shard }}/8' }`;
   - su `run:` pasa a ser `npm run test:js -- --shard="$VITEST_FRAGMENTO"`.

5. Siguen con `if: matrix.shard == 1`:
   - «Pest (integración de queue-prefork, sin paralelo)»;
   - «Auditoría de dependencias de Node (npm audit)»;
   - «Tests de la app de terreno»;
   - «Tipos de la consola (typescript:transform + tsc --noEmit)».

6. **Job nuevo `estaticos`,** inmediatamente antes de `tests`:
   - `name: Pint + PHPStan`;
   - `runs-on`: la misma expresión, byte a byte, que `tests`;
   - `needs: [ya-probado, cambios]`;
   - `if`: el mismo, byte a byte, que `tests`;
   - `timeout-minutes: 15`;
   - sin `services` ni `strategy`;
   - `env`: copia exacta del bloque `env:` del job `tests` (`ci.yml:~322-336`, con sus comentarios). Larastan arranca la app y no se arriesga a que le falte una variable; sin `services`, nadie se conecta a la base;
   - `steps`, copiados textualmente de `tests` y en este orden:
     - `actions/checkout` (mismo pin);
     - «apt y curl robustos (mitigación CI Xeon, 1-dic)»;
     - «Setup PHP»;
     - «Cache de dependencias Composer»;
     - «Instalar dependencias»;
     - «Preparar entorno»;
     - «Verificar formato (Pint)»;
     - «Análisis estático (PHPStan nivel 8, sin baseline)»;
     - «Auditoría de dependencias (composer audit)».
     Los tres últimos van sin `if:`.
   - **Comentarios que quedarían falsos:** en «Instalar dependencias» de **ambos** jobs, la frase «el paso «composer audit» de este mismo job» pasa a «el paso «composer audit» del job «Pint + PHPStan» (`estaticos`)». En «Setup Node.js», se agrega una línea: corre en los 8 fragmentos porque Vitest se reparte. El comentario de Vitest (`:537-539`) se ajusta a «repartido en 8 con `--shard`».

7. **`ya-probado`, `JOBS_PESADOS`.** Queda exactamente, en este orden:
   - `'Pint + PHPStan'`;
   - `'Pest + Vitest (1/8)'` … `'Pest + Vitest (8/8)'`;
   - `'Playwright E2E (1/2)'`;
   - `'Playwright E2E (2/2)'`;
   - `'Transcriptor (pytest, sin modelos)'`;
   - `'Vision (ruff, pytest)'`.

8. **`ci-listo`:** se agrega `estaticos` a `needs`, justo después de `tests`.

### `tools/ci/ci-listo.sh`

`PARES_DE_SALTO='{"estaticos":"pest","tests":"pest","e2e":"e2e","vision":"vision","transcriptor":"transcriptor"}'`

No se toca nada más del script. Si alguna rama del script nombra `tests` de forma literal (`:68`), no cambia: el job de Android sigue colgando de `tests`.

### Tests (rojo primero)

1. **`tests/Feature/PestEnFragmentosTest.php`,** reescrito con estos casos:
   - a) `tests` tiene `strategy` = `['fail-fast' => false, 'matrix' => ['shard' => [1,2,3,4,5,6,7,8]]]`, y `name` = `'Pest + Vitest (${{ matrix.shard }}/8)'`.
   - b) El denominador de `PEST_FRAGMENTO`, el de `VITEST_FRAGMENTO` y el del `name` es igual a `count(matrix.shard)`.
   - c) **Pasos únicos.** Solo en el fragmento 1, con `if` exactamente `matrix.shard == 1`: prefork, npm audit, terreno y tsc. Todos los demás pasos de `tests` van sin `if`. `tests` no contiene pasos llamados «Verificar formato (Pint)», «Análisis estático (PHPStan nivel 8, sin baseline)» ni «Auditoría de dependencias (composer audit)». Total de pasos: 16.
   - d) El paso «Pruebas del cliente (Vitest)» contiene `--shard="$VITEST_FRAGMENTO"`, y el índice de «Setup Node.js» < «Instalar dependencias de Node» < «Pruebas del cliente (Vitest)».
   - e) **Job `estaticos`:**
     - `name` = `Pint + PHPStan`;
     - `runs-on` e `if` idénticos a los de `tests`;
     - `needs` = `['ya-probado', 'cambios']`;
     - sin `services` ni `strategy`;
     - `env` idéntico al de `tests`;
     - contiene exactamente una vez cada uno de los tres pasos estáticos, sin `if`.
   - f) `JOBS_PESADOS` es exactamente la lista del punto 7.
   - g) `tests/.pest/shards.json` existe. Sin él, `--shard` vuelve a repartir por cantidad.

2. **`tests/Feature/ReleaseSinRepetirLaSuiteTest.php`:** los nombres `Pint + Pest (k/4)` pasan a ser:
   - `Pest + Vitest (k/8)`, para k = 1..8;
   - más `Pint + PHPStan`.

   Esto aplica en `:147-151` y en el fixture de la corrida verde (`:404-416`). El caso del fragmento en rojo usa `Pest + Vitest (3/8)`. Se conserva `->not->toContain('Pint + Pest')`.

3. **`tests/Feature/JobsLivianosEnGitHubTest.php`:** en `jobsLivianosDelCi()['ci.yml']` se agrega `'estaticos'` después de `'tests'`.

4. **`tests/Unit/FiltrosPorRutaDelCiTest.php`:** donde se fijan los pares de salto (`:278`, `:495`, `:527`) y los `needs` de `ci-listo`, se agrega `estaticos => pest`, con el mismo trato que `tests`.
   - En `:278` y `:495` solo se agrega `'estaticos' => 'pest'` al arreglo de pares. La base de `NECESIDADES` sale de `ci.yml` (`:214-227`), no se edita a mano.
   - En `:526-531`, el arreglo esperado queda literal y en este orden: `['estaticos' => 'pest', 'tests' => 'pest', 'e2e' => 'e2e', 'vision' => 'vision', 'transcriptor' => 'transcriptor']` (el `toBe` compara el orden de las claves).
   - Casos nuevos, literales: `'estaticos failure' => [['estaticos.result' => 'failure'], 1, '::error::estaticos failure']` y `'estaticos pest false' => [['estaticos.result' => 'skipped', 'cambios.outputs.pest' => 'false'], 0, 'estaticos skipped pest=false']`. Si el texto exacto que imprime `ci-listo.sh` difiere (`:47` y la rama de salto por par), se usa el que imprime el script y se anota en el commit.

Rojo (con los tests reescritos y `ci.yml` todavía sin tocar):

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo 2 --rojo 'php vendor/bin/pest --configuration=phpunit.xml tests/Feature/PestEnFragmentosTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Unit/FiltrosPorRutaDelCiTest.php'`

### Verificación

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo 2 'php vendor/bin/pest --configuration=phpunit.xml tests/Feature/PestEnFragmentosTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Unit/FiltrosPorRutaDelCiTest.php tests/Feature/CiEnParaleloTest.php tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/PestEnSerieSegunElRunnerTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Unit/QueuePreforkFueraDelParaleloTest.php tests/Unit/HorizonDelEntornoDePreforkTest.php tests/Unit/QueuePreforkSinZmqEnElCiTest.php tests/Unit/TiemposDePestTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo 2 'timeout 90 actionlint -shellcheck= -ignore "label \".*\" is unknown" .github/workflows/ci.yml'`
  - Si sale 124, se reintenta una vez. Si vuelve a salir 124, o sale 127, se escribe `bloqueo.md`.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo 2 '! git grep -n "Pint + Pest (" -- . ":!tests/Feature/ReleaseSinRepetirLaSuiteTest.php" ":!.superpowers"'` (los nombres viejos no quedan en ningún otro lado; hoy aparecen solo en `ci.yml:130-133` y `:282` y en los dos tests que se reescriben).
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo 2 'npx vitest run --shard=1/8'` (`--shard` funciona con la configuración del repo; ~1 min). Requiere `node_modules`: si falta, se escribe `bloqueo.md`, sin `npm ci`.

Si alguno de los tests de la lista falla por la estructura nueva (no por la lógica), se ajusta su candado al diseño de este plan y se dice cuál en el commit. **No se borra ninguna aserción.** Si hace falta borrar una, se escribe `bloqueo.md` y se detiene.

### Commit

`git -c core.fsmonitor=false add` de los archivos tocados, y después:

`git -c core.fsmonitor=false commit --only -m "Pest en 8 fragmentos por tiempo, Vitest repartido y Pint/PHPStan en su propio job" -- <rutas>`

El cuerpo lleva el porqué (fragmento 1 = 23 min, 645 s de pasos únicos, proyección ≈ 11 min) y nada de atribución a IA.

## Verificación final

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo final 'php vendor/bin/pest --configuration=phpunit.xml tests/Feature/PestEnFragmentosTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Unit/FiltrosPorRutaDelCiTest.php tests/Feature/CiEnParaleloTest.php tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/PestEnSerieSegunElRunnerTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Unit/QueuePreforkFueraDelParaleloTest.php tests/Unit/HorizonDelEntornoDePreforkTest.php tests/Unit/QueuePreforkSinZmqEnElCiTest.php tests/Unit/TiemposDePestTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo final 'bash .superpowers/minimax/seg-ci-shards-tiempo/fragmentos-cubren-todo.sh 8'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo final 'php .superpowers/minimax/seg-ci-shards-tiempo/tiempos-validos.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo final 'php vendor/bin/pint --format agent tools/ci/tiempos-de-pest.php tests/Unit/TiemposDePestTest.php tests/Feature/PestEnFragmentosTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Unit/FiltrosPorRutaDelCiTest.php && git diff --exit-code'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo final 'timeout 90 actionlint -shellcheck= -ignore "label \".*\" is unknown" .github/workflows/ci.yml'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo final 'git fetch -q origin develop && git diff --name-only "$(git merge-base origin/develop HEAD)"..HEAD | grep -v "^\.superpowers/" | sort | diff - <(printf "%s\n" .github/workflows/ci.yml tests/.pest/shards.json tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/PestEnFragmentosTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php tests/Unit/FiltrosPorRutaDelCiTest.php tests/Unit/TiemposDePestTest.php tools/ci/ci-listo.sh tools/ci/tiempos-de-pest.php | sort)'`
  - Si el constructor tuvo que ajustar otro candado, ese archivo se agrega a esta lista en un commit del plan, no del constructor. El constructor lo anota en `bloqueo.md`.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-shards-tiempo final 'universal-pattern-detector --with-semgrep .'`

**Reintento.** Si `verificacion.txt` ya tiene el `--rojo` de una tarea, no se repite. Se corrige lo observado con un commit nuevo (no `--amend`).

## Crítica del plan

Sellado con `ARQ_CRITICA_PLAN=0` por decisión del coordinador (4-dic): `criticos.sh` no acepta Codex y se ahorra Claude. Motivo: 2 rondas de crítica de Opus incorporadas; la construcción la revisa Codex y el CI del propio PR mide los tiempos nuevos.

## Fuera de alcance

- `runs-on`, `RUNNER_CI` y las etiquetas del Xeon.
- El tope de 55 min.
- Playwright E2E (25 min en el run `47348035277`): es el siguiente cuello de botella y va en otro carril.
- `LazilyRefreshDatabase` y `schema:dump`.
- Selector de tests impactados.
- `CARGA_MAX_TRABAJOS`.
- **No se usa Docker.**
- `verificacion.txt` es de solo anexar.

## Pendiente en GitHub (para el arquitecto)

- En el PR, los 8 `Pest + Vitest (k/8)` y `Pint + PHPStan` terminan en `success`.
- El log de cada fragmento dice `(time-balanced)`.
- La suma de los `Tests: N passed` de Pest es ≥ 8888. La suma de los de Vitest es 4292.
- Ningún job pasa de 12 min. Se citan el run y las duraciones.
- La compuerta es `ci-github.sh --repo Graneros-Municipalidad/seguridad-graneros --sha <cabeza>`.
- **Antes del merge:** `GH_TOKEN="$(gh auth token --user muni-graneros)" gh api repos/Graneros-Municipalidad/seguridad-graneros/branches/develop/protection/required_status_checks` y lo mismo con `main`. Si alguno exige `Pint + Pest (k/4)`, se cambia antes (hoy, 3-dic, ambos daban 404: sin protección).
- **Xeon:** con el Xeon como runner, 11 jobs pesados hacen cola en 7 ranuras. Se acepta; si molesta, otro carril hace que la matriz dependa del runner.
- **Merge:** solo con OK de dev-9e, después de #417 y de #415 en main.
- **Aviso a dev-9e:** la primera release después del merge repite la suite completa (ninguna corrida anterior tiene los nombres nuevos; `ya-probado` falla hacia probar). Además, los checks obligatorios de la release (`seg-release-r2-checks-obligatorios.txt`, slug `seg-release-1dic-r2`) cambian de `Pint + Pest (k/4)` a `Pint + PHPStan` + `Pest + Vitest (k/8)`.

PLAN_LISTO
