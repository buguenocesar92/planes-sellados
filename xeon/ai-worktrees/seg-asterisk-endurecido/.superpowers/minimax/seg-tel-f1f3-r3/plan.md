# seg-tel-f1f3-r3 — idempotencia del alta en sala garantizada por la base, y dos tests que prueban lo que dicen

Worktree `/home/cesar/ai-worktrees/seg-telefonia`, rama de telefonía, base = HEAD actual. Sin push: lo hace el arquitecto.

## Diagnóstico (Codex, segunda casa, sobre `1db77931...HEAD`)

1. **Alta — carrera de idempotencia tras 120 s.**
   - En `app/Services/Despacho/RegistroDeIncidenteEnSala.php:42-51,59-108` la garantía depende de un candado de caché de 60 s y de un marcador «en curso» de 120 s.
   - Si la primera alta sigue bloqueada después de ambos vencimientos, la segunda petición con la misma clave no encuentra nada y crea **otro** incidente.
   - Además, el marcador no tiene dueño ni CAS: dos peticiones pueden pisárselo.
   - El test i2 (`tests/Unit/Services/RegistroDeIncidenteEnSalaTest.php:110`) suelta el candado con el marcador aún vigente, así que no detecta la ventana.

   **Decisión del arquitecto:** la garantía pasa a una **restricción única en la base**.
   - Con InnoDB, el segundo INSERT con la misma clave única queda bloqueado hasta que la primera transacción hace commit o rollback, de modo que no queda ventana por vencimiento.
   - Esto elimina el candado, el marcador y la clave en caché.
   - También cierra la limitación anotada en el CHANGELOG del release 2: la clave duraba 10 min y el borrador 2 h.

2. **Cobertura — r5 no prueba la atomicidad del nonce.**
   - `tests/Feature/Telefonia/ApiFirmadaDeTelefoniaTest.php:528-540` siembra el nonce y manda una sola petición.
   - Ese test también pasaría con una implementación vulnerable `has()` → `put()`.

3. **Cobertura — p4 no ata la frecuencia diaria.**
   - `tests/Feature/Telefonia/PurgaDeLlamadas1511Test.php:95` solo mira que el día del mes sea `*`.
   - Una programación semanal también pasaría. La purga está en `routes/console.php:216` con `dailyAt('01:05')`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Se reemplaza un mecanismo (caché) por una restricción de datos. Es Substitute Algorithm, sin una estructura nueva.

## Tarea 1 — Clave de envío única en `incidentes` (migración aditiva)

1. Nueva migración `database/migrations/2026_12_01_100000_agregar_clave_de_envio_a_incidentes.php`. Agrega a `incidentes`:
   - `clave_de_envio_hash` `char(64)` nullable, con **`unique`**;
   - `huella_de_envio` `char(64)` nullable;
   - ambas después de `registrado_por_user_id`.
2. El `down()` borra el único y las dos columnas.
3. Solo agrega: `tests/Unit/MigracionesAditivasTest.php` no debe marcarla.
4. Agregar ambas columnas a `$fillable` de `App\Models\Incidente` si el modelo usa fillable, o seguir su patrón. **No** exponerlas en ningún Data, Resource ni JSON hacia el cliente. Si el modelo tiene `$hidden`, agregarlas ahí.

**Tests (en `tests/Feature/Despacho/ClaveDeEnvioDeIncidentesTest.php`):**
- **m1:** la columna `clave_de_envio_hash` existe y tiene índice único. Usar `Schema::getIndexes('incidentes')` y buscar uno `unique` cuyas columnas sean exactamente `['clave_de_envio_hash']`.
- **m2:** insertar dos incidentes con el mismo `clave_de_envio_hash` lanza `Illuminate\Database\UniqueConstraintViolationException`.
- **m3:** varios incidentes con `clave_de_envio_hash = null` conviven (nullable, sin choque).

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f1f3-r3 1 [--rojo] '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefonia tests/Feature/Despacho/ClaveDeEnvioDeIncidentesTest.php tests/Unit/MigracionesAditivasTest.php'`

Commit: `feat(despacho): incidentes guardan la clave de envío con índice único (migración aditiva)`.

## Tarea 2 — El alta en sala se apoya en la clave única, sin caché

Reescribir `RegistroDeIncidenteEnSala::registrar` así:

1. `$claveHash = hash('sha256', $autor->id.':'.$datos->clave_de_envio)` y `$huella = $this->huellaDelCuerpo($datos)`. `huellaDelCuerpo` se mantiene igual.
2. **Antes de todo**, incluida la comprobación de `LlamadaYaVinculada` en `crear`, buscar el previo:
   - `Incidente::query()->where('clave_de_envio_hash', $claveHash)->first()`;
   - si existe y `! hash_equals($previo->huella_de_envio, $huella)`, lanzar `ClaveDeEnvioReutilizada`;
   - si existe y coincide, devolverlo con `wasRecentlyCreated = false`.
3. Si no existe, llamar a `crear()`, que ahora recibe `$claveHash` y `$huella` y los graba en el `Incidente::create` dentro de la transacción.
4. Envolver `crear()` en `try`/`catch (UniqueConstraintViolationException)`. **Solo** esa excepción, y solo si el índice violado es el de `clave_de_envio_hash`: comprobar que el mensaje contenga `clave_de_envio_hash`; si no, relanzar. En ese caso:
   - releer por `clave_de_envio_hash`;
   - aplicar la misma comparación de huella;
   - devolver el ganador con `wasRecentlyCreated = false`.

   Como la transacción perdedora hizo rollback, no queda bitácora ni folio ni evento de más.
5. **Eliminar** `MINUTOS_DE_LA_CLAVE`, `SEGUNDOS_DEL_CANDADO`, `SEGUNDOS_DEL_MARCADOR`, `incidenteDeLaClave`, `reservar`, `soltar` y todo uso de `Cache` en esta clase.
   - Si `RegistroEnCurso` queda sin uso en todo el repo (búscalo con grep), borrarla junto con su manejo en el controlador y su test.
   - Si se sigue usando, dejarla.
6. Actualizar el docblock de la clase. La idempotencia queda garantizada por el índice único `incidentes.clave_de_envio_hash`: el hash es usuario + clave, así que no hay PII ni la clave en claro. Ya no depende de la caché ni de la duración del borrador.
7. **Tests en `tests/Unit/Services/RegistroDeIncidenteEnSalaTest.php`.** Reemplazar los tests del candado, del marcador y de los minutos de la clave (incluido el que lee `CADUCIDAD_DEL_BORRADOR_MS`) por estos:
   - **i1:** dos llamadas seguidas con la misma clave y el mismo cuerpo dan **un** incidente.
     - La segunda devuelve el mismo `id` con `wasRecentlyCreated === false`.
     - Hay una sola actividad `incidente_registrado_en_sala`.
     - `IncidenteCreado` se despacha una vez: `Event::fake([IncidenteCreado::class])` y `assertDispatchedTimes(1)`.
   - **i2 (la carrera de Codex, sin depender del tiempo):**
     1. Registrar un listener `Incidente::creating` de un solo uso que inserte primero, con `DB::table('incidentes')->insert` o con la factory, un incidente «ganador». Ese ganador lleva el mismo `clave_de_envio_hash` y la misma `huella_de_envio`, simulando que otra petición hizo commit en medio.
     2. Llamar a `registrar`.
     3. Esperar que devuelva el ganador (mismo `id`) con `wasRecentlyCreated === false`, que `Incidente::count()` sea 1 y que no haya actividad `incidente_registrado_en_sala` de esta llamada.
     4. Agregar `Cache::spy()` y `Cache::shouldNotHaveReceived('lock')`, más un comentario: «no hay vencimiento que esperar: la base serializa».
   - **i3:** la misma clave con **otro** cuerpo lanza `ClaveDeEnvioReutilizada` y no crea nada. Cubrir tanto el camino de la búsqueda previa como el del `catch`, este último con el listener de i2 pero con otra huella.
   - **i4:** la misma clave usada por **otro** usuario crea su propio incidente: 2 en total.
   - **i5:** un reintento con `llamada_id` ya vinculada **por este mismo alta** devuelve el incidente y **no** lanza `LlamadaYaVinculada`.
   - **i6:** dos incidentes de altas sin clave previa conviven sin choque. Este test solo vale si la clave puede faltar; si `clave_de_envio` es obligatoria en el Data, omitirlo y anotarlo en `reporte.md`.
   - **i7:** si la `UniqueConstraintViolationException` es de **otro** índice (simularla con el listener lanzando una con otro mensaje), se relanza.
8. Mantener verdes los tests de `tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php`. Si alguno asertaba el 409 de `RegistroEnCurso` o los minutos de la clave, adaptarlo al comportamiento nuevo y listarlo en el commit.
9. Si existe el test MFA exacto (Tarea 3b de r2), sigue verde sin cambios.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f1f3-r3 2 [--rojo] '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefonia tests/Unit/Services/RegistroDeIncidenteEnSalaTest.php tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php tests/Feature/Despacho'`

Commit: `fix(despacho): la idempotencia del alta en sala la garantiza el índice único, sin candado ni marcador de caché`.

## Tarea 3 — El test r5 prueba la atomicidad del nonce

En `tests/Feature/Telefonia/ApiFirmadaDeTelefoniaTest.php` reemplazar r5 por un test que **falle** con una implementación `has()` → `put()` y **pase** con `Cache::add`:

1. Simular la ventana de carrera: un store de caché de test en el que `get`/`has`/`many` respondan siempre «no existe» para las llaves `telefonia:nonce:*`, mientras `add` respeta la existencia real.
   - Implementarlo con un decorador del `ArrayStore`, registrado con `Cache::extend('carrera', …)` y configurado solo en ese test.
   - Vale cualquier forma limpia equivalente que no toque código de la app.
2. Enviar **dos** peticiones válidas con el mismo nonce y la misma firma.
3. Esperar exactamente un 200 y un 401, y `Llamada1511::count() === 1`.
4. **Comprobar que el test detecta el defecto:**
   - cambiar en el working tree `Cache::add` por `has`+`put` en `app/Http/Middleware/VerifyTelefoniaHmac.php`;
   - registrar el rojo con `verificar.sh … 3 --rojo '<mismo comando>'`;
   - **revertir** el cambio con `git checkout -- app/Http/Middleware/VerifyTelefoniaHmac.php`;
   - registrar el verde.

   El cambio temporal **no** se commitea.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f1f3-r3 3 [--rojo] '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefonia tests/Feature/Telefonia/ApiFirmadaDeTelefoniaTest.php'`

Commit: `test(telefonia): r5 prueba dos peticiones con el mismo nonce en la ventana de carrera`.

## Tarea 4 — p4 ata la frecuencia diaria

En `tests/Feature/Telefonia/PurgaDeLlamadas1511Test.php`, el test p4:

1. Asertar la expresión cron **completa** del evento de `telefonia:purgar-llamadas`: `toBe('5 1 * * *')`.
2. Conservar la comprobación de que corre antes del respaldo.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f1f3-r3 4 '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefonia tests/Feature/Telefonia/PurgaDeLlamadas1511Test.php tests/Feature/CandadosDelPlanificadorTest.php'`

Commit: `test(telefonia): p4 fija la purga diaria a las 01:05 con la expresión cron completa`.

## Tarea 5 — CHANGELOG

En la sección «Sin publicar» de `CHANGELOG.md`, agregar en «Corregido» esta línea, o seguir el formato vigente:

«El alta de incidentes en sala ya no puede duplicarse por un reintento tardío: la idempotencia la garantiza un índice único en la base, no la caché (cierra la limitación conocida del release anterior).»

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f1f3-r3 5 'grep -n "índice único en la base" CHANGELOG.md'`

Commit: `docs(changelog): la idempotencia del alta en sala pasa a la base`.

## Tarea 6 — Los tests no dependen del APP_URL del .env local (nota del arquitecto, ronda 2)

**Diagnóstico.** La Pest final dio rojo en `tests/Feature/Consola/AterrizajePorRolTest.php:212` («del mismo host sólo se conserva la ruta»): esperaba `/admin/incidentes` y recibió `/consola/sala`. Lo comprobé:

- en este worktree, `config('app.url')` vale `127.0.0.1:8731`, porque el `.env` es el del entorno local F3;
- en un worktree de develop vale `localhost`, y ahí el mismo test pasa (60 de 60).

`phpunit.xml` no fija `APP_URL`, así que los tests heredan el `.env` local.

1. En `phpunit.xml`, junto a los demás `<env … force="true"/>`, agregar `<env name="APP_URL" value="http://localhost" force="true"/>`. Si los `env` existentes no usan `force`, seguir su forma.
2. **No** tocar el `.env` del worktree, porque el entorno F3 lo usa, ni `AterrizajePorRolTest`.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f1f3-r3 6 '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefonia tests/Feature/Consola/AterrizajePorRolTest.php'`

Después, repetir **idéntica** la Pest final.

Commit: `test: phpunit fija APP_URL para que la suite no herede el .env local`.

## Verificación final

- `verificar.sh seg-tel-f1f3-r3 final '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefonia tests/Feature/Telefonia tests/Feature/Despacho tests/Feature/Consola tests/Unit tests/Feature/CandadosDelPlanificadorTest.php tests/Feature/DocumentacionAlDiaTest.php'`
- `verificar.sh seg-tel-f1f3-r3 final '~/bin/carga-segura seg-tel-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-tel-f1f3-r3 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-f1f3-r3 final 'universal-pattern-detector --with-semgrep .'`

**Reglas de ejecución:**
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**.
- **Nunca** editar `verificacion.txt` a mano.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/` al terminar.
- Número de tarea siempre entero.

Si `DocumentacionAlDiaTest` falla por la cantidad de pruebas del README:
1. Actualizar el número de `README.md`, en la línea `(N+ pruebas)`.
2. Usar el conteo que da `find tests/Feature tests/Unit -name '*.php' -print0 | xargs -0 grep -cE '^\s*(it|test)\(' | awk -F: '{s+=$2} END{print s}'`.
3. Hacerlo en un commit aparte.

## Fuera de alcance

- F5a, F5b, WebRTC, el panel y el frontend.
- El middleware HMAC, salvo el cambio temporal de la Tarea 3, que se revierte.
- Push, PR y merge.

## Crítica del plan

Responde a hallazgos de Codex con una decisión de diseño del arquitecto (unicidad en la base). Se sella con ARQ_CRITICA_PLAN=0 y la revisa Opus. Codex confirma después como segunda casa.

PLAN_LISTO
