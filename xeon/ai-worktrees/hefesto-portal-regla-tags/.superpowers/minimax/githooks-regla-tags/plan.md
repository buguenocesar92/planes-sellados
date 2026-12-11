# Plan: strix-guard V2 + pin y regla de tags en `.githooks/pre-push` (hefesto-portal)

Objetivo: (1) hefesto-portal recupera en develop el gate strix-guard V2 con su pin, igual que los otros repos Hefesto;
(2) el pre-push rechaza todo push a `refs/tags/*` (creación, actualización o borrado) salvo `HUMAN_OVERRIDE=1`. Los tags
los empuja César, uno por uno. Coordinado con dev-cc el 2026-12-01: sin choque en `.githooks/` (sus carriles: app/, config/, lang/, resources/, tests/Feature/, frontend-astro/). Ojo: este plan cambia `tests/Feature/HookPrePushTest.php`; si dev-cc lo toca, se rebasa sobre develop antes del PR.

## Diagnóstico

- `core.hooksPath=.githooks`. En origin/develop `.githooks/pre-push` (90 líneas, sha256 77546ad0…) es solo el hook de
  bloqueo de main + suite: **no hay escáner de secretos ni pin** (`.githooks/strix-guard.sha256` no existe). El checkout
  local en otra rama sí tiene el V2, por eso el inventario lo mostraba activo.
- El V2 se intentó dos veces y nunca entró: PR #10 (`feature/strix-guard-wrapper-v2-hefesto-portal`) y PR #15
  (`fix/strix-gate-rango-20261031`), ambos CLOSED sin fusionar. No se reabren: sus ramas están viejas respecto a
  develop; se replica el estado actual de recordatorios, que es del mismo scaffold.
- Referencia exacta (recordatorios, origin/develop): `.githooks/pre-push` = wrapper V2 (sha256 79f51c5d…, el mismo de
  acceso/candados/mfa/ui/cotizador/scaffold/calify); `.githooks/pre-push.xeon-strix-original` sha256 77546ad0… =
  **byte a byte el `pre-push` actual de portal**; `tests/Feature/HookPrePushTest.php` ya adaptado al wrapper (le da al
  escenario un escáner sintético y su pin). El `HookPrePushTest.php` de portal es la versión previa al wrapper y
  fallaría con el V2 (258 líneas de diff con recordatorios).
- El wrapper pasa las refs al hook previo por stdin (`printf '%s\n' "$updates" | "$original"`), así que el hook previo
  no cambia: solo se renombra.
- Pin: valor vigente = `sha256sum ~/Dev/scripts/strix-guard/strix-guard` (hoy `da34f9b8…`, el mismo que pinean los
  demás repos). Leerlo en el momento; nunca escribirlo de memoria.

## Crítica del plan (Copilot, zona sensible: hooks) — 2026-12-01

Veredicto de la primera pasada: `CRITICA: OBJECIONES`. Resolución:
1. «Referencias no verificables con los adjuntos»: el crítico recibió solo extractos. Las rutas (`.githooks/pre-push`,
   `CHANGELOG.md`, `tests/`, `verificar.sh`, `red-team-fuzzer`, `universal-pattern-detector`) existen y se comprobaron en
   el worktree; `$S` = `~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Sin cambio.
2. «Los tests no prueban que git ejecute el hook»: **aceptada**. Se agrega el test 8 de integración: `git push` real a un
   remoto bare con `core.hooksPath=.githooks`; la rama pasa y el tag se rechaza y no llega al remoto.
3. «`make hooks` reemplaza un hooksPath previo» (solo calify): es intencional. La política del repo es `.githooks` y
   `composer.json` ya lo fija igual. Sin cambio.
4. «`HUMAN_OVERRIDE` no acredita autorización»: correcto, y se deja escrito: el hook es una salvaguarda local contra
   pushes por error de agentes, no un control de autorización (`--no-verify` lo salta, como dice AI_GITFLOW_RULES.md).
   Proteger tags en el servidor no está disponible en repos privados de cuentas Free (lo documenta el propio hook
   previo); queda fuera de alcance.
5. «Lotes de tags con override»: el override es una decisión de César y no se limita aquí. Fuera de alcance.

Segunda pasada (`CRITICA: OBJECIONES`): se explicita el orden rojo→bloque→verde, se agrega la comprobación de que el diff
del hook solo inserta líneas, y se aclara: «uno por uno» es la práctica de César, **no** algo que el hook garantice; el hook
no acredita identidad ni publicación individual. `pre-push.xeon-original` sí existe en el repo (no iba en los adjuntos) y
las líneas 432-449 de setup-ai-gitflow.sh se comprobaron en el archivo.

Tercera pasada (`CRITICA: OBJECIONES`): se agrega el test de actualización de un tag existente sin override (9 casos),
el test de integración comprueba que la rama llegó al remoto con su SHA, y la comprobación del diff exige un solo bloque
de 20 líneas agregadas y ninguna borrada.

Cuarta pasada (`CRITICA: OBJECIONES`): (a) «el bloque tiene 18 líneas, no 19»: **rechazada con evidencia**: el bloque de
abajo tiene 19 líneas (`awk` del bloque | `wc -l` = 19: 5 de comentario, `if`, `# shellcheck`, `while`, `[[`, `case`,
`refs/tags/*)`, `printf`, `echo`, `exit 1 ;;`, `esac`, `done`, `else`, `echo AVISO`, `fi`), y la comprobación de 20 líneas
agregadas (19 + la línea en blanco final) se ejecutó en una copia desechable con salida 0. (b) `CHANGELOG.md`: si bajo
«Sin publicar» hay un marcador como «(nada todavía)», se reemplaza; si ya existe un `### Seguridad` ahí, el ítem va
debajo de ese encabezado sin repetirlo.

Quinta pasada (`CRITICA: OBJECIONES`): se ubica la inserción por texto y no por número de línea; se agrega en la fase roja
una corrida filtrada del caso de rama, que debe pasar (el rojo es por la regla, no por bats roto). Rechazada: cambiar el aviso
`AVISO: HUMAN_OVERRIDE=1; politica local de ramas omitida.` por otro texto; dev-8a fijó que ese aviso queda literal de
setup-ai-gitflow.sh (solo se cambió la frase del rechazo).

**Crítica cerrada en la pasada 6** (regla del coordinador: máximo seis pasadas). Resultado: portal `SIN_OBJECIONES`;
calify repitió el conteo de 18 líneas, ya rechazado con evidencia (ver «Cuarta pasada»; `cat -n` del bloque numera 19
líneas); acceso objetó que el `pre-push` adjunto era el hook de ramas y suite, lo que es falso: el adjunto
`githooks-pre-push` empieza con `# STRIX_GUARD_HOOK_V2` y su sha256 es 79f51c5d…, el wrapper que describe el plan, así
que sus dos puntos (estructura y aserción `strix secreto` del test de integración) no aplican; el test de integración
pasó en una copia desechable. Objeciones restantes rechazadas con evidencia.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una guarda de diez líneas en un hook de shell; un único caso,
  sin acoplamiento que desacoplar.

## Tarea 1: gate strix-guard V2 con pin (paridad con recordatorios)

Archivos exactos (R = `~/Dev/personal/recordatorios`, ref fija `5173f992f122c90d55d1e523be376083f5b89541` = su origin/develop
al 2026-12-01; usar ese SHA en todos los `git show`, no `origin/develop`):
0. `.githooks/pre-push.xeon-strix-original` **no existe** en develop de portal (develop tiene solo `commit-msg`,
   `pre-commit` y `pre-push`); si existiera, parar y escribir `bloqueo.md`.
1. `git mv .githooks/pre-push .githooks/pre-push.xeon-strix-original` y comprobar que su sha256 es `77546ad0…`
   (igual a `git -C R show 5173f992f122c90d55d1e523be376083f5b89541:.githooks/pre-push.xeon-strix-original`).
2. `.githooks/pre-push` = `git -C R show 5173f992f122c90d55d1e523be376083f5b89541:.githooks/pre-push`, modo 755.
3. `.githooks/strix-guard.sha256` = una sola línea de 64 caracteres hex (más salto de línea final) con `sha256sum ~/Dev/scripts/strix-guard/strix-guard | cut -d' ' -f1`;
   debe ser igual a `git -C R show 5173f992f122c90d55d1e523be376083f5b89541:.githooks/strix-guard.sha256`. Si no coincide, **parar** y escribir
   `bloqueo.md` (el escáner cambió: el pin se actualiza primero en todos los repos, no aquí).
4. `tests/Feature/HookPrePushTest.php` = `git -C R show 5173f992f122c90d55d1e523be376083f5b89541:tests/Feature/HookPrePushTest.php`.
5. `CHANGELOG.md`: bajo el encabezado «Sin publicar» que ya existe, `### Seguridad` con
   `- El pre-push vuelve a pasar por el escáner de secretos strix-guard (wrapper V2 con pin), como en los demás repos.`

Verificación:
- `bash $S/verificar.sh githooks-regla-tags 1 'cmp .githooks/pre-push.xeon-strix-original <(git -C ~/Dev/personal/recordatorios show 5173f992f122c90d55d1e523be376083f5b89541:.githooks/pre-push.xeon-strix-original)'` → 0.
- `bash $S/verificar.sh githooks-regla-tags 1 'cmp .githooks/pre-push <(git -C ~/Dev/personal/recordatorios show 5173f992f122c90d55d1e523be376083f5b89541:.githooks/pre-push)'` → 0.
- `bash $S/verificar.sh githooks-regla-tags 1 'test "$(tr -d "[:space:]" < .githooks/strix-guard.sha256)" = "$(sha256sum ~/Dev/scripts/strix-guard/strix-guard | cut -d" " -f1)"'` → 0.
- `tests/Feature/HookPrePushTest.php` (Pest) **no se corre en local**: el motor de pruebas de este plan es bats; lo corre el CI del PR
  (`ubuntu-latest`, con bash, git y make). No `composer install` ni `vendor/`.
- `bash $S/verificar.sh githooks-regla-tags 1 'shellcheck -x .githooks/pre-push .githooks/pre-push.xeon-strix-original'` → 0.

Criterios: los tres archivos de `.githooks` son byte a byte los de recordatorios (más el pin vigente); el hook previo
solo se renombra; commit
`git -c core.fsmonitor=false commit --only -- .githooks/pre-push .githooks/pre-push.xeon-strix-original .githooks/strix-guard.sha256 tests/Feature/HookPrePushTest.php CHANGELOG.md`.

## Tarea 2: test bats de la regla (rojo) y la regla en el hook

Orden obligatorio: (a) crear el test y registrar el rojo con `verificar.sh … --rojo`; (b) recién entonces insertar el
bloque en el hook; (c) registrar el verde, shellcheck y las comprobaciones de diff.

Archivos exactos:
- requiere la Tarea 1 hecha: `.githooks/pre-push` ya es el wrapper V2 (sha256 79f51c5d…), así que las líneas citadas son las de acceso;
- crear `tests/githooks/pre-push-tags.bats` con el contenido de abajo, **literal** (no se cambia ni una aserción);
- editar `.githooks/pre-push`: insertar el bloque de abajo justo después de la línea en blanco que sigue al `fi` del chequeo de `updates`
  (hoy la línea 18; ubicar por el texto, no por el número), seguido de una línea en blanco, antes de la
  sección `# --- 2) hook previo del repo`.
- `CHANGELOG.md`: debajo de la sección `### Seguridad` que creó la Tarea 1, agregar solo el ítem `- El pre-push versionado rechaza el push de tags (\`refs/tags/*\`, también el borrado)
  salvo \`HUMAN_OVERRIDE=1\`: los tags los publica César a mano.`

Bloque exacto para `.githooks/pre-push`:

```bash
# --- 1b) tags: solo los publica una persona -----------------------------------
# Misma variable y condicion que el pre-push de ~/Dev/scripts/setup-ai-gitflow.sh
# (XEON_AI_GITFLOW_MANAGED_V2), que con core.hooksPath=.githooks no corre. Va
# antes del hook previo y del escaneo para no correr la suite en vano, y valida
# remote_ref porque en un borrado local_ref es "(delete)" y local_sha va en ceros.
if [[ ${HUMAN_OVERRIDE:-0} != 1 ]]; then
  # shellcheck disable=SC2034  # local_ref, local_sha y remote_sha consumen la linea de git; decide remote_ref.
  while read -r local_ref local_sha remote_ref remote_sha; do
    [[ -n ${remote_ref:-} ]] || continue
    case "$remote_ref" in
      refs/tags/*)
        printf '❌ [BLOQUEO XEON]: Push a %s bloqueado. Los tags los empuja César, uno por uno (HUMAN_OVERRIDE=1 solo con su orden).\n' "$remote_ref" >&2
        echo 'Excepcion humana explicita: HUMAN_OVERRIDE=1 git push.' >&2
        exit 1 ;;
    esac
  done <<< "$updates"
else
  echo 'AVISO: HUMAN_OVERRIDE=1; politica local de ramas omitida.' >&2
fi
```

Test completo (`tests/githooks/pre-push-tags.bats`):

```bash
#!/usr/bin/env bats
# .githooks/pre-push: los tags (refs/tags/*) solo se empujan con HUMAN_OVERRIDE=1.
# El hook previo (suite) y el escaner strix-guard se reemplazan por stubs que
# registran su llamada en $STUB_LOG: el test nunca corre la suite real.
bats_require_minimum_version 1.5.0

RAIZ="$(cd "$(dirname "$BATS_TEST_FILENAME")/../.." && pwd)"
SHA_A=1111111111111111111111111111111111111111
SHA_B=2222222222222222222222222222222222222222
CEROS=0000000000000000000000000000000000000000

setup() {
  unset HUMAN_OVERRIDE STRIX_GUARD_HOOK_ACTIVADO STRIX_GUARD_MOTIVO SKIP_PREPUSH_TESTS
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"; : > "$STUB_LOG"

  H="$BATS_TEST_TMPDIR/hooks"; mkdir -p "$H"
  cp "$RAIZ/.githooks/pre-push" "$H/pre-push"; chmod +x "$H/pre-push"
  HOOK="$H/pre-push"
  cat > "$H/pre-push.xeon-strix-original" <<'EOF'
#!/usr/bin/env bash
cat > /dev/null
echo "suite $*" >> "$STUB_LOG"
EOF
  chmod +x "$H/pre-push.xeon-strix-original"

  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
  cat > "$B/strix-guard" <<'EOF'
#!/usr/bin/env bash
echo "strix $*" >> "$STUB_LOG"
EOF
  chmod +x "$B/strix-guard"
  export STRIX_GUARD_BIN="$B/strix-guard"
  sha256sum "$B/strix-guard" | cut -d' ' -f1 > "$BATS_TEST_TMPDIR/pin.sha256"
  export STRIX_GUARD_PIN="$BATS_TEST_TMPDIR/pin.sha256"

  R="$BATS_TEST_TMPDIR/repo"
  git init -q "$R"
  git -C "$R" remote add origin "https://example.invalid/repo.git"
  cd "$R" || return 1
}

no_llamo_nada() {
  if [ -s "$STUB_LOG" ]; then echo "se llamo a: $(cat "$STUB_LOG")"; return 1; fi
}

@test "una rama feature pasa y corre la suite y el escaner" {
  run --separate-stderr "$HOOK" origin https://example.invalid/repo.git \
    <<< "refs/heads/feature/x $SHA_A refs/heads/feature/x $SHA_B"
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  grep -q '^suite ' "$STUB_LOG"
  grep -q "^strix secreto $SHA_B..$SHA_A " "$STUB_LOG"
}

@test "un tag sin override sale 1 con el mensaje literal y no corre ni suite ni escaner" {
  run --separate-stderr "$HOOK" origin https://example.invalid/repo.git \
    <<< "refs/tags/v0.2.0 $SHA_A refs/tags/v0.2.0 $CEROS"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"❌ [BLOQUEO XEON]: Push a refs/tags/v0.2.0 bloqueado."* ]]
  [[ "$stderr" == *"Los tags los empuja César, uno por uno (HUMAN_OVERRIDE=1 solo con su orden)."* ]]
  [[ "$stderr" == *"Excepcion humana explicita: HUMAN_OVERRIDE=1 git push."* ]]
  no_llamo_nada
}

@test "actualizar un tag que ya existe en el remoto sin override tambien se rechaza" {
  run --separate-stderr "$HOOK" origin https://example.invalid/repo.git \
    <<< "refs/tags/v0.2.0 $SHA_A refs/tags/v0.2.0 $SHA_B"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"Push a refs/tags/v0.2.0 bloqueado."* ]]
  no_llamo_nada
}

@test "un tag con HUMAN_OVERRIDE=1 pasa, avisa y sigue escaneando" {
  HUMAN_OVERRIDE=1 run --separate-stderr "$HOOK" origin https://example.invalid/repo.git \
    <<< "refs/tags/v0.2.0 $SHA_A refs/tags/v0.2.0 $SHA_B"
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [[ "$stderr" == *"AVISO: HUMAN_OVERRIDE=1; politica local de ramas omitida."* ]]
  grep -q '^suite ' "$STUB_LOG"
  grep -q '^strix secreto ' "$STUB_LOG"
}

@test "un push mixto rama mas tag sale 1 por el tag" {
  run --separate-stderr "$HOOK" origin https://example.invalid/repo.git <<EOF
refs/heads/feature/x $SHA_A refs/heads/feature/x $SHA_B
refs/tags/v0.3.0 $SHA_A refs/tags/v0.3.0 $CEROS
EOF
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"Push a refs/tags/v0.3.0 bloqueado."* ]]
  no_llamo_nada
}

@test "el borrado de un tag remoto tambien se rechaza" {
  run --separate-stderr "$HOOK" origin https://example.invalid/repo.git \
    <<< "(delete) $CEROS refs/tags/v0.2.0 $SHA_B"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"Push a refs/tags/v0.2.0 bloqueado."* ]]
  no_llamo_nada
}

@test "HUMAN_OVERRIDE con un valor distinto de 1 no desbloquea" {
  HUMAN_OVERRIDE=yes run --separate-stderr "$HOOK" origin https://example.invalid/repo.git \
    <<< "refs/tags/v0.2.0 $SHA_A refs/tags/v0.2.0 $CEROS"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"Push a refs/tags/v0.2.0 bloqueado."* ]]
}

@test "una rama cuyo nombre contiene tags/ no se confunde con un tag" {
  run --separate-stderr "$HOOK" origin https://example.invalid/repo.git \
    <<< "refs/heads/feature/refs/tags/x $SHA_A refs/heads/feature/refs/tags/x $SHA_B"
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
}

@test "integracion: git push real con core.hooksPath rechaza el tag y deja pasar la rama" {
  mkdir -p "$R/.githooks"
  cp "$H/pre-push" "$H/pre-push.xeon-strix-original" "$R/.githooks/"
  git init -q --bare "$BATS_TEST_TMPDIR/remoto.git"
  git -C "$R" remote set-url origin "$BATS_TEST_TMPDIR/remoto.git"
  git -C "$R" config core.hooksPath .githooks
  git -C "$R" -c user.name=t -c user.email=t@example.invalid commit -q --allow-empty -m base
  git -C "$R" branch -M feature/x
  git -C "$R" tag v9.9.9

  run git -C "$R" push origin feature/x
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -q '^strix secreto ' "$STUB_LOG"
  [ "$(git --git-dir="$BATS_TEST_TMPDIR/remoto.git" rev-parse refs/heads/feature/x)" = "$(git -C "$R" rev-parse HEAD)" ]

  run git -C "$R" push origin refs/tags/v9.9.9
  [ "$status" -ne 0 ]
  [[ "$output" == *"Push a refs/tags/v9.9.9 bloqueado."* ]]
  run git --git-dir="$BATS_TEST_TMPDIR/remoto.git" tag --list
  [ -z "$output" ]
}
```

Verificación (registrar con `verificar.sh`, comandos literales):
- rojo, antes de tocar el hook: `bash $S/verificar.sh githooks-regla-tags 2 --rojo 'bats tests/githooks/pre-push-tags.bats'`
  (falla por los tests de tag: el hook actual deja pasar los tags).
- en la misma fase roja, para probar que el rojo es por la regla y no por bats:
  `bash $S/verificar.sh githooks-regla-tags 2 'bats --filter "una rama feature pasa" tests/githooks/pre-push-tags.bats'` → salida 0.
- verde: `bash $S/verificar.sh githooks-regla-tags 2 'bats tests/githooks/pre-push-tags.bats'` → `9 tests, 0 failures`.
- `bash $S/verificar.sh githooks-regla-tags 2 'shellcheck -x .githooks/pre-push tests/githooks/pre-push-tags.bats'` → salida 0, sin avisos.
- `bash $S/verificar.sh githooks-regla-tags 2 'cmp .githooks/pre-push.xeon-strix-original <(git -C ~/Dev/personal/recordatorios show 5173f992f122c90d55d1e523be376083f5b89541:.githooks/pre-push.xeon-strix-original)'` → salida 0 (hook encadenado intacto; el pin lo comprueba la Tarea 1).
- `bash $S/verificar.sh githooks-regla-tags 2 'd=$(diff <(git -C ~/Dev/personal/recordatorios show 5173f992f122c90d55d1e523be376083f5b89541:.githooks/pre-push) .githooks/pre-push); test "$(grep -c "^<" <<< "$d")" = 0 && test "$(grep -c "^>" <<< "$d")" = 20 && test "$(grep -cE "^[0-9]" <<< "$d")" = 1'` → salida 0
  (frente al wrapper V2 de referencia: un solo bloque de 20 líneas agregadas y ninguna borrada).

Criterios de aceptación:
- los 9 tests en verde y shellcheck limpio;
- el bloque usa exactamente la variable `HUMAN_OVERRIDE`, la condición `${HUMAN_OVERRIDE:-0} != 1` y los tres mensajes
  literales de arriba;
- la regla corre antes de la sección 2 (con un tag rechazado no se llama al hook previo ni al escáner);
- no cambia nada más del hook (diff de `.githooks/pre-push` = solo el bloque insertado).
- commit: `git -c core.fsmonitor=false commit --only -- .githooks/pre-push tests/githooks/pre-push-tags.bats CHANGELOG.md`
  con mensaje en español, sin atribución a IA.

## Tarea final


- `bash $S/verificar.sh githooks-regla-tags final 'bats tests/githooks/pre-push-tags.bats'`
- `bash $S/verificar.sh githooks-regla-tags final 'red-team-fuzzer .'`
- `bash $S/verificar.sh githooks-regla-tags final 'universal-pattern-detector --with-semgrep .'`

## Restricciones del constructor

- Prohibido `docker` (y `docker compose`, `make test`, `make up`/`init`) y cualquier inspección de contenedores o de
  procesos ajenos (`docker inspect`, `ps`/`/proc/<pid>` de otros, `systemctl status` ajeno).
- Prohibido leer el entorno o las credenciales de otros: nada de `env`/`printenv` volcados, `/proc/*/environ`, `.env`,
  `~/.config/*`, llaves o tokens. Solo las variables que el propio test exporta.
- Prohibido editar `verificacion.txt` a mano: se escribe solo con `bash $S/verificar.sh`.
- El motor de pruebas queda fijo: **bats** (más `shellcheck`). No se cambia por otro ni se agregan dependencias.
- Antes de `revisar`, el arquitecto corre
  `grep -nE 'docker|inspect|_PASSWORD'` sobre el diff contra la base, los logs de `.superpowers/minimax/githooks-regla-tags/`
  y `verificacion.txt`; un hallazgo que no sea texto del plan o del hook (p. ej. el comentario de `DC_EXEC_FLAGS` del
  Makefile) frena la revisión.

## Fuera de alcance

- El pin `.githooks/strix-guard.sha256`, el escáner y los hooks encadenados (`pre-push.xeon-*`, `pre-commit`): no se tocan.
- Bloquear otras ramas (develop, main): ya lo hace el hook previo; esta regla es solo de tags.
- CI: no se agrega bats al workflow en este cambio.
- No se crean ni empujan tags; nunca `HUMAN_OVERRIDE=1` para pushes del agente; nunca `--no-verify`.
- Reabrir los PR #10/#15 o tocar ramas de dev-cc.
- No subir el cupo de `carga-segura` (`CARGA_MAX_*`).
- El resto del hook previo (bloqueo de main, suite) y `pre-commit`/`commit-msg`: no se tocan.

PLAN_LISTO
