**Revisión ronda 1 — seg-asterisk-lab-r4**

Queda un cambio pendiente: el punto final del README que pide el plan no se hizo. El resto cumple.

1. `infra/asterisk/README.md:20` — el commit `274fdc5d` solo toca `CUTOVER_GTD.md` y `tests/humo.sh`; la línea de **Transporte** sigue terminando en `` `100.64.0.0/10` `` sin punto, y la siguiente arranca con «Con otra cosa…». El plan cita `README.md:199`, pero el archivo tiene 53 líneas: la línea real es la 20. Corrección exacta: que termine en `` …o una IP de la tailnet `100.64.0.0/10`. `` y commitear solo esa ruta (`git commit --only -- infra/asterisk/README.md`), sin tocar nada más.

Lo demás lo contrasté contra el diff y el código:

- **`CUTOVER_GTD.md:5`**: ya no dice «y la red Tailscale», nombra `GTD_SBC_IP/32` y dice explícitamente que no se amplía. La verificación del `grep` tiene su rojo (exit 1) y su verde (exit 0).
- **`humo.sh:76-82` (c2)**:
  - Busca `master.db` y `*.db` además de `Master.csv`, `cdr-*` y `cel-*`.
  - Corre `module show like cdr_` y `cel_`, y falla si hay una línea `Running` o un conteo distinto de cero.
  - Exige `(none)` en `cdr show status`; es una comprobación positiva, así que una salida vacía falla.
- **`modules.conf.tpl`**: sin cambios, coherente con que el humo no encontró módulos cargados.
- **`verificacion.txt`**: están todos los comandos del plan (tarea 1 y final), con exit 0 y bloques cerrados. Las cuatro líneas `ok` nuevas del humo coinciden con el código, bats da 42/42 y los dos escáneres salen sin hallazgos.
- **Alcance y seguridad**: nada fuera de `infra/asterisk`, sin secretos, y el humo sigue sin leer ni imprimir claves.

No hay corrida en rojo del humo extendido. Es esperable: el plan solo preveía rojo si aparecía un módulo cargado, y no apareció.

VEREDICTO: CAMBIOS
