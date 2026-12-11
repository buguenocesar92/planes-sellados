# Anexo del arquitecto (2-dic) — revisión 1 de Codex: CAMBIOS

Codex tiene razón: el criterio de aceptación del plan r2 dice que el CI de GitHub mide el banco de navegador, y no es
así (`ci.yml` no instala `.venv-a11y` ni Chromium; `FocoDelPanelNavegadorTest` se salta en un runner limpio). El error
es del plan (lo escribió el arquitecto), no de la construcción.

La corrección no se hace en esta rama: es exactamente el carril `kit-ci-bancos-navegador` (rama
`feature/claude-ci-bancos-navegador`, plan sellado, en construcción), que agrega un job que instala Playwright y falla
si un banco se salta. Duplicarlo aquí dejaría dos versiones del mismo job.

Siguiente paso: cuando `kit-ci-bancos-navegador` llegue a develop, traer develop a esta rama con un merge (sin force),
esperar el CI con el job de bancos en pass (bancos ejecutados, no saltados), registrar la evidencia final con el
comando literal y volver a `revisar`. No se edita ni se re-sella el plan para esquivar la observación.
