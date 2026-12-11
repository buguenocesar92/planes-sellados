# Relevo del constructor, ronda 2 (1-dic)

MiniMax no está disponible (429, código 2056: tope del plan). Sigues con sonnet.

El plan se corrigió y se volvió a sellar (base e0b9ec04) con tu bloqueo. Ahora:
- Agrega a `phpunit.xml`, dentro del testsuite `Generador`, la línea `<exclude>tests/Generador/fixtures</exclude>`.
- La suite completa se verifica con `pest --testsuite=Generador`, no con `pest tests/Generador`.

En el árbol de trabajo está lo de la ronda anterior: el `git mv` de los 25 archivos y los 3 tests editados, sin
commitear, más el test nuevo. Conserva todo eso y completa la Tarea 1 según el plan sellado:
1. Agrega el `<exclude>`.
2. Corre todas las verificaciones del plan con `verificar.sh`, incluidas las que quedaron pendientes: `git grep`,
   `red-team-fuzzer` y `universal-pattern-detector`.
3. Haz un solo commit con `git commit --only -- <rutas>`.

Si `pest` vuelve a crear `data-py/.venv`, déjalo: el arquitecto lo aparta antes de revisar. Valen todas las
prohibiciones del plan.
