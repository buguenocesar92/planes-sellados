# Crítica Codex 1 de alertas-wg-clasificar (2026-12-04 05:19, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

Hay objeciones: el verde de la Tarea 1 no pasaría tal como está el plan, y tampoco pasaría el CI.

**Lo que está bien**
- El extractor de `tests/alertas-destino.bats:18` encuentra las líneas `printf '%s WG_…` de `wg-revertir:11` y `:20`.
- El rojo con `-f "catálogo"` falla por el motivo pedido: en `:91` por los dos `SIN_CLASIFICAR`, y en `:100` por `faltan`.
- `make hooks` existe (`Makefile:60`).
- Los reemplazos con `python3` exigen que el texto aparezca una sola vez, y las dos anclas son únicas.
- Los comandos de `verificar.sh` del guion coinciden con los del cuerpo del plan.
- No hay Docker, ni red, ni secretos.

**Defectos**

1. **El verde de la Tarea 1 falla (`plan.md:26-29`, guion `:82-94`).** El test `tests/alertas-destino.bats:157` exige que `INMEDIATAS_DEFECTO` en `roles/alertas_envio/files/alerta-enviar:34-41` sea exactamente `alertas_envio_criticas`, en el mismo orden. El plan agrega los dos tipos solo en `vars/main.yml`. Por eso el comando verde de `:34`/`:93`, que corre todo `alertas-destino.bats`, sale distinto de 0, y el guion se bloquea.

2. **El CI seguiría en rojo y el verde local no lo detecta.** `tests/alertas-envio.bats:456` compara con `grep -qx` la línea `ALERTAS_ENVIO_INMEDIATAS` renderizada con la lista literal completa, `… RESPALDO_PURGA_SOLICITADA AIDE_BASE_ACEPTADA …`. Insertar los dos tipos rompe ese test, que no está en el comando verde.

3. **El commit y la verificación final quedan cortos (`plan.md:37`, `:41`, guion `:97` y `:101`).** Al corregir 1 y 2 cambian tres archivos, no dos. El commit y la comprobación de `git diff --name-only` tienen que incluirlos.

VEREDICTO: OBJECIONES
1. `plan.md:26-29` y guion `plan.md:82-91`: agregar un tercer reemplazo exacto en `roles/alertas_envio/files/alerta-enviar`. El texto `RESPALDO_PURGADO RESPALDO_PURGA_SOLICITADA \` pasa a `RESPALDO_PURGADO RESPALDO_PURGA_SOLICITADA WG_REVERSION_FALLIDA WG_REVERTIDO \`, con `assert count == 1`. Así se mantiene el mismo orden que en `vars/main.yml`, como exige `tests/alertas-destino.bats:157`.
2. `plan.md:23-25` y guion `plan.md:67-74`: agregar un reemplazo exacto en `tests/alertas-envio.bats:456`. El texto `RESPALDO_PURGA_SOLICITADA AIDE_BASE_ACEPTADA` pasa a `RESPALDO_PURGA_SOLICITADA WG_REVERSION_FALLIDA WG_REVERTIDO AIDE_BASE_ACEPTADA`, con `assert count == 1`. Además, sumar `tests/alertas-envio.bats` al comando verde de `plan.md:34` y del guion `plan.md:93`, con el mismo texto en ambos.
3. `plan.md:37` y guion `plan.md:97`: añadir `roles/alertas_envio/files/alerta-enviar` y `tests/alertas-envio.bats` a las rutas de `git commit --only`.
4. `plan.md:41` y guion `plan.md:101`: cambiar el valor esperado por `"roles/alertas_envio/files/alerta-enviar roles/alertas_envio/vars/main.yml tests/alertas-destino.bats tests/alertas-envio.bats "`, sin quitar el espacio final.
5. `plan.md:114` («Fuera de alcance»): aclarar que `alerta-enviar` solo cambia en `INMEDIATAS_DEFECTO`, para que no contradiga la tarea.
