Revisión completada contra el plan sellado (`md-preset-statemachine`):

- **Cumplimiento del plan y corrección**:
  - [Preset.php](file:///home/cesar/ai-worktrees/hefesto-md-preset/presets/motor-declarativo/Preset.php#L41-L48): se añadió `['excluir', '/statemachine']` a las exclusiones de `CopiarArbol` para `schemas` y se actualizó el comentario explicando que `typespec`, `openapi` y `statemachine` viajan en el árbol base.
  - [ElMotorDeclarativoNoViajaEnElArbolBaseTest.php](file:///home/cesar/ai-worktrees/hefesto-md-preset/tests/Generador/ElMotorDeclarativoNoViajaEnElArbolBaseTest.php#L13-L86): actualizado el docblock, los casos que siguen viajando, el título del test de clasificación y `$deOtroComponente` para incluir `str_starts_with($relativa, 'statemachine/')`.
  - [PresetMotorDeclarativoTest.php](file:///home/cesar/ai-worktrees/hefesto-md-preset/tests/Generador/PresetMotorDeclarativoTest.php#L188-L263): añadido `'statemachine/statemachine.schema.json'` en la lista `'afuera'` de `schemas` y `'schemas/statemachine'` en la aserción de rutas que el preset no copia.
  - [Exclusiones.php](file:///home/cesar/ai-worktrees/hefesto-md-preset/generador/Operaciones/Exclusiones.php#L115-L120): actualizado únicamente el comentario para nombrar `schemas/statemachine` sin alterar las reglas.
- **Verificaciones y alcance**:
  - `verificacion.txt` registra el fallo previo en rojo (`rojo=1`, `exit=1`) en ambos tests esperados y el paso en verde de `tests/Generador`, `phpstan`, `git merge-tree`, `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`.
  - Sin problemas de seguridad ni cambios fuera de alcance; commit en español y sin atribución a IA.

VEREDICTO: APROBADO
