MiniMax implementó las cuatro tareas y su corrección es buena: el horario con fecha futura queda cerrado, `HORARIO_MAX_EDAD_S` llega a `asterisk-1511`, el README trae `ASTERISK_LAB_IP=172.29.16.2` y `_positivo` rechaza `inf`, `-inf` y `nan`. Cada tarea tiene su rojo y su verde registrados. La verificación final sale en verde con exit 0: 81/81 en bats, pytest completo, `red-team-fuzzer` con 0 hallazgos ALTO o MEDIO y `universal-pattern-detector` con 0 ALTO o MEDIO (63 BAJO de commits anteriores). La salida es coherente con el diff y no hay secretos ni cambios fuera de alcance. Quedan tres problemas en los tests:

1. **`infra/asterisk/tests/infra.bats:92` (i4b): el test quedó debilitado.** Antes ejecutaba la línea `CONTENEDOR=` sin `ASTERISK_CONTENEDOR` y comprobaba que salía `asterisk-1511`. Ahora solo busca el texto `CONTENEDOR="$(valor_efectivo ...)"` en el archivo, así que un cambio en `valor_efectivo` (precedencia, `.env`, valor por omisión) ya no lo detecta. **Corrección:** volver a probar el comportamiento:
   - Reusar `_humo_con_env` con un `.env` sin `ASTERISK_CONTENEDOR`, o sin `.env`.
   - Cargar solo `DIR` y la función, sin `source` del `.env`; por ejemplo, extraer con `awk` el bloque desde `DIR=` hasta el cierre de `valor_efectivo`.
   - Con `env -u ASTERISK_CONTENEDOR`, exigir que `valor_efectivo ASTERISK_CONTENEDOR asterisk-1511` imprima `asterisk-1511`.
   - Agregar un segundo caso: un `.env` con `ASTERISK_CONTENEDOR=asterisk-f5` devuelve `asterisk-f5`, y la variable exportada gana sobre el `.env`.

2. **`infra/asterisk/tests/infra.bats:190` (a5c): no cumple la Tarea 3.**
   - El render usa valores escritos a mano en el test (`LAB_SUBNET=172.29.16.0/24 ASTERISK_LAB_IP=172.29.16.2`), no los de la receta del README. Si mañana el README cambia la subred y deja la IP, el render sigue pasando y solo detecta que falte la IP literal.
   - Tampoco existe el respaldo que el plan pide para cuando no hay docker: extraer los dos valores de la receta y comprobar que la IP pertenece a la subred. Sin docker, hoy solo queda un `grep` de la IP.
   - **Corrección:**
     - Extraer `LAB_SUBNET` y `ASTERISK_LAB_IP` de la línea de la receta, por ejemplo con `grep -oE 'LAB_SUBNET=[0-9./]+'` y `grep -oE 'ASTERISK_LAB_IP=[0-9.]+'`, y fallar si falta cualquiera de los dos.
     - Antes del `skip`, comprobar que la IP cae dentro de la subred. Basta comparar el prefijo de red de un `/24`, o hacer el cálculo de máscara en bash.
     - En el render, pasar a `docker compose … config` esos mismos valores extraídos y comprobar `ipv4_address: $IP` y `subnet: $SUBNET`.

3. **`infra/asterisk/tests/dialplan.bats:268` (d10h): usa `grep` cuando ya se puede renderizar.** El plan pedía `grep` solo si los tests no renderizan Compose. `a5c` sí renderiza con `docker compose … config` en la misma suite, así que lo que dice `reporte.md` («los tests de compose no renderizan») es falso.
   - **Corrección:** renderizar `$RAIZ/docker-compose.asterisk.yml` igual que `a5c`, con el `.env` temporal de valores ficticios.
   - Comprobar que el servicio `asterisk-1511` trae `HORARIO_MAX_EDAD_S: "300"` sin variable y el valor exportado cuando se define (por ejemplo, `HORARIO_MAX_EDAD_S=120`).
   - Usar `skip` con su motivo si no hay docker, y conservar entonces el `grep` como respaldo.
   - Corregir la línea de `reporte.md`.

Hay también un detalle menor que no bloquea: los rojos y verdes de las Tareas 1 a 3 se registraron juntos y el test `a5c` quedó en el commit de la Tarea 1. No es TDD por tarea, pero `reporte.md` lo declara.

VEREDICTO: CAMBIOS
