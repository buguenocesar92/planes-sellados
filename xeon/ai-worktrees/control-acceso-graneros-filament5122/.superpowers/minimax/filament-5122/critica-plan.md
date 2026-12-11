<!-- crítica: claude (claude-fable-5-2), 2026-11-30T15:07:37-03:00 -->
Revisión terminada: contrasté el plan con el repo, los ayudantes de `_planes/filament-5122`, `verificar.sh`, `carga-segura` y los dos escáneres. No pude ejecutar `git`, `grep` ni `python3` en esta sesión, así que lo que dependía de eso va marcado NO VERIFICADO.

## Objeciones

1. **`$WS` se pierde entre órdenes (Tarea 1, pasos 2b y 3).** El plan calcula `WS=…` en el paso 2b y lo usa «en la misma sesión de shell» en el paso 3, pero no escribe la orden literal del paso 3. Si el constructor los corre en dos órdenes, `$WS` llega vacío, el update sale sin los 25 `--with=symfony/…` y arrastra symfony de 8.1 a 8.2 (el propio plan lo cuenta en `plan.md:248-249`). `series.py` y `solo-filament.py` lo detectan, pero el carril termina en `bloqueo.md` con el lock ya reescrito.
   - Corrección: fusionar 2b y 3 en una sola orden literal:
     `git -c core.fsmonitor= diff --quiet 1df6e934edbf6c3dff28a0adf61f4c5242732079 -- composer.lock && WS="$(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/with-symfony-serie.py composer.lock)" && test "$(printf "%s\n" $WS | wc -l)" = 25 && <los dos grep -c de 2b> && bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh ca5122-update update 'filament/*' --with-dependencies --with=… $WS --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*'`
   - Ojo: el `git diff --quiet` de `plan.md:247` compara con el lock de BASE, pero el paso 2 ya editó `composer.json`; eso está bien, solo debe ir dentro de la misma orden.
   - Escribir también la línea literal completa de las otras dos «recetas» (`ca5122-install0`, `ca5122-install`); hoy solo se da el subcomando.

2. **La línea base de la suite no está acotada y puede tapar regresiones.** `suite.sh:38-40` no pasa `REVERB_HOST`, `REVERB_PORT` ni `REVERB_SCHEME`, y `phpunit.xml:67-70` solo fuerza `BROADCAST_CONNECTION` y las tres `REVERB_APP_*`. El CI sí las tiene porque copia el ejemplo de entorno (`ci.yml:112`). Según la memoria del proyecto (8 días), sin `REVERB_HOST` falla `tests/Feature/PoliticaDeContenidoTest.php` por entorno (el fallo en sí, NO VERIFICADO). `comparar.sh:12` solo marca fallos nuevos por nombre, así que un test que ya falla en BASE queda ciego en la final; justo el de la CSP, en una subida que toca inyección de CSS y JS compilado.
   - Corrección a: anteponer `SUITE_ENV="REVERB_HOST=… REVERB_PORT=… REVERB_SCHEME=…"` (valores del ejemplo de entorno, no secretos) dentro de la cadena en las tres llamadas a `suite.sh` (`plan.md:206`, `:273`, `:317`). `suite.sh:41` ya lo soporta.
   - Corrección b: nueva verificación en el Paso 0 que exija que los fallos de BASE sean exactamente los conocidos:
     `test -z "$(comm -23 <(bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < …/suite-base.log) <(sort -u /home/cesar/ai-worktrees/dev26/base-fallos-control-acceso.txt | sed -E "s/[[:space:]]+$//"))"`; si no, `bloqueo.md`.
   - Hoy `plan.md:205` dice «no se exige verde» sin tope alguno.

3. **El rojo de assets (Tarea 2, 1b) no muestra su causa y no valida las rutas.** `cmp -s` es mudo y sale 2 si falta un archivo, de modo que el rojo «pasa» aunque `vendor/filament/filament/dist/index.js` no exista o el mapeo a `public/js/filament/filament/app.js` esté mal. Eso contradice la regla del propio plan (`plan.md:65`). Los tres destinos en `public/` existen; los orígenes en `vendor/` son NO VERIFICADO porque el worktree no tiene `vendor/`.
   - Corrección a: quitar `-s` y anteponer `test -f` de los seis archivos en el literal de `plan.md:286` y `:308`.
   - Corrección b: en el Paso 0.5, entre el `filament:upgrade` de BASE y el `git checkout -- public/`, registrar en verde ese mismo literal. Con `vendor` 5.12.0 recién publicado tiene que dar 0, y eso prueba el mapeo antes de usarlo como rojo.

4. **`assets-base.txt` se guarda pero nadie decide con él.** Si BASE ya trae deriva (archivos fuera de `public/(js|css|fonts)/filament/`, o los de Filament desalineados en 5.12.0), el Paso 0.5 la borra y la Tarea 2 la reencuentra. Entonces o bloquea (`plan.md:294`) o la mete en el commit «assets de Filament 5.12.2», que mentiría. «El informe separa» no es ejecutable por un implementador sin criterio.
   - Corrección: tras el Paso 0.5, registrar `test ! -s …/assets-base.txt`; si no está vacío, `bloqueo.md` y el arquitecto decide un commit previo aparte.
   - Añadir antes de correr el 0.5 `test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"`, porque `git checkout -- public/` destruiría trabajo ajeno sin commitear.

5. **El fallo que justifica editar `CLAUDE.md` nunca se registra en rojo.** `plan.md:179` afirma que `DocumentacionNoMienteTest.php:49` se rompe con el update, pero la verificación 8 solo corre en verde, después del `sed`. Pasaría igual si el test no mirara esa fila. Además corre el archivo entero sin `comparar.sh`, contra la regla de «humos dirigidos» (`plan.md:93`): cualquier otro test de ese archivo que falle en BASE por entorno bloquea la tarea.
   - Corrección: entre los pasos 4 y 5 de la Tarea 1, registrar con `--rojo` la orden `…/suite.sh <worktree> --colors=never tests/Feature/DocumentacionNoMienteTest.php --filter="la tabla de versiones del CLAUDE.md coincide con composer.lock"`, y usar ese mismo literal como verificación 8.

6. **El bloqueo de los escáneres en el Final es previsible y el plan lo difiere.** `red-team-fuzzer:45,491` y `universal-pattern-detector:935-938,1596` no excluyen `public/js/filament/*.js` (no son `.min.js`), y `.js` está en `EXTENSIONES_SOPORTADAS` (`universal-pattern-detector:1586`). El diff trae unos 36 JS compilados de terceros; un ALTO ahí manda a `bloqueo.md` después de hacer todo el trabajo.
   - Corrección: el arquitecto corre ahora los dos escáneres sobre los `dist/` de 5.12.2 que ya tiene (`laravel-muni-ui-foco-primario/vendor/filament`) y escribe el resultado en el plan.
   - Además, registrar los escáneres una vez tras el commit de la Tarea 1 (diff de `composer.json`, lock y `CLAUDE.md`, que debe dar 0). Así un bloqueo posterior queda atribuido sin ambigüedad a los assets.

7. **Los escáneres también leen archivos sin versionar.** `red-team-fuzzer:203` suma `ls-files --others --exclude-standard` al diff. El `.gitignore` del repo no nombra `.superpowers` (dato del subagente; exclusión global o `info/exclude`, NO VERIFICADO). Si no está excluida, se escanean `plan.md`, `verificacion.txt` y los logs de la suite, con hallazgos ajenos al cambio.
   - Corrección: añadir al Paso 0.4 `git -c core.fsmonitor= check-ignore -q .superpowers/minimax/filament-5122/plan.md`; si sale ≠ 0, `bloqueo.md` antes de empezar.

8. **Ambigüedades menores que un implementador literal resolverá mal.**
   - `plan.md:278-280`: «las verificaciones que comparan `--numstat` o `sha256`» no dice cuáles. Escribir: «repetir las verificaciones 4, 5 y 6» (la 10 es Pint y no aplica: el commit no trae `.php`, y `pre-commit:36` sale antes de Pint).
   - `plan.md:243-244` y `:250`: el update ya instala y luego se corre `install` otra vez. Añadir `--no-install` al update o declarar que el segundo es intencional.
   - `plan.md:182`: dice «55 archivos» versionados. En disco conté 53 bajo esas rutas (36 `.js`, 3 `.css`, 14 `.woff2`); el conteo con `git ls-files` es NO VERIFICADO. Corregir la cifra o quitarla.
   - `CHANGELOG.md` existe y el plan no lo toca ni lo declara fuera de alcance. Decidirlo explícitamente (si algún test lo exige, NO VERIFICADO).

9. **Falta respecto del objetivo: el JS republicado no lo ejercita ninguna verificación local.** Pest no carga `select.js`, `app.js` ni `rich-editor.js`; solo el job `e2e` (`ci.yml:183-310`) lo hace, y queda fuera («sin CI»).
   - Corrección: que `reporte.md` lleve una línea obligatoria «E2E Playwright pendiente en CI: assets 5.12.2 sin prueba de navegador», para que el arquitecto no publique creyendo cubierto ese delta.

## Comprobado sin objeción

- `composer.json:19` y `CLAUDE.md:280` son los literales que esperan los dos `sed`.
- `ci.yml:44-132` corresponde al job `tests`, y `ci.yml:126` es el audit `--no-dev`.
- `PinDeFilamentShieldTest.php:168-176` vigila el `content-hash` tras cambiar el piso.
- Los dos escáneres aceptan `--base` (`red-team-fuzzer:579-582`, `universal-pattern-detector:1770`) y `--with-semgrep` (`:1773`).
- `verificar.sh:83` corre con `bash -c` en la raíz del repo.
- `carga-segura` no imprime el entorno (la credencial de `COMPOSER_AUTH` solo viaja al proceso de composer) y el nombre de unidad lleva el PID (`:110`), así que repetir nombres no choca.
- `composer-privado.sh` no pone la credencial en la línea de orden.
- HEAD coincide con BASE y `core.hooksPath=.githooks` (leído de los metadatos de git por el subagente, no con `git`).

CRITICA: OBJECIONES
