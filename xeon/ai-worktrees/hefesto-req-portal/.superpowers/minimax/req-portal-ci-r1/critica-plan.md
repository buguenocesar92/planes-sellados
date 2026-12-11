Revisé el plan contra el código real. Lo que está bien:

- Las líneas que cita el diagnóstico coinciden con el código: `tests/Feature/ListadosSinConsultasPorFilaTest.php:36` y `tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php:13,24,35-40`.
- `something` y `seOmitePorHerramientaAusente` están donde dice el plan, en `tests/Pest.php:129` y `:141`.
- El plan excluye `PortalListadoTest.php`, así que su lista de 10 archivos son exactamente los otros 10 `*Test.php` de `Portal/`.
- Lo que el plan supone de `verificar.sh` coincide con el script (`verificar.sh:181-186`): con `--rojo`, sale 0 si el comando falla.
- La guardia por tokens no cuenta los closures de primer nivel: al `function` le sigue `(` y no un `T_STRING`. Tampoco cuenta el `use function`. Ninguno de los dos da falsos positivos.

Objeciones:

1. **No comprueba que la rama remota siga en su lugar (Tarea 1, paso 1).** El propio diagnóstico (líneas 10-11) cuenta que otra sesión ya empujó a `origin/feature/req-portal` sin avisar. Si vuelve a pasar entre el plan y la ejecución, el merge sale sobre un HEAD viejo y el push del arquitecto se rechaza o tienta a forzarlo. **Corrección:** después del `fetch`, agregar: `test "$(git -C … rev-parse HEAD)" = "$(git -C … rev-parse origin/feature/req-portal)"`. Si no son iguales, parar y reportar sin mergear.

2. **El rojo del paso 2b puede quedar en rojo para siempre.** Si `origin/develop` ya está dentro de HEAD (porque otra sesión lo integró), `verificar.sh --rojo` deja un bloque con `exit=0` y sale 1. Ese bloque deja la compuerta en rojo y no se puede retirar. **Corrección:** antes del 2b, correr `git -C … merge-base --is-ancestor origin/develop HEAD` **sin** `verificar.sh`. Si sale 0, parar y reportar «develop ya integrado», sin registrar nada.

3. **`$S` puede quedar vacío.** El plan define `S=…` como texto en una viñeta (línea 46), y todos los comandos usan `bash $S/verificar.sh`. Si el implementador corre cada comando en una shell nueva, `$S` queda vacío y el comando pasa a ser `bash /verificar.sh`. **Corrección:** escribir en cada comando la ruta literal `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`, o abrir cada comando con `S=… &&`.

4. **Los escáneres de la Tarea final (pasos 3 y 4) no prueban nada del cambio y pueden frenar el cierre por código ajeno.**
   - Recorren todo el árbol, que ahora incluye los 71 archivos de develop. Si sale un hallazgo de develop, el plan manda «parar y reportar», y el plan se frena sin que el cambio tenga culpa.
   - Además, `universal-pattern-detector` no mira `tests/` (el plan lo reconoce en la línea 235), y `tests/` es todo lo que toca el cambio.

   **Corrección:**
   - (a) Correr `red-team-fuzzer` también sobre las dos rutas de la Tarea 2. Esa es la evidencia del cambio.
   - (b) Si el hallazgo es de un archivo de develop, **anotarlo en `reporte.md` y seguir**, en vez de parar.
   - (c) Declarar que la salida de `universal-pattern-detector` no es evidencia del diff.

5. **Una cita marcada como «textual» no es textual.**
   - Las líneas 225-226 atribuyen a César esta frase: «solo Claude Opus + modelos baratos, máximos subagentes, planes de inicio a fin con pasos ultra detallados». La memoria que el plan cita (`feedback-solo-claude-opus-y-baratos-20261210.md:11`) dice otra cosa: «…solo con claude opus 5.5 y modelos más baratos para leer y escribir usa máximos sub agentes».
   - La memoria tampoco prohíbe que revise Copilot. Esa regla («Nada de MiniMax, Codex, Copilot…») sale de un brief del orquestador que no está versionado y que no se puede comprobar.
   - Con eso, el plan reemplaza la cadena de revisión del `CLAUDE.md` global.

   **Corrección:** copiar la cita exacta de la memoria. Separar lo que dijo César de lo que agregó el brief, y presentar lo del brief como regla del carril, no como dicho de César. Si no se puede citar una fuente verificable para excluir a Copilot, volver a `ARQUITECTO_CADENA=copilot,codex,claude,claude-api,minimax`.

6. **La Tarea final, paso 1, nunca se midió en SQLite.** Corre todo `tests/Generador/Modulos/Requerimientos` en SQLite: unos 45 archivos, con `MigracionesDelModuloTest`, `Filament/*` y `GitHubBridgeTest`, entre otros. El diagnóstico solo midió los de `Portal/`. Si alguno no corre en SQLite (como pasa con `REGEXP_REPLACE` en otro archivo), el plan se frena por algo que no tiene que ver con el cambio. **Corrección:** limitar el paso a `tests/Generador/Modulos/Requerimientos/Portal tests/Generador/FuncionesGlobalesDeTestsUnicasTest.php`. Otra opción es dejar en el diagnóstico una corrida verde medida del directorio completo sobre `fb7f545b`.

CRITICA: OBJECIONES
