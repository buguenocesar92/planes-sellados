# Reporte r2 — traductor-lector-programa-r2

- Único cambio de código: `data-py/tests/traductor/test_lector_ensamblado.py::test_operaciones_del_ir` lista `"programa"`
  al final de las claves de `receive_order` (commit `76a351e`).
- Evidencia de las Tareas 1 a 7 rehecha desde cero, en serie y en primer plano, en `verificacion.txt`.
- Rojos: el código de producción de la tarea se devolvió a su estado previo (`git checkout <commit>^ -- <rutas>`) solo
  durante el comando y se restauró con `git checkout HEAD --`; Tarea 5 sin código de producción, el archivo de prueba se
  apartó durante el rojo y se devolvió. El árbol quedó igual a HEAD.
- Verdes: pytest `tests/traductor` 602 passed, 25 skipped; ruff, mypy y bandit limpios; Pint passed;
  red-team-fuzzer 0 ALTO / 0 MEDIO; universal-pattern-detector sale 0 (sus sugerencias de patrón no se siguen).
- Pest de la Tarea 5 pasa con 2 y 9 «warnings»: son la ausencia de `.env` en el worktree (phpdotenv), no fallos.
- Orígenes: el POS está limpio; reservas trae cambios ajenos sin commitear (`.gitignore`, `middleware.js`, tests).
- Sin push ni CI (lo registra el arquitecto con `final`).
