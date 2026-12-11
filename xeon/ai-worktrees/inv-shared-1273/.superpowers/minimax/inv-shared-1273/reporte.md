# inv-shared-1273 — informe del constructor

## Qué se implementó

**Tarea 1 (única del plan).** En `tests/Feature/RepositoriosDeComposerTest.php:55`, la referencia fija de
`muni-graneros/laravel-muni-shared` pasó de `31e24dc8b33207633db6e71a267867f19de90c30` (1.27.1) a
`74015fca8046e44b7b98382aa74bef1d9560f146` (1.27.3), que es la que baja ahora el `composer.lock`.
Nada más se tocó: el diff contra `graneros/develop` son `composer.json`, `composer.lock` y el test, y nada más
(verificado con `diff` sobre `git diff --name-only`, exit 0).

Commit local: `4a42e60` — «Fija la referencia de laravel-muni-shared 1.27.3 en el test de repositorios».
El bump de `composer.json`/`composer.lock` venía del commit `1cfc6b3` del arquitecto.

## Evidencia (todo en `verificacion.txt`, con su código de salida real)

| Verificación | Salida |
|---|---|
| Tarea 1, rojo (previo al cambio) | exit 1 — fallaba «composer.lock baja los cuatro paquetes…» con `-31e24dc8…` `+74015fca…` |
| Tarea 1, verde | exit 0 — 5 tests, 110 aserciones, sin fallos ni omitidos |
| Final: alcance del diff vs `graneros/develop` | exit 0 — solo los tres archivos esperados |
| Final: `red-team-fuzzer .` | exit 0 — 0 ALTO, 0 MEDIO |
| Final: `universal-pattern-detector --with-semgrep .` | exit 0 — 0 ALTO, 0 MEDIO, 0 BAJO |
| Final: `./vendor/bin/pint --test tests/Feature/RepositoriosDeComposerTest.php` | exit 0 — `passed` |
| Final: `ci-github.sh` | exit 3 — el commit no está publicado (ver «Pendiente») |

## Nota de entorno (no es un defecto de la rama)

El host tiene **Composer 2.8.9** y el CI fija **2.11.3** (`.github/workflows/ci.yml`, paso «Versión de Composer»).
Composer calcula el `content-hash` del lock con algoritmos distintos en una y otra versión, así que en local
`composer validate --strict` responde «the lock file is not up to date» y el test «el lock sigue al día con
composer.json» sale rojo aunque el lock esté al día de verdad.

Para reproducir el entorno del CI se usó el shim canónico de la ronda hermana:
`env PATH="/home/cesar/ai-worktrees/.herramientas/composer-2.11.3:$PATH"`. Con él, `composer validate
--no-check-publish --no-check-all --strict` responde «./composer.json is valid» (exit 0) y el archivo de tests
sale entero en verde. **Sin ese shim, la mitad de los tests de ese archivo quedarían en rojo por la versión de
Composer, no por la rama.**

Los `warning` que aparecen en la salida de Pest son de `file_get_contents(.../.env)`: este worktree no tiene `.env`
(el CI lo crea con `cp .env.example .env`). No son fallos.

## Pendiente: CI en GitHub

`ci-github.sh` sale con **3**: el commit `4a42e60` no existe todavía en `Graneros-Municipalidad/inventario-graneros`,
porque la rama `bugfix/claude-shared-1273-20261204` no está publicada.

Las «Reglas del constructor» del plan prohíben el push, y la publicación de la rama corresponde al paso posterior a la
revisión. Publicada la rama, el CI corre sobre el commit (`workflow_dispatch` o PR hacia `develop`, que es lo que
dispara el workflow) y ese paso queda entonces cubierto.

## Fuera de alcance respetado

No se tocó `laravel-muni-ui` (0.24 depende de publicar MFA), ni ningún otro paquete, ni Docker, ni `CARGO_MAX*`,
ni el plan.
