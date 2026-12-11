Revisé el plan contra el código. En general está bien armado: las rutas, las líneas citadas (`composer.json:27`, `CLAUDE.md:439`, `CHANGELOG.md:11-12`, `ComposerLockDeReleaseTest.php:34-40` y `:58`), los scripts `carga-segura` y `composer-muni.sh` y la semántica de `verificar.sh` (`bash -c` en la raíz y `--rojo`) existen y coinciden con lo que describe. `public/vendor/muni-ui` no está en `.gitignore` y `bootstrap/cache` tiene su propio `.gitignore`, así que `git status` puede quedar limpio. Aun así hay puntos que un implementador sin criterio propio no puede resolver bien.

## Objeciones

1. **El texto de `CHANGELOG.md` no está escrito literalmente (paso 6).** El plan pide «una sección corta» y enumera ideas, como «borde en `@layer components`», que ningún test ni paso del plan comprueba en el CSS publicado. El implementador tendría que redactar y además afirmar cosas que no verificó.
   **Corrección:** poner el bloque Markdown exacto que se inserta entre `CHANGELOG.md:11` y `:12`, por ejemplo:
   ```
   ### laravel-muni-ui 0.24.0 (2026-12-06)

   - `composer.json` pasa de `^0.19` a `^0.24` (instalada la 0.24.0): en 0.x el caret no cruza el minor y la serie 0.19 no recibía los cambios.
   - Tema del panel (`public/vendor/muni-ui/filament.css`, `filepond-video.js`, `nombre-accesible-select.js`) e imágenes (`logo-graneros.png`) republicados con `vendor:publish --tag=muni-ui-filament --tag=muni-ui-images`.
   - El texto de ayuda del alta ARCOP no cambia: 0.24 sigue leyendo `BuscadorDePersonas::comoSeBusca()` por la rama de transición, que se retira en 0.25.0.
   ```
   O bien quitar «borde en `@layer components`» o agregar su marca al dataset del último caso del test.

2. **Hay assets de muni-ui que ningún test local revisa.** El test solo cubre lo que publican los tags `muni-ui-filament` e `muni-ui-images`. Si la 0.24 agrega un render hook que pide un archivo de otro tag o de otra ruta (fuentes, otro JS), solo lo detecta `tests/Feature/AssetsDelPanelPublicadosTest.php:15-31`, que corre en el CI. Además ese test solo mira `.css` y `.js` (`:21`), no imágenes.
   El plan asegura que leyó el provider en las líneas `:30-32` y `:40-44`, pero no dice que esas sean todas las llamadas a `publishes()`. Hoy `public/vendor/muni-ui/` tiene solo los tres archivos, sin `logo-graneros.png`, así que una ruta nueva pasaría inadvertida en local.
   **Corrección:** agregar a `MuniUi024Test.php` este caso, que no depende de cuántos tags haya:
   ```php
   it('todo destino public_path de muni-ui en el provider existe publicado', function (): void {
       $base = dirname(__DIR__, 2);
       $proveedor = (string) file_get_contents("$base/vendor/muni-graneros/laravel-muni-ui/src/MuniUiServiceProvider.php");
       preg_match_all("#public_path\('(vendor/muni-ui[^']*)'\)#", $proveedor, $destinos);
       expect($destinos[1])->not->toBeEmpty();
       foreach (array_unique($destinos[1]) as $destino) {
           expect(file_exists("$base/public/$destino"))->toBeTrue("public/$destino no se publicó");
       }
   });
   ```
   Si algún destino pertenece a un tag que no es `muni-ui-filament` ni `muni-ui-images`, el paso 3 debe terminar en `bloqueo.md`, sin publicar otros tags por iniciativa propia.

3. **El caso de las imágenes da por hecho un destino que el plan no cita.** El caso «cada imagen que publica el tag muni-ui-images» espera que `resources/images/*` quede plano en `public/vendor/muni-ui/<imagen>`. El plan cita `:30-32` del provider pero no transcribe el destino (`public_path('vendor/muni-ui')` o `public_path('vendor/muni-ui/images')`). Si fuera el segundo, el paso 3 publica bien, el test falla y el implementador termina en un `bloqueo.md` evitable.
   **Corrección:** citar en el diagnóstico la línea literal de `publishes([...], 'muni-ui-images')` en v0.24.0, con su destino, y usar esa ruta en el test.

4. **El comentario y el nombre del último caso no coinciden con su dataset.** Se llama «el tema publicado trae lo de 0.20 a 0.22», pero el diagnóstico (líneas 26-27) también exige republicar por 0.22.4 y ninguna marca la representa. Como el caso de md5 ya garantiza que la copia es idéntica, esto no deja pasar un bug, pero el nombre engaña.
   **Corrección:** agregar una marca de 0.22.4 verificada en `muni-ui-filament.css@v0.24.0` que falte en la copia actual, o renombrar el caso a «el tema publicado trae marcas de 0.20 a 0.22.2».

5. **El arranque de `artisan` en el host no tiene una prueba previa con salida clara (pasos 2 y 3).** `package:discover` y `vendor:publish` arrancan todos los providers con `APP_ENV=testing`, que carga `.env.testing` si existe. Si un provider (Shield, Pennant, muni-mfa) toca la base durante el arranque, el comando falla en el host, donde `DB_HOST=db` no resuelve (memoria «Pest corre en el contenedor»). El `bloqueo.md` cubre ese caso, pero tarde: el lock y `composer.json` ya quedaron modificados sin commitear.
   **Corrección:** en la preparación, después del `install`, agregar la línea base sin evidencia `~/bin/carga-segura publicar-dispositivos -- env APP_ENV=testing php artisan package:discover`. Si sale distinto de 0, `bloqueo.md` y terminar antes del paso 1.

No veo riesgos de seguridad (inyección, IDOR, SSRF ni secretos) en el plan: el token de Composer va solo por `composer-muni.sh` y nunca se imprime. Sí recomiendo que, antes del merge, el arquitecto confirme en el CI que la 0.24 no inyecta `<style>` ni `<script>` en línea sin nonce. Eso chocaría con la CSP de `spatie/laravel-csp`, y solo lo detectan los E2E del CI.

CRITICA: OBJECIONES
