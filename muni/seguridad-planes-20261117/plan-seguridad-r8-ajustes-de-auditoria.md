# Plan

Cerrar los hallazgos de la auditoría de la integración R8 (`release/claude-integracion-8-20261120`) antes de desplegarla.

## Diagnóstico

Auditoría del 21-nov, revisando cada merge con `git show --remerge-diff`. Apta, sin altos. Confirma rutas y líneas antes de tocar.

1. **M-1 (media).** En el merge `415c9127` se resolvió el conflicto de `tests/Feature/HorizonConfiguradoTest.php` conservando solo un lado y se perdió el test «avisos conserva un proceso de respaldo en una ráfaga: supervisor-1 tiene más procesos que colas» (auditoría del 19-nov, A-B1). Hoy `config/horizon.php:414` está bien (`maxProcesses => 3` para dos colas), pero nada impide volver a bajarlo.
2. **B-3 (baja).** `config/horizon.php:383-385` dice «tope total de seis» y «supervisor-1 baja de tres a dos», contrario al código (3 procesos en `supervisor-1`, siete en total, 1 GB).
3. **B-1 (baja).** Desde el commit `c76afa5f`, `/sesion/actividad` (`routes/web.php:205`) lleva `mfa.fuerte`; a un administrador obligado le responde 302 a `mfa.metodos`, `fetch` sigue la redirección y `resources/js/sesion/apiDeActividad.ts:36` falla al leer JSON.
4. **B-2 (baja).** `resources/app-terreno/api.js:697` (`cupoDe`) clasifica `medicion` como `'acciones'`: un 429 de la medición fija `esperaHasta.acciones` (`api.js:634`) y retrasa el vaciado de la cola de acciones pendientes (incluido un pánico encolado sin señal, `terreno-nativo.js:931`); además cada medición entregada dispara `avisarAccionEntregada()`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son un test repuesto, un comentario, una respuesta JSON y un cupo propio.

## Tarea 1

M-1 y B-3.

- Repón en `tests/Feature/HorizonConfiguradoTest.php`:

```php
it('avisos conserva un proceso de respaldo en una ráfaga: supervisor-1 tiene más procesos que colas', function () {
    $supervisor = config('horizon.environments.production.supervisor-1');
    expect($supervisor['maxProcesses'] - count($supervisor['queue']))->toBeGreaterThanOrEqual(1);
});
```

- Corrige el comentario de `config/horizon.php:383-385` para que diga lo que hace el código.
- Demuestra el rojo bajando temporalmente `maxProcesses` a 2 en una copia de trabajo NO confirmada y registrando la corrida con `--rojo`; después restáuralo antes del commit.

Verificación:

```bash
bash "$S/verificar.sh" r8-ajustes-de-auditoria 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/HorizonConfiguradoTest.php'
```

Commit: `fix(integracion): vuelve el test que protege el proceso de respaldo de la cola de avisos`.

## Tarea 2

B-1 y B-2.

- Para peticiones que esperan JSON (`$request->expectsJson()`), `ExigirMetodoFuerte` responde 409 con un cuerpo JSON (`{"motivo":"metodo_fuerte_requerido"}`) en vez del 302; las navegaciones normales siguen redirigiendo. `apiDeActividad.ts` trata ese 409 sin reintentar en bucle.
- `cupoDe('medicion')` devuelve un cupo propio `'medicion'` con su entrada en `esperaHasta`; la medición no dispara `avisarAccionEntregada()`; el vaciado de la cola de acciones solo mira la espera del cupo `'acciones'`.

Tests de aceptación:
- Pest: con `metodo-fuerte-para-administradores` encendido y un administrador obligado (helpers de `InscripcionObligadaTest`), `getJson('/sesion/actividad')` → 409 con `motivo`; `get('/sesion/actividad')` sin JSON → 302 a `mfa.metodos`.
- Vitest: un 429 de `medicion` no retrasa el vaciado de la cola de acciones; una medición entregada no avisa acción entregada; `apiDeActividad` ante 409 no reintenta.

Verificación:

```bash
bash "$S/verificar.sh" r8-ajustes-de-auditoria 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="etodoFuerte|nscripcionObligada|ctividad" tests/Feature'
bash "$S/verificar.sh" r8-ajustes-de-auditoria 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="etodoFuerte|nscripcionObligada|ctividad" tests/Feature'
bash "$S/verificar.sh" r8-ajustes-de-auditoria 2 'npx vitest run resources/app-terreno resources/js/sesion'
```

Commit: `fix(integracion): el latido responde JSON al administrador obligado y la medición tiene cupo propio`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" r8-ajustes-de-auditoria final '<comando>'`:

```bash
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*
npm run test:js
npx tsc --noEmit
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Nunca pases a Pest un archivo y la carpeta que lo contiene juntos; nunca corras dos `seg-test.sh` a la vez. Una línea al CHANGELOG por tarea.

## Fuera de alcance

- Validar el servidor del APK en `apk.yml` (informativo; plan aparte).

PLAN_LISTO
