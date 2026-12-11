# nucleo-comun-r4: test que demuestra el arreglo del falso verde de `->throws()` (374228d3)

## Por qué existe este r4 (léelo primero)

- r3 se bloqueó por un error del plan, no del código. Su comando de rojo armaba un worktree temporal con `vendor/` enlazado; `autoload_psr4.php` resuelve `$baseDir` con el enlace ya seguido, así que cargaba los tests del worktree real (HEAD) y Pest no reconocía el archivo temporal. El resultado fue un error de arranque y no el rojo del caso 2. Está en `.superpowers/minimax/nucleo-comun-r3/bloqueo.md`.
- El constructor de r3 confirmó el mecanismo a mano: con la `Arranque.php` de la base, el caso 2 sale rojo con el mensaje del `toBeTrue`.
- r4 es el mismo plan con el comando de rojo corregido: restaura temporalmente la `Arranque.php` de `252baac6` en este mismo worktree, corre el test y la devuelve a HEAD. El arreglo de `374228d3` vive solo en `Arranque.php`, así que basta con ese archivo.
- El `verificacion.txt` de r3 no se toca. r4 escribe el suyo desde cero.
- El test ya existe sin commit, como lo dejó r3 (`tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php`). Si coincide con la Tarea 1, se usa tal cual; si no, se ajusta al plan.

## Contexto original (r3)

- En nucleo-comun-r2 el constructor encontró y corrigió, fuera del plan, un falso verde (commit `374228d3`).
  - Pest resuelve `->throws(Clase::class)` con `class_exists` al registrar el test. Eso ocurre antes de que `Arranque` registre el PSR-4 del módulo, así que Composer recuerda la clase como inexistente.
  - El test falla con `Error: Class "X" not found`, y Pest lo da por bueno porque el mensaje contiene el nombre esperado.
- dev-8a (3-dic) acepta `374228d3` dentro de r2, con una condición: un test que demuestre el arreglo, rojo sobre la base `252baac6` (anterior al arreglo) y verde sobre HEAD. Este r4 agrega solo ese test. El plan sellado de r2 no se toca.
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

Verificación. El rojo restaura la `Arranque.php` de la base en este worktree y la devuelve a HEAD pase lo que pase. El verde corre en HEAD:

```bash
bash $S/verificar.sh nucleo-comun-r4 1 --rojo 'bash -c '"'"'git checkout 252baac6 -- tests/Generador/Modulos/Comun/Arranque.php && ~/bin/carga-segura nc4-rojo -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php; r=$?; git checkout HEAD -- tests/Generador/Modulos/Comun/Arranque.php; exit $r'"'"''
bash $S/verificar.sh nucleo-comun-r4 1 '~/bin/carga-segura nc4-verde -- ./vendor/bin/pest tests/Generador/Modulos/Comun/ThrowsResuelveClasesDelModuloTest.php'
git diff --quiet HEAD -- tests/Generador/Modulos/Comun/Arranque.php
```

Criterios de aceptación:
- El rojo sobre `252baac6` sale con código distinto de 0 por el caso 2, no por un error de arranque. La salida tiene que mostrar el mensaje del `toBeTrue`. Si el rojo no aparece en la base, escribe bloqueo.md con la salida y PARA: significa que el mecanismo descrito no es el real.
- El verde en HEAD sale con 0.
- El diff de r3 es un solo archivo de test.

## Verificación final

- Escáneres: `bash $S/verificar.sh nucleo-comun-r4 final 'red-team-fuzzer .'` y `bash $S/verificar.sh nucleo-comun-r4 final 'universal-pattern-detector --with-semgrep .'`.
- La evidencia remota la registra el carril cuando vuelva Actions: el mismo PR borrador #212, con el comando que falla cerrado.

## Revisión

Va junto con nucleo-comun-r2, en zona sensible: queda PROVISIONAL hasta la confirmación de Opus. Crítica del plan omitida (ARQ_CRITICA_PLAN=0): es un único test pedido por la coordinación.

## Fuera de alcance

- Los `Arranque.php` de los demás módulos (Pos, Distribuidora, Soporte, Requerimientos, Cotizaciones, Conciliacion, Mantenciones). Cada uno tiene su propia copia, y la coordinación avisa a sus sesiones.
- Cambios en `Arranque.php` o en `src/`.

PLAN_LISTO
