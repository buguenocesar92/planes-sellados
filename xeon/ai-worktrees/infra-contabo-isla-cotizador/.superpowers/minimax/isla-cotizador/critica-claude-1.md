# Crítica Codex 1 de isla-cotizador (2026-12-04 13:36, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

Encontré un defecto que hace fallar el guion de la tarea 1: `tests/isla-cotizador.bats` se crea pero nunca se agrega al índice. Revisé también las anclas de los reemplazos, `make hooks`, el formato de `verificacion.txt` y el corte del awk del test 2, y están bien. No vi secretos, contacto con servidores reales ni Docker.

**Defecto principal: el archivo nuevo queda sin seguimiento hasta el commit, y eso rompe dos pasos.**

- **Comprobación de archivos cambiados (plan:477).** `git diff --name-only 547c3e6` no lista archivos sin seguimiento. La salida queda en `group_vars/contabo/vars.yml tests/isla-calify.bats tests/islas-entrada.bats tests/multi-servidor.bats `, sin `tests/isla-cotizador.bats`. Por eso `verificar.sh` anota `exit=1`, falla el `grep -qF 'exit=0'` de plan:478 y se escribe `bloqueo.md`.
- **Commit (plan:480).** Aunque se corrigiera lo anterior, `git commit --only -- … tests/isla-cotizador.bats` sobre un archivo sin seguimiento termina con `pathspec … did not match any file(s) known to git`. Los demás guiones de `_planes` hacen `git add` antes de `commit --only` por esto mismo (`carril.sh:10`, `commit-av.sh:5`).
- **La prueba en seco no lo detectó (plan:33-35).** Solo corrió `bats`, ni la comprobación de diff ni el commit.

**Contradicción menor entre el cuerpo y el guion.** El cuerpo dice «literal», pero su bloque empieza con `# tests/isla-cotizador.bats` antes del shebang (plan:46-47). El guion escribe el archivo sin esa línea (plan:280-281). En la ejecución manda el guion, pero el bloque del cuerpo no es el contenido real del archivo.

1. plan:471-472 (guion, justo después de `PY` y antes de `~/bin/carga-segura isla-cotizador-espera -- true`): agregar la línea `git add -- tests/isla-cotizador.bats`. También agregar a la Tarea 1 del cuerpo (después del script Python, plan:238-240) el paso «`git add -- tests/isla-cotizador.bats` (archivo nuevo: sin esto `git diff --name-only 547c3e6` no lo lista y `git commit --only` lo rechaza por pathspec)».
2. plan:46: borrar la línea `# tests/isla-cotizador.bats` del bloque del cuerpo, para que coincida con lo que escribe el guion en plan:280-378.

VEREDICTO: OBJECIONES
