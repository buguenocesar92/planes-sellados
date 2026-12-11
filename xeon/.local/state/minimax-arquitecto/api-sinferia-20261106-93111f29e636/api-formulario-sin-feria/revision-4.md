1. `app/Http/Controllers/Ferias/InscripcionController.php:156-157,323-324` y `app/Console/Commands/FormularioVincular.php:76-82`: una inscripción que leyó el espejo abierto antes de vincular puede escribirse después del congelamiento y quedar fuera de la copia. La alta debe usar una transacción/CAS que verifique que el espejo sigue abierto en el mismo commit; agregar test de esa intercalación.

2. `app/Console/Commands/FormularioVincular.php:59-76` y `app/Ferias/Firebase/FirestoreRest.php:1451-1468`: dos vinculaciones concurrentes pueden sobrescribir `vinculadoA` y copiar a destinos distintos. El congelamiento debe ser condicional al `updateTime` leído, rechazando el segundo operador sin sobrescribir el destino.

3. `app/Console/Commands/FormularioConfigurar.php:75-96` y `app/Ferias/Firebase/FirestoreRest.php:1612-1618`: configurar `maxInscripciones` en un formulario con inscripciones existentes deja el contador ausente o desactualizado, permitiendo superar el cupo. Inicializar/reconciliar atómicamente el contador con el total existente, o rechazar la configuración; agregar test.

4. `app/Console/Commands/FormularioConfigurar.php:22`, `FormularioCrear.php:21`, `FormularioEstado.php:19`, `FormularioInscritos.php:20` y `FormularioVincular.php:23`: las cinco clases nuevas no son `final`, incumpliendo la instrucción explícita del plan. Declararlas `final`.

5. `app/Ferias/LectorConfigFormulario.php:25-58`: solo captura errores de `json_decode`; una excepción del validador o del acceso a la lista de comunas escapa como error crudo, pese a que el plan exige que cualquier fallo devuelva `['config' => ...]`. Capturar `Throwable` alrededor de toda la lectura y validación, y probar ese camino.

VEREDICTO: CAMBIOS
1. `app/Http/Controllers/Ferias/InscripcionController.php:156-157,323-324` y `app/Console/Commands/FormularioVincular.php:76-82`: una inscripción que leyó el espejo abierto antes de vincular puede escribirse después del congelamiento y quedar fuera de la copia. La alta debe usar una transacción/CAS que verifique que el espejo sigue abierto en el mismo commit; agregar test de esa intercalación.

2. `app/Console/Commands/FormularioVincular.php:59-76` y `app/Ferias/Firebase/FirestoreRest.php:1451-1468`: dos vinculaciones concurrentes pueden sobrescribir `vinculadoA` y copiar a destinos distintos. El congelamiento debe ser condicional al `updateTime` leído, rechazando el segundo operador sin sobrescribir el destino.

3. `app/Console/Commands/FormularioConfigurar.php:75-96` y `app/Ferias/Firebase/FirestoreRest.php:1612-1618`: configurar `maxInscripciones` en un formulario con inscripciones existentes deja el contador ausente o desactualizado, permitiendo superar el cupo. Inicializar/reconciliar atómicamente el contador con el total existente, o rechazar la configuración; agregar test.

4. `app/Console/Commands/FormularioConfigurar.php:22`, `FormularioCrear.php:21`, `FormularioEstado.php:19`, `FormularioInscritos.php:20` y `FormularioVincular.php:23`: las cinco clases nuevas no son `final`, incumpliendo la instrucción explícita del plan. Declararlas `final`.

5. `app/Ferias/LectorConfigFormulario.php:25-58`: solo captura errores de `json_decode`; una excepción del validador o del acceso a la lista de comunas escapa como error crudo, pese a que el plan exige que cualquier fallo devuelva `['config' => ...]`. Capturar `Throwable` alrededor de toda la lectura y validación, y probar ese camino.

VEREDICTO: CAMBIOS
