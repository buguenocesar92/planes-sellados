## Revisión de la ronda 1 de `mcp-github-sin-pat-r1`

Apruebo la entrega: no hay ítems de cambio. Lo que entregó MiniMax cumple el plan sellado y no se sale de su alcance.

**Alcance.** La entrega es un solo commit (`16891db3`) que agrega un solo archivo, `tests/Unit/McpSinTokenEnArchivoTest.php`, y el working tree está limpio. `.mcp.json` no se tocó: lo leí y coincide con lo que el plan describe.

**Tarea 1, comparada con el plan:**
- **Encabezado del archivo:** es PHP puro con `declare(strict_types=1)`. El docblock está en español y no trae rutas de `/home` ni nombres de máquina.
- **Detectores:** son exactamente las tres funciones globales, cada una envuelta en `function_exists` (`McpSinTokenEnArchivoTest.php:26-45`). Cada regex aparece una sola vez y es idéntica a la del plan, incluido el lookaround de `PAT`.
- **Test 2 (`:54-96`):** las comprobaciones van en el orden pedido: (a), (a2), (b), (c), (d) y (e). Usa `(string) $clave`, revisa que la `url` sea válida antes de mirar query, usuario y contraseña, y deja pasar `GITHUB_PERSONAL_ACCESS_TOKEN` solo en el servidor `github`. Todas las aserciones son booleanas con mensaje fijo, y ningún mensaje imprime el texto encontrado ni un valor de `env` o `headers`. La única clave que aparece en un mensaje es la de `env`, y eso lo permite el plan.
- **Test 3 (`:98-136`):** la primera aserción es `toBe('mcp-github-muni')` sobre `command`. Después comprueba la secuencia `-e GITHUB_READ_ONLY=1`, que la imagen tenga la versión fijada con `:v`, el nombre de la variable sin `=`, que no haya `--env-file` y que `env` esté vacío. No usa `toBe` ni `toContain` sobre `args` ni sobre `env`.
- **Test 4 (`:138-155`):** las entradas sintéticas se arman por concatenación y cubren todos los casos del plan.

**Verificaciones.** Esto es lo que registró MiniMax en `verificacion.txt`, contrastado con el diff:
- **Tarea 0:** salió con `exit=0`.
- **Control de la Tarea 1:** salió con `exit=0`.
- **Los diez rojos:** los diez salieron con `exit=1`, es decir, ni 98 ni 99. Eso indica que cada uno falló justo con el mensaje que el plan exige. Los mensajes del código cuadran con los que busca cada `grep`.
- **El verde:** dio `Tests: 4 passed (86 assertions)`, y es coherente con el `.mcp.json` actual.
- **Tarea final:** las cuatro verificaciones salieron con `exit=0`, y ninguno de los dos escáneres encontró nada.

**Seguridad.** El archivo no tiene literales con forma de token ni secretos. Como los mensajes de falla nunca imprimen lo encontrado, la salida de Pest no puede filtrar un secreto al log de la CI.

**Para tener en cuenta.** Esta aprobación es provisional porque el cambio toca manejo de credenciales: según el propio plan, falta la confirmación de Gemini por la cuenta 2 de agy.

VEREDICTO: APROBADO
