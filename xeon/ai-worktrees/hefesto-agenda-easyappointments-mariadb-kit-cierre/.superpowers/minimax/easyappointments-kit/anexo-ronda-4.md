# Anexo ronda 4 — correcciones de la revisión 3 (Codex)

Slug: `easyappointments-kit` · Worktree: `/home/cesar/ai-worktrees/hefesto-agenda-easyappointments-mariadb-kit-cierre`

## Los seis ítems de `revision-3.md`

1. **`deploy/` en el respaldo.** `scripts/backup.py` copia ahora `deploy/` (la receta: compose,
   contrato de variables y README) y lo hashea en el manifiesto. Ningún `.env` viaja en claro:
   `sin_secreto()` deja fuera los `.env` de cualquier subdirectorio y la detección de secretos de
   `respaldo_contrato.py` recorre todo el árbol (antes solo miraba la raíz). Catálogo,
   `docs/RESPALDOS-TRASPASO.md` y `deploy/README.md` actualizados: la deuda de `deploy/` sale de
   `catalogo.yaml`.
   Pruebas: `tests/backup_restore.bats` (el respaldo incluye la receta; ningún `.env` en claro).
2. **Los cuatro recursos del panel.** `scripts/estado-coolify.sh` pide `applications`,
   `databases`, `projects` y `resources`, y exige que cada respuesta sea 200: si uno falla, el
   estado que se informa no es del todo cierto y no se informa en silencio. El catálogo ya no
   afirma datos que el script no comprueba.
   Pruebas: `tests/coolify_contrato.bats` (con un `curl` falso que registra las URLs pedidas).
3. **Escape de lo que viaja por SSH.** La URL y el término de búsqueda iban sin escapar al shell
   del host remoto: un `;` en ellos ejecutaba un comando allí. Ahora van con `printf '%q'` (la vía
   local no los mete en un shell: viajan como argumentos).
   Pruebas: `tests/coolify_contrato.bats` (búsqueda con `;` y metacaracteres, con un `ssh` falso
   que registra la línea remota).
4. **Auditoría de todos los abortos.** `scripts/restore.py` audita con `resultado=abortado` todo
   fallo de una restauración **confirmada**: manifiesto alterado, checksum, `app` activa en el
   destino, destino con datos, base no vacía. El `--dry-run` sigue sin escribir nada (tampoco el
   log). Pruebas: `tests/backup_restore.bats` (manifiesto alterado y `app` activa).
5. **Un aborto no escribe en el destino.** `tests/stubs/docker` deja constancia (`STUB_ESCRITURA_DIR`)
   de lo que escribe en el destino: importar el dump o extraer el tar. Hay una prueba de control
   (una restauración correcta sí marca las dos escrituras) y dos de aborto que comprueban que no
   hay ninguna marca.
6. **El valor sensible no se filtra.** La prueba comprueba que el valor de prueba del `.env` no
   aparece en la salida del `restore` (stdout + stderr), ni en `logs/restore.log`, ni en
   `restore-report.json`.

## Docker

Igual que en la ronda 3: el brief del carril prohíbe `docker` y el plan sellado lo autoriza con
alcance exacto para el ensayo de la Tarea 4. Se usó solo a través de
`scripts/ensayo_restauracion.sh` (proyectos `ensayo-a`/`ensayo-b`, subredes `10.253.240-243.0/24`,
volúmenes propios, borrado al terminar). Nada ajeno se tocó.

## La suite sigue creciendo: 35 → 45 pruebas

Las 10 nuevas cubren los seis ítems de esta ronda (8 en `tests/backup_restore.bats`, 2 en
`tests/coolify_contrato.bats`). Todas en verde.

## Sigue pendiente (no bloquea)

`scripts/restore.py`: `int(proc.stdout.strip() or "0")` da la base por vacía si MariaDB no devuelve
nada. Viene del código que especifica el plan sellado, así que no se tocó: es una re-planificación.
