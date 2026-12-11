# Decisiones del arquitecto para la ronda 2 (2-dic)

1. **`git grep` (CAMBIOS 1).** La comprobación se registró con `verificar.sh` en las tareas 1 y final, excluyendo
   `tests/Generador/PresetsModulosSinFixturesTest.php`. Esa exclusión es intencional: ese archivo contiene la ruta
   `presets/modulos/veterinaria` a propósito, porque es la aserción de ausencia que pide el plan. Las dos corridas
   salen con exit 1 y sin salida, es decir, sin ninguna referencia viva a la ruta vieja. Las corridas anteriores, sin
   esa exclusión, siguen en el archivo (solo se anexa): las reemplaza la última corrida de este mismo comando.
2. **Recuento de tests (CAMBIOS 2).** Tomo la alternativa que ofreció el revisor y declaro suficiente
   `git ls-files 'tests/Generador/fixtures/**Test.php'`, en verde: el `<exclude>` solo saca los 2 tests del módulo de
   muestra, que en la base estaban en `presets/` y no se recolectaban. No corro el recuento en el Xeon porque, desde el
   2-dic, la regla de César prohíbe allí las suites completas y la carga pesada. La suite completa corre en el CI de
   GitHub del PR, y esa es la evidencia final (`gh pr checks` en pass).
2b. **Recuento (posterior, 2-dic).** Al final lo registré igual con `verificar.sh` en la tarea final, con
   `--list-tests`, que lista sin ejecutar y tarda 1 s: la base `61c0f551` da 1023 y HEAD da 1026, es decir, base + 3.
2c. **25 contra 26 renombres (revisión 4, punto 1).** El «25» del plan es un error de conteo mío. La intención
   sellada es mover el módulo completo, byte a byte, y la evidencia registrada con `verificar.sh` (final) lo muestra:
   la base `e0b9ec04` tiene 26 archivos en `presets/modulos/veterinaria`, el diff tiene 26 `R100`, ninguno sin `R100`,
   y en 9ddf80e7 no queda ningún archivo en esa ruta. El alcance no cambia: es el mismo directorio, contado bien. No
   vuelvo a sellar para no reiniciar las rondas (regla de no rebatir al revisor editando el plan).
2d. **PHPStan y `tests/Generador/fixtures` (revisión 4, punto 2).** Quedó registrado con `verificar.sh` (final): los
   `paths:` de `phpstan.neon` son `app`, `tools`, `presets/inertia-react/archivos/app`, `generador` y `presets`, y
   ninguno incluye `tests/`. Por eso no hace falta `excludePaths`: PHPStan nunca analizó la nueva ubicación del fixture.
   Antes del cambio el fixture estaba en `presets/`, así que se analizaba. Esa cobertura se pierde a propósito, porque el
   fixture es código emitido de muestra, y ya la excluía `PhpstanExcluyeLoEmitidoDeModulosTest`.
3. **Evidencia de la ronda 1.** La aparté yo al volver a sellar (base e0b9ec04). Está completa en
   `verificacion-sellado-d5d02ec9.txt`. En el archivo vigente solo dejé los rojos originales y saqué un volcado de
   variables de sesión que no era evidencia.
