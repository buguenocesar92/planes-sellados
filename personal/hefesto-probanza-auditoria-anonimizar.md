# hefesto-probanza — auditoria-anonimizar (1-dic-2026)

- Objetivo: quitar del árbol versionado la identidad del cliente auditado sin reescribir historia (repo privado).
- Constructor: Claude sonnet (datos de cliente: solo Claude). Revisión: Claude Opus, APROBADO a la primera.
- Commits: bfffb50 (test de huellas HMAC-SHA256), 98381ff (documentación), 154a6a7 (código, tests y herramientas).
- Verificación: anonimato 4/4; suite con los mismos 53 fallos de base (informes ignorados), sin regresiones; escáneres en 0.
- PR #1 (bugfix/claude-auditoria-anonimizar → main). El hook del Xeon no admite `fix/*`: rama local fix/, remota bugfix/.
- Pendiente: README.md:535 vs :469 (fixture «real» vs inventado). El escáner de patrones analizó 0 archivos: sin evidencia útil.
- Riesgo: la historia de main conserva al cliente en claro (decisión de César: no limpiar). Antes de abrirlo fuera de la empresa, publicar sin historia.
