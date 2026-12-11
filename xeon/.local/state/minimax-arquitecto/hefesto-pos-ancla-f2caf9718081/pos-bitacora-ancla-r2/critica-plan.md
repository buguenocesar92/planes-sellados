Revisé el plan contra el código real. Casi todo lo que cita existe y calza:

- **Referencias del diagnóstico:** `CadenaDeBitacora.php:51-85` y `:56-58`; `Arranque.php:18-19`, `:33-34`; `tests/Pest.php:58-71`; `ci.yml:69`, `:181-189`; `phpstan.neon:30-37`; `tools/aplicar-motor-db.php:269-286`.
- **Paso de PostgreSQL:** el servicio `postgres` y su `POSTGRES_DB: sistema_portabilidad_test` (`ci.yml:49-59`) y `PORTABILIDAD_PGSQL_PASSWORD` (`ci.yml:78`). Que el paso nuevo no rompa `MotorPostgresTest` ni `CiDelNucleoTest` lo infiero de leer ambos archivos; no corrí ninguna prueba.
- **Lógica de los tests:** el orden «cadena antes que secuencia» calza con lo que esperan. En el test de concurrencia, `QueryException` llega a la conexión `pos_segunda` porque ahí no hay transacción externa (`transactions == 1`), así que Laravel no la convierte en `DeadlockException`.
- **Autoload:** el que se registra desde `tests/Pest.php` no choca con `PaqueteDelNucleoNoViajaTest`.

Hay siete objeciones concretas. Las cuatro primeras tocan tests sellados que se copian byte a byte, así que hay que corregirlas antes de sellar.

1. **Un test puede pasar con código incorrecto.** `AnclaDeBitacoraTest.php`, «si el ancla cambia durante la escritura…» (plan:501), usa `->toThrow(RuntimeException::class)`. `QueryException` hereda de `PDOException`, que hereda de `RuntimeException`: cualquier error de base cumple el test aunque no exista el comparar-y-fijar.
   **Corrección:** `->toThrow(RuntimeException::class, 'cambió durante la escritura')`.

2. **«Sin tocar la base» no detecta una transacción abierta antes de validar.** En los tests «rechaza un tenant…» (plan:519-539) y «rechaza una fila a la que le falta un campo…» (plan:552-562), el registro de consultas no anota el `BEGIN` de `beginTransaction()`. Una implementación que abre la transacción y valida adentro pasa igual, y eso contradice el punto 1 de (d), que pide validar antes de tocar la base.
   **Corrección:** en ambos tests agregar
   `$transacciones = 0; Event::listen(\Illuminate\Database\Events\TransactionBeginning::class, function () use (&$transacciones): void { $transacciones++; });`
   antes de `DB::enableQueryLog()`, y `->and($transacciones)->toBe(0)` en la cadena de `expect`. Agregar también `use Illuminate\Support\Facades\Event;`.

3. **Falta probar el contrato con POS-1, que es la razón del diseño.** Ningún test llama a `anexar()` dentro de una `DB::transaction` externa (punto 2 de (d): punto de guardado). Una implementación que confirma por su cuenta, abre otra conexión o reconecta pasaría la suite.
   **Corrección:** agregar al test 1:
   ```php
   it('dentro de una transaccion externa que se revierte no queda ni la fila ni el ancla', function () {
       anclaAnexar();
       $antes = anclaDe();
       try {
           DB::transaction(function (): void {
               anclaAnexar(cambios: ['objeto_id' => 'V2']);
               throw new LogicException('falla del ejecutor');
           });
       } catch (LogicException) {
       }
       expect(DB::table(ANCLA_TABLA_PRUEBA)->count())->toBe(1)
           ->and(anclaDe())->toEqual($antes)
           ->and(anclaVerificar())->toBeNull();
   });
   ```

4. **El test de concurrencia acepta cualquier `QueryException`** (plan:709). Un error de conexión o de SQL en `pos_segunda` también marca `$bloqueada = true`. Hoy `$despues` lo atenúa, pero no prueba que fue una espera por bloqueo.
   **Corrección:** `catch (QueryException $e) { $bloqueada = ($e->errorInfo[1] ?? null) === 1205 || ($e->errorInfo[0] ?? null) === '55P03'; }`.

5. **Dos chequeos del comando 6 se cumplen con un comentario.** `grep -q "upsert("` y `grep -q "lockForUpdate()"` (plan:748) pasan aunque esas palabras solo aparezcan en un comentario. El texto del plan reconoce que ningún test cobra `lockForUpdate()`, así que este chequeo es lo único que lo exige.
   **Corrección:** reemplazarlos por `grep -qE -- '->upsert\(\s*\[' …` y `grep -qE -- '->lockForUpdate\(\)\s*->first\(' presets/modulos/pos/src/Seguridad/EscritorDeBitacora.php`.

6. **El comando 0 nace en rojo.** El HEAD del worktree está separado en `7e7e74fb` (`.git/worktrees/hefesto-pos-ancla/HEAD`), no en la rama. La primera corrida deja una marca roja en la evidencia que solo se limpia repitiendo el mismo comando.
   **Corrección:** antes del comando 0, indicar `git switch feature/pos-bitacora-ancla-r2`. La rama ya existe en `refs/heads`.

7. **Borrar todo no se detecta y el README no está obligado a decirlo.** Por la regla 5 de (c), sin filas y sin ancla el resultado es `null`: borrar todas las filas de un tenant y su ancla da «íntegra». Esto cae dentro del límite del punto 7 del Diagnóstico, pero el README no está obligado a explicitarlo y ningún comando lo exige.
   **Corrección:** en (e), agregar un párrafo obligatorio: «`verificarConAncla` no distingue un tenant sin operaciones de uno al que se le borraron todas las filas y el ancla». Y en el comando 6: `grep -q "no distingue un tenant sin operaciones" presets/modulos/pos/README.md`.

CRITICA: OBJECIONES
