## Revisión de `lead-finder-omision-segura-r3`, ronda 1

**Evidencia (`verificacion.txt`).** La contrasté con el plan y con el código.
- **Bloques abiertos:** todos los `VERIFICAR inicio` tienen su `fin`.
- **Tareas 2, 3 y 4, en rojo:** fallan por lo que el plan espera. En la 2 no existe `RetentionState` (exit 2). En la 3 no existe `app.services.personal_data` (exit 2). En la 4 no existe la migración 0015, así que la cabeza de Alembic sigue en 0014 (exit 1).
- **Tareas 1 a 6, en verde:** cada una corrió el mismo comando literal del plan y salió con 0.
- **Cierre (tarea 6):** la suite completa, `ruff check`/`format`, el chequeo de `.env.example`, `red-team-fuzzer` (0 ALTO) y `universal-pattern-detector` (0 ALTO) salen con 0. También el chequeo `CARGA_*`, el de atribución a IA y `git status` vacío.
- **Commits:** hay uno por tarea, de la 1 a la 5: f569102, 9343ff1, 96d05e1, b93d122 y cdcd69c. Se suma e34af8b, que es solo de estilo.

**Criterios de aceptación.** Los revisé contra el código.
- **Tarea 2 (retención por omisión):**
  - `retention_enabled=True` y `retention_grace_days=30` (`backend/app/core/config.py:55-57`).
  - `schedule_status`, `confirm`, `_disarm` y `run_scheduled` (`backend/app/services/retention.py:215-579`) cubren los cuatro casos del plan: encendida y con tabla (arma e informa, o purga si está activa), sin tabla (informa y nunca purga), apagada (desarma y solo informa) y confirmar estando apagada (lo rechaza).
  - La API responde 409 y 503 con los códigos pedidos, y la ruta es solo para admin (`backend/app/api/retention.py:60-84`).
  - Existe el comando `retention-confirm` en la CLI (`backend/app/cli.py:965-984`).
  - El compose y la plantilla de Coolify quedan en `true` y 30.
- **Tarea 3 (regla única de dato personal):** `is_personal_contact` sigue las reglas en el orden pedido e importa `FREE_EMAIL_DOMAINS` sin duplicarla. Los cuatro escritores la usan, y la marca solo se pone, nunca se quita (`dedup.py:186-196`, `enrichment.py:217-229`, `refresh.py:187-190`, `instagram_enrichment.py:104,228`). Además `refresh.py` ahora guarda `phone_type`. En la exportación, `_first` filtra cualquier tipo de contacto y el teléfono de respaldo `normalized_phone` respeta la regla (`export.py:178-221`).
- **Tarea 4 (backfill):**
  - La migración 0015 no importa nada de `app`.
  - La lista de dominios es una copia congelada, y un test fija que coincide con la de la app.
  - Hace un SELECT con conteos por tipo y después un solo UPDATE.
  - Borra `armed_at` solo si no hay `confirmed_at`.
  - El log trae solo conteos y el `downgrade` no hace nada.
- **Tarea 5 (documentación):** los tres runbooks traen los seis puntos en el orden pedido. Lo revisé en `docs/deployment-contabo.md:295-314`.
- **Tests:** los tres tests nuevos son copia fiel del plan. El único cambio es el docstring de `test_personal_data_backfill_migration.py`, acortado para cumplir E501, sin tocar ninguna aserción. Los tests existentes editados son solo los autorizados: `test_retention.py:344,395,423`, `test_models.py:71`, `test_api.py`, `test_export.py:52-70` y `test_migrate_preview.py`, este último por la corrección del arquitecto.

**Seguridad.** No encontré inyección: el SQL de la migración es SQLAlchemy Core con dominios constantes. `confirm` es solo para admin, así que no hay IDOR. No hay SSRF ni secretos en el código, y el log de la migración no imprime valores de contactos.

**Observaciones (no bloquean):**
- **Commit de la Tarea 1:** además de `.gitignore`, deja de versionar `backend/public_lead_finder.egg-info/`. Se sale de la lista de archivos del plan, porque el plan suponía que ese directorio no estaba versionado y sí lo estaba. Hacía falta para que `git status --short` quedara vacío. Es salida de build y `Dockerfile.backend` no depende de ella (`pip install .`). El motivo quedó en el mensaje del commit.
- **Mensaje de la CLI tras confirmar:** `retention-confirm` imprime «efectiva desde: <armado+30d>» aunque la retención ya esté en modo `active`. Así lo dice el plan, pero confunde. Se puede afinar en otro carril.
- **Espacios al final del correo:** la migración compara `lower(value) LIKE '%@dominio'` sin quitar espacios, mientras que la regla de la app sí los quita. Solo cambia el resultado si hay correos guardados con espacios al final.
- **Antes del merge:** queda pendiente la decisión del plan sobre tratar los correos gratuitos (Gmail, Hotmail) como dato personal. Los saca de las exportaciones por omisión y los borra a los 180 días, así que debe validarla César.

VEREDICTO: APROBADO
