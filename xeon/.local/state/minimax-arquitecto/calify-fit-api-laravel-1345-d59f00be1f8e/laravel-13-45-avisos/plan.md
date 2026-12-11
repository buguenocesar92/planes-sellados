# Plan: laravel/framework 13.42.0 → 13.45.0 para cerrar los 14 avisos de composer audit

Repo `calify-fit-api` (Hefesto, org `Hefesto-spa`). Worktree `~/ai-worktrees/calify-fit-api-laravel-1345`, rama
`bugfix/minimax-laravel-13-45-avisos`, desde `origin/develop` (6cd6672). Constructor: MiniMax (no es zona sensible:
actualización de dependencia sin cambio de código propio).

## Datos de cliente: no

Solo `composer.json`/`composer.lock` de la API; ningún dato de clientes.

## Diagnóstico

- El CI de toda PR hacia `develop` cae en «Pint + Pest», paso «Auditoría de dependencias (composer audit)»:
  `Found 14 security vulnerability advisories affecting 1 package` — todas `laravel/framework`, rango afectado
  `<12.73.0|>=13.0.0,<13.43.0` (1 alta, 12 medias, 1 baja: validación, Blade, TrustProxies, mass-assignment, DoS).
  Run medido: 47259960264 (PR #56, 4-dic).
- `composer.lock` de `origin/develop` fija `laravel/framework v13.42.0`; `composer.json` pide `^13.0`. Packagist
  publica `v13.45.0` (la última). Filament ya está en 5.12.2 en develop.
- La regla es actualizar, nunca silenciar el aviso.

## Patrones de diseño (Refactoring Guru)

No. Es una actualización de dependencia; no hay diseño que decidir.

## Red

Esta tarea necesita red SOLO para Composer (repo.packagist.org y los paquetes privados `hefesto/*` en GitHub, con la
credencial que Composer ya tiene configurada en la máquina; no la leas ni la imprimas). Ningún otro acceso a red, ni
`gh`, ni push.

## Tarea 1 — Subir laravel/framework a 13.45.0

Prueba de aceptación (rojo primero, con `verificar.sh laravel-13-45-avisos 1 --rojo '<comando>'`):
```
~/bin/carga-segura cfa-audit-rojo -- composer audit --locked --no-interaction
```
→ falla hoy (14 avisos).

Código:
1. `~/bin/carga-segura cfa-install -- composer install --no-interaction --no-progress --prefer-dist`
   (instala `vendor/` dentro del worktree; nunca copies ni enlaces el `vendor/` de otro árbol).
2. `~/bin/carga-segura cfa-update -- composer update laravel/framework --with-dependencies --no-interaction --no-progress`
3. En `composer.json`, la restricción `"laravel/framework": "^13.0"` pasa a `"^13.45"` (piso explícito: un
   `composer update` futuro no puede volver a una versión con avisos).
4. `~/bin/carga-segura cfa-lock -- composer update --lock --no-interaction` si el paso 3 deja el hash desalineado.
5. El diff de `composer.lock` solo puede mover `laravel/framework` y sus dependencias directas (`illuminate/*` no
   existe aparte; típicamente `symfony/*`, `league/*`, `nesbot/carbon`, `laravel/prompts`, `laravel/serializable-closure`).
   Si aparece otro paquete de primer nivel (filament, spatie, hefesto, sentry, octane…), revierte y escribe `bloqueo.md`.

Verificación (con `verificar.sh laravel-13-45-avisos 1 '<comando>'`, uno a la vez, en primer plano):
```
~/bin/carga-segura cfa-audit -- composer audit --locked --no-interaction
~/bin/carga-segura cfa-ver -- bash -c 'php artisan --version | command grep -E "Laravel Framework 13\.(4[5-9]|[5-9][0-9])"'
~/bin/carga-segura cfa-validate -- composer validate --no-check-publish --strict
~/bin/carga-segura cfa-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
~/bin/carga-segura cfa-pint -- ./vendor/bin/pint --test
```
Los cinco con salida 0. Pest necesita la base de CI (`sistema_test`): corre en el CI de la PR, con
`--fail-on-incomplete --fail-on-skipped`, y lo registra el arquitecto como final remoto.

Commit: `git -c core.fsmonitor=false commit --only -- composer.json composer.lock`, mensaje
`fix(deps): laravel/framework 13.45 cierra 14 avisos de seguridad de composer audit`.

## Verificación final (la registra el arquitecto)

```
~/bin/carga-segura esc-rtf -- red-team-fuzzer --base 6cd6672 .
~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
```
Y el final remoto con el CI de la PR (jobs obligatorios por nombre: «Pint + Pest», «Playwright E2E»).

## Prohibiciones del constructor

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Cada `verificar.sh` va solo y en primer plano: nada de `run_in_background`, de dos a la vez ni de Monitor.
- No toques código de `app/`, `config/`, `tests/`, `database/`, `.github/` (en especial `desplegar.yml` y
  `migrar.yml`) ni ningún archivo fuera de `composer.json` y `composer.lock`.
- Nada de `composer config` que silencie avisos (`audit.ignore`, `policy.advisories`, `--no-audit` como solución).
- No leas `.env`, `auth.json` ni credenciales. Ningún `docker`, `podman`, `nsenter`, `gh`, push, PR ni merge.
- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`. Prohibido `--no-verify`, `-c core.hooksPath=…`,
  `SKIP=…`, `HUMAN_OVERRIDE`, `CARGA_MAX_*`, `nice`, `ionice`.
- No tocar la skill, este plan ni `verificacion.txt`. Lo que no se pueda cumplir va a `reporte.md`.

## Fuera de alcance

- Actualizar Filament o cualquier otro paquete (las ramas con Filament 5.11 lo reciben al traer `develop`).
- Integrar este cambio en las ramas #45, #46, #32: lo hace el arquitecto tras el merge, trayendo `develop`.

PLAN_LISTO
