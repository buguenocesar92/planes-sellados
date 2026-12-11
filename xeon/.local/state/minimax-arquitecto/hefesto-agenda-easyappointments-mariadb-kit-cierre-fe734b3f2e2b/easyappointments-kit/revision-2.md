# Revisión del plan `easyappointments-kit`, ronda 2

Los cinco ítems de la revisión 1 están corregidos. Ya hay evidencia en verde de las Tareas 3, 4 y 5, y `red-team-fuzzer` y `universal-pattern-detector` salen con 0. Ninguno se repite.

El núcleo está bien: `scripts/restore.py`, `tests/stubs/docker`, `deploy-check.sh`, `deploy/.env.example`, `db_seguro.py` y las suites cumplen el plan.

- Hay un cambio respecto del plan en `scripts/restore.py:72-87`. Usa `config --format json --no-interpolate` en vez de `--services`/`--images`. Lo acepto: la justificación está en el commit `b93ce96` (el orden de las dos listas no coincide), el compose no usa `env_file` y la salida se captura sin imprimirse, así que el criterio 6 se cumple.
- El rojo de la Tarea 1 no coincide con el que anticipaba el plan: el test 12 sale `ok`. Tiene sentido, porque la lista fija también aceptaba ese esqueleto. El test 14 sí demuestra el bug.

Quedan estos problemas:

1. **`scripts/ensayo_restauracion.sh:28,31,77,140`: un `rm -rf` sobre una ruta cualquiera.** El script acepta un directorio de trabajo como argumento, que el plan no pedía. Lo borra con `rm -rf -- "$WORK"` al empezar y otra vez en el `trap` de salida. La única protección (líneas 45-48) excluye el repo y `/tmp`. Basta un `bash scripts/ensayo_restauracion.sh ~` para borrar el home del operador.
   **Corrección:** quitar el argumento posicional y usar siempre `${XDG_CACHE_HOME:-$HOME/.cache}/hefesto-agenda-ensayos`, como dice el plan (paso 1 de la Tarea 4). Si se quiere conservar el argumento, el script solo puede borrar un directorio que él mismo creó:
   - con `mkdir` sobre una ruta que no exista, o
   - con un directorio que traiga un archivo marcador `.hefesto-ensayo` escrito por el script; si existe y no trae la marca, se aborta con `fallar`.

2. **`.github/workflows/ci.yml:93`: la comprobación del contexto de build pasa cuando el contexto está vacío.** `if [ -n "$CTX" ] && [ ! -f "$CTX/Dockerfile" ]` deja pasar el caso en que el servicio `app` no tiene `build` o no tiene `context`. Eso incumple el criterio 3 de la Tarea 3: el paso debe fallar si el contexto no contiene el `Dockerfile` de la raíz.
   **Corrección:** `if [ -z "$CTX" ] || [ ! -f "$CTX/Dockerfile" ]; then echo "::error::…"; exit 1; fi`.

3. **`docs/CONTRATO-RESPALDO.md:27-30`: el contrato afirma una validación que el kit no hace.** La regla 6 dice que el script de restauración valida "las rutas dentro del tar (nada absoluto, nada con `..`)". En `restore.py` esa validación no existe. El plan, en `## Fuera de alcance`, exige dejarla **pendiente y escrita en `docs/CONTRATO-RESPALDO.md`**; hoy la nota solo está en `catalogo.yaml` y en `RESPALDOS-TRASPASO.md`.
   **Corrección:** añadir al final de la regla 6 una nota explícita: *"Pendiente en este kit: `scripts/restore.py` todavía no valida las rutas del tar; el sha256 del manifiesto cubre la alteración del respaldo."*

4. **`scripts/ensayo_restauracion.sh:214,249`: la salida no tiene las líneas que el plan espera.** El plan pide estas líneas exactas:
   - `destino ocupado: rechazado con codigo 5`
   - `servicio restaurado: healthy`

   Hoy se imprime `destino ocupado: restauracion rechazada con codigo 5 (correcto)` y `destino sano: <id del contenedor>`, y `servicio restaurado: healthy` no aparece.
   **Corrección:**
   - Línea 214: `echo "destino ocupado: rechazado con codigo 5"`.
   - Después de `esperar_sano` en la línea 248: `echo "servicio restaurado: healthy"`.
   - Volver a correr `verificar.sh easyappointments-kit 4 'bash scripts/ensayo_restauracion.sh'`.

5. **Falta la evidencia de los criterios 1 y 2 de la Tarea 5 (`scripts/estado-coolify.sh`).** El plan pide "Con el token ausente: salida 1 y ningún secreto en pantalla" y que un `http://` a un host que no es loopback salga con 2. Ninguno de los dos casos está en `verificacion.txt`.
   **Corrección:** correr con `verificar.sh` (tarea 5) estos dos comandos y dejar su salida:
   - `COOLIFY_URL=http://10.0.0.1:8000 bash scripts/estado-coolify.sh; echo "exit=$?"` → espera `exit=2`.
   - `COOLIFY_URL=https://127.0.0.1:8000 COOLIFY_TOKEN_FILE=/nonexistent bash scripts/estado-coolify.sh; echo "exit=$?"` → espera `exit=1`.

Hay un punto que no bloquea porque viene del propio plan, pero conviene corregirlo en un plan futuro. En `scripts/restore.py:134`, `int(proc.stdout.strip() or "0")` da la base por vacía si MariaDB no devuelve nada, cuando debería abortar.

VEREDICTO: CAMBIOS
