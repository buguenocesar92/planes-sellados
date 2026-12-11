# Crítica del plan `arcop-acreditacion-path` (hefesto-laravel-ui, 1-dic)

Plan: `/home/cesar/ai-worktrees/hefesto-laravel-ui-arcop-acreditacion/.superpowers/minimax/arcop-acreditacion-path/plan.md`
Código: mismo worktree (HEAD `3100f62`, sin cambios). Solo lectura: no se corrió pest, phpstan ni composer.

## Lo que se comprobó y está bien (no requiere cambios)

- **Diagnóstico de vendor**: `BaseFileUpload.php:72` (apagado por omisión), `:489-495`, `:749-771` (regla), `:1083-1108`
  (`getOriginalFilePaths`, `[]` sin registro), `:177-217` (`getUploadedFile` con `temporaryUrl`/`url`), lang
  `es/validation.php:10`: coinciden. Pequeña deriva sin consecuencias: `removeUploadedFile()` empieza en `:833` (el
  chequeo está en `:849-856`), `getUploadedFiles()` en `:933`, `saveUploadedFiles()` en `:1002` (el comentario citado
  está en `:1013-1018`). Shared: `Bitacora.php:194-197`, `:313`, `:581-640` (`exists` `:609`, `delete` `:618`),
  `Solicitudes.php:110`, `:229-246`, `Supresiones.php:301`, `SolicitudResource.php:199-218`, `:256-270`, `:655`,
  `:1100-1106`, `CreateSolicitud.php:84`, `:109-114`: coinciden.
- **Nombre que genera Filament**: `BaseFileUpload.php:141-143` usa `$file->hashName()` (sin `preserveFilenames`) →
  `Str::random(40)` + `.` + `guessExtension()`; en tests, `TemporaryUploadedFile.php:232-245` toma el hash de los
  metadatos (mismo formato). `FilesystemPathResolver.php:12-35` lo deja como `acreditaciones/<40 alfanum>.<ext>`. La
  regex `\Aacreditaciones/[A-Za-z0-9][A-Za-z0-9_-]*(\.[A-Za-z0-9]+)?\z` lo acepta; sin modificador `u`, rechaza Unicode.
- **Mecánica de los tests**: `->set('data.acreditacion_path', [UploadedFile])` cae en `Testable.php:197` → `upload(...,
  isMultiple: true)` (la página tiene `WithFileUploads` por `InteractsWithSchemas.php:33`); `$pagina->form` lo resuelve
  `ResolvesDynamicLivewireProperties.php:44-57`; `(fn () => $this->handleRecordCreation($datos))->call($pagina)` es
  válido (scope de la clase, `$data` público `= []` en `CreateRecord.php:47`); el disco fake `evidencia` es el que
  devuelve `discoEvidencia()` (`TestCase.php:88`); `campoAcreditacion()` existe (`PanelArcopTest.php:341-352`);
  `TestAction::make('suprimir')->table(...)` aplica a una supresión `Recibida` (`SolicitudResource.php:640-643`) y el
  recurso filtra `sistema = 'prueba'` (`TestCase.php:87`), que es lo que usan las filas sembradas. Rojo/verde de cada
  test simulado: todos fallan sin el arreglo y pasan con el arreglo correcto.
- **Métodos `#[Exposed]`**: solo `deleteUploadedFile`, `removeUploadedFile`, `reorderUploadedFiles`, `getUploadedFiles`
  (`BaseFileUpload.php:808-933`). Sin `deleteUploadedFileUsing` no hay borrado de disco; no es `reorderable`;
  `getUploadedFiles` queda cerrado por la protección (y con él `downloadable()`, que solo arma URL para rutas
  autorizadas). No hay más superficie.
- **Carrera comprobar→registrar**: el string que llega a `rutaDeAcreditacion()` solo puede venir de
  `saveUploadedFiles()` de esa misma petición (nombre aleatorio de 40 caracteres) porque la regla de Filament corta
  cualquier string inyectado en un campo visible; no hay ventana explotable.
- Herramientas de verificación presentes (`vendor/bin/{pest,phpstan,pint}`, `red-team-fuzzer`,
  `universal-pattern-detector`, `~/bin/carga-segura`); PHPStan solo analiza `src` (`phpstan.neon:17-18`).

## Hallazgos

### 1. [BLOQUEANTE] `rechazar()` borraría archivos a partir del estado crudo del navegador

**Evidencia.** El contrato 4 de la Tarea 1 dice que `rechazar()` mira `$this->data['acreditacion_path']` y, si trae
«un string legítimo que ninguna fila usa», lo **borra del disco**. `$this->data` es la propiedad pública de Livewire:
el cliente la escribe a voluntad. La regla anti-manipulación solo corre si el campo es visible: con «Quién ejerce el
derecho» = titular el campo está oculto (`SolicitudResource.php:216`), Filament no lo valida ni lo deshidrata
(`schemas/src/Components/Concerns/HasState.php:59`, `:848-854`), pero `$this->data` conserva lo inyectado.

**Vector.** Solicitante «titular», `data.acreditacion_path = {"x": "acreditaciones/<archivo-sin-fila>.pdf"}`,
credencial que el verificador rechaza → `Solicitudes::registrar()` lanza `IdentidadNoVerificada` →
`rechazar()` → el archivo pasa las dos condiciones (forma legítima, ninguna fila lo nombra) → `delete()`. Lo mismo con
el rechazo «Ese titular ya no está en el registro» (`CreateSolicitud.php:56-61`). Se borran documentos de
`acreditaciones/` sin fila: los huérfanos que dejó el defecto que este plan arregla, los de un adoptante que comparta
disco o cubo con otra base, o el que otro funcionario acaba de guardar y aún no se registra. Es una primitiva de
borrado guiada por el cliente que el propio plan introduce, sin test que la cubra.

Además el contrato describe mal la forma: tras `saveUploadedFiles()` el estado crudo es
`['<uuid>' => 'acreditaciones/…']` (un arreglo), no un string; un constructor que siga la letra no borra nada y el
test «no queda huérfano» lo obliga a improvisar.

**Corrección (texto para el plan, contrato 4):**

> `rechazar()` recibe un tercer parámetro `?string $documentoGuardado = null` y **solo** borra ese valor. Nunca lee
> `$this->data` para decidir qué borrar. `handleRecordCreation()` calcula `$documentoGuardado` desde el `$data`
> deshidratado (el que ya pasó por la validación y por `saveUploadedFiles()`), solo si
> `SolicitudResource::exigeAcreditacion($data['solicitante'])` es verdadero, `esLegitima()` y ninguna fila lo usa, y
> lo pasa a todas las llamadas a `rechazar()` posteriores a la deshidratación. Tras borrarlo, deja
> `$this->data['acreditacion_path'] = []`.

Test que agregar (y comprobar que cae si se vuelve a leer `$this->data`):

```php
it('un rechazo del módulo no borra un archivo que el navegador puso en el estado', function () {
    Storage::fake('evidencia')->put('acreditaciones/huerfano.pdf', 'poder de otro vecino');
    $vecina = vecino();

    $this->actingAs($this->resolutora);

    livewire(CreateSolicitud::class)
        ->fillForm([...recepcionPorApoderado($vecina, '00000'), 'solicitante' => Solicitante::Titular->value])
        ->set('data.acreditacion_path', ['x' => 'acreditaciones/huerfano.pdf'])
        ->call('create');

    expect(Solicitud::count())->toBe(0);
    Storage::disk('evidencia')->assertExists('acreditaciones/huerfano.pdf');
});
```

### 2. [IMPORTANTE] La guardia de «Suprimir» mira una columna de cuatro que borra el barrido

**Evidencia.** `Bitacora::desvincular()` recorre `ARCHIVOS` (`Bitacora.php:194-197`) para las filas del titular en
**ambas** tablas: `privacidad_solicitudes.{respuesta_path, acreditacion_path}` y
`privacidad_consentimientos.{evidencia_path, acreditacion_path}` (`:285-313`). `sospechosasDe()` (Tarea 2, contrato 1)
solo revisa `privacidad_solicitudes.acreditacion_path`. Una fila del titular (consentimiento o respuesta escrita por el
adoptante por otra vía) que apunte al documento de otro vecino se sigue borrando desde el mismo botón, aunque el título
de la tarea promete «no dispara el borrado si una fila del titular apunta a un documento que no es suyo».

**Corrección.** En el contrato 1 de la Tarea 2:

> `sospechosasDe()` revisa todas las columnas de `Bitacora::ARCHIVOS` en las filas del titular de ambas tablas.
> Forma (`esLegitima`) solo para `privacidad_solicitudes.acreditacion_path`; para las cuatro columnas, colisión:
> `yaLaUsaOtraFila()` generalizado a «la misma ruta aparece en cualquier columna de documento de una fila de OTRO
> titular» (o de otra fila, excluyendo la propia). Devuelve `list<array{tabla: string, id: int}>` o dos listas.

Test: consentimiento del titular A con `evidencia_path` = la acreditación de la solicitud del vecino B →
`Suprimir` sobre A se detiene y el archivo sigue. Si se prefiere no ampliar, el título y el criterio de aceptación
deben decir «acreditación» y `docs/PENDIENTE.md` debe nombrar explícitamente que `respuesta_path` y los
consentimientos siguen pudiendo borrar documentos ajenos desde «Suprimir», no solo desde la retención.

### 3. [IMPORTANTE] Lo que no debe salir en el log ni en pantalla no está probado

**Evidencia.** Contrato Tarea 2.2: `Log::warning('arcop.acreditacion_sospechosa', ['solicitud_ids' => …])` «solo ids».
Contrato Tarea 1.1: `motivoDeRechazo()` «sin la ruta (puede llevar un RUT)», que además es ambiguo (¿la frase puede
llevar un RUT?). Ningún test lo verifica: el del paso al módulo solo mira el título; el de suprimir no mira el log.
Un constructor que haga `Log::warning(..., ['ruta' => $ruta])` o `"no existe {$ruta}"` pasa toda la suite (Ley 21.719:
la ruta suele llevar el RUT, `Bitacora.php:114-117`).

**Corrección.** Redactar: «La frase no incluye la ruta, el nombre del archivo ni ningún dato del titular». Y en tests:

```php
// Tarea 2, primer test, antes de callAction:
Log::spy();
// después:
Log::shouldHaveReceived('warning')->once()
    ->with('arcop.acreditacion_sospechosa', ['solicitud_ids' => [$contaminada->id]]);

// Tarea 1, test «el paso al módulo…», reemplazar la línea de avisos():
$pantalla = avisos();
expect($pantalla)->toContain('El documento de acreditación no es válido')
    ->and($pantalla)->not->toContain($ruta)
    ->and($pantalla)->not->toContain(basename($ruta));
```

### 4. [MENOR] El aviso de «Suprimir» puede enumerar ids de otro `sistema`

`sospechosasDe()` no filtra por `sistema` (bien: el barrido tampoco, `Bitacora.php:286-288`), pero el cuerpo del aviso
lista esos ids. La tabla la comparte todo el ecosistema (`SolicitudResource.php:91-103`); mostrar ids de otra
organización contradice ese aislamiento. Corrección: el aviso nombra solo los ids con `sistema` propio y agrega «y N
registro(s) de otro sistema»; el log puede llevar todos.

### 5. [MENOR] «Se puede reintentar» no se prueba reintentando

El test solo comprueba que el estado quedó en `[]`. Agregar al final: `->set('data.acreditacion_path', [UploadedFile::
fake()->createWithContent('poder.pdf', "%PDF-1.4\n%%EOF\n")])->fillForm(['credencial' => (string) $vecina->padron])
->call('create')->assertHasNoFormErrors();` y `expect(Solicitud::count())->toBe(1)`.

### 6. [MENOR] Una excepción no atrapada deja el huérfano y bloquea el reintento

Si `registrar()` truena con algo distinto de las cuatro negativas (error de base, `DiscoEvidenciaNoConfigurado`), no
pasa por `rechazar()`: el PDF queda en disco sin fila y el string en `$this->data`, y el reintento cae en «ruta no
permitida». Propuesta: en `handleRecordCreation()`, `catch (Throwable $e) { borrar $documentoGuardado; vaciar estado;
throw $e; }` (con el mismo criterio del hallazgo 1).

### 7. [MENOR] Trazabilidad del rechazo en el paso al módulo

Una ruta rechazada por `motivoDeRechazo()` tras pasar la validación solo ocurre por otra vía de entrada o por
manipulación: es un evento de seguridad. Sugerencia: `Log::warning('arcop.acreditacion_rechazada', ['user_id' =>
auth()->id(), 'motivo' => 'forma|inexistente|repetida'])`, sin ruta.

### 8. [MENOR] La Tarea 2 es el primer test del repo que ejecuta «Suprimir»

`grep suprimir tests/` no da nada: nunca se montó esa acción en la suite (su `modalDescription` llama a
`PreviaDeSupresion::antesDeSuprimir()` de shared). Copiar a la Tarea 2 la nota de la Tarea 1 («las aserciones son el
contrato; la mecánica se ajusta y se dice en el commit; si no hay forma, `bloqueo.md`»).

### 9. [MENOR] Mayúsculas y colación

La regex acepta mayúsculas; `yaLaUsaOtraFila()` por igualdad exacta es exacta en SQLite/Postgres y no distingue
mayúsculas en MariaDB `*_ci` (más conservadora, aceptable). Solo en un disco local con sistema de archivos insensible a
mayúsculas (macOS) `acreditaciones/A.pdf` y `acreditaciones/a.pdf` serían el mismo archivo para Postgres distinto.
Barato cerrarlo: exigir minúsculas en la regex (`[a-z0-9]`) y comparar en minúsculas; Filament genera `Str::random`
con mayúsculas, así que habría que normalizar con `strtolower` antes de comparar, no rechazar. Opcional.

## Coherencia

- Dependencias: la Tarea 2 reutiliza `esLegitima()`/`yaLaUsaOtraFila()` de la Tarea 1; orden correcto.
- Comandos de verificación con salida esperada: correctos; los 15 tests previos son 15 (`PanelArcopTest.php`).
- Nombres nuevos de función global (`recepcionPorApoderado`, `supresionConAcreditacion`) no chocan con otros archivos.
- Fuera de alcance y prohibiciones: coherentes; el límite de shared (retención) está bien declarado.

CRITICA: OBJECIONES
