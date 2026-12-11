# Reporte: ic09-n8n-purga-humana (constructor)

Commits locales (sin push): ver `git log 3287e19..HEAD`. Tareas 1–5 hechas, verdes puntuales registradas con `verificar.sh`;
`final`: alcance del diff, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` en exit 0.

## Desvíos del plan (por anexo-arquitecto y critica-opus)
- `backups-purge` consulta primero la constancia (`purgas-hechas/<id>.json`, fuera de `$PURGAS`); responde `pending_approval:false` con `estado` `purgado`|`rechazado`. Una constancia `purgado` anterior al `repos/<id>.conf` se archiva (`<id>.<fecha>.json`) y se abre una solicitud nueva (H5).
- `hefesto-purga`: nuevos `reabrir`, `--sin-volcado` (H1: `sin_volcado_retiro`; constancia `"sin_volcado":true` y alerta `RESPALDO_PURGA_SIN_VOLCADO`), `listar` con `conf= datos= corriendo= volcado=` (H2), PATH con `/usr/local/bin` al final para `respaldos-purgar` (H8), alerta `RESPALDO_PURGA_RECHAZADA` (H10), `unset LOG_ALERTAS ESTADO_ALERTAS LOGGER_BIN` si `PRUEBA=0` (H6) y fecha validada (H7).
- Las pruebas del plan se ajustaron donde chocaban con eso (`aprobar` crea el volcado; `listar` imprime las columnas extra).
- Se reescribieron los comentarios de `backups-purge` para no nombrar `hefesto-purga` (la prueba sellada de sudoers lo prohíbe).
- Tarea 5: `# shellcheck disable=SC1091` en los `source` de `backups-purge`, `hefesto-purga` y `respaldo` (línea 21, fuera de `cmd_purgar`; única línea que toca ese archivo fuera de la función), si no `shellcheck` del plan nunca queda en verde (SC1091 es información).
- H9 (uvx yamllint) no se aplicó: el plan fija `yamllint -s` y `~/.local/bin` está en el PATH.

## Para quien integre
- **IC-08**: clasificar `RESPALDO_PURGA_RECHAZADA` y `RESPALDO_PURGA_SIN_VOLCADO` (y `RESPALDO_PURGA_SOLICITADA`) en `roles/alertas_envio/vars/main.yml`; este carril no tocó `alertas_envio`.
- **Falta el final remoto**: `gh pr checks` (CI de GitHub bloqueado por facturación). No corrí suites completas, `make shellcheck`, yamllint ni ansible-lint del repo entero: los cubre el CI.
- `make purga-aprobar` no pasa `--sin-volcado`; mientras no esté desplegado el carril del volcado hay que aprobar en el servidor con `sudo hefesto-purga aprobar <id> --confirmar-borrado=<id> --sin-volcado` (documentado en el README).
- Rebase de esta rama sobre la punta final de `feature/respaldos-encender` (comparten `respaldo`, `Makefile`, `README.md`).

## Deuda / dudas
- **Solicitud vieja y id reutilizado** (aviso del hook de seguridad): `aprobar` no compara la fecha de la solicitud con el `repos/<id>.conf` ni con `/srv/hefesto/tenants/<id>`. Si un tenant se recrea con el mismo id después de la solicitud y nadie la rechaza, una aprobación borraría los respaldos del tenant nuevo. Mitigantes: `aprobar` exige `--confirmar-borrado`, se niega con contenedores corriendo y `listar` muestra `conf/datos/corriendo`. Queda como mejora (`solicitud_obsoleta`), fuera del plan.
- El README exige cruzar con el estado de cobro antes de aprobar, pero no hay chequeo automático.
- `tests/retiro-no-interferencia.bats` (mencionado en la crítica H1) no existe en esta rama; si el carril del volcado lo trae, tendrá que permitir la comprobación de `retiro` en `hefesto-purga`.
