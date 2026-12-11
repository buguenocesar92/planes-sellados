Revisé el plan contra el código. Los dos agentes de apoyo no tenían shell, así que todo sale de leer los archivos (Read/Glob); no ejecuté shellcheck, bats ni actionlint.

**Lo que confirmé**

- **Los 16 sitios SC2337 coinciden letra por letra con la tabla:** `deploy/instalar.sh:216`, `deploy/monitoreo/isla-monitoreo.sh:187`, `enviar-informe.sh:31`, `instalar-notebook.sh:78,124`, `respaldo-pull.sh:14`, `restaurar-desde-notebook.sh:37`, `verificar-respaldo-local.sh:29,68`, `restaurar-graneros.sh:146`, `restore-ensayo-integracion.sh:76,82,87`, `poner-credenciales.sh:90`, `tools/auditar.sh:172,180`.
  - Los 11 guiones tienen `pipefail`.
  - En esos 11 no hay otra tubería a `grep -q/-m/-L` fuera de comentarios (`restaurar-graneros.sh:244` es un comentario).
  - Todos son `#!/usr/bin/env bash`, así que `< <(…)` no rompe ninguno. El sitio 14 con `printf` en la sustitución de procesos no deja el secreto en disco.
  - `solo-16-lineas.sh` existe y exige justo los 16 cambios, uno a uno y con la misma sangría.
- **Cómo corre en CI:** `Makefile:115-116` (shell-lint) y `Makefile:135-138` (deploy-test, que monta `/code/deploy/tests`) coinciden con lo que dice el plan. El job `shell` de `ci.yml:299-316` los corre.
- **Workflows:** `IMAGEN` y `repository_owner` solo están en `imagen-registro-accesos.yml:45,308` e `imagen-escaneo-archivos.yml:46,312`.
  - Las líneas de `env.IMAGEN` en `construir` y `${IMAGEN}` en `desplegar` aparecen solo después de los puntos de inserción.
  - `construir` empieza con `- uses: actions/checkout` (`:153`/`:154`) y no tiene `env:` de job ni `container:`.
  - En `desplegar`, «Aislar» está en `:323` y «Entrar» en `:326` (escaneo `:327`/`:330`).
  - Ningún workflow reusable recibe `IMAGEN`.
- **Por qué el cambio funciona en Actions:** `${{ env.IMAGEN }}` toma también lo escrito en `$GITHUB_ENV` en pasos anteriores, así que `construir` (`:194-261`) recibe el valor en minúsculas. Además, el valor solo deriva del dueño del repo, así que no hay riesgo de inyección en `GITHUB_ENV`.
- **Tests PHP de registro-accesos:** compatibles.
  - El checkout se busca por `uses` (`WorkflowEsperaAlCiTest.php:221-222`) y los pasos por `name`, no por índice (`WorkflowDeDespliegueTest.php:31`).
  - `IMAGEN` se inyecta a mano, y el paso nuevo no tiene `${{ }}` ni `secrets.`.
  - `ExpresionDeActions::todasLasExpresiones` (`tests/Support/ExpresionDeActions.php:91-106`) da lo mismo para `develop` y `main`.
- **Rojos de los tests nuevos:** coherentes con el código base.
  - El heredoc con `<<'PARES'` y `read -r` conserva los `\` finales de los sitios 5 y 7.
  - Cortar en el primer `|` resuelve el `||` de los sitios 11-13.

**Notas (no bloquean)**

1. **Diagnóstico incompleto en la Tarea 2.** El plan solo revisó `registro-accesos-graneros/tests/Unit/Workflow*Test.php`. `escaneo-archivos-graneros/tests/Unit/` tiene los cuatro equivalentes, que leen `imagen-escaneo-archivos.yml`. Los revisé y también son compatibles: `WorkflowEsperaAlCiTest.php:165` inyecta `IMAGEN`, el checkout se busca por `uses` en `:221-222` y `WorkflowDeDespliegueTest.php:31-33` busca por `name`. Sugerencia: añadir al párrafo final de la Tarea 2 «ídem `escaneo-archivos-graneros/tests/Unit/Workflow*Test.php`». No cambia lo que hace el implementador.
2. **Tests débiles a propósito.** El test 5 de la Tarea 2 y los tests 3 y 4 de la Tarea 1 no dependen del código cambiado. El plan ya los declara candados y la regresión la cubren los tests 1-4 y 1-2, además de shellcheck 0.12.0 sobre todo el repo. Está bien así.
3. **Sitios 11-13 sin ejecución.** `restore-ensayo-integracion.sh` no lo corre ninguna verificación (solo `make restore-ensayo-test`, `Makefile:149-153`). Shellcheck sí lo analiza, así que un error de sintaxis aparecería igual. Basta con que el informe de cierre diga que esos tres sitios no se ejecutaron.

CRITICA: SIN_OBJECIONES
