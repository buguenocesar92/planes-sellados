## Plan 3b: `tenant-volcado-prueba` (plan.md + anexo)

1. **Alta: Ley 21.719, datos de terceros en claro en el Xeon.** Evidencia: la decisión 2 "descifra y extrae el volcado" en `~/.cache/hefesto/retiro-prueba` (plan.md:44-48, 52-53). El Xeon es multientidad y corre agentes como `cesar`. Un corte (carga-segura, OOM, reinicio) deja los dumps de clientes en claro. **Corrección:** verifica en streaming sin extraer. Usa `age -d | zstd -d | tar -tv` para contar entradas y sumar bytes por volumen y base, y `tar -xO dumps/wordpress.sql | head -c 32` para las cabeceras. Agrega un test que afirme que `RETIRO_PRUEBA_TRABAJO` nunca contiene archivos que no sean `*.age` ni `manifiesto.json`.

2. **Alta: la identidad del Xeon es una llave maestra en una máquina compartida.** Evidencia: `~/.config/hefesto/retiro-llavero.key` 0600 del usuario `cesar` (plan.md:21-22, decisión 1) descifra todos los `tenants/*.age.key.age` de la historia de git. Con `retiro-r2-lectura.env` en el mismo usuario, cualquier sesión de agente puede bajar y abrir todos los volcados. Y como R2 no acota por prefijo (retiro plan.md:1675), ese token también lee `restic/`. **Corrección:**
   - Corre la prueba con un usuario dedicado (no `cesar`), con la identidad protegida (`systemd-creds encrypt` atado a TPM, o una identidad con frase).
   - Deja la identidad del Xeon fuera de `llavero.destinatarios` por omisión y documenta esa decisión en "Lo que necesita César".

3. **Media: la unidad corre con el usuario de los agentes.** Evidencia: `ExecStart=%h/bin/carga-segura bash %h/Dev/personal/infra-contabo/…` como `systemd --user` de `cesar` (plan.md:64-66, 288). **Corrección:** si se adopta el punto 2, cambia a una unidad de sistema con `User=hefesto-prueba`, `ProtectHome=read-only` y `ReadWritePaths` solo del directorio de trabajo y de constancias, y ajusta `tests/retiro-prueba-unidades.bats`.

4. **Baja: el tope de N contra el total no está escrito.** Evidencia: el test espera `muestra 5` → `probados=2` con dos volcados (plan.md:259-260), pero la decisión 6 (plan.md:58-61) no dice que N se limita al total. **Corrección:** agrega a la decisión 6 "N efectivo = min(N, total)".

5. **Baja: el aviso por Telegram lleva el id del tenant.** Evidencia: plan.md:62-63. **Corrección:** acéptalo (el id no es dato personal) o manda solo `motivo` y la ubicación truncada. Decídelo explícitamente en el README.

