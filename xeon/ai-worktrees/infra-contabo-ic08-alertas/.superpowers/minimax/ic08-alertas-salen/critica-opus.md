## Plan 2: IC-08 `ic08-alertas-salen` (plan.md + anexo)

1. **Alta: el extractor no ve `AIDE_BASE_ACEPTADA`, y ese evento es una señal de manipulación.** Evidencia: `roles/integridad/files/aide-aceptar:19-20` arma `linea="AIDE_BASE_ACEPTADA …"` y la escribe con `printf '%s %s'`; ninguno de los cuatro patrones de plan.md:232-237 lo captura. El test "todo tipo … clasificado" pasa sin verlo, y un root que acepta la base de AIDE sale solo en el resumen. **Corrección:** agrega un patrón `linea="([A-Z][A-Z0-9_]+) ` (o `AIDE_BASE_ACEPTADA` a la lista de dinámicos) y pon `AIDE_BASE_ACEPTADA` en `alertas_envio_criticas`.

2. **Media: `PUERTOS_BASE_ACEPTADA` queda solo en el resumen.** Evidencia: plan.md:167 lo pone ahí. `alerta-puertos --aceptar` (alerta-puertos:25-29) borra lo ya alertado y fija una base nueva, que es justo lo que haría un intruso para ocultar un puerto. **Corrección:** muévelo a `alertas_envio_criticas` y agrégalo al conjunto `deben` del test de plan.md:324-327.

3. **Media: el test de "group_vars no quita críticas" no prueba la precedencia.** Evidencia: plan.md:339-353 pasa `vars/main.yml` y el override, ambos con `-e`, que tienen la misma precedencia. Solo prueba la unión en la plantilla. **Corrección:** agrega un test que exija que `alertas_envio_criticas` no esté en `defaults/main.yml` y sí en `vars/main.yml`, o que renderice el rol con un `group_vars` de fixture que defina `alertas_envio_criticas: []` y compruebe que las críticas siguen.

4. **Media: el plan dice "Cierra IC-08", pero producción sigue sin destino fuera del host.** Evidencia: `group_vars/contabo/vars.yml:40-42` sigue con `alertas_envio_activo: false` y el plan no lo toca (plan.md:8-11, 593-596). **Corrección:** cambia el cierre a "IC-08 queda mitigado en código y abierto hasta que César lo encienda", y anota en el reporte que `make alertas-listo` hoy responde FALTA.

5. **Baja: la verificación de la Tarea 3 puede fallar por PATH.** Evidencia: plan.md:585 llama `yamllint -s roles/alertas_envio` sin ruta. **Corrección:** usa `uvx --from yamllint yamllint -s roles/alertas_envio`.

6. **Baja: el extractor no cubre los tipos que llegarán con otras ramas, salvo los ya listados.** Evidencia: recorre solo `roles/*/files/*`, `*/*` y `templates/*.j2` (plan.md:239-240). Un `alerta VOLCADO_*` o `RESPALDO_PURGA_RECHAZADA` futuro rompe el test al integrar. **Corrección:** documenta en el README, junto a `tests/alertas-destino.bats`, que toda rama que agregue un tipo debe clasificarlo en `vars/main.yml` en el mismo commit.

7. **Baja: Ley 21.719, transferencia a un encargado extranjero.** Evidencia: las críticas nuevas mandan a Resend líneas con `ip=`, `usuario=` (LOGIN_SSH) e ids de tenant. **Corrección:** agrega en el README de «Envío de alertas por correo» una línea que declare a Resend como encargado y que los correos llevan IP y usuario.

