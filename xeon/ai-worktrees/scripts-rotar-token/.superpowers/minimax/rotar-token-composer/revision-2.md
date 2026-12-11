Ya terminé la ronda 2. Revisé cada ítem de la ronda 1 contra el diff incremental, el script actual y `verificacion.txt`, y no encontré bloqueos.

**Ítems de la revisión 1:**

1. **Lista de `unset` en `preparar_entorno`.** Corregido. `rotar-token-composer/tests/ayudante.bash:17` ya incluye `STUB_GH_CACHE_FALLA` antes de `STUB_CURL_CODIGO_PARA`. Hay un test nuevo en `tests/lib.bats` que exporta todas las variables y comprueba que quedan vacías, con su fase roja registrada en `verificacion.txt` (falló justo en esa aserción).

2. **Filtración del token en errores de uso.** Corregido. `rotar-token-composer/rotar-token-composer:370-376` separa los tres casos que pedí: `--nombre`, `--nombre=valor` (solo muestra `${1%%=*}`) y cualquier otro argumento (`argumento no reconocido`). Los tres salen con 2. Los tests de `rotar.bats` cubren el token suelto y `--token=…`: revisan stderr, pasan `sin_secretos` y confirman que no hubo llamadas. Fallaron antes del fix.
   - MiniMax agregó además que un token pasado como entidad no se repita (`:335-339`) y un test para eso. Está fuera de lo pedido, pero sigue el mismo criterio de seguridad del plan.

3. **`--dias 08` leído como octal.** Corregido. `DIAS=$((10#$DIAS))` va en `:413`, después de validar con la regex. El test de `vencimiento.bats` con `2026-12-05` y `--dias 08` comprueba `por-vencer … dias=7` y el texto exacto del aviso. Su fase roja está registrada.

4. **Id de caché con salto de línea.** Corregido. El filtro jq de `:241` emite `MAL` cuando `.id` no es un número. El test de `ejecutar.bats` usa el JSON `"1\n2"` y comprueba salida 1, `caches=fallo` y que no haya ningún `cache delete`. La aserción negativa va al final, como corresponde con `run !`. Su fase roja está registrada.

**Verificación:** `verificacion.txt` muestra rojo y luego verde en cada tarea, con 23, 44, 57, 71 y 126 tests. Los conteos superan a los del plan (22, 40, 52, 65 y 120) por los 6 tests que pidió la revisión 1, y cada uno aparece por su nombre. Shellcheck salió con 0 y los dos escáneres no encontraron nada ALTO. El diff incremental solo toca `rotar-token-composer/` y `.superpowers/`.

**Dos riesgos que vienen del plan, no de lo que implementó MiniMax:**
- `plan.md:126` exige que el error de `--token-archivo` incluya la ruta (`no existe o no es un archivo regular: <ruta>`, en `lib.sh:24`). Si alguien pega el token en lugar de la ruta (`--token-archivo ghp_…`), el token sale por stderr. Lo mismo pasa con `fecha inválida: $VENCE` y `$REGISTRO` (`rotar-token-composer:401,405`). El plan lo dicta así, por eso no lo marco como cambio pendiente, pero conviene corregirlo con un plan nuevo: ocultar el valor cuando calce `^[A-Za-z0-9_]{20,255}$`.
- El plan no se actualizó con los conteos nuevos de tests ni con los casos que agregó la revisión 1.

VEREDICTO: APROBADO
