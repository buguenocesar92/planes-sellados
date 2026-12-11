La crítica parte de que las seis tareas del plan ya están commiteadas en esta rama: entre `32d7385` y `42dddbc` hay un commit por tarea (`1fb33e2` es la tarea 1, `42dddbc` la tarea 6). El plan sigue escrito como si nada estuviera hecho.

1. **El plan no coincide con la rama.** Lo confirma `.git/worktrees/hefesto-laravel-ui-linea-original/logs/HEAD:6-11`, y en el worktree ya existen `tests/TokensDeTemaTest.php`, `tests/TemaForjaTest.php` y `tests/LineaOriginalNavegadorTest.php`. Si el plan se vuelve a sellar y se ejecuta, falla de entrada:
   - La tarea 1 pide generar `tokens-por-tema-0.2.1.json` «con las hojas sin tocar» (`plan.md:592-595`). Ya no se puede: las hojas cambiaron, y la tarea 3 borró el generador y `TokensPorTemaTest`.
   - Todos los pasos `--rojo` darán verde, así que `verificar.sh` los rechazará.
   - La base no es la misma en todo el plan: `a8b973f` en `:5` y `:51`, y `32d7385` en `:2267`.
   - **Corrección:** agregar al principio una sección «Estado» con el commit de cada tarea (1→`1fb33e2`, 2→`19c1410`, 3→`24eeaaa`, 4→`09d805d`, 5→`ff1d582`, 6→`42dddbc`). Declarar que el constructor no reejecuta tareas cerradas, que el trabajo pendiente es solo la verificación final y el PR, y fijar `32d7385` como base única.

2. **El plan dice dos cosas distintas sobre `BancosDeNavegadorEnCiTest`.**
   - `:2156-2160` dice que no entra en el verde y que falla por #18. `:2153` sí lo incluye en el verde de la tarea 6, y la nota 1 (`:2272`) lo da por resuelto.
   - `:1907-1909` y la fila `:348` siguen diciendo que `foco-del-panel.py` no cumple los requisitos de #22.
   - **Corrección:** borrar `:2156-2160`, quitar de `:1907-1909` el «sin copiar… no cumplen #22», y dejar la fila `:348` como «cumple #22 desde `7c4267d`».

3. **La prueba de `findShade` pasa con casi cualquier color primario** (`:1602-1607`). La firma real es `findShade(array $palette, string $surface, float $minRatio = 4.5, ?int $maxShade, ?int $minShade, bool $shouldStartFromDarkest = false)` (`vendor/filament/support/src/Colors/Color.php:580-587`).
   - Sobre `#101110`, empezando por el tono más claro, el tono 50 casi blanco siempre llega a 4,5:1.
   - Sobre `#ffffff`, al recorrer hasta 950 casi siempre aparece un tono que pasa.
   - Así no se mide el botón que Filament dibuja de verdad.
   - **Corrección:** buscar en `vendor/filament` qué tono usa el relleno del botón primario y qué texto pone encima. Luego exigir `Color::calculateContrastRatio(relleno, texto) >= 4.5` en claro y en oscuro, o acotar `findShade` con `minShade`/`maxShade` a ese rango.

4. **El candado «ninguna prueba recorta un bloque de tema por comentario» se puede saltar** (`:525-561`). Solo detecta el ancla si aparece literal entre comillas en la misma línea que `bloqueTrasAncla(`. Una constante, una variable o una llamada repartida en varias líneas pasan sin aviso. Y el diagnóstico (`:121`) cita anclas en `ContrasteTokensTest.php:18,33,57,101`, separadas de su uso.
   - **Corrección:** prohibir `bloqueTrasAncla(` en cualquier `*Test.php` que lea `hefesto-ui*.css`, salvo una lista blanca explícita de archivo y motivo. O buscar las anclas como texto en el archivo entero, no solo en la línea de la llamada.

5. **Quedan comentarios con cifras viejas y el encabezado de tabla tiene dos criterios.**
   - Comentarios: la fila `:308` dice que `hefesto-ui-filament.css:427-482` «se revisa, no se reescribe», pero la tarea 3 (`:969`) exige reescribir los comentarios de medición. Hoy esa zona sigue diciendo `#161e2a`, «6,11:1», «15:1» y «12:1» (`hefesto-ui-filament.css:441,447,460,480`), que ya no son verdad con la paleta nueva.
   - Encabezado de tabla: la tarea 5 (`:1731`) pide `var(--hf-muted)`, pero `.dark .fi-ta-header-cell` sigue en `var(--hf-accent-strong)` (`:455`). El plan no dice si el oscuro conserva esa diferencia.
   - **Corrección:** agregar a la tarea 5 la actualización de esos comentarios con las cifras de la tabla del plan. Y decidir una de dos: el encabezado oscuro también pasa a `--hf-muted` con `--hf-label-*`, o la diferencia se deja escrita y medida.

6. **La explicación del rojo de la tarea 3 no se entiende** (`:1399-1400`, «peligro y acento a <30° no aplica aún pero…»). No se puede verificar.
   - **Corrección:** si se conserva, enumerar qué casos concretos deben fallar en rojo (por ejemplo, `TokensEnCapasTest` con «55 primitivos», `TokensEsperadosTest` con «bg ≠ #101110»). Si se aplica la objeción 1, eliminarla.

7. **Firefox no se prueba antes de llegar a `develop`.** El nombre del caso de la tarea 6 promete «Chromium y Firefox», y la aceptación final (`:2196-2201`) habla de cascada «con cualquier preferencia». Pero hacia `develop` solo corre Chromium (`:1919`, `:2193-2194`).
   - **Corrección:** en los criterios de aceptación, decir que la parte de Firefox queda pendiente para el PR hacia `main` o para una corrida manual con `workflow_dispatch`, y que no se da por verificada en este PR.

Seguridad: no encontré problemas nuevos. Los armazones convierten `theme` a solo tres valores posibles y descartan cualquier otro, y la prueba con `"><script>` lo cubre. El cambio no agrega scripts en línea ni endpoints. Con el workflow solo agrega la línea en `paths:` (`bancos-navegador.yml:41`, ya presente), y `/build/` está ignorado por git (`.gitignore:19`).

CRITICA: OBJECIONES
