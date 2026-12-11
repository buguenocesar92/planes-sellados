**Revisión ronda 2 — `seg-ubic-manual`: CAMBIOS.** El diff cumple el plan al pie de la letra, pero la rama «enlace de ubicación usado» (u2) no redondea nada fuera de los tests. En los dos caminos de anonimización el enlace ya está borrado cuando corre el redondeo, así que la brecha de `GestorEnlacesUbicacion.php:166` sigue abierta para incidentes no ciudadanos.

Lo demás está bien:
- **Consulta:** la condición de `app/Models/Incidente.php:848-864` es la del plan, con query builder y sin SQL interpolado; cámara sigue excluida y el filtro de «sin redondear» se mantiene.
- **Alcance:** solo los 5 archivos esperados, sin tocar enum, flujos ni tabla. Los dos tests existentes pasados de `Ciudadano` a `Llamada` son un ajuste legítimo (afirmaban que un `manual` ciudadano no se redondeaba).
- **Verificación:** coincide con el diff. El rojo falla en u1, u2, u5 y u6; verde, PHPStan y los dos escáneres salen 0. El ítem de la revisión 1 (`tests/Feature/Privacidad` inexistente) quedó retirado con nota del arquitecto y no se repite.
- **Sin revisar:** no pude buscar «redondea» en `docs/` (sin herramienta de búsqueda de contenido), así que el segundo punto de la Tarea 2 queda sin confirmar.

## Cambios

1. **`app/Models/Persona.php:267-272` — la supresión borra los enlaces antes de redondear.**
   - Qué está mal: `EnlaceUbicacion::query()…->delete()` (267-269) corre antes de `Incidente::redondearPosicionDelAfectado(…)` (272). El `whereExists` sobre `enlaces_ubicacion` nunca encuentra filas, y un incidente `llamada`/`radio` con pin `manual` puesto por el vecino vía enlace queda exacto tras `Persona::anonimizar()`.
   - Corrección: mover la llamada a `redondearPosicionDelAfectado()` (con su comentario) antes del borrado de `EnlaceUbicacion`, dentro de la misma transacción.
   - Test: en `tests/Feature/PersonaTitularDeDatosTest.php`, persona con incidente `origen = Llamada`, `origen_ubicacion = Manual`, 7 decimales, cancelado, y un `EnlaceUbicacion` con `usado_en` no nulo. Tras `anonimizar()`, latitud y longitud quedan en 3 decimales y el enlace ya no existe. Debe fallar con el orden actual.

2. **`app/Console/Commands/AnonimizarDenunciantes.php:156-161` (y `:43-44`) — la purga destruye la evidencia antes del plazo.**
   - Qué está mal: el enlace vence a los 15 minutos (`GestorEnlacesUbicacion.php:51`) y `purgarEnlacesVencidos()` lo borra 30 días después. El incidente se anonimiza recién a `despacho.denuncia_conservacion_dias` del cierre (fallback 180 en la línea 59). Con cualquier plazo de 30 días o más, el enlace usado ya no existe la noche en que su incidente entra al redondeo.
   - Corrección: en `purgarEnlacesVencidos()`, no borrar los enlaces con `usado_en` no nulo cuyo incidente todavía no está en `Incidente::withTrashed()->cerradosAntesDe($corte)`. A esos, pasados los 30 días, dejarles `ip_hash = null` y conservar solo el vínculo. Como la purga corre después del redondeo en `handle()`, se borran en la misma corrida en que su incidente se redondea. Los no usados se purgan como hoy.
   - Requiere enmendar el plan sellado: cambia la retención de una fila y obliga a tocar el test existente de `tests/Feature/AnonimizarDenunciantesTest.php:93-108` y el docblock de la purga (147-155). No es algo que MiniMax deba decidir solo.
   - `CHANGELOG.md:10`: la frase «o tiene un enlace de ubicación usado» solo es cierta cuando este ítem y el 1 estén corregidos.

3. **`tests/Feature/AnonimizarDenunciantesTest.php:541` (u2) y `:575` (u4) — el test no prueba el comportamiento real.**
   - Qué está mal: el enlace se crea con `usado_en = now()->subDays(32)` pero con el `expira_en` del factory (ahora + 15 min). Un enlace usado hace 32 días no puede vencer en el futuro, y por eso la purga no lo toca y u2 sale verde.
   - Corrección: crear el enlace con `'expira_en' => now()->subDays(32)->addMinutes(15)` y agregar a u2 una corrida previa del comando con el incidente todavía dentro de plazo (o equivalente con `travelTo`), para que el redondeo se compruebe después de que la purga tuvo oportunidad de correr. Debe fallar con el código actual y pasar con el ítem 2.

VEREDICTO: CAMBIOS
