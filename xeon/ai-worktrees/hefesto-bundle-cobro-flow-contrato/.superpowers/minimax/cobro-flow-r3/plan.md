# Plan: cobro-flow-r3 (hefesto-bundle)

Entidad: **Hefesto** (cuenta personal `buguenocesar92`). Zona sensible: **pagos** (Flow, `01-flow-procesar`) y **CI**.
Rama `feature/cobro-flow-contrato`, worktree `/home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato`, PR #11 a `develop`.
Solo fixtures sintéticos; ningún dato real de clientes ni credencial de Flow.

## Crítica del plan: Codex (agy sin sesión, 4-dic); ARQ_CRITICA_PLAN=0 por excepción de Brain. Veredicto literal en critica-codex-20261204.md.

Las 9 objeciones y su tratamiento están en «Respuesta a la crítica de Codex (4-dic)», al final.

## Datos de cliente: no

Solo fixtures sintéticos de Flow (órdenes, montos y tokens generados por los tests), sin datos reales de clientes ni de
pagos. La copia de hefesto-registro es esquema y migraciones, sin filas de datos.

## Diagnóstico

Este slug reemplaza a `cobro-flow-contrato` y `cobro-flow-cierre` (cerrados; no se re-sellan). La evidencia de esos
slugs **no cuenta**: su constructor no es conocido y se trata como MiniMax. Aquí se registra desde cero el rojo y el
verde de cada tarea. El código de tests ya escrito se conserva y se cita: `tests/n8n/stub/stub.py` (859010c),
`tests/n8n/contrato_flow.bash` y `tests/n8n/95_contrato_flow.bats` (3d66c2b, 11 tests),
`tests/n8n/95_contrato_flow_hallazgos.bats` (71ba776, 6 tests en rojo sin arreglo).

Hechos comprobados el 3-dic:

1. **Docker fuera del Xeon.** `tests/n8n/correr.sh` levanta Postgres 17, n8n y el stub de Flow en contenedores
   (`tests/n8n/harness.sh:1-20`). Está prohibido correrlo en el Xeon, y el CI lo excluye
   (`.github/workflows/ci.yml:42-43`, `bats --recursive $(ls -d tests/* | grep -v '^tests/n8n$')`). Se lleva a un job
   NUEVO de GitHub Actions en `ubuntu-latest`, que sí tiene Docker: **«n8n contrato Flow (contenedores)»**. No hace
   falta «Docker permitido»: nadie corre Docker en el Xeon.
2. **hefesto-registro sin credenciales.** El arnés solo usa `$REGISTRO/bin/migrar` (`harness.sh:31`, `:82`, `:117`,
   `:126`), y `bin/migrar` solo lee `$RAIZ/migraciones` (`bin/migrar:43-44` de hefesto-registro, sin `source`). Son
   20 archivos rastreados: `bin/migrar` y `migraciones/0001..0019_*.sql`, sin secretos (0019 dice que la contraseña
   nunca va en el repo). Son idénticos en `origin/main` de hefesto-registro (`8b69ea366c4180949f081d03fa8b0baf9db38d31`)
   y en la rama `f73bc2a` que usaba el carril. Misma entidad (Hefesto). Decisión de dev-8e: **copia mínima versionada
   como fixture**, con `ORIGEN` y `SHA256SUMS`, y un script de comparación contra el origen. Corrección del 4-dic
   (crítica de Codex, objeción 5): `SHA256SUMS` solo prueba coherencia interna, así que el CI la **ancla al origen**
   en un job aparte que clona `Hefesto-spa/hefesto-registro` (privado, comprobado con `gh api`) en el commit fijo
   `8b69ea36…` con una **deploy key de solo lectura** (secreto `HEFESTO_REGISTRO_LECTURA`; sin acceso de escritura,
   limitada a ese repo, `persist-credentials: false`) y corre `tests/n8n/fixture_registro.sh`. El job que levanta
   contenedores sigue sin secretos.
   El secreto lo crea el ARQUITECTO o César antes del final remoto, nunca el constructor (`gh secret list` hoy: vacío).
3. **Hallazgos (decisión de dev-8e: nada de skip; ningún job obligatorio en rojo a propósito).**
   `n8n/workflows/01-flow-procesar.json`, nodo «Aplicar pago» (consulta SQL de `.nodes[] | select(.name=="Aplicar pago")`):
   - `(p.amount = $2::bigint AND p.currency = $3) AS cuadra`: `99999.5` se redondea a `100000` y cuadra (hallazgo b);
     `"100000.5"` revienta el cast y deja el evento atascado (c); `amount` o `currency` NULL dejan `cuadra` NULL, y
     `aud` cae en `ELSE 'payment.verified'` con `last_error` NULL (a).
   - `CASE $4::int WHEN 1..4 … END` sin ELSE: estado 5 deja `nuevo.estado` NULL, `permitida` NULL, sin UPDATE, pero
     `aud` registra `payment.verified` y el evento queda `processed` (d).
   - **Estado no entero (f, agregado el 4-dic por la objeción 6).** El nodo Postgres de n8n inserta los valores de
     `queryReplacement` como literales (lo prueba el hallazgo b: `99999.5::bigint` redondea en vez de fallar). Por eso
     un `status` numérico `2.4` se vuelve `2.4::int` = 2 en «Aplicar pago» y el pago queda **pagado** (dinero), y un
     `status` de texto `"2.5"` revienta `'2.5'::int` ya en «Clave canónica» (`'status', $3::int` del `payload`,
     `01-flow-procesar.json:140`), antes de «Aplicar pago»: evento atascado en `processing` y `workflow.error`.
     Arreglo: el estado se lee siempre como texto (`$4::text`, `$3::text`) y solo `'1'..'4'` se traducen; nunca se
     castea a entero.
   Los seis están en el alcance de pagos y **se corrigen aquí** (Tarea 4).
   - Nodo «Clave canónica»: la carrera entre dos sesiones con la misma orden y estado termina en `unique_violation`
     (e). Arreglarla exige serializar en la base (función plpgsql con manejo de excepción o una tabla de reclamo con
     `ON CONFLICT`), es decir, una migración de **hefesto-registro**, otro repo. El pago no se aplica dos veces (el
     UNIQUE lo impide): es robustez, no dinero. **Queda fuera**: se mueve a `tests/n8n-pendientes/` y a un workflow
     manual NO obligatorio (Tarea 5), y se anota en «Fuera de alcance».
4. **SC2329 y develop: YA HECHO (comprobado el 4-dic).** HEAD (`78d2dd9`) desciende de `d5e5ced`
   (`git merge-base --is-ancestor d5e5ced HEAD` → 0, merge `9f2fd20`). La Tarea 1 queda como comprobación sin commit.
5. **Planes fuera del índice: YA HECHO (comprobado el 4-dic).** `git ls-files .superpowers` vacío y
   `.gitignore:23` ignora `.superpowers/` (commit `78d2dd9`). La Tarea 2 queda como comprobación sin commit.
   `git grep -n '\.superpowers' -- . ':!.superpowers'` solo da un comentario en
   `tests/n8n/95_contrato_flow_hallazgos.bats:4`, que la Tarea 4 borra.
6. **Hooks.** Los hooks del repo viven en `.githooks/` (`make hooks`); `.githooks/pre-commit` solo corre `gitleaks protect --staged` y un control
   de nombres de archivos de secretos (liviano). No se omite ningún hook.

### Base de revisión

Se sella con HEAD temporalmente en `d5e5ced` (`origin/develop`, `git checkout --detach`) y se vuelve a la rama. Tras
la Tarea 1, `d5e5ced..HEAD` es exactamente el diff del PR #11 (todo el carril más r3), sin el ruido de develop.
Las comparaciones de esta revisión contra el workflow original usan `git show d5e5ced:<ruta>`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa en una consulta SQL, una copia de fixture y
  un job de CI; no hay jerarquía ni variantes que ordenar.

## Restricciones del constructor (todas obligatorias)

- Constructor: Codex (`codex exec -s workspace-write`, orden de César por ser zona sensible); Claude sonnet headless
  solo si Codex no tiene cuota, declarado en el informe. MiniMax prohibido. Un solo constructor. No hagas push, PR, merge a develop o main, tags ni
  `gh pr merge`. El push lo hace el arquitecto.
- **Prohibido Docker** y prohibido correr `tests/n8n/correr.sh`, `tests/n8n/harness.sh` o cualquier `.bats` de
  `tests/n8n/` o `tests/n8n-pendientes/` (usan Docker). Prohibida la suite completa (`bats --recursive tests`,
  `make test`, `make lint` completo, y por eso también `tests/estaticos/makefile.bats`, que llama a `make lint` en
  `makefile.bats:11-13`). Solo los comandos de verificación de este plan, que son livianos.
- Ningún test de este plan puede dar verde sin probar lo que dice: nada de `skip`, `|| true` en una aserción,
  `run` sin mirar `$status`, ni contar tests sin exigir que todos salgan `ok`.
- Todo comando de verificación se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cobro-flow-r3 <N|final> [--rojo] '<cmd>'`
  y lo pesado del comando va por `~/bin/carga-segura <nombre> -- <comando>`. Uno a la vez; nunca dos `verificar.sh`
  en paralelo; si espera cupo, espera.
- `verificacion.txt` es de solo anexar y solo lo escribe `verificar.sh`. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Commits: uno por tarea, con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español, sin
  Co-Authored-By ni atribución a la IA. Las Tareas 1 y 2 no hacen commit (ya están satisfechas).
- Prohibido: `git stash`, `git reset`, `git rebase`, `git commit --amend`, `pkill`, `ps`/`pgrep` de procesos
  ajenos, `CARGA_MAX_*`, `SKIP_PREPUSH_TESTS`, `HUMAN_OVERRIDE`, saltar hooks de cualquier forma, editar
  `~/.local/state`, la skill, `.githooks/`, `Makefile` y `.gitleaks.toml`. No leer `.env` ni credenciales.
- No toques `n8n/workflows/` salvo, en `01-flow-procesar.json`, el `parameters.query` del nodo «Aplicar pago» y el
  del nodo «Clave canónica» (Tarea 4). Ningún `queryReplacement` cambia.
- No crees secretos, deploy keys ni tokens: el secreto `HEFESTO_REGISTRO_LECTURA` lo crea el arquitecto o César.
- Si un comando de verificación del plan resulta imposible, escribe `bloqueo.md` con el motivo y el error literal y
  sigue con las tareas independientes.

## Tarea 1: comprobar que la rama ya contiene develop (satisfecha; sin merge ni commit)

Ya hecho en `9f2fd20` (comprobado el 4-dic). No se hace merge. Antes de empezar la Tarea 3, registrar solo el verde:

```bash
git merge-base --is-ancestor d5e5ced HEAD && git diff --quiet d5e5ced HEAD -- scripts/ciclo && test -z "$(git status --porcelain)"
```

con `verificar.sh cobro-flow-r3 1 '<cmd>'` → código 0. Si sale distinto de 0: NO hagas merge; escribe `bloqueo.md`
con la salida literal y para (la rama o el árbol cambiaron por fuera).

## Tarea 2: comprobar que `.superpowers/` está fuera del índice (satisfecha; sin commit)

Ya hecho en `78d2dd9` (comprobado el 4-dic: `git ls-files .superpowers` vacío, `.gitignore:23`). Registrar solo el
verde:

```bash
test -z "$(git ls-files .superpowers)" && git check-ignore -v .superpowers/minimax/cobro-flow-r3/plan.md | grep -q '^\.gitignore:'
```

con `verificar.sh cobro-flow-r3 2 '<cmd>'` → código 0. Si sale distinto de 0: NO toques el índice; escribe
`bloqueo.md` con la salida literal y para.

## Tarea 3: fixture de hefesto-registro, anclada al origen en CI con una clave de solo lectura

Archivos nuevos:
- `tests/n8n/fixtures/hefesto-registro/bin/migrar` y `tests/n8n/fixtures/hefesto-registro/migraciones/*.sql`,
  copiados SOLO así (lectura de otro repo de la misma entidad, sin red):
  `mkdir -p tests/n8n/fixtures/hefesto-registro && git -C /home/cesar/Dev/personal/hefesto-registro archive 8b69ea366c4180949f081d03fa8b0baf9db38d31 bin/migrar migraciones | tar -x -C tests/n8n/fixtures/hefesto-registro`
- `tests/n8n/fixtures/hefesto-registro/ORIGEN`: una línea exacta
  `Hefesto-spa/hefesto-registro@8b69ea366c4180949f081d03fa8b0baf9db38d31`.
- `tests/n8n/fixtures/hefesto-registro/SHA256SUMS`: `(cd tests/n8n/fixtures/hefesto-registro && LC_ALL=C sha256sum bin/migrar migraciones/*.sql > SHA256SUMS)`.
- `tests/n8n/fixture_registro.sh` (ejecutable, pasa `shellcheck -x`): compara la fixture con el origen; lo corre el
  job de CI «Fixture hefesto-registro igual al origen» (Tarea 5) y se puede correr a mano. Uso: `HEFESTO_REGISTRO=<checkout de hefesto-registro> tests/n8n/fixture_registro.sh [ref]`; `ref` por omisión es el
  commit de `ORIGEN`. Para cada ruta de `SHA256SUMS`, compara su sha256 con `git -C "$HEFESTO_REGISTRO" show "$ref:<ruta>" | sha256sum`,
  y compara la lista `git -C "$HEFESTO_REGISTRO" ls-tree --name-only "$ref" migraciones/` con las migraciones de la
  fixture. Sale 0 si todo coincide (imprime «fixture igual a <ref>»), 1 si algo difiere (imprime cada ruta distinta),
  2 si falta `HEFESTO_REGISTRO`, el checkout o la ref. Sin red, sin `fetch`, sin escribir nada.
- `tests/estaticos/fixture-registro.bats` (texto exacto abajo).

Cambios en `tests/n8n/harness.sh`:
- Línea 31: `REGISTRO="${HEFESTO_REGISTRO:-$RAIZ/tests/n8n/fixtures/hefesto-registro}"`.
- En `arriba()`, justo después de la comprobación de `bin/migrar` (`:82`):
  `if [[ -f "$REGISTRO/SHA256SUMS" ]]; then ( cd "$REGISTRO" && sha256sum --quiet -c SHA256SUMS ) || { log "la fixture de hefesto-registro no cuadra con su SHA256SUMS"; exit 1; }; fi`
- Actualizar el comentario de la cabecera (`:8-9`) y el de `tests/n8n/correr.sh:4-5` para decir que el registro sale
  de la fixture versionada (o de `HEFESTO_REGISTRO=<ruta>`).

Test de aceptación, escrito primero, `tests/estaticos/fixture-registro.bats`:

```bash
#!/usr/bin/env bats
# Copia mínima de hefesto-registro que usa tests/n8n (bin/migrar y migraciones/): origen fijado, íntegra y usada por
# defecto por el arnés. El job que levanta contenedores no necesita credenciales; la comparación contra el origen la
# hace el job «Fixture hefesto-registro igual al origen» (clave de solo lectura) con
# HEFESTO_REGISTRO=<checkout> tests/n8n/fixture_registro.sh [ref].

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
  F="$RAIZ/tests/n8n/fixtures/hefesto-registro"
}

@test "fixture registro: ORIGEN fija el repo y el commit" {
  [ "$(cat "$F/ORIGEN")" = "Hefesto-spa/hefesto-registro@8b69ea366c4180949f081d03fa8b0baf9db38d31" ]
}

@test "fixture registro: SHA256SUMS cubre bin/migrar y las 19 migraciones, y todas cuadran" {
  cd "$F"
  run sha256sum --quiet -c SHA256SUMS
  [ "$status" -eq 0 ]
  [ "$(awk '{print $2}' SHA256SUMS | LC_ALL=C sort | tr '\n' ' ')" = "$(find bin migraciones -type f | LC_ALL=C sort | tr '\n' ' ')" ]
  [ "$(grep -c '^[0-9a-f]\{64\}  bin/migrar$' SHA256SUMS)" = 1 ]
  [ "$(grep -c '^[0-9a-f]\{64\}  migraciones/[0-9]\{4\}_[a-z0-9_]*\.sql$' SHA256SUMS)" = 19 ]
}

@test "fixture registro: bin/migrar es ejecutable y no hay nada más que bin/, migraciones/, ORIGEN y SHA256SUMS" {
  [ -x "$F/bin/migrar" ]
  [ "$(cd "$F" && find . -type f ! -path './bin/*' ! -path './migraciones/*' | LC_ALL=C sort | tr '\n' ' ')" = "./ORIGEN ./SHA256SUMS " ]
  [ "$(cd "$F" && find bin -type f | tr '\n' ' ')" = "bin/migrar " ]
}

@test "fixture registro: el arnés la usa por defecto y comprueba SHA256SUMS antes de migrar" {
  grep -qF 'REGISTRO="${HEFESTO_REGISTRO:-$RAIZ/tests/n8n/fixtures/hefesto-registro}"' "$RAIZ/tests/n8n/harness.sh"
  grep -qF 'sha256sum --quiet -c SHA256SUMS' "$RAIZ/tests/n8n/harness.sh"
  [ "$(grep -c 'hefesto-registro}"' "$RAIZ/tests/n8n/harness.sh")" = 1 ]
}

@test "fixture registro: el script de comparación existe, es ejecutable y exige HEFESTO_REGISTRO" {
  [ -x "$RAIZ/tests/n8n/fixture_registro.sh" ]
  run env -u HEFESTO_REGISTRO "$RAIZ/tests/n8n/fixture_registro.sh"
  [ "$status" -eq 2 ]
}

@test "fixture registro: el script de comparación da 0 con un origen igual y 1 si una migración del origen difiere" {
  local o="$BATS_TEST_TMPDIR/origen"
  mkdir -p "$o"
  cp -a "$F/bin" "$F/migraciones" "$o/"
  git -C "$o" init -q
  git -C "$o" -c user.name=t -c user.email=t@ejemplo.example add -A
  git -C "$o" -c user.name=t -c user.email=t@ejemplo.example commit -qm igual
  run env HEFESTO_REGISTRO="$o" "$RAIZ/tests/n8n/fixture_registro.sh" HEAD
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  echo '-- cambio' >>"$o/migraciones/$(cd "$o/migraciones" && ls | LC_ALL=C sort | head -1)"
  git -C "$o" -c user.name=t -c user.email=t@ejemplo.example commit -qam distinto
  run env HEFESTO_REGISTRO="$o" "$RAIZ/tests/n8n/fixture_registro.sh" HEAD
  [ "$status" -eq 1 ]
}
```

Verificación (cada una con `verificar.sh cobro-flow-r3 3 …`):
1. Rojo, con el test ya escrito y antes de la fixture y del arnés:
   `verificar.sh cobro-flow-r3 3 --rojo 'env LC_ALL=C bats tests/estaticos/fixture-registro.bats'`.
2. Verde: `env LC_ALL=C bats tests/estaticos/fixture-registro.bats` → `1..6`, seis `ok`, ningún `not ok`, código 0.
3. Comparación con el origen (lectura local de otro repo de la misma entidad, sin red):
   `HEFESTO_REGISTRO=/home/cesar/Dev/personal/hefesto-registro tests/n8n/fixture_registro.sh && HEFESTO_REGISTRO=/home/cesar/Dev/personal/hefesto-registro tests/n8n/fixture_registro.sh origin/main` → código 0 las dos.
4. `shellcheck -x tests/n8n/harness.sh tests/n8n/correr.sh tests/n8n/fixture_registro.sh && bash -n tests/n8n/fixtures/hefesto-registro/bin/migrar && gitleaks dir --no-banner --redact tests/n8n/fixtures/hefesto-registro` → código 0.

Commit: `git -c core.fsmonitor=false commit --only -- tests/n8n/fixtures/hefesto-registro tests/n8n/fixture_registro.sh tests/n8n/harness.sh tests/n8n/correr.sh tests/estaticos/fixture-registro.bats`
(antes `git add` de esas rutas nuevas), mensaje «test(n8n): el arnés usa una copia fijada de hefesto-registro, comparable con su commit de origen».

## Tarea 4: arreglar «Aplicar pago» y «Clave canónica» (hallazgos a–d y f) y llevar sus tests a la suite obligatoria

### 4.1 Test de aceptación estático, escrito primero: `tests/estaticos/contrato-flow-pago.bats`

```bash
#!/usr/bin/env bats
# 01-flow-procesar «Aplicar pago»: el monto se compara como texto exacto (sin cast que redondee ni reviente), un monto
# o una moneda nulos no cuadran, y un estado de Flow fuera de '1'..'4' (5, "2.5", 2.4) se lee como texto, no se
# aplica, no se audita como verificado, rechaza el evento y avisa al admin. «Clave canónica» tampoco castea el estado a
# entero. Las consultas se leen SIN comentarios SQL (-- …): una cadena dentro de un comentario no cuenta. El
# comportamiento lo ejecuta tests/n8n/95_contrato_flow.bats en el job de CI «n8n contrato Flow (contenedores)»; la
# carrera de «Clave canónica» queda en tests/n8n-pendientes/ (no obligatoria).

consulta() { jq -r --arg n "$1" '.nodes[] | select(.name == $n) | .parameters.query' "$RAIZ/n8n/workflows/01-flow-procesar.json" | sed -E 's/--.*$//'; }

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
  Q="$(consulta 'Aplicar pago')"
  QC="$(consulta 'Clave canónica')"
  [ -n "$Q" ] && [ -n "$QC" ]
}

@test "contrato flow pago: cuadra compara el monto como texto exacto y nunca es NULL" {
  grep -qF 'coalesce(p.amount::text = $2::text AND p.currency = $3, false) AS cuadra' <<<"$Q"
  [ "$(grep -cF '$2::bigint' <<<"$Q")" = 0 ]
}

@test "contrato flow pago: permitida nunca es NULL y chk expone el estado traducido y el número de Flow" {
  grep -qF "coalesce(p.status = nuevo.estado OR (p.status = 'pending' AND nuevo.estado IN ('paid', 'rejected', 'cancelled')), false) AS permitida" <<<"$Q"
  grep -qF 'p.status AS actual, nuevo.estado AS estado, nuevo.flow_status AS flow_status,' <<<"$Q"
}

@test "contrato flow pago: el estado de Flow se lee solo como texto y solo '1'..'4' se traducen (nunca ::int)" {
  [ "$(grep -oE '\$4(::[a-z]+)?' <<<"$Q" | LC_ALL=C sort -u | tr '\n' ' ')" = '$4::text ' ]
  grep -qF "CASE \$4::text WHEN '1' THEN 'pending' WHEN '2' THEN 'paid' WHEN '3' THEN 'rejected' WHEN '4' THEN 'cancelled' END AS estado" <<<"$Q"
  grep -qF "CASE \$4::text WHEN '1' THEN 1 WHEN '2' THEN 2 WHEN '3' THEN 3 WHEN '4' THEN 4 END AS flow_status" <<<"$Q"
  grep -qF 'status = chk.estado,' <<<"$Q"
  grep -qF 'paid_at = CASE WHEN chk.flow_status = 2 THEN coalesce(x.paid_at, now()) END,' <<<"$Q"
  grep -qF "jsonb_build_object('status', chk.flow_status, 'flowOrder', \$5::bigint, 'from', chk.actual, 'to_flow_status', chk.flow_status, 'flow_status_raw', left(\$4::text, 64))" <<<"$Q"
  grep -qF "cuadra AND NOT permitida AND flow_status = 2 AND actual IN ('cancelled', 'rejected')" <<<"$Q"
}

@test "contrato flow pago: estado de Flow desconocido → evento rejected con motivo propio y alerta" {
  grep -qF "status = CASE WHEN coalesce((SELECT cuadra AND estado IS NOT NULL FROM chk), false) THEN 'processed' ELSE 'rejected' END" <<<"$Q"
  grep -qF "WHEN (SELECT estado FROM chk) IS NULL THEN 'estado de Flow desconocido'" <<<"$Q"
  grep -qF 'coalesce((SELECT cuadra AND estado IS NOT NULL FROM chk), false) AS cuadra' <<<"$Q"
}

@test "contrato flow pago: «Clave canónica» no castea el estado a entero y guarda el crudo si no es 1..4" {
  [ "$(grep -cF '$3::int' <<<"$QC")" = 0 ]
  grep -qF "'status', coalesce(CASE \$3::text WHEN '1' THEN to_jsonb(1) WHEN '2' THEN to_jsonb(2) WHEN '3' THEN to_jsonb(3) WHEN '4' THEN to_jsonb(4) END, to_jsonb(left(\$3::text, 64)))" <<<"$QC"
}

@test "contrato flow pago: los hallazgos corregidos están en la suite obligatoria y la carrera queda aparte, sin sleep" {
  local c="$RAIZ/tests/n8n/95_contrato_flow.bats" p="$RAIZ/tests/n8n-pendientes/95_contrato_flow_carrera.bats"
  [ ! -e "$RAIZ/tests/n8n/95_contrato_flow_hallazgos.bats" ]
  [ "$(grep -c '^@test ' "$c")" = 18 ]
  [ "$(grep -c '^@test "contrato flow: ' "$c")" = 18 ]
  [ "$(grep -cE '^[[:space:]]*skip([[:space:]]|$)' "$c" "$p" | awk -F: '{s+=$2} END {print s}')" = 0 ]
  for e in 'estado_desconocido 5' "estado_desconocido '\"2.5\"'" 'estado_desconocido 2.4'; do
    [ "$(grep -cxF "  $e" "$c")" = 1 ] || { echo "falta: $e"; return 1; }
  done
  [ "$(grep -c '^@test ' "$p")" = 1 ]
  [ "$(grep -c '^@test "contrato flow pendiente: carrera en «Clave canónica»' "$p")" = 1 ]
  [ "$(grep -cE '(^|[^_[:alnum:]])sleep[[:space:]]' "$p")" = 0 ]
  grep -qF 'mkfifo' "$p"
}

@test "contrato flow pago: estado_desconocido exige rechazo exacto, transition_ignored, alerta y ningún workflow.error" {
  local f
  f="$(sed -n '/^estado_desconocido() {/,/^}/p' "$RAIZ/tests/n8n/contrato_flow.bash")"
  [ -n "$f" ]
  grep -qF "flow_responde \"\$ORDEN\" 2 \"\\\"status_crudo\\\":\$1\"" <<<"$f"
  grep -qF "[ \"\$(evento \"\$TOKEN\")\" = 'rejected|estado de Flow desconocido' ]" <<<"$f"
  grep -qF '[ "$(auditorias "$ORDEN" payment.transition_ignored)" = 1 ]' <<<"$f"
  grep -qF '[ "$(auditorias "$ORDEN" payment.verified)" = 0 ]' <<<"$f"
  grep -qF '[ "$(auditorias "$ORDEN" payment.mismatch)" = 0 ]' <<<"$f"
  grep -qF '[ "$(fila_pago "$ORDEN")" = "$antes" ]' <<<"$f"
  grep -qF '[ "$(alerta_pago "$ev")" = 1 ]' <<<"$f"
  grep -qF '[ "$(errores_wf)" = "$err_antes" ]' <<<"$f"
  [ "$(grep -cF '|| true' <<<"$f")" = 1 ]
}
```

### 4.2 Arreglo en `n8n/workflows/01-flow-procesar.json`, nodos «Aplicar pago» y «Clave canónica» (solo `parameters.query`)

Editar con `jq` o `python3 -c` (json.load/json.dump conservando `ensure_ascii=False`, indentación y orden del archivo;
el diff de `git diff` debe tocar SOLO las dos líneas de `query` de esos nodos). Ningún `queryReplacement` cambia.
Cambios exactos dentro de la consulta de «Aplicar pago»:

1. En `chk`, reemplazar `(p.amount = $2::bigint AND p.currency = $3) AS cuadra` por
   `coalesce(p.amount::text = $2::text AND p.currency = $3, false) AS cuadra`.
2. En `chk`, reemplazar `p.status AS actual,` por `p.status AS actual, nuevo.estado AS estado, nuevo.flow_status AS flow_status,`.
3. En `chk`, reemplazar
   `(p.status = nuevo.estado OR (p.status = 'pending' AND nuevo.estado IN ('paid', 'rejected', 'cancelled'))) AS permitida`
   por `coalesce(p.status = nuevo.estado OR (p.status = 'pending' AND nuevo.estado IN ('paid', 'rejected', 'cancelled')), false) AS permitida`.
3b. En `chk`, reemplazar el subselect `nuevo`
   `(SELECT CASE $4::int WHEN 1 THEN 'pending' WHEN 2 THEN 'paid' WHEN 3 THEN 'rejected' WHEN 4 THEN 'cancelled' END AS estado) nuevo`
   por `(SELECT CASE $4::text WHEN '1' THEN 'pending' WHEN '2' THEN 'paid' WHEN '3' THEN 'rejected' WHEN '4' THEN 'cancelled' END AS estado, CASE $4::text WHEN '1' THEN 1 WHEN '2' THEN 2 WHEN '3' THEN 3 WHEN '4' THEN 4 END AS flow_status) nuevo`.
3c. En `upd`, reemplazar `status = CASE $4::int WHEN 1 THEN 'pending' WHEN 2 THEN 'paid' WHEN 3 THEN 'rejected' WHEN 4 THEN 'cancelled' END,`
   por `status = chk.estado,` y `paid_at = CASE WHEN $4::int = 2 THEN coalesce(x.paid_at, now()) END,` por
   `paid_at = CASE WHEN chk.flow_status = 2 THEN coalesce(x.paid_at, now()) END,` (`upd` solo corre con
   `chk.cuadra AND chk.permitida`, y `permitida` es falsa si `estado` es NULL).
3d. En `aud`, reemplazar `jsonb_build_object('status', $4::int, 'flowOrder', $5::bigint, 'from', chk.actual, 'to_flow_status', $4::int)`
   por `jsonb_build_object('status', chk.flow_status, 'flowOrder', $5::bigint, 'from', chk.actual, 'to_flow_status', chk.flow_status, 'flow_status_raw', left($4::text, 64))`
   (1..4 siguen siendo enteros en la auditoría: `95_transiciones_pago.bats:59` lo exige).
3e. En el SELECT final, reemplazar `cuadra AND NOT permitida AND $4::int = 2 AND actual IN ('cancelled', 'rejected')`
   por `cuadra AND NOT permitida AND flow_status = 2 AND actual IN ('cancelled', 'rejected')`.
4. En `ev`, reemplazar `status = CASE WHEN coalesce((SELECT cuadra FROM chk), false) THEN 'processed' ELSE 'rejected' END,`
   por `status = CASE WHEN coalesce((SELECT cuadra AND estado IS NOT NULL FROM chk), false) THEN 'processed' ELSE 'rejected' END,`.
5. En `ev`, agregar al CASE de `last_error`, después de la rama `'monto o moneda no cuadran'`:
   `WHEN (SELECT estado FROM chk) IS NULL THEN 'estado de Flow desconocido'`.
6. En el SELECT final, reemplazar `coalesce((SELECT cuadra FROM chk), false) AS cuadra` por
   `coalesce((SELECT cuadra AND estado IS NOT NULL FROM chk), false) AS cuadra` (así «¿Cuadra con lo esperado?» manda
   la «Alerta de pago» al admin también ante un estado desconocido; el evento rechazado espera a una persona, como dice
   `r-reconciliacion-flow.json`).

En «Clave canónica», un único cambio: reemplazar `'status', $3::int` (dentro del `jsonb_build_object` del `payload`)
por `'status', coalesce(CASE $3::text WHEN '1' THEN to_jsonb(1) WHEN '2' THEN to_jsonb(2) WHEN '3' THEN to_jsonb(3) WHEN '4' THEN to_jsonb(4) END, to_jsonb(left($3::text, 64)))`.
La clave `'payment:' || $2 || ':status:' || $3` no cambia (con `2.4` queda `…:status:2.4`, distinta de `…:status:2`).

No cambia nada más: el resto de `upd`, el CASE de acción de `aud` (con `cuadra` y `permitida` ya no nulos, un estado
desconocido queda `payment.transition_ignored` y nunca `payment.verified`), `$5::bigint` ni la clave canónica.
Por qué texto, sin cast a entero: el nodo inserta los valores como literales (hallazgo b), así que `2.4::int` redondea
a 2 y `'2.5'::int` revienta; comparando texto, `100000` → `'100000'` y `2` → `'2'` cuadran, y cualquier otra forma
(decimal, notación científica, texto raro, NULL) no cuadra o no se traduce y se rechaza (falla cerrado). Ninguna rama
del SQL castea a entero un valor que no sea uno de los literales `'1'..'4'` (no hay plegado de constantes que reviente).

### 4.3 Mover los tests

- `tests/n8n/stub/stub.py`, en `/_control/flow/pay`, justo después de `o["status"] = int(c.get("status", 2))`:
  ```python
  # Contrato (95_contrato_flow): status_crudo pasa TAL CUAL al getStatus (texto, decimal o fuera de 1..4), sin int().
  if "status_crudo" in c:
      o["status"] = c["status_crudo"]
  ```
- `tests/n8n/contrato_flow.bash`, al final (sin tocar lo existente), el helper:
  ```bash
  # estado_desconocido <valor JSON del status>: Flow responde la orden con ese estado crudo (monto y moneda correctos) →
  # evento rejected por estado desconocido, una auditoría payment.transition_ignored, ninguna verified ni mismatch, pago
  # y cobro sin cambios, una alerta al admin y ningún workflow.error nuevo.
  estado_desconocido() {
    local antes cobro_antes ev err_antes
    nuevo_anticipo
    antes="$(fila_pago "$ORDEN")"
    cobro_antes="$(estado_cobro)"
    err_antes="$(errores_wf)"
    flow_responde "$ORDEN" 2 "\"status_crudo\":$1"
    esperar_fin_evento "$TOKEN"
    ev="$(evento_id "$TOKEN")"
    esperar_sql 40 "SELECT count(*) = 1 FROM outbound_emails WHERE idempotency_key = 'alert:payment:$ev' AND status = 'sent'" 2>/dev/null || true
    diagnostico "$ORDEN" "$TOKEN"
    [ "$(evento "$TOKEN")" = 'rejected|estado de Flow desconocido' ]
    [ "$(auditorias "$ORDEN" payment.transition_ignored)" = 1 ]
    [ "$(auditorias "$ORDEN" payment.verified)" = 0 ]
    [ "$(auditorias "$ORDEN" payment.mismatch)" = 0 ]
    [ "$(fila_pago "$ORDEN")" = "$antes" ]
    [ "$(estado_cobro)" = "$cobro_antes" ]
    [ "$(alerta_pago "$ev")" = 1 ]
    [ "$(errores_wf)" = "$err_antes" ]
  }
  ```
- A `tests/n8n/95_contrato_flow.bats`, al final y sin tocar las 11 pruebas existentes, **siete** tests:
  - los cuatro `no_cuadra` de `tests/n8n/95_contrato_flow_hallazgos.bats` (71ba776) de los hallazgos b, a (amount
    null), a (currency null) y c, con cuerpo idéntico y el nombre con `contrato flow hallazgo:` cambiado a
    `contrato flow:`; sus `# Ref:` describen el comportamiento corregido (sin «HOY FALLA»);
  - el del hallazgo d, REESCRITO (el de 71ba776 pasaría con `failed`, `processing` o sin alerta):
    `@test "contrato flow: estado de Flow fuera de 1..4 (5) → evento rejected por estado desconocido, transition_ignored, alerta y pago intacto"`
    con cuerpo de una línea `  estado_desconocido 5`;
  - dos nuevos del hallazgo f:
    `@test "contrato flow: estado de Flow no entero como texto (\"2.5\") → rechazo por estado desconocido, sin error del workflow ni evento atascado"`
    con cuerpo `  estado_desconocido '"2.5"'`, y
    `@test "contrato flow: estado de Flow no entero como número (2.4) → rechazo por estado desconocido, nunca pagado"`
    con cuerpo `  estado_desconocido 2.4`.
- `tests/n8n-pendientes/95_contrato_flow_carrera.bats` (nuevo): el test de la carrera con el nombre
  `contrato flow pendiente: carrera en «Clave canónica» (base de datos) → la segunda sesión queda como duplicado, sin unique_violation`,
  `setup_file`/`setup` iguales a los del archivo original pero cargando `load ../n8n/helpers` y
  `load ../n8n/contrato_flow` (helpers.bash calcula la raíz como `dirname(archivo)/../..`, que sigue siendo la raíz
  del repo), y el cuerpo **determinista, sin `sleep`** (objeción 8). Mismas variables `q`, `ev_a`, `ev_b`, `fo` y las
  mismas tres aserciones finales del original (`a = t`, `b = f`, evento B `ignored_duplicate`); cambia la
  sincronización:
  ```bash
  sesion() { docker exec -i -e PGOPTIONS='-c search_path=registry' -e PGAPPNAME="$1" "$HF_PG" psql -X -q -At -v ON_ERROR_STOP=1 -U postgres -d hefesto_registry; }
  fifo="$BATS_TEST_TMPDIR/a.in"; mkfifo "$fifo"
  # A lee sus órdenes de un fifo: fija la clave canónica dentro de su transacción y espera la orden de COMMIT.
  ( sesion carrera-a <"$fifo" | head -1 >"$BATS_TEST_TMPDIR/a" ) &
  exec 3>"$fifo"
  printf 'BEGIN;\nPREPARE r(text, text, text, text) AS %s;\nEXECUTE r($$%s$$, $$%s$$, $$2$$, $$contrato-carrera$$);\n' "$q" "$ev_a" "$fo" >&3
  # B arranca recién cuando A terminó su EXECUTE y sigue con la transacción abierta.
  esperar_sql 20 "SELECT EXISTS (SELECT 1 FROM pg_stat_activity WHERE application_name = 'carrera-a' AND state = 'idle in transaction' AND query LIKE 'EXECUTE r(%')"
  ( printf 'PREPARE r(text, text, text, text) AS %s;\nEXECUTE r($$%s$$, $$%s$$, $$2$$, $$contrato-carrera$$);\n' "$q" "$ev_b" "$fo" | sesion carrera-b >"$BATS_TEST_TMPDIR/b" 2>&1 || true ) &
  # A confirma cuando B quedó esperando un candado (con el arreglo futuro puede no bloquearse: tope de 20 s y las
  # aserciones deciden). Orden fijo: A ejecuta, B ejecuta, A confirma.
  esperar_sql 20 "SELECT EXISTS (SELECT 1 FROM pg_stat_activity WHERE application_name = 'carrera-b' AND wait_event_type = 'Lock')" || true
  printf 'COMMIT;\n' >&3
  exec 3>&-
  wait
  a="$(cat "$BATS_TEST_TMPDIR/a")"; b="$(cat "$BATS_TEST_TMPDIR/b")"
  ```
  Cabecera: hallazgo conocido sin arreglo, requiere una migración en hefesto-registro, corre solo en el workflow manual
  `n8n hallazgos pendientes Flow (no obligatorio)`; nunca `skip`. La primera espera (A dentro de la transacción) NO
  lleva `|| true`: si A no llega, el test falla.
- `git rm tests/n8n/95_contrato_flow_hallazgos.bats`.

### 4.4 Verificación (cada una con `verificar.sh cobro-flow-r3 4 …`)

1. Rojo, con el test estático escrito y antes de 4.2 y 4.3:
   `verificar.sh cobro-flow-r3 4 --rojo 'env LC_ALL=C bats tests/estaticos/contrato-flow-pago.bats'`.
2. Verde: `env LC_ALL=C bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats` → código 0, sin `not ok`.
3. Estructura del movimiento y del JSON; todo lo que no sean las dos `query` es idéntico a `git show d5e5ced`
   (incluidos ambos `queryReplacement`, objeción 4):
   ```bash
   jq -e . n8n/workflows/01-flow-procesar.json >/dev/null && test "$(git diff --numstat d5e5ced -- n8n/workflows | awk '{s+=$1+$2} END {print s}')" = 4 && git diff --quiet d5e5ced -- n8n/workflows ':!n8n/workflows/01-flow-procesar.json' && f='del(.nodes[] | select(.name == "Aplicar pago" or .name == "Clave canónica") | .parameters.query)' && diff <(git show d5e5ced:n8n/workflows/01-flow-procesar.json | jq -S "$f") <(jq -S "$f" n8n/workflows/01-flow-procesar.json) && for n in 'Aplicar pago' 'Clave canónica'; do s='.nodes[] | select(.name == $n) | .parameters.options.queryReplacement'; test "$(git show d5e5ced:n8n/workflows/01-flow-procesar.json | jq -r --arg n "$n" "$s")" = "$(jq -r --arg n "$n" "$s" n8n/workflows/01-flow-procesar.json)" || exit 1; done && test -z "$(git diff -U0 3d66c2b -- tests/n8n/95_contrato_flow.bats | grep -E '^-[^-]')" && test "$(bats --count tests/n8n/95_contrato_flow.bats)" = 18 && test "$(bats --count tests/n8n-pendientes/95_contrato_flow_carrera.bats)" = 1 && for p in "no_cuadra '\"amount_crudo\":99999.5'" "no_cuadra '\"amount_crudo\":null'" "no_cuadra '\"currency\":null'" "no_cuadra '\"amount_crudo\":\"100000.5\"'"; do test "$(grep -cF "$p" tests/n8n/95_contrato_flow.bats)" = 1 || exit 1; done && git cat-file -e 3d66c2b:tests/n8n/contrato_flow.bash && test -z "$(git diff -U0 3d66c2b -- tests/n8n/contrato_flow.bash | grep -E '^-[^-]')" && python3 -m py_compile tests/n8n/stub/stub.py && shellcheck -x tests/n8n/contrato_flow.bash
   ```
   → código 0 (solo cambian dos líneas de un workflow; `queryReplacement` y el resto del JSON iguales a `d5e5ced`; las
   11 pruebas previas y los helpers previos intactos; 18 + 1 tests parseables).
   Nota para el constructor: en `95_contrato_flow_carrera.bats` la palabra `sleep` no puede aparecer seguida de un
   espacio ni siquiera en comentarios (el test estático la cuenta).

Commit: `git -c core.fsmonitor=false commit --only -- n8n/workflows/01-flow-procesar.json tests/n8n/stub/stub.py tests/n8n/contrato_flow.bash tests/n8n/95_contrato_flow.bats tests/n8n/95_contrato_flow_hallazgos.bats tests/n8n-pendientes/95_contrato_flow_carrera.bats tests/estaticos/contrato-flow-pago.bats`
(antes `git add` de los nuevos), mensaje «fix(pagos): Aplicar pago compara monto y estado de Flow como texto exacto y rechaza nulos, decimales y estados desconocidos».

Evidencia de comportamiento: el verde del job «n8n contrato Flow (contenedores)» en el final remoto (18 tests
`contrato flow:` en `ok`). El rojo de comportamiento previo al arreglo no se re-ejecuta (pediría un push y una corrida
extra de Actions sobre el commit sin arreglo); el rojo que cuenta en este slug es el estático de 4.4.1.

## Tarea 5: job de CI con contenedores y workflow manual de pendientes

### 5.1 Test de aceptación, escrito primero: `tests/estaticos/ci-n8n.bats`

```bash
#!/usr/bin/env bats
# El contrato de Flow y la regresión de 01-flow-procesar corren en un job obligatorio con Docker en GitHub Actions
# (nunca en el Xeon). Los hallazgos sin arreglo corren solo en un workflow manual, fuera de los checks del PR.

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
  CI="$RAIZ/.github/workflows/ci.yml"
  PEND="$RAIZ/.github/workflows/n8n-pendientes.yml"
}

yq_py() { python3 -c 'import json,sys,yaml; d=yaml.safe_load(open(sys.argv[1])); d["on"]=d.pop(True, d.get("on")); print(json.dumps(d))' "$1"; }

@test "ci n8n: job obligatorio con nombre estable, ubuntu-latest, con tope de tiempo y sin continue-on-error" {
  j="$(yq_py "$CI")"
  [ "$(jq -r '.jobs["n8n-contrato-flow"].name' <<<"$j")" = "n8n contrato Flow (contenedores)" ]
  [ "$(jq -r '.jobs["n8n-contrato-flow"]["runs-on"]' <<<"$j")" = ubuntu-latest ]
  [ "$(jq -r '.jobs["n8n-contrato-flow"]["timeout-minutes"]' <<<"$j")" -le 60 ]
  [ "$(jq -r '.jobs["n8n-contrato-flow"]["continue-on-error"] // "no"' <<<"$j")" = no ]
}

@test "ci n8n: checkout sin credenciales persistidas, fixture comprobada y correr.sh con el filtro del contrato y la regresión" {
  j="$(yq_py "$CI")"
  [ "$(jq -r '.jobs["n8n-contrato-flow"].steps[] | select((.uses // "") | startswith("actions/checkout")) | .with["persist-credentials"]' <<<"$j")" = false ]
  jq -e '[.jobs["n8n-contrato-flow"].steps[] | select((.run // "") | contains("sha256sum --quiet -c SHA256SUMS"))] | length == 1' <<<"$j" >/dev/null
  [ "$(jq -r '.jobs["n8n-contrato-flow"].steps[] | select((.run // "") | contains("tests/n8n/correr.sh")) | .env.BATS_FILTRO' <<<"$j")" = '^(transiciones|buzón|token que Flow|las llamadas a Flow|i[: ]|R:|alta:|contrato flow:)' ]
  jq -e '[.jobs["n8n-contrato-flow"].steps[] | select((.run // "") | contains("contrato flow: ") and contains("= 18") and contains("^not ok") and contains("# skip"))] | length == 1' <<<"$j" >/dev/null
  [ "$(jq -r '.jobs["n8n-contrato-flow"] | tostring | contains("secrets.")' <<<"$j")" = false ]
}

@test "ci n8n: el único secreto de ci.yml es la clave de solo lectura de hefesto-registro, solo en su job" {
  j="$(yq_py "$CI")"
  [ "$(grep -o 'secrets\.[A-Za-z0-9_]*' "$CI" | LC_ALL=C sort | uniq -c | awk '{print $1, $2}')" = '1 secrets.HEFESTO_REGISTRO_LECTURA' ]
  [ "$(jq -c '[.jobs | to_entries[] | select(.value | tostring | contains("secrets.")) | .key]' <<<"$j")" = '["fixture-registro-origen"]' ]
  [ "$(grep -c 'repository:' "$CI")" = 1 ]
  [ "$(grep -c 'token:' "$CI")" = 0 ]
}

@test "ci n8n: la fixture se compara con hefesto-registro en el commit de ORIGEN, con clave de solo lectura y sin persistirla" {
  local o
  j="$(yq_py "$CI")"
  o="$(cut -d@ -f2 "$RAIZ/tests/n8n/fixtures/hefesto-registro/ORIGEN")"
  [ "$o" = 8b69ea366c4180949f081d03fa8b0baf9db38d31 ]
  [ "$(jq -r '.jobs["fixture-registro-origen"].name' <<<"$j")" = "Fixture hefesto-registro igual al origen" ]
  [ "$(jq -r '.jobs["fixture-registro-origen"]["runs-on"]' <<<"$j")" = ubuntu-latest ]
  [ "$(jq -r '.jobs["fixture-registro-origen"]["timeout-minutes"]' <<<"$j")" -le 15 ]
  [ "$(jq -c '.jobs["fixture-registro-origen"].permissions' <<<"$j")" = '{"contents":"read"}' ]
  [ "$(jq -r '.jobs["fixture-registro-origen"]["continue-on-error"] // "no"' <<<"$j")" = no ]
  [ "$(jq -c '[.jobs["fixture-registro-origen"].steps[] | select((.uses // "") | startswith("actions/checkout")) | .with["persist-credentials"]] | unique' <<<"$j")" = '[false]' ]
  r="$(jq -c '.jobs["fixture-registro-origen"].steps[] | select(.with.repository != null) | .with' <<<"$j")"
  [ "$(jq -r .repository <<<"$r")" = Hefesto-spa/hefesto-registro ]
  [ "$(jq -r .ref <<<"$r")" = "$o" ]
  [ "$(jq -r '.["ssh-key"]' <<<"$r")" = '${{ secrets.HEFESTO_REGISTRO_LECTURA }}' ]
  [ "$(jq -r .path <<<"$r")" = .origen/hefesto-registro ]
  [ "$(jq -r '.jobs["fixture-registro-origen"].steps[] | select((.run // "") | contains("tests/n8n/fixture_registro.sh")) | .env.HEFESTO_REGISTRO' <<<"$j")" = '${{ github.workspace }}/.origen/hefesto-registro' ]
  [ "$(jq -r '.jobs["fixture-registro-origen"].steps[] | select((.run // "") | contains("tests/n8n/fixture_registro.sh")) | .run' <<<"$j")" = 'tests/n8n/fixture_registro.sh' ]
}

@test "ci n8n: toda acción de ci.yml y n8n-pendientes.yml está fijada por SHA de 40 hex" {
  local f
  for f in "$CI" "$PEND"; do
    [ "$(grep -cE '^[[:space:]]*(- )?uses:' "$f")" -ge 1 ]
    [ "$(grep -E '^[[:space:]]*(- )?uses:' "$f" | grep -cvE 'uses: [A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+@[0-9a-f]{40} # v[0-9.]+$')" = 0 ] || { grep -nE 'uses:' "$f"; return 1; }
  done
  [ "$(grep -cF 'actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1' "$CI")" = 4 ]
  [ "$(grep -cF 'actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0' "$CI")" = 1 ]
}

@test "ci n8n: el job sin servicios externos sigue excluyendo los bats con Docker (tests/n8n y tests/n8n-pendientes)" {
  grep -qF "bats --recursive \$(ls -d tests/* | grep -vE '^tests/n8n(-pendientes)?\$')" "$CI"
}

@test "ci n8n: los pendientes corren solo a mano (workflow_dispatch) en un job con nombre propio" {
  j="$(yq_py "$PEND")"
  [ "$(jq -r '.on | if type == "object" then keys | join(",") else . end' <<<"$j")" = workflow_dispatch ]
  [ "$(jq -r '.jobs[].name' <<<"$j")" = "n8n hallazgos pendientes Flow (no obligatorio)" ]
  [ "$(jq -r '.jobs[].steps[] | select((.run // "") | contains("tests/n8n/correr.sh")) | .env.BATS_RUTA' <<<"$j")" = tests/n8n-pendientes ]
  [ "$(grep -c 'secrets\.' "$PEND")" = 0 ]
}

@test "ci n8n: correr.sh acepta BATS_RUTA relativa a la raíz y por omisión corre tests/n8n" {
  grep -qF '"$RAIZ/${BATS_RUTA:-tests/n8n}"' "$RAIZ/tests/n8n/correr.sh"
}
```

### 5.2 Cambios

- `tests/n8n/correr.sh`: la última línea pasa a
  `bats ${BATS_FILTRO:+--filter "$BATS_FILTRO"} "$RAIZ/${BATS_RUTA:-tests/n8n}"`; documentar `BATS_RUTA` en la cabecera.
- `.github/workflows/ci.yml`:
  - En el job `pruebas`, el paso de bats pasa a `run: bats --recursive $(ls -d tests/* | grep -vE '^tests/n8n(-pendientes)?$')`
    y su nombre dice «todo tests/ menos tests/n8n y tests/n8n-pendientes, que usan docker». Además (objeción 9) sus
    `uses:` se fijan por SHA: `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` y
    `actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0` (SHA del tag `v7` de cada acción, leídos
    por el arquitecto con `gh api repos/actions/<acción>/git/ref/tags/v7` el 4-dic; tipo `commit`). Nada más cambia en
    ese job.
  - Jobs nuevos (texto exacto, al final de `jobs:`):
    ```yaml
      # Ancla la fixture al repo de origen: clona hefesto-registro en el commit de ORIGEN con una deploy key de SOLO
      # LECTURA (sin acceso de escritura, limitada a ese repo) y compara archivo por archivo. Sin persistir la clave.
      fixture-registro-origen:
        name: Fixture hefesto-registro igual al origen
        runs-on: ubuntu-latest
        timeout-minutes: 10
        permissions:
          contents: read
        steps:
          - name: Clonar el repositorio
            uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
            with:
              persist-credentials: false

          - name: Clonar hefesto-registro en el commit de ORIGEN (solo lectura)
            uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
            with:
              repository: Hefesto-spa/hefesto-registro
              ref: 8b69ea366c4180949f081d03fa8b0baf9db38d31
              ssh-key: ${{ secrets.HEFESTO_REGISTRO_LECTURA }}
              path: .origen/hefesto-registro
              persist-credentials: false

          - name: Comparar la fixture con el origen
            env:
              HEFESTO_REGISTRO: ${{ github.workspace }}/.origen/hefesto-registro
            run: tests/n8n/fixture_registro.sh

      n8n-contrato-flow:
        name: n8n contrato Flow (contenedores)
        runs-on: ubuntu-latest
        timeout-minutes: 45
        steps:
          - name: Clonar el repositorio
            uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
            with:
              persist-credentials: false

          - name: Instalar bats y jq
            run: |
              sudo apt-get update
              sudo apt-get install -y --no-install-recommends bats jq

          - name: Comprobar la fixture de hefesto-registro (sin checkout de otro repo ni credenciales)
            run: cd tests/n8n/fixtures/hefesto-registro && sha256sum --quiet -c SHA256SUMS

          # Postgres 17, n8n y el stub de Flow en una red docker --internal; todo se destruye al final (correr.sh).
          # bats no encuentra los tests con nombres no ASCII si el locale es UTF-8: locale C, como en el job de pruebas.
          - name: Contrato de Flow y regresión de 01-flow-procesar (n8n, Postgres y stub de Flow en contenedores)
            env:
              LANG: C
              LC_ALL: C
              HF_N8N_PREFIJO: hf-n8n-ci
              BATS_FILTRO: '^(transiciones|buzón|token que Flow|las llamadas a Flow|i[: ]|R:|alta:|contrato flow:)'
            run: |
              set -euo pipefail
              tests/n8n/correr.sh | tee "$RUNNER_TEMP/n8n.tap"
              test "$(grep -c '^ok [0-9]* contrato flow: ' "$RUNNER_TEMP/n8n.tap")" = 18
              test "$(grep -c '^not ok' "$RUNNER_TEMP/n8n.tap")" = 0
              test "$(grep -c '# skip' "$RUNNER_TEMP/n8n.tap")" = 0
    ```
- `.github/workflows/n8n-pendientes.yml` (nuevo): `name: n8n pendientes (manual)`, `on: workflow_dispatch:` solo,
  `permissions: contents: read`, un job `n8n-pendientes` con `name: n8n hallazgos pendientes Flow (no obligatorio)`,
  `runs-on: ubuntu-latest`, `timeout-minutes: 45`, los mismos pasos de checkout (`actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1`,
  con `persist-credentials: false`), instalación y fixture, y un paso con `env: LANG: C, LC_ALL: C, HF_N8N_PREFIJO: hf-n8n-pend, BATS_RUTA: tests/n8n-pendientes`
  y `run: tests/n8n/correr.sh`. Comentario de cabecera: hallazgo e) de «Clave canónica», en rojo conocido, no
  obligatorio, se lanza a mano; no corre en `pull_request` para no romper los checks del PR.

### 5.3 Verificación (cada una con `verificar.sh cobro-flow-r3 5 …`)

1. Rojo, con el test escrito y antes de 5.2: `verificar.sh cobro-flow-r3 5 --rojo 'env LC_ALL=C bats tests/estaticos/ci-n8n.bats'`.
2. Verde: `env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/fixture-registro.bats` → código 0, ningún
   `not ok` (sin `makefile.bats`: llama a `make lint`, prohibido; objeción 7).
3. `actionlint .github/workflows/ci.yml .github/workflows/n8n-pendientes.yml && yamllint -d relaxed .github/workflows/ci.yml .github/workflows/n8n-pendientes.yml && shellcheck -x tests/n8n/correr.sh` → código 0.

Commit: `git -c core.fsmonitor=false commit --only -- .github/workflows/ci.yml .github/workflows/n8n-pendientes.yml tests/n8n/correr.sh tests/estaticos/ci-n8n.bats`
(antes `git add` de los nuevos), mensaje «ci: contrato de Flow con contenedores, fixture anclada a hefesto-registro y acciones fijadas por SHA; los pendientes, solo a mano».

Dependencias del job de contenedores (objeción 9, resto): `bats` y `jq` salen de los repos apt de Ubuntu (firmados);
las imágenes que levanta `correr.sh` las fija `tests/n8n/harness.sh` y no cambian en este slug.

## Verificación final

Locales, cada una con `verificar.sh cobro-flow-r3 final '<cmd>'`, de a una. La 4 la registra el constructor. Las 1 a
3 van por `carga-segura`, que no funciona dentro del sandbox de Codex (sin bus de systemd del usuario): las registra
el ARQUITECTO después de la construcción, con el mismo `verificar.sh`, sin tocar código.

1. `~/bin/carga-segura r3-estaticos -- env LC_ALL=C bats tests/estaticos/fixture-registro.bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/ci-n8n.bats tests/estaticos/lease-y-eventos.bats tests/estaticos/n8n.bats` → código 0, ningún `not ok` (sin `makefile.bats`, que llama a `make lint`).
2. `test -x /usr/local/bin/red-team-fuzzer && ~/bin/carga-segura r3-rtf -- red-team-fuzzer .` → código 0.
3. `test -x /usr/local/bin/universal-pattern-detector && ~/bin/carga-segura r3-upd -- universal-pattern-detector --with-semgrep .` → código 0.
4. `test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B d5e5ced..HEAD | grep -ciE 'co-authored|claude|anthropic')" = 0` → código 0.

Prerrequisito del remoto (lo hace el ARQUITECTO o César, nunca el constructor): una deploy key nueva en
`Hefesto-spa/hefesto-registro` SIN «Allow write access», y su clave privada como secreto de Actions
`HEFESTO_REGISTRO_LECTURA` de `Hefesto-spa/hefesto-bundle` (y el mismo como secreto de Dependabot, si no los PR de
Dependabot fallan ese job). La clave privada se genera en un archivo temporal, se carga con `gh secret set … < archivo`
y se borra con `shred`; nunca se imprime. Si falta, el job «Fixture hefesto-registro igual al origen» falla y el
final remoto no se registra: se reporta a César.

Remoto (lo registra el ARQUITECTO, no el constructor, y solo cuando Actions tenga billing; HEAD empujado y checks ya
registrados y terminados), con `GH_TOKEN` en línea delante de `bash`:

```
bash $S/verificar.sh cobro-flow-r3 final 'gh pr checks 11 -R Hefesto-spa/hefesto-bundle --watch --interval 300 && test "$(gh pr view 11 -R Hefesto-spa/hefesto-bundle --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)" "Fixture hefesto-registro igual al origen"; do test "$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Jobs obligatorios por nombre: «Pruebas y lint (sin servicios externos)», «n8n contrato Flow (contenedores)» y
«Fixture hefesto-registro igual al origen».
Ningún otro check de este PR se declara como saltable. «n8n hallazgos pendientes Flow (no obligatorio)» no aparece en
los checks del PR (solo `workflow_dispatch`).

## Fuera de alcance

- **Pendiente: hallazgo e) carrera en «Clave canónica»** (`tests/n8n-pendientes/95_contrato_flow_carrera.bats`,
  workflow manual «n8n hallazgos pendientes Flow (no obligatorio)»). Requiere una migración en hefesto-registro
  (función con manejo de `unique_violation` o tabla de reclamo con `ON CONFLICT`). Se planifica en un carril propio que
  toque los dos repos. El test ya queda determinista aquí (fifo y `pg_stat_activity`, Tarea 4.3).
- `flowOrder` que no sea entero (`$5::bigint` en «Aplicar pago» y `$2::bigint` en «Clave canónica»): mismo tipo de
  cast, pero «¿Flow reconoce el token?» solo exige que exista; no cambia el dinero (el pago no se aplica si el cast
  revienta) y va a un carril aparte con su test.
- Rojo de comportamiento (n8n) de los hallazgos a–d y f antes del arreglo sobre el HEAD: no se re-ejecuta (ver Tarea 4).
- `estado_cobro()` de `contrato_flow.bash` compara solo `status` de `one_time_charges` (brecha conocida del test).
- Autenticar la API de control del stub (`/_control/*`).
- `b-cobranza.json`, la mora 30–60 y el prorrateo: no se tocan (vienen de develop tal cual).
- Correr la suite completa de `tests/n8n` en CI: el job corre el contrato y la regresión de 01 por filtro.

## Respuesta a la crítica de Codex (4-dic)

1. Tareas 1–2 ya satisfechas: ACEPTADA. Verificado: `git merge-base --is-ancestor d5e5ced HEAD` → 0 y `.gitignore:23`; quedan como comprobación sin commit.
2. Tarea 2 sin `verificar.sh`: ACEPTADA. Tareas 1 y 2 registran su verde con `verificar.sh cobro-flow-r3 1|2`; sin rojo porque no hay cambio.
3. Test de estado desconocido débil (`95_contrato_flow_hallazgos.bats:42-56`): ACEPTADA. `estado_desconocido` exige `rejected|estado de Flow desconocido`, `transition_ignored = 1`, alerta y cero `workflow.error`.
4. Greps en SQL con comentarios y `queryReplacement` sin comparar: ACEPTADA. Consultas sin `-- …` y `jq` contra `git show d5e5ced` de todo menos las dos `query`.
5. Fixture validada contra sí misma: ACEPTADA. Job «Fixture hefesto-registro igual al origen»: checkout del commit fijo con deploy key de solo lectura (repo privado, verificado con `gh api`).
6. Estado no entero: ACEPTADA y ampliada. También revienta antes en «Clave canónica» (`:140`, `$3::int`), y `2.4` redondea a pagado; estado como texto y tests `"2.5"` y `2.4` obligatorios.
7. `makefile.bats` llama a `make lint` (`makefile.bats:11-13`): ACEPTADA. Quitado de 5.3 y del final 1.
8. Carrera con `sleep 1.5` (`hallazgos.bats:75-79`): ACEPTADA. Sincronización por fifo y `pg_stat_activity`; el test estático prohíbe `sleep`.
9. `actions/checkout@v7` mutable: ACEPTADA en las acciones, todas fijadas por SHA leído con `gh api`; RECHAZADA en apt: `bats` y `jq` vienen de repos firmados de Ubuntu y fijar paquetes apt no está en el alcance.

PLAN_LISTO
