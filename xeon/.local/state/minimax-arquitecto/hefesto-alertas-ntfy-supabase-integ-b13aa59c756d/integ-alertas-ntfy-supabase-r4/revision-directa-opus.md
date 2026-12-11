# Revisión: `feature/integracion-ensayo-6dic` (plan `integ-alertas-ntfy-supabase-r4`)

No encontré defectos de fondo. La restauración ya no tiene ningún camino que escriba sin comprobar el hash de `files.tar.gz`, el plan se siguió en el orden pedido y la evidencia respalda cada afirmación. Hay una limitación: en este modo no pude usar Bash, así que no corrí `git diff`. Revisé el estado final de los archivos en HEAD (el árbol está limpio, así que coincide con `0c50968`), el registro de commits del worktree, el plan, la crítica y `verificacion.txt`.

## 1. Las objeciones de la crítica (ronda 5) contra lo construido
| Objeción | Estado |
|---|---|
| 1. El resultado de `node --test` no contaba para el código de salida | Corregida: `plan.md:106` usa `{ … } \|\| exit 1`. En la evidencia (`verificacion.txt:119-128`) pasan 19 de 19, `exit=0`. |
| 2. El ensayo corría antes de la Tarea 4 | Corregida: el orden en `verificacion.txt` es 0→1→2→4→3→final. El commit `0c50968` es de las 20:07:20 UTC y el respaldo del ensayo es `20261210T200747Z`, 27 segundos después. La Tarea 4 ya estaba en verde antes en el árbol, así que el ensayo corrió sobre el código final: `restored_files=1 (files)` y `ENSAYO OK` (`:401-408`). |
| 3. Faltaba permiso de Docker para los `bats` de la Tarea 4 | Corregida (`plan.md:43-44`). |
| 4. El rojo de la Tarea 4 podía caer por un fallo de entorno | Corregida: se registró sin `--rojo` y exige que falle la aserción del mensaje y no el `setup`. La evidencia (`:202-205`) muestra el fallo en la línea 168, la aserción del mensaje, sin rastro de `setup`. |

## 2. La evidencia frente a lo que afirma el plan
- **Tarea 0:** herramientas presentes y sin `.env` en la raíz, `exit=0`.
- **Tarea 1:** quedan 0 commits de develop por integrar, n8n en verde y los tres `grep` sobre `ci.yml` pasan.
  - Leí el `ci.yml` fusionado: conserva `node --test` (`:18`), el shellcheck sobre `tests/*.sh` con `bash -n` (`:27-28`), los dos compose con `--env-file .env.example` (`:33-34`) y gitleaks 8.18.4. No hay marcadores de conflicto.
  - El mensaje del merge está en español, tal como pide el plan.
- **Tarea 2, rojo contra `ceef66c`:** los dos tests fallan en las líneas 145 y 155 (el mensaje no nombra `files.tar.gz`), no en 147 y 157. Los dos tests de control pasan.
  - Es el caso que el plan ya preveía: el rojo solo prueba que el hash se valida antes que cualquier otra cosa. Que la base no se escribe lo prueba en verde la aserción `count(*) = 0` de HEAD.
  - El reporte del constructor tiene que decirlo así. No lo vi.
- **Tarea 2, suite:** 44 de 44 en verde. Shellcheck, `bash -n`, `coolify-check` y los compose, todos `exit=0`.
- **Tarea 4:** el rojo es legítimo. Sin el arreglo, el script seguía hasta `tarfile.open` sobre la `x` y fallaba con otra traza, no con el mensaje. Después: el test focal en verde, la suite 45 de 45 y `py_compile` correcto.
- **Tarea 3:** `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1`, `restored_files=1 (files)`, `ENSAYO OK`, y `rutas_home=0`. El comprobador se anclaba al comando exacto del ensayo.
- **Tarea final:** gitleaks sin fugas (48 commits). `red-team-fuzzer` sin hallazgos. `universal-pattern-detector` solo da 4 hallazgos de nivel BAJO por largo y complejidad de `main`, que no bloquean.

## 3. Seguridad e integridad de la restauración
- **`restore.py:152-157`:** si existe `files.tar.gz`, exige su hash en el manifiesto y que coincida (`hash_adjuntos_ok`, `:73-84`). Lo comprueba antes de mirar el volumen y antes de `restore_db.py` (`:160-165`).
- **`restore_files.py:55-59`:** ahora es `if not esperado or real != esperado:`. Esto corta antes de abrir el tar y antes de cualquier `docker`, así que el script también falla cerrado cuando se llama solo.
- **Casos raros del manifiesto:** si `files_sha256` es `null` o no es un diccionario, `.get` lanza `AttributeError` y el script sale con error. También falla cerrado.
- **Otros caminos:** busqué el resto de los usos de `files.tar.gz` y de extracción de tar. Solo los usan `restore.py` y `restore_files.py`, y ningún script de shell restaura por su cuenta (el ensayo pasa por `restore.py`). No queda ningún camino que restaure sin hash.
- **Respaldos válidos:** `backup.py:131,153,169` siempre escribe `files_sha256['files.tar.gz']` cuando genera el archivo, así que exigir el hash no rompe respaldos válidos.
- **Secretos y rutas del host:** los tests usan claves de prueba (`clave-ficticia`). `.superpowers/` está excluido del repo. La salida del ensayo no contiene `/home/`; solo una ruta `/tmp` efímera.

## 4. Observaciones que no bloquean
1. **El código 99 del `docker` falso no prueba lo que dice el plan.** Está en `tests/restore.bats:163,167`. Si el script llegara a llamar a `docker`, `subprocess.run(..., check=True)` lanzaría `CalledProcessError` y Python saldría con 1, no con 99. Así, `[ "$status" -ne 99 ]` pasaría igual y no demuestra que no se escribió en el volumen.
   - Hoy lo garantiza el orden del código (el error salta antes de cualquier `docker`) más la aserción del mensaje.
   - Para una próxima ronda: que el `docker` falso cree un archivo marcador y el test exija que no exista.
2. **Hay una pequeña ventana entre la comprobación del hash y la extracción.** `restore_files.py` abre `files.tar.gz` tres veces: hash, listado y extracción. Si alguien cambiara el archivo entre medio, se extraería sin verificar. Solo podría hacerlo quien tenga acceso local al directorio del respaldo, así que el riesgo es bajo.
3. **Las dos fuentes del hash son distintas.** `restore_db.py:96-101` acepta el hash desde `SHA256SUMS`, mientras que la restauración de adjuntos solo lo acepta desde el manifiesto. Lo de adjuntos es más estricto y es coherente con `backup.py`; lo anoto solo como diferencia entre scripts.
4. **El hash protege contra corrupción, no contra un atacante.** Quien pueda editar el directorio del respaldo también puede editar el manifiesto. Es una limitación del diseño que ya existía.

## 5. Lo que no pude verificar (sin Bash)
- El diff literal `ceef66c..88a872b` y `88a872b..HEAD`. Revisé el resultado final de `scripts/restore.py`, `scripts/restore_files.py` y `tests/restore.bats`, no las líneas cambiadas.
- Que el merge no haya perdido nada del `ci.yml` de `origin/develop`. No tengo ese archivo local: el checkout principal está en otra rama. Lo único que lo respalda son los tres `grep` de la Tarea 1 y que el archivo fusionado es coherente.
- Las líneas finales de los mensajes de `0cfcbc8` y `0c50968`, es decir, que no lleven atribución a la IA. El registro de commits solo muestra el asunto, que coincide con el del plan.

Antes de abrir la PR conviene correr `git log -2 --format=%B` y `git diff 88a872b^2 0cfcbc8 -- .github/workflows/ci.yml` para cerrar esos tres puntos. Es zona sensible, así que la PR queda abierta sin merge hasta la revisión de otra casa, como fija el plan.

VEREDICTO: APROBADO
