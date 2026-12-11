## Crítica del plan `generar-artefactos-qa`

Contrasté el plan con el código real y casi todo cuadra:
- **Manifiestos:** los campos, etiquetas, reglas y el orden de `validations[0]` en `radio_km` coinciden con lo que usa el test.
- **Máquina de estados:** `remate_cierre.machine.json` tiene `initial: borrador`, y `publicar` y `cancelar` parten de `borrador`. Por eso las constantes son `["publicar","cancelar"]` y `["agotar","vencer"]`.
- **Paso de `CiDelNucleoTest`:** `ordenesDe` devuelve un string (`tests/Generador/CiDelNucleoTest.php:57-60`), así que `toContain` busca una subcadena. Eso hace que `'… --check'` encuentre `--check --json` en `esquemas-ui.yml:49`. El ancla de la Tarea 2, paso 3, existe en `:376`.
- **Workflow:** las líneas de `paths` que cita la Tarea 2 están en `.github/workflows/esquemas-ui.yml:9` y `:15`.
- **Test de aceptación:** los 4 dígitos verificadores del test son correctos (los calculé a mano). Un nombre de test por cada `test(` da 13, que es lo que exige el `# pass 13`.
- **Dónde viajan los artefactos:** `Exclusiones.php` no excluye `docs/demos` (solo `docs/superpowers` en `:97`). No hay `tsconfig.json` en la raíz.

Quedan tres objeciones:

1. **Nada comprueba la prohibición de template literals.** Las líneas 158-159 prohíben emitir `` ` `` en el spec y en el guion, pero ni el test congelado ni las verificaciones del paso 5 lo miden. Un generador que arme la ruta con `` `/consola/${dbTable}/crear` `` pasaría todo en verde, y eso es justo lo que `literal()` intenta evitar (inyección de texto del manifiesto en código ejecutable).
   **Corrección:** agregar al paso 5 de la Tarea 1:
   `bash $S/verificar.sh generar-artefactos-qa 1 '! grep -l "\`" tests/e2e/generated/*.spec.ts docs/demos/*.demo.mjs'`

2. **Los RUT «sintéticos» son RUT reales.** La sección «Datos de cliente: no» (líneas 49-51) dice que todos los valores son sintéticos. Pero un RUT con dígito verificador válido y cuerpo entre 10.000.000 y 25.999.999 está casi seguro asignado a una persona natural real. Ese RUT queda versionado en `tests/e2e/generated/ficha_comercio.spec.ts`, viaja a cada proyecto generado y aparecería en los videos grabados con el guion de demo-engine. Ley 21.719 pide minimización; además el campo es «RUT del comercio», y los RUT de empresa suelen ser de 50.000.000 hacia arriba.
   **Corrección (eligir una):**
   - **(a)** Cambiar el rango a uno de persona jurídica (por ejemplo `76_000_000 + Math.floor(r() * 1_000_000)`). Esto obliga a ajustar también el test congelado, línea 313, y la especificación, líneas 75 y 84.
   - **(b)** Si se mantiene el rango, reescribir «Datos de cliente» para decir que el RUT es calculado pero puede coincidir con uno real, y exigir esa misma frase en `reporte.md`.

3. **No está claro cómo se emiten los botones de transición.** La línea 191 pide constantes con los *nombres* (`VISIBLES_EN_INICIAL`). La línea 195 pide buscar cada botón por `literal(label ?? nombre)`. Un implementador literal puede emitir `for (const n of VISIBLES_EN_INICIAL)` y perder el `label`. El test no lo detecta, porque en `remate_cierre` ninguna transición tiene `label`.
   **Corrección:** decir de forma explícita que las aserciones se emiten **desenrolladas**, una línea por transición con su `literal(label ?? name)`, y que las constantes son solo documentación, sin usarse en un bucle.

CRITICA: OBJECIONES
