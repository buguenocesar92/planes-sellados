Contrasté el plan con el código del worktree. El plan está escrito como plantilla genérica de «grupo A» y no reconoce lo que este kit ya tiene. Si MiniMax lo sigue al pie de la letra, rompe la receta que ya funciona, duplica pruebas que ya existen y puede terminar reescribiendo el contrato de respaldo.

1. **Tarea 1 obliga a usar la forma (A), y el kit tiene otra.** El plan dice «se conserva la que ya tenga el kit», pero el único test que trae comprueba la forma (A): `include` y 2 líneas útiles (plan.md:102-105). `deploy/compose.yaml` es una copia byte a byte de `compose.yaml`, con rutas relativas a la raíz (`deploy/compose.yaml:41,164,341`). Eso no es ni (A) ni (B) ni (C). Además, `tests/deploy.bats:53-60` exige esa copia exacta con `cmp` y explica por qué: Coolify usa `--project-directory <raíz>`, y un `include` deja el archivo sin servicios.
   - Riesgo: MiniMax convierte `deploy/compose.yaml` a la forma (A) para pasar el test, y eso rompe `deploy.bats` y el despliegue en Coolify.
   - **Corrección:** añadir una forma (D) «copia exacta del compose de la raíz, renderizada con `--project-directory` en la raíz», declarar que este kit es (D) y prohibir tocar `deploy/compose.yaml`.

2. **`tests/receta.bats` duplica `tests/deploy.bats`.** El diagnóstico marca `tests/receta.bats` como «FALTA», pero `tests/deploy.bats` ya cubre lo mismo y con más rigor:
   - solo nombres en el `.env.example`: `deploy.bats:22-25`;
   - variables del compose: `:27-33`, que cubre también las `${VAR:-x}`;
   - catálogo igual a la receta: `:35-39`;
   - claves del catálogo: `:41-45`;
   - el render: `:62-70`.

   **Corrección:** quitar la creación de `receta.bats` en las Tareas 1 y 3. La Tarea 1 pasa a ser «verificar que `bats tests/deploy.bats` está en verde; sin cambios salvo defecto». La clave nueva del catálogo (`ensayo_resultado`) se añade a la lista de `deploy.bats:42`.

3. **La verificación de la Tarea 1 no comprueba lo que dice.** Usa `docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q` sin `--project-directory` (plan.md:122). Así, los binds `./authzed-postgres-bootstrap.sh`, `./ops` y `./cube` se resuelven dentro de `deploy/`, donde no existen, y `config -q` sale 0 de todos modos.
   - **Corrección:** usar `docker compose --project-directory . -f deploy/compose.yaml --env-file "$TMP_ENV" config -q`, como hace `deploy.bats:68`. Escribir el comando completo, con la creación y el borrado de `TMP_ENV` (`mktemp` + `trap`), en vez de dejarlo en prosa.

4. **La Tarea 2 ignora el ensayo que ya existe.** `tests/e2e/respaldo_real.sh` ya hace el ensayo real: base del kit en Docker, `backup.py`, `check_backup.py`, drop, vaciado de volúmenes, `restore.py` y `restored_rows=1`. El catálogo lo cita en `catalogo.yaml:122-123`. El plan manda crear `tests/ensayo-restauracion.sh` desde las referencias de gokapi y kimai, lo que deja dos ensayos divergentes.
   - **Corrección:** `git mv tests/e2e/respaldo_real.sh tests/ensayo-restauracion.sh`, o bien conservar `respaldo_real.sh` y hacer que el nuevo sea su evolución, nunca una copia paralela. Cambios mínimos:
     - imprimir `seeded_rows=`, `tables_after_drop=`, `restored_rows=` y `restored_files=` en lugar de `filas_antes` y `tablas_tras_borrado` (`respaldo_real.sh:70,80`);
     - sembrar 1 archivo por volumen en `uploads`, `saml` y `redis` mediante `backup-tools`, y comprobarlo tras restaurar;
     - actualizar `respaldo.prueba_real` en el catálogo. Ojo: `deploy.bats:47-51` falla si el catálogo cita una ruta que ya no existe.

5. **El «contrato común» contradice el kit, y «corrección mínima» invita a reescribir los scripts.** Cuatro de sus puntos no se cumplen hoy:
   - `restore.py:4` exige `--accept-restored-jobs`, no `--confirmar CONFIRMAR_RESTAURACION`;
   - `check_backup.py` y `common.verify` terminan siempre con `SystemExit(str)`, es decir salida 1, no 2/4 (`common.py:23-28`);
   - `manifest.json` no tiene `software` ni `base` (`backup.py:20`) y `verify` exige `product` (`common.py:23`);
   - el `.env` sale en claro, y lo dicen tanto `backup.py:18,21` como `catalogo.yaml:119-121`; el kit no usa age.

   Implementar todo eso no es mínimo: es cifrado nuevo, otra interfaz y otros códigos de salida, y rompe `respaldo_real.sh`, `docs/RESPALDO.md` y el operador. **Corrección:** decidirlo de forma explícita. Mi recomendación es pasar a «Fuera de alcance» la alineación con el contrato age y los flags y códigos comunes, y dejar el ensayo con la interfaz real (`restore.py <dir> --accept-restored-jobs`). La deuda queda registrada en el catálogo, que ya la declara. Si César quiere alinearlo, que sea una tarea propia con tests rojos de cada código de salida.

6. **El ensayo debe conservar el mismo `.env` entre respaldo y restauración, y el plan no lo dice.** `restore.py:16-18` aborta si los 8 secretos del `.env` destino no coinciden con los del respaldo. `restore.py:7-9` exige además el mismo sha256 de cada archivo de `CONFIG`, que incluye `docs/IMAGENES.json` (`common.py:4`). Un `.env` «sintético generado al vuelo» que se regenere antes de restaurar hace fallar el ensayo.
   - **Corrección:** indicarlo: un solo `.env` sintético para todo el ensayo, y copiar `docs/IMAGENES.json` y el resto de `CONFIG` a la copia temporal, como en `respaldo_real.sh:32-35`.

7. **La verificación de la Tarea 2 puede pasar en falso.**
   - «La salida contiene `seeded_rows=1`…» no se comprueba de forma automática: `verificar.sh` solo guarda el código de salida.
   - `grep -cE "scripts/(backup|check_backup|restore)\.py" … -ge 3` se cumple con comentarios.
   - `restored_files` no se verifica.

   **Corrección:** usar un comando único:
   ```
   out=$(/home/cesar/bin/carga-segura ensayo-hefesto-formularios-formbricks -- bash tests/ensayo-restauracion.sh) && printf '%s\n' "$out" | grep -qx 'seeded_rows=1' && … grep -qx 'tables_after_drop=0' && … grep -qx 'restored_rows=1' && … grep -qE '^restored_files=4 \('
   ```
   Para la llamada real, exigir `grep -cE '^[^#]*python3 scripts/(backup|check_backup|restore)\.py'`. Exigir también la prueba roja: con un `restore.py` que no restaure nada (por ejemplo, saltándose el bucle `tar`), el ensayo debe salir distinto de 0.

8. **La Tarea 3 duplica claves del catálogo.** `despliegue` ya tiene `estado: no-desplegado`, `url: null`, `verificado_el` y `evidencia` (`catalogo.yaml:102-111`). Añadir `verificado:` crea una clave paralela con otra redacción. Por otra parte, `licencia` y el digest ya están (`catalogo.yaml:11-23`).
   - **Corrección:** limitar la Tarea 3 a añadir bajo `respaldo` las claves `ensayo: tests/ensayo-restauracion.sh` y `ensayo_resultado: "<líneas reales>, 2026-12-06"`, y a actualizar `prueba_real` y `ultima_prueba` si hubo `git mv`. Prohibido tocar `despliegue`, `software` y `variables`.

9. **La Tarea 4 nombra cosas que no existen y deja huecos.**
   - No hay job `trivy` en `.github/workflows/ci.yml`, que tiene un único job `validar` (`ci.yml:28`).
   - gitleaks 8.18.4, `permissions: contents: read` y `bats tests/` ya están (`ci.yml:20-21,43,61`).
   - Lo que de verdad falta: `bash -n` y `shellcheck` sobre `tests/*.sh` y `tests/e2e/*.sh`, porque hoy solo se revisa `scripts/coolify-check.sh` (`ci.yml:51,56`), y el render de `deploy/compose.yaml`. Ese render ya lo hace `bats tests/` a través de `deploy.bats:62`.

   **Corrección:** quitar la mención a `trivy` y escribir el cambio exacto: en los pasos de sintaxis y Shellcheck, añadir `tests/ensayo-restauracion.sh` y los scripts de `tests/e2e/` (este último solo si sigue existiendo).

10. **La regla de Docker no cubre los comandos `config` de los bats.** La sección `## Docker permitido` (plan.md:76-83) autoriza Docker solo para el ensayo y para `docker compose … config`. Sin embargo, `bats tests/` ejecuta `docker compose config` y `scripts/coolify-check.sh` (`compose.bats:12,45,94`). **Corrección:** añadir `bats tests/` (que solo hace `config`, sin levantar contenedores) a la lista permitida. Prohibir de forma explícita ejecutar `tests/e2e/respaldo_real.sh` fuera de `carga-segura`.

11. **La verificación final no incluye la suite existente.** `final` corre solo `bats tests/receta.bats`. **Corrección:** `bats tests/ && python3 -m py_compile scripts/*.py && bash -n tests/*.sh && shellcheck -S warning tests/*.sh`. Así una regresión en `compose.bats` o `deploy.bats` causada por las tareas no pasa en verde.

12. **El diagnóstico es inexacto y desorienta al constructor.**
   - Omite `tests/e2e/respaldo_real.sh` como ensayo existente.
   - Omite `docs/RESPALDO.md` y `docs/IMAGENES.json`: son parte de `CONFIG` y del catálogo, y quedan ocultos por el filtro «sin docs».
   - Presenta «primeras líneas útiles: `services: postgres:`» sin decir qué forma es.

   **Corrección:** reescribir el diagnóstico con estos hechos y con archivo:línea, como exige el flujo.

CRITICA: OBJECIONES
