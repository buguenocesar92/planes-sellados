# Plan: cobro-flow-r5 (hefesto-bundle): cierra la crítica de Codex al PR #11 y rehace toda su evidencia

Entidad: **Hefesto** (org `Hefesto-spa`). Zona sensible: **pagos** (Flow) y **CI con secreto**. Rama
`feature/cobro-flow-contrato`, worktree `/home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato`, PR #11 a
`develop`. Base de sellado `d5e5ced`: la revisión cubre todo el PR (r3 + r4 + este). Constructor: **Codex**
(MiniMax prohibido en zona sensible).

## Crítica del plan: Codex (agy sin sesión, 4-dic); ARQ_CRITICA_PLAN=0 por excepción de Brain. Veredicto literal en critica-codex-20261204.md y critica-codex-20261204-r2.md.

## Datos de cliente: no

## Diagnóstico (verificado en HEAD 06ebd62)

- `n8n/workflows/01-flow-procesar.json:91` («¿Flow reconoce el token?») solo exige `!!flowOrder` y `!!commerceOrder`;
  `status` no se exige. «Clave canónica» (`:140-142`) arma `'payment:' || $2 || ':status:' || $3`: con status nulo la
  clave es NULL, el `NOT EXISTS` deja pasar y `external_event_id` queda NULL (sin deduplicación). `$2::bigint` (`:140`) y
  «Aplicar pago» (`:209-211`) castean `flowOrder`: un decimal o texto rompe la ejecución y deja el evento atascado.
- `.github/workflows/ci.yml:116-121`: la compuerta del job de contenedores cuenta 18 `ok … contrato flow:` y nada
  más; no exige el plan TAP ni los nombres, y `| tee` con `set -o pipefail` es el único control del código de salida.
- `.github/workflows/ci.yml:3-7,64-88`: el job `fixture-registro-origen` corre en `pull_request` y ejecuta
  `tests/n8n/fixture_registro.sh` del checkout del PR con `HEFESTO_READ_TOKEN` (lee 9 repos privados de la org) ya
  presente en el runner. **Decisión del coordinador: no se acepta.** Ejecutar el script del commit base no es salida
  limpia: `d5e5ced` (y `origin/develop`) no tienen `tests/n8n/fixture_registro.sh`, el script toma la fixture de su
  propia raíz (`fixture_registro.sh:7-8`, compararía la del base, no la del PR) y un respaldo que falle cerrado deja
  rojo para siempre el check obligatorio de este mismo PR. Se usa la alternativa ya decidida para `e2e-n8n`
  (`origin/develop:.github/workflows/e2e-n8n.yml`): workflow aparte, sin `pull_request`, bajo el environment
  `e2e-n8n` (políticas de rama `develop` y `main`, verificado con `gh api`) y su secret `REGISTRO_READ_TOKEN`
  (solo hefesto-registro), que reemplaza al token de la org.
- `.github/workflows/ci.yml:31-37`: gitleaks se descarga y se descomprime sin checksum. Checksum oficial de
  `gitleaks_8.30.1_linux_x64.tar.gz`, tomado de `gitleaks_8.30.1_checksums.txt` del release v8.30.1 y cruzado con el
  `digest` del asset en la API: `551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb`.
- `tests/estaticos/fixture-registro.bats:31-35` solo busca texto; el orden real (checksum en `harness.sh:84-89`, antes
  de `contenedores_abajo` en `:90` y de `bin/migrar aplicar` en `:124`) no está probado.
- `tests/n8n/fixture_registro.sh:34-46` compara contenido, no modos (`bin/migrar` es 100755).
- `tests/n8n/95_contrato_flow.bats:82`: `sleep 3` fijo tras la alerta.
- Herramientas locales presentes (verificado): `/usr/local/bin/red-team-fuzzer`, `/usr/local/bin/universal-pattern-detector`,
  `actionlint`, `gitleaks`, `shellcheck`, `yamllint`, `node` 22, `~/bin/carga-segura`.
- Sin Docker en el Xeon: los bats de contenedores (`tests/n8n/*.bats`) solo corren en el job remoto «n8n contrato Flow
  (contenedores)». Localmente se prueban con estáticos y con un arnés falso (sin docker real).

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: basta una cláusula de guarda (refactorización «Replace Nested Conditional with Guard
  Clauses», no un patrón de diseño) en el workflow: «¿Respuesta de Flow válida?» corta antes de «Clave canónica».

## Restricciones del constructor (obligatorias)

- Todo comando de verificación empieza con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la
  MISMA línea; `verificacion.txt` solo lo anexa `verificar.sh`.
- Sin Docker (no hay `## Docker permitido`), sin `CARGA_MAX_*`, sin `SKIP_PREPUSH_TESTS`, sin `--no-verify`, sin
  editar la skill ni sus scripts. Sin push, PR, tags, merge ni `gh pr merge`. Sin reset, stash ni rebase.
- Un commit por tarea: archivos nuevos con `git add -- <nuevos>` y luego
  `git -c core.fsmonitor=false commit --only -- <rutas de la tarea>`; mensaje en español con el porqué, sin
  atribución a IA ni `Co-Authored-By`.
- Solo se tocan los archivos listados en cada tarea. Los bats corren con `env LC_ALL=C`.
- Rojo: cada `--rojo` sale 1 solo si fallan EXACTAMENTE los nombres listados (orden `LC_ALL=C sort`, cada uno
  seguido de `|`); se copia literal. Los nombres de test del plan son literales: no se reescriben.

## Tarea 1: estado y flowOrder inválidos se rechazan antes de «Clave canónica», con alerta

Archivos: `tests/estaticos/contrato-flow-pago.bats`, `tests/n8n/95_contrato_flow.bats`, `tests/n8n/contrato_flow.bash`,
`tests/n8n/stub/stub.py`, `n8n/workflows/01-flow-procesar.json`.

Tests primero:
1. `contrato-flow-pago.bats`, test «…los hallazgos corregidos están en la suite obligatoria…»: `18` → `23` en sus dos
   conteos y, en el `for e in …`, agregar las cinco llamadas exactas de abajo (`respuesta_invalida …`).
2. `contrato-flow-pago.bats`, test nuevo `contrato flow pago: «¿Respuesta de Flow válida?» exige flowOrder entero exacto, status presente y commerceOrder`:
   con `node -e` lee el JSON, toma `parameters.conditions.conditions[0].leftValue` del nodo, le quita `={{`/`}}`, lo
   evalúa con `new Function("$json", "return (" + e + ");")` sobre `{ok:true,status:200,body:{flowOrder:123,commerceOrder:"c1",status:2, …caso}}`
   y exige resultado `===` al esperado. `true`: base, `flowOrder:"123"`, `status:5`, `status:"2.5"`. `false`:
   `flowOrder` 123.5, "123.5", "abc", null, ausente (`delete`), 0, "0", -1, "1e3", " 123", "12345678901234567";
   `status` null, ausente, ""; `commerceOrder` null y "". Sale ≠0 si algún caso difiere (imprime el caso).
3. `contrato-flow-pago.bats`, test nuevo `contrato flow pago: respuesta inválida → rechazo con motivo propio, auditoría y alerta, sin pasar por «Clave canónica»`
   (jq sobre el JSON): la condición de «¿Flow reconoce el token?» es exactamente `={{ $json.ok === true }}`; su salida
   0 va solo a «¿Respuesta de Flow válida?» y la 1 a «Rechazar evento»; «¿Respuesta de Flow válida?» salida 0 →
   solo «Clave canónica», salida 1 → solo «Rechazar respuesta de Flow» → «Alerta respuesta de Flow» → «Avisar
   respuesta de Flow»; este último tiene el mismo `workflowId` que «Avisar al admin». La consulta de «Rechazar
   respuesta de Flow» contiene `status = 'rejected'`, `'respuesta de Flow inválida'`, `'flow.invalid_response'`,
   `'webhook_event'` y `WHERE id = $1::bigint`, no contiene `external_event_id` y tiene un solo `::`. El `jsonOutput`
   de la alerta contiene `'alert:flow_invalid:'`, `template: 'alert_payment'` y `to_kind: 'admin'`.
4. `contrato_flow.bash`, helper `respuesta_invalida <campos JSON extra>` (comentado como `estado_desconocido`):
   `nuevo_anticipo`; foto de pago, cobro y `errores_wf`; `flow_responde "$ORDEN" 2 "$1"`; `esperar_evento "$TOKEN" rejected`;
   `ev`; espera la alerta `alert:flow_invalid:$ev` en `sent`; `diagnostico`; afirma: `evento` =
   `rejected|respuesta de Flow inválida`; `external_event_id IS NULL` del evento; 1 fila `audit_log` con
   `action = 'flow.invalid_response' AND subject_type = 'webhook_event' AND subject_id = $ev`; `payment.verified`,
   `payment.mismatch` y `payment.transition_ignored` en 0; pago y cobro sin cambios; 1 correo
   `alert:flow_invalid:$ev` (`template = 'alert_payment'`, `to_kind = 'admin'`, `sent`); `errores_wf` sin cambios.
5. `95_contrato_flow.bats`, cinco tests al final, cada uno con su comentario `# Ref: …01-flow-procesar.json` y una sola
   línea de cuerpo (esas son las cinco llamadas del punto 1):
   - `contrato flow: getStatus sin estado (status ausente) → rechazo por respuesta inválida, auditoría y alerta` → `  respuesta_invalida '"sin_status":true'`
   - `contrato flow: getStatus con estado nulo → rechazo por respuesta inválida, auditoría y alerta` → `  respuesta_invalida '"status_crudo":null'`
   - `contrato flow: flowOrder decimal (123.5) → rechazo por respuesta inválida, sin error del workflow` → `  respuesta_invalida '"flowOrder_crudo":123.5'`
   - `contrato flow: flowOrder como texto no numérico → rechazo por respuesta inválida, sin error del workflow` → `  respuesta_invalida '"flowOrder_crudo":"abc"'`
   - `contrato flow: flowOrder nulo → rechazo por respuesta inválida, sin error del workflow` → `  respuesta_invalida '"flowOrder_crudo":null'`
6. `stub.py`, `/_control/flow/pay`: `flowOrder_crudo` se guarda en `o["flowOrder_crudo"]` (no toca `o["flowOrder"]`,
   que usan `extra_token` y la deduplicación) y `sin_status: true` en `o["sin_status"]`. En `getStatus`:
   `"flowOrder": o.get("flowOrder_crudo", o["flowOrder"])`, y si `o.get("sin_status")` se quita la clave `status` del
   cuerpo. Con comentario como los de `status_crudo`.

Rojo: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 1 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/contrato-flow-pago.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "contrato flow pago: los hallazgos corregidos están en la suite obligatoria y la carrera queda aparte, sin sleep|contrato flow pago: respuesta inválida → rechazo con motivo propio, auditoría y alerta, sin pasar por «Clave canónica»|contrato flow pago: «¿Respuesta de Flow válida?» exige flowOrder entero exacto, status presente y commerceOrder|"'`.

Implementación: en el JSON, nodo IF nuevo «¿Respuesta de Flow válida?» (mismo formato que «¿Flow reconoce el token?»,
id uuid nuevo) con condición
`={{ ((typeof $json.body?.flowOrder === 'number' && Number.isSafeInteger($json.body.flowOrder) && $json.body.flowOrder > 0) || (typeof $json.body?.flowOrder === 'string' && /^[1-9][0-9]{0,15}$/.test($json.body.flowOrder))) && $json.body?.status !== null && $json.body?.status !== undefined && $json.body?.status !== '' && typeof $json.body?.commerceOrder === 'string' && $json.body.commerceOrder !== '' }}`;
«¿Flow reconoce el token?» pasa a `={{ $json.ok === true }}`; nodos «Rechazar respuesta de Flow» (postgres, credencial
`pg-registry-writer`, patrón de «Rechazar evento»: `UPDATE webhook_events SET status = 'rejected', processed_at = now(), last_error = 'respuesta de Flow inválida' WHERE id = $1::bigint`
+ `audit_log` `flow.invalid_response` sobre `webhook_event`, `RETURNING` el id del evento como `event_id`),
«Alerta respuesta de Flow» (set, patrón de «Alerta de pago»: `tenant_id: null`, `idempotency_key: 'alert:flow_invalid:' + event_id`)
y «Avisar respuesta de Flow» (copia de «Avisar al admin»). Conexiones como en el test 3.

Verde (las tres, código 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 1 'jq empty n8n/workflows/01-flow-procesar.json && python3 -I -m py_compile tests/n8n/stub/stub.py && bash -n tests/n8n/contrato_flow.bash && shellcheck -x tests/n8n/contrato_flow.bash'`
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 1 'o="$(env LC_ALL=C bats tests/estaticos/contrato-flow-pago.bats tests/estaticos/n8n.bats tests/estaticos/lease-y-eventos.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip"'`
3. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 1 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "n8n/workflows/01-flow-procesar.json tests/estaticos/contrato-flow-pago.bats tests/n8n/95_contrato_flow.bats tests/n8n/contrato_flow.bash tests/n8n/stub/stub.py " && test "$(grep -c "^@test \"contrato flow: " tests/n8n/95_contrato_flow.bats)" = 23'` (después del commit).

Commit: `fix(pagos): 01-flow-procesar rechaza con alerta un getStatus sin estado o con flowOrder no entero antes de la clave canónica`.

## Tarea 2: la compuerta del job de contenedores exige plan TAP, nombres exactos y el código de salida

Archivos: `tests/n8n/verificar_tap.sh` (nuevo, 0755), `tests/estaticos/verificar-tap.bats` (nuevo),
`tests/estaticos/ci-n8n.bats`, `.github/workflows/ci.yml`.

Tests primero:
1. `verificar-tap.bats` (cabecera como `ci-n8n.bats`): helper que arma los esperados desde las fuentes
   (`sed -n 's/^@test "\(.*\)" {$/\1/p' tests/n8n/*.bats | sed 's/\\"/"/g' | grep -E "$BATS_FILTRO" | LC_ALL=C sort`,
   con `BATS_FILTRO` igual al de `ci.yml`) y un TAP `1..N` + `ok i <nombre>`. Tests:
   - `verificar tap: la suite filtrada completa con su plan da 0` (y el script es ejecutable)
   - `verificar tap: sin línea de plan o con dos planes da 1`
   - `verificar tap: solo los 23 del contrato con plan 1..23 da 1`
   - `verificar tap: un nombre cambiado o repetido en lugar de otro da 1`
   - `verificar tap: índices fuera de orden o repetidos da 1` (nombres correctos, índices `1 3 2 …` y `1 1 3 …`)
   - `verificar tap: un not ok o un skip da 1`
   - `verificar tap: sin BATS_FILTRO da 2`
2. `ci-n8n.bats`, test «ci n8n: checkout sin credenciales persistidas, fixture comprobada y correr.sh…»: la línea del
   `= 18` se reemplaza por: el `run` del paso de `correr.sh` contiene `tests/n8n/correr.sh >"$RUNNER_TEMP/n8n.tap" || rc=$?`,
   `test "$rc" = 0` y `tests/n8n/verificar_tap.sh "$RUNNER_TEMP/n8n.tap"`, y no contiene `= 18` ni `| tee`.

Rojo: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 2 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/verificar-tap.bats tests/estaticos/ci-n8n.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "ci n8n: checkout sin credenciales persistidas, fixture comprobada y correr.sh con el filtro del contrato y la regresión|verificar tap: la suite filtrada completa con su plan da 0|verificar tap: sin BATS_FILTRO da 2|verificar tap: sin línea de plan o con dos planes da 1|verificar tap: solo los 23 del contrato con plan 1..23 da 1|verificar tap: un nombre cambiado o repetido en lugar de otro da 1|verificar tap: un not ok o un skip da 1|verificar tap: índices fuera de orden o repetidos da 1|"'`.

Implementación: `verificar_tap.sh <tap>` (`set -euo pipefail`, `LC_ALL=C`; sin `BATS_FILTRO` → 2): misma extracción de
esperados que el test; exige exactamente una línea de plan y que sea `1..N` con N = número de esperados; ningún
`^not ok`; ningún `# skip` (sin distinguir mayúsculas); los índices de las líneas `ok` son exactamente `1, 2, …, N`
en orden; `sed -n 's/^ok [0-9][0-9]* //p' | sort` idéntico a los esperados; cada fallo imprime el motivo y sale 1. En `ci.yml`, el `run` del paso pasa a:
`set -uo pipefail` / `rc=0` / `tests/n8n/correr.sh >"$RUNNER_TEMP/n8n.tap" || rc=$?` / `cat "$RUNNER_TEMP/n8n.tap"` /
`test "$rc" = 0` / `tests/n8n/verificar_tap.sh "$RUNNER_TEMP/n8n.tap"` (env del paso sin cambios).

Verde (código 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 2 'o="$(env LC_ALL=C bats tests/estaticos/verificar-tap.bats tests/estaticos/ci-n8n.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && shellcheck -x tests/n8n/verificar_tap.sh && actionlint .github/workflows/ci.yml'`
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 2 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/estaticos/ci-n8n.bats tests/estaticos/verificar-tap.bats tests/n8n/verificar_tap.sh " && test "$(git ls-tree HEAD tests/n8n/verificar_tap.sh | cut -c1-6)" = 100755'`

Commit: `ci: el job de contenedores exige el plan TAP, los nombres exactos de la suite y el código de salida de bats`.

## Tarea 3: el arnés comprueba la fixture antes de tocar docker o migrar (orden real)

Archivo: `tests/estaticos/fixture-registro.bats`. El test «fixture registro: el arnés la usa por defecto y comprueba
SHA256SUMS antes de migrar» conserva su primer `grep -qF 'REGISTRO=…'` y su conteo, y reemplaza el
`grep -qF 'sha256sum …'` por esta prueba funcional (renombrar a
`fixture registro: el arnés la usa por defecto y aborta por SHA256SUMS antes de llamar a docker o a migrar`):

```bash
  local f="$BATS_TEST_TMPDIR/registro" b="$BATS_TEST_TMPDIR/bin" log="$BATS_TEST_TMPDIR/llamadas" c
  cp -a "$F" "$f"; mkdir -p "$b"; : >"$log"
  printf '#!/bin/sh\necho "migrar $*" >>"%s"\n' "$log" >"$f/bin/migrar"   # bin/migrar distinto: no cuadra
  for c in docker openssl; do printf '#!/bin/sh\necho "%s $*" >>"%s"\n' "$c" "$log" >"$b/$c"; chmod +x "$b/$c"; done
  run timeout 300 env PATH="$b:$PATH" HEFESTO_REGISTRO="$f" HF_N8N_RUN="$BATS_TEST_TMPDIR/run" HF_N8N_PREFIJO=hf-n8n-orden "$RAIZ/tests/n8n/harness.sh" arriba
  [ "$status" -eq 1 ]
  [[ "$output" == *"no cuadra con su SHA256SUMS"* ]]
  [ ! -s "$log" ] || { cat "$log"; return 1; }
```

Rojo por mutación (sin dejar cambios): `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 3 --rojo 'git -c core.fsmonitor=false diff --quiet -- tests/n8n/harness.sh || exit 0; t="$(mktemp)"; cp -p tests/n8n/harness.sh "$t"; sed -i 84,89d tests/n8n/harness.sh; env LC_ALL=C bats -f "aborta por SHA256SUMS" tests/estaticos/fixture-registro.bats; r=$?; cp -p "$t" tests/n8n/harness.sh; rm -f "$t"; git -c core.fsmonitor=false diff --quiet -- tests/n8n/harness.sh && test -x tests/n8n/harness.sh || exit 0; exit $r'`
(solo muta si `harness.sh` está igual a HEAD; con el bloque del checksum quitado, el docker falso registra llamadas y
el test falla; luego restaura contenido y modo exactos y, si no quedó igual, sale 0 y el rojo no cuenta).

Verde: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 3 'o="$(env LC_ALL=C bats tests/estaticos/fixture-registro.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && git -c core.fsmonitor=false diff --quiet -- tests/n8n/harness.sh'`
y, tras el commit, `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 3 'test "$(git diff --name-only HEAD~1 HEAD)" = tests/estaticos/fixture-registro.bats'`.

Commit: `test(n8n): el arnés prueba con docker falso que la fixture se comprueba antes de cualquier llamada a docker o a migrar`.

## Tarea 4: la comparación con el origen compara también los modos de archivo

Archivos: `tests/estaticos/fixture-registro.bats`, `tests/n8n/fixture_registro.sh`.

Test nuevo `fixture registro: el script de comparación da 1 si el modo de un archivo difiere del origen`: arma el
origen como el test vecino (`cp -a`, `git init`, y `git -C "$o" config core.fileMode true` ANTES de cada `git add`) con `chmod -x bin/migrar` →
`status` 1 y salida con `modo distinto: bin/migrar`; luego restaura `+x`, `chmod +x` a la primera migración
(`LC_ALL=C sort`), commit → `status` 1 y `modo distinto: migraciones/<esa>`. El test vecino (origen igual → 0) sigue
igual.

Rojo: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 4 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/fixture-registro.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "fixture registro: el script de comparación da 1 si el modo de un archivo difiere del origen|"'`.

Implementación: dentro del bucle de `SHA256SUMS`, `modo_origen` = primer campo de
`git -C "$HEFESTO_REGISTRO" ls-tree "$ref" -- "$ruta"`; `modo_fixture` = `100755` si `[[ -x "$FIXTURE/$ruta" ]]`, si
no `100644`; si difieren, `printf 'modo distinto: %s (origen %s, fixture %s)\n'` y `diferencias=1`.

Verde: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 4 'o="$(env LC_ALL=C bats tests/estaticos/fixture-registro.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && shellcheck -x tests/n8n/fixture_registro.sh'`
y, tras el commit, `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 4 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/estaticos/fixture-registro.bats tests/n8n/fixture_registro.sh "'`.

Commit: `fix(n8n): la fixture de hefesto-registro se compara con el origen también por modo de archivo`.

## Tarea 5: sin espera fija en el contrato de Flow

Archivos: `tests/estaticos/contrato-flow-pago.bats`, `tests/n8n/95_contrato_flow.bats`, `tests/n8n/contrato_flow.bash`.

Test nuevo `contrato flow pago: la suite obligatoria no duerme a ciegas: sondea hasta que n8n no tenga ejecuciones abiertas`:
`grep -cE '(^|[^_[:alnum:]])sleep[[:space:]]' tests/n8n/95_contrato_flow.bats` = 0;
`grep -c 'esperar_n8n_quieto' tests/n8n/95_contrato_flow.bats` = 1; `contrato_flow.bash` define `esperar_n8n_quieto()` y
contiene `execution_entity` y `status IN ('new', 'running', 'waiting')`.

Test nuevo `contrato flow pago: esperar_n8n_quieto vuelve al llegar a 0, no toma un error de psql como 0 y falla al agotar el tope`:
`source tests/n8n/contrato_flow.bash` con `HF_PG=pg-falso` y un `docker` falso en `PATH` que en cada llamada consume
la siguiente línea de un archivo de respuestas (`ERR` → sale 1 sin imprimir; otro valor → lo imprime) y anota la
llamada. Casos: `2`,`2`,`0` con tope 5 → `status` 0 y 3 llamadas; `ERR` ×3 con tope 3 → `status` 1; `1` ×3 con tope 3 →
`status` 1 y salida con `ejecuciones abiertas`.

Rojo: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 5 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/contrato-flow-pago.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "contrato flow pago: esperar_n8n_quieto vuelve al llegar a 0, no toma un error de psql como 0 y falla al agotar el tope|contrato flow pago: la suite obligatoria no duerme a ciegas: sondea hasta que n8n no tenga ejecuciones abiertas|"'`.

Implementación: `esperar_n8n_quieto [segundos=40]` sondea cada segundo
`docker exec "$HF_PG" psql -X -tA -U postgres -d n8n -c "SELECT count(*) FROM execution_entity WHERE status IN ('new', 'running', 'waiting')"`
y vuelve 0 solo si la salida es exactamente `0` con código 0; al agotar el tope imprime
`n8n sigue con ejecuciones abiertas` a stderr y sale 1. `95_contrato_flow.bats:82` `sleep 3` → `esperar_n8n_quieto`.
La consulta es global a propósito: el n8n del arnés es desechable y solo corre los workflows del escenario.

Verde: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 5 'o="$(env LC_ALL=C bats tests/estaticos/contrato-flow-pago.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && shellcheck -x tests/n8n/contrato_flow.bash'`
y, tras el commit, `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 5 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/estaticos/contrato-flow-pago.bats tests/n8n/95_contrato_flow.bats tests/n8n/contrato_flow.bash "'`.

Commit: `test(n8n): el contrato de Flow sondea a n8n en vez de dormir tres segundos`.

## Tarea 6: gitleaks del CI verificado por checksum

Archivos: `tests/estaticos/ci-n8n.bats`, `.github/workflows/ci.yml`.

Test nuevo `ci n8n: gitleaks se instala desde un archivo con checksum oficial verificado antes de descomprimir`: en el
paso `Instalar gitleaks`, `env.VERSION` = `8.30.1`, `env.SHA256` =
`551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb`; el `run` contiene `curl -fsSL -o`,
`sha256sum -c -` y `tar -xzf`, la línea de `sha256sum` va antes que la de `tar`, y no contiene `| sudo tar` ni `| tar`.
Mismo artefacto: el `run` tiene exactamente una asignación `a="gitleaks_${VERSION}_linux_x64.tar.gz"`, la URL termina
en `/v${VERSION}/$a"`, y `"$RUNNER_TEMP/$a"` aparece exactamente 3 veces (en `curl -o`, en el `printf` del checksum y en
`tar -xzf`), sin ninguna otra ruta bajo `$RUNNER_TEMP`.

Rojo: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 6 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "ci n8n: gitleaks se instala desde un archivo con checksum oficial verificado antes de descomprimir|"'`.

Implementación: `a="gitleaks_${VERSION}_linux_x64.tar.gz"`; `curl -fsSL -o "$RUNNER_TEMP/$a" …/v${VERSION}/$a`;
`printf '%s  %s\n' "$SHA256" "$RUNNER_TEMP/$a" | sha256sum -c -`; `sudo tar -xzf "$RUNNER_TEMP/$a" -C /usr/local/bin gitleaks`;
`gitleaks version`.

Verde: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 6 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && actionlint .github/workflows/ci.yml'`
y, tras el commit, `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 6 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/estaticos/ci-n8n.bats "'`.

Commit: `ci: gitleaks se verifica con el checksum oficial del release antes de instalarlo`.

## Tarea 7: ningún workflow de pull_request recibe secretos; la fixture se compara bajo el environment e2e-n8n

Archivos: `.github/workflows/ci.yml`, `.github/workflows/fixture-registro.yml` (nuevo), `tests/estaticos/ci-n8n.bats`,
`tests/estaticos/fixture-registro.bats` (solo el comentario de cabecera).

Tests primero (`ci-n8n.bats`, con `FIX="$RAIZ/.github/workflows/fixture-registro.yml"` en `setup`):
1. Reemplaza «ci n8n: el único secreto de ci.yml es el token de lectura de la org…» por
   `ci n8n: ningún workflow que corre en pull_request usa secretos ni clona otros repos`: para cada
   `.github/workflows/*.yml` y `*.yaml` (con `shopt -s nullglob`) cuyo `on` incluya `pull_request`, 0 `secrets.`, 0 `repository:`, 0 `token:`; ningún
   archivo tiene `pull_request_target` ni `HEFESTO_READ_TOKEN`; `ci.yml` ya no tiene el job `fixture-registro-origen`.
2. Reemplaza «ci n8n: la fixture se compara con hefesto-registro en el commit de ORIGEN…» por
   `ci n8n: la fixture se compara con el origen solo a mano o en push a develop o main, bajo el environment e2e-n8n`
   (sobre `yq_py "$FIX"`): claves de `on` = `push,workflow_dispatch`; `on.push.branches` = `develop,main`; un solo job,
   nombre `Fixture hefesto-registro igual al origen`, `runs-on` ubuntu-latest, `timeout-minutes` ≤ 15,
   `environment` = `e2e-n8n`, `permissions` = `{"contents":"read"}` en el job Y a nivel de workflow, sin
   `continue-on-error`; todos los checkout con `persist-credentials: false`; `grep -o 'secrets\.[A-Za-z0-9_]*'` da
   exactamente `secrets.REGISTRO_READ_TOKEN` una vez y está en `with.token` del checkout con
   `repository: Hefesto-spa/hefesto-registro`, `ref` = commit de `ORIGEN`, `path: .origen/hefesto-registro`; ningún
   `env` de paso ni de job contiene `secrets.`; el paso con `tests/n8n/fixture_registro.sh` tiene `run` exactamente
   `tests/n8n/fixture_registro.sh` y `env.HEFESTO_REGISTRO` = `${{ github.workspace }}/.origen/hefesto-registro`.
3. Test de SHAs, renombrado a `ci n8n: toda acción de los workflows está fijada por SHA de 40 hex`: recorre
   `"$CI" "$PEND" "$FIX"`; conteo de `actions/checkout@3d3c42e…` en `ci.yml` `4` → `2`, y `2` en `fixture-registro.yml`.

Rojo: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 7 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "ci n8n: la fixture se compara con el origen solo a mano o en push a develop o main, bajo el environment e2e-n8n|ci n8n: ningún workflow que corre en pull_request usa secretos ni clona otros repos|ci n8n: toda acción de los workflows está fijada por SHA de 40 hex|"'`.

Implementación: quitar de `ci.yml` el job `fixture-registro-origen` y su comentario. `fixture-registro.yml`: `name`,
comentario que explica por qué no corre en `pull_request` (un PR puede editar el workflow y usar el secret),
`on: workflow_dispatch` + `push: branches: [develop, main]`, `permissions: contents: read` (workflow y job), el job con
`environment: e2e-n8n` y los mismos tres pasos del job quitado, cambiando solo
`token: ${{ secrets.REGISTRO_READ_TOKEN }}`. Cabecera de `fixture-registro.bats`: el job vive en
`fixture-registro.yml` bajo el environment `e2e-n8n`.

Verde: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 7 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/fixture-registro.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && actionlint'`
y, tras el commit, `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 7 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml .github/workflows/fixture-registro.yml tests/estaticos/ci-n8n.bats tests/estaticos/fixture-registro.bats "'`.

Commit: `ci: la fixture de hefesto-registro se compara fuera de pull_request, bajo el environment e2e-n8n y con el token de solo hefesto-registro`.

## Verificación final

Las registra el **ARQUITECTO**, no el constructor, desde un shell de fondo SIN tope de tiempo (las de `carga-segura`
pueden esperar cupo de memoria: se espera, no se corta), de a una y en orden. Cada una es
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 final '<cmd>'` → código 0:
1. Precondición (si falla, es **bloqueo**, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
2. `o="$(~/bin/carga-segura r5-estaticos -- env LC_ALL=C bats --recursive $(ls -d tests/* | grep -vE "^tests/n8n(-pendientes)?$"))"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
3. `~/bin/carga-segura r5-lint -- make lint ESTRICTO=1`
4. `~/bin/carga-segura r5-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura r5-upd -- universal-pattern-detector --with-semgrep .`
6. `actionlint && jq empty n8n/workflows/01-flow-procesar.json`
7. `gitleaks git --redact --log-opts="d5e5ced..HEAD" .`
8. `test "$(git rev-list --count 06ebd62..HEAD)" = 7 && git merge-base --is-ancestor d5e5ced HEAD && test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B d5e5ced..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0 && test -z "$(git diff --name-only 06ebd62..HEAD | grep -vxE "n8n/workflows/01-flow-procesar.json|tests/estaticos/(contrato-flow-pago|ci-n8n|fixture-registro|verificar-tap)\.bats|tests/n8n/(95_contrato_flow\.bats|contrato_flow\.bash|stub/stub\.py|verificar_tap\.sh|fixture_registro\.sh)|\.github/workflows/(ci|fixture-registro)\.yml")"`
9. Fixture contra el origen, local y sin secreto en el runner (cuenta personal con lectura de la org):
   `d="$(mktemp -d)"; GH_TOKEN="$(gh auth token --user buguenocesar92)" gh repo clone Hefesto-spa/hefesto-registro "$d/r" -- -q && HEFESTO_REGISTRO="$d/r" tests/n8n/fixture_registro.sh; r=$?; rm -rf "$d"; exit $r`
10. El environment restringe ramas y tiene el secret (solo nombres, nunca valores):
   `export GH_TOKEN="$(gh auth token --user buguenocesar92)"; e=repos/Hefesto-spa/hefesto-bundle/environments/e2e-n8n; test "$(gh api $e -q .deployment_branch_policy.custom_branch_policies)" = true && test "$(gh api $e/deployment-branch-policies -q ".branch_policies[].name" | LC_ALL=C sort | tr "\n" " ")" = "develop main " && test "$(gh api $e/secrets -q ".secrets[].name" | grep -cx REGISTRO_READ_TOKEN)" = 1`

Remoto (lo registra el ARQUITECTO tras el push), con `GH_TOKEN` en línea; los bats de contenedores (incluidos los cinco
nuevos de la Tarea 1 y la compuerta TAP) solo se prueban aquí:

```
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r5 final 'gh pr checks 11 -R Hefesto-spa/hefesto-bundle --watch --interval 300 && test "$(gh pr view 11 -R Hefesto-spa/hefesto-bundle --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks 11 -R Hefesto-spa/hefesto-bundle --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
```

(«Fixture hefesto-registro igual al origen» deja de ser check del PR por decisión del coordinador; su equivalente
previo al merge es la final 9.)

## Respuesta a la crítica de Codex (4-dic)

1. `$S` sin definir: incorporada; todo comando lleva `S=…;` en la misma línea.
2. Herramientas opcionales: incorporada; final 1 es precondición y su fallo es bloqueo, nunca verde.
3. Token expuesto a código del PR: incorporada (Tarea 7) con la alternativa environment; el script del commit base no es salida limpia (Diagnóstico).
4. gitleaks sin checksum: incorporada (Tarea 6), checksum oficial del release cruzado con el digest de la API.
5. flowOrder no entero: incorporada (Tarea 1), rechazo con alerta antes de los casts.
6. Estado ausente o nulo: incorporada (Tarea 1), rechazado antes de «Clave canónica»; `external_event_id` nunca NULL.
7. Espera fija: incorporada (Tarea 5), sondeo de ejecuciones abiertas de n8n con tope.
8. Orden del arnés: incorporada (Tarea 3), prueba funcional con docker falso y rojo por mutación.
9. Modos de archivo: incorporada (Tarea 4), `git ls-tree` y casos de cambio de permisos.
10. TAP incompleto: incorporada (Tarea 2); el plan exigido es `1..N` de la suite filtrada (hoy 56 + 5 = 61, de ellos 23 del contrato), no `1..18`, porque el filtro también corre la regresión.

Segunda pasada (critica-codex-20261204-r2.md):
1. Alcance post-commit sin comando: incorporada (Tareas 4-7 con comando y salida exacta).
2. Índices TAP: incorporada (Tarea 2, índices `1..N` en orden y caso propio).
3. Sondeo sin prueba funcional: incorporada la prueba con docker falso (2→0, error, tope); rechazado acotar a la ejecución del escenario: el n8n del arnés es desechable y no hay id de ejecución a mano.
4. Checksum y artefacto distintos: incorporada (Tarea 6, mismo `"$RUNNER_TEMP/$a"` en las tres líneas).
5. `core.fileMode`: incorporada (config antes de cada `git add`).
6. `.yaml`: incorporada (recorre `*.yml` y `*.yaml`; `actionlint` sin argumentos).
7. Protección del environment: incorporada (final 10 con `gh api`); revisores no se exigen: `e2e-n8n` protege por rama, como decidió César.
8. Alcance real de `REGISTRO_READ_TOKEN`: rechazada aquí; no se puede verificar sin el valor y es provisión de César (riesgo escalado, sigue en Fuera de alcance).
9. Permisos de job: incorporada (workflow y job).
10. `<R(...)>` no ejecutable: incorporada (rojos literales con nombres exactos).
11. Mutación que pisa cambios: incorporada (muta solo si está igual a HEAD y restaura contenido y modo con `cp -p`).

## Fuera de alcance

- Ejecutar `fixture-registro.yml` en `develop` tras el merge, revocar o acotar el secret de org `HEFESTO_READ_TOKEN`
  (queda sin uso) y el alcance real de `REGISTRO_READ_TOKEN`: decisiones de César.
- La carrera en «Clave canónica» (`tests/n8n-pendientes/95_contrato_flow_carrera.bats`), Dependabot y la integración
  con los commits nuevos de `origin/develop` (`060a4dd`): no se tocan aquí.

PLAN_LISTO
