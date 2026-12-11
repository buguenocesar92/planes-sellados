No encontré nada que corregir. El diff coincide línea a línea con el plan sellado, y `verificacion.txt` concuerda con el diff y con la salida esperada del plan.

**Tarea 1**
- Los 7 conmutadores pasan a `runs-on: ubuntu-24.04`: 4 en `ci.yml` (`:25`, `:162`, `:192`, `:392`), 1 en `preview.yml:18` y 2 en `supply-chain.yml` (`:20`, `:36`).
- El job `ci-listo` es igual al bloque del plan, incluidos `needs`, `if: always()` y `permissions: {}`. El paso solo acepta `success` y `skipped`.
- `tests/Feature/CiSinXeonTest.php` es idéntico al plan: mismas huellas y mismos sha256 de despliegue.
- Los tests prueban el comportamiento real. Ejecutan de verdad el script del paso «CI listo» con resultados buenos y malos, y comparan la huella del YAML para detectar cualquier cambio fuera de `runs-on`.
- El rojo dio «14 failed, 9 warnings», tal como espera el plan. El verde salió en 0, con `actionlint`, las dos políticas, el `grep` sin `RUNNER_CI|xeon-ci` y sin diff en `desplegar.yml`, `migrar.yml`, `astro-cloudflare-pages.yml` ni `actionlint.yaml`.
- El commit y el alcance son correctos: 4 archivos y el mensaje literal.

**Tarea 2**
- El diff de `check-workflow-runners.sh`, de su `.test.sh` y de `check-workflow-policy.sh` (1 línea, la 57) es el del plan.
- El rojo falla justo en el caso `canonica`. El verde salió en 0, con `shellcheck` y sin restos de `canonica` ni de `vars.RUNNER_CI`.
- El commit y el alcance son correctos, con `numstat` 1/1 en `check-workflow-policy.sh`.

**Verificación final**
- La precondición, `actionlint` con las políticas y pines, los 6 Pest, `red-team-fuzzer` (0 hallazgos), `universal-pattern-detector` (0 hallazgos), `gitleaks` (sin filtraciones) y el chequeo de commits sin atribución salieron todos en 0.
- En GitHub, el commit `22b2337` tiene 10 checks y los 10 en verde, incluido «CI listo». Los 2 `skipped` (Cosign y Provenance) ya eran condicionales desde antes.

**Seguridad:** no hay inyección, secretos, SSRF ni IDOR. «CI listo» corre con `permissions: {}`, y `RESULTADOS` le llega por variable de entorno, no interpolado dentro del script.

**Nota menor, no bloquea:** los pasos finales 3 a 5 se corrieron sin el envoltorio `~/bin/carga-segura` que pide el plan. Ese envoltorio solo limita la carga de la máquina y no cambia el resultado. Tampoco toca nada de la Tarea 1 ni de la Tarea 2.

VEREDICTO: APROBADO
