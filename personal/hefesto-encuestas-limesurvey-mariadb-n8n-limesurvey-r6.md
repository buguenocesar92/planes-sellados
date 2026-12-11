# hefesto-encuestas-limesurvey-mariadb — n8n-limesurvey-r6 (10-dic)

- Rama feature/n8n-workflows. Commits: 46cdad9 (contrato y test), 72091f4 (workflow resumen-respuestas + paso CI),
  da9af58 (README), 37f44eb (arquitecto: saca del árbol el plan versionado por error en e43a97a).
- Verificación: node --test 17/17; red-team-fuzzer sin hallazgos; universal-pattern-detector analizó 0 archivos (no cubre JSON/YAML/MD).
- Revisión: Claude Opus APROBADO (revision-2; revision-1 fue compuerta mecánica, apagada con motivo en compuerta-apagada-20261210.md).
- PR #11 a develop, CI verde (2 jobs x 2 runs). Sin merge: el diff toca .github/workflows/ci.yml (zona CI).
- Pendiente: importar y correr el workflow en un n8n >= 1.64 contra LimeSurvey 7.5.1.
