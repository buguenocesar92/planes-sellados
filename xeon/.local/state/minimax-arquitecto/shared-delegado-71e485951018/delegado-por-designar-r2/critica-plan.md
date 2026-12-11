## Crítica del plan `delegado-por-designar-r2`

Los comandos corregidos para las Tareas 2 y 3 están bien: `-r` en el grep, el `$?` capturado aparte y el ancla `^## \[Sin publicar\]`. El código revisado los cumple. `src/Privacidad/DelegadoDeProteccion.php:19` es la única aparición de `'por designar'`, y en `Console/DiagnosticoCommand.php:121-122`, `Console/ExportarRatCommand.php:65,254-256` y `ExportacionDeDatos.php:84` no hay `blank(`/`trim(` en la misma línea que `delegado`. El problema está en cómo se cierra el ciclo.

1. **Bloqueante: la «Base de revisión» (`plan.md:40-41`) no se puede cumplir.** El plan pide correr `revisar delegado-por-designar` (el slug original) «una vez que esta r2 anexe su evidencia». Pero `verificar.sh:109` escribe la evidencia en `.superpowers/minimax/<slug>/verificacion.txt`, así que la r2 escribe en su propio archivo y nunca en el del slug original. La compuerta (`comprobar-entrega.sh`) rechazaría la evidencia del slug original por tres reglas:
   - **Regla 3 (líneas 143-150):** cuenta el último resultado de cada par (tarea, comando). `.superpowers/minimax/delegado-por-designar/verificacion.txt:494-495` deja el par (Tarea 3, comando con `! grep -q "Sin publicar"`) en `exit=1`. Ese par solo pasa a verde volviendo a correr exactamente ese comando, que falla siempre por `CHANGELOG.md:378`. Tampoco se puede corregir a mano: el archivo es de solo anexar y la regla 9 lo compara byte a byte con el espejo.
   - **Regla 4:** el último bloque de la Tarea 3 que no es el rojo esperado del TDD salió con `exit=1`.
   - **Regla 5:** el slug original no tiene bloque `final` ni escáneres, y cambió código en `src/`.

   `revisar delegado-por-designar` sale siempre con rechazo, y la frase «Con la r2 sola no hay aprobación» deja la rama sin camino de aprobación.

   **Corrección:** que la r2 sea el slug que se revisa. Hay que reemplazar la sección completa por: «Se revisa `delegado-por-designar-r2` con base explícita `a27c91c`, para que el diff incluya `26177b0`, `fd7ab1a` y `4826efe`». Antes de sellar, el arquitecto debe confirmar en `comun.sh`/`claude-arquitecto.sh` dónde `sellar` guarda la base del slug y fijarla en `a27c91c`. No pude abrir esa parte: el hook bloquea los globs sobre el directorio de estado y no tengo grep. Si el mecanismo no existe, el plan debe decirlo y dejar la revisión de esos tres commits como paso manual explícito del arquitecto. Hay que borrar la frase «el arquitecto corre `revisar delegado-por-designar` (el slug ORIGINAL…)». Así queda superada la decisión de la sección «Objeciones descartadas».

2. **Conteo equivocado (`plan.md:28`).** Dice «Esperado: los tres salen con 0», pero la Tarea 1 tiene cuatro comandos: commit/árbol, regla única, Tarea 3 y tests de regresión. **Corrección:** «los cuatro salen con 0».

3. **Ruta de `bloqueo.md` sin precisar (`plan.md:12,19`).** El constructor no sabe dónde escribirlo. **Corrección:** `.superpowers/minimax/delegado-por-designar-r2/bloqueo.md`, la misma ruta que usa `verificar.sh:151`, y solo anexando.

4. **Uso de `carga-segura` ambiguo (`plan.md:31-38`).** El bloque trae los cinco comandos sin el envoltorio, y la frase de abajo («va con `~/bin/carga-segura shared-delegado-pest -- bash $S/verificar.sh ...`») no dice a cuáles se aplica. Un constructor literal correrá el bloque tal cual. **Corrección:** escribir las líneas exactas dentro del bloque. Por ejemplo, `~/bin/carga-segura shared-delegado-pest -- bash $S/verificar.sh delegado-por-designar-r2 final 'XDEBUG_MODE=off vendor/bin/pest'`, y lo mismo para PHPStan con el nombre `shared-delegado-phpstan`. Pint y los escáneres van sin envoltorio, y el plan debe decirlo.

5. **Comprobación de «regla única» débil (`plan.md:22`; nit).** `grep "(blank|trim)\(.*delegado"` trabaja línea por línea. Un `blank(` o un `trim(` cuyo argumento con `delegado` esté en la línea siguiente pasaría el chequeo. Hoy no ocurre, pero el criterio de aceptación original («la regla solo vive en `designado()`») no queda verificado. **Corrección:** agregar al comando
   `c=$(command grep -rn "responsable\.delegado" src | command grep -v "DelegadoDeProteccion::" | wc -l); test "$c" = 0`
   y sumar `-a "$c" = 0` (o `&&`) a la condición final. Las tres lecturas actuales de `responsable.delegado` (`DiagnosticoCommand.php:121`, `ExportarRatCommand.php:65`, `ExportacionDeDatos.php:84`) ya pasan por `DelegadoDeProteccion::`.

CRITICA: OBJECIONES
