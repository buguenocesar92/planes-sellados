La implementación de MiniMax cumple el plan de ci3, sin nada que corregir. La revisión anterior aprobó sin ítems pendientes, así que esta ronda no tiene ítems [REPETIDO]. No ejecuté nada; contrasté el diff, el código del worktree y el log.

**Cambio en `.github/workflows/ci.yml:87-92`.** El paso `- name: shellcheck` quedó dentro del job `deploy`, justo antes de `- name: Dependencias`. El texto, la indentación y el `if ! command -v shellcheck` coinciden exactamente con el plan. El paso hereda el `working-directory: deploy` del job, lo que no cambia nada porque solo instala con apt. Los permisos siguen en `contents: read`, las acciones siguen fijadas por SHA y no se introducen secretos.

**Test en `scripts/tests/ci_workflow.bats:115-121`.** Es idéntico al del plan y está al final del archivo, sin tocar los demás tests. Prueba el comportamiento pedido:
- Aísla el bloque `deploy`: el rango de `sed` termina en el siguiente job, `web:`.
- Exige la línea de instalación con apt dentro de ese bloque.
- Exige que `- name: shellcheck` aparezca antes de `- name: pytest`.

Además detecta la ausencia del paso: el rojo previo falló justo en la instrucción `grep -qF` de la línea 117.

**Verificación (`verificacion.txt`).** Coincide con lo que exige el plan:
- **Rojo:** 13 de 14 tests en verde y solo el 14 en rojo, con `exit=1`.
- **Verde de la tarea 1:** los 36 tests de bats, `actionlint` y `shellcheck`, con `exit=0`.
- **Verificación final:** bats y `actionlint` con `exit=0`; `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`, ambos con 0 hallazgos y `exit=0`.

Los resultados son coherentes con el diff. Que `universal-pattern-detector` analizara 0 archivos es esperable, porque solo cambiaron YAML y bats. Que `red-team-fuzzer` reporte 5 archivos se explica por lo no commiteado en `.superpowers/`, que está fuera del commit.

**Alcance y commit.** Hay un solo commit, `37827d7`, que toca solo los 2 archivos permitidos. El mensaje está en español, explica el porqué y no tiene atribución a IA. No se tocaron `deploy/tests` ni la imagen de las VMs.

**Seguridad.** No hay inyección: el paso no interpola ninguna expresión `${{ }}`. Tampoco hay SSRF ni secretos; el único efecto es una instalación con apt en la VM efímera del CI, igual a la que ya hace el job `scripts`.

VEREDICTO: APROBADO
