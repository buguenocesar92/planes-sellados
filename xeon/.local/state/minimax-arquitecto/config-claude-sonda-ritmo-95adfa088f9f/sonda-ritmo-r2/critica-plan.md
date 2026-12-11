# Crítica del plan `sonda-ritmo-r2`

Comparé el plan con `minimax-construye.sh`, `minimax-cuentas.sh`, `comun.sh`, `tests/minimax-cuentas.bats`, `tests/aislar.bash` y `hooks/guard-bash.sh`. Lo comprobado está bien:

- **Rangos de línea:** `:108-138`, `:148-191`, `:150`, `:166-172`, `:123-128` y `:82` coinciden con el código.
- **Exportaciones de identidad git:** `GIT_AUTHOR_*` se exporta en `:82-83`, así que el test de lista blanca no depende del shell de quien lo corre.
- **Expresión regular:** traza bien los nueve casos nuevos y no altera las regresiones `:555`, `:575` ni `:593`.
- **Mock `claude`:** no hay otro mock `claude` en la suite.
- **Sonda:** no lee `MINIMAX_API_KEY` ni `ANTHROPIC_BASE_URL`, así que los valores falsos del test nuevo no cambian el camino hasta `respaldo_claude`.

Objeciones:

1. **Nota desactualizada que contradice el paso 2 (líneas 194-195 del plan).** Dice «El JSON del primero es la forma real de la API … El segundo es regresión: hoy pasa». Ninguna de las dos cosas es cierta:
   - El primer test es `'Token Plan usage limit reached (2056)'`, no JSON.
   - El segundo (`'  (2056)  '`) hoy **no** pasa, porque `re_api` en `minimax-construye.sh:150` exige prefijo o 429/402.

   El paso 2 dice que fallan los ocho de corte. Con la regla «si un test es contradictorio, parar» (plan:57), el constructor puede bloquearse. **Corrección:** sustituir la nota por «El JSON del séptimo (`sin status_code`) es la forma real de la API: fixture `PLANRL`, `tests/minimax-cuentas.bats:47`. El noveno (`prosa que empieza por …`) es regresión: pasa hoy y debe seguir pasando con las alternativas ancladas al final de línea.»

2. **Fuga de secretos en la evidencia del rojo de la Tarea 2.**
   - **Qué pasa:** el mock nuevo hace `env > "$T/claude.env"`. Con el código actual, el respaldo hereda todo el entorno de quien corre bats salvo las 8 variables de `minimax-construye.sh:125-127`. El test, a su vez, usa `if grep -E '^(ANTHROPIC_|CLAUDE_CODE_|MINIMAX_|GH_TOKEN=|GITHUB_TOKEN=)' …` sin `-q`, así que imprime las líneas completas `NOMBRE=valor`.
   - **Qué se filtra:** el test solo pisa algunas variables con valores falsos. Las demás llegan con su valor real, por ejemplo `CLAUDE_CODE_OAUTH_TOKEN` u otras `MINIMAX_*` de la sesión del constructor.
   - **A dónde llega:** bats muestra la salida del test que falla, `verificar.sh` la guarda en `verificacion.txt`, y ese archivo viaja al revisor externo (Copilot).

   **Corrección (las tres cosas):**
   - En el mock, volcar solo nombres y los tres valores que se verifican: `compgen -e | sort > "$T/claude.env.nombres"; printf 'HOME=%s\nCLAUDE_CONFIG_DIR=%s\nARQUITECTO_ESTRICTO=%s\n' "$HOME" "${CLAUDE_CONFIG_DIR-}" "${ARQUITECTO_ESTRICTO-}" > "$T/claude.env"`.
   - En el test, buscar sobre `claude.env.nombres` con anclas de nombre (`^(ANTHROPIC_|CLAUDE_CODE_|MINIMAX_)`, `^GH_TOKEN$`, `^GITHUB_TOKEN$`, `^VARIABLE_AJENA_PRUEBA$`, `^PATH$`, `^GIT_AUTHOR_NAME$`), siempre con `grep -q`, o imprimiendo solo el nombre.
   - Agregar al plan la regla: «ningún test imprime valores del entorno».

3. **`env > archivo` choca con el hook y quizá con los escáneres.**
   - **Hook:** `hooks/guard-bash.sh:54-57` rechaza cualquier comando Bash con una línea `^env >`. Si el constructor escribe el `.bats` con un heredoc por Bash en vez de usar Edit, el hook lo bloquea.
   - **Escáneres:** un volcado de entorno es el tipo de patrón que `red-team-fuzzer` o `universal-pattern-detector` podrían marcar como ALTO, y eso rompería los pasos 3 y 4 de la Tarea final. No lo comprobé.

   **Corrección:** la variante `compgen -e` + `printf` de la objeción 2, que no contiene `env >`. Además, indicar explícitamente «editar el `.bats` con la herramienta de edición, no con heredoc por Bash».

4. **Faltan dos de los cuatro patrones aislados que exige `revision-6.md:1`.** La revisión pide detectar sin prefijo `(2056)`, `usage limit reached`, `(1008)` e `insufficient balance`. El plan prueba `(1008)` solo dentro de JSON y `usage limit reached` siempre con `(2056)` al lado, así que la rama `*"usage limit reached"*` del `case` (`:169`) nunca se ejercita sin el código. Un revisor puede volver a pedir CAMBIOS por eso. **Corrección:** añadir dos tests al paso 1 y al filtro del rojo:
   - `vigilancia: una línea que es solo '(1008)' corta y rota de cuenta`: el mock con KEY-A/KEY-B como en el test de `:539`, KEY-A imprime `(1008)` y luego `exec sleep 30 3>&-`. Se espera status 0, `usadas = KEY-A,KEY-B`, `marca principal` no vacía y `sin_saldo (1008) detectado en la salida` en el log.
   - `vigilancia: una línea sin prefijo 'Usage limit reached' sin código corta con 8`: `stub_cuelga_corto 'Usage limit reached'`, status 8 y `limite_plan (2056) detectado en la salida`.

   Actualizar el conteo a «diez de corte» y el patrón `-f` del rojo a `"sin prefijo|es solo|sin código|status_code 1008|status_code 2056|sin status_code"`.

5. **Ubicación ambigua del helper `stub_cuelga_corto`.** El bloque de código lo pone antes de los tests, después de `:539`, y la nota de la línea 197 dice «va junto a `stub_cuelga`» (`:503`). **Corrección:** una sola instrucción: «definir `stub_cuelga_corto` inmediatamente después de la función `stub_cuelga` (que termina en `tests/minimax-cuentas.bats:513`); los tests van después del test que termina en `:553`».

6. **El efecto de `env -i` en producción no tiene ninguna compuerta antes de la revisión.**
   - **Qué se pierde:** `env -i` también elimina lo que exporta `comun.sh:27-41` (`ARQ_GLOBAL`, `ARQ_ZONAS_FILE`, `DENEGAR_SENSIBLES`, `REGLA_SECRETOS`) y cualquier límite `CARGA_MAX_*` del entorno, que el respaldo usa a través de `carga-segura`.
   - **Por qué importa:** si `carga-segura` lee topes del entorno, el respaldo correría sin ellos o con los de omisión.
   - **Corrección:**
     - Añadir al paso 0 de la Tarea 2: `grep -n 'CARGA_MAX\|ARQ_GLOBAL' "$(command -v carga-segura)"`. Si `carga-segura` lee alguna variable del entorno, agregarla por nombre a la lista blanca, o escribir `bloqueo.md` y parar.
     - Mover la comprobación manual con la CLI real de «antes del merge local» a «antes de dar por aprobada la revisión».

CRITICA: OBJECIONES
