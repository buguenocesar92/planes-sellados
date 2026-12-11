# ferias-api-graneros — `api-correo-robusto`

**Fecha:** 2026-11-10 · **Rama:** `bugfix/claude-api-correo-robusto-20261110` · **Base del plan:** `56e955c`
**Estado:** el plan está **completo y verificado**, con **APROBADO** de Codex (ronda 6,
`revision-6.md`: «La implementación cumple el plan y los criterios de aceptación… No observé
problemas de inyección, IDOR, SSRF, secretos ni cambios fuera de alcance»). Queda como
**aprobación provisional**: Codex no se puede confirmar desde la sesión MiniMax, así que la
segunda opinión la da otro arquitecto. **Sin push, merge, PR, despliegue ni aviso por Telegram:**
el plan los deja fuera de alcance y la aprobación provisional no los autoriza.

Worktree `~/Dev/muni/.worktrees/api-correo-robusto-20261110`. Plan sellado
`.superpowers/minimax/api-correo-robusto/plan.md` (4 tareas). Diff completo desde la base:
42 archivos, +2069 −113, 6 commits.

## Qué se pidió

Que el correo de la feria no se pierda en silencio. Seis cosas, todas del mismo agujero: un
correo que no sale no deja rastro, y lo que no deja rastro lo borra la purga sin avisar.

1. El correo de confirmación que falla queda escrito **en la inscripción**, con un código cerrado.
2. La purga respeta a las inscripciones cuyo correo falló, y un comando les reenvía el enlace.
3. La cola respeta el **tope del buzón** de Microsoft (~30/min), y la reserva del aviso de puesto
   se devuelve si el correo muere.
4. Confirmar dos veces dice «ya está confirmada»; con Firestore caído dice «intenta más tarde».

## Qué se hizo

| Tarea | Commit | Qué cambió |
|---|---|---|
| 1. El fallo del correo queda escrito | `86d16f4` | `CodigoDeError` gana dos códigos cerrados (`correo_bloqueado`, `correo_limite`) que reconocen el rechazo de Graph **por su texto acotado** a «Microsoft rechazó el envío», sin devolver nunca el mensaje. `RepositorioFerias::marcarCorreoFallido()` escribe `correoError` (código) y `correoFallidoEn` (hora del servidor), y `ConfirmarInscripcion::failed()` lo llama: el aviso sabe a qué inscripción es. El alta sigue respondiendo 201 igual. |
| 2. La purga respeta y el comando reenvía | `a972941` | `CAMPOS_DE_LA_PURGA` proyecta ahora el estado y la marca de correo fallido; la purga cuenta aparte las `por_confirmar` marcadas y **no las borra**. `ferias:reenviar-confirmacion` reabre el enlace con testigo y plazo nuevos (y borra la marca), con un tope de 3 por inscripción y hora. `EnlaceDeConfirmacion` queda como el único lugar donde se arma el enlace. |
| 3. Tope del buzón y reserva devuelta | `4e7a090` | El trait `LimitadoPorElBuzon` pone `RateLimited('correo-buzon')` (25/min, clave global: el límite es de Microsoft, no de la feria) más `retryUntil()` y `maxExceptions()`, para que **el tope libere el trabajo en vez de matarlo** —con `--tries=3` del worker, un correo frenado tres veces moría en `failed_jobs` sin que nadie se enterara—. `PuestoAsignado::failed()` devuelve la reserva del aviso. |
| 4. Confirmar dos veces / Firestore caído | `6cac92e` | Al confirmar queda la **huella** del testigo usado (`tokenUsadoHash`), así que el segundo clic con el mismo enlace dice «ya está confirmada» sin volver a confirmar, sin otro correo y sin otra cita. Un fallo transitorio de Firestore responde **503 «intenta más tarde»** (el testigo no se consumió y el mismo enlace sigue sirviendo); un identificador que Firestore rechaza NO es transitorio y sigue dando «enlace inválido». |
| — | `cc9810b`, `81fe252`, `158b843` | Endurecimiento de los tests (ver abajo). |
| — | `cf81caf` | Corrección de la revisión 3 (ver abajo). |
| — | `610d9cf` | Corrección de la revisión 4 (ver abajo). |

## Lo que corrigieron las revisiones

| Ronda | Hallazgo | Corrección |
|---|---|---|
| 2 (compuertas) | Faltaban la verificación en verde de la tarea 4, los dos escáneres y el commit | Cerrado: la tarea 4 quedó verde y los escáneres, con salida 0, quedan registrados en `verificacion.txt`. |
| 3 (Codex) | El comando de reenvío dejaba escapar la excepción del repositorio (Artisan imprimía el texto del servidor, que puede traer el correo de la persona) y el cursor repetido terminaba en «éxito» | `todas()` atrapa `Throwable`, registra solo feria, resultado y clase, y sale con «falló»; el fallo de paginación se propaga con `ConsultaQueNoAvanza`. Los dos tienen test: uno con un mensaje que trae un correo, que no aparece en la salida ni en el registro. |
| 3 (Codex) | Dos tests de «no escribe» solo decían `expect(true)->toBeTrue()` | Ahora comparan la inscripción antes y después. |
| 4 (Codex) | Yo había acotado el reconocimiento del testigo gastado a la ventana del enlace, por un aviso de seguridad | Revertido: manda el plan, que depende **solo** de `tokenUsadoHash`. La observación de fondo queda anotada para César (ver «Lo que queda abierto»). |
| 4 (Codex) | Faltaba registrar en `verificacion.txt` el `git diff`, el `git log` y el `grep` de los campos nuevos | Registrados, con su salida real. |
| 5 (Codex) | El test del segundo clic solo contaba un tipo de correo: pasaría aunque mandara otro | Ahora lo dice de las tres maneras (`assertSentOnDemandTimes`, `assertNotSentOnDemand`, `assertCount`). La aserción se **probó mutando el producto**: con el segundo clic mandando un correo de más, el test falla (rojo registrado en `verificacion.txt`). |
| 5 (Codex) | Dos commits con tipo `test(...)`, que el protocolo del repo no admite | Rebautizados a `chore(ferias):` con `git filter-branch --msg-filter`: **el contenido del árbol no cambió** (`git diff` entre el antes y el después sale vacío). |

Además, la suite completa destapó **8 tests rotos** que las listas de verificación por tarea del
plan no cubrían (afirman la forma exacta de una escritura: `FirestoreRestPurgaTest`,
`FirestoreRestIndiceRutTest`, `FirestoreRestFormularioTest`). Losteo el plan: solo la suite
completa del final los ve.

## Verificación (`.superpowers/minimax/api-correo-robusto/verificacion.txt`)

- Tareas 1 a 4: cada una con su rojo (el test que tenía que fallar antes del código) y su verde.
- Final: suite completa → **3173 passed, 20 skipped** (los omitidos son por falta del emulador o
  de la extensión `yaml`, no por el cambio); PHPStan nivel 8 → sin errores; Pint → verde;
  `red-team-fuzzer` → 0 ALTO (4 MEDIO preexistentes, ninguno en el diff);
  `universal-pattern-detector --with-semgrep` → 0 ALTO, 0 MEDIO (144 BAJO preexistentes, que son
  heurísticas y el plan decidió no introducir patrón); `git diff faa56a0 --stat`, `git log` y el
  `grep` de `correoError`/`correoFallidoEn`/`tokenUsadoHash` registrados.

## Lo que queda abierto (fuera de alcance por el plan)

- **Push, PR, merge, despliegue**: todo en local. La aprobación provisional no los autoriza.
- El panel (React) todavía no muestra `correoFallidoEn`/`correoError` ni tiene un botón «reenviar
  enlace»: el panel lee Firestore directo y eso necesita su propio plan.
- Una `por_confirmar` con correo fallido no se purga nunca. Si nadie la reenvía, queda hasta que
  se cierre la feria; definir su borrado posterior (Ley 21.719, minimización) es otra tarea.
- **La observación de seguridad que el arquitecto revirtió**: con la huella del testigo, quien
  conserve el correo viejo sigue viendo «tu inscripción está confirmada» indefinidamente. La
  página no muestra número, RUT, nombre ni correo, y solo la ve quien ya tiene el testigo; pero
  acotarlo (o dar un comprobante aparte con su propia autorización) es una decisión que le toca a
  César, no al plan.
