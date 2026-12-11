**Revisión de r5 (ronda 2): sin cambios pendientes.** No hay ítems `[REPETIDO]`: la revisión anterior (`revision-1.md`) aprobó sin hallazgos.

**Tarea 1 (SSRF desde el Xeon)**
- `scripts/chequeo-externo.sh` coincide con los reemplazos del plan.
- **Puerto:** cualquier puerto distinto de 443 sale con 2 y `puerto_invalido` (`:74-78`).
- **Host:** `O_HOST` se extrae en `:85-89`.
- **Clasificación:** `publicas` usa `python3 -I`, `is_global`, `is_multicast`, `is_reserved` e `is_unspecified`, y también mira la IPv4 dentro de `::ffff:`, 6to4 y NAT64. Si no puede leer una dirección, sale con 2 y no deja pasar nada.
- **Orden:** `resolver_objetivos` rechaza el objetivo si una sola de sus direcciones no es pública. Corre antes de `mkdir` y de cualquier conexión (`:141-143`).
- **Dirección fijada:** curl usa `--resolve host:443:ip` (`:201-206`) y openssl usa `-connect ip:443 -servername host` (`:223`). La IPv6 va entre corchetes.
- **DNS sin respuesta:** queda como FALLO `dns_sin_respuesta` y no contacta nada (`:284-288`).
- **Redirecciones:** curl no lleva `-L`, así que una redirección no puede llevar la conexión a otro host.
- **Stub:** `tests/stubs/chequeo-getent` es igual al del plan, anota en `STUB_DNS_LOG` y no en `STUB_LOG`.
- **Tests:** los cuatro «SSRF: …» y los dos casos de puerto prueban el comportamiento real. Revisan que no se llame a curl ni a openssl, el argv exacto con `--resolve`, y cubren loopback, RFC1918, 169.254, CGNAT, IPv6 interna y la respuesta mixta.

**Tarea 2 (plantilla del vigía)**
- `vars.yml.ejemplo:7-10` y `docs/vigia.md:47-51` traen el texto exacto del plan.
- El test nuevo pasa una copia de la plantilla por `validar.yml`. Sin descomentar la línea falla nombrando `monitoreo_digest_verificado`; al descomentarla pasa. Prueba el comportamiento, no solo el texto.

**Evidencia (`verificacion.txt`), contrastada con el diff**
- **Rojos:** Tarea 1, cinco `not ok` con los motivos esperados; Tarea 2, falla en el `grep -qx` previsto. Los dos cierran con `exit=1`, como corresponde a un rojo.
- **Verdes:** 5/5, 39/39, shellcheck limpio; 1/1, 11/11, yamllint limpio.
- **Final local:** alcance y árbol limpio. Los tests de Vaultwarden, `.PHONY` y `make -n` de las recetas de los merges pasan. Los dos escáneres dan 0 ALTO y 0 MEDIO; el único BAJO es de antes y ajeno a r5.
- **Final remoto:** PR #84 con Tests (bats), Lint y Secretos (gitleaks) en `pass`, y `headRefOid` igual a HEAD.
- **Registro de más:** al final hay una segunda corrida del final remoto, con otra forma del comando. Por el plan solo la registra el arquitecto. Sale 0 y no cambia nada.

**Alcance, secretos y commits**
- Dos commits sobre `52221b1`, en los seis archivos previstos y sin cambios fuera de alcance.
- No hay secretos en el código, no se usa Docker y no hay atribución a IA.
- Lo que el plan deja fuera de alcance (el archivo de Kuma por la VPN y el hostname del certificado) no se tocó.

**Riesgo bajo, no bloqueante:** un SSRF residual exigiría que getent y curl leyeran de forma distinta una IPv4 escrita en un formato raro. Además, el archivo de objetivos lo controla el operador.

VEREDICTO: APROBADO
