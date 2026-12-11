Revisé la ronda 1 de la rama `bugfix/minimax-cve-2026-10-27`. El código de las tareas 1 y 2 cumple el plan. Lo que impide aprobar es la verificación: `test:reglas` nunca terminó en verde.

**Tarea 1 (cumple):**
- `registrarVentasConCupo` ya no consulta el reloj del cliente: `useFirestore.js:1298` usa `jornadaDeclarada`.
- `useCupoDiario` saca la fecha de `config/dia`. `fueraDeVentana` aplica la tolerancia de 5 min y solo muestra un aviso, sin bloquear (`GestionPuestos.jsx:2463`).
- Hay tests unitarios para el reloj atrasado 10 min, para `config/dia` ausente y para `fecha` nula. También para el mensaje de rechazo, que nombra la jornada no abierta.

**Tarea 2 (cumple):** `mensajeRechazoVenta` detecta el puesto heredado (`estado !== 'vendido'` y `venta != null`) y tiene su test de mapeo. Supuse, sin comprobarlo, que los puestos que recibe `handleSaveVenta` traen `estado` y `venta` tal como se leyeron.

**Fuera de alcance y seguridad:** no se tocaron las reglas de Firestore y no hay secretos en el diff. Tampoco encontré inyección, IDOR ni SSRF.

**CAMBIOS:**

1. **`verificacion.txt:282-327` (`npm run test:reglas` sale con `EXIT=1`):** la última corrida tiene 1 test fallido y no hay ninguna corrida en verde, ni siquiera después del commit `79905db`. El test que falla es `app/tests/reglas/panelVentas.rules.test.js:135`, "el admin abre la jornada de hoy y desde ahí se vende con esa fecha". Falla porque se corrió a las 00:37, hora en que `ventanaJornada` lanza `MENSAJE_HORA_AMBIGUA`. Depende de la hora, igual que los tests vecinos que ya usan `it.skipIf(sinJornadaPosible)`.
   - **Corrección:** cambiar la línea 135 a `it.skipIf(sinJornadaPosible)("el admin abre la jornada de hoy y desde ahí se vende con esa fecha", ...)`, o correr de nuevo fuera de la franja 23:00–01:00.
   - Después, agregar con `tee -a` una corrida completa de `npm run test:reglas` en el puerto 8398 que termine en `EXIT=0`. Si sigue fallando con `vitest: not found`, usar `./node_modules/.bin/vitest` como en el reintento ya registrado.

2. **`verificacion.txt:78-117` y `133-166`:** las corridas "ROJO mapeo" y "ROJO tarea 2" no registran la línea `EXIT=`, y el plan exige `echo "EXIT=$?"` en cada verificación.
   - **Corrección:** en adelante, toda corrida que se agregue debe terminar con su línea `EXIT=<código>`.

3. **`app/tests/reglas/panelVentas.rules.test.js:128-133`:** el test "con la jornada vencida tampoco se vende" solo verifica `code: "permission-denied"`. En el log del emulador (`verificacion.txt:242`) el rechazo trae además errores de "maximum of 1000 expressions". Así, el test podría pasar por un motivo distinto a la jornada vencida, y no confirma que no se escribió nada.
   - **Corrección:** después del `expect` actual, agregar:
     ```js
     const noVendido = await getDoc(doc(db, "ferias", FERIA, "puestos", "molino_1"));
     expect(noVendido.exists()).toBe(false);
     ```
   - En el mismo test, con la misma jornada pero `hasta` en el futuro, la misma venta debe pasar. Así se ve que la causa del rechazo es `hasta`.

VEREDICTO: CAMBIOS
