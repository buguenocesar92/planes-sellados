# arcop-acreditacion-path-r4 — termina la Tarea 2 del r3 con el doble de Supresiones y el conteo corregidos

Hallazgo **S3** (auditoría 1-dic). Repo `hefesto-laravel-ui`, rama `bugfix/claude-arcop-acreditacion-path`, PR #21.
**Base: `e088ade`** (HEAD de la rama: r2 construido y Tarea 1 del r3 commiteada). Es zona sensible: subida de archivos y evidencia de la Ley 21.719.
Construye **Codex en sandbox**. Un script determinista corre los `verificar.sh` y hace los commits (opción B, aprobada
por Brain). Lanzar con `ARQ_REPLAN_AUTO=0`. La aprobación de la revisión es provisional hasta que confirme otra casa.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Antes de la Tarea 1, el script determinista
corre `test -x "$S/verificar.sh"`. Si falla, escribe `bloqueo.md` y PARA.

**Sellado con la excepción de Brain del 4-dic:** agy sin sesión, Copilot no responde y DeepSeek da 402. Se sella con
la crítica de Codex registrada (`critica-codex.txt`, veredicto literal anexado al final de este plan) y
`ARQ_CRITICA_PLAN=0`. Las objeciones se incorporaron antes de sellar: ver «Respuesta a la crítica de Codex (4-dic)».

## Por qué existe el r4 (4-dic)

El r3 se construyó con la opción B. La **Tarea 1 quedó hecha y commiteada en `e088ade`**: su rojo falló por la razón
correcta (`Failed asserting that 'acreditaciones/huerfano.pdf' is null`), sus verdes y PHPStan salieron 0. **No se
vuelve a ejecutar.** La Tarea 2 paró por dos defectos del plan r3, no del constructor:

1. **El doble de `Supresiones` era estricto.** `$this->mock(Supresiones::class)->shouldNotReceive('aplicar')` devuelve
   un mock sin expectativas para el resto de los métodos. La acción «Suprimir» llama antes a `Supresiones::evaluar()`
   (`src/Filament/Privacidad/SolicitudResource.php:651-653` → `:818-820` → `vendor/hefesto/laravel-shared/src/Privacidad/PreviaDeSupresion.php:19-27`), así que el rojo por mutación falló con
   `Received Mockery_0_Hefesto_Shared_Privacidad_Supresiones::evaluar(), but no expectations were specified`: falló
   por el motivo equivocado y el verde también habría fallado. Corrección: un doble **parcial construido con las
   dependencias reales** (`vendor/hefesto/laravel-shared/src/Privacidad/Supresiones.php:79-86`); `evaluar()` corre
   real y solo `aplicar()` queda prohibido.
2. **El conteo con `--list-tests` dio `0`** (`verificacion.txt` del r3, bloque `tarea=2 rojo=0 exit=1`). La causa probable
   es que Pest lista los métodos generados y no la descripción con espacios; no se pudo comprobar porque el hook no deja
   correr comandos en este worktree desde la sesión del arquitecto. Da igual: el r4 ya no depende del formato de la lista. Corrección: se cuenta en la
   salida del verde con filtro, sin colores: `Tests:    9 passed`.

Estado del árbol al sellar: HEAD `e088ade` y **árbol limpio**. Los tests 2a–2d que Codex escribió en el r3 (con el
doble estricto) se descartaron antes de sellar; su diff quedó respaldado en
`~/ai-worktrees/_logs/s3-r3-t2-descartado.patch`. La Tarea 2 se escribe entera desde este plan. El script exige
`HEAD == e088ade` y `git status --porcelain -- src tests CHANGELOG.md` vacío antes de empezar.

**Evidencia del r3, copiada aquí porque `.superpowers/` no está versionado (objeción 1 de la crítica del r4):**

- Rojo de la Tarea 1 (`tarea=1 rojo=1 exit=1`): `Failed asserting that 'acreditaciones/huerfano.pdf' is null.` →
  `Tests: 1 failed (1 assertions)`.
- Verdes de la Tarea 1 (`tarea=1 rojo=0 exit=0`, dos bloques): el filtro de cuatro descripciones dio
  `Tests: 6 passed (34 assertions)`; PHPStan sobre `CreateSolicitud.php` dio `[OK] No errors`.
- Commit `e088ade` («seguridad(arcop): si actúa el titular no se guarda ninguna ruta de acreditación del estado»):
  toca `CHANGELOG.md`, `src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php` (`:89-91`, la ruta solo se
  toma si `exigeAcreditacion()`) y `tests/PanelArcopTest.php`.
- Rojo de la Tarea 2 del r3 (`tarea=2 rojo=1 exit=2`): `3 failed (11 assertions)`, las tres con
  `Received Mockery_0_Hefesto_Shared_Privacidad_Supresiones::evaluar(), but no expectations were specified`.
- Conteo del r3 (`tarea=2 rojo=0 exit=1`): la salida fue `0`.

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

**Histórico (r3, base `cc62eed`).** Las líneas citadas en esta sección son las de `cc62eed`; después de
`e088ade` pueden haberse corrido (por ejemplo, `rutaDeAcreditacion()` ahora se llama condicionalmente en
`CreateSolicitud.php:89-91`, y lo prueba `tests/PanelArcopTest.php:555-577`). Para construir mandan los fragmentos de
código de la Tarea 2, que se ubican por su texto, no por número de línea.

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

## Respuesta a la crítica de Codex del r4 (4-dic)

1. Evidencia previa: se copió al plan (sección «Por qué existe el r4»), porque `.superpowers/` no está versionado.
2. Citas: la de `evaluar()` se corrigió a `SolicitudResource.php:651-653` → `:818-820` → `PreviaDeSupresion.php:19-27`.
   El diagnóstico del r3 quedó marcado como histórico; la Tarea 2 ubica su código por texto.
3. Rojo de mutación: `mktemp`, `trap` de restauración, comprobación de que la mutación se aplicó, y validación de
   `3 failed` y de la ausencia del error de Mockery dentro del comando.
4. `--fail-on-incomplete` en los workflows: se agrega como **compuerta de merge** de #21 (Verificación final 7). No se
   cambia `.github/` en este carril, porque el coordinador lo asignó a un carril propio del kit. Todos los comandos
   Pest de este plan ya llevan las dos banderas.
5. Árbol sucio: los cambios de la Tarea 2 del r3 se descartaron antes de sellar (con respaldo del diff), y el script
   exige un árbol limpio.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una condición más en una función privada, y el resto son
  pruebas.

## Tarea 1 — HECHA en `e088ade` (no se ejecuta)

Construida y verificada en el r3: ver «Por qué existe el r4» y los bloques `tarea=1` de
`../arcop-acreditacion-path-r3/verificacion.txt`. El r4 no toca `src/`, `CHANGELOG.md` ni el test de la Tarea 1.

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
    supresionesQueNoAplican();
```

y declarar una sola vez, al final del archivo junto a `maestroQueNoSeConsulta()`, esta función (agregar
`use Mockery;` y `use ReflectionMethod;` / `use ReflectionParameter;` a los `use` si faltan):

```php
/**
 * El módulo de supresión real, con `aplicar()` prohibido. Es un doble parcial
 * construido con las dependencias reales del contenedor: `evaluar()`, que la
 * acción «Suprimir» llama antes de decidir, corre de verdad. Un mock estricto
 * fallaría en `evaluar()` y el test fallaría por el motivo equivocado.
 */
function supresionesQueNoAplican(): void
{
    $argumentos = array_map(
        fn (ReflectionParameter $parametro) => app((string) $parametro->getType()),
        (new ReflectionMethod(Supresiones::class, '__construct'))->getParameters(),
    );

    $supresiones = Mockery::mock(Supresiones::class, $argumentos)->makePartial();
    $supresiones->shouldNotReceive('aplicar');

    app()->instance(Supresiones::class, $supresiones);
}
```

La llamada va **después** de `$this->app->instance(PropagaSupresion::class, maestroQueNoSeConsulta());`, para que el
doble se construya con el maestro que no se consulta. Si el nombre `supresionesQueNoAplican` ya existe en algún archivo
de `tests/`, escribir `bloqueo.md` y PARAR (no renombrar por cuenta propia).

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

- `bash $S/verificar.sh arcop-acreditacion-path-r4 2 --rojo 'f="$(mktemp)"; cp src/Filament/Privacidad/SolicitudResource.php "$f"; trap '"'"'cp "$f" src/Filament/Privacidad/SolicitudResource.php; rm -f "$f"'"'"' EXIT; sed -i "s/if (\$sospechosas !== \[\]) {/if (false) {/" src/Filament/Privacidad/SolicitudResource.php; ! git diff --quiet -- src/Filament/Privacidad/SolicitudResource.php || exit 0; out="$(vendor/bin/pest tests/PanelArcopTest.php --filter="suprimir se detiene si" --colors=never --fail-on-incomplete --fail-on-skipped 2>&1)"; rc=$?; printf "%s\n" "$out"; case "$out" in *"but no expectations were specified"*) exit 0;; esac; printf "%s\n" "$out" | command grep -qE "Tests: +3 failed" || exit 0; exit $rc'`
  → sale distinto de 0 solo si la mutación se aplicó, la salida dice `3 failed` y **no** contiene
  `but no expectations were specified`. En cualquier otro caso sale 0, y `--rojo` lo registra como rojo que no falló:
  el script PARA. El temporal es de `mktemp` y el `trap … EXIT` restaura el archivo aunque Pest se interrumpa. Después,
  el script corre `git diff --quiet -- src/`, que debe salir 0: el archivo volvió intacto.

**Verde:**

- `bash $S/verificar.sh arcop-acreditacion-path-r4 2 'set -o pipefail; vendor/bin/pest tests/PanelArcopTest.php --filter="suprimir se detiene si|suprimir con un documento propio|otra fila usa en cualquiera de las cuatro columnas|si el disco no deja borrar" --colors=never --fail-on-incomplete --fail-on-skipped | command grep -E "Tests: +9 passed"'`
  → sale 0 e imprime la línea `Tests:    9 passed (…)`: 3 + 1 + 4 casos del dataset + 1. Así queda contado lo que
  cubre el filtro.
- `bash $S/verificar.sh arcop-acreditacion-path-r4 2 'vendor/bin/pest tests/PanelArcopTest.php --fail-on-incomplete --fail-on-skipped'`
  → todo verde. Ningún bloque puede decir `(0 assertions)`.

Commit: `git -c core.fsmonitor=false commit -m "test(arcop): las pruebas de S3 comprueban el corte, el avance, las cuatro columnas y el borrado fallido" --only -- tests/PanelArcopTest.php`

## Verificación final

Todo con `bash $S/verificar.sh arcop-acreditacion-path-r4 final '<comando>'`:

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
7. **Compuerta de merge: los workflows con `--fail-on-incomplete`.** Antes de fusionar #21, `develop` tiene que llevar
   `--fail-on-incomplete` en el Pest de `.github/workflows/bancos-navegador.yml` y de `.github/workflows/ci.yml`. Es el
   carril del workflow del kit, asignado aparte por el coordinador. El arquitecto lo comprueba con
   `git show origin/develop:.github/workflows/bancos-navegador.yml | command grep -q -- --fail-on-incomplete` y lo mismo
   para `ci.yml`. Sin eso, #21 no se fusiona.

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
- Versión y tag: lo pone César después del merge verificado.## Veredicto literal de la crítica de Codex (agy sin sesión, 4-dic)

Copia de `critica-codex.txt`. Las objeciones se responden en «Respuesta a la crítica de Codex (4-dic)».

```text
# Crítica de Codex (manual, codex_lectura aislado)
fecha: 2026-12-04T03:21:55-03:00
slug: arcop-acreditacion-path-r4
plan: /home/cesar/ai-worktrees/hefesto-laravel-ui-arcop-acreditacion/.superpowers/minimax/arcop-acreditacion-path-r4/plan.md
sha256 del plan criticado: d4194427e4dbd01c6fcf5dd71c3142fd059bbbcc0b3b88624ce9bd7339148532
HEAD del repo: e088ade849e860aa832bba79f738bb2bec61b3b6
rc de codex_lectura: 0
----
No modifiqué el repositorio. Encontré estas objeciones:

1. **Evidencias previas inexistentes.** `plan.md:18,28-44` cita archivos de `../arcop-acreditacion-path-r2` y `../arcop-acreditacion-path-r3/verificacion.txt`, pero ninguno existe desde este worktree.  
   **Corrección:** incorporar esas evidencias verificables o repetir la verificación de Tarea 1; no declarar “no se vuelve a ejecutar” basándose en archivos ausentes.

2. **Referencias de código incorrectas o históricas.** `plan.md:23` atribuye la llamada a `Supresiones::evaluar()` a `SolicitudResource.php:812-816`, que solo contiene un docblock. La ruta real es `SolicitudResource.php:651-653` → `:818-820` → `vendor/.../PreviaDeSupresion.php:19-27`. Además, `plan.md:53-64` afirma que siempre se llama a `rutaDeAcreditacion()`, pero `CreateSolicitud.php:89-91` la llama condicionalmente, como ya prueba `PanelArcopTest.php:555-577`. Los rangos `PanelArcopTest.php:730-761`, `:763-781` y `:800-824` tampoco corresponden a los tres tests en `HEAD` (`:751`, `:784`, `:821`).  
   **Corrección:** actualizar las citas y marcar el diagnóstico anterior como histórico.

3. **El rojo no está aislado ni valida su razón.** `plan.md:287-289` usa `/tmp/sr-r3.php` fijo, sin `trap`, puede sobrescribir/eliminar un temporal ajeno y puede dejar `src/` mutado si el proceso se interrumpe. Además, `verificar.sh --rojo` acepta cualquier salida distinta de cero; no comprueba automáticamente `3 failed` ni la ausencia del error de Mockery que el plan declara obligatoria.  
   **Corrección:** usar `mktemp`, restauración con `trap`, comprobar hash/diff tras restaurar y hacer que el comando valide explícitamente `3 failed` y que no aparezca `but no expectations were specified`.

4. **El remoto incumple la exigencia de `--fail-on-incomplete`.** `plan.md:95-97` reconoce el defecto y lo difiere, pero `origin/develop:.github/workflows/bancos-navegador.yml:140-156` ejecuta Pest solo con `--fail-on-skipped`; `origin/develop:.github/workflows/ci.yml:52-53` tampoco usa ambos flags. El chequeo JUnit solo detecta saltos, por lo que una corrida incompleta podría quedar en `pass`.  
   **Corrección:** corregir los workflows antes de sellar, o convertir explícitamente esa actualización en dependencia bloqueante del plan; no dejarla fuera de alcance.

5. **Dependencia no protegida del worktree sucio.** `git status` muestra `M tests/PanelArcopTest.php`, y esos cambios no están en `HEAD`; el commit de `plan.md:299` incluirá todas las modificaciones actuales de ese archivo mediante `--only`, sin comprobar que sean exactamente 2b–2d.  
   **Corrección:** añadir una precondición que valide el diff esperado y aborte ante cualquier hunk adicional, o separar primero los cambios previos en un commit verificable.

CRITICA: OBJECIONES
No modifiqué el repositorio. Encontré estas objeciones:

1. **Evidencias previas inexistentes.** `plan.md:18,28-44` cita archivos de `../arcop-acreditacion-path-r2` y `../arcop-acreditacion-path-r3/verificacion.txt`, pero ninguno existe desde este worktree.  
   **Corrección:** incorporar esas evidencias verificables o repetir la verificación de Tarea 1; no declarar “no se vuelve a ejecutar” basándose en archivos ausentes.

2. **Referencias de código incorrectas o históricas.** `plan.md:23` atribuye la llamada a `Supresiones::evaluar()` a `SolicitudResource.php:812-816`, que solo contiene un docblock. La ruta real es `SolicitudResource.php:651-653` → `:818-820` → `vendor/.../PreviaDeSupresion.php:19-27`. Además, `plan.md:53-64` afirma que siempre se llama a `rutaDeAcreditacion()`, pero `CreateSolicitud.php:89-91` la llama condicionalmente, como ya prueba `PanelArcopTest.php:555-577`. Los rangos `PanelArcopTest.php:730-761`, `:763-781` y `:800-824` tampoco corresponden a los tres tests en `HEAD` (`:751`, `:784`, `:821`).  
   **Corrección:** actualizar las citas y marcar el diagnóstico anterior como histórico.

3. **El rojo no está aislado ni valida su razón.** `plan.md:287-289` usa `/tmp/sr-r3.php` fijo, sin `trap`, puede sobrescribir/eliminar un temporal ajeno y puede dejar `src/` mutado si el proceso se interrumpe. Además, `verificar.sh --rojo` acepta cualquier salida distinta de cero; no comprueba automáticamente `3 failed` ni la ausencia del error de Mockery que el plan declara obligatoria.  
   **Corrección:** usar `mktemp`, restauración con `trap`, comprobar hash/diff tras restaurar y hacer que el comando valide explícitamente `3 failed` y que no aparezca `but no expectations were specified`.

4. **El remoto incumple la exigencia de `--fail-on-incomplete`.** `plan.md:95-97` reconoce el defecto y lo difiere, pero `origin/develop:.github/workflows/bancos-navegador.yml:140-156` ejecuta Pest solo con `--fail-on-skipped`; `origin/develop:.github/workflows/ci.yml:52-53` tampoco usa ambos flags. El chequeo JUnit solo detecta saltos, por lo que una corrida incompleta podría quedar en `pass`.  
   **Corrección:** corregir los workflows antes de sellar, o convertir explícitamente esa actualización en dependencia bloqueante del plan; no dejarla fuera de alcance.

5. **Dependencia no protegida del worktree sucio.** `git status` muestra `M tests/PanelArcopTest.php`, y esos cambios no están en `HEAD`; el commit de `plan.md:299` incluirá todas las modificaciones actuales de ese archivo mediante `--only`, sin comprobar que sean exactamente 2b–2d.  
   **Corrección:** añadir una precondición que valide el diff esperado y aborte ante cualquier hunk adicional, o separar primero los cambios previos en un commit verificable.

CRITICA: OBJECIONES
```



PLAN_LISTO
