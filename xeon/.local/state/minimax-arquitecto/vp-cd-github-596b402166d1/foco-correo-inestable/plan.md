# Plan: carrera de foco en formularioInscripcionCorreo.test.js

## Objetivo
El CI de GitHub del PR #186 falló dos veces seguidas (corridas 46826952870 e intento 2) en
`app/tests/unit/formularioInscripcionCorreo.test.js`, cada vez en un test distinto del bloque
«envío con un correo que parece mal escrito»:
`expected <div id="email-sugerencia"> to be <input id="email">`. El PR no toca el formulario.

## Diagnóstico
- Al detener el envío, el componente mueve el foco al aviso `#email-sugerencia` de forma asíncrona
  (los tests de las líneas 216, 234 y 289 ya lo esperan con `waitFor`).
- Los tests de las líneas 241-258 («No, mi correo está bien escrito»), 260-275 («Sí, usar este
  correo») y 277-292 («otro correo con sugerencia vuelve a preguntar») hacen clic en el botón apenas
  aparece (`findByRole`), SIN esperar ese foco. En un runner lento el foco al aviso llega DESPUÉS del
  clic, que ya había devuelto el foco a `#email`, y la aserción `document.activeElement === correo()`
  (líneas 249 y 269) falla. Es una carrera del test, no un defecto del componente: un usuario real no
  puede pulsar el botón antes de que el aviso reciba el foco.
- La misma carrera en `app/tests/unit/formularioInscripcionCorreccion.test.js:308-316` («con «No, mi
  correo está bien escrito» el siguiente envío pasa tal cual»): la línea 313 pulsa el botón sin esperar
  el foco de `sugerenciaNueva()` (el test de la línea 292 sí lo espera) y falla la línea 316
  (intento 3 de la corrida 46826952870).

## Patrones de diseño (Refactoring Guru)
No aplica: arreglo de sincronización en tres tests; no hay diseño que reorganizar.

## Reglas para el constructor
- Prohibido Docker. Prohibido subir `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`. `verificacion.txt` solo se anexa.
- Solo se editan `app/tests/unit/formularioInscripcionCorreo.test.js` y
  `app/tests/unit/formularioInscripcionCorreccion.test.js`. NO se toca
  `app/src/components/FormularioInscripcion.jsx` ni ningún otro archivo.
- No ejecutar suites de emulador, build ni `npm run test` completo; solo el archivo indicado.
- Commit local con `git commit --only -- app/tests/unit/formularioInscripcionCorreo.test.js app/tests/unit/formularioInscripcionCorreccion.test.js`. Sin push.

## Tarea 1: esperar el foco del aviso antes de responder

### Cambios
En los tres tests citados, inmediatamente después de `await enviar(u);` (el primero de cada test) y
antes de buscar o pulsar el botón, insertar:
```js
    await waitFor(() => expect(document.activeElement).toBe(aviso()));
```
Ninguna otra aserción cambia: las líneas 249 y 269 siguen exigiendo `document.activeElement` igual a
`correo()` tras el clic.

En `formularioInscripcionCorreccion.test.js`, test de la línea 308, entre `await u.click(enviarCorreccion());`
(línea 312) y el clic de la línea 313, insertar:
```js
    await waitFor(() => expect(document.activeElement).toBe(sugerenciaNueva()));
```
La aserción de la línea 316 no cambia.

### Tests de aceptación
Los propios tests del archivo, sin debilitar ninguna aserción. El diff del archivo solo debe contener
tres líneas añadidas en el primero y una en el segundo (más, si hace falta, cambiar `await u.click(await screen.findByRole(...))` por
`await u.click(screen.getByRole(...))` en esos tests). Ninguna línea con `expect(` eliminada.

### Verificación
`cd app && for i in 1 2 3 4 5; do npx vitest run tests/unit/formularioInscripcionCorreo.test.js tests/unit/formularioInscripcionCorreccion.test.js || exit 1; done`

## Verificación final
El mismo comando de la Tarea 1 y `git diff --stat HEAD~1 -- . ':!.superpowers'` que muestre solo
`app/tests/unit/formularioInscripcionCorreo.test.js` y `app/tests/unit/formularioInscripcionCorreccion.test.js`.

## Fuera de alcance
- Cambiar el componente o la forma en que mueve el foco.
- Otros tests inestables.

PLAN_LISTO
