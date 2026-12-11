# Plan islas-secretos-unicos: ningún secreto propio se repite entre islas (huellas sha256, nunca valores)

Repo: `infra-contabo` (Hefesto, cuenta personal). Worktree: `/home/cesar/ai-worktrees/infra-contabo-islas-secretos-unicos`,
rama `feature/islas-secretos-unicos` desde `origin/feature/hefesto-desplegar` @ 2c24f92.
Fuente: spec `2026-12-01-pruebas-faltantes-design.md` §3.3 («islas-secretos-unicos»), §3.4 («nunca imprimen secretos»),
§5 y §7 fila 7 (depende de `islas-aislamiento-vivo`).

## Precondición (verificable; la deja lista el coordinador ANTES de sellar)

Este carril usa `islas-prueba-fallida` (OnFailure → log de alertas) y la sección de pruebas en vivo de
`roles/islas/tasks/main.yml` y `defaults/main.yml` que crea `islas-aislamiento-vivo`. El coordinador fusiona en local
`feature/islas-aislamiento-vivo` **ya aprobada** en esta rama y recién después sella (así `base.txt` la incluye y la
revisión solo ve lo de este carril). El constructor lo comprueba antes de la Tarea 1 y, si falla, **para** y lo reporta:

```bash
git merge-base --is-ancestor feature/islas-aislamiento-vivo HEAD && test -x roles/islas/files/islas-prueba-fallida \
  && grep -qx 'islas_aislamiento_activo: false' roles/islas/defaults/main.yml
```

## Diagnóstico

- Los secretos de cada isla salen de sops como `islas_secretos.<slug>.<VARIABLE>` (`roles/islas/defaults/main.yml:32-37`);
  los compartidos a propósito viven aparte en `islas_secretos_compartidos` y cada isla los nombra en `compartidos`
  (`defaults/main.yml:28-29,34`; `templates/app.env.j2:16-19,50-51`: el compartido **pisa** al propio en el `.env`).
- `validar.yml` exige forma y presencia (`roles/islas/tasks/validar.yml:288-341,600-650`) pero **nada impide que dos islas
  tengan el mismo `DB_PASSWORD`, `REDIS_PASSWORD` o `APP_KEY`**. Ejemplo vivo en los propios fixtures:
  `tests/islas.bats:19-22` da a portal y a registro el mismo `DB_PASSWORD` (`db$RELLENO`) y pasa la validación.
- Lo desplegado en el servidor: `.env` preparado `/var/lib/islas-preparado/<slug>/app.env` (root:isla 0640,
  `tasks/isla.yml:218-228`) que se copia a `/srv/islas/<slug>/config/app.env` (0600 de la isla, `isla.yml:304-330`, el que
  usa el compose); y los secretos como archivo `/var/lib/islas-secretos/<slug>/<consumidor>/<archivo>` (0400 del uid del
  contenedor en el host, `tasks/secretos-archivo.yml:28-29`, `defaults/main.yml:171-203`), sin salto final de línea.
- Nadie compara nada en vivo; un `.env` editado a mano en el home de una isla no lo ve nadie.

Decisiones (conservadoras, marcadas):

1. **Dos barreras.** (a) Al aplicar el rol (`make apply`), una tarea nueva compara las huellas `hash('sha256')` de los
   valores propios entre islas con `no_log` y **falla** con nombres `isla:VARIABLE` (nunca valor ni huella). (b) En vivo,
   `islas-secretos-unicos` compara las huellas de lo **desplegado** (`config/app.env` del home y archivos de secretos).
2. **La comparación en vivo NO corre como usuario de isla**: leer los secretos de todas las islas es justo lo que el
   aislamiento le prohíbe a una isla (el carril `islas-aislamiento-vivo` prueba que no puede). Corre como root **con una sola
   capacidad** (`CAP_DAC_READ_SEARCH`, lectura), sin red, con el sistema de archivos de solo lectura, y no escribe nada: el
   aviso lo da `islas-prueba-fallida` por `OnFailure`. Desviación consciente del «como usuario de isla»; pregunta a César.
3. Variables vigiladas: `[DB_PASSWORD, DB_ROOT_PASSWORD, REDIS_PASSWORD, APP_KEY]` (la spec nombra tres; se suma
   `DB_ROOT_PASSWORD`, que también es por isla). Repetir un valor **dentro** de la misma isla queda fuera (la spec habla
   de «entre islas»).
4. El valor solo vive en una variable de bash y llega a `sha256sum` por **stdin** (`printf` es builtin): nunca por argv,
   nunca a stdout/stderr ni al log. La salida solo trae nombres.
5. Timer apagado por omisión (`islas_secretos_unicos_activo: false`). La barrera de apply sí queda activa: **riesgo** de
   que el próximo `make apply` en Contabo falle si hoy hay repetidos (no se puede saber sin descifrar sops; ver Fuera de
   alcance).

## Patrones de diseño (Refactoring Guru)

¿El cambio amerita un patrón? **No**. Es una comparación de huellas en un script de shell y tres tareas de Ansible siguiendo las
convenciones del rol; un patrón de objetos no tiene dónde aplicarse y haría más difícil auditar el manejo del secreto.

## Archivos del carril

Nuevos: `roles/islas/tasks/secretos-unicos.yml`, `roles/islas/files/islas-secretos-unicos`,
`roles/islas/templates/secretos-unicos.conf.j2`, `roles/islas/templates/islas-secretos-unicos.service.j2`,
`roles/islas/templates/islas-secretos-unicos.timer.j2`, `tests/stubs/secretos-sha256sum`, `tests/islas-secretos-unicos.bats`.
Modificados: `roles/islas/defaults/main.yml`, `roles/islas/tasks/main.yml`, `Makefile` (`SCRIPTS_SH`).

## Tarea 1: barrera al aplicar (`tasks/secretos-unicos.yml`)

### Tests de aceptación (crear `tests/islas-secretos-unicos.bats`; las Tareas 2 y 3 le agregan tests al final)

```bash
#!/usr/bin/env bats
bats_require_minimum_version 1.5.0
load ayudante

# Carril islas-secretos-unicos (spec 2026-12-01-pruebas-faltantes §3.3): ningún secreto PROPIO se repite entre islas.
# Se comparan huellas sha256; ningún valor (ni su huella) sale por salida, log ni argv. Valores de relleno armados en
# tiempo de ejecución (sin entropía): ningún literal con forma de credencial en el repo.

R="$RAIZ/roles/islas"
S="$RAIZ/tests/stubs"
relleno() { printf "$1%.0s" $(seq 40); }
VA=$(relleno a) VB=$(relleno b) VC=$(relleno c) VD=$(relleno d) VE=$(relleno e) VF=$(relleno f)
PORTAL='{"slug": "portal", "entrada": "borde", "uid": 2101, "puerto": 18001, "subred": "10.210.1.0/24", "dominio": "portal.test"}'
CONTROL='{"slug": "control", "entrada": "borde", "uid": 2102, "puerto": 18002, "subred": "10.210.2.0/24", "dominio": "hooks.test"}'
CONTROL_COMP='{"slug": "control", "entrada": "borde", "uid": 2102, "puerto": 18002, "subred": "10.210.2.0/24", "dominio": "hooks.test",
  "compartidos": {"REDIS_PASSWORD": "redis_comun"}}'

unicos() { # unicos <json islas_lista> <json islas_secretos> [-e…]: corre tasks/secretos-unicos.yml en local
  local lista=$1 secretos=$2
  shift 2
  ansible-playbook "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/secretos-unicos.yml" -e "@$R/defaults/main.yml" \
    -e "{\"islas_lista\": $lista}" -e "{\"islas_secretos\": $secretos}" "$@" </dev/null 2>&1
}
huella() { printf '%s' "$1" | sha256sum | cut -d' ' -f1; }

@test "apply: valores propios distintos entre islas pasan" {
  run unicos "[$PORTAL, $CONTROL]" "{\"portal\": {\"DB_PASSWORD\": \"$VA\", \"APP_KEY\": \"$VB\"},
    \"control\": {\"DB_PASSWORD\": \"$VC\", \"REDIS_PASSWORD\": \"$VD\"}}"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "apply: romper (control repite el DB_PASSWORD de portal como REDIS_PASSWORD) falla con nombres; restaurar pasa" {
  run unicos "[$PORTAL, $CONTROL]" "{\"portal\": {\"DB_PASSWORD\": \"$VA\", \"APP_KEY\": \"$VB\"},
    \"control\": {\"DB_PASSWORD\": \"$VC\", \"REDIS_PASSWORD\": \"$VA\"}}"
  [ "$status" -ne 0 ]
  [[ "$output" == *"ISLAS_SECRETO_REPETIDO: control:REDIS_PASSWORD=portal:DB_PASSWORD"* ]]
  run ! grep -qF "$VA" <<<"$output"
  run ! grep -qF "$(huella "$VA")" <<<"$output"
  run unicos "[$PORTAL, $CONTROL]" "{\"portal\": {\"DB_PASSWORD\": \"$VA\", \"APP_KEY\": \"$VB\"},
    \"control\": {\"DB_PASSWORD\": \"$VC\", \"REDIS_PASSWORD\": \"$VD\"}}"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "apply: DB_ROOT_PASSWORD y APP_KEY repetidos también fallan; varias parejas salen todas" {
  run unicos "[$PORTAL, $CONTROL]" "{\"portal\": {\"DB_ROOT_PASSWORD\": \"$VE\", \"APP_KEY\": \"$VB\"},
    \"control\": {\"DB_ROOT_PASSWORD\": \"$VE\", \"APP_KEY\": \"$VB\"}}"
  [ "$status" -ne 0 ]
  [[ "$output" == *"control:APP_KEY=portal:APP_KEY, control:DB_ROOT_PASSWORD=portal:DB_ROOT_PASSWORD"* ]]
}

@test "apply: compartidos excluidos, misma isla y variables no vigiladas no cuentan" {
  # control nombra REDIS_PASSWORD como compartido: su valor propio (aunque sea igual al de portal) no va al .env.
  run unicos "[$PORTAL, $CONTROL_COMP]" "{\"portal\": {\"REDIS_PASSWORD\": \"$VA\"},
    \"control\": {\"REDIS_PASSWORD\": \"$VA\", \"DB_PASSWORD\": \"$VC\"}}" \
    -e "{\"islas_secretos_compartidos\": {\"redis_comun\": \"$VA\"}}"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # Misma isla, dos variables con el mismo valor: fuera de la spec (entre islas).
  run unicos "[$PORTAL, $CONTROL]" "{\"portal\": {\"DB_PASSWORD\": \"$VA\", \"REDIS_PASSWORD\": \"$VA\"},
    \"control\": {\"DB_PASSWORD\": \"$VC\"}}"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # Una variable fuera de islas_secretos_unicos_variables (un token de túnel) no se vigila.
  run unicos "[$PORTAL, $CONTROL]" "{\"portal\": {\"OTRO_TOKEN\": \"$VF\"}, \"control\": {\"OTRO_TOKEN\": \"$VF\"}}"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "apply: las tareas que tocan valores van con no_log y el rol las incluye tras validar, solo con islas_activo" {
  run python3 -I - "$R/tasks/secretos-unicos.yml" "$R/tasks/main.yml" <<'PY'
import sys, yaml
t = yaml.safe_load(open(sys.argv[1]))
assert [x.get("no_log") for x in t[:2]] == [True, True], t
assert "ansible.builtin.fail" in t[2] and "no_log" not in t[2], t[2]
m = yaml.safe_load(open(sys.argv[2]))
nombres = [x["name"] for x in m]
i = nombres.index("Validar que ninguna isla repite un secreto propio de otra")
assert i == nombres.index("Validar la configuración de las islas") + 1, nombres
assert m[i]["ansible.builtin.include_tasks"] == "secretos-unicos.yml" and m[i]["when"] == "islas_activo | bool", m[i]
print("ok")
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qx 'islas_secretos_unicos_variables: \[DB_PASSWORD, DB_ROOT_PASSWORD, REDIS_PASSWORD, APP_KEY\]' "$R/defaults/main.yml"
}
```

### Qué escribir

- `roles/islas/defaults/main.yml`, junto a `islas_secretos_requeridos` (línea 37):
  ```yaml
  # Secretos únicos entre islas (spec 2026-12-01-pruebas-faltantes §3.3): ningún valor PROPIO de estas variables se
  # repite entre dos islas (tasks/secretos-unicos.yml al aplicar; islas-secretos-unicos en vivo). Solo huellas sha256.
  islas_secretos_unicos_variables: [DB_PASSWORD, DB_ROOT_PASSWORD, REDIS_PASSWORD, APP_KEY]
  ```
- `roles/islas/tasks/secretos-unicos.yml` (exactamente tres tareas, en este orden):
  ```yaml
  # Secretos únicos entre islas (spec 2026-12-01-pruebas-faltantes §3.3, carril islas-secretos-unicos): ningún valor
  # PROPIO de islas_secretos_unicos_variables se repite entre dos islas. Se compara la huella sha256, nunca el valor, y
  # lo único que sale en el mensaje son nombres isla:VARIABLE. Los compartidos (islas_secretos_compartidos y el campo
  # compartidos de cada isla) se excluyen: son una sola fuente que varias islas nombran a propósito.
  - name: Huellas de los secretos propios de cada isla (sha256, sin valores)
    ansible.builtin.set_fact:
      islas_huellas: >-
        {%- set r = [] -%}
        {%- for i in islas_lista | default([]) -%}
        {%-   set propios = (islas_secretos | default({})).get(i.slug, {}) -%}
        {%-   set compartidas = (i.compartidos | default({})).keys() | list -%}
        {%-   for v in islas_secretos_unicos_variables -%}
        {%-     if v in propios and v not in compartidas and (propios[v] | string | length) > 0 -%}
        {%-       set _ = r.append({'slug': i.slug, 'var': v, 'h': propios[v] | string | hash('sha256')}) -%}
        {%-     endif -%}
        {%-   endfor -%}
        {%- endfor -%}
        {{ r }}
    no_log: true

  - name: Parejas de islas con el mismo secreto (solo nombres)
    ansible.builtin.set_fact:
      islas_repetidos: >-
        {%- set r = [] -%}
        {%- for a in islas_huellas -%}
        {%-   for b in islas_huellas -%}
        {%-     if a.h == b.h and a.slug < b.slug -%}
        {%-       set _ = r.append(a.slug ~ ':' ~ a.var ~ '=' ~ b.slug ~ ':' ~ b.var) -%}
        {%-     endif -%}
        {%-   endfor -%}
        {%- endfor -%}
        {{ r | sort }}
    no_log: true

  - name: Exigir secretos propios únicos entre islas
    ansible.builtin.fail:
      msg: >-
        ISLAS_SECRETO_REPETIDO: {{ islas_repetidos | join(', ') }}. Dos islas no pueden compartir un secreto propio: si es
        a propósito va en islas_secretos_compartidos y cada isla lo nombra en compartidos; si no, generar uno nuevo para
        una de las dos en sops.
    when: islas_repetidos | length > 0
  ```
  (`a.slug < b.slug` ordena la pareja: «control» < «portal», de ahí `control:REDIS_PASSWORD=portal:DB_PASSWORD`.)
- `roles/islas/tasks/main.yml`, justo después de la primera tarea («Validar la configuración de las islas»):
  ```yaml
  - name: Validar que ninguna isla repite un secreto propio de otra
    ansible.builtin.include_tasks: secretos-unicos.yml
    when: islas_activo | bool
  ```

### Verificación

1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-secretos-unicos 1 --rojo 'PATH=/usr/bin:$PATH bats -f "apply" tests/islas-secretos-unicos.bats'` → falla.
2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-secretos-unicos 1 'PATH=/usr/bin:$PATH bats -f "apply" tests/islas-secretos-unicos.bats'` → salida 0.
3. No rompe la validación existente: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-secretos-unicos 1 'PATH=/usr/bin:$PATH bats tests/islas.bats tests/islas-secretos-archivo.bats tests/islas-entrada.bats'` → salida 0 (esas suites corren `validar.yml`, no `main.yml`; no hay que tocar sus fixtures).
4. Commit: `git commit --only -- roles/islas/defaults/main.yml roles/islas/tasks/main.yml roles/islas/tasks/secretos-unicos.yml tests/islas-secretos-unicos.bats`.

## Tarea 2: comparador en vivo `islas-secretos-unicos`

### Tests de aceptación (agregar al final de `tests/islas-secretos-unicos.bats`)

```bash
# --- en vivo: islas-secretos-unicos -----------------------------------------------------------------------------

COMPARADOR="$R/files/islas-secretos-unicos"

preparar_vivo() {
  export ISLAS_RAIZ="$BATS_TEST_TMPDIR/srv-islas" ISLAS_SECRETOS_DIR="$BATS_TEST_TMPDIR/islas-secretos"
  export STUB_ARGV_DIR="$BATS_TEST_TMPDIR/argv" SHA256_BIN="$S/secretos-sha256sum"
  mkdir -p "$STUB_ARGV_DIR" "$ISLAS_RAIZ/portal/config" "$ISLAS_RAIZ/control/config" "$ISLAS_SECRETOS_DIR/calify/db"
  printf "ISLA_SLUG='portal'\nDB_PASSWORD='%s'\nAPP_KEY='%s'\n" "$VA" "$VB" > "$ISLAS_RAIZ/portal/config/app.env"
  printf "ISLA_SLUG='control'\nDB_PASSWORD='%s'\nREDIS_PASSWORD='%s'\n" "$VC" "$VD" > "$ISLAS_RAIZ/control/config/app.env"
  printf '%s' "$VE" > "$ISLAS_SECRETOS_DIR/calify/db/password"
  cat > "$BATS_TEST_TMPDIR/su.conf" <<EOF
# isla VARIABLE env|archivo ruta
portal DB_PASSWORD env $ISLAS_RAIZ/portal/config/app.env
portal APP_KEY env $ISLAS_RAIZ/portal/config/app.env
control DB_PASSWORD env $ISLAS_RAIZ/control/config/app.env
control REDIS_PASSWORD env $ISLAS_RAIZ/control/config/app.env
calify DB_PASSWORD archivo $ISLAS_SECRETOS_DIR/calify/db/password
EOF
}
comparar() { run "$COMPARADOR" "$BATS_TEST_TMPDIR/su.conf"; }
env_de() { printf "ISLA_SLUG='%s'\n%s='%s'\n%s='%s'\n" "$1" "$2" "$3" "$4" "$5" > "$ISLAS_RAIZ/$1/config/app.env"; }

@test "vivo: lo desplegado sin repetidos da SECRETOS_UNICOS_OK y salida 0" {
  preparar_vivo
  comparar
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$output" = "SECRETOS_UNICOS_OK n=5" ]
}

@test "vivo: romper (control.REDIS_PASSWORD = portal.DB_PASSWORD) da REPETIDO con nombres y 1; restaurar, OK" {
  preparar_vivo
  env_de control DB_PASSWORD "$VC" REDIS_PASSWORD "$VA"
  comparar
  [ "$status" -eq 1 ]
  [ "$output" = "REPETIDO portal:DB_PASSWORD=control:REDIS_PASSWORD
SECRETOS_REPETIDOS n=1" ]
  env_de control DB_PASSWORD "$VC" REDIS_PASSWORD "$VD"
  comparar
  [ "$status" -eq 0 ]
}

@test "vivo: romper entre fuentes (archivo de calify con salto final = APP_KEY de portal) se detecta; restaurar, OK" {
  preparar_vivo
  printf '%s\n' "$VB" > "$ISLAS_SECRETOS_DIR/calify/db/password"
  comparar
  [ "$status" -eq 1 ]
  grep -qx 'REPETIDO portal:APP_KEY=calify:DB_PASSWORD' <<<"$output"
  printf '%s' "$VE" > "$ISLAS_SECRETOS_DIR/calify/db/password"
  comparar
  [ "$status" -eq 0 ]
}

@test "vivo: ningún valor ni huella en la salida; sha256sum recibe argv VACÍO (el secreto solo por stdin)" {
  preparar_vivo
  env_de control DB_PASSWORD "$VC" REDIS_PASSWORD "$VA"
  run --separate-stderr "$COMPARADOR" "$BATS_TEST_TMPDIR/su.conf"
  [ "$status" -eq 1 ]
  local v
  for v in "$VA" "$VB" "$VC" "$VE" "$(huella "$VA")" "$(huella "$VB")"; do
    run ! grep -qF "$v" <<<"$output$stderr"
  done
  [ "$(ls -A "$STUB_ARGV_DIR" | wc -l)" -eq 5 ]
  local f
  for f in "$STUB_ARGV_DIR"/*; do
    [ ! -s "$f" ] || { echo "sha256sum recibió argumentos: $(tr '\0' ' ' < "$f")"; false; }
  done
}

@test "vivo: un valor con \$() o comillas dobles no se ejecuta ni se expande" {
  preparar_vivo
  marca="$BATS_TEST_TMPDIR/ejecutado"
  env_de portal DB_PASSWORD "\$(touch $marca)\"x" APP_KEY "$VB"
  comparar
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ ! -e "$marca" ]
}

@test "vivo: fuente ilegible, enlace, carpeta enlazada o variable ausente: INCONCLUSO (2), nunca OK" {
  preparar_vivo
  # Variable ausente del .env.
  env_de portal DB_PASSWORD "$VA" OTRA "$VB"
  comparar
  [ "$status" -eq 2 ]
  grep -qx 'ILEGIBLE isla=portal variable=APP_KEY' <<<"$output"
  [ "${lines[-1]}" = "SECRETOS_INCONCLUSO n=1" ]
  # El .env es un enlace (la isla es dueña de su home y podría apuntarlo a otro lado).
  preparar_vivo
  mv "$ISLAS_RAIZ/portal/config/app.env" "$BATS_TEST_TMPDIR/real.env"
  ln -s "$BATS_TEST_TMPDIR/real.env" "$ISLAS_RAIZ/portal/config/app.env"
  comparar
  [ "$status" -eq 2 ]
  # La carpeta config es un enlace al config de OTRA isla: se rechaza por ruta real, no se hashea lo ajeno.
  preparar_vivo
  rm -rf "$ISLAS_RAIZ/portal/config"
  ln -s "$ISLAS_RAIZ/control/config" "$ISLAS_RAIZ/portal/config"
  comparar
  [ "$status" -eq 2 ]
  run ! grep -q '^REPETIDO' <<<"$output"
}

@test "vivo: conf inválida sale 3 sin leer nada (ruta de otra isla, .., fuente rara, nombres malos, campo extra)" {
  preparar_vivo
  local mala
  for mala in "portal DB_PASSWORD env $ISLAS_RAIZ/control/config/app.env" \
    "portal DB_PASSWORD env $ISLAS_RAIZ/portal/config/../config/app.env" \
    "portal DB_PASSWORD env $ISLAS_RAIZ/portal/otro.env" \
    "portal DB_PASSWORD texto $ISLAS_RAIZ/portal/config/app.env" \
    "portal db_password env $ISLAS_RAIZ/portal/config/app.env" \
    "Portal DB_PASSWORD env $ISLAS_RAIZ/Portal/config/app.env" \
    "calify DB_PASSWORD archivo $ISLAS_SECRETOS_DIR/portal/db/password" \
    "calify DB_PASSWORD archivo $ISLAS_SECRETOS_DIR/calify/password" \
    "portal DB_PASSWORD env $ISLAS_RAIZ/portal/config/app.env extra"; do
    rm -f "$STUB_ARGV_DIR"/*
    printf '%s\n' "$mala" > "$BATS_TEST_TMPDIR/malo.conf"
    run "$COMPARADOR" "$BATS_TEST_TMPDIR/malo.conf"
    [ "$status" -eq 3 ] || { echo "no rechazó: $mala"; false; }
    [ "$output" = "SECRETOS_CONF_INVALIDA linea=1" ]
    [ -z "$(ls -A "$STUB_ARGV_DIR")" ]
  done
  run "$COMPARADOR" --validar "$BATS_TEST_TMPDIR/su.conf"
  [ "$status" -eq 0 ]
  [ "$output" = "SECRETOS_CONF_OK n=5" ]
}
```

### Stub (crear `tests/stubs/secretos-sha256sum`, 0755)

```bash
#!/usr/bin/env bash
# Stub de sha256sum para islas-secretos-unicos: guarda su argv en STUB_ARGV_DIR/<n> (NUL entre argumentos, nunca "$*") y
# hashea stdin con el sha256sum real. El test exige argv VACÍO: el secreto solo puede llegar por stdin.
set -u
d=${STUB_ARGV_DIR:?}
n=$(($(find "$d" -maxdepth 1 -type f | wc -l) + 1))
# Sin argumentos el archivo queda VACÍO (printf con cero argumentos escribiría igual un NUL).
if (($#)); then printf '%s\0' "$@" > "$d/$n"; else : > "$d/$n"; fi
exec sha256sum "$@"
```

### Implementación de referencia (`roles/islas/files/islas-secretos-unicos`, 0755)

```bash
#!/usr/bin/env bash
# islas-secretos-unicos [--validar] [conf]: compara EN VIVO las huellas sha256 de los secretos PROPIOS desplegados de cada
# isla (spec 2026-12-01-pruebas-faltantes §3.3, carril islas-secretos-unicos). Conf (la escribe el rol, sin valores):
#   <isla> <VARIABLE> env <ISLAS_RAIZ>/<isla>/config/app.env           (el .env que usa el compose de la isla)
#   <isla> <VARIABLE> archivo <ISLAS_SECRETOS_DIR>/<isla>/<consumidor>/<archivo>
# El valor vive solo en una variable y llega a sha256sum por stdin (printf es builtin: nunca por argv). La salida solo
# trae nombres. Sale 0 SECRETOS_UNICOS_OK n=<N> | 1 REPETIDO <a:VAR>=<b:VAR>… SECRETOS_REPETIDOS n=<N> |
# 2 ILEGIBLE … SECRETOS_INCONCLUSO n=<N> | 3 SECRETOS_CONF_INVALIDA linea=<n> (no se lee nada).
# Corre como root con CAP_DAC_READ_SEARCH sola (unidad islas-secretos-unicos): ninguna isla puede leer lo de otra.
set -uo pipefail
export LC_ALL=C
SHA="${SHA256_BIN:-sha256sum}"
RAIZ="${ISLAS_RAIZ:-/srv/islas}"
SECRETOS="${ISLAS_SECRETOS_DIR:-/var/lib/islas-secretos}"
re_isla='^[a-z][a-z0-9]{2,19}$'
re_var='^[A-Z][A-Z0-9_]{0,63}$'
re_resto='^[a-z0-9][a-z0-9_-]{0,62}/[A-Za-z0-9_][A-Za-z0-9_.-]{0,127}$'

invalida() { echo "SECRETOS_CONF_INVALIDA linea=$1"; exit 3; }

solo_validar=0
if [[ ${1:-} == --validar ]]; then solo_validar=1; shift; fi
conf=${1:-/etc/islas/secretos-unicos.conf}
[[ -f $conf && -r $conf ]] || invalida 0

entradas=()
n=0
while IFS= read -r linea || [[ -n $linea ]]; do
  n=$((n + 1))
  [[ -z ${linea//[[:space:]]/} || $linea == \#* ]] && continue
  read -r isla var fuente ruta extra <<<"$linea"
  [[ $isla =~ $re_isla && $var =~ $re_var && -z ${extra:-} && $ruta != *..* ]] || invalida "$n"
  case $fuente in
    env) [[ $ruta == "$RAIZ/$isla/config/app.env" ]] || invalida "$n" ;;
    archivo) [[ $ruta == "$SECRETOS/$isla/"* && ${ruta#"$SECRETOS/$isla/"} =~ $re_resto ]] || invalida "$n" ;;
    *) invalida "$n" ;;
  esac
  entradas+=("$isla $var $fuente $ruta")
done <"$conf"

if ((solo_validar)); then
  echo "SECRETOS_CONF_OK n=${#entradas[@]}"
  exit 0
fi

# huella <fuente> <ruta> <variable>: la huella del valor, o salida 1 si no se puede leer con seguridad. La ruta real
# tiene que ser la declarada (sin enlaces en ningún tramo: la isla es dueña de su home).
huella() {
  local fuente=$1 ruta=$2 var=$3 valor="" linea encontrado=0
  [[ -f $ruta && ! -L $ruta && $(readlink -f -- "$ruta") == "$ruta" ]] || return 1
  if [[ $fuente == env ]]; then
    while IFS= read -r linea || [[ -n $linea ]]; do
      if [[ $linea == "$var='"*"'" ]]; then
        valor=${linea#"$var='"}
        valor=${valor%\'}
        encontrado=1
        break
      fi
    done < <(head -c 65536 -- "$ruta")
  else
    IFS= read -r -d '' valor < <(head -c 65536 -- "$ruta")
    valor=${valor%$'\n'}
    encontrado=1
  fi
  ((encontrado)) && [[ -n $valor ]] || return 1
  printf '%s' "$valor" | "$SHA" | cut -d' ' -f1
}

declare -A duenio=()
repetidos=()
ilegibles=0
for e in "${entradas[@]}"; do
  read -r isla var fuente ruta <<<"$e"
  if ! h=$(huella "$fuente" "$ruta" "$var") || [[ -z $h ]]; then
    echo "ILEGIBLE isla=$isla variable=$var"
    ilegibles=$((ilegibles + 1))
    continue
  fi
  if [[ -z ${duenio[$h]:-} ]]; then
    duenio[$h]="$isla:$var"
  elif [[ ${duenio[$h]%%:*} != "$isla" ]]; then
    repetidos+=("${duenio[$h]}=$isla:$var")
  fi
done
unset h

if ((${#repetidos[@]} > 0)); then
  printf 'REPETIDO %s\n' "${repetidos[@]}"
  echo "SECRETOS_REPETIDOS n=${#repetidos[@]}"
  exit 1
fi
if ((ilegibles > 0)); then
  echo "SECRETOS_INCONCLUSO n=$ilegibles"
  exit 2
fi
echo "SECRETOS_UNICOS_OK n=${#entradas[@]}"
exit 0
```

Nota para el test de la carpeta enlazada: `readlink -f` de `<raíz>/portal/config/app.env` da `<raíz>/control/config/app.env`
≠ la declarada → ILEGIBLE. `ISLAS_RAIZ` de los tests no puede tener enlaces en su camino (`$BATS_TEST_TMPDIR` no los tiene;
si en este equipo `/tmp` fuera un enlace, el constructor lo anota y exporta `ISLAS_RAIZ` con `readlink -f`).

### Verificación

1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-secretos-unicos 2 --rojo 'PATH=/usr/bin:$PATH bats -f "vivo" tests/islas-secretos-unicos.bats'` → falla.
2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-secretos-unicos 2 'PATH=/usr/bin:$PATH bats tests/islas-secretos-unicos.bats'` → salida 0.
3. Demostración de que la prueba detecta: con el comparador «arreglado» para no reportar repetidos, la suite falla:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-secretos-unicos 2 --rojo 'cp roles/islas/files/islas-secretos-unicos /tmp/su.bak && sed -i "s/^if ((\${#repetidos\[@\]} > 0)); then$/if false; then/" roles/islas/files/islas-secretos-unicos; PATH=/usr/bin:$PATH bats -f "vivo: romper" tests/islas-secretos-unicos.bats; rc=$?; cp /tmp/su.bak roles/islas/files/islas-secretos-unicos; exit $rc'`
   → falla, y `git diff --quiet roles/islas/files/islas-secretos-unicos` queda limpio.
4. Commit: `git commit --only -- roles/islas/files/islas-secretos-unicos tests/stubs/secretos-sha256sum tests/islas-secretos-unicos.bats`.

## Tarea 3: conf, unidad endurecida, timer apagado, rol y shellcheck

### Tests de aceptación (agregar al final de `tests/islas-secretos-unicos.bats`)

```bash
# --- rol: conf, unidades e interruptor --------------------------------------------------------------------------

CALIFY='{"slug": "calify", "entrada": "tunel", "uid": 2110, "puerto": 18010, "subred": "10.210.10.0/24", "dominio": "api.test",
  "secretos_archivos": {"db": {"uid": 999, "gid": 999, "archivos": {"password": "DB_PASSWORD"}}}}'

@test "conf: solo propios vigilados; compartidos fuera; los archivados apuntan a su archivo; sin valores" {
  renderizar "$R/templates/secretos-unicos.conf.j2" "$BATS_TEST_TMPDIR/c" -e "@$R/defaults/main.yml" \
    -e "{\"islas_lista\": [$PORTAL, $CONTROL_COMP, $CALIFY]}" \
    -e "{\"islas_secretos\": {\"portal\": {\"DB_PASSWORD\": \"$VA\", \"APP_KEY\": \"$VB\", \"OTRO_TOKEN\": \"$VF\"},
      \"control\": {\"DB_PASSWORD\": \"$VC\", \"REDIS_PASSWORD\": \"$VD\"}, \"calify\": {\"DB_PASSWORD\": \"$VE\"}}}"
  run grep -v '^#' "$BATS_TEST_TMPDIR/c"
  [ "$output" = "portal DB_PASSWORD env /srv/islas/portal/config/app.env
portal APP_KEY env /srv/islas/portal/config/app.env
control DB_PASSWORD env /srv/islas/control/config/app.env
calify DB_PASSWORD archivo /var/lib/islas-secretos/calify/db/password" ]
  local v
  for v in "$VA" "$VB" "$VC" "$VD" "$VE" "$VF"; do run ! grep -qF "$v" "$BATS_TEST_TMPDIR/c"; done
  ISLAS_RAIZ=/srv/islas ISLAS_SECRETOS_DIR=/var/lib/islas-secretos run "$R/files/islas-secretos-unicos" --validar "$BATS_TEST_TMPDIR/c"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "unidad: root con una sola capacidad de lectura, sin red, solo lectura, aviso por OnFailure; timer apagado" {
  renderizar "$R/templates/islas-secretos-unicos.service.j2" "$BATS_TEST_TMPDIR/s" -e "@$R/defaults/main.yml"
  s=$(cat "$BATS_TEST_TMPDIR/s")
  local l
  for l in 'Type=oneshot' 'ExecStart=/usr/local/sbin/islas-secretos-unicos /etc/islas/secretos-unicos.conf' \
    'OnFailure=islas-prueba-fallida@%n.service' 'CapabilityBoundingSet=CAP_DAC_READ_SEARCH' 'NoNewPrivileges=yes' \
    'PrivateNetwork=yes' 'ProtectSystem=strict' 'PrivateTmp=yes' 'RestrictAddressFamilies=AF_UNIX' \
    'ProtectKernelTunables=yes' 'ProtectControlGroups=yes' 'MemoryDenyWriteExecute=yes'; do
    grep -qxF "$l" <<<"$s" || { echo "falta: $l"; false; }
  done
  run ! grep -qE '^(ReadWritePaths|AmbientCapabilities|User)=' <<<"$s"
  renderizar "$R/templates/islas-secretos-unicos.timer.j2" "$BATS_TEST_TMPDIR/t" -e "@$R/defaults/main.yml"
  grep -qx 'OnCalendar=\*-\*-\* 03:50:00' "$BATS_TEST_TMPDIR/t"
  grep -qx 'islas_secretos_unicos_activo: false' "$R/defaults/main.yml"
  run python3 -I - "$R/tasks/main.yml" <<'PY'
import sys, yaml
tareas = yaml.safe_load(open(sys.argv[1]))
bloque = next(t for t in tareas if t.get("name") == "Instalar las islas")["block"]
por_nombre = {t["name"]: t for t in bloque}
c = por_nombre["Huellas a vigilar en vivo (secretos únicos)"]["ansible.builtin.template"]
assert c["dest"] == "/etc/islas/secretos-unicos.conf" and c["owner"] == "root" and c["mode"] == "0600", c
assert c["validate"] == "/usr/local/sbin/islas-secretos-unicos --validar %s", c
u = por_nombre["Unidades de secretos únicos"]
assert set(u["loop"]) == {"islas-secretos-unicos.service", "islas-secretos-unicos.timer"}, u
t = por_nombre["Timer de secretos únicos (solo con islas_secretos_unicos_activo)"]["ansible.builtin.systemd_service"]
assert t["name"] == "islas-secretos-unicos.timer", t
assert "islas_secretos_unicos_activo" in str(t["enabled"]) and "islas_secretos_unicos_activo" in str(t["state"]), t
p = por_nombre["Instalar el comparador de secretos únicos"]["ansible.builtin.copy"]
assert p["dest"] == "/usr/local/sbin/islas-secretos-unicos" and p["mode"] == "0755", p
print("ok")
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "shellcheck: el comparador y su stub están en SCRIPTS_SH y pasan" {
  grep -q 'roles/islas/files/islas-secretos-unicos' "$RAIZ/Makefile"
  shellcheck -x "$R/files/islas-secretos-unicos" "$S/secretos-sha256sum"
}
```

### Qué escribir

- `roles/islas/defaults/main.yml`, junto a `islas_aislamiento_calendario`:
  ```yaml
  # En vivo (root con CAP_DAC_READ_SEARCH sola, sin red): huellas de lo desplegado en cada isla. Apagado por omisión.
  islas_secretos_unicos_activo: false
  islas_secretos_unicos_calendario: "*-*-* 03:50:00"
  ```
- `roles/islas/templates/secretos-unicos.conf.j2`:
  ```jinja
  # Gestionado por Ansible (infra-contabo, rol islas). Lo lee islas-secretos-unicos: isla VARIABLE env|archivo ruta.
  # Solo nombres y rutas, nunca valores. Propios de islas_secretos_unicos_variables; los compartidos se excluyen.
  {% for i in islas_lista %}
  {%   set propios = (islas_secretos | default({})).get(i.slug, {}) %}
  {%   set compartidas = (i.compartidos | default({})).keys() | list %}
  {%   set archivados = islas_secretos_archivos_todos | selectattr('slug', 'equalto', i.slug) | list %}
  {%   for v in islas_secretos_unicos_variables %}
  {%     if v in propios and v not in compartidas %}
  {%       set a = archivados | selectattr('variable', 'equalto', v) | list %}
  {%       if a | length > 0 %}
  {{ i.slug }} {{ v }} archivo {{ islas_secretos_dir }}/{{ i.slug }}/{{ a[0].consumidor }}/{{ a[0].archivo }}
  {%       else %}
  {{ i.slug }} {{ v }} env {{ islas_raiz }}/{{ i.slug }}/config/app.env
  {%       endif %}
  {%     endif %}
  {%   endfor %}
  {% endfor %}
  ```
- `roles/islas/templates/islas-secretos-unicos.service.j2`:
  ```ini
  # Gestionado por Ansible (infra-contabo, rol islas).
  [Unit]
  Description=Secretos propios únicos entre islas (huellas sha256, nunca valores)
  OnFailure=islas-prueba-fallida@%n.service

  [Service]
  Type=oneshot
  ExecStart=/usr/local/sbin/islas-secretos-unicos /etc/islas/secretos-unicos.conf
  # Root solo para LEER los secretos de todas las islas (lo que ninguna isla puede: eso es el aislamiento). Una sola
  # capacidad, sin red, sin escribir nada: el aviso lo da islas-prueba-fallida.
  CapabilityBoundingSet=CAP_DAC_READ_SEARCH
  NoNewPrivileges=yes
  PrivateNetwork=yes
  ProtectSystem=strict
  PrivateTmp=yes
  RestrictAddressFamilies=AF_UNIX
  ProtectKernelTunables=yes
  ProtectControlGroups=yes
  MemoryDenyWriteExecute=yes
  ```
- `roles/islas/templates/islas-secretos-unicos.timer.j2`: como `islas-aislamiento@.timer.j2` con
  `Description=Secretos propios únicos entre islas` y `OnCalendar={{ islas_secretos_unicos_calendario }}`.
- `roles/islas/tasks/main.yml`, en el bloque «Instalar las islas», después de las tareas de `islas-aislamiento-vivo`:
  «Instalar el comparador de secretos únicos» (`copy` → `/usr/local/sbin/islas-secretos-unicos`, root 0755); «Huellas a
  vigilar en vivo (secretos únicos)» (`template` → `/etc/islas/secretos-unicos.conf`, root:root **0600**,
  `validate: /usr/local/sbin/islas-secretos-unicos --validar %s`); «Unidades de secretos únicos» (`template` loop de
  service y timer → `/etc/systemd/system/`, `register`) + `daemon_reload` si cambiaron; «Timer de secretos únicos (solo
  con islas_secretos_unicos_activo)» (`systemd_service`, `name: islas-secretos-unicos.timer`, `enabled`/`state` según
  el interruptor, `ignore_errors: "{{ ansible_check_mode }}"`).
- `Makefile` `SCRIPTS_SH`: agregar `roles/islas/files/islas-secretos-unicos`.

### Verificación

1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-secretos-unicos 3 --rojo 'PATH=/usr/bin:$PATH bats -f "conf:|unidad:|shellcheck" tests/islas-secretos-unicos.bats'` → falla.
2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-secretos-unicos 3 'PATH=/usr/bin:$PATH bats tests/islas-secretos-unicos.bats tests/islas-aislamiento.bats'` → salida 0.
3. Commit: `git commit --only -- roles/islas/defaults/main.yml roles/islas/tasks/main.yml roles/islas/templates/secretos-unicos.conf.j2 roles/islas/templates/islas-secretos-unicos.service.j2 roles/islas/templates/islas-secretos-unicos.timer.j2 Makefile tests/islas-secretos-unicos.bats`.

## Final

1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-secretos-unicos final 'make shellcheck'` → salida 0.
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-secretos-unicos final 'uvx --from yamllint yamllint -s roles/islas'` → salida 0.
3. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-secretos-unicos final 'make secretos'` → `no leaks found`, salida 0.
4. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-secretos-unicos final 'PATH=/usr/bin:$PATH bats tests/islas-secretos-unicos.bats tests/islas-aislamiento.bats tests/islas.bats tests/islas-secretos-archivo.bats tests/islas-entrada.bats tests/estructura.bats'` → salida 0.
5. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-secretos-unicos final 'red-team-fuzzer .'` → salida 0.
6. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-secretos-unicos final 'universal-pattern-detector --with-semgrep .'` → salida 0.

Lo preexistente fuera de los archivos del carril no se corrige: se anota con archivo:línea.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-islas-secretos-unicos`. Antes: comprobar la **Precondición**
  (si falla, parar y reportar), `/home/cesar/Dev/scripts/sesion estado .`, `git status`, `git log --oneline -3`.
- TDD por tarea con `verificar.sh` (rojo, verde) y `git commit --only -- <rutas>`. Nunca `git add -A`, `reset`, `checkout`
  ajeno, push, merge ni PR. Commits en español, sin atribución a IA.
- **Prohibido** tocar `CARGA_MAX_TRABAJOS` / `CARGA_MAX_HOLGADO`. **No anidar** `~/bin/carga-segura`.
- No editar `verificacion.txt`, este plan ni `~/.claude/skills/**`.
- Nada contra producción (ni `make apply/check/verificar`, ssh, systemctl real). Sin docker en este carril.
- **Sin secretos**: no leer ningún `.env` real, no descifrar sops, no imprimir tokens; valores de relleno armados en
  tiempo de ejecución. No tocar `group_vars/`, `islas/*.yml`, `schemas/`, ni los archivos de
  `islas-aislamiento-vivo` salvo agregar al final de `main.yml`/`defaults` y `SCRIPTS_SH`.

## Fuera de alcance

- **Encender el timer en Contabo** (`islas_secretos_unicos_activo: true` + `make apply TAGS=islas`): coordinador o César
  tras el merge.
- **Antes del merge, César (o el coordinador con su clave) corre `make check TAGS=islas`** contra Contabo: si hoy hay
  secretos propios repetidos entre portal, control y calify, la barrera de apply los nombra y hay que regenerar uno en
  sops antes de mergear (este carril no puede verlo: no descifra sops).
- Telegram (el aviso va al log de alertas, como en `islas-aislamiento-vivo`).
- Repetidos dentro de una misma isla entre variables distintas.
- Rotar secretos repetidos que aparezcan.

PLAN_LISTO
