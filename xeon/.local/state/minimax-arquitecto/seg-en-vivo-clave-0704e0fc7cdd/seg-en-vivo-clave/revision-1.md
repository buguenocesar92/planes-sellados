Revisé la entrega de MiniMax contra el plan y no encontré nada que corregir.

**Tarea 1**
- **Código:** `conClave()` en `resources/js/mapa-recarga.js:190` cumple todo el contrato. Devuelve una lista nueva sin mutar la de entrada y conserva orden y cantidad. La clave es la firma del evento más su número de aparición, así que es estable entre recargas. Con `null` o `undefined` devuelve `[]`.
- **Dónde se aplica:** la clave se pone en los dos caminos por los que entra la lista. Uno es el estado inicial (`resources/js/mapa.js:233`). El otro es cada recarga, que pasa por `datosRecargados()` (`mapa.js:595`).
- **Blade:** la vista usa `:key="evento.clave"` y lleva el comentario pedido. No se tocó el `x-for` de `eventosHastaAhora`.
- **Tests:** los tres archivos nuevos coinciden literalmente con el plan. El único cambio en `tests/js/mapa-recarga.test.js` es la aserción indicada, y el `[8]` corresponde al `enVivo: [{ id: 8 }]` del fixture.

**Verificaciones** (`verificacion.txt` cuadra con el diff)
- **Rojo:** los tres fallaron por el motivo esperado. Faltaba la exportación `conClave`, las claves salían `undefined` y el E2E dio 0 filas con «falta la fila del aviso».
- **Verde:** `node --test` con 0 fallos, Vitest 6/6 archivos, Playwright 5 passed (lo que pedía el plan).
- **Final:** las nueve pasaron con salida 0, incluidos `tsc`, PHPStan sin errores y los dos escáneres.

**Tarea 2:** la entrada del CHANGELOG está una sola vez, como primera de `### Corregido`, con el texto exacto del plan, y `DocumentacionAlDiaTest` pasa.

**Alcance y seguridad**
- No se tocó PHP, `DatosDelMapa` ni los tipos generados.
- No hay superficie nueva de inyección, IDOR ni SSRF, ni secretos. El aviso MEDIO de `innerHTML` en `mapa.js:858` está en código que el diff no toca. Los avisos BAJO del detector son olores de código, no seguridad.
- Los commits no llevan atribución a IA.

Queda una observación sin cambio pedido: el E2E comprueba la recarga solo con una espera fija de 3 s. Así lo pide el plan, y el estado tras la recarga ya lo cubren los tests de `datosRecargados()`.

VEREDICTO: APROBADO
