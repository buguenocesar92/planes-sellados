Revisión de `observabilidad-fix`, ronda 1: sin ítems de cambios. Contrasté el plan sellado con `diff.patch`, `log.txt`, el archivo real `app/Support/Observability/Indicadores.php` y `verificacion.txt`.

**Corrección y alcance**
- `app/Support/Observability/Indicadores.php:113-175`: `familiaLatidos()` y el ayudante `familiaGauge()` son idénticos al bloque del plan. Nombres, textos de ayuda, etiquetas y valores no cambian; solo cambia el orden y se omite la familia vacía.
- El diff toca exactamente las dos rutas permitidas, en un solo commit (`0a46b73`), con mensaje en español que explica el porqué y sin atribución a IA.
- `tests/Feature/Observabilidad/FormatoDeExposicionTest.php` coincide línea a línea con el bloque del plan, y el `cmp` contra el adjunto sale 0.

**Criterios de aceptación**
- **Familias sin intercalar, `# HELP`/`# TYPE` una vez:** cubierto por el lector de exposición sobre `Indicadores::prometheus()` y sobre la respuesta entera de `GET /metrics`. El test mira orden y adyacencia, no solo `toContain`, y trae un autotest del lector.
- **Familia de edad vacía no se declara; la de atraso sí:** cubierto por los tests «sin ningún latido marcado», «un latido marcado y otro nunca visto» y «sin latidos configurados».
- **Diff solo en las dos rutas:** cumplido.

**Verificaciones (dato de MiniMax, contrastado con el diff)**
- Rojo: `5 failed, 2 passed (16 assertions)`, salida 1, igual a lo esperado; los fallos son coherentes con el código anterior.
- Verde de la tarea: 62 passed, con los 7 tests nuevos y `EndpointDeMetricasTest` intacto.
- Final: la suite pasa con 90 passed, PHPStan completo da `[OK] No errors`, Pint pasa, los dos `cmp` salen 0 y `red-team-fuzzer` da 0 ALTO / 0 MEDIO.
- `universal-pattern-detector` deja 2 hallazgos BAJO (`Smoke.php` y `Indicadores.php`). No bloquean: el de `Smoke.php` es de un archivo que este diff no toca, y el plan ya decidió que aquí no corresponde un patrón.

**Observación, no bloqueante**
- La primera corrida de la suite final salió 1: `tests/Feature/SondasDeOrquestacionTest.php:32` y `:57` recibieron 503 en `/readyz`. La repetición del mismo comando, sin cambios de código, salió 0. No lo cuento como defecto porque el diff no toca nada de las sondas y el fallo no se reprodujo; apunta a que la base o la caché reales no estaban disponibles en ese momento, pero no lo comprobé.

**Seguridad**
- Sin vectores nuevos: no hay entrada de usuario, consultas, URLs salientes ni secretos. Los nombres de latido que llegan a las etiquetas ya los valida `Latido` contra `[a-z0-9._-]{1,64}` (lo cubre `LatidoTest`), así que no hay inyección en el formato de exposición.

VEREDICTO: APROBADO
