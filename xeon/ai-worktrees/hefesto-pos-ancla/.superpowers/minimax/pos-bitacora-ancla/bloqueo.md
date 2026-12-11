# Bloqueo — pos-bitacora-ancla

Dos hallazgos del plan sellado. El primero obliga a un archivo que la lista de alcance de la Tarea 1 no
permite; el segundo es una contradicción entre la prosa del plan y su propio test de aceptación. El código
entregado cumple el test de aceptación byte a byte; lo que hace falta es que el arquitecto corrija el plan.

## 1. El test de aceptación no puede cargarse sin registrar el PSR-4 antes (cambia el alcance)

**Motivo exacto.** El test de aceptación `tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php` (copiado byte a
byte del plan) referencia constantes de clases del módulo POS **en un `->with([...])`**, o sea en código que se
evalúa al **cargar** el archivo de prueba, no al ejecutarlo:

- líneas 121-125: `RupturaDeBitacora::NO_CUADRA_CON_ANCLA`, `RupturaDeBitacora::TRUNCADA`,
  `RupturaDeBitacora::ANCLA_INVALIDA`;
- línea 244: `CadenaDeBitacora::GENESIS`.

El PSR-4 del módulo (`Hefesto\Modulos\Pos\` → `presets/modulos/pos/src`) no está en el autoload de Composer: el
repositorio no depende de `hefesto/php`. Hasta ahora se registraba a mano en
`tests/Generador/Modulos/Pos/Arranque.php::registrarAutoload()`, que corre en el `beforeEach` —tiempo de
ejecución—, o sea **después** de que el archivo de prueba ya se cargó. Al cargar el archivo, la constante no
existía y Pest abortaba antes de correr un solo test.

Salida literal (comando 1 del plan, el rojo):

```
Pest\Exceptions\DatasetMissing

A test with the description [it alterar el ancla se detecta] has [2] argument(s) ([array $cambio, string $tipo]) and no dataset(s) provided in [/home/cesar/ai-worktrees/hefesto-pos-ancla/tests/Generador/Modulos/Pos/AnclaDeBitacoraTest.php]
```

`exit=1` (el plan aceptaba 1 o 2 como rojo válido).

Además, `Arranque::registrarAutoload()` **no** se puede llamar al cargar el archivo: usa `base_path()` y a esa
altura la aplicación de Laravel todavía no existe.

```
Call to undefined method Illuminate\Container\Container::basePath()
```

**Lo que hay que cambiar en el plan.** La lista de alcance de la Tarea 1 tiene que sumar un archivo: el que
Pest carga antes que cualquier archivo de prueba. El arreglo aplicado son tres líneas en `tests/Pest.php`:

```php
$loader = require __DIR__.'/../vendor/autoload.php';
$loader->addPsr4('Hefesto\\Modulos\\Pos\\', __DIR__.'/../presets/modulos/pos/src');
```

Mientras el plan no lo incluya, el comando 5 de la Tarea 1 («Alcance») queda en rojo: el diff real son los 7
archivos del plan **más `tests/Pest.php`**. La ruta es relativa a `__DIR__` a propósito, porque `base_path()`
todavía no existe en ese momento.

**Precedente del propio arquitecto.** El plan de conciliación (`0d60f6ef`, 2-dic) resolvió exactamente este
problema —el PSR-4 de un módulo que no está en el autoload del repositorio— registrando el módulo en
`tests/Pest.php`, con el mismo comentario de por qué. El arreglo de este carril es el mismo patrón; lo que
falta es que la lista de alcance del plan lo incluya.

Alternativas que el arquitecto podría preferir (ninguna cabe en los 7 archivos del plan): registrar el PSR-4 en
`tests/bootstrap.php` (el bootstrap de PHPUnit), o declarar `Hefesto\Modulos\Pos\` en el `autoload-dev` del
`composer.json` —esa exige `composer dump-autoload` y `composer.json` está explícitamente fuera de alcance—.

## 2. El orden de las reglas 2 y 3 contradice al test de aceptación

**Motivo exacto.** El plan dice «Reglas, en este orden»: 1. normalizar, 2. secuencia, 3. cadena
(`primeraRota()`). Con ese orden, el test de aceptación «las secuencias deben ser contiguas desde 1 y en orden»
no puede pasar: en su segunda mitad deja las filas en secuencias `1, 2, 20` (una fila reordenada) y espera
`FILA_ROTA` con índice `1`, pero la regla 2 revienta primero con `SECUENCIA` en el índice `2` (la fila con
secuencia 20).

Se cumple el test de aceptación, que es el artefacto que el plan declara byte a byte y que «nunca se edita para
que pase»: **la cadena se verifica antes que la secuencia**. La consecuencia es coherente con lo que el propio
plan persiga:

- secuencia movida (`1, 2, 7`): el hash no cubre la secuencia, el eslabón sigue íntegro → `SECUENCIA` con su
  índice;
- fila reordenada (`1, 2, 20` con el eslabón roto): el eslabón se rompe primero → `FILA_ROTA` con su índice.

**Lo que hay que cambiar en el plan.** Intercambiar las reglas 2 y 3 en la prosa de `verificarConAncla()` (la
normalización y la cadena van juntas; después, la secuencia). El código ya lo hace así.

## Lo que no depende de estos dos hallazgos

Todo lo demás de la Tarea 1 está en verde y con su evidencia en `verificacion.txt`: el test de aceptación (24
tests, 71 aserciones), el de concurrencia (se omite en SQLite, corre en el CI con MariaDB), los tests de bitácora
que ya existían, PHPStan nivel 8 sobre los archivos nuevos y Pint sobre todo el repositorio.
