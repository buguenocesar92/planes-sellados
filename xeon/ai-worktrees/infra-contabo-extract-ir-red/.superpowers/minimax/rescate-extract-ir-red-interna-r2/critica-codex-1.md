# Crítica Codex 1 de rescate-extract-ir-red-interna-r2 (2026-12-04 03:12, codex exec read-only; excepción Brain 4-dic: agy sin sesión)

1. `.superpowers/minimax/rescate-extract-ir-red-interna-r2/plan.md:1442`: el chequeo f inspecciona todos los `driver_opts.device` de nivel superior, incluso volúmenes no referenciados por ningún servicio; puede producir falsamente `token_otro_servicio`. Corrección exacta: filtrar primero los nombres de volúmenes usados por terceros (`servicios` distintos de `worker-rescate` y `extract-ir`) y resolver únicamente sus `driver_opts.device`.

2. `.superpowers/minimax/rescate-extract-ir-red-interna-r2/plan.md:977`: `NORMALIZAR` exige `=` en cada entrada de `environment` en lista, aunque Compose admite entradas como `- VARIABLE` y el propio `env_mapa` las soporta. Corrección exacta: cambiar el `capture` a `^(?<k>[^=]+)(=(?<v>.*))?$` y construir el mapa con `($e.v // "")`.

VEREDICTO: OBJECIONES