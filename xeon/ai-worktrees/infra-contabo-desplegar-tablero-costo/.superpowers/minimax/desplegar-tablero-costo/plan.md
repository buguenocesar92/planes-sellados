No pude ejecutar nada en esta sesión (no hay shell, ni aquí ni en los subagentes): los fragmentos de las tareas 7 a 9 están comprobados solo leyendo el código, y el plan le indica al constructor qué hacer si un rojo o un verde no sale como se espera.

# Plan `desplegar-tablero-costo` (ronda 3): tablero y costo por cliente (spec §4.6)

Repo infra-contabo, worktree `/home/cesar/ai-worktrees/infra-contabo-desplegar-tablero-costo`, rama `feature/desplegar-tablero-costo`, HEAD `d91a413`. Solo Hefesto. Todo local: ningún test toca Contabo, Cloudflare, R2 ni un dockerd real.

Las tareas 1 a 6 están construidas y commiteadas. Esta ronda corrige los cuatro puntos de `revision-2.md` con las tareas 7 a 10. El ítem 1 de esa revisión es **[REPETIDO]** (dos rondas fallidas): la tarea 7 lo da como edición literal, paso a paso.

## Diagnóstico

Leído en el worktree (HEAD `d91a413`):

1. **[REPETIDO] `smoke.compose` no se valida como lista** — `roles/islas/tasks/tablero-validar.yml:97-100`.
   - El assert solo recorre `compose`: `reject('string')`, `length` y `select('match', re_compose)`.
   - En Jinja una cadena se recorre por caracteres y un mapa por claves. Con `compose: "abc"` salen tres cadenas de un carácter que calzan con `re_compose` y el largo es 3, así que pasa. Con `compose: {a: 1}` pasa igual.
   - La plantilla copia el valor tal cual (`roles/islas/templates/tablero.json.j2:24-25`) y `islas-tablero` lo rechaza con salida 2 en cada pasada del timer (`roles/islas/files/islas-tablero:95`), aunque el `apply` terminó bien.
   - Por qué falló dos veces: los casos que se agregaron al test (`{}`, `""` y un nombre de 29 caracteres, `tests/islas-tablero-rol.bats:131-135`) caen por **largo**, no por tipo. El test quedó verde sin el chequeo de tipo.
   - El patrón correcto ya está en el mismo archivo para `extras` (`tablero-validar.yml:72-74`: `is sequence`, `is not string`, `is not mapping`).
2. **Queda un temporal en cada pasada fallida** — `roles/islas/files/islas-tablero:580`.
   - `MEDICION="$ESTADO/.medicion.$$"` solo se borra en la pasada buena (`:602`) y en dos fallos (`:594`, `:597`).
   - Los `fallo estado` de `escribir_estado` (`:457-460`) y los `fallo html` / `fallo publicar` de `publicar` (`:469-566`) salen sin borrarlo.
3. **La validación acepta un `smoke` que la medición no sabe correr** — `roles/islas/files/islas-tablero:94-98` contra `:288-290`.
   - `smoke_ok` da por buenos `servicio` y `compose` ausentes (`// "app"`, `// ["docker-compose.endurecido.yml"]`).
   - `medir_salud` lee `.servicio` y `.compose[]` sin valor por omisión: con `{"cmd": "php artisan smoke"}` corre `docker compose … exec -T null …` sin ningún `-f`.
   - La plantilla siempre rellena ambos campos (`tablero.json.j2:22-25`), así que exigirlos en el script no rompe nada del rol.
4. **Evidencia vieja en `.superpowers/minimax/desplegar-tablero-costo/verificacion.txt`.**
   - El bats `final` de 12 suites (línea 1037, `1..263`) y el verde completo de la tarea 4 (línea 1409, `1..213`) son anteriores a los commits `fbafe35`…`d91a413`.
   - `tests/islas-tablero-etapas.bats` no está en ningún registro `final`.

## Patrones de diseño (Refactoring Guru)

**No.** Son tres correcciones puntuales (una condición de un `assert`, un `trap` de limpieza y cuatro líneas de un filtro `jq`) más repetir verificaciones; no hay comportamiento intercambiable ni jerarquía que un patrón ordene.

## Cambios al plan

- **Ningún criterio de aceptación cambia.** Los contratos del plan sellado siguen vigentes: `estado.json` v1, las salidas de `islas-tablero medir`, las fuentes, las alertas y `scripts/hefesto-estado`.
- **Tareas 1 a 6:** se conservan como cumplidas. Su texto largo (tests completos, CSS, plantillas) ya está commiteado y no se repite aquí; la fuente de verdad son los archivos del worktree. Esta ronda solo toca las líneas que nombran las tareas 7 a 9.
- **Tareas 7 a 9 (nuevas):** agregan casos a tres tests existentes. No se quita ni se relaja ninguna aserción.
- **Tarea 10 (nueva):** repite las verificaciones sobre el HEAD final, con las mismas cadenas exactas ya registradas.

## Tarea 1: `islas-tablero medir`: métricas por isla en `estado.json` — CUMPLIDA

Archivos ya en el repo: `roles/islas/files/islas-tablero`, `tests/tablero-ayudante.bash`, `tests/stubs/tablero-{runuser,respaldo,tenant-disco,du,jq}`, `tests/islas-tablero-medir.bats`, `tests/islas-tablero-etapas.bats`. No rehacer. Su verde se repite en la tarea 10.

## Tarea 2: salud por smoke, alertas, costo estimado y estado global — CUMPLIDA

Archivos: `roles/islas/files/islas-tablero`, `tests/islas-tablero-salud.bats`. No rehacer. Su verde se repite en la tarea 10.

## Tarea 3: publicar `index.html` + `estado.json` (WCAG 2.2 AA) — CUMPLIDA

Archivos: `roles/islas/files/islas-tablero`, `roles/islas/files/tablero.css`, `tests/islas-tablero-html.bats`. No rehacer. Su verde se repite en la tarea 10.

## Tarea 4: rol `islas`: configuración, validación, timer, Caddy solo VPN y alerta — CUMPLIDA

Archivos: `roles/islas/tasks/{tablero,tablero-validar,main}.yml`, `roles/islas/templates/{tablero.json,tablero.caddy,islas-tablero.service,islas-tablero.timer}.j2`, `roles/islas/defaults/main.yml`, `group_vars/contabo/tablero.yml`, `roles/alertas_envio/defaults/main.yml`, `tests/alertas-envio.bats`, `Makefile`, `README.md`, `tests/islas-tablero-rol.bats`. Queda pendiente solo el punto de la tarea 7. Su verde completo se repite en la tarea 10.

## Tarea 5: `scripts/hefesto-estado` — CUMPLIDA

Archivos: `scripts/hefesto-estado`, `tests/hefesto-estado.bats`. No tocar.

## Tarea 6: lint, secretos y escáneres — CUMPLIDA

Se repite entera en la tarea 10, sobre el HEAD final.

## Tarea 7: [REPETIDO] `smoke.compose` tiene que ser una lista de verdad

**Archivos (modificar, solo estos dos):** `tests/islas-tablero-rol.bats`, `roles/islas/tasks/tablero-validar.yml`.

Haz los pasos en este orden. No cambies ninguna otra línea de ninguno de los dos archivos.

**Paso 1 — test primero.** En `tests/islas-tablero-rol.bats`, dentro del test `validar: un tipo inválido (cliente, costo, extras, compose, cmd, canal o plan) falla`, busca esta línea (hoy la 136):

```
    "{\"islas_lista\": [$(jq -c '.smoke.compose = ["ok.yml", 42]' <<<"$CALIFY")]}" \
```

Inserta **inmediatamente después** estas dos líneas (cuatro espacios de sangría, barra invertida al final):

```
    "{\"islas_lista\": [$(jq -c '.smoke.compose = "abc"' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke.compose = {"a": 1}' <<<"$CALIFY")]}" \
```

El test completo tiene que quedar así:

```bash
@test "validar: un tipo inválido (cliente, costo, extras, compose, cmd, canal o plan) falla" {
  local caso
  [ -f "$R/tasks/tablero-validar.yml" ]
  for caso in \
    "{\"islas_lista\": [$(jq -c '.cliente = 42' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.cliente = null' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.canal = 5' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.costo = "premium"' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.respaldo = "si"' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.costo.plan = 5' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.costo.extras = "dominio"' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.costo.extras = [42]' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.costo.extras = [{"mensual": 1500}]' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.costo.extras = [{"concepto": "dominio"}]' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.costo.extras = [{"concepto": "dominio", "mensual": "1500"}]' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.costo.extras = [{"concepto": "dominio", "mensual": 1.23456}]' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.costo.extras = {}' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.costo.extras = ""' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke = {}' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke.compose = {}' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke.compose = ""' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.costo.extras = [{"concepto": "x\ny", "mensual": 1}]' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke.cmd = 42' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke.compose = "docker-compose.endurecido.yml"' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke.compose = ["ok.yml", 42]' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke.compose = "abc"' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke.compose = {"a": 1}' <<<"$CALIFY")]}" \
    '{"islas_tablero_tarifas": {"planes": {"basico": "10000", "intermedio": 20000, "premium": 40000},
      "vps_mensual": 60000, "vps_cpus": 12, "vps_memoria_gib": 48, "r2_gb_mensual": 15}}'; do
    run validar -e "$caso"
    [ "$status" -ne 0 ] || { echo "pasó: $caso"; false; }
  done
}
```

**Paso 2 — registrar el rojo:**

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 7 --rojo 'bats tests/islas-tablero-rol.bats'
```

Esperado: un solo `not ok`, el del test «validar: un tipo inválido…», con una línea que empieza con `pasó: {"islas_lista": [` y contiene `"compose":"abc"`.

Si ese test **no** queda rojo, no sigas ni toques el YAML: anota la salida real en el mensaje del commit del test y pasa a la tarea 8.

**Paso 3 — la corrección.** En `roles/islas/tasks/tablero-validar.yml` busca este ítem (hoy líneas 97-100):

```yaml
      - >-
        (smoke is none) or (((compose | reject('string') | list | length) == 0)
            and ((compose | length) >= 1) and ((compose | length) <= 5)
            and ((compose | select('match', re_compose) | list | length) == (compose | length)))
```

Inserta **inmediatamente antes** de su `- >-` estas cinco líneas (seis espacios antes de `#` y de `-`, ocho antes de `(` y de `or`):

```yaml
      # compose tiene que ser una LISTA de verdad: una cadena y un mapa también se recorren en Jinja (por
      # caracteres o por claves), así que "abc" o {a: 1} pasarían las comprobaciones de abajo.
      - >-
        (smoke is none)
        or ((compose is sequence) and (compose is not string) and (compose is not mapping))
```

El tramo completo, desde el comentario `# smoke:` hasta `fail_msg`, tiene que quedar exactamente así:

```yaml
      # smoke: opcional; si está, un mapa con cmd, servicio y compose (una lista de 1 a 5) válidos (los de
      # despliegue son los de por omisión).
      - (smoke is none) or (smoke is mapping)
      - >-
        (smoke is none) or (((smoke.cmd | default('')) is string)
            and ((smoke.cmd | default('')) is match('^[A-Za-z0-9][A-Za-z0-9 _:./=-]{0,199}$')))
      - >-
        (smoke is none) or (((smoke.servicio | default('app')) is string)
            and ((smoke.servicio | default('app')) is match('^[a-z0-9][a-z0-9_-]{0,62}$')))
      # compose tiene que ser una LISTA de verdad: una cadena y un mapa también se recorren en Jinja (por
      # caracteres o por claves), así que "abc" o {a: 1} pasarían las comprobaciones de abajo.
      - >-
        (smoke is none)
        or ((compose is sequence) and (compose is not string) and (compose is not mapping))
      - >-
        (smoke is none) or (((compose | reject('string') | list | length) == 0)
            and ((compose | length) >= 1) and ((compose | length) <= 5)
            and ((compose | select('match', re_compose) | list | length) == (compose | length)))
    fail_msg: >-
```

No toques `vars:`, `fail_msg` ni ningún otro ítem.

**Paso 4 — comprobar que el fragmento entró** (comando suelto, no se registra):

```
grep -c 'compose is not mapping' roles/islas/tasks/tablero-validar.yml
```

Esperado: `1`. Si imprime `0`, la edición no se hizo: vuelve al paso 3.

**Paso 5 — registrar el verde:**

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 7 'bats tests/islas-tablero-rol.bats && yamllint -s roles/islas/tasks/tablero-validar.yml'
```

Esperado: `1..16`, ningún `not ok` (el de «Caddy real» puede salir `# skip` sin la imagen), yamllint sin salida, código 0.

**Paso 6 — commit:**

```
git commit --only -m "islas: el compose del smoke se valida como lista, no como algo que se pueda recorrer" -- tests/islas-tablero-rol.bats roles/islas/tasks/tablero-validar.yml
```

**Aceptación:**
- `validar` falla con `smoke.compose = "abc"` y con `smoke.compose = {"a": 1}`.
- La configuración correcta sigue pasando (test «validar: la configuración correcta pasa»).
- El diff de la tarea son exactamente 2 líneas nuevas en el test y 5 en el YAML.

## Tarea 8: ningún `.medicion.<pid>` después de una pasada fallida

**Archivos (modificar):** `tests/islas-tablero-etapas.bats`, `roles/islas/files/islas-tablero`.

**Paso 1 — test primero.** En `tests/islas-tablero-etapas.bats` agrega esta línea como **última línea del cuerpo** (justo antes de la `}` de cierre) de tres tests: «…etapa=estado y no se publica nada», «…etapa=html y el estado no se publica» y «…etapa=publicar»:

```
  [ -z "$(find "$TABLERO_ESTADO_DIR" -name '.medicion.*')" ]
```

Los tres tests tienen que quedar así (los otros dos del archivo no cambian):

```bash
@test "etapas: si no se puede escribir el estado sale 1 TABLERO_FALLO etapa=estado y no se publica nada" {
  jq_que_falla_en "generado_el: \$generado"
  run --separate-stderr "$T" medir
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  [ "$output" = "TABLERO_FALLO etapa=estado" ]
  [ ! -e "$TABLERO_ESTADO_DIR/estado.json" ]
  [ -z "$(find "$TABLERO_PUBLICAR_DIR" -type f)" ]
  [ -z "$(find "$TABLERO_ESTADO_DIR" -name '.medicion.*')" ]
}

@test "etapas: si no se puede construir el HTML sale 1 TABLERO_FALLO etapa=html y el estado no se publica" {
  jq_que_falla_en "def celda_estado"
  run --separate-stderr "$T" medir
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  [ "$output" = "TABLERO_FALLO etapa=html" ]
  # El estado.json local sí está (se escribió antes), pero en el directorio del borde no se publica nada:
  # no queda un estado nuevo junto a un HTML viejo.
  [ -s "$TABLERO_ESTADO_DIR/estado.json" ]
  [ -z "$(find "$TABLERO_PUBLICAR_DIR" -type f)" ]
  [ -z "$(find "$TABLERO_ESTADO_DIR" -name '.medicion.*')" ]
}

@test "etapas: si no se puede publicar en el directorio del borde sale 1 TABLERO_FALLO etapa=publicar" {
  printf 'x\n' > "$BATS_TEST_TMPDIR/archivo"
  export TABLERO_PUBLICAR_DIR="$BATS_TEST_TMPDIR/archivo/publicar"
  run --separate-stderr "$T" medir
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  [ "$output" = "TABLERO_FALLO etapa=publicar" ]
  [ -s "$TABLERO_ESTADO_DIR/estado.json" ]
  [ -z "$(find "$TABLERO_ESTADO_DIR" -name '.medicion.*')" ]
}
```

**Paso 2 — rojo:**

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 8 --rojo 'bats tests/islas-tablero-etapas.bats'
```

Esperado: `not ok 2`, `not ok 3` y `not ok 4`; `ok 1` y `ok 5`.

**Paso 3 — la corrección.** En `roles/islas/files/islas-tablero`, dentro de `main()`, reemplaza esta línea (hoy la 580):

```bash
  local n MEDICION="$ESTADO/.medicion.$$" cuotas="" linea=""
```

por estas cuatro:

```bash
  local n cuotas="" linea=""
  # Global a propósito: el trap corre al salir, cuando las variables locales de main ya no existen.
  MEDICION="$ESTADO/.medicion.$$"
  trap 'rm -f -- "$MEDICION"' EXIT
```

- El `trap` va con comillas **simples**, tal cual. Con comillas dobles shellcheck da SC2064.
- `MEDICION` **no** lleva `local`. Si lo lleva, el `trap` falla con «unbound variable» al terminar una pasada buena.
- No borres los `rm -f -- "$MEDICION"` que ya existen (`:594`, `:597`, `:602`) ni cambies `escribir_estado` ni `publicar`.

**Paso 4 — verde:**

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 8 'bats tests/islas-tablero-etapas.bats tests/islas-tablero-medir.bats tests/islas-tablero-html.bats && shellcheck roles/islas/files/islas-tablero'
```

Esperado: `1..27` (5 + 14 + 8), ningún `not ok`, shellcheck sin salida, código 0.

**Paso 5 — commit:**

```
git commit --only -m "islas: el tablero no deja su temporal de medición cuando una etapa falla" -- tests/islas-tablero-etapas.bats roles/islas/files/islas-tablero
```

**Aceptación:**
- Tras un `TABLERO_FALLO` de etapa `estado`, `html` o `publicar` no queda ningún `.medicion.*` en `TABLERO_ESTADO_DIR`.
- Una pasada buena sigue imprimiendo solo `TABLERO_OK islas=<n>` y nada por stderr.

## Tarea 9: `islas-tablero` exige `servicio` y `compose` en el `smoke`

**Archivos (modificar):** `tests/islas-tablero-medir.bats`, `roles/islas/files/islas-tablero`.

**Paso 1 — test primero.** En `tests/islas-tablero-medir.bats`, test `uso y configuración: …`, reemplaza esta línea (hoy la 155):

```
    '.islas[0].memoria_mib = "5G"'; do
```

por estas dos:

```
    '.islas[0].memoria_mib = "5G"' '.islas[0].smoke = {"cmd": "php artisan smoke"}' \
    '.islas[0].smoke.servicio = null'; do
```

El bucle completo tiene que quedar así:

```bash
  for f in '.islas[0].slug = "Calify"' '.islas[0].slug = "a;b"' '.islas[0].uid = "2110; id"' \
    '.islas[0].canal = "beta"' '.islas[0].plan = "oro"' '.islas[0].smoke.cmd = "php artisan smoke; id"' \
    '.islas[0].smoke.cmd = "$(id)"' '.islas[0].smoke.servicio = "app x"' '.islas[0].smoke.compose = ["../x.yml"]' \
    '.islas[0].extras = [{"concepto": "x", "mensual": -1}]' '.tarifas.vps_mensual = -5' '.version = 2' \
    '.islas[0].memoria_mib = "5G"' '.islas[0].smoke = {"cmd": "php artisan smoke"}' \
    '.islas[0].smoke.servicio = null'; do
    conf_tablero "$f"
    run "$T" medir
    [ "$status" -eq 2 ] || { echo "pasó: $f"; false; }
  done
```

**Paso 2 — rojo:**

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 9 --rojo 'bats tests/islas-tablero-medir.bats'
```

Esperado: un solo `not ok` (test 12, «uso y configuración…») con `pasó: .islas[0].smoke = {"cmd": "php artisan smoke"}`.

**Paso 3 — la corrección.** En `roles/islas/files/islas-tablero`, dentro de `def smoke_ok:`, reemplaza estas cinco líneas (hoy 94-98):

```
        and ((.servicio // "app") | servicio_ok)
        and ((.compose // ["docker-compose.endurecido.yml"]) | type == "array")
        and (((.compose // ["docker-compose.endurecido.yml"]) | length) >= 1)
        and (((.compose // ["docker-compose.endurecido.yml"]) | length) <= 5)
        and ((.compose // ["docker-compose.endurecido.yml"]) | all(compose_ok))
```

por estas cuatro:

```
        and (.servicio | servicio_ok)
        and (.compose | type == "array")
        and ((.compose | length) >= 1) and ((.compose | length) <= 5)
        and (.compose | all(compose_ok))
```

Las líneas `if . == null then true`, `else (type == "object")`, `and (.cmd | cmd_ok)` y `end;` no cambian. No toques `medir_salud` ni `tablero.json.j2`.

**Paso 4 — comprobar** (comando suelto, no se registra):

```
grep -c 'docker-compose.endurecido.yml' roles/islas/files/islas-tablero
```

Esperado: `0`.

**Paso 5 — verde:**

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 9 'bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats tests/islas-tablero-rol.bats && shellcheck roles/islas/files/islas-tablero'
```

Esperado: `1..40` (14 + 10 + 16), ningún `not ok`, shellcheck sin salida. El test del rol «plan sin declarar…» sigue verde porque corre `islas-tablero` con la configuración renderizada, que trae `servicio` y `compose`.

**Paso 6 — commit:**

```
git commit --only -m "islas: el tablero rechaza un smoke sin servicio o sin compose en vez de correrlo a medias" -- tests/islas-tablero-medir.bats roles/islas/files/islas-tablero
```

**Aceptación:**
- Una configuración con `smoke: {"cmd": …}` o con `servicio: null` sale 2 con `error: configuración del tablero inválida`.
- En ese caso no se llama a ningún stub (`STUB_LOG` vacío) y no se escribe `estado.json`.

## Tarea 10: repetir la evidencia sobre el HEAD final

Sin código nuevo. Va después de los commits de las tareas 7, 8 y 9, con `git status` limpio.

Reglas de ejecución:
- Corre los comandos **uno por uno, en serie** (nunca en paralelo).
- Usa las cadenas **exactas** de abajo: la compuerta compara por (tarea, comando).
- Los bats largos necesitan timeout de 2 horas (7200000 ms), en segundo plano si hace falta.

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 1 'bats tests/islas-tablero-medir.bats && shellcheck roles/islas/files/islas-tablero tests/stubs/tablero-* roles/alertas/files/alertas.sh'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 1 'bats tests/islas-tablero-etapas.bats && shellcheck roles/islas/files/islas-tablero tests/stubs/tablero-*'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 2 'bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats && shellcheck roles/islas/files/islas-tablero roles/alertas/files/alertas.sh'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 3 'bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats tests/islas-tablero-html.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 4 'bats tests/islas-tablero-rol.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 4 'bats tests/islas-tablero-rol.bats tests/islas.bats tests/alertas-envio.bats tests/estructura.bats tests/isla-calify.bats tests/borde.bats tests/isla-desplegar.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 10 'bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats tests/islas-tablero-html.bats tests/islas-tablero-etapas.bats tests/islas-tablero-rol.bats tests/hefesto-estado.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo final 'bats tests/islas-tablero-etapas.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo final 'bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats tests/islas-tablero-html.bats tests/islas-tablero-rol.bats tests/hefesto-estado.bats tests/islas.bats tests/alertas-envio.bats tests/estructura.bats tests/isla-calify.bats tests/borde.bats tests/isla-desplegar.bats tests/gitleaks.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo final 'make shellcheck'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo final 'yamllint -s . && ansible-lint'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo final 'make secretos'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 6 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 6 'universal-pattern-detector --with-semgrep .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo final 'universal-pattern-detector --with-semgrep .'
```

Esperado:
- Todos con `exit=0`.
- Tarea 4 completa: `1..213`. Bats `final` de 12 suites: `1..263`. Tarea 10: `1..62` (14 + 10 + 8 + 5 + 16 + 9).
- Ningún `not ok`.
- Skips admitidos: «Caddy real… sin la imagen caddy:2.11.4-alpine» y «sin unshare de usuario y red en este equipo».
- `make secretos`: «no leaks found». ansible-lint: «Passed».
- `universal-pattern-detector` dice «0 archivos analizados» en este repo: es conocido y no cuenta como evidencia.

Si un comando falla:
- Si el fallo está en un archivo de las tareas 7 a 9, corrígelo ahí con un commit nuevo y repite **ese mismo comando con la misma cadena**.
- Si el fallo es de un archivo que no es de este carril, no lo toques: deja el registro y anótalo en el resumen final.

**Aceptación:** en `verificacion.txt`, el último registro de cada comando de la lista es posterior al último commit de la rama y tiene `exit=0`.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-desplegar-tablero-costo`, rama `feature/desplegar-tablero-costo`. Antes de empezar: `git status` (limpio) y `git log -1 --format=%h` (esperado `d91a413` o posterior).
- Orden: 7 → 8 → 9 → 10. Un commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA. Nunca push, PR, `make apply` ni `make check`.
- Los fragmentos se pegan tal cual, con la sangría indicada. No «mejores» ni reordenes líneas vecinas: cada línea tocada de más agranda el diff.
- Si un rojo no sale rojo o un verde no sale verde con el fragmento exacto, no improvises otra solución. Deja el registro de `verificar.sh`, escribe la salida real en el mensaje del commit y sigue con la tarea siguiente.
- No antepongas `/usr/bin` al `PATH`. Si `ansible-playbook`, `ansible-lint` o `yamllint` fallan con `ModuleNotFoundError`, anótalo y no reinstales pipx.
- Ningún secreto ni valor real. Prohibido abrir `group_vars/*/secretos.sops.yaml` o cualquier `.env`.

## Fuera de alcance

- Todo lo que el plan sellado dejó fuera:
  - `islas/*.yml`, `schemas/*`, `bin/hefesto` (carril `desplegar-comando`).
  - `roles/islas/files/isla-desplegar` y quién escribe `smoke.json`, `vencimientos.json` y `restauracion.json`.
  - `group_vars/contabo/vars.yml`, el DNS del tablero, el compose del borde, `roles/respaldos`, `hefesto-tenant-disco`.
  - Costo con factura real, gráficos, histórico o JavaScript.
- En esta ronda **no** se tocan `scripts/hefesto-estado`, `tests/hefesto-estado.bats`, `tablero.json.j2`, `tablero.yml`, `tablero.caddy.j2`, `tablero.css`, las unidades systemd, `tests/tablero-ayudante.bash`, los stubs ni `tests/islas-tablero-{salud,html}.bats`.
- `medir_salud` (`islas-tablero:279-330`), `escribir_estado` y `publicar` no cambian: las tareas 8 y 9 solo tocan `main()` y `smoke_ok`.
- Quitar los `rm -f -- "$MEDICION"` redundantes o refactorizar la validación de Ansible.

PLAN_LISTO
