# Crítica de Codex (codex exec -s read-only, 4-dic), veredicto literal

1. `.superpowers/minimax/ci-listo/plan.md:207-209,211-234`: el bloque anunciado como `ci.yml:561-582` ocupa 23 líneas incluyendo la línea en blanco y termina en `:583`. Corrección: referenciar `:561-583`.

2. `.superpowers/minimax/ci-listo/plan.md:262-265` y `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh:147-230`: la verificación remota no exige que exista el check `CI listo`; cualquier conjunto no vacío de checks verdes produce código 0. Además mezcla workflows fuera de alcance. Corrección: exigir explícitamente `CI listo`, verificar que pertenece al workflow esperado y filtrar los checks fuera de alcance.

3. `.superpowers/minimax/ci-listo/plan.md:265` y `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:163-175`: `S` no se exporta al `bash -c` interno; `$S` queda vacío y se intenta ejecutar `/ci-github.sh`. Corrección: usar la ruta absoluta dentro del comando o `export S=...` dentro de la cadena verificada.

4. `.superpowers/minimax/ci-listo/plan.md:254` y `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh:8-10,96-114`: la precondición no comprueba `jq` ni `gh`, dependencias obligatorias de `ci-github.sh`. Corrección: añadir `command -v jq`, `command -v gh` y una comprobación de autenticación antes de ejecutar la verificación remota.

5. `.superpowers/minimax/ci-listo/plan.md:236,245,248`: la comprobación de alcance solo valida los nombres de archivo y que `ci.yml` no tenga borrados. Permite añadir líneas arbitrarias o debilitar otras aserciones de `CiReutilizableTest.php`. Corrección: comparar el diff completo con el parche esperado, verificando que solo cambian `CiReutilizableTest.php:87-91` y el bloque exacto nuevo de `ci.yml`.

6. `.superpowers/minimax/ci-listo/plan.md:97-100,124-165`: las pruebas locales no prueban que GitHub ejecute el agregador después de un fallo o cancelación; solo inspeccionan `if: always()` y ejecutan el `for` con resultados inventados. Corrección: añadir una verificación de integración sobre una ejecución real controladamente fallida/cancelada, o limitar el nombre y la documentación del test a “declara `if`/`needs` correctamente”.

7. `.superpowers/minimax/ci-listo/plan.md:78,244-245`: el comando de commit no lleva el prefijo obligatorio `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;`. Corrección: anteponerlo también a esa invocación.

CRITICA: OBJECIONES
