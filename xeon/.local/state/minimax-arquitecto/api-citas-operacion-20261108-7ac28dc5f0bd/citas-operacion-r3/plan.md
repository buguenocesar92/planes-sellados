# Plan r3: operación de las citas de pago. El tope masivo de las citas lleva su prefijo propio

Slug: `citas-operacion-r3`. Worktree `/home/cesar/Dev/muni/.worktrees/api-citas-operacion-20261108`, rama
`feature/claude-citas-operacion-20261108`, repo `Graneros-Municipalidad/ferias-api-graneros`, PR #147. HEAD de partida: `28dc2f1`
(merge de develop `48c1059`, que ya trae la PR #148 con las dependencias subidas). ZONA SENSIBLE (citas de pago, contacto de
personas, correo masivo): sin merge a `develop`.

## Datos de cliente: no

## Diagnóstico

Medido hoy (2026-12-10) en el código y en la CI:

1. **Tareas 1 a 3 de `citas-operacion-r2` cumplidas y aprobadas por Opus** (`.superpowers/minimax/citas-operacion-r2/revision-3.md`).
   La «Tarea 4» del `plan.md` actual de r2 (fusionar `741433c`) **ya no aplica**: develop integró esa PR (#148, `48c1059`) y la rama
   la recibió con `gh pr update-branch` (`28dc2f1`). No se ejecuta nada de r2.

2. **El único rojo de la CI sobre `28dc2f1`** (run `48638322029`, job «Pint + Pest», paso Pest: 4919 pasan, 1 falla, 18 omitidos) es
   `tests/Feature/Ferias/CuposPropiosTest.php:122-131`, «ningún throttle numérico queda sin prefijo propio»:
   `throttle numérico sin prefijo: ferias.citas.reenviar → throttle:6,1, ferias.citas.aviso → throttle:6,1, ferias.citas.lista → throttle:6,1`.

3. **Causa.** Develop (PR anterior a esta rama, ver comentario `CuposPropiosTest.php:18-30`) puso prefijo a todos los `throttle:N,M`
   porque sin prefijo comparten el cubo `sha1(id)` del usuario, y `FirebaseIdentity` y `User` repiten ids. Esta rama agregó tres usos
   nuevos sin prefijo:
   - `routes/ferias.php:582` → `->middleware('throttle:6,1')` en `ferias.citas.reenviar`;
   - `routes/ferias.php:598` → grupo de `ferias.citas.aviso`, último middleware `'throttle:6,1'`;
   - `routes/ferias.php:618` → grupo de `ferias.citas.lista`, último middleware `'throttle:6,1'`.
   Reproducido en local sin base de datos (mismo filtro que el test, sobre las rutas cargadas): imprime esas tres líneas y sale 1.

4. **Decisión de diseño.** Hoy las tres rutas comparten UN cubo de 6/min («la cuota de las operaciones masivas»,
   `tests/Feature/Ferias/Citas/AsistenciaDeCitaTest.php:190-200`), y Opus aprobó ese comportamiento. La corrección mínima conserva
   el número y el cubo compartido entre ellas tres y lo separa de todo lo demás: las tres pasan a `throttle:6,1,ferias-citas-masivas`.
   Así ninguna otra ruta del usuario gasta ni comparte ese cupo.

5. **Test que queda vacío.** `AsistenciaDeCitaTest.php:208` afirma `not->toContain('throttle:6,1')`. Con el prefijo, esa aserción
   pasaría siempre aunque la asistencia volviera a llevar el tope. Se conserva la guarda vieja y se agrega una que rechaza cualquier
   tope con el prefijo `ferias-citas-masivas`, sea cual sea su número.

5b. **Prueba de comportamiento.** Ningún test de la rama ve un 429 en estas rutas: las comparaciones de cadenas no detectarían un cubo por
   IP (por ejemplo, si el throttle corriera antes que `auth:sanctum`). Se agrega a `AsistenciaDeCitaTest.php` un caso con peticiones reales
   (escenario `EscenarioCitas`, que ya tiene citas el `2026-12-07` y las identidades `uid-admin` y `uid-gestor`, `tests/Support/EscenarioCitas.php:54-56`).
   Es una guarda de regresión: con el cubo compartido de antes también pasaría, así que su rojo no es el de esta ronda; corre en la CI.

6. **Por qué la verificación focal no es Pest en local:** `CuposPropiosTest` usa `RefreshDatabase` y las migraciones necesitan MariaDB
   (`REGEXP_REPLACE` en `create_personas_table.php:58`; en SQLite falla). No hay base de prueba propia en el host y Docker no está
   permitido. Por eso: el rojo/verde focal es un script PHP sin base de datos que repite el filtro del test (`CuposPropiosTest.php:124-129`),
   y el test real (`CuposPropiosTest` y `AsistenciaDeCitaTest`) lo prueba la CI completa en la Tarea final.

7. PHP: el repo exige PHP `^8.5` (`composer.json:15`) y el `php` del sistema es 8.4. Todo comando PHP usa el envoltorio
   `/tmp/php85-citas-r2/bin/php` (PHP 8.5.13) anteponiendo `PATH=/tmp/php85-citas-r2/bin:$PATH`. `vendor/` ya está sincronizado
   con el lock de `28dc2f1` (lo instaló el coordinador).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es el tercer parámetro de un middleware en tres líneas.

## Reglas para el constructor

- Trabaja SOLO en el worktree de arriba y en esta rama. Antes de empezar: `bash /home/cesar/Dev/scripts/sesion estado .`, `git status`,
  `git log --oneline -3`. HEAD debe ser `28dc2f1` y el árbol limpio (se tolera el archivo sin seguimiento `sistema_test`: no se
  borra ni se commitea). Si no, para y reporta.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación con
  `bash $S/verificar.sh citas-operacion-r3 <N|final> [--rojo] '<comando>'`, de a una, nunca en paralelo. `verificacion.txt` es de solo anexar.
- Todo comando PHP pasa por `~/bin/carga-segura citas-r3-<algo> -- <cmd>`. Nada de Docker, `make test` ni `tools/dev/test-aislado.sh`.
  No subas `CARGA_MAX_*`.
- Sin atribución a IA. Sin `--no-verify`, `*_OMITIR`, `SKIP_PREPUSH`, ni tocar `core.hooksPath`. Si un hook falla, corrige la causa o para y reporta.
- Prohibido: `git push`, abrir PR, `git reset --hard`, `git rebase`, `git stash`, `git merge`, `composer update/require/install`,
  editar `composer.*`, lanzar `claude-arquitecto.sh`, editar este plan o las carpetas `citas-operacion` y `citas-operacion-r2`.
- Solo se tocan los tres archivos de la Tarea 1.

## Tarea 1: el tope masivo de las citas lleva el prefijo `ferias-citas-masivas`

Archivos: `routes/ferias.php`, `tests/Feature/Ferias/Citas/AsistenciaDeCitaTest.php`, `tests/Feature/Ferias/CuposPropiosTest.php`.

**Comando focal** (el mismo, carácter por carácter, para el rojo y el verde; sale 1 si queda algún `throttle:N,M` sin prefijo o si el
conjunto de rutas con `,ferias-citas-masivas` no es exactamente aviso, lista y reenviar con `throttle:6,1,…`; sale 0 si no; falla también
si hay caché de rutas, para que siempre mire `routes/ferias.php`). `verificar.sh` lo corre con `bash -c` en la raíz del repo: las comillas
funcionan tal cual. No uses archivos auxiliares ni otra variante del comando:

Rojo:
```
bash $S/verificar.sh citas-operacion-r3 1 --rojo 'test -z "$(ls bootstrap/cache/routes-v*.php 2>/dev/null)" && PATH=/tmp/php85-citas-r2/bin:$PATH ~/bin/carga-segura citas-r3-rutas -- php -r '"'"'require "vendor/autoload.php"; $a = require "bootstrap/app.php"; $a->make(Illuminate\Contracts\Console\Kernel::class)->bootstrap(); $n = 0; $con = []; foreach (app("router")->getRoutes() as $r) { foreach ($r->gatherMiddleware() as $m) { if (! is_string($m)) { continue; } if (preg_match("/^throttle:\d+,\d+$/", $m) === 1) { echo "sin prefijo: ", $r->getName(), " ", $m, PHP_EOL; $n++; } if (str_starts_with($m, "throttle:") && str_ends_with($m, ",ferias-citas-masivas")) { $con[] = $r->getName()." ".$m; } } } sort($con); $esperado = ["ferias.citas.aviso throttle:6,1,ferias-citas-masivas", "ferias.citas.lista throttle:6,1,ferias-citas-masivas", "ferias.citas.reenviar throttle:6,1,ferias-citas-masivas"]; if ($con !== $esperado) { echo "con el prefijo masivo: [", implode("; ", $con), "]", PHP_EOL; $n++; } exit($n > 0 ? 1 : 0);'"'"''
```
Verde: exactamente el mismo comando sin `--rojo`.

**Pasos:**

1. **Tests primero** (aún sin tocar las rutas):
   - `tests/Feature/Ferias/Citas/AsistenciaDeCitaTest.php:207-208`: las dos líneas finales del caso «la asistencia pasa una sola vez…»
     quedan así (se conserva la guarda vieja y se agrega la del prefijo, con cualquier número):
     ```php
     expect($veces)->toBe(1)
         ->and($middleware)->not->toContain('throttle:6,1')
         ->and(array_values(array_filter($middleware, fn ($m) => is_string($m) && str_ends_with($m, ',ferias-citas-masivas'))))->toBe([]);
     ```
   - `tests/Feature/Ferias/Citas/AsistenciaDeCitaTest.php`: agrega al final este caso:
     ```php
     it('el tope masivo de las citas es por usuario y compartido entre aviso, reenvío y lista', function () {
         // La primera entra; el cerrojo de la feria no se suelta
         // (ReenvioDeCitas.php:70-77), así que de la 2.ª a la 6.ª llegan al
         // controlador y responden «ocupado». La 7.ª solo puede cortarla el cubo.
         $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago/reenviar')->assertStatus(202);
         for ($i = 2; $i <= 6; $i++) {
             $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago/reenviar')
                 ->assertStatus(409)->assertJsonPath('codigo', 'ocupado');
         }

         $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago/reenviar')->assertStatus(429);
         $this->withToken($this->token)->get('/api/v1/ferias/f1/citas-pago/lista?fecha=2026-12-07&formato=csv')->assertStatus(429);
         // El throttle del grupo del aviso va antes que AutorizarFormularios y el controlador: el cuerpo vacío no importa.
         $this->withToken($this->token)->postJson('/api/v1/ferias/f1/avisos', [])->assertStatus(429);
         $this->withToken($this->token)->getJson('/api/v1/ferias/f1/citas-pago')->assertOk();

         // Sanctum guarda la identidad resuelta entre peticiones del mismo test.
         app('auth')->forgetGuards();

         // Otra identidad, misma IP: llega al controlador (cubo por usuario, no por IP).
         $this->withToken(EscenarioCitas::token('uid-gestor'))->postJson('/api/v1/ferias/f1/citas-pago/reenviar')
             ->assertStatus(409)->assertJsonPath('codigo', 'ocupado');
     });
     ```
   - `tests/Feature/Ferias/CuposPropiosTest.php`: agrega al final este caso (no toques los existentes):
     ```php
     it('las tres operaciones masivas de las citas comparten su cubo propio de seis por minuto', function () {
         $conPrefijo = [];
         foreach (Route::getRoutes() as $ruta) {
             foreach ($ruta->gatherMiddleware() as $middleware) {
                 if (is_string($middleware) && str_starts_with($middleware, 'throttle:') && str_ends_with($middleware, ',ferias-citas-masivas')) {
                     $conPrefijo[] = $ruta->getName().' → '.$middleware;
                 }
             }
         }
         sort($conPrefijo);

         expect($conPrefijo)->toBe([
             'ferias.citas.aviso → throttle:6,1,ferias-citas-masivas',
             'ferias.citas.lista → throttle:6,1,ferias-citas-masivas',
             'ferias.citas.reenviar → throttle:6,1,ferias-citas-masivas',
         ]);
     });
     ```
2. **Rojo:** el comando focal con `--rojo`. Debe registrar `exit=1` **y**, entre las líneas de su salida en
   `verificacion.txt` que empiezan por `sin prefijo:` o `con el prefijo masivo:`, deben estar exactamente estas cuatro y ninguna otra,
   en cualquier orden (las demás líneas, como avisos de PHP o cabeceras de `carga-segura`, no cuentan): `sin prefijo: ferias.citas.reenviar throttle:6,1`, `sin prefijo: ferias.citas.aviso throttle:6,1`,
   `sin prefijo: ferias.citas.lista throttle:6,1` y `con el prefijo masivo: []`. Si el código es otro (255, error de `carga-segura`,
   caché de rutas) o falta alguna línea, es un rojo falso: para y reporta, sin reintentar con otra variante.
3. **Mínimo:** en `routes/ferias.php`, solo cambia las tres cadenas `'throttle:6,1'` de las líneas 582, 598 y 618 por
   `'throttle:6,1,ferias-citas-masivas'`. No toques los comentarios ni nada más.
4. **Verde:** el comando focal, idéntico, sin `--rojo`, debe salir 0.
4b. Ningún otro test ni código afirma la cadena vieja (fuera de la guarda conservada en `AsistenciaDeCitaTest.php`):
   `bash $S/verificar.sh citas-operacion-r3 1 'test -z "$(grep -rnF "throttle:6,1'"'"'" tests/ app/ routes/ | grep -v "^tests/Feature/Ferias/Citas/AsistenciaDeCitaTest.php:")" && test "$(grep -cF "throttle:6,1'"'"'" tests/Feature/Ferias/Citas/AsistenciaDeCitaTest.php)" = 1'`
   Si sale distinto de 0, para y reporta la lista; no la corrijas por tu cuenta.
5. `bash $S/verificar.sh citas-operacion-r3 1 'PATH=/tmp/php85-citas-r2/bin:$PATH ~/bin/carga-segura citas-r3-pint -- ./vendor/bin/pint --test routes/ferias.php tests/Feature/Ferias/CuposPropiosTest.php tests/Feature/Ferias/Citas/AsistenciaDeCitaTest.php'`
5b. Sintaxis de los tests (PHPStan excluye `tests/**` y Pest no corre en local):
   `bash $S/verificar.sh citas-operacion-r3 1 'for f in tests/Feature/Ferias/CuposPropiosTest.php tests/Feature/Ferias/Citas/AsistenciaDeCitaTest.php; do PATH=/tmp/php85-citas-r2/bin:$PATH ~/bin/carga-segura citas-r3-lint -- php -l "$f" || exit 1; done'`
   Si Pint sale 1: corre `PATH=/tmp/php85-citas-r2/bin:$PATH ~/bin/carga-segura citas-r3-pint -- ./vendor/bin/pint routes/ferias.php tests/Feature/Ferias/CuposPropiosTest.php tests/Feature/Ferias/Citas/AsistenciaDeCitaTest.php`,
   comprueba con `git diff` que solo cambió el formato de las líneas de esta ronda y repite el mismo `verificar.sh` del paso 5. Si Pint
   toca algo fuera de esas líneas, para y reporta. (En la Tarea final, paso 2, si Pint falla en un archivo que no es de esta ronda: para y reporta.)
6. **Commit** (el hook de pre-commit usa `php`; el envoltorio 8.5 ya trae `dom`, `xml`, `mbstring`, `zip`, `intl`, `bcmath` y `gd` por su
   `PHP_INI_SCAN_DIR`, así que basta anteponer el `PATH`):
   `PATH=/tmp/php85-citas-r2/bin:$PATH git commit --only -m "fix(ferias): el tope masivo de las citas lleva su prefijo propio y no comparte el cubo del usuario" -- routes/ferias.php tests/Feature/Ferias/CuposPropiosTest.php tests/Feature/Ferias/Citas/AsistenciaDeCitaTest.php`
   (los tres archivos ya están en seguimiento; no hace falta `git add`).

**Tests de aceptación**
- Rojo: el comando focal sale 1 en `28dc2f1`.
- Verde: el mismo comando sale 0; Pint verde en los tres archivos.
- En CI (Tarea final, coordinador): `ci-github.sh` sale 0 **y** el log del run «CI» de `$(git rev-parse HEAD)` muestra con ✓ los
  cuatro casos, buscados por prefijos de 40 caracteres o menos (Pest corta los nombres largos), y ningún ⨯ de throttle o del tope masivo.
  Comando literal (paso 3 del coordinador). Los tests modificados no se pueden ver en rojo en local (MariaDB, Diagnóstico 6); el rojo
  de «ningún throttle numérico…» es el de la CI sobre `28dc2f1` (run `48638322029`).

## Tarea final

**Locales (constructor, de a una):**

1. `bash $S/verificar.sh citas-operacion-r3 final 'PATH=/tmp/php85-citas-r2/bin:$PATH ~/bin/carga-segura citas-r3-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
   (nivel 8, sin acotar; si la carga no lo deja terminar, para y reporta).
2. `bash $S/verificar.sh citas-operacion-r3 final 'PATH=/tmp/php85-citas-r2/bin:$PATH ~/bin/carga-segura citas-r3-pint -- ./vendor/bin/pint --test'`
3. `bash $S/verificar.sh citas-operacion-r3 final 'red-team-fuzzer --base 28dc2f1 .'`
4. `bash $S/verificar.sh citas-operacion-r3 final 'mkdir -p "$HOME/.cache/citas-operacion-r3/semgrep" && SEMGREP_SETTINGS_FILE="$HOME/.cache/citas-operacion-r3/semgrep/settings.yml" SEMGREP_LOG_FILE="$HOME/.cache/citas-operacion-r3/semgrep/semgrep.log" universal-pattern-detector --base 28dc2f1 --with-semgrep .'`
   exit 2 = error de ejecución: para y reporta. exit 1 en un archivo de esta ronda: para y reporta.
5. Alcance: `bash $S/verificar.sh citas-operacion-r3 final 'git diff --check 28dc2f1 HEAD && test "$(git diff --name-only 28dc2f1 HEAD | sort | tr "\n" " ")" = "routes/ferias.php tests/Feature/Ferias/Citas/AsistenciaDeCitaTest.php tests/Feature/Ferias/CuposPropiosTest.php " && test -z "$(git status --porcelain --untracked-files=no)"'`

**Del coordinador, no del constructor:**

1. Push de la rama a la PR #147 (remoto `graneros`, SSH de la cuenta de la organización).
2. Evidencia de CI, comando literal:
   ```
   bash $S/verificar.sh citas-operacion-r3 final 'GH_TOKEN="$(gh auth token --user muni-graneros)" bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/ferias-api-graneros --sha "$(git rev-parse HEAD)" --timeout 6600'
   ```
   Debe salir 0 con estos jobs en verde: de `ci.yml`, «Pint + Pest» (Pint, PHPStan, audit, migraciones y Pest completo),
   «Reinicio de Redis y worker (despliegue)» y «Playwright E2E»; de `secretos.yml`, «Secretos (gitleaks)». «Trivy (vulnerabilidades)»
   tiene `continue-on-error: true` (`ci.yml:370`): solo informa, no cuenta como evidencia. `desplegar.yml` solo corre sobre `main`
   (`desplegar.yml:22-26`): no hay despliegue que esperar en esta PR.
3. Comprobación por nombre en el log de Pest, comando literal:
   ```
   bash $S/verificar.sh citas-operacion-r3 final 'export GH_TOKEN="$(gh auth token --user muni-graneros)"; R=Graneros-Municipalidad/ferias-api-graneros; run="$(gh run list -R "$R" --commit "$(git rev-parse HEAD)" --workflow CI --json databaseId --jq ".[0].databaseId")"; test -n "$run" || exit 1; log="$(gh run view "$run" -R "$R" --log)" || exit 1; for p in "las tres operaciones masivas de las cit" "ningún throttle numérico queda sin pref" "la asistencia pasa una sola vez por la a" "el tope masivo de las citas es por usua"; do grep -qE "✓.*$p" <<<"$log" || { echo "falta: $p"; exit 1; }; done; ! grep -qE "⨯.*(throttle|masivas|tope masivo)" <<<"$log" && ! grep -qE "Tests:.*failed" <<<"$log" && grep -qE "Tests:.*18 skipped.*passed" <<<"$log"'
   ```
4. `revisar citas-operacion-r3` con Opus; zona sensible → `confirmar` de otra casa (no Codex).

## Fuera de alcance

- **Límite aceptado de la verificación:** el rojo de los dos tests modificados (el caso nuevo de `CuposPropiosTest` y la guarda de
  `AsistenciaDeCitaTest.php:207-208`) no se observa: necesitan MariaDB (Diagnóstico 6). Lo compensan el rojo/verde del comando focal,
  que aplica el mismo filtro sobre las rutas reales, la prueba de comportamiento con 429 reales en la CI y el paso 3 del coordinador
  (0 fallos y los mismos 18 omitidos de develop). El revisor no debe marcarlo como falta.

- Cambiar el número (6/min) o separar la lista del día del cubo de los avisos: se conserva el comportamiento aprobado.
- Los 18 tests omitidos de la CI: vienen de develop.
- Todo lo de `citas-operacion-r2` (Tareas 1-3 aprobadas; su Tarea 4 quedó obsoleta con la PR #148).
- Merge de la PR #147 a `develop`: zona sensible.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. Las objeciones de fondo de las rondas 1-4 están incorporadas (prefijo compartido acotado a tres rutas,
prueba de comportamiento con 429 reales, guarda por sufijo, sintaxis, búsqueda de la cadena vieja, jobs de CI exactos, comprobación por
nombre en el log). Las dos de la ronda 5 eran ambigüedades menores (criterio de líneas del rojo y qué hacer si Pint falla) y también
quedaron resueltas arriba. Se sella con `ARQ_CRITICA_PLAN=0` según el brief de César del 10-dic. El envoltorio
`/tmp/php85-citas-r2/bin/php` existe (PHP 8.5.13, verificado por el coordinador).

PLAN_LISTO
