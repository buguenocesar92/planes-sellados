# Plan rl-l5-7: las pruebas de la migración opcional valen en cualquier motor

## Diagnóstico

El arquitecto corrió la suite con `PRUEBAS_MOTOR=mariadb` contra MariaDB 11 (lo habilitó rl-l5-6): 108 pasan y 2 fallan.

- `tests/Feature/FichaTest.php:58-65` («la migración del índice no hace nada fuera de MySQL o MariaDB») corre `up()` y
  exige que NO exista `solicitud_ref`. En MariaDB la migración sí la crea (es su propósito), así que el test falla: da por
  hecho que nunca corre en MySQL/MariaDB.
- `tests/Feature/MotorDePruebasTest.php:13-17` exige que la columna exista en MySQL/MariaDB sin correr la migración. Pero
  `database/migrations/2026_09_03_000000_agregar_solicitud_ref_a_privacidad_bitacora.php` es opcional y solo publicable
  (el proveedor no la carga con `loadMigrationsFrom`), así que la columna no existe hasta que alguien la corre.

## Patrones de diseño (Refactoring Guru)

**No.** Corrección de dos tests.

## Tarea 1: Un test por motor para la migración opcional

Archivos: `tests/Feature/FichaTest.php`, `tests/Feature/MotorDePruebasTest.php`. No cambies la migración ni `src/`.

1. En `FichaTest.php`, al principio del cuerpo del test «la migración del índice no hace nada fuera de MySQL o MariaDB»
   agrega:
   ```php
   if (in_array(DB::connection()->getDriverName(), ['mysql', 'mariadb'], true)) {
       $this->markTestSkipped('En MySQL y MariaDB la migración sí crea la columna: lo prueba MotorDePruebasTest.');
   }
   ```
   (importa `Illuminate\Support\Facades\DB` si el archivo no lo importa). El resto del test queda igual.
2. En `MotorDePruebasTest.php`, reemplaza el segundo test completo por:
   ```php
   it('la migración opcional crea solicitud_ref solo en MySQL y MariaDB, y la quita al revertirla', function () {
       $admitido = in_array(DB::connection()->getDriverName(), ['mysql', 'mariadb'], true);
       $migracion = require __DIR__.'/../../database/migrations/2026_09_03_000000_agregar_solicitud_ref_a_privacidad_bitacora.php';

       $migracion->up();
       expect(Schema::hasColumn('privacidad_bitacora', 'solicitud_ref'))->toBe($admitido);

       if ($admitido) {
           app(Hefesto\Shared\Privacidad\Contratos\RegistroDeEvidencia::class)->registrar('prueba.motor', ['solicitud_id' => 7]);
           expect((string) DB::table('privacidad_bitacora')->where('evento', 'prueba.motor')->value('solicitud_ref'))->toBe('7');
       }

       $migracion->down();
       expect(Schema::hasColumn('privacidad_bitacora', 'solicitud_ref'))->toBeFalse();
   });
   ```

Rojo (en SQLite los dos tests ya pasan; el defecto solo aparece en MariaDB, así que el rojo registra el estado previo):
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l5-7 1 --rojo "grep -q 'markTestSkipped' tests/Feature/FichaTest.php"`
(sale 1: hoy no hay `markTestSkipped`).

Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l5-7 1 "grep -q 'markTestSkipped' tests/Feature/FichaTest.php && grep -q 'migracion->down' tests/Feature/MotorDePruebasTest.php && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest"`

Commit: `git commit --only -- tests/Feature/FichaTest.php tests/Feature/MotorDePruebasTest.php`, en español, sin
atribución a IA.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l5-7 final 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && red-team-fuzzer --todo . && universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

La migración, `src/`, el CI y cualquier otro archivo. Correr MariaDB aquí (lo hace el arquitecto).

PLAN_LISTO
