# hefesto-scaffold · traductor-oraculo-proceso (E1, carril 2) — aprobado 30-nov-2026

Rama `feature/traductor-e1` (local, sin push), worktree `~/ai-worktrees/hefesto-traductor-e1`. Commits `77da22e1..cfca3da9`.
Revisó Fable 5.2 (ronda 2; la ronda 1 fueron compuertas mecánicas). Copilot sin disponibilidad, Codex sin cuota,
Gemini sin autenticación: una sola casa. Plan sellado sin crítica externa (DeepSeek sin saldo).

## Qué quedó
- `data-py/src/hefesto_data/traductor/oraculo/`: `arnes.mjs` (carga el dominio TS sin modificarlo, reloj e ids
  deterministas), `sandbox.py` (bwrap sin red, por carga-segura y timeout), `casos.py`, `grabador.py` (dorados
  `dorado-v1`, dos repeticiones, descarta inestables), `cobertura.py` (precondiciones ejercitadas).
- CLI `hefesto-data traducir-oraculo` con `--estricto`; extra `traductor` en `pyproject.toml`.
- `traducciones/pos/oraculo/`: perfil y casos del POS (solo datos sintéticos); los dorados no se versionan.

## Primera medición real (corrida contra `hefesto-pos-source`, que no cambió)
190 dorados · 87/87 precondiciones ejercitadas (100 %) · 0 inestables · 0 afirmaciones fallidas · mismos bytes en dos
grabaciones. pytest completo 1038 pasan (1033 + 5 omitidos sin sandbox/POS), mypy, bandit, ruff y escáneres en 0.

## Sin verificar
- Que las 24 + 35 aserciones del POS estén transcritas fielmente desde los tests del origen (el revisor no podía leer
  ese repo; se apoya en 0 afirmaciones fallidas).
- Los tests que exigen sandbox se omiten en el CI de GitHub; solo corren en el Xeon.

## Deuda para el carril de ajustes
1. `sandbox.py`: la salida del proceso aislado se captura sin tope (un dominio hostil puede llenar memoria).
2. `grabador.py:588` `_huella`: lee `origen / modulo` sin validar contención (`../`) y lanza `OSError` crudo.
3. `cobertura.py:90-92` `_rangos`: no tolera un JSON de cobertura con forma inesperada.
4. Los casos descartados por inestables cuentan como precondición ejercitada; falta test que lo fije o corregirlo.
5. Prefijo de Node: se rechaza `/`, el HOME y ancestros, no otros prefijos dentro del HOME.
6. Casos del POS: longitudes transcritas de forma indirecta; un UUID literal que no detectaría un cambio del contador.
7. Contrato: `nombre_original` y `requiere_step_up_mfa` por operación.

## Notas de proceso
- Dos marcas de `verificacion.txt` las retiró el arquitecto (comandos matados por el límite de tiempo, repetidos en
  verde a continuación). El constructor no editó el registro en este carril.
- El plan se re-selló una vez por un defecto propio (aserción de montajes imposible bajo el HOME).
