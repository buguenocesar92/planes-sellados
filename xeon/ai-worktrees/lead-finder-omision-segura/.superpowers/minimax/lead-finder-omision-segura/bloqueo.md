# Bloqueo en la Tarea 4 (plan defectuoso, no el código)

**Estado:** Tareas 1, 2 y 3 hechas y commiteadas (f569102, 9343ff1, 96d05e1). Tarea 4: migración
`migrations/versions/20261201_0015_personal_data_backfill.py` y test
`tests/test_personal_data_backfill_migration.py` escritos; los 8 tests nuevos y
`tests/test_models.py` pasan. NO commiteada (sin commit de la Tarea 4).

**Motivo:** el comando de verificación de la Tarea 4 incluye `tests/test_migrate_preview.py`, que fija
la cabeza de Alembic en tres aserciones (`tests/test_migrate_preview.py:33`, `:53` y `:93`:
`20261113_0013`). Con la revisión nueva fallan:

- test_preview_prints_sql_and_leaves_database_unmigrated
- test_preview_from_partial_revision_only_shows_pending
- test_cli_migrate_preview_prints_revisions_and_sql
  (`AssertionError: 'revisión objetivo: 20261113_0013' ... 'revisión objetivo: 20261201_0015'`)

El plan solo autoriza editar `tests/test_models.py:71` en la Tarea 4 y prohíbe editar otros tests
existentes (regla 4). Tampoco figuran en la Tarea 2 (la 0014 ya los habría roto; allí no se corrieron).
El verde de la Tarea 4 es imposible sin tocar un test no enumerado.

**Corrección propuesta al plan (la decide el arquitecto):** autorizar en `tests/test_migrate_preview.py`
cambiar `20261113_0013` por `20261201_0015` en las líneas 33, 53 y 93 (solo la constante, mismo
patrón que `test_models.py:71`) y re-ejecutar la verificación 4 sin más cambios.

**Pendiente tras eso:** commit de la Tarea 4, Tarea 5 (docs) y Tarea 6 (cierre).
Deuda anotada (aviso del hook de seguridad, fuera de plan): `refresh.py` no marca contactos ya conocidos
(`key in known: continue`); los ya guardados los cubre el backfill de la 0015.
