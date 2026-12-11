# Plan: sesión `claude-switch minimax` con arquitectos frontier, sin Claude

Objetivo de César: dos chats complementarios. `claude-switch claude` para los días con Claude; `claude-switch minimax`
para los días sin Claude, sin llamar nunca a Claude y pudiendo cerrar tareas (push/merge) sin esperar su cuota.

## Diagnóstico

Rutas relativas a `skills/minimax-con-arquitecto-claude/` en este worktree (`S=scripts`).

- `scripts/proveedores.sh:28,390` y `scripts/claude-arquitecto.sh:61,998`: cadena por defecto con Claude primero; la sesión MiniMax
  no cambia nada. Línea 998 además muestra un defecto viejo, sin copilot.
- `scripts/claude-arquitecto.sh:1314`: `confirmar` fuerza `claude,claude-api`. Sin Claude, una aprobación provisional
  deja el push bloqueado por `hooks/arquitecto-guard-push.sh`; ese chat no podría cerrar nada.
- `scripts/claude-arquitecto.sh:1232`: la decisión final depende solo del proveedor; en modo confirmar debe ser final.
- Gemini no es eslabón. `claude-switch` NO se toca: `ANTHROPIC_BASE_URL` con `minimax` ya distingue la sesión
  (`hooks/arquitecto-sesion.sh:23`), y `~/Dev/scripts/claude-switch` tiene cambios ajenos sin commit.
- **Verificado en vivo (2026-10-31):** `agy --mode plan --sandbox` ESCRIBE archivos en el repo; no es solo lectura.
  Con `bwrap --ro-bind / / --dev /dev --proc /proc --tmpfs /tmp --bind ~/.gemini ~/.gemini --ro-bind <repo> <repo> --chdir <repo> --`
  agy funciona y no puede escribir ni con herramientas ni por terminal. `agy` sin cuota: rc=3 con `RESOURCE_EXHAUSTED (code 429)`.
- **Entidades:** Gemini usa una cuenta Google personal. El CLAUDE.md prohíbe enviar código a un servicio externo con
  la cuenta de otra entidad. Copilot ya separa cuentas; Gemini debe saltarse en repos municipales.

No se introduce patrón de diseño: es un eslabón más del `case` existente.

## Tarea 1: eslabón `gemini` con solo lectura impuesta por el sistema de archivos

Archivos: `scripts/proveedores.sh`, `scripts/claude-arquitecto.sh`, `tests/aislar.bash`, `tests/respaldo.bats`.

- Extraer de `codex_lectura` una función `_mascaras_secretos` que llene el array global `MASCARAS` (los `--tmpfs` y `--ro-bind /dev/null` actuales, incluidos los secretos del repo). `codex_lectura` debe comportarse igual.
- Nueva `gemini_lectura <modelo> <sistema> <prompt>`. Sin `$ARQ_BWRAP` falla (no hay `CODEX_SIN_AISLAR` para Gemini). Lanza, en este orden de montaje exacto:
  `timeout "${GEMINI_TIMEOUT_S:-1800}" "$ARQ_BWRAP" --ro-bind / / --dev /dev --proc /proc --tmpfs /tmp --tmpfs "$HOME/Dev" --tmpfs "$ARQ_GLOBAL" --bind "$HOME/.gemini" "$HOME/.gemini" --ro-bind "$REPO" "$REPO" --ro-bind "$STATE" "$STATE" "${MASCARAS[@]}"` más `--tmpfs` de `$HOME/.codex` y `$HOME/.config/anthropic` si existen, `--chdir "$REPO" -- agy -p "<sistema, REGLA_SECRETOS y prompt>" --model <modelo> --output-format text --mode plan --sandbox --add-dir "$STATE" </dev/null`.
  `--tmpfs $HOME/Dev` y `--tmpfs $ARQ_GLOBAL` existen para que Gemini solo vea este repo y este estado, no otras entidades. El repo se monta después, por eso queda visible.
- En `consultar`, rama `gemini`: recorre `GEMINI_ARQUITECTO_MODELOS` (coma, defecto `gemini-4-argon-high,gemini-3.8-flash-high`), con clave `gemini-<modelo>` y la misma lógica de enfriamiento, cuota y error que la rama `claude-api`. `PROVEEDOR=gemini`, `MODELO_USADO=<modelo>`, stderr `ARQUITECTO: gemini (<modelo>)`.
- Añadir `gemini` a las dos ERE de validación de cadena. En `hacer_revision`, `gemini` se trata igual que `codex` (final fuera de zona; `encolar gemini` y salida 4 en zona sensible, respetando `ARQ_CODEX_FINAL`).
- Agregar `GEMINI_ARQUITECTO_MODELOS GEMINI_TIMEOUT_S ARQ_GEMINI_MUNI` a `aislar_entorno`.

## Tarea 2: Gemini no recibe código municipal

Archivos: `scripts/proveedores.sh`, `tests/respaldo.bats`.

Función `_gemini_permitido`: falla si `realpath $REPO` está bajo `$HOME/Dev/muni/`, o si la URL de `origin` contiene `muni-graneros` o `github-graneros` (leer con `-c core.fsmonitor=false`, como el resto de git en repos ajenos; cubre worktrees en `/tmp`). `ARQ_GEMINI_MUNI=1` la desactiva. En `consultar`, si no está permitido: anotar `$tipo gemini sin-entidad` en `consultas.log` y `continue`, sin `hubo_error`. Si falta `~/.gemini`, se salta igual, con `sin-credencial`.

## Tarea 3: la sesión MiniMax no llama a Claude

Archivos: `scripts/comun.sh`, `scripts/proveedores.sh`, `scripts/claude-arquitecto.sh`, `tests/respaldo.bats`.

- En `comun.sh`: `cadena_defecto()` imprime `codex,gemini,copilot,minimax` si `ANTHROPIC_BASE_URL` contiene `minimax`, y si no `claude,claude-api,codex,minimax,copilot`. Debe ser cargable antes de `iniciar`; si `claude-arquitecto.sh:61` corre antes de cargar `comun.sh`, reordenar lo mínimo.
- Reemplazar los cuatro defectos literales (`proveedores.sh:28,390`, `claude-arquitecto.sh:61,998`) por `${ARQUITECTO_CADENA:-$(cadena_defecto)}`. `ARQUITECTO_CADENA` explícita sigue ganando.

## Tarea 4: `confirmar` cruzado en la sesión MiniMax

Archivos: `scripts/claude-arquitecto.sh`, `tests/respaldo.bats`.

- Rama `confirmar`: si `ANTHROPIC_BASE_URL` contiene `minimax`, `CADENA_FORZADA` = `cadena_defecto` sin `minimax` y sin el proveedor de `en_cola` (nunca lo confirma quien lo aprobó ni MiniMax); si queda vacía, `die`. Sin `minimax` en la URL, sigue `claude,claude-api`.
- En `hacer_revision`, con `modo=confirmar` y `VEREDICTO: APROBADO`, cualquier proveedor hace `desencolar; exit 0`, con independencia de zonas: es la segunda opinión independiente. Va antes del `case "$PROVEEDOR"`.
- Mensajes `confirmar con Claude antes de push/merge` pasan a `confirmar antes de push/merge`.

## Tarea 5: hooks y documentación

Archivos: `hooks/arquitecto-guard-push.sh`, `hooks/arquitecto-sesion.sh`, `SKILL.md`, y `CLAUDE.md` en la raíz del repo.

- Guard: `(Claude revisa)` pasa a `(Claude o, en sesión MiniMax, otro arquitecto frontier)`; conservar literal `confirmar <slug>`.
- Sesión, rama minimax: reemplazar `(si Claude no tiene cuota cae solo a Codex y luego a MiniMax meticuloso)` por `(esta sesión nunca usa Claude: Codex → Gemini → Copilot → MiniMax meticuloso)`, y `no push/merge hasta 'confirmar'` se mantiene, añadiendo que confirma otro frontier.
- `SKILL.md`: nueva sección «Dos chats, todos los días» con cadena por sesión, `confirmar` cruzado, regla de Gemini y municipales; retirar la nota «agy todavía no es eslabón»; variables `GEMINI_ARQUITECTO_MODELOS`, `GEMINI_TIMEOUT_S`, `ARQ_GEMINI_MUNI`; advertir que Codex y Copilot con GPT son el mismo proveedor de modelo, así que su cruce es más débil.
- `CLAUDE.md`, flujo único paso 2: añadir que la sesión `claude-switch minimax` no usa Claude y su cadena es Codex → Gemini → Copilot → MiniMax. Una sola frase.

## Tests de aceptación (añadir tal cual al final de `tests/respaldo.bats`)

En `setup()` agregar `agy` al bucle de mocks (`for m in claude claude-switch codex agy`) y `"$HOME/.gemini"` al `mkdir -p`.

```bash
# ---------------------------------------------------------------- sesión MiniMax: frontier sin Claude

SESION_MINIMAX=https://api.minimax.io/anthropic

@test "sesión MiniMax: planifica Codex, nunca Claude" {
  responder codex 1 "$PLAN"
  ANTHROPIC_BASE_URL=$SESION_MINIMAX run bash "$ARQ" planificar demo "x"
  [ "$status" -eq 0 ]
  [ "$(llamadas claude)" -eq 0 ]
  [ "$(llamadas codex)" -eq 1 ]
}

@test "sesión MiniMax: Codex sin cuota cae a Gemini; Gemini sin cuota prueba el modelo siguiente" {
  sin_cuota codex 1; sin_cuota agy 1; responder agy 2 "$PLAN"
  ANTHROPIC_BASE_URL=$SESION_MINIMAX run bash "$ARQ" planificar demo "x"
  [ "$status" -eq 0 ]
  [ "$(llamadas claude)" -eq 0 ]
  [ "$(arg_tras agy 1 --model)" = gemini-4-argon-high ]
  [ "$(arg_tras agy 2 --model)" = gemini-3.8-flash-high ]
}

@test "sesión MiniMax: sin frontier disponible no se llama a Claude; sale 6" {
  export COPILOT_WORKER_BIN=/nonexistent ARQUITECTO_CADENA=codex,gemini
  sin_cuota codex 1; sin_cuota agy 1; sin_cuota agy 2
  ANTHROPIC_BASE_URL=$SESION_MINIMAX run bash "$ARQ" planificar demo "x"
  [ "$status" -eq 6 ]
  [ "$(llamadas claude)" -eq 0 ]
}

@test "sesión normal: la cadena sigue empezando en Claude" {
  responder claude 1 "$PLAN"
  run bash "$ARQ" planificar demo "x"
  [ "$status" -eq 0 ]
  [ "$(llamadas claude)" -eq 1 ]
}

@test "ARQUITECTO_CADENA explícita gana en sesión MiniMax" {
  responder claude 1 "$PLAN"
  ANTHROPIC_BASE_URL=$SESION_MINIMAX ARQUITECTO_CADENA=claude run bash "$ARQ" planificar demo "x"
  [ "$status" -eq 0 ]
  [ "$(llamadas claude)" -eq 1 ]
}

@test "estado muestra la cadena de la sesión" {
  sellar
  ANTHROPIC_BASE_URL=$SESION_MINIMAX run bash "$ARQ" estado
  [[ "$output" == *"cadena: codex,gemini,copilot,minimax"* ]]
}

@test "Gemini corre con la raíz en solo lectura, sin ver Dev ni el estado global, y el repo montado" {
  mkdir -p "$HOME/Dev"
  ARQUITECTO_CADENA=gemini MOCK_AGY_SALIDA="$PLAN" run bash "$ARQ" planificar demo "x"
  [ "$status" -eq 0 ]
  a="$(cat "$BATS_TEST_TMPDIR/bwrap.args")"
  [ "$(sed -n 1,3p <<<"$a" | paste -sd' ')" = "--ro-bind / /" ]
  grep -qx -- "--tmpfs" <<<"$a"
  grep -qx -- "$HOME/Dev" <<<"$a"
  grep -qx -- "$XDG_STATE_HOME/minimax-arquitecto" <<<"$a"
  ! grep -qx -- "--dev-bind" <<<"$a"
  # El repo se monta después de ocultar Dev.
  [ "$(grep -nx -- "$HOME/Dev" <<<"$a" | head -1 | cut -d: -f1)" -lt "$(grep -nx -- "$REPO" <<<"$a" | head -1 | cut -d: -f1)" ]
  grep -qx -- plan <<<"$(args agy 1)"
}

@test "Gemini sin bwrap falla cerrado: no llama a agy" {
  export ARQ_BWRAP=/nonexistent/bwrap
  ARQUITECTO_CADENA=gemini,codex MOCK_CODEX_SALIDA="$PLAN" CODEX_SIN_AISLAR=1 run bash "$ARQ" planificar demo "x"
  [ "$(llamadas agy)" -eq 0 ]
}

@test "repo municipal por ruta: Gemini se salta sin error" {
  m="$HOME/Dev/muni/rrhh"; mkdir -p "$m"; git init -q "$m"
  git -C "$m" -c user.email=t@t -c user.name=t commit -q --allow-empty -m i
  cd "$m"
  ARQUITECTO_CADENA=gemini,codex MOCK_CODEX_SALIDA="$PLAN" run bash "$ARQ" planificar demo "x"
  [ "$status" -eq 0 ]
  [ "$(llamadas agy)" -eq 0 ]
  [ "$(llamadas codex)" -eq 1 ]
}

@test "repo municipal por remoto: un worktree fuera de Dev/muni tampoco va a Gemini" {
  git -C "$REPO" remote add origin git@github-graneros:muni-graneros/rrhh.git
  ARQUITECTO_CADENA=gemini,codex MOCK_CODEX_SALIDA="$PLAN" run bash "$ARQ" planificar demo "x"
  [ "$status" -eq 0 ]
  [ "$(llamadas agy)" -eq 0 ]
}

@test "ARQ_GEMINI_MUNI=1 permite Gemini en repo municipal" {
  git -C "$REPO" remote add origin git@github-graneros:muni-graneros/rrhh.git
  ARQ_GEMINI_MUNI=1 ARQUITECTO_CADENA=gemini MOCK_AGY_SALIDA="$PLAN" run bash "$ARQ" planificar demo "x"
  [ "$status" -eq 0 ]
  [ "$(llamadas agy)" -eq 1 ]
}

@test "zona sensible aprobada por Gemini queda provisional" {
  sellar; con_trabajo routes/web.php
  ARQUITECTO_CADENA=gemini MOCK_AGY_SALIDA='VEREDICTO: APROBADO' run bash "$ARQ" revisar demo
  [ "$status" -eq 4 ]
  [ "$(en_cola)" = gemini ]
}

@test "confirmar en sesión MiniMax: confirma otro frontier, nunca Claude, y libera la cola" {
  sellar; con_trabajo routes/web.php
  responder codex 1 'VEREDICTO: APROBADO'
  ANTHROPIC_BASE_URL=$SESION_MINIMAX run bash "$ARQ" revisar demo
  [ "$status" -eq 4 ]; [ "$(en_cola)" = codex ]
  responder agy 1 'VEREDICTO: APROBADO'
  ANTHROPIC_BASE_URL=$SESION_MINIMAX run bash "$ARQ" confirmar demo
  [ "$status" -eq 0 ]
  [ -z "$(en_cola)" ]
  [ "$(llamadas codex)" -eq 1 ]
  [ "$(llamadas claude)" -eq 0 ]
  [ "$(cat "$(estado)/revisor-2.txt")" = gemini ]
}

@test "confirmar en sesión MiniMax con CAMBIOS deja el pendiente en la cola" {
  sellar; con_trabajo routes/web.php
  responder codex 1 'VEREDICTO: APROBADO'
  ANTHROPIC_BASE_URL=$SESION_MINIMAX bash "$ARQ" revisar demo >/dev/null 2>&1 || true
  responder agy 1 $'1. mal\nVEREDICTO: CAMBIOS'
  ARQ_REPLAN_AUTO=0 ANTHROPIC_BASE_URL=$SESION_MINIMAX run bash "$ARQ" confirmar demo
  [ "$status" -eq 2 ]
  [ "$(en_cola)" = codex ]
}

@test "confirmar nunca se resuelve con MiniMax ni con quien aprobó" {
  sellar; con_trabajo routes/web.php
  responder codex 1 'VEREDICTO: APROBADO'
  ANTHROPIC_BASE_URL=$SESION_MINIMAX bash "$ARQ" revisar demo >/dev/null 2>&1 || true
  : > "$BATS_TEST_TMPDIR/claude-switch.n"
  sin_cuota agy 1; sin_cuota agy 2
  export COPILOT_WORKER_BIN=/nonexistent
  ANTHROPIC_BASE_URL=$SESION_MINIMAX run bash "$ARQ" confirmar demo
  [ "$status" -ne 0 ]
  [ "$(en_cola)" = codex ]
  [ "$(llamadas codex)" -eq 1 ]
  [ ! -s "$BATS_TEST_TMPDIR/claude-switch.n" ]
}

@test "sesión Claude: confirmar sigue usando solo Claude" {
  sellar; con_trabajo; panel_aprueba
  responder claude 1 'VEREDICTO: APROBADO'
  run bash "$ARQ" confirmar demo
  [ "$status" -eq 0 ]
  [ "$(llamadas agy)" -eq 0 ]
}
```

Verificación (con `2>&1 | tee -a .superpowers/minimax/arquitecto-frontier/verificacion.txt`, desde la raíz del worktree):

- `bats skills/minimax-con-arquitecto-claude/tests/` → todos en verde, incluidos los preexistentes (ajustar SOLO los que esperen el texto antiguo de los mensajes).
- `shellcheck -x skills/minimax-con-arquitecto-claude/scripts/*.sh` → sin hallazgos nuevos.

## Fuera de alcance

- `~/Dev/scripts/claude-switch` y `~/Dev/scripts/frontier-architect`.
- Instalar en vivo y publicar: los hace el arquitecto tras aprobar.
- Agregar Gemini a la cadena de la sesión Claude.

PLAN_LISTO
