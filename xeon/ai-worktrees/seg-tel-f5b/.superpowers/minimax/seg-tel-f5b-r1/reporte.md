# Reporte del constructor — seg-tel-f5b-r1

Commits: 1a8f8922 (T1), 14cf9116 (T2), 72e49ab1 (T3). Sin push.

## Desviaciones y avisos

1. **Vitest final sale con exit 1 por un fallo que NO es de este plan.**
   `components/sala/BarraDeSala.registrar.test.tsx > comparte las mismas clases de color rojo con la barra de llamada`:
   el test (de la rama telefonía) espera que «Registrar incidente» use `CLASES_POR_VARIANTE.peligro`, pero `Boton.tsx` (develop)
   ya tiene la variante `registrar` con otras clases. Es un choque del merge `f1185047`; ninguno de los dos archivos está en mi diff.
   Resultado: 1449 pasan, 1 falla. No lo toqué (fuera de alcance); hay que decidir cuál de los dos lado manda.
2. **Orden TDD imperfecto en T2 y T3.** En T2 el rojo se registró con la implementación ya escrita (falló por el `useRuta`
   de `useSalaEnVivo` fuera de Inertia, que rompía `useSalaEnVivo.alDia.test`); en T3 el «rojo» registrado fue un defecto de mi
   propio test (`Event::fake()` total). El rojo limpio solo existe en T1. Ambos quedaron en verde después.
3. **`useSalaEnVivo` no usa `useRuta`**: la URL del GET llega por la opción `urlDeTranscripcion`, que solo pasa `pages/Sala.tsx`
   (muro y mapa no la pasan: ignoran el aviso). Así no se exige Inertia dentro del hook.
4. **Comando demo**: se niega fuera de `local`/`testing` (más estricto que «producción»). «Incidente de prueba» = `Incidente::factory()`
   enlazado a la llamada. Emite `Llamada1511Contestada` al empezar (para que aparezca la tarjeta) y `Finalizada` al terminar.
5. `generated.d.ts` se regeneró con `php artisan typescript:transform` en el host (variables de entorno efímeras, sin leer `.env`).
6. Escáner `universal-pattern-detector` imprime solo smells de longitud de `describe` en tests existentes (exit 0).

## Verificaciones finales (verificacion.txt)
Pest Telefonia+Consola+Unit: 1295 ok · Vitest: 1 fallo preexistente (arriba) · tsc: 0 · PHPStan: sin errores · red-team-fuzzer: 0 · universal-pattern-detector: exit 0.
