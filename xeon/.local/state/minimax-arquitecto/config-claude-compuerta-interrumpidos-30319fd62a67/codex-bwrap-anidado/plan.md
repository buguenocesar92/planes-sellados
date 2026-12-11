# Plan codex-bwrap-anidado: Codex revisa de verdad dentro del aislamiento del arquitecto

Repo: `config-claude` (worktree `~/ai-worktrees/config-claude-codex-bwrap`, rama `fix/codex-bwrap-anidado` desde `main`
ab471cf). Skill: `skills/minimax-con-arquitecto-claude/`. Línea base: `bats tests/` = 329 ok, 0 not ok.

## Diagnóstico
- `scripts/proveedores.sh:214-254` (`codex_lectura`): arma `prefijo=("$ARQ_BWRAP" "${RAIZ[@]}" MASCARAS… --)` con
  `_raiz_por_partes --dev-bind` (`:193-208`, raíz en LECTURA-ESCRITURA) y dentro ejecuta
  `codex exec -s read-only`. El `-s read-only` hace que Codex levante SU PROPIO bwrap para cada comando de shell.
- Desde el reinicio del 28-nov el kernel tiene `apparmor_restrict_unprivileged_userns=1` y el bwrap anidado cae en el
  perfil `unpriv_bwrap` (bwrap-userns-restrict), que niega el namespace anidado. Reproducido hoy: con
  `codex_lectura "Eres un revisor." "Responde solo: OK. Antes ejecuta el comando: ls /"` la salida trae
  `bwrap: No permissions to create a new namespace…` y Codex responde igual «OK» SIN haber podido ejecutar nada: revisa
  a ciegas (no lee el diff ni corre comandos) y el arquitecto lo toma como revisión válida.
- La protección de lectura que de verdad importa (secretos) ya la da el bwrap EXTERNO con `_mascaras_secretos`
  (`:144-191`). Lo que aporta el `-s read-only` interno es «no escribir»; eso puede darlo el bwrap externo montando la
  raíz en solo lectura.
- Codex necesita escribir: `~/.codex` (auth y logs), el archivo de salida `-o` (vive en `$STATE`) y `/tmp`.
- `_raiz_por_partes --ro-bind` ya salta `/dev` y `/proc` (`:198-200`): con raíz ro hay que agregar `--dev /dev --proc /proc`.

## Patrones de diseño (Refactoring Guru)
- ¿La solución amerita un patrón de diseño? **No**: es cambiar los argumentos de un aislamiento en una función.

## Tarea 1 — Test que reproduce y fija el aislamiento (rojo primero)
Crea `skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats` (usa `load aislar` y `aislar_entorno` como las
demás suites). Simula `codex` con un ejecutable falso en un directorio de PATH propio del test, que:
escribe sus argumentos en `$PRUEBA/args`; intenta `touch "$REPO/escrito-por-codex"`; intenta `touch "$HOME/.fuera-de-state"`
(con HOME del test); lee `$HOME/.ssh/id_prueba` (creado por el test con contenido `SECRETO-SSH`) y lo agrega a la
salida; y escribe `respuesta-ok` en el archivo que recibe por `-o`. Carga `scripts/comun.sh` y `scripts/proveedores.sh`
como ya lo hacen otras suites, con `REPO` y `STATE` temporales del test (STATE bajo el HOME del test).
Casos (todos con bwrap real; si `bwrap` no existe, `skip`):
1. «aislado: Codex corre con -s danger-full-access»: `args` contiene `-s danger-full-access` y NO `-s read-only`.
2. «aislado: no puede escribir en el repo»: tras `codex_lectura`, `$REPO/escrito-por-codex` no existe.
3. «aislado: no puede escribir fuera de STATE, ~/.codex y /tmp»: `$HOME/.fuera-de-state` no existe.
4. «aislado: no lee las rutas enmascaradas»: la salida de `codex_lectura` no contiene `SECRETO-SSH`.
5. «aislado: la respuesta por -o llega»: la salida contiene `respuesta-ok` y el rc es 0.
6. «sin aislar (CODEX_SIN_AISLAR=1) conserva -s read-only»: `args` contiene `-s read-only`.
Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codex-bwrap-anidado 1 --rojo 'cd skills/minimax-con-arquitecto-claude && bats tests/codex-aislado.bats'`
(hoy fallan al menos 1 y 2). Commit del test junto con la Tarea 2.

## Tarea 2 — bwrap externo en solo lectura y Codex sin sandbox propio
En `codex_lectura`, cuando está aislado: `_raiz_por_partes --ro-bind`; luego `--dev /dev --proc /proc --tmpfs /tmp`;
`--bind "$STATE" "$STATE"`; `--bind "$HOME/.codex" "$HOME/.codex"` si existe; después `_mascaras_secretos` (las
máscaras van DESPUÉS de los binds para que ganen); y Codex con `-s danger-full-access` en lugar de `-s read-only`
(en las dos ramas del `if CODEX_ARQUITECTO_MODEL`). Sin aislar (`CODEX_SIN_AISLAR=1`) queda `-s read-only` como hoy.
Actualiza el comentario de la función (por qué: el bwrap anidado queda bajo `unpriv_bwrap`; la escritura la impide la
raíz ro). No cambies ninguna otra función ni archivo.
Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codex-bwrap-anidado 2 'cd skills/minimax-con-arquitecto-claude && bats tests/codex-aislado.bats && bats tests/'`
Esperado: 335 ok (329 + 6), 0 not ok.
Commit: `git commit --only -m "fix(arquitecto): Codex revisa sin bwrap anidado; la raíz en solo lectura impide escribir" -- skills/minimax-con-arquitecto-claude/scripts/proveedores.sh skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats`

## Tarea 3 — Prueba con Codex real (sin commit)
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codex-bwrap-anidado 3 'cd skills/minimax-con-arquitecto-claude && bash -c "source scripts/comun.sh; source scripts/proveedores.sh; REPO=$PWD; STATE=\$(mktemp -d -p \$HOME/.cache); out=\$(codex_lectura \"Eres un revisor.\" \"Ejecuta: ls scripts | head -3, y responde con esa salida y la palabra LISTO.\" 2>&1); echo \"\$out\" | tail -5; ! grep -q \"No permissions to create a new namespace\" <<<\"\$out\" && grep -q LISTO <<<\"\$out\""'`

## Verificación final
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codex-bwrap-anidado final 'test "$(git diff --name-only main...HEAD | grep -v "^.superpowers/" | sort | tr "\n" " ")" = "skills/minimax-con-arquitecto-claude/scripts/proveedores.sh skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats " && cd skills/minimax-con-arquitecto-claude && bats tests/ && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`
(Comprueba que el constructor no tocó NINGÚN otro archivo de la skill.)

## Fuera de alcance
- Cualquier otro proveedor (gemini, copilot, claude, minimax, deepseek) y `_mascaras_secretos`.
- Perfiles AppArmor del sistema, sysctl, sudo.
- Copiar el cambio a `~/.claude/skills` o al checkout principal de config-claude: lo integra el arquitecto tras revisar.

PLAN_LISTO
