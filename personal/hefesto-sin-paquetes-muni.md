# Hefesto sin paquetes municipales (23-nov)

Decisión de César: opción A. Plan sellado `sin-muni` por repo, crítica de Copilot (Antigravity sin cuota ~5 días,
DeepSeek sin saldo), construcción con Sonnet headless (MiniMax sin saldo), revisión del arquitecto.

| Repo | Resultado | PR | CI Xeon |
|---|---|---|---|
| hefesto-laravel-arcop-panel | Ya no dependía de lo municipal (0 menciones). Solo se movió el CI al Xeon | #6 **fusionada** en develop (`4e0a7ce`) | verde (xeon-ci-6) |
| arcop-open-gen-auditor-sistema-completo | Deja `laravel-muni-shared` por `hefesto/laravel-shared`; namespaces `Hefesto\Arcop`/`Hefesto\Shared`; sin menciones municipales salvo CHANGELOG histórico | #4 abierta | **rojo: falta secreto** |
| hefesto-arcop-open-gen-auditor | Igual que el anterior (ronda 2 por una URL mal puesta en el README) | #4 abierta | **rojo: falta secreto** |

Los tres repos quedaron en `CI_REPOS` de `personal.env` (despachador reiniciado), con `RUNNER_CI=xeon` y rama
`develop` creada desde `main`. Suite local de los auditor: Pint, PHPStan y Pest verdes (86 + 1 omitido).

## Pendiente de César
1. **Cargar `HEFESTO_READ_TOKEN`** (token de solo lectura de `buguenocesar92/hefesto-laravel-shared`) como secreto en
   `hefesto-arcop-open-gen-auditor` y `arcop-open-gen-auditor-sistema-completo`. Hoy el CI falla en `composer install`
   con «Authentication failed». Luego relanzar el CI de cada PR #4 y fusionar si sale verde.
2. **Decidir sobre el origen del código.** `hefesto/laravel-shared` (`src/Privacidad`) y `hefesto-laravel-arcop-panel`
   son el código municipal con los namespaces cambiados, clase por clase. Este carril elimina la DEPENDENCIA municipal,
   pero no es código «escrito de nuevo». Si se quiere cero derivación municipal, hay que reescribir `Privacidad` de
   `hefesto-laravel-shared` y el panel ARCOP: trabajo grande, carril aparte.

## Observaciones
- `RecepcionSinEnumeracionTest.php:43` es intermitente (1 de cada 16): la clave de prueba `1` puede coincidir con el
  inicio de la referencia hexadecimal aleatoria. Preexistente; conviene un plan aparte que ancle la aserción.
- El plan de los auditor se contradecía (A cubría `apps/` y `packages/`, que estaban fuera de alcance); el constructor
  cambió solo textos ahí y la revisión lo aceptó. Error de mi plan.
- Los checkouts principales de los tres repos están en ramas `plan/...` con cambios locales ajenos sin commitear
  (`.githooks/pre-push`, `composer.lock`, `strix-guard.sha256`); no se tocaron (se trabajó en worktrees).
