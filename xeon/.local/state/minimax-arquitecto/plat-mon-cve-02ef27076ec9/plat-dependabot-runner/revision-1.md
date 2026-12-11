No hay problemas que bloqueen el cambio: lo implementado coincide con el plan y la evidencia de `verificacion.txt` es coherente con el diff.

**Alcance**
- Solo cambian `.github/workflows/ci.yml` (6 líneas), `.github/workflows/secretos.yml` (1 línea) y el archivo nuevo `deploy/tests/dependabot-runner.bats`.
- El diff de los workflows tiene exactamente 7 líneas `-` y 7 `+`. En cada `runs-on:` se quitó solo `|| github.actor == 'dependabot[bot]'` y el resto de la expresión queda igual.
- Los `imagen-*.yml` no se tocaron, así que las guardas de publicación siguen como estaban.
- El commit no lleva atribución a una IA y el mensaje está en español, con el porqué.

**Tests del archivo bats**
- **Caso 1:** busca con `awk` las líneas `^[[:space:]]*runs-on:` que contengan `dependabot`, en todos los `*.yml` de la carpeta. Cumple.
- **Caso 2:** cuenta con `grep -cF` la expresión exacta del plan (6 en `ci.yml`, 1 en `secretos.yml`). Además exige que el total de líneas `runs-on:` sea igual, lo que es más estricto que el plan. Cumple.
- **Caso 3:** busca las tres guardas con texto fijo: `github.actor != 'dependabot[bot]'` en monitoreo y `workflow_run.actor.login != 'dependabot[bot]'` en escaneo de archivos y registro de accesos. Cumple.
- **Caso 4:** un fixture con un marcador único comprueba que la salida de los dos verificadores sea solo `archivo:línea` y no filtre el marcador. Es una prueba real del comportamiento, no una afirmación sin comprobar. El caso 3 también avisa solo con `archivo:0`.
- La ruta a los workflows se arma desde `BATS_TEST_DIRNAME/../..`. No usa Docker ni red, y solo escribe en `BATS_TEST_TMPDIR`.

**Evidencia en `verificacion.txt`**
- **Rojo** (salida 1): fallan solo los casos 1 y 2, con los 7 avisos `archivo:línea` esperados, y los casos 3 y 4 pasan. Es lo que pide el plan. Los números de línea del bats que aparecen ahí (103 y 108) coinciden con el archivo commiteado.
- **Verde** (salida 0): pasan los 4 casos y el resumen es `2 files changed, 7 insertions(+), 7 deletions(-)`, que coincide con el diff.
- **Escaneos finales** (`red-team-fuzzer .`, `universal-pattern-detector .` y `universal-pattern-detector --with-semgrep .`): salida 0 y sin hallazgos.

**Seguridad**
- No hay inyección, IDOR, SSRF ni secretos en el diff.
- Con el cambio, los PR de Dependabot pasan a `ubuntu-latest`, que es la intención del plan, y no ganan permisos nuevos.
- Las guardas `!= 'dependabot[bot]'` de los jobs de publicación se conservan.

VEREDICTO: APROBADO
