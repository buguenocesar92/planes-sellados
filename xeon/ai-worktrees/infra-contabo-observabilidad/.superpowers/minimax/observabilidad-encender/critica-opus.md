## Plan 4a: observabilidad-encender

1. **Alta. Kuma queda encendido en producción con el digest sin verificar.**
   - Evidencia: la tarea 4 escribe `monitoreo_activo: true` en `group_vars/contabo/vars.yml`, y el test (plan:961-967) lo exige. `monitoreo_digest_verificado` solo lo lee `monitoreo-listo.sh`: `roles/monitoreo/tasks/` no tiene ninguna aserción sobre él. El próximo `make apply`, de cualquier persona, levanta Kuma con un digest marcado «NO VERIFICADO» (`roles/monitoreo/defaults/main.yml:9-15`). Además, el primer visitante de `wg_servidor_ip:3001` crea la cuenta de administrador de Kuma, y con `vpn_acceso_activo: false` puede ser cualquier par de la VPN. Esto contradice el «Encender en producción = César» del propio plan (:12).
   - Corrección: agrega en `roles/monitoreo/tasks/validar.yml` un assert que falle si `monitoreo_activo` es true y `monitoreo_digest_verificado` no lo es, con su test. En el runbook pon como primer paso, inmediato tras el apply, crear la cuenta de administrador, o publica 3001 solo para los administradores. Si no, no encender en el repo: el test de contabo debe exigir `False False False`.

2. **Media. En modo solo-aviso, perder `deriva.conf` mata los ~50 MVP.**
   - Evidencia: `roles/tenants_host/files/hefesto-deriva`: «Sin deriva.conf o con un DETENER raro, detiene». En el modo solo-aviso, con unos 50 MVP de Coolify, que el archivo desaparezca o se corrompa significa SIGKILL de todos.
   - Corrección: en `deriva.yml` del modo solo-aviso, después de la plantilla, agrega un `assert`/`slurp` que exija `DETENER=0`. Además, una marca `/etc/hefesto/deriva.solo-aviso` que el script respete como «nunca detener» aunque falte la conf. Agrega un test de las dos cosas.

3. **Media. Aserciones de bats que no fallan nunca.** En bats, una línea `! cmd` que no es la última del test nunca lo hace fallar. Es el caso de plan:559 (`! grep -q 'status-page'`). Cámbiala por `run ! grep -q …` (bats ≥ 1.5).

4. **Baja. Falsas alarmas de respaldo antiguo.** Con un calendario cada 6 h, `RandomizedDelaySec=30min` y respaldos largos (Coolify o Supabase), una umbral de 7 h deja menos de 30 minutos de margen. Usa `respaldos_max_horas: 8`, o justifica el 7 con la duración medida del respaldo más largo.

5. **Baja. Falta el anexo.** El plan no trae `anexo-arquitecto.md`. Su sección «Límites del constructor» cubre la regla, pero el `git merge --no-edit feature/respaldos-encender` de la tarea 3 mezcla carriles. Confírmalo con el coordinador antes, o escribe `bloqueo.md` si el carril hermano no está revisado.

