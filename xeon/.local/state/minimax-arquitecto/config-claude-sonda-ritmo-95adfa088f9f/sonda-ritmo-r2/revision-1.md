## Revisión de sonda-ritmo-r2, ronda 1

Revisé el diff contra el plan sellado, lo contrasté con `verificacion.txt` y no encontré nada que corregir.

**Tarea 1: la vigilancia ahora corta ante líneas de error sin prefijo**
- `minimax-construye.sh:159`: la expresión `re_aislada` es idéntica, carácter a carácter, a la del plan.
- `minimax-construye.sh:176-187`: el filtro combina `re_api` y `re_aislada`, como pide el plan. Antes de mirar el texto clasifica por `status_code` 1008 y luego 2056, y el `case` original queda sin cambios dentro del `else`.
- Comprobé a mano que el texto del modelo sigue sin cortar:
  - "Usage limit reached (2056) ya corta" no corta, porque la frase debe terminar la línea.
  - "Insufficient balance ahora rota de cuenta" tampoco corta.
  - El resumen del modelo que menciona (2056) a mitad de línea no casa con ninguna alternativa.
  - "Token Plan rate limit reached (2062)" no casa, porque "rate" va antes de "limit".
- Tests: los diez de corte y el de prosa están en `minimax-cuentas.bats` en el orden y lugar que indica el plan. El helper `stub_cuelga_corto` está justo después de `stub_cuelga`.
- Evidencia: el rojo registra las diez fallas por la razón esperada (falta de corte: se agota el tiempo o el estado es 124). En verde pasan los 17 tests de `vigilancia`.

**Tarea 2: el respaldo Claude corre con `env -i` y lista blanca**
- `minimax-construye.sh:124-133`: la lista blanca coincide exactamente con la del plan.
  - Una variable solo pasa si está definida.
  - Se lanza con `env -i "${blanco[@]}" ARQUITECTO_ESTRICTO=0`.
  - Se reemplazó el comentario y se conservó la línea `anotar`.
- Mock `claude` (`minimax-cuentas.bats:63-71`): deduce `T` de su propia ruta, guarda solo los nombres de las variables y tres valores que no son secretos, y quita `MOCK_CLAUDE_EXIT` como pide el plan.
- Test nuevo (`:430-447`): idéntico al del plan.
- El rojo muestra solo nombres de variables con fuga, nunca sus valores, así que la evidencia no expone secretos. La suite completa da 67/67 en verde.

**Tarea final**
- La suite bats completa pasa: 403 `ok` y `exit=0`.
- `shellcheck` sale con 0.
- `red-team-fuzzer` da 0 ALTO.
- `universal-pattern-detector --todo` analizó 93 archivos y da 0 ALTO. Sus avisos MEDIO y BAJO son de archivos fuera del diff.
- El chequeo de alcance da 0: el rango solo toca los dos archivos permitidos y el working tree está limpio.
- Los mensajes de commit coinciden con los del plan. El log no muestra atribución a IA.

**Seguridad:** el cambio cierra la herencia de `ANTHROPIC_*`, `CLAUDE_CODE_*`, `MINIMAX_*`, `GH_TOKEN` y `GITHUB_TOKEN` al respaldo. No veo inyección: los nombres de variable están fijos en el script y los valores van como argumentos separados. Tampoco hay secretos en el código ni en los tests (solo valores falsos).

**Pendiente del coordinador:** el plan, en «Fuera de alcance», pide comprobar con la CLI real `env -i <lista blanca> claude -p … --model haiku` y `claude mcp list` antes de dar la revisión por aprobada. Esa prueba no le tocaba a MiniMax y no puedo hacerla con acceso de solo lectura, así que no la cuento contra la implementación. Sigue pendiente antes del merge local. Si la autenticación o algún MCP necesario depende de una variable que no está en la lista, hay que avisar a César.

VEREDICTO: APROBADO
