**Revisión del plan `traductor-e1-integracion-r2`**

El plan está bien armado y lo contrasté con el código. Tiene una sola objeción concreta.

**Lo que confirmé en el código**
- El defecto es real. `tests/Generador/Traductor/Acciones/PuertosTest.php:117-119` pasa `$ruta` como segunda aguja. `toContain(mixed ...$needles)` es variádico (`vendor/pestphp/pest/src/Mixins/Expectation.php:184`), así que esa segunda aguja nunca aparece y el `not` pasa siempre.
- El candado `tests/Generador/NingunCandadoUsaToContainConMensajeTest.php:96-158` detecta esa forma. El reemplazo que pide el plan es el mismo que sugiere el candado en `:191`.
- La sangría que indica el plan (8 y 12 espacios) es la que tiene hoy el archivo, y `tres-lineas.sh` la comprueba línea por línea.
- El primer archivo emitido es el que dice el plan. `AccionesEmitter::emitir` ordena los archivos por ruta (`generador/Traductor/Emisor/AccionesEmitter.php:146`). Las operaciones `pay`, `add_item` y `cancel` (`apoyo.php:31-52`) quedan bajo `Acciones/`, que va antes que `Consultas/`, `Puertos/`, `Traduccion/` y `tests/`. Por eso el fallo de mutación esperado es `app/Modulos/TiendaAcciones/Acciones/AccionAddItem.php`.
- Todas las plantillas PHP emitidas empiezan con `<?php` (`:345-399`, `:406-458`, `:499-540`). La mutación `'Puertos'` → `'<?php'` falla, y lo hace en el primer archivo.
- El archivo tiene 6 casos `it(...)`, así que «1 failed, 5 passed» es la cuenta correcta.
- `phpstan-carril.neon` existe e incluye `../../../phpstan.neon`, que resuelve a la raíz del repo.
- `tres-lineas.sh` existe y compara las tres líneas literales en `HEAD`.
- La regla de `.ai/rules/tests.md` no choca con el plan.

**Riesgo cubierto, aunque no medido de antemano**
El verde del paso 3 es la primera medición real de ese test, porque hasta ahora no comprobaba nada. Si algún runtime emitido contiene `Puertos`, `CobroPresencial` o `DocumentoTributario`, el test va a fallar. Leí `Motor.php:1-80` y `Entorno.php` y no aparecen. No pude buscar en los 12 runtimes ni en `VerificadorDeDorados.php` (la herramienta de búsqueda estaba bloqueada). El plan ya cubre este caso: manda anotarlo en `bloqueo.md` y parar. No es una objeción.

**Objeción**

1. **El plan no exige correr las verificaciones en serie.** Los bloques «Verificación» de la Tarea 1 y de la Tarea final dicen «cada línea con `verificar.sh …`», pero no dicen que se corran una tras otra. Si el constructor lanza dos `verificar.sh` a la vez, sus marcas `### VERIFICAR inicio/fin` se mezclan en `verificacion.txt`. `comprobar-entrega.sh` lee eso como un bloque interrumpido y rechaza la entrega. Además, los bloques mezclados quedan rojos para siempre: el slug obliga a rehacer la evidencia (ver la nota «compuerta exige último verde»).
   **Corrección exacta:** agregar en «Reglas para el constructor», después de la línea 29: «Toda llamada a `verificar.sh` va en serie, una tras otra, nunca en paralelo ni en segundo plano: por ejemplo, encadenadas con `&&` o `;` en un solo comando de shell. Dos simultáneas mezclan sus marcas y la compuerta rechaza la entrega». Repetir esa frase al inicio de los bloques «Verificación» de la Tarea 1 y de la Tarea final.

CRITICA: OBJECIONES
