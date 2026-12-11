<!-- crítica: claude (claude-fable-5-2), 2026-11-30T00:17:37-03:00 -->
Sin shell en esta sesión: todo lo que dependía de `git`, `docker` o `python3` quedó sin comprobar y va marcado NO VERIFICADO. Lo demás lo contrasté leyendo los archivos.

## Objeciones

1. **La verificación 5 falla siempre (bloqueante).** Usa `test -z "$(git status --porcelain -- public/js/filament public/css/filament public/fonts/filament)"` con el merge aún sin commitear. En ese estado `status` compara el índice contra `HEAD` (= `OLD`), y los 8 assets que trae develop (Diagnóstico 3 del propio plan) salen como `M ` staged. En el CI el paso funciona porque el checkout está commiteado (`.github/workflows/ci.yml:165`).
   - Corrección: reemplazar esa cláusula por
     `git -c core.fsmonitor= diff --quiet -- public/js/filament public/css/filament public/fonts/filament && git -c core.fsmonitor= diff --cached --quiet e3a4abb3d29273c81c0156501225a3e76c56f4c0 -- public/js/filament public/css/filament public/fonts/filament && test -z "$(git -c core.fsmonitor= ls-files --others --exclude-standard -- public/js/filament public/css/filament public/fonts/filament)"`.
   - Que `DEV` cambie esos assets respecto de `OLD` es NO VERIFICADO; lo afirma el plan.

2. **Faltan los dos escáneres y `revisar` rechazará la entrega.** `comprobar-entrega.sh:149-164` exige `red-team-fuzzer` y `universal-pattern-detector` con salida 0 cuando cambia algo que no sea `*.md`, `*.txt`, `docs/*` o `.superpowers/*`. El plan no los corre ni los menciona en «Qué NO se corre».
   - Corrección: añadir a «Verificación final», tras el commit, dos entradas con `verificar.sh merge-develop-2 final`: `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`, ambas → exit 0.
   - Añadir también la regla: si marcan un hallazgo en código que viene de develop, detenerse y reportar archivo:línea, sin corregir (está fuera de alcance).
   - Cómo se arma la lista de cambiados que recibe la compuerta es NO VERIFICADO.

3. **El lock se valida después de instalar, y el plan se contradice.** El paso 5 dice que «la verificación 3 lo valida antes de instalar nada», pero el orden numerado es 6 (arriba) → 7 (`composer install`) → 8 (verificaciones). El implementador instalará y ejecutará `post-autoload-dump` (`composer.json:72-76`) con `COMPOSER_AUTH` en el entorno antes de que `lock_igual.py` compruebe `dist.url` y `source.reference`.
   - Corrección: insertar un paso «5 bis» que corra las verificaciones 1, 2, 3 y 4 antes del paso 6; ninguna necesita `vendor/` ni los servicios.
   - El paso 8 queda en «verificaciones 5–13, en orden».

4. **Paso 3: el `merge` sale con 1 por el conflicto esperado y el plan no lo dice.** Un implementador literal encadenará con `&&` o tratará el 1 como fallo, y abortará.
   - Corrección: escribir «`git … merge --no-commit --no-ff <DEV>` **devuelve 1 (conflicto esperado); no encadenar con `&&`**. Acto seguido, como orden separada, el `test` de `--diff-filter=U`. Solo si ese `test` falla: `merge --abort`».
   - Añadir `-c rerere.enabled=false` al merge: una resolución grabada dejaría el `test` en falso. El valor efectivo de `rerere.enabled` es NO VERIFICADO.

5. **Criterios de salida que el código de salida no comprueba.** `verificar.sh:83-87` solo registra el exit.
   - Verificación 11 («sin `skipped`»): redirigir la salida a `.superpowers/minimax/merge-develop-2/foco.log`, guardar `rc=$?`, hacer `cat` del log y cerrar con `test "$rc" -eq 0 && ! grep -qiE '\b(skipped|incomplete|risky)\b' <log>`. Sin tubería, que oculta el exit.
   - Verificación 4 («sin "The lock file is not up to date"»): mismo esquema, con `! grep -q 'not up to date' <log>`. Que Composer 2.11.3 devuelva ≠0 con el lock desfasado es NO VERIFICADO.
   - Verificación 12: exigir que el reporte liste los tests saltados. El `CLAUDE.md` del repo avisa que un stemming saltado es un stemming sin verificar.

6. **No hay limpieza cuando el carril se detiene.** «Detenerse y reportar» tras el paso 6 deja vivos los contenedores `merge-develop-2-{db,redis,typesense}`, la red, `.db-pass` y `.app-key` (`ci-php.sh:71-88`). Un reintento falla en `docker run --name` por nombre duplicado (`ci-php.sh:74`, con `set -e`).
   - Corrección: el paso 6 pasa a ser `ci-php.sh abajo` seguido de `carga-segura md2-arriba -- … arriba`.
   - Regla nueva: «en toda detención posterior al paso 6, correr `ci-php.sh abajo` antes de reportar; el merge sin commitear se deja como está y se dice en el reporte».

7. **Paso 7: token vacío sin guarda.** Si `gh auth token --user muni-graneros` falla, `printf` arma un `COMPOSER_AUTH` con token vacío. El install fallará con un error de red opaco, o pasará por caché.
   - Corrección: anteponer `test -n "$(gh auth token --user muni-graneros)"` como precondición.
   - Añadir explícito: «este paso no se envuelve en `verificar.sh`» (`verificar.sh:77` escribe el comando literal en `verificacion.txt`).
   - Lo que sí cuadra: `carga-segura:185-186` hereda el entorno y `:177,211` no registra argv ni entorno.

8. **Falta el protocolo de sesiones del repo.** El `CLAUDE.md` del repo pide `sesion tomar . "…"` al empezar y `sesion soltar .` al terminar; el plan solo corre `sesion estado .`.
   - Corrección: añadir `tomar` tras las precondiciones del paso 1 y `soltar` en el paso 11 y en toda detención.

9. **Paso 10: riesgo del hook no cuantificado.** `.githooks/pre-commit:35` toma como staged todos los `.php` que trae develop y corre Pint y PHPStan con el PHP del host sobre un `vendor/` instalado con 8.5.13. Si algún paquete del lock exige `php >=8.5`, `platform_check.php` aborta el hook (NO VERIFICADO).
   - Corrección: añadir antes del paso 10 la verificación `php -r 'require "vendor/autoload.php";'` → exit 0, para que el fallo aparezca antes del commit con una causa legible.

## Contrastado sin objeción

- `OLD:CHANGELOG.md` tiene 27 líneas y la viñeta de muni-ui está en `CHANGELOG.md:5`, coherente con las 28 del resultado.
- La ruta del `cmp` de la verificación 5 coincide con `tests/Feature/TemaMuniUiAlDiaTest.php:14`.
- Los comandos de las verificaciones 7, 8, 9, 10 y 12 son los de `ci.yml:178,181,189,192,202`.
- `<( )` funciona porque `verificar.sh:83` usa `bash -c`.
- `/.superpowers/` está ignorado (`.gitignore:20`).
- La precedencia de `entorno_ci.py` cuadra con `phpunit.xml:22-48`.

## NO VERIFICADO (el plan falla seguro si alguno está mal)

- Relaciones entre `OLD`, `DEV` y `MB`, y los hunks `@@ -4,0 +5 @@`.
- El `content-hash` `587682c3…` y la referencia `704b861…`.
- Que no haya líneas `=======` legítimas en archivos versionados.
- El formato de `vendor/composer/installed.json` que asume el `grep -A2`.
- La existencia de la imagen `ci-php85-conflictos:8.5.13`.

CRITICA: OBJECIONES
