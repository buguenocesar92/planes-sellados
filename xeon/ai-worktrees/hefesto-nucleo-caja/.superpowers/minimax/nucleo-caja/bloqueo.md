# Bloqueo — nucleo-caja, Tarea 2 (afecta también a las Tareas 3, 4 y 5)

## Motivo exacto

Los tests de aceptación de las Tareas 2–5 usan `->throws(<clase del módulo caja>::class, …)`
(p. ej. `SesionDeCajaTest.php`: `->throws(CajaYaAbierta::class, 'Ya hay una caja abierta')`,
`->throws(CajaDesconocida::class)`, `->throws(MotivoObligatorio::class)`,
`->throws(CajaNoAbierta::class, …)`, `->throws(ActorDeCajaNoDisponible::class)`).
Con el comando de verificación del plan, esos tests **no pueden pasar**:

- Pest resuelve la clase **al registrar el test**, cuando incluye el archivo.
  `vendor/pestphp/pest/src/PendingCalls/TestCall.php:122-132`:
  `elseif (class_exists($exception)) { expectException } else { $exceptionMessage = $exception; }`.
- Pest incluye todos los archivos de test antes de correr ningún `beforeEach`. El PSR-4
  `Hefesto\Modulos\Caja\` solo existe después de `Arranque::preparar()` → `registrarAutoload()`,
  que es lo que pide el plan («en un ClassLoader propio y antepuesto… nunca en el de Composer»).
- Resultado: `class_exists` da `false`, la clase se toma como **mensaje**, y el mensaje explícito
  (`'Ya hay una caja abierta'`) se pisa. El test exige que el mensaje contenga
  `Hefesto\Modulos\Caja\Excepciones\CajaYaAbierta`, y falla aunque la excepción sea la correcta.

El cargador propio de `Comun\Arranque` (commit `374228d3`) no lo arregla para `->throws`: evita que
Composer recuerde la clase como inexistente, pero Pest ya decidió en el registro. Por eso ese mismo
commit cambió los tests de `comun` a `toThrow` dentro del cuerpo («los casos con clases del módulo
usan toThrow dentro del cuerpo»). Los tests de caja del plan no hacen ese cambio.

## Evidencia

Comando del plan, sobre los dos archivos de la Tarea 2, con la implementación ya escrita:

```
DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Caja/SesionDeCajaTest.php tests/Generador/Modulos/Caja/ActorYAutorizacionTest.php --fail-on-skipped --fail-on-incomplete
Tests:    6 failed, 11 warnings (43 assertions)
```

Los 6 fallos son todos el mismo:
`Failed asserting that exception message 'Ya hay una caja abierta' contains 'Hefesto\Modulos\Caja\Excepciones\CajaYaAbierta'.`
(ídem con `CajaDesconocida`, `MotivoObligatorio`, `CajaNoAbierta` ×2 y `ActorDeCajaNoDisponible`).
La excepción lanzada es la correcta; falla solo la resolución de Pest.

Experimento de control, **no versionado**: el mismo Pest con
`--bootstrap /tmp/caja-bootstrap/bootstrap.php` (requiere `vendor/autoload.php` y registra el PSR-4
de `caja` y `comun` antes de que Pest cargue los archivos):

```
./vendor/bin/pest --bootstrap /tmp/caja-bootstrap/bootstrap.php tests/Generador/Modulos/Caja
Tests:    26 warnings (92 assertions)      ← 26/26 en verde (Tareas 1 y 2); los warnings son el .env ausente
```

Así que la implementación de la Tarea 2 cumple los tests; lo que falta es que la clase cargue a tiempo.

## Qué necesito del arquitecto (elegir una)

1. **Registrar el PSR-4 de los módulos antes de que Pest cargue los tests**, en `tests/bootstrap.php`
   (el `bootstrap` de `phpunit.xml`) o en `tests/Pest.php`: un `ClassLoader` propio y antepuesto
   con `Hefesto\Modulos\Caja\` → `presets/modulos/caja/src/` (y `Comun`, por coherencia). Ninguno de
   los dos archivos está en la lista de la Tarea 2, por eso no lo toco sin permiso.
2. **Cambiar los tests de las Tareas 2–5** a `expect(fn () => …)->toThrow(X::class, 'mensaje')`
   dentro del cuerpo, como hizo `comun` en `374228d3`. No puedo editar el texto de los tests del plan.

## Estado del árbol (sin commit de la Tarea 2)

- Tarea 1: **completa y commiteada** (`e4639be0`); verde, PHPStan y Pint registrados en
  `verificacion.txt` (el primer PHPStan falló por `APP_KEY` en el entorno → `ArranqueDeProduccion`;
  repetido sin `APP_KEY`, en verde).
- Tarea 2: implementación escrita y **sin commit**: `presets/modulos/caja/src/Caja.php`,
  `presets/modulos/caja/src/Models/SesionCaja.php`, y los tests nuevos
  `tests/Generador/Modulos/Caja/{SesionDeCajaTest,ActorYAutorizacionTest}.php` (copiados del plan; Pint
  solo reordenó imports). PHPStan nivel 8 completo: `[OK] No errors`. El rojo de la Tarea 2 quedó
  registrado en `verificacion.txt`; el verde no, porque no puede salir.
- Tareas 3–5: no empezadas.

## Dos desviaciones ya hechas que conviene revisar

- **`Arranque::conUsuario()` usa `App\Models\User`, no `Illuminate\Foundation\Auth\User`.** El
  `Gate::before` de Shield (`define_via_gate: true`, `vendor/bezhansalleh/filament-shield/src/FilamentShieldServiceProvider.php:54-58`)
  llama a `$user->hasRole()` en cada `Gate::allows`; con el `User` desnudo el Gate lanza
  `BadMethodCallException` antes de llegar a la habilidad (4 tests de `EsqueletoTest` caían así).
  **Consecuencia de seguridad a decidir:** ese mismo `before` devuelve `true` para un usuario web
  `super_admin`, así que en la UI `Gate::allows('caja.cobrar')` es `true` para él aunque el
  `ActorDeCaja` no tenga la habilidad. Las operaciones de `Caja` no se ven afectadas (llaman a
  `AutorizaCaja` directo, no al Gate). Lo dejé anotado en el README del módulo.
- **`SesionCaja`: los montos van en `$guarded` y `apertura` tiene `0` crudo por omisión en
  `$attributes`.** El test «la unicidad de sesión abierta también la impone la base» crea con
  `'apertura' => 0`; el `DineroCast` de `comun` rechaza un entero suelto con
  `InvalidArgumentException` antes de llegar a la base. Con los montos fuera de la asignación masiva
  (Caja los escribe con `forceFill`), la fila llega a la base y salta la
  `UniqueConstraintViolationException` que pide el test. La migración no cambió.
