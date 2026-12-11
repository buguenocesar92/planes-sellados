# CERRADO — ci-org-dueno

- Fecha: 2026-12-10 (carril c07, arquitecto Opus).
- Motivo: obsoleto. El plan adapta el despachador del CI del Xeon para servir los repos de la organización
  `Graneros-Municipalidad`. César apagó el CI/CD del Xeon el 2-dic-2026 02:30 («el código de graneros y de hefesto no
  pasa nunca más por el Xeon»); la única excepción (3-dic) son 2 slots hasta el 31-dic **solo para repos de
  buguenocesar92**: «muni sigue solo en GitHub». Ningún repo de `Graneros-Municipalidad` vuelve a pasar por este
  despachador, así que separar `CI_CUENTA` de `CI_DUENO` y reescribir las rutas a la organización no tiene destino.
- Estado del trabajo: Tarea 1 commiteada (1147a56) y verificada; Tarea 2 a medias en el working tree (12 archivos sin
  commitear, `tests/test-sin-dueno-literal.bats` sin rastrear). La rama está 71 commits detrás de `origin/main`.
  No se descarta nada: el working tree queda tal cual, sin push.
- Qué lo cubre: CI de los repos municipales en GitHub Actions (memorias `ci-xeon-apagado-20261202`,
  `project-xeon-se-va`). Si César reactiva el CI municipal en el Xeon, se retoma con un plan `ci-org-dueno-r2` sobre
  `origin/main` actualizado.
