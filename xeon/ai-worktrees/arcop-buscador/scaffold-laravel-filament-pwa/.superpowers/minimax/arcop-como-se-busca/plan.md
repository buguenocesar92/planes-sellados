# Plan: el buscador de titulares generado sabe decir cómo se busca (el alta ARCOP daba 500)

## Diagnóstico
El formulario de recepción de solicitudes ARCOP del paquete de interfaz municipal
(`vendor/muni-graneros/laravel-muni-ui/src/Filament/Privacidad/SolicitudResource.php:172`) pide el texto de ayuda del
selector de titular con `self::plugin()->buscador()->comoSeBusca()`. `buscador()` devuelve lo que el sistema enlazó a
`Muni\Shared\Privacidad\Contratos\BuscaTitulares`; en el scaffold es `App\Privacidad\BuscadorDePersonas`
(`app/Providers/AppServiceProvider.php:68`), que solo define `buscar()` y `encontrar()`
(`app/Privacidad/BuscadorDePersonas.php:39` y `:65`). El contrato `BuscaTitulares` no declara `comoSeBusca()`, así que
PHPStan no lo ve (el paquete lo tiene en su baseline) y el fallo solo aparece al abrir «Nueva solicitud»: error fatal por
método inexistente → 500 en todo sistema generado. `tests/Feature/ArcopListoTest.php` no monta esa página.

Otros sistemas municipales lo resolvieron agregando el método a su buscador; p. ej. discapacidad devuelve
«Busca por RUT, nombre o apellido en el registro comunal.». El paquete compartido publicará más adelante una interfaz
opcional para este método (aún sin etiqueta): NO se implementa en este plan.

Entorno: en este worktree no hay `vendor/` ni stack. Instalar con `~/bin/carga-segura arcop-scaf -- php
~/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-progress` (Composer ≥ 2.11; el del host es
viejo y rechaza el lock; si pide credenciales de paquetes privados, `COMPOSER_AUTH` con el token de la cuenta
muni-graneros de `gh`, sin imprimirlo ni escribirlo en disco). Los tests de `tests/Feature` usan MariaDB: usar
`tools/dev/test-aislado.sh` o una MariaDB y un Redis efímeros propios (credenciales por variables de entorno, se
retiran al terminar). Todo comando pesado por `~/bin/carga-segura arcop-scaf -- <cmd>`, uno a la vez (la cola puede
tardar: esperar, no saltarla). Temporales nunca en `/tmp`: `~/ai-worktrees/_pruebas-arcop/`. No leer archivos de entorno
reales; no tocar `.githooks`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es agregar un método que devuelve un texto a una clase existente, con su prueba; un arreglo de causa no es un patrón.

## Tarea 1 — Reproducir el 500 y agregar `comoSeBusca()`

Archivos (y solo estos):
- NUEVO `tests/Feature/ArcopNuevaSolicitudTest.php`
- `app/Privacidad/BuscadorDePersonas.php`

### 1a. Prueba (escribirla ANTES del código)

```php
<?php

use App\Models\User;
use App\Privacidad\BuscadorDePersonas;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Muni\Shared\Privacidad\Contratos\BuscaTitulares;
use Muni\Ui\Filament\Privacidad\PanelArcopPlugin;
use Muni\Ui\Filament\Privacidad\SolicitudResource\Pages\CreateSolicitud;
use Spatie\Permission\Models\Permission;

use function Pest\Livewire\livewire;

/**
 * La pantalla «Nueva solicitud» del ciclo ARCOP abre.
 *
 * El formulario del paquete le pregunta al buscador del sistema cómo se busca
 * a un titular, para decírselo a quien atiende el mesón. Ese método no está en
 * el contrato `BuscaTitulares`, así que ni PHPStan ni `ArcopListoTest` notaban
 * que el buscador de fábrica no lo tenía: el sistema nacía con la pantalla de
 * recepción de solicitudes de la Ley 21.719 respondiendo 500.
 */
uses(RefreshDatabase::class);

/** Cuenta del mesón: puede ver y recibir solicitudes, y nada más. */
function cuentaDelMesonArcop(bool $puedeRecibir = true): User
{
    $plugin = Filament::getPanel('admin')->getPlugin(PanelArcopPlugin::ID);

    $permisos = [$plugin->permisoVer()];

    if ($puedeRecibir) {
        $permisos[] = $plugin->permisoRecibir();
    }

    $cuenta = User::factory()->create();

    foreach ($permisos as $permiso) {
        Permission::findOrCreate($permiso, 'web');
    }

    $cuenta->givePermissionTo($permisos);

    return $cuenta;
}

it('el buscador de fábrica dice cómo se busca a un titular', function () {
    $buscador = app(BuscaTitulares::class);

    expect($buscador)->toBeInstanceOf(BuscadorDePersonas::class);
    expect(method_exists($buscador, 'comoSeBusca'))->toBeTrue('falta comoSeBusca() en el buscador');

    $texto = $buscador->comoSeBusca();

    // Describe lo que `buscar()` hace de verdad: documento, nombres y apellidos.
    expect($texto)->toBeString()->not->toBeEmpty()
        ->toContain('documento')
        ->toContain('nombre')
        ->toContain('apellido');
});

it('quien recibe solicitudes puede abrir «Nueva solicitud»', function () {
    Filament::setCurrentPanel(Filament::getPanel('admin'));
    $this->actingAs(cuentaDelMesonArcop());

    livewire(CreateSolicitud::class)
        ->assertOk()
        ->assertSee(app(BuscaTitulares::class)->comoSeBusca());
});

it('quien no puede recibir solicitudes no abre «Nueva solicitud»', function () {
    // El arreglo no abre la pantalla a nadie más: sin el permiso de recibir,
    // sigue cerrada.
    Filament::setCurrentPanel(Filament::getPanel('admin'));
    $this->actingAs(cuentaDelMesonArcop(puedeRecibir: false));

    livewire(CreateSolicitud::class)->assertForbidden();
});
```

Las ASERCIONES no se cambian. Solo si la convención del scaffold para crear cuentas de prueba o fijar el panel lo exige
(p. ej. otro guard, un helper existente para autenticar en el panel, un segundo factor obligatorio en pruebas), se puede
ajustar el cuerpo de `cuentaDelMesonArcop()` y las dos líneas de preparación (`setCurrentPanel`/`actingAs`), dejando un
comentario que diga por qué. La cuenta de prueba NO puede ser superadministrador ni saltarse permisos con `Gate::before`:
la tercera prueba debe seguir siendo significativa.

Registrar el rojo (la primera y la segunda prueba deben fallar por el método inexistente; la tercera pasa):

    bash $S/verificar.sh arcop-como-se-busca 1 --rojo '<comando pest de abajo, solo sobre tests/Feature/ArcopNuevaSolicitudTest.php>'

Si la segunda prueba falla por OTRA causa distinta de `comoSeBusca` (no es el 500 descrito), detenerse y escribir
`.superpowers/minimax/arcop-como-se-busca/bloqueo.md` con el error literal.

### 1b. Código
En `App\Privacidad\BuscadorDePersonas`, después de `encontrar()`:

```php
    /**
     * Qué puede escribir quien atiende para encontrar al titular.
     *
     * El formulario de recepción lo muestra bajo el selector. Tiene que decir
     * lo que `buscar()` hace de verdad: si este sistema cambia cómo busca,
     * cambia también esta frase.
     */
    public function comoSeBusca(): string
    {
        return 'Busca por número de documento (con o sin puntos y guion), nombres o apellidos.';
    }
```

Sin `implements` nuevo, sin tocar `composer.json`, sin `@phpstan-ignore` ni baseline. Actualizar el docblock de la
clase solo si hace falta para mencionar el método (opcional).

### Verificación (todo por `~/bin/carga-segura arcop-scaf -- …`, registrado con `verificar.sh`)

    bash $S/verificar.sh arcop-como-se-busca 1 '<pest con base de datos> tests/Feature/ArcopNuevaSolicitudTest.php tests/Feature/ArcopListoTest.php'

Salida esperada: 8 pruebas pasan (3 nuevas + 5 de ArcopListoTest), 0 fallan.

    bash $S/verificar.sh arcop-como-se-busca final './vendor/bin/pint --test app/Privacidad/BuscadorDePersonas.php tests/Feature/ArcopNuevaSolicitudTest.php'
    bash $S/verificar.sh arcop-como-se-busca final '~/bin/carga-segura arcop-scaf -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
    bash $S/verificar.sh arcop-como-se-busca final 'red-team-fuzzer .'
    bash $S/verificar.sh arcop-como-se-busca final 'universal-pattern-detector --with-semgrep .'

Todas con código de salida 0. (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.)

### Criterios de aceptación
- Las tres pruebas existen con las aserciones de arriba y pasan; el rojo previo quedó registrado con `--rojo`.
- Revertir solo el método (`git stash` del archivo de `app/`) vuelve a poner en rojo las dos primeras pruebas; dejar esa
  comprobación anotada en el informe final (y restaurar el cambio).
- Un solo commit local, en español y sin atribución a ninguna IA:
  `git commit --only -m "El buscador de titulares dice cómo se busca: «Nueva solicitud» ARCOP abría con error 500" -- app/Privacidad/BuscadorDePersonas.php tests/Feature/ArcopNuevaSolicitudTest.php`
  con cuerpo de 2-3 líneas con el porqué.
- Árbol limpio al terminar. NO hacer push ni abrir PR.

## Fuera de alcance
- Implementar la interfaz opcional del paquete compartido o subir versiones en `composer.json`/`composer.lock`.
- Cambiar el paquete de interfaz en `vendor/` o el contrato `BuscaTitulares`.
- Otros sistemas (inventario, seguridad, discapacidad).
- Publicar, abrir PR o fusionar (lo hace el arquitecto).

PLAN_LISTO
