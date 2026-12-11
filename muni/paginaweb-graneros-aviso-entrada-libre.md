# paginaweb-graneros — aviso de entrada libre (26-nov-2026)

**Estado:** en producción, `main` en 5273b5d (release #189), imagen sana. El aviso quedó activado en `vivo#1` (portada, bajo el carrusel).

## Qué se hizo
- **#187:** modo «aviso de entrada libre» del bloque feria en vivo. Sale en la portada aunque el formulario no esté visible y la página de ferias esté apagada. No tiene ningún enlace al formulario, ni cupos, ni Firebase. El JSON responde con nulls (solo `intervalo` y `ahora`). Se maneja desde el panel.
- **#188:** symfony 8.1.12 y league/csv 9.30.0, porque `composer audit` bloqueaba el CI con los avisos del 22-25 nov. La #186 (solo league/csv) quedó obsoleta.
- **Migración** `2026_11_26_000001`: aditiva y corrida. `APLICAR_MIGRACIONES` se dejó de nuevo en `false`.
- **Activación en prod:** tinker sobre `vivo#1` con `aviso_entrada_libre=1`, `mostrar_en_portada=1`, bajada sin la mención a la inscripción y la nota «Inscripción de puestos cerrada el 26 de noviembre».

## Verificación
- Suite completa: 2435 verdes. PHPStan nivel 8 OK. red-team-fuzzer 0. CI de #188 y #189 en verde.
- Revisión independiente de Opus: LISTO.
- Producción: el HTML contiene el aviso y no tiene «Inscríbete», «Ir al formulario», `data-cupos` ni `data-firebase`. `/ferias` y `/ferias/8-de-diciembre-2026` dan 404. El JSON va en null. La captura se ve como el diseño.

## Pendientes
- La compuerta mecánica `revisar` sigue en CAMBIOS: hay una corrida de pest interrumpida por el constructor en `verificacion.txt`, que no se editó.
- Los `ToggleColumn` `mostrar_en_portada` y `mostrar_en_pagina` (y los de otros Resources) se pueden cambiar sin permiso de update.
- En 390 px el reloj recorta las casillas de días y segundos. Es anterior a este cambio.
- No se hizo la evidencia formal de `revisor-a11y` (teclado y contraste por píxel).
- El drop-in `zz-prioridad-seguridad-20261125.conf` del despachador ahora incluye `paginaweb-graneros`.
- El aviso no vence solo: apagarlo en el panel después del 8-dic.
