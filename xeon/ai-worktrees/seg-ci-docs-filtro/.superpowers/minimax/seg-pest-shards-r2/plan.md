# seg-pest-shards-r2 — Pest del CI en 4 fragmentos (`--shard`), cada uno en serie y con su propia base

Worktree `/home/cesar/ai-worktrees/seg-pest-serie`, rama `fix/pest-serie-por-runner` (PR #412). Base: `e033eca3`.

## Diagnóstico

- Pest en serie con 2 vCPU **no entra** en el tope de 55 min. Evidencia, PR #412, run `47188443018`, job `144547009621`, imagen `ubuntu-26.04`:
  - el log dice `pest-modo=serie nproc=2`, así que la serie funcionó;
  - el paso «Pest» corrió de 19:47:34 a 20:40:36 (53 min) y se canceló;
  - llegó a 8010 tests en verde a las 20:35:54 y no terminó.
- En paralelo con 2 vCPU, MariaDB se cuelga (run `47157432388`, #411). En paralelo con 4 núcleos no está probado.
- **Fragmentos:** el `tests` de `.github/workflows/ci.yml` (línea ~249, `name: Pint + Pest`) pasa a ser una matriz de 4 fragmentos en `ubuntu-latest`.
  - Cada fragmento corre en su propio runner, con sus propios servicios `mariadb` y `redis` (`ci.yml:~267-284`). No comparten base: el cuelgue del paralelo no puede ocurrir.
  - Cada fragmento corre en serie (`nproc` ≤ 2, la regla del #412) con `--shard=k/4`.
  - Estimación: unos 15 min de Pest por fragmento, contra los 55 min del tope, que no cambia.
- **Soporte de `--shard`:** Pest instalado `v4.7.8` (`composer.lock`) lo trae en `vendor/pestphp/pest/src/Plugins/Shard.php`.
  - El formato es `index/total`, con índice desde 1 (`Shard.php:518`: rechaza `index <= 0` o `index > total`).
  - Sin `tests/.pest/shards.json`, reparte con `array_chunk` sobre la lista de tests (`Shard.php:136`): entre los 4 fragmentos se cubre todo.
  - Es compatible con `--parallel` (`Shard.php:171`).
- Hoy el `tests` hace todo una vez: Pint, PHPStan, `composer audit`, prefork, npm audit, node, tsc y Vitest (pasos 6-8 y 12-18). Con la matriz, esos pasos corren **solo en el fragmento 1** (`if: matrix.shard == 1`), para no pagar cuatro veces lo mismo.
  - Migraciones, permisos de base y Pest corren en los 4.
- `ya-probado` (`ci.yml:~125-135`) exige verdes los jobs de `JOBS_PESADOS` por su nombre visible. Con la matriz, GitHub los nombra `Pint + Pest (1/4)` … `Pint + Pest (4/4)`, igual que `Playwright E2E (k/2)`. Hay que listar los 4.
  - El candado de esa lista es `tests/Feature/ReleaseSinRepetirLaSuiteTest.php`. Su `idsPorNombreDeJob()` ya expande `${{ matrix.shard }}`.
- **Alcance: GitHub.** Por orden de César, el CI corre solo en GitHub y el del Xeon está apagado (`RUNNER_CI` no vale `xeon`). En `ubuntu-latest` (2 vCPU), cada fragmento entra en la rama serie del #412.
  - Si algún día el CI vuelve al Xeon, cada fragmento usará la rama paralela de siempre (`nproc - 1` procesos), con hasta 4 VM a la vez. Esa combinación **no se mide en este carril** y queda fuera de alcance.
  - La rama paralela igual recibe `--shard` y tiene su rojo propio (R5), para que no se pierda en silencio.
- `e2e-android` depende de `needs.tests.result == 'success'`. Con matriz, GitHub da `success` solo si los 4 fragmentos terminan en success. No cambia.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque es configuración de CI y sus tests.

## Datos de cliente: no

Solo el workflow de CI y tests de su forma; sin datos personales ni de producción.

## Docker permitido

Solo para la base y Redis de prueba de Pest, a través de `~/bin/carga-segura` con `/home/cesar/.local/share/seg-mfa/seg-test.sh`.

## Hooks omitidos: ninguno

Commits con `git -c core.fsmonitor=false commit --only -- <rutas>`, con el pre-commit del repo activo y sin `-c core.hooksPath=/dev/null`. Sin `--no-verify`.

## Tarea 1 — Matriz de 4 fragmentos en el job `tests`

### Cambios exactos en `.github/workflows/ci.yml`

1. Job `tests`:
   - `name: Pint + Pest (${{ matrix.shard }}/4)`.
   - Se agrega, justo después de `timeout-minutes`:
     ```yaml
     strategy:
       fail-fast: false
       matrix:
         shard: [1, 2, 3, 4]
     ```
   - `runs-on`, `needs`, `if`, `timeout-minutes`, `services` y `env` del job **no cambian**.
2. Paso «Pest» (ver el bloque exacto abajo): `env` con exactamente dos claves, `RUNNER_ES_GITHUB` (igual que hoy) y `PEST_FRAGMENTO: ${{ matrix.shard }}/4`.
   ```yaml
   - name: Pest
     env:
       RUNNER_ES_GITHUB: ${{ runner.environment == 'github-hosted' }}
       PEST_FRAGMENTO: ${{ matrix.shard }}/4
     run: |
       if [ "$RUNNER_ES_GITHUB" = "true" ] && [ "$(nproc)" -le 2 ]; then
         echo "pest-modo=serie nproc=$(nproc) fragmento=$PEST_FRAGMENTO"
         php -d memory_limit=1G ./vendor/bin/pest --shard="$PEST_FRAGMENTO" --exclude-group=prefork
       else
         procesos=$(( $(nproc) - 1 ))
         [ "$procesos" -ge 2 ] || procesos=2
         echo "pest-modo=paralelo nproc=$(nproc) procesos=$procesos fragmento=$PEST_FRAGMENTO"
         php -d memory_limit=1G ./vendor/bin/pest --parallel --processes="$procesos" --shard="$PEST_FRAGMENTO" --exclude-group=prefork
       fi
   ```
   Los comentarios que hoy preceden al paso se conservan y se agrega una línea que explique el fragmento.
3. **Pasos que corren solo en el fragmento 1** (`if: matrix.shard == 1`, literal; hoy ninguno tiene `if`):
   - `Verificar formato (Pint)`
   - `Análisis estático (PHPStan nivel 8, sin baseline)`
   - `Auditoría de dependencias (composer audit)`
   - `Pest (integración de queue-prefork, sin paralelo)`
   - `Setup Node.js`
   - `Instalar dependencias de Node`
   - `Auditoría de dependencias de Node (npm audit)`
   - `Tests de la app de terreno`
   - `Tipos de la consola (typescript:transform + tsc --noEmit)`
   - `Pruebas del cliente (Vitest)`

   **Pasos que corren en los 4 fragmentos**, sin `if`: el `actions/checkout`, `apt y curl robustos (mitigación CI Xeon, 1-dic)`, `Setup PHP`, `Cache de dependencias Composer`, `Instalar dependencias`, `Preparar entorno`, `Migraciones`, `Permisos para las bases de Pest en paralelo` y `Pest`.
4. `ya-probado`: en `JOBS_PESADOS`, la línea `'Pint + Pest'` se reemplaza por 4 líneas, `'Pint + Pest (1/4)'` … `'Pint + Pest (4/4)'`, en ese orden y en el mismo lugar. Se actualiza el comentario de arriba: Pest también corre en fragmentos, y si se agregan fragmentos se agregan acá.

### Tests (rojo primero)

**Nuevo `tests/Feature/PestEnFragmentosTest.php`.** Lee `ci.yml` con `Symfony\Component\Yaml\Yaml::parseFile(base_path('.github/workflows/ci.yml'))`, igual que `PestEnSerieSegunElRunnerTest.php`. Casos:
- **`el job tests es una matriz de 4 fragmentos que no se cancelan entre sí`:**
  - `$job['strategy']` es exactamente `['fail-fast' => false, 'matrix' => ['shard' => [1, 2, 3, 4]]]`;
  - `$job['name']` es exactamente `'Pint + Pest (${{ matrix.shard }}/4)'`.
- **`el denominador del fragmento coincide con la matriz`:**
  - el `env` del paso «Pest» tiene exactamente las claves `['RUNNER_ES_GITHUB', 'PEST_FRAGMENTO']`;
  - `PEST_FRAGMENTO` es `'${{ matrix.shard }}/'.count($job['strategy']['matrix']['shard'])`;
  - el `name` del job termina en `'/'.count(...).')'`.
- **`los pasos únicos corren sólo en el fragmento 1 y los de la suite en todos`:** recorre `$job['steps']`.
  - Para cada paso de la lista «solo en el fragmento 1» (por nombre exacto): `($paso['if'] ?? null) === 'matrix.shard == 1'`.
  - Para cada paso de la lista «en los 4» (por nombre exacto; el checkout por `uses` que empieza con `actions/checkout@`): `array_key_exists('if', $paso) === false`.
  - El total de pasos es 19 y cada paso está en una de las dos listas: un paso nuevo sin clasificar rompe el test.
- **`ya-probado exige los 4 fragmentos de Pest`:** usa el texto del `run` del paso `Buscar una corrida verde con el mismo árbol` del job `ya-probado`. Con la misma expresión que `jobsPesadosDelScript()` (`/JOBS_PESADOS=\((.*?)\n\)/s` y luego `/'([^']+)'/`), la lista exacta es `['Pint + Pest (1/4)', 'Pint + Pest (2/4)', 'Pint + Pest (3/4)', 'Pint + Pest (4/4)', 'Playwright E2E (1/2)', 'Playwright E2E (2/2)', 'Transcriptor (pytest, sin modelos)', 'Vision (ruff, pytest)']`.

**`tests/Feature/PestEnSerieSegunElRunnerTest.php`** (se ajusta; ningún caso se borra):
- `array_keys($env)` pasa a ser `['RUNNER_ES_GITHUB', 'PEST_FRAGMENTO']`.
- `ejecutarPasoPestSegunRunner()` agrega `'PEST_FRAGMENTO=2/4'` al `env -i`.
- Las 7 filas de «corre en serie sólo…» y las 2 de «se propaga…» quedan con su salida exacta nueva:
  - el eco lleva ` fragmento=2/4` al final;
  - el `php` falso recibe `[--shard=2/4]` justo antes de `[--exclude-group=prefork]`.
  - Ejemplo serie: `"pest-modo=serie nproc=2 fragmento=2/4\nPHP [-d] [memory_limit=1G] [./vendor/bin/pest] [--shard=2/4] [--exclude-group=prefork]\n"`.
  - Ejemplo paralelo: `"pest-modo=paralelo nproc=6 procesos=5 fragmento=2/4\nPHP [-d] [memory_limit=1G] [./vendor/bin/pest] [--parallel] [--processes=5] [--shard=2/4] [--exclude-group=prefork]\n"`.
- El resto del archivo no cambia, incluido el caso del paso hermano de prefork, cuyo `run` sigue siendo exactamente `php -d memory_limit=1G ./vendor/bin/pest --group=prefork`; ese caso no mira el `if`.

**`tests/Feature/ReleaseSinRepetirLaSuiteTest.php`:**
- `expect($pesados)->toContain('Pint + Pest')` pasa a exigir los 4 nombres `Pint + Pest (k/4)` y `->not->toContain('Pint + Pest')`.
- `$corridaVerde` reemplaza la línea `"Pint + Pest\tsuccess"` por 4 líneas `"Pint + Pest (k/4)\tsuccess"`.
- Se agrega `$corridaPest3Rojo = str_replace("Pint + Pest (3/4)\tsuccess", "Pint + Pest (3/4)\tfailure", $corridaVerde);`. También un caso en el dataset de «ante cualquier respuesta de la API…», llamado `'el fragmento 3 de Pest falló'`, con las mismas respuestas que `'el fragmento 2 de Playwright falló'`, salvo `jobs*` → `[$corridaPest3Rojo, 0]`, y el mismo `probado`/`android` esperado que ese caso.

### Rojos exigidos (mutaciones del arquitecto sobre `ci.yml`, con restauración)

- **R1:** quitar `--shard="$PEST_FRAGMENTO" ` de la rama serie → falla `corre en serie…` (las filas de GitHub con 1 y 2 núcleos).
- **R2:** `fail-fast: false` → `fail-fast: true` → falla `PestEnFragmentosTest` (matriz).
- **R3:** quitar el `if: matrix.shard == 1` de PHPStan → falla `PestEnFragmentosTest` (pasos únicos).
- **R5:** quitar `--shard="$PEST_FRAGMENTO" ` de la rama paralela → falla `corre en serie…` (las filas de Xeon y de GitHub con 3 y 4 núcleos) y `se propaga…` (paralelo).
- **R4:** volver a `'Pint + Pest'` en `JOBS_PESADOS` → fallan `PestEnFragmentosTest` (ya-probado) y `ReleaseSinRepetirLaSuiteTest`.

Cada rojo se registra con `verificar.sh seg-pest-shards-r2 1 --rojo '<cmd>'`, y su razón con `razon-del-rojo.sh`, copiado de `seg-pest-serie-r3b`.

### Verificación de la tarea

Comandos literales, sin variables de shell intermedias:

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-shards-r2 1 '~/bin/carga-segura seg-pshards-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-pest-serie tests/Feature/PestEnFragmentosTest.php tests/Feature/PestEnSerieSegunElRunnerTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php tests/Feature/CiEnParaleloTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Unit/QueuePreforkFueraDelParaleloTest.php tests/Unit/HorizonDelEntornoDePreforkTest.php'`
- **Los fragmentos reales son disjuntos y cubren toda la suite (sin `prefork`):** `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-shards-r2 1 'bash /home/cesar/ai-worktrees/seg-pest-serie/.superpowers/minimax/seg-pest-shards-r2/fragmentos-cubren-todo.sh /home/cesar/ai-worktrees/seg-pest-serie 4'`
  - El script se versiona junto al plan. Compara `pest --list-tests --exclude-group=prefork` con la unión de `--shard=k/4` (k = 1..4): sin duplicados, sin faltantes y ningún fragmento vacío.
  - El grupo `prefork` queda fuera de los fragmentos y lo corre su paso propio en el fragmento 1, protegido por el test de pasos únicos.

## Verificación final

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-shards-r2 final '~/bin/carga-segura seg-pshards-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-pest-serie tests/Feature/PestEnFragmentosTest.php tests/Feature/PestEnSerieSegunElRunnerTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php tests/Feature/CiEnParaleloTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Unit/QueuePreforkFueraDelParaleloTest.php tests/Unit/HorizonDelEntornoDePreforkTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-shards-r2 final 'bash /home/cesar/ai-worktrees/seg-pest-serie/.superpowers/minimax/seg-pest-shards-r2/fragmentos-cubren-todo.sh /home/cesar/ai-worktrees/seg-pest-serie 4'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-shards-r2 final 'php8.4 vendor/bin/pint --test tests/Feature/PestEnFragmentosTest.php tests/Feature/PestEnSerieSegunElRunnerTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-shards-r2 final 'actionlint -ignore SC2012 .github/workflows/ci.yml'`
  - `actionlint` es obligatorio y sin respaldo. El único aviso que se ignora es el SC2012 preexistente (`ci.yml:1380`, informativo, `ls` en un paso ajeno): hoy, en `e033eca3`, `actionlint` sale 1 solo por él, y con `-ignore SC2012` sale 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-shards-r2 final 'git diff --name-only e033eca3..HEAD | grep -v "^\.superpowers/" | sort | diff - <(printf "%s\n" .github/workflows/ci.yml docs/CI-RUNNERS-XEON.md tests/Feature/PestEnFragmentosTest.php tests/Feature/PestEnSerieSegunElRunnerTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php)'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-shards-r2 final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-shards-r2 final 'universal-pattern-detector --with-semgrep --todo tests/Feature/PestEnFragmentosTest.php'`
- `docs/CI-RUNNERS-XEON.md`: una nota breve (fecha 2026-12-03) que explique el porqué con los números del run `47188443018`, los 4 fragmentos y que los pasos únicos van solo en el 1.

**Cierre en el CI (lo hace el arquitecto, no el constructor).** En el PR #412, los 4 jobs `Pint + Pest (k/4)` terminan en `success`.
- Cada log del paso «Pest» trae `pest-modo=serie nproc=2 fragmento=k/4`.
- La suma de los `Tests: N passed` de los 4 es ≥ 8010.
- Ningún job pasa de 40 min.
- Se citan el `run_id`, los 4 `job_id` y las duraciones.
- Después: `pr-verde-estricto.sh 412`.

**Precondición del merge del #412 (la cumple el arquitecto antes de fusionar):**
- `seg-release-r2-checks-obligatorios.txt` (slug `seg-release-1dic-r2`) reemplaza `Pint + Pest` por los 4 `Pint + Pest (k/4)`, en un commit del plan de release.
- `develop` y `main` no tienen protección de rama ni rulesets: `branches/<rama>/protection` da 404 y `rulesets` da `[]`, consultado el 2026-12-03. El renombre no bloquea ningún check obligatorio de GitHub.
- `ya-probado` exige los 4 nombres en el mismo commit que la matriz, por la Tarea 1.4, así que no hay ventana en la que no se exija ningún fragmento.

## Fuera de alcance

- `tests/.pest/shards.json` (`--update-shards`, reparto por tiempo).
- Los runners grandes (`RUNNER_ANDROID`) para `tests`.
- El tope de 55.
- `RUNNER_CI_LIVIANO` y su test.
- No cambiar `CARGA_MAX_TRABAJOS`.
- `verificacion.txt` es de solo anexar.

## Crítica registrada (Codex; Gemini sin cuota)

Excepción de Brain: crítica de Codex registrada + `ARQ_CRITICA_PLAN=0`; re-crítica de Gemini cuando vuelva su cuota.
Log: `/home/cesar/ai-worktrees/_logs/codex-critica-seg-pest-shards-r2.log`. Veredicto literal: `CRITICA: OBJECIONES`.
1. Serie solo en GitHub; el Xeon no está cubierto → alcance declarado: CI solo en GitHub por orden de César; el Xeon queda fuera de alcance.
2. Carga en el Xeon → igual que la 1: el CI del Xeon está apagado; no se mide y se declara.
3. Faltaba probar que los fragmentos son disjuntos y completos → `fragmentos-cubren-todo.sh`, versionado, en la Tarea 1 y en la final.
4. Faltaba el rojo de la rama paralela → R5.
5. `$PEST` con `~` no se expande dentro de `verificar.sh` → comandos literales.
6. `actionlint || python` ocultaba errores → `actionlint -ignore SC2012`, obligatorio; el SC2012 preexistente está documentado.
7. Renombre de checks → precondición del merge: lista del release actualizada y sin protección de rama (verificado).

## Por qué r2

`seg-pest-shards` se construyó (commit `0eb729bc`). Su `verificacion.txt` quedó con un bloque `VERIFICAR` abierto: el arquitecto detuvo la corrida a mitad del rojo R1 para agregar las comprobaciones de razón, y `verificar.sh` rechaza todo anexo posterior. r2 es el mismo plan, ya criticado por Codex con las objeciones incorporadas, sobre el mismo commit de código. La evidencia se repite desde cero. Se sella con `ARQ_CRITICA_PLAN=0` por eso.

PLAN_LISTO
