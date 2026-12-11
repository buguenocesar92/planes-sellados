# Plan: política de alertas por niveles (`alerta`)

Repo `buguenocesar92/scripts`, rama `feat/politica-alertas`, worktree `~/ai-worktrees/scripts-alertas`. Slug `politica-alertas`.
Constructor recomendado: sonnet (bash + bats, sin ambigüedad).
Regla de oro de los tests: curl simulado por PATH, `TELEGRAM_ENV` apuntando a un archivo falso del test. Nunca se lee
`~/.config/ci-xeon/telegram.env` ni se toca Telegram real. Nunca leer `.env`, tokens ni la config del bot.

Todo comando pesado se envuelve así (el constructor lo usa dentro de `verificar.sh`):
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh politica-alertas <N> [--rojo] '~/bin/carga-segura plan-alertas -- bash -c "<cmd>"'`

## Diagnóstico

- `avisar-telegram.sh:1-14` (repo; el vivo es `~/.local/bin/avisar-telegram`, mismo mecanismo): `source "${TELEGRAM_ENV:-$HOME/.config/ci-xeon/telegram.env}"`,
  exige `TELEGRAM_BOT_TOKEN` y `TELEGRAM_CHAT_ID`, hace `curl -fsS -m 20 -o /dev/null -X POST https://api.telegram.org/bot…/sendMessage --data-urlencode chat_id --data-urlencode text`.
  No soporta `disable_notification`, ni dedup, ni límite de tasa, ni filtro de secretos. Todo mensaje suena.
- Emisores existentes (todos suenan hoy):
  - `cve-watcher:78-79,125-126,142-143` (rollback, circuit breaker, auto-patch aplicado) vía `avisar-telegram`.
  - `drive-reporter:133-138` (reporte subido a Drive).
  - `tech-radar:298` (resumen diario, `/usr/local/bin/avisar-telegram`).
  - `minimax-nocturno/minimax-nocturno:22` y `strix-guard/strix-guard:66` (`AVISAR_BIN` = `avisar-telegram.sh`).
  - `revision-semanal/revision-semanal.sh:125-131` (curl directo a la API con la misma credencial).
  - `ci-xeon/notificador-telegram.sh` (despacha la cola `~/.local/state/ci-xeon/alertas`; timer cada minuto, `ci-xeon/instalar-notificador.sh:2`).
  - `~/bin/xeon-alivio.sh:25-28,102,130` (función propia `alerta()` que encola en `$ESTADO_CI/alertas`: «Xeon saturado», «Xeon recuperado»). Ojo: su función se llama `alerta`; no choca con el binario `alerta` (las funciones de shell mandan dentro de ese script), pero al migrarlo hay que renombrarla.
  - `~/bin/reporte-proyectos:35` (cada 30 min, solo si cambió la firma; sin sonido selectivo).
  - `~/.local/bin/vigia-vpn-ssh`, `~/Dev/ai-core/xeon_notifier.py:410-440` (`send_telegram`), `ai-core/telegram_bot.py`, `red_telegram.py`: otros emisores (fuera de alcance migrarlos).
- `~/bin/reporte-proyectos` NO está en el repo. La versión del repo se crea en `bin/reporte-proyectos` (copia del vivo con UNA llamada cambiada).
- Convenciones de tests del repo: `tests/*.bats`, `bats_require_minimum_version 1.5.0`, stubs en `$BATS_TEST_TMPDIR/bin` puestos al frente del `PATH` y `HOME` falso (ver `tests/drive-reporter.bats:30-40`). Bats 1.13.0 instalado; `shellcheck` disponible.

## Patrones de diseño (Refactoring Guru)

**No.** Un script de ~120 líneas con un `case` por nivel; hay 3 niveles fijos y ningún punto de extensión real. Strategy/Facade añadirían indirección sin ≥3 casos de variación.

## Contrato del wrapper (común a las tareas)

Archivo `alerta/alerta` (bash, `set -euo pipefail`, ejecutable). Uso:
`alerta <urgente|aviso|informe> <clave> "texto"` y `alerta --despachar`.

- `clave` debe cumplir `^[A-Za-z0-9._:-]{1,80}$`; texto no vacío; si no, salida 2 con uso en stderr. Nivel inválido: salida 2.
- Entorno (todos opcionales): `TELEGRAM_ENV` (default `$HOME/.config/ci-xeon/telegram.env`, misma var que `avisar-telegram`), `ALERTA_ESTADO` (default `$HOME/.local/state/alerta`),
  `ALERTA_VENTANA` (segundos de dedup, default 3600), `ALERTA_MAX_URGENTE` (por hora, default 10), `ALERTA_MAX_AVISO` (por hora, default 6), `ALERTA_AHORA` (epoch override solo para tests).
- Envío: `source` de la credencial (sin imprimirla jamás), `curl -fsS -m 20 -o /dev/null -X POST "https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/sendMessage" --data-urlencode chat_id=… --data-urlencode text=…`;
  `aviso` e `informe` agregan `--data-urlencode disable_notification=true`; `urgente` nunca lo lleva. Texto truncado a 3900 caracteres. Sin credencial: salida 1 y mensaje sin valores. curl falla: salida 1.
- Filtro de secretos (sobre el texto, ANTES de cualquier uso, incluido el buffer): sustituir por `[REDACTED]` los patrones: token de bot `[0-9]{8,10}:[A-Za-z0-9_-]{35}`, `gh[pousr]_[A-Za-z0-9]{36,}`, `github_pat_[A-Za-z0-9_]{20,}`, `sk-[A-Za-z0-9_-]{20,}`, `AKIA[0-9A-Z]{16}`, `xox[abprs]-[A-Za-z0-9-]{10,}`, `eyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}`, `Bearer +[A-Za-z0-9._~+/=-]{8,}`,
  `(token|password|passwd|secret|api[_-]?key|clave)[[:space:]]*[=:][[:space:]]*[^[:space:]]+` (insensible a mayúsculas; conserva el nombre y redacta el valor), y bloques PEM de clave privada (de la línea de apertura a la de cierre; la regex se arma por partes en el script para no disparar escáneres).
- Estado (todo bajo `$ALERTA_ESTADO`, creado 0700, operaciones bajo `flock` sobre `$ALERTA_ESTADO/lock`):
  - `dedup/<sha1(nivel:clave)>` contiene el epoch del último envío exitoso. Si `ahora - epoch < ALERTA_VENTANA`: no envía, imprime `duplicada`, sale 0. El envío fallido NO registra el dedup.
  - `tasa/<nivel>.<epoch/3600>` contador por hora para urgente y aviso. Si el contador ya alcanzó el máximo: NO envía; degrada la alerta al buffer de informe (con prefijo `[degradada:<nivel>]`), imprime `limite`, sale 0.
  - `informe.buf`: entradas `[HH:MM] <clave>: <texto>` separadas por una línea `---`. `informe` solo agrega al buffer (dedup aplica igual) e imprime `acumulada`, sale 0; no llama a curl.
- `alerta --despachar`: si el buffer no existe o está vacío, sale 0 sin curl; si no, envía UN mensaje `Informe (N)\n\n<buffer>` con `disable_notification=true` y, solo si curl tuvo éxito, vacía el buffer. Si curl falla: salida 1 y buffer intacto.
- stdout informativo (`enviada`, `duplicada`, `limite`, `acumulada`) para poder probar cada rama.

## Tarea 1: wrapper base (niveles, validación, credencial, filtro de secretos)

Archivos: crear `alerta/alerta` (ejecutable), `tests/alerta.bats`. Test escrito primero (rojo: el script no existe):

```bash
#!/usr/bin/env bats
# alerta: política de niveles sobre Telegram. curl va simulado por PATH; la credencial es un archivo falso del test.
bats_require_minimum_version 1.5.0

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  ALERTA="$RAIZ/alerta/alerta"
  export HOME="$BATS_TEST_TMPDIR/home"; mkdir -p "$HOME"
  export ALERTA_ESTADO="$BATS_TEST_TMPDIR/estado"
  export TELEGRAM_ENV="$BATS_TEST_TMPDIR/tg.env"
  printf 'TELEGRAM_BOT_TOKEN=FAKETOKENPARATEST\nTELEGRAM_CHAT_ID=999\n' > "$TELEGRAM_ENV"
  export CURL_LOG="$BATS_TEST_TMPDIR/curl.log"
  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
  cat > "$B/curl" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$CURL_LOG"
exit "${CURL_RC:-0}"
EOF
  chmod +x "$B/curl"
  export PATH="$B:$PATH"
  unset ALERTA_AHORA ALERTA_VENTANA ALERTA_MAX_URGENTE ALERTA_MAX_AVISO CURL_RC
}

llamadas() { if [ -f "$CURL_LOG" ]; then grep -c 'sendMessage' "$CURL_LOG"; else echo 0; fi; }

@test "sin argumentos sale 2 y no llama a curl" {
  run "$ALERTA"
  [ "$status" -eq 2 ]
  [ "$(llamadas)" -eq 0 ]
}

@test "nivel inválido sale 2" {
  run "$ALERTA" critico clave "texto"
  [ "$status" -eq 2 ]
  [ "$(llamadas)" -eq 0 ]
}

@test "clave inválida o texto vacío salen 2" {
  run "$ALERTA" urgente "con espacio" "texto"
  [ "$status" -eq 2 ]
  run "$ALERTA" urgente clave ""
  [ "$status" -eq 2 ]
  [ "$(llamadas)" -eq 0 ]
}

@test "urgente envía sin disable_notification" {
  run "$ALERTA" urgente caida-db "base caída"
  [ "$status" -eq 0 ]
  [[ "$output" == *enviada* ]]
  [ "$(llamadas)" -eq 1 ]
  grep -q 'sendMessage' "$CURL_LOG"
  ! grep -q 'disable_notification' "$CURL_LOG"
  grep -q 'base caída' "$CURL_LOG"
}

@test "aviso envía con disable_notification=true" {
  run "$ALERTA" aviso disco-alto "disco al 85%"
  [ "$status" -eq 0 ]
  [ "$(llamadas)" -eq 1 ]
  grep -q 'disable_notification=true' "$CURL_LOG"
}

@test "sin credencial sale 1 sin llamar a curl ni imprimir valores" {
  rm -f "$TELEGRAM_ENV"
  run "$ALERTA" urgente k "x"
  [ "$status" -eq 1 ]
  [ "$(llamadas)" -eq 0 ]
  [[ "$output" != *FAKETOKEN* ]]
}

@test "si curl falla sale 1" {
  CURL_RC=22 run "$ALERTA" urgente k "x"
  [ "$status" -eq 1 ]
}

@test "el token de la credencial nunca aparece en la salida del wrapper" {
  run "$ALERTA" urgente k "hola"
  [[ "$output" != *FAKETOKEN* ]]
}

@test "filtro de secretos: ningún secreto llega a curl" {
  GH="ghp_""abcdefghijklmnopqrstuvwxyz0123456789AB"
  BOT="123456789:""AAAbbbcccdddeeefffggghhhiiijjjkkklll"
  AWS="AKIA""ABCDEFGHIJKLMNOP"
  SK="sk-""abcdefghijklmnopqrstuvwxyz012345"
  JWT="eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxMjM0NTY3ODkwIn0.abcdefghijklmnop"
  run "$ALERTA" urgente fuga "g=$GH b=$BOT a=$AWS s=$SK j=$JWT password=hunter2 Bearer abc123def456ghi API_KEY: zzz999 fin"
  [ "$status" -eq 0 ]
  [ "$(llamadas)" -eq 1 ]
  for s in "$GH" "$BOT" "$AWS" "$SK" "$JWT" hunter2 abc123def456ghi zzz999; do
    ! grep -qF -- "$s" "$CURL_LOG"
  done
  grep -q 'REDACTED' "$CURL_LOG"
  grep -q 'fin' "$CURL_LOG"
}

@test "filtro de secretos: bloque de clave privada" {
  CAB="-----BEGIN RSA ""PRIVATE KEY-----"
  PIE="-----END RSA ""PRIVATE KEY-----"
  run "$ALERTA" urgente pem "$CAB"$'\n'"MIIEowIBAAKCAQEA"$'\n'"$PIE"
  [ "$status" -eq 0 ]
  ! grep -q 'MIIEowIBAAKCAQEA' "$CURL_LOG"
}

@test "texto sin secretos pasa intacto" {
  run "$ALERTA" aviso ok "Xeon saturado, paré 3 contenedores"
  [ "$status" -eq 0 ]
  grep -q 'Xeon saturado' "$CURL_LOG"
  ! grep -q 'REDACTED' "$CURL_LOG"
}
```

Verificación (rojo antes del código, verde después):
`verificar.sh politica-alertas 1 --rojo '~/bin/carga-segura plan-alertas -- bash -c "bats tests/alerta.bats"'` (rojo: todos fallan), luego sin `--rojo` (verde: `12 tests, 0 failures`; contar los `@test` del archivo) y
`verificar.sh politica-alertas 1 '~/bin/carga-segura plan-alertas -- bash -c "shellcheck alerta/alerta"'` (salida 0).
Criterios: contrato de entorno/envío/filtro arriba; en esta tarea el dedup, la tasa y el buffer aún no existen (`informe` puede salir 2 «no implementado» hasta la Tarea 3; ningún test de esta tarea lo usa).
Commit: `git commit --only -m "alerta: niveles, validación y filtro de secretos" -- alerta/alerta tests/alerta.bats`.

## Tarea 2: deduplicación por clave y límite de tasa por hora

Archivos: editar `alerta/alerta`, añadir al final de `tests/alerta.bats` (mismo `setup`):

```bash
@test "misma clave dentro de la ventana no se repite" {
  export ALERTA_AHORA=1000000
  run "$ALERTA" urgente caida "uno"
  [[ "$output" == *enviada* ]]
  export ALERTA_AHORA=1000100
  run "$ALERTA" urgente caida "uno otra vez"
  [ "$status" -eq 0 ]
  [[ "$output" == *duplicada* ]]
  [ "$(llamadas)" -eq 1 ]
}

@test "pasada la ventana la clave vuelve a salir" {
  export ALERTA_AHORA=1000000
  "$ALERTA" urgente caida "uno"
  export ALERTA_AHORA=$((1000000 + 3601))
  run "$ALERTA" urgente caida "dos"
  [[ "$output" == *enviada* ]]
  [ "$(llamadas)" -eq 2 ]
}

@test "ALERTA_VENTANA configurable" {
  export ALERTA_VENTANA=60 ALERTA_AHORA=1000000
  "$ALERTA" aviso k "a"
  export ALERTA_AHORA=1000061
  run "$ALERTA" aviso k "b"
  [[ "$output" == *enviada* ]]
}

@test "claves distintas no se deduplican entre sí" {
  "$ALERTA" urgente a "x"; "$ALERTA" urgente b "y"
  [ "$(llamadas)" -eq 2 ]
}

@test "misma clave en distinto nivel no se deduplica" {
  "$ALERTA" urgente k "x"; "$ALERTA" aviso k "x"
  [ "$(llamadas)" -eq 2 ]
}

@test "un envío fallido no registra el dedup" {
  CURL_RC=22 run "$ALERTA" urgente k "x"
  [ "$status" -eq 1 ]
  run "$ALERTA" urgente k "x"
  [ "$status" -eq 0 ]
  [[ "$output" == *enviada* ]]
}

@test "límite de tasa de aviso: el excedente se degrada a informe" {
  export ALERTA_MAX_AVISO=2 ALERTA_AHORA=2000000
  "$ALERTA" aviso a "1"; "$ALERTA" aviso b "2"
  run "$ALERTA" aviso c "3"
  [ "$status" -eq 0 ]
  [[ "$output" == *limite* ]]
  [ "$(llamadas)" -eq 2 ]
  grep -q 'degradada:aviso' "$ALERTA_ESTADO/informe.buf"
  grep -q 'c' "$ALERTA_ESTADO/informe.buf"
}

@test "límite de tasa de urgente" {
  export ALERTA_MAX_URGENTE=2 ALERTA_AHORA=2000000
  "$ALERTA" urgente a "1"; "$ALERTA" urgente b "2"
  run "$ALERTA" urgente c "3"
  [[ "$output" == *limite* ]]
  [ "$(llamadas)" -eq 2 ]
  grep -q 'degradada:urgente' "$ALERTA_ESTADO/informe.buf"
}

@test "la hora siguiente reinicia el contador" {
  export ALERTA_MAX_AVISO=1 ALERTA_AHORA=3600000
  "$ALERTA" aviso a "1"
  export ALERTA_AHORA=$((3600000 + 3600))
  run "$ALERTA" aviso b "2"
  [[ "$output" == *enviada* ]]
  [ "$(llamadas)" -eq 2 ]
}

@test "los duplicados no consumen cupo de la hora" {
  export ALERTA_MAX_AVISO=2 ALERTA_AHORA=2000000
  "$ALERTA" aviso a "1"; "$ALERTA" aviso a "1"; "$ALERTA" aviso a "1"
  run "$ALERTA" aviso b "2"
  [[ "$output" == *enviada* ]]
}
```
Nota: la degradación escribe en `informe.buf` con el mismo formato de la Tarea 3 (implementar aquí la función `agregar_buffer` que la Tarea 3 reutiliza).
Verificación: `--rojo` primero con `bats tests/alerta.bats` (los 10 nuevos fallan; los 12 de la Tarea 1 siguen verdes), luego verde `22 tests, 0 failures` + `shellcheck alerta/alerta`.
Commit: `git commit --only -m "alerta: dedup por clave y límite de tasa por hora" -- alerta/alerta tests/alerta.bats`.

## Tarea 3: nivel informe, buffer y despacho cada 2 h (timer)

Archivos: editar `alerta/alerta`; crear `alerta/systemd/alerta-informe.service`, `alerta/systemd/alerta-informe.timer`; añadir tests a `tests/alerta.bats`:

```bash
@test "informe solo acumula: no llama a curl" {
  run "$ALERTA" informe estado-ci "CI verde"
  [ "$status" -eq 0 ]
  [[ "$output" == *acumulada* ]]
  [ "$(llamadas)" -eq 0 ]
  grep -q 'estado-ci: CI verde' "$ALERTA_ESTADO/informe.buf"
}

@test "informe deduplica por clave" {
  export ALERTA_AHORA=1000000
  "$ALERTA" informe k "a"
  export ALERTA_AHORA=1000050
  run "$ALERTA" informe k "b"
  [[ "$output" == *duplicada* ]]
  [ "$(grep -c 'k: ' "$ALERTA_ESTADO/informe.buf")" -eq 1 ]
}

@test "informe redacta secretos antes de guardar en el buffer" {
  S="ghp_""abcdefghijklmnopqrstuvwxyz0123456789AB"
  "$ALERTA" informe k "token $S"
  ! grep -qF -- "$S" "$ALERTA_ESTADO/informe.buf"
}

@test "--despachar envía un solo mensaje silencioso y vacía el buffer" {
  "$ALERTA" informe a "uno"; "$ALERTA" informe b "dos"
  run "$ALERTA" --despachar
  [ "$status" -eq 0 ]
  [ "$(llamadas)" -eq 1 ]
  grep -q 'disable_notification=true' "$CURL_LOG"
  grep -q 'uno' "$CURL_LOG"; grep -q 'dos' "$CURL_LOG"
  [ ! -s "$ALERTA_ESTADO/informe.buf" ]
}

@test "--despachar con buffer vacío no llama a curl" {
  run "$ALERTA" --despachar
  [ "$status" -eq 0 ]
  [ "$(llamadas)" -eq 0 ]
}

@test "--despachar conserva el buffer si curl falla" {
  "$ALERTA" informe a "uno"
  CURL_RC=22 run "$ALERTA" --despachar
  [ "$status" -eq 1 ]
  grep -q 'uno' "$ALERTA_ESTADO/informe.buf"
}

@test "el timer despacha cada 2 horas" {
  T="$RAIZ/alerta/systemd/alerta-informe.timer"
  S="$RAIZ/alerta/systemd/alerta-informe.service"
  grep -q '^OnCalendar=\*-\*-\* 00/2:00:00$' "$T"
  grep -q '^Persistent=true' "$T"
  grep -q '^ExecStart=.*alerta --despachar' "$S"
  grep -q '^Type=oneshot' "$S"
  if command -v systemd-analyze >/dev/null; then systemd-analyze calendar '*-*-* 00/2:00:00' >/dev/null; fi
}
```
Unidades: `.service` oneshot `ExecStart=%h/.local/bin/alerta --despachar`; `.timer` con `OnCalendar=*-*-* 00/2:00:00`, `Persistent=true`, `WantedBy=timers.target`.
Verificación: rojo → verde `29 tests, 0 failures`; `shellcheck alerta/alerta`.
Commit: `git commit --only -m "alerta: nivel informe con buffer y timer de 2 h" -- alerta/alerta alerta/systemd tests/alerta.bats`.

## Tarea 4: docs/alertas.md y migración de ejemplo (reporte-proyectos → informe)

Archivos: crear `docs/alertas.md`, `bin/reporte-proyectos`, `tests/alerta-docs.bats`.

1. `bin/reporte-proyectos`: `cp ~/bin/reporte-proyectos bin/reporte-proyectos` y cambiar SOLO el bloque de las líneas 34-36 del original por
   `alerta informe "reporte-proyectos-$firma" "📊 Avance $(date '+%d-%m %H:%M')\n${cuerpo}" && echo "$firma" > "$EST/ultima"` conservando el salto de línea real (usar el mismo formato multilínea con comillas que el original). El resto, idéntico. Mantener ejecutable.
2. `docs/alertas.md` (español) con secciones exactas: `## URGENTE`, `## AVISO`, `## INFORME`, `## Cómo emitir`, `## Tabla de alertas existentes`.
   - URGENTE: algo caído o de seguridad; suena inmediato; destino César (chat del bot); qué hacer: actuar ya, runbook correspondiente. Límite `ALERTA_MAX_URGENTE`/h.
   - AVISO: requiere acción hoy; sin sonido; límite `ALERTA_MAX_AVISO`/h, excedente pasa al informe.
   - INFORME: estado; solo resumen, despachado cada 2 h por `alerta-informe.timer`; nadie debe actuar solo por él.
   - Todos van al mismo chat de Telegram de César (única credencial `~/.config/ci-xeon/telegram.env`); regla: solo estados, nombres y conteos, el filtro de secretos es red de seguridad, no permiso. Dedup por clave (`ALERTA_VENTANA`, 3600 s).
   - Tabla (columnas `| Origen | Evento | Nivel | Clave sugerida |`), una fila por evento, nivel SOLO `URGENTE`, `AVISO` o `INFORME`:
     cve-watcher «Rollback ejecutado» AVISO `cve-rollback-<pkg>`; cve-watcher «Circuit Breaker» AVISO `cve-breaker-<pkg>`; cve-watcher «Auto-patch aplicado» INFORME `cve-patch-<cve>`;
     strix-guard (hallazgo/bloqueo de push) AVISO `strix-<repo>`; minimax-nocturno (fallo de ciclo) AVISO `minimax-nocturno-fallo`; minimax-nocturno (resumen) INFORME `minimax-nocturno-resumen`;
     revision-semanal (resumen semanal) INFORME `revision-semanal`; drive-reporter (reporte subido) INFORME `drive-<titulo>`; tech-radar (resumen diario) INFORME `tech-radar`;
     notificador-telegram (run de CI fallido) AVISO `ci-<repo>-fallo`; notificador-telegram (CI verde) INFORME `ci-<repo>-ok`;
     xeon-alivio «Xeon saturado» AVISO `xeon-saturado`; xeon-alivio «Xeon recuperado» INFORME `xeon-recuperado`;
     reporte-proyectos (avance) INFORME `reporte-proyectos-<firma>`;
     vigia-vpn-ssh (VPN/SSH caído) URGENTE `vpn-ssh-caido`; xeon_notifier (ai-core, notificación de eventos) AVISO `xeon-notifier-<evento>`.
   - Estas clasificaciones son propuestas; marcarlas «propuesta de César a confirmar» en una línea bajo la tabla.
3. Tests (escribir primero):

```bash
#!/usr/bin/env bats
bats_require_minimum_version 1.5.0

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  DOC="$RAIZ/docs/alertas.md"
}

@test "docs/alertas.md tiene los tres niveles y las secciones" {
  for s in '## URGENTE' '## AVISO' '## INFORME' '## Cómo emitir' '## Tabla de alertas existentes'; do
    grep -qxF "$s" "$DOC"
  done
  grep -q 'cada 2 h' "$DOC"
}

@test "la tabla cubre todos los emisores conocidos" {
  for e in cve-watcher strix-guard minimax-nocturno revision-semanal drive-reporter tech-radar \
           notificador-telegram xeon-alivio reporte-proyectos vigia-vpn-ssh xeon_notifier; do
    grep -q "| $e" "$DOC"
  done
}

@test "toda fila de la tabla trae un nivel válido" {
  filas="$(grep -E '^\| (cve-watcher|strix-guard|minimax-nocturno|revision-semanal|drive-reporter|tech-radar|notificador-telegram|xeon-alivio|reporte-proyectos|vigia-vpn-ssh|xeon_notifier)' "$DOC")"
  [ -n "$filas" ]
  while IFS= read -r f; do
    nivel="$(awk -F'|' '{gsub(/ /,"",$4); print $4}' <<<"$f")"
    [[ "$nivel" == URGENTE || "$nivel" == AVISO || "$nivel" == INFORME ]] || { echo "nivel inválido en: $f"; return 1; }
  done <<<"$filas"
}

@test "bin/reporte-proyectos usa alerta informe y no avisar-telegram" {
  F="$RAIZ/bin/reporte-proyectos"
  [ -x "$F" ]
  bash -n "$F"
  grep -q 'alerta informe "reporte-proyectos-' "$F"
  ! grep -q 'avisar-telegram' "$F"
}

@test "reporte-proyectos: --forzar emite una alerta informe y sin cambios no repite" {
  export HOME="$BATS_TEST_TMPDIR/home"; mkdir -p "$HOME"
  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
  export ALERTA_LOG="$BATS_TEST_TMPDIR/alerta.log"
  printf '#!/usr/bin/env bash\nprintf "%%s\\n" "$*" >> "$ALERTA_LOG"\n' > "$B/alerta"
  printf '#!/usr/bin/env bash\nexit 1\n' > "$B/gh"
  printf '#!/usr/bin/env bash\necho "{}"\n' > "$B/curl"
  chmod +x "$B/alerta" "$B/gh" "$B/curl"
  export PATH="$B:$PATH"
  run "$RAIZ/bin/reporte-proyectos" --forzar
  [ "$status" -eq 0 ]
  grep -q '^informe reporte-proyectos-' "$ALERTA_LOG"
  n1="$(wc -l < "$ALERTA_LOG")"
  run "$RAIZ/bin/reporte-proyectos"
  [ "$(wc -l < "$ALERTA_LOG")" -eq "$n1" ]
  grep -q 'sin cambios' "$HOME/.local/state/reporte-proyectos/log"
}
```
Si el último test falla por una herramienta ausente en el entorno aislado (`jq`, `systemctl`, `pgrep`), añadir el stub correspondiente EN EL TEST; no modificar la lógica del script copiado. Verificar además que el diff contra el vivo es solo la llamada: `diff ~/bin/reporte-proyectos bin/reporte-proyectos` debe mostrar únicamente las líneas de la llamada (si el vivo cambió, rebasar la copia).
Verificación: rojo → verde `bats tests/alerta-docs.bats` (`5 tests, 0 failures`), más `bats tests/alerta.bats` (29, sin regresión).
Commit: `git commit --only -m "alerta: política en docs y reporte-proyectos como ejemplo de informe" -- docs/alertas.md bin/reporte-proyectos tests/alerta-docs.bats`.

## Verificación final

1. `verificar.sh politica-alertas final '~/bin/carga-segura plan-alertas -- bash -c "bats tests/alerta.bats tests/alerta-docs.bats && shellcheck alerta/alerta bin/reporte-proyectos"'` (34 tests, 0 fallos; shellcheck 0).
2. `verificar.sh politica-alertas final '~/bin/carga-segura plan-alertas -- bash -c "red-team-fuzzer . && universal-pattern-detector --with-semgrep ."'` (salida 1 = hallazgo alto, se corrige).
3. `git diff --name-only origin/main...HEAD` debe listar EXCLUSIVAMENTE: `.superpowers/minimax/politica-alertas/*`, `alerta/alerta`, `alerta/systemd/alerta-informe.service`, `alerta/systemd/alerta-informe.timer`, `bin/reporte-proyectos`, `docs/alertas.md`, `tests/alerta.bats`, `tests/alerta-docs.bats`. Cualquier otro archivo = desviación a revertir.

## Fuera de alcance

- No cambiar `avisar-telegram` (ni el repo `avisar-telegram.sh` ni `~/.local/bin/avisar-telegram`), ni `.githooks/`, ni la skill del arquitecto.
- No instalar nada en vivo: ni symlink `~/.local/bin/alerta`, ni copiar el timer a `~/.config/systemd/user`, ni reemplazar `~/bin/reporte-proyectos` (queda para César/otra tarea: copiar `bin/reporte-proyectos` al vivo tras instalar `alerta`).
- Migrar el resto de emisores (cada uno en su carril): cve-watcher, strix-guard, minimax-nocturno, revision-semanal, drive-reporter, tech-radar, `ci-xeon/notificador-telegram.sh`, `~/bin/xeon-alivio.sh` (renombrar su función `alerta()`), `~/.local/bin/vigia-vpn-ssh`, `ai-core/xeon_notifier.py`, `telegram_bot.py`.
- Sin push, PR ni CI. Sin enviar nada a Telegram real. Sin leer `~/.config/ci-xeon/telegram.env`.
- Sin canal distinto de Telegram, sin routing por destinatario (todos al mismo chat), sin tests de integración contra la API real.

PLAN_LISTO
