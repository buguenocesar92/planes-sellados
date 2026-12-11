Ronda 2 sin cambios que pedir. La ronda 1 no dejó ítems pendientes (Codex aprobó sin observaciones), así que no hay ningún [REPETIDO]. Revisé el diff completo desde `9c2d14e` contra el plan sellado.

**Contra el plan:**
- **Tarea 1:**
  - **Modelo** (`app/Models/OnboardingStep.php:52-94`): tiene la constante `PATRON_PRE_ACCION` anclada con `\A…\z` y el método `preAccionPermitida`. Al guardar rechaza el valor solo si `pre_action_selector` cambió, no es `null` y no calza con el patrón, con el mensaje exacto del plan. El docblock dice qué no cubre.
  - **Controlador** (`app/Http/Controllers/OnboardingController.php:90`): filtra el valor y tiene el `use`. La forma de la respuesta no cambia.
  - **Formulario** (`StepsRelationManager.php:46-51`): `regex`, `validationMessages`, placeholder y texto de ayuda como pide el plan.
  - **Migración:** es autocontenida e idempotente, convierte `[data-tour="x"]` en `[data-tour-accion="x"]` y anula todo lo demás.
  - **CHANGELOG:** la entrada está en «Sin publicar» y marcada como cambio incompatible.
- **Tarea 2:**
  - **JS** (`public/js/onboarding.js:107-135`): la expresión regular no lleva bandera `m`, y `prepareStep` y `usableSteps` solo consultan el DOM con un valor ya permitido. `window.Onboarding` conserva sus claves y suma las tres nuevas.
  - **Vista:** el script pasa a `?v=2`.
- **Alcance:** el diff toca exactamente los 11 archivos que el plan autoriza. No hay cambios en `element_selector`, en `reset` ni en otros archivos.
- **Seeder:** `database/seeders/OnboardingToursSeeder.php` no usa `pre_action_selector`, así que la nueva regla del modelo no lo rompe.

**Tests:**
- La comprobación final con `diff -q` confirma que los cuatro tests son copia literal de los de aceptación.
- Prueban el comportamiento real: 12 valores prohibidos (incluido el salto de línea final) contra el modelo, el API con filas heredadas insertadas por debajo del modelo y la migración ejecutada dos veces. Los de JS cargan `onboarding.js` en un navegador falso y verifican que ni se pulse ni se consulte el DOM.
- El primer test JS reproduce el tour automático de punta a punta: en rojo pulsó `"button.fi-btn-danger"`.

**Evidencia (`verificacion.txt`):**
- Tarea 2: rojo con 7 fallos y verde con `# pass 8`, `# fail 0`, usando el mismo comando, como pide el plan.
- Tarea 1: el primer verde (línea 3) quedó sin el envoltorio `bash -c`, pero hay un verde con el comando idéntico al rojo en la línea 325.
- `php -l` en verde. Los dos escáneres dan 0 ALTO y 0 MEDIO; solo marcan dos «método extenso» de severidad baja, en código que ya existía.
- El árbol de trabajo está limpio.
- En el PR #185 los cuatro checks pasan (Pint+Pest, Playwright E2E, gitleaks, Trivy) y `headRefOid` coincide con HEAD (`3765e3e`).

**Seguridad:** el vector M-1 queda cerrado en el servidor por el filtro del API, que también limpia las filas que ya estaban en la base. No encontré inyección, IDOR, SSRF ni secretos en el código.

**Riesgo menor, no bloquea:** si un paso heredado conserva un selector inválido porque la migración no corrió, el formulario no deja guardarlo hasta corregir la pre-acción. Es el comportamiento seguro, y la migración lo evita.

VEREDICTO: APROBADO
