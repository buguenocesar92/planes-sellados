Revisé el plan, el diff, el log de commits y la parte final de `notificador-telegram.sh`. No encontré nada que bloquee la aprobación.

**Tarea 1 (`notificador-telegram.sh` + `tests/test-notificador-400.bats`)**
- **Test:** el archivo es idéntico al del plan.
- **`enviar()`:** cumple el contrato.
  - `CURL_BIN` se respeta y `TELEGRAM_SECO=1` se comporta igual que antes.
  - Un texto vacío devuelve 2 sin llamar a curl.
  - El texto se recorta a 4000 caracteres.
  - La URL con `TELEGRAM_BOT_TOKEN` y el `TELEGRAM_CHAT_ID` van por `-K -` (stdin), sin `-f`. Ya no viajan por argv.
- **Códigos de respuesta:**
  - 200 devuelve 0.
  - 400 lleva a un reintento en texto plano: quita etiquetas y deshace las entidades con `&amp;` al final. Si ese reintento da 200, deja el mensaje de log del plan.
  - Un segundo 400 devuelve 2. Cualquier otro código, o curl con salida ≠0, devuelve 1.
  - El stderr de curl se descarta, así que no se filtra el token.
- **Llamadores:**
  - Alertas: una rechazada se mueve a `alertas-rechazadas/`. El log solo nombra el archivo, no su contenido.
  - Corridas: un 400 deja la corrida como vista (`notificados:212`).
  - Los demás llamadores no cambian. El script mantiene `set -uo pipefail` y `exit 0`.
- **`rc=$?` dentro del `else`:** recoge bien el código de `enviar`.

**Tarea 2 (`comprobar-unidades.sh` + test)**
- **Test:** idéntico al del plan. El script es ejecutable (0755) y lleva `set -euo pipefail`.
- **Contrato:** directorio por argumento, `UNIDADES_DIR` o el de por defecto; sale con 2 si el directorio no existe. Solo revisa `*.service` (un enlace simbólico cuenta), solo las claves del plan, ignora comentarios y usa el ERE exacto del plan. Los formatos de stdout y stderr y las salidas 0/1 coinciden. No llama a `systemctl`.

**Evidencia en `verificacion.txt`**
- Tarea 1: el rojo da exit=1 con 8 tests fallando (el log de commits dice 9 de 10; el archivo muestra 8). El verde da `1..10` con 10 `ok` y shellcheck limpio.
- Tarea 2: el rojo falla porque el script aún no existe (127). El verde da `1..7`, 6 `ok` y 1 skip.
- Final: 36/36, shellcheck limpio y los dos escáneres sin hallazgos. Todo coincide con lo esperado y con el diff.

**Alcance y commits:** solo cambiaron los archivos del plan más la evidencia. Hay un commit por tarea, en español, sin Co-Authored-By y sin push.

Tres observaciones que no bloquean:
- **`notificador-telegram.sh:35`:** se añadió `export LC_ALL=C.UTF-8`, que el plan no pedía. Tiene justificación: el recorte se hace en caracteres y así un emoji no queda cortado a la mitad. Si el sistema no tuviera ese locale, solo saldría un aviso por stderr.
- **`comprobar-unidades.sh:189`:** `CLAVES` exige `Clave=` sin espacios. Una línea como `ExecStart = /tmp/x` (systemd acepta espacios alrededor del `=`) no se detectaría. El plan no lo pide y los instaladores del repo no escriben así; conviene reforzarlo en otra ronda.
- **`tests/test-notificador-400.bats:144`:** la comprobación de que el token no aparece en `$output` corre después de `run ! grep`, que ya sobrescribió `$output`, así que no comprueba lo que dice. El test viene sellado en el plan y no es un error de MiniMax.

VEREDICTO: APROBADO
