# inv-super-admins-r5: el diagrama de esquema incluye users.desactivada_en

## Diagnóstico
CI del PR #29 (head `d41c4f4`, run 47364659617, job «Pint + Pest»): 1 failed, 2832 passed.
`tests/Feature/EsquemaDiagramaTest.php` («todas las tablas del diagrama existen con sus columnas exactas») falla con
«Failed asserting that two arrays are equal»: la migración `2026_12_04_000100_add_desactivada_en_to_users_table.php`
agregó `users.desactivada_en` y la constante `ESQUEMA['users']` (`tests/Feature/EsquemaDiagramaTest.php:15`) no la
lista. El test existe justamente para que cada columna nueva quede declarada: el arreglo es agregarla, no relajar el test.

## Datos de cliente: no

## Patrones de diseño (Refactoring Guru)
**No**: una entrada en una constante de test.

## Reglas del constructor
- Worktree `/home/cesar/ai-worktrees/inv-super-admins`, rama `feature/dev-2a-super-admins`.
- Solo se modifica `tests/Feature/EsquemaDiagramaTest.php`, solo la línea de `'users' => [...]` en `ESQUEMA`.
  Prohibido tocar migraciones, app, otros tests, Docker, composer, push, `verificacion.txt` y el plan. No leer `.env`.
- No commitea: el arquitecto verifica y commitea.

## Tarea 1: declarar la columna
En `ESQUEMA['users']`, agrega `'desactivada_en'` al final del arreglo, después de `'telegram_chat_id'`. Nada más.

Verificación, primero `--rojo` (antes del cambio) y después verde, mismo comando:
`bash $S/verificar.sh inv-super-admins-r5 1 [--rojo] '~/bin/carga-segura inv-superadmins -- /home/cesar/ai-worktrees/.herramientas/inv-superadmins-pest.sh tests/Feature/EsquemaDiagramaTest.php'`

## Verificación final
`red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` con salida 0; CI de GitHub con `ci-github.sh`.

## Fuera de alcance
Todo lo demás (aprobado en r4).

## Crítica
ARQ_CRITICA_PLAN=0: una entrada de constante, con el fallo literal del CI; DeepSeek vetado en muni.

PLAN_LISTO
