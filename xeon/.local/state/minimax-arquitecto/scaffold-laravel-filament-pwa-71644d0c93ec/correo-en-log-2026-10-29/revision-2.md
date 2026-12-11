Los tres ítems de la revisión anterior quedaron corregidos, y no encontré defectos nuevos en el diff incremental.

**Ítems de la revisión anterior**
1. **Suite completa:** quedó explicado y corregido.
   - Los 116 fallos venían de `bootstrap/cache/packages.php`, que no tenía `laravel-muni-mfa`, y de que no había Redis. Se regeneró con `package:discover` y se levantó un Redis desechable.
   - En el checkout principal quedan 8 fallos. 7 se deben a archivos marcados skip-worktree que el diff no toca.
   - El octavo, `ComandoNewTest`, falla igual en el commit base `3ad0293` (npm `edgesOut`). Es del entorno, no del diff.
   - La comparación en un worktree limpio, con las mismas bases, da la misma lista en `3ad0293` y en `c27ed8f` (`COINCIDEN`).
   - PHPStan sobre todo el repo, Pint y los escáneres terminan limpios.
2. **Prueba manual de la migración:** está en `verificacion.txt` (líneas 3455-3514), con `migrate --pretend`, dos corridas reales y los `COUNT` antes y después. Quedan 0 correos en claro en `ingreso fallido`. Las filas `ingreso` ajenas y las que ya tenían `cuenta_hash` no se alteran. Las corridas 1 y 2 dan la misma huella de tabla.
3. **Contenedores:** `docker ps -a` para `correo-log-20261029-mariadb` y `correo-log-20261029-redis` sale vacío. La migración solo corrió en las bases desechables.

**Enmienda v2 contra el diff**
- **`HuellaDeCuenta`:**
  - `clave()` toma la APP_KEY cruda y lanza `RuntimeException`, sin el valor, si está vacía, es nula, es `base64:` o `base64:` más espacios.
  - Se lee en cada llamada, sin estado estático.
  - La normalización cambia los espacios Unicode por espacio normal, aplica `trim` y `mb_strtolower`, y un resultado vacío lanza `InvalidArgumentException`.
  - Hay un test con vectores fijos de la versión anterior y otro con la clave `base64:` sin decodificar.
- **Listener:** guarda `cuenta_hash` solo si el correo es texto no vacío. Si no, no escribe ninguna clave de cuenta. Los tests cubren seis casos de entrada.
- **`Ingresar::llaveDeCuenta(mixed)`:** devuelve la llave fija `acceso-panel:cuenta:sin-correo` para null, array, número o texto vacío, sin calcular huella. El test la corre con APP_KEY vacía.
- **Migración:**
  - Exige la clave antes de cambiar la primera fila que necesita huella, y no la exige si no hay filas por convertir.
  - Solo quita `cuenta` cuando es texto con contenido. Las demás filas quedan intactas y se cuentan.
  - El `UPDATE` lleva `WHERE id AND properties = <leído>`, con una relectura y un reintento. El test de concurrencia cae si se quita esa condición.
  - `down()` lanza `RuntimeException`.
  - Los contadores salen al log sin valores.
- **Documentación:** el `.sql.txt` y el `CHANGELOG` reflejan la v2. El test del generador pasa.
- **Alcance y seguridad:** sin secretos en el código y sin cambios fuera de alcance. Todo pasa por el query builder.

Una observación menor que no bloquea: una `cuenta` formada solo por espacios cuenta como "omitida por tipo" y la fila no se toca. Eso se desvía del plan, que habla de string vacío. El caso queda documentado y visible en el contador, y el `.sql.txt` indica revisar esas filas a mano.

VEREDICTO: APROBADO
