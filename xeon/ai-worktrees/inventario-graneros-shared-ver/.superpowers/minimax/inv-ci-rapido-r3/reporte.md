# Reporte del constructor: inv-ci-rapido-r3

## Trabajo realizado

- Añadido un `trap` de salida abierta a `tools/ci/cambios-por-ruta.sh`, con fallback `e2e=true`, advertencia y `exit 0`.
- Añadido el mismo patrón a `tools/ci/tests-impactados.sh`, con fallback `TODO`, escritura completa de la lista y `exit 0`.
- Añadido el gancho de fallo controlado y los casos TDD para ambos comportamientos, incluyendo los candados estructurales, en `tests/Unit/FiltrosPorRutaDelCiTest.php`.
- `tools/ci/ci-listo.sh` no fue modificado.

## Commit

- `f83286b7fb1d8e59d9c02b0cb12ef03475361c87` — Protege los filtros del CI para correr todo ante fallos inesperados.

## Verificaciones

- Tarea 1 `--rojo`: falló como esperado con los nuevos tests antes de la implementación (3 fallos).
- Tarea 1 en verde: OK; 115 tests pasaron, 80 warnings, 1.064 assertions; `shellcheck` OK; Pint de prueba OK; `lint-workflows.sh` `rc=0`, 0 hallazgos nuevos.
- Prueba focalizada posterior al formateo: OK; 45 tests, 441 assertions.
- `red-team-fuzzer .`: OK, 0 hallazgos altos; 1 aviso medio en un test existente.
- `universal-pattern-detector .`: OK, 0 hallazgos.

## Hooks

No se omitió ningún hook. El pre-commit ejecutó el escaneo de secretos sin fugas y Pint sobre el PHP.

El plan y `verificacion.txt` permanecen sin modificaciones.

## Confirmación
CEREBRO (Opus, revisión manual del diff) confirmó el 4-dic: ver `confirmacion.md`. Observación sin bloqueo: en PR, los cambios en `.github/workflows/` que no son `ci.yml` saltan E2E; se acepta porque develop y main corren todo.
