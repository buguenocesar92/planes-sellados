# Anexo del arquitecto (3-dic): ronda 3

Revisión 2 de Codex (`revision-2.md`):

1. **Válido, corrígelo.** `tests/Feature/OnboardingJsPreAccionTest.php:20`: quita el `markTestSkipped()`. Si Node no
   está en el PATH, el test **falla** con un mensaje claro: «Node no está en el PATH: los tests de la pre-acción del
   tour (tests/js/onboarding-pre-accion*.test.mjs) no se pueden correr. Instálalo; en el CI lo trae ubuntu-latest y
   además corre el paso obligatorio del job Playwright E2E». Conserva el paso del CI. Sin `skip` de ningún tipo.
2. **y 3. Lectura equivocada del revisor, no cambies código.** Las 20 fallas que cita de `verificacion.txt` son de la
   corrida en rojo a propósito (`rojo=1`). La última corrida en verde (`rojo=0`) de
   `OnboardingPreAccionTest.php` + `OnboardingJsPreAccionTest.php` da `63 passed`. Vuelve a correr la verificación de
   abajo para que el verde quede como última entrada, y explícalo en `.superpowers/minimax/inv-onboarding-selector/reporte.md`
   con las líneas exactas de `verificacion.txt` (rojo y verde) de los casos `:120`, `:200` y `:226`.

Verificación (literal, en serie):

```bash
bash $S/verificar.sh inv-onboarding-selector 1 '~/bin/carga-segura inv-onb -- /home/cesar/ai-worktrees/.herramientas/inv-onboarding-pest.sh tests/Feature/OnboardingPreAccionTest.php tests/Feature/OnboardingJsPreAccionTest.php'
```

Un commit con `git commit --only -- tests/Feature/OnboardingJsPreAccionTest.php`, mensaje en español y sin atribución
a IA (`PHPSTAN_HOOK_OMITIR=1` si el pre-commit pide PHPStan). Sin push.
