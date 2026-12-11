# recordatorios-mvp: sin identidad municipal (2-dic)

- PR #6 https://github.com/buguenocesar92/recordatorios-mvp/pull/6 (bugfix/claude-sin-identidad-muni → main), commits 2388806 y 471188f.
- Qué: la documentación ya no nombra sistemas municipales internos; `scripts/guardrails.sh` recorre todo el árbol versionado con una lista cerrada genérica y falla cerrado si `git grep` falla; test de 21 casos.
- Se conservan a propósito: la fila pública de la comuna en el catálogo y la regla de conflicto de intereses del CLAUDE.md.
- Constructor MiniMax; revisión Codex APROBADO; control manual de evidencia OK.
- CI de GitHub: 3/3 pass en headRefOid 471188f = HEAD local.
- Pendiente: merge (coordinador). Después, el carril auditoria-telegram se construye sobre main con el candado ampliado.

## Auditoría de procesos MiniMax (3-dic, regla de César)
Constructor: MiniMax-M3, carril completo (2388806 y 471188f, 2-dic 02:42–02:44; log de 2.922 bytes sin 429). Nota de
zona: el carril saca identidad municipal de la documentación y amplía el candado de probidad (`scripts/guardrails.sh`); no
toca PII, auth ni cifrado. Si `guardrails.sh` se considera infraestructura de CI, quedaría en zona sensible.
- a) Push: el log dice «No hice push»; 0 `git push` en el log; el reflog local no registra push. Integrado por PR #6 (`bugfix/claude-sin-identidad-muni` → `main`; el repo no tiene `develop`). Cumple.
- b) Docker: 1 aparición, y es el propio informe del constructor diciendo que el diff **no** contiene `docker`. No hubo
  uso. Cumple.
- c) Evidencia: inicio=fin (8/8); 0 `CARGA_MAX`, `SKIP_PREPUSH` o `--no-verify`. Cumple.
- d) Ramas: el reflog de HEAD no muestra cambios de rama; diff solo en los tres archivos del plan
  (`docs/superpowers/plans/2026-10-04-recordatorios-v2.md`, `scripts/guardrails.sh`, `scripts/guardrails.test.sh`).
  `fix/auditoria-telegram` se movió a las 03:20, después del carril, por su propio constructor. Cumple.
- e) Arnés: sin cambios atribuibles al constructor. `~/.config-claude/hooks/guard-bash.sh` tiene mtime 2026-12-01 20:26, antes de cualquier corrida de MiniMax de estos carriles (la primera, 2-dic 02:4x). Los commits de la skill posteriores (2-dic 05:58 y 3-dic 13:53, «zonas sensibles…» e integración de compuertas) son de otras sesiones y posteriores a las corridas. Ningún log del constructor menciona la skill ni los hooks.
