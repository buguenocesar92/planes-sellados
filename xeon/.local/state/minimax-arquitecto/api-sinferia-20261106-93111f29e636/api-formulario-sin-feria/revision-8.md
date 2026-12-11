1. [REPETIDO] `app/Http/Controllers/Ferias/InscripcionController.php:314-335`, `app/Ferias/Contratos/RepositorioFerias.php:107,512`, `tests/Feature/Ferias/CupoInscripcionesApiTest.php:78-128`: el cupo se cobra al confirmar y se agrega `lista_espera`; el plan exige `crearInscripcionConCupo()` con inscripción, contacto y contador en un mismo commit CAS, y 409 al agotarse durante el alta. Corrige implementación y tests al contrato sellado.

2. [REPETIDO] `app/Ferias/ConfiguracionFormulario.php:128-133,383-389`, `app/Console/Commands/FormularioCrear.php:52-57`, `tests/Unit/Ferias/ConfiguracionFormularioTest.php:248-260`: una configuración parcial desactiva edad/género y crear sin configuración los deja desactivados. Ausente, `null` o `[]` debe producir ambos activos.

3. [REPETIDO] `app/Ferias/ConfiguracionFormulario.php:139-146`, `tests/Feature/Ferias/FormularioDinamicoApiTest.php:103-114`: se fuerza excluir Graneros y se cierra el formulario con `comunasExcluidas: []`. El plan exige aceptar esa configuración y permitir Graneros cuando las listas lo permiten.

4. [REPETIDO] `app/Ferias/ConfiguracionFormulario.php:44-60,648-667`, `tests/Unit/Ferias/ConfiguracionFormularioTest.php:233-245`: `rut`, `run` y otros términos se tratan como palabras completas y se añadió una lista negra distinta. Debe usarse exactamente `LISTA_NEGRA` del plan y comparación por prefijo; `ruta_llegada` no es una excepción válida.

5. [REPETIDO] `app/Ferias/ConfiguracionFormulario.php:111-125`, `tests/Unit/Ferias/LectorConfigFormularioTest.php:62-82`: en modo estricto se rechaza `null`. El plan exige que una clave ausente o `null` use su valor por omisión; ajusta código y prueba.

6. `app/Console/Commands/FormularioLimpiarVinculado.php:1`, `app/Console/Commands/FormularioRecontar.php:1`, `app/Ferias/Contratos/ResultadoConfirmacion.php:1`, `app/Ferias/Contratos/ResultadoCongelamiento.php:1`, `app/Ferias/Contratos/ResultadoLimpieza.php:1`, `resources/views/ferias/lista-espera.blade.php:1`, `tests/Feature/Ferias/LimpiarVinculadoTest.php:1`: se incorporaron comandos, estados, vista y documentación de limpieza/reconteo/lista de espera fuera del alcance del plan sellado. Elimínalos y deja solo los archivos y comportamientos definidos en las tareas 1–6.

7. [REPETIDO] `/home/cesar/Dev/muni/.worktrees/api-sinferia-20261106/.superpowers/minimax/api-formulario-sin-feria/verificacion.txt:25939`, `.../status.txt:1`: hay evidencia del `git status` automatizado, pero no de `sesion soltar .`, y `status.txt` solo reporta archivos sin rastrear, no el estado final completo. Registra ambas verificaciones exigidas por la Tarea 6.

VEREDICTO: CAMBIOS
1. [REPETIDO] `app/Http/Controllers/Ferias/InscripcionController.php:314-335`, `app/Ferias/Contratos/RepositorioFerias.php:107,512`, `tests/Feature/Ferias/CupoInscripcionesApiTest.php:78-128`: el cupo se cobra al confirmar y se agrega `lista_espera`; el plan exige `crearInscripcionConCupo()` con inscripción, contacto y contador en un mismo commit CAS, y 409 al agotarse durante el alta. Corrige implementación y tests al contrato sellado.

2. [REPETIDO] `app/Ferias/ConfiguracionFormulario.php:128-133,383-389`, `app/Console/Commands/FormularioCrear.php:52-57`, `tests/Unit/Ferias/ConfiguracionFormularioTest.php:248-260`: una configuración parcial desactiva edad/género y crear sin configuración los deja desactivados. Ausente, `null` o `[]` debe producir ambos activos.

3. [REPETIDO] `app/Ferias/ConfiguracionFormulario.php:139-146`, `tests/Feature/Ferias/FormularioDinamicoApiTest.php:103-114`: se fuerza excluir Graneros y se cierra el formulario con `comunasExcluidas: []`. El plan exige aceptar esa configuración y permitir Graneros cuando las listas lo permiten.

4. [REPETIDO] `app/Ferias/ConfiguracionFormulario.php:44-60,648-667`, `tests/Unit/Ferias/ConfiguracionFormularioTest.php:233-245`: `rut`, `run` y otros términos se tratan como palabras completas y se añadió una lista negra distinta. Debe usarse exactamente `LISTA_NEGRA` del plan y comparación por prefijo; `ruta_llegada` no es una excepción válida.

5. [REPETIDO] `app/Ferias/ConfiguracionFormulario.php:111-125`, `tests/Unit/Ferias/LectorConfigFormularioTest.php:62-82`: en modo estricto se rechaza `null`. El plan exige que una clave ausente o `null` use su valor por omisión; ajusta código y prueba.

6. `app/Console/Commands/FormularioLimpiarVinculado.php:1`, `app/Console/Commands/FormularioRecontar.php:1`, `app/Ferias/Contratos/ResultadoConfirmacion.php:1`, `app/Ferias/Contratos/ResultadoCongelamiento.php:1`, `app/Ferias/Contratos/ResultadoLimpieza.php:1`, `resources/views/ferias/lista-espera.blade.php:1`, `tests/Feature/Ferias/LimpiarVinculadoTest.php:1`: se incorporaron comandos, estados, vista y documentación de limpieza/reconteo/lista de espera fuera del alcance del plan sellado. Elimínalos y deja solo los archivos y comportamientos definidos en las tareas 1–6.

7. [REPETIDO] `/home/cesar/Dev/muni/.worktrees/api-sinferia-20261106/.superpowers/minimax/api-formulario-sin-feria/verificacion.txt:25939`, `.../status.txt:1`: hay evidencia del `git status` automatizado, pero no de `sesion soltar .`, y `status.txt` solo reporta archivos sin rastrear, no el estado final completo. Registra ambas verificaciones exigidas por la Tarea 6.

VEREDICTO: CAMBIOS
