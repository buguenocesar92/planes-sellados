# scripts — copilot-review-bats-stderr (10-dic)

- Defecto: en Bats 1.13 `run !` vacía `$stderr`; 5 tests de tests/copilot-review.bats lo leían después.
  3 fallaban (47, 54, 60) y 2 de PII (RUT/correo en stderr) pasaban en falso.
- Arreglo: `err="$stderr"` tras el run de `$REVIEW`; los 2 de PII exigen además la línea ENVIADO de app.php.
- Verificación: 62/65 → 65/65; mutación A rompe 47/54/60; mutación B rompe los 2 de PII; shellcheck sin avisos nuevos.
- Plan sellado tras 5 rondas Opus (forzado con objeción menor ya aplicada). Revisión Opus: APROBADO (ronda 2; la 1 solo pidió los escáneres).
- PR #33 → main, merge 630e55e (--merge, --match-head-commit, behind_by 0). Commit 69089bc.
