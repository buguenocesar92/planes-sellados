**Revisión ronda 1 — r8-asistente-ia-superficies**

Sin ítems bloqueantes. Contrasté el plan sellado con `diff.patch`, los cuatro commits, el test de aceptación y `verificacion.txt`; no ejecuté nada.

**Cumplimiento por tarea**

- **Tarea 1:** `Actor`, `Ambito`, `FabricaDeAmbito`, `ResuelveInquilino` e `InquilinoDeConfiguracion` quedan como pide el plan.
  - El tope por persona usa `asistente:actor:{claveDeActor()}` (`app/Asistente/Asistente.php:317`).
  - `auditar` solo hace `causedBy` si la persona es `Model` y conserva las siete propiedades.
  - Ningún archivo de `app/Asistente/` importa `App\Models\User`.
- **Tarea 2:** el job y el orquestador arman la clave de caché con el mismo método estático (`app/Asistente/Jobs/ResponderPregunta.php:76`).
  - La lista `asistente.actores` se comprueba con `in_array` estricto antes de `class_exists`/`is_subclass_of` (`ResponderPregunta.php:114`), así que una clase del payload no declarada ni siquiera se autocarga.
  - Tipo no declarado o fila inexistente guardan `['error' => 'AccesoDenegado']` sin llamar al asistente.
  - `config/asistente.php` trae `actores` con su comentario y sin variable de entorno; el job sigue `ShouldBeEncrypted`.
- **Tarea 3:** `EstadoDeRespuesta` tiene los tres constructores con nombre y `toArray()` en el orden exacto. `estadoDe()` devuelve `pendiente` para clave inexistente o ajena, y `respuestaPendiente()` se conserva.
- **CHANGELOG:** entrada en «Sin publicar» con las dos cosas pedidas.
- **Tests:** el diff no toca `tests/`; los de aceptación y `apoyo.php` quedan intactos.

**Verificación (`verificacion.txt`)**

- **Rojo de la tarea 1:** `11 failed`, exit 2, con los errores del diagnóstico. Está registrado al final del archivo, después de las corridas finales; es evidencia reconstruida, coherente con el rojo que confirmó el arquitecto.
- **Tareas 1, 2 y 3:** todos los comandos del plan terminan en exit 0. Hay dos corridas intermedias en rojo (`Cannot redeclare claveDeRespuesta()` y `'User'` en vez de `App\Models\User`), cada una seguida de su repetición en verde.
- **Finales:** los seis comandos en exit 0: Pest de `tests/Feature/Asistente` (98 tests, 318 aserciones, 0 fallos), los tres tests de configuración, PHPStan sin errores, Pint, `red-team-fuzzer` con 0 ALTO y `universal-pattern-detector` con 0 ALTO y 9 BAJO.

**Observaciones no bloqueantes**

1. **Salida de Pest distinta de la literal.** El plan espera `Tests: 11 passed` y Pest informa `11 warnings (36 assertions)`, exit 0, sin fallos. El aviso es un `file_get_contents(...)` de ruta truncada que aparece en los 98 tests, incluidos los que no tocan el cambio. Lo trato como ambiental (probablemente el `.env` ausente del worktree, que no pude comprobar), no como discrepancia de comportamiento.

2. **`app/Asistente/Proveedores/ProveedorAnthropic.php:74-84` cambió aunque «Fuera de alcance» dice no tocar el proveedor.** Es una contradicción del propio plan: el test de frontera prohíbe `Illuminate\Http\` en todo `app/Asistente`, y el rojo lista a ese archivo como infractor. El constructor la resolvió con el cambio mínimo: `catch (\Throwable)` que reconoce la excepción por sufijo `ConnectionException` y relanza el resto. El comportamiento para `Illuminate\Http\Client\ConnectionException` es el mismo, pero esa rama no tiene test, ni antes ni ahora. Conviene un test de «sin conexión → `ProveedorNoDisponible`» en un carril siguiente.

3. **Claves compuestas con `:`.** `"{tipo}:{id}:{clave}"` es lo que especifica el plan y no es ambiguo con ids enteros. Con ids de texto que contengan `:` y una `clave` que llegue del cliente, dos actores del mismo tipo podrían colisionar. Cuando existan las superficies, deben validar que `clave` sea un UUID antes de llamar a `estadoDe()` o `respuestaPendiente()`.

4. **`encolar()` no comprueba permiso ni tope antes de despachar.** Es previo a este cambio: los aplica `preguntar()` dentro del job. La superficie que lo exponga necesita su propio throttle.

VEREDICTO: APROBADO
