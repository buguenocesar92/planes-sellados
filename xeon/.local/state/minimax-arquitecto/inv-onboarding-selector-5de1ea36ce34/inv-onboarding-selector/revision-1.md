1. `tests/Feature/OnboardingPreAccionTest.php:154-160`: el test del formulario solo inspecciona texto fuente; no prueba la validación real de Filament. Corrección: enviar valores permitidos/prohibidos mediante el formulario o Livewire y afirmar errores y persistencia.

2. `tests/Feature/OnboardingPreAccionTest.php:94`: `query()->update()` evita el evento `saving`, por lo que no prueba la edición mediante el modelo. Corrección: hidratar el modelo, modificarlo y ejecutar `save()`; probar también el rechazo al cambiar una preacción inválida.

3. `tests/Feature/OnboardingJsPreAccionTest.php:18-20`: la suite PHP queda verde omitiendo toda la cobertura JS si Node no está instalado. Corrección: hacer fallar la prueba o ejecutar esos tests como requisito obligatorio del CI, sin `markTestSkipped()`.

4. `public/js/onboarding.js:244-245`: se exponen en `window.Onboarding` tres helpers internos únicamente para facilitar tests, ampliando la API pública fuera del plan. Corrección: mantenerlos privados y probar el comportamiento mediante `autoStart`, `replay` o `preview`.

VEREDICTO: CAMBIOS
1. `tests/Feature/OnboardingPreAccionTest.php:154-160`: el test del formulario solo inspecciona texto fuente; no prueba la validación real de Filament. Corrección: enviar valores permitidos/prohibidos mediante el formulario o Livewire y afirmar errores y persistencia.

2. `tests/Feature/OnboardingPreAccionTest.php:94`: `query()->update()` evita el evento `saving`, por lo que no prueba la edición mediante el modelo. Corrección: hidratar el modelo, modificarlo y ejecutar `save()`; probar también el rechazo al cambiar una preacción inválida.

3. `tests/Feature/OnboardingJsPreAccionTest.php:18-20`: la suite PHP queda verde omitiendo toda la cobertura JS si Node no está instalado. Corrección: hacer fallar la prueba o ejecutar esos tests como requisito obligatorio del CI, sin `markTestSkipped()`.

4. `public/js/onboarding.js:244-245`: se exponen en `window.Onboarding` tres helpers internos únicamente para facilitar tests, ampliando la API pública fuera del plan. Corrección: mantenerlos privados y probar el comportamiento mediante `autoStart`, `replay` o `preview`.

VEREDICTO: CAMBIOS
