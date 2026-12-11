Estoy cerrando la ronda 3: ya contrasté los cuatro ítems de la ronda 1 contra el diff incremental y `verificacion.txt`.

1. **Foco y anuncio al registrar (corregido).** `Sala.test.tsx` tiene el test nuevo «registrar sin asignar cierra el modal, anuncia el folio y deja el foco en la tarjeta nueva». Afirma que no queda `dialog[open]`, que `[data-anuncio="registro"]` contiene «Incidente 2026-000123 registrado» y que el foco está en `data-incidente="77"`.
2. **Textos por tema (corregido).** `MapaConPin.tsx` elige ambos textos según `tema`. Los de `publico` quedan idénticos. El test nuevo comprueba que con `tema="consola"` no aparecen «comparte tu ubicación» ni «133».
3. **`confirmaFuera` (corregido).** `setConfirmaFuera(false)` se llama en `onMover`, `onQuitar`, `elegirCalle` y `descartarBorrador`. El test comprueba que el checkbox se desmarca al elegir otra calle y que el envío siguiente lleva `fuera_de_comuna: false`.
4. **«Antes» sin fecha (corregido).** `enviar()` ya no envía si la fecha falta o es inválida. Pinta el error «Indica la fecha y la hora, o elige «Ahora».», incrementa `intento` y pone `aria-invalid` en el campo. El test comprueba que `pedir` no recibe la URL de registro y que el error queda pintado.

**Verificación.**
- **Primera corrida de la tarea 7:** salió con exit 1 y 3 fallos, que eran justo los tres tests nuevos.
- **Última corrida de la tarea 7:** la repitieron con las correcciones y sale en verde, con 11 archivos y 94 tests (exit 0). Ese es el último bloque de ese par (tarea, comando), así que no queda un rojo bloqueando la compuerta.
- **Suite completa del final:**
  - `tsc --noEmit` sale con exit 0.
  - Vitest da 179 archivos y 1665 tests en verde, que son los 1661 de antes más los 4 nuevos.
  - `red-team-fuzzer` da 0 ALTO y 0 MEDIO.
  - `universal-pattern-detector` da 0 ALTO y 0 MEDIO, con 39 BAJO de tamaño de funciones.
- Los pares inicio/fin están completos.

Cambios fuera de alcance: no hay en esta ronda. Dejo sin cambio la observación de la ronda 1 sobre el filtro por `AlcanceDeIncidentes::soloEmergencias`, que es defensivo y no bloquea. Conviene anotarlo en el reporte.

VEREDICTO: APROBADO
