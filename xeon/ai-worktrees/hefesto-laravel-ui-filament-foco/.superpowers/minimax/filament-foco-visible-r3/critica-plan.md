## Crítica del plan `filament-foco-visible-r3`

Comprobé el plan contra el worktree en HEAD `7c4267d`. No pude correr `git show --stat`, así que los archivos que cambió `7c4267d` los deduzco de su mensaje y del contenido actual de los archivos.

1. **La Tarea 3 ya está hecha en HEAD, así que su rojo no puede fallar.**
   - El plan dice (líneas 256-257) que `foco-del-panel.py:280` lanza sin opciones y que faltan el grupo y la línea en `paths:`.
   - Hoy ya está todo:
     - `tests/FocoDelPanelNavegadorTest.php:5` tiene `uses()->group('bancos');`.
     - `foco-del-panel.py:37` hace el import de `lanzamiento`.
     - `foco-del-panel.py:262` usa `motores_activos(("chromium",))`.
     - `foco-del-panel.py:282` lanza con `launch(**opciones_de_lanzamiento(nombre))`.
     - `.github/workflows/bancos-navegador.yml:38` ya lista el test.
   - Lo trae `7c4267d`, «test(foco): el banco del panel cumple los candados de bancos en CI».
   - El rojo de la línea 275 («antes de cambiar nada: hoy falla») va a salir en verde. El constructor tampoco tendrá nada que commitear.
   - **Corrección:**
     - Agregar `7c4267d` a «Estado y evidencia a rehacer» como el commit de la Tarea 3 ya hecho.
     - Convertir la Tarea 3 en «solo registrar evidencia», igual que las Tareas 1 y 2.
     - Reescribir el rojo así: restaurar temporalmente con `git show bf67582:<ruta> > <ruta>` los tres archivos (`tests/FocoDelPanelNavegadorTest.php`, `tests/navegador/foco-del-panel.py`, `.github/workflows/bancos-navegador.yml`) y correr el `--rojo`. Después devolverlos con `git checkout -- <rutas>` y confirmar con `git status` que no quedan diferencias.
     - Quitar la referencia obsoleta a `:280`.

2. **El documento quedó roto: la Tarea 3 se pegó a mitad de una frase.**
   - La línea 248 dice «…la suite completa, banco inclu## Tarea 3 — …» y la frase termina en la línea 281 con «ido) queda en pass…».
   - Con eso, los «Criterios de aceptación» de la Tarea 2 quedan partidos.
   - La «Verificación final» del arquitecto (el `gh pr checks`) queda dentro de la Tarea 2, antes de la Tarea 3. Un implementador literal la correría antes de la Tarea 3.
   - **Corrección:**
     - Cerrar la frase de la línea 248: «…banco incluido) queda en pass con `headRefOid` = HEAD.»
     - Mover la `## Tarea 3` completa antes de «**Verificación final:**».
     - Dejar la verificación final como sección propia (`## Verificación final`) al final de todas las tareas.

3. **La Tarea 1 no tiene una verificación propia.**
   - Su rojo y su verde (líneas 114-115) corren `tests/FocoDelPanelFilamentTest.php`. Ese archivo es de la Tarea 2 (líneas 124 y 142), no de la Tarea 1.
   - La evidencia de la Tarea 1 queda idéntica a la de la Tarea 2 y no prueba nada del banco (`FocoDelPanelNavegadorTest` / `foco-del-panel.py`).
   - **Corrección:** como verificación local de la Tarea 1, usar algo que toque sus archivos sin navegador: `python3 -m py_compile tests/navegador/foco-del-panel.py` y `vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php`. También hay que declarar de forma explícita que el banco solo se prueba en el CI (objeción 4).

4. **El criterio final acepta que el banco no haya corrido en CI.**
   - El comando de la línea 244 aprueba si todos los checks están en `pass|skipping`.
   - Si el job «Bancos de navegador» sale `skipping` (por el filtro de `paths:`, la guarda de fork o un cambio de condición), el criterio igual pasa.
   - Eso contradice lo que pidió la revisión 1 de Codex: que el banco quede medido en CI.
   - **Corrección:** agregar al comando final que el check del job de bancos exista y esté en `pass`, por ejemplo:
     `gh pr checks 18 -R buguenocesar92/hefesto-laravel-ui --json name,bucket -q '.[] | select(.name|test("Bancos de navegador")) | .bucket' | grep -qx pass`
     El texto exacto de `name` hay que sacarlo de `bancos-navegador.yml`.

5. **La base del rojo de las Tareas 1 y 2 no está verificada contra la base nueva.**
   - El rojo restaura la hoja de `3a36de6` (líneas 33-35). La línea 41 solo garantiza que la hoja y sus pruebas no cambiaron hasta `be7932c`.
   - Pero la base del re-sellado ahora es `e85293d` (línea 285), y entre medio entró #22.
   - **Corrección:** antes de los rojos, exigir
     `test -z "$(git diff 3a36de6 e85293d -- resources/css/hefesto-ui-filament.css tests/TemaFilamentTest.php tests/FocoVisibleTest.php tests/Pest.php)"`.
     Si no sale vacío, restaurar la hoja desde `e85293d` y no desde `3a36de6`.

6. **Hay un paso de la Tarea 3 que es ambiguo.**
   - Las líneas 273-274 dicen «Si al revisar resulta que sí cuentan pasadas por motor, multiplicar por `count(motoresDeBancos())`».
   - `motoresDeBancos()` no está definida en `tests/Pest.php`.
   - La aserción real (`FocoDelPanelNavegadorTest.php:166`) es `>= 2` y no depende del número de motores.
   - **Corrección:** borrar esa frase.

7. **La línea 6 y la línea 285 se contradicen sobre la base.**
   - La línea 6 dice «base `origin/develop` 3a36de6».
   - La línea 285 dice que la base del re-sellado es `e85293d`.
   - **Corrección:** dejar en la línea 6 «base de revisión: develop `e85293d`; `3a36de6` solo como origen de la hoja defectuosa para el rojo».

CRITICA: OBJECIONES
