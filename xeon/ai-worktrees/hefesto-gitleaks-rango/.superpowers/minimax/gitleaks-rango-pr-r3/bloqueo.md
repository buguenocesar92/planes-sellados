# Bloqueo r3: PHPStan falla en `tests/Feature/MfaProtegeAccionesTest.php` (verificación de la Tarea 1)

## Qué sale distinto de lo esperado

El comando de verificación de la Tarea 1 del plan incluye:

```
./vendor/bin/phpstan analyse --memory-limit=1G --no-progress tests/Feature/MfaProtegeAccionesTest.php
```

Resultado (exit 1, `[ERROR] Found 8 errors`), salida completa en `verificacion.txt` (bloque `tarea=1 rojo=0 (stan)`):

| Línea | Error |
|---|---|
| 59, 71, 83 | `Call to an undefined method Pest\PendingCalls\TestCall::actingAs()` |
| 123 | `actualizacionLivewireDesde()` return type `TestResponse` sin genéricos (`missingType.generics`) |
| 151, 176 | `Call to an undefined method ...::withHeaders()` / `::actingAs()` sobre `TestCall\|HigherOrderTapProxy` |
| 178 | `Access to an undefined property Livewire\...\Testable::$snapshot` |
| 180 | `Unable to resolve the template type TValue in call to function expect` |

## Por qué no es del cambio del PR

- Los constructos marcados (`$this->actingAs(...)`, `TestResponse` sin genéricos, `$snapshot` en `Testable`, `expect` sin tipar) ya están en la base `a62d497a` (merge-base con develop) con la misma forma.
- El diff del archivo contra develop (`git diff a62d497a HEAD -- tests/Feature/MfaProtegeAccionesTest.php`) solo añade: el comentario sobre `memo.route`, la captura `$ruta = app('router')->...->match(...)`, y la asignación `$snapshot['memo']['route'] = [...]`. Ninguna de esas líneas aparece en la lista de errores.
- Es decir: el PHPStan de este archivo ya fallaba antes de la ronda r3. No lo introduce el PR, pero sí impide que el comando de la Tarea 1 salga con 0.

## Lo que no hice

- No corregí el archivo: el plan dice «sin cambios de código ni tests fuera de la Tarea 4» y «si algo sale distinto de lo esperado, escribe bloqueo.md y para».
- No añadí `@phpstan-ignore`, baseline ni casts: la regla del proyecto las prohíbe para resolver errores.
- No corrí PHPStan sobre el archivo de develop para confirmar el mismo conteo de forma directa (la cola de `carga-segura` tardó ~20 min en darle turno a esta corrida; repetirla no cambia la conclusión, porque las líneas son idénticas a develop).

## Qué lo resuelve

Decisión de César/Claude: (a) aceptar este PHPStan como deuda previa y quitar el comando de la verificación de la Tarea 1 del plan (el criterio de aceptación de la Tarea 1 es `composer audit` + versión del lock, y eso sí pasa); o (b) mandar una tarea aparte que tipifique el archivo (genéricos en `TestResponse`, `TestCase` de Pest para `actingAs`, `Testable` con `@property`), fuera de esta ronda.

## Estado del resto del plan

- Tarea 1: `composer audit --locked` → «No security vulnerability advisories found», exit 0. `php -l` → sin errores. Versión del lock `v5.12.4` → exit 0. PHPStan → **exit 1 (este bloqueo)**.
- Tarea 2: `GitleaksEscaneaSoloDesdeHeadTest` → exit 0 (3 advertencias de phpdotenv por la ausencia de `.env` en el worktree, no fallos). `actionlint` → exit 0. `gitleaks git ... --log-opts=HEAD` → exit 0, 514 commits, sin hallazgos. Comprobación de `--log-opts=HEAD` en la línea `run:` → exactamente una vez, sin `--all`.
- Tarea 3: `GitleaksIgnoraSoloElFixtureDeObsidianTest` → exit 0 (1 advertencia de phpdotenv). Conteo de huellas en `.gitleaksignore` = 3.
- Tarea 4: commit `cc7c7b2a` («chore: retira del cambio el plan interno de filament») con el borrado de `.superpowers/minimax/filament-5-12-2-seguridad/plan.md`. `git ls-files` de los cuatro `plan.md` → vacío. Diff contra merge-base → igual a `rutas-esperadas.txt` (35 rutas). Árbol limpio.

No se hizo push, PR ni merge. La evidencia final (`gh pr checks`) la registra el carril, como dice el plan.
