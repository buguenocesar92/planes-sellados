# Anexo: revisión ronda 1 (preservada el 11-dic-2026)

Copia íntegra de `revision-1.md` (la revisión de la ronda 1 de este carril, veredicto CAMBIOS).
Se preserva porque el re-sellado del 11-dic (para corregir `base.txt`, que apuntaba al HEAD y
dejaba el diff vacío) borra `revision-*.md` del estado y del worktree. Los tres hallazgos se
corrigieron en los commits `4cdc717` y `731fead` (ver `construye-2-claude.log`).

---

Hay tres desviaciones de las reglas del plan, todas en `src/Candados/HerramientasConectadas.php`. En cada caso el candado da un resultado equivocado.

**Lo que está conforme:**
- Los tests de aceptación de las tres tareas están copiados tal cual del plan, igual que las fixtures.
- La fachada queda fuera de `todos()` y lleva el párrafo pedido.
- El README dice ahora «ocho de los trece» y «cinco restantes», que es la cuenta correcta.
- El CHANGELOG trae una viñeta por candado.
- En `verificacion.txt` las salidas coinciden con lo que el plan espera: 14, 7 y 49 tests pasados (con los 7 nuevos de `MetacandadosSinLaravelTest`). El CI del PR #18 pasó con `headRefOid = HEAD`. `pint`, `composer audit` y los dos escáneres terminaron con salida 0, y el detector de patrones solo dejó avisos de nivel BAJO.
- No encontré cambios fuera de alcance, secretos en el código ni vectores de inyección, IDOR o SSRF.

**Problemas:**

1. **Falta detectar `continue-on-error: true` a nivel de job.** Está en `src/Candados/HerramientasConectadas.php:396-401` y `:421`.
   - **Qué pasa:** el código busca la clave del job con `^(\s+)[\w.-]+:\s*$` y `strlen($m[1]) <= 2`, y solo mira las claves que están exactamente en `$sangriaJob + 2`. Eso solo funciona si el YAML usa sangría de 2 espacios. Con sangría de 4 (`    pruebas:` bajo `jobs:`) no encuentra la clave del job y devuelve `false`.
   - **Consecuencia:** un job con `continue-on-error: true` deja el candado en verde aunque el pipeline no se detenga. La regla 4 del plan pide revisar tanto el paso como el job.
   - **Corrección:** ubicar la línea `^jobs:\s*$`. Tomar como sangría de job la de su primera clave hija no vacía. Desde la línea de la ocurrencia, subir hasta la clave que tenga exactamente esa sangría. Considerar claves directas del job las que estén en la sangría de la primera clave hija de ese job, sin el `+2` fijo.
   - **Test:** agregar `tests/Fixtures/Herramientas/NoCumple/workflows-job-continua/ci.yml`, con sangría de 4 espacios y `continue-on-error: true` como clave directa del job. El test debe esperar `toThrow(AssertionFailedError::class, 'continue-on-error')`. Va en un archivo nuevo (p. ej. `tests/Candados/HerramientasConectadasBordesTest.php`) para no tocar el test literal.

2. **Quitar comentarios borra contenido real.** Está en `src/Candados/HerramientasConectadas.php:222`.
   - **Qué pasa:** si la línea tiene cadenas entre comillas y además un comentario, se guarda `substr($limpia, 0, $corte)`, es decir, la versión en la que las cadenas ya se reemplazaron por `''`.
   - **Consecuencias:**
     - `- 'vendor/larastan/larastan/extension.neon' # motivo` da el falso positivo «no incluye Larastan».
     - `run: "composer audit --format=plain" # x` desaparece y da el falso «ningún workflow corre composer audit».
   - El plan pide quitar las cadenas solo para no confundir con un comentario el `#` que va dentro de una cadena, no para borrarlas del contenido.
   - **Corrección:** como `sinCadenas()` sustituye cada cadena por `''` y cambia los desplazamientos, ubicar el `\s#` recorriendo la línea original y saltando los tramos entre comillas. Luego cortar la línea **original** en esa posición.
   - **Test:** dos fixtures nuevas con un caso que cumple:
     - un `phpstan.neon` con el include de Larastan entre comillas y un comentario al final, que debe pasar;
     - un `ci.yml` con `run: "composer audit --format=plain" # comentario`, que debe pasar.

3. **El baseline se busca fuera de `includes`.** Está en `src/Candados/HerramientasConectadas.php:65-69`.
   - **Qué pasa:** la regex de baseline se aplica a cualquier elemento `- ` del archivo, no solo a los de `includes`.
   - **Consecuencia:** `excludePaths: - tests/baseline-fixtures` o `paths: - app/baseline` dan el falso positivo «incluye un baseline». La regla 2 del plan dice «un elemento de `includes` cuyo archivo contiene `baseline`».
   - **Corrección:** limitar la búsqueda al bloque `includes:`, es decir, las líneas con más sangría que `^\s*includes:\s*$` hasta la siguiente línea no vacía con sangría igual o menor.
   - **Test:** una fixture que cumple, con Larastan, nivel 8 y `excludePaths:` con `- tests/baseline-fixtures`. Debe pasar.

VEREDICTO: CAMBIOS
