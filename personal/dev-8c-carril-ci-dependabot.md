# Carril ci-dependabot (dev-8c, 2-dic) — informe final

Encargo: dev-86 por orden de César. Quitar `|| github.actor == 'dependabot[bot]'` del `runs-on` (RUNNER_CI se queda).
Forma final en los tres repos: `runs-on: ${{ vars.RUNNER_CI == 'xeon' && (<no fork>) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}`.

| Repo | Slug(s) | Commits | PR | CI | Revisión | Merge |
|---|---|---|---|---|---|---|
| hefesto-laravel-acceso | ci-sin-dependabot-xeon | e6199a3 (ci.yml:17, :65 + comentarios) | #15 → develop | 2/2 pass, headRefOid=HEAD | Codex APROBADO-PROV. + confirmado Gemini | fusionado por dev-86 (ff9a6302) |
| hefesto-laravel-panel-base | ci-sin-dependabot-xeon | 63f369e (ci.yml:16 + comentario) | #5 → **main** (no hay develop; autorizado por dev-86) | tests pass, headRefOid=HEAD | Codex APROBADO-PROV. + confirmado Gemini | avisado a dev-86 |
| hefesto-laravel-candados | ci-sin-dependabot-xeon, r2 (abandonado), r3 | 05cf04a (ci.yml:36 + comentario), 2a39324 (test :58) | #12 → develop | 8.4 y 8.5 pass, headRefOid=HEAD | r3: Codex APROBADO definitivo | avisado a dev-86 |

Worktrees: `~/ai-worktrees/hefesto-laravel-{acceso,candados,panel-base}-ci-sin-dependabot-xeon`.
Ningún otro workflow de los tres repos mencionaba dependabot (un solo ci.yml por repo).

## Constructores
- acceso: MiniMax (primer intento rc=6 por enfriamiento; se esperó y reintentó con MiniMax).
- candados y panel-base, y r3: haiku headless (cupo MiniMax ocupado, salida 75).

## Errores propios y lecciones
- candados: mi diagnóstico no buscó en tests; `tests/Unit/PoliticaDeWorkflowsTest.php:58` fijaba la expresión vieja y el
  primer CI del #12 dio rojo real (run 46825795449). El slug original de candados quedó con evidencia final exit=1 y
  sin revisión propia; el cambio de ci.yml (05cf04a) está cubierto por el CI verde de r3 y es idéntico a los de acceso
  y panel-base, ya aprobados.
- r2: mi comando de comprobación `php -r` con `$` y comillas se rompió al envolverlo el constructor en carga-segura;
  haiku paró sin editar (bien). r3 usa grep simples y prohíbe envolver.
- acceso, revisión 1: CAMBIOS solo por compuerta mecánica (revisé con la evidencia remota aún corriendo).
- El hookify `block-cd-relative-read` bloquea `cd X && ... grep ruta/`: usar `env -C <worktree>`.

## Pendiente / decisión de dev-86 o César
- Fusionar candados #12 (develop) y panel-base #5 (main).
- main de acceso y candados: no se abrió PR a main; va por release si dev-86 lo quiere.
- RUNNER_CI: acceso no tiene la variable (cae a ubuntu); candados y panel-base la tienen en `github`.
