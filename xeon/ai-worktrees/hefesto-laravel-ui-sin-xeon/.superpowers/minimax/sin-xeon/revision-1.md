La implementación de MiniMax cumple el plan sellado de `sin-xeon`. No pido cambios.

**Lo que contrasté con el diff y los tests:**
- **Alcance:** hay un solo commit, que toca solo `.github/workflows/ci.yml` y `tests/CiSinXeonTest.php` (nuevo). El mensaje está en español y no lleva atribución a IA.
- **`ci.yml`:**
  - El conmutador `RUNNER_CI` y sus dos comentarios se reemplazaron por `runs-on: ubuntu-24.04` (`.github/workflows/ci.yml:16`).
  - El job `ci-listo` coincide literalmente con el plan: `if: always()`, `needs: [test]`, `permissions: {}`, `timeout-minutes: 5` y el paso que solo acepta `success` o `skipped`.
  - El sha256 del archivo coincide con el del plan, así que no cambió nada más.
- **Test:** coincide con el contenido exacto del plan.
  - Comprueba la lista de workflows, la lista de jobs de `ci.yml`, que ningún workflow nombre `RUNNER_CI`, `xeon-ci` ni `self-hosted`, y que todo job corra en `ubuntu-24.04`.
  - Comprueba que el paso de «CI listo» sea literalmente el del plan y lo ejecuta en bash con `success`/`skipped` (debe pasar) y con `failure`/`cancelled` (debe fallar). Prueba el comportamiento de verdad.
- **Rojo:** 8 fallan y 2 pasan, con los mensajes esperados.
  - Un primer Verde falló por un salto de línea final que faltaba en el texto esperado del test. El número de línea desplazado en ese intento indica que el archivo de test se editó entre corridas. El archivo commiteado es el del plan, y luego Rojo y Verde se corrieron de nuevo con el resultado correcto.
- **Seguridad:** no hay secretos ni riesgo de inyección. `Process` recibe un arreglo de argumentos y el script se compara con el texto fijo del plan antes de ejecutarse.

**Verificaciones finales (todas con salida 0):**
- `actionlint -shellcheck=` y `gitleaks` sin hallazgos. `red-team-fuzzer` y `universal-pattern-detector` sin hallazgos.
- Pest: 1126 tests pasan. El plan decía 1125, pero 1116 de la base más los 10 casos nuevos dan 1126, así que el error es del plan.
- PHPStan sin errores, Pint en verde y los 9 tests bats del hook en verde.
- **GitHub:** la primera corrida de `ci-github.sh` salió 1 porque falló «Bancos de navegador». En la segunda corrida, sobre el mismo commit 8b2c3f7, quedaron 4 checks en verde, y el check «CI listo» aparece en `pass` en el PR.

**Una observación, sin bloquear la aprobación:** «Bancos de navegador» falló una vez y pasó al volver a correrlo sin cambios de código, lo que apunta a una prueba inestable. «CI listo» no lo cubre porque es otro workflow, como ya dice el plan. Si Brain no lo exige también en el ruleset, un PR podría fusionarse con los bancos en rojo.

VEREDICTO: APROBADO
