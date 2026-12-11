## Plan 4b: recuperacion-llaves

1. **Alta. Las claves de recuperación quedan bajo la clave age de trabajo.**
   - Evidencia: la decisión 1 cifra `recuperacion/llaves.sops.yaml` con `age1u608…`, la misma clave de Contabo. Su privada está en `~/.config/sops/age/infra-contabo.txt` del equipo donde corren los agentes y `hefesto desplegar` (`Makefile:21`). Así, la privada del depósito de tenants («si se filtra, abre todos los `.age`», `README.md:1445`) y la de `hefesto-bundle` pasan de estar solo fuera de línea a poder descifrarse con la clave de uso diario.
   - Corrección: la regla de `.sops.yaml` para `recuperacion/` debe usar solo una clave age de recuperación fuera de línea (y una segunda copia fuera de línea), nunca la de Contabo. Cambia el test para que exija que el destinatario no sea `CLAVE_CONTABO`. Mientras César no cree esa clave, deja la regla como `PENDIENTE` y escribe `bloqueo.md`.

2. **Media. La compuerta da LISTO aunque los valores estén en claro.** Un archivo con bloque `sops:` y valores sin cifrar (por un `unencrypted_suffix` o una clave agregada a mano) pasa. Exige que cada hoja fuera de `sops` calce `^ENC\[AES256_GCM,data:`; si no, `NO_CIFRADO` (3). Agrega un test con un valor en claro y un bloque `sops:` presente.

3. **Media. El test de Vaultwarden falla con archivos que la tarea no toca.** `git grep` encuentra `README.md:1445` («solo en Vaultwarden») y `docs/islas-hefesto-ejemplo.yml:181` («vive en Vaultwarden»), que no están ni en la lista de archivos ni en el commit de la tarea 2. Agrégalos a la tarea y a su `git commit --only`.

4. **Media. Aserciones de bats que no fallan nunca.** Plan:291-292 (`! grep -q 'AGE-SECRET-KEY-'` y `! grep -qiE 'PITR…'`) no son la última línea del test. Usa `run ! grep …`.

5. **Baja. `shred -u` no protege en SSD ni en tmpfs.** El procedimiento deja claves restic en claro en un archivo, aunque sea 0600. Documenta `RESTIC_PASSWORD_COMMAND='sops -d --extract …'` o `sops exec-file` para que la clave no toque el disco.

6. **Baja. Falta el anexo.** El plan no trae `anexo-arquitecto.md`, aunque su sección «Límites del constructor» equivale a la regla. Ninguna corrección.

