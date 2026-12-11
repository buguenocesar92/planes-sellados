# hefesto-scaffold — checker-canonico-robusto-r2 (10-dic)

- Revisión: APROBADO (Opus, revision-2). revision-1 pidió silenciar SC2016 con directivas en vez de cambiar el criterio de shellcheck.
- Commits: 1f2a075b (la suite audita $1), 92f2f44e (doble hash pin/checker de la base), 72064fa6 (directivas SC2016).
- Compuerta: shellcheck sin -S fallaba por SC2016 info preexistentes; nota en compuerta-apagada-20261210.md.
- PR #264 a develop, CI 16/16 verde (ci-github.sh registrado; un job atascado en GitHub se relanzó). Sin merge: CI/política de seguridad.
- La rama va 2 commits detrás de develop (sin conflicto conocido); el CI de la PR corre la suite de la base, que aún lee $2.
- Riesgo abierto (otro carril): un PR puede reescribir los run: del job politica; mitigar con required workflows o CODEOWNERS.
