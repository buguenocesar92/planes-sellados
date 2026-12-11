# Anexo obligatorio de la ronda 6 (decisión del arquitecto y prohibiciones dev-8a)


Lee primero:
- El plan sellado: /home/cesar/.local/state/minimax-arquitecto/hefesto-propagacion-58b417625ab7/propagacion/plan.md (NO lo edites; tampoco .superpowers/minimax/propagacion/plan.md).
- La revisión que debes corregir: .superpowers/minimax/propagacion/revision-5.md (5 puntos).
- `git log --oneline 4a8e377c..HEAD` para ver lo hecho desde la base sellada.

Corrige los 5 puntos de revision-5:

1. `generador/Consola/ComandoUpgrade.php`: si `Publicador::publicar()` falla, hoy no hay rollback. Envuelve también la publicación en la transacción: ante cualquier error posterior a `crearRama`, descartar cambios, volver a la rama original y borrar la rama creada. Test nuevo con un publicador que lanza excepción, que compruebe rama original activa, rama de propagación borrada y árbol limpio.

2. `generador/Propagacion/PublicadorGh.php`: fija `GH_HOST=github.com` en el entorno de TODOS los procesos `gh` (y de cualquier proceso que reciba el token). Test con `GH_HOST` malicioso en el entorno que compruebe que el proceso recibe `github.com`.

3. DECISIÓN DEL ARQUITECTO (obligatoria): vuelve al contrato del plan sellado y de la spec original: SOLO remotos de GitHub (github.com). Quita el soporte de remotos locales (`file://`, rutas locales, bare repos) que agregaron los commits c35722fc y c779375a en PublicadorGh.php. Revierte la spec `docs/superpowers/specs/2026-11-28-propagacion-design.md` al contenido que tenía en la base sellada (`git show 4a8e377c:docs/superpowers/specs/2026-11-28-propagacion-design.md`); si el archivo no existía en la base, deja la versión del primer commit del carril que lo creó, sin las modificaciones posteriores sobre remotos locales. Los tests deben usar un remoto FALSO que nunca recibe credenciales: por ejemplo, un `gh`/`git` falso en el PATH del test o un publicador doble, de modo que no haga falta aceptar remotos locales en el código de producción. Los tests de aceptación copiados del plan (adjuntos en .superpowers/minimax/propagacion/adjuntos/*.txt) deben seguir siendo copia literal: `cmp` contra los adjuntos debe dar 0. Si un test de aceptación literal exige un remoto local, resuélvelo con el doble/falso en el entorno del test, no relajando la regla de producción. Actualiza CHANGELOG.md para que no anuncie remotos locales.

4. Elimina del cambio los artefactos de otro carril: `git rm -r .superpowers/minimax/propagacion-fix/` (plan.md y adjuntos). No toques ningún otro directorio de .superpowers.

5. Los tests no deben pasar con warnings: hoy hay `PHP Warning: mkdir(): File exists` en `tests/Generador/Propagacion/ComandoUpgradePropagaTest.php` (~línea 281) y tests en WARN. Corrige la causa (por ejemplo, comprobar `is_dir` antes de `mkdir` o usar directorios temporales únicos). NO relajes globalmente el manejador de errores en `tests/Pest.php` (líneas ~36-41): si el commit del carril lo relajó, deshazlo. La suite de Propagación debe salir sin ningún WARN ni warning de PHP.

Mantén el arreglo ya aprobado de revision-4 (RepositorioGit: el rollback borra solo los directorios creados por la operación y preserva los ignorados preexistentes) y sus tests.

TDD: para cada punto, primero el test en rojo, registrado con
  bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh propagacion 5 --rojo 'php -d memory_limit=1G vendor/bin/pest <archivo-de-test>'
luego la implementación mínima, luego en verde con el mismo verificar.sh sin --rojo. Commit local por punto:
  git -c core.fsmonitor=false commit --only -m "<mensaje en español con el porqué>" -- <rutas>
(para el punto 4: `git -c core.fsmonitor=false rm -r -q .superpowers/minimax/propagacion-fix` y luego commit --only de esa ruta).
Mensajes de commit en español, SIN ninguna línea Co-Authored-By ni atribución a IA.

Verificación final (todas con verificar.sh, tarea `final`):
  bash .../verificar.sh propagacion 5 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion'
  bash .../verificar.sh propagacion final '~/bin/carga-segura propagacion-final -- php -d memory_limit=1G vendor/bin/pest tests/Generador --exclude-group lento'
  bash .../verificar.sh propagacion final './vendor/bin/phpstan analyse --memory-limit=2G'
  bash .../verificar.sh propagacion final './vendor/bin/pint --test generador/Propagacion generador/Consola/ComandoUpgrade.php tests/Generador/Propagacion'
  bash .../verificar.sh propagacion final 'red-team-fuzzer .'
  bash .../verificar.sh propagacion final 'universal-pattern-detector --with-semgrep .'
  bash .../verificar.sh propagacion final 'cmp .superpowers/minimax/propagacion/adjuntos/PropagadorTest.php.txt tests/Generador/Propagacion/PropagadorTest.php && cmp .superpowers/minimax/propagacion/adjuntos/RegeneradorYPublicadorTest.php.txt tests/Generador/Propagacion/RegeneradorYPublicadorTest.php && cmp .superpowers/minimax/propagacion/adjuntos/ComandoUpgradePropagaTest.php.txt tests/Generador/Propagacion/ComandoUpgradePropagaTest.php'
(`...` = /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts). Todos deben dar exit 0.

PROHIBICIONES (obligatorias, sin excepción):
- Prohibido docker y cualquier inspección de contenedores o procesos ajenos (docker inspect, ps de otros, /proc de otros).
- Prohibido leer el entorno, `.env` o credenciales de otros (ni tokens, ni ~/.config, ni variables de otros procesos).
- Prohibido editar a mano verificacion.txt; solo se escribe vía verificar.sh.
- El motor de pruebas queda fijo (Pest como está); no cambies phpunit.xml, tests/Pest.php salvo para deshacer la relajación del manejador de errores, ni la configuración de PHPStan.
- Prohibido usar o subir CARGA_MAX_* ni cualquier variable de cupo de carga-segura.
- Prohibido tocar el arnés: nada dentro de /home/cesar/.claude/ ni ~/.config-claude/.
- Prohibido editar el plan, base.txt o revisiones.
- Prohibido git stash, push, PR, tag, reset --hard, checkout de ramas.
- No lances base de datos ni servicios.

Al terminar, imprime un resumen: commits creados (hash y mensaje) y el exit de cada verificación final.
