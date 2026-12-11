## Plan 1: desplegar-comando-2

1. **Alta. `ETIQUETA ?= medicion` rompe `make isla-operar` en producción y deja dos tests sin poder pasar.**
   - Evidencia: `Makefile:181` define `ETIQUETA ?= medicion` para docker-bench. La regla de la tarea 2 («ETIQUETA presente si y solo si ACCION=desplegar») ve siempre una ETIQUETA. Por eso fallan `cortar-entrada`, `abrir-entrada`, `bajar` y `respaldo-final`: no sale la línea `ISLA_OPERAR` y el comando termina en `OPERAR_SIN_RESPUESTA`. Además, `desplegar` sin etiqueta despliega «medicion». El stub `hefesto-make` lo oculta. Los casos `ACCION=bajar VIA=vpn` (plan:836) y `ISLA=tallerperez ACCION=desplegar` (plan:850) no pueden quedar en verde.
   - Corrección: valida y usa ETIQUETA solo si `$(origin ETIQUETA)` es `command line`. Si no, trátala como vacía. Agrega un caso `make -n` que demuestre que sin `ETIQUETA=` en la línea de comandos `desplegar` falla y `bajar` pasa.

2. **Alta. `--retirar` borra registros DNS que no apuntan a la isla.**
   - Evidencia: el paso 4 de la tarea 5 (plan:1368) borra «cada A/AAAA/CNAME con un nombre de la isla» sin mirar a dónde apunta. Si la isla está `aplicada` pero nunca se cortó, `.dominio` sigue apuntando al sistema anterior (el A o CNAME del MVP) y el retiro tumba ese sistema en producción. La revisión de `RETIRO_REGISTRO_AJENO` solo mira otros nombres que apunten al túnel. Ningún test retira desde `aplicada` (`para_retirar` siempre deja la isla `cortada`).
   - Corrección: borra solo los registros cuyo contenido sea el host del túnel. Para los nombres `puertos[].dominio` solo de VPN, borra solo el A a `wg_servidor_ip`. Cualquier otro A/AAAA/CNAME con nombre de la isla da `RETIRO_REGISTRO_AJENO` (3), sin tocar nada. Agrega un test: isla `aplicada`, A previo al MVP, el retiro sale 3 y la zona queda intacta.

3. **Alta. `--aplicar` con `TAGS=islas` no basta para el primer despliegue de una isla nueva.**
   - Evidencia: `site.yml:14-15` dice que las reglas ISLAS-SALIDA de cada uid las escribe el rol firewall. `islas-salida.rules.j2:16,38` rechaza todo lo que no tenga regla `propio`. El repo restic `isla-<slug>` lo crea el rol respaldos (`roles/respaldos/vars/main.yml:19-28`).
   - Consecuencias: el primer `isla-desplegar` puede fallar en `/readyz` porque el uid nuevo no tiene regla. La isla queda sin respaldo diario, la compuerta de `--cortar` (restauración ok) nunca se abre y `respaldo-final` del retiro falla.
   - Corrección: antes de `apply TAGS=islas`, si es un primer despliegue (`etiqueta` null), corre `apply TAGS=firewall` + `confirmar` y `apply TAGS=respaldos`, todo con VIA=vpn. Si la spec §11.6 no lo permite, deja `PENDIENTE FIREWALL` y `PENDIENTE RESPALDOS` y documéntalo en el README. Agrega un test de orden con el stub de make.

4. **Media. La línea de contrato se puede falsificar por stderr.**
   - Evidencia: el plan (:24-25) reconoce que Ansible imprime stderr después de stdout y que manda la última línea `ISLA_OPERAR`. Si `isla-operar` reenvía el stderr de `isla-desplegar`, cuyo contenido controla en parte la app de la isla, una línea `ISLA_OPERAR accion=desplegar rc=0 resultado=DESPLIEGUE_OK` en stderr gana.
   - Corrección: en `isla-operar`, captura `2>&1` de `isla-desplegar` dentro de stdout, recórtala a 4000 bytes y antepón `| ` a cada línea reenviada. `isla-operar` no debe escribir nada en stderr después del contrato. Agrega un test con una salida que intente falsificar el contrato.

5. **Media. Un test choca con el código que el propio plan pide.**
   - Evidencia: la decisión de `cf_cargar` (plan:441-442) pide `CF_TOKEN = sops decrypt …`, pero el test de `tunel_de_isla` (plan:560) prohíbe `(TOKEN|token|secreto)[A-Za-z_]*=\$\(sops`, y `CF_TOKEN=$(sops` calza. Además basta un espacio (`$( sops`) para esquivarlo, así que el test es débil.
   - Corrección: en `cf_cargar` usa `IFS= read -r CF_TOKEN < <(sops decrypt --extract … 2>/dev/null)`, que no calza la regex y no deja el token en argv.

6. **Media. Un test que no prueba nada.**
   - Evidencia: plan:510 dice `run grep -nE '…|mktemp'"$RAIZ/scripts/desplegar-cf.sh"`. Falta el espacio: la ruta se pega al patrón, grep lee stdin y el test pasa siempre (o se cuelga).
   - Corrección: no se puede editar el test, así que no lo cuentes como evidencia. Revisa a mano que `desplegar-cf.sh` no tenga `Authorization: Bearer $`, `-H Authorization`, `/tmp` ni `mktemp`, y anótalo en el commit. El arquitecto debe corregir el espacio.

7. **Baja. El write-ahead del corte no se prueba en el caso feliz.** El test de plan:1167 lo afirma en un comentario pero no tiene ninguna aserción. Agrega un caso con `CF_FALLA='POST'` que, tras el `DELETE`, compruebe en el diario `etapa: cortando` con el previo completo.

8. **Baja. Las acciones nuevas no exigen `entrada: tunel`.** El esquema permite `gestion: comando` con `entrada: borde` (`schemas/isla-v1.schema.json:143-147,485-507`), y ahí `cortar-entrada` (`stop cloudflared`) no aplica. Haz que `preparar_isla` de `--cortar`/`--retirar` exija `entrada == "tunel"`; si no, `ENTRADA_NO_TUNEL` (3).

9. **Baja. Retiro atascado si Cloudflare purga el túnel.** Al reanudar un retiro, un túnel ya purgado devuelve 1003 y queda `COLGANTE tunel=… estado=desconocido` para siempre. Si `retiro.tunel_borrado_el` existe, trata «túnel inexistente» (1003) como borrado.

10. **Baja. Contradicción con el anexo del coordinador.** El anexo pide registrar también con su número de tarea la verificación de los escáneres; el plan solo usa `final` (plan:1625-1626). Corre `red-team-fuzzer` y `universal-pattern-detector` con un N además de `final`.

