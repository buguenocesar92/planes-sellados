## Revisión ronda 2: `v6-coherencia`

**Los dos ítems de la revisión anterior están corregidos** (commit `10c54ff`, que solo toca `gateway-go/internal/config/config_test.go`):

1. **`cfg=%+v` en el mensaje de fallo.** Ya no se imprime `cfg`. El mensaje solo nombra el caso (`config_test.go:400`, `:403`, `:406`), así que la salida del test ya no puede mostrar `HMACSecret`.
2. **El error no debe repetir el valor recibido.** Se añadió el caso con el valor de prueba `CENTINELA-valor-invalido` (`config_test.go:383-385`) y se comprueba que no aparece en el error (`:405-407`). La implementación cumple por construcción: `config.go`, en la validación de `HEFESTO_GW_HMAC_HEADER`, devuelve un mensaje fijo que no interpola el valor.

**Las cinco tareas cumplen el plan:**
- **Tarea 1.**
  - `core-wasm.yml` queda excluido del árbol base y el preset lo copia con un segundo `CopiarArchivo`.
  - Los tests coinciden literalmente con el plan.
  - No cambió nada en `.github/`.
- **Tarea 2.**
  - La exclusión de `dist/` está anclada en `'/npm/core-wasm/dist'`.
  - `Exclusiones::deArtefactosDeCompilacion()` no cambió.
  - El test cubre los artefactos y también comprueba que la fuente sigue viajando, incluido un `dist/mod.rs` de código.
- **Tarea 3.** La ficha usa el texto exacto del plan, las tres secciones del README coinciden y el test es el del plan.
- **Tarea 4.**
  - `Check` lee `r.Header.Get(h.header)`, y `WithHeader("")` conserva la cabecera que había.
  - La validación hace `TrimSpace`, normaliza el nombre, aplica la regex `^X-[A-Za-z0-9-]{1,62}$` y rechaza las cabeceras `X-Forwarded-*` y `X-Real-Ip`. Configurar la cabecera sin secreto es error de arranque.
  - Se reemplazaron exactamente los seis literales autorizados. El README tiene la fila nueva, el título y los ejemplos cambiados, y la sección de convivencia con el webhook.
  - `go.mod` no cambió, y `TestServerLogDeRechazoNoContieneSecretos` sigue sin debilitarse.
- **Tarea 5.**
  - El párrafo del contrato es el del plan y el test se copió literal.
  - `app/`, `schemas/` y el webhook no cambiaron.

**Lo que dice `verificacion.txt`, contrastado con el diff:**
- **Rojos:**
  - Coinciden con lo esperado: 4 fallos en la Tarea 1 (incluye el test nuevo), 3 en la 2, 2 en la 3 y 1 en la 5 (solo el test del contrato).
  - En la Tarea 4 el rojo es un error de compilación.
- **Verdes:**
  - Tests: 277, 278, 281 y 30 pasados en las tareas, y 311 en la verificación final, sin fallos.
  - Análisis: Pint `passed`, PHPStan `[OK] No errors` y `go test -race` en `ok` para los cinco paquetes.
- **Comprobaciones finales:**
  - El diff contra `07c9e94` en `.github`, `hefesto-crypto`, `app` y `schemas` está vacío.
  - Los escáneres no encontraron nada alto ni medio. `universal-pattern-detector` dejó solo 4 avisos bajos de largo de archivo o método.
- **Prueba de Go tras el último cambio:** se volvió a correr después del commit de esta ronda, y `config` se ejecutó de nuevo en vez de salir de la caché.

**Fuera de alcance y seguridad:** no hay archivos fuera de las listas del plan, ni secretos en código o logs. El nombre de la cabecera configurable está acotado para que el HMAC no pueda apuntar a `Authorization` ni a `Cf-Access-Jwt-Assertion`. El gateway no permite inyección de cabeceras: el caso con `\r\n` está probado.

Queda para el carril `v6-ci-nucleo`, ya registrado en «Fuera de alcance» del plan: corregir el comentario de `core-wasm.yml:36-37` y comprobar en `generador.yml` que `core-wasm.yml` llega al proyecto generado.

VEREDICTO: APROBADO
