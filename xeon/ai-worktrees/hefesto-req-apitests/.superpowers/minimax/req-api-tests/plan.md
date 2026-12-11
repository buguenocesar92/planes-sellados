# req-api-tests: tests de la API y del cierre de #197 que no prueban lo que dicen

Hefesto. Solo cambian tests: no se toca `src/` ni ningún otro archivo de la app. Construye Codex, revisa Opus y confirma Copilot. Constructor y confirmador son GPT. agy no tuvo sesión el 4-dic: la crítica es de Codex, con `ARQ_CRITICA_PLAN=0`.

## Datos de cliente: no

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

Revisión cruzada de #197 (`/home/cesar/Dev/reports/personal/hefesto-scaffold-197-hallazgos-r2-20261204.md`). Siguen presentes en la HEAD e4326739:

1. **Codex, api 3.** `tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php:70-88`: el test de deriva compara con la respuesta real solo `Requerimiento`, `RequerimientoDetalle` y `Clarificacion`. No compara `VistaPrevia`, `Comprobante` ni `ComprobanteFirmado`, aunque existen en `components.schemas` del contrato.
2. **Codex, api 4.** `tests/Generador/Modulos/Requerimientos/GatekeeperHttpTest.php:124-150`: `Http::fake(['*' => …])` acepta cualquier host y ruta. Tampoco se usa `Http::preventStrayRequests()`.
3. **Codex, api 5.** `tests/Generador/Modulos/Requerimientos/Portal/PortalTransicionesTest.php:113-132`: la vista del PDF se renderiza con `trazas: []` y verifica pocos campos.
4. **Opus, api-cierre 1.** `tests/Generador/Modulos/Requerimientos/BloqueoAprobarTest.php:78`: el test no prueba que el timeout 1205 ocurra en la lectura con `lockForUpdate()` (`RequerimientoTransiciones.php:105`). Si se quita el `->lockForUpdate()`, choca igual con el error 1205 en el insert o el update, y el test sigue en verde.
5. **Opus, api-cierre 2.** `BloqueoAprobarTest.php:17-31,46-62`: deja cosas atrás.
   - La limpieza no borra el rol `solicitante` creado y confirmado por el test.
   - El usuario y el requerimiento se crean antes del `try` (`:63`): si algo falla en medio, `limpiarBloqueo` no corre.

Ya resuelto en e4326739: el test XSRF real (`Portal/PortalCsrfTest.php`) y el plan editado (los planes ya no se versionan).

## Patrones de diseño (Refactoring Guru)

No aplica: el carril solo cambia tests. Las funciones locales de comparación recursiva (`clavesDelEsquema`, `clavesDeLaRespuesta`) son helpers de test, no un patrón.

## Tarea 1

Todo va en `tests/Generador/Modulos/Requerimientos/`.

1. **`Portal/ContratoOpenApiTest.php`.** Se agrega un `it` que obtiene respuestas reales con los helpers de `ArranquePortal` y los de `PortalTransicionesTest.php` que haga falta (copiarlos como funciones locales si son privados de ese archivo).
   - Hay dos endpoints:
     - `GET …/{codigo}/vista-previa` → esquema `VistaPrevia`, con el requerimiento preparado con al menos una clarificación (`RequerimientoClarificacion::create`, como en `:73-75`) y con todo lo que la vista previa devuelve no vacío. Así la comparación recursiva entra a los elementos (ronda 2, punto 2);
     - `GET …/{codigo}/comprobante`, con un requerimiento desplegado y una traza. Su cuerpo completo → `ComprobanteFirmado`, y la clave interna que el esquema `ComprobanteFirmado` referencia a `Comprobante` → `Comprobante` (`routes/portal.php:38-40`, `ComprobanteController.php:40-44`). `ComprobanteFirmado` no es un tercer endpoint (crítica 8).
   - La comparación es recursiva, con una función local `clavesDelEsquema(array $esquema, array $schemas): array` que resuelve `$ref` (crítica 7):
     - para cada objeto con `properties`, las claves en el orden del contrato;
     - para cada propiedad objeto, su subárbol;
     - para cada arreglo con `items`, el subárbol del primer elemento de la respuesta. Por ejemplo `trazas`.
   - Se afirma que `clavesDelEsquema(...) === clavesDeLaRespuesta(...)`, una función análoga sobre la respuesta real. Además, en cada nivel, toda clave de `required` del esquema está en la respuesta con un valor no nulo.
   - `type`, `format` y `enum` no se comparan, salvo el enum de estado que ya prueba `:83`. Queda declarado (ronda 2, punto 3).
   - Si el contrato y la respuesta difieren, NO se cambia el contrato ni `src/`: se escribe bloqueo.md con la diferencia y se PARA.
2. **`GatekeeperHttpTest.php`.**
   - En los dos `it` de `:124` y `:150`:
     - se cambia `'*'` por la URL exacta que arma el cliente: `config('requerimientos.gatekeeper.url')` más la ruta que usa `ClienteGatekeeper`, como en el test de éxito de ese archivo;
     - se llama a `Http::preventStrayRequests()` antes.
   - En el caso `302`, además de `assertSentCount(1)`, se afirma con `Http::assertSent` que la única petición fue a esa URL exacta y no a `169.254.169.254`.
3. **`Portal/PortalTransicionesTest.php:113-132`.** Se cubren dos cosas (críticas 1 y 2).
   - **El cableado del controlador:**
     - Antes del `GET` del PDF desplegado, se crea una traza real del requerimiento (`RequerimientoTraza` con repo `acme/venta-puestos`, PR 7, commit `str_repeat('a', 40)`, `estado_ci` `mergeado`, `audit_lote_id` `lote-1`).
     - Se congela el tiempo con `$this->freezeTime()` antes de las dos peticiones: el controlador firma con un `emitido_en` propio (ronda 2, punto 1).
     - Se registra `View::composer('requerimientos::comprobante-pdf', fn ($v) => $capturado = $v->getData())` (por referencia).
     - Tras el `GET` se afirma:
       - `$capturado['codigo']`, `estado`, `version`, `hash`, `aprobadoEn` y `trazas` son iguales a los campos de la respuesta JSON de `GET …/comprobante` del mismo requerimiento (`comprobante.codigo`, `estado`, `version_actual`, `hash_integridad_sha256`, `aprobado_en`, `trazas`);
       - `kid` y `firma` coinciden con los de esa respuesta.
   - **El contenido:** la vista se renderiza a mano con esa traza. Se afirma que el HTML contiene:
     - lo que la vista muestra: el código, el estado tal como lo imprime la vista, `1.0`, el hash, `k1`, `f`, `acme/venta-puestos`, `#7`, el commit y `mergeado`;
     - la marca.

     `rama` y `audit_lote_id` no se muestran en la vista (`comprobante-pdf.blade.php:45-59`), así que no se afirman. Se mantienen las negaciones actuales.
4. **`BloqueoAprobarTest.php`.** Quitar el lock de `RequerimientoTransiciones.php:105` no cambia el error 1205: `ProbanzaRequerimientoService::sellar()` toma después el mismo lock con el mismo SQL (`ProbanzaRequerimientoService.php:80,179-185`). Por eso el test distingue con el orden de las consultas (crítica 3).
   - Con `DB::listen` sobre la conexión de la app se registran las consultas que el `aprobar` ejecuta antes de la excepción.
   - Se afirma que la consulta que dio 1205 (`$error->getSql()`) contiene `for update` y `req_requerimientos`.
   - Se afirma que antes de ella no hubo ninguna consulta a otra tabla `req_*`, ni ninguna lectura de `req_requerimientos` sin `for update`. Es decir, que el lock es lo primero que hace la transición.
   - La afirmación se escribe exactamente así, para que el rojo la reconozca: `expect(['consultas_previas_al_bloqueo' => $previas])->toBe(['consultas_previas_al_bloqueo' => []]);`.
   - **Rojo:** con el `->lockForUpdate()` de `RequerimientoTransiciones.php:105` quitado temporalmente, el validador lee antes del lock de `sellar()` y el test tiene que fallar.
     - Se usa el comando de rojo de abajo, que solo da `exit=1` si falla ese test y no hubo un error de conexión (crítica 4).
     - Después se restaura con `git checkout HEAD -- <ruta>` y se comprueba `git diff --quiet HEAD -- presets/`.
     - Es el único toque a `src/` permitido, y no se commitea.
   - **Limpieza:**
     - `$u`, `$r` y `$rolNuevo` se inician antes del `try`. Todo lo que crea filas va dentro del `try`, incluso `Role::findOrCreate` (crítica 5).
     - `$rolNuevo = ! Role::query()->where('name', 'solicitante')->where('guard_name', 'web')->exists()` se calcula dentro del `try`, antes de crearlo.
     - El `finally` llama `limpiarBloqueo($r?->id, $u?->id, $rolNuevo)`. Si `$rolNuevo` es true, borra el rol con `Role::findByName('solicitante', 'web')->delete()` y llama `app(\Spatie\Permission\PermissionRegistrar::class)->forgetCachedPermissions()`.

## Verificación de la Tarea 1

`S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Cada comando se registra con `bash $S/verificar.sh req-api-tests 1 '<cmd>'` desde la raíz del worktree `~/ai-worktrees/hefesto-req-apitests`.

La base MariaDB 11 de test (`req-carreras-db`, 127.0.0.1:3306) la levanta el arquitecto en el paso 0, y la comparten en serie los carriles. El constructor no toca docker. Cada Pest lleva `DB_USERNAME=sistema DB_PASSWORD=sistema_pass`, las credenciales públicas de test de `ci.yml:38-45`.

- **Rojo** (ronda 2, puntos 4, 5 y 9). Un solo comando quita el lock, corre el test, exige que falle por `consultas_previas_al_bloqueo` y restaura SOLO ese archivo, comprobando antes que estaba limpio:

  ```
  bash $S/verificar.sh req-api-tests 1 --rojo 'F=presets/modulos/requerimientos/src/Transiciones/RequerimientoTransiciones.php; git diff --quiet HEAD -- "$F" || exit 0; sed -i "105{/->lockForUpdate()/d}" "$F"; git diff --quiet HEAD -- "$F" && exit 0; out="$(~/bin/carga-segura apitests -- env DB_USERNAME=sistema DB_PASSWORD=sistema_pass ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/BloqueoAprobarTest.php 2>&1)"; rc=$?; git checkout HEAD -- "$F"; echo "$out"; git diff --quiet HEAD -- "$F" || exit 0; if test "$rc" != 0 && printf "%s\n" "$out" | grep -q "consultas_previas_al_bloqueo"; then exit 1; fi; exit 0'
  ```

  Tiene que dar `rojo=1 exit=1`. Cualquier otra causa da exit 0, y eso no cuenta como rojo. Después: `bash $S/verificar.sh req-api-tests 1 'git diff --quiet HEAD -- presets/'` → exit 0.
- **El rol no queda** (crítica 5):

  ```
  bash $S/verificar.sh req-api-tests 1 '~/bin/carga-segura apitests -- env DB_USERNAME=sistema DB_PASSWORD=sistema_pass ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/BloqueoAprobarTest.php && n="$(php -r "\$p = new PDO(\"mysql:host=127.0.0.1;port=3306;dbname=sistema_test\", \"sistema\", \"sistema_pass\"); echo \$p->query(\"select count(*) from roles where name = \\\"solicitante\\\"\")->fetchColumn();")"; echo "roles solicitante: $n"; test "$n" = 0'
  ```

  Tiene que dar exit 0.
- **Verde, los 4 archivos:** `bash $S/verificar.sh req-api-tests 1 '~/bin/carga-segura apitests -- env DB_USERNAME=sistema DB_PASSWORD=sistema_pass ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php tests/Generador/Modulos/Requerimientos/GatekeeperHttpTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalTransicionesTest.php tests/Generador/Modulos/Requerimientos/BloqueoAprobarTest.php'` → exit 0.
- **El módulo entero:** `bash $S/verificar.sh req-api-tests 1 '~/bin/carga-segura apitests -- env DB_USERNAME=sistema DB_PASSWORD=sistema_pass ./vendor/bin/pest tests/Generador/Modulos/Requerimientos'` → exit 0. Así se comprueba que el rol ya no queda en la base para otros tests.
- **Sintaxis:** PHPStan no analiza `tests/` (`phpstan.neon:29-37`), así que se comprueba con `bash $S/verificar.sh req-api-tests 1 'for f in tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php tests/Generador/Modulos/Requerimientos/GatekeeperHttpTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalTransicionesTest.php tests/Generador/Modulos/Requerimientos/BloqueoAprobarTest.php; do php -l "$f" || exit 1; done'` → exit 0 (ronda 2, punto 8).
- **Pint:** `bash $S/verificar.sh req-api-tests 1 './vendor/bin/pint --dirty --format agent'` y después `bash $S/verificar.sh req-api-tests 1 './vendor/bin/pint --test'` → exit 0.

Commit único:

```
git -c core.fsmonitor=false commit --only -m "test(requerimientos): la deriva del contrato, el gatekeeper, el PDF y el bloqueo de fila prueban lo que dicen" -- <los 4 tests>
```

Sin atribución a IA. Va antes de la verificación de árbol limpio.

## Verificación final

Los escáneres están en `/usr/local/bin` (`red-team-fuzzer`, `universal-pattern-detector`), en el PATH estándar del Xeon. El sandbox de solo lectura del crítico no los ve, pero el constructor corre sin sandbox (crítica 6).


- `bash $S/verificar.sh req-api-tests final 'red-team-fuzzer --base e4326739 .'`
- `bash $S/verificar.sh req-api-tests final 'universal-pattern-detector --with-semgrep --base e4326739 .'`
- `bash $S/verificar.sh req-api-tests final 'test -z "$(git status --short --untracked-files=all)" && test -z "$(git diff --name-only e4326739 HEAD | grep -vE "^tests/Generador/Modulos/Requerimientos/(Portal/ContratoOpenApiTest|GatekeeperHttpTest|Portal/PortalTransicionesTest|BloqueoAprobarTest)\.php$")"'`

## Prohibido

- docker, push, PR, red, `--no-verify` o `core.hooksPath`;
- editar `.env`, `.githooks`, workflows, `composer.*`, el contrato OpenAPI o `src/` (salvo el toque temporal del rojo, que se restaura);
- subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO;
- editar o borrar verificacion.txt.

Si un resultado difiere del plan, no cambies lo esperado: escribe `bloqueo.md` con la salida y PARA.

## Fuera de alcance

- El código de la app: si un test nuevo revela un defecto real, se escribe bloqueo.md y se abre otro carril.
- Las carreras de GitHub (carril req-github-carreras).
- Los scripts de humo.

## Crítica previa al sellado

agy sin sesión, 4-dic. Critica Codex: `critica-codex-20261204T070325.md`, «CRITICA: OBJECIONES», 8 puntos. Se incorporaron todos.

Ronda 2 (`critica-codex-20261204T070957.md`, «CRITICA: OBJECIONES», 9 puntos):
- Incorporados 1, 2, 4, 5, 7, 8 y 9.
- El 3 (type, format y enum) queda declarado; se agrega la comprobación de `required`.
- El 6 lo explica el sandbox del crítico.

Se sella tras la ronda 2.

## Solo arquitecto

- **Paso 0:**
  - `composer install`, con COMPOSER_AUTH desde `gh auth token -u buguenocesar92`, sin imprimirlo;
  - la base `req-carreras-db` arriba, con la base de portabilidad creada.
  - Este carril se construye cuando terminen los tests de req-github-carreras, para no compartir `sistema_test` en paralelo.
- **Revisión:** Opus. **Confirmación:** Copilot.

PLAN_LISTO
