# Crítica Codex 1 de observabilidad-encender-r4 (2026-12-04 04:49, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

**VEREDICTO: OBJECIONES.** Hay un defecto real, en la Tarea 11. Las Tareas 9 y 10 están bien.

**Lo que comprobé y está bien:**
- **Tarea 9:** cada cadena vieja aparece una sola vez. En `tests/hefesto-islas.bats:175-177` y `tests/multi-servidor.bats:121-123` los textos calzan. El dict resultante es Python válido y fija los tres valores en `False`, así que un `true` en el repo vuelve a romper el test. El rojo falla por la causa que da el CI: `:178` y `sobran` en `:157-160`.
- **Tarea 10:**
  - `vars_contabo` existe (`tests/ayudante.bash:152-164`) y los dos archivos ya cargan `ayudante`.
  - La copia se arma una vez por corrida de bats, así que la mutación sí se ve en el rojo.
  - Los comentarios nuevos no contienen `islas_lista` ni `group_vars/contabo/vars.yml`, así que el barrido (`:193`, `:200`) deja de contarlos.
  - Ningún otro test nuevo nombra la ruta, salvo `islas-canales-rol`, que ya está en `mixtos`.
  - El `trap` restaura `vars.yml` aunque falle el rojo por mutación.
- **Comandos:** los de `verificar.sh` del guion coinciden literalmente con los del cuerpo en las Tareas 9, 10 y 11. No hay Docker ni fugas de secretos.

**El defecto (Tarea 11):** sus verdes corren los linters del repo entero en local, y `ansible-lint` sin `--offline` sale a la red.
- `ansible-lint` sin `--offline` prepara el entorno con `requirements.yml` vía `ansible-galaxy` y consulta si hay versión nueva. Eso contacta servidores externos, y el Xeon puede no tener red.
- El plan dice en `plan.md:150` y `plan.md:1474` que «la suite completa, los linters del repo entero… los corre el CI del PR; en local solo los archivos de este plan».
- `ansible-lint` y `make shellcheck` no prueban nada de un cambio que solo parte dos comentarios YAML. Si fallan por diferencias de versión con el CI (2.21.6 frente a 2.21.5), el guion se detiene sin motivo.

1. Corrección en `plan.md:1764-1773` (cuerpo de la Tarea 11) y en las líneas `verificar.sh … 11 …` de `plan.md:2491`, `:2529`, `:2533` y `:2535` (guion):
   - Rojo y primer verde: cambiar `yamllint -s .` por `yamllint -s docs/plantillas/dedicado/vars.yml recuperacion/llaves.ejemplo.yaml` (mismo texto en ambos).
   - Borrar los verdes `t11b` (`ansible-lint`) y `t11c` (`make shellcheck`), con su línea `carga-segura …-espera` delante, en el cuerpo y en el guion. Esos jobs los cubre el job «Lint» del PR, que ya exige el final remoto (`plan.md:1463`).
   - Cambiar la frase de `plan.md:1775` por: «yamllint solo sobre los dos archivos cambiados; ansible-lint y shellcheck los corre el job Lint del PR».
   - Si se decide mantener `ansible-lint`, como mínimo usar `ansible-lint --offline` en el cuerpo y en el guion, idéntico en ambos.

VEREDICTO: OBJECIONES
