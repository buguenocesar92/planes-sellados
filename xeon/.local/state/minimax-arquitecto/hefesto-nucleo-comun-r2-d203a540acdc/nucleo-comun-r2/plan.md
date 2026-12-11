# nucleo-comun-r2: corrige los 4 hallazgos de la revisión de nucleo-comun (IDOR de tenant, rango de Cantidad, esquema en SQLite, afterCommit del outbox)

## Por qué existe este r2 (léelo primero)

- El carril `nucleo-comun` terminó en CAMBIOS (ronda 2, Codex, sobre `d1fed650`). La rama `feature/nucleo-comun-r2` es `d1fed650` más `252baac6`, que sacó del índice los planes ajenos (hallazgo 5, resuelto). Este r2 corrige los hallazgos 1 a 4.
- Es zona sensible porque toca tenancy. Opus revisa o confirma; mientras Opus no tenga cuota (hasta el 6-dic 13:00), cualquier APROBADO queda PROVISIONAL. #212 (este núcleo) y #211 (cotizaciones, apilado encima) no se fusionan hasta la confirmación de Opus (dev-8a, 3-dic).
- La jerarquía de excepciones ya está acordada con dev-c4: sus tests de cotizaciones la esperan tal cual. No le cambies los nombres.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico (con archivo:línea, sobre 252baac6)

1. **IDOR de tenant.** `presets/modulos/comun/src/Tenancy/PerteneceATenant.php:21-38` registra el `TenantScope` global y valida el tenant solo en `creating`. En un modelo ya existente, cualquiera de estas vías cambia `tenant_id` y deja la fila en otro tenant: `$m->tenant_id = 'B'; $m->save()`, `$m->forceFill(['tenant_id' => 'B'])->save()`, `$m->update(['tenant_id' => 'B'])` y `$m->fill([...])->save()`. Esta última funciona porque el fixture usa `$guarded = []` y un modelo real podría declararlo igual. La lectura ya está aislada: `TenantScope.php:22-31` filtra por tenant y, sin tenant, aplica `1 = 0`. `TenantTest.php` lo cubre para A; falta el caso simétrico.
2. **Rango de Cantidad.** En `presets/modulos/comun/src/Dinero/Cantidad.php`:
   - `desdeTexto()` (líneas 36-55) rechaza toda parte entera de más de 15 dígitos, aunque quepa, por ejemplo `9223372036854775,807`, o aunque traiga ceros a la izquierda.
   - `(int) $entero * 1000` puede desbordar a float sin aviso.
   - `desdeMilesimas()` (línea 28) acepta `PHP_INT_MIN`, y entonces `aTexto()` (líneas 74-77) desborda al negarlo.
3. **Esquema en SQLite.** `tests/Generador/Modulos/Comun/Arranque.php:93-100` (`rutasDeMigracion`) migra en SQLite solo `create_activity_log_table`, en vez de `database/migrations` completo. Así la suite quedó verde sin probar que el módulo conviva con el esquema real. El CI (`.github/workflows/ci.yml:69`, `DB_CONNECTION: mariadb`) corre el esquema completo; en local, SQLite no tiene `REGEXP_REPLACE`.
4. **Outbox después del commit.** `presets/modulos/comun/src/Outbox/Outbox.php:51` hace `DespacharOutbox::dispatch()->afterCommit()`. `tests/Generador/Modulos/Comun/OutboxTest.php:17-35` usa `Queue::fake()` y solo mira la tabla: si se cambia a un despacho inmediato, sigue en verde. Ningún test demuestra que no se despacha antes del commit ni después de un rollback.

## Patrones de diseño (Refactoring Guru)

No aplica: son guardas de dominio, un objeto de valor con rango explícito y tests. La jerarquía de excepciones es herencia simple para capturar por base, no un patrón.

## Reglas duras para el constructor

- Sin Docker, sin suite completa, sin PHPStan de todo el repo, sin E2E. Los comandos de verificación van por `~/bin/carga-segura <nombre> -- <comando>`; el constructor no se envuelve a sí mismo.
- Cada verificación va con `bash $S/verificar.sh nucleo-comun-r2 <N> [--rojo] '<comando>'`. `verificacion.txt` solo se anexa.
- En local, los tests del módulo corren con SQLite. Desde la Tarea 3, los que migran se saltan con motivo explícito: su verde es el CI del PR (MariaDB). Los tests que no tocan la base (Cantidad, jerarquía de excepciones y el arquitectónico) sí corren en local.
- No hagas push ni abras PR. Commits por tarea con `git commit --only -- <rutas>`, mensajes en español y sin atribución a IA. Los `plan.md` no se commitean.
- No toques `packages/hefesto-php` ni la spec.
- El worktree es nuevo y no trae `vendor/`. Antes de la primera verificación: `~/bin/carga-segura nc-install -- composer install --no-interaction --no-progress`. Si la instalación pide credenciales de los paquetes privados, escribe bloqueo.md y PARA.

## Tarea 1: el tenant de una fila no se puede cambiar

Archivos:
- crear `presets/modulos/comun/src/Tenancy/ViolacionDeTenant.php`;
- modificar `TenantNoResuelto.php` y `PerteneceATenant.php`;
- crear `presets/modulos/comun/src/Tenancy/TenantInmutable.php`;
- tests: `tests/Generador/Modulos/Comun/TenantTest.php` (se amplía) y `tests/Generador/Modulos/Comun/TenantArquitecturaTest.php` (nuevo).

1. `abstract class ViolacionDeTenant extends \RuntimeException {}`. `TenantNoResuelto` pasa a `extends ViolacionDeTenant` y se queda sin `final`. `final class TenantInmutable extends ViolacionDeTenant {}`. Cada clase lleva una línea de docblock que diga cuándo se lanza.
2. En `PerteneceATenant`:
   - `public function initializePerteneceATenant(): void { $this->mergeGuarded(['tenant_id']); }`. Con esto, la asignación masiva nunca escribe `tenant_id`.
   - En `bootPerteneceATenant`, `static::updating(...)`: si `$model->isDirty('tenant_id')`, lanza `TenantInmutable` con el mensaje «El tenant de un registro existente no se cambia.».
   - Se mantienen el `TenantScope` y la lógica de `creating`. Ojo: con `tenant_id` en guarded, `create(['tenant_id' => 'B'])` ya no llega a `creating` con 'B'.
   - El docblock del trait se actualiza con las tres reglas.
3. Tests nuevos y ajustados en `TenantTest.php`. Se escriben primero; los marcados (rojo) fallan antes del paso 2. Usan el `beforeEach` existente: filas A1 y A2 de A, B1 de B.
   - `it('asignar tenant_id a una fila existente y guardar lanza TenantInmutable y no la mueve')` (rojo):
     - con tenant A, `$m = ModeloDePrueba::find(A1)`, luego `$m->tenant_id = 'B'` y `$m->save()`;
     - se espera `TenantInmutable`;
     - `DB::table('com_pruebas')->where('id', A1)->value('tenant_id')` sigue siendo `'A'`.
   - `it('forceFill del tenant_id y save lanza TenantInmutable')` (rojo): igual, con `forceFill(['tenant_id' => 'B'])->save()`.
   - `it('update con tenant_id no cambia el tenant')` (rojo): `$m->update(['tenant_id' => 'B', 'estado' => 'borrador'])` no lanza, y en la base sigue `'A'`.
   - `it('fill con tenant_id y save no cambia el tenant')` (rojo): `$m->fill(['tenant_id' => 'B'])->save()` no lanza, y en la base sigue `'A'`.
   - `it('TenantInmutable y TenantNoResuelto se capturan como ViolacionDeTenant')`: `expect(new TenantInmutable('x'))->toBeInstanceOf(ViolacionDeTenant::class)`, y lo mismo con `TenantNoResuelto`.
   - `it('el tenant B no ve ni modifica filas de A')`: con tenant B, `count()` da 1, `find(A1)` da `null`, y `ModeloDePrueba::query()->whereKey(A1)->delete()` da `0` con A1 todavía en la base.
   - El test existente `un tenant_id explícito distinto del resuelto se rechaza` se reemplaza por `it('crear con un tenant_id explícito lo ignora y usa el resuelto')`: con tenant A, `ModeloDePrueba::create(['tenant_id' => 'B'])->tenant_id` es `'A'`. Se agrega `it('crear asignando a mano un tenant_id distinto lanza TenantNoResuelto')`: `$m = new ModeloDePrueba; $m->tenant_id = 'B'; $m->save();` lanza `TenantNoResuelto`, porque `creating` sigue validando el valor asignado.
4. `TenantArquitecturaTest.php` (sin base de datos), a pedido de dev-c4: `it('ningún módulo hace un update masivo de tenant_id')`.
   - Recorre `base_path('presets/modulos')`, todos los `*.php` bajo directorios `src`.
   - Falla si algún archivo tiene, dentro de una misma sentencia, `->update(` y `'tenant_id'` (o `"tenant_id"`). Regex por archivo: `/->update\(\s*\[[^\]]*['"]tenant_id['"]/s`.
   - El mensaje de error nombra el archivo y explica que un update del query builder no dispara eventos de Eloquent.
   - Un segundo caso, `it('el candado detecta un update masivo de tenant_id')`, aplica la misma función sobre un string de ejemplo y espera `true`. La función de búsqueda va en el test como `function comunUpdateMasivoDeTenant(string $codigo): bool`.

Verificación:

```bash
bash $S/verificar.sh nucleo-comun-r2 1 --rojo '~/bin/carga-segura nc-t1 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantTest.php'
bash $S/verificar.sh nucleo-comun-r2 1 '~/bin/carga-segura nc-t1 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/TenantArquitecturaTest.php'
bash $S/verificar.sh nucleo-comun-r2 1 '~/bin/carga-segura nc-stan1 -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress presets/modulos/comun/src/Tenancy'
```

Si en local los casos con base se saltan (Tarea 3 ya hecha), el rojo de la Tarea 1 se registra antes de la Tarea 3, que es el orden de este plan.

## Tarea 2: Cantidad con rango explícito y sin desbordes

Archivos: `presets/modulos/comun/src/Dinero/Cantidad.php` y `tests/Generador/Modulos/Comun/DineroYCantidadTest.php`.

1. Rango: `public const int MAXIMO = PHP_INT_MAX;` y `public const int MINIMO = -PHP_INT_MAX;`. Es simétrico, así que `PHP_INT_MIN` queda fuera.
2. `desdeMilesimas(int $m)`: si `$m < self::MINIMO`, lanza `OverflowException('La cantidad está fuera del rango representable.')`.
3. `desdeTexto()` sin aritmética de enteros sobre el texto:
   - mismo regex;
   - signo aparte;
   - `$entero = ltrim($partes[0], '0')`, y `'0'` si queda vacío;
   - `$digitos = ltrim($entero.str_pad($fraccion, 3, '0'), '0')`, y `'0'` si queda vacío;
   - si `strlen($digitos) > 19`, o si es `=== 19` y `strcmp($digitos, '9223372036854775807') > 0`, lanza `OverflowException` con el mismo mensaje;
   - si no, `(int) $digitos` con su signo.
   
   Se elimina el tope arbitrario de 15 dígitos y su `InvalidArgumentException`. Un texto mal formado sigue lanzando `InvalidArgumentException`.
4. `aTexto()` no cambia de lógica: con el rango simétrico, negar ya no desborda.
5. Tests nuevos, con `@throws` donde corresponda:
   - `it('acepta el máximo representable con 16 dígitos enteros')`: `Cantidad::desdeTexto('9223372036854775,807')->milesimas` da `PHP_INT_MAX`, y `aTexto()` da `'9223372036854775,807'`.
   - `it('acepta el mínimo simétrico')`: con `'-9223372036854775,807'` da `-PHP_INT_MAX`, y la vuelta por `aTexto()` es idéntica.
   - `it('rechaza lo que no cabe')` con `->with(['9223372036854775,808', '-9223372036854775,808', '99999999999999999', '10000000000000000000'])->throws(OverflowException::class)`.
   - `it('ceros a la izquierda no cuentan como dígitos')`: `desdeTexto('0000000000000000001,5')->milesimas` da `1500`.
   - `it('desdeMilesimas rechaza PHP_INT_MIN')`, con `->throws(OverflowException::class)`.
   - Si había un test que esperaba `InvalidArgumentException` para 16 dígitos, se borra. Los de texto mal formado se quedan.

Verificación (no usa base; corre en local):

```bash
bash $S/verificar.sh nucleo-comun-r2 2 --rojo '~/bin/carga-segura nc-t2 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/DineroYCantidadTest.php'
bash $S/verificar.sh nucleo-comun-r2 2 '~/bin/carga-segura nc-t2 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/DineroYCantidadTest.php'
bash $S/verificar.sh nucleo-comun-r2 2 '~/bin/carga-segura nc-stan2 -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress presets/modulos/comun/src/Dinero'
```

Si `DineroYCantidadTest` llama a `Arranque::preparar()` para los casts, los casos de Cantidad pura van en un archivo nuevo, `tests/Generador/Modulos/Comun/CantidadRangoTest.php`, sin `Arranque`, y la verificación de la Tarea 2 usa ese archivo.

## Tarea 3: el módulo se prueba contra el esquema completo

Archivo: `tests/Generador/Modulos/Comun/Arranque.php`.

1. `rutasDeMigracion()` devuelve siempre `['database/migrations', self::RUTA_MIGRACIONES, self::RUTA_MIGRACIONES_PRUEBA]`, sin rama por motor.
2. En `preparar()`, si el `migrate:fresh` falla:
   - con el driver `sqlite` y la salida de `Artisan::output()` o el mensaje de la excepción con `REGEXP_REPLACE`: `test()->markTestSkipped('SQLite no tiene REGEXP_REPLACE: el esquema completo de la raíz solo migra en MariaDB/PostgreSQL. Este test lo corre el CI del PR (DB_CONNECTION=mariadb).')`;
   - en cualquier otro caso se sigue lanzando el `RuntimeException` actual. Nada de saltos genéricos.
3. Se borra el docblock de `rutasDeMigracion` que justificaba el recorte y se escribe uno que explica la regla nueva.
4. El salto solo vale para SQLite y `REGEXP_REPLACE`. Prohibido registrar una función `REGEXP_REPLACE` falsa en SQLite.

Verificación:

```bash
bash $S/verificar.sh nucleo-comun-r2 3 '~/bin/carga-segura nc-t3 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantTest.php'
grep -q "markTestSkipped('SQLite no tiene REGEXP_REPLACE" tests/Generador/Modulos/Comun/Arranque.php
```

Se espera que en local los casos con base salgan saltados con ese motivo y ninguno en rojo. El verde real lo da el CI con MariaDB.

## Tarea 4: el outbox despacha solo después del commit

Archivo: `tests/Generador/Modulos/Comun/OutboxTest.php`. Si un test demuestra un defecto, el código de `Outbox.php` se corrige en esta misma tarea.

Tests nuevos, sin `Queue::fake()`: `config(['queue.default' => 'sync'])` y un handler que cuenta las entregas.

- `it('dentro de la transacción no se despacha; al confirmar se entrega una vez')`:
  - `$o = app(Outbox::class)`, con `$o->alRecibir('documento.emitido', function () use (&$entregas) { $entregas++; })`;
  - `DB::transaction(function () use ($o, &$entregas) { $o->publicar('documento.emitido', ['documento_id' => 'D1']); expect($entregas)->toBe(0); })`;
  - después, `expect($entregas)->toBe(1)`.
- `it('si la transacción se revierte no se despacha ni queda mensaje')`:
  - igual, pero dentro de la transacción se lanza `RuntimeException`, que se captura afuera;
  - `expect($entregas)->toBe(0)` y `DB::table('com_outbox')->count()` da `0`.
- El handler tiene que resolver la misma instancia de `Outbox`. Si `Outbox` no está registrado como singleton en `ComunServiceProvider`, el test lo deja en evidencia: se registra como singleton en el provider, que es parte de esta tarea, y se explica en el commit.
- `Arranque` ya instala un `DatabaseTransactionsManager` que ignora la transacción del test, así que `DB::transaction` del test es el nivel que dispara `afterCommit`. Si aun así el despacho sync no respeta `afterCommit`, escribe bloqueo.md con la salida y PARA.

Verificación: en local se saltan por SQLite (Tarea 3); el verde es el CI.

```bash
bash $S/verificar.sh nucleo-comun-r2 4 '~/bin/carga-segura nc-t4 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/OutboxTest.php'
bash $S/verificar.sh nucleo-comun-r2 4 '~/bin/carga-segura nc-stan4 -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress presets/modulos/comun/src'
```

## Verificación final

- Escáneres locales: `bash $S/verificar.sh nucleo-comun-r2 final 'red-team-fuzzer .'` y `bash $S/verificar.sh nucleo-comun-r2 final 'universal-pattern-detector --with-semgrep .'`.
- La evidencia remota la registra el carril cuando vuelva Actions: empuja `feature/nucleo-comun-r2`, que actualiza el borrador #212, y anexa el final con el comando literal vigente (el que falla cerrado). El CI corre la suite completa con MariaDB, donde los tests del módulo no se saltan, y PHPStan completo.

## Revisión

Zona sensible (tenancy, IDOR). Revisa Codex o Gemini; el APROBADO queda PROVISIONAL hasta la confirmación de Opus en solo lectura sobre base..HEAD (desde el 6-dic 13:00). Codex y Copilot no se confirman entre sí.

Crítica del plan omitida al sellar (ARQ_CRITICA_PLAN=0): el plan responde punto por punto a los hallazgos de Codex (ronda 2) y a las condiciones de dev-8a del 3-dic, y la jerarquía de excepciones ya está acordada con dev-c4.

## Fuera de alcance

- Bloquear el update masivo del query builder (`Builder::update`) en tiempo de ejecución: no dispara eventos y exigiría un Builder propio en cada modelo. Queda cubierto por el test arquitectónico de la Tarea 1 y anotado como riesgo para la revisión.
- `packages/hefesto-php` (StateMachine), la spec, `Dinero` y el resto del módulo.
- Cotizaciones (#211): se trae r2 con un merge en su propio carril.

PLAN_LISTO
