# Crítica del plan `integ-diagramas-drawio`

El plan es la plantilla de los kits que tienen base de datos, copiada sin adaptarla a este kit. Este kit no tiene base ni volúmenes, y la rama parte de `fe554fa` (PR #8, «receta de despliegue, prueba real del respaldo y catálogo»), que ya dejó hecha casi toda la integración. Si se ejecuta al pie de la letra, el plan produce una base sintética de teatro, tests duplicados y claves de catálogo repetidas.

## Objeciones

1. **El diagnóstico dice «FALTA» sobre cosas que ya existen con otro nombre.**
   - `tests/deploy.bats` ya cubre lo que pide `receta.bats`:
     - plantilla sin valores (test 2);
     - variables del compose (test 3);
     - variables del catálogo (test 4);
     - claves del catálogo (test 5);
     - copia exacta con `cmp` (test 7, `tests/deploy.bats:53-60`);
     - render del compose (test 8).
   - `tests/e2e/respaldo_real.sh` ya es el ensayo real de respaldo y restauración (`:37-87`).
   - **Corrección:** reescribir el diagnóstico con esos archivos. Cada tarea debe declarar qué falta respecto de ellos. Si una tarea no aporta nada nuevo, queda como «no aplica».

2. **Tarea 2: lo que exige es imposible o es teatro.**
   - El kit no tiene base de datos:
     - `DATABASE = 'ninguna'` en `scripts/backup.py:23`;
     - `catalogo.yaml:46` dice «sin base de datos ni volumen»;
     - el único montaje es `./ops:/opt/hefesto:ro` (`compose.yaml:21`).
   - `backup.py:24` respalda solo `compose.yaml`, `compose.bootstrap.yaml`, `ops/Caddyfile` y `ops/start.sh`, más `env.vars` y `env.age`.
   - Por eso no puede imprimir `seeded_rows=1`, `tables_after_drop=0` ni `restored_rows=1`. La cláusula «la base es sintética» empujaría al implementador a montar un PostgreSQL que el kit nunca usa.
   - **Corrección:**
     - `tests/ensayo-restauracion.sh` queda como envoltorio mínimo que llama a `tests/e2e/respaldo_real.sh`, o se omite y se acepta `respaldo_real.sh` como ensayo.
     - Las líneas exigidas pasan a ser `archivos_restaurados_identicos=5`, `http_sin_credenciales=401`, `http_con_credenciales=200` y la línea `OK:`.
     - Eliminar toda mención de filas, tablas y base sintética.

3. **Tarea 1: el test literal no corresponde a la forma que tiene el kit.**
   - El bloque de código hace la comprobación de la forma (A): `include` y dos líneas útiles. El kit usa la forma (B), copia exacta (`deploy/compose.yaml` es idéntico a `compose.yaml`).
   - El test alternativo de (B), con `sed 's|- \./…:|- ../…:|'`, no cambia nada aquí, porque el bind está en forma de flujo: `volumes: [./ops:/opt/hefesto:ro]`. Además contradice a `deploy.bats:53-60`, que exige copia byte a byte.
   - **Corrección:** no crear `tests/receta.bats`, porque `deploy.bats` ya lo cubre. Si se insiste, el primer test debe ser `cmp "$RAIZ/compose.yaml" "$RAIZ/deploy/compose.yaml"` y no puede haber ningún otro test duplicado.

4. **Tarea 1: la verificación puede fallar o dar un falso verde.**
   - `$TMP_ENV` no se crea dentro del comando que se pasa a `verificar.sh`. Si la variable está vacía, el comando falla o lee otro archivo.
   - Además falta `--project-directory .`. Sin él, `./ops` resuelve a `deploy/ops`, que no existe. `config -q` no comprueba los binds, así que no lo detecta.
   - **Corrección:** usar `'T=$(mktemp) && sed -E "s/^([A-Za-z_][A-Za-z0-9_]*=)$/\1__PLACEHOLDER__/" deploy/.env.example > "$T" && docker compose --project-directory . --env-file "$T" -f deploy/compose.yaml config -q; r=$?; rm -f "$T"; exit $r'`.
   - **Riesgo a verificar:** si Coolify usa `deploy/compose.yaml` con `deploy/` como directorio base, el bind `./ops` apunta a una ruta inexistente. Debe quedar anotado en `deploy/README.md` (que diga «Base Directory = raíz») o como pendiente.

5. **Tarea 3 duplica claves que ya existen en el catálogo.**
   - Ya existen `respaldo.prueba_real` (`catalogo.yaml:48`), `respaldo.ultima_prueba` (`:49-52`), `despliegue.verificado_el` y `evidencia` (`:36-39`), y `licencia` (`:12,15`).
   - Añadir `ensayo:`, `ensayo_resultado:` y `verificado:` crea dos fuentes para el mismo dato. El portal lee este archivo (`:2`).
   - **Corrección:** el único cambio permitido es actualizar `prueba_real` o `ultima_prueba` si el ensayo cambia de ruta o de resultado. No se añaden claves nuevas ni el test de la Tarea 3, que ya es `deploy.bats` test 5.

6. **El test de catálogo de la Tarea 3 pasaría aunque el catálogo estuviera mal.**
   - `grep -qE 'estado:'` y `'url:'` aciertan en cualquier sitio del archivo, también en comentarios o en otra sección. `'licencia'` acierta incluso con `licencia: NO VERIFICADO`.
   - **Corrección:** si se conserva algún test, parsear con `python3 -c 'import yaml…'` y comprobar `d["despliegue"]["estado"]`, `d["respaldo"]["prueba_real"]` existe como archivo, etc.

7. **Tarea 2: «la salida contiene …» no se verifica en ningún paso.**
   - `verificar.sh` solo guarda el código de salida.
   - El chequeo estático `grep -c "scripts/(backup|check_backup|restore)\.py" -ge 3` pasa con tres comentarios.
   - **Corrección:** `'set -o pipefail; /home/cesar/bin/carga-segura ensayo-hefesto-diagramas-drawio -- bash tests/ensayo-restauracion.sh | tee /dev/stderr | grep -qx "archivos_restaurados_identicos=5"'`, y lo mismo para `http_sin_credenciales=401` y `http_con_credenciales=200`. Quitar el grep de conteo.

8. **`VALIDACION.txt` no existe; el que existe es `docs/VALIDACION.md`, y el plan lo ignora.**
   - **Corrección:** indicar «actualizar `docs/VALIDACION.md` con fecha, comando y líneas reales del ensayo». No crear `VALIDACION.txt`.

9. **Tarea 4: faltan cambios concretos y una verificación de la CI.**
   - Sobre `ci.yml`, la CI actual:
     - renderiza `compose.yaml` y no `deploy/compose.yaml` (`ci.yml:32-68`);
     - pasa shellcheck solo sobre `scripts/**/*.sh` (`:70-89`);
     - corre `bats tests/` sin recursión.
   - Ya tiene gitleaks 8.18.4 y `permissions: contents: read`.
   - La verificación del plan (gitleaks) no comprueba que el YAML editado siga siendo válido.
   - **Corrección:** enumerar exactamente los tres cambios:
     - render de `deploy/compose.yaml` con `--project-directory .` y `deploy/.env.example`;
     - `shellcheck -S warning` y `bash -n` sobre `tests/*.sh tests/e2e/*.sh`;
     - nada más.
   - Añadir a la verificación `python3 -c 'import yaml,sys; yaml.safe_load(open(".github/workflows/ci.yml"))'` (o `actionlint` si está instalado).

10. **«Docker permitido» no encaja con el script que ya existe.**
    - `respaldo_real.sh` usa el proyecto `e2e-diagramas-$$` (`:71-83`) y ejecuta `docker compose up`, no un contenedor de base.
    - La regla «nombre con `ensayo-`» lo dejaría fuera de la autorización.
    - Ese script además genera el hash bcrypt con la imagen de Caddy (`:40-42`), y eso es otro `docker run`.
    - **Corrección:** autorizar explícitamente el prefijo `e2e-diagramas-$$` (o pedir renombrarlo a `ensayo-diagramas-$$`). Autorizar también el `docker run --rm caddy… hash-password` efímero y el `up -d --wait` y `down -v` del proyecto propio.

11. **Falta definir el criterio de «ya hecho».** Como PR #8 ya cerró la mayor parte, el implementador necesita un caso explícito de terminación sin cambios.
    - **Corrección:** «Si tras la Tarea 2 las tareas 1 y 3 no requieren cambio, se registra `verificar.sh … N 'bats tests/deploy.bats'` como evidencia y no se commitea nada».

CRITICA: OBJECIONES
