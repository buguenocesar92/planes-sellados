# calify-fit: dependabot fuera del Xeon (2-dic)

- PR #18 https://github.com/buguenocesar92/calify-fit/pull/18 (bugfix/claude-dependabot-sin-xeon → main; el repo no tiene develop), head f098cdc.
- Qué: se quita `|| github.actor == 'dependabot[bot]'` de los runs-on (ci.yml, pages.yml); `scripts/check-workflow-runners.sh` (+ test) corre en el job build y falla si un runs-on manda trabajo al Xeon fuera de `vars.RUNNER_CI == 'xeon'`.
- Rondas: (1) MiniMax construyó y agregó fallo cerrado; (2) Codex: falsos positivos por texto crudo → detector consciente de YAML; Codex APROBADO provisional; (3) confirmación Claude: una comilla suelta dejaba la política fallando abierta → apertura de cadena solo al inicio de un valor y fallo si queda sin cerrar; Claude APROBADO.
- CI 3/3 pass (build x2, Cloudflare Pages), headRefOid = HEAD. Control manual OK.
- Pendiente: merge (coordinador). Ojo: merge a main publica Pages.
