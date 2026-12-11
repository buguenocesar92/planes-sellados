<!-- crítica: claude (claude-fable-5-2), 2026-11-29T19:17:57-03:00 -->
Terminé de contrastar el plan con el repo (solo lectura, sin `git` ni shell: lo que depende del historial va marcado NO VERIFICADO). Hay objeciones que cambian el resultado del merge.

1. **Falta el `git add`; el merge puede quedar con el lock equivocado.** El paso 5 deja en el índice el lock de `0189ab8` y el regenerado solo en el working tree; el paso 6 hace `git commit` sin `-a`. Con `CLAUDE.md` sin marcar como resuelto el commit falla; si el implementador añade solo ese archivo, se commitea el lock viejo. Las verificaciones del lock (plan.md:41-43) leen el working tree, así que pasarían igual.
   - Corrección: antes del paso 6, `git -c core.fsmonitor= add -- CLAUDE.md composer.lock public/vendor/muni-ui`, y luego exigir `git diff --quiet` y `test -z "$(git ls-files -u)"`.
   - Corrección: tras el commit, verificar contra HEAD con `git diff --quiet HEAD -- composer.lock CLAUDE.md public/vendor/muni-ui`.

2. **No se comprueba que `composer.json` salga del merge con la restricción de develop.** En la rama es `"muni-graneros/laravel-muni-ui": "^0.19"` (composer.json:24), que en 0.x no admite 0.22.2. Que el merge lo resuelva solo es NO VERIFICADO.
   - Corrección: entre los pasos 3 y 5, exigir `git diff --quiet c3fac55 -- composer.json`; si falla, detenerse y escribir `bloqueo.md`.

3. **`COMPOSER_AUTH="$(...)"` es un hueco.** La «receta de los carriles deps-1129» no está en el plan ni en el repo; el plan anterior solo dice que va por `COMPOSER_AUTH` (.superpowers/minimax/laravel/plan.md:23-24). Un implementador literal inventará el comando o imprimirá el token.
   - Corrección: escribir la orden completa, nombrando solo la variable y la cuenta, o la ruta del script que la arma.
   - Corrección: prohibir `set -x` y no pasar esa orden por `verificar.sh`, para que no quede registrada en `verificacion.txt`.

4. **El comando de composer difiere del que funcionó en este worktree y no tiene salida ante fallo.** El anterior usaba `--no-interaction --no-progress --ignore-platform-reqs` (.superpowers/minimax/laravel/plan.md:21); este los omite. Tampoco dice qué hacer si 0.22.2 exige una transitiva y el update falla sin `-W`.
   - Corrección: añadir `--no-interaction --no-progress`, y decidir de forma explícita si va `--ignore-platform-reqs`.
   - Corrección: «si composer devuelve rc≠0 o mueve otro paquete: `git merge --abort`, escribir `bloqueo.md`, no reintentar con `-W`».

5. **La verificación del lock deja pasar deriva en otros paquetes.** Solo exige cinco versiones (plan.md:41-42), aunque «cualquier otro paquete» está fuera de alcance. Tampoco comprueba si `a39f475` movió algo más en el lock de develop (NO VERIFICADO).
   - Corrección: un script que compare `git show 0189ab8:composer.lock` con el lock final, sobre `packages` y `packages-dev`. Debe exigir el mismo conjunto de nombres y la misma `version` y `source.reference` en todos salvo `muni-graneros/laravel-muni-ui`.
   - Corrección: para ese paquete, exigir que `version` y `source.reference` sean iguales a los de `git show c3fac55:composer.lock`.
   - Corrección: añadir `composer.phar install --dry-run --no-scripts` y exigir «Nothing to install, update or remove».

6. **`--no-scripts` omite `package:discover` y dos de las tres publicaciones.** `post-autoload-dump` y `post-update-cmd` (composer.json:61-70) no corren, y el plan solo republica `muni-ui-filament`. Ese tag publica tres archivos, no uno: `filament.css`, `filepond-video.js` y `nombre-accesible-select.js` (MuniUiServiceProvider.php:40-44, versión 0.19 instalada). `muni-ui-images` escribe en el mismo directorio (MuniUiServiceProvider.php:30-32). El plan solo compara `filament.css`, y `--untracked-files=no` oculta cualquier archivo nuevo.
   - Corrección: tras el update, correr `php85 artisan package:discover` y publicar `muni-ui-filament` y `muni-ui-images` con `--force`.
   - Corrección: exigir `git diff --quiet c3fac55 -- public/vendor/muni-ui` y `test -z "$(git status --short -- public/)"`, con no rastreados incluidos; si falla, `bloqueo.md`.
   - Si artisan pide `.env`, repetir la instrucción del plan anterior (.superpowers/minimax/laravel/plan.md:36-38).

7. **La última verificación (plan.md:46-47) no es ejecutable.** Es una lista en prosa con globs y «el override del layout», sin comando ni rutas. Que la rama haya tocado o no `CHANGELOG` o `composer.json` es NO VERIFICADO.
   - Corrección: `B=$(git merge-base 0189ab8 c3fac55)` y `diff <(git diff --name-only c3fac55 HEAD | sort) <(git diff --name-only $B 0189ab8 | sort)`.
   - Corrección: el simétrico, `diff <(git diff --name-only 0189ab8 HEAD | sort) <(git diff --name-only $B c3fac55 | sort)`.
   - Corrección: `test "$(git rev-list --parents -n1 HEAD | wc -w)" = 3`, para comprobar que es un merge de dos padres.

8. **La cobertura de tests es insuficiente para una combinación nueva.** muni-ui 0.22.2 con Filament 5.12.1 no se probó en ningún lado, y el plan corre tres archivos. `MuniUiAlDiaTest.php` no existe en la rama (llega con el merge), así que su contenido es NO VERIFICADO. Los otros dos sí existen en `tests/Feature/Seguridad/`.
   - Corrección: añadir `bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh discapacidad-graneros <worktree>`, la línea base del plan anterior (.superpowers/minimax/laravel/plan.md:51).
   - Corrección: añadir `composer.phar audit --no-dev --locked` con 0 avisos (misma fuente, línea 44).
   - Corrección: en «Final», `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`, que el flujo exige y este plan omite.

9. **El paso 4 no tiene comprobación propia.** `CLAUDE.md:220-229` hoy trae fecha `2026-11-29` y `v0.19.0` en la línea 229; la resolución correcta es el lado de la rama con esa única fila en `v0.22.2`.
   - Corrección: `test "$(git diff 0189ab8 -- CLAUDE.md | grep -c '^[+-][^+-]')" = 2` y `grep -q 'laravel-muni-ui | `v0.22.2`' CLAUDE.md`.
   - Esto vale si develop no tocó nada más de `CLAUDE.md` (NO VERIFICADO); si lo hizo, fijar el número exacto.

10. **El chequeo de marcadores es débil y frágil.** No detecta `=======` ni `|||||||`, y con `-- .` puede dar positivo en cualquier archivo versionado que cite marcadores (NO VERIFICADO).
    - Corrección: `git diff --check HEAD~1 HEAD` más `! grep -nE '^(<<<<<<<|=======|>>>>>>>)( |$)' CLAUDE.md composer.lock composer.json`.

11. **Faltan las salidas de error.** Los pasos 3 a 6 no dicen qué hacer si aparece un conflicto distinto de `CLAUDE.md`, si `filament.css` difiere, o si un hook de `.githooks` rechaza el commit. `core.hooksPath` apunta a `.githooks` (composer.json:70,85); su contenido es NO VERIFICADO porque el hook de entorno bloqueó el listado.
    - Corrección: en los tres casos, `git merge --abort` y `bloqueo.md`; prohibir `--no-verify`.
    - Corrección: tras el paso 3, exigir que `git diff --name-only --diff-filter=U` sea exactamente `CLAUDE.md`.

12. **Falta el marcador de sesión.** El `CLAUDE.md` del repo exige `sesion estado .` y `sesion tomar .` al empezar y `sesion soltar .` al terminar.
    - Corrección: añadirlos como paso 0 y paso final.

Sí verifiqué que existen `dev26/php85`, `dev26/composer/composer.phar`, `~/bin/carga-segura`, el slug `merge-develop` y el tag `muni-ui-filament`.

CRITICA: OBJECIONES
