# Bloqueo: scripts/test-unified.cjs (cambio 8 del plan)

Apliqué el cambio 8 tal cual (línea 7 compara `dist/legal/<p>/index.html` con `src/data/legal/<p>.html`).
Pero `node scripts/test-unified.cjs` sigue saliendo ≠ 0 por OTRA aserción, anterior a la línea 7:
`scripts/test-unified.cjs:6` -> `AssertionError: original script retained`
(los `<script>` de `dist/index.html` del commit raíz ya no están todos en el `dist/index.html` actual).
Esa línea se ejecuta antes que la 7, así que el fallo existía antes de mi cambio y el plan no lo detectó.
No la toqué (fuera de alcance: «cambiar SOLO esa línea»). Requiere decisión del arquitecto.
