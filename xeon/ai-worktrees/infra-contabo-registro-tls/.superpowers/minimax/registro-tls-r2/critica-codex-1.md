# Crítica Codex 1 de registro-tls-r2 (2026-12-04 02:12, codex exec read-only; excepción Brain 4-dic: agy sin sesión)

1. `.superpowers/minimax/registro-tls-r2/plan.md:109-111`: los verdes `isla-portal-tunel.bats`, `registro-tls-islas.bats` y `yamllint` pasan también antes del merge; no comprueban la presencia de `ASISTENTE_APAGADO`. Corrección exacta: añadir una verificación de ese campo en `islas/portal.yml` y ambos ejemplos, por ejemplo:

   ```bash
   bash $S/verificar.sh registro-tls-r2 1 '~/bin/carga-segura registro-tls-r2-t1b -- python3 -c "from pathlib import Path; fs=[\"islas/portal.yml\",\"docs/islas-portal-preparacion-ejemplo.yml\",\"docs/islas-portal-corte-ejemplo.yml\"]; assert all(\"ASISTENTE_APAGADO: \\\\\"true\\\\\"\" in Path(f).read_text() for f in fs)"'
   ```

2. `.superpowers/minimax/registro-tls-r2/plan.md:121-122`: `universal-pattern-detector` no analiza YAML ni Bats, y excluye `tests/`; por tanto no inspecciona los archivos que cambia este merge y puede quedar verde sin la resolución. Corrección exacta: cambiarlo por `universal-pattern-detector --with-semgrep --todo .`.

3. `.superpowers/minimax/registro-tls-r2/plan.md:136-139`: se exige que los tres jobs estén en `pass`, pero el propio plan afirma que `Tests (bats)` seguirá rojo por `not ok 584` hasta que entre #76; el bloque remoto no puede completar ahora. Corrección exacta: exigir los tres `pass` solo después de que #76 entre en `feature/hefesto-desplegar`, y declarar r2 incompleto para el cierre remoto mientras tanto.

VEREDICTO: OBJECIONES