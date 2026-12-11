# Plan

Cerrar los hallazgos de la auditoría del GPS nativo (envío por lotes, traspaso, un reportero por turno, captura propia) antes de integrar la cadena en el release R8.

## Diagnóstico

Auditoría del 20-nov sobre `15a01c0a..c0600407` de `feature/claude-posiciones-en-vivo-20261118`. Apta con los interruptores apagados; **no apta para encender `un-reportero-por-turno`** hasta corregir M-1. Confirma rutas y líneas leyendo el código antes de tocar.

1. **M-1 (media).** El reportero puede ocultar la posición real del otro teléfono:
   - `app/Services/Terreno/ReporteroDelTurno.php:95-98`: el reportero «late» con cualquier petición.
   - `app/Http/Controllers/Api/PatrulleroController.php:789` (lote) y `:683-687` (punto suelto): `alRecibirRastro()` se llama aunque no quede ningún punto válido.
   - `app/Support/Terreno/DecisionDeRastro.php:27-30`: lo que manda el teléfono de reserva después de `reportero_desde` se descarta en vez de guardarse.
   Un conductor que manda cada menos de 45 s un lote con puntos inválidos, repetidos o viejos mantiene el rol y los puntos reales del acompañante se pierden (evidencia del recorrido).
2. **B-1 (baja).** `resources/app-terreno/rastro-nativo.js:213-216` dice que tras un 401 la cola nativa se conserva, pero `turno.ts:1373-1374` ejecuta `salir()` ante cualquier 401 y `salir()` → `detenerGpsDeFondo()` destruye la cola (`terreno-nativo.js:320`): un token vencido tras horas sin señal borra el tramo sin señal.
3. **B-2 (baja).** `android/.../ServicioDeRastro.java:121-158` y `CanalDelRastro.java:283-286`: el servicio solo se detiene en la pasada que recibe el 403 `sin_turno`; con el teléfono quieto y el latido en 0 sigue capturando con GPS de alta precisión tras un cierre remoto del turno. El tope de 12 h solo rige cuando Android relanza el servicio.
4. **B-3 (baja).** `android/.../ReglasDeSubida.java:31` acepta cualquier subdominio de `municipalidadgraneros.cl` (`([a-z0-9-]+\.)*municipalidadgraneros\.cl`); debería ser el host exacto horneado en el build.
5. **B-4 (baja).** `android/.../TransporteHttpDelRastro.java:91-103` no lee `reporta` de la respuesta: el teléfono de reserva sigue subiendo todo y el servidor lo omite.
6. **B-5 (baja).** `ReporteroDelTurno.php:123`: lotes del teléfono de reserva que llegan antes que su pánico se descartan. Lo cierra la corrección de M-1 (guardar siempre).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son condiciones en reglas existentes, un temporizador y un campo leído de una respuesta.

## Tarea 1

M-1 y B-5: el latido solo cuenta con un punto válido y nuevo, y lo del teléfono de reserva siempre se guarda.

- `alRecibirRastro()` (o el punto donde se late) se llama solo si el lote o el punto dejó al menos un punto aceptado y más reciente que la última posición guardada del turno.
- Los puntos del teléfono que no es reportero se GUARDAN siempre en `posiciones_vehiculo` (son evidencia); lo único que se omite para ellos es la difusión a la sala. La respuesta a APK antiguos sigue siendo compatible (`omitidos` puede seguir existiendo para lo no difundido; documenta el cambio de significado si lo hay).
- Con el interruptor apagado, el comportamiento no cambia.

Tests de aceptación (Pest, en `tests/Feature/` junto a `RelevoDelReporteroTest.php`, con sus mismos helpers; léelos antes):

```php
it('un lote sin puntos válidos del reportero no le renueva el latido ni le quita el relevo a la reserva', function () {
    Feature::activate('un-reportero-por-turno');
    [$turno, $conductor, $acompanante] = turnoConDosOcupantes();
    $this->actingAs($conductor, 'sanctum')->getJson('/api/patrullero/turno');
    $this->travel(50)->seconds();
    foreach (range(1, 5) as $i) {
        $this->actingAs($conductor, 'sanctum')->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [['latitud' => 0, 'longitud' => 0]]]);
        $this->actingAs($acompanante, 'sanctum')->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [puntoValidoAhora()]]);
        $this->travel(10)->seconds();
    }
    expect($turno->fresh()->reportero_user_id)->toBe($acompanante->id);
    expect(PosicionVehiculo::where('turno_id', $turno->id)->count())->toBeGreaterThan(0);
});
```

Ajusta los nombres de los helpers (`turnoConDosOcupantes`, `puntoValidoAhora`) a los que existan en ese archivo; si no existen con ese nombre, créalos en el mismo archivo con lo que ya hace el test vecino. Agrega: «los puntos del teléfono de reserva se guardan aunque no se difundan» (cuenta filas y comprueba con `Event::fake` que no se difunde) y «un lote de reserva anterior al pánico se guarda».

Verificación:

```bash
bash "$S/verificar.sh" gps-nativo-ajustes 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="eportero|elevo" tests/Feature'
bash "$S/verificar.sh" gps-nativo-ajustes 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="eportero|elevo|astro|bicacion" tests/Feature'
```

Commit: `fix(terreno): el reportero solo late con puntos válidos y lo del teléfono de reserva siempre se guarda`.

## Tarea 2

B-1 y B-2: un 401 no borra el tramo sin señal, y el servicio no sigue capturando sin turno.

- Ante un 401, la app cierra la sesión pero CONSERVA la cola nativa cifrada; se borra solo al cerrar sesión de forma explícita, al cerrarse el turno, o cuando ingresa un usuario distinto en ese teléfono (la huella del token cambia). Si ingresa el mismo usuario, la cola se reanuda y se sube. Corrige el comentario de `rastro-nativo.js` para que describa lo que pasa.
- `ServicioDeRastro` tiene un tope de 12 h también mientras el proceso sigue vivo (temporizador inyectable), y la relectura del turno que vuelve sin patrulla llama a `RastroNativo.detener()`.

Tests de aceptación:
- Vitest (en `borrado-al-salir.test.ts` o el archivo vecino del cierre de sesión): un 401 en `cargarTurno()` con `pendientes > 0` no llama `RastroNativo.detener({ borrar: true })`; un cierre de sesión explícito sí; un ingreso de otro usuario sí.
- JUnit en `android/app/src/test/` (patrón de `ReglasDeCapturaTest`): la sesión de captura vence a las 12 h aunque el proceso siga vivo.
- Vitest: si `GET /turno` vuelve sin patrulla, se llama `RastroNativo.detener()`.

Verificación:

```bash
bash "$S/verificar.sh" gps-nativo-ajustes 2 --rojo 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" gps-nativo-ajustes 2 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" gps-nativo-ajustes 2 'cd android && ./gradlew --offline testDebugUnitTest'
```

Si `--offline` falla por una dependencia que no está en caché, repite sin `--offline` y anótalo en `reporte.md`.

Commit: `fix(terreno): un 401 conserva el tramo sin señal y la captura no sigue sin turno`.

## Tarea 3

B-3 y B-4: host exacto y la subida nativa respeta `reporta`.

- `ReglasDeSubida` acepta solo el host exacto horneado en el build (`BuildConfig` o el recurso donde la app ya guarda su servidor; búscalo), en `https`, sin puerto ni ruta; en el APK depurable mantiene lo que hoy permite para pruebas locales.
- `TransporteHttpDelRastro` lee `reporta` de la respuesta; si es `false`, la subida nativa deja de enviar lotes (los conserva en la cola local con su tope) y vuelve a intentar al plazo que ya usa la app web para preguntar si le toca reportar, o cuando la respuesta diga `reporta: true`. El pánico se envía siempre.

Tests de aceptación (JUnit): un subdominio distinto del horneado se rechaza; el host exacto se acepta; con `reporta:false` el siguiente lote no se envía antes del plazo; un pánico se envía igual.

Verificación:

```bash
bash "$S/verificar.sh" gps-nativo-ajustes 3 --rojo 'cd android && ./gradlew --offline testDebugUnitTest'
bash "$S/verificar.sh" gps-nativo-ajustes 3 'cd android && ./gradlew --offline testDebugUnitTest'
```

Commit: `fix(rastro): la subida nativa solo habla con el servidor horneado y respeta reporta`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" gps-nativo-ajustes final '<comando>'`:

```bash
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia
npm run test:js
npx tsc --noEmit
cd android && ./gradlew --offline testDebugUnitTest
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Si en la raíz hay un archivo de entorno creado por el arnés de E2E, bórralo antes de Pest. Nunca pases a Pest un archivo y la carpeta que lo contiene en el mismo comando. Una línea al CHANGELOG por tarea.

## Fuera de alcance

- I-1 (comentario de la migración) e I-2 (reapertura de turnos, hoy inexistente).
- Encender interruptores.

PLAN_LISTO
