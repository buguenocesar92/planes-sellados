# Bloqueo php86-runtime — el adjunto sellado de la Tarea 3 no cumple el formato del repo

**Motivo exacto:** el plan exige dos cosas que, con el adjunto tal como está sellado, no pueden ser
ciertas a la vez. El archivo es el único punto en conflicto; todo lo demás del plan está implementado
y verificado.

## Las dos exigencias que chocan

1. **Tarea 3, «Archivos»**: `tests/Feature/ImagenDeLaAppPhp86Test.php` ← **copia literal** de
   `.superpowers/minimax/php86-runtime/adjuntos/ImagenDeLaAppPhp86Test.php`. Su verificación 4 es
   `cmp … → exit 0`, y la verificación final 5 compara los cuatro adjuntos contra su destino.
2. **Verificación final 3**: `./vendor/bin/pint --test tests/Generador/ImagenesBaseTest.php
   tests/Feature/ImagenDeLaAppPhp86Test.php tests/Feature/CiMatrizPhpTest.php → exit 0`.

El adjunto **no** está formateado como el repo pide. La línea 92 usa comillas dobles con escapes donde
el formateador del repo pide comillas simples:

```
adjuntos/ImagenDeLaAppPhp86Test.php:92
    expect(substr_count($makefile, "extension_loaded(\"pcov\") || extension_loaded(\"xdebug\")"))

tests/Feature/ImagenDeLaAppPhp86Test.php:92
    expect(substr_count($makefile, 'extension_loaded("pcov") || extension_loaded("xdebug")'))
```

El VALOR de la cadena es idéntico en las dos formas: el test comprueba exactamente lo mismo. La
diferencia es solo de estilo, y es la que el formateador del repo corrige.

## Evidencia

```
$ cp .superpowers/minimax/php86-runtime/adjuntos/ImagenDeLaAppPhp86Test.php /tmp/adj.php
$ ./vendor/bin/pint --test /tmp/adj.php
{"tool":"pint","result":"fail","files":[{"path":"/tmp/adj.php","fixers":["single_quote","unary_operator_spaces","not_operator_with_successor_space"]}]}
$ echo $?
1

$ cmp .superpowers/minimax/php86-runtime/adjuntos/ImagenDeLaAppPhp86Test.php tests/Feature/ImagenDeLaAppPhp86Test.php
.superpowers/minimax/php86-runtime/adjuntos/ImagenDeLaAppPhp86Test.php tests/Feature/ImagenDeLaAppPhp86Test.php differ: byte 4007, line 92
$ echo $?
1

$ ./vendor/bin/pint --test          # el repo entero, como lo corre el CI
{"tool":"pint","result":"passed"}
$ echo $?
0
```

El paso «Verificar formato (Pint)» de `.github/workflows/ci.yml:172` corre `./vendor/bin/pint --test`
sobre TODO el repo: una copia literal del adjunto deja la rama en rojo en la compuerta de formato del
propio repo (y el hook `pint-after-edit` de César vuelve a formatear ese archivo en la siguiente
edición, dejando el árbol sucio).

Los OTROS tres adjuntos (`ImagenesBaseTest.php`, `CiMatrizPhpTest.php`, `smoke.sh`) sí cumplen el
formato, y `ImagenesBaseTest.php` y `CiMatrizPhpTest.php` son copia literal sin una sola diferencia:
sus `cmp` salen con 0.

## Qué se hizo (y por qué)

- Se dejó `tests/Feature/ImagenDeLaAppPhp86Test.php` con el contenido que produce el formateador del
  repo sobre el adjunto (`Pint(adjunto)`): una sola línea de diferencia, el mismo valor de cadena y
  las mismas 5 aserciones.
- Se registró el `cmp` **literal** del plan con su código de salida real (1), sin sustituirlo por
  otra comparación: el rojo está a la vista y el motivo queda escrito acá.
- No se tocó el adjunto sellado: es entrada del arquitecto, no salida del constructor.

## Corrección que le corresponde al arquitecto (una línea)

En `.superpowers/minimax/php86-runtime/adjuntos/ImagenDeLaAppPhp86Test.php`, línea 92, cambiar

```php
    expect(substr_count($makefile, "extension_loaded(\"pcov\") || extension_loaded(\"xdebug\")"))
```

por

```php
    expect(substr_count($makefile, 'extension_loaded("pcov") || extension_loaded("xdebug")'))
```

Con ese cambio el adjunto queda formateado, el archivo del repo pasa a ser **copia literal byte a
byte** (ya lo es: no hay que volver a copiar nada), los dos `cmp` del plan salen con 0 y
`pint --test` sigue en verde. Ninguna otra tarea del plan depende de esto.

La alternativa —dejar el adjunto como está y sacar ese archivo de la verificación de formato— deja
la compuerta de formato del CI en rojo, así que no se recomienda.

## Lo que sí está resuelto (no depende de este bloqueo)

Tareas 1, 2, 3 y 4 implementadas y verificadas; la imagen de la app y las dos bases (8.6 por defecto y
8.5 en paralelo) construidas, probadas con su prueba de humo y escaneadas; CI con la matriz 8.6/8.5;
`make cobertura` y `make mutacion` avisando cuando no hay driver de cobertura; limpieza de las tres
imágenes locales y del caché de build hechas y registradas.
