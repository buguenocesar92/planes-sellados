La crítica se hizo contrastando el plan con los commits 068a9ae y 8c0da15, el hook `.githooks/pre-commit`, `phpstan.neon` y el código de la base 66ce637.

**Los dos commits de la r2 cumplen la Tarea 1.**
- `issue()` valida antes de `Str::random` y antes de tocar la base: primero que cada elemento sea texto, luego la lista cerrada, y después rechaza la lista vacía tras quitar duplicados.
- `use InvalidArgumentException` está en los tres archivos, y los `catch` envuelven solo la llamada a `issue()`.
- Para `--json`, la consola usa `fallar()` (`ManageHeadlessTokenCommand.php:77-86`).
- La pantalla muestra una notificación de peligro y termina con `return`.
- `allowsAbility()` no se toca.
- El test es igual al del plan salvo un `use ...ListHeadlessApiTokens` (formato de Pint).
- `phpstan.neon:19-21` solo analiza `app` y `tools`, así que el hook no corre PHPStan sobre el commit que trae solo la prueba. Por eso el commit en rojo no se bloquea por la constante que todavía no existe.

## Objeciones

1. **Párrafo heredado de la r2 que contradice a la r3 (`plan.md:6-10`).** Pide revisar «el código del working tree, sin commit», commitearlo y «no descartarlo». El working tree está limpio en 66ce637 y la r3 trabaja con cherry-pick. Un implementador sin criterio buscará ese código o se detendrá.
   *Corrección:* borrar las líneas 6-10 o reemplazarlas por «El working tree parte limpio en 66ce637; el código viene solo de los cherry-picks de 068a9ae y 8c0da15».

2. **Dos instrucciones opuestas sobre una corrida cortada.** `:238-239` dice «Una corrida interrumpida se repite». `:31` y `:233` dicen que no se repita: se escribe `bloqueo.md` y se para.
   *Corrección:* eliminar «Una corrida interrumpida se repite.» de `:239`.

3. **El hook choca con dos prohibiciones generales.**
   - `:236` dice «No correr … PHPStan … solo los comandos literales de este plan», pero no exceptúa el hook.
   - `:240` dice «Todo por `~/bin/carga-segura`», y `git commit` dispara PHPStan con `--memory-limit=1G` (`pre-commit:132`) fuera de esa cola.

   *Corrección:* añadir en `:236` «salvo el PHPStan que dispara el hook `pre-commit` al commitear». Además, fijar el comando literal del commit, por ejemplo `~/bin/carga-segura pb-tokens-commit -- git commit --only -C <sha> -- <rutas>`, o declarar que `git commit` queda exento de `carga-segura`.

4. **«Con el mismo mensaje» es ambiguo (`:23-24` frente a `:199-202`).** `cherry-pick -n` no conserva el mensaje. El plan solo da los títulos, y los commits originales tienen además un cuerpo con el porqué.
   *Corrección:* usar `git commit --only -C 068a9ae -- tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php` y luego `git commit --only -C 8c0da15 -- app/Models/HeadlessApiToken.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php app/Console/Commands/ManageHeadlessTokenCommand.php`. Hay que escribir las rutas literales; hoy dice `<rutas>`.

5. **El plan no prohíbe el cherry-pick sin `-n`.** `git cherry-pick <sha>` sin `-n` crea el commit sin ejecutar `pre-commit`, y eso es otra forma de saltarse el hook.
   *Corrección:* en `:232`, añadir: «Prohibido `git cherry-pick` sin `-n`, `PHPSTAN_HOOK_OMITIR=1` (`pre-commit:101`), `core.hooksPath` alterado y `-c core.hooksPath=…`. El hook sugiere `--no-verify` en sus propios mensajes (`pre-commit:9,141`): no se obedece».

6. **El hook puede llamar a Docker.** Si falta `vendor/bin/phpstan`, el hook ejecuta `docker compose ps/exec` (`pre-commit:90-97`), y la r3 prohíbe Docker. Hoy `vendor/bin/phpstan` existe, pero la regla no está escrita.
   *Corrección:* añadir el paso 0 «`test -x vendor/bin/phpstan && test -x vendor/bin/pint`; si falla, `bloqueo.md` y parar».

7. **Pint del hook combinado con `--only` puede ensuciar el índice.** El hook ejecuta Pint y `git add` (`pre-commit:41-52`) sobre el índice temporal de `--only`. Si Pint cambia algo (la r2 nunca pasó por el hook), HEAD queda formateado, el índice real queda sin formatear y `git status` sale sucio. Así la verificación `final` (`:208`) falla o se deja algo staged.
   *Corrección:*
   - Antes de cada commit: comprobar que `git diff --cached --name-only` es exactamente la lista de rutas.
   - Después de cada commit: `git add -- <rutas>`, luego `git diff --cached --quiet` y `git diff --quiet -- <rutas>`, ambos con salida 0.
   - Si falla, `bloqueo.md`.
   - Si Pint cambió algo, anotarlo en el informe.

8. **Primer plano a 600000 ms frente a «se espera» (`:29-31`).** Si la cola de `carga-segura` pasa de 600 s, la herramienta mata el proceso y deja un «inicio» sin su «fin», que es justo el fallo de la r2.
   *Corrección:* escribir «si la herramienta corta por tiempo, no relanzar: `bloqueo.md` con la última línea de `verificacion.txt` y parar». Quitar «se espera» o aclarar que solo aplica dentro de esos 600 s.

9. **Diagnóstico con líneas desactualizadas.**
   - `:42` dice que `--scopes` está en `ManageHeadlessTokenCommand.php:46-59`. En realidad se parte en `:107-111` y llega a `issue()` en `:116-120` (`createToken`).
   - `:55` dice «crear tal cual», pero el archivo de 068a9ae difiere del bloque del plan por el `use …ListHeadlessApiTokens`. Un implementador literal podría «corregirlo» y alejarse del commit.

   *Corrección:* actualizar las líneas y cambiar «crear tal cual» por «el de 068a9ae; no se reescribe».

10. **La regla 3 sigue diciendo «mapa local» (`:66-67`).** La r2 usa la constante privada `ETIQUETAS` y la desviación solo se menciona en `:20`. Un implementador literal podría «arreglar» el código para cumplir la regla.
    *Corrección:* reescribir la regla 3 como «un mapa habilidad → etiqueta en `private const ETIQUETAS` de la página».

11. **La sección «Dos commits» (`:197-202`) duplica el procedimiento sin conectarlo con el cherry-pick.** Puede leerse como dos commits adicionales.
    *Corrección:* «Estos dos commits son los dos cherry-picks de arriba; no se crea ningún otro». Añadir también la secuencia de verificación: los dos `verificar.sh … 1` (lint y pint) van después del segundo commit, y la entrada `final` al final.

12. **Referencias a archivos que no existen en la carpeta r3.**
    - `:215` y `:257` citan `critica-copilot.md` (r3), pero en `tokens-habilidades-cerradas-r3/` solo hay `critica-copilot-r2.md` y `plan.md`. El `critica-copilot.md` está en la carpeta `-r2`.
    - `:250` pide crear `reporte.md` en r3 sin decir su contenido, y ya existe uno en `tokens-habilidades-cerradas-r2/reporte.md`.

    *Corrección:* citar las rutas reales y escribir: «copia `tokens-habilidades-cerradas-r2/reporte.md` a la carpeta r3 (consulta de solo lectura, sin ejecutarla)».

13. **Hay una prueba que pasa aunque falte el código que protege (`:163-172`).** «La pantalla no emite el comodín» pasa aunque la página no tenga el `try/catch`. La validación de opciones del `CheckboxList` rechaza `*` antes de llegar a `issue()` (el propio plan lo admite en `:188`). Por eso la notificación y el «sin 500» de la regla 3 no están cubiertos por ninguna prueba. No bloquea porque la r3 no rediseña.
    *Corrección:* documentarlo en «Fuera de alcance» como deuda: «la rama `catch` de `ListHeadlessApiTokens` no tiene prueba que la ejerza». También vale añadir en esa prueba una aserción de error de formulario en `abilities`, verificando antes en `search-docs` cuál es la API de Filament 5, para que quede explícito qué camino la protege.

CRITICA: OBJECIONES
