# nucleo-caja-r3: un test que fija la desviación 3 de r2 (el fiado mixto carga solo la parte a crédito)

## Por qué existe este r3 (léelo primero)

- En r2 el constructor corrigió un error del plan `nucleo-caja`, y lo dejó documentado (reporte de r2, desviación 3).
  - El plan decía `cargar($clienteId, $monto, $cobro)`. Con un pago mixto (efectivo + crédito), eso habría cargado al cliente también lo que pagó en efectivo.
  - La implementación carga el monto del pago con medio `credito_cliente` (`presets/modulos/caja/src/Caja.php:261-264`, `cargar(..., $pago->monto, $cobro)`).
- La corrección es buena, pero ningún test la fija: todos los fiados del plan son 100 % a crédito. Es un cambio de comportamiento sobre dinero, en zona sensible, y sin test. Este r3 agrega solo ese test.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

- `SolicitudDeCobro` (`presets/modulos/caja/src/Solicitudes/SolicitudDeCobro.php:22-31`) recibe `destino`, `monto`, `pagos`, `claveIdempotencia`, `caja`, `naturaleza`, `efectivoRecibido` y `clienteId`. El efectivo exige la sesión abierta de `caja`.
- `cobrar` crea un cobro por cada pago. El cargo a la cuenta lleva como origen el cobro del pago a crédito (`Caja.php:255-264`).
- `CuentaCorrienteFalsa::$cargos` registra `[clienteId, monto, origenId]` (ver el test «el fiado carga la cuenta del cliente…» de `CreditoClienteTest.php`).

## Patrones de diseño (Refactoring Guru)

No aplica: es un test.

## Reglas duras para el constructor

- Solo agregas el caso nuevo al final de `tests/Generador/Modulos/Caja/CreditoClienteTest.php`. No tocas `presets/` (salvo el cambio temporal del rojo, restaurado por `trap`).
- Antes de cada Pest: `export APP_KEY="base64:$(head -c32 /dev/urandom | base64)"`, nueva en cada corrida y solo en el entorno. No crees ni leas `.env`.
- Sin Docker. Pest por `~/bin/carga-segura`, sin subir `CARGA_MAX_*` y sin envolverte a ti mismo. Sin composer.
- `verificacion.txt` solo se anexa. Commit con `git commit --only -- <ruta>`, en español y sin atribución a IA. Sin push y sin PR.

## Tarea 1: el fiado mixto carga solo la parte a crédito

Caso nuevo al final de `CreditoClienteTest.php` (usa los `use` que el archivo ya tiene):

```php
it('en un pago mixto el fiado carga a la cuenta solo la parte a crédito, no el total', function () {
    $cc = new CuentaCorrienteFalsa;
    app()->instance(CuentaCorriente::class, $cc);
    $caja = app(Caja::class);
    $caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $r = $caja->cobrar(new SolicitudDeCobro(
        destino: CobrableDePrueba::create(['total' => 1000]),
        monto: Dinero::clp(1000),
        pagos: [
            new PagoSolicitado(Medio::Efectivo, Dinero::clp(300)),
            new PagoSolicitado(Medio::CreditoCliente, Dinero::clp(700), 'fiado'),
        ],
        claveIdempotencia: 'mix1', caja: 'caja-1', clienteId: 'CLI-1',
    ));
    $credito = collect($r->cobros)->first(fn ($c) => $c->medio === Medio::CreditoCliente);
    expect($credito)->not->toBeNull()
        ->and($cc->cargos)->toBe([['CLI-1', 700, $credito->id]])
        ->and($caja->esperado($caja->sesionAbierta('caja-1'))->clp)->toBe(300);
});
```

`Dinero` expone el monto en `->clp` (`presets/modulos/comun/src/Dinero/Dinero.php:18`). `PagoSolicitado` tiene la referencia opcional (`Solicitudes/PagoSolicitado.php:17-21`). El esperado de caja sube solo por el efectivo (300).

Verificación. El rojo se hace **en el sitio**: cambia temporalmente el monto cargado por el total de la solicitud y restáuralo siempre con `trap`.

```bash
bash $S/verificar.sh nucleo-caja-r3 1 --rojo 'bash -c '"'"'trap "git checkout HEAD -- presets/modulos/caja/src/Caja.php" EXIT; sed -i "s/->cargar((string) \$s->clienteId, \$pago->monto, \$cobro)/->cargar((string) \$s->clienteId, \$s->monto, \$cobro)/" presets/modulos/caja/src/Caja.php && grep -q "\$s->monto, \$cobro)" presets/modulos/caja/src/Caja.php && DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r3-rojo -- ./vendor/bin/pest tests/Generador/Modulos/Caja/CreditoClienteTest.php --fail-on-skipped --fail-on-incomplete'"'"''
bash $S/verificar.sh nucleo-caja-r3 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r3-verde -- ./vendor/bin/pest tests/Generador/Modulos/Caja/CreditoClienteTest.php tests/Generador/Modulos/Caja/SinThrowsDeModuloTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r3 1 './vendor/bin/pint --test tests/Generador/Modulos/Caja/CreditoClienteTest.php'
```

Criterios de aceptación:
- El rojo sale distinto de 0 **solo** por el caso nuevo (cargo de 1000 en vez de 700), no por un error de arranque. `Caja.php` queda como en HEAD (`git status` sin cambios en `presets/`).
- Si el `grep -q` del rojo falla porque la línea 264 está escrita de otra forma, ajusta **solo** la expresión del `sed` para que cargue `$s->monto`, y dilo en el commit.
- El verde sale con 0, sin saltos.

Commit: `test(caja): el fiado de un pago mixto carga solo la parte a crédito`.

## Verificación final

- `bash $S/verificar.sh nucleo-caja-r3 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-caja-r3 final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh nucleo-caja-r3 final 'test -z "$(git status --short)"'`

## Revisión

Va con nucleo-caja y r2, en zona sensible: queda PROVISIONAL hasta la confirmación de otra casa. No se lanza `revisar` mientras Actions siga bloqueado.

## Fuera de alcance

- Cambios en `presets/`. La implementación de r2 ya hace lo correcto.
- Las demás desviaciones de r2 (2, 4, 5, 6, 7, 8 y 9): las evalúa el revisor con el reporte de r2.

PLAN_LISTO
