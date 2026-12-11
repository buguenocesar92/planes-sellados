Revisé el diff contra el plan sellado, línea por línea, y no encontré nada que corregir.

**Implementación (`.github/workflows/ci.yml`)**
- La línea 12 quedó como `runs-on: ubuntu-24.04`. El conmutador `RUNNER_CI`/`self-hosted`/`xeon-ci` ya no está.
- El job `ci-listo` coincide carácter por carácter con el bloque del plan: `name`, `if: always()`, `needs: [tests]`, `timeout-minutes: 5`, `permissions: {}`. El paso `run` lee la variable de entorno `RESULTADOS`; la expresión `${{ }}` no se interpola dentro del script, así que no hay vía de inyección.
- No cambió nada más (`on`, `permissions`, `concurrency` y los pasos de `tests` siguen iguales).

**Test (`tests/test_ci_sin_xeon.py`)**
- Su contenido es idéntico al bloque del plan.
- Prueba comportamiento real: extrae el script del paso `run` y lo ejecuta con bash. Los casos `success`/`skipped` deben salir con 0 y los casos `failure`/`cancelled` con 1.
- También revisa que `needs` sea exactamente el conjunto de los demás jobs y que ningún workflow mencione el Xeon.

**Evidencia en `verificacion.txt`, contrastada con el diff**
- **Rojo:** 8 casos fallan por aserción, incluido «ci.yml no tiene el job ci-listo». Es coherente con la base, que no tiene ese job.
- **Verde:** 29 casos pasan, y Ruff, actionlint y el `git grep` de `.github` salen limpios.
- **Alcance:** 1 commit y 2 archivos. `log.txt` lo confirma: el mensaje es el literal del plan, en español y sin atribución a IA.
- **Verificación final:**
  - La precondición y actionlint con Ruff salen en 0.
  - La suite completa da 978 pasados, la misma cifra del ensayo del plan.
  - red-team-fuzzer, universal-pattern-detector y gitleaks salen con 0 hallazgos.
  - El chequeo de rango y árbol limpio sale en 0.
  - En GitHub, sobre `98aaf15`, que es el commit del log, «CI listo» y `tests` salieron en verde.

**Seguridad y alcance**
- No hay secretos, SSRF, IDOR ni cambios fuera de los dos archivos autorizados.
- `.superpowers/` no aparece en el rango.

VEREDICTO: APROBADO
