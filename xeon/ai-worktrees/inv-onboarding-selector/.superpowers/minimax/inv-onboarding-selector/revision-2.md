1. [REPETIDO] `tests/Feature/OnboardingJsPreAccionTest.php:20`: sigue usando `markTestSkipped()`, permitiendo que la suite PHP quede verde sin probar JS. Corrección: eliminar el skip y hacer fallar la prueba si falta Node; mantener el paso obligatorio del CI.

2. [REPETIDO] `tests/Feature/OnboardingPreAccionTest.php:120`: `verificacion.txt` muestra que el test de edición inválida no lanza `InvalidArgumentException`. Corrección: reparar la barrera `saving` o el test para que `find → asignación inválida → save()` falle y conserve intactos los datos.

3. [REPETIDO] `tests/Feature/OnboardingPreAccionTest.php:200,226`: las pruebas Livewire de rechazo del formulario fallan según `verificacion.txt`; por tanto aún no demuestran la validación real. Corrección: ajustar la interacción/assertion al error real de Filament y verificar que no se persista el paso.

VEREDICTO: CAMBIOS
1. [REPETIDO] `tests/Feature/OnboardingJsPreAccionTest.php:20`: sigue usando `markTestSkipped()`, permitiendo que la suite PHP quede verde sin probar JS. Corrección: eliminar el skip y hacer fallar la prueba si falta Node; mantener el paso obligatorio del CI.

2. [REPETIDO] `tests/Feature/OnboardingPreAccionTest.php:120`: `verificacion.txt` muestra que el test de edición inválida no lanza `InvalidArgumentException`. Corrección: reparar la barrera `saving` o el test para que `find → asignación inválida → save()` falle y conserve intactos los datos.

3. [REPETIDO] `tests/Feature/OnboardingPreAccionTest.php:200,226`: las pruebas Livewire de rechazo del formulario fallan según `verificacion.txt`; por tanto aún no demuestran la validación real. Corrección: ajustar la interacción/assertion al error real de Filament y verificar que no se persista el paso.

VEREDICTO: CAMBIOS
