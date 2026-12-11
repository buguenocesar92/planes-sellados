Revisé la ronda 1 contra el plan sellado. Leí el diff, el log, `verificacion.txt` y el código vigente de `jornadaDia.js`, `cupoDiario.js`, el llamador en `GestionPuestos.jsx` y `useCupoDiario` (`useFirestore.js:1143-1181`). No encontré problemas de seguridad: no hay inyección, IDOR, SSRF ni secretos. Tampoco hay cambios fuera de alcance: no se tocaron las reglas de Firestore.

**Lo que cumple el plan**
- **Lógica:** con `config/dia` ausente o con `fecha` nula, `jornadaAbierta` es falso y el mensaje de jornada no abierta sigue igual (`jornadaDia.js:111`).
- **Jornada declarada:** cuando el cliente lee una jornada declarada, el mensaje es neutro y enumera las causas: jornada cerrada o vencida, cupo del día agotado, puesto tomado o con una venta anterior que debe anularse con código, y sesión sin permisos (volver a ingresar).
- **Puesto heredado:** el texto solo aparece si la jornada está vigente según lo leído y queda cupo, y dice "Posiblemente".
- **Nombres de campos:** los que usa la función (`jornadaAbierta`, `fueraDeVentana`, `vendidos`, `limite`) coinciden con lo que entrega `useCupoDiario`.
- **`verificacion.txt` cuadra con el diff:**
  - Muestra la fase en rojo antes de implementar (5 tests fallan, coherente con el diff).
  - Luego todo pasa: 374 tests antes, 380 después, con 6 tests nuevos. `npm run build` termina con EXIT=0.
  - El commit está en español y sin atribución a IA.

**CAMBIOS**

1. **`app/tests/unit/relojCliente.test.js:85-89`: una condición del plan queda sin probar.** El test de jornada vencida (`fueraDeVentana: true`) usa solo un puesto libre. Nada prueba que un puesto heredado con la jornada vencida no dé el texto de puesto heredado. Si alguien borra `&& !cupo.fueraDeVentana` en `jornadaDia.js:114`, todos los tests siguen en verde, y esa condición es justo la de "jornada vigente según lo leído". **Corrección:** agregar un test con `mensajeRechazoVenta(PERMISO, [heredado], { ...CUPO_VIGENTE, fueraDeVentana: true })` que verifique `not.toBe(MENSAJE_PUESTO_HEREDADO)` y `toBe(MENSAJE_VENTA_NO_ACEPTADA)`.

2. **`app/src/lib/jornadaDia.js:21`: el comentario dice lo contrario de lo que hace el código.** Dice "Sin jornada vigente según lo leído…". Pero `MENSAJE_VENTA_NO_ACEPTADA` se usa justamente cuando sí hay jornada declarada (vigente o vencida según el reloj del equipo). Sin jornada declarada se usa `MENSAJE_VENTA_RECHAZADA`. **Corrección:** cambiarlo por algo como `// Con jornada declarada según lo leído, el cliente no sabe cuál de estas causas es: no afirma ninguna.`

3. **`app/src/components/GestionPuestos.jsx:1548`: ningún test cubre que el llamador pase `cupo`.** El plan incluye el llamador, pero si se vuelve a `mensajeRechazoVenta(error, puestosAVender)`, la función usa por defecto `cupo = null` y en producción vuelve el mensaje anterior ("La jornada de venta no está abierta…"). Todos los tests seguirían pasando. **Corrección:** agregar un test que lea el código fuente, como los demás tests `gestionPuestos*.test.js`. Debe comprobar que `GestionPuestos.jsx` llama a `mensajeRechazoVenta(error, puestosAVender, cupo)`, con `cupo` como tercer argumento.

VEREDICTO: CAMBIOS
