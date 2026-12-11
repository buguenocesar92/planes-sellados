# laravel-anonimizacion: dependabot-sin-xeon (2-dic-2026)

- Qué: se quitó `|| github.actor == 'dependabot[bot]'` de los `runs-on`; Dependabot sigue `vars.RUNNER_CI` (hoy github → ubuntu-latest). Guardia de forks intacta.
- Guardia: `.github/scripts/guardia-runs-on.sh` + test + workflow `guardia-runner.yml`.
- Revisión: Gemini (provisional) + confirmado Claude Opus.
- Estado: PR#19 fusionado a develop f72d0bd.
- Plan sellado: slug dependabot-sin-xeon, worktree ~/ai-worktrees/laravel-anonimizacion-dependabot-runson.
