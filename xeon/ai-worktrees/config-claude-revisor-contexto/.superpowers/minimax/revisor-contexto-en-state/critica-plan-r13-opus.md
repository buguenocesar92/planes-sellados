**Crítica del plan `revisor-contexto-en-state` (v13): una objeción que bloquea la ejecución**

Lo contrasté con el código y casi todo cuadra. La única objeción es una contradicción interna que un implementador sin criterio propio no puede resolver.

1. **Las reglas del humo sobre cuándo escribir `bloqueo.md` se contradicen (plan.md:126 frente a plan.md:131).**
   - **El conflicto.** La línea 126 dice: si en el evento `init` aparece cualquier herramienta además de `Glob,Read`, «se escribe `bloqueo.md` con la lista `h` y la salida completa». La línea 131 dice que `bloqueo.md` se escribe **solo** si `rc=124` o si la salida nombra una opción rechazada, y que «cualquier otra respuesta… se anota como pendiente, sin `bloqueo.md`». Si la CLI devuelve `rc=0`, responde «OK» y el `init` trae, por ejemplo, `Glob,Read,TodoWrite`, el plan da dos órdenes opuestas.
   - **Por qué importa.** El caso de la 126 es el que demuestra que la defensa de fondo (`--tools`) no funciona, y es el riesgo que motiva todo el plan. Además, `bloqueo.md` hace que `revisar` salga con 1 (`claude-arquitecto.sh:1122-1125`). Según cuál regla aplique el implementador, la revisión se detiene o el hallazgo de seguridad queda como un simple «pendiente».
   - **Corrección exacta.** En la línea 131, cambiar «`bloqueo.md` (con la salida) se escribe **solo** si `rc=124` o si la salida nombra una opción o herramienta rechazada (…)» por: «`bloqueo.md` (con la salida) se escribe **solo** si `rc=124`, si la salida nombra una opción o herramienta rechazada (`grep -qiE 'unknown option|invalid tool|not a valid tool|error: option'`), o si el evento `init` trae herramientas distintas de exactamente `Glob,Read` (criterio de la línea anterior)».
   - Para que el orden de evaluación quede claro, agregar a la línea 126: «Esta comprobación se hace antes que la de cuota y la de la respuesta: si falla, manda `bloqueo.md` aunque `rc=0`».

**Lo que contrasté y está bien:**
- **Líneas citadas:** coinciden con el código.
  - `claude-arquitecto.sh`: `:632` (`PROHIBIDO`), `:629-631`, `:652` (`"$@"` de `git_seguro`), `:686` (`ROL_REVISOR`, que contiene «es un ítem de CAMBIOS.» seguido de «Si un ítem ya estaba…»), `:1130-1135`, `:1144`, `:1232` y `:1241`.
  - `proveedores.sh`: `:78-79`, `:116-117`, `:527-528` y `copilot_context` `:718-736`.
  - `minimax-construye.sh:17` dice «se le antepone».
- **`_copilot_redactar`** (`proveedores.sh:586`, `:598-602`): convierte `rut_9.876.543-2.txt` en `rut_[RUT].txt`, como espera ra2.
- **Las suites apagan la compuerta de entrega** (`ARQ_COMPUERTA_ENTREGA=0`, `aislar.bash:29`). Así ra2 y ra4 pueden salir con 0 aunque `verificacion.txt` solo traiga «ok 1», igual que el test existente de `claude-arquitecto.bats:220-233`.
- **Helpers de `respaldo.bats`:** `arg_tras`, `args`, `responder`, `crear_clave` (`:602`), el test de `:245` (llamada 1 de `claude-switch` = MiniMax meticuloso, llamada 2 = crítico), el de `:383` (salida 4) y el de `:617` (`claude 3` = `claude-api`) existen y sirven a ra1b, ra1c y ra3b tal como están escritos.
- **`copilot-contexto.bats`:** `STATE` está en `:16` y `CTX` en `:58`. Declara `bats_require_minimum_version 1.5.0`, así que `run -1` es válido.
- **ra4 falla en rojo por la razón correcta.** «uno\n» y «dos\n» miden lo mismo, así que git tiene que comparar contenido y pasa por el filtro `clean`. La negación del grep en el paso (b) solo da rojo si falla la aserción `[ ! -e "$MARK" ]`.
- **El texto nuevo de `ROL_REVISOR` no lleva comillas simples**, así que no rompe el literal.
- **`SKILL.md:45`** termina exactamente con la frase ancla que usa el plan.

**Lo que no verifiqué:**
- No pude correr grep ni bash en esta sesión, así que no confirmé el conteo `0` del paso (d) ni que `PROHIBIDO` no se lea en otros scripts además de `proveedores.sh`.
- Tampoco confirmé la forma exacta de `--tools` en la ayuda de la CLI. El propio plan lo comprueba con su paso de verificación.

CRITICA: OBJECIONES
