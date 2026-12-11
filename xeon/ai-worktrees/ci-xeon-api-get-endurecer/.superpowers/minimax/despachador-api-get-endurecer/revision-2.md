## Revisión ronda 2 — `despachador-api-get-endurecer`

Contrasté `api_get`, `json_valido`, `api_get_guardar`, `jobs_en_cola`, `runners_esperando`, `estado_runner`/`estado_run`, el `gh` falso de `test-prestamo-despachador.bats`, la Tarea 2 completa y `verificacion.txt`.

**Lo que está bien:**
- **Contrato de `api_get`.** Ya no usa `mktemp` y descarta el stderr de `gh`. Siempre llama con `-i`. La caché solo se usa si los dos archivos son regulares, el etag casa con `ETAG_RE`, el cuerpo es reciente y es JSON válido; si es corrupta, se borra.
- **Respuestas.** Un 304 se sirve desde la variable. En un 200, el cuerpo se valida, se imprime primero y la caché se escribe después, en mejor esfuerzo; si algo falla, se limpia el par cuerpo/etag. Un 200 inválido no toca la caché. Los mensajes de error son los del plan.
- **`jobs_en_cola` y `runners_esperando`.** `jobs_en_cola` avisa del repo que no pudo leer y no deja escritas sus cachés. `runners_esperando` devuelve 99 y no lo guarda.
- **Tarea 2.** Los 5 puntos están cumplidos.
- **Evidencia.** `verificacion.txt` trae todo: rojo de T1 (7 de 8 en rojo, el guardia V15 en verde, como prevé el plan), verde de T1, rojo y verde de T2, y la verificación final con 402 tests, shellcheck y los dos escáneres, todo con salida 0. El primer bloque final quedó cortado y se volvió a correr; el segundo ya incluye los tests de `test-app-token-estricto.bats`.
- **Tests de aceptación.** MiniMax no tocó ninguno de los archivos prohibidos.
- **Commits fuera del plan.** `2aa0a03` y `1b011e5` (`app-token.sh`, `vendor/github-app/ORIGEN`) entran en el rango del diff, pero son anteriores al commit del plan (`8f0f74c`) y no son de MiniMax. No los cuento como fuera de alcance de esta construcción.

**Cambios requeridos:**

1. **`despachador.sh:119` (`vuelta_anotar`), `despachador.sh:238` (`api_get_gasto`) y `despachador.sh:137` (`api`): el éxito de `api_get` puede escribir en stderr, y eso reabre la falla nº 2 del diagnóstico.**
   - **Qué pasa.** `printf … >> "$ARCHIVO" 2>/dev/null` no silencia un fallo al abrir el archivo. Bash aplica las redirecciones de izquierda a derecha: si `>>` falla, el mensaje («…/llamadas-vuelta: Permiso denegado») sale por el stderr original, antes de que se aplique el `2>/dev/null`.
   - **Cuándo pasa.** Con `$ESTADO` sin permiso de escritura y `gasto-api` o `llamadas-vuelta` sin crear. Es el mismo escenario que nombra el diagnóstico.
   - **Consecuencia.** `api_get` sale 0 con stderr no vacío, lo que viola el contrato («En éxito, stderr vacío»). `estado_runner` y `estado_run` leen con `2>&1`, así que el mensaje queda delante del JSON. `jq` falla, `estado_runner` imprime una línea vacía, `busy` queda vacío y, por el `${busy:-false}` del llamador, termina en `ocioso` → `apagar_slot` sobre un job sano. V14 no lo detecta porque no mira stderr ni `estado_runner`.
   - **Corrección exacta.** Agrupar para que la redirección de stderr cubra también la apertura:
     - en `vuelta_anotar`: `{ printf '%s\n' "$1" >> "$CUENTA_VUELTA"; } 2>/dev/null || true`
     - en `api_get_gasto` y en `api`: `{ printf '%s\n' "${EPOCHSECONDS:-$(date +%s)}" >> "$CUOTA_GASTO"; } 2>/dev/null || true`
   - **Test.** Va en `tests/test-cuota-propia-menores.bats` o en un archivo nuevo, nunca en `test-llamadas-vuelta.bats`. Debe estar primero en rojo. Con el arnés de `ayuda-cuota-propia.bash`:
     - borrar `gasto-api` y `llamadas-vuelta` y dejar `$ESTADO` en `chmod 500`;
     - `run --separate-stderr api_get <ruta del runner>` → status 0 y `[ -z "$stderr" ]`;
     - `run estado_runner con-cola 77` → `online true`.
   - **Verificación.** Registrar el rojo y el verde con `verificar.sh … < /dev/null` y repetir la verificación final.

VEREDICTO: CAMBIOS
