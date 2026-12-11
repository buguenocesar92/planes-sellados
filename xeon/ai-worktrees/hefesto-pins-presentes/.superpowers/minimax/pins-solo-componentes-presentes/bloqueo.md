Bloqueo en la verificación final:

  .github/workflows/ci.yml:168:9: shellcheck reported issue in this script: SC2016:info:1:8: Expressions don't expand in single quotes, use double quotes for that [shellcheck]
      |
  168 |         run: |
      |         ^~~~

El comando `actionlint && bash tools/security/check-workflow-policy.sh` terminó con exit 1. El workflow está fuera de alcance y no fue modificado. PARA.
