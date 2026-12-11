La Tarea 7 cumple el plan y no hay ítems de cambios. Es la única tarea en este rango, desde 2067197.

- **Diff:** el único cambio son 5 líneas de comentario en la cabecera de `copilot-worker:13-17`, dentro de las 4-6 que pide el plan. No hay cambios de código, de comportamiento ni fuera de alcance.
- **Contenido del bloque «Límite conocido»:** trae los cinco puntos que pide el plan:
  - el prompt va en el argv de `gh copilot` y de `copilot`, visible en `ps` y en `/proc/<pid>/cmdline` para cualquier uid local;
  - la CLI ignora stdin cuando hay `-p`, y `--attachment` no acepta texto (sonda 2026-10-29, copilot 1.0.104);
  - la mitigación de sistema es montar `/proc` con `hidepid=invisible`, que requiere root y queda fuera del script;
  - por eso `copilot-review` minimiza y enmascara antes de llamar.
- **Commit:** f23153f tiene el mensaje exacto del plan y toca solo `copilot-worker`. No hay atribución a IA.
- **Verificación:** la sección «TAREA 7» de `verificacion.txt` registra `bash -n copilot-worker: ok`, 77 de 77 tests `ok` (sin `not ok`) y `bats exit=0`. Es coherente con el diff: un cambio que solo añade comentarios no puede alterar el resultado de los tests de la Tarea 6, que también eran 77 en verde.
- **Seguridad:** el diff no trae secretos, inyección ni rutas nuevas.

VEREDICTO: APROBADO
