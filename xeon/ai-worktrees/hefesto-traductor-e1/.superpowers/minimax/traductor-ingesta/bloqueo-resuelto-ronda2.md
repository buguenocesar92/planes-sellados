# Bloqueo: red-team-fuzzer sale con 1 por falsos positivos en un test literal del plan

Comando (tarea 4, cierre de la ronda 2): `~/bin/carga-segura tr-ing-4 -- red-team-fuzzer .` → **exit=1**.

Salida literal (resumen del bloque en `verificacion.txt`):

```
Hallazgos: 5 ALTO, 0 MEDIO
[ALTO] EXEC_VARIABLE — Ejecución de shell con argumento no literal
    tests/Generador/Traductor/Ingesta/IngestaNoEjecutaNiSaleALaRedTest.php:29
    muestra: ['shell_exec($x);'],
[ALTO] EXEC_VARIABLE — ... IngestaNoEjecutaNiSaleALaRedTest.php:30   muestra: ['system ($x);'],
[ALTO] EXEC_VARIABLE — ... IngestaNoEjecutaNiSaleALaRedTest.php:31   muestra: ['passthru($x);'],
[ALTO] EXEC_VARIABLE — ... IngestaNoEjecutaNiSaleALaRedTest.php:32   muestra: ['proc_open($a, $b, $c);'],
[ALTO] EXEC_VARIABLE — ... IngestaNoEjecutaNiSaleALaRedTest.php:33   muestra: ['popen($a, "r");'],
5 hallazgo(s) ALTO(s): exit 1.
```

## Por qué es falso positivo

Las cinco líneas son **cadenas literales** del dataset de `it('el patrón detecta cada forma prohibida')`, que el
plan (ítem 3 de la ronda 2) manda copiar «tal cual»: son las muestras contra las que el test de arquitectura
comprueba que su propio patrón detecta cada función prohibida. Nunca se ejecutan; el escáner mira texto por línea
y no distingue una cadena dentro de un arreglo de una llamada real. No hay ninguna llamada a proceso en
`generador/Traductor/Ingesta/` ni en `generador/Consola/ComandoTraducir.php` (lo prueba ese mismo test, en verde).

## Por qué no lo corregí

- El plan prohíbe cambiar los tests («Los tests se copian tal cual … sin cambiar aserciones ni datos»).
- `red-team-fuzzer` no tiene mecanismo de exclusión en línea ni por archivo (revisé `--help` y el script:
  solo `EXCLUIR_RUTAS` fijo, sin `tests/`).
- No se usa ninguna variable `CARGA_*` ni se edita `verificacion.txt`.

## Qué hace falta (decisión del arquitecto)

Una de: (a) aceptar el falso positivo y retirar esa marca, (b) cambiar el dataset del test para construir las
muestras sin escribir `nombre(` contiguo en el fuente (p. ej. `'shell_exec'.'($x);'`), lo que cambia el test del
plan, o (c) que `red-team-fuzzer` excluya los datasets de tests. El resto del cierre está en verde.
