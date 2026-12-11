# Crítica del plan `seg-rastro-doze-gms`

Contrasté el plan con el código. Casi todas las referencias son correctas:

- **Spec:** `rastro-pantalla-apagada.spec.ts:230-260` (beforeAll), `:296` (test), `:348-356` (Doze), `:362` (inicio), `:433` (estadosDoze tras el drenaje), `:452` (`salirDeDoze`), `:481-486` (RASTRO filas), `:498-502` (diagnóstico), `:528-538` (guardas).
- **dispositivo.ts:** `:1` (solo `execFileSync`), `:45-63` (`topeDeAdbMs`/`adb`), `:282-291` (`procesoDeLaApp`). `webview.pid()` ya se usa en `spec.ts:99`.
- **medicion-del-rastro.ts:** `:535-542` (`RANGOS`). `segundos()` en `:548` ya trata `''` como no definida. El local `segundosDelRecorrido` está en `:589`. `perdidas: Fijacion[]` (`:82`) trae `enviadaEnMs`.
- **Configuración:** `vitest.config.ts:67` incluye `e2e/tests/**/*.vitest.ts`. `e2e/tsconfig.json:19` usa `"module": "Preserve"`, así que `import.meta.url` compila. `playwright.android.config.ts:10` tiene el tope de 240 s.
- **ci.yml:** `:42-44` (concurrency). `e2e-android` en `:1151-1158` solo corre si `tests` termina en `success`, y en un dispatch `cambios-terreno` siempre devuelve `terreno=true`. Hoy no hay `inputs.` dentro de ningún `run:`. Los `env:` de los dos pasos están en `:1549-1554` y `:1580-1585`.
- **Algoritmo de `esperarPidEstable`:** lo recorrí a mano contra los seis casos del reloj falso y todos dan lo que el test espera (15 000, ≥25 000, ≥35 000, lanza en 90 000, devuelve en 90 000, lanza en 90 000).

Quedan estas objeciones:

1. **El candado de la integración (Tarea 2.9) no fija dónde se lee `pidGmsFin`.** El paso 4 exige leerlo después del drenaje y antes de `salirDeDoze()`, pero ninguna aserción lo comprueba.
   - Si se lee justo después del `Promise.all`, el drenaje queda fuera de la ventana vigilada.
   - Si se lee después de `salirDeDoze(); encenderPantalla();` (`:452-453`), cualquier reinicio de Play Services al salir de Doze da rojos falsos.
   - Tampoco se fija que `pidGmsInicio` vaya después de `medirDesfaseDelTelefonoMs()`.

   **Corrección:** agregar al punto 9, siempre con búsquedas que partan de `inicioDelTest`:
   - `medirDesfaseDelTelefonoMs()` < `const pidGmsInicio = pidDe(PLAY_SERVICES)` < `apagarPantalla();`
   - `const fin = Date.now() + P.drenajeS` < `const pidGmsFin = pidDe(PLAY_SERVICES)` < `salirDeDoze();`. El ancla tiene que ser `const fin = Date.now() + P.drenajeS`, que es única. `estadosDoze.add(estadoDeDoze())` no sirve de ancla, porque su primera aparición dentro del test está en el inyector (`:375`) y no después del drenaje (`:433`).
   - Que las agujas `const pidGmsInicio = pidDe(PLAY_SERVICES)` y `const pidGmsFin = pidDe(PLAY_SERVICES)` aparezcan exactamente una vez cada una.

2. **Los 20 s de Doze del calentamiento no están justificados, y la estabilidad se mide ya fuera de Doze (Tarea 2.3).** El plan no dice cuántos segundos pasaron, en el run de #416, entre `force-idle deep` y el cambio de PID de `com.google.android.gms.persistent`.
   - Si el reinicio ocurre después de los 20 s, el calentamiento no lo provoca.
   - Tampoco lo ve `esperarPidEstable`, que observa con la pantalla encendida y Doze desactivado. Devolvería un PID «estable» y el reinicio caería dentro de la medición.

   **Corrección:** en el Diagnóstico, citar el retraso medido entre la entrada en Doze y el reinicio (logcat del run del comentario 7413493277) y fijar la espera en Doze como `max(20 s, ese retraso + 10 s)`. Si ese dato no existe, quedarse en Doze sondeando `pidDe(PLAY_SERVICES)` cada 1 s hasta que el PID cambie o pasen 60 s, y recién entonces `salirDeDoze(); encenderPantalla();` y `esperarPidEstable`. Además, ajustar en el comentario del `test.setTimeout(420_000)` el costo total, que pasaría a ~150 s.

3. **La aceptación (punto 3) no comprueba la hipótesis del calentamiento.** Cinco verdes sin la anotación del calentamiento no distinguen entre «el calentamiento absorbió el reinicio» y «esta vez Play Services no se reinició».

   **Corrección:** en cada uno de los 5 logs, registrar también la línea `RASTRO gms: calentamiento pid A → B` y anotar si `A ≠ B`. Si en ninguna de las 5 cambió, el informe lo dice expresamente: «calentamiento sin reinicio observado, verde no atribuible al arreglo». En ese caso se mantiene abierto #416 en vez de cerrarlo.

CRITICA: OBJECIONES
