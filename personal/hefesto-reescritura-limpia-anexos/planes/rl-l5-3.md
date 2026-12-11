# Plan rl-l5-3: panel ARCOP limpio, parte 3 (tomar, resolver, rectificar, suprimir, expediente, 14 rutas)

Repositorio: `/tmp/ai-worktrees/limpio/hefesto-laravel-arcop-panel`, sobre `rl-l5-1` y `rl-l5-2` (bandeja, ficha,
recepción, helpers `funcionario()`, `persona()`, `registrarSolicitud()`, `referenciaDe()` en `tests/Pest.php`).
Sala limpia: no se consulta ninguna versión anterior del panel ni del paquete compartido.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Diagnóstico

- Faltan las rutas 7-14 del contrato (todas con `{solicitudArcop}`, filtradas por sistema por el binding de `rl-l5-1`,
  permiso `can:arcop.resolver`):

  | Método | URI tras `privacidad/` | Nombre |
  |---|---|---|
  | GET | `solicitudes/{solicitudArcop}/expediente` | `arcop.solicitudes.expediente` |
  | POST | `solicitudes/{solicitudArcop}/tomar` | `arcop.solicitudes.tomar` |
  | GET | `solicitudes/{solicitudArcop}/resolver` | `arcop.solicitudes.resolver` |
  | POST | `solicitudes/{solicitudArcop}/resolver` | `arcop.solicitudes.resolver.aplicar` |
  | GET | `solicitudes/{solicitudArcop}/rectificar` | `arcop.solicitudes.rectificar` |
  | POST | `solicitudes/{solicitudArcop}/rectificar` | `arcop.solicitudes.rectificar.aplicar` |
  | GET | `solicitudes/{solicitudArcop}/suprimir` | `arcop.solicitudes.suprimir` |
  | POST | `solicitudes/{solicitudArcop}/suprimir` | `arcop.solicitudes.suprimir.aplicar` |

  Con las 6 ya existentes (bandeja, ficha, buscador GET/POST, paso 2, registro) suman **14**. La descarga del
  expediente exige `arcop.resolver` (no `arcop.ver`) a propósito: entregar una copia de datos personales es un acto de
  resolución. Ningún GET cambia estado (`GET …/tomar` ⇒ 405).
- API del compartido (firmas que se usan; ver planes finales `rl-l4-2`/`rl-l4-3`):
  - `Solicitudes::tomar(Solicitud)`, `::acoger|acogerParcialmente|rechazar(Solicitud, string $fundamento)`;
    `Rectificaciones::aplicar(Solicitud, array<string, mixed> $cambios, string $fundamento)`;
    `Supresiones::aplicar(Solicitud, string $fundamento): ResultadoDeSupresion` (propiedades `bool $total`,
    `?$propagacion` con `loAceptoElMaestro(): bool` y `?string $motivo`); `ExportacionDeDatos::paraSolicitud(Solicitud): array`
    (clase NO final). Todas las negativas son subclases de `SolicitudRechazada`; `DiscoEvidenciaNoConfigurado` es
    `RuntimeException`. Los propagadores `Contratos\PropagaRectificacion::propagar(Model&TitularDeDatos, array $cambios, Solicitud)`
    y `Contratos\PropagaSupresion::propagar(Model&TitularDeDatos, Solicitud)` (por defecto «solo local») pueden lanzar
    errores de transporte que `Rectificaciones`/`Supresiones` registran en la bitácora y RELANZAN tal cual: el panel
    los atrapa como `\Throwable`, los reporta con `report()` y los muestra como error `modulo`.
  - `ResumenDeSupresion::de()` ya distingue la supresión «solo en este sistema» (título «Supresión aplicada solo en este
    sistema» y el motivo en `cuerpo()`).
  - `Ciclo\SeparacionDeFunciones::advertencia(Solicitud, int|string|null $usuarioId): ?string` (contiene «Esta
    solicitud la recibiste tú» si quien resuelve la recibió);
    `Ciclo\ResultadosDisponibles::para(TipoDeSolicitud): array<string, string>` (clave = `EstadoDeSolicitud->value`;
    rectificación y supresión solo traen `rechazada`) y `::nota(TipoDeSolicitud): ?string`;
    `Ciclo\PreviaDeSupresion::antesDeSuprimir(Solicitud, int|string|null): string` (no escribe nada);
    `Ciclo\EntregaDeCopia::procede(Solicitud): bool` y `::porQueNo(Solicitud): ?string` (motivo con «solo el acceso
    y la portabilidad» para tipos sin derecho a copia);
    `Ciclo\AlcanceDelCese` (`new (?string $texto)`, `texto(): string` con «no declaró» si no hay texto,
    `efectoSobreElBloqueo(TipoDeSolicitud, EstadoDeSolicitud): string`);
    `Ciclo\ResumenDeSupresion::de(ResultadoDeSupresion)` con `titulo(): string` y `cuerpo(): string`.
- Una acción sobre una solicitud ya resuelta, o la acción propia de otro tipo (rectificar algo que no es
  rectificación, suprimir algo que no es supresión), responde **404**: el panel no ofrece lo que no procede.
- Las negativas del módulo se muestran como error de formulario `modulo` (texto tal cual), nunca como 500.

## Patrones de diseño (Refactoring Guru)

**No.** Cada acción es un controlador delgado que valida, llama un servicio del compartido y redirige.

## Tarea 1: tomar y resolver

Archivos:
- `src/Http/Controllers/ResolucionController.php` (`final`):
  - `tomar(Solicitud $solicitudArcop, Solicitudes $solicitudes): RedirectResponse` — si `estaResuelta()` ⇒ 404;
    `try { $solicitudes->tomar($s); } catch (SolicitudRechazada $e) { return back()->withErrors(['modulo' => $e->getMessage()]); }`;
    redirect a la ficha con aviso «La solicitud queda en trámite a tu nombre.».
  - `formulario(Solicitud $solicitudArcop): View` — resuelta ⇒ 404; vista `arcop-panel::solicitudes.resolver` con
    `ResultadosDisponibles::para($s->tipo)`, `::nota($s->tipo)`, `SeparacionDeFunciones::advertencia($s, auth()->id())`
    y, si `$s->tipo === TipoDeSolicitud::Oposicion`, `(new AlcanceDelCese(config('arcop-panel.alcance_del_cese')))->texto()`.
  - `aplicar(Request $r, Solicitud $solicitudArcop, Solicitudes $solicitudes): RedirectResponse` — resuelta ⇒ 404;
    validar `'resultado' => ['required', 'string', Rule::in(array_keys(ResultadosDisponibles::para($s->tipo)))]`,
    `'fundamento' => ['required', 'string', 'max:5000']` (mensaje de `resultado.in`: «Ese resultado no está disponible
    para este tipo de solicitud.»); `match (EstadoDeSolicitud::from($resultado))` ⇒ `acoger` / `acogerParcialmente` /
    `rechazar` (cualquier otro caso ⇒ 404); `catch (SolicitudRechazada $e)` ⇒ `back()->withErrors(['modulo' => …])->withInput()`;
    éxito ⇒ ficha con aviso «Solicitud {{ mb_strtolower(etiqueta) }}.» y, para oposición, `. ` + `efectoSobreElBloqueo($s->tipo, $resultado)`.
- `routes/arcop.php`: `POST …/tomar`, `GET …/resolver`, `POST …/resolver`, todas `can:`.`Permisos::RESOLVER`.
- `resources/views/solicitudes/resolver.blade.php`: `<h1>Resolver la solicitud N.º {{ id }}</h1>`, avisos, la
  advertencia de separación de funciones en `<p class="arcop-advertencia" role="note">` si existe, la nota si existe,
  para oposición `<h2>Qué deja de hacer el sistema</h2><p>{{ $alcance }}</p>`; formulario POST con `@csrf`:
  `<fieldset><legend>Resultado</legend>` con un radio por opción, `<textarea id="fundamento" name="fundamento">` con
  `fundamento-ayuda` («Toda resolución va fundada: cita la norma o el motivo.») y el patrón de errores accesible;
  botón «Resolver».
- `resources/views/solicitudes/show.blade.php`: sección «Acciones» si NO está resuelta: si el estado es `Recibida`,
  formulario POST `@csrf` con botón «Tomar el caso»; enlace «Resolver»; enlace «Rectificar los datos» solo si el tipo es
  Rectificación; enlace «Suprimir los datos» solo si el tipo es Supresión. Si está resuelta: «Este caso está cerrado
  como {{ mb_strtolower($s->estado->etiqueta()) }}.» y ninguna acción.

Test `tests/Feature/ResolucionTest.php`:
```php
<?php

use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\Solicitudes;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;

it('ningún GET cambia el estado', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, $f);
    $base = '/privacidad/solicitudes/'.$s->getKey();

    $this->actingAs($f)->get($base.'/tomar')->assertStatus(405);
    $this->get($base.'/resolver')->assertOk();

    expect($s->fresh()->estado)->toBe(EstadoDeSolicitud::Recibida);
});

it('toma el caso y lo resuelve con fundamento', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, $f);
    $base = '/privacidad/solicitudes/'.$s->getKey();

    $this->actingAs($f)->post($base.'/tomar')->assertRedirect();
    expect($s->fresh()->estado)->toBe(EstadoDeSolicitud::EnTramite);

    $this->post($base.'/resolver', ['resultado' => 'acogida', 'fundamento' => 'Se entregó la información pedida.'])->assertRedirect();
    expect($s->fresh()->estado)->toBe(EstadoDeSolicitud::Acogida);
});

it('avisa a quien resuelve lo que él mismo recibió, sin impedírselo', function () {
    $recibe = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, $recibe);
    $url = '/privacidad/solicitudes/'.$s->getKey().'/resolver';

    $this->actingAs($recibe)->get($url)->assertOk()->assertSee('Esta solicitud la recibiste tú');
    $this->actingAs(funcionario())->get($url)->assertOk()->assertDontSee('Esta solicitud la recibiste tú');
});

it('no deja acoger a mano una rectificación', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Rectificacion, $f);

    $this->actingAs($f)->post('/privacidad/solicitudes/'.$s->getKey().'/resolver', ['resultado' => 'acogida', 'fundamento' => 'Corregido.'])
        ->assertSessionHasErrors('resultado');
    expect($s->fresh()->estado)->not->toBe(EstadoDeSolicitud::Acogida);
});

it('exige el fundamento', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, $f);

    $this->actingAs($f)->post('/privacidad/solicitudes/'.$s->getKey().'/resolver', ['resultado' => 'rechazada', 'fundamento' => ''])
        ->assertSessionHasErrors('fundamento');
    expect($s->fresh()->estado)->toBe(EstadoDeSolicitud::Recibida);
});

it('cierra el caso resuelto: sin acciones y con 404 en sus formularios', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, $f);
    app(Solicitudes::class)->rechazar($s, 'La persona no acreditó su identidad en el plazo.');

    $this->actingAs($f)->get('/privacidad/solicitudes/'.$s->getKey())->assertOk()
        ->assertSee('Este caso está cerrado como')
        ->assertDontSee('Tomar el caso');
    $this->get('/privacidad/solicitudes/'.$s->getKey().'/resolver')->assertNotFound();
});

it('en una oposición dice qué deja de hacer el sistema', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Oposicion, $f);
    $url = '/privacidad/solicitudes/'.$s->getKey().'/resolver';

    $this->actingAs($f)->get($url)->assertOk()->assertSee('no declaró');

    config(['arcop-panel.alcance_del_cese' => 'Deja de enviarle avisos por correo.']);
    $this->get($url)->assertOk()->assertSee('Deja de enviarle avisos por correo.');
});
```

Verificación:
- Rojo: `bash $S/verificar.sh rl-l5-3 1 --rojo 'vendor/bin/pest tests/Feature/ResolucionTest.php'`
- Verde: `bash $S/verificar.sh rl-l5-3 1 'vendor/bin/pest && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`

Commit: `git commit --only -- src routes resources tests -m "Resolución ARCOP: tomar y resolver por POST, resultados según el tipo y aviso de separación de funciones"`

## Tarea 2: rectificar y suprimir

Archivos:
- `src/Http/Controllers/RectificacionController.php` (`final`):
  - `formulario(Solicitud $solicitudArcop): View` — 404 si resuelta, si el tipo no es Rectificación o si no hay
    titular; vista `arcop-panel::solicitudes.rectificar` con un campo por cada `camposRectificables()` y su valor actual
    (`$titular->getAttribute($campo)`) y la advertencia de separación de funciones.
  - `aplicar(Request $r, Solicitud $solicitudArcop, Rectificaciones $rectificaciones): RedirectResponse` — mismos 404;
    validar `'valores' => ['required', 'array']`, `'valores.*' => ['nullable', 'string', 'max:255']`,
    `'fundamento' => ['required', 'string', 'max:5000']`; `$cambios` = para cada campo de `camposRectificables()`
    presente en `valores`, el valor enviado (`''` ⇒ `null`) si difiere del actual (comparar como string). Sin cambios ⇒
    `back()->withErrors(['valores' => 'No cambiaste ningún dato: no hay nada que rectificar.'])->withInput()`. Luego
    `$rectificaciones->aplicar($s, $cambios, $fundamento)`; `catch (SolicitudRechazada $e)` ⇒ error `modulo`;
    `catch (\Throwable $e)` (falla de transporte del propagador `PropagaRectificacion`, que el compartido relanza) ⇒
    `report($e)` y error `modulo` «No se pudo confirmar la rectificación con el registro maestro de personas; los datos
    quedaron como estaban. Intenta de nuevo más tarde.».
    Éxito ⇒ ficha con aviso «Datos rectificados y solicitud acogida.».
- `src/Http/Controllers/SupresionController.php` (`final`):
  - `formulario(Solicitud $solicitudArcop): View` — 404 si resuelta o el tipo no es Supresión; vista
    `arcop-panel::solicitudes.suprimir` con `<h2>Hasta dónde llega el derecho de esta persona</h2>` y
    `PreviaDeSupresion::antesDeSuprimir($s, auth()->id())` (no escribe nada).
  - `aplicar(Request $r, Solicitud $solicitudArcop, Supresiones $supresiones): RedirectResponse` — mismos 404; validar
    `fundamento` como arriba; `$resultado = $supresiones->aplicar($s, $fundamento)`; `catch (SolicitudRechazada $e)` ⇒
    error `modulo`; `catch (DiscoEvidenciaNoConfigurado $e)` ⇒ error `modulo` con su mensaje.
    Además `catch (\Throwable $e)` (el compartido relanza las fallas de transporte del propagador, que NO son
    `SolicitudRechazada`): `report($e)` y error `modulo` «No se pudo confirmar la supresión con el registro maestro de
    personas; no se borró nada en este sistema. Intenta de nuevo más tarde.» (nunca 500, nunca el mensaje técnico).
    Éxito ⇒ `$resumen = ResumenDeSupresion::de($resultado)`; aviso `$resumen->titulo().'. '.$resumen->cuerpo()` (el
    resumen del compartido ya distingue la supresión «solo en este sistema» y trae el motivo: el panel NO agrega otro aviso).
- `routes/arcop.php`: `GET/POST …/rectificar` y `GET/POST …/suprimir`, `can:`.`Permisos::RESOLVER`.
- Vistas `rectificar.blade.php` y `suprimir.blade.php`: `@csrf`, `fundamento` con ayuda y errores accesibles; en
  rectificar cada campo `valores[campo]` con `<label for="valor-{{ campo }}">` y el error de `valores` en `valores-error`.

Tests `tests/Feature/RectificacionYSupresionTest.php`:
```php
<?php

use Hefesto\Shared\Privacidad\Contratos\PropagaRectificacion;
use Hefesto\Shared\Privacidad\Contratos\PropagaSupresion;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;

it('rectifica solo lo que cambió y acoge la solicitud', function () {
    $f = funcionario();
    $p = persona();
    $s = registrarSolicitud($p, TipoDeSolicitud::Rectificacion, $f);
    $base = '/privacidad/solicitudes/'.$s->getKey().'/rectificar';

    $this->actingAs($f)->get($base)->assertOk()->assertSee('rocio@example.cl');

    $this->post($base, [
        'valores' => ['nombre' => 'Rocío Fuentes Lagos', 'correo' => 'rocio.nuevo@example.cl', 'telefono' => '+56911112222'],
        'fundamento' => 'La persona acreditó su nuevo correo.',
    ])->assertRedirect();

    expect($p->fresh()->correo)->toBe('rocio.nuevo@example.cl');
    expect($s->fresh()->estado)->toBe(EstadoDeSolicitud::Acogida);
});

it('no acepta una rectificación que no cambia nada', function () {
    $f = funcionario();
    $p = persona();
    $s = registrarSolicitud($p, TipoDeSolicitud::Rectificacion, $f);

    $this->actingAs($f)->post('/privacidad/solicitudes/'.$s->getKey().'/rectificar', [
        'valores' => ['nombre' => 'Rocío Fuentes Lagos', 'correo' => 'rocio@example.cl', 'telefono' => '+56911112222'],
        'fundamento' => 'Revisado.',
    ])->assertSessionHasErrors('valores');
    expect($s->fresh()->estado)->toBe(EstadoDeSolicitud::Recibida);
});

it('rectificar algo que no es una rectificación no existe', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, $f);

    $this->actingAs($f)->get('/privacidad/solicitudes/'.$s->getKey().'/rectificar')->assertNotFound();
});

it('explica el alcance de la supresión sin tocar nada', function () {
    $f = funcionario();
    $p = persona();
    $s = registrarSolicitud($p, TipoDeSolicitud::Supresion, $f);

    $this->actingAs($f)->get('/privacidad/solicitudes/'.$s->getKey().'/suprimir')->assertOk()
        ->assertSee('Hasta dónde llega el derecho de esta persona');

    expect($s->fresh()->estado)->toBe(EstadoDeSolicitud::Recibida);
    expect($p->fresh()->nombre)->toBe('Rocío Fuentes Lagos');
});

it('suprime de verdad por POST y lo deja en la bitácora', function () {
    $f = funcionario();
    $p = persona();
    $s = registrarSolicitud($p, TipoDeSolicitud::Supresion, $f);

    $this->actingAs($f)->post('/privacidad/solicitudes/'.$s->getKey().'/suprimir', ['fundamento' => 'Ninguna norma obliga a conservar estos datos.'])
        ->assertRedirect();

    expect($p->fresh()->nombre)->toBe('Anonimizado');
    expect($s->fresh()->estado)->toBe(EstadoDeSolicitud::Acogida);
    expect(EntradaBitacora::query()->where('evento', 'supresion.aplicada')->count())->toBe(1);

    $this->get('/privacidad/solicitudes/'.$s->getKey())->assertSee('Supresión aplicada solo en este sistema');
});

it('una caída del maestro al suprimir se muestra como error del formulario y no borra nada', function () {
    $f = funcionario();
    $p = persona();
    $s = registrarSolicitud($p, TipoDeSolicitud::Supresion, $f);
    $propagador = Mockery::mock(PropagaSupresion::class);
    $propagador->shouldReceive('propagar')->andThrow(new RuntimeException('conexión rechazada por el maestro'));
    app()->instance(PropagaSupresion::class, $propagador);

    $this->actingAs($f)->post('/privacidad/solicitudes/'.$s->getKey().'/suprimir', ['fundamento' => 'Ninguna norma obliga a conservar.'])
        ->assertRedirect()
        ->assertSessionHasErrors(['modulo' => 'No se pudo confirmar la supresión con el registro maestro de personas; no se borró nada en este sistema. Intenta de nuevo más tarde.']);

    expect($p->fresh()->nombre)->toBe('Rocío Fuentes Lagos');
    expect($s->fresh()->estado->estaResuelta())->toBeFalse();
});

it('una caída del maestro al rectificar se muestra como error del formulario y no cambia nada', function () {
    $f = funcionario();
    $p = persona();
    $s = registrarSolicitud($p, TipoDeSolicitud::Rectificacion, $f);
    $propagador = Mockery::mock(PropagaRectificacion::class);
    $propagador->shouldReceive('propagar')->andThrow(new RuntimeException('tiempo de espera agotado'));
    app()->instance(PropagaRectificacion::class, $propagador);

    $this->actingAs($f)->post('/privacidad/solicitudes/'.$s->getKey().'/rectificar', [
        'valores' => ['nombre' => 'Rocío Fuentes Lagos', 'correo' => 'otro@example.cl', 'telefono' => '+56911112222'],
        'fundamento' => 'La persona acreditó su nuevo correo.',
    ])->assertRedirect()->assertSessionHasErrors('modulo');

    expect($p->fresh()->correo)->toBe('rocio@example.cl');
    expect($s->fresh()->estado)->toBe(EstadoDeSolicitud::Recibida);
});
```

Verificación:
- Rojo: `bash $S/verificar.sh rl-l5-3 2 --rojo 'vendor/bin/pest tests/Feature/RectificacionYSupresionTest.php'`
- Verde: `bash $S/verificar.sh rl-l5-3 2 'vendor/bin/pest && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`

Commit: `git commit --only -- src routes resources tests -m "Rectificación y supresión ARCOP: páginas propias, alcance del derecho sin efectos y aviso de supresión solo local"`

## Tarea 3: expediente descargable

Archivos:
- `src/Http/Controllers/ExpedienteController.php` (`final`), `descargar(Solicitud $solicitudArcop, ExportacionDeDatos $exportacion, RegistroDeEvidencia $evidencia): Response`:
  1. `if (! EntregaDeCopia::procede($s)) abort(403, (string) EntregaDeCopia::porQueNo($s));`
  2. `try { $json = json_encode($exportacion->paraSolicitud($s), JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT); }`
     `catch (SolicitudRechazada $e) { abort(403, $e->getMessage()); }`
     `catch (\JsonException) { abort(500, 'No se pudo preparar el expediente.'); }`
  3. Solo tras el éxito: `$evidencia->registrar('arcop.expediente.descargado', ['solicitud_id' => $s->getKey()], $s->titular)`.
  4. `response($json, 200, ['Content-Type' => 'application/json; charset=utf-8', 'Cache-Control' => 'no-store, private', 'Content-Disposition' => 'attachment; filename="expediente-'.$s->getKey().'.json"', 'X-Content-Type-Options' => 'nosniff'])`.
- `routes/arcop.php`: `GET …/expediente`, `can:`.`Permisos::RESOLVER`.
- `show.blade.php`: sección «Copia de los datos»: si `EntregaDeCopia::procede($s)` ⇒ enlace «Descargar el expediente»;
  si no, y el estado NO es Rechazada ⇒ `<p>{{ EntregaDeCopia::porQueNo($s) }}</p>`; si es Rechazada, nada.

Test `tests/Feature/ExpedienteTest.php`:
```php
<?php

use Hefesto\Shared\Privacidad\ExportacionDeDatos;
use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;
use Hefesto\Shared\Privacidad\Solicitudes;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;

it('entrega el expediente de un acceso como JSON que no se guarda en caché', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, $f);

    $r = $this->actingAs($f)->get('/privacidad/solicitudes/'.$s->getKey().'/expediente')->assertOk();

    expect($r->headers->get('Content-Type'))->toBe('application/json; charset=utf-8');
    expect((string) $r->headers->get('Cache-Control'))->toContain('no-store');
    expect(EntradaBitacora::query()->where('evento', 'arcop.expediente.descargado')->where('datos->solicitud_id', $s->getKey())->count())->toBe(1);
});

it('una supresión no da derecho a copia y lo explica', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Supresion, $f);

    $this->actingAs($f)->get('/privacidad/solicitudes/'.$s->getKey())->assertOk()
        ->assertDontSee('Descargar el expediente')
        ->assertSee('solo el acceso y la portabilidad');
    $this->get('/privacidad/solicitudes/'.$s->getKey().'/expediente')->assertForbidden();
});

it('un acceso rechazado no entrega copia ni la ofrece', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, $f);
    app(Solicitudes::class)->rechazar($s, 'La persona desistió por escrito.');

    $this->actingAs($f)->get('/privacidad/solicitudes/'.$s->getKey())->assertOk()
        ->assertDontSee('Descargar el expediente')
        ->assertDontSee('solo el acceso y la portabilidad');
    $this->get('/privacidad/solicitudes/'.$s->getKey().'/expediente')->assertForbidden();
});

it('si el expediente no se puede serializar no lo entrega ni registra la descarga', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, $f);
    $this->mock(ExportacionDeDatos::class, fn ($m) => $m->shouldReceive('paraSolicitud')->andReturn(['valor' => NAN]));

    $r = $this->actingAs($f)->get('/privacidad/solicitudes/'.$s->getKey().'/expediente');

    expect($r->getStatusCode())->not->toBe(200);
    expect(EntradaBitacora::query()->where('evento', 'arcop.expediente.descargado')->count())->toBe(0);
});
```

Verificación:
- Rojo: `bash $S/verificar.sh rl-l5-3 3 --rojo 'vendor/bin/pest tests/Feature/ExpedienteTest.php'`
- Verde: `bash $S/verificar.sh rl-l5-3 3 'vendor/bin/pest && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`

Commit: `git commit --only -- src routes resources tests -m "Expediente ARCOP: descarga JSON sin caché solo cuando procede la copia y registro tras el éxito"`

## Tarea 4: separación de funciones, aislamiento y CSRF en las 14 rutas; README final

Archivos: `tests/Feature/RutasTest.php` (nuevo) y `README.md` (completar la tabla de rutas y permisos con las 14).

```php
<?php

use Hefesto\Arcop\Permisos;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Illuminate\Support\Facades\Route;

dataset('rutas', [
    'bandeja' => ['GET', 'arcop.solicitudes.index', Permisos::VER, 'ninguno'],
    'ficha' => ['GET', 'arcop.solicitudes.show', Permisos::VER, 'solicitud'],
    'buscador' => ['GET', 'arcop.solicitudes.buscar', Permisos::RECIBIR, 'ninguno'],
    'buscar' => ['POST', 'arcop.solicitudes.buscar.ejecutar', Permisos::RECIBIR, 'ninguno'],
    'paso 2' => ['GET', 'arcop.solicitudes.formulario', Permisos::RECIBIR, 'referencia'],
    'registrar' => ['POST', 'arcop.solicitudes.store', Permisos::RECIBIR, 'ninguno'],
    'expediente' => ['GET', 'arcop.solicitudes.expediente', Permisos::RESOLVER, 'solicitud'],
    'tomar' => ['POST', 'arcop.solicitudes.tomar', Permisos::RESOLVER, 'solicitud'],
    'resolver' => ['GET', 'arcop.solicitudes.resolver', Permisos::RESOLVER, 'solicitud'],
    'resolver POST' => ['POST', 'arcop.solicitudes.resolver.aplicar', Permisos::RESOLVER, 'solicitud'],
    'rectificar' => ['GET', 'arcop.solicitudes.rectificar', Permisos::RESOLVER, 'solicitud'],
    'rectificar POST' => ['POST', 'arcop.solicitudes.rectificar.aplicar', Permisos::RESOLVER, 'solicitud'],
    'suprimir' => ['GET', 'arcop.solicitudes.suprimir', Permisos::RESOLVER, 'solicitud'],
    'suprimir POST' => ['POST', 'arcop.solicitudes.suprimir.aplicar', Permisos::RESOLVER, 'solicitud'],
]);

function urlDe(string $nombre, string $parametro, int $solicitudId): string
{
    return route($nombre, match ($parametro) {
        'solicitud' => ['solicitudArcop' => $solicitudId],
        'referencia' => ['referencia' => str_repeat('a', 32)],
        default => [],
    });
}

it('tiene exactamente 14 rutas arcop', function () {
    $rutas = collect(Route::getRoutes()->getRoutes())->filter(fn ($r) => str_starts_with((string) $r->getName(), 'arcop.'));

    expect($rutas)->toHaveCount(14);
    foreach ($rutas as $ruta) {
        expect($ruta->gatherMiddleware())->toContain('web')->toContain('auth');
    }
});

it('niega la ruta a quien solo tiene los otros dos permisos', function (string $metodo, string $nombre, string $permiso, string $parametro) {
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, funcionario());
    $otros = array_values(array_diff(Permisos::todos(), [$permiso]));

    $this->actingAs(funcionario($otros))->call($metodo, urlDe($nombre, $parametro, $s->getKey()))->assertForbidden();
})->with('rutas');

it('abre la ruta a quien tiene solo el permiso exigido', function (string $metodo, string $nombre, string $permiso, string $parametro) {
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, funcionario());

    $respuesta = $this->actingAs(funcionario([$permiso]))->call($metodo, urlDe($nombre, $parametro, $s->getKey()));

    expect($respuesta->getStatusCode())->not->toBe(403);
})->with('rutas');

it('da 404 en toda ruta con una solicitud de otro sistema', function (string $metodo, string $nombre, string $permiso, string $parametro) {
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, funcionario());
    $s->forceFill(['sistema' => 'otro-organismo'])->save();

    $this->actingAs(funcionario())->call($metodo, urlDe($nombre, 'solicitud', $s->getKey()))->assertNotFound();
})->with([
    'ficha' => ['GET', 'arcop.solicitudes.show', Permisos::VER, 'solicitud'],
    'expediente' => ['GET', 'arcop.solicitudes.expediente', Permisos::RESOLVER, 'solicitud'],
    'tomar' => ['POST', 'arcop.solicitudes.tomar', Permisos::RESOLVER, 'solicitud'],
    'resolver' => ['GET', 'arcop.solicitudes.resolver', Permisos::RESOLVER, 'solicitud'],
    'resolver POST' => ['POST', 'arcop.solicitudes.resolver.aplicar', Permisos::RESOLVER, 'solicitud'],
    'rectificar POST' => ['POST', 'arcop.solicitudes.rectificar.aplicar', Permisos::RESOLVER, 'solicitud'],
    'suprimir' => ['GET', 'arcop.solicitudes.suprimir', Permisos::RESOLVER, 'solicitud'],
    'suprimir POST' => ['POST', 'arcop.solicitudes.suprimir.aplicar', Permisos::RESOLVER, 'solicitud'],
]);

it('todo formulario que cambia algo lleva el token CSRF', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Supresion, $f);
    $this->actingAs($f);
    $ref = referenciaDe();

    foreach ([
        '/privacidad/solicitudes/recibir',
        '/privacidad/solicitudes/recibir/'.$ref,
        '/privacidad/solicitudes/'.$s->getKey(),
        '/privacidad/solicitudes/'.$s->getKey().'/resolver',
        '/privacidad/solicitudes/'.$s->getKey().'/suprimir',
    ] as $url) {
        $html = (string) $this->get($url)->assertOk()->getContent();
        expect(substr_count($html, '<form method="POST"'))->toBe(substr_count($html, 'name="_token"'));
        expect($html)->not->toContain('<script')->not->toMatch('/\sstyle=/');
    }
});
```

Nota: el test de CSRF cuenta `<form method="POST"` literal: escribe así (mayúsculas, primer atributo) todos los
formularios POST; los GET (filtro de la bandeja) llevan `method="get"`.

Verificación:
- Rojo (antes de completar algo que falte; si todo ya pasa, el rojo se hace quitando temporalmente `can:` de `…/tomar`
  en una copia y restaurándolo, y se deja constancia en el commit): `bash $S/verificar.sh rl-l5-3 4 --rojo 'vendor/bin/pest tests/Feature/RutasTest.php'`
- Verde: `bash $S/verificar.sh rl-l5-3 4 'vendor/bin/pest && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && grep -q "arcop.solicitudes.suprimir.aplicar" README.md'`

Criterios: 14 rutas, 14 × 2 casos de permisos, 8 de aislamiento y el de CSRF verdes; suite completa verde.

Commit: `git commit --only -- tests/Feature/RutasTest.php README.md -m "Prueba de separación de funciones, aislamiento y CSRF sobre las 14 rutas del panel"`

## Verificación final

`bash $S/verificar.sh rl-l5-3 final 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && ! grep -rniE "(^|[^[:alpha:]])muni|graneros|vecino" src tests resources config routes database README.md && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

Salida 0: Pint limpio, PHPStan nivel 8 sin errores, suite verde, sin hallazgos ALTO.

## Fuera de alcance

- Cualquier archivo de `../hefesto-laravel-shared`: si su API no calza con el Diagnóstico (nombres de clases de
  `Ciclo\*`, firmas de `Supresiones`/`ResultadoDeSupresion`), detente y anótalo; no lo adaptes por tu cuenta.
- Filament, Livewire, JavaScript, modales: no se agregan.
- Push, PR, tags, versión y el cambio del repositorio `path` a VCS: el arquitecto.
- Leer otras versiones del panel o del compartido: prohibido (sala limpia).

PLAN_LISTO
