La implementación de `red_interna` y sus tests verdes cumplen el plan, pero el diff incluye cambios fuera de alcance explícitamente prohibidos.

1. `tests/ayudante.bash:117-164` agrega utilidades ajenas al carril. El plan prohíbe tocarlo. Restaurar ese archivo a `637d5b2`; mantener los helpers nuevos únicamente en `tests/red-interna.bash`.

2. `roles/islas/defaults/main.yml:37-39,149-153`, `roles/islas/tasks/main.yml:322-372`, `roles/islas/files/islas-aislamiento:1` y `roles/islas/files/islas-prueba-fallida:1` agregan secretos opcionales y aislamiento vivo, no contemplados. Eliminar esos cambios/archivos; en `defaults/main.yml` conservar solo el comentario exigido para `0751`.

3. `Makefile:48-51,198-237`, `scripts/hefesto-desplegar.sh:1`, `scripts/desplegar-cf.sh:1` y `roles/islas/files/isla-operar:1` implementan `hefesto desplegar`, Cloudflare y operación remota, fuera del plan. Eliminar esos cambios y sus tests asociados.

4. `roles/tenants_host/files/hefesto-purga:1`, `roles/tenants_host/files/acciones/backups-purge:1`, `roles/respaldos/files/hefesto-restauracion:1` y `README.md:746-748,936-973` implementan la purga humana de respaldos, otro carril ajeno. Restaurar esos archivos y documentación al estado base.

5. `README.md:373-413`, `docs/islas-hefesto-ejemplo.yml:10-60`, `islas/control.yml:...`, `islas/portal.yml:...` y sus tests incorporan `hefesto desplegar`, `pg_portal_panel_reader` y cambios de ejemplos no relacionados. Eliminar esos hunks; conservar únicamente la fila de `red_interna`, su sección de rotación, plantilla y mención del runbook exigidas por este plan.

VEREDICTO: CAMBIOS
La implementación de `red_interna` y sus tests verdes cumplen el plan, pero el diff incluye cambios fuera de alcance explícitamente prohibidos.

1. `tests/ayudante.bash:117-164` agrega utilidades ajenas al carril. El plan prohíbe tocarlo. Restaurar ese archivo a `637d5b2`; mantener los helpers nuevos únicamente en `tests/red-interna.bash`.

2. `roles/islas/defaults/main.yml:37-39,149-153`, `roles/islas/tasks/main.yml:322-372`, `roles/islas/files/islas-aislamiento:1` y `roles/islas/files/islas-prueba-fallida:1` agregan secretos opcionales y aislamiento vivo, no contemplados. Eliminar esos cambios/archivos; en `defaults/main.yml` conservar solo el comentario exigido para `0751`.

3. `Makefile:48-51,198-237`, `scripts/hefesto-desplegar.sh:1`, `scripts/desplegar-cf.sh:1` y `roles/islas/files/isla-operar:1` implementan `hefesto desplegar`, Cloudflare y operación remota, fuera del plan. Eliminar esos cambios y sus tests asociados.

4. `roles/tenants_host/files/hefesto-purga:1`, `roles/tenants_host/files/acciones/backups-purge:1`, `roles/respaldos/files/hefesto-restauracion:1` y `README.md:746-748,936-973` implementan la purga humana de respaldos, otro carril ajeno. Restaurar esos archivos y documentación al estado base.

5. `README.md:373-413`, `docs/islas-hefesto-ejemplo.yml:10-60`, `islas/control.yml:...`, `islas/portal.yml:...` y sus tests incorporan `hefesto desplegar`, `pg_portal_panel_reader` y cambios de ejemplos no relacionados. Eliminar esos hunks; conservar únicamente la fila de `red_interna`, su sección de rotación, plantilla y mención del runbook exigidas por este plan.

VEREDICTO: CAMBIOS
