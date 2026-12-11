Quedan sin contrastar las líneas 3060–5692 de `verificacion.txt` (tareas 5, 6 y final); tres subagentes las están extrayendo en paralelo. El veredicto va cuando lleguen.

**Revisión ronda 1 — seg-registrar-incidente**

El backend cumple el plan y `verificacion.txt` coincide con lo esperado, pero hay cuatro cambios pendientes en el frontend (un test de aceptación debilitado y tres defectos del modal).

**Lo que está bien**
- **Backend (tareas 1, 2 y 5):** ruta con `throttle:registro-de-incidente`, `Gate::authorize` como primera línea en los tres controladores y arreglo armado campo a campo. `Incidente::create` es la primera operación de la transacción; la bitácora no lleva datos personales y el evento sale por `AvisoEnVivo::intentar` fuera de la transacción.
- **Seguridad:** la llave de idempotencia incluye el id del usuario (sin IDOR), las calles salen sólo de `Calle::sugerencias` (sin SSRF) y no hay secretos en el diff.
- **Verificación:** todos los comandos del plan están registrados, con pares inicio/fin completos y el último bloque de cada uno con la salida esperada.
  - Final: Pest exit 0 (980 warnings por `/app/.env` faltante, ruido del worktree), PHPStan `[OK] No errors`, `tsc` sin salida, Vitest 179 archivos / 1661 tests.
  - Escáneres: `red-team-fuzzer` 0 ALTO / 0 MEDIO; `universal-pattern-detector` 0 ALTO / 0 MEDIO / 39 BAJO (tamaño de funciones).
- **Límite de mi lectura:** la salida de verificación la extrajeron subagentes por tramos; yo contrasté los nombres de test y los conteos contra el diff, no leí las 5692 líneas.

**Cambios pedidos**

1. `resources/js/consola/components/sala/ModalDeRegistro.test.tsx:190` — el test del plan «al registrar cierra, anuncia el folio y avisa al padre con el incidente» se renombró y sólo afirma que se llamó a `alRegistrar`. Ningún test de Vitest cubre el cierre, el anuncio ni el foco en el camino «Registrar» sin asignar; sólo el E2E, que no corre en esta compuerta.
   - Corrección: agregar en `resources/js/consola/pages/Sala.test.tsx` (bloque `registrar incidente`) un test que abra con `i`, llene lo mínimo y pulse «Registrar» con `pedir` simulado.
   - Debe afirmar: que no queda `dialog[open]`; que `[data-anuncio="registro"]` dice «Incidente 2026-000123 registrado»; que `document.activeElement` es `[data-incidente="77"]`.

2. `resources/js/consola/components/sala/ModalDeRegistro.tsx:735` y `resources/js/geo/componentes/MapaConPin.tsx:306,315` — con `tema="consola"` el operador lee textos escritos para el vecino.
   - Sin pin: «comparte tu ubicación con el botón de más arriba», un botón que no existe en el modal.
   - Fuera de comuna: «Este canal recibe sólo avisos… avisa a esa municipalidad o llama al 133», que además contradice el flujo de confirmación de la sala.
   - Corrección: elegir esos dos textos por `tema`, dejando los de `publico` idénticos. En consola: «Todavía no hay pin: toca el mapa o usa las flechas.» y «El pin quedó fuera de la comuna de Graneros: al registrar tendrás que confirmarlo.»
   - Test: en `MapaConPin.tema.test.tsx`, afirmar que con `tema="consola"` no aparecen «comparte tu ubicación» ni «133».

3. `resources/js/consola/components/sala/ModalDeRegistro.tsx:739` y `:753-758` — `confirmaFuera` no se reinicia cuando cambia el punto. Tras confirmar un punto fuera de la comuna, mover el pin a otro punto fuera lo envía con `fuera_de_comuna=true` sin nueva confirmación.
   - Corrección: `setConfirmaFuera(false)` en `onMover`, `onQuitar`, `elegirCalle` y `descartarBorrador`.
   - Test: en `ModalDeRegistro.test.tsx`, confirmar, mover el pin y comprobar que el siguiente envío lleva `fuera_de_comuna: false`.

4. `resources/js/consola/components/sala/ModalDeRegistro.tsx:535` — con «Antes» elegido y la fecha vacía o inválida, el envío omite `ocurrido_en` y el servidor guarda «ahora» sin avisar.
   - Corrección: en `enviar()`, si `cuando === 'antes'` y no hay fecha válida, no enviar; poner `errores.ocurrido_en = 'Indica la fecha y la hora, o elige «Ahora».'` e incrementar `intento`, y agregar `aria-invalid` al campo de fecha.
   - Test: que `pedir` no reciba la URL de registro y que el error quede pintado.

**Observación (no bloquea)**
- `RegistrarIncidenteController.php:39-46` y `OpcionesDeRegistroController.php:36-38` agregan un filtro por `AlcanceDeIncidentes::soloEmergencias` que el plan no pide (commit `229e2642`) y que ningún test cubre. Como `SoloOperacionDeLaCentral` ya frena esa cuenta en la ruta, hoy es código inalcanzable. Es defensivo y se puede quedar; conviene anotarlo en el reporte.

VEREDICTO: CAMBIOS
