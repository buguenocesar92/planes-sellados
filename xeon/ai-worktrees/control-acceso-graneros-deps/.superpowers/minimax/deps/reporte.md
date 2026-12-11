# Reporte de construcción — deps (#175, #163, #162)

Rama `bugfix/claude-deps-20261128`, base `7046988`. Todo local: sin push, sin PR, sin CI.

## Qué se hizo

| Tarea | PR | Commit | Archivos |
|---|---|---|---|
| 1 | #175 | `a4d3e7e` | `composer.lock` |
| 1 (assets) | #175 | `87f7d70` | `public/js/filament/**`, `public/css/filament/**` |
| 2 | #163 | `47a49bc` | `package.json`, `package-lock.json` |
| 3 | #162 | `266e6ac` | `e2e/package.json`, `e2e/package-lock.json` |

`composer.json` **no** cambió: el único diff de restricciones que trae el PR #175 es el de
`bezhansalleh/filament-shield` (`~4.2.0` → `~4.3.1`) y el de `muni-graneros/laravel-muni-ui`
(`^0.21` → `^0.23`), y los dos están excluidos por el plan (paso 1: «salvo los de los paquetes
excluidos, que conservan la restricción actual»). Quedan fijos, como manda el plan:

- `bezhansalleh/filament-shield` 4.2.0
- `muni-graneros/laravel-muni-mfa` 1.26.2
- `muni-graneros/laravel-muni-ui` 0.21.0
- `spatie/laravel-permission` 7.4.2

Los 53 paquetes que el PR sube quedan en versión **igual o mayor** que la del PR y ninguno cruza
a otra versión mayor (comprobado contra la lista del plan). `composer audit`: 0 avisos.
Suite Unit: 1 fallo (previo), 16 skipped, 196 passed — sin fallos nuevos frente a develop.

## Decisiones que el plan deja abiertas (tomadas dentro del alcance)

1. **vite queda en 8.3.8 en el lock.** `npm install --package-lock-only` resuelve vite 8.4.0, que
   arrastra `@oxc-project/types` 0.160.0: en 0.x, un salto de menor cuenta como mayor y rompe la
   verificación 4 de la Tarea 2. Se fijó vite en 8.3.8 (`npm install --package-lock-only vite@8.3.8`),
   que deja `package.json` en `^8.3.8`, exactamente como el PR.
2. **Los assets de Filament se versionan enteros.** `artisan filament:assets` con Filament 5.12.0
   publica 23 archivos modificados y 3 nuevos (`forms/components/js-field.js`,
   `schemas/components/js-component.js`, `widgets/components/js-widget.js`); los 3 se commitean
   porque son los que el panel carga en producción.
3. **No hizo falta `.env`.** `artisan filament:assets` arranca sin `.env` (no pide `APP_KEY`); el
   hook que protege los ficheros de entorno impide escribir `.env` en este entorno, así que se
   corrió el comando tal cual, sin fichero de entorno.

## Hallazgo que el plan deja fuera de alcance: PHPStan queda en rojo (4 errores)

Con el lock nuevo (`larastan/larastan` 3.13.0 → 3.15.0, que el punto 4 del plan exige), PHPStan
nivel 8 sin baseline —el paso del CI en `.github/workflows/ci.yml:119`— da **4 errores**:

- `app/Console/Commands/DetectarAnomalias.php:26` — `function.alreadyNarrowedType` y
  `booleanAnd.alwaysFalse` sobre `! is_string($this->option('fecha'))`
- `app/Console/Commands/ReconstruirRollups.php:27` — lo mismo sobre `! is_string($this->option('desde'))`

Causa: larastan 3.15.0 estrecha el tipo de `$this->option()` a `string|null` a partir del PHPDoc de
`$signature`, con lo que el chequeo defensivo `! is_string(...)` queda como «siempre falso».
Comprobado aislando la causa: con el lock nuevo y `larastan/larastan` 3.13.0 (phpstan 2.3.7) PHPStan
da **0 errores** (`/tmp/claude-1000/base-stan.rgbh94`, ya borrado).

El plan no lo cubre y deja el código de la aplicación fuera de alcance, así que no se tocó nada.
Opciones para el arquitecto (la primera es la recomendada):

- **A.** Autorizar en el plan quitar el chequeo redundante en los dos comandos (son 2 líneas; el
  valor llega siempre como `string|null`).
- **B.** Dejar `larastan/larastan` en 3.13.0 (rompe el punto 4 del plan: exige >= 3.15.0).
- **C.** Dejarlo así y aceptar el CI en rojo en este carril.

Está registrado en `verificacion.txt` como `rojo=1 exit=1` (esperado en rojo a la espera de la
decisión), por eso el resto de la batería final sale en verde.

## Lo que reports el escáner de patrones

`universal-pattern-detector --with-semgrep .` sale con **0** (el umbral del plan es 1 = hallazgo
alto), pero con 14 MEDIO y 35 BAJO, todos en `public/js/filament/**`: `innerHTML` con valor no
literal y switches enormes en los archivos minificados que publica Filament. Es código de terceros
publicado tal cual (`artisan filament:assets`): tocarlo rompería el invariante de que los assets
versionados sean los de la versión instalada, y el CI no corre este escáner. Además, semgrep no
analizó 7 de esos archivos por timeout, así que el resultado no cubre todo el alcance.

## Verificación

`verificacion.txt` tiene las 11 verificaciones de las tareas 1-3 y las 8 de la final (PHPStan y
Pint van antes de la batería del plan; el final del archivo es la del plan, completa y en verde).
La compuerta de entrega (`comprobar-entrega.sh`) sale con 0: cada tarea con su bloque verde, los
dos escáneres con salida 0 y nada sin commitear.
