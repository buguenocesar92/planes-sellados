Revisé la entrega contra el plan sellado. El primer commit cumple; los dos siguientes se salen del plan y dejan en falso varias verificaciones que ya habían pasado.

El commit `5bacf5d` hace lo que pide la Tarea 1. Los SHA de los workflows coinciden con la tabla del Diagnóstico. Antes de él quedaron en `verificacion.txt` el rojo esperado (los 3 tests fallan) y luego el verde (3 pasan). Corren los 56 tests de regresión y pasan los criterios finales 1–11. Pero esa corrida final se hizo solo sobre ese commit: el log de gitleaks dice «1 commits scanned». Los dos commits que siguen (`71db0d9` y `0b82cac`) reemplazan el checker y cambian el test, `ci.yml` y `.gitleaks.toml` sin que haya un plan sellado nuevo. Con el HEAD actual, varios criterios de aceptación del plan ya no se cumplen.

1. **`tests/Feature/PoliticaDeWorkflowsTest.php:21`**: el test fija el checker con sha256 `1dbe9c20…`. El plan (1.1, línea 130, y Diagnóstico, línea 21) exige `dd77136e…`, el blob `ed5936f9…` de hefesto-scaffold@`3fb00346`. El test tampoco tiene el contenido exacto que pide 1.1: agrega un cuarto test (el del pin) y reescribe el tercero (dos checkouts, `ci-listo`).
   - **Corrección:** hay dos salidas. Una es volver al checker y al test del plan sellado. La otra, si el cambio a `1dbe9c20` es intencional (en el mensaje de `71db0d9` se describe el checker viejo como fail-open), es que el arquitecto replanifique y selle un plan nuevo con ese canónico, su commit de origen en hefesto-scaffold, los archivos extra y los criterios ajustados. No se puede aprobar un checker de seguridad cuyo hash no está en un plan sellado.

2. **Archivos fuera de alcance.** El plan (1.6 y criterio final 8) admite exactamente cinco archivos, y el HEAD trae además:
   - `tools/security/check-workflow-policy.test.sh`
   - `tools/security/check-workflow-policy.canonico.test.sh`
   - `tools/security/check-workflow-policy.sha256`
   - `tools/security/workflows-declarados.txt`
   - `.gitleaks.toml`

   Con el HEAD actual el criterio 8 sale distinto de 0.
   - **Corrección:** quitar esos archivos, o incluirlos en el plan nuevo del ítem 1.

3. **`.gitleaks.toml:28-35`**: agrega una excepción para `vendor/` (la línea exacta de la regla queda fuera del diff que leí). Es un cambio en la configuración del escaneo de secretos que el plan no pide. Además, `## Fuera de alcance` excluye cualquier cosa fuera de `.github/`, el checker y su test.
   - **Corrección:** revertirlo en este PR. Si hace falta, que vaya en un PR propio con su justificación.

4. **`.github/workflows/ci.yml:39-84` (job `politica`)**: no coincide con 1.3 b.2. El plan pide `timeout-minutes: 5`, un solo checkout y un único `run: bash tools/security/check-workflow-policy.sh`. Lo que hay es `timeout-minutes: 10`, un `concurrency` propio, dos checkouts (`base` y `candidato`) y tres pasos `run`, dos de ellos con `if: hashFiles(...)`. Con esto fallan el test 3 del plan (espera `timeout-minutes` = 5 y que el primer paso tenga `run: bash tools/security/check-workflow-policy.sh`) y el criterio final 10, porque entran líneas `+` que no están en la lista permitida.
   - **Corrección:** dejar el job exactamente como lo pide 1.3 b.2, o recogerlo en el plan nuevo del ítem 1.

5. **`.github/workflows/ci.yml:192-146 del diff` (job `seguridad`)**: se quita `continue-on-error: true` del job y se agrega a los dos pasos de Trivy. El plan dice: «Nada más cambia en `ci.yml`: ni `runs-on`, ni timeouts, ni pasos, ni comentarios». Ese cambio suma una línea `-` que no es un `uses:`, así que el conteo de borrados del criterio 10 deja de ser 12.
   - **Corrección:** revertirlo, o justificarlo en el plan nuevo.

6. **`.github/workflows/ci.yml:441-463` (job nuevo `ci-listo`)**: el plan dice explícitamente que «`ci.yml` no tiene job “CI listo”, así que no hay `needs` que tocar» y no pide crear uno. Es un cambio fuera de alcance, y además tiene que ver con la protección de rama: marcar checks requeridos también está fuera de alcance.
   - **Corrección:** quitarlo, o incluirlo en el plan nuevo junto con el cambio de protección que lo hace útil.

7. **Evidencia desactualizada en `verificacion.txt`**: los criterios finales 8, 9, 10 y 11 solo se corrieron sobre `5bacf5d`. Después de `71db0d9` y `0b82cac` solo hay comandos que el plan no define: `sha256sum -c` contra `1cd58594`/`1dbe9c20`, las suites `.test.sh`, `git diff --name-only HEAD` y otros. Además, en el último bloque rojo→verde el rojo falla por un hash y por el contenido de `ci.yml`, no por la falla esperada que exige 1.2.
   - **Corrección:** una vez resuelto el ítem 1, correr de nuevo con `verificar.sh … final` todos los criterios del plan vigente (1–11, o los del plan nuevo) sobre el HEAD final y anexar la salida.

8. **Falta un dato para decidir**: no hay registro de que el arquitecto haya pedido o aprobado el cambio de canónico a `1cd58594` y luego a `1dbe9c20` (hefesto-scaffold `fix/checker-canonico-robusto`, commit `7453387d`). Tampoco se puede comprobar desde aquí que `1dbe9c20` sea de verdad el blob de ese commit.
   - **Corrección:** que el plan nuevo indique el commit y el blob de origen y el sha256 esperado, con un paso de obtención que se pueda verificar, igual que 1.3 a.

Sobre seguridad, no encontré inyección, secretos ni SSRF en el diff:
- Los `${{ … }}` del job nuevo van por `env` o por `with: ref`, no se meten en un `run`.
- Los permisos de nivel superior son `contents: read`.
- `persist-credentials: false` está en los checkouts nuevos.

VEREDICTO: CAMBIOS
