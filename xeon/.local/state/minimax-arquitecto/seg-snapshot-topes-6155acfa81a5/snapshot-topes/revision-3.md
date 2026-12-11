No encontré ítems de CAMBIOS, y tampoco hay [REPETIDO]: la revisión anterior no dejó ítems pendientes.

- **Decisiones 1 a 3 y orden de la Decisión 5:**
  - `app/Http/Middleware/SnapshotDeLivewireBienFormado.php:80-84` comprueba el tamaño con `strlen($request->getContent())` antes de cualquier `$request->input(...)`.
  - `:125-148` cuenta componentes y `calls` por componente sin decodificar nada. Si `components` no es lista, no hace nada, y `snapshotsDeLaPeticion` responde con el 404 cobrado de siempre.
  - Los tres casos responden `abort(413)` sin pasar por `RateLimiter::hit`.
- **Decisión 6:** `:102-104` responde el 429 con `Retry-After = max(1, availableIn($llave))`. El 404 y el 419 salen por `abort(...)` sin cabeceras (`:107`).
- **Decisión 7:** `topeDeLivewire()` trata `null` como «sin tope» y en otro caso compara contra `(int)` del valor.
- **Octane:** no guarda estado en propiedades de instancia.
- **Docblock:** cubre los tres topes, de dónde salen, por qué 413 sin cobro y el `Retry-After`. Usa la frase exigida («antes de decodificar los snapshots y de calcular HMAC»).
- **Tests:** `tests/Feature/Seguridad/SnapshotDeLivewireTopesTest.php` es idéntico, línea por línea, al contenido del plan. Las pruebas de 413 exigen cero firmas mediante el evento `checksum.generate` y cero intentos en el cupo, así que miden el comportamiento real y no solo el código de estado.
- **Rojo y verde:** la corrida en rojo falló justo en las 5 pruebas esperadas (419/500 en lugar de 413, y sin `Retry-After`). Los 4 candados de regresión pasaron. Después de la implementación pasan las 9, y siguen pasando `ChecksumDeLivewirePorNatTest` y `SnapshotDeLivewireMalformadoTest`.
- **Tarea 2:** `docs/seguridad/limites-de-intentos.md` documenta los tres topes (1 MB, 200, 50 por componente), el 413 sin cobro y el `Retry-After`. La entrada del CHANGELOG está bajo `### Seguridad` y termina en «**Al desplegar:** nada.». El `grep` del plan sale 0.
- **Verificación final, todo en salida 0:**
  - suite de Seguridad, MFA, poll y MetodoFuerte (233 pruebas, todas pasan; los «warnings» son el aviso conocido de `/app/.env`);
  - PHPStan `[OK] No errors`;
  - Pint `PASS`;
  - `red-team-fuzzer` y `universal-pattern-detector` sin hallazgos.
- **Alcance:** solo cambian los 4 archivos previstos, en 2 commits con los mensajes del plan y sin atribución a la IA. No se tocaron `config/`, `vendor`, otros middleware ni las rutas de «NO TOCAR».
- **Seguridad:** no hay inyección, IDOR ni SSRF, no hay secretos y no se registra el contenido del snapshot.

VEREDICTO: APROBADO
