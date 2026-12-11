La entrega no se aprueba: el cambio de la Tarea 1 apaga la transcripción en el contenedor real aunque Laravel responda. Hay además una carrera de IP en el compose. El resto cumple el plan, y los tests de las Tareas 2 y 3 sí distinguen la regresión.

**Problemas**

1. **`infra/asterisk/scripts/transcripcion-activa.sh:96`: la antigüedad se mide sobre el enlace simbólico, no sobre el horario.**
   - **Qué está mal:** el `Dockerfile:15` crea `/var/lib/asterisk/horario-1511.json` como enlace a `/var/lib/asterisk/horario/horario-1511.json`, y esa ruta es el valor por omisión de `HORARIO_FILE`. `stat -c %Y` sin `-L` no sigue el enlace (ni en coreutils ni en el `stat` de busybox de Alpine), así que devuelve la fecha del enlace, que es la del build de la imagen. `sincronizar-horario.sh:22-24` ya resuelve el enlace con `readlink -f` y escribe en el destino real, de modo que la fecha del enlace nunca se actualiza.
   - **Consecuencia:** en el contenedor la función siempre imprime `0`, aunque Laravel diga `true` y responda cada 60 s. El cierre es seguro, pero la función queda inutilizada. Los tests d10c, d10d y d10e usan un archivo regular y no lo detectan.
   - **Corrección exacta:** cambiar a `mtime="$(stat -L -c %Y "$HORARIO_FILE" 2>/dev/null)"`, o resolver antes con `readlink -f` como hace el sincronizador. Agregar un test bats en `dialplan.bats`:
     - Crear `$BATS_TEST_TMPDIR/vol/horario.json` reciente con `{"transcribir":true}`.
     - Crear el enlace `ln -s` en `$BATS_TEST_TMPDIR/horario.json` y envejecerlo con `touch -h -d '-10 minutes'`.
     - Afirmar que imprime `1` con `HORARIO_FILE` apuntando al enlace.
     - Afirmar que imprime `0` al envejecer el destino con `touch -d '-10 minutes'`.

2. **`infra/asterisk/docker-compose.asterisk.yml:42` y `:75-79`: la IP fija de Asterisk puede quedar tomada por el puente.**
   - **Qué está mal:** `puente` está en la red `lab` con IP dinámica y solo depende de `transcriptor`. Compose arranca en paralelo los servicios que no dependen entre sí. La IPAM de Docker entrega la primera dirección libre de la subred, que es `.2`, justo la reservada por defecto en `ASTERISK_LAB_IP:-172.29.15.2`.
   - **Consecuencia:** con `--profile transcripcion up`, si el puente arranca primero, `asterisk-1511` falla con «Address already in use». Es una falla intermitente justo en la configuración de transcripción.
   - **Corrección exacta:** agregar `asterisk-1511` al `depends_on` del servicio `puente`, junto a `transcriptor`. Cambiar el `ipam` de `lab` obligaría a recrear la red del laboratorio en uso, así que no se toca. Agregar un caso bats en `infra.bats` que compruebe que el bloque de `puente` incluye `asterisk-1511` en su `depends_on`.

3. **`.superpowers/minimax/seg-tel-f5a-r2/verificacion.txt:305-307`: el rojo de la Tarea 3 no es un rojo de pytest.**
   - **Qué está mal:** la corrida con `rojo=1` falló por infraestructura («Failed to connect to user scope bus»): `carga-segura` no llegó a ejecutar pytest. No hay evidencia de que a1–a4 fallaran antes de implementar.
   - **Lo que sí revisé en el código:** a1, a3 y a4 dependen de mensajes de log que no existían, y a2 y a4 se cortarían por timeout sin los topes. Discriminan.
   - **Corrección exacta:** en la próxima ronda, registrar el rojo real con `verificar.sh … 3 --rojo '<pytest>'`, repitiendo el comando idéntico, sobre un commit sin la implementación. Otra opción es dejar constancia de por qué no se puede. No editar `verificacion.txt` a mano.

**Lo que cumple el plan**
- **Tarea 1:** h1, h2 y h3 están cubiertos por d10c, d10d y d10e, y el README está documentado.
- **Tarea 2:** g1 y g2 cumplen. La guarda corre antes de `docker` y `openssl`, comprobado con testigos falsos, y además exige `COMPOSE_PROJECT_NAME` distinto de `asterisk`.
- **Tarea 3:** a1 a a5 cumplen. El semáforo se comprueba y se toma sin un `await` de por medio, y el log de a1 anota los bytes, no el contenido. Hay una IP exacta en el compose y las variables nuevas están en `.env.example` sin valores.
- **Verificación final:** bats, pytest y los dos escáneres salieron en 0. No veo secretos, cambios fuera de alcance ni nada que toque `asterisk-1511`.

VEREDICTO: CAMBIOS
