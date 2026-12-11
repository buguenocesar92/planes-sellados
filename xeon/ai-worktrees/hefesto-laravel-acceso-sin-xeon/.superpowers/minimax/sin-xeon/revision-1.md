Revisé el diff, el commit y `verificacion.txt` contra el plan sellado.

**Lo que está bien:**
- **`ci.yml`:** el cambio es exactamente el que pide el plan.
  - Los dos `runs-on` con el conmutador RUNNER_CI quedan en `ubuntu-24.04` (`.github/workflows/ci.yml:15` y `:61`).
  - El job `ci-listo` está al final del archivo (`.github/workflows/ci.yml:129-146`), copiado letra por letra del plan.
  - No hay más cambios en el archivo: el Verde comprobó el sha256 exacto y el diff lo confirma.
- **Test:** `tests/CiSinXeonTest.php` es idéntico al del plan. Prueba el comportamiento de verdad: ejecuta el paso de «CI listo» sacado del YAML con `RESULTADOS` simulado y comprueba que pasa con success/skipped y falla con failure/cancelled.
- **Rojo y Verde:** el Rojo terminó con 8 fallidos y 1 pasado, y salieron los mensajes esperados («ci.yml nombra «RUNNER_CI»» y «ci.yml no tiene el job «ci-listo»»). El Verde terminó con código 0, incluidos el sha256, `actionlint` y el `git grep` sin RUNNER_CI, xeon-ci ni self-hosted.
- **Alcance y commit:** un solo commit que toca solo los dos archivos permitidos. El mensaje es el literal del plan y no trae atribución a IA.
- **Seguridad:** sin problemas.
  - «CI listo» lleva `permissions: {}` y no usa secretos.
  - El test lanza `Process` con un arreglo de argumentos, no con `exec`.
  - gitleaks, red-team-fuzzer y universal-pattern-detector terminaron sin hallazgos.
- **Verificación remota:** en GitHub pasaron los 3 checks (`CI listo`, `Pest sobre MariaDB`, `Pint + PHPStan + Pest`) del commit 370353d. El check `CI listo` del PR quedó en `pass`.

**CAMBIOS:**

1. **Falta la verificación final 3 del plan en `verificacion.txt`.** El plan la define en `plan.md:228`: Pest completo con `carga-segura`, `composer stan`, `vendor/bin/pint --test` sobre todo el repo y `bats tests/githooks`. En su lugar se corrió un Pest reducido a 5 archivos (`verificacion.txt:224-261`). No es la salida esperada del plan: los 163 tests de Pest y los bats de `tests/githooks` no aparecen en ninguna parte.
   - GitHub sí cubre Pest, PHPStan y Pint en el job `Pint + PHPStan + Pest`, pero no corre `bats tests/githooks`.
   - **Corrección:** correr literalmente `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '~/bin/carga-segura sin-xeon-acceso-suite -- php -d memory_limit=1G vendor/bin/pest --colors=never && ~/bin/carga-segura sin-xeon-acceso-stan -- composer stan && vendor/bin/pint --test && bats tests/githooks'`. Tiene que salir con código 0 y Pest tiene que reportar 163 tests pasados.

VEREDICTO: CAMBIOS
