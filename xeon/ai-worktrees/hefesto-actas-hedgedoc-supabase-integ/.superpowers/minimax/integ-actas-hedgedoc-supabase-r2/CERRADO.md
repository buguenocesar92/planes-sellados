# CERRADO — 2026-12-10

Motivo: superado por la rama feature/minimax-integracion-actas-8dic (worktree hefesto-actas-hedgedoc-supabase-integracion-8dic, slug hedgedoc-kit/respaldo-cifrado-ensayo-real).
Esa rama rehace y amplía todo lo de esta: ensayo de restauración (tests/ensayo_restauracion.sh, 318 líneas, contra 254 acá), receta de deploy, plantilla deploy/.env.example, catálogo y CI con la plantilla correcta. La revisión r2 de esta rama pedía CAMBIOS (CI con el .env.example equivocado, rutas absolutas) que la rama 8dic resuelve.
`git cherry` no lo confirma (8 commits +): las dos ramas son independientes; el cierre es por alcance, no por commits. Lo que solo trae esta rama (.gitleaks.toml que borra las allowlists, VALIDACION.txt) no se porta: el borrado de allowlists era una regresión.
Sin push ni PR.
