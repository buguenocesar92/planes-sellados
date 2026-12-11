# Plan r8-pg-having — consulta de socios portable a Postgres

Repo hefesto-scaffold, worktree `~/ai-worktrees/hefesto-r8-asistente-ia`, rama `feature/r8-asistente-ia-spec`.
Sigue al plan `r8-asistente-ia` (aprobado). Hallazgo del arquitecto en su revisión propia del diff.

Reglas: TDD; el test de aceptación ya está escrito y commiteado por el arquitecto
(`tests/Feature/Asistente/SociosEnTablaPortableTest.php`): no se modifica. Commit con
`git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`, en español, sin atribución a IA.
Nunca push/PR. No leer `.env`.

```bash
V=~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
P='php -d memory_limit=1G ./vendor/bin/pest'
```

## Diagnóstico

- `app/Asistente/Fuentes/Tablas/SociosEnTabla.php:57` usa `->having('compras', '>', 0)`: Laravel lo compila a
  `having "compras" > ?`. Postgres (motor por omisión de Hefesto) **no** acepta alias de la lista SELECT en
  `HAVING` (`column "compras" does not exist`); SQLite y MariaDB sí, por eso los tests de la Tarea 3 pasaron.
- `:58` usa `->orderByDesc('total')`: Postgres sí resuelve un alias simple en `ORDER BY`, pero `total` también es
  columna de `ventas`; se repite la agregación para no depender de la regla de resolución de nombres de cada motor.
- Rojo confirmado: `SociosEnTablaPortableTest` falla con el SQL `... having "compras" > ? order by "total" desc ...`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una corrección de una línea de SQL en una sola clase.

## Tarea 1 — HAVING y ORDER BY sobre la agregación

Archivo: `app/Asistente/Fuentes/Tablas/SociosEnTabla.php` (solo ese).

Reemplazar las líneas 57-58 por:

```php
            ->havingRaw('COUNT(ventas.id) > 0')
            ->orderByRaw('SUM(ventas.total) DESC')
            ->orderBy('socios.id')
```

(`orderBy('socios.id')` desempata para que el orden sea estable en los dos motores.) Sin valores del usuario en el
SQL crudo: es una expresión fija.

Test (ya escrito): `tests/Feature/Asistente/SociosEnTablaPortableTest.php`.

```bash
bash $V r8-pg-having 1 --rojo "$P tests/Feature/Asistente/SociosEnTablaPortableTest.php"
bash $V r8-pg-having 1 "$P tests/Feature/Asistente/SociosEnTablaPortableTest.php"
bash $V r8-pg-having final "$P tests/Feature/Asistente"
bash $V r8-pg-having final "~/bin/carga-segura r8-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"
bash $V r8-pg-having final "./vendor/bin/pint --test app"
bash $V r8-pg-having final "red-team-fuzzer ."
bash $V r8-pg-having final "universal-pattern-detector --with-semgrep ."
```

Salida esperada: todo exit 0 (`tests/Feature/Asistente`: 87 tests sin fallos).

## Fuera de alcance

Cualquier otro archivo; probar contra un Postgres real (no hay uno en este worktree: queda para el CI de
portabilidad); pantallas; RAG.

PLAN_LISTO
