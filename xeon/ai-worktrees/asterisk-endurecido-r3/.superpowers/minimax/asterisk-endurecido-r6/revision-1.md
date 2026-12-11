La revisión de r6 queda **aprobada**: lo implementado coincide con el plan sellado y la CI real lo confirma. No ejecuté nada; me basé en el plan, el diff, el registro de commits, `verificacion.txt` y `humo.sh` completo.

**Lo comprobado:**
- **Alcance:** solo cambian `infra/asterisk/tests/humo.sh` e `infra/asterisk/tests/humo-tuberias.bats`. El comentario y el bloque nuevo de `humo.sh:156-164` son exactamente los del plan, igual que la línea 35 borrada de `t3` y los `t8`/`t9` nuevos. El recuento de líneas (9/3 y 41/12) lo exige el comando verde, que salió `exit=0`. El mensaje del commit `aa4e1650` es el indicado y no trae atribución a una IA.
- **TDD:** el rojo está registrado antes del verde. t1-t7 pasan y el comando sale `exit=1`, que solo ocurre si t8 y t9 fallan las dos. El verde corre shellcheck, la suite completa también con `PATH=/usr/bin:/bin`, el control de archivos, el recuento de líneas y el `git grep`, y sale `exit=0`. La Tarea final queda con el árbol limpio y los dos escáneres en `exit=0`: 0 ALTO y 0 MEDIO; los 4 BAJO están en archivos que este commit no toca.
- **Corrección de `humo.sh` (leído entero):**
  - `falla` devuelve 0 porque termina en una asignación, así que `&& falla || ok` nunca imprime las dos ramas.
  - Con `pipefail`, si `docker exec … ls` falla, la condición del `if !` también falla, y el `set -e` no corta dentro de un `if`.
  - Si `find` falla dentro de `$(…)`, el control cae al `else` y la prueba da `falla`. Se cierra así el falso verde del `|| true` anterior.
  - Que el `*` de `-path '/var/log/asterisk/cdr-*'` alcance archivos dentro de los subdirectorios en BusyBox no está medido en la CI; si no lo hiciera, el `-name Master.csv`/`*.db` cubre los casos de la prueba.
- **Los tests prueban el comportamiento real:**
  - El `docker` falso de `t8` exige `exec prueba` y reescribe la ruta en todos los argumentos, también en los patrones `-path`.
  - `t8` cubre los tres directorios vacíos (no son registros) y los logs normales `messages` y `full`.
  - También cubre nueve archivos que tienen que detectarse, entre ellos los que están dentro de `cdr-csv/`, `cdr-custom/`, `cel-custom/` y `sub/`, y un enlace simbólico roto.
  - `t9` exige las dos `FALLA` y ninguna `ok` cuando docker está caído.
- **CI real:** la corrida `48643472558` («Compilar y probar la imagen») salió `success`. El listado de diagnóstico confirma la causa del diagnóstico: solo los directorios vacíos `cdr-csv`, `cdr-custom` y `cel-custom`, más `queue_log`. Después vienen `ok   sin Master.csv, master.db ni cdr-*/cel-* tras las llamadas` y `HUMO OK`.
- **Seguridad:** no hay secretos ni IPs o rutas que ubiquen al servidor. El listado solo muestra nombres, tipos y tamaños, nunca contenido.

**Para una ronda futura (fuera de alcance, no bloquea):** en la imagen aparece `/var/log/asterisk/queue_log` (38 bytes). Según Asterisk, el log de colas puede guardar el número del que llama en algunos eventos. La prueba no lo considera registro CDR/CEL. Conviene evaluarlo bajo Ley 21.719 en otro slug, igual que las comprobaciones negadas ya declaradas fuera de alcance (`humo.sh:119, 122, 137, 141`).

VEREDICTO: APROBADO
