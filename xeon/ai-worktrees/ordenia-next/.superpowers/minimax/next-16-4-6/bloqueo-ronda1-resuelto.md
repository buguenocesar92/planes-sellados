# Test de aceptación equivocado (Tarea 1, última verificación)
`test "$(git diff --name-only origin/main | sort | paste -sd,)" = "package-lock.json,package.json"` falla (exit 1)
porque en el locale del host `sort` ordena `package.json,package-lock.json` (ignora el guion). El diff real son
exactamente esos dos archivos (verificado con `git diff --name-only origin/main`). Con `LC_ALL=C` da 0. No se modificó el test.
