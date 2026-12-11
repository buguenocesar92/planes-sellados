# discapacidad-graneros — disc-onboarding-test-semilla (4-dic-2026)

Rama `bugfix/claude-onboarding-selector-20261201` (PR #148): commit `d782d35` (push `4d9f78a..d782d35`). Sin release ni despliegue.

- Alcance: un solo archivo, `tests/Feature/OnboardingPreAccionTest.php`. El CI de la PR #148 caía solo en `Tests\Feature\OnboardingPreAccionTest` por dos defectos del test, no del producto.
- Semilla: `tests/TestCase.php` activa `$seed = true`, y el seeder crea los tours reales (24 pasos). El test suponía la tabla vacía. Ahora los conteos y lecturas van por `tour_id` del tour que crea el test; el conteo global queda solo como «no cambió» (`$antes`).
- Rol: el test usaba `super_admin`, que no es el rol que el controlador autoriza para previsualizar un tour por `tour_id`. Ahora usa `Roles::ADMINISTRADOR` (`administrador`), con `Role::findOrCreate` como en `MfaAjustesAccesoTest`.
- Migración: las dos consultas de la aserción se acotan al tour del test; el bucle final sigue siendo global a propósito (comprueba que no quede ninguna pre-acción fuera de la lista blanca en toda la tabla).

Proceso: plan sellado sin objeciones (`critica-plan.md`); construyó MiniMax en un solo commit; la ronda 1 de revisión la frenaron las compuertas mecánicas por los escáneres sin registrar en el protocolo de verificación, y la ronda 2 la aprobó Codex (APROBADO). CI: ci-github.sh 7/7 verdes en `d782d35`, incluido «Run Tests & Linters», el job que fallaba.

Verificado en CI: el job «Run Tests & Linters» pasa; los casos de `OnboardingPreAccionTest` corren contra la base sembrada. Escáneres estáticos sin hallazgos altos ni medios (los 2 avisos BAJO del detector universal son de `OnboardingController.php` y `public/js/onboarding.js`, archivos que esta tarea no toca).

No probado en local: la suite Pest no corre en este host (sin base de test); la evidencia de comportamiento es el CI.

Pendiente: ninguno de esta tarea. El resto de la PR #148 sigue abierto a criterio de César.
