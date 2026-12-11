Revisión de `seg-ubic-manual-r3`, ronda 1: la entrega cumple el plan y no hay ítems de CAMBIOS.

**Tarea 1: la nota automática cuenta como prueba**
- `app/Models/IncidenteNota.php:49-54`: `nota` no lleva cast de cifrado, así que se puede consultar por texto. Correspondía la rama principal del plan y no la 1b.
- `app/Models/Incidente.php:864-870`: la condición es la del plan (`incidente_notas` con `user_id IS NULL` y `nota = NOTA_AUTOMATICA`), como tercer `OR` dentro de la rama `manual`. Usa el query builder con parámetro ligado, sin SQL interpolado, y la exclusión de cámara sigue fuera del grupo.
- `GestorEnlacesUbicacion.php:33`: la constante pasa a `public const` y se referencia, sin duplicar el texto. `NOTA_FUERA_DE_RANGO` no entra en el criterio, lo que es correcto porque en ese caso la posición no se aplicó.
- Los tests n1, n2 y n3 existen y discriminan: n1 y n3 fallarían sin el `EXISTS` nuevo, y n2 fallaría si se quitara el `whereNull('user_id')`.
- El rojo registrado (exit 2) falla por «Cannot access private constant», no por una aserción. Es un rojo legítimo, y por lectura del código n1 y n3 también fallarían por comportamiento con la constante ya pública.

**Tarea 2: test del borrado y comentarios**
- u4 gana la aserción de que el enlace se borra, y g1 existe (`geocodificada`, coordenadas intactas, enlace borrado).
- El título y el comentario de `AnonimizarDenunciantesTest.php:87-97` y el docblock de `Persona.php:245-246` describen la regla actual; las aserciones del test retitulado no cambiaron.
- El CHANGELOG menciona la nota automática.

**Verificación**
- `verificacion.txt` trae los cinco bloques cerrados y con la salida esperada: rojo de la tarea 1 (exit 2), verde de las tareas 1, 2 y final (exit 0), PHPStan sin errores, `red-team-fuzzer` con 0 hallazgos y `universal-pattern-detector` con 0 ALTO/MEDIO.
- Los conteos coinciden con el diff: 92 tests tras la tarea 1, 101 con g1 y `DocumentacionAlDiaTest`.

**Alcance y seguridad**
- Solo se tocaron los seis archivos previstos, en dos commits con los mensajes del plan. No hay secretos, rutas nuevas ni superficie de IDOR o SSRF.

**Observaciones no bloqueantes** (fuera de lo que el plan pedía; quedan para una ronda futura si César quiere)
1. `app/Models/Incidente.php:868`: una nota del vecino desde `/consultar` (`origen = vecino`) también tiene `user_id` nulo. Si alguien con el código de consulta escribe el texto exacto, haría redondear un pin `manual` puesto por el operador. El impacto es bajo (pierde precisión un incidente ya cerrado fuera de plazo, sin fuga de datos) y se cierra añadiendo `->where('incidente_notas.origen', 'central')`. Antes hay que confirmar que las notas automáticas históricas de producción tienen ese `origen`.
2. `app/Console/Commands/AnonimizarDenunciantes.php:30-33` y `:155`: los comentarios dicen que el enlace usado es «la única evidencia» y no mencionan la nota automática. El plan no los listaba, pero quedaron desfasados.

VEREDICTO: APROBADO
