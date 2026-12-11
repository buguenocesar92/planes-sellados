# Evidencia remota en el CI del PR (coordinador general + tooling, 2-dic; no es decisión de César)
**Coordinador Hefesto desde el reinicio del 3-dic: dev-8e [c95a5b], `uds:/run/user/1000/cc-socks/814189.sock` (antes dev-8a vía dev-86).**

Para el verde y el final, hasta que exista `scripts/verificar-pr.sh` (P = número de PR, REPO = repo):

```
bash $S/verificar.sh <slug> <N|final> 'gh pr checks P -R buguenocesar92/REPO --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/REPO --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/REPO --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

**Reemplazado (2-dic, hallazgo de dev-b6: el anterior daba verde con buckets vacíos o 403).** Usar desde ahora (falla cerrado):

```
gh pr checks P -R buguenocesar92/REPO --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/REPO --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks P -R buguenocesar92/REPO --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"
```

Ya aplicado en `scratchpad/esperar-pr.sh` (PR #187 y #192). Al pedir merge: confirmar que el log del final lista los checks.

- HEAD empujado antes (si no, falla).
- Justo después del push, «no checks reported» sale distinto de 0: esperar a que aparezcan los checks.
- `--rojo` solo con checks registrados y terminados; pendiente o «no checks reported» no es rojo válido.
- Nunca `gh pr checks` a secas como verde (sale 0 con cancelados y con sha viejo).

Aplica a: muni-p0-perfil-institucion-gh (worktree hefesto-scaffold-muni-p0) y ci-dependabot-sin-xeon
(worktree hefesto-scaffold-dependabot-sin-xeon).

## Control manual obligatorio antes de cada `revisar` y antes de pedir merge (coordinador general, 2-dic)

Desde la raíz del worktree, con `W=.superpowers/minimax/<slug>`; los dos deben salir VACÍOS (si no, va a r2):

```
ls $W | grep -i '^verificacion' | grep -vx verificacion.txt
grep -inE '^#{2,} *VERIFICAR' $W/verificacion.txt | grep -vE '^[0-9]+:### VERIFICAR (inicio tarea=[^ ]+ rojo=[01] cmd=|fin tarea=[^ ]+ rojo=[01] exit=[0-9]+$)'
```

## Bloques VERIFICAR interrumpidos (coordinador, 2-dic; aplica «verificacion.txt solo se anexa» de César)

- Todo plan nuevo lleva literal: «Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.»
- Cortar un constructor solo sin verificar.sh vivo. Antes de relanzar: contar inicios = fines; si alguno quedó abierto, el carril va directo a r2, sin relanzar.

## Timeout del constructor headless (coordinador + tooling, 2-dic)

Todo lanzador `claude -p` de constructor va con `BASH_DEFAULT_TIMEOUT_MS=3600000 BASH_MAX_TIMEOUT_MS=3600000` en el entorno.
Causa: Bash del constructor corta a los 10 min y verificar.sh, esperando cupo en carga-segura, deja un inicio sin fin.
Ejemplo: `BASH_DEFAULT_TIMEOUT_MS=3600000 BASH_MAX_TIMEOUT_MS=3600000 CONSTRUCTOR_MODELO=haiku ~/bin/carga-segura <nombre> -- bash .../claude-sub-construye.sh <slug>`

## Cadena de revisión (2-dic 04:30: sin MiniMax, Codex ni Copilot)

`CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high ARQUITECTO_CADENA=gemini,claude,claude-api bash $S/claude-arquitecto.sh revisar <slug>` (igual para `confirmar`). El modelo por omisión de la skill (gemini-4-argon-high) ya no existe y la cadena salta a Claude en silencio.

## Modelo que aprobó (coordinador, 2-dic)

Antes de pedir merge: mirar en `consultas.log` qué modelo aprobó. Si no es Opus ni Gemini (p. ej. claude-sonnet por caída de Opus), la aprobación es PROVISIONAL: confirmar con Opus en solo lectura sobre el diff base..HEAD. El pedido de merge nombra el modelo.

## Opus sin cuota semanal hasta 6-dic 13:00 (coordinador, 3-dic)

- Revisa Codex, Gemini o Copilot (Hefesto); sonnet nunca como final. Cadena: `ARQUITECTO_CADENA=codex,gemini,copilot`.
- Zona sensible: su APROBADO queda provisional hasta la confirmación de Opus del 6-dic (Codex y Copilot no se confirman entre sí). #192 (panel con acceso, candado con HMAC) se trata como sensible; #187 no.
- Buckets inline con `command grep` (ya en `esperar-pr.sh`).

## Pest sin verde falso (coordinador, 3-dic)

- Planes nuevos: todo Pest de verificación con `--fail-on-incomplete` y `--fail-on-skipped` (salvo saltos declarados en el plan con test y motivo).
- Antes de pedir merge: ningún bloque verde de verificacion.txt dice «(0 assertions)».
- #187 y #192 no corren Pest en local: Pest corre en el CI. Al volver el CI, leer el log del job Pest y confirmar que los tests nuevos (CiSinDependabotAlXeonTest, PerfilInstitucion*, PieDelSitio, IdentidadDeClientesFueraDelArbol, Contraste) corrieron con aserciones y no figuran como skipped.

## Jobs obligatorios por nombre (coordinador, 3-dic)

Planes nuevos y rN: tras el literal genérico, `&& for j in "Job 1" "Job 2"; do test "$(gh pr checks P -R buguenocesar92/REPO --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done`. «skipping» solo en jobs declarados por nombre como no aplicables, con motivo.
Sellados (#187, #192): al pedir merge, listar los jobs obligatorios y mostrarlos en pass. Mínimo «Pint + Pest» en los dos; en #192 además el job de migraciones portables (MariaDB y Postgres). El «Candado de identidad (barrido)» solo corre en push, así que en el PR queda skipping por diseño.

## Commit en planes nuevos y rN (Brain, 3-dic)

`git -c core.fsmonitor=false commit --only -- <rutas>`, nunca `-c core.hooksPath=/dev/null` (equivale a --no-verify). Si el pre-commit exige Docker o suite pesada: «## Hooks omitidos: <motivo>» en el plan y `SKIP=<id-del-hook>` solo para ese hook.
