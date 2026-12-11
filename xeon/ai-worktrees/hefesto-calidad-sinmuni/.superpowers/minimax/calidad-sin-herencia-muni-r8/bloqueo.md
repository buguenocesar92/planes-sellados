# Bloqueo publicación r8 (coordinador Opus, 10-dic)

Revisión Opus APROBADO (revision-1.md) sobre fd2598c5 (merge de develop f12806c1 + 86e6d069 de r7). Al publicar,
`origin/develop` ya era b912da6f (≥10 commits nuevos del importador). Paso 1 de Publicación encadenado con `&&`: no
hubo push ni merge. Es la segunda vez en la tarde (r7: eece4594 → f12806c1). El ciclo replan+sellado+construcción+revisión
(~10 min) es más lento que el ritmo de develop, y el tope de rondas de sellado del brief (5) ya se superó (r6 3, r7 4, r8 4).
Decisión pendiente de César: autorizar que el coordinador fusione develop y fusione la PR sin slug nuevo mientras el
diff contra develop siga siendo exactamente los 4 archivos aprobados, con CI verde y behind_by == 0.
