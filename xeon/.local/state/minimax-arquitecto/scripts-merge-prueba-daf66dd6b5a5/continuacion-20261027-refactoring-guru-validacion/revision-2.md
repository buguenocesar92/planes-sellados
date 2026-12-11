**Revisión, ronda 2: la mayoría de los ítems de la ronda 1 quedaron corregidos, pero queda un ítem pendiente**

Contrasté los seis ítems de `revision-1.md` con `diff-incremental.patch`, `verificacion.txt` y `log.txt`. Los commits desde `f309520` son solo de documentación y evidencia (`acda884`). El código y los tests de B y C no cambiaron, y siguen bien.

**Ítems corregidos**
- **Ítem 1 (snapshots `wip/`):** el registro muestra que ahora se usó `git add -A`. En la rama aparecen los 3 hooks vivos, hay 3117 archivos en WIP1 y WIP2, los 7 directorios sin seguimiento están dentro y el `diff --stat main` da 741 archivos. `main` sigue en 843e489 y el stash quedó intacto.
- **Ítem 2 (evidencia de A1/A4/bats):** `desviaciones.md` ahora reconoce el merge y el `checkout --` como incumplimientos del plan. `verificacion.txt` trae A1, el `cmp` y el `readlink` de A4, el `diff --stat` acotado a los 3 hooks y la línea `ok=121 not_ok=0`. El `git apply --check` figura como "NO APLICA" con una aclaración de que ya estaba aplicado. Es aceptable, aunque el "APLICA LIMPIO" de las 12:28 no se puede comprobar.
- **Ítem 3 (D2):** la corrida con `--base 051c30c` está completa. Trae cabecera, alcance, `Hallazgos: 0 ALTO, 0 MEDIO, 16 BAJO` y `exit=0`. Los bloques D1 y D2 tienen encabezados propios.
- **Ítem 4 (`catalog.json`):** no aparece en `diff-incremental.patch` y la causa real quedó documentada (el extractor lo reescribe en cada corrida de sus tests). El `git status` de D4 tampoco lo lista.
- **Ítem 6 (destino del bloque D):** el bloque se replicó en `refactoring-guru-arquitecto/verificacion.txt`. Están registrados D3 (`110 accionables, 0 sugerencias, 133 repos`), el `git status` de D4 y los 103 tests en OK.
- **Ítem 5 (conteos de la matriz):** quedó corregido solo en `hallazgos-manifiesto.md`. Ver el ítem pendiente abajo.

**Ítem pendiente**

1. **`.superpowers/minimax/continuacion-20261027-refactoring-guru-validacion/desviaciones.md`, "Corrección 4": afirmación inexacta.**
   - Dice que "el texto de los dos archivos quedó corregido con estos números".
   - En `observaciones-ecosistema.md` no se corrigió el texto: se borró entera la sección "Cómo leer esta lista". Eso deja el archivo igual que lo genera el script de D3, así que el borrado es válido. Pero no se puso ningún número, y el informe dice lo contrario.
   - **Corrección:** reescribir la Corrección 4 para decir que en `hallazgos-manifiesto.md` se cambió el texto con los conteos reales (110 `sí` / 0 `no` / 23 `-`). Debe decir también que en `observaciones-ecosistema.md` se eliminó la sección con la afirmación falsa para volver a la salida exacta del script de D3.

2. **`desviaciones.md`, "Corrección 3": operación prohibida no declarada.**
   - Para reproducir la causa se ejecutó `git checkout -- api-exports/refactoring-guru/catalog.json`. Las reglas generales del plan prohíben `checkout --`.
   - **Corrección:** añadir una línea que reconozca que ese comando incumplió la regla. Si no hubo cambios de contenido, basta con decirlo.

VEREDICTO: CAMBIOS
