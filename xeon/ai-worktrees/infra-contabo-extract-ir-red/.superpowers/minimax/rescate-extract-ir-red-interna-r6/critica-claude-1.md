# Crítica Codex 1 de rescate-extract-ir-red-interna-r6 (2026-12-04 11:03, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

Reviso el plan r6 contra el repo y contra `construir-b.py`. No encontré defectos que bloqueen la ejecución.

**Lo que comprobé:**
- **Ancla.** Existe una sola vez, en `tests/isla-red-interna-def.bats:199`, así que el `assert count == 1` se cumple. El texto que inserta el python queda en bash válido. El tercer caso sigue el mismo formato de jq en dos líneas que ya usan las líneas 186-187.
- **Ayudantes.**
  - `config_de` pasa `--arg S "$SECRETOS"` (`tests/red-interna.bash:114`).
  - `SECRETOS=$BATS_TEST_TMPDIR/secretos/calify`, así que `sub("/secretos/calify$"; "/repo/x")` resuelve a `$BATS_TEST_TMPDIR/repo/x`, igual que en el test existente de la línea 181.
  - `preparar_red` crea `ISLA_PROYECTO_DIR=$BATS_TEST_TMPDIR/repo` y no lo borra. `ln -sfn` crea o reemplaza el enlace sin error.
- **El enlace a `/`** solo lo lee `realpath -m` (`isla-desplegar:328`). Ni el `chmod -R` (solo toca `secretos`) ni el `rm -rf` de limpieza de bats siguen el enlace, así que no hay riesgo para el host.
- **Filtro de bats.** `bats -f "sobre / o un enlace hacia /"` solo coincide con el test nuevo. El test de la línea 127 dice «hasta /», no «sobre /». El conteo de 89 variaciones (línea 124) no cambia.
- **Comandos.**
  - Los de `verificar.sh` del guion (líneas 101, 103, 109, 112 y 115) son idénticos a los del cuerpo del plan (líneas 35-36 y 42-44).
  - `tail … | grep exit=0` calza con el formato real de `verificar.sh:179`.
  - `$SLUG` lo exporta `construir-b.py:78`.
  - `make hooks` solo corre `git config` (`Makefile:61-62`) y no ensucia el árbol.
- **Seguridad y alcance.**
  - El guion local no ejecuta docker ni contacta servidores.
  - `carga-segura` no queda anidado.
  - El final remoto está fuera del guion.
  - No hay secretos en el plan.
  - La sección `## Docker permitido` existe y cubre solo el test de paridad en CI.
- **Árbol limpio.** El commit con `--only` sobre un único archivo, seguido de la comprobación final de `git status`, `rev-list` y `diff --name-only`, cuadra.

**Observación (no bloquea):** el diagnóstico (líneas 15-17) da a entender que falta cubrir el bind sobre `/`. Ese caso ya lo cubren `tests/isla-red-interna-def.bats:78` (`source: "/"`) y el bucle hasta `/` del test de la línea 127. Por eso el primer caso del test nuevo repite cobertura, y la mutación de la línea 19 también la habrían detectado los tests existentes. Los casos realmente nuevos son el enlace hacia `/` y `driver_opts.device: "/"`. Conviene corregir esa frase del diagnóstico, pero no impide la ejecución.

VEREDICTO: APROBADO
