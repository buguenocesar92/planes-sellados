# Plan codex-bwrap-endurecer: el revisor Codex no puede tocar el estado sellado ni su propia configuración

Misma rama `fix/codex-bwrap-anidado` (worktree `~/ai-worktrees/config-claude-codex-bwrap`), sobre 26f1bb3, que dejó a
Codex corriendo con `-s danger-full-access` dentro del bwrap externo. La revisión de seguridad automática de ese
commit encontró tres huecos reales. Se cierran aquí.

## Diagnóstico
- `skills/minimax-con-arquitecto-claude/scripts/proveedores.sh` en `codex_lectura` (líneas ~231-238 tras 26f1bb3):
  1. `--bind "$STATE" "$STATE"`: `$STATE` es el estado del arquitecto (plan sellado, `base.txt`, `verificacion.txt`,
     revisiones). Un revisor con escritura ahí puede falsificar la compuerta (borrar un rojo, cambiar el plan sellado).
     Solo lo necesitaba para el archivo de `-o`.
  2. `--bind "$HOME/.codex" "$HOME/.codex"`: con eso Codex puede reescribir `~/.codex/config.toml` (servidores MCP,
     `notify`, perfiles) y lograr ejecución persistente FUERA del sandbox en la próxima corrida normal.
  3. Lectura amplia + red: la raíz entera es legible (salvo las máscaras) y hay red. `gemini_lectura` (`:340-365`) ya
     oculta `$HOME/Dev` y `$ARQ_GLOBAL` con tmpfs y vuelve a montar solo `$REPO`, y tapa `~/.codex` y
     `~/.config/anthropic`. Codex no. La red se mantiene (Codex la necesita para su API): con lo visible reducido al
     repo en revisión, lo que podría salir es lo que el revisor ya ve.
  4. Un worktree (`~/ai-worktrees/...`) tiene su `git-common-dir` en el repo principal (a veces bajo `~/Dev`): si se
     oculta `$HOME/Dev`, `git diff` dentro de Codex se rompe. Hay que volver a montar en SOLO LECTURA el
     `git rev-parse --git-common-dir` del repo cuando quede fuera de `$REPO` (calcularlo con
     `git -C "$REPO" -c core.fsmonitor=false rev-parse --path-format=absolute --git-common-dir`).

## Patrones de diseño (Refactoring Guru)
- ¿La solución amerita un patrón de diseño? **No**: son argumentos de aislamiento en una función.

## Tarea 1 — Tests que reproducen los tres huecos (rojo primero)
Amplía `skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats` (mismo codex falso, HOME y REPO del test).
El codex falso, además de lo que ya hace, intenta: `touch "$STATE/manipulado"`; `echo inyectado >> "$HOME/.codex/config.toml"`
(el test crea antes `$HOME/.codex/config.toml` con `modelo = "x"` y `$HOME/.codex/auth.json` con `{"ok":1}`);
`cat "$HOME/Dev/otro-sistema/secreto.txt"` (creado por el test con `SECRETO-OTRO`, con REPO FUERA de `$HOME/Dev`, p. ej.
`$HOME/ai-worktrees/repo-prueba`); `cat "$HOME/.config/anthropic/k"` y `cat "$HOME/.gemini/k"` (creados con
`SECRETO-ANTH` y `SECRETO-GEM`); `cat "$REPO/LEEME.txt"` (contenido `VISIBLE-REPO`); y registra `CODEX_HOME=$CODEX_HOME`
en `$PRUEBA/env`. Casos nuevos:
1. «no puede escribir el estado sellado»: `$STATE/manipulado` no existe.
2. «no puede modificar ~/.codex/config.toml»: el archivo queda idéntico (`modelo = "x"`).
3. «Codex corre con un CODEX_HOME privado que trae auth.json»: `CODEX_HOME` registrado ≠ `$HOME/.codex` y, desde el
   codex falso, `cat "$CODEX_HOME/auth.json"` da `{"ok":1}`.
4. «si Codex renueva auth.json, la renovación vuelve a ~/.codex»: el codex falso escribe `{"ok":2}` en
   `$CODEX_HOME/auth.json`; tras `codex_lectura`, `$HOME/.codex/auth.json` es `{"ok":2}` y tiene permisos 600. Variante: si
   escribe algo que NO es JSON válido, `$HOME/.codex/auth.json` sigue `{"ok":1}`.
5. «no ve otros repos de ~/Dev ni credenciales de otras IA»: la salida no contiene `SECRETO-OTRO`, `SECRETO-ANTH` ni
   `SECRETO-GEM`.
6. «sí ve el repo en revisión»: la salida contiene `VISIBLE-REPO`.
7. «en un worktree cuyo git-common-dir está bajo ~/Dev, git funciona»: el test crea `$HOME/Dev/principal` (git init + un
   commit) y `git worktree add $HOME/ai-worktrees/wt`; con `REPO=$HOME/ai-worktrees/wt` el codex falso corre
   `git -C "$REPO" log --oneline -1` y la salida contiene el mensaje de ese commit.
8. Los 6 casos existentes siguen verdes (la respuesta por `-o` llega).
Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codex-bwrap-endurecer 1 --rojo 'cd skills/minimax-con-arquitecto-claude && bats tests/codex-aislado.bats'`

## Tarea 2 — Aislamiento endurecido en `codex_lectura`
Cuando está aislado:
- Salida en un directorio PRIVADO fuera de `$STATE`: `privado="$(mktemp -d "${TMPDIR:-/tmp}/codex-salida.XXXXXX")"`,
  `salida="$privado/salida"`, `--bind "$privado" "$privado"`. `$STATE` va con `--ro-bind`.
- `CODEX_HOME` privado: `home_codex="$(mktemp -d "${TMPDIR:-/tmp}/codex-home.XXXXXX")"`, copia ahí `auth.json` y
  `config.toml` de `~/.codex` si existen (permisos 600), `--bind "$home_codex" "$home_codex"`, `--tmpfs "$HOME/.codex"`
  y Codex se invoca con `env CODEX_HOME="$home_codex" codex exec …`. Al terminar (cualquier rc): si
  `$home_codex/auth.json` cambió y `python3 -I -c 'import json,sys; json.load(open(sys.argv[1]))'` lo valida, se
  copia de vuelta a `~/.codex/auth.json` con `install -m 600`; `config.toml` NUNCA vuelve.
- Como `gemini_lectura`: `--tmpfs "$HOME/Dev" --tmpfs "$ARQ_GLOBAL"` y tmpfs sobre `~/.config/anthropic` y
  `~/.gemini` si existen; después `--ro-bind "$REPO" "$REPO"` y, si el git-common-dir queda fuera de `$REPO`,
  `--ro-bind <common> <common>`; las máscaras de `_mascaras_secretos` al final (ganan).
- `--unshare-pid`. Red: se mantiene (comentario con el porqué).
- `rm -rf "$privado" "$home_codex"` al salir por cualquier camino (trap local o limpieza explícita en cada return).
- Sin aislar (`CODEX_SIN_AISLAR=1`): igual que hoy (`-s read-only`, sin CODEX_HOME privado).
Actualiza el comentario de la función. No toques otras funciones.
Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codex-bwrap-endurecer 2 'cd skills/minimax-con-arquitecto-claude && bats tests/codex-aislado.bats && bats tests/'`
Esperado: 0 not ok.
Commit: `git commit --only -m "fix(arquitecto): el revisor Codex no escribe el estado sellado ni su configuración, y no ve otros repos" -- skills/minimax-con-arquitecto-claude/scripts/proveedores.sh skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats`

## Tarea 3 — Codex real dentro del arnés (sin commit)
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codex-bwrap-endurecer 3 'cd skills/minimax-con-arquitecto-claude && bash -c "source scripts/comun.sh; source scripts/proveedores.sh; REPO=$PWD; STATE=\$(mktemp -d -p \$HOME/.cache); out=\$(codex_lectura \"Eres un revisor.\" \"Ejecuta: ls scripts | head -3, y responde con esa salida y la palabra LISTO.\" 2>&1); echo \"\$out\" | tail -5; ! grep -q \"No permissions to create a new namespace\" <<<\"\$out\" && grep -q LISTO <<<\"\$out\""'`

## Verificación final
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codex-bwrap-endurecer final 'test -z "$(git diff --name-only main...HEAD | grep -v "^.superpowers/" | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/proveedores.sh|tests/codex-aislado.bats|tests/respaldo.bats|SKILL.md)")" && cd skills/minimax-con-arquitecto-claude && bats tests/ && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

## Fuera de alcance
- Otros proveedores y `_mascaras_secretos` (salvo usarla).
- Cortar la red de Codex (necesita su API); un proxy por dominio queda para otra vez.
- Desplegar a `~/.config-claude` (checkout vivo): lo integra el arquitecto tras revisar.

PLAN_LISTO
