Revisé el plan contra el código. Encontré 5 objeciones. Lo que el plan afirma se sostiene: los candados están en `tests/Unit/MfaVersion1262Test.php:11-17`, `tests/Unit/MuniUiVersion0222Test.php:17-33` y `tests/Unit/PinDeFilamentShieldTest.php:168-176`; la tabla en `CLAUDE.md:278-283`; el tag `muni-ui-filament` publica exactamente los 3 archivos que compara el paso 5 (`laravel-muni-ui/src/MuniUiServiceProvider.php:40-44`). Ningún paquete fuera de `vendor/filament` llama a `FilamentAsset::register` en los ServiceProviders que se leyeron. Las clases Plugin no se revisaron, así que el riesgo de publicaciones fuera de esos directorios no queda descartado del todo.

La causa del hash queda explicada. El lock de Dependabot tiene `plugin-api-version` `2.9.0` (`composer.lock:17701`). Desde Composer 2.11, el hash incluye `config.policy` (`PinDeFilamentShieldTest.php:96-100`). Por eso `update --lock` con el phar 2.11.3 es lo correcto.

1. **La palabra «cuerpo» en el paso 4 es ambigua y puede borrar líneas necesarias.** Un implementador literal puede reemplazar el cuerpo entero de la closure y perder `$lock` y `$paquete` (`MfaVersion1262Test.php:12-13`, `MuniUiVersion0222Test.php:18-19`). El test fallaría con «undefined variable», o se «arreglaría» de otra forma.
   **Corrección:** «Reemplazar solo la sentencia `expect(...)` (`MfaVersion1262Test.php:15-16` y `MuniUiVersion0222Test.php:21-22`) por la indicada. Las líneas de `$lock` y `$paquete` quedan intactas. En `CLAUDE.md` se conserva el formato `` `vX.Y.Z` `` con la `v` y los backticks.»

2. **Se quita el candado de la referencia (commit) y nada lo reemplaza.** La aserción `source.reference` → `toStartWith('ccd1cd3' / '704b861')` era la defensa contra un tag re-publicado en un repo VCS propio. Los nuevos tests pasan con cualquier commit que lleve el tag `v1.26.x` o `v0.22.x`. Para eso, `version_compare(...)` y el primer test (`:5-9`) ya bastaban.
   **Corrección (elegir una y dejarla escrita en el plan):**
   - (a) Fijar versión y ref nuevas: `toBe('<version del lock en c5ed81f>')` y `toStartWith('<7 primeros caracteres de source.reference en c5ed81f>')`, leídos con `git show c5ed81f:composer.lock | jq`.
   - (b) Si se prefiere la serie para no romper en cada bump, declarar en «Fuera de alcance» que se acepta perder el candado de ref, con su motivo.

3. **La comprobación del lock en el paso 2 no ve cambios de URL.** El diff compara solo `name version reference`. Pero `update --lock` con 2.11.3 sobre un lock 2.9.0 reescribe metadatos, y podría cambiar `source.url` o `dist.url` (por ejemplo, el host desde donde se baja un paquete muni) sin que nada lo note. `PinDeFilamentShieldTest.php:178-183` solo detecta URLs SSH.
   **Corrección:** en ambos lados del `jq` del paso 2, usar `"\\(.name) \\(.version) \\(.source.reference) \\(.source.url) \\(.dist.url)"`.

4. **Ninguna verificación del paso 5 ni de la final dice qué hacer si falla, y el commit tampoco.** El `bloqueo.md` solo está previsto en los pasos 0 a 3. Además, `.githooks/pre-commit` corre gitleaks, Pint (re-agrega con `git add`) y PHPStan sobre lo staged (`.githooks/pre-commit:18-108`). Si el hook rechaza el commit del paso 6, el implementador queda sin instrucción y puede improvisar ediciones.
   **Corrección:** agregar al plan: «Si cualquier verificación del paso 5, el commit del paso 6 (incluido el hook) o una verificación final sale distinto de 0: `$D/bloqueo.md` con la salida y terminar. No editar otros archivos para que pase, y no usar `--no-verify`.»

5. **El `git add` del paso 3 llega a ciegas.** `filament:assets` o `vendor:publish` podrían escribir fuera de los cuatro directorios, o crear archivos extra dentro de `public/vendor/muni-ui`. Eso se descubre recién en la verificación final (líneas 63-64), después de commitear.
   **Corrección:** justo después de los dos comandos del paso 3 y antes del `git add`, agregar una comprobación sin evidencia: `git -c core.fsmonitor= status --porcelain --untracked-files=all | grep -vE '^.. (public/(js|css|fonts)/filament/|public/vendor/muni-ui/(filament\.css|filepond-video\.js|nombre-accesible-select\.js)$)'`. Si imprime algo, `bloqueo.md` con esa salida y terminar.

CRITICA: OBJECIONES
