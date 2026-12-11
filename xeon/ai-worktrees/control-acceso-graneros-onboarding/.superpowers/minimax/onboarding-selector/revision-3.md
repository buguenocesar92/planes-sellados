Revisé las diez rutas del diff contra el plan sellado. Todas entran en el alcance de la Tarea 1 o de la Tarea 2, y no hay cambios fuera de alcance.

- **Corrección:**
  - El modelo define `PATRON_PRE_ACCION`, anclado con `\A…\z`. También define `preAccionPermitida()` y una barrera en `saving` que solo actúa cuando el campo cambia.
  - El controlador filtra con `OnboardingStep::preAccionPermitida()` (`app/Http/Controllers/OnboardingController.php:89`). El `use` ya estaba en la línea 6.
  - El formulario usa `->regex(OnboardingStep::PATRON_PRE_ACCION)`, con el mensaje, el placeholder y el texto de ayuda que pide el plan.
  - La migración es autocontenida, idempotente y no restaura nada en `down()`. No pude compararla con la del scaffold porque ese worktree queda fuera de lo que tengo permitido leer; su comportamiento lo prueba el test de migración.
  - En el JS, `prepareStep` y `usableSteps` consultan el DOM solo con el valor ya validado. `window.Onboarding` mantiene sus claves y suma las tres nuevas.
- **Tests:** las cuatro copias son literales; el `diff -q` del cierre salió con código 0. Las pruebas cubren los cuatro bordes, las filas antiguas insertadas directamente en la base, el salto de línea final y el lector del formulario, que distingue la llamada real de un texto o un comentario.
  - El rojo de la Tarea 2 da 7 fallos y 1 acierto, como dice el diagnóstico. El verde da `# pass 8` y `# fail 0`, con el comando idéntico.
  - El rojo de la Tarea 1 se registró antes del cambio, con salida 1.
- **Verificación:** `php -l` y los dos escáneres salen con código 0. `red-team-fuzzer` no encontró nada; `universal-pattern-detector` marcó solo dos métodos largos, de severidad baja.
  - La comprobación de árbol limpio falló una vez y después pasó.
  - Según `verificacion.txt`, en el PR #192 pasaron Pint + Pest, Playwright, Trivy y gitleaks, y `headRefOid` coincide con `HEAD` (`4c2208f`).
- **Seguridad:** no hay riesgo de inyección, IDOR ni SSRF, y no aparecen secretos. La forma restringida no permite listas con coma, descendientes ni atributos arbitrarios. La barrera del controlador sigue en su sitio.
- **Datos existentes:** `OnboardingToursSeeder` no asigna `pre_action_selector` y el repo no tiene factory de pasos, así que el seeder no choca con la barrera nueva. El barrido de las vistas y de `e2e/` quedó a medias: el subagente no tenía grep. Igual, Pest y Playwright pasaron.
- **Revisión anterior:** aprobó sin observaciones pendientes, así que no hay ítems [REPETIDO].

VEREDICTO: APROBADO
