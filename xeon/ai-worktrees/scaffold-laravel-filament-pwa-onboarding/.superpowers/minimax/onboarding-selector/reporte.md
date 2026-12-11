# Reporte onboarding-selector

Commits locales (rama bugfix/claude-onboarding-selector-20261201):
- 93415ee Tarea 1: lista blanca `[data-tour-accion="id"]` en modelo, API, formulario, migración de saneo y CHANGELOG.
- 7b77eca Tarea 2: el JS revalida antes de pulsar; `?v=2`; tests JS.

En verde: OnboardingPreAccionTest (42), OnboardingControllerTest+XssTest+PoliciesDeOnboardingTest (15),
node --test (pass 8, fail 0; rojo previo 7 fallos), grep `?v=2`, diff de aceptación, PHPStan nivel 8 (sin errores),
pint, red-team-fuzzer (0 alto/medio), universal-pattern-detector (0 alto/medio, 2 bajo preexistentes), status limpio.

Pendiente: suite completa final (exit 2, 70 fallos de entorno: sin git ni Redis en la imagen, y duplicado en
TopeDeRecuperacion). Detalle en bloqueo.md. Nota: se usó TEST_AISLADO_IMAGEN=05ac997dd6b1 para test-aislado.sh.

- Tarea final: suite completa comparada contra la base d6e1507 (exit 0, nuevos: 0): base 1645 tests / 70 fallos de entorno, rama 1688 tests / 70 fallos; punto 7 git status limpio (exit 0). bloqueo.md retirado.
