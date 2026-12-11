# seg-tel-f5b-r4 — reporte del constructor

## Estado

- Tarea 2 implementada y commiteada: `b39d7bc` (`fix(sala): el seguidor de transcripción no repite pedidos sin progreso ni sigue llamadas ajenas a la sala`).
- Verificaciones del plan registradas con `verificar.sh`: rojo (tarea 2), verde Vitest, verde tsc, verificación final (Vitest, tsc, red-team-fuzzer, universal-pattern-detector). Todas con exit 0 en el último registro.
- Sin push, sin atribución a IA, sin tocar el plan, la skill ni `claude-arquitecto.sh`.

## Desviación del plan (documentada)

El plan pide, en el test «un GET que vuelve sin fragmentos», `pedirFalso.mockResolvedValue({ fragmentos: [] })` y luego varios `await vaciar()`. Con el código anterior el bucle es de microtareas: `vaciar()` (un `setTimeout`) nunca llega a ejecutarse y el worker de Vitest murió por falta de memoria (OOM). Ese primer registro de rojo quedó en `verificacion.txt` como fallo de worker, no como aserción.

Cambio: el mock pasa a tener un tope de 5 respuestas con `[]` y después queda pendiente (`new Promise(() => {})`). La aserción sigue siendo la del plan: `pedirFalso` se llamó exactamente una vez. Con el código anterior ahora falla limpiamente con «called 1 times, but got 6 times»; con el arreglo pasa. El segundo registro de rojo (exit=1, los dos tests nuevos fallan por aserción) es el válido.

El comando de verificación no cambió: el mismo `vitest run resources/js/consola` en rojo y en verde.

## Observaciones fuera de alcance

- `universal-pattern-detector` reporta varios hallazgos BAJO de tamaño de métodos y clases en tests y módulos de la sala (p. ej. `useSalaEnVivo.test.tsx`). Son de estilo, ya existían, y el escáner sale con 0. No se tocaron.
- No se cargó `llamadas1511` en `sala/cargar` (fuera de alcance del plan).
