# Plan sg-catalogo: catálogo de servicios gestionados (carril S1)

> Crítica: Opus (solo lectura), 1-dic-2026, ronda 1 con 14 objeciones; Gemini sin arnés y DeepSeek sin saldo.

Spec: `/home/cesar/ai-worktrees/hefesto-scaffold-servicios-gestionados/docs/superpowers/specs/2026-11-30-servicios-gestionados-design.md`
(rama `feature/servicios-gestionados-spec`, PR #175), §4.0, §7.2, §7.10, §8.2, §15, §16 y §17. **La §17 manda sobre las
secciones anteriores** (spec, línea 940); donde §7.10 pide restauración «en los últimos 8 días», vale el umbral de 35 días
que §16 adoptó. Este carril es el único que no depende de nada sin construir.

## Diagnóstico

- No existe nada llamado catálogo de servicios, `svc_` ni fichas (`git grep -n "svc_" origin/develop` → 0).
- El código de dominio vive en `app/` plano; no hay `app/Enums` todavía. Tablas en snake_case plural sin prefijo y
  con `$table->id()` (ejemplo: `database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php:16-27`).
- Todo `app/` viaja a cada proyecto generado y no existe marca «solo Central»
  (`generador/Operaciones/Exclusiones.php:59-130`). Por eso el módulo nace **apagado por configuración**.
- `routes/api.php:45-57`: el grupo `/api/v1` exige `headless.token`, `mfa` y `sin-cache`. Candados que una ruta
  nueva debe respetar: `tests/Feature/ApiExigeSegundoFactorTest.php:55` (toda URI `api/` lleva `mfa`) y
  `tests/Feature/FronteraDeRolTest.php:26-57` (el rol `api` solo sirve `/api/v1`). El portal ya consume esta API
  con token al construir (Headless para Astro), así que el catálogo se publica **dentro de ese grupo**, no como
  endpoint anónimo.
- `symfony/yaml` no figura en `composer.json`, ni en `require` ni en `require-dev`. Las fichas van en **JSON** para no
  agregar dependencias.
- Filament: un Resource sin policy queda abierto (`CLAUDE.md` «Permisos del panel»). Candados:
  `ArquitecturaDelPanelTest`, `ConvencionPermisosPanelTest`, `PoliciesCubrenTodoTest` (el permiso se extrae por regex
  de `can('x')`: va literal), `PoliciesDelPanelTest`, `NingunPermisoHuerfanoTest`, `NomenclaturaPermisosShieldTest`,
  `HeadlessListaPermitidaTest` (un Resource nuevo no se publica solo en `/api/v1/resources`).
- `tests/Feature/PoliciesCubrenTodoTest.php:106` exige `toHaveCount(4)` policies; en `:136-145` todo método de una
  policy tiene que conceder a quien tiene los permisos que ella misma nombra. Una policy con métodos que devuelven
  `false` siempre rompe ese test.
- `config/filament-shield.php`: `define_via_gate => true` e `intercept_gate => 'before'`. super_admin pasa **todo** Gate
  (`tests/Feature/GateBeforeUnicoTest.php:31-36`). Lo que deba frenar también a super_admin (módulo apagado, sin crear
  ni borrar) va como override del Resource, no en la policy.
- `database/seeders/RolesSeeder.php::permisosDeAdministrador()` reparte solo permisos de páginas y widgets, y solo los
  que ya existen. Los permisos de un Resource no le llegan a `administrator` por ese camino.
- `discover_all_resources => true` y `resources.manage` solo lista `RoleResource`: sin entrada propia, `shield:generate`
  crea los 12 permisos de `policies.methods` para el Resource nuevo. `NingunPermisoHuerfanoTest` mira solo páginas y
  widgets, así que no lo detecta.
- `EditRecord` guarda con `$record->update($data)`: lo que no esté en `$fillable` se descarta sin aviso
  (`AppServiceProvider` no activa `preventSilentlyDiscardingAttributes`).
- `tests/Generador/FrontendAstroReactTest.php:197` exige que
  `presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json` sea idéntico a `schemas/openapi/headless-v1.json`.
  `scripts/generate-api-client.mjs` genera el cliente solo a partir de `x-hefesto.apiVersion` e `info.version`, así que
  un path nuevo no cambia `hefesto-api.generated.ts` mientras `info.version` siga en `1.0.0` (lo exigen
  `FrontendAstroReactTest` y `HeadlessApiAutoEndpointsTest`).
- `tests/Feature/MigracionesPortablesTest.php`: los casos por motor solo corren con `PORTABILIDAD_*_HOST`. **Los corre el
  CI del PR** (`.github/workflows/ci.yml` levanta MariaDB y Postgres y declara esas variables), no el Xeon.
- **Regla del Xeon (César, 2-dic-2026): «nada de carga en este xeon nunca mas todo por github solo construccion de
  codigo».** En el Xeon solo se construye código. `tools/dev/test-aislado.sh` y `carga-segura` ya no se usan en este plan
  (hacen `docker run`/`docker ps`). Tampoco corren aquí PHPStan, Pint, la suite completa, `red-team-fuzzer` ni
  `universal-pattern-detector`: Pint, PHPStan nivel 8, la suite Pest completa (con base MariaDB y las pruebas de
  portabilidad), Trivy y gitleaks los corre el CI del PR. Localmente solo: `./vendor/bin/pest <archivo de tests/Unit>` (sin
  base ni servicios, `vendor/` propio del worktree) y `php -l <archivo>`.
- **Qué corre local y qué queda para el CI:** los tests de este plan que usan `RefreshDatabase`, factories, `artisan` con
  base, Livewire o HTTP (`tests/Feature/Servicios/*`, `ConfiguracionPresenteTest`, `MigracionesPortablesTest`, los
  candados de policies y de la API) **se escriben literales y no se corren aquí**: su verificación es el CI del PR. Para
  que cada tarea tenga rojo y verde locales, cada una agrega **un test unitario puro** en `tests/Unit/Servicios/` (lee
  archivos o usa reflexión; no arranca la app ni toca la base).
- La spec y el informe de versiones no están en el HEAD de este worktree (`git cat-file -e` → 128). Se leen por ruta
  absoluta (ver reglas).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un cargador de datos declarativos con una regla de estado
  de una sola función; no hay tres casos de variación ni acoplamiento probado que justifiquen un patrón.

## Reglas para el constructor (valen en todas las tareas)

- Trabaja solo en este worktree. No toques `.env`, `.githooks`, `composer.json`, `composer.lock` ni `package.json`.
- **Lectura permitida fuera del worktree (solo lectura, nunca escritura):**
  `/home/cesar/ai-worktrees/hefesto-scaffold-servicios-gestionados/docs/superpowers/specs/2026-11-30-servicios-gestionados-design.md`
  y `/home/cesar/Dev/reports/personal/servicios-gestionados-upstream-20261130.md`. Los datos de las fichas ya están
  en la tabla de la Tarea 3: no hace falta leer nada más.
- **Nada de carga en el Xeon: solo los comandos locales literales de este plan.** Sin docker, sin `test-aislado.sh`, sin
  `carga-segura`, sin Pint, sin PHPStan, sin suites ni escáneres. El worktree ya tiene `vendor/`. Si un comando del plan
  dice que falta algo, se escribe `bloqueo.md` y se para.
- Registra cada verificación con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo <N|final> [--rojo] '<comando>'`,
  con el comando literal de la tarea. No renombres ni borres los tests de este plan.
- **Estilo Pint a mano** (no se corre Pint aquí; lo verifica el CI): `declare(strict_types=1)`, comillas simples, imports
  ordenados alfabéticamente, sin imports sin usar, `new Clase` sin paréntesis vacíos cuando el repo así lo hace, y el
  mismo estilo de los archivos vecinos.
- Código y nombres de clase como están aquí (dominio en español, como el resto del repo). Mensajes de commit en
  español, un commit por tarea con `git commit --only -- <rutas>`, **sin Co-Authored-By ni atribución a IA**.
- No hagas push ni abras PR.

## Tarea 1: configuración, enums y validador de fichas

Archivos:
- `config/servicios.php`: `['habilitado' => (bool) env('SERVICIOS_GESTIONADOS_HABILITADO', false), 'ruta_fichas' => resource_path('servicios')]`.
- `.env.example`: línea `SERVICIOS_GESTIONADOS_HABILITADO=false` con un comentario de una línea.
- `app/Enums/NivelServicio.php` (string): `Destacado='destacado'`, `Catalogo='catalogo'`, `APedido='a_pedido'`.
- `app/Enums/EstadoCatalogo.php` (string): `Disponible='disponible'`, `Piloto='piloto'`, `APedido='a_pedido'`, `Proximamente='proximamente'`.
- `app/Enums/ModoIngreso.php` (string): `Oidc='oidc'`, `EnlaceSesion='enlace_sesion'`, `CuentaPropia='cuenta_propia'`, `SinAcceso='sin_acceso'`.
- `app/Enums/CapacidadArcop.php` (string): `Automatica='automatica'`, `Manual='manual'`, `LimitacionDeclarada='limitacion_declarada'`, `NoAplica='no_aplica'`.
- `app/Services/Servicios/ValidadorDeFichas.php`: `public function validar(array $ficha): array` devuelve una lista
  de códigos de error (cadena `campo:motivo`), vacía si la ficha es válida. No lanza excepciones por datos malos.

Contrato de la ficha (todas las claves obligatorias salvo las marcadas):

| Clave | Regla |
|---|---|
| `slug` | `^[a-z][a-z0-9]{2,19}$` (el mismo formato del slug de isla) |
| `nombre` | cadena de 2 a 60 caracteres: la **función** («Agenda»), no la marca ajena |
| `basado_en` | cadena de 2 a 80: nombre del proyecto upstream, como atribución |
| `resumen` | cadena de 10 a 160 |
| `nivel`, `estado`, `ingreso`, `arcop` | valor de su enum |
| `licencia` | cadena de 2 a 60 (identificador SPDX o nombre) |
| `version_fijada` | cadena de 1 a 40 |
| `version_verificada_en` | fecha `Y-m-d` válida y no futura |
| `ram_mb` | entero entre 32 y 65536 |
| `url_upstream` | URL `https://` |
| `rastro_residual` | opcional; cadena de hasta 300 o `null` |
| `restauracion_por_elemento` | opcional; booleano (`restauracion_por_elemento:booleano`); por omisión `false`. Marca los servicios donde un clic del cliente borra datos de terceros sin papelera (§17.7) |

Reglas cruzadas: una clave desconocida es error (`<clave>:desconocida`); `nombre` no puede contener `basado_en`
sin distinguir mayúsculas (`nombre:usa_marca_ajena`); `arcop = limitacion_declarada` exige `rastro_residual` no
vacío (`rastro_residual:requerido`).

Test (escribirlo primero, tal cual) en `tests/Unit/Servicios/ValidadorDeFichasTest.php`:

```php
<?php

declare(strict_types=1);

use App\Services\Servicios\ValidadorDeFichas;

function fichaValida(array $cambios = []): array
{
    return array_merge([
        'slug' => 'agenda',
        'nombre' => 'Agenda',
        'basado_en' => 'Easy!Appointments',
        'resumen' => 'Reserva de horas en línea para tu negocio.',
        'nivel' => 'destacado',
        'estado' => 'a_pedido',
        'ingreso' => 'cuenta_propia',
        'arcop' => 'manual',
        'licencia' => 'GPL-3.0',
        'version_fijada' => '1.5.2',
        'version_verificada_en' => '2026-11-30',
        'ram_mb' => 512,
        'url_upstream' => 'https://github.com/alextselegidis/easyappointments',
    ], $cambios);
}

it('acepta una ficha completa', function (): void {
    expect((new ValidadorDeFichas)->validar(fichaValida()))->toBe([]);
});

it('rechaza cada campo malo con su código', function (array $cambios, string $codigo): void {
    expect((new ValidadorDeFichas)->validar(fichaValida($cambios)))->toContain($codigo);
})->with([
    'slug con guion' => [['slug' => 'mi-agenda'], 'slug:formato'],
    'slug corto' => [['slug' => 'ab'], 'slug:formato'],
    'nivel inventado' => [['nivel' => 'premium'], 'nivel:valor'],
    'estado con espacio' => [['estado' => 'a pedido'], 'estado:valor'],
    'ingreso inventado' => [['ingreso' => 'saml'], 'ingreso:valor'],
    'arcop inventado' => [['arcop' => 'si'], 'arcop:valor'],
    'ram como texto' => [['ram_mb' => '512'], 'ram_mb:entero'],
    'ram fuera de rango' => [['ram_mb' => 8], 'ram_mb:rango'],
    'url sin https' => [['url_upstream' => 'http://ejemplo.cl'], 'url_upstream:https'],
    'fecha imposible' => [['version_verificada_en' => '2026-02-31'], 'version_verificada_en:fecha'],
    'fecha futura' => [['version_verificada_en' => '2999-01-01'], 'version_verificada_en:futura'],
    'resumen largo' => [['resumen' => str_repeat('a', 161)], 'resumen:longitud'],
    'clave desconocida' => [['precio' => 9990], 'precio:desconocida'],
    'nombre con la marca ajena' => [['nombre' => 'easy!appointments gestionado'], 'nombre:usa_marca_ajena'],
    'limitación sin rastro' => [['arcop' => 'limitacion_declarada'], 'rastro_residual:requerido'],
    'restauración por elemento como texto' => [['restauracion_por_elemento' => 'si'], 'restauracion_por_elemento:booleano'],
]);

it('informa la clave obligatoria que falta', function (): void {
    $ficha = fichaValida();
    unset($ficha['licencia']);

    expect((new ValidadorDeFichas)->validar($ficha))->toContain('licencia:falta');
});

it('acepta la limitación declarada cuando trae su rastro', function (): void {
    $ficha = fichaValida(['arcop' => 'limitacion_declarada', 'rastro_residual' => 'No borra cuentas: solo desactiva.']);

    expect((new ValidadorDeFichas)->validar($ficha))->toBe([]);
});

it('acepta la marca de restauración por elemento cuando es booleana', function (): void {
    expect((new ValidadorDeFichas)->validar(fichaValida(['restauracion_por_elemento' => true])))->toBe([]);
});

it('no revienta con tipos inesperados', function (): void {
    expect((new ValidadorDeFichas)->validar(['slug' => ['x'], 'nombre' => null]))->not->toBe([]);
});
```

Verificación local (sin base; el único test de esta tarea que corre aquí es el unitario):
- Rojo, antes de implementar:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo 1 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && ./vendor/bin/pest tests/Unit/Servicios/ValidadorDeFichasTest.php'`
  → falla con `Class "App\Services\Servicios\ValidadorDeFichas" not found`.
- Verde:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo 1 'cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && ./vendor/bin/pest tests/Unit/Servicios/ValidadorDeFichasTest.php'`
  → `Tests: 21 passed` (1 + 16 casos del dataset + 4), sin `failed`.
- Sintaxis:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo 1 'cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && for f in config/servicios.php app/Enums/NivelServicio.php app/Enums/EstadoCatalogo.php app/Enums/ModoIngreso.php app/Enums/CapacidadArcop.php app/Services/Servicios/ValidadorDeFichas.php; do php -l "$f" || exit 1; done'`
  → `No syntax errors detected` en los seis.
- Solo en el CI del PR (no se corre aquí): `tests/Feature/ConfiguracionPresenteTest.php` (arranca la app), Pint y PHPStan.

Criterios: los cuatro enums con claves TitleCase; `ConfiguracionPresenteTest` sigue en verde en el CI del PR (no se corre aquí).

## Tarea 2: tabla, modelo y estado efectivo

Archivos:
- Migración `create_servicios_catalogo_table` (nombre de tabla `servicios_catalogo`): `id`, `slug` único,
  `nombre`, `basado_en`, `resumen`, `nivel`, `estado`, `ingreso`, `arcop` (estas cuatro como `string(…, 30)`, **nunca**
  `->enum()`), `licencia`, `version_fijada`, `version_verificada_en` (date), `ram_mb` (unsignedInteger), `url_upstream`,
  `rastro_residual` (text nullable), `restauracion_por_elemento` (boolean, default false), `vigente` (boolean, default
  true), y ocho compuertas (timestamp nullable): `licencia_revisada_en`, `arcop_probado_en`, `restauracion_probada_en`,
  `retirar_probado_en`, `rol_cliente_revisado_en`, `salida_cerrada_probada_en`, `marca_aplicada_en`,
  `restauracion_elemento_probada_en`, más `timestamps`. Portable, sin `DB::statement`, con `down()`.
- `app/Models/ServicioCatalogo.php` (`$table = 'servicios_catalogo'`), `$fillable` explícito solo con las claves de la
  ficha más `vigente`, casts a los enums, fechas y booleanos, y:
  - `public const COMPUERTAS_DE_DISPONIBLE = ['licencia_revisada_en', 'arcop_probado_en', 'restauracion_probada_en', 'retirar_probado_en', 'rol_cliente_revisado_en', 'salida_cerrada_probada_en', 'marca_aplicada_en'];`
  - `public const COMPUERTAS = [...self::COMPUERTAS_DE_DISPONIBLE, 'restauracion_elemento_probada_en'];`
  - `public function estadoEfectivo(): EstadoCatalogo`.
- `database/factories/ServicioCatalogoFactory.php`: definición con slug único que cumpla el formato, `estado` a pedido,
  `ingreso` OIDC, `vigente` true, `restauracion_por_elemento` false y compuertas en `null`. Estados
  `disponibleConCompuertas()` (estado `Disponible` y las siete de `COMPUERTAS_DE_DISPONIBLE` en `now()`) y
  `sinCompuertas()` (las ocho de `COMPUERTAS` en `null`).

Regla de `estadoEfectivo()` (falla hacia lo honesto):
1. `vigente = false` → `Proximamente`.
2. Estado declarado `Proximamente` o `APedido` → se devuelve tal cual.
3. Estado declarado `Disponible` o `Piloto` con `ingreso = CuentaPropia` → `APedido` (§16: sin contraseña local para el
   cliente mientras César no decida otra cosa).
4. Estado declarado `Piloto` sin `licencia_revisada_en` → `APedido` (§16: «abogado antes de `piloto`»). Con ella → `Piloto`.
5. Estado declarado `Disponible` → `APedido` si se cumple cualquiera de estas condiciones:
   - alguna de las siete `COMPUERTAS_DE_DISPONIBLE` está en `null` (§4.0, §17.1, §17.7, §17.10). `marca_aplicada_en` no
     tiene excepción: los servicios «casi nada» de §17.10 también la registran;
   - `restauracion_probada_en` no es posterior a `now()->subDays(35)` (§16: restauración probada hace menos de 35 días);
   - `restauracion_por_elemento = true` y `restauracion_elemento_probada_en` es `null` (§17.7, §17.8).
6. En otro caso, el declarado.

Decisión sobre la restauración por elemento: **va como compuerta**, no fuera de alcance. Hay tres razones: §17.8 la
cuenta entre las compuertas que fijan el tope; la tabla nace en este carril, y agregarla después obliga a otra
migración y a reescribir `estadoEfectivo()` y sus tests; y cuesta una columna, un booleano de ficha y un test.

Las compuertas **no** están en `$fillable`: solo las cambia el operador (Tarea 5, con `forceFill`), y la sincronización
nunca las toca.

Test en `tests/Feature/Servicios/EstadoEfectivoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoCatalogo;
use App\Enums\ModoIngreso;
use App\Models\ServicioCatalogo;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('un disponible con las siete compuertas sigue disponible', function (): void {
    $servicio = ServicioCatalogo::factory()->disponibleConCompuertas()->create(['ingreso' => ModoIngreso::Oidc]);

    expect($servicio->estadoEfectivo())->toBe(EstadoCatalogo::Disponible);
});

it('un disponible al que le falta una compuerta baja a pedido', function (string $compuerta): void {
    $servicio = ServicioCatalogo::factory()->disponibleConCompuertas()->create(['ingreso' => ModoIngreso::Oidc]);
    $servicio->forceFill([$compuerta => null])->save();

    expect($servicio->fresh()->estadoEfectivo())->toBe(EstadoCatalogo::APedido);
})->with([
    'licencia_revisada_en',
    'arcop_probado_en',
    'restauracion_probada_en',
    'retirar_probado_en',
    'rol_cliente_revisado_en',
    'salida_cerrada_probada_en',
    'marca_aplicada_en',
]);

it('la restauración probada vence a los 35 días', function (int $dias, EstadoCatalogo $esperado): void {
    $servicio = ServicioCatalogo::factory()->disponibleConCompuertas()->create(['ingreso' => ModoIngreso::Oidc]);
    $servicio->forceFill(['restauracion_probada_en' => now()->subDays($dias)])->save();

    expect($servicio->fresh()->estadoEfectivo())->toBe($esperado);
})->with([
    'hace 34 días' => [34, EstadoCatalogo::Disponible],
    'hace 36 días' => [36, EstadoCatalogo::APedido],
]);

it('la restauración por elemento se exige solo donde la ficha la declara', function (): void {
    $servicio = ServicioCatalogo::factory()->disponibleConCompuertas()->create([
        'ingreso' => ModoIngreso::Oidc,
        'restauracion_por_elemento' => true,
    ]);

    expect($servicio->estadoEfectivo())->toBe(EstadoCatalogo::APedido);

    $servicio->forceFill(['restauracion_elemento_probada_en' => now()])->save();

    expect($servicio->fresh()->estadoEfectivo())->toBe(EstadoCatalogo::Disponible);
});

it('con cuenta propia nunca pasa de a pedido', function (EstadoCatalogo $declarado): void {
    $servicio = ServicioCatalogo::factory()->disponibleConCompuertas()->create([
        'estado' => $declarado,
        'ingreso' => ModoIngreso::CuentaPropia,
    ]);

    expect($servicio->estadoEfectivo())->toBe(EstadoCatalogo::APedido);
})->with([EstadoCatalogo::Disponible, EstadoCatalogo::Piloto]);

it('un piloto con ingreso único y licencia revisada no necesita las demás compuertas', function (): void {
    $servicio = ServicioCatalogo::factory()->sinCompuertas()->create([
        'estado' => EstadoCatalogo::Piloto,
        'ingreso' => ModoIngreso::Oidc,
    ]);
    $servicio->forceFill(['licencia_revisada_en' => now()])->save();

    expect($servicio->fresh()->estadoEfectivo())->toBe(EstadoCatalogo::Piloto);
});

it('un piloto sin licencia revisada baja a pedido', function (): void {
    $servicio = ServicioCatalogo::factory()->sinCompuertas()->create([
        'estado' => EstadoCatalogo::Piloto,
        'ingreso' => ModoIngreso::Oidc,
    ]);

    expect($servicio->estadoEfectivo())->toBe(EstadoCatalogo::APedido);
});

it('lo no vigente se muestra como próximamente', function (): void {
    $servicio = ServicioCatalogo::factory()->disponibleConCompuertas()->create([
        'ingreso' => ModoIngreso::Oidc,
        'vigente' => false,
    ]);

    expect($servicio->estadoEfectivo())->toBe(EstadoCatalogo::Proximamente);
});

it('la asignación masiva no toca las compuertas', function (): void {
    $servicio = ServicioCatalogo::factory()->sinCompuertas()->create();
    $servicio->fill([
        'licencia_revisada_en' => now(),
        'retirar_probado_en' => now(),
        'rol_cliente_revisado_en' => now(),
        'salida_cerrada_probada_en' => now(),
        'marca_aplicada_en' => now(),
        'restauracion_elemento_probada_en' => now(),
    ])->save();

    $fila = $servicio->fresh();
    expect($fila->licencia_revisada_en)->toBeNull()
        ->and($fila->retirar_probado_en)->toBeNull()
        ->and($fila->rol_cliente_revisado_en)->toBeNull()
        ->and($fila->salida_cerrada_probada_en)->toBeNull()
        ->and($fila->marca_aplicada_en)->toBeNull()
        ->and($fila->restauracion_elemento_probada_en)->toBeNull();
});
```

Test unitario puro (agregar; escribirlo primero), `tests/Unit/Servicios/EsquemaCatalogoTest.php`. No arranca la app ni
toca la base: lee la migración y usa reflexión. Es lo que da rojo y verde locales a esta tarea; el comportamiento de
`estadoEfectivo()` lo prueba `EstadoEfectivoTest` en el CI.

```php
<?php

declare(strict_types=1);

use App\Models\ServicioCatalogo;

function migracionDelCatalogoDeServicios(): string
{
    $archivos = glob(dirname(__DIR__, 3).'/database/migrations/*_create_servicios_catalogo_table.php') ?: [];
    expect($archivos)->toHaveCount(1);

    return (string) file_get_contents($archivos[0]);
}

/** @return list<string> */
function compuertasEsperadasDelCatalogo(): array
{
    return [
        'licencia_revisada_en', 'arcop_probado_en', 'restauracion_probada_en', 'retirar_probado_en',
        'rol_cliente_revisado_en', 'salida_cerrada_probada_en', 'marca_aplicada_en', 'restauracion_elemento_probada_en',
    ];
}

it('la migración declara la tabla, la ficha y las ocho compuertas', function (): void {
    $migracion = migracionDelCatalogoDeServicios();
    $columnas = [
        'slug', 'nombre', 'basado_en', 'resumen', 'nivel', 'estado', 'ingreso', 'arcop', 'licencia', 'version_fijada',
        'version_verificada_en', 'ram_mb', 'url_upstream', 'rastro_residual', 'restauracion_por_elemento', 'vigente',
        ...compuertasEsperadasDelCatalogo(),
    ];

    expect($migracion)->toContain("'servicios_catalogo'")
        ->and($migracion)->toContain('unique')
        ->and($migracion)->toContain('timestamps');

    foreach ($columnas as $columna) {
        expect($migracion)->toContain("'{$columna}'");
    }
});

it('la migración es portable: sin enum nativo ni SQL crudo, y con down', function (): void {
    $migracion = migracionDelCatalogoDeServicios();

    expect($migracion)->not->toContain('->enum(')
        ->and($migracion)->not->toContain('DB::statement')
        ->and($migracion)->toContain('function down');
});

it('el modelo separa las siete compuertas de disponible de la octava', function (): void {
    expect(ServicioCatalogo::COMPUERTAS_DE_DISPONIBLE)->toHaveCount(7)
        ->and(ServicioCatalogo::COMPUERTAS_DE_DISPONIBLE)->not->toContain('restauracion_elemento_probada_en')
        ->and(ServicioCatalogo::COMPUERTAS)->toEqualCanonicalizing(compuertasEsperadasDelCatalogo());
});

it('las compuertas no son asignables en masa y la ficha sí', function (): void {
    $fillable = (new ReflectionClass(ServicioCatalogo::class))->getDefaultProperties()['fillable'] ?? [];

    expect(array_intersect($fillable, ServicioCatalogo::COMPUERTAS))->toBe([])
        ->and($fillable)->toContain('slug', 'nombre', 'vigente', 'restauracion_por_elemento');
});

it('el modelo expone estadoEfectivo y la factory sus dos estados', function (): void {
    $factory = (string) file_get_contents(dirname(__DIR__, 3).'/database/factories/ServicioCatalogoFactory.php');

    expect(method_exists(ServicioCatalogo::class, 'estadoEfectivo'))->toBeTrue()
        ->and($factory)->toContain('function disponibleConCompuertas')
        ->and($factory)->toContain('function sinCompuertas');
});
```

Verificación local:
- Rojo, antes de implementar:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo 2 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && ./vendor/bin/pest tests/Unit/Servicios/EsquemaCatalogoTest.php'`
  → falla (no hay migración ni clase `App\Models\ServicioCatalogo`).
- Verde:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo 2 'cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && ./vendor/bin/pest tests/Unit/Servicios/EsquemaCatalogoTest.php'`
  → `Tests: 5 passed`, sin `failed`.
- Sintaxis:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo 2 'cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && for f in database/migrations/*_create_servicios_catalogo_table.php app/Models/ServicioCatalogo.php database/factories/ServicioCatalogoFactory.php; do php -l "$f" || exit 1; done'`
  → `No syntax errors detected` en los tres.
- Solo en el CI del PR (no se corre aquí): `tests/Feature/Servicios/EstadoEfectivoTest.php` (escrito literal, con
  `RefreshDatabase`), la migración sobre MariaDB y los casos por motor de `MigracionesPortablesTest` (el CI declara
  `PORTABILIDAD_*`), Pint y PHPStan.

## Tarea 3: fichas iniciales y comando `servicios:sincronizar`

Archivos:
- `resources/servicios/<slug>.json`: diez fichas, copiadas de esta tabla. Fuentes: §17 para estado, ingreso, ARCOP y
  las versiones de los kits (§17.3, §17.5, §17.6, §17.7, §17.8); §7.6 para la RAM; el informe de versiones para lo que
  la §17 no corrige.

| slug | nombre | basado_en | nivel | estado | ingreso | arcop | licencia | version_fijada | version_verificada_en | ram_mb | url_upstream |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `agenda` | Agenda | Easy!Appointments | destacado | a_pedido | cuenta_propia | manual | GPL-3.0 | 1.6.0 | 2026-12-01 | 512 | https://github.com/alextselegidis/easyappointments |
| `boletines` | Boletines | listmonk | destacado | piloto | oidc | automatica | AGPL-3.0 | v6.2.0 | 2026-11-30 | 400 | https://github.com/knadh/listmonk |
| `atencion` | Atención | Chatwoot CE | destacado | a_pedido | cuenta_propia | manual | MIT (edición CE) | 4.18.0 | 2026-12-01 | 4608 | https://github.com/chatwoot/chatwoot |
| `boveda` | Bóveda | Vaultwarden | destacado | proximamente | oidc | limitacion_declarada | AGPL-3.0 | 1.37.4 | 2026-12-01 | 256 | https://github.com/dani-garcia/vaultwarden |
| `metricas` | Métricas | Umami | destacado | a_pedido | cuenta_propia | limitacion_declarada | MIT | v3.5.0 | 2026-11-30 | 768 | https://github.com/umami-software/umami |
| `manual` | Manual interno | BookStack | destacado | piloto | oidc | manual | MIT | v26.09.3 | 2026-11-30 | 768 | https://codeberg.org/bookstack/bookstack |
| `firmas` | Firmas | DocuSeal | destacado | a_pedido | cuenta_propia | limitacion_declarada | AGPL-3.0 con términos 7(b) | 3.3.2 | 2026-12-01 | 1280 | https://github.com/docusealco/docuseal |
| `analitica` | Analítica | Metabase OSS | destacado | a_pedido | cuenta_propia | limitacion_declarada | AGPL-3.0 | 0.64.1 | 2026-12-01 | 2560 | https://github.com/metabase/metabase |
| `respaldo` | Respaldo | Kopia | catalogo | proximamente | sin_acceso | no_aplica | Apache-2.0 | v0.23.1 | 2026-11-30 | 2048 | https://github.com/kopia/kopia |
| `monitor` | Monitoreo | Uptime Kuma | catalogo | proximamente | sin_acceso | no_aplica | MIT | 2.5.12 | 2026-11-30 | 512 | https://github.com/louislam/uptime-kuma |

  Resúmenes (`resumen`): agenda «Reserva de horas en línea para tu negocio.»; boletines «Envío de boletines y campañas
  por correo a tus suscriptores.»; atencion «Bandeja común para atender a tus clientes por chat y correo.»; boveda
  «Gestor de contraseñas para tu equipo, cifrado de extremo a extremo.»; metricas «Estadísticas de visitas de tu sitio,
  sin cookies.»; manual «Manual interno y base de conocimiento de tu equipo.»; firmas «Envío de documentos para firmar
  en línea.»; analitica «Paneles y consultas sobre los datos de tu negocio.»; respaldo «Respaldo cifrado de cada
  servicio contratado.»; monitor «Sondeo de disponibilidad de cada servicio contratado.».

  `rastro_residual` (solo las cuatro con `limitacion_declarada`; el resto lo omite):
  - boveda: «Hefesto no puede leer la bóveda. El panel de administración va apagado: no hay procedimiento de supresión para quien ya no puede entrar.» (§17.3)
  - metricas: «Muestra visitas una por una y no tiene búsqueda ni borrado por persona.» (§17.7)
  - firmas: «Elimina por envío, no por persona, y no alcanza las copias ya enviadas por correo. Sin exportación por persona.» (§17.7)
  - analitica: «No borra cuentas, solo las desactiva: la supresión exige intervenir la base. Una alerta de una cuenta desactivada sigue enviándose.» (§17.7)

  `restauracion_por_elemento: true` solo en `firmas` (§17.7). El resto la omite.

  Por qué cada dato:
  - **Estado**: el piloto es Manual interno y Boletines (§17.8). Bóveda no sale de `proximamente` sin ensayar la
    restauración (§17.5), aunque su tope de §17.8 sea `disponible`. Agenda y Métricas (tope `piloto`) y Atención,
    Firmas y Analítica (tope `a_pedido`) se declaran `a_pedido`. Respaldo y Monitor no se venden solos (§4.3). Los
    topes de §17.8 se respetan al declarar el estado. No hay clave `tope` en la ficha: viviría en el mismo archivo
    que `estado` y no protegería nada que la revisión del archivo no proteja ya.
  - **Ingreso**: solo Manual interno, Boletines, Bóveda y Documentos admiten cuenta Hefesto (§17.7, línea 1064).
    Atención pasa a `cuenta_propia` porque su ingreso con contraseña sigue activo aunque exista el enlace de sesión.
  - **Versiones**: el kit de Agenda fija 1.6.0 (1.6.1 es beta según el kit, §17.6; manual de Agenda, línea 12);
    Bóveda 1.37.4 (§17.6); Firmas 3.3.2, Atención 4.18.0 y Analítica 0.64.1 (§17.7). Boletines, Manual interno,
    Métricas, Respaldo y Monitor salen del informe del 30-nov, que la §17 no corrige.
  - **ARCOP**: §17.3 y §17.7 corrigen la tabla de §8.2. El acceso de Agenda, Atención y Manual interno es manual, y
    Bóveda y Métricas pasan a limitación declarada.
  - **Documentos no tiene ficha**: «sigue sin anunciarse hasta tener el permiso» de marca (§17.7, tope «`piloto`, sin
    anunciar» en §17.8). Cualquier ficha vigente, incluso en `proximamente`, lo anunciaría. Ver «Fuera de alcance».
- `app/Console/Commands/SincronizarServiciosCommand.php`, firma `servicios:sincronizar {--comprobar}`.

Contrato del comando:
- Con `config('servicios.habilitado') = false` → mensaje «Servicios gestionados está apagado» y código 1, sin tocar
  la base.
- Lee `*.json` de `config('servicios.ruta_fichas')` en orden alfabético (solo archivos regulares de ese directorio, sin
  seguir enlaces simbólicos ni subdirectorios). Un archivo que no es JSON da `json:invalido`. El `slug` debe coincidir
  con el nombre del archivo; si no, da `slug:nombre_archivo`.
- Si **alguna** ficha es inválida o no es JSON: imprime `archivo: código` por cada error (ejemplo:
  `otro.json: slug:nombre_archivo`), código 1 y **no escribe nada**.
- Si todas valen: dentro de **una** `DB::transaction`, `updateOrCreate` por `slug` con `vigente = true` y
  `restauracion_por_elemento` (false si falta). Las filas con `vigente = true` cuyo slug ya no tiene ficha pasan a
  `vigente = false` (no se borran). Si una escritura falla a mitad, la transacción revierte todo. Si el comando
  captura la excepción para devolver código 1, la captura va **fuera** de la transacción. Nunca modifica las columnas
  de `ServicioCatalogo::COMPUERTAS`.
- `--comprobar`: valida e informa, código 0 o 1, sin escribir.
- Es idempotente: una segunda corrida no cambia `updated_at` de las filas iguales.

Test en `tests/Feature/Servicios/SincronizarServiciosTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\ServicioCatalogo;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\File;

uses(RefreshDatabase::class);

beforeEach(function (): void {
    $this->dir = storage_path('framework/testing/servicios-'.bin2hex(random_bytes(4)));
    File::ensureDirectoryExists($this->dir);
    config()->set('servicios.habilitado', true);
    config()->set('servicios.ruta_fichas', $this->dir);
});

afterEach(function (): void {
    File::deleteDirectory($this->dir);
});

function escribirFicha(string $dir, array $cambios = []): void
{
    $ficha = array_merge([
        'slug' => 'boletines',
        'nombre' => 'Boletines',
        'basado_en' => 'listmonk',
        'resumen' => 'Envío de boletines y campañas por correo.',
        'nivel' => 'destacado',
        'estado' => 'piloto',
        'ingreso' => 'oidc',
        'arcop' => 'automatica',
        'licencia' => 'AGPL-3.0',
        'version_fijada' => 'v6.2.0',
        'version_verificada_en' => '2026-11-30',
        'ram_mb' => 256,
        'url_upstream' => 'https://github.com/knadh/listmonk',
    ], $cambios);

    File::put($dir.'/'.$ficha['slug'].'.json', (string) json_encode($ficha));
}

it('carga las fichas válidas', function (): void {
    escribirFicha($this->dir);
    escribirFicha($this->dir, ['slug' => 'manual', 'nombre' => 'Manual interno', 'basado_en' => 'BookStack']);

    $this->artisan('servicios:sincronizar')->assertExitCode(0);

    expect(ServicioCatalogo::query()->where('vigente', true)->pluck('slug')->sort()->values()->all())
        ->toBe(['boletines', 'manual']);
});

it('es todo o nada: una ficha mala no deja escribir ninguna', function (): void {
    escribirFicha($this->dir);
    escribirFicha($this->dir, ['slug' => 'manual', 'nombre' => 'Manual interno', 'basado_en' => 'BookStack', 'ram_mb' => 1]);

    $this->artisan('servicios:sincronizar')
        ->expectsOutputToContain('manual.json: ram_mb:rango')
        ->assertExitCode(1);

    expect(ServicioCatalogo::query()->count())->toBe(0);
});

it('es todo o nada también si la base falla a mitad de la escritura', function (): void {
    escribirFicha($this->dir);
    escribirFicha($this->dir, ['slug' => 'manual', 'nombre' => 'Manual interno', 'basado_en' => 'BookStack']);
    ServicioCatalogo::saving(function (ServicioCatalogo $servicio): void {
        if ($servicio->slug === 'manual') {
            throw new RuntimeException('falla simulada de la base');
        }
    });

    try {
        $this->artisan('servicios:sincronizar')->run();
    } catch (RuntimeException) {
        // El comando puede propagar la excepción o convertirla en código 1: las dos valen.
    }

    expect(ServicioCatalogo::query()->count())->toBe(0);
});

it('rechaza un archivo que no es JSON', function (): void {
    File::put($this->dir.'/roto.json', '{no es json');
    escribirFicha($this->dir);

    $this->artisan('servicios:sincronizar')
        ->expectsOutputToContain('roto.json: json:invalido')
        ->assertExitCode(1);

    expect(ServicioCatalogo::query()->count())->toBe(0);
});

it('rechaza una ficha cuyo slug no coincide con el nombre del archivo', function (): void {
    escribirFicha($this->dir);
    File::move($this->dir.'/boletines.json', $this->dir.'/otro.json');

    $this->artisan('servicios:sincronizar')
        ->expectsOutputToContain('otro.json: slug:nombre_archivo')
        ->assertExitCode(1);

    expect(ServicioCatalogo::query()->count())->toBe(0);
});

it('lo que pierde su ficha queda no vigente, no se borra', function (): void {
    escribirFicha($this->dir);
    $this->artisan('servicios:sincronizar')->assertExitCode(0);
    File::delete($this->dir.'/boletines.json');
    escribirFicha($this->dir, ['slug' => 'manual', 'nombre' => 'Manual interno', 'basado_en' => 'BookStack']);

    $this->artisan('servicios:sincronizar')->assertExitCode(0);

    expect(ServicioCatalogo::query()->where('slug', 'boletines')->value('vigente'))->toBeFalse()
        ->and(ServicioCatalogo::query()->count())->toBe(2);
});

it('no pisa las compuertas que puso el operador', function (): void {
    escribirFicha($this->dir);
    $this->artisan('servicios:sincronizar')->assertExitCode(0);
    ServicioCatalogo::query()->where('slug', 'boletines')->firstOrFail()
        ->forceFill(['licencia_revisada_en' => '2026-12-01 10:00:00'])->save();

    escribirFicha($this->dir, ['resumen' => 'Boletines y campañas por correo, con listas.']);
    $this->artisan('servicios:sincronizar')->assertExitCode(0);

    $fila = ServicioCatalogo::query()->where('slug', 'boletines')->firstOrFail();
    expect($fila->licencia_revisada_en)->not->toBeNull()
        ->and($fila->resumen)->toBe('Boletines y campañas por correo, con listas.');
});

it('una segunda corrida no toca las filas que no cambiaron', function (): void {
    escribirFicha($this->dir);
    $this->artisan('servicios:sincronizar')->assertExitCode(0);
    $antes = ServicioCatalogo::query()->where('slug', 'boletines')->value('updated_at');

    $this->travel(10)->minutes();
    $this->artisan('servicios:sincronizar')->assertExitCode(0);

    expect(ServicioCatalogo::query()->where('slug', 'boletines')->value('updated_at'))->toBe($antes);
});

it('--comprobar valida sin escribir', function (): void {
    escribirFicha($this->dir);

    $this->artisan('servicios:sincronizar --comprobar')->assertExitCode(0);

    expect(ServicioCatalogo::query()->count())->toBe(0);
});

it('apagado no hace nada', function (): void {
    config()->set('servicios.habilitado', false);
    escribirFicha($this->dir);

    $this->artisan('servicios:sincronizar')->assertExitCode(1);

    expect(ServicioCatalogo::query()->count())->toBe(0);
});

it('no sigue enlaces simbólicos fuera del directorio de fichas', function (): void {
    $fuera = storage_path('framework/testing/fuera-'.bin2hex(random_bytes(4)).'.json');
    File::put($fuera, '{"slug":"intruso"}');
    symlink($fuera, $this->dir.'/intruso.json');
    escribirFicha($this->dir);

    $this->artisan('servicios:sincronizar')->assertExitCode(0);
    File::delete($fuera);

    expect(ServicioCatalogo::query()->pluck('slug')->all())->toBe(['boletines']);
});

it('las fichas que vienen en el repositorio son todas válidas', function (): void {
    config()->set('servicios.ruta_fichas', resource_path('servicios'));

    $this->artisan('servicios:sincronizar --comprobar')->assertExitCode(0);

    expect(count(File::glob(resource_path('servicios').'/*.json')))->toBeGreaterThanOrEqual(9);
});

it('las fichas del repositorio siguen los estados, el ingreso y las versiones de la §17', function (): void {
    $fichas = collect(File::glob(resource_path('servicios').'/*.json'))
        ->mapWithKeys(function (string $ruta): array {
            $ficha = json_decode((string) file_get_contents($ruta), true, 512, JSON_THROW_ON_ERROR);

            return [$ficha['slug'] => $ficha];
        })
        ->sortKeys();

    expect($fichas->keys()->all())->toBe([
        'agenda', 'analitica', 'atencion', 'boletines', 'boveda', 'firmas', 'manual', 'metricas', 'monitor', 'respaldo',
    ]);

    expect($fichas->map(fn (array $f): string => $f['estado'])->all())->toBe([
        'agenda' => 'a_pedido',
        'analitica' => 'a_pedido',
        'atencion' => 'a_pedido',
        'boletines' => 'piloto',
        'boveda' => 'proximamente',
        'firmas' => 'a_pedido',
        'manual' => 'piloto',
        'metricas' => 'a_pedido',
        'monitor' => 'proximamente',
        'respaldo' => 'proximamente',
    ]);

    expect($fichas->map(fn (array $f): string => $f['ingreso'])->all())->toBe([
        'agenda' => 'cuenta_propia',
        'analitica' => 'cuenta_propia',
        'atencion' => 'cuenta_propia',
        'boletines' => 'oidc',
        'boveda' => 'oidc',
        'firmas' => 'cuenta_propia',
        'manual' => 'oidc',
        'metricas' => 'cuenta_propia',
        'monitor' => 'sin_acceso',
        'respaldo' => 'sin_acceso',
    ]);

    expect($fichas->only(['agenda', 'analitica', 'atencion', 'boveda', 'firmas'])
        ->map(fn (array $f): string => $f['version_fijada'])->all())->toBe([
            'agenda' => '1.6.0',
            'analitica' => '0.64.1',
            'atencion' => '4.18.0',
            'boveda' => '1.37.4',
            'firmas' => '3.3.2',
        ]);

    expect($fichas->filter(fn (array $f): bool => ($f['restauracion_por_elemento'] ?? false) === true)->keys()->all())
        ->toBe(['firmas']);
});
```

Test unitario puro (agregar; escribirlo primero), `tests/Unit/Servicios/FichasDelRepositorioTest.php`. Lee solo
`resources/servicios/*.json` y usa el validador; no arranca la app ni toca la base. Repite literal, sin base, la
comprobación de la §17 del test `SincronizarServiciosTest` (que queda como está, para el CI).

```php
<?php

declare(strict_types=1);

use App\Services\Servicios\ValidadorDeFichas;

/** @return array<string, array<string, mixed>> fichas del repositorio por nombre de archivo */
function fichasDelRepositorioDeServicios(): array
{
    $fichas = [];

    foreach (glob(dirname(__DIR__, 3).'/resources/servicios/*.json') ?: [] as $ruta) {
        $fichas[basename($ruta, '.json')] = json_decode((string) file_get_contents($ruta), true, 512, JSON_THROW_ON_ERROR);
    }

    ksort($fichas);

    return $fichas;
}

it('cada ficha del repositorio pasa el validador y su slug es el nombre del archivo', function (): void {
    $fichas = fichasDelRepositorioDeServicios();
    $errores = [];

    foreach ($fichas as $archivo => $ficha) {
        $malos = (new ValidadorDeFichas)->validar($ficha);

        if (($ficha['slug'] ?? null) !== $archivo) {
            $malos[] = 'slug:nombre_archivo';
        }

        if ($malos !== []) {
            $errores[$archivo.'.json'] = $malos;
        }
    }

    expect($fichas)->not->toBeEmpty()
        ->and($errores)->toBe([]);
});

it('las fichas del repositorio siguen los estados, el ingreso y las versiones de la §17', function (): void {
    $fichas = collect(fichasDelRepositorioDeServicios())->sortKeys();

    expect($fichas->keys()->all())->toBe([
        'agenda', 'analitica', 'atencion', 'boletines', 'boveda', 'firmas', 'manual', 'metricas', 'monitor', 'respaldo',
    ]);

    expect($fichas->map(fn (array $f): string => $f['estado'])->all())->toBe([
        'agenda' => 'a_pedido',
        'analitica' => 'a_pedido',
        'atencion' => 'a_pedido',
        'boletines' => 'piloto',
        'boveda' => 'proximamente',
        'firmas' => 'a_pedido',
        'manual' => 'piloto',
        'metricas' => 'a_pedido',
        'monitor' => 'proximamente',
        'respaldo' => 'proximamente',
    ]);

    expect($fichas->map(fn (array $f): string => $f['ingreso'])->all())->toBe([
        'agenda' => 'cuenta_propia',
        'analitica' => 'cuenta_propia',
        'atencion' => 'cuenta_propia',
        'boletines' => 'oidc',
        'boveda' => 'oidc',
        'firmas' => 'cuenta_propia',
        'manual' => 'oidc',
        'metricas' => 'cuenta_propia',
        'monitor' => 'sin_acceso',
        'respaldo' => 'sin_acceso',
    ]);

    expect($fichas->only(['agenda', 'analitica', 'atencion', 'boveda', 'firmas'])
        ->map(fn (array $f): string => $f['version_fijada'])->all())->toBe([
            'agenda' => '1.6.0',
            'analitica' => '0.64.1',
            'atencion' => '4.18.0',
            'boveda' => '1.37.4',
            'firmas' => '3.3.2',
        ]);

    expect($fichas->filter(fn (array $f): bool => ($f['restauracion_por_elemento'] ?? false) === true)->keys()->all())
        ->toBe(['firmas']);
});

it('las cuatro limitaciones declaradas traen su rastro y Documentos no tiene ficha', function (): void {
    $fichas = collect(fichasDelRepositorioDeServicios());
    $limitadas = $fichas->filter(fn (array $f): bool => $f['arcop'] === 'limitacion_declarada');

    expect($limitadas->keys()->sort()->values()->all())->toBe(['analitica', 'boveda', 'firmas', 'metricas'])
        ->and($limitadas->every(fn (array $f): bool => trim((string) ($f['rastro_residual'] ?? '')) !== ''))->toBeTrue()
        ->and($fichas->has('documentos'))->toBeFalse();
});
```

Verificación local:
- Rojo, antes de crear las fichas:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo 3 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && ./vendor/bin/pest tests/Unit/Servicios/FichasDelRepositorioTest.php'`
  → falla (no hay fichas en `resources/servicios`).
- Verde:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo 3 'cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && ./vendor/bin/pest tests/Unit/Servicios'`
  → `Tests: 29 passed` (21 + 5 + 3), sin `failed`.
- Sintaxis:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo 3 'cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && php -l app/Console/Commands/SincronizarServiciosCommand.php'`
  → `No syntax errors detected`.
- Solo en el CI del PR (no se corre aquí): `tests/Feature/Servicios/SincronizarServiciosTest.php` (comando, transacción,
  enlaces simbólicos, idempotencia; con `RefreshDatabase`), Pint y PHPStan.

## Tarea 4: lectura del catálogo para el portal

Archivos:
- `app/Http/Controllers/Api/V1/CatalogoServiciosController.php` (invocable).
- `routes/api.php`: `Route::get('/catalogo/servicios', CatalogoServiciosController::class)->name('catalogo.servicios')`
  **dentro** del grupo existente de la línea 45 (hereda `headless.token`, `mfa`, `sin-cache`). No se crea un grupo
  nuevo ni un endpoint anónimo.
- `schemas/openapi/headless-v1.json`: el path nuevo `/catalogo/servicios` con `operationId: "catalogoServicios"`.
  `info.version` sigue en `1.0.0`.
- `presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json`: copia **byte a byte** del anterior
  (`FrontendAstroReactTest.php:197`). `hefesto-api.generated.ts` no cambia, porque el generador solo usa `apiVersion` e
  `info.version`. No se edita.

Contrato de la respuesta (200):
```json
{"generado_en": "2026-12-01T16:00:00+00:00",
 "servicios": [{"slug": "boletines", "nombre": "Boletines", "basado_en": "listmonk", "resumen": "…",
                "nivel": "destacado", "estado": "piloto", "ingreso": "oidc", "arcop": "automatica",
                "licencia": "AGPL-3.0", "rastro_residual": null}]}
```
- `estado` es el **efectivo** (`estadoEfectivo()`), nunca el declarado.
- Solo filas `vigente = true`, ordenadas por nivel (destacado, catalogo, a_pedido) y luego `nombre`.
- **Nunca** salen: `id`, `ram_mb`, `version_fijada`, `version_verificada_en`, `url_upstream`, `restauracion_por_elemento`,
  las ocho compuertas, `vigente`, `created_at`, `updated_at`.
- Con `config('servicios.habilitado') = false` → 404.

Test en `tests/Feature/Servicios/CatalogoServiciosApiTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoCatalogo;
use App\Enums\ModoIngreso;
use App\Enums\NivelServicio;
use App\Models\HeadlessApiToken;
use App\Models\ServicioCatalogo;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

beforeEach(function (): void {
    config()->set('headless.enabled', true);
    config()->set('headless.require_tunnel_or_vpn_for_api', true);
    config()->set('headless.vpn_cidrs', ['100.64.0.0/10']);
    config()->set('servicios.habilitado', true);
    $this->token = HeadlessApiToken::issue('catalogo', ['read:ssg'])['plainTextToken'];
});

function pedirCatalogo(object $test, ?string $token): \Illuminate\Testing\TestResponse
{
    $pedido = $test->withServerVariables(['REMOTE_ADDR' => '100.64.10.5']);

    return ($token === null ? $pedido : $pedido->withToken($token))->getJson('/api/v1/catalogo/servicios');
}

it('sin token no entrega el catálogo', function (): void {
    expect(pedirCatalogo($this, null)->status())->toBeIn([401, 403]);
});

it('entrega el estado efectivo y no el declarado', function (): void {
    ServicioCatalogo::factory()->sinCompuertas()->create([
        'slug' => 'agenda', 'nombre' => 'Agenda', 'nivel' => NivelServicio::Destacado,
        'estado' => EstadoCatalogo::Disponible, 'ingreso' => ModoIngreso::Oidc,
    ]);

    pedirCatalogo($this, $this->token)
        ->assertOk()
        ->assertJsonPath('servicios.0.slug', 'agenda')
        ->assertJsonPath('servicios.0.estado', 'a_pedido');
});

it('no expone datos internos', function (): void {
    ServicioCatalogo::factory()->disponibleConCompuertas()->create(['ingreso' => ModoIngreso::Oidc]);

    $servicio = pedirCatalogo($this, $this->token)->assertOk()->json('servicios.0');

    expect(array_keys($servicio))->toEqualCanonicalizing([
        'slug', 'nombre', 'basado_en', 'resumen', 'nivel', 'estado', 'ingreso', 'arcop', 'licencia', 'rastro_residual',
    ]);
});

it('omite lo no vigente y ordena por nivel y nombre', function (): void {
    ServicioCatalogo::factory()->create(['slug' => 'zeta', 'nombre' => 'Zeta', 'nivel' => NivelServicio::Destacado]);
    ServicioCatalogo::factory()->create(['slug' => 'alfa', 'nombre' => 'Alfa', 'nivel' => NivelServicio::APedido]);
    ServicioCatalogo::factory()->create(['slug' => 'beta', 'nombre' => 'Beta', 'nivel' => NivelServicio::Destacado]);
    ServicioCatalogo::factory()->create(['slug' => 'oculto', 'nombre' => 'Oculto', 'vigente' => false]);

    expect(collect(pedirCatalogo($this, $this->token)->assertOk()->json('servicios'))->pluck('slug')->all())
        ->toBe(['beta', 'zeta', 'alfa']);
});

it('apagado responde 404', function (): void {
    config()->set('servicios.habilitado', false);

    pedirCatalogo($this, $this->token)->assertNotFound();
});

it('el contrato OpenAPI declara la operación', function (): void {
    $openapi = json_decode((string) file_get_contents(base_path('schemas/openapi/headless-v1.json')), true);
    $ids = collect($openapi['paths'] ?? [])->flatMap(fn (array $path): array => array_column($path, 'operationId'));

    expect($ids->all())->toContain('catalogoServicios');
});
```

Test unitario puro (agregar; escribirlo primero), `tests/Unit/Servicios/CatalogoApiContratoTest.php`. Solo lee archivos
del repo (OpenAPI, rutas, controlador); no arranca la app ni toca la base.

```php
<?php

declare(strict_types=1);

use App\Models\ServicioCatalogo;

function fuenteDelCatalogoApi(string $ruta): string
{
    return (string) file_get_contents(dirname(__DIR__, 3).'/'.$ruta);
}

it('el contrato OpenAPI declara la operación y no cambia la versión', function (): void {
    $openapi = json_decode(fuenteDelCatalogoApi('schemas/openapi/headless-v1.json'), true, 512, JSON_THROW_ON_ERROR);

    expect($openapi['paths']['/catalogo/servicios']['get']['operationId'] ?? null)->toBe('catalogoServicios')
        ->and($openapi['info']['version'] ?? null)->toBe('1.0.0');
});

it('la copia del contrato en el preset de Astro es idéntica byte a byte', function (): void {
    expect(fuenteDelCatalogoApi('presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json'))
        ->toBe(fuenteDelCatalogoApi('schemas/openapi/headless-v1.json'));
});

it('la ruta del catálogo vive dentro del grupo con token, segundo factor y sin caché', function (): void {
    $rutas = fuenteDelCatalogoApi('routes/api.php');
    $grupo = strpos($rutas, 'headless.token');
    $ruta = strpos($rutas, "'/catalogo/servicios'");

    expect($grupo)->not->toBeFalse()
        ->and($ruta)->not->toBeFalse()
        ->and($ruta)->toBeGreaterThan($grupo)
        ->and($rutas)->toContain("->name('catalogo.servicios')");
});

it('el controlador entrega el estado efectivo y nunca datos internos', function (): void {
    $controlador = fuenteDelCatalogoApi('app/Http/Controllers/Api/V1/CatalogoServiciosController.php');

    expect($controlador)->toContain('estadoEfectivo()')
        ->and($controlador)->toContain("'rastro_residual'");

    foreach (['ram_mb', 'version_fijada', 'version_verificada_en', 'url_upstream', 'restauracion_por_elemento', ...ServicioCatalogo::COMPUERTAS] as $interno) {
        expect($controlador)->not->toContain("'{$interno}'");
    }
});
```

Verificación local:
- Rojo, antes de implementar:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo 4 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && ./vendor/bin/pest tests/Unit/Servicios/CatalogoApiContratoTest.php'`
  → falla (no existe el path `/catalogo/servicios` ni el controlador).
- Verde:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo 4 'cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && ./vendor/bin/pest tests/Unit/Servicios/CatalogoApiContratoTest.php'`
  → `Tests: 4 passed`, sin `failed`.
- Copia byte a byte del contrato:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo 4 'cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && cmp schemas/openapi/headless-v1.json presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json'`
  → sin salida, código 0.
- Sintaxis:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo 4 'cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && for f in app/Http/Controllers/Api/V1/CatalogoServiciosController.php routes/api.php; do php -l "$f" || exit 1; done'`
  → `No syntax errors detected` en los dos.
- Solo en el CI del PR (no se corre aquí): `tests/Feature/Servicios/CatalogoServiciosApiTest.php`,
  `ApiExigeSegundoFactorTest`, `FronteraDeRolTest`, `HeadlessBoundarySecurityTest`, `HeadlessListaPermitidaTest`,
  `PantallasAutenticadasSinCacheTest`, `tests/Generador/FrontendAstroReactTest.php`, `HeadlessApiAutoEndpointsTest`, el
  `generate-api-client.mjs --check` que ellos ejercitan, Pint y PHPStan.

Si el CI del PR muestra que el token de prueba necesita otra habilidad que `read:ssg` para este grupo, se corrige en una
ronda posterior con la que el middleware ya exige para `/api/v1/schema`; **no** se relaja el middleware.
## Tarea 5: panel del operador

Archivos:
- `app/Policies/ServicioCatalogoPolicy.php`: **solo** `viewAny`, `view` y `update`, con firma `(AuthUser $authUser): bool`
  como `UserPolicy`, y permisos literales en la nomenclatura Shield del repo (snake con `_`). Confirma el nombre exacto
  con `FilamentShield` antes de escribirlo; lo esperado es `view_any_servicio_catalogo`, `view_servicio_catalogo` y
  `update_servicio_catalogo`. **No** declares `create`, `delete`, `restore` ni `forceDelete`: un método que niega
  siempre rompe `PoliciesCubrenTodoTest`, y con super_admin no frenaría nada.
- `app/Filament/Resources/ServicioCatalogoResource.php` + `Pages/ListServiciosCatalogo.php` y
  `Pages/EditServicioCatalogo.php`, grupo de navegación `'Sistema'`. La tabla muestra nombre, basado en, nivel,
  estado declarado, **estado efectivo** y las ocho compuertas (como columnas ocultables). El formulario de edición
  **solo** permite las ocho compuertas (fecha y hora, anulables). La de `marca_aplicada_en` lleva una ayuda: «También
  en servicios "casi nada" (§17.10): marca Hefesto solo en lo propio». El resto va de solo lectura. Sin acción de crear
  ni de borrar. Overrides obligatorios en el Resource, porque frenan también a super_admin:

  ```php
  public static function canViewAny(): bool
  {
      return (bool) config('servicios.habilitado') && parent::canViewAny();
  }

  public static function shouldRegisterNavigation(): bool
  {
      return static::canViewAny();
  }

  public static function canEdit(Model $record): bool
  {
      return (bool) config('servicios.habilitado') && parent::canEdit($record);
  }

  public static function canCreate(): bool
  {
      return false;
  }

  public static function canDelete(Model $record): bool
  {
      return false;
  }

  public static function canDeleteAny(): bool
  {
      return false;
  }
  ```
- `EditServicioCatalogo::handleRecordUpdate()` guarda solo las compuertas con `forceFill`, porque `update($data)` las
  descartaría (no están en `$fillable`):

  ```php
  protected function handleRecordUpdate(Model $record, array $data): Model
  {
      $record->forceFill(Arr::only($data, ServicioCatalogo::COMPUERTAS))->save();

      return $record;
  }
  ```
  Sin `DeleteAction` en `getHeaderActions()`.
- `database/seeders/RolesSeeder.php`: constante
  `public const PERMISOS_SERVICIOS_CATALOGO = ['view_any_servicio_catalogo', 'view_servicio_catalogo', 'update_servicio_catalogo'];`.
  Los tres se crean con `Permission::firstOrCreate(['name' => $perm, 'guard_name' => 'web'])` en el mismo bucle de
  `access_panel_admin`, y se suman a `administrator` en
  `$admin->syncPermissions(['access_panel_admin', ...self::PERMISOS_SERVICIOS_CATALOGO, ...$this->permisosDeAdministrador()])`.
  El camino de `permisosDeAdministrador()` reparte solo páginas y widgets, así que no basta.
- `config/filament-shield.php`: en `resources.manage`, agregar
  `ServicioCatalogoResource::class => ['viewAny', 'view', 'update']` (con su `use`), para que `shield:generate` no cree
  nueve permisos que nadie usa.
- `tests/Feature/PoliciesCubrenTodoTest.php`: `toHaveCount(4, …)` pasa a `toHaveCount(5, …)` y el comentario «con las
  cuatro policies locales» pasa a «cinco». Nada más.
- El Resource **no** entra a la lista permitida de `/api/v1/resources`.

Test en `tests/Feature/Servicios/ServicioCatalogoPanelTest.php`:

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\ServicioCatalogoResource;
use App\Filament\Resources\ServicioCatalogoResource\Pages\EditServicioCatalogo;
use App\Models\ServicioCatalogo;
use App\Models\User;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Livewire\Livewire;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

beforeEach(function (): void {
    config()->set('servicios.habilitado', true);
    $this->seed(RolesSeeder::class);
    $this->admin = User::factory()->create();
    $this->admin->assignRole('administrator');
    $this->jefe = User::factory()->create();
    $this->jefe->assignRole(Role::findOrCreate('super_admin', 'web'));
    $this->sinPermiso = User::factory()->create();
});

it('sin permiso no ve el recurso ni en el menú', function (): void {
    $this->actingAs($this->sinPermiso);

    expect(ServicioCatalogoResource::canViewAny())->toBeFalse()
        ->and(ServicioCatalogoResource::shouldRegisterNavigation())->toBeFalse();
});

it('el administrador lo ve con el módulo encendido, y apagado no lo ve nadie, ni super_admin', function (): void {
    $servicio = ServicioCatalogo::factory()->create();

    $this->actingAs($this->admin);
    expect(ServicioCatalogoResource::canViewAny())->toBeTrue()
        ->and(ServicioCatalogoResource::canEdit($servicio))->toBeTrue();

    config()->set('servicios.habilitado', false);

    foreach ([$this->admin, $this->jefe] as $usuario) {
        $this->actingAs($usuario);

        expect(ServicioCatalogoResource::canViewAny())->toBeFalse()
            ->and(ServicioCatalogoResource::shouldRegisterNavigation())->toBeFalse()
            ->and(ServicioCatalogoResource::canEdit($servicio))->toBeFalse();
    }
});

it('nadie crea ni borra servicios desde el panel, ni super_admin', function (): void {
    $servicio = ServicioCatalogo::factory()->create();

    foreach ([$this->admin, $this->jefe] as $usuario) {
        $this->actingAs($usuario);

        expect(ServicioCatalogoResource::canCreate())->toBeFalse()
            ->and(ServicioCatalogoResource::canDelete($servicio))->toBeFalse()
            ->and(ServicioCatalogoResource::canDeleteAny())->toBeFalse();
    }
});

it('el operador marca compuertas y no puede cambiar lo que viene de la ficha', function (): void {
    $servicio = ServicioCatalogo::factory()->sinCompuertas()->create(['nombre' => 'Agenda', 'ram_mb' => 512]);
    $this->actingAs($this->admin);

    Livewire::test(EditServicioCatalogo::class, ['record' => $servicio->getRouteKey()])
        ->fillForm([
            'licencia_revisada_en' => '2026-12-01 10:00:00',
            'marca_aplicada_en' => '2026-12-01 11:00:00',
            'nombre' => 'Otro',
            'ram_mb' => 1,
        ])
        ->call('save')
        ->assertHasNoFormErrors();

    $fila = $servicio->fresh();
    expect($fila->licencia_revisada_en)->not->toBeNull()
        ->and($fila->marca_aplicada_en)->not->toBeNull()
        ->and($fila->nombre)->toBe('Agenda')
        ->and($fila->ram_mb)->toBe(512);
});
```

Test unitario puro (agregar; escribirlo primero), `tests/Unit/Servicios/PanelCatalogoEstaticoTest.php`. Solo lee el
código fuente del panel; no arranca la app, ni Livewire, ni la base. Los nombres de permisos son los de la
nomenclatura Shield del repo: confírmalos **leyendo** `tests/Feature/NomenclaturaPermisosShieldTest.php` y
`app/Policies/UserPolicy.php` (sin correr nada) y, si difieren de los esperados, usa los del repo en la policy, en el
seeder y en este test.

```php
<?php

declare(strict_types=1);

function fuenteDelPanelDeServicios(string $ruta): string
{
    return (string) file_get_contents(dirname(__DIR__, 3).'/'.$ruta);
}

it('la policy solo declara viewAny, view y update, con permisos literales', function (): void {
    $policy = fuenteDelPanelDeServicios('app/Policies/ServicioCatalogoPolicy.php');
    preg_match_all('/public function (\w+)\(/', $policy, $metodos);

    expect($metodos[1])->toEqualCanonicalizing(['viewAny', 'view', 'update'])
        ->and($policy)->toContain("'view_any_servicio_catalogo'")
        ->and($policy)->toContain("'view_servicio_catalogo'")
        ->and($policy)->toContain("'update_servicio_catalogo'");
});

it('el recurso frena el módulo apagado, crear y borrar, también a super_admin', function (): void {
    $recurso = fuenteDelPanelDeServicios('app/Filament/Resources/ServicioCatalogoResource.php');

    foreach ([
        'canViewAny(): bool', 'shouldRegisterNavigation(): bool', 'canEdit(Model $record): bool',
        'canCreate(): bool', 'canDelete(Model $record): bool', 'canDeleteAny(): bool',
    ] as $firma) {
        expect($recurso)->toContain("public static function {$firma}");
    }

    expect($recurso)->toContain("config('servicios.habilitado')")
        ->and($recurso)->toContain("'Sistema'");
});

it('la edición guarda solo las compuertas con forceFill y no ofrece borrar', function (): void {
    $edicion = fuenteDelPanelDeServicios('app/Filament/Resources/ServicioCatalogoResource/Pages/EditServicioCatalogo.php');

    expect($edicion)->toContain('forceFill(Arr::only($data, ServicioCatalogo::COMPUERTAS))')
        ->and($edicion)->not->toContain('DeleteAction');
});

it('el seeder reparte los tres permisos y shield no genera los demás', function (): void {
    $seeder = fuenteDelPanelDeServicios('database/seeders/RolesSeeder.php');
    $shield = fuenteDelPanelDeServicios('config/filament-shield.php');

    expect($seeder)->toContain('PERMISOS_SERVICIOS_CATALOGO')
        ->and($seeder)->toContain("'view_any_servicio_catalogo'")
        ->and($seeder)->toContain("'view_servicio_catalogo'")
        ->and($seeder)->toContain("'update_servicio_catalogo'")
        ->and($shield)->toContain("ServicioCatalogoResource::class => ['viewAny', 'view', 'update']");
});

it('el candado de policies cuenta cinco', function (): void {
    expect(fuenteDelPanelDeServicios('tests/Feature/PoliciesCubrenTodoTest.php'))->toContain('toHaveCount(5');
});
```

Verificación local:
- Rojo, antes de implementar:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo 5 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && ./vendor/bin/pest tests/Unit/Servicios/PanelCatalogoEstaticoTest.php'`
  → falla (no existen la policy ni el recurso).
- Verde:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo 5 'cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && ./vendor/bin/pest tests/Unit/Servicios/PanelCatalogoEstaticoTest.php'`
  → `Tests: 5 passed`, sin `failed`.
- Sintaxis:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo 5 'cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && for f in app/Policies/ServicioCatalogoPolicy.php app/Filament/Resources/ServicioCatalogoResource.php app/Filament/Resources/ServicioCatalogoResource/Pages/ListServiciosCatalogo.php app/Filament/Resources/ServicioCatalogoResource/Pages/EditServicioCatalogo.php database/seeders/RolesSeeder.php config/filament-shield.php tests/Feature/PoliciesCubrenTodoTest.php; do php -l "$f" || exit 1; done'`
  → `No syntax errors detected` en los siete.
- Solo en el CI del PR (no se corre aquí): `tests/Feature/Servicios/ServicioCatalogoPanelTest.php` (Livewire, seeders y
  base) y los candados `ArquitecturaDelPanelTest`, `ConvencionPermisosPanelTest`, `PoliciesCubrenTodoTest`,
  `PoliciesDelPanelTest`, `NingunPermisoHuerfanoTest`, `NomenclaturaPermisosShieldTest`, `GateBeforeUnicoTest`, Pint y PHPStan.

Si el CI del PR muestra que `fillForm` rechaza claves de campos deshabilitados, se corrige en una ronda posterior dejando
en el test solo `licencia_revisada_en` y `marca_aplicada_en` en `fillForm` y conservando las cuatro aserciones finales:
lo que se prueba es que la ficha no cambia.

## Cierre (tarea `final`) — sin carga en el Xeon

1. El constructor termina con `git status --short` limpio salvo `.superpowers/`, un commit por tarea
   (`git log --oneline origin/develop..HEAD`), **sin `git push` y sin suites**: no corre Pint, PHPStan, la suite Pest
   completa, `red-team-fuzzer` ni `universal-pattern-detector`.
2. Además: una entrada en `CHANGELOG.md` («Catálogo de servicios gestionados, apagado por omisión») y un párrafo en
   `README.md` o en el documento de operación que corresponda diciendo cómo se enciende
   (`SERVICIOS_GESTIONADOS_HABILITADO=true`) y cómo se sincroniza (`php artisan servicios:sincronizar`). Van en el último
   commit, con `php -l` si tocan PHP (no es el caso de estos dos).
3. Luego el coordinador hace push, abre el PR a `develop` y registra:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo final 'gh pr checks <N> --watch --fail-fast -R buguenocesar92/hefesto-scaffold'`
   con todos los checks `pass`/`skipping` y `headRefOid` = HEAD local.
4. Lo que verifica el CI del PR (`.github/workflows/ci.yml`): Pint (`pint --test`), PHPStan nivel 8 sin baseline,
   `composer audit`, las migraciones sobre MariaDB, la suite Pest completa (incluye `tests/Feature/Servicios/*`, los
   candados de policies y de la API, `FrontendAstroReactTest`, y los casos por motor de `MigracionesPortablesTest` en
   MariaDB y Postgres, porque el CI declara `PORTABILIDAD_*`), Trivy y gitleaks. **Ese CI tiene que estar en verde antes
   de fusionar.**

## Regla de seguridad del constructor (1-dic noche, obligatoria; incidente de lectura de claves ajenas)

- **Prohibido** ejecutar `docker`, `docker compose`, `podman` o `nerdctl` directamente, e inspeccionar contenedores,
  procesos o servicios ajenos (`docker inspect`, `docker exec`, `docker ps`, `ps e`, `/proc/*/environ`, `systemctl show`).
- **Prohibido** leer el entorno, las variables o las credenciales de otros procesos, contenedores, usuarios o repos:
  `.env*`, `printenv` de terceros, cualquier variable `*_PASSWORD`, `*_TOKEN`, `*_KEY`, `*_SECRET`.
- **Prohibido** editar a mano `verificacion.txt` o cualquier archivo bajo `.superpowers/` o `~/.local/state/`.
  Ese registro solo lo escribe `verificar.sh`.
- **Motor de pruebas fijo:** solo los comandos de verificación literales de este plan, sin cambiar argumentos ni
  variables. No se definen `TEST_AISLADO_DB`, `TEST_AISLADO_IMAGEN`, `HEFESTO_REGISTRO` ni otra variable que elija
  contenedor, imagen o base, salvo las que el plan escribe literalmente. Si el script del plan usa docker por dentro,
  se llama tal cual; el constructor no replica ni depura esos pasos a mano.
- Si un comando del plan falla por algo que exigiría romper una de estas reglas (stack caído, contenedor que no
  existe, credencial que falta), **no se improvisa**: se escribe `bloqueo.md` con el error literal y se para.

## Fuera de alcance

- Órdenes de alta, instancias, ejecutor, cobro, OIDC y conectores ARCOP (carriles S0, S2–S6).
- Las fichas de los niveles «catálogo» y «a pedido» (unas 40): carril propio de datos, después de este.
- La ficha de **Documentos** (Nextcloud): no se carga hasta tener el permiso escrito de marca (§6.2 regla 5, §17.7).
  Cuando entre, lleva `restauracion_por_elemento: true` y estado no mayor que `piloto` (§17.8).
- La página del catálogo en el portal y cualquier pantalla pública nueva (lleva parada con César). Mostrar en la fuente
  pública los avisos de marca visible o de restauración por elemento también queda para esa página.
- Empaquetar el módulo como preset opcional o excluirlo de los proyectos generados: decisión compartida con la
  plataforma unificada (PU-0). Aquí nace apagado por configuración.
- Calcular el estado con el informe de estado del nodo: «fuente con más de una hora → a pedido», último respaldo de
  menos de 26 h (§16) y capacidad libre (§7.10). No hay nodo ni agente todavía.
- Cambiar dependencias, `.env`, `.githooks`, CI o cualquier archivo fuera de los listados.
- **Pendiente anotado, no se agrega al Xeon:** `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` no corren en
  el CI del repo (`ci.yml` tiene Trivy y gitleaks, no esos dos). Quien fusiona decide si hace falta correrlos en otro
  lugar o agregarlos al CI en otro plan.

## Objeciones de la crítica descartadas

- **14c (habilidad propia `read:catalogo`)**: se descarta. §7.10 define el catálogo como «fuente pública de solo
  lectura» y sin datos sensibles. El token solo protege la frontera de red, y una habilidad nueva obligaría a tocar
  `HeadlessApiTokenResource` y la emisión de tokens sin proteger ningún dato.
- **5, solo la parte del «cliente regenerado»**: se descarta. `generate-api-client.mjs` no lee los paths, solo
  `apiVersion` e `info.version`, así que `hefesto-api.generated.ts` no cambia. Se acepta el resto: la copia del
  contrato en el preset y las verificaciones con `cmp` y `--check`.
- **10, detalle de `string(20)`**: se acepta la regla de no usar `->enum()`, pero con `string(…, 30)`.
  `limitacion_declarada` tiene 20 caracteres exactos y no deja margen.

## Verificación del arquitecto sobre la crítica (1-dic noche, punto por punto contra a62d497a)

- 1 conteo de policies: `PoliciesCubrenTodoTest.php:106` `toHaveCount(4)` → la Tarea 5 lo sube a 5. Resuelta.
- 2 super_admin: `config/filament-shield.php:43-44` `define_via_gate=true`, `intercept_gate=before` → apagado/crear/borrar como overrides del Resource, con test que usa super_admin. Resuelta.
- 3 permisos: `RolesSeeder.php:54-63` crea con `firstOrCreate` y `syncPermissions` solo suma páginas/widgets → constante `PERMISOS_SERVICIOS_CATALOGO` en el bucle y en `syncPermissions`. Resuelta.
- 4 compuertas fuera de `$fillable`: `forceFill` en `handleRecordUpdate` + test de que `fill` no las toca. Resuelta.
- 5 OpenAPI: `FrontendAstroReactTest.php:197` exige contrato idéntico y `--check` existe (`generate-api-client.mjs:8`) → copia byte a byte + `cmp` + `--check`. Resuelta.
- 6-9 spec §16/§17: siete compuertas de disponible, restauración ≤35 días, piloto sin licencia → a_pedido, cuenta propia → a_pedido, Bóveda en próximamente, Documentos sin ficha, versiones de §17. Resueltas con test por regla.
- 10 enums: `string(…, 30)` sin `->enum()`. 11 portabilidad: queda para el CI del Xeon (pendiente de quien fusiona). 12 permisos huérfanos: entrada en `resources.manage`. 13 Pint: `--pint --test` por tarea y `pint --test` directo en el cierre. 14a-b diagnósticos: JSON sin symfony/yaml, ruta de `verificar.sh`. Resueltas.
- 14c habilidad propia del token: descartada con motivo (sección «Objeciones de la crítica descartadas»).
- Correcciones mías encima de la reescritura: firma `carga-segura <nombre> -- <cmd>` en los 14 comandos (el borrador la tenía mal), PHPStan y escáneres con nombre de trabajo y ruta absoluta, línea 106 en vez de 110.
- Restos sin commit de la corrida MiniMax cortada: ver `anexo-coordinador.md` (manda el plan).

PLAN_LISTO
