Revisé el plan, el diff, el commit y `verificacion.txt` contra lo que pide la Tarea 1.

**La Tarea 1 cumple todos los criterios de aceptación:**
- **Argumento nuevo:** `ARG REDIS_PECL=""` va justo antes del único `RUN` (`docker/base/php-runtime/Dockerfile:27`), y ese `RUN` lleva `set -eu`.
- **Rama sin `REDIS_PECL`:** ejecuta la misma línea de antes, `install-php-extensions pdo_mysql pcntl opcache redis zip gd intl` (línea 30). Así php85 y php84 no cambian.
- **Rama con versión (líneas 32-40):** sigue la receta del plan en orden:
  - instala las extensiones con `mbstring` y sin `redis`;
  - agrega `.redis-build` con `$PHPIZE_DEPS curl`;
  - descarga en un directorio temporal creado con `mktemp -d`, descomprime, y corre `phpize`, `configure`, `make -j2` y `make install`;
  - escribe `20-redis.ini`, borra el temporal y hace `apk del`.
- **Fallos dentro del subshell:** el `( … )` es un comando simple en la lista exterior, así que `set -e` corta el build si falla.
- **Comentario:** dice que es solo para evaluar PHP 8.6.
- **`docker-bake.hcl`:** `REDIS_PECL = "6.4.0RC1"` aparece solo en el target `php86`.
- **Conteos de `grep`:** en el Dockerfile salen 5, que coinciden con las líneas 23, 27, 29, 35 y 37 del diff (el plan pide al menos 3). En el `docker-bake.hcl` sale 1.
- **`bake --print php86 php85 php84`:** sale con código 0 según la verificación, y lo que imprime es coherente con el diff.
- **Alcance:** solo cambiaron los dos archivos previstos. No hay cambios fuera de alcance ni secretos.

**Escáneres:** `red-team-fuzzer` y `universal-pattern-detector` salieron con 0 hallazgos.

Un detalle menor que no bloquea: el `.tgz` se baja de PECL por HTTPS pero no se comprueba su checksum. El plan no lo pide y el target es solo de evaluación local. Si este target llegara a publicarse, convendría fijar el sha256.

La revisión es estática: no se construyó la imagen `php86`. El plan tampoco lo exigía.

VEREDICTO: APROBADO
