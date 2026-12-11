Reviso la ronda 2: los ítems 1 y 2 están corregidos y la verificación incluye rojos reales de los tests nuevos.

Los dos arreglos del código y sus tests resuelven los ítems 1 y 2. El ítem 3 queda como salvedad que no bloquea.

1. **Ítem 1, corregido.** `infra/asterisk/scripts/transcripcion-activa.sh:13` usa ahora `stat -L -c %Y`, que sigue el enlace simbólico. El test `d10f` crea un enlace envejecido con `touch -h` sobre un destino reciente y afirma `1`. Luego envejece el destino y afirma `0`. En `verificacion.txt:977` `d10f` falla antes del arreglo (`rojo=1`). En `verificacion.txt:1139` pasa después.

2. **Ítem 2, corregido.** `docker-compose.asterisk.yml:78-80` agrega `asterisk-1511` al `depends_on` de `puente`, con un comentario que explica la IP fija `.2`. El caso `a7` de `infra.bats` extrae el bloque de `puente` y comprueba que su `depends_on` incluya `asterisk-1511`. `a7` falla antes del arreglo (`verificacion.txt:1016`) y pasa después (`verificacion.txt:1176`).

3. **Ítem 3, salvedad que no bloquea.** El rojo de la Tarea 3 sigue siendo el fallo de infraestructura («Failed to connect to user scope bus»), y no hay constancia escrita del motivo. Ya revisé en la ronda 1 que a1–a4 dependen de logs y topes que no existían, así que los tests sí discriminan la regresión. Los rojos de las Tareas 1, 2 y 4 sí son rojos reales de bats. No justifica una ronda más.

**Verificación final** (`verificacion.txt:1108-1659`):
- bats pasa 76 de 76 (los dos tests nuevos incluidos).
- pytest pasa sin fallos.
- `red-team-fuzzer` sale con 0 ALTO y 0 MEDIO.
- `universal-pattern-detector` sale con 0 ALTO y 0 MEDIO. Sus 63 BAJO son olores de código de archivos que este cambio no tocó.

No veo secretos ni cambios fuera de alcance en el diff incremental.

VEREDICTO: APROBADO
