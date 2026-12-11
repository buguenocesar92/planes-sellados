# Reporte esqueleto-construible-r3 — respuesta a revision-4

## Ítem 1: el CI rojo era `composer audit`, ajeno a la rama

- Causa: el job `Pint + PHPStan + audit` (job `149413059441` del run `48619354160`, sobre `7c518598`) falla en
  `composer audit --no-dev --format=plain` (`.github/workflows/ci.yml:104-105`), con seis avisos de
  `laravel/framework` publicados el 2026-12-09 (`<12.76.0|>=13.0.0,<13.46.0`: GHSA-4829-mfp9-g3rr,
  GHSA-mgcq-m6gm-6rf9, GHSA-95r9-r7qm-3h5q, GHSA-584h-q53v-xhgf, GHSA-ghf7-h74p-xxrm, GHSA-fm9p-5jp3-v552).
  La rama tenía `laravel/framework v13.45.0`; su diff solo agrega `ext-pdo_mysql` y el `content-hash`/`platform`.
- Rojo reproducido en local antes de tocar nada (Tarea 1, `--rojo`, exit 1, los seis avisos).
- Corrección: merge de `origin/develop` (`f61ce626`, Laravel 13.46) en el commit `cdd84173`. El lock tomado de
  develop y regenerado con `composer update --lock` con `use-github-api: false` en un `COMPOSER_HOME` temporal
  (`0 installs, 0 updates, 0 removals`); difiere de develop solo en `content-hash` y `platform` (`--numstat`
  `1 0 composer.json` / `3 2 composer.lock`, sin `git@github.com:` en `source.url`).
- Verde local: `composer validate --strict` 0, `composer audit --locked --no-dev` 0, `git status` limpio tras
  `composer install`. La confirmación en GitHub es el `ci-github.sh` de la Tarea final.

## Ítem 2: por qué la Tarea 6 pasó a verde sin cambio de código

Evidencia registrada en `verificacion.txt`, Tarea 2, paso 1:

- `composer --version` → `Composer version 2.11.4 2026-12-09 16:36:26`.
- `/home/cesar/.local/bin/composer` modificado `2026-12-10 15:28:48`; la versión previa quedó como
  `/home/cesar/.local/share/composer/2025-05-13_14-01-37-2.8.9-old.phar` (Composer 2.8.9, `15:28:26`).
- Caché de dist: `hefesto/laravel-ui/d290d448….zip` y `hefesto/laravel-shared/79f41474….zip` con fecha
  `2026-12-10 15:30:31` (además un zip viejo de `laravel-shared` del 2026-12-05).
- Entorno: `COMPOSER_AUTH presente`, `COMPOSER_HOME=sin definir`, `composer` = `/home/cesar/.local/bin/composer`.
- Con el lock y el manifiesto de develop (`f61ce626`, sin nada de esta rama), Composer 2.8.9 dice «The lock file
  is not up to date…» y 2.11.4 dice `./composer.json is valid`: las dos versiones calculan distinto el `content-hash`,
  y el modelo del repo coincide con 2.11.4.

Línea de tiempo de las tres corridas de la Tarea 6 del slug original:

1. Corrida 1 (`verificacion.txt:1186-1213`, «not up to date»): corrió con Composer 2.8.9.
2. 15:28:48: el binario pasa a Composer 2.11.4.
3. Corrida 2 (`:1214-1266`): el lock ya no se queja; la sonda (`composer show --available`) pasa porque lee
   metadatos con las credenciales de git del sistema, pero `install` da 404 al bajar los dist privados.
4. 15:30:31: los zip de los paquetes privados entran a la caché del sistema.
5. Corrida 3 (`:1267-1274`, «4 passed») y commit `7c518598` (15:30:46).

Qué cambió entre corridas: la versión de Composer (2.8.9 → 2.11.4) y la caché de dist. `COMPOSER_HOME` no está
definido y el `composer` del `PATH` es el mismo archivo, reemplazado.

Respuesta en el código (Tarea 2): el candado del lock informa qué Composer lo juzgó (clave `version`; el mensaje
del test dice «desfasado según <versión>») y su docblock declara que el hash coincide con Composer 2.11 y que
2.8.9 lo da por desfasado aunque esté bien. El verde se repitió dos veces en serie, sin tocar nada entre una y
otra: «5 passed» las dos veces, con `--fail-on-skipped`.

Hueco de la sonda (lo cierra la Tarea 3): `show --available` solo leía metadatos, que pasan con las credenciales
de git aunque la descarga del dist dé 404 sin token de Composer. La sonda nueva baja de verdad
`hefesto/laravel-shared` (la versión del lock) con `create-project --prefer-dist` y una caché propia y vacía.
**Límite conocido:** la sonda prueba solo la descarga de `hefesto/laravel-shared`; si el token no alcanzara a
`hefesto/laravel-ui` o `hefesto/laravel-candados`, la instalación real podría servirlos desde la caché del sistema.

## Ítem 3: la suite completa

La corrida local de la suite del slug original falló por falta de MariaDB (`getaddrinfo for db failed`, 812 fallos),
no por el código. En este r3 la suite completa (Pest, PHPStan nivel 8, Playwright, proyecto generado, `CI listo`) la
cubre `ci-github.sh` sobre el HEAD publicado (Tarea final); el ítem 1 se cerró antes, en la Tarea 1.

## Tarea final

- Pint, `red-team-fuzzer .` (0 ALTO, 0 MEDIO) y `universal-pattern-detector --with-semgrep .`: exit 0.
- **Paso 3b imposible tal como está en el plan:** `universal-pattern-detector` acepta una sola ruta posicional
  (`[ruta]`); con dos archivos sale con 2 (`error: unrecognized arguments: tests/Generador/ElProyectoGeneradoArrancaTest.php`),
  así que su bloque en `verificacion.txt` quedó con exit=1. No se rodeó. Diagnóstico fuera de `verificar.sh`, un
  archivo por vez: `ayudas.php` y `ElProyectoGeneradoArrancaTest.php` → «1 archivos analizados», 0 ALTO, 0 MEDIO,
  0 BAJO, exit 0 cada uno. El plan debe reemplazar el comando por uno por archivo.
- Push `7c518598..9b3650c5` a `origin/fix/esqueleto-construible` (pre-push: sin secretos).
- `ci-github.sh` sobre `9b3650c`: 14 checks, 14 verdes (2 skipped de release), `Pint + PHPStan + audit` y
  `CI listo` incluidos. Cierra los ítems 1 y 3 de revision-4.

## r4: re-verificación por el paso 3b del r3 (universal-pattern-detector acepta una sola ruta); sin cambios de código, HEAD 9b3650c5
