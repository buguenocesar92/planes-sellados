# redis-noauth-plataforma (plataforma-graneros)

Rama: `bugfix/healthcheck-redis-noauth-20261128` (worktree `~/ai-worktrees/redis-noauth-plataforma`, desde origin/develop 9a07e98). Publicada en origin.
Commits: 0b1f5ff (test bats), 377203f (fix compose + DespliegueTest). Sin atribución a IA.

## Alcance (corrección de dev-6f)
Revisado el config efectivo (`docker compose -f base -f prod config`, variables placeholder):
- Afectados (requirepass en prod + healthcheck `["CMD","redis-cli","ping"]`): `escaneo-archivos-graneros` y `registro-accesos-graneros`. Ambos ya traen `REDISCLI_AUTH` en el env del redis.
- No afectados: personas, firma, mensajeria (prod sin redis override o sin clave), `glitchtip-redis`, compose raíz y compose base de desarrollo (Redis sin clave, no se tocan).

## Cambio
`["CMD-SHELL", "redis-cli ping | grep -q PONG"]` (clave por REDISCLI_AUTH, sin `-a`) y los dos `DespliegueTest.php` actualizados.
Test nuevo `deploy/tests/compose-redis-healthcheck.bats` (awk, sin yq, porque el CI bats no lo trae): recorre todos los compose y exige CMD-SHELL + `grep -q PONG`, sin `-a`/`--pass`, con origen de clave; más un test anti-vacío (>=2 redis con requirepass). No había chk.py; los bats existentes eran compose-bind.bats, etc.

## Evidencia
- `--rojo` contra develop: falla marcando ambos servicios; con el cambio: 5/5 verdes (junto con compose-bind.bats).
- Sonda en vivo (redis:7-alpine con requirepass, `--memory 512m`, borrado, 0 restos): viejo sin clave -> NOAUTH con exit 0; nuevo con clave -> exit 0; nuevo con clave mala -> exit 1.
- `verificar.sh final`: red-team-fuzzer y universal-pattern-detector, 0 hallazgos.
- Pest no se corrió (worktree sin vendor): solo cambio textual de la aserción.

## Flujo
Constructor: MiniMax (sonda principal ok, cuenta2 sin saldo); lo mató mi `timeout 590` tras los dos commits, trabajo completo. Revisor: la cadena gemini,copilot,claude terminó en claude (opus), ronda 3 APROBADO (rondas 1-2 fueron compuerta mecánica por falta de verificación en verde de la tarea 1, no defectos).

## Pendiente
- **PR NO abierto**: el hook PreToolUse bloqueó `gh pr create` (con `GH_TOKEN` de muni-graneros) dos veces sin mensaje. No lo esquivé. Cuerpo listo en `~/ai-worktrees/redis-noauth-plataforma/.superpowers/pr-body.md`; comando:
  `GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr create -R muni-graneros/plataforma-graneros --base develop --head bugfix/healthcheck-redis-noauth-20261128 --title "fix(redis): el healthcheck con clave autentica y exige PONG" --body-file .superpowers/pr-body.md`
- PR #129 no tocado; CI no relanzado; contenedores en ejecución no tocados.
