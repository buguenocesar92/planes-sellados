# Bloqueo ronda 3 — rojo de la Tarea 3

Hallazgo 2 (aserciones de cifrado en TotpCastCifradoTest): hecho, registrado (tarea 1, exit 0, 13 tests) y commiteado (b2591b7).

Hallazgo 1 (rojo de la Tarea 3): NO se pudo obtener un rojo válido.
Worktree desechable en be70976, vendor copiado (cp -a), solo TopesTotpYPasskeyTest.php de HEAD encima, slug enlazado.
Arranque correcto (sin 'Target class [config]'), pero los 3 tests PASAN en be70976: "Tests: 3 passed (4 assertions)".
verificacion.txt líneas 1867-1877: `VERIFICAR inicio/fin tarea=3 rojo=1 exit=0` (rojo con exit 0, no es rojo).
Causa probable: be70976 ya trae el comportamiento (topes por hora/día, passkey fuera de ventanas) por el slug previo
(T6); el test de la Tarea 3 no falla sobre esa base. No hay `metodos_no_adivinables` en src/config de be70976, así que
el comportamiento existe por otra vía o el test no discrimina.
Decisión pendiente del arquitecto: elegir otra base para el rojo (el padre inmediato de 01f837f/9682992/a30ef73 según
cuál introdujo el tope), o endurecer el test para que falle sin la implementación de la Tarea 3.
No repetido a ciegas.
