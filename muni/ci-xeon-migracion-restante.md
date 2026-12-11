# CI/CD muni: migración restante al Xeon (23-nov-2026)

Auditoría pedida por dev-b4: workflows que seguían en runners de GitHub en los últimos 3 días.

| Repo | Estado encontrado | Acción |
|---|---|---|
| laravel-muni-shared (público) | CI y Secretos `disabled_manually` (último run 22-nov 20:16) | Nada: ya desactivados. Dependabot sigue activo (es de GitHub). |
| control-acceso-graneros | El job «Verificar variables de despliegue» de imagen.yml corrió en ubuntu-latest hasta el 21-nov | Nada: lo arregló 44ceaa1 (22-nov 14:48) en main y develop; el run 45065210634 (22-nov) ya corrió en xeon-ci. «Instalar en el VPS municipal» sigue en [self-hosted, municipal], que es lo correcto. |
| cas-graneros | 9 jobs con `runs-on: ubuntu-24.04` (ci.yml ×4, preview.yml ×1, supply-chain.yml ×4) y sin variable RUNNER_CI | En curso: ver abajo. |

## cas-graneros
- Variable `RUNNER_CI=xeon` creada (23-nov 04:19 UTC).
- `cas-graneros` agregado a `CI_REPOS` en `~/Dev/scripts/ci-xeon/config.sh` (sin quitar nada) y despachador reiniciado; el log de arranque lo lista.
  OJO: `config.sh` ya tenía cambios sin commitear de otras sesiones (ferias-api-graneros, venta-puestos), así que mi línea quedó también sin commitear para no mezclarlos.
- Workflows: plan `ci-xeon` sellado en `/tmp/ai-worktrees/cas-graneros-ci-xeon` (rama `ci/claude-runners-xeon-20261123`). MiniMax construyó 464bc19; revisión APROBADO (Claude Opus por falta de cuota de Gemini/Copilot). PR #4 a develop: https://github.com/muni-graneros/cas-graneros/pull/4
  Usa la misma expresión `runs-on` con guarda de forks que los otros 29 repos. SBOM/attest/cosign también van al Xeon (decisión de César del 22-nov tarde).
- No se tocan `desplegar.yml` ni `migrar.yml` (runner de la isla).

## Pendiente para César
- **cas-graneros mezcla entidades (bloqueante, previo a este cambio).** `composer.json` exige `hefesto/laravel-candados` (require-dev) desde el repo PRIVADO de Hefesto `buguenocesar92/hefesto-laravel-candados` (viene del import inicial 91f7d11, generado desde hefesto-scaffold). El token de muni no puede clonarlo, así que «Pint + Pest» falla en `composer install` (run 45113101787, ya en VM xeon-ci: `Failed to execute git clone --mirror ... hefesto-laravel-candados.git`). El CI nunca pasó antes: los runs de Dependabot del 21-nov también fallaron. No lo toqué porque decide César: (a) quitar el paquete de cas-graneros, (b) publicar una copia municipal del paquete en muni-graneros, o (c) otra vía. No meter credenciales de Hefesto en el repo municipal.
- Mientras eso no se resuelva, PR #4 no puede quedar verde y el tren no lo mergea. El cambio de runners en sí es correcto: los jobs ya toman VMs `self-hosted,xeon-ci`.
- «Política de workflows» (check-toolchain-pins.sh): mi 464bc19 sumó 3 fallos al dejar `ubuntu-latest` como respaldo; corregido en 83da68f (respaldo `ubuntu-24.04`, plan `ci-xeon-respaldo`, APROBADO, empujado). Quedan los **7 fallos previos** de develop: el script exige core-rs, gateway-go, data-py y wasm, que el scaffold no trajo a cas-graneros. Decidir si se adapta el script o se quita el job (otra herencia de hefesto-scaffold).
- `~/Dev/scripts/ci-xeon/config.sh`: la línea `cas-graneros` en CI_REPOS está sin commitear (junto con cambios ajenos de otras sesiones).


## Cierre (23-nov tarde)
- PR #4 mergeado a develop (1b8f735) con todo el CI verde en VMs `self-hosted,xeon-ci`: los 3 paquetes Hefesto se reemplazaron por los municipales (plan `paquetes-muni`) y `check-toolchain-pins.sh` se recortó a la regla del runner. Con eso se resolvieron los dos bloqueos de arriba.
- Verificación visual (dev-26): `~/Dev/reports/muni/cas-graneros-pr4-verificacion-visual.md`. El foco invisible de la barra lateral se corrigió en laravel-muni-ui (PR #39 en develop). Falta publicar la release 0.22.2.
