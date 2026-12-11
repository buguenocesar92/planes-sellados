# Revisión ronda 4: `inv-onboarding-selector`

Revisé el diff completo desde `8b5f60c`, los 6 commits y la verificación contra el plan sellado. No encontré nada que bloquee. La revisión 3 no dejó ítems pendientes, así que no hay nada marcado como [REPETIDO].

**El plan se cumple en los seis bordes:**
- **Modelo:** `app/Models/OnboardingStep.php:133` usa un patrón anclado con `\A…\z`, así que un salto de línea final no pasa. `saving` rechaza el valor solo cuando el campo cambia y no es null, y una fila heredada se puede seguir editando en lo demás.
- **API:** `app/Http/Controllers/OnboardingController.php:93` filtra con `preAccionPermitida()`. Esa es la barrera que de verdad cierra el vector, porque también limpia las filas que ya estaban en la base.
- **Formulario:** `StepsRelationManager.php:48` valida con `->regex(OnboardingStep::PATRON_PRE_ACCION)`, la misma fuente de verdad que el modelo.
- **Cliente:** `public/js/onboarding.js:109-134` revalida antes de llamar a `querySelector` y a `click`, tanto en `prepareStep` como en `usableSteps`. El `$` de JS sin flag `m` no acepta un salto de línea final. `window.Onboarding` vuelve a exponer solo su API original.
- **Asset:** `scripts.blade.php` carga el script con `?v=2`.
- **Migración:** es idempotente y autocontenida. Convierte `[data-tour="id"]` en `[data-tour-accion="id"]` y anula el resto. Es la última migración del directorio.

**Los tests prueban comportamiento, no el fuente:**
- El formulario se prueba con Livewire real (`callTableAction` + `assertHasTableActionErrors(['pre_action_selector' => 'regex'])`).
- El modelo se edita con `save()`, así que el evento `saving` sí corre, y se comprueba que el valor anterior queda intacto.
- El API se prueba contra filas heredadas insertadas por debajo del modelo.
- La migración se corre dos veces.
- Los tests de Node cargan `onboarding.js` real en un navegador falso y verifican que no se pulsa ni se consulta el DOM con ninguno de los selectores prohibidos.

**La verificación está completa:**
- Rojo real: `exit=1`, 7 de 8 fallando, y en otra corrida en rojo de la ronda el selector `button.fi-btn-danger` aparece pulsado.
- Verde: 10 de 10 en Node y 63 de 63 en Pest.
- `php -l` sale con `exit=0`.
- Hay un rojo que demuestra que sin Node el wrapper PHP ahora falla en vez de omitirse.

Concuerda con el diff.

**Seguridad:** no hay inyección, IDOR, SSRF ni secretos nuevos. `element_selector` sigue sin validarse, pero solo sirve para resaltar con driver.js y nunca se pulsa. El tour de terreno (`resources/js/terreno/tour.ts`) no usa pre-acción, y el sembrador `OnboardingToursSeeder` tampoco siembra ninguna.

**Observaciones que no bloquean:**
1. `.github/workflows/ci.yml:301-302`: el comentario dice que `OnboardingJsPreAccionTest` «los omite donde no hay Node (el contenedor de test-aislado)». Desde `c200b03` eso ya no es así: el test falla sin Node, y además la imagen trae `nodejs` (`Dockerfile:188`). Conviene corregirlo a algo como «Redundante con OnboardingJsPreAccionTest (que falla sin Node); se corre aparte para que el fallo del cliente (M-1) se vea con su propio nombre en el job E2E».
2. El plan pedía verificar «sin Docker y sin carga», pero MiniMax corrió además Pest con `~/bin/carga-segura … inv-onboarding-pest.sh`. Ese script está fuera de mi alcance de lectura, así que no pude comprobar si usa Docker. Es verificación extra, no cambia el código. La verificación final del plan (`gh pr checks`) la corre el arquitecto y queda pendiente.

VEREDICTO: APROBADO
