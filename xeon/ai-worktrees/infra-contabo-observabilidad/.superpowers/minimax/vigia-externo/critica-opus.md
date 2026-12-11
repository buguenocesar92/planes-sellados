## Plan 4c: vigia-externo

1. **Alta. Contradice directamente el anexo (decisión de César).**
   - Evidencia: el anexo exige que el DNS de la página de estado quede fuera de Cloudflare y un test que lo compruebe. El plan, en cambio, mantiene `estado.hefesto-studio.cl` en Cloudflare (decisión 5) y lo fija en `vars.yml.ejemplo` y en los tests (plan:294,338). Cualquier subdominio de `hefesto-studio.cl` depende de la zona de Cloudflare.
   - Corrección: usa como ejemplo un dominio propio con DNS en otro proveedor (marcador `<dominio-estado>`). Agrega un test que falle si `monitoreo_publico_dominio` termina en `hefesto-studio.cl`, o si la configuración del repo trae nameservers `*.ns.cloudflare.com` para ese dominio. Cambia la decisión 5 y la sección «Límites» de `docs/vigia.md`.

2. **Media. El runbook no tiene los pasos exactos que pide el anexo.** Faltan qué contratar, qué registros DNS crear (A/AAAA del dominio de estado en el proveedor elegido), cómo pasar la clave SSH y cómo verificar (`dig +short NS`, `curl -I https://<dominio>/status/hefesto`, ruta del panel con 404). Agrega una sección `## Contratar VPS y DNS` con esos pasos y un test con grep.

3. **Media. El comando documentado nunca usa el playbook nuevo.** `make apply SERVIDOR=vigia` corre `playbooks/site.yml` (`Makefile:118`), no `playbooks/vigia.yml`, así que el playbook «sin datos de clientes» nunca se aplica. Agrega `PLAYBOOK ?= site` al Makefile o un objetivo `make vigia-apply`, documéntalo y agrega un test con `make -n`.

4. **Media. Aserciones de seguridad que no fallan nunca.** En bats, `! grep` que no es la última línea nunca falla. Es el caso de plan:253 (que el panel `/dashboard|/settings` no sea público), plan:223, plan:339 y plan:125. Usa `run ! grep …`.

5. **Media. Fugas posibles en la página pública.**
   - Evidencia: `/api/status-page/heartbeat/<slug>` es público y devuelve el campo `msg` crudo de cada latido, que puede traer hosts o URLs de islas.
   - Corrección: en `docs/vigia.md`, arma cada componente como monitor de grupo o push, nunca con monitores HTTP de islas. Agrega un paso de verificación: `curl` del endpoint y grep de los slugs, que debe dar vacío.
   - Además, el firewall del vigía tiene que abrir 80 y 443 sin `fw_puertos_solo_cloudflare`: decláralo en `vars.yml.ejemplo` con un test.

6. **Baja. Caddy de solo lectura sin `/config`.** Con `read_only: true` y sin volumen `/config`, Caddy no puede guardar su autosave. Monta `{{ monitoreo_dir }}/caddy/config:/config`.
