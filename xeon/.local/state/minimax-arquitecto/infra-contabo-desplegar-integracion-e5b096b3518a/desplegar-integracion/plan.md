# Plan `desplegar-integracion` — integrar los 6 carriles de `hefesto desplegar` en `feature/hefesto-desplegar`

Repo: infra-contabo (Hefesto). Worktree: `/home/cesar/ai-worktrees/infra-contabo-desplegar-integracion`, rama
`feature/hefesto-desplegar` en `a318168`. Spec: `docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md`.
Este carril no escribe funcionalidad: fusiona seis ramas locales ya aprobadas, resuelve sus choques conservando el
comportamiento de ambos lados, ajusta los cuatro tests que la fusión deja desalineados y pone la §4.2 de la spec al día.

Abreviaturas usadas en todo el plan (no son variables de entorno: escribir la ruta completa en cada comando):

- `V` = `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion`
- `H` = `.superpowers/minimax/desplegar-integracion/herramientas` (ignorado por git; lo dejó el arquitecto):
  `compuerta-suite.sh`, `rojos-base.txt` (los 11 rojos de entorno ya conocidos), `resolver-union.py`,
  `arreglo-tarea2.py`, `arreglo-multi-t2.py`, `arreglo-multi-t4.py`, `arreglo-spec.py`.

## Diagnóstico

Simulación hecha por el arquitecto el 29-nov en un clon del scratchpad (nunca en este worktree), en el orden
comando → firma-canales → vencimientos → tablero-costo → paquete → restauracion. El orden importa solo en que
**comando va primero** (saca `islas_lista` de `group_vars/contabo/vars.yml` y trae el barrido de tests); el resto
se probó también cada rama por separado sobre comando y los choques son los mismos.

Ramas y huellas (todas nacen de `a318168`; si una no coincide, parar y reportar):

| Rama | Commit |
|---|---|
| `feature/desplegar-comando` | `2a6f446968fca542c7f5515547ead6bd5d70b4c3` |
| `feature/desplegar-firma-canales` | `98d368804463ccbcde15bb66aa10f7c141727632` |
| `feature/desplegar-vencimientos` | `aced12dc32d0ef1a2ce73cae033a4f7c5a8168a3` |
| `feature/desplegar-tablero-costo` | `e9e824ee5ae1b2a434b411a15d30947efd7ff220` |
| `feature/desplegar-paquete` | `78b721e371dea210bfee937efc2441bb1a4c7288` |
| `feature/desplegar-restauracion` | `08bddc5daf3c2e86e624fa54a951a845fe0b09bd` |

### Conflictos de texto (los que git no resuelve solo)

Comando, firma-canales, vencimientos y restauracion fusionan **sin conflicto de texto**. Los reales son siete, en
dos fusiones:

**Fusión de tablero-costo (5 archivos):**

1. `Makefile:82` (`SCRIPTS_SH`). HEAD (firma-canales) agregó `isla-canal islas-canales` a la línea de
   `isla-ghcr-login`; tablero agregó `islas-tablero scripts/hefesto-estado` a la misma línea.
2. `README.md:1808` (antes de `### Retirar una isla`). HEAD insertó la sección `### Firma, smoke y canales`
   (48 líneas); tablero insertó `### Islas: tablero y costo` (19 líneas) en el mismo punto.
3. `roles/alertas_envio/defaults/main.yml:30` (`alertas_envio_inmediatas`). HEAD (vencimientos) agregó
   `DOMINIO_POR_VENCER` y `CERT_PUBLICO_POR_VENCER`; tablero agregó `TABLERO_SALUD_FALLA`.
4. `roles/islas/defaults/main.yml:219` (final del archivo). HEAD agregó el bloque «Firma de la imagen, smoke y
   canales» (25 líneas); tablero agregó el bloque «tablero y costo por cliente» (24 líneas).
5. `tests/alertas-envio.bats:456`. La línea esperada de `ALERTAS_ENVIO_INMEDIATAS` la cambiaron vencimientos y
   tablero; el valor correcto es la unión, en el orden de la lista del punto 3.

**Fusión de paquete (1 archivo, 2 bloques):**

6. `Makefile:50-51` (`.PHONY`). HEAD (comando) agregó `\` + `islas-validar`; paquete agregó `empaquetar`.
7. `Makefile:72` (`SCRIPTS_SH`, primera línea). HEAD (comando) agregó `bin/hefesto`; paquete agregó
   `scripts/hefesto-empaquetar docs/plantillas/paquete/instalar.sh`.

### Choques que git fusiona solo pero rompen tests (semánticos)

8. **`tests/islas-canales-rol.bats:136,144`** (firma-canales) lee `v["islas_lista"]` de
   `group_vars/contabo/vars.yml`. Tras comando esa clave ya no está ahí (`KeyError`). Se migra con el patrón de
   comando: el archivo pasa a ser `"$(vars_contabo)"` (copia de `vars.yml` con `islas_lista` armada desde
   `islas/*.yml`, `tests/ayudante.bash:119`). Las otras tres menciones de `vars.yml` en ese archivo (líneas 31, 155
   y 159: token de canales e `islas_firma_saltar`, que sí viven en `vars.yml`) **no se tocan**.
9. **`tests/hefesto-islas.bats:166-173`** («el vars.yml de hoy es el de a318168 sin islas_lista») falla porque
   firma-canales agregó `islas_firma_saltar` a `group_vars/contabo/vars.yml`. Se admite esa clave nueva en una lista
   cerrada y se sigue exigiendo que todo lo demás sea idéntico.
10. **`tests/hefesto-islas.bats:186-188`** (barrido) marca «sin clasificar» cualquier `.bats` nuevo que nombre
    `islas_lista`: `islas-canales-rol`, `islas-desplegar-rol` (firma-canales), `vencimientos`, `islas-tablero-medir`,
    `islas-tablero-rol` (tablero) y `restauracion-isla-rol`. Cinco arman su propia lista con `-e` y no nombran
    `vars.yml` de contabo (cumplen la regla); `islas-canales-rol` es mixto (punto 8). El barrido se ajusta una sola
    vez, en la tarea 2, con una regla general: un test posterior a la base puede nombrar `islas_lista` si no nombra
    `group_vars/contabo/vars.yml`; si lo nombra, tiene que estar en la lista cerrada `mixtos` y leer las islas solo
    por `vars_contabo`. `hefesto-empaquetar.bats` y `hefesto-estado.bats` quedan fuera del barrido por el filtro
    `hefesto-` que ya tenía (`empaquetar-ayudante.bash:22` escribe su propio `vars.yml` en un `INFRA_REPO` temporal,
    no lee el de contabo).
11. **`.superpowers` versionado.** Tres ramas commitearon su plan: `.superpowers/minimax/desplegar-vencimientos/plan.md`,
    `.superpowers/minimax/desplegar-tablero-costo/plan.md` y `.superpowers/minimax/desplegar-restauracion/plan.md`
    (el encargo solo nombraba el de tablero; son tres). `tests/gitignore.bats` («ningún archivo rastreado calza con
    los patrones ignorados») falla con cualquiera de ellos. Cada fusión los saca del índice con `git rm --cached`
    antes de cerrar el commit de fusión, así ningún commit de integración los contiene.
12. **`tests/multi-servidor.bats:70-153`** («sin SERVIDOR, vmi3479100 resuelve las mismas variables no secretas que
    antes del multi-servidor»). Compara las variables no secretas de Contabo con la base y solo admite claves nuevas
    listadas. Firma-canales agregó `islas_firma_saltar` a `group_vars/contabo/vars.yml` y tablero agregó
    `group_vars/contabo/tablero.yml` (`islas_tablero_activo`, `_dominio`, `_moneda`, `_tarifas`). Ninguno de los dos
    carriles corrió este archivo, y la suite completa de la integración da (simulación del 30-nov, sin el ajuste):
    `faltan [] sobran ['islas_firma_saltar', 'islas_tablero_activo', 'islas_tablero_dominio', 'islas_tablero_moneda', 'islas_tablero_tarifas'] distintas []`
    → `ROJO_NUEVO tests/multi-servidor.bats|sin SERVIDOR, vmi3479100 resuelve las mismas variables no secretas que antes del multi-servidor`.
    Se ajusta en la fusión que trae cada clave: en la tarea 2, `islas_firma_saltar` entra a `validadas_en_otro_test`
    como `dict` (vence y cambia por isla; la validan `validar.yml` e `islas-canales-rol.bats`) con
    `herramientas/arreglo-multi-t2.py`; en la tarea 4, las cuatro `islas_tablero_*` entran a `nuevas` con su valor
    fijado tal cual (apagado y tarifas en cero) con `herramientas/arreglo-multi-t4.py`. El otro rojo de ese archivo
    («los secretos y los peers… byte a byte») ya está en `rojos-base.txt` y no cambia.

### Lo que parecía conflicto y no lo es

- **`/var/lib/hefesto-estado`** lo crean cuatro tareas: `roles/alertas/tasks/main.yml:37` (vencimientos),
  `roles/islas/tasks/main.yml:119` (firma-canales), `roles/islas/tasks/tablero.yml:21` (tablero) y
  `roles/respaldos/tasks/restauracion.yml:21` (restauracion). Las cuatro piden lo mismo (`root:root 0755`,
  `state: directory`): son idempotentes entre sí y cada rol sigue pudiendo aplicarse solo con su `--tags`. **No se
  unifican**: sacar tres dejaría roles que dependen del orden de aplicación. Git las fusiona sin conflicto.
- `group_vars/contabo/vars.yml` (comando quita `islas_lista`, firma-canales agrega `islas_firma_saltar`) y
  `roles/islas/tasks/main.yml` se fusionan solos y el resultado es correcto.

### Incoherencia `smoke` (argv contra string): no se arregla aquí

Comando dejó `smoke.cmd` como **argv** (`schemas/isla-v1.schema.json:391`, `islas/_presets.yml:10,20`:
`cmd: [php, artisan, smoke]`); firma-canales y tablero lo validan como **string**
(`roles/islas/tasks/validar.yml:126-127`, `roles/islas/tasks/tablero-validar.yml:92-93`), y restauracion acepta
`consulta` con `REGEX_CONSULTA` (`roles/respaldos/files/hefesto-restauracion:30`) mientras el esquema de comando solo
admite `tabla`.

**Sí hace fallar un test tras la fusión**, uno solo, desde la tarea 2:
`tests/hefesto-desplegar.bats` «proyecto: la isla generada pasa la validación del rol islas junto a portal, control y
calify» (línea 377). `hefesto desplegar --proyecto` escribe en la isla el `smoke` del preset (argv) y
`roles/islas/tasks/validar.yml:120` («Validar canal y smoke de cada isla») lo rechaza:
`assertion: isla.smoke is not defined or (islas_smoke.cmd | default('')) is string → evaluated_to: false`,
`ISLAS_SMOKE: isla tallerperez: …`. En `feature/desplegar-comando` solo ese test pasa porque allí `validar.yml` todavía
no mira `smoke`.

**Decisión: queda como rojo conocido, con esta evidencia, y no se parcha aquí.** Razones:

- El test dice la verdad: hoy una isla generada desde un proyecto graduado no pasaría `make apply`. Es justo lo que el
  carril `desplegar-smoke-argv` tiene que cerrar, y su criterio de aceptación es que este test vuelva a verde.
- No hay arreglo mínimo que sea honesto. Aceptar listas en `validar.yml` sin tocar `desplegar.json`, `isla-desplegar`
  (paso 3b), `islas-tablero` y `tablero-validar.yml` dejaría pasar la validación y rompería después, en el
  despliegue; hacer que comando emita un string deshace el contrato argv ya aprobado. Las dos cosas son el carril
  siguiente, no una resolución de fusión.
- El fallo es cerrado: el rol rechaza la isla y no se despliega nada. Portal, control y calify no declaran `smoke`
  (`make islas-validar` y el rol las aceptan), así que producción no cambia.

Por eso las tareas 2 a 6 usan `rojos-integracion.txt` = los 11 de `rojos-base.txt` más esta línea exacta:
`tests/hefesto-desplegar.bats|proyecto: la isla generada pasa la validación del rol islas junto a portal, control y calify`.
Cualquier otro rojo de `hefesto-desplegar.bats` es un fallo real.

### Evidencia de la simulación

Repetida por el arquitecto (Opus) el 30-nov en dos clones nuevos del scratchpad, con el orden, las resoluciones y los
scripts de `herramientas/` de este plan. Cada suite corrió por `~/bin/carga-segura integ-sim`, en serie, con
≥ 8 GB disponibles y carga ≤ 30.

**Clon `integ4`, plan sin el Diagnóstico 12.** Las siete huellas de árbol originales se reprodujeron una por una.
Los cinco `sha256sum` de la tarea 4, el `Makefile` de 5b (`dbc57648…`) y el esquema (`c486af11…`) coincidieron. La
verificación de cada tarea con su lista de bats:

```
T1 014ec845  COMPUERTA_SUITE_OK 1 rojos conocidos   (multi-servidor «byte a byte», de rojos-base)
T2 acfa4e63  COMPUERTA_SUITE_OK 1 rojos conocidos   (el de smoke, de rojos-integracion)
T3 f1d71065  COMPUERTA_SUITE_OK 0 rojos conocidos
T4 611b4612  make shellcheck rc=0 · COMPUERTA_SUITE_OK 0 rojos conocidos
T5 28fe8149  make shellcheck && make islas-validar rc=0 · COMPUERTA_SUITE_OK 0 rojos conocidos
T6 d4f9f78a  suite completa (109 archivos, 1775 ok, 13 not ok):
             ROJO_NUEVO tests/multi-servidor.bats|sin SERVIDOR, vmi3479100 resuelve las mismas variables no secretas que antes del multi-servidor
             rc=1
```

Ese rojo nuevo es el Diagnóstico 12. Con salida a la vista dio
`faltan [] sobran ['islas_firma_saltar', 'islas_tablero_activo', 'islas_tablero_dominio', 'islas_tablero_moneda', 'islas_tablero_tarifas'] distintas []`.
Ninguna lista de tarea traía `multi-servidor.bats` después de T1, y por eso no apareció antes.

**Clon `integ5`, plan corregido** (con `arreglo-multi-t2.py` en T2, `arreglo-multi-t4.py` en T4 y `multi-servidor.bats`
agregado a las listas de T2 y T4). Huellas: T1 `014ec845…` (igual), T2 `238a0e0f…`, T3 `76740e40…`, T4 `7f03405b…`,
5a `6b683534…`, T5 `2b8010e0…` y T6 `2f16fb62…`. Coinciden con las de las tareas.
`tests/multi-servidor.bats` tras T4: `cff5ad47…`. Los demás hashes no cambian.

```
T2 238a0e0f  COMPUERTA_SUITE_OK 2 rojos conocidos   (smoke + multi-servidor «byte a byte»)
T4 7f03405b  make shellcheck rc=0 · COMPUERTA_SUITE_OK 1 rojos conocidos   (multi-servidor «byte a byte»)
T6 2f16fb62  COMPUERTA_SUITE_OK 12 rojos conocidos · archivos=109 ok=1776 notok=12 · rc=0
             make lint rc=0 (ansible-lint: Passed: 0 failure(s), 0 warning(s) in 274 files; gitleaks: no leaks found)
             make shellcheck rc=0
             gitleaks detect --redact --no-banner --config .gitleaks.toml → no leaks found, rc=0
             red-team-fuzzer . → Hallazgos: 0 ALTO, 0 MEDIO, rc=0
             universal-pattern-detector --with-semgrep . → 0 ALTO, 0 MEDIO, 1 BAJO
               (scripts/hefesto-esquema.py:119, complejidad ciclomática 11 de desplegar-comando; no se toca), rc=0
```

Los 12 rojos de T6 son exactamente las 12 líneas de `rojos-integracion.txt`. **El rojo de `smoke`, confirmado**
(TAP de `tests/hefesto-desplegar.bats` en T2 y T6, idéntico):

```
not ok 14 proyecto: la isla generada pasa la validación del rol islas junto a portal, control y calify
# (in test file tests/hefesto-desplegar.bats, line 387)
# TASK [Validar canal y smoke de cada isla (opcionales)] *************************
# [ERROR]: Task failed: Action failed: ISLAS_SMOKE: isla tallerperez: canal es estable o adelantado; smoke es un mapa {cmd, servicio, compose} con cmd ^[A-Za-z0-9][A-Za-z0-9 _:./=-]{0,199}$ (se ejecuta sin shell), …
# failed: [localhost] (item=tallerperez) =>
#     assertion: isla.smoke is not defined or (islas_smoke.cmd | default('')) is string
#     evaluated_to: false
```

Falla justo por `smoke.cmd` argv contra string, como dice la sección anterior. Antes de ese paso, las tareas de
validación aceptan las cuatro islas: uid, puerto, subred, firma y timer de canales. La línea 387 es la aserción
`[ "$status" -eq 0 ]` del test que empieza en la 377.

## Patrones de diseño (Refactoring Guru)

**No.** Este carril no crea ni reestructura código: son fusiones, la unión de listas que dos carriles ampliaron a la
vez y el ajuste de aserciones de cuatro tests. No hay una decisión de estructura donde un patrón aporte algo; meter uno
(por ejemplo unificar las cuatro creaciones de `/var/lib/hefesto-estado` en un rol común, o una fachada sobre los
validadores de `smoke`) sería rediseñar código ya aprobado fuera del alcance y sin un test que lo pida.

## Tarea 1 — Fusionar `desplegar-comando`

Antes de empezar, comprobar el punto de partida (los tres tienen que cumplirse; si no, parar y reportar):

```bash
git status --porcelain                      # vacío
git rev-parse --abbrev-ref HEAD             # feature/hefesto-desplegar
git rev-parse HEAD                          # a318168… (empieza así)
for r in comando firma-canales vencimientos tablero-costo paquete restauracion; do git rev-parse feature/desplegar-$r; done
# tienen que ser, en ese orden, las seis huellas de la tabla del Diagnóstico
```

Fusión (sin conflictos):

```bash
git merge --no-ff -m "Integra desplegar-comando: esquemas, contrato graduacion-v1, islas por archivo, asignar y desplegar --proyecto" feature/desplegar-comando
```

Tests de aceptación: los del carril, sin tocar ninguno.

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 1 'test "$(git rev-parse HEAD^{tree})" = 014ec845cc18d6843e47eaa7eb6e5cd7f0213996'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 1 'bash .superpowers/minimax/desplegar-integracion/herramientas/compuerta-suite.sh .superpowers/minimax/desplegar-integracion/herramientas/rojos-base.txt tests/hefesto-islas.bats tests/gitignore.bats tests/estructura.bats tests/documentacion-desfasada.bats tests/hefesto-desplegar.bats tests/hefesto-esquemas.bats tests/hefesto-graduacion.bats tests/borde.bats tests/firewall-cloudflare.bats tests/isla-calify.bats tests/isla-portal-tunel.bats tests/islas-entrada.bats tests/islas-runner-opcional.bats tests/islas.bats tests/multi-servidor.bats'
```

La segunda tiene que imprimir `COMPUERTA_SUITE_OK` (con `multi-servidor.bats` aparece 1 rojo conocido).

## Tarea 2 — Fusionar `desplegar-firma-canales` y alinear los tests con las islas por archivo

```bash
git merge --no-ff --no-commit -m "Integra desplegar-firma-canales: firma y atestación antes de levantar, smoke posdespliegue y timer de canales" feature/desplegar-firma-canales
```

No hay conflictos de texto. Antes de cerrar el commit, cuatro cambios de test (Diagnóstico 8, 9, 10 y 12). Los tres primeros se pueden
aplicar con `python3 -I .superpowers/minimax/desplegar-integracion/herramientas/arreglo-tarea2.py .` (hace
exactamente esos tres reemplazos y falla si algún texto no aparece una sola vez) y el cuarto con
`arreglo-multi-t2.py` (punto d), o a mano:

**a) `tests/islas-canales-rol.bats:144`** — una línea. Antes:

```
print("ok", next(iter(e.values()))["hasta"])' "$RAIZ/group_vars/contabo/vars.yml"
```

Después:

```
print("ok", next(iter(e.values()))["hasta"])' "$(vars_contabo)"
```

**b) `tests/hefesto-islas.bats:171-172`** (dentro del heredoc `PY` del test «migración: islas_lista después…»).
Antes:

```python
ahora = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))
assert ahora == antes, sorted(set(antes) ^ set(ahora))
```

Después:

```python
ahora = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))
# Claves que los carriles posteriores agregaron a vars.yml (lista cerrada): la excepción de firma de
# desplegar-firma-canales. Todo lo demás sigue idéntico a a318168.
nuevas = {"islas_firma_saltar"}
assert set(ahora) - set(antes) <= nuevas, sorted(set(ahora) - set(antes))
assert {k: v for k, v in ahora.items() if k not in nuevas} == antes, sorted(set(antes) ^ set(ahora))
```

**c) `tests/hefesto-islas.bats:187-188`** (test «barrido…»). Antes:

```bash
  run env LC_ALL=C comm -13 "$antes" <(printf '%s\n' "$ahora")
  [ -z "$output" ] || { echo "sin clasificar: $output"; false; }
```

Después:

```bash
  # Los tests posteriores a la base (carriles de desplegar) arman su propia islas_lista y no nombran vars.yml de
  # contabo. La excepción es la lista cerrada `mixtos`: leen otras claves de vars.yml (islas_firma_saltar, el token
  # de canales) y las islas solo por vars_contabo (una única lectura de islas_lista desde archivo).
  local mixtos="islas-canales-rol"
  run env LC_ALL=C comm -13 "$antes" <(printf '%s\n' "$ahora")
  for f in $output; do
    grep -qF 'group_vars/contabo/vars.yml' "$RAIZ/tests/$f" || continue
    [[ " $mixtos " == *" ${f%.bats} "* ]] || { echo "sin clasificar: $f"; false; }
    grep -qF '"$(vars_contabo)"' "$RAIZ/tests/$f" || { echo "$f no usa vars_contabo"; false; }
    [ "$(grep -cF 'v["islas_lista"]' "$RAIZ/tests/$f")" -eq 1 ] || { echo "$f lee islas_lista más de una vez"; false; }
  done
```

**d) `tests/multi-servidor.bats:123-124`** (Diagnóstico 12; comando:
`python3 -I .superpowers/minimax/desplegar-integracion/herramientas/arreglo-multi-t2.py .`). Antes:

```python
validadas_en_otro_test = {"islas_lista": str, "islas_dir": str, "respaldos_r2_cuentas": dict,
                          "respaldos_restic_claves": dict, "vpn_acceso_pares": dict}
```

Después:

```python
# islas_firma_saltar (desplegar-firma-canales): excepción de firma con vencimiento; la validan roles/islas/tasks/validar.yml
# y tests/islas-canales-rol.bats.
validadas_en_otro_test = {"islas_lista": str, "islas_dir": str, "respaldos_r2_cuentas": dict,
                          "respaldos_restic_claves": dict, "vpn_acceso_pares": dict, "islas_firma_saltar": dict}
```

Cerrar la fusión:

```bash
git add tests/islas-canales-rol.bats tests/hefesto-islas.bats tests/multi-servidor.bats
git commit --no-edit
```

Tests de aceptación: `tests/hefesto-islas.bats` (los dos tests ajustados), `tests/islas-canales-rol.bats`
(«Contabo: portal, control y calify saltan la firma…») y `tests/multi-servidor.bats` («sin SERVIDOR, vmi3479100
resuelve…», el único rojo que queda en ese archivo es el de `rojos-base.txt`) en verde; el resto de los bats de ambos
carriles, sin tocar.

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 2 'test "$(git rev-parse HEAD^{tree})" = 238a0e0f7738e4923d0d5e12e3e6fbcad57e8ff8'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 2 'bash .superpowers/minimax/desplegar-integracion/herramientas/compuerta-suite.sh .superpowers/minimax/desplegar-integracion/herramientas/rojos-integracion.txt tests/hefesto-islas.bats tests/gitignore.bats tests/estructura.bats tests/documentacion-desfasada.bats tests/hefesto-desplegar.bats tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats tests/isla-desplegar.bats tests/islas-canales-rol.bats tests/islas-canales.bats tests/islas-desplegar-rol.bats tests/islas.bats tests/isla-calify.bats tests/multi-servidor.bats'
```

## Tarea 3 — Fusionar `desplegar-vencimientos`

```bash
git merge --no-ff --no-commit -m "Integra desplegar-vencimientos: avisos de dominios y certificados públicos a 30, 14 y 7 días" feature/desplegar-vencimientos
git rm -q -r --cached .superpowers/minimax/desplegar-vencimientos
git commit --no-edit
```

Sin conflictos de texto. El `git rm --cached` saca del índice el plan que esa rama commiteó (Diagnóstico 11); el
archivo queda en disco, ignorado. No borrar nada más de `.superpowers`.

Tests de aceptación: `tests/gitignore.bats` en verde (`git ls-files .superpowers` no imprime nada) y los bats del
carril sin tocar.

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 3 'test "$(git rev-parse HEAD^{tree})" = 76740e4057b00105110ccfb3e4df7c86ad689a1c && test -z "$(git ls-files .superpowers)"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 3 'bash .superpowers/minimax/desplegar-integracion/herramientas/compuerta-suite.sh .superpowers/minimax/desplegar-integracion/herramientas/rojos-integracion.txt tests/hefesto-islas.bats tests/gitignore.bats tests/estructura.bats tests/documentacion-desfasada.bats tests/alertas-envio.bats tests/vencimientos.bats'
```

## Tarea 4 — Fusionar `desplegar-tablero-costo` (5 conflictos)

```bash
git merge --no-ff --no-commit -m "Integra desplegar-tablero-costo: tablero por VPN, medición horaria y costo por cliente" feature/desplegar-tablero-costo
```

Git se detiene con conflicto en cinco archivos. Resolución exacta (en todos se conservan los dos lados):

**1. `Makefile` (`SCRIPTS_SH`).** El bloque en conflicto se reemplaza por estas dos líneas (empiezan con un
tabulador, terminan en ` \`):

```make
	roles/islas/files/isla-ghcr-login roles/islas/files/isla-canal roles/islas/files/islas-canales \
	roles/islas/files/islas-tablero scripts/hefesto-estado \
```

**2. `README.md`.** Quedan las dos secciones completas, en este orden: `### Firma, smoke y canales` (la de HEAD,
entera), una línea en blanco, `### Islas: tablero y costo` (la de la rama, entera), una línea en blanco y
`### Retirar una isla`. Comando: `python3 -I .superpowers/minimax/desplegar-integracion/herramientas/resolver-union.py README.md union-blanco 1`

**3. `roles/alertas_envio/defaults/main.yml`.** La lista `alertas_envio_inmediatas` termina así (comando:
`python3 -I .superpowers/minimax/desplegar-integracion/herramientas/resolver-union.py roles/alertas_envio/defaults/main.yml union 1`):

```yaml
  - "ISLA_DESPLIEGUE_*"
  # Vencimientos (spec desplegar §4.7): salen a 30, 14 y 7 días, como mucho tres correos por nombre.
  - DOMINIO_POR_VENCER
  - CERT_PUBLICO_POR_VENCER
  # tablero de las islas: el smoke de una isla dejó de pasar (rol islas, tasks/tablero.yml).
  - TABLERO_SALUD_FALLA
```

**4. `roles/islas/defaults/main.yml`.** Quedan los dos bloques completos: el de HEAD («Firma de la imagen, smoke y
canales», hasta `islas_canales_calendario: hourly`), una línea en blanco y el de la rama («tablero y costo por
cliente», hasta `islas_tablero_raiz_borde: /etc/caddy/borde/tablero`). Comando:
`python3 -I .superpowers/minimax/desplegar-integracion/herramientas/resolver-union.py roles/islas/defaults/main.yml union-blanco 1`

**5. `tests/alertas-envio.bats:456`.** Una sola línea, la unión en el orden de la lista del punto 3:

```
  grep -qx 'ALERTAS_ENVIO_INMEDIATAS="AUDITD_CRITICO CONTENEDOR_RIESGOSO PUERTO_NUEVO LOGIN_SSH AUDITD_CURSOR_INVALIDO AUDITD_ERROR AIDE_CAMBIOS RKHUNTER_AVISOS FIREWALL_\* RESPALDO_FALLO RESPALDO_ANTIGUO RESPALDO_CUOTA MONITOREO_LATIDO_FALLO ISLA_DESPLIEGUE_\* DOMINIO_POR_VENCER CERT_PUBLICO_POR_VENCER TABLERO_SALUD_FALLA"' "$BATS_TEST_TMPDIR/envio.env"
```

**6. `tests/multi-servidor.bats` (sin conflicto; Diagnóstico 12).** Las cuatro variables de
`group_vars/contabo/tablero.yml` entran a `nuevas` con su valor fijado. Comando:
`python3 -I .superpowers/minimax/desplegar-integracion/herramientas/arreglo-multi-t4.py .` (reemplaza el cierre
`"borde_acme_solo_http01": True}` por esa misma clave seguida de `islas_tablero_activo: False`,
`islas_tablero_dominio: "tablero.hefesto-studio.cl"`, `islas_tablero_moneda: "CLP"` e `islas_tablero_tarifas` con
`planes {basico, intermedio, premium}`, `vps_mensual`, `vps_cpus`, `vps_memoria_gib` y `r2_gb_mensual`, todo en 0).

Comprobar las seis resoluciones contra la simulación y cerrar:

```bash
! grep -nE '^(<<<<<<<|\|\|\|\|\|\|\||=======$|>>>>>>>)' Makefile README.md roles/alertas_envio/defaults/main.yml roles/islas/defaults/main.yml tests/alertas-envio.bats
sha256sum Makefile README.md roles/alertas_envio/defaults/main.yml roles/islas/defaults/main.yml tests/alertas-envio.bats tests/multi-servidor.bats
# 1178bcc25b72fddf8455b3626577e4b6d9dd2e8b48946d1589fdc0a73f5fb801  Makefile
# 4dbcd0a907cf75426eba5a90701998f40ee8deff7524fa5a7e6d1e3e880deb14  README.md
# cf4199934b59ec67ec88206b057a781df56ae8b3e52cb81fe3daca4918ec6fb4  roles/alertas_envio/defaults/main.yml
# 413f47b1dc245c8f01e161f0cd9e710ebfde89d6c354f642c15df19b6a586be3  roles/islas/defaults/main.yml
# 2b2bdd1afd90e866d1f94a2271d066d26cdbb89a83db7bca0181f1d496133a73  tests/alertas-envio.bats
# cff5ad4784da2692889fde41579a83f012998fc126bd7a41c1febebf94ae5300  tests/multi-servidor.bats
git add Makefile README.md roles/alertas_envio/defaults/main.yml roles/islas/defaults/main.yml tests/alertas-envio.bats tests/multi-servidor.bats
git rm -q -r --cached .superpowers/minimax/desplegar-tablero-costo
git commit --no-edit
```

Tests de aceptación: `tests/alertas-envio.bats` (la línea 456 exige las 17 alertas inmediatas, las de vencimientos y
la del tablero), `tests/islas-canales-rol.bats` («Makefile y README…» sigue encontrando
`roles/islas/files/isla-canal roles/islas/files/islas-canales`), `tests/multi-servidor.bats` («sin SERVIDOR,
vmi3479100 resuelve…») y los bats del tablero, todos en verde.

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 4 'test "$(git rev-parse HEAD^{tree})" = 7f03405ba525ffd61e133423821d1b7e79bed142 && test -z "$(git ls-files .superpowers)"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 4 'make shellcheck'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 4 'bash .superpowers/minimax/desplegar-integracion/herramientas/compuerta-suite.sh .superpowers/minimax/desplegar-integracion/herramientas/rojos-integracion.txt tests/hefesto-islas.bats tests/gitignore.bats tests/estructura.bats tests/documentacion-desfasada.bats tests/alertas-envio.bats tests/hefesto-estado.bats tests/islas-tablero-etapas.bats tests/islas-tablero-html.bats tests/islas-tablero-medir.bats tests/islas-tablero-rol.bats tests/islas-tablero-salud.bats tests/islas-canales-rol.bats tests/vencimientos.bats tests/multi-servidor.bats'
```

## Tarea 5 — Fusionar `desplegar-paquete` (2 conflictos en `Makefile`) y `desplegar-restauracion`

**5a. Paquete.**

```bash
git merge --no-ff --no-commit -m "Integra desplegar-paquete: hefesto empaquetar y el instalador del paquete firmado" feature/desplegar-paquete
```

Conflicto solo en `Makefile`, dos bloques:

- `.PHONY` (líneas 50-51). Quedan estas dos líneas (tabulador al inicio; la primera termina en ` \`):

```make
	tenants-host-quitar escrow-traer despachador-credenciales bundle-empaquetar empaquetar isla-secretos isla-secreto-pegar instalar-chequeo-xeon \
	islas-validar
```

- `SCRIPTS_SH` (línea 72). Queda esta línea:

```make
SCRIPTS_SH =$(wildcard .githooks/pre-commit bin/hefesto scripts/*.sh scripts/hefesto-empaquetar docs/plantillas/paquete/instalar.sh roles/base/files/aviso-reinicio roles/firewall/files/firewall-* roles/ssh/files/* \
```

```bash
! grep -nE '^(<<<<<<<|\|\|\|\|\|\|\||=======$|>>>>>>>)' Makefile
sha256sum Makefile   # dbc5764809b7d0f876bb8cea6c98bb12d5ad4cc5d8697e7ddd909a2d8350e551 TRAS la fusión de restauracion (5b); aquí basta con que no queden marcadores
git add Makefile
git commit --no-edit
```

**5b. Restauración.**

```bash
git merge --no-ff --no-commit -m "Integra desplegar-restauracion: prueba de restauración automática por isla" feature/desplegar-restauracion
git rm -q -r --cached .superpowers/minimax/desplegar-restauracion
git commit --no-edit
```

Sin conflictos de texto (git fusiona solo `Makefile` y `README.md`).

Tests de aceptación: los bats de ambos carriles sin tocar; `make shellcheck` cubre `bin/hefesto`,
`scripts/hefesto-empaquetar`, `docs/plantillas/paquete/instalar.sh` y `roles/respaldos/files/hefesto-restauracion`.

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 5 'test "$(git rev-parse HEAD^{tree})" = 2b8010e031dda8e2a76820a2ce81a4f02a0dd882 && test -z "$(git ls-files .superpowers)" && test "$(sha256sum < Makefile | cut -c1-64)" = dbc5764809b7d0f876bb8cea6c98bb12d5ad4cc5d8697e7ddd909a2d8350e551'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 5 'make shellcheck && make islas-validar'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 5 'bash .superpowers/minimax/desplegar-integracion/herramientas/compuerta-suite.sh .superpowers/minimax/desplegar-integracion/herramientas/rojos-integracion.txt tests/hefesto-islas.bats tests/gitignore.bats tests/estructura.bats tests/documentacion-desfasada.bats tests/hefesto-empaquetar.bats tests/paquete-instalar.bats tests/restauracion-isla-rol.bats tests/restauracion-isla.bats tests/respaldos-rol.bats'
```

## Tarea 6 — Spec §4.2 al contrato `graduacion-v1` y verificación final

**6a. Spec.** En `docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md`, el último punto de la §4.2 (líneas
102-105, desde «- Contrato de `graduacion.json` acordado con dev-09» hasta «como contrato compartido.») describe el
contrato viejo (`puertos.health_ruta`, `compuerta_e2e.{commit,sha}`, `volcado` sin `conteos` ni regla de formato). Se
reemplaza entero por este texto, que es lo que hoy exige `schemas/graduacion-v1.schema.json` (comando:
`python3 -I .superpowers/minimax/desplegar-integracion/herramientas/arreglo-spec.py .`):

```markdown
- Contrato de `graduacion.json` acordado con dev-09 (`version: graduacion/v1`): `entidad`, `cliente`, `slug` (iguales a
  `mvp.json`), `estado` (`aprobado` | `rechazado`; el rechazado solo exige `motivo`), `mvp_origen.{repo,commit,version}`,
  `commit`, `imagen` (repo GHCR), `datos_personales.{categorias,base_licitud}`, `plan`, `canal`, `modulos[].{id,version}`,
  `aprobacion_cliente.{fecha,rol,referencia}` y:
  - `puertos.{publico,admin,health}` con `health: {puerto, ruta}`, la misma forma que en `mvp.json` (ya no existe
    `health_ruta`).
  - `volcado.{sha256,formato,motor_origen,motor_destino,conteos}`: `motor_origen` es `postgres`; `motor_destino` es
    `postgres` o `mariadb` y fija el `formato` (`postgres` → `pg_dump-custom`, `mariadb` → `mariadb-dump-sql`). Si no
    calzan, o la isla declara otro motor, el despliegue rechaza con `VOLCADO_FORMATO_DISTINTO`. `conteos` es
    `{<tabla>: <filas>}`.
  - `compuerta_e2e.{commit,resultado,suites}`: `resultado` es `verde` | `rojo` (un aprobado exige `verde`) y `suites`
    es la lista opcional de suites corridas. `compuerta_e2e.commit == commit` no lo expresa el JSON Schema: lo exige
    `scripts/hefesto-graduacion.py` (`COMPUERTA_COMMIT_DISTINTO`).

  Referencia: §6.2.1 de `hefesto-scaffold` `docs/superpowers/specs/2026-11-28-graduar-mvp-design.md`; `mvp.json` en
  `schemas/mvp/v1.schema.json` de hefesto-scaffold. El JSON Schema lo publica esta spec en
  `schemas/graduacion-v1.schema.json` como contrato compartido.
```

No se toca ninguna otra línea de la spec.

```bash
git commit --only -m "docs(spec): la §4.2 describe el contrato graduacion-v1 vigente (health {puerto, ruta}, compuerta_e2e y formato por motor de destino)" -- docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md
```

Test de aceptación de 6a (es documentación: se comprueba el texto y que el contrato real no cambió):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 6 'test "$(git rev-parse HEAD^{tree})" = 2f16fb62c650496c43ea7f9fe0ca9b11db4b35ad && ! grep -nF "compuerta_e2e.{commit,sha}" docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md && grep -qF "compuerta_e2e.{commit,resultado,suites}" docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md && test "$(sha256sum < schemas/graduacion-v1.schema.json | cut -c1-64)" = c486af114269ea845201de28e789d993ae721fb4d7d4c3044ba3cdb13cfd4d1b'
```

**6b. Verificación final** (cada comando con el número 6 y, la misma lista otra vez, con `final`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 6 'make lint'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 6 'make shellcheck'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 6 'gitleaks detect --redact --no-banner --config .gitleaks.toml'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 6 'bash .superpowers/minimax/desplegar-integracion/herramientas/compuerta-suite.sh .superpowers/minimax/desplegar-integracion/herramientas/rojos-integracion.txt tests/*.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 6 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion 6 'universal-pattern-detector --with-semgrep .'

bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion final 'make lint'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion final 'make shellcheck'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion final 'gitleaks detect --redact --no-banner --config .gitleaks.toml'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion final 'bash .superpowers/minimax/desplegar-integracion/herramientas/compuerta-suite.sh .superpowers/minimax/desplegar-integracion/herramientas/rojos-integracion.txt tests/*.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-integracion final 'universal-pattern-detector --with-semgrep .'
```

- `make lint` = `yamllint -s .` + `ansible-lint` + `make islas-validar` + `make shellcheck` + `make secretos`
  (gitleaks). `shellcheck` y `gitleaks` van además sueltos para que quede su código de salida propio.
- La compuerta tiene que imprimir `COMPUERTA_SUITE_OK <n> rojos conocidos` con `n ≤ 12` (los 11 de entorno más el de `smoke`; la simulación dio 12). Un `ROJO_NUEVO` o un
  `SIN_PLAN` es un fallo de esta integración: se diagnostica y se corrige en la tarea de la fusión que lo trajo, no se
  agrega a `rojos-base.txt`.
- Los seis comandos se corren **en serie**, nunca dos a la vez. No se antepone `~/bin/carga-segura`: el constructor
  ya corre dentro de carga-segura y anidarla está prohibido.
- Un hallazgo alto de `red-team-fuzzer` o `universal-pattern-detector` (salida 1) en código que viene de un carril ya
  aprobado no se parcha aquí a ciegas: se reporta con archivo y línea en el informe y se corrige solo si la corrección
  es local y no cambia comportamiento; si no, queda para el carril dueño.

## Reglas para el constructor

- Trabajar solo en `/home/cesar/ai-worktrees/infra-contabo-desplegar-integracion`, rama `feature/hefesto-desplegar`.
- **Nunca** `git push`, `git stash`, `git rebase`, `git reset`, `git checkout <otra rama>` ni `git switch`. No tocar
  las ramas `feature/desplegar-*` ni sus worktrees.
- `git merge` **sí** está permitido en este carril, solo con los comandos exactos de cada tarea y en ese orden. Si una
  fusión muestra un conflicto que este plan no describe, `git merge --abort` y reportar: no improvisar la resolución.
- Los commits de fusión se cierran con `git commit --no-edit` (git no admite `--only` en una fusión); el único commit
  normal (6a) va con `git commit --only -- <ruta>`. Mensajes en español, los de este plan.
- Sin atribución a IA en commits ni en ningún archivo: nada de `Co-Authored-By`, `Claude-Session` ni «Generated with».
- `verificacion.txt` solo lo escribe `verificar.sh`. No editarlo, no redirigir salida hacia él.
- No editar nada bajo `.superpowers/minimax/desplegar-integracion/herramientas/` ni `rojos-base.txt`, ni los scripts de
  la skill del arquitecto. `.superpowers` nunca se agrega al índice (`git add -A` y `git add .` están prohibidos:
  siempre rutas explícitas).
- No cambiar código de los carriles más allá de lo escrito aquí: las únicas ediciones a mano son las resoluciones de
  conflicto, los cuatro ajustes de test de la tarea 2, el de `multi-servidor.bats` de la tarea 4 y el párrafo de la spec.
- Lo pesado (bats, `make lint`) un trabajo a la vez, directo: el constructor ya corre dentro de `~/bin/carga-segura`
  y **no se anida** otra `carga-segura` (ni en `verificar.sh` ni a mano). No exportar variables `CARGA_*`.
- Si la huella del árbol de una tarea no coincide, comparar con `git diff` contra lo descrito y corregir antes de
  seguir; no pasar a la tarea siguiente con una verificación en rojo.

## Fuera de alcance

- El ajuste `smoke-argv` (unificar `smoke.cmd` como argv en `roles/islas/tasks/validar.yml`,
  `roles/islas/tasks/tablero-validar.yml`, `isla-desplegar`, `islas-tablero`, y `respaldo.conteos`/`REGEX_CONSULTA` de
  restauración contra `schemas/isla-v1.schema.json`): carril posterior sobre la rama integrada.
- Unificar las cuatro creaciones de `/var/lib/hefesto-estado`.
- `--aplicar`, `--cortar`, `--retirar`, `encargo.json`, Cloudflare y el generador de isla desde ficha.
- Push, PR, CI y cualquier despliegue o `make apply`. Encender el tablero, los canales o cargar tarifas y tokens.
- Renovar o quitar `islas_firma_saltar` (vence el 2026-12-29).
- Arreglar los 11 rojos de entorno de `rojos-base.txt`.

PLAN_LISTO
