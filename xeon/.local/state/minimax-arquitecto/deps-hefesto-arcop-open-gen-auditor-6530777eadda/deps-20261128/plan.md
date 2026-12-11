# Plan: dependencias y CVE 28-nov (hefesto-arcop-open-gen-auditor)

## Diagnóstico

- Base: `origin/develop` @ `5a592b7`. Rama de trabajo: `chore/deps-20261128` (worktree `~/ai-worktrees/deps-hefesto-arcop-open-gen-auditor`).
- `composer.json` (`muni-graneros/laravel-arcop-panel`): el repo no versiona `composer.lock` (`.gitignore` lo excluye). `composer audit --no-dev` sobre una resolución fresca de la base: **0 avisos** (verificado en prototipo, ver abajo).
- npm: `audit/hefesto-arcop-open-gen-auditor.npm_apps_gen-auditor.json` y `...npm_packages_arcop-open.json`: **0 vulnerabilidades** en las dos superficies. No hay tarea npm.
- Acciones (`.github/workflows/ci.yml`): único workflow, `actions/checkout@v4` (fijado por tag, no por SHA; es la convención del repo).
- PR abiertos del repo:
  - **#6** `build(deps): bump actions/checkout from 4 to 7 in the actions group` (dependabot, base `develop`, diff de una línea: `.github/workflows/ci.yml` `@v4` → `@v7`). **Clasificación: APLICABLE.** Tag `v7` existe (`gh api repos/actions/checkout/git/ref/tags/v7` → commit `3d3c42e5aac5ba805825da76410c181273ba90b1`, igual a `v7.0.1`). v7 no exige cambios en los pasos del workflow (no usa inputs que hayan cambiado). Se mantiene el estilo por tag, como el resto del repo; no se pasa a SHA.
  - #5 y #4 no aplican a este repo (no existen en su lista; se listaron solo PR de dependabot/cve-auto).
- Prototipo (`~/.cache/deps-hefesto-arcop-open-gen-auditor-plan`, export de `origin/develop`): `composer install` OK; base en verde: `pint --test` 0, `phpstan analyse --memory-limit=1G` 0, `pest` 0 (86 passed, 1 skipped), `composer audit --no-dev` 0.

## Patrones de diseño (Refactoring Guru)

- **No**: actualización de dependencias. Es un cambio de versión de una acción de CI sin cambio de comportamiento del paquete.

## Tarea 1: actions/checkout a v7 (PR dependabot #6)

Cambio mínimo: en `.github/workflows/ci.yml` reemplazar `- uses: actions/checkout@v4` por `- uses: actions/checkout@v7`. No tocar otros pasos ni `setup-php`.

- Sin rojo: no cambia comportamiento del paquete (solo la versión de la acción de checkout en CI). Se verifica que el workflow sigue siendo YAML válido y que la suite local sigue igual de verde.
- Comando de verificación:

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 1 'composer install --no-interaction --no-progress --prefer-dist && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress && ./vendor/bin/pest && composer audit --no-dev --format=plain && python3 -c "import yaml; d=yaml.safe_load(open(\".github/workflows/ci.yml\")); assert \"actions/checkout@v7\" in str(d); print(\"workflow ok\")"'
```

- Salida esperada: código 0; `pest` con 86 passed / 1 skipped; `composer audit` sin avisos; última línea `workflow ok`.
- Commit (solo el archivo del workflow):

```
git commit --only -m "Sube actions/checkout de v4 a v7 en el CI: sin cambio de comportamiento, cierra el PR de dependabot #6" -- .github/workflows/ci.yml
```

## Verificación final

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 final 'composer install --no-interaction --no-progress --prefer-dist && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress && ./vendor/bin/pest && composer audit --no-dev --format=plain && red-team-fuzzer . ; universal-pattern-detector --with-semgrep .'
```

Nota: `red-team-fuzzer` y `universal-pattern-detector` son escáneres estáticos sobre el diff; salida 1 = hallazgo alto a corregir. No prueban ausencia de vulnerabilidades.

## Fuera de alcance

- Publicar: no hay push, PR, CI ni merge. Solo local.
- PR #6 en GitHub no se cierra ni se toca; el cierre lo hace César tras el merge local/remoto.
- Pasar las acciones a SHA: cambio de convención del repo, no se hace en este carril.
- `composer.lock`: el repo lo excluye a propósito; no se versiona.
- `.githooks/pre-push` y `composer.lock` modificados en el checkout principal (`/home/cesar/Dev/personal/hefesto-arcop-open-gen-auditor`) pertenecen a otra sesión: no se tocan.

PLAN_LISTO
