# Compuerta apagada (arquitecto Opus, 10-dic): error de comando del plan

Las líneas `e1i-1-stanpre` y `e1i-f-phpstan` del plan sellado corren PHPStan acotado a `generador/Traductor` con el
`phpstan.neon` completo. Al acotar, el patrón de `ignoreErrors` de `presets/inertia-react/archivos/app/*`
(`phpstan.neon:122-125`, igual en la rama y en develop) no coincide y `reportUnmatchedIgnoredErrors` (true por defecto)
sale 1. No es un error de código: es un error del comando del plan (ver `bloqueo.md`).

Corrección (comando nuevo, cadena distinta): el mismo análisis con
`-c .superpowers/minimax/traductor-e1-integracion/phpstan-carril.neon`, copia literal de
`.superpowers/minimax/traductor-acciones-r2/phpstan-carril.neon` (incluye `phpstan.neon` y fija
`reportUnmatchedIgnoredErrors: false`; no cambia nivel ni reglas). El rojo de `e1i-1-stanpre` ya registrado queda en
`verificacion.txt` (solo anexar); por eso `revisar` corre con `ARQ_COMPUERTA_ENTREGA=0`. PHPStan completo (nivel 8) lo
corre el CI de la PR #182.

## Añadido tras el push (arquitecto)
El CI sobre el commit de fusión `2c524de6` salió con 17/19: el candado de develop
`NingunCandadoUsaToContainConMensajeTest` detectó tres `->not->toContain($aguja, $mensaje)` de la rama en
`PuertosTest.php:117-119` (defecto de la rama, no del merge). Se corrigió en el rN `traductor-e1-integracion-r2`
(commit `0c663611`), y el CI sobre ese HEAD salió 19/19 verde (registrado aquí y en el rN).
