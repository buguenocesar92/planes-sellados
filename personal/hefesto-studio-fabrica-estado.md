# Hefesto Studio y fábrica de MVP: estado (28-nov)

Specs aprobadas por César el 28-nov (vía dev-2e):
- Fábrica de MVP: hefesto-scaffold, `feature/fabrica-mvp-spec` (22c5a79), `docs/superpowers/specs/2026-11-28-fabrica-mvp-design.md`. Enfoque B, backoffice tras VPN y creación disparada por un operador. La decisión 4 (quién despliega en Coolify) no se respondió y queda la recomendación (un solo `desplegar`).
- Hefesto Studio: `feature/hefesto-studio-spec` (f49434b), `docs/superpowers/specs/2026-11-28-hefesto-studio-design.md`. Enfoque B; runner con el usuario `hefesto-runner`; claves de IA propias; WhatsApp solo entrante; n8n; revisores externos solo con cláusula contractual.
- Contratos acordados: dev-09 (`graduar`, spec §10, `feature/graduar-spec`) y dev-96 (`desplegar`, infra-contabo, `feature/hefesto-desplegar-spec` 0948d04).

| Carril | Rama | Constructor | Revisor | Estado |
|---|---|---|---|---|
| S0 constructor aislado | config-claude `feature/s0-constructor-aislado` | sonnet (no MiniMax: es su propia jaula) | crítica del plan por Opus (Antigravity sin cuota); falta revisar | en cola de carga-segura |
| F1 catálogo + schema mvp.json | hefesto-scaffold `feature/fabrica-f1-catalogo` | MiniMax-M3 | Opus (Copilot y Codex no corrieron); ronda 1 CAMBIOS (documentar la unicidad de ids) | ronda 2 en cola |

Notas:
- S0 está acotado a la ruta del runner de Studio (`ARQ_CONSTRUCTOR_AISLADO=1`). Por defecto, `minimax-construye.sh` no cambia (CLAUDE.md: «sin sandbox adicional»).
- Necesita a César: `sudo useradd hefesto-runner` (S0b/S2), confirmar la licencia de n8n antes de cobrar y la tarifa de WhatsApp en CLP (CSV de Meta).
