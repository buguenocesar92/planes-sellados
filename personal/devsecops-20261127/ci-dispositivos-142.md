# CI dispositivos-graneros PR #142 (2026-11-28)

Estado: NO fusionado. Bloqueado por CI en cola.

- Rama: feature/healthchecks-20261127, HEAD 69b0c21 (= headRefOid del PR).
- develop (9d07f98, incluye #140 66a0cda) ya contenido en la rama: no hizo falta merge ni push.
- Remoto del worktree cambiado de https a git@github-graneros:muni-graneros/dispositivos-graneros.git (fetch y push por SSH).
- docker compose config -q (docker-compose.yml): OK con variables de placeholder. Sin ellas falla por REDIS_ACL_FILE y REDIS_PASSWORD obligatorias (esperado, no es regresión del diff).
- Run 46093231897 (Pint+Pest, Playwright E2E, Gitleaks, Trivy): status queued desde 2026-11-28T01:27:53Z; a las 02:32Z seguía queued, sin conclusion. Ningún check ha corrido, así que no hay fallos que reportar.
- CI_REPOS no aparece en systemctl --user show-environment de esta sesión. Causa probable: cola del runner Xeon (ver memoria ci-xeon-ci-repos-acotado). Pendiente de diagnóstico en el Xeon, no tocado.
- Merge: no ejecutado.

Próximo paso: diagnosticar la cola del runner Xeon para el repo dispositivos-graneros; cuando los checks terminen, repetir la verificación de verde estricto (gh pr checks 142 sale 0, buckets pass/skipping, headRefOid = 69b0c21) y luego gh pr merge 142 --merge sin --delete-branch.
