# Bloqueo — Tarea 2 (calify-tokens-headless-r2)

Cambios de la Tarea 2 hechos en el working tree (sin commitear): HeadlessApiTokenPolicy (nuevo), recurso, página, config/filament-shield.php, RolesSeeder.

- Verificación php -l (thr2-t2-l): exit 0.
- Verificación PHPStan (thr2-t2-stan): exit 127 — `./vendor/bin/phpstan` no existe: el worktree no tiene `vendor/` (no hay composer install; docker y composer.* están prohibidos). Quedó en verificacion.txt como `fin tarea=2 rojo=0 exit=127`; no lo relancé ni lo edité.
- El commit fue rechazado por el hook pre-commit (no hay vendor/ ni contenedor `app`; sugiere PHPSTAN_HOOK_OMITIR=1). No lo usé: saltarme el hook no estaba autorizado.

Por eso NO hice commit de la Tarea 2 y NO avancé a 3 y 4 (3 comparte el mismo PHPStan imposible y 4 va después en orden).
Necesito del arquitecto: vendor/ instalado en este worktree (o autorización para PHPSTAN_HOOK_OMITIR=1) y decisión sobre el bloque exit=127 de verificacion.txt (¿slug nuevo?).

## Ronda 2

Con `vendor/` ya instalado por el arquitecto. `bloqueo.md` queda sin tocar (su causa, falta de vendor/, ya se resolvió).

Commits (locales, sin push):
- `40d1f9f` Tarea 2: fix(seguridad): los tokens Headless API exigen manage_headless_api_token vía su propia policy, no view_any_user
- `7a4fcdf` Tarea 3: feat(seguridad): auditoría de emisión y revocación de tokens Headless con el prefijo, nunca el secreto
- `6811307` Tarea 4: docs(changelog): permiso manage_headless_api_token para los tokens Headless API

Verificaciones (verificacion.txt, sin editar):
- T2 php -l: exit 0.
- T2 PHPStan del plan (con `database/seeders/RolesSeeder.php`): **exit 1**, dos errores en `RolesSeeder.php:128` (argument.type) y `:139`
  (return.type). Son PREEXISTENTES: están en `permisosDeAdministrador()`, que mi diff no toca (solo agrega 2 líneas cerca de la 55), y
  `database/` no está en los `paths` de `phpstan.neon` (solo `app` y `tools`), así que solo aparecen porque el comando del plan nombra el seeder.
  No los corregí (fuera de alcance; sin ignore ni baseline).
- T2 PHPStan complementario solo con los 3 archivos de `app/`: exit 0, «No errors». Es una desviación del comando del plan, registrada
  como bloque aparte; el bloque exit=127 de la ronda 1 y el exit=1 siguen en el archivo.
- T3 php -l exit 0; PHPStan (2 archivos Filament) exit 0.
- T4 grep exit 0.
- Los bloques VERIFICAR están todos cerrados y en orden. Al lanzar T3 mandé los dos verificar en el mismo turno y pudieron solaparse;
  se comprobó que no se intercalaron.

Desviaciones:
- La compuerta de entrega puede objetar el bloque T2 con exit=1 (PHPStan del plan). El arquitecto decide: el fallo es del seeder preexistente.
- El hook pre-commit pasó sin `PHPSTAN_HOOK_OMITIR` en los tres commits.
- Test Feature no ejecutados localmente (MariaDB): su verde lo da el CI del PR. Sin push, PR, docker ni Pint de la suite.
- Tarea 3: `$issued['token']` es el modelo (`issue()` devuelve `plainTextToken` y `token`); la auditoría usa solo `token_prefix`.
