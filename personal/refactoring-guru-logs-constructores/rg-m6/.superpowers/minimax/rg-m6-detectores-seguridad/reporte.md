# Reporte del constructor: rg-m6-detectores-seguridad

Tareas 1 a 8 implementadas con TDD; la 9 (verificación) queda registrada en verificacion.txt.

Commits (8ef8e01..HEAD):
- 5a2f0f4 T1 S1: core.fsmonitor y filtros neutralizados (GIT_CONFIG_COUNT) en ambos
- d2c2eaa T2 symlinks (mutaciones A, B y C detectadas; diff vacío al revertir)
- 69dd005 T3 S2: nombres no UTF-8
- 5c0fde8 T4 S3: no_analizados + stderr; ErrorUso si falla ls-files en el secundario
- 4885bcf T5 P4: textos de Factory y Adapter
- 93c514f T6 P1/P2: Python por AST en el secundario y una sola RE_HTTP_DIRECTO
- 7a01277 T7 mapas de reglas en el secundario y alias de tipo TS excluidos
- c2905e3 T8 .min.js descartado y .go/.rs en el secundario

Verificación: suite con 229 tests OK (skipped=1). Paridad con 0 discrepancias en las dos tandas. S1 sobre el worktree: "OK: sin marcador".
Detector principal: 0 ALTO, 0 MEDIO, exit 0. red-team-fuzzer: exit 1 por 8 ALTO en fixtures preexistentes de strix-guard/tests/*.bats, ninguno en archivos de la rama.

Desviaciones menores del plan:
- En pattern-detector.py, el comentario del bloque copiado dice "MISMO código en universal-pattern-detector"
  (el del plan diría pattern-detector.py y se referiría a sí mismo). Lo mismo para el comentario de NO_ANALIZADOS.
- T1 rojo: test_principal_archivo ya pasaba antes del cambio (con un archivo explícito no se invoca ls-files/diff).

Deuda (fuera de alcance, señalada por el hook security-guidance):
- git diff recorre submódulos: los filtros declarados en .git/modules/<x>/config no se enumeran
  (core.fsmonitor=false sí llega por entorno). Considerar --ignore-submodules=all o diff.ignoreSubmodules=all.
- Lazy fetch de remotos promisor (GIT_NO_LAZY_FETCH=1), core.sshCommand y core.gitProxy.
- GIT_CONFIG_COUNT exige git >= 2.31 (local: 2.43.0). Con un git más viejo la neutralización no se aplica y no hay aviso.
