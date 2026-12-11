# ESTADO auditor-sin-muni-r3 (auditor-claude-sin-muni), 6-dic-2026, dev-b6

SELLADO con crítica sin objeciones (opus, 6-dic). Base 700233f, rama `bugfix/claude-sin-muni-r2`. Nada construido en r3.
El r2 quedó con un bloque abierto, que no se toca. `tests/RepositoriosEnLaOrganizacionTest.php` puede quedar sin
versionar: el plan dice que se sobrescribe y se agrega con `git add`.

Zona sensible (panel ARCOP, Ley 21.719). Retomar, desde el 10-dic:
- Construye Codex o Claude sonnet headless (no MiniMax, porque es zona sensible):
  `bash ~/Dev/reports/personal/herramientas/construye-claude.sh ~/ai-worktrees/auditor-claude-sin-muni auditor-sin-muni-r3 sonnet`
- Las finales y el remoto los registra el arquitecto con `verificar.sh auditor-sin-muni-r3 final '…'`, siguiendo el plan.
- Revisa otra casa:
  - si construyó sonnet: `bash ~/Dev/reports/personal/herramientas/revisar-copilot2.sh ~/ai-worktrees/auditor-claude-sin-muni auditor-sin-muni-r3`;
  - si construyó Codex: `ARQUITECTO_CADENA=claude bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh revisar auditor-sin-muni-r3`.
- Publicación: push fast-forward de HEAD a `bugfix/claude-sin-muni` (PR #4), remoto `ci-github.sh --repo Hefesto-spa/hefesto-arcop-open-gen-auditor --sha "$(git rev-parse HEAD)"` y hito a dev-8e.
- Después del merge de #4 va dependabot-registries-r2.

## 10-dic (carril c10d, Opus)
- Construido: 6cf74d4 (Tarea 1) y 9ad2522 (Tarea 2). Final local verde: Pest 106 pasadas + 1 omitida, Pint, PHPStan, red-team-fuzzer, UPD, gitleaks, sin atribución, árbol limpio.
- `revisar` (cadena claude/opus): APROBADO (revision-1.md). Falta el paso 9 (CI en GitHub).
- BLOQUEO: el push a `bugfix/claude-sin-muni` falla: `Hefesto-spa/hefesto-arcop-open-gen-auditor` está ARCHIVADO (solo lectura). Decide César: desarchivar → push ff de HEAD a la rama del PR #4, `verificar.sh auditor-sin-muni-r3 final 'bash …/ci-github.sh --repo Hefesto-spa/hefesto-arcop-open-gen-auditor --intervalo 120'`, PR abierta sin merge (zona sensible, pendiente confirmación de otra casa).
