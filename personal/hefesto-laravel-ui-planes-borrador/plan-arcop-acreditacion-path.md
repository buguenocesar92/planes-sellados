# arcop-acreditacion-path — el documento de acreditación solo puede ser el que se subió en ese formulario

Hallazgo **S3** de la auditoría `~/Dev/reports/personal/auditoria-hefesto-hefesto-laravel-ui-20261201.md` (l. 147-167).
Repo `hefesto-laravel-ui`, rama `feature/claude-arcop-acreditacion-path` (worktree propio desde `origin/develop`).
Zona sensible (subida de archivos + evidencia Ley 21.719): revisión provisional hasta que confirme otra casa;
lanzar con `ARQ_REPLAN_AUTO=0`.

Versiones leídas (no asumidas): `composer.json` pide `filament/filament ^5.12.2` (y `conflict <5.12.2`); el vendor
instalado trae `filament/forms v5.12.4`, `livewire/livewire v4.4.10`, `hefesto/laravel-shared v0.2.0`, Pest 4,
Testbench 11.

## Diagnóstico

**El campo** — `src/Filament/Privacidad/SolicitudResource.php:199-218`: `FileUpload::make('acreditacion_path')`,
disco `self::discoEvidencia()` (`:256-270`, lee `privacidad.disco_evidencia` y truena si está en blanco), directorio
`'acreditaciones'` (`:203`), `visibility('private')` (`:207`), tipos `application/pdf, image/jpeg, image/png,
image/webp` (`:211`), `maxSize(10240)` (`:212`), `downloadable()` (`:215`), visible y obligatorio solo si el
solicitante no es el titular (`:216-217`). **No llama a `preventFilePathTampering()`.**

**La API real de Filament 5.12.4** — `vendor/filament/forms/src/Components/BaseFileUpload.php`:

- `:72` `protected bool | Closure $shouldPreventFilePathTampering = false;` → apagado por omisión, también en 5.12.
- `:489-495` `preventFilePathTampering(bool | Closure $condition = true, ?Closure $allowFilePathUsing = null)`.
- `:749-771` con la protección encendida, `getValidationRules()` agrega una regla que rechaza todo valor **string**
  del estado que no esté en `getOriginalFilePaths()` (`:1083-1108`: las rutas que ya tiene el registro; en una página
  de creación no hay registro → lista vacía → **cualquier string se rechaza**) ni lo apruebe `allowFilePathUsing`.
  Los `TemporaryUploadedFile` pasan. Mensaje: `filament-forms::validation.tampered_file_path`
  (`vendor/filament/forms/resources/lang/es/validation.php:10`).
- `:854-860` `removeUploadedFile()` y `:937-955` `getUploadedFiles()` (ambos `#[Exposed]`, invocables desde el
  navegador) también ignoran una ruta no autorizada cuando la protección está encendida.
- `:1014-1022` `saveUploadedFiles()`: un string del estado «se pasa sin cambios»; el propio vendor dice que es
  controlable por el cliente y que la aplicación debe autorizarlo.
- `schemas/src/Concerns/HasState.php:604`: `getState()` valida **antes** de guardar los archivos, así que la regla
  ve el estado crudo del cliente.

**El vector, paso a paso (hoy):**

1. Un funcionario con `create_solicitud` abre «Recibir una solicitud ARCOP», elige solicitante «Apoderado».
2. En vez de subir un archivo, manda una actualización Livewire con
   `data.acreditacion_path = {"x": "consentimientos/<rut-ajeno>.pdf"}` (un string, no una subida).
3. **Lectura:** llamando al método expuesto `getUploadedFiles()` del campo, Filament le devuelve nombre, tamaño, tipo
   y **URL** de ese archivo (`BaseFileUpload.php:177-217`: `temporaryUrl()` si el disco la soporta —S3, o local con
   `serve`—, si no `url()`). Lee un documento ajeno del disco de evidencia.
4. **Escritura:** al enviar, la validación solo mira los `TemporaryUploadedFile` (tipo, tamaño); el string pasa.
   `CreateSolicitud.php:84` → `rutaDeAcreditacion()` (`:109-114`, solo `trim`) → `Solicitudes::registrar()` →
   `acreditacionDe()` (`vendor/hefesto/laravel-shared/src/Privacidad/Solicitudes.php:229-246`, solo exige «no vacía»)
   → se guarda en la fila (`Solicitudes.php:110`).
5. **Borrado:** cuando ese titular se suprime (acción «Suprimir» del panel, `SolicitudResource.php:655` →
   `Supresiones::aplicar()` → `Supresiones.php:301` → `Bitacora::desvincular()`) o lo alcanza la retención
   (`AplicarRetencion.php:354`), `Bitacora::suprimirArchivos()` (`Bitacora.php:581-640`; columnas en `:194-197`;
   `exists` en `:609`, `delete` en `:618`) borra del disco **la ruta que diga la fila**, sin mirar de quién es.
   Se destruye evidencia legal de un tercero. Flysystem bloquea `..`, así que el daño queda dentro del disco de
   evidencia, que es justo donde viven consentimientos, poderes y respuestas.

**Todos los puntos donde se usa la ruta:**

| Punto | Archivo | Qué hace | ¿En este repo? |
|---|---|---|---|
| Campo de subida / vista previa / descarga | `SolicitudResource.php:199-218` | escribe el estado, sirve URL | sí |
| Paso al módulo | `SolicitudResource/Pages/CreateSolicitud.php:84,109-114` | entrega la ruta tal cual | sí |
| Acción «Suprimir» | `SolicitudResource.php:625-694` (llamada en `:655`) | dispara el borrado | sí (el disparo) |
| Guardado | shared `Solicitudes.php:110,229-246` | persiste sin validar forma | no |
| Borrado | shared `Bitacora.php:194-197,313,581-640` | `delete()` de la ruta | no |
| Retención por cron | shared `AplicarRetencion.php:354` | mismo borrado, sin pasar por el panel | no |

No hay más: `grep -rn "acreditacion\|FileUpload::make" src tests` solo da esos archivos y `tests/PanelArcopTest.php:341-390`.
El recurso no tiene página de ver/editar (`getPages()` `:1100-1106`: `index` y `create`), ni columna, ni observer, ni
policy, ni job, ni comando que toque la ruta. La exportación del expediente (`:872-892`) no la incluye.
**Es el único `FileUpload` del paquete.**

**Límite que el plan no puede cerrar desde acá:** el `delete()` y la retención viven en `hefesto-laravel-shared`
(otro repo). Este plan cierra las tres puertas del panel (campo, paso al módulo, disparo de la supresión); el borrado
por retención de una fila ya contaminada sigue abierto hasta que shared valide la ruta en `acreditacionDe()` y en
`suprimirArchivos()`. Queda anotado en `docs/PENDIENTE.md` (Tarea 2) y necesita su propio plan en ese repo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una opción del campo más una función de validación de ruta llamada desde dos puntos; no hay familia de objetos ni variantes que ordenar.

## Tarea 1 — El formulario rechaza rutas que no subió y el paso al módulo vuelve a comprobarlas

**Archivos:** `src/Filament/Privacidad/RutaDeAcreditacion.php` (nuevo),
`src/Filament/Privacidad/SolicitudResource.php`, `src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php`,
`tests/PanelArcopTest.php` (los ayudantes `vecino()`, `funcionario()`, `avisos()`, `campoAcreditacion()` viven ahí;
`tests/ArchivosDePruebaIndependientesTest.php` prohíbe usarlos desde otro archivo), `CHANGELOG.md`.

**Contrato:**

1. `Hefesto\Ui\Filament\Privacidad\RutaDeAcreditacion` (clase `final`, solo estáticos):
   - `public const DIRECTORIO = 'acreditaciones';`
   - `esLegitima(mixed $ruta): bool` — verdadero solo si es string y calza entera con
     `\Aacreditaciones/[A-Za-z0-9][A-Za-z0-9_-]*(\.[A-Za-z0-9]+)?\z` (un solo segmento bajo el directorio). Con eso
     quedan fuera `..`, rutas absolutas, `\`, `:` (otro disco, `C:`, esquemas), subdirectorios, espacios y caracteres
     de control. Usar `\A…\z`, no `^…$` (`$` acepta un salto de línea final).
   - `yaLaUsaOtraFila(string $ruta, ?int $exceptoSolicitudId = null): bool` — busca la ruta exacta con
     `DB::table()` en `privacidad_solicitudes.{respuesta_path,acreditacion_path}` (excluyendo el id dado) y
     `privacidad_consentimientos.{evidencia_path,acreditacion_path}`.
   - `motivoDeRechazo(string $ruta): ?string` — `null` si sirve; si no, una frase en español sin la ruta (puede
     llevar un RUT): no es legítima, **no existe** en el disco `SolicitudResource::discoEvidencia()`, o ya la usa otra fila.
2. `SolicitudResource`: `->directory(RutaDeAcreditacion::DIRECTORIO)` y `->preventFilePathTampering()` en el campo
   (sin `allowFilePathUsing`); `discoEvidencia()` pasa a `public static` (mismo cuerpo y docblock).
3. `CreateSolicitud::rutaDeAcreditacion()`: si la ruta no viene vacía y `motivoDeRechazo()` no es `null`, llama a
   `rechazar('El documento de acreditación no es válido', <motivo>)`. Se evalúa **antes** de `Solicitudes::registrar()`.
4. `CreateSolicitud::rechazar()`: antes de lanzar `Halt`, si el estado trae un documento recién guardado
   (`$this->data['acreditacion_path']` con un string legítimo que ninguna fila usa), lo borra del disco de evidencia
   y deja `$this->data['acreditacion_path'] = []`. Motivo: con la protección encendida, un string que queda en el
   estado tras un rechazo del módulo (cédula que no calza, falta fecha de nacimiento) haría fallar el reintento con
   «ruta no permitida», y el PDF quedaría huérfano en el disco sin fila que lo nombre. El cuerpo del aviso agrega
   «Vuelve a adjuntar el documento.» cuando se borró uno.

**Test (agregar al final de `tests/PanelArcopTest.php`; sumar los `use` que falten):**

```php
// ─── La ruta de la acreditación no la decide el navegador (auditoría 1-dic, S3) ─

use Filament\Support\Exceptions\Halt;
use Hefesto\Ui\Filament\Privacidad\RutaDeAcreditacion;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;

/** El formulario de recepción lleno por un apoderado, sin documento todavía. */
function recepcionPorApoderado(Vecino $vecina, ?string $credencial = null): array
{
    return [
        'titular_id' => $vecina->id,
        'tipo' => TipoDeSolicitud::Supresion->value,
        'detalle' => 'Pide que se borren sus datos.',
        'credencial' => $credencial ?? (string) $vecina->padron,
        'solicitante' => Solicitante::Apoderado->value,
    ];
}

it('el campo de la acreditación tiene encendida la protección contra rutas inyectadas', function () {
    expect(campoAcreditacion()->shouldPreventFilePathTampering())->toBeTrue()
        ->and(campoAcreditacion()->getDirectory())->toBe(RutaDeAcreditacion::DIRECTORIO);
});

it('no acepta una ruta de acreditación que no se subió en este formulario', function () {
    Storage::fake('evidencia')->put('consentimientos/ajeno.pdf', 'consentimiento firmado de otro vecino');
    $vecina = vecino();

    $this->actingAs($this->resolutora);

    livewire(CreateSolicitud::class)
        ->fillForm(recepcionPorApoderado($vecina))
        // El ataque: un string en el estado, no una subida.
        ->set('data.acreditacion_path', ['inyectada' => 'consentimientos/ajeno.pdf'])
        ->call('create')
        ->assertHasFormErrors(['acreditacion_path']);

    expect(Solicitud::count())->toBe(0);
    Storage::disk('evidencia')->assertExists('consentimientos/ajeno.pdf');
});

it('tampoco acepta una ruta inyectada dentro del directorio de acreditaciones', function () {
    // El caso que un filtro por prefijo dejaría pasar: el poder de OTRO vecino.
    Storage::fake('evidencia')->put('acreditaciones/poder-de-otro.pdf', 'mandato ajeno');
    $vecina = vecino();

    $this->actingAs($this->resolutora);

    livewire(CreateSolicitud::class)
        ->fillForm(recepcionPorApoderado($vecina))
        ->set('data.acreditacion_path', ['inyectada' => 'acreditaciones/poder-de-otro.pdf'])
        ->call('create')
        ->assertHasFormErrors(['acreditacion_path']);

    expect(Solicitud::count())->toBe(0);
});

it('no entrega la URL de un documento ajeno a quien inyecta su ruta', function () {
    Storage::fake('evidencia')->put('consentimientos/ajeno.pdf', 'consentimiento firmado de otro vecino');

    $this->actingAs($this->resolutora);

    $pagina = livewire(CreateSolicitud::class)
        ->fillForm(recepcionPorApoderado(vecino()))
        ->set('data.acreditacion_path', ['inyectada' => 'consentimientos/ajeno.pdf'])
        ->instance();

    $campo = collect($pagina->form->getFlatComponents(withHidden: true))
        ->first(fn ($c) => $c instanceof FileUpload && $c->getName() === 'acreditacion_path');

    // `getUploadedFiles()` es #[Exposed]: el navegador lo puede llamar. Hoy
    // devuelve nombre, tamaño, tipo y URL del archivo ajeno.
    expect($campo->getUploadedFiles())->toBe(['inyectada' => null]);
});

it('una subida de verdad se guarda en acreditaciones/ y llega a la fila', function () {
    Storage::fake('evidencia');
    $vecina = vecino();

    $this->actingAs($this->resolutora);

    livewire(CreateSolicitud::class)
        ->fillForm(recepcionPorApoderado($vecina))
        ->set('data.acreditacion_path', [UploadedFile::fake()->createWithContent('poder.pdf', "%PDF-1.4\n%%EOF\n")])
        ->call('create')
        ->assertHasNoFormErrors();

    $ruta = Solicitud::sole()->acreditacion_path;

    expect(RutaDeAcreditacion::esLegitima($ruta))->toBeTrue();
    Storage::disk('evidencia')->assertExists($ruta);
});

it('si el módulo rechaza la recepción, el documento recién subido no queda huérfano y se puede reintentar', function () {
    Storage::fake('evidencia');
    $vecina = vecino();

    $this->actingAs($this->resolutora);

    $pagina = livewire(CreateSolicitud::class)
        // Credencial que el verificador del adoptante no acepta.
        ->fillForm(recepcionPorApoderado($vecina, '00000'))
        ->set('data.acreditacion_path', [UploadedFile::fake()->createWithContent('poder.pdf', "%PDF-1.4\n%%EOF\n")])
        ->call('create');

    expect(Solicitud::count())->toBe(0)
        ->and(Storage::disk('evidencia')->allFiles(RutaDeAcreditacion::DIRECTORIO))->toBe([])
        ->and($pagina->get('data.acreditacion_path'))->toBe([])
        ->and(avisos())->toContain('Vuelve a adjuntar el documento');
});

it('solo es legítima una ruta de un segmento bajo acreditaciones/', function (mixed $ruta, bool $esperado) {
    expect(RutaDeAcreditacion::esLegitima($ruta))->toBe($esperado);
})->with([
    'la que escribe Filament' => ['acreditaciones/9f8a7b6c5d4e3f2a1b0c9f8a7b6c5d4e3f2a1b0c.pdf', true],
    'otro directorio' => ['consentimientos/ajeno.pdf', false],
    'sube de directorio' => ['acreditaciones/../consentimientos/ajeno.pdf', false],
    'dos puntos sueltos' => ['acreditaciones/..', false],
    'absoluta' => ['/etc/passwd', false],
    'absoluta con el prefijo' => ['/acreditaciones/x.pdf', false],
    'subdirectorio' => ['acreditaciones/otro/x.pdf', false],
    'otro disco o esquema' => ['s3://cubo/acreditaciones/x.pdf', false],
    'unidad de Windows' => ['C:\\acreditaciones\\x.pdf', false],
    'barra invertida' => ['acreditaciones\\x.pdf', false],
    'byte nulo' => ["acreditaciones/x.pdf\0.png", false],
    'salto de línea final' => ["acreditaciones/x.pdf\n", false],
    'solo el directorio' => ['acreditaciones/', false],
    'vacía' => ['', false],
    'no es texto' => [['acreditaciones/x.pdf'], false],
    'nula' => [null, false],
]);

it('el paso al módulo rechaza una ruta que no sirve aunque el formulario la dejara pasar', function (string $ruta) {
    // Segunda guardia, independiente de la de Filament: es la que queda si
    // mañana alguien agrega otra vía de entrada (una acción, una importación).
    Storage::fake('evidencia')->put('consentimientos/ajeno.pdf', 'x');
    Storage::disk('evidencia')->put('acreditaciones/usada.pdf', 'x');
    Solicitud::create([
        'sistema' => 'prueba',
        'titular_type' => Vecino::class,
        'titular_id' => vecino()->id,
        'tipo' => TipoDeSolicitud::Acceso,
        'estado' => EstadoDeSolicitud::Recibida,
        'recibida_en' => now(),
        'vence_en' => now()->addDays(30),
        'detalle' => 'De otro vecino.',
        'verificacion_identidad' => ['metodo' => 'padron_presencial', 'evidencia' => []],
        'solicitante' => 'apoderado',
        'acreditacion_path' => 'acreditaciones/usada.pdf',
    ]);
    $antes = Solicitud::count();

    $this->actingAs($this->resolutora);

    $datos = recepcionPorApoderado(vecino()) + ['acreditacion_path' => $ruta];
    $pagina = new CreateSolicitud;

    expect(fn () => (fn () => $this->handleRecordCreation($datos))->call($pagina))->toThrow(Halt::class);

    expect(Solicitud::count())->toBe($antes)
        ->and(avisos())->toContain('El documento de acreditación no es válido');
    Storage::disk('evidencia')->assertExists('consentimientos/ajeno.pdf');
    Storage::disk('evidencia')->assertExists('acreditaciones/usada.pdf');
})->with([
    'fuera del directorio' => ['consentimientos/ajeno.pdf'],
    'no existe en el disco' => ['acreditaciones/no-existe.pdf'],
    'ya la usa otra solicitud' => ['acreditaciones/usada.pdf'],
]);
```

Nota al constructor: las **aserciones** son el contrato. Si la mecánica de la subida falsa no funciona tal cual
(`->set()` con `UploadedFile`, lectura de `$pagina->form`), se ajusta la mecánica y se deja dicho en el commit; no
se relaja ninguna aserción. Si no hay forma, `bloqueo.md`.

**Verificación:**

- Rojo: `bash $S/verificar.sh arcop-acreditacion-path 1 --rojo 'vendor/bin/pest tests/PanelArcopTest.php'` → fallan
  los tests nuevos (clase inexistente, sin error de formulario, URL entregada); los 15 anteriores siguen verdes. (Los `use` del bloque van en la cabecera del archivo, junto a los demás.)
- Verde: `bash $S/verificar.sh arcop-acreditacion-path 1 'vendor/bin/pest tests/PanelArcopTest.php tests/ArchivosDePruebaIndependientesTest.php'` → todo verde.
- `bash $S/verificar.sh arcop-acreditacion-path 1 './vendor/bin/phpstan analyse --memory-limit=2G'` → sin errores.

**Criterios de aceptación:** una ruta inyectada (fuera o dentro de `acreditaciones/`) da error de formulario, no
crea fila y no entrega URL; una subida real sigue funcionando; tras un rechazo del módulo no queda archivo huérfano
y se puede reintentar; el archivo ajeno sembrado sigue en el disco en todos los casos. Confirmar que los tests
detectan el defecto quitando `->preventFilePathTampering()` (deben volver a rojo) y dejarlo dicho en el commit.
`CHANGELOG.md` → `## [Sin publicar]` → `### Seguridad`.

## Tarea 2 — «Suprimir» no dispara el borrado si una fila del titular apunta a un documento que no es suyo

**Archivos:** `src/Filament/Privacidad/RutaDeAcreditacion.php`, `src/Filament/Privacidad/SolicitudResource.php`,
`tests/PanelArcopTest.php`, `docs/PENDIENTE.md`, `README.md` (sección «Panel ARCOP», l. 302), `CHANGELOG.md`.

Puede haber filas contaminadas desde antes del arreglo, y `Solicitudes::registrar()` es público: el adoptante puede
escribir por otra vía. `Bitacora::desvincular()` barre **todas** las solicitudes del titular, no solo la que se
resuelve, así que la comprobación es por titular.

**Contrato:**

1. `RutaDeAcreditacion::sospechosasDe(Solicitud $solicitud): array` (`list<int>`) — ids de las filas de
   `privacidad_solicitudes` del mismo titular (`titular_type` + `titular_id`) con `acreditacion_path` no nulo que
   (a) no es legítima según `esLegitima()`, o (b) `yaLaUsaOtraFila()` (excluyéndose a sí misma). Lista vacía = se
   puede suprimir. No toca el disco ni escribe nada.
2. `SolicitudResource::accionSuprimir()`: lo primero dentro del `->action()`, antes de `Supresiones::aplicar()`
   (`:655`): si `sospechosasDe($record)` no es vacía, `Log::warning('arcop.acreditacion_sospechosa',
   ['solicitud_ids' => …])` (solo ids: ni rutas ni datos del titular) y
   `avisarNegativa('La supresión se detuvo: hay un documento que no corresponde a esta solicitud', …)`. El cuerpo
   dice, en lenguaje simple: que la solicitud N (ids) apunta a un documento que no fue subido en su recepción o que
   comparte con otra; que suprimir lo borraría; que **no se destruyó nada y la solicitud sigue como estaba**; y que
   hay que avisar a informática para corregir la referencia antes de reintentar. No muestra la ruta.
3. `docs/PENDIENTE.md`: entrada con dueño — «`hefesto-laravel-shared`: `Solicitudes::acreditacionDe()` y
   `Consentimientos` no validan la forma de la ruta, y `Bitacora::suprimirArchivos()` borra lo que diga la fila. La
   retención por cron no pasa por el panel: una fila ya contaminada sigue pudiendo borrar un archivo ajeno por esa
   vía hasta que shared lo cierre. Además: revisar en cada adoptante las filas existentes con
   `acreditacion_path` fuera de `acreditaciones/` o repetido.» `README.md`: dos líneas en «Panel ARCOP» — el
   documento se guarda en `acreditaciones/` del disco `PRIVACIDAD_DISCO_EVIDENCIA`, y el adoptante que registre
   solicitudes por otra vía debe usar ese mismo directorio o «Suprimir» se detendrá.

**Test (agregar a `tests/PanelArcopTest.php`):**

```php
// ─── Una fila ya contaminada no puede borrar el documento de otro ───────────

/** Una solicitud de supresión escrita sin pasar por el formulario (fila previa al arreglo, u otra vía). */
function supresionConAcreditacion(Vecino $titular, ?string $ruta): Solicitud
{
    return Solicitud::create([
        'sistema' => 'prueba',
        'titular_type' => Vecino::class,
        'titular_id' => $titular->id,
        'tipo' => TipoDeSolicitud::Supresion,
        'estado' => EstadoDeSolicitud::Recibida,
        'recibida_en' => now(),
        'vence_en' => now()->addDays(30),
        'detalle' => 'Pide que se borren sus datos.',
        'verificacion_identidad' => ['metodo' => 'padron_presencial', 'evidencia' => []],
        'solicitante' => $ruta === null ? 'titular' : 'apoderado',
        'acreditacion_path' => $ruta,
    ]);
}

it('suprimir se detiene si la solicitud apunta a un documento fuera de acreditaciones/', function () {
    Storage::fake('evidencia')->put('consentimientos/ajeno.pdf', 'consentimiento firmado de otro vecino');
    $contaminada = supresionConAcreditacion(vecino(), 'consentimientos/ajeno.pdf');

    expect(RutaDeAcreditacion::sospechosasDe($contaminada))->toBe([$contaminada->id]);

    $this->actingAs($this->resolutora);

    livewire(ListSolicitudes::class)
        ->callAction(TestAction::make('suprimir')->table($contaminada), [
            'fundamento' => 'Se acoge la supresión.',
        ]);

    $pantalla = avisos();

    expect($pantalla)->toContain('La supresión se detuvo')
        ->and($pantalla)->toContain('no se destruyó nada')
        // La ruta puede llevar un RUT: no se muestra.
        ->and($pantalla)->not->toContain('consentimientos/ajeno.pdf')
        // El módulo ni siquiera la tomó.
        ->and($contaminada->refresh()->estado)->toBe(EstadoDeSolicitud::Recibida)
        ->and($contaminada->acreditacion_path)->toBe('consentimientos/ajeno.pdf');

    Storage::disk('evidencia')->assertExists('consentimientos/ajeno.pdf');
});

it('suprimir se detiene si el documento es el de la solicitud de otro vecino', function () {
    Storage::fake('evidencia')->put('acreditaciones/poder-de-otro.pdf', 'mandato ajeno');
    $legitima = supresionConAcreditacion(vecino(), 'acreditaciones/poder-de-otro.pdf');
    $contaminada = supresionConAcreditacion(vecino(), 'acreditaciones/poder-de-otro.pdf');

    $this->actingAs($this->resolutora);

    livewire(ListSolicitudes::class)
        ->callAction(TestAction::make('suprimir')->table($contaminada), [
            'fundamento' => 'Se acoge la supresión.',
        ]);

    expect(avisos())->toContain('La supresión se detuvo')
        ->and($contaminada->refresh()->estado)->toBe(EstadoDeSolicitud::Recibida)
        ->and($legitima->refresh()->acreditacion_path)->toBe('acreditaciones/poder-de-otro.pdf');

    Storage::disk('evidencia')->assertExists('acreditaciones/poder-de-otro.pdf');
});

it('la comprobación mira todas las solicitudes del titular, no solo la que se resuelve', function () {
    // El barrido del módulo borra los documentos de TODAS sus filas.
    Storage::fake('evidencia');
    $vecina = vecino();
    $limpia = supresionConAcreditacion($vecina, null);
    $vieja = supresionConAcreditacion($vecina, 'consentimientos/ajeno.pdf');

    expect(RutaDeAcreditacion::sospechosasDe($limpia))->toBe([$vieja->id]);
});

it('una solicitud con su propio documento, o sin documento, no es sospechosa', function () {
    Storage::fake('evidencia');

    expect(RutaDeAcreditacion::sospechosasDe(supresionConAcreditacion(vecino(), 'acreditaciones/propio.pdf')))->toBe([])
        ->and(RutaDeAcreditacion::sospechosasDe(supresionConAcreditacion(vecino(), null)))->toBe([]);
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh arcop-acreditacion-path 2 --rojo 'vendor/bin/pest tests/PanelArcopTest.php'` → fallan
  los cuatro nuevos (método inexistente; el aviso es el del módulo, no «La supresión se detuvo»).
- Verde: `bash $S/verificar.sh arcop-acreditacion-path 2 'vendor/bin/pest tests/PanelArcopTest.php tests/ArchivosDePruebaIndependientesTest.php'` → todo verde.
- `bash $S/verificar.sh arcop-acreditacion-path 2 './vendor/bin/phpstan analyse --memory-limit=2G'` → sin errores.

**Criterios de aceptación:** con una fila contaminada, «Suprimir» no llama al módulo, la solicitud no cambia de
estado, el archivo ajeno sigue en el disco y el aviso no muestra la ruta; una fila sana no se ve afectada;
`docs/PENDIENTE.md` nombra el hueco de shared. `CHANGELOG.md` → `### Seguridad`.

## Verificación final

Por `verificar.sh arcop-acreditacion-path final`; lo pesado con `~/bin/carga-segura <nombre> --`, un trabajo a la
vez y sin tocar `CARGA_MAX_TRABAJOS`:

- `bash $S/verificar.sh arcop-acreditacion-path final '~/bin/carga-segura arcop-acred-pest -- vendor/bin/pest --compact'` → 0 fallos.
- `bash $S/verificar.sh arcop-acreditacion-path final './vendor/bin/phpstan analyse --memory-limit=2G'` → sin errores.
- `bash $S/verificar.sh arcop-acreditacion-path final 'vendor/bin/pint --test'` → limpio.
- `bash $S/verificar.sh arcop-acreditacion-path final 'red-team-fuzzer .'` → sin hallazgo alto.
- `bash $S/verificar.sh arcop-acreditacion-path final 'universal-pattern-detector --with-semgrep .'` → sin hallazgo alto.

Sin navegador: no cambia ninguna vista ni estilo (el mensaje de error lo pinta Filament con su propio campo).

## Fuera de alcance

- `hefesto-laravel-shared` (`Solicitudes::acreditacionDe()`, `Consentimientos`, `Bitacora::suprimirArchivos()`,
  `AplicarRetencion`): es otro repo y otro plan. Tampoco se toca `vendor/`.
- Limpiar o corregir filas ya contaminadas en los adoptantes; `respuesta_path` y las rutas de consentimientos
  (este panel no las escribe).
- Migraciones: ninguna. No hace falta columna nueva ni índice.
- Mostrar o descargar la acreditación de una solicitud ya recibida (hoy no existe esa pantalla; no se crea).
- `tests/EstilosEnLineaGuardaTest.php`, `src/Support/CssSeguro.php`, los componentes Blade del kit, `.githooks/`,
  `.env`, la skill del arquitecto y sus scripts: no se tocan.
- Sin push, sin PR, sin merge. Commits locales por tarea con `git commit --only -- <rutas>`, mensajes en español con
  el porqué, sin atribución a ninguna IA.

## Prohibiciones del entorno (regla fija desde el 1-dic)

- Motor de pruebas fijo: Pest con Testbench y SQLite en memoria (`tests/TestCase.php:76-79`). No se usa MariaDB,
  Postgres ni ningún servicio externo, ni se cambia esa configuración.
- Prohibido usar `docker` o `podman` de cualquier forma, e inspeccionar contenedores, procesos o servicios ajenos
  (`docker inspect`, `ps e`, `/proc/*/environ`, `systemctl show-environment` y similares).
- Prohibido leer el entorno, archivos `.env`, credenciales o llaves de otros repos, servicios o usuarios.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- Si alguna verificación del plan pareciera exigir algo de lo anterior, se escribe `bloqueo.md` con el motivo y no se
  sigue con esa tarea.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO
