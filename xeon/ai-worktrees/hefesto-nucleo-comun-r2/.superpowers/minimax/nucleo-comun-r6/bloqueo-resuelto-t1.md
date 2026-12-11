# Bloqueo nucleo-comun-r6, Tarea 1: el rojo de control no puede probar la UDF modificada

## Qué pasó

El rojo de control del plan (verificacion.txt, líneas 1-208) sale con `exit=2`, pero por un **error de arranque**, no por casos de la tabla:

```
Call to undefined method Illuminate\Container\Container::basePath()
  at .../hefesto-nucleo-comun-r2/vendor/laravel/framework/src/Illuminate/Foundation/helpers.php:206
  2  /home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/tests/Generador/Modulos/Comun/Arranque.php:48
Tests: 10 failed (0 assertions)
```

Eso incumple el criterio de aceptación («el rojo sale distinto de 0 por casos de la tabla, no por un error de arranque»).

## Causa (comprobada)

- `vendor/composer/autoload_psr4.php`: `$vendorDir = dirname(__DIR__)`, `$baseDir = dirname($vendorDir)` y `'Tests\\' => $baseDir.'/tests'`.
- Con `vendor` como **enlace simbólico**, `__DIR__` resuelve a la ruta real, así que `Tests\Generador\Modulos\Comun\Arranque` se carga desde el worktree PRINCIPAL (la traza lo muestra: `hefesto-nucleo-comun-r2/tests/.../Arranque.php:48`), no desde el temporal. El `sed` sí modifica la copia del temporal, pero esa copia nunca se ejecuta.
- Además Pest nombra la clase del test como `Tmp\tmp…\tests\…` (ruta fuera del proyecto que resuelve el autoload), y el `uses(TestCase)` de `tests/Pest.php` no se aplica: de ahí `Container::basePath()` y 0 aserciones.

No es un problema de la expresión del `sed` (el `grep -q ", 1)"` pasó y se llegó a Pest), así que el único ajuste que el plan permite no lo arregla.

## Lo que sí quedó

- Test escrito tal cual el plan: `tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php` (sin commitear, a la espera de decisión).
- Verde: `exit=0`, 10 casos, 10 aserciones, ninguno saltado (los 10 «warnings» son los avisos de phpdotenv sin `.env`, cosméticos según el plan). verificacion.txt líneas 209-226.
- Pint `--test`: `passed`, `exit=0`. Líneas 227-229.
- La marca roja de las líneas 1-208 es inválida como evidencia; no la toqué (solo anexar).

## Propuesta para el arquitecto (no aplicada)

El rojo necesita que el autoload apunte al temporal. Opciones, en orden de preferencia:

1. Copiar en vez de enlazar y regenerar el autoload sin red: `cp -a vendor "$d/vendor" && (cd "$d" && composer dump-autoload --no-scripts -q)` en lugar de `ln -s`.
2. Mantener el enlace pero aplicar el `sed` en el `Arranque.php` del worktree principal y restaurarlo con `git checkout -- tests/Generador/Modulos/Comun/Arranque.php` en un `trap` (más frágil: toca el árbol de trabajo compartido).

Paro aquí según las reglas del plan.

## Resolución del arquitecto (dev-a3, Opus, 2026-12-03 13:49:51)
Error del plan (el mismo de r3: vendor enlazado carga el Arranque del worktree principal). Rojo de control rehecho al estilo r4: sed en sitio con trap de restauración. 7 de 10 casos fallan por la tabla; Arranque restaurado. Test commiteado en 31e5cb19.
