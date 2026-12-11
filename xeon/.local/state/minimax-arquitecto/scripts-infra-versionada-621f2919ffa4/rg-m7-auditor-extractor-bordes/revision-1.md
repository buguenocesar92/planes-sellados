Ya revisé el plan, verificacion.txt y el diff completo. Abajo está el veredicto.

**Revisión ronda 1: rg-m7-auditor-extractor-bordes**

Contrasté el diff con cada tarea del plan. Además del plan y verificacion.txt, el diff solo toca `audit-ecosistema-patrones.py`, `extract-refactoring-guru.py`, `tests/test_audit_ecosistema.py`, `tests/test_extract_robustez.py` y `tests/test_extract_refactoring_guru.py`. `archivos.txt` lista muchos más archivos (strix-guard, zips-a-github…), pero ninguno tiene hunk en `diff.patch`. Tampoco hay cambios en `universal-pattern-detector`, `pattern-detector.py` ni `api-exports/`.

- **T1 (A1):** `escanear_repos` ahora pasa por `_dentro_de(raiz_ecosistema, entrada)` y avisa sin revelar a dónde apunta el symlink. `construir_repos` le pasa `avisos`. El test coincide literalmente con el plan.
- **T2 (A2):** `_entero_positivo` está hecho. `--manifest` tiene `default=None` y, si se pide uno que no existe, sale con 1 antes de invocar el detector. Se avisa cuando no hay repos. `correr_en_proceso` y `cargar_auditor` están como dice el plan, y el docstring también.
- **T3 (A3):** se acumula `codigo = 2` y `todos_fallaron` devuelve 3 antes. El docstring explica la precedencia.
- **T4 (A4):** `_sin_control` neutraliza las categorías `Cc/Cf/Zl/Zp` y añade `import unicodedata`. Los tests prueban por separado `_md`, `_celda`, `_codigo` y el reporte exportado.
- **T5 (E5):** las constantes se comparten, `_regex_de_plantilla` usa `fullmatch` y `MARCAS_PLACEHOLDER` ya no existe (el grep sale vacío).
- **T6 (E4):** `PROBLEMA_HTML_ANIDADO` está definido. El `try` va en el validador y en los dos bucles de `construir_catalogo`, y `origen_html` se agrega después de extraer.
- **T7 (E6):** se resuelve el symlink con `realpath` y el modo queda con tope `MODO_MAXIMO`.
- **T8 (E3):** `_error_de_escritura` cubre `servir_snapshot` y `main`. El docstring del código 1 está actualizado.
- **T9 (E2):** `publicar` sale temprano si la salida no es la por defecto. Los cuatro tests existentes se ajustaron como pide el plan, y la ayuda de `--out` y el docstring también.
- **T10 (E1):** se añadió `_avisar_cache_incompleta` y hay un fallback al snapshot en modo live después de `problemas_del_catalogo`. Los tests nuevos usan `OSError` y `ModuleNotFoundError`, y se ajustó el test de 20 patrones y 15 smells.

**Verificación:** en cada tarea, verificacion.txt muestra primero el rojo esperado (con los mensajes de fallo que predice el plan) y después el verde, con los conteos 189, 192, 193, 196, 201, 204, 207, 210, 211 y 213, todos `OK (skipped=1)`. El rojo no puede salir de un diff que no lo genere; por ejemplo, el traceback de T8 cita `_escribir_atomico` en `mkdir`/`mkstemp` sin `try`, que es el código anterior al cambio. Los resultados finales son consistentes:

- `--dry-run-check` termina con `RESULTADO: OK (22 patrones, 23 smells)` y `exit=0`.
- `--limit 0` termina con `exit=1`.
- El detector principal termina con `exit=0`, sin hallazgos ALTO ni MEDIO.
- El fuzzer termina con `exit=1`. Todos sus hallazgos son literales `AKIA…` en `.bats` de `strix-guard/tests`, ya existentes y fuera del alcance de este plan. Queda registrado, que es lo que el plan exige.
- Hay 10 commits de fix más el chore.

**Seguridad:** no encontré inyección, IDOR ni SSRF, ni secretos en el código cambiado. La contención de symlinks y la neutralización bidi quedan cubiertas por tests de comportamiento reales.

**Observaciones que no bloquean:** `anexo-coordinador.md` y `construccion-1.log` no están commiteados, pero son artefactos del coordinador y no entran en el alcance de los commits.

VEREDICTO: APROBADO
