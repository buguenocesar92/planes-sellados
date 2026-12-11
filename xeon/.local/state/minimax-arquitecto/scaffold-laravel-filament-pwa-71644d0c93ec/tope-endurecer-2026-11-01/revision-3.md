Revisión de la ronda 3 (cambios desde 290f6f2: un solo commit, 2b3cba0, que toca únicamente `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`; árbol de trabajo limpio, sin archivos fuera de alcance ni código de aplicación modificado).

**Ítems de la revisión anterior**

1. **Ítem 1 (reporte.md, comparación con la base): corregido.** La sección «Desviaciones y deuda» (`reporte.md:63`) ya no dice que no se verificó contra la rama base. Ahora recoge el resultado real: sobre e1ed8a7 en el worktree `/tmp/tope-base` fallan las mismas 7 pruebas, y la octava (`AnclajesDelAplicadorDeFrontendTest`) se explica por el CLAUDE.md local con skip-worktree. Coincide con lo que verificacion.txt muestra en las líneas 1434-1967.

2. **Ítem 2 (la rama del candado probada por una aserción): corregido.** En `tests/Feature/TopeDeRecuperacionPorCuentaTest.php:343-345` se añadió, justo después del `try/finally` del candado, `Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1)`. La aserción sí discrimina: en ese punto el minuto del broker ya venció (viaje de 61 s en la línea 330) y el cupo va en 1 de 3, así que si el candado no frenara, la solicitud desde 10.0.21.7 mandaría el segundo correo y la aserción fallaría. Luego 21.3 y 21.4 completan los tres correos y `assertSentToTimes(3)` de la línea 352 sigue siendo coherente.

**Verificación según verificacion.txt (líneas 1967-2021)**

- El archivo corrió dos veces en verde: `21 passed (159 assertions)`, una aserción más que las 158 de la ronda 2, lo que cuadra con la línea añadida.
- Duración: 18.60 s en la primera corrida y 13.77 s en la segunda. La primera supera los 15 s del criterio de la Tarea 5, pero el exceso está en el primer test (4.33 s de arranque frío frente a 2.20 s en la segunda) y no en los sueños reales; el test de ramas tarda 6.1-6.3 s en ambas, lo esperable para siete solicitudes con piso de 800 ms. La segunda corrida cumple el criterio. No lo considero bloqueante.
- Pint: `passed`. PHPStan no se volvió a correr, y no hacía falta: `phpstan.neon` no incluye `tests/` en `paths`, y el único archivo tocado es un test.
- La línea 1968 muestra el intento fallido de `docker compose` por `REDIS_ACL_FILE`, ya documentado en reporte.md como motivo de usar `/tmp/tope/pest.sh`.

**Observación menor, no bloqueante:** en `reporte.md:47` el inventario de candados cita `TopeDeRecuperacionPorCuentaTest.php:330 y :482`; tras el reorden de la ronda 2 y las cuatro líneas nuevas, la primera referencia es ahora la línea 333. Es un número de línea desfasado en un documento fuera del repo, sin efecto en el código.

Sin problemas de seguridad nuevos: el cambio no toca lógica de aplicación, no introduce secretos ni registra datos personales.

VEREDICTO: APROBADO
