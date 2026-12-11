He revisado el plan contra el código real. Lo que se confirma:

- **Los 3 errores de PHPStan y sus arreglos están bien.**
  - En `Diagnosticador.php:76`, el `@property list<array<string, mixed>>|null` de `Rescate.php:55` hace que `is_array` siempre sea verdadero.
  - En `:418`, `$completo` siempre vale `true` en ese punto.
  - En `DiagnosticarPendientes.php:28`, después de `whereIn` PHPStan resuelve `chunkById` contra `Query\Builder`.
- **El test nuevo de 1b es correcto.**
  - El HEAD a `cdn.fotos-externas.example/espiga/logo.png` lo rechaza `ClienteHttpSeguro.php:304-305`: `ResolvedorFalso` devuelve `[]` para un host que no conoce y salta `NoResuelve` antes del transporte. Así no aparece entre las peticiones registradas y `medios_bytes_estimados` sigue en 204800×2.
  - Sin el `strtolower` de la línea 76 el gap seguiría saliendo (`:581`), así que el test lo detecta.
- **El nuevo `wordpress-medios-aprobados.json` no rompe nada.** `rescate-diagnosticos-emitidos.test.mjs:20-28` solo exige que estén los seis sitios y valida los archivos extra.

Objeciones:

1. **La Tarea final corre la suite completa en local, y eso contradice la regla de César.** La regla vigente dice «PHPStan nivel 8 y las suites completas en GitHub», y el propio r2 la citaba: «nada de carga en este xeon… la suite completa… los corre el CI del PR». El paso final 1 (`rm -rf … && carga-segura … vendor/bin/pest`, 655 tests) la incumple. El plan lo justifica porque el test Node necesita `build/`, pero no hace falta:
   - `DiagnosticadorTest.php` por sí solo escribe los seis JSON más el nuevo.
   - Solo `rescate-eventos-emitidos.test.mjs:28` necesita otro test PHP, y ese no tiene relación con esta rama.

   **Corrección:** cambiar el paso 1 por `rm -rf packages/hefesto-rescate/build && ~/bin/carga-segura rescate-diagnostico-r3-tfinal -- env -C packages/hefesto-rescate php -d memory_limit=1G vendor/bin/pest tests/Feature/Diagnostico/DiagnosticadorTest.php`. Cambiar el 1b por `… env -C schemas node --test test/rescate-diagnosticos-emitidos.test.mjs test/rescate.test.mjs`, sin el de eventos. Añadir a «Fuera de alcance» que la suite completa la corre el CI del PR.

2. **Falta comprobar Pint.** El CI corre `./vendor/bin/pint --test` sobre todo el repo (`ci.yml:153-154`), que incluye `packages/`. El worktree no tiene `vendor/` en la raíz, pero sí `packages/hefesto-rescate/vendor/bin/pint`.

   **Corrección:** antes del commit de la Tarea 1, añadir `verificar.sh rescate-diagnostico-r3 1 'env -C packages/hefesto-rescate vendor/bin/pint --test src/Diagnostico/Diagnosticador.php src/Consola/DiagnosticarPendientes.php tests/Feature/Diagnostico/DiagnosticadorTest.php'` con salida 0. Si falla, se corre el mismo comando sin `--test` y se repite la verificación.

3. **Nada en la evidencia demuestra que el test nuevo existe y se ejecutó.** La verificación de la Tarea 1 corre `DiagnosticadorTest.php` entero, así que sale 0 aunque el constructor no agregue el test. Lo mismo pasa en la Tarea 2 con «xxe en UTF-16LE sin BOM» y con el caso del índice `maxUrlsSitemap: 4000`: se dan por cumplidos pero el código de salida no los prueba.

   **Corrección:** añadir comandos que fallen si el filtro no encuentra el test:
   - `verificar.sh … 1 '~/bin/carga-segura rescate-diagnostico-r3-t1 -- env -C packages/hefesto-rescate php -d memory_limit=1G vendor/bin/pest tests/Feature/Diagnostico/DiagnosticadorTest.php --filter="un host de medios aprobado" --fail-on-empty-test-suite'`.
   - En la Tarea 2, comandos análogos con `--filter="UTF-16LE"` sobre `ReglasTest.php` y con el nombre literal del caso de 4000 sobre `DiagnosticadorLimitesTest.php`.

4. **Una afirmación del diagnóstico 3 es falsa.** Dice que `$completo` «solo baja a `false` antes de un `break`», pero `Diagnosticador.php:421-423` lo pone en `false` sin `break`. La equivalencia del paso 3 se sostiene igual, porque `:422` va después de `:418` en la misma iteración `n === 1`.

   **Corrección:** reescribir la frase así: «en `:418` `$completo` vale `true`: solo `:411` (seguido de `break`) lo baja antes, y `:422` va después».

5. **La justificación del paso 4 no prueba lo que dice.** Afirma que el barrido de cada minuto «acota» los pendientes y cita `TrabajoDeDiagnosticoTest.php:58-63`. Ese test solo comprueba la expresión del cron y `withoutOverlapping`; no limita cuántos rescates hay en `creado`/`diagnosticando`. El cambio sigue siendo aceptable porque `pluck('id')` solo carga ids, pero el motivo debe ser el verdadero.

   **Corrección:** reemplazar la frase por «se acepta porque solo se cargan los ids (cadenas cortas), no modelos; el orden `orderBy('id')` es el mismo que usaba `chunkById`».

CRITICA: OBJECIONES
