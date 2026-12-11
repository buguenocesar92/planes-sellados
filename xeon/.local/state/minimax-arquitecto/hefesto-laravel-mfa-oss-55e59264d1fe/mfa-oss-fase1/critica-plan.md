## Crítica del plan `mfa-oss-fase1`

Contrasté el plan con la spec, con `CLEANROOM.md` y con las herramientas en `~/Dev/reports/personal/mfa-oss-cleanroom-tools/`. No edité nada. Encontré 14 objeciones; las tres primeras bloquean el plan.

1. **El plan rompe el procedimiento de sala limpia que el repo deja escrito.** `CLEANROOM.md:62-71` fija lo siguiente:
   - fecha de implementación el 2026-12-10 o después;
   - implementador «Codex o Claude Sonnet headless»;
   - un «git worktree containing only this repository»;
   - sandbox `workspace-write`;
   - red solo desde un «pre-approved mirror» que se registra.

   El plan hace otra cosa: lo construye MiniMax hoy, en el checkout principal, con `bypassPermissions`, red abierta a Packagist (`plan.md:44`) y el original al alcance en `~/Dev/personal/hefesto-laravel-mfa`. Lo único que lo protege es la instrucción de `plan.md:14-17`.
   **Corrección:** elegir una de dos.
   - (a) Ajustar el plan a `CLEANROOM.md`: worktree aislado, sandbox sin lectura de `~/Dev/personal/hefesto-laravel-mfa*`, implementador permitido y fecha ≥ 2026-12-10.
   - (b) Que César enmiende antes `CLEANROOM.md` con una sección fechada que acepte a MiniMax y este entorno.

   Además, agregar una tarea final en la que el arquitecto anote en `CLEANROOM.md` qué implementador se usó, el commit de la spec y el mirror.

2. **El propio plan es un canal sin registrar desde el lado «sucio».** `CLEANROOM.md:51` dice que la spec es la única fuente de requisitos y que las dudas se resuelven con secciones fechadas en la spec. Sin embargo, el plan le entrega al implementador:
   - nombres internos: `Otp\Hotp`, `Otp\Totp::match/step/at`, `Encoding\Base32`, `Encoding\Crockford::normalize/random`;
   - la estructura de carpetas.

   Si el original usaba algún identificador así, el plan lo contamina.
   **Corrección:** antes de sellar, el arquitecto corre `tools/cleanroom/check-contamination.sh <export del original> .` con el plan dentro del árbol. El script no excluye `.superpowers/`, ver `check-contamination.sh:117`. El resultado se registra en `CLEANROOM.md` como artefacto del lado sucio entregado al implementador.

3. **`git commit --only -- <rutas>` falla con archivos nuevos.** Todos los archivos de las tareas 1 a 5 son nuevos y git responde «pathspec … did not match any file(s) known to git». El plan nunca indica `git add` (`plan.md:50`).
   **Corrección:** en cada tarea usar `git add -- <rutas> && git -c core.fsmonitor=false commit --only -m '<msg>' -- <rutas>`.

4. **Tarea 1: la verificación no cubre lo que exige la aceptación.** El `cmp` se aplica a `generic-identifiers.txt` y al `.sh`, pero no al `.bats`, y el modo 755 no se comprueba.
   **Corrección:** añadir `&& cmp tools/cleanroom/tests/check-contamination.bats ~/Dev/reports/personal/mfa-oss-cleanroom-tools/tools/cleanroom/tests/check-contamination.bats && test -x tools/cleanroom/check-contamination.sh && test "$(git ls-files -s tools/cleanroom/check-contamination.sh | cut -c1-6)" = 100755`. La última condición se verifica después del commit.

5. **Tarea 2: `phpunit.xml.dist` y `.gitignore` quedan sin especificar.** El implementador tendría que decidir solo.
   **Corrección:** fijar `phpunit.xml.dist` así:
   - `bootstrap="vendor/autoload.php"`;
   - `cacheDirectory=".phpunit.cache"`;
   - suites `Unit` (`tests/Unit`) y `Feature` (`tests/Feature`);
   - `<source><include><directory>src</directory></include></source>`.

   Fijar el `.gitignore` con exactamente: `/vendor/`, `/composer.lock`, `/.phpunit.cache/`, `/.superpowers/`. Sin el caché acotado, el paso final 7 puede fallar con `git status --porcelain` no vacío.

6. **Tarea 2: `tests/Pest.php` no importa `TestCase` y la tarea no tiene rojo.**
   **Corrección:**
   - escribir el contenido literal: `use Hefesto\TwoFactor\Tests\TestCase; pest()->extend(TestCase::class)->in('Feature');`;
   - añadir `bash "$S/verificar.sh" mfa-oss-fase1 2 --rojo 'vendor/bin/pest tests/Feature/ServiceProviderTest.php'` antes de crear el provider. Requiere `composer.json` y `TestCase` primero.

7. **Tarea 2: el test del provider pasa aunque `extra.laravel.providers` esté mal.** `getPackageProviders()` registra el provider por su cuenta.
   **Corrección:** añadir un test que lea `composer.json` y compruebe `extra.laravel.providers === ['Hefesto\\TwoFactor\\TwoFactorServiceProvider']` y que esa clase exista (`class_exists`).

8. **Tarea 3: el test «ships no messaging channel factor» puede pasar con el código mal.** `plan.md:222` hace `glob(src/*.php)`, que no es recursivo, así que no revisa `src/Otp/` ni `src/Encoding/` de la misma fase.
   **Corrección:** recorrer `src/` con `RecursiveIteratorIterator(new RecursiveDirectoryIterator(...))`, filtrando `*.php`, e incluir `README.md`. Exigir además que haya al menos un archivo, para que el test no pase en vacío.

9. **Tarea 4: hay criterios de aceptación que ningún test comprueba.** Son «rechazado sin cálculo», «recorre siempre la ventana completa», «compara con `hash_equals`» y «`#[\SensitiveParameter]` en `$key` y `$code`» (`plan.md:330-331`).
   **Corrección:**
   - un test con Reflection que verifique el atributo `SensitiveParameter` en `Hotp::generate($key)` y en `Totp::at($key)`/`match($key, $code)`;
   - un grep en verificación: `grep -q hash_equals src/Otp/Totp.php && ! grep -nE '===?\s*\$code|\$code\s*===?' src/Otp/Totp.php`;
   - o bien quitar de la aceptación lo que no se verifique.

10. **Tarea 4: falta validar el constructor de `Totp` y los pasos negativos.**
    - Con `period ≤ 0` hay división por cero.
    - Con `driftSteps < 0` la ventana queda vacía.
    - Con timestamp 0..29 y drift 1, `match` recorre el paso −1, `Hotp::generate` lanza `InvalidArgumentException` y se incumple el contrato `?int`.

    **Corrección:**
    - especificar `InvalidArgumentException` si `period < 1` o `driftSteps < 0` (`digits` lo valida `Hotp`);
    - en `match`, omitir los pasos `< 0`;
    - añadir los tests `new Totp(0)` → throws, `new Totp(30, 6, -1)` → throws, y `(new Totp())->match(RFC_KEY, (new Totp())->at(RFC_KEY, 10), 10, null)` → `0`.

11. **Tarea 5: el comportamiento de `Base32::decode` es ambiguo.** No se dice qué hacer con un `=` en medio, con largos no canónicos (por ejemplo `'A'`, 5 bits) ni con bits sobrantes distintos de cero.
    **Corrección:** fijar que `=` solo se acepta al final, y que un largo sin relleno en {1, 3, 6} mód 8 → `InvalidArgumentException`. Añadir esos casos al dataset de rechazo: `'MZ=XW'`, `'A'`, `'MZXW6Y'`.

12. **Las decisiones de diseño no quedan en el README.** La spec (cabecera, líneas 7-9) pide anotarlas, y el plan toma varias sin registrarlas: T0 = 0, aceptar el primer paso que coincide, dígitos 6..8, Base32 sin relleno por defecto, cadena vacía → `null`.
    **Corrección:** en las tareas 4 y 5, añadir una línea por decisión en «Design decisions» de `README.md`, con su referencia a §17, e incluir `README.md` en las rutas del commit.

13. **Verificación final, paso 7: el recuento exacto de 5 commits es frágil.** Si `revisar` devuelve salida 2 y se hace un commit de corrección, falla aunque todo esté bien.
    **Corrección:** cambiar a `test "$(git rev-list --count 89a8375..HEAD)" -ge 5` y, además, `git log --format=%s 89a8375..HEAD | grep -c '^feat: \|^chore: '` ≥ 5.

14. **Tarea 2: el test de licencias depende de `composer` en el PATH y de la red, sin decirlo.** Si `shell_exec` devuelve `null`, la expectativa `toBeString` falla con un mensaje opaco.
    **Corrección:** indicar en Restricciones que `composer` debe estar en el PATH. Antes de `json_decode`, añadir un `expect($json)->not->toBeEmpty()` con un mensaje explícito («composer licenses no devolvió salida»).

CRITICA: OBJECIONES
