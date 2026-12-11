# Plan: la imagen de la app con go-jose parchado y el candado de imagen en verde (candados v0.1.1)

Rama: `fix/claude-gojose-app-candados` (desde `origin/develop` eb4d3ab + cherry-pick de 703c1f0 → d8ce687).
Worktree: `/tmp/ai-worktrees/hefesto-scaffold-gojose-app`.

## Diagnóstico

- `Dockerfile:165` (de d8ce687, cherry-pick de 703c1f0 del PR #117) agrega la etapa
  `FROM dunglas/frankenphp:1.13.6-builder-php8.5.13-alpine@sha256:… AS frankenphp-parcheado`, que recompila
  FrankenPHP con go-jose v3 parchado (CVE-2026-116587) y copia el binario a la etapa final.
- `tests/Feature/CandadosDelEcosistemaTest.php:25` registra `Candados::imagenDeProduccion()` de
  `hefesto/laravel-candados`. El lock (`composer.lock:11590-11602`) fija `v0.1.0`, commit
  `4b335847115c40fe088085447afa38752eace0df`, cuyo `src/Candados/ImagenDeProduccion.php:62` exige
  `/^\d+\.\d+\.\d+-php\d+\.\d+/` y rechaza la etiqueta `-builder-`.
  Reproducido (arquitecto, 21-nov):
  `TEST_AISLADO_DB=hefesto-gojose-pruebas-mariadb TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh gojose tests/Feature/CandadosDelEcosistemaTest.php`
  → `1 failed, 2 skipped, 34 passed`; falla «la imagen base de FrankenPHP está fijada a una versión concreta».
- El arreglo del candado YA está publicado: `hefesto-laravel-candados` **v0.1.1** (tag en origin, commit
  `a0f4c93015c3deb19ede1e64935a70f39753134a`, PR #6) acepta `^\d+\.\d+\.\d+-(?:builder-)?php\d+\.\d+`, exige que la
  etapa builder tenga la misma X.Y.Z que una etapa de ejecución, y sus tests ya cubren `latest`, `1`, `1.13`,
  `builder`, `php8.5`, `builder-php8.5-alpine`, `1-builder-…`, `1.13-builder-…` (con y sin digest),
  `1.13.5-builder-alpine` (builder sin php) y `Builder` en mayúsculas. **No hace falta una v0.1.2**: basta subir el lock.
- `composer.json:35` pide `"hefesto/laravel-candados": "^0.1"`: v0.1.1 entra sin tocar composer.json.
  v0.1.1 declara `conflict filament/filament <5.10.1`; el lock trae `filament/filament v5.11.0` (`composer.lock:1853`): sin conflicto.
- `tests/Generador/ElLockDeLosPaquetesHefestoTraeDistTest.php:48` fija candados a `v0.1.0` / `4b33584…`: con el lock
  subido ese test queda rojo; hay que moverlo a `v0.1.1` / `a0f4c93…` (es justamente el candado que impide que el
  commit cambie sin que nadie lo pida: ahora se pide).
- El token de `~/.config/composer/auth.json` NO ve `hefesto-laravel-shared` (API de GitHub responde 404). Para composer
  usar `COMPOSER_AUTH` en el entorno del comando, generado desde `gh auth token --user buguenocesar92`, **sin imprimirlo
  y sin escribirlo en ningún archivo**.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es subir la versión fijada de una dependencia y su candado de versión; un arreglo de causa no es un patrón.

`$S` = `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (ahí está `verificar.sh`).

## Tarea 1: subir hefesto/laravel-candados a v0.1.1 en el lock, y su candado de versión

Archivos: `composer.lock`, `tests/Generador/ElLockDeLosPaquetesHefestoTraeDistTest.php` (solo esos dos).

1. Test primero. En `tests/Generador/ElLockDeLosPaquetesHefestoTraeDistTest.php`, la línea del arreglo `$esperado` queda:
   ```php
   'hefesto/laravel-candados' => ['version' => 'v0.1.1', 'reference' => 'a0f4c93015c3deb19ede1e64935a70f39753134a'],
   ```
   y el comentario del test (líneas 39-43) suma una frase: candados subió a v0.1.1 a propósito, porque v0.1.0 rechaza la
   etapa `-builder-` del Dockerfile que recompila FrankenPHP con go-jose parchado (CVE-2026-116587). shared y ui NO cambian.
   Registrar el rojo:
   `bash $S/verificar.sh gojose-app-candados 1 --rojo './vendor/bin/pest tests/Generador/ElLockDeLosPaquetesHefestoTraeDistTest.php'`
   → falla (el lock aún dice v0.1.0).
2. Subir el lock, SOLO ese paquete (`--minimal-changes` impide mover cualquier otro):
   ```bash
   COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user buguenocesar92)\"}}" \
     composer update hefesto/laravel-candados --minimal-changes --no-scripts --no-interaction --no-progress
   ```
   (`--no-scripts`: los scripts de composer.json —vendor:publish, filament:upgrade— no deben tocar otros archivos ni ver el token; después correr `composer dump-autoload` SIN COMPOSER_AUTH para regenerar el autoload. Con `GH_TOKEN` exportado para la cuenta `buguenocesar92`; nunca `gh auth switch`; nunca imprimir el token).
   El bloque de candados en `composer.lock` debe quedar `version: v0.1.1`, `source.reference` y `dist.reference`
   `a0f4c93015c3deb19ede1e64935a70f39753134a`, `dist.url` `https://api.github.com/repos/buguenocesar92/hefesto-laravel-candados/zipball/a0f4c93015c3deb19ede1e64935a70f39753134a`.
   Si composer deja `dist` fuera o en otra URL, el test de dist lo atrapa: corregir el lock, no el test.
3. Verde y «nada más se movió»:
   - `bash $S/verificar.sh gojose-app-candados 1 './vendor/bin/pest tests/Generador/ElLockDeLosPaquetesHefestoTraeDistTest.php'` → `exit=0`.
   - Nada más se movió (compara la ENTRADA COMPLETA de cada paquete —versión, source, dist, todo—, no solo la versión):
     `bash $S/verificar.sh gojose-app-candados 1 'php -r '"'"'$m=fn($f)=>array_map("json_encode",array_column([...json_decode($f,true)["packages"],...json_decode($f,true)["packages-dev"]],null,"name")); $a=$m(shell_exec("git show HEAD~1:composer.lock")); $b=$m(file_get_contents("composer.lock")); $d=array_keys(array_diff_assoc($a,$b)+array_diff_assoc($b,$a)); sort($d); echo implode(",",$d),"\n"; exit($d===["hefesto/laravel-candados"]?0:1);'"'"''`
     → imprime exactamente `hefesto/laravel-candados` y `exit=0`. Registrar DESPUÉS del commit de la tarea (así `HEAD~1` es el lock anterior).
   - URL exacta del dist (el test de Generador solo exige https y que contenga el commit):
     `bash $S/verificar.sh gojose-app-candados 1 'grep -A12 "\"name\": \"hefesto/laravel-candados\"" composer.lock | grep -qF "\"url\": \"https://api.github.com/repos/buguenocesar92/hefesto-laravel-candados/zipball/a0f4c93015c3deb19ede1e64935a70f39753134a\""'` → `exit=0`.
   - `bash $S/verificar.sh gojose-app-candados 1 'TEST_AISLADO_DB=hefesto-gojose-pruebas-mariadb TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh gojose tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/FrankenphpParcheadoTest.php tests/Feature/HigieneDeDespliegueTest.php'`
     → el último comando sale `exit=0`, 0 `failed` (el candado de imagen ahora pasa con la etapa builder).
     Antes de correr `test-aislado.sh` hay que `composer install` en el worktree (ya hay `vendor/`: tras el update queda al día).
     Los contenedores `hefesto-gojose-pruebas-mariadb` y `hefesto-gojose-pruebas-redis` (red `hefesto-gojose-pruebas`) ya
     corren: NO usar ningún otro contenedor de base y NUNCA los `scaffold-laravel-filament-pwa-*` (son municipales).
4. Commit local: `git commit --only -- composer.lock tests/Generador/ElLockDeLosPaquetesHefestoTraeDistTest.php`
   con mensaje en español, p. ej. «fix(candados): sube hefesto/laravel-candados a v0.1.1 para aceptar la etapa builder de FrankenPHP». Sin `Co-Authored-By`.

Criterios de aceptación: el diff de `composer.lock` toca solo el bloque de `hefesto/laravel-candados` (y como mucho
`plugin-api-version`/hash si composer los reescribe; `content-hash` no debe cambiar porque composer.json no cambia); shared y ui
siguen en `v0.1.0` con su mismo commit; `CandadosDelEcosistemaTest` en verde.

## Tarea 2: verificación integral (sin cambios de código)

Ningún archivo nuevo ni modificado. Si algo sale rojo, NO tocar el Dockerfile ni los tests del PR #117: escribir
`bloqueo.md` con el error literal.

Antes de cada suite: `awk '/MemAvailable/{exit !($2>8000000)}' /proc/meminfo` (≥ 8 GB libres). Una suite a la vez.

- `bash $S/verificar.sh gojose-app-candados final './vendor/bin/pest --testsuite=Generador'` → `exit=0`, 0 failed.
- `bash $S/verificar.sh gojose-app-candados final 'TEST_AISLADO_DB=hefesto-gojose-pruebas-mariadb TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh gojose --testsuite=Unit'` y lo mismo con `--testsuite=Feature` (dos registros) → `exit=0` en ambos, 0 failed.
- `bash $S/verificar.sh gojose-app-candados final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → `exit=0`.
- `bash $S/verificar.sh gojose-app-candados final 'red-team-fuzzer .'` y `bash $S/verificar.sh gojose-app-candados final 'universal-pattern-detector --with-semgrep .'` → `exit=0`.
- Proyecto generado (lo que de verdad nace de `scaffold new`), con COMPOSER_AUTH como en la Tarea 1:
  ```bash
  G=/tmp/ai-worktrees/gen-gojose; rm -rf "$G"; mkdir -p "$G"
  COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user buguenocesar92)\"}}" php bin/scaffold new "Gojose Prueba" "$G" --shared=hefesto --no-up --no-git --no-assets
  ```
  Registrar: `bash $S/verificar.sh gojose-app-candados final 'P=/tmp/ai-worktrees/gen-gojose/gojose-prueba; grep -q "\"version\": \"v0.1.1\"" <(grep -A2 "\"name\": \"hefesto/laravel-candados\"" $P/composer.lock) && test -f $P/vendor/autoload.php && TEST_AISLADO_DB=hefesto-gojose-pruebas-mariadb TEST_AISLADO_IMAGEN=hefesto-php-runtime:local $P/tools/dev/test-aislado.sh gojosegen'`
  → `exit=0`, 0 failed (antes: `1 failed` en `CandadosDelEcosistemaTest`). Si el generado no trae `vendor/`, correr
  `composer -d $P install --no-interaction --no-progress` antes, con el mismo `COMPOSER_AUTH="…$(gh auth token --user buguenocesar92)…"` de arriba en el entorno del comando (nunca impreso ni escrito). El generado no tiene `.git` (`--no-git`): `test-aislado.sh` imprime `fatal: no es un repositorio git` en la línea de `principal=` y SIGUE (la sustitución externa con `dirname` no falla; así se corrió el 21-nov la suite del generado, 841 passed); como usa el `vendor/` propio del generado, ese aviso no afecta. El directorio del slug lo decide el
  generador: si no es `gojose-prueba`, ajustar `P` y dejarlo escrito en `verificacion.txt`.
- Imagen completa de la app con go-jose parchado:
  ```bash
  bash $S/verificar.sh gojose-app-candados final 'COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user buguenocesar92)\"}}" DOCKER_BUILDKIT=1 docker build --secret id=composer_auth,env=COMPOSER_AUTH -t hefesto-scaffold-app:gojose-candados . && docker run --rm --entrypoint sh hefesto-scaffold-app:gojose-candados -c "php -r \"echo PHP_VERSION;\"; echo; frankenphp version; frankenphp build-info | grep go-jose/v3"'
  ```
  → `exit=0`; imprime `8.5.13`, `FrankenPHP v1.13.6 …` y la línea `dep github.com/go-jose/go-jose/v3 v3.0.5 … => github.com/go-jose/go-jose/v3 v3.0.6-0.20261030183946-0e502b87c7aa`
  (o directamente la versión `v3.0.6-0.20261030183946-0e502b87c7aa`). NUNCA `--secret …,src=<archivo>` con un token
  escrito en disco: solo `env=COMPOSER_AUTH`.

## Fuera de alcance

- `hefesto-laravel-candados`: no se toca (v0.1.1 ya resuelve; no hay v0.1.2).
- El Dockerfile, `tests/Feature/FrankenphpParcheadoTest.php`, `tests/Feature/HigieneDeDespliegueTest.php` y `tools/auditar.sh` (vienen de 703c1f0, ya revisados en #117).
- `hefesto/laravel-shared`, `hefesto/laravel-ui` y cualquier otro paquete del lock; `composer.json`.
- La rama `hotfix/cve-2026-126714` y su worktree `/tmp/ai-worktrees/hefesto-scaffold-hotfix-cve126714` (otra sesión).
- Publicar imágenes en GHCR, push, PR, merge o despliegue (lo hace el arquitecto).
- La skill `minimax-con-arquitecto-claude` y cualquier archivo fuera del repo.

PLAN_LISTO
