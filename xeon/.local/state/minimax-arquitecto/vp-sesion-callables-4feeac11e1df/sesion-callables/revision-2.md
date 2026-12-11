Revisé el diff, los commits y `verificacion.txt` contra el plan sellado. El código cumple el plan; lo que falta son tres verificaciones finales.

**Lo que está bien:**
- **Helper:** `app/functions/src/sesion.js:1-31` cumple el contrato: no tiene imports, usa `Object.hasOwn` y compara en segundos con `<=`. Falla cerrado con valores no numéricos, y el mensaje es el fijo que pide el plan.
- **Tareas 2 y 3:** cada llamada nueva está justo después de leer la ficha y antes de cualquier permiso o respuesta idempotente. Las cuentas coinciden con la guardia: 1 en `registrarVenta.js`, 2 en `reportes.js`, 3 en `adminGuardarUsuario.js` y 1 en cada uno de los otros nueve archivos.
  - `adminGuardarUsuario.js`: en el alta la comprobación va antes del replay y de tocar Auth, y se repite dentro de la transacción. En la modificación, `actor` se declara antes del replay y se quitó la declaración duplicada.
  - `bloqueo/callables.js:31`: la comprobación usa `perfilTx`, el perfil leído en la transacción, no el de la traza.
  - `verificarCorreoPropio.js:70`: el orden queda límite de frecuencia → `sin_ficha` → sesión → `ficha_inactiva`.
- **Fuera de alcance:** no se tocaron `index.js`, los `nucleo.js`, `entorno.js`, `sesionPropia.js`, `src/lib` ni `compartido`.
- **Tests:** los cuatro archivos son copia literal del plan.
  - El rojo se registró y es el esperado: `Cannot find module`, 9 de 16 fallos en `sesionRevocada`, 9 fallos de la guardia y 11 de 50 en integración.
  - El verde también: 21, 16, 486 unitarios de funciones y 50 de integración; `test:funciones` da 274/274 y `copiarCompartido` coincide.
- **Ronda 1:** el `npm run test:unit` en rojo se volvió a correr con el mismo comando y salió 6124 passed, exit 0.
  - El arreglo vino del merge de `bugfix/claude-test-fecha-formularios-20261127`, que solo cambia `app/tests/unit/gestionFormulariosFaltantes.test.jsx`. El test falseaba la fecha de forma insuficiente: con el reloj real, el cierre de la fixture venció el 27-nov a las 13:00.
  - Es un archivo fuera de la lista del plan, pero solo de test y justificado. No lo cuento como cambio.
- **Seguridad:** no veo IDOR, inyección, SSRF ni secretos. El código del rechazo es `no_autorizado`, sin datos personales.

**CAMBIOS:**

1. **`.superpowers/minimax/sesion-callables/verificacion.txt` (sección «Verificación final» del plan, `plan.md:695-697`):** faltan tres bloques `### VERIFICAR` de la tarea `final`: `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .` y `git -C . status --short`.
   - El log solo tiene 15 bloques. Los últimos del final son vitest, `test:unit`, `copiarCompartido`, `build`, `test:funciones` y `test:unit` otra vez.
   - Sin los escáneres no hay evidencia de que el diff esté libre de hallazgos ALTOS. Sin `git status` tampoco la hay de que el árbol quedó limpio.
   - **Corrección:** registrarlos en serie con `verificar.sh`:
     - `bash $S/verificar.sh sesion-callables final 'red-team-fuzzer .'`
     - `bash $S/verificar.sh sesion-callables final 'universal-pattern-detector --with-semgrep .'`
     - `bash $S/verificar.sh sesion-callables final 'git -C . status --short'`
   - Los tres deben salir con exit 0. Si un escáner sale con 1, hay que corregir el hallazgo ALTO o MEDIO nuevo frente a la línea base, que tiene 47 hallazgos BAJO heredados.

VEREDICTO: CAMBIOS
