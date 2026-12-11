## Datos de cliente: no

# Revisión de código de solo lectura: commit 8c5119a9 (nucleo-comun-r8), por Codex

Esto NO es un plan: es una REVISIÓN DE CÓDIGO. Revisa el diff `31e5cb19..8c5119a9` de este repositorio (puedes leer el código con git y los archivos), contra la evidencia de nucleo-comun-r8c que va abajo. Objetivo del cambio: el cargador de clases del módulo comun en los tests (`tests/Generador/Modulos/Comun/Arranque.php`) se creaba con `new ClassLoader(base_path('vendor'))` y `register(true)`, y eso reemplazaba al cargador de Composer en `ClassLoader::getRegisteredLoaders()` (`vendor/composer/ClassLoader.php:395-396`). El arreglo lo crea sin vendorDir y añade `ArranqueNoDesplazaAComposerTest.php` con 3 casos.

Busca defectos reales: el arreglo no corrige la causa, los tests pasan en falso o no detectan la regresión, riesgos de seguridad, efectos sobre otros tests del módulo, problemas de estilo que rompan pint o PHPStan nivel 8. No objetes gustos. Para cada objeción: qué, dónde (archivo:línea), por qué y la corrección. Si no hay objeciones reales, apruébalo.

## Diff 31e5cb19..8c5119a9

```diff
diff --git a/tests/Generador/Modulos/Comun/Arranque.php b/tests/Generador/Modulos/Comun/Arranque.php
index 755f705c..284c41e0 100644
--- a/tests/Generador/Modulos/Comun/Arranque.php
+++ b/tests/Generador/Modulos/Comun/Arranque.php
@@ -45,7 +45,10 @@ final class Arranque
         // y Composer recuerda esa clase como inexistente para siempre. Con su
         // cargador, la clase del módulo seguía sin encontrarse y el test pasaba en
         // verde por el mensaje del `Error` «Class "…" not found».
-        $loader = new ClassLoader(base_path('vendor'));
+        // Sin `vendorDir`: con él, `register(true)` reemplaza al cargador de
+        // Composer en `getRegisteredLoaders()` y de ahí desaparecen `Illuminate`
+        // y `App\`.
+        $loader = new ClassLoader;
         $loader->addPsr4('Hefesto\\Modulos\\Comun\\', base_path(self::RUTA_MODULO.'/src/'));
         foreach (self::PAQUETES_NUCLEO as $paquete) {
             $loader->addPsr4('Hefesto\\'.$paquete.'\\', base_path('packages/hefesto-php/src/'.$paquete.'/'));
diff --git a/tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php b/tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php
new file mode 100644
index 00000000..a4d806fc
--- /dev/null
+++ b/tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php
@@ -0,0 +1,63 @@
+<?php
+
+declare(strict_types=1);
+
+use App\Providers\AppServiceProvider;
+use Composer\Autoload\ClassLoader;
+use Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto;
+use Illuminate\Foundation\Application;
+use Illuminate\Support\Facades\File;
+use Tests\Generador\Modulos\Comun\Arranque;
+
+/*
+ * El cargador que registra `Arranque` para el módulo no puede reemplazar al de
+ * Composer en `ClassLoader::getRegisteredLoaders()`: esa lista es la que usa
+ * `Application` para encontrar `Illuminate\Foundation\Application` y `App\`, y
+ * con ella se pierden las clases del framework y las de la aplicación.
+ */
+
+it('tras registrarAutoload, el cargador de vendor sigue siendo el de Composer y resuelve vendor y App', function () {
+    Arranque::registrarAutoload();
+
+    $cargador = ClassLoader::getRegisteredLoaders()[base_path('vendor')] ?? null;
+
+    expect($cargador)->not->toBeNull('no hay cargador registrado con la clave de vendor')
+        ->and($cargador->findFile(Application::class))->not->toBeFalse('el cargador de vendor no encuentra Illuminate: lo reemplazó el del módulo')
+        ->and($cargador->findFile(AppServiceProvider::class))->not->toBeFalse('el cargador de vendor no resuelve App\\');
+});
+
+it('el cargador del módulo queda antes que el de Composer en la pila de spl_autoload y resuelve sus clases', function () {
+    Arranque::registrarAutoload();
+
+    $pila = spl_autoload_functions();
+    $posicion = fn (callable $es) => collect($pila)
+        ->search(fn ($f) => is_array($f) && $f[0] instanceof ClassLoader && $es($f[0]));
+    $modulo = $posicion(fn (ClassLoader $l) => array_key_exists('Hefesto\\Modulos\\Comun\\', $l->getPrefixesPsr4()));
+    $composer = $posicion(fn (ClassLoader $l) => $l->findFile(Application::class) !== false);
+
+    expect($modulo)->not->toBeFalse('no hay cargador con el PSR-4 del módulo')
+        ->and($composer)->not->toBeFalse('no hay cargador que encuentre Illuminate')
+        ->and($modulo)->toBeLessThan($composer, 'el cargador del módulo ya no está antepuesto: vuelve el falso verde de ->throws (r4)')
+        ->and(class_exists(TenantNoResuelto::class))->toBeTrue();
+});
+
+it('ningún archivo de tests crea un ClassLoader con vendorDir', function () {
+    $sinComentarios = fn (string $php) => collect(PhpToken::tokenize($php))
+        ->reject(fn (PhpToken $t) => $t->is([T_COMMENT, T_DOC_COMMENT]))
+        ->map(fn (PhpToken $t) => $t->text)->implode('');
+    $ofende = function (string $php) use ($sinComentarios): bool {
+        $codigo = $sinComentarios($php);
+        $nombres = ['(\\\\?Composer\\\\Autoload\\\\)?ClassLoader'];
+        if (preg_match_all('/use\s+\\\\?Composer\\\\Autoload\\\\ClassLoader\s+as\s+(\w+)\s*;/i', $codigo, $m)) {
+            array_push($nombres, ...$m[1]);
+        }
+
+        return preg_match('/new\s+('.implode('|', $nombres).')\s*\(\s*[^)\s]/', $codigo) === 1;
+    };
+    $ofensores = collect(File::allFiles(base_path('tests')))
+        ->filter(fn ($f) => $f->getExtension() === 'php' && $ofende($f->getContents()))
+        ->map(fn ($f) => $f->getRelativePathname())
+        ->values()->all();
+
+    expect($ofensores)->toBe([]);
+});
```

## Evidencia de nucleo-comun-r8c (verificacion.txt, sha256 4bb8befc2e754d59ae8dbbfa353b7b8a798ff49ac575d031972aba142176c9f7); las corrió un script determinista, no un modelo

```text
### VERIFICAR inicio tarea=1 rojo=0 cmd=test "$(git config --get core.hooksPath)" = .githooks && test -x .githooks/pre-commit && test -n "${APP_KEY:-}" && test -z "$(git status --short)" && git merge-base --is-ancestor 8c5119a9 HE
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=1 rojo=1 cmd=F=tests/Generador/Modulos/Comun/Arranque.php; git diff --quiet HEAD -- $F || { echo "Arranque.php tiene cambios sin commitear: no se muta"; exit 0; }; trap "git checkout HEAD -- $F" EXIT; se
  ⨯ it tras registrarAutoload, el cargador de vendor sigue siendo el de Composer y resuelve vendor y App                                                                                                                              
  ! it el cargador del módulo queda antes que el de Composer en la pila de spl_autoload y resuelve sus clases → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or direc
  ⨯ it ningún archivo de tests crea un ClassLoader con vendorDir                                                                                                                                                                      
  Tests:    2 failed, 1 warning (7 assertions)
### VERIFICAR fin tarea=1 rojo=1 exit=1
### VERIFICAR inicio tarea=1 rojo=0 cmd=git diff --quiet HEAD -- tests/Generador/Modulos/Comun/Arranque.php
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=1 rojo=0 cmd=COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc8c-verde -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php --fail-on-skip
  ! it tras registrarAutoload, el cargador de vendor sigue siendo el de Composer y resuelve vendor y App → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory 
  ! it el cargador del módulo queda antes que el de Composer en la pila de spl_autoload y resuelve sus clases → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or direc
  ! it ningún archivo de tests crea un ClassLoader con vendorDir → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                         
  Tests:    3 warnings (8 assertions)
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=1 rojo=0 cmd=COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc8c-suite -- ./vendor/bin/pest tests/Generador/Modulos/Comun/CantidadRangoTest.php tests/Generador/Modulos/Comu
  ! it acepta el máximo representable con 16 dígitos enteros → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                             
  ! it acepta el mínimo simétrico → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                                        
  ! it rechaza lo que no cabe with ('9223372036854775,808') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                              
  ! it rechaza lo que no cabe with ('-9223372036854775,808') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                             
  ! it rechaza lo que no cabe with ('99999999999999999') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                 
  ! it rechaza lo que no cabe with ('10000000000000000000') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                              
  ! it ceros a la izquierda no cuentan como dígitos → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                      
  ! it desdeMilesimas rechaza PHP_INT_MIN → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                                
  ! it suma y resta pesos enteros y detecta overflow → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                     
  ! it noNegativo rechaza montos bajo cero → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                               
  ! it serializa como {cantidad, unidad} y rechaza otra unidad → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                           
  ! it lee y escribe cantidades en milésimas sin float with ('5', 5000, '5') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                             
  ! it lee y escribe cantidades en milésimas sin float with ('5,25', 5250, '5,25') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                       
  ! it lee y escribe cantidades en milésimas sin float with ('0.125', 125, '0,125') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                      
  ! it lee y escribe cantidades en milésimas sin float with ('-2', -2000, '-2') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                          
  ! it lee y escribe cantidades en milésimas sin float with ('0,1', 100, '0,1') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                          
  ! it rechaza más de tres decimales o texto no numérico with ('0,1255') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                 
  ! it rechaza más de tres decimales o texto no numérico with ('abc') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                    
  ! it rechaza más de tres decimales o texto no numérico with ('') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                       
  ! it rechaza más de tres decimales o texto no numérico with ('1,2,3') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                  
  ! it los casts guardan bigint y devuelven el objeto de valor → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                           
  ! it el cast no acepta un int suelto → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                                   
  ! it el esquema raíz completo migra con el módulo, sin saltarse → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                        
  ! it REGEXP_REPLACE quita todas las coincidencias, igual que en MariaDB → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                
  ! it la columna generada telefono_norm de personas se calcula con la función → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                           
  ! it cada transición queda en com_transiciones con modelo, acción y actor → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                              
  ! it el motivo se guarda cifrado y no llega a activity_log → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                             
  ! it con usuario autenticado registra su id y rol usuario → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                              
  ! it el historial de otro tenant no se ve → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                              
  ! it la misma clave y entrada no repite el efecto y devuelve el mismo resultado → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                        
  ! it la misma clave con otra entrada se rechaza → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                        
  ! it la clave es por tenant → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                                            
  ! it si la operación falla no queda registro y se puede reintentar → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                     
  ! it sin tenant no ejecuta → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                                             
  ! it rechaza claves vacías o demasiado largas with ('') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                
  ! it rechaza claves vacías o demasiado largas with ('xxxxxxxxxxxxxxxxxxxxxxxxxxxxx…xxxxxx') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory            
  ! it el mismo RUT en distintos formatos da el mismo hash, versionado → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                   
  ! it normaliza correo y teléfono chileno → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                               
  ! it rechaza RUT inválido, teléfono raro y normalizador desconocido with ('rut', '11.111.111-2') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory       
  ! it rechaza RUT inválido, teléfono raro y normalizador desconocido with ('telefono', '123') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory           
  ! it rechaza RUT inválido, teléfono raro y normalizador desconocido with ('dni', 'x') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                  
  ! it mantiene los hashes al guardar y busca exacto → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                     
  ! it tras rotar la clave sigue encontrando hashes de la versión anterior → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                               
  ! it sin clave configurada falla al resolver el índice → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                 
  ! it publicar guarda en la misma transacción y encola el despacho → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                      
  ! it si la transacción se revierte no queda mensaje → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                    
  ! it entrega a los handlers del tipo y marca entregado → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                 
  ! it un handler que falla reintenta y al tope queda fallido → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                            
  ! it rechaza tipos mal formados with ('Documento') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                     
  ! it rechaza tipos mal formados with ('documento') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                     
  ! it rechaza tipos mal formados with ('documento.') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                    
  ! it rechaza tipos mal formados with ('doc emitido') → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                   
  ! it el comando procesa los pendientes → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                                 
  ! it dentro de la transacción no se despacha; al confirmar se entrega una vez → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                          
  ! it si la transacción se revierte no se despacha ni queda mensaje → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                     
  ! it telefono_norm normaliza igual en todos los motores with dataset "móvil con +56 y espacios" → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory        
  ! it telefono_norm normaliza igual en todos los motores with dataset "con guiones" → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                     
  ! it telefono_norm normaliza igual en todos los motores with dataset "con paréntesis y punto" → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory          
  ! it telefono_norm normaliza igual en todos los motores with dataset "con letras y anexo" → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory              
  ! it telefono_norm normaliza igual en todos los motores with dataset "solo letras" → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                     
  ! it telefono_norm normaliza igual en todos los motores with dataset "vacío" → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                           
  ! it telefono_norm normaliza igual en todos los motores with dataset "nulo" → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                            
  ! it telefono_norm normaliza igual en todos los motores with dataset "ya normalizado" → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                  
  ! it telefono_norm normaliza igual en todos los motores with dataset "dígitos no ASCII se descartan" → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory   
  ! it telefono_norm normaliza igual en todos los motores with dataset "tabulador y salto de línea" → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory      
  ! it ningún módulo hace un update masivo de tenant_id → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                  
  ! it el candado detecta un update masivo de tenant_id → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                  
  ! it sin tenant resuelto no ve ninguna fila (falla cerrado) → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                            
  ! it con tenant solo ve sus filas y un id ajeno no se encuentra → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                        
  ! it al crear rellena el tenant desde el resolutor → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                     
  ! it crear sin tenant resuelto lanza TenantNoResuelto → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                  
  ! it crear con un tenant_id explícito lo ignora y usa el resuelto → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                      
  ! it crear asignando a mano un tenant_id distinto lanza TenantNoResuelto → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                               
  ! it asignar tenant_id a una fila existente y guardar lanza TenantInmutable y no la mueve → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory              
  ! it forceFill del tenant_id y save lanza TenantInmutable → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                              
  ! it update con tenant_id no cambia el tenant → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                          
  ! it fill con tenant_id y save no cambia el tenant → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                     
  ! it TenantInmutable y TenantNoResuelto se capturan como ViolacionDeTenant → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                             
  ! it el tenant B no ve ni modifica filas de A → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                                          
  ! it el modo fijo lee la configuración y el modo membresía lee el usuario → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                              
  ! it el provider elige la estrategia según comun.tenant.modo → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                           
  ! it tras registrarAutoload, el cargador de vendor sigue siendo el de Composer y resuelve vendor y App → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory 
  ! it el cargador del módulo queda antes que el de Composer en la pila de spl_autoload y resuelve sus clases → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or direc
  ! it ningún archivo de tests crea un ClassLoader con vendorDir → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                                         
  Tests:    84 warnings (143 assertions)
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=1 rojo=0 cmd=COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc8c-throws -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php --fail-on-i
  ! it reproduce el registro de Pest: ->throws busca la clase antes del autoload → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                         
  ! it tras registrarAutoload, una clase del módulo que Pest ya buscó se puede cargar → file_get_contents(/home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/.env): Failed to open stream: No such file or directory                    
  Tests:    2 warnings (1 assertions)
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=1 rojo=0 cmd=./vendor/bin/pint --test tests/Generador/Modulos/Comun/Arranque.php tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=1 rojo=0 cmd=sed "s/\x1b\[[0-9;]*m//g" .superpowers/minimax/nucleo-comun-r8c/verificacion.txt | grep -aE "^ *! " > /tmp/nc8c-adv.txt; test -s /tmp/nc8c-adv.txt && ! grep -avqE "file_get_contents\(.*/\.en
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=1 rojo=0 cmd=sed "s/\x1b\[[0-9;]*m//g" .superpowers/minimax/nucleo-comun-r8c/verificacion.txt | grep -aE "^ *Tests:" > /tmp/nc8c-tests.txt; test "$(wc -l < /tmp/nc8c-tests.txt)" = 4 && sed -n 1p /tmp/nc8
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=1 rojo=0 cmd=sed "s/\x1b\[[0-9;]*m//g" .superpowers/minimax/nucleo-comun-r8c/verificacion.txt > /tmp/nc8c-limpio.txt; grep -aqE "^ *⨯ it tras registrarAutoload, el cargador de vendor sigue siendo el de C
### VERIFICAR fin tarea=1 rojo=0 exit=0
### VERIFICAR inicio tarea=final rojo=0 cmd=red-team-fuzzer .
### VERIFICAR fin tarea=final rojo=0 exit=0
### VERIFICAR inicio tarea=final rojo=0 cmd=universal-pattern-detector --with-semgrep .
### VERIFICAR fin tarea=final rojo=0 exit=0
### VERIFICAR inicio tarea=final rojo=0 cmd=test -z "$(git status --short)"
### VERIFICAR fin tarea=final rojo=0 exit=0
```
