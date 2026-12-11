# Nota para el arquitecto: PHPStan queda en rojo (no está en las verificaciones del plan)

La Tarea 1 y la batería final del plan se cumplieron. Fuera del plan se corrió PHPStan. El CI lo
ejecuta (`.github/workflows/ci.yml:122`, «Análisis estático (PHPStan nivel 8, sin baseline)»), así
que tal como está se espera el CI en rojo.

- Base 804a25f: 0 errores (comprobado en `/home/cesar/ai-worktrees/rrhh-graneros-audit`, que tiene
  el lock de la base instalado). Con el lock nuevo: **2 errores**, en
  `app/Console/Commands/GeocodeAddresses.php:26` y `app/Console/Commands/ImportarLegado.php:55`
  (`function.alreadyNarrowedType` sobre `is_string($this->argument(...))`).
- Causa: **larastan 3.15.0**. Aislado: con el lock nuevo y `larastan/larastan` 3.13.0 (phpstan
  2.3.7 sin tocar) PHPStan da **0 errores**. No es phpstan 2.3.7 ni el bump de Laravel: el PHPDoc
  de `Command::argument()` es idéntico en la base y en el lock nuevo, y lo que cambia en larastan
  3.15.0 es `ConsoleApplicationResolver`, que ahora además pregunta al Kernel por los comandos
  registrados (y auto-descubiertos) y puede leer su `$signature` — de ahí que el argumento quede
  tipado como `string` y el `is_string()` defensivo pase a «siempre verdadero».
- No se corrigió: el plan exige versiones **iguales o mayores** que las del PR (larastan 3.15.0) y
  deja el código de la aplicación fuera de alcance.

Opciones:

1. (Recomendada) Autorizar en el plan quitar el chequeo redundante en los dos comandos (son 2 líneas:
   el valor de `$this->argument('model')` / `$this->argument('ruta')` llega siempre como `string`).
2. Dejar larastan en 3.13.0 con `--with=larastan/larastan:3.13.0` (se comprobó que da 0 errores;
   contradice el punto 4 del plan, que exige >= la versión del PR).

Aparte: con `--with-dependencies`, varios paquetes `symfony/*` quedaron en **8.2.0** (el PR #128 los
dejaba en 8.1.x, porque su base era más vieja). Es un salto **menor**, no mayor —el número mayor
sigue siendo 8—, así que cumple el punto 4 del plan y pasa `sin-mayores.sh` (62 cambios, 0 saltos
mayores). El PR tampoco lo pedía, pero `--with-dependencies` lo arrastra por el bump de
`laravel/framework` a 13.44.1.

El `vendor/` de este worktree estaba **desfasado respecto del lock de la base** (ya tenía Filament
5.12.0 y Laravel 13.44.1 con el lock en 5.10.2 / 13.42.0): lo corrigió el `composer update` + el
`composer install` del plan. Después de eso `vendor/` y `composer.lock` coinciden paquete por
paquete (0 discrepancias).
