# Reporte r5

- T1 fee99f4, T2 eac11e4, T3 d4648ab. Verificaciones registradas con verificar.sh (rojo de T1, T2 y T3 con --rojo).
- Desviación 1 (T2): el error de `latitud` («fuera de la comuna») NO se borra al cambiar el punto/calle: de él cuelga el casillero de confirmación y el test existente «la confirmación de punto fuera de la comuna se pierde al cambiar el punto» exige que siga visible, sin marcar. Los demás errores sí se limpian al editar su campo.
- Desviación 2 (T3): el plan pide `scrollIntoView`; el comentario D49 de `enfocarTarjeta.ts` lo descartaba porque puede mover la ventana. Se usa SOLO para la tarjeta recién registrada (opción `centrar`); el resto de llamadores conserva el desplazamiento por contenedores. Riesgo residual: con la tarjeta al fondo de su columna, `block: 'center'` puede desplazar la ventana (revisar en vivo).
- Foco al botón: `Sala.tsx` lo devuelve a `[data-registrar-incidente]` cuando, al cerrar el modal, el foco quedó en `body`.
- universal-pattern-detector: reporta sugerencias de patrón (método de 94 líneas, `enviar` del modal, preexistente), sin hallazgo alto.
