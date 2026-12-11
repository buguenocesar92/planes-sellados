# Reporte ic08-alertas-salen-r2

Las Tareas 1 y 2 ya estaban implementadas (39dd986, 2fe56e6, con H1–H7 de critica-opus.md y los tipos extra del anexo).
No se reescribieron: se rehizo la evidencia desde cero en este slug.

- Tarea 1: rojo con la base 9c99062 en `vars/main.yml` (borrado), `envio.env.j2` y `alerta-enviar`; verde tras restaurar HEAD.
- Tarea 2: rojo con la base en `scripts/alertas-listo.sh` (borrado), `Makefile` y `README.md`; verde tras restaurar HEAD.
  Ambos rojos fallan por el motivo esperado (8/8 `not ok` en la Tarea 2; en la Tarea 1 falta `vars/main.yml`). `git status` limpio tras cada tarea.
- Tarea 3: el comando literal salía 1 por SC1091 en `alerta-enviar` (shellcheck sobre archivo suelto). Corregido con
  `# shellcheck disable=SC1091` (commit ae436a1); el mismo comando exacto quedó en verde (60 pruebas bats, yamllint, shellcheck).
- final: alcance liviano (no toca `group_vars/` ni `tests/multi-servidor.bats`), red-team-fuzzer (0 hallazgos) y
  universal-pattern-detector (0 archivos analizados: no prueba nada).

## Pendiente para el CI / el arquitecto
- `make shellcheck`, yamllint del repo, `tests/alertas.bats`, `tests/monitoreo.bats`, suite completa: job Tests del PR.
- Tercer comando de `final` (`gh pr checks`): lo corre el arquitecto tras empujar y abrir el PR.
- IC-08 mitigado en código; abierto hasta que César encienda `alertas_envio_activo`. `make alertas-listo` hoy responde FALTA.
