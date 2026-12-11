**Revisión 4 — seg-consultar-v2**

Sin problemas bloqueantes: el diff cumple el plan y la verificación registrada lo respalda.

**Cumplimiento del plan**
- **Tarea 1, implementación:** `app/Http/Requests/AgregarDatoDelVecinoRequest.php:58-59` ya no lleva `prohibits` y `:68-71` ya no tiene sus mensajes; `required_without` sigue en los dos campos. El docblock de `buscarAviso()` (`app/Http/Controllers/ConsultaDeFolioController.php:135-151`) explica la precedencia del código y por qué no hay caída al RUT.
- **Tarea 1, tests:** `tests/Feature/Publico/ConsultaConCredencialSucioTest.php` cubre c1 a c6 y prueba comportamiento real. c2 y c5 comparan el HTML de «código inválido con RUT correcto» contra «código inválido sin RUT», y c5 cuenta `IncidenteNota`.
- **Tests existentes:** los dos cambios en `tests/Feature/Publico/CodigoDeConsultaTest.php` (:237 y :348) son los que afirmaban el rechazo. El segundo cambia la entrada a un folio mal formado para seguir provocando un error de validación, y conserva lo que mide: el código no vuelve a la sesión.
- **Tarea 2:** la línea del `CHANGELOG.md` está en «Sin publicar → Corregido».
- **Alcance:** cinco archivos, todos previstos. El `git diff --exit-code d802c71f -- routes app/Support bootstrap resources/views` sale 0 y coincide con el parche.

**Seguridad**
- **Sin oráculo nuevo:** con código presente, `buscarAviso()` nunca consulta el RUT; va a `BuscadorDeAviso::buscarConCodigo`, que mantiene señuelo y comparación completa.
- **Sin atajo al throttle:** las llaves de `consulta-folio` (`AppServiceProvider.php:658-669`) son IP y folio, no RUT. Rotar el RUT junto a un código no abre cupos nuevos; el tope de 20 por hora por folio sigue valiendo en las dos rutas.
- Sin secretos, inyección, IDOR ni SSRF en el diff.

**Verificación (`verificacion.txt`, contrastada con el diff)**
- Rojo de la tarea 1: fallan c1, c5 y c6 por «Escribe solo uno», como pedía el plan. También falla c2, lo que es coherente con que `prohibits` rechazaba cualquier par.
- El bloque en rojo que motivó las revisiones 1 a 3 (mismo comando, `exit=1`) quedó superado: su última corrida (línea 1198) cierra con `exit=0`, 214 pruebas y 899 aserciones.
- Tarea 2, final Pest, PHPStan («No errors»), `red-team-fuzzer` y `universal-pattern-detector`: todos `exit=0` y sin hallazgos. No hay bloques «inicio» sin «fin».

**Observaciones no bloqueantes**
1. `.superpowers/minimax/seg-consultar-v2/reporte.md` no existe. El paso 3 de la Tarea 1 pedía anotar ahí los dos tests existentes modificados; hoy solo lo documentan el commit `bf54c95c` y los nombres de los tests. No afecta el comportamiento, pero conviene dejar la nota al cerrar.
2. `resources/views/consulta/formulario.blade.php:33-34` y `resultado.blade.php:91-92` conservan comentarios que dicen «EXACTAMENTE uno». Quedaron obsoletos; el plan prohibía tocar vistas, así que es seguimiento aparte.
3. No pude buscar en todo el repo otras apariciones de «Escribe solo uno» fuera de los archivos revisados (sin grep en esta sesión). Las vistas de consulta y los 14 archivos de test del verde no la contienen.

VEREDICTO: APROBADO
