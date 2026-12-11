1. [REPETIDO] `.github/workflows/ci.yml:332-334` / `verificacion.txt:6525-6535`: el check de TypeScript sigue fallando y la verificación final terminó con `exit=1`; no hay una nueva verificación final verde. Corrección: resolver el fallo de `npm run typecheck`, ejecutar CI completo y registrar la comprobación final con todos los checks aprobados.

2. `.github/workflows/desplegar.yml:621-623` y `tests/Feature/DespliegueVuelveAtrasTest.php:566-574`: si falta `age`, los respaldos heredados `.sql` quedan en claro; además, el test valida precisamente ese comportamiento contrario al plan. Corrección: eliminar los `.sql` heredados antes de fallar y ajustar el test para exigir cero `.sql` o temporales.

3. `app/Http/Controllers/Terreno/RegistroController.php:345-350`: `documento_hmac` usa otro mensaje y otra representación de la llave distinta de `HuellaDeDocumento`; los registros no coinciden con la huella usada para buscar y deduplicar. Corrección: reutilizar `HuellaDeDocumento::de($documento)` en `huellaDe()` y probar que la bitácora usa exactamente esa huella.

4. `database/migrations/2026_10_22_000100_create_elementos_table.php:37-45`: el docblock todavía afirma que `ambito = null` hace visible el elemento para todos, contradiciendo el contrato nuevo y el criterio explícito del plan. Corrección: actualizarlo para documentar `null` como “sin ámbito”, visible solo para quienes ven todo, indicando que la semántica se corrige en la migración posterior.

VEREDICTO: CAMBIOS
1. [REPETIDO] `.github/workflows/ci.yml:332-334` / `verificacion.txt:6525-6535`: el check de TypeScript sigue fallando y la verificación final terminó con `exit=1`; no hay una nueva verificación final verde. Corrección: resolver el fallo de `npm run typecheck`, ejecutar CI completo y registrar la comprobación final con todos los checks aprobados.

2. `.github/workflows/desplegar.yml:621-623` y `tests/Feature/DespliegueVuelveAtrasTest.php:566-574`: si falta `age`, los respaldos heredados `.sql` quedan en claro; además, el test valida precisamente ese comportamiento contrario al plan. Corrección: eliminar los `.sql` heredados antes de fallar y ajustar el test para exigir cero `.sql` o temporales.

3. `app/Http/Controllers/Terreno/RegistroController.php:345-350`: `documento_hmac` usa otro mensaje y otra representación de la llave distinta de `HuellaDeDocumento`; los registros no coinciden con la huella usada para buscar y deduplicar. Corrección: reutilizar `HuellaDeDocumento::de($documento)` en `huellaDe()` y probar que la bitácora usa exactamente esa huella.

4. `database/migrations/2026_10_22_000100_create_elementos_table.php:37-45`: el docblock todavía afirma que `ambito = null` hace visible el elemento para todos, contradiciendo el contrato nuevo y el criterio explícito del plan. Corrección: actualizarlo para documentar `null` como “sin ámbito”, visible solo para quienes ven todo, indicando que la semántica se corrige en la migración posterior.

VEREDICTO: CAMBIOS
