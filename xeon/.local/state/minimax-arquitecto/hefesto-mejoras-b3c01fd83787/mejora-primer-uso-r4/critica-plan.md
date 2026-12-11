El plan es ejecutable en lo esencial. Comprobé contra el código lo que se puede leer en `bd31624e`; lo que vive solo en develop (`f61ce626`) no lo pude abrir sin git. Hay huecos que llevarían al implementador a un `bloqueo.md` innecesario o dejarían sin vigilar la zona sensible:

1. **Tarea 3, paso 3: el diff de `toBe` lleva los índices y el bloqueo saltaría aunque todo esté bien.** El test hace `expect(exclusionesDelNeon())->toBe($permitidas)` (`tests/Generador/PhpstanSinSilenciosNuevosTest.php:86`), y las dos listas pasan por `sort()` (`:60`, `:84`). PHPUnit muestra cada elemento como `N => '…'`. Las tres rutas de `presets/modulos/` (`phpstan.neon:103-104,114`) quedan ordenadas antes de `presets/rust-wasm/archivos/config`. Esa ruta pasa entonces del índice 6 al 9 y aparece como `-    6 => …` y `+    9 => …`. Leída al pie de la letra, la regla «alguna línea solo en `-` → `bloqueo.md`» se dispara siempre.
   **Corrección:** comparar solo las rutas, sin el índice. Por ejemplo, `sed -nE "s/^([-+]) +[0-9]+ => '(.*)',?$/\1\2/p"` sobre la salida del rojo, y después ver qué rutas están solo en `-` y cuáles solo en `+`. Cambiar también `grep -n -B3 '<ruta>' phpstan.neon` por `grep -nF -B3 -- '<ruta>' phpstan.neon`, porque las rutas llevan `*`, `(` y `?`.

2. **Zona sensible: nada comprueba que el Resource de tokens quede igual a develop fuera del bloque en conflicto.** Hoy `table()` revoca sin ningún `authorize` (`app/Filament/Resources/HeadlessApiTokenResource.php:99-112`). Si develop protege `revoke` o agrega `can*()` junto a la policy, solo la segunda verificación de la Tarea 1 lo cubre, y únicamente para `canViewAny`, `view_any_user` y `form()`. La sexta solo cuenta etiquetas `__('tokens.`.
   **Corrección:** agregar una verificación como la quinta (la de `ListHeadlessApiTokens.php`), pero sobre el Resource:
   - `test "$(git diff f61ce626… HEAD -- app/Filament/Resources/HeadlessApiTokenResource.php | grep -E '^[-+][^-+]' | grep -vE "__\(.tokens\.|^-.*(->label\(|->title\(|->placeholder\()" | grep -c .)" = 0`
   - y además `diff <(git show f61ce626…:<F> | grep -E 'authorize|->can\(|function can') <(grep -E 'authorize|->can\(|function can' <F>)` vacío.
   
   Hacer lo mismo con `StepsRelationManager.php`, con `grep -E 'regex|validationMessages|PATRON_PRE_ACCION'`: hoy solo se comprueba `->regex(` y no `validationMessages`.

3. **Tarea 1, `tests/Pest.php`: «los tres `use`» no cuadra con el archivo.** HEAD ya tiene dos `use` (`tests/Pest.php:3-4`: `ArranqueConciliacion` y `Tests\TestCase`), y develop suma dos más.
   **Corrección:** «la unión sin duplicados de todos los `use` de los dos lados, incluido `Tests\TestCase`, en orden alfabético por FQCN». Agregar a la segunda verificación de la Tarea 1: `test "$(grep -c '^use ' tests/Pest.php)" = 4 && grep -q 'use Tests\\TestCase;' tests/Pest.php && grep -q ArranqueConciliacion tests/Pest.php && grep -q 'Filesystem\\Filesystem;' tests/Pest.php && grep -q 'ExecutableFinder;' tests/Pest.php`.

4. **Tarea 3, paso 1: faltan dos ramas.**
   - (a) Si después del merge la línea de Mailpit ya no tiene el patrón (0 coincidencias), el plan manda `bloqueo.md` aunque no haya nada que arreglar.
   - (b) Si el rojo de `NingunCandadoUsaToContainConMensajeTest` informa sitios distintos de `MailpitEnDesarrolloTest.php:79`, no dice qué hacer. Ese test recorre todo `tests/` (`NingunCandadoUsaToContainConMensajeTest.php:161-171`).
   
   **Corrección:** copiar a `reporte.md` la lista `$reporte` del rojo.
   - Si es exactamente `Nucleo/MailpitEnDesarrolloTest.php:79`, aplicar el paso.
   - Si está vacía y el grep da 0, el paso no se aplica y se anota.
   - En cualquier otro caso, `bloqueo.md`.

5. **Tarea final: no dice qué hacer si `red-team-fuzzer` sale 1 por un archivo de las Tareas 2-4.** Por ejemplo, la cadena `'Duplicate entry rosa@ferreteria.cl hash='` que se escribe en `tests/Feature/InstalarTest.php`. «Fuera de alcance» solo cubre hallazgos en código de develop o de otros slugs.
   **Corrección:** «salida 1 con hallazgo en un archivo de las Tareas 2-4: si es una cadena simulada de test, `bloqueo.md` con la salida literal, sin suprimir ni cambiar el test; si es un defecto real, corregirlo en un commit `--only` y repetir el mismo comando».

6. **Tarea final, Pint fuera de `carga-segura`.** `./vendor/bin/pint --format agent $F` corre sin el envoltorio que el plan exige para el resto de los procesos locales.
   **Corrección:** `XDEBUG_MODE=off ~/bin/carga-segura mejoras-r4-pint -- ./vendor/bin/pint --format agent $F && git diff --exit-code -- $F`.

CRITICA: OBJECIONES
