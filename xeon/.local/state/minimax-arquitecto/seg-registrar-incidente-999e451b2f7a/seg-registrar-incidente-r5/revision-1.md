**Revisión de `seg-registrar-incidente-r5`, ronda 1: sin cambios obligatorios.**

Contrasté el plan sellado con el diff, los tres commits y `verificacion.txt`; no ejecuté nada.

**Verificación registrada**
- **Rojo y verde por tarea:** cada test nuevo falla primero por el motivo correcto (borrador conservado, `guardado_en` +1 h, «El campo tipo incidente id es obligatorio», `scrollIntoView` con 0 llamadas, foco en `BODY`).
- **Final:** Vitest 612/612, Pest de `tests/Feature/Consola` sin fallos (3738 aserciones), `tsc` y PHPStan sin errores, `red-team-fuzzer` 0 ALTO / 0 MEDIO y `universal-pattern-detector` 0 ALTO / 0 MEDIO / 41 BAJO; todas con salida 0.
- **Un bloque en rojo sin `--rojo`:** `tarea=3 rojo=0 exit=1` (línea 2907). Se repitió el comando idéntico y quedó en verde (línea 2918), como pide el plan, así que no lo cuento como ítem.
- **Vitest de la Tarea 2:** no hay un bloque verde con etiqueta `tarea=2`. El mismo comando quedó verde como `tarea=3` y `final`, ya con el test e2 pasando, antes del commit.

**Cumplimiento por tarea**
- **Tarea 1:** `purgarBorradorDeRegistro` se llama al montar `Sala.tsx:180`, `sucio.current = false` va tras guardar (`ModalDeRegistro.tsx:360`), y `guardadoEn > ahora` descarta el borrador (`borradorDeRegistro.ts:88`). El residual del spec está corregido. Hay un test extra que cobra que el borrador vigente se conserva.
- **Tarea 2:** `attributes()` y `messages()` cubren los mensajes pedidos y no tocan reglas ni autorización. `limpiarError` se llama en el `onChange` de cada campo visible.
- **Tarea 3:** `enfocarTarjeta(…, { centrar: true })` sólo se usa para la tarjeta recién registrada; los demás llamadores conservan D49. El foco vuelve al botón cuando queda en `body`, y no pisa el foco a la tarjeta nueva ni el modal de asignación.

**Seguridad y alcance**
Sin superficie nueva: no hay rutas, permisos ni datos personales nuevos, ni secretos. Los archivos tocados son los del plan más el atributo `data-registrar-incidente` en `BarraDeSala.tsx:270`, necesario para f2.

**Observaciones no bloqueantes**
1. `resources/js/consola/pages/Sala.test.tsx:187-205`: f1 sólo prueba la rama `center`; la rama `nearest` de `prefers-reduced-motion` (`enfocarTarjeta.ts:81`) queda sin test. Además `Element.prototype.scrollIntoView = desplazar` no se restaura y se filtra a los tests siguientes del archivo.
2. `resources/js/consola/components/sala/ModalDeRegistro.tsx:304-308`: el error de `latitud` («fuera de la comuna») no se limpia al mover el punto. Es deliberado y está comentado: de él cuelga el casillero de confirmación que exige un test existente. El mensaje puede quedar viejo hasta el siguiente envío.
3. `tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php:436-441`: las negaciones se hacen sobre el JSON con las claves incluidas, por eso `direccion` se comprueba con `/campo direccion/` y no como palabra suelta. Los tres mensajes exactos sí se comparan con `toBe`.
4. `resources/js/consola/components/sala/ModalDeRegistro.borrador.test.tsx:40-57`: p2 desmonta sin cerrar antes el modal. Los dos caminos pasan por el mismo `guardarAhora`, así que el comportamiento queda cubierto igual.

VEREDICTO: APROBADO
