# Crítica Codex 1 de registro-tls-r4 (2026-12-04 04:10, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

No encontré defectos reales en el plan de `registro-tls-r4`; lo apruebo para sellar.

Bash quedó bloqueado por el hook a mitad de la revisión. Comprobé con comandos la reversión de `cert()` y el diff de la Tarea 2; el resto lo revisé leyendo los archivos.

**Comprobado con comandos** (en un directorio temporal, sin tocar el worktree):
- **Reversión python de la Tarea 2:** sobre `HEAD:tests/registro-tls-revisar.bats`, el texto nuevo de `cert()` aparece exactamente 1 vez y el viejo 0 veces.
- **Diff esperado de la Tarea 2:** cada archivo cambia `2 insertions(+), 5 deletions(-)`, que suman ` 2 files changed, 4 insertions(+), 10 deletions(-)`, igual a lo que exige el guion en `plan.md:297`.
- **El rojo de la Tarea 2 falla por el motivo pedido:** el test estático hace `grep -rnE '-not[_](before|after)' tests` y muestra las líneas encontradas. Por eso `not_before` aparece en la salida y la comprobación de `plan.md:306` se cumple. El patrón `[_]` no se encuentra a sí mismo.
- **El rojo de la Tarea 2 corresponde al de r3:** el estado reconstruido es `3c62c8a^` más el test nuevo; el diff contra ese padre solo añade el `@test` estático.

**Comprobado por lectura:**
- **Tarea 3:** `.yamllint:12` y `.ansible-lint:6` tienen una línea cada uno, así que volver a `3c62c8a` da ` 2 files changed, 2 deletions(-)`, como pide `plan.md:324`.
- **CI:** `ci.yml:165-166` corre `ansible-lint` sin opciones, igual que el verde `t3b`.
- **Makefile:** los objetivos `hooks` (`Makefile:61`) y `shellcheck` (`Makefile:96`) existen.
- **Comandos de `verificar.sh`:** los del guion coinciden literalmente con los del cuerpo del plan en las tareas 1, 2 y 3 y en el final local. En cada rojo y su verde el comando es idéntico.
- **Restauraciones:** cada rojo restaura con `trap EXIT` y además de forma explícita, y el bloque comprueba al final que el árbol quedó limpio.
- **Salida de `verificar.sh --rojo`:** sale 0 si el comando falla y 1 si pasa, así que funciona bien con `bash -euo pipefail`.
- **Lo que no corre el guion:** no hay docker, `gh`, ssh, secretos ni commits. El final remoto queda fuera de los bloques `guion`.

**Lo que no pude comprobar:**
- Que el rojo `t1` de la Tarea 1 falle solo en el test de migración. Me apoyo en la afirmación del plan (igual que en r3), y en todo caso el guion lo deja anotado en `reporte.md` si no sale así.
- Por lectura, las diferencias de la Tarea 1 contra `d0bc7b7`.

**Una observación, no es objeción:** `ansible-lint` sin `--offline` puede llamar a `ansible-galaxy collection install -r requirements.yml` y conectarse a galaxy.ansible.com. Es un registro público, no un servidor de producción, y solo escribe en `.ansible/`, que está ignorado. Lo que sí implica es que el verde de `t3b` depende de tener red y de las versiones que resuelva Galaxy.

VEREDICTO: APROBADO
