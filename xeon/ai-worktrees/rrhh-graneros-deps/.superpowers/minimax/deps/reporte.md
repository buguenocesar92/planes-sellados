# Reporte de construcción — deps (#128)

Rama `bugfix/claude-deps-20261128`, base `804a25f`, worktree `/home/cesar/ai-worktrees/rrhh-graneros-deps`.
Todo local: sin push, sin PR, sin CI (los publica el arquitecto).

## Qué se hizo

| Tarea | PR | Commit | Archivos |
|---|---|---|---|
| 1 | #128 | `ab96d6f` | `composer.lock` |
| 1 (assets) | #128 | `8d752e3` | `public/js/filament/**`, `public/css/filament/**` |

`composer.json` **no** cambió: el único diff de restricciones que trae el PR #128 es el de
`bezhansalleh/filament-shield` (`~4.2.0` → `~4.3.1`) y el de `muni-graneros/laravel-muni-ui`
(`^0.21` → `^0.23`), y los dos están excluidos por el plan (paso 1: «salvo los de los paquetes
excluidos, que conservan la restricción actual»). Todo lo demás que sube el PR ya cabía en las
restricciones vigentes, así que la actualización se resolvió solo por el lock. Quedan fijos, como
manda el plan:

- `bezhansalleh/filament-shield` 4.2.0
- `muni-graneros/laravel-muni-mfa` 1.26.2
- `muni-graneros/laravel-muni-ui` 0.21.0
- `spatie/laravel-permission` 7.4.2

Los 35 paquetes que el PR sube quedan en versión **igual o mayor** que la del PR y ninguno cruza
a otra versión mayor. `composer audit`: 0 avisos. Suite Unit: 20 skipped, 177 passed — la misma
cuenta que la base (177 passed), sin fallos nuevos.

## Decisiones que el plan deja abiertas (tomadas dentro del alcance)

1. **`composer.json` intacto.** Consecuencia de lo anterior, no una decisión aparte: los dos
   cambios de restricción del PR eran los de paquetes excluidos.
2. **Versiones por encima del PR.** `composer update` resolvió a la última disponible dentro de la
   restricción, no a la exacta del PR: `laravel/framework` 13.44.1 (PR: 13.43.0), `laravel/octane`
   2.26.0 (2.25.0), `livewire/livewire` 4.4.10 (4.4.9), `rector/rector` 2.9.2 (2.8.5). El plan lo
   pide así («iguales o mayores») y ninguna cruza de versión mayor.
3. **Symfony 8.1.x → 8.2.0.** Deployed por `--with-dependencies` al subir `laravel/framework` a
   13.44.1 (el PR los dejaba en 8.1.x porque su base era más vieja). Salto **menor**, no mayor: el
   número mayor sigue siendo 8 y `sin-mayores.sh` lo da por bueno (62 cambios, 0 saltos mayores).
4. **Los assets de Filament se versionan enteros.** `artisan filament:assets` con Filament 5.12.0
   publica 23 archivos modificados y 3 nuevos (`forms/components/js-field.js`,
   `schemas/components/js-component.js`, `widgets/components/js-widget.js`); los 3 se commitean
   porque son los que el panel carga en producción.
5. **No hizo falta `.env`.** `artisan filament:assets` arranca sin `.env` (no pide `APP_KEY`), así
   que el comando se corrió tal cual, sin fichero de entorno.
6. **`vendor/` estaba desfasado del lock.** Al empezar, `vendor/` ya tenía Filament 5.12.0 y Laravel
   13.44.1 con el lock de la base en 5.10.2 / 13.42.0 (herencia de una ronda anterior). El
   `composer update` + `composer install` del plan lo dejaron sincronizado: 0 discrepancias entre
   `vendor/composer/installed.json` y `composer.lock`.

## Verificaciones

Las 6 de la Tarea 1 y las 4 del bloque final quedaron en verde, con su código de salida real en
`verificacion.txt`. Se agregó una más, que es el test rojo del TDD: el chequeo de versiones del lock
(35 paquetes ≥ la versión del PR y los 4 excluidos intactos), que salió en rojo (`exit=1`) antes del
`composer update` y en verde después.

| Verificación | Resultado |
|---|---|
| 1. `composer audit` sin avisos | 0 avisos |
| 2. `composer validate` | válido |
| 3. Suite Unit (`comparar-unit.sh`) | 20 skipped, 177 passed, sin fallos nuevos |
| 4. `sin-mayores.sh` sobre `composer.lock` | 62 cambios, 0 saltos mayores |
| 5. `filament:assets` idempotente | sin diferencias en `public/` |
| 6. Solo cambian los archivos permitidos | solo `composer.lock` y `public/{js,css}/filament/**` |
| Chequeo de versiones (TDD) | rojo antes (`exit=1`), verde después |
| Final 1. Suite Unit | verde |
| Final 2. `composer audit` | 0 avisos |
| Final 3. `red-team-fuzzer .` | 0 ALTO, 0 MEDIO (salida 0) |
| Final 4. `universal-pattern-detector --with-semgrep .` | 0 ALTO (salida 0) |

Del `universal-pattern-detector`: los 20 MEDIO y 35 BAJO son de semgrep y de los «olores» sobre
`public/js/filament/**` — assets publicados por Filament, no código de este repo —; los MEDIO
salen con «NO conviene → N/A» en la propia salida de la herramienta.

## Hallazgo que el plan deja fuera de alcance: PHPStan queda en rojo (2 errores)

Con el lock nuevo (`larastan/larastan` 3.13.0 → 3.15.0, que el punto 4 del plan exige), PHPStan
nivel 8 sin baseline —el paso del CI en `.github/workflows/ci.yml:122`— da **2 errores**:

- `app/Console/Commands/GeocodeAddresses.php:26` — `function.alreadyNarrowedType` sobre
  `is_string($this->argument('model'))`
- `app/Console/Commands/ImportarLegado.php:55` — lo mismo sobre `is_string($this->argument('ruta'))`

Causa: larastan 3.15.0. Comprobado aislando la causa: con el lock nuevo y `larastan/larastan` 3.13.0
(phpstan 2.3.7 sin tocar) PHPStan da **0 errores**; y en la base 804a25f da 0 también. Lo que cambia
en larastan 3.15.0 es que su `ConsoleApplicationResolver` ahora pregunta al Kernel por los comandos
registrados, y así puede leer su `$signature` y tipar el argumento como `string`: el chequeo
defensivo `is_string()` pasa a «siempre verdadero».

El plan no lo cubre y deja el código de la aplicación fuera de alcance, así que no se tocó nada.
Se registró la corrida en `verificacion.txt` como rojo esperado. Detalle en `nota-phpstan.md`.
Opciones para el arquitecto (la primera es la recomendada):

- **A.** Autorizar en el plan quitar el chequeo redundante en los dos comandos (son 2 líneas; el
  valor llega siempre como `string`).
- **B.** Dejar larastan en 3.13.0 con `--with=larastan/larastan:3.13.0` (se comprobó que da 0
  errores; contradice el punto 4 del plan, que exige >= la versión del PR).
- **C.** Aceptar el CI en rojo y resolverlo en un carril aparte.

## Fuera de alcance

Push, PR y CI. Cerrar o comentar los PR de dependabot. Saltos de versión mayor. La suite Feature y
las que piden MariaDB: las corre el CI.
