**Revisión ronda 3 — postgres-por-omision**

No hay ítems de CAMBIOS. El diff incremental está vacío: no hay commits después de `ebbea40f` y el árbol está limpio, así que el código es el mismo que aprobó la ronda 2. No ejecuté nada; contrasté el plan, `verificacion.txt` y el código actual.

**Ítems de la revisión anterior**
- La revisión 2 no dejó ítems de CAMBIOS, así que no hay nada [REPETIDO].
- El arreglo de la ronda 1 sigue en pie: `tests/Generador/Nucleo/ArquitectoTest.php:209-218` usa `Process` con argumentos en arreglo, sin `shell_exec`.

**Verificaciones (`verificacion.txt`)**
- Están todas las marcas que pide el plan para las tareas 1 a 5 y la final, cada una con su `fin`; no hay bloques interrumpidos.
- Los rojos fallan por el motivo esperado y los verdes salen con 0.
- En la tarea final:
  - Pest de `tests/Generador` más PHPStan: `[OK] No errors`, salida 0 (`:1783-2633`).
  - Pint con `git diff --exit-code`: salida 0 (`:2634-2636`).
  - `unittest` del arnés: 29 tests OK (`:2637-2643`).
  - `universal-pattern-detector`: salida 0, solo hallazgos BAJO de diseño que el plan ya descartó (`:2662-2839`).
  - `red-team-fuzzer`: salió con 1 (`:2644-2661`) y, tras el arreglo, con 0 y «0 ALTO, 0 MEDIO» (`:2857-2864`). El último resultado es el verde.

**Contraste propio de la zona sensible**
- Releí `generador/Consola/ComandoProvision.php:246-334` contra el contrato: el orden de las comprobaciones y los mensajes coinciden.
- `--proyecto` vacío se rechaza, y un enlace simbólico en cualquier componente de la ruta también (`realpath` distinto de la ruta absoluta).
- La lectura está acotada a 1 MiB + 1 byte y los archivos enlazados se descartan.
- Ningún error repite el slug, el nombre ni el motor leídos del archivo.
- No hay secretos en el código ni ejecución por shell.

**Observaciones no bloqueantes (siguen de la ronda 2)**
1. La suite completa y el Pint final corrieron antes de `ebbea40f`; después solo se repitieron `ArquitectoTest` y el escáner. El commit toca un único archivo de test, que PHPStan no analiza (`phpstan.neon:30-37` no incluye `tests/`), y su formato se ve conforme. Conviene repetir `vendor/bin/pint --dirty --format agent` y `git diff --exit-code -- "*.php"` antes de cerrar la rama.
2. `verificacion.txt:1500-1502` tiene una marca `rojo=1` con `exit=0`, porque el comando rojo se repitió con el código ya escrito. El rojo real está en `:1413-1421`. Es ruido de bitácora.
3. Los bloques verdes de Pest reportan «warnings» en vez de «passed», también en los rojos previos al código, así que viene del entorno del worktree. La corrida final trae además «1 risky» sin identificar.

VEREDICTO: APROBADO
