# hefesto-registro — cierre 6-dic-2026

Repo: Hefesto-spa/hefesto-registro (privado)
Estado inicial: `main` = `3c49ec2` (release #10), `develop` = `ed3a61d`, sin commits de `develop` pendientes de `main`. Único PR abierto: **#6** «0020: vistas del portal filtradas por tenant y prospecto» (`bugfix/claude-auditoria-rls-r2` → `develop`), en **borrador**, `MERGEABLE`, con la CI en verde (`Migraciones y tests bats contra Postgres 17`: success).
Qué hice: verifiqué el estado y las condiciones de despliegue del #6 contra el plan sellado (`/home/cesar/ai-worktrees/hefesto-registro-auditoria-rls-r2/.superpowers/minimax/auditoria-rls-r2/plan.md`) y contra `hefesto-portal`. **No lo mergeé** y dejé un comentario en el PR con los bloqueos. No cambié nada en el repo.
PR: #6 https://github.com/Hefesto-spa/hefesto-registro/pull/6 (sigue en borrador)   Merge develop: —   Release main: —
CI: #6 en verde. `main` sin cambios.
Producción: el CD (`desplegar.yml`) es solo `workflow_dispatch`, en el runner `isla-control`, y **no aplica migraciones**: `bin/migrar` se corre a mano. No se lanzó ningún despliegue.
Qué quedó a medias (#6, bloqueado por decisiones y por otro repo):
1. **Orden de despliegue que exige el plan**: primero el portal fija `app.prospect_uuid` y mueve su panel a otra credencial, y recién después se migra 0020. Hoy no se cumple: en `hefesto-portal` (`develop` = `main` = `8ff07e3`), `PgRegistryReader` no fija `app.prospect_uuid` (la rama de prospecto de `oneTimeCharges` y `prospectPayments` corren sin contexto) y `tenantsParaPanel` (`TenantsDelRegistro`) sigue leyendo con `portal_reader`. Con 0020 aplicada, el Estudio y el panel de tenants quedarían vacíos.
2. **Decisión de César**: credencial del panel de staff que lista todos los tenants (`ops_reader` o un login nuevo `portal_panel_reader`).
3. **Datos por completar** en el cuerpo del PR (`[COMPLETAR]`): si hay clientes reales en el registro de producción y si el panel `TenantsDelRegistro` se usa.
- `feature/registro-tls` (worktree `/home/cesar/ai-worktrees/hefesto-registro-tls`, **sin publicar**): solo 3 commits de tests en rojo (`5db662a`, `1882742`, `e009dc5`), sin implementación, y en el orden del plan va después de 0020, 0021 y 0022. No está firme: no se publicó.
- `bugfix/strix-hefesto-registro-2026-10-20` (remoto) solo trae `f73bc2a` «chore: publica cambios locales pendientes» (quita el salto de línea final del `.gitignore`). Es ruido y no se integró.

## Fixture de `hefesto-bundle`
- `tests/n8n/fixtures/hefesto-registro/ORIGEN` (en `develop` y en `main` del bundle) = `Hefesto-spa/hefesto-registro@8b69ea366c4180949f081d03fa8b0baf9db38d31`.
- Entre `8b69ea3` y el `main` actual (`3c49ec2`), `git diff --stat 8b69ea3 origin/main -- bin migraciones` está **vacío**: los cambios (4 archivos) son de CI y del README. **El fixture sigue alineado y no hay que re-fijar nada.**
- **Cuando entre el #6**: cambia `migraciones/` (nueva `0020_aislamiento_portal_por_tenant.sql`). Hay que re-fijar el fixture al commit de merge del #6 en `main` y ajustar `tests/n8n/88_cobros_unicos_i.bats` y `93_estudio_cobro_i1.bats`, que leen `v_portal_one_time_charges` y `v_portal_prospect_payments` sin contexto y darían cero filas.
- Los checks del bundle que clonan este repo (E2E n8n y Fixture) siguen rojos **por la credencial**: falta un fine-grained PAT con `Hefesto-spa` como dueña del recurso en el secret `REGISTRO_READ_TOKEN` del environment `e2e-n8n`. Requiere acción humana; no se forzó.

---

## Cierre de PRs en borrador, 6-dic-2026 (tarde)

Repo: Hefesto-spa/hefesto-registro
Estado inicial: #6 en borrador, CI verde, `MERGEABLE`.
Qué hice: **#6 → (a)**, marcado listo y mergeado a `develop` (`d933273`); release #11 (`develop` → `main`) con CI verde y mergeado (`7aecf20`).
PR: #6 https://github.com/Hefesto-spa/hefesto-registro/pull/6   Merge develop: d933273   Release main: 7aecf20 (#11)
CI: «Migraciones y tests bats contra Postgres 17» en verde en #6 y en #11.
Producción: no despliega migraciones (`desplegar.yml` es `workflow_dispatch` y no corre `bin/migrar`). **0020 NO está aplicada en ninguna base.**

### ⚠ Error mío al clasificar el #6, y cómo lo contuve
Lo clasifiqué como (a) sin leer antes la sección anterior de este informe, que lo daba por **bloqueado** (orden de despliegue y decisión pendiente sobre la credencial del panel). Consecuencias, y lo que hice:
1. **CI del portal**: la CI de `hefesto-portal` aplica las migraciones de `hefesto-registro@main`. Con 0020 en `main`, `PanelDeApoyoTest` y `CobrosUnicosTest` (3 casos) dieron rojo en los PR del portal. **Contención**: creé la variable de repositorio `HEFESTO_REGISTRO_REF=3c49ec27c8d71ea03d7c82779849abbc7b5a57b6` en `Hefesto-spa/hefesto-portal`. Es el mecanismo que documenta su `ci.yml` y apunta al `main` del registro anterior a 0020. **Hay que borrarla** cuando el portal fije `app.prospect_uuid` y saque `tenantsParaPanel` de `portal_reader`.
2. **Trampa operativa**: `bin/migrar aplicar` aplica todo lo pendiente. Si alguien aplica en producción una migración posterior desde `main`, también aplicará 0020, y el Estudio y el panel de tenants quedarán vacíos (solo lectura, sin pérdida de datos). **No aplicar migraciones del registro** hasta que el portal esté adaptado y desplegado.
3. **Sigue abierta la decisión de César**: credencial del panel de staff que lista todos los tenants (`ops_reader` o un login nuevo `portal_panel_reader`).
4. **Opción si César prefiere deshacerlo**: revertir el merge del #6 con un PR a `develop` (`git revert -m 1 d933273`) y luego una release. Después habrá que revertir ese revert para reintroducir 0020. No lo hice para no sumar más cambios a `main` sin decisión.
5. Fixture de `hefesto-bundle`: sigue fijado en `8b69ea3` y no se rompe. Al re-fijarlo a `7aecf20`, hay que ajustar `88_cobros_unicos_i.bats` y `93_estudio_cobro_i1.bats`.

## Revisión 6-dic 14:05 (carril de PR sin dueño)

El #6 venía asignado a este carril como borrador, pero ya estaba **mergeado** (`d933273`) y liberado en `main`
(#11, `7aecf20`) por otro carril, con el error de clasificación y la contención descritos arriba. No hice nada en el
repo. Siguen en pie: **no aplicar migraciones del registro en producción** hasta que el portal fije `app.prospect_uuid`,
y la decisión de César sobre la credencial del panel de staff.
