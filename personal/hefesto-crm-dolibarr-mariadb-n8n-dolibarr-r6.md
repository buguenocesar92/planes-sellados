# hefesto-crm-dolibarr-mariadb — n8n-dolibarr-r6 (10-dic)

- Worktree: ~/ai-worktrees/n8n-dolibarr, rama feature/n8n-workflows (local, sin publicar).
- Commits: 8a45a19 (contrato y test), 7e868ff (workflow prospecto-nuevo + CI n8n.yml), 04f1d00 (README), 9b374e0 (saca el plan del árbol).
- Verificación: node --test 16/16; npm pack 1.64.0 de typeVersion y forma de $json.error; red-team-fuzzer sin hallazgos;
  universal-pattern-detector analizó 0 archivos (no cubre JSON/YAML/MD).
- Revisión: Claude Opus APROBADO en revision-2 (revision-1 fue la compuerta mecánica; apagada con motivo en compuerta-apagada-20261210.md).
- Publicación: NO. El remoto Hefesto-spa/hefesto-crm-dolibarr-mariadb solo tiene main y coolify (sin develop); hay que crear develop antes del PR.
