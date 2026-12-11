# Literal del final remoto (planes nuevos y rN), reglas del coordinador al 3-dic

Genérico, más los jobs obligatorios del carril en `pass` por nombre exacto (P, REPO y los nombres se reemplazan):

```
gh pr checks P -R buguenocesar92/REPO --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/REPO --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks P -R buguenocesar92/REPO --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Nombre job 1" "Nombre job 2"; do test "$(gh pr checks P -R buguenocesar92/REPO --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done
```

- «skipping» solo vale para jobs que el plan declare por nombre como no aplicables, con su motivo (p. ej. firma o attest en PR).
- Carriles ya sellados: al pedir merge, nombrar los jobs obligatorios y mostrar que están en `pass`. Un job de la tarea en skipping = no se fusiona.
- Pest con `--fail-on-incomplete --fail-on-skipped` salvo skips declarados; ningún verde con «(0 assertions)».
- Nunca `ARQ_CRITICA_PLAN=0` para sellar si la crítica objeta (ver mensaje del coordinador 3-dic).
- Nombrar el modelo que aprueba en cada pedido de merge; `CLAUDE_ARQUITECTO_MODEL=opus` y `CLAUDE_REVISOR_MODEL=opus`.
- Commit en planes nuevos y rN: `git -c core.fsmonitor=false commit --only -- <rutas>`, nunca `-c core.hooksPath=/dev/null` (equivale a --no-verify). Si el pre-commit exige Docker o suite pesada: «## Hooks omitidos: <motivo>» y `SKIP=<id-del-hook>`.
- Transitoria (Brain, 3-dic, incidente sg-catalogo): hasta lanzadores-lista-permitida, MiniMax solo en planes de código/tests puros (sin docker, gh, push ni red); el resto lo construye sonnet.
- Ahorro de Claude (César vía Brain, 3-dic): sensible → construye Codex (`codex exec -s workspace-write … < /dev/null`), sonnet solo si Codex sin cuota y declarado; no sensible → MiniMax (con la transitoria). Revisa Codex/Gemini/Copilot; si construyó Codex revisa Gemini (Copilot no es otra casa). Claude/Opus solo confirmación final sensible sin otra casa. Mensajes al coordinador: solo hitos, bloqueos y decisiones de César, agrupados. Esperas en bash, sin turnos. pu-contratos T7–T8 y cualquier rN de rut-bitacora → Codex.
