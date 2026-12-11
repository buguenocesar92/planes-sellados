<!-- crítica: claude (claude-fable-5-2), 2026-11-30T09:34:52-03:00 -->
**Veredicto: el arreglo de código y los tests de aceptación resisten el contraste con el repo; el plan tiene objeciones de ejecución (una lo rompe seguro en la Tarea 2) y huecos de verificación.**

No pude ejecutar nada (sin shell): los sha256, el rojo/verde y el estado de git quedan NO VERIFICADOS por mí.

Lo que sí contrasté y calza:
- Bloques a reemplazar: `SolicitudResource.php:352-360` y `:1152-1155` son literales; `PanelArcopTest.php:143` también.
- Shared: `EtiquetaDeTitular.php:43` y `:53` arman el texto con el documento entero.
- Conteo: 21 tests nuevos (14 del dataset + 7) + 28 de `PanelArcopTest` + 3 del candado = 52.
- Plugin: `PanelArcopPlugin` tiene `ID = 'panel-arcop'` (`:42`) y `titulares()` (`:103`).
- Fixture: `vecinos.padron` es nullable y sin unique (`tests/Fixtures/migrations/0001_01_01_000100_create_vecinos_table.php:13`).
- Anclas del CHANGELOG: cada una aparece una sola vez (`CHANGELOG.md:15`, `:17`, `:39`).
- `.superpowers/` está excluido en el `.git/info/exclude` del repo común, así que los chequeos de árbol limpio no lo ven.
- PHPUnit 12.5.33 define `--exclude-filter`, `--fail-on-skipped` y `--display-skipped` (`vendor/phpunit/phpunit/src/TextUI/Help.php:187,224,266`).

## Objeciones

1. **`$D` dentro de comillas simples rompe la Tarea 2 (bloqueante).** `verificar.sh:83` corre el comando con `bash -c "$comando"` en un proceso hijo, y `D` no se exporta. Las dos primeras verificaciones de la Tarea 2 (plan 334-335) expanden `$D` vacío y buscan `/aceptacion/changelog-seguridad.md`: fallan siempre.
   - Corrección: escribir la ruta literal `.superpowers/minimax/arcop-enmascara-documento/aceptacion/changelog-seguridad.md` en ambos comandos, como ya hace la verificación final.

2. **`S`, `D` y `SESION` solo se definen en el Paso 0.** Si el constructor corre cada bloque en un shell nuevo, `cp $D/...` y `bash $S/verificar.sh` de los pasos 1-3, la Tarea 2 y la verificación final quedan con rutas vacías.
   - Corrección: repetir `S=...; D=...` al inicio de cada bloque, o usar rutas literales en todo el plan.

3. **El Paso 0 toma el marcador antes de decidir si puede.** `sesion estado .` y `sesion tomar .` van seguidos en el mismo bloque (plan 165-166); la regla de abortar ante un marcador ajeno viene después, en prosa. Un implementador literal pisa el marcador del otro carril.
   - Corrección: separar en dos bloques (`estado` → decidir → `tomar`).
   - Corrección: agregar `sesion soltar .` a toda salida por `bloqueo.md`; hoy solo se suelta al final del camino feliz.

4. **El rojo no está verificado por máquina.** `--rojo` da por bueno cualquier fallo, también un error de arranque. El «19 failed, 2 passed» solo está en prosa.
   - Corrección: agregar tras el rojo `bash $S/verificar.sh arcop-enmascara-documento 1 '~/bin/carga-segura arcop-mascara-rojo2 -- vendor/bin/pest tests/DocumentoDelTitularEnmascaradoTest.php --fail-on-skipped 2>&1 | grep -E "Tests:.*19 failed, 2 passed"'`.

5. **La cabecera del CHANGELOG es ambigua y su chequeo pasa aunque esté mal.** El reemplazo 2 (plan 322-324) pide «mismo ajuste de línea a ~115 columnas» sin dar el párrafo final. El `python3` de la línea 335 solo comprueba que las frases viejas no estén: borrar la frase sin escribir la nueva pasa.
   - Corrección: dar el párrafo resultante literal, con sus saltos, en un archivo `aceptacion/changelog-cabecera.md` con sha256.
   - Corrección: agregar al chequeo `assert cabecera in b` y que «Enmascara el documento del titular en el panel ARCOP» aparezca una sola vez.

6. **La suite completa no tiene criterio verificable y puede caer por `node_modules`.** «0 failed, ningún skipped, passed ≥ 1606+21» solo está en prosa. Además, la memoria del proyecto dice que los worktrees no traen `node_modules` y los bancos de navegador fallan; no lo encontré en este worktree (NO VERIFICADO si hay un enlace).
   - Corrección: precondición en el Paso 0, `test -e node_modules/.bin/playwright` (o el binario que usen los bancos), con `bloqueo.md` si falta.
   - Corrección: tras la suite, `grep -E "Tests:.* [0-9]+ passed" $D/suite.log && ! grep -E "failed|skipped" ...` con el umbral numérico explícito.
   - Corrección: definir un tope de espera (por ejemplo 40 min) antes de escribir `bloqueo.md`.

7. **El verde solo se demostró sobre tres archivos.** La suite entera con el cambio no se corrió antes de sellar. En los archivos que alcancé a revisar, la única aserción que depende de la etiqueta es `PanelArcopTest.php:143`; la de `:156` usa el `BuscadorDeVecinos` del fixture (`tests/Fixtures/BuscadorDeVecinos.php:32`), que no pasa por el recurso. El resto de `tests/` y `demo/` queda NO VERIFICADO.
   - Corrección: agregar al Paso 2 `! grep -rnE "etiquetaTitular|etiquetaDeTitular|EtiquetaDeTitular" tests demo workbench --include="*.php" | grep -v -e DocumentoDelTitularEnmascaradoTest -e "PanelArcopTest.php:143"`, y `bloqueo.md` si aparece otro consumidor.

8. **La tabla de vías omite el modal «Rectificar».** `modalDeRectificacion()` precarga `valores.{campo}` con el valor actual de cada campo de `camposRectificables()` (`SolicitudResource.php:998-1000`, `valorActual()` en `:1052-1065`). Si un adoptante declara rectificable su columna de documento, sale completo en el HTML del modal. Está detrás de `canResolver()` y de una solicitud de rectificación, y es necesario para rectificar.
   - Corrección: agregarlo como vía 12 con esa justificación y dejarlo en «Fuera de alcance»; el plan dice «todas las vías» y esta falta.
   - La afirmación de que ningún mensaje de excepción de shared interpola el documento (vías 8 y 9) queda NO VERIFICADA por mí.

9. **Cambio de comportamiento de API pública sin aviso al adoptante.** `etiquetaDeTitular()` y `etiquetaTitular()` son `public static` y su docblock prometía el documento «TAL COMO». Un adoptante que las use en su buscador o las aserte en sus tests cambia al subir a 0.23.2.
   - Corrección: agregar a «Qué hacer al subir» del bloque (vía `changelog-seguridad.md`, con sha nuevo) una línea que lo diga y que ofrezca `DocumentoEnmascarado::de()` para enmascarar el buscador propio.

10. **El pre-commit puede reescribir archivos sin que el commit falle.** El plan (298-301) supone que si Pint cambia algo el commit falla. Según el subagente que leyó `.githooks/pre-commit`, el hook corre Pint sobre lo staged y lo vuelve a agregar (NO VERIFICADO por mí).
    - Corrección: tras el commit, comprobar el sha de lo commiteado: `git show HEAD:<ruta> | sha256sum` para los tres archivos copiados.

11. **Riesgo residual no declarado.** `•••678-5` deja ver tres dígitos y el verificador, lo que reduce el espacio a adivinar si `VerificadorIdentidad` no limita intentos; eso lo implementa el adoptante.
    - Corrección: anotarlo en «Fuera de alcance» junto a la nota de documentos cortos, como requisito de throttle o bitácora de intentos fallidos en el alta.

12. **Menores, sin bloquear.**
    - El comentario de la línea 190 del test de aceptación dice «escapa el `•` como `•`»; debería decir `\u2022`. Corregirlo exige recalcular el sha.
    - El test rotula la búsqueda global «Vía 3» y el plan «Vía 4».
    - El diagnóstico dice que `composer.json` «exige» shared `^1.27`: es `require-dev` (`composer.json:13`). El código nuevo no agrega API de shared, así que no cambia el requisito real.

CRITICA: OBJECIONES
