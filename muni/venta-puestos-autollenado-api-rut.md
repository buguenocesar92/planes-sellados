# venta-puestos — autollenado de la venta por RUT desde la inscripción (2026-11-23)

**Estado: en producción.** Aprobado por el arquitecto (Claude Opus, ronda 1, salida 0; Copilot sin cuota).

## Qué hace
En el formulario de venta, si el RUT no tiene ficha en la feria (ni en las ventas ya cargadas), el panel llama a
`POST /api/v1/ferias/{feriaId}/contacto-por-rut` (RUT solo en el cuerpo, con formato `12.345.678-5`) y completa los
campos vacíos. Aviso `role="status"`: «Datos completados desde la inscripción de este RUT. Revísalos antes de guardar.».

- Llama quien tiene rol `admin` o `devs`, o el permiso «Registrar Ventas» (vendedores). Constantes en
  `app/src/lib/contactoPorRut.js`; el servidor decide de verdad.
- No pisa lo digitado, descarta respuestas viejas, cambiar el RUT retira lo autollenado.
- 401/403/404/422/5xx/red: silencio. 429: «Demasiadas búsquedas, espera un momento.».
- Lista blanca de campos; `inscripcionId` y `rut` de la respuesta se descartan; sin `console.*`.

## Entrega
- PR #148 → develop (merge `532bf24e`), release #149 → main (**`b53057a49522872a70c4e656c12b800b518166a7`**),
  #150 devuelve el merge a develop. `develop` se conservó.
- Despliegue: run `45184940485` (`workflow_dispatch` en main), toda la batería en verde; job de Firebase terminó
  **11:32 (14:32 UTC)**.
- Verificación en vivo (`https://ferias.municipalidadgraneros.cl/gestion-puestos/…`, `last-modified` 14:30:23 GMT):
  el bundle servido contiene el mensaje nuevo, el del 429, la ruta `contacto-por-rut` y el prop
  `consultaInscripcionPorRut`.
- Local: `npm run test:unit` 5873 en verde, build, `red-team-fuzzer` y `universal-pattern-detector` sin altos ni medios.

## Pendiente / a saber
- **La API aún no publica la ruta**: `contacto-por-rut` responde 404 en producción (sondeo sin credenciales). Hasta que
  el carril de ferias-api despliegue, el formulario se comporta como antes. Falta la prueba de punta a punta con una
  inscripción real cuando esté arriba.
- **Formato del RUT y valores de `genero`**: el front manda el RUT con puntos y guion; si la API devuelve `genero`
  abreviado (p. ej. `F`) no calzará con las opciones del select. Confirmar con el carril de la API.
- El release llevó además #145 (un test de pisos de dependencias que ya estaba en develop).
- No se esperó el CI de los PR: se cancelaron las corridas duplicadas y la batería completa corrió una vez, en el
  despliegue (instrucción de César).
- Construcción: MiniMax hizo la Tarea 1; Fable las Tareas 2 y 3. La Tarea 3 fue un replan por dos defectos del plan
  original (copia `functions/compartido/fichaRut.js` sin regenerar; `ventaReservaYAnuncio.test.js` cuenta pedidos de
  token y recibió un `vi.mock` de `leerContactoPorRut`). Tras re-sellar se restauró `base.txt` a la base original para
  que la revisión cubriera todo el diff. El constructor retiró de `verificacion.txt` un bloque cortado por tiempo
  (copia en `verificacion-interrumpida-20261123T1014.txt`).
- Sin verificación manual en navegador (requiere sesión con MFA); la cobertura es por tests y por el bundle servido.
