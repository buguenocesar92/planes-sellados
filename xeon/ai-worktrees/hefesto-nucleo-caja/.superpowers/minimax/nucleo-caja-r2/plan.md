# nucleo-caja-r2: Tareas 2–5 de caja con `toThrow` dentro del cuerpo (corrige un error del plan)

## Por qué existe este r2 (léelo primero)

- El plan sellado `nucleo-caja` (`.superpowers/minimax/nucleo-caja/plan.md`) escribe 16 tests de aceptación con `->throws(X::class[, 'mensaje'])`.
- Pest resuelve esa clase **al registrar el archivo** (`vendor/pestphp/pest/src/PendingCalls/TestCall.php:122-132`), antes de que `Arranque::registrarAutoload()` registre el PSR-4 de caja. Así, `class_exists` da `false`, la clase se toma como mensaje y el test falla aunque la excepción sea la correcta.
- `comun` ya lo resolvió en `374228d3` pasando a `toThrow` dentro del cuerpo. El arquitecto no lo trasladó al plan de caja: es un error del plan, no de la construcción.
- El constructor lo detectó y paró con un bloqueo, que está bien diagnosticado (`.superpowers/minimax/nucleo-caja/bloqueo.md`).
- Por la regla de dev-8a (3-dic), un error del plan se corrige con un rN. Este r2 **retoma las Tareas 2–5 del plan `nucleo-caja`** con un solo cambio: la forma de esos 16 tests. Todo lo demás (archivos, firmas, comportamiento, el resto de las aserciones) es **exactamente** lo que dice el plan `nucleo-caja`, que sigues al pie de la letra.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

- Árbol de trabajo al sellar (base `e4639be0`, Tarea 1 de caja commiteada):
  - la implementación de la Tarea 2 está escrita **sin commit**: `presets/modulos/caja/src/Caja.php` y `presets/modulos/caja/src/Models/SesionCaja.php`;
  - también sin commit, los tests copiados del plan: `tests/Generador/Modulos/Caja/{SesionDeCajaTest,ActorYAutorizacionTest}.php`;
  - según el bloqueo, PHPStan completo da `[OK]` y, con el PSR-4 cargado a tiempo, los 26 casos de las Tareas 1 y 2 pasan.
- Los 16 `->throws` del plan `nucleo-caja`:
  - Tarea 2: líneas 340, 346, 357, 366, 370, 380 y 392;
  - Tarea 3: 584, 590, 594, 600 y 605;
  - Tarea 4: 786 y 813;
  - Tarea 5: 1014 y 1019.
- **PHPStan con APP_KEY en el entorno falla al arrancar, por la APP_KEY efímera de los tests, no por un defecto del Arranque.**
  - PHPStan (larastan) arranca la aplicación (`app/Providers/AppServiceProvider.php:100` → `ArranqueDeProduccion::comprobar()`).
  - Sin `.env`, `APP_ENV` queda en `production`. `comprobar()` solo se salta cuando no hay clave (`app/Support/Seguridad/ArranqueDeProduccion.php:61-63`: «sin clave de aplicación es el arranque de `composer install` o del build»).
  - Con la APP_KEY efímera exportada, evalúa las reglas de producción (`:65-69`: cookie `__Host-`, `SESSION_SECURE_COOKIE`, APP_URL https) y lanza `RuntimeException`. Es el comportamiento correcto para producción: falla cerrado.
  - Evidencia: `nucleo-caja/verificacion.txt:188-227`, el primer PHPStan de la Tarea 1 («Application bootstrap failed… SESSION_SECURE_COOKIE tiene que ser true en producción…»). El segundo, sin APP_KEY, da OK.
  - Por eso la APP_KEY efímera va solo en los comandos Pest, y PHPStan corre con `env -u APP_KEY`: así arranca como en el build. No se calla ningún fallo, y el análisis estático es el mismo.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. La evaluación del plan `nucleo-caja` sigue vigente (Strategy descartada: los medios solo cambian dos reglas puntuales). Este r2 solo cambia la forma de los tests.

## Regla de conversión (la única diferencia con el plan `nucleo-caja`)

Cada test con `->throws(X::class)` o `->throws(X::class, 'mensaje')` se escribe así:
- se quita el `->throws(...)` del final;
- la **última** llamada del cuerpo, la que debe lanzar, se envuelve en `expect(fn () => <esa llamada>)->toThrow(X::class)`, o `->toThrow(X::class, 'mensaje')`. Toda la preparación anterior queda igual, fuera del closure;
- si la llamada que lanza usa variables del cuerpo, el closure las captura (con `fn` se capturan solas);
- nada más cambia: ni el nombre del test, ni las aserciones, ni los datos.

Ejemplo, con el caso de la línea 340:

```php
// plan nucleo-caja
it('no permite dos sesiones abiertas en la misma caja', function () {
    $c = app(Caja::class);
    $c->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $c->abrirSesion('caja-1', Dinero::clp(0), 'a2');
})->throws(CajaYaAbierta::class, 'Ya hay una caja abierta');

// nucleo-caja-r2
it('no permite dos sesiones abiertas en la misma caja', function () {
    $c = app(Caja::class);
    $c->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    expect(fn () => $c->abrirSesion('caja-1', Dinero::clp(0), 'a2'))->toThrow(CajaYaAbierta::class, 'Ya hay una caja abierta');
});
```

(El nombre y el cuerpo exactos salen del plan `nucleo-caja`: el ejemplo solo muestra la forma.)

Además, un test de arquitectura en `tests/Generador/Modulos/Caja/SinThrowsDeModuloTest.php` impide que esto vuelva a pasar:

```php
<?php

declare(strict_types=1);

it('los tests de caja no usan ->throws(): Pest resuelve la clase antes del autoload del módulo', function () {
    $con = [];
    foreach (glob(base_path('tests/Generador/Modulos/Caja/*Test.php')) ?: [] as $archivo) {
        if (basename($archivo) !== 'SinThrowsDeModuloTest.php' && preg_match('/\)->throws\(/', (string) file_get_contents($archivo)) === 1) {
            $con[] = basename($archivo);
        }
    }
    expect($con)->toBe([]);
});
```

## Reglas duras para el constructor

- Sigue el plan `nucleo-caja` para todo lo demás: Global, Tareas 2–5, Verificación final y Fuera de alcance. **No re-hagas la Tarea 1** (ya está en `e4639be0`).
- Conserva la implementación de la Tarea 2 que está en el árbol. Corrígela solo si un test, ya convertido, falla de verdad.
- Antes de cada Pest: `export APP_KEY="base64:$(head -c32 /dev/urandom | base64)"`, nueva en cada corrida y solo en el entorno; no la escribas en el comando ni en un archivo. PHPStan va con `env -u APP_KEY`. No crees ni leas `.env`.
- Sin Docker, sin suite completa del repo. Pest y PHPStan por `~/bin/carga-segura <nombre> --`, sin subir `CARGA_MAX_*` y sin envolverte a ti mismo.
- `verificacion.txt` solo se anexa. Commits con `git commit --only -- <rutas>`, en español, sin atribución a IA, un commit por tarea con el mensaje del plan `nucleo-caja`. Sin push y sin PR. Los `plan.md` no se commitean.
- Si el plan `nucleo-caja` y este r2 chocan en algo que no sea la forma de los `->throws`: bloqueo.md y PARA.

## Tarea 2 — Sesiones y movimientos (plan `nucleo-caja`, Tarea 2) más el test de arquitectura

```bash
bash $S/verificar.sh nucleo-caja-r2 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja2-rojo -- ./vendor/bin/pest tests/Generador/Modulos/Caja/SinThrowsDeModuloTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r2 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja2-verde -- ./vendor/bin/pest tests/Generador/Modulos/Caja/SinThrowsDeModuloTest.php tests/Generador/Modulos/Caja/SesionDeCajaTest.php tests/Generador/Modulos/Caja/ActorYAutorizacionTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r2 2 'env -u APP_KEY ~/bin/carga-segura caja2-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh nucleo-caja-r2 2 './vendor/bin/pint --test presets/modulos/caja tests/Generador/Modulos/Caja'
```

El rojo se toma con `SinThrowsDeModuloTest.php` escrito y los tests de la Tarea 2 todavía con `->throws` (como están hoy en el árbol): tiene que fallar y listar `SesionDeCajaTest.php` y `ActorYAutorizacionTest.php`. Después conviertes los tests y corres el verde.

## Tarea 3 — Cobros (plan `nucleo-caja`, Tarea 3)

```bash
bash $S/verificar.sh nucleo-caja-r2 3 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja3-rojo -- ./vendor/bin/pest tests/Generador/Modulos/Caja/CobroTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r2 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja3-verde -- ./vendor/bin/pest tests/Generador/Modulos/Caja/CobroTest.php tests/Generador/Modulos/Caja/SinThrowsDeModuloTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r2 3 'env -u APP_KEY ~/bin/carga-segura caja3-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh nucleo-caja-r2 3 './vendor/bin/pint --test presets/modulos/caja tests/Generador/Modulos/Caja'
```

## Tarea 4 — Reembolsos, anulaciones, custodia, importados y cuadratura (plan `nucleo-caja`, Tarea 4)

```bash
bash $S/verificar.sh nucleo-caja-r2 4 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja4-rojo -- ./vendor/bin/pest tests/Generador/Modulos/Caja/CuadraturaTest.php tests/Generador/Modulos/Caja/ReversoDeCreditoTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r2 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja4-verde -- ./vendor/bin/pest tests/Generador/Modulos/Caja/CuadraturaTest.php tests/Generador/Modulos/Caja/ReversoDeCreditoTest.php tests/Generador/Modulos/Caja/SinThrowsDeModuloTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r2 4 'env -u APP_KEY ~/bin/carga-segura caja4-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh nucleo-caja-r2 4 './vendor/bin/pint --test presets/modulos/caja tests/Generador/Modulos/Caja'
```

Si la Tarea 4 del plan `nucleo-caja` trae más pasos de verificación propios (líneas 966–971), córrelos también, con `nucleo-caja-r2 4` y las mismas banderas.

## Tarea 5 — Crédito del cliente (plan `nucleo-caja`, Tarea 5)

```bash
bash $S/verificar.sh nucleo-caja-r2 5 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja5-rojo -- ./vendor/bin/pest tests/Generador/Modulos/Caja/CreditoClienteTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r2 5 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja5-verde -- ./vendor/bin/pest tests/Generador/Modulos/Caja/CreditoClienteTest.php tests/Generador/Modulos/Caja/SinThrowsDeModuloTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r2 5 'env -u APP_KEY ~/bin/carga-segura caja5-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh nucleo-caja-r2 5 './vendor/bin/pint --test presets/modulos/caja tests/Generador/Modulos/Caja'
```

## Verificación final

```bash
bash $S/verificar.sh nucleo-caja-r2 final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-final -- ./vendor/bin/pest tests/Generador/Modulos/Caja --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r2 final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura comun-final -- ./vendor/bin/pest tests/Generador/Modulos/Comun --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r2 final 'env -u APP_KEY ~/bin/carga-segura caja-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh nucleo-caja-r2 final 'red-team-fuzzer .'
bash $S/verificar.sh nucleo-caja-r2 final 'universal-pattern-detector --with-semgrep .'
```

Salto esperado (declarado): en la corrida de `Comun`, solo el caso «reproduce el registro de Pest…» de `ThrowsResuelveClasesDelModuloTest`. Ningún caso de `Caja` se salta.

## Revisión

Zona sensible (autorización, actor y auditoría de dinero). Queda PROVISIONAL hasta la confirmación de otra casa (Opus el 6-dic, o Gemini si revisa Codex). No se lanza `revisar` mientras Actions siga bloqueado. Crítica del plan omitida (ARQ_CRITICA_PLAN=0): este r2 solo cambia la forma de 16 tests y agrega un test de arquitectura.

## Fuera de alcance

- Cambios en `tests/Pest.php`, `tests/bootstrap.php` o `phpunit.xml` (la opción 1 del bloqueo): afectarían a todos los módulos y cada sesión lleva el suyo.
- Todo lo que está fuera de alcance en el plan `nucleo-caja`.

PLAN_LISTO
