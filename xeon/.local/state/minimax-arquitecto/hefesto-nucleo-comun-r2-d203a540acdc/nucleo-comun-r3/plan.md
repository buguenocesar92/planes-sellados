# nucleo-comun-r3: test que demuestra el arreglo del falso verde de `->throws()` (374228d3)

## Por qué existe este r3 (léelo primero)

- En nucleo-comun-r2 el constructor encontró y corrigió, fuera del plan, un falso verde (commit `374228d3`).
  - Pest resuelve `->throws(Clase::class)` con `class_exists` al registrar el test. Eso ocurre antes de que `Arranque` registre el PSR-4 del módulo, así que Composer recuerda la clase como inexistente.
  - El test falla con `Error: Class "X" not found`, y Pest lo da por bueno porque el mensaje contiene el nombre esperado.
- dev-8a (3-dic) acepta `374228d3` dentro de r2, con una condición: un test que demuestre el arreglo, rojo sobre la base `252baac6` (anterior al arreglo) y verde sobre HEAD. Este r3 agrega solo ese test. El plan sellado de r2 no se toca.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

- `tests/Generador/Modulos/Comun/Arranque.php:37`, `registrarAutoload()`, existe y es pública tanto en `252baac6` como en HEAD.
  - En la base, agrega el PSR-4 del módulo al ClassLoader de Composer, que ya anotó como inexistente (`missingClasses`) toda clase buscada antes con `class_exists`, por ejemplo la de `->throws(X::class)` al registrar el test. Esa clase no carga nunca más.
  - `374228d3` registra un ClassLoader propio, antepuesto, que no arrastra ese caché: la clase carga.
- `registrarAutoload()` no toca la base de datos, así que el test corre en SQLite sin saltarse. `preparar()` sí migra, y desde r2 se salta en SQLite.

## Patrones de diseño (Refactoring Guru)

No aplica: es un test de regresión.

## Reglas duras para el constructor

- Sin Docker, sin suite completa y sin PHPStan completo. Los comandos de verificación van por `~/bin/carga-segura`, y el constructor no se envuelve a sí mismo.
- `verificacion.txt` solo se anexa. Commits con `git commit --only -- <rutas>`, mensajes en español y sin atribución a IA. Sin push y sin PR. Los `plan.md` no se commitean.
- No toques `Arranque.php` ni el código del módulo: este r3 solo agrega un test.

## Tarea 1: el falso verde queda fijado por un test

Archivo nuevo: `tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php`. Sin `beforeEach`, sin `preparar()` y sin base de datos.

1. `it('reproduce el registro de Pest: ->throws busca la clase antes del autoload', function () { throw new \RuntimeException('no importa'); })->throws(\Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto::class);`
   - Este caso NO se evalúa por su resultado. Existe para que Pest llame a `class_exists(TenantNoResuelto::class)` al registrar el archivo, tal como en los tests reales.
   - Para que no ensucie la suite, se marca con `->skip('solo provoca la búsqueda de Pest al registrar; la prueba es el caso siguiente')`. El `->throws()` se evalúa igual al registrar, aunque el caso se salte. El constructor lo confirma: si con el skip la búsqueda no ocurre, el rojo sobre la base no aparece. En ese caso quita el skip y, en el cuerpo, lanza `new \Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto('x')` después de `Arranque::registrarAutoload()`, para que pase en verde en HEAD.
2. `it('tras registrarAutoload, una clase del módulo que Pest ya buscó se puede cargar', function () { Arranque::registrarAutoload(); expect(class_exists(\Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto::class))->toBeTrue('Composer recordó la clase como inexistente: un ->throws() de esta clase pasaría en falso con «Class not found»'); });`
3. El orden de los dos casos en el archivo es ese: primero el registro y después la prueba.

Verificación. El rojo se registra sobre la base `252baac6` en un worktree temporal que comparte `vendor/` y recibe solo el test nuevo; el verde, en HEAD:

```bash
bash $S/verificar.sh nucleo-comun-r3 1 --rojo 'bash -c '"'"'d=$(mktemp -d) && git worktree add -q --detach "$d" 252baac6 && ln -s "$PWD/vendor" "$d/vendor" && cp tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php "$d/tests/Generador/Modulos/Comun/" && (cd "$d" && ~/bin/carga-segura nc3-rojo -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php); r=$?; git worktree remove --force "$d"; exit $r'"'"''
bash $S/verificar.sh nucleo-comun-r3 1 '~/bin/carga-segura nc3-verde -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php'
```

Criterios de aceptación:
- El rojo sobre `252baac6` sale con código distinto de 0 por el caso 2, no por un error de arranque. La salida tiene que mostrar el mensaje del `toBeTrue`. Si el rojo no aparece en la base, escribe bloqueo.md con la salida y PARA: significa que el mecanismo descrito no es el real.
- El verde en HEAD sale con 0.
- El diff de r3 es un solo archivo de test.

## Verificación final

- Escáneres: `bash $S/verificar.sh nucleo-comun-r3 final 'red-team-fuzzer .'` y `bash $S/verificar.sh nucleo-comun-r3 final 'universal-pattern-detector --with-semgrep .'`.
- La evidencia remota la registra el carril cuando vuelva Actions: el mismo PR borrador #212, con el comando que falla cerrado.

## Revisión

Va junto con nucleo-comun-r2, en zona sensible: queda PROVISIONAL hasta la confirmación de Opus. Crítica del plan omitida (ARQ_CRITICA_PLAN=0): es un único test pedido por la coordinación.

## Fuera de alcance

- Los `Arranque.php` de los demás módulos (Pos, Distribuidora, Soporte, Requerimientos, Cotizaciones, Conciliacion, Mantenciones). Cada uno tiene su propia copia, y la coordinación avisa a sus sesiones.
- Cambios en `Arranque.php` o en `src/`.

PLAN_LISTO
