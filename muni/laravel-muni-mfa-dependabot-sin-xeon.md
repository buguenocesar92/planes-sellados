# laravel-muni-mfa: dependabot-sin-xeon (2-dic-2026)

- Qué: se quitó `|| github.actor == 'dependabot[bot]'` de los `runs-on`; Dependabot sigue `vars.RUNNER_CI` (hoy github → ubuntu-latest). Guardia de forks intacta.
- Guardia: `.github/scripts/guardia-runs-on.sh` + test + workflow `guardia-runner.yml`.
- Revisión: Codex (provisional) + confirmado Claude Opus.
- Estado: sin push (push y tag de César) rama local ci/claude-dependabot-sin-xeon-20261202.
- Plan sellado: slug dependabot-sin-xeon, worktree ~/ai-worktrees/laravel-muni-mfa-dependabot-runson.
