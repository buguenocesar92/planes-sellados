Contrasté el plan con el código del worktree. No encontré nada que bloquee la ejecución.

**Afirmaciones del plan que comprobé en el código:**
- `app/functions/src/codigos/emitirCodigoAutorizacion.js` coincide con lo que cita el plan:
  - en `:13` está el import de `VIGENCIA_MS`;
  - en `:155` está `const perfil = …` y en `:156` está `verificarEmisor`;
  - en `:41` está `ErrorCodigo(codigo, mensaje)`;
  - en `:133-138` está `aHttpsErrorCodigo`, que devuelve `details: { codigo }`.

  Por eso `exigirSesionVigente(perfil, request, ErrorCodigo);` produce el `unauthenticated` con `no_autorizado` que esperan los tests de la Tarea 2.
- No pude leer `graneros/develop` porque solo tenía lectura de archivos, sin git. Usé en su lugar `sesion.js` del worktree `vp-sesion-callables`:
  - `valorO0` tolera un perfil `null` (`:16`), así que no hay riesgo de TypeError;
  - la firma `exigirSesionVigente(perfil, request, ErrorDelModulo)` está en `:27-31`.

  El plan protege esta premisa con `comprobar-premisas.sh` antes de empezar.
- Los tests de la Tarea 2 sí detectan los defectos:
  - el del rol `vendedor` falla si la guarda queda después de `verificarEmisor`;
  - el de `auth_time` ausente comprueba que la callable falle cerrada;
  - el del orden deja fijado que `validacion` va antes que la sesión revocada.

  Las tres caídas del rojo son coherentes con el código actual.
- Los tests de la Tarea 3 también:
  - el de `servicio`, el del código desconocido y el del mensaje vacío fallarían si la implementación mostrara el mensaje del servidor de más;
  - los mocks cubren `getDoc` y `deleteDoc` que usa `descartarCodigoSinUsar`;
  - `CodigoDinamicoDisplay.jsx:43` importa `useAuth`, y el test lo mockea.
- El cliente deja pasar `error.details` del SDK sin cambiarlo (`ventaServidorCliente.js:24-29`, `codigoServidorCliente.js:10-12`). La lista cerrada de códigos con mensaje no filtra datos: son textos fijos de `MENSAJES_CODIGO` (`:32-38`) y `MENSAJE_SESION_REVOCADA`.
- El cambio no rompe `hookCodigoAutorizacion.test.js:82-93`: sus errores no traen `details`.
- Vitest 5.0.5 (`app/functions/package.json:15`) acepta `--exclude`.
- `.superpowers/` está ignorado (`.gitignore:52`).
- El orden `commit --only -m … -- rutas` es el correcto.
- La espera fuera de la hora 03 UTC respeta la ventana de venta de los tests.

**Dos ambigüedades menores, que no bloquean:**
1. **Límite de tiempo de la suite de functions.** En la Tarea 1 paso 8, la Tarea 2 paso 7 y la Verificación final, `npm --prefix app/functions run test:unit` no lleva `timeout 2400` en el comando. El Entorno solo exige el límite de 2400 s para las «suites largas», así que el constructor podría usar el de 600 s por defecto. Si la suite pasara de 600 s, quedaría un bloque «inicio» sin «fin» en `verificacion.txt`. **Corrección:** agregar `timeout 2400` dentro del `bash -c` de esos tres comandos, o decir en el Entorno que toda suite completa se lanza con un límite de ≥ 2400 s.
2. **Reintento único, punto (1).** No dice si el archivo aislado se corre con `verificar.sh` o fuera de él. **Corrección:** «fuera de `verificar.sh`». Así ese diagnóstico no deja en el registro un par (tarea, comando) nuevo que la compuerta tendría que emparejar.

CRITICA: SIN_OBJECIONES
