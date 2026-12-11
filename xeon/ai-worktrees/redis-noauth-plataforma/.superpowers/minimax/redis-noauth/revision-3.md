No queda nada por corregir. Las dos rondas anteriores pedían una sola cosa: faltaba la verificación en verde de la Tarea 1. Ahora está en `verificacion.txt`: `tarea=1 rojo=0 exit=0`.

**Tarea 1: test de invariante (`deploy/tests/compose-redis-healthcheck.bats`)**
- Tiene los dos casos con el nombre que pide el plan. Cubre las tres reglas:
  - el primer elemento del healthcheck es `CMD-SHELL` y el segundo contiene `redis-cli` y `grep -q PONG`;
  - la clave no va en la línea de comandos (ni `-a` ni `--pass`);
  - la clave llega por `REDISCLI_AUTH` en `environment` o por un secreto.

  El segundo caso exige encontrar al menos 2 compose con `requirepass`, así que el test no puede pasar sin revisar nada.
- **El rojo es real.** Con el código viejo falla el caso 2 en los dos compose afectados y por la razón correcta: el healthcheck arranca con `CMD` y no exige el PONG. MiniMax lo repitió sobre una copia del árbol anterior con el mismo resultado.
- **Desvío del plan, justificado:** el analizador del compose usa `awk` en vez de `yq`. El CI corre los bats dentro de la imagen `bats/bats`, que no trae `yq`, y ya hay otros bats del repo escritos con awk. `make deploy-test` dentro de esa imagen da 46/46 en verde, el nuevo incluido. Eso confirma que la elección funciona donde tiene que correr.

**Tarea 2: los dos compose y sus tests Pest**
- En `escaneo-archivos-graneros/docker-compose.prod.yml:78` y `registro-accesos-graneros/docker-compose.prod.yml:81` el healthcheck quedó en `["CMD-SHELL", "redis-cli ping | grep -q PONG"]`. Ninguno lleva `-a`, la clave sigue llegando por `REDISCLI_AUTH` y el comentario explica el caso de `NOAUTH`.
- Los dos `DespliegueTest.php` quedaron con el valor nuevo exacto.
- La salida guardada dice que Pest también se corrió, aunque el plan no lo exigía: 101 pruebas verdes en escaneo y 97 en registro-accesos.
- La salida de los bats coincide con el diff.

**Seguridad y alcance**
- No hay secretos en el código.
- No se tocó nada de lo marcado fuera de alcance: los compose de desarrollo, personas, firma, mensajería, glitchtip y el CI siguen igual.
- Los dos escáneres estáticos no encontraron nada.

**Observación menor, no bloquea:** el test solo revisa servicios llamados exactamente `redis` con 2 espacios de sangría. Es lo que pide el plan, y la exigencia de encontrar al menos 2 compose impide que pase sin revisar nada. Un Redis con otro nombre de servicio quedaría fuera de la revisión.

VEREDICTO: APROBADO
