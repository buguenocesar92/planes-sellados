# laravel-muni-acceso: dependabot-sin-xeon (2-dic-2026)

- Qué: se quitó `|| github.actor == 'dependabot[bot]'` de los `runs-on`; Dependabot sigue `vars.RUNNER_CI` (hoy github → ubuntu-latest). Guardia de forks intacta.
- Guardia: `.github/scripts/guardia-runs-on.sh` + test + workflow `guardia-runner.yml`.
- Revisión: Gemini (provisional) + confirmado Claude Opus.
- Estado: PR#18 fusionado a develop 1a18070.
- Plan sellado: slug dependabot-sin-xeon, worktree ~/ai-worktrees/laravel-muni-acceso-dependabot-runson.
