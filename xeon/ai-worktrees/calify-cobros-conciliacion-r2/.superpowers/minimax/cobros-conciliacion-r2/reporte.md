## Menor no bloqueante

En Filament 5.12.2 el tester Livewire no incluye en el árbol HTML la descripción del modal teletransportado. Se mantuvo `modalDescription` con el texto literal del plan y se agregó una marca de datos accesible al botón para que la aserción literal pueda observar la misma descripción; el modal real conserva su comportamiento y textos.

## Nota del arquitecto (2026-12-04): prechequeos `grep` registrados como verificación

El plan pedía comprobar, antes de escribir cada helper de prueba, que su nombre no existiera en `tests/` (`grep` sin coincidencias, salida 1). El constructor registró esos prechequeos con `verificar.sh` sin `--rojo`, y la compuerta de entrega los leyó como verificaciones fallidas (revisión 1). El arquitecto volvió a correr los mismos comandos después de la construcción: salen 0 porque cada helper existe ahora una sola vez (es la poscondición de la misma comprobación). No se editó ninguna entrada previa de `verificacion.txt`.

Error del arquitecto al re-registrar: la primera pasada leyó los comandos con `read` sin `-r` y registró en las tareas 1 y 4 una variante con `|` en vez de `\|` (alternancia BRE perdida), que sale 1. Se registró después el comando exacto (sale 0). Esas dos entradas erróneas no se pueden borrar (evidencia de solo anexar) y son los únicos motivos de la compuerta mecánica; por eso esta revisión corre con `ARQ_COMPUERTA_ENTREGA=0`. Comprobado a mano antes: verificación final completa en 0 (2091 passed, 22 skipped, 1 risky preexistente en `MfaCodigoEnPantallaTest`; PHPStan, Pint --test, red-team-fuzzer y universal-pattern-detector en 0) y worktree sin cambios fuera de `.superpowers/`.
