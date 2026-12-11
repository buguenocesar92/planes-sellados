# Bloqueo: un caso del dataset de `casa` contradice la decisión 1

Tarea 1, `tests/Generador/Traductor/Operaciones/PrecondicionesTest.php`, test «casa un mensaje con plantilla y nada
más», caso:

```php
['${a} y ${b.c}', "uno\ny dos", true],
```

La decisión 1 dice: `Evaluador::casa` es «igualdad exacta, tratando cada `${…}` del mensaje original como
"cualquier texto" (el resto, literal)». El diagnóstico dice que es la misma regla que el lector
(`data-py/tests/traductor/test_lector_reales.py:154-156`, cada `${…}` → `.*`).

Con esa regla, `'${a} y ${b.c}'` exige el literal `" y "` (espacio, `y`, espacio) entre los dos huecos. La cadena
PHP `"uno\ny dos"` es `uno`, salto de línea, `y dos`: tiene `"y "` pero **no** `" y "` (antes de la `y` hay un salto
de línea, no un espacio). Ninguna implementación que respete «el resto, literal» puede devolver `true`.

Evidencia (PHP del host, la misma construcción del evaluador):

```
$ php -r '... preg_split("/\$\{[^}]*\}/u", "${a} y ${b.c}") ...'
tramos: ["", " y ", ""]
patrón: /^.* y .*$/sDu
preg_match(patrón, "uno\ny dos") => 0
```

Decisión del constructor (reglas duras: no se edita ni el test ni la regla): `casa` implementa la regla escrita.
Ese caso del dataset queda en rojo y, por eso, las verificaciones de la tarea 1 (`PrecondicionesTest.php`), de la
tarea 2 (`tests/Generador/Traductor/Operaciones`) y del cierre (`tests/Generador/Traductor`, `--testsuite=Generador`)
salen con 1 por **ese único caso**. El resto del plan no depende de él y se completó.

Corrección probable para el arquitecto (no aplicada): el caso quiso decir `"uno\n y dos"` (el hueco absorbe el salto
de línea y el literal `" y "` sigue presente), que sí prueba que `${…}` cruza líneas.
