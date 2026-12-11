# Bloqueo: commit local de la tarea 1 rechazado por el hook pre-commit

## Qué pasó

Tarea 1 implementada (modelo, controlador, formulario, migración, CHANGELOG, test PHP copiado) y verde en las verificaciones locales
del plan (`verificacion.txt`, tarea 1: rojo exit=1 con `--rojo`, verde del grep y del `php -l` con exit=0).

El `git commit --only` de la tarea 1 lo rechazó el hook `.githooks/pre-commit`, que corre PHPStan con Docker. Sin Docker
(regla de César del plan) y sin `REDIS_PASSWORD` en `.env` (no lo leo), el hook no puede pasar aquí.
No se usó `--no-verify`. Los archivos de la tarea 1 quedaron en el índice (`git add` de los dos nuevos), sin commit.

## Salida literal del commit fallido

```
ok 2 files changed, 253 insertions(+)
3:15AM INF 0 commits scanned.
3:15AM INF scanned ~14361 bytes (14.36 KB) in 311ms
3:15AM INF no leaks found
pre-commit: no encuentro ./vendor/bin/pint (¿corriste composer install?); omito el formateo.
pre-commit: PHPStan sobre 3 archivo(s)…
error while interpolating services.app.environment.[]: required variable REDIS_PASSWORD is missing a value: falta REDIS_PASSWORD en .env — ver .env.example
error while interpolating services.worker.environment.[]: required variable REDIS_PASSWORD is missing a value: falta REDIS_PASSWORD en .env — ver .env.example

❌ pre-commit: PHPStan encontró errores en los archivos staged. Se canceló.
   Arréglalos antes de commitear. Si es deuda heredada del archivo y no
   de tu cambio: git commit --no-verify, y déjalo anotado.
```

## Qué falta para cerrarlo

- Commit local de la tarea 1 (`app/Models/OnboardingStep.php`, `app/Http/Controllers/OnboardingController.php`,
  `StepsRelationManager.php`, migración, `tests/Feature/OnboardingPreAccionTest.php`, `CHANGELOG.md`) cuando el hook pueda
  correr (Docker/PHPStan en el entorno que lo permita, o el arquitecto con el `.env` del CI).
- Hasta que se resuelva, la tarea 2 y la final que dependan de commits quedan pendientes de registrar.
