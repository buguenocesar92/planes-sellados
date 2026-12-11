**Revisión ronda 2: `verificar-abiertos`**

La revisión anterior no dejó ítems de cambio, así que no hay nada marcado como [REPETIDO].

**Lo que contrasté con el plan:**

- **Diseño 1, el candado** (`scripts/verificar.sh:126-144`)
  - `flock -n` toma un candado en `verificar.lock`, dentro del directorio del espejo de cada slug.
  - Si ese directorio falla, usa `.verificar.lock` junto a `verificacion.txt`. Ese nombre no casa con `verificacion*`.
  - El descriptor queda abierto hasta que el script termina.
  - Si no obtiene el candado, sale con 75 y el mensaje literal del plan. Antes de ese punto no anexa nada ni escribe `bloqueo.md`.
- **Diseño 3, el bloque abierto** (`scripts/verificar.sh:67-82` y `148-154`)
  - Solo cuentan las líneas que empiezan exactamente con `### VERIFICAR `. La salida de los comandos lleva `| ` delante y queda fuera.
  - Ante un `inicio` sin `fin` sale con 65 y el mensaje literal del plan, que incluye la línea y su texto.
  - Anexa ese mensaje con fecha ISO a `bloqueo.md`.
  - El espejo recién se abre en la línea 157, después de las guardas. No corre el comando ni toca `verificacion.txt` ni el espejo.
  - `--rojo` también sale con 65, porque la guarda va antes de la lógica de rojo.
- **Diseño 4:** el resto del script no cambió.
- **Tests:** `tests/verificar-abiertos.bats` es idéntico al bloque de la Tarea 1 más el de la Tarea 3 (va1–va8). Prueban comportamiento real:
  - el hash de `verificacion.txt` y del espejo no cambia;
  - el comando no se ejecuta;
  - hay concurrencia real con `sleep 3`, y el candado es por slug.
- **Orden TDD:** el commit del test (`5362bd8`) va antes del código (`0a76923`). El rojo registrado coincide con lo esperado: va2, va3, va5 y va6 fallan; va1 y va4 pasan.
- **Tarea 3:** el test va en su propio commit (`8c48c30`). No necesitó cambios de código, y el plan lo permite.
- **Tarea 2:** `SKILL.md:230` trae un párrafo con `bloque abierto`, `65` y `75`, junto al de `verificacion.espejo`.
- **Evidencia en `verificacion.txt`:**
  - Están el rojo y el verde de la Tarea 1 (la suite pasa con `shellcheck`), el verde de las Tareas 2 y 3, y las tres verificaciones finales, todas con `exit=0`.
  - Las finales se volvieron a correr después de la Tarea 3.
  - Cada `inicio` tiene su `fin` y los comandos son los exactos del plan.
  - Es coherente con el diff.
- **Alcance:** el diff toca solo `verificar.sh`, `verificar-abiertos.bats` y `SKILL.md`. No se commiteó nada bajo `.superpowers/`.
- **Seguridad:** no hay secretos, SSRF ni IDOR.
  - `bash -c "$comando"` ya existía y está justificado en la cabecera.
  - El slug está validado con una regex antes de armar las rutas del candado y de `bloqueo.md`.

**Observación que no bloquea, fuera de lo que exige el plan:** el descriptor del candado lo hereda el `bash -c` del comando verificado. Si ese comando deja un proceso en segundo plano vivo, el candado sigue tomado y las siguientes verificaciones del slug saldrían con 75 hasta que ese proceso muera. Sirve como nota para el futuro; no lo pide ningún criterio.

VEREDICTO: APROBADO
