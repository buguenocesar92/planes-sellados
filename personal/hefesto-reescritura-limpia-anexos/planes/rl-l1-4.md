# Plan rl-l1-4: la prueba de credenciales de plantilla no toca la conexión real

## Diagnóstico

- `tests/Nucleo/CredencialesDePlantillaTest.php:8-13` (`beforeEach`) y varios tests (p. ej. `:22`) escriben
  `database.connections.<conexión por defecto>.password`. Con SQLite en memoria no importa, pero el arquitecto corrió la
  suite con `PRUEBAS_MOTOR=mariadb` contra MariaDB 11 y 5 tests de ese archivo fallan
  (`BadMethodCallException: Received Mockery_1_Illuminate_Console_OutputStyle::askQuestion()`): al borrar o cambiar la
  contraseña de la conexión que usa `RefreshDatabase`, el entorno de pruebas deja de poder usar la base, y combinado con
  `app()['env'] = 'production'` Laravel termina pidiendo confirmación de producción a una consola simulada.
- `src/Seguridad/CredencialesDePlantilla.php:32-33` lee la contraseña de la conexión `database.default`. El código está
  bien; el defecto es solo de la prueba, que usa la conexión real como si fuera de juguete.

## Patrones de diseño (Refactoring Guru)

**No.** Es un ajuste de aislamiento en un test.

## Tarea 1: Las pruebas de credenciales usan una conexión propia, nunca la de `RefreshDatabase`

Archivo a modificar: `tests/Nucleo/CredencialesDePlantillaTest.php` (solo este archivo; `src/` no cambia).

Cambios:
1. En el `beforeEach`, antes de todo lo demás, guarda la conexión por defecto actual y crea una conexión de juguete que
   nunca se abre:
   ```php
   $this->conexionReal = config('database.default');
   config([
       'database.connections.credenciales_de_juguete' => ['driver' => 'sqlite', 'database' => ':memory:', 'password' => null],
       'database.default' => 'credenciales_de_juguete',
   ]);
   ```
   y en el resto del `beforeEach` y de los tests reemplaza toda escritura de
   `'database.connections.'.config('database.default').'.password'` por
   `'database.connections.credenciales_de_juguete.password'` (texto literal, sin calcularlo).
2. Agrega un `afterEach` que deje la conexión por defecto como estaba y el entorno como `testing`, para que el
   `RefreshDatabase` cierre su transacción sobre la conexión real:
   ```php
   afterEach(function (): void {
       config(['database.default' => $this->conexionReal]);
       app()['env'] = 'testing';
   });
   ```
3. No cambies ninguna aserción ni el número de tests.
4. Agrega al final del archivo este test, que fija el aislamiento:
   ```php
   it('no toca la contraseña de la conexión que usan las demás pruebas', function (): void {
       $real = $this->conexionReal;
       $antes = config("database.connections.$real.password");

       config(['database.connections.credenciales_de_juguete.password' => 'sistema_pass']);
       enProduccion();
       try {
           CredencialesDePlantilla::comprobar();
       } catch (RuntimeException) {
       }

       expect(config("database.connections.$real.password"))->toBe($antes);
   });
   ```

Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-4 1 --rojo "grep -q 'credenciales_de_juguete' tests/Nucleo/CredencialesDePlantillaTest.php"`
(sale 1: hoy el archivo no usa una conexión propia).

Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-4 1 "! grep -n \"connections.'.config('database.default')\" tests/Nucleo/CredencialesDePlantillaTest.php && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest"`
(sale 0; toda la suite en verde, con un test más que antes en ese archivo).

Criterios de aceptación:
- Ninguna línea del archivo escribe la contraseña de `config('database.default')`.
- Todas las aserciones previas siguen iguales y en verde; el test nuevo pasa.
- `src/` no cambió (`git diff --stat HEAD~1 -- src` vacío tras el commit).

Commit: `git commit --only -- tests/Nucleo/CredencialesDePlantillaTest.php`, mensaje en español que explique que la
prueba ya no altera la conexión que usa RefreshDatabase (falla en MariaDB), sin atribución a IA.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-4 final 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`
(salida 0, sin hallazgos ALTO).

## Fuera de alcance

- `src/Seguridad/CredencialesDePlantilla.php` y cualquier otro archivo.
- Correr la suite contra MariaDB (no hay motor en este entorno; lo hace el arquitecto después).

PLAN_LISTO
