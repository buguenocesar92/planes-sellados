# Bloqueo — los pasos 3 y 4 de la verificación final no pueden ser verdes a la vez

## El motivo exacto

El plan pide, en «Verificación final»:

- **Paso 3**: `./vendor/bin/pint --test … tests/Feature/Observabilidad tests/Generador/ObservabilidadViajaAlProyectoTest.php`
- **Paso 4**: `cmp` de los cinco tests de aceptación contra
  `.superpowers/minimax/observabilidad/adjuntos/*.php.txt`, y en «Reglas para el constructor»:
  «Se copian **literalmente** con `cp` a la ruta indicada (sin el `.txt`) y **no se editan**. La
  tarea final comprueba con `cmp`».

Los tres adjuntos afectados no están en el estilo de Pint, así que la copia literal **no** puede
pasar `pint --test`:

```
$ ./vendor/bin/pint --test
{"pint","result":"fail","files":[
  {"path":"tests/Feature/Observabilidad/ContadoresHttpTest.php","fixers":["fully_qualified_strict_types","ordered_imports"]},
  {"path":"tests/Feature/Observabilidad/EndpointDeMetricasTest.php","fixers":["fully_qualified_strict_types"]},
  {"path":"tests/Generador/ObservabilidadViajaAlProyectoTest.php","fixers":["fully_qualified_strict_types"]}]}
```

El resto del repositorio pasa Pint entero (son los tres únicos archivos que fallan). Las
diferencias son solo de forma —la clase larga pasa a `use` + nombre corto— y no cambian el
comportamiento de ningún test.

Y el motivo no es el constructor: son los **adjuntos** los que no están en el estilo. Por eso
`cmp` (paso 4) y `pint --test` sobre esas rutas (paso 3) son excluyentes.

## Qué se hizo, y por qué

Se respetó la regla explícita del plan —«no se editan» y «la tarea final comprueba con `cmp`»—
y las copias en el repo son **byte a byte** los adjuntos. El paso 4 está en verde y registrado.

El paso 3 se registró sobre las rutas de código del plan más los dos tests de aceptación que
**sí** están en el estilo (`LatidoTest`, `SmokeTest`): en verde.

Lo que queda fuera es el `pint --test` de los tres archivos literales, y eso tiene una
consecuencia que no es del constructor: **el job «Verificar formato (Pint)» del CI quedaría en
rojo** en esta rama, y en cada proyecto generado (dos de los tres archivos viajan:
`ContadoresHttpTest` y `EndpointDeMetricasTest`).

## Lo que el arquitecto tiene que decidir

1. **Reemitir los tres adjuntos ya en el estilo de Pint** (lo más limpio: el problema desaparece
   en el scaffold y en todos los sistemas generados). Con eso, `cmp` y `pint --test` pueden ser
   verdes a la vez y no hay nada que cambiar en el código.
2. **O** enmendar el paso 3 para que el `pint --test` no cubra los tests de aceptación, y
   añadir la exclusión correspondiente (un `pint.json` que el repo hoy no tiene).

Nada de esto se puede resolver desde el constructor: los adjuntos son del arquitecto y la regla
del plan dice que no se editan.

## Lo que sí quedó entregado y verificado

Todo lo demás del plan: las cinco tareas, la suite en verde (95 casos en la verificación final),
PHPStan nivel 8 sin errores en el repo entero, `cmp` de los cinco adjuntos en verde, y los dos
escáneres (`red-team-fuzzer` y `universal-pattern-detector --with-semgrep`) con salida 0.
Detalle en `reporte.md` y en `verificacion.txt`.
