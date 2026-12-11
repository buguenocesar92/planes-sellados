# Control plane Aegis

El binario `./scaffold` concentra las operaciones reproducibles del control
plane. Las operaciones que pueden cambiar un proyecto requieren una orden
explícita; `upgrade` es deliberadamente solo de inspección.

```bash
./scaffold lint --strict --json
./scaffold upgrade --dry-run --json
./scaffold evidence evidence --format=pdf --json
```

`lint` ejecuta los linters disponibles (Pint/PHPStan, TypeScript, Ruff y
Mypy). Con `--strict`, una herramienta esperada que no esté instalada hace
fallar el comando. `upgrade --dry-run` compara las versiones guardadas en
`.scaffold-meta.json` con los presets del scaffold sin editar archivos.

`evidence --format=pdf` genera un paquete con `aegis.yaml`, lockfiles cuando
existen y `evidence.pdf`; también se conservan los formatos JSON y Markdown.
El PDF es un artefacto de evidencia, no una afirmación de que un control
externo (backups, R2 o rollback) se haya ejecutado: esos controles deben
adjuntarse como resultados verificables del entorno.

El arnés `cli-anything-hefesto` delega en el mismo binario PHP y mantiene
salida JSON para agentes:

```bash
cli-anything-hefesto lint --strict --json
cli-anything-hefesto upgrade --dry-run --json
cli-anything-hefesto evidence --format=pdf --json
```
