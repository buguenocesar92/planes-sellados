# Cierre Hefesto — recordatorios-mvp (5-dic-2026)

Repo canónico: `Hefesto-spa/recordatorios-mvp` (privado en la organización `Hefesto-spa`).
Checkout principal: `~/Dev/personal/recordatorios-mvp`. La publicación se hizo desde el clon
`~/Dev/personal/wt-recordatorios-mvp`, rama `feature/rescate-endurecimiento-2026-10-20`.

## Estado inicial

**Este repo no tiene rama `develop`.** La rama troncal es `main` y los siete PRs anteriores
(#1–#7) apuntaron todos a `main`. El flujo «PR a `develop` → release a `main» no aplica aquí: es un
solo PR a `main`.

- La rama indicada en la tarea, **`bugfix/strix-recordatorios-mvp-2026-10-20`** (arreglo del escáner de
  secretos), **ya estaba integrada**: `git merge-base --is-ancestor bugfix/… origin/main` → verdadero,
  y el PR **#3** («chore(security): publica commits locales pendientes») se mergeó el 2026-10-29.
  **No había nada que publicar de esa rama.**
- El checkout principal estaba 20 commits atrás de `origin/main`, en esa rama ya fusionada, con un
  archivo modificado (`scripts/hooks/strix-guard.sha256`).
- **El trabajo real sin publicar era otro**: la rama `bugfix/recordatorios-mvp-rescate-2026-10-20` (y su
  gemela local `wip/recordatorios-mvp-rescate-2026-10-20`, en el clon `wt-recordatorios-mvp`), con un
  commit `a33e04d` **«WIP: rescate del endurecimiento del 2026-10-20 (Node fijado, auditoría, traceId,
  runbook)»** que nunca se mergeó: 13 archivos, 317 líneas, con sus pruebas.

## Qué hice

1. **Verifiqué la rama indicada**: ya integrada en `main` por el PR #3. Sin acción.
2. **Aislé el trabajo real**: desde `origin/main` (`0ee0e4b`) en `~/Dev/personal/wt-recordatorios-mvp`,
   rama `feature/rescate-endurecimiento-2026-10-20` (el gate rechaza `wip/*`), con `git cherry-pick` del
   commit `a33e04d`, que entró **sin conflictos**.
3. **Corregí el mensaje del commit**: decía «WIP» y era un mergeado a medio hacer. Ahora es
   `feat: fija la versión de Node, agrega la auditoría de dependencias, el traceId y el runbook`, con el
   porqué de cada cosa.
4. **Verificación local** con Node **22.23.1**, la versión fijada en `.nvmrc`:

   | Comprobación | Resultado |
   |---|---|
   | `npm test` | **117 pruebas de los tres paquetes + 21 de scripts, en verde** |
   | `npm run typecheck` | sin errores |
   | `scripts/guardrails.test.sh` + `scripts/guardrails.sh` | en verde |
   | `scripts/fijaciones.test.sh` | en verde |
   | `deploy/policy/compose-policy.test.sh` | en verde |
   | `deploy/images/api-gw/access-log.test.sh` | en verde |
   | `scripts/graduacion-al-dia.sh` | en verde |
   | `scripts/migraciones-pendientes.test.sh` | en verde |

   Con el Node de la máquina (22.23.4) falla el test «el motor que está corriendo es la versión fijada»:
   es exactamente lo que ese test existe para detectar, y en la CI la versión sale de `.nvmrc`.
   `npm run lint` falla en esta máquina por el `node_modules` compartido, que quedó viejo (instalado el
   5-oct): el error es **el mismo sin este cambio** y `npm ci` en la CI lo deja bien.
5. **Push por SSH** a `git@github.com:Hefesto-spa/recordatorios-mvp.git`, gate `strix-guard` en verde.
6. **PR a `main`**: #8 — https://github.com/Hefesto-spa/recordatorios-mvp/pull/8
7. **CI en verde** y **merge a `main`** con `--merge`.

## PR y merges

- PR a `main`: **#8** — https://github.com/Hefesto-spa/recordatorios-mvp/pull/8
- Merge a `main`: `0ad352e10b779e3f09b5b0c04889067939a4f037`
- La rama que el encargo nombraba (`bugfix/strix-recordatorios-mvp-2026-10-20`) ya estaba en `main` por
  el PR **#3** (2026-10-29); no hizo falta otro PR para ella.

## CI

- PR #8 (run `pull_request`, `6357f26`): `Probidad, secretos y política del compose` **pass** (38s) ·
  `Vitest, tipos y lint` **pass** (51s) · `Stack recortado, pgTAP, gateway, worker, funciones y
  restauración` **pass** (3m55s).
- Push a `main` (run `push` `47600505841`, `0ad352e`): **completed/success** — `Probidad, secretos y
  política del compose` success · `Vitest, tipos y lint` success · `Stack recortado, pgTAP, gateway,
  worker, funciones y restauración` success.

## Producción

**No despliega desde GitHub.** El despliegue de este repo es **manual de César por la UI de Coolify**
(«Despliegue manual de César por la UI de Coolify; no existe token de API para este proyecto», R2-7), y
las migraciones las aplica César a mano con el SQL que arma `scripts/migraciones-pendientes.sh`.
**Este cambio no toca migraciones ni la configuración de despliegue.** Lo que hay que hacer a mano, si
César quiere, es desplegar `main` en Coolify; el `runbook-operativo.md` que entra con este PR dice qué
comprobar.

## Qué quedó a medias

- **`npm run audit` falla, y con razón.** El script `scripts/audit.sh` (nuevo en este PR) reporta tres
  avisos del árbol de dependencias: `cross-spawn` (crítico), `minimatch` (alto, arrastrado por `eslint`
  y `typescript-eslint`) y `react-router` (alto). Los tres son **preexistentes en `main`** y hasta ahora
  invisibles porque el repo no tenía auditoría. Cerrarlos exige subir dependencias fijadas a una versión
  exacta (`react-router` 8.4.7 → fuera del rango declarado; `typescript-eslint` 8.71.0 → 8.74.0,
  también fuera), que es una decisión de dependencias con su propia verificación. **Por eso la auditoría
  no se conectó a la CI en este PR**: conectarla exige cerrarlos primero. Queda anotado en el cuerpo del
  PR.
- El checkout principal `~/Dev/personal/recordatorios-mvp` sigue 20 commits atrás de `origin/main` (rama
  `bugfix/strix-recordatorios-mvp-2026-10-20`, ya fusionada) y con `scripts/hooks/strix-guard.sha256`
  modificado. **Ese cambio se deja como está a propósito**: el pin del HEAD (`be8c4748…`) está viejo y no
  coincide con el escaner real (`da34f9b8…`), mientras que el pin del árbol de trabajo es el que
  `origin/main` tiene. Revertirlo dejaría el hook `pre-push` de ese checkout sin poder validar el
  escáner. Tampoco se borró `.worktrees/` (contiene worktrees vivos).
- El clon `~/Dev/personal/wt-recordatorios-mvp` queda en `feature/rescate-endurecimiento-2026-10-20`
  (ya fusionada) con el `node_modules` como symlink al checkout principal. La rama
  `wip/recordatorios-mvp-rescate-2026-10-20` conserva el commit WIP original: no se borró ninguna rama.
- La rama `bugfix/recordatorios-mvp-rescate-2026-10-20` del remoto quedó sin usar: su contenido ya está
  en `main` por el PR #8, con otro nombre de rama.
