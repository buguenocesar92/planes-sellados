**Revisión, ronda 1: implementación de MiniMax contra el plan sellado**

Las Tareas B y C están bien. El código coincide con el plan carácter a carácter: `pattern-detector.py` pasos B2.1–9, `audit-ecosistema-patrones.py` pasos C4.1–4, y los tests `test_detector_secundario.py`, `test_audit_ecosistema.py` y `test_catalogos_sincronizados.py`. Cumplen sus criterios de aceptación. Las fases roja y verde que registró MiniMax cuadran con lo que el plan esperaba: 4 fallos en B1, 4 en C3, y luego todo en verde.

Los cambios de conteo están documentados y son coherentes con el estado real: 24 tests en `test_detector_rules` y 70 de base más 33 nuevos, total 103. También está documentado el fallo de `discover -t .`. No veo problemas de seguridad en el código. Los problemas están en la Tarea A, en la evidencia de la Tarea D y en un archivo fuera de alcance.

1. **`.superpowers/minimax/continuacion-20261027-refactoring-guru-validacion/desviaciones.md:25`, snapshot hecho con `git add -u` en vez de `git add -A`.** En A3 y A6 el plan pide `git add -A`. Con `-u` los archivos sin seguimiento no entran en el snapshot. Según el diagnóstico, la copia viva `/home/cesar/.config-claude/hooks/arquitecto-*.sh` está precisamente sin seguimiento. Entonces `36ae825` (WIP1) y `17adbf4` (WIP2) probablemente no guardan esos hooks ni el resto del trabajo ajeno sin seguimiento, y la rama `wip/` no cumple su función. El criterio A.3 queda solo en apariencia.
   **Corrección:** comparar `git ls-tree -r --name-only wip/main-sin-commitear-20261027` con las líneas `??` de `/tmp/tareaA/status-antes.txt`. Si falta algo, rehacer los snapshots exactamente como dicen A3 y A6 (índice temporal, `git add -A`, `commit-tree`, `git branch -f`) y registrar en `verificacion.txt` la salida de `git diff --stat main wip/main-sin-commitear-20261027`, que debe listar todas las rutas de `status-antes.txt`.

2. **`desviaciones.md:19-23` y `verificacion.txt:363-413`, operaciones prohibidas en la Tarea A y falta la evidencia de A1/A4.**
   - Se hizo un merge de `feature/minimax-patron-arquitecto` (sección "Fuera de alcance" del plan) y luego `git checkout wip/... -- .` sobre el working tree de `main`. Las reglas generales prohíben expresamente `checkout --`.
   - El stat del commit `f606a78` muestra 5 a 6 líneas añadidas y 2 quitadas por hook. Sin la salida de A1 no se puede comprobar que el cambio sea solo mover `entrada="$(cat)"` y añadir comentarios.
   - Tampoco están en el registro:
     - el `cmp` previo entre los hooks vivos y la skill;
     - la salida `VIVO`/`NO COINCIDE` de `readlink`;
     - `git apply --check`;
     - la línea `1..N` de bats;
     - una explicación de los valores `1/19/26` en `verificacion.txt:408-411`.

   **Corrección:** añadir a `verificacion.txt` la salida literal de:
   - el bucle de A1 (líneas añadidas y quitadas por hook);
   - el `cmp` y el `readlink` de A4;
   - `git -C /home/cesar/.config-claude diff --stat` acotado a los 3 hooks de la skill, para comprobar que el `checkout -- .` no dejó otro contenido;
   - el `tail -5` de bats.

   Además, reconocer en `desviaciones.md` que el merge y el `checkout --` incumplieron reglas explícitas del plan. Ahora mismo aparecen como si fueran un simple rodeo.

3. **`verificacion.txt:1001-1027`, verificación D2 del detector incompleta y con la base equivocada.** El plan pide `./universal-pattern-detector --with-semgrep --base 051c30c .`.
   - La única corrida completa (`verificacion.txt:49-361`, "diff contra cc5e2d0") se hizo sobre el código anterior a B: `pattern-detector.py` aparece con 997 líneas y `main` en la línea 909.
   - La corrida posterior usa `--base 386e490` y solo se registró la cola. No aparecen la cabecera, el alcance ni la línea `Hallazgos: ...`, así que no hay forma de comprobar el "0 ALTO" que se afirma en `verificacion.txt:1044`.
   - Además, el bloque de D1 está intercalado con el de D2 (`verificacion.txt:684-724`): la matriz del auditor quedó bajo el encabezado del detector, y la sección "corrida end-to-end" (`verificacion.txt:631`) está vacía.

   **Corrección:** volver a correr `./universal-pattern-detector --with-semgrep --base 051c30c . 2>&1; echo "exit=$?"`, sin otros procesos escribiendo a la vez en el archivo, y añadir la salida completa. Si la salida de D1 no se puede rehacer, dejar anotado en `verificacion.txt` que la matriz de las líneas 724-860 es la de D1.

4. **`api-exports/refactoring-guru/catalog.json:6`, archivo fuera de alcance modificado.** El plan prohíbe tocarlo. El campo `generado` cambió a `2026-10-27T15:55:49Z`, es decir, a las 12:55:49 hora local, en medio de esta sesión (D empezó a las 12:40 y los commits son de las 12:56). Eso contradice `desviaciones.md:98-99` ("modificado desde antes de esta sesión").
   **Corrección:** averiguar qué lo regeneró (por ejemplo, si algún test del extractor escribe en el archivo versionado). Si fue este trabajo, devolver el archivo a su contenido de HEAD y no incluirlo. En cualquier caso, corregir la afirmación de `desviaciones.md:98-99` con la causa real.

5. **`.superpowers/minimax/refactoring-guru-arquitecto/observaciones-ecosistema.md:8-9` y `hallazgos-manifiesto.md:38`, afirmación falsa sobre la matriz.**
   - `observaciones-ecosistema.md` dice "las 133 filas salen `sí`".
   - `hallazgos-manifiesto.md` dice "`sí` en las 130 filas con datos".
   - La propia matriz (`verificacion.txt:746, 760, 763, 774…`) tiene muchas filas con `-`: repos con 0 smells como demo-engine, configsync u ordenia, además de las 3 filas con error.

   **Corrección:** cambiar el texto por "todas las filas con al menos un hallazgo salen `sí`; las filas con 0 smells o con error salen `-`", poniendo el número real de cada grupo. Añadir también a `verificacion.txt` la línea de conteos que imprime el script de D3, que el plan espera y que no está registrada.

6. **`verificacion.txt:683`, registro de D en un archivo distinto.** La Tarea D pide añadir la salida a `.superpowers/minimax/refactoring-guru-arquitecto/verificacion.txt`. Ese archivo no está en el diff: todo se escribió en el `verificacion.txt` de la continuación.
   **Corrección:** documentar este cambio de destino en `desviaciones.md`, o añadir también el bloque de D al archivo que indica el plan. Registrar además la salida de `git status --short` de D4.

No pido cambios por los 8 ALTO de `red-team-fuzzer` (`verificacion.txt:1-48`). Están en `strix-guard/tests/`, que el plan deja fuera de alcance. Además son fixtures de prueba, ya estaban en la base `051c30c` y se reportaron como pide D2. El criterio D.4 choca con esas exclusiones del plan, y la decisión queda para César.

VEREDICTO: CAMBIOS
