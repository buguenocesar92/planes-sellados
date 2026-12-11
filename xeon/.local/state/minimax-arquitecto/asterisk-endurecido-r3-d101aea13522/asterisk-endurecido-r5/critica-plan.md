Encontré una objeción que bloquea el plan: la línea 157 de `humo.sh` es una comprobación de privacidad que nunca puede fallar, y el plan la reescribe sin arreglarla. Lo demás lo contrasté con el código y está bien.

**Lo que está correcto**
- **Números de línea:** las 16 líneas de `humo.sh` (118 a 274) y la 138 de `humo-transcripcion.sh` coinciden con el código.
- **Conteo del diff:** 15 líneas cambian una por una y la 224 pasa a un bloque de 5, así que `numstat` da `20 16`. Cuadra.
- **Ninguna otra prueba se rompe:** ningún `.bats` existente fija esas líneas. `infra.bats` lee `humo.sh` solo en `activar_transcripcion`, `render_con_url_inalcanzable` y las guardas.
- **La guarda de `999-cesar`:** `$DIR/local/pjsip_local.conf` es el mismo directorio que el compose monta (`docker-compose.asterisk.yml:48`, `./local:/etc/asterisk/local:ro`).
- **Cómo se comporta `grep`:** sin `-m`, GNU grep vacía stdin al terminar, así que no corta la tubería. Con `-m1` no la vacía, y `t6` lo deja medido en el runner.

**Objeciones**

1. **La línea 157 da verde siempre, con SIGPIPE o sin él, y el plan la deja así.**
   - **El código:** `humo.sh:157-158` corre `docker exec "$CONTENEDOR" sh -c 'ls /var/log/asterisk/Master.csv /var/log/asterisk/master.db /var/log/asterisk/*.db /var/log/asterisk/cdr-* /var/log/asterisk/cel-* 2>/dev/null' | grep -q . && falla … || ok …`.
   - **Por qué nunca falla:** `ls` sale con 2 si falta cualquiera de sus cinco argumentos, y un glob sin coincidencias se pasa literal. Entonces el productor sale distinto de 0 salvo que existan los cinco a la vez. Con `pipefail` la tubería vale 2 aunque `grep` encuentre un `Master.csv`: `&& falla` no corre y `|| ok` da por buena la comprobación «sin CDR/CEL» (Ley 21.719, números de origen).
   - **El plan lo clasifica mal:** en «Fuera de alcance» la trata como «productor caído», un riesgo residual. No lo es: es un falso verde permanente en una línea que el propio plan reescribe. El «HUMO OK» que el arquitecto va a pegar como evidencia no prueba esa comprobación.
   - **Corrección exacta:**
     - En el diff del paso 3, la línea `>` de 157 queda:
       `docker exec "$CONTENEDOR" sh -c 'ls /var/log/asterisk/Master.csv /var/log/asterisk/master.db /var/log/asterisk/*.db /var/log/asterisk/cdr-* /var/log/asterisk/cel-* 2>/dev/null || true' | grep . >/dev/null \`
       (el `ls` sigue imprimiendo los que existen, y el `sh -c` sale con 0).
     - En `t3` hay que actualizar la cadena `grep -qxF` de esa línea con el `|| true'` incluido.
     - Hay que sumar un test, por ejemplo `t8`, que extraiga la línea 157 y la ejecute con un `docker` falso que imprima `/var/log/asterisk/Master.csv` y salga con 2. Debe exigir la rama `falla`: hoy sale `ok`, así que este test es rojo con el código actual.
     - En el rojo de la Tarea 1 tienen que fallar t2, t3, t4 y t8. Eso cambia el filtro `^t[1567]:` y el bucle `for t in t2 t3 t4 t8`.
     - En «Fuera de alcance» hay que sacar la 157 de la lista de riesgos residuales.
     - El `numstat` sigue en `20 16`, porque la línea cambia por otra.

2. **Lo que el arquitecto acepta en GitHub no detecta el punto 1.** La condición de cierre pide `omitido endpoint 999-cesar…` y `HUMO OK` en el log. Con la 157 rota, «HUMO OK» en GitHub no demuestra la comprobación de CDR/CEL.
   - **Corrección:** además de lo anterior, hay que exigir en el log del paso «Prueba de humo» la línea literal `ok   sin Master.csv, master.db ni cdr-*/cel-* tras las llamadas`. También hay que dejar escrito que su validez depende del `t8` nuevo, y no del verde del workflow.

CRITICA: OBJECIONES
