# Portafolio (Hefesto): estado al pausar, 3-dic-2026 ~16:30

Pausa ordenada por César vía coordinador (dev-8e): la cuota de Claude va a seguridad e inventario. No hay ningún
proceso corriendo ni ningún reintento programado de esta sesión. Se retoma cuando Brain lo avise.

## Decisión de César (directa, en esta sesión)

strix-guard para el primer push de portafolio-backend: **3 excepciones + fix**. Son 2 valores exactos en la
allowlist del operador: el ejemplo de Boost, que cubre 2 rutas, y la contraseña de fixture. Además se corrige el
test. Hay que exceptuar también la contraseña porque el primer push revisa la historia completa: el remoto está
vacío. El coordinador añadió condiciones, ya en el plan: la evidencia de que son valores de ejemplo, que el caso (k)
compare las copias `.claude`/`.agents` con `vendor/laravel/boost` (v2.7.0) sin líneas en blanco, y que (k) aparezca
`ok` sin `# skip` en el Xeon.

## Carriles (ninguno sellado: todos los críticos estaban en enfriamiento)

| Carril | Worktree | Plan | Constructor | Siguiente paso |
|---|---|---|---|---|
| allowlist-portafolio-backend (sensible) | `~/ai-worktrees/scripts-allowlist-portafolio` (rama `bugfix/claude-allowlist-portafolio-backend` desde 5d9961e) | listo | Codex | sellar |
| tokens-habilidades-cerradas-r4 (sensible) | `~/ai-worktrees/portafolio-backend-auditoria-tokens-api` (sobre aca9f6a) | listo | Codex | sellar |
| fixture-clave-generada | `~/ai-worktrees/portafolio-backend-fixture` (rama `bugfix/claude-fixture-clave-generada` desde develop 6ea8958, vendor propio) | listo | MiniMax | sellar |

Para sellar al retomar, uno a la vez y en este orden (los sensibles primero):
`ARQ_CRITICOS=copilot,deepseek COPILOT_CUENTA=buguenocesar92 COPILOT_ARQUITECTO_MODEL=auto`, o con Gemini si ya
volvió, dentro de `flock /run/user/1000/critica-gemini.lock`. En r4, DeepSeek no envía nada: su filtro de secretos
confunde una línea de código del test con un secreto, así que esa crítica depende de Copilot o Gemini. En los
carriles que construye Codex, revisa Gemini.

## Otros pendientes (sin cambios)

- instantanea-cv-hitos-r2 (construido, sin revisar) y proyectos-y-entradas-r5: falta la recrítica de Gemini y el
  Pest en CI.
- hefesto-scaffold PR #209: falta el final remoto. Actions de la cuenta personal está bloqueado por facturación.
- Primer push de portafolio-backend: después de la allowlist, desde el checkout principal
  `~/Dev/personal/portafolio-backend`.
- Por decidir: versionar o ignorar `.claude/skills` y `.agents/skills` generados por `boost:install`.
- Falta anotar en el informe de tokens las auditorías a)–e) de auditoria-tokens-api r1 y tokens-r2:
  - r1: sin push, sin Docker ni bypass, 11/11 bloques.
  - r2: sin push, Docker solo en texto, `--no-verify` ya conocido, 4 inicios y 3 fines.
