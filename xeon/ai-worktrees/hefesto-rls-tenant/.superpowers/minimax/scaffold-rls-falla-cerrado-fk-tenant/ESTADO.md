# ESTADO scaffold-rls-falla-cerrado-fk-tenant — pausa 6-dic (orden de dev-8e/César, hasta el jueves)

- Rama `fix/rls-falla-cerrado-fk-tenant`, worktree `~/ai-worktrees/hefesto-rls-tenant`. Sin push ni PR.
- T1 commiteada: `86f6a587`. Su rojo remoto (CI de GitHub) está pendiente, porque no hubo push.
- T2 implementada en el árbol de trabajo, **sin commit**. Archivos modificados: los dos emisores, el test del emisor, `ModulosPortablesTest` (MM), los 6 dorados y `manifest.json`.
- `verificacion.txt`:
  - **Bloque abierto:** `phpstan analyse` quedó con `inicio` y sin `fin`. Detuve el constructor por PID (pausa) mientras corría phpstan → hace falta una r2.
  - **Rojo de T2 no válido:** salió con `exit=0` («el rojo no falla por el defecto esperado»). Pest dio «4 failed, 1 warning» en vez de «4 failed, 1 passed»: el test «sigue siendo simple» terminó en *warning*. Hay que averiguar la causa del warning (¿índice `$ir['entities'][1]`? ¿test sin aserción?) antes de la r2, y corregir el regex o el test en el plan r2.
  - Verde Pest de T2: `exit=0`. diff y cmp de los dorados: `exit=0`.
- **Ampliación pedida por dev-8e (pivotes belongsToMany):** va en una rN aparte de este slug, todavía sin escribir. Acordado con dev-5e:
  - la columna del pivote es `$esquema->claveTenant`, NOT NULL, con el tipo de la clave de tenant de los padres (`ErrorDeEmision` si difieren);
  - solo en pivotes con al menos un extremo aislado;
  - FK compuesta `{pivote}_{fk}_tenant_foreign` hacia cada extremo aislado;
  - RLS ENABLE+FORCE con `hefesto_tenant_actual()` en USING y WITH CHECK;
  - test PG que inserte un pivote que cruce tenants y vea el rechazo.
  
  Mi PR entra primero y después el emisores-datos de dev-5e (PivoteDeTenant rellena la columna en `creating`). En 0b4644e4 ningún test hace attach() ni sync() sobre pivotes del importador; hay que re-verificarlo en la cabeza antes del merge. Hay que avisar a dev-5e cuando esto entre en develop.
- Retomar: escribir la r2 (bloque phpstan, causa del warning, más la rN de pivotes o una r3), sellarla con `ARQ_CRITICA_PLAN=0` si no cambia el diseño, y construir con `/home/cesar/Dev/reports/personal/herramientas/sonnet-construye.sh`.

**Actualización (pausa, ajuste de dev-8e):** la r2 `scaffold-rls-falla-cerrado-fk-tenant-r2` está sellada sobre la base `86f6a587`. Cierra la T2 heredada y añade la T3 de pivotes. Está registrada en `~/Dev/reports/planes-para-minimax.md`.

**Actualización 2:** la r3 (`scaffold-rls-falla-cerrado-fk-tenant-r3`, sellada sobre la base `86f6a587`) reemplaza a la r2: incorpora las 3 objeciones de Copilot-2. Construir la r3, no la r2.
