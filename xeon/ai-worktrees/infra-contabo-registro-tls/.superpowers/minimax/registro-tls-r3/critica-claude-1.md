# Crítica Codex 1 de registro-tls-r3 (2026-12-04 03:58, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

No encontré defectos reales en el plan. Revisé el plan completo, `construir-b.py` y los archivos que cita. El hook bloqueó `git`, así que no pude abrir objetos del historial.

**Lo que comprobé**
- **Comandos de verificación:** los diez comandos de `verificar.sh` del guion (rojos t1, t1e, t2 y t3; verdes t1 a t1e, t2, t2b, t3, t3b y t3c; los dos del final) son idénticos a los del cuerpo del plan.
- **Texto que reemplazan los bloques python:** las líneas 33-34 de `tests/registro-tls-islas.bats` y 25-26 de `tests/registro-tls-revisar.bats` calzan carácter por carácter con lo que buscan los bloques. Lo mismo `ignore: |\n  *.sops.yaml\n` en `.yamllint:10-11` y `  - "*.sops.yaml"\n` en `.ansible-lint:5`. Cada texto aparece una sola vez.
- **Conteos de `git diff --stat`:**
  - Tarea 2: el test nuevo más su línea en blanco suman 18 inserciones, y el cambio en `servidor()` da 5 inserciones y 2 borrados.
  - Tarea 3: el cambio da «2 files changed, 2 insertions(+)», sin borrados, así que la frase se imprime tal cual.
- **Rojo de la Tarea 2:** en `tests/` solo hay dos líneas con `-not_before` (`:34` y `:26`); las cabeceras `<not_before>` no llevan guion. El patrón `-not[_](...)` no calza con su propio texto. Las tres comprobaciones con `grep -qF` miran solo el cuerpo extraído con `sed` y calzan con el texto nuevo. El rojo falla por el motivo pedido y el verde no pasa sin el cambio.
- **Envoltura de `openssl`:** la de `registro-tls-ayudante.bash` solo registra los argumentos y el modo de los archivos `-out`; no filtra subcomandos, así que `openssl ca` pasa igual. `tests/stubs/openssl` no existe y `$RAIZ` sale de `ayudante.bash:2`.
- **Restauraciones:** los rojos de la Tarea 1 restauran con `trap` y explícitamente, y comprueban el árbol limpio antes y después. Hay un `status --short` excluyente antes de cada commit con `--only`.
- **Seguridad:** no hay docker, `gh`, ssh ni red en los bloques del guion, ni ningún secreto. El final remoto queda fuera del guion. `make shellcheck` existe (`Makefile:96`).

**Lo que no comprobé** (el hook bloqueó `git`):
- Que las versiones de `d0bc7b7` de `tests/hefesto-islas.bats` y de los tres YAML de islas difieran de HEAD. Si no difieren, el bloque falla cerrado en `test "$(git diff --name-only HEAD)" = …`; no es un falso verde.
- Los SHA completos de los padres del merge que compara el bloque 0. Si no coinciden, el guion también para.

VEREDICTO: APROBADO
