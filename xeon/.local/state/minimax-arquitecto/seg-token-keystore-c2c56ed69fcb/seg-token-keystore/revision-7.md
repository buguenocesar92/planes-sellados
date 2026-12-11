Reviso el diff completo desde `530a8bb` contra el plan sellado. Ninguna revisión anterior pidió cambios de código: la 4 falló por el sandbox y la 1 por una compuerta mecánica que ya se cerró. Por eso no hay ítems `[REPETIDO]`.

**Lo que cumple el plan**
- **Tarea 1:** `TokenDeSesion` es Java puro, sin `android.*`, sin logs y sin el token en ningún mensaje. Migra el token en claro heredado y lo borra con un reintento; si no logra borrarlo, cierra la sesión. `borrar()` comprueba al final que no quedó nada, y `leer()` nunca lanza.
- **Tarea 2:**
  - `CifradoConKeystore` recibe el alias y conserva `ALIAS = "rastro.cola"`.
  - `TokenSeguro` es una sola instancia por proceso y escribe con `commit()`.
  - El plugin rechaza con mensajes y códigos fijos, sin tercer argumento, y está registrado en `MainActivity`.
  - `CanalDelRastro` ya no nombra `CapacitorStorage`.
- **Tarea 3:** `api.js` deja el almacén inyectable, con Preferences por defecto. `token-seguro.ts` nunca cae a Preferences si falla al guardar, y al borrar elimina también el claro heredado. `main.tsx` fija el almacén antes de `arrancarPuenteNativo()`, en un bloque propio que ya aceptó la revisión 3 por el candado de `andamiaje.test.ts`.
- **Tarea 4:** la entrada del CHANGELOG está bien. Los rojos quedaron registrados antes de cada verde. La última tanda final, después del commit `ed46884`, dio salida 0 en las cinco verificaciones: Gradle JVM, Vitest (198 archivos, 2169 tests), `tsc`, `red-team-fuzzer` (0 hallazgos) y `universal-pattern-detector` (0 ALTO y 0 MEDIO, solo 14 BAJO por tamaño de archivo). No queda nada sin commitear.

**Desviaciones del plan sellado, que acepto con su motivo**
- Los commits `34bf7dc`…`ed46884` invierten una regla del plan: un `RuntimeException` o un error genérico del Keystore al descifrar ya no cierra la sesión. Ahora es un fallo pasajero: se reintenta una vez y no se borra nada. Por eso el test del plan `unErrorDelProveedorAlDescifrarTambienEsSesionCerrada` se reemplazó por `unErrorPasajeroDelProveedorNoCierraLaSesion` y varios casos más.
  - Siguen siendo definitivos, y cierran la sesión: la etiqueta GCM inválida, la clave ausente o invalidada para siempre, un hexadecimal corrupto y un token sin la forma esperada.
  - El cambio corrige un defecto real del plan: el rastro descifra el token cada pocos segundos, y un tropiezo del Keystore habría terminado el turno.
  - Revisé los vectores y no debilita nada: el cifrado sigue en reposo, el envío exige que la huella coincida, y la `IOException` llega a `SubidaDeRastro` como falla de red con espera acotada. `TransporteHttpDelRastroTest` lo prueba de punta a punta.
- `guardar()` ahora borra el claro heredado **antes** de escribir y falla si no puede. El plan pedía hacerlo después y como intento sin garantía. Es más seguro: un claro de otra cuenta ya no puede ganar en la migración siguiente.
- Se tocaron cuatro archivos fuera de las listas del plan: `TransporteHttpDelRastro.java`, `TransporteHttpDelRastroTest.java`, `CifradoDePrueba.java` y la nueva `ClaveAusenteException.java`. Todos son parte necesaria del endurecimiento anterior. `ColaDeRastro` no cambia de comportamiento, porque las excepciones nuevas siguen siendo `GeneralSecurityException`.

**Detalles que no bloquean**
- En `CanalDelRastro.java` se borró sin necesidad el javadoc de `huella()` («SHA-256 del token, en hexadecimal…»).
- Vitest falló una vez en `medicion.test.ts`: el regex `/77\d/` atrapó un `arranque_ms: 779` que sale de un tiempo aleatorio. Pasó al repetirlo y no tiene relación con este diff.

**Pendiente, fuera de alcance según el plan**
- Correr `./gradlew :app:connectedDebugAndroidTest` en un teléfono o emulador, y probar la actualización desde 1.3.10 con la sesión abierta. Hasta ahora `TokenSeguroTest` solo se compiló.
- Sumar `TokenSeguro` a `PLUGINS_PROPIOS` del E2E de Android.
- Decidir `loggingBehavior`: en el APK de depuración el puente de Capacitor escribe en logcat los argumentos de las llamadas, token incluido. Lo decide César.

VEREDICTO: APROBADO
