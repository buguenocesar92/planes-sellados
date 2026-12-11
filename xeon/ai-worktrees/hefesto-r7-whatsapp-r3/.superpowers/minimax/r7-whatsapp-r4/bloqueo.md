# Bloqueo r7-whatsapp-r4 — Tarea 1, verificación 1 en rojo (10-dic-2026)

## Qué pasó

- `git fetch origin`: `origin/develop` = `f61ce626`; `HEAD..origin/develop` = **655** (el plan midió 653: develop
  avanzó 2 commits después del sellado).
- `git merge --no-ff --no-commit origin/develop`: conflictos exactamente en los 4 archivos previstos
  (`.env.example`, `CHANGELOG.md`, `database/seeders/RolesSeeder.php`, `tests/Feature/PoliciesCubrenTodoTest.php`).
- Los 4 se resolvieron como dice la Tarea 1 (pasos 3-7), `composer install` salió 0 sin dejar archivos sin stagear,
  Pint `passed` sobre los dos PHP.
- **Verificación 1 → `exit=1`** (registrada en `verificacion.txt`, bloque cerrado). Salida:

```
No syntax errors detected in database/seeders/RolesSeeder.php
No syntax errors detected in tests/Feature/PoliciesCubrenTodoTest.php
### VERIFICAR fin tarea=1 rojo=0 exit=1
```

## Causa (medida)

La condición que falla es `git diff --quiet HEAD MERGE_HEAD -- .githooks/` (todas las anteriores pasan; las dos
posteriores también se comprobaron a mano: `hoy son siete policies` presente, `con las cinco` ausente).

develop cambió `.githooks/pre-push` (+33 líneas) en dos commits que no estaban cuando se midió «hook idéntico»:

```
$ git diff --stat HEAD MERGE_HEAD -- .githooks/
 .githooks/pre-push | 33 +++++++++++++++++++++++++++++++++
$ git log --oneline HEAD..MERGE_HEAD -- .githooks/
e99d48e8 fix: el hook pre-push exige STRIX_GUARD_MOTIVO para sustituir el esc...
daf21e07 El pre-push rechaza el push de tags salvo HUMAN_OVERRIDE=1
```

- `.githooks/pre-commit` sigue **idéntico** (`git diff --quiet HEAD MERGE_HEAD -- .githooks/pre-commit` → 0), que es
  el hook que corre en el commit del merge.
- Los cambios de `pre-push`: (1b) rechaza push de tags salvo `HUMAN_OVERRIDE=1`; (3b) `STRIX_GUARD_BIN`/`STRIX_GUARD_PIN`
  exigen `STRIX_GUARD_MOTIVO`. Afectan al C1 (push de rama, no de tags), no a la Tarea 1.

## Estado dejado

- `git merge --abort` → 0. Sin `MERGE_HEAD`, `git status --porcelain --untracked-files=no` vacío, HEAD `1fd26103`.
- Sin commit. `vendor/` quedó instalado con el `composer.lock` de develop (no versionado): un `composer install`
  sobre HEAD lo vuelve al lock de la rama si hace falta.
- `verificacion.txt` tiene un bloque cerrado `tarea=1 exit=1` con este comando: una re-corrida en verde del mismo
  comando en serie lo supera; si el plan cambia el comando, ver la nota de la memoria «La compuerta exige el último
  verde» (borrar el bloque y repetir, decisión del arquitecto).

## Decisión que necesita el arquitecto

Re-plan (p. ej. acotar la condición a `.githooks/pre-commit`, o aceptar el `pre-push` de develop como diferencia
esperada y re-medir `HEAD..origin/develop`), re-sellar y relanzar. El constructor no tocó el plan.
