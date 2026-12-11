cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-06T18:08:43-03:00 contexto: git archive HEAD 1b7157c + .superpowers/minimax/bitacora-cadena/plan.md
---
- **[FONDO] T2, línea 383:** el evento persistente `bitacora.pendientes_encadenados` guarda los IDs de las filas en `datos`, aunque el mismo plan indica que `datos` debe contener nombres de campos, nunca valores. Importa porque conserva valores de la bitácora en la evidencia que debería respetar esa regla de minimización. **Corrección:** guardar solo `total` en el evento; ajustar el criterio que exige `ids` y verificar que no se persistan IDs.

- **[FONDO] T1, líneas 159–168 y 676–696:** las pruebas comprueban que se emite `FOR UPDATE` y que las consultas caben dentro de una transacción, pero no prueban que dos escritores concurrentes serialicen correctamente. Una implementación podría leer la cabeza antes del bloqueo y usar ese valor obsoleto; las pruebas secuenciales pasarían y, en concurrencia, una escritura fallaría por el índice único. **Corrección:** añadir una prueba con dos conexiones y transacciones solapadas en MariaDB y PostgreSQL que exija que ambas escrituras completen y deje secuencias 1 y 2 con la cabeza en 2; ejecutar fuera de la transacción de `RefreshDatabase`.

- **[FORMA] T2, línea 762:** `InmutabilidadEnBaseDeDatos.php:35-46` no apunta al vector de columnas protegidas, sino a comentarios sobre `DELETE` y `REPLACE`. **Corrección:** citar `InmutabilidadEnBaseDeDatos.php:93-95` para las columnas inmutables, y `:158` para las columnas de asignación única, según corresponda.

CRITICA: OBJECIONES
--- rc=0
