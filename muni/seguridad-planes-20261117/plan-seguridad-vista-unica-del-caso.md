# Plan: Seguridad — «Todo sobre este caso» en la ficha del incidente y vincular un procedimiento suelto

Slug: `vista-unica-del-caso`. Base: `<<BASE>>` = la punta de `release/claude-integracion-4-20261118` (al escribir este plan, `c06b9374`). Se construye en una rama nueva que parte de ese commit, en su propio worktree. El diagnóstico se leyó en `/tmp/ai-worktrees/seguridad-integracion-4` (esa misma rama): si al partir de `<<BASE>>` una línea citada se movió, manda el contenido citado, no el número.

Origen: prueba en terreno del 17-nov-2026. El dueño registró desde la app un procedimiento con fotos y audio y, en el panel, tuvo que buscar el mismo hecho en lugares distintos: el incidente, el procedimiento, las fotos, el audio con su transcripción y el turno. Diseño: `diseno-caso-unico-telefono-mfa-fuerte.md`, bloque A («Vista única del caso»). Este plan es la **primera etapa** de ese bloque: la ficha del incidente del panel. El turno, el PDF y la consola quedan para después (ver «Fuera de alcance»).

## Diagnóstico

### A. Dónde está hoy cada parte del caso (todo existe, nada está junto)

- **La ficha del incidente** son dos páginas: `app/Filament/Resources/Incidentes/Pages/ViewIncidente.php` (sólo lectura; `:19-20` dice «Sin infolist propio: Filament muestra el mismo formulario deshabilitado») y `EditIncidente.php`. Las dos cuelgan al pie un único widget, `CronologiaDeAudio` (`ViewIncidente.php:52-57`, `EditIncidente.php:140-145`).
- **Bitácora de estados y asignación:** existe en `activity('despacho')` sobre el incidente (`app/Services/Despacho/Despachador.php:917-921`: `transicion` con `de`/`a`; `:482-486` `apoyo_sumado`; `:557-561` `apoyo_liberado`). El panel **no la muestra en la ficha**: sólo la consola la arma (`app/Support/Consola/ArmadorDeFicha.php:163-190`, `historial()`), y la traduce a palabras con `tituloDelHito()` (`:197`, privado).
- **Procedimientos:** pestaña «Procedimientos del móvil en esta ronda» (`app/Filament/Resources/Incidentes/RelationManagers/ProcedimientosDelMovilRelationManager.php`), con `view_any_procedimiento` (`:37-40`). Cuenta la evidencia y enlaza la ficha del procedimiento; **no muestra ni fotos ni audio** (`:23-24`: «verla y oírla es en la ficha del procedimiento»). Qué procedimientos son «de la ficha» lo decide `Procedimiento::scopeDeLaFichaDe()` (`app/Models/Procedimiento.php:422`): los ligados por `incidente_id` y, si el incidente nació de un pánico de patrulla, los de la ronda en que se pidió (`Incidente::rondaDeOrigen()`, `app/Models/Incidente.php:564`).
- **Fotos del procedimiento:** sólo en la ficha del procedimiento, como botón «Ver foto» en una modal (`app/Filament/Resources/Procedimientos/Schemas/ProcedimientoInfolist.php:144-163`, `app/Filament/Acciones/AccionVerFoto.php`).
- **Fotos adjuntas (vecino / otro canal):** pestaña «Fotos adjuntas» del incidente (`FotosAdjuntasRelationManager.php`), también con «Ver foto».
- **Foto de cierre:** botón de cabecera «Ver foto de cierre», sólo en la página de edición (`EditIncidente.php:161-169`); en `ViewIncidente` no está.
- **Audio y transcripción:** widget `app/Filament/Widgets/CronologiaDeAudio.php`. En la ficha del incidente lista sólo los tramos con `incidente_id` (`:132-137`); el audio de un procedimiento se ve en la ficha del procedimiento (`ViewProcedimiento.php:52-57`). La vista (`resources/views/filament/widgets/cronologia-de-audio.blade.php`) ya usa `<ol>` (`:43`), `<audio controls preload="none">` (`:68`) y la transcripción en `<blockquote>` (`:79`) con la marca `Transcripcion::MARCA`.
- **Recorrido:** «Reproducir en la consola» (`EditIncidente.php:121-131`), sólo incidentes cerrados y con `reproducir_incidente_cerrado`. El mapa del panel elige el turno con una propiedad Livewire que **no viaja en la URL** (`app/Filament/Pages/MapaOperativo.php:113`, `public ?int $turnoDelRecorrido = null;`): hoy no existe un enlace directo «recorrido del turno N».

### B. Las reglas de acceso que ya existen y que este plan NO cambia

- **Fotos:** siempre por `route('fotos.ver')` (`routes/web.php:222-225`, `auth` + `mfa`). `FotoPrivadaController` exige `view_any_incidente` y poder ver EL RECURSO de la foto: la de un procedimiento, con `view` del procedimiento **o** pudiendo abrir el incidente del que cuelga (`app/Http/Controllers/FotoPrivadaController.php:152-162`); la adjunta y la de cierre, pudiendo abrir el incidente (`:138-145`, `:169-176`). **Cada foto servida deja una fila «vio una foto de terreno»** en `activity('fotos')` (`:103-106`).
- **Decisión vigente sobre miniaturas:** `FotosAdjuntasRelationManager.php:22-24` — «Sin miniaturas en la tabla a propósito: cada imagen servida queda en la bitácora de `fotos.ver` […] y abrir la ficha no es mirar cada foto». Y el panel no tiene ruta de miniaturas: la que existe es del APK (`FotoPrivadaController.php:72-77`).
- **Audio:** `route('audios.ver')` (`routes/web.php:241-244`). Quién ve QUE HAY audio: `widget_cronologia_de_audio`. Quién oye y lee: `AudioDeTerrenoPolicy::view` (`app/Policies/AudioDeTerrenoPolicy.php:26-42`): `escuchar_audio_de_terreno` y, si el audio cuelga sólo de un procedimiento, además `view_procedimiento` (`:61-68`); o haberlo grabado; o haber ido en la dotación. El widget **replica esa regla sin consultas** dentro de dos métodos suyos (`CronologiaDeAudio.php:139-160` y `:186-198`): hoy no se puede reutilizar desde otra clase sin copiarla.
- **Bitácora:** entre los roles, sólo jefatura tiene `view_any_activity` (`database/seeders/RolesSeeder.php`, `$auditar`); la consola nunca muestra quién hizo cada movimiento (`ArmadorDeFicha.php:194-195`).
- **Roles del panel:** operador, supervisor y jefatura tienen `view_any_incidente`, `view_incidente`, `view_any_procedimiento`, `view_procedimiento`, `view_turno` y `widget_cronologia_de_audio` (`RolesSeeder.php:70-91`). `escuchar_audio_de_terreno` y `reproducir_incidente_cerrado`: supervisor y jefatura.

### C. Vincular un procedimiento suelto: la relación existe, la acción no

- `procedimientos.incidente_id` existe y es anulable (`app/Models/Procedimiento.php:63`, relación `incidente()` en `:371`). **El modelo de datos ya tiene la relación.**
- El formulario la deja fija al editar a propósito (`app/Filament/Resources/Procedimientos/Schemas/ProcedimientoForm.php:50-52`: «Al editar queda fijo: reasignarlo movería la actuación a otro aviso») y, al crear, sólo ofrece incidentes del turno de la ronda (`:53-67`).
- `ProcedimientoPolicy::update` niega sobre un procedimiento cerrado (`app/Policies/ProcedimientoPolicy.php:33-37`): un procedimiento ya cerrado en terreno —el caso real— no se puede ligar a nada desde el panel.
- La ficha del procedimiento (`ViewProcedimiento.php`) ya muestra su evidencia completa (fotos y el widget de audio con transcripción) pero **no dice a qué incidente pertenece** ni tiene acciones de cabecera.
- Ligarlo cambia quién ve sus fotos: por `FotoPrivadaController.php:152-162`, quien puede abrir el incidente pasa a ver las fotos del procedimiento. Hoy todos los roles del panel ya tienen `view_procedimiento`, así que en la práctica no amplía nada; queda anotado como decisión del dueño.

### D. La API real de Filament (verificada en `vendor/`, Filament `v5.11.3`, Livewire `v4.4.8`)

- `Filament\Infolists\Components\ViewEntry` existe (`vendor/filament/infolists/src/Components/ViewEntry.php:5`) y `RepeatableEntry` también, pero **`RepeatableEntry` pinta un `<ul>`** (`vendor/filament/infolists/src/Components/RepeatableEntry.php:253`): no sirve para una línea de tiempo, que tiene que ser una lista ORDENADA con `<time>`, `<audio>` y `<blockquote>`. Además la ficha del incidente no tiene infolist (es el formulario deshabilitado) y el formulario de `EditIncidente` se vuelve a pintar en cada interacción: una sección dentro de él repetiría las consultas del caso en cada tecla.
- Por eso la sección es un **widget Livewire con vista Blade propia**, igual que `CronologiaDeAudio`: `Filament\Widgets\Widget` (`vendor/filament/widgets/src/Widget.php`), `canView()` estático (`:36`), la página le pasa el registro por `getWidgetData()` (`vendor/filament/filament/src/Resources/Pages/Concerns/InteractsWithRecord.php:133-138`) y filtra por `canView()` (`vendor/filament/filament/src/Pages/Page.php:629`).
- Un widget declarado en `Resource::getWidgets()` (`vendor/filament/filament/src/Resources/Resource.php:133`) se registra como componente Livewire (`vendor/filament/filament/src/Panel/Concerns/HasComponents.php:649-651`) pero **no entra en `Panel::getWidgets()`** (`:490-496`), que es de donde Shield saca sus permisos (`vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityDiscovery.php:40`) y lo que revisan `ArquitecturaDelPanelTest.php:73` y `ConvencionPermisosPanelTest.php:41`. Los widgets de `app/Filament/Widgets` sí se autodescubren (`app/Providers/Filament/AdminPanelProvider.php:437`) y caen en el escritorio.
- Acciones de cabecera: `Action::make()->visible()->authorize()->schema()->action()` (`vendor/filament/actions/src/Concerns/CanBeAuthorized.php:34`; mismo patrón que `EditIncidente.php:184-199`). `ViewRecord` no trae acciones por defecto (`vendor/filament/filament/src/Pages/Concerns/InteractsWithHeaderActions.php:58`). `TextEntry` admite `->url()` (`vendor/filament/infolists/src/Components/Entry.php:28`, `CanOpenUrl`).
- Pruebas: `callAction`, `assertActionVisible`, `assertActionHidden`, `assertHasNoActionErrors` (`vendor/filament/actions/src/Testing/TestsActions.php:84`, `:223`, `:237`, `:630`); `assertSeeHtml`, `assertSeeHtmlInOrder`, `assertDontSeeHtml` (`vendor/livewire/livewire/src/Features/SupportTesting/MakesAssertions.php:74`, `:89`, `:102`). **`assertSeeInOrder` no existe** en Livewire 4.

### E. Decisiones de este plan

1. **Un armador, una superficie por ahora.** Clase nueva `App\Support\Caso\ArmadorDeCronologia` (el nombre del diseño) con `delIncidente()`. Devuelve arreglos, no Data classes: esta etapa es sólo del panel y una Data class nueva obligaría a regenerar los tipos TS de la consola. `delTurno()` y la Data class llegan con la etapa de la consola.
2. **Nada nuevo se expone.** Entrar exige lo que exige la ficha (poder abrir el incidente). Cada clase de evento se filtra **en el servidor** con el permiso que hoy la protege: bitácora → sólo el texto del movimiento, y el nombre de quien lo hizo únicamente con `view_any_activity`; procedimientos → `view_any_procedimiento`; enlace a la ficha del procedimiento → `view` del procedimiento; fotos de un procedimiento → la regla de `FotoPrivadaController` (ver el procedimiento, o que esté ligado a ESTE incidente); audio → `widget_cronologia_de_audio` para saber que existe y la regla de `AudioDeTerrenoPolicy::view` para oír y leer. Lo que no se puede ver no viaja al navegador.
3. **La regla de escucha se extrae, no se copia** (el «único refactor obligatorio» del diseño): `App\Support\Audio\TramosDeAudio`, que usan el widget de audio y el armador.
4. **Las miniaturas se muestran a pedido, no al abrir la ficha.** Motivo: la decisión vigente de B («abrir la ficha no es mirar cada foto») y que cada miniatura es la foto completa servida por `fotos.ver`, con su fila de bitácora. Al abrir, cada foto es un enlace de texto a la ruta privada; el botón «Mostrar las miniaturas» las dibuja (`<img loading="lazy">` con `alt` genérico) y avisa que quedan registradas. **Es una decisión para el dueño** (ver el resumen): si las quiere siempre a la vista, es cambiar un valor por defecto.
5. **El widget no usa Shield.** Vive en `app/Filament/Resources/Incidentes/Widgets/` y se declara en `IncidenteResource::getWidgets()`: no aparece en el escritorio, no genera un permiso nuevo que haya que sembrar en producción y no toca `RolesSeeder`. Su `canView()` propio pide `view_any_incidente`.
6. **El recorrido:** la sección enlaza lo que existe — la ficha del turno que lo atendió (con `view` del turno) y la reproducción en la consola (con las mismas tres condiciones de `EditIncidente.php:121-131`). El enlace directo al recorrido de un turno en el mapa no existe (A) y queda fuera.
7. **Vincular:** acción «Vincular a un incidente» en la ficha del procedimiento, sólo si `incidente_id` es nulo. Permiso: `update_procedimiento` (no la policy `update`, que niega sobre uno cerrado y ése es justo el caso) **y** `update` (policy) sobre el incidente elegido. Sólo ofrece incidentes del turno de la ronda del procedimiento —titular, de apoyo o pánico pedido por ese turno—, la misma regla del formulario más el pánico. El id elegido se vuelve a comprobar en el servidor contra esa lista, la fila se bloquea y queda en `activity('procedimientos')`. No desvincula ni reasigna. No toca las filas de audio.
8. **Sin datos personales nuevos:** la línea de tiempo no muestra el relato del procedimiento, la descripción de las fotos, la nota de cierre, el motivo de cancelación ni nada del denunciante. El `alt` de cada foto es genérico («Foto 2 del procedimiento P2026-000012»).

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama nueva. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- El worktree necesita su `vendor/` y su `node_modules/` (los mismos `composer.lock` y `package-lock.json` de `<<BASE>>`).
- Tests PHP: SIEMPRE `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>` (MariaDB y Redis efímeros), nunca `php artisan test` directo. Estilo: `./vendor/bin/pint --test <rutas>`. Análisis: `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`.
- Cada verificación se registra con `bash "$S/verificar.sh" vista-unica-del-caso <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código de la tarea.
- Los tests de este plan se copian TAL CUAL. **No se ensayaron**: este plan se escribió leyendo el código, sin levantar contenedores ni correr suites. Si un test falla por un detalle del test que contradice el código real de `<<BASE>>` (una firma, un nombre de ruta, una fábrica), se escribe `.superpowers/minimax/vista-unica-del-caso/bloqueo.md` con el error literal; no se edita el test para que pase ni se le quita una afirmación.
- Si `pint --test` marca un archivo de la tarea, se corrige con `./vendor/bin/pint <ese archivo>` antes del commit de esa tarea.
- **Este plan no toca ninguna Data class** (`app/Data/**`) ni `resources/js/**`: no se corre `npm run types:generate`.
- No se lee ni se modifica `.env`. No se toca nada bajo `vendor/` ni `node_modules/`, ni el arnés (la skill, `verificar.sh`, `seg-test.sh`). No se usa `git fetch`, `rebase`, `reset` ni `stash`. Nunca `->skip()` ni `->todo()`.
- Commits: uno por tarea, mensaje en español en Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado.
- Si algo del plan resulta imposible, se escribe `bloqueo.md` con el error literal y se detiene esa tarea.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: es una lectura de sólo consulta que junta cinco fuentes que ya existen (bitácora, procedimientos, fotos, audio, cierre) en una lista ordenada por hora. Una clase con un método por fuente (`ArmadorDeCronologia`), una clase de dos funciones puras para la regla de escucha (`TramosDeAudio`), un widget que sólo pinta y una acción de Filament con su transacción. Un Composite o un Strategy por «clase de evento» serían seis clases para seis `foreach`; un Builder con estado no aporta nada a una lista que se arma una vez por petición. Si la etapa de la consola pide una segunda entrada (`delTurno()`), se agrega un método a la misma clase.

## Tarea 1: la regla de quién escucha un tramo, en un solo lugar

**Archivos:**

- Nuevo: `app/Support/Audio/TramosDeAudio.php`
- Nuevo: `tests/Feature/TramosDeAudioTest.php`
- Modificar: `app/Filament/Widgets/CronologiaDeAudio.php` (tres reemplazos y un import; no cambia lo que muestra)

**Contrato:**

- `TramosDeAudio::turnosDondeIba(Collection $audios, mixed $usuario): array<int, bool>` — por cada `turno_id` de los tramos, si quien mira iba en la dotación. Exige que los tramos traigan `turno.ocupantes` cargado; **no consulta la base**.
- `TramosDeAudio::puedeEscuchar(AudioDeTerreno $tramo, mixed $usuario, bool $tienePermiso, array $turnosDondeIba): bool` — sin usuario, `false`; con `$tienePermiso`, `true`; si grabó el tramo, `true`; si iba en la dotación de ese turno, `true`. Es `AudioDeTerrenoPolicy::view` sin consultas.
- `TramosDeAudio::duracion(?int $ms): string` — «duración desconocida», «45 s» o «1 min 1 s».

**Paso 1 — el test, completo (crear `tests/Feature/TramosDeAudioTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Models\AudioDeTerreno;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Audio\TramosDeAudio;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

/*
 * La regla de quién oye un tramo (la de `AudioDeTerrenoPolicy::view`, sin una
 * consulta por tramo) vivía dentro del widget `CronologiaDeAudio`. La línea de
 * tiempo del caso necesita la misma regla: se saca a una clase para que haya
 * UNA sola, no dos copias que un día dejen de coincidir.
 */
beforeEach(function () {
    $this->dotacion = User::factory()->create();
    $this->grabador = User::factory()->create();
    $this->ajeno = User::factory()->create();

    $this->turno = Turno::abrir([[$this->dotacion, RolOcupante::Conductor]], Vehiculo::factory()->create(), User::factory()->create());

    foreach (range(1, 10) as $orden) {
        AudioDeTerreno::factory()->create([
            'turno_id' => $this->turno->id,
            'grabado_por_user_id' => $this->grabador->id,
            'grabacion_id' => '01J8Q2Z3K4M5N6P7R8S9T0V1C1',
            'orden' => $orden,
        ]);
    }

    $this->tramos = AudioDeTerreno::query()->with('turno.ocupantes')->orderBy('orden')->get();
    $this->tramo = $this->tramos->first();
});

it('sin usuario nadie escucha, ni con el permiso marcado', function () {
    expect(TramosDeAudio::turnosDondeIba($this->tramos, null))->toBe([])
        ->and(TramosDeAudio::puedeEscuchar($this->tramo, null, true, []))->toBeFalse();
});

it('con el permiso escucha aunque no haya grabado ni haya ido en la dotación', function () {
    $turnos = TramosDeAudio::turnosDondeIba($this->tramos, $this->ajeno);

    expect($turnos)->toBe([$this->turno->id => false])
        ->and(TramosDeAudio::puedeEscuchar($this->tramo, $this->ajeno, true, $turnos))->toBeTrue();
});

it('quien grabó el tramo lo escucha sin el permiso', function () {
    $turnos = TramosDeAudio::turnosDondeIba($this->tramos, $this->grabador);

    expect(TramosDeAudio::puedeEscuchar($this->tramo, $this->grabador, false, $turnos))->toBeTrue();
});

it('quien iba en la dotación de ese turno lo escucha sin el permiso', function () {
    $turnos = TramosDeAudio::turnosDondeIba($this->tramos, $this->dotacion);

    expect($turnos)->toBe([$this->turno->id => true])
        ->and(TramosDeAudio::puedeEscuchar($this->tramo, $this->dotacion, false, $turnos))->toBeTrue();
});

it('un tercero sin el permiso no lo escucha', function () {
    $turnos = TramosDeAudio::turnosDondeIba($this->tramos, $this->ajeno);

    expect(TramosDeAudio::puedeEscuchar($this->tramo, $this->ajeno, false, $turnos))->toBeFalse();
});

it('decidir diez tramos no consulta la base', function () {
    DB::flushQueryLog();
    DB::enableQueryLog();

    $turnos = TramosDeAudio::turnosDondeIba($this->tramos, $this->dotacion);

    foreach ($this->tramos as $tramo) {
        TramosDeAudio::puedeEscuchar($tramo, $this->dotacion, false, $turnos);
    }

    $consultas = count(DB::getQueryLog());
    DB::disableQueryLog();

    expect($consultas)->toBe(0);
});

it('la duración se dice en palabras', function () {
    expect(TramosDeAudio::duracion(null))->toBe('duración desconocida')
        ->and(TramosDeAudio::duracion(45_900))->toBe('45 s')
        ->and(TramosDeAudio::duracion(61_000))->toBe('1 min 1 s');
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" vista-unica-del-caso 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TramosDeAudioTest.php'
```

**Paso 3 — `app/Support/Audio/TramosDeAudio.php` (crear, completo):**

```php
<?php

declare(strict_types=1);

namespace App\Support\Audio;

use App\Models\AudioDeTerreno;
use App\Models\TurnoOcupante;
use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Support\Collection;

/**
 * Quién escucha un tramo de audio de terreno, decidido sin consultar la base.
 *
 * Es la regla de `AudioDeTerrenoPolicy::view` para una LISTA de tramos: la
 * policy pregunta la dotación del turno con una consulta por tramo, y una
 * pantalla con diez tramos pagaría diez. Acá la dotación se lee de
 * `turno.ocupantes`, que quien llama trae cargado.
 *
 * La usan la cronología de audio (`CronologiaDeAudio`) y la línea de tiempo
 * del caso (`App\Support\Caso\ArmadorDeCronologia`): una sola regla, no dos
 * copias. La policy sigue siendo la que protege la ruta `audios.ver`; la
 * cubren `PoliciesCubrenTodoTest` y `PermisosDeAudioTest`.
 */
final class TramosDeAudio
{
    /**
     * Por cada turno de los tramos, si quien mira iba en su dotación.
     *
     * @param  Collection<int, AudioDeTerreno>  $audios  con `turno.ocupantes` cargado
     * @return array<int, bool> turno_id => iba en la dotación
     */
    public static function turnosDondeIba(Collection $audios, mixed $usuario): array
    {
        if (! $usuario instanceof Authenticatable) {
            return [];
        }

        $usuarioId = (int) $usuario->getAuthIdentifier();
        $turnos = [];

        foreach ($audios as $audio) {
            if (array_key_exists($audio->turno_id, $turnos)) {
                continue;
            }

            $turnos[$audio->turno_id] = $audio->turno?->ocupantes->contains(
                fn (TurnoOcupante $ocupante): bool => $ocupante->user_id === $usuarioId,
            ) ?? false;
        }

        return $turnos;
    }

    /**
     * ¿Quien mira puede oír este tramo y leer su transcripción?
     *
     * `$tienePermiso` lo resuelve quien llama, una vez: es
     * `escuchar_audio_de_terreno` más la condición del expediente
     * (`AudioDeTerrenoPolicy::alcanzaElExpediente`). Las otras dos ramas —quien
     * grabó y quien iba en la dotación— no dependen de ningún permiso.
     *
     * @param  array<int, bool>  $turnosDondeIba  lo que devuelve `turnosDondeIba()`
     */
    public static function puedeEscuchar(AudioDeTerreno $tramo, mixed $usuario, bool $tienePermiso, array $turnosDondeIba): bool
    {
        if (! $usuario instanceof Authenticatable) {
            return false;
        }

        if ($tienePermiso) {
            return true;
        }

        if ($tramo->grabado_por_user_id !== null && $tramo->grabado_por_user_id === (int) $usuario->getAuthIdentifier()) {
            return true;
        }

        return $turnosDondeIba[$tramo->turno_id] ?? false;
    }

    public static function duracion(?int $ms): string
    {
        if ($ms === null) {
            return 'duración desconocida';
        }

        $segundos = intdiv($ms, 1000);

        return $segundos >= 60
            ? sprintf('%d min %d s', intdiv($segundos, 60), $segundos % 60)
            : sprintf('%d s', $segundos);
    }
}
```

**Paso 4 — `app/Filament/Widgets/CronologiaDeAudio.php` (un import y tres reemplazos; nada más):**

4.1. Agregar este import en una línea nueva, inmediatamente DESPUÉS de la línea `use App\Models\Transcripcion;`:

```php
use App\Support\Audio\TramosDeAudio;
```

4.2. En `grabaciones()`, reemplazar este bloque:

```php
        $turnoIdsDelUsuario = [];
        if ($usuario !== null) {
            $turnoIdsDelUsuario = $audios
                ->pluck('turno_id')
                ->unique()
                ->filter()
                ->mapWithKeys(function (int $turnoId) use ($audios, $usuario): array {
                    $tieneAcceso = $audios
                        ->where('turno_id', $turnoId)
                        ->first()
                        ?->turno
                        ?->ocupantes
                        ->contains(fn ($ocupante) => $ocupante->user_id === (int) $usuario->getAuthIdentifier()) ?? false;

                    return [$turnoId => $tieneAcceso];
                })
                ->all();
        }
```

por esta línea:

```php
        $turnoIdsDelUsuario = TramosDeAudio::turnosDondeIba($audios, $usuario);
```

4.3. En `tramo()`, reemplazar este bloque:

```php
        // Replica AudioDeTerrenoPolicy::view sin query (ver grabaciones()).
        $puedeEscuchar = false;
        if ($usuario !== null) {
            if ($tienePermiso) {
                $puedeEscuchar = true;
            } elseif ($tramo->grabado_por_user_id !== null && $tramo->grabado_por_user_id === (int) $usuario->getAuthIdentifier()) {
                $puedeEscuchar = true;
            } elseif ($tramo->turno_id !== null) {
                $puedeEscuchar = $turnoIdsDelUsuario[$tramo->turno_id] ?? false;
            }
        }
```

por estas dos líneas:

```php
        // `AudioDeTerrenoPolicy::view` sin consultas: la regla vive en `TramosDeAudio`.
        $puedeEscuchar = TramosDeAudio::puedeEscuchar($tramo, $usuario, $tienePermiso, $turnoIdsDelUsuario);
```

4.4. Reemplazar el método `duracion()` entero:

```php
    private function duracion(?int $ms): string
    {
        if ($ms === null) {
            return 'duración desconocida';
        }

        $segundos = intdiv($ms, 1000);

        return $segundos >= 60
            ? sprintf('%d min %d s', intdiv($segundos, 60), $segundos % 60)
            : sprintf('%d s', $segundos);
    }
```

por:

```php
    private function duracion(?int $ms): string
    {
        return TramosDeAudio::duracion($ms);
    }
```

No se cambia ninguna otra línea del widget ni su vista.

**Paso 5 — verde y vecinos:**

```bash
bash "$S/verificar.sh" vista-unica-del-caso 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TramosDeAudioTest.php tests/Feature/CronologiaDeAudioTest.php tests/Feature/PermisosDeAudioTest.php tests/Feature/AudioEnLaFichaDelProcedimientoTest.php tests/Feature/DescargaYRetencionDeAudioTest.php'
bash "$S/verificar.sh" vista-unica-del-caso 1 './vendor/bin/pint --test app/Support/Audio/TramosDeAudio.php app/Filament/Widgets/CronologiaDeAudio.php tests/Feature/TramosDeAudioTest.php'
bash "$S/verificar.sh" vista-unica-del-caso 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

**Paso 6 — commit:**

```bash
git add -- app/Support/Audio/TramosDeAudio.php tests/Feature/TramosDeAudioTest.php
git commit --only -m "refactor(audio): la regla de quién escucha un tramo vive en un solo lugar" -- app/Support/Audio/TramosDeAudio.php tests/Feature/TramosDeAudioTest.php app/Filament/Widgets/CronologiaDeAudio.php
```

**Aceptación:**

- `TramosDeAudio` decide diez tramos sin una sola consulta y da lo mismo que `AudioDeTerrenoPolicy::view`.
- `CronologiaDeAudio` la usa y sus tests existentes siguen verdes sin tocarlos.

## Tarea 2: el armador de la cronología del caso

**Archivos:**

- Nuevo: `app/Support/Caso/ArmadorDeCronologia.php`
- Nuevo: `tests/Feature/CronologiaDelCasoTest.php`
- Modificar: `app/Support/Consola/ArmadorDeFicha.php` (una palabra: `tituloDelHito` pasa de `private` a `public`)

**Contrato:**

- `ArmadorDeCronologia::delIncidente(Incidente $incidente, ?User $usuario): array` con las claves:
  - `eventos`: lista ordenada por hora. Cada evento: `clase` (`apertura`, `estado`, `procedimiento`, `foto`, `audio`, `cierre`), `orden`, `ts`, `iso` (ISO 8601 o `null`), `cuando` (`d-m-Y H:i` o «Sin hora»), `titulo`, `detalle`, `autor`, `procedimiento_id`, `procedimiento_folio`, `puede_abrir_procedimiento`, `foto` (`null` o `['url', 'alt']`), `audio` (`null` o `['purgado', 'puede_escuchar', 'url', 'estado_label', 'texto', 'modelo']`).
  - `fotos`: cuántos eventos traen foto.
  - `turno_id`: el turno que lo atiende, sólo si quien mira puede ver ese turno; si no, `null`.
  - `puede_reproducir`: `reproducir_incidente_cerrado`, incidente cerrado y no borrado.
- Sin usuario, o sin poder abrir el incidente (`view` o `update`): todo vacío.
- Con dos eventos en el mismo segundo manda el orden de las clases (apertura, estado, procedimiento, foto, audio, cierre).
- La transición de la bitácora que lleva al estado final de un incidente cerrado no se repite: la cuenta el evento `cierre`.
- Un número de consultas que no depende de cuánta evidencia haya.

**Paso 1 — el test, completo (crear `tests/Feature/CronologiaDelCasoTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\Desenlace;
use App\Enums\EstadoIncidente;
use App\Enums\OrigenIncidente;
use App\Enums\RolOcupante;
use App\Models\AudioDeTerreno;
use App\Models\Incidente;
use App\Models\Procedimiento;
use App\Models\ProcedimientoFoto;
use App\Models\TipoProcedimiento;
use App\Models\Transcripcion;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Caso\ArmadorDeCronologia;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

/*
 * Prueba en terreno del 17-nov-2026: el mismo hecho estaba repartido entre la
 * ficha del incidente, la del procedimiento, dos pestañas de fotos, el widget
 * de audio y el turno. El armador junta todo en una lista por hora, y cada
 * clase de evento sale sólo para quien hoy ya puede verla en su pantalla.
 *
 * El caso de estas pruebas, minuto a minuto:
 *   14:00 entra el aviso · 14:02 se asigna · 14:05 la patrulla abre un
 *   procedimiento · 14:07 toma una foto · 14:09 graba un audio (transcrito) ·
 *   14:20 se cierra, con foto de cierre.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->travelTo(Carbon::parse('2026-11-17 14:00:00'));

    $this->operador = User::factory()->create(['name' => 'Operadora Díaz']);
    $this->operador->assignRole(Roles::OPERADOR);
    $this->supervisor = User::factory()->create(['name' => 'Supervisor Rojas']);
    $this->supervisor->assignRole(Roles::SUPERVISOR);
    $this->jefatura = User::factory()->create(['name' => 'Jefa Morales']);
    $this->jefatura->assignRole(Roles::JEFATURA);
    $this->patrullero = User::factory()->create(['name' => 'Patrullero Soto']);

    $this->turno = Turno::abrir([[$this->patrullero, RolOcupante::Conductor]], Vehiculo::factory()->create(), $this->operador);
    $this->ronda = $this->turno->iniciarRonda();
    $this->tipo = TipoProcedimiento::factory()->create();

    $this->incidente = Incidente::factory()->create([
        'origen' => OrigenIncidente::Llamada,
        'registrado_por_user_id' => $this->operador->id,
        'turno_id' => $this->turno->id,
    ]);

    $this->travelTo(Carbon::parse('2026-11-17 14:02:00'));
    activity('despacho')->performedOn($this->incidente)->causedBy($this->operador)
        ->withProperties(['de' => 'pendiente', 'a' => 'asignado'])->log('transicion');

    $this->travelTo(Carbon::parse('2026-11-17 14:05:00'));
    $this->procedimiento = Procedimiento::abrir($this->ronda, $this->tipo, $this->patrullero, $this->incidente);

    $this->travelTo(Carbon::parse('2026-11-17 14:07:00'));
    ProcedimientoFoto::factory()->create([
        'procedimiento_id' => $this->procedimiento->id,
        'ruta' => 'procedimientos/caso-1.jpg',
        'capturado_en' => now(),
        'descripcion' => 'Juan Pérez en la puerta de su casa',
    ]);

    $this->travelTo(Carbon::parse('2026-11-17 14:09:00'));
    $this->tramo = AudioDeTerreno::factory()->create([
        'incidente_id' => null,
        'procedimiento_id' => $this->procedimiento->id,
        'turno_id' => $this->turno->id,
        'grabado_por_user_id' => $this->patrullero->id,
        'ruta' => 'audios/caso-1.ogg',
        'capturado_en' => now(),
        'recibido_en' => now(),
        'duracion_ms' => 61_000,
    ]);
    Transcripcion::factory()->lista('Se conversa con la vecina, sin novedad.')->create(['audio_de_terreno_id' => $this->tramo->id]);

    $this->travelTo(Carbon::parse('2026-11-17 14:20:00'));
    activity('despacho')->performedOn($this->incidente)->causedBy($this->operador)
        ->withProperties(['de' => 'asignado', 'a' => 'resuelto'])->log('transicion');
    $this->incidente->forceFill([
        'estado' => EstadoIncidente::Resuelto,
        'resuelto_en' => now(),
        'desenlace' => Desenlace::Resuelto,
        'foto_cierre_path' => 'incidentes/cierre-1.jpg',
    ])->saveQuietly();

    /** El caso de un incidente para quien mira, recién leído de la base. */
    $this->caso = fn (Incidente $incidente, ?User $usuario): array => app(ArmadorDeCronologia::class)
        ->delIncidente(Incidente::query()->findOrFail($incidente->id), $usuario);

    /** El primer evento de una clase. */
    $this->primero = fn (array $caso, string $clase): array => collect($caso['eventos'])->firstWhere('clase', $clase);
});

it('arma el caso en orden: creación, asignación, procedimiento, foto, audio con transcripción y cierre', function () {
    $caso = ($this->caso)($this->incidente, $this->supervisor);

    expect(array_column($caso['eventos'], 'clase'))
        ->toBe(['apertura', 'estado', 'procedimiento', 'foto', 'audio', 'cierre'])
        ->and(array_column($caso['eventos'], 'titulo'))->toBe([
            'Se creó el caso',
            'Pasó de Pendiente a Asignado',
            "Procedimiento {$this->procedimiento->folio}",
            "Foto del procedimiento {$this->procedimiento->folio}",
            'Audio de terreno · tramo 1',
            'Se cerró el caso',
        ])
        ->and(array_column($caso['eventos'], 'cuando'))->toBe([
            '17-11-2026 14:00', '17-11-2026 14:02', '17-11-2026 14:05', '17-11-2026 14:07', '17-11-2026 14:09', '17-11-2026 14:20',
        ]);
});

it('la creación dice el origen y quién registró', function () {
    $apertura = ($this->primero)(($this->caso)($this->incidente, $this->supervisor), 'apertura');

    expect($apertura['detalle'])->toBe('Origen: Llamada telefónica')
        ->and($apertura['autor'])->toBe('Operadora Díaz')
        ->and($apertura['iso'])->toStartWith('2026-11-17T14:00:00');
});

it('la foto va por la ruta privada y su alt es genérico, sin la descripción del patrullero', function () {
    $caso = ($this->caso)($this->incidente, $this->supervisor);
    $foto = ($this->primero)($caso, 'foto');

    expect($foto['foto']['url'])->toBe(route('fotos.ver', ['ruta' => 'procedimientos/caso-1.jpg']))
        ->and($foto['foto']['alt'])->toBe("Foto 1 del procedimiento {$this->procedimiento->folio}")
        ->and(json_encode($caso, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES))->not->toContain('Juan Pérez')
        ->and($caso['fotos'])->toBe(2);
});

it('el supervisor recibe el audio por la ruta privada con su transcripción; el operador sólo que existe', function () {
    $paraElSupervisor = ($this->primero)(($this->caso)($this->incidente, $this->supervisor), 'audio');

    expect($paraElSupervisor['audio']['puede_escuchar'])->toBeTrue()
        ->and($paraElSupervisor['audio']['url'])->toBe(route('audios.ver', ['ruta' => 'audios/caso-1.ogg']))
        ->and($paraElSupervisor['audio']['texto'])->toBe('Se conversa con la vecina, sin novedad.')
        ->and($paraElSupervisor['detalle'])->toBe('1 min 1 s')
        ->and($paraElSupervisor['autor'])->toBe('Patrullero Soto');

    $casoDelOperador = ($this->caso)($this->incidente, $this->operador);
    $paraElOperador = ($this->primero)($casoDelOperador, 'audio');

    expect($paraElOperador['audio']['puede_escuchar'])->toBeFalse()
        ->and($paraElOperador['audio']['url'])->toBeNull()
        ->and($paraElOperador['audio']['texto'])->toBeNull()
        ->and(json_encode($casoDelOperador, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES))->not->toContain('audios/caso-1.ogg')
        ->and(json_encode($casoDelOperador, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES))->not->toContain('Se conversa con la vecina');
});

it('el cierre trae el desenlace y la foto de cierre, y la transición final no se repite', function () {
    $caso = ($this->caso)($this->incidente, $this->supervisor);
    $cierre = ($this->primero)($caso, 'cierre');

    expect($cierre['detalle'])->toBe('Resuelto en el lugar')
        ->and($cierre['foto']['url'])->toBe(route('fotos.ver', ['ruta' => 'incidentes/cierre-1.jpg']))
        ->and($cierre['foto']['alt'])->toBe("Foto de cierre del incidente {$this->incidente->folio}")
        ->and(collect($caso['eventos'])->where('clase', 'estado'))->toHaveCount(1);
});

it('quién movió el estado sólo viaja a quien puede ver la bitácora', function () {
    expect(($this->primero)(($this->caso)($this->incidente, $this->supervisor), 'estado')['autor'])->toBeNull()
        ->and(($this->primero)(($this->caso)($this->incidente, $this->jefatura), 'estado')['autor'])->toBe('Operadora Díaz');
});

it('quien no puede abrir el incidente no recibe nada, y sin usuario tampoco', function () {
    $sinPermisos = User::factory()->create();

    expect(($this->caso)($this->incidente, $sinPermisos))
        ->toBe(['eventos' => [], 'fotos' => 0, 'turno_id' => null, 'puede_reproducir' => false])
        ->and(($this->caso)($this->incidente, null)['eventos'])->toBe([]);
});

it('sin view_any_procedimiento no viajan el procedimiento, sus fotos ni su audio', function () {
    $limitado = User::factory()->create();
    $limitado->givePermissionTo(['view_any_incidente', 'view_incidente', 'widget_cronologia_de_audio']);

    $caso = ($this->caso)($this->incidente, $limitado);
    $crudo = json_encode($caso, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES);

    expect(array_column($caso['eventos'], 'clase'))->toBe(['apertura', 'estado', 'cierre'])
        ->and($crudo)->not->toContain('procedimientos/caso-1.jpg')
        ->and($crudo)->not->toContain('audios/caso-1.ogg')
        ->and($crudo)->not->toContain($this->procedimiento->folio)
        ->and($caso['turno_id'])->toBeNull();
});

it('la evidencia de otro incidente no se cuela', function () {
    $otro = Incidente::factory()->create();
    $deOtro = Procedimiento::abrir($this->ronda, $this->tipo, $this->patrullero, $otro);
    ProcedimientoFoto::factory()->create(['procedimiento_id' => $deOtro->id, 'ruta' => 'procedimientos/de-otro.jpg']);
    AudioDeTerreno::factory()->create([
        'incidente_id' => $otro->id,
        'turno_id' => $this->turno->id,
        'grabado_por_user_id' => $this->patrullero->id,
        'ruta' => 'audios/de-otro.ogg',
    ]);

    $crudo = json_encode(($this->caso)($this->incidente, $this->supervisor), JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES);

    expect($crudo)->not->toContain('procedimientos/de-otro.jpg')
        ->and($crudo)->not->toContain('audios/de-otro.ogg')
        ->and($crudo)->not->toContain($deOtro->folio);
});

it('la foto de un procedimiento que sólo comparte la ronda del pánico exige poder ver ese procedimiento', function () {
    // Un pánico pedido por el mismo turno, dentro de la misma ronda: su ficha
    // lista los procedimientos de esa ronda aunque no estén ligados a él.
    $panico = Incidente::factory()->create(['turno_origen_id' => $this->turno->id]);
    $suelto = Procedimiento::abrir($this->ronda, $this->tipo, $this->patrullero);
    ProcedimientoFoto::factory()->create(['procedimiento_id' => $suelto->id, 'ruta' => 'procedimientos/suelto.jpg']);

    $soloListado = User::factory()->create();
    $soloListado->givePermissionTo(['view_any_incidente', 'view_incidente', 'view_any_procedimiento']);

    $casoLimitado = ($this->caso)($panico, $soloListado);
    $delSuelto = collect($casoLimitado['eventos'])->firstWhere('procedimiento_id', $suelto->id);

    expect($delSuelto['clase'])->toBe('procedimiento')
        ->and($delSuelto['puede_abrir_procedimiento'])->toBeFalse()
        ->and(collect($casoLimitado['eventos'])->where('clase', 'foto'))->toHaveCount(0)
        ->and(json_encode($casoLimitado, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES))->not->toContain('procedimientos/suelto.jpg');

    $casoDelSupervisor = ($this->caso)($panico, $this->supervisor);

    expect(json_encode($casoDelSupervisor, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES))->toContain('suelto.jpg')
        ->and(collect($casoDelSupervisor['eventos'])->firstWhere('procedimiento_id', $suelto->id)['puede_abrir_procedimiento'])->toBeTrue();
});

it('dice si hay turno que ver y si se puede reproducir el recorrido', function () {
    $delSupervisor = ($this->caso)($this->incidente, $this->supervisor);
    $delOperador = ($this->caso)($this->incidente, $this->operador);

    expect($delSupervisor['turno_id'])->toBe($this->turno->id)
        ->and($delSupervisor['puede_reproducir'])->toBeTrue()
        ->and($delOperador['turno_id'])->toBe($this->turno->id)
        ->and($delOperador['puede_reproducir'])->toBeFalse();

    $abierto = Incidente::factory()->create();

    expect(($this->caso)($abierto, $this->supervisor)['puede_reproducir'])->toBeFalse()
        ->and(($this->caso)($abierto, $this->supervisor)['turno_id'])->toBeNull();
});

it('un caso con diez fotos y diez audios cuesta las mismas consultas que con una de cada una', function () {
    $consultas = function (): int {
        $incidente = Incidente::query()->findOrFail($this->incidente->id);

        DB::flushQueryLog();
        DB::enableQueryLog();

        app(ArmadorDeCronologia::class)->delIncidente($incidente, $this->supervisor);

        $cuantas = count(DB::getQueryLog());
        DB::disableQueryLog();

        return $cuantas;
    };

    // La primera pasada carga la caché de permisos: se descarta, para comparar
    // dos pasadas en las mismas condiciones.
    $consultas();

    $conUna = $consultas();

    foreach (range(1, 3) as $i) {
        $otro = Procedimiento::abrir($this->ronda, $this->tipo, $this->patrullero, $this->incidente);

        foreach (range(1, 3) as $orden) {
            ProcedimientoFoto::factory()->create(['procedimiento_id' => $otro->id, 'capturado_en' => now()]);

            $tramo = AudioDeTerreno::factory()->create([
                'procedimiento_id' => $otro->id,
                'turno_id' => $this->turno->id,
                'grabado_por_user_id' => $this->patrullero->id,
                'orden' => $orden,
            ]);
            Transcripcion::factory()->lista()->create(['audio_de_terreno_id' => $tramo->id]);
        }
    }

    $conDiez = $consultas();
    $caso = ($this->caso)($this->incidente, $this->supervisor);

    expect($conDiez)->toBe($conUna)
        ->and($conDiez)->toBeLessThanOrEqual(20)
        ->and(collect($caso['eventos'])->where('clase', 'foto'))->toHaveCount(10)
        ->and(collect($caso['eventos'])->where('clase', 'audio'))->toHaveCount(10)
        ->and(collect($caso['eventos'])->where('clase', 'procedimiento'))->toHaveCount(4);
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" vista-unica-del-caso 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CronologiaDelCasoTest.php'
```

**Paso 3 — `app/Support/Consola/ArmadorDeFicha.php` (una palabra):** reemplazar la línea

```php
    private function tituloDelHito(Activity $registro): string
```

por

```php
    public function tituloDelHito(Activity $registro): string
```

No se cambia nada más de ese archivo: ni el docblock del método ni `historial()`.

**Paso 4 — `app/Support/Caso/ArmadorDeCronologia.php` (crear, completo):**

```php
<?php

declare(strict_types=1);

namespace App\Support\Caso;

use App\Enums\EstadoDeTranscripcion;
use App\Enums\EstadoIncidente;
use App\Models\AudioDeTerreno;
use App\Models\Incidente;
use App\Models\Procedimiento;
use App\Models\User;
use App\Support\Audio\TramosDeAudio;
use App\Support\Consola\ArmadorDeFicha;
use App\Support\Permisos;
use Carbon\CarbonInterface;
use Illuminate\Database\Eloquent\Builder;
use Spatie\Activitylog\Models\Activity;

/**
 * Todo lo que quedó registrado de un caso, en una sola lista por hora (prueba
 * en terreno del 17-nov-2026: el mismo hecho estaba repartido entre la ficha
 * del incidente, la del procedimiento, dos pestañas de fotos, el widget de
 * audio y el turno).
 *
 * NO crea un almacén ni un permiso nuevo: junta lo que ya existe, y cada clase
 * de evento sale sólo para quien hoy puede verla en su propia pantalla.
 *
 *   · entrar: poder abrir el incidente (`view` o `update`), como su ficha;
 *   · bitácora de estados: el texto del movimiento; quién lo hizo, sólo con
 *     `view_any_activity` (la bitácora es de jefatura);
 *   · procedimientos: `view_any_procedimiento`; el enlace a su ficha, `view`;
 *   · fotos de un procedimiento: la regla de `FotoPrivadaController` (poder ver
 *     el procedimiento, o que esté ligado a ESTE incidente);
 *   · audio: `widget_cronologia_de_audio` para saber que existe; oír y leer, la
 *     regla de `AudioDeTerrenoPolicy::view` (`TramosDeAudio`).
 *
 * Lo que no se puede ver no entra en el arreglo: no viaja al navegador. Fotos
 * y audio van SIEMPRE por `fotos.ver` y `audios.ver`, nunca por URL pública.
 *
 * Sin datos personales nuevos (Ley 21.719): ni el relato, ni la descripción de
 * las fotos, ni la nota de cierre, ni nada del denunciante.
 *
 * Una consulta por fuente, nunca por evento (`CronologiaDelCasoTest`).
 */
final class ArmadorDeCronologia
{
    /** Con dos eventos en el mismo segundo, el orden en que se cuentan. */
    private const ORDEN = [
        'apertura' => 0,
        'estado' => 1,
        'procedimiento' => 2,
        'foto' => 3,
        'audio' => 4,
        'cierre' => 5,
    ];

    public function __construct(private readonly ArmadorDeFicha $ficha) {}

    /**
     * @return array{eventos: array<int, array<string, mixed>>, fotos: int, turno_id: int|null, puede_reproducir: bool}
     */
    public function delIncidente(Incidente $incidente, ?User $usuario): array
    {
        if ($usuario === null || ! ($usuario->can('view', $incidente) || $usuario->can('update', $incidente))) {
            return ['eventos' => [], 'fotos' => 0, 'turno_id' => null, 'puede_reproducir' => false];
        }

        $incidente->loadMissing(['registradoPor', 'turno']);

        $eventos = [
            $this->apertura($incidente),
            ...$this->estados($incidente, $usuario),
        ];

        $idsDeProcedimientos = [];

        if ($usuario->can('view_any_procedimiento')) {
            $procedimientos = Procedimiento::query()
                ->deLaFichaDe($incidente)
                ->with(['tipo', 'fotos'])
                ->orderBy('iniciado_en')
                ->orderBy('id')
                ->get();

            $idsDeProcedimientos = $procedimientos->modelKeys();

            foreach ($procedimientos as $procedimiento) {
                $eventos = [...$eventos, ...$this->delProcedimiento($procedimiento, $incidente, $usuario)];
            }
        }

        $eventos = [...$eventos, ...$this->adjuntas($incidente)];

        if ($usuario->can('widget_cronologia_de_audio')) {
            $eventos = [...$eventos, ...$this->audios($incidente, $idsDeProcedimientos, $usuario)];
        }

        $cierre = $this->cierre($incidente);

        if ($cierre !== null) {
            $eventos[] = $cierre;
        }

        // Estable: con la misma hora y la misma clase se conserva el orden de llegada.
        $ordenados = collect($eventos)->sortBy([['ts', 'asc'], ['orden', 'asc']])->values()->all();

        $turno = $incidente->turno;

        return [
            'eventos' => $ordenados,
            'fotos' => count(array_filter($ordenados, fn (array $evento): bool => $evento['foto'] !== null)),
            'turno_id' => $turno !== null && $usuario->can('view', $turno) ? (int) $turno->id : null,
            'puede_reproducir' => $usuario->can(Permisos::REPRODUCIR_INCIDENTE_CERRADO)
                && ! $incidente->trashed()
                && ! $incidente->estado->estaAbierto(),
        ];
    }

    /** @return array<string, mixed> */
    private function apertura(Incidente $incidente): array
    {
        return $this->evento(
            'apertura',
            $incidente->created_at,
            'Se creó el caso',
            'Origen: '.$incidente->origen->label(),
            $incidente->registradoPor?->name,
        );
    }

    /**
     * La bitácora de despacho del incidente, con las mismas palabras que la
     * ficha de la sala (`ArmadorDeFicha::tituloDelHito`).
     *
     * @return array<int, array<string, mixed>>
     */
    private function estados(Incidente $incidente, User $usuario): array
    {
        // Quién hizo cada movimiento es dato de la bitácora: sólo para quien la ve.
        $conAutor = $usuario->can('view_any_activity');

        $consulta = Activity::query()
            ->where('log_name', 'despacho')
            ->where('subject_type', $incidente->getMorphClass())
            ->where('subject_id', $incidente->id)
            ->orderBy('created_at')
            ->orderBy('id');

        if ($conAutor) {
            $consulta->with('causer');
        }

        $eventos = [];

        foreach ($consulta->get() as $registro) {
            if ($this->esLaTransicionDelCierre($registro, $incidente)) {
                continue;
            }

            $autor = null;

            if ($conAutor) {
                $causante = $registro->causer;
                $autor = $causante instanceof User ? $causante->name : null;
            }

            $eventos[] = $this->evento('estado', $registro->created_at, $this->ficha->tituloDelHito($registro), null, $autor);
        }

        return $eventos;
    }

    /** La transición que dejó al incidente en su estado final la cuenta el evento «cierre». */
    private function esLaTransicionDelCierre(Activity $registro, Incidente $incidente): bool
    {
        return $registro->description === 'transicion'
            && ! $incidente->estado->estaAbierto()
            && $registro->getProperty('a') === $incidente->estado->value;
    }

    /**
     * Un procedimiento y sus fotos.
     *
     * @return array<int, array<string, mixed>>
     */
    private function delProcedimiento(Procedimiento $procedimiento, Incidente $incidente, User $usuario): array
    {
        $puedeAbrir = $usuario->can('view', $procedimiento);

        $eventos = [
            $this->evento(
                'procedimiento',
                $procedimiento->iniciado_en,
                "Procedimiento {$procedimiento->folio}",
                ($procedimiento->tipo?->nombre ?? 'Sin tipo').' · '.$procedimiento->estado->label(),
                null,
                [
                    'procedimiento_id' => (int) $procedimiento->id,
                    'procedimiento_folio' => $procedimiento->folio,
                    'puede_abrir_procedimiento' => $puedeAbrir,
                ],
            ),
        ];

        // La misma regla de `FotoPrivadaController::puedeVerElProcedimiento`: la
        // foto se sirve a quien puede ver el procedimiento o a quien puede abrir
        // el incidente del que cuelga (y quien llegó acá puede abrir ESTE). Un
        // procedimiento que sólo comparte la ronda del pánico exige el primero.
        if (! $puedeAbrir && (int) $procedimiento->incidente_id !== (int) $incidente->id) {
            return $eventos;
        }

        foreach ($procedimiento->fotos->sortBy('id')->values() as $posicion => $foto) {
            $eventos[] = $this->evento(
                'foto',
                $foto->capturado_en ?? $foto->created_at,
                "Foto del procedimiento {$procedimiento->folio}",
                null,
                null,
                ['foto' => [
                    'url' => route('fotos.ver', ['ruta' => $foto->ruta]),
                    // Genérico a propósito: la descripción del patrullero puede nombrar personas.
                    'alt' => 'Foto '.($posicion + 1)." del procedimiento {$procedimiento->folio}",
                ]],
            );
        }

        return $eventos;
    }

    /**
     * Las fotos del vecino y las recibidas por otro canal. La hora es la de
     * RECEPCIÓN: cuándo se tomaron no se sabe (el EXIF se quita a propósito).
     *
     * @return array<int, array<string, mixed>>
     */
    private function adjuntas(Incidente $incidente): array
    {
        $eventos = [];

        foreach ($incidente->fotosAdjuntas()->get()->values() as $posicion => $adjunta) {
            $eventos[] = $this->evento(
                'foto',
                $adjunta->created_at,
                'Se recibió una foto adjunta',
                $adjunta->origen->label(),
                null,
                ['foto' => [
                    'url' => route('fotos.ver', ['ruta' => $adjunta->ruta]),
                    'alt' => 'Foto adjunta '.($posicion + 1)." del incidente {$incidente->folio}",
                ]],
            );
        }

        return $eventos;
    }

    /**
     * Los tramos de audio del incidente y de sus procedimientos, uno por evento.
     *
     * @param  array<int, int|string>  $idsDeProcedimientos
     * @return array<int, array<string, mixed>>
     */
    private function audios(Incidente $incidente, array $idsDeProcedimientos, User $usuario): array
    {
        $audios = AudioDeTerreno::query()
            ->with(['transcripcion', 'grabadoPor', 'turno.ocupantes'])
            ->where(function (Builder $grupo) use ($incidente, $idsDeProcedimientos): void {
                $grupo->where('incidente_id', $incidente->id);

                if ($idsDeProcedimientos !== []) {
                    $grupo->orWhereIn('procedimiento_id', $idsDeProcedimientos);
                }
            })
            ->orderBy('capturado_en')
            ->orderBy('orden')
            ->get();

        $escucha = $usuario->can(Permisos::ESCUCHAR_AUDIO_DE_TERRENO);
        $veProcedimientos = $usuario->can('view_procedimiento');
        $turnosDondeIba = TramosDeAudio::turnosDondeIba($audios, $usuario);

        $eventos = [];

        foreach ($audios as $tramo) {
            // `AudioDeTerrenoPolicy::alcanzaElExpediente`: el audio que cuelga
            // SÓLO de un procedimiento exige además poder ver procedimientos.
            $alcanza = $tramo->procedimiento_id === null || $tramo->incidente_id !== null || $veProcedimientos;
            $puedeEscuchar = TramosDeAudio::puedeEscuchar($tramo, $usuario, $escucha && $alcanza, $turnosDondeIba);

            $purgado = $tramo->purgado_en !== null || $tramo->ruta === null;
            $transcripcion = $tramo->transcripcion;
            $estado = $transcripcion !== null ? $transcripcion->estado : EstadoDeTranscripcion::Pendiente;

            $eventos[] = $this->evento(
                'audio',
                $tramo->capturado_en,
                'Audio de terreno · tramo '.$tramo->orden,
                TramosDeAudio::duracion($tramo->duracion_ms),
                $tramo->grabadoPor?->name,
                ['audio' => [
                    'purgado' => $purgado,
                    'puede_escuchar' => $puedeEscuchar,
                    'url' => $puedeEscuchar && ! $purgado ? route('audios.ver', ['ruta' => $tramo->ruta]) : null,
                    'estado_label' => $estado->label(),
                    // El texto sólo para quien puede escuchar, y nunca el de un audio purgado.
                    'texto' => $puedeEscuchar && ! $purgado && $estado === EstadoDeTranscripcion::Lista ? $transcripcion?->texto : null,
                    'modelo' => $transcripcion?->modelo,
                ]],
            );
        }

        return $eventos;
    }

    /** @return array<string, mixed>|null */
    private function cierre(Incidente $incidente): ?array
    {
        if ($incidente->estado === EstadoIncidente::Resuelto) {
            return $this->evento(
                'cierre',
                $incidente->resuelto_en ?? $incidente->updated_at,
                'Se cerró el caso',
                $incidente->desenlace?->label(),
                null,
                ['foto' => $incidente->foto_cierre_path === null ? null : [
                    'url' => route('fotos.ver', ['ruta' => $incidente->foto_cierre_path]),
                    'alt' => "Foto de cierre del incidente {$incidente->folio}",
                ]],
            );
        }

        if ($incidente->estado === EstadoIncidente::Cancelado) {
            return $this->evento('cierre', $incidente->cancelado_en ?? $incidente->updated_at, 'Se canceló el caso');
        }

        return null;
    }

    /**
     * Un evento con todas sus claves, para que la vista nunca pregunte si existen.
     *
     * @param  array<string, mixed>  $extra
     * @return array<string, mixed>
     */
    private function evento(string $clase, ?CarbonInterface $cuando, string $titulo, ?string $detalle = null, ?string $autor = null, array $extra = []): array
    {
        return [
            'clase' => $clase,
            'orden' => self::ORDEN[$clase] ?? 9,
            'ts' => $cuando?->getTimestamp() ?? 0,
            'iso' => $cuando?->toIso8601String(),
            // Con guiones, como el resto del panel (FechasDelPanelUnificadasTest).
            'cuando' => $cuando?->format('d-m-Y H:i') ?? 'Sin hora',
            'titulo' => $titulo,
            'detalle' => $detalle,
            'autor' => $autor,
            'procedimiento_id' => null,
            'procedimiento_folio' => null,
            'puede_abrir_procedimiento' => false,
            'foto' => null,
            'audio' => null,
            ...$extra,
        ];
    }
}
```

**Paso 5 — verde y vecinos:**

```bash
bash "$S/verificar.sh" vista-unica-del-caso 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CronologiaDelCasoTest.php tests/Feature/Consola/HistorialDeFichaOrdenTest.php tests/Feature/TramosDeAudioTest.php tests/Feature/FotosAutorizadasPorRecursoTest.php tests/Feature/PoliciesCubrenTodoTest.php'
bash "$S/verificar.sh" vista-unica-del-caso 2 './vendor/bin/pint --test app/Support/Caso/ArmadorDeCronologia.php app/Support/Consola/ArmadorDeFicha.php tests/Feature/CronologiaDelCasoTest.php'
bash "$S/verificar.sh" vista-unica-del-caso 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Si PHPStan marca una línea de `ArmadorDeCronologia.php`, se corrige el TIPO (una anotación, un `instanceof`), nunca con `@phpstan-ignore` ni tocando `phpstan.neon`; si no se puede, `bloqueo.md` con el mensaje literal.

**Paso 6 — commit:**

```bash
git add -- app/Support/Caso/ArmadorDeCronologia.php tests/Feature/CronologiaDelCasoTest.php
git commit --only -m "feat(caso): cronología del caso con el permiso de cada clase de evento" -- app/Support/Caso/ArmadorDeCronologia.php tests/Feature/CronologiaDelCasoTest.php app/Support/Consola/ArmadorDeFicha.php
```

**Aceptación:**

- El caso sale en orden: creación (origen y quién), asignación, procedimiento, foto, audio con transcripción y cierre con su foto.
- Operador: sabe que hay audio, sin URL ni texto. Sin `view_any_procedimiento`: ni procedimiento, ni sus fotos, ni su audio. Sin poder abrir el incidente: nada. La evidencia de otro incidente no aparece.
- El número de consultas es el mismo con una evidencia que con diez, y no pasa de 20.

## Tarea 3: la sección «Todo sobre este caso» en la ficha del incidente

**Archivos:**

- Nuevo: `app/Filament/Resources/Incidentes/Widgets/TodoSobreEsteCaso.php`
- Nuevo: `resources/views/filament/widgets/todo-sobre-este-caso.blade.php`
- Nuevo: `tests/Feature/TodoSobreEsteCasoEnLaFichaTest.php`
- Modificar: `app/Filament/Resources/Incidentes/IncidenteResource.php` (método `getWidgets()` y dos imports)
- Modificar: `app/Filament/Resources/Incidentes/Pages/ViewIncidente.php` (`getFooterWidgets()` y un import)
- Modificar: `app/Filament/Resources/Incidentes/Pages/EditIncidente.php` (`getFooterWidgets()` y un import)

**Contrato:**

- Widget Livewire de sólo lectura, al pie de las dos fichas del incidente, ANTES de `CronologiaDeAudio`. No está en `app/Filament/Widgets` (no cae en el escritorio ni genera permiso de Shield).
- `TodoSobreEsteCaso::canView()`: `view_any_incidente`.
- La línea de tiempo es un `<ol>`; cada hora va en `<time datetime="…">` con el texto `d-m-Y H:i`; el audio es `<audio controls preload="none">`; la transcripción es texto en `<blockquote>` con `Transcripcion::MARCA`.
- Al abrir la ficha **no hay ningún `<img>`**: cada foto es un enlace a `fotos.ver` en pestaña nueva. El botón «Mostrar las miniaturas…» (`mostrarFotos`) las dibuja; «Ocultar las miniaturas» (`ocultarFotos`) las quita.
- Enlaces: a la ficha del procedimiento (si puede abrirla), a la ficha del turno (si puede verlo) y a la reproducción en la consola (si `puede_reproducir`).
- Ningún campo, ninguna acción que escriba.

**Paso 1 — el test, completo (crear `tests/Feature/TodoSobreEsteCasoEnLaFichaTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\Desenlace;
use App\Enums\EstadoIncidente;
use App\Enums\OrigenIncidente;
use App\Enums\RolOcupante;
use App\Filament\Resources\Incidentes\IncidenteResource;
use App\Filament\Resources\Incidentes\Pages\EditIncidente;
use App\Filament\Resources\Incidentes\Pages\ViewIncidente;
use App\Filament\Resources\Incidentes\Widgets\TodoSobreEsteCaso;
use App\Filament\Resources\Procedimientos\ProcedimientoResource;
use App\Filament\Resources\Turnos\TurnoResource;
use App\Filament\Widgets\CronologiaDeAudio;
use App\Models\AudioDeTerreno;
use App\Models\Incidente;
use App\Models\Procedimiento;
use App\Models\ProcedimientoFoto;
use App\Models\TipoProcedimiento;
use App\Models\Transcripcion;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Livewire\Livewire;

uses(RefreshDatabase::class);

/*
 * Prueba en terreno del 17-nov-2026: para reconstruir un hecho había que abrir
 * la ficha del incidente, la del procedimiento, dos pestañas de fotos, el
 * widget de audio y el turno. La ficha del incidente trae ahora una sección de
 * sólo lectura, «Todo sobre este caso», con todo en una línea de tiempo.
 *
 * Accesibilidad (WCAG 2.2 AA, Decreto 1/2015): lista ORDENADA, hora en texto,
 * reproductor nativo, transcripción en texto, `alt` genérico en cada foto.
 * Las miniaturas se piden: abrir la ficha no es mirar cada foto (cada imagen
 * servida queda en la bitácora de `fotos.ver`).
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();

    $this->travelTo(Carbon::parse('2026-11-17 14:00:00'));

    $this->operador = User::factory()->create(['name' => 'Operadora Díaz']);
    $this->operador->assignRole(Roles::OPERADOR);
    $this->supervisor = User::factory()->create(['name' => 'Supervisor Rojas']);
    $this->supervisor->assignRole(Roles::SUPERVISOR);
    $this->jefatura = User::factory()->create(['name' => 'Jefa Morales']);
    $this->jefatura->assignRole(Roles::JEFATURA);
    $this->patrullero = User::factory()->create(['name' => 'Patrullero Soto']);

    $this->turno = Turno::abrir([[$this->patrullero, RolOcupante::Conductor]], Vehiculo::factory()->create(), $this->operador);
    $this->ronda = $this->turno->iniciarRonda();

    $this->incidente = Incidente::factory()->create([
        'origen' => OrigenIncidente::Llamada,
        'registrado_por_user_id' => $this->operador->id,
        'turno_id' => $this->turno->id,
    ]);

    $this->travelTo(Carbon::parse('2026-11-17 14:02:00'));
    activity('despacho')->performedOn($this->incidente)->causedBy($this->operador)
        ->withProperties(['de' => 'pendiente', 'a' => 'asignado'])->log('transicion');

    $this->travelTo(Carbon::parse('2026-11-17 14:05:00'));
    $this->procedimiento = Procedimiento::abrir($this->ronda, TipoProcedimiento::factory()->create(), $this->patrullero, $this->incidente);

    $this->travelTo(Carbon::parse('2026-11-17 14:07:00'));
    ProcedimientoFoto::factory()->create([
        'procedimiento_id' => $this->procedimiento->id,
        'ruta' => 'procedimientos/caso-1.jpg',
        'capturado_en' => now(),
        'descripcion' => 'Juan Pérez en la puerta de su casa',
    ]);

    $this->travelTo(Carbon::parse('2026-11-17 14:09:00'));
    $this->tramo = AudioDeTerreno::factory()->create([
        'incidente_id' => null,
        'procedimiento_id' => $this->procedimiento->id,
        'turno_id' => $this->turno->id,
        'grabado_por_user_id' => $this->patrullero->id,
        'ruta' => 'audios/caso-1.ogg',
        'capturado_en' => now(),
        'recibido_en' => now(),
        'duracion_ms' => 61_000,
    ]);
    Transcripcion::factory()->lista('Se conversa con la vecina, sin novedad.')->create(['audio_de_terreno_id' => $this->tramo->id]);

    $this->travelTo(Carbon::parse('2026-11-17 14:20:00'));
    activity('despacho')->performedOn($this->incidente)->causedBy($this->operador)
        ->withProperties(['de' => 'asignado', 'a' => 'resuelto'])->log('transicion');
    $this->incidente->forceFill([
        'estado' => EstadoIncidente::Resuelto,
        'resuelto_en' => now(),
        'desenlace' => Desenlace::Resuelto,
        'foto_cierre_path' => 'incidentes/cierre-1.jpg',
    ])->saveQuietly();

    /** La sección montada como la monta la ficha del incidente. */
    $this->seccion = fn (User $usuario) => Livewire::actingAs($usuario)
        ->test(TodoSobreEsteCaso::class, ['record' => Incidente::query()->findOrFail($this->incidente->id)]);
});

it('la ficha muestra en orden creación, asignación, procedimiento, foto, audio con transcripción y cierre', function () {
    ($this->seccion)($this->supervisor)
        ->assertOk()
        ->assertSeeHtmlInOrder([
            'Todo sobre este caso',
            'Se creó el caso',
            'Origen: Llamada telefónica',
            'Pasó de Pendiente a Asignado',
            "Procedimiento {$this->procedimiento->folio}",
            "Foto del procedimiento {$this->procedimiento->folio}",
            'Audio de terreno · tramo 1',
            '<audio',
            'Se conversa con la vecina, sin novedad.',
            'Se cerró el caso',
            'Resuelto en el lugar',
        ]);
});

it('es una lista ordenada con la hora en texto y en un elemento time', function () {
    $html = ($this->seccion)($this->supervisor)->html();

    expect($html)->toContain('<ol')
        ->and($html)->toContain('aria-label="Línea de tiempo del caso"')
        ->and($html)->toContain('<time datetime="2026-11-17T14:00:00')
        ->and($html)->toContain('17-11-2026 14:00')
        ->and($html)->toContain('17-11-2026 14:20')
        ->and(substr_count($html, '<li class="border-t'))->toBe(6);
});

it('al abrir la ficha no se pide ninguna foto: cada una es un enlace a la ruta privada', function () {
    ($this->seccion)($this->supervisor)
        ->assertSet('fotosALaVista', false)
        ->assertDontSeeHtml('<img')
        ->assertSeeHtml('href="'.route('fotos.ver', ['ruta' => 'procedimientos/caso-1.jpg']).'"')
        ->assertSeeHtml('href="'.route('fotos.ver', ['ruta' => 'incidentes/cierre-1.jpg']).'"')
        ->assertSee('Mostrar las miniaturas de 2 fotos')
        ->assertSee('queda registrada en la bitácora');
});

it('las miniaturas se muestran a pedido, con alt genérico y sin la descripción del patrullero', function () {
    ($this->seccion)($this->supervisor)
        ->call('mostrarFotos')
        ->assertSet('fotosALaVista', true)
        ->assertSeeHtml('<img')
        ->assertSeeHtml('src="'.route('fotos.ver', ['ruta' => 'procedimientos/caso-1.jpg']).'"')
        ->assertSeeHtml('alt="Foto 1 del procedimiento '.$this->procedimiento->folio.'"')
        ->assertSeeHtml('alt="Foto de cierre del incidente '.$this->incidente->folio.'"')
        ->assertSeeHtml('loading="lazy"')
        ->assertDontSee('Juan Pérez')
        ->assertSee('Ocultar las miniaturas')
        ->call('ocultarFotos')
        ->assertDontSeeHtml('<img');
});

it('el reproductor es el nativo y la transcripción va en texto, con su marca y sin nada editable', function () {
    $html = ($this->seccion)($this->supervisor)->html();

    expect($html)->toContain('<audio')
        ->and($html)->toContain('controls')
        ->and($html)->toContain('preload="none"')
        ->and($html)->toContain('src="'.route('audios.ver', ['ruta' => 'audios/caso-1.ogg']).'"')
        ->and($html)->toContain('<blockquote')
        ->and(substr_count($html, Transcripcion::MARCA))->toBe(1)
        ->and($html)->not->toContain('<textarea')
        ->and($html)->not->toContain('wire:model');
});

it('el operador ve que hay audio, pero no el reproductor ni el texto', function () {
    ($this->seccion)($this->operador)
        ->assertSee('Audio de terreno · tramo 1')
        ->assertSee('Solo supervisores y jefatura pueden escuchar este audio')
        ->assertDontSeeHtml('<audio')
        ->assertDontSee('Se conversa con la vecina')
        ->assertDontSeeHtml('audios/caso-1.ogg');
});

it('un usuario sin permiso de ver procedimientos no ve el procedimiento, sus fotos ni su audio', function () {
    $limitado = User::factory()->create();
    $limitado->givePermissionTo(['view_any_incidente', 'view_incidente', 'widget_cronologia_de_audio']);

    ($this->seccion)($limitado)
        ->call('mostrarFotos')
        ->assertSee('Se creó el caso')
        ->assertSee('Se cerró el caso')
        ->assertDontSee($this->procedimiento->folio)
        ->assertDontSeeHtml('procedimientos/caso-1.jpg')
        ->assertDontSeeHtml('audios/caso-1.ogg')
        ->assertDontSee('Se conversa con la vecina');
});

it('sin view_any_incidente la sección no se ve; con cualquier rol del panel, sí', function () {
    $this->actingAs(User::factory()->create());
    expect(TodoSobreEsteCaso::canView())->toBeFalse();

    foreach ([$this->operador, $this->supervisor, $this->jefatura] as $usuario) {
        $this->actingAs($usuario);
        expect(TodoSobreEsteCaso::canView())->toBeTrue();
    }
});

it('enlaza la ficha del procedimiento, la del turno y el recorrido en la consola a quien puede', function () {
    $delProcedimiento = ProcedimientoResource::getUrl('view', ['record' => $this->procedimiento]);
    $delTurno = TurnoResource::getUrl('view', ['record' => $this->turno]);
    $delRecorrido = route('consola.sala.reproduccion', $this->incidente);

    ($this->seccion)($this->supervisor)
        ->assertSeeHtml('href="'.$delProcedimiento.'"')
        ->assertSeeHtml('href="'.$delTurno.'"')
        ->assertSeeHtml('href="'.$delRecorrido.'"');

    // El operador no tiene `reproducir_incidente_cerrado`.
    ($this->seccion)($this->operador)
        ->assertSeeHtml('href="'.$delTurno.'"')
        ->assertDontSeeHtml('href="'.$delRecorrido.'"');
});

it('cuelga del pie de las dos fichas del incidente, antes de la cronología de audio, y no del escritorio', function () {
    foreach ([new ViewIncidente, new EditIncidente] as $pagina) {
        $metodo = new ReflectionMethod($pagina, 'getFooterWidgets');

        expect($metodo->invoke($pagina))->toBe([TodoSobreEsteCaso::class, CronologiaDeAudio::class]);
    }

    expect(IncidenteResource::getWidgets())->toBe([TodoSobreEsteCaso::class])
        ->and(Filament::getPanel('admin')->getWidgets())->not->toContain(TodoSobreEsteCaso::class);
});

it('jefatura la ve en la ficha de sólo lectura y la central en la de edición', function () {
    $this->actingAs($this->jefatura)
        ->get(IncidenteResource::getUrl('view', ['record' => $this->incidente]))
        ->assertOk()
        ->assertSeeLivewire(TodoSobreEsteCaso::class)
        ->assertSee('Todo sobre este caso');

    $this->actingAs($this->operador)
        ->get(IncidenteResource::getUrl('edit', ['record' => $this->incidente]))
        ->assertOk()
        ->assertSeeLivewire(TodoSobreEsteCaso::class);
});

it('un caso recién creado muestra sólo su creación y no ofrece miniaturas', function () {
    $nuevo = Incidente::factory()->create(['origen' => OrigenIncidente::Ciudadano]);

    Livewire::actingAs($this->supervisor)
        ->test(TodoSobreEsteCaso::class, ['record' => $nuevo])
        ->assertSee('Se creó el caso')
        ->assertSee('Origen: Denuncia ciudadana')
        ->assertDontSee('Mostrar la')
        ->assertDontSee('Se cerró el caso');
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" vista-unica-del-caso 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TodoSobreEsteCasoEnLaFichaTest.php'
```

**Paso 3 — `app/Filament/Resources/Incidentes/Widgets/TodoSobreEsteCaso.php` (crear, completo):**

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\Incidentes\Widgets;

use App\Filament\Resources\Procedimientos\ProcedimientoResource;
use App\Filament\Resources\Turnos\TurnoResource;
use App\Models\Incidente;
use App\Models\Transcripcion;
use App\Models\User;
use App\Support\Caso\ArmadorDeCronologia;
use Filament\Widgets\Widget;

/**
 * «Todo sobre este caso»: la línea de tiempo del incidente al pie de su ficha
 * (prueba en terreno del 17-nov-2026). Sólo lectura: no tiene campos ni
 * acciones que escriban; cada parte se corrige en su propia ficha.
 *
 * Vive en la carpeta del recurso y se declara en `IncidenteResource::getWidgets()`,
 * NO en `app/Filament/Widgets`: ahí se autodescubre, cae en el escritorio sin
 * incidente y Shield le genera un permiso que habría que sembrar. Su
 * visibilidad es la de la ficha (`canView()`), y qué muestra de cada cosa lo
 * decide `ArmadorDeCronologia` con el permiso que ya protege a cada una.
 *
 * Las miniaturas se piden: abrir la ficha no es mirar cada foto. Cada imagen
 * servida por `fotos.ver` queda en la bitácora («vio una foto de terreno»), y
 * el panel no tiene miniaturas livianas: cada una es la foto completa.
 */
class TodoSobreEsteCaso extends Widget
{
    protected string $view = 'filament.widgets.todo-sobre-este-caso';

    protected int|string|array $columnSpan = 'full';

    /** Con la página, no en diferido: evita el salto de layout al pie de la ficha. */
    protected static bool $isLazy = false;

    /** El incidente de la ficha: lo pasa la página (`getWidgetData()`). */
    public ?Incidente $record = null;

    /** Las miniaturas no se dibujan hasta que quien mira las pide. */
    public bool $fotosALaVista = false;

    public static function canView(): bool
    {
        return auth()->user()?->can('view_any_incidente') === true;
    }

    public function mostrarFotos(): void
    {
        $this->fotosALaVista = true;
    }

    public function ocultarFotos(): void
    {
        $this->fotosALaVista = false;
    }

    /**
     * El caso ya decidido para quien mira, con los enlaces del panel puestos.
     *
     * @return array{eventos: array<int, array<string, mixed>>, fotos: int, turno_url: string|null, reproduccion_url: string|null, marca: string}
     */
    public function caso(): array
    {
        $usuario = auth()->user();

        if ($this->record === null || ! $usuario instanceof User) {
            return ['eventos' => [], 'fotos' => 0, 'turno_url' => null, 'reproduccion_url' => null, 'marca' => Transcripcion::MARCA];
        }

        $caso = app(ArmadorDeCronologia::class)->delIncidente($this->record, $usuario);

        $eventos = [];

        foreach ($caso['eventos'] as $evento) {
            $evento['procedimiento_url'] = $evento['puede_abrir_procedimiento'] === true && is_int($evento['procedimiento_id'])
                ? ProcedimientoResource::getUrl('view', ['record' => $evento['procedimiento_id']])
                : null;

            $eventos[] = $evento;
        }

        return [
            'eventos' => $eventos,
            'fotos' => $caso['fotos'],
            'turno_url' => $caso['turno_id'] !== null
                ? TurnoResource::getUrl('view', ['record' => $caso['turno_id']])
                : null,
            'reproduccion_url' => $caso['puede_reproducir']
                ? route('consola.sala.reproduccion', $this->record)
                : null,
            'marca' => Transcripcion::MARCA,
        ];
    }
}
```

**Paso 4 — `resources/views/filament/widgets/todo-sobre-este-caso.blade.php` (crear, completo):**

```blade
<x-filament-widgets::widget>
    <x-filament::section heading="Todo sobre este caso">
        @php($caso = $this->caso())

        <p class="text-sm text-gray-600 dark:text-gray-300">
            Lo que quedó registrado de este caso, en el orden en que ocurrió. Es de solo lectura: cada parte se corrige en su propia ficha.
        </p>

        @if ($caso['turno_url'] !== null || $caso['reproduccion_url'] !== null)
            <ul class="mt-3 space-y-1 text-sm">
                @if ($caso['turno_url'] !== null)
                    <li>
                        <a href="{{ $caso['turno_url'] }}" class="inline-block py-1 font-medium text-primary-700 underline dark:text-primary-400">Ver la ficha del turno que lo atendió</a>
                    </li>
                @endif

                @if ($caso['reproduccion_url'] !== null)
                    <li>
                        <a href="{{ $caso['reproduccion_url'] }}" target="_blank" rel="noopener noreferrer" class="inline-block py-1 font-medium text-primary-700 underline dark:text-primary-400">Ver el recorrido en el mapa de la consola (se abre en una pestaña nueva)</a>
                    </li>
                @endif
            </ul>
        @endif

        @if ($caso['fotos'] > 0)
            <div class="mt-3">
                @if ($this->fotosALaVista)
                    <x-filament::button color="gray" size="sm" type="button" wire:click="ocultarFotos">
                        Ocultar las miniaturas
                    </x-filament::button>
                @else
                    <x-filament::button color="gray" size="sm" type="button" wire:click="mostrarFotos">
                        {{ $caso['fotos'] === 1 ? 'Mostrar la miniatura de 1 foto' : 'Mostrar las miniaturas de '.$caso['fotos'].' fotos' }}
                    </x-filament::button>
                @endif

                {{-- No es un detalle técnico: quien mira tiene que saberlo antes de pedirlas (Ley 21.719, trazabilidad). --}}
                <p class="mt-1 text-sm text-gray-600 dark:text-gray-300">Cada foto que se muestra o se abre queda registrada en la bitácora a nombre de quien la mira.</p>
            </div>
        @endif

        {{-- Lista ORDENADA: el orden es información (WCAG 1.3.1). La hora va en texto dentro de <time>. --}}
        <ol class="mt-4 space-y-4" aria-label="Línea de tiempo del caso">
            @foreach ($caso['eventos'] as $evento)
                <li class="border-t border-gray-100 pt-3 dark:border-gray-800" wire:key="evento-del-caso-{{ $loop->index }}">
                    <p class="text-sm text-gray-700 dark:text-gray-200">
                        @if ($evento['iso'] !== null)
                            <time datetime="{{ $evento['iso'] }}">{{ $evento['cuando'] }}</time>
                        @else
                            <span>{{ $evento['cuando'] }}</span>
                        @endif
                        · <span class="font-semibold text-gray-950 dark:text-white">{{ $evento['titulo'] }}</span>
                        @if ($evento['autor'] !== null)
                            · {{ $evento['autor'] }}
                        @endif
                    </p>

                    @if ($evento['detalle'] !== null)
                        <p class="mt-1 text-sm text-gray-600 dark:text-gray-300">{{ $evento['detalle'] }}</p>
                    @endif

                    @if ($evento['procedimiento_url'] !== null)
                        <p class="mt-1 text-sm">
                            <a href="{{ $evento['procedimiento_url'] }}" class="inline-block py-1 font-medium text-primary-700 underline dark:text-primary-400">Abrir la ficha del procedimiento {{ $evento['procedimiento_folio'] }}</a>
                        </p>
                    @endif

                    @if ($evento['foto'] !== null)
                        {{-- Siempre por `fotos.ver` (sesión, segundo factor, permiso por recurso y bitácora).
                             El nombre accesible del enlace incluye el texto visible (WCAG 2.5.3). --}}
                        <p class="mt-1 text-sm">
                            <a href="{{ $evento['foto']['url'] }}" target="_blank" rel="noopener noreferrer" aria-label="{{ $evento['foto']['alt'] }}: abrir la foto (se abre en una pestaña nueva)" class="inline-block py-1 font-medium text-primary-700 underline dark:text-primary-400">
                                @if ($this->fotosALaVista)
                                    <img src="{{ $evento['foto']['url'] }}" alt="{{ $evento['foto']['alt'] }}" width="160" height="120" loading="lazy" decoding="async" class="mb-1 block rounded-md border border-gray-200 object-cover dark:border-gray-700" style="width: 160px; height: 120px;">
                                @endif
                                Abrir la foto (se abre en una pestaña nueva)
                            </a>
                        </p>
                    @endif

                    @if ($evento['audio'] !== null)
                        @if ($evento['audio']['purgado'])
                            <p class="mt-1 text-sm text-gray-500 dark:text-gray-400">Audio borrado por plazo de conservación. La fila se conserva como registro.</p>
                        @elseif ($evento['audio']['url'] !== null)
                            {{-- Controles nativos: teclado y lector de pantalla los resuelve el navegador. Cada reproducción queda en la bitácora. --}}
                            <audio class="mt-2 w-full" controls preload="none" src="{{ $evento['audio']['url'] }}" aria-label="{{ $evento['titulo'] }}, {{ $evento['cuando'] }}"></audio>
                        @else
                            <p class="mt-1 text-sm text-gray-500 dark:text-gray-400">Solo supervisores y jefatura pueden escuchar este audio.</p>
                        @endif

                        @if ($evento['audio']['texto'] !== null)
                            {{-- SOLO LECTURA: sin textarea, sin wire:model, sin acción de editar. --}}
                            <figure class="mt-2 rounded-md bg-gray-50 p-3 dark:bg-gray-800">
                                <figcaption class="mb-1 text-xs font-semibold uppercase tracking-wide text-gray-500 dark:text-gray-400">
                                    {{ $caso['marca'] }}@if ($evento['audio']['modelo']) · {{ $evento['audio']['modelo'] }}@endif
                                </figcaption>
                                <blockquote class="whitespace-pre-line text-sm text-gray-800 dark:text-gray-100">{{ $evento['audio']['texto'] }}</blockquote>
                            </figure>
                        @elseif ($evento['audio']['puede_escuchar'] && ! $evento['audio']['purgado'])
                            <p class="mt-1 text-sm text-gray-500 dark:text-gray-400">{{ $evento['audio']['estado_label'] }}</p>
                        @endif
                    @endif
                </li>
            @endforeach
        </ol>
    </x-filament::section>
</x-filament-widgets::widget>
```

Las clases de color (`text-gray-*`, `dark:text-gray-*`, `text-primary-700`, `dark:text-primary-400`, `bg-gray-50`, `dark:bg-gray-800`) son las mismas que ya usan `cronologia-de-audio.blade.php` y `pages/tablero-de-gestion.blade.php:36`: no se inventa ningún color. No se agrega ninguna clase `animate-*` ni transición.

**Paso 5 — `app/Filament/Resources/Incidentes/IncidenteResource.php` (dos imports y un método):**

5.1. Agregar este import inmediatamente DESPUÉS de la línea `use App\Filament\Resources\Incidentes\Tables\IncidentesTable;`:

```php
use App\Filament\Resources\Incidentes\Widgets\TodoSobreEsteCaso;
```

5.2. Agregar este import inmediatamente DESPUÉS de la línea `use Filament\Tables\Table;`:

```php
use Filament\Widgets\Widget;
```

5.3. Insertar este método ENTRE el final de `getRelations()` (su `}`) y el comentario `/** @return array<string, PageRegistration> */` de `getPages()`:

```php
    /**
     * Widgets del recurso: se registran como componentes Livewire pero NO
     * entran al escritorio ni a los permisos de Shield (`Panel::getWidgets()`).
     *
     * @return array<class-string<Widget>>
     */
    public static function getWidgets(): array
    {
        return [
            // «Todo sobre este caso», al pie de las dos fichas del incidente.
            TodoSobreEsteCaso::class,
        ];
    }

```

**Paso 6 — `app/Filament/Resources/Incidentes/Pages/ViewIncidente.php`:**

6.1. Agregar este import inmediatamente DESPUÉS de la línea `use App\Filament\Resources\Incidentes\IncidenteResource;`:

```php
use App\Filament\Resources\Incidentes\Widgets\TodoSobreEsteCaso;
```

6.2. Reemplazar:

```php
        return [
            CronologiaDeAudio::class,
        ];
```

por:

```php
        return [
            // Primero el caso entero en una línea de tiempo; después el audio, con sus acciones.
            TodoSobreEsteCaso::class,
            CronologiaDeAudio::class,
        ];
```

**Paso 7 — `app/Filament/Resources/Incidentes/Pages/EditIncidente.php`:** los mismos dos cambios del Paso 6 (el import después de `use App\Filament\Resources\Incidentes\IncidenteResource;` y el mismo reemplazo dentro de `getFooterWidgets()`). En este archivo el bloque `return [ CronologiaDeAudio::class, ];` aparece una sola vez. No se toca ninguna acción de cabecera.

**Paso 8 — verde y vecinos:**

```bash
bash "$S/verificar.sh" vista-unica-del-caso 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TodoSobreEsteCasoEnLaFichaTest.php tests/Feature/CronologiaDelCasoTest.php tests/Feature/CronologiaDeAudioTest.php tests/Feature/CronologiaDeAudioSoloEnLaFichaTest.php tests/Feature/AudioEnLaFichaDelProcedimientoTest.php tests/Feature/ArquitecturaDelPanelTest.php tests/Feature/ConvencionPermisosPanelTest.php tests/Feature/NomenclaturaPermisosShieldTest.php tests/Feature/IncidenteResourceTest.php tests/Feature/ProcedimientosEnLaFichaDelIncidenteTest.php tests/Feature/Panel/FechasDelPanelUnificadasTest.php tests/Feature/SinVoseoConPronombresTest.php'
bash "$S/verificar.sh" vista-unica-del-caso 3 './vendor/bin/pint --test app/Filament/Resources/Incidentes/Widgets/TodoSobreEsteCaso.php app/Filament/Resources/Incidentes/IncidenteResource.php app/Filament/Resources/Incidentes/Pages/ViewIncidente.php app/Filament/Resources/Incidentes/Pages/EditIncidente.php tests/Feature/TodoSobreEsteCasoEnLaFichaTest.php'
bash "$S/verificar.sh" vista-unica-del-caso 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

**Paso 9 — commit:**

```bash
git add -- app/Filament/Resources/Incidentes/Widgets/TodoSobreEsteCaso.php resources/views/filament/widgets/todo-sobre-este-caso.blade.php tests/Feature/TodoSobreEsteCasoEnLaFichaTest.php
git commit --only -m "feat(panel): «Todo sobre este caso» en la ficha del incidente" -- app/Filament/Resources/Incidentes/Widgets/TodoSobreEsteCaso.php resources/views/filament/widgets/todo-sobre-este-caso.blade.php tests/Feature/TodoSobreEsteCasoEnLaFichaTest.php app/Filament/Resources/Incidentes/IncidenteResource.php app/Filament/Resources/Incidentes/Pages/ViewIncidente.php app/Filament/Resources/Incidentes/Pages/EditIncidente.php
```

**Aceptación:**

- Las dos fichas del incidente muestran «Todo sobre este caso» antes de la cronología de audio; el escritorio no.
- La línea de tiempo es un `<ol>` con `<time>`, en el orden creación → asignación → procedimiento → foto → audio con transcripción → cierre.
- Al abrir no hay `<img>`; las miniaturas aparecen al pedirlas, con `alt` genérico, y se pueden ocultar.
- Sin `view_any_procedimiento` no aparece el procedimiento ni ninguna de sus rutas; el operador no recibe el reproductor ni el texto.

## Tarea 4: vincular un procedimiento sin incidente a un incidente del turno, y la documentación

**Archivos:**

- Nuevo: `tests/Feature/VincularProcedimientoAUnIncidenteTest.php`
- Modificar: `app/Filament/Resources/Procedimientos/Pages/ViewProcedimiento.php`
- Modificar: `app/Filament/Resources/Procedimientos/Schemas/ProcedimientoInfolist.php` (una entrada y un import)
- Modificar: `CHANGELOG.md`
- Modificar (sólo si hace falta, Paso 7): `README.md`

**Contrato:**

- Acción de cabecera `vincularAUnIncidente` («Vincular a un incidente») en la ficha del procedimiento. Visible y autorizada sólo si el procedimiento **no tiene incidente** y quien mira tiene `update_procedimiento`. Vale también para un procedimiento cerrado.
- Ofrece los incidentes del turno de la ronda del procedimiento (titular, de apoyo, o pánico pedido por ese turno) que quien mira puede editar (`update`, policy), los 50 más recientes, como «folio · tipo · estado».
- Al ejecutar: vuelve a comprobar el id contra esa lista, bloquea la fila, exige que siga sin incidente, escribe `incidente_id` y anota `activity('procedimientos')` → `vinculado_a_incidente_desde_el_panel` con `old`, `attributes` y `campos_editados`. Redirige a la misma ficha.
- La ficha del procedimiento muestra «Incidente» con el folio enlazado a la ficha del incidente, o «Sin incidente».
- No desvincula, no reasigna, no cambia ningún otro atributo ni las filas de `audios_de_terreno`.

**Paso 1 — el test, completo (crear `tests/Feature/VincularProcedimientoAUnIncidenteTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoProcedimiento;
use App\Enums\RolOcupante;
use App\Filament\Resources\Incidentes\IncidenteResource;
use App\Filament\Resources\Procedimientos\Pages\ViewProcedimiento;
use App\Filament\Resources\Procedimientos\ProcedimientoResource;
use App\Models\Incidente;
use App\Models\Procedimiento;
use App\Models\ProcedimientoFoto;
use App\Models\TipoProcedimiento;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Caso\ArmadorDeCronologia;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Livewire\Livewire;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

/*
 * Prueba en terreno del 17-nov-2026: la patrulla registró un procedimiento
 * SIN incidente (fotos y audio) y el incidente del mismo hecho existía aparte.
 * La relación está en el esquema (`procedimientos.incidente_id`), pero el
 * formulario la deja fija al editar y un procedimiento cerrado no se edita:
 * no había forma de ligarlos. La acción liga un procedimiento que NO tiene
 * incidente a uno del mismo turno, con permiso y con rastro. No desvincula ni
 * reasigna.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);
    $this->supervisor = User::factory()->create();
    $this->supervisor->assignRole(Roles::SUPERVISOR);
    $this->jefatura = User::factory()->create();
    $this->jefatura->assignRole(Roles::JEFATURA);
    $this->patrullero = User::factory()->create();

    $this->turno = Turno::abrir([[$this->patrullero, RolOcupante::Conductor]], Vehiculo::factory()->create(), $this->operador);
    $this->ronda = $this->turno->iniciarRonda();
    $this->tipo = TipoProcedimiento::factory()->create();

    // El procedimiento suelto, ya cerrado en terreno, con una foto.
    $this->procedimiento = Procedimiento::abrir($this->ronda, $this->tipo, $this->patrullero);
    ProcedimientoFoto::factory()->create(['procedimiento_id' => $this->procedimiento->id, 'ruta' => 'procedimientos/suelto-1.jpg']);
    $this->procedimiento->forceFill(['estado' => EstadoProcedimiento::Cerrado, 'cerrado_en' => now()])->saveQuietly();

    $this->delTurno = Incidente::factory()->create(['turno_id' => $this->turno->id]);
    $this->panicoDelTurno = Incidente::factory()->create(['turno_origen_id' => $this->turno->id]);
    $this->ajeno = Incidente::factory()->create();

    /** La ficha del procedimiento, como la abre el panel. */
    $this->ficha = fn (User $usuario, Procedimiento $procedimiento) => Livewire::actingAs($usuario)
        ->test(ViewProcedimiento::class, ['record' => $procedimiento->getRouteKey()]);

    $this->vinculos = fn (): int => Activity::query()
        ->where('log_name', 'procedimientos')
        ->where('description', 'vinculado_a_incidente_desde_el_panel')
        ->count();
});

it('el operador vincula un procedimiento cerrado y sin incidente a un incidente de su turno, y queda en la bitácora', function () {
    ($this->ficha)($this->operador, $this->procedimiento)
        ->assertActionVisible('vincularAUnIncidente')
        ->callAction('vincularAUnIncidente', ['incidente_id' => $this->delTurno->id])
        ->assertHasNoActionErrors()
        ->assertRedirect(ProcedimientoResource::getUrl('view', ['record' => $this->procedimiento]));

    expect($this->procedimiento->fresh()->incidente_id)->toBe($this->delTurno->id)
        // No toca nada más: sigue cerrado.
        ->and($this->procedimiento->fresh()->estado)->toBe(EstadoProcedimiento::Cerrado);

    $rastro = Activity::query()
        ->where('log_name', 'procedimientos')
        ->where('description', 'vinculado_a_incidente_desde_el_panel')
        ->sole();

    expect((int) $rastro->causer_id)->toBe((int) $this->operador->id)
        ->and((int) $rastro->subject_id)->toBe((int) $this->procedimiento->id)
        ->and($rastro->properties['old']['incidente_id'])->toBeNull()
        ->and($rastro->properties['attributes']['incidente_id'])->toBe($this->delTurno->id)
        ->and($rastro->properties['campos_editados'])->toBe(['incidente_id']);
});

it('también se puede vincular al pánico que pidió ese mismo turno', function () {
    ($this->ficha)($this->supervisor, $this->procedimiento)
        ->callAction('vincularAUnIncidente', ['incidente_id' => $this->panicoDelTurno->id])
        ->assertHasNoActionErrors();

    expect($this->procedimiento->fresh()->incidente_id)->toBe($this->panicoDelTurno->id);
});

it('un incidente que no es de ese turno no se acepta, aunque el id llegue armado a mano', function () {
    ($this->ficha)($this->operador, $this->procedimiento)
        ->callAction('vincularAUnIncidente', ['incidente_id' => $this->ajeno->id]);

    expect($this->procedimiento->fresh()->incidente_id)->toBeNull()
        ->and(($this->vinculos)())->toBe(0);
});

it('jefatura, que no corrige procedimientos, no ve la acción', function () {
    ($this->ficha)($this->jefatura, $this->procedimiento)
        ->assertActionHidden('vincularAUnIncidente');

    expect($this->procedimiento->fresh()->incidente_id)->toBeNull();
});

it('un procedimiento que ya tiene incidente no ofrece vincularlo: no se reasigna', function () {
    $ligado = Procedimiento::abrir($this->ronda, $this->tipo, $this->patrullero, $this->delTurno);

    ($this->ficha)($this->operador, $ligado)
        ->assertActionHidden('vincularAUnIncidente');
});

it('tras vincular, «Todo sobre este caso» del incidente reúne el procedimiento y su foto', function () {
    $antes = app(ArmadorDeCronologia::class)->delIncidente($this->delTurno->fresh(), $this->supervisor);

    expect(array_column($antes['eventos'], 'clase'))->not->toContain('procedimiento');

    ($this->ficha)($this->operador, $this->procedimiento)
        ->callAction('vincularAUnIncidente', ['incidente_id' => $this->delTurno->id])
        ->assertHasNoActionErrors();

    $despues = app(ArmadorDeCronologia::class)->delIncidente($this->delTurno->fresh(), $this->supervisor);

    expect(array_column($despues['eventos'], 'clase'))->toContain('procedimiento')->toContain('foto')
        ->and(json_encode($despues))->toContain('suelto-1.jpg');
});

it('la ficha del procedimiento dice a qué incidente pertenece y lo enlaza; sin incidente, lo dice', function () {
    $this->actingAs($this->operador)
        ->get(ProcedimientoResource::getUrl('view', ['record' => $this->procedimiento]))
        ->assertOk()
        ->assertSee('Sin incidente');

    $this->procedimiento->forceFill(['incidente_id' => $this->delTurno->id])->saveQuietly();

    $this->actingAs($this->operador)
        ->get(ProcedimientoResource::getUrl('view', ['record' => $this->procedimiento]))
        ->assertOk()
        ->assertSee($this->delTurno->folio)
        ->assertSee(IncidenteResource::getUrl('view', ['record' => $this->delTurno]), false);
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" vista-unica-del-caso 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/VincularProcedimientoAUnIncidenteTest.php'
```

**Paso 3 — `app/Filament/Resources/Procedimientos/Pages/ViewProcedimiento.php`:**

3.1. Reemplazar el bloque de imports (las cuatro líneas `use …;` actuales):

```php
use App\Filament\Resources\Procedimientos\ProcedimientoResource;
use App\Filament\Widgets\CronologiaDeAudio;
use Filament\Resources\Pages\ViewRecord;
use Illuminate\Database\Eloquent\Model;
```

por:

```php
use App\Filament\Resources\Procedimientos\ProcedimientoResource;
use App\Filament\Widgets\CronologiaDeAudio;
use App\Models\Incidente;
use App\Models\Procedimiento;
use App\Models\Ronda;
use App\Models\User;
use App\Support\ObligatorioSinBurbujaNativa;
use Filament\Actions\Action;
use Filament\Forms\Components\Select;
use Filament\Notifications\Notification;
use Filament\Resources\Pages\ViewRecord;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\DB;
```

3.2. En `resolveRecord()`, agregar `'incidente',` como PRIMER elemento del arreglo de `->with([`, antes de `'tipo',`:

```php
            ->with([
                'incidente',
                'tipo',
```

3.3. Insertar estos cuatro métodos ENTRE la línea `protected static string $resource = ProcedimientoResource::class;` (y su línea en blanco) y el docblock de `resolveRecord()`:

```php
    /** @return array<Action> */
    protected function getHeaderActions(): array
    {
        return [
            $this->vincularAUnIncidente(),
        ];
    }

    /**
     * Ligar a su incidente un procedimiento que la patrulla registró suelto
     * (prueba en terreno del 17-nov-2026: el mismo hecho quedaba en dos fichas
     * sin nada que las uniera).
     *
     * Sólo si NO tiene incidente: no desvincula ni reasigna (el formulario deja
     * `incidente_id` fijo al editar por lo mismo: mover la actuación a otro
     * aviso). El permiso es `update_procedimiento` y no la policy `update`, que
     * niega sobre un procedimiento cerrado: ligar no reescribe la evidencia, y
     * el caso real es justamente uno ya cerrado en terreno. Además hay que
     * poder editar el incidente elegido.
     *
     * Vector que cierra: el id del incidente llega del navegador. Se vuelve a
     * comprobar contra la misma lista que se ofreció, con la fila bloqueada, y
     * queda en la bitácora de procedimientos quién ligó qué con qué. Ligar hace
     * que las fotos del procedimiento las vea también quien puede abrir ese
     * incidente (`FotoPrivadaController::puedeVerElProcedimiento`).
     *
     * Doble guarda: `visible()` esconde y `authorize()` vuelve a comprobar.
     */
    private function vincularAUnIncidente(): Action
    {
        $puede = fn (): bool => $this->procedimiento()->incidente_id === null
            && auth()->user()?->can('update_procedimiento') === true;

        return Action::make('vincularAUnIncidente')
            ->label('Vincular a un incidente')
            ->icon('heroicon-o-link')
            ->color('gray')
            ->visible($puede)
            ->authorize($puede)
            ->modalHeading('Vincular este procedimiento a un incidente')
            ->modalDescription('Queda registrado quién lo vinculó. Las fotos y el audio del procedimiento pasan a verse también en la ficha de ese incidente. No se puede deshacer desde el panel.')
            ->modalSubmitActionLabel('Vincular')
            ->schema([
                Select::make('incidente_id')
                    ->label('Incidente')
                    // Nativo: listado corto (ver SelectoresCortosSonNativosTest).
                    ->options(fn (): array => $this->incidentesVinculables())
                    ->required()
                    ->extraInputAttributes(ObligatorioSinBurbujaNativa::ATRIBUTOS, merge: true)
                    ->helperText('Solo los incidentes del turno que hizo este procedimiento: los que atendió, los que apoyó y el pánico que pidió.'),
            ])
            ->action(function (array $data): void {
                $autor = auth()->user();
                abort_unless($autor instanceof User, 403);

                $incidenteId = (int) ($data['incidente_id'] ?? 0);

                // El id viene del navegador: sólo vale si está en la lista que se ofreció.
                if (! array_key_exists($incidenteId, $this->incidentesVinculables())) {
                    Notification::make()->title('Ese incidente no se puede vincular a este procedimiento.')->danger()->send();

                    return;
                }

                $vinculado = DB::transaction(function () use ($incidenteId, $autor): bool {
                    $bloqueado = Procedimiento::query()->whereKey($this->procedimiento()->getKey())->lockForUpdate()->firstOrFail();

                    // Otra sesión lo vinculó mientras el modal estaba abierto: no se pisa.
                    if ($bloqueado->incidente_id !== null) {
                        return false;
                    }

                    $bloqueado->forceFill(['incidente_id' => $incidenteId])->save();

                    activity('procedimientos')
                        ->performedOn($bloqueado)
                        ->causedBy($autor)
                        ->withProperties([
                            'old' => ['incidente_id' => null],
                            'attributes' => ['incidente_id' => $incidenteId],
                            'campos_editados' => ['incidente_id'],
                        ])
                        ->log('vinculado_a_incidente_desde_el_panel');

                    return true;
                });

                if (! $vinculado) {
                    Notification::make()->title('El procedimiento ya estaba vinculado a un incidente.')->danger()->send();

                    return;
                }

                Notification::make()->title('Procedimiento vinculado al incidente.')->success()->send();

                $this->redirect(ProcedimientoResource::getUrl('view', ['record' => $this->procedimiento()]));
            });
    }

    /**
     * Los incidentes a los que se puede ligar este procedimiento: los del
     * turno de su ronda —titular, de apoyo o pánico pedido por ese turno— que
     * quien mira puede editar. Los 50 más recientes: un turno no tiene más.
     * Sólo folio, tipo y estado: ni dirección ni datos del denunciante.
     *
     * @return array<int, string>
     */
    private function incidentesVinculables(): array
    {
        $turnoId = Ronda::query()->whereKey($this->procedimiento()->ronda_id)->value('turno_id');

        if ($turnoId === null) {
            return [];
        }

        $usuario = auth()->user();
        $opciones = [];

        $incidentes = Incidente::query()
            ->with('tipo')
            ->where(fn (Builder $delTurno): Builder => $delTurno
                ->where('turno_id', $turnoId)
                ->orWhere('turno_origen_id', $turnoId)
                ->orWhereHas('apoyos', fn (Builder $apoyo): Builder => $apoyo->where('turno_id', $turnoId)))
            ->latest('id')
            ->limit(50)
            ->get();

        foreach ($incidentes as $incidente) {
            if ($usuario?->can('update', $incidente) !== true) {
                continue;
            }

            $opciones[(int) $incidente->id] = $incidente->folio.' · '.($incidente->tipo?->nombre ?? 'Sin tipo').' · '.$incidente->estado->label();
        }

        return $opciones;
    }

    private function procedimiento(): Procedimiento
    {
        /** @var Procedimiento $procedimiento */
        $procedimiento = $this->getRecord();

        return $procedimiento;
    }

```

No se toca `getFooterWidgets()`.

**Paso 4 — `app/Filament/Resources/Procedimientos/Schemas/ProcedimientoInfolist.php` (un import y una entrada):**

4.1. Agregar este import inmediatamente DESPUÉS de la línea `use App\Filament\Acciones\AccionVerFoto;`:

```php
use App\Filament\Resources\Incidentes\IncidenteResource;
```

4.2. En la sección «Quién y cuándo», insertar esta entrada inmediatamente DESPUÉS de la línea `TextEntry::make('direccion')->label('Dirección')->placeholder('Sin dirección'),`:

```php

                    // A qué incidente pertenece. Uno suelto lo dice, y se liga
                    // con «Vincular a un incidente» (cabecera de la ficha).
                    TextEntry::make('incidente.folio')
                        ->label('Incidente')
                        ->placeholder('Sin incidente')
                        ->url(fn (Procedimiento $record): ?string => $record->incidente !== null && auth()->user()?->can('view', $record->incidente) === true
                            ? IncidenteResource::getUrl('view', ['record' => $record->incidente])
                            : null),
```

**Paso 5 — `CHANGELOG.md`:** agregar como PRIMERA viñeta de `## [Sin publicar]` → `### Agregado` (antes de la viñeta «Botón «Emergencia» en la denuncia ciudadana»), seguida de una línea en blanco:

```markdown
- **«Todo sobre este caso» en la ficha del incidente.** Prueba en terreno del 17-nov-2026: para reconstruir un hecho había que abrir el incidente, el procedimiento, dos pestañas de fotos, el audio y el turno. Las dos fichas del incidente (ver y editar) traen ahora, al pie, una línea de tiempo de sólo lectura: creación (origen y quién registró), asignación y cambios de estado, los procedimientos de terreno con sus fotos, cada tramo de audio con su reproductor y su transcripción, y el cierre con su foto; más los enlaces a la ficha del turno y al recorrido en la consola. Cada cosa la ve sólo quien ya podía verla en su pantalla: el operador sabe que hay audio pero no lo oye, sin permiso de procedimientos no aparecen ni sus fotos, y quién movió cada estado lo ve sólo quien ve la bitácora. Las fotos siguen saliendo por la ruta privada: al abrir la ficha son enlaces y las miniaturas se muestran al pedirlas («Mostrar las miniaturas»), porque cada foto mostrada queda registrada a nombre de quien la mira. Y desde la ficha de un procedimiento sin incidente, **«Vincular a un incidente»** lo liga a un incidente del mismo turno (el que atendió, el que apoyó o el pánico que pidió): lo puede hacer quien corrige procedimientos y puede editar ese incidente, vale también para un procedimiento ya cerrado, queda en la bitácora y no se deshace desde el panel. **Al desplegar:** nada que configurar; no hay migraciones, permisos ni variables nuevas. Candados: `tests/Feature/CronologiaDelCasoTest.php`, `tests/Feature/TodoSobreEsteCasoEnLaFichaTest.php`, `tests/Feature/VincularProcedimientoAUnIncidenteTest.php`, `tests/Feature/TramosDeAudioTest.php`.

```

**Paso 6 — verde y vecinos:**

```bash
bash "$S/verificar.sh" vista-unica-del-caso 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/VincularProcedimientoAUnIncidenteTest.php tests/Feature/ProcedimientoResourceTest.php tests/Feature/FichaDeProcedimientoSinEtiquetasFantasmaTest.php tests/Feature/FichaDeProcedimientoConVisionTest.php tests/Feature/VerFotoEnModalProcedimientoTest.php tests/Feature/VerOriginalDeLaFotoTest.php tests/Feature/AudioEnLaFichaDelProcedimientoTest.php tests/Feature/SelectoresCortosSonNativosTest.php tests/Feature/FormulariosDelPanelSinBurbujaNativaTest.php tests/Feature/DocumentacionAlDiaTest.php tests/Unit/ChangelogTest.php'
bash "$S/verificar.sh" vista-unica-del-caso 4 './vendor/bin/pint --test app/Filament/Resources/Procedimientos/Pages/ViewProcedimiento.php app/Filament/Resources/Procedimientos/Schemas/ProcedimientoInfolist.php tests/Feature/VincularProcedimientoAUnIncidenteTest.php'
bash "$S/verificar.sh" vista-unica-del-caso 4 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

**Paso 7 — el contador del README (sólo si hace falta):** `tests/Feature/DocumentacionAlDiaTest.php:291-311` exige que el número de `(N+ pruebas)` del `README.md` (hoy `README.md:54`, «4820+ pruebas») no supere la cantidad real de `it(`/`test(` de `tests/Feature` y `tests/Unit` ni quede más de 100 por debajo. Este plan suma 38 declaraciones. **Sólo si** `DocumentacionAlDiaTest.php` falla en el Paso 6 con el mensaje «El README declara … pruebas y la suite ya tiene …», se reemplaza en `README.md:54` el número por la cantidad real que dice ese mensaje, redondeada hacia abajo a la decena (p. ej. 4953 → `4950+ pruebas`), se repite el Paso 6 y `README.md` se suma al commit. Si el test pasa, `README.md` no se toca.

**Paso 8 — commit:**

```bash
git add -- tests/Feature/VincularProcedimientoAUnIncidenteTest.php
git commit --only -m "feat(panel): vincular un procedimiento sin incidente a un incidente del turno" -- tests/Feature/VincularProcedimientoAUnIncidenteTest.php app/Filament/Resources/Procedimientos/Pages/ViewProcedimiento.php app/Filament/Resources/Procedimientos/Schemas/ProcedimientoInfolist.php CHANGELOG.md
```

(Si el Paso 7 obligó a tocar `README.md`, agregar `README.md` al final de la lista de rutas de ese `git commit --only`.)

**Aceptación:**

- Operador y supervisor ligan un procedimiento sin incidente —también cerrado— a un incidente de su turno; queda la fila `vinculado_a_incidente_desde_el_panel` con quién, qué procedimiento y qué incidente.
- Un incidente de otro turno no se acepta aunque el id llegue armado; jefatura no ve la acción; un procedimiento con incidente no la ofrece.
- La ficha del procedimiento dice «Sin incidente» o enlaza el folio; tras vincular, el incidente lo muestra en «Todo sobre este caso».
- `CHANGELOG.md` cuenta la sección y la acción; `DocumentacionAlDiaTest.php` pasa.

## Verificación final

Después del commit de la Tarea 4, uno por uno y en primer plano; cada uno debe terminar en `exit=0`:

```bash
bash "$S/verificar.sh" vista-unica-del-caso final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" vista-unica-del-caso final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" vista-unica-del-caso final 'npm run test:js'
bash "$S/verificar.sh" vista-unica-del-caso final 'npx tsc --noEmit'
bash "$S/verificar.sh" vista-unica-del-caso final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" vista-unica-del-caso final './vendor/bin/pint --test'
bash "$S/verificar.sh" vista-unica-del-caso final 'red-team-fuzzer --base <<BASE>> .'
bash "$S/verificar.sh" vista-unica-del-caso final 'universal-pattern-detector --with-semgrep --base <<BASE>> .'
bash "$S/verificar.sh" vista-unica-del-caso final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|node_modules/|public/build/)")"'
```

- Las dos primeras son la suite de Pest en dos mitades por orden alfabético (un solo proceso con toda la suite agota la memoria). `CronologiaDelCasoTest.php` cae en la primera mitad; `TodoSobreEsteCasoEnLaFichaTest.php`, `TramosDeAudioTest.php` y `VincularProcedimientoAUnIncidenteTest.php`, en la segunda.
- `npm run test:js` y `npx tsc --noEmit` se corren aunque este plan no toque `resources/js`: confirman que nada se movió.
- Antes de correr, reemplazar `<<BASE>>` por el commit real del que partió la rama (el mismo de `base.txt`).
- Si falla un test que no es de este cambio, se comprueba en un worktree limpio de `<<BASE>>` con el mismo comando; si allá también falla, se anota en `reporte.md` y no se toca.
- Si `pint --test` marca un archivo de este plan, se corrige con `./vendor/bin/pint <archivo>` y se deja en un commit `style(panel): ...` aparte, sólo de esos archivos.
- Un escáner con salida 1 es un hallazgo alto: se corrige en el código de este plan. Del detector de patrones sólo obliga un hallazgo con `conveniencia.conveniente == true`.
- En `.superpowers/minimax/vista-unica-del-caso/reporte.md`: `git log --oneline -5` y las últimas 30 líneas de `verificacion.txt`.
- **UI: este plan no verifica nada en un navegador.** Queda para la revisión de rama (`revisor-a11y`), en la ficha de un incidente cerrado con procedimiento, fotos y audio, a 390 × 844 y a 1440 × 900, en claro y en oscuro: (1) contraste del texto gris, de los enlaces y de la leyenda de la transcripción en los dos temas; (2) recorrido completo con teclado: enlaces, «Mostrar las miniaturas», cada reproductor, y que el foco no se pierda al mostrar u ocultar las miniaturas; (3) que la línea de tiempo se anuncie como lista de N elementos y cada hora se lea; (4) que las miniaturas reserven su espacio (160 × 120) y no muevan la página al cargar (CLS); (5) cuánto tarda una ficha con diez fotos al pedir las miniaturas (cada una es la foto completa); (6) el modal de «Vincular a un incidente»: foco atrapado, `Esc`, error en texto si se envía vacío.
- Después de construir, comprobar que la skill y el arnés no cambiaron (`git -C ~/.claude/skills/minimax-con-arquitecto-claude status --porcelain` vacío).

## Lo que nunca se afloja

- **Sólo lectura.** El widget no tiene campos, `wire:model`, ni acciones que escriban. Sus dos métodos públicos sólo cambian si las miniaturas se dibujan.
- **Fotos y audio SIEMPRE por `fotos.ver` y `audios.ver`.** Nada de URL públicas, `Storage::url()`, URL firmadas ni data URLs. No se crea ninguna ruta.
- **Lo que no se puede ver no viaja.** El filtro por permiso está en `ArmadorDeCronologia` (servidor), no en la vista: un `@if` de Blade no es una barrera. No se agrega ningún permiso «comodín» que abra todo.
- **No se toca ninguna policy, `RolesSeeder`, `Permisos`, `FotoPrivadaController`, `AudioPrivadoController` ni las rutas.** La regla de escucha se MUEVE a `TramosDeAudio` sin cambiar lo que decide; `AudioDeTerrenoPolicy` queda igual.
- **Al abrir la ficha no hay ningún `<img>`.** `$fotosALaVista` nace en `false`. No se cambia a `true` por defecto ni se agrega carga automática: es decisión del dueño.
- **`alt` genérico.** Nunca la descripción de la foto, el relato, nombres ni direcciones. Tampoco en títulos, `aria-label` ni detalles de la línea de tiempo.
- **Sin datos del denunciante** en ninguna clave del armador ni en las opciones del selector de «Vincular».
- **Las fechas del panel van con guiones** (`d-m-Y H:i`), nunca `d/m/Y`.
- **Vincular no desvincula ni reasigna**, no cambia `estado`, `ronda_id` ni ningún otro atributo, y no toca `audios_de_terreno`. El id elegido se valida en el servidor contra la misma lista, con la fila bloqueada y dentro de una transacción con su rastro.
- **De los archivos existentes cambian sólo las líneas que cada paso nombra.** Ningún test existente se edita, se borra ni se salta. No se agrega `@phpstan-ignore` ni se toca `phpstan.neon`.
- **No se toca `app/Data/**`, `resources/js/**`, migraciones, eventos ni canales.**

## Fuera de alcance

- **La cronología del turno** (`delTurno()` y la pestaña en `ViewTurno`): apertura, checklist, rondas, posiciones resumidas, pánico. Es la segunda mitad de la etapa 2 del diseño.
- **El enlace directo al recorrido de UN turno en el mapa.** No existe hoy: `MapaOperativo` elige el turno con una propiedad Livewire que no viaja en la URL, y hacerla enlazable obliga a auditar la consulta del recorrido al llegar por URL (`DatosDelMapa::auditarConsultaDeRecorrido`). La sección enlaza la ficha del turno y la reproducción del incidente en la consola, que ya existen.
- **Pasos del protocolo, derivaciones, infracciones, notas del incidente, notas del vecino, capturas de cámara, apoyos con el nombre del móvil y el cierre de cada procedimiento** como eventos de la línea de tiempo.
- **Miniaturas livianas** (un derivado chico por foto, con su propia ruta autorizada y su decisión de bitácora) y **mostrar las miniaturas al abrir la ficha.** Hoy cada miniatura es la foto completa.
- **Ver la foto en una modal desde la línea de tiempo** («Ver foto» de `AccionVerFoto`) y **«Ver original»** de una foto con caras difuminadas: siguen en la ficha del procedimiento.
- **Descargar y retener audio desde la línea de tiempo:** siguen en «Cronología de audio», justo debajo. El audio propio del incidente se ve en las dos secciones a propósito; unificarlas es otra tarea.
- **Desvincular o reasignar un procedimiento**, vincular a un incidente de otro turno, un permiso propio para vincular, y copiar `incidente_id` a los audios del procedimiento (su regla de escucha no cambia al vincular).
- **Vincular desde la ficha del incidente** (elegir el procedimiento desde el caso) y avisar a la sala en vivo cuando se vincula.
- **Un evento de auditoría por cada apertura de la sección.** El diseño lo pide para la vista que agrega recorrido y PDF; acá la sección muestra lo que la misma ficha ya enlaza, y abrir la ficha ya registra la consulta del denunciante (`RegistraConsultaDelDenunciante`). Se decide con el dueño antes de la etapa del turno.
- **El PDF «Informe del caso»** (permiso propio, motivo, cola, auditoría) y **la consola React** (cronología completa en la reproducción, Data class y tipos generados, flujo v0 con parada para mostrar).
- **Refresco en vivo de la sección** (Reverb) cuando llega un audio o cambia el estado: se actualiza al recargar la ficha.
- **Playwright, la demo guiada y las capturas** (`e2e/`, `demo/guiones/`): no se corren ni se actualizan acá; ver la nota de la verificación final.
- `git push`, PR, merge, despliegue y cualquier acción sobre producción.

PLAN_LISTO
