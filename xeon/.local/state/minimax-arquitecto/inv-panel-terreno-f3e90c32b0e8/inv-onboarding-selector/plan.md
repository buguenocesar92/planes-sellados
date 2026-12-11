# Plan: la pre-acción del tour guiado solo pulsa anclas declaradas (onboarding-selector, M-1)

Rama `bugfix/dev-68-onboarding-selector`, desde `graneros/develop`. Worktree `~/ai-worktrees/inv-onboarding-selector`.
Repo `Graneros-Municipalidad/inventario-graneros`. Orden del coordinador (Brain, 3-dic): aplicar el parche ya preparado
`~/Dev/reports/muni/onboarding-selector-parches/inventario-graneros.diff`. Es el mismo arreglo que ya se fusionó en
licencias-graneros (#185, Codex lo aprobó y Claude lo confirmó). Informe: `~/Dev/reports/muni/licencias-graneros-onboarding-selector.md`.

## Diagnóstico

- `public/js/onboarding.js` hacía `document.querySelector(step.pre_action_selector).click()` con lo que llegaba del
  API de tours (`app/Http/Controllers/OnboardingController.php`).
- El valor se guarda desde el editor de tours de Filament
  (`app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php`) sin validar.
- Quien puede editar tours, sin ser administrador, guarda como pre-acción un botón cualquiera («Eliminar», «Cerrar
  sesión»). El tour arranca solo y el navegador de otro usuario, con más privilegios, lo pulsa con su propia sesión.
  No hace falta una URL ni XSS.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**. Es una validación de formato con lista blanca aplicada en cuatro bordes; no hay variantes
  intercambiables ni acoplamiento que desarmar.

## Tarea 1

**Aplicar el parche, primero los tests (en rojo) y después el código (en verde).**

El parche toca estos archivos:
- `OnboardingStep.php`: el modelo valida en `saving`.
- `OnboardingController.php`: el API valida y filtra las filas heredadas.
- `StepsRelationManager.php`: el formulario valida.
- `onboarding.js`: el cliente revalida antes de pulsar.
- `scripts.blade.php`: el asset se carga con `?v=2`.
- Una migración idempotente que sanea lo ya guardado.

La única pre-acción admitida es `[data-tour-accion="<id>"]`, con `<id>` en `[a-z0-9-]{1,64}`.

Verificación (solo los tests puntuales, sin Docker y sin carga):

```bash
bash $S/verificar.sh inv-onboarding-selector 1 --rojo 'node --test tests/js/onboarding-pre-accion.test.mjs tests/js/onboarding-pre-accion-recorrido.test.mjs'
bash $S/verificar.sh inv-onboarding-selector 1 'node --test tests/js/onboarding-pre-accion.test.mjs tests/js/onboarding-pre-accion-recorrido.test.mjs'
bash $S/verificar.sh inv-onboarding-selector 1 'php -l app/Models/OnboardingStep.php'
```

La suite PHP (`OnboardingPreAccionTest`, `OnboardingJsPreAccionTest`, la migración), PHPStan y los E2E los corre el CI de
GitHub.

Verificación final (la corre el arquitecto): `gh pr checks <N> --watch --fail-fast -R Graneros-Municipalidad/inventario-graneros`.

## Fuera de alcance

- Marcar con `data-tour-accion` los botones que algún tour existente use como pre-acción. Si hay tours sembrados que
  dependan de un selector viejo, la migración los sanea y queda anotado para César.
- Cambio incompatible aceptado: el tour solo pulsa elementos marcados con `data-tour-accion`.

PLAN_LISTO
