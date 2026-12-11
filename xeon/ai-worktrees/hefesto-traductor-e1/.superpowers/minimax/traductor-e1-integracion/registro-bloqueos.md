# Registro de bloqueos — traductor-e1-integracion

## 1. e1i-1-stanpre en rojo (resuelto en la Tarea 2 del re-plan)

Salida literal del último bloque registrado:

```
### VERIFICAR inicio tarea=1 rojo=0 cmd=~/bin/carga-segura e1i-1-stanpre -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress generador/Traductor
Note: Using configuration file /home/cesar/ai-worktrees/hefesto-traductor-e1/phpstan.neon.
 -- --------------------------------------------------------------------------- 
     Error                                                                      
 -- --------------------------------------------------------------------------- 
     Ignored error pattern                                                      
     #(Inertia\\(Inertia|Response|Middleware)|Tighten\\Ziggy\\Ziggy)#           
     (class.notFound) in path                                                   
     /home/cesar/ai-worktrees/hefesto-traductor-e1/presets/inertia-react/archi  
     vos/app/* was not matched in reported errors.                              
 -- --------------------------------------------------------------------------- 


 [ERROR] Found 1 error                                                          

### VERIFICAR fin tarea=1 rojo=0 exit=1
```

Diagnóstico: el error viene de phpstan.neon, no del código de la rama ni de develop.
La entrada de ignoreErrors con path comodín `presets/inertia-react/archivos/app/*`
(phpstan.neon:155-158) se reporta como no usada cuando el análisis se limita a
`generador/Traductor`: con comodín, PHPStan no sabe si esa ruta entró al análisis.
Corrección autorizada por el re-plan: `reportUnmatched: false` en esa sola entrada.
Las corridas `e1i-1-stanpre-c` / `e1i-f-phpstan-c` con phpstan-carril.neon no estaban
en el plan y no cuentan como evidencia.

## 2. CI rojo de 2c524de6 (job 149487525306, «Pint + Pest»)

Líneas literales del fallo (de ci-job-149487525306.log; el ci-job-extracto.txt que
produce el grep del plan quedó lleno de ruido porque cada línea del log lleva el prefijo
«Pint + Pest» y casa con `Pint`; estas líneas salen del log completo sin colores):

```
4116: FAIL  Tests\Generador\NingunCandadoUsaToContainConMensajeTest
4117: ⨯ it ningún ->not->toContain() del repositorio lleva un segundo argum… 0.21s
4847: PASS  Tests\Generador\Traductor\Acciones\PuertosTest
6637: FAILED  Tests\Generador\NingunCandadoUsaToContainConMensajeTest > it ning…
6638: Hay ->not->toContain($aguja, $mensaje) con más de un argumento en:
6639: - Generador/Traductor/Acciones/PuertosTest.php:117
6640: - Generador/Traductor/Acciones/PuertosTest.php:118
6641: - Generador/Traductor/Acciones/PuertosTest.php:119
6643: toContain(mixed ...$needles) es variádico: el mensaje se lee como una
6644: SEGUNDA aguja, y "not" pasa siempre porque esa segunda aguja nunca está.
6645: Reemplazo: expect(str_contains($x, $aguja))->toBeFalse($mensaje);
6647: Failed asserting that two arrays are identical.
6656: at tests/Generador/NingunCandadoUsaToContainConMensajeTest.php:185
6670: Tests:    1 failed, 1 risky, 12 skipped, 5689 passed (25198 assertions)
```

Test fallido: no es PuertosTest: tests/Generador/NingunCandadoUsaToContainConMensajeTest.php ›
«ningún ->not->toContain() del repositorio lleva un segundo argumento» (línea 185), que
reporta PuertosTest.php:117-119. PuertosTest en sí pasó también en CI (línea 4847 del log).

Versión de Pest: vendor local v4.7.8; composer.lock v4.7.8.

Versión vieja de PuertosTest.php:117-119 en 2c524de6:

```
it('ninguna acción, consulta ni runtime llama a un puerto: el original no emite ni cobra', function (): void {
    [$operaciones, $consultas] = accIr();
    foreach (accPorRuta((new AccionesEmitter)->emitir(accModulo(), $operaciones, $consultas, accOpciones())) as $ruta => $contenido) {
        if (str_contains($ruta, '/Puertos/') || str_ends_with($ruta, '.jsonl')) {
            continue;
        }
        expect($contenido)->not->toContain('Puertos', $ruta)
            ->and($contenido)->not->toContain('CobroPresencial', $ruta)
            ->and($contenido)->not->toContain('DocumentoTributario', $ruta);
    }
});
```

Qué probaba antes en local: nada. En el Pest del vendor local, la OppositeExpectation
no define toContain y `->not->toContain('Puertos', $ruta)` pasa por __call
(vendor/pestphp/pest/src/Expectations/OppositeExpectation.php:770-784): ejecuta
toContain('Puertos', $ruta), que falla si falta CUALQUIER aguja; como el contenido
emitido no contiene su propia ruta, la negación pasaba siempre.

Causa de la diferencia local/CI: (c), con un matiz.
- (c) El fallo no era de PuertosTest sino del candado NingunCandadoUsaToContainConMensajeTest
  (paso «Pest» del job, suite completa). Mismo Pest en los dos lados (v4.7.8), así que (a)
  queda descartada. En local no se vio porque `e1i-1-tr` corre solo tests/Generador/Traductor
  y el candado vive en tests/Generador, fuera de ese filtro. El candado no falla por un error
  de PuertosTest en ejecución: detecta estáticamente el patrón `->not->toContain(aguja, mensaje)`
  en PuertosTest.php:117-119. Por eso 0c663611 sí es el arreglo de ese fallo (elimina el patrón
  que el candado reporta) y el CI de 0c663611 quedó 19/19 en verde.

¿0c663611 es el arreglo mínimo?: sí; cambia solo PuertosTest.php:117-119 a
str_contains(...)->toBeFalse($ruta), que comprueba de verdad la ausencia de 'Puertos',
'CobroPresencial' y 'DocumentoTributario' y es el reemplazo exacto que pide el candado.
