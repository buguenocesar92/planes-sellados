# req-github-carreras: tres carreras del puente con GitHub (#197)

Hefesto, zona sensible (puente con GitHub, estados de requerimientos, auditoría). Construye Codex, revisa Opus y confirma Copilot (regla de Brain, 4-dic). El constructor y el confirmador son GPT. agy no tuvo sesión el 4-dic: la crítica es de Codex, con `ARQ_CRITICA_PLAN=0`.

## Datos de cliente: no

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

Revisión cruzada de #197 (`/home/cesar/Dev/reports/personal/hefesto-scaffold-197-hallazgos-r2-20261204.md`). En la HEAD e4326739 de `feature/req-portal` siguen tres hallazgos:

1. **Opus, carril github, hallazgo 2.** `presets/modulos/requerimientos/src/GitHub/SincronizarTraza.php:30-38`: el job no tolera `TransicionRechazada`.
   - El comando sí la tolera (`src/Consola/SincronizarTrazas.php:80-88`).
   - Si el comando despliega el requerimiento mientras corre el job, el job falla y gasta 3 reintentos con backoff, y deja ruido en `failed_jobs`.
2. **Codex, carril integración, hallazgo 2.** `src/GitHub/GitHubBridgeService.php:121-162`: no es atómico.
   - El orden es: la comprobación de `RamaOcupada`, el `firstOrCreate` de la traza y la escritura en GitHub.
   - Dos jobs de requerimientos distintos que calculan la misma rama pueden pasar los dos la comprobación y escribir los dos en la rama.
3. **Codex, carril integración, hallazgo 3.** `src/GitHub/SincronizadorDeTrazas.php:142-156` (`aplicarLote`): lee `audit_lote_id` del modelo en memoria, antes y fuera de la transacción.
   - Una traza leída antes de que otra ejecución fije un lote se pisa sin motivo y sin `LoteYaFijado`.

Los demás hallazgos de esos carriles ya están corregidos en e4326739: `prsDeRama` con un 500 y PR contra otra rama base (`ClienteGitHub.php:101-103` y `SincronizadorDeTrazas.php:79-88`).

## Comportamiento exigido

### A. El job tolera la carrera

`SincronizarTraza::handle` captura solo `TransicionRechazada` y delega en un método estático público nuevo, `SincronizarTraza::manejarRechazo(TransicionRechazada $e, int $trazaId, int $requerimientoId): void`. Ese método vuelve a lanzar `$e` (la misma instancia) o registra el log, y decide con otro método estático público nuevo, `SincronizarTraza::rechazoPorCarrera(int $requerimientoId): bool`. Ese método lee el estado sin scopes y devuelve `true` si el requerimiento existe y ya no está en `EnConstruccion`:
- con `true` (otro proceso lo desplegó), termina sin error y registra `Log::info('requerimientos.github.carrera_tolerada', ['traza' => $id])`;
- con `false`, vuelve a lanzar la excepción, porque es un rechazo real.

El job no captura nada más: `GitHubNoDisponible` se sigue propagando para que la cola reintente.

### B. La rama se reserva con candado

En `GitHubBridgeService::abrir`, la comprobación de `RamaOcupada`, el `firstOrCreate` y todo lo que escribe en GitHub van dentro de `Cache::lock('requerimientos:github-rama:'.sha1($repo->fullName().'|'.$rama), 120)`.

- **Espera:** `->block(GitHubBridgeService::esperaCandado(), …)`. `esperaCandado(): int` es un método estático público que lee `config('requerimientos.github.espera_candado')`: devuelve el valor si es un `int` de 0 a 30; con cualquier otro valor (null, -1, 31, '5', 'x', 2.5) devuelve 10. Si no se obtiene a tiempo (`LockTimeoutException`), se lanza `GitHubNoDisponible('candado de rama', 423)`, y la cola reintenta como con cualquier fallo transitorio de GitHub.
- **Anonimización:** queda donde está, antes del candado. Si falla, no se toma el candado ni se crea la traza.
- **Error dentro del candado:** el candado se libera. Lo garantiza `block` con closure.

### C. El lote se decide dentro de la transacción

`aplicarLote` abre la transacción y lee la traza con `lockForUpdate()` (sin scope de tenant). Decide con el valor leído de la base:
- igual → nada;
- distinto y sin motivo → `LoteYaFijado` y no escribe;
- con motivo o sin lote previo → escribe y registra el evento como hoy.

Al final, haya escrito o lanzado `LoteYaFijado`, el modelo `$t` queda con el `audit_lote_id` real de la base (`refresh` en `finally` o equivalente). Así el mensaje del comando (`SincronizarTrazas.php:74-77`) muestra el lote verdadero.

### Riesgo residual declarado

Los tests usan `CACHE_STORE=array` (`phpunit.xml:35`), así que prueban la exclusión dentro de un proceso, no entre workers. Entre workers, la atomicidad depende de que el almacén de caché soporte candados atómicos. En producción es `redis` (`.env.example:161`), y redis los soporta. No se agrega un test con redis.

## Patrones de diseño (Refactoring Guru)

No amerita un patrón nuevo. Los tres arreglos son de concurrencia, con las primitivas de Laravel que ya usa el módulo:
- `Cache::lock` para el candado de la rama;
- `lockForUpdate` dentro de `DB::transaction`, el mismo patrón que `RequerimientoTransiciones.php:101-106`;
- una cláusula `catch` en el job.

Un Command o un Strategy para clasificar el rechazo agregaría indirección sin un segundo caso que la justifique. Los métodos estáticos `manejarRechazo`, `rechazoPorCarrera` y `esperaCandado` existen solo para probar, porque las clases colaboradoras son `final`.

## Tarea 1 (TDD)

Tests nuevos (la ruta es `tests/Generador/Modulos/Requerimientos/`). Usa los helpers existentes (`EscenarioGitHub`, los `beforeEach` de `SincronizarTrazasTest.php` y `GitHubBridgeTest.php`), `Http::preventStrayRequests()` y endpoints exactos.

- **`SincronizarTrazasTest.php`, un `it` (A1):** el job no lanza si la transición se rechaza porque el requerimiento ya está desplegado.
  - Mismo patrón que el test de `:175`. El `Http::fake` callback pone el requerimiento en `DesplegadoAuditado` al consultar los PR.
  - Se ejecuta `(new SincronizarTraza($traza->id))->handle(app(SincronizadorDeTrazas::class))` con `Log::spy()`.
  - Se afirma que no lanza, que el estado queda `DesplegadoAuditado` y que `Log::shouldHaveReceived('info')->with('requerimientos.github.carrera_tolerada', ['traza' => $traza->id])` se llamó una vez.
- **Mismo archivo, `it` (A3, ronda 2 punto 1):** `SincronizarTraza::manejarRechazo(new TransicionRechazada(...), $traza->id, $req->id)`, con el constructor real de `src/Transiciones/TransicionRechazada.php:14`.
  - Con el requerimiento en `EnConstruccion`, lanza esa misma instancia (`toThrow` y comprobación de identidad con `try`/`catch`).
  - En `DesplegadoAuditado`, no lanza.
- **Mismo archivo, `it` (A4, ronda 2 punto 1):** con `EscenarioGitHub::github` respondiendo 500 a la lista de PR, `(new SincronizarTraza($traza->id))->handle(app(SincronizadorDeTrazas::class))` lanza `GitHubNoDisponible`: el job no la traga.
- **Mismo archivo, `it` (A2):** `SincronizarTraza::rechazoPorCarrera` da `false` con el requerimiento en `EnConstruccion`, `true` en `DesplegadoAuditado` y `false` con un id inexistente. También da `true` para un requerimiento de OTRO tenant en `DesplegadoAuditado`, con el resolutor del tenant actual apuntando a otro (ronda 2 punto 2): así se prueba la lectura sin scopes. `RequerimientoTransiciones` y `SincronizadorDeTrazas` son `final`, así que el camino que vuelve a lanzar se prueba por este método (crítica 1).
- **`GitHubBridgeTest.php`, `it` (B1):** con `config(['requerimientos.github.espera_candado' => 0])` y el candado `'requerimientos:github-rama:'.sha1(EscenarioGitHub::REPO.'|'.$rama)` ya tomado (`Cache::lock(...)->get()`), `abrir()` lanza `GitHubNoDisponible`.
  - La excepción tiene `operacion === 'candado de rama'` y `status === 423`.
  - No se envía ninguna petición POST, PUT ni PATCH, y no se crea traza.
- **Mismo archivo, `it` con dataset (B3, ronda 2 punto 4):** `GitHubBridgeService::esperaCandado()` da 0, 30 y 7 con esos enteros. Con `null`, -1, 31, `'5'`, `'x'` y 2.5 da 10.
- **Mismo archivo, `it` (B2):** si GitHub responde 500 al crear la rama dentro del candado, `abrir()` lanza `GitHubNoDisponible`. Después, `Cache::lock(<mismo nombre>, 1)->get()` devuelve `true`: el candado se liberó (crítica 4).
- **`SincronizarLoteTest.php`, `it` (C1):** se prepara el fake de GitHub como en `:65` (`EscenarioGitHub::github(['pulls' => [$this->prMergeado]])`). Se toma `$t = $this->traza->fresh()` con `audit_lote_id` nulo y `RequerimientoTraza::query()->withoutGlobalScopes()->whereKey($t->id)->update(['audit_lote_id' => 'lote-A'])` lo fija por fuera.
  - `app(SincronizadorDeTrazas::class)->sincronizar($t, 'lote-B')` sin motivo lanza `LoteYaFijado`.
  - La base sigue en `'lote-A'`, `$t->audit_lote_id === 'lote-A'` (crítica 6) y no hay eventos `lote_fijado` ni `lote_reemplazado`.
- **Mismo archivo, `it` (C3, ronda 2 punto 3), con el patrón de `BloqueoAprobarTest.php:32-93`:**
  - Se usan: skip si el driver no es mariadb/mysql, los commits de la transacción de Arranque, una segunda conexión `bloqueo_b` y el `finally` con limpieza propia de todo lo creado.
  - La conexión B toma `select id from req_trazas where id = ? for update` sobre la traza. La conexión de la app pone `innodb_lock_wait_timeout = 1`.
  - `sincronizar($t, 'lote-B')` lanza `QueryException` con `errorInfo[1] === 1205`. Su `getSql()` contiene `for update` y `req_trazas`.
  - Así se prueba que la decisión del lote espera el bloqueo de la fila.
  - Si la tabla real no es `req_trazas`, se usa la de `RequerimientoTraza::getTable()`.
- **Mismo archivo, `it` (C2):** el mismo arreglo, con `sincronizar($t, 'lote-A')`: no escribe ni crea eventos de lote.

Rojo: A1, A2 y A3 (los métodos no existen), B1, B3, C1, C2 y C3 fallan antes del arreglo. A4 y B2 pueden pasar antes: son guardias de no regresión.

### Verificación de la Tarea 1

`S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los comandos se registran con `bash $S/verificar.sh req-github-carreras 1 '<cmd>'` desde la raíz del worktree `~/ai-worktrees/hefesto-req-carreras`.

La base MariaDB 11 de test (`req-carreras-db`, 127.0.0.1:3306) la levanta el arquitecto en el paso 0, y ya está arriba. El constructor no toca docker. Como el worktree no tiene `.env`, cada Pest lleva `DB_USERNAME=sistema DB_PASSWORD=sistema_pass`, las credenciales públicas de test de `ci.yml:38-45`, que no son secretas.

Los escáneres finales son estáticos. Lo que prueba las carreras son los tests (crítica 7).

- **Rojo:** `--rojo '~/bin/carga-segura carreras -- env DB_USERNAME=sistema DB_PASSWORD=sistema_pass ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/SincronizarTrazasTest.php tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php tests/Generador/Modulos/Requerimientos/SincronizarLoteTest.php'` → `rojo=1 exit=1`.
- **Verde:** el mismo comando sin `--rojo` → exit 0.
- **Módulo completo:** `~/bin/carga-segura carreras -- env DB_USERNAME=sistema DB_PASSWORD=sistema_pass ./vendor/bin/pest tests/Generador/Modulos/Requerimientos` → exit 0.
- **PHPStan:** `~/bin/carga-segura carreras -- ./vendor/bin/phpstan analyse --memory-limit=2G` → exit 0.
- **Pint:** `./vendor/bin/pint --dirty --format agent` y después `./vendor/bin/pint --test` → exit 0.

Commit único:

```
git -c core.fsmonitor=false commit --only -m "fix(requerimientos): el puente con GitHub resiste carreras de job, rama y lote" -- <rutas>
```

Sin atribución a IA.

Rutas permitidas:
- `presets/modulos/requerimientos/src/GitHub/SincronizarTraza.php`
- `presets/modulos/requerimientos/src/GitHub/GitHubBridgeService.php`
- `presets/modulos/requerimientos/src/GitHub/SincronizadorDeTrazas.php`
- `presets/modulos/requerimientos/config/requerimientos.php`, solo para la clave `github.espera_candado`, si existe ese archivo
- los tres tests

## Verificación final

- `bash $S/verificar.sh req-github-carreras final 'out="$(red-team-fuzzer --base e4326739 . 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0'`
- `bash $S/verificar.sh req-github-carreras final 'out="$(universal-pattern-detector --with-semgrep --base e4326739 . 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0'`
- `bash $S/verificar.sh req-github-carreras final 'test -z "$(git status --short --untracked-files=all)" && test -z "$(git diff --name-only e4326739 HEAD | grep -vE "^(presets/modulos/requerimientos/src/GitHub/(SincronizarTraza|GitHubBridgeService|SincronizadorDeTrazas)\.php|presets/modulos/requerimientos/config/requerimientos\.php|tests/Generador/Modulos/Requerimientos/(SincronizarTrazasTest|GitHubBridgeTest|SincronizarLoteTest)\.php)$")"'`

## Prohibido

- docker, push, PR, red, `--no-verify` o `core.hooksPath`;
- editar `.env`, `.githooks`, workflows o `composer.*`;
- subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO;
- editar o borrar verificacion.txt (solo anexa verificar.sh);
- tocar otro test para que pase.

Si un resultado difiere del plan, no cambies lo esperado: escribe `bloqueo.md` con la salida y PARA.

## Fuera de alcance

- Los tests de api y api-cierre: van en el carril req-api-tests.
- El portal.
- La e2e del portal (carril aparte, prioridad baja).
- Un índice único en la base sobre (repo, rama): las trazas compartidas heredadas lo romperían, y el candado cubre la carrera.

## Crítica previa al sellado

agy sin sesión, 4-dic. Critica Codex: `critica-codex-20261204T065507.md`, «CRITICA: OBJECIONES», 7 puntos.

- Incorporados 1 a 4, 6 y 7.
- El 5 queda como riesgo residual declarado: el almacén de producción es redis.

Ronda 2 (`critica-codex-20261204T070226.md`, «CRITICA: OBJECIONES», 5 puntos):
- Incorporados 1 (A3, A4), 2 (otro tenant en A2), 3 (C3 con bloqueo real de fila) y 4 (B3).
- El 5 se repite del 5 de la ronda 1 y sigue declarado.

Se sella tras la ronda 2.

## Solo arquitecto

- **Paso 0:**
  - `composer install`, con COMPOSER_AUTH desde `gh auth token -u buguenocesar92`, sin imprimirlo;
  - MariaDB 11 efímera, `req-carreras-db`, en 127.0.0.1:3306, con las credenciales de test de `ci.yml:38-45`;
  - se detiene al terminar el carril.
- **Revisión:** Opus. **Confirmación:** Copilot.

PLAN_LISTO
