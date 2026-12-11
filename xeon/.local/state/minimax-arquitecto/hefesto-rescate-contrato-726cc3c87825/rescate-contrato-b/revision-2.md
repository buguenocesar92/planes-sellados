**Revisión ronda 2 — `rescate-contrato-b`**

Las verificaciones registradas coinciden con lo esperado sobre el último commit (`6e655b93`): Pest 428 passed, PHPStan `[OK] No errors`, Node `# fail 0`, gitleaks sin fugas, `red-team-fuzzer` 0 ALTO/0 MEDIO, `universal-pattern-detector` solo 19 BAJO. Leí directamente los bloques de las tareas 4, 5, `final` y 6 y el cierre del de la 3; los de las tareas 1 y 2 no los abrí, pero su suite completa es la misma que corre en 5 y `final`. El ítem de la revisión 1 (Tarea 6 sin verde) está resuelto, así que no hay ítems `[REPETIDO]`.

Contrasté el código contra el plan. Quedan cuatro problemas:

1. **`packages/hefesto-rescate/tests/Feature/ColasTest.php:47` y `src/Colas/TrabajoDeRescate.php:17-45` — el test del plan se cambió para tapar un defecto.**
   - Qué está mal: `trabajar()` ahora pasa `'--tries' => 0`, que el plan no trae. El propio comentario del test lo explica: con el `tries` por omisión, el trabajo gratis que cede ante el pago cuenta un intento y va a `failed_jobs` sin ejecutarse.
   - Consecuencia: en una host con worker u Horizon por omisión, «lo gratis espera al pago» se convierte en «lo gratis se pierde». El criterio de §16.5 solo se cumple con un flag que el paquete no controla.
   - La desviación tampoco está en `reporte.md` ni en el commit, que dice que el orden se cumple «sin relajar».
   - Corrección:
     - Restaurar `trabajar()` exactamente como en el plan, sin `--tries`.
     - Declarar en el trait `TrabajoDeRescate` intentos ilimitados por soltarse y tope por excepciones reales: `public int $tries = 0;` y `public int $maxExceptions = 1;` (o los métodos equivalentes; confirmar en `vendor/laravel/framework/src/Illuminate/Queue/Worker.php`).
     - Agregar a `ColasTest` un test que suelte un trabajo gratis dos veces con pago en cola, y luego compruebe que se ejecuta y que `failed_jobs` queda vacío.
     - Registrar ese test con `verificar.sh rescate-contrato-b 3 --rojo` antes del arreglo; así la Tarea 3 gana la marca de rojo que `reporte.md` reconoce que falta.

2. **`src/Panel/Paginas/VerRescate.php:144` — el `catch` atrapa una excepción que nunca se lanza.**
   - Qué está mal: atrapa `Hefesto\StateMachine\TransitionDenied`, pero `MaquinaRescate::aplicar` la convierte siempre en `Hefesto\Rescate\Maquina\TransicionNoPermitida` (`MaquinaRescate.php:79` y `:106`), que es una `RuntimeException` sin relación.
   - Consecuencia: si el estado cambia entre el render y el clic (por ejemplo, el portal manda `intervencion_aprobada` mientras César tiene la ficha abierta), la acción termina en error 500 en vez del aviso fijo «No se pudo aplicar la acción».
   - Corrección: cambiar el `catch` a `TransicionNoPermitida|\InvalidArgumentException` y quitar el `use` de `TransitionDenied`.
   - Test en `tests/Panel/PanelTest.php`: montar `VerRescate` con un rescate `bloqueado`, moverlo por fuera con `resolverBloqueo`, y hacer `callAction('resolver_bloqueo')`. Debe no lanzar, notificar el texto fijo y dejar una sola fila en `rescate_acciones_cesar`. Rojo y verde con tarea 5.

3. **`src/Jobs/ValidarCredencial.php:37-58` — el resultado de la validación no es atómico.**
   - Qué está mal: `credencial_validada` se registra en el outbox (`:54`) antes de `aplicar('iniciar_extraccion')` (`:57`), sin transacción.
   - Consecuencia: si el rescate ya no está en `esperando_credencial` (suspendido, cancelado o doble entrega), `aplicar` lanza `TransicionNoPermitida`. El hecho queda emitido al portal, `insumos_completos` no se guarda y el trabajo falla. Cada reintento emite otro evento.
   - Lo mismo pasa en el rechazo (`:48-49`): `credencial_rechazada` puede quedar sin su `credencial_borrada`.
   - Corrección:
     - Envolver cada rama en `DB::connection($rescate->getConnectionName())->transaction(...)`, releyendo el rescate con `Despachador::consultaDelRescate($id)->first()`.
     - Si el rescate no existe, o no está en `esperando_credencial`, o `credencial_cifrada` es null, terminar sin emitir nada.
     - La llamada a `PuertaDeRed` queda fuera de la transacción.
   - Test en `CustodiaTest`: entregar la clave con `Queue::fake()`, pasar el rescate a `suspendido`, ejecutar el trabajo a mano, y esperar cero eventos `credencial_validada` y ninguna excepción.

4. **`src/Verificacion/VerificadorDePrueba.php:302-315` con `src/Comandos/Despachador.php:139-148` — un nonce repetido en carrera responde con el código equivocado.**
   - Qué está mal: `guardarNonce` hace `exists()` y luego `insert()`. Con dos pruebas simultáneas de igual nonce, la segunda choca con la clave primaria. Esa `UniqueConstraintViolationException` sube al `catch` genérico del despachador, que la toma por carrera de idempotencia.
   - Consecuencia: responde 409 `idempotencia_reutilizada` en vez de 422 `prueba_repetida`. Falla cerrado, pero el portal recibe un código falso.
   - Corrección: en `guardarNonce`, envolver el `insert` en `try/catch (UniqueConstraintViolationException)` y lanzar `PruebaRechazada('prueba_repetida')`. El `exists()` previo puede quedar como atajo.
   - Test: no se puede simular la carrera en SQLite; basta uno que inserte el nonce a mano después de armar la prueba y compruebe el 422.

**Desviaciones revisadas y aceptadas** (no requieren cambios):
- La PSL de prueba corregida: la del plan devolvía `github.io` como registrable.
- `BaseDeDatosOdoo` como regla implícita en vez de `sometimes` + `required_if`.
- La policy registrada en `RescatePlugin::register()` en vez de `boot()`.
- `rescate_dominios` y su migración: cierran la carrera de «un diagnóstico por dominio» y traen tests.
- El test Node de eventos emitidos solo exige el directorio cuando el paquete tiene `vendor`.
- `Filesystem::deleteDirectory` en lugar de `exec('rm -rf')`.
- `cancelar` destruye la llave antes de `aplicar`, como manda el plan; es seguro porque `cancelar_rescate` no tiene guardas y vale desde todo estado no final.

**Nota no bloqueante:** `LlaveCredencialesController.php:18` no atrapa `CustodiaMalConfigurada`, así que con la custodia mal configurada el GET responde 500 y no 503 `motor_no_configurado`. El plan solo exige el 503 en el despachador; conviene alinearlo al tocar el archivo.

VEREDICTO: CAMBIOS

El resumen completo de `verificacion.txt` confirma la revisión: los últimos bloques de las tareas 1 a 6 y de `final` salen todos con código 0 (428 tests pasados, PHPStan sin errores, Node sin fallos, sin fugas, escáneres sin hallazgos altos ni medios). Los bloques de las tareas 1 y 2, que antes no había abierto, también están en verde.

Dos datos del resumen refuerzan el ítem 1 y no cambian nada más:

- La Tarea 3 no tiene ninguna marca `rojo=1`; las tareas 1, 2, 4 y 5 sí.
- La primera corrida verde de la Tarea 3 falló justo en `ColasTest.php:72` (el orden `p1, g2, g3, g1`), y pasó después de que el test recibiera `--tries 0`.

Los cuatro ítems de la revisión anterior siguen en pie tal como están escritos.

VEREDICTO: CAMBIOS
