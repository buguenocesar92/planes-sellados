# Plan

Integrar `origin/develop` (que ya trae purgas seguras, `VariableDeEntorno`) en la rama `bugfix/claude-limitar-intentos-20261121` antes de publicarla.

## Diagnóstico

`git merge-tree HEAD origin/develop` da conflicto (previsto por el plan `limitar-intentos`): `config/seguridad.php` recibe un `use` de cada rama en la misma posición, y quizá `CHANGELOG.md`. Las líneas que cambia cada rama no se solapan (esta 15-22; la otra 40-101).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una fusión.

## Tarea 1

- `git fetch origin develop` (si el remoto https falla, usa el ref del checkout principal `/home/cesar/Dev/muni/credenciales-graneros`: `git fetch /home/cesar/Dev/muni/credenciales-graneros develop:refs/remotes/origin/develop`) y `git merge --no-ff origin/develop`.
- Resuelve conservando AMBOS lados: los dos `use` en orden alfabético en `config/seguridad.php`, ambas entradas del CHANGELOG. No cambies comportamiento de ninguna de las dos ramas.
- Commit del merge: `chore(integracion): integra develop con purgas seguras`.

Verificación (con el envoltorio de pruebas de este worktree descrito en el plan `limitar-intentos`):

```bash
bash "$S/verificar.sh" integrar-develop 1 'git diff --check HEAD~1 && ! git grep -n "^<<<<<<<\|^>>>>>>>" -- config app tests CHANGELOG.md'
```

## Tarea final

Cada comando con `bash "$S/verificar.sh" integrar-develop final '<comando>'`: la suite completa, PHPStan y Pint, con los mismos comandos (y la misma preparación) que la Tarea final del plan `.superpowers/minimax/limitar-intentos/plan.md`; más `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

- Cambios de comportamiento.

PLAN_LISTO
