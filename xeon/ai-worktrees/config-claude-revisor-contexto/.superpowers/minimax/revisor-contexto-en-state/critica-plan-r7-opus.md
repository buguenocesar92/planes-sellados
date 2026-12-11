## Crítica del plan `revisor-contexto-en-state` (v7)

Contrasté el plan con el código real. Las referencias que cita son correctas:
- `claude-arquitecto.sh`: `:632` (`PROHIBIDO`), `:629-631`, `:686` (`ROL_REVISOR`, con el ancla `es un ítem de CAMBIOS. Si un ítem ya estaba…`), `:1130-1135`, `:1144`, `:1232`, `:1241-1242`, `:652`.
- `proveedores.sh`: `:78-79`, `:116-117`, `:527-528` y `:718-736`.
- `criticos.sh:311` usa `claude_nativo`, así que hereda `--tools` sin tocar nada más.
- `minimax-construye.sh:17` y `SKILL.md:45` dicen lo que el plan afirma.
- Los helpers de los tests existen: `arg_de` en `claude-arquitecto.bats:59`, `arg_tras`/`args`/`responder`/`sin_cuota` en `respaldo.bats:35-46` y `crear_clave` en `:602`.
- Los tests de referencia están donde dice el plan: `:245`, `:383` y `:617`.
- `aislar.bash:29` apaga la compuerta de entrega. Por eso ra2 y ra4 pueden esperar salida 0 con `echo "ok 1"`.
- La redacción de Copilot convierte `rut_12.345.678-5.csv` en `rut_[RUT].csv` (`proveedores.sh:586`, `:600`), así que ra2b es alcanzable.
- La semántica de `--rojo` en `verificar.sh:13` («sale 0 si falló») cuadra con los `! { … }` y con el `! grep -qF "[ ! -e \"\$MARK\" ]"` de ra4. El rojo de ra4 solo cuenta si falla la aserción del filtro.

Quedan estas objeciones:

1. **El humo con la CLI real puede dejar la tarea bloqueada sin motivo (Tarea 2, «Humo», líneas 107-112).**
   - El criterio `grep -qx OK <<<"$out"` es exacto. Si el modelo contesta «OK.» o «Ok», cae en la rama «otro error → `bloqueo.md`».
   - Un `bloqueo.md` en `$WORK` hace que `revisar` salga con código 1 antes de consultar a nadie (`claude-arquitecto.sh:1122-1125`). Un formato de respuesta trivial dejaría la tarea bloqueada.
   - **Corrección:** cambiar el esperado a `rc=0` y `grep -qiE '^[[:space:]]*OK[.!]?[[:space:]]*$' <<<"$out"`.
   - Precisar que `bloqueo.md` se escribe solo si `rc=124` o si la salida nombra una herramienta u opción rechazada (`grep -qiE 'unknown option|invalid tool|not a valid tool|error: option'`).
   - Una respuesta con `rc=0` y otro texto se anota como pendiente, sin `bloqueo.md`.

2. **«El informe» no está definido (líneas 98, 111 y 113).**
   - El constructor recibe tres órdenes: «se nombra en el informe», «se anota en el informe como pendiente» y «las dos salidas se pegan en el informe».
   - El único informe del flujo es el de cierre en `~/Dev/reports/…`, y lo escribe el arquitecto después de la aprobación, no el constructor. Un implementador sin criterio no sabe dónde escribir.
   - **Corrección:** fijar una ruta: «en `$WORK/humo-cli.md` (no empieza por `verificacion`, así que no choca con la regla 8 de `comprobar-entrega.sh:217-224`)».
   - En ese archivo van las dos salidas del humo, los pendientes por cuota y el nombre de cualquier test existente actualizado por el punto 5b.

3. **`status.txt` envía a Copilot nombres de archivos sin rastrear, cosa que hoy no sale (punto 4b; Ley 21.719, minimización).**
   - Hoy a Copilot solo le llegan rutas rastreadas: `ls-files` en `proveedores.sh:714`, el manifiesto y `archivos.txt`.
   - Las líneas `?? …` de `status.txt` agregan nombres de volcados locales que el propio `copilot-contexto.bats:41-48` trata como «nada de esto debe viajar» (`datos_vecinos.json`, `respaldo.sqlite`, `dump.sql.gz`).
   - La redacción solo cubre RUT y correos. Un nombre como `padron_vecinos_graneros.csv` sale tal cual hacia un tercero.
   - **Corrección en `copilot_context`:**
     - Agregar un caso propio antes del `case` genérico: `status.txt) { grep -v '^?? ' "$origen" | _copilot_redactar; printf '# Copilot: %s archivos sin rastrear omitidos\n' "$(grep -c '^?? ' "$origen" || true)"; } > "$destino" ;;`.
     - Quitar `status.txt` de la lista de `:736`.
   - **Ajuste de ra2b:**
     - Contenido de prueba: `printf ' M app/x.php\n?? rut_12.345.678-5.csv\n?? datos_vecinos.json\n'`.
     - Aserciones: `grep -qxF ' M app/x.php' "$f"`, `grep -qxF '# Copilot: 2 archivos sin rastrear omitidos' "$f"`, `run -1 grep -qF 'datos_vecinos' "$f"` y `run -1 grep -qF '12.345.678-5' "$f"`.
   - Los revisores Claude y MiniMax siguen recibiendo `status.txt` completo; no salen a un tercero.

4. **La comprobación (d) de ra4 depende de una suposición que el plan no muestra (línea 63).**
   - `grep -c 'git -C "$REPO" status' …claude-arquitecto.sh` tiene que dar `0`. Si ya existe otra llamada así en el script (no lo pude comprobar: no tengo shell en esta sesión), la comprobación falla para siempre y el constructor no sabe qué hacer.
   - **Corrección:** agregar al diagnóstico el conteo actual en `main` 7f7b9b1 de las dos cadenas de (d).
   - Cambiar (d) a «el conteo de `git -C "$REPO" status` es igual al de `main`», es decir: `[ "$(grep -c 'git -C "$REPO" status' …)" -eq "$(git show 7f7b9b1:skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh | grep -c 'git -C "$REPO" status')" ]`.

5. **ra1b no comprueba el código de salida (línea 74).**
   - A diferencia de ra1c y del test de `:245` que imita, no lleva `[ "$status" -eq 0 ]`. Si un cambio rompe `planificar` después de la primera llamada a `claude-switch`, ra1b sigue en verde porque solo mira los argumentos de `claude-switch.args.1`.
   - **Corrección:** agregar `[ "$status" -eq 0 ] || { echo "$output"; return 1; }` después del `run`.

CRITICA: OBJECIONES
