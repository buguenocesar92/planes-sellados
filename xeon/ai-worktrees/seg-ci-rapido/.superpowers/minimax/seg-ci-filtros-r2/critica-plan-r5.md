Leí el plan y lo contrasté con el código del árbol de trabajo: `ci.yml`, `tools/ci/*.sh`, `JobsLivianosEnGitHubTest.php` y `ReleaseSinRepetirLaSuiteTest.php`. No pude correr comandos (Bash está desactivado en esta sesión), así que lo que sigue sale solo de leer los archivos.

**Lo que se confirma en el código:**
- Rutas y patrones citados existen: `ReleaseSinRepetirLaSuiteTest.php:327-331` (bash con `ExecutableFinder`) y `:369-371` (`false` quita la variable del entorno), `lint-workflows.sh`, y la lista ampliada en `JobsLivianosEnGitHubTest.php:31`.
- Los jobs `cambios` (`ci.yml:257-277`) y `ci-listo` (`ci.yml:1762-1774`) están como pide el plan.
- `seguridad`, `redis-reinicio` y `escenarios-terreno` no tienen `needs`, así que el salto por `pest=false` no los arrastra.
- `redis-reinicio` filtra a nivel de paso (`ci.yml:1055`), no de job: queda `success` y `ci-listo` no lo rechaza.
- El cruce `pest=false` + `terreno=true` no puede ocurrir: ningún prefijo de `EXENTOS_DE_PEST` calza con la regex de `ci.yml:1169`. Con `--no-renames`, un renombre desde `android/` lista el origen y deja `pest=true`.
- Los tres desvíos del código que el plan dice corregir siguen ahí, así que la especificación hace falta tal cual:
  - `cambios-por-ruta.sh:33` usa `= main` en vez de `!= develop`.
  - `ci-listo.sh:39,55,72` corta en el primer error en vez de acumular.
  - `ci-listo.sh:64-66` acepta `probado=true` para cualquier job, no solo los de `PARES_DE_SALTO`.

**Objeciones:**

1. **El candado de deriva está descrito dos veces y las dos no coinciden.**
   - `plan.md:227-231` recorre `tests/**` con `{php,sh,js,mjs,ts,py}` y `tools/**` con `{sh,php,js,mjs,ts,py}`.
   - `plan.md:235-237` recorre `tests/**/*.php`, `tests/js/**` y `tools/**` sin extensiones.
   - Los casos de control también se reparten entre los dos párrafos: `:232-234` y `:243`, `:252-254`.
   - Un implementador literal puede elegir cualquiera de las dos. **Corrección:** fusionar todo en un solo bloque «Candado de deriva» con una tabla `directorio → extensiones` (la de `:227-231`, que es la más amplia), las tres reglas (prefijo literal, ruta armada, recorrido amplio) y una única lista de controles. Borrar la otra versión.

2. **La corrección de comentarios en `ci.yml` no se puede verificar.**
   - `ci.yml:4-6` todavía dice «El push directo a develop NO gasta CI», y ningún test ni comando lo comprueba.
   - Además, `ci.yml:233-235` dice que el artefacto `ci-arbol-*` no lo deja «una corrida que se saltó la suite». Con el filtro eso pasa a ser falso: un PR a develop con jobs saltados por `cambios` igual lo sube (la condición de `:237` y `:246` solo mira `probado`). No es dañino, porque la release exige `success`, pero el comentario engaña.
   - **Corrección:** agregar a `FiltrosPorRutaDelCiTest.php` tres aserciones:
     - `expect(file_get_contents($ci))->not->toContain('El push directo a develop NO gasta CI')`;
     - que el texto contenga `tools/ci/cambios-por-ruta.sh` (ya está en `:74`);
     - que el comentario de `:233-235` diga que un PR filtrado también deja la constancia y que la release la descarta porque exige `success`.

   Esa nota se agrega solo como comentario; la lógica de `ya-probado` no se toca.

3. **El mensaje «relanzar la corrida» manda a hacer algo que no arregla nada.**
   - El diff de un mismo commit es determinista, así que relanzar da el mismo resultado.
   - Por el punto de arriba, el caso además no puede ocurrir con la lista cerrada actual. Si algún día ocurre, será porque se amplió `EXENTOS_DE_PEST` mal.
   - **Corrección** del texto en `plan.md:102` y del caso en `:200-201`:
     - mensaje: `::error::e2e-android skipped (tests saltado por pest=false con terreno=true: EXENTOS_DE_PEST choca con cambios-terreno; corregir la lista o correr con workflow_dispatch)`;
     - el test exige `toContain('EXENTOS_DE_PEST')` en vez de `relanzar`.

4. **No queda claro qué se imprime en stdout cuando hay rechazos.**
   - `plan.md:113-115` dice que cada job rechazado produce exactamente una línea `::error::` y que «si no, 0 e imprime una línea por job».
   - No dice si los jobs en `success` imprimen su línea cuando otro job falla, ni en cuál de las dos pasadas.
   - **Corrección:** fijar que la segunda pasada imprime siempre una línea por job de `NECESIDADES`: `<job> success`, `<job> skipped <motivo>` o la línea `::error::` del rechazo. Agregar un caso: un `failure` → stdout tiene exactamente `count($jobs)` líneas y `tests` aparece una sola vez como primer campo.

5. **Contradicción en los errores sin job.**
   - `plan.md:107-109` dice «Sale 1 con `::error::<job> <result>` si `NECESIDADES` está vacío…, o si falta la clave…».
   - `plan.md:47` fija en cambio `::error::NECESIDADES inválidas` y `::error::<clave> missing`.
   - **Corrección:** en `:107-109`, reemplazar «con `::error::<job> <result>`» por «con los textos fijos de la nota de Diagnóstico (`::error::NECESIDADES inválidas`, `::error::<clave> missing`)». Decir también si la clave faltante se acumula o corta. Recomiendo que corte: sin `cambios` no hay base para juzgar los saltos.

CRITICA: OBJECIONES
