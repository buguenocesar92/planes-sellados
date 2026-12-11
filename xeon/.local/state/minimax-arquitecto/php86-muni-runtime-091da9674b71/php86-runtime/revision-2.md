La Tarea 1 del plan `php86-runtime` cumple los tres criterios de aceptación. El diff contra el plan y `verificacion.txt` coinciden.

**Criterios de aceptación:**
- **Un solo `target "php86"`:** el target está en `docker/base/docker-bake.hcl:65-80` y es una copia de `php84`. Lleva las imágenes builder y runtime `1.13.6-…php8.6.0-alpine` y la etiqueta `${REGISTRY}/muni-php-runtime:1.13.6-php8.6-${TAG}`. El comentario de `:62-64` aclara que es solo de evaluación, sin digest y fuera de `default`.
- **Grupo `default` intacto:** `docker-bake.hcl:26-28` sigue listando solo `php85` y `php84`.
- **`bake --print php86` sale 0:** `verificacion.txt` muestra la fase roja (grep imprime 0 y bake responde "failed to find target", salida 1) y después la verde (grep imprime 1, bake sale 0). El JSON impreso coincide con el target declarado. El commit `f98790a` toca solo ese archivo (19 líneas añadidas).
- **Tests:** el plan no pide tests y `ImagenBaseTest` no cambió.
- **Escáneres:** ninguno reportó hallazgos.

**Cambios ajenos a este plan:** el diff desde `ca2a81f` también trae lo siguiente, que no le cuento a `php86-runtime`:
- el plan `php86-runtime-ext`;
- el Dockerfile que compila redis desde PECL;
- la línea `REDIS_PECL = "6.4.0RC1"` en `docker-bake.hcl:71`.

Esos cambios vienen de un plan sellado aparte, en los commits `998211c` y `44b61fd`. Si se hubieran hecho bajo este plan estarían fuera de alcance, pero tienen dueño propio y se revisan en esa ronda.

**Para la revisión de `php86-runtime-ext`:**
- **Archivo sin verificar:** `Dockerfile:81` descarga `redis-6.4.0RC1.tgz` por HTTPS sin comprobar su checksum.
- **Versión preliminar:** fija una RC.

Las dos cosas son aceptables en una evaluación local, pero deben arreglarse antes de que el target entre a `default`.

VEREDICTO: APROBADO
