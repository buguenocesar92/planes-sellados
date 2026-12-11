# Plan v2: el test de trabajo igual mide cada rechazo con la ventana de la bitácora en el mismo estado

## Objetivo

CI de `release/claude-r6-20261127` (HEAD c299a171) rojo en
`tests/Feature/IngresoConElMismoTrabajoTest.php:151` («el rechazo hace las mismas consultas exista o no
la cuenta», casos `web` y `panel`). Dejarlo verde sin debilitar la aserción de igualdad (`toBe`).

## Diagnóstico

- Reproducido local (base MariaDB propia): 2 failed. La medición de `nadie@ejemplo.invalid` trae
  `insert into activity_log …` y la de `ana@ejemplo.invalid` no.
- `app/Providers/AppServiceProvider.php:880-903`: el listener de `Failed` llama a
  `BitacoraDeRechazos::anotar('login:'.$guard, …)` con dimensiones `ip` (siempre la misma en el test) y
  `cuenta` = `HuellaDeCuenta::paraLimitador($correo)` (HMAC del correo normalizado,
  `app/Support/Seguridad/HuellaDeCuenta.php:42-45`): **no consulta si la cuenta existe**.
- `app/Support/Seguridad/BitacoraDeRechazos.php:55-90`: la rama depende sólo de los contadores por
  ventana de 60 s: `n===1` en todas las dimensiones → fila de siempre (línea 77); `n===2` en una
  dimensión → fila agregada (línea 82, `abrirFilaAgregada`, insert); `n>=4` potencia de dos →
  `subirLaCota` (línea 84, select + update). Nada de eso mira la existencia de la cuenta.
- En el test (líneas 142-153): `calienta` es el rechazo 1 de la IP en la ventana, `nadie` el 2
  (abre fila agregada por IP → insert), `ana` el 3 (nada), `fuera` el 4 (subirLaCota), etc. La
  diferencia la produce el **orden dentro de la ventana**, no la cuenta: caso (a) del encargo, no
  es un oráculo de existencia. `terreno` no falla porque `TokenTerrenoController.php:375` escribe
  una fila por rechazo sin agregar.
- Choque entre #346 (ingreso en tiempo constante) y #367 (bitácora agregada por ventana, B-4).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de un test que mide con estado
  compartido distinto; no hay código de producto que cambie.

## Tarea 1: medir cada correo en una ventana nueva con los mismos rechazos previos

Archivo: `tests/Feature/IngresoConElMismoTrabajoTest.php` (único archivo a tocar).

Reemplazar EXACTAMENTE el bloque actual de las líneas 142-153 (el `it('el rechazo hace las mismas
consultas exista o no la cuenta', …)->with($puertas);`) por este texto, sin cambiar nada más del
archivo (la función `consultasDelRechazo` de las líneas 132-140 se conserva tal cual):

```php
/*
 * La bitácora de rechazos (BitacoraDeRechazos) agrega por ventana de un minuto y por IP: el
 * primer rechazo de la ventana escribe su fila, el segundo abre la fila agregada, los demás sólo
 * suben el contador. Eso depende del orden dentro de la ventana, no de que la cuenta exista. Para
 * comparar trabajo con trabajo, cada correo se mide en una ventana nueva y con la misma cantidad
 * de rechazos previos en ella: como primero (fila de siempre) y como segundo (fila agregada).
 */
function consultasEnVentanaNueva(Closure $rechazar, string $correo, int $previos): array
{
    test()->travelTo(now()->addMinute()->startOfMinute()->addSecond());

    for ($i = 0; $i < $previos; $i++) {
        $rechazar("previo{$i}@ejemplo.invalid", 'la-que-no-es');
    }

    return consultasDelRechazo($rechazar, $correo, 'la-que-no-es');
}

it('el rechazo hace las mismas consultas exista o no la cuenta', function (string $puerta, int $previos): void {
    $rechazar = $this->puertas[$puerta];
    $rechazar('calienta@ejemplo.invalid', 'la-que-no-es'); // deja cargadas las cachés del proceso

    $sinCuenta = consultasEnVentanaNueva($rechazar, 'nadie@ejemplo.invalid', $previos);

    expect($sinCuenta)->not->toBeEmpty();

    foreach (['ana@ejemplo.invalid', 'fuera@ejemplo.invalid', 'sinclave@ejemplo.invalid', 'panel@ejemplo.invalid'] as $correo) {
        expect(consultasEnVentanaNueva($rechazar, $correo, $previos))->toBe($sinCuenta);
    }
})->with($puertas)->with(['primero de la ventana' => 0, 'segundo de la ventana' => 1]);
```

Si `test()->travelTo(...)` no existe como método del caso de prueba en esta versión, usar
`\Illuminate\Support\Carbon::setTestNow(now()->addMinute()->startOfMinute()->addSecond());` con el
mismo efecto; no cambiar ninguna otra cosa. Si `RefreshDatabase` o el throttle de login rompen algo al
viajar en el tiempo, documentarlo en `bloqueo.md` en vez de relajar el `toBe`.

Rojo previo (registrar con `--rojo`, debe fallar antes del cambio):

```
bash -c '. /tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/env.sh; flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/IngresoConElMismoTrabajoTest.php'
```

Verificación tras el cambio (salida 0, 0 failed):

```
bash -c '. /tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/env.sh; flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest --compact tests/Feature/IngresoConElMismoTrabajoTest.php tests/Feature/Seguridad/BitacoraDeRechazosTest.php tests/Feature/RegistroDeIntentosFallidosTest.php tests/Feature/TiempoDelIngresoTest.php tests/Feature/LimiteLoginPorIpCompartidaTest.php tests/Feature/Auditoria/ATopeDeIngresoDelPanelTest.php tests/Feature/Auditoria/C24LoginWebOlvidaMfaTest.php tests/Feature/MfaTopesDeIntentosTest.php tests/Feature/GateMfaLivewireTest.php tests/Feature/DocumentacionAlDiaTest.php'
```

PHPStan y Pint (salida 0 ambos). PHPStan se corre como en CI, con `phpstan.neon` (`paths: [app]`)
y sin ruta explícita: el plan v1 pedía la ruta del test y eso fuerza el análisis de un archivo Pest que
ya traía 47 errores de tipado en HEAD (defecto del plan v1, documentado en `bloqueo.md`):

```
bash -c '. /tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/env.sh; flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
./vendor/bin/pint --test tests/Feature/IngresoConElMismoTrabajoTest.php
```

Criterios de aceptación:
- Los 6 casos del test (`terreno|web|panel` × `primero|segundo de la ventana`) pasan con `toBe`.
- No cambia ningún archivo de `app/`; sólo `tests/Feature/IngresoConElMismoTrabajoTest.php`.
- Commit local: `git commit --only -- tests/Feature/IngresoConElMismoTrabajoTest.php -m "test(ingreso): mide cada rechazo con la ventana de la bitácora en el mismo estado"` con cuerpo que diga el porqué (la agregación por ventana de #367 depende del orden, no de la cuenta). Sin atribución a IA.

## Verificación final

Con tarea `final`: `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

- Cualquier cambio en `app/Support/Seguridad/BitacoraDeRechazos.php`, `AppServiceProvider.php` o
  `TokenTerrenoController.php`.
- CHANGELOG/README (es un arreglo de test).
- Push, gh, cambiar de rama.

PLAN_LISTO
