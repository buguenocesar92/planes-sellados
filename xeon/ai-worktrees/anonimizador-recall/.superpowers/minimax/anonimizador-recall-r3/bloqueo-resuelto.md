# Bloqueo parcial del r3: `make lint` y `make gate` (Tarea 7)

Todo lo demás del plan está implementado y en verde (ver `verificacion.txt`). Solo estas dos verificaciones
de la Tarea 7 no pueden dar `exit=0`, y no por el código del carril.

## Qué falla

`make lint` ejecuta `ruff format --check .`. Esa orden revisa también los bloques de código de los `.md` y
falla con `4 files would be reformatted`:

- `.superpowers/minimax/anonimizador-recall-r2/plan.md`
- `.superpowers/minimax/anonimizador-recall-r3/plan.md`
- `.superpowers/minimax/anonimizador-recall/plan.md`
- `docs/superpowers/specs/2026-12-01-anonimizador-recall-design.md`

Los cuatro son documentos del arquitecto, commiteados antes de esta construcción. `ruff check .` (lint de
verdad) da `All checks passed!` y todos los `.py` están formateados (63 archivos ya formateados).
`make gate` depende de `lint`, así que falla en el mismo punto (`Makefile:13`, exit 2).

## Por qué no lo arreglé

- Los tres `plan.md` están prohibidos de editar.
- El spec es del arquitecto y está fuera de lo que la tarea pide tocar.
- Excluirlos exigiría tocar `pyproject.toml` (`extend-exclude`), que la regla 7 prohíbe.

## Qué hice en su lugar (evidencia en `verificacion.txt`, tarea 7)

- Las piezas del gate corridas por separado: los 18 archivos de tests del `gate` (con
  `HYPOTHESIS_PROFILE=gate`): `2454 passed`; el diferencial `comparar_revisiones origin/main WORKTREE`:
  `REGRESIONES: 0`, 210 mejoras.
- Suite completa: `2796 passed, 16 skipped`.

## Decisión que necesita el arquitecto

Una de dos: (a) pasar `ruff format` a los 4 `.md` o excluirlos en `pyproject.toml`, o (b) cambiar `lint` en el
`Makefile` para que revise solo `*.py`. Con eso `make lint` y `make gate` pasan sin otro cambio.

## RESUELTO (arquitecto, 2-dic-2026)

Se eligió una variante de (a): `pyproject.toml` excluye `.superpowers` y `docs/superpowers` de ruff (987f3f0), porque los planes y specs en Markdown no son código del producto. `make lint` y `make gate` se re-registran en la Tarea 7.
