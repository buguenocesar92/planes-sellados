<!-- crítica: claude (claude-fable-5-2), 2026-11-30T08:49:48-03:00 -->
**Crítica del plan `foco-barra-lateral`**

El diagnóstico y el arreglo son correctos contra el código; las objeciones son de verificación, no de diseño. Esta sesión no tiene shell, así que nada se ejecutó: todo lo de abajo sale de leer archivos.

**Verificado por lectura**

- `resources/css/muni-ui-filament.css:260-262` coincide literal con el bloque «reemplazar exactamente»; `:257`, `:258-259`, `:265-273`, `:278` y `:284-287` están donde dice el plan.
- Los tokens `--mg-sb-txt`, `--mg-sb-mut` y `--mg-lima-br` están en `:7` y `:11`, y el bloque de movimiento reducido en `:153-155` solo baja `--muni-dur`.
- No hay otro selector con `.fi-sidebar-item-btn:hover` en la hoja, así que el candado de gemelas no tropieza con una cuarta regla.
- `vendor/filament/filament/resources/css/components/sidebar.css:202-206`, `:209-215`, `:35-41` y `:264-273` dicen lo que el plan cita; `index.css:17` lo importa con `layer(components)`.
- `sidebar/item.blade.php:31-39` pone el `id` en el `<li>`, y `:57`, `:63`, `:97` dan las tres clases que usa el banco.
- `group.blade.php:52` y `:63-73`, e `icon-button.css:15`, confirman que el botón de grupo y el de plegar no tienen el patrón.
- `CHANGELOG.md:30` termina en «…con el tema).» y `:32` es `### Qué hacer al subir`.
- `cssMuniUiFilament()` existe en `tests/Pest.php:66`.
- El test nuevo es calco de `tests/FocoDelBotonDelPanelTest.php:181-239` (panel `prueba`, `Process` con arreglo).
- `tests/FocoDeLaBarraLateralTest.php:6-12` no se rompe: filtra por `outline` lima y las reglas nuevas no lo llevan.
- `.superpowers/` está en `info/exclude`, y `build/` y `.venv-a11y/` en `.gitignore`, así que las comprobaciones de `git status` del plan son coherentes.
- `phpstan.neon` analiza solo `src`.
- `verificar.sh` acepta `--rojo` solo como tercer argumento, y el plan lo usa así.
- Los siete tests vecinos del Paso 2 existen.

**NO VERIFICADO**

- Los tres sha256 de aceptación (la comparación visual plan ↔ archivos no mostró diferencias).
- Todas las medidas de contraste y la salida del rojo.
- La línea base `1606 passed`.
- Que Pest acepte `--exclude-filter` y `--fail-on-skipped`.
- Que los dos escáneres acepten `--base`.
- Que Filament sea `v5.12.2` con ese formato de `composer show`.
- El contenido de `.githooks/pre-commit` (existe) y si `core.hooksPath` lo activa.
- Que `.venv-a11y` y los tres motores estén en el worktree.

**Objeciones**

1. **El rojo se da por bueno aunque falle por la causa equivocada.**
   - `verificar.sh --rojo` sale 0 ante cualquier fallo del comando. Con `--fail-on-skipped`, un test saltado (sin `.venv-a11y`), un motor que no arranca o un «Tab no llegó» también lo dejan en verde.
   - El plan pide parar «si algún test sale skipped», pero ningún comando lo comprueba.
   - Corrección: en el Paso 1, redirigir el rojo a un log y añadir una verificación normal después:
     ```bash
     bash $S/verificar.sh foco-barra-lateral 1 --rojo '~/bin/carga-segura barra-rojo -- vendor/bin/pest tests/ItemEnfocadoDeLaBarraLateralTest.php --fail-on-skipped --display-skipped > .superpowers/minimax/foco-barra-lateral/rojo.log 2>&1'
     bash $S/verificar.sh foco-barra-lateral 1 'L=.superpowers/minimax/foco-barra-lateral/rojo.log; grep -q "12 fallo(s)" $L && grep -q "3 failed" $L && grep -q "1 passed" $L && ! grep -qiE "skipped|no arranca|Tab no llegó|Traceback" $L && test "$(grep -c "^FALLA .* claro .* item-normal" $L)" = 12'
     ```
   - Quitar «(8 assertions)» de la salida exigida: por lectura cuento 7 (2+1+3+1), sin haberlo ejecutado. Si no coincide, el constructor literal se bloquea sin motivo.

2. **Dos criterios de aceptación de la Tarea 1 no tienen comando.**
   - «El diff del CSS son solo las líneas 260-262»: añadir tras el commit
     ```bash
     bash $S/verificar.sh foco-barra-lateral 1 'test "$(git -c core.fsmonitor= diff --numstat cc58f37 HEAD -- resources/css/muni-ui-filament.css | cut -f1,2 | tr "\t" " ")" = "11 3" && git -c core.fsmonitor= diff -U0 cc58f37 HEAD -- resources/css/muni-ui-filament.css | grep -c "^@@" | grep -qx 1 && git -c core.fsmonitor= diff -U0 cc58f37 HEAD -- resources/css/muni-ui-filament.css | grep -q "^@@ -260,3 +260,11 @@"'
     ```
     Mejor aún si el arquitecto publica el sha256 de la hoja resultante.
   - «Los dos archivos de aceptación, en el commit, tienen los sha»: el Paso 3 solo comprueba el PHP. Añadir
     ```bash
     bash $S/verificar.sh foco-barra-lateral 1 'git -c core.fsmonitor= show HEAD:tests/navegador/item-enfocado-barra-lateral.py | sha256sum | grep -q ^1ab94639231039bff9a5594cc6074619d14cd17c7b99c95668f65fad0be869e3'
     ```

3. **`$S` y `$SESION` solo se definen en el Paso 0.**
   - Cada bloque del constructor corre en un shell nuevo. En los Pasos 1-3, la Tarea 2 y la verificación final, `bash $S/verificar.sh` se expande a `bash /verificar.sh`.
   - Corrección: escribir la ruta absoluta `~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh` en cada comando, como ya hace la línea de `setsid`. Alternativa: repetir `S=…` al inicio de cada bloque.

4. **`sesion tomar` se ejecuta antes de las comprobaciones que abortan.**
   - Si HEAD no es `cc58f37` o Filament no es 5.12.2, el marcador queda tomado. Lo mismo si falla cualquier verificación final, porque `sesion soltar .` es la última línea.
   - Corrección: mover `sesion tomar` después del `test … rev-parse`, y decir que todo camino a `bloqueo.md` termina con `/home/cesar/Dev/scripts/sesion soltar .`.

5. **El supuesto del pre-commit no está respaldado.**
   - El plan afirma que el hook corre Pint y no reformateará el PHP, sin citar `.githooks/pre-commit` ni `core.hooksPath`.
   - El Paso 3 ya detecta un reformateo por sha, así que el riesgo es un bloqueo tardío, no un error silencioso.
   - Corrección: citar el archivo:línea del hook y adelantar al Paso 1 el `php vendor/bin/pint --test tests/ItemEnfocadoDeLaBarraLateralTest.php` que hoy está en el Paso 2.

6. **Un fallo de `getAnimations()` es ambiguo en el banco.**
   - Si una transición se cancela, `a.finished` rechaza y el script muere con traceback (código 1). En el verde se leería como fallo real del arreglo.
   - No da falso verde. La corrección exacta implica cambiar el `.py` y volver a sellar su sha: `Promise.allSettled(...)` en la línea 410 del plan. Si no se quiere re-sellar, indicar que un `Traceback` en el verde se reintenta una vez antes de escribir `bloqueo.md`.

Sin objeciones de seguridad: el `Process` va con arreglo y ruta fija, no hay entrada de usuario, secretos ni red más allá de la descarga de motores de Playwright.

CRITICA: OBJECIONES
