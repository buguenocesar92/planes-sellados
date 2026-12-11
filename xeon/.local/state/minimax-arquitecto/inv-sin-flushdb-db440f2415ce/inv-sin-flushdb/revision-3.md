**Revisión ronda 3 de inv-sin-flushdb: aprobado.**

La revisión 2 no dejó nada pendiente, y el anexo fuera de alcance que pidió quitar la revisión 1 ya no está en el diff. Revisé el diff completo desde `faf3406` contra el plan sellado.

**Criterios de aceptación**
- **`desplegar.yml`:** ya no queda ningún `cache:clear`. Las dos apariciones (la vuelta atrás, ~586, y el paso 5, ~819) son ahora `cache:forget sitio:sitemap`, con el mismo prefijo `$COMPOSE exec -T --user www-data app`.
- **ACL intacto:** el diff no toca el ACL de `desplegar.yml`, `docs/redis-acl.md`, `docker/redis/*`, `tests/Unit/RedisConAclTest.php` ni `CleanData.php`.
- **Tests:**
  - `DespliegueVuelveAtrasTest.php` cambia la línea 249 y la fila del dataset de la línea 260 exactamente como pide el plan, y añade al final el test nuevo, copiado literal.
  - La vuelta atrás sigue cubierta: la fila `cache:forget tras levantar` provoca un fallo justo después de levantar la imagen nueva y comprueba que el sitio vuelve a la versión anterior.
- **Comentario del paso 5:** no dice "FLUSHDB" como pedía el texto del plan; dice "vaciar la base entera (categoría -@dangerous, docs/redis-acl.md)". Está bien así: el propio test del plan prohíbe `/flushdb|flushall/i` en el guion, y el comentario forma parte del guion. Cumple el fondo del plan sin romper su test.
- **`README-despliegue.md`:** el punto 7 dice lo que pide el plan.
- **Clave correcta:** `BuscadoresController.php:46` usa `Cache::remember('sitio:sitemap', …)` en el almacén por defecto. `cache:forget` borra esa misma clave, con el mismo prefijo.

**Evidencia (`verificacion.txt`)**
- **Rojo:** salida 1 con 7 fallos. Los motivos corresponden al cambio: el guion aún traía `cache:clear` y la vuelta atrás no contenía `cache:forget sitio:sitemap`.
- **Intermedio:** también salida 1, con un fallo por `flushdb` en el comentario. Se corrigió en el commit `586db91`.
- **Verde:** salida 0, 99 tests pasados y ninguno omitido. Cuadra con el diff.
- **Cierre:** Pint pasa y PHPStan no reporta errores, con salida 0.

**Seguridad:** no veo inyección, IDOR, SSRF ni secretos. El cambio reduce el riesgo, porque ya no se borran códigos MFA en curso, candados ni claves de idempotencia.

**Detalle menor, no bloquea:** el comentario de `app/Http/Controllers/Sitio/BuscadoresController.php:42-45` dice que la caché del sitemap "no se invalida en el deploy", y eso ya es falso. Ese archivo está fuera del alcance del plan, así que conviene corregirlo en otra tarea.

VEREDICTO: APROBADO
