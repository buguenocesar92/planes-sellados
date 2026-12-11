# Plan paperless-kit-r4 — la documentación del kit dice lo que la receta hace con el TLS, y sin erratas

Entidad: **Hefesto** (`Hefesto-spa/hefesto-archivo-paperless-supabase`). Worktree `/home/cesar/ai-worktrees/paperless-kit-r2`,
rama `feature/integracion-kit-r2`. Parte del estado commiteado de `paperless-kit-r3` (`c5d0fcd`, ensayo real en verde).
Base de revisión: `0625372` (develop), para que `revisar` vea el kit entero. Constructor: Claude Sonnet headless.
Crítica y revisión: Claude Opus (`ARQ_CRITICOS=opus`, `ARQUITECTO_CADENA=claude`), por el brief de César del 2026-12-10
para este lote. Zona sensible (respaldos, TLS de la base): PR a `develop` sin merge.

## Datos de cliente: no

## Diagnóstico (medido el 2026-12-10)

`paperless-kit-r3` quedó con `VEREDICTO: CAMBIOS` (`.superpowers/minimax/paperless-kit-r3/revision-1.md`): lo del slug
está bien, pero al revisar el kit entero aparecieron dos problemas de documentación.

1. **El catálogo y `deploy/README.md` prometen un control de TLS que la receta no tiene.**
   - `catalogo.yaml:96-98` (clave `secretos`, escalar plegado `>-`): «El TLS del Postgres falla cerrado:
     scripts/pg_seguro.py solo admite sslmode=disable contra un Postgres efimero local y exige verify-full con CA en
     cualquier otro destino.»
   - `deploy/README.md:28-29` (la 27, «4. **Colocar la CA**…», no se toca): «Con `disable` no se monta, pero `disable` solo es admisible contra un Postgres efímero
     local: `scripts/pg_seguro.py` lo rechaza en cualquier otro destino.»
   - Lo que pasa de verdad: los únicos que **llaman** a `pg_seguro.py` son `scripts/generar_linea_base.sh:77,80`; el
     resto solo lo menciona en prosa (`catalogo.yaml`, `deploy/README.md`) o es el propio módulo, cuyo docstring
     (`scripts/pg_seguro.py:9-10`) también dice que «los scripts que conectan con Postgres lo consultan antes de arrancar». Ni `deploy/ops/preflight.sh:8-10` (exige CA solo con `verify-ca|verify-full` y acepta
     `disable/allow/prefer/require` sin mirar el host), ni `deploy/compose.yaml`, ni `scripts/backup.py`,
     `scripts/restore_db.py` o `scripts/restore_files.py` lo llaman. El ensayo de r3 corrió con `DB_SSLMODE=disable`
     contra `pg-ensayo`, que no está en `HOSTS_EFIMEROS` (`scripts/pg_seguro.py:27-34`), y pasó.
   - Otras dos afirmaciones iguales: `deploy/README.md:67` (tabla: «`disable` solo contra un Postgres efímero local.») y
     `deploy/.env.example:43-44` («disable solo es admisible contra un Postgres efimero local: …»).
   - `README.md:38` (tabla) describe `disable` en la red de Coolify pero no avisa que la receta no limita el host; se
     le agrega ese aviso.
   - **Decisión de este plan (opción (a) de la revisión):** la documentación queda fiel al código. No se cambia el
     comportamiento del preflight (hacerlo fallar cerrado rompería el ensayo y los despliegues por red interna, y es una
     decisión de producto para César; queda en «Fuera de alcance»). Un test impide que el catálogo vuelva a prometer la
     protección mientras la receta no use `pg_seguro.py`.
2. **Erratas** (introducidas por `98e0ac9`, cherry-pick de `3bb3ffc`):
   - `docs/COOLIFY.md:17` «cierre abrupdo» (en `0625372` decía «cierre abrupto»).
   - `docs/COOLIFY.md:52` «No se ha toca ninguna rama remota».
   - `catalogo.yaml:6` «para studies de vecinos y expedientes escaneados». El término original no se puede recuperar
     (`git log --all -S 'de vecinos'` solo muestra `3bb3ffc`/`98e0ac9`, que ya traen «studies»): se quita el público
     y queda «para documentos y expedientes escaneados». Si César quiere nombrar el público, es un cambio aparte.

Ensayo del arquitecto (10-dic, copia en el scratchpad de `catalogo.yaml`, `deploy/`, `docs/COOLIFY.md` y los scripts
que el test mira): con el bats literal, 3 `not ok` (exit 1) sobre el texto actual; con los cambios literales del paso
3, 3/3 (exit 0).

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: es corregir documentación y agregar un test de contrato de la documentación.

## Reglas para el constructor

- `<wt>=/home/cesar/ai-worktrees/paperless-kit-r2`. Cada verificación desde la raíz del worktree
  (`env -C /home/cesar/ai-worktrees/paperless-kit-r2 …`), llamando a `verificar.sh` por su ruta absoluta
  `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh` (cada llamada a Bash es un proceso
  nuevo: una variable `S` definida en otra llamada no sobrevive).
- TDD: primero el `--rojo`, después el cambio, después los verdes.
- Commit en español, sin atribución a IA, con el mensaje y las rutas literales del plan.
- Prohibidos: `--no-verify`, `*_OMITIR`, `git stash`, `git reset --hard`, push, `gh`, red, **Docker** (este plan no lo
  necesita), editar `plan.md`, `verificacion.txt` o archivos de otros slugs en `.superpowers/`. Solo se tocan las siete
  rutas de la Tarea 1.
- Si un test resulta contradictorio: `.superpowers/minimax/paperless-kit-r4/bloqueo.md` con la salida y PARAR.

## Tarea 1 — Test de la documentación y corrección del texto

**Archivos** (siete): `tests/documentacion.bats` (nuevo), `catalogo.yaml`, `deploy/README.md`, `deploy/.env.example`,
`README.md`, `docs/COOLIFY.md`, `scripts/pg_seguro.py` (solo dos líneas del docstring).

1. Crear `tests/documentacion.bats`, LITERAL:

```bash
#!/usr/bin/env bats
# La documentacion y el catalogo dicen lo que el kit hace de verdad.

setup() {
  RAIZ="$(realpath "$BATS_TEST_DIRNAME/..")"
}

@test "sin erratas conocidas en el catalogo y en docs/COOLIFY.md" {
  run grep -nE 'abrupdo|No se ha toca |studies' "$RAIZ/catalogo.yaml" "$RAIZ/docs/COOLIFY.md"
  [ "$status" -eq 1 ]
}

@test "el catalogo no promete TLS que falla cerrado: la receta no usa pg_seguro" {
  # Si la receta pasa a usar pg_seguro.py, este test y el catalogo se cambian juntos en el mismo plan.
  run python3 - "$RAIZ/catalogo.yaml" <<'PY'
import sys
import yaml

secretos = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))["secretos"]
assert "falla cerrado" not in secretos, secretos
assert "en cualquier otro destino" not in secretos, secretos
assert "solo protege scripts/generar_linea_base.sh" in secretos, secretos
assert "la receta NO rechaza DB_SSLMODE=disable" in secretos, secretos
PY
  [ "$status" -eq 0 ]
}

@test "deploy/README no dice que pg_seguro rechace disable en la receta" {
  run grep -n 'lo rechaza en cualquier otro destino' "$RAIZ/deploy/README.md"
  [ "$status" -eq 1 ]
  run grep -c 'solo protege `scripts/generar_linea_base.sh`' "$RAIZ/deploy/README.md"
  [ "$output" = "1" ]
  run grep -n 'efímero local\|efimero local' "$RAIZ/deploy/README.md" "$RAIZ/deploy/.env.example"
  [ "$status" -eq 1 ]
  run grep -c 'la receta no lo rechaza contra otros destinos' "$RAIZ/README.md"
  [ "$output" = "1" ]
  run grep -c 'Hoy solo lo consulta scripts/generar_linea_base.sh' "$RAIZ/scripts/pg_seguro.py"
  [ "$output" = "1" ]
  run grep -c 'la receta no lo comprueba' "$RAIZ/README.md"
  [ "$output" = "1" ]
}
```

2. Rojo (abajo): hoy fallan los tres tests.
   Los números de línea son los de `c5d0fcd`: ubicar cada cambio por su texto literal.
3. Cambios de texto, EXACTOS (nada más cambia en esos archivos):
   - `catalogo.yaml:6`: `  etiquetas, para studies de vecinos y expedientes escaneados. Paperless-ngx` pasa a
     `  etiquetas, para documentos y expedientes escaneados. Paperless-ngx`.
   - `catalogo.yaml:96-98`, estas tres líneas:
     ```
       claro (gitleaks 8.18.4 en CI). El TLS del Postgres falla cerrado:
       scripts/pg_seguro.py solo admite sslmode=disable contra un Postgres efimero
       local y exige verify-full con CA en cualquier otro destino.
     ```
     pasan a ser estas seis (misma sangría de 2 espacios; siguen dentro del escalar plegado de `secretos`):
     ```
       claro (gitleaks 8.18.4 en CI). TLS del Postgres: verify-full con CA por
       omision; la receta NO rechaza DB_SSLMODE=disable (ni allow/prefer/require):
       usarlo solo con un Postgres en una red Docker interna (la de Coolify o la del
       ensayo local), bajo responsabilidad de quien opera. El rechazo de
       sslmode=disable fuera de un Postgres efimero local (scripts/pg_seguro.py)
       solo protege scripts/generar_linea_base.sh.
     ```
   - `deploy/README.md:28-29` (la 27 queda intacta), estas dos líneas:
     ```
        Con `disable` no se monta, pero `disable` solo es admisible contra un Postgres efímero
        local: `scripts/pg_seguro.py` lo rechaza en cualquier otro destino.
     ```
     pasan a ser estas tres (misma sangría de 3 espacios):
     ```
        Con `disable` la CA no hace falta (el preflight no la exige): úsalo solo con un Postgres en una red Docker interna (la de
        Coolify o la del ensayo local), bajo tu responsabilidad. Ni el preflight ni la receta
        rechazan `disable`; `scripts/pg_seguro.py` solo protege `scripts/generar_linea_base.sh`.
     ```
   - `deploy/README.md:67`, la última celda de la fila de `DB_SSLMODE`:
     `` Modo de TLS. `verify-full` exige la CA. `disable` solo contra un Postgres efímero local. `` pasa a
     `` Modo de TLS. `verify-full` exige la CA. `disable` solo con un Postgres en una red Docker interna (la de Coolify o la del ensayo local), bajo tu responsabilidad: la receta no lo rechaza. ``
   - `deploy/.env.example:43-44`, estas dos líneas:
     ```
     # disable solo es admisible contra un Postgres efimero local: en cualquier otro
     # destino el trafico viaja sin verificar el servidor.
     ```
     pasan a ser:
     ```
     # disable solo con un Postgres en una red Docker interna (la de Coolify o la del
     # ensayo local), bajo responsabilidad de quien opera: ni el preflight ni la
     # receta lo rechazan.
     ```
   - `README.md:38`, en la fila de `DB_SSLMODE`: `(conexión dentro de la red Docker de Coolify, sin TLS).` pasa a
     `(conexión dentro de la red Docker de Coolify, sin TLS; la receta no lo rechaza contra otros destinos).`
   - `scripts/pg_seguro.py:9-10` (docstring), estas dos líneas:
     ```
     Este modulo es el unico que decide, y los scripts que conectan con Postgres
     lo consultan antes de arrancar:
     ```
     pasan a ser (en el archivo cambian solo estas dos líneas y la línea 4, abajo):
     ```
     Hoy solo lo consulta scripts/generar_linea_base.sh; la receta (deploy/compose.yaml,
     deploy/ops/preflight.sh) y los scripts de respaldo y restauracion no lo llaman. Uso:
     ```
   - `scripts/pg_seguro.py:4`: `El kit se conecta al Postgres con TLS verificado.` pasa a
     `Por omision, el kit se conecta al Postgres con TLS verificado (verify-full).` (el resto de esa línea,
     ` Desactivar la verificacion`, queda igual).
   - `README.md:43`: `(la conexión viaja por la red interna de Docker sin TLS)` pasa a
     `(sin TLS: úsalo solo si el Postgres está en la red interna de Docker; la receta no lo comprueba)`.
   - `docs/COOLIFY.md:17`: `cierre abrupdo` pasa a `cierre abrupto`.
   - `docs/COOLIFY.md:52`: `No se ha toca ninguna rama remota` pasa a `No se ha tocado ninguna rama remota`.

**Tests de aceptación**: `tests/documentacion.bats` 3/3; la suite `bats tests/` entera en verde (incluye
`tests/catalogo.bats`, que parsea el catálogo); el YAML del catálogo sigue siendo válido.

**Verificación** (desde la raíz del worktree)
```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r4 1 --rojo 'bats tests/documentacion.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r4 1 'echo causa-rojo; test "$(bats tests/documentacion.bats | grep -c "^not ok")" = 3'
# (cambios del paso 3)
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r4 1 'bats tests/documentacion.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r4 1 'echo tres-verdes; test "$(bats tests/documentacion.bats | grep -c "^ok")" = 3'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r4 1 'bats tests/'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r4 1 'python3 -m py_compile scripts/pg_seguro.py'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r4 1 'python3 -c "import yaml; d=yaml.safe_load(open(\"catalogo.yaml\",encoding=\"utf-8\")); assert isinstance(d[\"secretos\"],str) and \"\\n\" not in d[\"secretos\"].strip()"'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r4 1 'test "$(git diff --name-only HEAD -- scripts tests deploy docs catalogo.yaml README.md | LC_ALL=C sort | tr "\n" " ")" = "README.md catalogo.yaml deploy/.env.example deploy/README.md docs/COOLIFY.md scripts/pg_seguro.py "'
```

**Commit**:
```bash
git -C /home/cesar/ai-worktrees/paperless-kit-r2 add -- tests/documentacion.bats catalogo.yaml deploy/README.md deploy/.env.example README.md docs/COOLIFY.md scripts/pg_seguro.py
git -C /home/cesar/ai-worktrees/paperless-kit-r2 -c core.fsmonitor=false commit --only -m "La documentacion del kit dice que pg_seguro solo protege la linea base y que la receta no rechaza disable; corrige erratas" -- tests/documentacion.bats catalogo.yaml deploy/README.md deploy/.env.example README.md docs/COOLIFY.md scripts/pg_seguro.py
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r4 1 'test "$(git show --name-only --format= HEAD | LC_ALL=C sort | tr "\n" " ")" = "README.md catalogo.yaml deploy/.env.example deploy/README.md docs/COOLIFY.md scripts/pg_seguro.py tests/documentacion.bats "'
```

## Tarea final

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r4 final 'bats tests/'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r4 final 'gitleaks detect --source . --no-banner --redact'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r4 final 'red-team-fuzzer --base 0625372 .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r4 final 'bash -c "! git log 0625372..HEAD --format=%B%an%ae | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r4 final 'test -z "$(git status --porcelain --untracked-files=all -- scripts tests deploy docs catalogo.yaml README.md .github)"'
```
El ensayo real con Docker ya está en verde en `paperless-kit-r3` (`c5d0fcd`) y este plan no toca código: no se repite.
Después, el ARQUITECTO empuja la rama, abre la PR a `develop` (sin merge) y registra
`verificar.sh paperless-kit-r4 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-archivo-paperless-supabase'`.

## Crítica Opus ronda 1 (10-dic): 6 objeciones aplicadas

(1) `deploy/README.md:67` y `deploy/.env.example:43-44` también se corrigen y el test 3 lo exige; (2) el catálogo dice
«la receta NO rechaza»; (3) el test 2 también rechaza «en cualquier otro destino»; (4) líneas `28-29`; (5) seis rutas;
(6) aviso en `README.md:38`.

## Crítica Opus ronda 2 (10-dic): 3 objeciones aplicadas

(1) el test 2 buscaba `pg_seguro` en `scripts/` y `deploy/` (reemplazado en la ronda 3 por un test incondicional);
(2) «una red Docker interna (la de Coolify o la del ensayo local)», coherente con el ensayo; (3) verificación explícita
de que `secretos` sigue siendo un escalar plegado válido.

## Crítica Opus ronda 3 (10-dic): 2 objeciones aplicadas

(1) el test 2 es incondicional (si la receta llega a usar `pg_seguro.py`, test y catálogo cambian juntos); (2) la
línea de `deploy/README.md:28` ya no dice «no se monta» (`deploy/compose.yaml:17,62,81` monta `./certs` siempre):
dice que con `disable` la CA no hace falta porque el preflight no la exige.

## Crítica Opus ronda 4 (10-dic): 3 objeciones aplicadas

(1) el docstring de `scripts/pg_seguro.py:9-10` deja de decir que los scripts lo consultan, y el test 3 lo exige;
(2) el diagnóstico distingue quién llama a `pg_seguro.py` de quién lo menciona; (3) la comprobación de rutas antes
del commit se limita a las carpetas del kit.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. Las tres objeciones de la ronda 5 son menores y quedan **aplicadas** en esta versión, sin
otra ronda (tope de 5 del brief de César del 10-dic):
1. `LC_ALL=C sort` en las dos comprobaciones de rutas (medido: con `es_ES.UTF-8`, `sort` deja `README.md` al final).
2. El rojo cuenta 3 `not ok` y el verde 3 `ok`, además del `--rojo`.
3. `scripts/pg_seguro.py:4` («Por omision, … verify-full») y `README.md:43` («la receta no lo comprueba») quedan
   coherentes con el resto; el test 3 exige la frase de `README.md`.
Ninguna deja un test trivial o imposible; el revisor Opus las comprueba en `verificacion.txt`.

## Fuera de alcance

- Hacer que el preflight o la receta fallen cerrados con `sslmode` sin verificación (opción (b) de la revisión de r3):
  cambia el comportamiento de los despliegues por red interna; decisión de César, plan propio.
- Nombrar el público del kit en la descripción del catálogo.
- Fijar por SHA las acciones de `ci.yml` y el checksum del gitleaks de la CI (pendiente, plan propio).
- Todo lo ya construido en `paperless-kit-r2`/`-r3`. Release a `main`, tags, merge.

PLAN_LISTO
