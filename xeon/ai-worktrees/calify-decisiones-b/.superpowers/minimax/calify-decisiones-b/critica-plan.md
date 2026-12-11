## Crítica al plan `calify-decisiones-b`

Contrasté el plan con los archivos de la base 2781858. Los números de línea que cita para los dos borradores son correctos: en la política, las líneas 7, 9, 11, 34, 39, 52, 55 y 67; en los términos, las 7, 10, 23, 24, 31, 42 y 62. También son correctos `config/calify.php:72`, `config/backup.php:347-373`, `routes/console.php:20-29`, `ComandosLegalesTest.php:51` y `CHANGELOG.md:10`.

Revisé el cálculo de la Tarea 2 contra `vendor/spatie/laravel-backup/src/Tasks/Cleanup/Strategies/DefaultStrategy.php:36,42-69`. Con 7 + 22 días y los demás periodos en 0, `removeBackupsOlderThan` borra lo que tenga más de 29 días. Como la limpieza corre a la 01:00 y el respaldo a la 01:30, un respaldo dura un poco menos de 30 días, así que el número es correcto.

Encontré cinco objeciones:

1. **La fila 39 de la política dice algo falso sobre la facturación.** Según `AccountController.php:180`, el borrado de la cuenta es inmediato y sin SoftDeletes. Pero `billing_orders.user_id` usa `nullOnDelete` (`database/migrations/2026_11_15_000001_create_billing_tables.php:39`), así que las órdenes de cobro siguen existiendo después de borrar la cuenta. La fila nueva solo exceptúa los «registros de seguridad y acceso (fila de abajo)». Eso contradice la fila 41 (Facturación) y promete un borrado que no ocurre. Además, «fila de abajo» es ambiguo, porque esa fila está tres más abajo.
   **Corrección:** cambiar la línea 39 a `| Cuenta y datos de uso | Mientras dure el servicio; al eliminar tu cuenta se borran de inmediato de la base de datos y de los respaldos dentro de 30 días, salvo la facturación y los registros de seguridad y acceso (filas de abajo) |`. Hay que actualizar ese mismo texto en las dos aserciones del test (líneas 82 y 107 del plan).

2. **Ningún test comprueba que las demás líneas siguen igual.** El plan prohíbe tocar otros `[REVISAR CÉSAR]`, `[COMPLETAR]` y `[PLAZO]`. Sin embargo, `DecisionesEnBorradoresTest` solo busca que las líneas nuevas estén presentes. Si el implementador borra o modifica otra línea, los tests seguirían pasando.
   **Corrección:** agregar al test de la Tarea 1 un caso `it('no toca ningún otro marcador pendiente', …)` con dos aserciones:
   - `substr_count($politica(), '[REVISAR CÉSAR') === 7`. Hoy son 10, en las líneas 3, 9, 11, 24, 30, 31, 33, 34, 53 y 58; se quitan las de las líneas 9, 11 y 34.
   - `substr_count($terminos(), '[REVISAR CÉSAR') === 3`. Hoy son 6, en las líneas 3, 10, 15, 23, 31 y 59; se quitan las de las líneas 10, 23 y 31.

   Además, agregar dos líneas a la verificación de la Tarea 1:
   - `git diff --numstat 2781858 -- resources/legal/borradores/politica-privacidad.md | command grep -qE "^7[[:space:]]+8[[:space:]]"` (7 líneas reemplazadas y 1 borrada).
   - `git diff --numstat 2781858 -- resources/legal/borradores/terminos-servicio.md | command grep -qE "^6[[:space:]]+7[[:space:]]"` (6 reemplazadas y 1 borrada).

3. **El test de la Tarea 2 solo lee la configuración.** No comprueba que un respaldo de más de 30 días se borre de verdad. Si mañana se cambia la estrategia en `config('backup.cleanup.strategy')`, o un ajuste de `delete_oldest_backups_when_using_more_megabytes_than` altera el comportamiento, el test seguiría en verde.
   **Corrección:** agregar un `it` que haga lo siguiente:
   - Usar `Storage::fake()` sobre el disco destino de `config('backup.backup.destination.disks')`.
   - Crear dos `.zip` en la carpeta `config('backup.backup.name')`, uno con `touch()` a 31 días atrás, otro a 10 días y un tercero de hoy.
   - Correr `Artisan::call('backup:clean')`.
   - Comprobar que se borró solo el de 31 días.

   Si esto no se puede montar con el disco falso, el plan tiene que decirlo y explicar por qué queda solo el candado de configuración.

4. **El test que el plan llama «literal» no se mantendrá literal.** La Tarea 2 usa el nombre completo `\Illuminate\Console\Scheduling\Schedule::class` dentro del cuerpo, y el paso `pint` de la verificación probablemente lo reescriba con un `use` (no verifiqué qué reglas aplica la configuración de Pint del repo).
   **Corrección:** escribir `use Illuminate\Console\Scheduling\Schedule;` arriba y `app(Schedule::class)`, igual que en `tests/Feature/Legal/ComandosLegalesTest.php:5,82`.

5. **Los términos quedan contradictorios.** El nuevo 3.2 dice «no hacemos cobros automáticos», lo que coincide con `Billing.php:106-127`. Pero el 4.1 sigue hablando de «cancelar» desde `[LUGAR DE CANCELACIÓN]`, y el 12 habla de «renovación automática». Un abogado o un usuario leerá ambas cosas a la vez.
   **Corrección:** como mínimo, en `## Fuera de alcance`, anotar que el 4.1 y el 12 deben reescribirse según el 3.2 antes de aprobar (punto A de César). Si no, reemplazar el 4.1 por `4.1 El Usuario puede dejar de usar Calify cuando quiera; como no hay cobros automáticos, no hay nada que cancelar. Para borrar la cuenta y sus datos, ver el punto 4.3.` y agregar su aserción al test.

No encontré problemas de seguridad: el plan no crea endpoints ni maneja secretos. Un aviso que el plan ya reconoce: la promesa de borrar los respaldos en 30 días solo se cumple en producción cuando dev-71 configure la retención de restic, porque en la isla la Tarea 2 no tiene efecto (`routes/console.php:20`). El texto no se puede aprobar antes de eso.

CRITICA: OBJECIONES
