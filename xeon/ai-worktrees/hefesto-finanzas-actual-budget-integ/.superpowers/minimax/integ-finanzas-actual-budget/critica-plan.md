Ya revisé el plan contra el código. Ahora escribo las objeciones.

# Crítica del plan `integ-finanzas-actual-budget`

El plan está escrito para un kit genérico, pero este kit ya tiene la receta, la prueba real del respaldo y el catálogo (lo dice el commit `8f4e3ce`). Tal como está, la Tarea 1 no puede cumplirse sin romper la suite actual, y la Tarea 2 crearía un duplicado de la prueba real que ya existe.

1. **La Tarea 1 obliga a una forma de receta que este kit no usa, y su test falla con el código actual.**
   - `deploy/compose.yaml` es una copia byte a byte del `compose.yaml` de la raíz. Sus binds `./ops` (líneas 34 y 54) se resuelven desde la raíz del repo, a propósito.
   - `tests/deploy.bats:53-60` lo exige con `cmp`, y explica que Coolify no soporta `include`. `deploy/README.md:3-8` lo documenta igual.
   - El test que el plan da completo (`receta.bats`, líneas 105-108) exige la forma (A): solo `include`, con dos líneas útiles. Falla hoy.
   - La forma (B) exige reescribir a `../ops`, lo que rompe el `cmp` de `deploy.bats`.
   - Ninguna de las tres formas describe este kit, así que el implementador terminará rompiendo un test o la receta de Coolify.
   - **Corrección:** declarar una forma (D): copia exacta con `--project-directory` en la raíz, ya cubierta por `tests/deploy.bats:53-60`. En este kit, la Tarea 1 no crea `deploy/compose.yaml` ni el test de forma.

2. **`tests/receta.bats` duplica `tests/deploy.bats`.**
   - El test de que `.env.example` lleva solo nombres ya está en `deploy.bats:22-25`.
   - El test de que cubre las variables del compose ya está en `deploy.bats:27-33`.
   - El test de claves del catálogo ya está en `deploy.bats:41-45`.
   - Con dos fuentes de verdad, una se puede corregir y la otra no.
   - **Corrección:** no crear `tests/receta.bats`. Las aserciones nuevas (`ensayo:`, `ensayo_resultado:`) se añaden a `tests/deploy.bats`, en la lista de la línea 42. Las verificaciones de las Tareas 1, 3 y final pasan a ser `bats tests/deploy.bats`.

3. **El render de la Tarea 1 (línea 125) falla o valida lo que no es.**
   - `deploy/.env.example:4` tiene `COMPOSE_PROJECT_NAME=`. Con el `sed` del plan queda `COMPOSE_PROJECT_NAME=__PLACEHOLDER__`, y Compose rechaza un nombre de proyecto con mayúsculas o que empiece con `_`. El comando sale distinto de 0 por una causa ajena a la receta.
   - Sin `--project-directory .`, `./ops` se resuelve como `deploy/ops`, que no existe. `config -q` no comprueba que el origen del bind exista, así que un render "verde" no prueba la receta real.
   - `TMP_ENV` nunca se define dentro del comando entre comillas que recibe `verificar.sh`, así que el paso es ambiguo para un implementador literal.
   - **Corrección:** usar `bats tests/deploy.bats`, cuyo test de las líneas 62-70 ya hace el render correcto (`--project-directory "$RAIZ"`, plantilla en `$BATS_TEST_TMPDIR`). Si se quiere el comando explícito:
     ```bash
     T=$(mktemp) && sed -E 's/^COMPOSE_PROJECT_NAME=$/COMPOSE_PROJECT_NAME=ensayo/; s/^([A-Za-z_][A-Za-z0-9_]*=)$/\1__PLACEHOLDER__/' deploy/.env.example > "$T" && docker compose --project-directory . --env-file "$T" -f deploy/compose.yaml config -q; r=$?; rm -f "$T"; exit $r
     ```

4. **La Tarea 2 manda crear una prueba que ya existe.**
   - `tests/e2e/respaldo_real.sh` ya hace el ciclo real: SQLite en el volumen, `backup.py`, `check_backup.py`, borrar la tabla y vaciar el volumen, `restore.py --confirmar`, y `restored_rows=1`.
   - `catalogo.yaml:54` y `deploy/README.md:54-60` la referencian.
   - **Corrección:** decidir una de dos y escribirla en el plan:
     - (a) adaptar `tests/e2e/respaldo_real.sh` al formato de salida estricto, con proyecto `ensayo-finanzas-$$` y las líneas `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1` y `restored_files=2 (data)`;
     - (b) crear `tests/ensayo-restauracion.sh` como envoltorio mínimo que ejecuta el e2e y traduce su salida.

     Recomiendo (a), conservando la ruta, porque el catálogo y el README ya la citan. Hay que precisar qué significan los marcadores en este kit:
     - `tables_after_drop` es el número de tablas `hefesto_prueba` que quedan tras el `DROP`.
     - El archivo sembrado es `/files/user-files/testigo.txt`, en el único volumen, `data`.
     - `restored_files` cuenta `account.sqlite` más `testigo.txt`, comparando el contenido.

5. **El ensayo depende de cosas del kit que el plan no menciona.**
   - `restore.py:19-22` exige que los archivos de configuración (`common.py:16-18`: los tres compose y los `ops/*`) coincidan por sha256 con la copia de trabajo.
   - `restore.py:27-31` exige todos los servicios detenidos y el volumen `data` vacío.
   - `backup.py:30-32` detiene `app` y aborta si sigue en marcha.
   - **Corrección:** añadir a la Tarea 2: la copia temporal incluye `compose.yaml`, `compose.bootstrap.yaml`, `compose.rehearsal.yaml` y `ops/` sin modificar después del respaldo. Antes de restaurar se ejecuta `docker compose stop`, y el volumen se vacía con `filetools` (`find /files -mindepth 1 -delete`), como hace `respaldo_real.sh:101-113`.

6. **La salida estricta de la Tarea 2 no se puede comprobar con `verificar.sh`.**
   - `verificar.sh` solo guarda el código de salida.
   - Además, `grep -c "scripts/(backup|check_backup|restore)\.py" … -ge 3` se cumple con tres comentarios. Pasaría aunque el script no ejecutara nada.
   - **Corrección:** que la verificación compruebe la salida por sí misma:
     ```bash
     … -- bash tests/ensayo-restauracion.sh | tee /tmp/ensayo.$$ && grep -qx 'seeded_rows=1' /tmp/ensayo.$$ && grep -qx 'tables_after_drop=0' /tmp/ensayo.$$ && grep -qx 'restored_rows=1' /tmp/ensayo.$$ && grep -qE '^restored_files=[0-9]+ \(data\)$' /tmp/ensayo.$$
     ```
     Con `set -o pipefail` delante. Y sustituir la cuenta de líneas por `grep -vE '^\s*#' … | grep -cE '^\s*python3 scripts/(backup|check_backup|restore)\.py'`.

7. **La Tarea 3 duplica claves del catálogo.**
   - `despliegue` ya tiene `estado`, `url`, `verificado_el` y `evidencia` (`catalogo.yaml:41-46`). El plan pide añadir `verificado:` con un texto distinto.
   - La licencia y los componentes ya están (`catalogo.yaml:12-17`).
   - **Corrección:** en `despliegue` no añadir nada. En `respaldo`, añadir solo `ensayo:` y `ensayo_resultado:`, o reutilizar `prueba_real` y `ultima_prueba` si se elige la opción (a) del punto 4. En `software.imagen`, sustituir el texto "fijada por digest" por los digests reales de `compose.yaml:3` y `compose.yaml:45`, copiados textualmente. No crear claves nuevas.

8. **El test de catálogo de la Tarea 3 es demasiado débil.**
   - `'licencia'`, `'estado:'` y `'url:'` sin anclar coinciden con cualquier línea, incluso dentro de la `nota_legal`.
   - **Corrección:** como en el punto 2, añadir `ensayo_resultado` (o `ultima_prueba`) a la lista de `tests/deploy.bats:42`, que ya ancla con `^[[:space:]]*clave:`. Añadir también un test que exija que `ensayo_resultado` contenga `restored_rows=1`.

9. **A la Tarea 4 le falta el alcance exacto.**
   - El `shellcheck` de la CI solo recorre `scripts/` (`ci.yml:83-85`). El glob `tests/*.sh` del plan no incluye `tests/e2e/respaldo_real.sh`.
   - El render de la CI usa el `compose.yaml` de la raíz con el `.env.example` de la raíz (`ci.yml:53-67`). Si se añade el render de `deploy/`, tiene los mismos problemas del punto 3.
   - **Corrección:**
     - shellcheck y `bash -n` sobre `find tests -name '*.sh'`.
     - El render de `deploy/compose.yaml` no se añade a la CI, porque ya lo hace `bats tests/` mediante `deploy.bats:62-70`.
     - Escribir que `permissions`, gitleaks 8.18.4 y `bats tests/` ya están (`ci.yml:8-9, 29, 98`), para que el implementador no los toque.

10. **El `py_compile` local ensucia el árbol.**
    - `python3 -m py_compile scripts/*.py` deja `scripts/__pycache__` en el worktree.
    - **Corrección:** usar `PYTHONPYCACHEPREFIX="$(mktemp -d)" python3 -m py_compile scripts/*.py`, o confirmar en el plan que `.gitignore` ignora `__pycache__`.

11. **`VALIDACION.txt` queda indefinido.**
    - El diagnóstico lo marca FALTA, pero la Tarea 2 dice "si existe", y el kit tiene `docs/VALIDACION.md`.
    - **Corrección:** indicar que se actualiza `docs/VALIDACION.md` con la fecha, el comando y las cuatro líneas reales. No crear `VALIDACION.txt`.

12. **El diagnóstico no refleja el estado real.**
    - El diagnóstico se tomó sobre `hefesto/develop`, que ya incluye `8f4e3ce` (receta, prueba real y catálogo), pero lista solo presencias y ausencias.
    - **Corrección:** añadir al diagnóstico, con archivo:línea, `tests/deploy.bats:53-60`, `tests/e2e/respaldo_real.sh`, `catalogo.yaml:37-55` y `deploy/README.md:3-8`. Así el implementador sabe que se trata de completar lo que hay, no de construir desde cero.

CRITICA: OBJECIONES
