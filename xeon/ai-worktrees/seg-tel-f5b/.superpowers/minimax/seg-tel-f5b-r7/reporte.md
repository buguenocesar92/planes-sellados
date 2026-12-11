# seg-tel-f5b-r7 — reporte del constructor

Worktree `/home/cesar/ai-worktrees/seg-tel-f5b`. Sin push. Sin atribución a IA.

## Commits (r7)

- `b99ac953` fix(sala): la marca de la bitácora de la transcripción se pone solo después de escribir la auditoría (Tarea 1; rojo registrado antes del arreglo).
- `3751a169` test(sala): el GET de transcripción exige el segundo factor verificado (Tarea 2).
- `b914893e` test(sala): la prueba de segundo factor exige la redirección a mfa.verify, no solo que no sea 200 (corrección pedida por revisión-1.md; commit nuevo, no se reescribió `3751a169`).

## Corrección de la revisión 1

- `tests/Feature/Telefonia/TranscripcionEnLaSalaTest.php`: `not->toBe(200)` → `assertRedirect(route('mfa.verify'))`. Sigue el 302 que devuelve `ExigirSegundoFactor` para peticiones JSON (`vendor/muni-graneros/laravel-muni-mfa/src/Http/Middleware/ExigirSegundoFactor.php:87-91`).

## Verificaciones (todas con verificar.sh, en `verificacion.txt`)

| Bloque | Resultado |
|---|---|
| Tarea 1 rojo (test de invariante) | exit=1 (registrado antes del arreglo) |
| Tarea 1 verde | exit=0 |
| Tarea 2 verde (tras la corrección) | exit=0, Telefonia 108 passed |
| Tarea 2 rojo (mutación `withoutMiddleware('mfa')`) | exit=1, 2 failed (de la r7 anterior) y repetida tras el cambio: 2 failed, 106 passed |
| Final Pest (Telefonia + Consola + Unit) | exit=0, 1304 passed, 1 skipped, 17 deprecated |
| Final Vitest (`resources/js/consola`) | exit=0, 1458 passed |
| Final PHPStan nivel 8 | exit=0, `[OK] No errors` |
| Final red-team-fuzzer | exit=0, 0 ALTO, 3 MEDIO |
| Final universal-pattern-detector --with-semgrep | exit=0 |

Mutación: `routes/consola/llamadas.php` se modificó solo para la corrida roja y se restauró con `git checkout --`. El árbol quedó limpio (`git status` vacío).

## Notas

- Los 3 MEDIO de red-team son `SIN_MIDDLEWARE_CSRF` sobre `withoutMiddleware('throttle:consola')` de la ruta de transcripción (`routes/consola/llamadas.php:20`, de la r6, intencional: esa ruta lleva su propio limitador `consola-transcripcion`) y sobre las líneas de texto de los planes r6/r7 que mencionan `withoutMiddleware`. No son de código nuevo de la r7. No se tocaron.
- Los hallazgos BAJO de universal-pattern-detector (57) son preexistentes del diff de la rama; no se atendieron (fuera de alcance del plan).
- `RegistroDeLecturas` con el mismo orden add-antes-del-INSERT sigue fuera de alcance, como dice el plan.
- Sin cambios fuera de `TranscripcionDeLlamadaEnSalaController.php` y `TranscripcionEnLaSalaTest.php`.
