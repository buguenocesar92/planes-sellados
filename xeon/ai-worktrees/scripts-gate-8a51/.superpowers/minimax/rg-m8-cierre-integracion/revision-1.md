Revisé los 4 commits contra el plan. **No encontré ningún ítem que exija cambios.**

**Tarea 1 (`no_analizados` en el auditor):** cumple.
- Los 8 cambios de `audit-ecosistema-patrones.py` están tal como los pide el plan: el campo de `Fila`, el helper, `agregar`, `fila_texto`, `fila_dict`, `exportar_markdown`, el aviso en `main` y el docstring.
- No toca `codigo` ni `todos_fallaron`, así que el exit no cambia.
- Los 6 tests nuevos y el reemplazo de `test_claves_extra_..._y_no_analizados_se_propaga` coinciden con el plan letra por letra.
- El rojo esperado aparece en `verificacion.txt`: los 6 tests de `TestNoAnalizados` fallan (4 por `KeyError`, 2 por aserción). Después la suite da 266 tests OK (skipped=1).
- La reproducción de punta a punta da lo esperado:
  - `roto` sale como `0 (+1 sin analizar)` y `limpio` como `0`.
  - El Markdown trae `- **sin analizar** (1):` y la línea de `rota.py` con su motivo.
  - En el JSON, `roto` trae su lista, `limpio` trae `[]`, y aparece el aviso.
  - `exit=0` en ambos.

**Tarea 2 (`protocol.allow=never`):** cumple.
- La tupla es idéntica en los dos detectores y conserva el orden.
- El comentario lleva la frase pedida y mantiene "MISMO código en ...".
- En el rojo fallan los dos tests nuevos: el de entorno (`None != 'never'`) y el de comportamiento (marcador creado). Con git 2.43 el control positivo sí disparó, así que el test de comportamiento ejercita la regresión de verdad.
- Después del cambio: 268 OK y skipped=1. Ese skip es el que ya existía en la línea base, así que el test nuevo pasa y no se salta.

**Tarea 3 (`--` antes de la ruta):** cumple. El cambio es exacto. El rojo muestra la línea del registro sin `--`, y después quedan 269 OK.

**Tarea 4 (limpieza):** cumple.
- Se borraron el diccionario y su comentario, y queda una línea en blanco antes de "# Lineas propias curadas".
- La firma de `conveniencia_curada` y la rama `elif` quedaron limpias.
- Se quitaron los sufijos `.min` en `universal-pattern-detector` (en `analizar_generico_regex`) y en `pattern-detector.py`. `universal-pattern-detector:1091` sigue intacto.
- La suite sigue con 269 OK.

**Cierre y alcance:**
- `api-exports/` no aparece en el diff ni en ningún commit.
- No hay cambios fuera de las rutas que lista cada tarea.
- `red-team-fuzzer` da exit 1, pero sus 8 ALTO están en tests ya existentes de `strix-guard/` (fixtures `AKIA…`), fuera de este diff.
- El detector con semgrep da exit 0, con 21 BAJO.
- No veo inyección, IDOR, SSRF ni secretos nuevos. Los nombres de archivo que vienen del detector pasan por `_codigo` y `_md` en el Markdown, y en la matriz solo se muestra la cantidad.

**Observaciones que no bloquean:**
- El comando de rojo de 1b corre `TestAgregacion`, pero `test_claves_extra_..._y_no_analizados_se_propaga` está en `TestSalidaSinAuditar`. Por eso su rojo no aparece en `verificacion.txt`. El error es del plan, no de MiniMax. Leyendo el código se ve que habría fallado antes del cambio, porque `fila_dict` no emitía la clave.
- Las salidas de `git status --short -- api-exports`, del grep de 4b y de `git log --oneline -5` no están en `verificacion.txt`. El plan no pedía `tee` para esos comandos, y el diff y `log.txt` confirman lo mismo.

VEREDICTO: APROBADO
