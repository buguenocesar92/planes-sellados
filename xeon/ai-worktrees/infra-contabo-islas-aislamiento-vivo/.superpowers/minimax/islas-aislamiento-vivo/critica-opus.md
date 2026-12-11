## Plan 3: islas-aislamiento-vivo

1. **Alta. La verificación final rompe la regla del coordinador y además va a fallar.**
   - Evidencia: el paso 4 del final (plan:945) corre `tests/islas-aislamiento-docker.bats`, que levanta contenedores sin `--name` del carril (`tests/islas-aislamiento-docker.bats:89`). El anexo solo permite contenedores efímeros con nombre propio del carril. Además, el plan 2 (`islas-runner-off`, plan:83) registra que ese archivo ya falla en la misma base 2c24f92.
   - Corrección: saca `tests/islas-aislamiento-docker.bats` del paso 4 y del verde de la tarea 3. Deja solo `tests/islas-aislamiento-vivo-docker.bats`.

2. **Media. Las sondas `red-*` nunca pueden dar ROTO.**
   - Evidencia: `10.210.<n>.0/24` es la red del dockerd rootless de cada isla (`roles/islas/defaults/main.yml:52-54`), que vive dentro del netns de rootlesskit. Desde el netns del host, donde corre la sonda, no hay ruta, así que siempre da «ok». Encima suma hasta 6 × 3 s de espera por cada otra isla. El plan (:977) presenta estas sondas como prueba de ISLAS-EGRESO.
   - Corrección: quita las líneas `red-*` de `aislamiento.conf.j2` y de sus tests, y documenta que ISLAS-EGRESO no se puede probar desde el host sin entrar al netns de la isla. Si se quieren mantener, márcalas en la salida como `sin_ruta` y no las cuentes como negativas con OK.

3. **Media. La unidad de aviso corre como root sin endurecimiento.**
   - Evidencia: `islas-prueba-fallida@.service` corre como root con solo `NoNewPrivileges` y `PrivateNetwork` (plan:698-710).
   - Corrección: agrega `ProtectSystem=strict`, `ReadWritePaths=/var/lib/alertas -/var/log/alertas-seguridad.log`, `ProtectHome=yes`, `PrivateTmp=yes`, `CapabilityBoundingSet=`, `RestrictAddressFamilies=AF_UNIX` y `SystemCallFilter=@system-service`, como `roles/monitoreo/templates/latido.service.j2`. En la sonda agrega `CapabilityBoundingSet=`, `RestrictAddressFamilies=AF_INET AF_UNIX` y `TimeoutStartSec=10min`: ninguno oculta lo que se prueba. Añade esas líneas a los greps del test de unidades.

4. **Baja. La conf de cada isla es legible por todas las demás.** `/etc/islas/aislamiento/<slug>.conf` queda 0644 y expone a cualquier isla el mapa de puertos, uids y rutas de las otras. Usa `owner: root`, `group: isla-{{ isla.slug }}`, `mode: "0640"` y ajusta la aserción del test (`c["mode"]`).

5. **Baja. Inspección de docker y archivo temporal fuera del carril.**
   - `setup_file` usa `docker image inspect` y `docker info`, y el anexo prohíbe `docker inspect`. Cámbialo por `docker images -q "$IMAGEN"`.
   - La demostración del paso 3 de la tarea 4 respalda en `/tmp/ia.bak` y edita un archivo versionado. Restaura con `git restore roles/islas/files/islas-aislamiento`, que ya está commiteado en la tarea 1, en vez de usar `/tmp`.

6. **Aviso.** Este plan no contiene la comparación de secretos como root con CAP_DAC_READ_SEARCH, sin red y por hash: eso está en el carril `islas-secretos-unicos`, que el plan deja fuera de alcance (plan:979). Para ese carril:
   - Usa `DynamicUser=yes` con `AmbientCapabilities=CAP_DAC_READ_SEARCH` y `CapabilityBoundingSet=CAP_DAC_READ_SEARCH`, más `PrivateNetwork`, `ProtectSystem=strict` y `NoNewPrivileges`.
   - Compara con HMAC con una clave efímera por corrida, nunca sha256 simple.
   - No escribas hashes en logs ni en el journal.

