Revisé el plan, el diff (los 10 archivos son nuevos y todos están dentro de lo permitido), `alerta/alerta`, los dos `.bats`, `bin/reporte-proyectos`, `docs/alertas.md`, las unidades systemd, `reporte.md` y `verificacion.txt`. Hay un fallo que bloquea: ningún envío real a Telegram funcionaría, y los tests no lo detectan.

## CAMBIOS

1. **`alerta/alerta:67`: la opción de curl está mal escrita y todos los envíos reales fallarían.** Dice `args=(--fsS -m 20 …)`. `--fsS` no es una opción de curl: el curl real responde `option --fsS: is unknown` y sale con código ≠0. Como `enviar` convierte ese fallo en salida 1, ningún `urgente` o `aviso` llegaría a Telegram, y `--despachar` fallaría siempre sin vaciar el buffer, que crecería sin fin. El plan exige `curl -fsS -m 20 -o /dev/null -X POST …`.
   **Corrección:** `args=(-fsS -m 20 -o /dev/null -X POST "$url" --data-urlencode "chat_id=$chat" --data-urlencode "text=$texto")`.

2. **`tests/alerta.bats:46-54`: ningún test revisa los flags de curl, por eso el ítem 1 quedó en verde.** El curl simulado acepta cualquier argumento, así que los 33 tests en verde no prueban que la llamada real sea válida.
   **Corrección:** en `"urgente envía sin disable_notification"`, agregar después de `grep -q 'sendMessage' "$CURL_LOG"`:
   ```bash
   grep -qE -- '^-fsS -m 20 -o /dev/null -X POST https://api\.telegram\.org/bot[^ ]+/sendMessage ' "$CURL_LOG"
   ```
   Además, que el curl simulado de `setup()` rechace opciones desconocidas, como el real:
   ```bash
   case "$1" in -fsS) ;; *) echo "curl: option $1: is unknown" >&2; exit 2 ;; esac
   ```
   Hay que confirmar el rojo con el código actual y después el verde con la corrección del ítem 1, ambos con `verificar.sh politica-alertas final …`.

3. **`alerta/alerta:162-165`: `--despachar` pierde entradas sin avisar.** El cuerpo se recorta a unos 3880 caracteres y luego `: >"$buffer"` borra el buffer entero. Todo lo que pasaba del límite se pierde sin rastro. Si en 2 horas se juntan muchos informes, o degradaciones de urgente/aviso, eso es pérdida silenciosa de alertas.
   **Corrección mínima:** si `${#contenido}` supera el cupo, cerrar el mensaje con la línea `… (recortado: N entradas en total)`, para que el recorte se vea en el chat. Lo ideal es mandar solo las entradas que caben y dejar el resto en el buffer. Agregar un test con un buffer de más de 4000 caracteres que verifique el aviso de recorte (o el resto conservado).

4. **`docs/alertas.md:44` contradice la tabla de la misma página (línea 62).** El ejemplo emite `alerta urgente cve-rollback-laravel …`, pero la tabla clasifica «Rollback ejecutado» como `AVISO`.
   **Corrección:** `alerta aviso cve-rollback-laravel "Se revirtió el auto-patch de laravel/framework"`, o poner otro evento que sí sea URGENTE, como `alerta urgente vpn-ssh-caido "VPN caída"`.

5. **`docs/alertas.md:17-18`: la frase se contradice.** Dice que lo urgente que pasa el cupo «degrada al informe», pero termina con «lo que de verdad urge no puede esperar al informe».
   **Corrección:** «Si se pasa el cupo, la alerta no se pierde: se degrada al informe con el prefijo `[degradada:urgente]`. Si eso ocurre, revisar qué emisor está generando ruido.»

## Observaciones que no bloquean

- **Lo que MiniMax justificó y acepto:**
  - El conteo real es 11/21/28/33 y no 12/22/29/34: el plan contó mal y los tests son los del plan.
  - La directiva `shellcheck disable=SC2034` en `bin/reporte-proyectos:24`: el plan exigía a la vez un diff mínimo y shellcheck en 0, y no se pueden cumplir las dos.
  - El rojo de la Tarea 2 solo hizo fallar 3 de los 10 tests nuevos: los otros 7 pasan sin dedup y eso es esperable.
- **`verificacion.txt` fue editado a mano** para tapar los secretos sintéticos. MiniMax lo declara en la línea 1 y los códigos de salida coinciden con el diff. Lo acepto esta vez, pero editar esa evidencia rompe la garantía de `verificar.sh`.
- **Escáneres:** `universal-pattern-detector` reporta «0 archivos analizados», así que no aporta evidencia para bash.
- **Dos riesgos menores en el control de concurrencia y cupo (`alerta/alerta:191` y `:214`):**
  - La revisión de dedup y el registro del envío usan locks separados: dos procesos con la misma clave al mismo tiempo pueden enviar los dos.
  - El cupo por hora se consume aunque `curl` falle.
- **Token en el `argv` del proceso:** el token del bot viaja en la URL de curl, visible para `ps`. El plan lo fija así y `reporte.md` ya lo deja anotado.

VEREDICTO: CAMBIOS
