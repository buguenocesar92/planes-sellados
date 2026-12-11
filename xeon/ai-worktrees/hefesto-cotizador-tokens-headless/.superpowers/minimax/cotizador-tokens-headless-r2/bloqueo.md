# Bloqueo (Tarea 2)

- Cambios de la Tarea 2 escritos en el working tree (sin commitear): HeadlessApiTokenPolicy.php (nuevo, ya con `git add`),
  HeadlessApiTokenResource.php, ListHeadlessApiTokens.php, config/filament-shield.php, database/seeders/RolesSeeder.php.
- verificar.sh 2 (php -l): exit 0.
- verificar.sh 2 (PHPStan acotado): exit 127 — `./vendor/bin/phpstan: No existe el archivo o directorio`. El worktree no tiene `vendor/`.
- `git commit --only` rechazado por el hook pre-commit: sin vendor/ ni contenedor «app» no puede correr PHPStan y no se salta en
  silencio. Solo lo evitaría `PHPSTAN_HOOK_OMITIR=1` (o `composer install` / docker, ambos prohibidos). No lo usé.
- Tareas 3 y 4 no iniciadas.
- Necesita decisión del arquitecto: autorizar `PHPSTAN_HOOK_OMITIR=1` para los commits de este slug (el análisis lo cubriría el CI del PR) o dotar al worktree de vendor/.
