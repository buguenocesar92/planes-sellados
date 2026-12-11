# Plan: contexto del registro (0020) en prospecto, panel y CI (registro-0020-contexto-r4)

## Ronda r4 (pausa 6-dic: plan para la sesión `claude-switch minimax`)

r1, r2 y r3 quedaron con el rojo de la Tarea 1 cortado en la cola. Esta ronda la ejecuta otra sesión desde cero. **Regla de las rondas anteriores:** nunca envolver `verificar.sh`
en `timeout` ni mandarlo a segundo plano. Cada llamada usa el tiempo máximo de la herramienta (3600000 ms) y se
espera a que termine, aunque `carga-segura` tarde en dar cupo. En el lanzador headless, exportar
`BASH_DEFAULT_TIMEOUT_MS=3600000 BASH_MAX_TIMEOUT_MS=3600000`. Zona sensible: **sí (constructor: sonnet o Codex; revisa otra casa)**.
Antes de empezar, `git merge origin/develop` en la rama (está en e6e485e). `tests/Feature/Registry/ContextoDelRegistroTest.php` puede existir sin versionar con el literal del plan: se conserva.

## Ronda r3

r2 repitió el corte: el constructor envolvió el rojo en `timeout 580` y quedó otro `VERIFICAR inicio` sin `fin`.
Regla de r3: **nunca** envolver `verificar.sh` en `timeout` ni lanzarlo en segundo plano; cada llamada Bash a
`verificar.sh` usa el tiempo máximo (3600000 ms) y se espera a que termine, aunque `carga-segura` tarde en dar cupo.
La rama sigue siendo `fix/registro-0020-contexto`.

## Ronda r2

La ronda 1 quedó con un `VERIFICAR inicio` sin `fin` (el Bash del constructor cortó a los 10 min mientras el rojo
esperaba cupo en `carga-segura`). Se rehace desde cero; los tests sin versionar que dejó la ronda 1 se borraron.

## Datos de cliente: no

Sin datos de clientes ni de personas: correos y nombres de prueba sintéticos.

Repo `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-registro-0020` · rama
`fix/registro-0020-contexto-r4`, creada desde `origin/develop` (e6e485e). Integración: PR a `develop`,
merge normal, sin borrar la rama. Va **antes** de aplicar la 0020 del registro en producción. Este `plan.md` no se
versiona.

Contexto: la migración 0020 del registro (`hefesto-registro`, commit a185fb2, SHA de `origin/main` del registro
`7aecf20b40f3480a378b24c2a84419d69f985db7`) hace que las vistas `v_portal_*` con dueño filtren por
`nullif(current_setting('app.tenant_uuid', true),'')::uuid` y, para prospectos, `app.prospect_uuid`; sin el GUC dan
0 filas **sin error**. README del registro, «Aislamiento por tenant en la base (0020)», punto 3 y «Orden de
despliegue»: primero el portal con `app.prospect_uuid` y el panel movido a su credencial, desplegado; recién después
se aplica la 0020. Este plan es ese primer paso.

Comando de test del carril (literal salvo `<ARCHIVO>`; se le llama `<PEST ARCHIVO>`):

```
~/bin/carga-segura portal-registro-0020-contexto-r4-pest -- ~/.local/state/portal-pest/pest.sh /home/cesar/ai-worktrees/hefesto-portal-registro-0020 sistema_def_reg0020_test <ARCHIVO>
```

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Reglas de trabajo para quien construye

- Un commit local por tarea, en español, con el porqué y **sin ninguna atribución a IA**, con
  `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`. Nada de push, PR ni merge. Nunca
  `core.hooksPath`, `--no-verify`, `SKIP_PREPUSH_TESTS`, `SKIP=` ni variables `*_OMITIR`.
- No leer `.env`. No tocar nada fuera de este worktree. No cambiar dependencias. No cambiar `CARGA_MAX_*`.
- Los tests de aceptación se copian tal cual y no se debilitan.
- `verificacion.txt` y su espejo en `~/.local/state` son de **solo anexar**: nunca se borran, se mueven ni se
  reescriben, ni siquiera para «regenerar» evidencia. Una línea equivocada se deja y se agrega la correcta después.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, o algo del plan es imposible, escribe
  `bloqueo.md` en la carpeta del plan con el motivo y el error literal, y PARA.

## Docker permitido

Solo `docker exec` de `~/.local/state/portal-pest/pest.sh` a `hefesto-portal-app-mariadb`, para crear la base de test
del carril y leer su usuario de test. Nada más; nunca `docker` invocado directamente. La credencial nunca se imprime.

## Prohibiciones de entorno

- Prohibido `podman`, `nsenter`, mirar procesos ajenos, archivos de `~/.config`, claves de sops y variables
  `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET`. Prohibido editar a mano `verificacion.txt`.

## Régimen del 2-dic

En local solo tests de un archivo por `carga-segura` y Pint correctivo sobre lo tocado. Suite completa, PHPStan del
proyecto, Playwright y E2E: los cubre el CI del PR, que registra el arquitecto.


## Diagnóstico

Verificado en `origin/develop` (e6e485e) del portal y `origin/main` del registro (7aecf20):

- `app/Registry/PgRegistryReader.php:282-292` `delTenant()`: ya cumple el contrato (transacción + `select set_config(?, ?, true)`
  con `app.tenant_uuid`). Lo usan las lecturas de tenant y la rama tenant de `oneTimeCharges` (`:212-216`).
- `PgRegistryReader.php:196-225` `oneTimeCharges()`: la rama prospecto (`:212-216`, el comentario viejo en `:212-213`, `$lectura()` sin transacción ni
  GUC) lee `v_portal_one_time_charges where prospect_uuid = ?`. Con la 0020 (`WHERE … OR pr.uuid = nullif(current_setting('app.prospect_uuid', true),'')::uuid`)
  devuelve 0 filas. Lo llama `app/Jobs/SyncStudioCharges.php:73`: el sync del Estudio no movería ningún pedido; sin error
  (`:79-83` solo captura excepciones) y cada pedido caería en el log «el cargo del pedido no es de su dueño» (`:97`).
- `PgRegistryReader.php:229-244` `prospectPayments()`: sin transacción ni GUC; con la 0020, 0 filas.
- `PgRegistryReader.php:249-259` `tenantsParaPanel()`: lee `v_portal_tenants` sin filtro y como `portal_reader`. Con la
  0020 la vista filtra por `app.tenant_uuid`; no hay un uuid que poner (el panel lista todos), así que da 0 filas
  siempre. README del registro («Contrato», punto 3): «el panel … necesita otra credencial: con 0020 devuelve cero
  filas, a propósito», y «Orden de despliegue»: panel movido a su credencial antes de migrar.
  `app/Filament/Pages/TenantsDelRegistro.php:42-55` convierte cualquier `Throwable` en tabla vacía + log: un fallo de
  credencial sería indistinguible de «no hay tenants» (`emptyStateHeading` ambiguo, `:62`).
- Decisión del arquitecto (6-dic, manda sobre la crítica de Opus): el portal **no recibe `ops_reader` ni ninguna
  credencial nueva**. `ops_reader` tiene `GRANT SELECT ON ALL TABLES` (0001:905, rol de «depuración por VPN»; la 0010
  solo recorta `tenants`/`prospects`): dárselo a la app expuesta a internet reabriría lo que la 0020 cierra. Las vistas
  `v_portal_*` filtran por dueño para **todo** rol (0020, cabecera punto 3), así que hoy el portal no puede listar todos
  los tenants. Lo que falta es un rol mínimo del registro, de solo lectura, con columnas sin datos personales y una
  vista propia: lo construye el carril de hefesto-registro (Fuera de alcance, bloqueo externo). Mientras tanto
  `tenantsParaPanel()` falla **explícito**, nunca 0 filas.
- `RegistroConCortacircuitos.php:26-43` (`llamar()`) solo convierte `QueryException|PDOException` y abre el circuito
  (`vigilante->falla()`, clave compartida en `Cache`/Redis, `VigilanteDelRegistro.php`): un fallo del panel no debe
  contar. Se excluye haciendo que `RegistroConCortacircuitos::tenantsParaPanel()` (`:74-77`) delegue directo en
  `$this->interno->tenantsParaPanel()` sin pasar por `llamar()` (ni `abierto()`, ni `falla()`, ni `exito()`).
- Entorno de esta ronda: `vendor/bin/pest` y `vendor/bin/pint` existen en el worktree (comprobado); la Tarea 0 solo lo
  exige con una línea de `verificar.sh`. El rojo de las tareas 1 y 2 debe ser un fallo de aserción de Pest.
- `config/database.php:31-51`: una sola conexión, `registry` (`portal_reader`). `app/Registry/RegistroNoDisponible.php`
  existe; `RegistroConCortacircuitos.php:26-43` solo convierte `QueryException|PDOException` (abre el circuito);
  una `RegistroNoDisponible` lanzada por el lector real se propaga tal cual.
- `phpunit.xml:54-62` fuerza `REGISTRY_*` hacia `registry-test`; `tests/Feature/Registry/*` y
  `tests/Feature/Admin/PanelDeApoyoTest.php:80-93` (`tenantsParaPanel` real; ver Tarea 2: su contrato cambia por decisión del arquitecto) corren contra Postgres real. **Esos
  tests no se saltan: sin `registry-test` fallan por conexión** (y `pest.sh` usa `--fail-on-skipped`). En local no hay
  registro (`getent hosts registry-test` vacío; el constructor no tiene Docker): no se pueden correr aquí, y ningún
  «verde por skip» ni un rojo por falta de conexión cuenta como evidencia.
- CI: `.github/workflows/ci.yml:83` es `HEFESTO_REGISTRO_REF: ${{ vars.HEFESTO_REGISTRO_REF || 'main' }}`; la **variable de
  repositorio** `HEFESTO_REGISTRO_REF` de `Hefesto-spa/hefesto-portal` vale hoy `3c49ec27c8d71ea03d7c82779849abbc7b5a57b6`
  (previo a la 0020; modificada el 2026-12-06T16:43Z) y la usa todo el repo. Decisión: esta rama fija el SHA literal en
  el workflow (Tarea 3) y no toca la variable. El paso «Registro de tenants de pruebas» (`ci.yml:~205-233`) da contraseña a
  `portal_reader` y carga el fixture `tests/Fixtures/registry/demointerno.sql`.

Estrategia de pruebas (por lo anterior): cada tarea trae (1) un test **local y determinista** con la conexión
`registry` simulada (Mockery sobre `DB`), que prueba el orden de las sentencias y que corre sin Postgres; y (2) la
verdad contra Postgres real, que solo da la CI del PR (tests existentes de `tests/Feature/Registry/*`,
`PanelDeApoyoTest` y el archivo nuevo de la tarea 3, con la 0020 aplicada).

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No.** Hay una duplicación pequeña (abrir transacción + `set_config(?, ?, true)` para tenant y
  prospecto): se resuelve extrayendo un método privado común `conContexto(string $guc, string $uuid, callable)` del
  que cuelgan `delTenant()` y `delProspecto()`. Es una extracción de método, no un patrón GoF. Strategy/Decorator
  sobrarían: son dos variantes de un solo parámetro.

## Tarea 0: el carril de tests corre en este worktree

Sin archivos que cambiar. `vendor/` ya está instalado (no se corre `composer install`, no se cambian dependencias).
Solo se registra la comprobación:
- `bash $S/verificar.sh registro-0020-contexto-r4 0 'test -x vendor/bin/pest && test -x vendor/bin/pint && test -f vendor/autoload.php'` → 0.
- Si da distinto de 0: `bloqueo.md` y PARA (no instalar nada por cuenta propia).
- Regla para los «rojos» de las tareas 1 y 2: la salida de Pest debe mostrar fallos de aserción
  (`Failed asserting` / `FAILED`). Un rojo con exit 64 o 66 de `pest.sh` («worktree sin phpunit.xml o vendor/bin/pest»,
  base inválida), un error de sintaxis o de arranque **no cuenta**: se corrige el entorno o se escribe `bloqueo.md`.
  Sin commit en esta tarea.

## Tarea 1: contexto `app.prospect_uuid` en la rama prospecto de `oneTimeCharges` y en `prospectPayments`

Archivos: `app/Registry/PgRegistryReader.php` y `tests/Feature/Registry/ContextoDelRegistroTest.php` (nuevo). Nada más.

Criterios:
- Extraer `private function conContexto(string $guc, string $uuid, callable $lectura): mixed` con exactamente el
  cuerpo actual de `delTenant()` (transacción, `selectOne('select set_config(?, ?, true)', [$guc, $uuid])`, `$lectura()`),
  sin interpolar `$guc` en el SQL. `delTenant()` pasa a `return $this->conContexto('app.tenant_uuid', …)` y se
  agrega `private function delProspecto(string $prospectUuid, callable $lectura): mixed` con `'app.prospect_uuid'`.
  Se actualiza el docblock de `delTenant` (hoy habla de RLS en tablas base; la 0020 filtra en las vistas) en una frase y la cabecera de la clase (`:13`, «como `portal_reader`») para decir que `tenantsParaPanel()` es la excepción.
- `oneTimeCharges()`: la rama prospecto corre `delProspecto((string) $dueno->prospectUuid, $lectura)`; la rama tenant
  sigue con `delTenant`. Se conserva el `where {$columna} = ?` (el filtro de la consulta no se quita: defensa doble).
  Se elimina el comentario viejo «sólo el del tenant declara tenant» y se reemplaza por uno vigente.
- `prospectPayments()`: `delProspecto($contexto->prospectUuid, fn () => select …)`; mismas columnas y mismo `where`.
- Prohibido: `SET`/`SET LOCAL` de sesión, `set_config(…, false)`, tomar el uuid de `request()`/parámetros. El uuid sale
  de `OwnerContext`/`ProspectContext` (ya validados como uuid en su constructor, `ProspectContext.php:19-25`).
- No se modifican `tests/Feature/Registry/CobrosUnicosTest.php` ni otros tests existentes.

Test de aceptación: `tests/Feature/Registry/ContextoDelRegistroTest.php` queda **tal cual** este texto:

```php
<?php

use App\Registry\OwnerContext;
use App\Registry\PgRegistryReader;
use App\Registry\ProspectContext;
use App\Registry\TenantContext;
use Illuminate\Database\ConnectionInterface;
use Illuminate\Support\Facades\DB;

/**
 * Contrato de la migración 0020 del registro (README «Aislamiento por tenant en la base»): toda lectura de una
 * vista con dueño corre dentro de una transacción, con el contexto fijado por set_config(…, true). Aquí la conexión
 * `registry` es simulada y solo se mira el ORDEN de las sentencias; que la base de verdad devuelva las filas lo
 * prueba CobrosUnicosTest contra Postgres en el CI. Corre sin Postgres.
 */
const UUID_CTX_PROSPECTO = 'b0000000-0000-4000-8000-0000000000a1';
const UUID_CTX_TENANT = '0d3e0000-0000-4000-8000-0000000000a2';

/** @param  array<int, array<int, mixed>>  $bitacora */
function conexionDelRegistroQueAnota(array &$bitacora, array $filas = []): void
{
    $conexion = Mockery::mock(ConnectionInterface::class);
    $conexion->shouldReceive('transaction')->andReturnUsing(function (Closure $lectura) use (&$bitacora) {
        $bitacora[] = ['begin'];
        $resultado = $lectura();
        $bitacora[] = ['commit'];

        return $resultado;
    });
    $conexion->shouldReceive('selectOne')->andReturnUsing(function (string $sql, array $binds = []) use (&$bitacora) {
        $bitacora[] = ['selectOne', $sql, $binds];

        return null;
    });
    $conexion->shouldReceive('select')->andReturnUsing(function (string $sql, array $binds = []) use (&$bitacora, $filas) {
        $bitacora[] = ['select', $sql, $binds];

        return $filas;
    });

    $db = DB::partialMock();
    $db->shouldReceive('connection')->with('registry')->andReturn($conexion);
    $db->shouldReceive('connection')->withAnyArgs()->passthru();
}

/** @param  array<int, array<int, mixed>>  $bitacora */
function esperaLecturaConContexto(array $bitacora, string $guc, string $uuid, string $vista): void
{
    expect($bitacora)->toHaveCount(4)
        ->and($bitacora[0])->toBe(['begin'])
        ->and($bitacora[1][0])->toBe('selectOne')
        ->and($bitacora[1][1])->toBe('select set_config(?, ?, true)')
        ->and($bitacora[1][2])->toBe([$guc, $uuid])
        ->and($bitacora[2][0])->toBe('select')
        ->and($bitacora[2][1])->toContain($vista)
        ->and($bitacora[3])->toBe(['commit']);
}

it('la rama prospecto de oneTimeCharges fija app.prospect_uuid dentro de la transacción antes de leer', function () {
    $bitacora = [];
    conexionDelRegistroQueAnota($bitacora);

    (new PgRegistryReader)->oneTimeCharges(OwnerContext::deProspecto(new ProspectContext(UUID_CTX_PROSPECTO, 1)));

    esperaLecturaConContexto($bitacora, 'app.prospect_uuid', UUID_CTX_PROSPECTO, 'v_portal_one_time_charges');
    expect($bitacora[2][2])->toBe([UUID_CTX_PROSPECTO]);
});

it('la rama tenant de oneTimeCharges sigue fijando app.tenant_uuid', function () {
    $bitacora = [];
    conexionDelRegistroQueAnota($bitacora);

    (new PgRegistryReader)->oneTimeCharges(OwnerContext::deTenant(new TenantContext(UUID_CTX_TENANT, 1)));

    esperaLecturaConContexto($bitacora, 'app.tenant_uuid', UUID_CTX_TENANT, 'v_portal_one_time_charges');
});

it('prospectPayments fija app.prospect_uuid dentro de la transacción antes de leer', function () {
    $bitacora = [];
    conexionDelRegistroQueAnota($bitacora);

    (new PgRegistryReader)->prospectPayments(new ProspectContext(UUID_CTX_PROSPECTO, 1));

    esperaLecturaConContexto($bitacora, 'app.prospect_uuid', UUID_CTX_PROSPECTO, 'v_portal_prospect_payments');
    expect($bitacora[2][2])->toBe([UUID_CTX_PROSPECTO]);
});

it('el contexto nunca es de sesión: ningún SET y set_config siempre con true', function () {
    $bitacora = [];
    conexionDelRegistroQueAnota($bitacora);
    $lector = new PgRegistryReader;

    $lector->oneTimeCharges(OwnerContext::deProspecto(new ProspectContext(UUID_CTX_PROSPECTO, 1)));
    $lector->prospectPayments(new ProspectContext(UUID_CTX_PROSPECTO, 1));
    $lector->oneTimeCharges(OwnerContext::deTenant(new TenantContext(UUID_CTX_TENANT, 1)));

    $sentencias = array_filter($bitacora, fn (array $paso): bool => in_array($paso[0], ['select', 'selectOne'], true));

    expect($sentencias)->not->toBeEmpty();

    foreach ($sentencias as $paso) {
        expect($paso[1])->not->toMatch('/^\s*set\s/i');

        if (str_contains($paso[1], 'set_config')) {
            expect($paso[1])->toBe('select set_config(?, ?, true)');
        }
    }
});

it('el uuid del contexto no sale del request', function () {
    $bitacora = [];
    conexionDelRegistroQueAnota($bitacora);
    request()->merge(['prospect_uuid' => 'b0000000-0000-4000-8000-0000000000ff', 'tenant_uuid' => 'b0000000-0000-4000-8000-0000000000fe']);

    (new PgRegistryReader)->prospectPayments(new ProspectContext(UUID_CTX_PROSPECTO, 1));

    expect($bitacora)->toHaveCount(4)
        ->and($bitacora[1][2])->toBe(['app.prospect_uuid', UUID_CTX_PROSPECTO]);
});
```

Verificación (`<PEST ARCHIVO>` = el comando del carril; este archivo corre sin Postgres):
- Rojo (con el test y `PgRegistryReader.php` sin tocar; la salida debe mostrar `Failed asserting`): `bash $S/verificar.sh registro-0020-contexto-r4 1 --rojo '<PEST tests/Feature/Registry/ContextoDelRegistroTest.php>'`. El rojo debe ser por las aserciones (faltan `begin`/`set_config`), no por error de sintaxis ni de arranque.
- Verde: `bash $S/verificar.sh registro-0020-contexto-r4 1 '<PEST tests/Feature/Registry/ContextoDelRegistroTest.php>'` → 0.
- Pint: `bash $S/verificar.sh registro-0020-contexto-r4 1 './vendor/bin/pint --format agent app/Registry/PgRegistryReader.php tests/Feature/Registry/ContextoDelRegistroTest.php'` → 0, antes del commit.
- **No** correr `CobrosUnicosTest.php`, `PgRegistryReaderTest.php` ni `PanelDeApoyoTest.php` en local: sin `registry-test` fallan por conexión y esa salida no vale como rojo ni como verde. Su verde real es el CI del PR (tarea 3).
- Commit: `git -C /home/cesar/ai-worktrees/hefesto-portal-registro-0020 add -- tests/Feature/Registry/ContextoDelRegistroTest.php` y luego
  `git -C /home/cesar/ai-worktrees/hefesto-portal-registro-0020 -c core.fsmonitor=false commit --only -m "Registro: la rama prospecto fija app.prospect_uuid en transacción (contrato de la 0020)" -- app/Registry/PgRegistryReader.php tests/Feature/Registry/ContextoDelRegistroTest.php`.

## Tarea 2: `tenantsParaPanel` falla explícito (sin credencial nueva), sin abrir el cortacircuitos, y el aviso no se apila

Archivos: `app/Registry/PgRegistryReader.php`, `app/Registry/RegistroConCortacircuitos.php`,
`app/Filament/Pages/TenantsDelRegistro.php`, `tests/Feature/Admin/PanelDeApoyoTest.php` (solo el test de `:80-93`,
contrato nuevo, ver abajo), `tests/Feature/Registry/PanelDelRegistroTest.php` (nuevo) y
`tests/Feature/Admin/TenantsDelRegistroFalloVisibleTest.php` (nuevo). Nada más: **sin** conexión `registry_panel`, **sin**
`REGISTRY_PANEL_*`, sin cambios en `config/database.php`, `phpunit.xml`, `docker-compose.yml`, `bin/registry-test-up`,
`ci.yml` ni `CredencialesDePlantilla` (no hay contraseña nueva).

Criterios:
- `PgRegistryReader::tenantsParaPanel()`: **no consulta nada** y lanza
  `new RegistroNoDisponible('El panel de tenants necesita un rol mínimo del registro, pendiente.')`. No lee
  `v_portal_tenants` (con la 0020 daría 0 filas silenciosas) ni usa otra conexión. Docblock: remite a «Fuera de
  alcance» del plan. Se actualiza la cabecera de la clase (`:13`, «como `portal_reader`»).
- `RegistroConCortacircuitos::tenantsParaPanel()` (`:74-77`): `return $this->interno->tenantsParaPanel();` directo, con
  un comentario de por qué: no es una falla del registro y no debe abrir el circuito compartido.
- `TenantsDelRegistro::table()` (`:42-55`): en el `catch (Throwable)` mantiene el `Log::warning` (solo `$falla::class`) y
  envía **un aviso por render** (exactamente uno por petición de Livewire; el estado no se guarda entre peticiones) `Filament\Notifications\Notification::make()->warning()->title('No se pudo leer el registro')->body($falla instanceof RegistroNoDisponible ? $falla->getMessage() : 'El registro no respondió.')->send()`,
  protegida por `private bool $avisoDeFallaEnviado = false;` (pasa a `true` al enviar), de modo que las varias evaluaciones de
  `records()` dentro de un mismo render envían uno solo. Cada render/`$refresh` es otra petición (las propiedades privadas no
  persisten) y envía el suyo: es la semántica elegida. **Sin** `persistent()` (se cierra sola). `emptyStateHeading` → «Sin tenants para mostrar».
- `PanelDeApoyoTest.php:80-93` (del `it('los tenants del registro se listan…` hasta su `});`, incluidos): ese test exige que el lector real liste `demointerno` y `otrotenant`, imposible con la
  0020 sin un rol del panel. **Cambio de contrato declarado por el arquitecto (6-dic), no un debilitamiento
  encubierto**: se reemplaza por el de abajo y la expectativa original se restituye cuando el registro entregue el rol
  (bloqueo externo). Ningún otro test existente se toca.

Tests de aceptación (**tal cual**):

`tests/Feature/Registry/PanelDelRegistroTest.php` (local, sin Postgres):

```php
<?php

use App\Registry\RegistroNoDisponible;
use App\Registry\RegistryReader;
use App\Support\Observabilidad\VigilanteDelRegistro;
use Illuminate\Support\Facades\DB;

/**
 * Con la 0020 del registro las vistas v_portal_* filtran por dueño para cualquier rol: el panel que lista todos los
 * tenants necesita un rol mínimo del registro (pendiente, bloqueo externo). Mientras tanto la falla es explícita y NO
 * cuenta como falla del registro: no abre el cortacircuitos compartido del portal.
 */
it('tenantsParaPanel no consulta el registro y avisa que falta el rol mínimo', function () {
    $db = DB::partialMock();
    $db->shouldReceive('connection')->with('registry')->never();
    $db->shouldReceive('connection')->withAnyArgs()->passthru();

    expect(fn () => app(RegistryReader::class)->tenantsParaPanel())
        ->toThrow(RegistroNoDisponible::class, 'necesita un rol mínimo del registro');
});

it('repetir la lectura del panel no abre el cortacircuitos del resto del portal', function () {
    $vigilante = app(VigilanteDelRegistro::class);
    $vigilante->exito();

    for ($i = 0; $i < 10; $i++) {
        expect(fn () => app(RegistryReader::class)->tenantsParaPanel())->toThrow(RegistroNoDisponible::class);
    }

    expect($vigilante->abierto())->toBeFalse();
});

it('con el circuito ya abierto, el panel sigue dando su propio mensaje: no pasa por llamar()', function () {
    $vigilante = app(VigilanteDelRegistro::class);
    $vigilante->falla();

    try {
        expect($vigilante->abierto())->toBeTrue()
            ->and(fn () => app(RegistryReader::class)->tenantsParaPanel())
            ->toThrow(RegistroNoDisponible::class, 'necesita un rol mínimo del registro');
    } finally {
        $vigilante->exito();
    }
});

it('no existe conexión ni variable de entorno nueva para el panel', function () {
    expect(array_keys(config('database.connections')))->not->toContain('registry_panel')
        ->and((string) file_get_contents(base_path('config/database.php')))->not->toContain('REGISTRY_PANEL');
});
```

`tests/Feature/Admin/TenantsDelRegistroFalloVisibleTest.php` (local):

```php
<?php

use App\Filament\Pages\TenantsDelRegistro;
use App\Models\User;
use App\Registry\FakeRegistryReader;
use App\Registry\RegistroNoDisponible;
use App\Registry\RegistryReader;
use Filament\Notifications\NotificationMailbox;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Livewire\Livewire;
use Spatie\Permission\Models\Role;

/** Un fallo del registro se ve como aviso (uno por render), no como lista vacía muda ni como avisos apilados. */
uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', false);
    Role::create(['name' => 'super_admin', 'guard_name' => 'web']);
    $this->cesar = User::factory()->create();
    $this->cesar->assignRole('super_admin');
});

it('si el registro falla, el panel avisa un aviso por render, no uno por cada evaluación de records()', function () {
    app()->instance(RegistryReader::class, (new FakeRegistryReader)->fallarCon(new RegistroNoDisponible('sin rol del panel')));
    $buzon = app(NotificationMailbox::class);
    $avisos = function () use ($buzon): int {
        $buzon->flush();

        return collect($buzon->pull())->where('title', 'No se pudo leer el registro')->count();
    };

    $componente = Livewire::actingAs($this->cesar)->test(TenantsDelRegistro::class);
    expect($avisos())->toBe(1);

    $componente->call('$refresh');
    expect($avisos())->toBe(1);
});

it('si el registro responde, no hay aviso de error', function () {
    app()->instance(RegistryReader::class, new FakeRegistryReader);

    Livewire::actingAs($this->cesar)->test(TenantsDelRegistro::class)
        ->assertNotNotified('No se pudo leer el registro');
});
```

(Nota: Filament 5 no guarda las notificaciones en la sesión: `Notification::send()` las encola en `NotificationMailbox`
(`vendor/filament/notifications/src/Notification.php:171-176`) y `flush()` las vuelca a la caché
(`NotificationMailbox.php:87-110`); `pull()` las lee y consume (`:116`). Por eso el test cuenta con el buzón, antes de cualquier
`assertNotified` (que también consume). Si algo de esa API difiere en la versión instalada, `bloqueo.md` con el error
literal, no se debilita la aserción.)

Reemplazo en `tests/Feature/Admin/PanelDeApoyoTest.php`: el bloque que va del `it('los tenants del registro se listan en solo lectura y sin contacto', …` (`:80`) hasta su `});` (`:93`, incluye el `assertSee('demointerno')` de `:92`) se sustituye entero, ambos extremos incluidos, por este, sin dejar líneas sueltas; el resto del archivo no cambia (agregar `use App\Registry\RegistroNoDisponible;` a los `use`):

```php
it('los tenants del registro: sin rol mínimo del registro el panel falla explícito, no lista vacío', function () {
    expect(fn () => app(RegistryReader::class)->tenantsParaPanel())
        ->toThrow(RegistroNoDisponible::class, 'necesita un rol mínimo del registro');

    $this->actingAs($this->cesar);
    expect(TenantsDelRegistro::canAccess())->toBeTrue();
    Livewire::actingAs($this->cesar)->test(TenantsDelRegistro::class)->assertNotified('No se pudo leer el registro');
});
```

Verificación:
- Rojo (tests creados y `PanelDeApoyoTest` ya reemplazado, código sin tocar; cada salida debe mostrar `Failed asserting`): `bash $S/verificar.sh registro-0020-contexto-r4 2 --rojo '<PEST tests/Feature/Registry/PanelDelRegistroTest.php>'` y lo mismo con `tests/Feature/Admin/TenantsDelRegistroFalloVisibleTest.php` y con `tests/Feature/Admin/PanelDeApoyoTest.php`.
- Verde: las mismas tres líneas sin `--rojo` → 0 (corren sin Postgres: el panel ya no consulta; si otro test de `PanelDeApoyoTest` falla por necesitar el registro real, `bloqueo.md`, no se toca).
- Regresión local: `<PEST tests/Feature/Registry/ContextoDelRegistroTest.php>` → 0, `<PEST tests/Feature/Registry/SinAccesoDirectoTest.php>` → 0 y `<PEST tests/Feature/Observabilidad/ObservabilidadTest.php>` → 0, cada una con su línea `bash $S/verificar.sh registro-0020-contexto-r4 2 '…'`.
- Pint: `bash $S/verificar.sh registro-0020-contexto-r4 2 './vendor/bin/pint --format agent app/Registry/PgRegistryReader.php app/Registry/RegistroConCortacircuitos.php app/Filament/Pages/TenantsDelRegistro.php tests/Feature/Registry/PanelDelRegistroTest.php tests/Feature/Admin/TenantsDelRegistroFalloVisibleTest.php tests/Feature/Admin/PanelDeApoyoTest.php'` → 0.
- Commit: `git -C /home/cesar/ai-worktrees/hefesto-portal-registro-0020 add -- tests/Feature/Registry/PanelDelRegistroTest.php tests/Feature/Admin/TenantsDelRegistroFalloVisibleTest.php` y luego
  `git -C /home/cesar/ai-worktrees/hefesto-portal-registro-0020 -c core.fsmonitor=false commit --only -m "Panel: tenantsParaPanel falla explícito sin rol del registro, sin abrir el cortacircuitos (0020)" -- app/Registry/PgRegistryReader.php app/Registry/RegistroConCortacircuitos.php app/Filament/Pages/TenantsDelRegistro.php tests/Feature/Admin/PanelDeApoyoTest.php tests/Feature/Registry/PanelDelRegistroTest.php tests/Feature/Admin/TenantsDelRegistroFalloVisibleTest.php`.

## Tarea 3: prueba contra Postgres con la 0020 aplicada y registro fijado en el workflow

Dos partes, ambas del constructor, con un solo commit. Decisión del arquitecto: el registro de la CI se fija en el propio
`.github/workflows/ci.yml:83` con un SHA literal versionado; la variable de repositorio `HEFESTO_REGISTRO_REF` deja de
afectar a esta rama (develop no se pone rojo antes del merge y no hay `gh variable set`).

**Parte A (tests)** archivo: `tests/Feature/Registry/AislamientoPorContextoTest.php` (nuevo). Corre contra
Postgres real: **no se ejecuta en local** (sin `registry-test` falla por conexión; ese rojo no cuenta). El constructor
solo lo crea, lo pasa por Pint y lo commitea; **no** lo cuenta como verificación.

```php
<?php

use App\Registry\OwnerContext;
use App\Registry\ProspectContext;
use App\Registry\RegistroNoDisponible;
use App\Registry\RegistryReader;
use App\Registry\TenantContext;
use Illuminate\Support\Facades\DB;

/**
 * La migración 0020 de hefesto-registro impone el aislamiento en la base: este archivo falla con un registro
 * anterior (un HEFESTO_REGISTRO_REF viejo) y pasa con la 0020 aplicada. Solo vale en el CI (registro real).
 */
function lectorDelRegistro(): RegistryReader
{
    return app(RegistryReader::class);
}

// Las nueve vistas con dueño: 0020_aislamiento_portal_por_tenant.sql líneas 54, 62, 72, 80, 86, 92, 98, 104 y 113 (origin/main del registro, 7aecf20).
it('sin contexto, las vistas con dueño no devuelven filas (falla cerrado)', function (string $vista) {
    expect(DB::connection('registry')->select("select * from {$vista} limit 1"))->toBeEmpty();
})->with([
    'v_portal_tenants', 'v_portal_subscriptions', 'v_portal_provisioning', 'v_portal_payments', 'v_portal_addons',
    'v_portal_brand', 'v_portal_prospects', 'v_portal_one_time_charges', 'v_portal_prospect_payments',
]);

it('el catálogo sigue siendo global y sin contexto', function () {
    expect(DB::connection('registry')->select('select code from v_portal_catalog_plans'))->not->toBeEmpty()
        ->and((int) DB::connection('registry')->selectOne('select count(*) as n from v_portal_catalog_addons')->n)->toBeGreaterThanOrEqual(0);
});

it('con el contexto de un tenant, pedir los datos de otro no devuelve nada', function () {
    $filas = DB::connection('registry')->transaction(function () {
        DB::connection('registry')->selectOne('select set_config(?, ?, true)', ['app.tenant_uuid', UUID_OTRO_TENANT]);

        return DB::connection('registry')->select('select tenant_uuid from v_portal_tenants where tenant_uuid = ?', [UUID_DEMOINTERNO]);
    });

    expect($filas)->toBeEmpty();
});

it('con el contexto de un prospecto, pedir el cobro de otro no devuelve nada', function () {
    $filas = DB::connection('registry')->transaction(function () {
        DB::connection('registry')->selectOne('select set_config(?, ?, true)', ['app.prospect_uuid', UUID_PROSPECTO_B]);

        return DB::connection('registry')->select('select charge_uuid from v_portal_one_time_charges where prospect_uuid = ?', [UUID_PROSPECTO_A]);
    });

    expect($filas)->toBeEmpty();
});

it('el contexto no queda pegado a la conexión tras una lectura del lector', function () {
    lectorDelRegistro()->tenant(new TenantContext(UUID_DEMOINTERNO, 1));
    lectorDelRegistro()->prospectPayments(new ProspectContext(UUID_PROSPECTO_A, 1));

    $resto = DB::connection('registry')->selectOne(
        "select coalesce(current_setting('app.tenant_uuid', true), '') as tenant, coalesce(current_setting('app.prospect_uuid', true), '') as prospecto"
    );

    expect($resto->tenant)->toBe('')->and($resto->prospecto)->toBe('')
        ->and(DB::connection('registry')->select('select * from v_portal_tenants'))->toBeEmpty();
});

it('el lector devuelve lo del dueño con la 0020 aplicada', function () {
    expect(lectorDelRegistro()->oneTimeCharges(OwnerContext::deProspecto(new ProspectContext(UUID_PROSPECTO_A, 1))))->not->toBeEmpty()
        ->and(lectorDelRegistro()->prospectPayments(new ProspectContext(UUID_PROSPECTO_A, 1)))->not->toBeEmpty()
        ->and(lectorDelRegistro()->tenant(new TenantContext(UUID_DEMOINTERNO, 1)))->not->toBeNull();
});

it('el panel de tenants sigue sin leer el registro hasta que exista el rol mínimo', function () {
    expect(fn () => lectorDelRegistro()->tenantsParaPanel())->toThrow(RegistroNoDisponible::class)
        ->and(DB::connection('registry')->select('select * from v_portal_tenants'))->toBeEmpty();
});
```

**Parte B (`ci.yml`)**: en `.github/workflows/ci.yml` la línea 83,
`      HEFESTO_REGISTRO_REF: ${{ vars.HEFESTO_REGISTRO_REF || 'main' }}`, pasa a exactamente:

```
      # Registro con la 0020 (aislamiento por tenant en las vistas): SHA literal, no variable de repositorio.
      HEFESTO_REGISTRO_REF: 7aecf20b40f3480a378b24c2a84419d69f985db7
```

Nada más de `.github/` cambia (ni los comentarios de las líneas 76-82, ni otros pasos): otra sesión (dev-b6) tiene un PR
de política de workflows. El resto del paso «Registro de tenants de pruebas» queda igual.

Verificación local (la verdad contra Postgres solo la da la CI):
- `bash $S/verificar.sh registro-0020-contexto-r4 3 './vendor/bin/pint --format agent tests/Feature/Registry/AislamientoPorContextoTest.php'` → 0 y
  `bash $S/verificar.sh registro-0020-contexto-r4 3 'php -l tests/Feature/Registry/AislamientoPorContextoTest.php'` → 0.
- `bash $S/verificar.sh registro-0020-contexto-r4 3 "grep -c '^      HEFESTO_REGISTRO_REF: 7aecf20b40f3480a378b24c2a84419d69f985db7$' .github/workflows/ci.yml"` → 0 con salida `1`, y
  `bash $S/verificar.sh registro-0020-contexto-r4 3 "! grep -n 'vars.HEFESTO_REGISTRO_REF' .github/workflows/ci.yml"` → 0.
- `bash $S/verificar.sh registro-0020-contexto-r4 3 'python3 -c "import yaml; yaml.safe_load(open(\".github/workflows/ci.yml\"))"'` → 0.
- Verificación real: **el CI del PR completo en verde** (todo en `pass`, nada en `skipping`/`cancelled`), que registra el
  arquitecto con `ci-github.sh` sobre el commit publicado. El paso «Registro de tenants de pruebas» debe imprimir
  `hefesto-registro en 7aecf20b… = 7aecf20b40f3480a378b24c2a84419d69f985db7`; con él pasan `CobrosUnicosTest`,
  `PgRegistryReaderTest`, `PanelDeApoyoTest` (contrato nuevo) y `AislamientoPorContextoTest`. Ningún rojo local por falta de
  `registry-test` cuenta como evidencia, ni un skip como verde.
- Commit: `git -C /home/cesar/ai-worktrees/hefesto-portal-registro-0020 add -- tests/Feature/Registry/AislamientoPorContextoTest.php` y
  `git -C /home/cesar/ai-worktrees/hefesto-portal-registro-0020 -c core.fsmonitor=false commit --only -m "CI: registro fijado a la 0020 por SHA y tests de aislamiento por contexto" -- .github/workflows/ci.yml tests/Feature/Registry/AislamientoPorContextoTest.php`.

## Verificación final

- `bash $S/verificar.sh registro-0020-contexto-r4 final '~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer .'` → 0 y
  `bash $S/verificar.sh registro-0020-contexto-r4 final '~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep .'` → 0.
- `git status --porcelain` sin cambios versionados. El arquitecto abre el PR y registra el CI completo con `ci-github.sh` (todo en `pass`).
- Ningún test existente se debilitó: `git diff origin/develop --stat -- tests/` muestra solo archivos nuevos más `tests/Feature/Admin/PanelDeApoyoTest.php`, cuyo diff (`git diff origin/develop -- tests/Feature/Admin/PanelDeApoyoTest.php`) se limita al reemplazo del `it('los tenants del registro…')` y al `use App\Registry\RegistroNoDisponible;`.
- `git diff origin/develop --stat -- .github/` muestra solo `.github/workflows/ci.yml` y solo el cambio de la Tarea 3.

## Fuera de alcance

- **Bloqueo externo (carril de hefesto-registro, no del portal):** un rol mínimo de solo lectura para el panel
  (p. ej. `portal_panel_reader`), con `default_transaction_read_only`, que lea una **vista propia** del panel con solo
  `tenant_uuid, client_id, subdomain, status, plan_code, created_at` (sin datos personales) y su entrada en
  `pg_hba`/`pgproxy` para la isla del portal. Lo construye ese carril; este plan no da `ops_reader` ni una credencial
  nueva al portal (decisión del arquitecto, 6-dic). Mientras falte, el panel de tenants avisa («necesita un rol mínimo
  del registro, pendiente») y el resto del portal funciona. Cuando exista, otro plan restituye la lectura y la
  expectativa original de `PanelDeApoyoTest`. Alternativa descartada: dar a `portal_reader` una vista de panel sin
  filtro (reabriría el hallazgo R1).
- Después del merge, la variable de repositorio `HEFESTO_REGISTRO_REF` queda sin uso; la borra el arquitecto.
- **Orden de despliegue (README del registro):** este PR se despliega primero; recién entonces `bin/migrar aplicar` con la 0020.
- Modificar el registro (migraciones, roles, pg_hba), `FakeRegistryReader` o los tests existentes; otras lecturas de tenant (ya cumplen); credenciales por tenant o contexto firmado (límite honesto, decisión de César).
- Cambiar el cortacircuitos (salvo la delegación directa de `tenantsParaPanel`), el fixture, o cualquier parte de `.github/` fuera de la línea del SHA.

## Crítica del plan (6-dic)

1. Incorporada: Tarea 0 que comprueba `vendor/bin/pest` y `vendor/bin/pint` (ya instalados, sin `composer install`) y exige que el rojo sea un fallo de aserción de Pest, no exit 64/66.
2. Incorporada: `tenantsParaPanel()` lanza `RegistroNoDisponible` sin consultar y `RegistroConCortacircuitos` lo delega directo sin pasar por `llamar()`; test de que 10 llamadas no abren el circuito.
3. Incorporada con la decisión del arquitecto: el portal no recibe `ops_reader` ni credencial nueva; el rol mínimo del registro va a «Fuera de alcance / bloqueo externo».
4. Descartada: ya no hay contraseña nueva (`ops_reader_dev`, `REGISTRY_PANEL_PASSWORD`), así que no se toca `CredencialesDePlantilla`; un test nuevo verifica que no existan esas variables.
5. Incorporada: la aserción del catálogo de complementos pasa a `not->toBeEmpty()` sobre `select code from v_portal_catalog_addons`, con salida si el fixture no trae filas.
6. Incorporada: lista exacta de las nueve vistas con dueño con sus líneas en `0020_aislamiento_portal_por_tenant.sql` (54, 62, 72, 80, 86, 92, 98, 104, 113; `origin/main` del registro, 7aecf20).
7. Descartada: el test con `ops_reader` desaparece con la objeción 3; el nuevo test de la 3a se titula por lo que prueba (el panel sigue sin leer).
8. Incorporada: aviso sin `persistent()`, una vez por petición (`$avisoDeFallaEnviado`) y test con dos `$refresh` que cuenta las notificaciones de sesión.
9. Incorporada: referencias corregidas a `PgRegistryReader.php:212-216` y actualización de la cabecera de la clase (`:13`).
10. Descartada: la conexión `registry_panel` y su test «sin contraseña por omisión» ya no existen; el test nuevo comprueba que no hay conexión ni `REGISTRY_PANEL` en config.

### Crítica 2

1. Incorporada: el test del aviso cuenta con `NotificationMailbox` (`flush()` + `pull()`), no con la sesión; se cuenta antes de cualquier `assertNotified`.
2. Incorporada con la semántica «un aviso por render»: el flag evita duplicados dentro de un render y cada `$refresh` envía uno; el test espera 1 tras `test()` y 1 tras `$refresh`.
3. Incorporada: caso con el circuito abierto previamente (`falla()` + `abierto()` true) que exige el mensaje del panel, y distingue la delegación directa de `llamar()`.
4. Incorporada: la verificación final admite solo `PanelDeApoyoTest.php` como archivo existente tocado, con su diff acotado.
5. Incorporada: líneas `:80-93` y reemplazo por título hasta `});`, ambos extremos incluidos.
6. Incorporada: `expect($bitacora)->toHaveCount(4)` antes de leer `$bitacora[1][2]`, para que el rojo sea de aserción.
7. Incorporada: sin migración que siembre complementos en 7aecf20 (`grep INSERT INTO addons` vacío); la aserción pasa a `count(*) >= 0` (el catálogo es global, no necesita datos).
8. Resuelta por el arquitecto: ya no se toca la variable; el SHA va literal en `ci.yml:83` y la variable se borra tras el merge. Desaparece el paso 3b.
9. Cerrada por la decisión de la 8: sin pin viejo no hay paso 3b.1 ni CI rojo que validar.

PLAN_LISTO
