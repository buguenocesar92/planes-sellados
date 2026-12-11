Revisé el commit `243878a9` contra el plan sellado. Los dos scripts, el README y el test nuevo cumplen casi todo lo pedido: validan la ruta del test y el puerto antes de llamar a docker, ya no usan nada de `.superpowers/`, el nombre del contenedor lleva el PID, el `trap` cubre `EXIT`, `INT` y `TERM`, y el envoltorio de trozos es de una línea. El test incluye los nueve casos (a–i) con el dataset exacto. En la corrida verde de `verificacion.txt` el conteo de 53 aserciones calza con esos nueve casos, así que corrieron todos. Los 18 avisos de esa corrida vienen de un `file_get_contents(/home/…)` al arrancar la aplicación, no del cambio, y no ocultan fallos. Shellcheck, Pint, los dos escáneres y el árbol limpio salen con 0. El commit va sin atribución a IA y no toca nada fuera de alcance.

Quedan estos problemas:

1. **`presets/modulos/requerimientos/scripts/humo-anonimizador.sh:175`: el script no detecta de verdad que un humo se saltó (criterio 1, «Si un humo se salta, falla»).**
   - **Qué está mal:** el script busca el texto `Sin anonimizador real` en la salida capturada de Pest. Sin terminal, Pest corta cada línea al ancho por omisión y el motivo del salto queda truncado. Se ve en la propia `verificacion.txt:440`, donde el motivo aparece como `→ file_get_contents(/home/…`. El nombre del test real (`AnonimizadorHumoTest.php:22`) ocupa casi toda la línea, así que la frase no llegaría a imprimirse: el humo saltado terminaría en 0. El caso g) solo pasa porque el `php` falso imprime la frase completa; no prueba lo que hace Pest de verdad.
   - **Corrección:** que el script llame `./vendor/bin/pest --fail-on-skipped "$TEST"`, así Pest devuelve distinto de 0 ante un salto. Conservar la búsqueda del texto como segunda defensa. En el test, que el caso f) compruebe que `php.log` contiene `--fail-on-skipped`.

2. **`tests/Generador/ScriptsHumoAnonimizadorTest.php:85-93`: el `afterEach` borra directorios de otras corridas.**
   - **Qué está mal:** hace `glob(sys_get_temp_dir().'/humo-anonimizador-*')` y borra con `rm -rf` todo lo que encuentra, también los escenarios de otra corrida simultánea del mismo archivo (otra sesión o un worktree en paralelo). Es el mismo patrón que ya vuelve inestable a `UsarPaqueteCompartidoOrdenaImportsTest`.
   - **Corrección:** guardar las raíces que crea `escenarioDeHumoAnonimizador()`, por ejemplo en una propiedad del test con `$this->escenarios[] = …` o en una lista estática que se vacía al final, y borrar solo esas en el `afterEach`.

3. **`.superpowers/minimax/req-humo-autonomo/verificacion.txt:6-329`: la marca roja con el comando exacto del plan no da el código que el plan esperaba.**
   - **Qué está mal:** el plan esperaba `rojo=1 exit=1`, pero la marca dio `exit=2`. Pest sale con 2 porque los casos d, e, f e i hacen `file_get_contents` de un `php.log` que no existe y eso lanza `ErrorException`, en vez de fallar una aserción. La marca con `exit=1` (líneas 330-421) usa otro comando, con `--filter`.
   - **Corrección:** en esos cuatro casos, antes de leer `php.log`, agregar `expect(file_exists($escenario['log'].'/php.log'))->toBeTrue($proceso->getErrorOutput());`, o leerlo con un `is_file(...) ? file_get_contents(...) : ''`. Después, volver a registrar el rojo con el comando exacto del plan sobre los scripts de la base, sin `stash`: `git checkout 1a27426d -- <los dos scripts>`, correr el rojo y restaurar con `git checkout HEAD --`. Tiene que dar `exit=1`.

4. **`presets/modulos/requerimientos/scripts/humo-anonimizador.sh:78`: el script falla en un clon cuya ruta pasa por un symlink.**
   - **Qué está mal:** `W` sale de `cd … && pwd`, que conserva los symlinks de la ruta. En cambio `TEST_REAL` sale de `realpath -e`, que los resuelve. Si el clon vive bajo una ruta con symlink, la comparación de la línea 92 nunca calza y el script sale con 2 incluso con el test por omisión. Eso va contra el objetivo del plan, que los humos corran «en cualquier clon».
   - **Corrección:** `W="$(cd "$(dirname "$0")/../../../.." && pwd -P)"`.

Una nota que no pido corregir en esta ronda, porque el comando lo fijó el plan: `env REQUERIMIENTOS_ANONIMIZADOR_HUMO_TOKEN="$(cat …)" ./vendor/bin/pest` pone el token en los argumentos de `env`, visible en `ps` mientras corre. El token es efímero y el servicio solo escucha en 127.0.0.1, así que el riesgo es bajo. Si se quiere cerrar, se hace `export` de las dos variables dentro de un subshell en vez de pasarlas por `env`.

Las dos corridas reales con docker de la sección «Docker permitido» le tocan al arquitecto después de esta revisión; no se exigen al constructor.

VEREDICTO: CAMBIOS
