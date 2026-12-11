# bloqueo nucleo-caja-r5 (opción B)

Tarea 1: el verde sigue fallando tras 2 correcciones

```
RON_BASE_AISLADA, $base) !== 1) {
  ➜  53▕             throw new \RuntimeException('migrarModulo exige una base de pruebas (sistema_test o sistema_def_<nombre>_test)');
     54▕         }
     55▕ 
     56▕         $codigo = Artisan::call('migrate:fresh', [
     57▕             '--path' => [self::RUTA_MIGRACIONES],

  [33m1   [39m[39;1mtests/Generador/Modulos/Soporte/Arranque.php[39;22m:[39;1m53[39;22m
  [33m2   [39m[39;1mtests/Generador/Modulos/Soporte/MigracionesDelModuloTest.php[39;22m:[39;1m15[39;22m

  [31m────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Generador\Modulos\Soporte\MigracionesDelModuloTest[22m [90m>[39m it borrar un calendario borra sus feriados                                                                                                                                                                                                                                                                            [41;1m RuntimeException [49;22m  
[39;1m  migrarModulo exige una base de pruebas (sistema_test o sistema_def_[39;22m[39;1m<nombre>[39;22m[39;1m_test)[39;22m

  at [32mtests/Generador/Modulos/Soporte/Arranque.php[39m:[32m53[39m
     49▕     public static function migrarModulo(): void
     50▕     {
     51▕         $base = (string) DB::connection()->getDatabaseName();
     52▕         if (preg_match(self::PATRON_BASE_AISLADA, $base) !== 1) {
  ➜  53▕             throw new \RuntimeException('migrarModulo exige una base de pruebas (sistema_test o sistema_def_<nombre>_test)');
     54▕         }
     55▕ 
     56▕         $codigo = Artisan::call('migrate:fresh', [
     57▕             '--path' => [self::RUTA_MIGRACIONES],

  [33m1   [39m[39;1mtests/Generador/Modulos/Soporte/Arranque.php[39;22m:[39;1m53[39;22m
  [33m2   [39m[39;1mtests/Generador/Modulos/Soporte/MigracionesDelModuloTest.php[39;22m:[39;1m15[39;22m

  [31m────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Generador\Modulos\Soporte\MigracionesDelModuloTest[22m [90m>[39m it revierte sin dejar tablas                                                                                                                                                                                                                                                                                          [41;1m RuntimeException [49;22m  
[39;1m  migrarModulo exige una base de pruebas (sistema_test o sistema_def_[39;22m[39;1m<nombre>[39;22m[39;1m_test)[39;22m

  at [32mtests/Generador/Modulos/Soporte/Arranque.php[39m:[32m53[39m
     49▕     public static function migrarModulo(): void
     50▕     {
     51▕         $base = (string) DB::connection()->getDatabaseName();
     52▕         if (preg_match(self::PATRON_BASE_AISLADA, $base) !== 1) {
  ➜  53▕             throw new \RuntimeException('migrarModulo exige una base de pruebas (sistema_test o sistema_def_<nombre>_test)');
     54▕         }
     55▕ 
     56▕         $codigo = Artisan::call('migrate:fresh', [
     57▕             '--path' => [self::RUTA_MIGRACIONES],

  [33m1   [39m[39;1mtests/Generador/Modulos/Soporte/Arranque.php[39;22m:[39;1m53[39;22m
  [33m2   [39m[39;1mtests/Generador/Modulos/Soporte/MigracionesDelModuloTest.php[39;22m:[39;1m15[39;22m

  [31m────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Generador\Modulos\Soporte\MigracionesDelModuloTest[22m [90m>[39m it las migraciones son portables: sin SQL crudo ni enum                                                                                                                                                                                                                                                               [41;1m RuntimeException [49;22m  
[39;1m  migrarModulo exige una base de pruebas (sistema_test o sistema_def_[39;22m[39;1m<nombre>[39;22m[39;1m_test)[39;22m

  at [32mtests/Generador/Modulos/Soporte/Arranque.php[39m:[32m53[39m
     49▕     public static function migrarModulo(): void
     50▕     {
     51▕         $base = (string) DB::connection()->getDatabaseName();
     52▕         if (preg_match(self::PATRON_BASE_AISLADA, $base) !== 1) {
  ➜  53▕             throw new \RuntimeException('migrarModulo exige una base de pruebas (sistema_test o sistema_def_<nombre>_test)');
     54▕         }
     55▕ 
     56▕         $codigo = Artisan::call('migrate:fresh', [
     57▕             '--path' => [self::RUTA_MIGRACIONES],

  [33m1   [39m[39;1mtests/Generador/Modulos/Soporte/Arranque.php[39;22m:[39;1m53[39;22m
  [33m2   [39m[39;1mtests/Generador/Modulos/Soporte/MigracionesDelModuloTest.php[39;22m:[39;1m15[39;22m


  [90mTests:[39m    [31;1m38 failed[39;22m[90m,[39m[39m [39m[33;1m332 warnings[39;22m[90m (727 assertions)[39m
  [90mDuration:[39m [39m20.36s[39m


```
