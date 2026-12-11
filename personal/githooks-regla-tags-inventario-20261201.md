# Regla de tags en el pre-push propio (.githooks) — inventario 2026-12-01

Encargo de dev-8a (aprobado por César): rechazar el push de `refs/tags/*` salvo `HUMAN_OVERRIDE=1` en los repos
Hefesto con `core.hooksPath=.githooks`. Alcance: `~/Dev/personal` (incluye `mvp/`). `~/Dev/muni` no se tocó.

## Origen y lógica a reutilizar

- `~/Dev/scripts/setup-ai-gitflow.sh` (plantilla `pre-push`, marca `XEON_AI_GITFLOW_MANAGED_V2`) **no tiene una regla de
  tags propia**: tiene una lista blanca de destinos (`refs/heads/feature|bugfix|hotfix|release/*`) y todo lo demás,
  tags incluidos, cae en el `*)`. Variable: `${HUMAN_OVERRIDE:-0} != 1`. Mensaje literal:
  `❌ [BLOQUEO XEON]: Push a %s bloqueado. Usa feature/*, bugfix/*, hotfix/* o release/*.` +
  `Excepcion humana explicita: HUMAN_OVERRIDE=1 git push.`; con override: `AVISO: HUMAN_OVERRIDE=1; politica local de ramas omitida.`
  Valida siempre `remote_ref` (los borrados llegan con `local_ref=(delete)`).
- `AI_GITFLOW_RULES.md` solo dice que `HUMAN_OVERRIDE=1` es exclusivo de una decisión humana explícita.
- Ese hook se instala en `.git/hooks`. Con `core.hooksPath=.githooks` git **no lee** `.git/hooks`: por eso el tag
  v0.2.0 de hefesto-laravel-acceso pasó. Se reutiliza la variable y los mensajes literales, acotando el `case` a `refs/tags/*`.

**Ajuste de dev-8a (2026-12-01):** la frase «Usa feature/*, bugfix/*, hotfix/* o release/*.» se reemplaza por
«Los tags los empuja César, uno por uno (HUMAN_OVERRIDE=1 solo con su orden).». Variable, condición y el resto de
los mensajes quedan literales.

## Pin del strix-guard

- `.githooks/strix-guard.sha256` fija el **SHA256 del binario externo** `~/Dev/scripts/strix-guard/strix-guard`, no el
  del hook. Vigente hoy: `da34f9b86161…` (todos los repos con pin lo tienen vigente).
- Editar `.githooks/pre-push` **no** invalida el pin: no hace falta actualizarlo. El pin solo se actualiza legítimamente
  cuando cambia el escáner (PR de pin primero, después pins locales + escáner; ver memoria «Pin del strix-guard»).
- Para tests: el hook acepta `STRIX_GUARD_BIN` y `STRIX_GUARD_PIN`; el bats usa un escáner falso con su propio pin
  temporal, sin tocar el pin versionado.

## Resumen

- Repos git principales en `~/Dev/personal`: **109** (más 18 worktrees).
- Con `core.hooksPath=.githooks`: **10**. Ninguno rechaza tags.
- Con PR posible a `develop`: **8**. Otros 2 quedan fuera (ver abajo).

## En alcance (core.hooksPath=.githooks, PR a develop)

| Repo | pre-push en origin/develop | Pin | bats en el repo | Nota |
|---|---|---|---|---|
| hefesto-laravel-acceso | STRIX V2 (136 líneas) + `.xeon-strix-original` (suite) | vigente | no | **primero**; plan sellable |
| hefesto-laravel-candados | STRIX V2, sin original encadenado | vigente | no | |
| hefesto-laravel-mfa | STRIX V2 + `.xeon-strix-original` | vigente | no | |
| hefesto-laravel-ui | STRIX V2 + `.xeon-strix-original` | vigente | no | |
| hefesto-cotizador | STRIX V2 + `.xeon-strix-original` | vigente | sí (2) | |
| hefesto-scaffold | STRIX V2 + `.xeon-strix-original` | vigente | sí (2) | sin CLAUDE.md propio de push |
| recordatorios | STRIX V2 + `.xeon-strix-original` | vigente | no | |
| hefesto-portal | **otro hook** (main-block + suite, sin STRIX V2 en develop; el checkout local sí lo tiene) | sin pin en develop | sí (1) | el cambio se adapta a su bucle |

## Con .githooks pero sin PR posible (anotados aparte)

- `mvp/hefesto-bundle`: `.githooks/pre-push` **no está versionado** (solo `pre-commit`), no hay `develop` en origin
  (rama por defecto `main`). Arreglarlo exige primero versionar el hook: decisión de César.
- `portafolio-backend`: **sin remoto**. No hay PR posible; solo cambio local si César lo pide.

## Sin core.hooksPath (usan .git/hooks; fuera del encargo)

arcop-open-gen-auditor-sistema-completo, hefesto-arcop-open-gen-auditor, hefesto-laravel-arcop-panel,
hefesto-laravel-shared, infra-contabo, recordatorios-mvp (`core.hooksPath=scripts/hooks`, pero su `.git/hooks` encadena
la gitflow): su `.git/hooks/pre-push.xeon-strix-original` es la plantilla `XEON_AI_GITFLOW_MANAGED`, que **ya rechaza
tags** por la lista blanca. recordatorios-mvp usa `core.hooksPath=scripts/hooks`: ahí hay un `pre-push` STRIX V2 **sin versionar** que encadena
la plantilla gitflow (`pre-push.xeon-strix-original`, con `XEON_AI_GITFLOW_MANAGED`), así que sus tags ya se rechazan
localmente; el hook no está en git.
calify-fit-api: `.githooks/pre-push` sin hooksPath y sin hook en `.git/hooks`: **no tiene ninguna regla activa**.

## Públicos y CLAUDE.md con reglas propias

- Ninguno de los 10 en alcance es público. Públicos en `~/Dev/personal` (sin hooks propios, fuera del alcance):
  60 repos (hefesto-studio-docker, ordenia, portafolio, storage-onedrive-docker-2fa y casi todos los `mvp/*`).
  Sin remoto en GitHub: cumplimiento-abierto, ytm-curator-d.
- CLAUDE.md de los 8 en alcance: solo la sección incluida de AI_GITFLOW_RULES (push de la rama propia tras autorización).
  Ninguno reserva el push a César. hefesto-cotizador, hefesto-scaffold y portafolio-backend no traen reglas de push.

## Tabla completa (repos con hooks)

| Ruta | tipo | hooksPath | pre-push en .githooks | hook | tags | pin | origin | visibilidad | CLAUDE.md |
|---|---|---|---|---|---|---|---|---|---|
| arcop-open-gen-auditor-sistema-completo | main | - | yes | V2 | no | vigente | buguenocesar92/arcop-open-gen-auditor-sistema-completo | PRIVATE | push-rules |
| arcop-open-gen-auditor-sistema-completo/.worktrees/cve-20261029 | worktree | - | yes | other | no | - | buguenocesar92/arcop-open-gen-auditor-sistema-completo | PRIVATE | push-rules |
| calify-fit-api | main | - | yes | V2 | no | vigente | buguenocesar92/calify-fit-api | PRIVATE | sin-reglas-push |
| hefesto-arcop-open-gen-auditor | main | - | yes | V2 | no | vigente | buguenocesar92/hefesto-arcop-open-gen-auditor | PRIVATE | push-rules |
| hefesto-cotizador | main | .githooks | yes | V2 | no | vigente | buguenocesar92/hefesto-cotizador | PRIVATE | sin-reglas-push |
| hefesto-laravel-acceso | main | .githooks | yes | V2 | no | vigente | buguenocesar92/hefesto-laravel-acceso | PRIVATE | push-rules |
| hefesto-laravel-arcop-panel | main | - | yes | V2 | no | vigente | buguenocesar92/hefesto-laravel-arcop-panel | PRIVATE | push-rules |
| hefesto-laravel-candados | main | .githooks | yes | V2 | no | vigente | buguenocesar92/hefesto-laravel-candados | PRIVATE | push-rules |
| hefesto-laravel-mfa | main | .githooks | yes | V2 | no | vigente | buguenocesar92/hefesto-laravel-mfa | PRIVATE | push-rules |
| hefesto-laravel-shared | main | - | yes | V2 | no | vigente | buguenocesar92/hefesto-laravel-shared | PRIVATE | push-rules |
| hefesto-laravel-shared/.worktrees/changelog-020 | worktree | - | yes | other | no | - | buguenocesar92/hefesto-laravel-shared | PRIVATE | - |
| hefesto-laravel-ui | main | .githooks | yes | V2 | no | vigente | buguenocesar92/hefesto-laravel-ui | PRIVATE | push-rules |
| hefesto-laravel-ui/.worktrees/phpunit-20261029 | worktree | .githooks | yes | other | no | - | buguenocesar92/hefesto-laravel-ui | PRIVATE | - |
| hefesto-portal | main | .githooks | yes | V2 | no | vigente | buguenocesar92/hefesto-portal | PRIVATE | push-rules |
| hefesto-scaffold | main | .githooks | yes | V2 | no | vigente | buguenocesar92/hefesto-scaffold | PRIVATE | sin-reglas-push |
| infra-contabo | main | - | yes | V2 | no | vigente | buguenocesar92/infra-contabo | PRIVATE | push-rules |
| mvp/hefesto-bundle | main | .githooks | yes | V2 | no | vigente | buguenocesar92/hefesto-bundle | PRIVATE | push-rules |
| portafolio-backend | main | .githooks | yes | V2 | no | vigente | buguenocesar92/portafolio-backend | PRIVATE | sin-reglas-push |
| recordatorios | main | .githooks | yes | V2 | no | vigente | buguenocesar92/recordatorios | PRIVATE | push-rules |
| recordatorios-mvp | main | scripts/hooks | no | - | - | - | buguenocesar92/recordatorios-mvp | PRIVATE | push-rules |
| recordatorios-mvp/.worktrees/pii-fixture | worktree | scripts/hooks | no | - | - | - | buguenocesar92/recordatorios-mvp | PRIVATE | push-rules |
| recordatorios/.worktrees/cve-20261029 | worktree | .githooks | yes | other | no | - | buguenocesar92/recordatorios | PRIVATE | push-rules |
| wt-body-parser-arcop-open-gen-auditor-sistema-completo | worktree | - | yes | other | no | - | buguenocesar92/arcop-open-gen-auditor-sistema-completo | PRIVATE | push-rules |
| wt-body-parser-hefesto-arcop-open-gen-auditor | worktree | - | yes | other | no | - | buguenocesar92/hefesto-arcop-open-gen-auditor | PRIVATE | push-rules |
| wt-ci-node-arcop-open-gen-auditor-sistema-completo | worktree | - | yes | other | no | - | buguenocesar92/arcop-open-gen-auditor-sistema-completo | PRIVATE | push-rules |
| wt-recordatorios-mvp | worktree | scripts/hooks | no | - | - | - | buguenocesar92/recordatorios-mvp | PRIVATE | push-rules |

## Ampliación de dev-8a (2026-12-01, tarde)

Orden de los PR: **1. calify-fit-api**, luego acceso, candados, mfa, ui, cotizador, scaffold, recordatorios, portal.
hefesto-bundle queda en rama local.

- **calify-fit-api (prioridad):** el hook V2 con pin y suite **ya está versionado** en develop y main (mismo sha
  79f51c5d…). Lo que falta es `core.hooksPath`: solo lo fija `composer.json` (`post-install/update-cmd`, con
  `is_dir('.git')`), y composer corre en el contenedor, donde no hay `.git`. Plan: regla de tags (igual que acceso) +
  objetivo `make hooks` como prerrequisito de `init` y `up`, con bats (3 casos, probados rojo→verde). Tras fusionar:
  `git config core.hooksPath .githooks` en el checkout principal (un comando; cierra el hueco ya, si dev-8a lo quiere
  antes).
- **hefesto-portal:** en develop no hay strix-guard ni pin. El V2 se intentó en los PR #10 y #15 (CLOSED sin fusionar).
  Plan: paridad con recordatorios (mismo scaffold): renombrar el pre-push actual a `.xeon-strix-original` (byte a byte el
  de recordatorios), wrapper V2 + pin vigente, `HookPrePushTest.php` adaptado de recordatorios, y la regla de tags.
  Consulta enviada a dev-cc por ramas abiertas sobre `.githooks`; su respuesta llega a la sesión principal.
- **mvp/hefesto-bundle:** el pre-push **sí está versionado** en origin/main; el checkout está en una rama vieja que
  no los trae. Revisado: sin secretos ni rutas personales. Su hook previo es la plantilla gitflow, que **ya rechaza
  tags** (probado con stubs). Plan local por uniformidad en `feature/githooks-regla-tags` desde origin/main.
  **Falta `develop` en GitHub** (lo crea César): sin eso no hay push ni PR.
