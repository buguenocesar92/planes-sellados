1. [`.github/workflows/ci.yml`](/home/cesar/ai-worktrees/inv-endurecer-predespliegue/.github/workflows/ci.yml:333): el check final `TypeScript + Vitest + build` falló. Corrección: resolver el error del job y repetir el CI completo hasta obtener todos los checks exitosos.

2. [`database/migrations/2026_12_01_000003_cifrar_documentos_guardados.php`](/home/cesar/ai-worktrees/inv-endurecer-predespliegue/database/migrations/2026_12_01_000003_cifrar_documentos_guardados.php:43): si dos documentos legacy tienen el mismo RUT con distinto formato, la segunda fila queda con huella `null` y se cifra nuevamente en cada `up()`. No es idempotente. Corrección: no reescribir filas ya cifradas, resolver la colisión de forma estable y agregar un test de segunda ejecución.

3. [`.github/workflows/desplegar.yml`](/home/cesar/ai-worktrees/inv-endurecer-predespliegue/.github/workflows/desplegar.yml:591): si falta `age` o falla al cifrar un respaldo legacy, el `.sql` claro queda en disco. Corrección: validar `age` antes de procesar legacy y usar temporales/trampas para garantizar que ningún `.sql` claro sobreviva a un fallo.

4. [`resources/js/terreno/pages/Terreno/Historial.tsx`](/home/cesar/ai-worktrees/inv-endurecer-predespliegue/resources/js/terreno/pages/Terreno/Historial.tsx:79): `ambito === null` también representa a quien ve todo, pero la interfaz afirma que solo ve sus visitas. Corrección: enviar un indicador explícito de `veTodo` desde el controlador y mostrar que se está viendo todo el historial.

5. [`tests/Feature/Seguridad/Predespliegue/MfaTerrenoRespetaMetodosTest.php`](/home/cesar/ai-worktrees/inv-endurecer-predespliegue/tests/Feature/Seguridad/Predespliegue/MfaTerrenoRespetaMetodosTest.php:38): los tests solo comprueban que no se marca la sesión; no prueban que el código vigente no se consuma, ni cubren directamente `SolicitarSegundoFactorTerrenoAction::execute()`. Corrección: afirmar que el código sigue vigente y probar `execute()` sin envío ni generación.

6. [`tests/Feature/WorkflowDeDespliegueTest.php`](/home/cesar/ai-worktrees/inv-endurecer-predespliegue/tests/Feature/WorkflowDeDespliegueTest.php:22): la verificación de Tarea 7 terminó con un test omitido, pese a que el plan exige cero omitidos. Corrección: habilitar `ext-yaml` o usar un parser disponible, quitar el `skip` y repetir la verificación.

VEREDICTO: CAMBIOS
1. [`.github/workflows/ci.yml`](/home/cesar/ai-worktrees/inv-endurecer-predespliegue/.github/workflows/ci.yml:333): el check final `TypeScript + Vitest + build` falló. Corrección: resolver el error del job y repetir el CI completo hasta obtener todos los checks exitosos.

2. [`database/migrations/2026_12_01_000003_cifrar_documentos_guardados.php`](/home/cesar/ai-worktrees/inv-endurecer-predespliegue/database/migrations/2026_12_01_000003_cifrar_documentos_guardados.php:43): si dos documentos legacy tienen el mismo RUT con distinto formato, la segunda fila queda con huella `null` y se cifra nuevamente en cada `up()`. No es idempotente. Corrección: no reescribir filas ya cifradas, resolver la colisión de forma estable y agregar un test de segunda ejecución.

3. [`.github/workflows/desplegar.yml`](/home/cesar/ai-worktrees/inv-endurecer-predespliegue/.github/workflows/desplegar.yml:591): si falta `age` o falla al cifrar un respaldo legacy, el `.sql` claro queda en disco. Corrección: validar `age` antes de procesar legacy y usar temporales/trampas para garantizar que ningún `.sql` claro sobreviva a un fallo.

4. [`resources/js/terreno/pages/Terreno/Historial.tsx`](/home/cesar/ai-worktrees/inv-endurecer-predespliegue/resources/js/terreno/pages/Terreno/Historial.tsx:79): `ambito === null` también representa a quien ve todo, pero la interfaz afirma que solo ve sus visitas. Corrección: enviar un indicador explícito de `veTodo` desde el controlador y mostrar que se está viendo todo el historial.

5. [`tests/Feature/Seguridad/Predespliegue/MfaTerrenoRespetaMetodosTest.php`](/home/cesar/ai-worktrees/inv-endurecer-predespliegue/tests/Feature/Seguridad/Predespliegue/MfaTerrenoRespetaMetodosTest.php:38): los tests solo comprueban que no se marca la sesión; no prueban que el código vigente no se consuma, ni cubren directamente `SolicitarSegundoFactorTerrenoAction::execute()`. Corrección: afirmar que el código sigue vigente y probar `execute()` sin envío ni generación.

6. [`tests/Feature/WorkflowDeDespliegueTest.php`](/home/cesar/ai-worktrees/inv-endurecer-predespliegue/tests/Feature/WorkflowDeDespliegueTest.php:22): la verificación de Tarea 7 terminó con un test omitido, pese a que el plan exige cero omitidos. Corrección: habilitar `ext-yaml` o usar un parser disponible, quitar el `skip` y repetir la verificación.

VEREDICTO: CAMBIOS
