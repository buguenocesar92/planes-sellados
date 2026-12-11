Verificación completa y coherente con el diff: rojo con exit=2 por comando inexistente, verde 22/22, suite 940 en verde, PHPStan sin errores, Pint limpio, ambos escáneres con 0 ALTO, sin cambios en `composer.*` y árbol limpio. Los dos ítems de la revisión 1 (escáneres) están corregidos. El test de aceptación coincide con el del plan y no hay archivos fuera de alcance.

Quedan dos defectos reales contra el punto 5 del plan («un archivo rechazado no detiene a los demás», «nunca se imprime el cuerpo»). Los deduje leyendo el código; no se ejecutaron.

1. **`app/Services/Contenido/ImportadorDeCasosMarkdown.php:82-95` (y el `catch` de `:46`) — un archivo que no es UTF-8 válido aborta toda la importación.**
   - Qué está mal: un `.md` en Latin-1 con una tilde en `title` o en el cuerpo llega a `Caso::query()->create()`, y el cast `array` lanza `JsonEncodingException` (es `RuntimeException`). El `catch (InvalidArgumentException|CasoInvalido)` no lo cubre, así que sube hasta `ContenidoImportarCasos.php:29`. El comando corta sin procesar los archivos siguientes y sin imprimir las líneas de los ya creados.
   - Corrección: tras el `file_get_contents` de `:82`, añadir `if (! mb_check_encoding($contenido, 'UTF-8')) { throw new InvalidArgumentException('el archivo no es UTF-8 válido'); }`.

2. **`app/Services/Contenido/ImportadorDeCasosMarkdown.php:46` y `:168-170`, con `app/Console/Commands/ContenidoImportarCasos.php:29-30` — un error de base de datos imprime el cuerpo y detiene el resto.**
   - Qué está mal: `slug` y `categoria` son `string` (VARCHAR 255) en la migración, y el lector no limita su largo. Un `category` de 256 caracteres, o un slug válido de más de 255, provoca `QueryException`, que también es `RuntimeException`. El comando la atrapa y hace `$this->error($e->getMessage())`; ese mensaje trae el SQL con los valores interpolados, incluido el JSON de `cuerpo`.
   - Corrección (a): en `leerCabecera`, rechazar `slug` y `category` de más de 255 caracteres con `InvalidArgumentException("{$clave}: más de 255 caracteres")`, usando `mb_strlen`.
   - Corrección (b): en el bucle de `importar()` (`:42-49`), añadir un segundo `catch (\Throwable)` que registre `rechazado` con motivo fijo `'no se pudo guardar el caso'`. Nunca `$e->getMessage()`.
   - Tras (b), el `catch (RuntimeException)` del comando solo recibe los dos errores de directorio y de límite de 200.

3. **Faltan tests para los ítems 1 y 2.**
   - Dónde: archivo nuevo `tests/Feature/Contenido/ImportarCasosMarkdownBordesTest.php`. El test de aceptación no se toca.
   - Helper: uno propio con otro nombre; `casoMarkdownDePrueba` no se puede redeclarar ni existe al correr este archivo solo.
   - Caso (a): `a-malo.md` con `title: "Caf\xE9"` más `b-bueno.md` válido. Debe dar `rechazado a-malo.md`, `creado b-bueno.md`, `assertFailed()` y un único `Caso`, el bueno.
   - Caso (b): `a-malo.md` con `category` de 256 caracteres y cuerpo `TEXTO-QUE-NO-DEBE-SALIR`, más `b-bueno.md`. Mismas aserciones y además `doesntExpectOutputToContain('TEXTO-QUE-NO-DEBE-SALIR')`.
   - Caso (c): igual que (b) con un slug de 256 caracteres `a`.
   - Registro: rojo y verde con `verificar.sh importar-casos 1 [--rojo] '<comando pest sobre ese archivo>'`, y volver a registrar el verde del test de aceptación.

Observación que no bloquea ni pide cambio: `guardar()` (`:253`) decide `completado` mirando solo `titulo` y `cuerpo`, como dice literalmente el plan. Un borrador con `resumen` en ese idioma pero sin título ni cuerpo vería su resumen reemplazado. Si se quiere cerrar, es decisión de plan, no del constructor.

VEREDICTO: CAMBIOS
