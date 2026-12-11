1. `config/onboarding.php:36-38` contradice la implementación: aún dice que `permiso_administrar` autoriza resetear progreso ajeno, pero ahora eso exige `OnboardingProgressPolicy::deleteAny`/`update_onboarding_tour`. Reemplazar esa descripción para indicar que solo habilita la previsualización.

2. `src/Http/Controllers/OnboardingController.php:148-151,188-200` documenta incorrectamente que administrar tours permite resetear usuarios ajenos. Actualizar ambos bloques para indicar que esa operación requiere `deleteAny`; sin ese permiso, `user_id` se ignora y se resetea el propio.

3. `README.md:24` dice que se publican dos tags, pero el provider expone tres. Cambiarlo por: `Publica tres tags: onboarding-config, onboarding-migrations y onboarding-js.`

4. `tests/js/pre-accion.test.mjs:40-53` no prueba realmente el caso requerido de `<button>` sin `type` ni distingue un enlace de un botón: ambos son objetos con `type: undefined`. Agregar elementos falsos con tipo/tag explícito y casos separados para botón sin `type` e `<input type="submit">`, verificando que ninguno recibe clic.

VEREDICTO: CAMBIOS
1. `config/onboarding.php:36-38` contradice la implementación: aún dice que `permiso_administrar` autoriza resetear progreso ajeno, pero ahora eso exige `OnboardingProgressPolicy::deleteAny`/`update_onboarding_tour`. Reemplazar esa descripción para indicar que solo habilita la previsualización.

2. `src/Http/Controllers/OnboardingController.php:148-151,188-200` documenta incorrectamente que administrar tours permite resetear usuarios ajenos. Actualizar ambos bloques para indicar que esa operación requiere `deleteAny`; sin ese permiso, `user_id` se ignora y se resetea el propio.

3. `README.md:24` dice que se publican dos tags, pero el provider expone tres. Cambiarlo por: `Publica tres tags: onboarding-config, onboarding-migrations y onboarding-js.`

4. `tests/js/pre-accion.test.mjs:40-53` no prueba realmente el caso requerido de `<button>` sin `type` ni distingue un enlace de un botón: ambos son objetos con `type: undefined`. Agregar elementos falsos con tipo/tag explícito y casos separados para botón sin `type` e `<input type="submit">`, verificando que ninguno recibe clic.

VEREDICTO: CAMBIOS
