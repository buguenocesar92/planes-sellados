# Bloqueo — Tarea 1, paso 1b antes del merge de origin/develop

Fecha: 2026-12-10. HEAD = `bd31624e` (M1, merge de la rama del PR, cerrado). origin/develop = `f61ce626`.

## Salida literal de la guarda

```
$ test -z "$(git diff --name-only HEAD origin/develop -- .superpowers/minimax/mejora-phpstan-baseline/plan.md .superpowers/minimax/mejora-primer-uso/plan.md .superpowers/minimax/mejora-rendimiento-nucleo/plan.md)"; echo rc=$?
rc=1
$ git diff --name-status HEAD origin/develop -- <los 3 planes>
D	.superpowers/minimax/mejora-phpstan-baseline/plan.md
D	.superpowers/minimax/mejora-primer-uso/plan.md
D	.superpowers/minimax/mejora-rendimiento-nucleo/plan.md
```

Antes del primer merge la misma guarda contra origin/develop (HEAD = 5ac20e13) ya daba rc=1 con los mismos tres `D`;
contra origin/feature/mejoras-nucleo-specs dio rc=0.

## Por qué no rodeé la guarda

El plan dice «Medido por el arquitecto el 10-dic: vacío para los dos lados» y «Si sale ≠ 0, bloqueo.md y no mergear».
La guarda compara dos árboles: develop no tiene esos planes, así que siempre salen como `D`. El riesgo que la guarda
quiere detectar (que develop cambie o borre esos planes en un merge de tres vías) no se da:

```
$ git merge-base HEAD origin/develop
672190e611ac6d3129f34cd4de997cd8e85f91a1
$ git ls-tree -r --name-only 672190e6 -- <los 3 planes> | wc -l
0
$ git diff --name-status 672190e6 origin/develop -- <los 3 planes> | wc -l
0
```

Decisión del arquitecto: corregir la guarda (p. ej. `git diff --name-only $(git merge-base HEAD origin/develop) origin/develop -- <planes>`)
en un re-plan, o autorizar el merge. No mergeé develop; las Tareas 2-4 dependen de ese merge y quedan sin construir.
