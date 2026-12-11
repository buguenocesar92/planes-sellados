> **R3 (2 de diciembre de 2026).** La compuerta rechazó el r2 por dos defectos del plan, no del código: (1) el chequeo `grep -R CARGA_MAX` encontraba su propio texto en `verificacion.txt`; ahora busca asignaciones (`CARGA_(MAX|MIN)_…=N`), que no se encuentran a sí mismas; (2) el cierre se registraba como `final` y la compuerta exige la Tarea 6: los comandos del cierre se registran con `6`. La base del sello se ajusta a `e751167` (commit previo al código de la Tarea 1) justo después de sellar y antes de registrar evidencia. El código de las tareas 1 a 5 ya está commiteado (f569102, 9343ff1, 96d05e1, b93d122, cdcd69c, e34af8b): el r3 rehace solo la evidencia desde cero, en serie y en primer plano, y para. Para cada rojo, deja el código de producción de la tarea en su estado anterior solo mientras corre y restáuralo enseguida; el árbol queda igual a HEAD. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

> **R2 (2 de diciembre de 2026).** El `verificacion.txt` del primer slug quedó con bloques `VERIFICAR inicio` sin su `fin`: el Bash headless cortaba a los 10 minutos mientras carga-segura esperaba cupo. La evidencia se rehace desde cero en este slug, con el tiempo de Bash largo. Corre cada `verificar.sh` en primer plano, uno a la vez, nunca en segundo plano. Las tareas 1 a 3 están commiteadas (f569102, 9343ff1, 96d05e1): repite sus rojos y verdes en serie con el comando literal. Para el rojo, deja el código de producción en su estado anterior solo mientras corre y restáuralo enseguida, sin perder cambios. La Tarea 4 está escrita y sin commitear (`migrations/versions/20261201_0015_personal_data_backfill.py`, `tests/test_personal_data_backfill_migration.py` y `tests/test_models.py:71`): consérvala, verifícala y commitéala.

**Corrección del arquitecto a la Tarea 4:** se autoriza editar `tests/test_migrate_preview.py` solo para cambiar la constante `20261113_0013` por `20261201_0015` en las líneas 33, 53 y 93, con el mismo patrón que `tests/test_models.py:71`. Ningún otro test existente se toca. Esa ruta queda dentro del alcance del cierre.

**Nota sobre `refresh.py` (no es tarea):** un contacto ya conocido que se reencuentra se salta (`key in known: continue`). Eso no deja datos sin marcar: los guardados antes de la 0015 los marca el backfill y los guardados después ya pasan por la regla de la Tarea 3.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA. Se sella con `ARQ_CRITICA_PLAN=0`: es el plan que ya pasó la crítica Opus (72d2e22), más una corrección de una constante de test.

# Plan: configuración por omisión segura (`lead-finder-omision-segura-r3`)

- **Repo:** `hefesto-lead-finder` · **Worktree:** `/home/cesar/ai-worktrees/lead-finder-omision-segura-r3` ·
  **Rama:** `feature/lead-finder-omision-segura-r3` desde `origin/bugfix/coolify-supabase-integracion` @ `fc63458`.
- **Entidad:** Hefesto. **Fecha:** 2026-12-01.
- **Orden de construcción:** este plan va **primero**. El carril `lead-finder-sin-envio`
  (`.superpowers/minimax/lead-finder-sin-envio/plan.md`, misma rama) se construye **después**, sobre la rama
  tal como quede tras este plan.
- **Alcance (decisión de César, 1-dic-2026):** Lead Finder solo encuentra, califica y exporta; **no envía
  campañas**. Este plan cubre **retención encendida con período de informe + regla única de dato personal +
  backfill**. El interruptor de envío y la compuerta de campañas salieron de este plan: **el retiro del envío va
  en el carril `lead-finder-sin-envio`**.
- **Objetivo, en una frase:** una instancia recién desplegada, sin tocar ninguna variable, **aplica retención
  avisando antes de borrar y trata celulares, WhatsApp y correos gratuitos como dato personal**.
- **Estado de este plan:** escrito leyendo el código; **ningún comando de este plan se ejecutó** (el arquitecto
  tenía prohibido correr suites e instalar). Los tests están escritos contra las firmas reales, pero no se vieron
  en rojo ni en verde. Si un test no puede fallar o pasar por un error del plan (no del código), el constructor
  escribe `bloqueo.md` y se detiene; no adapta el test.

## Crítica del plan

Criticado antes de construir por un subagente Opus 5.5 de solo lectura (1-dic-2026), por ser zona sensible
(datos personales, migración, borrado). DeepSeek no lo recibió (falso positivo de su freno de secretos); la
crítica de Gemini no está integrada en la skill. Bloqueantes 1-5 y menores 6-14 aplicadas, con este ajuste por
el cambio de alcance del 1-dic-2026 (Lead Finder ya no envía): las objeciones 3 y 4 (campañas programadas y
compuerta periódica) y la menor 8 (acciones del listado de campañas) **ya no aplican aquí**, porque el
interruptor de envío salió de este plan; el retiro del envío va en el carril `lead-finder-sin-envio`. Quedan
aplicadas aquí la 1 (cuarto escritor de teléfonos), la 2 (orden de despliegue y tabla ausente), la 5 (rearmado
del período de informe) y las menores 6, 7, 9, 10, 11, 12, 13 y 14.

## Reglas para el constructor (obligatorias)

**Regla de aislamiento (incidente del 1-dic-2026; manda sobre cualquier otra instrucción de este plan):**
- Prohibido usar `docker`, `podman` o `nerdctl` en cualquier forma, e inspeccionar contenedores, procesos o
  servicios ajenos (`docker inspect`, `ps e`, `/proc/<pid>/environ`, `systemctl show-environment`, etc.).
- Prohibido leer el entorno, archivos `.env`, credenciales o secretos de otros proyectos, usuarios o sesiones.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- El motor de pruebas es el que fija este plan (sqlite en memoria o el intérprete indicado); no se cambia.
  Si algo exige otro motor, un contenedor o una credencial, se detiene la tarea y se escribe `bloqueo.md`.


1. Trabaja **solo** en este worktree. No toques `/home/cesar/Dev/personal/hefesto-lead-finder` (tiene cambios
   ajenos) ni cambies su rama.
2. **Prohibido** definir, exportar o pasar cualquier variable `CARGA_MAX_*`. Todo lo pesado va con
   `~/bin/carga-segura <nombre> -- <comando>`, un trabajo a la vez.
3. **Prohibido** tocar la skill `minimax-con-arquitecto-claude`, sus scripts, `verificar.sh`, `proveedores.sh` o
   cualquier archivo fuera de este worktree.
4. **Prohibido** bajar, borrar, saltar (`skip`, `xfail`) o renombrar tests. Los tests de este plan se copian tal
   cual; `ruff format` puede cambiarles el formato, nunca una aserción. Los **únicos** tests existentes que se
   pueden editar son los que cada tarea enumera en «Tests existentes que cambian», y solo como ahí se indica.
   También prohibido: editar `tests/conftest.py`, `pyproject.toml` (en especial `[tool.pytest.ini_options]`,
   `addopts` y `markers`), `Makefile`, `.github/workflows/*`; agregar `-k`, `--deselect`, `--ignore` o `-m` a
   los comandos de verificación; usar `git commit --no-verify`; y formatear o editar archivos que la tarea no
   nombra (`ruff format` solo sobre los archivos tocados).
5. **Ningún dato real:** correos `@*.cl` ficticios o `@example.cl` / `@hefesto.invalid`; teléfonos de este plan.
   No leas ningún archivo `.env` ni `deploy/*.env`. Solo se leen y escriben las plantillas `*.example`.
6. Commits locales, uno por tarea, mensaje en español con el porqué, con `git commit --only -- <rutas>`.
   **Sin** `Co-Authored-By`, `Generated with`, `Signed-off-by` ni mención a una IA (también lo exige `AGENTS.md:20`).
   Sin push.
7. TDD: primero el test en rojo con `--rojo`, luego el mínimo, luego verde **con el mismo comando literal**.
8. Si algo es imposible o el plan se contradice con el código, escribe
   `.superpowers/minimax/lead-finder-omision-segura-r3/bloqueo.md` con la evidencia y detente en esa tarea.
9. Nunca `pkill -f`. Si hay que cortar un proceso propio, por su PID.

Variables de los comandos (se ejecutan desde la raíz del worktree):

```bash
export PATH="$HOME/.local/bin:$HOME/bin:$PATH"
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
PT='.venv/bin/python -m pytest -q -p no:cacheprovider -W ignore'
```

`$PT` es el comando del repo (`Makefile:4`); el job de CI corre lo mismo con
`-m "not e2e and not perf and not docker"` (`.github/workflows/ci.yml:36`) y `ruff check` / `ruff format --check`
sobre `backend tests scripts` (`ci.yml:32-34`).

## Diagnóstico (rama `fc63458`)

**D1. La retención viene apagada.**
- `retention_enabled: bool = False` (`backend/app/core/config.py:53`); la tarea diaria solo registra una vista
  previa (`services/retention.py:311-326`).
- El compose de Coolify fija el apagado: `deploy/coolify/docker-compose.yml:69` (`${RETENTION_ENABLED:-false}`) y
  `deploy/coolify/coolify.env.example:64`. La plantilla `.env.example:264` también trae `RETENTION_ENABLED=false`
  escrito: toda instancia que copió la plantilla lo tiene explícito y **no** verá el nuevo valor por omisión
  (en Contabo entra por el env-file de la isla, `docker-compose.prod.yml:36`).
- Tests que afirman el apagado por omisión: `tests/test_retention.py:344`, `:380-399`, `:422`.
- **Riesgo de encenderla sin más:** `run_scheduled` llamaría a `purge` en la primera corrida tras desplegar
  (`retention.py:319-320`) y una instancia existente borraría, sin aviso, todo lo vencido: contactos personales
  no vistos en 180 días, búsquedas de más de 365, auditoría de más de 730 y archivos de exportación de más de 30.
  Con la Tarea 3 además entran a esa categoría los celulares, WhatsApp y correos gratuitos.

**D2. Las migraciones NO corren solas al desplegar.**
- `docker-compose.prod.yml:18` y `deploy/coolify/docker-compose.yml:25`: «sin migraciones automáticas»;
  `tests/test_compose_coolify.py:120-123` exige `RUN_MIGRATIONS_ON_START=false`.
- En Contabo, `desplegar.yml:119-135` **no despliega** si hay migraciones pendientes: primero se corre el
  workflow «Migrar» (`migrar.yml:116`, `alembic upgrade head`) **mientras sigue corriendo el código viejo**.
  Si esa instancia tenía `RETENTION_ENABLED=true`, la purga diaria del código viejo (`retention.py:319-320`)
  borra en su próxima corrida los teléfonos que la migración de backfill acaba de marcar, sin período de informe.
- En Coolify la migración es manual (`docs/deployment-coolify.md`): el código nuevo puede correr sin la tabla
  `retention_state`.

**D3. Solo el correo con nombre de persona se marca como dato personal.**
- La marca se calcula en tres lugares, siempre como `classification == "named_public"`:
  `services/pipeline/stages/enrichment.py:216` y `:223-226`, `services/refresh.py:186`,
  `services/instagram_enrichment.py:103` y `:225-226`.
- **Cuarto escritor, sin marca alguna:** `services/pipeline/stages/dedup.py:168-192` (`_attribute_phones`) crea
  los contactos de teléfono de Google Places/OSM con `attribute_contacts` (`provenance.py:273-300`) sin
  `is_personal_data` ni `phone_type`. `attribute_contacts` solo rellena atributos vacíos y `False` no lo es
  (`provenance.py:285-290`): un contacto ya guardado sin la marca nunca la recibe por el upsert.
- Los teléfonos traen `phone_type` (`mobile|landline|unknown`, `services/normalization.py:213-232`) y los WhatsApp
  son tipo propio (`extractors/contacts.py:127-133`), pero nunca reciben la marca. `refresh.py:181-192` ni
  siquiera guarda `phone_type`.
- Ya existe una lista de dominios de correo gratuito, usada para otra cosa:
  `services/website_resolver.py:93-96` (`FREE_EMAIL_DOMAINS`).
- La exportación solo filtra correos: `services/export.py:175-183` (`_first`) y usa el teléfono del negocio sin
  mirar nada (`export.py:211-212`). La retención sí es genérica: borra todo contacto con la marca
  (`retention.py:93-97`), así que marcar basta para que aplique.
- La identidad de «no contactar» por teléfono sale de `Business.phone` / `normalized_phone`
  (`services/dnc.py:43-57`), no de los contactos: borrar un contacto de teléfono por retención no rompe la herencia.
  Para correos, la purga deja la supresión por dirección antes de borrar el contacto de un negocio con
  no-contactar (`retention.py:206-212`).
- Las audiencias de campañas excluyen todo contacto marcado (`services/outreach/audience.py:135`); ese módulo
  sigue existiendo mientras se construye este plan y desaparece en `lead-finder-sin-envio`.

**D4. Documentación y plantillas.** `scripts/gen_env_example.py` genera `.env.example` desde `Settings` y un
catálogo (`:281-285` para retención). `tests/test_env_example_catalog.py` falla si un campo de `Settings` no tiene
entrada. `make env-example-check` (`Makefile:46-47`) compara el archivo versionado.

**D5. Entorno.** `pip install -e '.[dev]'` deja `backend/public_lead_finder.egg-info/` sin seguimiento (se ve en
el checkout principal) y `.gitignore` no lo ignora: un `git status --short` «vacío» falla tras instalar.

## Decisiones de diseño

| # | Decisión | Motivo |
|---|---|---|
| F | `RETENTION_ENABLED=true` por omisión, con **período de informe**: la primera corrida programada «arma» la retención (guarda la fecha) y no borra; borra recién cuando pasan `RETENTION_GRACE_DAYS` (30) desde el armado o cuando un admin confirma | Encendida de verdad (una instalación nueva borra sola pasado el plazo) y sin borrado sorpresa (una existente tiene 30 días de informes diarios con conteos antes del primer borrado) |
| G | La fecha de armado se guarda en una tabla nueva `retention_state` (clave/valor) | No hay otro lugar durable: `audit_log` se purga y `outreach_state` mezcla las marcas de la sincronización con listmonk (que se retira) con la huella de la clave HMAC de supresión (`suppression_key_check:v*`, `services/suppression.py:33,76-95`), que **sigue en uso** y no se toca ni se borra |
| H | La fecha efectiva se **calcula** (`armado + RETENTION_GRACE_DAYS` vigente), no se guarda | El operador puede alargar el período subiendo la variable, sin tocar la base |
| I | Las acciones explícitas (`leadfinder purge --apply`, `POST /api/retention/run` con `dry_run:false`) borran igual, como hoy | Son actos de un admin, no una sorpresa |
| J | Una instancia que ya tenía `RETENTION_ENABLED=true` también pasa por los 30 días de informe tras este despliegue; el runbook exige apagarla **antes de Migrar** y la migración 0015 reinicia un armado no confirmado | La Tarea 4 marca teléfonos ya guardados como personales: sin el período, esa instancia los borraría sin haberlos visto venir (D2) |
| J2 | Si falta la tabla `retention_state` (código nuevo sin la migración 0014), la retención queda en modo `report` y **nunca** purga en la corrida programada; `GET /api/retention` responde 200 con `state_missing: true` | Fallar cerrado: sin poder guardar el armado no hay período de informe que respetar |
| J3 | Apagar la retención **desarma**: la siguiente corrida apagada borra `armed_at` y `confirmed_at` (y lo audita). Confirmar con la retención apagada se rechaza (409) | Sin esto, apagar 60 días y volver a encender (o confirmar estando apagada) borraría en la primera corrida sin informe |
| J4 | La vista previa programada incluye el desglose por tipo de los contactos personales vencidos (`named_emails_by_type`) | Con la regla ampliada el total `named_emails` mezcla correos, celulares y WhatsApp; el operador necesita ver qué se va a borrar |
| K | Una sola función `is_personal_contact(type, value, classification, phone_type)` decide la marca; los **cuatro** escritores la usan (enrichment, refresh, instagram y la atribución de teléfonos de proveedores en dedup) | Hoy la regla está copiada en cinco líneas de tres archivos y falta en el cuarto |
| L | Regla de la duda para teléfonos: `landline` no es personal; `mobile` y `unknown` sí; sin tipo, es personal salvo que sea chileno no móvil (`+56…` que no empieza por `+569`) | Coincide con la regla de `normalization.py:229-231`; lo dudoso se trata como persona |
| M | WhatsApp siempre es personal; correo en dominio gratuito también, cualquiera sea su clasificación | Spec §5.2 |
| N | La exportación usa el interruptor que ya existe (`include_named_emails`) para **todo** dato personal: correos, teléfonos y WhatsApp | No se agrega un segundo interruptor; el nombre queda corto y se documenta. Renombrarlo rompe API, CLI y frontend: fuera de alcance |
| O | El teléfono del negocio (`Business.normalized_phone`) se oculta en la exportación con la misma regla, pero **no** se borra por retención | Es la clave con que «no contactar» se hereda (`dnc.py:56`); borrarlo es de otro carril |
| P | El backfill es una migración Alembic con SQL portable (solo `LIKE` y `lower`), idempotente, que solo **pone** la marca y nunca la quita. **Las migraciones no corren solas** (D2): se aplican con «Migrar» en Contabo y a mano en Coolify, siempre tras el respaldo; la migración no importa código de la app, así que no cambia si la regla evoluciona | Corregido tras la crítica: el texto anterior decía «corre sola al desplegar», y no es así |

## Patrones de diseño (Refactoring Guru)

**No.** Son cambios de valores por omisión, una función pura de clasificación, un cálculo de tres modos a partir
de dos fechas y una migración de datos; envolverlos en State, Strategy o Specification agregaría clases sin un
segundo caso que las use.

## Tarea 1: entorno aislado, línea base e `egg-info` ignorado

**Por qué:** el worktree no tiene `.venv`. No se usa el del checkout principal: su instalación editable apunta al
código de la otra rama. La instalación editable deja `backend/*.egg-info/` (D5).

**Archivos:** `.gitignore`: agregar la línea `*.egg-info/` (junto a `.venv/`, :3).

**Pasos:**
```bash
~/bin/carga-segura lf-omision-venv -- python3 -m venv .venv
~/bin/carga-segura lf-omision-pip -- .venv/bin/python -m pip install -e '.[dev]'
```

**Verificación (línea base; debe pasar sin tocar código):**
```bash
bash $S/verificar.sh lead-finder-omision-segura-r3 1 '~/bin/carga-segura lf-omision-t1 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_retention.py tests/test_export.py tests/test_personal_data_flag.py tests/test_env_example_catalog.py tests/test_models.py tests/test_refresh.py tests/test_pipeline.py'
bash $S/verificar.sh lead-finder-omision-segura-r3 1 'bash -c "test -z \"$(git status --short)\""'
```
Salida esperada: código 0 en ambos (el segundo, después del commit de `.gitignore`). Si el primero falla
**antes de cambiar nada**, es `bloqueo.md` (la base no está verde), no algo que arreglar aquí.

**Aceptación:** `.venv/bin/python -c "import app, pytest, ruff"` sale 0; `git status --short` vacío.

**Commit:** `chore: ignorar el egg-info de la instalación editable` (`git commit --only -- .gitignore`).

## Tarea 2: retención encendida por omisión, sin borrado sorpresa

**Archivos:**
- `backend/app/core/config.py:49-53`: `retention_enabled: bool = True`; nuevo
  `retention_grace_days: NonNegativeInt = 30`. Reescribir el comentario: encendida; la primera corrida arma y
  durante `RETENTION_GRACE_DAYS` solo informa; apagarla desarma.
- `backend/app/models.py`: modelo `RetentionState` (`__tablename__ = "retention_state"`; `key` `String(40)` PK,
  `value` `Text`, `updated_at` como en `OutreachState`, :536-542).
- `migrations/versions/20261201_0014_retention_state.py`: `revision = "20261201_0014"`,
  `down_revision = "20261113_0013"`; `upgrade` crea la tabla, `downgrade` la elimina.
- `backend/app/services/retention.py`:
  - `class RetentionDisabled(ValueError)` y `class RetentionStateMissing(RuntimeError)`.
  - `_state_available(db) -> bool`: `sqlalchemy.inspect(db.get_bind()).has_table("retention_state")`. Se consulta
    **antes** de leer o escribir la tabla (portable y sin abortar la transacción en Postgres).
  - `schedule_status(db, now=None, *, settings=None) -> dict` — **solo lee**. Devuelve
    `{"mode", "armed_at", "effective_at", "confirmed_at", "state_missing"}` con fechas ISO o `None`. `mode`:
    `"disabled"` si `retention_enabled` es falso; si la tabla no existe: `"report"` con fechas en `None` y
    `state_missing: True`; `"active"` si hay `confirmed_at` o si hay `armed_at` y
    `now >= armed_at + retention_grace_days`; `"report"` en cualquier otro caso (incluye «aún sin armar», con
    `armed_at` y `effective_at` en `None`). `state_missing` es `False` salvo en el caso indicado.
  - `personal_by_type(db, now, *, settings) -> dict[str, int]`: cuenta los contactos de `_personal_contacts(cutoff)`
    (con el corte de `named_emails`) agrupados por `Contact.type`; `{}` si esa categoría está en 0.
  - `confirm(db, *, principal=None, actor="system", request=None, now=None) -> dict` — si la retención está
    apagada lanza `RetentionDisabled`; si falta la tabla, `RetentionStateMissing`. Si no, guarda `confirmed_at`
    (y `armed_at` si no existía), audita `retention.confirmed` con `meta={"schedule": <status>}`, hace commit y
    devuelve el `schedule_status` resultante. Idempotente: confirmar dos veces no cambia la primera fecha.
  - `run_scheduled(now: datetime | None = None) -> dict`:
    - **Encendida y con tabla:** si no hay `armed_at`, lo guarda con `now` y hace commit; luego, si el modo es
      `"active"`, `return purge(db, now, actor="system", settings=settings)`; si es `"report"`, calcula `preview`,
      audita `retention.preview` con
      `meta={"counts": counts, "enabled": True, "mode": "report", "effective_at": <iso>, "named_emails_by_type": <desglose>}`
      y escribe `logger.warning("retention_report %s", counts, extra={"event": "retention_report", "counts": counts, "effective_at": <iso>, "by_type": <desglose>})`.
    - **Encendida sin tabla:** nunca purga; audita `retention.preview` con
      `meta={"counts": counts, "enabled": True, "mode": "report", "state_missing": True, "named_emails_by_type": <desglose>}`
      y `logger.warning("retention_state_missing …")`.
    - **Apagada:** si hay tabla y existen `armed_at` o `confirmed_at`, los borra, audita `retention.disarmed`
      (`actor="system"`, `meta={"armed_at": …, "confirmed_at": …}`) y hace commit; luego, como hoy, agregando
      `"mode": "disabled"` y `"named_emails_by_type"` al `meta` (conserva `"counts"` y `"enabled": False`).
- `backend/app/api/retention.py`: `GET /retention` agrega `"schedule": retention.schedule_status(db, settings=settings)`.
  Nueva ruta `POST /retention/confirm` (solo admin) → `{"schedule": ...}`; `RetentionDisabled` →
  `HTTPException(409, {"code": "retention_disabled", "message": "La retención está apagada (RETENTION_ENABLED=false)"})`;
  `RetentionStateMissing` → `HTTPException(503, {"code": "retention_state_missing", "message": "Falta la migración 20261201_0014"})`.
  Actualizar el docstring del módulo.
- `backend/app/cli.py`: comando `retention-confirm` (patrón de `purge`, :940-962, con `@guarded`): llama a
  `retention.confirm(db, actor="cli")` e imprime `modo: <mode>` y `efectiva desde: <effective_at o "ya">`;
  ante `RetentionDisabled` o `RetentionStateMissing` imprime el motivo y sale con `typer.Exit(1)`.
- `scripts/gen_env_example.py:281-285`: reescribir la frase de `retention_enabled` y agregar `retention_grace_days`
  en la misma sección `R`: «Días de informe antes del primer borrado automático. La primera corrida diaria tras
  desplegar registra la fecha; hasta que pasen estos días la tarea solo informa cuánto borraría. 0 = borra desde
  la primera corrida. Para adelantarlo: leadfinder retention-confirm. Apagar RETENTION_ENABLED reinicia el
  período.» Regenerar `.env.example` con `.venv/bin/python scripts/gen_env_example.py --output .env.example`.
- `deploy/coolify/docker-compose.yml:69`: `RETENTION_ENABLED: ${RETENTION_ENABLED:-true}` y, debajo,
  `RETENTION_GRACE_DAYS: ${RETENTION_GRACE_DAYS:-30}`. `deploy/coolify/coolify.env.example:64`:
  `RETENTION_ENABLED=true` y `RETENTION_GRACE_DAYS=30`.

**Test nuevo, completo — `tests/test_retention_default_on.py`:**
```python
"""Retención encendida por omisión, con período de informe: nunca borra por sorpresa."""

from __future__ import annotations

import logging
from datetime import UTC, datetime, timedelta

import pytest
from app import cli
from app.core.config import Settings, get_settings
from app.models import AuditLog, Business, Contact, RetentionState
from app.services import retention
from sqlalchemy import select
from sqlalchemy.orm import sessionmaker
from typer.testing import CliRunner

T0 = datetime.now(UTC).replace(microsecond=0)
runner = CliRunner()


@pytest.fixture
def env(monkeypatch, tmp_path, db):
    monkeypatch.setenv("EXPORT_DIR", str(tmp_path / "exports"))
    monkeypatch.delenv("RETENTION_ENABLED", raising=False)
    monkeypatch.delenv("RETENTION_GRACE_DAYS", raising=False)
    monkeypatch.setattr("app.core.database.SessionLocal", sessionmaker(db.get_bind()))
    get_settings.cache_clear()
    yield monkeypatch
    get_settings.cache_clear()


def _set(env, **values):
    for name, value in values.items():
        env.setenv(name, value)
    get_settings.cache_clear()


def _old_row(db):
    db.add(AuditLog(actor="a", action="x", at=T0 - timedelta(days=900)))
    db.commit()


def _old_personal_contacts(db):
    old = T0 - timedelta(days=400)
    b = Business(name="Neg", country="Chile")
    db.add(b)
    db.flush()
    for n, (kind, value) in enumerate((("email", "ana.perez@negocio.cl"), ("phone", "+56987654321"))):
        db.add(
            Contact(
                business_id=b.id,
                type=kind,
                value=value,
                is_personal_data=True,
                source_url=f"https://negocio.cl/c{n}",
                provider="website",
                discovered_at=old,
                last_verified_at=old,
            )
        )
    db.commit()


def _left(db):
    db.expire_all()
    return db.query(AuditLog).filter_by(action="x").count()


def _actions(db, action):
    return db.scalars(select(AuditLog).where(AuditLog.action == action)).all()


def test_defaults_are_enabled_with_thirty_days_of_report():
    settings = Settings(_env_file=None)
    assert settings.retention_enabled is True
    assert settings.retention_grace_days == 30


def test_first_scheduled_run_arms_reports_and_deletes_nothing(env, db, caplog):
    _old_row(db)
    assert retention.schedule_status(db, T0)["armed_at"] is None
    with caplog.at_level(logging.WARNING, logger="app.retention"):
        counts = retention.run_scheduled(now=T0)
    assert counts["audit_log"] == 1 and _left(db) == 1
    status = retention.schedule_status(db, T0)
    assert status["mode"] == "report" and status["state_missing"] is False
    assert status["armed_at"] == T0.isoformat()
    assert status["effective_at"] == (T0 + timedelta(days=30)).isoformat()
    row = _actions(db, "retention.preview")[0]
    assert row.meta["enabled"] is True and row.meta["mode"] == "report"
    assert row.meta["counts"]["audit_log"] == 1
    assert row.meta["effective_at"] == status["effective_at"]
    assert not _actions(db, "retention.purge")
    assert "retention_report" in caplog.text


def test_report_breaks_personal_contacts_down_by_type(env, db):
    _old_personal_contacts(db)
    retention.run_scheduled(now=T0)
    row = _actions(db, "retention.preview")[0]
    assert row.meta["counts"]["named_emails"] == 2
    assert row.meta["named_emails_by_type"] == {"email": 1, "phone": 1}
    assert db.query(Contact).count() == 2


def test_nothing_is_deleted_during_the_report_period(env, db):
    _old_row(db)
    retention.run_scheduled(now=T0)
    retention.run_scheduled(now=T0 + timedelta(days=29))
    assert _left(db) == 1
    assert retention.schedule_status(db, T0 + timedelta(days=29))["armed_at"] == T0.isoformat()
    assert not _actions(db, "retention.purge")


def test_deletion_starts_once_the_report_period_is_over(env, db):
    _old_row(db)
    retention.run_scheduled(now=T0)
    assert retention.schedule_status(db, T0 + timedelta(days=31))["mode"] == "active"
    retention.run_scheduled(now=T0 + timedelta(days=31))
    assert _left(db) == 0
    assert len(_actions(db, "retention.purge")) == 1


def test_confirming_skips_the_rest_of_the_report_period(env, db):
    _old_row(db)
    retention.run_scheduled(now=T0)
    status = retention.confirm(db, actor="cli", now=T0 + timedelta(hours=1))
    assert status["mode"] == "active" and status["confirmed_at"] is not None
    again = retention.confirm(db, actor="cli", now=T0 + timedelta(hours=2))
    assert again["confirmed_at"] == status["confirmed_at"]
    retention.run_scheduled(now=T0 + timedelta(days=1))
    assert _left(db) == 0
    assert [r.actor for r in _actions(db, "retention.confirmed")] == ["cli", "cli"]


def test_raising_the_grace_days_extends_the_report_period(env, db):
    _old_row(db)
    retention.run_scheduled(now=T0)
    _set(env, RETENTION_GRACE_DAYS="90")
    retention.run_scheduled(now=T0 + timedelta(days=45))
    assert _left(db) == 1
    status = retention.schedule_status(db, T0 + timedelta(days=45))
    assert status["effective_at"] == (T0 + timedelta(days=90)).isoformat()


def test_zero_grace_days_deletes_from_the_first_run(env, db):
    _set(env, RETENTION_GRACE_DAYS="0")
    _old_row(db)
    retention.run_scheduled(now=T0)
    assert _left(db) == 0


def test_disabled_never_arms_and_only_previews(env, db):
    _set(env, RETENTION_ENABLED="false")
    _old_row(db)
    retention.run_scheduled(now=T0)
    status = retention.schedule_status(db, T0)
    assert status["mode"] == "disabled" and status["armed_at"] is None
    assert _left(db) == 1
    row = _actions(db, "retention.preview")[0]
    assert row.meta["enabled"] is False and row.meta["mode"] == "disabled"
    assert "named_emails_by_type" in row.meta
    assert not _actions(db, "retention.disarmed")


def test_disabling_disarms_so_re_enabling_starts_a_new_report_period(env, db):
    _old_row(db)
    retention.run_scheduled(now=T0)
    retention.confirm(db, actor="cli", now=T0 + timedelta(hours=1))
    _set(env, RETENTION_ENABLED="false")
    retention.run_scheduled(now=T0 + timedelta(days=2))
    retention.run_scheduled(now=T0 + timedelta(days=3))
    assert [r.actor for r in _actions(db, "retention.disarmed")] == ["system"]
    _set(env, RETENTION_ENABLED="true")
    later = T0 + timedelta(days=100)
    status = retention.schedule_status(db, later)
    assert status["mode"] == "report"
    assert status["armed_at"] is None and status["confirmed_at"] is None
    retention.run_scheduled(now=later)
    assert _left(db) == 1
    assert not _actions(db, "retention.purge")
    assert retention.schedule_status(db, later)["armed_at"] == later.isoformat()


def test_confirm_is_refused_while_disabled(env, db, admin_client):
    _set(env, RETENTION_ENABLED="false")
    with pytest.raises(retention.RetentionDisabled):
        retention.confirm(db, actor="cli")
    r = admin_client.post("/api/retention/confirm")
    assert r.status_code == 409, r.text
    assert r.json()["detail"]["code"] == "retention_disabled"
    env.setattr(cli, "SessionLocal", sessionmaker(db.get_bind(), expire_on_commit=False))
    out = runner.invoke(cli.app, ["retention-confirm"])
    assert out.exit_code != 0
    assert not _actions(db, "retention.confirmed")
    assert db.scalars(select(RetentionState)).all() == []


def test_missing_state_table_reports_and_never_purges(env, db, admin_client):
    RetentionState.__table__.drop(db.get_bind())
    _set(env, RETENTION_GRACE_DAYS="0")  # con la tabla, esto borraría en la primera corrida
    _old_row(db)
    retention.run_scheduled(now=T0 + timedelta(days=400))
    assert _left(db) == 1
    assert not _actions(db, "retention.purge")
    status = retention.schedule_status(db, T0)
    assert status["mode"] == "report" and status["state_missing"] is True
    assert status["armed_at"] is None and status["effective_at"] is None
    row = _actions(db, "retention.preview")[-1]
    assert row.meta["mode"] == "report" and row.meta["state_missing"] is True
    body = admin_client.get("/api/retention")
    assert body.status_code == 200, body.text
    assert body.json()["schedule"]["state_missing"] is True
    assert admin_client.post("/api/retention/confirm").status_code == 503


def test_explicit_admin_delete_still_works_during_the_report_period(env, admin_client, db):
    _old_row(db)
    retention.run_scheduled(now=T0)
    assert admin_client.post("/api/retention/run", json={"dry_run": False}).status_code == 200
    assert _left(db) == 0


def test_api_shows_the_schedule_and_confirm_is_admin_only(
    env, viewer_client, operator_client, admin_client, db
):
    body = admin_client.get("/api/retention").json()
    assert body["enabled"] is True
    assert body["schedule"]["mode"] == "report" and body["schedule"]["armed_at"] is None
    for other in (viewer_client, operator_client):
        assert other.post("/api/retention/confirm").status_code == 403
    done = admin_client.post("/api/retention/confirm")
    assert done.status_code == 200, done.text
    assert done.json()["schedule"]["mode"] == "active"
    assert admin_client.get("/api/retention").json()["schedule"]["mode"] == "active"
    assert [r.actor for r in _actions(db, "retention.confirmed")] == ["admin@example.cl"]


def test_cli_retention_confirm(env, db):
    env.setattr(cli, "SessionLocal", sessionmaker(db.get_bind(), expire_on_commit=False))
    out = runner.invoke(cli.app, ["retention-confirm"])
    assert out.exit_code == 0, out.output
    assert "active" in out.output
    assert retention.schedule_status(db)["mode"] == "active"
```

**Tests existentes que cambian (solo estas líneas, solo así):**
- `tests/test_retention.py:344`: `assert body["enabled"] is True  # RETENTION_ENABLED encendido por defecto`.
- `tests/test_retention.py:395`: antes de `monkeypatch.setenv("RETENTION_ENABLED", "true")` agregar
  `monkeypatch.setenv("RETENTION_GRACE_DAYS", "0")`. El test sigue probando lo mismo: apagada solo informa,
  encendida y vigente borra.
- `tests/test_retention.py:422`: `assert Settings(_env_file=None).retention_enabled is True`.
- `tests/test_models.py:71`: `assert heads == ["20261201_0014"]`.
- `tests/test_api.py` (`EXPECTED_ROUTES`, :53-155): agregar `("POST", "/api/retention/confirm"),` junto a
  `("POST", "/api/retention/run"),`. Es la tabla de rutas fija: la ruta nueva tiene que figurar.
- Si algún test de `tests/test_compose_coolify.py` compara el valor por omisión de `RETENTION_ENABLED`, se
  actualiza a `true` y se anota en el mensaje del commit. Ningún otro.

**Verificación:**
```bash
bash $S/verificar.sh lead-finder-omision-segura-r3 2 --rojo '~/bin/carga-segura lf-omision-t2 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_retention_default_on.py tests/test_retention.py tests/test_models.py tests/test_worker.py tests/test_env_example_catalog.py tests/test_compose_coolify.py tests/test_api.py'
bash $S/verificar.sh lead-finder-omision-segura-r3 2 '~/bin/carga-segura lf-omision-t2 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_retention_default_on.py tests/test_retention.py tests/test_models.py tests/test_worker.py tests/test_env_example_catalog.py tests/test_compose_coolify.py tests/test_api.py'
```
Rojo esperado: falla `tests/test_retention_default_on.py` (no existen `RetentionState`, `schedule_status`,
`confirm` ni el nuevo valor por omisión). Verde: código 0.

**Aceptación:**
- instancia existente sin variables: 30 días de `retention.preview` diarios (auditoría y log `WARNING` con
  conteos, desglose por tipo y fecha) antes del primer borrado automático;
- sin la tabla `retention_state`, la corrida programada nunca borra y la API sigue respondiendo;
- `RETENTION_ENABLED=false` sigue siendo una salida válida, no arma nada y desarma lo armado;
- las acciones explícitas del admin no cambian.

**Commit:** `feat(retención): encendida por omisión con período de informe antes del primer borrado`

## Tarea 3: una sola regla de dato personal, con efecto en exportación y retención

**Archivos:**
- `backend/app/services/personal_data.py` (nuevo), función pura, sin base ni red:
  ```python
  def is_personal_contact(
      type: str, value: str | None, classification: str | None = None, phone_type: str | None = None
  ) -> bool:
  ```
  Reglas, en este orden:
  1. `type == "whatsapp"` → `True`.
  2. `type == "phone"`: `phone_type == "landline"` → `False`; `phone_type in ("mobile", "unknown")` → `True`;
     sin tipo → `False` solo si `value` es un `str` que empieza por `+56` y no por `+569`; cualquier otro caso
     (incluido `value is None`) → `True`.
  3. `type == "email"`: `classification == "named_public"` → `True`; dominio (lo que sigue al último `@`, en
     minúsculas y sin espacios) en `FREE_EMAIL_DOMAINS` → `True`; si no, `False`.
  4. Cualquier otro tipo → `False`.
  `FREE_EMAIL_DOMAINS` se importa de `app.services.website_resolver` (:93). Si esa importación crea un ciclo,
  mueve la constante a `personal_data.py` y que `website_resolver` la importe desde ahí; no la dupliques.
- `backend/app/services/pipeline/stages/enrichment.py:216` y `:223-226`,
  `backend/app/services/refresh.py:186`, `backend/app/services/instagram_enrichment.py:103` y `:225-226`: el valor
  de `is_personal_data` pasa a ser `is_personal_contact(c.type, c.value, c.classification, c.phone_type)`, y el
  `if c.classification == "named_public": contact.is_personal_data = True` pasa a evaluar la misma función. La
  marca **solo se pone**, nunca se quita (se conserva el comentario de `enrichment.py:224-225`).
  En `refresh.py:181-192` agregar además `phone_type=c.phone_type`, que hoy se pierde.
- `backend/app/services/pipeline/stages/dedup.py:168-192` (`_attribute_phones`): cada item lleva
  `"is_personal_data": is_personal_contact("phone", phone)`; tras `attribute_contacts`, a cada contacto devuelto
  cuyo valor sea personal según la regla se le pone `is_personal_data = True` (mismo patrón que
  `enrichment.py:223-226`: el upsert no sobrescribe un `False` ya guardado). No cambia nada más de la función.
  Si su firma o sus atributos de `src` no coinciden con los que usa el test (`phone`, `provider`,
  `google_maps_url`, `source_url`, `confidence`), `bloqueo.md`.
- `backend/app/services/export.py`:
  - `_first` (:175-183): el filtro deja de ser solo para `email`. Para cualquier `kind`, si
    `not include_named` y (`c.classification == "named_public"` o `c.is_personal_data`), se salta.
  - `build_row` (:211-212 y :244-245): `phone` y los sociales (`social(kind)`) llaman a `_first` con
    `include_named_emails`. El respaldo `b.normalized_phone` se usa solo si
    `include_named_emails or not is_personal_contact("phone", b.normalized_phone)`.
  - Actualizar el docstring del módulo (:4-12): `include_named_emails` incluye correos de persona, celulares y WhatsApp.
- `backend/app/models.py:125`: actualizar el comentario de `is_personal_data`.

**Test nuevo, completo — `tests/test_personal_data_rule.py`:**
```python
"""Ley 21.719, regla de la duda: celulares, WhatsApp y correos gratuitos son dato personal."""

from __future__ import annotations

from datetime import UTC, datetime, timedelta
from pathlib import Path
from types import SimpleNamespace

import app
import pytest
from app.core.config import Settings
from app.models import Business, Contact, Source
from app.services import refresh as svc
from app.services import retention
from app.services.personal_data import is_personal_contact
from app.services.pipeline.stages import dedup
from sqlalchemy import select
from test_export import biz, contact, rows
from test_refresh import FakeCrawler, eager, make_business  # noqa: F401

MOBILE = "+56987654321"
LANDLINE = "+56223456789"


@pytest.mark.parametrize(
    ("kind", "value", "classification", "phone_type", "expected"),
    [
        ("email", "ana.perez@a.cl", "named_public", None, True),
        ("email", "contacto@a.cl", "generic_business", None, False),
        ("email", "cafeelsol@gmail.com", "other", None, True),
        ("email", "VENTAS@GMAIL.COM ", "sales", None, True),
        ("email", "ventas@a.cl", "sales", None, False),
        ("phone", MOBILE, None, "mobile", True),
        ("phone", LANDLINE, None, "landline", False),
        ("phone", "+14155550100", None, "unknown", True),
        ("phone", MOBILE, None, None, True),
        ("phone", LANDLINE, None, None, False),
        ("phone", "+14155550100", None, None, True),
        ("phone", None, None, None, True),
        ("whatsapp", MOBILE, None, "mobile", True),
        ("whatsapp", LANDLINE, None, "landline", True),
        ("instagram", "cafe.el.sol", None, None, False),
        ("facebook", "cafeelsol", None, None, False),
    ],
)
def test_rule(kind, value, classification, phone_type, expected):
    assert is_personal_contact(kind, value, classification, phone_type) is expected


def test_every_writer_uses_the_single_rule():
    root = Path(app.__file__).parent
    for rel in (
        "services/refresh.py",
        "services/instagram_enrichment.py",
        "services/pipeline/stages/enrichment.py",
        "services/pipeline/stages/dedup.py",
    ):
        source = (root / rel).read_text(encoding="utf-8")
        assert "is_personal_contact(" in source, rel
        assert 'is_personal_data": c.classification ==' not in source, rel
        assert "is_personal_data=c.classification ==" not in source, rel


def test_refresh_marks_mobile_whatsapp_and_free_mail_as_personal(db, monkeypatch):
    b = make_business(db)
    html = (
        '<a href="tel:+56987654321">celular</a>'
        '<a href="tel:+56223456789">fijo</a>'
        '<a href="https://wa.me/56955551234">WhatsApp</a>'
        '<a href="mailto:cafeelsol@gmail.com">correo</a>'
        '<a href="mailto:contacto@a.cl">contacto</a>'
    )
    monkeypatch.setattr(svc, "default_crawler", lambda: FakeCrawler(html))
    svc.enqueue_refresh(db, [b.id])
    db.expire_all()
    flags = {(c.type, c.value): c.is_personal_data for c in db.scalars(select(Contact)).all()}
    assert flags[("phone", MOBILE)] is True
    assert flags[("phone", LANDLINE)] is False
    assert flags[("whatsapp", "+56955551234")] is True
    assert flags[("email", "cafeelsol@gmail.com")] is True
    assert flags[("email", "contacto@a.cl")] is False


def test_provider_phones_from_places_get_the_mark_even_if_already_saved(db):
    b = Business(name="Neg", country="Chile")
    db.add(b)
    db.flush()
    url = "https://maps.google.com/?cid=1"
    b.contacts.append(
        Contact(
            type="phone",
            value=MOBILE,
            source_url=url,
            provider="google_places",
            is_personal_data=False,
        )
    )
    db.flush()

    def src(phone):
        return SimpleNamespace(
            phone=phone,
            provider="google_places",
            google_maps_url=url,
            source_url=None,
            confidence=1.0,
        )

    ctx = SimpleNamespace(db=db, normalize_phone=lambda p: p, count_contact=lambda kind: None)
    dedup._attribute_phones(ctx, b, [src(MOBILE), src(LANDLINE)])
    db.flush()
    flags = {c.value: c.is_personal_data for c in b.contacts if c.type == "phone"}
    assert flags == {MOBILE: True, LANDLINE: False}


def test_export_hides_personal_phones_and_whatsapp_by_default(client, db):
    a = biz(db, "A")
    contact(db, a, "phone", MOBILE, personal=True)
    contact(db, a, "whatsapp", MOBILE, personal=True)
    b = biz(db, "B")
    contact(db, b, "phone", LANDLINE)
    biz(db, "C", phone="+56 9 8765 4321", normalized_phone=MOBILE)
    biz(db, "D", phone="+56 2 2345 6789", normalized_phone=LANDLINE)
    db.commit()
    url = "/api/businesses/export.csv?phone_format=national&columns=name,phone,whatsapp,phone_source_url"
    got = {r["name"]: r for r in rows(client.get(url))}
    assert (got["A"]["phone"], got["A"]["whatsapp"], got["A"]["phone_source_url"]) == ("", "", "")
    assert got["B"]["phone"] == "56223456789"
    assert got["C"]["phone"] == ""
    assert got["D"]["phone"] == "56223456789"
    full = {r["name"]: r for r in rows(client.get(url + "&include_named_emails=true"))}
    assert full["A"]["phone"] == "56987654321"
    assert full["A"]["whatsapp"].endswith("56987654321")
    assert full["C"]["phone"] == "56987654321"


def test_retention_purges_old_personal_phones_and_keeps_landlines(db, tmp_path):
    now = datetime(2026, 12, 1, 12, 0, tzinfo=UTC)
    old = now - timedelta(days=200)
    b = Business(name="Neg", country="Chile")
    db.add(b)
    db.flush()
    for n, (kind, value, personal) in enumerate(
        (("phone", MOBILE, True), ("whatsapp", MOBILE, True), ("phone", LANDLINE, False))
    ):
        url = f"https://neg.cl/contacto-{n}"  # uq_sources_evidence: una URL por evidencia
        db.add(
            Contact(
                business_id=b.id,
                type=kind,
                value=value,
                is_personal_data=personal,
                source_url=url,
                provider="website",
                discovered_at=old,
                last_verified_at=old,
            )
        )
        db.add(
            Source(
                business_id=b.id,
                provider="website",
                source_url=url,
                field_name=kind,
                value=value,
            )
        )
    db.commit()
    settings = Settings(_env_file=None, export_dir=str(tmp_path / "exports"))
    counts = retention.run(db, now, settings=settings)
    assert counts["named_emails"] == 2
    left = {(c.type, c.value) for c in db.scalars(select(Contact)).all()}
    assert left == {("phone", LANDLINE)}
    assert {(s.field_name, s.value) for s in db.scalars(select(Source)).all()} == {("phone", LANDLINE)}
```
Notas para el constructor:
- Los tres números de `test_refresh_marks_…` deben ser válidos para `phonenumbers`. Si alguno no lo es con la
  versión instalada, cambia **el número** (y la constante) por otro del mismo tipo, nunca la aserción, y dilo en
  el informe.
- El último test seguramente ya pasa con el código actual (la retención es genérica): es un candado de regresión.

**Tests existentes que cambian (solo estos, solo así):**
- `tests/test_export.py:52` y `:58`: el teléfono del negocio pasa de `+56912345678` a `+56223456789`
  (y la aserción a `"'+56223456789"`). El test prueba la neutralización de fórmulas, no el tipo de teléfono.
- `tests/test_export.py:67` y `:70`: lo mismo (`+56223456789` → `"56223456789"`). Prueba `phone_format=national`.
- Cualquier otro test que hoy espere un celular, un WhatsApp o un correo gratuito en una exportación o audiencia
  **sin** `include_named_emails`: se le agrega `include_named_emails=true` si lo que prueba es otra cosa, o se
  cambia el dato a fijo / dominio propio. Cada uno se nombra en el mensaje del commit, con su motivo. Si son más
  de cinco, `bloqueo.md`: el efecto es mayor que el previsto y lo decide el arquitecto.

**Verificación:**
```bash
bash $S/verificar.sh lead-finder-omision-segura-r3 3 --rojo '~/bin/carga-segura lf-omision-t3 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_personal_data_rule.py tests/test_personal_data_flag.py tests/test_export.py tests/test_export_log.py tests/test_refresh.py tests/test_refresh_instagram.py tests/test_instagram_enrichment.py tests/test_instagram_api_export.py tests/test_outreach_audience.py tests/test_pipeline.py tests/test_retention.py tests/test_cli.py tests/test_businesses_viewer_mask.py tests/test_businesses.py tests/integration/test_pipeline_flows.py tests/integration/test_search_job.py'
bash $S/verificar.sh lead-finder-omision-segura-r3 3 '~/bin/carga-segura lf-omision-t3 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_personal_data_rule.py tests/test_personal_data_flag.py tests/test_export.py tests/test_export_log.py tests/test_refresh.py tests/test_refresh_instagram.py tests/test_instagram_enrichment.py tests/test_instagram_api_export.py tests/test_outreach_audience.py tests/test_pipeline.py tests/test_retention.py tests/test_cli.py tests/test_businesses_viewer_mask.py tests/test_businesses.py tests/integration/test_pipeline_flows.py tests/integration/test_search_job.py'
```
Rojo esperado: falla `tests/test_personal_data_rule.py` (no existe `app.services.personal_data`). Verde: código 0.
Las suites de `tests/integration/` corren sin red (modo demo, SQLite); si alguna exige Postgres se salta sola sin
`TEST_DATABASE_URL`, como en CI.

**Aceptación:** un contacto nuevo de tipo celular, WhatsApp o correo gratuito nace con la marca, venga del sitio,
de Instagram, del refresco o de un proveedor (Places/OSM); sin `include_named_emails` no sale en ninguna
exportación; la retención lo borra con el plazo de los correos de persona.

**Commit:** `feat(datos personales): celulares, WhatsApp y correos gratuitos se tratan como dato personal`

## Tarea 4: backfill de la marca para lo ya guardado

**Archivos:**
- `migrations/versions/20261201_0015_personal_data_backfill.py`: `revision = "20261201_0015"`,
  `down_revision = "20261201_0014"`. **No importa nada de `app`.**
  - Constante de módulo `FREE_EMAIL_DOMAINS_FROZEN`: tupla, **copia congelada** de `FREE_EMAIL_DOMAINS`
    (`website_resolver.py:93-96`) escrita dentro de la migración.
  - Condición, con SQLAlchemy Core sobre
    `sa.table("contacts", sa.column("type"), sa.column("value"), sa.column("classification"), sa.column("phone_type"), sa.column("is_personal_data"))`:
    ```text
    is_personal_data = false AND (
          type = 'whatsapp'
       OR (type = 'phone' AND phone_type IN ('mobile', 'unknown'))
       OR (type = 'phone' AND phone_type IS NULL
           AND NOT (value LIKE '+56%' AND value NOT LIKE '+569%'))
       OR (type = 'email' AND classification = 'named_public')
       OR (type = 'email' AND ( lower(value) LIKE '%@gmail.com' OR … un LIKE por dominio de la tupla … ))
    )
    ```
    Usa `sa.true()` / `sa.false()` y `sa.func.lower`, no literales de un dialecto.
  - Primero un `SELECT type, count(*) … WHERE <condición> GROUP BY type`; luego **un solo** `UPDATE … SET
    is_personal_data = true WHERE <condición>`.
  - Después, reinicio del período de informe: con
    `rs = sa.table("retention_state", sa.column("key"))` y un alias `rs2`,
    `DELETE FROM rs WHERE key = 'armed_at' AND NOT EXISTS (SELECT 1 FROM rs2 WHERE rs2.key = 'confirmed_at')`.
    Un período ya confirmado por un admin se respeta.
  - Log con `logging.getLogger("alembic.personal_data_backfill")` (hereda el nivel INFO del logger `alembic` de
    `alembic.ini`), **solo conteos**:
    `log.info("personal_data_backfill marked=%d by_type=%s", total, dict(sorted(by_type.items())))` y
    `log.info("personal_data_backfill retention_rearmed=%s", <bool: se borró armed_at>)`. Nunca un valor.
  - `downgrade`: no hace nada (`pass`), con un comentario: la marca no se quita porque no se puede saber cuál era
    anterior, y quitarla volvería exportable un dato personal; el armado borrado tampoco se restaura (lo seguro es
    un período de informe nuevo).
- `tests/test_models.py:71`: `assert heads == ["20261201_0015"]`.

**Test nuevo, completo — `tests/test_personal_data_backfill_migration.py`:**
```python
"""Migración 0015: los teléfonos y correos gratuitos ya guardados reciben la marca de dato personal."""

from __future__ import annotations

import importlib.util
from pathlib import Path

from app.models import Business, Contact, RetentionState
from sqlalchemy import create_engine, select
from sqlalchemy.orm import Session
from test_models import _alembic

PREVIOUS = "20261201_0014"
MIGRATION = Path("migrations/versions/20261201_0015_personal_data_backfill.py")
ROWS = [
    # (tipo, valor, clasificación, phone_type, marca previa, marca esperada)
    ("phone", "+56987654321", None, "mobile", False, True),
    ("phone", "+56223456789", None, "landline", False, False),
    ("phone", "+56955551234", None, None, False, True),
    ("phone", "+56322345678", None, None, False, False),
    ("phone", "+14155550100", None, None, False, True),
    ("phone", "+14155550101", None, "unknown", False, True),
    ("whatsapp", "+56987654321", None, "mobile", False, True),
    ("whatsapp", "+56223456789", None, None, False, True),
    ("email", "Cafe.Sol@GMAIL.com", "other", None, False, True),
    ("email", "ventas@hotmail.cl", "sales", None, False, True),
    ("email", "contacto@negocio.cl", "generic_business", None, False, False),
    ("email", "ana.perez@negocio.cl", "named_public", None, False, True),
    ("email", "juan.soto@negocio.cl", "named_public", None, True, True),
    ("instagram", "cafe.el.sol", None, None, False, False),
]


def _seed(db_file):
    engine = create_engine(f"sqlite:///{db_file}")
    with Session(engine) as s:
        b = Business(name="Neg", country="Chile")
        s.add(b)
        s.flush()
        for kind, value, classification, phone_type, before, _ in ROWS:
            s.add(
                Contact(
                    business_id=b.id,
                    type=kind,
                    value=value,
                    classification=classification,
                    phone_type=phone_type,
                    is_personal_data=before,
                    source_url="https://negocio.cl/contacto",
                )
            )
        s.commit()
    engine.dispose()


def _seed_state(db_file, **values):
    engine = create_engine(f"sqlite:///{db_file}")
    with Session(engine) as s:
        for key, value in values.items():
            s.add(RetentionState(key=key, value=value))
        s.commit()
    engine.dispose()


def _state(db_file):
    engine = create_engine(f"sqlite:///{db_file}")
    with Session(engine) as s:
        found = {r.key: r.value for r in s.scalars(select(RetentionState)).all()}
    engine.dispose()
    return found


def _flags(db_file):
    engine = create_engine(f"sqlite:///{db_file}")
    with Session(engine) as s:
        found = {(c.type, c.value): c.is_personal_data for c in s.scalars(select(Contact)).all()}
    engine.dispose()
    return found


def _expected():
    return {(kind, value): after for kind, value, _, _, _, after in ROWS}


def test_backfill_marks_what_the_rule_says_and_nothing_else(tmp_path):
    db_file = tmp_path / "m.db"
    assert _alembic(db_file, "upgrade", PREVIOUS).returncode == 0
    _seed(db_file)
    up = _alembic(db_file, "upgrade", "head")
    assert up.returncode == 0, up.stderr
    assert _flags(db_file) == _expected()


def test_backfill_is_idempotent_and_downgrade_keeps_the_marks(tmp_path):
    db_file = tmp_path / "m.db"
    assert _alembic(db_file, "upgrade", PREVIOUS).returncode == 0
    _seed(db_file)
    assert _alembic(db_file, "upgrade", "head").returncode == 0
    down = _alembic(db_file, "downgrade", PREVIOUS)
    assert down.returncode == 0, down.stderr
    assert _flags(db_file) == _expected()
    again = _alembic(db_file, "upgrade", "head")
    assert again.returncode == 0, again.stderr
    assert _flags(db_file) == _expected()


def test_backfill_agrees_with_the_runtime_rule():
    from app.services.personal_data import is_personal_contact

    for kind, value, classification, phone_type, before, after in ROWS:
        assert (before or is_personal_contact(kind, value, classification, phone_type)) is after, (
            kind,
            value,
        )


def test_backfill_logs_only_counts_by_type_never_values(tmp_path):
    db_file = tmp_path / "m.db"
    assert _alembic(db_file, "upgrade", PREVIOUS).returncode == 0
    _seed(db_file)
    up = _alembic(db_file, "upgrade", "head")
    assert up.returncode == 0, up.stderr
    expected = "personal_data_backfill marked=9 by_type={'email': 3, 'phone': 4, 'whatsapp': 2}"
    assert expected in up.stderr, up.stderr
    for _, value, *_ in ROWS:
        assert value not in up.stderr and value.lower() not in up.stderr.lower(), value


def test_backfill_restarts_an_unconfirmed_report_period(tmp_path):
    db_file = tmp_path / "m.db"
    assert _alembic(db_file, "upgrade", PREVIOUS).returncode == 0
    _seed_state(db_file, armed_at="2026-11-01T00:00:00+00:00")
    up = _alembic(db_file, "upgrade", "head")
    assert up.returncode == 0, up.stderr
    assert "armed_at" not in _state(db_file)
    assert "personal_data_backfill retention_rearmed=True" in up.stderr


def test_backfill_keeps_a_report_period_an_admin_confirmed(tmp_path):
    db_file = tmp_path / "m.db"
    assert _alembic(db_file, "upgrade", PREVIOUS).returncode == 0
    _seed_state(
        db_file,
        armed_at="2026-11-01T00:00:00+00:00",
        confirmed_at="2026-11-02T00:00:00+00:00",
    )
    assert _alembic(db_file, "upgrade", "head").returncode == 0
    assert _state(db_file) == {
        "armed_at": "2026-11-01T00:00:00+00:00",
        "confirmed_at": "2026-11-02T00:00:00+00:00",
    }


def test_frozen_domains_match_the_runtime_list_when_written():
    from app.services.website_resolver import FREE_EMAIL_DOMAINS

    spec = importlib.util.spec_from_file_location("m0015", MIGRATION)
    module = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(module)
    assert set(module.FREE_EMAIL_DOMAINS_FROZEN) == set(FREE_EMAIL_DOMAINS)


def test_migration_does_not_import_the_app():
    source = MIGRATION.read_text(encoding="utf-8")
    assert "from app" not in source and "import app" not in source
```
Nota: `test_frozen_domains_match_the_runtime_list_when_written` fija la copia **al escribirla**. Si más adelante
la lista de la app crece, ese cambio actualiza el test a propósito (la migración no cambia).

**Tests existentes que cambian:** solo `tests/test_models.py:71` (cabeza de Alembic).

**Verificación:**
```bash
bash $S/verificar.sh lead-finder-omision-segura-r3 4 --rojo '~/bin/carga-segura lf-omision-t4 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_personal_data_backfill_migration.py tests/test_models.py tests/test_migrate_preview.py tests/test_suppression_hmac_migration.py'
bash $S/verificar.sh lead-finder-omision-segura-r3 4 '~/bin/carga-segura lf-omision-t4 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_personal_data_backfill_migration.py tests/test_models.py tests/test_migrate_preview.py tests/test_suppression_hmac_migration.py'
```
Rojo esperado: falla `tests/test_personal_data_backfill_migration.py` (no existe la revisión 0015). Verde: código 0.

**Aceptación:** tras `alembic upgrade head`, las filas anteriores cumplen la misma regla que las nuevas; correr la
migración dos veces no cambia nada; ninguna marca existente se pierde; un período de informe no confirmado vuelve a
empezar; el log solo trae conteos.

**Riesgo operativo (lo documenta la Tarea 5):** el `UPDATE` es uno solo sobre `contacts`, con barrido completo
(los `LIKE '%@…'` no usan índice) y bloqueo de las filas marcadas hasta el commit. En Contabo corre dos veces:
en `migrate-preview` (`desplegar.yml:125`, una transacción con ROLLBACK) y en «Migrar». Con tablas grandes, en
ventana de mantenimiento. La variante Postgres no se prueba en CI (no hay `TEST_DATABASE_URL`).

**Efecto esperado en producción, que la Tarea 5 documenta:** los celulares, WhatsApp y correos gratuitos ya
guardados dejan de salir en exportaciones por omisión desde la migración, y entran a la categoría `named_emails`
de la retención; el período de informe (reiniciado por esta migración si no estaba confirmado) muestra cuántos,
con desglose por tipo, antes de borrar ninguno.

**Commit:** `feat(datos personales): migración que marca los teléfonos y correos gratuitos ya guardados`

## Tarea 5: documentación, runbook y plantillas

Sin test de producto nuevo: es texto. Se verifica con los candados que ya existen y con un grep acotado.

**Archivos y contenido mínimo:**
- `docs/configuration.md`: `RETENTION_ENABLED` (nuevo valor por omisión) y `RETENTION_GRACE_DAYS`.
- `docs/deployment.md`, `docs/deployment-coolify.md`, `docs/deployment-contabo.md`: sección corta
  «Al actualizar a esta versión», con estos puntos, en este orden:
  1. **Respaldo** antes de migrar.
  2. **Si la instancia tiene `RETENTION_ENABLED=true`, apagarla (`RETENTION_ENABLED=false`) y redesplegar con el
     código actual ANTES de correr «Migrar»** (Contabo) o `alembic upgrade head` (Coolify). Motivo: la migración
     0015 marca teléfonos y correos ya guardados y el código viejo los purgaría en su próxima corrida diaria sin
     período de informe. Volver a encenderla tras desplegar el código nuevo.
  3. Las migraciones **no corren solas**: Contabo con el workflow «Migrar» (`desplegar.yml` se detiene si hay
     pendientes); Coolify a mano. Sin la 0014 la retención no borra (queda en informe) y `GET /api/retention`
     muestra `state_missing: true`.
  4. Revisar el env-file / las variables de Coolify: si tienen `RETENTION_ENABLED=false` escrito (copiado de la
     plantilla vieja), el nuevo valor por omisión **no aplica**; borrar la línea o ponerla en `true` a propósito.
  5. La retención queda encendida. **No borra nada los primeros 30 días** desde la primera corrida tras desplegar
     (o desde la migración 0015, que reinicia un armado no confirmado): cada día deja en `audit_log`
     (`retention.preview`, con desglose por tipo) y en el log (`retention_report`) cuánto borraría y desde qué
     fecha. Para revisar: `GET /api/retention` o `leadfinder purge`. Para adelantar: `leadfinder retention-confirm`.
     Para más tiempo: subir `RETENTION_GRACE_DAYS`. Para no borrar nunca solo: `RETENTION_ENABLED=false`
     (apagarla reinicia el período).
  6. La migración `0015` marca como dato personal los celulares, WhatsApp y correos gratuitos ya guardados: dejan
     de salir en exportaciones sin `include_named_emails` y entran a la retención de 180 días. Con tablas grandes,
     en ventana de mantenimiento (un `UPDATE` sobre `contacts`, dos veces en Contabo por `migrate-preview`).
- `docs/responsible-use.md`: actualizar «Qué no recolecta ni hace» (:25-28), «Datos personales» (:58-73),
  «Limitaciones» (:205) y la lista de verificación (:154-172) con la retención encendida y la regla ampliada.
  No agregar ninguna afirmación legal nueva.
- `docs/api.md` (`schedule`, `state_missing`, `POST /api/retention/confirm` con 409 `retention_disabled` y 503
  `retention_state_missing`), `docs/cli.md` (`retention-confirm`), `docs/security.md` y `docs/architecture.md`
  (migraciones `0014` y `0015`; la fila «Purga de retención apagada por defecto», :372), `README.md` (:22 y :328)
  y `CHANGELOG.md`. Donde hoy se hable de campañas o listmonk, no se toca: **el retiro del envío va en el carril
  `lead-finder-sin-envio`**.
- `.env.example`: debe quedar igual a lo generado.

**Verificación:**
```bash
bash $S/verificar.sh lead-finder-omision-segura-r3 5 '~/bin/carga-segura lf-omision-t5 -- .venv/bin/python scripts/gen_env_example.py --check .env.example'
bash $S/verificar.sh lead-finder-omision-segura-r3 5 'bash -c "! grep -rniE \"RETENTION_ENABLED=false\\)|retención (viene )?apagada|purga (automática |de retención |de datos viejos,? )?(está )?\\**apagada|viene \\**apagada por defecto\" docs README.md"'
bash $S/verificar.sh lead-finder-omision-segura-r3 5 'bash -c "grep -q \"antes de correr\" docs/deployment-contabo.md && grep -q \"RETENTION_GRACE_DAYS\" docs/configuration.md"'
```
Salida esperada: código 0 en los tres. El segundo solo busca frases que describen **la retención** como apagada
por omisión (no choca con «webhook … apagado por defecto» de `docs/outreach.md:358`).

**Aceptación:** ningún documento describe la retención como apagada por omisión; los tres runbooks traen los seis
puntos en orden.

**Commit:** `docs: retención encendida, regla ampliada y qué hacer al actualizar una instancia existente`

## Tarea 6: cierre

Todo desde la raíz del worktree, uno por uno:

```bash
bash $S/verificar.sh lead-finder-omision-segura-r3 6 '~/bin/carga-segura lf-omision-suite -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore -m "not e2e and not perf and not docker"'
bash $S/verificar.sh lead-finder-omision-segura-r3 6 '~/bin/carga-segura lf-omision-ruff -- .venv/bin/python -m ruff check backend tests scripts'
bash $S/verificar.sh lead-finder-omision-segura-r3 6 '~/bin/carga-segura lf-omision-fmt -- .venv/bin/python -m ruff format --check backend tests scripts'
bash $S/verificar.sh lead-finder-omision-segura-r3 6 '~/bin/carga-segura lf-omision-env -- .venv/bin/python scripts/gen_env_example.py --check .env.example'
bash $S/verificar.sh lead-finder-omision-segura-r3 6 '~/bin/carga-segura lf-omision-fuzz -- red-team-fuzzer .'
bash $S/verificar.sh lead-finder-omision-segura-r3 6 '~/bin/carga-segura lf-omision-upd -- universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh lead-finder-omision-segura-r3 6 'bash -c "! grep -nE \"CARGA_(MAX|MIN)_[A-Z_]*=[0-9]\" .superpowers/minimax/lead-finder-omision-segura-r3/verificacion.txt"'
bash $S/verificar.sh lead-finder-omision-segura-r3 6 'bash -c "! git log origin/bugfix/coolify-supabase-integracion..HEAD --format=%B%an%ae | grep -iE \"co-authored-by|generated with|signed-off-by|claude|anthropic|minimax|codex|copilot|gemini\""'
bash $S/verificar.sh lead-finder-omision-segura-r3 6 'bash -c "test -z \"$(git status --short)\""'
```

- Todos deben salir 0. `red-team-fuzzer` o `universal-pattern-detector` con salida 1 es un hallazgo alto: se
  corrige y se vuelve a correr; no se silencia.
- Si `verificacion.txt` no está en esa ruta (la skill guarda el estado por ruta de repo), ubícalo con la propia
  skill y ajusta **solo la ruta** del comando de `CARGA_MAX`; anótalo en el informe.
- `git log --oneline origin/bugfix/coolify-supabase-integracion..HEAD` debe mostrar un commit por tarea 1 a 5
  (además de los commits previos del plan).
- No se hace push ni PR.

**Aceptación global:**
1. `Settings(_env_file=None)` da `retention_enabled=True`, `retention_grace_days=30`.
2. La primera corrida programada de retención en una base con datos vencidos no borra nada; sin la tabla de estado
   tampoco; apagar la retención reinicia el período.
3. Un celular, un WhatsApp o un correo gratuito, nuevo (de cualquiera de los cuatro escritores) o ya guardado, tiene
   `is_personal_data=True` y no sale en una exportación por omisión.
4. Ningún test existente fue borrado, saltado ni renombrado; los editados son los enumerados.

## Fuera de alcance

- **Envío de campañas:** interruptor, compuerta, campañas programadas o en curso, listmonk, audiencias y su
  configuración. **El retiro del envío va en el carril `lead-finder-sin-envio`**, que se construye después de este.
- Frontend (`frontend/`): la API de retención cambia de forma aditiva (`schedule`, `state_missing`,
  `POST /api/retention/confirm`). Mostrar el período de informe en la SPA es otro carril.
- Caddy, compose de producción y de desarrollo, workflows de CI y de despliegue. Solo se tocan las líneas
  indicadas de `deploy/coolify/`.
- Partir la migración 0015 en otra entrega (decisión de César: va en esta, con el paso del runbook).
- Renombrar `include_named_emails`, `RETENTION_NAMED_EMAILS_DAYS` o la categoría `named_emails`.
- Retención de negocios, correos de rol, perfiles sociales y biografías; plazos distintos de los actuales (spec, L2).
- Marca de negocio «posible persona natural», correos cuyo dominio no coincide con el del sitio, y cualquier
  tratamiento de `Business.phone` más allá de ocultarlo en la exportación.
- Enmascarar teléfonos personales al rol `viewer` (`services/presentation.py` solo reduce correos).
- Cifrado de contactos, lista de exclusión por teléfono o dominio, base de licitud por dato, lista cerrada de
  fuentes, crawler, Instagram, y todo lo demás de la spec.
- Reescribir la historia del repo, rotar secretos, push, PR, merge y despliegue.
- La skill del arquitecto y cualquier archivo fuera de este worktree.

**Decisiones para César (antes del merge):**
- Tratar como dato personal los correos de dominio gratuito (Gmail, Hotmail…) saca de las exportaciones por
  omisión a muchas pymes que usan Gmail como correo comercial, y los borra a los 180 días sin verse. **Debe
  validarlo César antes del merge**; el desglose por tipo del período de informe y el log de la migración dan el
  número real por instancia.

PLAN_LISTO
