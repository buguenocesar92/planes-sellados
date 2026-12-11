# Plan: regla de tags en `.githooks/pre-push` (mvp/hefesto-bundle) — rama local, sin develop remoto

Objetivo: el pre-push versionado rechaza todo push cuyo destino sea `refs/tags/*` (creación, actualización o borrado)
salvo `HUMAN_OVERRIDE=1`. Los tags los empuja César, uno por uno. Origen: el tag v0.2.0 de hefesto-laravel-acceso se empujó el 2026-12-01 con un
`git push` normal y no lo frenó nada.

## Diagnóstico

- **Corrección del encargo:** el pre-push de hefesto-bundle **sí está versionado** en origin/main
  (`.githooks/pre-push` = wrapper V2 sha256 79f51c5d…, `pre-push.xeon-strix-original`, `strix-guard.sha256` vigente).
  El checkout principal está en la rama vieja `bugfix/strix-hefesto-bundle-2026-10-20`, donde esos archivos aparecen
  sin seguimiento; por eso el inventario los vio «sin versionar». Revisados: sin secretos ni rutas personales (solo
  comentarios con la palabra «secreto» y `$HOME/Dev/scripts/strix-guard/strix-guard` como ruta por defecto, igual que
  en los demás repos).
- Aquí el hook previo (`pre-push.xeon-strix-original`, sha256 13c95030…) es la plantilla gitflow
  `XEON_AI_GITFLOW_MANAGED_V2`, que **ya rechaza tags** (lista blanca de ramas). Probado el 2026-12-01 con stubs:
  tag y borrado de tag salen 1 con el mensaje viejo, rama feature sale 0. El bloque 1b es por uniformidad: corta antes
  del escaneo y con el mensaje acordado.
- No hay `develop` en GitHub (rama por defecto `main`). Crearla la hace César (el guard la bloquea sin
  HUMAN_OVERRIDE). Esta rama queda **local** hasta entonces: no se empuja ni se abre PR.
- No hay `CHANGELOG.md` en este repo: no se crea.
- `git config core.hooksPath` = `.githooks`: git ejecuta `.githooks/pre-push` y **no** `.git/hooks/`. La regla
  gitflow del Xeon (`~/Dev/scripts/setup-ai-gitflow.sh:432-449`, plantilla `XEON_AI_GITFLOW_MANAGED_V2`) se instala en
  `.git/hooks`, así que aquí nunca corre.
- `.githooks/pre-push:11-17` lee las refs en `updates`. `:19-30` corre el hook previo
  (`pre-push.xeon-strix-original`: bloqueo de main + suite). `:117-136` es el bucle
  `while read -r local_ref local_sha remote_ref remote_sha` del escaneo, que hace `continue` con `local_sha` en ceros
  (`:120`): un borrado de tag nunca llegaría a una regla puesta ahí, y la suite ya habría corrido. Por eso la regla va
  en un bucle propio con la **misma firma de lectura**, justo después de `:17` y antes de la sección 2.
- Lógica a reutilizar literalmente (setup-ai-gitflow.sh:437-449): variable `${HUMAN_OVERRIDE:-0} != 1` (solo el valor
  `1` desbloquea), `[[ -n ${remote_ref:-} ]] || continue`, mensajes
  `❌ [BLOQUEO XEON]: Push a %s bloqueado.` y
  `Excepcion humana explicita: HUMAN_OVERRIDE=1 git push.`, y con override
  `AVISO: HUMAN_OVERRIDE=1; politica local de ramas omitida.`. Se valida `remote_ref` (en un borrado `local_ref` es
  `(delete)`).
- Pin: `.githooks/strix-guard.sha256` fija el SHA256 del binario externo `~/Dev/scripts/strix-guard/strix-guard`, no
  del hook. Editar `pre-push` no lo invalida. **No se toca el pin.** El test usa `STRIX_GUARD_BIN` y
  `STRIX_GUARD_PIN` (`:62`, `:70`) con un escáner falso y un pin temporal.
- `shellcheck -x .githooks/pre-push` hoy sale 0 (línea base).

- Ajuste de dev-8a (2026-12-01): la segunda frase del rechazo de setup-ai-gitflow (`Usa feature/*, bugfix/*, hotfix/* o release/*.`)
  no tiene sentido para un tag; se reemplaza por `Los tags los empuja César, uno por uno (HUMAN_OVERRIDE=1 solo con su orden).`.
  Variable, condición `${HUMAN_OVERRIDE:-0} != 1`, prefijo `❌ [BLOQUEO XEON]: Push a %s bloqueado.`, la línea
  `Excepcion humana explicita: HUMAN_OVERRIDE=1 git push.` y el aviso con override quedan literales.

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

## Tarea 1: test bats de la regla (rojo) y la regla en el hook

Orden obligatorio: (a) crear el test y registrar el rojo con `verificar.sh … --rojo`; (b) recién entonces insertar el
bloque en el hook; (c) registrar el verde, shellcheck y las comprobaciones de diff.

Archivos exactos:
- crear `tests/githooks/pre-push-tags.bats` con el contenido de abajo, **literal** (no se cambia ni una aserción);
- editar `.githooks/pre-push`: insertar el bloque de abajo justo después de la línea en blanco que sigue al `fi` del chequeo de `updates`
  (hoy la línea 18; ubicar por el texto, no por el número), seguido de una línea en blanco, antes de la
  sección `# --- 2) hook previo del repo`.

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
- rojo, antes de tocar el hook: `bash $S/verificar.sh githooks-regla-tags 1 --rojo 'bats tests/githooks/pre-push-tags.bats'`
  (falla por los tests de tag: el hook actual deja pasar los tags).
- en la misma fase roja, para probar que el rojo es por la regla y no por bats:
  `bash $S/verificar.sh githooks-regla-tags 1 'bats --filter "una rama feature pasa" tests/githooks/pre-push-tags.bats'` → salida 0.
- verde: `bash $S/verificar.sh githooks-regla-tags 1 'bats tests/githooks/pre-push-tags.bats'` → `9 tests, 0 failures`.
- `bash $S/verificar.sh githooks-regla-tags 1 'shellcheck -x .githooks/pre-push tests/githooks/pre-push-tags.bats'` → salida 0, sin avisos.
- `bash $S/verificar.sh githooks-regla-tags 1 'git diff --exit-code origin/main -- .githooks/strix-guard.sha256 .githooks/pre-push.xeon-strix-original .githooks/pre-push.xeon-original .githooks/pre-commit'` → salida 0 (pin y hooks encadenados intactos).
- `bash $S/verificar.sh githooks-regla-tags 1 'test "$(git diff --numstat origin/main -- .githooks/pre-push)" = "$(printf "20\t0\t.githooks/pre-push")" && test "$(git diff -U0 origin/main -- .githooks/pre-push | grep -c "^@@")" = 1'` → salida 0
  (un solo bloque contiguo de 20 líneas agregadas, el bloque de 19 más la línea en blanco, y ninguna borrada).

Criterios de aceptación:
- los 9 tests en verde y shellcheck limpio;
- el bloque usa exactamente la variable `HUMAN_OVERRIDE`, la condición `${HUMAN_OVERRIDE:-0} != 1` y los tres mensajes
  literales de arriba;
- la regla corre antes de la sección 2 (con un tag rechazado no se llama al hook previo ni al escáner);
- no cambia nada más del hook (diff de `.githooks/pre-push` = solo el bloque insertado).
- commit: `git -c core.fsmonitor=false commit --only -- .githooks/pre-push tests/githooks/pre-push-tags.bats`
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
- Crear `develop` en GitHub, empujar esta rama o abrir PR: lo decide César.
- No se crean ni empujan tags; nunca `HUMAN_OVERRIDE=1` para pushes del agente; nunca `--no-verify`.
- No subir el cupo de `carga-segura` (`CARGA_MAX_*`).
- Los demás repos del inventario: un plan por repo, aparte.

## Sellado (dev-8c, 2-dic)

Se sella con `ARQ_CRITICA_PLAN=0`: la crítica de zona sensible ya la hizo Copilot (seis pasadas compartidas con los
demás repos de la regla de tags, ver «Crítica del plan»). El plan no se había sellado y sonnet lo construyó desde la
copia de trabajo; se sella sin cambios de contenido con HEAD separado en la base (`origin/main`, 08045b9) para que
`revisar` compare contra la base real.

PLAN_LISTO
