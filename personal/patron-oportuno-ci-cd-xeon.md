# patron-oportuno — CI/CD en el Xeon (22-nov)

- Repo privado `buguenocesar92/patron-oportuno`, gitflow por PR (feature → develop → release → main). CI en el despachador personal del Xeon (`RUNNER_CI=xeon`, VMs efímeras `xeon-ci`): ruff + pytest (855 tests).
- Ronda 2 (#5, release #6): CI Xeon, topes de CPU/memoria, medición PHP/Python/TS, MCP sin eco con is_error, README, topes de rendimiento con PO_FACTOR_TIEMPO; dos auditorías de seguridad sin altos.
- CD (#7, release #8): `patron-oportuno-cd.timer` despliega main con CI verde en un venv nuevo tras humo y enlace atómico. Primer despliegue automático ef42cc6 (17:20); hook y MCP verificados.
- Semana de sombra en curso: 626 ediciones medidas, 14 avisos en sombra al cierre.
- Pendiente de César: saldo de constructores/críticos, paso a avisar tras la sombra, calibración por lenguaje, 14 casos del corpus, publicación y correo a Refactoring Guru.
