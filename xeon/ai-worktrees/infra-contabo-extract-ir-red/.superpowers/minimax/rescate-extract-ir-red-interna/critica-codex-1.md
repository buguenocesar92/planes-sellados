# Crítica Codex 1 de rescate-extract-ir-red-interna (2026-12-04 01:07, codex exec read-only; excepción Brain 4-dic: agy sin sesión)

Encontré tres objeciones reales:

1. `.superpowers/minimax/rescate-extract-ir-red-interna/plan.md:3197-3199`: `CANDADO_JQ` inspecciona `secrets`, pero omite `configs` de servicio. Un tercero con `configs` apuntando al token puede pasar. Corrección exacta: sustituir `((.secrets // []) | tojson | contains("extract-ir"))` por `(((.secrets // []) + (.configs // [])) | tojson | contains("extract-ir"))` y añadir una mutación de prueba equivalente.

2. `.superpowers/minimax/rescate-extract-ir-red-interna/plan.md:414,2783-2785,1419`: se delega en `saltar_o_fallar`, pero no existe en `tests/ayudante.bash` ni en el carril `ci-tests-reales`; el fallback hace `skip` incluso en CI. Corrección exacta: reemplazar `guarda_paridad` por `guarda_paridad() { [[ ${CI:-} == true ]] && return 1; skip "$*"; }` y eliminar la afirmación de que existe `saltar_o_fallar`.

3. `.superpowers/minimax/rescate-extract-ir-red-interna/plan.md:1254-1270,3057-3073`: el guion ejecuta `docker compose` sin una sección `## Docker permitido`, contradiciendo la compuerta indicada por la revisión. Corrección exacta: añadir antes de esa prueba una sección `## Docker permitido` que autorice únicamente ese `docker compose config --format json` en CI, sin `pull`, `up` ni contacto con servidores.

VEREDICTO: OBJECIONES