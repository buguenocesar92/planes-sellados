# Plan: req-portal-defectos (C0 del informe de brecha + cifrado de respuestas, Ley 21.719)

Objetivo: corregir seis defectos del portal de requerimientos frente a su propia spec y cerrar la fuga entre clientes de la lista blanca (por tenant)
(`~/ai-worktrees/hefesto-req-spec/docs/superpowers/specs/2026-11-26-modulo-requerimientos-design.md`), sin crear
pantallas nuevas. Fuente: `~/Dev/reports/personal/hefesto-scaffold-req-brecha-competencia.md` §3 (C0) y §4 (Ley 21.719).

Repo: `/home/cesar/ai-worktrees/hefesto-req-portal`, rama `feature/req-portal`. Abreviaturas:
`M = presets/modulos/requerimientos`, `P = M/portal`, `T = tests/Generador/Modulos/Requerimientos`.

Nota de stack: el portal sigue siendo **Astro 6 + islas React + TS** (`P/src/pages/*.astro` con `client:load`). La
migración a Inertia es el carril R6b (`spec`, anexo 29-nov) y **no** se hace aquí. Se corrigen los componentes React
existentes respetando la skill `inertia-react-design` en lo que aplica a componentes (foco, `role="status"`,
errores en texto, sin color como único portador, teclado). Ninguna pantalla nueva.

**Estado al 10-dic (revisión 7):** el código de las Tareas 1 a 7 está hecho y la revisión lo da por cumplido. Lo
único pendiente es **evidencia**: la Tarea 8 (nueva) re-registra con `verificar.sh` tres comandos que ya están en el
plan. **No se escribe código nuevo** salvo que uno de esos comandos falle.

## Diagnóstico

Confirmados en HEAD `5ac3e522`:

1. **Listado sin paginar.** La API pagina de a 20 (`M/src/Http/Portal/RequerimientosController.php:33`,
   `->paginate(20)`) y el contrato declara `page`, `links` y `meta` (`M/resources/openapi/requerimientos-v1.json`,
   `paths./requerimientos.get`). El cliente descarta todo salvo `data` (`P/src/lib/api.ts:160-163`) y
   `P/src/components/MisRequerimientos.tsx:59-78,107-143` pinta solo esa página, sin controles. Quien tenga más de
   20 requerimientos no ve el resto. El esquema `meta` del contrato no declara `last_page`.
2. **«Sistema» es texto libre.** `P/src/components/pasos/PasoDescribir.tsx:123-144` es un `<input type="text">` con la
   ayuda «En minúsculas, con guiones, p. ej. `obras-municipales`» (línea 139). El servidor valida solo con una regex
   (`RequerimientosController.php:42`: `'regex:/^[a-z0-9][a-z0-9-]{0,62}$/'`). La spec dice «`sistema_destino`
   (slug de la lista blanca o `nuevo_modulo`)» (`spec:49`). Además esa regex **rechaza `nuevo_modulo`** (no admite
   `_`), y admite cualquier slug que no esté en la lista blanca (`M/src/GitHub/ReposPermitidos.php:18-40`, que es la
   única fuente de destinos, indexada por `sistema_destino`; acepta `[a-z0-9][a-z0-9_-]{0,63}`).
3. **«Copiar huella» sin aviso.** `P/src/components/pasos/PasoAprobar.tsx:137-141`: llama a
   `navigator.clipboard.writeText(...)` y traga el error con `.catch(() => undefined)`; si no hay API de
   portapapeles no hace nada. No hay mensaje visible ni `role="status"` (WCAG 4.1.3).
4. **Redacción municipal.** `P/src/components/pasos/PasoDescribir.tsx:93`: «No incluyas RUT, nombres ni datos de
   vecinos». El ejemplo `obras-municipales` (línea 139) también lo es; desaparece con el selector (punto 2).
5. **`/login` fijo.** `P/src/components/Asistente.tsx:149`: `<a href="/login">`. Es la única aparición en
   `P/src`. El anexo de la spec (`spec:118,122`) separa guard de cliente y de staff: la ruta de ingreso del cliente
   no es la del staff y no puede quedar fija en un componente.
6. **Respuestas de clarificación en claro.** `M/src/Models/RequerimientoClarificacion.php:40-49` no castea
   `respuesta`; `M/src/Http/Portal/AnalisisController.php:90-100` guarda texto libre de hasta 500 caracteres
   (`required|string|max:500`: nunca escribe `''`). La columna ya es `text`
   (`M/database/migrations/0004_create_req_clarificaciones_table.php:21`), así que cabe el texto cifrado sin migración
   de esquema. **Cast elegido (decisión del arquitecto, 1-dic): `Hefesto\Shared\Privacidad\CifradoCast`**, verificado
   en `vendor/hefesto/laravel-shared/src/Privacidad/CifradoCast.php:34` (`final class CifradoCast implements
   CastsAttributes`). API leída: `set()` cifra todo lo no nulo con `Model::currentEncrypter()->encrypt($v, false)`
   (líneas 67-87; equivale a `Crypt::encryptString`, así que `Crypt::decryptString` lo lee); `get()` devuelve `null`
   si es nulo y si no `descifrar()` (46-62); `descifrar()` (95-106) devuelve en claro un valor que **no** tiene forma
   de payload (texto heredado) y lanza `DecryptException` si la tiene y el MAC no valida (APP_KEY cambiada o fila
   manipulada); `estaCifrado()` (115-134) reconoce el payload (base64 de un JSON con `iv`, `value`, `mac`). Se
   prefiere a `EncryptedSeguro` porque es el cast de privacidad del paquete compartido, nunca lee un cifrado inválido
   como texto y trae `estaCifrado()`, que hace idempotente el comando de la Tarea 2. Las consultas de pendientes
   `whereNull('respuesta')->orWhere('respuesta', '')` (`RequerimientosController.php:30`,
   `M/src/Transiciones/RequerimientoTransiciones.php:44`) siguen correctas: la API nunca escribe `''` y el comando no
   toca `''` ni `null`. La huella del snapshot usa el valor descifrado
   (`M/src/Probanza/ProbanzaRequerimientoService.php:49`), así que no cambia.
7. **Filas viejas en claro y despliegue.** Evidencia de que el módulo **no** llegó a desplegarse (1-dic, tras
   `git fetch origin`): `git ls-tree -d origin/main presets/modulos/requerimientos` y lo mismo contra
   `origin/develop` no devuelven nada; el commit que crea `req_clarificaciones` (`7d1bf709`, 26-nov) no está en
   ningún tag y solo lo contienen ramas `origin/feature/req-*` y `origin/feature/fabrica-f2-req-exportar`; ningún
   repo de `~/Dev/personal` ni `~/Dev/muni` fuera del scaffold contiene `req_clarificaciones` (grep sin `vendor/`).
   Aun así se entrega un comando idempotente (Tarea 2) para las bases de desarrollo y por si el módulo se instala
   antes de este cambio. El comando del paquete (`vendor/hefesto/laravel-shared/src/Privacidad/Console/
   CifrarTextoLibreCommand.php`) no sirve: sus modelos están fijos en la línea 34. Se sigue su patrón (DB::table,
   `chunkById`, `estaCifrado`), porque desde la CLI no hay tenant y el `TenantScope`
   (`M/src/Tenancy/TenantScope.php:24-30`) y el scope de `RequerimientoClarificacion` (`whereHas('requerimiento')`,
   línea 53) devolverían cero filas.
8. **BLOQUEANTE, fuga entre clientes en la lista blanca.** `ReposPermitidos::desdeConfig()`
   (`M/src/GitHub/ReposPermitidos.php:18-40`) es global: `requerimientos.github.repos`
   (`M/config/requerimientos.php:15`) es `sistema=owner/repo`, sin tenant. Si `/sistemas` y `Rule::in` salieran de
   esa lista, el cliente A vería los sistemas del cliente B y podría crear un requerimiento con un `sistema_destino`
   de B, y el puente abriría la rama en el repo de B (`GitHubBridgeService.php:32`,
   `ReposPermitidos::desdeConfig()->para($r->sistema_destino)`). El tenant del portal es el del usuario autenticado
   (`M/src/Tenancy/TenantDesdeUsuario.php:14-23`, columna `tenant_id`), resuelto por `ResolutorDeTenant`; el listado
   ya filtra por él vía `TenantScope` y por `solicitante_id` (`RequerimientosController.php:28-29`). El puente corre
   en un job sin sesión (`M/src/GitHub/AbrirRamaAlAprobar.php:27`), así que debe usar `$r->tenant_id`, nunca la
   sesión. `contiene()` (líneas 50-59) lo usan el webhook firmado (`M/src/Http/WebhookGitHubController.php:57`) y el
   sincronizador (`M/src/GitHub/SincronizadorDeTrazas.php:55`), que no tienen tenant: resuelven la traza por
   repo+rama creada solo por el puente y ya rechazan ramas compartidas entre tenants (`SincronizadorDeTrazas.php:63-71`).
   `contiene()` sigue buscando en todos los tenants; no es una entrada de cliente.
9. **`nuevo_modulo` en la config.** Hoy `desdeConfig` acepta `nuevo_modulo=owner/repo`
   (`tests/Generador/Modulos/Requerimientos/GitHubClienteTest.php:21-26` lo fija apuntando a `hefesto-scaffold`), con
   lo que un `nuevo_modulo` de cualquier cliente abriría rama en ese repo. Decisión: es una clave reservada del
   formulario, nunca un destino de la lista blanca.
10. **Entorno de pruebas sin docker (regla de César, 2-dic).** En el Xeon no se usa docker ni se corren suites
   completas: Pest corre en SQLite en memoria, solo con los archivos de cada tarea, y la suite completa la corre el
   CI del PR (`.github/workflows/ci.yml:189`, `./vendor/bin/pest` sobre MariaDB 11). Leído para confirmarlo:
   - Las migraciones del módulo (`M/database/migrations/0001`–`0006`) solo usan `id`, `string`, `text`, `longText`,
     `json`, `char`, `boolean`, `timestamp`, `foreignId()->constrained()`, `index` y `unique`: portables a SQLite.
     `json` es texto en SQLite y los casts (`array`, `JSON_PRESERVE_ZERO_FRACTION`) leen y escriben igual.
   - `CifradoCast` (`vendor/hefesto/laravel-shared/src/Privacidad/CifradoCast.php`) solo usa el Encrypter: no
     depende del motor. `lockForUpdate()` (`GeneradorDeCodigo.php:63`, `AnalisisController.php:80`,
     `ProbanzaRequerimientoService.php:184`, `RequerimientoTransiciones.php:105`) la gramática de SQLite la omite;
     `UniqueConstraintViolationException` (`GeneradorDeCodigo.php:34`) Laravel la mapea también en SQLite;
     `TenantScope.php:26` usa `whereRaw('1 = 0')`, portable. El listado ordena por `id` (`RequerimientosController.php:33`):
     el orden de `PortalPaginacionTest` es determinista en ambos motores.
   - **Lo que no anda en SQLite es el arnés:** `T/Arranque.php:42-48` migra `database/migrations` entero, y
     `database/migrations/2026_08_18_120000_create_personas_table.php:86-88` crea una columna generada con
     `REGEXP_REPLACE`, que SQLite no tiene (comprobado con PDO SQLite 3.46.1: `no such function: REGEXP_REPLACE`).
     Los tests del módulo solo necesitan `users` (con `LogsActivity` de `app/Models/User.php:23`), las tablas de
     `spatie/permission` y `activity_log`. Es el mismo arreglo que ya usa `tests/Generador/Modulos/Comun/Arranque.php`
     (`rutasDeMigracion()`, rama `feature/cotizaciones-dominio`). Además el worktree no tiene `.env` (y no se crea):
     sin `APP_KEY`, `CifradoCast` y `EncryptCookies` del grupo `web` fallan. El ajuste del arnés va en la Tarea 1.
   - **Solo el CI los verifica (dependen de verdad de MariaDB o de la suite completa):**
     `T/BloqueoAprobarTest.php` (segunda conexión `bloqueo_b` y `innodb_lock_wait_timeout`, líneas 34-91) y
     `T/MigracionesDelModuloTest.php` (portabilidad contra MariaDB y PostgreSQL por `PORTABILIDAD_*`). Ninguno está
     en los comandos de las tareas; los cubre `./vendor/bin/pest` del CI.
   - **El portal no tiene CI hoy:** ningún workflow de `.github/workflows/` instala, prueba ni construye
     `presets/modulos/requerimientos/portal` (grep de `requerimientos/portal` sin resultados; `ci.yml:362-366` construye
     solo el frontend raíz). `npm run build` sale de los comandos locales por la regla del 2-dic; lo que valida el
     build (`loginDeBuild` y el cableado del layout) queda cubierto por `P/tests/sesion.test.tsx` en local. Agregar
     un job del portal al CI queda fuera de alcance y se informa a César.
11. **Evidencia desfasada (revisiones 6 y 7, 10-dic).** Leído `.superpowers/minimax/req-portal-defectos/verificacion.txt`
   (3884 líneas):
   - El commit `08b6a667` cambió el patrón de `sistema_destino` en `M/resources/openapi/requerimientos-v1.json` y
     agregó el caso `T/Portal/ContratoOpenApiTest.php:103-111`. Las corridas de Pest de las Tareas 4 y 6 que incluyen
     `ContratoOpenApiTest.php` son anteriores a ese commit.
   - `verificacion.txt:3399-3434` («## item 1 verde» y lo que sigue) es salida pegada a mano, **sin** las marcas
     `### VERIFICAR inicio` / `### VERIFICAR fin … exit=N`. La revisión no la acepta como evidencia y no puede
     borrarse (el archivo es de solo anexar): se deja ahí y se agregan bloques nuevos debajo.
   - Después de 3434 solo hay corridas de la Tarea 2, `npm run api:check` de la Tarea 4 (3563-3605) y los escáneres
     finales (3627-3884). **Ninguna** corrida nueva de los dos comandos Pest de las Tareas 4 y 6.
   - El commit `6ae2dafe` y los merges de develop `264e7583` y `fb7f545b` tocaron `T/AnonimizacionGitHubTest.php`,
     que está en el comando verde de la Tarea 3; el último verde de la Tarea 3 es anterior.
   - Causa de que el constructor fallara dos veces: el código ya estaba bien, así que no vio una tarea pendiente y
     no corrió nada. Por eso la Tarea 8 dice explícitamente que **su único entregable son tres bloques nuevos de
     `verificar.sh` en `verificacion.txt`**.

Descartado: nada de la lista pedida quedó sin confirmar.

### Decisión: estructura de la lista blanca por tenant

Formato de `REQUERIMIENTOS_GITHUB_REPOS`: `tenant:sistema=owner/repo,tenant:sistema2=owner/repo2,tenant-b:sistema=owner/repo3`.
Por qué así y no un arreglo anidado en `config/requerimientos.php`: la lista vive en `.env` (una sola variable,
documentada en `M/README.md:59`), el parser actual ya es de cadena y rechaza a propósito un arreglo
(`GitHubClienteTest.php:37-38`), y `:` no cabe en ninguno de los dos slugs, así que separa sin ambigüedad. Reglas:
- tenant: `/^[A-Za-z0-9][A-Za-z0-9._-]{0,63}\z/` (admite UUID/ULID; no admite `:`, `=`, `,` ni espacios);
  sistema: la regex de hoy `/^[a-z0-9][a-z0-9_-]{0,63}\z/`; repo: `RepoGitHub::desde()` sin cambios.
- Se parte en el **primer** `:`; una entrada sin `:` (formato viejo), con tenant o sistema inválido, con repo
  inválido, con sistema `nuevo_modulo` o repetida para el mismo tenant (gana la primera) se descarta: falla cerrado.
- Estructura interna: `array<string, array<string, RepoGitHub>>` (tenant ⇒ sistema ⇒ repo), en el orden de la config.
- Un despliegue con el formato viejo queda con la lista vacía (puente apagado, solo `nuevo_modulo` en el
  formulario) hasta reescribir la variable; va en `M/README.md`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son arreglos de causa puntuales (un cast con su comando de datos,
  una lista blanca indexada además por tenant, una regla de validación con su endpoint de lectura, un estado de UI,
  un texto, una URL leída de un meta y un paginador); ninguno repite una estructura en tres o más lugares ni tiene un
  acoplamiento probado que un patrón resuelva. `ReposPermitidos` sigue siendo el único punto que resuelve destinos.
  La Tarea 8 no toca código. Los hallazgos BAJO de `universal-pattern-detector` (Command/Strategy/Builder) se anotan
  y no se siguen.

## Preparación (antes de la Tarea 1, sin entrada en verificacion.txt)

- `vendor/` ya está en el worktree (copiado de un worktree con el mismo `composer.lock`, md5 `efd92c0e…`). Si
  faltara, `composer install` en el worktree; nunca copiar `vendor/` de otra rama.
- `P/node_modules` ya existe; **solo si falta**, `cd presets/modulos/requerimientos/portal && npm ci`.
- **Sin docker: el constructor no usa docker.** Nada de contenedores, imágenes ni bases desechables.
- **Sin suites completas en local (regla del 2-dic).** Pest corre siempre en SQLite en memoria y solo con los
  archivos de la tarea, con el prefijo completo en cada comando (abreviado `PEST` aquí, nunca en un comando):
  `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest <archivos>`. Vitest, solo con archivos
  puntuales (`npx vitest run <archivos>`). Nunca `./vendor/bin/pest` sin archivos, ni una carpeta de tests, ni
  `npx vitest run` sin archivos, ni `npm run build`: la suite completa, PHPStan completo y el build los corre el CI
  del PR en GitHub Actions.
- No se crea `.env` ni se escribe una `APP_KEY` en ningún comando: el arnés de la Tarea 1 fija una clave de prueba
  aleatoria solo si falta.
- Todo corre ya dentro de `carga-segura` (lo lanza el script del constructor): no anidar otro `carga-segura`.
- `S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"`.

## Tarea 1: cifrar `respuesta` de las clarificaciones con `CifradoCast` (Ley 21.719)

**Estado: cumplida (revisiones 6 y 7). No rehacer.**

Archivos: `M/src/Models/RequerimientoClarificacion.php` (agregar `'respuesta' => CifradoCast::class` en `casts()` y
el `use Hefesto\Shared\Privacidad\CifradoCast;`). No cambiar la migración ni las consultas de pendientes. No usar
`EncryptedSeguro` en este modelo.

Arnés de pruebas en SQLite (Diagnóstico 10; es código de test, no de producción). Archivo `T/Arranque.php`:
- Método nuevo `private static function rutasDeMigracion(): array` (`@return list<string>`): si
  `DB::connection()->getDriverName() === 'sqlite'` devuelve
  `['database/migrations/0001_01_01_000000_create_users_table.php', 'database/migrations/2026_06_01_164859_create_permission_tables.php', 'database/migrations/2026_06_02_124830_create_activity_log_table.php', self::RUTA_MIGRACIONES]`;
  si no, `['database/migrations', self::RUTA_MIGRACIONES]` (lo de hoy: en el CI con MariaDB no cambia nada).
  `migrate:fresh` usa `'--path' => self::rutasDeMigracion()`.
- En `preparar()`, antes de migrar: si `(string) config('app.key') === ''`, fija
  `config()->set('app.key', 'base64:'.base64_encode(random_bytes(32)))`, `app()->forgetInstance('encrypter')` y
  `Crypt::clearResolvedInstance('encrypter')` (con su `use Illuminate\Support\Facades\Crypt;`). Si ya hay clave (CI),
  no la toca. Nunca imprime ni registra la clave.
- No se toca `phpunit.xml`, `.env` ni ningún otro arnés. Orden: primero el arnés, después el rojo del cast (así el
  rojo falla por el cast y no por el arnés).

Test nuevo, completo, `T/Portal/ClarificacionCifradaTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Models\RequerimientoClarificacion;
use Hefesto\Modulos\Requerimientos\Probanza\ProbanzaRequerimientoService;
use Hefesto\Shared\Privacidad\CifradoCast;
use Illuminate\Contracts\Encryption\DecryptException;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Requerimientos\Portal\ArranquePortal;

beforeEach(fn () => ArranquePortal::preparar($this));

it('la respuesta de una clarificación se guarda cifrada y se lee en claro', function () {
    $u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($u);
    $this->actingAs($u)->postJson(ArranquePortal::URL.'/'.$r->codigo.'/analizar')->assertOk();
    $texto = $r->clarificaciones()->get()->first(fn (RequerimientoClarificacion $c) => $c->tipo->value === 'texto');
    expect($texto)->not->toBeNull();
    $respuesta = 'Solo la jefatura de María González, RUT 12.345.678-5';

    $this->actingAs($u)->putJson(ArranquePortal::URL.'/'.$r->codigo.'/clarificaciones/'.$texto->id, ['respuesta' => $respuesta])
        ->assertOk()->assertJsonPath('data.respuesta', $respuesta);

    $cruda = (string) DB::table('req_clarificaciones')->where('id', $texto->id)->value('respuesta');
    expect($cruda)->not->toBe($respuesta)
        ->and($cruda)->not->toContain('María')
        ->and($cruda)->not->toContain('12.345.678')
        ->and(CifradoCast::estaCifrado($cruda))->toBeTrue()
        ->and(Crypt::decryptString($cruda))->toBe($respuesta)
        ->and($texto->fresh()->respuesta)->toBe($respuesta);

    $vista = $this->actingAs($u)->getJson(ArranquePortal::URL.'/'.$r->codigo.'/vista-previa')->assertOk();
    $probanza = app(ProbanzaRequerimientoService::class);
    expect($vista->json('data.huella'))->toBe(ProbanzaRequerimientoService::huella($probanza->snapshot($r->fresh())))
        ->and(collect($vista->json('data.clarificaciones'))->pluck('respuesta')->all())->toContain($respuesta);
});

it('un cifrado que no valida lanza un error visible; un texto heredado se lee y una nula cuenta como pendiente', function () {
    $u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($u);
    $c = RequerimientoClarificacion::query()->create([
        'requerimiento_id' => $r->id, 'eje_tecnico' => 'rbac', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones_json' => [], 'bloqueante' => true,
    ]);

    // Forma de payload del Encrypter con un MAC que no valida (APP_KEY cambiada o fila manipulada).
    $malo = base64_encode((string) json_encode(['iv' => base64_encode(str_repeat('a', 16)), 'value' => 'xx', 'mac' => str_repeat('0', 64), 'tag' => '']));
    DB::table('req_clarificaciones')->where('id', $c->id)->update(['respuesta' => $malo]);
    expect(fn () => $c->fresh()->respuesta)->toThrow(DecryptException::class);

    DB::table('req_clarificaciones')->where('id', $c->id)->update(['respuesta' => 'texto heredado']);
    expect($c->fresh()->respuesta)->toBe('texto heredado');

    DB::table('req_clarificaciones')->where('id', $c->id)->update(['respuesta' => null]);
    $this->actingAs($u)->getJson(ArranquePortal::URL)->assertOk()->assertJsonPath('data.0.clarificaciones_pendientes', 1);
});
```

Verificación:
- Rojo (antes del cast): `bash $S/verificar.sh req-portal-defectos 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php'`
- Verde: `bash $S/verificar.sh req-portal-defectos 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php'` → 0 fallos.

Criterios: la columna guarda el payload de `Crypt::encryptString`, distinto del texto; API, vista previa y huella
devuelven el texto en claro; un cifrado inválido truena con `DecryptException` en vez de leerse como texto; el
conteo de pendientes no cambia.

## Tarea 2: comando idempotente `requerimientos:cifrar-respuestas`

**Estado: cumplida (revisiones 6 y 7). No rehacer.**

Depende de la Tarea 1. Archivos: `M/src/Consola/CifrarRespuestas.php` (nuevo, `final`, extiende
`Illuminate\Console\Command`), registro en `M/src/RequerimientosServiceProvider.php:70` (sumarlo al arreglo de
`$this->commands([...])` con su `use`), sección nueva en `M/README.md` junto a los demás comandos.

Contrato exacto:
- Firma: `requerimientos:cifrar-respuestas {--dry-run : Cuenta sin escribir} {--revertir : Descifra lo cifrado, para poder quitar el cast}`.
- Trabaja **solo** con `DB::table('req_clarificaciones')`, columnas `id` y `respuesta`, `orderBy('id')` y
  `chunkById(500, …)`; nunca con el modelo (desde la CLI no hay tenant y el scope devolvería cero filas). No es
  programado (no va al `Schedule`).
- Sin `--revertir`: para cada fila con `respuesta` no nula, distinta de `''` y con
  `! CifradoCast::estaCifrado($valor)`, escribe `CifradoCast::cifrar($valor)`. Lo ya cifrado, `null` y `''` no se
  tocan (idempotente: una segunda corrida deja la columna igual byte a byte). Salida:
  `req_clarificaciones: N respuesta(s) en claro cifradas.` o, con `--dry-run`,
  `req_clarificaciones: N respuesta(s) en claro (simulación, sin cambios).`
- Con `--revertir`: recorre por bloques (`chunkById(500, …)`) **dentro de un solo `DB::transaction`**; por cada fila
  con `CifradoCast::estaCifrado($valor)` llama a `CifradoCast::descifrar()` y, si descifra, la actualiza (salvo con
  `--dry-run`). Si una lanza `DecryptException`, guarda solo su `id` (nunca el valor) y sigue. Al terminar el
  recorrido, si hubo algún id fallido, fuerza el rollback (lanzando una excepción propia dentro del closure y
  capturándola fuera), imprime por cada id
  `No se pudo descifrar la respuesta id <id>: la APP_KEY no corresponde o la fila fue alterada.`, después
  `No se escribió ninguna fila.` y sale `1`. Nunca carga la tabla entera en memoria.
  Salida: `req_clarificaciones: N respuesta(s) cifradas descifradas.` o, con `--dry-run`,
  `req_clarificaciones: N respuesta(s) cifradas (simulación, sin cambios).` (con `--dry-run` también valida y
  sale `1` si alguna no descifra).
- Nunca imprime ni registra en log el contenido de `respuesta` (ni en claro ni cifrado). Sale `0` si no hubo error.
- `M/README.md`: cuándo correrlo (tras desplegar el cast, primero con `--dry-run`), que para volver atrás se corre
  `--revertir` **antes** de quitar el cast, y que la APP_KEY pasa a ser parte de la evidencia (rotarla sin recifrar
  deja ilegibles las respuestas).

Test nuevo, completo, `T/Portal/CifrarRespuestasTest.php` (el archivo del repo tiene además dos casos de fallo de
UPDATE con `DB::beforeExecuting`, agregados en la ronda 5 y aceptados; se conservan):

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Models\RequerimientoClarificacion;
use Hefesto\Shared\Privacidad\CifradoCast;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Requerimientos\Portal\ArranquePortal;

const EN_CLARO = 'Juana Pérez, RUT 12.345.678-5';

beforeEach(function () {
    ArranquePortal::preparar($this);
    $r = ArranquePortal::requerimientoDe(ArranquePortal::solicitante());
    $crear = fn (): int => RequerimientoClarificacion::query()->create([
        'requerimiento_id' => $r->id, 'eje_tecnico' => 'rbac', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones_json' => [], 'bloqueante' => true,
    ])->id;
    $this->ids = ['claro' => $crear(), 'cifrada' => $crear(), 'nula' => $crear(), 'vacia' => $crear()];
    DB::table('req_clarificaciones')->where('id', $this->ids['claro'])->update(['respuesta' => EN_CLARO]);
    DB::table('req_clarificaciones')->where('id', $this->ids['cifrada'])->update(['respuesta' => Crypt::encryptString('ya cifrada')]);
    DB::table('req_clarificaciones')->where('id', $this->ids['nula'])->update(['respuesta' => null]);
    DB::table('req_clarificaciones')->where('id', $this->ids['vacia'])->update(['respuesta' => '']);
    $this->cruda = fn (string $k): ?string => DB::table('req_clarificaciones')->where('id', $this->ids[$k])->value('respuesta');
    $this->todas = fn (): array => DB::table('req_clarificaciones')->orderBy('id')->pluck('respuesta', 'id')->all();
    $this->cifradaCruda = (string) ($this->cruda)('cifrada');
    // Como en producción: la CLI no tiene tenant. Un comando que use el modelo no vería ninguna fila.
    $this->tenant = null;
});

it('--dry-run cuenta las respuestas en claro, no escribe nada y no muestra su contenido', function () {
    $antes = ($this->todas)();

    $this->artisan('requerimientos:cifrar-respuestas', ['--dry-run' => true])
        ->expectsOutputToContain('req_clarificaciones: 1 respuesta(s) en claro (simulación, sin cambios).')
        ->doesntExpectOutputToContain('Juana')
        ->doesntExpectOutputToContain('12.345.678')
        ->doesntExpectOutputToContain('ya cifrada')
        ->doesntExpectOutputToContain($this->cifradaCruda)
        ->assertExitCode(0);

    expect(($this->todas)())->toBe($antes);
});

it('cifra solo lo que está en claro y una segunda corrida no cambia nada', function () {
    $cifradaAntes = ($this->cruda)('cifrada');

    $this->artisan('requerimientos:cifrar-respuestas')
        ->expectsOutputToContain('req_clarificaciones: 1 respuesta(s) en claro cifradas.')
        ->doesntExpectOutputToContain('Juana')
        ->doesntExpectOutputToContain('12.345.678')
        ->doesntExpectOutputToContain('ya cifrada')
        ->doesntExpectOutputToContain($this->cifradaCruda)
        ->assertExitCode(0);

    $claro = (string) ($this->cruda)('claro');
    expect($claro)->not->toBe(EN_CLARO)
        ->and(CifradoCast::estaCifrado($claro))->toBeTrue()
        ->and(Crypt::decryptString($claro))->toBe(EN_CLARO)
        ->and(($this->cruda)('cifrada'))->toBe($cifradaAntes)
        ->and(($this->cruda)('nula'))->toBeNull()
        ->and(($this->cruda)('vacia'))->toBe('');

    $despues = ($this->todas)();
    $this->artisan('requerimientos:cifrar-respuestas')
        ->expectsOutputToContain('req_clarificaciones: 0 respuesta(s) en claro cifradas.')
        ->assertExitCode(0);
    expect(($this->todas)())->toBe($despues);
});

it('--revertir descifra todo lo cifrado para poder quitar el cast', function () {
    $this->artisan('requerimientos:cifrar-respuestas')->assertExitCode(0);

    $this->artisan('requerimientos:cifrar-respuestas', ['--revertir' => true, '--dry-run' => true])
        ->expectsOutputToContain('req_clarificaciones: 2 respuesta(s) cifradas (simulación, sin cambios).')
        ->assertExitCode(0);
    expect(CifradoCast::estaCifrado((string) ($this->cruda)('claro')))->toBeTrue();

    $this->artisan('requerimientos:cifrar-respuestas', ['--revertir' => true])
        ->expectsOutputToContain('req_clarificaciones: 2 respuesta(s) cifradas descifradas.')
        ->doesntExpectOutputToContain('Juana')
        ->doesntExpectOutputToContain('12.345.678')
        ->doesntExpectOutputToContain('ya cifrada')
        ->doesntExpectOutputToContain($this->cifradaCruda)
        ->assertExitCode(0);
    expect(($this->cruda)('claro'))->toBe(EN_CLARO)
        ->and(($this->cruda)('cifrada'))->toBe('ya cifrada')
        ->and(($this->cruda)('nula'))->toBeNull()
        ->and(($this->cruda)('vacia'))->toBe('');
});

it('si un cifrado no valida, --revertir sale 1, nombra el id y no escribe ninguna fila', function () {
    $malo = base64_encode((string) json_encode(['iv' => base64_encode(str_repeat('a', 16)), 'value' => 'xx', 'mac' => str_repeat('0', 64), 'tag' => '']));
    DB::table('req_clarificaciones')->where('id', $this->ids['claro'])->update(['respuesta' => $malo]);
    $antes = ($this->todas)();

    $this->artisan('requerimientos:cifrar-respuestas', ['--revertir' => true])
        ->expectsOutputToContain('No se pudo descifrar la respuesta id '.$this->ids['claro'])
        ->expectsOutputToContain('No se escribió ninguna fila.')
        ->assertExitCode(1);

    expect(($this->todas)())->toBe($antes);
});
```

Verificación:
- Rojo: `bash $S/verificar.sh req-portal-defectos 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php'`
- Verde: `bash $S/verificar.sh req-portal-defectos 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php'` → 0 fallos.

Criterios: idempotente, `--dry-run` no escribe, `--revertir` es todo o nada, ningún valor de `respuesta` en la salida.

## Tarea 3: lista blanca por tenant y `nuevo_modulo` reservado (cierra la fuga entre clientes)

**Estado: código cumplido (revisión 7). Falta re-registrar su verde: lo hace la Tarea 8, paso 1. No rehacer el código.**

Archivos y contratos exactos:
- `M/src/GitHub/ReposPermitidos.php`:
  - `public const NUEVO_MODULO = 'nuevo_modulo';`
  - propiedad `@param array<string, array<string, RepoGitHub>> $repos` (tenant ⇒ sistema ⇒ repo);
  - `desdeConfig()` parsea el formato `tenant:sistema=owner/repo` con las reglas de «Decisión: estructura de la lista
    blanca por tenant» (Diagnóstico). Si la config no es cadena, lista vacía (como hoy).
  - `public function para(?string $tenant, string $sistemaDestino): ?RepoGitHub` (null o `''` de tenant ⇒ `null`);
  - `public function sistemasDe(?string $tenant): array` con `@return list<string>`, en el orden de la config
    (null, `''` o tenant desconocido ⇒ `[]`). Nunca incluye `nuevo_modulo`;
  - `contiene(string $fullName)` sin cambio de firma: busca en los repos de **todos** los tenants (lo usan el
    webhook firmado y el sincronizador, que no tienen tenant; ver Diagnóstico 8).
- `M/src/GitHub/GitHubBridgeService.php:32`: `ReposPermitidos::desdeConfig()->para($r->tenant_id, $r->sistema_destino)`.
  El tenant sale **siempre** del requerimiento, nunca de la sesión ni del request.
- `M/config/requerimientos.php:14`: el comentario pasa a `// Lista blanca por tenant "tenant:sistema=owner/repo,tenant:sistema2=owner/repo2".`
- `M/README.md:59` y el párrafo «Lista blanca» que sigue: el formato nuevo, que `nuevo_modulo` está reservado (no
  abre rama: lo toma el staff a mano) y que el formato viejo sin tenant deja la lista vacía.
- Tests existentes que se ajustan (sin debilitarlos):
  - `T/Soporte/EscenarioGitHub.php:37`: `'repos' => 'muni-a:venta-puestos=muni-org/venta-puestos,muni-b:venta-puestos=muni-org/venta-puestos',`
    (los tests de rama compartida entre tenants, `GitHubBridgeTest.php:164-191` y `SincronizarTrazasTest.php:149-173`,
    necesitan que ambos tenants apunten al mismo repo).
  - `T/SincronizarTrazasTest.php:119`: `EscenarioGitHub::configurar(['repos' => 'muni-a:otro=hefesto-org/hefesto-scaffold']);`
  - `T/GitHubClienteTest.php`: el primer test (líneas 20-39) se reemplaza entero por:

```php
it('la lista blanca solo acepta entradas tenant:sistema=owner/repo válidas', function () {
    EscenarioGitHub::configurar(['repos' => 'muni-a:venta-puestos=muni-org/venta-puestos, muni-a:malo=../../etc, muni-a:otro=http://169.254.169.254/x,'
        .' muni-a:raro=muni-org/repo/extra, muni-a:Mayus=org/r, muni-a:vacio=, muni-a:sinigual, venta-puestos=sin-tenant/repo']);
    $p = ReposPermitidos::desdeConfig();

    expect($p->para('muni-a', 'venta-puestos')?->fullName())->toBe('muni-org/venta-puestos')
        ->and($p->para('muni-a', 'malo'))->toBeNull()
        ->and($p->para('muni-a', 'otro'))->toBeNull()
        ->and($p->para('muni-a', 'raro'))->toBeNull()
        ->and($p->para('muni-a', 'Mayus'))->toBeNull()
        ->and($p->para('muni-a', 'vacio'))->toBeNull()
        ->and($p->para('muni-a', 'sinigual'))->toBeNull()
        ->and($p->para('muni-a', 'inexistente'))->toBeNull()
        ->and($p->sistemasDe('muni-a'))->toBe(['venta-puestos'])
        ->and($p->contiene('MUNI-ORG/Venta-Puestos')?->fullName())->toBe('muni-org/venta-puestos')
        ->and($p->contiene('otra-org/venta-puestos'))->toBeNull()
        ->and($p->contiene('sin-tenant/repo'))->toBeNull();

    config(['requerimientos.github.repos' => ['muni-a' => ['venta-puestos' => 'muni-org/venta-puestos']]]);
    expect(ReposPermitidos::desdeConfig()->para('muni-a', 'venta-puestos'))->toBeNull();
});
```

Test nuevo, completo, `T/ReposPorTenantTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\GitHub\GitHubBridgeService;
use Hefesto\Modulos\Requerimientos\GitHub\ReposPermitidos;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoTraza;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Http;
use Tests\Generador\Modulos\Requerimientos\Arranque;
use Tests\Generador\Modulos\Requerimientos\Soporte\EscenarioGitHub;

const REPOS_DOS_TENANTS = 'muni-a:venta-puestos=org-a/venta-puestos,muni-a:obras=org-a/obras,muni-b:obras=org-b/obras,muni-b:rentas=org-b/rentas';

beforeEach(function () {
    Arranque::preparar();
    EscenarioGitHub::configurar(['repos' => REPOS_DOS_TENANTS]);
    Http::preventStrayRequests();
});

it('cada tenant ve solo sus sistemas, en el orden de la config', function () {
    $p = ReposPermitidos::desdeConfig();

    expect($p->sistemasDe('muni-a'))->toBe(['venta-puestos', 'obras'])
        ->and($p->sistemasDe('muni-b'))->toBe(['obras', 'rentas'])
        ->and($p->sistemasDe('muni-c'))->toBe([])
        ->and($p->sistemasDe(null))->toBe([])
        ->and($p->sistemasDe(''))->toBe([]);
});

it('el mismo sistema resuelve al repo de su tenant y nunca al de otro', function () {
    $p = ReposPermitidos::desdeConfig();

    expect($p->para('muni-a', 'obras')?->fullName())->toBe('org-a/obras')
        ->and($p->para('muni-b', 'obras')?->fullName())->toBe('org-b/obras')
        ->and($p->para('muni-a', 'rentas'))->toBeNull()
        ->and($p->para('muni-b', 'venta-puestos'))->toBeNull()
        ->and($p->para(null, 'obras'))->toBeNull()
        ->and($p->para('', 'obras'))->toBeNull();
});

it('una entrada sin tenant, con tenant inválido o repetida se descarta (falla cerrado)', function () {
    EscenarioGitHub::configurar(['repos' => 'obras=org-x/obras, :obras=org-x/a, muni a:obras=org-x/b, muni:a:obras=org-x/c,'
        .' muni-a:obras=org-a/obras, muni-a:obras=org-x/duplicado, 0123e4567-E89B-12d3:rentas=org-u/rentas']);
    $p = ReposPermitidos::desdeConfig();

    expect($p->sistemasDe('muni-a'))->toBe(['obras'])
        ->and($p->para('muni-a', 'obras')?->fullName())->toBe('org-a/obras')
        ->and($p->para('0123e4567-E89B-12d3', 'rentas')?->fullName())->toBe('org-u/rentas')
        ->and($p->contiene('org-x/obras'))->toBeNull()
        ->and($p->contiene('org-x/a'))->toBeNull()
        ->and($p->contiene('org-x/b'))->toBeNull()
        ->and($p->contiene('org-x/c'))->toBeNull()
        ->and($p->contiene('org-x/duplicado'))->toBeNull();
});

it('nuevo_modulo es una clave reservada: se descarta aunque venga en la config', function () {
    EscenarioGitHub::configurar(['repos' => 'muni-a:nuevo_modulo=hefesto-org/hefesto-scaffold,muni-a:obras=org-a/obras']);
    $p = ReposPermitidos::desdeConfig();

    expect(ReposPermitidos::NUEVO_MODULO)->toBe('nuevo_modulo')
        ->and($p->sistemasDe('muni-a'))->toBe(['obras'])
        ->and($p->para('muni-a', 'nuevo_modulo'))->toBeNull()
        ->and($p->contiene('hefesto-org/hefesto-scaffold'))->toBeNull();
});

it('el puente resuelve el repo con el tenant del requerimiento, nunca con el de la sesión', function () {
    Carbon::setTestNow('2026-11-26 10:00:00');
    $this->tenant = 'muni-a';
    EscenarioGitHub::tenant($this);
    $jefatura = EscenarioGitHub::usuario('jefatura');
    $deA = EscenarioGitHub::requerimiento(['solicitante_id' => $jefatura->id, 'sistema_destino' => 'obras']);
    $conSistemaDeB = EscenarioGitHub::requerimiento(['solicitante_id' => $jefatura->id, 'sistema_destino' => 'rentas']);
    $this->tenant = 'muni-b'; // la sesión cambia de tenant: el destino no puede cambiar con ella
    $puente = app(GitHubBridgeService::class);

    expect($deA->tenant_id)->toBe('muni-a')
        ->and($puente->configuradoPara($deA)?->fullName())->toBe('org-a/obras')
        ->and($puente->configuradoPara($conSistemaDeB))->toBeNull();

    Http::fake();
    expect($puente->abrir($conSistemaDeB))->toBeNull()
        ->and(RequerimientoTraza::query()->withoutGlobalScopes()->where('requerimiento_id', $conSistemaDeB->id)->count())->toBe(0);
    Http::assertNothingSent();
    Carbon::setTestNow();
});
```

Verificación:
- Rojo: `bash $S/verificar.sh req-portal-defectos 3 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/ReposPorTenantTest.php'`
- Verde: `bash $S/verificar.sh req-portal-defectos 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/ReposPorTenantTest.php tests/Generador/Modulos/Requerimientos/GitHubClienteTest.php tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php tests/Generador/Modulos/Requerimientos/SincronizarTrazasTest.php tests/Generador/Modulos/Requerimientos/WebhookGitHubTest.php tests/Generador/Modulos/Requerimientos/RamaOcupadaJobTest.php tests/Generador/Modulos/Requerimientos/AnonimizacionGitHubTest.php tests/Generador/Modulos/Requerimientos/PuenteEspecificacionLargaTest.php tests/Generador/Modulos/Requerimientos/SincronizarBaseTest.php tests/Generador/Modulos/Requerimientos/SincronizarLoteTest.php'` → 0 fallos.

Criterios: ningún tenant resuelve ni lista un destino de otro; el puente usa `$r->tenant_id`; el formato viejo y
`nuevo_modulo` quedan fuera de la lista.

## Tarea 4: `/sistemas` y `sistema_destino` filtrados por el tenant autenticado

**Estado: código cumplido (revisión 7). Falta re-registrar su verde de Pest: lo hace la Tarea 8, paso 2. No rehacer el código.**

Depende de la Tarea 3. Archivos y contratos exactos:
- `M/src/Http/Portal/SistemasController.php` (nuevo, `final`, método
  `__invoke(ResolutorDeTenant $tenants): JsonResponse`): `Gate::authorize('create', Requerimiento::class);` y responde
  `{"data":[{"slug":"<s>","etiqueta":"<s>"}, …, {"slug":"nuevo_modulo","etiqueta":"Un módulo nuevo"}]}` con
  `ReposPermitidos::desdeConfig()->sistemasDe($tenants->tenantActual())`. Con tenant `null` responde
  `{"data":[]}` (sin `nuevo_modulo`: sin tenant no se puede crear nada). Nunca expone owner, repo ni tenant.
- `M/routes/portal.php`: dentro del grupo existente (mismos middlewares `web`, `auth`,
  `throttle:requerimientos-portal`): `Route::name('sistemas')->get('sistemas', SistemasController::class);`.
- `RequerimientosController::store` (`RequerimientosController.php:42`): resuelve el tenant con
  `app(ResolutorDeTenant::class)->tenantActual()` y la regla pasa a
  `['required', 'string', Rule::in($permitidos)]`, donde `$permitidos` es
  `[...ReposPermitidos::desdeConfig()->sistemasDe($tenant), ReposPermitidos::NUEVO_MODULO]` si hay tenant y `[]` si
  no. El repo destino nunca se lee del request ni se guarda en el requerimiento: lo resuelve el puente desde la lista
  del tenant del requerimiento (Tarea 3). No se agregan campos validados nuevos.
- Contrato `M/resources/openapi/requerimientos-v1.json`: path `/sistemas` `get` con `operationId: listarSistemas`,
  respuesta 200 `{data: SistemaDestino[]}` con esquema `SistemaDestino {slug: string, etiqueta: string}` (ambos
  requeridos), 401/403/429 como las demás; y en `meta` de `/requerimientos` agregar `last_page: integer`.
  Regenerar `P/src/lib/api.generated.ts` con `npm run api:generate` (nunca a mano). Documentar la ruta en
  `M/README.md` donde se documenta la API del portal, diciendo que solo lista los sistemas del tenant.
- Tests existentes que deben ajustarse (sin debilitarlos): `T/Portal/ArranquePortal.php::preparar` agrega
  `config()->set('requerimientos.github.repos', 'muni-a:venta-puestos=hefesto-demo/venta-puestos,muni-a:obras=hefesto-demo/obras');`;
  `T/Portal/PortalRequerimientosTest.php:22` pasa de `toHaveCount(10)` a `toHaveCount(11)`; la tabla de
  `operationId` fijados de `T/Portal/ContratoOpenApiTest.php` suma `GET /sistemas => listarSistemas` si la lista es
  explícita.

Test nuevo, completo, `T/Portal/PortalSistemasTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\GitHub\GitHubBridgeService;
use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Illuminate\Support\Facades\Route;
use Tests\Generador\Modulos\Requerimientos\Portal\ArranquePortal;

const URL_SISTEMAS = '/api/requerimientos/v1/sistemas';

beforeEach(function () {
    ArranquePortal::preparar($this);
    config()->set('requerimientos.github.repos', 'muni-a:venta-puestos=hefesto-demo/venta-puestos,muni-a:obras=hefesto-demo/obras,'
        .'cliente-b:rentas=cliente-b-org/rentas,cliente-b:obras=cliente-b-org/obras-b');
});

function crearCon(object $test, string $sistema, array $extra = []): \Illuminate\Testing\TestResponse
{
    return $test->actingAs(ArranquePortal::solicitante())->postJson(ArranquePortal::URL, array_merge([
        'departamento' => 'Operaciones', 'sistema_destino' => $sistema, 'descripcion' => str_repeat('a', 30),
    ], $extra));
}

it('lista solo los sistemas del tenant autenticado más nuevo_modulo, sin owner, repo ni tenant', function () {
    $resp = $this->actingAs(ArranquePortal::solicitante())->getJson(URL_SISTEMAS)->assertOk();

    expect($resp->json('data'))->toBe([
        ['slug' => 'venta-puestos', 'etiqueta' => 'venta-puestos'],
        ['slug' => 'obras', 'etiqueta' => 'obras'],
        ['slug' => 'nuevo_modulo', 'etiqueta' => 'Un módulo nuevo'],
    ]);
    expect((string) $resp->getContent())->not->toContain('hefesto-demo')
        ->not->toContain('rentas')
        ->not->toContain('cliente-b')
        ->not->toContain('muni-a');
});

it('IDOR: el tenant B no ve los sistemas del tenant A', function () {
    $this->tenant = 'cliente-b';

    $resp = $this->actingAs(ArranquePortal::solicitante())->getJson(URL_SISTEMAS)->assertOk();

    expect(collect($resp->json('data'))->pluck('slug')->all())->toBe(['rentas', 'obras', 'nuevo_modulo'])
        ->and((string) $resp->getContent())->not->toContain('venta-puestos')
        ->and((string) $resp->getContent())->not->toContain('hefesto-demo');
});

it('sin tenant resuelto no ofrece ni acepta ningún sistema', function () {
    $this->tenant = null;

    $this->actingAs(ArranquePortal::solicitante())->getJson(URL_SISTEMAS)->assertOk()->assertExactJson(['data' => []]);
    crearCon($this, 'nuevo_modulo')->assertUnprocessable()->assertJsonValidationErrors('sistema_destino');
    expect(Requerimiento::query()->withoutGlobalScopes()->count())->toBe(0);
});

it('sin sesión da 401 y sin permiso de crear da 403', function () {
    $this->getJson(URL_SISTEMAS)->assertUnauthorized();
    $this->actingAs(ArranquePortal::usuario(null, []))->getJson(URL_SISTEMAS)->assertForbidden();
});

it('crear acepta solo un sistema del propio tenant o nuevo_modulo', function (string $sistema, bool $valido) {
    $resp = crearCon($this, $sistema);

    $valido ? $resp->assertCreated() : $resp->assertUnprocessable()->assertJsonValidationErrors('sistema_destino');
})->with([
    'de la lista del tenant' => ['obras', true],
    'nuevo módulo' => ['nuevo_modulo', true],
    'sistema de otro tenant' => ['rentas', false],
    'slug válido fuera de toda lista' => ['licencias', false],
    'ruta' => ['../etc', false],
]);

it('IDOR: un store del tenant B con un sistema del tenant A da 422 y no crea nada', function () {
    $this->tenant = 'cliente-b';

    crearCon($this, 'venta-puestos')->assertUnprocessable()->assertJsonValidationErrors('sistema_destino');
    expect(Requerimiento::query()->withoutGlobalScopes()->count())->toBe(0);
});

it('el repo destino sale de la lista del tenant, nunca del request', function () {
    config()->set('requerimientos.github.token', str_repeat('t', 40));

    $codigo = crearCon($this, 'obras', [
        'tenant_id' => 'cliente-b', 'repo' => 'cliente-b-org/obras-b', 'github_repo' => 'cliente-b-org/obras-b',
    ])->assertCreated()->json('data.codigo');

    $r = Requerimiento::query()->withoutGlobalScopes()->where('codigo', $codigo)->firstOrFail();
    expect($r->tenant_id)->toBe('muni-a')
        ->and($r->sistema_destino)->toBe('obras')
        ->and(app(GitHubBridgeService::class)->configuradoPara($r)?->fullName())->toBe('hefesto-demo/obras');
});

it('la ruta de sistemas va por web, auth y el throttle del portal', function () {
    $r = Route::getRoutes()->getByName('requerimientos.portal.sistemas');

    expect($r)->not->toBeNull()
        ->and($r->uri())->toBe('api/requerimientos/v1/sistemas')
        ->and($r->gatherMiddleware())->toContain('web', 'auth', 'throttle:requerimientos-portal');
});
```

Verificación:
- Rojo: `bash $S/verificar.sh req-portal-defectos 4 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalSistemasTest.php'`
- Verde: `bash $S/verificar.sh req-portal-defectos 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalSistemasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalCsrfTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'` → 0 fallos (acotado a los archivos que toca la tarea y a los que crean requerimientos por `store`; la carpeta entera la corre el CI).
- `bash $S/verificar.sh req-portal-defectos 4 'cd presets/modulos/requerimientos/portal && npm run api:check && node --test tests/drift.test.mjs'`

Criterios: el cliente nunca ve ni elige un destino de otro tenant; `nuevo_modulo` es aceptado con tenant; la
respuesta no filtra owner/repo/tenant; contrato, rutas y tipos generados calzan.

## Tarea 5: selector de sistema y aviso de datos personales sin redacción municipal

**Estado: cumplida (revisiones 6 y 7). No rehacer.**

Depende de la Tarea 4. Archivos: `P/src/lib/api.ts` (función nueva
`export async function sistemas(): Promise<SistemaDestino[]>` que hace `GET /sistemas` y devuelve `data`; tipo
`SistemaDestino = components['schemas']['SistemaDestino']`), `P/src/components/pasos/PasoDescribir.tsx`.

En `PasoDescribir`:
- El `<input id="sistema">` pasa a `<select id="sistema">` con `<label htmlFor="sistema">Sistema</label>`, una
  primera opción vacía «Elige un sistema» (`value=""`) y las opciones de `api.sistemas()` (texto = `etiqueta`,
  `value` = `slug`), cargadas al montar. Mientras carga, el select está deshabilitado. Conserva `aria-required`,
  `aria-invalid`, `aria-describedby`, el `ref` y el foco al primer error.
- Si `api.sistemas()` falla: un `<div role="alert">` con «No se pudo cargar la lista de sistemas. Recarga la página
  para intentarlo de nuevo.» y el envío no llama a `alEnviar`.
- Sin elegir: error «Elige el sistema al que apunta el requerimiento.» (texto, no solo color).
- Ayuda nueva del campo: «El sistema que hay que cambiar. Si no existe, elige "Un módulo nuevo".».
- Línea 92-95, texto nuevo: «Los tres campos son obligatorios. No incluyas RUT, nombres ni otros datos personales
  de clientes, trabajadores u otras personas: el texto se anonimiza antes de cualquier servicio externo.»
- Ajustar `P/tests/asistente.test.tsx`: el mock suma `sistemas: vi.fn()` resuelto con
  `[{ slug: 'obras', etiqueta: 'obras' }]` en `beforeEach`, y donde hoy hace `userEvent.type(... /Sistema/ ..., 'obras')`
  pasa a `await userEvent.selectOptions(await screen.findByRole('combobox', { name: 'Sistema' }), 'obras')`.
  Ningún otro cambio en sus aserciones.

Test nuevo, completo, `P/tests/paso-describir.test.tsx`:

```tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import * as api from '../src/lib/api';
import { PasoDescribir } from '../src/components/pasos/PasoDescribir';

vi.mock('../src/lib/api', async (orig) => {
    const real = await orig<typeof import('../src/lib/api')>();
    return { ...real, sistemas: vi.fn() };
});

const LISTA = [
    { slug: 'obras', etiqueta: 'obras' },
    { slug: 'nuevo_modulo', etiqueta: 'Un módulo nuevo' },
];

beforeEach(() => {
    vi.clearAllMocks();
});

describe('PasoDescribir', () => {
    it('el sistema es un selector con la lista del servidor, no texto libre', async () => {
        vi.mocked(api.sistemas).mockResolvedValue(LISTA as never);
        const alEnviar = vi.fn();
        render(<PasoDescribir alEnviar={alEnviar} />);

        const selector = await screen.findByRole('combobox', { name: 'Sistema' });
        await waitFor(() => expect(screen.getByRole('option', { name: 'Un módulo nuevo' })).toBeTruthy());
        expect(screen.queryByRole('textbox', { name: 'Sistema' })).toBeNull();

        await userEvent.type(screen.getByLabelText('Departamento'), 'Operaciones');
        await userEvent.selectOptions(selector, 'nuevo_modulo');
        await userEvent.type(screen.getByLabelText('Describe lo que necesitas'), 'Necesito registrar las visitas técnicas del equipo.');
        await userEvent.click(screen.getByRole('button', { name: 'Enviar a análisis' }));

        expect(alEnviar).toHaveBeenCalledWith({
            departamento: 'Operaciones',
            sistema_destino: 'nuevo_modulo',
            descripcion: 'Necesito registrar las visitas técnicas del equipo.',
        });
    });

    it('sin elegir sistema marca el error en texto y enfoca el selector', async () => {
        vi.mocked(api.sistemas).mockResolvedValue(LISTA as never);
        const alEnviar = vi.fn();
        render(<PasoDescribir alEnviar={alEnviar} />);
        const selector = await screen.findByRole('combobox', { name: 'Sistema' });
        await waitFor(() => expect(screen.getByRole('option', { name: 'obras' })).toBeTruthy());

        await userEvent.type(screen.getByLabelText('Departamento'), 'Operaciones');
        await userEvent.type(screen.getByLabelText('Describe lo que necesitas'), 'Necesito registrar las visitas técnicas del equipo.');
        await userEvent.click(screen.getByRole('button', { name: 'Enviar a análisis' }));

        expect(alEnviar).not.toHaveBeenCalled();
        expect(selector.getAttribute('aria-invalid')).toBe('true');
        expect(document.activeElement).toBe(selector);
        expect(screen.getByText('Elige el sistema al que apunta el requerimiento.')).toBeTruthy();
    });

    it('si la lista no carga lo dice en texto y no envía', async () => {
        vi.mocked(api.sistemas).mockRejectedValue(new api.ApiError(500));
        const alEnviar = vi.fn();
        render(<PasoDescribir alEnviar={alEnviar} />);

        expect(await screen.findByRole('alert')).toHaveTextContent('No se pudo cargar la lista de sistemas');
        await userEvent.click(screen.getByRole('button', { name: 'Enviar a análisis' }));
        expect(alEnviar).not.toHaveBeenCalled();
    });

    it('mientras la lista carga el selector está deshabilitado', async () => {
        let resolver: (valor: unknown) => void = () => undefined;
        vi.mocked(api.sistemas).mockReturnValue(new Promise((r) => { resolver = r; }) as never);
        render(<PasoDescribir alEnviar={vi.fn()} />);

        expect(screen.getByRole('combobox', { name: 'Sistema' })).toBeDisabled();
        resolver(LISTA);
        await waitFor(() => expect(screen.getByRole('combobox', { name: 'Sistema' })).not.toBeDisabled());
    });

    it('el aviso de privacidad no usa redacción municipal', async () => {
        vi.mocked(api.sistemas).mockResolvedValue(LISTA as never);
        const { container } = render(<PasoDescribir alEnviar={vi.fn()} />);
        await screen.findByRole('combobox', { name: 'Sistema' });

        expect(container.textContent ?? '').not.toMatch(/vecino|municipal/i);
        expect(container.textContent ?? '').toMatch(/datos personales/i);
    });
});
```

Verificación:
- Rojo: `bash $S/verificar.sh req-portal-defectos 5 --rojo 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-describir.test.tsx'`
- Verde: `bash $S/verificar.sh req-portal-defectos 5 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-describir.test.tsx tests/asistente.test.tsx tests/api.test.ts && npm run check'`
- `bash $S/verificar.sh req-portal-defectos 5 '! grep -rniE "vecino|municipal" presets/modulos/requerimientos/portal/src'`

## Tarea 6: paginación de «Mis requerimientos»

**Estado: código cumplido (revisión 7). Falta re-registrar su verde de Pest: lo hace la Tarea 8, paso 3. No rehacer el código.**

Archivos: `P/src/lib/api.ts`, `P/src/components/MisRequerimientos.tsx`.

Contrato exacto:
- `export interface PaginaDeRequerimientos { requerimientos: Requerimiento[]; pagina: number; ultimaPagina: number; total: number }`
- `export async function listar(pagina = 1): Promise<PaginaDeRequerimientos>`: si `pagina` no es entero ≥ 1 lanza
  `new ApiError(0, 'pagina_invalida', undefined, 'La página no es válida.')` sin llamar a la red; pide
  `/requerimientos?page=<pagina>` y mapea `meta.current_page`, `meta.last_page` y `meta.total`, **sin valores
  por defecto**: si falta `meta` o alguno no es entero (`current_page` y `last_page` ≥ 1, `total` ≥ 0), lanza
  `new ApiError(0, 'respuesta_invalida', undefined, 'La respuesta del servidor no trae la paginación.')` (una
  paginación inventada ocultaría páginas). `MisRequerimientos` lo muestra con su estado de error existente.
- `MisRequerimientos`: bajo la tabla, si `ultimaPagina > 1`, un `<nav aria-label="Paginación">` con dos
  `<button type="button">` de nombres accesibles «Página anterior» y «Página siguiente» (deshabilitados en los
  extremos, área táctil ≥ 24×24 px) y un `<p role="status">` con «Página X de Y (N requerimientos)». Al cambiar de
  página se vuelve a pedir `api.listar(n)` y el foco pasa al `caption` de la tabla (con `tabIndex={-1}`). Sin
  paginación si hay una sola página. El estado vacío, el de error y el de carga no cambian.

Test nuevo, completo, `P/tests/mis-requerimientos.test.tsx`:

```tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import * as api from '../src/lib/api';
import { MisRequerimientos } from '../src/components/MisRequerimientos';

vi.mock('../src/lib/api', async (orig) => {
    const real = await orig<typeof import('../src/lib/api')>();
    return { ...real, listar: vi.fn() };
});

const fila = (n: number) => ({
    codigo: `REQ-2026-${String(n).padStart(4, '0')}`, estado: 'borrador', departamento: 'Operaciones',
    sistema_destino: 'obras', canal_origen: 'portal_web', descripcion_anonimizada: null, es_emergencia: false,
    fecha_limite_regularizacion: null, hash_integridad_sha256: null, version_actual: 1, aprobado_en: null,
    creado_en: '2026-11-27T12:00:00Z', clarificaciones_pendientes: 0, pr: null,
});

beforeEach(() => {
    vi.clearAllMocks();
});

describe('MisRequerimientos', () => {
    it('muestra la página actual y navega entre páginas', async () => {
        vi.mocked(api.listar).mockImplementation(async (pagina = 1) =>
            ({ requerimientos: [fila(pagina)], pagina, ultimaPagina: 2, total: 21 }) as never);
        render(<MisRequerimientos />);

        expect(await screen.findByText('REQ-2026-0001')).toBeTruthy();
        expect(screen.getByRole('navigation', { name: 'Paginación' })).toBeTruthy();
        expect(screen.getByRole('status')).toHaveTextContent('Página 1 de 2 (21 requerimientos)');
        expect(screen.getByRole('button', { name: 'Página anterior' })).toBeDisabled();

        await userEvent.click(screen.getByRole('button', { name: 'Página siguiente' }));

        expect(await screen.findByText('REQ-2026-0002')).toBeTruthy();
        expect(api.listar).toHaveBeenLastCalledWith(2);
        expect(screen.queryByText('REQ-2026-0001')).toBeNull();
        expect(screen.getByRole('status')).toHaveTextContent('Página 2 de 2 (21 requerimientos)');
        expect(screen.getByRole('button', { name: 'Página siguiente' })).toBeDisabled();
        await waitFor(() => expect(document.activeElement?.tagName).toBe('CAPTION'));
        expect(document.activeElement?.getAttribute('tabindex')).toBe('-1');
    });

    it('con una sola página no muestra la paginación', async () => {
        vi.mocked(api.listar).mockResolvedValue({ requerimientos: [fila(1)], pagina: 1, ultimaPagina: 1, total: 1 } as never);
        render(<MisRequerimientos />);

        expect(await screen.findByText('REQ-2026-0001')).toBeTruthy();
        expect(screen.queryByRole('navigation', { name: 'Paginación' })).toBeNull();
    });
});
```

Test nuevo, completo, `P/tests/api-paginacion.test.ts`:

```ts
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { listar } from '../src/lib/api';

const fetchMock = vi.fn();
beforeEach(() => {
    vi.stubGlobal('fetch', fetchMock);
});
afterEach(() => {
    fetchMock.mockReset();
    vi.unstubAllGlobals();
});
const json = (status: number, body: unknown) =>
    new Response(JSON.stringify(body), { status, headers: { 'Content-Type': 'application/json' } });

describe('listar paginado', () => {
    it('pide la página y devuelve los datos de paginación', async () => {
        fetchMock.mockResolvedValue(json(200, { data: [], links: {}, meta: { current_page: 2, last_page: 3, per_page: 20, total: 45 } }));

        const pagina = await listar(2);

        expect(fetchMock.mock.calls[0][0]).toBe('/api/requerimientos/v1/requerimientos?page=2');
        expect(pagina).toEqual({ requerimientos: [], pagina: 2, ultimaPagina: 3, total: 45 });
    });

    it('una página inválida no llega a la red', async () => {
        await expect(listar(0)).rejects.toMatchObject({ codigo: 'pagina_invalida' });
        await expect(listar(1.5)).rejects.toMatchObject({ codigo: 'pagina_invalida' });
        expect(fetchMock).not.toHaveBeenCalled();
    });

    it.each([
        ['sin meta', { data: [] }],
        ['sin last_page', { data: [], meta: { current_page: 1, per_page: 20, total: 3 } }],
        ['sin total', { data: [], meta: { current_page: 1, last_page: 1, per_page: 20 } }],
        ['con last_page no entero', { data: [], meta: { current_page: 1, last_page: '2', per_page: 20, total: 3 } }],
    ])('una respuesta %s es un error visible, no una paginación inventada', async (_caso, cuerpo) => {
        fetchMock.mockResolvedValue(json(200, cuerpo));

        await expect(listar(1)).rejects.toMatchObject({ codigo: 'respuesta_invalida' });
    });
});
```

Test nuevo, completo, `T/Portal/PortalPaginacionTest.php` (IDOR de la paginación: guarda de regresión del lado
servidor; puede pasar ya en verde porque el paginador de Laravel trae `meta.last_page`, y por eso no va en el rojo):

```php
<?php

declare(strict_types=1);

use Tests\Generador\Modulos\Requerimientos\Portal\ArranquePortal;

beforeEach(fn () => ArranquePortal::preparar($this));

it('IDOR: la paginación solo cuenta y trae los requerimientos propios del tenant', function () {
    $u = ArranquePortal::solicitante();
    $otro = ArranquePortal::solicitante();
    $propios = collect(range(1, 21))->map(fn () => ArranquePortal::requerimientoDe($u));
    foreach (range(1, 5) as $_) {
        ArranquePortal::requerimientoDe($otro);
    }
    $this->tenant = 'cliente-b';
    foreach (range(1, 3) as $_) {
        ArranquePortal::requerimientoDe($u);
    }
    $this->tenant = 'muni-a';

    $p1 = $this->actingAs($u)->getJson(ArranquePortal::URL)->assertOk();
    $p2 = $this->actingAs($u)->getJson(ArranquePortal::URL.'?page=2')->assertOk();

    expect($p1->json('data'))->toHaveCount(20)
        ->and($p2->json('data'))->toHaveCount(1)
        ->and($p2->json('data.0.codigo'))->toBe($propios->first()->codigo)
        ->and($p2->json('meta.total'))->toBe(21)
        ->and($p2->json('meta.last_page'))->toBe(2)
        ->and($p2->json('meta.current_page'))->toBe(2);

    $vistos = collect([...$p1->json('data'), ...$p2->json('data')])->pluck('codigo')->sort()->values()->all();
    expect($vistos)->toBe($propios->pluck('codigo')->sort()->values()->all());
});
```

Verificación:
- Rojo: `bash $S/verificar.sh req-portal-defectos 6 --rojo 'cd presets/modulos/requerimientos/portal && npx vitest run tests/mis-requerimientos.test.tsx tests/api-paginacion.test.ts'`
- Verde: `bash $S/verificar.sh req-portal-defectos 6 'cd presets/modulos/requerimientos/portal && npx vitest run tests/mis-requerimientos.test.tsx tests/api-paginacion.test.ts tests/api.test.ts && npm run check'`
- `bash $S/verificar.sh req-portal-defectos 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalPaginacionTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'`

## Tarea 7: «Copiar huella» con aviso accesible y ruta de ingreso configurable

**Estado: cumplida (revisiones 6 y 7). No rehacer.** (Nota aceptada por la revisión 6: `sesion.test.tsx` lee el
layout con `join(process.cwd(), 'src/layouts/PortalLayout.astro')`; equivale cuando Vitest corre desde `P`, como en
todos los comandos del plan. No se cambia.)

Archivos: `P/src/components/pasos/PasoAprobar.tsx`, `P/src/lib/sesion.ts` (nuevo), `P/src/components/Asistente.tsx`,
`P/src/layouts/PortalLayout.astro`, `M/README.md` (documentar `PUBLIC_REQUERIMIENTOS_LOGIN_URL`).

Copiar huella:
- Un `<p role="status" aria-live="polite">` presente desde el render (vacío al inicio), junto al botón.
- Éxito: «Huella copiada.». Fallo de `writeText` o `navigator.clipboard` ausente: «No se pudo copiar la huella.
  Selecciónala y cópiala a mano.». Nunca tragar el error en silencio.

Ruta de ingreso:
- `P/src/lib/sesion.ts` exporta exactamente:
  - `export const LOGIN_POR_DEFECTO = '/login';`
  - `export const RUTA_LOGIN_VALIDA = /^\/(?![\/\\])[A-Za-z0-9\-._~\/]*$/;` (ruta relativa del mismo origen: sin
    esquema, sin `//` inicial, sin `\`, sin espacios). Es la **única** regex de la ruta de ingreso del portal.
  - `export function esRutaDeLoginValida(valor: string): boolean` → `RUTA_LOGIN_VALIDA.test(valor)`.
  - `export function urlDeInicioDeSesion(): string` que lee `document.querySelector('meta[name="hefesto-login"]')`
    y devuelve su `content` solo si `esRutaDeLoginValida`; si no, `LOGIN_POR_DEFECTO`. Defensa en el cliente contra
    redirección abierta: nunca navega a otro host.
  - `export function loginDeBuild(valor: string | undefined): string`: `undefined` o `''` ⇒ `LOGIN_POR_DEFECTO`;
    válido ⇒ `valor`; inválido ⇒ `throw new Error('PUBLIC_REQUERIMIENTOS_LOGIN_URL no es una ruta relativa del mismo origen: ' + JSON.stringify(valor))`.
- `PortalLayout.astro`: en el frontmatter `import { loginDeBuild } from '../lib/sesion';` y
  `const login = loginDeBuild(import.meta.env.PUBLIC_REQUERIMIENTOS_LOGIN_URL);`; en el `<head>`
  `<meta name="hefesto-login" content={login} />`. Como el portal es `output: 'static'` (`P/astro.config.mjs:6`),
  el frontmatter corre en `npm run build`: un valor inválido hace **fallar el build**, no se publica con el valor por
  defecto. Sin regex propia ni `?? '/login'` en el layout. El valor real del guard de cliente llega con U7/R6b; aquí
  solo se deja de fijar en el componente.
- `Asistente.tsx:149`: `href={urlDeInicioDeSesion()}`. Ningún literal `"/login"` en `P/src/components`.

Test nuevo, completo, `P/tests/paso-aprobar-copia.test.tsx` (usa `fireEvent`, no `userEvent`, porque `userEvent`
instala su propio portapapeles falso):

```tsx
import { fireEvent, render, screen, waitFor } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import * as api from '../src/lib/api';
import { PasoAprobar } from '../src/components/pasos/PasoAprobar';

vi.mock('../src/lib/api', async (orig) => {
    const real = await orig<typeof import('../src/lib/api')>();
    return { ...real, vistaPrevia: vi.fn(), aprobar: vi.fn() };
});

const requerimiento = {
    codigo: 'REQ-2026-0007', estado: 'en_clarificacion', departamento: 'Operaciones', sistema_destino: 'obras',
    canal_origen: 'portal_web', descripcion_anonimizada: 'Registrar visitas de [PERSONA].', es_emergencia: false,
    fecha_limite_regularizacion: null, hash_integridad_sha256: null, version_actual: 1, aprobado_en: null,
    creado_en: '2026-11-27T12:00:00Z', clarificaciones_pendientes: 0, clarificaciones: [], pr: null,
};
const HUELLA = 'a'.repeat(64);

beforeEach(() => {
    vi.clearAllMocks();
    vi.mocked(api.vistaPrevia).mockResolvedValue({
        codigo: requerimiento.codigo, departamento: 'Operaciones', sistema_destino: 'obras',
        descripcion_anonimizada: requerimiento.descripcion_anonimizada, clarificaciones: [],
        clarificaciones_pendientes: 0, sellado: false, huella: HUELLA,
    } as never);
});
afterEach(() => {
    Object.defineProperty(navigator, 'clipboard', { value: undefined, configurable: true });
});

async function copiar() {
    render(<PasoAprobar requerimiento={requerimiento as never} alAprobar={vi.fn()} />);
    fireEvent.click(await screen.findByRole('button', { name: 'Copiar huella' }));
}

describe('Copiar huella', () => {
    it('anuncia el éxito en una región de estado', async () => {
        const writeText = vi.fn().mockResolvedValue(undefined);
        Object.defineProperty(navigator, 'clipboard', { value: { writeText }, configurable: true });

        await copiar();

        expect(writeText).toHaveBeenCalledWith(HUELLA);
        const aviso = await screen.findByText('Huella copiada.');
        expect(aviso.closest('[role="status"]')).not.toBeNull();
    });

    it('si el portapapeles falla lo dice en texto', async () => {
        Object.defineProperty(navigator, 'clipboard', { value: { writeText: vi.fn().mockRejectedValue(new Error('denegado')) }, configurable: true });

        await copiar();

        const aviso = await screen.findByText(/No se pudo copiar la huella/);
        expect(aviso.closest('[role="status"]')).not.toBeNull();
    });

    it('sin API de portapapeles también lo dice', async () => {
        Object.defineProperty(navigator, 'clipboard', { value: undefined, configurable: true });

        await copiar();

        await waitFor(() => expect(screen.getByText(/No se pudo copiar la huella/)).toBeTruthy());
    });
});
```

Test nuevo, completo, `P/tests/sesion.test.tsx`:

```tsx
import { readFileSync } from 'node:fs';
import { render, screen } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import * as api from '../src/lib/api';
import { SesionExpirada } from '../src/lib/api';
import { Asistente } from '../src/components/Asistente';
import { LOGIN_POR_DEFECTO, RUTA_LOGIN_VALIDA, esRutaDeLoginValida, loginDeBuild, urlDeInicioDeSesion } from '../src/lib/sesion';

const INVALIDAS = [
    'https://malo.example/login',
    '//malo.example/login',
    '/\\malo.example',
    'javascript:alert(1)',
    'cliente/ingresar',
    '/con espacio',
];

vi.mock('../src/lib/api', async (orig) => {
    const real = await orig<typeof import('../src/lib/api')>();
    return { ...real, detalle: vi.fn(), sistemas: vi.fn().mockResolvedValue([]) };
});

function meta(valor: string) {
    const m = document.createElement('meta');
    m.setAttribute('name', 'hefesto-login');
    m.setAttribute('content', valor);
    document.head.append(m);
}

beforeEach(() => {
    vi.clearAllMocks();
});
afterEach(() => {
    document.head.querySelectorAll('meta[name="hefesto-login"]').forEach((m) => m.remove());
    window.history.replaceState({}, '', '/');
});

describe('ruta de inicio de sesión', () => {
    it('usa la ruta que publica el layout', () => {
        meta('/cliente/ingresar');
        expect(urlDeInicioDeSesion()).toBe('/cliente/ingresar');
    });

    it('sin meta usa la ruta por defecto', () => {
        expect(urlDeInicioDeSesion()).toBe(LOGIN_POR_DEFECTO);
    });

    it.each(INVALIDAS)('rechaza %s y cae a la ruta por defecto', (valor) => {
        meta(valor);
        expect(urlDeInicioDeSesion()).toBe(LOGIN_POR_DEFECTO);
    });

    it('el asistente con la sesión vencida enlaza a la ruta configurada', async () => {
        meta('/cliente/ingresar');
        window.history.replaceState({}, '', '/requerimientos/nuevo/?codigo=REQ-2026-0007');
        vi.mocked(api.detalle).mockRejectedValue(new SesionExpirada(401));

        render(<Asistente />);

        const enlace = await screen.findByRole('link', { name: 'Volver a iniciar sesión' });
        expect(enlace.getAttribute('href')).toBe('/cliente/ingresar');
    });
});
describe('validación de la ruta en el build', () => {
    it('sin valor usa la ruta por defecto', () => {
        expect(loginDeBuild(undefined)).toBe(LOGIN_POR_DEFECTO);
        expect(loginDeBuild('')).toBe(LOGIN_POR_DEFECTO);
    });

    it('acepta una ruta relativa del mismo origen', () => {
        expect(loginDeBuild('/cliente/ingresar')).toBe('/cliente/ingresar');
    });

    it.each(INVALIDAS)('hace fallar el build con %s', (valor) => {
        expect(() => loginDeBuild(valor)).toThrow(/PUBLIC_REQUERIMIENTOS_LOGIN_URL/);
        expect(esRutaDeLoginValida(valor)).toBe(false);
    });

    it('el build y el cliente aceptan y rechazan exactamente lo mismo', () => {
        for (const valor of [...INVALIDAS, '/cliente/ingresar', '/login']) {
            meta(valor);
            const enCliente = urlDeInicioDeSesion() === valor;
            document.head.querySelectorAll('meta[name="hefesto-login"]').forEach((m) => m.remove());
            let enBuild: boolean;
            try {
                enBuild = loginDeBuild(valor) === valor;
            } catch {
                enBuild = false;
            }
            expect(enBuild).toBe(enCliente);
            expect(enBuild).toBe(RUTA_LOGIN_VALIDA.test(valor));
        }
    });

    it('el layout valida con loginDeBuild de sesion.ts y no con una regex propia', () => {
        const layout = readFileSync(new URL('../src/layouts/PortalLayout.astro', import.meta.url), 'utf8');

        expect(layout).toMatch(/import\s*\{[^}]*\bloginDeBuild\b[^}]*\}\s*from\s*['"]\.\.\/lib\/sesion['"]/);
        expect(layout).toMatch(/loginDeBuild\(\s*import\.meta\.env\.PUBLIC_REQUERIMIENTOS_LOGIN_URL\s*\)/);
        expect(layout).toMatch(/<meta\s+name="hefesto-login"\s+content=\{login\}/);
        expect(layout).not.toContain("?? '/login'");
        expect(layout).not.toContain('RegExp');
    });
});
```

Verificación:
- Rojo: `bash $S/verificar.sh req-portal-defectos 7 --rojo 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-aprobar-copia.test.tsx tests/sesion.test.tsx'`
- Verde: `bash $S/verificar.sh req-portal-defectos 7 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-aprobar-copia.test.tsx tests/sesion.test.tsx tests/asistente.test.tsx && npm run check'`
- `bash $S/verificar.sh req-portal-defectos 7 '! grep -rn "\"/login\"\|href=\"/login\"" presets/modulos/requerimientos/portal/src/components'`
- `npm run build` (por defecto, con `PUBLIC_REQUERIMIENTOS_LOGIN_URL=//malo.example/login` que debe fallar y con
  `/cliente/ingresar` que debe publicar el meta) **no corre en local** (regla del 2-dic): queda para el CI. Hoy
  ningún workflow construye el portal (Diagnóstico 10), así que la garantía local del build son los tests de
  `loginDeBuild` y del cableado del layout en `P/tests/sesion.test.tsx`. El constructor no corre `npm run build`.

## Tarea 8: re-registrar con `verificar.sh` los verdes de las Tareas 3, 4 y 6 (corrige los ítems [REPETIDO] de las revisiones 6 y 7)

**Esta tarea NO es de código.** El código ya está aprobado por la revisión. Su único entregable son **tres bloques
nuevos** al final de `.superpowers/minimax/req-portal-defectos/verificacion.txt`, cada uno de la forma
`### VERIFICAR inicio tarea=N rojo=0 cmd=…` … `### VERIFICAR fin tarea=N rojo=0 exit=0`, producidos por
`verificar.sh`. Si terminas sin esos tres bloques, la tarea **no** está hecha aunque «no haya nada que cambiar».
Ya falló dos veces por no correr nada: córrelos.

Prohibido en esta tarea:
- Escribir, pegar, editar o borrar a mano cualquier línea de `verificacion.txt` (ni `echo >>`, ni `cat >>`, ni el
  editor, ni `sed -i`). La salida pegada en las líneas 3399-3434 se queda donde está; no se toca ni se «arregla».
- Correr dos `verificar.sh` a la vez (`&`, `parallel`, `xargs -P`, dos terminales): las marcas se intercalan y la
  compuerta lee el bloque como interrumpido. Uno, esperar a que termine, el siguiente.
- Cambiar una sola letra del texto entre comillas simples de los comandos (ni el orden de archivos, ni espacios, ni
  quitar `DB_URL`). La compuerta compara el texto del comando con el del plan.
- Agregar `--parallel`, `--filter`, `--compact` u otra opción a Pest.

Paso 0 — preparar la shell (una vez, en la raíz del worktree):

```bash
cd /home/cesar/ai-worktrees/hefesto-req-portal
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
wc -l < .superpowers/minimax/req-portal-defectos/verificacion.txt
```

Anota el número que imprime `wc -l` (al 10-dic es `3884`; puede ser mayor). Lo llamamos `L0`.

Paso 1 — verde de la Tarea 3 (pegar la línea **tal cual**, en una sola línea):

```bash
bash $S/verificar.sh req-portal-defectos 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/ReposPorTenantTest.php tests/Generador/Modulos/Requerimientos/GitHubClienteTest.php tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php tests/Generador/Modulos/Requerimientos/SincronizarTrazasTest.php tests/Generador/Modulos/Requerimientos/WebhookGitHubTest.php tests/Generador/Modulos/Requerimientos/RamaOcupadaJobTest.php tests/Generador/Modulos/Requerimientos/AnonimizacionGitHubTest.php tests/Generador/Modulos/Requerimientos/PuenteEspecificacionLargaTest.php tests/Generador/Modulos/Requerimientos/SincronizarBaseTest.php tests/Generador/Modulos/Requerimientos/SincronizarLoteTest.php'
echo "salida=$?"
```

Esperado: Pest termina con `Tests:` sin `failed` (los `warnings` no cuentan como fallo) y se imprime `salida=0`.

Paso 2 — verde de Pest de la Tarea 4 (solo cuando el paso 1 haya terminado):

```bash
bash $S/verificar.sh req-portal-defectos 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalSistemasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalCsrfTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'
echo "salida=$?"
```

Esperado: `salida=0`, y en la salida aparece `ContratoOpenApiTest` con el caso «el patrón de sistema_destino admite
los slugs que acepta el servidor» sin `⨯`.

Paso 3 — verde de Pest de la Tarea 6 (solo cuando el paso 2 haya terminado):

```bash
bash $S/verificar.sh req-portal-defectos 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalPaginacionTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'
echo "salida=$?"
```

Esperado: `salida=0`.

Paso 4 — comprobar que la evidencia quedó (este comando es de control, **no** va por `verificar.sh`):

```bash
awk -v l0="$L0" 'NR>l0 && /^### VERIFICAR fin tarea=(3|4|6) rojo=0 exit=/' .superpowers/minimax/req-portal-defectos/verificacion.txt
```

(antes, `L0=<el número del paso 0>`). Salida esperada, exactamente tres líneas y en este orden:

```
### VERIFICAR fin tarea=3 rojo=0 exit=0
### VERIFICAR fin tarea=4 rojo=0 exit=0
### VERIFICAR fin tarea=6 rojo=0 exit=0
```

Y además:

```bash
grep -c '^### VERIFICAR inicio' .superpowers/minimax/req-portal-defectos/verificacion.txt; grep -c '^### VERIFICAR fin' .superpowers/minimax/req-portal-defectos/verificacion.txt
```

Los dos números deben ser iguales (ningún bloque quedó abierto).

Si un paso sale distinto de 0:
1. No toques `verificacion.txt`. Lee el fallo de Pest (archivo:línea).
2. Si el fallo es `UsarPaqueteCompartidoOrdenaImportsTest`, `HeadlessRebuildOutboxSkipLockedTest` u otro test que no
   esté en la lista del comando, no es de esta tarea: repite el mismo comando, idéntico.
3. Si el fallo está en un test de la lista: corrige el **código de producción** (nunca el test del plan), haz commit
   `git commit --only -- <rutas>` con mensaje en español, y repite **el mismo comando, idéntico**, hasta `exit=0`.
   Luego repite también los pasos siguientes y, por haber cambiado código, al final los dos escáneres de la
   «Verificación final».
4. Si un paso se corta a mitad (bloque `inicio` sin `fin`), no lo arregles a mano: detente y repórtalo en
   `reporte.md` diciendo qué paso y en qué línea quedó el `inicio` huérfano.

Commit: si `git ls-files --error-unmatch .superpowers/minimax/req-portal-defectos/verificacion.txt` sale 0 (el
archivo está versionado), `git commit --only -- .superpowers/minimax/req-portal-defectos/verificacion.txt -m "Registra con verificar.sh los verdes de las tareas 3, 4 y 6 tras el cambio del contrato OpenAPI y el merge de develop"`.
Si sale distinto de 0, no hagas commit de él. Ningún otro archivo cambia en esta tarea.

Criterios de aceptación (verificables con el paso 4):
- Tras la línea `L0` hay exactamente un bloque nuevo `fin … exit=0` para cada una de las tareas 3, 4 y 6, con los
  comandos idénticos a los del plan.
- Ningún bloque abierto (cuentas de `inicio` y `fin` iguales).
- `git diff --stat HEAD` no muestra cambios fuera de `.superpowers/` (salvo que el paso 3 del manejo de fallos haya
  requerido un arreglo, que entonces tiene su propio commit).

## Verificación final

En local, solo los escáneres estáticos (livianos), cada uno con `bash $S/verificar.sh req-portal-defectos final '<comando>'`:
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

Ya están registrados en verde (`verificacion.txt:3627-3884`). **Solo se repiten si la Tarea 8 obligó a cambiar código.**

Lo pesado lo verifica el CI del PR en GitHub Actions (`ci.yml`: `./vendor/bin/pest` completo sobre MariaDB, Pint,
`phpstan analyse` completo; ver Diagnóstico 10 para lo que el CI no cubre del portal). El constructor **no** corre la
suite de Pest, PHPStan completo, `npx vitest run` sin archivos ni `npm run build`.

El PR lo abre el arquitecto **después** de que `claude-arquitecto.sh revisar req-portal-defectos` salga 0, contra
`buguenocesar92/hefesto-scaffold` (dueño confirmado con `git remote get-url origin` =
`git@github.com:buguenocesar92/hefesto-scaffold.git`). En ese momento completa `<N>` con el número del PR y registra
la evidencia final:
- `bash $S/verificar.sh req-portal-defectos final 'gh pr checks <N> --watch --fail-fast -R buguenocesar92/hefesto-scaffold'`
  → salida 0 con todos los checks en `pass` o `skipping` (un cancelado no cuenta como verde).

Al terminar: `git status --short` limpio.

Commits: uno local por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, **sin**
`Co-Authored-By` ni atribución a IA.

## Cambios al plan

- **Tarea 8 nueva** (re-plan del 10-dic): reemplaza la instrucción genérica «volver a correr los comandos» de las
  revisiones 6 y 7 por pasos numerados con el comando literal, `echo "salida=$?"`, una comprobación `awk`/`grep` de
  que los bloques quedaron, y qué hacer si alguno falla o se corta. Los comandos son **los mismos** de las Tareas 3, 4
  y 6: no cambia ningún criterio de aceptación.
- Estados «cumplida» anotados en las Tareas 1 a 7 para que el constructor no reescriba código aprobado.
- Diagnóstico 11 nuevo: por qué la evidencia está desfasada y por qué falló dos veces.
- La Verificación final aclara que los escáneres solo se repiten si la Tarea 8 obligó a tocar código.
- Tarea 2: se deja constancia de los dos casos extra de `CifrarRespuestasTest.php` (fallo de UPDATE), ya aceptados.

## Fuera de alcance

- Cualquier cambio de código en las Tareas 1 a 7 salvo el arreglo mínimo que exija un fallo real en la Tarea 8.
- Editar, reordenar o borrar líneas existentes de `verificacion.txt` (incluida la salida pegada de 3399-3434).
- El ARCOP completo (anonimizar `descripcion_original` y respuestas de un titular, deber de información, retención,
  clave propia del `ip_hash`): es otro carril. Tampoco se guarda aparte una versión anonimizada de `respuesta`.
- Registrar `respuesta` (en claro o cifrada) en logs, en `RequerimientoEvento`, en eventos de Laravel, en
  excepciones o en la salida de comandos. Ninguna tarea agrega un `Log::`, un evento ni un `report()` que la incluya.
- Qué hace el staff con un `nuevo_modulo` (hoy no abre rama: lo toma a mano); un destino por tenant para módulos
  nuevos es otro carril.
- Cambiar `contiene()` para el webhook o el sincronizador (siguen buscando en todos los tenants; Diagnóstico 8).
- La migración del portal a Inertia (R6b), el guard de cliente (U7), el job asíncrono del gatekeeper y cualquier
  pantalla nueva.
- Push, PR, merge o tag por parte del constructor: nada sale del worktree. El PR lo abre el arquitecto tras `revisar`.
- Tocar `.env`, `.env.*` o `.githooks`.
- Exportar o subir `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX_*`; anidar `carga-segura`.
- Tocar la skill `minimax-con-arquitecto-claude` o sus scripts, el plan sellado o `base.txt`.
- Usar docker (este plan no lo habilita), crear `.env`, escribir una APP_KEY en la línea de comandos, en el plan,
  en `verificacion.txt` o en logs.
- Correr suites completas en local (Pest sin archivos o por carpeta, `npx vitest run` sin archivos, PHPStan completo,
  `npm run build`) y agregar un job del portal al CI.
- Copiar `vendor/` desde una rama con otro `composer.lock`.
- Seguir las sugerencias BAJO de `universal-pattern-detector` (Command/Strategy/Builder): el plan decidió que no hay patrón.

## Crítica

Crítica: Opus solo lectura 1-dic, CAMBIOS → incorporados 1–9 (1: lista blanca por tenant, Tareas 3 y 4; 2:
`nuevo_modulo` reservado, Tarea 3; 3: `CifradoCast`, Tarea 1; 4: comando de recifrado, Tarea 2; 5: test con
`Crypt::decryptString` y distinto del texto, Tarea 1; 6: IDOR de la paginación, Tarea 6; 7: build que falla con un
login inválido, Tarea 7; 8: `pest.sh` con env-files sin root, GRANT acotado y `exit 1`, ya aplicado en el script; 9:
nada de `respuesta` en logs ni eventos, Fuera de alcance). Se sella con ARQ_CRITICA_PLAN=0 porque DeepSeek no tiene
saldo y Gemini todavía no critica en la skill.

Crítica Copilot 1-dic: OBJECIONES (5) sobre la versión `60ea4c5d` → incorporadas 2–5 y descartada 1:
- 1 (usar `Route::get(...)->name(...)`): **descartada**. `Route::name('x')->get(...)` es el estilo del archivo
  (`M/routes/portal.php:20-36`, todas las rutas del grupo) y es API válida de `RouteRegistrar`; el test de la
  Tarea 4 ya fija el nombre completo `requerimientos.portal.sistemas`.
- 2 (sin valores por defecto en la paginación): incorporada en el contrato y en `api-paginacion.test.ts` (Tarea 6).
- 3 (foco al `caption` y selector deshabilitado mientras carga): aserciones agregadas en las Tareas 6 y 5.
- 4 (`--revertir` sin cargar la tabla en memoria): por bloques dentro de una transacción con rollback (Tarea 2).
- 5 (la salida no debe contener el RUT ni el cifrado): aserciones agregadas en `CifrarRespuestasTest.php`.

Adaptado a la regla de 2-dic (sin docker ni suites locales; CI en GitHub). El contenido ya criticado (Opus CAMBIOS,
Copilot OBJECIONES incorporadas) no cambia. Re-plan del 10-dic: solo agrega la Tarea 8 (evidencia) por los ítems
[REPETIDO] de las revisiones 6 y 7; no toca contratos ni tests ya criticados.

PLAN_LISTO
