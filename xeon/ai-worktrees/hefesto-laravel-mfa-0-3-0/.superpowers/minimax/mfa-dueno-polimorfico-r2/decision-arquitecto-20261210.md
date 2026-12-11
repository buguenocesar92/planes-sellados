# Decisión del arquitecto (10-dic): contradicción del plan v2 en la Tarea 5, paso 5

La plantilla de `nota-vendor.md` (paso 4) trae rangos con `<` («>=5.3.14,<5.3.18») y la comprobación del paso 5
termina en `! grep -q "<"`, que los rechaza: el plan se contradice (bloqueo-1-resuelto.md). Intención del paso 5:
que no quede ningún hueco `<…>` sin rellenar. Resolución sin cambiar la comprobación sellada: en «Versiones antes»
los rangos se escriben con palabras («mayor o igual que 5.3.14 y menor que 5.3.18»), mismo contenido. Se repite el
paso 5 tal cual y se siguen los pasos 6-9 sin cambios. El bloque en rojo del primer intento queda en
`verificacion.txt` (solo anexar).
