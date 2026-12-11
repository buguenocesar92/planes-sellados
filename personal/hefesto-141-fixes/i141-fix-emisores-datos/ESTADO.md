# ESTADO i141-fix-emisores-datos — PAUSA (6-dic)
Plan completo (3 tareas, con F06, N1/F04, F08 en el modelo y PivoteDeTenant), SIN sellar, a propósito: se sella
después de que entren a develop la rN de pivotes de dev-da (scaffold-rls-falla-cerrado-fk-tenant) y credenciales.
Antes de sellar, aplicar PENDIENTE-RESELLADO.md (relleno de la columna de tenant del pivote más test de attach), reanclar
a develop y copiar el plan a un worktree nuevo desde origin/develop. Críticos: ARQ_CRITICOS=copilot,opus con
GH_CONFIG_DIR=~/.config/gh-student2.
