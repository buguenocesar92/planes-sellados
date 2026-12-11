## Datos de cliente: no

> **R4b tras el bloqueo de la Tarea 7 (4 de diciembre de 2026).** El primer caso de 7b marcaba
> `layoutOverflow.test.ts`, que nombra las tres vistas borradas para afirmar (7a) que no existen. El plan se
> contradecía; el error era del arquitecto (`bloqueo-1.md`). Único cambio: 7b permite en ese archivo SOLO la lista
> literal `['CampaignDetail.tsx', 'CampaignEdit.tsx', 'Campaigns.tsx']`. Ensayado sobre HEAD con los tests del
> constructor: 7f `46 passed` exit=0, 7b sigue fallando ante un `'/campaigns'` nuevo en otro archivo, 7r exit=0.
> El constructor **conserva** sus cambios sin commitear de la Tarea 7, aplica este 7b, repite los verdes 7f y 7r
> de la Tarea 7 y sigue con sus commits y la Tarea 8. Las Tareas 1 a 6 ya tienen su evidencia: no se repiten.
> El ajuste de `ruff format` que hizo el constructor en los dos `.py` de la Tarea 7 está permitido (no tocó aserciones).

> **R4 tras la crítica de otra casa (4 de diciembre de 2026). Manda sobre las notas R2, R3 y R4 de abajo.**
> - **El código de las Tareas 2 a 6 ya está en la historia** (`d66018a`, `a231d78`, `ef02262`, `ed4f5ba`,
>   `fbfa99f` y los arreglos hasta `e5710a5`). El constructor **no lo rehace ni lo commitea de nuevo**: en cada una
>   corre su rojo y sus verdes tal cual y no hace commit. Si un verde falla, `bloqueo.md` con el comando y PARA.
> - **Rojos:** cada rojo de las Tareas 2 a 5 (y 7b–7d) corre en un **worktree desechable** creado sobre el commit
>   anterior a la tarea (T2 `39c83a9`, T3 `d66018a`, T4 `a231d78`, T5 `ef02262`, docs `ed4f5ba`), con los tests
>   copiados del árbol actual; el `trap` lo borra al salir, también si el comando se corta. El árbol del carril no
>   se toca y `git status --short` sigue vacío. Rojos ensayados por el arquitecto el 4-dic-2026: T2 7 failed
>   (5 de `test_dnc_sweep_task.py`, `test_lift_without_outreach_configured_is_local_only` y
>   `test_clearing_dnc_reports_suppressions_that_remain`), T3 12 failed (todo `test_no_sending.py`), T4 3 failed
>   (todo `noCampaigns.test.ts`), T5 8 failed. En todos, `exit=1`.
> - **La Tarea 7 es nueva** (solo tests: vistas por conjunto exacto, frontend sin campañas en ninguna forma, 410
>   por el enrutado simulado de Caddy y documentación con lista permitida). El cierre pasa a ser la Tarea 8.
> - Todo `pytest` lleva `-m "not e2e and not perf and not docker"`. El verde de la Tarea 5 repite primero el
>   comando literal del rojo.
> - Commits con `git -c core.fsmonitor=false commit --only`; prohibidos `-c core.hooksPath=/dev/null`,
>   `--no-verify`, `gh`, `docker`, push y red. Construye **sonnet**.

> **R4 (3 de diciembre de 2026).** El r3 lo construía MiniMax. Por decisión de César (vía dev-8e, 3-dic) la zona
> sensible ya no la construye MiniMax: el arquitecto lo detuvo al empezar la Tarea 3, en medio de su rojo, y el
> `verificacion.txt` del r3 quedó con un bloque `VERIFICAR inicio tarea=3` sin su `fin`. El árbol se devolvió a
> HEAD (`c974d81`, sin cambios). **El r4 no cambia el alcance ni el código del r3**: se rehace la evidencia
> completa desde la Tarea 1, en un `verificacion.txt` nuevo, y lo construye sonnet. Reglas añadidas (3-dic):
> - Todo commit es `git -c core.fsmonitor=false commit --only -m "…" -- <rutas>`. Prohibido `-c core.hooksPath=/dev/null`
>   y `--no-verify`.
> - Prohibido usar `gh`, `docker`, `podman` o `nerdctl`, push y cualquier red salvo la que ya hagan los tests.
> - Para cada rojo con código de producción revertido temporalmente: revertirlo, correr el comando y restaurarlo en
>   el MISMO comando de shell (p. ej. `git stash`-libre: `git show HEAD~N:ruta > ruta; …; git checkout HEAD -- ruta`),
>   de modo que un corte a mitad no deje el árbol cambiado. Al terminar cada rojo, `git status --short` debe estar
>   vacío (salvo `.superpowers/`).

> **R3 (3 de diciembre de 2026, decisión del coordinador dev-8e).** El r2 quedó escalado tras 4 rondas: el revisor pedía `views.length > 20` y hay 19 vistas (22 de la base 39c83a9 menos las 3 de campañas). Ni `> 20` ni `> 18`: un umbral es arbitrario. **Cambio único de código del r3 (pertenece a la Tarea 4):** en `frontend/src/layoutOverflow.test.ts`, el test `it('encuentra las vistas', …)` (hoy línea 56-57, con el comentario de e5710a5) se reemplaza por dos aserciones sobre el CONJUNTO EXACTO, comparando nombres de archivo relativos a `views/` (usa `relative(join(root, 'views'), f)` de `node:path` sobre lo que devuelve `tsxFiles(join(root, 'views'))`, ordenados):
> 1. `it('las vistas son exactamente las esperadas', …)`: igualdad (`toEqual`) con este arreglo literal ordenado: `['Account.tsx','Audit.tsx','Coverage.tsx','DataQuality.tsx','ExportLog.tsx','Forbidden.tsx','Import.tsx','Integrations.tsx','LeadDetail.tsx','Leads.tsx','ListDetail.tsx','Lists.tsx','Login.tsx','Retention.tsx','Search.tsx','SearchDetail.tsx','Searches.tsx','Suppressions.tsx','Users.tsx']` (ordénalo con el mismo criterio que uses para el resultado: `[...].sort()` en ambos lados).
> 2. `it('las vistas de campañas no existen', …)`: ninguno de `CampaignDetail.tsx`, `CampaignEdit.tsx`, `Campaigns.tsx` está en el conjunto.
> Se quita el comentario de e5710a5 y el `toBeGreaterThan`. Nada más cambia en ese archivo. TDD: primero el test nuevo en rojo (`--rojo`) creando temporalmente un archivo `frontend/src/views/Tmp.tsx` vacío mientras corre el comando y borrándolo enseguida (el árbol queda igual a HEAD); luego el verde. Commit del test con `git commit --only -m "test(sin-envio): el test de vistas fija el conjunto exacto y la ausencia de campañas" -- frontend/src/layoutOverflow.test.ts`.
> El resto del código ya está commiteado (hasta e5710a5) y la evidencia se rehace completa desde cero, en serie y en primer plano: todo pytest con `-m "not e2e and not perf and not docker"`; nada de docker en ninguna forma. Para cada rojo, el código de producción de la tarea vuelve a su estado anterior solo mientras corre el comando y se restaura enseguida. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA. La base del sello se ajusta a `39c83a9` justo después de sellar. Se sella con `ARQ_CRITICA_PLAN=0`: mismo plan técnico más esta corrección de un test.

> **R2 (2 de diciembre de 2026).** La ronda 2 del r1 corrió `pytest tests/test_caddy.py` sin `-m "not docker"` y levantó contenedores de Caddy: eso viola la regla de aislamiento de abajo (prohibido usar docker en cualquier forma, también a través de un test). Toda esa evidencia se descarta. El código ya está commiteado (d66018a…0be762d) y la revisión 1 del r1 ya se atendió. **El r2 no cambia código salvo lo que pida su propia revisión**: rehace la evidencia de todas las tareas desde cero, en serie y en primer plano. Todo `pytest` lleva `-m "not e2e and not perf and not docker"` (lo mismo que el CI, `.github/workflows/ci.yml:32-36`). Los tests marcados `docker` (`DOCKER = pytest.mark.docker`, `tests/test_caddy.py:656`), incluido `test_live_proxy_errors_do_not_dump_secrets` con el 502 real, NO se corren aquí: los corre César con `make test-caddy` antes del merge. Si un comando del plan no trae ese marcador, se le agrega; ningún otro cambio de comando. Para cada rojo, el código de producción de la tarea vuelve a su estado anterior solo mientras corre el comando y se restaura enseguida; el árbol queda igual a HEAD. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA. La base del sello se ajusta a `39c83a9` (plan del r1, previo al código) justo después de sellar. Se sella con `ARQ_CRITICA_PLAN=0`: mismo plan técnico, solo cambia la evidencia.

# Plan: retirar el envío de campañas (`lead-finder-sin-envio-r4`)

- **Repo:** `hefesto-lead-finder` · **Worktree:** `/home/cesar/ai-worktrees/lead-finder-omision-segura` ·
  **Rama:** `feature/lead-finder-omision-segura` (la misma del carril `lead-finder-omision-segura`).
- **Entidad:** Hefesto. **Fecha:** 2026-12-01.
- **Orden de construcción:** este plan va **después** de `lead-finder-omision-segura`. Su base es la rama tal como
  queda tras ese plan (retención con período de informe, regla única de dato personal y migraciones
  `20261201_0014` y `20261201_0015`). Si al empezar la Tarea 1 esos commits no están en `HEAD`, es `bloqueo.md`.
- **Decisión de producto (César, 1-dic-2026):** Lead Finder **solo encuentra, califica y exporta; no envía
  campañas**. Este carril retira el envío entero: API, CLI, tareas y beat de campañas, cliente listmonk, audiencia
  y envío, configuración `OUTREACH_*` / `LISTMONK_*`, compose (listmonk y su init), Caddy, frontend y docs.
- **Se conserva, y se documenta por qué:** la lista de no contactar y la supresión por correo (siguen siendo un
  derecho del titular aunque no haya envío; la exportación sigue excluyendo a los suprimidos), su barrido periódico,
  el registro de exportaciones y la auditoría.
- **Datos ya guardados de campañas:** no se borra ninguna fila. La tabla `outreach_campaigns` queda en la base,
  sin uso, con su modelo ORM. **`outreach_state` NO queda sin uso:** además de las marcas de la sincronización con
  listmonk (que dejan de leerse) guarda la huella de la clave HMAC de supresión (`suppression_key_check:v*`), que
  `suppression.check_key` lee en cada operación (`services/suppression.py:20,33,76-95`; la escribe la migración
  `20261113_0013_suppression_hmac.py:11,35,42`). **`outreach_state` no entra en ninguna propuesta de `DROP`.**
  **No hay migración nueva** y **no hay `DROP`**: borrar `outreach_campaigns`, la base `listmonk`, su rol y su
  volumen es una decisión destructiva de César. Las migraciones antiguas no se editan.
- **Estado de este plan:** escrito leyendo el código; **ningún comando se ejecutó**. Criticado (ver abajo).

## Crítica del plan

Criticado antes de construir por un subagente Opus 5.5 de solo lectura (1-dic-2026), zona sensible; bloqueantes
1-8 y menores 9-19 aplicadas:

| # | Objeción | Dónde se aplicó |
|---|---|---|
| 1 | `outreach_state` guarda la huella de la clave HMAC: no está sin uso y no se propone su `DROP` | Encabezado, D6, decisión D, Tarea 3 (docstring), Tarea 6, decisiones para César; decisión G del plan hermano |
| 2 | Se borraban tests de no-contactar, barrido, `dnc-backfill`, `clean_meta` y `dnc_email_set` que no son de envío | Tarea 2 (`tests/test_dnc_suppression.py`, `tests/test_audit_clean_meta.py`, `tests/test_export_dnc_emails.py`, movidos completos) |
| 3 | El `respond` suelto de Caddy perdía contra el `handle` comodín de la SPA; el enmascarado de UUID debe quedarse | Decisión F, Tarea 5 (`handle @envio_retirado`, test que lo exige dentro del `handle`) |
| 4 | Quitar el blanqueo de `LISTMONK_*` en `x-app` entregaba al backend la clave de una base que se conserva | Decisión I, Tarea 5 (blanqueo y su test se quedan) |
| 5 | Workflows con `leadfinder-listmonk-init` fijo; reversión automática rota en el primer despliegue | Decisión J, regla 4, Tarea 5 (edición acotada y test), runbook (reversión manual, borrado de variables diferido) |
| 6 | La verificación de la Tarea 6 contradecía el runbook (`/api/outreach`) y dejaba fuera `PENDIENTE-NUBE` y `BRIEF` | Tarea 6 |
| 7 | La última sincronización no probaba un pull completo; bajas tardías y bajas por enlace tras apagar se perdían | Decisión G, runbook (comprobación por `outreach_state`, importación de bajas tardías), texto neutro del 410 |
| 8 | Se detiene la limpieza a 30 días de listmonk sin decirlo | Decisiones para César, runbook (paso opcional de limpieza final) |
| 9 | `__pycache__` deja `app.services.outreach` como paquete de espacio de nombres | Tarea 3 (`rm -rf` tras `git rm`) |
| 10 | `hooks.test.ts` usa `getCampaign` para probar `useAbortableRequest` | Tarea 4 (se cambia la función, no se borra el caso) |
| 11 | Líneas que no coincidían (`test_env_example_catalog.py`, `gen_env_example.py:366-368`, `APP_URL`, `Makefile:18`, sqlite en archivo) | Diagnóstico, reglas, Tarea 3 |
| 12 | Restos no retirados (`prueba.env.example`, `.dockerignore`, `frontend/Dockerfile`, `frontend/README.md`, `AGENTS.md`, `businesses.py`, `LeadDetail.tsx`, `tests/e2e/conftest.py`, `BRIEF.md`) | Tareas 3, 4, 5 y 6 |
| 13 | El commit de la Tarea 2 dejaba la suite en rojo | Tarea 2 (adelanta el borrado de `test_outreach_suppression_sync.py` y corre la suite completa) |
| 14 | D2 decía que la exportación soltaría correos sin el barrido; ya los excluye en vivo | D2 corregido |
| 15 | La demo no se verificaba | Tarea 3 (verificación de `scripts/demo.py`) |
| 16 | Se borraba `test_frontend_does_not_wait_for_listmonk`, que sigue verde | Tarea 5 (se conserva) |
| 17 | Mensajes `app.outreach.*` encolados, orden con el runbook hermano, Coolify sin `--remove-orphans` | Runbook |
| 18 | Tests de «sin envío» débiles (CLI solo «outreach», backend con 3 cadenas) | Tarea 3 (`test_no_sending.py` endurecido) |
| 19 | Reglas: `npm` sin `carga-segura`; el constructor podía cambiar el comando de verificación; regla 4 contra la objeción 5 | Reglas 2, 4 y Tarea 7 |

Hereda del carril `lead-finder-omision-segura` que el interruptor de envío y la compuerta de campañas (objeciones 3
y 4 de esa crítica) dejan de hacer falta porque el envío se retira entero.

## Reglas para el constructor (obligatorias)

**Bloques interrumpidos (2-dic-2026):** Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

**Regla de aislamiento (incidente del 1-dic-2026; manda sobre cualquier otra instrucción de este plan):**
- Prohibido usar `docker`, `podman` o `nerdctl` en cualquier forma, e inspeccionar contenedores, procesos o
  servicios ajenos (`docker inspect`, `ps e`, `/proc/<pid>/environ`, `systemctl show-environment`, etc.).
- Prohibido leer el entorno, archivos `.env`, credenciales o secretos de otros proyectos, usuarios o sesiones.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- El motor de pruebas es el que fija este plan (el sqlite en archivo temporal de `tests/conftest.py:27-30` o el
  intérprete indicado); no se cambia.
  Si algo exige otro motor, un contenedor o una credencial, se detiene la tarea y se escribe `bloqueo.md`.


1. Trabaja **solo** en este worktree. No toques `/home/cesar/Dev/personal/hefesto-lead-finder` ni cambies su rama.
2. **Prohibido** definir, exportar o pasar cualquier variable `CARGA_MAX_*`. Todo lo pesado va con
   `~/bin/carga-segura <nombre> -- <comando>`, un trabajo a la vez (también `npm ci`, `npm run …` y `npx vitest`).
3. **Prohibido** tocar la skill `minimax-con-arquitecto-claude`, sus scripts, `verificar.sh`, `proveedores.sh` o
   cualquier archivo fuera de este worktree.
4. **Tests.** Prohibido bajar, saltar (`skip`, `xfail`) o renombrar tests, salvo lo que este plan dice
   explícitamente. **Borrar un test junto con el código que prueba no cuenta como debilitarlo**, pero solo se
   borran los archivos y funciones de test que cada tarea enumera en «Tests que se borran», con su motivo. Los
   tests existentes que se editan son solo los de «Tests existentes que cambian», y solo para quitar lo que
   prueba envío; cada edición se nombra en el mensaje del commit. Los tests nuevos de este plan se copian tal cual
   (`ruff format` o `eslint --fix` pueden cambiarles el formato, nunca una aserción). También prohibido: editar
   `tests/conftest.py`, `pyproject.toml` (en especial `[tool.pytest.ini_options]`, `addopts`, `markers`),
   `Makefile`, `.github/workflows/*` (**única excepción:** las líneas de listmonk que enumera la Tarea 5,
   decisión J, y nada más de esos archivos), `frontend/vitest.config.ts`, `frontend/eslint.config.js`,
   `frontend/tsconfig.json`; agregar `-k`, `--deselect`, `--ignore` o `-m` a los comandos de verificación; usar
   `git commit --no-verify`; y formatear archivos que la tarea no nombra.
5. **Ningún dato real:** correos `@*.cl` ficticios o `@example.cl` / `@hefesto.invalid`. No leas ningún `.env`
   ni `deploy/*.env`. Solo se leen y escriben las plantillas `*.example`.
6. Commits locales, uno por tarea, mensaje en español con el porqué, con `git commit --only -- <rutas>` (para
   borrados, `git rm` de esas rutas y luego `git commit --only -- <rutas>`). **Sin** `Co-Authored-By`,
   `Generated with`, `Signed-off-by` ni mención a una IA (`AGENTS.md:20`). Sin push.
7. TDD: primero el test en rojo con `--rojo`, luego el mínimo, luego verde **con el mismo comando literal**.
8. Si algo es imposible o el plan se contradice con el código, escribe
   `.superpowers/minimax/lead-finder-sin-envio-r4/bloqueo.md` con la evidencia y detente en esa tarea.
9. Nunca `pkill -f`. Si hay que cortar un proceso propio, por su PID.
10. Las migraciones de `migrations/versions/` **no se editan ni se borran**, tampoco las de campañas
    (`20261005_0010_outreach.py`, `20261005_0011_outreach_lock_token.py`).
11. Los comandos de verificación se copian **literales**; si uno no se puede correr tal cual, `bloqueo.md`, nunca
    una variante.
12. **Nada** de este plan propone, prepara ni ejecuta un `DROP`/`DELETE` sobre `outreach_state`: guarda la huella
    de la clave HMAC de supresión.

Variables de los comandos (desde la raíz del worktree):

```bash
export PATH="$HOME/.local/bin:$HOME/bin:$PATH"
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
```

CI corre `ruff check` / `ruff format --check` sobre `backend tests scripts` y
`pytest -q -p no:cacheprovider -W ignore -m "not e2e and not perf and not docker"` (`.github/workflows/ci.yml:32-36`);
el frontend, `npm run lint`, `npm run typecheck` y `npm test` (`frontend/package.json:9-11`).

## Diagnóstico (rama tras `lead-finder-omision-segura`; líneas de `fc63458`, pueden correrse unas pocas)

**D1. Backend de envío.**
- Paquete `backend/app/services/outreach/` (4408 líneas): `listmonk.py` (cliente HTTP), `campaigns.py` (máquina de
  estados y operaciones), `audience.py`, `template.py`, `hooks.py` (encola el bloqueo en listmonk tras el commit),
  `suppression_sync.py` (tarea periódica: barrido de no-contactar + bajas/rebotes de listmonk + blocklist +
  reconciliación + limpieza remota) y `__init__.py` (`missing_config`).
- API: `backend/app/api/outreach.py` (rutas `/api/outreach/*`), incluida en `backend/app/api/__init__.py:20,39`.
- Worker: rutas `app.outreach.sync_suppressions` y `app.outreach.push_blocklist` (`backend/app/worker.py:68-69`),
  beat `outreach-sync-suppressions` cada 900 s (`:86-87`), registro (`:344-346`).
- CLI: `add_outreach_warning` y `outreach-clear-warning` (`backend/app/cli.py:736-768`), llamada en `doctor` (`:826`).
- Demo: `backend/app/demo/outreach.py`, `backend/app/demo/fake_listmonk.py`; `scripts/demo.py:8,177-179`.
- Configuración: `backend/app/core/config.py:123-139` (`listmonk_*`, `outreach_*`); redacción de
  `listmonk_api_token` en `backend/app/core/logging.py:42`; catálogo en `scripts/gen_env_example.py:48-49`
  (secciones), `:332-362` (Settings) y `:399-446` (compose/isla: `LISTMONK_DB_PASSWORD`, `LISTMONK_ADMIN_*`,
  `LISTMONK_ROOT_URL`), índices de sección `:70` y `_COMPOSE/_ISLA/_DEV = SECTIONS[11..13]` (`:366-368`),
  comentario de `APP_URL` «URL pública de listmonk» (`:445-447`); `tests/test_env_example_catalog.py:33-37`
  (`KNOWN_SECRETS`; las secciones se validan contra `gen.SECTIONS`, `:92`, no hay lista propia).

**D2. Lo que se conserva está acoplado al envío.**
- `services/suppression.py:202-212` (`_queue_push`: encola el bloqueo en listmonk en cada supresión) y
  `:215-242` (`lift`: re-habilita en listmonk antes de borrar la fila local).
- `api/suppressions.py:19,26,130,150-176`: depende de `outreach_settings` y de `ListmonkError` (503
  `listmonk_unavailable`) y audita `meta["listmonk"]`.
- `services/dnc.py:226-232`: tras marcar no-contactar encola el bloqueo del grupo en listmonk; `:198`, `:273` y
  `:314` (texto del aviso) hablan de listmonk.
- **El barrido de no-contactar** (`dnc.suppress_dnc_emails`, `dnc.py:265-292`) solo corre de forma periódica
  dentro de `suppression_sync._run_scheduled` (`suppression_sync.py:536-538`). La exportación ya excluye en vivo
  los correos de negocios con no-contactar (`export.py:34,296-303`, `dnc_email_set`), así que no los soltaría; lo
  que se pierde sin el barrido es la **supresión por dirección** de los correos que llegan a un negocio ya marcado
  (herencia, fusión, importación): esa fila es la que sobrevive cuando la retención borra el contacto, la que ve
  el detalle del negocio y la que protege la dirección si el negocio pierde la marca. **Hay que darle una tarea
  propia.**
- Tests que no son de envío viven en archivos de envío: `tests/test_outreach_suppression_sync.py:172-252`
  (no-contactar, barrido, `dnc-backfill`), `tests/test_cierre_outreach_h.py:47-72` (`clean_meta` de auditoría) y
  `tests/test_outreach_audience.py:315-342` (NFKC y retirados de `dnc_email_set`, que usa la exportación). Se
  mueven antes de borrar esos archivos.

**D6. `outreach_state` sigue en uso.** `suppression.check_key` (`suppression.py:76-95`, llamado en `:135,147,161,
187,228,246` y `dnc.py:329`) lee y escribe allí la huella `suppression_key_check:v*`; sin ella una rotación de la
clave HMAC pasa sin detectarse y las supresiones dejan de encontrarse. `tests/test_suppression_hmac_migration.py:124`
lo prueba.

**D3. Infraestructura.**
- `docker-compose.prod.yml`: `LISTMONK_URL` y blanqueo de claves en `x-app` (`:50-56`), servicio de una pasada
  `db-init` con imagen `deploy/listmonk/Dockerfile` (`:191-216`; **también crea el rol y la base de la app** con
  `APP_DB_*`, `scripts/listmonk-init.sh:5,63-67`), servicio `listmonk` (`:219-235`).
- `docker-compose.dev.yml:20-58` (`LISTMONK_URL`, `db-init`, `listmonk`); `deploy/coolify/docker-compose.yml:55-68`
  (variables), `:186-242` (`listmonk-init`, `listmonk`); `deploy/coolify/coolify.env.example:57-62`;
  `deploy/listmonk-admin.yml`; `deploy/listmonk/Dockerfile`; `scripts/listmonk-init.sh`;
  `deploy/coolify/supabase-roles.sql` (rol y base `listmonk`, :2-81).
- `frontend/Caddyfile:115-232`: publica rutas de listmonk (`/subscription/<uuid>` baja, `/link/…`, `/campaign/…`,
  estáticos). **Los correos ya enviados llevan esos enlaces**: si listmonk desaparece, la baja de un destinatario
  pasado deja de funcionar. La SPA tiene un `handle {}` comodín (`Caddyfile:262-274`): por el orden de directivas
  de Caddy un `respond` suelto nunca le gana; hay que usar `handle`. El log enmascara UUID (`:154,164`, probado en
  `tests/test_caddy.py:615,620`): se queda, los enlaces viejos siguen trayendo el UUID del suscriptor.
- `docker-compose.prod.yml:50-56` vacía `LISTMONK_DB_PASSWORD` y `LISTMONK_ADMIN_PASSWORD` para el backend
  (`tests/test_compose_prod.py:153-158`); el env-file de la isla las sigue trayendo y la base `listmonk` se conserva.
- Workflows: `.github/workflows/desplegar.yml:81` revisa credenciales en `leadfinder-listmonk-init:${APP_REVISION}`
  (con otra imagen el `docker run` falla y el `if` lo toma como «no contiene»: la imagen nueva quedaría sin revisar),
  `:82` busca `/listmonk/.env`, `:95` comentario, `:157` pide logs de `listmonk`; `.github/workflows/migrar.yml:87`
  inspecciona `leadfinder-listmonk-init`. La reversión automática (`desplegar.yml:150-161`) levanta el compose
  **nuevo** con `APP_REVISION=<anterior>`: en el primer despliegue `leadfinder-db-init:<anterior>` no existe y la
  reversión falla; la revisión vieja además exige `${LISTMONK_*:?}` (`docker-compose.prod.yml:207-211`).
- Restos fuera de código: `deploy/prueba.env.example:21-25`, `.dockerignore:1`, `frontend/Dockerfile:26`,
  `frontend/README.md:13,37,147-192`, `AGENTS.md:57`, `backend/app/api/businesses.py:199` (docstring),
  `frontend/src/views/LeadDetail.tsx:203` (texto visible «ni la baja en listmonk»), `tests/e2e/conftest.py:9`,
  `docs/BRIEF.md`, `docs/PENDIENTE-NUBE-2026-10-10.md`, `docs/deployment-contabo.md:112` (`APP_URL`).
- Limpieza remota: `campaigns.cleanup_due` (`campaigns.py:1406-1427`) borraba de listmonk listas y suscriptores a
  los `OUTREACH_REMOTE_CLEANUP_DAYS` (30) de terminar. Al retirarla, la base `listmonk` conserva esos correos sin
  plazo y fuera de la retención.

**D4. Frontend.** Vistas `Campaigns`, `CampaignDetail`, `CampaignEdit` (y sus tests); componentes
`CampaignBadge`, `CampaignForm`, `CampaignPreviewPanel`, `ExcludedList`, `StartCampaignDialog`; `outreach.ts`,
`outreachErrors.ts`, `apiOutreach.test.ts`, `outreach.test.ts`, `outreachErrors.test.ts`; llamadas en
`api.ts:409-428`; tipos en `types.ts:538-640`; rutas `router.tsx:77-79`; menú `App.tsx:14`; permiso
`campaigns_start` en `session.ts:44,55`. `views/Suppressions.tsx:11` y `views/Retention.tsx:11` importan etiquetas
(`SUPPRESSION_SOURCES`, `suppressionReason`, `RETENTION_LABELS`) desde `outreach.ts`: hay que moverlas.

**D5. Tests de envío.** Ver «Tests que se borran» en cada tarea. Otros tests tocan el envío de pasada:
`tests/test_api.py:123-137` (tabla fija de rutas), `tests/test_suppressions_api.py:94-216`,
`tests/test_dnc.py:179-206`, `tests/test_businesses.py:262`, `tests/test_businesses_viewer_mask.py:130-210,350-…`,
`tests/test_suppression_e2e.py:79-90`, `tests/test_suppression_callers_hmac.py:9-10,56-75`,
`tests/test_suppression_key_guard.py:12,63`, compose/Caddy/roles (`test_compose_prod.py`,
`test_compose_coolify.py`, `test_supabase_roles_sql.py`, `test_caddy.py`) y e2e (`tests/e2e/*`).

## Decisiones de diseño

| # | Decisión | Motivo |
|---|---|---|
| A | Se borra el paquete `services/outreach`, `api/outreach.py`, la demo de campañas y el listmonk simulado | El producto no envía; código muerto con credenciales y datos personales es superficie de ataque |
| B | La supresión por correo y la lista de no contactar se quedan, **sin** ningún empuje hacia fuera: `suppress` deja de encolar, `lift` borra solo la fila local, `mark_do_not_contact` deja de encolar | El derecho de oposición sigue valiendo para la exportación (que excluye suprimidos y no-contactar) aunque no haya envío |
| C | El barrido periódico de no-contactar pasa a una tarea propia `app.dnc.sweep` (`dnc.run_sweep`), cada 900 s en la cola `low`, con el mismo cuerpo que hoy corre en `suppression_sync` | Sin ella, los correos nuevos de negocios ya marcados dejan de suprimirse (D2) |
| D | Modelos `OutreachCampaign` y `OutreachState` y sus tablas se quedan; `outreach_campaigns` sin uso, `outreach_state` **en uso** por la huella de la clave HMAC (D6) y fuera de toda propuesta de `DROP`; ninguna migración nueva | No borrar datos sin decisión de César; esquema y migraciones siguen coincidiendo; sin la huella una rotación de clave dejaría de detectarse |
| E | `db-init` de producción se queda (crea el rol y la base de la app) con script propio `scripts/db-init.sh` (solo el paso 1 de `listmonk-init.sh`, mismo `DB_INIT_ROLES`) e imagen `deploy/db-init/Dockerfile` basada en la **misma imagen de Postgres ya fijada** en el servicio `postgres` de `docker-compose.prod.yml` | Quitar listmonk sin perder la creación del rol de la app |
| F | Caddy deja de hablar con listmonk. Los enlaces públicos que llevan los correos ya enviados (`/subscription/`, `/link/`, `/campaign/`) responden **410** dentro de un `handle @envio_retirado` (no un `respond` suelto) con el texto neutro: «El envío de correos de esta herramienta terminó. Esta dirección no recibirá más mensajes.» Las cabeceras de seguridad y el enmascarado de UUID del log siguen aplicando | Un 404 genérico deja al destinatario sin saber qué pasó; el texto no promete un buzón ni inventa un contacto. **Si se agrega un canal de contacto: decisión de César** |
| G | Antes de desplegar, con la versión vieja corriendo: cancelar campañas y comprobar una **última sincronización completa** por `outreach_state.suppressions_since`. Después de desplegar: **importar las bajas tardías** desde la base `listmonk` conservada (consulta `psql` de solo lectura + `POST /api/suppressions`) | `sync_warning` nulo no prueba un pull completo; las bajas entre la última corrida y el apagado se perderían |
| I | El blanqueo `LISTMONK_DB_PASSWORD: ""` y `LISTMONK_ADMIN_PASSWORD: ""` de `x-app` (prod) **se queda**, con su test, hasta que César borre el rol `listmonk` | El env-file sigue trayendo esas claves y abren una base con correos de destinatarios |
| J | Se editan, y solo ellas, las líneas de listmonk de los workflows: `desplegar.yml:81,82,95,157` y `migrar.yml:87`; un test exige que toda imagen construida en el compose de prod figure en la revisión de credenciales. Reversión del primer despliegue: manual (runbook). El borrado de `LISTMONK_*` del env-file pasa a «tras un período de estabilización, decisión de César» | Sin esto la revisión de credenciales salta la imagen nueva sin avisar y la reversión automática falla |
| H | La etiqueta histórica de origen «Baja o rebote en listmonk» se conserva en la vista de supresiones | Las filas antiguas tienen ese origen y siguen siendo válidas |

## Patrones de diseño (Refactoring Guru)

**No.** Es un retiro de código más una tarea periódica de una función ya existente; no hay variación que abstraer.

## Tarea 1: entorno, base correcta y línea base

**Archivos:** ninguno versionado.

**Pasos:**
```bash
test -d .venv || ~/bin/carga-segura lf-sinenvio-venv -- python3 -m venv .venv
~/bin/carga-segura lf-sinenvio-pip -- .venv/bin/python -m pip install -e '.[dev]'
~/bin/carga-segura lf-sinenvio-npm -- bash -c "cd frontend && npm ci"
```

**Verificación:**
```bash
bash $S/verificar.sh lead-finder-sin-envio-r4 1 'bash -c "git log --format=%s | grep -q \"migración que marca los teléfonos\" && test -f migrations/versions/20261201_0015_personal_data_backfill.py"'
bash $S/verificar.sh lead-finder-sin-envio-r4 1 '~/bin/carga-segura lf-sinenvio-t1 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore -m "not e2e and not perf and not docker"'
bash $S/verificar.sh lead-finder-sin-envio-r4 1 '~/bin/carga-segura lf-sinenvio-t1f -- bash -c "cd frontend && npm run lint && npm run typecheck && npm test"'
bash $S/verificar.sh lead-finder-sin-envio-r4 1 'bash -c "test -z \"$(git status --short)\""'
```
Salida esperada: código 0 en los cuatro. El primero confirma que el carril `lead-finder-omision-segura` ya está en
la rama; si falla, `bloqueo.md`. Si la suite o el frontend fallan **antes de tocar nada**, `bloqueo.md`.

**Aceptación:** base correcta y verde; `git status --short` vacío.

**Sin commit** (no hay archivos versionados).

## Tarea 2: no contactar y supresión, independientes del envío

**Archivos:**
- `backend/app/services/dnc.py`:
  - borrar el bloque `if by != "listmonk": … hooks.queue_push(...)` (:226-232) y las menciones a listmonk de los
    docstrings (:198, :273) y del texto del aviso (:314: quitar «(y bloqueadas en listmonk si ya se habían
    enviado allí)»);
  - nueva `run_sweep() -> dict`: `from app.core.database import SessionLocal` dentro de la función; con una
    sesión, `counts = suppress_dnc_emails(db)`, `audit(db, None, "suppression.dnc_sweep", meta=counts, actor="system")`
    solo si `counts["suppressed"] > 0`, `db.commit()` y devuelve `counts`;
  - nueva `register_tasks(celery_app)` que registra `app.dnc.sweep` → `run_sweep()` (patrón de
    `retention.register_tasks`).
- `backend/app/worker.py`: `task_routes["app.dnc.sweep"] = {"queue": "low"}`; beat
  `"dnc-sweep": {"task": "app.dnc.sweep", "schedule": 900}`; registro al final junto a `_retention`
  (`from app.services import dnc as _dnc` + `_dnc.register_tasks(celery_app)`). Las entradas `app.outreach.*` se
  quedan en esta tarea (se van en la Tarea 3).
- `backend/app/services/suppression.py`: borrar `_queue_push` (:202-212) y su llamada (:198); `lift(db, email) -> bool`
  sin parámetro `settings`: `True` si había supresión y se borró, `False` si no; nada de listmonk. Actualizar el
  docstring del módulo.
- `backend/app/api/suppressions.py`: quitar `outreach_settings`, `Settings`, `ListmonkError` y el 503; `lift`
  devuelve `False` → 404 como hoy; la auditoría `suppression.lifted` ya no lleva la clave `"listmonk"`.

**Test nuevo, completo — `tests/test_dnc_sweep_task.py`:**
```python
"""La lista de no contactar sigue viva sin envío: barrido periódico propio y baja solo local."""

from __future__ import annotations

from pathlib import Path

import app
from app.models import AuditLog, Business, Contact
from app.services import dnc
from app.services import suppression as sup
from app.worker import celery_app
from sqlalchemy import select
from sqlalchemy.orm import sessionmaker


def test_sweep_task_is_registered_scheduled_and_low_priority():
    assert "app.dnc.sweep" in celery_app.tasks
    assert celery_app.conf.beat_schedule["dnc-sweep"] == {"task": "app.dnc.sweep", "schedule": 900}
    assert celery_app.conf.task_routes["app.dnc.sweep"] == {"queue": "low"}


def test_sweep_suppresses_every_email_of_a_dnc_business(db, monkeypatch):
    monkeypatch.setattr("app.core.database.SessionLocal", sessionmaker(db.get_bind()))
    db.add(Business(id="b1", name="Neg", do_not_contact=True))
    db.add(Contact(business_id="b1", type="email", value="ventas@neg.cl", source_url="u"))
    db.commit()
    out = dnc.run_sweep()
    assert out["suppressed"] == 1
    db.expire_all()
    assert sup.is_suppressed(db, "ventas@neg.cl") is True
    row = db.scalars(select(AuditLog).where(AuditLog.action == "suppression.dnc_sweep")).one()
    assert row.actor == "system" and row.meta["suppressed"] == 1
    assert dnc.run_sweep()["suppressed"] == 0  # idempotente
    assert len(db.scalars(select(AuditLog).where(AuditLog.action == "suppression.dnc_sweep")).all()) == 1


def test_marking_a_merged_group_suppresses_every_email_of_the_group(db):
    main = Business(id="main", name="Principal")
    absorbed = Business(id="absorbed", name="Absorbido", merged_into_id="main")
    db.add_all([main, absorbed])
    db.add_all(
        [
            Contact(business_id="main", type="email", value="hola@principal.cl", source_url="u"),
            Contact(
                business_id="absorbed", type="email", value="ventas@absorbido.cl", source_url="u"
            ),
        ]
    )
    db.commit()
    dnc.mark_do_not_contact(db, main, "pidió no recibir correos")
    db.commit()
    assert sup.is_suppressed(db, "hola@principal.cl") is True
    assert sup.is_suppressed(db, "ventas@absorbido.cl") is True


def test_lift_is_local_and_the_audit_has_no_listmonk_key(admin_client, db):
    sup.suppress(db, "ana@ejemplo.cl", "manual", "api")
    db.commit()
    r = admin_client.request("DELETE", "/api/suppressions", json={"email": "ana@ejemplo.cl"})
    assert r.status_code == 204, r.text
    db.expire_all()
    assert sup.is_suppressed(db, "ana@ejemplo.cl") is False
    row = db.scalars(select(AuditLog).where(AuditLog.action == "suppression.lifted")).one()
    assert "listmonk" not in row.meta
    again = admin_client.request("DELETE", "/api/suppressions", json={"email": "ana@ejemplo.cl"})
    assert again.status_code == 404


def test_lift_service_returns_whether_it_removed_something(db):
    sup.suppress(db, "luis@ejemplo.cl", "manual", "api")
    db.commit()
    assert sup.lift(db, "luis@ejemplo.cl") is True
    db.commit()
    assert sup.lift(db, "luis@ejemplo.cl") is False


def test_suppression_and_dnc_do_not_depend_on_the_sending_package():
    root = Path(app.__file__).parent
    for rel in ("services/suppression.py", "services/dnc.py", "api/suppressions.py"):
        source = (root / rel).read_text(encoding="utf-8")
        for needle in ("services.outreach", "api.outreach", "hooks.queue_push", "ListmonkError"):
            assert needle not in source, (rel, needle)
```

**Tests movidos, completos (objeción 2: no son de envío y viven en archivos que se borran):**

`tests/test_dnc_suppression.py` (desde `tests/test_outreach_suppression_sync.py:172-264`, sin el fixture `queued`
ni la aserción sobre lo encolado; el de la tarea periódica pasa a `test_dnc_sweep_task.py`):
```python
"""No contactar y supresión por dirección (movidos desde test_outreach_suppression_sync.py al retirar el envío)."""

from __future__ import annotations

from datetime import UTC, datetime

from app.models import Business, Contact
from app.services import dnc, suppression
from sqlalchemy import select

NOW = datetime(2026, 10, 5, 12, 0, tzinfo=UTC)


def biz(db, name, email, **fields) -> Business:
    b = Business(name=name, **fields)
    db.add(b)
    db.flush()
    db.add(Contact(business_id=b.id, type="email", value=email, source_url="https://x.cl/contacto"))
    db.commit()
    return b


class _NoClose:
    """Context manager que entrega la sesión del test sin cerrarla."""

    def __init__(self, db):
        self.db = db

    def __enter__(self):
        return self.db

    def __exit__(self, *exc):
        return False


def test_dnc_mark_suppresses_group_emails_and_shared_address(db):
    a = biz(db, "A", "x@y.cl")
    biz(db, "B", "x@y.cl")
    dnc.mark_do_not_contact(db, a, "solicitud", by="user")
    db.commit()
    assert suppression.is_suppressed(db, "x@y.cl")
    row = db.scalars(select(suppression.EmailSuppression)).one()
    assert row.reason == "manual" and row.source == f"dnc:{a.id}"


def test_clearing_dnc_does_not_lift_suppression(db):
    a = biz(db, "A", "x@y.cl")
    dnc.mark_do_not_contact(db, a, "solicitud")
    db.commit()
    dnc.clear_do_not_contact(db, a)
    db.commit()
    assert suppression.is_suppressed(db, "x@y.cl")


def test_dnc_suppresses_retired_contacts_too(db):
    a = biz(db, "A", "vigente@y.cl")
    db.add(Contact(business_id=a.id, type="email", value="viejo@y.cl", source_url="u",
                   retired_at=NOW))  # fmt: skip
    db.commit()
    dnc.mark_do_not_contact(db, a, "solicitud")
    db.commit()
    assert suppression.is_suppressed(db, "vigente@y.cl")
    assert suppression.is_suppressed(db, "viejo@y.cl")  # retirada sigue sin poder contactarse


def test_sweep_covers_flags_set_outside_mark(db):
    """Herencia en dedup, fusión, importación y datos previos ponen el flag directo."""
    inherited = biz(db, "Heredado", "Hereda@Uno.cl", do_not_contact=True)
    tomb = biz(db, "Tumba", "tumba@dos.cl", do_not_contact=True, merged_into_id=inherited.id)
    excluded = biz(db, "Excluido", "excl@tres.cl", do_not_contact=True, excluded=True)
    db.add(Contact(business_id=excluded.id, type="email", value="retirado@tres.cl",
                   source_url="u", retired_at=NOW))  # fmt: skip
    db.add(Contact(business_id=tomb.id, type="email", value="no es email", source_url="u"))
    biz(db, "Libre", "libre@cuatro.cl")
    db.commit()
    out = dnc.suppress_dnc_emails(db)
    db.commit()
    for email in ("hereda@uno.cl", "tumba@dos.cl", "excl@tres.cl", "retirado@tres.cl"):
        assert suppression.is_suppressed(db, email), email
    assert not suppression.is_suppressed(db, "libre@cuatro.cl")
    assert out == {"emails": 5, "suppressed": 4, "invalid": 1}
    assert dnc.suppress_dnc_emails(db)["suppressed"] == 0  # idempotente


def test_sweep_catches_contacts_added_after_dnc(db):
    a = biz(db, "A", "primero@uno.cl")
    dnc.mark_do_not_contact(db, a, "solicitud")
    db.commit()
    db.add(Contact(business_id=a.id, type="email", value="nuevo@uno.cl", source_url="ig"))
    db.commit()
    dnc.suppress_dnc_emails(db)
    db.commit()
    assert suppression.is_suppressed(db, "nuevo@uno.cl")


def test_cli_dnc_backfill(db, monkeypatch):
    from app import cli
    from typer.testing import CliRunner

    biz(db, "A", "dnc@uno.cl", do_not_contact=True)
    monkeypatch.setattr(cli, "SessionLocal", lambda: _NoClose(db))
    result = CliRunner().invoke(cli.app, ["dnc-backfill"])
    assert result.exit_code == 0, result.output
    assert "suprimidas: 1" in result.output
    assert suppression.is_suppressed(db, "dnc@uno.cl")
```

`tests/test_audit_clean_meta.py` (desde `tests/test_cierre_outreach_h.py:47-72`, sin cambios en el cuerpo):
```python
"""Auditoría: clean_meta conserva hechos y quita secretos (movido desde test_cierre_outreach_h.py)."""

from app.services.audit import clean_meta


def test_audit_meta_keeps_status_code_and_drops_secrets():
    meta = clean_meta(
        {
            "status_code": 403,
            "error_code": "rejected",
            "http_status": 502,
            "password": "hunter2-no",
            "new_password": "x",
            "apiToken": "abc",
            "client_secret": "s",
            "totp_code": "123456",
            "code": "654321",
            "api_key": "k",
            "Authorization": "token u:t",
            "nested": {"refresh_token": "r", "count": 2},
            "credential_changed": True,
        }
    )
    assert meta["status_code"] == 403 and meta["error_code"] == "rejected"
    assert meta["http_status"] == 502 and meta["nested"] == {"count": 2}
    assert meta["credential_changed"] is True
    for gone in ("password", "new_password", "apiToken", "client_secret", "totp_code", "code",
                 "api_key", "Authorization"):  # fmt: skip
        assert gone not in meta, gone
    assert "hunter2" not in str(meta) and "654321" not in str(meta)
```

`tests/test_export_dnc_emails.py` (intención de `tests/test_outreach_audience.py:315-342`, ahora sobre la
exportación, que es quien usa `dnc_email_set`; la consulta única ya la prueba
`tests/test_export.py::test_dnc_emails_are_loaded_once_per_export`):
```python
"""La exportación vacía el correo de un negocio con no-contactar aunque llegue por otro negocio:
también si el contacto del marcado está retirado y si difiere solo por NFKC."""

import csv
import io
from datetime import UTC, datetime

from app.models import Business, Contact


def _biz(db, name, **kw):
    b = Business(name=name, category="servicios", country="Chile", **kw)
    db.add(b)
    db.flush()
    return b


def _email(db, b, value, retired=False):
    db.add(
        Contact(
            business_id=b.id,
            type="email",
            value=value,
            source_url="https://x.cl/c",
            provider="website",
            retired_at=datetime.now(UTC) if retired else None,
        )
    )


def _rows(client):
    res = client.get("/api/businesses/export.csv?columns=name,email")
    assert res.status_code == 200, res.text
    return {r["name"]: r for r in csv.DictReader(io.StringIO(res.text))}


def test_retired_email_of_a_dnc_business_is_blank_through_another_business(client, db):
    marcado = _biz(db, "DNC retirado", do_not_contact=True)
    _email(db, marcado, "viejo@y.cl", retired=True)
    _email(db, _biz(db, "Comparte"), "viejo@y.cl")
    _email(db, _biz(db, "Libre"), "ok@y.cl")
    db.commit()
    data = _rows(client)
    assert "DNC retirado" not in data
    assert data["Comparte"]["email"] == "" and data["Libre"]["email"] == "ok@y.cl"


def test_dnc_email_match_uses_nfkc_normalization(client, db):
    marcado = _biz(db, "DNC", do_not_contact=True)
    _email(db, marcado, "ｉｎｆｏ@y.cl")  # ancho completo: NFKC → info@y.cl
    _email(db, _biz(db, "Otro"), "info@y.cl")
    db.commit()
    assert _rows(client)["Otro"]["email"] == ""
```

**Tests que se borran en esta tarea (objeción 13: se adelanta para que el commit quede verde):**
- `tests/test_outreach_suppression_sync.py` entero, **después** de crear `tests/test_dnc_suppression.py`: el resto
  prueba la sincronización con listmonk y el encolado que esta tarea quita; su barrido periódico lo cubre
  `test_dnc_sweep_task.py`.

**Tests existentes que cambian (solo así):**
- `tests/test_dnc.py:179-206` (`test_mark_dnc_on_merged_group_queues_every_business_of_the_group`): se **borra**;
  su intención (que el grupo entero quede cubierto) la cubre ahora
  `test_marking_a_merged_group_suppresses_every_email_of_the_group`.
- `tests/test_suppressions_api.py`: se borran el bloque de imports de envío y el fixture `lm` (:94-110) y las
  funciones que usan `lm`: `test_lift_unblocks_in_listmonk_first_so_the_sync_does_not_recreate_it`,
  `test_lift_with_listmonk_down_is_503_and_keeps_the_row`, `test_lift_rejected_by_listmonk_is_503_and_keeps_the_row`,
  `test_lift_of_an_address_listmonk_does_not_know_just_deletes_locally`,
  `test_owner_requested_lift_does_not_touch_listmonk_without_justification` (prueban el desbloqueo remoto, que
  desaparece). `test_lift_without_outreach_configured_is_local_only`: la aserción final pasa a
  `assert "listmonk" not in row.meta`. Se conservan `_owner_lift`, `_suppressed` y el resto, con
  `import pytest` donde haga falta.
- `tests/test_suppression_key_guard.py`: sin cambios en esta tarea (`lambda: sup.lift(db, "a@b.cl")` sigue
  valiendo con la firma nueva; lo de `ss._emails_for_hashes` se quita en la Tarea 3).
- `tests/test_businesses.py:262`: `assert "siguen suprimid" in data["notice"] and "listmonk" not in data["notice"]`.

**Verificación:**
```bash
bash $S/verificar.sh lead-finder-sin-envio-r4 2 --rojo 'W=$PWD; R=$(mktemp -d /home/cesar/ai-worktrees/_rojo-sinenvio.XXXX); trap "git -C $W worktree remove --force $R; rm -rf $R" EXIT; git worktree add -q --detach $R 39c83a9 && for f in tests/test_dnc_sweep_task.py tests/test_dnc_suppression.py tests/test_audit_clean_meta.py tests/test_export_dnc_emails.py tests/test_dnc.py tests/test_suppressions_api.py tests/test_suppression.py tests/test_suppression_key_guard.py tests/test_suppression_hmac.py tests/test_businesses.py tests/test_export.py tests/test_worker.py tests/test_audit.py; do cp $W/$f $R/$f || exit 7; done && ln -s $W/.venv $R/.venv && ln -s $W/frontend/node_modules $R/frontend/node_modules && cd $R && ~/bin/carga-segura lf-sinenvio-t2 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_dnc_sweep_task.py tests/test_dnc_suppression.py tests/test_audit_clean_meta.py tests/test_export_dnc_emails.py tests/test_dnc.py tests/test_suppressions_api.py tests/test_suppression.py tests/test_suppression_key_guard.py tests/test_suppression_hmac.py tests/test_businesses.py tests/test_export.py tests/test_worker.py tests/test_audit.py -m "not e2e and not perf and not docker"'
bash $S/verificar.sh lead-finder-sin-envio-r4 2 '~/bin/carga-segura lf-sinenvio-t2 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_dnc_sweep_task.py tests/test_dnc_suppression.py tests/test_audit_clean_meta.py tests/test_export_dnc_emails.py tests/test_dnc.py tests/test_suppressions_api.py tests/test_suppression.py tests/test_suppression_key_guard.py tests/test_suppression_hmac.py tests/test_businesses.py tests/test_export.py tests/test_worker.py tests/test_audit.py -m "not e2e and not perf and not docker"'
bash $S/verificar.sh lead-finder-sin-envio-r4 2 '~/bin/carga-segura lf-sinenvio-t2s -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore -m "not e2e and not perf and not docker"'
```
Rojo esperado: falla `tests/test_dnc_sweep_task.py` (no existen `run_sweep` ni `app.dnc.sweep`); los tres
archivos movidos pasan ya en el rojo (prueban comportamiento existente). Verde: código 0 en los dos siguientes. Si
la suite completa falla en un archivo que la Tarea 3 borra por depender del encolado quitado, `bloqueo.md` con el
nombre del test: no se borra nada fuera de lo enumerado.

**Aceptación:** suprimir, marcar no-contactar y levantar una baja no tocan listmonk; el barrido periódico de
no-contactar corre por su cuenta; la exportación sigue excluyendo suprimidos y no-contactar.

Además en esta tarea: docstring de `mark_do_not_contact` (`dnc.py:192-199`) sin «encola el bloqueo en listmonk»;
docstring de `api/businesses.py:199` sin «(ni la baja en listmonk)».

**Commit:** `refactor(supresión): la lista de no contactar y las bajas dejan de depender del envío`

## Tarea 3: retirar el backend de envío

**Archivos que se borran (`git rm`):**
- `backend/app/services/outreach/` (todo el paquete), `backend/app/api/outreach.py`,
  `backend/app/demo/outreach.py`, `backend/app/demo/fake_listmonk.py`.
- Tras el `git rm`, `rm -rf backend/app/services/outreach` (objeción 9: el `__pycache__` que deja la suite lo
  convertiría en paquete de espacio de nombres y `find_spec` no daría `None`). Es el único `rm -rf` permitido.

**Archivos que cambian:**
- `backend/app/api/__init__.py:20,39`: quitar `outreach`.
- `backend/app/worker.py`: quitar las rutas `app.outreach.*` (:68-69), el beat `outreach-sync-suppressions`
  (:86-87) y el registro de `suppression_sync` (:344-346).
- `backend/app/cli.py`: borrar `add_outreach_warning`, el comando `outreach-clear-warning` (:736-768) y su
  llamada en `doctor` (:826).
- `scripts/demo.py`: quitar el paso de campañas (:8, :177-179 y lo que dependa de su resultado); la demo sigue
  generando `exports/demo-leads.csv`.
- `backend/app/core/config.py:123-139`: borrar todos los campos `listmonk_*` y `outreach_*` y su comentario.
- `backend/app/core/logging.py:42`: quitar `"listmonk_api_token"` de la lista de secretos.
- `backend/app/models.py:490-542`: **sin cambio de columnas**. Docstring de `OutreachCampaign`: «Archivado: el
  envío de campañas se retiró el 1-dic-2026; la tabla queda sin uso hasta que César decida su borrado». Docstring
  de `OutreachState`: «Clave/valor. EN USO: guarda la huella de la clave HMAC de supresión
  (`suppression_key_check:v*`, ver `services/suppression.check_key`); no se borra. Las claves de la antigua
  sincronización con listmonk (`suppressions_since`, `blocklisted_cursor`, `sync_warning`, `block_pass_cursor:*`)
  quedan sin uso desde el 1-dic-2026».
- `scripts/gen_env_example.py`: borrar la sección «Campañas de correo (listmonk)» y las entradas
  `listmonk_*` / `outreach_*` (:332-362); en la sección de compose quitar `LISTMONK_DB_PASSWORD`,
  `LISTMONK_ADMIN_USER`, `LISTMONK_ADMIN_PASSWORD`, `LISTMONK_ROOT_URL` (:399-446) y renombrar la sección a
  «Compose y Postgres (no son de Settings)». Ajustar la tupla `SECTIONS`, el desempaquetado de `:70` (de
  `SECTIONS[:11]` a los diez primeros, quitando `L`) y `_COMPOSE/_ISLA/_DEV` (`:366-368`, de `SECTIONS[11..13]` a
  `SECTIONS[10..12]`), sin cambiar el orden de las demás. Comentario de `APP_URL` (`:445-447`): «https://<dominio>:
  URL pública de la aplicación (informativo)». Regenerar `.env.example` con
  `.venv/bin/python scripts/gen_env_example.py --output .env.example`.
- `tests/test_env_example_catalog.py`: quitar `LISTMONK_API_TOKEN`, `LISTMONK_DB_PASSWORD` y
  `LISTMONK_ADMIN_PASSWORD` de `KNOWN_SECRETS` (:33-37). Nada más (no hay lista de secciones en ese archivo: las
  valida contra `gen.SECTIONS`, `:92`).
- `tests/e2e/conftest.py:9`: quitar la mención a `E2E_LISTMONK_ENV_FILE` y `E2E_SMTP_SINK_URL` del docstring (y
  su lectura si existe).

**Test nuevo, completo — `tests/test_no_sending.py`:**
```python
"""Lead Finder no envía campañas: no hay ruta, tarea, comando, configuración ni cliente de envío."""

from __future__ import annotations

import importlib.util
from pathlib import Path

import pytest
from alembic.script import ScriptDirectory
from app.core.config import Settings
from app.main import app
from app.worker import celery_app
from test_models import _alembic_config
from typer.testing import CliRunner

ROOT = Path(__file__).resolve().parents[1]
BACKEND = ROOT / "backend" / "app"
WORDS = ("outreach", "campaign", "listmonk")


def test_no_outreach_or_campaign_routes():
    documented = set(app.openapi()["paths"])
    assert {p for p in documented if any(w in p for w in WORDS)} == set()
    for route in app.routes:
        path = getattr(route, "path", "")
        assert not any(w in path for w in WORDS), path


@pytest.mark.parametrize(
    ("method", "path"),
    [
        ("GET", "/api/outreach/status"),
        ("GET", "/api/outreach/campaigns"),
        ("POST", "/api/outreach/campaigns"),
        ("POST", "/api/outreach/campaigns/1/start"),
        ("GET", "/api/campaigns"),
    ],
)
def test_old_endpoints_answer_404(admin_client, method, path):
    assert admin_client.request(method, path).status_code == 404


def test_celery_has_no_sending_tasks_routes_or_beat_entries():
    assert {n for n in celery_app.tasks if any(w in n for w in WORDS)} == set()
    assert {r for r in celery_app.conf.task_routes if any(w in r for w in WORDS)} == set()
    for name, entry in celery_app.conf.beat_schedule.items():
        assert not any(w in name or w in entry["task"] for w in WORDS), name


def test_the_dnc_sweep_stays_scheduled():
    assert celery_app.conf.beat_schedule["dnc-sweep"]["task"] == "app.dnc.sweep"
    assert "app.dnc.sweep" in celery_app.tasks


@pytest.mark.parametrize(
    "module",
    [
        "app.services.outreach",
        "app.services.outreach.listmonk",
        "app.services.outreach.campaigns",
        "app.api.outreach",
        "app.demo.outreach",
        "app.demo.fake_listmonk",
    ],
)
def test_sending_modules_are_not_importable(module):
    try:
        spec = importlib.util.find_spec(module)
    except ModuleNotFoundError:
        spec = None
    assert spec is None, module


def test_no_backend_source_uses_a_listmonk_client_or_the_sending_package():
    offenders = []
    for path in BACKEND.rglob("*.py"):
        text = path.read_text(encoding="utf-8")
        if any(n in text for n in ("ListmonkClient", "services.outreach", "outreach_settings")):
            offenders.append(str(path.relative_to(ROOT)))
    assert offenders == []


def test_listmonk_is_only_named_by_the_archived_models():
    # models.py conserva las columnas listmonk_* de la tabla archivada y su docstring histórico.
    offenders = [
        str(path.relative_to(ROOT))
        for path in BACKEND.rglob("*.py")
        if path.name != "models.py" and "listmonk" in path.read_text(encoding="utf-8").lower()
    ]
    assert offenders == []


def test_no_sending_settings():
    assert {f for f in Settings.model_fields if f.startswith(("outreach_", "listmonk_"))} == set()


def test_env_example_has_no_sending_variables():
    text = (ROOT / ".env.example").read_text(encoding="utf-8")
    assert "LISTMONK_" not in text and "OUTREACH_" not in text


def test_cli_has_no_outreach_commands():
    from app import cli

    result = CliRunner().invoke(cli.app, ["--help"])
    assert result.exit_code == 0, result.output
    assert not any(w in result.output.lower() for w in WORDS), result.output


def test_campaign_tables_stay_and_no_migration_was_added():
    from app.models import OutreachCampaign, OutreachState

    assert OutreachCampaign.__tablename__ == "outreach_campaigns"
    assert OutreachState.__tablename__ == "outreach_state"
    heads = ScriptDirectory.from_config(_alembic_config("")).get_heads()
    assert heads == ["20261201_0015"]
```

**Tests que se borran (prueban solo envío, y su código desaparece en esta tarea):**
- `tests/test_outreach_api.py`, `tests/test_outreach_audience.py`, `tests/test_outreach_campaigns.py`,
  `tests/test_outreach_limits.py`, `tests/test_outreach_logging.py`, `tests/test_outreach_periodic_robustness.py`,
  `tests/test_outreach_template.py`, `tests/test_listmonk_client.py`,
  `tests/test_cierre_outreach_h.py`, `tests/outreach_helpers.py`: cliente, campañas, audiencia, plantilla,
  sincronización con listmonk y sus límites. (`tests/test_outreach_suppression_sync.py` ya se borró en la Tarea 2;
  lo que no era de envío de `test_cierre_outreach_h.py` y `test_outreach_audience.py` ya se movió allí.)
- `tests/integration/test_listmonk_contract.py`, `tests/integration/test_outreach_demo.py`: contrato con listmonk
  y demo de campañas.
- `tests/test_outreach_models.py`: **se conserva** solo si sigue verde sin cambios (prueba modelos y migraciones
  0010/0011, que se quedan); si importa algo borrado, se borran solo esas funciones y se dice en el commit.

**Tests existentes que cambian (solo para quitar lo que prueba envío):**
- `tests/test_api.py:123-137`: se quitan de `EXPECTED_ROUTES` las 15 rutas `/api/outreach/…`.
- `tests/test_suppression_e2e.py:79-85,90`: se quitan las aserciones de audiencia de campañas
  (`build_audience`), de bloqueo remoto (`_remote_block_candidates`) y de `ss._emails_for_hashes`, y sus imports
  (:13-17). Se conservan la consulta directa, la exportación, el detalle, la idempotencia y la justificación.
- `tests/test_suppression_callers_hmac.py`: se borran `test_emails_for_hashes_entiende_digest_viejo_y_nuevo` y
  `test_cursor_de_bloqueo_guarda_el_digest_nuevo` (prueban la resolución para el blocklist y el cursor de bloqueo
  remoto) y los imports de `:9-10`. El resto queda.
- `tests/test_suppression_key_guard.py`: se quitan el import de `:12` y la entrada `ss._emails_for_hashes` de
  `calls` (:63).
- `tests/test_businesses_viewer_mask.py`: se borran `_outreach_without_listmonk` (:130-…) y, dentro de
  `test_no_get_route_leaks_a_personal_email_to_a_viewer` y
  `test_viewer_free_text_never_carries_an_at_sign_except_hints`, **solo** las partes que crean campañas o piden
  rutas `/api/outreach/…` (la llamada a `_outreach_without_listmonk`, la creación de la campaña y las URLs de
  campañas); el resto de las rutas GET que recorren se conserva.
- `tests/integration/test_postgres.py:130-161`: sin cambios (la tabla `outreach_campaigns` sigue existiendo).
- `tests/test_migrate_preview.py`: sin cambios (las migraciones de campañas siguen en el historial).
- e2e (`tests/e2e/test_campaigns.py`, `tests/e2e/listmonk_setup.py`): se borran; en
  `tests/e2e/e2e_support.py` se borran `listmonk_auth`, `listmonk`, `purge_listmonk_subscribers` y su bloque
  (:142-235); en `tests/e2e/test_visual.py` y `tests/e2e/test_auth_session.py:60` se quitan los pasos de campañas.
  Los e2e no corren aquí (necesitan el stack): solo deben pasar `ruff`.

**Verificación:**
```bash
bash $S/verificar.sh lead-finder-sin-envio-r4 3 --rojo 'W=$PWD; R=$(mktemp -d /home/cesar/ai-worktrees/_rojo-sinenvio.XXXX); trap "git -C $W worktree remove --force $R; rm -rf $R" EXIT; git worktree add -q --detach $R d66018a && for f in tests/test_no_sending.py; do cp $W/$f $R/$f || exit 7; done && ln -s $W/.venv $R/.venv && ln -s $W/frontend/node_modules $R/frontend/node_modules && cd $R && ~/bin/carga-segura lf-sinenvio-t3 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_no_sending.py -m "not e2e and not perf and not docker"'
bash $S/verificar.sh lead-finder-sin-envio-r4 3 '~/bin/carga-segura lf-sinenvio-t3 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_no_sending.py -m "not e2e and not perf and not docker"'
bash $S/verificar.sh lead-finder-sin-envio-r4 3 '~/bin/carga-segura lf-sinenvio-t3s -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore -m "not e2e and not perf and not docker"'
bash $S/verificar.sh lead-finder-sin-envio-r4 3 '~/bin/carga-segura lf-sinenvio-t3r -- .venv/bin/python -m ruff check backend tests scripts'
bash $S/verificar.sh lead-finder-sin-envio-r4 3 '~/bin/carga-segura lf-sinenvio-t3e -- .venv/bin/python scripts/gen_env_example.py --check .env.example'
bash $S/verificar.sh lead-finder-sin-envio-r4 3 '~/bin/carga-segura lf-sinenvio-t3d -- .venv/bin/python scripts/demo.py'
```
Rojo esperado: falla `tests/test_no_sending.py` (las rutas, tareas, módulos y variables existen). Verde: código 0
en los cinco siguientes (la suite completa es necesaria: el retiro toca muchos archivos; la demo, sin red ni
credenciales, debe terminar y dejar `exports/demo-leads.csv`, ignorado por git).

**Aceptación:** ninguna ruta, tarea, comando, variable ni módulo de envío; la demo y el resto de la suite verdes.

**Commit:** `feat!: Lead Finder deja de enviar campañas; se retiran API, tareas, cliente listmonk y configuración`

## Tarea 4: frontend sin campañas

**Archivos que se borran:** `frontend/src/views/Campaigns.tsx`, `Campaigns.test.tsx`, `CampaignDetail.tsx`,
`CampaignDetail.test.tsx`, `CampaignEdit.tsx`, `CampaignEdit.test.tsx`; `frontend/src/components/CampaignBadge.tsx`,
`CampaignForm.tsx`, `CampaignPreviewPanel.tsx`, `StartCampaignDialog.tsx`, y `ExcludedList.tsx` si solo lo usan
vistas de campañas (si lo usa otra vista, se queda); `frontend/src/outreach.ts`, `outreach.test.ts`,
`outreachErrors.ts`, `outreachErrors.test.ts`, `apiOutreach.test.ts`.

**Archivos que cambian:**
- `frontend/src/labels.ts` (nuevo): `SUPPRESSION_SOURCES`, `suppressionReason` y `RETENTION_LABELS` movidos **tal
  cual** desde `outreach.ts` (incluida la etiqueta histórica «Baja o rebote en listmonk»).
  `frontend/src/labels.test.ts` (nuevo): los casos de `outreach.test.ts` que prueban esas tres piezas, movidos tal
  cual (si no había ninguno, un caso mínimo por pieza que compruebe una entrada existente).
- `views/Suppressions.tsx:11`, `views/Retention.tsx:11`: importar desde `../labels`.
- `api.ts:409-428`: borrar las funciones de campañas y `getOutreachStatus`, y los tipos que solo ellas importan.
- `types.ts:538-…`: borrar `CampaignStatus`, `CampaignAction`, `Campaign`, `CampaignInput`, `CampaignPreview`,
  `CampaignStats`, `OutreachStatus` y lo que solo ellos usen; conservar los tipos de supresiones y retención.
  Si el respuesta de `DELETE /api/suppressions` o su tipo traen un campo `listmonk`, se quita.
- `router.tsx:77-79`: quitar las tres rutas de campañas. `App.tsx:14`: quitar el enlace «Campañas».
- `session.ts:44,55`: quitar el permiso `campaigns_start`.
- `views/LeadDetail.tsx:203`: quitar «ni la baja en listmonk» del texto visible (queda «Quitar «No contactar» no
  levanta las supresiones que ese marcado creó.»).
- `frontend/README.md`: quitar la sección de campañas (`:147-192`), la mención a las rutas públicas de listmonk
  (`:13`) y cambiar el ejemplo `getCampaign(id, signal)` de `:37` por `getSearch(id, signal)`.
- Tests que cambian (solo quitar los casos de campañas): `App.test.tsx`, `router.test.tsx` (en `:188` se quitan
  solo `/campaigns` y `/campaigns/7`; `/suppressions` se queda), `targetSize.test.ts:101` (casilla de
  `CampaignForm`), `views/strictModeLoads.test.tsx:16,46-47` (`listCampaigns`, `getOutreachStatus` y las entradas
  de campañas), `views/Suppressions.test.tsx` (solo si importa algo borrado). Cada caso quitado se nombra en el
  commit.
- `hooks/hooks.test.ts:4,103,113` (objeción 10): **no se borra ningún caso**; prueban `useAbortableRequest`
  (cancelación y `ApiError`) y solo usan `getCampaign(7, signal)` como ejemplo. Se cambia el import y las dos
  llamadas por `getSearch('7', signal)` (`api.ts:273`, firma `(id: string, signal?)`), sin tocar aserciones (el
  `fetch` simulado no mira la URL).

**Test nuevo, completo — `frontend/src/noCampaigns.test.ts`:**
```ts
import { readdirSync, readFileSync, statSync } from 'node:fs'
import { join, resolve } from 'node:path'
import { describe, expect, it } from 'vitest'
import * as api from './api'
import { NAV_LINKS } from './App'

const src = resolve(__dirname)

function sources(dir: string): string[] {
  return readdirSync(dir).flatMap((name) => {
    const path = join(dir, name)
    if (statSync(path).isDirectory()) return sources(path)
    return /\.(ts|tsx)$/.test(name) && name !== 'noCampaigns.test.ts' ? [path] : []
  })
}

describe('Lead Finder no envía campañas', () => {
  it('la navegación no ofrece campañas', () => {
    expect(NAV_LINKS.map((link) => link.to)).not.toContain('/campaigns')
  })

  it('el cliente de la API no tiene llamadas de envío', () => {
    expect(Object.keys(api).filter((name) => /campaign|outreach/i.test(name))).toEqual([])
  })

  it('ningún archivo llama a /outreach ni define rutas de campañas', () => {
    const offenders = sources(src).filter((file) => {
      const text = readFileSync(file, 'utf8')
      return text.includes('/outreach') || text.includes("'/campaigns")
    })
    expect(offenders).toEqual([])
  })
})
```

**Verificación:**
```bash
bash $S/verificar.sh lead-finder-sin-envio-r4 4 --rojo 'W=$PWD; R=$(mktemp -d /home/cesar/ai-worktrees/_rojo-sinenvio.XXXX); trap "git -C $W worktree remove --force $R; rm -rf $R" EXIT; git worktree add -q --detach $R a231d78 && for f in frontend/src/noCampaigns.test.ts; do cp $W/$f $R/$f || exit 7; done && ln -s $W/.venv $R/.venv && ln -s $W/frontend/node_modules $R/frontend/node_modules && cd $R && ~/bin/carga-segura lf-sinenvio-t4 -- bash -c "cd frontend && npx vitest run src/noCampaigns.test.ts"'
bash $S/verificar.sh lead-finder-sin-envio-r4 4 '~/bin/carga-segura lf-sinenvio-t4 -- bash -c "cd frontend && npx vitest run src/noCampaigns.test.ts"'
bash $S/verificar.sh lead-finder-sin-envio-r4 4 '~/bin/carga-segura lf-sinenvio-t4f -- bash -c "cd frontend && npm run lint && npm run typecheck && npm test"'
bash $S/verificar.sh lead-finder-sin-envio-r4 4 'bash -c "! grep -rniE \"listmonk\" frontend/src --include=*.ts --include=*.tsx | grep -v -e \"Baja o rebote en listmonk\" -e \"listmonk:\""'
```
El último comando admite solo la etiqueta histórica (decisión H) y las fuentes `listmonk:*` de filas antiguas en
los tests de supresiones; cualquier otra mención a listmonk en `frontend/src` (p. ej. `LeadDetail.tsx:203`) lo
pone en rojo.

Rojo esperado: falla `noCampaigns.test.ts`. Verde: código 0 en los tres siguientes.

**Aceptación:** la SPA no muestra ni llama nada de campañas; supresiones y retención conservan sus etiquetas.

**Commit:** `feat!(frontend): se retiran las pantallas y llamadas de campañas`

## Tarea 5: compose, Caddy y scripts sin listmonk

**Archivos:**
- `docker-compose.prod.yml`: quitar `LISTMONK_URL` de `x-app` (:50). **El blanqueo `LISTMONK_DB_PASSWORD: ""` y
  `LISTMONK_ADMIN_PASSWORD: ""` (:55-56) se queda** (decisión I), con su comentario reescrito: «el env-file aún
  puede traer las claves de listmonk (su base y su rol se conservan hasta que César decida): se vacían para la
  app». Quitar el servicio `listmonk` (:219-235); actualizar la línea de cabecera `:19` (panel de listmonk); `db-init` pasa a `build: {context: ., dockerfile: deploy/db-init/Dockerfile}`,
  `image: leadfinder-db-init:${APP_REVISION:-local}`, sin variables `LISTMONK_*`; conserva `APP_DB_*`,
  `DB_INIT_ROLES` y su dependencia de `postgres`; quien dependía de `db-init` sigue dependiendo.
- `deploy/db-init/Dockerfile` (nuevo): `FROM` la **misma imagen y etiqueta** que usa el servicio `postgres` de
  `docker-compose.prod.yml` (léela de ahí; no inventes otra), `COPY scripts/db-init.sh /usr/local/bin/db-init.sh`,
  `chmod 0755`, usuario no root como el actual (`10002:10002`), `ENTRYPOINT ["/usr/local/bin/db-init.sh"]`.
- `scripts/db-init.sh` (`git mv scripts/listmonk-init.sh scripts/db-init.sh`): solo el paso 1 (rol y base de la
  app con `ensure_role_and_db` dentro del bloque `if [ "${DB_INIT_ROLES:-true}" = "true" ]; then … fi`); se quitan
  los pasos 2-4 (rol/base de listmonk, `listmonk --install/--upgrade`, `root_url`) y las variables `LISTMONK_*`
  de la cabecera y de los `: "${…:?}"`.
- `docker-compose.dev.yml:20-58`: quitar `LISTMONK_URL` de backend/worker/beat y el servicio `listmonk`; `db-init`
  igual que en producción (misma imagen nueva), o se quita si en desarrollo solo servía a listmonk (decídelo
  leyendo el archivo y dilo en el commit).
- `deploy/coolify/docker-compose.yml`: quitar las variables `OUTREACH_*` (:64-68) y `LISTMONK_URL` (:55), y los
  servicios `listmonk-init` y `listmonk` (:186-242). `deploy/coolify/coolify.env.example:57-62`: quitar el bloque
  de campañas y `LISTMONK_*`.
- `deploy/coolify/supabase-roles.sql`: para instalaciones nuevas, quitar la creación del rol y la base `listmonk`
  y la variable `listmonk_pass`; comentario: «las instalaciones existentes conservan el rol y la base `listmonk`
  hasta que César decida borrarlos».
- Borrar `deploy/listmonk-admin.yml` y `deploy/listmonk/` (Dockerfile).
- `deploy/prueba.env.example:21-25`: quitar las cinco líneas `LISTMONK_*` (ningún compose las interpola ya: el
  blanqueo de `x-app` es un literal vacío). Nunca se lee ni se escribe `deploy/prueba.env`.
- `.dockerignore:1` y `frontend/Dockerfile:26`: comentarios sin listmonk (el contexto es de `Dockerfile.backend`
  y `deploy/db-init/Dockerfile`; el frontend sirve la interfaz y responde 410 a los enlaces viejos).
- **Workflows (decisión J; únicas líneas editables de `.github/workflows/`):**
  - `desplegar.yml:81`: la lista queda `"leadfinder-backend:${APP_REVISION}" "leadfinder-frontend:${APP_REVISION}"
    "leadfinder-db-init:${APP_REVISION}"` (toda imagen con `build:` en el compose de prod; hoy faltaba también el
    frontend, que la imagen Caddy alpine permite revisar con `sh`).
  - `desplegar.yml:82`: quitar `/listmonk/.env` de la lista de rutas (quedan `/app/.env /app/deploy/prueba.env`).
  - `desplegar.yml:95`: comentario «Base, Redis y db-init (rol y base de la app): nada de esto toca el esquema».
  - `desplegar.yml:157`: `logs --tail=100 backend frontend` (sin `listmonk`).
  - `migrar.yml:87`: `leadfinder-listmonk-init` → `leadfinder-db-init`.
  Ninguna otra línea de esos archivos cambia (la reversión automática no se toca: el runbook documenta la manual).
- `frontend/Caddyfile:109-244`: borrar el snippet `(a_listmonk)` y todas las rutas que hacen proxy a
  `listmonk:9000` (incluidos estáticos y el 404 explícito `@lm_cerrado`). En su lugar, **antes** de
  `handle /assets/*` (objeción 3: un `respond` suelto pierde contra el `handle {}` comodín de la SPA por el orden
  de directivas de Caddy):
  ```caddy
  	# Enlaces de correos ya enviados (baja, rastreo, vista web, píxel): el envío se retiró el 1-dic-2026.
  	@envio_retirado path_regexp envio_retirado ^/(subscription|link|campaign)/
  	handle @envio_retirado {
  		respond "El envío de correos de esta herramienta terminó. Esta dirección no recibirá más mensajes." 410
  	}
  ```
  Las cabeceras de seguridad siguen aplicando (`import cabeceras_seguridad` del sitio, `:144`). Actualizar los
  comentarios de cabecera (:1-13), de `(cabeceras_proxy)` (:98) y del log (:151-156) para que no hablen de
  listmonk. **El enmascarado de UUID del log (`:164`) se queda**: los enlaces viejos siguen trayendo el UUID del
  suscriptor (`tests/test_caddy.py:615,620` no cambian).

**Test nuevo, completo — `tests/test_infra_sin_listmonk.py`:**
```python
"""Sin envío no hay listmonk en ningún compose, en Caddy ni en los scripts de despliegue."""

from __future__ import annotations

import re
from pathlib import Path

import pytest
import yaml

ROOT = Path(__file__).resolve().parents[1]
COMPOSES = [
    "docker-compose.yml",
    "docker-compose.dev.yml",
    "docker-compose.prod.yml",
    "deploy/coolify/docker-compose.yml",
]
# Decisión I: la app recibe vacías las claves de listmonk mientras el env-file pueda traerlas.
BLANKED = {"LISTMONK_DB_PASSWORD", "LISTMONK_ADMIN_PASSWORD"}


def _without_blanked(node):
    if isinstance(node, dict):
        return {k: _without_blanked(v) for k, v in node.items() if not (k in BLANKED and v == "")}
    if isinstance(node, list):
        return [_without_blanked(v) for v in node]
    return node


@pytest.mark.parametrize("name", COMPOSES)
def test_no_listmonk_service_or_variable(name):
    doc = yaml.safe_load((ROOT / name).read_text(encoding="utf-8"))
    services = doc.get("services", {})
    assert [s for s in services if "listmonk" in s] == [], name
    dumped = yaml.safe_dump(_without_blanked(doc)).lower()
    assert "listmonk" not in dumped, name
    assert "outreach_" not in dumped, name


def test_prod_app_still_blanks_the_listmonk_secrets():
    prod = yaml.safe_load((ROOT / "docker-compose.prod.yml").read_text(encoding="utf-8"))
    for name in ("backend", "worker", "beat"):
        env = prod["services"][name]["environment"]
        for key in BLANKED:
            assert env.get(key) == "", (name, key)


def _built_images(compose: str) -> set[str]:
    doc = yaml.safe_load((ROOT / compose).read_text(encoding="utf-8"))
    return {s["image"].split(":")[0] for s in doc["services"].values() if "build" in s}


def test_every_built_prod_image_is_checked_for_credentials():
    deploy = (ROOT / ".github" / "workflows" / "desplegar.yml").read_text(encoding="utf-8")
    line = next(ln for ln in deploy.splitlines() if "for imagen in" in ln)
    checked = {m.split(":")[0] for m in re.findall(r'"([^"]+)"', line)}
    built = _built_images("docker-compose.prod.yml")
    assert "leadfinder-db-init" in built
    assert built <= checked, built - checked


def test_workflows_do_not_name_listmonk():
    for name in ("desplegar.yml", "migrar.yml"):
        text = (ROOT / ".github" / "workflows" / name).read_text(encoding="utf-8")
        assert "listmonk" not in text.lower(), name
    migrar = (ROOT / ".github" / "workflows" / "migrar.yml").read_text(encoding="utf-8")
    assert 'docker image inspect "leadfinder-db-init:${APP_REVISION}"' in migrar


def test_removed_files_are_gone():
    for rel in ("deploy/listmonk-admin.yml", "deploy/listmonk/Dockerfile", "scripts/listmonk-init.sh"):
        assert not (ROOT / rel).exists(), rel


def test_db_init_only_creates_the_app_role_and_db():
    script = (ROOT / "scripts" / "db-init.sh").read_text(encoding="utf-8")
    assert "APP_DB_USER" in script and "ensure_role_and_db" in script
    assert 'if [ "${DB_INIT_ROLES:-true}" = "true" ]; then' in script
    assert "listmonk" not in script.lower()
    prod = yaml.safe_load((ROOT / "docker-compose.prod.yml").read_text(encoding="utf-8"))
    init = prod["services"]["db-init"]
    assert init["build"]["dockerfile"] == "deploy/db-init/Dockerfile"
    dockerfile = (ROOT / "deploy" / "db-init" / "Dockerfile").read_text(encoding="utf-8")
    assert "listmonk" not in dockerfile.lower()
    base = re.search(r"^FROM\s+(\S+)", dockerfile, re.M).group(1)
    assert base == prod["services"]["postgres"]["image"]


def test_coolify_env_example_has_no_sending_variables():
    text = (ROOT / "deploy" / "coolify" / "coolify.env.example").read_text(encoding="utf-8")
    assert "LISTMONK_" not in text and "OUTREACH_" not in text


def test_new_supabase_installs_get_no_listmonk_role():
    sql = (ROOT / "deploy" / "coolify" / "supabase-roles.sql").read_text(encoding="utf-8")
    code = "\n".join(line for line in sql.splitlines() if not line.lstrip().startswith("--"))
    assert "listmonk" not in code.lower()


def test_caddy_answers_old_campaign_links_with_410_and_never_proxies_to_listmonk():
    caddy = (ROOT / "frontend" / "Caddyfile").read_text(encoding="utf-8")
    assert "listmonk:9000" not in caddy and "a_listmonk" not in caddy
    assert re.search(
        r"@envio_retirado\s+path_regexp\s+envio_retirado\s+\^/\(subscription\|link\|campaign\)/", caddy
    )
    # Dentro de un handle (un respond suelto pierde contra el handle comodín de la SPA).
    block = re.search(
        r'handle @envio_retirado \{\s*respond "([^"]*)" 410\s*\}', caddy
    )
    assert block, "falta handle @envio_retirado { respond \"…\" 410 }"
    text = block.group(1)
    assert "El envío de correos de esta herramienta terminó" in text
    assert "no recibirá más mensajes" in text
    assert "@" not in text and "responda" not in text.lower()  # no promete un buzón
    assert not re.search(r"^\s*respond @envio_retirado", caddy, re.M)
    start = block.start()
    assert start < caddy.index("handle /assets/*")
    assert start < caddy.index("\n\thandle {")


def test_caddy_keeps_masking_uuids_in_the_access_log():
    caddy = (ROOT / "frontend" / "Caddyfile").read_text(encoding="utf-8")
    assert '"<uuid>"' in caddy
```

**Tests que se borran / cambian (solo quitar lo de listmonk; cada uno en el commit):**
- `tests/test_caddy.py`: se borran `test_listmonk_handles_are_exactly_the_whitelist`,
  `test_public_listmonk_routes_reach_listmonk`, `test_rest_of_listmonk_is_closed_with_explicit_404`,
  `test_dot_segments_route_to_listmonk_only_after_cleaning`,
  `test_every_listmonk_handle_rewrites_to_the_cleaned_match_before_proxying` y los vivos (`docker`)
  `test_live_public_listmonk_routes_reach_listmonk_with_security_headers`,
  `test_live_rest_of_listmonk_is_404_and_never_reaches_it`, `test_live_dot_segments_reach_listmonk_only_cleaned`,
  `test_live_unsafe_listmonk_names_are_404`, `test_live_frontend_works_without_listmonk`,
  con los ayudantes que solo ellos usan (`is_listmonk`). `test_live_listmonk_uuids_are_masked_in_the_log` **no se
  borra**: se cambia solo la ruta pedida a `/subscription/<uuid>/<uuid>` (que ahora responde 410) y la aserción de
  estado, conservando la de enmascarado.
  `test_spa_routes_are_not_swallowed_by_listmonk_rules` y
  `test_compression_only_for_static_files_never_api_or_listmonk`: se quita solo la parte de listmonk.
- `tests/test_compose_prod.py`: conjunto de servicios esperado sin `listmonk` (:44); quitar la aserción de
  `LISTMONK_URL` (:136), el parámetro `deploy/listmonk-admin.yml` (:140), `deploy/listmonk/Dockerfile` de
  `DOCKERFILES` (:161, se agrega `deploy/db-init/Dockerfile`), la parte de listmonk de
  `test_postgres_and_listmonk_secrets_come_from_env_file` (:180-186), y se borra
  `test_listmonk_admin_override_publishes_only_on_loopback` (:194). En
  `test_dev_compose_runs_listmonk_on_loopback_and_skips_totp` (:200) se conserva solo lo de TOTP.
  `ONE_SHOT` sigue exigiendo `db-init` (mensaje: `scripts/db-init.sh`). **Se conservan sin cambios**
  `test_app_services_do_not_receive_superuser_or_listmonk_secrets` (:153-158, decisión I) y
  `test_frontend_does_not_wait_for_listmonk` (:383, sigue verde).
- `tests/test_compose_coolify.py`: conjunto esperado sin `listmonk` ni `listmonk-init` (:48), `ONE_SHOT = set()`
  o lo que corresponda (:21), se borran `test_listmonk_uses_its_own_db` (:145) y
  `test_listmonk_init_has_no_superuser` (:156), y se quita `listmonk-init` de las listas de :202 y :237 y la
  parte de listmonk de :272-281.
- `tests/test_supabase_roles_sql.py`: `LISTMONK_INIT` (:21) pasa a leer `scripts/db-init.sh` (se puede renombrar
  a `DB_INIT`); se borran `test_create_role_listmonk_login`, `test_create_database_listmonk_owner_listmonk`,
  `test_revoke_public_on_listmonk_database`; en :82 la tupla queda `("leadfinder_pass",)`;
  `test_listmonk_init_respects_db_init_roles_flag` se renombra a `test_db_init_respects_db_init_roles_flag`
  (único renombre permitido: el script que prueba cambió de nombre) sin cambiar sus aserciones.

**Verificación:**
```bash
bash $S/verificar.sh lead-finder-sin-envio-r4 5 --rojo 'W=$PWD; R=$(mktemp -d /home/cesar/ai-worktrees/_rojo-sinenvio.XXXX); trap "git -C $W worktree remove --force $R; rm -rf $R" EXIT; git worktree add -q --detach $R ef02262 && for f in tests/test_infra_sin_listmonk.py; do cp $W/$f $R/$f || exit 7; done && ln -s $W/.venv $R/.venv && ln -s $W/frontend/node_modules $R/frontend/node_modules && cd $R && ~/bin/carga-segura lf-sinenvio-t5 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_infra_sin_listmonk.py -m "not e2e and not perf and not docker"'
bash $S/verificar.sh lead-finder-sin-envio-r4 5 '~/bin/carga-segura lf-sinenvio-t5 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_infra_sin_listmonk.py -m "not e2e and not perf and not docker"'
bash $S/verificar.sh lead-finder-sin-envio-r4 5 '~/bin/carga-segura lf-sinenvio-t5 -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_infra_sin_listmonk.py tests/test_compose_prod.py tests/test_compose_coolify.py tests/test_supabase_roles_sql.py tests/test_caddy.py -m "not e2e and not perf and not docker"'
```
Nota: el verde repite primero el comando literal del rojo (sin el envoltorio) y luego el conjunto; el marcador
es el mismo filtro de CI (`ci.yml:36`), no un recorte del constructor. La lista de imágenes de `desplegar.yml:81` queda en una sola línea; el diff de `.github/workflows/`
debe tocar exactamente las 5 líneas autorizadas (lo revisa el arquitecto en `revisar`). Los tests vivos de Caddy (`make test-caddy`, Docker) **no
se pueden correr aquí** (regla de aislamiento): quedan para César antes del merge (`Makefile:18` lo declara
obligatorio); entre ellos `test_live_listmonk_uuids_are_masked_in_the_log` comprueba el 410 real.
Rojo esperado: falla `tests/test_infra_sin_listmonk.py`. Verde: código 0.

**Aceptación:** ningún compose levanta ni nombra listmonk; `db-init` sigue creando el rol de la app; los enlaces
viejos de los correos reciben un 410 con texto, nunca un proxy.

**Commit:** `feat!(despliegue): sin listmonk en compose, Caddy ni scripts; db-init solo para la app`

## Tarea 6: documentación y runbook

**Archivos:**
- Borrar `docs/outreach.md`.
- `README.md`, `docs/architecture.md`, `docs/api.md`, `docs/cli.md`, `docs/configuration.md`, `docs/demo.md`,
  `docs/security.md`, `docs/responsible-use.md`, `docs/deployment.md`, `docs/deployment-coolify.md`,
  `docs/deployment-contabo.md`, `docs/BRIEF.md`, `docs/PENDIENTE-NUBE-2026-10-10.md` y `AGENTS.md:57`: quitar
  campañas, listmonk, `/api/outreach`, `OUTREACH_*`, `LISTMONK_*` y `outreach-clear-warning` (en
  `PENDIENTE-NUBE` y `BRIEF`, documentos históricos, basta una nota «el envío se retiró el 1-dic-2026» en lugar de
  cada mención; en `AGENTS.md:57`, «Lista blanca de listmonk» pasa a «410 de los enlaces de correos viejos»).
  `docs/deployment-contabo.md:112`: `APP_URL` = «URL pública de la aplicación (informativa)». En
  `docs/architecture.md`, sección corta «Envío retirado (1-dic-2026)»: qué se retiró; qué se conserva y **por qué**
  (supresión y no-contactar: derecho del titular que la exportación sigue respetando; barrido `app.dnc.sweep`;
  registro de exportaciones y auditoría); `outreach_campaigns` archivada sin uso; **`outreach_state` en uso**
  (huella de la clave HMAC de supresión, `suppression.check_key`: no se borra nunca sin mover antes la huella).
  `CHANGELOG.md`: entrada nueva (no se reescribe la historia anterior).
- Runbook en los tres `docs/deployment*.md`, sección «Al actualizar a esta versión (sin envío)». **Nombres de
  ruta y variable: el runbook no escribe la ruta HTTP vieja de estado de campañas** (la verificación lo prohíbe);
  comprueba por `outreach_state`. En este orden:
  1. Respaldo de la base de la app **y** de la base `listmonk`.
  2. **Orden con el carril hermano** (`lead-finder-omision-segura`, misma rama): primero sus pasos previos (apagar
     la retención si estaba encendida, «Migrar» 0014 y 0015: el despliegue se detiene si hay migraciones
     pendientes, `desplegar.yml:119-135`); luego los pasos 3-5 de este runbook, todos **con la versión vieja todavía
     corriendo**; luego el despliegue.
  3. Cancelar en la herramienta toda campaña `running`, `paused`, `start_unknown` o programada, y anotar la hora.
  4. **Opcional, decisión de César — limpieza final de listmonk:** con la versión vieja, fijar
     `OUTREACH_REMOTE_CLEANUP_DAYS=1` en el env-file (o en Coolify), recrear worker y beat, y esperar una corrida:
     la tarea trae las bajas y luego borra en listmonk las listas y suscriptores de las campañas canceladas sin
     enviar y de las terminadas hace más de un día. Sin este paso, esos correos quedan en la base `listmonk` sin
     plazo (la limpieza a 30 días se detiene con esta versión).
  5. **Última sincronización completa:** forzar una corrida (`celery -A app.worker call app.outreach.sync_suppressions`
     en el contenedor del worker, o esperar la de 15 minutos) y comprobar, **ambas**:
     - en el log del worker de esa corrida no aparece `outreach_periodic_stage_failed`;
     - en la base de la app, `SELECT value FROM outreach_state WHERE key = 'suppressions_since';` es igual o
       posterior a la hora anotada en el paso 3 (si no, repetir: el pull estaba truncado). Anotar ese valor
       como `MARCA`.
  6. Desplegar. `--remove-orphans` detiene listmonk en Contabo. **En Coolify** comprobar a mano que los
     contenedores `listmonk` y `listmonk-init` quedaron detenidos y eliminados. Los enlaces de baja de correos
     viejos responden 410 con un texto neutro. Errores «Received unregistered task of type
     'app.outreach.push_blocklist'» o `…sync_suppressions` en el worker nuevo son mensajes viejos de la cola: se
     descartan solos y no hay que hacer nada.
  7. **Importar las bajas tardías** (las que llegaron a listmonk entre la corrida del paso 5 y el apagado). Con la
     base `listmonk` conservada, en una transacción de **solo lectura**, sin guardar la salida en disco:
     ```bash
     psql -X -q -At -F $'\t' -v desde="<MARCA menos 1 hora>" "<conexión al rol listmonk o superusuario, base listmonk>" <<'SQL' |
     BEGIN TRANSACTION READ ONLY;
     SELECT s.email, 'unsubscribe' FROM subscribers s
      WHERE s.status = 'blocklisted' AND s.updated_at > :'desde'
     UNION
     SELECT s.email, 'unsubscribe' FROM subscriber_lists sl JOIN subscribers s ON s.id = sl.subscriber_id
      WHERE sl.status = 'unsubscribed' AND sl.updated_at > :'desde'
     UNION
     SELECT s.email, CASE b.type WHEN 'complaint' THEN 'complaint' ELSE 'bounce_hard' END
       FROM bounces b JOIN subscribers s ON s.id = b.subscriber_id
      WHERE b.type IN ('hard', 'complaint') AND b.created_at > :'desde';
     ROLLBACK;
     SQL
     while IFS=$'\t' read -r email reason; do
       jq -nc --arg e "$email" --arg r "$reason" '{email: $e, reason: $r}' |
         curl -sS -o /dev/null -w '%{http_code}\n' -X POST "$APP_URL/api/suppressions" \
           -H "X-API-Token: $API_TOKEN" -H 'Content-Type: application/json' --data-binary @-
     done
     ```
     Cada respuesta debe ser `201` (nueva) o `200` (ya estaba); cualquier otra se repite. `API_TOKEN` se toma del
     gestor de secretos en la sesión, nunca se escribe en el comando ni en un archivo. Sin token de máquina, las
     mismas direcciones se cargan a mano en «Supresiones» como admin. Cada alta queda en `audit_log`
     (`suppression.add`, sin la dirección). Verificar el esquema de listmonk (`\d subscribers`, `\d bounces`) antes
     de correrlo.
  8. **Reversión del primer despliegue (manual):** la automática de `desplegar.yml` no sirve para volver desde
     esta versión (busca `leadfinder-db-init:<anterior>`, que no existe). En el repo de la isla:
     `git checkout --force --detach <revisión anterior>` y
     `APP_REVISION=<revisión anterior> docker compose --env-file "$ISLA_ENV_FILE" -f docker-compose.prod.yml up -d --wait --no-build --remove-orphans`
     (sus imágenes, incluida `leadfinder-listmonk-init:<anterior>`, siguen en local). Funciona solo mientras el
     env-file conserve las variables `LISTMONK_*`.
  9. **Tras un período de estabilización, decisión de César:** borrar del env-file / de Coolify las variables
     `LISTMONK_*` y `OUTREACH_*` (después de eso la reversión del paso 8 ya no arranca).
  10. La base `listmonk` (suscriptores con correos), su rol y su volumen y la tabla `outreach_campaigns` **no se
      borran**: quedan para decisión de César. **`outreach_state` no se borra nunca** (huella de la clave HMAC).

**Verificación:**
```bash
bash $S/verificar.sh lead-finder-sin-envio-r4 6 'bash -c "test ! -e docs/outreach.md && ! grep -rnE \"/api/outreach|outreach-clear-warning|LISTMONK_URL|OUTREACH_FROM_EMAIL|OUTREACH_SENDING\" README.md AGENTS.md docs --include=*.md --exclude-dir=superpowers"'
bash $S/verificar.sh lead-finder-sin-envio-r4 6 'bash -c "grep -q \"Envío retirado\" docs/architecture.md && grep -q \"suppressions_since\" docs/deployment-contabo.md && grep -q \"READ ONLY\" docs/deployment-contabo.md && grep -q \"suppression_key_check\" docs/architecture.md"'
```
Salida esperada: código 0 en ambos. `docs/superpowers/` (specs históricas) y `CHANGELOG.md` no se tocan salvo la
entrada nueva.

**Commit:** `docs: Lead Finder ya no envía campañas; qué se conserva y cómo actualizar`

## Tarea 7: endurecimiento pedido por la crítica de otra casa (solo tests)

Cuatro cambios de **tests**, sin código de producción. Cada test nuevo se copia tal cual (el formateador del
proyecto puede cambiar el formato, nunca una aserción). Cada rojo se corre ANTES de commitear su test.

**7a — `frontend/src/layoutOverflow.test.ts`** (objeción 2; reemplaza la instrucción del R3). Importar `relative`
de `node:path` (`import { join, relative, resolve } from 'node:path'`) y reemplazar las dos líneas del
comentario de e5710a5 y `it('encuentra las vistas', …)` por exactamente:

```ts
  const viewNames = views.map((f) => relative(join(root, 'views'), f)).sort()
  it('las vistas son exactamente las esperadas', () =>
    expect(viewNames).toEqual(
      [
        'Account.tsx', 'Audit.tsx', 'Coverage.tsx', 'DataQuality.tsx', 'ExportLog.tsx', 'Forbidden.tsx',
        'Import.tsx', 'Integrations.tsx', 'LeadDetail.tsx', 'Leads.tsx', 'ListDetail.tsx', 'Lists.tsx',
        'Login.tsx', 'Retention.tsx', 'Search.tsx', 'SearchDetail.tsx', 'Searches.tsx', 'Suppressions.tsx',
        'Users.tsx',
      ].sort(),
    ))
  it('las vistas de campañas no existen', () => {
    for (const gone of ['CampaignDetail.tsx', 'CampaignEdit.tsx', 'Campaigns.tsx']) expect(viewNames).not.toContain(gone)
  })
```

**7b — `frontend/src/noCampaigns.test.ts`** (objeción 6). Importar `relative` de `node:path` y reemplazar el
tercer caso (`it('ningún archivo llama a /outreach…')`) por exactamente estos dos (los dos primeros casos no
cambian):

```ts
  it('ningún archivo nombra campañas ni outreach, en ninguna forma', () => {
    // Única excepción: la lista literal de las vistas borradas, con la que 7a afirma que no existen.
    const allowed: Record<string, RegExp[]> = {
      'layoutOverflow.test.ts': [/\['CampaignDetail\.tsx', 'CampaignEdit\.tsx', 'Campaigns\.tsx'\]/g],
    }
    const offenders = sources(src).flatMap((file) => {
      const rel = relative(src, file)
      let text = readFileSync(file, 'utf8')
      for (const re of allowed[rel] ?? []) text = text.replace(re, '')
      return /campaign|outreach/i.test(text) ? [rel] : []
    })
    expect(offenders).toEqual([])
  })

  it('listmonk solo aparece en la etiqueta histórica de supresiones', () => {
    const allowed: Record<string, RegExp[]> = {
      'labels.ts': [/startsWith\('listmonk'\)/g, /Baja o rebote en listmonk/g],
      'labels.test.ts': [/'listmonk:unsubscribe'/g, /Baja o rebote en listmonk/g],
      'views/Suppressions.test.tsx': [/'listmonk:unsubscribe'/g, /Baja o rebote en listmonk/g],
    }
    const offenders = sources(src).flatMap((file) => {
      const rel = relative(src, file)
      let text = readFileSync(file, 'utf8')
      for (const re of allowed[rel] ?? []) text = text.replace(re, '')
      return /listmonk/i.test(text) ? [rel] : []
    })
    expect(offenders).toEqual([])
  })
```

**7c — `tests/test_infra_sin_listmonk.py`** (objeción 4). Agregar al final, tal cual (usa `route` del simulador de
enrutado de `tests/test_caddy.py`, que ya existe en `tests/test_caddy.py:188`):

```python
# Objeción de la crítica del r4: el 410 se prueba con el enrutado simulado de test_caddy.py, no solo por texto.
@pytest.mark.parametrize("path", ["/subscription/abc", "/link/abc/def", "/campaign/abc/view"])
def test_caddy_routes_old_campaign_links_to_the_410_handle(path):
    from test_caddy import route

    handle = route(path)
    assert handle.args == ["@envio_retirado"], path
    assert [d.args[-1] for d in handle.children if d.name == "respond"] == ["410"]
    assert not [d for d in handle.walk() if d.name == "reverse_proxy"]


@pytest.mark.parametrize("path", ["/", "/leads", "/campaigns", "/subscriptions", "/linkedin", "/api/health"])
def test_caddy_does_not_send_other_paths_to_the_410_handle(path):
    from test_caddy import route

    assert route(path).args != ["@envio_retirado"], path
```

**7d — `tests/test_docs_sin_envio.py`** (archivo nuevo, objección 7):

```python
"""La documentación operativa no describe envío: listmonk y OUTREACH_* solo en la migración y en lo conservado."""

from __future__ import annotations

import re
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
# Las variables van en mayúsculas a propósito: las tablas `outreach_campaigns` y `outreach_state` se conservan.
MENTION = re.compile(r"(?i:listmonk)|LISTMONK_|OUTREACH_|/api/outreach|outreach-clear-warning")
# Secciones que pueden nombrar el envío: la migración a la versión sin envío y el resumen del retiro.
ALLOWED_SECTIONS = ("## Al actualizar a esta versión (sin envío)", "## Envío retirado")
# Fuera de esas secciones solo se admite decir que la base y el rol de listmonk se conservan hasta que César
# decida (decisión del dueño), o que el compose vacía las dos claves de listmonk (decisión I).
ALLOWED_LINE = re.compile(r"hasta que César decida|vacía `LISTMONK_DB_PASSWORD` y `LISTMONK_ADMIN_PASSWORD`")
# Documentos históricos: llevan en las primeras líneas el aviso de que sus menciones son históricas.
HISTORIC_BANNER = "las menciones a campañas, listmonk y outreach de este documento son históricas"


def _docs() -> list[Path]:
    docs = sorted(p for p in (ROOT / "docs").glob("*.md"))
    return [ROOT / "README.md", ROOT / "AGENTS.md", *docs]


def _offenders(path: Path) -> list[str]:
    lines = path.read_text(encoding="utf-8").splitlines()
    if any(HISTORIC_BANNER in line for line in lines[:5]):
        return []
    out, section = [], ""
    for number, line in enumerate(lines, 1):
        if line.startswith("## "):
            section = line.strip()
        if not MENTION.search(line):
            continue
        if section.startswith(ALLOWED_SECTIONS) or ALLOWED_LINE.search(line):
            continue
        out.append(f"{path.relative_to(ROOT)}:{number}")
    return out


def test_docs_only_name_sending_in_the_migration_or_what_is_kept():
    offenders = [o for path in _docs() if path.exists() for o in _offenders(path)]
    assert offenders == []


def test_the_outreach_guide_is_gone_and_the_runbooks_have_the_migration():
    assert not (ROOT / "docs" / "outreach.md").exists()
    for name in ("deployment.md", "deployment-coolify.md", "deployment-contabo.md"):
        text = (ROOT / "docs" / name).read_text(encoding="utf-8")
        assert "## Al actualizar a esta versión (sin envío)" in text, name
    assert "## Envío retirado" in (ROOT / "docs" / "architecture.md").read_text(encoding="utf-8")
```

**Rojos** (cada uno contra el código de antes de la tarea original, en un worktree desechable; el árbol del carril
no cambia). Salidas esperadas, ensayadas por el arquitecto el 4-dic-2026:
- 7a: `exit=1`, falla solo `las vistas son exactamente las esperadas` (1 failed, 42 passed): el archivo
  `Tmp.tsx` existe solo mientras corre el comando y el `trap` lo borra.
- 7b: `exit=1`, fallan los 4 casos de `noCampaigns.test.ts` en `a231d78`.
- 7c: `exit=1` en `ef02262`, con los 3 casos de `test_caddy_routes_old_campaign_links_to_the_410_handle` entre los
  que fallan.
- 7d: `exit=1` en `ed4f5ba`, fallan los 2 casos.

```bash
bash $S/verificar.sh lead-finder-sin-envio-r4 7 --rojo 'trap "rm -f frontend/src/views/Tmp.tsx" EXIT; touch frontend/src/views/Tmp.tsx && ~/bin/carga-segura lf-sinenvio-t7a -- bash -c "cd frontend && npx vitest run src/layoutOverflow.test.ts"'
bash $S/verificar.sh lead-finder-sin-envio-r4 7 --rojo 'W=$PWD; R=$(mktemp -d /home/cesar/ai-worktrees/_rojo-sinenvio.XXXX); trap "git -C $W worktree remove --force $R; rm -rf $R" EXIT; git worktree add -q --detach $R a231d78 && for f in frontend/src/noCampaigns.test.ts; do cp $W/$f $R/$f || exit 7; done && ln -s $W/.venv $R/.venv && ln -s $W/frontend/node_modules $R/frontend/node_modules && cd $R && ~/bin/carga-segura lf-sinenvio-t7b -- bash -c "cd frontend && npx vitest run src/noCampaigns.test.ts"'
bash $S/verificar.sh lead-finder-sin-envio-r4 7 --rojo 'W=$PWD; R=$(mktemp -d /home/cesar/ai-worktrees/_rojo-sinenvio.XXXX); trap "git -C $W worktree remove --force $R; rm -rf $R" EXIT; git worktree add -q --detach $R ef02262 && for f in tests/test_infra_sin_listmonk.py; do cp $W/$f $R/$f || exit 7; done && ln -s $W/.venv $R/.venv && ln -s $W/frontend/node_modules $R/frontend/node_modules && cd $R && ~/bin/carga-segura lf-sinenvio-t7c -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_infra_sin_listmonk.py -m "not e2e and not perf and not docker"'
bash $S/verificar.sh lead-finder-sin-envio-r4 7 --rojo 'W=$PWD; R=$(mktemp -d /home/cesar/ai-worktrees/_rojo-sinenvio.XXXX); trap "git -C $W worktree remove --force $R; rm -rf $R" EXIT; git worktree add -q --detach $R ed4f5ba && for f in tests/test_docs_sin_envio.py; do cp $W/$f $R/$f || exit 7; done && ln -s $W/.venv $R/.venv && ln -s $W/frontend/node_modules $R/frontend/node_modules && cd $R && ~/bin/carga-segura lf-sinenvio-t7d -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_docs_sin_envio.py -m "not e2e and not perf and not docker"'
```

**Verdes** (salida esperada: `exit=0` en los tres; `test -z` confirma que el `Tmp.tsx` del rojo no quedó):

```bash
bash $S/verificar.sh lead-finder-sin-envio-r4 7 '~/bin/carga-segura lf-sinenvio-t7f -- bash -c "test ! -e frontend/src/views/Tmp.tsx && cd frontend && npx vitest run src/layoutOverflow.test.ts src/noCampaigns.test.ts && npm run lint && npm run typecheck"'
bash $S/verificar.sh lead-finder-sin-envio-r4 7 '~/bin/carga-segura lf-sinenvio-t7p -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore tests/test_infra_sin_listmonk.py tests/test_docs_sin_envio.py tests/test_caddy.py -m "not e2e and not perf and not docker"'
bash $S/verificar.sh lead-finder-sin-envio-r4 7 '~/bin/carga-segura lf-sinenvio-t7r -- .venv/bin/python -m ruff format --check tests/test_infra_sin_listmonk.py tests/test_docs_sin_envio.py'
```

**Commits** (uno por cambio; el archivo nuevo de 7d se agrega antes con `git add tests/test_docs_sin_envio.py`):
- `git -c core.fsmonitor=false commit --only -m "test(sin-envio): las vistas son un conjunto exacto y sin campañas" -- frontend/src/layoutOverflow.test.ts`
- `git -c core.fsmonitor=false commit --only -m "test(sin-envio): el frontend no nombra campañas ni outreach; listmonk solo en la etiqueta histórica" -- frontend/src/noCampaigns.test.ts`
- `git -c core.fsmonitor=false commit --only -m "test(sin-envio): los enlaces viejos llegan al handle 410 según el enrutado simulado de Caddy" -- tests/test_infra_sin_listmonk.py`
- `git -c core.fsmonitor=false commit --only -m "test(sin-envio): la documentación solo nombra el envío en la migración y en lo conservado" -- tests/test_docs_sin_envio.py`

**Aceptación:** los cuatro tests pasan en el código actual y fallan en el de antes de su tarea; no cambia ningún
archivo de producción.

## Tarea 8: cierre

```bash
bash $S/verificar.sh lead-finder-sin-envio-r4 8 '~/bin/carga-segura lf-sinenvio-suite -- .venv/bin/python -m pytest -q -p no:cacheprovider -W ignore -m "not e2e and not perf and not docker"'
bash $S/verificar.sh lead-finder-sin-envio-r4 8 '~/bin/carga-segura lf-sinenvio-ruff -- .venv/bin/python -m ruff check backend tests scripts'
bash $S/verificar.sh lead-finder-sin-envio-r4 8 '~/bin/carga-segura lf-sinenvio-fmt -- .venv/bin/python -m ruff format --check backend tests scripts'
bash $S/verificar.sh lead-finder-sin-envio-r4 8 '~/bin/carga-segura lf-sinenvio-env -- .venv/bin/python scripts/gen_env_example.py --check .env.example'
bash $S/verificar.sh lead-finder-sin-envio-r4 8 '~/bin/carga-segura lf-sinenvio-front -- bash -c "cd frontend && npm run lint && npm run typecheck && npm test"'
bash $S/verificar.sh lead-finder-sin-envio-r4 8 '~/bin/carga-segura lf-sinenvio-fuzz -- red-team-fuzzer .'
bash $S/verificar.sh lead-finder-sin-envio-r4 8 '~/bin/carga-segura lf-sinenvio-upd -- universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh lead-finder-sin-envio-r4 8 'bash -c "! grep -nE \"CARGA_(MAX|MIN)_[A-Z_]*=[0-9]\" .superpowers/minimax/lead-finder-sin-envio-r4/verificacion.txt"'
bash $S/verificar.sh lead-finder-sin-envio-r4 8 'bash -c "! git log origin/bugfix/coolify-supabase-integracion..HEAD --format=%B%an%ae | grep -iE \"co-authored-by|generated with|signed-off-by|claude|anthropic|minimax|codex|copilot|gemini\""'
bash $S/verificar.sh lead-finder-sin-envio-r4 8 'bash -c "test -z \"$(git status --short)\""'
```

- Todos deben salir 0. Un hallazgo alto de `red-team-fuzzer` o `universal-pattern-detector` se corrige; no se
  silencia.
- Si `verificacion.txt` no está en esa ruta, `bloqueo.md` (regla 11): no se cambia ningún comando.
- Las Tareas 2 a 6 no agregan commits en el r4 (su código ya está en `d66018a`…`e5710a5`); el r4 agrega solo los
  cuatro commits de tests de la Tarea 7. Sin push ni PR.

**Aceptación global:**
1. No existe ruta, tarea, entrada de beat, comando, variable, módulo, servicio de compose ni ruta de Caddy de envío.
   **Excepción declarada (decisión I):** `LISTMONK_DB_PASSWORD` y `LISTMONK_ADMIN_PASSWORD` siguen nombradas en
   `docker-compose.prod.yml` y `deploy/coolify/docker-compose.yml`, siempre con valor `""`, para que la app las
   reciba vacías si el env-file de una instalación anterior aún las trae. `test_no_listmonk_service_or_variable`
   solo las descuenta si valen exactamente `""`; con cualquier otro valor falla.
2. Suprimir, marcar no-contactar y levantar una baja funcionan solo en local; el barrido `app.dnc.sweep` corre
   cada 15 minutos; la exportación sigue excluyendo suprimidos y no-contactar.
3. Las tablas `outreach_campaigns` y `outreach_state` y la base `listmonk` siguen intactas; `outreach_state` sigue
   en uso por la huella de la clave; no hay migración nueva.
4. Los únicos tests borrados, movidos o editados son los enumerados (en el r4: los cuatro de la Tarea 7).
5. Los enlaces viejos responden 410 desde un `handle`; el log sigue enmascarando UUID; la app sigue recibiendo
   vacías las claves de listmonk; toda imagen construida en prod pasa por la revisión de credenciales.

## Fuera de alcance

- Borrar la tabla `outreach_campaigns`, la base `listmonk`, su rol o su volumen (`DROP`). `outreach_state` no se
  borra nunca (huella de la clave HMAC).
- Editar o borrar migraciones antiguas.
- Cualquier otro canal de contacto (WhatsApp, SMS, teléfono) o un reemplazo del envío.
- Retención y regla de dato personal: ya están en `lead-finder-omision-segura`.
- Push, PR, merge, despliegue, `make test-caddy` y los e2e (necesitan Docker o el stack).
- Cualquier línea de `.github/workflows/` fuera de las 5 de la decisión J; la reversión automática de
  `desplegar.yml` (queda la manual del runbook).
- La skill del arquitecto y cualquier archivo fuera de este worktree.

**Decisiones para César (antes del merge):**
- `DROP` de `outreach_campaigns` y de la base, el rol y el volumen de `listmonk` (contienen correos de
  destinatarios y la base de licitud de cada campaña). **`outreach_state` no entra en ninguna propuesta de
  `DROP`**: guarda la huella de la clave HMAC de supresión.
- **Se detiene la limpieza a 30 días de listmonk** (`OUTREACH_REMOTE_CLEANUP_DAYS`, `campaigns.cleanup_due`): desde
  esta versión nadie borra las listas y suscriptores de campañas terminadas; quedan en la base `listmonk` sin plazo y
  fuera de la retención (Ley 21.719, minimización). Propuesta: la limpieza final con la versión vieja antes del
  despliegue (runbook, paso 4, opcional) y un plazo para el `DROP` de la base `listmonk`.
- Si el texto del 410 de los enlaces viejos debe incluir un canal de contacto (hoy: texto neutro, sin buzón ni
  contacto); si prefiere mantener listmonk solo para bajas durante un tiempo, este carril cambia.
- Cuándo borrar las variables `LISTMONK_*` y `OUTREACH_*` del env-file (tras el período de estabilización; antes
  de eso la reversión manual funciona) y, después del `DROP` del rol `listmonk`, quitar el blanqueo de `x-app`.
- Correr `make test-caddy` (Docker) antes del merge: los tests vivos de Caddy no se pueden correr en este carril.
- La última sincronización y la importación de bajas tardías son manuales (runbook, pasos 5 y 7).

## Crítica de otra casa (agy sin sesión, 4-dic)

Gemini (agy) sin sesión, Copilot sin cuota y DeepSeek frenado por un falso secreto en el contexto citado. Por la
excepción de Brain del 4-dic-2026 (relevada por el coordinador), crítica de **Codex** y sellado con
`ARQ_CRITICA_PLAN=0`. Sus siete objeciones se incorporaron antes de sellar:
1. Rojos imposibles en `HEAD`: se corren en un worktree desechable sobre el commit anterior a cada tarea (nota R4).
2. `layoutOverflow.test.ts`: ahora es la Tarea 7a, con su rojo, verde y commit.
3. Marcador en todos los `pytest`; el verde de la Tarea 5 repite el comando del rojo.
4. 410 de Caddy: Tarea 7c, con el enrutado simulado de `tests/test_caddy.py` y rutas que no deben coincidir.
5. Claves de listmonk en Coolify: es la decisión I (vacías a propósito). Se declara como excepción en la
   aceptación global; el test solo las descuenta si valen `""`.
6. Frontend: Tarea 7b, cualquier mención de campaign/outreach y listmonk solo en una lista exacta.
7. Documentación: Tarea 7d, todos los documentos operativos con lista permitida por sección.
La revisión del constructor la hace otra casa que no sea Codex.

Veredicto literal de Codex:

```
Objeciones concretas:

- `plan.md:3-20,600-602,811-816,899-902,1130-1138`: los rojos no pueden fallar en el `HEAD` indicado. `backend/app/services/dnc.py:284-300`, `frontend/src/noCampaigns.test.ts:17-32` y `tests/test_infra_sin_listmonk.py:30-126` ya contienen la implementación y los tests. Además, los commits `d66018a`, `a231d78`, `ef02262` y `ed4f5ba` ya están en la historia. Corrección: fijar una base preimplementación, o especificar para cada rojo los `git show` y restauraciones exactas, en el mismo comando y con limpieza garantizada.

- `plan.md:16-19` exige modificar `frontend/src/layoutOverflow.test.ts`, pero la Tarea 4 (`plan.md:835-912`) no lo incluye en archivos, rojo, verde ni commit. Ese archivo conserva el umbral `> 18` en `frontend/src/layoutOverflow.test.ts:53-57`. Corrección: incluir el test del conjunto exacto en la Tarea 4 y verificarlo y commitearlo, o separarlo en una tarea explícita.

- `plan.md:20,112,600-602,811-816,1130-1131`: varios comandos `pytest` no llevan `-m "not e2e and not perf and not docker"`, lo que contradice la regla global de aislamiento. Además, la Tarea 5 no repite en verde el mismo comando literal que en rojo. Corrección: añadir el marcador a todos los `pytest` y ejecutar primero el mismo comando exacto en rojo y en verde.

- `plan.md` Tarea 5, test nuevo (`tests/test_infra_sin_listmonk.py:104-126`): la aceptación del 410 solo inspecciona texto con regex. No prueba que Caddy seleccione el `handle` ni que responda 410, y los tests vivos están excluidos (`plan.md:1135-1137`). Corrección: añadir una prueba estática con el parser existente de `tests/test_caddy.py` que resuelva `/subscription/...`, `/link/...` y `/campaign/...` al `handle` 410, más una prueba de ruta no coincidente.

- `deploy/coolify/docker-compose.yml:69-73`: conserva `LISTMONK_DB_PASSWORD` y `LISTMONK_ADMIN_PASSWORD`. El test del plan las elimina artificialmente mediante `_without_blanked`, así que puede pasar aunque el compose siga nombrando listmonk. Eso contradice `plan.md:1140-1141` y la aceptación global. Corrección: quitarlas también de Coolify, o declarar esa excepción y ajustar la aceptación.

- `plan.md:887-905`: el test frontend solo detecta `'/campaigns` y `/outreach`. No detecta dobles comillas, backticks, concatenaciones ni otras referencias indirectas, y el grep permite cualquier línea que contenga `listmonk:`. Corrección: escanear todas las formas de literales y rutas, y permitir solo una lista exacta de archivos y cadenas históricas de supresión.

- `plan.md:1224-1230`: la verificación documental solo prohíbe cinco nombres concretos. Solo comprueba presencia en `docs/architecture.md` y `docs/deployment-contabo.md`, así que podría quedar configuración operativa de `OUTREACH_*` o `LISTMONK_*`, o instrucciones de envío, en los otros documentos. Corrección: verificar los tres runbooks y usar una allowlist explícita para las referencias históricas y la migración única.

CRITICA: OBJECIONES
```

PLAN_LISTO
