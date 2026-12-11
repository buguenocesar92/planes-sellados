# Bloqueo parcial — traductor-expr-php

## `red-team-fuzzer .` sale con 1 por una línea del test que el plan manda copiar tal cual

Registrado en `verificacion.txt` (tarea 3, `~/bin/carga-segura tr-expr-3 -- red-team-fuzzer .`, `exit=1`):

```
[ALTO] EXEC_VARIABLE — Ejecución de shell con argumento no literal
    tests/Generador/Traductor/Expresiones/SeguridadTest.php:114
    muestra: exec('php -l '.escapeshellarg((string) $ruta).' 2>&1', $salida, $codigo);
```

- La línea es del test `cada archivo del runtime pasa php -l` del plan (Tarea 3), copiado letra por letra.
- El plan prohíbe cambiar los tests («se copian tal cual», solo anotaciones de tipo), y la regla del flujo dice
  que una salida 1 del escáner se corrige: las dos cosas chocan. No edité ninguna de las dos.
- Es un falso positivo en la práctica: `$ruta` sale de `glob()` sobre `generador/Traductor/Expresiones/Runtime`
  (archivos del propio repo) y va dentro de `escapeshellarg`. No hay entrada de usuario.
- El escáner no admite supresiones en línea (revisado `/usr/local/bin/red-team-fuzzer`: `check_exec` solo mira la
  forma de la línea).
- Arreglo propuesto para el arquitecto (requiere cambiar el plan): reemplazar ese `exec` por
  `Symfony\Component\Process\Process(['php', '-l', $ruta])` sin tocar las aserciones (`$codigo` → `getExitCode()`,
  `$salida` → `getOutput().getErrorOutput()`). Después se repite el mismo comando del escáner con tarea 3.

Todo lo demás del plan está hecho y en verde.
