cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-06T18:05:33-03:00 contexto: git archive HEAD 64b8e99 + .superpowers/minimax/kit-cotizaciones-odoo-r3/plan.md
---
- [FONDO] **Ronda r3, líneas 12–15 y Tarea 6:** el encargo parte de un `git archive HEAD`, que no conserva `.git`. Por tanto, `git status`, `git diff`, los commits exigidos y los cierres que usan `git log`/`git status` no pueden ejecutarse como están planteados.
- [FONDO] **Tarea 5, líneas 229–233:** `job.services.db.network` no es una propiedad disponible del contexto de servicios de GitHub Actions. Además, el servicio no publica puertos; el contenedor Odoo no tendrá una red/DNS `db` utilizable y no podrá conectar a PostgreSQL.
- [FONDO] **Tarea 1, líneas 131–145; Tarea 5, líneas 233–235:** los chequeos solo exigen alguna fila ACL por modelo, cinco archivos de test importados y al menos un test ejecutado. Pasan con permisos demasiado amplios, sin reglas multiempresa o sin los tests de Review Focus. Es especialmente débil porque los snapshots contienen datos personales de clientes; los datos ficticios del seed no cubren la protección de los datos en uso.
- [FONDO] **Tareas 3–5:** la idempotencia se prueba con un XML-RPC falso; `scripts/verify.sh`, que podría comprobar el flujo contra Odoo real, se declara no ejecutable localmente y no figura en los pasos del CI. Así, la integración real del importador y sus `external_id` no queda verificada.

CRITICA: OBJECIONES
--- rc=0
