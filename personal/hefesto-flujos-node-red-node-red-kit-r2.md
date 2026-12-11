# hefesto-flujos-node-red — node-red-kit-r2 (10-dic-2026)

- Veredicto: APROBADO por Opus (`revision-1.md`).
- Commit 0a1ad8f en `feature/kit-grupo-a-node-red`: envoltura firmada en 0444 y almacén creado en 0711 con cualquier umask; un fallo de fchmod/write/flush/fsync limpia el archivo (código 5); un archivo o enlace en la ruta del almacén se rechaza.
- Evidencia: bats 79/79 (1 skip documentado, genpkey), ruff F, gitleaks, fuzzer y detector sin hallazgos altos.
- PR #5 a develop: https://github.com/Hefesto-spa/hefesto-flujos-node-red/pull/5. Abierta **sin merge** (zona sensible: respaldos). El repo no tiene CI en GitHub (`gh pr checks`: no hay checks).
- La PR lleva los 8 commits del kit grupo A, no solo el de r2 (la rama nunca se había publicado).
- Nota para la campaña de propagación: si otros kits dejan el almacén en 0755, alinearlos a 0711.
