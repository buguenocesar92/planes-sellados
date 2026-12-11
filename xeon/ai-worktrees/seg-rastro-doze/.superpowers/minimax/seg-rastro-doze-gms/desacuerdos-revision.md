# Desacuerdos con la revisión 3 (Codex, segunda opinión pedida por Brain)

Revisión 2 (Opus): APROBADO. Revisión 3 (Codex): CAMBIOS con dos puntos.

1. **`ci.yml` ls → find (commit 4ab12fe2, fuera de lo que el plan permitía en ci.yml).** No se revierte.
   - El plan exige `taskset -c 0-3 actionlint .github/workflows/ci.yml` en verde, y el único hallazgo era SC2012 en esa línea, que ya existía antes.
   - El arquitecto autorizó por escrito ese cambio de una línea (prompt de la ronda 2). Va en un commit separado cuyo mensaje explica el porqué, y el comportamiento es equivalente: `$BT/aapt2` resuelve igual con y sin la barra final.
   - Revertirlo deja la compuerta en rojo. Moverlo a otro PR solo cambia dónde vive el mismo commit.
   - Opus lo revisó y lo dio por justificado (revisión 2).
2. **`matarPlayServices`: la espera puede durar 10,5 s en vez de «hasta 10 s».** Es cierto y no tiene efecto.
   - Solo corre en la reproducción a pedido (`E2E_RASTRO_MATAR_GMS_EN_S > 0`).
   - Los 500 ms de más solo atrasan el intento de respaldo `su 0 kill` o el error final; no cambian ningún resultado.
   - Se corrige con un plazo de 10 s y su test DESPUÉS de la aceptación en GitHub que está en curso. Corregirlo ahora haría que el nuevo push cancelara el run del PR en vuelo y reiniciara las ~3 h de aceptación.
