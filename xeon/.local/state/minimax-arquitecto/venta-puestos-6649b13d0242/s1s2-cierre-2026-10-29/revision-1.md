Hay un solo ítem pendiente, y es menor: un cambio de formato fuera del plan. Todo lo demás coincide con el plan, y lo que MiniMax reportó en `verificacion.txt` concuerda con el diff.

**Lo que cumple**
- **Reglas (Tareas 1 y 3):** los bloques (i) a (v) de 1d y el bloque de 3d en `app/firestore.rules` son textuales al plan. Ya no queda ninguna llamada a `ticketVigente()` u `operaConTicket()` sin argumento.
  - `escrituraPuesto` se usa solo en `create, update`, así que quitar `request.method == 'delete' ||` no cambia el comportamiento.
  - `soloSeguimientoDePago` y `ventaRespaldaFicha` fallan cerrado si `venta` no existe o es `null`.
- **Tests de reglas:** `strixCierreS2` (23 `it`) y `strixCierreS1` (12 `it`) son copia exacta del plan. Los ajustes de 1b, 1b-bis, 3b y 3b-bis (incluido el `leer()` del helper y la secuencia nueva de "venta vigente") coinciden línea a línea.
- **Cliente (Tareas 2 y 4):**
  - `validarCodigoAutorizacion` sin feria sigue escribiendo exactamente `{codigo, creado}`. Con un código propio corta antes del `update` y del `set`, y devuelve el mensaje exacto.
  - En `GestionFerias`, `accionPendiente` trae `feriaId` (eliminar) o `feria` (editar, toggle, asignar) (`GestionFerias.jsx:709`), así que la prop resuelve bien.
  - `guardarFichaPersona` es igual a 4b y se llama con `puestosAVender[0]`.
- **Seguridad:** no encontré inyección, IDOR, SSRF ni secretos. `origenFeria` y `origenPuesto` se validan con regex antes de armar la ruta. La autoautorización se bloquea tanto en las reglas como en el cliente.
- **Verificaciones (salida de MiniMax, contrastada con el diff y los tests):**

| Comando | Resultado reportado | Esperado |
|---|---|---|
| `npm run test:unit` @ b903c30 | 47 archivos, 324 tests passed | `0 failed` ✔ |
| `npm run test:reglas` @ b903c30 | 12 archivos, 148 tests passed | `0 failed` ✔ |
| `strixCierreS1` | 12/12 | 12/12 ✔ |
| `strixCierreS2` | 23/23 | 23/23 ✔ |
| `npm run build` | exit 0 | exit 0 ✔ |

  - Los primeros intentos de reglas fallaron con `port taken` (8380 ocupado por otra sesión). MiniMax lo dejó anotado y los reintentos pasaron.
  - La prueba de la auditoría en HEAD dio 10 fallos de 28. Eso es lo esperado: esas pruebas afirman que el ataque funciona, y los 10 fallos son justamente los ataques de S1 y S2 que ahora se rechazan (oráculo, secuestro de ficha, anular/vaciar/sobrescribir sin ticket, ticket que valía para cualquier feria, autoautorización).
- **Alcance:** 4 commits con los mensajes exactos del plan. No hay archivos fuera de las Tareas 1 a 4 más lo autorizado (`inscripciones.rules.test.js` y `tests/helpers/cierre.js`). No hubo push.

**CAMBIOS**

1. `app/src/components/CodigoAutorizacionModal.jsx:39`: al agregar `feriaId,` se modificó también la línea siguiente, que pasó de `titulo = "Autorización Requerida",` a `titulo ="Autorización Requerida",` (se perdió el espacio después de `=`). El plan (2b) solo pedía agregar `feriaId,` después de `onSuccess,`. **Corrección:** restaurar la línea a `  titulo = "Autorización Requerida",` y dejar sin tocar el resto del destructuring.

Riesgos residuales que el plan pide informarte (no se corrigen en esta tarea):
- Los 8 subcampos de seguimiento de pago siguen sin código, incluidos `precioModificado` y `ventaRetirada`, que cambian el efecto económico de una venta.
- Un vendedor que registra una venta real a un RUT queda viendo la ficha compartida, también con los datos que dejó otra feria.
- Por la decisión B, los campos `origen*` se guardan en la ficha: cualquier vendedor de esa feria puede editar sus datos personales mientras esa venta siga vigente.
- `feriasIds` sigue con un tope de 20.
- Un admin con `puedeAutorizar` ya no puede usar su propio código.
- Las pruebas originales de la auditoría (`s1.test.js`, `s2.test.js`, `s2estado.test.js`) se corrieron sobre una copia en `/tmp`; conviene que las vuelvas a correr tú contra el HEAD final.

VEREDICTO: CAMBIOS
