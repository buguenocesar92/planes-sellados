# Bloqueo — Tarea 2, test «una isla sin panel (calify) no se ve afectada por la regla»

Estado: la Tarea 1 está en verde y commiteada (4e51b41). La Tarea 2 está implementada (tarea nueva
`Validar el login y la clave del panel del portal sobre el registro` en `roles/islas/tasks/validar.yml`, sin commitear)
y 15 de los 16 tests de `tests/registro-panel-reader.bats` pasan, incluidos los 4 del plan para las reglas 1 a 4 y el
mío para repetir la clave de `pg_n8n_writer` (hallazgo 7 de la crítica). Falla solo el test 15, el del plan:

```
-e "{\"islas_lista\": $lista}"   con   lista = solo calify
```

Causa (no es la precedencia de `-e`: el override sí pisa a `vars_contabo`; la nota del plan no aplica):
`validar.yml` corre antes otras validaciones globales que dependen de la lista completa y fallan con solo calify, antes
de llegar a la tarea nueva:

1. `Validar las islas que saltan la verificación de firma` (`validar.yml:65`): `islas_firma_saltar` de
   `group_vars/contabo/vars.yml:52-55` nombra `portal` y `control`, que ya no están en `islas_lista` → `ISLAS_FIRMA`.
2. Pasando `-e '{"islas_firma_saltar": {}}'` aparece un segundo fallo, `Validar los sitios del borde` (`validar.yml:397`):
   los dominios reservados/comodín de `vars_contabo` chocan con la lista reducida.

Arreglarlo exige cambiar el test (pisar `islas_firma_saltar` y los sitios del borde en el comando) o reformularlo, y el
plan prohíbe cambiar los tests. La Tarea 2 no se commitea hasta que el arquitecto decida.

Propuesta para el arquitecto (no aplicada): el test 15 puede conservar toda la lista real y comprobar la regla por el
lado contrario: con `pg_portal_panel_reader = pg_portal_reader` la salida falla por `portal` y `control` pero no
menciona `Isla calify:` (`[[ "$output" != *"Isla calify:"* ]]`). Alternativa: pisar también `islas_firma_saltar: {}` y
`islas_sitios_*` en el test. Cualquiera de las dos es un cambio de test que decide el arquitecto.

Pendiente tras el desbloqueo: commit de la Tarea 2 (`validar.yml` y `tests/registro-panel-reader.bats`), verificación
`final` (`red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`) y `reporte.md`.
