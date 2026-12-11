1. `scripts/chequeo-externo.sh:68` — La validación acepta destinos internos (`localhost`, loopback, RFC1918, link-local) y puertos arbitrarios; luego `curl`/`openssl` los contactan en las líneas 139–161. Es SSRF desde el Xeon. Corrección: resolver y rechazar direcciones no públicas, fijar la resolución usada por HTTP/TLS y agregar casos de loopback/RFC1918/link-local en `tests/chequeo-externo.bats:185`, verificando salida 2 y cero conexiones.

2. `docs/plantillas/vigia/vars.yml.ejemplo:6-10` — Deja `monitoreo_activo: true` sin `monitoreo_digest_verificado`; al copiar la plantilla, el rol falla en `roles/monitoreo/tasks/validar.yml:29-36`. El propio plan exige corregirlo antes del merge. Corrección: añadir la clave comentada junto con la instrucción explícita de verificar el digest y descomentarla solo después.

VEREDICTO: CAMBIOS
1. `scripts/chequeo-externo.sh:68` — La validación acepta destinos internos (`localhost`, loopback, RFC1918, link-local) y puertos arbitrarios; luego `curl`/`openssl` los contactan en las líneas 139–161. Es SSRF desde el Xeon. Corrección: resolver y rechazar direcciones no públicas, fijar la resolución usada por HTTP/TLS y agregar casos de loopback/RFC1918/link-local en `tests/chequeo-externo.bats:185`, verificando salida 2 y cero conexiones.

2. `docs/plantillas/vigia/vars.yml.ejemplo:6-10` — Deja `monitoreo_activo: true` sin `monitoreo_digest_verificado`; al copiar la plantilla, el rol falla en `roles/monitoreo/tasks/validar.yml:29-36`. El propio plan exige corregirlo antes del merge. Corrección: añadir la clave comentada junto con la instrucción explícita de verificar el digest y descomentarla solo después.

VEREDICTO: CAMBIOS
