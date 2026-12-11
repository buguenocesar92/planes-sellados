# Plan

Cerrar los hallazgos de las auditorías de seguridad de las cinco ramas que forman el release R6 (`release/claude-integracion-6-20261119`) antes de publicarlo.

## Diagnóstico

Auditorías del 19-nov, una por rama, sobre sus diffs. Ninguna con hallazgos altos. Se corrigen aquí los medios y bajos que tienen corrección acotada. Las rutas y líneas son las que dieron los auditores sobre cada rama de origen; en esta rama integrada pueden haberse movido: confírmalas leyendo el código antes de tocar.

1. **Emergencia de `/denuncia` (rama pulido, B-1).** `resources/js/publico/components/denuncia/Emergencia.tsx:224-238` y `:457-461`: en el paso de confirmación, el primer Enter envía el `<form>` y `alEnviarElFormulario` lleva el foco al botón «Enviar aviso de emergencia» (`type="button"`, `onClick={pedirUbicacionYEnviar}`). Un segundo Enter, o la repetición automática de la tecla, cae sobre ese botón y el navegador lo trata como clic: se pide la ubicación sin el gesto explícito que el propio archivo promete (líneas 15-19, Ley 21.719). Los tests actuales (`Emergencia.enter.test.tsx`) usan `fireEvent.submit` y no simulan esa secuencia.
2. **Sondeo de salud (rama vigilancia, A-1, A-2, A-3).**
   - A-1: `bootstrap/app.php:94` (`/salud/avisos`) y `:79` (`/salud`) usan `throttle:N,M` sin prefijo; Laravel arma la llave como `sha1(dominio|ip)`, compartida con la descarga del APK (`routes/api.php:112`) y con el grupo `/ubicacion/{token}` (`routes/web.php:291`, tope 10). Diez sondeos con token basura dejan a esa IP sin poder abrir el enlace de ubicación de un afectado durante un minuto.
   - A-2: el tope corre antes de validar el secreto: quien comparta IP con el monitor le agota el cupo y provoca alertas falsas (429), y el 429 delata que la ruta existe.
   - A-3: `app/Support/Salud/VigilanciaDeAvisos.php:84-86`: si `queue.default` no es `redis`, el sondeo responde 200 `no_aplica` (falla abierto).
3. **Posible mismo hecho (rama denuncias repetidas, B-1, B-2, B-3).**
   - B-1: `app/Http/Controllers/Consola/MismoHechoController.php:29` y `:49` exigen `despachar_incidente` pero no la policy `view` de los dos incidentes; una cuenta con despachar y sin ver recibiría candidatos de un incidente que no puede abrir.
   - B-2: `app/Support/Consola/PosibleMismoHecho.php:53`: `get()` sin tope en SQL y sin índice `(tipo_incidente_id, created_at)`; el filtro de distancia y el `take(5)` van después, en PHP.
   - B-3: `MismoHechoController.php:38`: `firstOrCreate` no es atómico; dos descartes simultáneos del mismo par dan 500 en vez de 409.
4. **Trazabilidad (rama trazabilidad, M-1, B-1, B-2).**
   - M-1 (media): `app/Support/Trazabilidad/PlazoDeRetencion.php` (~línea 599 del diff): `env()` convierte `true` en booleano y `filter_var(true, FILTER_VALIDATE_INT)` da `1`; un `LECTURAS_CONSERVAR_DIAS=true` o `TELEFONOS_DE_TERRENO_CONSERVAR_DIAS=true` se lee como 1 día y la purga borra de verdad, contra lo que promete la clase.
   - B-1: `app/Support/Trazabilidad/RegistroDeLecturas.php` (~690-691): la marca `expuso_datos_del_denunciante` no cuenta `reportado_por` (el nombre), que el panel sí muestra (`IncidenteForm.php`, sección «Quién avisa»).
   - B-2: `config/trazabilidad.php` y `RegistroDeLecturas.php` (~713-720): la ventana del antirrebote no tiene tope; un valor enorme deja una sola fila por año.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son guardas, prefijos de limitador, una autorización adicional, un índice y validaciones de configuración.

## Tarea 1

Emergencia: la ubicación solo se pide con un gesto explícito sobre el botón, nunca por Enter repetido.

- En el paso de confirmación, la activación del botón «Enviar aviso de emergencia» se ignora si llega por una tecla con `repeat` o dentro de los 500 ms siguientes a que el foco saltó al botón desde el envío del formulario (marca de tiempo en un `ref`). Un clic o toque sobre el botón, o Enter/Espacio pulsados deliberadamente después de ese margen, siguen funcionando igual. Agrega además un candado en un `ref` contra doble envío (no depender solo del estado de React).
- No cambies textos ni el resto del flujo.

Tests de aceptación en `resources/js/publico/components/denuncia/Emergencia.enter.test.tsx` (o un archivo vecino nuevo), con `@testing-library/user-event` y los ayudantes que ese archivo ya usa para montar `Emergencia` (léelos; no inventes props):

1. `dos Enter seguidos en el teléfono no piden la ubicación`: se abre la emergencia, se escribe un teléfono válido y `await user.keyboard('{Enter}{Enter}')`; `navigator.geolocation.getCurrentPosition` (doble con `vi.fn`) no fue llamado.
2. `Enter mantenido (repetido) no pide la ubicación`: igual, con un `keydown` con `repeat: true` sobre el botón enfocado.
3. `un clic en el botón sí pide la ubicación` (control).
4. `Enter pulsado sobre el botón después del margen sí pide la ubicación` (control, con temporizadores falsos avanzando 600 ms).

Verificación:

```bash
bash "$S/verificar.sh" r6-ajustes-de-auditoria 1 --rojo 'npx vitest run resources/js/publico/components/denuncia/Emergencia'
bash "$S/verificar.sh" r6-ajustes-de-auditoria 1 'npx vitest run resources/js/publico'
```

Commit: `fix(denuncia): la ubicación de emergencia solo se pide con un gesto explícito, no con Enter repetido`.

## Tarea 2

Sondeo de salud: limitadores propios y falla cerrada.

- A-1: cada ruta con `throttle` anónimo pasa a tener llave propia: `/salud`, `/salud/avisos`, la descarga del APK y el grupo `/ubicacion/{token}` (prefijo como tercer parámetro de `throttle:` o limitador con nombre, siguiendo el patrón de `routes/api.php` que ya usa prefijos). No cambies los números de cada tope.
- A-2: en `/salud` y `/salud/avisos`, el tope que protege contra fuerza bruta cuenta solo las peticiones rechazadas por secreto inválido; las peticiones con el secreto correcto tienen su propio tope, más generoso, que un tercero sin el secreto no puede agotar. Sin el secreto correcto la respuesta sigue siendo 404 (no 429) mientras no se supere el tope de fallos.
- A-3: en producción (`app()->isProduction()`), `no_aplica` responde 503; fuera de producción se mantiene como está.

Tests de aceptación en `tests/Feature/SaludDeAvisosTest.php` (helpers y forma de configurar el secreto que ese archivo ya usa):

```php
it('el sondeo no gasta el cupo del enlace de ubicación', function () {
    config(['alertas-tecnicas.sondeo.token' => str_repeat('a', 32)]);
    for ($i = 0; $i < 10; $i++) {
        $this->getJson('/salud/avisos', ['X-Secret-Token' => 'malo'])->assertNotFound();
    }
    $this->get('/ubicacion/gracias')->assertStatus(200);
});

it('un tercero sin token no le agota el cupo al monitor', function () {
    config(['alertas-tecnicas.sondeo.token' => $t = str_repeat('b', 32)]);
    for ($i = 0; $i < 30; $i++) {
        $this->getJson('/salud/avisos');
    }
    expect($this->getJson('/salud/avisos', ['X-Secret-Token' => $t])->status())->not->toBe(429);
});

it('en producción, sin cola redis, el sondeo no dice que todo está bien', function () {
    config(['alertas-tecnicas.sondeo.token' => $t = str_repeat('c', 32), 'queue.default' => 'database']);
    app()->detectEnvironment(fn () => 'production');
    $this->getJson('/salud/avisos', ['X-Secret-Token' => $t])->assertStatus(503);
});
```

Si `/ubicacion/gracias` no es una ruta real del grupo `/ubicacion`, usa la ruta pública de ese grupo que responda 200 sin datos (búscala en `routes/web.php`) y dilo en `reporte.md`. Si cambiar el entorno a producción en el tercer test rompe el arranque del test por otras razones, usa el mecanismo que el repo ya use en otros tests para simular producción.

Verificación:

```bash
bash "$S/verificar.sh" r6-ajustes-de-auditoria 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/SaludDeAvisosTest.php'
bash "$S/verificar.sh" r6-ajustes-de-auditoria 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="alud|bicacion|APK|Apk" tests/Feature'
```

Commit: `fix(salud): limitadores propios para el sondeo y falla cerrada sin cola redis en producción`.

## Tarea 3

Posible mismo hecho: autorización por incidente, consulta acotada y descarte atómico.

- B-1: el descarte exige además `Gate::authorize('view', $incidente)` y `Gate::authorize('view', $otro)`; si falla, 403 y no se crea nada ni se devuelven candidatos.
- B-2: migración aditiva nueva con índice `(tipo_incidente_id, created_at)` en `incidentes` (con su SQL manual en `docs/migraciones/`, generado con `migrate --pretend`, como el de `descartes_de_mismo_hecho`), y un tope en SQL (`limit(200)`) antes del filtro en PHP, ordenado por cercanía en el tiempo para que el tope no descarte a los más relevantes.
- B-3: el descarte usa `createOrFirst()` o captura `UniqueConstraintViolationException`; un descarte simultáneo del mismo par responde 409 (o el mismo éxito idempotente que la primera petición: elige uno, justifícalo en `reporte.md`, y que no sea 500).

Tests de aceptación en `tests/Feature/Consola/DescartarMismoHechoTest.php` (o donde estén hoy; usa sus helpers `dosAvisosCercanosDelMismoTipo()` y `usuarioConMfa()` u otros que ya existan con esa función):

```php
it('no deja descartar ni leer candidatos sin poder ver el incidente', function () {
    Feature::activate(PosibleMismoHecho::INTERRUPTOR);
    [$a, $b] = dosAvisosCercanosDelMismoTipo();
    $usuario = usuarioConMfa();
    $usuario->givePermissionTo(['access_panel_admin', Permisos::DESPACHAR_INCIDENTE]);

    $this->actingAs($usuario)
        ->postJson(route('consola.sala.mismo_hecho.descartar', ['incidente' => $a, 'otro' => $b]))
        ->assertForbidden();

    expect(DescarteDeMismoHecho::count())->toBe(0);
});

it('descartar dos veces el mismo par no da error de servidor', function () {
    // el par ya descartado se vuelve a enviar: la respuesta no es 500
});
```

Completa el segundo test con el mismo arreglo que el primero más un descarte previo insertado directamente, y afirma que el estado no es 500 y que hay exactamente una fila. Agrega en `PosibleMismoHechoTest` un caso que fije que la consulta lleva tope (por ejemplo, con 250 avisos del mismo tipo en la ventana, `de()` ejecuta una sola consulta de candidatos y no hidrata más de 200 modelos; usa `DB::listen` o el contador de modelos que el repo ya tenga).

Verificación:

```bash
bash "$S/verificar.sh" r6-ajustes-de-auditoria 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="ismoHecho" tests/Feature'
bash "$S/verificar.sh" r6-ajustes-de-auditoria 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="ismoHecho|Emergencia" tests/Feature'
```

Commit: `fix(consola): el descarte de mismo hecho exige ver ambos incidentes, consulta acotada e idempotente`.

## Tarea 4

Trazabilidad: plazos estrictos, marca completa y antirrebote con tope.

- M-1: `PlazoDeRetencion::deConfig` acepta solo enteros positivos o strings que cumplan `/^\d+$/`; un booleano (`true`/`false`) o cualquier otro tipo es inválido y el comando falla sin borrar nada (como hoy con `'abc'`).
- B-1: la marca `expuso_datos_del_denunciante` es verdadera también cuando el incidente trae `reportado_por` y la pantalla lo muestra.
- B-2: la ventana del antirrebote se acota a 60 minutos como máximo (un valor mayor se trata como 60; 0 o negativo sigue anotando todo).

Tests de aceptación en `tests/Feature/Trazabilidad/` (helpers existentes `filaDeBitacoraDeHace`, `existeEnLaBitacora` u otros que ya estén):

```php
it('un plazo booleano falla y no borra nada', function () {
    $antigua = filaDeBitacoraDeHace(5, RegistroDeLecturas::CANAL, 'abrió la ficha de un incidente en la sala');
    config([PurgarLecturas::CLAVE => true]);
    $this->artisan('lecturas:purgar')->assertFailed();
    expect(existeEnLaBitacora($antigua))->toBeTrue()
        ->and(Activity::where('log_name', 'retencion')->count())->toBe(0);
});
```

Agrega `true` y `false` al dataset de valores inválidos de las dos suites de purga (lecturas y teléfonos, si la de teléfonos existe en esta rama). Agrega un test de la marca con solo `reportado_por` (abre la edición por HTTP, como los tests vecinos, y afirma `properties['expuso_datos_del_denunciante'] === true`) y uno del tope del antirrebote (ventana configurada en 100000 minutos, `Carbon::setTestNow` avanzado 61 minutos, dos aperturas → dos filas).

Verificación:

```bash
bash "$S/verificar.sh" r6-ajustes-de-auditoria 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Trazabilidad'
bash "$S/verificar.sh" r6-ajustes-de-auditoria 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Trazabilidad'
```

Commit: `fix(trazabilidad): plazos estrictos, la marca cuenta el nombre y el antirrebote tiene tope`.

## Tarea 5

El historial de Salud del sistema se poda solo (hallazgo de la medición de producción del 19-nov).

Diagnóstico: en producción `health_check_result_history_items` es la tabla más grande de la base: unas 758.000 filas y 129 MB, con filas desde el 1-oct, aunque `config/health.php:18` dice `keep_history_for_days => 5`. `HealthCheckResultHistoryItem` usa `MassPrunable` (vendor `spatie/laravel-health/src/Models/HealthCheckResultHistoryItem.php:27,44`), pero nadie agenda su poda: `routes/console.php:301` solo agenda `model:prune` para `MonitoredScheduledTaskLogItem`.

- Agenda en `routes/console.php`, con el mismo patrón y comentario del bloque de la línea ~288-305, `Schedule::command('model:prune', ['--model' => HealthCheckResultHistoryItem::class])` diario a las 02:10, `withoutOverlapping()`, `monitorName('purga-historial-de-salud')`, `graceTimeInMinutes(60)`. Si el repo tiene un test que fija la lista de tareas agendadas o de monitores (búscalo: `grep -rln "monitorName\|purga-bitacora-del-vigilante" tests/`), agrégale la nueva.
- En `docs/DESPLIEGUE.md` anota que la primera corrida borra del orden de 750.000 filas en lotes (`MassPrunable`), en la madrugada, y la consulta de solo lectura para comprobar el conteo antes y después.

Test de aceptación (en el test de tareas agendadas existente o uno nuevo `tests/Feature/PodaDelHistorialDeSaludTest.php`): con `keep_history_for_days` en 5, crea filas de historial de hace 10 días y de hace 1 día (con el modelo o `DB::table`), ejecuta `$this->artisan('model:prune', ['--model' => HealthCheckResultHistoryItem::class])` y afirma que quedan solo las recientes; y un caso que afirme que el planificador tiene un evento cuyo comando contiene `model:prune` y `HealthCheckResultHistoryItem` (inspeccionando `app(Schedule::class)->events()`).

Verificación:

```bash
bash "$S/verificar.sh" r6-ajustes-de-auditoria 5 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="istorialDeSalud|areasVigiladas|areasAgendadas" tests/Feature'
bash "$S/verificar.sh" r6-ajustes-de-auditoria 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="istorialDeSalud|areasVigiladas|areasAgendadas|ocumentacionAlDia" tests/Feature'
```

Commit: `fix(salud): el historial de Salud del sistema se poda a diario, como dice su configuración`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" r6-ajustes-de-auditoria final '<comando>'`:

```bash
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*
npm run test:js
node --test tests/js/*.test.js
npx tsc --noEmit
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

La suite Pest va en esas dos mitades. Si en la raíz del worktree hay un archivo de entorno creado por el arnés de E2E, bórralo antes de Pest. Agrega al CHANGELOG (sección sin publicar) una línea por tarea.

## Fuera de alcance

- El mismo patrón `(int) env(...)` en `config/avisos.php` y `config/consola.php` (anotado para otro plan).
- Trazar la lectura de relato y dirección fuera de la ficha (listado del panel, tablero de la sala, app de terreno): pregunta abierta a Jurídica.
- Cambios de texto o de diseño de las pantallas.

PLAN_LISTO
