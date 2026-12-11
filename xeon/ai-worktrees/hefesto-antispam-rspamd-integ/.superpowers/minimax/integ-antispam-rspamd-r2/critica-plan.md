## Crítica del plan `integ-antispam-rspamd-r2`, ronda 3

No encontré nada que bloquee el plan. Lo comparé con el código real:

- **Las citas son correctas.**
  - En `catalogo.yaml`, la línea 3 es `estado: pendiente_despliegue` y las líneas 6-8 son el bloque `coolify:`. Al quitarlas, la raíz queda con las nueve claves exactas que exige el test (`id, nombre, url, recipe, software, licencia, receta, respaldo, despliegue`).
  - `deploy/README.md:44-46` es justo el párrafo que cita `pendiente_despliegue`.
  - `README.md` existe y no contiene `pendiente_despliegue`, así que el `grep` del test sale 1 y no 2.
  - El test de regresión está en `tests/receta.bats:21-32`.
- **El kit de alertas no tiene `estado` ni `coolify` en la raíz.** Lo comprobé en `hefesto-alertas-ntfy-supabase-integ/catalogo.yaml:22-26`: el estado vive solo en `despliegue.estado`. El portal ya lee ese formato, así que quitar las claves de la raíz no rompe ese contrato.
- **El test nuevo de la Tarea 1 falla hoy, como debe.** Las dos primeras aserciones fallan con el catálogo actual. Si el constructor no agrega el test, `bats -f` no ejecuta nada, sale 0, y `--rojo` lo rechaza. Un test vacío no puede pasar.
- **El tercer comando de la Tarea 2 funciona.**
  - `verificar.sh:165,179` escribe `### VERIFICAR inicio … cmd=<cmd>` y `### VERIFICAR fin … exit=N`. El patrón `sed` solo toma los bloques cuyo comando empieza con `/home/cesar/bin/carga-segura `. No captura el bloque estático, la comprobación de herramientas ni el propio comando de comprobación.
  - `tac` + `sed "1,/^### VERIFICAR inicio /p"` deja solo el último intento. `head -1` es su línea `fin`.
  - `carga-segura` no altera la salida del ensayo (`/home/cesar/bin/carga-segura:194-195,218-221`: corre el comando y devuelve su código tal cual). Por eso las líneas de `tests/ensayo-restauracion.sh:66,87,103,108` coinciden con `grep -xF`.
  - Las comillas resisten el `bash -c`: `\/` y `$"` quedan literales dentro de comillas dobles.
- **Los escáneres existen**, en `/usr/local/bin/red-team-fuzzer` y `/usr/local/bin/universal-pattern-detector`. Además, si falta alguna herramienta, el plan ya dice qué hacer (`bloqueo.md` y parar).
- **La Tarea final cubre lo mismo que la CI** (`.github/workflows/ci.yml:25-34`): compose `config --quiet`, `py_compile`, bats y gitleaks 8.18.4 con `--redact`.
- **Seguridad.** No hay entradas externas ni URLs controladas por el cliente. El ensayo usa un `.env` sintético y una clave age desechable (`tests/ensayo-restauracion.sh:44-46`). `--redact` evita que gitleaks imprima valores. Nada de esto abre inyección, IDOR o SSRF.
- **Las tres objeciones de la ronda 2 están incorporadas tal cual** (`plan.md:82-96`, `:119-137`).

Una observación que no cuenta como objeción. En `plan.md:73-77`, el bloque de reemplazo de `deploy/README.md` lleva 3 espacios de sangría porque está dentro de un ítem de lista. Si el constructor copia esos espacios, el Markdown se ve igual (son menos de 4) y el test pasa igual. Si se quiere evitar, basta con aclarar «sin sangría» en el paso 3.

CRITICA: SIN_OBJECIONES
