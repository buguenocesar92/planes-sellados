# Reporte css-seguro-guarda (parcial, tareas 1-2)

## Tarea 1
CssSeguro con anclas `\A…\z`, `numero()` descarta no finitos, spinner recorta y valida con `\A…\z`. Commit f30773d.

## Tarea 2
- Las tres funciones se movieron a `tests/Helpers/EstilosEnLinea.php` (cambio permitido por la Nota del plan). Motivo adicional: `ArchivosDePruebaIndependientesTest` prohíbe que un test dependa de otro y Pest ya carga `tests/Helpers/` solo, así que el `require_once` se quitó.
- `interpolacionesDeEstilo` ampliada (comillas simples, `:style`, `x-bind:style`, bloque `<style>`, `@style`, `'style' =>` con recorrido carácter a carácter). También se corrigió la expresión de `{!! !!}` (M-1).
- La guarda ampliada destapó 13 expresiones; se leyó el origen de cada una y todas son seguras (ternarios de literales, condiciones booleanas, mapas fijos, casts numéricos); ningún componente requirió cambio. Entradas añadidas en avatar, button, dropdown, input, record-item, select, sidebar, textarea y toast-host. Cabecera documenta el límite (indexa por texto, no por origen).
- Prueba de que muerde: añadir `style="width:{!! $width !!}"` a `card.blade.php` hizo fallar la guarda con `card.blade.php: {!! $width !!}`; revertido con `git checkout --`.

## Tarea 3 (B-2)
Test escrito primero: con una `Collection` como columna, `sortable-table` y `data-table` dejaban pasar `position:fixed` (2 fallos, rojo registrado). Era explotable. Fix: cada columna `Arrayable`/`Traversable+ArrayAccess`/`ArrayAccess` se convierte a arreglo antes de normalizar `align` con `CssSeguro::alineacion()`, en ambos componentes (commit bb83e2f). Verde con el comando literal del plan.
Nota de evidencia: por error lancé una corrida de la tarea 3 con una lista de tests más amplia que la del plan; quedó interrumpida por el límite de tiempo (entrada `inicio` sin `fin` en verificacion.txt) y se repitió con el comando literal. Lo mismo pasó con una primera corrida `final` interrumpida por la cola de carga; se repitió.

## Final
Pint --test sobre los archivos tocados (todos existen). Resultado: ver la última entrada `final` de verificacion.txt.
