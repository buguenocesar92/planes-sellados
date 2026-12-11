Ronda 1: pido cambios. El código de `src/` cumple el plan, pero dos tests de aceptación pasarían aunque se quitara el arreglo que dicen probar.

**Lo que está bien**
- Lo que el plan pide está implementado:
  - `alResponder` ahora devuelve `Promise<boolean>`.
  - `guardar` es async y, si guarda bien, cierra la edición y borra la respuesta local.
  - «Cambiar» precarga la respuesta guardada.
  - El radiogroup, el textarea y el checkbox `#confirmacion` llevan `aria-invalid` y `aria-describedby` cuando hay error.
  - `urlDeSeguimiento` y `urlDeContinuar` validan con `CODIGO_RE` y usan `encodeURIComponent`; las tres pantallas las usan.
  - El PDF solo se arma con un código válido.
- No hay inyección: un código manipulado nunca llega a un `href`. No hay secretos ni cambios fuera de `src/**` y `tests/**`. El commit no tiene atribución a IA.
- Contrasté `verificacion.txt` con el diff y coincide con lo que pide el plan:
  - el rojo cierra con `rojo=1 exit=1`, con 22 fallos;
  - verde 43/43, `tsc` y la suite completa 84/84 en exit 0;
  - `npm audit` sin vulnerabilidades;
  - los dos escáneres en 0 ALTO y 0 MEDIO;
  - el árbol queda limpio y solo con rutas permitidas.

**CAMBIOS**

1. **`presets/modulos/requerimientos/portal/tests/asistente.test.tsx:102` y `:114`.** El test «cierra la edición cuando la respuesta y el detalle se guardan» no prueba el arreglo.
   - **Qué pasó:** en la primera corrida verde (`verificacion.txt:1517-1965`) falló porque el botón «Cambiar» ya no aparecía. La causa es que la segunda respuesta de `api.detalle` trae `clarificaciones_pendientes: 0`. Con eso, `pasoDe` cambia la pantalla al paso «aprobar» y `PasoClarificar` desaparece. En vez de corregir los datos de prueba, MiniMax cambió lo que el test comprueba: ahora espera el título «Revisar y aprobar».
   - **Por qué importa:** como el formulario desaparece al cambiar de paso, `queryByRole('textbox')` da `null` aunque `guardar` no quite el id de `editando`. Es decir, el test pasa aun sin el arreglo de `PasoClarificar.tsx`.
   - **Corrección:**
     - En el segundo `mockResolvedValueOnce` (`:102`), usar `clarificaciones_pendientes: 1` para que la pantalla siga en «Responder preguntas».
     - Reemplazar `:114` por `expect(screen.getByRole('button', { name: 'Cambiar' })).toBeTruthy()` y agregar `expect(screen.getByRole('heading', { level: 2, name: 'Responder preguntas' })).toBeTruthy()`.
     - Comprobarlo: con la versión de e4326739 de `PasoClarificar.tsx` el test tiene que fallar.

2. **`presets/modulos/requerimientos/portal/tests/seguimiento.test.tsx:69-80`.** El test con código inválido usa `estado: 'desplegado_auditado'` (`:74`). En ese estado nunca se muestra «Continuar», así que `queryByRole('link', { name: 'Continuar' })` da `null` aunque no haya protección. La rama `urlContinuar !== null` de `Seguimiento.tsx` queda sin cubrir, y el plan pedía el caso inválido «en ese mismo estado» que muestra continuar.
   - **Corrección:** agregar un `it` con `codigo: 'REQ-2026-0001"><b>x'` y `estado: 'en_clarificacion'`.
     - Esperar a que la pantalla cargue con `await screen.findAllByText(...)` (la etiqueta del estado).
     - Comprobar `expect(screen.queryByRole('link', { name: 'Continuar' })).toBeNull()`.
     - Comprobar además que ningún enlace contiene `codigo=REQ-2026-0001"`: `expect(document.querySelector('a[href*="codigo="]')).toBeNull()`.
     - El test actual con `desplegado_auditado` se mantiene para el PDF.

Después de corregir, hay que repetir la verificación de la tarea 1 en serie: el comando de vitest con los 7 archivos, `npm run check` y `npm test`. Cada uno debe dar exit 0.

VEREDICTO: CAMBIOS
