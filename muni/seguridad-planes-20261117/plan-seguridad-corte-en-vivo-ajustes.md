# Plan

Cerrar los hallazgos de la auditoría del plan `corte-en-vivo` antes de integrarlo: el aviso de revocación debe llegar antes que el corte del socket, un socket no debe pasar de una persona a otra, y el registro del corte debe decir su origen.

## Diagnóstico

Auditoría del 19-nov sobre `24195154..02f9d688`. Veredicto apta; un medio y tres bajos. Confirma rutas y líneas leyendo el código antes de tocar.

1. **M-1 (media).** Al quitar el rol de patrullero o al desvincular un funcionario, dentro de la transacción `CorteDeAccesoPorCambioDeRoles::alCambiarRoles()` llama a `sellar()`, que dispara `User::updated` (`app/Models/User.php` ~96) y registra el corte (`alConfirmar`) primero en la cola de afterCommit; después `CorteDeTerrenoEnVivo::deCuentas()` registra el aviso `sesion.revocada` (`ShouldDispatchAfterCommit`) y su propio `alConfirmar` se descarta por duplicado (`app/Support/CorteDeConexionesEnVivo.php` ~65-84). Al confirmar, corre primero `terminateUserConnections` y el aviso va a un socket ya cerrado: el teléfono sigue mostrando el turno hasta el siguiente sondeo. Igual en `app/Support/Acceso/DesvinculacionDeFuncionario.php` ~167. Los tests usan `Event::fake([SesionRevocada::class])` y no ven el orden.
2. **B-1 (baja).** `resources/app-terreno/turno.ts` (~3501): `salir()` no cierra el socket; Reverb guarda una sola identidad por socket (la primera firma con `user_id`), así que un socket que pasó de A a B sigue identificado como A hasta reconectar.
3. **B-2 (baja).** `CorteDeConexionesEnVivo::cortarCuenta()`: el `Log::warning` dice «Rescate del segundo factor…» para cualquier corte y guarda 120 caracteres del mensaje de la excepción (puede llevar host y puerto internos de Reverb).
4. **B-3 (baja).** `cortarCuenta()` llama directo a `getPusher()->terminateUserConnections()` sin consultar la marca de «broadcaster caído» que ya usa `GestorDeEmisionEnVivo`: con Reverb caído suma hasta 2 s por cuenta.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Un solo responsable ordena aviso y corte dentro del gestor que ya existe; el resto son una llamada, un mensaje y una guarda.

## Tarea 1

M-1: el aviso siempre sale antes que el corte, sin importar quién pidió el corte primero.

- `CorteDeConexionesEnVivo` acepta, junto con la cuenta a cortar, «avisos previos» por cuenta; su callback de afterCommit emite primero los avisos registrados para esa cuenta y después corta. `CorteDeTerrenoEnVivo::deCuentas()` registra su aviso ahí en vez de despacharlo por su cuenta. Un corte pedido sin aviso sigue funcionando igual.
- El aviso se emite de forma síncrona respecto del corte (no puede quedar en una cola que lo entregue después del corte).

Tests de aceptación (Pest, en `tests/Feature/EnVivo/`), sin `Event::fake`, con un doble del cliente Pusher que anote el orden:

```php
it('al quitar el rol, el aviso sale antes que el corte', function () {
    $orden = new ArrayObject;
    $pusher = Mockery::mock(Pusher\Pusher::class);
    $pusher->shouldReceive('trigger')->andReturnUsing(function () use ($orden) { $orden->append('aviso'); return (object) []; });
    $pusher->shouldReceive('terminateUserConnections')->andReturnUsing(function () use ($orden) { $orden->append('corte'); return (object) []; });
    Broadcast::extend('doble-orden', fn () => new Illuminate\Broadcasting\Broadcasters\PusherBroadcaster($pusher));
    config()->set('broadcasting.connections.doble-orden', ['driver' => 'doble-orden']);
    config()->set('broadcasting.default', 'doble-orden');
    Broadcast::forgetDrivers();

    $this->actingAs($this->supervisor);
    UserResource::revocarAccesoDeTerreno($this->patrullero, ['motivo' => 'prueba de orden', 'quitar_rol' => true]);

    expect($orden->getArrayCopy())->toBe(['aviso', 'corte']);
});
```

Ajusta la preparación (`$this->supervisor`, `$this->patrullero`, firma de `revocarAccesoDeTerreno`) a lo que ya usa `CorteAlRevocarTerrenoTest.php`, y si el `PusherBroadcaster` del proyecto es una subclase propia (`EmisorConIdentidad`), usa esa. Agrega el mismo caso para `DesvinculacionDeFuncionario::desvincular()` y uno para la revocación directa por comando.

Verificación:

```bash
bash "$S/verificar.sh" corte-en-vivo-ajustes 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EnVivo'
bash "$S/verificar.sh" corte-en-vivo-ajustes 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EnVivo --filter="esvincul|evocar|orte" tests/Feature'
```

Si Pest rechaza archivo y carpeta juntos en un mismo comando, corre las dos partes por separado con dos líneas de verificación.

Commit: `fix(en-vivo): el aviso de sesión revocada sale siempre antes que el corte del socket`.

## Tarea 2

B-1, B-2 y B-3.

- `salir()` de la app de terreno llama a `desconectar()` del tiempo real (un socket por sesión).
- El registro del corte usa un mensaje neutro con un contexto `origen` que viaja desde quien lo pide (rescate MFA, revocación de terreno, cambio de roles, desvinculación), y en vez del mensaje de la excepción guarda solo su clase y código.
- `cortarCuenta()` consulta la marca de «broadcaster caído» de `GestorDeEmisionEnVivo` y, si está puesta, no intenta cortar (lo anota con su origen).

Tests de aceptación:
- Vitest en el test de `salir` de la app: tras `salir()`, se llamó a `desconectar()`.
- Pest: con `Log::spy()` y un doble que lanza en `terminateUserConnections`, el mensaje no contiene «Rescate» y lleva `origen`; con la marca de caído puesta, no se llama a `terminateUserConnections`.

Verificación:

```bash
bash "$S/verificar.sh" corte-en-vivo-ajustes 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EnVivo'
bash "$S/verificar.sh" corte-en-vivo-ajustes 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EnVivo'
bash "$S/verificar.sh" corte-en-vivo-ajustes 2 'npx vitest run resources/app-terreno'
```

Commit: `fix(en-vivo): un socket por sesión, registro con origen y sin intentar cortar con Reverb caído`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" corte-en-vivo-ajustes final '<comando>'`:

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

Si en la raíz hay un archivo de entorno creado por el arnés de E2E, bórralo antes de Pest. Una línea al CHANGELOG por tarea.

## Fuera de alcance

- Escalado de Reverb con Redis.
- `REVERB_APP_ACCEPT_CLIENT_EVENTS_FROM` en producción (se verifica en el despliegue, no en código).

PLAN_LISTO
