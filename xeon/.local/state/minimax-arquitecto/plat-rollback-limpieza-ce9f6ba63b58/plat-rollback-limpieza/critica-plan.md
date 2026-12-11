Encontré 4 objeciones. La primera es grave: dos de los tres tests nuevos fallarían en el CI aunque el código estuviera bien.

1. **Grave: los dobles de prueba usan `#!/bin/bash` y esa ruta no existe en la imagen de bats del CI.**
   - **Dónde:** `aceptacion/vuelta-atras-imagen-local.bats:52,69,70,71` (los falsos `docker`, `git`, `sleep` y `curl`) y `aceptacion/limpieza-ghcr-dueno.bats:39` (el falso `gh`).
   - **Por qué falla:** el CI corre `make deploy-test` (`.github/workflows/ci.yml:309-310`), que ejecuta `docker run … bats/bats:1.11.0 /code/deploy/tests` (`Makefile:138`). Esa imagen parte de la imagen oficial `bash`, que instala bash en `/usr/local/bin/bash` y no en `/bin/bash`. Lo afirmo de memoria, no lo comprobé en la imagen. Por eso ningún test de `deploy/tests` usa `#!/bin/bash` en sus falsos: `vigencia-imagenes.bats:36` usa `#!/usr/bin/env bash` y `monitoreo.bats:298` usa `#!/bin/sh`.
   - **Qué pasaría:**
     - En el CI, los falsos no se ejecutarían (código 127).
     - Caerían los casos 1 y 2 de la vuelta atrás y los casos 1, 2 y 4 de la limpieza.
     - El caso 3 de la limpieza pasaría por la razón equivocada: el `gh` roto dispara igual «No se pudo consultar el tipo».
     - En el Xeon, donde `/bin/bash` sí existe, todo saldría verde. Las verificaciones locales de las tareas 1 y 2 y la final («65 ok») no lo detectan. Como el CI no daría 65 `ok`, el plan ya prevé que el arquitecto lo registre en `bloqueo.md` y lo corrija con un plan nuevo: es un fallo previsible.
   - **Corrección exacta:**
     - Cambiar las cinco cabeceras a `#!/usr/bin/env bash`.
     - Regenerar las líneas 6 y 7 de `esperado.sha256`.
     - Antes de sellar, el arquitecto corre `docker run --rm --network none -v "$PWD:/code:ro" bats/bats:1.11.0 /code/deploy/tests` sobre el prototipo (el constructor no tiene Docker) y anota el resultado en el diagnóstico. Sin eso, la línea base de «12 ok» no vale para el CI.

2. **El constructor no puede corregir un comentario que quedará falso.** `.github/workflows/limpieza-ghcr.yml:56` dice «En la ejecución programada no hay input: ahí se borra de verdad.». Al quitar `schedule:`, ya no hay ejecución programada. El sha256 fijado le impide al constructor arreglarlo.
   - **Corrección:** agregar al Cambio de la Tarea 2 que esa línea pase a `          # Sin input (no debería ocurrir: solo hay workflow_dispatch) se borra de verdad; correr siempre primero con simular=true.`, o eliminarla. Regenerar la línea 3 de `esperado.sha256`.

3. **Hay comprobaciones de otras tareas dentro de la Verificación de la Tarea 2, y el constructor podría intentar ejecutarlas.** El párrafo de `plan.md:212-221` mezcla el CI de la Tarea 3 (job `construir` de `imagen-monitoreo.yml`) y el de la Tarea 1 (Pest «vuelve a la versión anterior…», sus 4 variantes).
   - **Corrección:** moverlo a una sección propia, «Verificación en CI (solo el arquitecto, tras el PR)», después de «Verificación final». Indicar que el constructor no hace nada de eso.

4. **Los criterios del CI no se pueden verificar en el orden en que están escritos.** «65 `ok` en el job `shell`» y «`passed` y no `skipped`» dependen de que alguien publique la rama y abra el PR. El plan dice «Sin push», y el `CLAUDE.md` del repo prohíbe `git push` sin que César lo pida.
   - **Corrección:** declarar en «Pendiente» quién publica la rama y abre el PR a develop: el arquitecto, con la autorización de César. Agregar que, hasta que eso ocurra, el cambio queda «verificado en local, no en CI».

Lo que sí resiste el contraste:
- Las líneas citadas existen y coinciden con el plan:
  - `imagen-registro-accesos.yml:525` y `:604` (registro-accesos).
  - `limpieza-ghcr.yml:25-26`, `:63`, `:69` y `:176`.
  - `imagen-monitoreo.yml:42`.
  - `LimpiezaGhcrTest.php:11` y `:157-161`.
  - La línea `:109` de `WorkflowVuelveAtrasTest.php` de registro-accesos.
- Los awk de los tests encuentran el paso real del workflow y la función `volver_atras`.
- Los nombres en las expresiones del paso rojo coinciden con los `@test`.
- Los cambios no rompen `monitoreo.bats`: el fijador no lleva `run: |` y el paso «Bajar la imagen publicada» se conserva.
- `.superpowers/` está en `.gitignore`, así que `comprobar.sh` no se marca a sí mismo como cambio fuera del plan.
- Sin riesgos de inyección, IDOR, SSRF ni exposición de secretos en lo que cambia.

No verifiqué que la imagen del CI no traiga `/bin/bash`, ni el total de 53 tests de la línea base: no tenía shell en esta revisión.

CRITICA: OBJECIONES
