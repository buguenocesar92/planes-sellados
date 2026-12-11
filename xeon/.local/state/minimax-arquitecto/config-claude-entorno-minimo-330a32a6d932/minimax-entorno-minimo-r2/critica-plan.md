Revisé el plan contra el código. Las tres tareas son correctas y no tengo objeciones que bloqueen.

**Diagnóstico.** Todas las referencias de archivo y línea que comprobé son correctas:
- `entorno-minimo.bats:546-562`: em22 corre la sonda sin redirigir stderr en la línea 558 y comprueba la ausencia de «conectado» en la 561.
- `minimax-cuentas.bats`: el mock de `claude-switch` está en las líneas 15-23, lee `$T` y `MOCK_EXIT` en las 18 y 22, y el test de `MOCK_EXIT=5` está en la 93. El `setup()` no aísla `HOME`, `TMPDIR` ni `bwrap`.
- `entorno-minimo.sh`: la lista blanca está en las líneas 143-150 (`T` y `MOCK_EXIT` no están, `MINIMAX_KEY_FILE` sí). La regla de remotos está en la 292-299, el montaje en solo lectura de `$c/config` en la 392, el de la key en la 422 y `--chdir "$repo"` en la 464.
- `aislar.bash:23` hace `unset ENTORNO_MINIMO_BWRAP`, así que el `export` debe ir después de `aislar_entorno`, como dice el plan.

**Tarea 1 (em22).** El `exit \${PIPESTATUS[0]}` devuelve el código de Python y no el de `tail`. `entorno_minimo_ejecutar` lo propaga tal cual (`entorno-minimo.sh:527-531`). Las tres aserciones son discriminantes:
- `status -eq 1` falla si la conexión entra (Python sale 0 e imprime «conectado» en la última línea).
- `*PermissionError*` excluye `ECONNREFUSED`, el 127 y cualquier error del lanzador.

**Tarea 2 (`minimax-cuentas.bats`).**
- El mock de `bwrap` copiado de `minimax-construye.bats:53-68` calcula `T` como `dirname(dirname(readlink -f $0))`, que da `$BATS_TEST_TMPDIR` porque `MOCKDIR=$T/bin`.
- `T="$(dirname "$PWD")"` dentro de `claude-switch` apunta al mismo directorio que usan el mock de `curl` (fuera del entorno) y las aserciones. Eso mantiene coherentes los archivos `agotada`, `usadas`, `sondadas` y `mock.exit`.
- El conteo de `1..13` coincide con los 13 `@test` del archivo (líneas 59 a 157).

**Tarea 3 (em35).** Recorrí la regex de la línea 292 con los siete casos y cada uno da el resultado que espera el plan:
- `ssh://git@`, `git+ssh://git@`, `SSH://` (se pasa a minúsculas) y `git@github.com:a/b` (sin esquema, no entra en la regex) pasan.
- `ssh://u:pw@` y `git+ssh://u:pw@` se rechazan por el `:`; `https://x@` se rechaza por el esquema.
- El mensaje imprime solo la clave, así que la aserción `!= *secreto-*` es válida.
- Cada mutación de `mutacion-em35.sh` rompe exactamente un caso: la primera, `ssh://u:secreto-ssh`; la segunda, `https://x@`.
- Cada texto a mutar aparece una sola vez, y el script comprueba que la mutación se aplicó. Ningún caso puede pasar con un retroceso.
- La copia de la skill va a `/tmp`, que no contiene `$HOME` ni el estado (ambos bajo `~/.cache`), así que no choca con el guardia de `entorno-minimo.sh:328-334`.
- El filtro `^em3[35]:` selecciona exactamente em33 y em35 (`1..2`), y no existe un em35 previo (el archivo termina en em34, línea 729).

**Seguridad.** El plan reconoce explícitamente los vectores de credenciales de git que quedan abiertos (`pushurl`, `insteadOf`, `include*`, `config.worktree`, token como usuario ssh) y los manda a un slug de seguimiento con una regla de operación provisional. No veo inyección ni exposición de secretos en los tests: las keys son de prueba y viven en `$BATS_TEST_TMPDIR`.

**Lo que no pude comprobar:**
- **El sha256 de `mutacion-em35.sh`:** no tengo shell. La comprobación del plan falla en cerrado (`sha256sum -c --strict &&`), así que una discrepancia la detecta el coordinador y no deja pasar nada.
- **Que `~/bin/carga-segura` exista:** el diagnóstico dice que ya se usó sobre dd6dce0.

CRITICA: SIN_OBJECIONES
