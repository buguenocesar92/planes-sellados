# Plan: sacar de develop los planes del arquitecto que entraron versionados

## Diagnóstico

- `.gitignore:54` ya ignora `.superpowers/` entero. Aun así, dos planes entraron a develop con `git add -f`, el paso de commitear el plan antes de sellarlo, y viajaron en los PR:
  - `.superpowers/minimax/fix-secretos-redirect-fifo/plan.md`, vía la cadena de #151;
  - `.superpowers/minimax/req-nucleo/plan.md`, vía #145 (9716b670).
- Ningún test ni código lee esos archivos. `git grep "\.superpowers" origin/develop -- tests app tools scripts` solo devuelve:
  - las huellas históricas de gitleaks en `GitleaksIgnoraSoloElFixtureDeObsidianTest.php:19-21`, que son commits viejos y no archivos del árbol;
  - rutas genéricas en `HigieneDeDespliegueTest.php:42`, `ElGeneradorNoViajaNiContaminaTest.php:92` y `ExclusionesTest.php:67`.
- Los fixtures `.superpowers/minimax/obsidian-*` no están en el árbol de develop (solo en la historia) y este plan no los toca.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es sacar dos archivos del índice, sin código.

## Tarea 1: sacar los dos planes del índice

- `git rm --cached -- .superpowers/minimax/fix-secretos-redirect-fifo/plan.md .superpowers/minimax/req-nucleo/plan.md`, y commit en español sin atribución a IA. El índice solo trae esas dos bajas, así que `git commit -m` sin rutas commitea solo eso. No se borra nada del disco.
- No se cambia `.gitignore`: ya ignora `.superpowers/`. Una regla más ancha escondería fixtures.
- Rojo: `bash $S/verificar.sh sacar-planes-develop 1 --rojo 'test -z "$(git ls-files .superpowers/minimax | grep -E "/plan\.md$")"'` → exit 1 (hoy hay dos).
- Verde: `bash $S/verificar.sh sacar-planes-develop 1 'test -z "$(git ls-files .superpowers/minimax | grep -E "/plan\.md$")"'` → exit 0.
- `bash $S/verificar.sh sacar-planes-develop 1 'test "$(git diff --name-only --diff-filter=D HEAD~1 HEAD | sort | tr "\n" " ")" = ".superpowers/minimax/fix-secretos-redirect-fifo/plan.md .superpowers/minimax/req-nucleo/plan.md " && test "$(git diff --name-only HEAD~1 HEAD | wc -l)" = 2'` → exit 0 (el commit solo trae esas dos bajas).
- Este plan NO se commitea: hacerlo volvería a meter un plan en el repo.

## Verificación final

- `bash $S/verificar.sh sacar-planes-develop final 'test -z "$(git status --short --untracked-files=no)"'`.
- La evidencia remota la registra el arquitecto después de abrir el PR, con el comando estricto de `gh pr checks`.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. No subas CARGA_MAX_*. verificacion.txt es solo de anexar.

## Fuera de alcance

- Los fixtures `obsidian-*` y cualquier otro archivo bajo `.superpowers/` que no sea `plan.md`.
- Cambiar `.gitignore` o la skill.

Crítica: sin código ni zona sensible; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
