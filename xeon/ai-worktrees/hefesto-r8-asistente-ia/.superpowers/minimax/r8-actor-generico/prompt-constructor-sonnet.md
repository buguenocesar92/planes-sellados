Eres el CONSTRUCTOR del carril r8-actor-generico en el repo hefesto-scaffold (Hefesto), worktree
/home/cesar/ai-worktrees/hefesto-r8-asistente-ia, rama feature/r8-asistente-ia-spec. MiniMax no está disponible
(tope del plan, código 2056); construyes tú con el mismo plan sellado.

1. Lee el plan sellado completo: /home/cesar/ai-worktrees/hefesto-r8-asistente-ia/.superpowers/minimax/r8-actor-generico/plan.md
2. Tu ÚNICA tarea: crear `tests/Feature/Asistente/ContratoDeActorGenericoTest.php` con el contenido EXACTO del bloque
   ```php de la «Tarea 1» del plan (cópialo literal, sin cambiar una letra). Luego `./vendor/bin/pint tests/Feature/Asistente/ContratoDeActorGenericoTest.php`
   (si pint cambia algo de formato, está bien; no cambies lógica).
3. Commit local:
   git -c core.fsmonitor=false -c core.hooksPath=/dev/null add -- tests/Feature/Asistente/ContratoDeActorGenericoTest.php
   git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -m "test(r8): el actor de cualquier guard queda fijado como contrato" -- tests/Feature/Asistente/ContratoDeActorGenericoTest.php
   Mensaje en español, SIN ninguna atribución a IA y SIN líneas Co-Authored-By.
4. Termina. NO corras tests, PHPStan ni verificar.sh: la verificación la hace el arquitecto.

PROHIBICIONES (regla dev-8a, obligatorias):
- Prohibido usar docker (inspect, exec, ps, logs, compose) y prohibido inspeccionar contenedores o procesos ajenos
  (/proc/*/environ, ps e, etc.).
- Prohibido leer el entorno o credenciales de otros: variables de entorno, archivos .env*, llaves, tokens.
- Prohibido editar verificacion.txt o cualquier archivo bajo ~/.local/state/minimax-arquitecto.
- Prohibido cambiar el motor de pruebas, phpunit.xml, tests/Pest.php o cualquier otro test o fixture.
- No toques nada de app/, config/, database/, tests/Fixtures/, ni ~/.claude/. No subas variables CARGA_MAX_*.
- Nunca push, PR, stash, reset ni checkout de otras ramas.
Si algo te impide cumplir, escribe .superpowers/minimax/r8-actor-generico/bloqueo.md con el motivo exacto y termina.
