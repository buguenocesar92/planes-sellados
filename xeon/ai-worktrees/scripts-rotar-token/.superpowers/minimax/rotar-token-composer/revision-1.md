Ya revisé el plan, `verificacion.txt`, `lib.sh`, el script y las suites. Esta es la revisión de la ronda 1 de 4.

**Lo que sí está bien:**
- La salida de `verificacion.txt` coincide con lo que pide el plan: 22, 40, 52, 65 y 120 tests en verde, con su fase roja previa en cada tarea. Shellcheck quedó limpio en su última corrida y los dos escáneres no reportan nada ALTO.
- Los comandos que el script le pasa a `gh` y `curl` son los del contrato. El token nuevo solo viaja por stdin, `RTC_TOKEN` no se exporta y nada se escribe antes de terminar la verificación.
- El cambio de orden de dos tests de la Tarea 3 (el `run !` pasó al final) está documentado en `bloqueo-resuelto.md` y el plan ya se ajustó. Las aserciones siguen igual de fuertes.
- No veo cambios fuera de `rotar-token-composer/` ni de `.superpowers/`.

**Problemas:**

1. `rotar-token-composer/tests/ayudante.bash:16-17`: el `unset` de `preparar_entorno` no incluye `STUB_GH_CACHE_FALLA`, y el plan exige copiar el ayudante tal cual. Si esa variable viene en el entorno de quien corre la suite, contamina los tests de caché. Corrección: dejar la lista idéntica a la del plan, con `STUB_GH_CACHE_FALLA` antes de `STUB_CURL_CODIGO_PARA`.

2. `rotar-token-composer/rotar-token-composer:364`: puede filtrar el token. El mensaje `opción desconocida: $1` repite el argumento completo. Si César pasa el token suelto (`rotar-token-composer muni-graneros ghp_…`) o como `--token=ghp_…`, el valor sale por stderr, y eso termina en logs de agentes o de timers. El plan dice que el mensaje muestra solo el nombre de la opción y que el token nunca aparece en la salida. Corrección:
   - si `$1` calza `^--[A-Za-z-]+$`, imprimir `opción desconocida: $1 (…)`;
   - si calza `^--[A-Za-z-]+=`, imprimir solo `${1%%=*}`;
   - cualquier otro caso: `error: argumento no reconocido (el token nunca va por argumento: usa --token-archivo)`;
   - salida 2 en los tres casos.
   
   Agregar a `rotar.bats` un test que corra `"$R" muni-graneros "$TOKEN_NUEVO"` y otro con `"--token=$TOKEN_NUEVO"`. Ambos deben salir con 2 y pasar `sin_secretos`, revisando también stderr.

3. `rotar-token-composer/rotar-token-composer:310`: `--dias 08` y `--dias 09` pasan la regex `^[0-9]{1,3}$`, pero `(( d <= dias ))` los lee en octal. Eso da error de aritmética, el script cae en la rama `vigente` y no manda el aviso. Corrección: después de validar en la línea 396, normalizar con `DIAS=$((10#$DIAS))`. Agregar un test en `vencimiento.bats` con la fecha registrada `2026-12-05` y `--dias 08`: debe imprimir `por-vencer … dias=7`.

4. `rotar-token-composer/rotar-token-composer:241`: el filtro jq imprime `(.id | tostring)`. Un id de texto con un salto de línea, como `"1\n2"`, se parte en dos líneas numéricas, cada una pasa la regex `^[0-9]+$` y las dos se borran. El plan exige que el id completo calce. Como el dato viene de la API de GitHub y el borrado se limita a `-R <e>/<r>`, el riesgo es bajo, pero la corrección es simple: emitir `if (.id|type)=="number" then (.id|tostring) else "MAL" end`. Así un `MAL` no calza la regex y marca `caches=fallo` sin borrar nada.

VEREDICTO: CAMBIOS
