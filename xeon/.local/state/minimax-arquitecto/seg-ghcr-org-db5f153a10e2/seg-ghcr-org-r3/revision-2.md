1. [REPETIDO] `tests/Unit/ImagenEnMinusculasTest.php:98`: el test elimina también variables `$NOMBRE`, no solo expresiones `${...}`. Una referencia como `ghcr.io/$BAD_OWNER/imagen` podría pasar sin validarse. Corrección: excluir únicamente referencias que contengan `${`; comparar las demás completas contra `strtolower()`.

2. `tests/Unit/ImagenEnMinusculasTest.php:72-78`: la aserción `/orgs/` solo coincide con el comentario de `limpieza-ghcr.yml:77`; no prueba la ruta usada por `gh api`. Corrección: verificar las rutas activas de listado y borrado (`/$PREFIJO/$OWNER/packages/...`) y la selección `Organization → orgs`, otro tipo → `users`.

3. `.superpowers/minimax/seg-ghcr-org-r3/verificacion.txt:1`: falta la verificación roja inicial exigida por el plan antes de modificar workflows (`rojo=1`); el bloque fallido posterior `:497-693` no demuestra ese orden. Corrección: anexar evidencia del test nuevo fallando sobre la base y luego la ejecución verde idéntica tras los cambios.

VEREDICTO: CAMBIOS
1. [REPETIDO] `tests/Unit/ImagenEnMinusculasTest.php:98`: el test elimina también variables `$NOMBRE`, no solo expresiones `${...}`. Una referencia como `ghcr.io/$BAD_OWNER/imagen` podría pasar sin validarse. Corrección: excluir únicamente referencias que contengan `${`; comparar las demás completas contra `strtolower()`.

2. `tests/Unit/ImagenEnMinusculasTest.php:72-78`: la aserción `/orgs/` solo coincide con el comentario de `limpieza-ghcr.yml:77`; no prueba la ruta usada por `gh api`. Corrección: verificar las rutas activas de listado y borrado (`/$PREFIJO/$OWNER/packages/...`) y la selección `Organization → orgs`, otro tipo → `users`.

3. `.superpowers/minimax/seg-ghcr-org-r3/verificacion.txt:1`: falta la verificación roja inicial exigida por el plan antes de modificar workflows (`rojo=1`); el bloque fallido posterior `:497-693` no demuestra ese orden. Corrección: anexar evidencia del test nuevo fallando sobre la base y luego la ejecución verde idéntica tras los cambios.

VEREDICTO: CAMBIOS
