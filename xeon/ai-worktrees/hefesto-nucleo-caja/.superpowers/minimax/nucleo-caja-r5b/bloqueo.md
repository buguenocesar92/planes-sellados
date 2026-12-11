# bloqueo nucleo-caja-r5b (opción B)

Tarea 1: el rojo no falló como el plan espera

```
                                                                                                                                                                                           [39m [90m0.17s[39m  

  [39;41;1m FAIL [39;49;22m[39m Tests\Generador\Modulos\Requerimientos\AutoloadDelModuloTest[39m
  [31;1m⨯[39;22m[90m [39m[90mit las clases del modulo cargan aunque se hayan consultado antes de registrar el autoload[39m[90m                                                                                                                                                                                                                                                                                                           [39m [90m0.03s[39m  
  [31m────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Generador\Modulos\Comun\ArranqueNoDesplazaAComposerTest[22m [90m>[39m it tras registrarAutoload, el cargador de vendor sigue siendo el de Composer y resuelve vendor y App                                                                                                                                                                                                                                 
[39;1m  Expecting false not to be false 'el cargador de vendor no encu…módulo'.[39;22m

  at [32mtests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php[39m:[32m25[39m
     21▕ 
     22▕     $cargador = ClassLoader::getRegisteredLoaders()[base_path('vendor')] ?? null;
     23▕ 
     24▕     expect($cargador)->not->toBeNull('no hay cargador registrado con la clave de vendor')
  ➜  25▕         ->and($cargador->findFile(Application::class))->not->toBeFalse('el cargador de vendor no encuentra Illuminate: lo reemplazó el del módulo')
     26▕         ->and($cargador->findFile(AppServiceProvider::class))->not->toBeFalse('el cargador de vendor no resuelve App\\');
     27▕ });
     28▕ 
     29▕ it('el cargador del módulo queda antes que el de Composer en la pila de spl_autoload y resuelve sus clases', function () {

  [33m1   [39m[39;1mtests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php[39;22m:[39;1m25[39;22m

  [31m────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Generador\Modulos\Comun\ArranqueNoDesplazaAComposerTest[22m [90m>[39m it ningún archivo de tests crea un ClassLoader con vendorDir                                                                                                                                                                                                                                                                         
[39;1m  Failed asserting that two arrays are identical.
  [39;22m[31m-Array &0 [][39m[39;1m
  [39;22m[32m+Array &0 [[39m[39;1m
  [39;22m[32m+    0 => 'Generador/Modulos/Caja/Arranque.php',[39m[39;1m
  [39;22m[32m+][39m[39;1m
  [39;22m

  at [32mtests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php[39m:[32m62[39m
     58▕         ->filter(fn ($f) => $f->getExtension() === 'php' && $ofende($f->getContents()))
     59▕         ->map(fn ($f) => $f->getRelativePathname())
     60▕         ->values()->all();
     61▕ 
  ➜  62▕     expect($ofensores)->toBe([]);
     63▕ });
     64▕

  [33m1   [39m[39;1mtests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php[39;22m:[39;1m62[39;22m

  [31m────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Generador\Modulos\Requerimientos\AutoloadDelModuloTest[22m [90m>[39m it las clases del modulo cargan aunque se hayan consultado antes de registrar el autoload                                                                                                                                                                                                                                             
[39;1m  Failed asserting that false is of type string.[39;22m

  at [32mtests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php[39m:[32m25[39m
     21▕ 
     22▕     expect(class_exists(TenantNoResuelto::class))->toBeTrue()
     23▕         ->and(class_exists(YaSellado::class))->toBeTrue()
     24▕         ->and(array_key_first($registrados))->toBe($vendor)
  ➜  25▕         ->and(($registrados[$vendor] ?? null)?->findFile(Application::class))->toBeString()
     26▕         ->and(collect($registrados)->contains(
     27▕             fn (ClassLoader $loader): bool => $loader->findFile(TenantNoResuelto::class) !== false
     28▕         ))->toBeFalse();
     29▕ });

  [33m1   [39m[39;1mtests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php[39;22m:[39;1m25[39;22m


  [90mTests:[39m    [31;1m3 failed[39;22m[90m,[39m[39m [39m[33;1m92 warnings[39;22m[90m (282 assertions)[39m
  [90mDuration:[39m [39m7.73s[39m

el rojo no falla por el defecto esperado

```
