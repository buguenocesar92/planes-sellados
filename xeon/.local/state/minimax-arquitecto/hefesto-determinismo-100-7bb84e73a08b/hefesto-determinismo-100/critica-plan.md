He revisado el plan contra `estado.sh`, `cuota.sh`, `semaforo-lib.sh`, `recortar.sh` y `det-estado.bats`. La rama ya tiene en `git log` los commits de las Tareas 1-bis, 4-bis, 5-bis, 6 y la verificación final (`55b0e0c`..`d216d87`), así que lo único que queda por construir es la Tarea 7. Ahí están casi todas las objeciones.

## Objeciones

1. **El archivo trae texto ajeno al plan.** La Tarea 7 aparece dos veces (líneas 610-623 y 631-644) y hay dos `PLAN_LISTO` (625 y 646). Las líneas 627-629 son un mensaje de otra sesión: hablan de `hefesto-portal-docs-legal-calendario` y dicen «no lo escribí… ni lo sellé». El constructor puede leer esas líneas como instrucciones.
   **Corrección:** borrar las líneas 625-646 y dejar una sola Tarea 7 seguida de un único `PLAN_LISTO` al final.

2. **«ORDEN DE TRABAJO» (16-26) manda rehacer tareas ya cerradas y deja fuera la Tarea 7.** Dice «En esta ronda se hacen solo estos pasos» y enumera 1-bis, 4-bis, 5-bis, 6 y la verificación final, que ya están en HEAD (`d216d87`). La regla «no declares terminada si `c86d6ad..HEAD` < 5 commits» ya se cumple, así que no sirve de control.
   **Corrección:** reescribir la sección para que diga «Esta ronda: solo la Tarea 7. Las Tareas 0-6 y la verificación final están cumplidas en `55b0e0c`..`d216d87`; no tocarlas». El control pasa a ser «`git log --oneline d216d87..HEAD` muestra al menos 1 commit que agrega `tests/det-bordes.bats`». Las Tareas 1-bis a 6 quedan marcadas como CUMPLIDAS.

3. **La Tarea 7 no trae los tests completos.** CLAUDE.md exige «`## Tarea N` con tests de aceptación completos y comando de verificación». bo1-bo8 son prosa: falta el contenido de `det-bordes.bats`, el paso rojo/verde con `verificar.sh … 7`, el `git add` y el `git commit --only -- …`. Además, para un ejecutor sin criterio, la «barrera de archivo» no está definida.
   **Corrección:** escribir `det-bordes.bats` completo, igual que en las Tareas 1-bis y 6. Declarar que, como son solo tests, no hay paso `--rojo`, o indicar cuál es el rojo esperado. Agregar `bash $S/verificar.sh hefesto-determinismo-100 7 'bats skills/minimax-con-arquitecto-claude/tests/det-bordes.bats'` y el commit exacto.

4. **bo2 falla siempre con el código actual, y su arreglo está prohibido.**
   - `_lock_disco`/`_unlock_disco` crean `$LOCKS/<recurso>.lock` con `exec {fd}>>` (`estado.sh:175,202`) y nunca lo borran.
   - Un `.meta` vencido no se borra: el lock de c lo sobrescribe (`estado.sh:187`).
   - La afirmación «se limpian al soltar o al vencer» es falsa para `.lock`, y para el vencimiento.
   - Borrar el `.lock` (el archivo del `flock`) abre una carrera de unlink que rompe la exclusión mutua.
   - El «Fuera de alcance» (línea 600) además prohíbe tocar cualquier línea de `estado.sh` distinta de la 88, lo que contradice el «el arreglo va en `scripts/determinista/*`» de la Tarea 7.

   **Corrección:** bo2 debe afirmar que, al final, el único `.meta` existente tiene como dueño a `c` y que `<recurso>.lock` puede persistir, porque es el archivo del flock. Además hay que resolver la contradicción: o se autoriza explícitamente qué funciones de `estado.sh` pueden cambiar, o se quita la línea 600 para la Tarea 7.

5. **bo4 en disco falla por diseño: es un bug real con el arreglo prohibido.** `_incr_disco` usa `flock -n` (`estado.sh:279-282`) y sale 1 si hay contención. Con 50 `incr` en paralelo varios fallan y `get personal` da menos de 150. Pasa lo mismo con `_set_disco` (`estado.sh:261`).
   **Corrección:** decidir en el plan si es un bug (y entonces autorizar cambiar `flock -n` por `flock -w 5` en `_incr_disco` y `_set_disco`, con su test) o si es el contrato (y entonces bo4 debe contar los `incr` que salen 0 y afirmar `get` = 100 + éxitos). Además, «al revés, lo mismo» es ambiguo: escribir el caso explícito `set muni 100` + 50 `incr muni 1` con `personal` sin cambio.

6. **bo5 pide una salida que no existe.**
   - `cuota.sh estado muni` imprime `muni <color> <pct> <u>/<tope>`, o `muni - 0 0/0` si no hay tope (`cuota.sh:104`). Nunca imprime solo `verde` ni `desconocido`.
   - `semaforo_color` nunca devuelve `desconocido` (`semaforo-lib.sh:89`: «nunca devuelve otra cosa»).
   - `semaforo_color` decide el dominio con `$(pwd)` contra `$HOME/Dev/muni` (`semaforo-lib.sh:107`, `estado.sh:307`), pero el test no dice qué `HOME` ni qué `cd` usar.
   - La ruta del contador corrupto depende de `TZ=America/Santiago date +%F` (`estado.sh:36`).

   **Corrección:** especificar `HOME=$BATS_TEST_TMPDIR/h`, `mkdir -p $HOME/Dev/muni`, `cd` a esa carpeta y `SEMAFORO_LIMITE_MUNI=100`. El archivo corrupto va en `$ARQ_GLOBAL/det/cuota/muni-$(TZ=America/Santiago date +%F)` con texto basura. Esperar `estado muni` → `muni verde 0 0/100`, salida 0, y `semaforo_color` → `verde`. Para el puerto cerrado, el mismo resultado.

7. **bo8 como `@test` dentro de `det-bordes.bats` se llama a sí mismo sin fin.** `run-all.sh` corre todos los `tests/*.bats`, incluido `det-bordes.bats`, que volvería a correr `run-all.sh`. Ese riesgo es justamente el que obligó a crear `DET_RUN_ALL_DIR` (`run-all.sh`, comentario en la línea 356 del plan).
   **Corrección:** bo8 no es un test. Pasa a ser un comando de verificación: `bash $S/verificar.sh hefesto-determinismo-100 7 'bash skills/minimax-con-arquitecto-claude/tests/run-all.sh'`, con salida esperada `Suite en verde (N omitidos).`

8. **La regla de omitidos de bo8 está mal planteada.** Todo `redis-server` admite `requirepass`, así que esa condición nunca se da. El caso real es que no haya `redis-server`: entonces se omiten bo1, bo3, bo4 y bo6 en su parte Redis, igual que en `det-estado.bats:54`.
   **Corrección:** «los subcasos Redis de bo1/bo3/bo4/bo6 hacen `skip "redis-server no instalado"` si `_iniciar_redis` falla; ningún otro skip está permitido». Para bo6, `_iniciar_redis` necesita un parámetro `--requirepass`: hay que dar la función completa, porque `det-estado.bats:18-33` no lo admite.

9. **La aserción de bo1 sobre Redis es ambigua.** «No queda ninguna clave `hefesto:lock:*` de a ni de b» no se puede verificar tal cual, porque después del lock de c existe `hefesto:lock:X` con valor `c`.
   **Corrección:** afirmar que `redis-cli -p $P GET hefesto:lock:<recurso>` devuelve exactamente `c`.

10. **A bo6 le falta precisión y le sobra alcance.**
    - El muestreo de `ps` en bucle no garantiza capturar el `redis-cli`, que dura milisegundos. Puede pasar aunque la contraseña estuviera en el argv.
    - «Mientras el lock está tomado» no tiene sentido: el lock en Redis es solo una clave y no hay ningún proceso vivo.

    **Corrección:** usar el patrón que ya tiene `det-estado.bats` («redis-cli FALSO que registra su argv y su entorno»). Un `redis-cli` falso que escribe `"$@"` en un archivo y delega al real. Se afirma que el archivo de argv no contiene `S3cr3t0Prueba` y que `REDISCLI_AUTH` llegó por el entorno. Se mantiene el chequeo de stdout, stderr y `grep -r` sobre `$ARQ_GLOBAL`.

11. **bo7 no define la entrada.** `recortar.sh` solo recorta lo que está entre `### VERIFICAR inicio ` y `### VERIFICAR fin ` (`recortar.sh:62,71`). Con n=35 el bloque queda en 1 + 5 + 1 + 30 + 1 = 38 líneas, pero «cabecera» y «ERROR final en la última línea» son ambiguos: si la última línea es el `fin`, `ERROR final` no puede serlo. Además, `contexto-recortar.bats` ya cubre `recortar.sh`.
    **Corrección:** dar la entrada exacta: `### VERIFICAR inicio x`, 249 líneas `linea N`, `ERROR final` y `### VERIFICAR fin x exit=1`. Esperar 38 líneas, la primera `### VERIFICAR inicio x`, la penúltima `ERROR final` y la última el `fin`. Si ya existe en `contexto-recortar.bats`, eliminar bo7.

12. **La zona sensible no está declarada para la Tarea 7.** Si bo4 o bo5 obligan a tocar `estado.sh` o `cuota.sh`, de los que depende `semaforo-lib.sh`, el plan no lo marca.
    **Corrección:** agregar «Si la Tarea 7 modifica `estado.sh` o `cuota.sh`, es zona sensible y requiere `confirmar` de otra casa que no sea Codex».

CRITICA: OBJECIONES
