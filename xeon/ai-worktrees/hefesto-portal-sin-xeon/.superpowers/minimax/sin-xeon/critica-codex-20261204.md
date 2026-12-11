# Crítica de Codex (gpt-5.6-luna, codex exec -s read-only), 2026-12-04, veredicto literal

1. El agregador no cubre `consola.yml`: el plan admite que ese workflow corre en PR pero queda fuera de «CI listo» (`plan.md:215-216`, `plan.md:363-368`; `.github/workflows/consola.yml:43-47,58-67`). Un PR puede tener `CI listo` verde y fallar consola. Corrección: incluir consola en el workflow agregado o exigir explícitamente ambos checks en el ruleset y probarlo.

2. «CI listo» no detecta vulnerabilidades de Trivy: `seguridad` conserva `continue-on-error: true` y Trivy usa `--exit-code 0` (`plan.md:367-368`; `.github/workflows/ci.yml:262-264,286-287`). Corrección: decidir explícitamente si seguridad bloquea; si debe bloquear, eliminar ambos report-only y añadir un caso de aceptación que simule ese fallo.

3. La verificación remota falla tal como está escrita. `verificar.sh` ejecuta el comando en un `bash -c` separado (`verificar.sh:163-175`), pero el plan usa `$S` sin exportarlo dentro del comando (`plan.md:350,361`). Se expandirá vacío. Corrección: usar la ruta absoluta de `ci-github.sh` o incluir `S=...` dentro de la cadena entrecomillada.

4. `RunnerDeCiFijoTest` permite runners no contemplados: solo reconoce como hospedados valores que empiecen por `ubuntu|windows|macos`, y exige únicamente `>=6` hospedados (`plan.md:302-318`). Un job adicional con `runs-on: linux-custom` podría pasar. Corrección: afirmar para cada job que no sea despliegue exactamente `ubuntu-24.04`, y para despliegue exactamente `['self-hosted', 'isla-portal']`.

5. Las tareas modifican PHP pero no incluyen Pint antes de los commits (`plan.md:242-249,338-345`). El CI remoto sí lo comprueba (`.github/workflows/ci.yml:158-159`), demasiado tarde para el constructor. Corrección: añadir `vendor/bin/pint --dirty --format agent` antes de cada commit, con salida esperada código 0.

CRITICA: OBJECIONES
