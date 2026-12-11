Revisé el plan sellado, el diff (3 archivos, commit `f46cef0d`), el archivo de integración completo, `verificacion.txt` y `reporte.md`. El cambio cumple el plan y no encontré nada que corregir.

**Tarea 1: cumple.**
- **Corrección del hueco:** `app/functions/src/puestos/agregarPuestoExtra.js` importa `exigirSesionVigente` desde `../sesion.js` y lo llama con la línea exacta que pide el plan. La llamada va dentro de la transacción, justo después de leer la ficha (`perfil`) y antes de `autorizar(...)`. El error `ErrorPuestoExtra("no_autorizado", MENSAJE_SESION_REVOCADA)` se convierte en `unauthenticated` con `{ codigo: "no_autorizado" }` (`aHttpsErrorPuestoExtra`). Eso es justo lo que esperan las aserciones de `describe.each(CASOS)`. Una sesión revocada se rechaza antes de cualquier escritura, y la instantánea ahora también cuenta `puestos_extra` y `avisos_admin`, así que el test lo comprueba.
- **Guardia unitaria:** en `tests/unit/sesionGuardia.test.js` la entrada se agregó con el texto y el comentario exactos que pide el plan.
- **Test de integración:** en `tests/integracion/sesionRevocadaAdmin.test.js` están:
  - el import;
  - el caso literal en Molino;
  - la instantánea ampliada;
  - la aserción de éxito `{ estado: "creado", puestoId: "molino_21", reglaCreada: false }`;
  - el título del `it` y el comentario de cabecera con el texto pedido.

  No se quitó ni se debilitó ninguna aserción.
- **Alcance:** solo cambiaron los 3 archivos del plan. No se tocaron `firestore.rules`, la UI, `.env` ni otras callables.
- **Seguridad:** el cambio cierra el hueco de una sesión revocada y no agrega entradas ni secretos. No veo IDOR, inyección ni SSRF en el diff.

**Verificaciones.** Contrasté `verificacion.txt` con el diff y los tests, y coincide:
- **Rojo:** falla solo `puestos/agregarPuestoExtra.js llama a exigirSesionVigente…` en la aserción del import, como pide el plan.
- **Verde:** 32/32 en la guardia.
- **Unitarios completos:** 37 archivos y 529 pruebas, todos en verde, con salida 0.
- **Sintaxis:** `node --check` del test de integración sale 0.
- **Escáneres:** `red-team-fuzzer` da 0 hallazgos ALTO o MEDIO. `universal-pattern-detector` da 0 ALTO o MEDIO y 1 BAJO por método extenso, que ya existía en la función.
- **Cierre:** `reporte.md` y `git log --oneline 703225cb..HEAD` están presentes.

**Pendiente después de publicar.** El test de integración no se ha ejecutado todavía: el plan lo deja para el CI de la PR #165. Después del push hay que confirmar que el CI sale en verde estricto y que el conteo de `sesionRevocadaAdmin.test.js` sube frente a develop.

VEREDICTO: APROBADO
