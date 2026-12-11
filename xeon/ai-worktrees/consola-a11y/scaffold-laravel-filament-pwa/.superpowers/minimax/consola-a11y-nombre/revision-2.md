**Revisión — ronda 2 — `consola-a11y-nombre`**

El código cumple el plan, pero la verificación final de `tests/Generador` sigue en rojo en `verificacion.txt` y no se volvió a correr ni se anotó como fallo previo.

Lo que sí está conforme, contrastado con el diff:
- **Blobs:** `Eventos.tsx` es `ab501ad` y `Eventos.test.tsx` es `97df6bf`, como pide la tabla del plan. En `Eventos.tsx` cambian solo la línea del `aria-label` y su comentario.
- **Prueba Pest:** las aserciones son las del plan. La única diferencia son las comillas simples en `'toContain(visible)'`, que exige `pint` y no cambia lo que se comprueba.
- **Rojo y verde:** el rojo quedó registrado por la razón correcta (las dos pruebas fallan por «no empieza por el texto visible» y por archivo inexistente) y el verde de la tarea 1 sale con código 0.
- **Resto de verificaciones:** `pint --test`, `red-team-fuzzer` y `universal-pattern-detector` terminan en 0.
- **Commit y alcance:** un solo commit, en español, sin atribución a IA, con solo los tres archivos del plan.
- **Seguridad:** sin hallazgos; el cambio es un texto de atributo y pruebas que leen archivos locales.

No pude listar el directorio de estado (el hook bloquea `Glob`), así que busqué la anotación de fallos previos por nombre: `bloqueo.md`, `previos.md` y `notas.md` no existen.

## Cambios requeridos

1. **[REPETIDO]** `.superpowers/minimax/consola-a11y-nombre/verificacion.txt:107-795` — `~/bin/carga-segura consola-a11y -- ./vendor/bin/pest tests/Generador` termina con `exit=1` (3 fallos, 479 avisos). El plan exige código 0, o que los fallos previos queden comprobados y anotados. Es el mismo ítem 2 de la revisión 1; desde entonces solo se re-corrieron `pint` y el Pest de la tarea 1 (líneas 815-827).

   Los tres fallos son:
   - `tests/Generador/ElProyectoGeneradoTraePwaYTiempoRealTest.php:179` — `composer validate` dice que el lock no está al día.
   - `tests/Generador/UsarPaqueteCompartidoNoDuplicaRepositoriosTest.php:140` — mismo error de `composer validate`.
   - `tests/Generador/Nucleo/ComandoNewTest.php:495` — `npm install --package-lock-only` sale con 1 (`Cannot read properties of null (reading 'edgesOut')`).

   Por su mensaje parecen de entorno y ajenos a los tres archivos del diff, pero eso no está demostrado.

   Corrección esperada, sin tocar ni relajar ninguna prueba y sin borrar `Eventos.test.tsx`:
   - Demostrar que son previos: correr los tres archivos en un checkout de `f3e4408` (o con `git stash push -u -m <etiqueta>` y `git stash apply <sha>`, nunca `stash` a secas) y registrar la salida con `verificar.sh`.
   - Si fallan igual sin el cambio, anotarlos como previos en `.superpowers/minimax/consola-a11y-nombre/`, con el error literal de cada uno.
   - Volver a registrar con `bash $S/verificar.sh consola-a11y-nombre final '~/bin/carga-segura consola-a11y -- ./vendor/bin/pest tests/Generador'`, de modo que el último registro sea verde o tenga solo esos tres fallos ya anotados.
   - Si alguno no falla sin el cambio, no es previo: escribir `bloqueo.md` con el error literal, como manda el plan.

2. **[REPETIDO]** `.superpowers/minimax/consola-a11y-nombre/verificacion.txt:106` — queda un `### VERIFICAR inicio tarea=final` de `pest tests/Generador` sin su `fin` (corrida interrumpida, ítem 1 de la revisión 1). Se resuelve con la misma re-corrida completa del ítem 1; no requiere cambio de código.

VEREDICTO: CAMBIOS
