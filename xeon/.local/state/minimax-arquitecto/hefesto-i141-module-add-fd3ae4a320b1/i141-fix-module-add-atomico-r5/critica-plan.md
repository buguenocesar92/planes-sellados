Contrasté el plan con `ComandoModule.php`, `Meta.php`, `ParchearPorAncla.php`, `Proyecto.php`, `TextoDeTerminal.php` y `ModuleAddTest.php` en HEAD `2a5f7f88`.

**Lo que el código confirma:**
- Las líneas citadas del paso 3e calzan con el código: `ComandoModule.php:209-210`, `:250-253`, `:261`, `:284-294`, `:297-341`, `:361`, `:374-469`. También calzan `Meta.php:67-70` y `:120`, y `ParchearPorAncla.php:29-32`, `:45` y `:52-56`.
- Simulé a mano los tests de la Tarea 1 y los nuevos contra el código propuesto, y dan lo que el plan espera:
  - el `deshacer` de `:379-408`, con 3 argumentos;
  - el dataset de `:280-303`;
  - la secuencia de publicaciones;
  - la ruta enlazada de la copia;
  - los 11 casos de rutas no canónicas.
- `TextoDeTerminal::parrafo` (`TextoDeTerminal.php:26-33`) no parte líneas, así que los `toContain` sobre rutas largas se mantienen.
- Los conteos `grep -c` del paso 6 cuadran: solo quedan `file_get_contents` en `:205` y `:259`, y `file_put_contents` solo en `Meta.php:144`.

**Objeciones:**

1. **La Tarea 2 deja abiertas dos carreras de TOCTOU, contra la orden de dev-8e y sin una decisión suya.** El origen (línea 9) dice «el TOCTOU se arregla, no queda fuera de alcance». La r5 deja abiertas las ventanas (a), entre leer y reemplazar, y (b), entre `sinEnlaces` y `unlink` en `deshacer()`. Lo hace por decisión del propio arquitecto («Se parte el trabajo», línea 1369), no de dev-8e: el plan solo cita a dev-8e para la carrera de ancestros. Ningún criterio de aceptación ni artefacto asegura ese «plan siguiente», y el PR se fusionaría con las dos ventanas abiertas.
   **Corrección:** incorporar ya el diseño de `## Pendiente`:
   - `RutaSegura::leerConIdentidad(string $ruta, string $raiz): ?array{contenido: string, dev: int, ino: int}`, con `leer()` como envoltorio.
   - `EscrituraAtomica::reemplazar(..., ?array $esperado = null)`, que compara `dev`+`ino` en su `lstat` inicial.
   - Que `crear()` exponga la identidad del inodo publicado, que `escribirConDiario` la guarde en `$creados` y que `deshacer()` haga `lstat` y la compare antes del `unlink`.
   - Un test por llamador (`aplicar`, `registrarProveedores`, `Meta::agregarModulo`, `deshacer`) con la costura `antes-de-revalidar` cambiando el archivo por otro regular.
   - Recalcular el rojo.

   Si no se incorpora, agregar a `## Criterios de aceptación` una línea con la decisión explícita de dev-8e, con fecha, que acepta fusionar con (a) y (b) abiertas, y el slug o issue del plan siguiente como requisito del PR.

2. **Docblocks y mensaje de commit prometen más de lo que el código cumple.** Es el mismo defecto que la objeción 7 de Copilot dio por resuelto.
   - El docblock de `RutaSegura` (línea 740) y el de `ParchearPorAncla::leer` (línea 983) dicen «no sigue enlaces estáticos ni pisa un destino que cambió». Una lectura no pisa nada, y `aplicar()` sí puede pisar en la ventana (a).
   - El docblock de `deshacer()` (línea 1206) abre con «ni pisa un destino que cambió», aunque más abajo admite (b).
   - El mensaje de commit del paso 5 dice «ni pisa un destino que cambió».

   **Corrección:**
   - En `RutaSegura` y `ParchearPorAncla::leer`: «Lee sin seguir enlaces estáticos y rechaza un archivo que cambió entre el lstat y el fopen; no protege contra el cambio concurrente de un directorio ancestro (riesgo aceptado).»
   - En `deshacer()`: «No sigue enlaces estáticos; la restauración no pisa un destino que cambió desde el lstat de reemplazar(); el borrado no comprueba el inodo (pendiente).»
   - Mensaje de commit: «…no sigue enlaces estáticos y revalida el destino dentro de cada escritura (crear con link sin pisar, reemplazar con rename revalidado)…».

   Esto no cambia el código ejecutable ni el rojo.

3. **Cambio de comportamiento en `scaffold new`/`add`/`upgrade` sin comprobar.** `ParchearPorAncla` y `Meta::guardar` pasan a rechazar cualquier ruta que sea un enlace o cruce uno bajo `destino`. Si la plantilla del scaffold trae enlaces versionados que un preset parchea (el archivo o un directorio intermedio), `scaffold new` fallará. El plan delega esos tests al CI remoto (línea 1405) y no mide el caso.
   **Corrección:** agregar al paso 4, antes del commit, este verde:
   `bash "$S/verificar.sh" i141-fix-module-add-atomico-r5 2 'l=$(git ls-files -s | awk "\$1==\"120000\"{print \$4}"); printf "%s\n" "$l"; for a in $(git grep -hoE "new ParchearPorAncla\(.?[^,]+" -- presets generador | grep -oE "[\"'"'"'][^\"'"'"']+[\"'"'"']" | tr -d "\"'"'"'"); do for e in $l; do case "$a/" in "$e"/*) echo "PARCHE BAJO ENLACE: $a ($e)"; exit 1;; esac; done; done'`.
   Si sale 1, `bloqueo.md` y PARA. Anotar en Diagnóstico qué enlaces versionados hay.

4. **La costura estática puede contaminar los tests siguientes.** En «escribirConDiario escribe los parches antes que bootstrap/providers.php…» (líneas 370-375), `RutaSegura::observar(...)` se registra antes del `chmod(..., 0o444)`, fuera del `try`. Si el `chmod` lanza, el observador queda puesto en el resto de la suite, que falla en cascada con un síntoma ajeno.
   **Corrección:** mover el `chmod("{$dir}/bootstrap/providers.php", 0o444);` delante de `RutaSegura::observar(...)`, o meter ambos dentro del `try`, conservando el `finally`. Como el plan prohíbe ajustar tests después de escribirlos, esto tiene que corregirse en el plan antes de sellar.

CRITICA: OBJECIONES
