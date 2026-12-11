# Bloqueo de publicación (coordinador, 10-dic)

Revisión Opus: APROBADO (revision-1.md). Publicación paso 1: `git merge --no-ff --no-commit origin/develop` en `3b27df395b86d59fb87022f403db5496be607142`.
- Conflicto esperado solo en CHANGELOG.md (sí).
- Pero develop también cambió `.github/workflows/generador.yml` (auto-fusionado), así que
  `git diff --quiet "$REV" HEAD -- .github/workflows/generador.yml tests/Generador/GeneradoEnPullRequestTest.php` sale 1:
 .github/workflows/generador.yml | 10 +++++-----
 1 file changed, 5 insertions(+), 5 deletions(-)
  Cambios de develop: `runs-on` del job «Proyecto generado» pasa a `ubuntu-24.04` fijo (se quita RUNNER_CI=xeon) y
  el diff de data-py agrega `--exclude=importer` y su comentario.
- Según el plan («Si develop tocó esos archivos y sale 1: bloqueo.md y nueva ronda»): merge abortado (`git merge --abort`),
  sin push ni PR. Rama intacta en 3b27df395b86d59fb87022f403db5496be607142.
Siguiente: ronda r3 que fusione develop, resuelva CHANGELOG y revise el generador.yml fusionado.
