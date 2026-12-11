**Revisión ronda 3: vigilancia-vencimientos**

Los dos ítems de las rondas 1 y 2 están corregidos. `verificacion.txt` trae `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`, ambos con salida 0. También muestra `bats tests/vigilar.bats` 15/15 con salida 0.

Contrasté los tests con el diff y cubren los criterios de la Tarea 1:
- 31 días no avisa; 30, 14 y 3 avisan una vez cada uno.
- La renovación reinicia el estado.
- Un dominio caído da advertencia semanal sin romper el resto.
- El mensaje sale sin IP ni `://`.
- Si Telegram falla, el umbral no se marca y el script sale con error.
- El vigilante alerta pasados 3 días, una vez al día.
- El estado se escribe con temporal + `mv`.

Los tests descartan entradas con IP o URL y validan el host con `^[A-Za-z0-9.-]+$` antes de pasarlo a `openssl` o `curl`, así que no veo inyección. No hay secretos en el código. No hay cambios fuera de alcance.

Hay un fallo de despliegue que ningún test detecta.

1. **`vigilar-vencimientos.sh:339` y `systemd/muni-vencimientos.service:6`, `systemd/muni-vencimientos-vigilante.service:5-6`**
   - **Qué está mal:** el aviso por defecto es `avisar-telegram` sin ruta, y se busca en el `PATH`. Las unidades `systemd --user` no definen `PATH`. El `PATH` por defecto del gestor de usuario no incluye `~/.local/bin`, que es donde el propio comentario (`vigilar-vencimientos.sh:329`) dice que vive `avisar-telegram`. Bajo el timer, cada aviso fallaría con "command not found". El modo `--vigilante` usa el mismo comando, así que la alerta de respaldo también fallaría. Resultado: el sistema queda mudo, y el único rastro es un `exit 1` en el journal. El test 15 no lo detecta porque inyecta `$BIN` en el `PATH`.
   - **Corrección:**
     - Agregar `Environment=PATH=%h/.local/bin:/usr/local/bin:/usr/bin:/bin` en la sección `[Service]` de las dos unidades `.service`.
     - Corregir el comentario de la línea 329 a "por defecto `avisar-telegram` resuelto en PATH; las unidades systemd fijan PATH con `%h/.local/bin`".
     - Agregar un test bats: `@test "las unidades systemd ponen ~/.local/bin en PATH" { for u in "$RAIZ"/systemd/*.service; do grep -q '^Environment=PATH=%h/.local/bin:' "$u"; done; }`.

2. **`vigilar-vencimientos.sh:371`**
   - **Qué está mal:** `"$AVISAR" "$1" >/dev/null 2>&1` descarta el stderr de `avisar-telegram`. Cuando el aviso falla (comando inexistente, credencial, red), el journal no guarda la causa. Así no se puede diagnosticar justo el caso del ítem 1.
   - **Corrección:** redirigir solo stdout (`"$AVISAR" "$1" >/dev/null </dev/null`) y conservar el stderr. Si se teme que filtre algo, emitir en su lugar `echo "fallo el aviso (salida $?)" >&2` dentro del `if`.

Hay una limitación que no bloquea. Ambos escáneres corrieron sobre el diff contra `647d6a63a8a6`, solo el último commit, y `universal-pattern-detector` dice "0 archivos analizados". El contenido original del script no pasó por ese detector. La compuerta formal está cumplida, pero esa salida 0 no prueba nada sobre el script principal.

VEREDICTO: CAMBIOS
