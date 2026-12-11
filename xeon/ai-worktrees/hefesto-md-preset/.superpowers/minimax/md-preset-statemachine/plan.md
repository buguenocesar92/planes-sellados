# Plan md-preset-statemachine — schemas/statemachine es de otro componente: viaja en el árbol base y el preset no lo copia

Worktree `~/ai-worktrees/hefesto-md-preset` · rama `feature/md-preset` · base `e46e8bd` (merge de develop ya hecho).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

- `develop` (#144) trajo `schemas/statemachine/` (JSON Schema y fixtures de la máquina de estados; se prueba con
  `npm --prefix schemas/typespec run test:statemachine`, `contratos-node.yml`). Es del componente StateMachine, como
  `schemas/typespec` (hefesto-bom) y `schemas/openapi`: viaja en el árbol base.
- `Exclusiones::delArbolBase()` (`generador/Operaciones/Exclusiones.php:116-124`) ya lo deja viajar (lista explícita:
  core, modulos, test, package*.json). Pero:
  1. `presets/motor-declarativo/Preset.php:41-46` copia `schemas/` excluyendo solo `node_modules`, `tsp-output`,
     `/typespec` y `/openapi`: el preset lleva también `schemas/statemachine/**`, que ya viaja en el árbol base.
     Falla `tests/Generador/PresetMotorDeclarativoTest.php:227` («schemas/statemachine/fixtures/conformance.json lo lleva
     el preset y ADEMÁS viaja en el árbol base»).
  2. `tests/Generador/ElMotorDeclarativoNoViajaEnElArbolBaseTest.php:69-82` clasifica como «otro componente» solo
     `typespec/` y `openapi/`: falla con «schemas/statemachine/fixtures/invalid-machines.json: es del motor declarativo y
     no puede viajar en el árbol base».
- Ambos tests ya están en rojo en `e46e8bd` (comprobado por el arquitecto): son el rojo de esta tarea.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es sumar un directorio a dos listas existentes.

## Tarea 1 — statemachine fuera del preset y clasificado como otro componente

- `presets/motor-declarativo/Preset.php`: agregar `['excluir', '/statemachine']` a las exclusiones de la copia de
  `schemas/` y actualizar el comentario de `:41-42` para nombrar `statemachine` junto a typespec y openapi.
- `tests/Generador/ElMotorDeclarativoNoViajaEnElArbolBaseTest.php`: `$deOtroComponente` incluye
  `str_starts_with($relativa, 'statemachine/')`; el docblock de `:16` y el título del test nombran statemachine.
- `tests/Generador/PresetMotorDeclarativoTest.php:189`: en la lista `'afuera'` agregar
  `'statemachine/machine.schema.json'` (o el nombre real de un archivo que exista en `schemas/statemachine/`).
- `generador/Operaciones/Exclusiones.php:116-119`: el comentario nombra también `schemas/statemachine` como componente
  que sigue viajando. Sin cambiar las reglas.

Verificación:
- `bash $S/verificar.sh md-preset-statemachine 1 --rojo 'php -d memory_limit=2G vendor/bin/pest tests/Generador/PresetMotorDeclarativoTest.php tests/Generador/ElMotorDeclarativoNoViajaEnElArbolBaseTest.php'` (antes de editar)
- `bash $S/verificar.sh md-preset-statemachine 1 'php -d memory_limit=2G vendor/bin/pest tests/Generador'`

## Tarea final

- `bash $S/verificar.sh md-preset-statemachine final 'php -d memory_limit=2G vendor/bin/pest tests/Generador && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && git merge-tree --write-tree origin/develop HEAD >/dev/null'`
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` registrados con `verificar.sh … final`.
- Commit local en español, sin atribución a IA. Sin push.

## Fuera de alcance

- `schemas/statemachine/**` en sí, `Exclusiones` (reglas), otros presets, `vendor/`.

PLAN_LISTO
