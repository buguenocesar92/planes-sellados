# Anexo — verificación independiente del carril `n8n-umami-r6` (10-dic)

## Por qué no se abrió una ronda 3

La ronda 2 ya había cerrado con veredicto antes de este encargo: `metricas.tsv` registra
`2026-12-10T16:59:45-03:00 n8n-umami n8n-umami-r6 2 claude 41631 APROBADO`, con
`revisor-2.txt=claude`, `revisado-head.txt=7e34a0b` y `estado` con «sin pendientes». El brief dice que
la salida 0 (APROBADO) no deja nada más que hacer y que no se publica, así que no se gastó otra ronda
de modelo sobre un carril ya aprobado. En vez de eso se rehízo la comprobación a mano, sin tocar el
estado sellado ni `verificacion.txt`.

## Comprobación contra el plan sellado (`$STATE/plan.md`)

- Los tres archivos con contenido literal en el plan son **idénticos byte a byte** a los entregados:
  `n8n/kit.json` (16 líneas), `n8n/test/workflows.test.mjs` (370 líneas) y
  `n8n/workflows/resumen-semanal.json` (149 líneas), extraídos de los bloques cercados del plan y
  comparados con `diff -u`.
- `.github/workflows/ci.yml`: solo las 6 líneas del bloque del plan (`numstat` = 6/0), entre
  `fetch-depth: 0` y `setup-python`; ninguna otra línea del archivo cambia.
- `n8n/README.md`: los 21 `grep` de aceptación de la Tarea 3 pasan (salida 0).
- Diff del carril (base `67211b9` → HEAD): solo `.github/workflows/ci.yml`, `n8n/README.md`,
  `n8n/kit.json`, `n8n/test/workflows.test.mjs`, `n8n/workflows/resumen-semanal.json`. Nada fuera de
  alcance. Los tres commits llevan los mensajes literales del plan, sin atribución a IA.
- El workflow importable no trae secretos: los cuatro valores de `Config` son marcadores
  (`https://REEMPLAZAR`, `REEMPLAZAR@example.cl`, `["REEMPLAZAR"]`), `settings` no guarda
  ejecuciones y fija `timezone: America/Santiago`. `gitleaks` (con `.gitleaks.toml`): «no leaks found».

## Verificación corrida en esta pasada

| Comando | Resultado | Código |
|---|---|---|
| `node --test n8n/test/workflows.test.mjs` | 16 pass / 0 fail | 0 |
| `grep` de aceptación (README, Tarea 3) | todas las claves presentes | 0 |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO | 0 |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 0 BAJO | 0 |
| `gitleaks detect --no-git` | no leaks found | 0 |
| `git log 67211b9..HEAD ... grep -iE "co-authored-by\|claude\|..."` | sin coincidencias | 1 (esperado) |

## Pendientes (fuera del alcance de la revisión)

1. **Push, PR y corrida de `ci-github.sh`**: los hace el arquitecto tras el APROBADO. La rama del
   carril (`feature/n8n-workflows`, HEAD `7e34a0b`) está **sin publicar** (4 commits adelante de
   `origin/main`).
2. **Bloque abierto en `verificacion.txt`**: el último `### VERIFICAR inicio` (línea 392) es la
   corrida de `ci-github.sh --sha ef30ce12...` y **no tiene su `fin`**. `verificar.sh` se niega a
   anexar mientras siga abierto (sale 65 y escribe `bloqueo.md`), así que la verificación final
   sobre el commit publicado no se puede registrar en este slug sin resolver ese bloque.
3. **Dos ramas con el mismo trabajo**: `feature/n8n-umami-resumen-semanal` (worktree
   `~/ai-worktrees/n8n-umami-publicar`, ya subida a origin, HEAD `ef30ce12`) contiene exactamente el
   mismo `n8n/` y el mismo bloque de CI que `feature/n8n-workflows`; la única diferencia es un
   `plan.md` de una ronda anterior dentro de `.superpowers/`. Hay que decidir cuál se publica para no
   duplicar el PR.
