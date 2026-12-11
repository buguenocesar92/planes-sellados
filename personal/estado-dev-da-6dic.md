# Estado dev-da (carril hefesto-scaffold) — pausa 6-dic, se retoma el 10-dic

## Cerrado y listo

- **PR #248** `fix/controller-base-authorizes`. El Controller base ahora trae `AuthorizesRequests` y `ValidatesRequests`.
  - Cabeza `141c1f22`. CI 13 de 13 en verde. Opus: REVISION: APROBADO. El hito ya se le envió a dev-8e.
  - **Fusionado en develop** (`0b4644e4`, 6-dic). Lo propaga dev-c9.
  - Worktree: `~/ai-worktrees/hefesto-controller-authorizes`. Slug: `scaffold-controller-authorizes`.
  - Pendiente para las apps: `authorizeResource()` sigue dando 500, porque el Controller no tiene `middleware()`. Se resuelve con `HasMiddleware` o con `->can()` en la ruta.

## En espera (sensible: espera a Codex, 10-dic)

- **PR #237** `feature/comun-tenant-update-masivo` (borrador). Las escrituras masivas no cruzan tenants.
  - CI 13 de 13 en verde en `974b2d3`. Le falta la revisión de otra casa.
  - El pedido de revisión ya está escrito: `~/ai-worktrees/hefesto-comun-tenant-masivo/.superpowers/minimax/revision-codex-237/plan.md`.
  - Ojo: el script `revision-codex-gen.sh` marca un «CAMBIOS» falso cuando Codex falla. Hay que leer la salida real.
- **caja-anular-misma-caja.**
  - Plan sellado en `~/ai-worktrees/hefesto-caja-anular-misma-caja`. Las tareas están en el scratchpad `tareas-caam.json`: hay que reconstruirlas desde el plan si el scratchpad se borró.
  - Nada construido. Va antes de cualquier release del scaffold que lleve caja.
- **PR #183** (R9 multicourier). Trae migraciones, así que es zona sensible.
  - Estado `CLEAN`, CI en verde, al día con develop. Falta la revisión de Codex.
- **PR #166** (red-segura, anti-SSRF). Es sensible. Va 645 commits detrás de develop y no tiene CI.
- **PR #203** (catálogo de servicios). Otra sesión lo estaba trabajando a las 16:56 UTC, así que no lo toqué.
  - Está `DIRTY` y falla `PanelCatalogoEstaticoTest > el candado de…`.
- **#202**: ya fusionado.

## Aislamiento entre tenants (FK cruzadas y app_tenant_id con NULL). Espera, salvo que alguna app salga antes

- **Hallazgo de dev-c9:**
  - Las FK simples dejan apuntar a una fila de otro tenant, porque la RLS no se aplica a las FK.
  - `app_tenant_id()` devuelve NULL cuando no hay contexto.
- **Barrido de las 27 apps:** `~/Dev/reports/personal/barrido-rls-fk-hefesto-apps-20261206.md`. La lista que vale es la de la sección «Corrección».
  - NULL sin contexto: imprenta, panel-operacion-cliente y psicologia.
  - FK simples: unas 24 apps. Falta filtrar las que apuntan a un padre con `tenant_id`.
- **Scaffold.** Solo el importador emite RLS: `generador/Importador/Emisor/MigracionPortableEmitter.php`.
  - En `archivo()`, líneas ~270-312, la política es `USING (clave::text = current_setting('app.tenant_id', true))`. Sin contexto, `current_setting` da NULL, así que filtra pero no falla cerrado. Tampoco tiene `WITH CHECK`.
  - `claveForanea()` (líneas ~96-130) y los pivotes emiten FK simples con `->constrained()`.
  - Los módulos de `presets/modulos/*` no tienen RLS. El spec V6 (`docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md:432`) planea `nucleo-comun-rls` con `hefesto.tenant_id`. Choca con `app.tenant_id` del emisor: hay que elegir uno.
  - El único test con RLS real es `tests/Generador/ModulosPortablesTest.php:104-159`. Corre en pgsql solo si existe `PORTABILIDAD_PGSQL_HOST`.
- **Siguiente paso.** Escribir el plan:
  1. Una función o expresión que falle cerrado (RAISE cuando no hay contexto) y `WITH CHECK` en la política.
  2. `UNIQUE (tenant_id, id)` en la tabla padre aislada y FK compuesta `(tenant_id, x_id) → (tenant_id, id)` en la hija, también en los pivotes.
  3. Tests en pgsql: un pedido con un cliente de otro tenant lo rechaza la base, y sin contexto se lanza una excepción.

  Al sellar, `ARQ_CRITICOS=copilot,deepseek,opus`. Construye Codex y revisa Opus.

## Cola el 10-dic (orden de dev-8e)

1. Aislamiento entre tenants: el scaffold y el generador, luego la propagación a las apps.
2. Motor declarativo (Oleada 2 G). CAS está cancelado; el motor no. Hay que verificar el runtime Tauri/SQLite y correr los E2E de scaffold-import contra 2 o 3 `hefesto-app-*`. Al sellar, `ARQ_CRITICOS=copilot,deepseek,opus`.
   - #159 y #160 (preset Astro y su CI) quedan en espera, sin cerrar. Van 655 commits detrás de develop: probablemente convenga rehacerlos.
3. Docblocks menores: `Outbox::alRecibir` (`callable(MensajeOutbox): void`) y el docblock de `cobrar`.

## Procesos

No queda ningún constructor, crítico, revisor ni vigilante de este carril corriendo.

## Pausa 6-dic tarde (orden de dev-8e/César, hasta el jueves)

Constructores detenidos por PID. Cada slug tiene su `ESTADO.md`:
- `~/ai-worktrees/hefesto-i141-module-add/.superpowers/minimax/i141-fix-module-add-atomico/ESTADO.md`: commit `2a5f7f88`, un bloque abierto → r2.
- `~/ai-worktrees/hefesto-rls-tenant/.superpowers/minimax/scaffold-rls-falla-cerrado-fk-tenant/ESTADO.md`: T1 `86f6a587`, T2 sin commit, bloque phpstan abierto, rojo T2 con warning → r2, más la rN de pivotes acordada con dev-5e.
- `~/ai-worktrees/hefesto-i141-importer-py/.superpowers/minimax/i141-fix-importer-py-r2/ESTADO.md`: T1 `a1d8e040`, r2 sellada y sin empezar.
- `~/ai-worktrees/hefesto-i141-llm/.superpowers/minimax/i141-fix-llm-privacidad/ESTADO.md`: sellado, sin construir.
- Herramientas persistidas: `~/Dev/reports/personal/herramientas/{copilot2.sh,sonnet-construye.sh}`.
- Siguen pendientes, en este orden: motor declarativo (G) y la cola de Codex del 10-dic (#237, caja-anular, #183, #166).
