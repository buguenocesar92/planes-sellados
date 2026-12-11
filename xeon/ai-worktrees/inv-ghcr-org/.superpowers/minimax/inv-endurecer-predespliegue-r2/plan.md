# Plan: endurecer inventario-graneros antes del primer despliegue público

Slug: `inv-endurecer-predespliegue` · Rama: `bugfix/dev-68-endurecer-predespliegue` (base `graneros/develop` df33b42,
que ya trae la Fase 0, PR #12) · Repo municipal (Graneros). Zona sensible: policies, rutas, migraciones, CI y cifrado.

Fuente: `~/Dev/reports/muni/inventario-graneros-security-review-predespliegue.md` (hallazgos A-1, A-2, M-1, M-2, M-4,
M-5, M-6 y B-6).

**Slug nuevo (2-dic).** El constructor del slug `inv-endurecer-predespliegue` se cortó con el reinicio del Xeon sin
commitear nada. Este plan es el mismo, con dos cambios por las reglas de César del 2-dic («nada de carga en este
Xeon, todo por GitHub»): (1) localmente solo se corren los tests puntuales de cada tarea, con el comando literal de la
tarea; (2) la verificación final es el CI de GitHub, y la registra el arquitecto. Sin suites completas, sin PHPStan
completo, sin escáneres ni builds en local. La MariaDB del stack (`127.0.0.1:8022`) ya está levantada: el constructor
solo se conecta a ella por el envoltorio, no arranca, detiene ni toca contenedores. Si no responde, `bloqueo.md` y se para.

## Cómo se corren los tests en este carril (LEER ANTES DE EMPEZAR)

- **El constructor no tiene Docker** (no hay `## Docker permitido`). No uses `tools/dev/test-aislado.sh`, `make test`,
  `docker` ni `docker compose`: los dos llaman a Docker.
- Para Pest usa el envoltorio del host que dejó el arquitecto, que usa la MariaDB del stack publicada en
  `127.0.0.1:8022` y una base propia del carril:
  `~/bin/carga-segura <nombre> -- /home/cesar/ai-worktrees/.herramientas/inv-endurecer-pest.sh <archivos de test>`
  No lo edites ni leas el archivo de credenciales que carga. Nunca imprimas variables de entorno.
- Todo lo pesado (Pest, PHPStan) va por `~/bin/carga-segura`. **Prohibido** tocar `CARGA_MAX_TRABAJOS` o cualquier
  `CARGA_MAX_*`.
- Registra cada verificación con `bash $S/verificar.sh inv-endurecer-predespliegue-r2 <N|final> [--rojo] '<comando>'`
  (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`), con el comando **literal** de la tarea: la compuerta
  indexa por tarea + comando. Primero el `--rojo` (test nuevo copiado, sin código), después el verde con el MISMO
  comando. `verificacion.txt` es de solo anexar: nunca lo edites ni lo borres.
- Commit por tarea con `git commit --only -- <rutas>` (mensaje en español, sin atribución a IA).
- Datos de test sintéticos: nombres «Sintético», correos `@example.test`, RUT ficticios.
- Los tests de aceptación de este plan se copian **tal cual** (puedes corregir un `use` faltante o un nombre de
  propiedad que no exista, dejando escrito el porqué en el commit; nunca debilitar una aserción).
- Tests existentes que codifican el contrato viejo (los listados en cada tarea) se **reescriben al contrato nuevo
  conservando su intención** (anti-IDOR, anti-oráculo, determinismo, idempotencia). Prohibido borrarlos o
  marcarlos `skip`.

## Diagnóstico

**A-1 (alta): el «sector» del padrón es el nombre del rol, no la dirección.**
- `app/Support/Ambitos.php:62-78` (`de()`) y `:142-165` (`sectoresDe()`): el ámbito de una persona es el nombre de su
  único rol no administrativo. Todos los `encargado_direccion` comparten el ámbito `'encargado_direccion'`.
- `app/Models/Elemento.php:80-95` (`scopeVisiblesPara`), `app/Policies/ElementoPolicy.php:34-48` (`ver`),
  `app/Policies/VisitaPolicy.php:35-44` (`ver`) y `app/Http/Controllers/Terreno/HistorialController.php:47-60`
  comparan contra ese nombre: un encargado ve elementos (RUT, nombre, ubicación), visitas y fotos de las otras
  direcciones.
- Escritura: `app/Actions/Terreno/RegistrarElementoTerrenoAction.php:93` y
  `app/Actions/Terreno/RegistrarVisitaTerrenoAction.php:115` estampan `Ambitos::sectorParaEscribir()` (el nombre del
  rol) en `elementos.ambito` / `visitas.ambito` (`string(64)`, migraciones `2026_10_22_000100` y `_000101`).
- El inventario ya resolvió esto bien: `app/Support/AccesoInventario.php` (`veTodo`, `direccionDeEncargado`) y
  `app/Policies/ActivoPolicy.php` acotan por `users.direccion_id`.

**A-2 (media-alta): `ambito` nulo = «de todos» y rutas del padrón sin rol.**
- `ElementoPolicy.php:36-38` devuelve `true` con `ambito === null`; `Elemento.php:89` hace `whereNull('ambito')` para
  cualquier cuenta. `Ambitos::esAdministrador()` (`Ambitos.php:88-97`) da el padrón entero a `administrator`, que por
  minimización no tiene inventario (`ActivoPolicy.php:30-31`).
- `routes/terreno.php:222-283`: el grupo solo exige `auth`, `mfa`, etc. Cualquier cuenta (rol `user`) usa
  `listado`, `historial`, `registro`, `elementos`, `maestro`, `visitas`, `cola`.

**M-5:** `POST /terreno/maestro` (`routes/terreno.php:244-246`, `RegistroController.php:237-275`) entrega nombre,
dirección y sector por RUT a cualquier rol. Se cierra con la misma puerta de rol de A-2.

**M-1:** `app/Support/Seguridad/ArranqueDeProduccion.php:226-239` (`problemasDeLosProxies`) solo exige que
`TRUSTED_PROXIES` no esté vacío. Con `127.0.0.1` / `::1` (incorrecto en Docker rootless) arranca y todo internet
comparte una IP para los topes de ingreso.

**M-2:** `app/Http/Controllers/Terreno/MfaTerrenoController.php` (`solicitar`, `confirmar`) y
`app/Actions/Terreno/VerificarSegundoFactorTerrenoAction.php:111` envían/aceptan código por correo sin consultar
`muni-mfa.metodos_permitidos` ni `metodo_minimo`, y llaman `MarcaDeVerificacion::marcar()` sin método. La API real
del paquete (verificada en `vendor/muni-graneros/laravel-muni-mfa/src/Support/`):
`app(SelectorDeMetodos::class)->disponibles(Authenticatable $u): array<MetodoMfa>` (aplica permitidos, registro,
canal habilitado y mínimo; el correo es `MetodoMfa::id() === 'email'`, `Metodos/Email.php:16`) y
`MarcaDeVerificacion::marcar(?string $metodo)` (guarda `CLAVE_METODO`; `MarcaDeVerificacion::metodo()` lo lee).

**M-4:** `.github/workflows/desplegar.yml:554-570` (paso «Desplegar y verificar») vuelca la base completa a
`respaldos/inventario-graneros-*.sql` en claro (con los responsables de recinto) y los guarda 37 días.

**B-6:** `app/Http/Controllers/Api/V1/AuditoriaRecintoController.php:43-44` (`store`: recinto ajeno → 403, inexistente
→ 422) y `:73-75` (`show`), más `detalles` y `cerrar`: `Gate::authorize` responde 403 a lo ajeno y el binding 404 a
lo inexistente → oráculo de existencia. Además `RegistrarDetallesRequest` valida antes del controlador: un ajeno con
cuerpo inválido recibe 422 en vez de 404.

**M-6 (Ley 21.719):** `elementos.documento` (RUT) en claro, `string(32)->unique()` (migración `2026_10_22_000100`),
buscado con `LIKE` en `app/Actions/Terreno/BuscarElementoTerrenoAction.php:31,49-56` (y en `ListadoController` si lo
busca), y comparado en claro en `RegistrarElementoTerrenoAction.php:98,139`. `app/Support/HuellaDeBusqueda.php` es
un sha256 **sin llave** truncado a 16 (sirve para códigos de activos, no para un RUT: el espacio de RUT se recorre
entero). Cabe en el carril como una tarea (modelo + 2 migraciones + 3 lugares de consulta), con huella HMAC.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son arreglos de causa (una regla de acceso centralizada que ya
  existe en `AccesoInventario`, una guarda de arranque, una comprobación previa en el MFA, un paso de shell y un
  cast de cifrado); ninguno tiene tres variantes ni un acoplamiento probado que un patrón resuelva.

## Decisiones de diseño (vinculantes)

1. **Ámbito = dirección.** El valor guardado en `elementos.ambito` / `visitas.ambito` pasa a ser
   `'direccion:{id}'` (constante `Ambitos::PREFIJO_DIRECCION = 'direccion:'`, constructor
   `Ambitos::deDireccion(int $id): string`). No se agrega columna nueva (los datos y Data classes ya llevan `ambito`).
2. **Quién ve qué en el padrón** (calca la tabla de `ActivoPolicy`):
   | Rol | Elementos | Visitas/fotos | Rutas del padrón |
   |---|---|---|---|
   | `super_admin`, `admin_inventario`, `auditor_terreno` (`AccesoInventario::veTodo`) | todos | todas | sí |
   | `encargado_direccion` con `direccion_id` | solo `ambito = 'direccion:{su id}'` | las suyas + las de su dirección | sí |
   | `encargado_direccion` sin dirección, `administrator`, `user`, cualquier otro | ninguno | ninguna | **403** |
   Un elemento/visita con `ambito` nulo lo ven solo quienes ven todo (y su autor, en visitas).
3. **Escritura:** quien ve todo escribe `ambito = null`; el encargado con dirección escribe `'direccion:{id}'`; el
   resto recibe `SinSectorParaEscribir` (403 que ya existe).
4. **API de `App\Support\Ambitos`** (se reescribe; `esAdministrador()` se elimina y sus llamadas se reemplazan):
   ```php
   public const string PREFIJO_DIRECCION = 'direccion:';
   public static function deDireccion(int $direccionId): string;
   public static function veTodo(User $usuario): bool;            // = AccesoInventario::veTodo
   public static function de(User $usuario): ?string;             // 'direccion:{id}' del encargado con dirección, o null
   public static function puedeUsarPadron(User $usuario): bool;   // veTodo || de() !== null
   public static function sectorParaEscribir(User $usuario): ?string; // null si veTodo; de() si hay; si no, throw SinSectorParaEscribir
   ```
5. **Puerta de rol:** `Gate::define('usar-padron', fn (User $u): bool => Ambitos::puedeUsarPadron($u))` en
   `AppServiceProvider::boot()`, y un subgrupo de `routes/terreno.php` con `->middleware('can:usar-padron')` que
   envuelve `listado`, `historial`, `registro`, `elementos.buscar`, `elementos.guardar`, `maestro`, `elementos.qr`,
   `visitas.guardar`, `cola.guardar` y `visitas.foto`. Quedan fuera: `escaner` (`/`), `activos.*`,
   `auditorias.checklist` (tienen su propia policy de inventario) y las rutas `mfa.*`.
6. **M-4:** el volcado se cifra con `age` hacia el destinatario público de la variable de repositorio
   `RESPALDO_AGE_RECIPIENTE` (formato `^age1[0-9a-z]{58}$`), en streaming (`mariadb-dump … | age -r … -o tmp`), y se
   renombra a `respaldos/inventario-graneros-AAAAMMDD-HHMMSS.sql.age` (0600). Nunca existe un `.sql` en claro en
   disco. La variable se valida **al inicio del paso, antes de `git fetch` y de armar la trampa**; si falta o no tiene
   el formato, `::error::` que nombra `RESPALDO_AGE_RECIPIENTE` y `exit 1`. Los `.sql` en claro heredados se cifran
   en el lugar (`age … -o x.sql.age x.sql`, `touch -r x.sql x.sql.age`, `rm x.sql`) y luego se podan los `.sql.age`
   de más de 37 días.
7. **M-6:** cast `encrypted` en `Elemento::documento` + columna `documento_huella` `char(64)` única y nullable, con
   `App\Support\HuellaDeDocumento::de(?string): ?string` = `hash_hmac('sha256', 'elemento-documento-v1|'.$normalizado,
   <bytes de config('app.key')>)` (64 hex). La llave se lee en cada llamada (no se cachea). Normalización:
   `HuellaDeBusqueda::normalizar()` (quita puntos, guiones, espacios; mayúsculas). La búsqueda por documento pasa a
   ser **exacta por huella** (se pierde la búsqueda por fragmento de RUT, a propósito).

## Tarea 1: el padrón y las visitas se acotan por dirección (A-1, parte de A-2)

**Archivos:** `app/Support/Ambitos.php`, `app/Models/Elemento.php` (`scopeVisiblesPara`),
`app/Policies/ElementoPolicy.php`, `app/Policies/VisitaPolicy.php`,
`app/Http/Controllers/Terreno/HistorialController.php`, `app/Actions/Terreno/RegistrarElementoTerrenoAction.php`,
`app/Actions/Terreno/RegistrarVisitaTerrenoAction.php`, `app/Http/Controllers/Terreno/RegistroController.php`
(línea ~368, `anotaConsulta`: sigue usando `Ambitos::de()`), y los docblocks que describen la regla vieja.

**Contrato:**
- `Elemento::scopeVisiblesPara($q, User $u)`: `veTodo` → sin filtro; `de($u) !== null` → `where('ambito', de($u))`;
  si no → `whereRaw('1 = 0')`.
- `ElementoPolicy::ver`: `veTodo($u) || (de($u) !== null && $elemento->ambito === de($u))`.
- `VisitaPolicy::ver`: `veTodo($u) || (puedeUsarPadron($u) && autor) || (de($u) !== null && $visita->ambito === de($u))`.
- `HistorialController`: misma regla que `VisitaPolicy` en la consulta (veTodo → todas; si no, `user_id = yo` OR
  `ambito = de($u)` cuando no es null).

**Tests existentes a reescribir al contrato nuevo** (conservando intención): `tests/Feature/Terreno/ElementosAcotadosPorAmbitoTest.php`,
`AmbitoDeterministaTest.php` (pasa a: el ámbito sale de `direccion_id`, y un usuario con encargado + auditor ve todo),
`EscrituraExigeSectorTest.php`, `HistorialAcotadoTest.php`, `FotosDeVisitaPrivadasTest.php`,
`AltaDeElementoSinOraculoTest.php`, `ColaOfflinePorUsuarioTest.php`, `IdempotenciaDeVisitaTest.php`,
`ConsultaAlMaestroAuditadaTest.php`, `TopeDeEscrituraEnTerrenoTest.php`, `ReporteSinDatosPersonalesTest.php`,
`PoliticaDeContenidoDeTerrenoTest.php` y `tests/Feature/Inventario/ActivoPolicyTest.php` si dependen de roles-sector
inventados (`'inspeccion'`, `'otro-sector'`): usar `Roles::*` + `direccion_id` (`EscenarioDeAuditoria::usuario()`).

**Test de aceptación** — crear `tests/Feature/Seguridad/Predespliegue/PadronPorDireccionTest.php`:

```php
<?php

declare(strict_types=1);

use App\Actions\Terreno\BuscarElementoTerrenoAction;
use App\Actions\Terreno\RegistrarElementoTerrenoAction;
use App\Exceptions\SinSectorParaEscribir;
use App\Models\Elemento;
use App\Models\User;
use App\Models\Visita;
use App\Support\Ambitos;
use App\Support\Roles;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Str;
use Inertia\Testing\AssertableInertia;
use Tests\Support\Inventario\EscenarioDeAuditoria;

/**
 * A-1 / A-2 del security review previo al despliegue: el padrón de terreno se
 * acota por DIRECCIÓN (users.direccion_id), como el inventario, y no por el
 * nombre del rol. Un elemento sin ámbito ya no es «de todos».
 */
uses(RefreshDatabase::class);

beforeEach(function (): void {
    $this->e = EscenarioDeAuditoria::crear();
    $this->dirA = $this->e['dirA']->id;
    $this->dirB = $this->e['dirB']->id;
    $this->encargadoA = EscenarioDeAuditoria::usuario(Roles::ENCARGADO_DIRECCION, $this->dirA);
    $this->encargadoB = EscenarioDeAuditoria::usuario(Roles::ENCARGADO_DIRECCION, $this->dirB);

    $this->deA = Elemento::query()->create(['codigo' => 'E-DIR-A', 'nombre' => 'Elemento sintético A', 'ambito' => Ambitos::deDireccion($this->dirA)]);
    $this->deB = Elemento::query()->create(['codigo' => 'E-DIR-B', 'nombre' => 'Elemento sintético B', 'ambito' => Ambitos::deDireccion($this->dirB)]);
    $this->sinAmbito = Elemento::query()->create(['codigo' => 'E-SIN', 'nombre' => 'Elemento sintético sin ámbito']);

    $this->visita = fn (?User $autor, ?Elemento $elemento, ?string $ambito): Visita => Visita::query()->create([
        'client_uuid' => (string) Str::uuid(),
        'user_id' => $autor?->id,
        'elemento_id' => $elemento?->id,
        'fecha_hora' => now(),
        'ambito' => $ambito,
    ]);

    $this->historialDe = function (User $usuario): array {
        $ids = [];
        $this->actingAs($usuario)
            ->withSession(['auth.two_factor_verified' => (string) $usuario->getKey()])
            ->get(route('terreno.historial'))
            ->assertOk()
            ->assertInertia(function (AssertableInertia $pagina) use (&$ids): void {
                $pagina->component('Terreno/Historial')->where('visitas', function ($visitas) use (&$ids): bool {
                    $ids = collect($visitas)->map(static fn ($v): int => (int) data_get($v, 'id'))->sort()->values()->all();

                    return true;
                });
            });

        return $ids;
    };
});

function codigosDelPadronPorDireccion(User $usuario): array
{
    return Elemento::query()->visiblesPara($usuario)->orderBy('codigo')->pluck('codigo')->all();
}

it('el ámbito de un encargado es su dirección, no el nombre del rol', function () {
    expect(Ambitos::de($this->encargadoA))->toBe('direccion:'.$this->dirA)
        ->and(Ambitos::de($this->encargadoB))->toBe('direccion:'.$this->dirB)
        ->and(Ambitos::deDireccion($this->dirA))->toBe('direccion:'.$this->dirA);
});

it('A-1: un encargado ve en la consulta solo los elementos de su dirección', function () {
    expect(codigosDelPadronPorDireccion($this->encargadoA))->toBe(['E-DIR-A'])
        ->and(codigosDelPadronPorDireccion($this->encargadoB))->toBe(['E-DIR-B']);
});

it('A-1: la policy niega por id el elemento de otra dirección', function () {
    expect(Gate::forUser($this->encargadoA)->allows('ver', $this->deA))->toBeTrue()
        ->and(Gate::forUser($this->encargadoA)->allows('ver', $this->deB))->toBeFalse()
        ->and(Gate::forUser($this->encargadoB)->allows('ver', $this->deA))->toBeFalse();
});

it('A-1: la búsqueda del escáner no cruza direcciones', function () {
    $codigos = app(BuscarElementoTerrenoAction::class)->execute('E-DIR', 25, $this->encargadoA)->pluck('codigo')->all();

    expect($codigos)->toBe(['E-DIR-A']);
});

it('A-2: el elemento sin ámbito no es de todos', function () {
    expect(codigosDelPadronPorDireccion($this->encargadoA))->not->toContain('E-SIN')
        ->and(Gate::forUser($this->encargadoA)->allows('ver', $this->sinAmbito))->toBeFalse();
});

it('A-2: administrator, user y el encargado sin dirección no ven nada del padrón', function (string $rol) {
    $usuario = EscenarioDeAuditoria::usuario($rol);

    expect(codigosDelPadronPorDireccion($usuario))->toBe([])
        ->and(Ambitos::puedeUsarPadron($usuario))->toBeFalse()
        ->and(Gate::forUser($usuario)->allows('ver', $this->deA))->toBeFalse()
        ->and(Gate::forUser($usuario)->allows('ver', $this->sinAmbito))->toBeFalse();
})->with([Roles::ADMINISTRADOR, Roles::USUARIO, Roles::ENCARGADO_DIRECCION]);

it('quien ve todo el inventario ve todo el padrón', function (string $rol) {
    $usuario = EscenarioDeAuditoria::usuario($rol);

    expect(codigosDelPadronPorDireccion($usuario))->toBe(['E-DIR-A', 'E-DIR-B', 'E-SIN'])
        ->and(Ambitos::veTodo($usuario))->toBeTrue()
        ->and(Gate::forUser($usuario)->allows('ver', $this->deB))->toBeTrue()
        ->and(Gate::forUser($usuario)->allows('ver', $this->sinAmbito))->toBeTrue();
})->with([Roles::AUDITOR_TERRENO, Roles::ADMIN_INVENTARIO, Roles::SUPER_ADMIN]);

it('el alta del encargado queda con su dirección; la de quien ve todo, sin ámbito', function () {
    $accion = app(RegistrarElementoTerrenoAction::class);

    expect($accion->execute(['codigo' => 'E-NUEVO-A'], [], $this->encargadoA)->ambito)->toBe('direccion:'.$this->dirA)
        ->and($accion->execute(['codigo' => 'E-NUEVO-AUD'], [], EscenarioDeAuditoria::usuario(Roles::AUDITOR_TERRENO))->ambito)->toBeNull();
});

it('una cuenta sin rol del padrón no puede dar de alta', function (string $rol) {
    app(RegistrarElementoTerrenoAction::class)->execute(['codigo' => 'E-NO-'.$rol], [], EscenarioDeAuditoria::usuario($rol));
})->throws(SinSectorParaEscribir::class)->with([Roles::ADMINISTRADOR, Roles::USUARIO, Roles::ENCARGADO_DIRECCION]);

it('A-1: las visitas y sus fotos se acotan por dirección', function () {
    $otroDeA = EscenarioDeAuditoria::usuario(Roles::ENCARGADO_DIRECCION, $this->dirA);
    $deSuDireccion = ($this->visita)($otroDeA, $this->deA, Ambitos::deDireccion($this->dirA));
    $deOtraDireccion = ($this->visita)($this->encargadoB, $this->deB, Ambitos::deDireccion($this->dirB));
    $sinAmbito = ($this->visita)(EscenarioDeAuditoria::usuario(Roles::AUDITOR_TERRENO), $this->sinAmbito, null);

    expect(Gate::forUser($this->encargadoA)->allows('ver', $deSuDireccion))->toBeTrue()
        ->and(Gate::forUser($this->encargadoA)->allows('ver', $deOtraDireccion))->toBeFalse()
        ->and(Gate::forUser($this->encargadoA)->allows('ver', $sinAmbito))->toBeFalse()
        ->and(Gate::forUser(EscenarioDeAuditoria::usuario(Roles::ADMINISTRADOR))->allows('ver', $sinAmbito))->toBeFalse()
        ->and(Gate::forUser(EscenarioDeAuditoria::usuario(Roles::ADMIN_INVENTARIO))->allows('ver', $deOtraDireccion))->toBeTrue();
});

it('A-1: el historial del encargado no trae visitas de otra dirección', function () {
    $propia = ($this->visita)($this->encargadoA, $this->deA, Ambitos::deDireccion($this->dirA));
    $deColega = ($this->visita)(EscenarioDeAuditoria::usuario(Roles::ENCARGADO_DIRECCION, $this->dirA), $this->deA, Ambitos::deDireccion($this->dirA));
    $ajena = ($this->visita)($this->encargadoB, $this->deB, Ambitos::deDireccion($this->dirB));
    $deAuditor = ($this->visita)(EscenarioDeAuditoria::usuario(Roles::AUDITOR_TERRENO), $this->sinAmbito, null);

    $esperado = [$propia->id, $deColega->id];
    sort($esperado);

    expect(($this->historialDe)($this->encargadoA))->toBe($esperado)
        ->and(($this->historialDe)(EscenarioDeAuditoria::usuario(Roles::AUDITOR_TERRENO)))
        ->toBe(collect([$propia->id, $deColega->id, $ajena->id, $deAuditor->id])->sort()->values()->all());
});
```

**Verificación** (rojo antes del código, verde después, mismo comando):
`~/bin/carga-segura inv-end-t1 -- /home/cesar/ai-worktrees/.herramientas/inv-endurecer-pest.sh tests/Feature/Seguridad/Predespliegue/PadronPorDireccionTest.php tests/Feature/Terreno`
Salida esperada en verde: todos `passed`, 0 failed, 0 skipped.

**Criterios de aceptación:** el test nuevo y toda la carpeta `tests/Feature/Terreno` en verde;
`grep -rn "esAdministrador" app/` vacío; ningún docblock sigue diciendo que el ámbito sale del nombre del rol o que
`null` es «de todos».

## Tarea 2: migrar los `ambito` ya guardados (A-1)

**Archivo nuevo:** `database/migrations/2026_12_01_000001_ambitos_del_padron_por_direccion.php` (solo datos;
`down()` no revierte y lo dice en un comentario: el formato viejo es el agujero).

**Reglas (idempotente; los valores que ya empiezan con `direccion:` no se tocan):**
- `visitas` con `ambito` no nulo y sin prefijo `direccion:`: si su `user_id` es un usuario con rol
  `encargado_direccion` y `direccion_id` no nulo → `'direccion:{direccion_id}'`; si no → `null`.
- `elementos` con `ambito` no nulo y sin prefijo: si el valor es `'encargado_direccion'` y el conjunto de
  `direccion_id` distintos de los usuarios encargados (con dirección) que tienen visitas sobre ese elemento tiene
  **exactamente uno** → `'direccion:{ese id}'`; en cualquier otro caso → `null` (cerrado: solo lo verán quienes ven
  todo). Al terminar, informa por consola (`$this->command?->warn` o `Log::warning`) cuántos elementos quedaron en
  `null` por no poder atribuirse, sin datos personales.
- Consultas por lotes (`chunkById`) y con las tablas de spatie desde `config('permission.table_names')`.

**Test de aceptación** — crear `tests/Feature/Seguridad/Predespliegue/MigracionDeAmbitosDelPadronTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\Elemento;
use App\Models\User;
use App\Models\Visita;
use App\Support\Roles;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Str;
use Tests\Support\Inventario\EscenarioDeAuditoria;

uses(RefreshDatabase::class);

function migracionDeAmbitosDelPadron(): object
{
    return require database_path('migrations/2026_12_01_000001_ambitos_del_padron_por_direccion.php');
}

beforeEach(function (): void {
    $this->e = EscenarioDeAuditoria::crear();
    $this->dirA = $this->e['dirA']->id;
    $this->dirB = $this->e['dirB']->id;
    $this->encA = EscenarioDeAuditoria::usuario(Roles::ENCARGADO_DIRECCION, $this->dirA);
    $this->encB = EscenarioDeAuditoria::usuario(Roles::ENCARGADO_DIRECCION, $this->dirB);
    $this->auditor = EscenarioDeAuditoria::usuario(Roles::AUDITOR_TERRENO);

    $this->elemento = fn (string $codigo, ?string $ambito): Elemento => Elemento::query()->create([
        'codigo' => $codigo, 'nombre' => 'Elemento sintético '.$codigo, 'ambito' => $ambito,
    ]);
    $this->visita = fn (?User $u, ?Elemento $e, ?string $ambito): Visita => Visita::query()->create([
        'client_uuid' => (string) Str::uuid(), 'user_id' => $u?->id, 'elemento_id' => $e?->id,
        'fecha_hora' => now(), 'ambito' => $ambito,
    ]);
});

it('A-1: los ámbitos con nombre de rol pasan a la dirección o a null', function () {
    $conVisitaDeA = ($this->elemento)('E-M1', 'encargado_direccion');
    $sinVisitas = ($this->elemento)('E-M2', 'encargado_direccion');
    $ambiguo = ($this->elemento)('E-M3', 'encargado_direccion');
    $deAuditor = ($this->elemento)('E-M4', 'auditor_terreno');
    $yaMigrado = ($this->elemento)('E-M5', 'direccion:'.$this->dirB);
    $sinAmbito = ($this->elemento)('E-M6', null);

    $vA = ($this->visita)($this->encA, $conVisitaDeA, 'encargado_direccion');
    $vAmbA = ($this->visita)($this->encA, $ambiguo, 'encargado_direccion');
    $vAmbB = ($this->visita)($this->encB, $ambiguo, 'encargado_direccion');
    $vAud = ($this->visita)($this->auditor, $deAuditor, 'auditor_terreno');
    $vHuerfana = ($this->visita)(null, null, 'encargado_direccion');
    $vYaMigrada = ($this->visita)($this->encB, $yaMigrado, 'direccion:'.$this->dirB);

    migracionDeAmbitosDelPadron()->up();

    expect($conVisitaDeA->fresh()->ambito)->toBe('direccion:'.$this->dirA)
        ->and($sinVisitas->fresh()->ambito)->toBeNull()
        ->and($ambiguo->fresh()->ambito)->toBeNull()
        ->and($deAuditor->fresh()->ambito)->toBeNull()
        ->and($yaMigrado->fresh()->ambito)->toBe('direccion:'.$this->dirB)
        ->and($sinAmbito->fresh()->ambito)->toBeNull()
        ->and($vA->fresh()->ambito)->toBe('direccion:'.$this->dirA)
        ->and($vAmbA->fresh()->ambito)->toBe('direccion:'.$this->dirA)
        ->and($vAmbB->fresh()->ambito)->toBe('direccion:'.$this->dirB)
        ->and($vAud->fresh()->ambito)->toBeNull()
        ->and($vHuerfana->fresh()->ambito)->toBeNull()
        ->and($vYaMigrada->fresh()->ambito)->toBe('direccion:'.$this->dirB);
});

it('la migración de ámbitos es idempotente', function () {
    $elemento = ($this->elemento)('E-I1', 'encargado_direccion');
    $visita = ($this->visita)($this->encA, $elemento, 'encargado_direccion');

    migracionDeAmbitosDelPadron()->up();
    $primera = [$elemento->fresh()->ambito, $visita->fresh()->ambito];
    migracionDeAmbitosDelPadron()->up();

    expect([$elemento->fresh()->ambito, $visita->fresh()->ambito])->toBe($primera)
        ->and($primera)->toBe(['direccion:'.$this->dirA, 'direccion:'.$this->dirA]);
});

it('tras migrar no queda ningún ámbito con la forma vieja', function () {
    ($this->elemento)('E-V1', 'encargado_direccion');
    ($this->elemento)('E-V2', 'user');
    ($this->visita)($this->auditor, null, 'auditor_terreno');
    ($this->visita)($this->encA, null, 'admin_inventario');

    migracionDeAmbitosDelPadron()->up();

    expect(Elemento::query()->whereNotNull('ambito')->where('ambito', 'not like', 'direccion:%')->count())->toBe(0)
        ->and(Visita::query()->whereNotNull('ambito')->where('ambito', 'not like', 'direccion:%')->count())->toBe(0);
});
```

**Verificación:**
`~/bin/carga-segura inv-end-t2 -- /home/cesar/ai-worktrees/.herramientas/inv-endurecer-pest.sh tests/Feature/Seguridad/Predespliegue/MigracionDeAmbitosDelPadronTest.php`
Salida esperada en verde: 3 passed.

## Tarea 3: las rutas del padrón exigen un rol del padrón (A-2, M-5)

**Archivos:** `app/Providers/AppServiceProvider.php` (`Gate::define('usar-padron', …)`), `routes/terreno.php`
(subgrupo `Route::middleware('can:usar-padron')->group(...)` dentro del grupo `mfa`, con un comentario que explique
A-2/M-5 y por qué `escaner`, `activos.*`, `auditorias.checklist` y `mfa.*` quedan fuera). Tests existentes que entran
a esas rutas con un usuario sin rol (p. ej. `User::factory()->create()` a secas) se ajustan para usar un rol del
padrón; los que prueban el rechazo de una cuenta sin rol pasan a esperar 403 de la puerta.

**Test de aceptación** — crear `tests/Feature/Seguridad/Predespliegue/RutasDelPadronExigenRolTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\Elemento;
use App\Models\User;
use App\Models\Visita;
use App\Support\Roles;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Route;
use Tests\Support\Inventario\EscenarioDeAuditoria;

uses(RefreshDatabase::class);

beforeEach(function (): void {
    $this->e = EscenarioDeAuditoria::crear();
    $this->comoSesion = fn (User $u) => $this->actingAs($u)
        ->withSession(['auth.two_factor_verified' => (string) $u->getKey()]);
});

it('A-2/M-5: sin rol del padrón, cada ruta del padrón responde 403 y no escribe', function (string $metodo, string $ruta, array $datos, string $rol, bool $conDireccion) {
    $usuario = EscenarioDeAuditoria::usuario($rol, $conDireccion ? $this->e['dirA']->id : null);

    ($this->comoSesion)($usuario)->{$metodo}(route($ruta), $datos)->assertForbidden();

    expect(Elemento::query()->count())->toBe(0)
        ->and(Visita::query()->count())->toBe(0);
})->with([
    'listado' => ['getJson', 'terreno.listado', []],
    'historial' => ['getJson', 'terreno.historial', []],
    'registro' => ['getJson', 'terreno.registro', []],
    'buscar elementos' => ['getJson', 'terreno.elementos.buscar', []],
    'alta de elemento' => ['postJson', 'terreno.elementos.guardar', ['codigo' => 'E-SINTETICO-1']],
    'maestro (M-5)' => ['postJson', 'terreno.maestro', ['documento' => '11111111-1']],
    'visita' => ['postJson', 'terreno.visitas.guardar', ['client_uuid' => '9b0b6a3e-0000-4000-8000-000000000001']],
    'cola' => ['postJson', 'terreno.cola.guardar', ['visitas' => []]],
])->with([
    'user' => [Roles::USUARIO, false],
    'administrator' => [Roles::ADMINISTRADOR, false],
    'encargado sin dirección' => [Roles::ENCARGADO_DIRECCION, false],
]);

it('con rol del padrón la puerta deja pasar', function (string $rol, bool $conDireccion) {
    $usuario = EscenarioDeAuditoria::usuario($rol, $conDireccion ? $this->e['dirA']->id : null);

    ($this->comoSesion)($usuario)->get(route('terreno.listado'))->assertOk();
})->with([
    'auditor_terreno' => [Roles::AUDITOR_TERRENO, false],
    'admin_inventario' => [Roles::ADMIN_INVENTARIO, false],
    'super_admin' => [Roles::SUPER_ADMIN, false],
    'encargado con dirección' => [Roles::ENCARGADO_DIRECCION, true],
]);

it('las rutas del padrón declaran la puerta de rol; el escáner y el MFA no', function () {
    $conPuerta = [
        'terreno.listado', 'terreno.historial', 'terreno.registro', 'terreno.elementos.buscar',
        'terreno.elementos.guardar', 'terreno.maestro', 'terreno.elementos.qr', 'terreno.visitas.guardar',
        'terreno.cola.guardar', 'terreno.visitas.foto',
    ];

    foreach ($conPuerta as $nombre) {
        expect(Route::getRoutes()->getByName($nombre)?->gatherMiddleware())->toContain('can:usar-padron');
    }

    foreach (['terreno.escaner', 'terreno.mfa.configurar', 'terreno.mfa.verificar', 'terreno.mfa.confirmar'] as $nombre) {
        expect(Route::getRoutes()->getByName($nombre)?->gatherMiddleware())->not->toContain('can:usar-padron');
    }
});
```

**Verificación:**
`~/bin/carga-segura inv-end-t3 -- /home/cesar/ai-worktrees/.herramientas/inv-endurecer-pest.sh tests/Feature/Seguridad/Predespliegue/RutasDelPadronExigenRolTest.php tests/Feature/Terreno`
Salida esperada en verde: todos passed, 0 failed.

## Tarea 4: auditorías ajenas responden 404, como las inexistentes (B-6)

**Archivos:** `app/Http/Controllers/Api/V1/AuditoriaRecintoController.php`,
`app/Http/Requests/Inventario/RegistrarDetallesRequest.php` (y `AbrirAuditoriaRequest.php` si hace falta).

**Contrato:**
- `show`, `detalles`, `cerrar`: si la policy niega → **404** (mismo cuerpo que el binding de un id inexistente). En
  `detalles` la negación va **antes** de la validación del cuerpo (p. ej. en `RegistrarDetallesRequest::authorize()`
  lanzando `NotFoundHttpException` cuando `Gate::denies('registrar', $auditoria)`), así un ajeno con cuerpo inválido
  también recibe 404.
- `store`: un encargado (con dirección) que pide un recinto de otra dirección recibe **422 con los mismos errores**
  que un `recinto_id` inexistente. Las cuentas sin rol de inventario y el encargado sin dirección siguen con 403
  (no hay oráculo: les da igual que el recinto exista).
- Ajustar `tests/Feature/Inventario/Auditorias/AbrirYVerAuditoriaTest.php:65,108-115` y
  `DetallesYCierreDeAuditoriaTest.php:143-154` al contrato nuevo (lo ajeno pasa de 403 a 404/422; los roles sin
  inventario siguen en 403 en `store` y pasan a 404 en `show/detalles/cerrar`).

**Test de aceptación** — crear `tests/Feature/Seguridad/Predespliegue/AuditoriaAjenaEs404Test.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoAuditoria;
use App\Models\AuditoriaRecinto;
use App\Support\Roles;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Str;
use Tests\Support\Inventario\EscenarioDeAuditoria;

uses(RefreshDatabase::class);

beforeEach(function (): void {
    config()->set('muni-mfa.enabled', true);
    $this->e = EscenarioDeAuditoria::crear();
    conSegundoFactorSuperado();
    $this->auditoriaId = $this->actingAs(EscenarioDeAuditoria::usuario(Roles::AUDITOR_TERRENO))
        ->postJson(route('api.v1.auditorias.store'), ['recinto_id' => $this->e['recintoA']->id])
        ->assertCreated()->json('id');
    $this->ajeno = EscenarioDeAuditoria::usuario(Roles::ENCARGADO_DIRECCION, $this->e['dirB']->id);
});

it('B-6: ver, registrar y cerrar una auditoría ajena responde 404, igual que una inexistente', function (int|string $id) {
    $id = $id === 'ajena' ? $this->auditoriaId : $id;
    $detalle = ['detalles' => [[
        'activo_id' => $this->e['a1']->id, 'resultado' => 'presente', 'client_uuid' => (string) Str::uuid(),
    ]]];

    $this->actingAs($this->ajeno)->getJson(route('api.v1.auditorias.show', $id))->assertNotFound();
    $this->actingAs($this->ajeno)->postJson(route('api.v1.auditorias.detalles', $id), $detalle)->assertNotFound();
    $this->actingAs($this->ajeno)->postJson(route('api.v1.auditorias.detalles', $id), ['detalles' => []])->assertNotFound();
    $this->actingAs($this->ajeno)->postJson(route('api.v1.auditorias.cerrar', $id))->assertNotFound();
})->with(['ajena' => ['ajena'], 'inexistente' => [999999]]);

it('B-6: el intento ajeno no toca la auditoría', function () {
    $this->actingAs($this->ajeno)->postJson(route('api.v1.auditorias.cerrar', $this->auditoriaId))->assertNotFound();

    expect(AuditoriaRecinto::query()->findOrFail($this->auditoriaId)->estado)->toBe(EstadoAuditoria::EnCurso);
});

it('B-6: abrir en un recinto de otra dirección responde lo mismo que un recinto inexistente', function () {
    $ajeno = $this->actingAs($this->ajeno)
        ->postJson(route('api.v1.auditorias.store'), ['recinto_id' => $this->e['recintoA']->id]);
    $inexistente = $this->actingAs($this->ajeno)
        ->postJson(route('api.v1.auditorias.store'), ['recinto_id' => 999999]);

    $ajeno->assertUnprocessable();
    $inexistente->assertUnprocessable();
    expect($ajeno->json('errors'))->toBe($inexistente->json('errors'))
        ->and($ajeno->json('message'))->toBe($inexistente->json('message'))
        ->and(AuditoriaRecinto::query()->where('recinto_id', $this->e['recintoA']->id)->count())->toBe(1);
});

it('el dueño de la dirección sigue entrando', function () {
    $propio = EscenarioDeAuditoria::usuario(Roles::ENCARGADO_DIRECCION, $this->e['dirA']->id);

    $this->actingAs($propio)->getJson(route('api.v1.auditorias.show', $this->auditoriaId))->assertOk();
});
```

**Verificación:**
`~/bin/carga-segura inv-end-t4 -- /home/cesar/ai-worktrees/.herramientas/inv-endurecer-pest.sh tests/Feature/Seguridad/Predespliegue/AuditoriaAjenaEs404Test.php tests/Feature/Inventario/Auditorias tests/Feature/Terreno/Inventario/ChecklistDeSalaTest.php`
Salida esperada en verde: todos passed.

## Tarea 5: el arranque de producción rechaza proxies de loopback (M-1)

**Archivo:** `app/Support/Seguridad/ArranqueDeProduccion.php` (`problemasDeLosProxies`). Una entrada es loopback si,
quitando espacios y un sufijo `/NN`, es `localhost`, una IPv4 en `127.0.0.0/8`, `::1` (cualquier escritura que
`inet_pton` iguale a `::1`) o una IPv4 mapeada `::ffff:127.x.x.x`. Si **alguna** entrada es loopback → un problema
que nombra `TRUSTED_PROXIES`, explica que en Docker rootless la app no ve al proxy como loopback y que debe ir la
puerta de enlace de la red del compose, **sin imprimir los valores configurados**. Ajustar
`README-despliegue.md` (sección de `TRUSTED_PROXIES`, ~línea 225) con una frase: loopback no se acepta en producción.

**Test de aceptación** — en `tests/Feature/ArranqueDeProduccionTest.php`:

1. Agregar al dataset de `it('en producción no arranca con una configuración insegura', …)`, después de
   `'proxies de confianza en blanco'`:
```php
    // M-1: loopback detrás de Docker rootless = todo internet con la IP del proxy.
    'TRUSTED_PROXIES con 127.0.0.1' => ['proxies.confiables', ['127.0.0.1'], 'TRUSTED_PROXIES'],
    'TRUSTED_PROXIES con otro 127.x' => ['proxies.confiables', ['127.0.1.1'], 'TRUSTED_PROXIES'],
    'TRUSTED_PROXIES con loopback en CIDR' => ['proxies.confiables', ['127.0.0.0/8'], 'TRUSTED_PROXIES'],
    'TRUSTED_PROXIES con ::1' => ['proxies.confiables', ['::1'], 'TRUSTED_PROXIES'],
    'TRUSTED_PROXIES con ::1 en CIDR' => ['proxies.confiables', ['::1/128'], 'TRUSTED_PROXIES'],
    'TRUSTED_PROXIES con ::1 extendido' => ['proxies.confiables', ['0:0:0:0:0:0:0:1'], 'TRUSTED_PROXIES'],
    'TRUSTED_PROXIES con IPv4 mapeada' => ['proxies.confiables', ['::ffff:127.0.0.1'], 'TRUSTED_PROXIES'],
    'TRUSTED_PROXIES con localhost' => ['proxies.confiables', ['localhost'], 'TRUSTED_PROXIES'],
    'TRUSTED_PROXIES mezcla puerta de enlace y loopback' => ['proxies.confiables', ['172.30.0.1', ' 127.0.0.1 '], 'TRUSTED_PROXIES'],
```
2. Agregar al final del archivo:
```php
it('M-1: la puerta de enlace de la red del compose y las redes privadas sí arrancan', function (array $proxies) {
    configuracionDeProduccionSana();
    config()->set('proxies.confiables', $proxies);

    expect(ArranqueDeProduccion::problemas(true))->toBe([]);
})->with([
    'puerta de enlace' => [['172.30.0.1']],
    'red privada en CIDR' => [['10.89.0.1', '172.18.0.0/16']],
    'IPv6 de red local' => [['fd00::1']],
]);

it('M-1: el aviso de loopback no imprime la lista configurada', function () {
    configuracionDeProduccionSana();
    config()->set('proxies.confiables', ['127.0.0.1', '172.30.0.1']);

    $texto = implode(' ', ArranqueDeProduccion::problemas(true));

    expect($texto)->toContain('TRUSTED_PROXIES')
        ->not->toContain('172.30.0.1')
        ->not->toContain('127.0.0.1');
});

it('M-1: fuera de producción el loopback no detiene nada', function () {
    config()->set('proxies.confiables', ['127.0.0.1']);

    expect(ArranqueDeProduccion::problemas(false))->toBe([]);
});
```

**Verificación:**
`~/bin/carga-segura inv-end-t5 -- /home/cesar/ai-worktrees/.herramientas/inv-endurecer-pest.sh tests/Feature/ArranqueDeProduccionTest.php tests/Feature/ProxiesDeConfianzaTest.php tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php`
Salida esperada en verde: todos passed.

## Tarea 6: el MFA de terreno respeta los métodos permitidos y marca el método (M-2)

**Archivos:** `app/Actions/Terreno/SolicitarSegundoFactorTerrenoAction.php`,
`app/Actions/Terreno/VerificarSegundoFactorTerrenoAction.php`, `app/Http/Controllers/Terreno/MfaTerrenoController.php`,
excepción nueva `app/Exceptions/CorreoNoPermitidoEnTerreno.php`.

**Contrato:**
- Una sola pregunta, en un lugar: el correo está disponible si algún `MetodoMfa` de
  `app(\Muni\Mfa\Support\SelectorDeMetodos::class)->disponibles($usuario)` tiene `id() === 'email'`.
- `SolicitarSegundoFactorTerrenoAction::execute()` y `reenviar()`: si no está disponible lanzan
  `CorreoNoPermitidoEnTerreno` **antes** de generar código o enviar nada. El controlador la traduce a **403** JSON
  `{"mensaje": "Tu cuenta no puede verificarse por correo. Entra al panel y verifica con tu llave de acceso o tu
  aplicación de códigos; después vuelve a terreno."}` (texto orientativo; debe decir qué hacer).
- `VerificarSegundoFactorTerrenoAction::execute()`: si no está disponible, devuelve un `ResultadoDeVerificacion`
  fallido (422 en el controlador) **sin** tocar la marca ni consumir el código; si acierta, llama
  `MarcaDeVerificacion::marcar('email')`.

**Test de aceptación** — crear `tests/Feature/Seguridad/Predespliegue/MfaTerrenoRespetaMetodosTest.php`:

```php
<?php

declare(strict_types=1);

use App\Actions\Terreno\VerificarSegundoFactorTerrenoAction;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Mail;
use Illuminate\Support\Facades\Notification;
use Muni\Mfa\Support\CodigoPendiente;
use Muni\Mfa\Support\MarcaDeVerificacion;

uses(RefreshDatabase::class);

beforeEach(function (): void {
    config()->set('muni-mfa.enabled', true);
    config()->set('muni-mfa.show_code', false);
    Mail::fake();
    Notification::fake();
    $this->usuario = User::factory()->create(['email' => 'persona.sintetica@example.test']);
    $this->actingAs($this->usuario);
});

it('M-2: sin el correo entre los métodos permitidos, terreno no envía código', function () {
    config()->set('muni-mfa.metodos_permitidos', ['passkey', 'totp', 'recuperacion']);

    $this->postJson(route('terreno.mfa.solicitar'))->assertForbidden()->assertJsonStructure(['mensaje']);

    expect(CodigoPendiente::estaVigente($this->usuario))->toBeFalse();
    Mail::assertNothingOutgoing();
    Notification::assertNothingSent();
});

it('M-2: sin el correo entre los métodos permitidos, un código vigente no verifica la sesión', function () {
    $codigo = CodigoPendiente::generar($this->usuario);
    config()->set('muni-mfa.metodos_permitidos', ['passkey', 'totp', 'recuperacion']);

    $this->postJson(route('terreno.mfa.confirmar'), ['codigo' => $codigo])
        ->assertStatus(422)
        ->assertJsonPath('exito', false);

    expect(session(MarcaDeVerificacion::CLAVE))->toBeNull();
});

it('M-2: con un mínimo más fuerte que el correo, terreno no acepta ni envía correo', function () {
    $codigo = CodigoPendiente::generar($this->usuario);
    config()->set('muni-mfa.metodo_minimo', 'totp');

    $this->postJson(route('terreno.mfa.confirmar'), ['codigo' => $codigo])->assertStatus(422);
    expect(session(MarcaDeVerificacion::CLAVE))->toBeNull();

    $this->postJson(route('terreno.mfa.solicitar'))->assertForbidden();
});

it('M-2: con el correo permitido, verifica y marca la sesión con el método email', function () {
    $codigo = CodigoPendiente::generar($this->usuario);

    $this->postJson(route('terreno.mfa.confirmar'), ['codigo' => $codigo])
        ->assertOk()
        ->assertJsonPath('exito', true);

    expect(session(MarcaDeVerificacion::CLAVE))->toBe((string) $this->usuario->getKey())
        ->and(MarcaDeVerificacion::metodo())->toBe('email');
});

it('M-2: la acción se niega aunque la llamen sin pasar por el controlador', function () {
    config()->set('muni-mfa.metodos_permitidos', ['passkey', 'totp', 'recuperacion']);
    $codigo = CodigoPendiente::generar($this->usuario);

    $resultado = app(VerificarSegundoFactorTerrenoAction::class)->execute($this->usuario, $codigo);

    expect($resultado->exito)->toBeFalse()
        ->and(session(MarcaDeVerificacion::CLAVE))->toBeNull();
});
```

**Verificación:**
`~/bin/carga-segura inv-end-t6 -- /home/cesar/ai-worktrees/.herramientas/inv-endurecer-pest.sh tests/Feature/Seguridad/Predespliegue/MfaTerrenoRespetaMetodosTest.php tests/Feature/Terreno/TopesDeMfaTerrenoTest.php tests/Feature/Terreno/TopeDeEnvioDeCodigoMfaTest.php`
Salida esperada en verde: todos passed. Si `TopesDeMfaTerrenoTest` verifica `session('auth.two_factor_verified')`,
debe seguir verde (la marca con método también guarda esa clave).

## Tarea 7: el volcado previo del despliegue se cifra con age (M-4)

**Archivos:** `.github/workflows/desplegar.yml` (paso «Desplegar y verificar»: `env:` suma
`RESPALDO_AGE_RECIPIENTE: ${{ vars.RESPALDO_AGE_RECIPIENTE }}`; validación al inicio; respaldo en streaming;
cifrado de heredados; poda de `*.sql.age` y de `*.sql` heredados), `README-despliegue.md` (prerrequisito: variable
`RESPALDO_AGE_RECIPIENTE` con una llave pública age **cuya privada no vive en el servidor**, `age` instalado en el
runner del VPS, y cómo restaurar: `age -d -i llave.txt archivo.sql.age | …`),
`tests/Feature/DespliegueVuelveAtrasTest.php` (arnés + tests nuevos) y los tests existentes que asumían `*.sql`.

**Contrato del shell:**
- Al inicio del `run:` (después de `set -euo pipefail`, antes de cualquier `git`): si `RESPALDO_AGE_RECIPIENTE` no
  calza `^age1[0-9a-z]{58}$` → `echo "::error::RESPALDO_AGE_RECIPIENTE …"` y `exit 1`.
- Respaldo: `umask 077`, `mkdir -p respaldos`, `chmod 700`; temporal `respaldos/.volcado.XXXXXX` borrado por `trap`
  dentro del subshell; `docker exec … mariadb-dump … | age -r "$RESPALDO_AGE_RECIPIENTE" -o "$TMP"` con `pipefail`;
  `chmod 600`; `mv` a `respaldos/inventario-graneros-$(date +%Y%m%d-%H%M%S).sql.age`. Sin `age` en el PATH o si
  falla el volcado o el cifrado: el subshell falla (el despliegue no sigue a `pull`) y no queda ni `.sql` ni temporal.
- Heredados: cada `respaldos/inventario-graneros-*.sql` en claro se cifra a `<mismo>.sql.age` conservando la fecha
  (`touch -r`) y se borra el `.sql`. Luego `find respaldos -maxdepth 1 -type f -name 'inventario-graneros-*.sql.age' -mtime +37 -delete`.

**Arnés (`desplegarConComandosFalsos` en `DespliegueVuelveAtrasTest.php`), cambios exactos:**
- Constante nueva `const DESPLIEGUE_RECIPIENTE_AGE = 'age1qgndz35xh84p3j45hw86ljtj0a7rjndt7xectclxaw3lq6t02vkq7kmszr';`
  (llave pública de prueba; la privada no existe).
- Parámetros nuevos al final: `?string $recipienteAge = DESPLIEGUE_RECIPIENTE_AGE, bool $ageFalla = false`.
  `$recipienteAge` va como `RESPALDO_AGE_RECIPIENTE` en el entorno del `Process` (con `null` no se define).
  Con `$ageFalla`, se instala en `$bin/age` un falso que sale 1.
- El falso `docker` responde al volcado con dos líneas:
  `-- volcado de prueba` y `INSERT INTO responsables VALUES ('Persona Sintética');`.
- `respaldos` lista **todos** los archivos de `respaldos/` (incluidos ocultos y temporales), no solo `*.sql`, y se
  agrega la clave `contenidos` => `array<nombre, string>` con el contenido de cada uno (leído antes del `rm -rf`).
- Helper nuevo: `function despliegueSinAge(): bool` (true si falta `age` o `age-keygen`).

**Tests de aceptación** — agregar al final de `tests/Feature/DespliegueVuelveAtrasTest.php`:

```php
it('M-4: el volcado previo queda cifrado con age y no deja .sql en claro', function () {
    $dir = sys_get_temp_dir().'/llave-age-'.bin2hex(random_bytes(4));
    mkdir($dir, 0700);
    (new Process(['age-keygen', '-o', "$dir/llave.txt"]))->mustRun();
    $publica = trim((new Process(['age-keygen', '-y', "$dir/llave.txt"]))->mustRun()->getOutput());

    $r = desplegarConComandosFalsos(baseCorriendo: true, recipienteAge: $publica);

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['respaldos'])->toHaveCount(1)
        ->and($r['respaldos'][0]['nombre'])->toMatch('/^inventario-graneros-\d{8}-\d{6}\.sql\.age$/')
        ->and($r['respaldos'][0]['modo'])->toBe(0600)
        ->and($r['modoCarpetaRespaldos'])->toBe(0700);

    $cifrado = $r['contenidos'][$r['respaldos'][0]['nombre']];
    expect($cifrado)->not->toContain('Persona Sintética');

    file_put_contents("$dir/volcado.age", $cifrado);
    $claro = (new Process(['age', '-d', '-i', "$dir/llave.txt", "$dir/volcado.age"]))->mustRun()->getOutput();
    (new Process(['rm', '-rf', $dir]))->run();

    expect($claro)->toContain('-- volcado de prueba')->toContain('Persona Sintética');
})->skip(fn (): bool => despliegueSinBash() || despliegueSinAge(), 'sin bash o sin age en este entorno');

it('M-4: sin un destinatario age válido el despliegue se detiene antes de tocar nada', function (?string $recipiente) {
    $r = desplegarConComandosFalsos(baseCorriendo: true, recipienteAge: $recipiente);

    expect($r['codigo'])->not->toBe(0)
        ->and($r['salida'])->toContain('RESPALDO_AGE_RECIPIENTE')
        ->and($r['bitacora'])->not->toContain('git ')
        ->and($r['bitacora'])->not->toContain(' pull')
        ->and($r['respaldos'])->toBe([]);
})->skip(fn (): bool => despliegueSinBash(), 'sin bash en este entorno')->with([
    'sin definir' => [null],
    'vacío' => [''],
    'no es una llave age' => ['ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAISintetico'],
    'con inyección' => ['age1qgndz35xh84p3j45hw86ljtj0a7rjndt7xectclxaw3lq6t02vkq7kmszr; rm -rf /'],
]);

it('M-4: si el cifrado falla no queda volcado en claro ni a medias y no se baja la imagen', function () {
    $r = desplegarConComandosFalsos(baseCorriendo: true, ageFalla: true);

    expect($r['codigo'])->not->toBe(0)
        ->and($r['respaldos'])->toBe([])
        ->and($r['bitacora'])->not->toContain(' pull');
})->skip(fn (): bool => despliegueSinBash(), 'sin bash en este entorno');

it('M-4: los volcados en claro heredados se cifran en su lugar y los viejos se podan', function () {
    $dir = sys_get_temp_dir().'/llave-age-'.bin2hex(random_bytes(4));
    mkdir($dir, 0700);
    (new Process(['age-keygen', '-o', "$dir/llave.txt"]))->mustRun();
    $publica = trim((new Process(['age-keygen', '-y', "$dir/llave.txt"]))->mustRun()->getOutput());

    $r = desplegarConComandosFalsos(baseCorriendo: true, recipienteAge: $publica, preparar: function (string $trabajo): void {
        mkdir("$trabajo/respaldos", 0700);
        file_put_contents("$trabajo/respaldos/inventario-graneros-20261120-101010.sql", "-- legado reciente Persona Sintética\n");
        file_put_contents("$trabajo/respaldos/inventario-graneros-20261001-101010.sql", "-- legado viejo\n");
        touch("$trabajo/respaldos/inventario-graneros-20261001-101010.sql", time() - 40 * 86400);
    });

    $nombres = array_column($r['respaldos'], 'nombre');

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and(array_filter($nombres, fn (string $n): bool => str_ends_with($n, '.sql')))->toBe([])
        ->and($nombres)->toContain('inventario-graneros-20261120-101010.sql.age')
        ->and($nombres)->not->toContain('inventario-graneros-20261001-101010.sql.age')
        ->and($r['respaldos'])->toHaveCount(2);

    file_put_contents("$dir/legado.age", $r['contenidos']['inventario-graneros-20261120-101010.sql.age']);
    $claro = (new Process(['age', '-d', '-i', "$dir/llave.txt", "$dir/legado.age"]))->mustRun()->getOutput();
    (new Process(['rm', '-rf', $dir]))->run();

    expect($claro)->toContain('legado reciente Persona Sintética');
})->skip(fn (): bool => despliegueSinBash() || despliegueSinAge(), 'sin bash o sin age en este entorno');
```

**Verificación** (sin tests omitidos: este host tiene `bash` y `age`):
`~/bin/carga-segura inv-end-t7 -- /home/cesar/ai-worktrees/.herramientas/inv-endurecer-pest.sh tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/RespaldoPrevioAlDespliegueTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/DespliegueMaterializaSecretosTest.php tests/Feature/DespliegueEntraAlRegistroTest.php tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php`
y además (registrado como tarea 7):
`/home/cesar/ai-worktrees/.herramientas/inv-endurecer-pest.sh tests/Feature/DespliegueVuelveAtrasTest.php 2>&1 | { ! grep -E 'skipped|↓|sin bash|sin age'; }`
y `bats tests/scripts/compose-produccion.bats`.
Salida esperada: todos passed, nada omitido, bats `ok` en todo.

## Tarea 8: el RUT de los elementos se guarda cifrado con huella exacta (M-6)

**Archivos:** `app/Support/HuellaDeDocumento.php` (nuevo), `app/Models/Elemento.php` (cast `documento` →
`encrypted`, `documento_huella` en `$fillable` NO: se calcula en un `saving` del modelo a partir de `documento`),
migración de esquema `database/migrations/2026_12_01_000002_documento_de_elementos_cifrado.php` (agrega
`documento_huella` `char(64)` nullable **único**; quita el único de `documento` y lo pasa a `text` nullable),
migración de datos `database/migrations/2026_12_01_000003_cifrar_documentos_guardados.php` (idempotente: procesa
solo filas con `documento` no nulo y `documento_huella` nula; cifra con `Crypt::encryptString` y calcula la huella),
`app/Actions/Terreno/BuscarElementoTerrenoAction.php` (quitar `documento` de `CAMPOS`; por cada palabra, `orWhere`
`documento_huella = HuellaDeDocumento::de($palabra)`), `app/Actions/Terreno/RegistrarElementoTerrenoAction.php:98,139`
(duplicado por huella) y cualquier otro `LIKE`/`where` sobre `documento` en `app/` (p. ej. `ListadoController`).

**Test de aceptación** — crear `tests/Feature/Seguridad/Predespliegue/DocumentoDeElementoCifradoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Actions\Terreno\BuscarElementoTerrenoAction;
use App\Actions\Terreno\RegistrarElementoTerrenoAction;
use App\Exceptions\ElementoDuplicado;
use App\Models\Elemento;
use App\Support\HuellaDeDocumento;
use App\Support\Roles;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Tests\Support\Inventario\EscenarioDeAuditoria;

uses(RefreshDatabase::class);

beforeEach(function (): void {
    EscenarioDeAuditoria::crear();
    $this->auditor = EscenarioDeAuditoria::usuario(Roles::AUDITOR_TERRENO);
});

it('M-6: el documento se guarda cifrado y con huella exacta', function () {
    $elemento = Elemento::query()->create(['codigo' => 'E-RUT-1', 'nombre' => 'Elemento sintético', 'documento' => '12.345.678-5']);
    $crudo = DB::table('elementos')->where('id', $elemento->id)->first();

    expect($crudo->documento)->not->toContain('12345678')->not->toContain('12.345.678')
        ->and($elemento->fresh()->documento)->toBe('12.345.678-5')
        ->and($crudo->documento_huella)->toBe(HuellaDeDocumento::de('12345678-5'))
        ->and(HuellaDeDocumento::de('12.345.678-5'))->toBe(HuellaDeDocumento::de(' 12345678-5 '))
        ->and(HuellaDeDocumento::de('7.654.321-k'))->toBe(HuellaDeDocumento::de('7654321-K'))
        ->and(strlen((string) HuellaDeDocumento::de('12345678-5')))->toBe(64)
        ->and(HuellaDeDocumento::de(null))->toBeNull()
        ->and(HuellaDeDocumento::de(' - . '))->toBeNull();
});

it('M-6: la huella lleva la llave de la aplicación (no es un hash sin llave)', function () {
    $antes = HuellaDeDocumento::de('12345678-5');

    config()->set('app.key', 'base64:'.base64_encode(random_bytes(32)));

    expect(HuellaDeDocumento::de('12345678-5'))->not->toBe($antes)
        ->and($antes)->not->toBe(hash('sha256', '12345678-5'))
        ->and($antes)->not->toBe(hash('sha256', '123456785'));
});

it('M-6: la búsqueda encuentra el documento exacto en cualquier formato y no por fragmentos', function () {
    Elemento::query()->create(['codigo' => 'E-RUT-1', 'nombre' => 'Elemento sintético', 'documento' => '12.345.678-5']);
    $buscar = app(BuscarElementoTerrenoAction::class);

    expect($buscar->execute('12.345.678-5', 25, $this->auditor)->pluck('codigo')->all())->toBe(['E-RUT-1'])
        ->and($buscar->execute('12345678-5', 25, $this->auditor)->pluck('codigo')->all())->toBe(['E-RUT-1'])
        ->and($buscar->execute('2345', 25, $this->auditor)->pluck('codigo')->all())->toBe([]);
});

it('M-6: el duplicado se detecta por huella aunque cambie el formato', function () {
    Elemento::query()->create(['codigo' => 'E-RUT-1', 'nombre' => 'Elemento sintético', 'documento' => '12.345.678-5']);

    app(RegistrarElementoTerrenoAction::class)->execute(['codigo' => 'E-RUT-2', 'documento' => '12345678-5'], [], $this->auditor);
})->throws(ElementoDuplicado::class);

it('M-6: el índice único está en la huella y no en el documento cifrado', function () {
    $unicos = collect(Schema::getIndexes('elementos'))->filter(fn (array $i): bool => (bool) $i['unique']);

    expect($unicos->contains(fn (array $i): bool => $i['columns'] === ['documento_huella']))->toBeTrue()
        ->and($unicos->contains(fn (array $i): bool => $i['columns'] === ['documento']))->toBeFalse();
});

it('M-6: los documentos guardados en claro se cifran al migrar, y migrar dos veces no los toca', function () {
    $id = DB::table('elementos')->insertGetId([
        'codigo' => 'E-LEGADO', 'nombre' => 'Elemento sintético legado', 'documento' => '11.111.111-1',
        'documento_huella' => null, 'estado' => 'activo', 'created_at' => now(), 'updated_at' => now(),
    ]);
    $migracion = require database_path('migrations/2026_12_01_000003_cifrar_documentos_guardados.php');

    $migracion->up();
    $primera = DB::table('elementos')->where('id', $id)->first();
    $migracion->up();
    $segunda = DB::table('elementos')->where('id', $id)->first();

    expect($primera->documento)->not->toContain('11111111')->not->toContain('11.111.111')
        ->and($primera->documento_huella)->toBe(HuellaDeDocumento::de('11111111-1'))
        ->and(Elemento::query()->findOrFail($id)->documento)->toBe('11.111.111-1')
        ->and($segunda->documento)->toBe($primera->documento);
});
```

**Verificación:**
`~/bin/carga-segura inv-end-t8 -- /home/cesar/ai-worktrees/.herramientas/inv-endurecer-pest.sh tests/Feature/Seguridad/Predespliegue/DocumentoDeElementoCifradoTest.php tests/Feature/Terreno`
Salida esperada en verde: todos passed. Además `grep -rnE "documento['\"]?,? *'like'|orWhere\('documento'" app/`
vacío.

**Nota para el informe:** la huella usa `APP_KEY`; rotar la llave obliga a recalcular huellas (el cifrado sí admite
`APP_PREVIOUS_KEYS`). Queda documentado en el docblock de `HuellaDeDocumento`.

## Verificación final (la corre el arquitecto, no el constructor)

El constructor termina con la Tarea 8 commiteada y `git status --short` limpio. El arquitecto hace push, abre el PR a
`develop` y registra:

```bash
bash $S/verificar.sh inv-endurecer-predespliegue-r2 final 'gh pr checks <N> --watch --fail-fast -R Graneros-Municipalidad/inventario-graneros'
```

Aceptación: todos los checks en `pass`/`skipping` (Pint + Pest con PHPStan nivel 8 y la suite completa, Playwright E2E,
Trivy) y `headRefOid` igual al HEAD revisado.

## Fuera de alcance

- **M-3** (environment `produccion` solo en un job; despliegue por timer con firma del tag): es configuración de
  GitHub/servidor y otro carril.
- **B-1** (falta del repo de secretos no falla), **B-2** (`/api/v1/health` anónimo), **B-3** (tope de ingreso),
  **B-4** (telemetría sin estructura), **B-5** (firma en logs de Caddy), **B-7** (conteos en `/consola`), **I-1**.
- Lo «sin revisar» del informe (OCR, `GuardarActivoRequest`, fórmulas en exportaciones, CSP de `/consola`, Livewire
  públicos, recuperación de contraseña, `legacy/qr`).
- El preset `terreno` de `scaffold-laravel-filament-pwa` que originó `Ambitos` por rol: se avisa en el informe; no se
  toca acá (otro repo).
- Rotación de `APP_KEY` con recálculo de huellas (M-6): solo se documenta.
- Configurar la variable `RESPALDO_AGE_RECIPIENTE` en GitHub e instalar `age` en el VPS: prerrequisito de despliegue
  que se informa, no se ejecuta en este carril.
- Prohibido: Docker, `CARGA_MAX_*`, editar el arnés del arquitecto, la skill, `verificacion.txt` a mano o el
  envoltorio `inv-endurecer-pest.sh`.

PLAN_LISTO
