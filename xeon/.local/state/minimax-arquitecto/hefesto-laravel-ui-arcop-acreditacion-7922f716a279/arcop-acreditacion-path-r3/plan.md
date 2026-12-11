# arcop-acreditacion-path-r3 — corrige la crítica de Codex hecha después de construir el r2

Hallazgo **S3** (auditoría 1-dic). Repo `hefesto-laravel-ui`, rama `bugfix/claude-arcop-acreditacion-path`, PR #21.
**Base: `cc62eed`** (HEAD de la rama, r2 construido). Es zona sensible: subida de archivos y evidencia de la Ley 21.719.
Construye **Codex en sandbox**. Un script determinista corre los `verificar.sh` y hace los commits (opción B, aprobada
por Brain). Lanzar con `ARQ_REPLAN_AUTO=0`. La aprobación de la revisión es provisional hasta que confirme otra casa.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Antes de la Tarea 1, el script determinista
corre `test -x "$S/verificar.sh"`. Si falla, escribe `bloqueo.md` y PARA.

**Sellado con la excepción de Brain del 4-dic:** agy sin sesión, Copilot no responde y DeepSeek da 402. Se sella con
la crítica de Codex registrada (`critica-codex.txt`, veredicto literal anexado al final de este plan) y
`ARQ_CRITICA_PLAN=0`. Las objeciones se incorporaron antes de sellar: ver «Respuesta a la crítica de Codex (4-dic)».

## Datos de cliente: no

Solo hay datos sintéticos: los vecinos de `tests/Fixtures`, archivos falsos en `Storage::fake('evidencia')` y textos
inventados. La constancia está en `../arcop-acreditacion-path-r2/critica-datos-constancia.txt`.

## Por qué existe este slug

Codex criticó el r2 ya construido (`../arcop-acreditacion-path-r2/critica-codex.txt`, sha256 del plan
`f5dc2d31…`). El triage está en `../arcop-acreditacion-path-r2/critica-codex-triage.md`. Este plan corrige las
objeciones 3, 5, 6, 7, 8, 9, 10, 11 y 12. Las objeciones 1 y 2 no corresponden: vienen de criticar después de construir.
La objeción 4 (la retención y la bitácora de `hefesto/laravel-shared`) se resuelve en su propio plan en ese repo.
Decisión de dev-8e del 4-dic: el merge de #21 depende de ese plan.

## Diagnóstico

1. **El titular arrastra una ruta inyectada a su fila (objeción 3, seguridad).** `handleRecordCreation()`
   (`src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php:88`) siempre llama a `rutaDeAcreditacion()`
   (`:148-164`), y esa función devuelve cualquier ruta que pase `motivoDeRechazo()`: forma legítima, que exista en el
   disco y que ninguna fila la use. Con «solicitante = titular», el campo está oculto y Filament no lo valida
   (`SolicitudResource.php:225-226`: `visible`/`required` solo si `exigeAcreditacion()`; la regla contra rutas
   inyectadas vive en `vendor/filament/forms/src/Components/BaseFileUpload.php:850-859` y no corre sobre un campo
   oculto). Así, un string inyectado con la ruta de un archivo huérfano bajo `acreditaciones/`
   llega a `Solicitudes::registrar()` como `$ruta`. Shared conserva una ruta no vacía también para `Titular`
   (`vendor/hefesto/laravel-shared/src/Privacidad/Solicitudes.php:229-235`). El test que existe
   (`tests/PanelArcopTest.php:536-553`) usa una credencial que no vale (`'00000'`), así que nunca llega a
   `registrar()`. Con una credencial válida, la fila queda con la ruta ajena y una supresión posterior la borraría.
   `documentoGuardado()` (`:179-197`) ya ignora la ruta cuando `exigeAcreditacion()` es falso, pero
   `rutaDeAcreditacion()` no lo hace.
2. **Las pruebas de «Suprimir» contaminado no prueban el corte (objeción 9).** Los tres tests
   (`PanelArcopTest.php:730-761`, `:763-781`, `:800-824`) solo miran el estado y el archivo. No afirman que
   `Supresiones::aplicar()` no se llamó. La llamada está en `SolicitudResource.php:693` y la guardia en `:674-690`.
3. **La prueba de la fila sana no prueba que avanzó (objeción 10).** `:853-875` solo afirma que el aviso no contiene
   «La supresión se detuvo». Un no-op, o una falla con otro mensaje, también pasaría: el test no declara ningún
   `PropagaSupresion`.
4. **`yaLaUsaOtraFila()` se prueba en el alta con una sola columna (objeción 11).** El test de `:615-655` solo usa
   `privacidad_solicitudes.acreditacion_path`. El contrato abarca cuatro columnas: `RutaDeAcreditacion.php`,
   `yaLaUsaOtraFila()`.
5. **El borrado fallido no tiene prueba (objeción 12).** No se prueba la rama de `CreateSolicitud.php:265-271`:
   `delete()` devuelve `false`, el log va sin ruta y el aviso pide reintentar, sin decir «Vuelve a adjuntar».
6. **Comandos y final remoto (objeciones 5–8).** Ahora todo comando Pest lleva `--fail-on-incomplete
   --fail-on-skipped` y un filtro exacto. El repo se toma del remoto: `origin` es `Hefesto-spa/hefesto-laravel-ui`.
   El final exige por nombre que el job `Pint + PHPStan + Pest` dé `pass`. El job «Bancos de navegador» también debe
   dar `pass` si el workflow lo reporta para el PR.

## Respuesta a la crítica de Codex (4-dic)

1. Referencias de Filament: corregidas en el Diagnóstico 1.
2. `--list-tests`: ahora lleva los dos flags y `set -o pipefail`.
3. Prueba sana: el maestro cuenta sus llamadas y se exige exactamente una (Tarea 2b).
4. **Apoderado con archivo huérfano válido: ya está cubierto, no se cambia el código.** Para el apoderado, el campo
   es visible y obligatorio, y la protección de Filament (`preventFilePathTampering()`, `BaseFileUpload.php:850-859`)
   rechaza todo string que no salió de una subida. Lo prueba `it('tampoco acepta una ruta inyectada dentro del
   directorio de acreditaciones', …)` (`tests/PanelArcopTest.php:436-450`): archivo huérfano, forma legítima, existe
   y no está usado. Esa prueba va en el verde de la Tarea 1, cuyo filtro se amplía abajo. `rutaDeAcreditacion()` es
   la **segunda** guardia, para entradas que no sean el formulario. Desde ahí no se puede probar la procedencia: el
   `$data` deshidratado ya no distingue una subida de un string. Probarla exigiría un registro de subidas, y eso es
   otro diseño, fuera de este plan.
5. Bancos de navegador: exigido una sola vez y en `pass`, con el PR no cruzado (Verificación final 5).
6. **El workflow remoto no usa `--fail-on-incomplete`:** el defecto existe, pero es de todo el kit, no de este PR.
   Va a la cola del kit como carril aparte, porque este plan no toca `.github/`. Mientras tanto, la Verificación
   final 1 corre local con los dos flags.
7. `S` queda definido arriba, con su comprobación previa.
8. Dependencia de shared: es la compuerta de merge (Verificación final 6).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una condición más en una función privada, y el resto son
  pruebas.

## Tarea 1 — Si actúa el titular, ninguna ruta del estado llega al módulo (objeción 3)

**Archivos:** `tests/PanelArcopTest.php`, `src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php`,
`CHANGELOG.md`.

**1a. Test.** Agregarlo inmediatamente después del test `it('un rechazo del módulo no borra un archivo que el
navegador puso en el estado', …)` (hoy termina en `:553`):

```php
it('si actúa el titular, una ruta en el estado no llega a la fila aunque exista y tenga forma válida', function () {
    // Crítica de Codex 4-dic, objeción 3: con credencial VÁLIDA el módulo sí registra,
    // y la ruta inyectada (forma legítima, existe, ninguna fila la usa) quedaba en la
    // fila del titular. Una supresión posterior borraría un documento que no es suyo.
    Storage::fake('evidencia')->put('acreditaciones/huerfano.pdf', 'poder de otro vecino');
    $vecina = vecino();

    $this->actingAs($this->resolutora);

    $datos = [...recepcionPorApoderado($vecina), 'solicitante' => Solicitante::Titular->value]
        + ['acreditacion_path' => 'acreditaciones/huerfano.pdf'];
    $pagina = new CreateSolicitud;

    $fila = (fn () => $this->handleRecordCreation($datos))->call($pagina);

    expect($fila->acreditacion_path)->toBeNull()
        ->and(Solicitud::sole()->acreditacion_path)->toBeNull()
        ->and(Solicitud::sole()->solicitante)->toBe(Solicitante::Titular);
    Storage::disk('evidencia')->assertExists('acreditaciones/huerfano.pdf');
});
```

Si `Solicitud::sole()->solicitante` no es un enum `Solicitante` en el modelo de shared (hay que verlo en
`vendor/hefesto/laravel-shared/src/Privacidad/Modelos/Solicitud.php`, en `casts`), se compara contra
`Solicitante::Titular->value`. Es el único ajuste permitido a este test.

**Rojo** (sobre `cc62eed`, con solo el test agregado):

- `bash $S/verificar.sh arcop-acreditacion-path-r3 1 --rojo 'vendor/bin/pest tests/PanelArcopTest.php --filter="si actúa el titular, una ruta en el estado no llega a la fila" --fail-on-incomplete --fail-on-skipped'`
  → `Tests: 1 failed`. La falla es `Expected 'acreditaciones/huerfano.pdf' to be null`. Si falla por otra razón
  (excepción, Halt o un error de tipo), escribir `bloqueo.md` con la salida y PARAR.

**1b. Código.** En `handleRecordCreation()` (`CreateSolicitud.php:84-88`), reemplazar el comentario y la asignación de
`$ruta` por:

```php
            // La ruta que se pasa al módulo, con la segunda guardia: la del
            // propio panel, independiente de la de Filament. Si actúa el
            // titular, el campo está oculto y Filament no lo valida: cualquier
            // ruta que traiga el estado la puso el navegador y se descarta sin
            // mirarla (crítica de Codex 4-dic, objeción 3).
            $ruta = SolicitudResource::exigeAcreditacion($data['solicitante'] ?? null)
                ? $this->rutaDeAcreditacion($data, $documentoGuardado)
                : null;
```

No se cambia nada más en la página. El docblock de `rutaDeAcreditacion()` (`:138-147`) agrega esta línea al final del
párrafo: «Solo se llama cuando el formulario exige acreditación.».

**CHANGELOG.md**, bajo `## [Sin publicar]`, en `### Seguridad` si la subsección existe y si no en `### Corregido`, una
viñeta al final de la subsección:

```markdown
- Panel ARCOP: si quien pide es el propio titular, la recepción descarta cualquier ruta de acreditación que traiga el estado del formulario. Antes, una ruta inyectada con forma válida y archivo existente quedaba en la fila del titular, y una supresión posterior la habría borrado.
```

**Verde:**

- `bash $S/verificar.sh arcop-acreditacion-path-r3 1 'vendor/bin/pest tests/PanelArcopTest.php --filter="si actúa el titular, una ruta en el estado no llega a la fila|un rechazo del módulo no borra un archivo|el paso al módulo rechaza una ruta que no sirve|tampoco acepta una ruta inyectada dentro del directorio" --fail-on-incomplete --fail-on-skipped'`
  → `Tests: 6 passed`: 1 nuevo, 2 existentes y los 3 casos del dataset de `:615`.
- `bash $S/verificar.sh arcop-acreditacion-path-r3 1 'vendor/bin/phpstan analyse src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php --memory-limit=1G --no-progress'`
  → `[OK] No errors`.

Commit: `git -c core.fsmonitor=false commit --only -- tests/PanelArcopTest.php src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php CHANGELOG.md -m "seguridad(arcop): si actúa el titular no se guarda ninguna ruta de acreditación del estado"`

## Tarea 2 — Las pruebas prueban el corte, el avance, las cuatro columnas y el borrado fallido (objeciones 9–12)

**Archivo:** solo `tests/PanelArcopTest.php`. Esta tarea **no toca `src/`**: si algún test de esta tarea falla contra
el código, escribir `bloqueo.md` con la salida y PARAR, sin cambiar `src/`.

Agregar en los `use` del archivo, en orden alfabético, los que falten:
`use Hefesto\Shared\Privacidad\Supresiones;`, `use Illuminate\Filesystem\FilesystemAdapter;`,
`use Illuminate\Support\Facades\Log;`. Antes de agregar `Supresiones`, comprobar que el `use` de
`SolicitudResource.php` lo importa desde ese mismo namespace; si es otro, usar ese.

**2a. El corte (objeción 9).** En los tres tests `it('suprimir se detiene si la solicitud apunta a un documento fuera
de acreditaciones/', …)`, `it('suprimir se detiene si el documento es el de la solicitud de otro vecino', …)` e
`it('suprimir se detiene si un consentimiento del titular apunta al documento de otro vecino', …)`, agregar
**inmediatamente después** de la línea `$this->app->instance(PropagaSupresion::class, maestroQueNoSeConsulta());`:

```php
    // El corte se prueba en la frontera: el módulo no se alcanza.
    $this->mock(Supresiones::class)->shouldNotReceive('aplicar');
```

No se borra ni se cambia ninguna aserción existente.

**2b. El avance (objeción 10).** En `it('suprimir con un documento propio subido de verdad sí avanza', …)`:

- Después de `$propia = Solicitud::sole();`, agregar `$ruta = $propia->acreditacion_path;` y declarar un maestro que
  acepta y **cuenta** sus llamadas. Solo el módulo `Supresiones` le habla al maestro, así que una llamada prueba que
  la acción llegó al módulo:

```php
    $maestro = new class implements PropagaSupresion
    {
        public int $llamadas = 0;

        public function propagar(TitularDeDatos $titular, string $documento): ResultadoDePropagacion
        {
            $this->llamadas++;

            return ResultadoDePropagacion::aceptada();
        }
    };
    $this->app->instance(PropagaSupresion::class, $maestro);
```

- Reemplazar la aserción final `expect(avisos())->not->toContain('La supresión se detuvo');` por:

```php
    $pantalla = avisos();

    // Llegó al módulo, una sola vez, antes de mirar el efecto.
    expect($maestro->llamadas)->toBe(1);

    expect($pantalla)->not->toContain('La supresión se detuvo')
        ->and($pantalla)->not->toContain('no se pudo aplicar')
        ->and($pantalla)->not->toContain('Todavía no se puede suprimir')
        // Avanzó de verdad: la solicitud quedó resuelta y el documento propio se borró.
        ->and($propia->refresh()->estado->estaResuelta())->toBeTrue();
    Storage::disk('evidencia')->assertMissing($ruta);
```

Si el módulo real exige una precondición para aplicar la supresión (por ejemplo, tomar la solicitud antes, o
declarar algo en la configuración del sistema de prueba), se agrega el **mínimo** de preparación **antes** de
`callAction`, leyéndolo de `vendor/hefesto/laravel-shared/src/Privacidad/Supresiones.php`. Ninguna de las aserciones
de arriba se debilita ni se quita. Si no se puede llegar a `estaResuelta()` sin cambiar `src/`, escribir `bloqueo.md`
con la salida y PARAR.

**2c. Las cuatro columnas en el alta (objeción 11).** Agregar este test inmediatamente después del test con dataset
`it('el paso al módulo rechaza una ruta que no sirve aunque el formulario la dejara pasar', …)`, que termina con
`]);`. Usa `supresionConAcreditacion()` y `consentimientoConEvidencia()`, que se declaran más abajo en el mismo
archivo. Pest carga el archivo entero antes de correr, así que es válido.

```php
it('el paso al módulo rechaza una ruta que otra fila usa en cualquiera de las cuatro columnas', function (string $columna) {
    // Crítica de Codex 4-dic, objeción 11: `yaLaUsaOtraFila()` mira cuatro columnas.
    Storage::fake('evidencia')->put('acreditaciones/usada.pdf', 'documento de otro vecino');
    $ruta = 'acreditaciones/usada.pdf';
    $otro = vecino();

    match ($columna) {
        'solicitudes.acreditacion_path' => supresionConAcreditacion($otro, $ruta),
        'solicitudes.respuesta_path' => DB::table('privacidad_solicitudes')
            ->where('id', supresionConAcreditacion($otro, null)->id)
            ->update(['respuesta_path' => $ruta]),
        'consentimientos.evidencia_path' => consentimientoConEvidencia($otro, $ruta),
        'consentimientos.acreditacion_path' => DB::table('privacidad_consentimientos')
            ->where('id', consentimientoConEvidencia($otro, 'consentimientos/propio.pdf'))
            ->update(['acreditacion_path' => $ruta]),
    };

    $antes = Solicitud::count();

    $this->actingAs($this->resolutora);

    $datos = recepcionPorApoderado(vecino()) + ['acreditacion_path' => $ruta];
    $pagina = new CreateSolicitud;

    expect(fn () => (fn () => $this->handleRecordCreation($datos))->call($pagina))->toThrow(Halt::class);

    expect(Solicitud::count())->toBe($antes)
        ->and(avisos())->toContain('El documento de acreditación no es válido');
    Storage::disk('evidencia')->assertExists($ruta);
})->with([
    'solicitudes.acreditacion_path',
    'solicitudes.respuesta_path',
    'consentimientos.evidencia_path',
    'consentimientos.acreditacion_path',
]);
```

**2d. El borrado fallido (objeción 12).** Agregar este test inmediatamente después de
`it('si el buscador de titulares lanza, el documento recién subido no queda huérfano', …)`:

```php
it('si el disco no deja borrar el documento recién subido, el log va sin ruta y el aviso pide reintentar', function () {
    // Crítica de Codex 4-dic, objeción 12: rama `delete() === false` de `borrarDocumentoGuardado()`.
    $disco = Mockery::mock(FilesystemAdapter::class);
    $disco->shouldReceive('delete')->once()->with('acreditaciones/poder.pdf')->andReturnFalse();
    Storage::set('evidencia', $disco);
    Log::spy();

    $this->actingAs($this->resolutora);

    // Titular inexistente: `rechazar()` corre antes de tocar el disco para otra cosa.
    $datos = [...recepcionPorApoderado(vecino()), 'titular_id' => 999999, 'acreditacion_path' => 'acreditaciones/poder.pdf'];
    $pagina = new CreateSolicitud;
    $pagina->data = ['acreditacion_path' => ['x' => 'acreditaciones/poder.pdf']];

    expect(fn () => (fn () => $this->handleRecordCreation($datos))->call($pagina))->toThrow(Halt::class);

    Log::shouldHaveReceived('warning')->once()->with('arcop.acreditacion_no_borrada', ['user_id' => $this->resolutora->id]);

    $pantalla = avisos();

    expect($pantalla)->toContain('No se pudo borrar el documento que se adjuntó')
        ->and($pantalla)->not->toContain('Vuelve a adjuntar')
        ->and($pantalla)->not->toContain('acreditaciones/poder.pdf')
        ->and($pantalla)->not->toContain('poder.pdf')
        ->and($pagina->data['acreditacion_path'])->toBe([])
        ->and(Solicitud::count())->toBe(0);
});
```

Si `SolicitudResource::discoEvidencia()` no devuelve `'evidencia'` en el entorno de pruebas (los demás tests usan
`Storage::fake('evidencia')`, así que debería devolverlo), se usa
`Storage::set(SolicitudResource::discoEvidencia(), $disco)`. Es el único ajuste permitido.

**Sin rojo:** la tarea solo agrega pruebas sobre código que ya está construido (r2). Su valor está en que fallan si
el código se rompe. Lo comprueba este paso de mutación, que restaura el archivo dentro del mismo comando:

- `bash $S/verificar.sh arcop-acreditacion-path-r3 2 --rojo 'cp src/Filament/Privacidad/SolicitudResource.php /tmp/sr-r3.php && sed -i "s/if (\$sospechosas !== \[\]) {/if (false) {/" src/Filament/Privacidad/SolicitudResource.php && vendor/bin/pest tests/PanelArcopTest.php --filter="suprimir se detiene si" --fail-on-incomplete --fail-on-skipped; rc=$?; cp /tmp/sr-r3.php src/Filament/Privacidad/SolicitudResource.php; rm -f /tmp/sr-r3.php; exit $rc'`
  → sale distinto de 0, con `3 failed`. Después, `git diff --quiet -- src/` debe salir 0: el archivo volvió intacto.

**Verde:**

- `bash $S/verificar.sh arcop-acreditacion-path-r3 2 'set -o pipefail; vendor/bin/pest tests/PanelArcopTest.php --list-tests --fail-on-incomplete --fail-on-skipped | command grep -cE "suprimir se detiene si|suprimir con un documento propio|otra fila usa en cualquiera de las cuatro columnas|si el disco no deja borrar"'`
  → `9`: 3 + 1 + 4 casos del dataset + 1. Así queda contado lo que cubre el filtro del verde.
- `bash $S/verificar.sh arcop-acreditacion-path-r3 2 'vendor/bin/pest tests/PanelArcopTest.php --filter="suprimir se detiene si|suprimir con un documento propio|otra fila usa en cualquiera de las cuatro columnas|si el disco no deja borrar" --fail-on-incomplete --fail-on-skipped'`
  → `Tests: 9 passed`.
- `bash $S/verificar.sh arcop-acreditacion-path-r3 2 'vendor/bin/pest tests/PanelArcopTest.php --fail-on-incomplete --fail-on-skipped'`
  → todo verde. Ningún bloque puede decir `(0 assertions)`.

Commit: `git -c core.fsmonitor=false commit --only -- tests/PanelArcopTest.php -m "test(arcop): las pruebas de S3 comprueban el corte, el avance, las cuatro columnas y el borrado fallido"`

## Verificación final

Todo con `bash $S/verificar.sh arcop-acreditacion-path-r3 final '<comando>'`:

1. `vendor/bin/pest tests/PanelArcopTest.php tests/ArchivosDePruebaIndependientesTest.php --fail-on-incomplete --fail-on-skipped` → verde.
2. `vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors`.
3. `vendor/bin/pint --test src/Filament/Privacidad tests/PanelArcopTest.php` → sale 0.
4. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → salida distinta de 1.
5. **Final remoto** (después del push de la rama, que el arquitecto hace **fuera** del constructor; el push también
   dispara el evento del PR que hoy le falta a #21):

```bash
R="$(gh repo view --json nameWithOwner -q .nameWithOwner)" && test "$R" = Hefesto-spa/hefesto-laravel-ui \
&& gh pr checks 21 -R "$R" --watch --interval 300 \
&& test "$(gh pr view 21 -R "$R" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" \
&& b="$(gh pr checks 21 -R "$R" --json bucket -q '.[].bucket')" && test -n "$b" \
&& ! printf '%s\n' "$b" | command grep -vqxE 'pass|skipping' \
&& test "$(gh pr checks 21 -R "$R" --json name,bucket -q '.[] | select(.name == "Pint + PHPStan + Pest") | .bucket')" = pass \
&& test "$(gh pr checks 21 -R "$R" --json name,bucket -q '[.[] | select(.name == "Bancos de navegador")] | length')" = 1 \
&& test "$(gh pr checks 21 -R "$R" --json name,bucket -q '.[] | select(.name == "Bancos de navegador") | .bucket')" = pass \
&& test "$(gh pr view 21 -R "$R" --json isCrossRepository -q .isCrossRepository)" = false
```

   «Bancos de navegador» tiene que aparecer exactamente una vez y en `pass`, nunca ausente ni `skipping`. El PR
   toca `src/**`, que dispara el workflow (`origin/develop:.github/workflows/bancos-navegador.yml:8-23`).

6. **Compuerta de merge (la corre el arquitecto, no el constructor):** el PR de `Hefesto-spa/hefesto-laravel-shared`
   del plan de la ruta contaminada está fusionado en `develop` y su `gh pr checks` salió 0, con todos los buckets
   `pass|skipping` y `headRefOid` igual al commit fusionado. En el informe se citan el número del PR, el sha del merge
   y la versión de shared que exige el `composer.json` del kit. Sin eso, #21 no se fusiona.

## Criterios de aceptación

- Con «solicitante = titular» y credencial válida, ninguna ruta del estado llega a la fila, y el archivo inyectado
  sigue en el disco.
- Los tres casos contaminados de «Suprimir» prueban que `Supresiones::aplicar()` no se llama.
- El caso sano prueba que la solicitud queda resuelta y que su documento se borra.
- `yaLaUsaOtraFila()` se prueba en el alta con sus cuatro columnas.
- Se prueba `delete() === false`: el log va sin ruta, el aviso pide reintentar, no dice «Vuelve a adjuntar» y el
  estado queda vacío.
- Cada comando Pest lleva `--fail-on-incomplete --fail-on-skipped` y ningún bloque dice `(0 assertions)`.

## Prohibiciones del entorno

- Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe `bloqueo.md` con la línea y PARA.
- Sin Docker ni podman: este plan no tiene `## Docker permitido`. Sin `git push`, sin `gh`, sin red.
- Sin `CARGA_MAX*`, `SKIP_PREPUSH_TESTS`, `--no-verify`, `HUMAN_OVERRIDE`, `-c core.hooksPath=/dev/null`.
- `verificacion.txt` es de solo anexar. No se editan la skill, los hooks, `.github/` ni `vendor/`.
- Solo se tocan `tests/PanelArcopTest.php`, `src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php` y
  `CHANGELOG.md`, y solo en esta rama.
- Nada de datos reales: RUT, nombres y documentos son siempre sintéticos.

## Fuera de alcance

- La retención y la bitácora de `hefesto/laravel-shared`: validar la ruta en `registrar()`/`Consentimientos` y
  proteger el borrado de `AplicarRetencion`/`Bitacora::suprimirArchivos()`. Van en un plan propio en
  `hefesto-laravel-shared`. **El merge de #21 depende de ese plan** (dev-8e, 4-dic).
- Reescribir los rojos del r2. Constan en los slugs `arcop-acreditacion-path` y `-r2`.
- Otros campos o recursos del panel.
- Versión y tag: lo pone César después del merge verificado.

## Veredicto literal de la crítica de Codex (agy sin sesión, 4-dic)

Copia de `critica-codex.txt`. Las objeciones se responden en «Respuesta a la crítica de Codex (4-dic)».

```text
# Crítica de Codex (manual, codex_lectura aislado)
fecha: 2026-12-04T01:03:58-03:00
slug: arcop-acreditacion-path-r3
plan: /home/cesar/ai-worktrees/hefesto-laravel-ui-arcop-acreditacion/.superpowers/minimax/arcop-acreditacion-path-r3/plan.md
sha256 del plan criticado: 435b515c6e4f5a982110f32fd089b86711ba9721a619717a9bc873b27e289e13
HEAD del repo: cc62eed9e4b67675c324625b33d1168ed13a4de9
rc de codex_lectura: 0
----
Resultado: hay objeciones bloqueantes.

1. **Referencia incorrecta de Filament.**  
   `.superpowers/.../plan.md:27-28` cita `HasState.php:59,848-854`, pero ese archivo no existe en `vendor/filament/forms`; esas líneas tampoco prueban lo afirmado. La lógica está en `vendor/filament/forms/src/Components/BaseFileUpload.php:850-859` y la visibilidad/validación en `src/Filament/Privacidad/SolicitudResource.php:225-226`.  
   **Corrección:** reemplazar las referencias por esas rutas y líneas.

2. **Un comando Pest incumple los flags obligatorios.**  
   `.superpowers/.../plan.md:273-274` ejecuta `vendor/bin/pest --list-tests` sin `--fail-on-incomplete --fail-on-skipped`, contradiciendo `:316`. Además, el pipeline puede ocultar el código de salida de Pest.  
   **Corrección:** añadir ambos flags y `pipefail`/comprobación explícita del estado de Pest.

3. **La prueba sana aún no demuestra que se llamó al módulo.**  
   `.superpowers/.../plan.md:153-176` instala un `PropagaSupresion` que acepta, pero no verifica ninguna llamada. Una implementación que resolviera y borrara directamente podría pasar.  
   **Corrección:** usar un doble que registre la invocación y afirmar exactamente una llamada antes de comprobar estado y archivo.

4. **Queda una vía de inyección para apoderados.**  
   `src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php:148-163` acepta cualquier ruta legítima, existente y no usada; `:185-196` aplica la misma lógica. La corrección propuesta en `.superpowers/.../plan.md:105-107` solo descarta rutas cuando actúa el titular.  
   **Corrección:** exigir procedencia/autorización del upload también para apoderados y agregar un test con un archivo huérfano válido, existente y no usado.

5. **El gate remoto permite omitir o saltar Bancos de navegador.**  
   `.superpowers/.../plan.md:297-305` acepta ausencia (`test -z "$n"`) y permite `skipping` en la comprobación global. En `origin/develop:.github/workflows/bancos-navegador.yml:8-23`, `src/**` dispara el workflow; el job existe en `:62-68`, por lo que este PR debe producirlo.  
   **Corrección:** exigir exactamente un check `Bancos de navegador` con bucket `pass`, nunca ausente ni `skipping`, y verificar que el PR no sea de fork.

6. **El workflow remoto tampoco usa ambos flags Pest.**  
   `origin/develop:.github/workflows/bancos-navegador.yml:140-156` usa `--fail-on-skipped`, pero no `--fail-on-incomplete`. El plan además prohíbe tocar `.github` (`.superpowers/.../plan.md:323`).  
   **Corrección:** incorporar ese cambio como dependencia explícita o exigir un job remoto equivalente que use ambos flags.

7. **Los comandos no son literales ni autocontenidos.**  
   `.superpowers/.../plan.md:5,92,122,284` usa `$S/verificar.sh`, pero el plan no define `S` ni incluye ese script en el repositorio.  
   **Corrección:** indicar la ruta absoluta/provisión del script y un preflight que compruebe que existe y es ejecutable.

8. **La dependencia de `hefesto/laravel-shared` no está verificada.**  
   `.superpowers/.../plan.md:18-19,330-332` declara que el merge depende de otro plan, pero ningún comando comprueba su PR, commit o estado remoto.  
   **Corrección:** añadir un gate obligatorio con el repositorio, PR/commit exacto y checks verdes del plan compartido.

La ejecución local de Pest no pudo validar los rojos porque el runner intentó escribir su caché en un entorno de solo lectura; ese resultado no se cuenta como comportamiento del código.

CRITICA: OBJECIONES
Resultado: hay objeciones bloqueantes.

1. **Referencia incorrecta de Filament.**  
   `.superpowers/.../plan.md:27-28` cita `HasState.php:59,848-854`, pero ese archivo no existe en `vendor/filament/forms`; esas líneas tampoco prueban lo afirmado. La lógica está en `vendor/filament/forms/src/Components/BaseFileUpload.php:850-859` y la visibilidad/validación en `src/Filament/Privacidad/SolicitudResource.php:225-226`.  
   **Corrección:** reemplazar las referencias por esas rutas y líneas.

2. **Un comando Pest incumple los flags obligatorios.**  
   `.superpowers/.../plan.md:273-274` ejecuta `vendor/bin/pest --list-tests` sin `--fail-on-incomplete --fail-on-skipped`, contradiciendo `:316`. Además, el pipeline puede ocultar el código de salida de Pest.  
   **Corrección:** añadir ambos flags y `pipefail`/comprobación explícita del estado de Pest.

3. **La prueba sana aún no demuestra que se llamó al módulo.**  
   `.superpowers/.../plan.md:153-176` instala un `PropagaSupresion` que acepta, pero no verifica ninguna llamada. Una implementación que resolviera y borrara directamente podría pasar.  
   **Corrección:** usar un doble que registre la invocación y afirmar exactamente una llamada antes de comprobar estado y archivo.

4. **Queda una vía de inyección para apoderados.**  
   `src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php:148-163` acepta cualquier ruta legítima, existente y no usada; `:185-196` aplica la misma lógica. La corrección propuesta en `.superpowers/.../plan.md:105-107` solo descarta rutas cuando actúa el titular.  
   **Corrección:** exigir procedencia/autorización del upload también para apoderados y agregar un test con un archivo huérfano válido, existente y no usado.

5. **El gate remoto permite omitir o saltar Bancos de navegador.**  
   `.superpowers/.../plan.md:297-305` acepta ausencia (`test -z "$n"`) y permite `skipping` en la comprobación global. En `origin/develop:.github/workflows/bancos-navegador.yml:8-23`, `src/**` dispara el workflow; el job existe en `:62-68`, por lo que este PR debe producirlo.  
   **Corrección:** exigir exactamente un check `Bancos de navegador` con bucket `pass`, nunca ausente ni `skipping`, y verificar que el PR no sea de fork.

6. **El workflow remoto tampoco usa ambos flags Pest.**  
   `origin/develop:.github/workflows/bancos-navegador.yml:140-156` usa `--fail-on-skipped`, pero no `--fail-on-incomplete`. El plan además prohíbe tocar `.github` (`.superpowers/.../plan.md:323`).  
   **Corrección:** incorporar ese cambio como dependencia explícita o exigir un job remoto equivalente que use ambos flags.

7. **Los comandos no son literales ni autocontenidos.**  
   `.superpowers/.../plan.md:5,92,122,284` usa `$S/verificar.sh`, pero el plan no define `S` ni incluye ese script en el repositorio.  
   **Corrección:** indicar la ruta absoluta/provisión del script y un preflight que compruebe que existe y es ejecutable.

8. **La dependencia de `hefesto/laravel-shared` no está verificada.**  
   `.superpowers/.../plan.md:18-19,330-332` declara que el merge depende de otro plan, pero ningún comando comprueba su PR, commit o estado remoto.  
   **Corrección:** añadir un gate obligatorio con el repositorio, PR/commit exacto y checks verdes del plan compartido.

La ejecución local de Pest no pudo validar los rojos porque el runner intentó escribir su caché en un entorno de solo lectura; ese resultado no se cuenta como comportamiento del código.

CRITICA: OBJECIONES
```

PLAN_LISTO
