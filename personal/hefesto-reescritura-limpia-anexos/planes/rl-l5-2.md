# Plan rl-l5-2: panel ARCOP limpio, parte 2 (recepción sin enumeración y acreditación segura)

Repositorio: `/tmp/ai-worktrees/limpio/hefesto-laravel-arcop-panel`, sobre lo que dejó `rl-l5-1` (esqueleto, permisos,
bandeja, ficha, TestCase, fixtures `Funcionario`, `PersonaDePrueba`, `BuscadorDePrueba`, `VerificadorDePrueba` y los
helpers `funcionario()`, `persona()`, `registrarSolicitud()` de `tests/Pest.php`). Sala limpia: no se consulta ninguna
versión anterior del panel ni del paquete compartido.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Diagnóstico

- `routes/arcop.php` (de `rl-l5-1`) solo tiene la bandeja y la ficha; falta la recepción (contrato del panel, rutas 2-5):
  1. `GET  privacidad/solicitudes/recibir` — `arcop.solicitudes.buscar` — `can:arcop.recibir`. Muestra el buscador y,
     si hay búsqueda en la sesión, sus resultados. Un `?q=` en la URL se ignora (no busca ni registra).
  2. `POST privacidad/solicitudes/recibir` — `arcop.solicitudes.buscar.ejecutar` — `can:arcop.recibir`,
     `throttle:arcop-buscador`. Busca (campo `q`), guarda en sesión y redirige (PRG) al GET sin query string.
  3. `GET  privacidad/solicitudes/recibir/{referencia}` (`[0-9a-f]{32}`) — `arcop.solicitudes.formulario` —
     `can:arcop.recibir`, `throttle:arcop-titular` (cubeta aparte). Formulario de recepción de un titular.
  4. `POST privacidad/solicitudes` — `arcop.solicitudes.store` — `can:arcop.recibir`. Registra la solicitud.
  Estas cuatro rutas se declaran ANTES de `solicitudes/{solicitudArcop}` (si no, «recibir» se tomaría por un id).
- Garantías que se exigen (Ley 21.719 y no enumeración del padrón): el término de búsqueda nunca viaja en la URL ni
  se guarda en la bitácora; mínimo `buscador.minimo_caracteres`; tope `buscador.maximo_resultados`; el titular se
  referencia con un valor opaco de 32 hex emitido a ESTA sesión (nunca su clave); referencia inventada, ajena,
  consumida o de un titular que ya no existe ⇒ 404; al registrar se olvidan referencias y resultados.
- API del compartido que se usa (firmas): `BuscaTitulares::buscar(string): array` (clave ⇒ etiqueta) y
  `::encontrar(int|string): (Model&TitularDeDatos)|null`; `VerificadorIdentidad::verificar(array $contexto): ResultadoVerificacion`
  con `titular`, `credencial`, `funcionario_id`; `Solicitudes::registrar(Model&TitularDeDatos, TipoDeSolicitud, string $detalle, ResultadoVerificacion, Solicitante = Titular, ?string $acreditacionPath = null): Solicitud`,
  que valida TODO antes de escribir y lanza subclases de `Hefesto\Shared\Privacidad\SolicitudRechazada` (identidad no
  verificada, edad no acreditada, representación requerida o no acreditada); `RegistroDeEvidencia::registrar(string, array = [], ?Model = null): void`;
  `EtiquetaDeTitular::de(?TitularDeDatos): ?string`; enums `TipoDeSolicitud`, `Solicitante` con `etiqueta()`.
- Bitácora que escribe el panel: `arcop.titulares.buscados` (`datos = ['largo_del_termino' => int, 'resultados' => int]`,
  sin el término) y `arcop.titular.consultado` (`datos = []`, titular en el morph). Ni la clave ni el documento van en `datos`.

## Patrones de diseño (Refactoring Guru)

**No.** La recepción es un flujo lineal de tres pasos sobre servicios del compartido; la única pieza nueva
(referencias de sesión) es una clase pequeña sin variantes.

## Tarea 1: buscador con PRG, referencias opacas y paso 2

Archivos:
- `src/Recepcion/ReferenciasDeSesion.php`: `final class ReferenciasDeSesion` (constructor recibe
  `Illuminate\Contracts\Session\Session`), clave de sesión `arcop.recepcion`:
  - `/** @param array<int|string, string> $resultados */ public function guardar(array $resultados): void` — para cada
    clave ⇒ `bin2hex(random_bytes(16))`; guarda `['referencias' => [ref => clave], 'etiquetas' => [ref => etiqueta]]`.
  - `/** @return array<string, string> */ public function etiquetas(): array`.
  - `public function clave(string $referencia): int|string|null` — `null` si no existe en ESTA sesión.
  - `public function olvidar(): void`.
- `src/Adopcion.php`: `final class Adopcion` con `buscador(): BuscaTitulares`, `verificador(): VerificadorIdentidad`
  (resuelven del contenedor; si el adoptante no enlazó, el binding del provider ya lanza `AdoptanteIncompleto`) y
  `discoDeEvidencia(): string` — `config('privacidad.disco_evidencia')`; si no es string o queda vacío tras `trim` ⇒
  `throw AdoptanteIncompleto::sinDiscoDeEvidencia()`.
- `src/Http/Controllers/RecepcionController.php` (`final`):
  - `buscador(ReferenciasDeSesion $refs, Adopcion $adopcion): View` — vista `arcop-panel::solicitudes.buscar` con `$refs->etiquetas()`
    (NUNCA lee `request('q')`).
  - `buscar(Request $r, ReferenciasDeSesion $refs, Adopcion $adopcion, RegistroDeEvidencia $evidencia): RedirectResponse` —
    valida `q` como `['required', 'string', 'max:100']`; `$termino = trim($q)`; si `mb_strlen($termino) < config('arcop-panel.buscador.minimo_caracteres')`
    ⇒ `$refs->olvidar()` y `redirect()->route('arcop.solicitudes.buscar')->withErrors(['q' => 'Escribe al menos '.$min.' caracteres para buscar.'])`.
    Si no: `array_slice($adopcion->buscador()->buscar($termino), 0, $max, true)`, `$refs->guardar(...)`,
    `$evidencia->registrar('arcop.titulares.buscados', ['largo_del_termino' => mb_strlen($termino), 'resultados' => count($resultados)])`,
    redirect a `route('arcop.solicitudes.buscar')`.
  - `formulario(string $referencia, ReferenciasDeSesion $refs, Adopcion $adopcion, RegistroDeEvidencia $evidencia): View` —
    `$clave = $refs->clave($referencia) ?? abort(404)`; `$titular = $adopcion->buscador()->encontrar($clave) ?? abort(404)`;
    `$evidencia->registrar('arcop.titular.consultado', [], $titular)`; vista `arcop-panel::solicitudes.recibir` con
    `referencia`, `etiqueta` (`EtiquetaDeTitular::de($titular)`), los tipos (`TipoDeSolicitud::cases()`), los
    solicitantes (`Solicitante::cases()`), `config('arcop-panel.credencial')` y, si `ayuda_del_adoptante.texto` y
    `.ruta` están declarados y `Route::has($ruta)`, el enlace `route($ruta, $clave)`.
- `routes/arcop.php`: las rutas 1-3 de arriba (la 4 llega en la Tarea 2), antes de la ficha. La 3 con
  `->where('referencia', '[0-9a-f]{32}')`.
- `resources/views/solicitudes/buscar.blade.php`: `<h1>Recibir una solicitud</h1>`, avisos, formulario POST con `@csrf`
  a `arcop.solicitudes.buscar.ejecutar`: `<label for="q">Nombre o documento de la persona</label>`,
  `<input id="q" name="q" type="search" required aria-describedby="q-ayuda…">` (SIN `autofocus`), ayuda
  `<p id="q-ayuda">{{ $comoSeBusca }}</p>` (el controlador `buscador()` pasa `$adopcion->buscador()->comoSeBusca()`;
  inyectar `Adopcion` también ahí); error con el patrón de accesibilidad (ver abajo); lista de resultados
  `<ul class="arcop-resultados">` con `<a href="{{ route('arcop.solicitudes.formulario', $ref) }}">{{ $etiqueta }}</a>`;
  si la búsqueda no trajo nada, «No encontramos a nadie con ese dato.».
- `resources/views/solicitudes/recibir.blade.php` (el formulario lo completa la Tarea 2): `<h1>Recibir la solicitud de {{ $etiqueta }}</h1>`,
  y el enlace de ayuda del adoptante si corresponde.
- **Patrón de accesibilidad de campos** (todas las vistas de formulario): cada campo `X` con ayuda tiene
  `<p id="X-ayuda">`; si hay error: el control lleva `aria-invalid="true"` y `aria-describedby="X-ayuda X-error"`
  (exactamente, con un espacio), y el mensaje va en `<p id="X-error" class="arcop-error-campo">`. Sin error:
  `aria-describedby="X-ayuda"` y sin `aria-invalid`. Crear `resources/views/partes/error.blade.php` que recibe `$campo` y pinta el `<p id="…-error">`.

Agregar a `tests/Pest.php` (la usan los archivos de esta y de la próxima tarea):
```php
function referenciaDe(string $termino = 'Rocío'): string
{
    test()->post('/privacidad/solicitudes/recibir', ['q' => $termino])->assertRedirect('/privacidad/solicitudes/recibir');
    $html = test()->get('/privacidad/solicitudes/recibir')->assertOk()->getContent();
    preg_match('#/privacidad/solicitudes/recibir/([0-9a-f]{32})"#', (string) $html, $m);
    expect($m)->toHaveKey(1);

    return $m[1];
}
```

Test `tests/Feature/BuscadorTest.php`:
```php
<?php

use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;

it('busca por POST y muestra los resultados tras redirigir sin query string', function () {
    persona();
    $this->actingAs(funcionario());

    $this->post('/privacidad/solicitudes/recibir', ['q' => 'Rocío'])->assertRedirect('/privacidad/solicitudes/recibir');
    $this->get('/privacidad/solicitudes/recibir')->assertOk()->assertSee('Rocío Fuentes Lagos');
});

it('exige el mínimo de caracteres', function () {
    persona();
    $this->actingAs(funcionario());

    $this->post('/privacidad/solicitudes/recibir', ['q' => 'Ro'])->assertSessionHasErrors('q');
    $this->get('/privacidad/solicitudes/recibir')->assertOk()
        ->assertSee('al menos 3 caracteres')
        ->assertDontSee('Rocío Fuentes Lagos');
});

it('registra cada búsqueda sin guardar el término', function () {
    persona();
    $this->actingAs(funcionario());
    $this->post('/privacidad/solicitudes/recibir', ['q' => 'Rocío']);

    $entrada = EntradaBitacora::query()->where('evento', 'arcop.titulares.buscados')->sole();
    expect(json_encode($entrada->datos))->not->toContain('Roc');
    expect($entrada->datos['resultados'])->toBe(1);
});

it('ignora un término que llegue por la URL', function () {
    persona();
    $this->actingAs(funcionario())->get('/privacidad/solicitudes/recibir?q=Rocío')->assertOk()
        ->assertDontSee('Rocío Fuentes Lagos');

    expect(EntradaBitacora::query()->where('evento', 'arcop.titulares.buscados')->count())->toBe(0);
});

it('frena la búsqueda número 21 del minuto', function () {
    persona();
    $this->actingAs(funcionario());
    foreach (range(1, 20) as $i) {
        $this->post('/privacidad/solicitudes/recibir', ['q' => 'Rocío'])->assertRedirect();
    }

    $this->post('/privacidad/solicitudes/recibir', ['q' => 'Rocío'])->assertStatus(429);
});

it('corta los resultados en el máximo configurado', function () {
    config(['arcop-panel.buscador.maximo_resultados' => 2]);
    persona(['nombre' => 'Rocío Uno']);
    persona(['nombre' => 'Rocío Dos']);
    persona(['nombre' => 'Rocío Tres']);
    $this->actingAs(funcionario());
    $this->post('/privacidad/solicitudes/recibir', ['q' => 'Rocío']);

    $html = (string) $this->get('/privacidad/solicitudes/recibir')->getContent();
    expect(preg_match_all('#/privacidad/solicitudes/recibir/[0-9a-f]{32}"#', $html))->toBe(2);
});

it('enlaza al titular con una referencia opaca y nunca con su clave', function () {
    $p = persona();
    $this->actingAs(funcionario());
    referenciaDe();

    $html = (string) $this->get('/privacidad/solicitudes/recibir')->getContent();
    expect($html)->not->toContain('/privacidad/solicitudes/recibir/'.$p->getKey().'"');
    $this->get('/privacidad/solicitudes/recibir/'.$p->getKey())->assertNotFound();
});

it('rechaza referencias inventadas o de otra sesión', function () {
    persona();
    $this->actingAs(funcionario());
    $ref = referenciaDe();

    $this->get('/privacidad/solicitudes/recibir/'.str_repeat('a', 32))->assertNotFound();

    $this->flushSession();
    $this->actingAs(funcionario())->get('/privacidad/solicitudes/recibir/'.$ref)->assertNotFound();
});

it('abre el paso 2 con su referencia y lo deja en la bitácora sin clave ni documento', function () {
    $p = persona();
    $f = funcionario();
    $this->actingAs($f);
    $ref = referenciaDe();

    $this->get('/privacidad/solicitudes/recibir/'.$ref)->assertOk()->assertSee('Rocío Fuentes Lagos');

    $entrada = EntradaBitacora::query()->where('evento', 'arcop.titular.consultado')->sole();
    expect($entrada->titular_id)->toEqual($p->getKey());
    expect($entrada->user_id)->toEqual($f->getKey());
    expect($entrada->datos)->toBe([]);
    expect(json_encode($entrada->datos))->not->toContain('11.111.111-1');
});

it('tiene su propio freno en el paso 2 sin gastar los intentos del buscador', function () {
    persona();
    $this->actingAs(funcionario());
    $ref = referenciaDe();
    foreach (range(1, 20) as $i) {
        $this->get('/privacidad/solicitudes/recibir/'.$ref)->assertOk();
    }

    $this->get('/privacidad/solicitudes/recibir/'.$ref)->assertStatus(429);
    $this->post('/privacidad/solicitudes/recibir', ['q' => 'Rocío'])->assertRedirect();
});

it('da 404 si el titular desapareció después de la búsqueda', function () {
    $p = persona();
    $this->actingAs(funcionario());
    $ref = referenciaDe();
    $p->delete();

    $this->get('/privacidad/solicitudes/recibir/'.$ref)->assertNotFound();
});

it('ofrece el enlace de ayuda del adoptante solo si lo declaró', function () {
    $p = persona();
    $this->actingAs(funcionario());
    $ref = referenciaDe();
    $this->get('/privacidad/solicitudes/recibir/'.$ref)->assertDontSee('/personas/', false);

    config(['arcop-panel.ayuda_del_adoptante' => ['texto' => 'Ver la ficha en el sistema', 'ruta' => 'adoptante.personas.show']]);
    $this->get('/privacidad/solicitudes/recibir/'.$ref)->assertOk()
        ->assertSee('Ver la ficha en el sistema')
        ->assertSee(route('adoptante.personas.show', $p->getKey()), false);
});

it('no usa autofocus en el buscador', function () {
    $this->actingAs(funcionario())->get('/privacidad/solicitudes/recibir')->assertOk()->assertDontSee('autofocus', false);
});
```

Verificación:
- Rojo: `bash $S/verificar.sh rl-l5-2 1 --rojo 'vendor/bin/pest tests/Feature/BuscadorTest.php'`
- Verde: `bash $S/verificar.sh rl-l5-2 1 'vendor/bin/pest && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`

Criterios: 13 casos verdes; el término no aparece en ninguna URL ni en la bitácora.

Commit: `git commit --only -- src routes resources tests -m "Recepción ARCOP: buscador por POST con PRG, referencias opacas por sesión y frenos separados"`

## Tarea 2: registro de la solicitud y acreditación segura

Archivos:
- `routes/arcop.php`: `Route::post('solicitudes', [RecepcionController::class, 'store'])->middleware('can:'.Permisos::RECIBIR)->name('solicitudes.store');`
- `RecepcionController::store(Request $r, ReferenciasDeSesion $refs, Adopcion $adopcion, Solicitudes $solicitudes): RedirectResponse`:
  1. Validar (solo estos campos; `titular_id` y `acreditacion_path` que mande el cliente se ignoran):
     ```php
     'titular' => ['required', 'string', 'regex:/^[0-9a-f]{32}$/'],
     'tipo' => ['required', Rule::enum(TipoDeSolicitud::class)],
     'solicitante' => ['required', Rule::enum(Solicitante::class)],
     'detalle' => ['required', 'string', 'min:10', 'max:5000'],
     'credencial' => ['required', 'string', 'max:255'],
     'acreditacion' => ['nullable', 'file', 'max:10240', 'mimetypes:application/pdf,image/jpeg,image/png,image/webp'],
     ```
     Mensajes en castellano (p. ej. `detalle.min` ⇒ «Describe la solicitud con al menos 10 caracteres.»).
  2. `$clave = $refs->clave($datos['titular'])`; `null` ⇒ volver con error `titular` «La persona ya no está disponible: búscala de nuevo.».
     `$titular = $adopcion->buscador()->encontrar($clave)`; `null` ⇒ mismo error.
  3. Si viene archivo: `$disco = $adopcion->discoDeEvidencia()` (lanza `AdoptanteIncompleto` sin disco, antes de crear
     nada) y `$ruta = $archivo->storeAs('acreditaciones', Str::random(40).'.'.$archivo->extension(), $disco)` (nombre
     opaco, nunca el original).
  4. `try { $verificacion = $adopcion->verificador()->verificar(['titular' => $titular, 'credencial' => $datos['credencial'], 'funcionario_id' => auth()->id()]);
     $solicitud = $solicitudes->registrar($titular, TipoDeSolicitud::from(...), $datos['detalle'], $verificacion, Solicitante::from(...), $ruta); }`
     `catch (SolicitudRechazada $e) {` borrar `$ruta` del disco si se guardó; `return back()->withErrors(['modulo' => $e->getMessage()])->withInput($r->except('acreditacion', 'credencial')); }`
     `catch (\Throwable $e) {` borrar `$ruta` si se guardó; `throw $e; }`.
  5. Éxito: `$refs->olvidar()`; `redirect()->route('arcop.solicitudes.show', $solicitud)->with('arcop.aviso', 'Solicitud registrada. Vence el '.$solicitud->vence_en->format('d-m-Y').'.')`.
- `resources/views/solicitudes/recibir.blade.php`: formulario POST `multipart/form-data` con `@csrf` a
  `arcop.solicitudes.store`: hidden `titular` (= referencia), `<fieldset><legend>Derecho que ejerce</legend>` con
  radios de `tipo` (etiqueta del enum), `<fieldset><legend>Quién la presenta</legend>` con radios de `solicitante`,
  `<textarea id="detalle" name="detalle">` con `<p id="detalle-ayuda">Qué pide la persona, con sus palabras.</p>`,
  `<input id="credencial">` con la etiqueta y ayuda de `config('arcop-panel.credencial')` (`credencial-ayuda`),
  `<input id="acreditacion" type="file" accept="application/pdf,image/jpeg,image/png,image/webp">` con ayuda «Obligatorio
  si la presenta un apoderado o un representante legal. PDF o imagen, hasta 10 MB.», todos con el patrón de
  accesibilidad de la Tarea 1, y `@include('arcop-panel::partes.avisos')` arriba (muestra el error `modulo`).
  Botón «Registrar la solicitud».

Tests `tests/Feature/RegistroTest.php`:
```php
<?php

use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\Modelos\Solicitud;

function formularioValido(string $ref, array $cambios = []): array
{
    return array_merge([
        'titular' => $ref,
        'tipo' => 'acceso',
        'solicitante' => 'titular',
        'detalle' => 'Quiere saber qué datos suyos guarda el sistema.',
        'credencial' => '11.111.111-1',
    ], $cambios);
}

it('registra la solicitud de la persona referenciada', function () {
    $p = persona();
    $f = funcionario();
    $this->actingAs($f);
    $ref = referenciaDe();

    $this->post('/privacidad/solicitudes', formularioValido($ref))->assertRedirect();

    $s = Solicitud::query()->sole();
    expect($s->sistema)->toBe('hefesto-pruebas');
    expect($s->estado)->toBe(EstadoDeSolicitud::Recibida);
    expect($s->getAttribute('user_registro_id'))->toEqual($f->getKey());
    expect($s->titular_id)->toEqual($p->getKey());
    expect($s->vence_en->toDateString())->toBe(now()->addDays(30)->toDateString());
});

it('olvida la búsqueda y la referencia al registrar', function () {
    persona();
    $this->actingAs(funcionario());
    $ref = referenciaDe();
    $this->post('/privacidad/solicitudes', formularioValido($ref))->assertRedirect();

    $this->get('/privacidad/solicitudes/recibir')->assertOk()->assertDontSee('Rocío Fuentes Lagos');
    $this->get('/privacidad/solicitudes/recibir/'.$ref)->assertNotFound();
});

it('no acepta la clave real del titular en lugar de la referencia', function () {
    $p = persona();
    $this->actingAs(funcionario());
    referenciaDe();

    $this->post('/privacidad/solicitudes', formularioValido((string) $p->getKey()))->assertSessionHasErrors('titular');
    expect(Solicitud::query()->count())->toBe(0);
});

it('muestra la negativa del módulo cuando la credencial no corresponde', function () {
    persona();
    $this->actingAs(funcionario());
    $ref = referenciaDe();

    $this->post('/privacidad/solicitudes', formularioValido($ref, ['credencial' => '22.222.222-2']))
        ->assertSessionHasErrors('modulo');
    expect(Solicitud::query()->count())->toBe(0);
});

it('rechaza valores manipulados sin romperse', function (string $campo, string $valor) {
    persona();
    $this->actingAs(funcionario());
    $ref = referenciaDe();

    $this->post('/privacidad/solicitudes', formularioValido($ref, [$campo => $valor]))->assertSessionHasErrors($campo);
    expect(Solicitud::query()->count())->toBe(0);
})->with([
    'tipo' => ['tipo', 'inventado'],
    'solicitante' => ['solicitante', 'marciano'],
]);

it('marca el campo inválido de forma accesible', function () {
    persona();
    $this->actingAs(funcionario());
    $ref = referenciaDe();
    $paso2 = '/privacidad/solicitudes/recibir/'.$ref;

    $this->from($paso2)->post('/privacidad/solicitudes', formularioValido($ref, ['detalle' => 'x']))
        ->assertRedirect($paso2)
        ->assertSessionHasErrors('detalle');

    $this->get($paso2)->assertOk()
        ->assertSee('aria-invalid="true"', false)
        ->assertSee('id="detalle-error"', false)
        ->assertSee('aria-describedby="detalle-ayuda detalle-error"', false);
});

it('ignora una ruta de acreditación escrita por el cliente', function () {
    $p = persona();
    $this->actingAs(funcionario());
    $ref = referenciaDe();

    $this->post('/privacidad/solicitudes', formularioValido($ref, ['acreditacion_path' => '/etc/passwd', 'titular_id' => 999]))
        ->assertRedirect();

    $s = Solicitud::query()->sole();
    expect($s->acreditacion_path)->toBeNull();
    expect($s->titular_id)->toEqual($p->getKey());
});
```

`tests/Feature/AcreditacionTest.php`:
```php
<?php

use Hefesto\Arcop\AdoptanteIncompleto;
use Hefesto\Shared\Privacidad\Modelos\Solicitud;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;

function solicitudDeApoderado(string $ref, ?UploadedFile $archivo, string $credencial = '11.111.111-1'): array
{
    return array_filter([
        'titular' => $ref,
        'tipo' => 'acceso',
        'solicitante' => 'apoderado',
        'detalle' => 'Su apoderado pide una copia de los datos.',
        'credencial' => $credencial,
        'acreditacion' => $archivo,
    ], fn ($v) => $v !== null);
}

it('guarda el poder con un nombre opaco en el disco de evidencia', function () {
    persona();
    $this->actingAs(funcionario());
    $ref = referenciaDe();

    $this->post('/privacidad/solicitudes', solicitudDeApoderado($ref, UploadedFile::fake()->create('mi-poder-notarial.pdf', 20, 'application/pdf')))
        ->assertRedirect();

    $ruta = (string) Solicitud::query()->sole()->acreditacion_path;
    expect($ruta)->toStartWith('acreditaciones/')->not->toContain('poder-notarial');
    Storage::disk('evidencia')->assertExists($ruta);
});

it('un apoderado sin documento no puede presentar la solicitud', function () {
    persona();
    $this->actingAs(funcionario());
    $ref = referenciaDe();

    $this->post('/privacidad/solicitudes', solicitudDeApoderado($ref, null))->assertSessionHasErrors('modulo');
    expect(Solicitud::query()->count())->toBe(0);
});

it('no deja el documento huérfano si el módulo rechaza la solicitud', function () {
    persona();
    $this->actingAs(funcionario());
    $ref = referenciaDe();

    $this->post('/privacidad/solicitudes', solicitudDeApoderado($ref, UploadedFile::fake()->create('poder.pdf', 20, 'application/pdf'), '99.999.999-9'))
        ->assertSessionHasErrors('modulo');

    expect(Solicitud::query()->count())->toBe(0);
    expect(Storage::disk('evidencia')->allFiles())->toBe([]);
});

it('solo acepta PDF o imágenes', function () {
    persona();
    $this->actingAs(funcionario());
    $ref = referenciaDe();

    $this->post('/privacidad/solicitudes', solicitudDeApoderado($ref, UploadedFile::fake()->create('script.sh', 1, 'application/x-sh')))
        ->assertSessionHasErrors('acreditacion');
    expect(Storage::disk('evidencia')->allFiles())->toBe([]);
});

it('sin disco de evidencia declarado avisa al adoptante y no crea nada', function () {
    config(['privacidad.disco_evidencia' => null]);
    persona();
    $this->actingAs(funcionario());
    $ref = referenciaDe();
    $this->withoutExceptionHandling();

    expect(fn () => $this->post('/privacidad/solicitudes', solicitudDeApoderado($ref, UploadedFile::fake()->create('poder.pdf', 20, 'application/pdf'))))
        ->toThrow(AdoptanteIncompleto::class, 'disco');
    expect(Solicitud::query()->count())->toBe(0);
});
```

Verificación:
- Rojo: `bash $S/verificar.sh rl-l5-2 2 --rojo 'vendor/bin/pest tests/Feature/RegistroTest.php tests/Feature/AcreditacionTest.php'`
- Verde: `bash $S/verificar.sh rl-l5-2 2 'vendor/bin/pest && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`

Criterios: los 13 casos nuevos verdes y toda la suite verde; ningún camino deja archivos en el disco de evidencia
cuando no se crea la solicitud; ningún valor manipulado produce 500.

Commit: `git commit --only -- src routes resources tests -m "Registro ARCOP: validación estricta, negativas del módulo como error de formulario y acreditación con nombre opaco"`

## Verificación final

`bash $S/verificar.sh rl-l5-2 final 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && ! grep -rniE "(^|[^[:alpha:]])muni|graneros|vecino" src tests resources config routes database README.md && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

Salida 0: Pint limpio, PHPStan nivel 8 sin errores, suite verde, sin hallazgos ALTO.

## Fuera de alcance

- Tomar, resolver, rectificar, suprimir, expediente y la prueba de las 14 rutas: plan `rl-l5-3`.
- Cualquier archivo de `../hefesto-laravel-shared`: si su API no calza con el Diagnóstico, detente y anótalo.
- Push, PR, tags, versión: el arquitecto. Leer otras versiones del panel o del compartido: prohibido.

PLAN_LISTO
