Ninguno de los seis ítems de la revisión 1 fue corregido: el código en HEAD (`f67f402`) es idéntico al revisado en la ronda anterior en los seis puntos, y no se agregó ninguno de los tests pedidos. La suite sigue en 39 tests en `aislar-constructor.bats`. `verificacion.txt` está en verde y coincide con el diff, pero solo cubre los tests del plan, que no ejercitan estos defectos.

1. [REPETIDO] `skills/minimax-con-arquitecto-claude/scripts/proxy-constructor.py:426-442` — El tope de 64 túneles sigue con carrera: `self.tuneles >= LIMITE_TUNELES` se comprueba en `_pedido` (línea 426) y el contador recién se incrementa en `_tunel` (línea 442), después del `await asyncio.open_connection()`. Con N pedidos concurrentes hacia destinos lentos, todos pasan la comprobación.
   - **Corrección:** reservar el cupo (`self.tuneles += 1`) inmediatamente después de la comprobación y antes de cualquier `await`; liberarlo en un `finally` que cubra también el fallo de conexión (502); responder `503` al intento 65.
   - **Test:** uno concurrente que mantenga 64 aperturas pendientes y compruebe que la siguiente recibe `503`.

2. [REPETIDO] `skills/minimax-con-arquitecto-claude/scripts/proxy-constructor.py:446-449,457-476` — El timeout de inactividad sigue siendo por sentido: cada `_copiar` aplica su propio `wait_for(lector.read(), TIEMPO_INACTIVO)`. Una descarga larga sin tráfico de subida corta el sentido cliente→destino a los 300 s y cierra el escritor del destino, aunque el túnel tenga tráfico. El plan (diseño 7) dice «300 s sin tráfico» del túnel.
   - **Corrección:** una única marca de actividad compartida por los dos sentidos (por ejemplo un `loop.time()` que actualizan ambos `_copiar`, con un vigilante que cierra los dos extremos cuando pasan 300 s desde la última actividad de cualquiera).
   - **Test:** tráfico unidireccional con `TIEMPO_INACTIVO` reducido, por variable de entorno solo de prueba o parámetro, que demuestre que el túnel sigue abierto.

3. [REPETIDO] `skills/minimax-con-arquitecto-claude/scripts/proxy-constructor.py:341-345,411-421` — La autoridad se escribe en la bitácora sin sanear. La línea de pedido se corta solo por `\r\n` y se parte por espacio, así que un objetivo con `\n`, `\r` suelto u otros controles llega tal cual a `registrar()` e inyecta líneas falsas (por ejemplo `CONNECT x\n2026-… 1.1.1.1:443 permitido`). Incumple «una línea por pedido» (diseño 8) y permite falsificar la traza.
   - **Corrección:** rechazar con `400` (registrando `denegado:formato`) toda línea de pedido con caracteres de control (`< 0x20` o `0x7f`); además, en `registrar()` escapar siempre la autoridad (reemplazar cualquier carácter fuera de ASCII imprimible sin espacio por `\xNN`) y acotar su largo.
   - **Test:** un objetivo con salto de línea deja exactamente una línea física en la bitácora y ningún registro `permitido` falsificado.

4. [REPETIDO] `skills/minimax-con-arquitecto-claude/scripts/aislar-constructor.sh:442-444,475-476,508` — `command -v -- "$ARQ_SOCAT"` devuelve la ruta tal cual si es relativa, no una absoluta. Esa ruta se sustituye sin comillas dentro del texto del guion (`guion="${guion//%SOCAT%/$socat_abs}"`): un nombre con espacios rompe el arranque y uno con `;`, `$()` o `&` inyecta comandos en el `bash -c` de adentro.
   - **Corrección:** canonicalizar a ruta absoluta (`realpath`/`readlink -f` del resultado, y fallar con salida 1 si no es absoluta y ejecutable); no sustituirla en el texto, sino pasarla como argumento posicional: `bash -c '"$1" TCP-LISTEN:… & …; shift; exec "$@"' _ "$socat_abs" "$@"`.
   - **Tests:** uno con `ARQ_SOCAT` relativa y otro con una ruta con espacios o metacaracteres (el comando corre bien o falla cerrado, y nunca se ejecuta lo inyectado).

5. [REPETIDO] `skills/minimax-con-arquitecto-claude/scripts/proxy-constructor.py:315-323` — `abrir_bitacora` sigue tragándose el `OSError` y cae a stderr en silencio cuando `ARQ_CONSTRUCTOR_RED_LOG` está definida pero no se puede abrir. Diseño 8: si la variable está, la bitácora va a esa ruta; perder la traza en silencio no es aceptable.
   - **Corrección:** si la ruta está definida y `open` falla, el proxy escribe el error a stderr y sale con código distinto de 0 antes de crear el socket; `aislar-constructor.sh` ya falla cerrado al no aparecer el socket (salida 1, sin correr el comando).
   - **Test:** `ARQ_CONSTRUCTOR_RED_LOG` apuntando a un directorio inexistente o sin permiso da salida 1 y el comando no corre.

6. [REPETIDO] `skills/minimax-con-arquitecto-claude/scripts/aislar-constructor.sh:463-468,505-506` — Dos defectos en las máscaras bajo `/run`:
   - En la rama `--ro-bind` (línea 466) se agregan solo la opción y el destino (`"${MASCARAS[j]}" "${MASCARAS[j+2]}"`) y se omite el origen `${MASCARAS[j+1]}`. bwrap recibe `--ro-bind /run/x --bind …` y desalinea todos los argumentos siguientes.
   - Las máscaras van antes de `--bind "$dir" /run/arq-proxy` (línea 506); el plan (diseño 3) las exige al final.
   - **Corrección:** conservar los tres argumentos (`--ro-bind`, origen, destino) y emitir `--unshare-net --tmpfs /run --bind "$dir" /run/arq-proxy` seguido de `mascaras_run`.
   - **Test:** una máscara de archivo bajo `/run` (por ejemplo vía `ARQ_API_KEY_FILE` apuntando a un archivo bajo `/run`) cuyo contenido no se lee dentro del sandbox en modo `filtrada` y con el comando corriendo.

VEREDICTO: CAMBIOS
