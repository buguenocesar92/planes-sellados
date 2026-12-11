**Revisión ronda 1 — parches-agrupados**

Sin ítems de CAMBIOS. Revisé por lectura el diff, el log y `verificacion.txt` contra el plan sellado; no ejecuté nada.

- **Alcance:** el diff desde `f995664` contiene solo los cuatro archivos permitidos (`agrupar-parches` en modo 100755 y los tres de `tests/`). No hay cambios en `ci-xeon/**`.
- **Fidelidad al plan:** el script coincide con el código de referencia de la Tarea 1 más las dos variables y el bloque `--aplicar` de la Tarea 2. El ayudante y las dos suites son transcripción de los tests del plan, sin aserciones debilitadas ni `skip` añadidos.
- **Commits:** dos, uno por tarea, con los mensajes exactos del plan y sin atribución a IA. Las líneas por commit (224 + 44 = 268) cuadran con Tarea 1 y Tarea 2.
- **Verificación:**
  - Rojo de la Tarea 1: 0 de 14, como espera el plan.
  - Rojo de la Tarea 2: 1 de 10, solo pasa la guarda de fsmonitor, como espera el plan.
  - Verdes: 14 ok y 24 ok con `shellcheck -x`, exit 0.
  - Final: exit 0, con los rojos de la suite completa iguales a `linea-base-rojos.txt`.
  - Escáneres: `red-team-fuzzer` 0 ALTO / 0 MEDIO y `universal-pattern-detector` 0 hallazgos.
- **Criterio «sin push, fetch ni gh»:** el patrón del plan (`git[^|]*(push|fetch)|\bgh `) no aparece en ninguna línea del script, comprobado leyendo el diff (MiniMax no corrió ese `grep`).
- **Seguridad:**
  - Nombre de repo validado por regex antes de formar rutas.
  - Entidad cerrada a `muni|personal`, con `realpath` y `git-common-dir` para que un enlace no cruce entidades.
  - Enlaces simbólicos en `.github` fallan cerrado.
  - `GIT_*` heredados se anulan y fsmonitor queda neutralizado.
  - Sin secretos: el fixture solo lleva la referencia `${{secrets.COMPOSER_GH_TOKEN}}`, sin valor.

Observaciones que no bloquean:

1. **Verificación final partida en tres.** MiniMax corrió bats + línea base, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` como tres llamadas separadas a `verificar.sh`, y los escáneres sin `~/bin/carga-segura`. El plan los encadena en un solo comando. La salida esperada (exit 0, rojos iguales a la línea base, 0 ALTO) se cumple en las tres, así que no lo cuento como discrepancia.
2. **El detector de patrones no dice nada aquí.** Reporta «0 archivos analizados» porque no analiza shell; no es fallo ni aprobación. La evidencia real para este diff es shellcheck, bats y el fuzzer.
3. **`archivos.txt` no corresponde a este diff.** Lista cerca de 300 rutas, entre ellas `ci-xeon/cve-merge-gate` y el propio `plan.md`, así que parece calculado contra una base anterior a `f995664`. `diff.patch` y `log.txt` son coherentes entre sí y solo muestran los cuatro archivos; conviene corregir cómo se genera ese listado en el script de revisión.

VEREDICTO: APROBADO
