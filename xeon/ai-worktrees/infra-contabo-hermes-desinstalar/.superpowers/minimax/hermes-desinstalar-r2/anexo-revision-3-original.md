**Revisión ronda 3: hermes-desinstalar-r2 (diff completo desde `d21aff7`, HEAD `46b281a`)**

La revisión anterior (`revision-2.md`) no dejó ítems abiertos, así que no hay ítems [REPETIDO]. Revisé el diff completo contra el plan y sus enmiendas, y lo crucé con `verificacion.txt` y con los tests.

**Lo que el plan pide y cumple el código**
- **Playbook** (`playbooks/hermes-retiro.yml:5-26`):
  - lleva `hosts: contabo`, `become`, `serial: 1` y `any_errors_fatal`;
  - el assert va en `tasks:` antes del `import_role` y comprueba el grupo, el inventario `inventario/produccion.yml` y `confirmar_retiro_hermes=si`;
  - el rol repite la confirmación como primera tarea (`preflight.yml:4-11`).
- **Orden fijo** (`tasks/main.yml`): preflight → detener → comprobar → respaldar → borrar → usuarios → verificar.
- **Comprobación sin margen** (`comprobar.yml`): usa `ps`, `pgrep -f`, un `pgrep -u` por cada usuario hermes que exista, y `lsof +D` o `fuser -v`. Si no hay ninguna de las dos herramientas, el play se detiene.
- **Respaldo** (`respaldar.yml`):
  - usa el repo `servidor` del rol `respaldos`; los nombres de variables coinciden con `roles/respaldos/vars/main.yml:72-78`;
  - no hace `restic init`;
  - se detiene si `respaldos_activo` está apagado o si faltan sus archivos;
  - comprueba que haya un snapshot nuevo y aplica `forget --tag hermes-retiro --keep-within 30d`.
- **Artefactos compartidos** (`/usr/local/bin/claude`, `/usr/local/bin/gh`, `managed-settings.json`): solo se borran si el `git grep`, `ps` y el contenido de las unidades systemd confirman que nadie más los usa. Ante cualquier duda se conservan.
- **Inventario del README del rol:** contrastado con el rol borrado en el diff (`usuarios.yml`, `codigo.yml`, `contencion.yml`, `herramientas.yml`, `secretos.yml`, `servicios.yml`, `estado.yml`), está completo. El rol original no creaba Docker, Caddy, firewall ni puertos TCP, y el retiro no los toca.
- **Tarea 2:**
  - el rol, los scripts, tests y docs indicados están borrados;
  - las referencias en `site.yml`, `vars.yml`, `Makefile`, `islas-vigia`, `hefesto-doctor.sh`, `.gitignore` y `.gitleaksignore` están quitadas;
  - las notas «Hermes fue desinstalado el 4-dic-2026» están puestas;
  - los tests de entidades conservan el candado sobre `roles/`, `scripts/` y `tests/servidor/`.
- **Seguridad:**
  - los secretos y el entorno de restic van con `no_log`;
  - no hay `rm -rf` y todo el borrado usa `file: state=absent`;
  - no hay secretos en el código;
  - `secretos.sops.yaml` no se toca;
  - los comandos van con `argv`, sin shell, salvo el `command -v`, que es fijo.
- **`verificacion.txt`:** coincide con lo que pide el plan.
  - **Tarea 1:** bats 15/15, `syntax-check` y `ansible-lint` en verde.
  - **Tarea 2:** `hermes-retirado` 3/3, `syntax-check` de `site.yml`, y `make lint` con shellcheck y gitleaks en verde.
  - **Suite completa:** 4 fallos en la rama, todos dentro de los 9 de la base; son los rojos de entorno ya conocidos.
  - **Tarea final:** los escáneres sin hallazgos.
  - Una corrida intermedia salió con `rc=64` (`verificacion.txt:47`), pero se repitió después correctamente (líneas 133 y 208).

**Observaciones que no bloquean (para el coordinador antes de aplicar)**
1. **El retiro se detendrá si hay datos en el servidor.** El comentario de `group_vars/contabo/vars.yml` dice que los respaldos siguen apagados (`respaldos_activo`), y la base tenía `hermes_activo: true`. Si Hermes dejó datos, el play parará en `respaldar.yml:17-25` antes de borrar. Es el comportamiento que pide el plan, pero hay que activar `respaldos` antes de aplicar.
2. **La retención de 30 días no se cumple sola.** El `forget --keep-within 30d` solo corre durante el retiro. El `respaldo forget servidor` diario agrupa por rutas, así que conserva el único snapshot `hermes-retiro` de su grupo y nunca lo borra. Cumple la enmienda 5 al pie de la letra, pero hará falta un `forget --tag hermes-retiro` manual pasado el mes.
3. **Falta probar que la salvaguarda deja pasar el caso bueno.** `tests/hermes-retiro.bats:286-319` solo prueba que rechaza. Ningún test confirma que el inventario de producción con la confirmación sí pasa el assert de `playbooks/hermes-retiro.yml:16`. Si esa comparación fallara siempre, se notaría recién al aplicar; como falla en cerrado, no pone nada en riesgo.
4. **`ps -eo user=` acorta los nombres largos a su UID numérico.** En el preflight de artefactos compartidos, un `claude` lanzado por `hermes-agente` podría pasar por un uso ajeno y conservar los binarios. Va en la dirección segura, y la detención de Hermes la cubre `pgrep -u`.

VEREDICTO: APROBADO
