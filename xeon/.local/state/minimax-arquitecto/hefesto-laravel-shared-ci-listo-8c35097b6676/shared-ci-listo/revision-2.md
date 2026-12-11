La implementación cumple el plan, sin cambios fuera de alcance.

**Criterios de la Tarea 1**
1. **YAML válido y job `ci-listo` correcto:** `ci.yml:155-161` tiene `name: CI listo`, `if: always()` y `permissions: {}`. El bloque coincide byte a byte con el de la Decisión del plan.
2. **`needs` completo:** `ci.yml:158` es `[test, test-mariadb, test-pgsql]`, exactamente los tres jobs del archivo (`ci.yml:13`, `:43`, `:104`). No sobra ni falta ninguno.
3. **Resultados permitidos:** el `case` deja pasar solo `success|skipped`; cualquier otro valor cae en `*)`, que hace `exit 1`. `check.py` ejecuta el paso con bash en 8 combinaciones, y la verificación registrada dice «paso correcto en 8 casos».
4. **Jobs previos intactos:** el diff de `ci.yml` solo agrega 21 líneas (hunk `@@ -149,3 +149,24 @@`, sin líneas `-`). Las líneas 1-151 quedan sin tocar.
5. **CHANGELOG:** `CHANGELOG.md` agrega `### Cambiado` bajo `## [Sin publicar]`, con la línea textual del plan.

**Evidencia en `verificacion.txt`**
- **Rojo:** sale 1 por la razón correcta («FALLA 1: no hay job ci-listo»).
- **Verde:** sale 0 y reporta OK en los cinco criterios.
- **actionlint final:** sale 0.
- **`red-team-fuzzer`:** sale 0, sin hallazgos.
- **`universal-pattern-detector`:** sale 0, sin hallazgos.

Los bloques están todos cerrados y son coherentes con el diff.

**Alcance y seguridad**
- **Alcance:** un solo commit (`947a573`) que toca solo `.github/workflows/ci.yml` y `CHANGELOG.md`, con el mensaje del plan. El working tree está limpio y `check.py` no se commiteó.
- **Seguridad:** el job nuevo no tiene secretos ni permisos (`permissions: {}`). `needs.*.result` pasa por `env` y no se interpola en el script, así que no hay riesgo de inyección de expresiones. Las credenciales `secret` de los servicios de prueba ya estaban antes y no forman parte de este cambio.

**Lo que queda para el arquitecto:** correr la CI remota con `ci-github.sh` y comprobar que «CI listo» aparezca en verde en `gh pr checks`. El riesgo de merge queue (disparador `merge_group`) queda pendiente, tal como lo dice el plan.

VEREDICTO: APROBADO
