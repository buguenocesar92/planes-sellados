No encontré objeciones que bloqueen la construcción. Contrasté el plan con el código real:

- **El bloque que hay que reemplazar está donde dice el plan.**
  - `app/Providers/AppServiceProvider.php:208-211` es el comentario y `:212-225` el closure.
  - El `));` aislado en `:225` es el único del archivo. Lo comprobé leyendo las 400 líneas, así que la verificación negativa `^\s*\)\);\s*$` vale.
  - Los `use` de `:21` (`LocalPersonaResolver`) y `:22` (`ArranqueDeProduccion`) coinciden con la posición alfabética que pide el plan.
- **Tipo de la insignia.** `getBadge()` devuelve `?string` (`vendor/filament/support/src/Concerns/HasBadge.php:53`), y `badge()` convierte a cadena los enteros y decimales (`:18-20`). En producción entra `"0"`, `"2"` o `null`, y la guarda con `is_string` + `ctype_digit(trim())` cubre esos casos. Los casos `int` del test protegen la API, aunque Filament no los genere.
- **El test unitario puede correr sin Laravel.** `tests/Pest.php:18-20` solo extiende `TestCase` en `Feature` y `Generador`, y la clase nueva es pura. El patrón `covers()` existe en `tests/Unit/CoordenadasTest.php:13`.
- **Los 21 casos son correctos en PHP 8.5.** `ctype_digit('')` es falso, así que `'   '` queda en «Filtrar». `'2.7'` y `-1` también devuelven la etiqueta base. Con el formato «Filtrar, 0 filtros activos», el «0» visible queda como palabra suelta en el nombre accesible, que es lo que exige la regla de axe.
- **`composer install` no falla por arrancar en producción sin `.env`.** `ArranqueDeProduccion::comprobar()` sale antes si no hay `APP_KEY` (`app/Support/Seguridad/ArranqueDeProduccion.php:59-63`). En un worktree, `.git` es un archivo, así que `post-install-cmd` (`composer.json:79-81`) no toca `core.hooksPath`. Si `filament:upgrade` (`composer.json:64`) cambia `public/`, el plan ya obliga a parar y escribir `bloqueo.md`.
- **El CHANGELOG encaja.** `## Sin publicar` está en `CHANGELOG.md:6`, con línea en blanco en `:7` y el siguiente `###` en `:8`. Las comprobaciones con `sed` y `grep -m1 "^### "` funcionan con esa estructura.
- **Los controles de árbol limpio no los rompe el cuaderno de trabajo.** `.superpowers/` está en `.gitignore:54` y `--untracked-files=no` lo ignora.
- **Los greps con `\$action` están bien escapados.** Entre comillas dobles de bash, `\\\$action` llega a la regex como `\$action`, y `-F "\$action->getBadge())"` busca el texto literal.

Tres riesgos que el plan ya acepta y no cambian el resultado:

- **El test no prueba que el proveedor use la clase nueva.** Solo lo vigilan los greps y el E2E de axe en la CI, que queda como aceptación del arquitecto. Está declarado en «Fuera de alcance».
- **`red-team-fuzzer .` revisa todo el repo, no solo el diff.** Un hallazgo previo ajeno a esta rama terminaría en `bloqueo.md`, no en una edición fuera de alcance.
- **El nombre accesible también es el tooltip, y posiblemente el título del modal de filtros.** Eso ya ocurría con el formato anterior.

CRITICA: SIN_OBJECIONES
