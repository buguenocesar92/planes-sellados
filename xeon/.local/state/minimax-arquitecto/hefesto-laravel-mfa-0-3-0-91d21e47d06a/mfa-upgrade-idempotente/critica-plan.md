Encontré tres objeciones concretas y una nota que no bloquea. Revisé el plan contra el código real: los stubs de migraciones, el service provider, `AjustesMfa`, `TestCase` y los tests de publicación y documentación. Casi todo lo que el plan afirma coincide con el código:
- **Lista exacta y publicación:** la lista exacta está en `tests/Feature/PurgaDeCodigosEnClaroTest.php:29-43`. `PublicacionTest` y `PublicacionParaQuienActualizaTest` no comprueban esa lista.
- **Caché:** la llave de caché `hefesto-mfa.ajuste.step_up` coincide con `src/Support/AjustesMfa.php:540-543`.
- **Patrón del `throw`:** el `throw` sin `use` sigue `agregar_tipo_de_dueno_a_credenciales_mfa.php.stub:97`.
- **Orden:** ordenar por el nombre del archivo de destino deja la conversión primero.

## Objeciones

1. **Ningún test protege los códigos de recuperación de una base `develop` o muni (dato que podría perderse).** `agregar_tipo_de_dueno_a_credenciales_mfa.php.stub:12-16,40` existe para convertir tablas `mfa_recovery_codes` con `user_id` + `code_hash`, la forma que usa `tests/Feature/MigracionTipoDeDuenoTest.php:12-18`. Si la conversión borrara esa tabla al ver solo `user_id`, los 13 tests seguirían pasando: el test de esquema desconocido usa `(id, otra)`, sin `user_id`. Esa base perdería sus códigos válidos sin que nadie lo note.

   **Corrección:** agregar este test a `ActualizarDesde020Test.php` y pasar de "(13 passed)" a "(14 passed)":
   ```php
   it('una tabla de códigos de develop o muni (user_id + code_hash) no se descarta: la convierte la migración del dueño', function (): void {
       upgSinTablasDelPaquete();
       Schema::create('mfa_recovery_codes', function (Illuminate\Database\Schema\Blueprint $t): void {
           $t->id();
           $t->unsignedBigInteger('user_id');
           $t->string('code_hash');
           $t->timestamp('used_at')->nullable();
           $t->timestamps();
       });
       DB::table('mfa_recovery_codes')->insert(['user_id' => 7, 'code_hash' => 'h', 'created_at' => now(), 'updated_at' => now()]);

       upgCorrerTodas();

       expect(DB::table('mfa_recovery_codes')->count())->toBe(1)
           ->and((int) DB::table('mfa_recovery_codes')->value('authenticatable_id'))->toBe(7)
           ->and(DB::table('mfa_recovery_codes')->value('code_hash'))->toBe('h');
   });
   ```
   Agregar también la mutación (e): reducir la condición de borrado a `Schema::hasColumn('mfa_recovery_codes', 'user_id')`. Se respalda y restaura con `cp`/`cmp`, igual que las otras mutaciones. El rojo se toma con `--filter="develop o muni"`.

2. **Falta en la verificación un test existente que la etiqueta nueva puede romper.** `tests/Feature/MigracionesDe126Test.php:29-48` revisa que ningún prefijo de fecha se repita entre todas las etiquetas `hefesto-mfa-migra*`. La etiqueta nueva `hefesto-mfa-migracion-desde-0-2` entra en ese barrido. Tampoco se corre `MigracionTipoDeDuenoTest`, aunque las guardas tocan la misma tabla.

   **Corrección:** agregar al segundo comando de verificación de la Tarea 1 `tests/Feature/MigracionesDe126Test.php tests/Feature/MigracionTipoDeDuenoTest.php`.

3. **El README nuevo puede romper un test que ya existe.** `tests/Feature/DocumentacionTest.php:90` exige que el README no contenga `hefesto-mfa-new-migrations`. Esa es justo la etiqueta con la que 0.2.0 publicaba sus migraciones (`CHANGELOG.md:102`). Lo natural es nombrarla en una sección "Actualizar desde 0.2.0", y el plan no lo prohíbe.

   **Corrección:** agregar en la Tarea 2: «No nombrar `hefesto-mfa-new-migrations` en el README (`DocumentacionTest.php:90` lo prohíbe); referirse a las migraciones de 0.2.0 solo por sus nombres de archivo.»

4. **El test de las migraciones viejas da por hecha una premisa que el plan no comprobó.** El test espera `QueryException` al correr el fixture `2026_11_17_000002_create_mfa_recovery_codes_table` sobre una base 0.3.0. Eso supone que el stub de 0.2.0 no tiene una guarda `Schema::hasTable`. Si la tiene, el test queda rojo para siempre y la frase del README sobre `migrate:fresh` es falsa. Desde aquí no pude ver `origin/main`: lo dejo como premisa sin verificar, no como error confirmado.

   **Corrección:** en el paso 1, junto a la revisión de `return new class`, agregar:
   `bash $S/verificar.sh mfa-upgrade-idempotente 1 '! grep -q "hasTable" tests/Fixtures/migraciones-0-2-0/2026_11_17_000002_create_mfa_recovery_codes_table.php.stub'`
   Si falla: `bloqueo.md` y PARAR.

**Nota, no bloquea:** todos los tests corren en SQLite (`tests/TestCase.php:92-97`). Que los nombres de índice sean globales, el `rename` y el `dropUnique` funcionan distinto en MariaDB, que es la base de producción de Hefesto. El plan lo deja al CI de la PR #14. Conviene escribir en «Fuera de alcance» que la conversión no se probó en MariaDB, para que no se asuma cubierta.

CRITICA: OBJECIONES
