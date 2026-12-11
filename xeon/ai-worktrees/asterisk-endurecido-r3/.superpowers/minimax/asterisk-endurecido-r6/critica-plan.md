No encontré objeciones que bloqueen el plan: las rutas, las líneas citadas y los tests coinciden con el código, y el cambio no relaja el criterio. Como solo tengo lectura, no ejecuté nada: los rojos y verdes que siguen los deduje leyendo el código.

**Lo que comprobé:**

1. **La causa de la falla.** `infra/asterisk/tests/humo.sh:157-158` falla en cuanto `ls` imprime algo. `Dockerfile:168` corre `make … install`, `Dockerfile:201` copia `/staging/` entero a la imagen, y la imagen final es Alpine (`Dockerfile:177`). Con eso, que `ls` imprima la cabecera de los directorios vacíos `cdr-csv/`, `cdr-custom/` y `cel-custom/` explica bien la falla. Las líneas 544-549 del `Makefile` de Asterisk no las abrí.
2. **El segundo defecto que el plan cierra es real.** Con `|| true` dentro del `sh -c`, un `docker exec` caído hace que la tubería salga distinta de 0 y la línea termina en `ok`. El bloque nuevo falla dos veces con mensaje explícito, y t9 lo cobra.
3. **El rojo de t8 y t9 es el esperado.** t8 toma el bloque desde `# c2: tras las llamadas originadas` hasta `modulos_cdr_cel=`, que existe tanto en la versión vieja (`humo.sh:156`) como en la nueva. Su `docker` falso acepta `exec prueba sh -c '…'`, así que la línea vieja falla justo en el caso de los tres directorios vacíos. t9 falla porque la línea vieja imprime `ok`.
4. **t5 no cambia.** En el bloque nuevo, `grep -oE '(&&|\|\|) (ok|falla) "…"'` solo encuentra el par `&& falla "hay archivos CDR/CEL…" || ok "sin Master.csv…"`. Es el mismo par que hoy aparece en las líneas 82-83 de la secuencia. Los dos `falla` nuevos van después de `then` o dentro de un `else`, y el patrón no los ve.
5. **t2 y t3 quedan bien.** El bloque nuevo usa `| sed`, sin `grep -q`. En t3 solo hay que borrar la línea 35.
6. **Los tests nuevos detectan los cambios que importan:**
   - quitar `! -type d` → lo detecta el caso de los directorios vacíos;
   - quitar `-path …/cdr-*` → `cdr-suelto` y `cdr-csv/Master.csv`;
   - quitar el listado → el `grep` de `diagnóstico … cdr-csv$` en t8 y la salida exacta de t9;
   - quitar el `else falla` → t9;
   - un enlace simbólico → lo cubre el caso `cdr-enlace`.
7. **Los conteos de líneas cambiadas cuadran.**
   - `humo.sh`: 9 añadidas y 3 borradas, exacto.
   - `humo-tuberias.bats`: a mano saldrían 22 borradas y 51 añadidas, 29 netas. 41/12 también da 29, así que cuadra si git empareja unas 10 líneas que el t8 viejo y el nuevo tienen iguales (`d=…`, `mkdir -p`, `comprobar=…`, `D="$1"`, `CONTENEDOR=prueba`, `ok()`, `falla()`, `eval "$2"'`, `}`…). El arquitecto dice haberlo medido así.
8. **BusyBox.** Su `-path` compara con `fnmatch` sin `FNM_PATHNAME`, así que `cdr-*` también encuentra archivos dentro de los subdirectorios, igual que GNU `find` en los tests locales. Si alguna opción faltara, `find` sale distinto de 0 y la comprobación da `FALLA`: falla cerrada.
9. **Si otro test depende de la línea vieja, el verde lo detecta.** Ninguno de los otros `.bats` que revisé lo hace, y el comando de verde corre la suite completa `bats infra/asterisk/tests/` dos veces, con `PATH` normal y con `PATH=/usr/bin:/bin`.
10. **Seguridad y datos personales.** El listado muestra solo nombres, permisos y tamaños, nunca contenido. En la CI no hay llamadas reales y el remoto es `Graneros-Municipalidad/seguridad-graneros`, el mismo que pide `ci-github.sh`. No aparecen IPs, hosts ni secretos nuevos.

**Una mejora opcional, sin bloquear.** t8 comprueba que el listado aparece, pero no que nunca muestre el contenido de un archivo. Bastaría con escribir un texto testigo en `messages` y comprobar que no sale en `$output`. Agregarlo obliga a volver a medir los conteos de `humo-tuberias.bats`, así que conviene dejarlo para r7 junto con las comprobaciones negadas que siguen pendientes.

CRITICA: SIN_OBJECIONES
