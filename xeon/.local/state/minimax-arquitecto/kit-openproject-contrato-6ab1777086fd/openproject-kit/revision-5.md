# Revisión ronda 5: openproject-kit

Los seis ítems de la revisión 4 están corregidos. Comprobé cada uno en el código, no solo en `verificacion.txt`.

**Ítems de la revisión 4:**

1. **El destino ya no se crea antes de validar el tar.** En `scripts/restore.sh` la sección 3 (`:100-103`) solo comprueba que el destino esté vacío. El `mkdir -p "$DESTINO"` y el `chmod 700` están ahora en `:231-232`, al principio de la sección 7 y fuera del `if`. El orden es el que pide el plan: `validar` (`:131`), luego `contar_tablas_del_destino` (`:180`), luego la sección 7 y por último el `mkdir`. Cada una de las dos líneas aparece una sola vez.
2. **Tests de tar inválido en `tests/restauracion_base.bats`:**
   - Los tres tests (`:98-100`, `:118-120`, `:137-139`) llevan ya el `run grep … pg_restore` seguido de `[ "$status" -ne 0 ]` y de `[ ! -e "$BATS_TEST_TMPDIR/destino" ]`. Quedan dos `! grep`, en `:64` y `:76`, y los dos son la última línea de su test.
   - Están los tests del enlace duro (`:156`) y del tar corrupto (`:170`).
   - `scripts/respaldo_contrato.py:298-302` envuelve la lectura en `except tarfile.TarError` y lanza `RespaldoError(…, 2)`.
   - El rojo de la tarea 11 falla justo donde debía: el destino en las líneas 100, 120 y 139, y el código 2 en la 173. El verde siguiente sale con 0.
3. **Cifrado comprobado por contenido.** `tests/ensayo-restauracion.sh:336-351` comprueba la cabecera `age-encryption.org/v1` con `head -c 21` y rechaza cualquier fichero que empiece por `PGDMP` o por la firma de gzip (`\x1f\x8b`). El log es el del plan.
4. **Destino ocupado.** `tests/ensayo-restauracion.sh:394-410` coincide literalmente con el plan: la ruta en `OCUPADO`, la guarda `! -e`, la salida a `restauracion-ocupada.log`, el `grep -qE` del mensaje y el log con el texto real de la puerta.
5. **`tests/tls_destino.bats:335`** exige ahora `!= *"destino no admisible"*`.
6. **Evidencia en `verificacion.txt`:**
   - Hay bloques `tarea=8` a `tarea=15`, cada uno con su número, y todos salen con 0. No hay ningún `not ok` en los verdes.
   - La tarea 15 se registró dos veces y las dos muestran `ningun fichero del respaldo lleva el texto plano…` y `…por la puerta de la base: no esta vacio (218 tablas en public)`, además de `ENSAYO REAL OK`.
   - La verificación final usa el comando completo, con los tres hashes (`^c075b94c`, `^64e11e5d`, `^46dbfa08`), y sale con 0. Pasan 139 tests.
   - Los dos escáneres salen con 0: ningún hallazgo alto ni medio.

**Seguridad:** en este diff no veo inyección, IDOR, SSRF ni secretos nuevos. La clave del ensayo y el par age son sintéticos y viven solo en el sandbox.

**Fuera del plan (no bloquea):**
- El commit `062f8c0` parte `export AGE_RECIPIENT="$(…)"` en una asignación y un `export` aparte (`tests/ensayo-restauracion.sh:178-179`) para pasar el aviso SC2155 de shellcheck. El comportamiento no cambia.
- Los dos ensayos de la tarea 15 (16:15 y 16:22, hora local) se ejecutaron antes de ese commit (16:26). Como el cambio no altera el comportamiento, la evidencia sigue valiendo.
- `verificacion.txt` no incluye la comprobación estática del paso 3 de la tarea 15 (`ENSAYO_TEXTO_OK`, con shellcheck sobre el ensayo). El plan no pedía registrarla con `verificar.sh`, y ese commit existe precisamente para pasar shellcheck.

VEREDICTO: APROBADO
