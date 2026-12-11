Revisé el diff contra el plan `seg-consulta-codigo-r7`. Lo apruebo: se cumplen todos los criterios de la Tarea 1.

**Cada criterio del plan**
- **c1, el caso de César** (`tests/Feature/Publico/ConsultaConCredencialSucioTest.php:74-83` y `114-121`): un código válido más un `rut` ajeno (`11.111.111-1`) encuentra el aviso con 200 y sin errores de sesión. El dataset `rut vacio o invisible` cubre cadena vacía, espacios, NBSP, U+2060 y el texto nuevo `no soy un rut`.
- **c1b** (`:123-141`): en `/consultar/dato`, con un código válido y un RUT sobrante, se agrega el dato (`IncidenteNota::count() === 1`). Con un código inválido la respuesta es la uniforme, con o sin RUT, y no agrega nada.
- **c2** (`:85-97`): con un código inválido y el RUT correcto del titular, el HTML sale igual que sin RUT. El RUT no abre nada.
- **c3, nuevo** (`:99-112`): solo con un RUT, sin código, el resultado es un error de forma en `codigo` con el mensaje `El código tiene 12 letras y números, como ABCD-EFGH-JKMN.` Ese es el comportamiento actual, y queda fijado como pedía el plan.
- **c6** (`:143-151`): ninguna respuesta contiene «Escribe solo uno».
- **Comentario del origen** (`:13-19`): explica el hotfix #393 del 30 de noviembre y por qué se conserva el caso del RUT autocompletado.
- **Alcance:** el commit `bdc356ae` toca un solo archivo de test. No hay cambios en `app/` ni en otros tests, y no hay push.

**Lo que dice `verificacion.txt`, contrastado con el diff**
- **Rojo:** con el test viejo, `c3` falla en la línea 96 (302 en vez de 200, con el error del código) y sale con exit 1. Coincide con el diagnóstico del plan.
- **Tarea 1:** corrió el comando exacto del plan y salió con exit 0: `566 warnings (2984 assertions)`, sin fallos. Los avisos son los conocidos de `file_get_contents(/app/.env)`, ruido de un worktree sin `.env`.
- **Etapa final:** el mismo Pest salió con exit 0. `red-team-fuzzer` dio 0 ALTO y 5 MEDIO, todos en archivos que el diff no toca (un plan viejo y `preguntas-frecuentes.blade.php`). `universal-pattern-detector` dio 0 ALTO, 0 MEDIO y 15 BAJO, todos de tamaño o estructura y ajenos al cambio.
- **Seguridad:** el cambio es solo de test y no agrega secretos, inyección, IDOR ni SSRF. c2 y c3 refuerzan que el RUT no da acceso fuera del canje.

**Detalle menor, no bloquea:** en `:105`, `expect($r->getContent())->not->toContain($denuncia->folio)` se evalúa sobre una redirección 302 y siempre se cumple. La prueba real de ese caso es el `assertSessionHasErrors` de la línea 104.

VEREDICTO: APROBADO
