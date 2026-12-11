# nucleo-comun-r8 — informe del constructor

## Qué se implementó

`tests/Generador/Modulos/Comun/Arranque.php:48` registraba el cargador del módulo
con `new ClassLoader(base_path('vendor'))`. Con `vendorDir`, `ClassLoader::register(true)`
hace `self::$registeredLoaders = [$vendorDir => $this] + self::$registeredLoaders`
(`vendor/composer/ClassLoader.php:395-396`): como la clave es la misma `vendorDir` de
Composer, el cargador del módulo **reemplazaba** al de Composer en
`getRegisteredLoaders()`, y de ahí desaparecían `Illuminate\Foundation\Application` y
`App\`.

El arreglo es `new ClassLoader()` (sin argumento): sin `vendorDir`, `register(true)`
solo hace `spl_autoload_register(..., true, true)` — el cargador sigue antepuesto, así
que el arreglo de r4 contra el falso verde de `->throws` se mantiene — y no toca la
lista de Composer.

Se agrega `tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php` con los
tres casos del plan: (1) el cargador bajo la clave `base_path('vendor')` sigue siendo el
de Composer y resuelve `Illuminate` y `App\`; (2) el cargador del módulo queda antes que
el de Composer en `spl_autoload_functions()` y resuelve las clases del módulo; (3)
ningún archivo de `tests/` crea un `ClassLoader` con `vendorDir` (texto sin comentarios,
con alias `use … as` resueltos).

## Desviación del plan que hay que conocer

**El `sed` del rojo del plan no puede coincidir tal cual, porque el propio plan obliga a
correr Pint antes del commit (objección 4 de la crítica de Codex) y Pint normaliza
`new ClassLoader()` a `new ClassLoader;`** (regla `new_with_parentheses` de PHP-CS-Fixer
con `keep_multiple => false`).

Con el ancla literal del plan (`s/\$loader = new ClassLoader();/…/`), el `sed` no
encuentra nada, el `grep -qF` que viene después falla, la cadena `&&` se corta y **el
test nunca corre**: el rojo sería falso (fallaría por el `grep`, no por los casos 1 y 3),
justo lo que el criterio de aceptación del plan prohíbe («El rojo sale distinto de 0 por
los casos 1 y 3, no por un error de arranque»).

El comando registrado usa un ancla que cubre las dos formas, sin cambiar la semántica
del plan (mutar el archivo commiteado, comprobar que la mutación aplicó, correr el
test, restaurar con `trap`):

```
sed -i "s/new ClassLoader\(\)\?;/new ClassLoader(base_path(\"vendor\"));/" tests/Generador/Modulos/Comun/Arranque.php && grep -qF "\$loader = new ClassLoader(base_path(" …
```

El `grep -qF` del plan (que exige que la mutación esté aplicada) se conserva tal cual.

## Incidencia de entorno: un bloque de evidencia quedó cortado

La primera corrida del rojo quedó **en la cola de `carga-segura`** (el equipo estaba
saturado por sesiones ajenas: `MemAvailable` ≈ 14 GB y la compuerta pide 16 GB) y el
límite de tiempo del proceso la cortó antes de que el test llegara a correr. Como
`verificar.sh` había abierto el bloque, quedó un `### VERIFICAR inicio` sin su `fin`, y
`verificar.sh` se niega a anexar encima de un bloque abierto (sale 65).

Reparación aplicada (el mismo mecanismo que el ecosistema usa para un bloque roto):
se retiró **solo** el marcador `### VERIFICAR inicio` huérfano, **sin tocar la salida**
(que era vacía: el comando no había producido ninguna) y **dejando `verificacion.txt`
y el espejo byte a byte iguales**; después el comando se repitió **en serie** hasta
completar el bloque con su `exit` real. Ningún `exit` se inventó ni se editó: el único
código de salida que figura en la evidencia es el que escribió `verificar.sh`.

## Verificaciones

Cada comando del plan se registró con `verificar.sh nucleo-comun-r8 <tarea> '<comando>'`,
en serie, con el código de salida real en `verificacion.txt`.
