cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-06T18:04:21-03:00 contexto: git archive HEAD 54678c3 + .superpowers/minimax/integ-diagnostico-red-openspeedtest/plan.md
---
- **[FONDO]** La prueba de catálogo no prueba el objetivo completo. `Tarea 3` exige valores exactos como `software.upstream`, `software.componentes[0].nombre`, `respaldo.alcance/limite`, `despliegue.verificado` y claves extra; el test mostrado solo comprueba algunos de ellos y acepta texto libre vacuo como nombre/categoría. Mínimo: añadir aserciones equivalentes a todas las claves/valores marcados como literales en la sección «Tarea 3».

- **[FONDO]** El test del workflow permite que pase una CI que no pueda ejecutar. `Tarea 4`, test `el workflow es YAML válido…`, no verifica `runs-on: ubuntu-latest`, la descarga real del tar/gitleaks ni su descompresión/instalación. Por tanto puede pasar aunque el job siga sin ser ejecutable y sin que `gitleaks` quede disponible. Mínimo: afirmar `runs-on: ubuntu-latest` y, en el test, comprobar que el tar se descomprime y que el binario queda invocado desde el PATH.

- **[FONDO]** El paso de gitleaks no especifica instalación completa. «Tarea 4, paso 2» manda descargar, verificar y descomprimir, pero omite cómo extraer `gitleaks_...tar.gz`, instalar el ejecutable y exportarlo. Si el constructor usa literalmente esos pasos, `gitleaks detect` no existe. Mínimo: incorporar `tar -xzf`, mover al ejecutable a una ruta del PATH y verificar `gitleaks version`.

- **[FONDO]** La sección de verificación final puede quedar verde sin cumplir el objetivo de Docker. «Tarea 1» exige `docker compose config`, pero es el único uso Docker permitido. Los tests no levantan ni comprueban servicios reales, y el propio plan admite que no se ejecutó Docker/Caddy/HTTP (`README.md:27-29`). Si el objetivo incluye validar despliegue, solo renderizar compose puede dar falso verde. Mínimo: limitar explícitamente la aceptación a render/contrato, o declarar fuera de alcance toda aceptación funcional real.

- **[FONDO]** Hay riesgo de falso verde en el ensayo si no se usa el árbol real. «Tarea 2, paso 1» exige copiar el árbol de trabajo, pero esta copia no contiene `.git` ni puede ejecutar `git`, mientras `tests/coolify-check-test.sh:5-6` depende de `git rev-parse`. Sin `.git`, las verificaciones que incluyen ese test no pueden correr. Mínimo: aclarar que el constructor debe usar el worktree git real y no esta copia sin repositorio, o hacer que `coolify-check-test.sh` sea autocontenido.

CRITICA: OBJECIONES
--- rc=0
plan-criticado: sha256=093236ae6db32fe3ad6402e3080b78c10b0ff638b1aa7a1d08e76634b4130486 ronda=3
