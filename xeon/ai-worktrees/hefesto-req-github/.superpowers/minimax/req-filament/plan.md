# Plan req-filament (carril R5): panel Filament del módulo de requerimientos

Spec: `docs/superpowers/specs/2026-11-26-modulo-requerimientos-design.md` (carril R5). Base: rama
`feature/req-nucleo` (núcleo R2 aprobado, HEAD 4d0730e). Solo local: sin push, sin PR, sin CI.

## Diagnóstico

- El núcleo vive en `presets/modulos/requerimientos/src/` con namespace `Hefesto\Modulos\Requerimientos\` y se
  prueba con su propio arranque (`tests/Generador/Modulos/Requerimientos/Arranque.php:37-58`): autoload PSR-4 del
  módulo, `RequerimientosServiceProvider`, `migrate:fresh` con las migraciones del módulo y una transacción por test.
  No hay Filament en el módulo todavía.
- Panel de la suite: `app/Providers/Filament/AdminPanelProvider.php:51-52` (`id('admin')`, `path('admin')`),
  `->spa()` (`:86`), Shield (`:210`). Entrar al panel exige `access_panel_admin` o `super_admin`
  (`app/Models/User.php:63-70`). Los tests de panel apagan el MFA con `config()->set('mfa.enabled', false)`
  (`tests/Feature/EscritorioTest.php:20`).
- Filament 5.11.0 (composer.lock). `Panel::plugin()` llama a `$plugin->register($panel)` en el acto
  (`vendor/filament/filament/src/Panel/Concerns/HasPlugins.php:15-17`), pero las rutas de los recursos se
  registran una sola vez, al cargar `vendor/filament/filament/routes/web.php:176-178`
  (`$resource::registerRoutes($panel)` dentro del grupo `filament.{panel}.` con prefijo y middleware del panel y
  `getAuthMiddleware()`). Como el módulo se registra después de arrancar la app de test, el arranque del panel tiene
  que registrar las rutas del recurso a mano y refrescar las búsquedas por nombre del router.
- Dominio que el panel consume (no se modifica):
  - `Requerimiento` (`src/Models/Requerimiento.php`): global scope de tenant, `descripcion_original` cifrada con
    `EncryptedSeguro` (`:85`), relaciones `versiones`, `clarificaciones`, `trazas`, `eventos`, scope
    `porVencer(int $horas)` (`:192-196`). Borrar lanza `RegistroInmutable`.
  - `RequerimientoPolicy` (`src/Policies/RequerimientoPolicy.php`): `viewAny` con `view_any_requerimiento` o
    `create_requerimiento`; `view` exige mismo tenant y (ser solicitante o `view_any_requerimiento`); nadie borra.
  - `RequerimientoTransiciones::ejecutar(Requerimiento, string $accion, Authenticatable, ?string $motivo, ?string $ip)`
    (`src/Transiciones/RequerimientoTransiciones.php:64-84`): valida con la máquina, sella, fija el plazo de
    emergencia y deja bitácora. Lanza `TransicionRechazada` con `$codigo` en `tenant_denied`, `unknown_transition`,
    `invalid_from`, `role_denied`, `step_up_required`, `reason_required`, `guard_failed`. El step-up se consulta con
    `Gate::allows('step-up-mfa')` (`:80`): la suite no define ese gate, los tests lo definen.
  - Máquina (`resources/statemachine/requerimiento.machine.json`, vía `MaquinaRequerimiento::definicion()`):
    `analizar` borrador→en_clarificacion (solicitante, jefatura); `aprobar` en_clarificacion→aprobado_solicitante
    (guarda `clarificaciones_pendientes eq 0`); `construir` (tech_lead, devsecops); `desplegar` (sistema, devsecops);
    `activar_emergencia` borrador|en_clarificacion→emergencia_fast_track (super_admin, administrador, devsecops;
    `requiresStepUpMfa`, `auditReasonRequired`); `regularizar` (jefatura); `vencer` (solo sistema);
    `regularizar_tardio` (jefatura, administrador; `auditReasonRequired`). Motivo mínimo: 10 caracteres
    (`config/requerimientos.php`).
  - `ProbanzaRequerimientoService::sellar()` y `crearAdenda($r, ['borrador_tsp' => …], $motivo, $autorId)`: cada
    versión guarda `snapshot_json` con `borrador_tsp` (`src/Probanza/ProbanzaRequerimientoService.php:22,77,135`).
- Shield: el CLAUDE.md del repo exige Policy en todo Resource y `HasWidgetShield` en widgets, y un test de candado
  «sin permiso NO se ve, ni en el menú». El permiso de un widget se lee con `getWidgetPermission()` por reflexión
  (`tests/Feature/PermisosPorWidgetTest.php:28-31`).
- Herramientas verificadas en este worktree antes de sellar:
  - `bash .superpowers/minimax/req-filament/pest.sh tests/Generador/Modulos/Requerimientos` → `Tests: 38 passed`.
  - `bash .superpowers/minimax/req-filament/pest.sh tests/Feature/EscritorioTest.php` → `4 passed` (los GET al
    panel funcionan dentro de la imagen, sin `public/build`).
  - `vendor/bin/phpstan analyse -c .superpowers/minimax/req-filament/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos` → `[OK] No errors`.
  - `vendor/` es una copia por hardlink del worktree req-nucleo, con el mismo `composer.lock`.
- **Re-sellado tras la ronda 1** (bloqueo válido del constructor): `PresentacionTest.php` no registraba el autoload
  del módulo y, corrido primero, envenenaba el `ClassLoader` (`missingClasses`). El único cambio de plan es la línea
  `beforeEach(fn () => Arranque::registrarAutoload());` en ese test y el conteo real de la Tarea 6 (63). Lo
  construido en la ronda 1 (d2ba8ba..f512462) se conserva: el constructor aplica ese cambio, vuelve a registrar la
  verificación literal de la Tarea 3 en verde y borra `bloqueo.md`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. El panel es una capa de presentación sobre un servicio que ya
  encapsula el dominio; el mapeo de códigos de rechazo a mensajes es una tabla, y el diff y la línea de tiempo son
  funciones puras. No hay tres variantes ni acoplamiento probado que justifiquen un patrón.

## Reglas para el constructor (todas las tareas)

- Todo el código nuevo va en `presets/modulos/requerimientos/src/Filament/` y
  `presets/modulos/requerimientos/src/Presentacion/` (namespace `Hefesto\Modulos\Requerimientos\…`), vistas Blade en
  `presets/modulos/requerimientos/resources/views/`, y tests en
  `tests/Generador/Modulos/Requerimientos/Filament/`. `declare(strict_types=1);` en todo PHP, clases `final`.
- **No se modifica nada del núcleo R2** (`src/Models`, `src/Policies`, `src/Transiciones`, `src/Maquina`,
  `src/Probanza`, `src/Tenancy`, migraciones, máquina JSON), salvo: registrar en `RequerimientosServiceProvider` la
  carga de vistas del módulo con `loadViewsFrom(dirname(__DIR__).'/resources/views', 'requerimientos')`.
  No se toca `app/`, `composer.json`, `phpunit.xml`, `phpstan.neon`, `tests/Pest.php`, ni
  `.superpowers/minimax/req-filament/{pest.sh,phpstan-modulo.neon}`, ni nada de `~/.claude/skills`.
- Los tests de este plan se copian **tal cual** y no se debilitan. Excepción acotada: el **interior** de
  `ArranquePanel::registrarRutas()` (cómo se registran las rutas del recurso en el router) puede ajustarse a la API
  real de Filament 5.11 que veas en `vendor/`; su contrato (que `RequerimientoResource::getUrl('index'|'view')`
  resuelva y que el GET pase por el middleware del panel, incluido el de autenticación) no.
  Si un test es imposible, se escribe `bloqueo.md` con el motivo.
- Nada escribe `estado` directo: toda transición pasa por `RequerimientoTransiciones::ejecutar()`.
- Toda salida de texto del usuario o del borrador va escapada (`{{ }}` en Blade, nunca `{!! !!}` ni
  `HtmlString` con contenido del registro).
- Accesibilidad (WCAG 2.2 AA): el estado siempre lleva texto (nunca solo color), las líneas del diff llevan prefijo
  textual (`+`/`−`) además del color, y los íconos decorativos van con `aria-hidden`.
- Cada tarea registra su rojo previo y su verde con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-filament <N> [--rojo] '<comando>'`
  y hace commit local con `git commit --only -- <rutas>` (mensaje en español, Conventional Commits, sin atribución a
  IA). Nada de push.
- Al terminar, deja libres los contenedores `req-filament-mariadb-test` y `req-filament-pgsql-test`
  (`docker stop`).

## Tarea 1: plugin, recurso mínimo y candado de acceso

Archivos:
- `presets/modulos/requerimientos/src/Filament/RequerimientosPlugin.php`: implementa `Filament\Contracts\Plugin`,
  `getId(): 'requerimientos'`, `make(): static`, `register()` registra `RequerimientoResource` y el widget
  `EmergenciasPorVencer` (el widget llega en la Tarea 5: en esta tarea solo el recurso).
- `presets/modulos/requerimientos/src/Filament/Resources/Requerimientos/RequerimientoResource.php`: modelo
  `Requerimiento`, `recordTitleAttribute('codigo')`, grupo de navegación «Requerimientos», páginas
  **solo** `index` (`Pages\ListRequerimientos`) y `view` (`Pages\ViewRequerimiento`). `canCreate()` devuelve
  `false` (las jefaturas crean desde el portal), sin `EditAction` ni `DeleteAction` en ningún lado.
  `getEloquentQuery()`: si el usuario no tiene `view_any_requerimiento`, se restringe a
  `solicitante_id = auth()->id()`.
- `.../Pages/ListRequerimientos.php` (ListRecords) y `.../Pages/ViewRequerimiento.php` (ViewRecord), mínimos.
- `tests/Generador/Modulos/Requerimientos/Filament/ArranquePanel.php` y `PanelAccesoTest.php` (abajo).

```php
<?php

declare(strict_types=1);

namespace Tests\Generador\Modulos\Requerimientos\Filament;

use App\Models\User;
use Filament\Facades\Filament;
use Filament\Panel;
use Hefesto\Modulos\Requerimientos\Filament\RequerimientosPlugin;
use Hefesto\Modulos\Requerimientos\Filament\Resources\Requerimientos\RequerimientoResource;
use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Hefesto\Modulos\Requerimientos\Tenancy\ResolutorDeTenant;
use Illuminate\Support\Facades\Route;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Tests\Generador\Modulos\Requerimientos\Arranque;

/**
 * Monta el módulo en el panel `admin` de la suite: plugin, rutas del recurso y un tenant que el test controla
 * con `$this->tenant`. El interior de registrarRutas() puede ajustarse a la API de Filament; el contrato no.
 */
final class ArranquePanel
{
    public const PERMISOS = [
        'access_panel_admin',
        'view_any_requerimiento',
        'create_requerimiento',
        'update_requerimiento',
        'view_descripcion_original_requerimiento',
    ];

    public static function preparar(object $test, string $tenant = 'muni-a'): void
    {
        Arranque::preparar();
        config()->set('mfa.enabled', false);

        $test->tenant = $tenant;
        app()->instance(ResolutorDeTenant::class, new class($test) implements ResolutorDeTenant
        {
            public function __construct(private object $test) {}

            public function tenantActual(): ?string
            {
                return $this->test->tenant;
            }
        });

        foreach (self::PERMISOS as $permiso) {
            Permission::findOrCreate($permiso, 'web');
        }

        $panel = Filament::getPanel('admin');
        if (! $panel->hasPlugin('requerimientos')) {
            $panel->plugin(RequerimientosPlugin::make());
        }
        self::registrarRutas($panel);
        Filament::setCurrentPanel($panel);
    }

    /**
     * @param  list<string>  $permisos
     * @param  list<string>  $roles
     */
    public static function usuario(array $permisos = [], array $roles = []): User
    {
        $usuario = User::factory()->create();
        $usuario->givePermissionTo(['access_panel_admin', ...$permisos]);
        foreach ($roles as $rol) {
            Role::findOrCreate($rol, 'web');
            $usuario->assignRole($rol);
        }

        return $usuario->fresh();
    }

    /**
     * @param  array<string, mixed>  $atributos
     */
    public static function requerimiento(User $solicitante, array $atributos = []): Requerimiento
    {
        return Requerimiento::create(array_merge([
            'departamento' => 'Rentas',
            'solicitante_id' => $solicitante->id,
            'sistema_destino' => 'venta-puestos',
            'canal_origen' => 'portal_web',
            'descripcion_original' => 'Texto original del pedido',
            'descripcion_anonimizada' => 'Texto anonimizado del pedido',
        ], $atributos));
    }

    private static function registrarRutas(Panel $panel): void
    {
        if (Route::has('filament.admin.resources.requerimientos.index')) {
            return;
        }

        // Igual que vendor/filament/filament/routes/web.php:176-178, dentro del grupo del panel.
        Route::name('filament.'.$panel->getId().'.')
            ->prefix($panel->getPath())
            ->middleware($panel->getMiddleware())
            ->group(function () use ($panel): void {
                Route::middleware($panel->getAuthMiddleware())->group(function () use ($panel): void {
                    RequerimientoResource::registerRoutes($panel);
                });
            });

        app('router')->getRoutes()->refreshNameLookups();
        app('router')->getRoutes()->refreshActionLookups();
    }
}
```

```php
<?php

declare(strict_types=1);

use Filament\Facades\Filament;
use Hefesto\Modulos\Requerimientos\Filament\Resources\Requerimientos\RequerimientoResource;
use Tests\Generador\Modulos\Requerimientos\Filament\ArranquePanel;

beforeEach(fn () => ArranquePanel::preparar($this));

it('sin permiso del módulo no entra al listado ni ve el ítem en el menú', function () {
    $this->actingAs(ArranquePanel::usuario());
    $url = RequerimientoResource::getUrl('index');

    $this->get($url)->assertForbidden();
    $this->get(Filament::getPanel('admin')->getUrl())->assertOk()->assertDontSee($url, false);
});

it('con permiso entra al listado y ve el ítem en el menú', function () {
    $this->actingAs(ArranquePanel::usuario(['view_any_requerimiento']));
    $url = RequerimientoResource::getUrl('index');

    $this->get($url)->assertOk();
    $this->get(Filament::getPanel('admin')->getUrl())->assertOk()->assertSee($url, false);
});

it('un requerimiento de otro tenant no se abre, ni siquiera con super_admin', function () {
    $this->tenant = 'cliente-b';
    $ajeno = ArranquePanel::requerimiento(ArranquePanel::usuario(['create_requerimiento']));
    $this->tenant = 'muni-a';

    foreach ([ArranquePanel::usuario(['view_any_requerimiento']), ArranquePanel::usuario([], ['super_admin'])] as $usuario) {
        $this->actingAs($usuario)
            ->get(RequerimientoResource::getUrl('view', ['record' => $ajeno]))
            ->assertNotFound();
    }
});

it('el panel no crea, no edita ni borra requerimientos', function () {
    $this->actingAs(ArranquePanel::usuario(['view_any_requerimiento', 'create_requerimiento', 'update_requerimiento']));

    expect(array_keys(RequerimientoResource::getPages()))->toBe(['index', 'view'])
        ->and(RequerimientoResource::canCreate())->toBeFalse();
});
```

Verificación (rojo antes del código, verde después):
`bash .superpowers/minimax/req-filament/pest.sh tests/Generador/Modulos/Requerimientos/Filament/PanelAccesoTest.php`
→ `Tests: 4 passed`.

Criterios: sin permiso no hay listado (403) ni ítem de menú; con permiso sí; un registro de otro tenant da 404
incluso para `super_admin` (el global scope manda sobre el `Gate::before`); solo páginas index y view.

## Tarea 2: tablero de triage

Archivos:
- `presets/modulos/requerimientos/src/Presentacion/EstadoPresentado.php`: `etiqueta(EstadoRequerimiento): string`,
  `icono(EstadoRequerimiento): string` (heroicon, p. ej. `heroicon-o-pencil-square`) y
  `color(EstadoRequerimiento): string` (`gray|info|success|warning|danger|primary`). Etiquetas exactas:
  `borrador` «Borrador», `en_clarificacion` «En clarificación», `aprobado_solicitante` «Aprobado por solicitante»,
  `en_construccion` «En construcción», `desplegado_auditado` «Desplegado y auditado», `emergencia_fast_track`
  «Emergencia», `regularizacion_vencida` «Regularización vencida».
- `RequerimientoResource::table()`: columnas `codigo` (buscable, ordenable), `departamento`, `sistema_destino`,
  `estado` (badge con `formatStateUsing` → etiqueta, más ícono y color; el texto siempre visible), `es_emergencia`
  (ícono con etiqueta accesible «Emergencia»/«Normal»), `fecha_limite_regularizacion` (fecha), `created_at`.
  Filtros: `departamento` (`SelectFilter` con los departamentos existentes del tenant), `estado` (`SelectFilter` con
  las 7 etiquetas), `es_emergencia` (`TernaryFilter`). Orden por defecto: `created_at` descendente. Acción de fila:
  solo `ViewAction`.
- Test `tests/Generador/Modulos/Requerimientos/Filament/PanelTriageTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Enums\EstadoRequerimiento;
use Hefesto\Modulos\Requerimientos\Filament\Resources\Requerimientos\Pages\ListRequerimientos;
use Hefesto\Modulos\Requerimientos\Presentacion\EstadoPresentado;
use Tests\Generador\Modulos\Requerimientos\Filament\ArranquePanel;

use function Pest\Livewire\livewire;

beforeEach(function () {
    ArranquePanel::preparar($this);
    $this->solicitante = ArranquePanel::usuario(['create_requerimiento']);
    $this->otro = ArranquePanel::usuario(['create_requerimiento']);
    $this->triage = ArranquePanel::usuario(['view_any_requerimiento']);

    $this->rentas = ArranquePanel::requerimiento($this->solicitante);
    $this->transito = ArranquePanel::requerimiento($this->otro, ['departamento' => 'Tránsito', 'sistema_destino' => 'licencias']);
    $this->emergencia = ArranquePanel::requerimiento($this->otro, [
        'departamento' => 'DIDECO',
        'estado' => EstadoRequerimiento::EmergenciaFastTrack,
        'es_emergencia' => true,
        'fecha_limite_regularizacion' => now()->addHours(5),
    ]);

    $this->tenant = 'cliente-b';
    $this->ajeno = ArranquePanel::requerimiento(ArranquePanel::usuario(['create_requerimiento']));
    $this->tenant = 'muni-a';
});

it('triage ve todos los del tenant y ninguno ajeno', function () {
    $this->actingAs($this->triage);

    livewire(ListRequerimientos::class)
        ->assertCanSeeTableRecords([$this->rentas, $this->transito, $this->emergencia])
        ->assertCanNotSeeTableRecords([$this->ajeno]);
});

it('un solicitante sin view_any ve solo los suyos', function () {
    $this->actingAs($this->solicitante);

    livewire(ListRequerimientos::class)
        ->assertCanSeeTableRecords([$this->rentas])
        ->assertCanNotSeeTableRecords([$this->transito, $this->emergencia, $this->ajeno]);
});

it('filtra por departamento, estado y emergencia', function () {
    $this->actingAs($this->triage);

    livewire(ListRequerimientos::class)
        ->filterTable('departamento', 'Tránsito')
        ->assertCanSeeTableRecords([$this->transito])
        ->assertCanNotSeeTableRecords([$this->rentas, $this->emergencia]);

    livewire(ListRequerimientos::class)
        ->filterTable('estado', EstadoRequerimiento::EmergenciaFastTrack->value)
        ->assertCanSeeTableRecords([$this->emergencia])
        ->assertCanNotSeeTableRecords([$this->rentas, $this->transito]);

    livewire(ListRequerimientos::class)
        ->filterTable('es_emergencia', true)
        ->assertCanSeeTableRecords([$this->emergencia])
        ->assertCanNotSeeTableRecords([$this->rentas, $this->transito]);
});

it('busca por código', function () {
    $this->actingAs($this->triage);

    livewire(ListRequerimientos::class)
        ->searchTable($this->transito->codigo)
        ->assertCanSeeTableRecords([$this->transito])
        ->assertCanNotSeeTableRecords([$this->rentas, $this->emergencia]);
});

it('el estado se muestra con texto, no solo con color', function () {
    $this->actingAs($this->triage);

    livewire(ListRequerimientos::class)
        ->assertTableColumnFormattedStateSet('estado', 'Emergencia', record: $this->emergencia)
        ->assertTableColumnFormattedStateSet('estado', 'Borrador', record: $this->rentas);

    $etiquetas = array_map(fn (EstadoRequerimiento $e) => EstadoPresentado::etiqueta($e), EstadoRequerimiento::cases());
    expect(array_unique($etiquetas))->toHaveCount(7);
    foreach (EstadoRequerimiento::cases() as $estado) {
        expect(EstadoPresentado::etiqueta($estado))->not->toBe('')
            ->and(EstadoPresentado::icono($estado))->toStartWith('heroicon-')
            ->and(EstadoPresentado::color($estado))->toBeIn(['gray', 'info', 'success', 'warning', 'danger', 'primary']);
    }
});
```

Verificación: `bash .superpowers/minimax/req-filament/pest.sh tests/Generador/Modulos/Requerimientos/Filament/PanelTriageTest.php`
→ `Tests: 5 passed`.

## Tarea 3: vista con descripción protegida, diff escapado del borrador y línea de tiempo

Archivos:
- `presets/modulos/requerimientos/src/Presentacion/DiffDeLineas.php`:
  `public static function calcular(string $antes, string $despues): array` que devuelve
  `list<array{tipo: 'igual'|'quitada'|'agregada', linea: string}>`. Algoritmo: se normaliza `\r\n` a `\n`, se quita
  **un** `\n` final de cada lado, y un texto vacío es cero líneas. Se separan el prefijo y el sufijo comunes; al
  bloque del medio se le aplica LCS si `count(medioAntes) * count(medioDespues) <= 250000`, y si no, todas las
  quitadas seguidas de todas las agregadas. Dentro de cada bloque de cambio, primero las quitadas y luego las
  agregadas.
- `presets/modulos/requerimientos/src/Presentacion/HitoDeTiempo.php` (`final readonly`: `tipo`
  `solicitud|clarificacion|transicion|pull_request|auditoria`, `ocurrido` `Carbon`, `titulo`, `detalle ?string`) y
  `LineaDeTiempo.php` con `de(Requerimiento): list<HitoDeTiempo>`:
  - `solicitud`: `created_at`, título «Solicitud de {departamento}».
  - `clarificacion`: `respondido_en ?? created_at`, título = pregunta, detalle = respuesta o «Sin responder».
  - `transicion` (de `eventos`): `ocurrido_en`, título «{transicion}: {estado_desde} → {estado_hasta}» con las
    etiquetas de `EstadoPresentado`, detalle = motivo.
  - `pull_request` (de `trazas` con `github_pr_number`): `created_at`, título «PR #{n} en {github_repo}», detalle =
    estado del CI.
  - `auditoria` (de `trazas` con `audit_lote_id`): `sincronizado_en ?? updated_at`, título
    «Auditoría en producción: lote {audit_lote_id}».
  - Orden: `ocurrido` ascendente; en empate, el orden de tipos de arriba.
  - Las relaciones se leen sin N+1 (`loadMissing`).
- `ViewRequerimiento` + infolist del recurso:
  - Datos: código, estado (con etiqueta), departamento, sistema destino, canal, emergencia y plazo.
  - «Descripción»: **siempre** `descripcion_anonimizada`. Una sección «Descripción original» visible **solo** si
    `auth()->user()->can('view_descripcion_original_requerimiento')`; sin el permiso, el texto original no llega al
    HTML.
  - «Borrador TypeSpec»: el diff entre las dos últimas versiones (`req_versiones`, `snapshot_json['borrador_tsp']`);
    con una sola versión o ninguna, el borrador actual completo como líneas `igual`. Vista Blade
    `requerimientos::diff-borrador` con `<pre>`; cada línea en un elemento con
    `data-diff="igual|quitada|agregada"` y prefijo textual `  `/`− `/`+ `; contenido con `{{ }}`.
  - «Línea de tiempo»: vista `requerimientos::linea-de-tiempo` como lista ordenada (`<ol>`) con fecha, título y
    detalle escapados.
- Tests `tests/Generador/Modulos/Requerimientos/Filament/PresentacionTest.php` y `PanelVistaTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Presentacion\DiffDeLineas;
use Tests\Generador\Modulos\Requerimientos\Arranque;

// Sin esto, si este archivo corre primero, el autoload del módulo no existe y Composer recuerda la clase como
// ausente para el resto del proceso (bloqueo de la ronda 1).
beforeEach(fn () => Arranque::registrarAutoload());

it('calcula un diff de líneas estable', function () {
    expect(DiffDeLineas::calcular("a\nb\nc", "a\nx\nc"))->toBe([
        ['tipo' => 'igual', 'linea' => 'a'],
        ['tipo' => 'quitada', 'linea' => 'b'],
        ['tipo' => 'agregada', 'linea' => 'x'],
        ['tipo' => 'igual', 'linea' => 'c'],
    ])
        ->and(DiffDeLineas::calcular('', 'uno'))->toBe([['tipo' => 'agregada', 'linea' => 'uno']])
        ->and(DiffDeLineas::calcular("igual\n", 'igual'))->toBe([['tipo' => 'igual', 'linea' => 'igual']])
        ->and(DiffDeLineas::calcular("a\r\nb", "a\nb"))->toBe([
            ['tipo' => 'igual', 'linea' => 'a'],
            ['tipo' => 'igual', 'linea' => 'b'],
        ]);
});

it('no explota con borradores grandes', function () {
    $comun = array_map(fn (int $i) => "linea {$i}", range(1, 1000));
    $antes = implode("\n", [...$comun, ...array_map(fn (int $i) => "vieja {$i}", range(1, 1000)), ...$comun]);
    $despues = implode("\n", [...$comun, ...array_map(fn (int $i) => "nueva {$i}", range(1, 1000)), ...$comun]);

    $inicio = microtime(true);
    $diff = DiffDeLineas::calcular($antes, $despues);
    $segundos = microtime(true) - $inicio;

    $cuenta = array_count_values(array_column($diff, 'tipo'));
    expect($cuenta)->toBe(['igual' => 2000, 'quitada' => 1000, 'agregada' => 1000])
        ->and($segundos)->toBeLessThan(2.0);
});
```

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Filament\Resources\Requerimientos\RequerimientoResource;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoClarificacion;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoTraza;
use Hefesto\Modulos\Requerimientos\Presentacion\LineaDeTiempo;
use Hefesto\Modulos\Requerimientos\Probanza\ProbanzaRequerimientoService;
use Tests\Generador\Modulos\Requerimientos\Filament\ArranquePanel;

beforeEach(function () {
    ArranquePanel::preparar($this);
    $this->solicitante = ArranquePanel::usuario(['create_requerimiento']);
    $this->triage = ArranquePanel::usuario(['view_any_requerimiento']);
    $this->lector = ArranquePanel::usuario(['view_any_requerimiento', 'view_descripcion_original_requerimiento']);
    $this->req = ArranquePanel::requerimiento($this->solicitante, [
        'descripcion_original' => 'Original: lo pidió Juan Pérez por teléfono',
        'descripcion_anonimizada' => 'Anonimizado: lo pidió [PERSONA_1] por teléfono',
        'borrador_tsp' => "model A {\n  a: string;\n}\n",
    ]);
    $this->url = RequerimientoResource::getUrl('view', ['record' => $this->req]);
});

it('muestra la descripción anonimizada y la original solo con permiso', function () {
    $this->actingAs($this->triage)->get($this->url)
        ->assertOk()
        ->assertSee('Anonimizado: lo pidió [PERSONA_1] por teléfono')
        ->assertDontSee('Juan Pérez');

    $this->actingAs($this->lector)->get($this->url)
        ->assertOk()
        ->assertSee('Original: lo pidió Juan Pérez por teléfono');
});

it('el diff del borrador entre versiones va escapado y marca lo agregado y lo quitado', function () {
    $probanza = app(ProbanzaRequerimientoService::class);
    $probanza->sellar($this->req, $this->solicitante->id);
    $probanza->crearAdenda(
        $this->req->fresh(),
        ['borrador_tsp' => "model A {\n  b: <script>alert(1)</script>;\n}\n"],
        'Cambio del campo a por b en el borrador',
        $this->solicitante->id,
    );

    $html = (string) $this->actingAs($this->triage)->get($this->url)->assertOk()->getContent();

    expect($html)->not->toContain('<script>alert(1)</script>')
        ->and($html)->toContain('&lt;script&gt;alert(1)&lt;/script&gt;')
        ->and($html)->toContain('data-diff="agregada"')
        ->and($html)->toContain('data-diff="quitada"');
});

it('la línea de tiempo va de la solicitud a la auditoría en producción', function () {
    RequerimientoClarificacion::create([
        'requerimiento_id' => $this->req->id,
        'eje_tecnico' => 'rbac',
        'pregunta' => '¿Qué roles pueden revertir el bloqueo?',
        'tipo' => 'texto',
        'bloqueante' => true,
        'respuesta' => 'Solo la jefatura de Rentas',
        'respondido_por' => $this->solicitante->id,
        'respondido_en' => now()->addMinute(),
    ]);
    RequerimientoTraza::create([
        'requerimiento_id' => $this->req->id,
        'github_repo' => 'buguenocesar92/venta-puestos',
        'github_branch' => 'feat/req-2026-0001-bloqueo',
        'github_pr_number' => 42,
        'estado_ci' => 'mergeado',
        'audit_lote_id' => 'lote-77',
        'sincronizado_en' => now()->addMinutes(3),
        'created_at' => now()->addMinutes(2),
    ]);

    $hitos = app(LineaDeTiempo::class)->de($this->req->fresh());
    expect(array_map(fn ($h) => $h->tipo, $hitos))->toBe(['solicitud', 'clarificacion', 'pull_request', 'auditoria']);

    $this->actingAs($this->triage)->get($this->url)
        ->assertOk()
        ->assertSeeInOrder(['Solicitud de Rentas', '¿Qué roles pueden revertir el bloqueo?', 'PR #42', 'lote lote-77']);
});
```

Verificación: `bash .superpowers/minimax/req-filament/pest.sh tests/Generador/Modulos/Requerimientos/Filament/PresentacionTest.php tests/Generador/Modulos/Requerimientos/Filament/PanelVistaTest.php`
→ `Tests: 5 passed`.

## Tarea 4: acciones de transición

Archivos:
- `presets/modulos/requerimientos/src/Filament/Resources/Requerimientos/Acciones/AccionesDeTransicion.php`:
  construye una `Filament\Actions\Action` por transición de la máquina **excepto `vencer`** (solo la ejecuta el
  sistema). Nombre de la acción = nombre de la transición. Etiquetas: analizar «Enviar a clarificación», aprobar
  «Aprobar», construir «Pasar a construcción», desplegar «Marcar desplegado», activar_emergencia «Activar
  emergencia», regularizar «Regularizar», regularizar_tardio «Regularizar fuera de plazo».
  - Visible solo si el estado actual del registro está en el `from` de la transición y el usuario puede `view` el
    registro.
  - Si la transición tiene `auditReasonRequired`, la acción lleva un formulario con `Textarea::make('motivo')`
    `required()` y `minLength(config('requerimientos.motivo_minimo'))`, con label «Motivo».
  - Si tiene `requiresStepUpMfa` o `auditReasonRequired`, la acción pide confirmación (`requiresConfirmation()`).
  - Al ejecutar: `app(RequerimientoTransiciones::class)->ejecutar($record, $nombre, auth()->user(), $data['motivo'] ?? null, request()->ip())`.
    En éxito, notificación `success` «Transición aplicada» y refresco del registro. Ante `TransicionRechazada`,
    notificación `danger` según `$codigo`:
    - `role_denied`: «Tu rol no permite esta transición».
    - `step_up_required`: «Confirma tu segundo factor antes de continuar».
    - `reason_required`: «La transición exige un motivo».
    - `guard_failed`: «No se cumplen las condiciones».
    - `invalid_from` y `unknown_transition`: «La transición no aplica al estado actual».
    - `tenant_denied`: «Requerimiento fuera de tu organización».
    - Cualquier otro: «No se pudo aplicar la transición».
    Ninguna otra excepción se silencia.
- `ViewRequerimiento::getHeaderActions()` devuelve esas acciones.
- Test `tests/Generador/Modulos/Requerimientos/Filament/PanelTransicionesTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Enums\EstadoRequerimiento;
use Hefesto\Modulos\Requerimientos\Filament\Resources\Requerimientos\Pages\ViewRequerimiento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoClarificacion;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoEvento;
use Hefesto\Modulos\Requerimientos\Transiciones\RequerimientoTransiciones;
use Illuminate\Support\Facades\Gate;
use Tests\Generador\Modulos\Requerimientos\Filament\ArranquePanel;

use function Pest\Livewire\livewire;

beforeEach(function () {
    ArranquePanel::preparar($this);
    $this->jefatura = ArranquePanel::usuario(['view_any_requerimiento'], ['jefatura']);
    $this->devsecops = ArranquePanel::usuario(['view_any_requerimiento'], ['devsecops']);
    $this->req = ArranquePanel::requerimiento($this->jefatura);
    $this->pagina = fn () => livewire(ViewRequerimiento::class, ['record' => $this->req->getRouteKey()]);
});

it('solo ofrece las transiciones que salen del estado actual y nunca vencer', function () {
    $this->actingAs($this->jefatura);

    ($this->pagina)()
        ->assertActionVisible('analizar')
        ->assertActionVisible('activar_emergencia')
        ->assertActionHidden('aprobar')
        ->assertActionHidden('construir')
        ->assertActionDoesNotExist('vencer');
});

it('analizar pasa por el servicio y deja bitácora', function () {
    $this->actingAs($this->jefatura);

    ($this->pagina)()->callAction('analizar')->assertNotified('Transición aplicada');

    expect($this->req->fresh()->estado)->toBe(EstadoRequerimiento::EnClarificacion)
        ->and(RequerimientoEvento::query()->where('requerimiento_id', $this->req->id)->where('transicion', 'analizar')->exists())->toBeTrue();
});

it('un rol que no corresponde no cambia el estado ni deja bitácora', function () {
    $this->actingAs($this->devsecops);

    ($this->pagina)()->callAction('analizar')->assertNotified('Tu rol no permite esta transición');

    expect($this->req->fresh()->estado)->toBe(EstadoRequerimiento::Borrador)
        ->and(RequerimientoEvento::query()->where('requerimiento_id', $this->req->id)->count())->toBe(0);
});

it('aprobar con clarificaciones bloqueantes pendientes avisa y no sella', function () {
    $this->actingAs($this->jefatura);
    app(RequerimientoTransiciones::class)->ejecutar($this->req, 'analizar', $this->jefatura);
    RequerimientoClarificacion::create([
        'requerimiento_id' => $this->req->id,
        'eje_tecnico' => 'colision_datos',
        'pregunta' => '¿Qué pasa con las ventas activas?',
        'tipo' => 'texto',
        'bloqueante' => true,
    ]);

    ($this->pagina)()->callAction('aprobar')->assertNotified('No se cumplen las condiciones');

    $fresco = $this->req->fresh();
    expect($fresco->estado)->toBe(EstadoRequerimiento::EnClarificacion)
        ->and($fresco->hash_integridad_sha256)->toBeNull();
});

it('activar emergencia exige motivo', function () {
    Gate::define('step-up-mfa', fn () => true);
    $this->actingAs($this->devsecops);

    ($this->pagina)()
        ->callAction('activar_emergencia', data: ['motivo' => ''])
        ->assertHasFormErrors(['motivo' => 'required']);

    expect($this->req->fresh()->estado)->toBe(EstadoRequerimiento::Borrador);
});

it('activar emergencia sin segundo factor reciente pide confirmarlo y no cambia nada', function () {
    Gate::define('step-up-mfa', fn () => false);
    $this->actingAs($this->devsecops);

    ($this->pagina)()
        ->callAction('activar_emergencia', data: ['motivo' => 'Bloqueo urgente de puestos por error de conteo'])
        ->assertNotified('Confirma tu segundo factor antes de continuar');

    expect($this->req->fresh()->estado)->toBe(EstadoRequerimiento::Borrador);
});

it('activar emergencia con rol, segundo factor y motivo fija el plazo de 24 h', function () {
    Gate::define('step-up-mfa', fn () => true);
    $this->actingAs($this->devsecops);

    ($this->pagina)()
        ->callAction('activar_emergencia', data: ['motivo' => 'Bloqueo urgente de puestos por error de conteo'])
        ->assertNotified('Transición aplicada');

    $fresco = $this->req->fresh();
    expect($fresco->estado)->toBe(EstadoRequerimiento::EmergenciaFastTrack)
        ->and($fresco->es_emergencia)->toBeTrue()
        ->and($fresco->fecha_limite_regularizacion->between(now()->addHours(24)->subMinute(), now()->addHours(24)->addMinute()))->toBeTrue()
        ->and(RequerimientoEvento::query()->where('requerimiento_id', $this->req->id)->value('motivo'))
        ->toBe('Bloqueo urgente de puestos por error de conteo');
});

it('el código del panel nunca escribe el estado directo', function () {
    $directorio = dirname((new ReflectionClass(ViewRequerimiento::class))->getFileName(), 3);
    $fuentes = '';
    foreach (new RecursiveIteratorIterator(new RecursiveDirectoryIterator($directorio, FilesystemIterator::SKIP_DOTS)) as $archivo) {
        if (str_ends_with($archivo->getFilename(), '.php')) {
            $fuentes .= file_get_contents($archivo->getPathname());
        }
    }

    expect($fuentes)->not->toBe('')
        ->not->toMatch('/[\'"]estado[\'"]\s*=>/')
        ->not->toContain('->estado =')
        ->not->toContain("setAttribute('estado'");
});
```

(`dirname(…, 3)` desde `Pages/ViewRequerimiento.php` es `src/Filament`: recorre todo el código Filament del
módulo.)

Verificación: `bash .superpowers/minimax/req-filament/pest.sh tests/Generador/Modulos/Requerimientos/Filament/PanelTransicionesTest.php`
→ `Tests: 8 passed`.

## Tarea 5: widget de emergencias por vencer

Archivos:
- `presets/modulos/requerimientos/src/Filament/Widgets/EmergenciasPorVencer.php`: `Filament\Widgets\TableWidget`
  con `use BezhanSalleh\FilamentShield\Traits\HasWidgetShield;`.
  - Consulta: `Requerimiento::query()->porVencer(24)` (el global scope acota al tenant), ordenada por
    `fecha_limite_regularizacion` ascendente.
  - Columnas: `codigo`, `departamento` y una columna de plazo con el texto «Vence en {h} h», donde
    `h = intdiv(segundos restantes, 3600)`; con menos de una hora, «Vence en menos de 1 h».
  - Estado vacío con el título exacto «No hay emergencias por regularizar en las próximas 24 horas».
  - Sin acciones que cambien datos.
- Registrar el widget en `RequerimientosPlugin::register()` (`->widgets([...])`).
- Test `tests/Generador/Modulos/Requerimientos/Filament/PanelEmergenciasTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Enums\EstadoRequerimiento;
use Hefesto\Modulos\Requerimientos\Filament\Widgets\EmergenciasPorVencer;
use Spatie\Permission\Models\Permission;
use Tests\Generador\Modulos\Requerimientos\Filament\ArranquePanel;

use function Pest\Livewire\livewire;

function permisoDelWidgetDeEmergencias(): string
{
    $metodo = new ReflectionMethod(EmergenciasPorVencer::class, 'getWidgetPermission');
    $permiso = $metodo->invoke(null);
    expect($permiso)->toBeString()->not->toBe('');
    Permission::findOrCreate($permiso, 'web');

    return $permiso;
}

beforeEach(function () {
    ArranquePanel::preparar($this);
    $this->permiso = permisoDelWidgetDeEmergencias();
    $solicitante = ArranquePanel::usuario(['create_requerimiento']);
    $emergencia = fn (int $minutos) => [
        'estado' => EstadoRequerimiento::EmergenciaFastTrack,
        'es_emergencia' => true,
        'fecha_limite_regularizacion' => now()->addMinutes($minutos),
    ];
    $this->pronto = ArranquePanel::requerimiento($solicitante, $emergencia(3 * 60 + 30));
    $this->lejos = ArranquePanel::requerimiento($solicitante, $emergencia(30 * 60));
    // El correlativo es por tenant: se consumen dos códigos en cliente-b para que el ajeno no comparta código
    // (REQ-YYYY-0003) con los dos de muni-a (0001 y 0002) y assertDontSee pruebe el aislamiento de verdad.
    $this->tenant = 'cliente-b';
    $ajenoSolicitante = ArranquePanel::usuario(['create_requerimiento']);
    ArranquePanel::requerimiento($ajenoSolicitante);
    ArranquePanel::requerimiento($ajenoSolicitante);
    $this->ajeno = ArranquePanel::requerimiento($ajenoSolicitante, $emergencia(60));
    $this->tenant = 'muni-a';
});

it('sin el permiso del widget no se ve', function () {
    $this->actingAs(ArranquePanel::usuario(['view_any_requerimiento']));

    expect(EmergenciasPorVencer::canView())->toBeFalse();
});

it('lista solo las del tenant que vencen en menos de 24 h, con el plazo en texto', function () {
    $this->actingAs(ArranquePanel::usuario(['view_any_requerimiento', $this->permiso]));

    expect(EmergenciasPorVencer::canView())->toBeTrue();
    livewire(EmergenciasPorVencer::class)
        ->assertSee($this->pronto->codigo)
        ->assertSee('Vence en 3 h')
        ->assertDontSee($this->lejos->codigo)
        ->assertDontSee($this->ajeno->codigo);
});

it('sin emergencias muestra el estado vacío en texto', function () {
    $this->tenant = 'tenant-vacio';
    $this->actingAs(ArranquePanel::usuario(['view_any_requerimiento', $this->permiso]));

    livewire(EmergenciasPorVencer::class)
        ->assertSee('No hay emergencias por regularizar en las próximas 24 horas');
});
```

Verificación: `bash .superpowers/minimax/req-filament/pest.sh tests/Generador/Modulos/Requerimientos/Filament/PanelEmergenciasTest.php`
→ `Tests: 3 passed`.

## Tarea 6: calidad, regresión y documentación

Archivos: `presets/modulos/requerimientos/README.md` (sección «Panel Filament»: cómo se registra el plugin en un
panel con `->plugin(RequerimientosPlugin::make())`, los permisos que usa —`view_any_requerimiento`,
`view_descripcion_original_requerimiento` y el del widget— y que el host debe definir el gate `step-up-mfa`).

Verificación (cada una con `verificar.sh req-filament 6`):
1. `bash .superpowers/minimax/req-filament/pest.sh tests/Generador/Modulos/Requerimientos` → todos en verde
   (38 del núcleo + 25 nuevos = 63), 0 fallidos.
2. `bash .superpowers/minimax/req-filament/pest.sh tests/Feature/PermisosPorWidgetTest.php tests/Feature/NingunPermisoHuerfanoTest.php tests/Feature/EscritorioTest.php tests/Generador/LosTestsDelGeneradorNoViajanTest.php`
   → verde: el panel de la app no cambia.
3. `vendor/bin/phpstan analyse -c .superpowers/minimax/req-filament/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos`
   → `[OK] No errors`, sin `@phpstan-ignore` nuevos.
4. `vendor/bin/pint --test presets/modulos/requerimientos tests/Generador/Modulos/Requerimientos` → sin cambios
   pendientes.

## Verificación final (tarea `final`)

1. `bash .superpowers/minimax/req-filament/pest.sh tests/Generador/Modulos/Requerimientos` → 0 fallidos.
2. `red-team-fuzzer .` → salida 0.
3. `universal-pattern-detector --with-semgrep .` → salida 0.
4. `docker stop req-filament-mariadb-test req-filament-pgsql-test` (liberar contenedores).

## Fuera de alcance

- Crear o editar requerimientos desde el panel (los crea el portal R6; las adendas, el servicio de probanza).
- El puente GitHub y la sincronización de trazas (R4): el panel solo lee `req_trazas`.
- Registrar el plugin en `app/Providers/Filament/AdminPanelProvider.php` del scaffold (lo hará `module add`).
- Definir el gate `step-up-mfa` en el host, y el flujo de re-autenticación del segundo factor.
- Cambios al núcleo R2 o a la máquina de estados.
- Capturas de UI en navegador real: se intentan después de aprobar, si el panel levanta en local.

PLAN_LISTO
