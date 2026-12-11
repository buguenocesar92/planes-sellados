# Bloqueo nucleo-comun-r3, tarea 1: el comando de rojo del plan no prueba la base `252baac6`

## Qué pasó

El rojo prescrito (`verificar.sh nucleo-comun-r3 1 --rojo '…git worktree add … 252baac6 && ln -s "$PWD/vendor" "$d/vendor" …'`)
sale con código distinto de 0, pero **por un error de arranque y no por el caso 2**. El plan lo rechaza explícitamente
(«no por un error de arranque. La salida tiene que mostrar el mensaje del `toBeTrue`»). Bloque registrado en
`verificacion.txt` con `### VERIFICAR fin tarea=1 rojo=1 exit=2`. Salida relevante:

```
FAIL Tmp\tmpxTbDVGgwPe\tests\Generador\Modulos\Comun\ThrowsResuelveClasesDelModuloTest
Error: Call to undefined method Illuminate\Container\Container::basePath()
  at /home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/vendor/laravel/framework/src/Illuminate/Foundation/helpers.php:206
  2 /home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/tests/Generador/Modulos/Comun/Arranque.php:47
```

## Causa exacta

1. `vendor/` symlinkeado: `vendor/composer/autoload_psr4.php` calcula `$baseDir = dirname($vendorDir)` con `__DIR__`,
   que PHP entrega ya resuelto. Así `Tests\\` => `$baseDir/tests` apunta al worktree **r2 (HEAD)**, no al temporal.
   La traza lo prueba: carga `…/hefesto-nucleo-comun-r2/tests/Generador/Modulos/Comun/Arranque.php:47`, que es la
   línea `new ClassLoader(base_path('vendor'))` del arreglo `374228d3`, no la versión de la base.
2. Pest tampoco reconoce el archivo como parte de la suite (namespace `Tmp\tmp…\tests\…`): no aplica el `uses(TestCase)`
   de `tests/Pest.php`, no hay aplicación Laravel y `base_path()` revienta.

Con ese comando el rojo no puede mostrar nunca el mensaje del `toBeTrue`, haga lo que haga el test.

## Evidencia de que el mecanismo SÍ es el real (diagnóstico, no registrado con verificar.sh)

En este mismo worktree: `git checkout 252baac6 -- tests/Generador/Modulos/Comun/Arranque.php`, correr el test, y
`git checkout HEAD -- tests/Generador/Modulos/Comun/Arranque.php` (restaurado; `git status` limpio salvo el test nuevo):

```
FAIL Tests\Generador\Modulos\Comun\ThrowsResuelveClasesDelModuloTest
! it reproduce el registro de Pest: ->throws busca la clase antes del…
⨯ it tras registrarAutoload, una clase del módulo que Pest ya buscó s…
Composer recordó la clase como inexistente: un ->throws() de esta clase pasaría en falso con «Class not found»
Failed asserting that false is true.
  at tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php:25
Tests: 1 failed, 1 warning (1 assertions)
salida=1
```

Conclusión: con el `->skip()` la búsqueda de Pest **sí** ocurre (el caso 1 queda como está en el plan), y el test es
rojo sobre la `Arranque.php` de la base por el mensaje del `toBeTrue`.

## Estado

- Test escrito: `tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php` (sin commitear, sin tracking).
- Verde en HEAD registrado con el comando del plan: `### VERIFICAR fin tarea=1 rojo=0 exit=0`.
- **No commiteé** porque el criterio de rojo del plan no se cumplió con el comando prescrito.

## Qué necesita el arquitecto decidir

Cambiar el comando de rojo por uno que pruebe la `Arranque.php` de la base sin el symlink, por ejemplo:

```bash
bash $S/verificar.sh nucleo-comun-r3 1 --rojo 'bash -c '"'"'git checkout 252baac6 -- tests/Generador/Modulos/Comun/Arranque.php && ~/bin/carga-segura nc3-rojo -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php; r=$?; git checkout HEAD -- tests/Generador/Modulos/Comun/Arranque.php; exit $r'"'"''
```

y retirar el bloque rojo inválido ya registrado (`VERIFICAR-RETIRADO`).
