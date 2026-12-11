# Notas del arquitecto (10-dic)

- El pre-push del repo bloquea `ci/*` («Usa feature/*, bugfix/*, hotfix/* o release/*»): la rama local `ci/sin-xeon` se
  publicó como `bugfix/ci-sin-xeon` (PR #234 a develop). La evidencia del log del CI se registra con
  `--branch bugfix/ci-sin-xeon` en lugar de `--branch ci/sin-xeon`; el resto del comando es literal del plan.
