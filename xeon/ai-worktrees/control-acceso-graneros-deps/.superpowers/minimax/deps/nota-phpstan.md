# Nota para el arquitecto: PHPStan queda en rojo (no está en las verificaciones del plan)

Las 3 tareas y la batería final del plan se cumplieron. Fuera del plan se corrió PHPStan. El CI lo ejecuta
(`.github/workflows/ci.yml:119`), así que tal como está se espera el CI en rojo.

- Base 7046988: 0 errores. Con el lock nuevo: 4 errores, en
  `app/Console/Commands/DetectarAnomalias.php:26` y `app/Console/Commands/ReconstruirRollups.php:27`
  (`function.alreadyNarrowedType` y `booleanAnd.alwaysFalse` sobre `! is_string(...)` de una opción).
- Causa: larastan 3.15.0. En un directorio temporal, el lock nuevo con larastan 3.13.0 da 0 errores.
  Fijar Symfony en 8.1 no cambia el resultado.
- No se corrigió: el plan exige versiones >= las del PR (larastan 3.15.0) y deja el código de la aplicación fuera
  de alcance.

Opciones:
1. (Recomendada) Autorizar en el plan quitar el chequeo redundante en los dos comandos.
2. Dejar larastan en 3.13.0 con `--with=larastan/larastan:3.13.0` (no se probó 3.14).

Aparte: con `--with-dependencies`, varios paquetes `symfony/*` quedaron en 8.2.0 (el PR pedía 8.1.x). Es un salto
menor, no mayor, y cumple el plan.

Quedó sin borrar el directorio temporal `/tmp/claude-1000/base-stan.rgbh94` (se denegó el comando que lo borraba).
