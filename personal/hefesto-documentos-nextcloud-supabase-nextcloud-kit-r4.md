# hefesto-documentos-nextcloud-supabase — nextcloud-kit-r4

- Fecha: 2026-12-10
- Revisión: APROBADO por opus (revision-1). Las cuatro objeciones de r3 quedaron resueltas.
- PR: https://github.com/Hefesto-spa/hefesto-documentos-nextcloud-supabase/pull/4, de `feature/integracion-kit-20261208` a `develop`.
- CI: en verde (4 checks: compose, sintaxis, pruebas y secretos; análisis de vulnerabilidades y secretos).
- Merge: no. Respaldos, zona sensible; queda para César.

## Qué se hizo (orden 1→3→4→2→final)

- Tarea 1: casos 13 y 14 de bats. El rojo se mostró de dos formas: sobre el código viejo `e43ecda` y con una mutación de `restore.py`, en la que el caso 14 detecta que el dump no llega a `pg_restore`. El verde dio 14 ok, con el caso 10 en skip.
- Tarea 3: la prueba real `tests/prueba-restauracion-real.sh` terminó en `PRUEBA REAL OK` con exit 0. Antes se comprobaron las precondiciones LIBRE y SUBREDES_LIBRES; después, la limpieza (LIMPIO).
- Tarea 4: el catálogo describe los 14 casos y la prueba real (`d53c990`).
- Tarea 2: `restore.py` pasa ruff (`1a1b056`).

## Riesgos

- La prueba real usa Docker y se corrió en local. La CI no ejecuta el ensayo real.
- `bfc423d` modifica `docs/CONTRATO-RESPALDO.md`. Es trabajo ajeno y se aceptó como base.
