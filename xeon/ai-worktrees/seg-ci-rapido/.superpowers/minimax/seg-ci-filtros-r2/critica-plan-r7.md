Crítica del plan `seg-ci-filtros-r2`: lo contrasté con `ci.yml`, `tools/ci/*.sh`, `JobsLivianosEnGitHubTest.php` y `tests/Unit/FiltrosPorRutaDelCiTest.php` del árbol de trabajo. Bash estaba deshabilitado, así que no corrí greps ni comandos: las mediciones del plan basadas en grep («0 coincidencias», «7 archivos») no las pude repetir.

**Lo que se sostiene.** El diseño de jobs y la lógica de saltos son coherentes con el código real:
- `cambios`, `tests`, `e2e`, `vision` y `transcriptor` llevan el `if` literal pedido (`ci.yml:283`, `:586`, `:926`, `:963`). `ci-listo` está en `ci.yml:1762-1774`.
- `redis-reinicio` filtra por paso y no por job (`ci.yml:1055`), así que en un PR filtrado termina en `success`.
- `escenarios-terreno` no tiene `if` (`ci.yml:1639`).
- El acoplamiento con el emulador es real (`ci.yml:1185`) y la regex de `cambios-terreno` (`ci.yml:1169`) no toca ningún prefijo de `EXENTOS_DE_PEST`.
- La línea 436 de `tools/demo/verificar-calidad.sh`, que el plan cita como comentario, sí es comentario.

**Objeciones:**

1. **El delta entre el test existente y la especificación está muy incompleto.** El plan dice que la crítica r1 encontró 4 defectos y que «la especificación ya los corrige». Al abrir el test aparecen muchos más. Un implementador que solo «revisa lo existente» va a dejar la mayoría, porque el comando de la Tarea 1 pasaría igual. Divergencias que verifiqué:
   - **Comentario mal definido** (`:344`): `/^\s*(?:\*|\/\/|\/\*|#)/` trata `#[` como comentario. La especificación dice que no.
   - **R2** (`:351`): el delimitador es opcional (`[\'"\/]?`) y la especificación lo exige. Además falta la primera regex de R2, la de la ruta armada `'vision'.'/app'`.
   - **R3** (`:354`):
     - `base_path\(\s*[\'"\']\s*\)` no calza `base_path('')`.
     - Falta `dirname(__DIR__)` sin N.
     - R3 se aplica a todos los directorios, no solo a `tests/**` y a los archivos de Vitest. Así `tools/auditar.sh:124` (`git ls-files`) podría caer.
   - **Recorrido de archivos** (`:365-381`):
     - No salta `node_modules`, `vendor`, `.git`, `playwright-report` ni `.auth`.
     - Filtra solo `.php`/`.test.*`/`.vitest.*` en todos los directorios, así que no lee `sh js mjs ts py` de `tests/**` ni de `tools/**`.
     - En cambio, sí lee `.php` de `resources/`, `e2e/` y `tools/`, en contra de la tabla.
   - **Faltan los controles con archivos temporales**: los 11 casos detectados y los 2 no detectados.
   - **Falta el caso de estructura** «`EXENTOS_DE_PEST` contra la regex de `cambios-terreno`» (`preg_match("/grep -Eq '([^']+)'/")`).
   - **`PARES_DE_SALTO`** (`:334`) se compara con `toContain` literal. La especificación pide decodificarlo y comparar el objeto.
   - **No se cobran los comentarios de `ci.yml`**: siguen sin corregir en el árbol. El texto «El push directo a develop NO gasta CI» está en `ci.yml:5`, y el comentario de la constancia `ci-arbol-*` (`ci.yml:233-235`) no menciona el PR filtrado.
   - **Casos de `ci-listo` mal escritos o ausentes:**
     - `:246` usa `cambios-terreno.outputs.android`, que la especificación prohíbe.
     - `:249` espera `relanzar` y la especificación pide `EXENTOS_DE_PEST`.
     - `:253` solo prueba `[]` vía `json_encode`: faltan `''` y `'no-json'` crudos, y el texto `::error::NECESIDADES inválidas`.
     - Faltan `redis-reinicio`/`seguridad`/`escenarios-terreno` con probado=true, la matriz por par, «`tests` failure + `e2e-android` skipped» y los conteos de líneas.
   - **Casos de `cambios-por-ruta.sh` incompletos:**
     - Falta el caso b2.
     - La comprobación de «ninguna ruta de `FAKE_CAMBIOS` en la salida» solo busca `vision/app/caras.py` (`:144`).
     - `FAKE_FALLA` va como `'0'` y no como `false`.

   **Corrección:** reemplazar el párrafo «El constructor revisa lo existente…» por «`tests/Unit/FiltrosPorRutaDelCiTest.php` se reescribe completo desde la especificación; lo existente sirve solo de referencia». Añadir la lista de arriba como checklist obligatorio en `commits.md`, una línea por punto, marcando cada uno.

2. **Hay una aserción que pasa aunque el código esté mal.** `FiltrosPorRutaDelCiTest.php:278` exige `not->toContain('::error::x')` en todos los casos, pero ningún caso inyecta `result: "::error::x"`. Hoy pasaría aunque `ci-listo.sh` reimprimiera el `result` crudo. **Corrección:** el plan ya describe ese caso («`tests` con `result: "::error::x"` → 1»), pero no lo incluye en la lista de casos de la línea 204-220. Agregarlo ahí de forma explícita, con salida 1, stdout+stderr sin `::error::x`, y una línea `::error::tests desconocido`.

3. **El orden de las líneas de salida de `ci-listo.sh` queda ambiguo.** Con dos pasadas que acumulan, la especificación no dice si cada pasada imprime al vuelo, que deja las líneas agrupadas por pasada y no por job, ni dónde se imprime la línea de un job aceptado. Las dos lecturas pasan los tests, pero el log de «CI listo» cambia según cuál se elija. **Corrección:** «Las dos pasadas solo calculan; al final se imprime una línea por job, en el orden de `jq -r 'keys[]'`, con el veredicto de la primera pasada que lo rechazó o, si ninguna, `success`/`skipped <motivo>`».

4. **Hay un criterio de verificación que no puedo comprobar.** El comando exige `~/.local/share/arquitecto-carriles/lint-workflows.sh`, pero el plan no dice qué valida ni cuál es su salida esperada. Si falta, la salida es 3, que va a `bloqueo.md`. **Corrección:** citar en el plan qué invoca (actionlint sobre `.github/workflows/*.yml` u otra cosa) y su salida medida sobre develop. Así un rojo de ese script se puede atribuir a este cambio y no al estado previo.

5. **Falta una nota de riesgo menor en «Fuera de alcance».** Si el job `cambios` falla por el runner, los pesados corren todos por fallo abierto, pero «CI listo» queda rojo por `cambios failure`. Es el comportamiento pedido (caso «`cambios` failure → 1»), pero contradice el «fallo abierto hacia probar» que el propio plan invoca, y nadie sabrá que hay que relanzar. **Corrección:** añadir en «Fuera de alcance» o en el comentario de cabecera de `ci-listo`: «si `cambios` falla, la corrida prueba todo pero CI listo queda rojo: relanzar».

CRITICA: OBJECIONES
