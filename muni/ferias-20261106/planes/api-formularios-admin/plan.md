# Plan: endpoints de administración de formularios (Sanctum + `ferias:formularios`) en la API de ferias

Objetivo: que el panel de venta-puestos cree, configure, abra/cierre/programe, cuente y vincule formularios de
inscripción **por HTTP**, con el MISMO validador PHP (`App\Ferias\ConfiguracionFormulario`) y la MISMA lógica que los
comandos artisan del plan `api-formulario-sin-feria`. Ningún navegador escribe `inscripciones_publicas/{id}`: la API
(cuenta de servicio) es la única que escribe. Este plan es la mitad backend; la pantalla va en `vp-panel-formularios`.

## Instrucciones al constructor

- **Precondición dura.** Trabajas en un worktree NUEVO de `ferias-api-graneros` que nace de la rama de integración
  con `api-formulario-sin-feria` YA mergeado. Antes de la Tarea 1:
  `test -f app/Ferias/ConfiguracionFormulario.php && test -f app/Console/Commands/FormularioVincular.php && test -f tests/Feature/Ferias/ComandosFormularioTest.php && grep -q "function crearEspejo" app/Ferias/Contratos/RepositorioFerias.php`.
  Después guarda la base: `git rev-parse HEAD > /tmp/claude-1000/api-formularios-admin.base` (la usa la Tarea 6).
  Si falla, DETENTE y reporta: este plan no se construye sin el anterior.
- Al empezar: `/home/cesar/Dev/scripts/sesion tomar . "api-formularios-admin"`; al terminar `sesion soltar .`.
- PHP 8.5, Laravel 13, `declare(strict_types=1);` en todo archivo nuevo, clases `final`, comentarios en español que
  explican el porqué, sin datos personales en registros, trazas ni respuestas (solo IDs, conteos y estados).
- Tests: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh formadmin <rutas>`.
- PHPStan nivel 8 COMPLETO, en contenedor:
  `imagen=$(docker inspect ferias-api-graneros-app-frankenphp --format "{{.Config.Image}}"); docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/var/www/html -v /home/cesar/Dev/muni/ferias-api-graneros/vendor:/var/www/html/vendor:ro -w /var/www/html --entrypoint php "$imagen" -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G`
- Pint: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh formadmin --pint`.
- Registra CADA verificación con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-formularios-admin <N|final> [--rojo] '<cmd>'`.
  En cada tarea: primero el test en ROJO registrado con `--rojo`, después lo mínimo, después el VERDE.
- Commits: uno por tarea, `git commit --only -- <rutas>` (archivos nuevos: `git add <rutas exactas>` antes), mensaje en
  español, convencional, con el porqué, **sin** `Co-Authored-By` ni atribución a IA. No hay dependencias nuevas de
  Composer; si creyeras necesitar una, detente (y la versión se comprobaría con `composer show`/`npm view`, nunca de memoria).
- No toques `phpstan.neon`, `config/cors.php`, `.env.example`, `tests/Feature/Ferias/ComandosFormularioTest.php`, los
  tests del plan `api-formulario-sin-feria` ni la skill del arquitecto. Los tests de este plan se copian TAL CUAL; si
  uno parece mal, detente y repórtalo.
- Los nombres globales de Pest (funciones y constantes) de este plan llevan sufijo `FormAdmin`/`FORM_ADMIN`: úsalos tal cual.

## Diagnóstico

Líneas de `feature/claude-api-integracion-20261106` (`/home/cesar/Dev/muni/.worktrees/api-integracion-20261106`);
tras el merge de `api-formulario-sin-feria` pueden desplazarse unas líneas.

- `routes/ferias.php:103-109`: grupo `['throttle:ferias-publico', 'auth:sanctum']` (auth/me, auth/logout). `:124-128`:
  `notificar-asignacion` suma `auth:sanctum` + `abilities:ferias:notify`. Es el patrón a seguir: límite previo por IP
  ANTES de buscar el token, luego Sanctum y la ability.
- `bootstrap/app.php:47-50`: `routes/ferias.php` va con grupo `api` y prefijo `api/v1` (sin sesión, sin CSRF).
  `bootstrap/app.php:156-157`: alias `abilities` = `CheckAbilities`, `ability` = `CheckForAnyAbility`.
- `app/Http/Controllers/Auth/ApiAuthenticationController.php:92-98`: abilities del token = `ferias:read` siempre +
  `ferias:notify` si el rol está en `ferias.roles_notificar_asignacion`. Un solo token por dispositivo (`ferias-web`,
  `:89-90`). El panel reutiliza ESE token para todos los alcances (`apiAuth.js` cachea uno por uid), así que la nueva
  ability tiene que salir en el mismo intercambio.
- `app/Models/FirebaseIdentity.php:18-51`: el principal de Sanctum; `firebase_uid` está en `$hidden` pero es legible
  como atributo. El rol y los permisos NO viven aquí: se releen de Firestore (`DirectorioUsuarios::buscar`).
- `app/Ferias/UsuarioOperativo.php:20-28,36-94`: NO lee `permisos` del documento `usuarios/{uid}`. El panel guarda los
  permisos granulares del admin en `permisos` (lista de ids; `venta-puestos/app/src/components/GestionUsuarios.jsx:76-104`,
  entre ellos `gestion_ferias` = «Crear, editar y eliminar ferias»). ADR-001 §2 exige autorizar por **permiso
  explícito**, no solo por rol ⇒ hay que leerlos.
- `app/Ferias/Firebase/DirectorioUsuariosFirestore.php:24-27`: construye con `UsuarioOperativo::desdeFirebase(...,
  tenantId: config('ferias.tenant_id'))` ⇒ un usuario de otro tenant ya vuelve `null`.
- `app/Ferias/Panel/RespuestaPanel.php:16-33`: envoltorio `{ok, codigo, mensaje}` con `Cache-Control: no-store`. Se reutiliza.
- `app/Http/Controllers/Ferias/PanelInscripcionController.php:63-72,129-148,164-178`: límite por funcionario con
  `RateLimiter::increment` (decisión sobre el valor devuelto, atómico) y traza `activity()->useLog('ferias')` con uid y
  rol, nunca datos de la persona; si la traza falla ⇒ 503 y no se hace la operación.
- `config/cors.php`: `allowed_methods` = `GET, POST, OPTIONS` ⇒ los endpoints de escritura son **POST** (sin PUT/PATCH,
  para no tocar CORS ni `DecisionSobreCorsTest`). `allowed_headers` incluye `Authorization` y `Content-Type`.
- Plan `api-formulario-sin-feria` (Tarea 5): la lógica de crear/configurar/estado/vincular/inscritos vive DENTRO de los
  comandos `app/Console/Commands/Formulario*.php`. Para reutilizarla sin duplicarla se extrae a un servicio y los
  comandos quedan como adaptadores de consola (su test `ComandosFormularioTest.php` no se toca y sigue verde).
- `RepositorioFerias` (tras `api-formulario-sin-feria`): `espejo`, `feria`, `crearEspejo`, `actualizarEspejo`,
  `estadosDeInscripciones`, `copiarInscripcion`, `contadorDeInscripciones`, `feriasPublicables` (`:213`, id+nombre).
  **No hay forma de listar los formularios sin feria** sin leer todos los espejos uno a uno ⇒ nuevo
  `formulariosSinFeria()` con `runQuery` filtrado (`FirestoreRest::runQuery`, `:1045`; patrón de paginación con guarda
  de cursor repetido en `feriasConEspejo`, `:797-830`). Filtro de igualdad en un solo campo: no requiere índice compuesto.
- `app/Jobs/GenerarExportacion.php:39`: patrón de job `ShouldQueue` + `ShouldBeUnique`; `QUEUE_CONNECTION=redis`.
  Vincular copia N inscripciones con 2–3 peticiones a Firestore cada una ⇒ puede superar el tiempo de una petición
  HTTP: se encola.

### Decisiones

1. **Ability nueva `ferias:formularios`**, emitida en el intercambio solo si `PermisoFormularios::permite($operador)`:
   `devs` activo, o `admin` activo con `gestion_ferias` en `permisos`. Además, CADA petición relee el usuario en
   Firestore (middleware `AutorizarFormularios`): quitar el permiso corta el acceso sin esperar a que venza el token.
2. **Rutas** bajo `api/v1/formularios`, todas con `throttle:ferias-publico` → `auth:sanctum` →
   `abilities:ferias:formularios` → `AutorizarFormularios` (relectura, tenant, query vacía, 60 peticiones/min por
   funcionario). Escrituras por POST.
3. **Servicio único** `App\Ferias\Formularios\GestionFormularios` que devuelve `ResultadoGestion`; lo usan los comandos
   y el controlador. Los textos de los comandos se conservan byte a byte.
4. **Validación en dos capas:** FormRequest para la forma del cuerpo (tipos, largos) y, en su `after()`,
   `ConfiguracionFormulario::desdeArreglo($cfg, estricto: true)`; los errores del validador van con prefijo
   `configuracion.` (ej. `configuracion.preguntas.0.id`). Respuesta 422 SIEMPRE con el envoltorio del panel:
   `{ok:false, codigo:"validacion", mensaje:"Revisa los campos marcados.", errores:{ruta: mensaje}}`.
5. **Vinculación encolada:** `POST /vinculacion` prevalida en línea (mismas reglas que el comando, sin escribir), con
   `simular:true` responde el conteo y no encola; sin simular marca el estado `en_curso` en caché y encola
   `VincularFormulario` (único por formulario). `GET /vinculacion` devuelve el estado. El resultado es solo conteos e
   IDs de inscripción en conflicto (identificadores aleatorios, no datos personales).
6. **Traza antes de escribir:** cada escritura deja `activity('ferias')` con `formulario`, `funcionario` (uid), `rol` y
   la acción; si la traza falla ⇒ 503 y no se escribe (patrón de `revelarRut`). Las lecturas no se trazan (no exponen
   datos de personas: solo configuración y conteos).
7. Respuestas: nunca datos de inscritos; `inscritos` devuelve conteos por estado.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, es una extracción de métodos a un servicio con dos clientes
  (consola y HTTP) y un mapeo de códigos a estados HTTP con un `match`; no hay variación de algoritmo ni jerarquía que
  justifique Strategy, Command o Facade más allá de lo que Laravel ya da (los comandos artisan ya son el Command del framework).

## Tarea 1: permisos del operador y ability `ferias:formularios` en el intercambio

Archivos:
- modificar `app/Ferias/UsuarioOperativo.php`
- crear `app/Ferias/Formularios/PermisoFormularios.php`
- modificar `app/Http/Controllers/Auth/ApiAuthenticationController.php` (solo el bloque de abilities, `:92-98`)
- crear `tests/Unit/Ferias/PermisoFormulariosTest.php`
- crear `tests/Feature/Sanctum/IntercambioFormulariosTest.php`

Contratos:

```php
// UsuarioOperativo: nuevo parámetro AL FINAL del constructor (los `new UsuarioOperativo(...)` existentes no cambian)
/** @param list<string> $permisos */
public array $permisos = [],
// desdeFirebase: $permisos = $documento['permisos'] ?? [];
//   no es arreglo ⇒ [] (falla cerrada: sin permisos, no perfil inválido);
//   se quedan solo los elementos string no vacíos tras trim, sin repetir, array_values.
public function tienePermiso(string $permiso): bool; // $this->activo && in_array($permiso, $this->permisos, true)

namespace App\Ferias\Formularios;

final class PermisoFormularios
{
    /** El permiso granular del panel que habilita formularios a un admin (GestionUsuarios.jsx). Un solo lugar. */
    public const PERMISO = 'gestion_ferias';

    public const ABILITY = 'ferias:formularios';

    public static function permite(UsuarioOperativo $u): bool; // devs activo, o admin con tienePermiso(PERMISO)
}
```

En el intercambio, después de `ferias:notify`: `if (PermisoFormularios::permite($operador)) { $abilities[] = PermisoFormularios::ABILITY; }`.

Test `tests/Unit/Ferias/PermisoFormulariosTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Formularios\PermisoFormularios;
use App\Ferias\UsuarioOperativo;

function operadorPermisoFormAdmin(string $rol, mixed $permisos, bool $activo = true): ?UsuarioOperativo
{
    return UsuarioOperativo::desdeFirebase('uid-p', [
        'uid' => 'uid-p', 'rol' => $rol, 'activo' => $activo, 'feriasAsignadas' => [],
        'puedeAutorizar' => false, 'tenantId' => 'municipio-graneros', 'permisos' => $permisos,
    ], 'municipio-graneros');
}

it('lee los permisos del documento, limpios y sin repetir', function () {
    $u = operadorPermisoFormAdmin('admin', [' gestion_ferias ', 'gestion_ferias', '', 7, 'ventas']);

    expect($u)->not->toBeNull()
        ->and($u->permisos)->toBe(['gestion_ferias', 'ventas'])
        ->and($u->tienePermiso('ventas'))->toBeTrue()
        ->and($u->tienePermiso('historial'))->toBeFalse();
});

it('permisos que no son lista dejan el perfil válido y sin permisos', function () {
    $u = operadorPermisoFormAdmin('admin', 'gestion_ferias');

    expect($u)->not->toBeNull()->and($u->permisos)->toBe([]);
});

it('sin la clave permisos no hay permisos', function () {
    $u = UsuarioOperativo::desdeFirebase('uid-p', ['uid' => 'uid-p', 'rol' => 'admin', 'activo' => true]);

    expect($u?->permisos)->toBe([]);
});

it('devs siempre; admin solo con gestion_ferias; nadie inactivo; otros roles nunca', function (string $rol, array $permisos, bool $activo, bool $esperado) {
    $u = operadorPermisoFormAdmin($rol, $permisos, $activo);

    expect(PermisoFormularios::permite($u))->toBe($esperado);
})->with([
    'devs sin permisos' => ['devs', [], true, true],
    'admin con gestion_ferias' => ['admin', ['gestion_ferias'], true, true],
    'admin sin gestion_ferias' => ['admin', ['ventas', 'historial'], true, false],
    'admin inactivo' => ['admin', ['gestion_ferias'], false, false],
    'devs inactivo' => ['devs', [], false, false],
    'vendedor con gestion_ferias' => ['vendedor', ['gestion_ferias'], true, false],
    'alcalde con gestion_ferias' => ['alcalde', ['gestion_ferias'], true, false],
]);
```

Test `tests/Feature/Sanctum/IntercambioFormulariosTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Contratos\DirectorioUsuarios;
use App\Ferias\Contratos\VerificadorIdTokenConClaims;
use App\Ferias\UsuarioOperativo;
use App\Models\FirebaseIdentity;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\Fakes\DirectorioUsuariosFalso;
use Tests\Fakes\IdTokenConClaimsFalso;

uses(RefreshDatabase::class);

function claimsIntercambioFormAdmin(string $uid): array
{
    return [
        'sub' => $uid, 'iss' => 'https://securetoken.google.com/ferias-graneros', 'aud' => 'ferias-graneros',
        'iat' => now()->timestamp, 'exp' => now()->addHour()->timestamp, 'auth_time' => now()->timestamp,
        'firebase' => ['sign_in_second_factor' => 'phone'],
    ];
}

beforeEach(function () {
    config()->set('ferias.project_id', 'ferias-graneros');
    config()->set('ferias.exigir_mfa_api', true);
    config()->set('ferias.roles_api', ['devs', 'admin', 'vendedor']);
    config()->set('ferias.roles_notificar_asignacion', ['devs', 'admin']);

    $usuarios = [
        'uid-devs' => new UsuarioOperativo('uid-devs', 'devs', true, [], true, 'municipio-graneros', null, []),
        'uid-admin-con' => new UsuarioOperativo('uid-admin-con', 'admin', true, [], true, 'municipio-graneros', null, ['gestion_ferias']),
        'uid-admin-sin' => new UsuarioOperativo('uid-admin-sin', 'admin', true, [], true, 'municipio-graneros', null, ['ventas']),
        'uid-vendedor' => new UsuarioOperativo('uid-vendedor', 'vendedor', true, ['f1'], false, 'municipio-graneros', null, ['gestion_ferias']),
    ];
    app()->instance(DirectorioUsuarios::class, new DirectorioUsuariosFalso($usuarios));

    $tokens = [];
    foreach (array_keys($usuarios) as $uid) {
        $tokens['tok-'.$uid] = claimsIntercambioFormAdmin($uid);
        FirebaseIdentity::create(['firebase_project_id' => 'ferias-graneros', 'firebase_uid' => $uid, 'active' => true]);
    }
    app()->instance(VerificadorIdTokenConClaims::class, new IdTokenConClaimsFalso($tokens));
});

it('emite ferias:formularios solo a devs y al admin con gestion_ferias', function (string $uid, bool $conAbility) {
    $abilities = $this->postJson('/api/v1/auth/exchange', ['firebaseIdToken' => 'tok-'.$uid])
        ->assertOk()
        ->json('abilities');

    expect($abilities)->toContain('ferias:read');
    $conAbility
        ? expect($abilities)->toContain('ferias:formularios')
        : expect($abilities)->not->toContain('ferias:formularios');
})->with([
    ['uid-devs', true],
    ['uid-admin-con', true],
    ['uid-admin-sin', false],
    ['uid-vendedor', false],
]);
```

Comando: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh formadmin tests/Unit/Ferias/PermisoFormulariosTest.php tests/Feature/Sanctum/IntercambioFormulariosTest.php tests/Unit/Ferias/UsuarioOperativoTest.php tests/Feature/Sanctum/ApiTokenExchangeTest.php`
Salida esperada: rojo antes (clase inexistente / ability ausente); verde después, 0 fallos (los dos tests existentes siguen verdes).
Criterios: commit `feat(ferias): el intercambio emite ferias:formularios por permiso explícito`.

## Tarea 2: servicio `GestionFormularios`, `ResultadoGestion` y `formulariosSinFeria()`

Archivos:
- crear `app/Ferias/Formularios/ResultadoGestion.php`, `app/Ferias/Formularios/GestionFormularios.php`
- modificar `app/Ferias/Contratos/RepositorioFerias.php`, `app/Ferias/Firebase/FirestoreRest.php`,
  `tests/Fakes/RepositorioFeriasEnMemoria.php`
- modificar `app/Console/Commands/FormularioCrear.php`, `FormularioConfigurar.php`, `FormularioEstado.php`,
  `FormularioVincular.php`, `FormularioInscritos.php` (pasan a delegar en el servicio)
- crear `tests/Unit/Ferias/GestionFormulariosTest.php`, `tests/Unit/Ferias/FirestoreRestFormulariosSinFeriaTest.php`

Contratos:

```php
namespace App\Ferias\Formularios;

final readonly class ResultadoGestion
{
    /** @param array<string, mixed> $datos */
    private function __construct(public bool $ok, public string $codigo, public string $mensaje, public array $datos) {}

    /** @param array<string, mixed> $datos */
    public static function exito(array $datos = [], string $mensaje = ''): self;   // ok=true, codigo='ok'
    /** @param array<string, mixed> $datos */
    public static function fallo(string $codigo, string $mensaje, array $datos = []): self;
}

final class GestionFormularios
{
    public function __construct(private readonly RepositorioFerias $repo) {}

    /** datos.formularios: list<array{id,nombre,abierta,vinculadoA,abreEn,cierraEn,maxInscripciones,ventana}> ordenada por mb_strtolower(nombre) con strcmp y, a igualdad, por id */
    public function listar(): ResultadoGestion;
    /** datos.formulario: {id, nombre, abierta, vinculadoA, url, configuracion: aEspejo(), tieneInscripciones: bool} */
    public function ver(string $formId): ResultadoGestion;
    /** datos: {id, url} (url = "<base>/inscripcion/<id>" o "/inscripcion/<id>" sin base) */
    public function crear(string $nombre, bool $abrir, ?ConfiguracionFormulario $config): ResultadoGestion;
    /** fallo 'cambios_incompatibles' con datos.cambios: list<string> */
    public function configurar(string $formId, ConfiguracionFormulario $nueva): ResultadoGestion;
    public function cambiarEstado(string $formId, bool $abrir): ResultadoGestion;
    /** datos: {total, porEstado: array<string,int> (ordenado por clave; '' ⇒ 'sin_estado'), confirmadas, cupo: {usados,max}|null} */
    public function inscritos(string $formId): ResultadoGestion;
    /** valida sin escribir; datos.aCopiar: int */
    public function prevalidarVinculo(string $formId, string $feriaId): ResultadoGestion;
    /** marca y copia (lógica actual del comando); datos: {copiadas, yaCopiadas, conflictos, sinOrigen, idsEnConflicto: list<string>}; ok=false 'conflictos' si conflictos>0 */
    public function vincular(string $formId, string $feriaId): ResultadoGestion;
}

// RepositorioFerias
/**
 * Los espejos con sinFeria === true, todas las páginas. NO filtra tenant: lo hace quien llama.
 * @return list<array{id: string, campos: array<string, mixed>}>
 */
public function formulariosSinFeria(): array;
```

Reglas del servicio (lo no dicho, igual que los comandos de hoy):
- Códigos de fallo y mensajes exactos: `config_tenant` = `FERIAS_TENANT_ID no está configurado.`; `id_invalido` =
  `Identificador inválido.`; `no_existe` = `No existe un formulario con ese identificador.` (también para otro tenant
  o espejo sin `sinFeria` en `listar`/`ver`; mismo mensaje: no se distingue qué existe); `nombre_invalido` =
  `El nombre debe tener entre 3 y 120 caracteres.`; `vinculado` = `Este formulario ya está vinculado a una feria y no se puede abrir.`;
  `cambios_incompatibles` = `Hay inscripciones: esos cambios dejarían respuestas sin sentido.`; `destino_invalido` =
  el mensaje que hoy imprime el comando para cada caso de destino/origen; `conflictos` =
  `Algunas inscripciones ya existían en la feria con otros datos y no se copiaron.`; `servicio` =
  `No se pudo hablar con Firestore.`; `sin_id` = el mensaje actual del comando al agotar los 3 intentos de ID.
  Si un texto ya existe en el comando, se MUEVE tal cual al servicio; el comando imprime `$resultado->mensaje` (y sus
  líneas de conteo con el mismo formato de hoy) y sale `0` si `ok`, `1` si no. Toda excepción del repositorio se
  captura en el servicio ⇒ `servicio`.
- `listar()`: `formulariosSinFeria()` filtrado con `FormularioSinFeria::delTenant($campos)`; `ventana` =
  `ConfiguracionFormulario::desdeArreglo($campos)[0]?->estadoVentana(now())` o `'invalida'` si la config del espejo no
  valida; `abreEn`/`cierraEn` como texto ISO UTC (`aEspejo()`), `maxInscripciones` int|null, `vinculadoA` string|null.
- `ver()`: `espejo()`; null, sin `sinFeria === true` o de otro tenant ⇒ `no_existe`. `tieneInscripciones` =
  `estadosDeInscripciones($id) !== []`. `configuracion` = `aEspejo()` de la config leída (si no valida ⇒ `aEspejo()` de
  `desdeArreglo([])` y `datos.formulario.configuracionInvalida = true`).
- `configurar()`/`cambiarEstado()`/`inscritos()`/`vincular()`/`prevalidarVinculo()`: mismas comprobaciones de los comandos
  (ID válido, espejo existe y es del tenant, `vinculadoA` impide abrir, orden de validación de vincular idéntico).

`FirestoreRest::formulariosSinFeria()`: bucle de páginas con
`runQuery('inscripciones_publicas', [['campo' => 'sinFeria', 'op' => 'EQUAL', 'valor' => true]], [], null, $cursor)`,
sin repetir ids, con la misma guarda de cursor repetido que `feriasConEspejo` (`RuntimeException`). Doble en memoria:
recorre `$espejos` y devuelve `['id' => $id, 'campos' => $doc]` de los que tienen `sinFeria === true`, ordenados por id.

Test `tests/Unit/Ferias/FirestoreRestFormulariosSinFeriaTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Firebase\FirestoreRest;
use Illuminate\Support\Facades\Http;
use Tests\Fakes\RepositorioFeriasEnMemoria;
use Tests\TestCase;

uses(TestCase::class);

const PROYECTO_FORM_ADMIN = 'demo-ferias-formadmin';

beforeEach(function () {
    config()->set('ferias.project_id', PROYECTO_FORM_ADMIN);
    config()->set('ferias.emulador_host', '127.0.0.1:8181');
});

function docFormAdmin(string $id, array $campos): array
{
    return ['document' => [
        'name' => 'projects/'.PROYECTO_FORM_ADMIN.'/databases/(default)/documents/inscripciones_publicas/'.$id,
        'fields' => $campos,
    ]];
}

it('consulta los espejos con sinFeria igual a true y devuelve id y campos', function () {
    Http::fake(['*' => Http::response([
        docFormAdmin('Form1', ['nombre' => ['stringValue' => 'Navidad'], 'sinFeria' => ['booleanValue' => true]]),
    ], 200)]);

    $formularios = (new FirestoreRest)->formulariosSinFeria();

    $cuerpo = collect(Http::recorded())
        ->map(fn (array $par): array => $par[0]->data())
        ->first(fn (array $d): bool => isset($d['structuredQuery']));

    expect($cuerpo['structuredQuery']['from'])->toBe([['collectionId' => 'inscripciones_publicas']])
        ->and($cuerpo['structuredQuery']['where']['fieldFilter']['field'])->toBe(['fieldPath' => 'sinFeria'])
        ->and($cuerpo['structuredQuery']['where']['fieldFilter']['value'])->toBe(['booleanValue' => true])
        ->and($formularios)->toHaveCount(1)
        ->and($formularios[0]['id'])->toBe('Form1')
        ->and($formularios[0]['campos']['nombre'])->toBe('Navidad');
});

it('un error de Firestore lanza', function () {
    Http::fake(['*' => Http::response(['error' => ['status' => 'UNAVAILABLE']], 503)]);

    expect(fn () => (new FirestoreRest)->formulariosSinFeria())->toThrow(RuntimeException::class);
});

it('el doble en memoria devuelve solo los sinFeria, ordenados por id', function () {
    $repo = new RepositorioFeriasEnMemoria;
    $repo->espejos = [
        'b-form' => ['nombre' => 'B', 'sinFeria' => true],
        'feria-normal' => ['nombre' => 'N', 'abierta' => true],
        'a-form' => ['nombre' => 'A', 'sinFeria' => true],
        'falso' => ['nombre' => 'F', 'sinFeria' => 'true'],
    ];

    expect(array_column($repo->formulariosSinFeria(), 'id'))->toBe(['a-form', 'b-form']);
});
```

Si la respuesta de `runQuery` del emulador en `RepositorioFeriasConsultaTest` usa otra forma (por ejemplo `['results' => [...]]`
en el fake), adapta SOLO la forma del `Http::response` del primer test a la que usa ese archivo, sin cambiar las aserciones.

Test `tests/Unit/Ferias/GestionFormulariosTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\ConfiguracionFormulario;
use App\Ferias\Formularios\GestionFormularios;
use Carbon\CarbonImmutable;
use Tests\Fakes\RepositorioFeriasEnMemoria;
use Tests\TestCase;

uses(TestCase::class);

const FORM_ADMIN_A = 'FormAdminA0000000000';
const FORM_ADMIN_B = 'FormAdminB0000000000';

beforeEach(function () {
    config()->set('ferias.tenant_id', 'municipio-graneros');
    config()->set('sitio.ferias.url_formulario', 'https://ferias.example.gob');
    $this->repo = new RepositorioFeriasEnMemoria;
    $this->gestion = new GestionFormularios($this->repo);
    CarbonImmutable::setTestNow('2026-11-10T12:00:00Z');
});

afterEach(fn () => CarbonImmutable::setTestNow());

function espejoGestionFormAdmin(RepositorioFeriasEnMemoria $repo, string $id, array $extra = []): void
{
    $repo->espejos[$id] = array_merge([
        'nombre' => 'Formulario '.$id, 'abierta' => false, 'sinFeria' => true,
        'tenantId' => 'municipio-graneros', 'municipioId' => 'municipio-graneros',
    ], $extra);
}

it('lista solo los formularios sin feria del tenant, con ventana y cupo', function () {
    espejoGestionFormAdmin($this->repo, FORM_ADMIN_B, ['nombre' => 'Zeta', 'abierta' => true,
        'abreEn' => '2026-11-11T12:00:00+00:00', 'maxInscripciones' => 50]);
    espejoGestionFormAdmin($this->repo, FORM_ADMIN_A, ['nombre' => 'alfa']);
    espejoGestionFormAdmin($this->repo, 'OtroTenant0000000000', ['tenantId' => 'otro', 'municipioId' => 'otro']);
    $this->repo->espejos['feria-normal'] = ['nombre' => 'Normal', 'abierta' => true, 'tenantId' => 'municipio-graneros'];

    $r = $this->gestion->listar();

    expect($r->ok)->toBeTrue()
        ->and(array_column($r->datos['formularios'], 'id'))->toBe([FORM_ADMIN_A, FORM_ADMIN_B])
        ->and($r->datos['formularios'][1])->toMatchArray([
            'nombre' => 'Zeta', 'abierta' => true, 'vinculadoA' => null, 'maxInscripciones' => 50, 'ventana' => 'antes',
        ])
        ->and($r->datos['formularios'][0]['ventana'])->toBe('abierta');
});

it('ver devuelve la configuración normalizada y si hay inscripciones; otro tenant es no_existe', function () {
    espejoGestionFormAdmin($this->repo, FORM_ADMIN_A, ['preguntas' => [
        ['id' => 'turno', 'etiqueta' => 'Turno', 'tipo' => 'seleccion', 'obligatoria' => true, 'opciones' => ['Mañana', 'Tarde']],
    ]]);
    $this->repo->inscripciones[FORM_ADMIN_A] = ['aaaaaaaaaaaaaaaaaaa1' => ['estado' => 'pendiente']];
    espejoGestionFormAdmin($this->repo, FORM_ADMIN_B, ['tenantId' => 'otro', 'municipioId' => 'otro']);

    $r = $this->gestion->ver(FORM_ADMIN_A);

    expect($r->ok)->toBeTrue()
        ->and($r->datos['formulario']['tieneInscripciones'])->toBeTrue()
        ->and($r->datos['formulario']['url'])->toBe('https://ferias.example.gob/inscripcion/'.FORM_ADMIN_A)
        ->and($r->datos['formulario']['configuracion']['preguntas'][0]['id'])->toBe('turno')
        ->and($r->datos['formulario']['configuracion']['comunasExcluidas'])->toBe(['06106'])
        ->and($this->gestion->ver(FORM_ADMIN_B)->codigo)->toBe('no_existe')
        ->and($this->gestion->ver('../x')->codigo)->toBe('id_invalido')
        ->and($this->gestion->ver('NoExiste000000000000')->codigo)->toBe('no_existe');
});

it('crear escribe el espejo y devuelve id y url; nombre inválido no escribe', function () {
    [$config] = ConfiguracionFormulario::desdeArreglo(['maxInscripciones' => 10], estricto: true);

    $r = $this->gestion->crear('  Feria Navideña  ', true, $config);

    expect($r->ok)->toBeTrue()
        ->and($r->datos['id'])->toMatch('/^[A-Za-z0-9]{20}$/')
        ->and($r->datos['url'])->toBe('https://ferias.example.gob/inscripcion/'.$r->datos['id'])
        ->and($this->repo->espejos[$r->datos['id']])->toMatchArray([
            'nombre' => 'Feria Navideña', 'abierta' => true, 'sinFeria' => true, 'maxInscripciones' => 10,
        ]);

    $antes = count($this->repo->espejos);
    expect($this->gestion->crear('ab', false, null)->codigo)->toBe('nombre_invalido')
        ->and(count($this->repo->espejos))->toBe($antes);
});

it('configurar protege lo respondido y acepta cambios compatibles', function () {
    espejoGestionFormAdmin($this->repo, FORM_ADMIN_A, ['preguntas' => [
        ['id' => 'turno', 'etiqueta' => 'Turno', 'tipo' => 'seleccion', 'obligatoria' => false, 'opciones' => ['Mañana', 'Tarde']],
    ]]);
    $this->repo->inscripciones[FORM_ADMIN_A] = ['aaaaaaaaaaaaaaaaaaa1' => ['estado' => 'pendiente']];

    [$quita] = ConfiguracionFormulario::desdeArreglo(['preguntas' => []], estricto: true);
    $r = $this->gestion->configurar(FORM_ADMIN_A, $quita);
    expect($r->ok)->toBeFalse()
        ->and($r->codigo)->toBe('cambios_incompatibles')
        ->and($r->datos['cambios'])->toBe(['turno: se eliminó'])
        ->and($this->repo->espejos[FORM_ADMIN_A]['preguntas'])->toHaveCount(1);

    [$ventana] = ConfiguracionFormulario::desdeArreglo([
        'preguntas' => [['id' => 'turno', 'etiqueta' => 'Turno', 'tipo' => 'seleccion', 'opciones' => ['Mañana', 'Tarde', 'Noche']]],
        'cierraEn' => '2026-11-20T23:59:00-03:00',
    ], estricto: true);
    expect($this->gestion->configurar(FORM_ADMIN_A, $ventana)->ok)->toBeTrue()
        ->and($this->repo->espejos[FORM_ADMIN_A]['cierraEn'])->toBe('2026-11-21T02:59:00+00:00')
        ->and($this->repo->espejos[FORM_ADMIN_A]['preguntas'][0]['opciones'])->toBe(['Mañana', 'Tarde', 'Noche']);
});

it('cambiarEstado abre y cierra, y no abre un formulario vinculado', function () {
    espejoGestionFormAdmin($this->repo, FORM_ADMIN_A);
    espejoGestionFormAdmin($this->repo, FORM_ADMIN_B, ['vinculadoA' => 'feria-x']);

    expect($this->gestion->cambiarEstado(FORM_ADMIN_A, true)->ok)->toBeTrue()
        ->and($this->repo->espejos[FORM_ADMIN_A]['abierta'])->toBeTrue()
        ->and($this->gestion->cambiarEstado(FORM_ADMIN_B, true)->codigo)->toBe('vinculado')
        ->and($this->repo->espejos[FORM_ADMIN_B]['abierta'])->toBeFalse()
        ->and($this->gestion->cambiarEstado(FORM_ADMIN_B, false)->ok)->toBeTrue();
});

it('inscritos cuenta por estado, confirmadas y cupo, sin datos personales', function () {
    espejoGestionFormAdmin($this->repo, FORM_ADMIN_A, ['maxInscripciones' => 100]);
    $this->repo->inscripciones[FORM_ADMIN_A] = [
        'aaaaaaaaaaaaaaaaaaa1' => ['estado' => 'pendiente', 'email' => 'ana@correo.cl'],
        'aaaaaaaaaaaaaaaaaaa2' => ['estado' => 'por_confirmar', 'email' => 'b@correo.cl'],
        'aaaaaaaaaaaaaaaaaaa3' => ['estado' => 'asignado'],
    ];
    $this->repo->contadores[FORM_ADMIN_A] = 3;

    $r = $this->gestion->inscritos(FORM_ADMIN_A);

    expect($r->datos)->toBe([
        'total' => 3,
        'porEstado' => ['asignado' => 1, 'pendiente' => 1, 'por_confirmar' => 1],
        'confirmadas' => 2,
        'cupo' => ['usados' => 3, 'max' => 100],
    ])->and(json_encode($r->datos))->not->toContain('@correo.cl');
});

it('prevalidar no escribe y vincular copia, marca y reporta conflictos', function () {
    espejoGestionFormAdmin($this->repo, FORM_ADMIN_A, ['abierta' => true]);
    $this->repo->definirFeria('feria-destino', ['activa' => true, 'municipioId' => 'municipio-graneros']);
    $this->repo->inscripciones[FORM_ADMIN_A] = [
        'aaaaaaaaaaaaaaaaaaa1' => ['estado' => 'pendiente'],
        'aaaaaaaaaaaaaaaaaaa2' => ['estado' => 'pendiente', 'email' => 'x@correo.cl'],
    ];
    $this->repo->inscripciones['feria-destino'] = ['aaaaaaaaaaaaaaaaaaa2' => ['estado' => 'pendiente', 'email' => 'otra@correo.cl']];

    $pre = $this->gestion->prevalidarVinculo(FORM_ADMIN_A, 'feria-destino');
    expect($pre->ok)->toBeTrue()
        ->and($pre->datos['aCopiar'])->toBe(2)
        ->and($this->repo->espejos[FORM_ADMIN_A])->not->toHaveKey('vinculadoA')
        ->and($this->gestion->prevalidarVinculo(FORM_ADMIN_A, 'no-existe')->ok)->toBeFalse();

    $r = $this->gestion->vincular(FORM_ADMIN_A, 'feria-destino');
    expect($r->ok)->toBeFalse()
        ->and($r->codigo)->toBe('conflictos')
        ->and($r->datos)->toMatchArray(['copiadas' => 1, 'yaCopiadas' => 0, 'conflictos' => 1, 'sinOrigen' => 0,
            'idsEnConflicto' => ['aaaaaaaaaaaaaaaaaaa2']])
        ->and($this->repo->espejos[FORM_ADMIN_A]['abierta'])->toBeFalse()
        ->and($this->repo->espejos[FORM_ADMIN_A]['vinculadoA'])->toBe('feria-destino');
});

it('sin tenant configurado todo falla con config_tenant', function () {
    config()->set('ferias.tenant_id', '');

    expect($this->gestion->listar()->codigo)->toBe('config_tenant')
        ->and($this->gestion->ver(FORM_ADMIN_A)->codigo)->toBe('config_tenant');
});
```

Comando: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh formadmin tests/Unit/Ferias/GestionFormulariosTest.php tests/Unit/Ferias/FirestoreRestFormulariosSinFeriaTest.php tests/Feature/Ferias/ComandosFormularioTest.php`
Salida esperada: rojo antes (clases/método inexistentes); verde después, 0 fallos. `ComandosFormularioTest.php` verde
SIN modificarlo (`git diff --exit-code -- tests/Feature/Ferias/ComandosFormularioTest.php`, regístralo también).
Criterios: los cinco comandos ya no llaman directamente a `RepositorioFerias` (`grep -L "RepositorioFerias" app/Console/Commands/Formulario*.php` lista los cinco); commit
`refactor(ferias): la gestión de formularios vive en un servicio que comparten consola y API`.

## Tarea 3: middleware `AutorizarFormularios`, rutas y endpoints de lectura

Archivos:
- crear `app/Http/Middleware/AutorizarFormularios.php`
- crear `app/Http/Controllers/Ferias/FormularioAdminController.php` (lecturas en esta tarea)
- modificar `routes/ferias.php` (bloque nuevo al final, con comentario del porqué)
- modificar `tests/Feature/Ferias/RutasIntegradasTest.php`: SOLO añadir al dataset de `conserva las rutas de producción y suma las nuevas` las nueve rutas nuevas (ninguna otra línea)
- crear `tests/Feature/Ferias/FormulariosAdminLecturaTest.php`

Rutas (todas en `routes/ferias.php`, prefijo efectivo `api/v1`):

```php
Route::middleware(['throttle:ferias-publico', 'auth:sanctum', 'abilities:ferias:formularios', AutorizarFormularios::class])
    ->prefix('formularios')
    ->name('ferias.formularios.')
    ->group(function (): void {
        Route::get('/', [FormularioAdminController::class, 'index'])->name('index');
        Route::post('/', [FormularioAdminController::class, 'store'])->name('store');
        Route::get('/destinos', [FormularioAdminController::class, 'destinos'])->name('destinos');
        Route::get('/{formId}', [FormularioAdminController::class, 'show'])->name('show');
        Route::post('/{formId}/configuracion', [FormularioAdminController::class, 'configurar'])->name('configurar');
        Route::post('/{formId}/estado', [FormularioAdminController::class, 'estado'])->name('estado');
        Route::get('/{formId}/inscritos', [FormularioAdminController::class, 'inscritos'])->name('inscritos');
        Route::post('/{formId}/vinculacion', [FormularioAdminController::class, 'vincular'])->name('vincular');
        Route::get('/{formId}/vinculacion', [FormularioAdminController::class, 'vinculacion'])->name('vinculacion');
    });
```

Con `->where('formId', '[A-Za-z0-9_-]{1,64}')` en cada ruta con `{formId}`. `/destinos` va ANTES de `/{formId}`. En esta
tarea `store`, `configurar`, `estado` y `vincular` existen y responden `501` con
`RespuestaPanel::error(501, 'no_implementado', 'Todavía no disponible.')` (la Tarea 4 los completa); `vinculacion` también es de la Tarea 4.

Middleware `AutorizarFormularios::handle(Request $peticion, Closure $siguiente): Response`, en este orden:
1. `$peticion->query() !== []` ⇒ 422 `validacion` `Los datos van en el cuerpo de la petición, no en la URL.`
2. `$peticion->user()` no es `FirebaseIdentity` ⇒ 401 `no_autorizado` `No pudimos verificar tu sesión. Vuelve a entrar e intenta de nuevo.`
3. `config('ferias.tenant_id')` vacío ⇒ 503 `servicio` `El servicio no está disponible. Intenta en unos minutos.`
4. `DirectorioUsuarios::buscar((string) $identidad->firebase_uid)`; excepción ⇒ 503 `servicio` (mismo texto).
5. `null` o `! PermisoFormularios::permite($op)` ⇒ 403 `sin_permiso` `No tienes permiso para gestionar formularios.`
6. `RateLimiter::increment('ferias:formularios:'.hash_hmac('sha256', $op->uid, (string) config('app.key')), 60) > 60`
   ⇒ 429 `limite` `Demasiadas solicitudes. Espera un momento e intenta de nuevo.` con `Retry-After`.
7. `$peticion->attributes->set('operadorFormularios', $op)` y sigue.

Controlador (lecturas): `index` ⇒ `listar()`; `show($formId)` ⇒ `ver()`; `inscritos($formId)` ⇒ `inscritos()`;
`destinos` ⇒ `{ok, ferias: feriasPublicables()}` tal cual (`{id, nombre}`), sin leer cada feria (serían N lecturas):
la pertenencia al tenant la vuelve a comprobar `prevalidarVinculo` antes de escribir. Excepción ⇒ 503 `servicio`.
Mapeo único `private function responder(ResultadoGestion $r, int $estadoOk = 200): JsonResponse` con
`match ($r->codigo)`: `id_invalido`, `nombre_invalido`, `destino_invalido` ⇒ 422; `no_existe` ⇒ 404; `vinculado`,
`cambios_incompatibles`, `conflictos`, `en_curso` ⇒ 409; `config_tenant`, `servicio`, `sin_id` ⇒ 503; otro ⇒ 500.
Éxito ⇒ `RespuestaPanel::ok($r->datos, $estadoOk)`; fallo ⇒ envoltorio de error + `$r->datos` (ej. `cambios`) mezclados.

Test `tests/Feature/Ferias/FormulariosAdminLecturaTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Contratos\DirectorioUsuarios;
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\UsuarioOperativo;
use App\Models\FirebaseIdentity;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\Fakes\DirectorioUsuariosFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;

uses(RefreshDatabase::class);

const FORM_ADMIN_LECTURA = 'FormLectura000000000';

function tokenLecturaFormAdmin(string $uid, array $abilities = ['ferias:read', 'ferias:formularios']): string
{
    $identidad = FirebaseIdentity::create(['firebase_project_id' => 'ferias-graneros', 'firebase_uid' => $uid, 'active' => true]);

    return $identidad->createToken('ferias-web', $abilities, now()->addHour())->plainTextToken;
}

function repoLecturaFormAdmin(): RepositorioFeriasEnMemoria
{
    /** @var RepositorioFeriasEnMemoria $repo */
    $repo = app(RepositorioFerias::class);

    return $repo;
}

beforeEach(function () {
    config()->set('ferias.project_id', 'ferias-graneros');
    config()->set('ferias.tenant_id', 'municipio-graneros');
    config()->set('sitio.ferias.url_formulario', 'https://ferias.example.gob');
    app()->instance(RepositorioFerias::class, new RepositorioFeriasEnMemoria);
    app()->instance(DirectorioUsuarios::class, new DirectorioUsuariosFalso([
        'uid-devs' => new UsuarioOperativo('uid-devs', 'devs', true, [], true, 'municipio-graneros', null, []),
        'uid-admin-sin' => new UsuarioOperativo('uid-admin-sin', 'admin', true, [], true, 'municipio-graneros', null, ['ventas']),
    ]));
    repoLecturaFormAdmin()->espejos[FORM_ADMIN_LECTURA] = [
        'nombre' => 'Navidad', 'abierta' => true, 'sinFeria' => true,
        'tenantId' => 'municipio-graneros', 'municipioId' => 'municipio-graneros', 'maxInscripciones' => 20,
    ];
    repoLecturaFormAdmin()->inscripciones[FORM_ADMIN_LECTURA] = [
        'aaaaaaaaaaaaaaaaaaa1' => ['estado' => 'pendiente', 'nombrePersona' => 'Ana Pérez', 'email' => 'ana@correo.cl'],
    ];
    repoLecturaFormAdmin()->contadores[FORM_ADMIN_LECTURA] = 1;
});

it('lista, muestra y cuenta con no-store y sin datos personales', function () {
    $token = tokenLecturaFormAdmin('uid-devs');

    $lista = $this->withToken($token)->getJson('/api/v1/formularios')->assertOk()->assertHeader('Cache-Control', 'no-store, private');
    expect($lista->json('ok'))->toBeTrue()->and($lista->json('formularios.0.id'))->toBe(FORM_ADMIN_LECTURA);

    $this->withToken($token)->getJson('/api/v1/formularios/'.FORM_ADMIN_LECTURA)
        ->assertOk()
        ->assertJsonPath('formulario.nombre', 'Navidad')
        ->assertJsonPath('formulario.tieneInscripciones', true)
        ->assertJsonPath('formulario.configuracion.maxInscripciones', 20);

    $conteo = $this->withToken($token)->getJson('/api/v1/formularios/'.FORM_ADMIN_LECTURA.'/inscritos')
        ->assertOk()
        ->assertJsonPath('total', 1)
        ->assertJsonPath('cupo.usados', 1);
    expect($conteo->getContent())->not->toContain('Ana')->not->toContain('@correo.cl');
});

it('sin token 401; sin la ability 403; admin sin gestion_ferias 403', function () {
    $this->getJson('/api/v1/formularios')->assertUnauthorized();

    $sinAbility = tokenLecturaFormAdmin('uid-devs', ['ferias:read']);
    $this->withToken($sinAbility)->getJson('/api/v1/formularios')->assertForbidden();

    app('auth')->forgetGuards();
    $adminSin = tokenLecturaFormAdmin('uid-admin-sin');
    $this->withToken($adminSin)->getJson('/api/v1/formularios')
        ->assertForbidden()
        ->assertJsonPath('codigo', 'sin_permiso');
});

it('si al usuario le quitan el permiso, el token deja de servir en la siguiente petición', function () {
    $token = tokenLecturaFormAdmin('uid-devs');
    $this->withToken($token)->getJson('/api/v1/formularios')->assertOk();

    app()->instance(DirectorioUsuarios::class, new DirectorioUsuariosFalso([
        'uid-devs' => new UsuarioOperativo('uid-devs', 'devs', false, [], true, 'municipio-graneros', null, []),
    ]));
    app('auth')->forgetGuards();

    $this->withToken($token)->getJson('/api/v1/formularios')->assertForbidden()->assertJsonPath('codigo', 'sin_permiso');
});

it('rechaza query string, identificadores fuera de forma y formularios de otro tenant', function () {
    $token = tokenLecturaFormAdmin('uid-devs');
    repoLecturaFormAdmin()->espejos['OtroTenant0000000000'] = ['nombre' => 'X', 'sinFeria' => true, 'tenantId' => 'otro', 'municipioId' => 'otro'];

    $this->withToken($token)->getJson('/api/v1/formularios?rut=1')->assertStatus(422)->assertJsonPath('codigo', 'validacion');
    $this->withToken($token)->getJson('/api/v1/formularios/a.b')->assertNotFound();
    $this->withToken($token)->getJson('/api/v1/formularios/OtroTenant0000000000')->assertNotFound()->assertJsonPath('codigo', 'no_existe');
});

it('si Firestore falla, 503 sin detalle', function () {
    app()->instance(DirectorioUsuarios::class, new class implements DirectorioUsuarios
    {
        public function buscar(string $uid): ?UsuarioOperativo
        {
            throw new RuntimeException('detalle interno');
        }
    });
    $token = tokenLecturaFormAdmin('uid-devs');

    $r = $this->withToken($token)->getJson('/api/v1/formularios')->assertStatus(503)->assertJsonPath('codigo', 'servicio');
    expect($r->getContent())->not->toContain('detalle interno');
});

it('las rutas llevan límite previo, Sanctum, ability y la autorización en ese orden', function () {
    $ruta = collect(Illuminate\Support\Facades\Route::getRoutes()->getRoutes())
        ->first(fn ($r) => $r->uri() === 'api/v1/formularios/{formId}/configuracion');
    $mw = $ruta?->gatherMiddleware() ?? [];

    expect($ruta?->methods())->toContain('POST')
        ->and(array_values(array_intersect($mw, ['throttle:ferias-publico', 'auth:sanctum', 'abilities:ferias:formularios', App\Http\Middleware\AutorizarFormularios::class])))
        ->toBe(['throttle:ferias-publico', 'auth:sanctum', 'abilities:ferias:formularios', App\Http\Middleware\AutorizarFormularios::class]);
});
```

Nota para el constructor: si `assertHeader('Cache-Control', 'no-store, private')` no coincide porque Symfony normaliza
distinto, usa la forma que ya aserta `tests/Feature/Ferias/Panel/EnviosDeInscripcionApiTest.php` para la misma cabecera
(la intención es: `no-store` presente). No cambies las demás aserciones.

Comando: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh formadmin tests/Feature/Ferias/FormulariosAdminLecturaTest.php tests/Feature/Ferias/RutasIntegradasTest.php tests/Feature/Ferias/RutasEstrictasTest.php`
Salida esperada: rojo antes (404 en las rutas); verde después, 0 fallos.
Criterios: commit `feat(ferias): lectura de formularios para el panel con Sanctum y permiso explícito`.

## Tarea 4: FormRequests, escrituras y vinculación encolada

Archivos:
- crear `app/Http/Requests/Ferias/FormularioRequest.php` (base abstracta), `CrearFormularioRequest.php`,
  `ConfigurarFormularioRequest.php`, `EstadoFormularioRequest.php`, `VincularFormularioRequest.php`
- crear `app/Jobs/VincularFormulario.php`
- crear `app/Ferias/Formularios/EstadoVinculacion.php`
- modificar `app/Http/Controllers/Ferias/FormularioAdminController.php`
- crear `tests/Feature/Ferias/FormulariosAdminEscrituraTest.php`

Contratos:

```php
abstract class FormularioRequest extends FormRequest
{
    public function authorize(): bool { return true; } // la autorización ya la hizo AutorizarFormularios
    // failedValidation: throw new HttpResponseException(response()->json(
    //   ['ok' => false, 'codigo' => 'validacion', 'mensaje' => 'Revisa los campos marcados.', 'errores' => <ruta ⇒ primer mensaje>],
    //   422, ['Cache-Control' => 'no-store']));
    /** La configuración ya validada por ConfiguracionFormulario (solo tras validar). */
    public function configuracion(): ?ConfiguracionFormulario;
}
// Crear:      rules ['nombre' => ['required','string','min:3','max:120'], 'abrir' => ['required','boolean'], 'configuracion' => ['sometimes','array']]
//             after(): si viene 'configuracion', desdeArreglo($cfg, estricto: true); cada error ⇒ "configuracion.<ruta>"
// Configurar: rules ['configuracion' => ['required','array']] + el mismo after()
// Estado:     rules ['abierta' => ['required','boolean']]   (abrir/cerrar; programar = configurar con abreEn/cierraEn)
// Vincular:   rules ['feriaId' => ['required','string','regex:/^[A-Za-z0-9_-]{1,64}$/'], 'simular' => ['sometimes','boolean']]
// Todas: 'boolean' estricto = solo true/false JSON (usa la regla 'boolean:strict' si Laravel 13 la trae; compruébalo en
// vendor/laravel/framework/src/Illuminate/Validation/Concerns/ValidatesAttributes.php; si no existe, Rule::in([true, false], true) NO sirve: usa un closure is_bool).
// Mensajes de validación en español exactos:
//   nombre: 'Escribe un nombre de 3 a 120 caracteres.'; abrir/abierta/simular: 'Indica sí o no.';
//   configuracion: 'Falta la configuración del formulario.'; feriaId: 'Elige una feria válida.'

final class EstadoVinculacion
{
    public const TTL = 86400;
    public static function clave(string $formId): string;            // 'ferias:formularios:vinculacion:'.$formId
    /** @param array<string, mixed> $resultado */
    public static function guardar(string $formId, string $estado, array $resultado = []): void; // estado: en_curso|terminada|con_conflictos|fallida
    /** @return array{estado: string, resultado: array<string, mixed>} estado 'sin_iniciar' si no hay */
    public static function leer(string $formId): array;
}

final class VincularFormulario implements ShouldQueue, ShouldBeUnique
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;
    public int $tries = 1;
    public int $uniqueFor = 3600;
    public function __construct(public readonly string $formId, public readonly string $feriaId) {}
    public function uniqueId(): string { return $this->formId; }
    // handle(GestionFormularios $g): $r = $g->vincular(...); guardar(formId, ok ? 'terminada' : ($r->codigo === 'conflictos' ? 'con_conflictos' : 'fallida'), $r->datos)
    // failed(Throwable): guardar(formId, 'fallida') — sin el mensaje de la excepción
}
```

Controlador (escrituras), cada una: (1) traza `activity()->useLog('ferias')->withProperties(['formulario' => $formId|null,
'funcionario' => $op->uid, 'rol' => $op->rol, ...])->log('formulario_<accion>')` ANTES de escribir; si la traza lanza ⇒
503 `servicio` sin escribir; (2) servicio; (3) `responder()`.
- `store` ⇒ `crear(nombre, abrir, configuracion())` ⇒ 201 `{ok, id, url}`.
- `configurar` ⇒ `configurar()` ⇒ 200 `{ok}`; 409 `cambios_incompatibles` con `cambios`.
- `estado` ⇒ `cambiarEstado(formId, abierta)` ⇒ 200 `{ok}`; 409 `vinculado`.
- `vincular` ⇒ `prevalidarVinculo()`; falla ⇒ `responder()`. Si `simular` ⇒ 200 `{ok, aCopiar}` (sin traza, sin encolar).
  Si `EstadoVinculacion::leer(formId)['estado'] === 'en_curso'` ⇒ 409 `en_curso` `Ya hay una vinculación en curso para este formulario.`.
  Si no: traza `formulario_vincular` con `destino`, `guardar(formId, 'en_curso')`, `VincularFormulario::dispatch(formId, feriaId)` ⇒ 202 `{ok, estado: 'en_curso', aCopiar}`.
- `vinculacion` (GET) ⇒ 200 `{ok, estado, resultado}` desde `EstadoVinculacion::leer` (valida que el formulario sea del
  tenant con `ver()` antes; si no ⇒ 404).

Test `tests/Feature/Ferias/FormulariosAdminEscrituraTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Contratos\DirectorioUsuarios;
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Formularios\EstadoVinculacion;
use App\Ferias\UsuarioOperativo;
use App\Jobs\VincularFormulario;
use App\Models\FirebaseIdentity;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Queue;
use Spatie\Activitylog\Models\Activity;
use Tests\Fakes\DirectorioUsuariosFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;

uses(RefreshDatabase::class);

const FORM_ADMIN_ESCRITURA = 'FormEscritura0000000';

function repoEscrituraFormAdmin(): RepositorioFeriasEnMemoria
{
    /** @var RepositorioFeriasEnMemoria $repo */
    $repo = app(RepositorioFerias::class);

    return $repo;
}

beforeEach(function () {
    config()->set('ferias.project_id', 'ferias-graneros');
    config()->set('ferias.tenant_id', 'municipio-graneros');
    config()->set('sitio.ferias.url_formulario', 'https://ferias.example.gob');
    app()->instance(RepositorioFerias::class, new RepositorioFeriasEnMemoria);
    app()->instance(DirectorioUsuarios::class, new DirectorioUsuariosFalso([
        'uid-admin' => new UsuarioOperativo('uid-admin', 'admin', true, [], true, 'municipio-graneros', null, ['gestion_ferias']),
    ]));
    $identidad = FirebaseIdentity::create(['firebase_project_id' => 'ferias-graneros', 'firebase_uid' => 'uid-admin', 'active' => true]);
    $this->token = $identidad->createToken('ferias-web', ['ferias:read', 'ferias:formularios'], now()->addHour())->plainTextToken;
    repoEscrituraFormAdmin()->espejos[FORM_ADMIN_ESCRITURA] = [
        'nombre' => 'Navidad', 'abierta' => false, 'sinFeria' => true,
        'tenantId' => 'municipio-graneros', 'municipioId' => 'municipio-graneros',
    ];
});

it('crea un formulario validado por el mismo validador y deja traza sin datos', function () {
    $r = $this->withToken($this->token)->postJson('/api/v1/formularios', [
        'nombre' => 'Feria de Verano',
        'abrir' => false,
        'configuracion' => [
            'camposOpcionales' => ['edad' => false, 'genero' => true],
            'preguntas' => [['id' => 'toldo', 'etiqueta' => '¿Tiene toldo?', 'tipo' => 'sino', 'obligatoria' => true]],
            'abreEn' => '2026-11-12T09:00:00-03:00',
            'cierraEn' => '2026-11-20T18:00:00-03:00',
            'maxInscripciones' => 150,
        ],
    ])->assertCreated();

    $id = (string) $r->json('id');
    expect($r->json('url'))->toBe('https://ferias.example.gob/inscripcion/'.$id)
        ->and(repoEscrituraFormAdmin()->espejos[$id])->toMatchArray([
            'nombre' => 'Feria de Verano', 'abierta' => false, 'sinFeria' => true,
            'camposOpcionales' => ['edad' => false, 'genero' => true], 'maxInscripciones' => 150,
            'abreEn' => '2026-11-12T12:00:00+00:00',
        ]);

    $traza = Activity::query()->where('description', 'formulario_crear')->sole();
    expect($traza->properties['funcionario'])->toBe('uid-admin')->and($traza->properties['rol'])->toBe('admin');
});

it('responde 422 con la ruta exacta del error del validador PHP y no escribe', function (array $cuerpo, string $clave) {
    $antes = repoEscrituraFormAdmin()->espejos;

    $this->withToken($this->token)->postJson('/api/v1/formularios', $cuerpo)
        ->assertStatus(422)
        ->assertJsonPath('codigo', 'validacion')
        ->assertJsonPath('mensaje', 'Revisa los campos marcados.')
        ->assertJsonStructure(['errores' => [$clave]]);

    expect(repoEscrituraFormAdmin()->espejos)->toBe($antes);
})->with([
    'nombre corto' => [['nombre' => 'ab', 'abrir' => false], 'nombre'],
    'abrir no booleano' => [['nombre' => 'Feria', 'abrir' => 'si'], 'abrir'],
    'clave desconocida' => [['nombre' => 'Feria', 'abrir' => false, 'configuracion' => ['colorFondo' => 'rojo']], 'configuracion.config'],
    'pregunta sensible' => [['nombre' => 'Feria', 'abrir' => false, 'configuracion' => ['preguntas' => [
        ['id' => 'rut_socio', 'etiqueta' => 'RUT del socio', 'tipo' => 'texto'],
    ]]], 'configuracion.preguntas.0.id'],
    'más de 8 preguntas' => [['nombre' => 'Feria', 'abrir' => false, 'configuracion' => ['preguntas' => array_map(
        fn (int $i): array => ['id' => 'p'.$i.'x', 'etiqueta' => 'Pregunta '.$i, 'tipo' => 'texto'], range(1, 9),
    )]], 'configuracion.preguntas'],
    'ventana al revés' => [['nombre' => 'Feria', 'abrir' => false, 'configuracion' => [
        'abreEn' => '2026-11-20T09:00:00-03:00', 'cierraEn' => '2026-11-12T09:00:00-03:00',
    ]], 'configuracion.cierraEn'],
]);

it('configurar con inscritos rechaza cambios incompatibles con 409 y la lista', function () {
    repoEscrituraFormAdmin()->espejos[FORM_ADMIN_ESCRITURA]['preguntas'] = [
        ['id' => 'toldo', 'etiqueta' => '¿Tiene toldo?', 'tipo' => 'sino', 'obligatoria' => false],
    ];
    repoEscrituraFormAdmin()->inscripciones[FORM_ADMIN_ESCRITURA] = ['aaaaaaaaaaaaaaaaaaa1' => ['estado' => 'pendiente']];

    $this->withToken($this->token)->postJson('/api/v1/formularios/'.FORM_ADMIN_ESCRITURA.'/configuracion', [
        'configuracion' => ['preguntas' => [['id' => 'toldo', 'etiqueta' => '¿Tiene toldo?', 'tipo' => 'texto']]],
    ])->assertStatus(409)
        ->assertJsonPath('codigo', 'cambios_incompatibles')
        ->assertJsonPath('cambios.0', 'toldo: cambió el tipo');
});

it('abre y cierra; no abre un formulario vinculado', function () {
    $url = '/api/v1/formularios/'.FORM_ADMIN_ESCRITURA.'/estado';

    $this->withToken($this->token)->postJson($url, ['abierta' => true])->assertOk();
    expect(repoEscrituraFormAdmin()->espejos[FORM_ADMIN_ESCRITURA]['abierta'])->toBeTrue();

    repoEscrituraFormAdmin()->espejos[FORM_ADMIN_ESCRITURA]['vinculadoA'] = 'feria-x';
    repoEscrituraFormAdmin()->espejos[FORM_ADMIN_ESCRITURA]['abierta'] = false;
    $this->withToken($this->token)->postJson($url, ['abierta' => true])->assertStatus(409)->assertJsonPath('codigo', 'vinculado');
});

it('si la traza no se puede escribir, no se escribe nada', function () {
    Illuminate\Support\Facades\Schema::drop('activity_log');

    $this->withToken($this->token)->postJson('/api/v1/formularios/'.FORM_ADMIN_ESCRITURA.'/estado', ['abierta' => true])
        ->assertStatus(503)->assertJsonPath('codigo', 'servicio');
    expect(repoEscrituraFormAdmin()->espejos[FORM_ADMIN_ESCRITURA]['abierta'])->toBeFalse();
});

it('simular cuenta sin encolar; vincular encola una vez y expone el estado', function () {
    Queue::fake();
    repoEscrituraFormAdmin()->definirFeria('feria-destino', ['activa' => true, 'municipioId' => 'municipio-graneros']);
    repoEscrituraFormAdmin()->inscripciones[FORM_ADMIN_ESCRITURA] = ['aaaaaaaaaaaaaaaaaaa1' => ['estado' => 'pendiente']];
    $url = '/api/v1/formularios/'.FORM_ADMIN_ESCRITURA.'/vinculacion';

    $this->withToken($this->token)->postJson($url, ['feriaId' => 'feria-destino', 'simular' => true])
        ->assertOk()->assertJsonPath('aCopiar', 1);
    Queue::assertNothingPushed();

    $this->withToken($this->token)->postJson($url, ['feriaId' => 'no-existe'])->assertStatus(422);
    Queue::assertNothingPushed();

    $this->withToken($this->token)->postJson($url, ['feriaId' => 'feria-destino'])
        ->assertStatus(202)->assertJsonPath('estado', 'en_curso');
    Queue::assertPushed(VincularFormulario::class, fn (VincularFormulario $j): bool => $j->formId === FORM_ADMIN_ESCRITURA && $j->feriaId === 'feria-destino');

    $this->withToken($this->token)->postJson($url, ['feriaId' => 'feria-destino'])->assertStatus(409)->assertJsonPath('codigo', 'en_curso');
    $this->withToken($this->token)->getJson($url)->assertOk()->assertJsonPath('estado', 'en_curso');
});

it('el job vincula y guarda el resultado sin datos personales', function () {
    repoEscrituraFormAdmin()->definirFeria('feria-destino', ['activa' => true, 'municipioId' => 'municipio-graneros']);
    repoEscrituraFormAdmin()->inscripciones[FORM_ADMIN_ESCRITURA] = [
        'aaaaaaaaaaaaaaaaaaa1' => ['estado' => 'pendiente', 'email' => 'ana@correo.cl'],
    ];

    (new VincularFormulario(FORM_ADMIN_ESCRITURA, 'feria-destino'))->handle(app(App\Ferias\Formularios\GestionFormularios::class));

    $estado = EstadoVinculacion::leer(FORM_ADMIN_ESCRITURA);
    expect($estado['estado'])->toBe('terminada')
        ->and($estado['resultado']['copiadas'])->toBe(1)
        ->and(json_encode($estado))->not->toContain('@correo.cl')
        ->and(repoEscrituraFormAdmin()->inscripciones['feria-destino'])->toHaveKey('aaaaaaaaaaaaaaaaaaa1');
});
```

Si `Schema::drop('activity_log')` no hace fallar la traza en este proyecto, usa el mismo mecanismo que ya usa
`tests/Feature/Ferias/Panel/RevelarRutApiTest.php` para simular la traza caída (busca `Schema` en ese archivo); la aserción no cambia.

Comando: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh formadmin tests/Feature/Ferias/FormulariosAdminEscrituraTest.php tests/Feature/Ferias/FormulariosAdminLecturaTest.php`
Salida esperada: rojo antes (501); verde después, 0 fallos. `grep -c "no_implementado" app/Http/Controllers/Ferias/FormularioAdminController.php` = 0.
Criterios: commit `feat(ferias): el panel crea, configura, abre y vincula formularios por la API con el validador único`.

## Tarea 5: contrato documentado

Archivos:
- modificar `docs/FORMULARIO-SIN-FERIA.md` (sección nueva `## API del panel`)
- crear `tests/Feature/Ferias/ContratoFormulariosAdminDocTest.php`

La sección lista, para cada una de las 9 rutas: método, ruta, cuerpo, respuestas (200/201/202 y cada código de error
con su estado), y los requisitos (`Authorization: Bearer <token Sanctum>`, ability `ferias:formularios`, permiso
`gestion_ferias` para admin, sin query string, límite 60/min por funcionario). Aclara que la gestión por HTTP y por
artisan son la misma lógica (`GestionFormularios`).

```php
<?php

declare(strict_types=1);

use Illuminate\Routing\Route as RutaLaravel;
use Illuminate\Support\Facades\Route;

it('la documentación nombra cada ruta de formularios registrada', function () {
    $doc = (string) file_get_contents(base_path('docs/FORMULARIO-SIN-FERIA.md'));
    $rutas = collect(Route::getRoutes()->getRoutes())
        ->filter(fn (RutaLaravel $r): bool => str_starts_with((string) $r->getName(), 'ferias.formularios.'));

    expect($rutas)->toHaveCount(9)
        ->and($doc)->toContain('## API del panel')
        ->and($doc)->toContain('ferias:formularios')
        ->and($doc)->toContain('gestion_ferias');

    foreach ($rutas as $r) {
        $metodo = collect($r->methods())->first(fn (string $m): bool => $m !== 'HEAD');
        expect($doc)->toContain($metodo.' /api/v1/'.substr($r->uri(), strlen('api/v1/')));
    }
});
```

Comando: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh formadmin tests/Feature/Ferias/ContratoFormulariosAdminDocTest.php`
Salida esperada: rojo antes; verde después.
Criterios: commit `docs(ferias): contrato de la API de formularios para el panel`.

## Tarea 6: verificación final

Sin código nuevo salvo correcciones de lo que estos comandos encuentren (cada corrección con su commit).

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh api-formularios-admin final 'TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh formadmin'
bash $S/verificar.sh api-formularios-admin final 'imagen=$(docker inspect ferias-api-graneros-app-frankenphp --format "{{.Config.Image}}"); docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/var/www/html -v /home/cesar/Dev/muni/ferias-api-graneros/vendor:/var/www/html/vendor:ro -w /var/www/html --entrypoint php "$imagen" -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh api-formularios-admin final 'TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh formadmin --pint'
bash $S/verificar.sh api-formularios-admin final 'git diff --exit-code "$(cat /tmp/claude-1000/api-formularios-admin.base)" -- config/cors.php .env.example phpstan.neon tests/Feature/Ferias/ComandosFormularioTest.php'
bash $S/verificar.sh api-formularios-admin final 'red-team-fuzzer .'
bash $S/verificar.sh api-formularios-admin final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh api-formularios-admin final 'git grep -nE "(Log::|activity\(\)).*(email|rut|nombrePersona|telefono|respuestas)" -- app/Http/Controllers/Ferias/FormularioAdminController.php app/Ferias/Formularios app/Jobs/VincularFormulario.php app/Http/Middleware/AutorizarFormularios.php; test $? -eq 1'
```

Salida esperada: suite completa verde; PHPStan `[OK] No errors`; Pint sin cambios; los archivos protegidos sin diff;
escáneres exit 0; `git grep` sin coincidencias.
Criterios: `git status` limpio salvo `.superpowers/`; `sesion soltar .`.

## Fuera de alcance

- La pantalla del panel (slug `vp-panel-formularios`, repo venta-puestos).
- Cambios a `config/cors.php` (todo es GET/POST), a `.env.example` o a Firestore Rules.
- Que el panel deje de reescribir el espejo de ferias normales perdiendo la configuración (riesgo heredado de
  `api-formulario-sin-feria`); este plan solo gestiona formularios con `sinFeria === true`.
- Configurar por HTTP los espejos de ferias normales (sigue por `ferias:formulario-configurar`).
- Permiso granular propio `gestion_formularios`: si el slug `vp-permisos-granulares` lo crea, se cambia
  `PermisoFormularios::PERMISO` (un solo lugar) en otro plan.
- Borrado de formularios, borrado de los originales tras vincular, descuento del contador.
- Listar datos de inscritos por formulario (solo conteos).

PLAN_LISTO
